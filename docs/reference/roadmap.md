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

## The eight verbs

| Verb | What it does | Typical invocation | What the output means |
| --- | --- | --- | --- |
| `next` | Prints the first few nodes in ranked order — bundles and roadmap items together, one list. | `sdlc-roadmap next` (add `-n <count>`; default 5) | Each line is one node: its bundle number or item slug, its band and priority, its status (`ready`, `blocked by <target>`, or `cycle`), its slug, and, for a blocked node, what is blocking it. |
| `list` | Prints every node in ranked order. | `sdlc-roadmap list` (`--ready` to drop blocked nodes; `-n <count>` to cap the list) | Same line shape as `next`, for the whole backlog rather than the first few. |
| `why` | Explains one node's position. | `sdlc-roadmap why <NNNN\|slug>` | Its own band and priority, its effective band and priority after inheriting from what it blocks, what raised it if anything did, its critical-path depth, and — unless it is ready — what blocks it or that it sits in a dependency cycle. |
| `lint` | Prints every finding the ranking reported. | `sdlc-roadmap lint` | Findings grouped under headings: document-parse errors, unknown themes, dangling `depends_on` targets, targets that ended without completing, cycles, and a bound breach if ranking had to give up. `OK: no findings` when the document and the backlog are both clean. Exits `1` on any finding — treat this as the health check for the roadmap document and the fields on it. |
| `set` | Writes `theme`, `priority`, or `depends_on` onto one bundle's manifest by hand. | `sdlc-roadmap set <NNNN\|slug> theme <value>` (or `priority`, or `depends_on`) | On success, names the field, the value, and which copy it wrote — the live worktree copy for a bundle currently being worked, the trunk copy otherwise. A bundle with a live worktree must be set from inside that worktree; the trunk copy of a live bundle is not read by the scan, so a write there can be silently lost at merge. |
| `adopt` | Copies a matching roadmap item's fields onto a newly created bundle. Runs automatically at bundle creation — you do not type this yourself. | (automatic) | One `set <field>=<value>` line per field it copied. Nothing printed means the repository has no roadmap, or no item's slug matched the new bundle. |
| `review-stamp` | Stamps today's date onto the document's review header, so a stale roadmap is flagged. | `sdlc-roadmap review-stamp` (`--date <YYYY-MM-DD>` to backdate or override) | The old and new dates, then a line reminding you the write is an uncommitted change to a tracked file. |
| `init` | Creates this repository's roadmap document from the shipped starter, with both sections empty. | `sdlc-roadmap init` | The path it created. Refuses outright if the document already exists — it never overwrites, and there is no override flag. |
| `item` | Adds, changes, or removes one roadmap item row on the trunk copy of the document, as its own commit, from any checkout. | `sdlc-roadmap item add <slug> --title <text>` (or `item set <slug> <field> <value>`, `item remove <slug>`) | The row it wrote or dropped, landed on the trunk. No uncommitted change is left behind. |
| `theme` | Adds, changes, or removes one roadmap theme row on the trunk copy of the document, as its own commit, from any checkout. | `sdlc-roadmap theme add <slug> --title <text>` (or `theme set <slug> <field> <value>`, `theme remove <slug>`) | The row it wrote or dropped, landed on the trunk. No uncommitted change is left behind. |
| `worksheet` | Prints every selected open node with the context a grooming pass reasons over. | `sdlc-roadmap worksheet --scope attention` | A report (markdown by default, or `--format json`): the node table with its current fields, write route and attention reasons, a bounded excerpt, the current findings and ranking, and a fingerprint over the blobs a later `apply` will write. |
| `check` | Validates one grooming proposal against the current repository state and writes the projection an operator reviews. Writes nothing to the document. | `sdlc-roadmap check <proposal.json> --out <projection>.md` | The projection: one table row per change, with its before value, after value, and reason — or a refusal naming what moved since the worksheet, or what about the proposal is malformed. |
| `apply` | Lands one accepted grooming proposal on the trunk as one commit, then runs the bug handoffs that commit cannot carry. | `sdlc-roadmap apply <proposal.json>` | The commit sha and the change and file counts — or, if a handoff after a landed commit failed, the `apply --resume <sha>` command that finishes the job. |

Run `sdlc-roadmap <verb> --help` for every flag; the table above covers what an operator needs day to day, not the full argument grammar.

Five further verbs serve the grooming pass rather than everyday reading. `item` and `theme` add,
change, or remove one row of the roadmap document, writing the committed copy directly from any
checkout. `worksheet` prints every open node with the fields, the findings and the ranking a
grooming pass needs to reason over. `check` reads back the proposal that pass produces, refuses it
if anything about it no longer fits the repository, and writes the projection you review before
anything is written. `apply` lands a projection you accepted as one commit. The walkthrough for all
five arrives with the grooming skill that drives them; until then, `sdlc-roadmap <verb> --help` is
the reference.

## Two rules that are not guessable

**The document lives on the trunk branch only.** `init` and `review-stamp` both refuse to run from a linked bundle worktree, and every ranking verb reads the trunk's working-tree copy. A bundle branch can still edit `docs/roadmap.md` by hand — nothing stops that — but the edit merges like any other file and is never seen by the ranking, or by anyone reading the document, until it lands on the trunk. Edit this document from the trunk checkout.

**`review-stamp` leaves an uncommitted change.** It writes the new date straight to the working tree and stops there; it does not commit. Commit it yourself, the same way you would after hand-editing the document.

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
3. Read through the old file and move each unit of content into an entry: a strategic direction becomes a `## Themes` entry (`slug`, optionally `title`, `horizon`, `state`); a specific piece of not-yet-started work becomes a `## Items` entry (`slug`, optionally `title`, `theme`, `priority`, `depends_on`, `state`). A large file moves over section by section rather than all at once.
4. Run `sdlc-roadmap lint` after each batch of entries. Fix what it reports before moving on to the next batch — a dangling target or an unknown theme is easiest to place while its source text is still in front of you.
5. Once every unit of content has a home and `lint` reports `OK: no findings`, delete the copy from step 1.

This is real work for a large file. Nothing in this command shortens it; the value is in the ranked order you get once the content is in place.
