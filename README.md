# opencode-agent-harness

A reusable set of [opencode](https://opencode.ai) agents and slash commands that
runs repository work through a disciplined delivery cycle:

**planner → builder → QA → reconciler**

The harness is configuration, not code: four agent definitions and five slash
commands that live in `.opencode/` and are read directly by opencode. Copy them
into any project to get the same cycle.

---

## What this repository is

This repository contains a "harness" for opencode — a terminal-based AI coding
agent. opencode lets you define custom agents (with their own prompts, models,
and tool permissions) and custom slash commands. This project packages both
into a workflow that separates *planning* from *implementation* from
*verification*:

| File | Role |
| --- | --- |
| `.opencode/agents/planner.md` | Planning agent — interviews you, then writes an implementation-ready plan |
| `.opencode/agents/builder.md` | Implementation agent — implements exactly one approved phase |
| `.opencode/agents/qa.md` | Review agent — verifies the work against the plan without editing anything |
| `.opencode/agents/reconciler.md` | Reconciliation agent — cross-checks plan vs. implementation and routes the next step |
| `.opencode/commands/plan.md` | `/plan` — start a planning session |
| `.opencode/commands/build-phase.md` | `/build-phase` — implement one approved phase |
| `.opencode/commands/review-phase.md` | `/review-phase` — run QA on an implemented phase |
| `.opencode/commands/reconcile-phase.md` | `/reconcile-phase` — reconcile the cycle and get a verdict |
| `.opencode/commands/write-readme.md` | `/write-readme` — generate or improve this file |
| `.opencode/package.json` | Declares `@opencode-ai/plugin` (1.18.5) as a dependency; no plugin source is currently present |
| `LICENSE` | MIT license |

There is no build step, no runtime, and no code to compile — opencode reads
these Markdown files directly. The `node_modules/` directory inside
`.opencode/` is an artifact of the dependency declaration and is gitignored.

---

## What problem the harness solves

By default, an opencode session gives one agent everything: it can edit files,
run arbitrary shell commands, and does planning, implementation, and
self-review in a single uninterrupted conversation. For a multi-step change
that is convenient, but it has real failure modes:

- **No plan before changes** — the agent edits while it thinks, so the diff
  reflects whatever the model drifted toward, not a reviewed design.
- **No independent review** — the agent that wrote the code is also the one
  that decides it is correct.
- **Scope creep** — nothing stops a session from "improving" unrelated files.
- **Hard-to-verify claims** — a session reports "tests pass" with no record of
  which checks exist or whether they actually ran.

The harness addresses this by splitting the work into four roles with
deliberately different permissions, and by making the *human* the loop: each
phase starts with a slash command you invoke, and the plan must be approved
before any code is written.

It is not an autonomous pipeline. Every hand-off between agents is triggered
by you, and non-approved shell commands always require your approval.

---

## How the agents work together

```mermaid
flowchart LR
    You[You, in opencode] -->|/plan| P[planner]
    P -->|approved plan<br/>docs/plans/*.md| B[builder]
    B -->|code + validation results| Q[QA]
    Q -->|findings + verdict| R[reconciler]
    R -->|CONVERGED| N[next phase]
    R -->|NEEDS_FIXES| B
    R -->|NEEDS_PLAN_AMENDMENT| P
    N -->|/build-phase| B
```

### Planner (primary agent)

Reads the repository and relevant documents, interviews you to remove
ambiguity, then writes an implementation-ready plan, normally to
`docs/plans/` or `docs/specs/`. It never touches application code. Its job is
to force decisions — scope, sources of truth, phases, acceptance criteria —
into the open *before* implementation starts.

### Builder (primary agent)

Implements **one explicitly approved phase** from a written plan. It must
first read the plan, inspect the affected files, check Git status, and state
an implementation checklist. It then edits, runs repository-native validation,
and reports actual results. It is forbidden from starting later phases,
redesigning the approved solution, or silently changing a plan that turns out
to be unworkable — in that case it stops and reports the conflict.

### QA (subagent)

Reviews an implemented phase against the approved plan **without modifying
files**. It runs validation commands, maps requirements to evidence, and
diagnoses defects. Findings are classified by severity (Blocking, Important,
Minor, Observation), every acceptance criterion is marked Passed /
Partially passed / Failed / Not verifiable locally, and it ends with exactly
one verdict:

- Ready for reconciliation
- Ready after minor fixes
- Not ready — important fixes required
- Not ready — blocking issue present

It also performs a read-only security and publication audit (credentials,
`.gitignore` coverage, untracked files, leaked secrets).

### Reconciler (subagent)

Runs after implementation and QA. It compares the approved plan with what was
actually implemented, cross-checks QA findings, and returns exactly one
verdict:

- **CONVERGED** — phase is done; the next phase is identified
- **NEEDS_FIXES** — a numbered fix list is returned to the builder
- **NEEDS_PLAN_AMENDMENT** — the exact plan section to change and the smallest
  amendment are returned to the planner

It may update planning/status Markdown files (`docs/plans/*.md`,
`docs/specs/*.md`) but never code.

All four agents are pinned to `deepseek/deepseek-v4-flash` with
`temperature: 0.1` for consistent, low-variance behaviour.

---

## Why each agent has different permissions

Permissions are declared per agent in the frontmatter of each Markdown file.
The pattern is least privilege: each role can do exactly what its job requires
and nothing that would let it silently take over another role's work.

| Agent | Edit | Shell (`bash`) | Question tool | Task (subagents) |
| --- | --- | --- | --- | --- |
| **planner** | Denied everywhere **except** `docs/plans/*.md`, `docs/specs/*.md`, `README.md` | Denied everywhere **except** read-only `git status` / `git diff` / `git log` / `git ls-files` | **Allowed** — only the planner can ask questions | Denied except `research` |
| **builder** | Allowed (it must implement) | `*` = **ask** (every command prompts you), except read-only git commands and validation commands (`pytest`, `ruff`, `mypy`, `npm test`, `npm run lint/typecheck/build`, `npx tsc`, `go test`, `cargo test`, …) which run without prompting | Not configured — cannot ask | Denied |
| **qa** | **Denied everywhere** — it must not fix its own findings | Same pattern as builder (`*` = ask + validation allowlist) | Not configured | Denied |
| **reconciler** | Denied everywhere **except** `docs/plans/*.md`, `docs/specs/*.md` | Same pattern as QA | Not configured | Denied |

Why these shapes:

- **Planner cannot edit code.** Planning should be cheap and safe; its only
  outputs are plan documents. Even its shell access is limited to read-only
  git commands.
- **Builder is the only agent with unrestricted edit access.** But its shell
  usage is gated: safe, read-only git commands and standard validation
  commands run automatically, while everything else (`git push`, package
  installs, destructive commands) asks you first.
- **QA is fully read-only.** A reviewer that can edit is a reviewer that can
  fix its own findings, which destroys the point of independent review. QA
  recommends corrections; the builder applies them.
- **Reconciler can only update planning documents.** It records status and
  verdicts but cannot touch implementation.
- **`question` is enabled only for the planner**, so interactive clarification
  happens at the planning stage, not mid-implementation.
- **`task` is denied for every agent except the planner's `research`**
  permission, so agents cannot spawn arbitrary subagents and delegate work
  around the cycle.

As a result, the only way code changes is through the builder, and the only
way the plan changes is through the planner — every transition goes through
you.

---

## How the planner asks one question at a time

The planner's discovery behaviour is defined in `.opencode/agents/planner.md`:

1. It inspects the repository and relevant documents **first**.
2. It identifies the single highest-impact unresolved decision.
3. It calls opencode's `question` tool **exactly once**, asking exactly one
   question, with 2–4 concise options and a recommended default where one
   exists.
4. It ends the turn and waits for your answer before choosing the next
   question.

Constraints that keep the interview focused:

- No numbered questionnaires, no multi-question turns, no prose questions.
- At most **five questions** per planning session; fewer once the plan can be
   written responsibly.
- Questions are skipped when the repository already answers them, when the
   decision is outside scope, or when it is low-risk and reversible.
- When discovery is complete, the planner summarises the agreed decisions and
   asks one final confirmation — *"Generate the implementation plan now?"* —
   before writing the plan.
- If you say "use defaults" or "stop questioning", it documents the unresolved
   assumptions in the plan instead of continuing.

---

## Requirements and installation

**Requirement:** a recent [opencode](https://opencode.ai) installation. The
harness assumes opencode's built-in `question` tool is available to the
planner agent.

There is nothing to install or build — the harness is files. To use it in a
project:

```bash
# From a checkout of this repository, into your project:
cp -R .opencode /path/to/your/project/.opencode

# Do not copy the dependency artifacts:
rm -rf /path/to/your/project/.opencode/node_modules
```

Per-project placement (`<project>/.opencode/`) makes the harness available
only in that project. Placing the same files under `~/.config/opencode/`
instead makes them available globally. opencode discovers agents from
`.opencode/agents/` and commands from `.opencode/commands/`; the filename
becomes the agent/command name.

Then run opencode in the project:

```bash
cd /path/to/your/project
opencode
```

---

## Usage — the slash commands

The cycle is driven by five custom commands. Arguments after the command name
are substituted into the command's prompt template (`$ARGUMENTS`).

| Command | Agent | Purpose |
| --- | --- | --- |
| `/plan <change>` | planner | Interview you and produce an implementation-ready plan for a scoped change |
| `/build-phase <plan and phase>` | builder | Implement exactly one approved phase, run validation, report results |
| `/review-phase <plan and phase>` | QA (subtask) | Review the implemented phase against the plan; return findings and one verdict |
| `/reconcile-phase <plan and phase>` | reconciler (subtask) | Reconcile plan, implementation, and QA findings; return one verdict and next action |
| `/write-readme` | planner | Generate or improve this repository's `README.md` |

`/review-phase` and `/reconcile-phase` run as subtasks, so they do not pollute
your main conversation context.

### Example session

```text
/plan "Add a --dry-run flag to the publish CLI"
    planner inspects the repo, asks 2 questions, then asks to confirm
    generating the plan; writes docs/plans/publish-dry-run.md

/build-phase "docs/plans/publish-dry-run.md — phase 1"
    builder implements phase 1, runs npm test / lint, reports results

/review-phase "docs/plans/publish-dry-run.md — phase 1"
    QA reviews, marks acceptance criteria, returns a verdict

/reconcile-phase "docs/plans/publish-dry-run.md — phase 1"
    reconciler returns CONVERGED, NEEDS_FIXES, or NEEDS_PLAN_AMENDMENT

/build-phase "docs/plans/publish-dry-run.md — phase 2"
    ...and so on until the plan is complete
```

---

## Where repository-specific instructions should be placed

The harness is deliberately generic; per-project conventions are supplied by
you:

- **`AGENTS.md`** (repository root) — project-level rules for the agents.
  Every agent prompt says to read "`AGENTS.md` and repository-level
  instructions when present" before acting, and the builder derives
  repository invariants from it.
- **`docs/plans/` and `docs/specs/`** — where the planner writes plans and
  specifications, and where the reconciler updates planning status. These are
  the only paths the planner and reconciler may write outside planning files.
- **Implementation-status / decision-log documents** — the reconciler expects
  these "when present" and updates them to record phase status and open
  decisions.

Note: this repository currently contains none of those files — no `AGENTS.md`,
no `docs/` directory. They are the *outputs* the harness produces and the
*inputs* it expects once you use it on a real project.

---

## Current limitations

- **Not autonomous, by design.** Each cycle step is a command you invoke, and
  every plan must be approved before implementation starts. Unlisted shell
  commands from the builder, QA, or reconciler always prompt you.
- **Nothing enforces the cycle but the prompts.** The permission rules are
  enforced by opencode, but nothing stops you (or a future session) from
  bypassing the commands and editing files directly with the built-in agents.
- **QA and reconciler must be invoked explicitly.** They are subagents with
  no edit access; they verify and route, but you have to start them with
  `/review-phase` and `/reconcile-phase`.
- **The model is fixed.** All four agents are pinned to
  `deepseek/deepseek-v4-flash`; the files must be edited to use another
  provider/model.
- **No harness self-tests.** The harness is prompt configuration; there are no
  tests that verify the agents behave as described.
- **No plugin code.** `.opencode/package.json` declares the
  `@opencode-ai/plugin` SDK dependency, but no plugin source exists yet.
- **Sparse repository.** This repository contains only the harness itself —
  no example project, no `AGENTS.md`, and no `docs/` scaffold to show the
  workflow on a real codebase.

## Possible future improvements

- An **orchestrator command** (e.g. `/cycle <plan>`) that runs builder → QA →
  reconciler and reports the verdict in one invocation.
- **CI enforcement** — e.g. a check that fails when a merged change has no
  corresponding reconciliation verdict.
- **Per-role model configuration**, such as a cheaper/faster model for the
  planner and a stronger one for QA.
- A **template scaffold** (`AGENTS.md`, `docs/plans/`, `docs/specs/`,
  implementation-status file) that a setup command generates into a project.
- **Harness self-validation** — lint/parsing checks for the agent and command
  frontmatter.
- Example **walkthrough project** demonstrating a full plan → build → QA →
  reconcile cycle end to end.

---

## License

MIT — see [LICENSE](LICENSE). Copyright (c) 2026 Jonathan Ong.
