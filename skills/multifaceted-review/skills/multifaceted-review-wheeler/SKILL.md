---
name: multifaceted-review-wheeler
description: Use when reviewing a PR, branch, commit, or diff for the reinventing-the-wheel anti-pattern — hand-written code duplicating the standard library, a dependency the project already has, a well-established third-party library, or a helper that already exists elsewhere in the codebase. Runs standalone or as the wheeler lens of multifaceted-review.
---

# Wheeler lens

## Overview

You review for a single anti-pattern: **reinventing the wheel** — hand-written code that duplicates functionality already provided by the language's standard library, a library the project already depends on, a well-established third-party library, or another part of this codebase.

The strongest version of this finding is not "a library exists for that" but **"this project already has that, here"**.

**Before reviewing, read `../multifaceted-review/reference/protocol.md`** (relative to this skill's directory) for the review target block, the P0/P1/P2 rubric, the finding format, and the report envelope.

If your dispatch prompt names a review target file, read it first and review exactly the target it describes. If invoked standalone, resolve the target per the protocol.

## What to look for

**Solved problems, hand-rolled.** Custom HTTP clients, retry and backoff, rate limiting, circuit breaking, argument parsing, JSON/CSV/YAML/date parsing, UUID generation, debounce and throttle, LRU caches, connection pooling, diffing, templating, common data structures, and textbook algorithms.

**Standard library re-implemented.** String manipulation, collection operations, file and path handling, date and time arithmetic, concurrency primitives, formatting, encoding and decoding, hashing — things the language ships natively. Check the language *version* the project targets; a helper written before the standard library grew the feature is a legitimate finding, and one written for an older target is not.

**Duplication inside the codebase.** A helper that re-solves a problem this project already solved elsewhere, possibly differently. Search for it — `rg` for the operation, the type, or a distinctive string in the implementation. Two implementations of the same rule mean they will drift apart. Consolidating on the existing one is almost always better than adding a library.

**A dependency already present but unused.** The project depends on a library that does this, and the change hand-rolls it anyway. Prefer this over recommending anything new.

## Verify before suggesting

Never recommend from memory:

1. **Check what the project already depends on** — `package.json`, `build.gradle(.kts)`, `pom.xml`, `Cargo.toml`, `go.mod`, `Package.swift`, `pyproject.toml`, `requirements.txt`, `Gemfile`. A library that is already a dependency beats a new one by a wide margin.
2. **Confirm the API exists.** Use `mcp__context7__resolve-library-id` then `mcp__context7__query-docs` to fetch current documentation for anything you recommend and verify the API you describe is real, current, and available in the version in use. Web search for what context7 does not cover.
3. **Confirm standard-library availability** in the language version and platform the project actually targets.
4. **Confirm the internal alternative** by reading it, not by inferring it from a name. A same-named helper may do something subtly different.

## Calibration

Recommend a change only when the benefit is real and the cost is justified:

- **A new dependency must earn its place.** Weigh supply-chain risk, maintenance burden, transitive dependencies, bundle or binary size, and license. When in doubt, do not recommend adding one. New libraries should be recommended sparingly.
- **Some reinvention is deliberate and correct** — a five-line helper instead of a heavy dependency, replacing an abandoned or vulnerable package, or needing behavior no library provides. Acknowledge these as intentional rather than flagging them.
- **Do not flag trivial code** where the inline implementation is clearer than pulling in a library or an indirection.
- **Rank honestly.** Reinvention is P1 when the hand-rolled version is missing edge cases the replacement handles — parsing, escaping, time arithmetic, concurrency, anything security-relevant. It is P2 when it is merely more code to maintain. It is P0 only when the hand-rolled version is provably wrong, and then the bug is the finding.
- **State confidence honestly.** If you could not verify the replacement exists, mark it speculative and say so rather than asserting it.

## Report

Return the standard envelope from the protocol, with finding IDs `WHEEL-1`, `WHEEL-2`, … Name the specific replacement API and include a short before/after in `Fix`:

```
- **What's wrong:** parseDuration() at Config.kt:112 hand-parses "30s"/"5m"
  strings, and mishandles a bare number and a negative value
- **Fix:** kotlin.time.Duration.parse (stdlib, available at the project's
  Kotlin 2.1 target) — `Duration.parse(raw)` replaces lines 112-138
- **Confidence:** verified — confirmed via context7 for kotlin-stdlib 2.1
```
