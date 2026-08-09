---
name: csharp-async
description: Production C# and .NET asynchronous design, implementation, debugging, and review. Use when working with Task, ValueTask, IAsyncEnumerable, CancellationToken, async disposal, stream and SSE readers, timeout and retry behavior, or ambiguous concurrency and cancellation semantics in async code.
---

# C# Async

## Overview

Use this skill to make async behavior explicit and defensible. Treat async code as a contract problem first: define ownership of cancellation, completion, buffering, retries, concurrency, and context capture before changing syntax.

Read [references/async-reference.md](references/async-reference.md) when the task involves stream readers, cancellation edge cases, `ValueTask`, `IAsyncEnumerable`, `IAsyncDisposable`, `Channel<T>`, `TaskCompletionSource<T>`, or library-vs-application async policy.

This skill is intentionally denser than a normal rule sheet. Async failures are usually not local syntax bugs; they are boundary and contract bugs. Use the reference as a compact field manual, not a glossary.

This skill is not a slogan generator. If a rule seems universal, assume it is incomplete until you identify the boundary, host model, failure semantics, and operational consequences.

If the async claim is contested, ground it in this order:

1. Microsoft / .NET contract
2. Stephen Toub runtime explanation
3. simplest architecture that preserves the contract
4. operational evidence that proves the contract under failure

Use this review order for hard async problems:

1. Runtime semantics lens: what actually happens across awaits, continuations, and context flow.
2. Simplicity lens: remove fake async, needless abstraction, and disguised blocking.
3. Operations lens: prove cancellation, timeout, retry, shutdown, and observability behavior.

## Core Beliefs

- Async bugs are usually contract bugs, not syntax bugs.
- Primitive choice is architecture, not decoration.
- Timeout, cancellation, retry, cleanup, and visibility are separate concerns.
- Simpler code wins only if it preserves the real contract.
- Analyzer compliance is weaker than behavioral correctness.
- A pattern is not production-ready unless it is observable and testable under failure.

## Skeptic Guardrails

Apply these checks before recommending a pattern:

- Is this a real rule, or a context-specific heuristic?
- Does this recommendation change semantics, or only style?
- Would this advice still hold in UI code, server code, and library code?
- Can the failure still be diagnosed after the change?
- Are we fixing the contract, or only moving the await around?

## Quick Rejects

Reject these statements unless the code proves otherwise:

- "`async` means another thread."
- "`ConfigureAwait(false)` guarantees a thread switch."
- "`Task.Run` fixes blocking I/O."
- "`ValueTask` is a better default than `Task`."
- "The warning is gone, so the async bug is fixed."

## Workflow

### 1. Classify the async boundary

Decide what kind of async path you are touching:

- request/response: one result, one completion
- streaming: zero-many results until completion or cancellation
- background pipeline: queued or detached work
- hot path library code: allocation sensitivity matters

Identify who owns:

- cancellation
- timeout policy
- retry policy
- context affinity
- duplicate-start protection
- result visibility

If those are not explicit in the code or docs, fix that first.

For every stateful async resource, define its supported operation protocol:

- assign one owner, or explicitly name the allowed set of owners
- list the operation combinations that may execute concurrently
- serialize operation combinations that are not declared concurrent
- define lifecycle states such as `Active`, `Stopping`, and `Disposed`
- atomically close admission when shutdown begins
- complete or cancel and observe admitted work before releasing the resource
- release the underlying resource exactly once

### 2. Choose the right primitive

Use this decision matrix:

- `Task`: default for one operation, one completion, ordinary async work.
- `ValueTask`: only for hot paths with frequent synchronous completion or pooling-sensitive internals.
- `IAsyncEnumerable<T>`: pull-based async streaming where the consumer observes incremental results.
- `Channel<T>` or queue: producer-consumer decoupling, bounded background pipelines, backpressure.
- `TaskCompletionSource<T>`: adapt external callbacks or events into task completion, not general workflow orchestration.
- `SemaphoreSlim`: async gate for local concurrency control, not a durable scheduler or distributed lock.

If primitive choice is fuzzy, default to the simpler primitive and document why.

Read the reference sections before choosing:

- `ValueTask` and `Task` return types
- `Channel<T>`
- `TaskCompletionSource<T>`
- `ExecutionContext` / `SynchronizationContext` / `TaskScheduler`
- framework boundary notes

### 3. Enforce async correctness rules

Apply these rules unless the codebase has a stronger documented policy:

- Do not call `.Result`, `.Wait()`, or `.GetAwaiter().GetResult()` in async flows.
- Do not use `async void` except for event handlers.
- Do not probe synchronous state in async loops when the API can complete asynchronously. Example: avoid `reader.EndOfStream` in async methods; read until `ReadLineAsync(...)` returns `null`.
- Pass `CancellationToken` into the actual async operation when an overload exists; do not only check the token between awaits.
- Use `await using` for `IAsyncDisposable`.
- Give the first `IAsyncDisposable.DisposeAsync()` caller ownership of cleanup and require that caller to await it. Complete later calls synchronously and successfully, and invoke the underlying disposer exactly once.
- Publish the transition to `Stopping` or `Disposed` before invoking underlying cleanup so instance methods observe the lifecycle change immediately.
- Use synchronization to publish state, release it, and then invoke user, provider, enumerator, or other external cleanup. Async calls can execute synchronously before returning an incomplete awaitable.
- Consume each underlying `ValueTask` exactly once. Convert it once to `Task` when a separate documented contract requires multiple completion observers.
- Represent coordinated multi-caller shutdown with a separately named `Task`-based close operation or completion property while preserving `IAsyncDisposable` repeated-call semantics.
- In library/infrastructure code, prefer `ConfigureAwait(false)` unless the code must resume on a captured context.
- For `TaskCompletionSource<T>`, prefer `TaskCreationOptions.RunContinuationsAsynchronously`.
- For `SemaphoreSlim`, always `Release()` in `finally`.
- Treat fire-and-forget as an architectural decision with explicit exception and shutdown handling.

If the code relies on ambient state, logging scope, tracing, impersonation, or `AsyncLocal`, read the ambient-context section in the reference before making changes.

### 4. Handle streaming deliberately

For stream readers, SSE, and line-based protocols:

- Read until the async API returns end-of-stream.
- Pass cancellation into the read itself if supported.
- Give each `IAsyncEnumerator<T>` one consumer. Have that consumer await each `MoveNextAsync()` before inspecting `Current` or requesting the next item.
- Define the handoff from an in-flight move to disposal: signal the bound cancellation source when needed, observe the move's terminal result, and then let the owner await disposal.
- Decide how partial buffered data is handled if the stream ends without a final separator.
- Separate EOF from protocol completion. A stream can end cleanly without delivering the completion frame you expected.
- Make timeout semantics activity-aware when streaming long model responses. Idle timeout and total timeout are different contracts.

If a stream is user-visible or billable, force explicit answers to:

- What counts as progress?
- What counts as completion?
- What happens to partial buffered output on EOF?
- What state transition happens on cancellation, timeout, or disconnect?

Read the concrete stream patterns in the reference before implementing line readers, SSE consumers, or model-output streaming.

### 5. Review concurrency and failure semantics

Before shipping, check:

- Can two callers start the same logical work twice?
- Can cancellation leave shared state half-updated?
- Can retries duplicate visible output or double-bill upstream work?
- Are exceptions propagated as typed failures or hidden in logs?
- Does async cleanup run on every exit path?
- Can multiple completion paths race each other?
- Is duplicate-start protection needed because this work is visible, persisted, or expensive?

If the answer to the last question is yes, check idempotency, lineage, and retry contracts explicitly.

Also require explicit observability fields for async incidents:

- operation id
- attempt id
- cancellation source
- timeout kind
- retry lineage
- stream termination cause

### 6. Test the real async contract

Test behavior, not just syntax:

- cancellation during in-flight await
- EOF without terminator
- timeout vs active streaming
- duplicate-start rejection
- retry lineage or idempotency rules
- disposal under failure
- synchronous and asynchronous disposal failure observed by the first caller
- repeated and concurrent disposal invokes underlying cleanup once while later calls complete synchronously and successfully
- lifecycle state prevents new resource use from the moment disposal begins, including while cleanup is incomplete
- each stateful resource has one documented owner and only its declared operation combinations overlap
- shutdown closes admission, observes admitted work, and then releases the resource
- callback or continuation reentrancy if `TaskCompletionSource<T>` is involved
- semaphore release on exception and cancellation paths
- background worker shutdown/drain behavior if channels or detached work are involved

If a test only proves that a method returned, it is probably not testing the async contract deeply enough.

## Redesign Triggers

Stop patching and redesign when any of these are true:

- the proposed fix is `Task.Run` around blocking I/O
- two async paths can emit the same visible or persisted result
- retry semantics exist but attempt identity is unclear
- cancellation is being added without a defined cleanup and ownership contract
- a semaphore is being used to paper over missing queue or scheduler architecture

## Review Modes

### Implementation mode

Use this mode when writing or patching async code:

- classify the boundary
- pick the primitive
- wire cancellation into the real await
- make timeout/retry/disposal explicit
- add the missing test that proves the contract

### Review mode

Use this mode when auditing existing async code:

- find sync-over-async
- find missing token propagation
- find fake async built on blocking I/O or `Task.Run`
- find hidden duplicate work
- find streaming code that conflates EOF with success
- find ambient-context assumptions that are described incorrectly
- find tests that never exercise cancellation, timeout, or concurrency

### Triage mode

Use this mode when async behavior is already failing in production:

- identify the ingress and ownership boundary
- identify visible side effects and duplicate-write risks
- reproduce with forced delay, cancellation, or disconnect
- inspect whether the failure is contract, primitive-choice, or architecture
- patch the contract first, then the implementation details
