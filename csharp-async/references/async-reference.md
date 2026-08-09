# Async Reference

## Purpose

Use this reference when the async behavior is non-trivial or when a code review needs stronger reasoning than "it compiles" or "the warning is gone."

For contested async questions, prefer this reasoning order:

1. official .NET / Microsoft Learn contract
2. Stephen Toub runtime explanation
3. simplest architecture that preserves the contract
4. operational evidence that the contract can be debugged at 2 AM

## Improvement Plan, Findings, And Beliefs

This reference was expanded in response to a skeptic challenge: a shallow async rule sheet is dangerous because it invites cargo cult behavior. The correct response is not to remove guidance. The correct response is to make the guidance boundary-aware, contract-aware, and operationally defensible.

### Findings

- simplistic async rules fail most often at boundaries between UI code, server code, library code, and worker code
- many production async bugs are really identity, timeout, retry, or cleanup bugs
- developers often confuse:
  - timing out the wait
  - canceling the work
  - abandoning the work
- ambient context bugs are routinely misdiagnosed as `ConfigureAwait` bugs
- detached tasks and ad hoc queueing create hidden ownership and observability failures

### Beliefs

- async guidance must optimize for correctness first, then simplicity
- simplicity is still a requirement, but not if it erases real semantics
- every meaningful async recommendation should answer:
  - what starts the work
  - what stops the work
  - what identifies the work
  - what makes the work visible
  - how the work is debugged when it goes wrong
- examples matter because async errors often hide inside code that looks superficially reasonable

### Plan Shape

This reference therefore aims to:

1. define the contract before the primitive
2. separate host-model rules from universal rules
3. distinguish heuristic guidance from hard runtime truth
4. include patterns and anti-patterns, not just statements
5. include observability and incident response guidance, not just coding guidance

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

If you cannot defend `ValueTask` with measurable or structural reasons, use `Task`.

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

Cancellation must be pushed into the awaited operation whenever possible.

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

### Avoid synchronous probes in async loops

Do not use synchronous state checks such as `StreamReader.EndOfStream` in async methods. Microsoft documents that `EndOfStream` may issue a synchronous read if EOF has not yet been observed.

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

Do not leave this ambiguous.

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

Do not cargo-cult this rule. Know which side of the boundary you are on, and do not describe `ConfigureAwait(false)` as a hard thread-switch guarantee.

## Framework Boundary Notes

Async policy changes by host model. State that policy explicitly.

### Library / infrastructure code

- default to not depending on a caller's context
- prefer `ConfigureAwait(false)` unless there is a documented reason not to
- do not assume UI affinity, request affinity, or ambient state ownership

### ASP.NET Core / server code

- there is typically no UI `SynchronizationContext` to get back to
- `ConfigureAwait(false)` is often harmless but less semantically important than in UI apps
- the real risks are blocking I/O, hidden duplicate work, cancellation misuse, and weak observability

### WPF / WinForms / UI code

- UI access is a real context-affinity constraint
- do not blindly apply library rules inside UI event handlers or view-model glue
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

- if the code depends on `AsyncLocal`, tracing scope, or impersonation, do not reason about it only in terms of `ConfigureAwait`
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

Do not collapse these into one concept.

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

Use this only when you are intentionally modeling a race and you have decided what happens to the still-running operation if it loses. Do not treat this as a drop-in timeout primitive.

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
- do not use it as a substitute for durable queueing or distributed locking

Review questions:

- can cancellation happen after acquisition but before state is consistent?
- can an exception path leak the semaphore count?
- is the semaphore protecting shared mutable state or just hiding an architectural problem?

### `TaskCompletionSource<T>`

Use when adapting callback/event-style completion into a task, not as a default control-flow primitive.

Rules:

- prefer `TaskCreationOptions.RunContinuationsAsynchronously`
- make completion single-owner and idempotent
- define what cancellation and timeout mean for the task source
- prefer `TrySetResult` / `TrySetException` / `TrySetCanceled` when multiple completion races are possible
- do not use `TaskCompletionSource<T>` as a queue, scheduler, or general orchestration substitute

Review questions:

- can multiple paths call `SetResult`/`SetException`/`SetCanceled`?
- can continuations run inline and cause reentrancy surprises?
- is the producer lifetime clearly tied to the `TaskCompletionSource<T>` lifetime?

Concrete safe shape:

```csharp
var tcs = new TaskCompletionSource<string>(
    TaskCreationOptions.RunContinuationsAsynchronously);

registration = cancellationToken.Register(() =>
{
    tcs.TrySetCanceled(cancellationToken);
});

try
{
    BeginCallbackOperation(
        onSuccess: value => tcs.TrySetResult(value),
        onError: ex => tcs.TrySetException(ex));

    return await tcs.Task.ConfigureAwait(false);
}
finally
{
    registration.Dispose();
}
```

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

The producer-side decision to return `ValueTask` creates consumer-side rules.

Do not casually:

- await the same `ValueTask` multiple times
- hand it to multiple consumers
- store it for later if task-like semantics are actually needed
- combine it with APIs that assume a reusable `Task`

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

### Safe callback bridge with `TaskCompletionSource<T>`

```csharp
public static async Task<T> FromCallbackAsync<T>(
    Action<Action<T>, Action<Exception>> begin,
    CancellationToken cancellationToken)
{
    var tcs = new TaskCompletionSource<T>(
        TaskCreationOptions.RunContinuationsAsynchronously);

    using var registration = cancellationToken.Register(static state =>
    {
        ((TaskCompletionSource<T>)state!).TrySetCanceled();
    }, tcs);

    begin(
        value => tcs.TrySetResult(value),
        ex => tcs.TrySetException(ex));

    return await tcs.Task.ConfigureAwait(false);
}
```

The key properties are:

- all completion paths use `TrySet*`
- cancellation is wired into the actual task representation
- continuations do not inline unpredictably into the producer callback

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

## Testing Async Code

Minimum meaningful async tests usually include:

- cancellation during a blocked await
- timeout while idle
- continued success while actively streaming
- EOF without expected protocol terminator
- disposal after failure
- duplicate-start race
- retry attempt linkage

Avoid fake tests that:

- only assert a method returned
- replace real async edges with synchronous stubs
- never exercise cancellation or EOF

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

## False Statements To Reject

Reject these in review unless someone can prove a very narrow exception:

- "`async` makes the method run on another thread."
- "`async` makes the method asynchronous even without a meaningful await."
- "`Task.Run` is how we make blocking I/O scalable."
- "`ConfigureAwait(false)` guarantees continuation on a different thread."
- "`ConfigureAwait(false)` prevents `AsyncLocal` from flowing."
- "`ValueTask` is just a faster `Task` and should be preferred."
- "If the analyzer warning is gone, the async bug is fixed."
- "Fire-and-forget is fine as long as we log exceptions somewhere."
- "`SemaphoreSlim` is basically a queue."
- "`TaskCompletionSource<T>` is a convenient scheduler."

Why these are wrong:

- `async` enables suspension at `await`; it does not create a thread by itself.
- `Task.Run` may help responsiveness for CPU-bound work in app code, but it does not remove the scalability cost of synchronous I/O.
- `ConfigureAwait(false)` affects `SynchronizationContext` and `TaskScheduler` capture, not `ExecutionContext` flow such as `AsyncLocal`.
- `ValueTask` is a constrained performance tool, not a universal replacement.
- Analyzer compliance is weaker than behavioral correctness.
- `SemaphoreSlim` gates access; it does not model durable work ownership or queued lifecycle.
- `TaskCompletionSource<T>` models a completion, not a work-dispatch system.

## Specific Microsoft Guidance Worth Remembering

- Stephen Toub's async FAQ: marking a method `async` does not force asynchronous completion, and invocation still begins synchronously.
- Stephen Toub's `ConfigureAwait` FAQ: `ConfigureAwait(false)` does not guarantee leaving the original context if the awaited work is already complete.
- Stephen Toub's `ConfigureAwait` FAQ: `AsyncLocal` flows independently of `ConfigureAwait(false)` because it is part of `ExecutionContext`.
- Microsoft Learn `DisposeAsync` guidance: nonsealed async-disposable types should expose `DisposeAsyncCore()`, and `await using` has its own `ConfigureAwait` guidance.
- Stephen Toub's `ValueTask` guidance: do not await a `ValueTask` multiple times or concurrently; convert to `Task` with `AsTask()` if you need task-like flexibility.
- Microsoft guidance on async streams and `ReadAllAsync` should drive `Channel<T>` consumption decisions, not hand-rolled polling loops.

## Official Sources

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
- `https://learn.microsoft.com/en-us/dotnet/fundamentals/code-analysis/quality-rules/ca2247`
- `https://devblogs.microsoft.com/dotnet/configureawait-faq/`
- `https://devblogs.microsoft.com/dotnet/executioncontext-vs-synchronizationcontext/`
- `https://devblogs.microsoft.com/dotnet/understanding-the-whys-whats-and-whens-of-valuetask/`
