# AgentBrain vault validator: errors, meanings, fixes

The validator aborts on the first failure and writes nothing. Read the error as naming a *field*, not a step.

## Allowed values

| Field | Allowed |
|---|---|
| `kind` (record) | `evidence`, `thesis`, `review`, `lesson` |
| `classification` (record) | `reported_fact`, `management_guidance`, `external_estimate`, `user_estimate`, `agent_inference`, `research_method` |
| `view_action` (closeout) | `changed`, `unchanged`, `not_established` |
| `action` (closeout target) | `updated`, `no_change` |

Mapping guide for `classification`:

- Company filings, press releases, confirmed transactions → `reported_fact`
- Anything the company itself projects → `management_guidance`
- Sell-side targets, author projections, third-party models, consensus → `external_estimate`
- A number the user supplied → `user_estimate`
- A figure you computed or inferred → `agent_inference`
- A framework or checklist rather than a claim → `research_method`

There is no bare `estimate`, no `opinion`, no `analyst_estimate`. Guessing a synonym costs a round trip.

## `kind: thesis` requires four fields beyond the evidence shape

A `thesis` record must also carry `horizon`, `invalidation`, `counterevidence`, and `review_after`. The validator checks them **one per run** — `thesis requires horizon`, then `thesis requires invalidation`, then `thesis requires counterevidence`, then `thesis requires review_after` — so supplying them reactively costs four round trips for a single record. Compose all four before the first `record` call.

| Field | Shape | What satisfies it |
|---|---|---|
| `horizon` | string | The window over which the view is meant to hold, and the first observable checkpoint |
| `invalidation` | string | The conditions that would falsify the view — price levels, missed thresholds, a disclosure that contradicts management |
| `counterevidence` | string | What argues against the view right now, including sources that disagree |
| `review_after` | `YYYY-MM-DD` | Usually the next scheduled disclosure that bears on the view |

These are not ceremony: `counterevidence` and `invalidation` are the reason a later session can tell whether a saved view still stands. Leaving them thin defeats the record. An `evidence` record needs none of them, so do not pad one with these keys.

## Record errors

| Error | Cause | Fix |
|---|---|---|
| `invalid classification` | Value outside the enum above | Pick from the table |
| `timestamps require a timezone; do not invent unknown publication times` | `published_at` is a bare date or naive datetime | Full ISO with offset, or drop the key when the time is genuinely unknown |
| `source publication cannot be in the future` | Offset assumed to be local when the source rendered another zone | Tag the source's own zone — a Beijing-time screenshot is `+08:00`, which is the previous day in Pacific |
| `source excerpt must match the local source exactly: <path>` | `excerpt` is a paraphrase, a translation, or differs from the note in punctuation or markup | Do not retype it. `grep -n` the note for a distinctive phrase from the sentence and copy the returned line byte-for-byte, **including markdown emphasis markers** — `**bold**` spans are part of the compared bytes, and re-typing silently moves or drops them. CJK quotation marks `「」` and ASCII quotes are likewise different characters |

Write the research note **before** building the record. The excerpt check reads the note from disk, so an excerpt written from memory will not match even when the meaning is identical.

## Registry shape

Inspect `wiki-registry.json` before composing a closeout rather than guessing ids. Two shape facts cost a round trip each when assumed wrongly:

- It sits at the **vault root**, not under a metadata subdirectory. Locate it with `find <vault> -name wiki-registry.json` instead of assuming a path.
- `entities` and `topics` are JSON **lists of objects keyed by `id`**, not mappings. Iterate them; calling `.items()` on either raises `AttributeError`. Each entry carries at least `id` and `page`, and a topic entry also carries the theme page the closeout must target.

An entity's own `topics` list is advisory for navigation; the validator's hard requirements are the ones in the table below.

**A record's own `entity` field is not validated against the registry; a closeout's `entities` list is.** So a cross-cutting audit — a valuation framework, a street-wide methodology, a cost convention spanning several names — can be filed under a descriptive pseudo-entity on the record while the closeout lists only the registered companies it actually updates. Use this rather than registering a pseudo-company to satisfy a single record: the registry is the coverage map, and an entry with no real company page behind it corrupts it.

## Closeout errors

| Error | Cause | Fix |
|---|---|---|
| `Unknown record id` | The record in `record_ids` was never saved — usually the `record` call above it failed | Fix and re-run `record` first; read both commands' output, not just the last |
| `Changed view requires a new, live thesis revision not previously closed out` | `view_action: changed` with no unconsumed `kind: thesis` record among `record_ids` | Author a thesis record carrying the revision — including all four extra fields above — and add its id to `record_ids`. Downgrading to `unchanged` to clear the error is only honest when the view genuinely did not move |
| `Unregistered topic` | `topic` is not a `topics[].id` in `wiki-registry.json` | Use an existing topic id, or append a topic entry before the closeout |
| `Duplicate/unregistered target: <page>` | A target path is listed twice, or the page is not in the registry's `entities`/`topics` pages | Register the entity page first; a company gets coverage only once it has a registry entry |
| `Company coverage missing: <ID>` | An id appears in `entities` but that entity's own page is absent from `targets` | Every entity listed must also be written to. Add its registry `page` as a target, or drop the entity from `entities` when the work genuinely does not update it |
| `Primary industry page must be updated or given no-change rationale` | `targets` omits the topic's own page | Always include the topic page, with `action: 