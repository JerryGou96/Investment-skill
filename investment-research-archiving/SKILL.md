---
name: investment-research-archiving
description: Use when archiving investment research. Validates records.
version: 1.0.0
author: JJ-I
license: MIT
metadata:
  hermes:
    tags: [investment, research, archiving, vault, obsidian, retrieval]
    related_skills: [sell-side-research-analysis, policy-regulation-investment-research]
---

# Archiving Investment Research to AgentBrain

Every substantive research task in this profile ends the same way: a Markdown note a human can read in Obsidian, an append-only record, and a closeout that links the note into the topic and company pages. `scripts/investment_memory.py` and `scripts/investment_wiki.py` enforce this with a strict validator that rejects the whole write on the first bad field. The order below exists so you hit each gate once instead of four times.

The vault layout, the retrieval boundaries, and the NeoCloud/10-Q coverage requirements are in the workspace `AGENTS.md` and `RESEARCH_MEMORY.md`. This skill is the write path and its failure modes.

## When to Use

- Any substantive research task reaching its end: the note, the record and the closeout are the deliverable, not the chat reply.
- A `record` or `closeout` run returned an `ERROR:` line and you need the field it names.
- Deciding what may be written onto a theme or company page — see the content standard below.
- A page is retrieving stale or expired conclusions, or its `updated` date is weeks old: audit and split it per `references/page-maintenance-and-staleness.md`.

## Procedure

Run everything from the workspace root with `python3 scripts/...`.

1. **Write the research note first.** `research-notes/<YYYY-MM-DD>-<slug>.md`. The record's `excerpt` must be copied out of this file verbatim, so the note has to exist before the record is built — not after.
   **When the evidence is a transcript, filing or PDF, save the raw artifact under `sources/<YYYY-MM-DD>-<slug>/` and point the excerpts at that file, not at the note.** Verbatim quotes survive there untouched, while a curated note invites light rewording that the validator then rejects.
   **Then prove every intended excerpt matches before composing any JSON**, with one loop over the saved file:
   ```bash
   for q in "first quote" "second quote"; do
     grep -qF "$q" <source-file> && echo "OK   $q" || echo "MISS $q"
   done
   ```
   The validator checks excerpts one record per run, so a batch of four records composed from memory can cost four round trips; this loop collapses them into one check and the records then save first try.
2. **Confirm the topic and entities are registered, and open the enum table.** Read `wiki-registry.json`; `topic` must match a `topics[].id` and every id in the closeout's `entities` must have an `entities[].page`. Append the missing entry before writing, not after the closeout fails. Read `references/vault-validator-errors.md` **now, not on first error** — every enum the validator enforces is tabulated there, and the validator reveals violations one per run, so composing from memory turns a documented lookup into a string of round trips.
   **Read the entity's existing page too, not just its registry line, before describing anything in the session as new or missing.** The page accumulates earlier sessions' conclusions, so a mechanism already recorded there gets re-announced as a discovery and the retraction then has to be carried in the record's `counterevidence`. The same check prevents the inverse error: telling the user a company has no coverage and must be registered when both the entry and the page already exist. Grep the registry and list `companies/` before making either claim out loud — asserting a coverage gap that is not there is a credibility cost the validator will never catch for you.
   **First-time coverage of a company costs three steps before the closeout, not one:** append the `entities[]` entry, create its `page` as a real file with frontmatter and a `本库观点` section, and only then list that path in `targets`. A registry entry pointing at a path that does not exist is not coverage.
3. **Save the record**, then the closeout, as separate calls:
   ```bash
   python3 scripts/investment_memory.py record   --no-refresh staging/<id>-record.json
   python3 scripts/investment_memory.py closeout --no-refresh staging/<id>-closeout.json
   ```
   Both print JSON on success. Anything starting `ERROR:` means nothing was written; the error names a *field*, and the fix is in the reference table you already opened at step 2.
4. **Refresh the index separately**, and only claim retrievability after a search confirms the id. Keyword indexing and vector embedding fail independently; a `record` that returns `"indexed": false` is saved and readable, just not yet searchable. Report those two states distinctly.
5. **For multi-step work, wrap it in the harness** (`scripts/agent_harness/README.md`): `start` → `checkpoint` → `validate` → `accept` → `claim`. Set `completion: "partial"` with a populated `limitations` whenever any required check is `missing` or `blocked`; `validate` refuses `complete` with open checks.

## Always-on rules

- **Never run `record` and `closeout` as one chained command and read only the last line.** A closeout reports `Unknown record id` when the record failed, which looks like a closeout bug and sends you editing the wrong file.
- **Pass `--no-refresh` on writes.** It decouples saving the record from rebuilding the index, so an index problem cannot roll back or mask a successful write.
- **Use the enumerated value for every constrained field, never a plausible synonym.** This bites hardest where the natural English word is wrong: a framework the user advanced is `kind: thesis`, not `view`; a brand-new company page still takes target `action: updated`, not `created`; sell-side targets are `classification: external_estimate`, not `estimate`. All four enums are tabulated in the reference file — read it before composing, because each wrong guess costs a full round trip and the error text never lists the valid values.
- **Separate disclosure from derivation inside the note.** Put anything you computed under a heading that says so, and name the input that makes it a derivation — a contract value divided by capacity is revenue intensity, not a price, and a later reader cannot tell them apart from the number alone.
- **Closeout ids are immutable.** Re-saving the same id with changed content raises `Immutable closeout id`. A revision gets a new id plus `supersedes`; never edit a saved closeout to make it match a later view.
- **When a rejected payload has to be rebuilt, write it to a new staging filename rather than overwriting the old one.** A validator rejection writes nothing to the vault, so the id stays free and only the staging JSON needs replacing — but `write_file` refuses to overwrite a file this task has not read in full, which a long session will have lost. Versioning the staging path (`<id>-closeout-v2.json`) costs nothing and avoids a read-merge-retry cycle over a payload you are replacing wholesale anyway.
- **Settle `view_action` before you build any record, not at closeout time.** `changed` needs a live `kind: thesis` record not already consumed by a previous closeout, and a thesis record carries four required fields an evidence record does not (`horizon`, `invalidation`, `counterevidence`, `review_after`) which the validator reveals one per run. Discovering at closeout that the view moved therefore costs a new record plus four retries; deciding first costs nothing. New evidence that merely supports the existing read is `unchanged`; a first-time look is `not_established`. Do not reach for `changed` just because the material is new — but when the session genuinely overturned a prior read, say so and pay for the thesis record rather than downgrading to `unchanged` to clear the error.
- **A corrected prior read belongs in the thesis record's own text, not only in the closeout rationale.** State what the library previously held and what replaced it, so a later reader meets the correction while reading the view instead of having to diff two closeouts to find it.
- **Every closeout must target the topic's own page and each listed entity's company page.** The validator rejects with `Primary industry page must be updated or given no-change rationale` when the topic page named in the registry is absent from `targets`, and with `Company coverage missing: <ID>` when an id in `entities` has no target for its `entities[].page`. Resolve both paths out of `wiki-registry.json` and include them in the first attempt; a no-change rationale satisfies the industry gate when that page genuinely needs no edit.
  **Targets may cross topics, and a cross-topic consequence should be routed rather than left in the note.** When a session's finding bears on a second topic — a supply-chain report that cuts against a pricing thesis filed under a different theme, say — add that theme's page to `targets` with its own summary instead of letting the connection live only in the research note. A later reader arrives through the page for the topic they are asking about, so a cross-read filed only under its source topic is retrievable but not discoverable.
- **`qualifies_for_monitoring: true` is a commitment the validator makes the closeout earn, not a label.** It gates on content beyond the documented key list and rejects with `Monitoring requires primary-source verification scope and dates`. The field it wants is `monitoring_basis`, and it wants substance in it: which primary artefacts were read, their dates and identifiers, what was explicitly *not* verified, and when the next review falls. Write that enumeration in the first attempt rather than discovering the field from the error message, and set the flag only for work that genuinely rests on primary sources — a closeout that saves is worth more than a monitoring flag that blocks it.
- **Evidence that cuts against a live thesis but does not overturn it gets filed as a record with `stance: contradicts` and a written upgrade condition — not silence, and not `view_action: changed`.** State in the record what would have to also be true for it to become a real challenge, and name it as a candidate in the page summary so a later reader meets the tension rather than inferring it. Without that written condition the contrary material either gets ignored at the next review or gets over-read into a reversal; with it, the next session knows exactly what to check.
  **Before letting one part of a supply chain count as evidence about another, name the bottleneck each party actually cites.** Independent sources converging on the same timing window is a weak signal when they describe different constraints — a packaging house, an optics forecaster and a memory maker can all point at the same year while the memory maker's stated limit is cleanroom space that neither of the others models. Convergence of *timing* is not transitive to a specific company's constraint; say which layer each claim is about, and keep the upgrade condition scoped to the layer the thesis actually depends on.
  **When a second contrary source lands on a thesis already carrying one, link the new record to the first and reuse the same upgrade condition** rather than filing a standalone second opinion. Two counterevidence records with two different escape clauses make the thesis unfalsifiable in practice, because each review can satisfy itself against the weaker one.
- **A follow-up that only reasons over already-archived sources does not get its own record.** When the user pushes further on material archived earlier in the session and no new external source is read, extend the existing note — usually its verification-point list — and say in the reply that no new record was created. Minting a second record for derived reasoning inflates the evidence base with claims that have no independent source behind them.

## What belongs on a theme or company page

- **Pages carry fundamentals, mechanism, unit economics, checkpoints and the bull/bear frame. They do not carry tape.** No quoted prices, percentage moves, support or repair levels, entry discipline, or chase/squeeze commentary — this user researches fundamentals and treats price as too fast-moving to be worth storing. Write the business change and the mechanism behind it; if a price is genuinely load-bearing for the point, state the fact it evidences instead of the level.
- **A price-conditional conclusion is the single most dangerous sentence to leave on a page.** "Keep X as preferred core exposure while 850-860 holds" retrieves as a positioning statement long after the level broke, because retrieval returns the conclusion and never evaluates the condition. Never write one; when auditing, treat every `while/above/holds` clause as expired by default.
- **Separate content by half-life, not only by topic.** Daily observations expire in days; mechanism, unit economics and checkpoints stay useful for years. Mixed in one file the short-lived material wins on volume, and a correct bear case written months earlier stops surfacing because a thousand lines of ephemera outrank it. Keep the page for long-half-life content and move the rest to a frozen archive file whose header states that its figures are expired.
- **Mark a falsified claim in place; never silently delete it.** Strike the original text, name what overturned it and when, and keep the bullet. The record of having been wrong — and of which bear-case item turned out right — is the part a later review actually learns from.
- **Before citing the vault's own positioning on a name, check for a structure-changing corporate event since the page's `updated` date.** Acquisitions, delistings, restatements, withdrawn guidance and management changes void prior positioning wholesale, and retrieval ranks relevance rather than validity: a confidently-worded note you wrote yourself scores highest precisely when it is most wrong. The check is one bounded external lookup per name and it goes *before* the vault search, not after.
- **An all-stock acquiree trades as a fixed multiple of the acquirer, not on its own fundamentals.** Once a fixed exchange ratio is announced, any standalone thesis on the target is unpriceable until the deal resolves. Compute `ratio x acquirer price` against the target's price to get the spread, and report the name as event-driven rather than leaving it in a sector ranking beside operating companies.

## Timestamps

- `published_at` must be a full ISO timestamp **with an offset**, or omitted when genuinely unknown. A bare date is rejected with `timestamps require a timezone` precisely so you do not invent a publication time.
- **Tag the source's own timezone, not yours.** A WeChat or Weibo screenshot renders Beijing time; stamping a same-day post as local Pacific pushes it past `now` and trips `source publication cannot be in the future`. Convert with `+08:00` rather than shifting the clock reading.
- Check the real date with `date -u` before setting `information_cutoff`. A long session can cross midnight, and a cutoff one day ahead of the system clock is rejected.

## Reference

- `references/vault-validator-errors.md` — every validator error string, what it actually means, and the field to fix; plus the allowed values for `kind`, `classification`, `view_action`, and the closeout's required keys.
- `references/page-maintenance-and-staleness.md` — auditing a diluted theme page and splitting it by half-life: measuring the noise ratio, capturing the retrieval baseline before editing, section classification and its two failure modes, zero-loss verification, and the frozen-archive header.
