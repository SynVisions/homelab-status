# Bundles

Each bundle is a self-contained directory: `docs/bundles/<NNNN-slug>/`. A bundle captures one unit of work end to end — optionally beginning with a high-level **design** that gets agreement with the user, then proceeding to an **implementation plan** that the agent executes step by step.

Most bundles contain only an `implementation-plan.md`. Complex bundles add a `design.md` first. The skills that draft, review, and execute these bundles ship as the **`sdlc` Claude Code plugin** (`syntheticvisions/synvisions-agentic-sdlc`); invoke them via the prefixed slash form (`/sdlc:create-design`, `/sdlc:create-plan`, `/sdlc:review-plan`, `/sdlc:exec-task`, `/sdlc:exec-bundle`, etc.).

## Layout of a bundle

New plans use the **split layout** (one task per file). Older bundles still use the **monolithic layout** (all tasks inside `implementation-plan.md`). Both shapes coexist; tooling detects format by the presence of a `tasks/` subdirectory. Do **not** retroactively migrate older bundles — split-format only applies to plans drafted after this change.

### Split layout (current — what `/create-plan` produces)

```
docs/bundles/<NNNN-slug>/
├── design.md                    (optional — high-level: problem, options, recommendation)
├── design-open-questions.md     (optional — design-phase questions; required while design_status=draft has unresolved Qs)
├── implementation-plan.md       (mandatory once planning starts — slim overview + frontmatter; NO per-task steps)
├── plan-open-questions.md       (optional — planning-phase questions; required while implementation_status=draft has unresolved Qs)
├── task-status.md               (mandatory once planning starts — single source of truth for per-task state)
├── tasks/
│   ├── task-01-<slug>.md        (per-task: goal, steps, verifications)
│   ├── task-02-<slug>.md
│   ├── ...
│   └── task-NN-closeout.md      (last task — gates the active → completed flip)
├── worklogs/
│   ├── task-01-<slug>.md        (per-task execution log)
│   └── ...
├── scripts/                     (optional — bundle-scoped shell/Python helpers)
├── snapshots/                   (optional — point-in-time text/data captures)
├── audit/                       (optional — security/compliance scan output, recommendations, etc.)
└── perf-baseline/               (optional — benchmark inputs and results)
```

The split exists to keep `/exec-task`'s context window small: an executor reads `task-status.md` (small) to pick a task, then loads only the one `tasks/task-NN-<slug>.md` file plus its corresponding `worklogs/task-NN-<slug>.md`. The plan-level `implementation-plan.md` is loaded once for cross-task context (scope, structural notes, failure-handling contract) and not reloaded each iteration.

### Monolithic layout (legacy — pre-split bundles)

```
docs/bundles/<NNNN-slug>/
├── design.md                    (optional)
├── design-open-questions.md     (optional)
├── implementation-plan.md       (all tasks inline as ## Task N sections with step checkboxes)
├── plan-open-questions.md       (optional)
├── worklog.md                   (single file) or worklogs/<task-or-date>.md
├── scripts/                     (optional)
└── ...
```

Older bundles (everything in the index table prior to this layout change) keep this shape. Tools that touch a bundle should branch on `tasks/` existence: present → split layout; absent → monolithic.

### Templates

The plugin ships templates for both layouts under `plugins/sdlc/templates/`; the drafting skills copy them into new bundles automatically:

- `design.md` — design document (unchanged, both layouts)
- `open-questions.md` — reused for `design-open-questions.md` and `plan-open-questions.md` (the `<phase>` placeholder is filled in at copy time)
- `implementation-plan.md` — slim overview, split layout
- `task-status.md` — task-level status table, split layout
- `task.md` — one per-task file (also covers the closeout-task shape)
- `followup.md` — one per-follow-up file (slim shape; in-bundle, scaffolded by `/exec-task` mid-execution from a `triage-deviation` subagent verdict)
- `worklog.md` — one per-task worklog (used for both planned work-tasks and follow-ups)

## Numbering

- Sequential, 4-digit, never reused: `0001`, `0002`, …
- Numbers are assigned at bundle creation and never re-dated. The slug after the number is hyphenated lowercase.
- A bundle gets its number when it is created, regardless of whether it starts with a `design.md` or jumps straight to an `implementation-plan.md`.
- Choose the next available number by listing this directory.

## Canonical bundle flow

The skills shipped by the sdlc plugin are designed to compose. The full happy-path flow for a complex umbrella bundle looks like:

```
/create-design
  ↓ (drafts design.md + design-open-questions.md, status: draft)
/review-design                         ← optional but recommended
  ↓ (processes user feedback, resolves questions, flips status: accepted)
[umbrella case: spawn N child bundles]
  ↓
for each child bundle:
    /create-plan
      ↓ (drafts implementation-plan.md + plan-open-questions.md, status: draft)
    /review-plan                       ← optional but recommended
      ↓ (processes user feedback, resolves questions, flips status: active)
    /exec-task                         ← repeat per Task in the plan
      ↓ (ticks checkboxes, commits per Task)
    closeout (status: completed)
```

### Parallel-agent-safe flow

**Closeout** for every bundle — `/exec-task`-driven and `/exec-bundle`-driven alike — runs `bundle-merge --teardown` from inside the worktree. The helper acquires a workstation-local flock on the primary `.git/bundle-merge.lock`, rebases the branch onto the configured trunk branch (default `main`), atomically advances the trunk via `git update-ref` compare-and-swap, removes the worktree, and deletes the branch — all under the same lock. The orchestrator (or the user, for `/exec-task`) then calls `ExitWorktree` to re-anchor the session, and the run summary prints. The operator never runs `git checkout <trunk> && git merge --ff-only && git push origin <trunk>` manually; `bundle-merge` does not push to `origin`, so push cadence is the user's call.

**Drafting and acceptance** also run through `bundle-merge`:

- **Drafting** happens in `bundle/draft-<slug>` worktrees at `.claude/worktrees/draft-<slug>/`. The bundle directory is `docs/bundles/draft-<slug>/` and the frontmatter omits `number:` until first acceptance. `/create-design` and `/create-plan` create the `draft-<slug>` worktree and directory automatically.
- **First acceptance** (design or plan flipping from `draft` to `accepted` / `active`) calls `bundle-merge` in **rename mode**: allocates the next free `NNNN`, renames the bundle directory (`draft-<slug>` → `NNNN-<slug>`) and the branch (`bundle/draft-<slug>` → `bundle/NNNN-<slug>`), and lands the accepted file on the trunk. Subsequent acceptances (e.g., plan after design) run `bundle-merge` in **direct mode** (no rename — bundle is already numbered).
- **Umbrella designs** accept via `bundle-merge --umbrella <child-slug-1> <child-slug-2> ... --teardown`. The helper atomically allocates the parent number plus N consecutive child numbers, writes child stub directories under `docs/bundles/`, and rewrites all `[child-slug]` references in the parent design body to `NNNN-<child-slug>`.

An eligible bundle (frontmatter `autonomous_eligible: true`, see § Status →
`autonomous_eligible` for the criteria) can be driven end-to-end by `/exec-bundle <NNNN>`
instead of running `/exec-task` per task. The orchestrator spawns per-task executors,
routes deviations through `triage-deviation` without nesting, runs the mandatory
`advisor()` call inline, fast-forward merges to the trunk, and tears down the worktree.
Two entry points: invoke `/sdlc:exec-bundle <NNNN>` from inside Claude Code, or run
the plugin-shipped `exec-bundle <NNNN>` shim (or `claude-schedule "<time>" --worktree
<NNNN> -- --model opus --effort high "/sdlc:exec-bundle <NNNN>"` for scheduled runs)
from a shell. The `--worktree <NNNN>` flag tells `claude-schedule` to call
`wt-prepare` at fire time so the spawned `claude` session runs with cwd inside
`.claude/worktrees/<NNNN-slug>`, which the orchestrator's pre-flight requires.
`/sdlc:exec-bundle` enforces a per-task watchdog (`--task-timeout`, `--no-progress-window`; defaults `25m` / `12m`) that terminates a runaway executor cleanly. See the `exec-bundle` skill in the plugin for the full flag reference.

`/create-plan` may pause partway through drafting if it proposes a task list with N > 6 tasks (the reason-and-act sizing checkpoint). At that point `/create-plan` reasons about decomposability and then asks the user to pick one of two paths: proceed as one bundle, or split in place — promoting the current bundle to an umbrella and spawning child bundles without re-invoking `/create-design`. See § "What makes a good implementation plan" → `### Bundle sizing` for the rubric drafters use *before* the checkpoint fires.

For a simple single-bundle case, skip the design phase: `/create-plan` → `/review-plan` (optional) → `/exec-task`.

**The review steps are optional.** If the user wants to skip a detailed review pass for a low-stakes design or plan, they can flip status directly via `/edit-design` or `/edit-plan` (e.g. "accept this design without a review"). The acceptance gate (open questions all `RESOLVED` + user sign-off) still applies — it just lives in the edit skill instead of the review skill. Use the review path when you want adversarial probing; use the edit path when you've already mentally reviewed and just want to advance the lifecycle.

`/create-*` skills never flip status themselves. They draft, surface a recommendation, write a stub `*-open-questions.md` for the user to fill in, and stop. Acceptance is always a separate explicit step (review or edit), so the user is never surprised by an auto-accept.

## Bundle state survey

`bundle-survey scan` classifies every bundle in the project into one of the
lifecycle status buckets below, ordered oldest-first with umbrella children
grouped under their parent. It is a read-only, one-shot scan of on-disk
state — no server, no background process. A glance-able rendering of that
classification across the repo is the sdlc-dashboard Hub's job; see
`docs/reference/sdlc-dashboard-architecture-2026-08-01/README.md` for how a
Hub is commissioned.

`/sdlc:survey-bundles` removes any legacy per-repo bundle-survey daemon still
installed on this host, then reports whether a dashboard Hub is reachable and
where to find it.

Use `/sdlc:cleanup-worktrees` to act on stale-worktree bundles that the
classifier identifies; cleanup removes the dangling worktree state.

### Status buckets

The classifier reads existing-shape files (frontmatter in `implementation-plan.md` and
`design.md`, `task-status.md`, `placeholder.md`, the branch name in `refs/heads/`) and
classifies every bundle into exactly one of the following statuses. No new
files are required.

| Bucket | Description |
|--------|-------------|
| `pending-fix` | A `placeholder.md` exists and `recommended_lifecycle` is `fix` — a filed bug report waiting to be picked up with `sdlc-bug fix <slug>`. |
| `pending-design-creation` | A `placeholder.md` exists, no `design.md` or `implementation-plan.md` has been drafted yet, and `recommended_lifecycle` is not `plan-only`; the bundle is waiting for a fresh session to pick it up via `/sdlc:create-design`. |
| `umbrella-child-stub` | A child bundle created by `bundle-merge --umbrella` whose own `implementation-plan.md` has not been drafted yet (`implementation_status: none`). |
| `placeholder-only` | Legacy. Current plugin versions never emit this bucket — a placeholder is now bucketed by its `recommended_lifecycle` as `pending-design-creation` or `pending-plan-creation`. Listed because a payload from an older plugin can still carry it. |
| `pending-design-acceptance` | A `design.md` exists at `design_status: draft` with at least one `OPEN` question, or the design is `draft` and hasn't been accepted yet. |
| `pending-plan-creation` | Design is `accepted` but no `implementation-plan.md` exists (`implementation_status: none`) — or the bundle is a `placeholder.md`-only handoff whose `recommended_lifecycle` is `plan-only`, which skips the design phase. |
| `pending-plan-acceptance` | An `implementation-plan.md` exists at `implementation_status: draft`; the plan hasn't been reviewed and accepted yet. |
| `active` | `implementation_status: active` — work is ongoing. |
| `umbrella` | `implementation_status: umbrella` — an accepted umbrella design that intentionally has no plan of its own; work lives in child bundles. |
| `completed` | `implementation_status: completed` — the closeout task passed all gates and the bundle is done. |
| `archived` | `implementation_status: archived` — historical or superseded; will not run again. |
| `discarded` | `design_status: discarded` — the user decided not to pursue this design; no successor design is planned. |
| `superseded` | `design_status: superseded` — a later design replaces this one. |
| `abandoned` | `implementation_status: abandoned` — execution started but was halted and will not resume. |
| `stale-worktree` | The bundle's worktree directory exists under `.claude/worktrees/` but the corresponding git branch has been deleted — leftover state from an incomplete teardown. |
| `stale-worktree-broken` | The bundle's worktree directory exists but `git worktree list` reports it as broken (locked or prunable). |
| `unclassified` | None of the above predicates match — the bundle is in an unexpected state. Review the bundle directory manually. |

## When does a bundle need a design phase?

**Default to skipping `design.md`.** Add it (and pause for user agreement before drafting the implementation plan) only when **one or more** of the following apply:

- **Multiple plausible architectures.** There is more than one credible way to satisfy the requirement and the choice has consequences.
- **Cross-cutting impact.** The change spans multiple components, services, or layers of the system.
- **Spawns more than one implementation plan.** The work will eventually break into multiple sub-bundles (umbrella case).
- **Hard-to-reverse choices.** Data migration, irreversible topology changes, vendor or technology lock-in.
- **Operator-facing interactive surface.** The change adds or changes a command, a question, or a screen that the operator uses, and the design carries the mockup that the operator approves.

If none apply, a short "scope of this bundle" paragraph at the top of `implementation-plan.md` is sufficient context — no separate design needed.

## Placeholder bundles

A **placeholder bundle** captures a context-saturated session's findings so a
*fresh* session can resume them. When a working session uncovers a problem
worth a future bundle but its context window is heavily consumed,
`/sdlc:create-placeholder [slug]` writes the findings into a structured
`placeholder.md` handoff document on a new `bundle/draft-<slug>` branch —
without drafting a design or plan. It is the general-session analogue of a
graduation file (which captures deviations discovered *inside* an executing
bundle).

A fresh session resumes by running `/sdlc:create-design <slug>` or
`/sdlc:create-plan <slug>`: the skill detects the `placeholder.md`, folds its
content into the new design or plan, removes the `placeholder.md`, and drafts
from a clean context window. From there the bundle is an ordinary draft.

An un-picked-up placeholder bundle is harmless — it persists on its draft
branch like any un-advanced draft until you reclaim it with
`git branch -D bundle/draft-<slug>`.

## Bug reports

A **bug report** is an ordinary placeholder bundle on the trunk — a
`draft-<slug>/` directory holding a `bundle.yml` whose `recommended_lifecycle`
is `fix`, and a generated `placeholder.md` — with no branch and no worktree of
its own. It is readable and editable with the same tools as any other bundle
directory; no separate tooling is required to look at one.

File one with `sdlc-bug file --title "<one-line title>"`. Filing needs no
branch and no worktree: the record lands straight on the trunk.

A report gets one of three dispositions:

- **Fix it** — `sdlc-bug fix <slug>` creates a `fix/<slug>` branch and its
  worktree for the fix itself.
- **Hand it to the plan lifecycle** — `sdlc-bug bundle <slug> --lifecycle
  plan-only` (or `--lifecycle design+plan`) turns it into an ordinary draft
  bundle that `/sdlc:create-plan` or `/sdlc:create-design` picks up.
- **Decline it** — `sdlc-bug wontfix <slug> --reason "<why>"` closes it with
  a reason on record.

**`sdlc-bug fix` now requires a judgment before it starts.** It refuses a
report that carries no assessment, naming `sdlc-bug assess <slug>` as the
command that clears it, and it refuses again on a report whose assessment
says the tactical fix waits for a structural fix elsewhere. Both refusals
name a command that clears them and a flag that crosses them with a reason on
record; see `docs/runbooks/bug-intake.md` for the full procedure. It also
refuses a report with an operator note that no assessment answered yet, and
sdlc-bug assess <slug> clears that refusal.

A fix lands like any other change: commit the fix with a `Fixes-Bug: <slug>`
commit trailer and merge the branch normally. The merge reads the trailer and
marks the report fixed on the same trunk advance.

The bundle state survey buckets an open report as `pending-fix`, so it shows
up as open work alongside every other in-flight bundle.

`sdlc-bug lint` reports backlog hygiene findings — duplicate titles, reports
gone stale, a fix that landed without its trailer, and an abandoned fix
worktree — and prints the exact command to resolve each. Nothing prunes a
report on its own; `lint --prune` is a separate, confirmed step.

## What makes a good design

A `design.md` articulates the proposed architecture for a complex bundle and reaches user agreement on it. It is not an option-selection memo, and it is not an execution document.

**The body of the document is `## Design`.** That is where the architecture, lifecycle, failure modes, and end-to-end walkthroughs live. Everything before § Design frames what's being designed; everything after defends the chosen shape briefly. If the bulk of the document's word count is in `## Alternatives considered`, the design has not been written — it has been deferred.

- **Problem statement** — what we're trying to solve and why now. Concrete enough that the success criteria are obvious.
- **Goals and non-goals** — explicit in/out of scope. Non-goals are as important as goals.
- **Current state** — relevant snapshot of how things work today (only what the reader needs to understand the gap the design closes).
- **Design** — *the body of the document.* Architecture (named components and their responsibilities), lifecycle / data flow (how state moves through the system), failure modes & recovery (concrete failures and concrete responses), migration path (if applicable), and at least one end-to-end walkthrough of a realistic scenario. The user MUST be able to read this section alone and understand exactly what will be built — without cross-referencing `design-open-questions.md`. An implementation-plan drafter should be able to draft from this section without re-reading the alternatives appendix.
- **Why this design** — short prose (a few paragraphs) defending the chosen shape. Lead with the property of the problem that makes this shape fit. Reference § Goals where you make a tradeoff. Don't refight alternatives here.
- **Alternatives considered** — *appendix.* One paragraph per alternative: name, sketch, one-line reason it lost. The point is the audit trail, not exhaustive comparison. If a design genuinely has no alternative worth recording, a single sentence saying so is fine. Strawmanning alternatives to look thorough is worse than omitting the section.
- **Implementation plans this design will spawn** — name(s) and scope(s) of the `implementation-plan.md` files that will derive from this design. Single-bundle case: one plan in this same directory. Umbrella case: enumerate the new bundle numbers/slugs that will be created, each with its own bundle linking back via `derived_from_design`.
- **Bundle sizing surface (umbrella designs)** — if a design will spawn a single plan implying > 6 tasks, or an umbrella with N children where one child clearly carries > 6 tasks, surface that during design review. The reason-and-act sizing checkpoint lives downstream in `/create-plan`; design phase is the cheapest place to notice and split. See § "What makes a good implementation plan" → `### Bundle sizing` for the rubric.

`design-open-questions.md` is for tradeoffs the **user** has to decide — not for architectural choices the agent should be making. If a load-bearing decision lives in a Q, it's unresolved architecture; the agent's job is to fold the recommendation into § Design and only leave the user-facing tradeoff in the question.

A design becomes `accepted` only when the user has agreed to the design **and** every entry in `design-open-questions.md` is `RESOLVED`. After that, design edits require an explicit user check-in; new detail accumulates in the implementation plan(s) instead.

## Deviations, triage, and follow-ups

When task execution diverges from the plan (a bug surfaces, a step skipped, a verification surprise, an out-of-band recovery), three things happen in sequence:

1. **The executor investigates enough to brief.** Just enough to identify root cause, name the affected file/code paths, and (if it took a recovery action) describe what it ran. The executor does not classify the deviation itself — that's the next step.
2. **The executor invokes the `triage-deviation` subagent.** Invocation is via the Agent tool (`Agent(subagent_type: "sdlc:triage-deviation", ...)` — the `sdlc:` plugin-namespace prefix is required for the type to resolve), never as a slash command — slash-invoking it would inject the triage instructions into the executor's own conversation and stall execution. The subagent runs on a strong model (Opus, high effort) in fresh isolated context, reads the bundle's plan and remaining work-tasks on its own, and returns a verdict: `fix-in-flight`, `workaround+followup`, `graduate-to-new-bundle`, or `workaround+graduate`. There are now two graduation verdicts: `graduate-to-new-bundle` is blocking (stops the current work-task) and `workaround+graduate` is non-blocking (applies an in-task workaround and continues). See the `triage-deviation` agent in the plugin.
3. **The executor records the verdict.** Two places, two shapes:
   - **`tasks/task-NN-<slug>.md` § Deviations** — structured table row, one per deviation, with `Status` (set from the triage verdict: `fixed | workaround | not-a-bug | open`) and a `Follow-up` pointer (`paired with F<N>` for `workaround` rows; `—` otherwise — `fixed` rides the per-task commit). Audit trail a reviewer or closeout sweep can grep.
   - **`worklogs/task-NN-<slug>.md` § Deviations** — narrative prose under `### D<M> — <title>` headings: what happened, root cause, commands run, triage decision, action taken. The version a future operator reads to learn what *actually* happened.

The two are cross-linked by D-number. Real-time update rule: when a deviation occurs, both the table row and the narrative section land in the same turn — never batch.

When triage returns a graduation verdict, the executor additionally scaffolds a sibling graduation **bundle directory** — `<bundles_dir>/draft-<grad-slug>/` born on the originating bundle's branch — carrying a `bundle.yml` (with `derived_from_graduation: <origin-NNNN>:<task-NN>:D<N>`, `recommended_lifecycle`, `design_status` per the lifecycle hint, `implementation_status: none`) and a `placeholder.md` narrative populated from the triage payload's structured fields (`proposed_slug`, `proposed_scope`, `success_criteria`, `recommended_lifecycle`, `affected_surfaces`). For the **blocking** variant (`graduate-to-new-bundle`): the deviation row is updated to `Status: graduated` with pointer `→ draft-<grad-slug>/`, and the work-task's `task-status.md` row is flipped to `blocked`. For the **non-blocking** variant (`workaround+graduate`): the executor applies the workaround, sets the deviation row to `Status: workaround` with pointer `→ draft-<grad-slug>/`, and execution continues. In both cases the graduation bundle starts at `implementation_status: none` and is terminal-for-closeout — the originating bundle can close without the graduation being acted on, and `bundle-merge` numbers the `draft-<grad-slug>/` directory (allocating its `NNNN`) at the originating bundle's closeout. To spawn the follow-up bundle later, run `/sdlc:create-design <grad-slug>` (or `/sdlc:create-plan <grad-slug>`); those skills detect the existing bundle directory + `bundle.yml` and resume it as ordinary placeholder continuation.

## Open questions and the iteration loop

Open questions are tracked in a phase-specific file inside the bundle:

- **Design-phase questions:** `design-open-questions.md`, alongside `design.md`.
- **Planning-phase questions:** `plan-open-questions.md`, alongside `implementation-plan.md`. Umbrella children carry their own `plan-open-questions.md` in their own bundle, separate from the parent design's questions.

Each question carries a recommendation, a `### User Feedback` stub the user fills in, a `**Resolution:**` block the agent writes once the user has weighed in, and a `STATUS: OPEN | RESOLVED` marker. The drafting agent never types into `User Feedback`; the user does. The processing agent (typically `/review-design`, `/review-plan`, or just the next conversation turn) treats filled-in feedback as input, writes the resolution, flips the status, and folds the answer into the design or plan body so a future reader doesn't need to cross-reference.

**Interactive-first.** Drafting and review skills call `AskUserQuestion` in the same turn they write a question to the file, batching up to 4 questions per call. Each question's slate is: the recommendation (option 1, "Recommended"), the strongest alternative drawn from the `**Why this and not the alternative(s):**` line, and a "Defer to file" option for users who want to handle the question asynchronously in their editor. The auto-added "Other" lets the user reply with free-form prose — including asking the agent to re-frame the question with more background on the next turn. The file write is not optional — it is the durable audit trail. When the user answers in chat, the agent copies the chat decision into `### User Feedback` and writes the `**Resolution:**` block in the same turn. See the plugin's `open-questions.md` template for the canonical shape.

## What makes a good implementation plan

These are designed to be executed by AI agents. Good implementation plans are verbose and specific so the agent can complete them with high confidence. They have a clear set of execution steps and the minimal amount of runtime decisions required. They do **not** contain "rejected options" or brainstorming — that material belongs in `design.md` (if there is one) or is left out entirely. Bundle size matters as much as plan quality — see `### Bundle sizing` below before drafting the task list.

The most important thing to do in order to get to a good plan is to resolve all open questions with the user before plan execution. Where possible, provide a recommended answer rather than putting all the work on the user. If you can answer the question yourself by reading the code, using a skill, or invoking an MCP — do so.

Good plans have minimal to no human interaction required. When adding a step that requires human interaction, first consider whether it can reasonably be automated.

### Bundle sizing

Bundles work best at **≤ 6 tasks (excluding closeout)**. The sdlc plugin's skill suite is calibrated for that scale: drafting and review skills hold the whole bundle in a single context window, and large bundles carry real costs — reviewers miss the big picture, plans need many iteration cycles before they're executable, tangents accumulate, and orchestrator state and blast radius grow with N.

`/create-plan` carries a **reason-and-act sizing checkpoint at N > 6** that pauses drafting, reasons about decomposability, and offers an in-session choice: split in place (promote to umbrella + spawn children) or proceed as one bundle. Treat the checkpoint as the backstop, not the primary signal — the rubric below is what you reach for *before* drafting begins:

- **Target N ≤ 6 tasks (plus closeout) for a single bundle.** Closeout is always its own task and is not counted against the budget.
- **Prefer an awkward split over a single 8+ task bundle.** Splitting cost (cross-bundle coordination, sequencing, status-table duplication) is real but smaller than the cost of large-bundle context rot. If the only way to keep all related work in one bundle is to draft 10 tasks, split it.
- **Use umbrella designs for genuinely cross-cutting work.** When the work resists a clean split because it shares a single design decision, draft `design.md` first and have it spawn two or more child bundles via `derived_from_design`. Each child stays small; the umbrella design carries the shared context. See § "What makes a good design" for umbrella mechanics.
- **Don't pad to hit the cap.** The target is ≤ 6, not ≈ 6. A 3-task bundle is fine. A bundle that genuinely fits in two tasks should be two tasks.
- **The gate is non-negotiable, but the value isn't.** N = 6 is the current threshold; it may be retuned in the `create-plan` skill after a few real bundles. The rubric language in this section is pinned to the same literal — retune both together.

### Splitting work into tasks (split layout)

In split-layout plans, choosing the right task boundaries is what makes the per-file split actually pay off in token cost. Aim for:

- **One coherent unit of work per task** — a single integration, one module, one migration leg, one validation gate. A task should be runnable end-to-end without needing to read its siblings; cross-task context belongs in the plan-level `implementation-plan.md`.
- **Each task fits comfortably in an executor's context window** — roughly under ~300 lines of step content. If a task is ballooning, split it; if a task is one trivial step, fold it into a neighbour.
- **Tasks are committed independently.** `/exec-task` commits per task; if two units of work can't be cleanly committed apart, they're one task.
- **Closeout is its own final task.** The closeout gates (secret scan, symlink resolution, README update, frontmatter flip) live in `tasks/task-NN-closeout.md` and run via `/exec-task` like any other task.
- **Cross-task notes live in the plan, not the tasks.** Failure-handling contracts, dispatch shapes, load-bearing module pins go in `implementation-plan.md` § "Structural notes" or § "Failure-handling contract" once. Per-task files reference them.
- **Status is single-sourced.** `task-status.md` is the only place task-level status is recorded; per-task files have no `status:` frontmatter, so there is nothing to drift.

**Real-apply steps use `sdlc-apply`.** Any task step that runs a real (non-dry-run) deployment-apply command should be authored as `sdlc-apply [--host <h>]… [--artifact <glob>]… -- <apply cmd>`. The wrapper enforces apply-time freshness against `origin/<main>` and a per-host mutex. The `--check --diff` dry-run runs as a separate, earlier step and is never wrapped. The full convention (flag meanings, exit codes `3`/`4`, and the no-inline-secrets rule) is documented in `plugins/sdlc/references/apply-command-convention.md` in the plugin source.

## Premise ledger

A bundle's `design.md` and/or `implementation-plan.md` may carry a `## Premise ledger` section: load-bearing **live-state claims** (counts, topology, "X has no backup", freshness stamps) recorded as machine-re-verifiable entries instead of unfalsifiable prose. The `verify-premises` helper re-runs each entry's read-only probe and diffs observed-vs-expected at every downstream venue — review acceptance, `/exec-bundle` admission and resume, and edit-time trunk refresh — so a stated fact that has rotted is caught mechanically, in deterministic seconds, instead of by an executor hitting it live.

**Absent / `none` ⇒ no-op.** A document with no `## Premise ledger` section, an empty fenced block, or a section body of the single token `none` is a clean no-op at every venue under every mode. Plugin-content and pure-refactor bundles (no live infrastructure to read) pay nothing — write `none`.

Each entry is a flat-keyed map in one fenced ` ```yaml ` block:

| Key | Required | Meaning |
| --- | --- | --- |
| `id` | yes | Kebab slug, unique within its own ledger. A plan may re-declare a design entry under the same `id`; the plan's copy is authoritative at venues that check both. |
| `claim` | yes | The prose live-state assertion. |
| `probe` | yes | One **read-only** shell command line. A probe is never an apply — the helper's fixed deny-lint refuses mutating probes (`terraform apply`, `ansible-playbook` applies, `kubectl` mutations, …) and never executes them, in any mode. |
| `expect` | yes | A predicate: `exit:<N>` \| `eq:<str>` \| `regex:<pat>` \| `!regex:<pat>` \| `int:<op><N>` (`op ∈ == != < <= > >=`). Express an absence claim as a positive count probe with `int:==0`. |
| `timeout` | no | Per-probe timeout override in seconds (may lower, never raise the global budget). |
| `observed` / `observed_at` | no | Written **only** by `verify-premises stamp`; hand-edited values are overwritten on the next stamp. |

**Gate behavior.** The `premise_gate` config key (`off | advisory | enforce`, **absent ⇒ `off`**) controls whether a `DRIFT` blocks a lifecycle flip (`enforce`), warns-and-proceeds (`advisory`), or the whole track is skipped (`off`). Grammar/safety defects (`MALFORMED`, `DENIED`, stray bare-prose `(verified`) block acceptance under both `advisory` and `enforce`; `UNREACHABLE` (timeout, agentless session, budget-exhausted) warns loudly but never blocks at any venue. The full contract — entry grammar, predicate forms, the deny-table, exit codes, and which venue runs which mode — is `plugins/sdlc/references/premise-ledger.md` in the plugin source.
## Status

A bundle's lifecycle is tracked by two independent fields — `design_status` (the design phase) and `implementation_status` (the implementation phase). Both live in the bundle's **`bundle.yml`** manifest (see § "Bundle manifest (`bundle.yml`)" for the file that holds them); the content documents (`design.md`, `implementation-plan.md`, `placeholder.md`) carry no status frontmatter. This section documents the lifecycle *values*; `bundle.yml` is where they are stored. The two fields look like this in the manifest (a flat, scalar-only document — plain `key: value` lines, no `---` fence):

```yaml
number: 0001
slug: example-bundle
design_status: none             # one of: none | draft | accepted | superseded | discarded
implementation_status: active   # one of: none | draft | active | umbrella | completed | abandoned | archived
```

### `design_status`

- `none` — bundle did not warrant a design phase (most bundles).
- `draft` — `design.md` exists, not yet user-agreed. Set by `/create-design`. Cannot advance to `accepted` while any entry in `design-open-questions.md` is `OPEN`.
- `accepted` — user has signed off on the design and every open question is `RESOLVED`. Set by `/review-design` after user sign-off (or by `/edit-design` if the user explicitly skips the review step). Implementation plan(s) may now be written.
- `superseded` — a later design replaces this one; record the successor in the design body.
- `discarded` — terminal state for a design the user has decided not to pursue, with no successor design picking up the work. Distinct from `superseded` (a later design replaces this one). Set by `/sdlc:edit-design` via the explicit `draft → discarded` or `accepted → discarded` flip, which refuses to land without a non-empty `## Discard reason` section in the design body. Treated as terminal — to resume the work, supersede with a fresh design rather than re-labelling the discarded one. For triage purposes, index alongside `superseded`.

### `implementation_status`

- `none` — design accepted but no `implementation-plan.md` exists yet, and one is still expected. Use `umbrella` instead for parent designs that intentionally never get their own plan.
- `draft` — `implementation-plan.md` exists, not yet user-agreed. Set by `/create-plan`. Cannot advance to `active` while any entry in `plan-open-questions.md` is `OPEN`. `/exec-task` refuses to run a `draft` plan — accept it first.
- `active` — work is ongoing. Set by `/review-plan` after user sign-off (or by `/edit-plan` if the user explicitly skips the review step).
- `umbrella` — terminal state for an accepted **umbrella design** that spawns child bundles in *other* numbered directories and will never have its own `implementation-plan.md`. Set by `/review-design` or `/edit-design` at the moment the umbrella's `bundle-merge --umbrella ...` call lands (i.e. simultaneously with `design_status: draft → accepted`). Distinguishes "intentionally done — work lives in the children" from `none` ("plan still owed") at scan-time. Once children are spawned, the umbrella itself is not edited or executed; index it like a `completed` bundle for triage purposes.
- `completed` — set by the closeout task once its gates pass: every earlier task in `task-status.md` is `completed` (split layout) or every checkbox in `implementation-plan.md` is checked (monolithic), every bundle-scoped symlink pointing into the bundle is resolved (removed if temporary; underlying file `git mv`'d to its permanent location if it must persist), and the project's secret-redaction tool reports clean over the bundle (see "Secrets in bundles" below).
- `abandoned` — terminal state for a plan whose execution started but was halted partway through and will not resume. Distinct from `archived` (plan that never started) and `completed` (closeout passed). Set by `/edit-plan` via the explicit `active → abandoned` or `draft → abandoned` flip, which refuses to land without a non-empty `## Abandonment reason` section in the plan body. Treated as terminal — to resume the work, supersede with a fresh bundle. For triage purposes, index alongside `archived`.
- `archived` — historical or superseded; will not run again.

### `autonomous_eligible`

Gates whether `/exec-bundle` may run this bundle without per-task user supervision. Default is `false`; setting it to `true` is an opt-in act that must be justified at drafting time and validated at acceptance time. The field is set deliberately during `/create-plan` drafting, carried through by `/edit-plan` (flips in either direction require explicit user confirmation), and validated by `/review-plan` before the plan advances to `active`.

A bundle is **disqualified** from autonomous execution if any of the following apply:

- **Touches live infrastructure or shared systems:** any task runs a deployment-apply command in non-dry-run mode (e.g., `npm publish` without `--dry-run`, `flyctl deploy`, `prisma migrate deploy` against production), issues an MCP write call (any write tool exposed by your project's MCPs), or pushes to a release branch. **Disqualifies; `autonomous_eligible` must remain `false`.**
- **Requires strategic reasoning per task:** tasks that involve weighing trade-offs between options, deciding migration ordering against live state, or making architecture choices that Sonnet-level mechanical execution cannot make reliably. **Disqualifies; `autonomous_eligible` must remain `false`.**
- **Has unresolved external dependencies at execution time:** tasks where a step's correctness depends on out-of-band human coordination (vendor support ticket, hardware swap, cross-team scheduling). **Disqualifies; `autonomous_eligible` must remain `false`.**

Bundles that pass all three checks are eligible. Eligibility is a deliberate judgment made at drafting (`/create-plan`) and ratified at acceptance (`/review-plan`). It is not a heuristic scan; it is a decision the strong-model drafter / reviewer makes once, with their reasoning recorded in the "Scope of this bundle" paragraph of `implementation-plan.md`.

A project may set `autonomy_policy: autonomous`, in which case this field no longer selects the execution mode — but `/sdlc:exec-bundle` still reads it, and a `false` value makes the run print one disclosure line before the first task starts. The criteria above decide what the field should honestly say under either setting.

### `derived_from_design`

When a bundle's implementation plan derives from a design that lives in a *different* bundle (umbrella case), the bundle's `bundle.yml` sets `derived_from_design` to the design's bundle number:

```yaml
derived_from_design: 0017
```

This field is also surfaced by `bundle-survey scan` as the `derived_from` dimension so umbrella relationships are visible in the classified output a dashboard Hub renders — the child's own `design_status` typically reads `accepted` (inherited from the parent per the `/create-plan` umbrella-child convention), and the `derived_from_design` field in the child's `bundle.yml` points at the bundle whose `design.md` is the actual source. Stub child bundles created by `bundle-merge --umbrella` carry the field from the moment the parent design is accepted, even before their own `implementation-plan.md` is drafted; for those, `design_status` reads `none` until the child's `/create-plan` writes the inherited value into `bundle.yml`.

Status changes only update `bundle.yml`; **never move the directory between status tiers**. This keeps numbering stable and avoids breaking inbound links.

### `depends_on`

An **optional scalar** field that lists bundle numbers that must reach a terminal state before this bundle starts. The encoding is a **comma-joined** string of 4-digit bundle numbers:

```yaml
depends_on: 0042,0043
```

`depends_on` is **repo-wide**: a target may be any bundle in the repo, and the two bundles need not share an umbrella — neither needs one at all. The field is absent by default; only a bundle with an explicit sequencing dependency sets it.

Authoring-time validation is performed by `bin/validate-depends-on` (run automatically during `/create-plan` and surface in `/review-plan`). The validator rejects:

- **Self-edges** — a bundle that lists its own number.
- **Missing targets** — a bundle number that doesn't exist.
- **Cycles** — a dependency graph that contains a directed cycle.

The field is authored via `/create-plan` — see § "What makes a good implementation plan" for the authoring guidance. `bundle-survey scan` reports the resulting blocked/ready state for each child bundle based on this field; a dashboard Hub is what renders that state for a human to read.

#### Scope — repo-wide

A `depends_on` target can name any bundle in the repository, not just one that shares a parent grouping with this bundle. The two bundles involved don't need a common umbrella, and either one can stand on its own with no `derived_from_design` at all. Some wording higher in this section may still describe the field as sibling-scoped — that restriction has been lifted, and this subsection states the current rule. Self-edges, missing targets, and cycles are still refused, and the cycle search now spans the whole repository rather than one umbrella's subtree.

### `theme` and `priority`

Two further **optional scalar** fields, each set on one bundle at a time with `sdlc-roadmap set <NNNN|slug> theme <value>` or `sdlc-roadmap set <NNNN|slug> priority <value>`:

```yaml
theme: platform-hardening
priority: P1
```

Both feed the repository's ranked backlog order — one command reads every bundle's `theme`, `priority`, and `depends_on` together with this repository's roadmap document (if it has one) and computes a single ranked order of everything open. Neither field is required; an absent value simply ranks lower than a declared one.

A grooming pass fills both fields, along with the roadmap document's own themes and items, across the whole open backlog in one invocation, rather than one bundle at a time by hand. See `docs/reference/roadmap.md` for the full detail: the ranking rule, the roadmap document's shape, and the grooming pass.

### touches

An **optional scalar** field that lists the surfaces (hosts, resources, roles, playbooks, files) this bundle mutates. The encoding is a **semicolon-delimited** string of `<kind>:<id>` tokens:

```yaml
touches: host:fade;role:wazuh-agent;resource:udm-pro
```

Token kinds and their Gate-A surface rules (as registered in `bin/surfaces.tsv`):

| Kind        | Rule                  | Example                     |
| ----------- | --------------------- | --------------------------- |
| `host:`     | `exclusive,fresh-apply` | `host:fade`               |
| `resource:` | `exclusive`           | `resource:udm-pro`          |
| `role:`     | `advisory`            | `role:wazuh-agent`          |
| `playbook:` | `advisory`            | `playbook:site.yml`         |
| `file:`     | `advisory`            | `file:group_vars/all.yml`   |

**Absent by default.** The field is entirely optional; a bundle with no `touches:` declaration runs without any surface claim and is never blocked by Gate A. This preserves backwards compatibility for all existing bundles (FR5).

**Gate A** (the `/exec-bundle` admission gate) acts only on `exclusive`-rule surfaces (`host:` and `resource:`). When two concurrent bundles both declare an exclusive surface token, the second to reach Gate 3 is refused until the first merges. `advisory`-kind tokens (`role:`, `playbook:`, `file:`) are reported in the plan-time overlap warning but never drive exclusion — git merge handles those collisions.

**Fail-open at runtime.** Any unparseable `touches:` value, missing helper, or `sdlc-surface` error degrades to "this bundle declares nothing / runs unguarded" with a warning — never a hard block (NFR5).

Authoring-time validation is performed by `bin/validate-touches` (invoked automatically during `/create-plan` and surfaced in `/review-plan`). The validator accepts any well-formed semicolon-delimited scalar and rejects:

- **Unknown kind prefix** — a kind not in `{host, resource, role, playbook, file}`.
- **Empty id** — a `<kind>:` token with nothing after the colon.

An absent or empty field is always valid.

### goals

An **optional scalar** field that declares the primary-goal dispositions for this bundle. The encoding is a **semicolon-delimited** string of `<goal-slug>:<disposition>` tokens:

```yaml
goals: perf-budget:achieved_by:task-03;auth-rework:deferred:blocked-by-upstream
```

Valid disposition classes:

| Disposition | Meaning |
| ----------- | ------- |
| `achieved_by:task-NN` | Goal is satisfied by a specific task completing. |
| `achieved_by:task-NN+task-MM` | Goal requires multiple tasks. |
| `deferred:blocked-by-upstream` | Legitimately deferred — external dependency. |
| `deferred:descoped` | Legitimately deferred — consciously moved out of scope. |
| `deferred:split-to-followup` | Legitimately deferred — tracked in a follow-up bundle. |
| `deferred:suspect` | Deferred with no legitimate classification (triggers a gate block under `enforce`). |

**Absent by default.** The field is entirely optional; a bundle with no `goals:` declaration is never blocked by the goal gate. This preserves backwards compatibility for all existing bundles.

**Goal gate.** The `goal_gate` config key controls whether `validate-goals` blocks lifecycle flips (`enforce`), warns-and-proceeds (`advisory`), or is skipped entirely (`off`). Absent from config ⇒ `advisory` at runtime.

**`goals_ratified:`** — a parallel optional scalar field. A deferred goal whose `<goal-slug>:<disposition>` token appears in `goals_ratified:` is treated as explicitly ratified by the user and satisfies the gate even under `enforce`.

**Review panel tiering.** The `review_panel_tiering` config key controls whether the review persona panels are resolved against a rubric, so that a reviewer whose lens has no target in the artifact is skipped (`on`), or whether every panel always runs its full roster (`off`). It governs **both** review phases: `/review-plan` and `/review-design` alike. **Absent from config ⇒ `on` at runtime** — the rubric runs by default; an explicit `off` is unchanged from pre-rubric behavior, where every panel always runs its full roster with no classifier and no provenance record. When `on`, the `plan-risk-profile` classifier reads the artifact and `panel-resolve` applies the rubric against a non-reducible floor of four reviewers per phase that a destructive or unrecognized artifact grows further, up to the whole roster on a degraded resolve, and every skip is recorded with a reason code in the bundle's `panel-provenance.md`. The companion key `review_panel_overrides` lets you force a named reviewer always-on or always-off for this repository. See `plugins/sdlc/references/review-personas.md` § "Persona-panel dispatch contract" for the full contract. <!-- asset-path-ok -->

### `pipeline_policy`

An **optional scalar** field that controls how the Flow Conductor handles acceptance gates for this bundle. Valid values:

- `stop` (default when absent) — the Conductor surfaces every acceptance gate (plan-acceptance, design-acceptance) and waits for an explicit keypress. Absent ⇒ byte-identical to today's stop-at-every-gate behavior.
- `auto` — the Conductor auto-advances an eligible `plan-acceptance` gate when the open-question floor is clear and no blocking finding is present.

**Flow-Conductor-only.** This field is read exclusively by `/sdlc:flow`'s Conductor logic (`bin/flow-gate-policy`). It is inert for `/exec-task`, `/review-plan`, `/exec-bundle`, and every other skill.

**Absent ⇒ stop.** A bundle with no `pipeline_policy:` declaration behaves byte-identically to `pipeline_policy: stop` — no existing bundle is affected by the field's introduction.

Full contract — eligible-set, structural always-stop floor, fail-closed semantics — in the plugin's `references/pipeline-gates.md`.

## Persistent vs. bundle-scoped files

- **Persistent project artifacts** (things the project should durably keep): live in their natural location within the repo.
- **Bundle-scoped artifact that should be deployed *while the bundle is active***: lives in the bundle (`docs/bundles/<NNNN-slug>/scripts/`, `docs/bundles/<NNNN-slug>/configs/`, etc.) and is exposed to the broader project via a symlink from its natural location into the bundle. For example, a helper script shipped from `docs/bundles/<NNNN-slug>/scripts/<name>.sh` is symlinked from wherever the project expects to find it.

When the bundle closes (`implementation_status: completed`, `archived`, or `abandoned`), remove the symlink. If the artifact is now meant to persist, `git mv` the underlying file out of the bundle into its permanent location instead of leaving the symlink.

### Secrets in bundles

- Bundles must not commit plaintext secrets in any bundle file.
- This project doesn't have an encrypted-secrets pattern wired into bundles. If a bundle needs runtime secrets, surface them via the project's existing secret store (env vars, secret manager, etc.) rather than committing encrypted blobs to the bundle.
- Inventory tables in worklogs record variable **names** and source paths only — never values.
- A bundle moving to `implementation_status: completed` requires the project's secret-redaction tool to report clean over the bundle's contents, in both working-tree and full-history (`--git`) scopes. The pre-commit hook handles the staged-file case on every commit; the closeout requires the unscoped working-tree and full-history runs to verify nothing slipped past.
- A bundle-scoped script that the broader project sources via an env-file or runtime config cannot move to `completed` until either (a) the project-side reference is removed and the symlink under the persistent tree is `git rm`'d, or (b) the script graduates into its permanent location.

## Bundle manifest (`bundle.yml`)

Each bundle directory contains a `bundle.yml` file that carries the bundle's identity and lifecycle state: `slug`, `number`, `design_status`, `implementation_status`, `autonomous_eligible`, and optional `derived_from_design` / `derived_from_graduation` / `depends_on` / `touches` / `goals` fields. This is the authoritative source file for bundle status — skills, agents, and `bundle-merge` read and write it (the lifecycle *values* the `design_status` / `implementation_status` fields take are documented in § "Status" above). Use a dashboard Hub, or `bundle-survey scan --format json` directly, for an at-a-glance view of all bundle statuses.
