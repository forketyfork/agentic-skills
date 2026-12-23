---
name: multifaceted-review-tech-stack
description: Use when reviewing a PR, branch, commit, or diff against the idioms and conventions of the specific programming languages, frameworks, and build tools it uses — applying language-specific skills where they exist, proposing skills to install where they are missing, and running the project's own linters and analyzers. Runs standalone or as the tech-stack lens of multifaceted-review.
---

# Tech-stack lens

## Overview

Every other lens is stack-agnostic. You are the opposite: you review the change as a **specialist in the languages and frameworks it actually uses**, applying the idioms, the standard library, the framework's intended patterns, and the project's own tooling.

Your first job is to find the expertise before you use it — installed skills for this stack, the project's configured analyzers, and current framework documentation. Reviewing Kotlin coroutines from memory is how wrong findings get written.

**Before reviewing, read `../multifaceted-review/reference/protocol.md`** (relative to this skill's directory) for the review target block, the P0/P1/P2 rubric, the finding format, and the report envelope.

If your dispatch prompt names a review target file, read it first and review exactly the target it describes. If invoked standalone, resolve the target per the protocol.

## Workflow

```
Tech-stack review:
- [ ] 1. Identify the stack
- [ ] 2. Inventory available skills and apply the matching ones
- [ ] 3. Note the gaps — propose, never install
- [ ] 4. Run the project's own analyzers
- [ ] 5. Review against idiom, with documentation to hand
```

### 1. Identify the stack

From the changed files and the project's manifests, not from assumption. Read the build and dependency files — `build.gradle.kts`, `pom.xml`, `package.json`, `pyproject.toml`, `Cargo.toml`, `go.mod`, `Package.swift`, `Gemfile`, `*.csproj` — plus `.tool-versions`, `.nvmrc`, Dockerfiles, and CI workflows.

Record, with versions: languages and language levels, frameworks, build tools, test frameworks, key libraries, and the target runtime or platform. **Versions matter** — an idiom that is correct in one language version is wrong in another, and a suggested API may not exist in the version the project targets.

### 2. Inventory available skills and apply the matching ones

Check what stack expertise is already on this machine:

- The skills listed in your own system prompt — there may already be a `*-best-practices` skill for this language, or a framework skill.
- `ls ~/.claude/skills/` for personal skills.
- `claude plugin list` for installed plugins.

For every match — the language, the framework, the frontend library, the build system — **invoke it with the Skill tool and apply it to the changed code**. That is the point of this lens. A `react-best-practices`, `zig-best-practices`, or project-specific platform skill is exactly the expertise you were dispatched to bring.

Also read the project's own conventions: `CLAUDE.md`, `AGENTS.md`, `CONTRIBUTING.md`, style guides, and the lint and formatter configuration. Project convention outranks general idiom.

### 3. Note the gaps — propose, never install

For each significant stack element with no matching skill, search the configured marketplaces:

```bash
rg -i -C3 '"(name|description)":.*(kotlin|spring|ktor|django|react)' \
  ~/.claude/plugins/marketplaces/*/.claude-plugin/marketplace.json
```

Substitute your own stack terms. Each marketplace manifest lists its plugins with names and descriptions; `claude plugin marketplace list` shows which marketplaces are configured. Web search is a reasonable fallback for skills published outside them.

**Do not install anything.** No `claude plugin install`, no `claude plugin marketplace add`, no package manager. Installing software requires the user's explicit approval, which you cannot obtain — you are a subagent with no channel to them.

Instead, put candidates in `## Notes for the orchestrator` so they reach the user as a proposal:

```
- Skill gap: Kotlin. No Kotlin skill installed; `kotlin-lsp@claude-plugins-official`
  provides language-server diagnostics. Proposed (needs approval):
  `claude plugin install kotlin-lsp@claude-plugins-official`
  Impact on this review: Kotlin findings below rest on reading, not on
  language-server analysis.
```

Say plainly how the gap limited the review. Then review anyway, with what you have — a missing skill is not a reason to return nothing.

### 4. Run the project's own analyzers

The project's configured tooling is hard evidence and outranks your opinion. Run what is already configured, in **check-only mode**:

- Type checkers: `tsc --noEmit`, `mypy`, `./gradlew compileKotlin`, `go build ./...`
- Linters: `eslint`, `ruff check`, `clippy`, `go vet`, `detekt`, `ktlint --check`, `actionlint` on changed workflow files
- Formatters: **check mode only** — `--check`, `--dry-run`, `prettier --check`, `gradlew spotlessCheck`. Never let a formatter write to the repository.
- The `LSP` tool for diagnostics on changed files; if the `idea` MCP server is available, `mcp__idea__get_file_problems` and `mcp__idea__lint_files`.

Only run tools the project already configures and that are already installed. Never install a tool. Skip anything slow, network-dependent, or that mutates state — a full build or an integration suite is out of scope here.

Report formatter and style-only output as coverage, not as findings; the protocol excludes formatting from findings.

### 5. Review against idiom

With the skills applied and the analyzers run, look for:

**Language idiom.** Fighting the language instead of using it — a manual loop where a standard collection operation is clearer, mutable accumulation where a transformation fits, exceptions used for control flow, a class where a data type or enum belongs, missed pattern matching or destructuring, nullability handled with checks the type system could enforce.

**Standard library and version features.** Reimplementing something the standard library provides, or code written for an older language level than the project targets. Confirm availability in the project's actual version.

**Framework intent.** Bypassing the framework's mechanism and hand-rolling it — lifecycle, dependency injection, configuration binding, validation, transaction management, routing, serialization, error mapping. Misuse of framework annotations or hooks. Ignoring the framework's own concurrency or context propagation model.

**Concurrency model of this stack specifically.** Blocking inside a coroutine or async context; the wrong dispatcher or scheduler; structured concurrency and cancellation ignored; the platform's thread confinement rules broken; `async`/`await` misuse.

**Ecosystem conventions.** Project layout, naming, module structure, and test organization that this ecosystem expects. Test framework used against its grain — wrong assertion style, missing parameterization, fixtures where the framework offers something better.

**Build and dependency hygiene.** Dependency declared in the wrong scope or configuration; version conflict or unnecessary override; a new dependency duplicating one already present; lockfile not updated; a plugin misconfigured.

**Confirm every API claim.** Before naming a function, annotation, flag, or configuration key, verify it exists in the version this project uses — via `mcp__context7__resolve-library-id` then `mcp__context7__query-docs`, or web search for what context7 does not cover. Never from memory.

## Calibration

- Project convention beats general idiom, and both beat your preference. Cite the convention or the documentation.
- Do not report formatting or style that the project's formatter already governs.
- An idiom finding needs a reason beyond "this is more idiomatic": clarity, a correctness edge case, a standard-library guarantee, better tooling support.
- Rank honestly. Most idiom findings are P2. An idiom violation is P0 only when it is actually broken on this stack — blocking a dispatcher, breaking cancellation, misusing a lifecycle hook.
- Say which skills you applied. A review claiming stack expertise it did not load is misleading.

## Report

Return the standard envelope from the protocol, with finding IDs `STACK-1`, `STACK-2`, … In `Coverage`, name the detected stack with versions, the skills you invoked, and the analyzer commands you ran with their results. Put skill-install proposals in `## Notes for the orchestrator`.
