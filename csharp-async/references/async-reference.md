# Async Reference

## Purpose

Use this reference when the async behavior is non-trivial or when a code review needs stronger reasoning than "it compiles" or "the warning is gone."

## Core Model

Async code is not mainly about syntax sugar. It is about preserving a correct contract across suspension points. The contract includes:

- how work starts
- how work completes
- how work cancels
- how failures propagate
- how cleanup happens
- how duplicate work is prevented
- how partial progress is represented

Most production bugs in async code are contract bugs, not `await` placement bugs.

## Return Type Guidance

### `Task`

Use by default for async methods that represent one operation and one completion.

Choose `Task` when:

- the method usually completes asynchronously
- the method can be awaited multiple times through the returned handle
- simplicity is worth more than a micro-optimization

### `ValueTask`

Use only with intent.

Good reasons:

- hot path
- often completes synchronously
- allocation pressure matters
- the implementation can justify the complexity

Risks:

- consumers can misuse it more easily than `Task`
- it should usually be awaited once
- it complicates composition and storage

Use `Task` by default; choose `ValueTask` when measurable or structural reasons justify its additional constraints.

### `IAsyncEnumerable<T>`

Use when values arrive over time and the consumer should pull them asynchronously.

Good fit:

- SSE consumption
- token or chunk streaming
- paged remote iteration
- incremental processing

You still need explicit policy for:

- cancellation
- partial results
- completion markers
- backpressure

Consumer-side note:

- if enumeration should stop cooperatively, ensure the consumer passes cancellation into the enumeration contract rather than only checking a token inside the loop body
- review both producer and consumer sides; async streams can look cancellable while still flowing the wrong token

Operate each `IAsyncEnumerator<T>` as a single-consumer sequence:

1. Assign one consumer ownership of the enumerator.
2. Start one `MoveNextAsync()` operation and await it.
3. Inspect and process `Current` only after the move succeeds.
4. Complete processing before requesting the next item.
5. During shutdown, signal cancellation through the bound token when needed.
6. Observe the in-flight move's completion or cancellation.
7. Let the same owner await `DisposeAsync()`.

When a workload requires multiple consumers, put a queue or `Channel<T>` at the ownership boundary and keep enumeration itself single-consumer.

## Cancellation

Propagate cancellation into awaited operations while they can still stop without violating their consistency contract. Define the point of no cancellation before implementation:

- before that point, pass the caller's token into the real awaited work;
- after an irreversible or externally visible effect, finish or compensate the operation;
- pass `CancellationToken.None` after that point when downstream cancellation could misreport committed work or interrupt required cleanup;
- return success when the requested effect completed successfully, even if cancellation was requested too late to honor safely.

Weak pattern:

```csharp
while (true)
{
    cancellationToken.ThrowIfCancellationRequested();
    var line = await reader.ReadLineAsync();
    if (line is null) break;
}
```

Stronger pattern:

```csharp
while (true)
{
    var line = await reader.ReadLineAsync(cancellationToken).ConfigureAwait(false);
    if (line is null) break;
}
```

Reason:

- checking the token between awaits does not interrupt a currently blocked read
- passing the token into the operation makes cancellation part of the real I/O contract

Cancellation questions to settle:

- Is cancellation best-effort or strict?
- Does cancellation surface as an exception, a typed result, or both?
- Is partial output preserved?
- Is cleanup awaited?

## Async Stream Readers

### Drive async loops from asynchronous operations

Drive async loops from the asynchronous read result. For example, use `ReadLineAsync(...)` until it returns `null`; Microsoft documents that `StreamReader.EndOfStream` may issue a synchronous read when EOF has not yet been observed.

Production implication:

- the warning is not cosmetic
- it can block a thread in code that otherwise looks async

Preferred rule:

- call the async read
- stop when it returns `null` or protocol completion is reached

### EOF vs protocol completion

These are different:

- EOF: transport ended
- completion frame: protocol says work completed successfully

For SSE or model streaming, handle all three cases explicitly:

- completion frame received
- stream ended without completion frame
- stream canceled or faulted

### Trailing buffer policy

If the stream closes without a final delimiter, decide whether to:

- parse the trailing buffered payload
- discard it
- surface it as protocol error

Make the trailing-buffer policy explicit.

## Async Streams: Producer And Consumer Contracts

Async streams fail when producer and consumer assumptions diverge.

### Producer obligations

A producer should make these answers obvious:

- what token actually cancels production
- whether partial results are valid results or aborted work
- whether cleanup happens when enumeration stops early
- what terminal condition means success versus cancellation versus fault

If the producer accepts a cancellation token for enumeration, treat that token as part of the stream contract, not as an optional hint.

### Consumer obligations

A consumer should make these answers obvious:

- does cancellation stop enumeration itself or only stop processing after each yielded item
- are yielded items committed incrementally or buffered until completion
- what happens if enumeration ends without the expected terminal marker
- is `await foreach` disposal allowed to perform async cleanup on the producer side

The common failure is "we passed a token somewhere" without checking whether the token actually controls the enumerator lifecycle.

### Review traps

Watch for these:

- producer checks one token while consumer passes another
- consumer checks cancellation in the loop body but not on the enumerator
- stream ends early and is treated as successful completion by default
- partial items are rendered or persisted without an explicit policy

## `ConfigureAwait`

General rule:

- library and infrastructure code: prefer `ConfigureAwait(false)`
- application code with context affinity: follow the app model

Reason:

- library code should not assume a caller wants to resume on a captured context
- app code may intentionally need the UI/request context

Important nuance:

- `ConfigureAwait(false)` avoids queueing back to the captured `SynchronizationContext` or non-default `TaskScheduler`
- it does not guarantee a different thread or different context after the await
- if the awaited operation is already complete, execution may continue synchronously on the current thread

Choose this policy from the actual host boundary, and describe `ConfigureAwait(false)` precisely as a context-capture choice rather than a hard thread-switch guarantee.

## Framework Boundary Notes

Async policy changes by host model. State that policy explicitly.

### Library / infrastructure code

- default to not depending on a caller's context
- prefer `ConfigureAwait(false)` unless there is a documented reason not to
- remain independent of UI affinity, request affinity, and caller-owned ambient state

### ASP.NET Core / server code

- there is typically no UI `SynchronizationContext` to get back to
- `ConfigureAwait(false)` is often harmless but less semantically important than in UI apps
- the real risks are blocking I/O, hidden duplicate work, cancellation misuse, and weak observability

### WPF / WinForms / UI code

- UI access is a real context-affinity constraint
- preserve required UI affinity in event handlers and view-model glue while isolating infrastructure work behind context-independent boundaries
- isolate UI-bound code from infrastructure code so the boundary is clear

### Worker / console services

- usually behave more like infrastructure than UI apps
- long-lived loops need explicit shutdown, drain, and supervision contracts
- detached work should usually become queued supervised work

## Ambient Context Model

Separate these concepts clearly:

### `SynchronizationContext`

This is about where continuations are posted. UI frameworks commonly install one. `ConfigureAwait(false)` matters here because it changes whether the continuation tries to get back onto that context.

### `TaskScheduler`

This is about how tasks are scheduled. In the absence of a custom scheduler, most code sees the default thread-pool scheduler. `ConfigureAwait(false)` also avoids queueing back to a non-default captured scheduler.

### `ExecutionContext`

This is ambient state flow across async boundaries. It includes things like `AsyncLocal`, culture, security context, and tracing-related state. `ConfigureAwait(false)` does not stop `ExecutionContext` from flowing.

Review implications:

- when code depends on `AsyncLocal`, tracing scope, or impersonation, analyze `ExecutionContext` independently from `ConfigureAwait`
- if a bug smells like "wrong ambient value after await", inspect `ExecutionContext`
- if a bug smells like "wrong thread or UI access after await", inspect `SynchronizationContext` and `TaskScheduler`

False move:

- describing all async context behavior as one thing called "the context"

That language hides the actual bug source.

## `Task.Run`

`Task.Run` is a tool, not a scalability fix.

Appropriate use:

- offloading CPU-bound work from a UI-affine caller
- explicit parallel CPU work in application code

Bad use:

- wrapping synchronous I/O just to make an API look async
- hiding blocking code in server/library code without fixing the blocking dependency
- papering over missing architecture for producer-consumer workflows

If the problem is durable handoff, bounded concurrency, or background orchestration, use channels, queues, or a scheduler design instead.

## `Channel<T>`

Use `Channel<T>` when the system actually has producer-consumer structure.

Good fit:

- background ingestion pipelines
- bounded work queues
- async fan-in/fan-out
- separation between request acceptance and later processing

Prefer channels over ad hoc combinations of:

- `ConcurrentQueue<T>` plus polling
- `SemaphoreSlim` plus mutable list
- detached `Task.Run` per item

Key decisions:

- bounded vs unbounded
- single reader/writer vs many
- what completion means
- what shutdown/drain semantics mean

Operational questions:

- what happens to queued work on shutdown?
- can producers back up forever?
- what metric shows queue depth or saturation?
- does channel completion signal success, cancellation, or terminal failure?

If backpressure matters, a bounded channel is usually the right starting point.

Safe baseline:

- use bounded channels when untrusted or bursty producers exist
- define whether shutdown drains remaining items or rejects new ones immediately
- complete the writer explicitly when no more items will arrive
- make queue depth and worker saturation observable

## Stateful Async Operation Protocols

Define supported behavior for every stateful async resource before selecting synchronization:

1. Assign ownership.
2. Declare which operation combinations may overlap, such as read/read, write/write, read/write, or operation/disposal.
3. Serialize combinations that are not declared concurrent.
4. Define lifecycle states such as `Active`, `Stopping`, and `Disposed`.
5. Atomically close admission when entering `Stopping`.
6. Complete or cancel and observe admitted operations according to the resource contract.
7. Release each underlying resource exactly once.

This protocol applies to async enumerators, streams, pipes, WebSockets, database cursors, provider adapters, background workers, and coordinated shutdown. The supported overlap differs by API, so derive it from that API's contract instead of assuming that asynchronous means concurrently usable.

## Async Disposal

Use `await using` when the resource supports `IAsyncDisposable` and teardown can perform async work.

Review questions:

- Does disposal need the cancellation token elsewhere before teardown?
- Does disposal happen on every success, failure, and cancellation path?
- Is there any hidden sync dispose in an async flow that blocks?

### Repeated and concurrent disposal

Give the first `IAsyncDisposable.DisposeAsync()` caller ownership of actual cleanup and require that caller to await it. Have calls after the first complete synchronously and successfully without invoking cleanup again. Let other instance methods observe the lifecycle transition and throw `ObjectDisposedException` after disposal begins.

Use synchronization to publish the disposal transition, leave the synchronization boundary, and then invoke external cleanup. An async invocation executes synchronously until its first incomplete await, so this sequence keeps external throwing, blocking, or reentrant work outside the state-critical section.

Consume each returned `ValueTask` exactly once. Convert it to `Task` exactly once when a separate internal contract genuinely requires task-like multi-consumer completion.

For a sealed, single-owner wrapper, prefer a small interlocked state transition:

```csharp
private int _disposeStarted;

public ValueTask DisposeAsync()
{
    if (Interlocked.CompareExchange(ref _disposeStarted, 1, 0) != 0)
    {
        return ValueTask.CompletedTask;
    }

    return DisposeCoreAsync();
}

private async ValueTask DisposeCoreAsync()
{
    await _inner.DisposeAsync().ConfigureAwait(false);
}

private void ThrowIfDisposed()
{
    ObjectDisposedException.ThrowIf(
        Volatile.Read(ref _disposeStarted) != 0,
        this);
}
```

Keeping `DisposeCoreAsync()` asynchronous represents an exception thrown while invoking the underlying `DisposeAsync()` in the first caller's returned operation. Preserve this `async`/`await` boundary when the wrapped invocation can throw synchronously.

This public disposal contract is different from coordinated shutdown. If several components must await the same teardown completion or inspect the same failure, expose a separately named `Task`-based close operation or completion property. Keep repeated public `DisposeAsync()` calls idempotent and synchronously successful.

Required behavioral tests:

- the first caller invokes and awaits underlying cleanup;
- synchronous and asynchronous underlying failures reach the first caller;
- repeated or concurrent calls invoke the underlying disposer exactly once;
- calls after the first complete synchronously and successfully, including when the first cleanup later fails;
- lifecycle state prevents new resource use immediately after disposal starts, while cleanup is still incomplete.

## Timeouts, Retries, and Streaming

Model these as separate operational contracts.

- total timeout: upper bound for the whole operation
- idle timeout: no progress observed for some period
- retry policy: new attempt after typed failure conditions

For streaming model responses, idle timeout is often the right contract. If bytes or chunks are still arriving, the operation is active even if total wall-clock time is large.

Retries require explicit decisions on:

- what counts as retryable
- whether partial output is visible
- how new attempt identity is recorded
- how duplicate visible results are prevented

### Timeout wrapper warning

Timeout wrappers are not all equivalent.

- `WaitAsync(...)` is appropriate when you need to bound the wait on a task
- `CancellationTokenSource.CancelAfter(...)` is appropriate when the underlying operation cooperates with cancellation and should actually stop
- `Task.WhenAny(...)` can model races, but it is easy to misuse as a timeout pattern that abandons the wait while the underlying operation keeps running

Review question:

- are you timing out the wait, or are you actually canceling the operation?

Those are different operational contracts.

### Safe timeout examples

Bound the wait only:

```csharp
var result = await operation.WaitAsync(timeout, cancellationToken).ConfigureAwait(false);
```

Use this when:

- the caller needs a bounded wait
- the underlying operation may legitimately continue elsewhere
- timeout means "this awaiter gives up", not necessarily "the work is dead"

Cancel the underlying work cooperatively:

```csharp
using var timeoutCts = CancellationTokenSource.CreateLinkedTokenSource(cancellationToken);
timeoutCts.CancelAfter(timeout);
var result = await RunAsync(timeoutCts.Token).ConfigureAwait(false);
```

Use this when:

- the operation owns cancellation correctly
- timeout should attempt to stop the underlying work
- cleanup and partial-state policy are explicit

Race-based timeout:

```csharp
var completed = await Task.WhenAny(operation, Task.Delay(timeout, cancellationToken)).ConfigureAwait(false);
if (completed != operation)
{
    throw new TimeoutException();
}

await operation.ConfigureAwait(false);
```

Use this for an intentional race with an explicit policy for the still-running losing operation. Prefer `WaitAsync(...)` or cooperative cancellation for ordinary timeout contracts.

Anti-pattern:

```csharp
if (await Task.WhenAny(operation, Task.Delay(timeout)) != operation)
{
    throw new TimeoutException();
}
```

Why this is weak:

- the losing operation may still be running
- there is no cancellation contract
- there is no cleanup or supervision contract
- the code often reports timeout while side effects continue elsewhere

## Concurrency and Idempotency

Async code makes duplicate work easy to hide.

Look for:

- two ingress paths starting the same operation
- timeout handler and completion handler racing
- retry path reusing the wrong identity
- background continuation appending visible output twice

When the operation is user-visible or billable, enforce idempotency and attempt lineage explicitly.

## Coordination Primitives

### `SemaphoreSlim`

Use for async mutual exclusion or bounded concurrency when you actually need an awaitable gate.

Rules:

- pair every successful `WaitAsync(...)` with `Release()` in `finally`
- decide whether fairness matters; `SemaphoreSlim` is not a strict fairness guarantee
- use a durable queue for owned work lifecycles and a distributed lock for cross-process exclusion

Review questions:

- can cancellation happen after acquisition but before state is consistent?
- can an exception path leak the semaphore count?
- is the semaphore protecting shared mutable state or just hiding an architectural problem?

### `TaskCompletionSource<T>`

Use when adapting callback/event-style completion into a task, not as a default control-flow primitive.

Rules:

- prefer `TaskCreationOptions.RunContinuationsAsynchronously`
- make completion single-owner and idempotent
- pass the originating cancellation token to `TrySetCanceled(token)` so the resulting `OperationCanceledException` preserves cancellation identity
- define whether cancellation means request, producer acknowledgment, or caller abandonment
- prefer `TrySetResult` / `TrySetException` / `TrySetCanceled` when multiple completion races are possible
- use `TaskCompletionSource<T>` only to represent external completion; use a queue, scheduler, or orchestration primitive to own work

Review questions:

- can multiple paths call `SetResult`/`SetException`/`SetCanceled`?
- can continuations run inline and cause reentrancy surprises?
- is the producer lifetime clearly tied to the `TaskCompletionSource<T>` lifetime?
- does the producer acknowledge termination, or does the bridge merely stop the caller from waiting?

See the producer-acknowledged callback bridge under Concrete Patterns for the canonical shape.

The important property is not just "uses TCS". It is "all completion paths are explicit and non-explosive under races."

If the code uses `SetResult` / `SetException` / `SetCanceled` directly, ask whether the completion path is truly single-owner. If more than one path can win, `TrySet*` is usually the production-safe shape.

## Fire-and-Forget

Treat fire-and-forget as a deliberate architecture choice, not a convenience.

If work is not awaited:

- decide where exceptions go
- decide how cancellation reaches it
- decide how shutdown waits for it, or explicitly does not
- decide whether the caller needs a durable handoff instead of a detached task

In request/response systems, "fire-and-forget" often means "lost observability."

Safer replacement:

- enqueue durable work to a channel or scheduler
- return accepted state explicitly
- supervise worker lifetime and shutdown
- record failure state somewhere authoritative

Supervised background worker shape:

```csharp
private readonly Channel<WorkItem> _channel =
    Channel.CreateBounded<WorkItem>(new BoundedChannelOptions(256)
    {
        SingleReader = true,
        SingleWriter = false,
        FullMode = BoundedChannelFullMode.Wait
    });

public ValueTask EnqueueAsync(WorkItem item, CancellationToken cancellationToken) =>
    _channel.Writer.WriteAsync(item, cancellationToken);

public async Task RunAsync(CancellationToken cancellationToken)
{
    await foreach (var item in _channel.Reader.ReadAllAsync(cancellationToken).ConfigureAwait(false))
    {
        await ProcessAsync(item, cancellationToken).ConfigureAwait(false);
    }
}

public void Complete() => _channel.Writer.TryComplete();
```

This gives you explicit handoff, backpressure, and shutdown semantics. A detached `Task.Run` does not.

## `Task.WhenAll` and Failure Shape

`Task.WhenAll` is good for independent parallel work, but it does not simplify failure semantics by itself.

Review questions:

- if one task fails, should others continue?
- do you need all exceptions, first exception, or typed aggregation?
- does cancellation of one branch cancel siblings?
- is partial success allowed?

Parallelism is not free. Use it only when the work is actually independent and downstream systems can tolerate the concurrency.

## `ValueTask` Consumer Hazards

The producer-side decision to return `ValueTask` creates consumer-side rules. Consume each instance exactly once through one of these shapes:

- await it directly once; or
- convert it once with `AsTask()` when multiple consumers, storage, repeated awaits, or reusable task semantics are required.

If the consumer needs task semantics, convert deliberately:

```csharp
Task<T> task = valueTask.AsTask();
```

That costs something, but it restores the semantics you actually need.

The mistake is not paying the conversion cost when the semantics require it.

## Observability For Async Systems

For production async work, log or trace enough to answer:

- what operation started?
- which attempt is this?
- what canceled it?
- which timeout fired?
- did it retry, and from what prior attempt?
- how did the stream terminate?

Minimum useful fields:

- `operationId`
- `attemptId`
- `parentAttemptId` or retry lineage field
- `cancellationSource`
- `timeoutKind`
- `streamTerminationCause`
- `queueDepth` or worker saturation metric if queued

Without these fields, async incident response becomes guesswork.

Useful derived questions:

- did the operation never start, start twice, or start once and never complete
- did timeout fire because there was no progress or because the total deadline expired
- was cancellation user-driven, shutdown-driven, dependency-driven, or retry-driven
- did the consumer abandon the wait while the producer kept running

If the logs cannot answer those, the async contract is not operationally complete.

## Concrete Patterns

### Cancellable line reader

```csharp
while (true)
{
    var line = await reader.ReadLineAsync(cancellationToken).ConfigureAwait(false);
    if (line is null)
    {
        break;
    }

    await HandleLineAsync(line, cancellationToken).ConfigureAwait(false);
}
```

### Idle-timeout stream loop

```csharp
using var idleCts = CancellationTokenSource.CreateLinkedTokenSource(cancellationToken);

while (true)
{
    idleCts.CancelAfter(idleTimeout);
    var line = await reader.ReadLineAsync(idleCts.Token).ConfigureAwait(false);
    idleCts.CancelAfter(Timeout.InfiniteTimeSpan);

    if (line is null)
    {
        break;
    }

    await HandleLineAsync(line, cancellationToken).ConfigureAwait(false);
}
```

Important:

- this pattern is only correct if "no line received" is your actual definition of idle
- if partial chunks count as progress, use a lower-level read contract instead

### Producer-acknowledged callback bridge with `TaskCompletionSource<T>`

```csharp
public static async Task<T> FromCallbackAsync<T>(
    Func<
        CancellationToken,
        Action<T>,
        Action<Exception>,
        Action,
        IDisposable?> begin,
    CancellationToken cancellationToken)
{
    ArgumentNullException.ThrowIfNull(begin);
    cancellationToken.ThrowIfCancellationRequested();

    var tcs = new TaskCompletionSource<T>(
        TaskCreationOptions.RunContinuationsAsynchronously);

    using var subscription = begin(
        cancellationToken,
        value => tcs.TrySetResult(value),
        exception => tcs.TrySetException(exception),
        () => tcs.TrySetCanceled(cancellationToken));

    return await tcs.Task.ConfigureAwait(false);
}
```

The key properties are:

- all completion paths use `TrySet*`
- the producer receives the cancellation token and cooperatively stops its work
- the producer invokes the cancellation callback only after it has reached its documented terminal state
- `TrySetCanceled(cancellationToken)` preserves cancellation identity for the awaiting caller
- the returned subscription detaches callbacks after the acknowledged terminal result
- continuations are scheduled asynchronously rather than inlined into the producer callback

`CancellationToken.IsCancellationRequested` proves that cancellation was requested; it does not prove that the producer terminated. The cancellation callback in this contract is the producer's acknowledgment that it has stopped and will not publish another effect through this operation.

A callback API that cannot accept cancellation or acknowledge termination cannot provide this contract. A bridge over that API may cancel the caller's wait while the underlying operation continues. Model that explicitly as abandonment, define late-callback and side-effect handling, and reserve the cancellation-safe label for producer-acknowledged termination.

Anti-pattern:

```csharp
var tcs = new TaskCompletionSource<string>();

BeginCallbackOperation(
    onSuccess: value => tcs.SetResult(value),
    onError: ex => tcs.SetException(ex));

return await tcs.Task;
```

Why this is weak:

- continuations may inline into the callback path
- duplicate completion paths can throw
- cancellation is undefined
- producer lifetime and task lifetime are only loosely coupled

### `SemaphoreSlim` guard

```csharp
await gate.WaitAsync(cancellationToken).ConfigureAwait(false);
try
{
    await MutateSharedStateAsync(cancellationToken).ConfigureAwait(false);
}
finally
{
    gate.Release();
}
```

Anti-pattern:

```csharp
await gate.WaitAsync(cancellationToken);
await MutateSharedStateAsync(cancellationToken);
gate.Release();
```

Why this is weak:

- exceptions can leak the semaphore count
- cancellation after acquisition can leave cleanup ambiguous
- the bug looks small but can deadlock or stall the whole subsystem

### Bounded channel worker

```csharp
var channel = Channel.CreateBounded<WorkItem>(new BoundedChannelOptions(capacity)
{
    SingleReader = true,
    SingleWriter = false
});

public ValueTask QueueAsync(WorkItem item, CancellationToken cancellationToken) =>
    channel.Writer.WriteAsync(item, cancellationToken);

public async Task RunAsync(CancellationToken cancellationToken)
{
    await foreach (var item in channel.Reader.ReadAllAsync(cancellationToken).ConfigureAwait(false))
    {
        await ProcessAsync(item, cancellationToken).ConfigureAwait(false);
    }
}
```

This is better than spawning detached tasks when the real shape is queued background work.

Anti-pattern:

```csharp
public Task QueueAsync(WorkItem item)
{
    _ = Task.Run(() => ProcessAsync(item));
    return Task.CompletedTask;
}
```

Why this is weak:

- no backpressure
- no authoritative handoff
- no clear shutdown semantics
- exceptions and retries become supervision problems instead of explicit workflow

### Graceful channel shutdown

```csharp
public async Task StopAsync()
{
    _channel.Writer.TryComplete();
    await _worker.ConfigureAwait(false);
}
```

The point is not just to stop writing. It is to make worker completion observable and awaitable.

Anti-pattern:

```csharp
public void Stop()
{
    _stopping = true;
}
```

Why this is weak:

- producers may still enqueue work
- the worker completion is not awaited
- queued items can be stranded silently
- shutdown state is implied instead of contractual

## Static and Lifecycle Validation

Async validation has two required gates. This workflow assumes SDK-style projects targeting .NET 9 or later.

### Gate 1: compiler and analyzer validation

Inspect the repository policy before running or interpreting diagnostics:

- `global.json`
- `.editorconfig` and `.globalconfig`
- `Directory.Build.props` and `Directory.Build.targets`
- affected project files and analyzer package references
- `AnalysisLevel`, `AnalysisMode`, and `SdkAnalysisLevel`
- `TreatWarningsAsErrors`, `CodeAnalysisTreatWarningsAsErrors`, and `NoWarn`

Use the SDK's built-in analyzer ownership for .NET 9+ projects. Preserve an existing package-based analyzer policy and a pinned `AnalysisLevel`, reporting any ownership conflict explicitly.

Run the repository's canonical build. If none is documented, use:

```powershell
dotnet build <solution-or-project> --no-restore
```

Determine the effective enablement state of each focused diagnostic before interpreting build output. Review:

- `CS4014`, `CS1998`, and `CS1996`
- `CA1849`, `CA2012`, `CA2016`, `CA2024`, and `CA2025`
- context-sensitive `CA2007` findings
- ownership-related `CA2000` and `CA2213` findings
- `CA2247` for the wrong options type passed to `TaskCompletionSource<T>`; this narrow rule does not prove that the completion source is otherwise correct
- `CA2261` when `ConfigureAwaitOptions.SuppressThrowing` is used

For each applicable diagnostic, record one of these outcomes:

- enabled and produced no finding;
- enabled and its finding was addressed;
- disabled, suppressed, or excluded by repository policy;
- unavailable in the selected SDK or analyzer package;
- manually inspected because static enforcement was unavailable;
- not applicable, with a concrete reason.

An absent diagnostic is evidence only after its rule is known to be enabled. Build success alone does not prove that every focused rule executed.

If configured coverage is uncertain, run this separately and label it as an additional diagnostic build, not the repository's configured policy:

```powershell
dotnet build <solution-or-project> --no-restore -p:AnalysisLevel=latest-Recommended
```

This diagnostic build enables the selected recommended profile; it does not guarantee that every focused rule above is included. Re-evaluate each rule's effective state after the build.

Optionally check configured, fixable analyzer findings:

```powershell
dotnet format <solution-or-project> analyzers --verify-no-changes --no-restore
```

Classify each relevant finding as fixed, tracked, intentionally suppressed with a concrete reason, or pre-existing and unaffected. Report the exact commands, effective rule states, and results. Claim analyzer cleanliness only for rules demonstrated to be enabled and executed.

### Gate 2: lifecycle validation

For every affected asynchronous operation, establish and test:

- who starts it and who owns its terminal completion
- how success, failure, and cancellation are reported
- whether cancellation stops the operation, stops only the wait, or does both
- how a producer acknowledges cancellation and completes cleanup
- whether work, callbacks, side effects, or exceptions can remain active after the caller resumes
- which resource is owned and disposed; ordinary `Task` instances generally are not the owned resource
- whether continuations can run inline
- whether each `ValueTask` is consumed once or converted once to `Task`
- how early async-stream termination performs cleanup

Exercise success, fault, cancellation, timeout, disposal, and relevant races. An analyzer can identify a suspicious source pattern; it cannot prove task completion, producer termination, cleanup, or race safety.

These gates encode a common thread in primary async guidance: use task-returning APIs for composability and testability, keep cancellation cooperative and explicit, reason from task and continuation lifecycles, and make early termination clean up owned state. Jeffrey Richter's `AsyncEnumerator` is historical context for those lifecycle principles, not current `IAsyncEnumerable<T>` API guidance.

## Testing Async Code

Minimum meaningful async tests usually include:

- cancellation during a blocked await
- timeout while idle
- continued success while actively streaming
- EOF without expected protocol terminator
- disposal after failure
- duplicate-start race
- retry attempt linkage

Build meaningful tests that:

- assert the documented terminal state and visible effects;
- preserve asynchronous control over real async edges; and
- exercise applicable cancellation and EOF paths.

For production review, also ask whether tests can deterministically force:

- delayed completion
- blocked read
- mid-stream cancellation
- duplicate completion race
- shutdown during queued work

Test doubles for async systems should help answer contract questions, not hide them. Prefer fakes that can:

- delay completion until the test allows it
- block reads until cancellation is requested
- emit partial output and then EOF
- race two completion paths on purpose
- record whether cleanup and disposal were actually awaited

## Review Checklist

Use this in code review:

- Is `Task`/`ValueTask`/`IAsyncEnumerable` the right primitive?
- Is cancellation passed into the actual awaited operation?
- Are sync probes avoided inside async loops?
- Is `ConfigureAwait` policy appropriate for the layer?
- Are cleanup and disposal correct on all exit paths?
- Are timeout and retry semantics explicit?
- Can duplicate work or duplicate visible output occur?
- Do tests cover cancellation, EOF, retry, and concurrency?

## Symptom To Suspect Mapping

Use this when the failure report is vague.

### "It hung"

Suspect:

- blocked I/O without cancellation passed into the real await
- timeout applied to the caller but not the underlying operation
- queue worker stopped draining
- continuation waiting on a context that is never resumed

### "It completed twice"

Suspect:

- duplicate ingress
- retry without attempt identity
- multiple `TaskCompletionSource<T>` completion paths
- both timeout and success path writing visible output

### "The timeout fired but the system kept doing work"

Suspect:

- timeout bounded only the wait
- underlying work had no linked cancellation
- race-based timeout abandoned the task without supervision

### "The wrong ambient value showed up after await"

Suspect:

- incorrect assumptions about `ExecutionContext`
- shared mutable state rather than context-flow issue
- hidden callback crossing a boundary that was not modeled

### "UI access failed after refactor"

Suspect:

- library rules applied inside UI-affine code
- `ConfigureAwait(false)` introduced across a UI boundary without isolating the boundary first

## Incident Playbook

When async behavior is broken in production, work in this order:

1. Identify the ingress.
2. Identify the canonical operation or attempt id.
3. Determine whether the failure is:
   - start failure
   - completion failure
   - cancellation failure
   - timeout attribution failure
   - duplicate visibility failure
4. Determine whether the underlying work actually stopped.
5. Determine whether cleanup ran.
6. Reproduce with forced delay, cancellation, disconnect, or duplicate start.
7. Patch the contract before patching the syntax.

The most common async incident mistake is patching the await site while leaving identity, timeout, or ownership undefined.

## Runtime Semantics

- An async method begins executing synchronously and suspends only when it reaches an incomplete await; `async` does not create a thread by itself.
- `Task.Run` schedules work on the thread pool and is appropriate for CPU-bound application work when that boundary is intentional; it does not make blocking I/O scalable.
- `ConfigureAwait(false)` controls `SynchronizationContext` and `TaskScheduler` capture. `ExecutionContext` state such as `AsyncLocal` flows independently.
- `ValueTask` is a constrained performance primitive. Consume an instance once, or convert it once to `Task` when task-like multi-consumer semantics are required.
- Analyzer output supplies review evidence; behavioral tests prove cancellation, concurrency, retry, and cleanup contracts.
- Fire-and-forget work requires explicit ownership, exception observation, shutdown behavior, and visibility.
- `SemaphoreSlim` provides an asynchronous gate; queues and schedulers own work lifecycles.
- `TaskCompletionSource<T>` represents completion of externally owned work; it does not schedule or queue that work.

## Primary Sources

Use these first when in doubt:

- Microsoft Learn: `StreamReader.EndOfStream` remarks
- Microsoft Learn: `TextReader.ReadLineAsync(CancellationToken)`
- Microsoft Learn: async return types and async streams guidance
- Microsoft Learn: `IAsyncDisposable` / `await using`
- Stephen Toub's `ConfigureAwait FAQ` on .NET Blog

Concrete references:

- `https://learn.microsoft.com/en-us/dotnet/api/system.io.streamreader.endofstream`
- `https://learn.microsoft.com/en-us/dotnet/api/system.io.textreader.readlineasync`
- `https://learn.microsoft.com/en-us/dotnet/csharp/asynchronous-programming/async-return-types`
- `https://learn.microsoft.com/en-us/dotnet/csharp/asynchronous-programming/generate-consume-asynchronous-stream`
- `https://learn.microsoft.com/en-us/dotnet/api/system.iasyncdisposable.disposeasync`
- `https://learn.microsoft.com/en-us/dotnet/standard/garbage-collection/implementing-disposeasync`
- `https://learn.microsoft.com/en-us/dotnet/core/extensions/channels`
- `https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.taskcreationoptions`
- `https://learn.microsoft.com/en-us/dotnet/core/project-sdk/msbuild-props`
- `https://learn.microsoft.com/en-us/dotnet/fundamentals/code-analysis/configuration-files`
- `https://learn.microsoft.com/en-us/dotnet/core/install/upgrade`
- `https://learn.microsoft.com/en-us/dotnet/fundamentals/code-analysis/quality-rules/ca2247`
- `https://learn.microsoft.com/en-us/archive/msdn-magazine/2013/march/async-await-best-practices-in-asynchronous-programming`
- `https://blog.stephencleary.com/2022/02/cancellation-1-overview.html`
- `https://blog.stephencleary.com/2023/11/configureawait-in-net-8.html`
- `https://devblogs.microsoft.com/premier-developer/recommended-patterns-for-cancellationtoken/`
- `https://devblogs.microsoft.com/dotnet/configureawait-faq/`
- `https://devblogs.microsoft.com/dotnet/executioncontext-vs-synchronizationcontext/`
- `https://devblogs.microsoft.com/dotnet/understanding-the-whys-whats-and-whens-of-valuetask/`
- `https://devblogs.microsoft.com/dotnet/how-do-i-cancel-non-cancelable-async-operations/`
- `https://devblogs.microsoft.com/dotnet/dont-forget-to-complete-your-tasks/`
- `https://codeblog.jonskeet.uk/category/eduasync/`
- `https://learn.microsoft.com/en-us/archive/msdn-magazine/2007/november/concurrent-affairs-simplified-apm-with-csharp`
