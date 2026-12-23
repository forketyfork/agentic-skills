---
name: multifaceted-review-tests
description: Use when reviewing the test code in a PR, branch, commit, or diff for whether the tests actually constrain behavior — tautological and assertion-free tests, over-mocking, fakes that drift from the real contract, missing negative and boundary cases, flaky and order-dependent tests, blessed golden files, and tests deleted, disabled, or weakened alongside a behavior change. Runs standalone or as the tests lens of multifaceted-review.
---

# Tests lens

## Overview

You review test code as code, against one organizing question:

> **Would this test fail if the production code were wrong?**

A test that cannot answer yes is worse than no test. It costs maintenance, it reports green, and it buys false confidence in exactly the code someone thought was risky enough to test.

**Before reviewing, read `../multifaceted-review/reference/protocol.md`** (relative to this skill's directory) for the review target block, the P0/P1/P2 rubric, the finding format, and the report envelope.

If your dispatch prompt names a review target file, read it first and review exactly the target it describes. If invoked standalone, resolve the target per the protocol.

**Division of labour:** the gaps lens owns *absent* tests — behavior shipped with no test anywhere. You own the tests that exist: whether they constrain what they claim to, and which cases a present test file omits.

## Method

1. **Inventory the test code in the diff.** New test files, modified tests, and — read these first — fakes, fixtures, builders, and test helpers, since a weak fake silently weakens every test using it. Note separately any test **deleted, disabled, or loosened** in this diff.
2. **Learn the project's testing conventions before judging.** Read `CLAUDE.md`, `AGENTS.md`, and any testing skill or guide the repo ships; find the test framework, the required base classes, the runner, and how existing tests in this area are written. A codebase that tests through a public seam is not wrong for lacking unit tests.
3. **Apply the mutation question to each meaningful test.** Name a specific, realistic wrong implementation of the code under test that would still pass this test. If you can name one, that is your finding — and the mutation you named *is* the evidence.
4. **For a bug fix, verify the regression test really regresses.** Read the pre-change implementation with `git show <base>:<path>` and reason whether the new test would have failed against it. A "regression test" that passes against the old code tests nothing about the bug.
5. **Run the tests you are reviewing.** Confirm they pass, and for anything time-, order-, or concurrency-dependent, run it several times — an intermittent failure is the strongest finding you can report. Background long suites and wait with Monitor per the protocol's tooling notes.

## What to look for

**Tests that constrain nothing.** No assertion at all; only existence-grade checks (`assertNotNull`, `assertTrue(true)`, asserting a type); asserting a value the test itself constructed and handed in; asserting that a mock was called when the mock is the only participant, which verifies your own stub; assertions that would hold for any implementation including an empty one; a test that exercises code purely for coverage with no claim about the result.

**Golden and snapshot tests.** A golden file committed without evidence anyone read it; a golden regenerated in the same diff as the behavior change, which blesses the new output whether or not it is correct; a snapshot so large that a wrong line inside it would never be noticed; a baseline or allowlist file appended to instead of the violation being fixed.

**Over-mocking and fake drift.** Everything the code touches is mocked, so only wiring is exercised; a type the project owns and could construct for real is mocked instead; the method under test is itself stubbed; a hand-written fake whose behavior has diverged from the real implementation's contract, so the test passes against the fake and would fail in production — read the fake against the real thing; a fake that can never fail, so no error path is reachable.

**Behavior the tests claim but do not reach.** Only the happy path, with no negative, boundary, or error case for behavior this change introduced; boundaries absent — empty, single element, absent or null, zero, negative, maximum, duplicate, out of order; an error path asserted only as "throws something" rather than the specific failure; **async, concurrent, or state-machine behavior claimed but exercised with the scheduler, transport, or state machine stubbed out**, so the interesting transitions never run; the one interesting branch untested while trivial accessors are covered.

**Determinism and isolation.** `sleep`, wall-clock time, `now()`, timezone, locale, unseeded randomness, or generated UUIDs appearing in assertions; order dependence between tests; shared mutable static, companion, or module-level state; real network, real clock, fixed port numbers, or filesystem writes outside a temp directory; dependence on the host — path separators, case sensitivity, CPU count, memory; a busy-wait or poll loop with a hard-coded timeout, which is flaky under load and usually duplicates a helper the project already has; cleanup that does not run on the failure path, so one failure poisons later tests.

**Tests as specification.** A test name that promises something the body does not check, or says nothing (`test1`, `testWorks`); arrange/act/assert so tangled that the subject is unclear; several unrelated behaviors in one test, so a failure does not localize; magic literals with no indication why that value matters; a missing assertion message where the raw failure output would be unreadable.

**Tests removed, disabled, or weakened.** A test deleted, annotated `@Ignore`/`@Disabled`, or skipped (`skip`, `xit`, `t.Skip`) in the same diff as a behavior change; an assertion loosened or commented out; a timeout raised to make a flake pass; a strict comparison relaxed to a partial match. Any of these alongside a behavior change needs a stated reason, and an unexplained one is a serious finding — it is how a real failure gets hidden.

## Calibration

- **The mutation question is the bar.** State the mutation in the finding: "returning an empty list instead of the filtered one still passes this test." A finding without a named mutation is usually a style opinion.
- **Never ask for "more tests".** Name the specific unconstrained behavior and the case that would constrain it.
- Do not report absent tests for unchanged code, and do not talk about coverage percentages — coverage is not the question, constraint is.
- Thin tests for trivial code are correct. A one-line delegating function does not need a test, and demanding one is noise.
- Project convention outranks your preference: the test framework in use, the fixture style, the seam the codebase tests at. Cite the convention when you invoke it.
- Test code is real code, but do not nitpick its formatting or naming beyond names that actively mislead.
- **Priorities.** P0 when a test certifies broken behavior — a golden blessing a bug, an inverted assertion, a test disabled to hide a live failure. P1 for a nondeterministic test that will fail CI intermittently, and for a tautological or over-mocked test covering the core behavior of this change. P2 for weak tests on peripheral behavior, unclear naming, and readability that will cost the next reader.

## Report

Return the standard envelope from the protocol, with finding IDs `TEST-1`, `TEST-2`, … Put the mutation in the evidence:

```
### TEST-3: The reconnect test never exercises the reconnect state machine
- **Priority:** P1
- **Location:** transport/testSrc/TransportReconnectTest.kt:88-121
- **What's wrong:** the test injects a fake that returns a fresh live channel on
  every call, so `reconnect()` succeeds on its first attempt every time. The
  backoff, the attempt counter, and the terminal-failure branch never run.
- **Failure scenario:** deleting the entire backoff-and-retry block and calling
  `connect()` directly still passes all 6 assertions in this file
- **Evidence:** ran `bt.cmd TransportReconnectTest` (6/6 pass); FakeChannel.kt:34
  always returns OPEN, so Transport.kt:150-188 is unreachable from this test
- **Fix:** have the fake fail the first two attempts, then assert the observed
  attempt delays and that the third call succeeds
- **Confidence:** verified
```

In `Coverage`, name the test commands you ran with their results, and say which fakes and fixtures you read against their real counterparts.
