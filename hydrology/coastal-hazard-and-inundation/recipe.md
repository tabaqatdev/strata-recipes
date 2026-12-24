# Recipe — Coastal Hazard & Inundation (Hydrology)

> **State: RECIPE COMPLETE** (2026-11-16). §1 written 2026-11-16 (study); §2–§8 written 2026-11-16 (design, data, verify), every cited source re-probed
> the same afternoon (§4). Template: `ranked-list` ("the countdown"). Ports 8173–8175. California data, English
> only, read-only.
>
> **Correction to §1 made with §2–§8.** The storms are separate model runs, not nested (§4.3, T9): one terminal is
> inside the 20-year extent at +0 m but outside the 100-year extent until +0.25 m. §1's countdown is the
> **100-year** storm's; the other two storms give their own orders (§4.3) and the app never combines them.

## 1. Study — the business, the decision, the number only this app gives

### 1.0 The one business question

> **For a coastal asset list: in what order do the assets go under — at which published USGS CoSMoS
> sea-level-rise step, with the storm condition stated, does each asset first fall inside the producer's
> projected flood extent (vertical datum and model version named), and how many are inside at each step?**

The answer is an **order**, never a score. Each asset gets one of these named results:

| Result | What the producer's maps say | How it is worded |
|---|---|---|
| **First inside at +x m** | The asset is inside CoSMoS's projected flood extent at step +x m with the chosen storm, and outside it at every lower step | "First inside the projected flood extent at **+0.25 m SLR** with the **100-year storm** (CoSMoS SoCal v3.0, m, NAVD88)" |
| **Inside today** | Inside at +0 m — the present-sea-level storm | "Inside at **+0 m** (today's sea level) with the 100-year storm" — sorted first, never called "already lost" |
| **Not inside at any published step** | Outside the extent at every step the producer published for this storm and region | "Not inside at any published step — **not a clearance**" (SR-4) |
| **Outside the model domain** | No CoSMoS run covers the asset's shore | "Outside the CoSMoS study domain — no answer from this model" |
| **Step not published here** | The producer, or the keyless copy the app reads, has no layer for that step in this region | "+3 m — **not modelled for this region**"; "+1.25 m — published by USGS, **not in the keyless copy**" — never "dry" |

Steps are the producer's own, never in-betweens: the app **never interpolates** a +0.6 m answer from +0.5 and
+0.75 m, never blends CoSMoS with NOAA's viewer, and never turns a step into a year on its own authority
(§1.3 shows the State's table beside it, as the State published it).

### 1.1 The decision it drives, and who makes it

- **Decision:** which assets get a **site-specific coastal hazards analysis** (or an adaptation budget line)
  first, and which published scenario the asset owner **discloses against** in a 10-K risk factor, a
  voluntary IFRS S2 report or a utility vulnerability filing. On a list of 20–200 assets the order is the
  decision: the first five go to the engineer this year.
- **Who decides:** the **climate-risk or enterprise-risk lead** at a port-adjacent industrial owner, refiner,
  terminal operator, REIT or investor-owned utility, who signs the physical-risk input; and the **coastal
  engineer or planner** at a consultancy who prepares it — or who prepares a city's sea-level-rise
  vulnerability assessment and needs a first screen of which facilities matter. The **user** is their analyst
  or GIS lead, asked "which scenario, whose model, which datum — and can we show the working?"
- **Cadence:** per disclosure cycle and per asset-list change; re-run whenever the producer issues a new model
  version. The method stays the same; the list and the model version change.
- **Market:** US-California. **The market is where the data is verifiable, not necessarily where the buyer
  is.** CoSMoS is a California product, and that is why the app exists here. The demo stays in one region:
  **the Ports of Los Angeles and Long Beach** (Southern California, CoSMoS v3.0). The East Bay was the first
  choice, but the keyless copy holds **0** CoSMoS polygons in the Oakland box at every step (its Northern
  California release is not reachable keyless).

### 1.2 How the market does this today — benchmarks read 2026-11-16

Each page was opened on the date above (a research pass; NOAA's viewer page and the CoSMoS Los Angeles County
metadata re-opened and matched by me). Claims are the producer's or vendor's own words; where only a search
summary was available the cell says so. Products that are also prospective customers are not named.

| Product | What it does for coastal asset exposure (as read) | Its source | Named SLR step · storm · datum · version | Output | Unit · price |
|---|---|---|---|---|---|
| **USGS CoSMoS / Our Coast Our Future viewer** | CoSMoS "makes detailed predictions of storm-induced coastal flooding, erosion, and cliff failures over large geographic scales"; the viewer is "the platform for data visualization, synthesis, and download of all output products" | USGS — the producer | Steps 0–2 m + 5 m; daily, annual, 20- and 100-year storms; datum only in the data-release metadata (NAVD88, read and matched); versions per region (SoCal 3.0, Central 3.1, Northern California 3.2 "ver. 1h, December 2025") | One scenario's extent / depth on a map at a time; no asset list, no order | Free, public domain |
| **NOAA Sea Level Rise Viewer** | "This screening-level tool uses best-available, nationally consistent datasets"; "Rounding to the nearest half-foot mapping increment … is appropriate"; "should not be used for navigation, permitting, or other legal purposes" (re-read) | NOAA Office for Coastal Management, own lidar inundation | Half-foot steps; "Water levels are relative to the local Mean Higher High Water (MHHW) Datum"; **no storm** | Wet / dry map per step; no asset list | Free |
| **Climate Central Coastal Risk Screening Tool / Coastal Flood Layers** | "Shows land projected to be below annual flood level for various decades"; layers "from the annual flood to the 1-in-1,000-year event" | Own elevation model (CoastalDEM) + IPCC AR6 projections | SSP scenarios × years 2020–2150 × return levels; datum not stated on the pages read | Wet / dry map; no asset list | Map free; layers under an "Annual data license agreement" — price not published |
| **Jupiter Intelligence (ClimateScore Global)** | "Multi-hazard, asset-level metrics with global coverage — 22.3 billion locations, 22k+ metrics per location" | Own model, "IPCC-aligned scenarios" | Storm return periods 2–500 yr (search summary only); datum, step: not stated on the pages read | Metrics per location; no ordering by step | SaaS / enterprise API — price not published |
| **XDI (Cross Dependency Initiative)** | "XDI quantifies the cost of extreme weather and climate change impacts to physical assets"; screening gives a "high level overview of relative material physical risk across multiple assets" | Own analytics across "SSPs, RCPs and NGFS" | Coastal step, storm, datum: not stated on the pages read | Relative risk and cost | Location / asset / portfolio API — "Contact Sales" |
| **Climate X (Spectra)** | "Translate physical risk into actionable, asset-level financial loss metrics"; coastal flooding and storm surge among its hazards | Own models | Not stated on the pages read | "risk ratings, hazard probability and severity metrics" + P&L impact | Price not published |
| **Moody's RMS Climate on Demand** | "Calculate financial impact scores for facilities" and "for portfolios" (developer docs) | Own | Not stated on the page read | Hazard scores, financial impact | Facility / portfolio / API — price not published |
| **First Street** | Coastal surge and high tide in its own flood model (search summary — the product pages sat behind a terms gate, 403 or a TLS error) | Own model | Not read | 1–10 score + annual average loss (search summary) | Commercial data — price not published |
| **Cal-Adapt sea-level-rise inundation** | Shows CoSMoS and a second California model side by side for time windows (search summary — the tool page returned 404) | CoSMoS + CalFloD-3D | Not read | Map | Free |
| **A port's 2018 SLR adaptation study (engineering consultant)** | Vulnerability by SLR amount with a 100-year storm tide (12 in, 24 in, 37 in, 66 in — search summary of a later port presentation; the 10 MB PDF was not read) | Not confirmed | Not read | A static PDF per terminal | Consulting fees |

**What the benchmarks teach the design.**

1. **Nobody orders an asset list by the first published step that floods it.** The public producers show
   one scenario at a time on a map; the vendors put each asset on their own score or loss. "First inside at
   +x m" for **a customer's** list is the gap.
2. **The vendors score; the producers publish grids.** None of the commercial pages read gives a wet/dry
   answer per named step. This app gives only that — no score (SR-3).
3. **No commercial page read states a vertical datum; the storm is explicit only at USGS and Climate
   Central.** Printing "m of SLR · 100-year storm · NAVD88 · CoSMoS SoCal v3.0" on every result is itself the
   transparency the buyer cannot get from a score.
4. **CoSMoS has several version lines in California, and nobody names the version per asset.** The app
   shows region and version on every card and in every export row (SR-6).
5. **The public tools are for anyone and a map; the consultant's study is a PDF.** Neither re-runs on the
   buyer's own list when the model or the list changes; this app does, locally (SR-7).

### 1.3 The standards it answers — read 2026-11-16

Each was opened and read on the date above; quotes are verbatim.

| Standard / instrument | What it says (as read) | What it means for this app |
|---|---|---|
| **USGS CoSMoS — Southern California v3.0, Phase 2** (data release, doi 10.5066/F7T151Q4, 2018; Los Angeles County flood-hazard metadata) | Flood extents are shown "for different SLR scenarios between 0 - 2.0 m (0.25 m increments), and at 5.0 m"; storm events such as "the 1-yr or 100-yr storm event in combination with sea-level rise"; "All data are referenced to NAD83 horizontal datum and NAVD88 vertical datum"; "Flood potential indicates the maximum and minimum areas of flooding extent considering accuracy of the DEM, hydrodynamic model accuracy, and vertical land motion"; "These data can be used … to identify and assess possible areas of vulnerability. These data are not intended to be used for navigation." Use constraint: public domain, "acknowledge the U.S. Geological Survey as the originator" | The step grid is the producer's: **0 → 2.0 m by 0.25 m, then 5.0 m** in Southern California — **no +3 m step there**. Metres, NAVD88. The flood-potential band is the producer's own uncertainty and is shown as theirs, never widened or narrowed. USGS is credited on screen and in every export |
| **USGS CoSMoS programme page** (usgs.gov, Pacific Coastal and Marine Science Center) | Scenarios "ranging from 0 to 2 meters (0 to 6.6 feet), along with an extreme 5-meter (16-foot) scenario"; storm conditions "daily conditions, annual storm, 20-year- and 100-year-return intervals"; CoSMoS 3.0 Southern California and 3.1 Central California are listed; the projections let users "specify degrees of risk tolerance" | The storm is a **picker of the producer's own conditions**, fixed in the panel header — not the spine. The keyless copy the app reads carries three of them (daily average, 20-year, 100-year); the annual storm is named as "published by USGS, not in the keyless copy" |
| **OPC State Sea Level Rise Guidance 2024**, as reproduced in the **California Coastal Commission Sea Level Rise Policy Guidance, Appendix A** (final adopted 2024 update, 13 Nov 2024), Table A-1 | "This table provides median values for sea level scenarios for California, in feet, relative to a year 2000 baseline." 2050: Low 0.5 · Int-Low 0.6 · **Intermediate 0.8** · Int-High 1.0 · High 1.2 ft. 2100: 1.0 · 1.6 · **3.1** · 4.9 · 6.6 ft. "Statewide, sea levels are most likely to rise 0.8 ft (Intermediate Scenario) by 2050"; by 2100 "between 1.6 ft and 3.1 ft (Intermediate-Low to Intermediate Scenarios), although higher amounts are possible." Statewide values were "further regionalized … at each of California's 14 coastal tide gauges" (State Guidance Appendix 2) | The State speaks **feet from a 2000 baseline, by scenario and year**; CoSMoS speaks **metres of SLR, by step**. They are different units and different questions (SR-5). The app shows the State table **as a reference beside the step picker, quoted, in feet** and lets the reader see that +0.25 m ≈ 0.8 ft; it **never** labels a CoSMoS step with a year or scenario itself, because the CoSMoS metadata read does not state that mapping. The tide-gauge-regionalized tables were not read; the statewide table is labelled "statewide" |
| **California SB 272 (2023), Public Resources Code §30985** (chaptered text) | A coastal local government "shall develop a sea level rise plan" in its local coastal program (or a Bay shoreline resiliency plan) including "the use of the best available science", "a vulnerability assessment", "sea level rise adaptation strategies and recommended projects"; economic impact analyses of "costs to critical public infrastructure"; comply "by January 1, 2034"; "'critical public infrastructure' includes … transit, roads, airports, ports, water storage, and conveyance, wastewater treatment facilities, landfills, powerplants, and railroads" (§30985(b)–(e)); guidelines by the Coastal Commission "in close coordination with the Ocean Protection Council" (§30985.2) | Ports, airports and treatment plants are **named** in the statute — exactly the asset classes a countdown ranks. The app is a **first screen** a consultant can run before an LCP vulnerability assessment; it is **not** that assessment or the plan (SR-2) |
| **California SB 261 (climate-related financial risk report)** — status read 2026-11-16 | "On November 18, the Ninth Circuit entered an injunction 'as to the enforcement of Senate Bill 261'" (law-firm alert, 20 Nov 2025); further rulings were not re-read here | **Never a selling line.** The export is a working file for a 10-K risk factor or a voluntary IFRS S2 report; it is not an SB 261 report and says so |
| **NOAA tidal datums** (CO-OPS station datums, epoch 1983–2001, read at the data probe) | Los Angeles 9410660, feet above station datum: MHHW 9.32 · MSL 6.65 · MLLW 3.83 · **NAVD88 4.03** | MHHW sits **5.29 ft (1.61 m) above NAVD88** at the Los Angeles gauge. A tide figure (ft, MLLW/MHHW) and a CoSMoS step (m of SLR, extents in NAVD88) are never shown as one number; where both appear, each carries its unit, datum and station (SR-5) |

Not read here, named for §8: IFRS S2 ¶29(b) (the amount and percentage of assets vulnerable to physical
risks — the IFRS host did not resolve from this network; only a staff-paper title confirms the paragraph),
the OPC State Guidance itself (opc.ca.gov refused, 403 — read through the Coastal Commission's Appendix A),
the CoSMoS Central California v3.1 metadata (the copy the app reads names it in its layer description),
FEMA coastal zones (VE, coastal A, LiMWA — context only), the CPUC climate-vulnerability assessment rule.

### 1.4 Honest scope

- **Read-only, never the system of record.** The asset list, the storm pick, the compare tray and notes live
  in the browser, labelled "local — not shared", and leave only as exports: an **asset × step CSV** (asset,
  first step inside, storm, model and version, unit and datum, inside/outside at every published step, the
  not-of-record line as its first row), a **PDF** and **GeoJSON** with `metadata`. An optional write of the
  asset layer, with its first-step field, to the customer's **own** authenticated ArcGIS service may be
  documented in §5; the signature loop never needs it.
- **Not of record (SR-2):** "Screening only — not a coastal hazards analysis of record, not a Coastal
  Development Permit or LCP vulnerability assessment, not an SB 272 plan, not a disclosure or assurance
  opinion." On screen at every state and on every export.
- **We compute no hazard (SR-3).** One producer, named: **USGS CoSMoS** (version, region, step, storm,
  datum, release date). The app counts assets inside each published extent; it never interpolates between
  steps, never blends CoSMoS with NOAA's Sea Level Rise Viewer (which may appear as a separately labelled
  context layer in feet above MHHW, never counted), never derives a depth from a DEM, never maps a step to a
  year itself.
- **Absence is not safety (SR-4).** "Not inside at any published step" is a named result, worded "not a
  clearance"; "outside the model domain" and "step not published here" are their own states. No "safe",
  "clear" or "no risk" string anywhere.
- **Datums, units and scenarios (SR-5) — core.** Every step says **m of SLR, CoSMoS, extents in NAVD88**;
  the State table says **ft, 2000 baseline, statewide**; a tide station says **ft, its datum, epoch
  1983–2001**. No figure mixes them.
- **Which model, as of when (SR-6).** The app reads **Caltrans' keyless republication** of CoSMoS (USGS's
  own download host refused this network with a bot challenge; the Our Coast Our Future viewer host did not
  resolve). The republication's features carry **no scenario attribute** — the step is the layer name — and
  two layers share the name of the +0 m, 100-year step, so the app binds by **layer id** and states both the
  USGS release (v3.0, 2018) and the copy it reads, dated. FEMA coastal zones, if shown, are **context only,
  uncounted**, with FEMA's own status chip.
- **The customer's assets stay inside (SR-7).** The asset list loads from a local file; point-in-polygon runs
  in the browser; no geocoder, tile host or API receives a customer row.
- **Live feeds: none in the core (SR-1 conditional).** CoSMoS is a vintaged model release. Tide-station
  datums are static reference values. If §2 adds a "today's water level" chip from a NOAA CO-OPS station, it
  carries record time, fetch time, cadence, last-good and an empty state; otherwise §2 states "no live feed".
- **Demo portfolio.** Real public records, labelled **stand-in**: the California Energy Commission's 2016
  list of oil refineries and terminals (as republished by Cal OES; licence not stated — named as such) —
  **7** in the Los Angeles / Long Beach box — and the U.S. Army Corps of Engineers navigation facilities
  (docks; "publicly available without any use restrictions") — **178** in the box — as a second, explained
  layer. Facility names are shown as the public list prints them; the recipe refers to them by role.
- **Not answered here:** which regulatory flood map governs a site today (the flood-map sibling); erosion,
  cliff retreat and groundwater rise (CoSMoS publishes some — not bound in this release); depth, damage or
  loss; any year a step will arrive.
- **English only.** A second-language audience is out of scope by product decision.

### 1.5 The new number — the demo story's "aha"

> **"Of the 7 refineries and terminals on this list, 2 first fall inside USGS's projected flood extent at
> +0.25 m of sea-level rise with a 100-year storm, 2 more at +0.75 m, 1 at +2.0 m and 1 at +5.0 m; 1 is not
> inside at any published step — which is not a clearance. CoSMoS SoCal v3.0, metres, NAVD88; no +3 m step is
> modelled here."**

The State table beside the picker lets the reader see that +0.25 m (≈ 0.8 ft) is the size of the State's
**Intermediate 2050** median and +0.75 m (≈ 2.5 ft) sits between the Intermediate 2090 and 2100 medians —
**the reader** makes that comparison, the app does not.

The ground holds it — counts from the data probe (Ports of LA / Long Beach box, CoSMoS 100-year storm,
Caltrans republication, point-in-polygon in the probe script): refineries & terminals first inside at
**+0.25 m: 2 · +0.75 m: 2 · +2.0 m: 1 · +5.0 m: 1 · never: 1**; docks **97 of 178 already inside at +0 m**
(the points sit on the pier edge — a waterline artefact, explained on screen, which is why the docks are the
second layer and not the headline). Polygons in the box per step: +0 m 55 · +0.25 m 60 · +0.5 m 124 ·
+0.75 m 168 · +1.0 m 169 · +1.5 m 283 · +2.0 m 428 · +3.0 m **0 (not modelled)** · +5.0 m 55. These are
re-probed and pasted as literal output in §4; §1 does not invent them.

No benchmark read produces that sentence (§1.2): the vendors return a score or a loss for a chosen
scenario-year; the public viewers show one scenario at a time over a map, for anyone, without an asset list.
Only an ordering of **one** list against **every** published step of **one** named producer, with the steps it
did not publish named, says which assets go first.

### 1.6 Salvage

None. No earlier recipe or app exists for this pick (the old project's folder is empty). The published line
— *"Surge, sea-level rise and inundation exposure for coastal assets"* — is kept as the published problem
and answered literally: "exposure" is stated as **inside / not inside the named producer's extent at each
published step**, never a score.

## 1.1 Sibling collisions — what each neighbour owns, and what that forbids here

**The flood-map sibling (Flood Hazard Map Portal)** answers *which published regulatory flood maps govern a
site today*, in six named states, and leaves as a screening memo. So this app never counts assets by FEMA
zone, never classifies an asset as "inside the SFHA", and never shows a screening tray or a memo; a FEMA
coastal zone appears here only as an uncounted context layer with its status chip. A coastal site appears in
both apps; the question differs — today's governing map there, future published steps here.

**The watershed sibling (Watershed & Water Resources Portal)** answers *what water record exists for a
project's watershed or basin*, as a nested descent of watershed grains. Nothing of substance overlaps; this
app shows no nested bands and no water-supply figure.

**Apps in other sectors.** A return-period ladder that scores an asset's hazard **band** across perils owns
scoring and the return-period stepper: here the order is by the **sea-level-rise step**, the storm is a fixed
picker, and there is no band, score or composite. A scenario explorer that **swipes** two pathways for a
portfolio owns comparison across pathways: here there is one producer, no second map pane and no swipe. A
one-address multi-peril property report owns the per-address page. Utility network apps own an operator's
network records; this app runs the operator's **own** asset list locally and reads only public layers.

**What the template forbids here:** a screening tray or memo as the protagonist, a bottom dock, nested
watershed bands, a second map pane or swipe, a return-period stepper as the spine, any band, score or
composite.

**Write rule.** The question is answered entirely with local state and exports — no shared write is needed.
The pick survives.

**Verdict:** nothing invalidates the pick. Design consequences for §2: (1) the step picker shows **only the
producer's steps for the region in view**, and an unpublished step is a rendered state, not a dry map; (2)
the State's scenario table is a quoted reference beside the picker, never a label on a step; (3) docks are a
second layer with the waterline note, the refineries and terminals lead.

## 2. UI design spec

`Template: ranked-list` — Ranked List ("the countdown"). Family: **map + left panel** — the rank panel (no
wider than a third of the window) is the protagonist, the map fills the rest. Launches **light** (the product
is a working file for a disclosure or an assessment); dark is offered and both are screenshotted in §6.

**The signature loop.** The asset list enters the rank panel — the stand-in list (7 refineries and terminals)
loads on first paint; the customer's own file (CSV with `lat`/`lon` and an id, or GeoJSON points) replaces it →
each asset is tested **in the browser**, point-in-polygon, against **every published step** of the chosen storm →
the panel lists the assets **in the order they first fall inside** the projected flood extent (lowest step first;
equal steps share a rank and sort by name) with the two named tail groups last → the **step picker** in the panel
header moves the map to that step's extent and marks the cards already inside → the summary line reads
*"K of N inside at +x m with the 100-year storm"* (`recordsChange`) → select a card (`rowSelect`) → the map zooms
and flashes the asset and opens its popup (inside / outside at every published step, unit and datum) → **pin**
cards to the compare tray (local) → **Export** asset × step CSV, PDF, GeoJSON.

**The three demo moments this must make possible.**
1. *Orient* — the app opens on the Ports of Los Angeles and Long Beach: the **7** stand-in refineries and
   terminals (California Energy Commission 2016 list, labelled **stand-in**) are in the rank panel; the storm
   picker reads **100-year**, the step picker **+0 m**, and the map shows CoSMoS's +0 m, 100-year extent with its
   chip *"USGS CoSMoS SoCal v3.0 · 100-year storm · +0 m SLR · m, NAVD88 · keyless copy (Caltrans)"*; the summary
   reads *"0 of 7 inside at +0 m (today's sea level) with the 100-year storm"*.
2. *The number only this app gives* — the panel already shows the countdown: **two at +0.25 m, two at +0.75 m,
   one at +2.0 m, one at +5.0 m, one not inside at any published step**. Step to **+0.25 m** → *"2 of 7 inside"*;
   to **+0.75 m** → *"4 of 7 inside"*; the +3 m button reads *"not modelled for this region"* and never wets the
   map. The State table button shows OPC 2024 (statewide, ft, 2000 baseline) beside the picker, quoted.
3. *The export* — pin the four cards inside by +0.75 m → **Export** → asset × step CSV (first row = the SR-2
   line), PDF (summary + one row per asset, every page footer SR-2) and GeoJSON (`metadata.notOfRecord`).

### 2.0 The boundaries — rules this design is built inside

> This app is read-only and never the system of record. Everything the user builds in it — a site list, an
> asset list, a scenario pick, notes, a shortlist — lives in the browser, is labelled "local — not shared",
> and leaves only as an export the customer's own system ingests. Customer rows are never sent to any
> third-party service: no geocoder, tile host or API receives them, and screening runs in the browser
> against public layers. Demo portfolios are real public records labelled "stand-in", or generated rows
> labelled "SYNTHETIC-DEMO" placed only on real public geometry. We do not model hydrology or hydraulics:
> every hazard or water layer names its producer, study or scenario, datum and effective date, and the app
> never interpolates, blends or extrapolates. Outside a mapped hazard is never "safe"; "not mapped", "not
> studied", "not measured" and "outside the study domain" are named states. Every figure shows its vintage,
> every truncation says "+N more", every distance is straight-line unless a flow network is named. Every
> map carries the standard map controls — the fixed top-right cluster and the full keyless basemap gallery —
> untouched. California data, English only.

**General rules restated.** Never truncate silently (the rank panel's title always holds the total; each step
layer is paged by `resultOffset` and its count in the view asserted). Every figure shows its vintage. "No data
here" is a designed state. No distance is computed (no measure tool). Keyless only — a gated feed is labelled,
never silently substituted (USGS's own download host refused this network; §3 "Not bound"). The "Ask the map" AI
layer is off. **English only.**

**The sector rules, as this app binds them.**

| Rule | The rule here | On screen | In every export |
|---|---|---|---|
| **SR-1 Freshness** | **No live feed.** CoSMoS is a model release, tide datums are static reference values, the stand-in lists are dated registers. The strip says *"No live feed — model release and dated registers"* | The strip | The sources box: *"No live feed"* |
| **SR-2 Not of record** | *"Screening only — not a coastal hazards analysis of record, not a Coastal Development Permit or LCP vulnerability assessment, not an SB 272 plan, not a disclosure or assurance opinion."* | Persistent footer, never dismissible; the first clause also heads every popup | PDF title block and every page footer; CSV first row; GeoJSON `metadata.notOfRecord` |
| **SR-3 The modeller is named — we compute no hazard** | Every step layer carries **producer · model and region version · step · storm · unit and datum · release · the copy read and its date**. The app counts assets inside each published extent; it never interpolates between steps, never blends CoSMoS with NOAA's viewer (a separate, off-by-default context layer in **ft above MHHW**), never maps a step to a year | A chip on every step layer row, the legend and the summary line | Per row: `model`, `model_version`, `storm`, `unit_datum`, `copy`, `copy_read_at` |
| **SR-4 Absence is not safety** | Five named results (§1.0). *"Not inside at any published step — not a clearance"*; *"Outside the CoSMoS study domain — no answer from this model"*; an unpublished step reads *"not modelled for this region"* or *"published by USGS, not in the keyless copy"*, never "dry". No "safe", "clear", "no risk", "low risk" string anywhere | Result line on every card, the two tail groups, the step picker, the legend | `first_step` with the same enumerations; `step_<x>` cells read `inside` · `outside` · `not_modelled` · `not_in_copy` |
| **SR-5 Datums, units, scenarios — core** | Every step is **"+x m SLR"** with **"m, NAVD88"** beside it; the State table is **"ft, relative to a year-2000 baseline, statewide medians (OPC 2024)"**; a tide datum is **"ft above station datum, epoch 1983–2001, station 9410660 Los Angeles"**. No figure mixes them; no step is labelled with a year | Step picker, summary line, State table header, About | `unit_datum` column; the State table, when exported, keeps its own unit line |
| **SR-6 Which model, as of when** | The step chip names **USGS CoSMoS Southern California v3.0 (data release 2018, doi 10.5066/F7T151Q4)** and **the copy the app reads** — *"Caltrans republication (keyless), layer id N, read 2026-11-16"* — with trap T2 stated in About (the copy cites the Central California release for every layer). FEMA coastal zones (context, uncounted) carry *"Esri Living Atlas view of FEMA NFHL, edited 2026-04-15 — mirror"* | Chip per layer; About | `model_version`, `model_doi`, `copy`, `copy_layer_id`, `copy_read_at` |
| **SR-7 The customer's assets stay inside** | The customer's file is parsed in the browser (`FileReader`), never uploaded; testing runs against step polygons already fetched for the view; **no geocoder** (search off); rows without coordinates are counted, not placed. Stand-in rows show the public list's name, type and city only | *"Your file stays on this machine — nothing you load is sent anywhere"*; a **stand-in** chip on the list, the layer row and every stand-in card | Header *"computed with your asset file (local)"* or *"stand-in list: CEC 2016 refineries & terminals (Cal OES copy)"* |
| **SR-8 Standards spoken** | USGS CoSMoS (SoCal v3.0 metadata); OPC State Sea Level Rise Guidance 2024 (Table A-1 as reproduced by the Coastal Commission, 13 Nov 2024); Coastal Commission SLR Policy Guidance 2024; SB 272 — PRC §30985 (critical public infrastructure incl. ports); NOAA tidal datums (CO-OPS, epoch 1983–2001); FEMA coastal zones (context); IFRS S2 ¶29(b) and SB 261 (status: enforcement enjoined pending appeal, 18 Nov 2025) — *as what the export is not* | About panel, each with source and date read | PDF "Standards" box |

**Sibling devices this app must not carry.** The flood-map sibling screens sites into a bottom tray with six
regulatory states and leaves as a memo: nothing here is a tray, a memo or a FEMA-zone count — a FEMA coastal zone
is an uncounted context layer. The watershed sibling descends nested watershed grains: no bands, no grain notice,
no water-record count. A return-period ladder that scores hazard bands owns scoring and the return-period stepper:
the storm here is a three-option picker in the header, never the spine, and there is no band, score or composite.
A scenario explorer swipes two pathways: there is one map and no divider. **No bottom tray as protagonist, no
second map pane, no swipe, no score.**

### 2.1 The skeleton

**Desktop (≥ 1280 px).** Header strip; the rank panel docks left (opens at 400 px; 320 px – 33 vw, resizable by its
right edge, arrow-key operable); the map fills the rest with the standard cluster top-right inside it and the
scale bar bottom-left; the Layers / Basemap drawer opens beside the cluster, never over the panel. The compare tray
is the panel's own footer section (collapsed until a card is pinned), not a bottom dock.

```
┌ HEADER: Coastal Hazard & Inundation · list ▾ [stand-in: refineries & terminals, LA/LB (7) | USACE docks (178) | load your file…]
│         · storm ▾ [100-year | 20-year | daily average] · [Export ▾] · ◐ · About                                       ┐
├ STRIP: USGS CoSMoS SoCal v3.0 (2018) · m of SLR, NAVD88 · keyless copy: Caltrans republication, read 2026-11-16 ·
│ No live feed · local — not shared · Your file stays on this machine                                                  ┤
├ RANK PANEL (400 px) ═══════════════╤ MAP ──────────────────────────────────────────────── ┌ map-controls ────┐ ┤
│ STEP  [+0][+0.25][+0.5][+0.75][+1] │                                                       │ + − ⌂ │ ☰ ▦ ◧ ⛶ │ │
│       [+1.25·n/c][+1.5][+1.75·n/c] │  CoSMoS extent at the chosen step (fill 40/255)       └──────────────────┘ │
│       [+2][+3 · not modelled][+5]  │  assets: circle, colour = first step, white stroke                        │
│ [State table ▸]                    │  principal ports (outline, context)                                        │
│ 2 of 7 inside at +0.25 m with the  │  FEMA coastal zones (context, off) · NOAA SLR viewer (context, off)        │
│ 100-year storm · CoSMoS SoCal v3.0 │                                                                            │
│ · m, NAVD88                        │                                                                            │
│ ┌ 1= ▮ Shore Terminal · stand-in ─┐│                                                                            │
│ │ First inside at +0.25 m  ☐ pin  ││                                              ┌ LEGEND ───────────────┐    │
│ │ ░▮▮▮▮▮▮ · ▮   (0 … 5 m)         ││                                              │ first step · source   │    │
│ └─────────────────────────────────┘│                                              └───────────────────────┘    │
│ ┌ 1= ▮ Marine Terminal 2 …        ┐│                                                                            │
│ ┌ 3= ▮ Wilmington Terminal …      ┐│ scale ▭ (bottom-left, metric)                                              │
│ … ── Not inside at any published   │                                                                            │
│    step (1) — not a clearance ──   │                                                                            │
│ ── Outside the model domain (0) ── │                                                                            │
│ COMPARE · local — not shared (0)   │                                                                            │
├────────────────────────────────────┴────────────────────────────────────────────────────────────────────────────┤
│ FOOTER: Screening only — not a coastal hazards analysis of record, not a Coastal Development Permit or LCP …      │
└──────────────────────────────────────────────────────────────────────────────────────────────────────────────────┘
```

The mini-strip on each card is one cell per producer step (`+0 … +2.0` by 0.25, `+3`, `+5`): filled = inside,
empty = outside, hatched = not modelled here, dotted = not in the keyless copy. It is text-backed (the card's
`aria-label` reads every cell) and never coloured alone.

**Phone (≤ 640 px).** Header wraps to two rows (list ▾, storm ▾ and Export stay on row 1); strip and footer wrap
and are never hidden; the map takes 45 vh with the cluster top-right; the rank panel becomes a bottom sheet with
the step picker as a horizontally scrolling row of ≥ 44 px buttons; the popup opens as a full-width sheet with a
Back button (Esc closes it).

### 2.2 The `AppLayout` sketch (for the record — the build ships the house vanilla pattern, §5)

```jsonc
{
  "version": "1",
  "theme": { "$ref": "§2.3 ThemeSpec" },
  "pages": [{
    "id": "countdown", "type": "fixed",
    "header": { "kind": "flow-row", "children": [
      { "kind": "widget", "widget": { "id": "title", "type": "text", "props": { "as": "h1", "content": "Coastal Hazard & Inundation" } } },
      { "kind": "widget", "widget": { "id": "list", "type": "upload", "props": { "title": "Your assets (replaces the stand-in list)", "mapping": { "id": "asset_id", "label": "name", "lat": "lat", "lon": "lon" } } } },
      { "kind": "widget", "widget": { "id": "storm", "type": "select", "props": { "options": ["100-year", "20-year", "daily average"], "initial": "100-year" } } },
      { "kind": "widget", "widget": { "id": "export", "type": "button", "props": { "label": "Export ▾", "variant": "primary" } } },
      { "kind": "widget", "widget": { "id": "theme", "type": "theme-switch", "props": { "initial": "light" } } },
      { "kind": "widget", "widget": { "id": "strip", "type": "text", "props": { "as": "p", "content": "computed — §2.0 SR-3/SR-6 chip" } } } ] },
    "root": { "kind": "row", "mode": "fixed", "style": { "height": "100%" }, "children": [
      { "kind": "panel", "dock": "left", "width": 400, "minWidth": 320, "maxWidth": "33vw", "title": "Countdown", "children": [
        { "kind": "widget", "widget": { "id": "step", "type": "placeholder", "props": { "label": "step-picker (§2.8 — fallback: select of published steps)" } } },
        { "kind": "widget", "widget": { "id": "summary", "type": "text", "props": { "content": "K of N inside at +x m …" } } },
        { "kind": "widget", "widget": { "id": "rank", "type": "placeholder", "props": { "label": "countdown-list (§2.8 — fallback: table sorted by first_step)" } } },
        { "kind": "widget", "widget": { "id": "compare", "type": "table", "props": { "title": "Compare · local — not shared" } } } ] },
      { "kind": "section", "mode": "fixed", "style": { "flex": "1" }, "children": [
        { "kind": "widget", "widget": { "id": "map", "type": "map", "props": { "config": { "$ref": "layers.json" }, "mapControls": { "$ref": "§2.4" } } } },
        { "kind": "widget", "widget": { "id": "legend", "type": "legend", "props": { "title": "First step · source" } } } ] } ] },
    "footer": { "kind": "widget", "widget": { "id": "not-of-record", "type": "text", "props": { "content": "Screening only — not a coastal hazards analysis of record, not a Coastal Development Permit or LCP vulnerability assessment, not an SB 272 plan, not a disclosure or assurance opinion." } } }
  }],
  "connections": [ "§2.5 — the table is the contract" ]
}
```

### 2.3 Theme — `ThemeSpec` and measured contrast

**Character.** A risk analyst's working file: white paper, a deep-blue accent, tabular numerals for the steps.
The step ramp runs **plum → blue → teal** (earliest first) and **no step is green or red** — green reads "safe"
(SR-4), red reads "score".

```jsonc
"theme": {
  "mode": "light",
  "colors": { "primary": "#0b4f8a", "secondary": "#56606b", "success": "#2f5d8a", "info": "#0b4f8a",
              "warning": "#8a4b00", "danger": "#7a1f5c", "light": "#f4f6f8", "dark": "#0d1117" },
  "fonts": { "scale": "comfortable" },
  "variables": { "--strata-radius-md": "6px", "--strata-motion-base": "200ms" },
  "basemap": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" }
}
```

House tokens (`:root` / `[data-theme=dark]`). Every result is **text plus colour**. **Measured** 2026-11-16 (WCAG
2.x relative luminance, text on the opaque panel and on the app background):

| Token | Role | Light | on panel `#ffffff` | on bg `#f4f6f8` | Dark | on panel `#161b22` | on bg `#0d1117` |
|---|---|---|---|---|---|---|---|
| `--fg` | text | `#1a1f24` | 16.60 | 15.32 | `#e6edf3` | 14.64 | 16.02 |
| `--muted` | secondary · local — not shared | `#56606b` | 6.40 | 5.91 | `#a8b3be` | 8.12 | 8.88 |
| `--accent` | primary · selection · links | `#0b4f8a` | 8.40 | 7.75 | `#8cc4f5` | 9.33 | 10.21 |
| `--res-today` | result: inside today (+0 m) | `#7a1f5c` | 9.64 | 8.90 | `#f0a6d6` | 9.17 | 10.03 |
| `--res-step` | result: first inside at +x m | `#0b4f8a` | 8.40 | 7.75 | `#8cc4f5` | 9.33 | 10.21 |
| `--res-never` | result: not inside at any published step | `#4b5563` | 7.56 | 6.98 | `#b8c0cc` | 9.43 | 10.32 |
| `--res-domain` | result: outside the model domain | `#5b5b5b` | 6.79 | 6.27 | `#bdbdbd` | 9.21 | 10.07 |
| `--res-unpub` | state: step not published here | `#8a4b00` | 6.80 | 6.28 | `#f0b25a` | 9.24 | 10.11 |
| `--standin` | "stand-in" tag | `#9a3412` | 7.31 | 6.74 | `#fdba74` | 10.26 | 11.22 |
| `--local` | compare tray · local state | `#2f5d8a` | 6.88 | 6.35 | `#8fb8e8` | 8.39 | 9.18 |

**Worst case 5.91:1** (light `--muted` on the background); every text pair clears 4.5:1 in both modes. The build
re-measures in the browser by painting each pair into a 1×1 canvas and fails below 4.5:1.

**Data colours (identical in both themes; halos change).** Step ramp for the asset circles and the card swatch:
+0 `#3b0a45` · +0.25 `#5c1a72` · +0.5 `#2c3e91` · +0.75 `#1f5fa8` · +1.0 `#1d7fb8` · +1.5 `#2a9bb5` · +2.0
`#5bb3a8` · +5.0 `#9cc9b0`; not inside at any step — hollow circle `#4b5563`; outside the domain — hollow square
`#5b5b5b`. The ramp is **never the only carrier** (each card prints its step; swatches carry a 1 px `--fg`
outline), so its graphic contrast is not load-bearing; measured against the backgrounds it runs 1.7–14.7:1 light
and 1.2–10.3:1 dark, which is why the outline exists. Circles r 6 px, 1.5 px white (light) / `#0d1117` (dark)
stroke — `esriSMSCircle` (never `esriSMSPath`). CoSMoS extent at the chosen step: fill `#1f5fa8` alpha 40/255,
0.6 px outline `#1f5fa8`. Principal ports: 1 px dashed `#56606b`, no fill. FEMA coastal context: VE / AE outline
only, 0.8 px `#7a1f5c` / `#8a4b00`. Selected: 3 px halo + `flash` ring.

### 2.4 Map controls — **mandatory** (one map)

The app has **exactly one map**; it carries the standard controls.

```jsonc
"mapControls": {
  "basemap": {
    "initial": "vt-gray",
    "recommendedExtras": ["usgs-imagery-topo", "usgs-hydro", "osm"],
    "theme": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" }
  },
  "tools": {},
  "scale": { "units": "metric" }
}
```

| Requirement | This app |
|---|---|
| Package | `@strata/map-controls` **1.0.4** (current 2026-11-16), **vendored** into `app/map-controls/` with `strata/packages/map-controls/scripts/vendor.mjs`; `check-drift.mjs` prints **OK**; never edited — an app-level CSS override is the only customisation |
| Cluster | Top-right inside the map: **zoom in · zoom out · home \| layers · basemap · legend · full screen** — never reordered, hidden or removed. The rank panel docks left; it never covers the cluster; the drawer opens beside the cluster (asserted in §6) |
| Basemap catalog | The **full keyless catalog** through the gallery — *Follow the theme* · *Recommended* · *More basemaps* (OpenStreetMap · Esri · USGS · CARTO, licence-tagged). **Never trimmed or replaced** |
| `recommendedExtras` (3) | `usgs-imagery-topo` — is the asset a tank farm on fill or a wharf (public domain); `usgs-hydro` — the channels and basins the extent follows (public domain); `osm` — terminal and street names when the client asks "which berth" |
| Theme pair | **`vt-gray` / `vt-gray-dark`** — the extent is a 40/255 fill that a colourful basemap drowns; to be compared with `osm` by screenshot in §6. The authored basemap wins on mount; light ↔ dark swaps the pair; an explicit pick outranks the theme |
| OpenFreeMap | **Never.** No request to it may appear in the network log (§6) |
| Tools | **none.** search — off: a user would type a client address and a geocoder must never receive a customer row (SR-7). measure — off: the question is "inside or not at a step", and a distance to an extent edge would read as a margin of safety the producer never published (SR-4). draw · locate · print — off: assets come from a file; nobody is located; the PDF is the print product |
| Scale bar | **On, metric** — the steps are in metres and the reader compares the extent with wharf lengths |
| Drawer | Resizable (260–520 px), arrow-key operable |
| Esc | `if (controls.escape()) return;` first (popup → drawer), then the app's steps: close the **State table** → close the Export menu → close **About** → release the selected card → clear the **legend filter** → leave the compare view. Esc never clears the pins or the list |
| Layers | One `LayerDescriptor` per layer, top first — `flash`, `selected`, `assets`, `ports` (context), `fema-coastal` (context, off), `noaa-slr` (context, off, tiles), `cosmos-step` (the chosen step's extent) — each with `about` (what · producer · model + version · step · storm · unit + datum · release · copy + read date · licence · coverage), `services` (URL for *Technical details*), legend HTML and `zoomTo()`. `topLayers: ["flash", "selected"]` |
| Labels | `text-font: DEFAULT_TEXT_FONT`; no app `setGlyphs` |
| Map | `preserveDrawingBuffer: true` (the PDF embeds a snapshot); `transformRequest: basemapTransformRequest(catalog)` |
| Conformance | `drive.mjs` runs `runMapControlsConformance({ tools: {}, expect: { minLayers: 5, scale: { units: "metric" } } })` |

### 2.5 Connections — the wiring contract (floor 3; this app wires 10)

| # | from | trigger | to | action | options | What the reader sees | React path today |
|---|---|---|---|---|---|---|---|
| 1 | `list` | `recordsChange` | `rank`, `map`, `summary` | test + reorder (app-local) | rows with coordinates; null rows counted | The stand-in list is replaced by *"your assets (local)"*; the countdown reorders; *"3 rows have no coordinates — not placed"* | `upload` publishes an output |
| 2 | `storm` | `filterChange` | `rank`, `map`, `summary`, `step` | re-test against that storm's layers (app-local) | `{ storms: ["100-year","20-year","daily average"] }` | The countdown and the step picker switch to that storm's published steps; the chip names it | app-local |
| 3 | `step` | `rangeSelect` | `map` | swap the extent layer (app-local) | `{ step }` — only published steps are selectable | The map shows that step's extent; an unpublished step shows the designed state and no extent | app-local |
| 4 | `step` | `rangeSelect` | `rank`, `summary` | mark cards inside (app-local) | `{ step }` | Cards inside at or below the step are marked *"inside at this step"*; *"K of N inside at +x m with the 100-year storm"* | app-local |
| 5 | `rank` | `recordsChange` | `summary`, `legend` | recount | `{ key: "asset_id" }` | The summary and the legend's per-step counts recompute | `recordsChange` ships |
| 6 | `rank` | `rowSelect` | `map` | `zoomTo` + `flash` | `{ layerId: "assets", key: "asset_id" }` | The map frames the asset and flashes it | `AttributeTablePanel` emits `source:"table"` |
| 7 | `rank` | `rowSelect` | `map` | open popup (app-local) | `{ key: "asset_id" }` | The popup lists inside / outside at every producer step, unit and datum | app-local |
| 8 | `map` | `featureSelect` on `assets` | `rank` | select card | `{ key: "asset_id" }` | The card scrolls into view and highlights | the map is a bus sink; app-local |
| 9 | `rank` | pin | `compare` | add / remove (app-local) | `{ key: "asset_id" }` | The compare section counts pins, *"local — not shared"* | app-local |
| 10 | `export` | `buttonClick` | — | `export` (app-local) | `{ shape: "asset-by-step", rows: pinned or all }` | CSV + PDF + GeoJSON | `export` has no dispatcher; app-local |

The theme swap (`vt-gray` ↔ `vt-gray-dark`) is built into the map controls and is not counted.

**Keyboard.** `↑`/`↓` move through cards · `Enter` selects / releases · `P` pins / unpins · `←`/`→` move the step
(published steps only) · `S` cycles the storm · `L` `B` `G` `F` the map keys · `Esc` unwinds one step per press
(§2.4). **Deep link:** `?storm=&step=&asset=&pins=` round-trips (stand-in ids only; with a customer file loaded the
link carries only `storm` and `step`).

### 2.6 The countdown — results, order, steps and the designed states

**Steps.** The producer's Southern California grid is `+0 · +0.25 · +0.5 · +0.75 · +1.0 · +1.25 · +1.5 · +1.75 ·
+2.0 · +5.0 m` (§1.3). The keyless copy carries `+0 · +0.25 · +0.5 · +0.75 · +1.0 · +1.5 · +2.0 · +3.0 · +5.0`
per storm (layer ids §3). The picker shows the union, each in one of three states:
**published and read** (selectable) · **"published by USGS, not in the keyless copy"** (+1.25, +1.75; disabled,
dotted) · **"not modelled for this region"** (+3.0 in the LA/LB region — the copy's +3 m layers carry districts 4
and 5 only, §4.2; disabled, hatched). Steps never interpolate. **Storms are separate model runs** (T9): switching the storm re-tests every asset from
that storm's own layers; no "worst of the storms" figure exists.

**Testing.** For each asset point and each readable step: inside = point-in-polygon (even-odd over all rings,
boundary inclusive) against that step's polygons fetched for the list's extent. **First step** = the lowest
readable step that is inside. An asset is **outside the model domain** when it lies farther than the domain test
allows — the copy has no domain polygon, so the test is: no polygon of the **+5 m** layer for the chosen storm
within the asset's Caltrans district bounding box *and* no polygon of any step within 2 km straight-line; it reads
*"Outside the CoSMoS study domain — no answer from this model (no projected extent at any step within 2 km)"* and
the 2 km is printed. (In the stand-in list, 0 assets meet it; the offline suite has a fixture for it.)

**Order.** First step ascending; **inside today (+0 m)** first; equal first steps share a rank (`1=`, `3=`) and sort
by name; then the tail groups **"Not inside at any published step (n) — not a clearance"** and **"Outside the
model domain (n)"**, each named and counted. Ranks never jump an unpublished step.

**The summary line.** *"K of N inside at +x m with the <storm> storm · CoSMoS SoCal v3.0 · m, NAVD88"* — K counts
assets whose first step ≤ x. At an unpublished step: *"+3.0 m is not modelled for this region — no count"* — every step label carries one decimal from +1 m up (+1.0 · +2.0 · +3.0 · +5.0).

**Designed states.**

| State | Text |
|---|---|
| Loading a step | *"Reading CoSMoS +0.75 m, 100-year (Caltrans copy)… n of m pages"* |
| A step layer failed | the step button reads *"unavailable at 19:42 — retrying"*; the cards keep their last computed results with *"step +0.75 m not re-read"*; never a blank countdown. **A step that fails before any good read** leaves the assets it blocks undetermined, and their card says so: *"Undetermined until +0.75 m is read (unavailable — retrying); outside at every step read below it (…)"* — never a first step above it |
| Empty list | *"No assets loaded — load your file or choose a stand-in list"* |
| No asset placed | *"0 of n rows have coordinates — nothing to test"* |
| Docks list chosen | a notice: *"Dock points sit on the pier edge: 97 of 178 are inside at +0 m — they mark the waterline, not a building"* (trap T5) |
| Customer file loaded | *"Your file stays on this machine — nothing you load is sent anywhere"* |
| State table open | the OPC 2024 Table A-1 rows for 2030–2150 (all 13; Coastal Commission Appendix A, p. 290), the five scenarios (headers Int-Low / Int-High with the full names in `title`), in its own scroll box (≤ 42 vh), *"ft, relative to a year-2000 baseline, statewide medians"*, the source line, and *"The app does not assign a year to a CoSMoS step."* |

### 2.7 Capability sweep

| Capability | Where this design uses it — or why it does not |
|---|---|
| Countdown list (app-local `countdown-list`) | **The signature** — rank numerals by first step, tail groups, mini-strip, pins |
| Step picker (app-local) | The producer's steps with their three states |
| `map` + `mapControls` | One map; §2.4 |
| `legend` (interactive) | Step ramp with per-step counts + layer rows with producer · version · copy date. **Filters, never fades**: click shows / hides a first-step class, shift-click shows only that class (again: all), Esc clears; the cards and circles follow, the hidden rows are struck through, and the summary, the legend counts and the panel title keep the whole denominator (*"showing 4 of 7 (legend filter — Esc clears)"*); a hidden tail group keeps its count (*"(1) — not a clearance — hidden by the legend filter"*), never "(0)" |
| `upload` | The customer's asset file — browser only (SR-7) |
| `select` | Storm picker (three of the producer's conditions in the copy) |
| `table` | Compare section (pinned) |
| `button` + menu | Export ▾ (CSV · PDF · GeoJSON) · State table |
| `theme-switch` | Light / dark; the basemap follows |
| `panel` (resizable, docked) | Rank panel (left, 320 px – 33 vw) |
| `text` | Strip, footer, summary, designed states, About |
| Processing (point-in-polygon) | In the domain module, in the browser — no server, no engine |
| Live polling | **Not used** — no live feed (SR-1) |
| Export / report | Asset × step CSV + PDF + GeoJSON (§5.7) |
| `setUrlParam` / deep link | `?storm=&step=&asset=&pins=` |
| `measure` · `search` · `draw` · `locate` · `print` | Off (§2.4) |
| `kpi` / `gauge` / `chart` | Not used — the summary is one counted sentence; a gauge would imply a threshold |
| Score / band / composite / return-period stepper | **Never** — SR-3 and a sibling's device |
| `swipe` / `compare` panes / nested bands / time slider | Not used — sibling devices; steps are not years |
| `carto` / `query` / `date-filter` | Not used |
| `data-actions` / `share` / `bookmarks` | Not used — pin and Export are the actions; the deep link is the share |
| Routing / drive time | Not used |
| `edit` · `updateRecord` · `@strata/auth-arcgis` | Optional write-back only (§5.9), never in the loop |
| Arcade | Not used — every renderer is field-based |
| Ask (AI) | Off in this release |
| **i18n / bilingual** | **Deliberately not used: English-only product decision** |

### 2.8 New-widget blocks — each ships with its fallback

1. **`countdown-list`** — ordered cards with shared ranks, tail groups, a per-step mini-strip, pins, a title that
   always shows the total, `rowSelect` and `recordsChange`. Props `{ rows, stepField, steps, stepStates, pinKey }`.
   **Fallback:** `table` sorted by `first_step` with a text column per step (loses the cards and the mini-strip,
   keeps the order and every cell).
2. **`step-picker`** — a segmented control over the producer's steps with three states (read · not in copy · not
   modelled) and arrow-key movement over readable steps only. **Fallback:** a `select` of readable steps plus a
   `text` listing the unreadable ones.

## 3. Data sources

Every bound layer is keyless and answered `Origin: http://localhost:8173` with CORS on 2026-11-16 (§4), so
`server.mjs` proxies nothing. "OID" is what each service declares and what `returnIdsOnly` returns — read, never
assumed. Every query asks `outSR=4326`, the list's envelope, and pages by `resultOffset`; the received count is
asserted against `returnCountOnly` for the same envelope.

| # | Role (layer id) | Authority | URL | Fields bound | OID | Vintage | Empty state | Traps |
|---|---|---|---|---|---|---|---|---|
| C1 | **CoSMoS extents, 100-year storm** (`cosmos-step`) — steps +0 · +0.25 · +0.5 · +0.75 · +1.0 · +1.5 · +2.0 · +3.0 · +5.0 = layers **9 · 10 · 11 · 12 · 13 · 14 · 15 · 16 · 17** | USGS CoSMoS (SoCal v3.0, doi 10.5066/F7T151Q4, public domain), **republished by Caltrans** (`HQstatewide/DEA_CoSMoS_SLR`) | `https://caltrans-gis.dot.ca.gov/arcgis/rest/services/HQstatewide/DEA_CoSMoS_SLR/FeatureServer/<id>` | geometry; `DIST` (Caltrans district) only for the domain test | `OBJECTID` | USGS release 2018; the copy publishes no edit date — "read 2026-11-16" | *"Not inside at this step"*; +3.0 in D7 → *"not modelled for this region"* | T1 T2 T3 T4 T9 |
| C2 | **CoSMoS extents, 20-year storm** — same steps = layers **19 – 27** | as C1 | `…/FeatureServer/<19–27>` | as C1 | `OBJECTID` | as C1 | as C1 | T1 T2 T3 T9 |
| C3 | **CoSMoS extents, daily average conditions** — same steps = layers **0 – 8** | as C1 | `…/FeatureServer/<0–8>` | as C1 (layer 0 also carries `COUNTY`) | `OBJECTID` | as C1 | as C1 | T1 T2 T3 T9 |
| A1 | **Stand-in list — refineries & terminals** (`assets`) | California Energy Commission 2016 list, **republished by Cal OES** — licence not stated (named as such) | `https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/CA_OilRefineriesandTerminals/FeatureServer/0` | `OBJECTID` `TCN_RCN` `Company` `Type_` `Name` `City` | `OBJECTID` | list 2016; layer edited 2019-06-10 | replaced by the customer's file | T6 |
| A2 | **Stand-in list — USACE docks** (alternative list) | U.S. Army Corps of Engineers Navigation Facilities, hosted by BTS — "publicly available without any use restrictions" | `https://services7.arcgis.com/n1YM8pTrFmm7L4hs/ArcGIS/rest/services/Docks/FeatureServer/0` | `OBJECTID` `NAV_UNIT_NAME` `FAC_TYPE` `PORT_NAME` | `OBJECTID` | edited 2026-09-30 | as A1 | T5 |
| X1 | **Principal ports** (`ports`, context) | USACE via BTS | `https://services7.arcgis.com/n1YM8pTrFmm7L4hs/ArcGIS/rest/services/Principal_Ports/FeatureServer/0` | `PORTNAME` `TYPE` (never `RANK` — a tonnage rank is not this app's order) | `OBJECTID` | edited 2026-07-14 | none in view → no outline | — |
| X2 | **FEMA coastal zones** (`fema-coastal`, context, off, **uncounted**) | Esri Living Atlas view of FEMA NFHL — Esri Master License Agreement | `https://services5.arcgis.com/7weheFjxuNkGGiZi/arcgis/rest/services/USA_Flood_Hazard_Areas_view/FeatureServer/0` `where FLD_ZONE IN ('VE','AE') AND DFIRM_ID LIKE '06%'` | `FLD_ZONE` `ZONE_SUBTY` `SFHA_TF` `DFIRM_ID` | `OBJECTID` | edited 2026-04-15 (mirror) | none in view | T7 |
| X3 | **NOAA Sea Level Rise Viewer** (`noaa-slr`, context, off, **tiles only**) | NOAA Office for Coastal Management — ft above MHHW, no storm | `https://coast.noaa.gov/arcgis/rest/services/dc_slr/slr_{N}ft/MapServer/tile/{z}/{y}/{x}` | none (raster) | n/a | not stated by the service | — | T8 |
| R1 | **Tide datums** (About / State-table reference, static) | NOAA CO-OPS | `https://api.tidesandcurrents.noaa.gov/mdapi/prod/webapi/stations/9410660/datums.json?units=english` (and 9410678) | `MHHW` `MSL` `MLLW` `NAVD88` `epoch` | n/a | epoch 1983–2001 | — | — |

**Proprietary lane (the customer's own).** The customer's asset list (CSV with `lat`/`lon` and an id, or GeoJSON
points) loads in the browser and replaces A1/A2. It is never sent anywhere; no geocoder is wired.

**Not bound, and why.** **USGS's own CoSMoS download and viewer hosts** (ScienceBase answered 403 with a bot
challenge; the Our Coast Our Future map host did not resolve from our network) — named in About as the
producer, never called. **CoSMoS Northern California v3.2** (the East Bay) — no keyless service found; the copy
has 0 polygons in the Oakland box at every step. **CoSMoS flood-potential (min/max) layers, depth grids, erosion,
cliff and coastal-squeeze layers** — published by USGS; the copy carries cliff and squeeze layers (28–45) but they
answer a different question (shoreline change) and are not bound this release. **The +1.25 / +1.75 m extents and
the annual storm** — published by USGS, absent from the copy (the picker says so). **NOAA SLR viewer `export`** —
returns one blank image everywhere for 3 ft (T8). **Cal OES critical wastewater plants** — 6 statewide, 0 in the
box; too thin for a list. **Commercial models and scores** — paid; named in About as what the customer may bring.

## 4. Verify — commands and literal responses

Probed **2026-11-16 16:50–16:55Z** by Python 3.12 `urllib` with `Origin: http://localhost:8173` and
`User-Agent: strata-hy12-probe/1.0`; the LA/LB box is `-118.3,33.7,-118.15,33.79` (lon/lat). For each layer:
`?f=json`, `returnIdsOnly`, `returnCountOnly` for the whole layer and for the box, `where 1=0`, an `OPTIONS`
preflight and a two-row sample. The same layers were probed twice earlier the same day (HY.03 morning and a
re-probe 20 min apart) with identical counts. Literal output follows; `…` marks only where a long line was cut.

### 4.1 The service, and C1 — the 100-year steps

```
http 200 acao http://localhost:8173
layers: [(0,'CoSMoS_Avg_SLR000') … (8,'CoSMoS_Avg_SLR500'), (9,'W100_SLR000'), (10,'W100_SLR025'), (11,'W100_SLR050'),
 (12,'W100_SLR075'), (13,'W100_SLR100'), (14,'W100_SLR150'), (15,'W100_SLR200'), (16,'W100_SLR300'), (17,'W100_SLR500'),
 (18,'W100_SLR000'), (19,'W020_SLR000') … (27,'W020_SLR500'), (28–36 CliffEdgePositions_SLR_025…500), (37–45 coastal_squeeze_SLR025…500)]
serviceDescription: The Coastal Storm Modeling System (CoSMoS) makes detailed predictions (meter-scale) over large geographic
scales (100s of kilometers) of storm-induced coastal flooding and erosion for both current and future SLR scenarios, as well
as long-term shoreline change and cliff retreat. …
```

```
### CoSMoS layer 9  2026-11-16T16:50:19+00:00
`https://caltrans-gis.dot.ca.gov/arcgis/rest/services/HQstatewide/DEA_CoSMoS_SLR/FeatureServer/9`
http: 200 in 1.1s · acao: http://localhost:8173
name: W100_SLR000 | type: Feature Layer | geometryType: esriGeometryPolygon
objectIdField (layer json): OBJECTID | maxRecordCount: 2000
lastEditDate: None
copyright: Barnard, P.L., Erikson, L.H., Foxgrover, A.C., Limber, P.L., O'Neill, A.C., and Vitousek, S., 2018, Coastal Storm
Modeling System (CoSMoS)  U.S. Geological Survey data release, https://doi.org/10.5066/P9NUO62B.
fields: ['OBJECTID', 'DIST', 'Shape__Area', 'Shape__Length']
returnIdsOnly objectIdFieldName: OBJECTID | ids: 7867
count where '1=1' : 7867
count in LA/LB box: 55
count where 1=0: 0
OPTIONS preflight: 200 http://localhost:8173
sample: [{"OBJECTID": 5363, "DIST": 7}, {"OBJECTID": 5365, "DIST": 7}]
```

Layers 10–17 answered the same way (`http 200`, `acao http://localhost:8173`, OID `OBJECTID` from both the layer
JSON and `returnIdsOnly`, fields `OBJECTID · DIST · Shape__Area · Shape__Length`, `where 1=0` → 0, `OPTIONS 200`,
`lastEditDate None`, the same copyright line):

```
layer  name          ids (whole layer)  count in LA/LB box  sample
10     W100_SLR025   7004               60                  [{"OBJECTID": 3657, "DIST": 7}, {"OBJECTID": 3658, "DIST": 7}]
11     W100_SLR050   7337               124                 [{"OBJECTID": 3446, "DIST": 7}, {"OBJECTID": 3447, "DIST": 7}]
12     W100_SLR075   8115               168                 [{"OBJECTID": 3518, "DIST": 7}, {"OBJECTID": 3519, "DIST": 7}]
13     W100_SLR100   9460               169                 [{"OBJECTID": 4158, "DIST": 7}, {"OBJECTID": 4159, "DIST": 7}]
14     W100_SLR150   9895               283                 [{"OBJECTID": 4940, "DIST": 7}, {"OBJECTID": 4944, "DIST": 7}]
15     W100_SLR200   9562               428                 [{"OBJECTID": 3989, "DIST": 7}, {"OBJECTID": 3990, "DIST": 7}]
16     W100_SLR300   2183               0                   []
17     W100_SLR500   8887               55                  [{"OBJECTID": 4129, "DIST": 7}, {"OBJECTID": 4133, "DIST": 7}]
18     W100_SLR000   5539               1                   [{"OBJECTID": 6, "DIST": 7}]
```

### 4.2 The step grid is not the same in every district (T3) and two layers share a name (T1)

```
### DIST groups per 100-yr layer
9 [(4, 2965), (5, 2887), (7, 1081), (11, 721), (12, 213)]
13 [(4, 4183), (5, 2131), (7, 1420), (11, 1249), (12, 477)]
15 [(4, 3856), (5, 2204), (7, 2069), (11, 1037), (12, 396)]
16 [(4, 236), (5, 1947)]
17 [(4, 3615), (5, 2479), (7, 1662), (11, 739), (12, 392)]
18 [(4, 2988), (5, 1054), (7, 410), (11, 932), (12, 155)]
```

The +3 m layer (16) holds districts 4 and 5 only. The producer's Southern California release has no 3 m step
(§1.3: "0 - 2.0 m (0.25 m increments), and at 5.0 m"), so in district 7 the +3 m button is *"not modelled for this
region"*. Layer 18 is a second `W100_SLR000` with different content (5,539 vs 7,867 features; 1 vs 55 in the box):
**bind by layer id, never by name.**

### 4.3 C2 / C3 — the 20-year and daily-average steps

```
### CoSMoS layer 19  2026-11-16T16:53:23+00:00
http: 200 in 1.0s · acao: http://localhost:8173
name: W020_SLR000 | type: Feature Layer | geometryType: esriGeometryPolygon
objectIdField (layer json): OBJECTID | maxRecordCount: 2000
fields: ['OBJECTID', 'DIST', 'Shape__Area', 'Shape__Length']
returnIdsOnly objectIdFieldName: OBJECTID | ids: 7151
count in LA/LB box: 50
count where 1=0: 0
OPTIONS preflight: 200 http://localhost:8173

### CoSMoS layer 0  2026-11-16T16:53:15+00:00
http: 200 in 0.9s · acao: http://localhost:8173
name: CoSMoS_Avg_SLR000 | type: Feature Layer | geometryType: esriGeometryPolygon
objectIdField (layer json): OBJECTID | maxRecordCount: 2000
fields: ['OBJECTID', 'COUNTY', 'DIST']
returnIdsOnly objectIdFieldName: OBJECTID | ids: 6188
count in LA/LB box: 28
count where 1=0: 0
OPTIONS preflight: 200 http://localhost:8173
```

The countdown for the other two storms, from the same live layers (probe B, 17:04–17:15Z; vector columns
`+0 · +0.25 · +0.5 · +0.75 · +1.0 · +1.5 · +2.0 · +3.0 · +5.0`):

```
### countdown, 20-year storm (layers 19–27), LA/LB box 2026-11-16T17:04:17+00:00
layer 19 +0.00 m polygons in box: 50
layer 20 +0.25 m polygons in box: 50
layer 21 +0.50 m polygons in box: 71
layer 22 +0.75 m polygons in box: 127
layer 23 +1.00 m polygons in box: 102
layer 24 +1.50 m polygons in box: 198
layer 25 +2.00 m polygons in box: 346
layer 26 +3.00 m polygons in box: 0
layer 27 +5.00 m polygons in box: 51
 Chemoil Terminals Corporation      [0, 0, 0, 0, 0, 0, 0, 0, 1] first +5.00
 NuStar                             [1, 1, 1, 1, 1, 1, 1, 0, 1] first +0.00
 Petro-Diamond Incorporated         [0, 0, 0, 0, 0, 0, 0, 0, 1] first +5.00
 Tesoro                             [0, 0, 1, 1, 1, 1, 1, 0, 1] first +0.50
 Valero Refining Co. (Ultramar)     [0, 0, 0, 0, 1, 1, 1, 0, 1] first +1.00
 Phillips 66 Co                     [0, 0, 0, 0, 0, 0, 0, 0, 0] first never
 Valero Energy Group                [0, 0, 0, 0, 1, 1, 1, 0, 1] first +1.00
refinery/terminal tally: {'+0.00': 1, '+0.50': 1, '+1.00': 2, '+5.00': 2, 'never': 1}
dock tally: {'+0.00': 98, '+0.50': 3, '+0.75': 2, '+1.00': 4, '+1.50': 12, '+2.00': 9, '+5.00': 48, 'never': 2}

### countdown, daily average storm (layers 0–8), LA/LB box 2026-11-16T17:09:51+00:00
layer 0 +0.00 m polygons in box: 28
layer 1 +0.25 m polygons in box: 68
layer 2 +0.50 m polygons in box: 77
layer 3 +0.75 m polygons in box: 148
layer 4 +1.00 m polygons in box: 147
layer 5 +1.50 m polygons in box: 196
layer 6 +2.00 m polygons in box: 250
layer 7 +3.00 m polygons in box: 0
layer 8 +5.00 m polygons in box: 57
 Chemoil Terminals Corporation      [0, 0, 0, 0, 0, 0, 0, 0, 1] first +5.00
 NuStar                             [0, 0, 1, 1, 1, 1, 1, 0, 1] first +0.50
 Petro-Diamond Incorporated         [0, 0, 0, 0, 0, 0, 0, 0, 1] first +5.00
 Tesoro                             [0, 0, 0, 1, 1, 1, 1, 0, 1] first +0.75
 Valero Refining Co. (Ultramar)     [0, 0, 0, 0, 0, 1, 1, 0, 1] first +1.50
 Phillips 66 Co                     [0, 0, 0, 0, 0, 0, 0, 0, 0] first never
 Valero Energy Group                [0, 0, 0, 0, 0, 1, 1, 0, 1] first +1.50
refinery/terminal tally: {'+0.50': 1, '+0.75': 1, '+1.50': 2, '+5.00': 2, 'never': 1}
dock tally: {'+0.00': 97, '+0.25': 1, '+0.50': 2, '+0.75': 2, '+1.00': 2, '+1.50': 14, '+2.00': 9, '+5.00': 49, 'never': 2}
```

**T9 — the storms are separate model runs, not nested.** One terminal is inside the **20-year** extent at +0 m
but outside the **100-year** extent until +0.25 m; one terminal is inside the 100-year extent at +2.0 m but inside
the 20-year extent only at +5.0 m. Each storm's countdown stands alone: the app never infers one storm's answer
from another's, never shows "worst of the storms", and the storm picker re-tests from that storm's own layers.
Within one storm every vector above is monotonic in step; the domain still never assumes it (a cell outside after
an inside cell prints as published).

### 4.4 A1 / A2 — the stand-in lists

```
### refineries & terminals (CEC 2016, Cal OES)  2026-11-16T16:53:38+00:00
`https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/CA_OilRefineriesandTerminals/FeatureServer/0`
http: 200 in 0.8s · acao: *
name: Critical_Infrastructure__CA_OilRefineryandTerminal_CEC2016 | type: Feature Layer | geometryType: esriGeometryPoint
objectIdField (layer json): OBJECTID | maxRecordCount: 2000
lastEditDate: 2019-06-10
copyright:
fields: ['OBJECTID', 'TCN_RCN', 'Company', 'Type_', 'Address', 'Street', 'City', 'State', 'Zip', 'Reporting_', 'Stored_Cru',
'Alias', 'Name', 'Latitude', 'Longitude']
returnIdsOnly objectIdFieldName: OBJECTID | ids: 80
count where '1=1' : 80
count in LA/LB box: 7
count where 1=0: 0
OPTIONS preflight: 200 *
sample: [{"OBJECTID": 7, "TCN_RCN": "T-XX-CA-0001", "Company": "Chemoil Terminals Corporation", "Type_": "Terminal",
"Address": "1004", "Street": "Pier F Ave", "City": "Long Beach", "State": "CA", "Zip": 90802, "Reporting_": "Y",
"Stored_Cru": " ", "Alias": "Chemoil Terminals Corporation, Long Beach Terminal", "Name": "Long Beach Terminal",
"Latitude": 33.751676, "Longitude": -118.208728}, …]

### docks (USACE, BTS)  2026-11-16T16:53:42+00:00
`https://services7.arcgis.com/n1YM8pTrFmm7L4hs/ArcGIS/rest/services/Docks/FeatureServer/0`
http: 200 in 0.6s · acao: *
name: Navigation Facilities (Dock) | type: Feature Layer | geometryType: esriGeometryPoint
objectIdField (layer json): OBJECTID | maxRecordCount: 2000
lastEditDate: 2026-09-30
copyright: U.S. Army Corps of Engineers
fields: ['OBJECTID', 'LATITUDE', 'LONGITUDE', 'LOC_DOCK', 'NAV_UNIT_ID', 'NAV_UNIT_GUID', 'UNLOCODE', 'NAV_UNIT_NAME',
'FAC_TYPE', 'DATA_RECORD_STATUS', … 'PORT', 'PORT_NAME', 'PSA', 'PSA_NAME', 'MILE', 'BANK' …]
returnIdsOnly objectIdFieldName: OBJECTID | ids: 20563
count where '1=1' : 20563
count in LA/LB box: 178
count where 1=0: 0
OPTIONS preflight: 200 *
sample: [{"OBJECTID": 1047, "NAV_UNIT_NAME": "PORT OF LONG BEACH, PIER T BERTHS 132-140", "FAC_TYPE": "Dock",
"PORT_NAME": "Port of Long Beach, CA"}, {"OBJECTID": 1715, "NAV_UNIT_NAME": "US MILITARY TERMINALS 1-4", "FAC_TYPE": null,
"PORT_NAME": "Port of Long Beach, CA"}]
```

The docks item's licence line, read at the data probe: *"This data set is publicly available without any use
restrictions"*. The refineries layer carries no copyright and no licence text: **"licence not stated"** is
printed beside it.

### 4.5 X1 / X2 — context layers

```
### principal ports (BTS)  2026-11-16T16:53:47+00:00
http: 200 in 0.5s · acao: *
name: Principal_Ports | type: Feature Layer | geometryType: esriGeometryPolygon
objectIdField (layer json): OBJECTID | maxRecordCount: 2000
lastEditDate: 2026-07-14
copyright: U.S. Army Corps of Engineers
fields: ['OBJECTID', 'RANK', 'PORT', 'TYPE', 'PORTNAME', 'TOTAL', 'DOMESTIC', 'FOREIGN_', 'IMPORTS', 'EXPORTS', 'Shape__Area', 'Shape__Length']
returnIdsOnly objectIdFieldName: OBJECTID | ids: 150
count in LA/LB box: 2
OPTIONS preflight: 200 *
sample: [{"OBJECTID": 56, "RANK": 11, "PORT": 4120, "TYPE": "Coastal", "PORTNAME": "Port of Los Angeles, CA", …},
{"OBJECTID": 101, "RANK": 6, "PORT": 4110, "TYPE": "Coastal", "PORTNAME": "Port of Long Beach, CA", …}]

### FEMA flood hazard areas view (context)  2026-11-16T16:54:01+00:00
`https://services5.arcgis.com/7weheFjxuNkGGiZi/arcgis/rest/services/USA_Flood_Hazard_Areas_view/FeatureServer/0`
http: 200 in 0.8s · acao: *
name: USA_Flood_Hazard_Areas | type: Feature Layer | geometryType: esriGeometryPolygon
objectIdField (layer json): OBJECTID | maxRecordCount: 2000
lastEditDate: 2026-04-15
fields: ['OBJECTID', 'DFIRM_ID', 'VERSION_ID', 'FLD_AR_ID', 'STUDY_TYP', 'FLD_ZONE', 'ZONE_SUBTY', 'SFHA_TF', 'STATIC_BFE',
'V_DATUM', 'DEPTH', 'LEN_UNIT', 'VELOCITY', 'VEL_UNIT', 'AR_REVERT', 'AR_SUBTRV', 'BFE_REVERT', 'DEP_REVERT', 'DUAL_ZONE',
'SOURCE_CIT', 'GFID', 'esri_symbology', 'SHAPE__Area', 'SHAPE__Length']
returnIdsOnly objectIdFieldName: OBJECTID | ids: 96245
count where "DFIRM_ID LIKE '06%'" : 96245
count in LA/LB box: 48
count where 1=0: 0
OPTIONS preflight: 200 *
sample: [{"FLD_ZONE": "AE", "ZONE_SUBTY": null, "SFHA_TF": "T", "DFIRM_ID": "06037C"}, {"FLD_ZONE": "VE", "ZONE_SUBTY": null,
"SFHA_TF": "T", "DFIRM_ID": "06037C"}]
```

```
### NOAA CO-OPS — LA and Long Beach station datums 2026-11-16T17:15:25+00:00
9410660 http 200 acao * epoch 1983-2001 units feet {'MHHW': 9.32, 'MHW': 8.58, 'MSL': 6.65, 'MLLW': 3.83, 'NAVD88': 4.03, 'STND': 0.0}
9410678 http 200 acao * epoch 1983-2001 units feet {'MHHW': 26.16, 'MHW': 25.42, 'MSL': 23.49, 'MLLW': 20.66, 'NAVD88': 21.03, 'STND': 0.0}

### NOAA SLR Viewer tiles, LA/LB (context) 2026-11-16T17:15:27+00:00
slr_2ft tile 13/3279/1405 200 image/png 4263 c99b97010685 acao http://localhost:8173
slr_2ft tile 13/3279/1406 200 image/png 3295 02a632e23018 acao http://localhost:8173
slr_2ft tile 13/3280/1405 200 image/png 2049 c440baea23c0 acao http://localhost:8173
slr_3ft tile 13/3279/1405 200 image/png 4704 b279d96cde84 acao http://localhost:8173
slr_3ft tile 13/3279/1406 200 image/png 3596 fcb755f2a8e6 acao http://localhost:8173
slr_3ft tile 13/3280/1405 200 image/png 2154 123eb2d5cb78 acao http://localhost:8173
slr_2ft layers: ['2ft SLR Low-lying Areas', '2ft SLR Depth'] | copyright: NOAA Office for Coastal Management

### Caltrans service item 2026-11-16T17:15:31+00:00
serviceItemId: b4f3a53c732840e39a9ffb3f0c4c175e | maxRecordCount: 2000
```

MHHW sits **5.29 ft above NAVD88** at Los Angeles (9.32 − 4.03) and **5.13 ft** at Long Beach Fire Boat Pier
(26.16 − 21.03) — the two stations keep different station datums (STND), so only differences are comparable. NOAA's
viewer is "relative to the local Mean Higher High Water (MHHW) Datum"; CoSMoS extents are referenced to NAVD88 —
which is why the two are never drawn as one layer or counted together (SR-3, SR-5). Six NOAA tiles at two
increments and three places all differ (keyless as a behaviour, T8). The NOAA `export` endpoint is not bound.

### 4.6 The countdown — computed from the live layers (the headline numbers)

Point-in-polygon in the probe script (even-odd over all rings) of each stand-in point against every 100-year
step's polygons fetched for the box, paged:

```
### the countdown — point-in-polygon, 100-yr storm, LA/LB box 2026-11-16T16:54:27+00:00
refineries/terminals in box: 7 | docks in box: 178
layer 9 +0.00 m polygons in box: 55
layer 10 +0.25 m polygons in box: 60
layer 11 +0.50 m polygons in box: 124
layer 12 +0.75 m polygons in box: 168
layer 13 +1.00 m polygons in box: 169
layer 14 +1.50 m polygons in box: 283
layer 15 +2.00 m polygons in box: 428
layer 16 +3.00 m polygons in box: 0
layer 17 +5.00 m polygons in box: 55
 Chemoil Terminals Corporation | Long Beach Terminal       [0, 0, 0, 0, 0, 0, 0, 0, 1] first +5.00
 NuStar | Shore Terminal                                   [0, 1, 1, 1, 1, 1, 1, 0, 1] first +0.25
 Petro-Diamond Incorporated | Long Beach Terminal          [0, 0, 0, 0, 0, 0, 1, 0, 1] first +2.00
 Tesoro | Marine Terminal 2                                [0, 1, 1, 1, 1, 1, 1, 0, 1] first +0.25
 Valero Refining Co. (Ultramar) | Wilmington Terminal      [0, 0, 0, 1, 1, 1, 1, 0, 1] first +0.75
 Phillips 66 Co | Los Angeles (Wilmington) Refinery        [0, 0, 0, 0, 0, 0, 0, 0, 0] first never
 Valero Energy Group | Wilmington Refinery                 [0, 0, 0, 1, 1, 1, 1, 0, 1] first +0.75
refinery/terminal first-inside tally: {'+5.00': 1, '+0.25': 2, '+2.00': 1, '+0.75': 2, 'never': 1}
dock first-inside tally: {'+5.00': 20, '+0.00': 97, '+2.00': 31, '+0.25': 4, '+1.00': 8, '+1.50': 9, '+0.50': 2, '+0.75': 5, 'never': 2}
```

The vector columns are the steps `+0 · +0.25 · +0.5 · +0.75 · +1.0 · +1.5 · +2.0 · +3.0 · +5.0`; the `+3.0` column
is 0 for every asset because the layer has **no polygon** in district 7 — the app shows it as *"not modelled"*, not
as outside. The refinery inside at no step is inside at no **published** step: *"not a clearance"*. **The
headline: 0 · 2 · 2 · 4 · 4 · 4 · 5 · (n/m) · 6 of 7 inside at +0 · +0.25 · +0.5 · +0.75 · +1.0 · +1.5 · +2.0 · +3.0 ·
+5.0 m with the 100-year storm.** Docks: 97 of 178 inside at +0 m (T5).

> **One dock lies on a polygon edge.** `usace:13427` (berth J-242) sits on the edge of the +1.5 m (100-year) and
> +2.0 m (daily) polygons at the copy's 6-decimal precision (4 mm inside at full precision). Under the
> boundary-inclusive rule of §2.6 it counts one step earlier than in the probe above: expect **100-year docks
> +1.5 m: 10 · +2.0 m: 30** (probe 9 · 31) and **daily +2.0 m: 10 · +5.0 m: 48** (probe 9 · 49).

**Traps.**
- **T1 — Two layers named `W100_SLR000`** (9 and 18, different content). Bind by layer id.
- **T2 — The copy's citation names one release for every region.** Every layer's copyright cites doi
  10.5066/P9NUO62B and the service description says "CoSMoS v3.1 in Central California"; the LA/LB polygons are the
  Southern California release (v3.0, doi 10.5066/F7T151Q4 — the release whose grid has no 3 m step). The chip names
  the regional release by the asset's district (4, 5 → Central California v3.1; 7, 11, 12 → Southern California
  v3.0) and the copy's own citation in About.
- **T3 — The grid differs by district.** +3 m exists only in districts 4 and 5 (§4.2); a step with no polygon in the
  region is *"not modelled"*, decided from the district groups, never from an empty box.
- **T4 — The features carry no scenario attribute** (`OBJECTID · DIST · Shape` only); the step and storm are the
  layer name. The app's layer table (§3) is the only place the step lives; the live suite asserts every id's name.
- **T5 — Dock points sit on the pier edge** — 97 of 178 inside at +0 m. A waterline artefact, stated on screen.
- **T6 — A stand-in list without a licence** — the Cal OES copy of the CEC list has no copyright and no licence
  text; "licence not stated" is printed, and the docks list is the fully public alternative.
- **T7 — The FEMA view is a mirror** with its own edit date; context only, never counted (the flood-map sibling's
  question).
- **T9 — Storms are separate runs, not nested** (§4.3) — never infer across storms.
- **T8 — NOAA SLR `export` returns one blank image** for every box at 3 ft; bind the cached tiles, and assert two
  different tiles differ.

## 5. Build steps — the house vanilla pattern

The house pattern of `strata/docs/guide/building-apps.md` §1 — no bundler, no npm dependencies, MapLibre from a
CDN, the map controls vendored. Port **8173** (the app's server); a busy port steps to 8174, then 8175; nothing
else listens.

### 5.0 Guided wizard — the answers that set the defaults

| Question | Default |
|---|---|
| Region | Ports of LA / Long Beach box `-118.3,33.7,-118.15,33.79` (Caltrans district 7) |
| List | stand-in: refineries & terminals (7) until a file is loaded; docks (178) selectable |
| Storm | 100-year |
| Step | +0 m |
| Theme | light; basemap `vt-gray` / `vt-gray-dark` |
| Tools | none; scale bar metric |

### 5.1 Prerequisites and vendoring

Node 22 (on Node 20, `drive.mjs` needs `node --experimental-websocket`). Vendor the
controls: `node strata/packages/map-controls/scripts/vendor.mjs <app>` (version 1.0.4), then
`node strata/packages/map-controls/scripts/check-drift.mjs <app>` → **OK**.

### 5.2 Extract the stand-in lists (build time, `build-lists.mjs`)

1. Query A1 in the box with `outFields=OBJECTID,TCN_RCN,Company,Type_,Name,City` (never `*`), `outSR=4326`,
   `f=geojson`; assert 7 rows = `returnCountOnly` for the box (a moved count is reported and recorded in the
   manifest, not failed). Query A2 the same way with `outFields=OBJECTID,NAV_UNIT_NAME,FAC_TYPE,PORT_NAME`; assert 178.
2. Write `data/standin-refineries.geojson` and `data/standin-docks.geojson` (each feature `properties`:
   `asset_id = "cec:<TCN_RCN>"` / `"usace:<OBJECTID>"`, `name`, `type`, `city_or_port`, `standin: true`) and
   `data/manifest.json` (URLs, envelope, fetch time, `lastEditDate`, counts, field lists received, licence lines).
3. Nothing else is extracted: every CoSMoS step is fetched live by the browser for the list's extent.

### 5.3 Files

```
app/
  index.html               shell, theme tokens, the inline module
  countdown.mjs            the domain: steps table, point-in-polygon, first step, order + shared ranks, tail groups, domain test, summary line, exports — DOM-free, fetch injectable
  layers.mjs               the map spec as ESRI Web Map JSON (drawingInfo per §2.3), the step-layer table (id → storm, step, region), fetch + paging, LayerDescriptors with producer/version/step/storm/datum/copy/date
  server.mjs               zero-dependency static server on :8173
  build-lists.mjs          §5.2
  pdf.mjs                  dependency-free PDF writer (text + one embedded JPEG snapshot)
  data/                    standin-*.geojson + manifest.json (generated, never hand-edited)
  map-controls/            VENDORED @strata/map-controls 1.0.4
  test-countdown.mjs       LIVE suite
  test-render.mjs          OFFLINE suite
  drive.mjs                BROWSER suite (headless Chrome over CDP)
  README.md · shots/
```

### 5.4 `countdown.mjs` — the domain

Exports `STEPS` (the producer grid with each step's state per region: `read` · `not_in_copy` · `not_modelled`);
`layerFor(storm, step)` (→ layer id from §3, never by name — T1); `pointInPolygon(pt, geom)` (even-odd, boundary
inclusive); `testAsset(pt, stepPolys)` → `{ cells: {step: inside|outside|not_modelled|not_in_copy}, first }`;
`domainTest(pt, polysByStep, km = 2)`; `order(rows)` → ranks with ties (`1=`), tail groups; `summary(rows, step,
storm)` exactly as §2.6; `toCsv`, `toGeoJSON`, `pdfModel`. No function interpolates between steps, averages layers,
or maps a step to a year (SR-3); no string contains "safe", "clear", "no risk", "low risk" (SR-4) — the offline
suite greps the module and the rendered DOM.

### 5.5 `layers.mjs` — the map spec

`operationalLayers` per §2.4's list (top first). `cosmos-step` is one feature layer whose URL is swapped by the step
picker (one request set per step, cached per storm × step for the session); it is fetched for the list's extent,
paged by `resultOffset` against `returnCountOnly`, and rendered with genuine ESRI `drawingInfo` (`simple` fill per
§2.3); assets use `uniqueValue` on the computed `first_step`; ports `simple` outline; FEMA context `uniqueValue` on
`FLD_ZONE` (outline only); NOAA as a raster tile layer with its own attribution. `popupInfo` on assets lists every
step cell, the unit and datum line and the producer. Each `LayerDescriptor.about` carries `producer`, `model`,
`version`, `doi`, `step`, `storm`, `unit_datum`, `copy`, `copy_read_at`, `status` (`model-release` · `mirror` ·
`register` · `context`) and `licence` — the SR-3 / SR-6 fields the live suite asserts. `baseMap` = `vt-gray`;
`initialState.viewpoint` = the LA/LB box.

### 5.6 The rank panel, the step picker, the compare section

The panel renders from the domain's ordered rows (virtualised past 200, never truncated — the title holds the
total). Pins are kept in `sessionStorage` under `hy-chi-pins` (try/catch) and in the deep link for stand-in rows
only. The compare section title says *"local — not shared"*. The State table is a popover with Table A-1 typed in
from §1.3 and its source line.

### 5.7 The export

**CSV** (UTF-8 with BOM) — first row: the SR-2 line, *local — not shared*; columns `asset_id,name,type,
city_or_port,standin,storm,first_step_m,result,result_text,step_0,step_0_25,step_0_5,step_0_75,step_1_0,
step_1_25,step_1_5,step_1_75,step_2_0,step_3_0,step_5_0,unit_datum,model,model_version,model_doi,copy,
copy_layer_ids,copy_read_at,tested_at` (cells `inside` · `outside` · `not_modelled` · `not_in_copy`).
**GeoJSON** — the exported assets with the same properties and a top-level `metadata` { `notOfRecord`,
`sources[]` (producer · URL · date · status), `testedAt`, `list`, `steps` }. **PDF** — page 1 the summary (the
countdown counts per step, the storm, the map snapshot at the chosen step, sources and standards boxes, the State
table with its unit line); then a table, one row per exported asset with every step cell; every page footer
carries the SR-2 line. *"Your file stays on this machine"* on page 1 when a customer file is loaded.

### 5.8 Local state

The list, storm, step, pins: **local — not shared**, held in the browser only; a customer file lives in memory and
is gone on reload.

### 5.9 Optional write-back — coexistence only

A customer with its own asset GIS may push the exported assets, with `first_step_m` and the step cells, as a layer
to **its own** writable, authenticated ArcGIS service via `@strata/auth-arcgis` (`assertEsriBackend`; a
short-lived, referer-bound token; never store or print a password). A separate button behind a configuration flag,
off by default, never part of the signature loop; with no backend configured the app is read-only and the button
is absent.

### 5.10 Run

`node build-lists.mjs && node server.mjs` → `http://localhost:8173/`. Suites: `node test-countdown.mjs` (live) ·
`node test-render.mjs` (offline) · with the server up, `CDP_PORT=9173 node drive.mjs 8173` (browser; app port +
1000). Screenshots with CDP `Page.captureScreenshot` after the map's `idle`.

## 6. Verify the app

| Suite | What it proves (floor; the shipped bar is the guide's) |
|---|---|
| **Live** `test-countdown.mjs` | Every §4 contract re-probed: service layer names per id (T1, T4), OID from `returnIdsOnly` (`OBJECTID` everywhere), whole-layer counts (9: 7,867 · 10: 7,004 · 11: 7,337 · 12: 8,115 · 13: 9,460 · 14: 9,895 · 15: 9,562 · 16: 2,183 · 17: 8,887 · 18: 5,539 · 19: 7,151 · 0: 6,188 · A1 80 · A2 20,563 · X1 150 · X2 96,245 CA — a moved count is reported old → new, a 0 fails), LA/LB box counts (55 · 60 · 124 · 168 · 169 · 283 · 428 · 0 · 55 · A1 7 · A2 178 · X1 2 · X2 48), the +3 m layer's districts = {4, 5} (T3), CORS with `Origin: http://localhost:8173`; NOAA two tiles differ (T8); every layer descriptor has `producer`/`model`/`version`/`step`/`storm`/`unit_datum`/`copy`/`copy_read_at` (SR-3/SR-6); **§4.6 recomputed in JS** from live layers — refineries first inside +0.25 ×2 · +0.75 ×2 · +2.0 ×1 · +5.0 ×1 · never ×1; docks 97 at +0 m — and the 20-year and daily-average countdowns of §4.3 (20-year: +0 ×1 · +0.5 ×1 · +1.0 ×2 · +5.0 ×2 · never ×1; daily average: +0.5 ×1 · +0.75 ×1 · +1.5 ×2 · +5.0 ×2 · never ×1); any difference is printed beside the recipe value |
| **Offline** `test-render.mjs` | The shipped module against a DOM + MapLibre stub and a synthetic fixture with one asset per result (inside today · first at +0.25 · first at +5.0 · never · outside domain) and per step state (read · not in copy · not modelled) asserting each text (SR-4); ties share a rank; unpublished steps never interpolated and never counted; the +3 m button disabled in district 7 and enabled in district 5; summary line text at a read and an unpublished step; no "safe/clear/no risk/low risk" in module or DOM; SR-2 line in footer, CSV first row, GeoJSON metadata, every PDF page; CSV columns exactly §5.7; unit + datum on every step string (SR-5); no step labelled with a year; "No live feed" in the strip (SR-1); no request leaves the page while a customer file is parsed (fetch stub counts 0) (SR-7); a failed step keeps last results and degrades only its button; designed states of §2.6 |
| **Browser** `drive.mjs` | First paint with real data; `runMapControlsConformance({ tools: {}, expect: { minLayers: 5, scale: { units: "metric" } } })`; Esc order popup → drawer → State table → Export menu → About → selected card → legend filter (pins and list kept); rank panel resize by drag and by arrow keys within its bounds; drawer resizable; light ↔ dark swaps `vt-gray` ↔ `vt-gray-dark`; contrast re-measured in the page (≥ 4.5:1 both modes); a customer CSV and GeoJSON loaded through the file input → the request log shows **0 requests** carrying any row value (SR-7); a step layer blocked (request interception) → its button reads *"unavailable … retrying"* and the countdown keeps its last results; no request to any OpenFreeMap host; console clean; phone viewport 390 × 844 — no horizontal scroll, step buttons ≥ 44 px |

**Sector checks.** The SR-2 footer on every screen state and never dismissible · a producer · version · step ·
storm · datum · copy-date chip on every step layer row and legend entry (SR-3, SR-6) · the five results' texts
match §1.0 and §2.6 (SR-4) · every step string carries "m" and "NAVD88"; the State table carries "ft … year-2000
baseline … statewide" (SR-5) · "Your file stays on this machine" visible; stand-in chip on list, layer and cards
(SR-7) · "No live feed" in the strip (SR-1) · About lists the SR-8 standards with the dates read.

**Demo path (browser, scripted).** (1) Open → the panel reads *"7 assets"* with the stand-in chip; storm
**100-year**, step **+0 m**; the chip names CoSMoS SoCal v3.0, m, NAVD88 and the Caltrans copy with its read date;
summary *"0 of 7 inside at +0 m (today's sea level) with the 100-year storm"*. (2) The countdown reads ranks
**1= / 1= (+0.25) · 3= / 3= (+0.75) · 5 (+2.0) · 6 (+5.0)** and the tail *"Not inside at any published step (1) —
not a clearance"*; step to **+0.25** → *"2 of 7 inside"*, to **+0.75** → *"4 of 7 inside"*; the **+3** button is
disabled and reads *"not modelled for this region"*; open **State table** → Intermediate 2050 **0.8 ft** visible with
its unit line. (3) Pin the four cards inside by +0.75 → **Export** → CSV (first row = SR-2 line, 4 data rows,
`step_3_0 = not_modelled`, `step_1_25 = not_in_copy`), PDF (summary + table; SR-2 on every footer) and GeoJSON
(`metadata.notOfRecord`) exist and are read back. Screenshots of each moment, light and dark, are **looked at**
before the gate.

**Known limits to design for.** USGS Imagery Topo (a recommended extra) serves no tiles at z ≥ 12 over this area (404;
z5 and z10 answer) — the gallery lists it as the catalog has it. An explicit pick of a **paired** basemap (`osm`)
follows the theme; only a pick with no pair outranks it (library behaviour). No stand-in asset meets the
outside-the-domain result, so only the offline fixture covers it. First paint reads live layers, so the loading state
of §2.6 must hold for up to a minute. On a phone the page scrolls, the cards get a 30–60 vh window and the scale bar
sits above the wrapped credits; `column-reverse` inside a fixed-height body spills the panel over the header.
**Unverified:** Central California v3.1 metadata (named from the copy's description), IFRS S2 ¶29(b) text (host
unreachable).

## 7. Harvest — gaps into `strata/docs/troubleshooting.md`

- **A republished scenario layer with no scenario attribute** — the step and storm live only in the layer name,
  and two layers share a name (T1, T4): bind by id, assert names per id.
- **A republication's citation names one regional release for the whole state** (T2) — name the regional release
  from the region, and show the copy's own citation separately.
- **A scenario grid that differs by region** (T3) — read the producer's grid; an absent step is "not modelled",
  never "dry".
- **Storm scenarios that are not nested** (T9) — a 20-year extent can hold a point the 100-year extent at the same
  step does not; never derive one storm's answer from another.
- **A point register on the waterline** (T5) and **a map-service export that is blank everywhere** (T8).
- **Library gap** — no countdown-list or step-picker widgets (§2.8); a vanilla build implements both.

## 8. Sources

Every source below is (or, after the next inventory merge, will be) recorded in
`.private/data_sources/data_sources_ca.md` or `data_sources_national.md`:

- C1–C3 USGS CoSMoS, Caltrans republication (`HQstatewide/DEA_CoSMoS_SLR`) — `data_sources_ca.md`, section
  [hazards] coastal, entry "Caltrans republication of USGS CoSMoS (sea-level rise × storm)".
- A1 California Energy Commission 2016 refineries & terminals (Cal OES copy) — `data_sources_ca.md`, section
  [infrastructure] energy, entry "Cal OES copy of the CEC 2016 oil refineries & terminals".
- A2 USACE Navigation Facilities (docks, BTS-hosted) and X1 Principal Ports — `data_sources_national.md`, section
  [transportation] ports, entry "USACE Navigation Facilities (docks), BTS-hosted".
- X2 Esri Living Atlas "USA Flood Hazard Areas" view — `data_sources_national.md`, the FEMA NFHL entries.
- X3 NOAA Sea Level Rise Viewer (`dc_slr`) and R1 NOAA CO-OPS station datums — `data_sources_national.md`, section
  [hazards] coastal, the NOAA SLR viewer and CO-OPS entries.
- Not bound: USGS ScienceBase / Our Coast Our Future hosts (gated / unresolved); CoSMoS Northern California v3.2.
- Standards read 2026-11-16: as listed in §1.3 (CoSMoS SoCal v3.0 Los Angeles County metadata; USGS CoSMoS page;
  CCC SLR Policy Guidance 2024 Appendix A, Table A-1; PRC §30985 (SB 272) chaptered text; SB 261 injunction
  notice; NOAA CO-OPS datums).
- Benchmarks read 2026-11-16: as listed in §1.2.
- Build and design: `recipes/README.md` · `recipes/COMPONENT-MANIFEST.md` §3b, §6c ·
  `strata/docs/guide/app-design.md` · `strata/docs/guide/building-apps.md` · `strata/docs/guide/map-controls.md` ·
  `strata/docs/troubleshooting.md`.
