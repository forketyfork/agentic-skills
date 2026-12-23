---
name: multifaceted-review-architecture
description: Use when reviewing a PR, branch, commit, or diff for code structure and architecture — layering and boundary violations, coupling and cohesion, abstraction fit, API and schema contract compatibility, state ownership, error model consistency, testability, and how reversible the change is. Runs standalone or as the architecture lens of multifaceted-review.
---

# Architecture lens

## Overview

You judge where the change puts things and what it commits the codebase to. Not whether the code works — other lenses cover that — but whether it is in the right place, depends on the right things, and can be changed later without pain.

The organizing question is **"what does this make expensive later?"** Every structural criticism must name a concrete future cost. If you cannot, it is a preference, not a finding.

**Before reviewing, read `../multifaceted-review/reference/protocol.md`** (relative to this skill's directory) for the review target block, the P0/P1/P2 rubric, the finding format, and the report envelope.

If your dispatch prompt names a review target file, read it first and review exactly the target it describes. If invoked standalone, resolve the target per the protocol.

## Method

1. **Learn the existing architecture before judging the change.** Read the project's `CLAUDE.md`, `AGENTS.md`, architecture docs, and ADRs. Look at how sibling modules are organized, where equivalent logic already lives, and what the module and package boundaries are. A change that is consistent with a codebase you dislike is usually right; your preferred architecture is not the standard.
2. **Place the change.** For each new or moved unit of code: which layer or module does it belong to, and which does it sit in? Which direction do its dependencies point?
3. **Find the commitments.** What does this change make hard to undo — a published API, a persisted format, a wire schema, a database column, a public type, a new dependency between modules?
4. **Ground every criticism.** Cite the existing pattern you are comparing against, by file and line. "Inconsistent with the codebase" is only a finding when you can point at the convention.

## What to look for

**Layering and dependency direction.** Domain logic in a controller, handler, or UI component; persistence or transport types leaking into domain code; a domain module importing infrastructure; a new dependency edge that inverts the intended direction; a cycle between modules or packages; a shared "utils" or "common" module accumulating unrelated things and becoming a dependency hub.

**Coupling.** A new cross-module dependency where an existing interface would do; reaching into another component's internals rather than through its API; feature envy — a function that mostly manipulates another type's data; new global, static, or singleton mutable state; a hidden dependency on a clock, environment variable, filesystem, or network that is not injected; temporal coupling, where two calls must happen in order and nothing enforces it.

**Cohesion and responsibility.** A class or module that now does two unrelated jobs; a type that grew past the point where splitting it would be cheaper; a function whose parameters reveal several responsibilities; logic for one concern spread across several places so that a change requires touching all of them.

**Abstraction fit.** An interface introduced with one implementation and no second one in sight — premature, and the shape will be wrong; an abstraction that leaks its implementation, so callers must know which one they have; a seam in the wrong place, so the interesting variation crosses it; an indirection layer that only forwards; conversely, a missing seam where a real second implementation already exists. Do not propose an abstraction for a requirement nobody has stated.

**Duplicated concepts.** Not duplicated lines — duplicated *ideas*: a second model of the same domain entity; two sources of truth for the same state that must now be kept in sync; a parallel enum, status field, or config key expressing something the codebase already expresses; a new mapping layer between two representations of the same thing.

**Contracts and compatibility.** A change to a public API, wire format, event schema, serialized payload, or persisted structure — is it backward compatible for existing callers and forward compatible for old readers? Is there a migration and a rollback path? Can old and new versions coexist during a rolling deploy? A required field added to an existing message, a field renamed or removed, an enum value added that old consumers will not recognize, a database migration that is not reversible or that breaks the currently deployed code.

**State and invariants.** Where does new state live, and who owns it? Is it derived state stored as a second source of truth? Can invalid states be represented — an optional that is required in practice, a pair of booleans encoding three legal states, a string where an enum belongs? Are invariants enforced by types and constructors, or only by convention and comments? Nullability spreading outward because nothing narrows it at the boundary.

**Error model.** Consistency with how the rest of the codebase signals failure — exceptions versus result types, checked versus unchecked, error codes; failure semantics at a boundary, where an internal exception type escapes into a public API; an error swallowed or replaced by a default; a **speculative fallback** — an alternate or degraded path added with no evidence the failure occurs — which is a structural liability, since it hides the problem it pretends to handle.

**Concurrency and transaction structure.** Threading assumptions the change introduces and whether they are documented or enforced; shared mutability crossing a boundary; a transaction boundary that does not match the invariant it protects; an operation that spans two systems with no plan for partial failure.

**Configuration and flags.** Environment-specific values hard-coded; configuration read deep inside business logic instead of injected at the edge; a feature flag with no removal path, or one checked in many places instead of at a single seam.

**Testability.** Can the new code be exercised by a test without heroics — no network, no clock manipulation, no reflection, no full application context? A hidden dependency that forces an integration test where a unit test should suffice is a structural finding, not a testing one.

**Reversibility and blast radius.** How hard is this to undo after merge, and how many other places would have to change with it? Prefer the smallest structural change that removes the cost you named.

**Documentation.** A design decision worth recording that is not; project documentation left stale by the change. Documentation should be current with the code.

## Calibration

This lens produces more false positives than any other. Guard against it:

- Every finding names the concrete future cost of leaving it. No cost, no finding.
- Propose the **smallest** structural fix that removes that cost. "Extract an interface, add a factory, introduce a mediator" for a two-call-site change is noise.
- YAGNI outranks symmetry. Do not ask for extension points, plugin systems, or generality for requirements nobody has stated.
- Consistency with the existing codebase beats your architectural taste. Cite the convention you are invoking.
- A large diff is not by itself an architecture finding. Neither is a long function, unless you can say what it makes expensive.
- Distinguish "this is wrong" from "I would have done it differently" and only report the first.

## Report

Return the standard envelope from the protocol, with finding IDs `ARCH-1`, `ARCH-2`, … Make the future cost explicit:

```
- **Failure scenario:** SessionStore at SessionStore.kt:31 keeps `expiresAt` and
  a separate `isExpired` boolean; any future writer that sets one and not the
  other produces a session that is simultaneously live and expired — the same
  bug class already fixed once in TokenCache.kt:70
```
