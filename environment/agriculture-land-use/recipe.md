# Recipe — Agriculture & Land Use: **The Ledger** (Environment)

> **v2 recipe — §1 (2026-11-15, Step 3a, part EV.17) · §2–§8 (2026-11-15, Step 3b, part EV.18, re-probed live) · corrected as built + §6.1 (2026-11-16, part EV.22).** Market US-California ·
> English only · read-only · house vanilla pattern · port **8152**. **Self-contained:** builds with `strata/`,
> `recipes/`, `WebMaps/`, `.claude/` and `.private/data_sources/data_sources_*.md` only. The previous version
> (v1, 2026-07-27 → 2026-10-14) is frozen in this folder's archive; this file never cites it.

**Template:** `open-design` — "ledger-book": navigation is an account — a from-class × to-class matrix of
measured acres between two comparable official survey vintages, for a county or a critically overdrafted
groundwater subbasin; a cell narrows the map, the balance, the KPIs and the field table to exactly those acres.

*Pick a place and two comparable survey years: read what its farmland became, field by field and class by
class — then load your own fields and see whether they went the same way.*

**Published brief** (category "Environment", as on the website today): "Crop and land-use mapping with
condition tracking over the season" · standard "Land-cover classification". The "condition tracking over the
season" half is not what this app does and is outside its boundary (no sensing, no in-season product, §1.5);
the correction is a proposed website change, not made here.

## 1. Study — the business, the decision, the number only this app gives

### 1.0 The one business question

*For this county or groundwater subbasin, between two survey years whose methods are comparable: how many acres
of each crop class became each other class — and, for the fields in our own book, what did each one become?*

- **Decision it drives:** the **collateral or holding review note** — per field in the book, *no change* ·
  *changed class (named from → to)* · *left active agriculture (idle or urban)*, with the place's ledger as the
  context line ("in this subbasin, x acres of orchard went idle between the two years"). The note goes into the
  annual collateral review, a re-evaluation request, or an acquisition / impairment file.
- **Who makes it:** the **credit officer or appraisal reviewer at a farm lender** (a Farm Credit association or
  an agricultural bank) doing the annual review of a Central Valley book; the same screen serves the **asset
  manager at a farmland investor** (holdings and acquisition diligence). The chief credit officer or the CFO
  signs. **Second user:** a **CEQA consultant** preparing the agriculture section of an initial study, for whom
  the LESA leg is the reason to buy. **Public users kept as second users:** county planners, groundwater
  sustainability agencies, land trusts (v1's buyers).
- **Unit:** the **field** (a DWR crop-mapping polygon, joined across years by its `UniqueID`) and its **from → to
  cell** in the place's ledger. Never a parcel (no open parcel layer carries an owner or an APN in this
  region), never a valuation.
- **Template:** `open-design` "ledger-book" (protected silhouette, kept from v1): comparability ribbon → ledger
  matrix → balance, beside the map; KPI row; cell/field table | class mix; LESA scorecard page.

## 1.1 Sibling collisions — what each neighbour owns, and what that forbids here

The category's **reporting app** walks a sustainability statement one disclosure figure at a time: a slide per
datapoint, a caption card, a four-state breakdown counted over a site register, an evidence chip, a re-perform
list and a per-figure decision (use as-is · with limitation · not reportable). This app has **no slide, no
caption card, no datapoint, no disclosure decision and no site register screened against nature layers**. It
never prints an ESRS or SB 253 figure. Where an agribusiness reporter needs land-use change as evidence, the
reporting app cites it; this app computes it.

The category's **screening app** owns the table of locations against TNFD's five sensitive-location criteria,
the four-state cell per criterion, the "meets at least *k*" filter and the carry-to-Evaluate tick. This app has
**no criterion columns, no four-state nature cell, no ≥ *k* filter and no carry tick**. Its loaded list is a book
of **fields**, and the only thing it says about each is what the field became between two survey years, in crop
classes. Both apps may share the house build pattern (local file stays local, evidence lines, last-good fetch),
never a screen.

Elsewhere, **real-estate apps** are barred from the land-use transition matrix by their own allocation (a
parcel's land-use history, entitlement conversion and use-class change against assessment all stay out of a
matrix there); this app keeps the matrix and, in turn, draws **no parcel, no valuation, no assessment and no
acquisition footprint**. **Energy siting apps** own hosting capacity and where to put solar; this app never
answers *where to build* — farmland that became solar is one to-class among others. A **watershed app** owns
groundwater levels, wells and basin budgets; here the critically overdrafted subbasin is only a **place to
narrow the ledger to**, with no water figure of its own. A **financial-services exposure app** scores assets
against hazards; this app scores nothing per field except, on request, the state's LESA model for a CEQA
initial study.

### 1.2 What the standards actually ask — read 2026-11-15

**The lender's side.** A farm lender's annual review is governed by its regulator's collateral rules, and they
ask for exactly the kind of fact this app produces — a *change in the property or its market* — without asking
for a map.

| Text (read) | What it literally says | What it means here |
|---|---|---|
| **Interagency Appraisal and Evaluation Guidelines** (2010, FDIC FIL-82-2010 PDF, read in full text) — §XIV Validity | *"A new appraisal or evaluation is necessary if the originally reported market value has changed due to factors such as: Passage of time. Volatility of the local market. Changes in terms and availability of financing. Natural disasters. Limited or over supply of competing properties. Improvements to the subject property or competing properties. Lack of maintenance …"* | Land going idle, or a vineyard pulled for orchard, is a change in the property's use the reviewer must notice; the per-field from → to row is the evidence that it did (or did not) happen |
| same, §XVII Portfolio collateral monitoring | *"an institution should monitor collateral risk on a portfolio and on an individual credit basis"* · *"Prudent portfolio monitoring practices include criteria for determining when to obtain a new appraisal or evaluation. Among other considerations, the criteria should address deterioration in the credit since origination or changes in market conditions."* | **Portfolio and individual** → the book-level ledger and the per-field row, both. The app supplies a *trigger signal* for the lender's own criteria; it never decides that a new evaluation is needed |
| **12 CFR 614.4265** (Farm Credit Administration, real-estate evaluations; read on LII) | (a) *"Real estate shall be valued on the basis of market value."* (f) *"The evaluation shall properly identify all nonagricultural influences, including, but not limited to, urban development,"* mineral deposits and commercial value, with the reasoning for highest and best use. (g) where a fee appraiser completes the evaluation, *"the institution's standards shall include provisions for periodic collateral inspections"* | Urban conversion around a field (the FMMP urban-and-built-up leg) is a named nonagricultural influence; the app shows it as land-use history, never as a value. Periodic inspection is the lender's — this is desk evidence before it |
| **12 CFR 614.4260(c)(5)(ii)** (re-read on eCFR at EV.18, §4.9) | a subsequent loan transaction needs no new appraisal if *"There has been no obvious and material change in market conditions or physical aspects of the property that threatens the adequacy of the Farm Credit System institution's real estate collateral protection"*, documented in the loan file | The field row is evidence for that file note; cited in the About and the credit-memo PDF cover |

**The CEQA consultant's side (second buyer).** CEQA Guidelines **Appendix G §II** (2025 consolidated text, read
via a code publisher): the lead agency *"may refer to the California Agricultural Land Evaluation and Site
Assessment Model (1997) prepared by the California Dept. of Conservation as an optional model"*; question (a):
*"Convert Prime Farmland, Unique Farmland, or Farmland of Statewide Importance (Farmland), as shown on the maps
prepared pursuant to the Farmland Mapping and Monitoring Program of the California Resources Agency, to
non-agricultural use?"* → the FMMP leg answers the "as shown on the maps" half with the vintage named; LESA stays
*optional* and the significance call stays the lead agency's (SR-3). DOC's own LESA page was not reachable
(403) — the manual's weights and Table 9 bands carry forward and are re-verified against a filed study at EV.18.

**The record it reads.** **Gov. Code §65570** (DOC reports farmland conversion biennially — why FMMP is
biennial and why 2024 is not yet published) · **DWR Statewide Crop Mapping** (annual, field scale, Land IQ;
classes on `SYMB_CLASS`) · **SGMA** critically overdrafted basins (DWR Bulletin 118; *Update 2025* was finalised
in March 2026 per trade press — whether the critically overdrafted list changed is **not confirmed**, F8) · the
**Williamson Act** roll (2025) · **USDA NRCS SSURGO** (Land Capability Class, Storie index) for LESA.

**Frameworks named, not led on** (SR-7): ESRS E4 land-use change and TNFD — the category's other two apps own
them; this app may be *cited by* them. GHG Protocol — named only to say no emissions are computed.

### 1.3 The stand-in book and the new number (the demo's aha) — counted live 2026-11-15

**Method (as the app will compute it).** DWR Statewide Crop Mapping, Madera County, **2018** (10,229 fields) and
**2023 FINAL** (10,389 fields), joined on `UniqueID` (**9,437 matched**); classes on `SYMB_CLASS`, with idle
reconciled as **`I + X`** (the `I` class does not exist before 2021 — §1.7 F2); acres are the **to-year field's
`ACRES`**. A field is assigned to a DWR critically overdrafted subbasin **by its centroid** (point in polygon,
21 basins, `Basin_Subbasin_Name`). 15 requests, 10.5 s, Origin `http://localhost:8152`, computed
2026-11-15T17:03Z.

| Figure | Value | Same as |
|---|---|---|
| Matched fields 2018 → 2023 | **9,437** | the 2026-07-27 and 2026-11-12 counts (unchanged) |
| Orchard (`D`) → idle (`I+X`) | **4,431 ac** | unchanged |
| Vineyard (`V`) → orchard · young perennial (`YP`) → orchard · idle → orchard | 4,022 · 5,198 · 3,506 ac | unchanged |
| Orchard → idle **inside** critically overdrafted subbasins | **4,431 of 4,431 ac** | every acre |
| … by subbasin (centroid): Madera · Chowchilla · Delta-Mendota | **2,878 · 1,153 · 400 ac** (= 4,431) | — |
| … the same by *intersects* (the sector probe, 2026-11-12) | 2,878 · 1,166 · 474 ac (= 4,518, **87 ac counted twice**) | §1.7 F3 |
| Matched fields outside every critically overdrafted subbasin | 11 (one 2018 orchard field, 44 ac) | — |

> **Re-measured at the recipe step (2026-11-15 17:51Z, §4.4):** with the centroid rule fixed as the
> area-weighted centroid of the 2023 polygon, the stand-in book is **3,146 fields / 117,076 ac** (2,995 still
> orchard / 112,405 ac) and 10, not 11, matched fields lie outside every critically overdrafted subbasin — one
> 43.70-ac orchard field (`2008747`) sits 6.3 m inside the Madera subbasin. The idle figure (89 fields, 2,878 ac,
> 2.5 %) and every county and subbasin figure are unchanged. §2–§8 use the re-measured numbers.

**The stand-in book (R3 pattern, ruled for the category).** No lender's book is public, so the demo loads a
**stand-in**: *the 3,145 DWR fields mapped as orchard in 2018 whose centroid lies in the San Joaquin Valley –
Madera subbasin (117,032 ac)*, labelled "stand-in: public DWR fields play your book — load your own list to
replace it". Never presented as any lender's or investor's holdings. What they became by 2023:

| 2023 class | Fields | Acres |
|---|---:|---:|
| still orchard (`D`) | 2,994 | 112,361 |
| **idle (`I+X`)** | **89** | **2,878** |
| truck crops (`T`) | 22 | 707 |
| grain (`G`) | 12 | 427 |
| vineyard (`V`) · young perennial (`YP`) · field crops (`F`) · citrus (`C`) · pasture (`P`) | 7 · 7 · 6 · 5 · 3 | 214 · 178 · 170 · 76 · 21 |

**The new number (the aha):** *"Of the 3,145 orchard fields in this book in 2018, **89 (2,878 ac, 2.5 %) were idle
in 2023** — every one of them inside the Madera critically overdrafted subbasin — and the pair is comparable
because idle is read as `I + X`; here they are, field by field, each with its two survey years."* For the
subbasin as a place: Madera 2.5 % of 2018 orchard acres went idle, Chowchilla 1.8 % (1,153 of 62,783 ac),
Delta-Mendota 1.4 % (400 of 29,153 ac).

What the number teaches, and the demo must say it out loud: **most orchards held** (96 % of the book's acres are
still orchard), so the ledger does not confirm the "land values down up to 75 %" headline by itself — it shows
*where* the idling happened and *which* fields, which is what the reviewer must evidence. A value is the
appraiser's; this app supplies the land-use history beside it. No reference product read for §1.4 gives a
lender this as one object kept on its own machine: the from → to account between two official, comparable
vintages, for a subbasin, joined field by field to the lender's own list, with each figure naming its two layers
and the comparability statement.

The 2024 crop map is **Provisional** (sector probe 2026-11-12; no Final release found on 2026-11-15) — so 2023 is the latest year a
note of record can rely on; a 2024 pair is offered only labelled *provisional* (§1.7 F4).

### 1.4 Reference solutions — read, not named on screen (2026-11-15, a sub-agent opened the pages; two regulation quotes re-read by me)

| Product (page read) | What it does (read) | What it does not do that this app does |
|---|---|---|
| **DOC California Important Farmland Finder** — viewer not reachable (403); its REST folder read: `CaliforniaImportantFarmland_1984 … _2022`, four `CIFF*` geoprocessing services, no `_2024` | State viewer over the statutory record; tallies an area you draw or buffer, one vintage at a time | No from → to matrix across vintages, no crop layer, no field list, no LESA. Stays the record — the app hands off to it |
| **Esri ArcGIS Solutions — Agricultural Parcel Analysis** (doc.arcgis.com, v1.0 June 2024) | Assessor workflow: ag parcel characteristics, appraisal units, soil composition from USDA soils | No land-use change over time, no FMMP / DWR vintages, no LESA; built for assessors, not lenders |
| **ASFMRA California Chapter — *Trends in Agricultural Land & Lease Values*** (calasfmra.com, 2026 edition on pre-order, $45) | Annual value ranges by region from appraiser-confirmed sales | A value table by region — no field-level evidence of what the land became. **Complementary:** the value is theirs, the land-use history ours |
| **AgriData / Surety** (agridatainc.com, © 2026) | Soil reports (CSR2), "10+ years of crop history" from USDA Cropscape, land valuation | Crop history from a 30 m national raster, not the state's field-scale map; no comparability statement; no from → to account for a place; no LESA |
| **EarthDaily — insurance & lending** (earthdaily.com, © 2026) | Satellite field monitoring for ag lenders and insurers; multi-season "Productivity Risk Score", crop identification | Modelled score from imagery, not the official record; no named vintages, no land-use ledger, no CEQA |
| **Regrid** (app.regrid.com) | US/Canada parcel data, app and API | Parcels only, no change accounting — the paid answer to the missing parcel leg, an input not a rival |
| **AcreValue** | not opened (403) | — (carried as a lead) |
| **Ecopia · Regrow · Overstory** (home pages) | Land-cover vectors for cities · regenerative-ag MRV and Scope 3 · vegetation risk for utility networks | None does farmland conversion accounting; none sells to an ag lender's credit review |
| **MapBiomas** (portal not reachable; literature) | Annual land-use series with transition matrices (Brazil and neighbours) | The nearest idiom in the world, not available for California's official record |
| **American Farmland Trust — California farmland report** (farmland.org, 2022-07-01) | *"as many as 797,358 acres of California farmland"* at risk by 2040; 67 % of it on the best land; San Joaquin Valley *"at least four percent (212,000 acres)"* of cropland retired under SGMA | An advocacy projection on a multi-year cycle, not an operational account of a place or a book |
| Gro Intelligence | shut down mid-2024 (trade press) | dropped from the roster |

**What the reading says.** Lender-facing products sell **modelled scores and value tables**; the state sells
**a single-vintage viewer**. None gives a lender the official crop and farmland record *as an account between two
comparable years, for a subbasin, joined to the lender's own fields on the lender's machine*. That is the new
number of §1.3.

### 1.5 Honest scope — what this is *not*

- **Not a valuation, appraisal or evaluation.** It produces no value, no price trend and no collateral opinion.
  The appraiser and the lender's own valuation policy are the record; this supplies land-use history *beside*
  an evaluation. ASFMRA-type value trends are named, never computed.
- **Not the statutory record** (SR-3). DOC's Important Farmland maps and the Williamson Act roll are the record
  for farmland classification and protection; DWR's crop mapping is DWR's. Footer: *"Accounting over the official
  record — DOC, DWR and the county are the record."*
- **Not a CEQA determination.** The LESA leg computes the state model's score and reports the manual's
  threshold band; the lead agency determines significance. Export title: "evidence for the initial study".
- **Not observation, not in-season.** Nothing is sensed; the fastest input is an annual crop map published a
  year or more after the season. No NDVI, no yield, no condition — the published "condition tracking over the
  season" is removed (website proposal).
- **Not a groundwater or SGMA product.** The subbasin is a place; no water level, budget or allocation is shown.
- **Not a parcel or ownership tool.** The open parcel layer in this region is display-only with no owner, APN or
  acreage; fields are DWR polygons. A lender's own field polygons or `UniqueID`s are the way in.
- **The client's fields stay inside** (SR-4): the list is parsed in the browser; no field row, id or coordinate
  is sent to any service. Re-querying the public layers for a loaded field uses the layer, never the client row.
- **Approximations, labelled:** `I + X` idle reconciliation; centroid assignment to a subbasin; to-year acres;
  the LESA factors whose open inputs are partial (easement points buffered; water branch; project size).
- **English only, California only.** A second-language audience is out of scope.

### 1.6 For the rebuild — what v1 got right, what it got wrong, what changes

**Right (kept):** the ledger as navigation — a from → to matrix with the methodology break marked per cell; the
comparability ribbon (the `Idle` 0 → 813,945-acre artefact refused by construction); the double-entry balance;
cell-as-toggle (click again releases) and selection-scoped KPIs; the four field-bench views; the LESA leg that
reproduces a filed study (45.2 → band 40–59 → not significant) with every factor printing its source and
branch; dark default with a light print mode; the standard map controls with the `vt-gray` pair; the hard-won
data rules (classify on `SYMB_CLASS` never `CLASS1`; drop FMMP `Z`; never share a legend between DWR `D` =
deciduous fruits & nuts and FMMP `D` = urban and built-up; never sum the urban conversion ledger; normalise
`Non-Prime` → `Nonprime`).

**Wrong or missing (v1, read from its working copy):**
1. **Public buyer, county only.** The place picker is a county list; the critically overdrafted basins are used
   only inside the LESA water factor, never as a place.
2. **No "my fields".** Nothing loads a list; the question a lender asks (*my* fields) cannot be asked.
3. **No server, no suites in the working copy.** The 103-assertion live suite and the Python server live only in
   the old project; MapLibre 4.7.1 is fetched from a CDN at runtime.
4. **Exports are thin.** One CSV of the cell table; the LESA sheet is copied as plain text; no title says what
   the export is evidence for, no layer list, vintage, licence or query URL travels with it.
5. **No licence per layer, no evidence line per figure** (SR-1, SR-5), no stand-in labelling (SR-4), no deep link.
6. **Published copy over-claims** ("condition tracking over the season").
7. The v1 study still documents a keyless CARTO raster default although the build ships the `vt-gray` pair; CARTO
   is non-commercial in the catalog.

**Changes for the private buyer:** (a) the persona and question move to the lender / investor (§1.0) with CEQA
consultants as the second buyer; (b) **subbasin as a place** beside county; (c) a **"my fields" lane** (local list
of `UniqueID`s or polygons → per-field from → to row, the ledger and KPIs scoped to the book); (d) an **evidence
line per figure** (two layers + ids + vintages + method + compute time) and a **licence per layer**; (e) exports
titled **"evidence for the credit memo"** / **"evidence for the initial study"** — field table CSV, ledger CSV,
GeoJSON of the book, PDF sheet; (f) the house build: `server.mjs` on 8152, offline / live / browser suites,
conformance and drift checks, map-controls vendored with the full keyless catalog.

### 1.7 Findings that shape the design (for EV.18)

- **F1 — Assign a field to one place, by centroid.** Intersecting a subbasin counts a straddling field in both
  (87 ac of the 4,431 counted twice across Chowchilla / Delta-Mendota on 2026-11-12). Centroid assignment makes the
  subbasin rows sum to the county total exactly. The evidence line names the rule ("field assigned by centroid").
- **F2 — Comparability is a property of the class, not only of the pair.** `I` (idle) appears from 2021 and `UL`
  from 2021; before that, idle is inside `X`. A 2018 → 2023 pair is comparable **only** with idle read as `I + X`
  and `UL` folded the way the ribbon states. The ribbon must say *which classes* were reconciled for the chosen pair,
  and the field table must show the raw codes beside the reconciled class.
- **F3 — The book is joined by `UniqueID`, and a join can fail.** 9,437 of 10,389 2023 fields match a 2018 field;
  the rest were re-delineated. A loaded field with no match in one year is **"not comparable — field re-delineated"**,
  never "no change". This is the app's version of the category's "absence is not clearance" rule.
- **F4 — 2024 is Provisional.** Offer 2023 as the latest year of record; a 2024 pair only with a *provisional*
  badge on every figure and in every export, and a re-check before EV.19.
- **F5 — Size the stand-in book.** 3,145 fields is a subbasin, not a loan book; EV.18 decides whether the demo
  loads all of them or a labelled sample (and how the field table pages), and whether polygons or ids are the
  primary load format (ids keep the file tiny and coordinate-free).
- **F6 — The second user's leg stays whole.** The LESA scorecard is the CEQA consultant's reason to buy; it is
  kept, re-probed (SSURGO Soil Data Access answers keyless; Madera is survey area `CA651`), and its PDF becomes a
  real sheet, not a text copy.
- **F7 — Data rules re-verified for EV.18:** DWR URLs resolve through the AGOL item ids (the old folder is gone);
  FMMP Important Farmland 2024 is not published (service not found); the FMMP urban ledger grew 716,776 → 769,584
  rows with no new cycle (never sum it); Williamson Act 2025 is the newest roll; the gated sources stay gated
  (Living Atlas soils, NASS Quick Stats, the parcel layer).

- **F8 — Pin the basin vintage.** DWR's Bulletin 118 *Update 2025* was finalised in March 2026 (trade press);
  whether the critically overdrafted list or boundaries changed is not confirmed. EV.18 reads the layer's
  `Date_Data_Applies_To` / `Date_Record_Last_Edited` and pins the vintage in the evidence line (21 basins on
  2026-11-15).
- **F9 — The write rule holds.** Everything the question needs is read-only: place, pair, cell and the loaded
  book are local state; the outputs are exports. No shared write, no write-back.

### 1.8 Verdict

**Kept, re-implemented and extended — nothing invalidates the pick.** The ledger silhouette and its data rules
survive the private-buyer reading unchanged; what moves is the persona (farm lender / farmland investor, CEQA
consultant second), the place (subbasin beside county), the "my fields" lane and the evidence/licence lines.
The aha re-measures exactly (4,431 ac of orchard → idle, all inside critically overdrafted subbasins; the stand-in
book: 89 of 3,146 fields, 2,878 ac — §1.3 note). F1–F8 are ruled in §1.9.

### 1.9 Rulings at the recipe step (EV.18, from the live re-probe of §4)

- **F1 centroid** — the area-weighted centroid of the to-year polygon, always (even the 150 that fall outside
  their own field, flagged); this moved one edge field into the Madera subbasin (§1.3 note).
- **F2 class-level comparability** — idle read as `I + X` in **every** pair (so a 2021 → 2023 pair reads like a
  2018 → 2023 one); `UL` folded into `U` (a no-op in Madera, whose survey maps neither); raw codes shown beside the
  reconciled class. **2016 joins nothing** (no `UniqueID`) → a separate epoch with 2014; pairs run 2018–2024.
- **F3** — an unmatched field is *not comparable — field re-delineated*; the balance counts them (792 / 16,747 ac
  from 2018, 952 / 23,832 ac in 2023).
- **F4** — still no 2024 Final and no 2025 (§4.1); 2024 offered with *provisional* on every figure and filename.
- **F5** — the stand-in loads **all 3,146** fields as an **id list** (no coordinates in the book file); the book
  table is virtualised, never truncated. Polygons are accepted as a second format (matched by centroid).
- **F6** — LESA kept whole, computed on the local pack (soils `CA651` packed, §4.7); its PDF is a real sheet; the
  worked example re-verified against the filed study (§4.8).
- **F7** — the data rules re-verified (§4.1, §4.10). **New:** Williamson Act 2025 carries non-commercial,
  no-redistribution terms (§4.6) → context only.
- **F8** — the subbasin layer is pinned by its record dates, item date and fetch time (§4.5); 21 subbasins; no
  evidence that Bulletin 118 Update 2025 changed the list (§4.9).
- **12 CFR 614.4260(c)** re-read (§4.9) — now cited.

---

## 2. UI design spec

`Template: open-design` — **"ledger-book"**. Family: **account-first**. The navigation is an account: a
from-class × to-class matrix of measured acres between two comparable official survey years, for a place
(Madera County, or the Madera County part of one of its critically overdrafted subbasins) or for a **book** of
fields. A cell narrows the map, the balance, the KPI row and the field table to exactly those acres; a second
click releases it. Dark by default (the matrix and the balance read better on a dark ground in a long review);
the light mode is the print / desk mode. Nothing is written anywhere: place, pair, cell, scope and the loaded
book are local state; the outputs are exports.

**The signature loop.** *Pick a place and a comparable pair* (the ribbon refuses a pair it cannot reconcile
and says why) → *the matrix fills with measured acres* → *click a cell* (e.g. orchard → idle or
unclassified) → the map shows exactly those fields, the field table lists them, the balance and the KPIs
re-label for the cell → *switch the scope to the book* → the same matrix over the lender's own fields, and the
book table gives each field its outcome (no change · changed class · went idle or unclassified · urban · not
comparable — re-delineated · not in this pack) → *open a field* → its two survey years, raw codes, subbasin by
centroid, FMMP class and Williamson status at its centroid, and (for a CEQA consultant) **LESA for this field
▸** → *Export* the evidence titled for the document that is the record.

**The three demo moments this must make possible.**
1. *Orient.* The app opens on **Madera County · 2018 → 2023 · scope: place**. The ribbon shows the vintage
   axis with the 2020 | 2021 break marked (*"idle class introduced in 2021 — idle read as I + X"*) and 2024
   hatched *provisional*. The matrix fills (§4.4: 9,437 matched fields). The map shows the county's 2023 fields
   by class, the six critically overdrafted subbasins that touch the county outlined, and the stand-in book
   outlined. The book badge reads *"stand-in: 3,146 public DWR orchard fields (2018) in the Madera subbasin play
   your book — load your own list to replace it"*.
2. *The aha.* Click the cell **orchard (D) → idle or unclassified (I + X)**: *4,431 ac*. Set the place to
   **San Joaquin Valley – Madera (5-022.06), Madera County part** → the cell reads *2,878 ac*, the share line
   *"2.5 % of this place's 2018 orchard acres"*. Switch the scope to **book** → the book table reads *"Of 3,146
   orchard fields in 2018, 89 (2,878 ac, 2.5 %) were idle or unclassified in 2023 · 2,995 still orchard
   (112,405 ac)"*; the evidence chip under the matrix names both layers, the join, the reconciliation, the
   centroid rule and the compute time. Click the largest of the 89 (`2007893`, 182.71 ac, `X` in 2023) → the map flashes it and the field card shows
   its 2018 and 2023 classes with raw codes.
3. *The export.* **Export ▾** → the book's field table CSV + the ledger CSV + GeoJSON of the book + a PDF sheet,
   all titled *"Evidence for the credit memo — land-use history beside the evaluation (stand-in book)"*. For the
   second buyer, **LESA for this field ▸** opens the scorecard and **Export ▾ → LESA sheet (PDF)** is titled
   *"Evidence for the initial study — LESA worksheet (the lead agency determines significance)"*.

### 2.0 The boundaries — rules this design is built inside

> **Never the system of record.** Nothing this app does changes a source another user reads. Workflow
> state is local and propose-only, labelled **"local — not shared"**, and exportable for the customer's own
> system. Optional write-back goes only to the customer's own authenticated ArcGIS and is never required.
> **Seeded state**, if any, meets four conditions: seeded · derived from published public records, never
> invented geometry · filtered so it cannot attach to the wrong feature · labelled on screen ("stand-in: a
> public list plays yours"). It is never mixed into a measured figure. **Every figure is re-performable** —
> its layers and layer ids, vintage, method (intersect · straight-line buffer *n* km · from→to between two
> named vintages) and compute time, on screen and in every export; a runtime fetch shows its time of fetch,
> and a failed fetch keeps the last good copy and says so. **Absence is not clearance** — an answer is
> *in · near (n km, straight-line) · not in the mapped layers · not assessed*; "not in the mapped layers"
> lists the layers checked and the layers not checked; the words "clear", "no impact" and "no sensitive
> nature" never appear. **Licence per layer** — public domain, CC-BY, own terms or non-commercial, shown in
> the layer row; a non-commercial layer never feeds a headline figure; a paid register (IBAT, KBA, Red List
> ranges) is the customer's own input, never fetched. **Comparable vintages only** — a change across a
> methodology break is not offered, and the app says why. **Sensitive species stay generalised** — shown at
> the publisher's generalisation, never sharpened, no zoom-to-point on suppressed records. **The customer's
> file stays on this machine** — no row is sent to a geocoder, tile host or screening service. **Distance,
> not catchment** — "near" is straight-line unless a named hydrological unit is used. **No modelling, no EO
> pipeline, no emissions** — we serve and explain products others generate, and every derived layer names
> its producer. **Never truncate silently** ("+N more"; registers cap at 2,000 rows — page them). **Keyless
> only**: a gated feed is labelled, never substituted. **English only.** **Not a sustainability statement,
> not an assurance opinion, not a TNFD disclosure of record, not a GHG inventory, not a CEQA determination,
> not a wetland jurisdictional determination, not the FMMP or Williamson record, not an SBTN validation.**
> **Every map** carries the standard map controls (zoom in · zoom out · home | layers · basemap · legend ·
> full screen, top-right, never reordered or hidden), the full keyless basemap catalog through the gallery
> (Follow the theme · Recommended · More basemaps, ≤ 3 recommended extras — imagery from `usgs-imagery`,
> not the non-commercial Esri imagery), the theme-following pair (`osm`/`osm-dark`, or
> `vt-gray`/`vt-gray-dark` under faint fills — chosen by screenshot), tools only where §2 argues for them,
> and Esc closing popup → tool → drawer → app steps. **No OpenFreeMap.** Exports are titled "evidence for
> <the document that is the record>".

**What the boundaries mean in this app.** The four-state screening vocabulary (*in · near · not in · not
assessed*) belongs to the nature questions; this app answers a different question — *what did a field become
between two surveys* — and its absence rule is the same rule in its own words: a field or a place the survey
did not map, a year in which the field did not exist, and FMMP's `Z` (outside the survey area) are **not
surveyed / not comparable**, never zero acres and never "no change". There is no "near" here; the only
spatial rules are **centroid in polygon** (a field's subbasin, its FMMP class, its Williamson status) and the
LESA **Zone of Influence** (a straight-line ¼-mile around the field's bounding rectangle, CDC 1997).

**The sector rules, as this app binds them (SR-1…SR-8).**

| Rule | The rule here | On screen | In every export |
|---|---|---|---|
| **SR-1 Re-performable evidence** | Every figure object (a cell, a balance row, a KPI, a book row, a LESA factor) carries `layers` (service URL + layer id + `where`, both years), `vintage` (survey year + `DataStatus` Final / Provisional + the pack's fetch time), `method` (*from → to between two named vintages · attribute join on `UniqueID` · class on `SYMB_CLASS`, never `CLASS1` · idle read as `I + X` · acres = to-year `ACRES` · place by field centroid*), `computedAt` and `source` (`local layer pack built …`). **Query URLs ▸** lists the public queries that rebuild the place's matrix (the county's fields, both years, `outFields=UniqueID,SYMB_CLASS,ACRES`). **Re-run now** (place scope only) re-queries those public layers and compares cell by cell; a failed fetch keeps the pack's answer and says so | The evidence chip under the matrix: *"from → to · DWR crop mapping 2018 (Final) → 2023 (Final) · join on UniqueID · SYMB_CLASS · idle = I + X · acres = 2023 · place by centroid · COB layer as fetched 2026-… · computed 20:14 from the layer pack built …"*; every LESA factor prints its source and branch | Ledger CSV: one row per from × to cell with both layer URLs, `where`, vintage, method, computed time, query URL. Field CSV: per field, both years' raw codes, reconciled classes, outcome, centroid rule, layers + vintages. PDF: the chip on every page |
| **SR-2 Absence is not clearance** | The outcome vocabulary is closed: **no change · changed class (from → to) · idle or unclassified (I + X) · urban (U) · not comparable — field re-delineated · not in this place's pack · not surveyed**. A book id with no match in one year is *not comparable — field re-delineated* (never *no change*); a book id absent from both years is *not in this place's pack*; a place part with no survey rows (the subbasin outside Madera County) says *"outside this pack — Madera County only"*; FMMP `Z` is *outside the survey area*, never counted; a county survey with no urban class says *"urban not mapped as a crop-map class in this county"*, never an empty column. The words "clear", "no impact", "no risk", "stable collateral" never appear | Outcome glyphs **= no change · → changed class · ◌ idle or unclassified · ▦ urban · ▨ not comparable / not surveyed** (hatched), always glyph + text + colour; the balance's *"not comparable: n fields · m ac"* line | `outcome` column with exactly those values; `not_comparable_reason`; the balance's not-comparable line in the ledger CSV and the PDF |
| **SR-3 Not of record** | *"Accounting over the official record — DOC, DWR and the county are the record; a value is the appraiser's; significance is the lead agency's."* Not an appraisal, an evaluation or a collateral opinion; not the FMMP or Williamson record; not a CEQA determination; not a SGMA product. The app never prints a value, a price or a "risk score" | Persistent footer, never dismissible | Ledger / field / GeoJSON / PDF titled *"Evidence for the credit memo — land-use history beside the evaluation"*; the LESA sheet titled *"Evidence for the initial study — LESA worksheet (the lead agency determines significance)"*; the not-of-record line as the first CSV row and the PDF footer |
| **SR-4 Fields stay inside** | The customer's book (a list of DWR `UniqueID`s — CSV `unique_id[,label]` — or field polygons as GeoJSON) is parsed in the browser and joined **against the local layer pack** served by `server.mjs` from its own disk. A polygon is matched to the pack's to-year field that contains its centroid (labelled *"matched by centroid"*). **No request carrying a book id, label or coordinate leaves for any host.** Re-run now is **disabled for a loaded book** (as built there is no live soil query at all — soils always come from the pack) (*"would tell a public service which fields you hold — the query URLs are listed for you to run"*); LESA for a book field runs entirely on the pack (soil polygons, crop map, Williamson, easements). The stand-in is public DWR fields, so its live re-run is allowed | *"Your fields stay on this machine — nothing you load is sent anywhere"*; the stand-in badge on the header, the book layer, the legend, the book table and every book figure | Filename `…-stand-in-…` while the stand-in is loaded; header row *"computed with your book (local)"* once a file is loaded |
| **SR-5 Licence per layer** | A licence tag on every layer (§4.6): DWR crop maps and subbasins, DOC Important Farmland and easements *State of California public record — no licence stated (disclaimer only)*, USDA NRCS soils *public domain (US federal)*, **DOC Williamson Act 2025 *non-commercial fair use; redistribution needs DOC's written permission*** → context only, never in a headline or an export, badged *non-commercial — demo only* wherever it shows (incl. the LESA protected-resource factor). No non-commercial layer feeds any headline figure; the CARTO basemaps stay in the gallery with their `non-commercial` tag and are never the default; Living Atlas soils, NASS Quick Stats and the open parcel layer are **gated** and named, never substituted | Licence tag in the Layers drawer rows and the About | `licence` column per layer in the ledger CSV and the PDF layer table |
| **SR-6 Comparable vintages** | **The protagonist.** The ribbon offers 2018 · 2019 · 2020 · 2021 · 2022 · 2023 · 2024 (provisional); **2014 and 2016 are separate epochs** (2014: a different schema; 2016: no `UniqueID`, so no field can be joined — §4.3), shown greyed and refused with the reason. Every offered pair is reconciled to the **ledger classes**: idle read as **`I + X`** whenever either year is before 2021 (and always, so a 2021 → 2023 pair reads the same way); `UL` folded into `U` when one year is before 2021 (a no-op in Madera, whose survey maps neither — §4.2). The ribbon states which classes were reconciled for the chosen pair, and the field table shows the raw codes beside the reconciled class. A pair with a provisional year carries *provisional* on every figure and export. A loaded previous export is compared only when both years, both `DataStatus` values and the reconciliation match; otherwise *"not comparable — 2024 was Provisional then, Final now"* | The ribbon's break marker + tooltip; the reconciliation line under the ribbon; the provisional badge | `comparability` row in every export: the pair, the reconciliation, `DataStatus` of each year |
| **SR-7 Standards spoken** | Interagency Appraisal and Evaluation Guidelines §XIV and §XVII (portfolio and individual collateral monitoring — the app supplies a land-use history, the lender's criteria decide) · 12 CFR 614.4265(f) (nonagricultural influences, incl. urban development) · 12 CFR 614.4260(c)(5)(ii) (no new appraisal only if no obvious and material change in physical aspects — documented in the file) · FMMP (Gov. Code §65570) · DWR Statewide Crop Mapping classes · CEQA Guidelines Appendix G §II(a) and the California LESA Model (CDC 1997, SB 850) · Williamson Act · SGMA critically overdrafted basins (Bulletin 118). ESRS E4 and TNFD are named only to say this app may be cited by them | The About names each and the clause each output serves | PDF cover: the framework line per export |
| **SR-8 Sensitive species** | Not applicable — **no species layer**, and none may be added | — | — |

**Sibling devices this app must not carry.** The category's reporting app walks a sustainability statement one
disclosure figure at a time — slides, a caption card, a four-state count over a site register, a per-figure
use-or-limit decision: **none of these appears here**; this app prints no disclosure figure. The category's
screening app owns the table of locations against TNFD's five sensitive-location criteria, the four-state
nature cell, the "meets at least *k*" filter and the carry-to-Evaluate tick: **none appears here**; the loaded
list here is a book of fields, and the only thing said about each is what it became between two surveys. A
real-estate app would draw a parcel, a valuation or an acquisition footprint — **none here** (the field is a
DWR polygon, never a parcel; no value). An energy siting app answers where to build — farmland that became
solar is only a to-class. A watershed app owns groundwater levels and basin budgets — the subbasin here is
only a place, with no water figure. A financial-services exposure app scores assets against hazards — this app
scores nothing per field except, on request, the state's LESA model for a CEQA initial study.

### 2.1 The skeleton

**Desktop (≥ 1280 px).** A one-row header and a one-line local strip. Below, the **ledger rail** (left; opens
at 460 px, 380–720 px, resizable) holds the ribbon, the matrix and the balance, each in its own scroll track
(as built, the matrix's Σ column is off-screen at 460 px and is reached by the matrix's horizontal scroll, or by
widening the rail)
(the matrix has a floor of 320 px so the disclosure below it never squeezes it). The **map** fills the right,
with the standard cluster top-right inside the map, so the rail never covers it. Below both, a horizontal grip
sets the **bench** height (opens at 36 %, 24–60 %, drag or arrow keys): the KPI row, then tabs **Fields in
cell · Book · Class mix**. The footer sits under the bench. **LESA** opens as a window over the map (modal,
Esc closes) from a field card.

```
┌ HEADER: The Ledger — Agriculture & Land Use · place ▾ [Madera County | 5-022.06 Madera (county part) | …] ·
│         from ▾ 2018 → to ▾ 2023 · scope [place | book] · book ▾ (stand-in · load your fields) · compare ▸ ·
│         [Export ▾] · ◐ · About                                                                                     ┐
│ "local — not shared" · "Your fields stay on this machine — nothing you load is sent anywhere" · [stand-in] · [provisional?] │
├ LEDGER RAIL (460 px, resizable) ─────────────┬ MAP ──────────────────────────────── ┌ map-controls ──┐ ─────────────┤
│ RIBBON 14 16 | 18 19 20 ‖ 21 22 23 24ᵖ      │                                       │ + − ⌂ │ ☰ ▦ ◧ ⛶ │             │
│  ▲from 2018        ▲to 2023                  │  to-year fields by ledger class        └────────────────┘             │
│  "comparable — idle read as I + X (break     │  (fills ~40/255; the selected cell's fields solid + outlined)        │
│   2020|2021); UL folded into U"              │  critically overdrafted subbasins (outline, labelled by number)       │
│ MATRIX from \ to   D     V    YP   IX   …  Σ │  Madera County outline · stand-in book outline (dashed, violet)       │
│   D orchard      [=]   214  178 ▣4,431 …     │                                                                       │
│   V vineyard   4,022  [=]   …    …           │                                                                       │
│   YP young p.  5,198   …  [=]   …            │                                                    scale ▭ (imperial: acres, ¼ mi) │
│   IX idle/unc. 3,506   …   …  [=]            │                                                                       │
│   chip: from→to · DWR 2018 F → 2023 F · join UniqueID · SYMB_CLASS · I+X · acres 2023 · centroid · computed 20:14 │
│ BALANCE class · start · out · in · end · net │                                                                       │
│   not comparable: re-delineated n · m ac     │                                                                       │
├══════════════════════════════════════════════╧════════════ grip ═══════════════════════════════════════════════════┤
│ KPI: [orchard → idle 4,431 ac] [share of 2018 orchard 2.5 %] [fields 154] [median field 19.8 ac]  (scoped: cell ▣) │
│ TABS: Fields in cell · Book (3,146 · stand-in) · Class mix                                                          │
│  Book: UniqueID  2018 raw→class   2023 raw→class   outcome                 ac     subbasin (centroid)  FMMP 22  WA 25 │
│        2007951   D12 → D          I  → IX          ◌ idle or unclassified  94.0   5-022.06 Madera      P        —     │
│        …                                                                          +N more (never silent) │
├──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┤
│ FOOTER: Accounting over the official record — DOC, DWR and the county are the record; a value is the appraiser's;    │
│         significance is the lead agency's.                                                                            │
└ STATUS (transient: "re-run: 196 of 196 cells identical" · "live re-run failed — showing the layer pack") ─────────────┘
```

**Phone (≤ 640 px).** The header wraps — as built (EV.21) the title row plus three control rows (place ▾ and
the pair first), the page scrolls and the header is compact; the local strip and
the footer wrap and are never hidden. The rail becomes a stacked column: ribbon (horizontal scroll), matrix
(its own horizontal scroll, row headers sticky), balance; the map takes 45 vh with the cluster top-right; the
bench tabs become card lists (one card per field: id, two classes, outcome glyph, acres); targets ≥ 44 px. The
LESA window is a full-screen sheet with a back button.

**Ledger classes (rows and columns, fixed order).** `D` orchard (deciduous fruits & nuts) · `C` citrus &
subtropical · `V` vineyard · `YP` young perennial · `T` truck crops · `F` field crops · `G` grain & hay · `P`
pasture · `R` rice · `IX` idle or unclassified (`I` + `X`) · `U` urban (+ `UL` folded when a year is before
2021) · any other served code in its own row, never dropped (the build prints it). The diagonal is muted
(*no change*); off-diagonal cells shade on a sequential ramp; empty cells print `·`, never `0`.

### 2.2 The `AppLayout` sketch (for the record — the build ships the house vanilla pattern, §5)

```jsonc
{
  "version": "1",
  "theme": { "$ref": "§2.3 ThemeSpec" },
  "pages": [{
    "id": "ledger", "type": "fixed",
    "header": { "kind": "flow-row", "children": [
      { "kind": "widget", "widget": { "id": "title", "type": "text", "props": { "as": "h1", "content": "The Ledger — Agriculture & Land Use" } } },
      { "kind": "widget", "widget": { "id": "place", "type": "filter", "props": { "label": "Place", "options": ["Madera County", "5-022.06 Madera (Madera County part)", "5-022.05 Chowchilla (Madera County part)", "5-022.07 Delta-Mendota (Madera County part)", "…"], "multiple": false } } },
      { "kind": "widget", "widget": { "id": "pair", "type": "filter", "props": { "label": "From → to", "multiple": false } } },
      { "kind": "widget", "widget": { "id": "scope", "type": "filter", "props": { "label": "Scope", "options": ["place", "book"], "multiple": false } } },
      { "kind": "widget", "widget": { "id": "book", "type": "upload", "props": { "title": "Your fields (DWR UniqueIDs or polygons — replaces the stand-in)", "mapping": { "id": "unique_id", "label": "label" } } } },
      { "kind": "widget", "widget": { "id": "previous", "type": "upload", "props": { "title": "Compare with a previous export (JSON)" } } },
      { "kind": "widget", "widget": { "id": "export", "type": "button", "props": { "label": "Export ▾", "variant": "primary" } } },
      { "kind": "widget", "widget": { "id": "theme", "type": "theme-switch", "props": { "initial": "dark" } } } ] },
    "root": { "kind": "column", "mode": "fixed", "style": { "height": "100%" }, "children": [
      { "kind": "row", "mode": "fixed", "style": { "flex": "64" }, "children": [
        { "kind": "panel", "dock": "left", "width": 460, "minWidth": 380, "maxWidth": 720, "title": "The Ledger", "children": [
          { "kind": "widget", "widget": { "id": "ribbon", "type": "placeholder", "props": { "label": "comparability-ribbon (§2.8)" } } },
          { "kind": "widget", "widget": { "id": "ledger", "type": "placeholder", "props": { "label": "transition-matrix (§2.8)" } } },
          { "kind": "widget", "widget": { "id": "balance", "type": "table", "props": { "columns": ["class", "start", "out", "in", "end", "net"] } } } ] },
        { "kind": "widget", "widget": { "id": "map", "type": "map", "props": {
            "config": { "$ref": "layers.json" },
            "mapControls": { "basemap": { "initial": "vt-gray-dark", "recommendedExtras": ["usgs-imagery", "usgs-topo", "osm"],
                                          "theme": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" } },
                             "scale": { "units": "imperial" } } } } } ] },
      { "kind": "section", "mode": "fixed", "style": { "flex": "36" }, "children": [
        { "kind": "row", "children": [
          { "kind": "widget", "widget": { "id": "kpi-a", "type": "kpi", "props": { "dataSource": { "fromWidget": "ledger" } } } },
          { "kind": "widget", "widget": { "id": "kpi-b", "type": "kpi", "props": { "dataSource": { "fromWidget": "ledger" } } } },
          { "kind": "widget", "widget": { "id": "kpi-c", "type": "kpi", "props": { "dataSource": { "fromWidget": "ledger" } } } },
          { "kind": "widget", "widget": { "id": "kpi-d", "type": "kpi", "props": { "dataSource": { "fromWidget": "ledger" } } } } ] },
        { "kind": "views", "nav": "tabs", "children": [
          { "kind": "widget", "widget": { "id": "celltable", "type": "table", "props": { "oidField": "UniqueID", "virtualize": true } } },
          { "kind": "widget", "widget": { "id": "booktable", "type": "table", "props": { "oidField": "UniqueID", "virtualize": true } } },
          { "kind": "widget", "widget": { "id": "classmix", "type": "stacked-bar", "props": { "horizontal": true } } } ] } ] },
      { "kind": "window", "id": "lesa", "open": false, "modal": true, "children": [
          { "kind": "widget", "widget": { "id": "scorecard", "type": "weighted-overlay", "props": { "lockWeights": true } } } ] } ] },
    "footer": { "kind": "widget", "widget": { "id": "not-of-record", "type": "text", "props": { "content": "Accounting over the official record — DOC, DWR and the county are the record; a value is the appraiser's; significance is the lead agency's." } } }
  }],
  "connections": [ "§2.5 — the table is the contract" ]
}
```

The matrix, the ribbon and the LESA scorecard are new-widget blocks with day-1 fallbacks (§2.8); the
registry `table`, `kpi`, `stacked-bar`, `upload`, `filter`, `views`, `window` and `weighted-overlay` carry
the rest. Config keys come from the component manifest; nothing here is invented.

### 2.3 Theme — `ThemeSpec` and measured contrast

**Character.** A ledger, not a dashboard: near-square corners, no card shadows, hairline rules, tabular
numerals on every figure so the matrix columns align. Colour only where a sign exists: off-diagonal cells on a
sequential magnitude ramp in the soil-ink `secondary`; the diverging credit (`success`) / debit (`danger`)
pair lives only on the balance's net column. The book's stand-in badge is violet.

```jsonc
"theme": {
  "mode": "dark",
  "colors": { "primary": "#8cc47a", "secondary": "#c08a52", "success": "#5cc08a", "danger": "#ef8a76",
              "warning": "#e0b33c", "info": "#a9b0a6", "light": "#e8e6df", "dark": "#14171a" },
  "fonts": { "scale": "compact" },
  "variables": { "--strata-radius-md": "3px", "--strata-elevation-1": "none" },
  "basemap": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" }
}
```

Light ("ledger paper"): `primary #3d6b35 · secondary #8c5a2b · success #256641 · danger #a33a2a · warning
#7d5400 · light #f7f5ef · dark #23261f`. House tokens (`:root` / `[data-theme=dark]`). **Measured**
2026-11-15T17:44:41Z (WCAG 2.x relative luminance; Node script; text on the panel, the app background, the
zebra row and the selected row — literal output):

```
light fg           #23261f panel 15.35 · bg 14.08 · zebra 13.00 · selected 12.40
light muted        #5a5f55 panel 6.56 · bg 6.01 · zebra 5.55 · selected 5.30
light accent       #3d6b35 panel 6.26 · bg 5.74 · zebra 5.31 · selected 5.06
light in           #256641 panel 6.87 · bg 6.30 · zebra 5.82 · selected 5.55
light out          #a33a2a panel 6.57 · bg 6.03 · zebra 5.57 · selected 5.31
light idle         #7d5400 panel 6.69 · bg 6.13 · zebra 5.66 · selected 5.41
light standin      #6d3a8c panel 7.97 · bg 7.31 · zebra 6.75 · selected 6.44
light na           #5c5c5c panel 6.69 · bg 6.13 · zebra 5.66 · selected 5.40
light provisional  #8a4f00 panel 6.56 · bg 6.02 · zebra 5.56 · selected 5.31
dark  fg           #e8e6df panel 13.27 · bg 14.41 · zebra 12.37 · selected 9.66
dark  muted        #a9b0a6 panel 7.46 · bg 8.09 · zebra 6.95 · selected 5.43
dark  accent       #8cc47a panel 8.12 · bg 8.82 · zebra 7.57 · selected 5.91
dark  in           #5cc08a panel 7.39 · bg 8.02 · zebra 6.89 · selected 5.38
dark  out          #ef8a76 panel 6.76 · bg 7.34 · zebra 6.30 · selected 4.92
dark  idle         #e0b33c panel 8.43 · bg 9.15 · zebra 7.86 · selected 6.14
dark  standin      #d2a8f0 panel 8.37 · bg 9.08 · zebra 7.80 · selected 6.09
dark  na           #b4b4b4 panel 7.99 · bg 8.68 · zebra 7.45 · selected 5.82
dark  provisional  #f2b65e panel 9.18 · bg 9.96 · zebra 8.55 · selected 6.68
worst 4.92 dark out on selected
```

Backgrounds: light panel `#ffffff`, bg `#f7f5ef`, zebra `#efece4`, selected `#e1ead9`; dark panel `#1b1f23`,
bg `#14171a`, zebra `#20252a`, selected `#2a3a2c`. **Worst case 4.92:1** (dark `out` on the selected row);
every pair clears 4.5:1 in both modes (`in` was `#2f7a4f` at 4.22:1 and `idle` `#8a5d00` at 4.65:1 in light —
darkened before this measurement). Matrix cell numerals use `fg` on the ramp: the ramp's darkest step is
chosen so `fg` stays ≥ 4.5:1 on it (re-measured in the browser by painting each pair into a 1×1 canvas; fail
below 4.5:1).

**Data colours.** Fields by **ledger class** (a DWR legend — **never shared with FMMP**, where `D` means urban
and built-up): `D` `#b5651d` · `C` `#f2a900` · `V` `#7b2d8e` · `YP` `#c98bd6` · `T` `#2e8b57` · `F` `#9acd32` ·
`G` `#d2b48c` · `P` `#6b8e23` · `R` `#4682b4` · `IX` `#9e9e9e` with a 45° hatch · `U` `#5d4037`; fills at
40/255, 0.5 px outline in the same hue; the selected cell's fields at 140/255 with a 1.5 px `--fg` outline.
The stand-in book: dashed 1 px `--standin` outline. Critically overdrafted subbasins: outline-only 1.5 px
`#4e342e` (light) / `#bcaaa4` (dark), labelled with `Basin_Subbasin_Number`. County: 1 px `#868e96`. FMMP
2022 (off by default, its own legend): `P` `#2e7d32` · `S` `#7cb342` · `U` `#c0ca33` · `L` `#fdd835` · `G`
`#ffcc80` · `D` (urban and built-up) `#757575` · `X` `#bdbdbd` · `W` `#64b5f6` · `nv` `#a1887f`, alpha 40,
`Z` never drawn. Williamson 2025 (off): `Prime` `#00695c` · `Nonprime` (incl. served `Non-Prime`) `#80cbc4` ·
`Mixed` `#4db6ac` · `FSZ` `#26a69a` · `Nonrenewal` outline 2 px `--danger` dashed. Easements (off):
`esriSMSSquare` 7 px `#00838f`. **MapLibre paint cannot read CSS variables** — every ink-coloured layer
(outlines in `--fg`, `--standin`, `--danger`) is re-painted on every light ↔ dark flip.

### 2.4 Map controls — **mandatory** (one map)

The app has **exactly one map** (the LESA window reuses it by framing the field; it has no second map).

```jsonc
"mapControls": {
  "basemap": {
    "initial": "vt-gray-dark",
    "recommendedExtras": ["usgs-imagery", "usgs-topo", "osm"],
    "theme": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" }
  },
  "scale": { "units": "imperial" }
}
```

| Requirement | This app |
|---|---|
| Package | `@strata/map-controls` **1.0.4** (current 2026-11-15), **vendored** into `app/map-controls/` with `strata/packages/map-controls/scripts/vendor.mjs`; `check-drift.mjs` prints **OK**; never edited. An app-level CSS override is the only customisation |
| Cluster | Top-right inside the map: **zoom in · zoom out · home \| layers · basemap · legend · full screen**, never reordered, hidden or removed. The rail is docked **left** of the map (it shrinks the map, never overlays it); the bench sits below; asserted in §6 |
| Basemap catalog | The **full keyless catalog** (33 basemaps: OpenStreetMap · Esri · USGS · CARTO, licence-tagged) through the gallery: *Follow the theme* · *Recommended* · *More basemaps*. **Never trimmed or replaced**; CARTO stays tagged `non-commercial` and is never the default |
| `recommendedExtras` (3) | `usgs-imagery`: to see whether an orchard is standing or pulled — the reviewer's own visual check beside the survey; public domain, used instead of the non-commercial Esri imagery. `usgs-topo`: canals, sloughs and section lines by name; public domain. `osm`: roads and place names to find a ranch |
| Theme pair | **`vt-gray` / `vt-gray-dark`**: the fields are faint class fills, which a colourful ground drowns. Checked against `osm` by screenshot in §6. The authored basemap wins on mount (`vt-gray-dark`, the dark default); light ↔ dark swaps the pair; an explicit pick outranks the theme |
| OpenFreeMap | **Never.** No request to it may appear in the network log (§6) |
| Tools | **none.** Search: the field tables are the finder (type a `UniqueID`). Locate: nobody is located. **Measure: not used** — acres come from the survey's `ACRES` and the ZOI is computed; a hand measurement would be a second, unrecorded method. Draw: a sketched boundary would be an acquisition footprint (a sibling's device); a CEQA project boundary is **loaded** as a polygon, not drawn. Print: the PDF export is the print product |
| Scale bar | **On, imperial**: the buyer reads acres and the LESA Zone of Influence is ¼ mile |
| Drawer | The controls' Layers / Basemap drawer: resizable (260–520 px), arrow-key operable. The app's own grips: rail 380–720 px, bench 24–60 % — drag- and arrow-key operable, `aria-valuenow` following |
| Esc | `if (controls.escape()) return;` first (popup → tool → drawer), then the app's steps, innermost first: close the About → close the query-URL list → close the Export menu → close the LESA window → close an open picker (place / pair / book menu) → collapse "+N more" → release the selected field (row + map + card) → release the selected cell (matrix + map + bench + KPIs) → restore a hidden / isolated legend entry. Esc never changes the place, the pair, the scope or the loaded book |
| Layers | One `LayerDescriptor` per layer, top first: `flash`, `selected`, `book`, `cell-fields`, `fields-to`, `cob`, `county`, `fmmp-2022` (off), `williamson-2025` (off), `easements` (off), `fields-from` (off). Each has `about` (what · publisher · vintage · `DataStatus` · licence · coverage), `services` (URL for *Technical details*), legend HTML and `zoomTo()`. `topLayers: ["flash", "selected"]`. A cell narrows `cell-fields` through the store (`definitionExpression` on `UniqueID IN (…)` held locally), never by removing layers |
| Labels | `text-font: DEFAULT_TEXT_FONT`; no app `setGlyphs` |
| Map | `preserveDrawingBuffer: true` (the PDF embeds a map snapshot); `transformRequest: basemapTransformRequest(catalog)` |
| Conformance | `drive.mjs` runs `runMapControlsConformance({ tools: {}, expect: { minLayers: 11, scale: { units: "imperial" } } })` |

### 2.5 Connections — the wiring contract (floor 3; this app wires 16)

| # | from | trigger | to | action | options | What the reader sees | React path today |
|---|---|---|---|---|---|---|---|
| 1 | `place` | `filterChange` | `ledger`, `map`, `balance`, KPIs, `celltable` | recompute + `zoomTo` | `{ place: "county" \| "<Basin_Subbasin_Number>" }` | Matrix and balance recompute for the place (fields assigned by centroid); the map frames it; a subbasin reads *"(Madera County part — the rest of the subbasin is outside this pack)"* | `filter` dispatcher ships; recompute app-local |
| 2 | `ribbon` / `pair` | `categorySelect` | `ledger`, `balance`, KPIs, `map` | set pair (app-local) | `{ from, to }` | Matrix recomputes; the reconciliation line updates; a refused pair (2014, 2016, or from ≥ to) shows the reason and keeps the last pair | app-local (ribbon is §2.8) |
| 3 | `ribbon` | `categorySelect` | — | `setUrlParam` | `{ param: "pair" }` | `?pair=2018-2023` round-trips | `setUrlParam` ships |
| 4 | `ledger` | `categorySelect` (cell) | `map` | `filter` | `{ layerId: "cell-fields", key: "UniqueID" }` | Only that cell's fields drawn solid; others faint | `filter` ships |
| 5 | `ledger` | `categorySelect` (cell) | `celltable`, `classmix` | `filter` | `{ from, to }` | The bench lists the cell's fields; the class mix shows its crop codes | `filter` ships |
| 6 | `ledger` | `categorySelect` (cell) | KPIs, `balance` | scope (via `fromWidget: "ledger"` — no wire) | — | KPI row re-labels for the cell (*acres · share of the from-class · fields · median field*) with an accent rule; the balance highlights its two rows | `dataSource.fromWidget` |
| 7 | `ledger` | `clear` (same cell again) | `map`, `celltable`, `classmix`, KPIs | `filter` | `{ where: null }` | Everything releases; KPIs revert to the place | `filter` ships |
| 8 | `scope` | `filterChange` | `ledger`, `balance`, KPIs, `booktable` | recompute over the book (app-local) | `{ scope: "place" \| "book" }` | The matrix counts only the book's matched fields (inside the chosen place, or all the book if place = county); the book tab opens | app-local |
| 9 | `book` | `recordsChange` | `booktable`, `map`, `ledger` (book scope) | replace stand-in + join locally | ids or polygons | Stand-in badge gone; *"your book (local) · 412 fields · 398 matched · 9 not comparable — re-delineated · 5 not in this pack"*; Re-run now disabled (soils are pack-only, never live) | `upload` publishes an output |
| 10 | `celltable` / `booktable` | `rowSelect` | `map` | `zoomTo` + `flash` | `{ layerId: "fields-to", key: "UniqueID" }` | The map frames the field and flashes it; the field card opens (popup); second click releases | `table` emits `rowSelect`; dispatchers ship |
| 11 | `map` | `featureSelect` | `celltable` / `booktable`, card | select row (app-local) | `{ key: "UniqueID" }` | Row selected and scrolled into view; a row hidden by the cell shows *"not in this cell — release the cell to see its row"* | map is a bus sink; row adopt app-local |
| 12 | field card | *LESA for this field ▸* | `lesa` | `showHide` | `{ hidden: false }` | The LESA window opens on the field; each factor computes from the pack | `showHide` ships |
| 13 | `lesa` | `categorySelect` (factor) | `map` | show factor geometry (app-local) | `{ factor }` | ZOI rectangle and its fields; soil map units in the field; Williamson / easements in the ZOI | app-local |
| 14 | `classmix` | `categorySelect` | `celltable`, `map` | `filter` | `{ crop code }` | The cell narrows to one crop code (e.g. `D12` almonds); the line names it | `filter` ships |
| 15 | `export` | `buttonClick` | — | export (app-local) | `{ shape: "ledger" \| "fields" \| "geojson" \| "pdf" \| "lesa-pdf" \| "json" }` | Files written, titled for the record they are evidence for | no `export` dispatcher; app-local |
| 16 | `previous` | `recordsChange` | evidence chip | comparability check (app-local) | previous export JSON | *"previous export: same pair, same status — comparable; 3 fields changed outcome"* or *"not comparable — 2024 was Provisional then"* | app-local |
| — | `theme` | mode change | `map` | basemap follows (built in) | — | `vt-gray-dark` ↔ `vt-gray` | built in (manifest §6c) |

**Keyboard.** Arrow keys move the matrix cursor; `Enter` selects / releases a cell; `Tab` into the bench; `↑`/`↓`
move the row cursor; `Enter` selects / releases a field; `S` toggles scope place ↔ book; `[` / `]` step the
from / to year; `L` `B` `G` `F` the map keys; `Esc` unwinds one step per press (§2.4). **Deep link:**
`?place=&pair=&scope=&cell=&field=` round-trips. A loaded book is **never** in the URL, and `field=` is
written only for a stand-in or place field, never for a field that came from a loaded book.

### 2.6 The ledger arithmetic and the designed states

**The join.** For the place's to-year fields and from-year fields (from the pack): `UniqueID` match →
a **pair row** `{ id, fromRaw, toRaw, fromClass, toClass, acres = to-year ACRES, place (centroid of the to-year
field) }`. Unmatched to-year fields and unmatched from-year fields are counted, with acres, in the balance's
**not comparable — re-delineated** line, never in a cell. A field's place is fixed by its **to-year centroid**
(the area-weighted centroid of the polygon, **used even when it falls outside its own field** — 150 of the
county's 10,389 2023 fields; flagged `centroid_inside=false` and listed in the evidence, never moved: §4.4).
The rule is fixed so the subbasin rows always sum to the county's figure.

**The cell.** `cell(from, to) = Σ acres` over pair rows; the diagonal is *no change*. **The balance** per ledger
class: *start* (matched from-year acres in the class, at to-year acres), *out* (row total minus diagonal),
*in* (column total minus diagonal), *end*, *net = in − out*; it balances by construction (Σ net = 0 over
matched rows) and the build asserts it.

**The book.** Each book id → outcome: matched in both years → *no change* / *changed class (from → to)* /
*idle or unclassified* (to-class `IX`, from-class not `IX`) / *urban* (to-class `U`); present in one year only →
*not comparable — field re-delineated*; in neither → *not in this place's pack*. Book-scope cells sum only
matched book fields.

**Designed states.** *No book loaded yet* — the stand-in is the book until a file is loaded. *A file with
unknown ids* — every unknown id listed as *not in this pack* with the count in the badge, never dropped.
*A polygon that matches no field* — *not in this pack — no surveyed field contains its centroid*. *An empty
cell selected* — impossible (empty cells are not selectable; they print `·`). *A provisional year* — every figure
and the export filename carry `provisional`. *The pack missing a layer* — the matrix shows *"the layer pack has
no 2019 fields — rebuild the pack"* and the year is greyed in the ribbon, never computed as zero. *Re-run now
failed* — *"live re-run failed at 20:31 — showing the layer pack built 2026-…"*. *A field with no soil map unit
at its sample points* — LESA LE *not assessed — no SSURGO map unit*, the score not computed. *LESA Water
Resources Availability* — the branch is the user's choice (the manual's table), printed; never inferred from
the subbasin.

### 2.7 Capability sweep

| Capability | Where this design uses it — or why it does not |
|---|---|
| Transition matrix (new block) | **The signature**: from-class × to-class acres, cell-as-toggle |
| Comparability ribbon (new block) | The vintage axis, the break, the provisional hatch, the refused 2014 epoch |
| `table` | Balance, fields in cell, book, LESA factor table |
| `kpi` | Four scoped KPIs via `fromWidget: "ledger"` (place / cell / book) |
| `stacked-bar` | Class mix of the selected cell by crop code |
| `filter` | Place, pair, scope |
| `upload` | The book (ids or polygons, browser-only); a previous export (JSON); a CEQA project boundary for LESA (polygon, browser-only) |
| `map` + `mapControls` | One map; §2.4 |
| `legend` | Ledger classes · subbasins · FMMP / Williamson when on; click hides, shift-click isolates, Esc restores |
| `views` (tabs) | Fields in cell · Book · Class mix |
| `window` | The LESA scorecard |
| `weighted-overlay` | The LESA fallback (§2.8) with the six statutory weights locked |
| `button` + `menu` | Export ▾; query URLs ▸; Re-run now; compare ▸ |
| `theme-switch` | Dark / light; the basemap follows |
| `panel` (resizable, docked) | The ledger rail (380–720 px); the bench split (24–60 %) |
| `text` | Local strip, reconciliation line, evidence chip, footer, designed states, About |
| Processing (attribute join, centroid, point-in-polygon, ZOI rectangle, point-grid map-unit shares) | In the domain module, against the local pack; no engine, no third-party call |
| Export / report | Ledger CSV · field CSV · GeoJSON · PDF sheet · LESA PDF · JSON (§5.7) |
| `setUrlParam` / deep link | `?place=&pair=&scope=&cell=&field=` (never a loaded book) |
| `chart` histogram | Not used: the field-size median is a KPI; a histogram would invite reading a distribution the review does not need |
| time slider / `date-filter` / `swipe` | **Never**: animating years would animate a methodology break; two choropleths side by side is the weak comparison the matrix replaces; the axis is a survey year, not a date |
| `bookmarks` / `page-nav` / slides | Not used: one page; slides are the reporting app's device |
| `hexbin` / hotspot / suitability / scoring | **Never** — except LESA, the state's own model, printed factor by factor |
| Four-state screening cells / ≥ *k* filter / carry tick | **Never**: the screening app's device |
| Valuation / price trend / parcel / APN | **Never** (SR-3; the open parcel layer is display-only and gated) |
| NDVI / in-season condition / EO | **Never**: nothing is sensed; the fastest input is an annual crop map |
| Groundwater levels / budgets | **Never**: the subbasin is a place only |
| Live polling / `StreamDataSource` | Not used: vintaged registers |
| `updateRecord` / status writes / write-back | **Never** — nothing to write back (the ruling for this app) |
| search · locate · measure · draw · print | Off (§2.4) |
| Arcade | Not used: the class is reconciled in the domain module, and the renderer is a `uniqueValue` on the reconciled `ledger_class` the pack writes |
| Ask (AI) | Off in this release |
| **i18n / bilingual** | **Deliberately not used: English-only product decision** |

### 2.8 New-widget blocks — each ships with its fallback

| Block | Purpose | Emits | Day-1 fallback (no new library code) |
|---|---|---|---|
| `transition-matrix` | From-class × to-class acres; sequential ramp; muted diagonal; `·` for empty; cell toggle; keyboard cursor; book scope | `categorySelect` (cell), `clear`, `recordsChange` | A registry `table` with one row per from-class and one column per to-class (plain numbers) + a `filter` "cell" picker (from ▾ to ▾); loses the ramp and the click; keeps every number and the cell → map narrowing |
| `comparability-ribbon` | The vintage axis; break marker with its reason; provisional hatch; refused epoch; two-ended picking (from / to explicitly named — the earlier build only ever moved one end) | `categorySelect` | Two `filter` dropdowns (from, to) whose options exclude 2014, 2016 and from ≥ to, + a `text` line naming the break and the reconciliation; loses the axis picture; keeps the guard and the disclosure |
| `lesa-scorecard` | The six factors, weights, LE / SA subtotals, final score, the Table 9 band **and the subscore test**, each factor with its source and branch | `recordsChange`, `categorySelect` | `weighted-overlay` (its `criteria {field,label,weight}[]` contract is the LESA structure) with the statutory weights locked, + `table` for the factors + `text` for the band; loses the automatic sub-threshold sentence (read from the table); keeps every number and source |

---

## 3. Data sources

Seven crop-map vintages (2018–2024), five state layers, the federal soil survey and the stand-in book — all keyless, all
CORS-open for `Origin: http://localhost:8152` (§4). "OID" is what each service declares, never assumed.

**How the app reads them — the local layer pack (SR-4).** A query to a public service filtered by a book's
`UniqueID`s, or by a book field's coordinate, would tell that service which fields a lender holds. So every
layer the loop needs is **extracted at build time into a local layer pack** (`app/data/pack/`, EPSG:4326,
`geometryPrecision=6`, **geometry never generalised** — a centroid on a simplified polygon moves a field
between subbasins), served by `server.mjs` from its own disk, same origin. The browser joins, assigns and
scores locally. Pack scope: **Madera County** (the crop maps by `COUNTY='Madera'`; the state layers clipped to
the county envelope −120.55, 36.76, −119.02, 37.78 by `geometry` + `esriSpatialRelIntersects`, never by a text
field alone). `manifest.json` records per layer: URL, `where`, OID field, feature count (must equal the live
`returnCountOnly` for the same `where` / envelope), fetch time, `lastEditDate`, `DataStatus` where served,
vintage text and licence. A null geometry is re-fetched once by id; a second null fails the build naming the
id. **Budget: ≤ 300 MB on disk** (estimate ≈ 175: seven crop years × ≈ 10.4k fields ≈ 14 MB each ≈ 100 ·
SSURGO `CA651` map-unit polygons ≈ 60 (10,087 polygons; 118 MB as SQL Server WKT, UTF-16) · FMMP 2022 county
envelope ≈ 8 · Williamson 2025 ≈ 6 · subbasins, county, easements ≈ 1); over budget ⇒ the build skips that
layer, **still writes the index**, prints the sizes and exits non-zero.

| # | Role (layer id) | Authority | URL (layer) + `where` | Fields bound | OID (declared) | Vintage | Licence (SR-5) | Empty / failure state | Traps |
|---|---|---|---|---|---|---|---|---|---|
| D1 | **Crop map, to-year** (`fields-to`) | DWR Statewide Crop Mapping (Land IQ), 2023 **Final** | `https://utility.arcgis.com/usrsvcs/servers/d94e891e00364e49a2ed9e9e2e27837d/rest/services/Planning/i15_Crop_Mapping_2023/MapServer/0` · `COUNTY='Madera'` (§4.1) | `UniqueID` `SYMB_CLASS` `MAIN_CROP` `CROPTYP2` `ACRES` `COUNTY` `DataStatus` `YR_PLANTED` `IRR_TYP1PA` | `OBJECTID` | 2023, `DataStatus` Final; layer `lastEditDate` null → fetch time printed | §4.6 | layer missing → the year greyed in the ribbon, *"rebuild the pack"*; never zero | T1 T2 T3 T4 T5 |
| D2 | **Crop map, other years** (`fields-from`, `fields-<yr>`) | DWR Statewide Crop Mapping, 2018 · 2019 · 2020 · 2021 · 2022 (Final) · **2024 Provisional** | same pattern, item per year (§4.1); `COUNTY='Madera'` | as D1; years before 2021 serve no `DataStatus`, no `MAIN_CROP`, no `YR_PLANTED` → crop code from `CROPTYP2` | `OBJECTID` | per year; 2024 `DataStatus` Provisional | §4.6 | as D1 | T1–T6 |
| D3 | **Place — critically overdrafted subbasins** (`cob`) | DWR, SGMA / Bulletin 118 | `https://gis.water.ca.gov/arcgis/rest/services/Geoscientific/i08_CriticallyOverdraftedBasins/FeatureServer/0` · `1=1` (21) | `Basin_Subbasin_Number` `Basin_Subbasin_Name` `critical_flag` `Date_Data_Applies_To` | `OBJECTID` | §4.5 (pinned: the set as fetched, with its date fields and fetch time) | §4.6 | layer missing → place picker offers the county only, *"subbasins did not load"* | T7 T8 |
| D4 | **Place — county** (`county`) | California Department of Technology | `https://services.gis.ca.gov/arcgis/rest/services/Boundaries/CA_Counties/FeatureServer/0` · `County='Madera'` (1; OBJECTID 10) | `County` `FIPS` | `OBJECTID` | static | public | missing → the county envelope is drawn, labelled | — |
| D5 | **Context — Important Farmland 2022** (`fmmp-2022`) | DOC FMMP (Gov. Code §65570) | `https://gis.conservation.ca.gov/server/rest/services/DLRP/CaliforniaImportantFarmland_2022/FeatureServer/0` · county envelope · drawn and joined with `polygon_ty <> 'Z'` | `polygon_ty` `polygon_ac` `County` `upd_year` | `OBJECTID` | 2022 cycle (the 2024 cycle is not published, §4.1) | §4.6 | missing → field card *"FMMP class not assessed — layer did not load"* | T9 T10 T11 |
| D6 | **Context — Williamson Act 2025** (`williamson-2025`) — **non-commercial terms: context only, never exported** | DOC DLRP | `https://gis.conservation.ca.gov/server/rest/services/DLRP/CaliforniaWilliamsonActEnrollment_2025/FeatureServer/9` (**layer 9**) · county envelope | `WA_Type` (normalised: `Non-Prime` → `Nonprime`) `Acreage` `County_Cit` `Year` | `OBJECTID` | 2025 roll | §4.6 | as D5 | T12 T13 |
| D7 | **LESA — agricultural conservation easements** (`easements`) | DOC DLRP | `https://gis.conservation.ca.gov/server/rest/services/DLRP/Ag_ConservationEasements/FeatureServer/0` · county envelope (points) | `ACRES` `HOLDER` `TERM` `Easement_T` `County` | `OBJECTID` | copyright "October 2024" | §4.6 | as D5 | T14 |
| D8 | **LESA — soils** (`soils`) | USDA NRCS SSURGO via Soil Data Access | `https://sdmdataaccess.nrcs.usda.gov/Tabular/post.rest` (POST): map-unit polygons `mupolygon` where `areasymbol='CA651'` (Madera Area) + the map-unit table (LCC irrigated `iccdcd` / non-irrigated `niccdcd`; Revised Storie `interphr` at `ruledepth=0`, components weighted by `comppct_r`) | `mukey` `muname` `iccdcd` `niccdcd` `compname` `comppct_r` `interphr` `interphrc` | none (not ArcGIS); key `mukey` | survey `saverest` (§4.7) | public domain (US federal) | a sample point with no map unit → LE *not assessed* | T15 T16 T17 |
| B0 | **Stand-in book** (`book`) | derived from D2 + D1 + D3 | 2018 fields with `SYMB_CLASS='D'`, matched by `UniqueID` to a 2023 field whose centroid is in **5-022.06 San Joaquin Valley – Madera** → **3,146 ids** (§4.4) | `UniqueID` only (the book file is a list of ids) | — | as D1/D2 | as D1/D2 | — | T18 |

**Proprietary lane (the customer's own).** The book: CSV `unique_id[,label]` or GeoJSON polygons (each matched
to the pack's to-year field containing its centroid). A CEQA project boundary for LESA: one GeoJSON polygon.
Both are parsed in the browser and never sent anywhere; no geocoder is injected.

**Not bound, and why.** The FMMP urban-and-built-up ledger (`CaliforniaImportantFarmland_urbanbuiltup`):
multipart rows carry the whole polygon's acreage, so any sum is wrong (§4.2) — the urban leg is FMMP 2022's
class at a field's centroid, never a sum. FMMP 2024 (not published). DWR 2014 (separate epoch). Esri Living
Atlas soils and the farmland-class image service (token required). USDA NASS Quick Stats (API key). The open
statewide parcel layer (query disabled; `PARNO` only — no owner, APN or acreage). Esri / Impact Observatory
Sentinel-2 land cover and Annual NLCD (a second opinion from imagery is a modelled product — the record here
is the state's survey). CAL FIRE vegetation (a raster; nothing in the question needs it). GSAs (an agency is
not a place for the ledger; the subbasin is).

---

## 4. Verify — commands and literal responses

Probed **2026-11-15 17:43:51–17:54:28Z (19:43–19:54 local)** by Node 20 `fetch` with `Origin:
http://localhost:8152`, retry ×3 on transport errors: **233 requests, 0 retries, 0 failures, ≈ 262 s**. The
same matrix was measured on 2026-07-27, 2026-11-12 and 2026-11-15 17:03Z; the comparison is in §4.4. Every
ArcGIS endpoint echoed `Access-Control-Allow-Origin: http://localhost:8152`; Soil Data Access answers
`Access-Control-Allow-Origin: *` on POST and on the OPTIONS preflight (200).

### 4.1 Layer metadata and bound counts

The crop MapServers **omit `objectIdField`**; the OID is the field of type `esriFieldTypeOID` (T3).
`lastEditDate` is null on every layer (→ the fetch time is printed as the vintage stamp).

```
crop 2016  …/11ba0b965673431ea409974a8504ab45/rest/services/Planning/i15_Crop_Mapping_2016/MapServer/0
  oid=OBJECTID (objectIdField=absent) maxRecordCount=2000 polygon lastEditDate=null ACAO=http://localhost:8152
  fields=OBJECTID,DWR_revise,Symb_class,…,Acres,County,…   ← NO UniqueID (T6)
  count(1=1)=390666  count(COUNTY='Madera')=9661
crop 2018  …/83f2f37783a64323acc4c5b68e88c0c8/…/i15_Crop_Mapping_2018/MapServer/0  oid=OBJECTID (absent)
  fields=OBJECTID,UniqueID,…,SYMB_CLASS,…,CROPTYP2,…,ACRES,COUNTY,…   (no MAIN_CROP, no DataStatus)
  count(1=1)=408290  count(COUNTY='Madera')=10229
crop 2019  …/1de461943bb946b69913e1aaf771752a/…  count 411122 · Madera 10278   (MAIN_CROP from 2019)
crop 2020  …/576e483b63334c4886a0e535584c4570/…  count 423142 · Madera 10299
crop 2021  …/5fe15fbb9296403eb4ea91e3d031619d/…  count 431145 · Madera 10262   (DataStatus from 2021)
crop 2022  …/8b0555ad7cb14dcab66901925427228a/…  count 438580 · Madera 10342
crop 2023  …/d94e891e00364e49a2ed9e9e2e27837d/…  count 446914 · Madera 10389   DataStatus Final
  fields include OBJECTID,DataStatus,UniqueID,SYMB_CLASS,CLASS1,CLASS2,SUBCLASS2,IRR_TYP1PA,UCF_ATT,YR_PLANTED,CROPTYP1…4,
  MAIN_CROP,ACRES,COUNTY,HYDRO_RGN · sample Madera row: UniqueID '2007894' SYMB_CLASS 'I' MAIN_CROP 'I1' CROPTYP2 'I1' CLASS2 ' I'
crop 2024P …/39b63601dfb34274899d15a13465644e/…/i15_Crop_Mapping_2024_Provisional  count 456216 · Madera 10624   DataStatus Provisional
  (base for every year: https://utility.arcgis.com/usrsvcs/servers/<itemid>/rest/services/Planning/i15_Crop_Mapping_<yr>/MapServer/0)
AGOL item modified: 2023 2026-04-07 · 2024_Provisional 2026-01-06 · 2022 2025-03-03 · others 2024-12-11
  a 2023_Provisional item (5e2c0fc6…) still exists — never bind it
  search i15_Crop_Mapping_2024 / _2025 / title "Crop Mapping 2025": no 2024 Final, no DWR 2025 service
  (one "Remote Sensing Crop Mapping 2025 – for StoryMap" web map, modified 2026-09-20, no service URL)
COB   https://gis.water.ca.gov/arcgis/rest/services/Geoscientific/i08_CriticallyOverdraftedBasins/FeatureServer/0
  oid=OBJECTID maxRecordCount=1000 polygon copyright="California Department of Water Resources" count=21
B118  …/Geoscientific/i08_B118_CA_GroundwaterBasins/FeatureServer/0  oid=OBJECTID maxRecordCount=2000 count=515
FMMP 2022  https://gis.conservation.ca.gov/server/rest/services/DLRP/CaliforniaImportantFarmland_2022/FeatureServer/0
  oid=OBJECTID maxRecordCount=2000 fields=OBJECTID,county_nam,polygon_ac,Shape_Leng,polygon_ty,MetadataLink,County,upd_year,PopupInfo,… count=170176
FMMP 2020  count=348452 · FMMP 2018 maxRecordCount=1000 count=172148
FMMP 2024  …/CaliforniaImportantFarmland_2024/FeatureServer/0 -> HTTP 200 {"code":404,"message":"Service not found"}
DLRP folder: Important Farmland 1984…2022 · Williamson Act 2021…2025 — no _2024 farmland, no _2026 Williamson
urban-and-built-up ledger  …/CaliforniaImportantFarmland_urbanbuiltup/FeatureServer/0  count=769584 (unchanged since 2026-11-12)
WA 2025 layer 9  …/CaliforniaWilliamsonActEnrollment_2025/FeatureServer/9  oid=OBJECTID count=123980
WA 2025 layer 0  -> "Layer not found"
Easements  …/DLRP/Ag_ConservationEasements/FeatureServer/0  point  count=321  County='Madera' 17  copyright "… October 2024."
Counties   https://services.gis.ca.gov/arcgis/rest/services/Boundaries/CA_Counties/FeatureServer/0
  maxRecordCount=1000 · County='Madera' -> OBJECTID 10, FIPS 039
  (TIGERweb State_County/MapServer/1 also answers: NAME='Madera County' AND STATE='06' -> 1, GEOID 06039)
GSAs  …/Boundaries/i03_Groundwater_Sustainability_Agencies/FeatureServer/0  count=354  (not bound)
```

### 4.2 Classes present, Madera County (sum of `ACRES`, fields in brackets; server `groupBy` = local sums)

```
class  2016            2018            2019            2020            2021            2022            2023            2024P
C       7,625 (299)     7,117 (300)     7,287 (315)     7,560 (313)     7,408 (309)     7,332 (322)     7,440 (325)     7,572 (340)
D     197,588 (4796)  217,434 (5489)  217,684 (5559)  227,156 (5779)  226,397 (5780)  225,503 (5861)  232,223 (6048)  226,853 (6030)
F      21,128 (380)    19,407 (379)    19,808 (377)    20,100 (372)    16,449 (320)    15,382 (317)    18,766 (408)    16,927 (352)
G       9,418 (299)     8,841 (361)    10,795 (456)     7,720 (331)    11,124 (324)    11,621 (312)     9,054 (292)    12,213 (344)
I           —               —               —               —          13,923 (956)    14,388 (997)    14,399 (972)    17,581 (1085)
P      16,772 (388)    13,130 (364)    12,095 (364)    10,165 (284)     9,646 (257)    10,183 (305)    10,008 (316)     9,777 (332)
T       8,757 (282)     8,450 (329)     5,764 (240)     3,946 (202)     5,366 (233)     4,818 (215)     6,715 (265)     8,008 (264)
V      65,447 (1831)   60,797 (1699)   60,044 (1691)   57,577 (1613)   56,670 (1596)   54,466 (1525)   52,162 (1496)   50,467 (1491)
X      21,571 (1061)   18,056 (1075)   14,551 (865)    22,546 (1310)    3,360 (204)     4,108 (179)     6,762 (230)     5,324 (260)
YP     11,432 (325)     7,200 (233)    12,269 (411)     3,088 (95)      9,423 (283)    11,887 (309)     1,315 (37)      3,898 (126)
total 359,737 (9661)  360,432 (10229) 360,297 (10278) 359,858 (10299) 359,766 (10262) 359,688 (10342) 358,844 (10389) 358,622 (10624)
I present only from 2021 · U and UL absent in every year (the UL → U fold is a no-op here; the county's survey maps no urban class)
UniqueID 100 % populated and unique 2018–2024P; absent in 2016
```

Read with the reconciliation: `X` falls from 22,546 ac (2020) to 3,360 (2021) exactly when `I` appears at
13,923 — the break is a reclassification, not a recovery. `I + X`: 18,056 (2018) · 14,551 · 22,546 · 17,283
(2021) · 18,496 · 21,161 (2023) · 22,905 (2024P).

### 4.3 Join rates on `UniqueID` (against Madera 2023, 10,389 fields)

```
year   matched  % of 2023  % of that year
2016        0   —          —        (no UniqueID — separate epoch, like 2014)
2018    9,437   90.8       92.3
2019    9,473   91.2       92.2
2020    9,665   93.0       93.8
2021    9,757   93.9       95.1
2022   10,210   98.3       98.7
2024P  10,146   97.7       95.5
2018 → 2024P: 9,272 matched (87.3 % of 2024P, 90.6 % of 2018)
```

### 4.4 The demo pair, 2018 → 2023, Madera County (acres = 2023 `ACRES`; `I`,`X` → `IX`)

```
matched: 9437
2018 \ 2023 |   C   |    D    |   F    |   G   |   IX   |   P   |   T   |   V    |  YP | row total
C           | 5,939 |       9 |      0 |     0 |    477 |     0 |     4 |     36 |   0 |   6,465
D           |    76 | 200,565 |    460 |   534 |  4,431 |   115 | 1,954 |    272 | 606 | 209,012
F           |     0 |   2,653 |  9,194 |   493 |    278 | 3,050 | 1,211 |      0 |   0 |  16,879
G           |    25 |     553 |    553 | 2,497 |  2,869 |   639 |    54 |    148 |   3 |   7,340
IX          |   190 |   3,506 |      4 | 1,335 |  7,331 | 1,016 |    59 |    192 |   0 |  13,634
P           |    55 |     829 |  4,865 |   782 |    618 | 3,613 | 1,056 |    195 |   0 |  12,014
T           |     1 |   2,380 |  1,787 |   246 |    145 |   616 | 1,207 |     89 |   1 |   6,471
V           |   113 |   4,022 |      0 |   457 |  2,338 |   389 |   357 | 48,423 | 367 |  56,465
YP          |   662 |   5,198 |      0 |     0 |    121 |    15 |   116 |    621 |   0 |   6,731
col total   | 7,060 | 219,716 | 16,862 | 6,346 | 18,605 | 9,454 | 6,017 | 49,975 | 977 | 335,012
headline: D→IX 4,431 (4430.51) · V→D 4,022 (4021.60) · YP→D 5,198 (5197.76) · IX→D 3,506 (3506.48)
unmatched 2018: 792 fields, 16,747 ac (2018 ACRES) · unmatched 2023: 952 fields, 23,832 ac
net into IX 11,274 (into U 0) − out of IX 6,303 = 4,971 ac net into idle or unclassified

centroids (area-weighted, 2023 geometry): 10,389 computed · 150 fall outside their own field · 0 in two subbasins
subbasin                              matched  D→IX   IX→D   2018-D fields  denominator (2023 ac / 2018 ac)  share
5-022.06 SAN JOAQUIN VALLEY - MADERA     6087  2,878  2,353          3146  117,076 / 119,281                2.46%
5-022.05 SAN JOAQUIN VALLEY - CHOWCHILLA 2476  1,153    915          1486   62,783 /  63,821                1.84%
5-022.07 SAN JOAQUIN VALLEY - DELTA-MENDOTA 864  400    239           712   29,153 /  29,621                1.37%
(none) outside every COB subbasin          10      0      0             0
sum D→IX = 4,431

stand-in book: 2018 D, matched, 2023 centroid in 5-022.06 → 3146 fields, 117,076 ac (2023 ACRES; 119,281 at 2018 ACRES)
2023 class | fields | acres   | raw
D          |   2995 | 112,405 | D 2995
IX         |     89 |   2,878 | X 58 · I 31
T          |     22 |     707 · G 12 / 427 · V 7 / 214 · YP 7 / 178 · F 6 / 170 · C 5 / 76 · P 3 / 21
5 largest idle: 2007893 182.71 ac (X) · 2007319 174.33 (X) · 2005472 163.23 (X) · 2006453 98.10 (I) · 2000516 78.42 (X)
2018 orchards with no 2023 match: 145 county-wide (4,712 ac); 66 (1,964 ac) with the 2018 centroid in 5-022.06
FMMP 2022 polygon_ty at the 89 idle centroids: U 42 · P 29 · S 12 · G 3 · R 3   (FMMP U = Unique Farmland, not urban — T10)

edge check: 2008747 2023=D ac23=43.70 ac18=45.81 centroid=-119.923888,37.061935 dist to subbasin edge 6.3 m
  server COB at that centroid (intersects): ["5-022.06"]
```

**Against the earlier counts.** The matrix, the four headline cells, the 9,437 matched fields, the subbasin
split 2,878 · 1,153 · 400 and the denominators are **identical** to 2026-07-27, 2026-11-12 and 2026-11-15
17:03Z. **One figure moves:** the stand-in book is **3,146 fields / 117,076 ac** (2,995 still orchard / 112,405
ac), not the 3,145 / 117,032 written at the study step, and the matched fields outside every critically
overdrafted subbasin are **10**, not 11. The difference is one 43.70-ac orchard field, `2008747`, whose
area-weighted centroid is **6.3 m inside** the Madera subbasin (DWR's own server-side intersect agrees); the
earlier count used a cruder centroid. The rule is now fixed: **area-weighted centroid of the to-year
polygon, used even when it falls outside the field** (150 such fields, flagged `centroid_inside=false` and
listed in the evidence). The idle figure — **89 fields, 2,878 ac, 2.5 %** — is unchanged; 2,878 / 117,076 =
2.46 %.

### 4.5 The subbasin vintage (pinned)

```
COB Date_Data_Applies_To: [null] on all 21
COB Date_Record_Last_Edited: 15 distinct, 2016-06-24 … 2019-01-24 (+ nulls)
critical_flag: ["Y"] on all 21
COB list: 3-001 · 3-002.01 · 3-004.01 · 3-004.06 · 3-008.01 · 3-013 · 4-004.02 · 4-006 · 5-022.01 · 5-022.04 ·
  5-022.05 · 5-022.06 · 5-022.07 · 5-022.08 · 5-022.09 · 5-022.11 · 5-022.12 · 5-022.13 · 5-022.14 · 6-054 · 7-024.01
AGOL 15129538aec84617ba066d1fb14d4fd1 "i08_CriticallyOverdraftedBasins" Map Service, owner gis_data_admin@DWR, modified 2025-05-29
```

The evidence line pins the subbasin layer as **"DWR critically overdrafted basins — 21 subbasins, records last
edited 2016-06-24 … 2019-01-24, item modified 2025-05-29, fetched <time>"**. The pack stores the 21 polygons
with that stamp; the live suite fails with *"subbasin set changed — rebuild the pack"* if the count, the list
or any `Date_Record_Last_Edited` moves.

### 4.6 Licence checks (SR-5) — the ArcGIS Online item of each layer, read 2026-11-15

`https://www.arcgis.com/sharing/rest/content/items/<id>?f=json` → `licenseInfo` / `accessInformation`. **No
item states an open licence.** Data portals that might (data.cnra.ca.gov, conservation.ca.gov,
water.ca.gov) answered HTTP 403 to scripted reads on 2026-11-15.

```
d94e891e… i15_Crop_Mapping_2023  owner gis_data_admin@DWR  mod 2026-04-07  licenseInfo: (empty)
  accessInformation: "Land IQ, www.LandIQ.com, California Department of Water Resources, Division of Regional
  Assistance Regional Offices: Northern, North Central, South Central and Southern Regional Offices, and Water Use
  Efficiency Branch (Sacramento Headquarters)."
39b63601… i15_Crop_Mapping_2024_Provisional  mod 2026-01-06  licenseInfo: (empty)  description: "2024 STATEWIDE
  CROP MAPPING - PROVISIONAL … made available to provide immediate access for the convenience of interested persons."
83f2f377… i15_Crop_Mapping_2018  mod 2024-12-11  licenseInfo: "… no warranty expressed or implied is made…" (disclaimer)
f0c1e055… California Important Farmland: 2022  owner gis_cadoc  mod 2025-02-20  licenseInfo: "This data does not reflect
  general plan or zoning designations … not designed to be used for parcel specific planning purposes due to its scale
  and the size of the minimum mapping unit (10 acres). The Department of Conservation makes no warranties …"
b040aa24… California Williamson Act Enrollment 2025  owner gis_cadoc  mod 2026-05-06  licenseInfo: "… Fair use of this
  data for non-commercial, educational, research or scientific purpose is not a violation of copyright. However, no
  part of the contents of this data may be reproduced, transmitted, or distributed in any form or by any means,
  electronic or mechanical, for any purpose without the express written permission of the Department of Conservation,
  Division of Land Resource Protection. © 2026, California Department of Conservation All rights reserved."
fa16c553… Agriculture Conservation Easements  owner gis_cadoc  mod 2025-02-20  licenseInfo: "… no warranty … review
  DOC's Conditions of Use, Privacy Policy, and Disclaimer and Copyright…"
15129538… i08_CriticallyOverdraftedBasins  mod 2025-05-29  licenseInfo: "DWR Data Disclaimer: This dataset was developed
  by the State of California, Department of Water Resources … provided "as is" …"
SSURGO (catalog.data.gov "Soil Survey Geographic Database (SSURGO)"): License https://www.usa.gov/publicdomain/label/1.0/
```

**The tags this app shows (SR-5).** DWR crop mapping, DWR subbasins, DOC Important Farmland, DOC easements,
CA Counties: **"State of California public record — no licence stated (disclaimer only); attribute the
agency"** (Land IQ + DWR for the crop maps). SSURGO: **public domain (US federal)**. **Williamson Act 2025:
"DOC © 2026 — non-commercial fair use only; redistribution needs DOC's written permission"**, so in this
release it is **context only**: drawn on the map with a *non-commercial — demo only* badge, named on the field
card (*"Williamson 2025 at centroid: Prime"*), **never in a headline, never in an export column or an exported
geometry**, and the LESA protected-resource factor computed from it carries the same badge and prints *"for a
commercial deployment obtain DOC's written permission, or set this factor from your own data"*. Whether a
commercial deployment may pack it at all is the deployer's question for DOC; until DOC answers, the build
binds it exactly as above.

### 4.7 LESA inputs — Williamson Act, easements, soils

```
WA 2025 layer 9, County_Cit values containing "mad":  'Madera' n=4245 ac=528,681 · 'MAD RIVER' 3 · 'Amador' 818
  → filter on County_Cit='Madera' exactly (a LIKE '%mad%' catches Amador and Mad River)
Madera by WA_Type: Nonprime 1575 / 255,538 · Prime 1744 / 175,197 · FSZ 778 / 68,825 · Mixed 145 / 28,943 · Nonrenewal 3 / 178
statewide WA_Type: Nonprime 46861 / 8,607,673 · Prime 51012 / 3,952,180 · Mixed 17921 / 1,910,047 · FSZ 5518 / 808,058
                   Non-Prime 1108 / 173,699  ← spelling variant of Nonprime · Nonrenewal 1560 / 155,080 (a status, not a type)
Easements: count 321 statewide · County='Madera' 17 (points; ACRES, HOLDER, TERM, Easement_T)

POST https://sdmdataaccess.nrcs.usda.gov/Tabular/post.rest  (Origin http://localhost:8152)
  SELECT areasymbol, areaname, saverest FROM legend …      -> 400 "Invalid column name 'saverest'"   (T15)
  SELECT … FROM sacatalog WHERE areasymbol='CA651'          -> CA651 | Madera Area, California | 9/2/2026 2:09:24 PM
  SELECT COUNT(*) FROM mapunit ⋈ legend WHERE areasymbol='CA651' -> 256
  Storie, ruledepth=0, majcompflag='Yes' (TOP 5):
    463308 Ahwahnee and Auberry coarse sandy loams, 15 to 30 % | iccdcd 3 | niccdcd 4 | Ahwahnee 36 | 0.676 Grade 2 - Good
    463309 Ahwahnee and Auberry rocky coarse sandy loams, 3–8 % | 3 | 4 | Auberry 34 | 0.647 Grade 2 - Good
    463310 Ahwahnee and Auberry rocky coarse sandy loams, 8–30 % | — | 6 | Ahwahnee 36 | 0.629 Grade 2 - Good
    463312 Ahwahnee and Auberry very rocky …, 15–30 % | — | 7 | Rock outcrop 20 | — Not Rated
    463312 (same map unit)                            | — | 7 | Auberry 24 | 0.554 Grade 3 - Fair
  OPTIONS preflight -> 200 ACAO=*
  2026-11-15T17:43:43Z:
  SELECT COUNT(*) n, SUM(DATALENGTH(mupolygongeo.STAsText())) FROM mupolygon WHERE areasymbol='CA651'
    -> {"Table":[["n","bytes"],["10087","118464232"]]}
  SELECT COUNT(DISTINCT mukey) FROM mupolygon WHERE areasymbol='CA651'  -> 256
```

`interphr` is a 0–1 fuzzy rating: × 100 = the Storie index (0.676 → 67.6). Irrigated (`iccdcd`) and
non-irrigated (`niccdcd`) capability classes differ (3 vs 4 above; blank irrigated class where the soil is not
rated irrigated) — the branch is printed. A map unit can carry several major components and a "Not Rated"
one: weight by `comppct_r` over the rated components and print the unrated share.

### 4.8 The LESA model and the worked example (read 2026-11-15)

The manual (*California Agricultural Land Evaluation and Site Assessment Model — Instruction Manual*, ©
California Department of Conservation 1997) is not served by DOC to scripts (403; "available via email
request"); it was read as reproduced in full in a filed CEQA document (a city's LESA memo of 2026-03-06 on
CEQAnet, which notes the manual was "updated in 2011" and numbers the threshold table 10). Quoted:

```
"The California LESA Model is weighted so that 50 percent of the total LESA score of a given project is derived
 from the Land Evaluation factors, and 50 percent from the Site Assessment factors."
Final LESA scoresheet: LCC × 0.25 · Storie × 0.25 · Project Size × 0.15 · Water Resource Availability × 0.15 ·
                       Surrounding Agricultural Lands × 0.15 · Protected Resource Lands × 0.05
Table 9. California LESA Model Scoring Thresholds
  "0 to 39 Points – Not Considered Significant"
  "40 to 59 Points – Considered Significant only if LE and SA subscores are each greater than or equal to 20 points"
  "60 to 79 Points – Considered Significant unless either LE or SA subscore is less than 20 points"
  "80 to 100 Points – Considered Significant"
Table 3. Project Size Scoring (acres → points)
  LCC I–II:  ≥80 100 · 60–79 90 · 40–59 80 · 20–39 50 · 10–19 30 · <10 0
  LCC III:   ≥160 100 · 120–159 90 · 80–119 80 · 60–79 70 · 40–59 60 · 20–39 30 · 10–19 10 · <10 0
  LCC IV–:   ≥320 100 · 240–319 80 · 160–239 60 · 100–159 40 · 40–99 20 · <40 0
Table 5. Water Resource Availability — options 1–14 score 100 · 95 · 90 · 85 · 80 · 75 · 65 · 50 · 45 · 35 · 30 · 25 · 20 · 0
  (12) "Irrigated production not feasible, but rainfall adequate for dryland production in both drought and
        non-drought years" = 25 · (13) "… in non-drought years (but not in drought years)" = 20 ·
  (14) "Neither irrigated nor dryland production feasible" = 0
```

**The worked example the offline suite must reproduce** — *Land Evaluation and Site Assessment Model for the
Majestic Freeway Business Center Phase II Project, County of Riverside* (May 25, 2023; filed with the Draft EIR,
SCH 2022080060), ≈ 70.4 ac, all LCC Class III, non-irrigated:

```
LCC                    70.0 × 0.25 = 17.5
Storie Index           56.6 × 0.25 = 14.2      LE subtotal 31.7
Project Size           70   × 0.15 = 10.5      (70.4 ac of Class III → Table 3 = 70)
Water Resource Avail.  20   × 0.15 =  3.0      (option 13)
Surrounding Ag Land     0   × 0.15 =  0.0      (ZOI 985.1 ac, 0.0 ac agricultural)
Protected Resource      0   × 0.05 =  0.0      SA subtotal 13.5
FINAL 45.2 → band 40–59 → SA 13.5 < 20 → "impacts on agricultural resources would be less-than-significant"
```

A second filed example, for the suite's other branch: LCC 77.06 × 25 % = 19.27 · Storie 31.62 × 25 % = 7.90 ·
LE 27.17 · Project Size 80 × 15 % = 12 · Water 100 × 15 % = 15 · surrounding 0 · protected 0 · SA 27 · **final
54.17 → band 40–59, both subscores ≥ 20 → significant** (the city's memo, 2026-03-06). The band alone says
"maybe" in both; the subscore test decides — **a scorecard that prints only the total is not a LESA
scorecard.** The LCC-class point table (the manual's Table 2) is read from the same copy when `lesa.mjs` is
written (EV.19) and pasted into the file's header comment with its source.

### 4.9 Regulatory text re-read (2026-11-15)

```
eCFR, title 12 as of 2026-11-12, §614.4260 "Appraisals not required" (c):
  "An appraisal performed by a State certified or State licensed appraiser is not required for any real
   estate-related financial transaction in which any of the following conditions are met:"
  (c)(5) "Subsequent loan transactions (which include but are not limited to loan servicing actions,
   reamortizations, modifications of loan terms, and partial releases), provided that either: (i) The transaction
   does not involve the advancement of new loan funds other than funds necessary to cover reasonable closing
   costs; or (ii) There has been no obvious and material change in market conditions or physical aspects of the
   property that threatens the adequacy of the Farm Credit System institution's real estate collateral
   protection, even with the advancement of new loan funds;"
  (c) closing: "To qualify for exceptions … the institution must have documentation justifying the use of such
   exceptions in the applicable loan file(s)."
§614.4265(f): "The evaluation shall properly identify all nonagricultural influences, including, but not limited
  to, urban development, mineral deposits, and commercial building development value, and the reasoning
  supporting the evaluator's highest and best-use conclusion."
Bulletin 118 Update 2025: draft 2025-10-20 (45-day comment), final 2026-03-12 (secondary sources; DWR pages 403);
  the basin reports with boundary detail are "not part of Update 2025"; no statement found that the critically
  overdrafted list changed; the live layer holds 21 (§4.5).
```

**What this changes on screen.** §614.4260(c)(5)(ii) is the clause the book row serves best: a subsequent
loan transaction may skip a new appraisal only if there has been *no obvious and material change … in physical
aspects of the property*, and the institution must document why. The field row (*no change* / *changed
class* / *idle or unclassified*, with both survey years) is evidence **for that file note** — the About and the
credit-memo PDF cover cite it; the app never says whether the exception applies. §1.2's "context only, not
re-read" is resolved by this read.

### 4.10 Traps

| # | Trap | What to do |
|---|---|---|
| T1 | DWR's old `gis.water.ca.gov …/Planning/i15_Crop_Mapping_<yr>` folder is gone (search engines still index it; the folder now holds three parcel services) | Resolve each year through its ArcGIS Online item id (§4.1) |
| T2 | `CLASS1` is `'**'` on ≈ 94 % of 2023 rows; `CLASS2` is space-padded (`' D'`) | Class on trimmed `SYMB_CLASS`; never on `CLASS1` |
| T3 | The crop MapServers omit `objectIdField` | Read the OID from the field typed `esriFieldTypeOID` (`OBJECTID`); never assume it |
| T4 | No `Shape_Area` column (it is `Shape.STArea()`); a groupBy on it fails | Aggregate on `ACRES` |
| T5 | The field set differs by year: `MAIN_CROP` from 2019, `DataStatus` from 2021, `YR_PLANTED` 2023+; 2016 uses lower-case names (`Symb_class`, `Acres`) | Request only the fields a year serves; crop code = `MAIN_CROP`, else `CROPTYP2` |
| T6 | 2016 has **no `UniqueID`**; 2014 has a different schema | Both are separate epochs: shown, never paired |
| T7 | The critically overdrafted layer's `maxRecordCount` is 1,000 and `Date_Data_Applies_To` is null on all 21 | Page by OID; pin the vintage by `Date_Record_Last_Edited` + item modified + fetch time (§4.5) |
| T8 | Intersecting a subbasin counts a straddling field twice (87 ac in this county); a crude centroid moves a field 6 m from an edge (`2008747`); 150 area-weighted centroids fall outside their own field | Area-weighted centroid of the to-year polygon, always, flagged when outside; never generalise geometry |
| T9 | FMMP `Z` (outside the survey area) is the largest class statewide | Never draw or count it |
| T10 | FMMP `D` = urban and built-up, DWR `D` = orchard; FMMP `U` = Unique Farmland, not urban | Two legends, never shared; write class names, not codes, in every line |
| T11 | FMMP 2024 "answers" HTTP 200 with `{"code":404,"message":"Service not found"}`; the urban-and-built-up ledger repeats a whole polygon's acreage on every multipart row | Check the body, not the status; never sum the ledger |
| T12 | Williamson Act 2025 is **layer 9**; layer 0 is "Layer not found" | Bind `/FeatureServer/9` |
| T13 | `WA_Type` has `Non-Prime` beside `Nonprime` (173,699 ac statewide); `Nonrenewal` is a status; `County_Cit LIKE '%mad%'` also catches Amador and Mad River | Normalise and keep the served value; filter `County_Cit='Madera'` exactly |
| T14 | Agricultural easements are **points** (`ClosingDat` is a string) | Buffer by √(`ACRES`) for the LESA protected-land factor, labelled approximate |
| T15 | `saverest` is not a column of SDA's `legend` (400) | Read it from `sacatalog` |
| T16 | A spatial `STIntersects` over a whole survey times out on SDA; WKT is large (118 MB for `CA651`) | Fetch `mupolygon` by `areasymbol` in `mukey` pages at build time; never per point at run time for a book |
| T17 | Storie needs `ruledepth=0` (else six sub-rules); `interphr` is 0–1; "Not Rated" components | × 100; weight by `comppct_r` over rated components; print the unrated share |
| T18 | A `2023_Provisional` item still exists beside the Final | Bind the Final item id; assert `DataStatus='Final'` |
| T19 | DWR and DOC hosts fail intermittently (none failed on 2026-11-15; earlier runs saw transient 500s and "fetch failed") | Retry ×3 with backoff, count retries, keep the last good pack |

---

## 5. Build steps — the house vanilla pattern

The house pattern of `strata/docs/guide/building-apps.md` §1: no bundler, no npm dependencies, MapLibre from a
CDN (one pinned version), the map controls vendored.
Port **8152** (a busy port steps up to 8158; 8159 stays spare). Browser suite on CDP port **9152**. The
replaced version is served read-only on **8153** for the side-by-side comparison of §6 — never edited.

### 5.0 Guided wizard — the answers that set the defaults

| Question | Default |
|---|---|
| Place | Madera County (subbasins offered: the critically overdrafted subbasins whose polygons hold at least one Madera field centroid — §4.4) |
| Pair | 2018 → 2023 (both Final; idle read as `I + X`) |
| Scope | place (book one click away) |
| Book | the stand-in (B0, 3,146 ids) until a file is loaded |
| LESA water branch | not set — the user picks the manual's water-availability row; the factor reads *not assessed* until then |
| Theme | dark; basemap `vt-gray-dark` / `vt-gray` |

### 5.1 Prerequisites and vendoring

Node 22 (Node 20 works for the live and offline suites; `drive.mjs` then needs `node --experimental-websocket`).
Vendor the controls: `node strata/packages/map-controls/scripts/vendor.mjs <app>` (1.0.4), then
`node strata/packages/map-controls/scripts/check-drift.mjs <app>` → **OK** (both scripts live in the package and
take the app folder; there is no `check-drift.mjs` inside the vendored `map-controls/`).

### 5.2 Build the data (`build-pack.mjs`, `build-standin.mjs`)

1. **Crop years** (D1, D2 — 2018 to 2024P; 2016 is not packed, T6): resolve each year's URL from the item id (§4.1; never the old `gis.water.ca.gov
   …/i15_Crop_Mapping_<yr>` folder — T1). Read the layer JSON (OID field, `maxRecordCount`), `returnCountOnly`
   with `COUNTY='Madera'`, then `returnIdsOnly`, and page by OID chunks of ≤ `maxRecordCount` with
   `outFields=<OID>,UniqueID,SYMB_CLASS,ACRES,COUNTY[,MAIN_CROP][,CROPTYP2][,DataStatus][,YR_PLANTED][,IRR_TYP1PA]
   &outSR=4326&geometryPrecision=6&f=geojson` (only fields the year serves — T5). Assert the page total equals
   the count. Write per year `data/pack/fields-<yr>.geojson` with three computed properties: `ledger_class`
   (trimmed `SYMB_CLASS`; `I`/`X` → `IX`; `UL` → `U` when the pair needs it is decided at run time, so the pack
   keeps the raw class too), `crop_code` (`MAIN_CROP`, else `CROPTYP2`; `****` → `—`) and `cx`/`cy` (the
   area-weighted centroid in EPSG:4326, kept even when it falls outside the polygon, flagged
   `centroid_inside=false` — T8). A transient failure retries ×3 with backoff (T19); a year that still fails keeps
   the previous file and exits non-zero.
2. **State layers** (D3–D7): same paging, by the county envelope; D3 whole (21). Write `cob.geojson`,
   `county.geojson`, `fmmp-2022.geojson` (`Z` kept in the file, never drawn or counted), `williamson-2025.geojson`
   (`WA_Type` normalised, the served value kept in `WA_Type_served`), `easements.geojson`.
3. **Soils** (D8): POST the map-unit polygons for `CA651` in pages by `mukey` (`SELECT mukey,
   mupolygongeo.STAsText() …` — never a spatial `STIntersects` over the survey, which times out — T16), write
   `soils-CA651.geojson`, and the map-unit table (one row per `mukey`: `iccdcd`, `niccdcd`, Storie = Σ
   `interphr` × `comppct_r` / Σ `comppct_r` over major components at `ruledepth=0`, × 100) as
   `soils-CA651-mapunits.json`.
4. **Index + manifest**: `data/pack/index.json` (files, bytes) and `manifest.json` (§3). Stop if over 300 MB.
5. **Stand-in** (`build-standin.mjs`): compute B0 from the pack (2018 `D` ∩ matched ∩ 2023 centroid in
   5-022.06) → `data/standin-ids.csv` (`unique_id`, sorted). Expect **3,146**; a different number fails the
   build with the ids that moved. Then compute the §4.4 figures from the pack and from **live** queries
   (attribute-only, `returnGeometry=false`, the county's fields — public, no book id in any URL) and write
   `data/ledger-live.json`; **parity**: every from × to cell, every subbasin cell and the stand-in table must
   match, or the build fails and names the cells.

### 5.3 Files

```
app/
  index.html            shell, theme tokens, the inline module: header, local strip, rail (ribbon · matrix · balance),
                        map, grip, bench (KPIs · tabs), footer, About, LESA window
  ledger.mjs            the domain: classes + reconciliation, pairs, join, cells, balance, places by centroid, book
                        outcomes, KPIs, evidence objects, re-perform URLs, compare (SR-6), exports — DOM-free,
                        fetch injectable
  lesa.mjs              the LESA model: factor tables, ZOI, point-grid map-unit shares, LE / SA, Table 9 band +
                        subscore test, the worked example as a fixture
  geo.mjs               area-weighted centroid, point-in-polygon (holes, multipolygons),
                        planar acres on a local projection (for the ZOI only)
  layers.mjs            the map spec as ESRI Web Map JSON (drawingInfo per §2.3), pack → GeoJSON, LayerDescriptors
  matrix.mjs            the transition-matrix + comparability-ribbon blocks (and their fallbacks behind a flag)
  server.mjs            zero-dependency static server on :8152 (serves data/pack with Cache-Control)
  build-pack.mjs        §5.2 steps 1–4
  build-standin.mjs     §5.2 step 5
  pdf.mjs               dependency-free PDF writer (continuation pages, never truncated)
  data/                 standin-ids.csv · ledger-live.json · pack/ (generated, never hand-edited)
  map-controls/         VENDORED @strata/map-controls 1.0.4
  test-ledger.mjs       LIVE suite
  test-render.mjs       OFFLINE suite
  drive.mjs             BROWSER suite (headless Chrome over CDP)
  README.md · shots/
```

### 5.4 `ledger.mjs` — the domain

Exports `CLASSES` (frozen order and names, §2.1), `YEARS` (frozen: year, item id, `DataStatus`, epoch — 2014 and
2016 separate), `reconcile(pair)` → `{ idleAsIX: true, ulFolded, note }`, `pairAllowed(from, to)` →
`{ ok, reason }`; `join(fromFields, toFields)` → `{ rows, unmatchedFrom, unmatchedTo }`; `assign(rows,
cobPolygons)` (centroid in polygon; a field in none → *outside every critically overdrafted subbasin*);
`matrix(rows, place, scope, book)` → cells with acres and field counts; `balance(matrix)` (asserts Σ net = 0);
`bookOutcomes(bookIds, rows, unmatched)`; `kpis(state)`; `evidence(figure)` → `{ layers, vintage, method,
computedAt, source, standIn, provisional }`; `reperformUrls(place, pair)`; `compare(previous, current)`;
`toLedgerCsv`, `toFieldCsv`, `toGeoJSON`, `toJson`, `pdfModel`. **Every figure object carries `layers`,
`method`, `vintage`, `computedAt`, `source`, `standIn`, `provisional`** (SR-1, SR-4, SR-6). Forbidden strings
(*clear, no impact, no risk, risk score, stable collateral, market value, appraised value, lost farmland*) are a frozen
list checked by `findForbidden(text)`; the app says *"which survey classed it what, when"*.

### 5.5 `layers.mjs` — the map spec

`operationalLayers` (top first) as §2.4. `fields-to` and `cell-fields` are `FeatureCollection` layers from the
pack with a `uniqueValue` renderer on `ledger_class` (`esriSFSSolid`, alpha 40 / 140 for the cell); `book` an
`esriSFSNull` fill with an `esriSLSDash` outline; `cob` and `county` outline-only with labels; `fmmp-2022` a
`uniqueValue` on `polygon_ty` (**its own legend**, `Z` not drawn); `williamson-2025` a `uniqueValue` on the
normalised `WA_Type`; `easements` `esriSMSSquare` (never `esriSMSPath`). `popupInfo` on the fields (`UniqueID`,
from / to class with raw codes, crop code, acres, subbasin, FMMP, Williamson — the field card). `baseMap` =
`vt-gray-dark`; `initialState.viewpoint` = Madera County's extent.

### 5.6 LESA (`lesa.mjs`)

The six factors and weights of the California LESA Model (§4.8): **LE** = LCC rating (25 %) + Storie rating
(25 %) from the field's map-unit shares (a 30 m point grid over the field or the loaded project polygon, each
point → `mukey` from the soils pack; shares printed; branch irrigated `iccdcd` where the to-year crop map
classes the field as irrigated agriculture, else non-irrigated `niccdcd`, **printed**); **SA** = Project Size
(15 %, from the LCC-class acreage of the site, the manual's table), Water Resources Availability (15 %, the
user's choice of the manual's row, printed; *not assessed* until chosen), Surrounding Agricultural Land (15 %,
share of the ZOI — the site's bounding rectangle grown by ¼ mile, minus the site — in agricultural classes of
the to-year crop map), Surrounding Protected Resource Land (5 %, share of the ZOI under Williamson 2025
contracts or within an easement point's √(`ACRES`) square — **labelled approximate**). Final score, the Table 9
band, and **the subscore test** (40–59: significant only if LE and SA are each ≥ 20; 60–79: significant unless
either is < 20). Every factor row prints its source, its branch and its compute time. The window's last line:
*"The lead agency determines significance — this is the state model's arithmetic."* The worked example (§4.8)
is a fixture the offline suite must reproduce exactly.

### 5.7 The exports

All titled; all carry the not-of-record line, the stand-in line (or *"computed with your book (local)"*), the
pair with each year's `DataStatus`, the reconciliation line and the evidence chip. **Ledger CSV** (UTF-8 BOM):
rows 1–3 = title · not-of-record · comparability; then one row per from × to cell: `place,scope,from_year,
to_year,from_status,to_status,from_class,to_class,acres,fields,share_of_from_class,reconciliation,layer_from,
layer_to,where,method,computed_at,source,query_url`, then the balance rows and the not-comparable line.
**Field CSV**: one row per field (cell or book): `unique_id,label,from_year,from_raw_class,from_crop_code,
from_class,to_year,to_raw_class,to_crop_code,to_class,outcome,not_comparable_reason,acres_to_year,subbasin,
place_rule,fmmp_2022_class,layer_from,layer_to,vintage,licence,computed_at,source`.
**GeoJSON**: the cell's or the book's to-year field polygons with the same properties (geometry is DWR's public
geometry; for a loaded polygon book, the customer's own polygon). **PDF sheet**: cover (title, not-of-record,
stand-in / your book, the pair and reconciliation, the matrix, the map snapshot), the balance, the book table
(every row, continuation pages — never truncated), the layer table (layer · vintage · status · licence ·
method). **LESA PDF**: the factor table with sources and branches, subtotals, score, band, subscore test, the
lead-agency line, the field's map with the ZOI. **JSON**: the full state for a later comparison (#16).
Filenames `ledger-<place>-<from>-<to>-<stand-in|book>-<yyyy-mm-dd>.<ext>` (`-provisional` when a year is).

### 5.8 Local state

Place, pair, scope, selected cell, the loaded book, a previous export, the LESA water choice: **local — not
shared**. Place / pair / scope persist in the URL (no book data). The book and the previous export live in
memory only and are gone on reload; the stand-in is the book again.

### 5.9 Run

`node build-pack.mjs && node build-standin.mjs && node server.mjs` → `http://localhost:8152/`. Suites: `node
test-ledger.mjs` (live) · `node test-render.mjs` (offline) · with the server up, `CDP_PORT=9152 node drive.mjs
8152` (browser). Screenshots via CDP `Page.captureScreenshot`.

### 5.10 Write-back

**None.** Nothing in the question needs a write; every output is an export (the ruling for this app). No
`@strata/auth-arcgis`, no edit path.

---

## 6. Verify the app

| Suite | What it proves |
|---|---|
| **Live** `test-ledger.mjs` | Every §4 contract re-probed: per layer the OID field, `maxRecordCount`, the bound count (Madera fields per year · 21 subbasins · FMMP / Williamson / easements in the envelope) equals the pack manifest; `lastEditDate` / `DataStatus` unchanged since the pack (if moved: *"rebuild the pack"*; **2024 turning Final** is reported as news, not a failure); DWR 2024 Final / 2025 / FMMP 2024 / Williamson 2026 still absent or now present (printed); **§4.4 recomputed live** (matched 9,437; D → IX 4,431; V → D 4,022; YP → D 5,198; IX → D 3,506; by subbasin 2,878 · 1,153 · 400; stand-in 3,146 → IX 89 / 2,878 ac; 2008747 inside 5-022.06); every cell = `ledger-live.json`. **Run on a different day from the pack** and record the gap |
| **Offline** `test-render.mjs` | The shipped modules against a DOM + MapLibre stub and a synthetic pack + the real pack: class on `SYMB_CLASS` (a fixture with `CLASS1='**'` classes correctly); `I`/`X` → `IX`; 2014, 2016 and from ≥ to refused with reasons; a provisional year propagates to every figure; the join counts unmatched as *not comparable*, never *no change*; centroid assignment puts every field in exactly one place (the subbasin rows sum to the county's COB total); a crescent field keeps its outside centroid, flagged; balance Σ net = 0; book outcomes are only the seven values; an unknown id → *not in this place's pack*; every figure carries `layers/method/vintage/computedAt/source/standIn/provisional`; CSV first three rows and columns; forbidden strings absent; FMMP `Z` never counted; FMMP and DWR legends never share an entry; `WA_Type` normalisation (`Non-Prime` → `Nonprime`); **LESA reproduces the worked example exactly** (§4.8) and the subscore test flips a 45.2 to *significant* when SA is set ≥ 20; the runtime never reads a path outside `app/`; pack parity on the snapshot |
| **Browser** `drive.mjs` | First paint with real data; `runMapControlsConformance({ tools: {}, expect: { minLayers: 11, scale: { units: "imperial" } } })`; the rail never overlaps the cluster's bounding box; Esc order (§2.4); two grips + the controls' drawer resize by drag and arrow keys, clamped, `aria-valuenow` following; cell toggle (second click releases everywhere); KPIs re-label on a cell and revert on release; `rowSelect` ⇄ `featureSelect` both ways; light ↔ dark swaps `vt-gray-dark` ↔ `vt-gray`, ink layers re-painted, an explicit pick outranks; contrast re-measured ≥ 4.5:1; **no request to OpenFreeMap**; **a loaded book (ids and polygons) produces zero requests to any host but the app's own origin and the basemap tile hosts, and no request URL or body contains any book id, label or coordinate** (request log, SR-4); Re-run now disabled after a load (no live soil query exists — soils come from the pack); footer and export titles asserted; phone 390 px |
| **Side by side** (EV.21) | The replaced version served read-only on 8153 and this one on 8152, same place and pair: the matrix's four headline cells equal; everything the old one did well (ledger as navigation, ribbon, balance, cell toggle, scoped KPIs, LESA reproducing the worked example, dark default, `vt-gray` pair) present; what was dropped is named with its reason (below); v1 made **6 OpenFreeMap requests**, this one **0** |

**Dropped from v1, with the reason (EV.21 side by side):**

| v1 had | v2 | Why |
|---|---|---|
| Grouped / detailed class toggle (12 detailed classes) | One ledger class set (§4.2) with the raw codes in the field card and CSV | A detailed matrix across 2018 → 2023 mixes the `I`/`X` break into more cells; the ledger classes are what reconcile (SR-6). The raw code is never lost |
| Irrigation and planted-year columns on the field bench | Not shown | `IRR_TYP1PA` is `'*'` on every Madera field (no information); `YR_PLANTED` is absent from the 2018 pack and present on 6,428 of 10,389 fields in 2023 — so it cannot be read on both ends of a pair. A uniform or one-sided column reads as data |
| KPIs: changed acres · share of changed acres · new plantings · perennial net · median field size | KPIs follow the cell and the ledger (§2.6); the balance gives in / out / net per class | v2 KPIs are scoped to the selected cell (§2.6); *new plantings* and *perennial net* are read from the balance rows instead of a separate tile; median field size feeds neither the credit memo nor LESA, so it was ruled out |
| In-map legend with a basin row and a Williamson-non-renewal row | Legend from the controls' Legend (store-driven); basin outline and Williamson (non-commercial badge) as layers | Standard map controls own the legend; Williamson non-renewal became a field-card line, not a KPI (FMMP-differencing KPI dropped for the same SR-6 reason — FMMP and DWR never share a legend) |
| Field-bench tabs on irrigation / perennial age | The field card + LESA window | Same as the columns above |

**Sector checks (SR-1…SR-7).** SR-1: the chip under the matrix carries both years, status, join, class field,
acres rule, centroid rule and compute time, and the reconciliation line sits under the ribbon (as built — not in
the chip); query URLs open; **Re-run now** reports *"re-run:
<n> of <n> cells identical"* (place scope); a forced failure keeps the pack and says so. SR-2: block the 2018
pack file → the ribbon greys 2018 and no cell computes (never zero); a book with a re-delineated id → *not
comparable — field re-delineated*; a subbasin place reads *"(Madera County part)"*. SR-3: footer never
dismissible; export titles; no value or price anywhere. SR-4: the line visible; the request-log assertion for
ids and for polygons; the stand-in badge on header, layer, legend, table and figures. SR-5: licence tag on
every layer row. SR-6: 2014 refused with the reason; a 2018 → 2024 pair badges *provisional* on every figure
and the filename; loading an exported JSON with 2024 edited to "Final" → *"not comparable — 2024 was
Final then, Provisional now"* (the reverse — an export made while 2024 was Provisional, read after DWR finalises it —
says *"2024 was Provisional then, Final now"*, as §2.0 SR-6). SR-7: the About names each standard and the clause each export serves.

**Demo path (browser, scripted, real clicks).** (1) Open → *Madera County · 2018 → 2023 · scope place*; the
ribbon's break note and provisional hatch; the stand-in badge; the matrix's matched-fields count = 9,437.
(2) Click the cell **D → IX** → *4,431 ac*, KPIs re-labelled, the map shows only those fields; place →
**5-022.06 Madera (Madera County part)** → *2,878 ac* and *2.5 %*; scope → **book** → *"Of 3,146 orchard fields
in 2018, 89 (2,878 ac, 2.5 %) were idle or unclassified in 2023 · 2,995 still orchard (112,405 ac)"*; click the
largest idle field (`2007893`, 182.71 ac) → the map flashes it, the card shows both years with raw codes. (3) Export ▾ → the
four files exist, carry the credit-memo title and the stand-in line; the field CSV has 3,146 rows and 89 with
`outcome=idle or unclassified`; LESA for this field ▸ → the scorecard computes from the pack and its PDF
carries the lead-agency line. Screenshots of each moment in dark and light are **looked at** before the gate,
plus `vt-gray-dark` against `osm-dark` with the cell selected.

### 6.1 As built — final counts and honest limits (EV.22, 2026-11-16)

| Suite | Result | Run |
|---|---|---|
| Live `test-ledger.mjs` | **174 / 0** — 84 requests, 0 retries, 88.5 s; pack built 2026-11-15T18:45Z → run 2026-11-16T06:55Z (1 UTC day, 12.2 h); §4.4 recomputed live = recipe (matched 9,437 · D → IX 4,431 · stand-in 3,146 → IX 89 / 2,878 ac); county re-run 68 of 68 cells identical; field CSV 3,146 rows; PDF fields table never truncated | 2026-11-16 |
| Offline `test-render.mjs` | **486 / 0** (93.8 s, zero network; every connection fired) | 2026-11-16 |
| Browser `drive.mjs` | **318 / 0**, including map-controls conformance **25 / 0**; first paint 7.3 s; 1,769 requests, **0 OpenFreeMap**, no foreign host, 0 console errors; one forgiven blip (VersaTiles sprite `ERR_CONNECTION_RESET`) | 2026-11-16 |
| Side by side `side-by-side.mjs` | **15 / 0** — v1 (archive, read-only on 8153) = v2 (8152) on D → IX 4,431 · V → D 4,022 · YP → D 5,198 · IX → D 3,506 · matched 9,437; LESA 45.2 + 54.17 exact; archive unchanged; v1 made 6 OpenFreeMap requests, v2 0 | 2026-11-16 |
| `check-drift` | **OK** — 1.0.4, 40 files identical to the current build | 2026-11-16 |

**Total 993 assertions, 993 passed.** **Screenshots looked at (EV.22):** book lead dark (5-022.06, book scope,
the lead line word for word, D → IX cell 2,878, stand-in badge), first screen light (Madera County, 9,437,
4,971 ac net into idle, 1,744 not comparable), phone 390 first screen (title + three control rows).

**Honest limits.** At the default 460 px rail the matrix's Σ column is cut off and reached by horizontal scroll
(or by widening the rail). On the phone a tile-failure toast (*"A map tile request failed — the network, not
the ledger"*) can sit over the evidence chip until it times out. The CARTO `non-commercial` tag is not asserted
in the gallery text. Soils are pack-only — there is no live soil query. 2024 is still Provisional; the live
suite reports it turning Final as news.

## 7. Harvest — gaps into `strata/docs/troubleshooting.md`

- **Join a field to one place by its centroid.** Intersecting a subbasin counts a straddling field in both
  (87 ac counted twice in this county); a centroid makes the place rows sum to the county.
- **A class that appears mid-series is a methodology break, not a trend.** DWR's `I` (idle) exists from 2021;
  before, idle sits inside `X`. Reconcile to `I + X` for every pair and show the raw codes.
- **A failed join is not "no change".** A field re-delineated between surveys has no partner; say *not
  comparable*.
- **A filter by a customer's ids is a disclosure.** A `where UniqueID IN (…)` to a public service tells it
  which fields a lender holds — pack the place instead and join locally.
- **Never sum FMMP's urban-and-built-up ledger** (multipart rows carry the whole polygon's acreage) and
  **never share a legend between DWR and FMMP** (`D` is orchard in one, urban in the other).
- **Library gaps:** no transition-matrix / crosstab widget; no comparability-ribbon (vintage series with
  breaks); `weighted-overlay` has no threshold-plus-subscore verdict; no `clear`-on-reselect convention; `kpi`
  cannot scope to a selection without the publisher hand-rolling it (§2.8).

## 8. Sources

Every source below is (or, after the next inventory merge, will be) recorded in
`.private/data_sources/data_sources_ca.md` or `data_sources_national.md`:

- D1 / D2 DWR Statewide Crop Mapping 2018–2024 (item-id URLs; 2016 named, not bound) — `data_sources_ca.md` § "DWR Statewide Crop
  Mapping (i15, by AGOL item id)".
- D3 DWR critically overdrafted basins — `data_sources_ca.md` § "DWR critically overdrafted basins (i08)".
- D4 CA Counties — `data_sources_ca.md` § "Marketing — Catchment & Market Share — [MKT]" (Catchment frame).
- D5 DOC California Important Farmland 2022 — `data_sources_ca.md` § "DOC California Important Farmland
  (FMMP) by cycle".
- D6 DOC Williamson Act Enrollment 2025 (layer 9) — `data_sources_ca.md` § "DOC Williamson Act Enrollment".
- D7 DOC Ag Conservation Easements — `data_sources_ca.md` § "DOC Ag Conservation Easements (points)".
- D8 USDA NRCS Soil Data Access (SSURGO) — `data_sources_national.md` § "USDA NRCS Soil Data Access (SSURGO)".
- Not bound: FMMP urban-and-built-up ledger; FMMP 2024; DWR 2014; Living Atlas soils / farmland class; NASS
  Quick Stats; the open parcel layer; IO / NLCD land cover; CAL FIRE vegetation; GSAs — the same sections,
  marked gated or not bound.
- Standards read 2026-11-15: Interagency Appraisal and Evaluation Guidelines (2010) §XIV, §XVII · 12 CFR
  614.4265 and 614.4260 (§4.9) · CEQA Guidelines Appendix G §II · California LESA Model Instruction Manual
  (CDC 1997) (§4.8) · Gov. Code §65570 · Bulletin 118 (§4.5).
- Benchmarks read 2026-11-15: as listed in §1.4.
- Build and design: `recipes/README.md` · `recipes/COMPONENT-MANIFEST.md` §3, §3b, §4, §6c, §10 ·
  `strata/docs/guide/app-design.md` · `strata/docs/guide/building-apps.md` · `strata/docs/guide/map-controls.md` ·
  `strata/docs/troubleshooting.md` · `strata/packages/map-controls/README.md`.
