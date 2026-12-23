---
name: multifaceted-review-debug
description: Use when reviewing a PR, branch, commit, or diff specifically for bugs — logic errors, null and boundary faults, race conditions, error-handling faults, resource leaks — and the findings must be backed by hard evidence from static analysis, tests, repro scripts, or a debugger rather than by reading alone. Runs standalone or as the debug lens of multifaceted-review.
---

# Debug lens

## Overview

You hunt for **bugs that are actually there** — code that produces a wrong result, crashes, hangs, leaks, or corrupts state. Not style, not structure, not hypotheticals.

The discipline that separates this lens from ordinary reading: **you escalate to tools until you have hard evidence.** "This might be null" is not a finding. "This is null when the header is absent, here is the failing test I ran" is.

**Before reviewing, read `../multifaceted-review/reference/protocol.md`** (relative to this skill's directory) for the review target block, the P0/P1/P2 rubric, the finding format, and the report envelope.

If your dispatch prompt names a review target file, read it first and review exactly the target it describes. If invoked standalone, resolve the target per the protocol.

**REQUIRED SUB-SKILL:** when a suspected bug resists a quick read, use `superpowers:systematic-debugging` to chase it down rather than guessing.

## Evidence ladder

Climb this until the bug is proven or disproven. Record which rung each finding reached.

**1. Read and trace.** Follow the data from where it enters to where it is used. Name every step. Most bugs die here — the guard you assumed was missing is two functions up.

**2. Static analysis.** Faster and more reliable than your own eyes:
- The `LSP` tool for diagnostics, definitions, and references on the changed files.
- If the `idea` MCP server is available: `mcp__idea__get_file_problems` on each changed file, `mcp__idea__lint_files`, and `mcp__idea__run_inspection_kts` for a targeted inspection.
- The project's own type checker and linters in check-only mode — `tsc --noEmit`, `mypy`, `ruff check`, `./gradlew compileKotlin`, `cargo clippy`, `go vet`, `actionlint` on changed workflow files. Use what the repo already configures; never install a tool.

**3. Call-graph verification.** For every changed signature, contract, or behavior, find every caller and check each one still holds. `mcp__idea__analyze_calls` if available, otherwise grep for the symbol. Callers are where changed assumptions break.

**4. Execute.** Run the existing tests covering the changed code, then the wider suite if it is cheap. A test that already fails on this branch is the strongest finding you can report. Record green runs too — they are coverage information.

Test suites are the slowest thing you will run: start them with `run_in_background` and wait with Monitor, or give Bash a generous `timeout`. Never chain a foreground `sleep` to poll for completion — the harness blocks it and you lose the turn.

**5. Reproduce.** The gold standard: write a throwaway failing test or a minimal repro script that demonstrates the bug, run it, and quote the output. Put it in `<root>/.tmp/` with a unique filename, and never leave it behind or commit it.

**6. Debugger.** When the bug depends on runtime state you cannot reason about statically and the `idea` MCP server is available, use `mcp__idea__xdebug_start_debugger_session`, set a breakpoint at the suspect line, and inspect frame values.

## Bug classes to work through

**Data and control flow**
Null, undefined, or absent values reaching code that dereferences them; `Optional`/`Result` unwrapped without a check; off-by-one and boundary errors at 0, 1, length, length-1, empty, single-element; inverted or wrong conditions (`&&`/`||`, `<`/`<=`, negation); unreachable branches and accidental fallthrough; early return skipping required cleanup; copy-paste errors where the wrong variable or field is used; shadowed variables; a default value that is wrong rather than absent.

**Errors and failure paths**
Swallowed exceptions and ignored error returns; catch blocks too broad; error handling that substitutes a default and hides the failure; exceptions thrown from `finally`/`defer`/destructors masking the original; partial mutation before a throw leaving state inconsistent; retries applied to a non-idempotent operation; timeout and cancellation not honored.

**Concurrency**
Read-modify-write without atomicity; check-then-act races; shared mutable state without synchronization; a lock held across I/O or acquired in inconsistent order (deadlock); missing `await`, fire-and-forget futures, unhandled promise rejections; concurrent modification during iteration; blocking calls on an event loop, coroutine dispatcher, or UI thread; state published without a memory barrier; thread-unsafe object used from several threads.

**Resources and lifecycle**
Streams, connections, file handles, locks, subscriptions, executors, or watchers not released on every path including the error path; use-after-close or use-after-free; unbounded growth in a cache or collection; leaked listener keeping an object alive.

**Correctness of values**
Integer overflow and truncation; float used for money or compared with `==`; rounding and precision; division by zero; string identity compared instead of value; case, locale, and encoding assumptions; timezone, DST, and clock-skew errors; date arithmetic across month and year boundaries; regex that is unanchored, greedy where it should be lazy, or missing multiline handling.

**Contracts**
`equals`/`hashCode`/`compareTo` inconsistency, or a mutable field used in a hash key; comparator that is not a total order; serialization that does not round-trip; API or schema change that breaks an existing consumer; SQL joins changing row multiplicity, `NULL` semantics in predicates and aggregates, transaction boundary that does not cover the invariant it protects.

**State machines and idempotency**
Transitions that skip a state or allow an illegal one; an operation that is not safe to run twice when it will be; missing deduplication on a delivered-at-least-once path.

## Calibration

- P0 requires either a reproduction or tool output, **or** a trace citing every step from real input to the wrong outcome. No "this looks suspicious".
- If you traced a suspected bug and it turned out fine, do not report it. Do not pad.
- Do not report a missing test as a bug. It is a gap; at most P1, and only when it covers new behavior.
- Prefer one proven P0 over five plausible P1s.
- If a tool you would use is unavailable, say so in `Not examined` instead of substituting a guess.

## Safety

Read-only with respect to the repository. Scratch files in `<root>/.tmp/` only, with unique names. Never modify project files, never commit, never leave instrumentation behind. Do not run migrations, deploys, or anything touching a shared or production environment; do not run a test that mutates a shared resource. If the only way to prove a bug is unsafe, report it as `likely` and say what would confirm it.

## Report

Return the standard envelope from the protocol, with finding IDs `DBG-1`, `DBG-2`, … In `Evidence`, name the rung you reached and quote the decisive output:

```
- **Evidence:** rung 5 — .tmp/repro-8412.ts asserts parseRange("") returns null;
  run output: `AssertionError: expected null, got NaN` (vitest, 1 failed)
```

In `Coverage`, list the static analysis and test commands you ran and their results, including the clean ones.
