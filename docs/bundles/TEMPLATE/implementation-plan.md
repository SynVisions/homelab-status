# NNNN — <Human-readable title>: implementation plan

> Delete this template's prose-style guidance once the real content lands.
>
> **Identity and lifecycle state live in `bundle.yml`, not here.** This document is pure content — it carries no frontmatter. The bundle's `number`, `slug`, `design_status`, `implementation_status`, `autonomous_eligible`, and `derived_from_design` are recorded in the sibling `bundle.yml` (see `docs/bundles/README.md` § Status). Skills resolve identity from `bundle.yml` plus the directory path.
>
> **This file is the plan overview, not the execution surface.** Per-task steps live in `tasks/task-NN-<slug>.md`. Live status lives in `task-status.md`. Per-task worklogs live in `worklogs/task-NN-<slug>.md`. `/exec-task` reads `task-status.md` first to pick a task, then loads only that task's file — keep this overview short so it isn't reloaded for every iteration.

## Original user prompt

> _REQUIRED when this plan has no preceding design (frontmatter `design_status: none` and no `derived_from_design:`); OPTIONAL when the plan derives from an accepted design — in that case delete this entire `## Original user prompt` section (heading + this blockquote) and the design's prompt carries forward. When present, replace this blockquote with the verbatim text of the user's `/create-plan` invocation, blockquote-prefixed. For graduation-pickup mode, append a single-line blockquote pointer below the message (e.g. `> Picked up from graduation file <relative path>`). Do NOT paraphrase — that is what `## Scope of this task` is for._

## Scope of this task

One short paragraph: what this plan delivers, what it leaves out, and (if applicable) which `design.md` it implements. If this task skipped the design phase, the scope paragraph should state why a design wasn't warranted (e.g. "single-module refactor, one credible approach").

## Runbook disposition

<!--
REQUIRED — state which of the three dispositions this plan takes for its human-facing
surface, and why, written for the human the runbooks serve (not for the gate): (1)
`none` — no standalone runbook warranted; (2) a new topic-named runbook at
`docs/runbooks/<topic>.md`; or (3) an append to an existing named runbook. This
prose is presented verbatim at the plan sign-off gate (review-plan / edit-plan /
flow) for operator ratification (FR9) — it is the human warrant that the mechanical
`validate-runbook` gate cannot itself judge. A plan with no human-facing surface
writes the one-line escape: "none — no human-facing surface declared; N/A."
-->

## Before you approve

<!--
REQUIRED — the honest-compromise digest; if you only read one section before deciding, read this one.
Replace this comment with a ~30-second-scannable digest (target ≤ ~150 words / ≤ ~6 bullets) of this
plan's BIGGEST compromises, hard tradeoffs, and DEFERRED / deliberately-not-done items — each stated
as RESIDUAL, NOT dissolved into "mitigated by X". The drafter authors it; the compromise-auditor adversary
validates it at /sdlc:review-plan and folds in any material item you missed. Leaving it empty BLOCKS
the draft → active flip (bin/validate-digest). A genuinely compromise-free plan uses the one-line honest
escape: "No material compromises because <reason>." Do NOT delete the heading. When this plan changes a
human-facing surface, add the operator-experience delta as one bullet (surface / today → after / regret).
-->

## Rules this work adds

<!--
List each rule that this work adds or changes. Use these six columns:
# | Rule | Kind | Where | Source | Basis.
# is the row number. Rule states who does what and when.
Where names the artifact section that states the rule.
Basis gives evidence for the source.
Kind is refusal, gate, limit, wait, prompt, or default.
Source is operator, code, or agent.
For operator, use Q<N>, prompt, or "<text>" (<repository path>) as the basis.
In a plan, D-Q<N> names a question in the design's open-questions file.
A question needs User Feedback. A prompt must not be a placeholder.
A quotation comes from User Feedback, a strategy Decision, or docs/north-star.md.
For code, use a repository path with an optional :<line> as the basis.
For agent, state why the agent chose the rule.
Escape a literal pipe in a cell as \|.
If this work adds no rule, write: No new rule because <reason>.
A plan under a design with a table lists only the rules that the plan adds or changes.
-->

## Preconditions

- Bullet list of prerequisites that must be true before execution starts.
- Include any required secrets, host access, or upstream tasks.

## Premise ledger

> **Ledger load-bearing live-state claims here** — counts, topology, "X has no backup", "verified <date>" stamps — as re-verifiable entries instead of prose, so the pipeline mechanically re-checks them at every downstream gate (review acceptance, `/exec-bundle` admission and resume, edit-time refresh) instead of an executor hitting a stale assertion live. A plan **re-declares any still-load-bearing `design.md` entry under the same `id`** (the plan's copy is authoritative where both are checked) and adds plan-specific ones. **Write `none` (the default below) if this plan asserts no live-state facts** — a plugin-content edit, a pure refactor, anything with no live infrastructure to read; a `none` body is a clean no-op at every venue under every mode.
>
> Each entry is a flat-keyed map in one fenced ` ```yaml ` block: `id` (kebab slug, unique within this ledger), `claim` (the prose assertion), `probe` (one **read-only** shell line — a probe is never an apply; the helper's fixed deny-lint refuses mutating probes and never runs them), `expect` (a predicate: `exit:<N>` | `eq:<str>` | `regex:<pat>` | `!regex:<pat>` | `int:<op><N>` where `op ∈ == != < <= > >=`), an optional `timeout:` (seconds), and the helper-written `observed` / `observed_at` (never hand-typed — `verify-premises stamp` writes them). Express an **absence** claim ("no backup exists") as a positive count probe with `int:==0`, never an empty-string match. Steer `ssh`/`pvesh`/`curl` probes to fail fast (`-o BatchMode=yes` and the analogues) so a missing credential times out instead of prompting.
>
> When `premise_gate ≠ off`, the authoring step runs `verify-premises stamp` to execute the probes and write the observations; fix any `DRIFT` (correct the claim **and** the `expect` predicate, then re-stamp — stamp never rewrites `expect`) before committing the draft. Full contract — grammar, predicates, venue table, deny-table, exit codes — is `plugins/sdlc/references/premise-ledger.md` in the plugin source. Replace the `none` below with a fenced yaml list when this plan has claims, e.g.:
>
> ```yaml
> - id: fleet-host-count
>   claim: "the apply targets exactly 27 hosts"
>   probe: "ansible all --list-hosts -i inventory/ | tail -n +2 | wc -l"
>   expect: "int:==27"
>   observed: "27"
>   observed_at: "2026-01-01T00:00:00Z"
> ```

none

## Operator experience

<!--
REQUIRED only when this plan has no preceding design (`bundle.yml` carries no
`derived_from_design:`). Delete this section — the heading and this comment — when this
plan derives from a design: the design's own `## Operator experience` section already
carries it, and there is nothing left for this plan to add.

When the section stays, replace this comment with ONE table when this plan adds or
changes an operator-facing interactive surface: a command the operator runs (kind `cli`),
a question an agent puts to them (kind `question`), or a screen they read and act on
(kind `ui`). A helper only agents call is not a surface; neither is a config file, a
runbook, or a log line.

| Surface | Kind | Change | Mockup |
| --- | --- | --- | --- |
| <one sentence naming the surface> | cli \| question \| ui | new \| modified | `mockups/<surface>.md` |

The `Mockup` cell is a backticked path relative to this bundle directory, or — for a `ui`
surface — a markdown link whose text is that backticked path and whose target is the
published page. Each mockup file holds the exact words and the exact screen the operator
will see, so that Accept binds them instead of binding prose.

When this plan touches no such surface, delete the table and write only this line:

No operator-facing interactive surface because <reason>.

Formats, the exhaustiveness list, the screen-mockup build rules, the lock, and the
amendment procedure are all in one shared contract. Read it before writing a mockup, and
do not restate it here:

  "$HOME/.local/bin/sdlc-asset" cat references/operator-mockups.md
-->

## Operator experience contract

<!--
REQUIRED whenever the bundle behind this plan has approved mockups — this plan's own
`mockups/` directory with an `approval.lock.json`, or (for a plan derived from a design)
the design bundle's. Replace this comment with ONE table that says which of the approved
states this plan builds, so a plan carrying one slice of a design is measured against its
own slice rather than against the whole. When the bundle has no approved mockups,
`operator-mockup coverage` has nothing to measure against and this section stays as-is.

| Surface | States this bundle builds | States a sibling builds |
| --- | --- | --- |
| `mockups/fleet-queue.md` | `s04`, `s07` | `s01`–`s03` |
| `mockups/queue-page/` | none | `a01`, `a02` |

Column 1 names the surface — the mockup file's stem, the screen mockup directory's name,
or the full path; the tool reduces a path to its key. Column 2 names the states this plan
builds; every further column is prose the tool ignores. A column-2 cell names a state with
an inline code span, and a span takes one of three forms:

| Form | Example | Means |
| --- | --- | --- |
| A full state id | `` `s04-empty-result` `` | That one state. |
| A state-id prefix | `` `s04` `` | The one state whose id starts with that prefix. Two matches is an error. |
| A range over two spans | `` `s01`–`s03` `` | Every state from the first to the second, in inventory order, ends included. |

A column-2 cell holding the bare word `none`, with no code span, means this plan builds
none of that surface. A plan that builds every state of every surface writes the single
word `all` in place of the whole table. A plan with no such section owns every state of
every surface, because a design that spawns one plan has no split to declare.

A task claims a state by naming it inside its own `*Verification:*` clause, with the
token `mockup:<surface>#<state-id>` written in full — unlike a column-2 cell, the state id
here does not resolve against the inventory, so it is never abbreviated.
`operator-mockup coverage` reads this table and refuses a plan that leaves an owned state
uncited.

Full grammar, the citation format, and the artifact-resolution rule are one shared
contract. Read it before writing a note, and do not restate it here:

  "$HOME/.local/bin/sdlc-asset" cat references/operator-mockups.md
-->

## Structural notes

Cross-task decisions or shape choices that apply to more than one task — anything an executor should know before running any task in this plan. Per-task files reference these rather than restating them. Examples: a shared abstraction approach, a load-bearing module pin, a dispatch convention. Drop the section if there's nothing cross-cutting.

## Failure-handling contract

If the plan inherits a failure-handling policy from a parent design (e.g. "every mutating step carries a `Re-run:` tag"), capture it here once so per-task files don't repeat it. Drop the section if the plan has no special policy.

## Tasks

The task list, statuses, and pointers to per-task files live in [`task-status.md`](task-status.md). Each row links to `tasks/task-NN-<slug>.md`. Add or remove tasks via `/edit-plan`; never inline a task's steps here.

A bundle for this plan should expand to (numbers are illustrative):

```
tasks/
├── task-01-<slug>.md
├── task-02-<slug>.md
├── ...
└── task-NN-closeout.md
worklogs/
├── task-01-<slug>.md
├── task-02-<slug>.md
└── ...
```

The **closeout task** (last entry in `task-status.md`) carries the gates that flip `implementation_status: active → completed`: all earlier task rows marked `completed`, every bundle-scoped symlink under the project's runtime/config tree resolved, gitleaks clean over the bundle, and `implementation_status` flipped to `completed` in the bundle's `bundle.yml`. See `TEMPLATE/task.md` for the closeout-task shape.

## Worklog

Per-task worklogs live in `worklogs/task-NN-<slug>.md` (one file per task, mirroring the `tasks/` layout). The executing agent updates only the worklog for the task currently in flight. See the global `AGENTS.md` "Top Level Project Instructions" for what belongs in a worklog.
