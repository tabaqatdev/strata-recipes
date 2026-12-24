# Recipe — Logistics & Last-Mile Coverage (Transportation)

> **State: RECIPE COMPLETE (§1 2026-11-15 Step 3a · §2–§8 2026-11-15 Step 3b).** Buildable.
> Market US-California · English only · read-only · house vanilla pattern · port 8160. An old scaffold
> existed (a ring-search template, no data, no study); it is kept as input only and nothing from it is
> carried but the published wording. **Self-contained:** builds with `strata/`, `recipes/`,
> `WebMaps/`, `.claude/` and `.private/data_sources/data_sources_*.md` only.

**Template:** `compare-swipe` — one map with a draggable **method divider**: straight-line reach on the
left, precomputed road reach on the right, from the same stations (§2).

**Published brief** (category "Transportation"): "Depots, routes and delivery coverage against demand" ·
Standard: Logistics network practice.

---

## 1. Study — the business, the decision, the number only this app gives

### 1.0 The one business question

> **For a delivery network's stations as they stand, which ZIPs and how many households and jobs fall
> inside the delivery promise when reach is measured on the road rather than as a ring — and which ZIPs
> are covered only on the ring — so the network planner can take a ZIP hand-off list (in-house · partner
> · check) to the network review with the method on the page.**

The published line is answered literally for three of its nouns and honestly for the fourth: *depots* are
the carrier's stations as loaded; *delivery coverage against demand* is households and jobs inside the
promise, with the denominator and the outside on every figure. **"Routes" are answered as measured road
distances from a named engine, precomputed — never a computed route, a stop sequence or an ETA.** The
protagonist is **the gap**: the ZIPs a ring says are covered and the road says are not.

### 1.1 The decision it drives, and who makes it

- **Decision:** for each ZIP around the network, **serve it in-house from the nearest station, hand it to
  a partner carrier, or send it for a road check** before the coverage promise is published to shippers.
  The app sorts the ZIPs; the planner tags them; the network review signs the list.
- **Who decides:** the **network review** at a parcel carrier or delivery network — the VP or Director of
  Network Planning, with operations and sales (sales publishes the promise to shippers). The **user** is a
  network planner or GIS analyst who is asked, the week a station opens, moves or closes: *"inside
  next-day, which ZIPs do our stations really reach on the road — and which only look covered?"*
- **Cadence:** per network event (a station announced, opened, closed or re-scoped) and at each annual
  promise refresh. The trigger in the demo is a **newly announced station network**, read as it stands —
  the app never toggles a station (that is a scenario tool; §1.1 below).
- **Buyer evidence** is the strongest in the sector: California network changes by private carriers are
  on the public record in 2025–2026 (station openings, closures and hub moves); named only in the
  internal brief.

### 1.2 How the market does this today — benchmarks read 2026-11-15

Each page was opened and read on that date (vendor's own words). Pages that refused: two national parcel carriers'
transit-time pages (403 / permission error) — the carrier practice is described
from a shipping broker's page that documents it, and marked so; Onfleet's product page did not mention
service areas (its API reference was read instead).

| Product / practice | What it does (as read) | Measures reach how? | Coverage against a demand denominator? | Source (page date) |
|---|---|---|---|---|
| **Esri ArcGIS Pro — Network Analyst service area** | polygons "cover the areas of the network that can be reached within the given time, distance, or other travel-cost cutoff"; lines are "a truer representation" because "service area analyses are based on measurements along the network lines"; boundary types Overlap · Dissolve · **Split** ("assigned to the closest facility"); Estimate Credits when the network is "hosted in ArcGIS Online" | **Network, one method** — a travel mode on a network dataset | Not on the page — the polygon is the output; demand is a separate overlay | doc.esri.com …/service-area-analysis-layer.html (301 from pro.arcgis.com; undated) |
| **Carrier transit-time maps** (a national parcel carrier's ground map, *via a broker's page*) | "estimate delivery speeds based on the origin ZIP code of your shipment"; enter the origin ZIP, "view a color-coded map", read business days to each region; "calculated in business days, meaning weekends and holidays are not included" | **Days by region**, method not stated | No | a shipping broker's parcel-resources page (published 04/02/2026); the carrier's own maps page refused (403) |
| **OptimoRoute** | "Maximize the number of orders performed, while reducing costs"; "the best routes & schedules while respecting all order and task criteria"; "Automatically select the optimal depot mid-route" | Per-route, inside the optimiser | No — **zones, territories and coverage are not on the features page** | optimoroute.com/features (undated) |
| **Onfleet** | "A hub is a home base for a team" | Per-task, inside dispatch | No — the reference names hubs and teams, not service areas | docs.onfleet.com/reference/hubs (undated) |
| **A tech-enabled parcel carrier's own promise** (its home page, as published) | "facilitates next-day and two-day delivery"; "Consistently achieving an over 99% OTD"; operates "almost every day of the year" | — no area or method on the page | No | the carrier's home page (© 2026) |
| **OSRM public demo router** (the engine everyone reaches for first) | "the demo server usage is restricted to reasonable, non-commercial use-cases"; "Do not exceed 1 request per second"; "worldwide car, foot and bike profiles"; "We provide no guarantees wrt. uptime, latency, or data updates" | Network, car profile | — | github.com/Project-OSRM/osrm-backend/wiki/Demo-server (read 2026-11-15) |

**What the benchmarks teach the design.**

1. **Reach is sold as one method at a time.** Esri's service area is a network polygon; a carrier's
   transit map is days by region with no method; a route optimiser's reach lives inside a route. **No page
   read shows the same network measured two ways with the gap stated.** That gap — the ZIPs a ring claims
   and the road does not — is this app's product, and the divider is the device.
2. **The record of reach is the optimiser and the TMS.** OptimoRoute and Onfleet optimise orders and
   dispatch from hubs; neither publishes a reviewable coverage picture by ZIP against households and jobs.
   This app sits **beside** them (SR-5 footer) and computes no route.
3. **Esri computes the road side better and is welcome to.** Where the carrier has Network Analyst, the
   export's ZIP rows (both distances, engine named) sit next to a service-area study; the app adds the
   straight-line side, the denominator and the hand-off tags. Coexistence, not competition.
4. **The public demo router cannot be the engine.** Its terms restrict it to **non-commercial** use at
   1 request per second with no guarantees — a matrix shipped inside a sold demo is outside that, and a
   customer's station sent to it breaks SR-4. **Ruled:** the road side is precomputed
   at build by **an engine run on a build machine** over a **Geofabrik Southern California OSM extract
   (data as of 2026-11-14)**, car profile; the engine, profile, extract date and "precomputed <date> on a
   build machine" are printed on the right side. The engine is
   **Valhalla (MIT)** via its Python wheel, which builds tiles and answers matrices natively on a Windows
   build machine with no Docker; OSRM (BSD-2) remains equally valid on a Linux build machine — §5.1. A **loaded** network gets a road side only from an engine
   the customer hosts; otherwise its right side renders the designed state *"road side needs an engine you
   host — straight-line only"*.
5. **Carriers already speak in business days by origin ZIP.** The promise selector speaks the planner's
   language — *same-day* and *next-day* reach in **statute miles** from the station (config, defaults
   10 mi / 25 mi) — and never converts miles into days or hours (no engine-backed time claim in v1; the
   matrix's duration column is not shown).

### 1.3 The standards and practice it answers — read 2026-11-15

The published standard is "Logistics network practice" — a practice, not a document. What the app
actually binds, with what was read:

| Rule / practice | What it says (as read) | Design consequence |
|---|---|---|
| **Census ZIP Code Tabulation Areas (2020)** (census.gov ZCTA guidance, revised 10 Aug 2023) | USPS ZIP Codes are "point-based … unsuitable for mapping"; ZCTAs are "generalized areal representations"; built from 2020 tabulation blocks, each block assigned to the ZIP with the most addresses; "Not every valid ZIP Code has a ZCTA"; some are noncontiguous; "not a substitute for ZIP Codes in mail-related work" | The unit is the **ZCTA**, labelled "ZIP (ZCTA 2020)" on screen and `zcta` in the export; About says a ZCTA is a Census area, not a USPS delivery boundary; PO-box-only ZIPs have no row and the app says so |
| **ACS 5-year B11001 — Households** (2020–2024 bulk summary file, probed 2026-11-15) | households by block group, estimate and margin | Demand denominator 1 = **households**, vintage "ACS 2020–2024 5-yr", rolled block group → ZCTA by block-group internal point; MOE named in About, not summed |
| **LEHD LODES8 WAC** (lehd.ces.census.gov/data, read; file 2024 probed 2026-11-15) | files are "Origin-Destination (OD), Residence Area Characteristics (RAC), and Workplace Area Characteristics (WAC), all at census block geographic detail"; "Version 8 of LODES was enumerated by 2020 census blocks"; "subject to nonsampling errors" | Demand denominator 2 = **jobs at the workplace** (WAC C000, 2024), a separate figure from households, never summed with it. The technical-document PDF did not extract here — the C000 meaning is from the probed file header, **named, not re-read** |
| **23 CFR §658.19 — reasonable access** (law.cornell.edu, read) | no State may deny "reasonable access to vehicles with dimensions authorized by the STAA … between the NN and terminals and facilities"; no State may deny "access within 1 road-mile from the National Network" | The linehaul into each station is **named against the Caltrans truck network** (a layer with its vintage); the last mile is vans on a **car profile** and says **"not truck-legal-checked"**; height, weight and hazmat are not modelled |
| **ODbL 1.0** (opendatacommons.org summary, read) — the OSM extract under the road side | "You must attribute any public use of the database, or works produced from the database"; an adapted database publicly used must be offered "under the ODbL" | The road side carries "© OpenStreetMap contributors (ODbL) · Valhalla" on the map and in every export; the shipped station × ZCTA distance table is treated as a **produced work** (attributed), and the recipe ships it with its build script so it can be regenerated |
| **FHWA functional classification / HPMS** | named as practice (the Caltrans road-class layer carries it) | Road hierarchy as context under the road side only; no figure depends on it |
| **CARB Advanced Clean Fleets** | CARB's program page says the regulation now requires State and Local Government Agency fleets to move to zero-emission vehicles — private-fleet provisions no longer apply; **named, not re-read here** | **Not a hook.** Named in About only as out of scope |

**Sector rules as they bind here:** SR-1 only for the optional lane-closure context layer (record + fetch
time, cadence, last-good, empty state) — no headline figure depends on a live feed; **SR-2 binds hardest**
— left `method: straight-line`, right `method: network` with engine, profile, extract vintage and where it
ran, never mixed in one figure, no "route / ETA / drive time"; SR-3 car profile for vans, truck network
named for linehaul, "not truck-legal-checked"; SR-4 the station file stays local, stand-in badge on the
demo network; SR-5 footer *"Coverage picture — your TMS and routing engine are the record"*; SR-6 statute
miles, Pacific time on the closure chip; SR-7 the rows above; **SR-8 binds** — inside · denominator ·
outside, households and jobs separately, per side.

### 1.4 Honest scope

- **Not of record.** A coverage picture for the network review — **not a TMS, not a routing engine, not a
  route plan, not an ETA or delivery-time promise, not a site screen, not a network-design scenario
  tool.** Screen words: *inside / outside the promise*, *covered only on the ring*, *hand-off*; never
  *route, optimal, guaranteed, drive time*.
- **Read-only (the write rule).** Public registers plus the carrier's own station file, loaded locally.
  The promise, the divider position and the ZIP tags (in-house · partner · check) are **local — not
  shared**, exported as a ZIP hand-off sheet (PDF + CSV + GeoJSON) titled *"draft for the network
  review"*. Writing the ZIP layer to the customer's own authenticated ArcGIS is documented as optional,
  never required. **No shared write is needed — the pick survives the write rule.**
- **The stand-in network.** The demo stations are a publicly announced Southern California network (two
  distribution centres, Santa Fe Springs and Ontario, announced September 2025) placed at **city-level
  points** because no street address is on the public record. The screen says
  *"stand-in network — city-level points, not the operator's facilities"*; every figure and export carries
  the badge. Nothing on screen is a claim about that operator's real coverage.
- **What the record cannot show — one horizon line under the strip:** parcel volumes and order density
  (households and jobs are a proxy for demand); station capacity and van counts; delivery windows and
  cut-off times; traffic and time of day (distance, not time); roads newer than the extract.
- **Measured, not modelled:** reach is the **nearest station** distance per 2024 block group (its Census
  internal point), compared with the promise and rolled up to ZIPs by the half-the-households rule
  (§2.3); no capacity, no assignment balancing.
- **Market: US-California, LA basin + Inland Empire** (465 ZCTAs in the demo box; 5,949,659 households,
  ACS 2020–2024). The market is where the data is verifiable, not necessarily where the buyer is.
- **English only.** The category's published roster carries an Arabic name; a second-language audience is
  an **out-of-scope finding**, not a feature.

### 1.5 The new number — the demo story's "aha"

> **"Next-day 25 mi from the two stations: straight-line, 4,214,617 of 5,949,659 households inside
> (ACS 2020–2024), 1,735,042 outside. On the road (Valhalla auto costing, OSM extract 2026-11-14,
> precomputed on a build machine) 3,194,695 are inside, 2,754,964 outside — 92 ZIPs holding 994,404
> households are covered only on the ring."**
> — with both method chips, the stand-in badge, "not truck-legal-checked" and the ZIP list split *inside
> both · outside both · ring-only*.

What makes it this app's number: **the same network, two methods, one map, and the difference stated as
ZIPs and households** — the figure no service-area polygon, transit map or route optimiser prints. The
straight-line side is measured (2026-11-15, city-level stand-in points). The road side is computed at build
(§4.3). **Evidence the gap is real, not cosmetic:** on the nine station-to-city pairs probed on
2026-11-15 (public demo router, probe only, not shipped), road distance ran **1.16× to 1.51×** straight-line
— Santa Fe Springs → Long Beach 13.94 mi straight vs 21.07 mi road (1.51×); Ontario → Riverside 12.90 vs
17.75 (1.38×) — so a 25-mile road promise reaches roughly 17–22 miles of ring, and the outer ZIPs flip.

## 1.1 Sibling collisions — what each neighbour owns, and what that forbids here

The industry sector's **supply-chain network app** sells a **shipper** open / close / consolidate
scenarios across plants and distribution centres, with one inset per node and a before → after band
ledger; its bands are straight-line and it draws no method divider and no ZIP hand-off (read 2026-11-15,
its §1 confirms the line). This app therefore has **no node toggle, no before/after, no insets, no
assignment lines and no echelons**, and sells to the **carrier**; a network change is a different station
file read the same way.

The industry sector's **siting app** uses the same one-map divider for a different comparison — two
versions of a rule on one parcel. This app's divider compares **two measurement methods on a network**; it
screens no site, applies no setback and reads no zoning.

A **health access app** owns the cumulative "who is outside" curve against a care travel standard. This
app draws **no curve**; its outside is ZIP rows split by method, against a delivery promise in miles.

**Marketing whitespace and catchment apps** own rank numerals, pin trays, market share and site weights.
This app ranks nothing and computes no share; its demand is a delivery denominator, never a retail
market.

In this category, the **fleet coverage app** reads a fleet's own vehicle traces over a time window, block
by day; this app **loads no trace and has no time axis**, and the fleet app draws no station reach and no
method divider. The **airport app** owns the vertical height axis and rings an airport straight-line for
passengers; this app has no airport and that app never offers a road-distance divider.

---

**Verdict (Step 3a):** the pick holds; nothing invalidates it. The reading **reshapes five design details**
for §2–§8: (1) the road engine is **run on a build machine over a dated Geofabrik extract** (Valhalla,
§5.1), never the public demo (non-commercial terms) — and a loaded network's right side is a designed "needs an engine you
host" state; (2) the unit is labelled **"ZIP (ZCTA 2020)"** and About says a ZCTA is not a USPS delivery
area; (3) **households and jobs are two separate denominators**, never summed; (4) the road side carries
**ODbL attribution** and the distance table ships with its build script; (5) the promise is **miles only**
— the matrix's duration column is never shown, so no time claim exists in v1. The stand-in carries
"city-level points, not the operator's facilities".

## 2. UI design spec

`Template: compare-swipe` — **one map with a draggable method divider** (not two panes). Family:
**compare**. Light "network review document" theme by default: the screen is a page the network review
will print; dark is offered and the basemap follows it.

**The signature loop.** Pick the promise (*same-day 10 mi* · *next-day 25 mi* — config) → the one map
shades the ZIPs **left of the divider by straight-line reach** and **right of it by precomputed road
reach**, from the stations as loaded → the **coverage strip** reads, per side, *"inside N of M households ·
K outside (ACS 2020–2024)"* and the same for jobs (LODES 2024), and between the two sides the **gap**:
*"covered only on the ring: Z ZIPs · H households"* → a row in the **ZIP list** (inside both · ring-only ·
outside both) flashes that ZIP on both sides and opens a popup with both distances and both method chips →
the planner tags ZIPs *in-house · partner · check* (local — not shared) → **Export ▾** writes the ZIP
hand-off sheet, *draft for the network review*.

**The three demo moments this must make possible** (measured on the stand-in network, §4.2):

1. *Orient* — the map opens on the LA basin and Inland Empire with the two **stand-in stations** (Santa Fe
   Springs and Ontario, city-level points, badged), the ZIPs shaded by households, the Caltrans truck
   network (named, with its vintage), the divider at 50 % and the promise at *next-day 25 mi*. The method
   line names both methods before any number is read.
2. *The number* — drag the divider across the San Gabriel foothills and the Chino Hills: the strip reads
   **"Next-day 25 mi — straight-line: 4,214,617 of 5,949,659 households inside, 1,735,042 outside ·
   road (Valhalla, auto costing, OSM extract 2026-11-14, precomputed 2026-11-15 on a build machine):
   3,194,695 inside, 2,754,964 outside · covered only on the ring: 92 ZIPs ·
   994,404 households"**, each side with its method chip, *"not truck-legal-checked"* and the stand-in
   badge. Switch to *same-day 10 mi*: **1,052,868 → 522,463, 40 ZIPs ring-only**.
3. *The export* — "ZIP hand-off sheet — draft for the network review" (PDF + CSV + GeoJSON), every row with
   both distances, both methods, the engine, profile and extract vintage, the denominator and the tag;
   `stand-in` in the file names.

### 2.0 The boundaries — rules this design is built inside

> **Never the system of record.** Nothing this app does changes a source another user reads. Workflow
> state is local and propose-only, labelled **"local — not shared"**, and exportable. Optional write-back
> goes only to the customer's own authenticated ArcGIS and is never required. **Not a TMS, WMS, dispatch
> or route-planning system, not a routing engine or an ETA promise, not an ELD or hours-of-service record,
> not a telematics platform of record, not a CARB or air-district fleet report, not a Caltrans permit or
> truck-route determination, not an FAA OE/AAA determination, not an ALUC consistency determination, not
> an Airport Layout Plan, Part 139 certificate or Part 150 map of record.** **Distance is named** — every
> reach or coverage figure says straight-line, or names the engine, profile, network vintage and where it
> was precomputed; no "route", "optimised", "ETA" or "drive time" without an engine; the two methods never
> mix in one figure. **The truck network is named** — heavy-vehicle figures say whether the Caltrans truck
> network was respected, or "not truck-legal-checked"; height, weight and hazmat are not modelled.
> **Coverage names its denominator** — numerator, denominator and outside, with source and vintage; never a
> bare percentage. **Units and datums are stated** — every height AGL or MSL with its datum, every distance
> its unit, NM never silently mixed with statute miles. **The customer's file stays on this machine** — no
> row is sent to a geocoder, router, tile host or screening service; a public network used as a demo is
> labelled **stand-in**; generated rows are **SYNTHETIC-DEMO**, placed only on real public geometry and
> labelled on the layer, legend, every derived figure and every export. **Every figure shows its vintage**;
> a live or cycle-published feed shows record time, fetch time and cadence and keeps the last good copy on
> failure; an empty feed is a rendered state. **Never truncate silently** ("+N more"; page past the server
> cap). **Keyless only**: a gated feed is labelled, never substituted. **English only.** **Every map**
> carries the standard map controls (zoom in · zoom out · home | layers · basemap · legend · full screen,
> top-right, never reordered or hidden), the full keyless basemap catalog through the gallery (Follow the
> theme · Recommended · More basemaps, ≤ 3 recommended extras), the theme-following pair (`osm`/`osm-dark`,
> or `vt-gray`/`vt-gray-dark` under faint shading — chosen by screenshot), tools only where §2 argues for
> them, and Esc closing popup → tool → drawer → app steps. **No OpenFreeMap.** Exports are titled "draft
> for <audience>" or "evidence for <meeting>".

**This app's sector rules, as rules (each with its on-screen and export form):**

| Rule | On screen | In every export |
|---|---|---|
| **Distance is named — we compute no route** (binds hardest) | Left chip *"straight-line · great-circle from the station · statute mi"*; right chip *"road · Valhalla auto costing · OSM extract 2026-11-14 · precomputed 2026-11-15 on a build machine"*. Every figure sits under exactly one chip; the gap figure says *"ring-only = inside straight-line and outside road"*. The words *route, routing plan, optimal, optimised, ETA, drive time, travel time, minutes* never appear (offline suite) | CSV columns `straight_mi, road_mi, method_left, method_right, engine, profile, network_vintage, precomputed`; the PDF prints both chips above every table |
| **The truck network is named** | Right chip continues *"car profile — delivery vans · not truck-legal-checked"*; the Caltrans truck network is a named layer (*"Caltrans Truck Network — fetched <date>, no edit date in the service"*) for the linehaul into each station; *"height, weight and hazmat not modelled"* in About | `truck_network = not-checked` on every row; the truck layer and its fetch date in the sources block |
| **The operator's data stays inside** | Persistent line *"Your stations stay on this machine — nothing you load is sent anywhere."* A loaded station file is parsed in the browser; its straight-line side computes locally; its road side shows the designed state *"road side needs an engine you host — straight-line only"* unless the deployer has configured their own engine URL (§5.8). The demo network carries the badge **"stand-in network — city-level points, not the operator's facilities"** on the layer, the legend, the strip and every figure | `stand-in` in every file name and the sheet header while the demo network is loaded; `network_source = stand-in \| loaded file \| loaded file + your engine` per row |
| **Not of record** | Footer, always visible: *"Coverage picture — your TMS and routing engine are the record."* | Sheet title *"ZIP hand-off sheet — draft for the network review"*; the footer sentence on every page; a `not_of_record` column |
| **Units** | Statute miles everywhere (*mi*); households and jobs as counts with their unit word; the lane-closure chip in Pacific time | `_mi` suffix on every distance column; counts named `households`, `jobs`; closure times Pacific with UTC beside |
| **Standards spoken** | About names: Census ZCTA 2020 (the unit), ACS 5-year 2020–2024 B11001 (households), LEHD LODES8 WAC 2024 C000 (jobs), 23 CFR §658.19 (why the truck network is named), FHWA functional classification (road context), ODbL 1.0 (the road side's data), logistics network practice (named as practice); CARB Advanced Clean Fleets named only as out of scope | A "Standards named" block on the sheet |
| **Coverage names its denominator** (binds) | Every coverage figure is *inside · of denominator · outside*, households and jobs as **two separate figures**, never summed, each with source and vintage; per side, inside + outside = denominator (asserted) | Columns `households, jobs, households_inside_straight, households_inside_road, jobs_inside_straight, jobs_inside_road` plus totals with `denominator_households`, `denominator_jobs`, `acs_vintage`, `lodes_vintage` |
| **Freshness (context only)** | The optional lane-closure layer (off by default) shows *"Caltrans LCS · record hh:mm · fetched hh:mm · ~5 min"*; a failed refresh keeps the last good copy and the chip degrades to *"last good copy, fetched hh:mm"*; empty is *"No full closures on the truck network in this view as of hh:mm"*. No coverage figure depends on it | When the layer is on at export: record time, fetch time and cadence in the sources block |

**Sibling devices this design must not use (prose).** The industry sector's supply-chain network app owns
open / close / consolidate toggles on nodes, one inset map per node and a before → after band ledger — this
app toggles nothing, has no insets, no assignment lines and no echelons; a changed network is a different
station file read the same way. The industry siting app uses the same one-map divider for two versions of a
rule on one parcel — here the divider separates two **measurement methods** over a whole network, and no
site, setback or zoning is read. A health access app owns the cumulative "who is outside" curve — this app
draws no curve; its outside is ZIP rows split by method. Marketing whitespace and catchment apps own rank
numerals, a pin tray, market share and site weights — this app ranks nothing and computes no share. In this
category the fleet coverage app owns a time window bar over vehicle traces and the airport app owns a
vertical height ladder — neither appears here.

### 2.1 The skeleton

**Desktop (≥ 1280 px).** One map, full-bleed between the header (with its method line) and the coverage
strip. The divider is a vertical rule across the map with a round handle at **mid-height**; the divider's
top stops **12 px below the standard cluster** and, while the Layers/Basemap drawer is open, it is clamped
left of the drawer. The coverage strip and the ZIP list dock **below** the map, never over it. The ZIP list
is a resizable bottom panel (collapsed to its header by default; drag or `Z` to open).

```
┌ HEADER: Logistics & Last-Mile Coverage · network ▾ (stand-in · load file) · promise: next-day 25 mi ▾ · [Export ▾] · ◐ ──────────────────────────┐
│ METHOD LINE: ◧ left = straight-line (great-circle, statute mi)  |  right = road · Valhalla auto costing · OSM extract 2026-11-14 ·              │
│              precomputed <date> on a build machine · car profile — delivery vans · not truck-legal-checked                                       │
│              households ACS 2020–2024 · jobs LODES 2024 · ⚑ stand-in network — city-level points · Your stations stay on this machine           │
├ MAP (one) ──────────────────────────────────────────────┃────────────────────────────────────────────────────────────── ┌ cluster ──────────┐ ┤
│                                                          ┃                                                              │ + − ⌂ │ ☰ ▦ ◧ ⛶ │ │
│  LEFT: ZIPs shaded by straight-line status               ┃  RIGHT: ZIPs shaded by road status                           └───────────────────┘ │
│  (inside · outside the promise)                          ┃  (inside · outside the promise)                                                 │
│  ◆ Santa Fe Springs (stand-in)                           ◉ handle (mid-height, 44 px)                                                       │
│                         ◆ Ontario (stand-in)             ┃  ring-only ZIPs outlined in --ringonly on BOTH sides                            │
│  truck network (named layer) · promise ring (dashed,     ┃  truck network                                    ┌ LEGEND (source · vintage) ┐ │
│  left side only — it is the straight-line method)        ┃                                                   └───────────────────────────┘ │
├══════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════┤
│ COVERAGE STRIP   straight-line ◧  households 4,2xx,xxx of 5,9xx,xxx inside · 1,7xx,xxx outside   jobs …  │  road ◨  households … inside · … out │
│                  GAP  covered only on the ring: NN ZIPs · NNN,NNN households · NNN,NNN jobs   [show ring-only ▸]                                  │
│ WHAT THE RECORD CAN'T SHOW: parcel volumes · station capacity and vans · delivery windows and cut-offs · traffic and time of day ·             │
│                  roads newer than the extract · truck legality off the designated network                                                       │
├ ZIP LIST (resizable, collapsed) ── filter: ring-only ▾ · find ZIP [_____] · 1–50 of NNN · "+N more" ────────────────────────────────────────────┤
│ ZIP (ZCTA 2020) │ households │ jobs │ nearest station │ straight mi │ road mi │ status │ tag (local — not shared)                                │
├────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┤
│ FOOTER: Coverage picture — your TMS and routing engine are the record · local — not shared                                                     │
└────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┘
```
*(Numbers in the skeleton are placeholders, never quoted.)*

**Phone (≤ 640 px).** The header wraps (network ▾, promise ▾ and Export stay); the method line collapses to
two chips "◧ straight-line" / "◨ road ▸" (tap for the full text); the map takes 55 vh with the divider
handle ≥ 44 px; the coverage strip stays docked under the map as two stacked rows plus the gap; the ZIP list
and the horizon line become a bottom sheet with two tabs ("ZIPs", "Can't show"); the cluster stays
top-right inside the map. No sideways page scroll.

### 2.2 The `AppLayout` sketch (for the record — the build ships the house vanilla pattern, §5)

The registry's `swipe` widget overlays **two panes** (`left`/`right` ReactNodes); this template is one map,
so the vanilla build implements the divider app-locally (§2.9) and the sketch names it as a placeholder with
the registry fallback.

```jsonc
{
  "version": "1",
  "theme": { "$ref": "§2.4 ThemeSpec" },
  "pages": [{
    "id": "coverage", "type": "fixed",
    "header": { "kind": "flow-row", "children": [
      { "kind": "widget", "widget": { "id": "title", "type": "text", "props": { "as": "h1", "content": "Logistics & Last-Mile Coverage" } } },
      { "kind": "widget", "widget": { "id": "network", "type": "filter", "props": { "label": "Network", "options": ["Stand-in network", "Load station file"] } } },
      { "kind": "widget", "widget": { "id": "promise", "type": "filter", "props": { "label": "Promise", "options": ["same-day 10 mi", "next-day 25 mi"] } } },
      { "kind": "widget", "widget": { "id": "export", "type": "button", "props": { "label": "Export ▾", "variant": "primary" } } },
      { "kind": "widget", "widget": { "id": "theme", "type": "theme-switch", "props": { "initial": "light" } } } ] },
    "root": { "kind": "column", "mode": "fixed", "style": { "height": "100%" }, "children": [
      { "kind": "widget", "widget": { "id": "method-line", "type": "text", "props": { "as": "p", "content": "left = straight-line … | right = road · Valhalla auto costing · OSM extract 2026-11-14 …" } } },
      { "kind": "section", "mode": "fixed", "style": { "flex": "1" }, "children": [
        { "kind": "widget", "widget": { "id": "map", "type": "map", "props": {
            "config": { "$ref": "layers.json" },
            "mapControls": { "$ref": "§2.5" } } } },
        { "kind": "widget", "widget": { "id": "divider", "type": "placeholder",
            "props": { "label": "method-divider (§2.9 — fallback: swipe with two synced maps, loses the single cluster)" } } },
        { "kind": "widget", "widget": { "id": "legend", "type": "legend", "props": { "title": "Source · vintage" } } } ] },
      { "kind": "card", "children": [
        { "kind": "widget", "widget": { "id": "k-left",  "type": "kpi", "props": { "label": "Straight-line — households inside / outside" } } },
        { "kind": "widget", "widget": { "id": "k-gap",   "type": "kpi", "props": { "label": "Covered only on the ring" } } },
        { "kind": "widget", "widget": { "id": "k-right", "type": "kpi", "props": { "label": "Road — households inside / outside" } } } ] },
      { "kind": "widget", "widget": { "id": "horizon", "type": "text", "props": { "as": "p", "content": "What the record can't show: …" } } },
      { "kind": "panel", "dock": "bottom", "height": 260, "minHeight": 44, "maxHeight": 520, "title": "ZIPs", "children": [
        { "kind": "widget", "widget": { "id": "zips", "type": "table", "props": {
            "columns": ["zcta", "households", "jobs", "station_nearest", "straight_mi", "road_mi", "status", "tag"],
            "pageSize": 50 } } } ] },
      { "kind": "widget", "widget": { "id": "footer", "type": "text", "props": { "as": "p", "content": "Coverage picture — your TMS and routing engine are the record · local — not shared" } } } ] }
  }],
  "connections": [ "§2.6 — the table is the contract" ]
}
```

### 2.3 What the coverage is — the computation rules

All of it is computed **at build** (§5.2) into one table the browser reads; the browser only compares
distances with the promise and sums. Nothing is routed at runtime.

1. **The demand point.** Each **2024 Census block group** in Los Angeles, Orange, Riverside and San
   Bernardino counties (11,309 — every ACS row matched a geometry row, §4.2) is represented by its **TIGERweb
   internal point** (`INTPTLAT`, `INTPTLON`). The block group carries **households** (ACS 2020–2024 5-year
   B11001_E001) and **jobs** (LODES8 WAC 2024 `C000`, summed over blocks by the first 12 digits of
   `w_geocode` — every LODES block group in the four counties matched a point, §4.2). Households and jobs
   are **two figures, never added**.
2. **Straight-line distance.** Great-circle (haversine, mean Earth radius 6,371.0088 km) from the internal
   point to **each** station, in statute miles; the block group's straight-line distance is the **nearest**
   station's.
3. **Road distance.** **Valhalla** (MIT; the `pyvalhalla` 3.9.1 wheel), **auto costing**, over the
   **Geofabrik Southern California extract dated 2026-11-14T21:20:41Z** (ODbL), matrix **from each station
   to each internal point** (the delivery direction — one-way streets count), in statute miles; the block
   group's road distance is the **nearest station on the road**, which may differ from the straight-line
   nearest (the table keeps both station names). Only block groups within **30 mi straight-line** of a
   station are routed, because road distance is never shorter than straight-line (asserted per pair, §4.3);
   the rest are outside any promise ≤ 30 mi on both sides. Pairs the engine could not snap are kept as
   `road_mi = null` and render *"not reached by the engine"* — counted, never dropped (§4.3 gives the
   count). The duration column is **not requested** — no time exists in v1.
4. **Inside the promise.** A block group is *inside* on a side when that side's distance ≤ the promise
   (`10` or `25` mi, config). Per side: `inside + outside = denominator` for households and for jobs.
5. **The gap.** *Ring-only* block groups are inside straight-line and outside road. A *road-only* block
   group (inside road, outside straight-line) is impossible by rule 3 and is asserted to be zero.
6. **The ZIP row.** Each block group is assigned to the **2020 ZCTA that contains its internal point**
   (TIGERweb layer 1, 674 ZCTAs over the four counties). A point that falls in no ZCTA polygon at the shipped
   generalisation (T6) takes the nearest ZCTA and is flagged. A ZIP's **status on a side** is *inside* when
   **at least half of its households** (from its block groups) are inside on that side, else *outside*; a
   ZIP is **ring-only** when it is inside straight-line and outside road. A ZIP with **no households** (3 in
   the four counties, §4.3) takes its status from its **jobs** the same way and says so on its row. A ZCTA that straddles a county line
   counts **only the households of the four counties**, and its row says so (11 ZCTAs, from the Census 2020 ZCTA–county relationship file, land parts > 0 — `data/zcta-straddle.json`).
7. **The headline figures** are block-group sums (rule 4); the **gap's ZIP figure** is the count of
   ring-only ZIPs and the households in them (rule 6). Both are on the strip, each labelled with its rule,
   so the two never read as one number.
8. **A loaded station file** (CSV `name,lat,lon` or GeoJSON points) recomputes rules 2, 4–7 in the browser
   on the shipped block-group table; rule 3 needs an engine the deployer hosts (§5.8) — without one, the
   right side renders the designed state and the gap is *"not computed — no road side"*.

### 2.4 Theme — `ThemeSpec` and measured contrast

**Character.** A network review document: white paper, slate ink, one deep teal accent; the two methods
each own a colour (violet for straight-line, green for road) and the gap owns brick red. Tabular numerals in
the strip and the list.

```jsonc
"theme": {
  "mode": "light",
  "colors": { "primary": "#0f5f73", "secondary": "#55606a", "success": "#0b6e4f", "info": "#0f5f73",
              "warning": "#8a5a00", "danger": "#a8321d", "light": "#f4f5f2", "dark": "#111315" },
  "fonts": { "scale": "default" },
  "variables": { "--strata-radius-md": "4px", "--strata-motion-base": "180ms" },
  "basemap": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" }
}
```

House tokens (`:root` / `[data-theme=dark]`). Every state is **text plus colour** ("inside on the ring",
"inside on the road", "covered only on the ring", "outside the promise"). **Measured** 2026-11-15 (WCAG 2.x
relative luminance):

| Token | Role | Light | on panel `#ffffff` | on bg `#f4f5f2` | Dark | on panel `#1a1d1f` | on bg `#111315` |
|---|---|---|---|---|---|---|---|
| `--fg` | text | `#1b1f22` | 16.59 | 15.16 | `#eef0ec` | 14.77 | 16.24 |
| `--muted` | secondary, vintages, "local — not shared" | `#55606a` | 6.43 | 5.87 | `#a9b3bb` | 7.95 | 8.74 |
| `--accent` | primary, divider handle, Export | `#0f5f73` | 7.23 | 6.61 | `#6cc7dd` | 8.75 | 9.62 |
| `--straight` | left chip + "inside on the ring" | `#5b3f99` | 8.03 | 7.34 | `#c3a8ff` | 8.36 | 9.19 |
| `--road` | right chip + "inside on the road" | `#0b6e4f` | 6.25 | 5.72 | `#6fd6a8` | 9.57 | 10.52 |
| `--ringonly` | "covered only on the ring" (the gap) | `#a8321d` | 6.69 | 6.11 | `#ff8a70` | 7.36 | 8.09 |
| `--outside` | "outside the promise" | `#55606a` | 6.43 | 5.87 | `#a9b3bb` | 7.95 | 8.74 |
| `--standin` | stand-in badge | `#8a5a00` | 5.93 | 5.42 | `#f0b94a` | 9.47 | 10.41 |
| `--horizon` | "what the record can't show" line | `#6a4e1f` | 7.71 | 7.05 | `#d8bf8a` | 9.47 | 10.41 |
| footer | `--fg` on `--footer-bg` | `#1b1f22` on `#fff4dc` | 15.19 | | `#eef0ec` on `#2a2418` | 13.42 | |

**Worst case 5.42:1** (light `--standin` on the background); every pair clears 4.5:1 in both modes. The
build re-measures in the browser (paint each pair into a 1×1 canvas) and fails below 4.5:1.

**Data colours (both themes; halos change).** ZIP fill by status per side: inside-on-the-ring `#7950f2`
alpha 56/255 (left), inside-on-the-road `#2b8a3e` alpha 56/255 (right), outside the promise no fill with a
0.5 px `#868e96` outline; **ring-only ZIPs** get a 2 px `#c92a2a` outline on **both** sides plus a hatch
`#c92a2a` alpha 90 on the right. Stations `esriSMSDiamond` 12 px `#1b1f22` with a 2 px halo and a
*stand-in* label; the promise ring (left side only — it *is* the straight-line method) 1.5 px dashed
`#5b3f99`. Truck network 3 px `#0b7285`; lane closures (optional) `esriSMSSquare` 7 px `#e8590c`. Halos
`#ffffff` light / `#111315` dark. Fills stay ≤ 64/255 so the basemap's roads read through — roads are the
point of the right side.

### 2.5 Map controls — **mandatory** (one map)

The app has **exactly one map**; it carries the standard controls.

```jsonc
"mapControls": {
  "tools": { "measure": { "units": "imperial" } },
  "scale": { "units": "imperial" },
  "basemap": {
    "initial": "vt-gray",
    "recommendedExtras": ["usgs-imagery-topo"],
    "theme": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" }
  }
}
```

| Requirement | This app |
|---|---|
| Package | `@strata/map-controls` **1.0.4** (current on 2026-11-15), **vendored** into `app/map-controls/` with `strata/packages/map-controls/scripts/vendor.mjs`; `check-drift.mjs` prints **OK**; never edited — an app-level CSS override is the only customisation |
| Cluster | Top-right inside the map: **zoom in · zoom out · home \| layers · basemap · legend · full screen** — never reordered, hidden or removed. **The divider's top ends 12 px below the cluster's bottom edge**; its handle sits at mid-height; with the Layers/Basemap drawer open the divider is clamped left of the drawer (asserted in §6) |
| Basemap catalog | The **full keyless catalog** through the gallery — *Follow the theme* · *Recommended* · *More basemaps* (OpenStreetMap · Esri · USGS · CARTO, licence-tagged). **Never trimmed or replaced** |
| `recommendedExtras` (1) | `usgs-imagery-topo` — a planner checks a foothill or a freeway gap (why a ZIP is ring-only) on imagery with road labels; USGS is public domain, commercial-safe |
| Theme pair | **`vt-gray` / `vt-gray-dark`** — on `osm` the road side's green fill (≤ 56/255) disappears into OSM's green parks and landuse, and the ring-only hatching loses contrast; on `vt-gray` both halves and the hatching read at a glance, and the roads still draw (vt-gray's own lines plus the Caltrans truck network on top). `osm` stays in the gallery; compare the two by screenshot (§6). The authored basemap wins on mount **without being passed as `initialBasemap`** — it equals the light pair, and passing it makes it an explicit pick that stops the theme swap; light ↔ dark swaps the pair; an explicit pick outranks the theme |
| OpenFreeMap | **Never.** No request to it may appear in the network log (§6) |
| Tools | **measure** (imperial) — every left-side figure is a straight-line distance; the planner checks one with the same method the app uses. **No search** — a typed address would go to a geocoder, and a planner types station addresses (SR-4); the ZIP list has a local *find ZIP* box instead. **No draw** — stations come from the file; drawing a station would be the scenario tool the industry app owns. **No locate**, **no print** (the sheet is the print product) |
| Scale bar | **On, imperial**, bottom-left — the promise is miles and the review reads the ring off the map |
| Interaction mode | `measure` sets the mode; closing it **reverts to identify**; the divider drag never changes the mode |
| Drawer | Resizable (260–520 px), arrow-key operable |
| Esc | `if (controls.escape()) return;` first (popup → tool → drawer — in map-controls 1.0.4 a tool and a drawer are mutually exclusive, so a press sees one or the other), then the app's steps: close the promise / network / export menu → clear the ZIP-list filter → release the selected ZIP. Esc never clears tags or the loaded file |
| Layers | One `LayerDescriptor` per layer, top first, each with `about` (what · publisher · vintage · coverage), `services` (URL for *Technical details*), legend HTML and `zoomTo()`: stations (stand-in or loaded) · ZIP status left · ZIP status right · ring-only outline · promise ring · Caltrans truck network · Caltrans functional class (off, z ≥ 11) · Caltrans lane closures D7 + D8 (off; SR-1 context). `topLayers: ["zip-hit", "zip-select", "flash-line"]`. The divider clips by rewriting each side's **source** (`divider.mjs`), not with a layer |
| Labels | `text-font: DEFAULT_TEXT_FONT`; no app `setGlyphs` |
| Map | `dragRotate: false`, `touchPitch: false` (the clip assumes north-up); `preserveDrawingBuffer: true` (the PDF embeds a snapshot); `transformRequest: basemapTransformRequest(catalog)` |
| Conformance | `drive.mjs` runs `runMapControlsConformance({ tools: { measure: true }, expect: { minLayers: 8, scale: { units: "imperial" } } })` |

### 2.6 Connections — the wiring contract (floor 3; this app wires 11)

| # | from | trigger | to | action | options | What the reader sees | React path today |
|---|---|---|---|---|---|---|---|
| 1 | `promise` | `filterChange` | `map`, strip, `zips` | recompute (app-local) | `{ promiseMi: 10 \| 25 }` | Both sides re-shade; strip, gap and list statuses update; the ring redraws | app-local |
| 2 | `network` | `filterChange` | `map`, strip, `zips` | load (app-local) | `{ source: "stand-in" \| "file" }` | Stations swap; a file's right side shows *"road side needs an engine you host"*; badge changes | app-local |
| 3 | `divider` | drag / key | `map` | clip (app-local) | `{ x }` | Left shows straight-line status, right road status; the strip highlights the side under the handle | app-local |
| 4 | `zips` | `rowSelect` | `map` | `flash` + `zoomTo` | `{ layerId: "zip-status", key: "zcta" }` | The ZIP flashes on both sides | dispatcher ships |
| 5 | `zips` | `rowSelect` | popup | show `popupInfo` | ZIP, households, jobs, straight mi + station, road mi + station, both chips, status | Popup above the drawer | identify → popup |
| 6 | `map` (ZIP) | `featureSelect` | `zips` | `viewInTable` | `{ key: "zcta" }` | The list opens and scrolls to the row | dispatcher ships |
| 7 | strip (gap) | click | `zips`, `map` | `filter` | `{ status: "ring-only" }` | List filters to ring-only; map dims the rest | dispatcher ships |
| 8 | `zips` (tag cell) | change | — | local state (app-local) | `{ zcta, tag: "in-house" \| "partner" \| "check" }` | Tag shows; *local — not shared*; count of tags in the Export menu | app-local |
| 9 | `export` | `buttonClick` | — | `export` (app-local) | `{ shape: "zip-hand-off-sheet" }` | PDF + CSV + GeoJSON download | `export` has no dispatcher; app-local |
| 10 | promise / divider / filter | change | — | `setUrlParam` | `{ keys: ["promise", "x", "status", "zcta"] }` | `?promise=25&x=50&status=ring-only` round-trips (tags and loaded files never enter the URL) | dispatcher ships |
| 11 | `theme` | mode change | `map` | basemap follows (built in) | — | `vt-gray` ↔ `vt-gray-dark` | built in |

**Keyboard.** `[` / `]` move the divider 5 % · `Home` / `End` divider to 10 % / 90 % · `P` opens the promise
menu · `Z` opens / closes the ZIP list · `M` measure · `L` `B` `G` `F` the map keys · `Esc` unwinds one step
per press (§2.5). **Deep link** as in row 10.

### 2.7 The promise config, the strip and the designed states

**Promise config** (`promise.json`; a change of promise is an edit here, never in code):

```jsonc
{
  "promises": [
    { "id": "same-day", "label": "same-day 10 mi", "mi": 10 },
    { "id": "next-day", "label": "next-day 25 mi", "mi": 25, "default": true }
  ],
  "routedWithinStraightMi": 30,
  "zipRule": "inside when at least half of the ZIP's households are inside",
  "note": "Miles from the station, never days or hours — the matrix has no duration column."
}
```

A promise above `routedWithinStraightMi` is refused with *"the road table covers 30 mi straight-line —
rebuild it (§5.2) for a longer promise"*.

**The coverage strip** (always three blocks, each under one chip): *straight-line* (households inside · of ·
outside, then jobs the same) · *the gap* (ring-only: ZIPs · households · jobs, plus *"ring-only block groups:
N households"* as the rule-4 figure) · *road* (as the left). Every block names *ACS 2020–2024* or *LODES
2024* and the four-county denominator.

**The horizon line** (one line, always under the strip, in `--horizon`): *"What the record can't show:
parcel volumes and order density (households and jobs stand in for demand) · station capacity and vans ·
delivery windows and cut-off times · traffic and time of day (distance, not time) · roads newer than the
extract · truck legality off the designated network."*

**Designed states.**

| State | Copy |
|---|---|
| Stand-in network (first paint) | Badge *"stand-in network — city-level points, not the operator's facilities"* on the layer, legend, strip and every figure |
| Loaded station file, no engine | Right side shaded neutral with *"road side needs an engine you host — straight-line only. Your stations stay on this machine."* Gap: *"not computed — no road side"* |
| Loaded station outside the routed area | *"This station is outside the shipped road table (Southern California extract) — straight-line only for it."* |
| Block group not reached by the engine | Counted in the strip: *"N block groups (H households) not reached by the engine — shown outside on the road side"* (§4.3) |
| ZIP straddling the county line | Popup: *"Households counted for LA, Orange, Riverside and San Bernardino counties only."* |
| Point in no ZCTA polygon | Popup: *"Assigned to the nearest ZIP (no ZCTA polygon contains this block group's point)."* |
| No ring-only ZIP at this promise | *"No ZIP is covered only on the ring at 10 mi — both methods agree here."* (never a hidden strip) |
| Promise above the table | As above (refused, with the rebuild pointer) |
| Lane closures failed / empty | As the freshness rule in §2.0 |
| List longer than the page | *"1–50 of N · +M more"* — pages, never truncates |

### 2.8 Capability sweep

| Capability | Where this design uses it — or why it does not |
|---|---|
| Swipe / compare (app-local `method-divider`, one map) | **The signature.** Left = straight-line, right = road |
| `map` + `mapControls` | One map; §2.5 |
| `legend` (interactive) | Source · vintage per entry; the stand-in badge in the stations entry |
| `kpi` | The three strip blocks |
| `filter` | Network source, promise, ZIP-list status |
| `table` | The ZIP list (paged, "+N more", local find-ZIP box) |
| `button` + menu | Export ▾ |
| `theme-switch` | Light / dark; basemap follows |
| `panel` (resizable, bottom) | The ZIP list (44–520 px) |
| `text` | Method line, horizon line, footer, designed states |
| Processing | Haversine + threshold sums in the browser; the road table is build-time (§5.2) |
| Upload (local import) | The carrier's station file — browser only |
| Measure / scale bar | On, argued in §2.5 |
| Export / report | PDF + CSV + GeoJSON (§5.7) |
| `setUrlParam` / deep link | Row 10 of §2.6 |
| Live context (`StreamDataSource`-style polling) | Caltrans lane closures, optional, off by default, SR-1 chip — no figure depends on it |
| Optional write-back (`@strata/auth-arcgis`, `assertEsriBackend`) | Documented in §5.8, **never required**; off in the demo |
| Routing / isochrones / drive time at runtime | **Never** — the road side is a precomputed distance table with its engine named; no time |
| `directions` widget / `plugin-routing` | **Never** — it would route at runtime against a public router (terms and SR-4) |
| Geocoder / place search | **Never** — station addresses stay local (§2.5 Tools) |
| `chart` / `gauge` / curve | Not used — a cumulative curve is the health app's device; a gauge reads as a score |
| Insets / multi-map / node toggles | **Never** — the industry network app's devices |
| `views` / time slider | Not used — no time axis (the fleet app's) |
| Rank / score / share | **Never** |
| `edit` / `updateRecord` | Not used — read-only |
| `data-actions`, `share`, `bookmarks`, `splash` | Not used — the deep link is the share |
| Arcade | Not used — renderers are field-based |
| Ask (AI) | Off in this release |
| **i18n / bilingual** | **Deliberately not used: English-only product decision** |

### 2.9 New-widget blocks — each ships with its fallback

1. **`method-divider`** — a vertical divider over **one** map: a handle (≥ 44 px, `role="slider"`,
   `aria-valuenow` 0–100, arrow / `[` `]` keys), side chips "◧ straight-line" / "◨ road · Valhalla" either
   side. On move it unprojects the divider's top and bottom screen points to a north-up **clip polygon** and
   sets two GeoJSON sources: `zip-status-left ∩ left-of-divider` and `zip-status-right ∩ right-of-divider`
   (the ring-only outline is drawn on both, unclipped). Recomputes on divider move and map `move`
   (rAF-throttled). Props `{ initial: 50, topInset: <cluster bottom + 12> }`. Emits `change { x }`.
   **Fallback:** the registry `swipe` with two synced map panes — loses the single cluster (each pane would
   need its own), so it is for a React port only, never shipped in the vanilla build.
2. **`coverage-strip`** — three blocks (left · gap · right), each a button: the gap emits connection 7.
   **Fallback:** a row of `kpi`.

## 3. Data sources

Five ArcGIS layers, two Caltrans JSON feeds, two Census bulk files and one OSM extract — all keyless. Every
ArcGIS layer and both Caltrans feeds answered with CORS for `Origin: http://localhost:8160` (§4), so
`server.mjs` is a static server and opens no upstream sockets. **The demand table and the road table are
build-time** (§5.2): the LODES file sends no CORS header and the road side needs an engine, so neither is
fetched by the browser. ZCTA geometry is a build-time extract too (674 polygons, generalised), so first
paint needs no service. "OID" is what each layer reports — **never assumed**.

| # | Role | Authority | URL | Fields used | OID | Vintage shown | Cadence | Empty state | Trap |
|---|---|---|---|---|---|---|---|---|---|
| D1 | **Road side** — the network the engine reads | OpenStreetMap contributors (ODbL 1.0), extract by Geofabrik | `download.geofabrik.de/north-america/us/california/socal-latest.osm.pbf` → 307 → `socal-261114.osm.pbf` | the routable way network (Valhalla `auto` costing) | — | *"OSM extract 2026-11-14"* (`socal-updates/state.txt` timestamp 2026-11-14T21:20:41Z) | Geofabrik daily; **this app rebuilds per vintage, on demand** | — | T1 the public demo router is not the engine; T2 Windows build machine — Valhalla wheel, not OSRM |
| D2 | **Road engine** | Valhalla contributors (MIT) — `pyvalhalla` 3.9.1 wheel | `pypi.org/project/pyvalhalla` | `valhalla_build_tiles`, `Actor.matrix` (`costing: auto`, `units: miles`) | — | *"Valhalla <version>, precomputed <date> on a build machine"* | per rebuild | engine missing → build stops (no fallback to a public router) | T2, T3 |
| D3 | Demand — households | US Census Bureau, ACS 5-year 2020–2024 table-based summary file | `www2.census.gov/programs-surveys/acs/summary_file/2024/table-based-SF/data/5YRData/acsdt5y2024-b11001.dat` | `GEO_ID`, `B11001_E001` (total households); `B11001_M001` named in About, not summed | — | *"ACS 2020–2024 5-yr"* (file 2026-01-29) | annual | — | T4 the API is key-gated (302 → missing_key); the bulk file is keyless |
| D4 | Demand — jobs | US Census Bureau, LEHD LODES8 WAC | `lehd.ces.census.gov/data/lodes/LODES8/ca/wac/ca_wac_S000_JT00_2024.csv.gz` | `w_geocode` (first 12 digits = block group), `C000` (total jobs) | — | *"LODES 2024"* (file 2026-10-14) | annual | — | T5 no CORS — build-time only |
| D5 | Demand points | US Census Bureau, TIGERweb ACS 2024 | `tigerweb.geo.census.gov/arcgis/rest/services/TIGERweb/tigerWMS_ACS2024/MapServer/10` | `GEOID, INTPTLAT, INTPTLON` | layer JSON **none**; ids say `OBJECTID` | *"block groups 2024"* | annual | — | T7 TIGERweb layers report no `objectIdField` |
| D6 | ZIP unit (ZCTA 2020) | US Census Bureau, TIGERweb | `tigerweb.geo.census.gov/arcgis/rest/services/TIGERweb/PUMA_TAD_TAZ_UGA_ZCTA/MapServer/1` | `ZCTA5` + polygon (generalised `maxAllowableOffset=0.0005`) | layer JSON **none**; ids say `OBJECTID` | *"ZCTA 2020"* | decennial | PO-box-only ZIPs have no ZCTA — About says so | T6 generalised polygons leave 47 internal points in no polygon; T7 |
| D7 | Stand-in station points | US Census Bureau, TIGERweb Incorporated Places (Census 2020) | `tigerweb.geo.census.gov/arcgis/rest/services/TIGERweb/Places_CouSub_ConCity_SubMCD/MapServer/25` | `NAME, GEOID, INTPTLAT, INTPTLON` (Santa Fe Springs `0669154`, Ontario `0653896`) | layer JSON **none**; ids say `OBJECTID` | *"stand-in — Census place internal point, 2020"* | — | — | T8 the announced network has no public street address — city-level points, labelled |
| D8 | Truck network (linehaul context) | Caltrans | `caltrans-gis.dot.ca.gov/arcgis/rest/services/CHhighway/Truck_Network/FeatureServer/0` | `RT, DESIG, BEGIN_LOCA, END_LOCATI` | `OBJECTID` | *"fetched <date>"* — no edit date in the service | irregular | — | 825 rows statewide; fetched in 100-row pages with `maxAllowableOffset` 0.0002° and one retry per page (the one-page reply is cut mid-JSON at ~105–110 s); 106 in the demo box (`-118.7,33.6,-117.0,34.4`, which is also the app's `DEMO_BOUNDS` (first paint, Home); `test-coverage.mjs` reads the box from `DEMO_BOUNDS` and refuses to run if it drifts) |
| D9 | Road class (context, off) | Caltrans (HPMS functional classification) | `caltrans-gis.dot.ca.gov/arcgis/rest/services/CHhighway/CRS_Functional_Classification/FeatureServer/0` | `F_System, RouteID` | `OBJECTID` | *"fetched <date>"* | — | "zoom in to see road class" below z 11 | 186,476 rows in the box — **viewport queries at z ≥ 11 only**, paged on the OID; `maxRecordCount` 2000 |
| D10 | Lane closures (SR-1 context, off) | Caltrans Lane Closure System | `cwwp2.dot.ca.gov/data/d7/lcs/lcsStatusD07.json` · `…/d8/lcs/lcsStatusD08.json` | `recordTimestamp.recordEpoch`, `closure.typeOfClosure`, `code1097/1098/1022`, `location.begin` | — | record time + fetch time + *"~5 min"* | ≈ 5 min | *"No full closures on the truck network in this view as of hh:mm"* | T9 "now" must be derived (1097 true, 1098 false, 1022 false); 11.7 MB per D7 fetch — poll only while the layer is on |

**Recorded absent (cited in About):** the operator's real facility addresses (not on the public record —
T8); a road table for a loaded network without a deployer-hosted engine (by design, SR-4); parcel volumes,
station capacity and delivery windows (no public register — the horizon line).

## 4. Verify — commands and literal responses

Run on 2026-11-15 from a Windows build machine. Every block below is the literal output; the offline suite
(§6) compares the shipped tables with §4.2 and §4.3 and fails on any drift. Each ArcGIS probe asks the
layer JSON for `objectIdField`, then `returnIdsOnly=true` for `objectIdFieldName` — the OID is **read,
never assumed** — with `Origin: http://localhost:8160` to see the CORS answer the app will get.

### 4.1 The services the browser calls (D5–D10)

```
$ python -I tools/reprobe.py          # layer JSON + returnCountOnly + returnIdsOnly, Origin http://localhost:8160
2026-11-15T10:48:40Z caltrans-truck-network
  name='Truck Network' objectIdField(layer json)=OBJECTID maxRecordCount=2000 geometryType=esriGeometryPolyline
  count=106 ids.objectIdFieldName=OBJECTID ids=106 HTTP 200 ACAO=http://localhost:8160
2026-11-15T10:49:24Z caltrans-functional-class
  name='CRS - Functional Classification' objectIdField(layer json)=OBJECTID maxRecordCount=2000 geometryType=esriGeometryPolyline
  count=186476 ids.objectIdFieldName=OBJECTID ids=186476 HTTP 200 ACAO=http://localhost:8160
2026-11-15T10:49:28Z tigerweb-zcta-2020-L1
  name='2020 Census ZIP Code Tabulation Areas' objectIdField(layer json)=None maxRecordCount=100000 geometryType=esriGeometryPolygon
  count=465 ids.objectIdFieldName=OBJECTID ids=465 HTTP 200 ACAO=http://localhost:8160
2026-11-15T10:49:33Z tigerweb-acs2024-bg-L10
  name='Census Block Groups' objectIdField(layer json)=None maxRecordCount=100000 geometryType=esriGeometryPolygon
  count=11309 ids.objectIdFieldName=OBJECTID ids=11309 HTTP 200 ACAO=http://localhost:8160
2026-11-15T10:50:37Z tigerweb-places-L25
  name='Incorporated Places' objectIdField(layer json)=None maxRecordCount=100000 geometryType=esriGeometryPolygon
  count=2 ids.objectIdFieldName=OBJECTID ids=2 HTTP 200 ACAO=http://localhost:8160
   {"NAME": "Santa Fe Springs city", "GEOID": "0669154", "INTPTLAT": "+33.9335648", "INTPTLON": "-118.0626113"}
   {"NAME": "Ontario city", "GEOID": "0653896", "INTPTLAT": "+34.0370423", "INTPTLON": "-117.6059557"}
2026-11-15T10:52:24Z cwwp2 d7/lcs/lcsStatusD07.json HTTP 200 bytes=11695781 Last-Modified=Sun, 15 Nov 2026 10:49:51 GMT ACAO=*
  records=3843 newest recordEpoch=1794739383 (2026-11-15T10:43:03Z) active(1097 true,1098 false,1022 false)=45 full=26
2026-11-15T10:52:36Z cwwp2 d8/lcs/lcsStatusD08.json HTTP 200 bytes=3257036 Last-Modified=Sun, 15 Nov 2026 10:51:48 GMT ACAO=*
  records=1075 newest recordEpoch=1794739683 (2026-11-15T10:48:03Z) active(1097 true,1098 false,1022 false)=19 full=13
```

Counts are for the demo box (LA basin + Inland Empire envelope), except block groups (the four counties,
`STATE='06' AND COUNTY IN ('037','059','065','071')`) and places (the two `GEOID`s). The ZCTA count of 465
is the box; the build fetches the points' envelope and gets 674 (§4.2). A first places probe asked layer 25
of `tigerWMS_Census2020`, which is *Consolidated Cities Labels* (count 0, then an error body with no
`features` key); layer numbers differ between TIGERweb services, so the build's probe asserts the layer
`name` and the `features` key before reading (the block shown is the D7 service of §3). The Truck Network holds **825** rows
statewide within one `maxRecordCount` (2000, read 2026-11-15) — but the app pages 100 rows, generalised, because the single statewide reply streams at ~90 KB/s and is cut mid-JSON at ~105–110 s (3 of 4 tries truncated; 9 pages in 12 s whole).

### 4.2 The build-time tables (D1–D4, D6)

```
$ curl -sI https://www2.census.gov/programs-surveys/acs/summary_file/2024/table-based-SF/data/5YRData/acsdt5y2024-b11001.dat
HTTP/1.1 200 OK
Content-Length: 45827971
Last-Modified: Thu, 29 Jan 2026 12:42:57 GMT

$ curl -sI https://lehd.ces.census.gov/data/lodes/LODES8/ca/wac/ca_wac_S000_JT00_2024.csv.gz
HTTP/1.1 200 OK
Last-Modified: Wed, 14 Oct 2026 17:42:58 GMT
Content-Length: 6372235
Content-Type: application/x-gzip
                                       (no Access-Control-Allow-Origin header — T5)

$ python -I tools/build-tables.py tools/cache        # 2026-11-15T11:08:06Z
BG rows 11309 ACS matched 11309 ACS rows 11309
households 5949659 jobs(LODES C000 2024, BGs with a point) 8325966 LODES 4-county jobs total 8325966 LODES BGs without point 0
BG points in no ZCTA (nearest used): 47 ZCTAs used: 519
straight 10 mi: inside hh 1052868 in 2193 BGs · outside 4896791 · jobs inside 1480829 of 8325966
straight 25 mi: inside hh 4214617 in 8227 BGs · outside 1735042 · jobs inside 6611212 of 8325966
zcta_4co features 674

$ curl -sI https://download.geofabrik.de/north-america/us/california/socal-latest.osm.pbf
HTTP/1.1 307 Temporary Redirect
Location: https://download.geofabrik.de/north-america/us/california/socal-261114.osm.pbf
$ curl -s https://download.geofabrik.de/north-america/us/california/socal-updates/state.txt
# original OSM minutely replication sequence number 7372873
timestamp=2026-11-14T21\:20\:41Z
sequenceNumber=2912
$ curl -s https://download.geofabrik.de/north-america/us/california/socal-latest.osm.pbf.md5
fc28523ab5ed83382620420564f8c586  socal-latest.osm.pbf
$ md5sum tools/cache/socal-261114.osm.pbf ; stat -c %s tools/cache/socal-261114.osm.pbf
fc28523ab5ed83382620420564f8c586 *tools/cache/socal-261114.osm.pbf
673213834

$ python -c "import valhalla; print(valhalla.__version__)"
3.9.1
$ valhalla_build_tiles.exe -c valhalla.json tools/cache/socal-261114.osm.pbf
  started 2026-11-15T10:57:20Z · finished 2026-11-15T11:02:13Z
$ du -sh vtiles ; find vtiles -name "*.gph" | wc -l
869M	vtiles
340
```

The ZCTA extract (674 polygons) covers the block-group envelope, so it includes ZCTAs that only touch the
four counties; **519** of them hold at least one block-group point and become ZIP rows. The **47** points in
no polygon at the shipped generalisation take the nearest ZCTA and carry `zcta_nearest: true` (T6).

### 4.3 The road table and the coverage figures

```
$ python -I tools/build-road.py vtiles data/demand-bg.json data/road-bg.json 30 100
{"engine": "Valhalla", "pyvalhalla": "3.9.1", "costing": "auto", "units": "miles", "targets": 8952, "pairs": 17904, "null_pairs": 166, "max_straight_mi": 30.0, "seconds": 609.8, "computed_utc": "2026-11-15T11:13:12Z"}

$ python -I tools/coverage-stats.py data
DEN_HH=5949659 DEN_JOBS=8325966
routed_bgs=8952 null_pair_bgs_all_null=83 viol_lt_minus_0.25=0 nearest_station_differs=238
ratio road/straight p10 p50 p90=[1.18, 1.338, 1.646]
P10:
  SL_HH=1052868
  SL_BG=2193
  SL_J=1480829
  SL_OUT=4896791
  SL_JOUT=6845137
  RD_HH=522463
  RD_BG=1058
  RD_J=778461
  RD_OUT=5427196
  RD_JOUT=7547505
  GAP_BG=1135
  GAP_BGHH=530405
  GAP_BGJ=702368
  ROADONLY_BG=0
  NOTREACHED_BG=18
  NOTREACHED_HH=10048
  Z_ROWS_WITH_HH=519
  Z_ZERO_HH=3
  Z_inside-both=39
  ZHH_inside-both=531566
  Z_ring-only=40
  ZHH_ring-only=560402
  ZJ_ring-only=631692
  Z_outside-both=440
  ZHH_outside-both=4857691
  Z_road-only=0
  ring_only_top8 (zcta, households, jobs)=[["90805", 27478, 14636], ["92804", 25699, 13485], ["90280", 25199, 21583], ["91709", 25192, 16929], ["92335", 24298, 41394], ["92509", 20773, 18496], ["91766", 19705, 23917], ["92801", 19472, 27962]]
P25:
  SL_HH=4214617
  SL_BG=8227
  SL_J=6611212
  SL_OUT=1735042
  SL_JOUT=1714754
  RD_HH=3194695
  RD_BG=6336
  RD_J=4619772
  RD_OUT=2754964
  RD_JOUT=3706194
  GAP_BG=1891
  GAP_BGHH=1019922
  GAP_BGJ=1991440
  ROADONLY_BG=0
  NOTREACHED_BG=74
  NOTREACHED_HH=37770
  Z_ROWS_WITH_HH=519
  Z_ZERO_HH=3
  Z_inside-both=247
  ZHH_inside-both=3198545
  Z_ring-only=92
  ZHH_ring-only=994404
  ZJ_ring-only=1838722
  Z_outside-both=180
  ZHH_outside-both=1756710
  Z_road-only=0
  ring_only_top8 (zcta, households, jobs)=[["90034", 27231, 17971], ["90066", 25874, 18516], ["90731", 23331, 20235], ["92627", 22862, 21400], ["90025", 22342, 23171], ["92646", 21830, 11084], ["92620", 20545, 8182], ["92648", 20259, 18302]]
```

Read as the app reads it:

- **8,952 block groups routed** (all within 30 mi straight-line of a station), 17,904 pairs in 609.8 s;
  **166 null pairs = 83 block groups the engine could not snap from either station** (both pairs null for
  every one) — kept as `road_mi = null`, shown *"not reached by the engine"*: 18 block groups / 10,048
  households inside the 10-mile ring, 74 / 37,770 inside the 25-mile ring. They count as *outside* on the
  road side and the strip names them.
- **No pair is shorter on the road than straight-line by more than 0.25 mi** (T3) and **road-only is zero**
  at both promises — §2.3 rule 5 holds. The road-nearest station differs from the straight-line-nearest for
  238 block groups.
- Across all routed block groups road ran **1.18× / 1.34× / 1.65×** straight-line (p10 / p50 / p90) — wider
  than the nine demo-router pairs of §1.5 (1.16–1.51×), as expected over the full basin including the
  foothills and the Palos Verdes and Chino Hills edges.
- **Next-day 25 mi:** straight-line 4,214,617 of 5,949,659 households inside (1,735,042 outside); road
  3,194,695 inside (2,754,964 outside). Jobs 6,611,212 vs 4,619,772 of 8,325,966. **Ring-only: 92 ZIPs ·
  994,404 households** (1,891 block groups · 1,019,922 households at block-group level — the strip labels
  which rule each figure follows).
- **Same-day 10 mi:** straight-line 1,052,868 → road 522,463 households; **ring-only 40 ZIPs · 560,402
  households**.
- **519 ZIP rows**; 3 of them have no households (91608, 90095, 92369 — 836, 20,723 and 2,986 jobs) and take
  their status from jobs instead (§2.3 rule 6 — the row says *"no households — status by jobs"*).

### 4.4 Traps

- **T1 — the public demo router is not the engine.** Its usage policy limits it to reasonable,
  non-commercial use at about one request per second; a shipped, sold matrix is outside that. It was used
  once on 2026-11-15 for nine probe pairs (evidence for §1.5 only) and never feeds a table.
- **T2 — Windows build machine, no Docker.** No Docker is available for an OSRM container; the Valhalla Python wheel
  (`pyvalhalla` 3.9.1) carries `valhalla_build_tiles.exe`. `python -m valhalla valhalla_build_tiles` cannot
  find it, and the bare `.exe` exits 0 silently unless `pyvalhalla.libs/` and `valhalla/bin/` are on
  `PATH` — check that `vtiles/` holds `.gph` files (340 here) before routing.
- **T3 — snapping makes some road distances shorter than great-circle.** The engine snaps the station and
  the internal point to the nearest edge, so at short range road can be a fraction of a mile under
  straight-line. Assert `road_mi ≥ straight_mi − 0.25`, never strictly. **T3b** — a 2 × 1,000 matrix call
  raised `MemoryError: bad allocation`; chunks of 100 targets do not.
- **T4 — the ACS API is key-gated** (302 → `missing_key`); the table-based summary file is keyless.
- **T5 — LODES sends no CORS header** — build-time download only.
- **T6 — generalised ZCTA polygons leave 47 internal points in no polygon** — nearest ZCTA, flagged.
- **T7 — TIGERweb layers report `objectIdField: null` in layer JSON**; `returnIdsOnly` names `OBJECTID`.
  Page and select on that, read per layer.
- **T8 — the announced network has no public street address.** The stations are Census place internal
  points (Santa Fe Springs `0669154`, Ontario `0653896`), badged *"stand-in — city-level points, not the
  operator's facilities"* everywhere they appear.
- **T9 — Lane Closure System "now" is derived**: a closure is active when `code1097` is true and `code1098`
  and `code1022` are false; the D7 file is 11.7 MB — poll only while the layer is on.
- **T10 — the ACS file's `GEO_ID` has a 9-character prefix** (`1500000US`) — the county is `GEO_ID[11:14]`;
  slicing 12:15 matches zero rows and raises nothing.
- **T11 — never call `queryRenderedFeatures` on the hatch layer.** MapLibre 4.7.1 can throw *"feature index
  out of bounds"* on a `fill-pattern` layer. Clicks use `zip-hit`; a suite counts the ring-only outline
  sublayer and checks the hatch from its source data.

## 5. Build steps — the house vanilla pattern

Follow `strata/docs/guide/building-apps.md` §1 (the deliverable), §1b (the shell) and §2 (the rules that
make numbers trustworthy) exactly; this section adds only what is specific to this app. Port **8160**.

### 5.0 Guided wizard — the answers that set the defaults

| Question | Default for the demo |
|---|---|
| Network | **Stand-in network** — Santa Fe Springs and Ontario at their Census place internal points, badged |
| Promise | *next-day 25 mi* (and *same-day 10 mi* in the menu) |
| Demand | households (ACS 2020–2024) and jobs (LODES 2024), the four counties |
| Divider | 50 % |
| Theme | light; pair `vt-gray` / `vt-gray-dark` (§2.5) |

### 5.1 Prerequisites and vendoring

`cd strata && pnpm install && pnpm -r build`; vendor `@strata/map-controls` with
`node packages/map-controls/scripts/vendor.mjs <path-to>/app` — the script takes the **app directory** and
writes `app/map-controls/` itself; prove it with `check-drift.mjs <path-to>/app`. MapLibre GL JS **4.7.1**
from a pinned CDN build (a known limit: the app does not paint offline). **No Turf at runtime** — the browser
only compares numbers; the divider clip uses the vendored controls' geometry helpers or a 30-line
rectangle clip in `divider.mjs`. **No jsPDF** — the sheet's PDF is written by a dependency-free `pdf.mjs`
(text + one embedded JPEG).

**Build machine for the road table** (once per extract vintage, not per deploy): Python 3.12 with
`pyvalhalla==3.9.1` in a virtual environment (wheels for Windows, macOS and Linux — no Docker needed), about
4 GB of free disk and 8 GB of RAM. The OSRM backend is equally valid on a Linux build machine (BSD-2); this
recipe ships Valhalla because its wheel runs on the same Windows build machines as the rest of the house
pattern (T2). Either way the engine, its version, the costing/profile and the extract date go on the right
side's chip.

### 5.2 Build-time tables (`tools/build-tables.py` + `tools/build-road.py`, run once per vintage)

Downloads go into a fresh, empty `tools/cache/` directory; scripts never run from inside it.

1. **Demand table** (`tools/build-tables.py`, standard library + `shapely`): fetch D5 block-group internal
   points for counties `037, 059, 065, 071` (paged, `orderByFields=OBJECTID`), read D3 (rows starting
   `1500000US06` whose county slice `GEO_ID[11:14]` is one of the four — T10) and D4 (sum `C000` by
   `w_geocode[:12]`), fetch D6 ZCTAs over the points' envelope (ids first, then 200 at a time,
   `outSR=4326`, `maxAllowableOffset=0.0005`), assign each point to its containing ZCTA (nearest if none,
   flagged — T6), compute both straight-line distances (§2.3 rule 2). Assert: 11,309 points, 11,309 ACS
   rows matched, every LODES block group matched, households = **5,949,659**, jobs = **8,325,966**.
   Write `data/demand-bg.json` and `data/zcta-4co.geojson`.
2. **Road table** (`tools/build-road.py`, in the `pyvalhalla` venv): download D1 (`socal-latest` → note the
   dated file name and `state.txt`), check its `.md5`, then
   `valhalla_build_tiles.exe -c valhalla.json socal-<yymmdd>.osm.pbf` with `pyvalhalla.libs/` and `valhalla/bin/` on `PATH` (T2 — `python -m valhalla …` cannot find the executable on Windows; about 5 min and 0.9 GB of tiles for this extract) (config from
   `valhalla.get_config(tile_extract="", tile_dir="vtiles")`; `service_limits.auto.max_matrix_distance`
   raised to 1,000,000 m and `max_matrix_location_pairs` to 100,000), then `Actor.matrix` from the two
   stations to every block-group point within **30 mi straight-line**, in chunks of **100** targets (1,000 per call raised `MemoryError: bad allocation` on a 2 × 1,000 request — T3b),
   `costing: auto`, `units: miles`, **no duration requested**. Assert per pair `road_mi ≥ straight_mi −
   0.25` (snapping tolerance — T3) and report the count of null pairs. Write `data/road-bg.json` with a
   header `{engine, engine_version, costing, units, extract_file, extract_timestamp, extract_md5,
   computed_utc, routed_within_straight_mi, null_pairs}`.
3. **Literal check.** Both scripts print the §4.2 / §4.3 lines; the offline suite compares them with the
   numbers in this recipe and fails on any drift (a new vintage updates the recipe first).
4. **Attribution.** `data/road-bg.json` is a work produced from an ODbL database: the header, the right
   side's chip and every export carry *"© OpenStreetMap contributors (ODbL) · Valhalla"*, and the build
   scripts ship beside the table so the table can be regenerated (ODbL "produced work" — §1.3).

### 5.3 Files

Everything — server, suites and build tools included — lives **inside `app/`**:

```
app/
  index.html            shell (header + method line, map, divider, strip, horizon, ZIP list, footer); one inline module → globalThis.__app
  styles.css            tokens (§2.4), skeleton (§2.1), phone layout, divider below the cluster
  layers.mjs            LayerDescriptors (§2.5 Layers row), MAP_CONTROLS_SPEC
  promise.json          §2.7 promise config
  coverage.mjs          pure: demand table + road table + stations + promise → per-BG status, per-ZIP rows, strip figures (§2.3)
  stations.mjs          stand-in points; the station-file parser (CSV / GeoJSON) — browser only
  divider.mjs           method-divider (§2.9): clip boxes from screen x, side-tagged sources
  strip.mjs · ziplist.mjs   coverage strip (§2.7) and the paged ZIP list with tags (local — not shared)
  (closures)            the optional D10 poller lives in the inline module (pollClosures) with parseClosures in layers.mjs: record/fetch time, last good copy, empty state (SR-1)
  sheet.mjs · pdf.mjs   export: PDF (dependency-free) + CSV + GeoJSON (§5.7)
  server.mjs            static server on 8160 only (no upstream proxy — every runtime source answers CORS)
  test-render.mjs       offline suite (+ test-panels.inc.mjs, section 11: list · tags · straddle · export) · test-coverage.mjs live suite · drive.mjs browser suite (CDP 9160)
  pdf.mjs               dependency-free PDF 1.4 writer (text + one embedded JPEG)
  tools/build-tables.py · tools/build-road.py · tools/valhalla.json
  map-controls/         vendored 1.0.4, never edited
  data/demand-bg.json · data/road-bg.json · data/zcta-4co.geojson · data/zcta-straddle.json (11 ZCTAs, Census 2020 ZCTA–county relationship file, land parts > 0) · shots/
  README.md             building-apps.md §5
```

### 5.4 `coverage.mjs` — the domain (pure, no DOM)

`computeCoverage({ demand, road, stations, promiseMi, roadAvailable })` →
`{ left: {households:{inside,outside,denominator}, jobs:{…}}, right: {…} | null, gap: {bgHouseholds,
bgJobs, zips, zipHouseholds, zipJobs}, rows: [{zcta, households, jobs, stationStraight, straightMi,
stationRoad, roadMi, statusLeft, statusRight, status, flags}], chips: {left, right}, notReached }`.
`status` ∈ `inside-both | ring-only | outside-both` (and `road-only`, asserted empty). A ZIP's `straightMi`
/ `roadMi` shown in the list is the **household-weighted median** of its block groups' distances (a
display value; the status follows §2.3 rule 6). Every number rounds once, at display. The offline suite runs
it on the shipped tables and asserts §4.2 / §4.3 exactly.

### 5.5 `layers.mjs` — the map spec

ESRI `drawingInfo` per layer (unique-value renderer on `status_left` / `status_right` for the ZIP layers,
`esriSMSDiamond` for stations, `esriSMSSquare` for closures, fills ≤ 56/255 — §2.4); ZIP layers from the
shipped GeoJSON with the per-ZIP figures joined in at load; the truck network fetched in 100-row pages (825
rows, §3 D8) with *"fetched hh:mm"*; road class by viewport at z ≥ 11; `popupInfo` on ZIPs (both distances, both
chips, households, jobs, status, the straddle and nearest-ZIP flags).

### 5.6 The divider, the strip and the ZIP list

As §2.1 / §2.7 / §2.9. The divider is clamped between 5 % and 95 % of the map width and never enters the
cluster's column above its bottom edge + 12 px. The ZIP list pages 50 rows with *"1–50 of N · +M more"*,
sorts by any column, filters by status, and has a local *find ZIP* box (no request).

### 5.7 The export — the ZIP hand-off sheet

- **PDF** (letter, landscape): title *"ZIP hand-off sheet — draft for the network review"*; network source
  (*stand-in* badge or *loaded file*), promise; both method chips; the map snapshot with the divider; the
  strip; the horizon line; the ZIP table (ring-only first, then inside both, then outside both, every row);
  tag counts; "Standards named"; sources (layer · publisher · vintage · fetched; *"© OpenStreetMap
  contributors (ODbL) · Valhalla"*); the not-of-record footer on every page.
- **CSV** `zip_hand_off_<stand-in|network>_<promise>mi_<yyyymmdd>.csv`:
  `zcta,households,jobs,station_nearest_straight,straight_mi,station_nearest_road,road_mi,inside_straight,inside_road,status,tag,method_left,method_right,engine,profile,network_vintage,precomputed,truck_network,acs_vintage,lodes_vintage,network_source,flags,not_of_record`
  — the shape the allocation names, widened with the station per method and the flags; a final block of
  total rows (`denominator_households`, `denominator_jobs`, inside/outside per side, gap).
- **GeoJSON** same stem: one feature per ZIP with the CSV properties and `draft: "network review"`; the
  stations as points (*stand-in* or the loaded names).

### 5.8 Local state, a customer-hosted engine, and the optional write-back

Promise, divider position, list filter, ZIP tags and the loaded station file: **local — not shared**
(memory + `localStorage`, try/catch; tags and files never in the URL). **A loaded network's road side**
comes only from an engine the deployer hosts: `config.json` may name `roadEngine: { url, kind:
"valhalla" | "osrm" }` on the deployer's own network; the app then sends **only station coordinates and
block-group internal points** (public geometry plus the customer's stations, to the customer's own engine)
and labels the chip with that engine. Unset (the default) → the designed state in §2.7. **Optional, never
required:** write the ZIP coverage layer to the customer's own ArcGIS (`@strata/auth-arcgis` —
`assertEsriBackend`, a short-lived referer-bound token; never stored or printed). Off in the demo; the
signature loop never calls it.

### 5.9 Run

`node server.mjs` → `http://localhost:8160`. Only port 8160; the suites start and stop their own server.

## 6. Verify the app

The three harnesses of building-apps.md §3, and the build gate of §7. Each check below is a named assertion.

**Offline (`test-render.mjs`, deterministic, on the shipped tables):** `coverage.mjs` reproduces §4.2 and
§4.3 **exactly** — denominator 5,949,659 households / 8,325,966 jobs; 25 mi straight-line
4,214,617 / road 3,194,695 households; 10 mi 1,052,868 / 522,463; gap 92 ZIPs ·
994,404 households at 25 mi and 40 · 560,402 at 10 mi; road-only block groups 0;
per side inside + outside = denominator for households and jobs; every figure object carries `method`
and, for road, `engine`/`profile`/`vintage`/`precomputed` (SR-2) and `truckNetwork: "not-checked"` (SR-3);
every coverage figure carries `numerator`/`denominator`/`outside`/`source`/`vintage` (SR-8); a loaded file
with `roadAvailable: false` returns `right: null` and the gap *"not computed"*; a promise of 35 mi is
refused; the forbidden-word list (*route, routing plan, optimal, optimised, ETA, drive time, travel time,
minutes*) never appears in rendered text, the CSV or the PDF text layer; `check-drift.mjs` prints OK; no
`openfreemap` string in the app; every §3 OID read from the layer, never assumed.

**Live (`test-coverage.mjs`, against the services):** D5–D9 answer 200 with ACAO for
`http://localhost:8160`; counts and OIDs as §4.1 (drift reported, not failed, for counts); D10 D7 and D8
parse, carry `recordEpoch`, and a forced fetch failure keeps the previous features (SR-1); the Geofabrik
`socal-latest` redirect still names a dated file — a newer date than the shipped table prints
*"newer extract available: <date> — rebuild §5.2"* (reported, not failed); D3 and D4 still answer 200 with
the §4.2 `Content-Length` (drift reported).

**Browser (`drive.mjs`, headless Chrome over CDP) — general checks:** first paint shows the stand-in network,
the ZIP shading and the strip from the shipped tables within 3 s; map-controls conformance (§2.5 row)
green; **the divider never overlaps the cluster or its open drawer** (bounding boxes), the credits sit above the divider
line, and at 390 px the credits start collapsed so neither the handle nor the scale bar covers them; Esc order popup →
tool → menu → list filter → selection and popup → drawer → menu → selection (two stacks: a tool and a drawer are
mutually exclusive); a ZIP-list row adopts its ZIP (flash + zoom + popup) and **a second click on the same row releases it** (no selection, no popup, the select layer empty); with a loaded station file the legend shows the road ZIP-status entry only as *"Road side not computed — needs an engine you host"* and the ring-only entry as *not computed*, never the road swatches; the Layers/Basemap drawer and the ZIP list are resizable by
drag and arrow keys; on a fresh load the basemap is `vt-gray` with no explicit pick, light ↔ dark swaps `vt-gray` ↔
`vt-gray-dark`, and an explicit basemap pick survives a theme change; `measure` reverts to identify on close; no request to OpenFreeMap, a geocoder or any router in the
network log; no sideways scroll at 390 px; contrast re-measured ≥ 4.5:1 in both modes; every designed state
of §2.7 reachable and rendered (driven through `window.__app` and CDP: a real station CSV via
`DOM.setFileInputFiles`, the LCS host blocked and then answered empty via `Fetch` interception, and the
"no ring-only ZIP" state forced from a zero gap because the real tables always have one — no test flag ships in
the app); screenshots of first paint, the divider at 30 % / 70 %, the ring-only filter, dark mode and phone width
are **looked at**, and the `vt-gray` vs `osm` choice is confirmed on them (§2.5).

**Sector checks:** both method chips visible at every divider position and in every export; *"not
truck-legal-checked"* on the right chip and `truck_network = not-checked` on every CSV row; the stand-in
badge on the layer, legend, strip, PDF header and in every file name; the footer sentence on screen and on
every PDF page; **load a station CSV and assert zero network requests carry its rows** (request log) and the
right side shows the designed state; the lane-closure chip shows record and fetch time, and the empty state
renders when the feed returns no active closure in view.

**Demo path (the three moments, in the browser):** (1) open `/` → stand-in stations badged, ZIPs shaded,
truck network, method line, divider at 50 %, promise *next-day 25 mi* — screenshot; (2) drag the divider
from 80 % to 20 % → the strip reads the §2 moment-2 figures exactly (4,214,617 · 3,194,695 ·
92 ZIPs · 994,404 households), click the gap → the list filters to ring-only and the map
outlines them; switch to *same-day 10 mi* → 1,052,868 → 522,463, 40 ZIPs — screenshots;
tag three ring-only ZIPs *partner*, *check*, *in-house*; (3) Export ▾ → the three files download with
`stand-in` in their names; the CSV has one row per ZIP plus the totals block and the three tags; the PDF
text contains the title, both chips, the footer and the horizon line. Headless Chrome has no PDF viewer, so
the PDF is saved to `shots/demo-3-sheet.pdf` and opened by hand. ZIP rows spell out *not reached* / *not computed* in the road column (no shorthand).

## 7. Harvest — gaps into `strata/docs/troubleshooting.md`

Proposed entries (they reach the library in the sector merge, not from this recipe): **T1** (a public
routing demo server is not an engine for a shipped or sold matrix — its terms restrict it to reasonable,
non-commercial use at 1 request per second); **T2** (no Docker on a Windows build machine — the Valhalla
Python wheel builds tiles and answers matrices natively); **T3** (snapped road distance can be a fraction
of a mile *shorter* than great-circle at short range — assert with a snapping tolerance, never strictly);
**T6** (a generalised ZCTA polygon set leaves some internal points in no polygon — assign to the nearest and
flag); **T10** (the ACS table-based summary file `GEO_ID` carries a 9-character prefix — slice the county at
11:14, not 12:15; a wrong slice yields zero rows silently). Already harvested in this sector and referenced
here: T4, T5, T7, T9. **Library gaps noted:** the registry `swipe` widget overlays two panes; a
**single-map divider** has no component (reported, §2.9 fallback); `@strata/plugin-routing` offers a public
OSRM provider for runtime directions, which this app must not use (T1) — a precomputed-table pattern has no
library helper.

## 8. Sources

**Data** — after the sector merge, in `.private/data_sources/data_sources_ca.md` (*Recipe-verified external
feeds — California-operated*): Caltrans Truck Network (D8), Caltrans CRS Functional Classification (D9),
Caltrans Lane Closure System D7 and D8 (D10), the Geofabrik Southern California extract (D1); in
`.private/data_sources/data_sources_national.md`: ACS 5-year 2024 table-based summary file B11001 (D3),
LEHD LODES8 WAC (D4), TIGERweb ACS 2024 block groups (D5), TIGERweb 2020 ZCTAs (D6), TIGERweb Incorporated
Places 2020 (D7). The engine (D2) is software, credited in About and the sheet, not a data source.

**Standards and practice (read 2026-11-15, §1.3):** Census ZCTA guidance (2020, revised 2023-08-10); ACS
5-year B11001; LEHD LODES8 data page; 23 CFR §658.19; ODbL 1.0 summary; FHWA functional classification
(named); CARB Advanced Clean Fleets program page (named, out of scope). Engine terms: Valhalla `COPYING`
(MIT); OSRM `LICENSE.TXT` (BSD-2); the OSRM demo-server wiki and the FOSSGIS usage policy (why the public
router is not used).

**Library:** `recipes/README.md` (recipe anatomy) · `recipes/COMPONENT-MANIFEST.md` §3b (map controls) ·
`strata/docs/guide/app-design.md` · `strata/docs/guide/building-apps.md` · `strata/docs/troubleshooting.md` ·
`strata/packages/map-controls` README.
