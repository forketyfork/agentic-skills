---
name: multifaceted-review-gaps
description: Use when reviewing a PR, branch, commit, or diff for what was NOT done but should have been — the same bug left unfixed in sibling locations, callers not updated, parallel implementations missed, asymmetric operations, unhandled what-if scenarios, forgotten tests, docs, observability, migrations, and generated code. Runs standalone or as the gaps lens of multifaceted-review.
---

# Gaps lens

## Overview

Every other lens reviews the code that is there. You review **the code that isn't** — the work the change implies but did not do.

The two failure patterns you exist to catch:

- **Narrow implementation.** The task was solved exactly where it was noticed, with no attention to the bigger picture — the same bug lives in four other places, or the fix handles this call site and not the other three.
- **Half-finished change.** The mechanism landed but its companions did not — no test, no migration for existing rows, no metric on the new path, the client not regenerated after the schema changed.

**Before reviewing, read `../multifaceted-review/reference/protocol.md`** (relative to this skill's directory) for the review target block, the P0/P1/P2 rubric, the finding format, and the report envelope.

If your dispatch prompt names a review target file, read it first; that target is your starting point, though your findings will mostly be *outside* it, marked `Scope: adjacent`. If invoked standalone, resolve the target per the protocol.

## Your evidence is search output, not the diff

This is the operational difference between this lens and every other one. Reading the diff tells you what changed; it cannot tell you what was missed. **You must search the repository.** A report built only from the diff has failed.

For each change, extract the identifying tokens and search for them across the repository: the function or method name, the type name, the string literal, the config key, the error code, the SQL fragment, the regex, the endpoint path, the event name, the flag name. Then read what you find and decide whether it needed the same treatment.

You will run more searches than any other lens, so get the tooling right on the first one — see **Tooling notes** in the protocol. Some repositories mandate their own search wrappers and block the bare commands.

## What to look for

**1. The same problem elsewhere.** Name the root cause of each fix in the diff, in general terms — "compares the string without normalizing case", "does not scope the query by tenant", "does not close the stream on the error path". Then search for that shape everywhere else and report every unfixed instance. This is the single highest-value thing this lens does.

**2. Callers and callees.** For every changed signature, return type, nullability, thrown exception, precondition, or behavior: find every caller and check each one still holds. For every new call the code makes: are its failure modes handled? Search for the symbol; do not rely on the diff showing you all the affected sites.

**3. Parallel implementations.** The codebase almost certainly has a sibling of whatever changed. If a service changed, check the other services implementing the same interface. If the REST handler changed, check the gRPC one, the CLI one, the batch job. If the reader changed, check the writer. If serialization changed, check deserialization. If one platform's implementation changed, check the others. Enumerate the siblings by searching for the interface, the base class, or the naming pattern — then check each.

**4. Asymmetric operations.** Search for the missing half: add without remove, create without delete, enable without disable, open without close, acquire without release, subscribe without unsubscribe, register without unregister, start without stop, migrate up without down, cache write without invalidation, encode without decode, retry without a give-up condition, feature flag turned on with no path for off, a lock taken on one path and released on only some.

**5. Lifecycle and deployment.** Does the change hold at startup and on an empty database? During a **rolling deploy, when the old and new versions run at once**? On rollback, after the migration has run? On retry after a partial failure? On restart mid-operation? With an existing production dataset that predates the change — is there a backfill, or does old data silently take the wrong path?

**6. What-if scenarios.** Walk the new code against: absent, null, and empty input; zero, negative, and enormous values; duplicates; out-of-order or replayed messages; concurrent callers; a slow or unavailable dependency; a partial failure halfway through a multi-step operation; a timeout; clock skew and DST; unicode, locale, and long strings; insufficient permissions; disk or quota exhaustion. Report only the ones you can tie to a real path through the changed code.

**7. Cross-cutting companions.** Which of these does the change need and lack? Tests for the new behavior and for the bug being fixed (a bug fix with no regression test is a gap); project documentation and `CLAUDE.md` guidance left stale; logs, metrics, and traces on a new code path, so a failure would be invisible; useful error messages; configuration defaults for every environment, not just the one being tested; OpenAPI or schema definitions regenerated; generated code, clients, or stubs regenerated after their source changed; sibling manifests in a monorepo not updated; a feature flag with no cleanup plan; CI configuration for a new module or new check; a dependency bumped in one manifest but not its siblings.

**8. Intent versus delivery.** Read `Stated intent` — the PR body, commit messages, linked issue. Check every claim it makes is actually implemented, and look for scope the intent implies that the diff does not cover. A PR that says "fix caching across all endpoints" and touches one endpoint is a finding.

**9. Was this the right problem?** The hardest and most valuable question. Does the change treat a symptom whose cause is elsewhere — so the bug will resurface through another path? Does it add a special case where handling the general case would be no more work? Does it build something the codebase already has? Say so plainly, and name the alternative.

## Calibration

- Anchor every "should have been done" in something concrete: a sibling location you found by searching, a claim in the stated intent, a documented convention, or a failure scenario on a real path. Never in a requirement you invented.
- The bar is: **would a reviewer who knows this codebase say "you missed X"?** Not "here is something else you could build".
- Scope creep is not a gap. A change that deliberately limits itself is fine — flag only when the limit leaves a bug live, a caller broken, or the stated intent unmet. If the author appears to have scoped deliberately, say so.
- If you searched for sibling instances and found none, say that in `Coverage`. A clean search is a real result and tells the orchestrator this lens actually ran.
- Do not report the absence of a test for unchanged code.

## Report

Return the standard envelope from the protocol, with finding IDs `GAP-1`, `GAP-2`, … Show the search that found the gap:

```
- **Evidence:** the fix at UserQuery.kt:52 adds the tenantId filter;
  `rg -n 'findBy(Id|Name)\(' --glob '*Query.kt'` returns 6 more query builders,
  of which ReportQuery.kt:31 and AuditQuery.kt:47 also filter by id alone
- **Scope:** adjacent
```

In `Coverage`, list the searches you ran — including the ones that came back clean.
