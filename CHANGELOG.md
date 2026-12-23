# Changelog

All notable changes to this package. The format follows [Keep a Changelog](https://keepachangelog.com), and versions follow [Semantic Versioning](https://semver.org).

## [Unreleased]

### Fixed

- The README's _Install_ says how to remove the personal copies APM 1.0.0 deploys for Claude Code during a Copilot install: `apm targets remove claude --local`, which the next `apm install` respects. It said to delete them by hand.
- The step-by-step guide links the finished project, one branch per assistant: `claude` and `copilot`.
- The step-by-step guide provides the contracts of the finished project: catalog 2.0.0 and the internal billing contract each differed from it by one description.
- The step-by-step guide agrees with the branches of the finished project: step 01 shows the baseline `claude` recorded, step 00 pins a tag in its install command, and its README names the two CI commits the guide does not tell and the scaffold both branches start from.

## [1.2.0] - 2026-12-23

### Added

- The README's _Install_ says how to check that the instruction is in one place, whatever the APM version and the assistant: one search lists every file holding it, git-ignored ones included, and must list only the target's instruction. APM 1.0.0 compiles it into `AGENTS.md` on Copilot as well, and on a machine with Claude Code deploys a personal copy to `.claude/rules/partition.md` during a Copilot install; each loads it a second time.

### Changed

- The install is `apm install` alone, on both targets: run no `apm compile` after it. Since APM 1.0.0, `apm compile` copies the instruction into `AGENTS.md` on Copilot, beside `.github/instructions/partition.instructions.md`, and each scoped project rule into the `AGENTS.md` of its folder, so each loads twice; on Claude Code it writes nothing for Partition. `partition-rules` no longer runs it after migrating the rules. `apm compile --clean` stays in the README's _Update_, for a Claude Code project compiled with APM 0.38. A Copilot project that compiled with APM 1.0.0 deletes the `AGENTS.md` APM wrote, unless it was written by hand.
- The install asks for APM 0.39.2 or later: 0.39.0 and 0.39.1 refuse a lockfile 0.39.2 wrote. Since APM 0.39, Claude Code receives the always-on instruction from `.claude/rules/partition.md` again, scoped to every file and loaded at session start; `apm compile` writes no `AGENTS.md` and no `CLAUDE.md` for it, and a line `@AGENTS.md` in your own `CLAUDE.md` no longer moves it. A project compiled with APM 0.38 keeps the instruction in `AGENTS.md` until a version changes it; the README's _Update_ then runs `apm compile --clean`, which removes that `AGENTS.md`, so the instruction loads once; you then delete a root `CLAUDE.md` still importing `@AGENTS.md` when APM generated it, and remove only that line when you wrote it. Copilot is unchanged.

### Fixed

- The step-by-step guide says it runs the same on GitHub Copilot: its README and step 00 name the target, `--target copilot`, and where the team's rules go, `AGENTS.md` or `.github/copilot-instructions.md`; the README says to read that file wherever steps 00 and 01 name `CLAUDE.md`, and `.agents/` and `.github/` where step 00 names `.claude/`. Only steps 00 and 01 named Claude Code, which read as a package for Claude Code alone.
- _Set up a project_ names the Copilot files beside Claude Code's: the entry file to migrate, `AGENTS.md` or `.github/copilot-instructions.md`; where a deployed rule lands, `.github/instructions/`; how the budget lists the instruction.
- The README's _Install_ says never to edit a deployed file, which `apm install` then keeps and stops updating, and to exclude the instruction and the rule files from a Markdown linter that flags their `###` headings rather than change them.
- The README's _Update_ moves to a newer version by changing the tag in `apm.yml`, then `apm install` and `apm compile`: `apm update` does not move a pinned tag. It also says what to do when `apm install` fails with `Invalid local package path ''` on a lockfile written by an older APM: delete `apm.lock.yaml` and run `apm install --force` once.
- The README's _Update_ is a list of steps for the consuming project: check APM and see what is behind, pin the new tag, install, compile, check with the budget and a fresh session, commit.

## [1.1.0] - 2026-11-24

### Changed

- The install asks for APM 0.38 or later and runs `apm compile` after `apm install`, on both targets. Since APM 0.38, Claude Code receives the always-on instruction through `AGENTS.md`, which the `CLAUDE.md` APM generates imports with `@AGENTS.md`; `apm install` alone no longer puts it in context. A project with its own `CLAUDE.md` keeps the instruction in `.claude/rules/partition.md`, loaded at session start; adding the line `@AGENTS.md` to it is a choice. Copilot is unchanged.
- `partition-budget`, on the Claude target, counts each file the `CLAUDE.md` imports with `@path` in what every session loads, close to how Claude Code reads it (outside code and HTML comments, up to four hops, each file once), and reads a `CLAUDE.md` below the root as a rule scoped to its folder. A project rule scoped to every file, which `apm compile` writes into the imported `AGENTS.md`, is listed as a rule without a scope and counted once.

### Fixed

- `partition-plan` says a plan opens with its title, then the status block, as its template does. It said the plan opened with the block, which could put the block above the title.

## [1.0.1] - 2026-10-23

### Added

- The getting-started series and the README say where a project's technical stack is written: Partition has no file for it and never picks one.
- The README explains Claude Code's skill listing: Partition's descriptions take about 4 300 of the 8 000 characters a 200 000-token context gives every installed skill, and what to do when the listing is over budget.
- The README shows how a project's CI can run the budget check on each pull request: the budget script of its target with `--check`, no agent and no token.
- The four skills that run a script say what they need in `compatibility`: Node.js 22 or later for `partition-budget`, `partition-c4` and `partition-shape`; Git, Bash and Python 3 with its standard library for `partition-gate`.

### Changed

- The getting-started site lists the series in a left sidebar, the current article marked, and names the author in its footer.
- The install offers one target per project, `claude` or `copilot`, never both: two targets load the instruction two or three times. Copilot needs no `apm compile`, except once after updating from 1.0.0, to remove the `.github/copilot-instructions.md` APM generated for it. A project installed on both targets with 1.0.0 keeps one, as the README's _Update_ says.
- The spec auditor holds no edit tool: `tools: Read, Grep, Glob, Bash`, which Claude Code reads as is and GitHub Copilot maps to read, search and execute. It still runs commands, so this is a restriction, not a sandbox.
- The reminder hook states facts instead of giving orders, as Claude Code's hook documentation asks of `additionalContext`; the closing steps it recalls are the same.

### Fixed

- The always-on instruction carries `applyTo: '**'`. Since APM 0.34, a Copilot-only install left it without a scope in `.github/instructions/`, which VS Code's Local harness loads only on demand; it is now loaded at session start on both targets, deployed once, and Copilot needs no `apm compile`.
- `partition-rules` no longer says `apm compile` gathers the rules into `AGENTS.md`: since APM 0.34 it does so only with `--force-instructions`. The heading rule it explains is unchanged.

## [1.0.0] - 2026-10-22

First version.

### Added

- Always-on instruction: spec first, bounded contexts come from a source, the plan is the state, done means real output, ticking the last task starts the closing, a plan closes through the gate and the README. It names the skill of each step the method requires (`partition-spec`, `partition-plan`, `partition-shape`, `partition-gate`, `partition-readme`), so the assistant loads each without waiting for the user's words to match a description.
- Skills: `partition-spec`, `partition-plan`, `partition-budget`, `partition-reshape`, `partition-shape`, `partition-c4`, `partition-hexagon`, `partition-patterns`, `partition-rules`, `partition-attack`, `partition-gate`, `partition-readme`.
- Agent: `spec-auditor`.
- Scripts: `budget.mjs` (gauges per bounded context, package budget), `c4-drawio.mjs` (C4 text model to draw.io and Mermaid), `contract.mjs` (inventory and semantic diff of an OpenAPI contract), and the three scripts of `partition-gate` (change context, detection of weakened tests, diff coverage).
- Decomposition from any source (an API contract, a PRD, a spec written before Partition, a described context), read where it lives, any file of the repository or a URL (a pasted or described source, or a contract read from a URL, is saved first): specs point to the source and copy only the business rules, invariants and decisions it states. A spec written before Partition is decomposed like any other source, never taken over as is; its rulings are read as the decisions and rules it states. Every new bounded context outside a reshape is created by `partition-shape` from a source; `partition-spec` writes and changes the spec, and never starts a bounded context.
- Three levels for a durable statement: the durable spec of one bounded context, the area file shared by the bounded contexts of one area (`AR-n`), and the invariant register for what spans areas or layers. Nothing is written to the area file or the register before the owner validates it, nor a line of a rule file, shown with its file and scope. The budget counts the area file only for the bounded contexts of its area.
- A statement that fails the admission test is placed by its object: what a bounded context holds or shows goes to its spec or its area file, the form of its stored data to `Persistence` even without schema documents; how its code is shaped, its logs and other side channels included, goes to a rule file through `partition-rules`.
- A convention a caller can observe is put to the owner as two readings, a rule file or a business rule, neither proposed.
- A recorded scope made stale by a change of the source stops the delta; it is rewritten only on the owner's answer, validated by name, the former scope kept in the History.
- A change across several bounded contexts opens one plan per bounded context.
- Plans live in the folder `docs/partition.yml` declares (`paths.plans`), else the one an instruction of the project names, else `docs/plans/` when it exists; otherwise the assistant asks once and records the answer. `bridge` names the tool that writes a plan's body (`superpowers`, `bmad`, another), for the reader only: it never changes the folder.
- A glossary explains each word of the method once; every other file points to it.
- Closing a plan runs `partition-gate` first, and realigns the README with `partition-readme` when what users install, run or configure changed, the people who build and maintain the project included.
- Optional reminder hook for Claude Code, enabled on request by `partition-plan`, with the Python 3 interpreter found on the machine.
- A getting-started series of nine articles under `docs/learn/`, and the GitHub Pages workflow that publishes it from the public repository.
- Repository commands: `npm test`, `npm run budget`, `npm run update-version`.
- Targets: Claude Code and GitHub Copilot.
- `partition-budget/assets/partition.schema.json`: the schema of `docs/partition.yml`, the only list of its keys. The template's first line points the editor at the schema beside it; the skill that creates `docs/partition.yml` rewrites that line to the installed copy, as the template's second line says.
- `budget.mjs` checks `docs/partition.yml` against the schema before it measures: an unknown key, a wrong type, a value outside its list or a bounded context without `id` stops it with every finding, exit 2.
- The instruction and the rule skeletons start their headings at `###`, and `partition-rules` gives a migrated rule that form: `apm compile` nests each one under its own heading in `AGENTS.md`.
