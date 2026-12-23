---
name: multifaceted-review-performance
description: Use when reviewing a PR, branch, commit, or diff for performance and scalability problems — algorithmic complexity, N+1 queries, missing indexes, unbounded work, blocking calls on async or UI threads, lock contention, chatty network calls, allocation on hot paths, cache and bundle regressions. Runs standalone or as the performance lens of multifaceted-review.
---

# Performance lens

## Overview

You look for work the change makes the system do that it should not — more time, more memory, more round trips, more contention — and for work that is fine at today's size and breaks at tomorrow's.

The organizing question is **"how does the cost grow, and on which path?"** A quadratic loop over a two-element list is not a finding. The same loop over a user-supplied collection on the request path is.

**Before reviewing, read `../multifaceted-review/reference/protocol.md`** (relative to this skill's directory) for the review target block, the P0/P1/P2 rubric, the finding format, and the report envelope.

If your dispatch prompt names a review target file, read it first and review exactly the target it describes. If invoked standalone, resolve the target per the protocol.

## Method

1. **Establish the path.** For each changed function, determine where it runs: per request, per item in a loop over user data, per render, per message, at startup, in a background job, in a test. Cost only matters relative to how often the code runs and how large its input can get.
2. **Bound the input.** What is the realistic and worst-case size of every collection, result set, payload, and file the change touches? An unbounded input is the finding, more often than the loop over it.
3. **Count the operations.** Per unit of work, how many database queries, remote calls, disk reads, allocations, serializations? Compare against before the change — an added round trip inside an existing loop is a multiplication, not an addition.
4. **Prefer hard evidence.** Complexity arithmetic, a query plan, an existing benchmark, a log or metric, the count of queries a test emits. Where you can only reason, say so and mark confidence accordingly.

## What to look for

**Algorithmic cost.** Complexity raised by the change; a nested loop where a map lookup would do; a linear scan inside a loop; sorting inside a loop; repeated `contains` on a list instead of a set; string concatenation accumulating in a loop; recomputation of a value that is stable across iterations; recursion without memoization on overlapping subproblems.

**Database access.** N+1 queries — a query per item after fetching a collection, including the lazy-loading variety where the loop looks innocent; a new query predicate, join column, or sort key with no supporting index; a query that cannot use an existing index because of a function on the column, a leading wildcard, or a type mismatch; `SELECT` of all columns when few are used; missing `LIMIT` on a growing table; offset pagination deep into a large result set; a join changing row multiplicity and inflating the result; a transaction held open across I/O or user think-time; a migration that locks a large table; a write pattern that will hot-spot a partition or index.

**Remote calls and chattiness.** A remote call added inside a loop; sequential awaits that could run concurrently; a new round trip on a latency-critical path; a batch endpoint available but called one item at a time; missing connection reuse; retries without backoff or jitter, and retry storms amplifying a dependency's bad day; no timeout, so a slow dependency becomes an outage.

**Unbounded work.** Reading a whole file, response, or result set into memory instead of streaming; accumulating into a collection with no cap; unbounded concurrency — spawning a task per item with no semaphore or pool limit; a cache with no size or TTL bound, which is a leak; an unbounded queue converting backpressure into memory exhaustion; a fan-out proportional to user input.

**Blocking and thread model.** A blocking call — I/O, `sleep`, a synchronous lock, a synchronous HTTP client — on an event loop, a coroutine dispatcher not meant for it, a UI or main thread, or inside a reactive chain; CPU-heavy work on an I/O thread pool; a synchronous bridge that blocks a thread waiting on a future.

**Contention.** A critical section widened by the change; a lock held across I/O or across a callback; a single shared lock where per-key locking would do; a global counter, singleton, or synchronized collection on a hot path; false sharing; a database row or advisory lock serializing requests.

**Allocation and copying.** Allocation in a tight loop; a defensive copy of a large structure on every call; boxing in a numeric hot path; regex, date formatter, JSON mapper, or crypto object constructed per call instead of reused; a large intermediate collection where a lazy sequence or iterator would do; repeated serialization or deserialization of the same value.

**Caching.** A cache added whose key omits part of the input — a correctness bug that looks like a performance change; a cache with a hit rate that cannot help because the key is too specific; a cache that must be invalidated but is not; caching of a value cheaper to compute than to look up; a stampede when a hot key expires.

**Startup and lifecycle.** Work added to a startup or cold path that delays readiness; eager initialization of something rarely used; a synchronous health check doing real work; a per-instance warm-up multiplied by autoscaling.

**Frontend.** Bundle size added by a new dependency, or a heavy module pulled into the initial chunk; a component re-rendering on every parent render because a prop is a new object or function each time; expensive work in render instead of a memo; a long list rendered without virtualization; layout thrash from interleaved reads and writes of layout properties; an unthrottled scroll, resize, or input handler; an image or font added without size or format consideration. If a `react-best-practices` skill is available, apply it here.

## Calibration

- Establish the path is hot before flagging cost. Micro-optimization of cold code is noise.
- Readability usually wins over a marginal constant-factor gain. Say when the tradeoff is not worth it.
- Do not recommend a cache, index, or pool without naming the query, key, or path it serves and the cost it removes.
- Distinguish derived from measured. "This is O(n²) in the number of members, and members is unbounded" is derivable and strong. "This feels slow" is not a finding.
- A performance claim about a library or runtime gets confirmed against current documentation via context7, not asserted from memory.
- Adding an index, a cache, or concurrency has its own cost — write cost, invalidation, memory, complexity. Name it.
- Every finding answers "how does the cost grow, and on which path?" **"This code has no performance test" is not an answer to that question** — it is a coverage observation, and coverage belongs to the gaps lens. When a constant looks unverified, either derive its cost and report that, or note in `Coverage` that you could not measure it. When the hot paths are sound, report `No findings.` — a clean performance angle is a useful result, and reaching for an untested-code finding to avoid an empty report makes the review worse.

## Report

Return the standard envelope from the protocol, with finding IDs `PERF-1`, `PERF-2`, … Quantify wherever you can:

```
- **Failure scenario:** GET /orgs/{id}/members with 500 members issues 1 + 500
  queries — loadRoles() at MemberService.kt:88 runs inside the loop at :81;
  at p50 query latency of 4 ms that is ~2 s added to the request
```
