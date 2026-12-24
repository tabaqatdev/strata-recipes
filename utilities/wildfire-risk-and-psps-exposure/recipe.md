# Recipe — Wildfire Risk & PSPS Exposure (Utilities)

> **Researched — buildable.** §1/§1.1 written from research 2026-10-26 (Step 3a); §2–§8 written and every
> bound source re-probed 2026-10-26 (Step 3b). No old app or recipe exists: built from nothing. Market
> US-California · English only · read-only · house vanilla pattern · port 8100.

**Template:** `time-player` — Time Player.

**Published brief** — verbatim from tabaqat.net/solutions (category "Utilities"):

> **Wildfire Risk & PSPS Exposure** · Status: **NEW** (shown as Soon)
> EN: "Territory-wide ignition risk, PSPS candidate circuits, customers affected"
> Standard: Utility wildfire mitigation plan

**Allocation ruling:** KEEP-RESHAPED — the filed record of a fire season, read by High Fire-Threat
District tier; not the live grid picture, and not a re-derived ignition-risk model.

---

## 1. Study *(Step 3a — written 2026-10-26)*

> Markers: **[V]** = the page or file was opened and read on 2026-10-26 (or in the 2026-10-25 data probes,
> re-used here) · **[S]** = seen only in a search result or a citation inside another document · **[L]** = lead,
> not verified.

### 1.0 The one business question

> Across the season just ended, which circuits in CPUC High Fire-Threat District Tier 2 and Tier 3 were
> de-energized more than once, how many customers and Medical Baseline customers sat on them according to
> the utilities' own filed post-event reports, and where does that record say next season's mitigation
> should go first?

"More than once" is read against the **published definition**, not an invented threshold. Energy Safety's
WMP glossary defines a **frequently de-energized circuit** as *"Three or more PSPS events per calendar year
per line circuit"* **[V]** (the definitions appendix of a large filer's 2026-2028 base WMP R2, Vol. 2, dated
30 Dec 2025, which reproduces Energy Safety's terms). So the app shows two bands, both from filed records:

- **Meets the definition** — a circuit in **three or more** filed PSPS events in the calendar year;
- **One event away** — a circuit in **exactly two** filed events (it becomes "frequently de-energized" at the
  next one).

The app never computes a third, "risk" band (SR-6).

### 1.0b The decision, and who makes it

**The decision.** Which circuits the wildfire-mitigation team puts at the top of next season's mitigation
list (a local, exportable proposal, labelled "local — not shared"), and the circuit counts, customer and
Medical Baseline figures its drafts carry into three filings that already ask for them (§1.2).

**Who makes it (by role).** The wildfire-mitigation / WMP compliance manager or the PSPS regulatory-reporting
manager at a small or mid California electrical corporation, or the consultant drafting its WMP Update or
pre-season report. Second: a transmission-only electrical corporation's compliance lead (its transmission
lines can be "frequently de-energized" too; the WMP tables carry transmission rows **[V]**), and a
non-utility party whose own obligations depend on where shutoffs fall (a wireless carrier with backup-power
duties in Tier 2/3, a water system on a repeatedly de-energized circuit). Rural school districts told one
filer of *"significant operational challenges from repeated outages"* **[V]** (2025 post-season report,
complaints section) — repeat exposure is the felt problem, not a single event.

### 1.2 The standards that govern it (read)

| Instrument | What it requires that this app answers | Read |
|---|---|---|
| **Public Utilities Code §8386(c)** (WMP contents; SB 533 of 2021) | The WMP must identify **circuits that have frequently been de-energized** and the measures taken or planned to reduce the need for, and impact of, future de-energization | **[S]** — bill summary seen; the statute page refused scripted and fetched access (403) — the exact paragraph number is re-read in §4 before it is quoted |
| **Energy Safety 2026-2028 WMP Guidelines** — definitions + WMP §4.3 "Frequently De-Energized Circuits", Table 4-3 | Glossary: ≥ 3 PSPS events per calendar year per line circuit. Table 4-3 columns: *Entry # · Circuit ID · Name of Circuit · Dates of Outages · Numbers of Customers / Hours of PSPS per Outage · Measures Taken, or Planned to Be Taken, to Reduce the Need for and Impact of Future PSPS of Circuit · Estimated Annual Decline in PSPS Events and PSPS Impact on Customers (customer hours)* | **[V]** in a filer's 2026-2028 base WMP R2 Vol. 2 (Appendix A definitions; Appendix F Table 4-3, ~200 distribution entries + transmission rows, dates 2019-2024) |
| **D.21-06-034, Appendix A p. A14, §K-1.b** (PSPS pre-season report, due 1 July) | *"Identify circuits at greatest risk of de-energization during the upcoming wildfire season. Include the number of times each circuit was de-energized during the prior four calendar years"* and the risk-reduction steps per circuit. SED's Table 15 "High Risk PSPS Circuits": Circuit ID · Circuit Name · Segment ID/Name (optional) · Distribution/Transmission · **Number of Times De-energized (last four calendar years)** · Total MBL · Total AFN (incl. MBL) · Total CFI · Total Customers · Steps · Start Date · Estimated Completion Date | **[V]** in a filer's PSPS 2026 Pre-Season Report, dated 1 July 2026 |
| **D.21-06-034 + D.21-06-014 OP 65/66** (PSPS post-season report, due 1 March) | One report per filer per year on the SED template: amendments to post-event reports, aggregate data, census-tract data (geospatial + non-spatial workbooks), circuit-by-circuit mitigation per event, updated post-event tables and geodatabase | **[V]** a filer's 2025 post-season report, dated 2 March 2026 (cover, Sections I-IV, attachment list). No cross-event, per-circuit frequency table was found in it (searched for "times", "repeat", "frequent") |
| **Resolution ESRB-8 · D.19-05-042 OP 1 · SED post-event template** | Post-event report within 10 business days; a zipped `.gdb` of de-energized polygons (WKID 3857) and a per-circuit table with HFTD tier, customers, MBL and AFN counts | **[V]** 2026-10-25 (a filer's 2026-09-12 post-event report and its tables and `.gdb`, pre-extracted); SED's template "as of March 2026" exists **[S]** |
| **CPUC HFTD** — D.17-12-024, GO 95 | Tier 2 (elevated) / Tier 3 (extreme), shown as published | **[V]** 2026-10-25 (CPUC fire-threat maps page) |

**What the standards add up to.** The *number* this app shows is not new to the regulator: the law and the
guidelines already ask every filer for a list of frequently de-energized circuits, with counts. What the
standards do **not** give anyone is that list **as the season runs and just after it ends, across every
filer, read from the post-event filings, tier by tier, on a map** — each filer answers it once a cycle, for
its own circuits, in a PDF table, with a look-back window that closes before the season it is read in.

### 1.3 Benchmarks (read — not only Esri)

| Benchmark | What it shows | What it cannot show | Read |
|---|---|---|---|
| **CPUC PSPS Event Map since October 2021** (public ArcGIS layer, 73 events to 2026-10-02) | One dissolved polygon per **event** per filer, with dates and customers de-energized per event | No circuit, no tier, no MBL, no repeat count — an event polygon is not a circuit | **[V]** 2026-10-25 (layer metadata + 73 rows) |
| **A large filer's public WMP web map** (ArcGIS Experience "2026-2028 WMP webapp", public, item modified 2025-04-03; "§4.3 Frequently Deenergized Circuits") | 197 distribution circuit lines and 44 transmission lines with `CIRCUITID` + a cumulative `CountPSPSevent` (3 to 18), data last edited 2025-03-04, over HFTD and the territory; also the filer's own risk-model segments ("WDRMv4 Circuit Segment Risk Levels", 3,767 lines) | One filer; 2019-2024 cumulative (no year split, so the ≥ 3-per-calendar-year test cannot be read from it); no customers, no MBL, no tier; frozen at the WMP filing — none of the 2026 season | **[V]** item JSON + web map JSON + layer metadata/counts, 2026-10-26 |
| **WMP Table 4-3** (PDF appendix of the same WMP) | Per circuit: ID, name, every outage date 2019-2024, customer hours, measures, the **estimated annual decline** in PSPS events | One filer; a PDF; history ends 2024 | **[V]** |
| **Pre-season report Table 15** (each filer, 1 July) | High-risk PSPS circuits with times de-energized in the prior four calendar years, MBL, AFN, CFI, steps | Written before the season; one filer; four calendar years, so the current season appears only next July | **[V]** |
| **Post-season reports** (each filer, 1 March) | Per-event circuit mitigation tables, census-tract workbooks, corrections | No cross-event circuit frequency (in the report read); one filer | **[V]** |
| **Technosylva** (Wildfire Analyst / FireSim; CPUC-commissioned reviews of 2019 PSPS events) | Fire-spread simulation and risk forecasting for utilities and agencies; the CPUC reviews simulate fire spread from hypothetical ignitions on de-energized lines | Forward-looking models, not the filed de-energization ledger; the product page returned 404 when opened | **[S]** (CPUC review PDFs and a company profile in search results) |
| **EPRI wildfire technology database** — a PSPS-anticipation dashboard (Firescape) listed alongside FireSim | Forecasts PSPS up to seven days ahead with per-segment thresholds | A forecast, not the filed record | **[S]** |
| **University research** (a UCLA risk-sciences PSPS decision framework for hardened circuits; an SVM trained on post-event reports) | Which hardened circuits could stay energized; modelling PSPS decisions | Research tools; neither publishes the filed season ledger | **[S]** |
| **AiDASH · Overstory · Neara** (vegetation and digital-twin risk) | Satellite / LiDAR vegetation and clearance risk | Not opened in this pass — no claim is made about them | **[L]** |

**What the benchmarks leave open.** Forecast and risk tools look forward; the filers' own tables look back
over closed windows, one filer at a time, in PDFs; the regulator's map stops at the event. Nobody we read
publishes the **filed, cross-filer, season-to-date circuit ledger** against the published three-per-year
definition.

### 1.4 Honest scope

Read-only and beside the record. It is **never** a CPUC filing (not a PSPS post-event, pre-season or
post-season report), **never** an Energy Safety WMP, WMP Update, Table 4-3 or risk-model output of record,
**never** the utility's GIS, customer or Medical Baseline record, and **never** a CPUC or CAL FIRE map of
record. Workflow state (the watch-list, the proposed next-season priority mark, notes) is local and
propose-only, labelled "local — not shared". The export is a **draft** in a filed shape: "Draft for the
pre-season report Table 15 / WMP Table 4-3" (circuit, times de-energized, MBL, AFN where filed, customers),
and the per-event circuit table — "DRAFT — not a filing". No hydraulic model, no SCADA, no ADMS function, no
switching, no live feed, no wind or weather.

- **Counts are filed counts.** Customers and MBL come only from the filed circuit tables. Per circuit the app
  shows the largest filed count across its events, and any sum across events is labelled
  **"customer-events"** (SR-7) — 13,190 summed rows against 12,068 unique customers in one filed event
  **[V]**.
- **Tier is as filed.** The filed HFTD text has 20+ forms ("Partially Outside HFTD, Tier 2", "Tier 3, Tier 2,
  BL322" …) **[V]**; it is shown as filed, and the Tier 2 / Tier 3 filter matches the text, never a
  re-derived tier.
- **Geometry.** Event footprints are the filed `.gdb` polygons (pre-extracted; the filer's file host is
  CORS-locked to its own site and intermittent to scripts **[V]**). A circuit with no filed geometry is
  located by county and labelled "located by county only". **Ruled 2026-10-26:** for circuits the filer
  itself publishes as lines in its WMP web map, the app draws that published line, labelled with its
  publisher and vintage (2025-03-04), and never extends it to other circuits or filers.
- **The window.** The filed season here is 2026-05-17 to 2026-10-02 (12 de-energized events from 4 filers,
  as listed by the CPUC on 2026-10-25). An event filed later, or a filer that files nothing, is a designed
  state, never a zero.

### 1.5 The new number — what the app says that the benchmarks cannot

*"In the 2026 filed record, **13 circuits meet Energy Safety's definition of frequently de-energized** (three
or more PSPS events this calendar year) — up to **3,509 customers, 179 Medical Baseline** on them — and **17
more are one event away**. **Seven of the thirteen sit in Glenn, Colusa and Tehama counties**, and at least six of those seven were
already on the frequently de-energized list in the WMP filed last December (2019-2024), with planned measures."*

Provisional counts from the pre-extracted filings (U.05 recount, 2026-10-26; 120 de-energized circuit keys,
12 events; max customers per circuit, never summed):

| Band (filed events in 2026) | Circuits | Customers (max per circuit) | MBL | of which filed tier text contains "Tier 3" |
|---|---|---|---|---|
| ≥ 3 — meets the definition | 13 | 3,509 | 179 | 3 circuits · 333 · 2 |
| ≥ 2 — more than once (incl. the 13) | 30 | 4,991 | 219 | 11 circuits · 801 · 13 |
| ≥ 4 | 3 | 261 | 0 | 2 circuits · 249 · 0 |

The demo place: Glenn / Colusa / Tehama — CORNING 1101 (807 customers, 84 MBL), CORNING 1102, ELK CREEK 1101
(822, 53), GLENN 1101, LOGAN CREEK 2102, MAXWELL 1102, MAXWELL 1105 — each in the 05-17, 06-10 and 09-12
events. Five of them appear in the filer's public frequency layer with 10-12 events in 2019-2024 **[V]**
(`CIRCUITID` 103331101 → 11, 103331102 → 12, 102781101 → 10, 102601101 → 11, 103142102 → 10), and
MAXWELL 1105 (and MADISON 2101, Yolo) appear in WMP Table 4-3 **[V]**; MAXWELL 1102 was not found in
this pass (Step 3b re-checks). That is the "aha": the record shows the
mitigation list, and the season since, side by side. Butte County, the brief's first idea, has **no** 2026
repeat (one event) and is not the demo place.

The circuit-key and tier-text rule is fixed in §2.6 and its literal result is printed in §4.2: 13 · 3,509 ·
179 and 11 Tier-3 circuits among ≥ 2 hold (an earlier "9" used a substring test that misses one filer's
`Tier-3` spelling and mis-keyed segment rows). All 13 circuits that meet the definition have a filed
footprint in every one of their events (§4.3).

### 1.6 What is reused

No old recipe or app exists for this pick (the old project folder is empty). Reused: the published brief
(reworded per the allocation ruling), the sector's probe log and the pre-extracted 2026 filings.

## 1.1 Sibling collisions (standalone prose)

The live network operations map in this category owns the present-tense picture: the strip of live posture
numbers, the territory stress rail that ranks wind against fire threat against dependents, the
inside-the-area-right-now lens with its sketched what-if, the per-feed freshness chips and the draft partner
brief. This app has none of them, binds no live feed at all, and shows no wind or weather layer; its clock is
the season of filings, and its only time control steps filed events.

An emergency defensible-space app counts structures by hazard class and inspection coverage, recounting on
every pan. This app counts circuits and filed shutoffs, its ledger answers the time window rather than the
map extent, and it never counts structures.

An emergency impact analyzer draws or buffers a zone and accumulates what falls inside it into a tray. This
app never draws or buffers a zone; every footprint is one a filer submitted.

An emergency alert console steps a time bar through an alert's lifecycle and drafts public messages. This
app's bar steps filed de-energization events, and it drafts no message to anyone — its only drafts are
tables in a filing's shape, marked as drafts.

Financial-services peril apps score wildfire per address, asset or portfolio, with return periods and
scenarios. This app never grades an asset and never computes a risk score; the only risk words it shows are
the regulator's published tiers. A utility's own risk-model output appears only if the customer imports it,
held in the browser.

**Write question.** The question is answered entirely read-only: the ledger comes from filed tables, and the
only state is the local watch-list and proposal, exported as a draft. No shared write is needed.

**Market.** US-California — the definitions, the reporting decisions and the filings are Californian. The
market is where the data is verifiable, not necessarily where the buyer is. English only.

**Verdict (3a), with the rulings of 2026-10-26.** The pick holds and is sharpened. **(1)** The headline uses
Energy Safety's published threshold — **≥ 3 events per calendar year** = "meets the definition", exactly 2 =
"one event away". **(2)** The largest filer's **published** frequently de-energized circuit lines (197
distribution + 44 transmission, cumulative 2019-2024 count) are drawn, labelled with publisher and vintage,
for that filer only; every other circuit keeps its filed footprint or "located by county only". **(3)** The
same web map's risk-model segments are **not** shown: a utility's risk output appears only if the customer
imports it. The export gains a second filed shape (pre-season Table 15 / WMP Table 4-3).

---

## 2. UI design spec

`Template: time-player` — Time Player (map + a dominant bottom time bar + a linked series card). Family:
**time / narrative**. Light desk theme by default (a compliance desk on a Monday morning, not a control room).

**The signature loop.** Step or play the **season bar** over the filed PSPS events → each event's filed
footprints (or its circuits, located by county) accumulate on the map under the published HFTD tiers →
the floating **ledger card** recomputes, from filed rows only, how many circuits **meet the definition**
(≥ 3 events this calendar year) and how many are **one event away** (exactly 2), with the largest filed
customer and Medical Baseline count per circuit, by filed tier → select a circuit → the **series card**
shows its filed events in 2026 beside the filer's published 2019-2024 count where one exists → mark it for
next season (local) → **Draft** exports the window in two filed shapes.

**The three demo moments this must make possible.** (1) *Orient* — the map opens on Glenn / Colusa /
Tehama under HFTD Tier 2/3, the territories and the 12 filed event ticks, every legend entry with
publisher and vintage. (2) *The number* — play the season; at the 2026-09-12 tick the ledger reads
**11 · up to 3,120 · 169 MBL** meeting the definition and **12 · 1,513 · 49** one event away; from the
2026-09-25 tick on it lands **"13 circuits meet the definition · up to 3,509 customers · 179 MBL · 17 one
event away"** (BIRCHIM and TRUMP complete with the 09-25 event — corrected U.10, measured in the build),
seven of the thirteen in the three demo counties; select CORNING 1101 → three 2026 events beside its published 11
prior events. (3) *The export* — "Draft for the pre-season report Table 15 / WMP Table 4-3" and
"Draft for the post-season report / WMP Update", watermarked.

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

**The sector rules, as this app binds them.**

| Rule | The rule here | On screen | In every export |
|---|---|---|---|
| **Liveness (does not bind)** | **No live feed.** Every lane is static and dated; the app polls nothing. A live PSPS status layer exists (a county Yes/No layer rewritten about every 15 min) and is **refused** — the present tense belongs to the live operations map | The header says *"Filed record — not live"*; ticks say *"listed by the CPUC as of 2026-10-25"* (the filed rows carry no filing date — corrected U.10) | "Filed record as of <newest filing date>; fetched <time>" |
| **Empty is a state** | (a) The two statewide PSPS "outage area" layers (one frozen at a 2021 row, one token-gated) are **never rendered as active** — they appear only in the Layer information list as cited absences. (b) An event with no filed geometry renders *"No filed de-energization geometry for this event — circuits located by county"*. (c) A view with no filed event renders *"No PSPS de-energization filed in this area this season (filings listed by the CPUC to <date>)"*. (d) A filer that filed nothing this season is listed *"no 2026 post-event report listed"*, never as zero | Designed states in the ledger and on the map (§2.6) | The same sentences in the PDF; absent filers listed in the CSV notes row |
| **Not of record** | *"Not a CPUC filing (PSPS post-event or post-season report), not an Energy Safety WMP or risk-model output, not the utility's GIS, customer or Medical Baseline record, not a CPUC or CAL FIRE map of record."* | Persistent notice bar, never dismissible | Header row of the CSVs, footer of every PDF page |
| **Drafts in the record's shape** | Two drafts: **"Draft for the post-season report / WMP Update"** (per event × circuit, the filed circuit-table columns) and **"Draft for the pre-season report Table 15 / WMP Table 4-3"** (per circuit, the table's columns) + GeoJSON of the window's filed footprints + PDF | The Draft menu names both shapes | Watermark **"DRAFT — not a filing"** on every PDF page; first CSV row says it |
| **Standards named, not claimed** | HFTD tiers and FHSZ classes shown as published, with publisher and vintage. D.17-12-024, GO 95, D.19-05-042, D.21-06-034, the Energy Safety WMP regime: named; conformance claimed only to what §4 probed. **No computed tier or risk field.** The filer's risk-model segments are **not** shown (import only) | Tier chips read *"tier as filed"*; legend entries carry publisher + date | A "Standards" note: the definition quoted with its source, the window used |
| **Co-location is not dependency** | Customer and MBL counts come **only from filed rows**, never from polygon containment. Per circuit: the **largest** filed count across its events. A sum across events is **"customer-events"**. An imported asset inside a footprint is *"inside the filed de-energization area"* | The ledger says *"up to 3,509 customers (largest filed count per circuit)"*; the event total says *"customer-events"* when summed | Column headings `customers_max_filed`, `customer_events_sum`; the method line |

**Sibling devices this app must not carry.** The live network operations map in this category owns the
strip of live posture numbers, the territory stress rail that ranks wind against fire threat against
dependents, the inside-the-area-right-now lens with its sketched what-if, the per-feed freshness chips and
the draft partner brief: none appears here, and neither does any wind, weather or Red Flag layer. An
emergency defensible-space app owns a stat strip that recomputes structures on every pan: this ledger
answers the time window, never the map extent, and counts no structures. An emergency impact analyzer owns
drawing or buffering a zone into a tray: nothing is drawn or buffered here; every footprint is one a filer
submitted. An emergency alert console owns a time bar over an alert's lifecycle and a message-drafting
drawer: this bar steps filed shutoff events and drafts no message to anyone. Financial-services peril apps
own per-asset wildfire scores, return-period steppers and scenario panes: this app never grades an asset.

### 2.1 The skeleton

**Desktop (≥ 1280 px).** The map is full-bleed between the header and the season bar; the season bar docks
**below** the map's bottom edge (never over it), so the standard cluster top-right is never covered. The
ledger card floats top-left; the series card floats bottom-left above the season bar; the Layers/Basemap
drawer opens beside the cluster, one at a time.

```
┌ HEADER: Wildfire Risk & PSPS Exposure · filer ▾ (all 4 that filed) · year 2026 · tier chips [T3][T2][outside/partly][no tier text] · [Draft ▾] · ◐ ┐
├ NOTICE (persistent): Not a CPUC filing (PSPS post-event or post-season report), not an Energy Safety WMP or risk-model output, not the     ┤
│ utility's GIS, customer or Medical Baseline record, not a CPUC or CAL FIRE map of record. Filed record — not live. Watch-list: local — not shared │
├─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┤
│ ┌ LEDGER CARD (floating, resizable) ───────────┐                                           ┌ map-controls cluster ┐ │
│ │ Filed PSPS record · 1 Jan → 12 Sep 2026       │                                           │ + − ⌂ │ ☰ ▦ ◧ ⛶     │ │
│ │ MEETS THE DEFINITION (≥ 3 events)   13 circ.  │      MAP (full-bleed)                     └──────────────────────┘ │
│ │   up to 3,509 customers · 179 MBL             │      HFTD Tier 2 / Tier 3 (CPUC, as published)                    │
│ │ ONE EVENT AWAY (exactly 2)          17 circ.  │      filed de-energized footprints (this window)                  │
│ │   up to 1,482 customers · 40 MBL              │      counties "located by county only" (hatched)                  │
│ │ by tier as filed: T3 3 · T2 9 · none 1 ▸      │      filer's published frequent-circuit lines (2019-24)           │
│ │ ── circuits (13 of 13) ───────────────────── │      territories · FHSZ (z ≥ 9) · fire perimeters (off)           │
│ │ ★ CORNING 1101  3 ev · 807 · 84 MBL · T2 ✎   │                                                                     │
│ │   ELK CREEK 1101 3 ev · 822 · 53 MBL · T2    │                                                                     │
│ │   …  +11 more ▾                               │                                                                     │
│ │ local — not shared · definition: Energy Safety│                                                                     │
│ └───────────────────────────────────────────────┘                                                                     │
│ ┌ SERIES CARD (circuit) ─────────────────────────────────┐                               ┌ LEGEND ────────────┐       │
│ │ CORNING 1101 · Tehama · filed tier "Partially Outside  │                               │ publisher · vintage │       │
│ │ HFTD, Tier 2" · ● 05-17 ● 06-10 ○ 07-15 ● 09-12 ○ …    │                               └────────────────────┘       │
│ │ filer's published 2019-2024 count: 11 (as of 2025-03-04)│                                                            │
│ │ [☆ watch] [mark for next season] [note]  local — not shared                                                         │
│ └─────────────────────────────────────────────────────────┘                                                           │
├ SEASON BAR (dominant, 112 px): ▸ play · ⏮ ⏭ step · window [1 Jan ━━━━━━━━━━━━━●━━━━] 12 Sep ·                          ┤
│ ticks: 05-17 · 06-10 · 06-26 ×2 · 07-15 ×2 · 07-22 · 07-26 · 08-25 · 09-12 · 09-25 · 10-02 (filer · customers · filed)  │
└ STATUS (transient only) ───────────────────────────────────────────────────────────────────────────────────────────────┘
```

**Phone (≤ 640 px).** Header wraps to two rows (filer ▾ and Draft stay); the notice wraps and is never
hidden; the map takes 55 vh; the season bar stays docked below it at full width with step buttons ≥ 44 px;
the ledger and series cards become one bottom sheet with two tabs ("Ledger", "Circuit"); the cluster stays
top-right inside the map.

### 2.2 The `AppLayout` sketch (for the record — the build ships the house vanilla pattern, §5)

The registry has no `time-slider` key and `date-filter` is a calendar picker with no play or window handles
(a known library gap). The vanilla build implements the season bar app-locally; the sketch names it as a
placeholder with its fallback.

```jsonc
{
  "version": "1",
  "theme": { "$ref": "§2.3 ThemeSpec" },
  "pages": [{
    "id": "season", "type": "fixed",
    "header": { "kind": "flow-row", "children": [
      { "kind": "widget", "widget": { "id": "title", "type": "text", "props": { "as": "h1", "content": "Wildfire Risk & PSPS Exposure" } } },
      { "kind": "widget", "widget": { "id": "filer", "type": "filter", "props": { "field": "utility", "label": "Filer", "multiple": true } } },
      { "kind": "widget", "widget": { "id": "tiers", "type": "filter", "props": { "label": "Tier as filed", "options": ["Tier 3", "Tier 2", "Outside / partly outside", "No tier text"], "multiple": true } } },
      { "kind": "widget", "widget": { "id": "draft", "type": "button", "props": { "label": "Draft ▾", "variant": "primary" } } },
      { "kind": "widget", "widget": { "id": "theme", "type": "theme-switch", "props": { "initial": "light" } } },
      { "kind": "widget", "widget": { "id": "notice", "type": "text", "props": { "as": "p", "content": "Not a CPUC filing (PSPS post-event or post-season report), not an Energy Safety WMP or risk-model output, not the utility's GIS, customer or Medical Baseline record, not a CPUC or CAL FIRE map of record. Filed record — not live. Watch-list: local — not shared." } } } ] },
    "root": { "kind": "column", "mode": "fixed", "style": { "height": "100%" }, "children": [
      { "kind": "section", "mode": "fixed", "style": { "flex": "1" }, "children": [
        { "kind": "widget", "widget": { "id": "map", "type": "map", "props": {
            "config": { "$ref": "layers.json" },
            "mapControls": { "basemap": { "initial": "vt-gray",
                                          "recommendedExtras": ["usgs-topo", "opentopomap", "usgs-imagery"],
                                          "theme": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" } } } } } },
        { "kind": "panel", "dock": "left", "floating": true, "width": 360, "minWidth": 300, "maxWidth": 560, "title": "Filed PSPS record", "children": [
          { "kind": "widget", "widget": { "id": "k-meets", "type": "kpi", "props": { "label": "Meet the definition (≥ 3 events)" } } },
          { "kind": "widget", "widget": { "id": "k-away",  "type": "kpi", "props": { "label": "One event away (exactly 2)" } } },
          { "kind": "widget", "widget": { "id": "ledger", "type": "table", "dataSource": { "sourceId": "circuit-ledger" },
              "props": { "columns": ["circuit", "counties", "events_in_year", "customers_max_filed", "mbl_max_filed", "tier_as_filed"], "oidField": "circuit_key" } } },
          { "kind": "widget", "widget": { "id": "local-tag", "type": "text", "props": { "content": "local — not shared" } } } ] },
        { "kind": "card", "style": { "position": "absolute", "left": "12px", "bottom": "12px", "width": "420px" }, "children": [
          { "kind": "widget", "widget": { "id": "series", "type": "chart", "props": { "charts": [
            { "id": "events", "kind": "bar", "title": "Filed events, 2026", "data": [] } ] } } } ] },   // data: computed per selected circuit (§2.6)
        { "kind": "widget", "widget": { "id": "legend", "type": "legend", "props": { "title": "Publisher · vintage" } } } ] },
      { "kind": "widget", "widget": { "id": "season-bar", "type": "placeholder",
          "props": { "label": "season-bar (§2.8 — fallback: date-filter, loses play and window handles)" } } } ] }
  }],
  "connections": [ "§2.5 — the table is the contract" ]
}
```

### 2.3 Theme — `ThemeSpec` and measured contrast

**Character.** A filing desk: warm paper, ember accent, tabular numerals; the two band colours are the only
loud things on screen.

```jsonc
"theme": {
  "mode": "light",
  "colors": { "primary": "#9a3b0c", "secondary": "#595349", "success": "#3d5a80", "info": "#3d5a80",
              "warning": "#8a5600", "danger": "#b3261e", "light": "#f4f1ec", "dark": "#12100e" },
  "fonts": { "scale": "comfortable" },
  "variables": { "--strata-radius-md": "6px", "--strata-motion-base": "220ms" },
  "basemap": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" }
}
```

House tokens (`:root` / `[data-theme=dark]`). Every state is **text plus colour**, never colour alone
("meets the definition", "one event away", "tier as filed: Tier 3"). **Measured** 2026-10-26 (WCAG 2.x
relative luminance, text on the opaque panel and on the app background):

| Token | Role | Light | on panel `#ffffff` | on bg `#f4f1ec` | Dark | on panel `#1c1916` | on bg `#12100e` |
|---|---|---|---|---|---|---|---|
| `--fg` | text | `#1d1b18` | 17.18 | 15.25 | `#f1ece4` | 14.88 | 16.14 |
| `--muted` | secondary, "local — not shared" | `#595349` | 7.61 | 6.76 | `#b5ab9c` | 7.72 | 8.38 |
| `--accent` | primary, the window | `#9a3b0c` | 6.99 | 6.20 | `#ff9a5c` | 8.36 | 9.07 |
| `--meets` | ≥ 3 events | `#b3261e` | 6.54 | 5.80 | `#ff7a6b` | 6.87 | 7.46 |
| `--away` | exactly 2 | `#8a5600` | 6.16 | 5.46 | `#f2b53c` | 9.54 | 10.35 |
| `--tier3` | chip "Tier 3 (as filed)" | `#8e1f5a` | 8.42 | 7.47 | `#f08bc0` | 7.63 | 8.28 |
| `--tier2` | chip "Tier 2 (as filed)" | `#7a4a00` | 7.48 | 6.64 | `#e8b45a` | 9.26 | 10.04 |
| `--local` | watch / mark (local) | `#3d5a80` | 7.06 | 6.27 | `#8fb4e8` | 8.22 | 8.92 |
| `--draft` | Draft menu, watermark tag | `#6b3fa0` | 7.38 | 6.55 | `#c9a7ff` | 8.71 | 9.45 |
| notice | `--fg` on `--notice-bg` | `#1d1b18` on `#fff3dc` | 15.63 | | `#f1ece4` on `#2a231b` | 13.18 | |

**Worst case 5.46:1** (light `--away` on the background); every pair clears 4.5:1 in both modes. The build
re-measures in the browser by painting each pair into a 1×1 canvas and fails below 4.5:1.

**Data colours (identical in both themes; halos change).** HFTD Tier 3 fill `#c2255c` alpha 40/255,
outline 1 px; Tier 2 fill `#f08c00` alpha 40, outline 1 px. FHSZ (z ≥ 9, off by default): Very High
`#e03131` alpha 30 · High `#f76707` alpha 30 · Moderate `#fab005` alpha 30; LRA `NonWildland` not drawn.
Filed footprints in the window: fill `#7048e8` alpha 56, outline 1.5 px; a footprint of a circuit that
**meets the definition** gets a 2.5 px `#b3261e` outline, **one away** `#8a5600`. Counties "located by
county only": hatch pattern `#595349` alpha 60. Filer's published frequent-circuit lines: 1.5 px dashed
`#3d5a80` (distribution) and 2.5 px dashed `#3d5a80` (transmission), labelled at z ≥ 10 with
`CountPSPSevent` "11 (2019-24)". Territories: outline `#868e96` 1 px, no fill. Fire perimeters (off by
default): outline `#a0522d` 0.8 px, fill alpha 20. Selected circuit: `flash` ring + 3 px `--accent`
outline. Halos `#ffffff` light / `#12100e` dark. Both grounds are checked by screenshot (§6).

### 2.4 Map controls — **mandatory** (one map)

The app has **exactly one map**; it carries the standard controls.

```jsonc
"mapControls": {
  "basemap": {
    "initial": "vt-gray",
    "recommendedExtras": ["usgs-topo", "opentopomap", "usgs-imagery"],
    "theme": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" }
  }
  // tools: none · scale: false (the default — omitted)
}
```

| Requirement | This app |
|---|---|
| Package | `@strata/map-controls` **1.0.4** (current on 2026-10-26), **vendored** into `app/map-controls/` with `strata/packages/map-controls/scripts/vendor.mjs`; `check-drift.mjs` prints **OK**; never edited — an app-level CSS override is the only customisation |
| Cluster | Top-right inside the map: **zoom in · zoom out · home \| layers · basemap · legend · full screen** — never reordered, hidden or removed. The season bar docks below the map; the ledger card floats top-left and the series card bottom-left; none overlaps the cluster or its drawer (asserted in §6) |
| Basemap catalog | The **full keyless catalog** through the gallery — *Follow the theme* · *Recommended* · *More basemaps* (OpenStreetMap · Esri · USGS · CARTO, licence-tagged). **Never trimmed or replaced** |
| `recommendedExtras` (3) | `usgs-topo` and `opentopomap` — terrain, because PSPS footprints follow ridges and canyons; `usgs-imagery` — to see the forested terrain a footprint covers. All keyless; USGS public domain; OpenTopoMap `commercial-ok` with credit |
| Theme pair | **`vt-gray` / `vt-gray-dark`** — the content is low-alpha tier shading and outlined footprints, which a colourful ground drowns; chosen against `osm` by screenshot in §6. The authored basemap wins on mount; light ↔ dark swaps the pair; an explicit pick outranks the theme |
| OpenFreeMap | **Never.** No request to it may appear in the network log (§6) |
| Tools | **None.** Nothing is searched (the scope is the filer and the window), located, measured, drawn (drawing a zone is a sibling's device) or printed from the map (the Draft PDF is the print product) |
| Scale bar | **Off.** No distance is read from this map |
| Drawer | Resizable (260–520 px), arrow-key operable |
| Esc | `if (controls.escape()) return;` first (popup → drawer), then the app's steps: close the series card → clear the circuit selection → clear tier chips → stop playback. Esc never clears the watch-list |
| Layers | One `LayerDescriptor` per layer, top first, each with `about` (what · publisher · vintage · coverage), `services` (URL for *Technical details*), legend HTML and `zoomTo()`. The two statewide PSPS layers appear as **cited absences** (no toggle). `topLayers: ["flash", "selected"]` |
| Labels | `text-font: DEFAULT_TEXT_FONT`; no app `setGlyphs` |
| Map | `preserveDrawingBuffer: true` (the PDF embeds a snapshot); `transformRequest: basemapTransformRequest(catalog)` |
| Conformance | `drive.mjs` runs `runMapControlsConformance({ tools: {}, expect: { minLayers: 6, scale: false } })` |

### 2.5 Connections — the wiring contract (floor 3; this app wires 11)

| # | from | trigger | to | action | options | What the reader sees | React path today |
|---|---|---|---|---|---|---|---|
| 1 | `season-bar` | `rangeSelect` | `map` | `filter` | `{ layerId: "footprints" }` — `where` = `deenergized_ts BETWEEN a AND b` | Footprints outside the window disappear; county hatches follow | no registry key — app-local; `TimeSlider` builds the same predicate |
| 2 | `season-bar` | `rangeSelect` | `ledger` | recompute (app-local) | `{ yearStart: "2026-01-01", end: b }` | The bands recompute on **1 Jan → window end** (the definition is per calendar year); the card title shows both dates | app-local |
| 3 | `season-bar` | `rangeSelect` | — | `setUrlParam` | `{ key: "end" }` | `?end=2026-09-12` round-trips | dispatcher ships |
| 4 | `map` | `featureSelect` | `series` | load circuit series (app-local) | footprint or published line → `circuit_key` (crosswalk §3) | The series card opens on that circuit | the map is a bus sink; app-local |
| 5 | `map` | `featureSelect` | `map` | `flash` | `{ layerId: "footprints" }` | Flash ring on every footprint of that circuit in the window | dispatcher ships |
| 6 | `ledger` | `rowSelect` | `map` | `zoomTo` | `{ layerId: "footprints" }` — all of that circuit's footprints | The map frames the circuit's footprints (or its county, hatched, if none) | `AttributeTablePanel` emits `source:"table"` |
| 7 | `ledger` | `rowSelect` | `series` | load circuit series (app-local) | `{ circuit_key }` | as 4 | app-local |
| 8 | `tiers` | `filterChange` | `ledger`, `map` | `filter` | regex on `hftd_as_filed` (§2.6) | Chips narrow the ledger and footprints; *"tier as filed"* stays in the title | one `filter` per emitter |
| 9 | `filer` | `filterChange` | `ledger`, `map`, `season-bar` | `filter` | `{ field: "utility" }` | Ticks, footprints and ledger narrow to one filer | as 8 |
| 10 | `draft` | `buttonClick` | — | `export` (app-local) | `{ shape: "post-season" \| "table-15", window }` | CSV + GeoJSON + PDF, watermarked | `export` has no dispatcher; app-local |
| 11 | `theme` | mode change | `map` | basemap follows (built in) | — | `vt-gray` ↔ `vt-gray-dark` | built in (§6c) |

**Keyboard.** `Space` play / pause · `←` / `→` previous / next event tick · `Shift+←/→` move the window
start · `L` `B` `G` `F` the map keys · `Esc` unwinds one step per press (§2.4). **Deep link:**
`?filer=&tiers=&end=&circuit=` round-trips.

### 2.6 The ledger rules, the series card and the designed states

**Rows.** One filed row = one circuit (or circuit segment) per de-energization window in one event, as
filed. **Circuit key** = filer + circuit name, upper-cased, trailing `*` removed (one filer marks
sectionalised circuits with `*`); the segment is kept as a detail, never a key. Events count **once per
circuit** however many rows or segments it has in that event. **The window counts a filed event by the
event's date; the map draws a footprint by its own de-energization time** (T6) — counting rows by their own
time drops the overnight rows of the very event a tick names (one filer's 09-12 rows are de-energized on
09-13/14). Corrected U.10.

**Bands** (on the calendar year to the window end; never on the window start):
- **Meets the definition** — the circuit appears in **≥ 3** distinct filed events. Badge text quotes the
  definition: *"Three or more PSPS events per calendar year per line circuit" — Energy Safety WMP glossary*.
- **One event away** — exactly **2**.
- Circuits with 1 event are listed only under "all de-energized circuits (N)", collapsed.

**Counts.** Per circuit: `customers_max_filed` = the largest filed `customers_total` across its rows;
`mbl_max_filed` likewise (numbers are parsed from strings, thousands separators removed). Band totals sum
the per-circuit maxima and say *"up to"*. Any sum over rows is labelled **customer-events**.

**Tier as filed.** The filed text is shown verbatim. Chip matching (case-insensitive): **Tier 3** =
`/tier[\s-]*3/` anywhere in any of the circuit's rows (one filer writes `Tier-3`); **Tier 2** =
`/tier[\s-]*2/` and not Tier 3; **Outside / partly outside** = the text contains `Outside HFTD` or
`Non-HFTD` (a circuit may match this and a tier); **No tier text** = none of these. Never a re-derived
tier, never a polygon intersection.

**Location.** A circuit's footprints = filed polygons whose `Circuit_Name` list (split on commas, trimmed,
`*` removed, upper-cased) contains the circuit name, from the same filer and event. An event with no filed
geometry ⇒ its circuits are **located by county** (the filed county text, brackets removed, matched to the
county layer's `County`), hatched, with *"located by county only — circuit geometry is the utility's
record"*. The filer's published frequent-circuit lines are drawn as their own layer; a 2026 circuit links to
a published line **only through the crosswalk in §3** (five rows), never by proximity.

**The series card.** Circuit name · filer · counties · tier as filed · one dot per 2026 filed event of that
filer (filled = de-energized in it; open = not) with date, de-energized → restored times, customers, MBL ·
*"filer's published 2019-2024 count: N (as published 2025-03-04)"* when crosswalked, else *"not in the
filer's published frequency layer (or no crosswalk)"* · actions **☆ watch**, **mark for next season**,
**note** — all local, labelled. A **second click on the selected ledger row releases it** (selection,
flash and series card cleared; local marks kept) — app-design §7. Added U.10.

**Designed states.**

| State | Copy |
|---|---|
| No event in the window | *"No PSPS de-energization filed in this window (1 Jan – 14 May 2026). The first filed 2026 event is 17 May."* |
| Filter leaves nothing | *"No filed circuit matches Tier 3 for this filer in 2026."* + "clear filters" |
| Event with no filed geometry | *"No filed de-energization geometry for this event — circuits located by county."* (two events: the 06-26 upstream de-energization of a mountain system, and the 10-02 southern event) |
| Filer with no 2026 report | *"No 2026 post-event report listed by the CPUC (as of 2026-10-25)"* for the northern multi-state filer; *"notified, then cancelled — 0 de-energized (09-12)"* for the lake-area filer |
| Statewide PSPS layers | In Layer information only: *"Statewide PSPS active areas — frozen at a 2021 row; not shown"* · *"Statewide PSPS current areas — token-gated (499); not shown"* |
| Published lines, other filers | *"Only one filer publishes frequently de-energized circuit lines; others: filed footprints only."* |
| Fire perimeters 2026 | *"CAL FIRE perimeters: newest season in the layer is 2025 (data edited 2026-05-21)."* |
| Customer import empty | *"Your circuits, assets or risk file: import yours (GeoJSON / CSV) — held in this browser, never uploaded."* |

### 2.7 Capability sweep

| Capability | Where this design uses it — or why it does not |
|---|---|
| Time bar (app-local `season-bar`; `TimeSlider` semantics, window mode) | **The signature.** Ticks are filed events; play steps tick to tick |
| `map` + `mapControls` | One map; §2.4 |
| `legend` (interactive) | Publisher · vintage per entry; click hides a class |
| `kpi` | The two band numbers |
| `table` | The circuit ledger (sortable by events, customers, MBL) |
| `chart` (bar / dot strip) | The series card |
| `filter` | Filer and tier-as-filed chips |
| `button` + menu | Draft ▾ (two shapes) |
| `theme-switch` | Light / dark; the basemap follows |
| `panel` (resizable, floating) | The ledger card (300–560 px) |
| `text` | Notice bar, designed states, definitions |
| Upload (local import) | Customer's own circuits / assets / risk file — browser only, never uploaded (proprietary lane) |
| Processing (`pointsWithin`) | Only for an imported asset: *"inside the filed de-energization area"* (SR wording) |
| Export / report | CSV ×2 + GeoJSON + PDF (§5.7) |
| `setUrlParam` / deep link | `?filer=&tiers=&end=&circuit=` |
| `views` / `autoPlay` | Not used — one reading; playback is the season bar's |
| `carto` / `query` / `date-filter` | Not used — the bar is the time control; chips are the only filter |
| `gauge` / `sparkline` | Not used — a gauge implies a target; the series card carries the time shape |
| `data-actions` | Not used — the series card holds the circuit's three local actions |
| `share` / `bookmarks` | Not used — the deep link is the share |
| `splash` | Not used — the notice bar carries the caveat |
| `swipe` / `compare` / insets | Not used — one season, one map |
| `measure` · `draw` · `search` · `locate` · `print`, scale bar | Off (§2.4) |
| Routing / isochrones / buffer | Not used — no distance, no zone (a sibling's device) |
| Hexbin / hotspot / weighted overlay / risk score | **Never** — no computed tier or risk (sector rule) |
| Live polling / `StreamDataSource` | **Never** — no live feed by ruling |
| `edit` · `updateRecord` · `@strata/auth-arcgis` | Not used — no write-back documented; the draft is the hand-off |
| Arcade | Not used — every renderer is field-based |
| Ask (AI) | Off in this release |
| **i18n / bilingual** | **Deliberately not used: English-only product decision** |

### 2.8 New-widget blocks — each ships with its fallback

1. **`season-bar`** — a dominant bottom bar: play / pause, step, window handles, one tick per filed event
   (filer · date in America/Los_Angeles · customers · filing date). Props `{ events, window, yearStart }`.
   Emits `rangeSelect { start, end }`. **Fallback:** `date-filter` (loses play and handles) — the vanilla
   build implements the bar app-locally.
2. **`band-ledger`** — the two-band card with the circuit list, `+N more`, and the "local — not shared" tag.
   Props `{ rows, bands: [3, 2], countRule: "max-per-circuit" }`. **Fallback:** two `kpi` + a `table`.

## 3. Data sources

Ten bound layers plus one pre-extracted filed record, all keyless. Every ArcGIS layer answered with CORS for
`Origin: http://localhost:8100` on 2026-10-26 (§4), so `server.mjs` opens no sockets; the filed record is
extracted at build time because the filers' file hosts are CORS-locked and intermittent. "OID" is what each
service declares — never assumed. Every query asks `outSR=4326`.

| # | Role (layer id) | Authority | URL | Fields bound | Vintage | Empty state | Traps |
|---|---|---|---|---|---|---|---|
| D1 | **Filed circuit rows** (`circuit-ledger`, no geometry) — the headline | The electrical corporations' PSPS post-event reports (per-circuit tables; SED template) | Extracted at build time from each event's public tables workbook / PDF table — the file list, per-row citations and the extract are recorded in `.private/data_sources/data_sources_ca.md` § "PSPS 2026 filed record (post-event circuit tables)" | `utility` `event_id` `class` `circuit` `segment` `deenergized` `restored` `counties` `hftd_as_filed` `customers_total` `mbl` `afn_other_than_mbl` `cite` · key `circuit_key` (§2.6) | Each row: its report; season = events 2026-05-17 … 2026-10-02 as listed by the CPUC on 2026-10-25 | per event / filer (§2.6) | T1 T2 T3 T4 T5 |
| D2 | **Filed footprints** (`footprints`) | Same filings — the zipped `.gdb` of de-energized polygons (EPSG:3857) | As D1 (same section) — converted to GeoJSON EPSG:4326, Z dropped, attributes normalised to `event_id` `utility` `circuit_names` `county` `hftd_as_filed` `unit` (`time-place` \| `segment`) `src` | as listed | as D1 | event with no `.gdb` ⇒ located by county | T2 T6 |
| D3 | **CPUC event index** (`events`, ticks + dissolved outline) | CPUC (PSPS Event Map since Oct 2021) | `https://services2.arcgis.com/VofPZYDe2pLxSP5G/arcgis/rest/services/Consolidated_PSPS_Map20221231_gdb/FeatureServer/0` `where DeEnergizationStartDate >= DATE '2026-01-01'` | `EventName` `IOU` `DeEnergizationStartDate` `FullRestorationDate` `CustomerDeEnergized` · OID `OBJECTID` · polygon · sr 3857 | data edit 2026-10-23 | `features: []` ⇒ "no PSPS filed this season" | T3 T7 T8 |
| D4 | **HFTD** (`hftd`) | CPUC (D.17-12-024) | `https://services2.arcgis.com/VofPZYDe2pLxSP5G/arcgis/rest/services/CPUC_High_Fire_Threat_District/FeatureServer/0` | `HFTD` (`Tier 2` \| `Tier 3`) · OID `OBJECTID` · 2 dissolved polygons · **sr 3310** | data 2025-03-10 | — | T9 |
| D5 | **FHSZ SRA 2023** (`fhsz-sra`, z ≥ 9, off) | CAL FIRE | `https://services1.arcgis.com/jUJYIo9tSA7EHvfZ/arcgis/rest/services/FHSZSRA_23_3/FeatureServer/0` | `FHSZ` `FHSZ_Description` `SRA` · OID `OBJECTID` · 18,423 polygons · sr 3857 | data 2025-06-27 | — | T10 |
| D6 | **FHSZ LRA 2025** (`fhsz-lra`, z ≥ 9, off) | CAL FIRE | `https://services1.arcgis.com/jUJYIo9tSA7EHvfZ/arcgis/rest/services/FHSALRA25_v1_All/FeatureServer/0` | as D5 · 9,752 · **sr 3310** | data 2025-09-10 | — | T10 T11 |
| D7 | **Territories** (`territories`) | Cal OES (CEC-derived IOU territories) | `https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/CAInvestorOwnedUtilityServiceTerritories_ExportFeatures/FeatureServer/1` | `Name` · OID `OBJECTID` · 6 | data 2024-08-28 | — | T12 |
| D8 | **Counties** (`counties`) | California Department of Technology | `https://services.gis.ca.gov/arcgis/rest/services/Boundaries/CA_Counties/FeatureServer/0` | `County` `FIPS` · OID `OBJECTID` · 58 · `maxRecordCount 1000` | static | — | T5 |
| D9 | **Published frequent-circuit lines** (`freq-dist`, `freq-tx`) | The largest filer's public WMP web map (§4.3 "Frequently De-energized Circuits") | `https://services2.arcgis.com/mJaJSax0KPHoCNB6/arcgis/rest/services/PSPS_Outages_Electric_Distribution/FeatureServer/0` · `…/PSPS_Outages_Electric_Transmission/FeatureServer/0` | dist `CIRCUITID` (string) `CountPSPSevent` · tx `SAP_FUNC_LOC_NO` `countPSPevent` · OID `OBJECTID` · polylines · **sr 26910** | data 2025-03-04; cumulative 2019-2024 | other filers: designed state | T13 T14 |
| D10 | **Fire perimeters** (`perimeters`, off) | CAL FIRE FRAP | `https://services1.arcgis.com/jUJYIo9tSA7EHvfZ/arcgis/rest/services/California_Historic_Fire_Perimeters/FeatureServer/0` `where YEAR_ >= 2016` | `YEAR_` `FIRE_NAME` `ALARM_DATE` `GIS_ACRES` · OID `OBJECTID` | data 2026-05-21; newest season 2025 | designed state | T15 |
| D11 | **CEC transmission lines** (`cec-tx`, off) — for a transmission-only corporation's own lines | CEC | `https://services3.arcgis.com/bWPjFyq029ChCGur/arcgis/rest/services/Transmission_Line/FeatureServer/2` | `Name` `kV` (string) `Owner` `Status` · OID `OBJECTID` · 6,839 | data 2025-07-10 | — | T16 |
| A1 | **Statewide PSPS active areas** — cited absence | Cal OES | `…/Statewide_PSPS_Active_Outage_Areas_%28Public%29/FeatureServer/0` (1 row, 2021-04-14) | — | frozen | never rendered | T17 |
| A2 | **Statewide PSPS current areas** — cited absence | Cal OES | `…/Statewide_PSPS_Current_Active_Outage_Areas_%28Public%29/FeatureServer/0` (499) | — | gated | never rendered | T17 |

**The crosswalk (2026 circuit name → published `CIRCUITID`)**, read from the same filer's WMP Table 4-3 and
confirmed against D9 on 2026-10-26 (§4.4): CORNING 1101 → `103331101` (11) · CORNING 1102 → `103331102` (12) ·
ELK CREEK 1101 → `102781101` (10) · GLENN 1101 → `102601101` (11) · LOGAN CREEK 2102 → `103142102` (10). No
other 2026 circuit is linked; MAXWELL 1102, MAXWELL 1105 and MADISON 2101 show *"no crosswalk"* (MAXWELL 1105
and MADISON 2101 are in Table 4-3 as text; their IDs were not confirmed in D9 this pass).

**Proprietary lanes (the customer's own).** The customer's circuit and asset geometry and its risk-model
output render **empty with the citation** *"circuit geometry and risk scores are the utility's records —
import yours (local, not shared)"*. A local import fills them in the browser only. **No seeded lane.**

**Not bound, and why.** Cal OES county PSPS status (live; refused — no live lane). The filer's risk-model
segments (import-only by ruling). NWS / NDFD / Red Flag (the live operations map's lanes). A 2020 "PSPS:
Yes" grid with no event, date or filer (no vintage meaning).

## 4. Verify — commands and literal responses

Probed **2026-10-26 10:08Z** (13:08 local) by a Node 22 script with `Origin: http://localhost:8100` and a
browser User-Agent. For each layer: `?f=json` (name, OID, geometry, sr, editingInfo, fields), then
`query?where=1=1&returnCountOnly=true`, then a `query` with the bound `where` and `outFields`,
`returnGeometry=false`. Earlier probes of the same layers on 2026-10-25 09:59Z-10:58Z gave the same counts.

### 4.1 D3 — CPUC event index

```
### event-map  2026-10-26T10:08:21.033Z
https://services2.arcgis.com/VofPZYDe2pLxSP5G/arcgis/rest/services/Consolidated_PSPS_Map20221231_gdb/FeatureServer/0
name "Consolidated_PSPS_Map_12312025" · OID OBJECTID · esriGeometryPolygon · wkid 3857 · maxRecordCount 2000 · ACAO *
editingInfo lastEdit 2026-10-23T19:00:27.300Z dataLastEdit 2026-10-23T19:00:27.300Z
count 73
fields OBJECTID:OID, EventName:String, FirstDateofPOC:Date, IOU:String, DeEnergizationStartDate:Date, FullRestorationDate:Date, De_Energization:String, CustomerDeEnergized:Integer, GlobalID:GlobalID, Shape__Area:Double, Shape__Length:Double
query where DeEnergizationStartDate >= DATE '2026-01-01' →
  {"EventName":"PG&E PSPS Event 05/17/26","IOU":"PGE","DeEnergizationStartDate":1779001200000,"CustomerDeEnergized":4583}
  {"EventName":"PG&E PSPS Event 06/10/26","IOU":"PGE","DeEnergizationStartDate":1781074800000,"CustomerDeEnergized":4256}
  {"EventName":"SCE PSPS Event 06/26/26","IOU":"SCE","DeEnergizationStartDate":1782457200000,"CustomerDeEnergized":750}
  {"EventName":"BVES PSPS Event 06/26/26","IOU":"BVES","DeEnergizationStartDate":1782457200000,"CustomerDeEnergized":25275}
  {"EventName":"PG&E PSPS Event 07/15/26","IOU":"PG&E","DeEnergizationStartDate":1784098800000,"CustomerDeEnergized":5186}
  {"EventName":"SCE PSPS Event 07/15/26","IOU":"SCE","DeEnergizationStartDate":1784098800000,"CustomerDeEnergized":453}
  {"EventName":"SCE PSPS Event 07/22/26","IOU":"SCE","DeEnergizationStartDate":1784703600000,"CustomerDeEnergized":785}
  {"EventName":"SCE PSPS Event 07/26/26","IOU":"SCE","DeEnergizationStartDate":1785135600000,"CustomerDeEnergized":65}
  {"EventName":"PG&E PSPS Event 09/12/26","IOU":"PG&E","DeEnergizationStartDate":1789196400000,"CustomerDeEnergized":12068}
  {"EventName":"SCE PSPS Event 08/25/26","IOU":"SCE","DeEnergizationStartDate":1787641200000,"CustomerDeEnergized":2324}
  {"EventName":"SCE PSPS Event 09/25/26","IOU":"SCE","DeEnergizationStartDate":1790319600000,"CustomerDeEnergized":6483}
  {"EventName":"SDG&E PSPS Event 10/02/26","IOU":"SDG&E","DeEnergizationStartDate":1790924400000,"CustomerDeEnergized":18}
```

**T7** — the `IOU` code drifts within one filer (with and without the ampersand, rows 1-2 vs 5 above); normalise before grouping or joining.
**T8** — the service name says "20221231", the layer name "12312025", and the rows run to 2026-10-02: the
name is not the vintage. `DeEnergizationStartDate` is epoch ms: render in America/Los_Angeles (the 07/26/26
event is stored as 1785135600000 = 2026-07-27T07:00Z). **T3** — one dissolved polygon per **event**: no
circuit, tier or MBL. The 12 rows' `CustomerDeEnergized` equal the filings' unique event totals (D1 events
list, §4.2) — 12 of 12.

### 4.2 D1 — the filed rows and the ledger (the headline number)

The extract (per §3) holds 14 event records and 492 rows. Its first row, literal:

```
{"utility": "PG&E", "event_id": "PG&E 2026-05-17", "class": "Distribution", "circuit": "BRENTWOOD 2105*", "segment": null, "deenergized": "2026-05-17 12:49:00", "all_clear": "2026-05-18 08:38:00", "restored": "2026-05-18 13:51:00", "counties": "CONTRA COSTA", "hftd_as_filed": "Partially Outside HFTD, Tier 2", "customers_total": 84, "customers_residential": 45, "customers_ci": 30, "mbl": 9, "afn_other_than_mbl": 5, "customers_other": 9, "cite": {"url": "https://www.pge.com/assets/pge/docs/outages-and-safety/outage-preparedness-and-support/05-17-2026-psps-post-event-report-tables.xlsx", "sheet": "Appendix B", "excel_row": 6, "header_text_county_column": "Key Communities"}, "sectionalized_asterisk": true, "circuit_key": "PG&E|BRENTWOOD 2105"}
```

The footprint file's columns as filed (DuckDB `DESCRIBE`, abridged to the ones §5.2 normalises):
`src_event_id src_utility src_url src_layer Circuit_Name County HFTD Total_Customers Medical_Baseline_Customers
DeEnergization_Date_and_Time Segment HFTD_Tier Total_Customers_De_Energized
Medical_Baseline_Customers_De_Energized De_energization_Date De_energization_Time geometry GEOMETRY('EPSG:4326')`
— every column is `VARCHAR` except `src_feature_index` and `geometry`.

Recount with the §2.6 rules, 2026-10-26:

```
events 14 {'PG&E 2026-05-17': ('de-energized', 4583), 'PG&E 2026-06-10': ('de-energized', 4256), 'PG&E 2026-07-15': ('de-energized', 5186), 'PG&E 2026-09-12': ('de-energized', 12068), 'SCE 2026-06-26': ('de-energized', '750'), 'SCE 2026-07-15': ('de-energized', '453'), 'SCE 2026-07-22': ('de-energized', '785'), 'SCE 2026-07-26': ('de-energized', '65'), 'SCE 2026-08-25': ('de-energized', '2324'), 'SCE 2026-09-25': ('de-energized', '6483'), 'SDG&E 2026-10-02': ('de-energized', 18), 'BVES 2026-06-26 (SCE-initiated)': ('de-energized (by SCE upstream de-energization of the 33 kV Ute/Doble lines)', 25275), 'Liberty 2026-09-12 (potential PSPS, cancelled)': ('notified, cancelled - 0 de-energized', 0), 'PacifiCorp 2026': ('no 2026 post-event report listed', None)}
rows 492 deenergized-event rows 492
classes Counter({'Distribution': 456, 'D': 24, 'Subtransmission': 7, 'Transmission': 5})
segment rows 291
circuit keys 146
>=3 13 3509 179 | T3 3 333 2
==2 17 1482 40 | T3 8 468 11
>=2 30 4991 219 | T3 11 801 13
>=4 3 261 0 | T3 2 249 0
--- >=3 list
SCE|COJO 4 12 0 ['SANTA BARBARA'] ['Tier 2'] ['2026-07-15', '2026-07-22', '2026-08-25', '2026-09-25']
SCE|CONCEPCION 4 98 0 ['SANTA BARBARA'] ['Tier 2', 'Tier 3, Tier 2'] ['2026-07-15', '2026-07-22', '2026-08-25', '2026-09-25']
SCE|MIST 4 151 0 ['SANTA BARBARA'] ['Tier 2', 'Tier 3', 'Tier 3, Tier 2'] ['2026-07-15', '2026-07-22', '2026-08-25', '2026-09-25']
PG&E|CORNING 1101 3 807 84 ['TEHAMA'] ['Partially Outside HFTD, Tier 2'] ['2026-05-17', '2026-06-10', '2026-09-12']
PG&E|CORNING 1102 3 274 14 ['TEHAMA'] ['Partially Outside HFTD, Tier 2'] ['2026-05-17', '2026-06-10', '2026-09-12']
PG&E|ELK CREEK 1101 3 822 53 ['COLUSA, GLENN'] ['Partially Outside HFTD, Tier 2'] ['2026-05-17', '2026-06-10', '2026-09-12']
PG&E|GLENN 1101 3 147 3 ['GLENN, TEHAMA', 'TEHAMA, GLENN'] ['Partially Outside HFTD, Tier 2'] ['2026-05-17', '2026-06-10', '2026-09-12']
PG&E|LOGAN CREEK 2102 3 501 7 ['COLUSA, GLENN'] ['Partially Outside HFTD, Tier 2'] ['2026-05-17', '2026-06-10', '2026-09-12']
PG&E|MADISON 2101 3 11 0 ['YOLO'] ['Tier 2'] ['2026-05-17', '2026-06-10', '2026-09-12']
PG&E|MAXWELL 1102 3 146 7 ['COLUSA'] ['Outside HFTD'] ['2026-05-17', '2026-06-10', '2026-09-12']
PG&E|MAXWELL 1105 3 151 1 ['COLUSA'] ['Partially Outside HFTD, Tier 2'] ['2026-05-17', '2026-06-10', '2026-09-12']
SCE|BIRCHIM 3 305 8 ['INYO', 'INYO, MONO', 'MONO'] ['Tier 2', 'Tier 2, BL322', 'Tier 2, Non-HFRA'] ['2026-06-26', '2026-08-25', '2026-09-25']
SCE|TRUMP 3 84 2 ['SANTA BARBARA'] ['Tier 3', 'Tier 3, BL322', 'Tier 3, Tier 2, BL322', 'Tier 3, Tier 2, Non-HFRA', 'Tier 3, Tier 2, non-HFRA'] ['2026-07-22', '2026-08-25', '2026-09-25']
distinct hftd forms 19
--- tier band (worst filed text) by event-count band
>=3 13 {'T2': 9, 'no tier in text': 1, 'T3': 3}
==2 17 {'T3': 8, 'no tier in text': 2, 'T2': 7}
==1 116 {'T2': 59, 'no tier in text': 27, 'T3': 30}
unique customers check: rows sum all 160871
hftd forms ['Non-HFTD', 'Outside HFTD', 'Partially Outside HFTD, Tier 2', 'Partially Outside HFTD, Tier 2, Zone 1', 'Partially Outside HFTD, Tier 3', 'Partially Outside HFTD, Tier 3, Tier 2', 'Partially Outside HFTD, Zone 1', 'Tier 2', 'Tier 2, BL322', 'Tier 2, Non-HFRA', 'Tier 2, Tier 3', 'Tier 3', 'Tier 3, BL322', 'Tier 3, Tier 2', 'Tier 3, Tier 2, BL322', 'Tier 3, Tier 2, Non-HFRA', 'Tier 3, Tier 2, non-HFRA', 'Tier-3', 'non-HFRA']
```

**T1** — summing rows counts **customer-events** (160,871 here; one event's 13,190 rows-sum vs 12,068 unique
customers). The ledger uses the per-circuit maximum and says "up to". **T2** — one filer files Time-Place
polygons (several circuits per polygon, `Circuit_Name` a comma list), another circuit-segment polygons
(291 segment rows); key on the circuit, never the segment. **T4** — 19 forms of tier text, including `Tier-3`
(hyphen) and `Outside HFTD` on a circuit that meets the definition (MAXWELL 1102): match by the §2.6 regexes,
show the text verbatim. **T5** — county text varies in case, order and brackets (`[Santa Barbara]`,
`GLENN, TEHAMA` / `TEHAMA, GLENN`); normalise before matching D8's `County` (title case). Customer and MBL
values arrive as strings in some filers' rows: parse, never compare as text. The band figures above are the
§1.5 figures; **any build whose ledger prints other numbers on this extract fails §6**.

### 4.3 D2 — footprint coverage of the 13

```
('PG&E', 'CORNING 1101', 3)   ('PG&E', 'CORNING 1102', 3)   ('PG&E', 'ELK CREEK 1101', 3)   ('PG&E', 'GLENN 1101', 3)
('PG&E', 'LOGAN CREEK 2102', 3)   ('PG&E', 'MADISON 2101', 3)   ('PG&E', 'MAXWELL 1102', 3)   ('PG&E', 'MAXWELL 1105', 3)
('SCE', 'BIRCHIM', 3)   ('SCE', 'COJO', 4)   ('SCE', 'CONCEPCION', 4)   ('SCE', 'MIST', 4)   ('SCE', 'TRUMP', 3)
[('PG&E 2026-05-17', 15, 'PSPS_05172026DeEnergizedAreas'), ('PG&E 2026-06-10', 11, 'PSPS_06102026DeEnergizedAreas'), ('PG&E 2026-07-15', 7, 'PSPS_07152026DeEnergizedAreas'), ('PG&E 2026-09-12', 14, 'PSPS_09122026DeEnergizedAreas'), ('SCE 2026-06-26', 24, 'PSPS_Event_20260626_DeEn_OutageAreas'), ('SCE 2026-07-15', 14, 'PSPS_Event_20260715_DeEn_OutageAreas'), ('SCE 2026-07-22', 22, 'PSPS_Event_20260722_DeEn_OutageAreas'), ('SCE 2026-07-26', 2, 'PSPS_Event_20260726_DeEn_OutageAreas'), ('SCE 2026-08-25', 142, 'PSPS_Event_20260825_DeEn_OutageAreas'), ('SCE 2026-09-25', 87, 'PSPS_Event_20260925_DeEn_OutageAreas')]
```

(Printed one tuple per item, reflowed onto fewer lines; values unchanged. Circuit · distinct events with a
footprint naming it; then features per event — 338 in all.) Every circuit
that meets the definition has a filed footprint in each of its events. The 06-26 mountain-system event
(95 rows) and the 10-02 southern event (1 row) have **no filed geometry in the extract** ⇒ located by county.
**T6** — the two filers' attribute schemas differ (`Circuit_Name`/`HFTD`/`Total_Customers` vs
`Segment`/`HFTD_Tier`/`Total_Customers_De_Energized`; dates split into date and time columns, all strings):
normalise at extraction (§5.2), never in the browser. One event's segment rows carry dates later than the
event's first day (a multi-window event): window filtering uses each row's own de-energization time.

The filer file host, re-probed the same minute:

```
HEAD https://www.pge.com/assets/pge/docs/outages-and-safety/outage-preparedness-and-support/09-12-2026-pge-psps-event.gdb.zip
  → 204 len null type null Last-Modified null ACAO https://myaccount.pge.com
HEAD https://www.pge.com/assets/pge/docs/outages-and-safety/outage-preparedness-and-support/09-12-2026-psps-post-event-report-tables.xlsx
  → 204 len null type null Last-Modified null ACAO https://myaccount.pge.com
HEAD https://www.cpuc.ca.gov/-/media/cpuc-website/divisions/safety-and-enforcement-division/reports/psps-post-event-reports/2026/r1812005-psps-postevent-report-sdge-psps-event-100226.pdf
  → 200 len 1914044 type application/pdf Last-Modified Mon, 19 Oct 2026 16:32:55 GMT ACAO null
```

**T2b** — the largest filer's file host answers **204 No Content** to scripted clients at times (the same
files downloaded on 2026-10-25 11:50 local) and its CORS allows only the filer's own account site; the
CPUC copy answers 200 with no CORS. A browser can never fetch either ⇒ build-time extraction only.

### 4.4 D9 — the filer's published frequent-circuit lines (+ the crosswalk)

```
### freq-dist  2026-10-26T10:08:33.581Z
https://services2.arcgis.com/mJaJSax0KPHoCNB6/arcgis/rest/services/PSPS_Outages_Electric_Distribution/FeatureServer/0
name "PSPS Outages Electric Distribution" · OID OBJECTID · esriGeometryPolyline · wkid 26910 · maxRecordCount 2000 · ACAO *
editingInfo lastEdit 2025-03-04T20:30:34.669Z dataLastEdit 2025-03-04T20:28:27.920Z
count 197
fields OBJECTID:OID, CIRCUITID:String, CountPSPSevent:Double, Shape__Length:Double
query where CIRCUITID IN ('103331101','103331102','102781101','102601101','103142102') →
  {"CIRCUITID":"103142102","CountPSPSevent":10}
  {"CIRCUITID":"102781101","CountPSPSevent":10}
  {"CIRCUITID":"103331102","CountPSPSevent":12}
  {"CIRCUITID":"103331101","CountPSPSevent":11}
  {"CIRCUITID":"102601101","CountPSPSevent":11}

### freq-tx  2026-10-26T10:08:34.772Z
https://services2.arcgis.com/mJaJSax0KPHoCNB6/arcgis/rest/services/PSPS_Outages_Electric_Transmission/FeatureServer/0
name "PSPS Outages Electric Transmission" · OID OBJECTID · esriGeometryPolyline · wkid 26910 · maxRecordCount 2000 · ACAO *
editingInfo lastEdit 2025-03-04T20:32:29.439Z dataLastEdit 2025-03-04T20:30:34.994Z
count 44
fields OBJECTID:OID, SAP_FUNC_LOC_NO:String, countPSPevent:SmallInteger, Shape__Length:Double
query where 1=1 →
  {"OBJECTID":1,"SAP_FUNC_LOC_NO":"ETL.6220","countPSPevent":4,"Shape__Length":58182.32761365194}
  {"OBJECTID":2,"SAP_FUNC_LOC_NO":"ETL.1180","countPSPevent":5,"Shape__Length":11968.817869748176}
```

**T13** — native **WKID 26910** (UTM 10N): always `outSR=4326`. No circuit name, no year split, no
customers: the count is cumulative 2019-2024 and is labelled so; it never enters the ledger bands. **T14** —
the count field is spelled differently on the two layers (`CountPSPSevent` double vs `countPSPevent` small
integer), and `CIRCUITID` is a 9-character string (some PDF tables print 8 digits): compare as strings,
never as numbers.

### 4.5 D4–D8, D10, D11 — the context layers

```
### hftd  2026-10-26T10:08:22.449Z
https://services2.arcgis.com/VofPZYDe2pLxSP5G/arcgis/rest/services/CPUC_High_Fire_Threat_District/FeatureServer/0
name "CPUC_Fire_Threat_Map_Tiers2_3_V3_08_19_2021r" · OID OBJECTID · esriGeometryPolygon · wkid 3310 · maxRecordCount 2000 · ACAO *
editingInfo lastEdit 2026-02-23T16:45:48.485Z dataLastEdit 2025-03-10T23:27:40.194Z
count 2
fields OBJECTID:OID, HFTD:String, Shape_Leng:Double, Shape__Area:Double, Shape__Length:Double
query where 1=1 →
  {"HFTD":"Tier 2"}
  {"HFTD":"Tier 3"}

### fhsz-sra  2026-10-26T10:08:23.959Z
https://services1.arcgis.com/jUJYIo9tSA7EHvfZ/arcgis/rest/services/FHSZSRA_23_3/FeatureServer/0
name "FHSZSRA_23_3" · OID OBJECTID · esriGeometryPolygon · wkid 3857 · maxRecordCount 2000 · ACAO *
editingInfo lastEdit 2025-06-27T20:30:45.660Z dataLastEdit 2025-06-27T20:30:45.660Z
count 18423
fields OBJECTID:OID, SRA:String, FHSZ:SmallInteger, FHSZ_Description:String, Shape__Area:Double, Shape__Length:Double
query where 1=1 →
  {"OBJECTID":1,"SRA":"SRA","FHSZ":1,"FHSZ_Description":"Moderate","Shape__Area":2219.03125,"Shape__Length":205.18576618794145}
  {"OBJECTID":2,"SRA":"SRA","FHSZ":1,"FHSZ_Description":"Moderate","Shape__Area":9447.41015625,"Shape__Length":647.5943675729908}

### fhsz-lra  2026-10-26T10:08:24.814Z
https://services1.arcgis.com/jUJYIo9tSA7EHvfZ/arcgis/rest/services/FHSALRA25_v1_All/FeatureServer/0
name "FHSZLRA25_v1_All" · OID OBJECTID · esriGeometryPolygon · wkid 3310 · maxRecordCount 2000 · ACAO *
editingInfo lastEdit 2026-02-02T17:34:07.455Z dataLastEdit 2025-09-10T17:03:35.712Z
count 9752
fields OBJECTID:OID, SRA:String, FHSZ:SmallInteger, FHSZ_Description:String, Shape__Area:Double, Shape__Length:Double
query where 1=1 →
  {"OBJECTID":1,"SRA":"LRA","FHSZ":-3,"FHSZ_Description":"NonWildland","Shape__Area":156847.48316955566,"Shape__Length":2781.7590858411045}
  {"OBJECTID":2,"SRA":"LRA","FHSZ":-3,"FHSZ_Description":"NonWildland","Shape__Area":175893.39637756348,"Shape__Length":2327.0454664856898}

### iou  2026-10-26T10:08:26.582Z
https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/CAInvestorOwnedUtilityServiceTerritories_ExportFeatures/FeatureServer/1
name "CAInvestorOwnedUtilityServiceTerritories_ExportFeatures" · OID OBJECTID · esriGeometryPolygon · wkid 3857 · maxRecordCount 2000 · ACAO *
editingInfo lastEdit 2024-08-28T17:16:43.281Z dataLastEdit 2024-08-28T17:16:43.281Z
count 6
fields OBJECTID:OID, Name:String, GlobalID:GlobalID, Shape__Area:Double, Shape__Length:Double

### counties  2026-10-26T10:08:31.669Z
https://services.gis.ca.gov/arcgis/rest/services/Boundaries/CA_Counties/FeatureServer/0
name "CA_Counties" · OID OBJECTID · esriGeometryPolygon · wkid 3857 · maxRecordCount 1000 · ACAO http://localhost:8100
editingInfo lastEdit undefined dataLastEdit undefined
count 58
fields OBJECTID:OID, AREA_ID:Integer, NM_AREA_ID:Integer, POLYGON_NM:String, NM_LANGCD:String, POLY_NM_TR:String, TRANS_TYPE:String, FEAT_TYPE:String, DETAIL_CTY:String, FEAT_COD:Integer, COVERIND:String, CLAIMED_BY:String, CONTROL_BY:String, STATE_NM:String, County:String, FIPS:String, Population:Double

### frap  2026-10-26T10:08:27.313Z
https://services1.arcgis.com/jUJYIo9tSA7EHvfZ/arcgis/rest/services/California_Historic_Fire_Perimeters/FeatureServer/0
name "California Fire Perimeters (all)" · OID OBJECTID · esriGeometryPolygon · wkid 3857 · maxRecordCount 2000 · ACAO *
editingInfo lastEdit 2026-07-28T00:11:48.856Z dataLastEdit 2026-05-21T17:36:27.029Z
count 23334
query where YEAR_ >= 2016 →
  {"OBJECTID":1,"YEAR_":2025,"STATE":"CA","AGENCY":"USF","UNIT_ID":"LPF","FIRE_NAME":"GIFFORD",…,"GIS_ACRES":131613.5,…}

### cec-tx  2026-10-26T10:08:28.534Z
https://services3.arcgis.com/bWPjFyq029ChCGur/arcgis/rest/services/Transmission_Line/FeatureServer/2
name "TransmissionLine_CEC" · OID OBJECTID · esriGeometryPolyline · wkid 3857 · maxRecordCount 2000 · ACAO *
editingInfo lastEdit 2025-07-10T17:37:53.225Z dataLastEdit 2025-07-10T17:37:53.225Z
count 6839
fields OBJECTID:OID, Name:String, kV:String, kV_Sort:Double, Owner:String, Status:String, Circuit:String, Type:String, Legend:String, Length_Mile:Double, Length_Feet:String, TLine_Name:String, Source:String, Comments:String, Creator:String, Creator_Date:Date, Last_Editor:String, Last_Editor_Date:Date, GlobalID:GlobalID, Shape__Length:Double
```

(The FRAP and territory sample rows are shortened with `…`; every field the app binds is printed.)
**T9** — HFTD is two dissolved polygons in **WKID 3310** (California Albers): request `outSR=4326` and a
`maxAllowableOffset` per zoom; Tier 1 is not in this layer. **T10** — FHSZ is 28,175 polygons across the two
layers, far above `maxRecordCount 2000`: query by the current view envelope at z ≥ 9 only, page with
`resultOffset`, and say *"capped, not complete"* if a page limit is hit. **T11** — the LRA service is
spelled `FHSALRA25_v1_All` while its layer is `FHSZLRA25_v1_All`, and carries a fourth class `-3
NonWildland` that is not drawn. **T12** — the territory layer is 2024-08-28; label it. **T15** — the newest
perimeter season is 2025: no 2026 fire is in it. **T16** — `kV` is a string; sort on `kV_Sort`. The counties
layer echoes the `Origin` rather than `*` and caps at 1,000 rows (58 is fine).

### 4.6 A1 / A2 — the statewide PSPS layers (cited absences)

```
### psps-active  2026-10-26T10:08:36.548Z
https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/Statewide_PSPS_Active_Outage_Areas_%28Public%29/FeatureServer/0
name "Statewide_PSPS_Active_Outage_Areas" · OID OBJECTID · esriGeometryPolygon · wkid 3857 · maxRecordCount 2000 · ACAO *
editingInfo lastEdit 2021-04-14T00:50:14.694Z dataLastEdit 2021-04-14T00:50:14.694Z
count 1
query where 1=1 →
  {"UTILITY":"SCE","OUTAGE_ID":"BIRCHIM","COUNTY":"Inyo","CITY":null,"SF_LOAD_TIMESTAMP":1618365000000,"OBJECTID":1,"SHAPE__Area":9885542.12890625,"SHAPE__Length":14681.253319271353}

### psps-current
https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/Statewide_PSPS_Current_Active_Outage_Areas_%28Public%29/FeatureServer/0
?f=json → 200 error 499 "Token Required" · ACAO *
```

**T17** — "Active" holds one row from 2021-04-14 and would read as a live shutoff; "Current" is token-gated
behind HTTP 200. Neither is ever rendered; both are listed as cited absences.

## 5. Build steps — the house vanilla pattern

Path: **house vanilla** (`strata/docs/guide/building-apps.md` §1) — no React, no bundler, no key. Port
**8100** (the sector's range is 8100-8109; the browser suite's CDP port is **8109**).

### 5.0 Guided wizard — the answers that set the defaults

| Question | Default |
|---|---|
| Filers | all that filed in 2026 (4) |
| Calendar year | 2026 |
| Opening view | Glenn / Colusa / Tehama (`[-122.3, 39.65]`, z 8.4) |
| Opening window | 1 Jan → newest filed event |
| Theme | light |

### 5.1 Prerequisites and vendoring

`cd strata && pnpm install && pnpm -r build`, then
`node strata/packages/map-controls/scripts/vendor.mjs <app>` and
`node strata/packages/map-controls/scripts/check-drift.mjs <app>` → **OK** (both take the app folder; the
script writes `<app>/map-controls/` itself — corrected U.10).

### 5.2 Extract the filed record (build time, once per filing)

`app/build-filed.mjs` (Node, no dependencies beyond a GDB reader you run locally, e.g. DuckDB spatial):
reads the files listed in `data_sources_ca.md` § "PSPS 2026 filed record", writes
`app/data/psps-rows.json` (D1, every row with its `cite`) and `app/data/psps-footprints.geojson` (D2,
EPSG:4326, normalised attributes per T6). It **fails** if a row has no citation, if any event's unique
customer total differs from D3's `CustomerDeEnergized`, or if the §4.2 band figures are not reproduced.
If the filer host answers 204 (T2b), use the extract already recorded in that section — never retype a table.
`build-filed-geo.py` simplifies footprints for display at 0.00003° (~3 m): 21.3 MB as filed → 3.2 MB, 338
valid, none empty; `WR_SIMPLIFY=0` ships the filed vertices. Measured U.08.

### 5.3 Files

```
app/
  index.html          shell: header · notice · map · ledger card · series card · season bar; tokens §2.3
  psps-ledger.mjs     domain, DOM-free: keys, bands, tier regexes, county normalisation, crosswalk, exports
  layers.mjs          ESRI Web Map JSON for D3-D11 (+ drawingInfo per §2.3), Esri→GeoJSON, LayerDescriptors
  server.mjs          static server, port 8100, opens no sockets
  build-filed.mjs     §5.2  (+ build-filed-geo.py, the .gdb → GeoJSON step)
  data/               psps-rows.json · psps-footprints.geojson · crosswalk.json (5 rows, §3)
  map-controls/       vendored
  test-psps.mjs       LIVE suite
  test-render.mjs     OFFLINE suite
  drive.mjs           BROWSER suite (CDP 8109)
  README.md · shots/  (22 PNG + demo-3-draft.pdf)
```

### 5.4 `psps-ledger.mjs` — the domain

`circuitKey(row)` · `eventsPerCircuit(rows, {yearStart, end, filers, tiers})` · `bands(...)` → `{ meets,
away, rest }` each with `{ circuits, customersUpTo, mblUpTo, byTier }` · `tierChips(text)` (§2.6 regexes) ·
`normCounty(text)` · `footprintsFor(key, event)` · `seriesFor(key)` · `crosswalk(key)` ·
`draftPostSeason(window)` and `draftTable15(window)` (§5.7). Every network call through an injectable
`net.fetch`.

### 5.5 `layers.mjs` — the map spec

`operationalLayers` top-first: `selected` · `imported` (the local import lane — GeoJSON / CSV points held in
this browser, never uploaded or saved) · `freq-tx` · `freq-dist` · `footprints` (GeoJSON from D2, filtered
by window) · `county-located` (hatch) · `events` (D3 outline, 2026 only, dashed) · `hftd` · `fhsz-lra` ·
`fhsz-sra` · `perimeters` · `cec-tx` · `territories` · `counties`. Each with `drawingInfo` (genuine ESRI
`simple` / `uniqueValue` renderers per §2.3; no `esriSMSPath`) and a `popupInfo` naming publisher and
vintage. `baseMap`: `vt-gray`. `initialState.viewpoint` per §5.0.
**Measured in the browser (U.09):** query `events`, `freq-dist` and `freq-tx` with `maxAllowableOffset`
(ungeneralised they are 24 MB / 45 MB and first paint took ~25 s; generalised 0.3 MB / 11 MB), and load
`freq-dist` **after first paint**. One retry on a network-level failure (the counties host resets
mid-transfer). `map.on('error')` turns a tile / glyph / sprite failure into a self-clearing note, never
`console.error`. The selected-circuit `flash` is an overlay on the `selected` source, not a restyle of
`footprints`.

### 5.6 The season bar and the ledger card

Ticks from D3 (America/Los_Angeles dates), joined to D1 events by filer + date (T7). Play advances tick
to tick every 1.2 s (`prefers-reduced-motion` ⇒ step only). The window end drives §2.5 rows 1-3; the
ledger recomputes in < 50 ms on 492 rows. The circuit list shows 13 of 13 in "meets", `+N more` beyond 8.

### 5.7 The two drafts

- **"Draft for the post-season report / WMP Update"** — CSV, one row per event × circuit in the window,
  columns: `event_id, utility, circuit, segment, class, counties, hftd_as_filed, deenergized, restored,
  customers_total, mbl, afn_other_than_mbl, source_citation`.
- **"Draft for the pre-season report Table 15 / WMP Table 4-3"** — CSV, one row per circuit in the two
  bands: `circuit_id (published, where crosswalked), circuit_name, distribution_transmission,
  times_deenergized_2026_filed, dates_of_outages, customers_max_filed, mbl_max_filed, afn_max_filed,
  cfi ("not in filed tables"), prior_four_years ("the filer's record — not computed"),
  published_count_2019_2024, proposed_next_season (local mark), notes (local)`.
- Both CSVs open with `# DRAFT — not a filing` and the not-of-record line; + GeoJSON of the window's
  footprints; + **Draft PDF = the browser's print sheet** (no PDF library): map snapshot, both bands with
  every circuit, definition and source, method line, vintages, cited absences; "DRAFT — not a filing" as
  corner tag, diagonal and footer, `position:fixed` so it repeats on every printed page. Corrected U.10.

### 5.8 Local state

Watch-list, next-season marks and notes in `localStorage` (try/catch; the app works without it), keyed by
`circuit_key`, labelled "local — not shared" wherever shown, and exported only through the drafts.

### 5.9 Run

`node app/server.mjs` → `http://localhost:8100/`. `node app/test-psps.mjs` (live) · `node
app/test-render.mjs` (offline) · `node app/server.mjs 8100 &` then `CDP_PORT=8109 node app/drive.mjs 8100` (browser; the runbook's generic
`port+1000` would be 9100, outside the sector range — use 8109).

## 6. Verify the app

**Offline suite (`test-render.mjs`)** — boots the shipped module against a DOM + MapLibre stub on the
extract: the §4.2 figures exactly (13 · 3,509 · 179; 17 · 1,482 · 40; Tier-3 3 and 8); `Tier-3` matched;
MAXWELL 1102 shown "Outside HFTD" yet counted; customer-events label on any sum; county normalisation of
`[Santa Barbara]` and `TEHAMA, GLENN`; the two no-geometry events located by county; the five crosswalk
rows and "no crosswalk" for the other eight; designed states for an empty window and an empty filter;
not-of-record line present in the DOM and in both CSV headers; watermark text in the PDF composer;
OpenFreeMap absent from every URL in the spec.

**Live suite (`test-psps.mjs`)** — for D3-D11 and A1/A2: name, OID, sr and count as in §4 (counts may
grow for D3; D3's 2026 rows must equal D1's de-energized events, 12 of 12); every bound field present;
CORS for `Origin: http://localhost:8100`; A1 still a single 2021 row and A2 still 499 (if either changes,
the test fails loudly so a person re-reads the rule — it is never silently rendered).

**Browser suite (`drive.mjs`, CDP 8109, one at a time in the sector)** — first paint with HFTD + footprints
+ ticks; `runMapControlsConformance({ tools: {}, expect: { minLayers: 6, scale: false } })`; nothing covers
the cluster or its drawer (bounding boxes); drawer resizable by drag and arrow keys; Esc order popup →
drawer → series card → selection → chips → playback; light ↔ dark swaps `vt-gray` ↔ `vt-gray-dark` and the
authored basemap wins on mount; contrast re-measured ≥ 4.5:1 in both modes; no request to OpenFreeMap or to
any live PSPS/weather host in the network log; phone width 390 px without horizontal scroll.

**Demo path (in the browser, screenshots looked at).** (1) Open → Glenn / Colusa / Tehama, HFTD + legend
with publisher and vintage, 12 ticks. (2) Play the season → at 09-12 the ledger reads 11 · up to 3,120 · 169 MBL and 12 one event away; at 09-25
it lands "13 · up to 3,509 · 179 MBL" and "17 one event away" (both asserted in `drive.mjs` B5); click CORNING 1101 → series card shows 05-17, 06-10, 09-12 filled and "published 2019-2024
count: 11 (as of 2025-03-04)"; mark it for next season → "local — not shared". (3) Draft ▾ → both CSVs +
GeoJSON + the print sheet, printed to `shots/demo-3-draft.pdf`; see the watermark, the not-of-record line and
the definition quote.

**Sector checks.** No polling timer exists (grep `setInterval` / `refreshInterval`); the risk-model segment
service URL appears nowhere; no figure without a vintage; every truncated list says `+N more`.

### 6.1 Handback — U.10 (final, 2026-10-26)

> **1,294 assertions green** (342 live + 723 offline + 229 browser, of which map-controls conformance 23/0),
> verified 2026-10-26 15:35. `check-drift` **OK** (`@strata/map-controls` 1.0.4, 40 files). Runs at
> `node app/server.mjs` → `http://localhost:8100/`; browser suite `CDP_PORT=8109 node app/drive.mjs 8100`.

**Gate walk (`app-design.md` §7 + `building-apps.md` §7).** Purpose answered on the first screen (13 · 3,509 ·
179 at 1920 and 1280; on a phone the ledger is below the map, one scroll) · silhouette `time-player` as
`ALLOCATION.md` (ledger top-left, bar below the map, cluster uncovered) · 11 connections, signature loop
end-to-end (B5–B7) · every layer/field from §4 · phone 390 px, no horizontal scroll, Ledger · Circuit tabs ·
ledger card and Layers drawer resize by drag and keys · standard cluster, no tools, gallery ticks `vt-gray`
(screenshot `basemap-gallery.png`) · **a second click on the selected ledger row now releases it — this line
FAILED in the walk and was fixed in U.10** (app + 6 offline + 2 browser assertions) · one accent, light desk
default · keyless, first paint not blocked on tiles · no write paths · opens on its signature (looked at) ·
contrast 17 pairs ≥ 4.5:1 both modes · nothing synthesized, `+N more` everywhere a list is capped.
The legend line ("filters rather than fades, shift-click isolates") is the vendored control's own behaviour,
covered by conformance; the app's legend card is a publisher · vintage list and filters nothing.

**New #1 checks.** The build needed no `.private` file other than `data_sources_ca.md` and the extract it
records (runtime reads only `app/data/`) · silhouette matches · first screen answers the purpose sentence.

**Screenshots looked at (U.10):** first paint, basemap gallery, the 09-25 number, CORNING 1101, the print
sheet, dark, phone ledger.

**Honest limits.** The record is filed, not live; the window ends at the newest CPUC-listed event
(10-02). Customer/MBL per circuit is the largest filed count ("up to"), never a containment result. The
filer's published lines are 2019-2024 cumulative (2025-03-04) and link to 2026 circuits only through five
crosswalk rows. At 1280 × 800 with the series card open the ledger card is cramped (it scrolls). In dark
mode the FHSZ shading reads heavy. A transient basemap-thumbnail request failure shows the self-clearing
network note (seen once in `basemap-gallery.png`).

**Unverified.** Event-time / overnight cadence of the CPUC index (never observed during an event); the
basemap catalog was not re-probed by this sector (C-5); printing on paper (only Chrome's PDF was checked).

## 7. Harvest — gaps into `strata/docs/troubleshooting.md`

- The `time-player` silhouette still has no `time-slider` registry key (known; re-confirm, add this app as
  a second witness).
- **New trap — filed tier text needs a regex, not a substring.** One filer writes `Tier-3`; another files
  `Outside HFTD` on a circuit de-energized three times. Match `/tier[\s-]*3/i`, show the text verbatim.
- **New trap — PSPS filings count customer-events.** Rows are per circuit per window; sum them and you
  overcount (13,190 vs 12,068 unique in one event). Use the per-circuit maximum and say "up to".
- **New trap — filer file hosts answer 204 to scripts and lock CORS to their own site.** Extract at build
  time; never fetch from the browser.
- **New trap — the same publisher spells one count field two ways** (`CountPSPSevent` / `countPSPevent`).

## 8. Sources

| Source | Where it will be recorded after the E1 merge |
|---|---|
| CPUC PSPS Event Map since October 2021 (D3) | `.private/data_sources/data_sources_ca.md` § CPUC PSPS Event Map Since October 2021 |
| PSPS 2026 filed record — post-event circuit tables and de-energized polygons (D1, D2) | `data_sources_ca.md` § PSPS 2026 filed record (post-event circuit tables) |
| CPUC High Fire-Threat District (D4) | `data_sources_ca.md` § CPUC High Fire-Threat District (services2) |
| CAL FIRE FHSZ SRA 2023 / LRA 2025 (D5, D6) · IOU territories (D7) · counties (D8) · FRAP perimeters (D10) · CEC transmission lines (D11) | `data_sources_ca.md` (already recorded, verified 2026-10-21, re-probed here) |
| Filer's published frequently de-energized circuit lines (D9) | `data_sources_ca.md` § WMP web map — frequently de-energized circuit lines |
| Statewide PSPS active / current areas (A1, A2) | `data_sources_ca.md` (status: frozen / gated) |

Standards read (§1.2): Energy Safety 2026-2028 WMP Guidelines (definitions; §4.3, Table 4-3) · D.21-06-034
Appendix A §K-1.b (pre-season Table 15) · D.21-06-034 + D.21-06-014 OP 65/66 (post-season) · Resolution
ESRB-8, D.19-05-042 (post-event) · D.17-12-024 and GO 95 (HFTD) · Public Utilities Code §8386(c).
