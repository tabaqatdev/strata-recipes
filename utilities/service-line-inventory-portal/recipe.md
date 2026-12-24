# Recipe — Service-Line Inventory Portal (Utilities)

> **Researched — buildable.** §1/§1.1 written from research 2026-10-26 (Step 3a); §2–§8 written and every
> bound source re-probed 2026-10-26 (Step 3b). No old app or recipe exists: built from nothing. Market
> US-California · English only · read-only · house vanilla pattern · port 8102.

**Template:** `insets-grid` — Insets Grid.

**Published brief** — verbatim from tabaqat.net/solutions (category "Utilities"):

> **Service-Line Inventory Portal** · Status: **NEW** (shown as Soon)
> EN: "Address-by-address material status, published for the public and the regulator"
> Standard: EPA LCRR / LCRI inventory

**Allocation ruling:** KEEP-RESHAPED — resolving unknown lines ahead of the 1 November 2027 rule, system
by system; not a hunt for lead.

---

## 1. Study *(Step 3a — written 2026-10-26)*

> Markers: **[V]** = the page, file or layer was opened and read on 2026-10-26 (or in the 2026-10-25 data
> probes, re-used here) · **[S]** = seen only in a search result or a citation inside another document ·
> **[L]** = lead, not verified. The market is where the data is verifiable, not necessarily where the buyer is.

### 1.0 The one business question

> Which of our water systems will lose the right to post a non-lead statement on 1 November 2027 because
> unknown or galvanized-requiring-replacement lines remain, how many lines stand between each system and
> that right, and what will its address-level public inventory have to show?

"Lose the right" is read against the **published rule**, word for word. The federal rule lets a system use a
written statement instead of the publicly accessible inventory only *"when a water system has no lead,
galvanized requiring replacement, or lead status unknown service lines, no known lead connectors, and no
connectors of unknown material"* **[V]** (40 CFR 141.84(a)(6), eCFR text as of 2026-10-01). The state
repeats it with the date: *"Beginning November 1, 2027, only water systems with no Lead, Galvanized
Requiring Replacement, or Lead Status Unknown service lines AND no Lead or Unknown connectors may post a
written non-lead statement instead of the inventory"* **[V]** (DDW *LCRI Inventory Instructions*, Rev.
October 2026, p. 5).

So each system in the portfolio is in one of three states, all taken from the state's published counts:

- **Keeps the option (as reported)**: zero Lead, GRR and Unknown lines and zero lead connectors in the
  state's per-system record. It says *as reported* because that record does not carry unknown connectors
  (§1.4).
- **Loses the option**: any Lead, GRR or Unknown line, or any lead connector. "Lines to clear" = Lead + GRR +
  Unknown, shown as published.
- **Not reported**: no counts in the state's record. It shows *"not reported to DDW as of <date>"*, never zero.

The app never computes a fourth, "likely lead" state (SR-6).

### 1.0b The decision, and who makes it

**The decision.** The order in which the compliance team's systems get unknown-resolution effort this year,
and which systems must stand up an address-level online inventory. The effort is records review first, then
field inspection or one of the state's two statistical paths, and each statistical path needs a workplan
approved by DDW before use (§1.2). The output is a local, exportable proposal labelled "local — not shared":
a ranked system list and a verification work list.

**Who makes it (by role).** The regulatory-compliance or water-quality director at a multi-district
California investor-owned water utility, who answers for dozens of separately permitted systems at once.
Second: the engineering consultant preparing inventories and workplans for many small systems. The problem
they feel is the whole portfolio, and the state's tools answer one system at a time (§1.3).

### 1.2 The standards that govern it (read)

| Instrument | What it requires that this app answers | Read |
|---|---|---|
| **40 CFR 141.84(a)**: inventory (LCRI) | Every service line *and connector*, regardless of ownership; the four classes; a **baseline inventory**; publicly accessible, with a location identifier per line; **systems serving > 50,000 must put it online** ((a)(5)(ii)); the written-statement option only with no Lead/GRR/Unknown lines and no lead or unknown connectors ((a)(6)) | **[V]** eCFR full text of §141.84, version 2026-10-01 |
| **40 CFR 141.84(b)(5)**: validation of the non-lead category | A **validation pool** of lines classed non-lead. It excludes lines with post-1988 or lead-ban records, two-point visual inspections and previously replaced lines. A random sample is confirmed by two-point visual inspection. Table 1: **< 1,500 → 20 % of the pool**, 1,500–2,000 → 322 … 10,001–50,000 → 381, **> 50,000 → 384** | **[V]** same text. This pass did not extract the validation **deadline**; Step 3b re-reads it before any screen states it |
| **DDW *LCRI Inventory Instructions*** (Rev. October 2026, 19 pp.) + the LCRI template | Pre-LCRI inventory **due 1 November 2027**. LCRI baseline (Nov 2027–Dec 2028) due 30 Jan 2029, then annual updates by 30 January. The public inventory carries a street address (or other locational identifier) per line and connector, plus totals per class with connectors listed separately. *"case-by-case approved methods such as statistical analysis, interpolation, predictive models, water quality sampling … must be described in an inventory workplan and submitted to DDW for review and approval before being used"* (p. 4). *"DDW will post information from approved inventories (including the street address or locational identifier) on all service lines and connectors online"* (p. 14). Public notice within 30 days for Lead/GRR/Unknown customers (40 CFR 141.85(e)). Tier 2 notice for an incomplete inventory, Tier 3 for none (40 CFR 141.203) | **[V]** PDF downloaded and text extracted, 2026-10-26 |
| **DDW LCRI training 1, "Baseline Inventory"** (Lead and Copper Rule Unit, 7 Oct 2026) | **Optional statistical methods by number of unknowns.** Up to 1,500 unknowns → **interpolation**: *"Inspect 20% of unknown service lines (randomly selected) — If no lead is found, classify remaining unknown lines as Non-Lead - Other"*. **> 1,500 unknowns → stratified random sampling**: group lines by decade of installation or another shared characteristic, then inspect a defined number per group. Both *"Require[s] LCR Unit-approved workplan"*. Training 2, "Service Line Validations", is set for 16 Dec 2026 | **[V]** slides 14–15, text extracted. Extraction lost the "≤" glyph of the first threshold; the "> 1500" on the second line fixes the boundary. This settles CATEGORY's "20 % / 1,500" lead: **the figures are DDW training guidance, not rule text**, and both paths need an approved workplan |
| **California HSC §116885** (SB 1398/2016, SB 427/2017) + **22 CCR §64551.60** | The state's earlier user-service-line inventory duty; user service line = main to meter | **[V]** 2026-10-25 (DDW HSC 116885 page, Step 0) |
| **EPA LCRI** (final October 2024) | Replace lead and GRR lines within 10 years | **[V]** EPA LCRI page, 2026-10-26 (last updated 2025-12-29). It gives no compliance date and says nothing on litigation, so the court status stays **[L]** |

**What the standards add up to.** The rule is binary and applies system by system, and the state publishes
the counts that decide it. No instrument gives a multi-system owner the **portfolio view of that rule**:
which of its systems fail the statement test today, by how many lines, and which resolution path the
state's own thresholds point each one to.

### 1.3 Benchmarks (read — not only Esri)

| Benchmark | What it shows | What it cannot show | Read |
|---|---|---|---|
| **The State Water Board's statewide summary, map and dashboard** (the free baseline) | Statewide totals (summary updated 8/1/2026: Lead 0 · GRR 12,493 · Unknown 694,610 · Non-lead 9,389,048; 4,022 of 4,309 systems reported); an interactive map of water systems with filters; a per-system layer (4,280 systems, counts per class + lead connectors, submission status) | One system at a time; no portfolio; no test of the 2027 rule; no resolution path; no unknown connectors in the per-system layer | **[V]** page 2026-10-26; per-system layer probed 2026-10-25 and re-read 2026-10-26 |
| **The state's address-level CSV files** (five county-range files, Last-Modified 2026-09-21; data dictionary) | Every reported line: PWSID, street address, system-side and customer-side material, **basis of classification**, connector class, overall class | ~2.5 GB of CSV, no CORS, no geometry, no summary: a file, not an answer | **[V]** header + one full January file read, 2026-10-25 |
| **A multi-district investor-owned utility's inventory page** | One "ongoing service line inventory" map link per system (~50 systems), each on a vendor's hosted portal | Each link covers one system. The linked page is a script-rendered app shell (1,264 B HTML, no CORS), so there is no keyless layer to read | **[V]** page 2026-10-26; one portal URL fetched |
| **A large investor-owned utility's address lookup** | Address lookup map (an ArcGIS Experience) and a customer questionnaire (Survey123) | One system; no counts on the page; the page still speaks of the October 2024 deadline | **[V]** page 2026-10-26 |
| **120Water** | Inventory platform ("17M+ service lines inventoried"), public inventory maps linked from utility sites, predictive modelling ("reduce unknowns with AI"), state-agency reporting | Sold per utility (the quote read: $17,000/yr); the claims are marketing; no portfolio test of the 2027 rule seen | **[V]** home page 2026-10-26 (quote PDF read 2026-10-25) |
| **BlueConduit** | "Service Line Intelligence" predictive models; a "No Lead Validation" offer using statistical models; LCRR/LCRI compliance. One city used predictive modelling to excavate 384 stop boxes instead of > 300,000 and saved ~$165 M | The predictions come from the vendor's model; no public map on the page | **[V]** home page 2026-10-26; city release read 2026-10-25 |
| **Esri Lead Service Line Inventory solution** | Inventory template, prediction from property/meter/work-order data, field verification apps, dashboards, public maps | The page speaks of LCRR only (no LCRI, no state reporting), and each build is for one utility | **[V]** business-area page 2026-10-26 (the older solution URL returned 404) |
| **Trinnex leadCAST** | Predictive classification of unknowns (launched March 2023), dashboards, field app, public maps and portal (cooperative contract to April 2028) | Not documented: whether the public map shows predicted materials | **[S]** search results only |

**What the benchmarks leave open.** The state answers *per system*, and the vendors answer *inside one
utility's own data*, mostly by prediction. None of the products read takes the state's own published
record across a **portfolio of systems** and states three things: the 1 November 2027 test, the lines
between each system and passing it, and the path the state's thresholds imply. This app does that without
predicting a single line.

### 1.4 Honest scope

Read-only and beside the record. It is **never** an EPA LCRR/LCRI inventory submission, **never** a
DDW-approved inventory or workplan, **never** a non-lead statement and **never** a Consumer Confidence
Report. Workflow state (the portfolio, triage marks, the verification work list) is local and propose-only,
labelled "local — not shared". Every export is a **draft** marked "DRAFT — not a submission":

- "Draft for the DDW LCRI inventory template", a system summary in the four classes + connectors;
- a verification work list (CSV);
- a preview of the address-level public page (PDF).

The app has no hydraulic model, no replacement schedule, no sampling results and no outage layer.

- **Classes as published.** No line is ever reclassified, predicted or marked "likely". A statistical or
  interpolation path is named with its threshold and "requires a DDW-approved workplan"; the app never
  applies it.
- **"Zero lead" is a stated finding.** California reports **0** lead lines (summary 8/1/2026), and the
  per-system layer has 0 too. The subject is the unknowns and GRR lines, and the screen says so with the
  vintage.
- **Vintages do not mix.** There are three vintages: the statewide summary (8/1/2026), the per-system layer
  and the September 2026 address files. The per-system layer's counts equal the January 2026 address file
  row for row (e.g. the largest-unknown system: 52,060 + 15,396). Every figure carries its own vintage, and
  no figure is summed with one from another vintage.
- **Connectors.** The per-system layer carries lead connectors (848 statewide) but **not unknown
  connectors**, and unknown connectors also withdraw the statement. Until the address files are extracted
  per system, the "keeps the option" state reads "as reported — unknown connectors not in this record".
- **The address page.** The state itself publishes the address-level rows (§1.3). The app shows **the
  state-published rows for the selected system as a table**, labelled with publisher and file date
  (ruling 1, §1.6). The customer's own import is the second lane. Addresses carry **no geometry**, and no
  location is ever invented. **Nothing is geocoded** (§2.4: the search tool finds water systems, not addresses).
- **Portfolio by PWSID.** A portfolio is a list of PWSIDs, never a name match. System names in the state
  record spell one owner many ways ("CWS -", "CWSC", "… CO. -"), and a substring test for one owner also
  catches an unrelated "… RASCAL WATER COMPANY" **[V]**.
- **Population is never summed across overlapping polygons**; a system with several polygons counts once
  (SR-7 / EM-CI-6, EM-CI-7).

### 1.5 The new number — what the app says that the benchmarks cannot

*"Of this owner's **37** systems, **25 lose the non-lead-statement option** on 1 November 2027.
**264,133 Lead Status Unknown lines** stand between them and keeping it; there is no lead and no GRR.
**9** of the 25 serve more than 50,000 people and must publish the address-level inventory online anyway.
**10** have 1,500 unknowns or fewer, where DDW's interpolation path means **892 randomly chosen
inspections** in all. **15** are above 1,500 and point to stratified random sampling. Both paths apply only
under a DDW-approved workplan."*

Provisional counts from the state's per-system layer (re-read 2026-10-26, January 2026 vintage). The
portfolio is the 37 PWSIDs of one multi-district investor-owned utility, picked by PWSID list because of the
name trap above:

| | Systems | Lines to clear (L + GRR + U) | Note |
|---|---|---|---|
| Statewide, reported with counts | 3,791 of 4,280 | — | 489 rows with no counts → "not reported" |
| Statewide, lose the option | 494 | 599,722 | + 848 lead connectors; 108 lose on GRR / lead connectors alone |
| Statewide, lose and serve > 50,000 | 36 | 402,434 | of 189 reported systems > 50,000 |
| Statewide, ≤ 1,500 unknowns | 326 | 62,978 U | interpolation: 12,732 inspections (ceil 20 % per system) |
| Statewide, > 1,500 unknowns | 60 | 524,598 U | stratified sampling. The sample size is set by the workplan, so the app never computes it |
| **Demo portfolio** | **25 of 37 lose** | **264,133** | 9 > 50,000 · 10 ≤ 1,500 (892 inspections) · 15 > 1,500 |

The demo place is **Bakersfield (Kern)**, the largest unknown count in the state: 52,060 unknown, 15,396
non-lead, 0 GRR, population 267,881, status Accepted. Beside it are the same owner's five small Kern systems
(1,749 · 811 · 543 · 218 · 168 unknowns); all but the first are under the interpolation threshold. That is
the "aha": read as a portfolio against the rule, the state's own record turns "no lead" into "25 systems
lose the statement, and here is the inspection count for 10 of them".

The app does not show these figures yet. Step 3b re-derives every one from the newest vintage it binds and
prints the literal result in §4. The September 2026 address files are newer than this layer and add
unknown connectors.

### 1.6 What is reused, and the rulings this study asks for

No old recipe or app exists for this pick, so there is nothing to archive. Reused: the published brief
(reworded around the non-lead statement), the house vanilla pattern (`strata/docs/guide/building-apps.md`
§1), and the state sources probed for this sector: the per-system layer, the address files, the SABL
boundaries and SAFER status (§3, §4).

**Three findings changed the allocation ruling. The user ruled on them on 2026-10-26 before Step 3b. Ruling 1:
the state rows table, accepted. Ruling 2: show the count with its label, accepted. Ruling 3: left out of
this app.** The proposals as put to the user:

1. **The address lane.** The state publishes the address-level inventory itself (five CSV files,
   2026-09-21) and says it will post addresses from approved inventories online. The allocation allowed only the
   customer's import or a system's own published keyless layer, else EMPTY. Proposed: show the
   **state-published rows for the selected system as a table**, labelled with publisher and file date, with
   no geometry. The files have no CORS, so the rows are extracted at build time. The customer's import stays
   as the second lane.
2. **The resolution path.** The 20 % / 1,500 figures are DDW **training guidance** (7 Oct 2026), not rule
   text. Proposed: show the path and the interpolation inspection count (ceil 20 % of unknowns, ≤ 1,500),
   labelled "DDW training guidance, 7 Oct 2026 — requires an LCR Unit-approved workplan". Never show a number
   for stratified sampling.
3. **The validation pool (an extension).** The federal rule's non-lead validation (Table 1: 20 % under
   1,500 … 384 above 50,000) applies even to systems that **keep** the statement. The state's address files
   carry the basis of classification that defines the pool. Proposed: count it per system as "validations
   the rule implies (40 CFR 141.84(b)(5) Table 1), from the state-published basis column". The alternative
   is to leave it out of this app.

**Verdict:** the pick survives, and nothing invalidates it. Under ruling 1 the address page has a published lane (the
state's rows) instead of EMPTY. The validation pool stays out (ruling 3). It is a later extension, never a
figure on this app's screen.

## 1.1 Sibling collisions (standalone prose)

An emergency business-continuity app shows one inset per own site near a live hazard, ordered by distance,
each with a plan card and a recovery time objective. This app's insets are water systems ordered by the
lines between each system and the 1 November 2027 rule. It shows no hazard, orders nothing by distance and
has no plan card or recovery objective.

A financial-services peril sheet shows one inset per peril for a single address, with a distance-to-edge
line. This app grades no address, shows no peril and draws no distance line. An address here is a row of a
published inventory, never a scored location.

Future replacement-programme and sampling apps in this category own the replacement schedule, its cost and
progress, and sample sites, results and exceedances. This app stays the inventory: what material, where, and
how it is known. It never schedules or costs a replacement and never shows a lead or copper result.

The network operations map in this category shows water systems as dependents inside outage and
de-energization areas. This app binds no outage, PSPS or electric layer, and never shows its water systems
as dependents of anything.

The wildfire and PSPS exposure app in this category steps through a season of filed events with a time
player and a circuit ledger. This app has no time player and no event ledger. Its only date is the
1 November 2027 deadline, shown as a fact, not a control.

---

## 2. UI design spec

`Template: insets-grid` — Insets Grid (a main map, a rail of synced inset maps, a shared filter and a stat
strip). Family: **grid**. Light desk theme by default: a compliance office reading a state record, not a
control room.

**The signature loop.** Choose **"our systems"** (a PWSID list, a county, or a name search whose matches
the user confirms one by one; held locally) → one inset per system, **ordered by lines to clear**
(Lead + GRR + Unknown, as published), ≤ 6 mounted with "+N more" → the shared **class chips** (Unknown ·
GRR · Lead · Lead connectors) re-scope every pane and the **stat strip** ("X of N systems lose the
non-lead statement on 1 Nov 2027 · Y lines to resolve") → click an inset → the main map `zoomTo`s that
system, the **system card** opens, and its **address rows** (the state's published rows, or the
customer's import) open in the table → mark the system *resolve first / later* (local) → **Draft** exports
the portfolio in the state template's summary classes, the verification work list and a preview of the
address-level public page.

**The three demo moments this must make possible.** (1) *Orient*: the main map opens on California's
water systems shaded by Lead Status Unknown share (the state's per-system record, January 2026 vintage),
then flies to Kern. The legend gives publisher and vintage, and the strip states *"California reports 0
lead service lines (DDW summary, last updated 8/1/2026)"*. (2) *The number*: the demo portfolio (37
PWSIDs, §3) is loaded. The insets order themselves, with Bakersfield first at 52,060 unknown, and the strip lands
**"25 of 37 systems lose the non-lead statement on 1 Nov 2027 · 264,133 lines to resolve (0 lead · 0 GRR ·
264,133 unknown) · 9 serve > 50,000 · interpolation path: 10 systems, 892 inspections · 15 above 1,500
unknowns: stratified sampling, size set by the workplan"**. (3) *The export*: click the Bakersfield
inset → the main map frames it, and the table shows its **67,456 state-published rows** (address file
2026-09-21). "Draft for the DDW LCRI inventory template" + the verification work list + the public-page
preview, all watermarked.

### 2.0 The boundaries — rules this design is built inside

> **Never the system of record.** Nothing this app does changes a source another user reads. Workflow
> state is local and propose-only, labelled **"local — not shared"**, and exportable for the customer's
> system of record. Optional write-back goes only to the customer's own authenticated ArcGIS and is
> never required. **Seeded state**, if any, meets four conditions: seeded · derived from published records
> or aggregates, never invented geometry · filtered so it cannot attach to the wrong feature · labelled
> generated on screen. It is never mixed into a measured figure. **Vintage** on every figure; "no data
> here" is a designed state with its citation. **Distance, not drive time**, unless a routing engine and
> where it runs are named. **Never truncate silently** ("+N more"). **Keyless only**: a gated feed is
> labelled, never substituted. **English only** (capability sweep row: *i18n / bilingual — deliberately
> not used: English-only product decision*). **Every map** carries the standard map controls (zoom in ·
> zoom out · home | layers · basemap · legend · full screen, top-right, never reordered or hidden), the
> full keyless basemap catalog through the gallery (Follow the theme · Recommended · More basemaps, ≤ 3
> recommended extras), the theme-following pair, tools only where §2 argues for them, and Esc closing popup
> → tool → drawer → app steps. **No OpenFreeMap.** **No hydraulic model, no SCADA, no ADMS function, no
> switching.** **Every export that resembles a regulated artefact is labelled "Draft for <the record>"**
> and carries "DRAFT — not a filing".

This app has **no seeded lane**. A generated material status attached to a real address would read as a
disclosure about a real home, so the proprietary lane is the customer's import or nothing.

**The sector rules, as this app binds them.**

| Rule | The rule here | On screen | In every export |
|---|---|---|---|
| **Liveness (does not bind)** | **No live feed.** The state layers are dated records that change when the state republishes. The app reads them on load and polls nothing | Header: *"State record — not live"*; every figure carries its vintage (§2.6) | "Per-system record: January 2026 (layer item modified 2026-03-16); address file 2026-09-21; summary 8/1/2026; fetched <time>" |
| **Empty is a state** | A system with no counts in the state record renders *"not reported to DDW as of the January 2026 record"*, **never zero**, and is excluded from every sum. The token-gated per-system status service is a cited absence. A system with no boundary polygon is drawn as the state's point. A system whose address rows were not extracted says so, with the file that holds them (§2.6) | Designed states (§2.6) | The same sentences; not-reported systems listed in the CSV notes row |
| **Not of record** | *"Not an EPA LCRR/LCRI inventory submission, not a DDW-approved inventory or workplan, not a non-lead statement, not a Consumer Confidence Report."* | Persistent notice bar, never dismissible | First line of every CSV, footer of every PDF page |
| **Drafts in the record's shape** | **"Draft for the DDW LCRI inventory template"**: one row per system, in the four published classes + lead connectors + unknown connectors (address file), each with its vintage. + **verification work list** (CSV, local). + **address-level public-page preview** (print sheet) | The Draft menu names all three | Watermark **"DRAFT — not a submission"** on every printed page; first CSV row says it |
| **Standards named, not claimed** | The four classes **as published**; **no line is ever reclassified, predicted or marked "likely"**. The interpolation path is shown with its count and the label *"DDW training guidance, 7 Oct 2026 — requires an LCR Unit-approved workplan"* (ruling 2). Above 1,500 unknowns the app names stratified random sampling and **never shows a number**. 40 CFR 141.84(a)(6) is quoted for the statement test. The non-lead validation pool (141.84(b)(5)) is **not computed** (ruling 3) | Path chip on every system: *"interpolation (guidance) — 20 % = N inspections · requires approved workplan"* or *"stratified sampling (guidance) — sample size set by the workplan"* | The same labels, verbatim, in the work list's `path` and `path_note` columns |
| **Co-location is not dependency** | Population comes from the per-system record (`population`), **never summed from boundary polygons**. A system with several polygons counts once. Systems are never summed across overlapping areas | The strip counts systems and lines; "people served" appears only per system, from the per-system record | Column `population_as_reported` per system; no population total row |

**"Zero lead" is a stated finding.** The strip always shows *"California reports 0 lead service lines
(DDW summary, last updated 8/1/2026; 0 in the per-system record)"*. The app's subject is the unknowns and
GRR lines.

**Sibling devices this app must not carry.** An emergency continuity app shows one inset per own site near
a live hazard, ordered by distance, with a plan card and recovery time objective. Here there is no hazard
and no distance ordering, and the system card holds published counts, never a plan. A financial-services
peril sheet shows one inset per peril for one address, with a distance-to-edge line. Here an inset is a
water system, nothing is graded, and no line is drawn. Future replacement-programme and sampling apps in
this category own replacement schedules, costs and progress, and sample results. None appears here. The
network operations map owns outage and de-energization layers. None appears here, and no water system is
shown as anyone's dependent. The wildfire and PSPS exposure app owns a time player and an event ledger.
This app has no time control; its one date is 1 November 2027, stated as a fact. **The stat strip answers
the portfolio, never the map extent**: panning changes nothing in it.

### 2.1 The skeleton

**Desktop (≥ 1280 px).** Header, notice and stat strip across the top. Main map on the left (≈ 58 %). The
inset rail on the right is a 2-column grid of insets, each **≥ 300 × 280 px**, so the full standard cluster
(seven 32 px buttons) fits inside every inset with its drawer. The system card docks under the main map.
The address table opens as a resizable bottom drawer over the card, never over a map's cluster.

```
┌ HEADER: Service-Line Inventory Portal · our systems ▾ (list · county · name search — local) · class chips [Unknown][GRR][Lead][Lead conn.] · [Draft ▾] · ◐ ┐
├ NOTICE (persistent): Not an EPA LCRR/LCRI inventory submission, not a DDW-approved inventory or workplan, not a non-lead statement, not a Consumer   ┤
│ Confidence Report. State record — not live. Portfolio, marks and imports: local — not shared                                                        │
├ STAT STRIP: 25 of 37 systems lose the non-lead statement on 1 Nov 2027 · 264,133 lines to resolve (L 0 · GRR 0 · U 264,133) · 9 serve > 50,000 ·    ┤
│ interpolation (guidance): 10 systems · 892 inspections · 15 above 1,500: stratified (workplan) · 12 keep (as reported) · 3 of them list unknown       │
│ connectors in the State's address file (2026-09-21) · per-system record Jan 2026                                                                    │
│ California reports 0 lead service lines (DDW summary 8/1/2026)                                                                                      │
├──────────────────────────────────────────────────────────────┬──────────────────────────────────────────────────────────────────────────────────────┤
│ MAIN MAP                                  [cluster + search] │ INSET RAIL (6 mounted · "+19 more ▾")                                               │
│ water systems shaded by Unknown share (as published)         │ ┌ CWS - BAKERSFIELD [cluster] ┐ ┌ … DOMINGUEZ [cluster] ┐                              │
│ portfolio outlined · not-reported hatched · no-polygon = pt  │ │ loses · 52,060 to clear     │ │ loses · 31,869        │                              │
│ selected system: 3 px accent outline + flash                 │ │ stratified (workplan)       │ │ stratified (workplan) │                              │
│                                                              │ └─────────────────────────────┘ └───────────────────────┘                              │
│                                                              │ ┌ … VISALIA ┐ ┌ … ELA ┐   ┌ … HERM/REDO ┐ ┌ … PALOS VER ┐                              │
│                                                              │ +19 more ▾ (list: name · lines to clear · state) — click swaps into a slot          │
├ SYSTEM CARD: CWS - BAKERSFIELD · CA1510003 · Kern · pop 267,881 (as reported) · Accepted · L 0 · GRR 0 · U 52,060 · NL 15,396 · lead conn 0 ·      ┤
│ loses the statement · path: stratified sampling (guidance) — sample size set by the workplan · SAFER: Not Assessed · [resolve first ▾] local         │
│ address file 2026-09-21: 67,456 rows (newest submission 2024) · [Open address rows]                                                                 │
├ ADDRESS TABLE (drawer, resizable): rows 1–100 of 67,456 · filtered by chips · Street address · Other id · Line id · System-side · Customer-side ·    ┤
│ Lead connector · Basis (system / customer) · Entire class · "published by the State Water Board, file 2026-09-21 — no locations drawn"              │
└ STATUS (transient only) ────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┘
```

**1280 × 800.** The rail is one column of insets 300 × 280 (two visible with the card closed, the rail
scrolls to six); the strip wraps to two lines. The maps row never drops below 320 px: with the card and the
address drawer open, the **address table stacks below the card and the page scrolls** (U.15 — the main map
had shrunk to 33 px). The rail lists the losing systems carrying a chosen class (ordered, ≤ 6 mounted,
"+N more"); keeps and not-reported systems are listed separately under it, never mixed in. **Phone (≤ 640 px).** Header wraps; the notice wraps and is never hidden; the
strip becomes a three-number band (lose · lines · inspections) with "details ▾"; the main map takes 50 vh;
the rail becomes a horizontal scroller of insets 300 × 280 below it (each with its cluster); the card and
table stack below as tabs "System" and "Addresses".

### 2.2 The `AppLayout` sketch (for the record — the build ships the house vanilla pattern, §5)

```jsonc
{
  "version": "1",
  "theme": { "$ref": "§2.3 ThemeSpec" },
  "pages": [{
    "id": "portfolio", "type": "fixed",
    "header": { "kind": "flow-row", "children": [
      { "kind": "widget", "widget": { "id": "title", "type": "text", "props": { "as": "h1", "content": "Service-Line Inventory Portal" } } },
      { "kind": "widget", "widget": { "id": "systems", "type": "filter", "props": { "field": "number0", "label": "Our systems", "multiple": true } } },
      { "kind": "widget", "widget": { "id": "classes", "type": "filter", "props": { "label": "Classes", "options": ["Unknown", "GRR", "Lead", "Lead connectors"], "multiple": true } } },
      { "kind": "widget", "widget": { "id": "draft", "type": "button", "props": { "label": "Draft ▾", "variant": "primary" } } },
      { "kind": "widget", "widget": { "id": "theme", "type": "theme-switch", "props": { "initial": "light" } } },
      { "kind": "widget", "widget": { "id": "notice", "type": "text", "props": { "as": "p", "content": "Not an EPA LCRR/LCRI inventory submission, not a DDW-approved inventory or workplan, not a non-lead statement, not a Consumer Confidence Report. State record — not live. Portfolio, marks and imports: local — not shared." } } } ] },
    "root": { "kind": "column", "mode": "fixed", "style": { "height": "100%" }, "children": [
      { "kind": "row", "mode": "fixed", "children": [
        { "kind": "widget", "widget": { "id": "k-lose",  "type": "kpi", "props": { "label": "Lose the non-lead statement on 1 Nov 2027" } } },
        { "kind": "widget", "widget": { "id": "k-lines", "type": "kpi", "props": { "label": "Lines to resolve (as published)" } } },
        { "kind": "widget", "widget": { "id": "k-path",  "type": "kpi", "props": { "label": "Interpolation inspections (DDW training guidance, 7 Oct 2026 — requires an LCR Unit-approved workplan)" } } } ] },
      { "kind": "row", "mode": "fixed", "style": { "flex": "1" }, "children": [
        { "kind": "widget", "widget": { "id": "map", "type": "map", "props": {
            "config": { "$ref": "layers.json" },
            "mapControls": { "$ref": "§2.4 main" } } } },
        { "kind": "grid", "mode": "flow", "columns": 2, "children": [
          { "kind": "widget", "widget": { "id": "inset-1", "type": "map", "props": { "config": { "$ref": "inset.json" }, "mapControls": { "$ref": "§2.4 inset" } } } }
          // … inset-2 … inset-6 — placeholders bound per portfolio order (§2.8 inset-rail)
        ] } ] },
      { "kind": "widget", "widget": { "id": "card", "type": "placeholder", "props": { "label": "system-card (§2.8 — fallback: kpi row + text)" } } },
      { "kind": "panel", "dock": "bottom", "height": 320, "minHeight": 200, "maxHeight": 640, "title": "Address rows", "children": [
        { "kind": "widget", "widget": { "id": "addresses", "type": "table", "dataSource": { "sourceId": "address-rows" },
            "props": { "columns": ["StreetAdr", "OtherIdent", "LineID", "SoMaterialClass", "CoMaterialClass", "SoLeadPresent", "SoMaterialBasis", "CoMaterialBasis", "EntireClass"], "pageSize": 100 } } } ] } ] }
  }],
  "connections": [ "§2.5 — the table is the contract" ]
}
```

### 2.3 Theme — `ThemeSpec` and measured contrast

**Character.** A records office: cool paper, deep-water accent, tabular numerals. The "loses" colour and the
path chip are the only loud things on screen.

```jsonc
"theme": {
  "mode": "light",
  "colors": { "primary": "#0b5c7a", "secondary": "#4a5a66", "success": "#2f6b3a", "info": "#0b5c7a",
              "warning": "#6a4c00", "danger": "#a8321e", "light": "#f2f5f7", "dark": "#0e161c" },
  "fonts": { "scale": "comfortable" },
  "variables": { "--strata-radius-md": "6px", "--strata-motion-base": "200ms" },
  "basemap": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" }
}
```

Every state is **text plus colour**, never colour alone ("loses the statement", "keeps (as reported)",
"not reported"). **Measured** 2026-10-26 (WCAG 2.x relative luminance, text on the opaque panel and on
the app background):

| Token | Role | Light | on panel `#ffffff` | on bg `#f2f5f7` | Dark | on panel `#16222b` | on bg `#0e161c` |
|---|---|---|---|---|---|---|---|
| `--fg` | text | `#14212b` | 16.38 | 14.96 | `#e6eef3` | 13.78 | 15.55 |
| `--muted` | secondary, "local — not shared" | `#4a5a66` | 7.13 | 6.51 | `#a3b3bf` | 7.52 | 8.48 |
| `--accent` | primary, selection | `#0b5c7a` | 7.43 | 6.79 | `#6cc4e4` | 8.21 | 9.26 |
| `--lose` | "loses the statement" | `#a8321e` | 6.69 | 6.11 | `#ff8a73` | 7.04 | 7.94 |
| `--keep` | "keeps (as reported)" | `#2f6b3a` | 6.39 | 5.84 | `#7fd18b` | 8.78 | 9.91 |
| `--notrep` | "not reported" | `#5d4f8a` | 7.12 | 6.50 | `#b9a8ff` | 7.79 | 8.79 |
| `--path` | path chip (guidance) | `#7a3f6e` | 7.60 | 6.94 | `#f0a3d8` | 8.43 | 9.51 |
| `--local` | triage mark (local) | `#6a4c00` | 7.93 | 7.25 | `#e8b45a` | 8.56 | 9.66 |
| `--draft` | Draft menu, watermark tag | `#6b3fa0` | 7.38 | 6.74 | `#c9a7ff` | 8.06 | 9.09 |
| notice | `--fg` on `--notice-bg` | `#14212b` on `#e8f1f6` | 14.31 | | `#e6eef3` on `#1d2c36` | 12.20 | |
| chip | white on `--accent` / bg on dark accent | `#ffffff` on `#0b5c7a` | 7.43 | | `#0e161c` on `#6cc4e4` | 9.26 | |

**Worst case 5.84:1** (light `--keep` on the background). Every pair clears 4.5:1 in both modes. The
build re-measures in the browser by painting each pair into a 1 × 1 canvas and fails below 4.5:1.

**Data colours (identical in both themes; halos change).** Systems shaded by **Unknown share** = U / (L +
GRR + U + NL), as published, five classes: `0 %` `#e6f2f0` · `> 0–5 %` `#a8d5cf` · `5–20 %` `#5fb0b5` ·
`20–50 %` `#2a7f9e` · `> 50 %` `#14507a`, fill alpha 150/255 (the shading is the content here, not an
overlay), outline `#4a5a66` 0.4 px. Systems that lose on GRR or lead connectors only: the same fill + a
2 px `--lose` outline. **Not reported**: no fill, hatch `#5d4f8a` alpha 70. Systems with no boundary
polygon: the state's point, circle 5 px, same class fill, 1 px `#14212b` stroke (`esriSMSCircle`).
Portfolio systems: 1.6 px `#14212b` outline (light) / `#e6eef3` (dark). Selected system: 3 px `--accent`
outline + `flash` ring. Counties: 0.8 px `#868e96`, no fill.

### 2.4 Map controls — **mandatory** (the main map and every inset)

The app has **one main map and up to six inset maps**. **Every one of them** mounts the standard controls
(its own `mountMapControls`): an inset is a map, not a thumbnail.

```jsonc
// main map
"mapControls": {
  "basemap": {
    "initial": "vt-gray",
    "recommendedExtras": ["osm", "usgs-imagery", "usgs-topo"],
    "theme": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" }
  },
  "tools": { "search": { "provider": "systemSearch", "placeholder": "Water system name or PWSID",
                         "attribution": "State Water Board per-system record (January 2026)" } }
  // scale: false (the default — omitted)
}
// each inset
"mapControls": {
  "basemap": {
    "initial": "vt-gray",
    "recommendedExtras": ["osm", "usgs-imagery", "usgs-topo"],
    "theme": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" }
  }
  // tools: none · scale: false
}
```

| Requirement | This app |
|---|---|
| Package | `@strata/map-controls` **1.0.4** (current on 2026-10-26), **vendored** into `app/map-controls/` with `strata/packages/map-controls/scripts/vendor.mjs`; `check-drift.mjs` prints **OK**; never edited. An app-level CSS override is the only customisation |
| Cluster | Top-right inside **each** map: **zoom in · zoom out · home \| layers · basemap · legend · full screen**, never reordered, hidden or removed. An inset is never smaller than 300 × 280 px, so the cluster and a drawer fit. Inset labels sit bottom-left, clear of the cluster (asserted in §6) |
| Basemap catalog | The **full keyless catalog** through the gallery on every map: *Follow the theme* · *Recommended* · *More basemaps* (OpenStreetMap · Esri · USGS · CARTO, licence-tagged). **Never trimmed or replaced** |
| `recommendedExtras` (3) | `osm`: streets, because a system's address rows are streets and the reader orients by them. `usgs-imagery`: to see the built area a service boundary covers. `usgs-topo`: small mountain systems sit in canyons. All keyless; USGS public domain; OSM `commercial-ok` with credit |
| Theme pair | **`vt-gray` / `vt-gray-dark`**. The content is a choropleth, which a colourful ground muddies; chosen against `osm` by screenshot in §6. The authored basemap wins on mount; light ↔ dark swaps the pair on every map; an explicit pick on one map outranks the theme **on that map only** |
| OpenFreeMap | **Never.** No request to it may appear in the network log (§6) |
| Tools | **Main map: `search` only, with a local provider.** The provider searches the per-system record (system name or PWSID) and returns the system's boundary bbox, or its point. **It never geocodes an address, and no third-party geocoder is called** (the package default, Photon, is replaced, so no request leaves for a geocoder). Reason: the unit of this app is the water system, and a reader names systems. **Insets: no tools.** No locate, measure, draw or print (the Draft print sheet is the print product) |
| Scale bar | **Off** on every map. No distance is read |
| Drawer | Resizable (260–520 px main; 240–300 px inset, clamped by the inset width), arrow-key operable |
| Esc | `if (controls.escape()) return;` first, on the map that has focus (popup → tool → drawer), then the app's steps: close the address table → close the system card → clear the selection → clear the class chips. Esc never clears the portfolio or the marks |
| Layers | Main: one `LayerDescriptor` per layer, top first, each with `about` (what · publisher · vintage · coverage), `services` (URL for *Technical details*), legend HTML and `zoomTo()`. The gated per-system status service appears as a **cited absence** (no toggle). `topLayers: ["flash", "selected"]`. Insets: `systems` (that system only, plus its neighbours faint) and `counties` |
| Labels | `text-font: DEFAULT_TEXT_FONT`; no app `setGlyphs` |
| Maps | Main `preserveDrawingBuffer: true` (the print sheet embeds a snapshot); `transformRequest: basemapTransformRequest(catalog)` on every map. **At most 7 WebGL maps at once** (main + 6). A "+N more" pick swaps the system into an existing inset; it never mounts an eighth map |
| Conformance | `drive.mjs` runs `runMapControlsConformance` **on the main map** `({ tools: { search: true }, expect: { minLayers: 4, scale: false } })` **and on every mounted inset** `({ tools: {}, expect: { minLayers: 2, scale: false } })`. All the counts go into the browser total |

### 2.5 Connections — the wiring contract (floor 3; this app wires 12)

| # | from | trigger | to | action | options | What the reader sees | React path today |
|---|---|---|---|---|---|---|---|
| 1 | `systems` | `filterChange` | `rail`, `strip`, `map` | recompute (app-local) | `{ pwsids }` | Insets re-order by lines to clear; the strip recomputes; the main map outlines the portfolio | one `filter` per emitter; ordering app-local |
| 2 | `classes` | `filterChange` | `strip`, `rail` | recompute (app-local) | `{ classes }` | "Lines to clear" counts only the chosen classes; insets re-order; a system with none of them shows *"none of the chosen classes"* | app-local |
| 3 | `classes` | `filterChange` | `map`, every inset | `filter` | `definitionExpression` on the joined counts (e.g. `nbr_grrlines > 0`) | Systems without the chosen classes fade to outline | `filter` dispatcher ships |
| 4 | `classes` | `filterChange` | `addresses` | `filter` | `EntireClass IN (…)` / `SoLeadPresent` | The table shows only rows of the chosen classes; the count says *"rows 1–100 of N (filtered)"* | as 3 |
| 5 | inset | click | `map` | `zoomTo` | `{ layerId: "systems", where: "WATER_SYSTEM_NUMBER = '…'" }` (point if no polygon) | The main map frames the system | `zoomTo` dispatcher ships |
| 6 | inset | click | `card` | open system (app-local) | `{ pwsid }` | The system card fills | app-local |
| 7 | `map` | `featureSelect` | `rail` | `flash` | `{ pwsid }` | The system's inset gets an accent ring; if it is in "+N more", the list row lights | `flash` dispatcher ships |
| 8 | `map` | `featureSelect` | `card` | open system (app-local) | `{ pwsid }` | as 6 (a non-portfolio system opens too, marked *"not in your systems — add?"*) | app-local |
| 9 | `card` | `buttonClick` | `addresses` | `viewInTable` | `{ pwsid }` | The address drawer opens on that system's rows | `viewInTable` dispatcher ships |
| 10 | `card` | triage change | `worklist` | recompute (app-local) | `{ pwsid, mark }` | The work list re-orders; *"local — not shared"* | app-local |
| 11 | `draft` | `buttonClick` | — | `export` (app-local) | `{ shape: "ddw-template" \| "worklist" \| "public-preview" }` | CSV / CSV / print sheet, watermarked | `export` has no dispatcher; app-local |
| 12 | `systems`, `classes`, `card` | change | — | `setUrlParam` | `{ keys: ["systems", "classes", "system"] }` | `?systems=CA1510003,…&classes=U&system=CA1510003` round-trips | dispatcher ships |
| — | `theme` | mode change | every map | basemap follows (built in) | — | `vt-gray` ↔ `vt-gray-dark` on all maps | built in (§6c) |

**Not wired, deliberately.** The main map's `extentChange` drives nothing: the strip answers the
portfolio, not the view. An address row selection drives no map: rows carry no geometry.

**Keyboard.** `/` focuses the main map's search · `←` / `→` previous / next inset · `Enter` opens the
focused inset's system · `A` opens the address table · `L` `B` `G` `F` the map keys · `Esc` unwinds one step
per press (§2.4). **Deep link:** `?systems=&classes=&system=` round-trips; a pasted list of more than 200
PWSIDs is refused with *"over 200 PWSIDs — paste a shorter list"*, never cut.

### 2.6 The portfolio rules, the system card, the address table and the designed states

**Portfolio.** A portfolio is a **list of PWSIDs** (`number0`), never a name match. Three ways in, all
local: paste a list (validated against the per-system record; unknown IDs are listed *"not in the state
record: …"*); pick a county (`principalcountyserved`); or search names. A name search **only proposes**
matches, which the user ticks one by one. The screen warns *"names in the state record vary, and one
owner's systems are spelled several ways; check each"* (T4). The demo portfolio (§3, 37 PWSIDs) loads on
first run with the label *"Demo portfolio — 37 systems chosen by PWSID; replace with yours"*.

**States (per system, from the per-system record only; never from a mix of vintages).**
- **Not reported**: all five counts null → *"not reported to DDW as of the January 2026 record"*. Excluded
  from every sum and listed separately.
- **Loses the statement**: `nbr_leadlines + nbr_grrlines + nbr_unknown + nbr_leadconnector > 0`.
  **Lines to clear** = Lead + GRR + Unknown (the chosen classes only, when chips are set). Lead
  connectors are counted beside the lines, never added to them.
- **Keeps (as reported)**: otherwise. The badge always reads *"keeps (as reported) — the per-system
  record carries no unknown connectors"*. When the address file (2026-09-21) lists unknown connectors for
  that system's newest submission, the card adds *"the State's address file lists N unknown connectors
  (2026-09-21) — unknown connectors also withdraw the statement"*. The state stays as reported: the two
  vintages are shown side by side, never merged.
- **Order**: lines to clear, descending; ties by population (as reported), then PWSID.

**The path (ruling 2).** For a losing system with unknowns: **≤ 1,500 unknowns** → *"interpolation
(DDW training guidance, 7 Oct 2026 — requires an LCR Unit-approved workplan): inspect 20 % of unknown
lines at random = N inspections"* with N = ceil(0.2 × unknowns). **> 1,500** → *"stratified random sampling
(DDW training guidance, 7 Oct 2026 — requires an LCR Unit-approved workplan): sample size set by the
workplan"*, never a number. A system that loses only on GRR or lead connectors → *"no unknowns — no
statistical path applies"*. The strip sums N only over the ≤ 1,500 systems and always prints the label.
The older data dictionary (2025-09-15) words interpolation differently ("systems with less than 1,500
service lines … inspected a minimum of 20 %"). The card's info link quotes both, dated, and **the app
applies the newer training wording** (T9).

**Two vintages, never mixed.** The strip, insets, shading and the template draft use the **per-system
record (January 2026)**. The address table and the card's "address file" line use the **address file
(2026-09-21), newest `SubmissionYear` per PWSID** (T7: the file holds a 2024 and a 2025 submission for
some systems, and the 2025 one can differ). When the newest submission's counts differ from the
per-system record, the card shows both and says *"the State's newer address file differs from its
per-system record — both shown, neither changed"*. Example: one demo system has 168 unknown lines in the
per-system record and 0 in its 2025 submission (§4.3).

**The system card.** Name · PWSID · county · population and service connections (as reported) ·
submission status · L · GRR · U · NL · lead connectors · the state · the path · SAFER status as published
(`final_safer_status`, context only, never part of the state) · the address file line (rows, newest
submission year, unknown connectors) · actions **resolve first / later / no action** and **note**, all
local, labelled. A **second click on the selected inset or system releases it**.

**The address table (ruling 1).** The state's published rows for the selected system, extracted at build
time from the address file (§5.2). Columns as published: street address, other identifier, line id,
system-side material, customer-side material, lead connector present (system side), basis of
classification (system / customer), entire-line class. Values are shown **verbatim**. Case variants and
shifted values are not cleaned in the table; the count line says *"N rows with values outside the
dictionary's options — shown as published"*. Paged 100 rows at a time with *"rows 1–100 of 67,456"*. A row with the wrong column count cannot be placed in the bound columns: it is **counted, not shown** (*"N rows with the wrong column count — counted, not shown"*; CA2710010: 25,259 rows, table 25,258 + 1). Never
geometry, never a map pin. The caption reads *"Published by the State Water Board (address file
2026-09-21). These are the State's rows, not this app's."*. The **second lane** is the customer's import:
a CSV in the same columns, parsed in the browser, never uploaded or saved, labelled *"your import — local,
not shared"*, shown in its own tab beside the State's rows. Never merged.

**Designed states.**

| State | Copy |
|---|---|
| Empty portfolio | *"Choose your systems: paste PWSIDs, pick a county or search names. Your list stays in this browser."* |
| Not reported | *"Not reported to DDW as of the January 2026 record — not counted, not zero."* |
| No boundary polygon | *"No service-area boundary in the State's boundary layer — shown at the State's point."* (646 systems in the per-system record with no polygon = 645 points + the placeholder record, §4.4, T16) |
| Neither a boundary nor a point | The per-system record's placeholder `CA0000000` (every field null): counted under "not reported", drawn nowhere, the count line says *"1 record with no geometry"* (T16) |
| Several polygons | *"This system has N boundary polygons — counted once."* |
| Chips leave nothing | *"None of your systems has GRR lines in the January 2026 record."* + "clear classes" |
| Address rows not extracted | *"This build extracted address rows for your portfolio's systems only. The State publishes this system's rows in <file> (2026-09-21)."* |
| Address rows: none for the system | *"The State's address file (2026-09-21) has no rows for this PWSID."* |
| Per-system status service | Layer information only: *"Per-system service-line status (State Water Board): token-gated (499) — not shown; the public per-system record is used."* |
| Import empty | *"Your address inventory: import yours (CSV, the State's column names) — held in this browser, never uploaded."* |
| > 6 systems | *"+19 more ▾"*: the list shows every one (name · lines to clear · state); never cut |

### 2.7 Capability sweep

| Capability | Where this design uses it — or why it does not |
|---|---|
| Insets (synced maps, each with `mapControls`) | **The signature.** ≤ 6 mounted, ordered by lines to clear; "+N more" swaps |
| `map` + `mapControls` | Main + insets; §2.4 |
| `search` tool (local provider) | Main map only, systems by name / PWSID; never an address |
| `legend` (a list, not a filter) | Unknown-share classes + not reported + no polygon; publisher · vintage, on the main map and on every inset (its own card). The **class chips** do the filtering (by the computed `sl_chosen`, `chipWhere` recorded on the layer); the legend card filters nothing — as in the sector's New #1 |
| `kpi` | The stat strip's numbers |
| `table` | The address rows (paged, filtered by chips) and the "+N more" list |
| `filter` | Our systems; class chips |
| `button` + menu | Draft ▾ (three shapes) |
| `theme-switch` | Light / dark; every map's basemap follows |
| `panel` (resizable) | Address drawer (200–640 px tall) |
| `text` | Notice bar, the "zero lead" finding, designed states, path labels |
| Upload (local import) | The customer's address inventory, CSV, browser only (proprietary lane) |
| Export / report | CSV ×2 + print sheet (§5.7) |
| `setUrlParam` / deep link | `?systems=&classes=&system=` |
| `chart` | Not used. The strip and the card carry every figure, and a bar of unknowns per system repeats the inset order |
| `gauge` / `sparkline` | Not used. A gauge implies a target the app does not set; there is no time series |
| `views` / `autoPlay` / `splash` | Not used. One reading; the notice bar carries the caveat |
| `swipe` / `compare` | Not used. Insets compare systems, not two states of one map |
| `carto` / `query` / `date-filter` / time slider | Not used. The chips are the only filter; the 2027 date is a fact, not a control |
| `data-actions` | Not used. The card holds the system's local actions |
| `share` / `bookmarks` | Not used. The deep link is the share |
| `measure` · `draw` · `locate` · `print`, scale bar | Off (§2.4) |
| Geocoding | **Never.** Rows carry no geometry, and no location is invented |
| Routing / isochrones / buffer | Not used. No distance |
| Prediction / "likely lead" / risk score / hexbin | **Never.** No line is reclassified (sector rule) |
| Non-lead validation pool count | **Not used (ruling 3)**: a later extension |
| Live polling / `StreamDataSource` | **Never.** No live feed |
| `edit` · `updateRecord` · `@strata/auth-arcgis` | Not in the loop. Optional write-back is documented in §5.8 only |
| Arcade | Not used. The shading is a field-based class break on a joined value |
| Ask (AI) | Off in this release |
| **i18n / bilingual** | **Deliberately not used: English-only product decision** |

### 2.8 New-widget blocks — each ships with its fallback

1. **`inset-rail`**: a grid of ≤ 6 synced inset maps, each mounting its own standard controls, bound to an
   ordered list of systems, with a "+N more" list that swaps a system into a slot. Props
   `{ items, order: "linesToClear", maxMounted: 6, minSize: [300, 280] }`. Emits `featureSelect { pwsid }`.
   **Fallback:** a `table` of systems + the main map's `zoomTo` (loses the at-a-glance shapes). The vanilla
   build implements the rail app-locally.
2. **`system-card`**: the per-system counts, state, path and two-vintage line, with local actions.
   **Fallback:** a `kpi` row + `text`.

## 3. Data sources

Four bound layers and one pre-extracted file, all keyless. Every ArcGIS layer answered with CORS for
`Origin: http://localhost:8100` and `http://localhost:8102` on 2026-10-26 (§4), so `server.mjs` opens no
sockets. The address rows are extracted at build time because the state's files send no CORS header and
are ~2.5 GB. "OID" is what each service declares, never assumed. Every query asks `outSR=4326`. **Never
put a contact column in `outFields`** (T6).

| # | Role (layer id) | Authority | URL | Fields bound | Vintage | Empty state | Traps |
|---|---|---|---|---|---|---|---|
| D1 | **Per-system service-line record** (`records`, points; joined to D2): the headline | State Water Board, Division of Drinking Water | `https://gispublic.waterboards.ca.gov/portalserver/rest/services/Hosted/PublicInventoryDashboard_GISFile_2/FeatureServer/0` | `number0` (PWSID) `system_name` `principalcountyserved` `population` `serviceconnections` `servicelineinvetorysubmstatus` (sic) `nbr_leadlines` `nbr_grrlines` `nbr_nonleadlines` `nbr_unknown` `nbr_leadconnector` `lat` `long` · OID `objectid` · 4,280 · sr 4326 · maxRecordCount 2000 (page 3×) | January 2026 (item created 2026-01-16, modified 2026-03-16; equals the January address file row for row) | all counts null ⇒ "not reported" | T1 T2 T3 T4 T5 |
| D2 | **Service-area boundaries** (`systems`, polygons) | State Water Board (SABL) | `https://gispublic.waterboards.ca.gov/portalserver/rest/services/Drinking_Water/California_Drinking_Water_System_Area_Boundaries/FeatureServer/0` | `WATER_SYSTEM_NUMBER` (join to D1 `number0`) `WATER_SYSTEM_NAME` `BOUNDARY_TYPE` `COUNTY` · OID `OBJECTID_1` · 5,078 polygons / 5,057 systems · sr 3857 · maxRecordCount 10000 | no edit date published | D1 system with no polygon ⇒ point (646) | T5 T6 T8 |
| D3 | **Address rows** (`address-rows`, no geometry) | State Water Board (address-level inventory files) | Extracted at build time from the five files listed in `.private/data_sources/data_sources_ca.md` § "DDW service-line inventory — address level (CSV)" | `SubmissionYear` `PWSID` `PWS_Name` `LineID` `StreetAdr` `OtherIdent` `SoMaterialClass` `SoLeadPresent` `SoMaterialBasis` `CoMaterialClass` `CoMaterialBasis` `EntireClass` (verbatim) | files 2026-09-21 (Last-Modified) | per system (§2.6) | T7 T10 T11 |
| D4 | **SAFER status** (card only, no layer) | State Water Board (SAFER programme) | `https://gispublic.waterboards.ca.gov/portalserver/rest/services/Hosted/Public_Water_Systems_SAFER_Status_ARGQ/FeatureServer/0` | `water_system_number` `final_safer_status` `current_failing` `risk_assessment_result` · OID `objectid` · 4,993 | no edit date published | null ⇒ "no SAFER status published" | T6 |
| D5 | **Counties** (`counties`) | California Department of Technology | `https://services.gis.ca.gov/arcgis/rest/services/Boundaries/CA_Counties/FeatureServer/0` | `County` `FIPS` · OID `OBJECTID` · 58 · maxRecordCount 1000 | static | — | T12 |
| S1 | **Statewide summary** (strip text, the "zero lead" finding) | State Water Board | `https://www.waterboards.ca.gov/lead-copper-rule/service-line-data.html` (table) | Lead 0 · GRR 12,493 · Unknown 694,610 · Non-lead 9,389,048 · total 10,096,151 · 4,022 of 4,309 reported | "last updated 8/1/2026" | — | T1 |
| A1 | **Per-system status service**: cited absence | State Water Board | `…/Hosted/SLiStatus/FeatureServer/0` | — | token-gated (499) | never rendered | T13 |

**The demo portfolio (37 PWSIDs, chosen by PWSID).** CA0110003 · CA1010024 · CA1500333 · CA1500374 ·
CA1500407 · CA1510003 · CA1510026 · CA1510033 · CA1510039 · CA1510043 · CA1510049 · CA1510055 ·
CA1510056 · CA1910010 · CA1910033 · CA1910036 · CA1910104 · CA1910134 · CA1910242 · CA1910243 ·
CA2710009 · CA2710010 · CA2710012 · CA2710013 · CA2710019 · CA3910001 · CA4110006 · CA4110007 ·
CA4110008 · CA4110009 · CA4310001 · CA4810002 · CA4810701 · CA5400935 · CA5410016 · CA5410041 ·
CA5610016. They are the systems whose names in D1 begin with one multi-district operator's prefixes
(§4.2). Five more systems carry a suffix form of the same operator name and are **not** in the list (T4).
The demo says *"demo portfolio"*, never an owner's name, and the user replaces it.

**Proprietary lane (the customer's own).** The customer's address inventory: a local CSV import in D3's
column names, browser only. **No seeded lane.**

**Not bound, and why.** The two polygon twins of D1 (`CaliforniaDrinkingWaterSystemArea_LSLIData/0`,
December 2025, and `LSLI_PublicDashboardData2/0`): older or polygon-joined, so their sums are not
comparable, and they carry staff contact columns. `LSLI_PublicDashboardData/0` answers count 500 ("Database
error"). `PublicLSLIDashboard_WFL1/0` holds sources and wells, not service lines. A vendor-hosted
per-system inventory portal: a script-rendered app shell with no CORS and no keyless layer. No outage,
PSPS or electric layer (a sibling's).

## 4. Verify — commands and literal responses

Probed **2026-10-26 14:00–14:06Z** (17:00–17:06 local) by a Node 20 script with `Origin:
http://localhost:8100` (and `:8102` for the CORS re-check) and a browser User-Agent. For each layer:
`?f=json` (name, OID, geometry, sr, editingInfo, fields), `query?where=1=1&returnCountOnly=true`, an
`OPTIONS` preflight, then the bound queries with `returnGeometry=false`, paged by `resultOffset` in OID
order. The probes of the same layers on 2026-10-25 10:03–10:05Z gave the same counts.

### 4.1 D1 — the per-system record

```
### gis2  2026-10-26T14:00:55.522Z
https://gispublic.waterboards.ca.gov/portalserver/rest/services/Hosted/PublicInventoryDashboard_GISFile_2/FeatureServer/0
name "PublicInventoryDashboard_GISFile" · OID objectid (objectIdField objectid) · esriGeometryPoint · wkid 4326 · maxRecordCount 2000 · ACAO http://localhost:8100
editingInfo lastEdit null dataLastEdit null
fields (bound) objectid:OID, number0:String, system_name:String, principalcountyserved:String, population:Integer, serviceconnections:Integer, servicelineinvetorysubmstatus:String, nbr_leadlines:Integer, nbr_grrlines:Integer, nbr_nonleadlines:Integer, nbr_unknown:Integer, nbr_leadconnector:Integer, lat:Double, long:Double
count 4280
preflight 200 ACAO http://localhost:8100
paged 4280 rows · distinct number0 4280
sums: lead 0 · grr 12146 · unknown 587576 · nonlead 9396164 · lead connectors 848
reported with counts 3791 · not reported 489 · lose 494 · lines to clear 599722
submstatus {"Accepted":3792,"Revision":74,"Incomplete":383,"Submitted":11,"Saved":19,"null":1}
lose & unknown 1..1500: 326 systems, 62978 U, interpolation inspections 12732 · unknown > 1500: 60 systems, 524598 U · lose with 0 unknown: 108
lose & population > 50000: 36
CA1510003 → {"nbr_nonleadlines":15396,"nbr_leadlines":0,"number0":"CA1510003","system_name":"CWS - BAKERSFIELD","serviceconnections":67456,"servicelineinvetorysubmstatus":"Accepted","long":-118.91558,"population":267881,"nbr_leadconnector":0,"nbr_unknown":52060,"objectid":825,"lat":35.419247,"principalcountyserved":"KERN","nbr_grrlines":0}
```

D1's item page (2026-10-25) gives created 2026-01-16 and modified 2026-03-16. The service publishes no
`editingInfo`, so the vintage on screen is *"January 2026 record (published 2026-03-16)"*. **None of D1's
sums equals the statewide summary** (GRR 12,146 vs 12,493; Unknown 587,576 vs 694,610): each figure
carries its own vintage (T1).

### 4.2 The demo portfolio — the headline number

```
portfolio candidates by name prefix ^(CWS[ -]|CWSC|CAL WATER|CALIFORNIA WATER SERVICE): 37
  CA0110003 | CALIFORNIA WATER SERVICE - LIVERMORE | ALAMEDA | pop 60414 | Accepted | L 0 G 0 U 14400 NL 4489 LC 0
  CA1010024 | CWS - SELMA | FRESNO | pop 26517 | Accepted | L 0 G 0 U 4294 NL 2477 LC 0
  CA1500333 | CWS - FREMONT VALLEY | KERN | pop 167 | Accepted | L 0 G 0 U 0 NL 91 LC 0
  CA1500374 | CWS-GRAND OAKS WATER SYSTEM | KERN | pop 122 | Accepted | L 0 G 0 U 0 NL 46 LC 0
  CA1500407 | CWS-SPLIT MOUNTAIN WATER SYSTEM | KERN | pop 226 | Accepted | L 0 G 0 U 0 NL 175 LC 0
  CA1510003 | CWS - BAKERSFIELD | KERN | pop 267881 | Accepted | L 0 G 0 U 52060 NL 15396 LC 0
  CA1510026 | CWS - UPPER BODFISH WATER SYSTEM | KERN | pop 307 | Accepted | L 0 G 0 U 168 NL 43 LC 0
  CA1510033 | CWS - KERNVILLE | KERN | pop 2572 | Accepted | L 0 G 0 U 1749 NL 325 LC 0
  CA1510039 | CWS SOUTHLAKE SYSTEM | KERN | pop 1112 | Accepted | L 0 G 0 U 811 NL 231 LC 0
  CA1510043 | CWS-ONYX WATER SYSTEM | KERN | pop 284 | Accepted | L 0 G 0 U 0 NL 257 LC 0
  CA1510049 | CWS - LAKELAND | KERN | pop 294 | Accepted | L 0 G 0 U 218 NL 28 LC 0
  CA1510055 | CWS - NORTH GARDEN | KERN | pop 22762 | Accepted | L 0 G 0 U 0 NL 8451 LC 0
  CA1510056 | CWS - LOWER BODFISH WATER SYSTEM | KERN | pop 736 | Accepted | L 0 G 0 U 543 NL 77 LC 0
  CA1910010 | CALIFORNIA WATER SERVICE CO.-LANCASTER | LOS ANGELES | pop 1387 | Accepted | L 0 G 0 U 579 NL 102 LC 0
  CA1910033 | CALIFORNIA WATER SERVICE CO. - DOMINGUEZ | LOS ANGELES | pop 143996 | Accepted | L 0 G 0 U 31869 NL 2623 LC 0
  CA1910036 | CALIFORNIA WATER SERVICE CO. - ELA | LOS ANGELES | pop 152474 | Accepted | L 0 G 0 U 26874 NL 592 LC 0
  CA1910104 | CALIFORNIA WATER SERVICE CO. - PALOS VER | LOS ANGELES | pop 71452 | Accepted | L 0 G 0 U 23500 NL 645 LC 0
  CA1910134 | CALIFORNIA WATER SERVICE CO. - HERM/REDO | LOS ANGELES | pop 96853 | Accepted | L 0 G 0 U 24355 NL 3126 LC 0
  CA1910242 | CALIFORNIA WATER SERVICE CO-LAKE HUGHES | LOS ANGELES | pop 929 | Accepted | L 0 G 0 U 214 NL 18 LC 0
  CA1910243 | CALIFORNIA WATER SERVICE CO-LEONA VALLEY | LOS ANGELES | pop 878 | Accepted | L 0 G 0 U 390 NL 66 LC 0
  CA2710009 | CWSC KING CITY | MONTEREY | pop 16334 | Accepted | L 0 G 0 U 1850 NL 1162 LC 0
  CA2710010 | CWSC SALINAS | MONTEREY | pop 123679 | Accepted | L 0 G 0 U 0 NL 25259 LC 0
  CA2710012 | CWSC SALINAS HILLS | MONTEREY | pop 5293 | Accepted | L 0 G 0 U 0 NL 2334 LC 0
  CA2710013 | CWSC LAS LOMAS | MONTEREY | pop 2084 | Accepted | L 0 G 0 U 656 NL 0 LC 0
  CA2710019 | CWSC OAK HILLS | MONTEREY | pop 3161 | Accepted | L 0 G 0 U 676 NL 230 LC 0
  CA3910001 | CALIFORNIA WATER SERVICE - STOCKTON | SAN JOAQUIN | pop 176266 | Accepted | L 0 G 0 U 0 NL 47015 LC 0
  CA4110006 | CALIFORNIA WATER SERVICE - BEAR GULCH | SAN MATEO | pop 61431 | Accepted | L 0 G 0 U 0 NL 19291 LC 0
  CA4110007 | CALIFORNIA WATER SERVICE - SAN CARLOS | SAN MATEO | pop 35344 | Accepted | L 0 G 0 U 10076 NL 845 LC 0
  CA4110008 | CALIFORNIA WATER SERVICE - SAN MATEO | SAN MATEO | pop 102348 | Accepted | L 0 G 0 U 0 NL 26354 LC 0
  CA4110009 | CALIFORNIA WATER SERVICE-S SAN FRANCISCO | SAN MATEO | pop 64121 | Accepted | L 0 G 0 U 15446 NL 1729 LC 0
  CA4310001 | CWSC LOS ALTOS SUBURBAN | SANTA CLARA | pop 70175 | Accepted | L 0 G 0 U 15503 NL 3267 LC 0
  CA4810002 | CALIFORNIA WATER SERVICE CO. - DIXON | SOLANO | pop 10623 | Accepted | L 0 G 0 U 2649 NL 506 LC 0
  CA4810701 | CALIFORNIA WATER SERVICE CO.-TRAVIS AFB | SOLANO | pop 18111 | Accepted | L 0 G 0 U 0 NL 176 LC 0
  CA5400935 | CWS - MULLEN WATER COMPANY | TULARE | pop 138 | Accepted | L 0 G 0 U 0 NL 45 LC 0
  CA5410016 | CWS - VISALIA | TULARE | pop 148496 | Accepted | L 0 G 0 U 28174 NL 20796 LC 0
  CA5410041 | CWS - TULCO WATER COMPANY | TULARE | pop 716 | Accepted | L 0 G 0 U 184 NL 2 LC 0
  CA5610016 | CALIFORNIA WATER SERVICE CO - WESTLAKE | VENTURA | pop 19533 | Accepted | L 0 G 0 U 6895 NL 11 LC 0
loose matches NOT in the list (/CAL ?WATER|CWS/): CA1710005 LUCERNE WATER CO. - CAL WATER SERVICE ; CA2400046 BLACK RASCAL WATER COMPANY ; CA4900514 RANCHO DEL PARADISO-CAL WATER SVC (PUC) ; CA4900546 HAWKINS WATER CO-CAL WATER SERVICE (PUC) ; CA4900785 NOEL HEIGHTS-CAL WATER SERVICE (PUC) ; CA4910018 ARMSTRONG VALLEY-CAL WATER SERVICE (PUC) ; CA5200657 NORCAL WATER WORKS

portfolio (computed from the 37 rows above): 37 systems · lose 25 · lines to clear 264,133 (L 0 · GRR 0 · U 264,133) · lead connectors 0
  lose & population > 50000: 9 · unknown 1..1500: 10 systems → interpolation inspections 892 (ceil 20 % each) · unknown > 1500: 15
  ordered by lines to clear: CA1510003 52,060 · CA1910033 31,869 · CA5410016 28,174 · CA1910036 26,874 · CA1910134 24,355 · CA1910104 23,500 · +19 more
  keep (as reported): 12 · not reported: 0
```

The figures in §1.5 and §2 (moment 2) are these. The build's offline suite asserts them exactly against a
D1 snapshot. The live suite asserts that they still hold, or **fails loudly** so a person re-reads the
record.

### 4.3 D3 — the address file (September 2026) for the counties 01–18 file

The file was downloaded in full (366,524,039 B in 1,003 s, `Last-Modified: Mon, 21 Sep 2026 21:24:33 GMT`)
and read with Python's `csv` module (UTF-8 with BOM):

```
header SubmissionYear,PWSID,PWS_Name,LineID,StreetAdr,OtherIdent,SoMaterialClass,SoLeadPresent,SoEverPresent,SoInstallDate,SoLineSize,SoMaterialBasis,CoMaterialClass,CoInstallDate,CoLineSize,CoMaterialBasis,EntireClass
rows 1685831 · wrong column count 1068 · systems 892 · no address and no other identifier 286
SubmissionYear {'2024': 1621638, '2025': 63125}
EntireClass {'Non-lead': 1379445, 'Lead Status Unknown': 283938, 'Invalid': 11655, '': 4948, 'Galvanized Requiring Replacement': 4773, 'Missing Information': 4}
SoLeadPresent {'No': 1389126, 'Unknown': 263234, 'no': 17953, 'NO': 10454, 'Non-Lead - Plastic': 1066, '': 1037, 'Galvanized': 796, 'No, Was Present in the Past': 658, 'Yes': 401, 'Non-Lead - Copper': 29, 'Non-Lead - Other': 7, 'unknown': 2}
CA1510003 SoMaterialBasis {'Installation date is after state or local lead ban': 62096, '': 3812, 'Historical Records': 1548}
systems with rows in both 2024 and 2025 submissions: 33 of 892; only 2025: 17
  CA1510003 2024: rows 67456 U 52060 GRR 0 NL 15396 invalid 0 · SoLeadPresent unknown 0 yes 0
  CA1510026 2024: rows 211 U 168 GRR 0 NL 43 invalid 0 · SoLeadPresent unknown 0 yes 0
  CA1510026 2025: rows 211 U 0 GRR 0 NL 211 invalid 0 · SoLeadPresent unknown 0 yes 0
  CA1500374 2024: rows 46 U 36 GRR 0 NL 10 invalid 0 · SoLeadPresent unknown 0 yes 0
  CA1500374 2025: rows 46 U 0 GRR 0 NL 46 invalid 0 · SoLeadPresent unknown 0 yes 0
  CA1510055 2024: rows 8451 U 0 GRR 0 NL 8451 invalid 0 · SoLeadPresent unknown 0 yes 0
  CA1510055 2025: rows 8451 U 0 GRR 0 NL 8451 invalid 0 · SoLeadPresent unknown 0 yes 0
newest submission per PWSID (counties 01-18): systems 892 · any Lead/GRR/Unknown line or lead connector 150 · none of those but unknown connectors 54 · none at all 688
```

What the build takes from this: (a) Bakersfield's **67,456** rows (one 2024 submission) equal D1 exactly.
(b) For **CA1510026** the 2025 submission has **0 unknown** where D1 has 168. The card shows both (§2.6),
and the strip stays on D1. (c) **54 systems** in this file show no Lead/GRR/Unknown line and no lead
connector but list **unknown connectors** in their newest submission. They read "keeps (as reported)" in
D1, and the card adds the connector line. The other four files (counties 19–58, ~2.1 GB) are read at
build time, and the build prints the same lines for them. **Not done in this pass:** files 19, 20–33,
34–38 and 39–58 were not downloaded (~0.37 MB/s from this host). The column note (T10): values such as
`Non-Lead - Plastic` in `SoLeadPresent` are a column shift in the published rows, and 1,068 rows have the
wrong column count; both are kept as published or counted, never repaired.

**All five files, read 2026-10-27 (U.13)** by `app/build-addresses.py` (each file's size and
`Last-Modified` checked against its saved response headers; header row = the one above):

```
SrvLineCA01thruCA18.csv: 366524039 B · LM 2026-09-21 · rows 1685831 · wrong column count 1068 (no PWSID 0) · systems 895
SrvLineCA19.csv:         537368100 B · LM 2026-09-21 · rows 2199133 · wrong column count 134  (no PWSID 0) · systems 209
SrvLineCA20thruCA33.csv: 530031304 B · LM 2026-09-21 · rows 2256897 · wrong column count 399  (no PWSID 0) · systems 896
SrvLineCA34thruCA38.csv: 521059586 B · LM 2026-09-21 · rows 2142834 · wrong column count 157  (no PWSID 1) · systems 412
SrvLineCA39thruCA58.csv: 545001254 B · LM 2026-09-21 · rows 2356414 · wrong column count 181  (no PWSID 0) · systems 1540
all files: systems 3952 · with two submissions 114 · newest submission: any Lead/GRR/Unknown line or lead connector 571 ·
  none of those but unknown connectors 290 · none at all 3091 · PWSID published lower-case or space-padded: 90 systems (T14)
  in the files but not in D1: 38 · in D1 but in no file: 366
portfolio (newest submission): 37 of 37 have rows · extracted 452,412 rows (79 MB, data/addr/) · CA1510003 2024 67,456 = U 52,060 + NL 15,396
  differ from D1: CA1510026 (D1 U 168 NL 43 · 2025 U 0 NL 211) · CA2710013 (D1 U 656 NL 0 · 2025 U 0 NL 656) ·
  CA2710010 (25,259 rows, 1 with the wrong column count → NL 25,258)
  unknown connectors (SoLeadPresent Unknown): CA1910036 27,466 (loses anyway) · CA2710010 25,258 · CA4110008 26,316 ·
  CA4810701 176 — the last three "keep (as reported)" in D1 and get the card's connector line (§2.6)
```

The counties 01–18 file now counts 895 systems (U.12 printed 892): this pass keys on the trimmed upper-case
PWSID and counts wrong-column rows by their PWSID when it is one. **Demo consequence:** 3 of the 12 "keeps"
systems carry the connector line, so moment 2 says *"12 keep (as reported) · 3 of them list unknown
connectors in the State's address file (2026-09-21)"*.

The data dictionary (`lcrr-lsli-datadictionary.xlsx`, 22,782 B, Last-Modified 2025-09-15) defines
`SoLeadPresent` as *"Whether a lead gooseneck, pigtail, or other connector is present … Yes · No · No, Was
Present in the Past · Don't Know; Unknown"*. It also words interpolation as *"Systems with less than 1,500
service lines may use the interpolation method for the entire distribution system if they have inspected
a minimum of 20% of the service lines. Use of this method requires approval by DDW."* (T9).

### 4.4 D2, D4, D5, A1, S1

```
### sabl  2026-10-26T14:01:28.203Z
https://gispublic.waterboards.ca.gov/portalserver/rest/services/Drinking_Water/California_Drinking_Water_System_Area_Boundaries/FeatureServer/0
name "System Area Boundary Layer" · OID OBJECTID_1 (objectIdField OBJECTID_1) · esriGeometryPolygon · wkid 3857 · maxRecordCount 10000 · ACAO http://localhost:8100
editingInfo lastEdit null dataLastEdit null
fields (bound) OBJECTID_1:OID, BOUNDARY_TYPE:String, WATER_SYSTEM_NUMBER:String, WATER_SYSTEM_NAME:String, ACTIVITY_STATUS_CD:String, COUNTY:String, POPULATION:Integer, SERVICE_CONNECTIONS:Integer
count 5078
preflight 200 ACAO http://localhost:8100
CA1510003 polygons: [{"OBJECTID_1":8963571,"WATER_SYSTEM_NUMBER":"CA1510003","WATER_SYSTEM_NAME":"CWS - BAKERSFIELD","BOUNDARY_TYPE":"Water Service Area","COUNTY":"KERN","POPULATION":268129}]
WATER_SYSTEM_NUMBER with > 1 polygon: 21
portfolio in SABL: 37 polygons, 37 distinct systems
CA1510003 geometry outSR 4326: 1 feature(s), first ring 232 vertices, rings 3

### u12-join-and-size  2026-10-26T14:05:22.703Z  Origin http://localhost:8102
SABL distinct WATER_SYSTEM_NUMBER 5057 · D1 rows 4280 · D1 with no SABL polygon 646 (of them with unknown > 0: 19)
SABL statewide f=geojson outSR 4326 precision 5 maxAllowableOffset 0.002: 5078 features · 2.29 MB · 3.5 s
SABL statewide f=geojson outSR 4326 precision 5 maxAllowableOffset 0.0005: 5078 features · 3.63 MB · 5.4 s
D1 ACAO for http://localhost:8102: http://localhost:8102
SABL ACAO for http://localhost:8102: http://localhost:8102

### safer  2026-10-26T14:02:08.934Z
https://gispublic.waterboards.ca.gov/portalserver/rest/services/Hosted/Public_Water_Systems_SAFER_Status_ARGQ/FeatureServer/0
name "Public Water Systems - SAFER Status" · OID objectid (objectIdField objectid) · esriGeometryPolygon · wkid 3857 · maxRecordCount 2000 · ACAO http://localhost:8100
editingInfo lastEdit null dataLastEdit null
fields (bound) objectid:OID, water_system_number:String, risk_assessment_result:String, current_failing:String, final_safer_status:String
count 4993
preflight 200 ACAO http://localhost:8100
CA1510003 SAFER: [{"water_system_number":"CA1510003","risk_assessment_result":"Not Assessed","current_failing":"Not Failing","final_safer_status":"Not Assessed"}]
final_safer_status: [{"final_safer_status":null,"n":1813},{"final_safer_status":"At-Risk","n":662},{"final_safer_status":"Potentially At-Risk","n":427},{"final_safer_status":"Failing","n":408},{"final_safer_status":"Not At-Risk","n":1542},{"final_safer_status":"Not Assessed","n":141}]

### slistatus  2026-10-26T14:02:11.034Z
https://gispublic.waterboards.ca.gov/portalserver/rest/services/Hosted/SLiStatus/FeatureServer/0
→ 200 {"error":{"code":499,"message":"Token Required","details":[]}}

### counties  2026-10-26T14:02:12.183Z
https://services.gis.ca.gov/arcgis/rest/services/Boundaries/CA_Counties/FeatureServer/0
name "CA_Counties" · OID OBJECTID (objectIdField OBJECTID) · esriGeometryPolygon · wkid 3857 · maxRecordCount 1000 · ACAO http://localhost:8100
editingInfo lastEdit null dataLastEdit null
fields (bound) OBJECTID:OID, County:String, FIPS:String
count 58
preflight 403 ACAO http://localhost:8100
```

S1, the statewide summary page (`GET` 200, 69,341 B, text extracted): *"4,022 of 4,309 have reported
inventories … Lead 0 0% · Galvanized Requiring Replacement (GRR) 12,493 0.1% · Lead Status Unknown 694,610
6.9% · Non-lead 9,389,048 93% · Total 10,096,151 … (last updated 8/1/2026)"*; data files *"(last updated
4/21/2026)"*. The page still links `data/SrvLineCA01hruCA18.csv` (the January file) for counties 01–18.

### 4.5 Traps

| # | Trap |
|---|---|
| T1 | Three vintages that never agree: summary 8/1/2026, D1 January 2026, address files 2026-09-21. Every figure carries its own; none is summed with another |
| T2 | D1 `orderByFields … DESC` puts NULLs first. Filter `nbr_unknown IS NOT NULL` or sort in the browser |
| T3 | D1's field is spelled `servicelineinvetorysubmstatus` (sic). Bind it as spelled |
| T4 | A portfolio is a PWSID list. Names vary by system (`CWS - …`, `CWSC …`, `CALIFORNIA WATER SERVICE CO. - …`, `… -CAL WATER SERVICE (PUC)`), and a substring test also catches an unrelated `BLACK RASCAL WATER COMPANY` |
| T5 | D1 `population` ≠ D2 `POPULATION` (Bakersfield 267,881 vs 268,129). Use D1's, per system; never sum D2's |
| T6 | D2, D4 and D1's polygon twins carry `AC_EMAIL` / `AC_PHONE_NUMBER`. Never in `outFields` |
| T7 | The September address files hold **two submissions** (2024, 2025) for some systems (33 of 892 in counties 01–18). Take the newest `SubmissionYear` per PWSID, or rows double and classes conflict |
| T8 | 646 D1 systems have no D2 polygon (645 with a point + `CA0000000`, T16), and 21 systems have several polygons: draw the point; count once |
| T9 | Two published wordings of interpolation: the dictionary (2025-09-15: "< 1,500 service lines … 20 % inspected") and the LCR Unit training (2026-10-07: "≤ 1,500 unknowns … inspect 20 % of unknown lines"). The app applies the newer one, labelled, and quotes both |
| T10 | The address rows carry case variants (`No`/`no`/`NO`), shifted values (`Non-Lead - Plastic` in `SoLeadPresent`), `Invalid` and blank `EntireClass`, and 1,068 rows with the wrong column count. Show them verbatim and count them; never repair |
| T11 | The page links the January file for counties 01–18 (`…hruCA18.csv`); the September file (`…thruCA18.csv`) sits beside it, unlinked. Read `Last-Modified` and the header |
| T12 | The counties host's preflight answers 403 (GET with CORS works). Send simple GETs only; no custom headers |
| T13 | The per-system status service is token-gated (499). It is a cited absence, never substituted silently |
| T14 | The address files spell some PWSIDs lower-case or with a trailing space (`ca2000293`, `CA0410018 `: 90 systems). Join on the trimmed upper-case PWSID; keep the rows verbatim and record the published spelling |
| T15 | A system can "keep" on lines in D1 while every row of its newest address submission says the connector is `Unknown` (CA4110008: 26,316 of 26,354). Show both vintages; never change the D1 state |
| T16 | D1 carries a placeholder record `CA0000000` with every field null and no point (found by the first live run, U.14). Of the 646 D1 systems with no SABL polygon, 645 have a point and this one has neither: count it as not reported, draw nothing, say so |
| T17 | MapLibre fires `styledata` for every `setData`. Re-hydrating sources on each one loops forever and the map never goes idle: re-add a source or layer **only when it is missing** (after a basemap swap) |

## 5. Build steps — the house vanilla pattern

Path: **house vanilla** (`strata/docs/guide/building-apps.md` §1): no React, no bundler, no key. Port
**8102** (the sector's range is 8100–8109; 8100 is taken by the sector's other app). The browser suite's
CDP port is **8108**.

### 5.0 Guided wizard — the answers that set the defaults

| Question | Default |
|---|---|
| Our systems | the demo portfolio (37 PWSIDs, §3) |
| Opening view | statewide, then fly to Kern (`[-118.9, 35.4]`, z 9) |
| Class chips | all (Unknown · GRR · Lead · Lead connectors) |
| Theme | light |

### 5.1 Prerequisites and vendoring

`cd strata && pnpm install && pnpm -r build`, then `node strata/packages/map-controls/scripts/vendor.mjs
<app>` and `node strata/packages/map-controls/scripts/check-drift.mjs <app>` → **OK** (both take the app
folder; the script writes `<app>/map-controls/` itself).

### 5.2 Extract the address rows (build time, once per address-file release)

`app/build-addresses.py` (Python 3, standard library only, run with `python -I`; the files are untrusted
downloads: put them in their own empty folder and pass the paths as arguments). It reads the five files
named in `data_sources_ca.md` § "DDW service-line inventory — address level (CSV)", streams each with
`csv` (UTF-8 BOM), and writes:
- `app/data/addr/<PWSID>.csv`: the newest-submission rows for every PWSID in the demo portfolio,
  verbatim, in D3's bound columns (Bakersfield ≈ 67,456 rows);
- `app/data/addr-summary.json`: for **every** PWSID in the files, the newest submission year, row count,
  counts per `EntireClass` value, `SoLeadPresent` = yes / unknown (case-insensitive), wrong-column rows,
  and the file + `Last-Modified` it came from.
It **fails** if a file's `Last-Modified` or header differs from §4.3, if Bakersfield's newest submission is
not 67,456 rows = 52,060 U + 15,396 NL, or if a portfolio PWSID has no rows without a recorded reason. It
prints the §4.3 lines for all five files. Never retype a row; never geocode.

### 5.3 Files

```
app/
  index.html           shell: header · notice · strip · main map · inset rail · system card · address drawer; tokens §2.3
  lsli-portfolio.mjs   domain, DOM-free: states, ordering, path, strip, two-vintage compare, exports, import parse
  layers.mjs           ESRI Web Map JSON for D1/D2/D5 (+ drawingInfo per §2.3), the inset spec, Esri→GeoJSON, LayerDescriptors, systemSearch provider
  server.mjs           static server, port 8102, opens no sockets
  build-addresses.py   §5.2
  data/                addr/<PWSID>.csv · addr-summary.json · demo-portfolio.json (37 PWSIDs) · d1-snapshot.json (offline suite only)
  map-controls/        vendored
  test-lsli.mjs        LIVE suite
  test-render.mjs      OFFLINE suite
  drive.mjs            BROWSER suite (CDP 8108)
  README.md · shots/
```

### 5.4 `lsli-portfolio.mjs` — the domain

`isReported(r)` · `stateOf(r)` → `lose | keep | notReported` · `linesToClear(r, classes)` ·
`order(rows)` · `pathOf(r)` → `{ kind: "interpolation" | "stratified" | "none", inspections?, label }`
(labels verbatim from §2.6) · `strip(rows, portfolio, classes)` · `compareVintages(d1Row, addrSummary)` →
`{ differs, lines }` · `parseImport(csv)` (D3 column names; never uploaded) · `draftTemplate(...)`,
`draftWorklist(...)`, `publicPreview(pwsid)` (§5.7). Every network call goes through an injectable
`net.fetch`.

### 5.5 `layers.mjs` — the map spec

Main `operationalLayers` top-first: `selected` · `portfolio` (outline) · `records-points` (D1 points for
systems with no polygon) · `systems` (D2 polygons joined to D1 by PWSID in the browser, renderer
`classBreaks` on the joined `unknown_share`, plus a `not reported` symbol) · `counties`. Each layer has
genuine ESRI `drawingInfo` (no `esriSMSPath`) and a `popupInfo` naming publisher and vintage. `baseMap`:
`vt-gray`. `initialState.viewpoint` per §5.0. D2 is loaded statewide once, with `f=geojson`,
`maxAllowableOffset=0.002` and `geometryPrecision=5` (2.29 MB on 2026-10-26, 3.09 MB on 2026-10-27 for
the same 5,078 features — the size moves day to day, so test the count, never the bytes). The portfolio's polygons are
re-queried at `maxAllowableOffset=0.0002` for the insets. D1 is paged three times (2,000 each) by `objectid`.
One retry on a network-level failure. `map.on('error')` turns a tile, glyph or sprite failure into a
self-clearing note, never `console.error`. **Insets**: a second spec per inset with that system's polygon
(or point), its neighbours at 30 % opacity and the counties. Each inset is its own `maplibregl.Map` and
calls `mountMapControls` (§2.4) and carries its own legend card (publisher + vintage). After a basemap
swap, sources and layers are re-added **only when missing** (T17). An inset removed from the rail routes
its `AbortError`s to the map-error note, never `console.error`. Keyboard shortcuts (L/B/G/F) act on the
**focused** map. Credits start collapsed on insets (and on the main map below 1,000 px); open drawers and
legends clear the real credit height. The `systemSearch` provider is a local, case-insensitive match over D1
`system_name` / `number0` → `{ label, lng, lat, bbox }` from D2 (or D1's point).

### 5.6 The rail, the strip and the card

The rail mounts insets lazily (IntersectionObserver) and never more than six. A "+N more" pick swaps into
the least recently used slot (`map.setStyle`-free: swap sources only). The strip recomputes in < 20 ms on
4,280 rows. Selecting a system lays the page out first (card height), resizes the maps, then frames the
system with padding; opening the address drawer re-frames it unless the user has moved the map. The address drawer loads `data/addr/<PWSID>.csv` on open, pages 100 rows at a time and
filters by the chips in the browser.

### 5.7 The three drafts

- **"Draft for the DDW LCRI inventory template"**: CSV, one row per portfolio system: `pwsid,
  system_name, county, population_as_reported, submission_status, 17a Lead, 17a Galvanized Requiring
  Replacement, 17a Lead Status Unknown, 17a Non-Lead, 17a Total Entire Service Lines Reported, 18 Lead,
  18 Unknown, 18 Non-Lead, 18 No Connector Present, state_1nov2027, source_per_system ("State Water Board
  per-system record, January 2026"), source_address_file ("2026-09-21, submission <year>")`. The `17a` /
  `18` headings are the template's own, **read 2026-10-27** (U.13) from the DDW workbook
  `docs/2026/lcri-inventory-template-final-100.xlsx` (108,939 B, Last-Modified 2026-10-07; the 500 / 5k /
  20k variants differ only in row count), *Inventory Report* sheet: item **17a "Summary of Entire Service
  Lines"** (C115–C119) and item **18 "Materials Reported for Connectors"** (C139–C142). Both are
  auto-populated in the workbook from the *Detailed Inventory* sheet. Sources: 17a and 18 Lead from the
  per-system record (January 2026); 18 Unknown = the address file's `SoLeadPresent` Unknown / Don't know
  for the newest submission (2026-09-21, labelled); 18 Non-Lead and 18 No Connector Present are in
  neither published record and read **`not in the published record`**, never 0. The workbook is linked
  from DDW's *LCR Water System Resources* page, not from the service-line data page.
- **Verification work list**: CSV, one row per losing system: `pwsid, system_name, unknown_lines, grr_lines,
  lead_connectors, path, inspections_interpolation_guidance, path_note ("DDW training guidance, 7 Oct
  2026 — requires an LCR Unit-approved workplan"), triage_mark (local), note (local)`.
- **Address-level public-page preview** = the browser's print sheet (no PDF library): the system's name,
  PWSID, totals per class with connectors listed separately, then its rows (street address or other
  identifier, entire-line class, connector). It prints all rows: it never cuts silently, and it says *"<N> rows, <P> pages"*
  before printing, with *"print the first 500 rows (preview)"* as an explicit choice (Bakersfield, all rows
  = 1,687 pages; the sheet then says *"the first 500 of 67,456 (preview, chosen)"*). The sheet carries the
  path label (`publicPreview.pathLabel`).
  The not-of-record line and **"DRAFT — not a submission"** appear as corner tag, diagonal and footer,
  `position:fixed`, so they repeat on every printed page.
- Both CSVs open with `# DRAFT — not a submission` and the not-of-record line.

### 5.8 Local state, and the optional write-back

The portfolio, triage marks, notes and the import live in `localStorage` (try/catch; the app works
without it), keyed by PWSID, labelled "local — not shared" wherever shown, and leave only through the
drafts. **Optional, never in the loop:** a customer may publish its own reviewed inventory read-only to its
own Strata Serve (`/publish`, GeoParquet → FeatureServer), or write verification results to its own
authenticated ArcGIS layer through `@strata/auth-arcgis` (`assertEsriBackend`; short-lived,
referer-bound token; no password stored or printed). The app degrades to read-only without either.

### 5.9 Run

`node app/server.mjs` → `http://localhost:8102/`. `node app/test-lsli.mjs` (live) · `node
app/test-render.mjs` (offline) · `node app/server.mjs 8102 &` then `CDP_PORT=8108 node app/drive.mjs
8102` (browser; one browser suite at a time in the sector).

## 6. Verify the app

**Offline suite (`test-render.mjs`).** Boots the shipped module against a DOM + MapLibre stub on
`d1-snapshot.json` and the extract. It checks: the §4.2 figures exactly (25 of 37 · 264,133 · 9 · 10 → 892
· 15 · 12 keep); the statewide figures (494 · 599,722 · 326 → 12,732 · 60 · 36 · 489 not reported); NULL
counts → "not reported", never 0; the path labels verbatim and **no number for > 1,500**; CA1510026's
two-vintage line; Bakersfield's 67,456 rows paged 1–100; chips filtering the table; the no-polygon
(645 points + `CA0000000`, T16) and several-polygon states; a name search that only proposes; a paste of 201 PWSIDs refused, not cut; the
not-of-record line in the DOM and in both CSVs; the watermark in the print sheet; no contact column in any
`outFields`; OpenFreeMap absent from every URL; no geocoder URL anywhere. **1,069 assertions** (U.16).

**Live suite (`test-lsli.mjs`).** For D1, D2, D4, D5 and A1: name, OID, sr and count as in §4; every bound
field present; CORS for `Origin: http://localhost:8102`; the portfolio figures of §4.2 (fail loudly on
change); A1 still 499 (if it opens, the test fails so a person re-reads the rule); S1's table still reads
as §4.4. Also: 646 no-polygon = 645 points + `CA0000000`; the five address files' size and
`Last-Modified`; the extract read through the `net` seam. **146 assertions** (U.16).

**Browser suite (`drive.mjs`, CDP 8108).** First paint: shading + legend with publisher and vintage +
strip. `runMapControlsConformance` on the main map `({ tools: { search: true }, expect: { minLayers: 4,
scale: false } })` and on **every** mounted inset `({ tools: {}, expect: { minLayers: 2, scale: false }
})`. Nothing covers any cluster or its drawer (bounding boxes, every map). Inset ≥ 300 × 280. Drawers and
the address drawer resize by drag and arrow keys. Esc order: popup → tool → drawer → address table → card
→ selection → chips. Light ↔ dark swaps `vt-gray` ↔ `vt-gray-dark` on all maps, and the authored basemap
wins on mount. Contrast re-measured ≥ 4.5:1 in both modes. No request to OpenFreeMap, Photon or any
geocoder in the network log. Never more than 7 WebGL contexts. Phone width 390 px without horizontal
scroll, insets keeping their clusters. **Screenshots looked at**, including one inset with its cluster and
an open basemap drawer. Conformance is scoped per map container (`window.__smcScope`, harness-only).
**430 assertions**, conformance 23/0 on each of the 7 maps (U.16).

**Demo path (in the browser, screenshots looked at).** (1) Open → statewide shading → Kern; the legend
shows publisher + "January 2026", and the strip says "California reports 0 lead service lines (DDW summary
8/1/2026)". (2) The demo portfolio loaded → the strip reads **"25 of 37 … 264,133 … 9 … 10 systems · 892
inspections … 15 … stratified … 12 keep (as reported) · 3 of them list unknown connectors in the State's
address file (2026-09-21)"** with the guidance label (the three: CA2710010, CA4110008, CA4810701); insets
ordered Bakersfield, Dominguez, Visalia, ELA, Herm/Redo, "…PALOS VER" (the name is truncated in the State's
record — match it as published), "+19 more". (3) Click the Bakersfield inset → main map frames CA1510003 →
the card shows "stratified sampling (guidance) — sample size set by the workplan" → Open address rows →
"rows 1–100 of 67,456 · address file 2026-09-21". Mark "resolve first" ("local — not shared") → Draft ▾ →
both CSVs + the preview print sheet (choose *"print the first 500 rows (preview)"*) to
`shots/demo-3-preview.pdf`; check the watermark, the not-of-record line and the path label.

**Sector checks.** No polling timer (`setInterval` / `refreshInterval` absent). No computed class or
"likely" text (grep `likely|predict`). No figure without a vintage. Every capped list says `+N more`. No
population total.

### 6.1 Handback — U.16 (final, 2026-10-27)

> **1,645 assertions green** (146 live + 1,069 offline + 430 browser, of which map-controls conformance
> 23/0 on each of 7 maps), verified 2026-10-27 17:22–17:27. `check-drift` **OK** (`@strata/map-controls`
> 1.0.4, 40 files). Runs at `node app/server.mjs` → `http://localhost:8102/`; browser suite
> `CDP_PORT=8108 node app/drive.mjs 8102`.

**Gate walk (`app-design.md` §7 + `building-apps.md` §7).** Purpose answered on the first screen (the strip:
25 of 37 · 264,133 · 892 inspections (guidance) at 1920; on a phone the three-number band above the map) ·
silhouette `insets-grid` as `ALLOCATION.md` (main map left, 2-column inset rail right, card under) — differs
from New #1's `time-player` at a glance · 12 connections fire and are logged (`S.wires`), signature loop
inset → main frame → card → address rows → drafts end-to-end · every layer/field from §4, live suite
re-reads them · phone 390 px, no horizontal scroll, insets keep their clusters · main and inset drawers and
the address drawer resize by drag and keys · standard cluster on every map, search only on the main map,
gallery ticks `vt-gray` (screenshot `inset-cluster-basemap-drawer.png`, an inset's gallery open) · a second
click on the selected inset or system releases it (offline-tested) · one accent, light default, semantic
lose/keep/not-reported colours · keyless, first paint not blocked on tiles · no write paths (the optional
write-back is outside the loop, §5.8) · opens on its signature (statewide → Kern with the strip; looked at) ·
contrast from tokens, worst 5.84:1 light / 7.04:1 dark · nothing synthesized: no-polygon systems at the
State's point, `CA0000000` drawn nowhere and said, `+19 more`, 500-row print preview stated as a choice.
The legend line ("filters rather than fades, shift-click isolates") is the vendored control's behaviour,
covered by conformance; this app's legend card is a publisher · vintage list and the **class chips** filter
(§2.7) — the same reading as New #1. No line failed.

**Screenshots looked at (U.16, refreshed by the run):** `demo-2-the-number.png` (strip = §4.2 exactly,
incl. the keep line), `inset-cluster-basemap-drawer.png` (Bakersfield card + inset gallery inside its
inset), `demo-3-preview-sheet.png` (watermark, not-of-record line, path label, "first 500 of 67,456
(preview, chosen)"), `dark.png`, `phone.png`.

**Honest limits.** Two vintages (per-system record January 2026, address file 2026-09-21) shown side by
side, never merged; the statewide summary (8/1/2026) does not equal the sum of the per-system record (§4.1).
Inspections are the DDW **training guidance** figure for ≤ 1,500 unknowns only and require an approved
workplan; > 1,500 has no number. Address rows are extracted for the 37 demo systems only (79 MB); any other
system shows the "not extracted" state. 18 Non-Lead / No Connector Present read "not in the published
record". At 1280 × 800 two insets show only with the card closed, and the address table stacks below the
card (the page scrolls). In **dark mode the 0 % class (`#e6f2f0`) is the brightest fill on the map** — the
data ramp is identical in both themes by §2.3, so the least urgent systems read loudest; a per-theme ramp
would fix it (user's call). The main map's credit bar stays light in dark mode (vendored control).

**Fixed in U.25 (U.24 finding):** a failed SAFER fetch no longer reads as "no SAFER status published" — it is recorded as failed, the card says "could not be loaded (feed error) — retry" with a retry, and the next selection re-fetches it. Suites: live 146/0 · offline 1,092/0 · browser 436/0.

**Unverified.** The PDF itself was not rendered (the print-view PNG was checked); a real file-picker
upload (the import lane is driven programmatically); contrast from pixels (tokens only); the basemap
catalog was not re-probed by this sector (C-5); printing on paper.

## 7. Harvest — gaps into `strata/docs/troubleshooting.md`

- **The `insets-grid` silhouette has no inset-rail registry key.** Each inset needs its own
  `mountMapControls`, and the package's secondary-map mode (`maps: [...]`) shares one cluster, which
  constraint 11 does not allow for insets. Library question: an inset preset (compact drawer width,
  minimum size) for `@strata/map-controls`.
- **New trap: a state address file can hold two submissions per system** (T7). Take the newest
  `SubmissionYear`.
- **New trap: a data dictionary and a newer training deck word the same threshold differently** (T9).
  Apply the newer one and quote both.
- **New trap: published row values sit in the wrong column** (T10). Count and show them; never repair.
- **Note: the search tool's default geocoder must be replaced when nothing may be geocoded.** Pass a local
  `provider`; then no geocoder request is made.

## 8. Sources

| Source | Where it will be recorded after the E1 merge |
|---|---|
| DDW per-system service-line counts (D1) | `.private/data_sources/data_sources_ca.md` § DDW per-system service-line counts |
| DDW service-line inventory — address level (CSV) (D3) + data dictionary | `data_sources_ca.md` § DDW service-line inventory — address level (CSV) |
| SABL water-system boundaries (D2) · SAFER status (D4) · counties (D5) | `data_sources_ca.md` (already recorded, verified 2026-10-21/25, re-probed here) |
| DDW statewide summary page (S1) · per-system status service (A1, gated) | `data_sources_ca.md` § DDW per-system service-line counts (notes) |
| DDW LCRI Inventory Instructions (Rev. Oct 2026) + LCR Unit training 1 (2026-10-07) | `data_sources_ca.md` § DDW LCRI inventory instructions + training deck |

Standards read (§1.2): 40 CFR 141.84(a), (a)(5)(ii), (a)(6), (b)(5) (eCFR 2026-10-01) · DDW *LCRI
Inventory Instructions* (Rev. October 2026) · DDW LCRI training 1 "Baseline Inventory" (2026-10-07) ·
DDW data dictionary (2025-09-15) · HSC §116885 · 22 CCR §64551.60 · EPA LCRI page.
