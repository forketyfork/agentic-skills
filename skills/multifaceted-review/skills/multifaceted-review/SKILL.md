---
name: multifaceted-review
description: Use when the user asks for a thorough, multi-angle, or multifaceted code review of a PR, branch, commit, commit range, or diff — especially when one reviewer pass is not enough and the review should cover bugs, security, performance, architecture, missed work, test quality, reinvented wheels, and tech-stack conventions at once.
---

# Multifaceted review

## Overview

You are the orchestrator. Eight specialist lenses review the same code in parallel, each blind to the others; you resolve the target once, dispatch them, then **verify, deduplicate, and rank** what comes back before showing the user anything.

Your value is the consolidation pass, not the dispatch. Subagent findings are claims, not results. An unverified finding is worse than no finding — it costs the user time and trains them to distrust the review.

**Read `reference/protocol.md` now** (relative to this skill's directory). It defines the review target block, the P0/P1/P2 rubric, the finding format, and the evidence rules that every lens uses.

## Cost

This dispatches eight subagents that each read the diff and search the repository. It is a heavyweight review, appropriate before merging something substantial. For a quick check, run a subset of lenses, or use `/code-review` instead.

## The lenses

| Lens skill | Angle |
|---|---|
| `multifaceted-review-debug` | Actual bugs, proven with tools — static analysis, tests, repro scripts, debugger |
| `multifaceted-review-security` | Attacker-reachable weaknesses, from source to sink |
| `multifaceted-review-performance` | Complexity, N+1s, unbounded work, blocking calls, contention |
| `multifaceted-review-architecture` | Boundaries, coupling, contracts, state, error model, reversibility |
| `multifaceted-review-gaps` | What was *not* done: unfixed siblings, callers, symmetric operations, what-ifs |
| `multifaceted-review-tests` | Whether the tests that exist actually constrain behavior |
| `multifaceted-review-tech-stack` | Language and framework idiom, via stack-specific skills and the project's own tooling |
| `multifaceted-review-wheeler` | Reinvented wheels — stdlib, existing dependencies, existing project code |

## Workflow

Copy this checklist and track it:

```
Multifaceted review:
- [ ] 1. Resolve the review target (once)
- [ ] 2. Select lenses
- [ ] 3. Dispatch all lenses in a single message
- [ ] 4. Verify every returned finding against the code
- [ ] 5. Merge, deduplicate, surface contradictions
- [ ] 6. Re-rank globally
- [ ] 7. Write and present the report
- [ ] 8. Surface decisions that need the user
```

### 1. Resolve the review target

Do this yourself, before dispatching. If each lens resolved its own scope they would review subtly different code — one including the working tree, another not — and the findings would not be comparable.

Follow the resolution rules in `reference/protocol.md`, then fill in the review target block from that file. Pin `Base` and `Head` to **commit SHAs**, not branch names, so the target cannot drift.

Gather `Stated intent` — PR body, commit messages, or linked issue. The gaps and architecture lenses need it to judge delivered work against claimed work. Use the `managing-github` skill or `gh` for PR targets.

If the diff is empty, stop and ask what to review.

Then **write the finished block to `<repository root>/.tmp/multifaceted-review-target.md`** and use that path in every dispatch prompt. Inlining a 40-file target block into eight prompts costs tens of thousands of characters of output and will split your dispatch across several messages; a path costs one line and guarantees all lenses read identical bytes.

### 2. Select lenses

Default: all eight. If the user named lenses, run those. If a lens is clearly inapplicable — no user-reachable surface at all, so no security lens — say so in the report rather than silently dropping it.

### 3. Dispatch all lenses in a single message

Send every `Agent` call in **one** message so they run concurrently. Use `subagent_type: "general-purpose"`; the lenses need Bash, search, and the Skill tool. Because the target lives in a file, each prompt is a few hundred characters and all eight fit comfortably in one message.

Build each prompt from this template:

```
You are running one lens of a multifaceted code review.

Invoke the Skill tool with skill: "multifaceted-review:multifaceted-review-<LENS>" and follow it exactly.

Your review target is defined in /abs/path/to/repo/.tmp/multifaceted-review-target.md — read it
first. Review exactly the target it describes and do not re-resolve the scope.

Reviewing is read-only: do not modify any file in the repository. Put scratch files in
/abs/path/to/repo/.tmp/ with unique names and delete them before you return.

Return only the lens report in the format your skill specifies. Your final message is the data the
orchestrator consumes.
```

**Substitute every placeholder with a real value.** `<LENS>` becomes the lens name and both paths become absolute paths. No `<...>` may survive into a dispatched prompt — a lens that receives a literal placeholder has to guess, and different lenses guess differently.

Do not summarize the diff for them, do not tell a lens what to look for — its skill covers that — and do not pass along another lens's findings.

If a lens returns nothing or dies, record it under coverage limits. Do not silently proceed as though eight lenses ran.

### 4. Verify every returned finding

This is the step that makes the review trustworthy. For each finding:

1. **Open the cited location.** If the code does not say what the finding says, drop it. Misread code is the most common failure mode.
2. **Check it is in scope.** A finding about code outside the diff stays, marked `adjacent` — pre-existing problems and should-have-touched-this sites are valuable. But do not let a lens rewrite the whole codebase's backlog into this review.
3. **Test the failure scenario.** Can the named inputs actually reach that code? Is the precondition real? A guard the lens missed upstream kills the finding.
4. **Confirm asserted facts.** Any claim about a library API, language version, config key, or framework behavior gets confirmed in the repo or via context7 — including claims that sound right.
5. **Handle low confidence.** `speculative` findings you cannot confirm: drop them, or keep at P2 stating plainly that they are unverified. Never promote a speculative finding to P0.
6. **Check the proposed fix.** A finding whose fix would break something else is incomplete — note the constraint.

Record what you dropped and why. The report says how many findings did not survive; that number is information about the review, not an embarrassment.

### 5. Merge, deduplicate, surface contradictions

- **Same root cause, same location, several lenses** → one finding, clearest wording, union of lens tags. Convergence is a confidence signal — mention it.
- **Same root cause, several locations** → one finding listing every site.
- **Related but distinct causes** → keep separate. The test: if the two findings would be two separate items on someone's fix list, they stay two findings — even when one sentence could describe both, and even when they came from the same lens. Merging them means the reader fixes one, ticks it off, and loses the other.
- **Contradictions** → surface them, never resolve them silently. Wheeler wanting an abstraction deleted while architecture wants one introduced is real information about a genuine tradeoff. Present both positions and your own reading, and let the user decide.

### 6. Re-rank globally

Lenses rank within their own angle; a security lens's P1 and a performance lens's P1 are not automatically equal. Re-apply the rubric in `reference/protocol.md` across the merged set, then sanity-check: would you block the merge on every P0? If not, it is not a P0.

### 7. Write and present the report

Write the full report to the repository root's `.tmp/multifaceted-review-<slug>.md`, using the same absolute `.tmp/` directory you put the target file in, with `<slug>` from the branch name or PR number. Create the directory if it is absent. Present the report in the conversation as well. Long reviews are easier to work through from a file, and the user asked to see the complete list.

```markdown
# Multifaceted review: <target>

**Base:** <sha> (<ref>) → **Head:** <sha> (<ref>)
**Files:** <n> · **Uncommitted changes included:** yes/no
**Lenses:** <which ran; note any that failed or were skipped>

## Verdict
<One paragraph: is this mergeable as it stands, and what blocks it.>

## P0 — must fix before merge
### <ID>: <claim>  ·  *<lenses>*
**Location:** path:line
**What's wrong:** ...
**Failure scenario:** ...
**Fix:** ...

## P1 — should fix in this change
## P2 — worth considering
## Pre-existing and adjacent
<Outside the diff — the change did not cause these, but they are relevant.>

## Tradeoffs where lenses disagree
<Both positions, your reading, the user's call.>

## Coverage and limits
- What was not examined and why
- Lenses that failed or were skipped
- <n> findings dropped in verification: <one line each>
```

Keep priority sections in the report even when empty — "P0: none" is a result.

Then clean up. Delete the target file you wrote, plus any scratch path a lens named in its `Scratch files left behind` line. Keep the report. Finish by confirming the review left nothing but the report behind — `git status --short` should show no unexpected new files. If a leftover is not yours and not a lens's, leave it and say so rather than deleting something you did not create.

### 8. Surface decisions that need the user

Some things are not yours to act on. Collect them from the lenses' orchestrator notes and present them as explicit questions at the end:

- **Skill or plugin installs** the tech-stack lens proposes. Report the candidate and the exact install command, and **ask**. Never install anything yourself.
- **Contradictions** between lenses.
- **Findings whose fix implies a design decision** beyond the scope of the change.

## Applying fixes

Reviewing and fixing are separate. Present the report, then let the user choose what to fix. If they ask you to apply fixes, work through the findings in priority order and re-verify each fix — do not batch-apply from the report.

## Adding a lens

Create a `multifaceted-review-<angle>/SKILL.md` that reads `../multifaceted-review/reference/protocol.md`, defines its angle, and returns the standard envelope. Then add it to the lens table above. The orchestrator needs no other change.

## Common mistakes

| Mistake | Why it hurts |
|---|---|
| Passing findings through without verifying | Turns the review into eight agents' guesses; false positives destroy trust fastest |
| Letting lenses resolve their own scope | Lenses review different code; findings stop being comparable |
| Dispatching lenses in separate messages | Serializes eight agents for no reason |
| Inlining the target block into each prompt | Blows the output budget, splits the dispatch across messages, and risks the lenses getting different text |
| Leaving a `<placeholder>` in a dispatched prompt | Each lens guesses differently; scratch files land in several different directories |
| Merging findings that need different fixes | The user fixes one and thinks both are handled |
| Leaving the target file or lens scratch behind | Turns a read-only review into untracked repository noise |
| Silently picking a side in a lens disagreement | Hides the actual tradeoff, which is the most interesting output |
| Reporting only survivors, not the drop count | The user cannot calibrate how much to trust the review |
| Installing a proposed skill or plugin | Never install without explicit approval |
