# Roadmap

A roadmap is one document, `docs/roadmap.md`, that holds this repository's strategy: themes it is working toward and pieces of work that have no bundle yet. Two optional fields, `theme` and `priority`, live on each bundle's own manifest alongside it. One command reads both and computes a single ranked order of everything open.

## Getting one

Nothing creates this document unasked. It arrives only three ways, and all three ask first:

- **`/sdlc:setup`** asks once, the first time this repository is set up, if no roadmap exists yet.
- **`/sdlc:migrate-config`** asks once, on an upgrade, under the same condition.
- **A machine-wide fleet updater**, if one manages this repository, asks through its own decision ledger instead of by running either command in this repository by hand.

  See whether a roadmap question is pending for this repository:

  ```
  sdlc-fleet queue list
  ```

  Answer it — `create` to have the document created, `skip` to say this repository wants none:

  ```
  sdlc-fleet queue answer <id> --set create
  sdlc-fleet queue answer <id> --set skip
  ```

  An unanswered question creates nothing — the document is created only on the updater's next pass over this repository, and only once the recorded answer is `create`.

Whichever route asks, the answer is remembered. Once you have answered — created, skipped, or kept an existing file in another shape — the same question does not return.

## Invocation

Type:

```
sdlc-roadmap <verb> ...
```

if your shell already has the plugin's command directory on `PATH`. Otherwise:

```
"$HOME/.local/bin/sdlc-asset" exec bin/sdlc-roadmap <verb> ...
```

Every example below uses the bare form for readability; substitute whichever your shell needs.

## The verbs

| Verb | What it does | Typical invocation | What the output means |
| --- | --- | --- | --- |
| `arrive run` | Ranks eligible new work through the rules and a bounded model call. | `sdlc-roadmap arrive run` | The pass result; an absent setting turns on in a repository with a north star and grooming rules. |
| `arrive status` | Reads the arrival state, spend, alarms, placements, and refusal reasons. | `sdlc-roadmap arrive status` | Placement IDs identify changes that the operator can revert. |
| `arrive revert` | Restores one placement's previous value and basis. | `sdlc-roadmap arrive revert <id>` | The restore commit, or a refusal when a later decision changed the field. |
| `next` | Prints the first few nodes in ranked order — bundles and roadmap items together, one list. | `sdlc-roadmap next` (add `-n <count>`; default 5) | Each line is one node: its bundle number or item slug, its band and priority, its status (`ready`, `blocked by <target>`, `cycle`, or `waits for <node>` for a bug report whose tactical fix is deliberately held for that node's structural fix), its slug, and, for a blocked node, what is blocking it. |
| `list` | Prints every node in ranked order. | `sdlc-roadmap list` (`--ready` to drop a blocked, cycled, or waiting node; `-n <count>` to cap the list) | Same line shape as `next`, for the whole backlog rather than the first few. |
| `why` | Explains one node's position. | `sdlc-roadmap why <NNNN\|slug>` | Its own band and priority, its effective band and priority after inheriting from what it blocks, what raised it if anything did, its critical-path depth, and — unless it is ready — what blocks it, that it sits in a dependency cycle, or, for a waiting bug report, the node it waits for, the cause it names, and that node's own state. |
| `lint` | Prints every finding the ranking reported. | `sdlc-roadmap lint` | Findings grouped under headings: document-parse errors, unknown themes, dangling `depends_on` targets, targets that ended without completing, cycles, a `no next step` group for an open item with no bundle and no valid `recommended_lifecycle`, and a bound breach if ranking had to give up. `OK: no findings` when the document and the backlog are both clean. Exits `1` on any finding — treat this as the health check for the roadmap document and the fields on it. |
| `set` | Writes `theme`, `priority`, or `depends_on` onto one bundle's manifest by hand. | `sdlc-roadmap set <NNNN\|slug> theme <value>` (or `priority`, or `depends_on`) | On success, names the field, the value, and which copy it wrote — the live worktree copy for a bundle currently being worked, the trunk copy otherwise. A bundle with a live worktree must be set from inside that worktree; the trunk copy of a live bundle is not read by the scan, so a write there can be silently lost at merge. |
| `adopt` | Copies a matching roadmap item's fields onto a newly created bundle. Runs automatically at bundle creation — you do not type this yourself. | (automatic) | One `set <field>=<value>` line per field it copied. Nothing printed means the repository has no roadmap, or no item's slug matched the new bundle. |
| `review-stamp` | Stamps today's date onto the document's review header, so a stale roadmap is flagged. | `sdlc-roadmap review-stamp` (`--date <YYYY-MM-DD>` to backdate or override) | The old and new dates, then a line reminding you the write is an uncommitted change to a tracked file. |
| `init` | Creates this repository's roadmap document from the shipped starter, with both sections empty. | `sdlc-roadmap init` | The path it created. Refuses outright if the document already exists — it never overwrites, and there is no override flag. |
| `item` | Adds, changes, or removes one roadmap item row on the trunk copy of the document, as its own commit, from any checkout. | `sdlc-roadmap item add <slug> --title <text> --delivers <text> --recommended-lifecycle <design+plan\|plan-only\|change\|fix>` (or `item set <slug> <field> <value>`, `item set <slug> <field> --clear`, `item remove <slug>`) | The row it wrote or dropped, landed on the trunk. No uncommitted change is left behind. |
| `theme` | Adds, changes, or removes one roadmap theme row on the trunk copy of the document, as its own commit, from any checkout. | `sdlc-roadmap theme add <slug> --title <text>` (or `theme set <slug> <field> <value>`, `theme remove <slug>`) | The row it wrote or dropped, landed on the trunk. No uncommitted change is left behind. |
| `cause` | Changes or removes one row in the document's `## Causes` registry. A cause names a class of defects that one rework removes. Only a grooming pass creates a cause. These verbs commit on the trunk from any checkout. | `sdlc-roadmap cause add` refuses and names the grooming pass. `cause set <slug> <field> <value>` and `cause remove <slug>` change a cause that exists. | The row it wrote or dropped, landed on the trunk. Two fields are derived rather than written: setting `state` to `retired` stamps `retired_on` with today's date and setting it back to `active` or `tolerated` clears it, and setting `node` clears `fix_requested_on`. `remove` refuses while any bug report on the trunk still names the slug, and names the reports that do. |
| `causes` | Prints the cause table: one row per cause in the `## Causes` registry, showing how many defects it has produced and where its structural fix stands. Read-only — it writes no file, takes no lock, and makes no commit. | `sdlc-roadmap causes` (`--window-days <N>` to change the counting window; `--format json` for a parseable payload) | One row per cause, in the compute's own order (active causes first, then tolerated, then retired; within each group the most symptoms first): its title and state, the open, waiting, fixed, resolved-by-structural-fix and dropped symptom counts, the repositories the symptoms were filed from, the date of the last symptom and of the oldest waiting report, and the bundle or item where the structural fix would land with that node's state and rank. Then three closing counts over the reports that name no cause at all, the window in days, and a line for any cause slug a report names that the registry does not hold. The window bounds fixed symptoms only: an open, waiting, dropped or resolved-by-structural-fix symptom counts whatever its date. |
| `worksheet` | Prints every selected open node with the context a grooming pass reasons over. | `sdlc-roadmap worksheet --scope attention` | A report (markdown by default, or `--format json`): the node table with its current fields, write route and attention reasons, a bounded excerpt, the current findings and ranking, and a fingerprint over the blobs a later `apply` will write. |
| `check` | Validates one grooming proposal against the current repository state and writes the projection an operator reviews. Writes nothing to the document. | `sdlc-roadmap check <proposal.json> --out <projection>.md` | The projection: one table row per change, with its before value, after value, and reason — or a refusal naming what moved since the worksheet, or what about the proposal is malformed. |
| `apply` | Lands one accepted grooming proposal on the trunk as one commit, then runs the bug handoffs that commit cannot carry. | `sdlc-roadmap apply <proposal.json>` | The commit sha and the change and file counts — or, if a handoff after a landed commit failed, the `apply --resume <sha>` command that finishes the job. |

Run `sdlc-roadmap <verb> --help` for every flag; the table above covers what an operator needs day to day, not the full argument grammar. `item`, `theme`, `worksheet`, `check`, and `apply` are covered further in § "Grooming the backlog" below, because they exist to serve one pass rather than everyday reading.

An item whose `recommended_lifecycle` is `fix` is retired automatically: `bundle-merge` removes an open item from the trunk document the moment the bundle branch `fix/<slug>` lands, because that landing is the fix the item asked for.

A bug report's `cause` field, checked against the `## Causes` registry above,
does not fill itself in. `sdlc-bug fix` now requires a judgment first: it
refuses to start on a report that carries no assessment, naming
`sdlc-bug assess <slug>` as the command that clears it, and it refuses again
on a report whose assessment says the tactical fix waits for a structural fix.
It also refuses a report with an operator note that no assessment answered
yet, and sdlc-bug assess <slug> clears that refusal. See
`docs/runbooks/bug-intake.md` for the full gate procedure.

## The north star and the grooming rules

The north star in `docs/north-star.md` states this repository's direction, tenets, and work that it does not do.
`docs/north-star-changelog.md` records changes and retired anchors in a `Retired` table column.
The statement has anchor `north-star`. Tenets use `T<N>`. Work that the repository does not do uses `N<N>`.
An `@docs/north-star.md` line in `CLAUDE.md` imports the document into the project's instructions.
Run `/sdlc:north-star` to write or refresh the north star.
A hand edit stays valid.

```bash
sdlc-roadmap north-star show
sdlc-roadmap north-star show --format json
sdlc-roadmap north-star stamp
```

`show` reads the current checkout and reports an absent document without a failure.
`stamp` commits today's UTC date as `reviewed` on the trunk.
It refuses an absent document and does not create one.
The north star's `review-every` period defaults to 90 days.

### Read and change a rule

The optional `## Grooming rules` section in `docs/roadmap.md` holds a fenced YAML list.
Each rule records a condition, a result, and the decision that supports it:

```yaml
- id: r1
  when: work removes a repeated defect
  then: P1
  source: operator
  said: 2026-10-03
```

`when` is text for the agent to judge. A rule can split `when` into two optional keys: `facts`, one plain line that a tool decides from the record of a node, and `judgment`, the part that no fact decides. A rule with neither key counts as all judgment. `then` is `P0`, `P1`, `P2`, `P3`, `hold`, or `not-done`.
`source` names `operator` or comma-joined north star anchors.
A `not-done` result requires only `N<N>` source anchors.
A rule is live when it has no `removed` key and its source anchors still exist.
Without a north star, only a rule with `source: operator` can be live.
Earlier rows take precedence over later rows.

```bash
sdlc-roadmap rule add --when "work removes a repeated defect" --then P1 --source operator
sdlc-roadmap rule move r1 --to 1
sdlc-roadmap rule replace r1 --when "work removes a repeated defect" --then P0 --source operator
sdlc-roadmap rule remove r2
sdlc-roadmap rule split r1 [--facts <line>] [--judgment <line>]
```

Each command commits on the trunk from any checkout.
`add` allocates a new identifier and defaults to the last position; `--at <N>` selects another position.
`move --to <N>` counts rows without a `removed` key, starting at 1.
`remove` adds a removal date and keeps the row.
`replace` marks the old row as removed and inserts a new identifier beside it.
`when` and `then` never change under the same identifier; `facts` and `judgment` may change.
`add` and `replace` accept `--said <YYYY-MM-DD>`, `--note "<text>"`, `--facts <line>`, and `--judgment <line>`.
`split` sets or clears the `facts` and `judgment` of a live rule in place; an empty value clears a key.

A rule placed above other rules clears their decisions in the same commit.
The command clears `priority_by` on matching items and trunk bundle manifests, but keeps their priority values.
The next pass must decide their basis again. Your own decisions stay in place.
The grooming pass uses these rules to decide priorities.

### Record a priority and select the order

`sdlc-roadmap set <target> priority <band>` now records `priority_by: operator`: the value is yours.
`sdlc-roadmap check` refuses a grooming proposal that changes such a priority.
`item set <slug> priority <band>` records the same basis for an item.
To record a rule's decision instead, use `sdlc-roadmap set <target> priority <band> --by <rule>`.
The rule must be live, and its `then` must equal the band.
For an item, use `item set <slug> priority_by <rule>` after its priority matches the rule.

The header key `rank-by` selects `themes` (the default) or `rules`.
Rules mode ignores theme horizons and states; held and dropped nodes keep their separate bands.
At the same effective band and priority, your decisions precede rule decisions, then undecided nodes.
Rule decisions follow rule order. A removed rule or a missing source makes its decision undecided.
A block that does not parse uses theme order. `list`, `next`, and `why` print this fallback line:

```text
sdlc-roadmap: rank-by: rules is not in effect: the grooming rules block does not parse; ranking by themes (see sdlc-roadmap lint)
```

Run `sdlc-roadmap lint` to see invalid rules, missing anchors, retired-anchor reuse, or an invalid `rank-by` value.

## Grooming the backlog

Run `/sdlc:north-star` first when the repository has no grooming rules.
The interview asks about five rounds of questions, with one page for each round.
It saves the north star and the rules in one commit after your confirmation.
The save report gives the undo command, `git revert <sha>`.

Run `/sdlc:groom-roadmap` to apply those rules to the open backlog.
It sets each priority from a rule.
It asks one round of four questions at most about items that no rule decides.
It lands one commit with no accept page.
Its short report shows the result and the undo command, `git revert <sha>`.

`sdlc-roadmap set <NNNN|slug> priority <band>` records the value as your decision.
No later pass changes that priority without your answer.
Use `--unattended` on either skill when no operator can answer.
The interview does not start; the grooming pass writes only decided changes and reports what waits.

**What the pass does not do.** It never creates a bundle, never starts work on
one, and never pushes. A landed groom is a trunk commit like any other —
`push_policy` governs whether and when it reaches `origin/main` — and it is
reversed with an ordinary `git revert` on the trunk checkout.

### The proposal file

Whichever answer you give, the pass works from one proposal file — the thing
`check` validates and `apply` lands. Its contents are **JSON**, regardless of
the extension on disk (it is named `proposal-<timestamp>.json`). Find the
current one, if you want to look at it or edit it by hand, with:

```
"$HOME/.local/bin/sdlc-asset" exec bin/sdlc-common-path sdlc-groom
```

No file listing in your editor or project tree shows this directory — it sits
inside the git common directory, one level below whatever your working
checkout is, so it is reachable from any checkout.

The file carries four required header keys and a list of changes:

- `fingerprint` — the digest `worksheet` printed over the `blobs` table beside
  it.
- `blobs` — the per-path table that digest was computed over.
- `scope` — the worksheet scope this proposal was composed from.
- `changes` — the list of edits, non-empty.

Two more keys are optional: `review_stamp` (default `false`) and `guidance`
(default `"none"`, or `"stub"`); a fifth, `questions`, is the reasoning agent's
own list of what it could not decide — nothing else reads it, and the apply
prints it back to you verbatim.

Each entry in `changes` names a target, an operation, and why:

```json
{"target": "item:<slug>",        "op": "set",
 "fields": {"priority": "P1"},   "reason": "<one line>"}
```

Targets take one of four forms — `theme:<slug>`, `item:<slug>`,
`bundle:<NNNN or slug>`, `bug:<slug>` — and an operation is one of four:
`add`, `set`, `remove`, or `wontfix`. `add` and `remove` are for the two
document rows only (`theme` and `item`); `wontfix` is for a bug report only.
Every change carries a non-empty, single-line `reason`: `check` refuses one
that has none, because that line is what lands in the commit body.

A `set` on a `theme:` or `item:` target can clear an optional field. Give
the field the JSON value `null`, for example `"fields": {"depends_on": null}`,
and the apply removes the field from the row. `slug` and `title` never clear.
A field of a `bundle:` or `bug:` target never clears. A clear of `priority`
also clears `priority_by`. Under `rank-by: rules`, a clear of `priority`
needs an answer.

`check` refuses a proposal that makes a bug report wait on a node when that
node depends on the report, directly or through other nodes. The report and
the node would then wait on each other. To break the loop in the same
proposal, remove the report from the node's `depends_on`.

**The only part of the file you edit is the `changes` list.** Leave
`fingerprint` and `blobs` alone. They are the header the tool uses to notice
the repository moved since the worksheet was printed — not something you
compute or maintain by hand. If the repository moves before you land the
file, `check` and `apply` both refuse with a stale-blob message rather than
silently applying against stale state; re-running the worksheet and
re-grounding the header costs one extra question, never a hand edit to a
digest.

Worksheet scopes are `attention`, `all`, `items`, `bundles`, `bugs`, `causes`, `theme:<slug>`, and `describe`.
The `describe` scope selects rows with no valid plain description, with at most 60 entries per pass.

#### Proposals with a basis

A proposal enters basis mode through `answers`, `north_star`, `rechecked`,
a change with `basis`, or a `rule:` or `header:` target.
Every change in that mode needs a `basis`.
The `changes` list can be empty when the proposal carries other operations.
Keep the worksheet's `blobs` entries for `docs/roadmap.md` and `docs/north-star.md`.
The check requires both entries, including `absent` for a missing north star.

| Basis | Permitted changes |
| --- | --- |
| `rule:<id>` | Set `priority` to the named rule's band. Set `theme` when `rank-by` is `themes`. A `not-done` rule permits a bug closure or an item's `state: dropped`; the reason names a source anchor. |
| `answer:<n>` | Make a change that the recorded operator answer permits. This basis is required for rules, the rank header, and the north star. |
| `housekeeping` | Remove shipped, redundant, or orphan item rows. Set only `recommended_lifecycle` on an item. Remove entries from a cause's `symptoms` list. |
| `verdict` | Set only a bug's `cause` and `tactical_fix`, or close it with `wontfix`. An assessment or closure entry must name that report. |
| `describe` | Set only `delivers` on an `item:` or `bug:` target that has no valid description. |
| `class` | Add a cause with its open rework node, merge causes into a class, or set or remove a cause. Add its item node. Set only a bug's `cause` and `tactical_fix`. |

The tool derives `priority_by` from a priority change's basis.
Do not put `priority_by` in the field map of a basis-mode change.
An operator priority decision needs an `answer:` basis for another priority or close change.
Basis mode refuses `guidance: "stub"`.

Two more targets record the rules and the rank mode:

| Target | Operations and fields |
| --- | --- |
| `rule:r<N>` | `add`, `remove`, `replace`, `move`, or `set`. An `add` or `replace` supplies `when`, `then`, and `source` in `fields`. A `set` supplies `facts`, `judgment`, or both in `fields` and needs an answer basis. A `replace` names the new identifier in `replacement`. A `move` supplies a positive integer `position`; an `add` can also supply it. |
| `header:rank-by` | `set` with `fields: {"value": "rules"}` or `fields: {"value": "themes"}`. |

The tool assigns each added rule the next identifier.
A proposal must name that identifier.
The answer's date supplies the rule's `said` date.

The top-level keys record operator answers and guidance changes:

| Key | Value |
| --- | --- |
| `answers` | A list, which can be empty. Each entry has a positive integer `n`, `question`, `choice`, and a `date` in `YYYY-MM-DD` format. Optional `text` holds the free-form answer. Answer numbers must be unique. |
| `north_star` | An object with `file`, `summary`, and `basis: "answer:<n>"`. Optional `import` defaults to `false`. Optional `keep_anchors` defaults to `false`; when `true`, `check` refuses a draft that drops an anchor of the trunk's north star or changes its `reviewed:` date. The file path is relative to the proposal's directory. |
| `documents` | A list of objects with `path`, `file`, and `basis: "answer:<n>"`. Each writes a strategy record, a file at `docs/strategy/<date>.md`, in the same commit. A record is create-only: `check` refuses a `path` that already exists on the trunk. The `file` path is relative to the proposal's directory. A proposal with `documents` can carry an empty `changes` list. |
| `rechecked` | A list of `bundle:<id>`, `bug:<slug>`, or `item:<slug>` targets. These decisions remain valid when the proposal overtakes their rules. |

The north star write lands the checked document and one change log row.
The row records the summary, retired anchors, and the answer that the basis names.
With `import: true`, the same commit adds `@docs/north-star.md` to `CLAUDE.md` when needed.
Rules and node changes land in that commit too.
The apply compares both guidance blobs again under the trunk lock.
A changed blob causes exit 4 and no write.

A valid basis-mode proposal needs no acceptance answer or receipt.
After a successful check, `check` prints one gate line:

```
sdlc-roadmap: check: gate: none
```

A legacy proposal uses the grammar above and keeps its acceptance gate.
Its successful check prints `sdlc-roadmap: check: gate: accept`.

### Two things worth knowing before your first pass

**Run the interview first.** `/sdlc:north-star` writes the north star and the rules that the pass uses.
With no rules, the pass makes housekeeping changes only; it changes no priority.

**The worksheet has a size cap.** `worksheet` refuses a selection whose
markdown sheet is above 400,000 bytes. The refusal names two `--limit` values:
one for the whole selection, and one for the part that fits under the cap.
Any `--limit` crosses the cap. A sheet that `--limit` cuts writes a `narrowed
to …` line. Under `--scope all`, that sheet prints the scope `all-partial`, and
`check` refuses a `review_stamp` on it. Only a pass that reads the whole backlog
earns the stamp.

## The strategy sweep

Run `/sdlc:strategy-sweep` about once a quarter, and after a north-star refresh.
It reads the completed and open work against your north star, asks you to confirm that read, and pitches a few large ideas that move it.
Each accepted idea lands as a roadmap item in the `idea` state with a next step, and no work starts until you run that step.
It needs a north star, so run `/sdlc:north-star` first when the repository has none.

One commit holds the sweep result: a record at `docs/strategy/<date>.md`, the accepted items, and any north star, rule, or theme change that you confirmed.
The record carries the assessment, each pitch with your decision, and your answers.
The dashboard's Docs tab shows it under `strategy/`.
Undo a landed sweep with `git revert <sha>` on the trunk checkout.

Print the pitch of an accepted item with `sdlc-strategy pitch <slug>`.
`/sdlc:create-design <slug>` and `/sdlc:create-plan <slug>` start from that pitch.
The sweep saves through `sdlc-roadmap apply` with the `documents` key and `keep_anchors: true` on its north star change, so a sweep can reword the north star but cannot retire an anchor; only `/sdlc:north-star` retires one.
The record entry of its proposal looks like this:

```json
"documents": [
  {"path": "docs/strategy/2026-11-01.md", "file": "record.md", "basis": "answer:1"}
]
```

A save that waits on a held lock keeps its proposal, and `/sdlc:strategy-sweep --apply <path>` lands it later.

## Two rules that are not guessable

**`init` and `review-stamp` refuse a linked worktree; `item`, `theme`, and `apply` do not.** Both `init` and `review-stamp` write the shared checkout's working tree directly, so both refuse to run from inside a bundle worktree — run them from the trunk checkout. `item`, `theme`, and `apply` read and write the committed trunk blob instead, so all three run correctly from **any** checkout, a linked bundle worktree included. A hand edit to `docs/roadmap.md` still has to happen on the trunk checkout, the same as any other file only the trunk branch tracks; only these three verbs bypass that requirement.

**`item`, `theme`, and `apply` each land their own commit; `review-stamp` and a hand edit do not.** `review-stamp` writes the new date straight to the working tree and stops there — it does not commit, and neither does a hand edit to the document. Commit either yourself. `item`, `theme`, and `apply` are different: each is a locked compare-and-swap write against the trunk blob that lands as its own commit, with nothing left uncommitted afterward.

## Refusals and findings

| You see | It means | What to do |
| --- | --- | --- |
| `init: ... already exists; not overwriting` | A roadmap document is already there. | Nothing to do, or edit the existing document by hand if you meant to replace its content — `init` will not do that for you. |
| `init` / `review-stamp`: `refusing to run from a linked worktree` | You ran the command from inside a bundle worktree. | Re-run it from the trunk checkout. |
| `set`: `refusing --trunk on '<target>' ... trunk copy ... may discard a write` | You tried to write the trunk copy of a bundle that has a live worktree. | Run the write from inside that worktree instead. |
| `set`: `'<target>' matches N bundles` / `matches no bundle` | The number or slug you gave is ambiguous or unknown. | Give the exact bundle number, or check the slug against `list`. |
| `lint` findings under `dangling targets` | A `depends_on` names something this repository does not have — no bundle, no roadmap item. | Fix the typo, or add the missing item to the roadmap, or drop the dependency. |
| `lint` findings under `unknown themes` | An item or bundle names a `theme` no `## Themes` entry declares. | Add the theme entry, or correct the name. |
| `lint` findings under `cycles` | Two or more nodes depend on each other in a loop. | Break the cycle by dropping or re-pointing one `depends_on`. |
| `lint` findings under `no next step` | An open item has no bundle behind it and no valid `recommended_lifecycle`, so it names no next step for a grooming pass to take. | Set `sdlc-roadmap item set <slug> recommended_lifecycle <design+plan\|plan-only\|change\|fix>`, or run a grooming pass, which decides it for you. |
| `lint` findings under `document lint` | The document itself has a parse problem — a bad date, a stray line inside a fenced block, an out-of-range `review-every`. | The finding names the line; fix it there. |
| `adopt` prints a refusal and the bundle-creation command stops | A roadmap item matched the new bundle but its fields could not be written cleanly — two items share a slug, a value failed validation, or a `depends_on` names work with no bundle yet. | Read the message, fix the roadmap item or the target, and re-run bundle creation. |
| `check`: a defect list, one line per change, for example `carries no reason; every change states why, and the ...` | Your proposal disagrees with the repository state it was judged against — a duplicate target, a missing reason, a target that already exists or does not. Nothing is written. | Fix each named change in the proposal file and re-run `check`. |
| `check` / `apply`: `<path> moved since the worksheet: expected <sha>, found <sha>` | A blob your proposal's `fingerprint` was computed over has changed since you ran `worksheet`. Nothing is written. | Re-run `worksheet`, re-ground the proposal's `fingerprint` and `blobs` against the fresh copy, drop any change whose target vanished, and re-check. |
| `apply`: `the composed document did not read back as the changes ...` | The serializer's own round-trip proof failed. Nothing is written — this is a plugin defect, not a state problem. | Stop and report it; do not retry the same proposal. |
| `apply`: `the trunk lock was held for the whole bounded wait ... nothing was written` | Something else — usually a merge — held the trunk lock for the length of its own gate, which can run for minutes. Nothing is written. | Re-run `apply` once the other operation finishes. |
| `apply`: `the grooming commit <sha> LANDED; only the handoff(s) for <slugs> did not` | The document and manifest changes landed as one commit; a bug handoff afterward failed. | Run `sdlc-roadmap apply --resume <sha>` to finish just the failed handoffs. |

## Migrating an existing roadmap

A repository that already keeps its own hand-built roadmap document moves that content into the shape above by hand. Nothing parses the old file, and no content is converted automatically — this is a person's editing task, not a command.

1. Copy the old file aside (for example, `cp docs/roadmap.md docs/roadmap.md.old`, or wherever the file lives today).
2. Create the shipped document with `sdlc-roadmap init`.
3. Read through the old file and move each unit of content into an entry: a strategic direction becomes a `## Themes` entry (`slug`, optionally `title`, `horizon`, `state`); a specific piece of not-yet-started work becomes a `## Items` entry (`slug`, optionally `title`, `theme`, `priority`, `depends_on`, `state`, `shadow`, `recommended_lifecycle`). A large file moves over section by section rather than all at once.
4. Run `sdlc-roadmap lint` after each batch of entries. Fix what it reports before moving on to the next batch — a dangling target or an unknown theme is easiest to place while its source text is still in front of you.
5. Once every unit of content has a home and `lint` reports `OK: no findings`, delete the copy from step 1.

This is real work for a large file. Nothing in this command shortens it; the value is in the ranked order you get once the content is in place.
