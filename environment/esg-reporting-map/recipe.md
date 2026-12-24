# Recipe — ESG Reporting Map (Environment)

> **State: RECIPE COMPLETE (2026-11-12, parts EV.05 §1 + EV.06 §2–§8).** Buildable. Self-contained: it reads only
> `strata/`, `recipes/`, `WebMaps/`, `.claude/` and `.private/data_sources/data_sources_*.md`.
> `Template: exhibit-slides`. Port **8150**.

## 1. Study

### 1.0 The question in one line

*For each location-dependent datapoint in our sustainability statement: what is the figure, which sites make
it, which layers were checked and which were not, and can the assurer re-perform it?*

- **Decision it drives:** per datapoint — **use as-is · use with limitation · not reportable from open layers**.
  Made by the **sustainability reporting lead** at a non-bank corporate filer (industrial or life-science REIT,
  homebuilder, manufacturer, consumer-goods company) with a California SB 253 duty and, for an EU arm, CSRD
  from FY2027–28. The CFO or Chief Sustainability Officer signs the statement; the assurer re-performs it.
  Banks are not the persona — bank climate disclosure is another category's app.
- **Unit:** the **disclosure figure** (an aggregate over the portfolio, with its site list), never the site.
- **Template:** `exhibit-slides` ("assurance walkthrough") — one slide per datapoint: a saved map state plus a
  caption card with the figure, the four-state breakdown, the layers checked and not checked, the evidence
  chip and the re-perform list.

### 1.1 Sibling collisions (standalone prose)

The category's **screening app** answers TNFD's Locate step one location at a time: a table of locations
against the five sensitive-location criteria, a "meets at least *k* criteria" priority filter, and a
carry-to-Evaluate tick. This app has **none of those**. It may print **one** biodiversity figure computed with
the same four-state classifier, as an aggregate with its site list, but it never shows per-criterion answers,
never ranks locations and never builds a priority list.

The category's **farmland app** owns the class-to-class transition matrix and the vintage ribbon. This app
never computes land-use change. If a datapoint needs one, the slide says "land-use change — not computed
here".

Elsewhere, a **bank climate-disclosure app** owns a scroll narrative with a sticky "x of y evidenced" counter.
A **listed-company resilience app** owns an accumulating claims tray and sketch-select. An
**exposure-scoring app** and a **property-hazard app** own return-period steppers and hazard scores. None of
these devices appears here. Each slide carries its own state, the datapoints are a fixed list from the
frameworks (not an argument the user assembles), and a hazard slide (one at most) counts sites *in* a
published zone with its vintage. It never scores.

### 1.2 What the standards actually ask — read, clause by clause

Read on 2026-11-12 from EFRAG's Knowledge Hub, *2026 Revised ESRS — Technical Advice* (dated 30 Nov 2025,
marked current). The Commission adopted the revised ESRS delegated act on 3 Jul 2026, and it applies from
FY2027. The adopted paragraph numbers must be re-checked against the Official Journal text before a slide
cites them: the numbers below are EFRAG's.

| Datapoint | Clause (EFRAG 2026 numbering) | What it literally asks | What this app can supply | Default decision |
|---|---|---|---|---|
| **E4 — sites in or near biodiversity-sensitive areas** | E4-2 ¶12(b) (from amended ¶24(a)); E4-5 ¶18(a)–(c); AR 5, AR 8 | ¶18: *"the locations in its own operations"* to which material impacts relate and, *"for those locations, a list of biodiversity-sensitive area(s) (name and type)"*. AR 5: "near" is the site's **area of influence**, set with **buffer distances** for the activity type. AR 8: sites **may be grouped** by shared sensitive area or regional cluster | The **site list plus the named areas** (name and type) each site is in or near, the buffer used, and a count as a summary. The figure is a list first, a number second | **with limitation**: KBAs are a paid register (IBAT), never fetched, so they are always on the "not checked" list |
| **E3 — areas with water stress** | E3-1 ¶10; E3-4 ¶15(b); AR 1–2 | ¶15(b): total **water consumption** in areas with water stress (m³). AR 2 sets thresholds: WRI **baseline water stress "High" or above (40–80 %)**, baseline water depletion 50–75 %, Brauman depletion, EEA WEI+ ≥ 40 %, assessed at least at basin level. ¶10: a fact if sites in water-stressed areas are not covered by policy | **Which sites lie in areas with water stress** under the named WRI threshold and basin layer. **The m³ is the client's own meter data — never computed here** | **with limitation** (sites only; consumption comes from the client's inventory) |
| **S3 — affected communities** | No location-in-area datapoint in revised S3 | Impacts on affected communities, by material topic | Sites in a CalEnviroScreen 4.0 tract at or above the 75th percentile, as **context** for the community-impact narrative | **with limitation** — CES is a California screening index, not an ESRS metric |
| **E1 / IFRS S2 — physical hazard** (one slide at most) | Context only | Physical-risk exposure is a climate-risk narrative item | Sites **in** a published hazard zone (FHSZ) with its vintage; never a score | **with limitation**; never the lead |

**Other frameworks named, not led on:**
- **GRI 101 Biodiversity 2024** (effective 1 Jan 2026) replaces GRI 304. Per the GSSB's final-draft notes it
  dropped the site-coordinates requirement, renamed "high biodiversity value" to "ecologically sensitive
  area" and aligned the site disclosures with TNFD. This is a cross-reference only (read from secondary
  sources; the PDF was not opened).
- **TNFD** core metrics: a cross-reference. TNFD Locate itself belongs to the screening app.
- **SB 253:** Scope 1/2 reports due 2026-11-10. The Ninth Circuit upheld Scope 1/2 on 2026-11-09 and
  enjoined Scope 3 and SB 261. This is context for *why the filer has an assurer*, never a filing. **SB 261
  is not led on.**
- **GHG Protocol:** named only to say that **no emissions are computed**.

**What changed from what we assumed (finding):** the revised E4 asks for **locations and named areas**, not
a count. Set 1 (2023) asked for a number and area of sites. A slide that prints only "9 of 15" answers the
old standard. The E4 slide must therefore list the sites and, for each one, the sensitive area's **name and
type** (PAD-US / CPAD unit name + GAP status, critical-habitat species, ACE rank). §3 binds the name fields
at EV.06. The buffer must be shown as **the area-of-influence choice** the filer makes (0.5 · 1 · 2 km). It is
not "the" definition of near.

### 1.3 The stand-in portfolio and the new number (the demo's aha)

**Ruled 2026-11-12 (EV.04 gate):** the stand-in is **one real GHGRP reporter's California facilities, the
15 facilities whose parent is Waste Management (EPA GHGRP, reporting year 2023)**, labelled *"stand-in: a
public facility list plays your portfolio — load your own register to replace it"*. It is a public record of
facilities with coordinates (constraint 7: seeded, public, filtered to California, labelled). It is not a
target buyer and not the persona's company. No LA/IE REIT or homebuilder reports to GHGRP, so no stand-in
matches the persona.

**Consequence for the market:** the 15 facilities span **8 counties statewide** (Los Angeles 4 · Alameda 3 ·
Santa Clara 2 · Shasta 2 · Riverside 1 · Marin 1 · Kings 1 · Ventura 1). Five of them are in LA + Inland
Empire. **The demo region moves from LA + IE to California statewide.** The home view frames the state, and
LA + IE stays the persona's home in the prose. The market is where the data is verifiable, not necessarily
where the buyer is.

**Measured 2026-11-12 (EV.04, from the sector probe log; re-probed at EV.06).** Method: per site, per layer,
`in` = the point intersects; `near` = within 1,000 m straight-line; otherwise `not in`; a failed query =
`not assessed`.

| Slide | Layers checked | Result (M = 15) |
|---|---|---|
| **E4 biodiversity-sensitive** | PAD-US 4.1 fee GAP 1–2 · CPAD GAP 1–2 acres · USFWS critical habitat · CDFW ACE terrestrial rank 5 | **in 5 · near (≤ 1 km) 4 · not in the mapped layers 6 · not assessed 0 → 9 of 15 in or near** |
| **E4 wetlands row** — ruled **in-only** | USFWS NWI (now queryable per site) | **in 0 of 15.** At 1 km all 15 are near, so the "near" count does not discriminate. The ruling drops it: the row counts intersects only and says so |
| **S3 communities** | CalEnviroScreen 4.0 ≥ 75th percentile | **5 of 15** |
| E3 water | WRI Aqueduct 4.0 baseline water stress ≥ High (CC BY 4.0) | **7 of 15** (all "Extremely High"), measured at recipe time (§4.7) |
| E1 hazard (one) | FHSZ SRA-2023 + LRA-2025 | **9 of 15** in an FHSZ (High or Very High 8), §4.7 |

**The new number:** *"9 of 15 sites are in or within 1 km of a biodiversity-sensitive area: here are the 9,
the named area each touches, and the 6 that are not in the four mapped layers. Key Biodiversity Areas were
**not checked** (paid register), so the figure goes in with a stated limitation. Every count re-performs from
its query URL."*

No benchmark gives this answer as one re-performable object: the figure, its site list with named areas, the
checked / not-checked split and the use-with-limitation decision together. The demo story's old premise ("K
are `not assessed` because NWI is not queryable") **no longer holds**: NWI answers per site, so not
assessed = 0. The SR-2 moment moves to **"not in the mapped layers 6 + KBAs not checked → with limitation"**.
That is more honest, and it is the decision the reporting lead actually takes to the assurer.

### 1.4 Reference solutions — read, not named (2026-11-12)

| Product | What it does (read) | What it does not do that this app does | Coexist |
|---|---|---|---|
| **IBAT** (ibat-alliance.org/pricing, read) | Paid screening against WDPA, KBAs and the IUCN Red List: proximity reports ($750 a site PAYG; 10 for $5,000 Basic), **Multi-site reports** (3 in Pro $15,000; up to 1,000 sites for $5,000 PAYG), GIS downloads; non-commercial data use free only for NGOs and research. The page does not state the report contents or whether results may be shared | A per-run, licensed report. It is not a re-performable query against public registers, carries no checked / not-checked split, and is not organised by disclosure datapoint | KBAs and WDPA are **the customer's own input** (SR-5). This app names them as "not checked" and never fetches them |
| **WWF Biodiversity Risk Filter** (riskfilter.org, read) | Free corporate and portfolio screening on "70 different indicators"; physical, regulatory and reputational risk scores; the Assess module needs registration and an upload; partnered with MSCI since Nov 2024 | Scores, not a disclosure figure. The page shows no per-site layer version or method, and the client's list is uploaded to a third party | A score from it can sit in the filer's narrative. This app keeps the list on the client's machine (SR-4) |
| **Watershed** (watershed.com blog "CSRD, TNFD, nature", 2024-03-19, read) | The carbon / ESG data platform. Its nature page is guidance ("map sites… sensitive locations") with no map product described; Persefoni, Workiva and Sweep are the same class (CATEGORY roster: not map-first) | No location evidence. The platform holds the numbers and is the record | **They are the record (SR-3)**: this app's evidence sheet is what their datapoint links to |
| **LandGriffon** (Vizzuality, landgriffon.com, read) | Agricultural supply-chain impact: sourcing mapped at five levels (country → farm), "transparent, repeatable, and auditable", ESRS / EUDR / SBTN / TNFD alignment; a public GitHub repo | Commodity sourcing, landscape-level impact modelling. It does not cover own-operation sites or the four-state answer | Different scope (supply chain, modelled). This app models nothing |
| **EFRAG's own guidance** (E4 AR 5 / AR 8) | Lets the filer set buffers per activity type and group sites by area | — | The app makes the filer's buffer choice explicit and exportable |
| Esri ArcGIS (Living Atlas) | The incumbent estate where consultants build these maps | A map in a consultant's PDF is not re-performable by the assurer | Coexistence: the evidence sheet's query URLs work from ArcGIS too |

Not opened: GFW Pro (the page rendered empty), the Persefoni / Workiva nature pages, the GRI 101 PDF.

### 1.5 Honest scope (constraint 7 · SR-2 · SR-3)

- **Read-only.** The site register, buffer choice, per-datapoint decision and pinned layer versions are
  local, labelled "local — not shared", and exported as the evidence sheet (CSV + GeoJSON of counted sites
  + PDF) titled "evidence for the sustainability statement". There is no shared write and no write-back: the
  question needs none. The write rule is answered.
- **Not:** a sustainability statement, an assurance opinion, a GHG inventory, an SB 253 / SB 261 filing, a
  TNFD disclosure of record, a hazard score, a wetland jurisdictional determination. **No emissions and no
  water consumption are computed:** E3's m³ comes from the client.
- **Absence:** four states only. The E4 slide always lists KBAs (paid) and, unless EV.06 binds it, CNDDB
  occurrences (generalised, SR-8) as **not checked**. NWI counts intersects only (ruling). The words "clear"
  and "no impact" never appear.
- **Licence:** PAD-US public domain · CNDDB / ACE CC BY · Aqueduct CC BY 4.0 · **CPAD / CCED carry no open
  licence**, so check the calands.org terms before a commercial demo (CPAD is in the E4 headline). WDPA is
  not used.
- **Market:** US-California statewide (ruled above). **English only.** A second-language audience is out of
  scope.

### 1.6 Verdict

**The pick holds, and two things reshape the design (for EV.06).** (1) The E4 slide is a **site list with
named sensitive areas**, the count a summary, because revised ESRS E4 ¶18 asks for locations plus area name
and type. (2) The SR-2 moment is **"not in the mapped layers + KBAs not checked → use with limitation"**, not
"NWI not assessed". The demo region becomes statewide (stand-in ruled 2026-11-12). Nothing invalidates the
pick.

### 1.7 Resolved at recipe time (2026-11-12, re-probed)

- **Name and type fields bound** per E4 layer (§3): PAD-US `Unit_Nm` + `Des_Tp` + `GAP_Sts`; CPAD `UNIT_NAME` +
  `AGNCY_NAME`; critical habitat `comname` + `listing_status` + `pubdate`; ACE `Hex_ID` + `BioRankEco` + `Eco_Name`.
- **CNDDB stays out of the E4 classifier.** The public layer is generalised by CDFW to the 7.5-minute quad
  (about 150 km²), so "the site's quad holds a tracked element" is true almost everywhere and does not
  discriminate. The site popup shows the quad name as context, labelled "generalised by CDFW". The E4 slide
  lists **CNDDB occurrences as not checked** (the occurrence polygons are a subscription product).
- **CPAD / CCED terms.** calands.org (home, *Get CPAD / CCED Data*, site map) publishes **no licence or terms
  of use**: only "© 2026 GreenInfo Network". The CDFW item carries a State disclaimer only. CPAD is therefore
  tagged **"own terms — no licence published"**. It **does not carry the headline**: without CPAD the E4
  figure is identical (in 5 · near 4 · not in 6, §4.7), so CPAD is shown as a named-area source and the
  caption says the figure holds without it.
- **E3 and E1 measured** (§4.7): **7 of 15** sites lie in a WRI Aqueduct 4.0 basin with baseline water stress
  High or above (all 7 "Extremely High (> 80 %)"). **9 of 15** lie in a Fire Hazard Severity Zone (SRA 2023
  or LRA 2025), 8 of them High or Very High.
- **Re-probe gap.** Today's probe ran at 11:44 local, against 10:24 (EV.03) and 10:45 (EV.04): the same day,
  not another day. Every count was identical. The build re-probes (§5, §6 live suite), and the first build
  session runs on a later date.
- **Adopted ESRS paragraph numbers** were not re-checked against the Official Journal text. The slides cite the
  datapoint names, not the paragraph numbers, until the build confirms them (§2.6).

---

## 2. UI design spec

`Template: exhibit-slides` — Exhibit / Briefing Slides ("assurance walkthrough"). Family: **presentation /
slides** — one full-width map plus presentation chrome (slide dots, ‹ › arrows, a big caption card). Each
slide is a **saved map state** (layer visibility, `definitionExpression` on the site layer, viewpoint, an
optional open popup). Light theme by default: an assurer's walkthrough, often printed. The §6 screenshots
confirm it against dark.

**The signature loop.** Slide dots ‹ › step through the **datapoints** (Portfolio → E4 → E3 → S3 → E1 →
Decisions). Each slide applies its saved map state: the counted sites coloured by state, the layers that
evidence it switched on, the rest off. The caption card carries **the figure, the four-state breakdown, the
layers checked and not checked, and the evidence chip**. Click a site (on the map or in the caption's site
list) and a popup shows that site's per-layer answer with the **named areas**. **Re-perform ▸** opens the
query list. The local **decision** (use as-is · use with limitation · not reportable from open layers) is
set per slide. **Export** writes the evidence sheet.

**The three demo moments this must make possible.**
1. *Orient* — the app opens on the **Portfolio** slide: the state of California, the 15 stand-in sites as
   points (badge *"stand-in: a public facility list plays your portfolio — load your own register to replace
   it"*), the caption "15 sites · 8 counties · EPA GHGRP reporting year 2023", and the slide dots naming the
   datapoints: E4 · E3 · S3 · E1 · Decisions.
2. *The aha* — the **E4** slide. The caption reads **"9 of 15 sites are in or within 1 km of a
   biodiversity-sensitive area — in 5 · near (≤ 1 km, straight-line) 4 · not in the mapped layers 6 · not
   assessed 0"**, then the site list with each named area (e.g. *Kirby Canyon — in: critical habitat,
   California red-legged frog (Threatened, 2010-03-17)*). The not-checked line reads *"Key Biodiversity Areas
   (paid register) · CNDDB occurrences (subscription; public data generalised to quads) — not checked"* and
   the decision defaults to **use with limitation**. Re-perform ▸ lists 15 × 4 query URLs, and **Re-run now**
   re-queries the public services for the stand-in and reports *"re-performed 60 of 60 — identical"*.
3. *The export* — on the **Decisions** slide: five datapoints, each with its decision. **Export ▸** writes
   CSV + GeoJSON (counted sites) + a PDF titled *"Evidence for the sustainability statement — for the
   assurer (stand-in portfolio)"*.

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

**The sector rules, as this app binds them (SR-1…SR-8).**

| Rule | The rule here | On screen | In every export |
|---|---|---|---|
| **SR-1 Re-performable evidence** (the protagonist) | Every figure object carries `layers` (service URL + layer id + the `where`), `vintage` (per layer, §3), `method` (point intersect · straight-line distance *n* m, ArcGIS `distance`/`units=esriSRUnit_Meter` semantics), `computedAt`, and `source` (`local layer pack` with its build time, or `live query` with its fetch time). **Re-perform ▸** lists, per layer, the public query a reviewer can run (one URL per site), and for the stand-in **Re-run now** re-queries live and compares, site by site. A failed live fetch keeps the pack result and says *"live re-run failed at 14:02 — showing the layer pack built 2026-…"* | The evidence chip under every figure: *"4 layers · intersect / ≤ 1 km straight-line · PAD-US 4.1 (2025) · CPAD June 2026 · USFWS critical habitat (edited 2026-10-21) · ACE 3 (2024-07-30) · computed 11:52 from the layer pack built …"* | One evidence block per datapoint: figure, four-state counts, site ids, layers + ids + `where`, vintage, licence, the query URL per site per layer, compute time, source |
| **SR-2 Absence is not clearance** | Each figure states **in · near (≤ *n* km) · not in the mapped layers · not assessed** and the layers **not checked**. "Use with limitation" is pre-selected whenever **not assessed > 0** or a not-checked list is non-empty (on E4 it always is: KBAs). A site outside a layer's coverage, or whose layer did not load, is `not assessed`, never `not in` | Four-state legend; `not assessed` drawn hatched; the not-checked line on every caption and in every popup | `state` column with exactly the four values; `layers_not_checked` column; no column or cell says "clear" |
| **SR-3 Not of record** | *"Evidence for your sustainability statement — the statement and its assurer are the record."* Not a statement, not an assurance opinion, not a GHG inventory, not an SB 253 / SB 261 filing, not a TNFD disclosure, not a hazard score, not a wetland determination | Persistent footer, never dismissible | Export titles *"Evidence for the sustainability statement"*; the first CSV row; the PDF footer |
| **SR-4 Sites stay inside** | The customer's register (CSV with `site_id,name,lat,lon`, or GeoJSON points) is parsed in the browser and classified **locally against the layer pack** that `server.mjs` serves from its own disk (same origin, the deployer's machine). **No request carrying a site row, or a coordinate derived from one, leaves for a third party.** Consequences, stated on screen: NWI is not in the pack (38.6 M polygons) and a per-site NWI query would send the coordinates to USFWS, so for a loaded register the **wetlands row is `not assessed`** with that reason. **Re-run now** is disabled for a loaded register (*"would send your coordinates to public services — the URLs are listed for your assurer to run"*). The stand-in's coordinates are already public (EPA), so its NWI row and its live re-run are allowed | *"Your site list stays on this machine — nothing you load is sent anywhere"*; the stand-in badge on the layer, legend, caption and every derived figure | Filename `…-stand-in-…` while the stand-in is loaded; header line *"computed with your site register (local)"* once a file is loaded |
| **SR-5 Licence per layer** | A licence tag on every layer row and in the evidence sheet (§3). **WDPA is not used** (non-commercial). KBAs and the IUCN Red List are named as the customer's own input, never fetched. CPAD is "own terms — no licence published": it is shown and named, and the caption states the E4 figure **without** it (identical today); if the two ever differ, the headline uses the figure without CPAD and the CPAD-inclusive figure is a second line | Licence tag per layer row; *"figure holds without CPAD"* on the E4 chip | `licence` column per layer; the "without CPAD" figure in the E4 block |
| **SR-6 Comparable vintages** | **Compare with last year** loads a previous evidence sheet (the app's own JSON export) and shows a change only for a datapoint whose layers and vintages **all** match. Otherwise: *"not comparable — layer version changed: <layer> <old> → <new>"* | Comparison line on each caption when a previous sheet is loaded | `previous_figure`, `comparable` (yes/no) and `comparability_note` columns |
| **SR-7 Standards spoken** | ESRS E4 (sites in or near biodiversity-sensitive areas: locations + area name and type), ESRS E3 (water stress, WRI ≥ High), ESRS S3 (context), E1 / IFRS S2 (one physical-hazard slide, context), SB 253 status as context (Scope 1/2 upheld 2026-11-09; Scope 3 and SB 261 enjoined — not led on), TNFD core metrics as a cross-reference, GRI 101 (2024) as a cross-reference, GHG Protocol named only to say **no emissions are computed** | Each caption names its datapoint; the About lists the frameworks and the date read | Each block names the datapoint it is evidence for |
| **SR-8 Sensitive species generalised** | CNDDB is shown only at CDFW's quad generalisation, as the quad name in the popup, never as a point, never zoomed to, never in a figure | *"generalised by CDFW to the 7.5-minute quad"* beside it | Quad code and name only; no coordinates on any species row |

**Sibling devices this app must not carry.** The category's screening app answers TNFD Locate one location
at a time: a table of locations against five criteria, a "meets at least *k*" filter and a carry-to-Evaluate
tick. **None of these appears here.** There is no table of sites × criteria (the caption's site list names the
sites counted in **one** datapoint), no ranking and no priority list. The category's farmland app owns the
class-to-class matrix and the vintage ribbon: no land-use change is computed here, and a slide that would
need it says "land-use change — not computed here". A bank climate-disclosure app elsewhere owns a scrolling
narrative with a sticky "x of y evidenced" counter: these slides are stepped, not scrolled, and there is no
completeness counter. A listed-company resilience app owns an accumulating claims tray and sketch-select:
nothing accumulates here, and there is no drawing. Exposure-scoring and property-hazard apps own
return-period steppers and hazard scores: the one hazard slide counts sites **in** a published zone and never
scores. A stat strip that recomputes on pan is barred: a disclosure figure never moves with the view.

### 2.1 The skeleton

**Desktop (≥ 1280 px).** The map fills the width under a one-row header. The standard cluster sits top-right
inside the map. The caption card docks bottom-left (opens at 460 px wide; 360–720 px, resizable; its site
list scrolls inside it). The slide dots and ‹ › arrows sit bottom-centre and never cover the cluster or the
card. The Layers / Basemap drawer opens beside the cluster, one at a time. The Re-perform panel opens as a
right-hand drawer (opens at 520 px; 400–800 px, resizable) and closes on Esc.

```
┌ HEADER: ESG Reporting Map · portfolio ▾ (stand-in: WM, 15 sites · load your register) · near [0.5][1][2] km ·
│         compare with last year ▸ · [Export ▾] · ◐                                                                       ┐
│ "local — not shared" · "Your site list stays on this machine — nothing you load is sent anywhere" · [stand-in] badge     │
├ MAP (full width) ────────────────────────────────────────────────────────────────────────────── ┌ map-controls ──┐ ┤
│                                                                                                  │ + − ⌂ │ ☰ ▦ ◧ ⛶ │ │
│   counted sites by state: ● in · ◐ near · ○ not in mapped layers · ▨ not assessed (hatched)      └────────────────┘ │
│   the slide's evidence layers on (faint fills); the rest off                                                         │
│ ┌ CAPTION CARD (460 px, resizable) ─────────────────────────────┐                                                   │
│ │ ESRS E4 · sites in or near biodiversity-sensitive areas        │                                                   │
│ │ 9 of 15 in or within 1 km                                      │                                                   │
│ │ in 5 · near (≤ 1 km, straight-line) 4 · not in mapped 6 · n/a 0 │                                                  │
│ │ ─ sites ─────────────────────────────────────────────────────  │                                                   │
│ │ ● El Sobrante LF (Riverside) — in: ACE rank 5 hex 59015 …      │                                                   │
│ │ ● Kirby Canyon (Santa Clara) — in: crit. habitat, Calif. red-… │                                                   │
│ │ … +7 more ▾                                                    │                                                   │
│ │ wetlands (NWI, intersect only): in 0 of 15                     │                                                   │
│ │ checked: PAD-US 4.1 GAP 1–2 · CPAD GAP 1–2 · USFWS crit. hab. · ACE 3 rank 5                                      │
│ │ not checked: Key Biodiversity Areas (paid) · CNDDB occurrences (subscription)                                     │
│ │ [evidence chip] · figure holds without CPAD · [Re-perform ▸]                                                       │
│ │ decision: ( ) as-is  (●) with limitation  ( ) not reportable   local — not shared                                 │
│ └────────────────────────────────────────────────────────────────┘          ‹  ○ ● ○ ○ ○ ○  ›   E4 · 2 of 6   scale ▭ │
├──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┤
│ FOOTER: Evidence for your sustainability statement — the statement and its assurer are the record.                     │
└ STATUS (transient only: "re-performed 60 of 60 — identical" · "live re-run failed — showing the layer pack") ─────────┘
```

**Phone (≤ 640 px).** The header wraps to two rows (portfolio ▾ and near stay on row 1). The local and
site-list lines and the footer wrap and are never hidden. The map takes 55 vh with the cluster top-right. The
caption card becomes a bottom sheet (rows ≥ 44 px, decision radios ≥ 44 px), and the slide dots sit above it
at ≥ 44 px each. Re-perform opens full screen.

**The six slides (saved states).**

| # | Slide | Map state | Caption |
|---|---|---|---|
| 0 | **Portfolio** | All sites, neutral marker; counties outline; every evidence layer off; viewpoint = the sites' extent padded (California for the stand-in) | "15 sites · 8 counties · source EPA GHGRP RY2023 (stand-in)"; the datapoint list; the stand-in badge; *load your register* |
| 1 | **E4 — biodiversity-sensitive areas** | Sites coloured by E4 state; PAD-US GAP 1–2, CPAD GAP 1–2, critical habitat (final), ACE rank 5 on at alpha ≤ 50/255; NWI off (drawn only on demand, zoom ≥ 12) | §2 moment 2 text; the site list with named areas; wetlands line; checked / not-checked; chip; decision default **with limitation** |
| 2 | **E3 — water stress** | Sites coloured by E3 state (in / not in / not assessed); Aqueduct basins (`bws_cat` ≥ 3) on | "7 of 15 sites in a basin with baseline water stress High or above (WRI Aqueduct 4.0) — all 7 Extremely High (> 80 %)"; *"Water consumption (m³) comes from your own inventory — not computed here"*; decision default **with limitation** |
| 3 | **S3 — affected communities (context)** | Sites coloured by S3 state; CalEnviroScreen 4.0 tracts ≥ 75th percentile on | "5 of 15 sites in a census tract at or above the 75th percentile of CalEnviroScreen 4.0"; *"context for the community-impact narrative — CES is a California screening index, not an ESRS metric"*; default **with limitation** |
| 4 | **E1 — physical hazard: wildfire (context, one slide)** | Sites coloured by E1 state; FHSZ SRA 2023 + LRA 2025 (FHSZ ≥ 1) on | "9 of 15 sites in a Fire Hazard Severity Zone — High or Very High 8 · Moderate 1"; *"in a published zone, not a score"*; SRA map dated 2023-09-29 / LRA map dated 2025-03-24; default **with limitation** |
| 5 | **Decisions** | All sites; every evidence layer off | Five rows (E4 · E4 wetlands · E3 · S3 · E1), each with figure, decision and the not-checked count; **Export ▸**; "local — not shared" |

The datapoint list is **fixed** (from the frameworks). The user cannot add, reorder or remove slides.

### 2.2 The `AppLayout` sketch (for the record — the build ships the house vanilla pattern, §5)

```jsonc
{
  "version": "1",
  "theme": { "$ref": "§2.3 ThemeSpec" },
  "pages": [{
    "id": "walkthrough", "type": "fixed",
    "header": { "kind": "flow-row", "children": [
      { "kind": "widget", "widget": { "id": "title", "type": "text", "props": { "as": "h1", "content": "ESG Reporting Map" } } },
      { "kind": "widget", "widget": { "id": "register", "type": "upload", "props": { "title": "Your site register (replaces the stand-in)", "mapping": { "id": "site_id", "label": "name", "lat": "lat", "lon": "lon" } } } },
      { "kind": "widget", "widget": { "id": "near", "type": "filter", "props": { "label": "Near (straight-line)", "options": ["0.5 km", "1 km", "2 km"], "multiple": false } } },
      { "kind": "widget", "widget": { "id": "previous", "type": "upload", "props": { "title": "Compare with last year (evidence sheet JSON)" } } },
      { "kind": "widget", "widget": { "id": "export", "type": "button", "props": { "label": "Export ▾", "variant": "primary" } } },
      { "kind": "widget", "widget": { "id": "theme", "type": "theme-switch", "props": { "initial": "light" } } } ] },
    "root": { "kind": "section", "mode": "fixed", "style": { "height": "100%" }, "children": [
      { "kind": "widget", "widget": { "id": "map", "type": "map", "props": {
          "config": { "$ref": "layers.json" },
          "mapControls": { "basemap": { "initial": "vt-gray", "recommendedExtras": ["usgs-imagery", "usgs-topo", "osm"],
                                        "theme": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" } },
                           "scale": { "units": "metric" } } } } },
      { "kind": "widget", "widget": { "id": "slides", "type": "bookmarks", "props": { "items": "§2.1 the six saved states" } } },
      { "kind": "widget", "widget": { "id": "dots", "type": "page-nav", "props": { "style": "dots", "arrows": true } } },
      { "kind": "panel", "dock": "left", "width": 460, "minWidth": 360, "maxWidth": 720, "title": "Caption", "children": [
        { "kind": "widget", "widget": { "id": "caption", "type": "card", "props": { "content": "computed — §2.6" } } },
        { "kind": "widget", "widget": { "id": "sitelist", "type": "placeholder", "props": { "label": "caption site list (§2.8 — fallback: table of the counted sites, loses named-area wrapping)" } } },
        { "kind": "widget", "widget": { "id": "decision", "type": "filter", "props": { "label": "Decision (local — not shared)", "options": ["use as-is", "use with limitation", "not reportable from open layers"], "multiple": false } } } ] },
      { "kind": "panel", "dock": "right", "width": 520, "minWidth": 400, "maxWidth": 800, "title": "Re-perform", "children": [
        { "kind": "widget", "widget": { "id": "reperform", "type": "placeholder", "props": { "label": "query list + Re-run now (§2.8 — fallback: table of URLs)" } } } ] },
      { "kind": "widget", "widget": { "id": "legend", "type": "legend", "props": { "title": "State · layer · vintage" } } } ] },
    "footer": { "kind": "widget", "widget": { "id": "not-of-record", "type": "text", "props": { "content": "Evidence for your sustainability statement — the statement and its assurer are the record." } } }
  }],
  "connections": [ "§2.5 — the table is the contract" ]
}
```

### 2.3 Theme — `ThemeSpec` and measured contrast

**Character.** An assurer's binder: warm paper, a deep navy accent, tabular numerals in the caption figure.
The four states are the only saturated marks. Every state is **text plus colour plus shape**, never colour
alone ("in" ● · "near" ◐ · "not in the mapped layers" ○ · "not assessed" ▨ hatched).

```jsonc
"theme": {
  "mode": "light",
  "colors": { "primary": "#1f4e79", "secondary": "#5a5d63", "success": "#3e5568", "info": "#1f4e79",
              "warning": "#8a4f00", "danger": "#9a2d12", "light": "#f4f3ef", "dark": "#111317" },
  "fonts": { "scale": "comfortable" },
  "variables": { "--strata-radius-md": "6px", "--strata-motion-base": "200ms" },
  "basemap": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" }
}
```

House tokens (`:root` / `[data-theme=dark]`). **Measured** 2026-11-12 (WCAG 2.x relative luminance; text on
the opaque panel and on the app background; Node script, literal output):

| Token | Role | Light | on panel #ffffff | on bg #f4f3ef | Dark | on panel #1a1d22 | on bg #111317 |
|---|---|---|---|---|---|---|---|
| `--fg` | text | `#1c1d1f` | 16.87 | 15.19 | `#eceae4` | 14.05 | 15.46 |
| `--muted` | secondary · local — not shared | `#5a5d63` | 6.60 | 5.95 | `#a9adb5` | 7.51 | 8.26 |
| `--accent` | primary · slide dots · selection | `#1f4e79` | 8.66 | 7.80 | `#8cbcf0` | 8.50 | 9.36 |
| `--in` | state "in" | `#9a2d12` | 7.61 | 6.86 | `#ff9a7a` | 8.17 | 8.99 |
| `--near` | state "near (n km)" | `#8a4f00` | 6.56 | 5.91 | `#f2b65e` | 9.36 | 10.30 |
| `--notin` | state "not in the mapped layers" | `#3e5568` | 7.77 | 6.99 | `#a9bfd2` | 8.91 | 9.80 |
| `--na` | state "not assessed" | `#5c5c5c` | 6.69 | 6.02 | `#b4b4b4` | 8.15 | 8.97 |
| `--standin` | stand-in badge | `#6d3a8c` | 7.97 | 7.18 | `#d2a8f0` | 8.53 | 9.39 |
| `--limit` | decision "with limitation" | `#7a5200` | 6.92 | 6.23 | `#e9c06a` | 9.83 | 10.81 |
| caption card | `--fg` on `--card` | `#1c1d1f` on `#fbfaf7` | 16.16 | | `#eceae4` on `#20242a` | 12.96 | |

**Worst case 5.91:1** (light `--near` on the background); every pair clears 4.5:1 in both modes. The build
re-measures in the browser (paint each pair into a 1×1 canvas; fail below 4.5:1).

**Data colours (identical in both themes; halos change).** Sites: circle 7 px with 1.5 px white (light) /
`#111317` (dark) halo, filled by state token: `in` ●, `near` half-filled ◐ (drawn as a filled circle with an
inner ring), `not in` hollow ○ 2 px `--notin`, `not assessed` a square with a diagonal hatch (never
`esriSMSPath`, use `esriSMSSquare` + a pattern image). Evidence layers, alpha ≤ 50/255 so they never fight the
sites (polygon-fill rule): PAD-US GAP 1–2 `#2e7d32`, CPAD GAP 1–2 outline-only 1 px `#558b2f`, critical habitat
`#ad1457` with 1 px outline, ACE rank 5 hexes `#6a1b9a`, NWI `#0277bd` (zoom ≥ 12 only), Aqueduct ≥ High
`#e65100`, CES ≥ 75th `#5d4037`, FHSZ Moderate / High / Very High `#ffcc80` / `#fb8c00` / `#c62828`.
Counties 1 px `#868e96`. The selected site gets a `flash` ring and a 3 px `--accent` halo.

### 2.4 Map controls — **mandatory** (one map)

The app has **exactly one map**, and it carries the standard controls.

```jsonc
"mapControls": {
  "basemap": {
    "initial": "vt-gray",
    "recommendedExtras": ["usgs-imagery", "usgs-topo", "osm"],
    "theme": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" }
  },
  "scale": { "units": "metric" }
}
```

| Requirement | This app |
|---|---|
| Package | `@strata/map-controls` **1.0.4** (current 2026-11-12), **vendored** into `app/map-controls/` with `strata/packages/map-controls/scripts/vendor.mjs`; `check-drift.mjs` prints **OK**; never edited. An app-level CSS override is the only customisation |
| Cluster | Top-right inside the map: **zoom in · zoom out · home \| layers · basemap · legend · full screen**, never reordered, hidden or removed. The caption card (bottom-left) and the slide dots (bottom-centre) never cover it. The Re-perform drawer opens from the right **below** the cluster's row or pushes the map; asserted in §6 |
| Basemap catalog | The **full keyless catalog** (33 basemaps: OpenStreetMap · Esri · USGS · CARTO, licence-tagged) through the gallery: *Follow the theme* · *Recommended* · *More basemaps*. **Never trimmed or replaced** |
| `recommendedExtras` (3) | `usgs-imagery`: to see what a site actually is (landfill cell, marsh edge); public domain, used instead of the non-commercial Esri imagery. `usgs-topo`: terrain and named features an assurer recognises; public domain. `osm`: street detail |
| Theme pair | **`vt-gray` / `vt-gray-dark`**: the evidence layers are faint fills under small state markers, which a colourful ground drowns. Checked against `osm` by screenshot in §6 (the pick may flip to `osm`/`osm-dark` only on that evidence, recorded there). The authored basemap wins on mount; light ↔ dark swaps the pair; an explicit pick outranks the theme |
| OpenFreeMap | **Never.** No request to it may appear in the network log (§6) |
| Tools | **none.** Search: the portfolio is a list, and the caption's site list is the finder. Locate: nobody is located. Measure: "near" is computed and printed per site with its distance, and a hand measurement would be a second, unrecorded method. Draw: sketch-select is a sibling's device. Print: the PDF export is the print product |
| Scale bar | **On, metric**: every "near" is a straight-line distance in km |
| Drawer | Resizable (260–520 px), arrow-key operable |
| Esc | `if (controls.escape()) return;` first (popup → tool → drawer), then the app's steps: close the About → close the Re-perform panel → close the Export menu → release the selected site (and the caption row) → collapse the caption's "+N more" → restore a hidden/isolated legend. Esc never changes the slide, the decisions or the loaded register |
| Layers | One `LayerDescriptor` per layer, top first: `flash`, `selected`, `sites`, `nwi`, `critical-habitat`, `padus`, `cpad`, `ace5`, `aqueduct`, `ces`, `fhsz-sra`, `fhsz-lra`, `counties`. Each has `about` (what · publisher · vintage · licence · coverage), `services` (URL for *Technical details*), legend HTML and `zoomTo()`. `topLayers: ["flash", "selected"]`. Slides toggle visibility through the store, never by removing layers |
| Labels | `text-font: DEFAULT_TEXT_FONT`; no app `setGlyphs` |
| Map | `preserveDrawingBuffer: true` (the PDF embeds a snapshot per slide); `transformRequest: basemapTransformRequest(catalog)` |
| Conformance | `drive.mjs` runs `runMapControlsConformance({ tools: {}, expect: { minLayers: 12, scale: { units: "metric" } } })` |

### 2.5 Connections — the wiring contract (floor 3; this app wires 10)

| # | from | trigger | to | action | options | What the reader sees | React path today |
|---|---|---|---|---|---|---|---|
| 1 | `dots` | `pageChange` | `map`, `caption` | apply saved state (app-local) | `{ slide: 0…5 }`: visibility, `definitionExpression` on `sites`, viewpoint | The map changes layers and frames the sites; the caption swaps to the datapoint | `pageChange` type ships; emitter pending (manifest §4), so app-local |
| 2 | `map` | `featureSelect` | `map`, `sitelist` | popup + highlight row | `{ layerId: "sites", key: "site_id" }` | A popup with the site's per-layer answer, named areas and distances; its caption row highlights | map is a bus sink; row highlight app-local |
| 3 | `sitelist` | `rowSelect` | `map` | `zoomTo` + `flash` | `{ layerId: "sites" }` | The map frames the site, flashes it and opens its popup; a second click releases | `zoomTo`/`flash` dispatchers ship |
| 4 | `near` | `filterChange` | `caption`, `map` | recompute E4 (app-local) | `{ nearM: 500 \| 1000 \| 2000 }` | E4 counts and site colours change; the chip says *"≤ 2 km straight-line — your area-of-influence choice"*; slides 2–4 are intersect-only and do not move | app-local |
| 5 | `caption` | Re-perform `buttonClick` | `reperform` | open panel (app-local) | `{ datapoint }` | The per-layer query list for this datapoint, one URL per site | `buttonClick` type ships; emitter pending |
| 6 | `reperform` | Re-run now (app-local) | `caption`, status | live re-query + compare | stand-in only | *"re-performed 60 of 60 — identical"*, or the differing sites listed | app-local |
| 7 | `decision` | `filterChange` | evidence model | `recordsChange` | `{ datapoint, decision }` | The Decisions slide row updates; "local — not shared" | `recordsChange` ships |
| 8 | `register` | `recordsChange` | `map`, `caption`, every figure | replace stand-in + reclassify locally | rows with coordinates; others counted | Stand-in badge gone; *"your site register (local) · 212 sites · 3 rows have no coordinates — not placed"*; wetlands row → `not assessed` (reason shown); Re-run now disabled | `upload` publishes an output |
| 9 | `previous` | `recordsChange` | `caption` | comparability check (app-local) | previous evidence-sheet JSON | Each caption: *"last year 8 of 15 — comparable"* or *"not comparable — layer version changed: CPAD June 2025 → June 2026"* | app-local |
| 10 | `export` | `buttonClick` | — | `export` (app-local) | `{ shape: "evidence-sheet" }` | CSV + GeoJSON + PDF (+ the JSON used by #9) | `export` has no dispatcher; app-local |
| — | `theme` | mode change | `map` | basemap follows (built in) | — | `vt-gray` ↔ `vt-gray-dark` | built in (manifest §6c) |

**Keyboard.** `←`/`→` (or `PageUp`/`PageDown`) change slide · `1`–`6` jump to a slide · `↑`/`↓` move through
the caption's site list · `Enter` selects / releases · `R` opens Re-perform · `L` `B` `G` `F` the map keys ·
`Esc` unwinds one step per press (§2.4). **Deep link:** `?slide=&near=&site=` round-trips. Decisions are
**not** put in the URL: they are local state, exported, never shared by link.

### 2.6 The classifier, the captions and the designed states

**Classifier (one function, `classify(site, layer, nearM)`).** `in` = the point intersects a feature of the
layer that passes its `where`. Otherwise `near` = the straight-line distance from the point to the nearest such
feature ≤ `nearM` (distance to the polygon edge, geodesic, the same semantics as the ArcGIS `distance` +
`units=esriSRUnit_Meter` query used for re-performance). Otherwise `not in`. `not assessed` = the layer did not
load, the site is outside the layer's coverage (all bound layers cover California; a site outside California
is `not assessed` on every layer, never `not in`), or the layer is withheld for a loaded register (NWI, SR-4).
A **datapoint state** for E4 is the strongest of its four layers (`in` > `near` > `not assessed` > `not in`).
**`not assessed` outranks `not in`** so that a missing layer can never make a site look cleaner. E3, S3, E1 and
the wetlands row are **intersect-only** (`in` · `not in` · `not assessed`), and their captions say so.

**Named areas (E4 ¶18).** For every `in`/`near` layer hit the popup and the caption row print the area's
**name and type**: PAD-US `Unit_Nm` (`Des_Tp`, GAP `GAP_Sts`) · CPAD `UNIT_NAME` (`AGNCY_NAME`) · critical
habitat `comname` (`listing_status`, published `pubdate`) · ACE `Eco_Name`, hex `Hex_ID`, biodiversity rank
`BioRankEco`. Duplicates (one unit in several holdings) collapse to one name with a count. More than 3 names
for a site → "+N more" in the row, the full list in the popup.

**Caption template.** Line 1: the datapoint (by name, e.g. "ESRS E4 · sites in or near biodiversity-sensitive
areas"; the paragraph number appears only once confirmed against the adopted text). Line 2: the figure, big
(*"9 of 15 in or within 1 km"*). Line 3: the four-state breakdown. Then the site list (counted sites first,
then `not assessed`, then `not in`). Then checked / not checked, the evidence chip, Re-perform ▸ and the decision.

**Designed states.**
- *Layer pack missing or stale.* *"Layer pack not found — figures cannot be computed. Run the pack build
  (README)."* Every figure shows `not assessed` for every site, never a zero.
- *A layer failed to load.* That layer's rows are `not assessed` with *"PAD-US did not load (HTTP 503 at
  11:52)"*; the datapoint state follows the rule above; "with limitation" is pre-selected.
- *Loaded register, rows without coordinates.* Counted and listed (*"3 rows have no coordinates — not
  placed"*), never geocoded.
- *Loaded register, sites outside California.* `not assessed` on every layer: *"outside the layers' coverage
  (California)"*.
- *Live re-run failed.* The status line says so; the pack result stays (last-good).
- *Re-run differs.* The differing site × layer pairs are listed with both answers; the caption keeps the pack
  figure and adds *"live re-run differs on 2 of 60 — layer may have changed since the pack was built
  (2026-…)"*.
- *Previous sheet not comparable.* The SR-6 line, naming the layer and both versions.
- *Empty datapoint.* *"0 of 15 in a basin with baseline water stress High or above"* is a figure like any
  other; it never says "no water risk".

**Forbidden strings** (asserted absent in the DOM and the exports): "clear", "no impact", "no sensitive
nature", "compliant", "certified", "assured", "score".

### 2.7 Capability sweep

| Capability | Where this design uses it — or why it does not |
|---|---|
| `bookmarks` + `page-nav` (exhibit slides) | **The signature**: six saved states stepped by dots / arrows |
| `card` (caption) | The figure, breakdown, site list, checked / not-checked, chip, decision |
| `map` + `mapControls` | One map; §2.4 |
| `legend` | State · layer · vintage per entry; click hides a layer (struck through, never faded), shift-click isolates, Esc restores; figures never move |
| `upload` | The customer's site register (browser-only) and last year's evidence sheet |
| `filter` | Near distance (0.5 · 1 · 2 km); the per-slide decision |
| `button` + `menu` | Export ▾ (CSV · GeoJSON · PDF · JSON); Re-perform ▸; Re-run now |
| `theme-switch` | Light / dark; the basemap follows |
| `panel` (resizable, docked) | Caption card (360–720 px) and Re-perform drawer (400–800 px) |
| `text` | Local / site-list lines, footer, designed states, About |
| `table` | Only inside Re-perform (the URL list) and as the §2.8 fallback; never a sites × criteria table (sibling device) |
| Processing (point-in-polygon, point-to-polygon distance) | In the domain module, against the local layer pack; no engine, no third-party call |
| Export / report | CSV + GeoJSON + PDF + JSON (§5.7) |
| `setUrlParam` / deep link | `?slide=&near=&site=` |
| `kpi` / `gauge` / stat strip | Not used: the caption sentence carries the figure with its denominator; a recompute-on-pan strip is barred (`scoreboard`) |
| `chart` | Not used: a disclosure figure is a count with a list, not a distribution |
| `swipe` / `compare` / insets | Not used: one map; "compare with last year" is a figure comparison with a comparability rule, not a visual swipe |
| `views` / `autoPlay` / `splash` | Not used: the assurer steps at their own pace; no auto-advance |
| `carto` / `query` / `date-filter` / time slider | Not used: no time dimension; each layer is one vintage |
| `data-actions` / `share` | Not used: Export is the action; the deep link carries no decisions |
| search · locate · measure · draw · print | Off (§2.4) |
| Routing / catchment / "upstream of" | **Not used**: straight-line distance only; no hydrological unit is claimed |
| Buffer / hexbin / hotspot / weighted overlay / suitability / scoring | **Never**: no score, no ranking |
| Emissions / water-volume / GHG calculation | **Never**: SR-3; E3's m³ is the customer's |
| Live polling / `StreamDataSource` | Not used: vintaged registers, no live feed (no EM-1…3) |
| `edit` · `updateRecord` · `@strata/auth-arcgis` | Not used: nothing to write back (the write rule: no write-back for this app) |
| Arcade | Not used: every renderer is field-based |
| Ask (AI) | Off in this release |
| **i18n / bilingual** | **Deliberately not used: English-only product decision** |

### 2.8 New-widget blocks — each ships with its fallback

1. **`caption-sitelist`**: inside the caption card, the counted sites with a state glyph, the site name, its
   county, and the named areas wrapped under it; "+N more" in steps of 10; `rowSelect` on click / Enter.
   **Fallback:** `table` of the counted sites (`site_id · name · state · areas`), which loses the wrapping.
2. **`reperform-panel`**: per datapoint, per layer, the `where`, the method and one public query URL per site
   (copy button, opens in a new tab), plus **Re-run now** (stand-in only) with a per-pair identical / differs
   result. **Fallback:** `table` of the URLs; Re-run now stays app-local.
3. **Saved-state player**: `bookmarks` exists, but the `pageChange` emitter is pending (manifest §4). The
   vanilla build applies each slide's state diff to the store app-locally.

---

## 3. Data sources

Nine bound layers plus the stand-in register, all keyless. Every ArcGIS layer answered with CORS for
`Origin: http://localhost:8150` on 2026-11-12 (§4). "OID" is what each service declares, never assumed.

**How the app reads them — the local layer pack (SR-4).** A per-site query to a public service would send a
customer's site coordinates to a third party. So the screening layers are **extracted at build time into a
local layer pack** (`app/data/pack/`: one GeoJSON per layer, EPSG:4326, `geometryPrecision=6`, split into
0.5° cells with an index so the browser fetches only the cells its sites fall in, from `server.mjs`, same
origin). The browser classifies locally. Size estimate at 6 decimals, from a 200-feature sample today:
PAD-US GAP 1–2 ≈ 54 MB, critical habitat (CA box) ≈ 55 MB, CalEnviroScreen ≈ 33 MB, FHSZ SRA ≈ 67 MB, FHSZ LRA
≈ 33 MB, Aqueduct (US) ≈ 1.4 MB; CPAD GAP 1–2 (79,145 features) and ACE rank 5 (12,765 hexes) not sized (the
sampling request failed; size them at build). **Budget: the pack ≤ 600 MB on disk.** If it is over, the build
stops and reports the sizes (do not generalise geometry: generalising moves the in/near edge and breaks
re-performance). The pack's `manifest.json` records per layer: URL, `where`, OID field, feature count (must
equal the live `returnCountOnly`), fetch time, `lastEditDate` and the vintage.

**NWI is not packed** (38,569,453 polygons; `maxRecordCount` 500; `returnIdsOnly` answers 500). It is queried
per site **at build time for the stand-in only** (public EPA coordinates) and is `not assessed` for a loaded
register (SR-4, §2.0).

| # | Role (layer id) | Authority | URL (layer) + `where` | Fields bound | OID (declared) | Vintage | Licence (SR-5) | Empty / failure state | Traps |
|---|---|---|---|---|---|---|---|---|---|
| D0 | **Stand-in portfolio** (`sites`) | US EPA, GHGRP via Envirofacts | `https://data.epa.gov/efservice/PUB_DIM_FACILITY/STATE/CA/YEAR/2023/JSON`, filtered `parent_company` matching `^WASTE MANAGEMENT` → 15 rows | `facility_id` (→ `site_id`) `facility_name` `latitude` `longitude` `county` `naics_code` `frs_id` `parent_company` | none (not ArcGIS); key `facility_id` | reporting year 2023 (RY2024 not loaded: `year > 2023` count 0) | public domain | fetch fails → the build keeps the last snapshot and exits non-zero | T1 T2 |
| D1 | **E4 · protected areas** (`padus`) | USGS GAP, PAD-US 4.1 (fee) | `https://services.arcgis.com/v01gqwM5QqNysAAi/arcgis/rest/services/Fee_Managers_PADUS/FeatureServer/0` · `State_Nm='CA' AND GAP_Sts IN ('1','2')` (2,062) | `Unit_Nm` `Des_Tp` `GAP_Sts` `Mang_Name` `IUCN_Cat` | `OBJECTID` | PAD-US 4.1 (USGS data release 2025, doi 10.5066/P96WBCHS); lastEdit 2026-04-22 | public domain | layer missing → `not assessed` | T3 T4 T5 |
| D2 | **E4 · protected areas, state** (`cpad`) | GreenInfo Network CPAD, CDFW-hosted copy | `https://services2.arcgis.com/Uq9r85Potqm3MfRV/arcgis/rest/services/CPAD_Holdings_wm/FeatureServer/0` · `(GAP1_acres+GAP2_acres)>0` (79,145) | `UNIT_NAME` `AGNCY_NAME` `GAP1_acres` `GAP2_acres` | **`FID`** | "CPAD – www.calands.org, June 2026"; lastEdit 2026-08-07 | **own terms — no licence published** (calands.org, 2026-11-12); State disclaimer on the item | as D1 | T6 T7 |
| D3 | **E4 · critical habitat** (`critical-habitat`) | USFWS (ECOS), final designations | `https://services.arcgis.com/QVENGdaPbd4LUkLV/arcgis/rest/services/USFWS_Critical_Habitat/FeatureServer/0` · `status='Final'` + CA envelope (139 in the CA box; 803 nationally) | `comname` `sciname` `listing_status` `pubdate` `fedreg` | `OBJECTID` | per-designation `pubdate`; layer lastEdit 2026-10-21 | public domain (US federal) | as D1 | T8 |
| D4 | **E4 · biodiversity rank** (`ace5`) | CDFW ACE 3, Terrestrial Biodiversity Summary ds2739 | `https://services2.arcgis.com/Uq9r85Potqm3MfRV/arcgis/rest/services/biosds2739_fpu/FeatureServer/0` · `BioRankEco=5` (12,765 of 63,890 hexes) | `Hex_ID` `BioRankEco` `Eco_Name` `County` | `OBJECTID` | ACE 3; lastEdit 2024-07-30 | CDFW terms (item states use limitations, no licence named): cite ACE | as D1 | T9 |
| D5 | **E4 · wetlands row, intersect only** (`nwi`) | USFWS National Wetlands Inventory (WIM-hosted) | `https://fwspublicservices.wim.usgs.gov/wetlandsmapservice/rest/services/Wetlands/MapServer/0` · `1=1`, per-site point intersect | `ATTRIBUTE` `WETLAND_TYPE` | layer fields list `OBJECTID:OID`; `returnIdsOnly` answers 500, so **no OID is used** (count-only) | no layer date (lastEdit null); NWI is continuously updated, so the fetch time is printed | public domain (US federal) | loaded register → `not assessed` (SR-4); query error → `not assessed` | T10 T11 |
| D6 | **E3 · water stress** (`aqueduct`) | WRI Aqueduct 4.0 Baseline Annual, Esri-hosted | `https://services.arcgis.com/P3ePLMYs2RVChkJx/arcgis/rest/services/aqueduct_water_risk/FeatureServer/1` · `gid_0='USA'` + CA envelope −124.5,32.5,−114,42.1 (356 with this envelope; the §4.3 probe box gives 346); `in` ⇔ `bws_cat >= 3` | `pfaf_id` `bws_cat` `bws_label` `name_1` | `OBJECTID` | Aqueduct 4.0 (baseline); lastEdit 2026-03-04 | CC BY 4.0 (item `licenseInfo`) | `bws_label` "No Data" or "Arid and Low Water Use" → `not assessed` for that site, with the label | T12 T13 |
| D7 | **S3 · communities (context)** (`ces`) | OEHHA CalEnviroScreen 4.0 | `https://services1.arcgis.com/PCHfdHz4GlDNAhBb/arcgis/rest/services/CalEnviroScreen_4_0_Results_/FeatureServer/0` · `1=1` (8,035); `in` ⇔ `CIscoreP >= 75` | `tract` `CIscoreP` `ACS2019TotalPop` | `OBJECTID` | CalEnviroScreen 4.0 (Oct 2021, ACS 2019 population); lastEdit 2025-12-02 | public (State of California, OEHHA terms) | `CIscoreP` null (103 tracts) → `not assessed` | T14 |
| D8 | **E1 · wildfire hazard, State Responsibility Area** (`fhsz-sra`) | CAL FIRE FHSZ | `https://services1.arcgis.com/jUJYIo9tSA7EHvfZ/arcgis/rest/services/FHSZSRA_23_3/FeatureServer/0` · `FHSZ>=1` (18,423) | `FHSZ` `FHSZ_Description` `SRA` | `OBJECTID` | map dated 2023-09-29 (adopted 2024-01-31, in force 2024-04-01) | public (State of California) | as D1 | T15 |
| D9 | **E1 · wildfire hazard, Local Responsibility Area** (`fhsz-lra`) | CAL FIRE FHSZ | `https://services1.arcgis.com/jUJYIo9tSA7EHvfZ/arcgis/rest/services/FHSALRA25_v1_All/FeatureServer/0` · `FHSZ>=1` (7,798 of 9,752; ≤ 0 = non-wildland / unzoned) | `FHSZ` `FHSZ_Description` `SRA` | `OBJECTID` | map dated 2025-03-24 | public (State of California) | as D1 | T15 T16 |
| D10 | **Frame · counties** (`counties`) | California Department of Technology | `https://services.gis.ca.gov/arcgis/rest/services/Boundaries/CA_Counties/FeatureServer/0` · `1=1` (58) | `County` `FIPS` | `OBJECTID` | static | public | — | — |
| C | **Context · CNDDB quad** (popup only, not a figure) | CDFW CNDDB-tracked Elements by Quad ds2853 | `https://services2.arcgis.com/Uq9r85Potqm3MfRV/arcgis/rest/services/biosds2853_fpu/FeatureServer/0` (quads, 2,869) + `/1` (element table, 85,445) | `QUADCODE` `QUADNAME`; table `QuadCode` `CommonName` `FedStatus` `CalStatus` | `OBJECTID` | lastEdit 2026-11-02 | CC BY 4.0 (cite BIOS) | — | T17 |

**Proprietary lane (the customer's own).** The site register (CSV `site_id,name,lat,lon[,county]` or GeoJSON
points) loads in the browser through `upload`, replaces D0 and is classified against the local pack. It is
never sent anywhere; no geocoder is injected.

**Not bound, and why.** WDPA (non-commercial terms). Key Biodiversity Areas and IUCN Red List ranges (IBAT,
paid): named as not checked, the customer's own input. CNDDB occurrence polygons (CDFW subscription). The
"Protection Status by GAP Status Code" service: it is PAD-US **v3.0** under a "PAD-US" name and rejects
`State_Nm` (T3). CCED easements: GAP acres are mostly GAP 3–4, so it is not an E4 sensitive-area source here.
CARI wetlands: GPL-3.0, and NWI answers the row. DWR critically overdrafted basins: an alternative E3 lens, but
ESRS E3 names WRI thresholds, so Aqueduct leads. EPA FRS: intermittent spatial queries and not needed (GHGRP
carries coordinates).

---

## 4. Verify — commands and literal responses

Probed **2026-11-12 09:44–09:58Z (11:44–11:58 local)** by Node 20.20 `fetch` with `Origin:
http://localhost:8150` and `User-Agent: strata-ev06-probe/1.0`, retry ×3 on transport errors. Earlier passes of
the same layers (10:24 and 10:45 local, same day) gave the same counts and OID fields (literal comparison table
in §4.6). **Not yet re-probed on a different day**: the build's live suite does that (§6).

### 4.1 Layer metadata — every bound layer

```
### run 2026-11-12T09:44:14.407Z
meta padus -> 200 ACAO=* name="PADUS4_1FeeManagers" oid=OBJECTID max=2000 lastEdit=2026-04-22T17:59:12.730Z
meta cpad -> 200 ACAO=* name="CPAD_Holdings_wm" oid=FID max=2000 lastEdit=2026-08-07T04:08:36.758Z
meta ch -> 200 ACAO=* name="Final Critical Habitat Features" oid=OBJECTID max=1000 lastEdit=2026-10-21T13:56:59.690Z
meta ace5 -> 200 ACAO=* name="Terrestrial Biodiversity Summary _ ACE _ ds2739" oid=OBJECTID max=2000 lastEdit=2024-07-30T17:38:33.292Z
meta nwi -> 200 ACAO=http://localhost:8150 name="Wetlands" oid=undefined max=500 lastEdit=null
meta aq -> 200 ACAO=* name="Baseline Annual" oid=OBJECTID max=750 lastEdit=2026-03-04T02:08:14.185Z
meta ces -> 200 ACAO=* name="CalEnviroScreen 4.0 Results" oid=OBJECTID max=2000 lastEdit=2025-12-02T21:34:13.723Z
meta sra -> 200 ACAO=* name="FHSZSRA_23_3" oid=OBJECTID max=2000 lastEdit=2025-06-27T20:30:45.660Z
meta lra -> 200 ACAO=* name="FHSZLRA25_v1_All" oid=OBJECTID max=2000 lastEdit=2026-02-02T17:34:07.455Z
meta cnq0 -> 200 ACAO=* name="CNDDB-tracked Elements by Quad _ ds2853" oid=OBJECTID max=2000 lastEdit=2026-11-02T21:30:30.975Z
  cnq0 fields: OBJECTID,QUADCODE,QUADNAME,Shape__Area,Shape__Length
```

NWI's MapServer layer JSON has no top-level `objectIdField` (the `fields` list carries `OBJECTID:OID`), and
`returnIdsOnly` answers 500 (§4.5). The app uses NWI as a count only.

### 4.2 Fields and layer facts (from the sector probe, same day 10:24 local)

```
PADUS4_1FeeManagers  copyright="U.S. Geological Survey (USGS) Gap Analysis Project (GAP), 2025, Protected Areas Database of the United States (PAD-US) 4.1: U.S. Geological Survey data release, https://doi.org/10.5066/P96WBCHS"
  fields: OBJECTID:OID, ... Des_Tp:String, ... Unit_Nm:String, Loc_Nm:String, State_Nm:String, ... GAP_Sts:String, ... IUCN_Cat:String, ...
  count where=State_Nm='CA' -> 19257 · groupBy GAP_Sts -> 1:23 · 2:2039 · 3:355 · 4:16840
  groupBy IUCN_Cat -> Unassigned=16962 · V=1830 · Other Conservation Area=355 · IV=77 · III=18 · II=9 · VI=5 · Ib=1
CPAD_Holdings_wm  objectIdField=FID  copyright="California Protected Areas Database (CPAD - www.calands.org). June 2026."
  fields: FID:OID, ... UNIT_NAME:String, ... AGNCY_NAME:String, ... GAP1_acres:Double, GAP2_acres:Double, GAP3_acres:Double, GAP4_acres:Double, ...
  count where=1=1 -> 162773 · returnIdsOnly -> objectIdFieldName=FID ids=162773
Final Critical Habitat Features  objectIdField=OBJECTID maxRecordCount=1000
  fields: OBJECTID:OID, singlmulti, comname, sciname, spcode, vipcode, entity_id, unit, subunit, unitname, subunitname, status, leadoffice, ..., fedreg, pubdate, effectdate, vacatedate, accuracy, source_id, objectid_1, listing_status, ...
  count where=1=1 -> 803
Terrestrial Biodiversity Summary _ ACE _ ds2739  fields: OBJECTID:OID, Hex_ID:Double, BioRankEco:Integer, ... Eco_Name:String, Jepson_Eco:String, County:String ...
  count where=1=1 -> 63890
Wetlands (NWI)  fields: OBJECTID:OID, Shape, Shape_Length, Shape_Area, GlobalID, ATTRIBUTE:String, WETLAND_TYPE:String, QAQC_CODE:String, ACRES:Double
  count where=1=1 -> 38569453 · returnIdsOnly -> {"code":500,"message":"Error performing query operation","details":[]}
Baseline Annual (Aqueduct /1)  wkid=4326 maxRecordCount=750 fields (237) incl. pfaf_id:Integer, gid_0:String, name_1:String, bws_raw, bws_score, bws_cat:Double, bws_label:String
  item licenseInfo "Creative Commons by Attribution 4.0 International (CC BY 4.0)" · accessInformation "Aqueduct 4.0, World Resources Institute (WRI)"
CalEnviroScreen 4.0 Results  wkid=3310 fields: OBJECTID:OID, OBJECTID_1:Integer, tract:Double, ACS2019TotalPop:Integer, CIscore:Double, CIscoreP:Double, ...
  count where=1=1 -> 8035 · CIscoreP IS NOT NULL -> 7932 / 8035
FHSZSRA_23_3  description: "Fire Hazard Severity Zone classes from the map dated September 29, 2023, as adopted on January 31, 2024 and implemented on April 1, 2024"
  fields: OBJECTID:OID, SRA:String, FHSZ:SmallInteger, FHSZ_Description:String · count 18423
FHSZLRA25_v1_All  description: "Fire Hazard Severity Zone classes from the map dated March 24, 2025"
  fields: OBJECTID:OID, SRA:String, FHSZ:SmallInteger, FHSZ_Description:String · count 9752 · sample FHSZ:-3 "NonWildland"
CA_Counties  objectIdField=OBJECTID · count 58 · fields include County:String, FIPS:String
```

### 4.3 Bound `where` counts and pack sizing (11:58 local)

```
padus GAP1-2 CA        count=2062 sample200=200 bytes=5221978 ~MB_total=53.8
cpad GAP1+2>0          count=79145 sample200=0 bytes=82 ~MB_total=?
crit hab final CA box  count=139 sample200=139 bytes=55310853 ~MB_total=55.3
ace BioRankEco=5 ERR TypeError: fetch failed
--- first pass (same script, before a URL fix; counts valid, byte samples not) ---
ace BioRankEco=5       count=12765 sample200=0 bytes=11 ~MB_total=?
aqueduct CA box        count=346 sample200=200 bytes=805201 ~MB_total=1.4
ces all                count=8035 sample200=200 bytes=828758 ~MB_total=33.3
fhsz sra >=1           count=18423 sample200=200 bytes=727528 ~MB_total=67.0
fhsz lra >=1           count=7798 sample200=200 bytes=857308 ~MB_total=33.4
```

(The CPAD sample asked `outFields=OBJECTID` on a layer whose OID is `FID`, and got an error body of 82 bytes:
trap T7, reproduced by accident. The build asks `outFields=FID,...`.)

### 4.4 The stand-in register (D0)

```
GHGRP CA RY2023 -> 200 ACAO=http://localhost:8150
rows 638
parent ^WASTE MANAGEMENT -> 15
1003800 37.71447,-122.19347 | 1007668 38.15728,-122.56884 | 1007682 34.11432,-117.92861 | 1007693 33.781165,-117.472555 |
1007699 37.723116,-121.682053 | 1007710 34.5697,-118.1534 | 1007794 35.95943,-120.00865 | 1007816 34.25061,-118.824532 |
1007817 37.218771,-121.582664 | 1007836 37.49548,-121.98914 | 1007837 37.20948,-121.89999 | 1007839 40.41754,-122.35787 |
1007841 34.74739,-118.1165 | 1007951 34.236582,-118.380498 | 1010570 40.43566,-122.26898
```

From the sector probe the same morning: `.../YEAR/>/2023/STATE/CA/COUNT/JSON -> "TOTALQUERYRESULTS": 0` (RY2024
not loaded); the first Node fetch at 10:24 failed with `TypeError: fetch failed` and a retry answered 200 (T1).

### 4.5 NWI per site (D5) — the queries the stand-in uses

```
point -118.437,33.965 (Ballona) intersects, outFields ATTRIBUTE,WETLAND_TYPE,ACRES
  -> 200 [{"ATTRIBUTE":"E2EM1P","WETLAND_TYPE":"Estuarine and Marine Wetland","ACRES":2.2308426761432805}]
envelope -118.447,33.956,-118.427,33.974 (≈1 km) countOnly       -> 89
returnIdsOnly -> objectIdFieldName=null ids=null {"code":500,"message":"Error performing query operation","details":[]}
extent outSR=4326 -> "ERR"
```

### 4.6 Same-day comparison (EV.03 10:24 · EV.04 10:45 · this probe 11:44)

```
id                                     EV.03 count EV.04 count  oid(ids)   same?
usgs-padus-fee-managers                      19257       19257  OBJECTID   yes
cdfw-cpad-holdings                          162773      162773  FID        yes
cdfw-ace-terrestrial-biodiversity            63890       63890  OBJECTID   yes
cdfw-cnddb-elements-by-quad                   2869        2869  OBJECTID   yes
usfws-critical-habitat                         803         803  OBJECTID   yes
usfws-nwi-wetlands                        38569453    38569453  None       yes
oehha-calenviroscreen-4                       8035        8035  OBJECTID   yes
calfire-fhsz-sra-2023                        18423       18423  OBJECTID   yes
calfire-fhsz-lra-2025                         9752        9752  OBJECTID   yes
cagio-ca-counties                               58          58  OBJECTID   yes
esri-aqueduct-4-water-risk (/1)              68506       68506  OBJECTID   yes
```

This probe: the same OID fields and `lastEdit` values (§4.1), and the per-site results of §4.7 are identical to
the 10:45 run, site by site.

### 4.7 The computed reading — every datapoint for the 15 stand-in sites (the headline numbers)

Method: per site, per layer, `in` = point intersects (`returnCountOnly`, the bound `where`); else `near` =
`distance=1000&units=esriSRUnit_Meter`; else `not in`; a query error = `not assessed`. Names: the same query
with `outFields` (`resultRecordCount=5`), at distance 0 for `in` and 1,000 m for `near`.

```
1003800 WASTE MANAGEMENT INC Oyster Bay    ALAMEDA COUNTY     padus=not-in cpad=not-in ch=not-in ace5=not-in nwi=near | E4=not-in | bws=1 CIP=86.8 fhsz=none
1007668 REDWOOD LANDFILL                   MARIN COUNTY       padus=near cpad=near ch=not-in ace5=not-in nwi=near | E4=near | bws=2 CIP=13.5 fhsz=High
1007682 AZUSA LAND RECLAMATION CO INC INER LOS ANGELES COUNTY padus=not-in cpad=not-in ch=not-in ace5=not-in nwi=near | E4=not-in | bws=4 CIP=83.1 fhsz=none
1007693 EL SOBRANTE LANDFILL               RIVERSIDE COUNTY   padus=near cpad=near ch=not-in ace5=in nwi=near | E4=in | bws=4 CIP=58.8 fhsz=Very High
1007699 Altamont Landfill & Resource Recov ALAMEDA COUNTY     padus=not-in cpad=near ch=near ace5=in nwi=near | E4=in | bws=1 CIP=28.7 fhsz=High
1007710 ANTELOPE VALLEY RECYCLING AND DISP LOS ANGELES COUNTY padus=not-in cpad=not-in ch=not-in ace5=in nwi=near | E4=in | bws=4 CIP=64.4 fhsz=Very High
1007794 CWMI, KHF (MSW LANDFILL B-19)      KINGS COUNTY       padus=not-in cpad=not-in ch=not-in ace5=not-in nwi=near | E4=not-in | bws=4 CIP=77.4 fhsz=Moderate
1007816 SIMI VALLEY LANDFILL & RECYCLING C VENTURA COUNTY     padus=not-in cpad=near ch=near ace5=not-in nwi=near | E4=near | bws=4 CIP=40 fhsz=Very High
1007817 Kirby Canyon Recycling & Disposal  SANTA CLARA COUNTY padus=not-in cpad=not-in ch=in ace5=not-in nwi=near | E4=in | bws=1 CIP=25.6 fhsz=Very High
1007836 TRI-CITIES RECYCLING               ALAMEDA COUNTY     padus=near cpad=near ch=near ace5=not-in nwi=near | E4=near | bws=1 CIP=44.7 fhsz=none
1007837 Guadalupe Rubbish Disposal Facilit SANTA CLARA COUNTY padus=near cpad=near ch=not-in ace5=not-in nwi=near | E4=near | bws=1 CIP=7.1 fhsz=High
1007839 ANDERSON LANDFILL                  SHASTA COUNTY      padus=not-in cpad=not-in ch=not-in ace5=not-in nwi=near | E4=not-in | bws=0 CIP=15.3 fhsz=High
1007841 LANCASTER LANDFILL                 LOS ANGELES COUNTY padus=not-in cpad=not-in ch=not-in ace5=in nwi=near | E4=in | bws=4 CIP=89.3 fhsz=none
1007951 BRADLEY LANDFILL & RECYCLING CENTE LOS ANGELES COUNTY padus=not-in cpad=not-in ch=not-in ace5=not-in nwi=near | E4=not-in | bws=4 CIP=84.4 fhsz=none
1010570 Wheelabrator Lassen, Inc           SHASTA COUNTY      padus=not-in cpad=not-in ch=not-in ace5=not-in nwi=near | E4=not-in | bws=1 CIP=44.3 fhsz=none
SUMMARY E4 {"not-in":6,"near":4,"in":5}
NWI {"near":15}
CES>=75 5
AQ bws_cat>=3 7 {"Low - Medium (10-20%)":6,"Medium - High (20-40%)":1,"Extremely High (>80%)":7,"Low (<10%)":1}
FHSZ any 9 {"none":6,"High":4,"Very High":4,"Moderate":1}
--- second pass over the saved results (same run) ---
E4 without CPAD {"not-in":6,"near":4,"in":5}
FHSZ High+ 8
```

Named areas (condensed from the literal output of the same run — the E4 slide's list; `in` names at distance 0, `near` names at 1 km; duplicates collapsed):

```
1007668 REDWOOD LANDFILL | near | padus: Petaluma Marsh Wildlife Area (GAP 2, SCA) | cpad: Olompali State Historic Park (California Department of Parks and Recreation); Petaluma Marsh Wildlife Area (California Department of Fish and Wildlife) ×3 | quad: PETALUMA RIVER 3812225
1007693 EL SOBRANTE LANDFILL | in | padus: Western Riverside County Regional Conservation Authority Conserved Land (GAP 2, LOTH) | cpad: same ×2 | ace: ACE hex 59015 rank 5 Southern California Mountains and Valleys | quad: LAKE MATHEWS 3311774
1007699 Altamont Landfill & Resource R | in | cpad: Goeken Road (Livermore, City of) | ch: California red-legged frog (Threatened, 20100317) | ace: ACE hex 25859 rank 5 Central Valley Coast Ranges | quad: ALTAMONT 3712166
1007710 ANTELOPE VALLEY RECYCLING AND  | in | ace: ACE hex 52869 rank 5 Mojave Desert | quad: RITTER RIDGE 3411852
1007816 SIMI VALLEY LANDFILL & RECYCLI | near | cpad: Sunset Hills Open Space (Conejo Open Space Conservation Agency) | ch: Lyon's pentachaeta (Endangered, 20061114); Riverside fairy shrimp (Endangered, 20121204); Coastal California gnatcatcher (Threatened, 20071219) | quad: SIMI 3411837
1007817 Kirby Canyon Recycling & Dispo | in | ch: California red-legged frog (Threatened, 20100317) | quad: MT. SIZER 3712125
1007836 TRI-CITIES RECYCLING | near | padus: Don Edwards San Francisco Bay National Wildlife Refuge (GAP 2, NWR) ×2 | cpad: Don Edwards National Wildlife Refuge (United States Fish and Wildlife Service) ×5 | ch: Contra Costa goldfields (Endangered, 20060210); Vernal pool tadpole shrimp (Endangered, 20060210) | quad: MILPITAS 3712148
1007837 Guadalupe Rubbish Disposal Fac | near | padus: Sierra Azul Open Space Preserve (GAP 2, LCA) | cpad: Sierra Azul Open Space Preserve (Midpeninsula Regional Open Space District) ×2; Almaden Quicksilver Park (Santa Clara County Parks and Recreation Dept., County of) ×3 | quad: LOS GATOS 3712128
1007841 LANCASTER LANDFILL | in | ace: ACE hex 51293 rank 5 Mojave Desert | quad: LANCASTER EAST 3411861
```

(`×n` = the 5-record sample returned the same unit n times; the build pages all names. CPAD hits at 1 km are
capped at 5 in this sample, so "+N more" applies.)

**The headline figures (the demo, literal):**

| Slide | Figure | Breakdown |
|---|---|---|
| E4 | **9 of 15 in or within 1 km** | in 5 · near 4 · not in the mapped layers 6 · not assessed 0; **identical without CPAD** |
| E4 wetlands (NWI, intersect only) | **0 of 15 in** | (all 15 are within 1 km: the reason the row is intersect-only) |
| E3 | **7 of 15** in a basin with baseline water stress ≥ High | all 7 "Extremely High (> 80 %)"; others: Low–Medium 6 · Medium–High 1 · Low 1 |
| S3 | **5 of 15** in a CalEnviroScreen 4.0 tract ≥ 75th percentile | 86.8 · 83.1 · 77.4 · 89.3 · 84.4 |
| E1 | **9 of 15** in an FHSZ | Very High 4 · High 4 · Moderate 1 (High or Very High 8) |

### 4.8 Licence checks (SR-5)

```
CPAD_Holdings_wm item  licenseInfo="Disclaimer: The State makes no claims, promises, or guarantees about the accuracy, completeness, reliability, or adequacy of these data ..."
  accessInformation="California Protected Areas Database (CPAD - www.calands.org). June 2026."
calands.org (2026-11-12): home page — no terms, licence or FAQ link; footer "© 2026 GreenInfo Network"
calands.org/get-data/ — no statement about terms of use, licence, attribution or commercial use; footer "© 2026 GreenInfo Network"
calands.org/site-map/ — no page titled terms, use, licence, citation or FAQ
calands.org/data/ — HTTP 404
biosds2853_fpu (CNDDB by quad) licenseInfo="License: This work is licensed under Creative Commons Attribution 4.0 International License ..."
biosds2739_fpu (ACE) licenseInfo="The ACE data is subject to certain assumptions and limitations ..." (no licence named)
aqueduct_water_risk item licenseInfo "Creative Commons by Attribution 4.0 International (CC BY 4.0)"
```

### 4.9 Traps

- **T1** GHGRP Envirofacts transport is intermittent (a first fetch failed, a retry answered 200): retry, and snapshot at build.
- **T2** GHGRP RY2024 is not loaded: `year > 2023` returns 0. Print "reporting year 2023".
- **T3** A service named "Protection Status by GAP Status Code" is PAD-US **v3.0** and rejects `State_Nm`: bind the 4.1 fee layer.
- **T4** PAD-US `IUCN_Cat` is "Unassigned" for 88 % of California fee rows: filter on `GAP_Sts`, never on IUCN.
- **T5** PAD-US GAP 4 is 87 % of California fee rows; a presence test on the whole layer flags almost every site. Filter `GAP_Sts IN ('1','2')`.
- **T6** CPAD publishes no licence (§4.8): tag "own terms", and show the figure without it.
- **T7** CPAD's OID is **`FID`**, not `OBJECTID`; asking `outFields=OBJECTID` fails.
- **T8** Critical habitat is national (803) with `maxRecordCount` 1,000; clip to California and page. Placeholder text ("Please check current species specific shapefile") fills `unit*` fields: never print them.
- **T9** ACE hexes are 2.5 sq mi: "in" a rank-5 hex is a hexagon-scale statement; the popup says so.
- **T10** NWI: 38.6 M polygons, `maxRecordCount` 500, `returnIdsOnly` 500, extent error. Per-site queries only; never page the layer.
- **T11** NWI "near ≤ 1 km" is true for 15 of 15 sites (and for 72 of 94 urban facilities in the LA + IE box): the row is intersect-only.
- **T12** Aqueduct: bind **layer 1** (Baseline Annual); the service root resolves to layer 0 (Future Annual, 16,395).
- **T13** Aqueduct `maxRecordCount` 750 and 237 fields: request only the bound fields.
- **T14** CalEnviroScreen has 103 tracts with null `CIscoreP`: `not assessed`, never "below 75".
- **T15** There is no single statewide FHSZ layer: SRA (2023 map) and LRA (2025 map) are separate services; the old Geoportal `Fire_Severity_Zones` service is the 2007 / 2011 map.
- **T16** LRA carries `FHSZ ≤ 0` rows (non-wildland, unzoned): filter `FHSZ >= 1`.
- **T17** Public CNDDB is generalised to the 7.5-minute quad; occurrence polygons are a subscription product.

---

## 5. Build steps — the house vanilla pattern

The house pattern of `strata/docs/guide/building-apps.md` §1: no bundler, no npm dependencies, MapLibre from
a CDN, the map controls vendored. Port **8150** (a busy port steps up to 8158; 8159 stays spare); nothing else
listens. Browser suite on CDP port **9150**.

### 5.0 Guided wizard — the answers that set the defaults

| Question | Default |
|---|---|
| Portfolio | the stand-in (D0, 15 sites) until a register is loaded |
| Near distance | 1 km (straight-line; the filer's area-of-influence choice) |
| Opening slide | Portfolio |
| Theme | light; basemap `vt-gray` / `vt-gray-dark` |

### 5.1 Prerequisites and vendoring

Node 22 (Node 20.20 works for the live and offline suites; `drive.mjs` then needs `node
--experimental-websocket`). Vendor the controls: `node strata/packages/map-controls/scripts/vendor.mjs
<app>` (version 1.0.4), then `node strata/packages/map-controls/scripts/check-drift.mjs <app>` → **OK** (both
scripts live in the package and take the app folder; there is no `check-drift.mjs` inside the vendored `map-controls/`).

### 5.2 Build the data (`build-pack.mjs`, `build-standin.mjs`)

1. **Pack** (`build-pack.mjs`): for D1–D4 and D6–D10, read the layer JSON (OID field, `maxRecordCount`), then
   `returnCountOnly` with the bound `where` (and the CA envelope for D3, D6), then `returnIdsOnly`, and page by
   OID chunks of ≤ `maxRecordCount` with `outFields=<OID>,<bound fields>&outSR=4326&geometryPrecision=6&f=geojson`.
   Assert the page total equals the count. Re-fetch a null geometry by id once before writing (a paged answer
   can return a real feature with a null geometry). Split each layer into 0.5° cells (a feature goes into every cell its
   bbox touches; the index lists cell → files; a dense or large-polygon layer may use shared files, and the loader
   then fetches each distinct path once and de-duplicates candidates by feature id). Write `data/pack/<layer>/<cell>.geojson`,
   `data/pack/index.json` and `data/pack/manifest.json` (per layer: URL, `where`, OID, count, fetch time,
   `lastEditDate`, vintage text, licence). Stop if the pack is over 600 MB and print the sizes. A failed layer
   keeps the previous files and exits non-zero.
2. **Stand-in** (`build-standin.mjs`): fetch D0 (retry ×3, T1), filter `^WASTE MANAGEMENT`, write
   `data/standin.json` (15 sites, the fields of §3). Then, for each site, run the live per-site queries of §4.7
   for D1–D5 at 1,000 m, plus the 500 m and 2,000 m variants for D1–D4, and write `data/standin-live.json`
   (every URL, count, names and fetch time). NWI for the stand-in comes only from here.
3. **Parity**: classify the 15 stand-in sites against the pack (for 500 · 1,000 · 2,000 m) and compare with
   `standin-live.json`. **Every site × layer must match.** If not, the build fails and names the pairs (a pack
   older than the service, or a geometry edge case to report in §7).

### 5.3 Files

```
app/
  index.html            shell, theme tokens, the inline module, caption card, slide dots, re-perform drawer
  evidence.mjs          the domain: classify, datapoint figures, named areas, decisions, comparability,
                        re-perform URLs, exports — DOM-free, fetch injectable
  geo.mjs               point-in-polygon (holes, multipolygons), geodesic point-to-segment distance
  layers.mjs            the map spec as ESRI Web Map JSON (drawingInfo per §2.3), pack → GeoJSON, LayerDescriptors
  slides.mjs            the six saved states (§2.1) and the state-diff applier
  server.mjs            zero-dependency static server on :8150 (serves data/pack with Cache-Control)
  build-pack.mjs        §5.2 step 1
  build-standin.mjs     §5.2 steps 2–3
  pdf.mjs               dependency-free one-page-per-datapoint PDF writer
  data/                 standin.json · standin-live.json · pack/ (generated, never hand-edited)
  map-controls/         VENDORED @strata/map-controls 1.0.4
  test-evidence.mjs     LIVE suite
  test-render.mjs       OFFLINE suite
  drive.mjs             BROWSER suite (headless Chrome over CDP)
  README.md · shots/
```

### 5.4 `evidence.mjs` — the domain

Exports `classify(site, layerPack, nearM)` → `{ state, distanceM, hits:[{name,type,id}] }`;
`figure(datapoint, sites, packs, nearM)` → `{ datapoint, n, m, counts:{in,near,notIn,notAssessed}, sites:[…],
layers:[{id,url,where,vintage,licence}], notChecked:[…], method, vintage, computedAt, source, standIn,
withoutCpad? }`; `defaultDecision(figure)` (with limitation whenever `notAssessed > 0` or `notChecked` is
non-empty); `reperformUrls(figure)` (one public query URL per site per layer, the §4.7 form);
`compare(previousSheet, figure)` (SR-6: comparable only when every layer id + vintage matches); `toCsv`,
`toGeoJSON`, `toJson`, `pdfModel`. **Every figure object carries `layers`, `method`, `vintage`, `computedAt`,
`source` and `standIn`** (SR-1, SR-4). The datapoint list is a frozen constant.

### 5.5 `layers.mjs` — the map spec

`operationalLayers` (top first) as §2.4, each a `FeatureCollection` layer filled from the pack cells in view
(evidence layers) or from the site list (`sites`), with genuine ESRI `drawingInfo` (`esriSMSCircle` /
`esriSMSSquare` for the sites by a `uniqueValue` renderer on `state`; `esriSFSSolid` fills at alpha ≤ 50) and
`popupInfo` (the site popup: name, county, datapoint state, and per layer the state, distance and named areas;
the CNDDB quad line). `baseMap` = `vt-gray`; `initialState.viewpoint` = the sites' extent. NWI draws from the
WIM MapServer `export` at zoom ≥ 12 only, and only on the E4 slide (an image of a public map area, never
carrying a site row).

### 5.6 The slides, the caption and Re-perform

`slides.mjs` holds the six states; changing slide applies the diff to the store (visibility, the
`definitionExpression` on `sites` that shows the counted sites and states, viewpoint). The caption is rendered
from `figure()`. Re-perform lists `reperformUrls()`; **Re-run now** (stand-in only) fetches each URL with
`Promise.allSettled`, at most 6 at a time, and compares with the pack result; a failure keeps the pack result
(last-good) and says so (*"… · n failed (the pack result is kept)"*).

### 5.7 The export

**CSV** (UTF-8 with BOM). First row, two cells: *"Evidence for the sustainability statement — the statement
and its assurer are the record"*, *local — not shared*. Second row: *stand-in: EPA GHGRP RY2023, Waste
Management Inc's 15 California facilities* or *computed with your site register (local)*. Columns:
`datapoint,site_id,site_name,county,state,distance_m,named_areas,layers_checked,layers_not_checked,layer_ids,
where,vintage,licence,method,near_m,source,computed_at,query_url,decision,previous_figure,comparable,
comparability_note`. **GeoJSON**: the counted sites with the same properties (coordinates are the customer's
own or EPA's public ones; no CNDDB row carries coordinates, SR-8). **PDF**: one page per datapoint (map snapshot
of that slide's state, the figure, breakdown, site list with named areas, checked / not checked, the chip, the
decision, the re-perform URL pattern) plus a cover page with the not-of-record line, the stand-in line and *"Your
site list stays on this machine"*. **JSON**: the full figure objects, for next year's comparison (#9).
Filename `esg-evidence-<stand-in|register>-<yyyy-mm-dd>.<ext>`.

### 5.8 Local state

Near distance, decisions per datapoint, the loaded register and the previous sheet: **local — not shared**.
Decisions persist in `sessionStorage` under `ev-esg-decisions` (try/catch; the app works without it). The
register and the previous sheet live in memory only and are gone on reload. The stand-in's parsed pack stays in
memory, so going back to the stand-in restores it and never reloads it.

### 5.9 Run

`node build-pack.mjs && node build-standin.mjs && node server.mjs` → `http://localhost:8150/`. Suites: `node
test-evidence.mjs` (live) · `node test-render.mjs` (offline) · with the server up, `CDP_PORT=9150 node drive.mjs
8150` (browser). Screenshots via CDP `Page.captureScreenshot` (Chrome's `--screenshot` paints before the map
loads).

---

## 6. Verify the app

| Suite | What it proves |
|---|---|
| **Live** `test-evidence.mjs` | Every §4 contract re-probed: per layer, the OID field (`FID` for CPAD), `maxRecordCount`, the bound `where` count (2,062 · 79,145 · 139 · 12,765 · 356 · 8,035 · 18,423 · 7,798 · 58) equals the pack manifest, and `lastEditDate` unchanged since the pack (if moved, the suite says *"rebuild the pack"*); GHGRP RY2023 CA 638 / WM 15, RY2024 still 0; Aqueduct served from layer 1; the **§4.7 figures recomputed live** (E4 in 5 · near 4 · not in 6 · not assessed 0; without CPAD identical; NWI in 0; E3 7; S3 5; E1 9 / High+ 8). A moved register turns it red on purpose. **Run it on a different day from 2026-11-12** and record the gap |
| **Offline** `test-render.mjs` | The shipped modules against a DOM + MapLibre stub and a synthetic pack: point-in-polygon with holes and multipolygons; the distance to a polygon edge to 1 m; `classify` returns only the four states; a site outside the coverage is `not assessed`, never `not in`; a missing layer makes the datapoint `not assessed` rather than `not in`; E4 strongest-state order; every figure carries `layers/method/vintage/computedAt/source/standIn`; `defaultDecision` is "with limitation" when KBAs are not checked; SR-6 refuses a comparison across a changed vintage and names it; CSV first two rows and columns; the forbidden strings are absent; no CNDDB row has coordinates; the runtime never reads a `.private` path; the pack parity of §5.2 step 3 on the snapshot |
| **Browser** `drive.mjs` | First paint with real data; `runMapControlsConformance({ tools: {}, expect: { minLayers: 12, scale: { units: "metric" } } })`; Esc order popup → tool → drawer → About → Re-perform → Export menu → selected site → "+N more" → legend restore; three grips resize by drag and arrow keys (caption 360–720, Re-perform 400–800, the controls' Layers/Basemap drawer 260–520), each clamped with `aria-valuenow` following; legend click / shift-click / Esc; light ↔ dark swaps `vt-gray` ↔ `vt-gray-dark`, and an explicit pick outranks it; contrast pairs re-measured ≥ 4.5:1; **no request to OpenFreeMap**; **a loaded register produces zero requests to any host but the app's own origin and the basemap tile hosts, and no request URL or body contains any of its coordinates** (request log, SR-4); the footer line and export titles asserted; first paint (navigate → ready + map idle) is recorded, because classifying against a local pack moves the cost to load time |

**The blip rule for Re-run now.** A live pair that fails, keeps the pack answer and is **shown** without differing
is a network blip, capped at ≤ 2 % of the pairs — **≤ 1 of 60**. Any *differs*, a hidden failure or a second
failure fails the suite.

**Sector checks (SR-1…SR-8).** SR-1: the evidence chip on every caption; Re-perform lists 15 × 4 URLs on E4;
Re-run now reports 60 of 60. SR-2: four-state legend; a hatched `not assessed` site appears when a layer is
blocked in the request log (drive blocks PAD-US cells and asserts the E4 breakdown shows `not assessed` and the
decision flips to "with limitation"). SR-3: footer never dismissible; export titles. SR-4: the line visible;
the request-log assertion; wetlands `not assessed` with its reason after a load; Re-run now disabled. SR-5:
licence tag on every layer row; "figure holds without CPAD". SR-6: loading an exported JSON whose CPAD vintage is
edited to "June 2025" yields *"not comparable — layer version changed: CPAD June 2025 → June 2026"*. SR-7: each
caption names its datapoint; the About lists the frameworks. SR-8: the quad line only, labelled "generalised by
CDFW"; no species point layer exists.

**Demo path (browser, scripted, real clicks).** (1) Open → the Portfolio slide reads *"15 sites · 8 counties ·
source EPA GHGRP RY2023 (stand-in)"*, the stand-in badge shows, the dots read E4 · E3 · S3 · E1 · Decisions.
(2) → E4: the caption reads *"9 of 15 in or within 1 km"* and *"in 5 · near (≤ 1 km, straight-line) 4 · not in
the mapped layers 6 · not assessed 0"*; Kirby Canyon's row names *California red-legged frog (Threatened)*; the
not-checked line names Key Biodiversity Areas; the decision is "with limitation"; Re-perform ▸ → Re-run now →
*"re-performed 60 of 60 — identical"*; near **2 km** → the E4 figure recomputes (the number is recorded at build,
from `standin-live.json`) and E3–E1 do not move. (3) → Decisions → Export → four files exist, carry the title
and the stand-in line, and the CSV holds 9 E4 rows with state `in`/`near`. Screenshots of each moment in light
and dark are **looked at** before the gate, plus `vt-gray` against `osm` on the E4 slide.

---

## 7. Harvest — gaps into `strata/docs/troubleshooting.md`

- **A per-site query is a disclosure of the site.** Screening a customer's register against public ArcGIS
  services sends their coordinates to a third party. Classify against a local layer pack; withhold the layers
  that cannot be packed (NWI) and mark them `not assessed` with the reason.
- **Do not generalise screening geometry.** `maxAllowableOffset` or simplification moves the in/near edge, and
  the re-performed query then disagrees. Pack at `geometryPrecision=6` and prove parity per site.
- **A layer can carry a disclosure figure without carrying its licence.** CPAD publishes no licence: show the
  figure with and without the layer.
- **Library gap:** the `pageChange` emitter is pending (manifest §4), so `exhibit-slides` apps apply slide states
  app-locally; there is no caption-site-list or re-perform widget (§2.8).

## 8. Sources

Every source below is (or, after the next inventory merge, will be) recorded in
`.private/data_sources/data_sources_ca.md` or `data_sources_national.md`:

- D0 EPA GHGRP facilities (Envirofacts) — `data_sources_ca.md` § "EPA GHGRP facilities (Envirofacts)".
- D1 USGS PAD-US 4.1 fee — `data_sources_ca.md` § "USGS PAD-US 4.1 fee (PADUS4_1FeeManagers)".
- D2 CPAD Holdings — `data_sources_ca.md` § "CPAD Holdings (CDFW-hosted)".
- D3 USFWS Critical Habitat — `data_sources_ca.md` § "USFWS Critical Habitat (final / proposed)".
- D4 CDFW ACE ds2739 — `data_sources_ca.md` § "CDFW ACE — terrestrial biodiversity ds2739 / connectivity ds2734 /
  significant habitats ds2721".
- D5 USFWS NWI — `data_sources_ca.md` § "USFWS NWI Wetlands".
- D6 WRI Aqueduct 4.0 Baseline Annual — `data_sources_ca.md` § "WRI Aqueduct 4.0 — Baseline Annual (Esri-hosted)".
- D7 OEHHA CalEnviroScreen 4.0 — `data_sources_ca.md` § "OEHHA CalEnviroScreen 4.0 Results".
- D8 / D9 CAL FIRE FHSZ SRA 2023 + LRA 2025 — `data_sources_ca.md` § "Banking & Financial Services — [BK]"
  (Collateral risk — wildfire, corrected 2026-08-16).
- D10 CA Counties — `data_sources_ca.md` § "Marketing — Catchment & Market Share — [MKT]" (Catchment frame).
- C CNDDB-tracked Elements by Quad ds2853 — `data_sources_ca.md` § "CNDDB-tracked Elements by Quad ds2853".
- Not bound: WDPA, KBA, IUCN Red List (IBAT) — named only; PAD-US v3.0 GAP-status service; CCED; CARI; DWR
  critically overdrafted basins; EPA FRS.
- Standards read 2026-11-12: EFRAG, *2026 Revised ESRS — Technical Advice* (30 Nov 2025): E4, E3, S3, E1;
  GRI 101 Biodiversity 2024 (secondary sources); TNFD core metrics; California SB 253 / SB 261 status (Ninth
  Circuit, 2026-11-09); calands.org (home, *Get CPAD / CCED Data*, site map) for CPAD terms.
- Benchmarks read 2026-11-12: as listed in §1.4.
- Build and design: `recipes/README.md` · `recipes/COMPONENT-MANIFEST.md` §3b, §4, §6c ·
  `strata/docs/guide/app-design.md` · `strata/docs/guide/building-apps.md` · `strata/docs/guide/map-controls.md` ·
  `strata/docs/troubleshooting.md` · `strata/packages/map-controls/README.md`.
