# NNNN — <Human-readable title>: design

> Delete this template's prose-style guidance once the real content lands. Sections may be reordered if it improves readability, but every section below should be present (or explicitly marked "N/A" with a one-line reason).
>
> **Identity and lifecycle state live in `bundle.yml`, not here.** This document is pure content — it carries no frontmatter. The bundle's `number`, `slug`, `design_status`, `implementation_status`, `autonomous_eligible`, and the `derived_from_*` relations are recorded in the sibling `bundle.yml` (see `docs/bundles/README.md` § Status). Skills resolve identity from `bundle.yml` plus the directory path.
>
> **The body of this document is `## Design`.** That's where the architecture, lifecycle, failure modes, and walkthroughs live. The earlier sections (Problem / Goals / Requirements / Current state) frame what's being designed; the later sections (Why this design / Alternatives considered) defend the chosen shape after the fact. If you find yourself spending most of your effort in `## Alternatives considered`, you are writing an option-selection memo, not a design — stop and shift the weight.
>
> **Be ruthless about tangents.** Only material that informs or articulates the design belongs here. Past-considered-and-discarded ideas, parallel tracks, and "for completeness" prose are noise; cut them. Git history is the audit trail for rejected options — the design body is not.

## Original user prompt

> _REQUIRED — replace this entire blockquote with the verbatim text of the user's `/create-design` invocation message, blockquote-prefixed (each line starts with `> `). For graduation-pickup mode (`derived_from_graduation:` is set in the bundle's `bundle.yml`), append a single-line blockquote pointer below the message (e.g. `> Picked up from graduation file <relative path>`). Do NOT paraphrase, summarise, or "interpret" — that is what `## Problem statement` and `## Goals` are for._

## Problem statement

What are we trying to solve, and why now? State the success criteria concretely — a future reader should be able to tell whether the implementation worked just by reading this paragraph.

## Before you approve

<!--
REQUIRED — the honest-compromise digest; if you only read one section before deciding, read this one.
Replace this comment with a ~30-second-scannable digest (target ≤ ~150 words / ≤ ~6 bullets) of this
design's BIGGEST compromises, hard tradeoffs, and DEFERRED / deliberately-not-done items — each stated
as RESIDUAL, NOT dissolved into "mitigated by X". The drafter authors it; the compromise-auditor adversary
validates it at /sdlc:review-design and folds in any material item you missed. Leaving it empty BLOCKS
acceptance (bin/validate-digest). A genuinely compromise-free design uses the one-line honest escape:
"No material compromises because <reason>." Do NOT delete the heading. When this design changes a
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
-->

## Goals

- One bullet per goal. Each goal is something the design must achieve.
- Order from most to least important; the design will trade off lower-priority goals first when forced.

## Non-goals

- Explicit list of things this design will *not* address. Non-goals stop scope creep and are as important as goals.

## Requirements

### Functional requirements

### Non-functional requirements

## Current state

Snapshot of how the relevant parts of the system work today — only enough for the reader to understand the gap the design closes. Link out to deeper references rather than restating them.

## Premise ledger

> **Ledger load-bearing live-state claims here** — counts, topology, "X has no backup", "verified <date>" stamps — as re-verifiable entries instead of prose, so the pipeline mechanically re-checks them at every downstream gate (review acceptance, `/exec-bundle` admission and resume, edit-time refresh) instead of an executor hitting a stale assertion live. **Write `none` (the default below) if this design asserts no live-state facts** — a plugin-content edit, a pure refactor, anything with no live infrastructure to read; a `none` body is a clean no-op at every venue under every mode.
>
> Each entry is a flat-keyed map in one fenced ` ```yaml ` block: `id` (kebab slug, unique within this ledger), `claim` (the prose assertion), `probe` (one **read-only** shell line — a probe is never an apply; the helper's fixed deny-lint refuses mutating probes and never runs them), `expect` (a predicate: `exit:<N>` | `eq:<str>` | `regex:<pat>` | `!regex:<pat>` | `int:<op><N>` where `op ∈ == != < <= > >=`), an optional `timeout:` (seconds), and the helper-written `observed` / `observed_at` (never hand-typed — `verify-premises stamp` writes them). Express an **absence** claim ("no backup exists") as a positive count probe with `int:==0`, never an empty-string match. Steer `ssh`/`pvesh`/`curl` probes to fail fast (`-o BatchMode=yes` and the analogues) so a missing credential times out instead of prompting.
>
> When `premise_gate ≠ off`, the authoring step runs `verify-premises stamp` to execute the probes and write the observations; fix any `DRIFT` (correct the claim **and** the `expect` predicate, then re-stamp — stamp never rewrites `expect`) before committing the draft. Full contract — grammar, predicates, venue table, deny-table, exit codes — is `plugins/sdlc/references/premise-ledger.md` in the plugin source. Replace the `none` below with a fenced yaml list when this design has claims, e.g.:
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
REQUIRED — what the operator will run, answer, or look at, written down before the code.
Replace this comment with ONE table when this design adds or changes an operator-facing
interactive surface: a command the operator runs (kind `cli`), a question an agent puts to
them (kind `question`), or a screen they read and act on (kind `ui`). A helper only agents
call is not a surface; neither is a config file, a runbook, or a log line.

| Surface | Kind | Change | Mockup |
| --- | --- | --- | --- |
| <one sentence naming the surface> | cli \| question \| ui | new \| modified | `mockups/<surface>.md` |

The `Mockup` cell is a backticked path relative to this bundle directory, or — for a `ui`
surface — a markdown link whose text is that backticked path and whose target is the
published page. Each mockup file holds the exact words and the exact screen the operator
will see, so that Accept binds them instead of binding prose.

When this design touches no such surface, delete the table and write only this line:

No operator-facing interactive surface because <reason>.

Formats, the exhaustiveness list, the screen-mockup build rules, the lock, and the
amendment procedure are all in one shared contract. Read it before writing a mockup, and
do not restate it here:

  "$HOME/.local/bin/sdlc-asset" cat references/operator-mockups.md
-->

## Design

**This is the body of the document.** Describe the architecture you are committing to, in enough detail that an implementation-plan drafter could draft from this section alone, without re-reading the appendix. Use the subsections below; add others as needed; mark a subsection N/A with a one-line reason if it genuinely doesn't apply (e.g. a pure-greenfield design has no migration path).

The design document MUST stand on its own. A reader should be able to understand the proposed system from reading this section alone, without cross-referencing `design-open-questions.md`. If a load-bearing detail lives in an open question, that question is unresolved architecture — fold the recommendation into this section and leave only the user-facing tradeoff in the question.

### Architecture

The components of the proposed system and how they fit together. Name the pieces (services, scripts, roles, modules, files), describe each one's responsibility in one or two sentences, and show the boundaries between them. A diagram is welcome but not required; clear named components with crisp responsibilities are.

### Lifecycle / data flow

How state moves through the system over time. For a service: request lifecycle, retry behavior, persistence boundaries. For a workflow: stage transitions, who triggers each stage, what artifacts each stage produces. For a migration: phase ordering and what's true at the end of each phase.

### Failure modes & recovery

What can go wrong, what the system does about it, and what a human has to do when automation can't handle it. Be specific — "we'll retry" is not a failure mode treatment. Name the concrete failures (component X crashes mid-write; network partition between A and B; concurrent operation collision) and pair each with the recovery story.

### Migration path *(if applicable)*

How we get from § Current state to the proposed design without breaking what's running. Phase ordering, rollback points, what's reversible at each step, and which existing in-flight work (other bundles, pending changes) the migration coexists with. Mark N/A for greenfield designs.

### End-to-end walkthroughs

Provide **two labeled kinds** of walkthrough — the second is required whenever this design changes a human-facing surface:

1. **Machine-verification walkthrough** — a concrete narrative of the system in action, naming the components from § Architecture as they participate, proving the mechanism works end-to-end. Add one for each non-trivial failure case too.
2. **Operator-usage walkthrough** — how a *human uses the thing after the bundle ships*, from their entry point: what they run, what they see, how they accomplish their goal. This is a **user story, not a machine story**. Writing it forces you to model how the operator actually lives with the change. A human-facing-surface design with a missing or weak operator-usage walkthrough is a `concern` at `/sdlc:review-design` (the `operator-experience` adversary scrutinizes this one).

Walkthroughs are the cheapest way to surface gaps that bullet-list architecture sections hide.

## Why this design

Short prose (a few paragraphs at most) defending the chosen shape. Lead with the property of the problem that makes this shape fit; reference § Goals where you make a tradeoff. This is not the place to refight alternatives — that's the appendix.

## Alternatives considered

**Appendix.** One paragraph per alternative, no more. Each entry names the alternative, sketches what it would have looked like, and gives the one-line reason it lost. The point is the audit trail and helping a future reader understand why other obvious paths weren't taken — not to demonstrate the agent considered every possibility. If a design genuinely has no plausible alternatives worth recording, this section can be a single line saying so; do not strawman alternatives to fill space.

### <Alternative name>

One paragraph: shape, single biggest reason it lost. Optionally call out blast radius / reversibility if those were the deciding factors.

### <Alternative name>

(Same shape.)

## Implementation plans this design will spawn

Identify the `implementation-plan.md` file(s) that will derive from this design once it's `accepted`.

- **Single-bundle case:** one `implementation-plan.md` lives in this same task directory. State that here and outline the major task-list shape it will take.
- **Umbrella case:** enumerate the new task numbers and slugs that will be created, each with its own bundle linking back via `derived_from_design: NNNN` in that bundle's `bundle.yml`. Briefly describe each sub-task's scope.

## References

- Links to upstream docs, related tasks, prior incidents, etc.
