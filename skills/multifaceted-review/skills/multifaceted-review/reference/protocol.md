# Multifaceted review protocol

Shared contract for `multifaceted-review` and every `multifaceted-review-*` lens.

## Contents

- Review target block — the frozen definition of what is under review
- Resolving the target when invoked standalone
- Priority rubric (P0 / P1 / P2)
- Finding format
- Evidence and confidence
- What never to report
- Staying in your angle — which lens owns what, and why an empty report is fine
- Tooling notes — search, long-running commands, scratch files
- Lens report envelope

## Review target block

The orchestrator resolves the target once, writes this block to `<repository root>/.tmp/multifaceted-review-target.md`, and passes that **path** to every lens. A lens reads the file, reviews exactly what it describes, and re-resolves nothing.

Passing a path rather than inlining the block keeps every lens on byte-identical text, and keeps dispatch prompts short enough that all lenses fit in one message.

```
## Review target
- Repository root: <absolute path>
- Base: <sha> (<ref>)
- Head: <sha> (<ref>, or "working tree")
- Includes uncommitted changes: yes | no
- Reproduce the diff with:
  - git -C <root> diff <base>..<head>
  - git -C <root> diff --cached          # only when uncommitted changes are included
  - git -C <root> diff                   # only when uncommitted changes are included
- Changed files (<n>):
  - <path> (+<added>/-<deleted>)
- Stated intent:
  <PR title and body, commit messages, or linked issue — verbatim where short, summarized where long. "None available" if there is none.>
```

`Stated intent` matters: several lenses check delivered work against what the change claims to do.

## Resolving the target when invoked standalone

A lens skill invoked directly (no target block) resolves its own target:

1. **Arguments name files, directories, a ref range, or a PR** → use exactly that. For a PR, use the `managing-github` skill or `gh pr view <n>` / `gh pr diff <n>`, and take the PR body as stated intent.
2. **No arguments** → default to the current branch:
   - Find the repository root; a nested checkout is its own repository.
   - Determine the default branch — it is not always `main` or `master`. Read it from `git symbolic-ref refs/remotes/origin/HEAD` or `gh repo view --json defaultBranchRef`.
   - Base = `git merge-base HEAD <default-branch>`, head = `HEAD`.
   - Include staged and unstaged changes (`git diff --cached`, `git diff`) and say so in the report.
   - If an open PR exists for the branch, take its body as stated intent.
3. **No arguments and no changes** → ask what to review. Do not scan the whole repository.

Do not fetch, pull, merge, rebase, reset, switch branches, or discard changes. Reviewing is read-only.

## Priority rubric

Every lens uses these three levels so that priorities are comparable across lenses.

**P0 — must fix before merge.** The change is wrong or unsafe as written: it breaks correctness for realistic input, opens a hole an attacker can reach, loses or corrupts data, or degrades performance or availability in a way users will hit. A P0 names a concrete failure scenario — specific inputs or state, and the observable bad outcome.

**P1 — should fix in this change.** No demonstrated failure today, but the change is materially incomplete or leaves the codebase worse: an unhandled error path, the same bug left unfixed in a sibling location, a decision that will be expensive to reverse once merged, new behavior with no test covering it, an unbounded operation that will bite at scale.

**P2 — worth considering.** A real improvement whose cost of being ignored is low: simplification, consolidation, a name that hides intent, opportunistic cleanup.

Anti-inflation rules:

- No concrete failure scenario → not P0. At most P1.
- "Could theoretically happen" with no path from real input to the outcome → at most P2, marked speculative.
- Priority reflects consequence, not how interesting the finding is.
- Absence of a test is P1 at most, unless the untested code is itself broken.
- More than roughly a dozen findings from one lens means noise is mixed in. Re-apply the rubric and drop the bottom.

Precision beats volume. Three real findings are worth more than twenty containing five real ones.

## Finding format

One block per finding, ordered P0 first. Number them with your lens prefix (`SEC-1`, `PERF-1`, `ARCH-1`, `GAP-1`, `DBG-1`, `TEST-1`, `STACK-1`, `WHEEL-1`) so the orchestrator can refer to them.

```
### <ID>: <one-line claim>
- **Priority:** P0 | P1 | P2
- **Scope:** in-diff | adjacent
- **Location:** <path>:<line or line-range>          # one bullet per affected site
- **What's wrong:** <1-3 sentences>
- **Failure scenario:** <inputs or state> → <observable outcome>
- **Evidence:** <what you read or ran that establishes this>
- **Fix:** <the smallest change that resolves it>
- **Confidence:** verified | likely | speculative
```

`Scope: adjacent` marks code outside the diff — a pre-existing problem, or a place the change should have touched but didn't. Report it, and label it honestly; the orchestrator sections it separately.

Omit `Failure scenario` only for P2 findings where no failure is claimed.

## Evidence and confidence

Ground every finding in something you actually observed. Cite the file and line you read, the command you ran and what it printed, or the documentation you fetched.

- **verified** — you ran something that demonstrates it, or you traced every step from input to outcome in code you read.
- **likely** — the code reads this way and you found no contradicting evidence, but you did not execute or fully trace it.
- **speculative** — plausible, unproven. Say what would confirm it.

Never assert an API, flag, config key, or library behavior from memory. Confirm it in the repository, or fetch current documentation with the context7 MCP tools (`mcp__context7__resolve-library-id`, then `mcp__context7__query-docs`), or web search. If you cannot confirm it, mark the finding speculative and say what you could not check.

Report honestly what you could not examine. A lens that says "I could not run the test suite, so runtime behavior is unverified" is more useful than one that implies full coverage.

## What never to report

- Formatting, whitespace, import order, line length — a formatter's job.
- Style preferences and naming nitpicks with no concrete cost.
- Restating what the diff does, or praising it.
- Generic advice with no location: "add more tests", "consider error handling".
- Anything you could not find in the code.
- Speculative fallbacks, defensive defaults, or abstractions for requirements nobody has stated. One explicit failure beats silent recovery; adding a fallback is itself a finding-worthy change, not a fix to recommend casually.

## Staying in your angle

Every finding you report is an answer to your lens's organizing question. A finding you cannot phrase as an answer to that question belongs to a different lens.

When you decline a finding for that reason, **name it and its owning lens in `Notes for the orchestrator`.** A real defect dropped silently is a defect the review loses; routed, it reaches the lens that can rank it properly.

**Two lenses own testing, and the rest own none of it.** The gaps lens owns tests that are *absent* — behavior shipped with no test anywhere. The tests lens owns tests that are *present but weak* — they do not constrain the behavior they claim to. Every other lens reports what the code does wrong, and notes in `Coverage` that it could not confirm behavior by test. "This is untested" is never a security, performance, architecture, or wheeler finding.

`No findings.` is a complete report — a clean angle is how the review can state that the trust boundaries hold or the hot paths are sound.

## Tooling notes

**Search.** Default to `rg -n PATTERN [PATH]` and `fd`. Before your first search, check the project's `CLAUDE.md` and `AGENTS.md`: some repositories mandate their own wrappers — `./community/tools/rg.cmd` and `./community/tools/fd.cmd`, for instance — and block the bare commands or the `Grep`/`Glob` tools outright. Use what the project mandates, and read the wrapper's `--help` before guessing at its flags.

**Long-running commands.** Run builds, test suites, and analyzers with `run_in_background` and wait with Monitor, or give Bash a generous `timeout`. A foreground `sleep` to poll for completion is blocked by the harness and costs you a turn.

**Scratch files.** Anything you write goes under `<repository root>/.tmp/` with a unique name, and **you delete it before you return**. If you deliberately leave one behind, name its path in `Coverage`. Never write anywhere else in the repository, and never modify a tracked file — reviewing is read-only.

## Lens report envelope

Your final message is the data the orchestrator consumes. Return exactly this, nothing else — no preamble, no summary of the diff.

```
# <lens name> review

## Coverage
- Examined: <what you looked at and how>                          # REQUIRED
- Not examined: <what you could not cover, and why>               # REQUIRED — write "nothing material" rather than dropping the line
- Scratch files left behind: <paths, or "none">                   # REQUIRED

## Findings
<finding blocks, P0 first — or "No findings.">

## Notes for the orchestrator
- <tool or access gaps, findings you expect other lenses to contradict, anything needing the user's decision — or "None.">
```
