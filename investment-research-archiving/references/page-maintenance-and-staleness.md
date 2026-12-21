# Page maintenance: auditing a stale page and splitting it by half-life

A theme page that has accumulated daily observations for months stops answering questions correctly long before anyone notices, because the failure is silent: retrieval still returns the page, just the wrong part of it. The page is not wrong — it is diluted.

Run this when a page's `updated` date is weeks stale, when a retrieval surfaces a conclusion that turns out to be expired, or before leaning on a page for a position-level call.

## 1. Measure before editing

Quantify the dilution first; the numbers decide whether a split is worth it and give you the before/after proof.

```bash
F=memory/themes/<page>.md
wc -l < $F
grep -n "^#\{1,4\} " $F                 # section inventory
grep -cE '[0-9]+\.[0-9]{2}, [+-][0-9]' $F   # quoted prices with moves
grep -ciE 'preferred|leadership|cleanest'   $F   # positioning language
grep -ciE 'oversupply|inventory|ASP|gross margin' $F   # fundamentals density
```

The diagnostic ratio is fundamentals lines against total lines. A page where ephemera outnumber mechanism by an order of magnitude cannot retrieve its own bear case, however well that bear case was written.

## 2. Capture the "before" retrieval snapshot FIRST

Run the two or three queries you intend to use as proof **before touching any file**. The index refuses to serve once the corpus hash changes — `ERROR: run refresh first: current embeddings have not been confirmed` — so a baseline not captured up front is unrecoverable, and the whole value of the exercise is the comparison.

Pick one query for the trap you are fixing (the expired positioning language) and one for the content that should surface instead (the risk or mechanism material).

## 3. Back up, then classify in a dry run

Copy the file to a `.backup/` path before any write. Then classify sections **and print the plan without moving anything**:

- Parse `###`-level sections, each running to the next heading.
- Flag a section as ephemeral on header match: `post-close|late-session|premarket|cash-open|close check|tape check|after-close`.
- Independently compute each section's price-pattern density, and list any high-density section the header regex missed as a separate bucket for human judgement.
- Exclude append-only closeout appendices from the whole operation — they are dated records, not living analysis.

Review the printed list before executing. Two classification pitfalls, both of which cost a correction if skipped:

- **Header-based matching misses sections whose body is pure chart commentary but whose title is not.** Titles like "post-earnings support test — chart must hold" contain none of the usual keywords. Run a second pass keyed on `chart must hold|support test` and on body price-density.
- **A section with an ephemeral header can hold genuine fundamentals.** An earnings print filed under a "post-close" heading carries revenue, guidance and capacity figures that must stay. Open every flagged section containing an earnings or filing reference before moving it; move only the trailing entry-discipline block.

## 4. Strip conditional bullets, keep fundamental ones

Inside a retained section's trading block, judge per bullet rather than dropping the block. Move bullets matching entry/level language — `\*\*\d{3}(-\d{3})?\*\*|chase|entry|dip-buy|VWAP|higher-low|squeeze|holds? above|support band` — and keep bullets that name fundamental watch items such as margin progression, customer concentration or delivery schedules. Delete the block heading only once every bullet under it has moved.

## 5. Write the archive with a self-announcing header

The archive will still be indexed. Make every retrieval hit declare its own expiry, in both frontmatter and the first visible lines:

- `type: archive_tape_log`, `status: frozen`, `source_page:` pointing back, and a `retrieval_note` stating the content is historical price action and not fundamental conclusions.
- A body banner giving the current values of the levels the file quotes, so a reader sees immediately that every level in it has been breached.

This is mitigation by labelling, not exclusion — say so when reporting, because it depends on the reader noticing the banner rather than on a mechanism.

## 6. Prove zero content loss

Set-compare the backup against the union of the two new files. Anything in the first column that is not an intentional edit is a lost line:

```bash
cat $F archive/<archive>.md | grep -v '^$' | sort > /tmp/after.txt
grep -v '^$' .backup/<page>.md.bak | sort > /tmp/before.txt
comm -23 /tmp/before.txt /tmp/after.txt   # must contain only lines you deliberately changed
comm -13 /tmp/before.txt /tmp/after.txt   # new boilerplate only
```

Then confirm the structural sections survived — core thesis, bull/bear map, checkpoint lists, closeout appendices — and re-run the step 1 counts.

## 7. Add a scope note so the page does not re-fill

Put the content standard in the page's own frontmatter (`scope_note:`) and as a visible banner under the title, with a link to the archive. Without it the next session re-pollutes the page, because nothing in the file says what it is for.

## 8. Refresh and compare

Refresh the index, re-run the step 2 queries, and report the pair. Two outcomes are worth leading with: the trap query now ranking the frozen archive above the live page, and the mechanism query now ranking the live page first. State the date correction too — verify the real date with `date` before stamping `updated`, since a long session crosses midnight and a `scope_note` dated a day early undermines the artefact it is defending.

## What the audit usually finds

- **The bear case was already right and already written.** Pages that look bullish frequently contain a correct, prescient risk list that simply never surfaced. Check the bull/bear section before concluding the vault lacked counterevidence — "the reasoning was there and retrieval could not reach it" is a different diagnosis from "the research was missing", and it points at hygiene rather than at more research.
- **Every risk level quoted on the page has been breached**, usually by a wide margin, and every conditional built on one is therefore void.
- **Positioning language outlives the company it describes.** Any name that has since been acquired, merged or delisted leaves behind a page full of standalone-entity judgements.

## Generalisable analytical rule this audit tends to surface

A bottleneck discussed publicly for two or more years is usually over-built by the time its demand arrives, because every supplier capitalises on the consensus simultaneously. When a page's bull case rests on "capacity stays tight through <year>", treat that as the first claim to test rather than the premise.
