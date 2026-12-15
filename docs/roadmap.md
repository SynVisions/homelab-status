# Roadmap

reviewed:
review-every: 45
store-rule: theme, priority, depends_on
rank-by: acts

This file holds one repository's strategy. It lives on the trunk branch only.
A bundle branch never edits it.

`reviewed:` is the date a person last read this file through and reordered it.
Leave it empty until the first review; an empty value is the starting state and
raises no warning. `sdlc-roadmap review-stamp` writes today's date into it.
`review-every:` is how many days may pass before a lapse is reported.

## Themes

A theme is an outcome this repository is working toward. Theme order in the
block below is the order they rank in. Each entry takes a `slug`, and may take
a `title`, a `horizon` of `now`, `next`, or `later`, and a `state` of `active`,
`deferred`, or `dropped`. Only `slug` is required.

Write nothing but entries inside the block. A comment line inside it is a parse
error that drops the whole file's content.

```yaml
```

## Items

An item is a piece of work that has no bundle yet. Each entry takes a `slug`,
and may take a `title`, a `theme` naming a theme above, a `priority` of `P0`
through `P3` or `hold`, a `depends_on`, and a `state` of `idea`, `deferred`, or
`dropped`. Only `slug` is required.

An item's slug is the slug its bundle will take, so the link survives the
bundle's later rename. When a bundle with that slug appears, the item stops
ranking on its own and the bundle's lifecycle takes over.

```yaml
```
