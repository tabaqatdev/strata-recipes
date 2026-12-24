# Recipe — Fleet & Route Coverage (Transportation)

> **State: RECIPE COMPLETE (§1 2026-11-15 Step 3a · §2–§8 2026-11-15 Step 3b).** Buildable. Market
> US-California · English only · read-only · house vanilla pattern · port 8161. No old recipe exists for
> this pick (nothing to archive). **Self-contained:** builds with `strata/`, `recipes/`, `WebMaps/`,
> `.claude/` and `.private/data_sources/data_sources_*.md` only.

**Template:** `time-player` — one map and a dominant bottom **window bar** (day ticks, two window
handles, play steps day by day); service blocks shade by passes inside the window against the contract's
frequency; a ledger and a floating per-block daily-passes card (§2).

**Published brief** (category "Transportation"): "Where the fleet runs, what it covers and where service is
thin" · Standard: Fleet operations practice.

---

## 1. Study — the business, the decision, the number only this app gives

### 1.0 The one business question

> **For a fleet's own vehicle traces over a chosen window, which service blocks inside the contract area
> had no pass, which fell below the contract's collection frequency, and in which city of the contract
> area service is thinnest — so the route manager can take a thin-service list to dispatch with
> numerator, denominator and method on every line.**

The published line is answered literally for all three of its clauses: *where the fleet runs* is the
fleet's own traces, aggregated; *what it covers* is service blocks passed in the window, against a named
denominator; *where service is thin* is the blocks with no pass or below frequency. **"Route" in the app's
name is the fleet's word for its work, not a computed route — the app sequences nothing, replays nothing
and optimises nothing.** The protagonist is **the window**: the same traces read over 7 days and over
14 days give different thin lists, and the window bar makes that the decision.

### 1.1 The decision it drives, and who makes it

- **Decision:** which blocks go on **next week's dispatch review** as under-served — to be re-checked with
  the driver, re-sequenced in the route optimiser, or answered to the city before it becomes a complaint.
  The app sorts the blocks; the route manager reads the list; dispatch and the optimiser act on it.
- **Who decides:** the **route manager / route optimisation manager** of a residential hauler or a
  route-based distributor, with the operations manager and the area fleet director. The **user** is the
  route manager or a fleet GIS analyst who is asked, the Monday after a set of city routes changed hands:
  *"which blocks did our trucks actually pass last week, and where are we thin against the contract?"*
- **Cadence:** weekly (the contract's own rhythm — §1.3), plus the weeks after an acquisition, a route
  re-draw or a fleet change.
- **Buyer evidence:** private California route changes are on the public record in 2025–2026 (an
  acquisition of a hauler serving five LA County cities, municipal-contract fleet electrification, depot
  moves); named only in the internal brief.

### 1.2 How the market does this today — benchmarks read 2026-11-15

Each page was opened and read on that date. Pages that refused: Motive's help-centre articles on
historical activity (403 ×2) — not described here; the California statute site (403) — the act was read
from the California Privacy Protection Agency's own published copy instead.

| Product / practice | What it does (as read) | Unit of coverage | Against a denominator or the contract frequency? | Source (page date) |
|---|---|---|---|---|
| **Samsara — Coverage Map** (public-works tools) | "a real-time view of streets traversed by fleet vehicles over a specified time"; shows which roads "have recently been serviced and which have not"; reports on **Trip History, PTO** and material-spreader data; *Live Share* publishes "a publicly accessible URL to view the Coverage Map" with "date range, tag … PTO, trip history, expiration date" | **Streets traversed** | No — no count, percentage, frequency or service-point master on the page | samsara.com/blog/new-tools-for-public-works-fleets (7 Mar 2022) |
| **Geotab — waste & recycling fleet** | "Measure how far along operators are"; "timestamped data from each pickup location" through integrated waste tools; "Integrate service verification tools to confirm individual stops"; residents shown "where your trucks have been so far"; dashcam add-on to "capture proof of scheduled pickups" | **Stops** (via a partner tool), route progress | No rate or denominator on the page | geotab.com/industries/waste-recycling-fleet (undated) |
| **Geotab — service-exceptions article** | exceptions are "timestamped and tied to the exact location it occurred at"; drivers "conduct hundreds of stops per day"; waste routing has "the need to service both sides of each residential street" | Exceptions at stops | No — "hundreds of stops" is a volume, not a denominator | geotab.com/blog/reducing-solid-waste-collection-costs-service-exceptions (15 Jun 2026) |
| **Routeware — solid-waste software** | "Live dispatch dashboard shows every vehicle, every route, and every exception"; "Automatic service confirmation … a timestamped record at every address"; geofence confirmation registers a stop when a vehicle passes through a zone; claims "the majority of reported missed pickups are not missed pickups" (no data named) | **Addresses** (service confirmation) | No coverage map, no denominator on the page | routeware.com/blog/solid-waste-management-software (20 Jul 2026) |
| **A California city's residential franchise agreement** (Orange County city, amended and restated, executed 2022) — *the contract the hauler is held to* | §5.2.B: customers "will have not less than one (1) established Collection day each week"; the hauler gives the city "route maps identifying … the type of route … and the service day"; Exhibit service levels: "One (1) time per week"; §4.7.B.1: the hauler "shall not question or contest the Customer's claim that the Collection was missed … even in cases where the route driver recorded the Container(s) … as already 'Collected'"; missed collections fixed same or next working day; §11.6 liquidated damages "$100.00 per occurrence" for failure to collect and for failure to correct a miss in time | **Premises**, by **service day** | **Yes — the frequency is the contract** (weekly); misses are counted per occurrence by complaint, not by trace | a city's published franchise agreement PDF (executed 28 Jun 2022; 275 pages, text extracted and read) |

**What the benchmarks teach the design.**

1. **Telematics shows where trucks went; nobody states it against the service-point master.** Samsara's
   Coverage Map shades streets traversed in a time range; Geotab and Routeware confirm stops or addresses
   through integrated tools. **No page read gives "N of M service units had no pass in the window" with a
   named denominator, or reads passes against the contract's weekly frequency.** That is this app's
   product. The traces stay the telematics vendor's record (SR-5); this app reads an export of them.
2. **The contract speaks in weeks and service days.** The franchise text sets "not less than one
   established Collection day each week" and a service day per route. So the frequency selector speaks
   the contract's language — **weekly (default) or n per week**, a config — and "below frequency" is read
   as **a gap longer than the contract allows** inside the window (with weekly: some 7-day stretch of the
   window with no pass), not as a raw pass count. The exact rule is fixed in §2.3.
3. **A pass is not a collection — the contract says so.** The agreement forbids the hauler to contest a
   missed-collection complaint even where the driver recorded the cart as collected. A GPS pass is weaker
   evidence still. So the app's word is **"passed"**, never *served*, *collected* or *verified*; the
   horizon line says a pass is a vehicle near the block, not proof of service; and the thin list is a
   list to **check**, never a finding against a driver.
4. **Coverage maps go public; this one stays inside.** Samsara's Live Share publishes a URL. Here the
   traces locate employees (§1.3), so the app publishes nothing: the trace file stays on the machine, and
   exports carry **block aggregates only**.
5. **Route optimisers own the next step.** The thin list is shaped for the optimiser and dispatch (block
   id, housing units, passes, longest gap, method) — the app hands off; it never re-sequences.

### 1.3 The standards and rules it answers — read 2026-11-15

The published standard is "Fleet operations practice" — a practice, not a document. What the app binds,
with what was read:

| Rule / practice | What it says (as read) | Design consequence |
|---|---|---|
| **The residential franchise agreement** (California city practice; one executed agreement read — §1.2) | weekly service on an established day; route maps by service day; misses counted per complaint, priced per occurrence; a driver's "Collected" record does not defeat a complaint | Frequency = **weekly** default, n-per-week config; "below frequency" = a gap longer than 7 ⁄ n days inside the window; the thin list says *check*, never *missed*; the app never claims a collection |
| **Census 2020 tabulation blocks** (census.gov geography glossary, read) | blocks are "statistical areas bounded by visible features, such as streets, roads, streams, and railroad tracks, and by nonvisible boundaries"; they "cover the entire territory" | The **service block** = a 2020 block with **housing units > 0** (HU100), labelled "Census 2020 block"; because blocks are bounded by streets, **a truck on a bounding street passes the blocks on both sides** — the pass rule credits every block whose edge the trace runs along (§2.3), and the horizon says side-of-street is not modelled. Blocks with 0 housing units are context, not denominator (2,989 of 3,666 blocks inside the five cities have housing units, probed 2026-11-15) |
| **California Consumer Privacy Act as amended by the CPRA** — Civ. Code §1798.140 (CPPA's published act, "effective 7/15/2024 – AB 3286 update", read) | "Consumer" means "a natural person who is a California resident … however identified"; "Precise geolocation" means data "derived from a device" used "to locate a consumer within … a circle with a radius of 1,850 feet"; "Sensitive personal information" includes "(C) A consumer's precise geolocation". The employee exemption lapsed 1 Jan 2023 (secondary sources, consistent; not re-read in the act) | A trace is a **driver's precise geolocation** — sensitive personal information of an employee. SR-4 binds hardest: the trace file loads locally (`FileDataSource`), **zero** requests carry a ping; exports carry block aggregates only, **never vehicle ids or pings** (unless the user exports their own loaded file, which the app does not offer in v1); no driver name field is read or shown; the screen says *"your file stays on this machine"* |
| **FHWA functional classification** (FHWA highway functional classification guidance §3, read) | seven classes, Interstate … Local; local roads "are not intended for use in long distance travel, except at the origin or destination end of the trip"; "Locally classified roads account for the largest percentage of all roadways in terms of mileage" | Synthetic demo traces run on **real Caltrans CRS segments**, mostly class 7 (local) — residential collection is local-road work; the class is context in the legend, no figure depends on it |
| **Caltrans truck network** (named, read in the category's harvest) | the STAA / California Legal network as a dated register | Each figure carries `truckNetwork: not-checked`; the About says collection trucks on residential streets are local access and the app **judges no legality** |
| **FMCSA HOS / ELD** | named only | **Not it.** About: this app is not an ELD or hours-of-service record |
| **GTFS-Realtime** | named only, for the optional stand-in lane | Only if a public fleet's recorded positions are used as a labelled stand-in (§1.4); not the headline |

**Sector rules as they bind here:** SR-1 only for the optional live context lanes (lane closures, CHP
incidents: record + fetch time, cadence, last-good, empty state) — **the window states its own dates in
Pacific time** ("traces 2026-mm-dd → mm-dd"); SR-2 passes are counted, no distance is claimed, no
"route / optimised / ETA"; SR-3 `truckNetwork: not-checked` on every trace-derived figure; **SR-4 binds
hardest** (above); SR-5 footer *"Coverage picture — your telematics, ELD and dispatch are the record"*,
exports "draft for dispatch"; SR-6 days in Pacific time (UTC in exports), passes per block per day; SR-7
the rows above; **SR-8 binds** — "N of M service blocks (Census 2020, with housing units) had no pass in
the window", housing units in those blocks as the second figure, SYNTHETIC-DEMO badge on every
trace-derived figure.

### 1.4 Honest scope

- **Not of record.** A coverage picture for the dispatch review — **not a telematics platform, not an
  ELD or hours-of-service record, not dispatch, not a route optimiser, not a live tracker, not a
  service-verification system, not a territory editor.** Screen words: *passed / no pass / below
  frequency / check*; never *served, collected, missed, verified, route, optimal*.
- **Read-only (the write rule).** Public registers plus the fleet's own trace export, service-point file
  and contract area, all loaded locally. The window, the frequency and any block tags are **local — not
  shared**, exported as a thin-service list (PDF + CSV + GeoJSON of blocks) titled *"draft for
  dispatch"*. Writing the block layer to the customer's own authenticated ArcGIS is documented as
  optional, never required. **No shared write is needed — the pick survives the write rule.**
- **Retrospective only.** The window is a finished stretch of days. No live position, no follow card, no
  nearest unit, no vehicle moving along a path.
- **The demo traces are SYNTHETIC-DEMO** — no open commercial telematics exists. They meet the four
  conditions: **seeded** (fixed seed, reproducible); **placed only on published geometry** — every point
  lies on a real Caltrans CRS road segment inside the five real city boundaries, assigned to a weekly
  service day per area so the pattern looks like route work; **filtered** so a point cannot fall off a
  segment or outside the contract area; **labelled** on the layer, legend, ledger, every derived figure
  and every export filename. The generation rule (seed, vehicles, ping interval, the share of segments a
  day's route leaves untouched) is written in §2.3 and the build script; nothing on screen is a claim
  about any real fleet. **Measured figures never mix with it:** blocks, housing units and city limits
  keep their own source chips. A public transit fleet's GTFS-Realtime positions, recorded over a week,
  stay an **optional** stand-in lane (four keyless feeds alive, but 0–24 vehicles at the hours sampled;
  not bound in v1 — §3) — a bus against blocks reads as a transit app to a hauler, so
  it never becomes the headline.
- **What the record cannot show — one horizon line under the ledger:** a pass is a vehicle near the
  block, not a collection; side of street is not modelled (a pass on a bounding street credits both
  blocks); pings farther apart than the gap limit are not joined (counted, named); carts not set out,
  blocked access, and on-call or commercial service are invisible; vehicles not in the file are absent.
- **Unit:** service block × day (Pacific). **Denominator:** Census 2020 blocks with housing units inside
  the contract area — 2,989 in the five demo cities (Carson 595 · Gardena 475 · Glendale 1,306 ·
  Hawaiian Gardens 89 · Lynwood 524), housing units summed per city as the second figure.
- **Market: US-California, five LA County cities** (Carson, Gardena, Glendale, Hawaiian Gardens,
  Lynwood) — where the data is verifiable, not necessarily where the buyer is.
- **English only.** The category's published roster carries an Arabic name; a second-language audience is
  an **out-of-scope finding**, not a feature.

### 1.5 The new number — the demo story's "aha"

> **"Last 7 days: 74 of 2,989 service blocks (Census 2020, with housing units) had no pass — 4,086 of
> 149,938 housing units; 73 of them in Glendale. Widen to 14 days → 5 with no pass, 69 below weekly
> (4,062 housing units)."** — with the SYNTHETIC-DEMO badge on every trace figure, the window dates in
> Pacific time, `truckNetwork: not-checked`, and a per-city split in the ledger.

What makes it this app's number: **the denominator and the window.** A coverage map shows streets
traversed; this app says **how many of the contract's service blocks were not passed, out of how many,
and how the answer moves when the window moves** — the figure no coverage map, stop-confirmation tool or
route optimiser prints. The denominator (2,989 blocks; housing units per city) is **measured**. The pass
counts come from the seeded traces (§4.3) — they are **demonstration figures by
construction**, and the screen says so; the product being shown is the method, which runs unchanged on a
fleet's own export.

Under a weekly frequency a 7-day window **cannot** show "below weekly": one pass anywhere in seven days
leaves no 7-day stretch without one, so the figure is 0 by construction and the ledger says so (§2.3 rule 6).
Widening the window turns "no pass" into "passed the week before, then seven days with none".

## 1.1 Sibling collisions — what each neighbour owns, and what that forbids here

A **financial-services cash-routing app** uses the same window-bar template for **planned service runs
over a calendar week** — each run drawn as numbered stops with straight-line connectors, costed by run,
for a contract-cost question (its §1, read 2026-11-15). Here **no run is drawn, no stop is numbered or
sequenced, nothing is costed and nothing is planned**: the input is where vehicles actually went, reduced
to block × day before anything is drawn, and the bar selects a window of finished days.

An **emergency-management unit tracker** owns **live positions**, a follow card and nearest-available
unit. This app reads a **finished window**; it has no live position, no follow mode and no nearest-unit.

A **marketing territory-design app** owns reassigning ZIPs between reps and balancing a territory. This
app **reads** the contract area as loaded and never edits, balances or moves any part of it.

A **telecom coverage viewer** owns radio coverage of a tower network. "Coverage" here is a fleet's passes
over service blocks — a different object, and no signal model.

In this category, the **station coverage app** owns stations, delivery promises in miles and a method
divider comparing straight-line with road reach, by ZIP. This app **has no station, no reach band, no
distance-to-station figure and no divider**; that app loads no trace and has no time axis. The **airport
app** owns a vertical height axis around an airport; nothing here touches aviation, and airside ground
fleets are not a lane in either app.

---

**Verdict (Step 3a):** the pick holds; nothing invalidates it. The reading **reshapes five design details**
for §2–§8: (1) **frequency is the contract's — weekly by default — and "below frequency" means a gap
longer than 7 ⁄ n days inside the window**, not a pass count; (2) the vocabulary is **"passed"**, never
served / collected / missed — the contract itself refuses a driver's record as proof, so the thin list
is a list *to check*; (3) **the pass rule credits every block whose edge the trace runs along** (blocks
are street-bounded; side of street not modelled — named on screen); (4) the ledger's split is **per city
of the contract area**, not "acquired vs existing" (in the demo all five cities are the acquired set; an
"acquired" tag stays a customer config); (5) a trace is **an employee's precise geolocation** under
Civ. Code §1798.140 — exports carry block aggregates only, never vehicle ids or pings, and no driver field
is read.

---

## 2. UI design spec

`Template: time-player` — one map and a **dominant bottom window bar** (day ticks, two window handles, play
steps the window day by day) with a **ledger** under it and a **floating per-block card**. Family: **time**.
Light "dispatch review" theme by default (the screen is the Monday list); dark is offered and the basemap
follows it.

**The signature loop.** Drag the window (or press ▸ to step it day by day) → the service blocks re-shade by
their passes inside the window against the contract's frequency (*weekly* — config) → the **ledger** reads
*"No pass: N of 2,989 service blocks (Census 2020, with housing units) · H of 149,938 housing units ·
below weekly: K"*, split per city of the contract area → click a block → the **block card** shows its
day-by-day passes and its longest stretch without one → the **thin list** (no pass first, then below
frequency, by housing units, *"1–50 of N · +M more"*) → **Export ▾** writes the thin-service list, *draft
for dispatch*.

**The three demo moments this must make possible** (measured on the SYNTHETIC-DEMO traces, §4.3):

1. *Orient* — the map opens on the five-city contract area (Carson · Gardena · Glendale · Hawaiian Gardens ·
   Lynwood), the 2,989 service blocks shaded, the contract area outlined per city, the window bar at **last
   7 days (Mon 2026-11-09 → Sun 2026-11-15, Pacific)**, frequency **weekly**, and the **SYNTHETIC-DEMO**
   badge on the traces chip, the ledger and the legend before any number is read.
2. *The number* — the ledger reads **"No pass in 7 days: 74 of 2,989 service blocks (Census 2020, with
   housing units) — 4,086 of 149,938 housing units · below weekly: 0 (a 7-day window cannot show a 7-day
   gap) · Glendale 73 · Gardena 1 · Carson 0 · Hawaiian Gardens 0 · Lynwood 0"**. Click the top thin-list
   row (Glendale block `060373009022000`, 263 housing units) → the card shows one pass, **Thu 11-05**, and
   none since. Drag the left handle to **Mon 11-02** (14 days) → **"No pass: 5 of 2,989 — 24 housing
   units · below weekly: 69 — 4,062 housing units"**: the same Glendale blocks move from *no pass* to
   *below weekly* — passed the week before, then seven days with none.
3. *The export* — "Thin-service list — draft for dispatch" (PDF + CSV + GeoJSON of blocks), every row with
   block, city, housing units, passes in the window, days with a pass, longest gap, frequency, status,
   window dates and method; `SYNTHETIC-DEMO` in every file name; no vehicle id and no ping anywhere.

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

**Seeded state — the four conditions.** The demo traces are **seeded** (seed `20261115`,
reproducible byte for byte — §4.2); **placed only on published geometry** (every ping lies on a Caltrans
CRS road segment, and a ping more than 15 m outside the five Census 2020 city boundaries is dropped);
**filtered** (functional classes 3–7 only — no freeway or expressway, F1–F2); **labelled** *SYNTHETIC-DEMO*
on the traces chip, the legend, the ledger, the block card, the thin list and in every export file name and
header. **Never mixed into a measured figure:** the denominator (2,989 blocks, 149,938 housing units) and
the city limits keep their own Census chips; only pass counts carry the badge.

**This app's sector rules, as rules (each with its on-screen and export form):**

| Rule | On screen | In every export |
|---|---|---|
| **The operator's data stays inside** (binds hardest — a trace is an employee's precise geolocation, Civ. Code §1798.140) | Persistent line *"Your trace file stays on this machine — nothing you load is sent anywhere."* A loaded trace CSV is parsed and aggregated **in the browser** to block × day before anything is drawn; **no ping, trace line or vehicle id is ever drawn or listed**; no driver field is read (a column named like `driver*` is ignored and the load notice says so). The demo carries *SYNTHETIC-DEMO* everywhere it appears | **Block aggregates only** — no `vehicle_id`, no ping, no time of day; `SYNTHETIC-DEMO` in the file name and header while the demo traces are loaded; `trace_source = SYNTHETIC-DEMO \| loaded file` per row |
| **Distance is named — we compute no route** | No distance figure exists in v1; a pass is *"a vehicle within 15 m of the block"* (method chip *"pass = a ping or a joined straight connector within 15 m of the block · pings joined when ≤ 60 s and ≤ 150 m apart"*). The words *route optimisation, routing plan, optimal, optimised, ETA, drive time, served, collected, missed, verified* never appear in rendered text (offline suite); the published app name is the only use of "Route", and the About says it is the fleet's word for its work, not a computed route | `method` column carries the same sentence; no distance column |
| **The truck network is named** | Chip *"truckNetwork: not-checked — collection trucks on residential streets are local access; this app judges no legality"* | `truck_network = not-checked` on every row |
| **Not of record** | Footer, always visible: *"Coverage picture — your telematics, ELD and dispatch are the record."* About: not an ELD or hours-of-service record, not a service-verification system, not a complaint record | Title *"Thin-service list — draft for dispatch"*; footer sentence on every PDF page; `not_of_record` column |
| **Units** | Days are **Pacific calendar days** (window label *"2026-11-09 → 11-15 (Pacific)"*); passes per block per day; housing units as a count with its word | `window_start`, `window_end` as Pacific dates **and** `window_start_utc`, `window_end_utc`; counts named `housing_units`, `passes_in_window`, `days_with_pass`, `longest_gap_days` |
| **Standards spoken** | About names: Census 2020 tabulation blocks + HU100 (the denominator), Census 2020 incorporated places (the contract area), FHWA functional classification (the demo roads), the residential franchise practice (weekly service on an established day — the frequency), Civ. Code §1798.140 (why traces stay inside), Caltrans truck network (named — not checked), FMCSA HOS/ELD (named — not it) | A "Standards named" block on the sheet |
| **Coverage names its denominator** (binds) | Every figure is *numerator · of denominator · outside*: *"No pass: 74 of 2,989 service blocks · 2,915 passed"* and *"4,086 of 149,938 housing units"*; the five city rows sum to the total (asserted); never a bare % | Totals block `denominator_blocks, denominator_housing_units, no_pass_blocks, no_pass_housing_units, below_blocks, below_housing_units, met_blocks` + `blocks_source = Census 2020 (HU100 > 0)` |
| **Freshness (context only)** | The optional Caltrans lane-closure layer (District 7, off by default) shows *"Caltrans LCS · record hh:mm · fetched hh:mm · ~5 min"*; a failed refresh keeps the last good copy and the chip reads *"last good copy, fetched hh:mm"*; empty is *"No active closures in the contract area as of hh:mm"*. The trace window states its own dates: *"traces 2026-11-02 → 11-15 (Pacific) · loaded hh:mm"*. No coverage figure depends on the closures | Record time, fetch time and cadence in the sources block when the layer was on |

**Sibling devices this design must not use (prose).** A financial-services cash-routing app owns planned
service runs drawn as numbered stops with straight connectors over a calendar week, costed by run — here
no run, stop number, sequence or cost exists, and **no vehicle path is drawn at all**; the input is reduced
to block × day before anything renders. An emergency-management unit tracker owns live positions, a follow
card and nearest-available unit — this app reads a finished window; the play button steps a window, never a
vehicle. A marketing territory app owns reassigning areas between reps — the contract area is read as
loaded and never edited. A telecom coverage viewer owns radio coverage — "coverage" here is passes over
blocks, no signal model. In this category the station-coverage app owns stations, delivery promises in
miles and a method divider; the airport app owns a vertical height ladder — neither appears here.

### 2.1 The skeleton

**Desktop (≥ 1280 px).** One map, full-bleed between the header (with its chip line) and the window bar.
The window bar, the ledger and the thin list dock **below** the map frame, never over it, so the cluster,
the scale bar and the attribution are never covered. The block card floats **top-left** inside the map
(never over the cluster's column) and closes with ✕ or Esc.

```
┌ HEADER: Fleet & Route Coverage · contract area: five LA County cities ▾ · frequency: weekly ▾ · [Load ▾] · [Export ▾] · ◐ ──────────────────────┐
│ CHIPS: ⚑ SYNTHETIC-DEMO traces 2026-11-02 → 11-15 (Pacific) · blocks Census 2020 (housing units > 0) · pass = within 15 m · truckNetwork:        │
│        not-checked · Your trace file stays on this machine · local — not shared                                                                 │
├ MAP ──────────────────────────────────────────────────────────────────────────────────────────────────────────── ┌ cluster ──────────┐ ┤
│ ┌ BLOCK CARD (floating, top-left) ──────────┐                                                                    │ + − ⌂ │ ☰ ▦ ◧ ⛶ │ │
│ │ Block 0603730…2000 · Glendale · NNN hu     │   service blocks shaded by status in the window:                   └───────────────────┘ │
│ │ status: no pass in the window              │   no pass · below weekly · passed (frequency met)                                        │
│ │ ▁▁▁█▁▁▁│▁▁▁▁▁▁▁  passes per day (Pacific)  │   0-hu blocks: context outline only                                                      │
│ │ longest stretch without a pass: NN days    │   contract area outlined per city, city labels                                           │
│ │ ⚑ SYNTHETIC-DEMO · method ▸ · ✕            │                                                       ┌ LEGEND (source · vintage) ┐          │
│ └────────────────────────────────────────────┘                                                       └───────────────────────────┘          │
│ scale (mi) ▭                                                                                                       © attribution            │
├══ WINDOW BAR ═══════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════┤
│ ▸ │ Mo 02 │ Tu 03 │ We 04 │ Th 05 │ Fr 06 │ Sa 07 │ Su 08 ║ Mo 09 │ Tu 10 │ We 11 │ Th 12 │ Fr 13 │ Sa 14 │ Su 15 ║  [last 7 · last 14]         │
│   │ ▂▂▂▂▂ │ ▂▂▂▂▂ │ … blocks passed per day (bars) …                       ◀━━━━━━━━━ window ━━━━━━━━━▶   yyyy-mm-dd → mm-dd (Pacific)    │
├ LEDGER ──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┤
│ No pass: NN of N,NNN service blocks · N,NNN of NNN,NNN housing units │ below weekly: N (N hu) [needs ≥ 8 days] │ passed: N,NNN          ⚑ DEMO │
│ per city:  Carson n/NNN · Gardena n/NNN · Glendale n/N,NNN · Hawaiian Gardens n/NN · Lynwood n/NNN   (click a city to filter)                   │
│ WHAT THE RECORD CAN'T SHOW: a pass is a vehicle near the block, not a collection · side of street not modelled · pings > 60 s or 150 m apart    │
│        are not joined (N gaps) · carts not set out, blocked access, on-call and commercial service are invisible · vehicles not in the file     │
├ THIN LIST (resizable, collapsed) ── status: no pass + below ▾ · city ▾ · find block [_____] · 1–50 of NN · "+N more" ──────────────────────────────┤
│ block (Census 2020) │ city │ housing units │ passes │ days with a pass │ longest gap (days) │ status │ tag (local — not shared)                     │
├──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┤
│ FOOTER: Coverage picture — your telematics, ELD and dispatch are the record · local — not shared                                                │
└──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┘
```
*(Numbers in the skeleton are placeholders, never quoted.)*

**Phone (≤ 640 px).** The header wraps (contract area ▾, frequency ▾, Load and Export stay); the chip line
collapses to *"⚑ SYNTHETIC-DEMO ▸"* (tap for the full text); the map takes 50 vh; the window bar stays docked
under the map with day ticks compressed to initials and handles ≥ 44 px; the ledger shows the headline row
only, with per city / horizon / thin list in a bottom sheet with three tabs ("Thin list", "Cities",
"Can't show"); the block card becomes a sheet over the bottom half; the cluster stays top-right inside the
map. No sideways page scroll.

### 2.2 The `AppLayout` sketch (for the record — the build ships the house vanilla pattern, §5)

The registry has no day-window bar over a map; `date-filter` (range mode) drives a layer's time field, which
this app does not have (passes are computed per block, not stored on a feature). So the window bar is an
app-local block (§2.9) and the sketch names it as a placeholder with the registry fallback.

```jsonc
{
  "version": "1",
  "theme": { "$ref": "§2.4 ThemeSpec" },
  "pages": [{
    "id": "coverage", "type": "fixed",
    "header": { "kind": "flow-row", "children": [
      { "kind": "widget", "widget": { "id": "title", "type": "text", "props": { "as": "h1", "content": "Fleet & Route Coverage" } } },
      { "kind": "widget", "widget": { "id": "area", "type": "filter", "props": { "label": "Contract area", "options": ["Five LA County cities (demo)", "Load area file"] } } },
      { "kind": "widget", "widget": { "id": "frequency", "type": "filter", "props": { "label": "Frequency", "options": ["weekly", "2 per week"] } } },
      { "kind": "widget", "widget": { "id": "load", "type": "upload", "props": { "mapping": { "id": "vehicle_id", "lat": "lat", "lon": "lon" } } } },
      { "kind": "widget", "widget": { "id": "export", "type": "button", "props": { "label": "Export ▾", "variant": "primary" } } },
      { "kind": "widget", "widget": { "id": "theme", "type": "theme-switch", "props": { "initial": "light" } } } ] },
    "root": { "kind": "column", "mode": "fixed", "style": { "height": "100%" }, "children": [
      { "kind": "widget", "widget": { "id": "chips", "type": "text", "props": { "as": "p", "content": "⚑ SYNTHETIC-DEMO traces … · blocks Census 2020 … · pass = within 15 m …" } } },
      { "kind": "section", "mode": "fixed", "style": { "flex": "1" }, "children": [
        { "kind": "widget", "widget": { "id": "map", "type": "map", "props": {
            "config": { "$ref": "layers.json" }, "mapControls": { "$ref": "§2.5" } } } },
        { "kind": "card", "title": "Block", "children": [
            { "kind": "widget", "widget": { "id": "card-series", "type": "sparkline", "props": { "data": [] } } } ] },
        { "kind": "widget", "widget": { "id": "legend", "type": "legend", "props": { "title": "Source · vintage" } } } ] },
      { "kind": "widget", "widget": { "id": "window", "type": "placeholder",
          "props": { "label": "window-bar (§2.9 — fallback: date-filter range mode over a per-day block table)" } } },
      { "kind": "card", "children": [
        { "kind": "widget", "widget": { "id": "k-nopass", "type": "kpi", "props": { "label": "No pass in the window — blocks / housing units" } } },
        { "kind": "widget", "widget": { "id": "k-below",  "type": "kpi", "props": { "label": "Below frequency" } } },
        { "kind": "widget", "widget": { "id": "k-cities", "type": "stacked-bar", "props": { "title": "Per city", "horizontal": true } } } ] },
      { "kind": "widget", "widget": { "id": "horizon", "type": "text", "props": { "as": "p", "content": "What the record can't show: …" } } },
      { "kind": "panel", "dock": "bottom", "height": 260, "minHeight": 44, "maxHeight": 520, "title": "Thin list", "children": [
        { "kind": "widget", "widget": { "id": "thin", "type": "table", "props": {
            "columns": ["block_id", "city", "housing_units", "passes_in_window", "days_with_pass", "longest_gap_days", "status", "tag"],
            "pageSize": 50 } } } ] },
      { "kind": "widget", "widget": { "id": "footer", "type": "text", "props": { "as": "p", "content": "Coverage picture — your telematics, ELD and dispatch are the record · local — not shared" } } } ] }
  }],
  "connections": [ "§2.6 — the table is the contract" ]
}
```

### 2.3 What a pass is — the computation rules

Everything a figure depends on is computed **in the browser** from the trace file and the shipped block
table; for the demo, the same computation is also run at build and shipped as `data/block-days.json` so
first paint needs no parsing — the offline suite asserts the browser's aggregation of the demo CSV equals
that file **exactly** (§6).

1. **The service block (the denominator).** Each **Census 2020 tabulation block** whose polygon lies
   inside one of the five Census 2020 incorporated places (spatial relation *contains*) and whose
   **`HU100` > 0**: Carson 595 · Gardena 475 · Glendale 1,306 · Hawaiian Gardens 89 · Lynwood 524 =
   **2,989 blocks, 149,938 housing units** (§4.2). The 677 blocks with no housing units draw as context
   outlines and are never counted.
2. **The plane.** Coordinates are projected to a **local equirectangular plane**: `x = R·λ·cos 34°`,
   `y = R·φ` (radians, `R = 6,371,008.8 m`) — one formula Python and the browser compute identically;
   across 33.79°–34.27° its scale error is under 0.5 %, far inside the 15 m rule. (The same rule in
   UTM 11N gives a byte-identical block table — §4.3.)
3. **Joining pings.** Pings are grouped by `vehicle_id` and sorted by time. Two consecutive pings of one
   vehicle on the same Pacific day are joined by a straight connector when they are **≤ 60 s and
   ≤ 150 m apart**; otherwise they stay unjoined and the pair counts as an **unjoined gap** (shown in the
   horizon line). Both limits are config (`passRule.joinMaxS`, `passRule.joinMaxM`) — a fleet with 30-s
   pings at street speed needs a larger metre limit, and the chip shows the values in force.
4. **Crediting a block.** Each joined connector is sampled every **5 m**; every ping and every sample
   **credits every service block whose polygon lies within 15 m of it** (inside the block, or within 15 m
   of its edge) on that ping's **Pacific calendar day**. Blocks are bounded by streets, so a vehicle on a
   bounding street credits the blocks on **both** sides, and at a corner every block touching it — **side
   of street is not modelled**, and the horizon line says so. The 15 m tolerance comes from the data:
   Caltrans road lines lie on Census block edges at a median of 1.1 m, with 83.9 % of road points within
   15 m of an edge (the rest are roads *inside* blocks, which credit by containment — §4.2).
5. **The Pacific day.** A ping's day is its calendar date in `America/Los_Angeles` (via `Intl`, never a
   fixed offset — a window may cross a DST change; the demo window is all PST, DST having ended
   2026-11-01).
6. **Status in a window** `[a, b]` (whole Pacific days) with frequency **n per week** (`weekly` = 1):
   - **no pass** — no day in the window credits the block;
   - **below frequency** — passed, but the window holds a run of **⌈7 ⁄ n⌉ or more consecutive days**
     with no pass (the run may touch either end of the window);
   - **passed** (frequency met) — otherwise.

   A window shorter than ⌈7 ⁄ n⌉ + 1 days **cannot** show *below frequency* for a passed block; the ledger
   then reads *"below weekly: 0 — needs a window of at least 8 days"* rather than a bare zero.
7. **The figures.** No pass and below are counted in blocks **and** in housing units (`HU100`), per city
   and in total; `no pass + below + passed = 2,989` and the housing-unit sums close to 149,938
   (asserted). The thin list is every *no pass* then every *below* block, by housing units, descending.
8. **A loaded trace file** (CSV `vehicle_id,time,lat,lon`; `time` ISO 8601 with `Z` or an offset) replaces
   the demo traces: rules 3–7 run in a Web Worker in the browser; the window bar's day range becomes the
   file's first to last Pacific day; pings outside the contract area are counted (*"N pings outside the
   contract area — not used"*) and ignored. *Outside* means a ping that credits no service block and lies in no contract-area polygon
   (a ping within 15 m of a block outside the city line still credits it, exactly as `tools/passes.py` does); the
   demo traces carry **74** such pings. A CSV cell left empty is *missing*, never 0 — `Number("")` is 0. **A loaded service-point file** (CSV `id,lat,lon`, the
   customer's premises) is assigned to the containing block and adds a third ledger figure — *"your
   service points in no-pass blocks: P of Q"* — computed locally, never exported as points. **A loaded
   contract area** (GeoJSON polygons) must fall inside the shipped block table; otherwise the designed state
   *"blocks for this area are not in the shipped table — rebuild §5.2 for your area"* (the rebuild reads the
   Census TIGER/Line block file in bulk, so the customer's polygon is never sent to a service). An
   area is accepted when every vertex lies inside the five shipped cities (50 m tolerance); its denominator is
   the service blocks whose Census internal point (`INTPTLAT/INTPTLON`) lies inside it, so the figures restate
   against that subset while passes are still credited on the full table. A service point is assigned to the
   block that contains it (tolerance 0); a point in no service block is counted, never snapped. The worker
   (`passes.worker.mjs`) receives the file's text by `postMessage`; its only request is the shipped block table.

**The demo trace generation rule** (build only, `tools/build-demo-traces.py`, seed `20261115`; written here
so nothing on screen is a claim about a real fleet): service segments = Caltrans CRS parts with functional
class **3–7** whose midpoint lies in one of the five cities (**13,062** parts from 5,425 features — the
layer stores multi-part lines); **1.5 %** of them (196) are never driven; per city, k-means (k = 5, seeded)
on part midpoints makes five areas, ordered west → east as **Mon → Fri** service days; Glendale runs **two**
vehicles a day, the other cities one; on each weekday **2026-11-02 → 11-13** every area part is driven
except a **4 %** daily skip (992 over the fortnight); **one event: on Thu 2026-11-12 Glendale's second
vehicle does not run** (577 parts not driven that day); a vehicle chains parts by the nearest part end,
pings every **10 s at 4.5 m/s** along a part, moves between parts at 9 m/s with no ping, and starts at
06:30 PST plus 0–20 min; pings more than 15 m outside the five cities are dropped (108). Output:
**80,066 pings, 6 vehicles**, 4,403,655 bytes (§4.2). Weekends carry no service.

### 2.4 Theme — `ThemeSpec` and measured contrast

**Character.** A dispatch review sheet: white paper, slate ink, a deep blue accent for the window; the three
statuses each own a colour — brick red *no pass*, amber *below frequency*, green *passed* — and violet is
reserved for the *SYNTHETIC-DEMO* badge so it never reads as a status. Tabular numerals in the ledger and
the list.

```jsonc
"theme": {
  "mode": "light",
  "colors": { "primary": "#1f4e8c", "secondary": "#55606a", "success": "#0b6e4f", "info": "#1f4e8c",
              "warning": "#8a5a00", "danger": "#b42318", "light": "#f4f5f2", "dark": "#111315" },
  "fonts": { "scale": "default" },
  "variables": { "--strata-radius-md": "4px", "--strata-motion-base": "180ms" },
  "basemap": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" }
}
```

House tokens (`:root` / `[data-theme=dark]`). Every state is **text plus colour** ("no pass", "below
weekly", "passed"). **Measured** 2026-11-15 (WCAG 2.x relative luminance):

| Token | Role | Light | on panel `#ffffff` | on bg `#f4f5f2` | Dark | on panel `#1a1d1f` | on bg `#111315` |
|---|---|---|---|---|---|---|---|
| `--fg` | text | `#1b1f22` | 16.59 | 15.16 | `#eef0ec` | 14.77 | 16.24 |
| `--muted` | secondary, vintages, "local — not shared" | `#55606a` | 6.43 | 5.87 | `#a9b3bb` | 7.95 | 8.74 |
| `--accent` | window handles, Export, play | `#1f4e8c` | 8.31 | 7.59 | `#8ab4f8` | 8.04 | 8.84 |
| `--nopass` | "no pass" | `#b42318` | 6.57 | 6.01 | `#ff8a70` | 7.36 | 8.09 |
| `--below` | "below weekly" | `#8a5a00` | 5.93 | 5.42 | `#f0b94a` | 9.47 | 10.41 |
| `--passed` | "passed" | `#0b6e4f` | 6.25 | 5.72 | `#6fd6a8` | 9.57 | 10.52 |
| `--synthetic` | SYNTHETIC-DEMO badge text | `#7a3e9d` | 6.99 | 6.39 | `#d6a8f5` | 8.70 | 9.56 |
| `--horizon` | "what the record can't show" | `#6a4e1f` | 7.71 | 7.05 | `#d8bf8a` | 9.47 | 10.41 |
| footer | `--fg` on `--footer-bg` | `#1b1f22` on `#fff4dc` | 15.19 | | `#eef0ec` on `#2a2418` | 13.42 | |
| window | `--fg` on selected-day tint | `#1b1f22` on `#dbe6f5` | 13.15 | | `#eef0ec` on `#23324a` | 11.26 | |
| badge | filled badge | `#ffffff` on `#7a3e9d` | 6.99 | | `#111315` on `#d6a8f5` | 9.56 | |

**Worst case 5.42:1** (light `--below` on the background); every pair clears 4.5:1 in both modes. The build
re-measures in the browser (paint each pair into a 1×1 canvas) and fails below 4.5:1.

**Data colours (both themes; halos change).** Service blocks by status: no pass `#c92a2a` alpha 120/255 with
a 1 px `#c92a2a` outline (the thin blocks must jump out), below frequency `#e8a317` alpha 96/255, passed
`#2b8a3e` alpha 40/255 (quiet — most of the map), 0-housing-unit blocks no fill with a 0.5 px `#adb5bd`
outline; the selected block a 3 px `--accent` outline; contract area 2 px `#343a40` (light) / `#dee2e6`
(dark) per city with the city name label; Caltrans road class (optional, z ≥ 14) 1 px `#868e96`; lane
closures (optional) `esriSMSSquare` 7 px `#e8590c`. Status colours are paired with a text label everywhere
(legend, card, list) — never colour alone.

### 2.5 Map controls — **mandatory** (one map)

The app has **exactly one map**; it carries the standard controls.

```jsonc
"mapControls": {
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
| Cluster | Top-right inside the map: **zoom in · zoom out · home \| layers · basemap · legend · full screen** — never reordered, hidden or removed. The window bar is **outside** the map frame, so it can never cover the cluster, the scale bar or the attribution; the block card floats top-left and is clamped left of the cluster's column and of an open Layers/Basemap drawer (asserted in §6) |
| Basemap catalog | The **full keyless catalog** through the gallery — *Follow the theme* · *Recommended* · *More basemaps* (OpenStreetMap · Esri · USGS · CARTO, licence-tagged). **Never trimmed or replaced** |
| `recommendedExtras` (1) | `usgs-imagery-topo` — a route manager checks a no-pass block on imagery (a gated court, a hillside cul-de-sac, a private road) before taking it to the driver; USGS is public domain, commercial-safe |
| Theme pair | **`vt-gray` / `vt-gray-dark`** — the passed fill is a quiet green at 40/255 and OSM's green parks and landuse would hide it (Glendale's passed blocks border the Verdugo parkland); the thin blocks must read at a glance. `osm` stays in the gallery; compare the two by screenshot (§6). The authored basemap wins on mount **without being passed as `initialBasemap`** (passing it is an explicit pick that stops the theme swap); light ↔ dark swaps the pair; an explicit pick outranks the theme |
| OpenFreeMap | **Never.** No request to it may appear in the network log (§6) |
| Tools | **None.** **No measure** — no figure is a distance, and a measured line over a trace area invites a distance claim the app does not make. **No search** — a typed address is a customer premise going to a geocoder (SR-4); the thin list has a local *find block* box instead. **No draw** — the contract area comes from the shipped table or a file; drawing one would be the territory editor another app owns. **No locate** (a phone's position is not the question), **no print** (the sheet is the print product) |
| Scale bar | **On, imperial**, bottom-left — the route manager reads block and street scale in feet and miles (SR-6) |
| Interaction mode | `identify` only; a block click opens the card (and its popup on phone) |
| Drawer | Resizable (260–520 px), arrow-key operable |
| Esc | `if (controls.escape()) return;` first (popup → drawer — no tool exists), then the app's steps: close the area / frequency / load / export menu → stop play → close the block card → clear the thin-list filter → release the selected block. Esc never clears tags, the window or a loaded file |
| Layers | One `LayerDescriptor` per layer, top first, each with `about` (what · publisher · vintage · coverage), `services` (URL for *Technical details*), legend HTML and `zoomTo()`: service blocks by status (SYNTHETIC-DEMO-badged entry) · 0-housing-unit blocks (context) · contract area (five cities) · Caltrans road class (off, z ≥ 14) · Caltrans lane closures D7 (off; SR-1 context). **No trace, ping or vehicle layer exists.** `topLayers: ["block-hit", "block-select", "flash-line"]` |
| Labels | `text-font: DEFAULT_TEXT_FONT`; no app `setGlyphs` |
| Map | `dragRotate: false`, `touchPitch: false`; `preserveDrawingBuffer: true` (the PDF embeds a snapshot); `transformRequest: basemapTransformRequest(catalog)` |
| Conformance | `drive.mjs` runs `runMapControlsConformance({ tools: {}, expect: { minLayers: 5, scale: { units: "imperial" } } })` |

### 2.6 Connections — the wiring contract (floor 3; this app wires 12)

| # | from | trigger | to | action | options | What the reader sees | React path today |
|---|---|---|---|---|---|---|---|
| 1 | `window` | `rangeSelect` | `map`, ledger, `thin` | recompute (app-local) | `{ from: "2026-11-09", to: "2026-11-15" }` (Pacific dates) | Blocks re-shade; ledger, per-city row and thin list update; the window label reads the dates | app-local (`date-filter` emits `filterChange` on a time field only) |
| 2 | `window` (▸) | step | `window` | advance one day (app-local) | `{ stepDays: 1, keepWidth: true }` | The window slides day by day to the last day, then stops (never loops) | app-local |
| 3 | `frequency` | `filterChange` | `map`, ledger, `thin` | recompute (app-local) | `{ perWeek: 1 \| 2 }` | *below weekly* ↔ *below 2 per week*; the minimum-window note updates | app-local |
| 4 | `map` (block) | `featureSelect` | `card` | load series (app-local) | `{ key: "block_id" }` | The card shows the block's day strip, status, longest gap | identify → popup |
| 5 | `map` (block) | `featureSelect` | `thin` | `viewInTable` | `{ key: "block_id" }` | The list opens and scrolls to the row (if the block is thin) | dispatcher ships |
| 6 | `thin` | `rowSelect` | `map` | `zoomTo` + `flash` | `{ layerId: "blocks", key: "block_id" }` | The block flashes; the card opens; a second click on the row releases it | dispatcher ships |
| 7 | `card` (series) | `brush` | `window` | set window (app-local) | `{ from, to }` | Brushing days on the card's strip moves the window bar | app-local |
| 8 | ledger (city) | click | `map`, `thin` | `filter` | `{ city }` | The list filters to the city; the map dims the other cities | dispatcher ships |
| 9 | ledger (no pass / below) | click | `thin`, `map` | `filter` | `{ status }` | The list filters to that status; the map dims the rest | dispatcher ships |
| 10 | `load` | file chosen | all | load (app-local) | `{ kind: "traces" \| "service-points" \| "area" }` | The worker aggregates in the browser; the badge swaps to *loaded file*; the window range follows the file | app-local |
| 11 | `export` | `buttonClick` | — | `export` (app-local) | `{ shape: "thin-service-list" }` | PDF + CSV + GeoJSON download | `export` has no dispatcher; app-local |
| 12 | window / frequency / filters / block | change | — | `setUrlParam` | `{ keys: ["from", "to", "freq", "status", "city", "block"] }` | `?from=2026-11-02&to=2026-11-15&freq=1&status=below` round-trips (files and tags never enter the URL) | dispatcher ships |

Plus the built-in: `theme` mode change → basemap follows (`vt-gray` ↔ `vt-gray-dark`).

**Keyboard.** `←` / `→` move the focused window handle a day · `Shift+←/→` move the whole window ·
`Space` play / pause · `W` toggles *last 7* / *last 14* · `Q` opens the frequency menu · `T` opens / closes the thin list · `L` `B` `G` `F` the map keys · `Esc` unwinds one step per
press (§2.5). **Deep link** as in row 12.

### 2.7 The frequency config, the ledger and the designed states

**Frequency config** (`frequency.json`; a contract change is an edit here, never in code):

```jsonc
{
  "frequencies": [
    { "id": "weekly", "label": "weekly", "perWeek": 1, "default": true },
    { "id": "twice",  "label": "2 per week", "perWeek": 2 }
  ],
  "rule": "below frequency = passed, but a run of ceil(7 / perWeek) or more consecutive Pacific days without a pass inside the window",
  "passRule": { "toleranceM": 15, "joinMaxS": 60, "joinMaxM": 150, "sampleM": 5 },
  "windowPresets": [ { "label": "last 7 days", "days": 7, "default": true }, { "label": "last 14 days", "days": 14 } ],
  "note": "Passes, never collections. The contract's frequency, never a pass count."
}
```

**The ledger** (always three blocks, each with its denominator): *no pass* (blocks · of 2,989 · housing
units · of 149,938) · *below frequency* (blocks · housing units, or the minimum-window note) · *passed*; the
per-city row (five cities, each *n / M*); the *SYNTHETIC-DEMO* badge at the right edge while the demo traces
are loaded. Every block names *Census 2020 blocks with housing units* and the window dates.

**The horizon line** (one line, always under the ledger, in `--horizon`): *"What the record can't show: a
pass is a vehicle within 15 m of the block, not a collection · side of street is not modelled — a pass on
a bounding street credits both sides · pings more than 60 s or 150 m apart are not joined (N gaps in this
file) · carts not set out, blocked access, on-call and commercial service are invisible · vehicles not in
the file are absent."*

**Designed states.**

| State | Copy |
|---|---|
| Demo traces (first paint) | Badge *"SYNTHETIC-DEMO — generated on real roads, not any fleet's record"* on the traces chip, ledger, legend, card, list and every export |
| 7-day window, weekly | Ledger *"below weekly: 0 — needs a window of at least 8 days"* (never a bare 0) |
| No thin block in the window | *"Every service block was passed at the frequency in this window."* (list header; never a hidden ledger) |
| Loaded trace file | Badge *"loaded file — stays on this machine"*; *"N pings · V vehicles · first → last day (Pacific) · N pings outside the contract area — not used · N unjoined gaps"* |
| Trace file with a driver column | *"A driver column was found and ignored — the app reads vehicle_id, time, lat, lon only."* |
| Trace file unreadable | *"This file has no vehicle_id, time, lat, lon columns — nothing was loaded."* (the previous traces stay) |
| Trace file with no ping in the area | *"No ping in this file falls inside the contract area — check the area and the file."* |
| Loaded area outside the shipped table | *"Blocks for this area are not in the shipped table — rebuild §5.2 for your area."* |
| Window outside the file's days | Handles clamp to the file's first and last day |
| Lane closures fetching | *"Caltrans LCS · fetching the District 7 file (about 12 MB — can take a minute)"* — never *off* while the first fetch is in flight |
| Lane closures failed / empty | As the freshness rule in §2.0. The D7 file is ~11.6 MB, served uncompressed (27 s – 276 s on 2026-11-15); the fetch gives up after `CLOSURE_TIMEOUT_MS` = 150 s and that counts as a failure — last good copy kept, or *"fetch failed at hh:mm PT, no copy yet"*. One fetch at a time |
| List longer than the page | *"1–50 of N · +M more"* — pages, never truncates |

### 2.8 Capability sweep

| Capability | Where this design uses it — or why it does not |
|---|---|
| Time window (app-local `window-bar`) | **The signature.** Day ticks, two handles, presets, play steps the window |
| `map` + `mapControls` | One map; §2.5 |
| `legend` (interactive) | Source · vintage per entry; the SYNTHETIC-DEMO badge in the blocks entry |
| `kpi` / `stacked-bar` | Ledger blocks; per-city split |
| `sparkline` | The block card's day strip (app-local strip with brush; `sparkline` is the fallback) |
| `filter` | Contract area, frequency, thin-list status and city |
| `table` | The thin list (paged, "+N more", local find-block box) |
| `button` + menu | Load ▾, Export ▾ |
| `theme-switch` | Light / dark; basemap follows |
| `panel` (resizable, bottom) | The thin list (44–520 px) |
| `text` | Chip line, horizon line, footer, designed states |
| Processing | Pass rule in a Web Worker (grid index over the block table); no Turf at runtime |
| Upload (local import) | Trace CSV, service-point CSV, contract-area GeoJSON — browser only |
| Scale bar | On, imperial (§2.5) |
| Export / report | PDF + CSV + GeoJSON of blocks (§5.7) |
| `setUrlParam` / deep link | Row 12 of §2.6 |
| Live context (polling) | Caltrans lane closures D7, optional, off by default, SR-1 chip — no figure depends on it |
| Optional write-back (`@strata/auth-arcgis`, `assertEsriBackend`) | Documented in §5.8, **never required**; off in the demo |
| Route replay / vehicle animation / trace lines | **Never** — the cash-routing app's device, and a trace is an employee's precise geolocation |
| Live tracking / follow / nearest unit | **Never** — the EM unit tracker's device; this is a finished window |
| Routing / drive time / optimisation | **Never** — the app sequences nothing |
| Geocoder / place search | **Never** — service points stay local |
| Measure / draw / locate | Not used (§2.5 Tools) |
| `chart` (line) | Not used — the window bar's per-day bars and the card strip carry the time axis |
| Divider / insets / ladder | **Never** — the station app's, the industry app's and the airport app's devices |
| Rank / score | **Never** — the thin list sorts by housing units; it does not score drivers or blocks |
| `edit` / `updateRecord` | Not used — read-only |
| `data-actions`, `share`, `bookmarks`, `splash` | Not used — the deep link is the share |
| Arcade | Not used — renderers are field-based |
| Ask (AI) | Off in this release |
| **i18n / bilingual** | **Deliberately not used: English-only product decision** |

### 2.9 New-widget blocks — each ships with its fallback

1. **`window-bar`** — a bottom bar under the map: one tick per Pacific day of the trace range (label
   `Mo 09`), a per-day bar of blocks passed that day, two handles (≥ 44 px, `role="slider"` each with
   `aria-valuetext="2026-11-09"`), a draggable window body, presets (*last 7* / *last 14*), ▸ play
   (`stepDays: 1`, stops at the end, `aria-pressed`). Emits `rangeSelect { from, to }`. **Fallback:** the
   registry `date-filter` in range mode over a per-day table — loses the per-day bars and play.
2. **`block-card`** — a floating card (top-left, clamped left of the cluster and an open drawer): block id,
   city, housing units, status in the window, a day strip (filled = passed that day; the window's days
   outlined), longest run without a pass, the method chip, the badge; brushing the strip emits connection 7.
   **Fallback:** `card` + `sparkline` (no brush).

## 3. Data sources

Three ArcGIS layers, one Caltrans JSON feed and the generated demo traces — all keyless. Every layer
answered with CORS for `Origin: http://localhost:8161` (§4), so `server.mjs` is a static server and opens no
upstream sockets. **The block table, the city boundaries and the demo traces are build-time** (§5.2): first
paint needs no service, and the pass rule needs the block polygons in hand. "OID" is what each layer
reports — **never assumed**.

| # | Role | Authority | URL | Fields used | OID | Vintage shown | Cadence | Empty state | Trap |
|---|---|---|---|---|---|---|---|---|---|
| D1 | **Service blocks** — the denominator | US Census Bureau, TIGERweb | `tigerweb.geo.census.gov/arcgis/rest/services/TIGERweb/Tracts_Blocks/MapServer/2` (*2020 Census Blocks*) | `GEOID, HU100, POP100, INTPTLAT, INTPTLON` + polygon | layer JSON **none**; ids say `OBJECTID` (a string field literally named `OID` is a decoy) | *"Census 2020 blocks (HU100)"* | decennial | 0-HU blocks are context, never counted | T1 offset paging repeats rows; T2 OID |
| D2 | **Contract area** (demo) | US Census Bureau, TIGERweb Incorporated Places (Census 2020) | `tigerweb.geo.census.gov/arcgis/rest/services/TIGERweb/Places_CouSub_ConCity_SubMCD/MapServer/25` | `GEOID, BASENAME, AREALAND` + polygon (Carson `0611530`, Gardena `0628168`, Glendale `0630000`, Hawaiian Gardens `0632506`, Lynwood `0644574`) | layer JSON **none**; ids say `OBJECTID` | *"Census 2020 places"* — vintage-matched to D1 | decennial | — | T2 |
| D3 | **Demo roads** (trace geometry) and road-class context | Caltrans (HPMS functional classification) | `caltrans-gis.dot.ca.gov/arcgis/rest/services/CHhighway/CRS_Functional_Classification/FeatureServer/0` | `OBJECTID, F_System, RouteID` + polyline | `OBJECTID` | *"fetched <date>"* — no edit date in the service | — | context layer: *"zoom in to see road class"* below z 14 | T1, T3 county label, T4 multi-part lines, T5 grouped stats ≠ count; `maxRecordCount` 2000 |
| D4 | Lane closures (SR-1 context, off) | Caltrans Lane Closure System | `cwwp2.dot.ca.gov/data/d7/lcs/lcsStatusD07.json` | `recordTimestamp.recordEpoch`, `closure.typeOfClosure`, `code1097/1098/1022`, `location.begin` | — | record time + fetch time + *"~5 min"* | ≈ 5 min | *"No active closures in the contract area as of hh:mm"* | T10 "now" is derived; 11.6 MB per fetch — poll only while the layer is on |
| D5 | **Demo traces** — SYNTHETIC-DEMO | generated at build from D2 + D3 (§2.3 generation rule) | `data/traces-SYNTHETIC-DEMO.csv` (shipped) + `data/block-days.json` | `vehicle_id, time, lat, lon` | — | *"SYNTHETIC-DEMO · 2026-11-02 → 11-15 (Pacific) · generated 2026-11-15"* | per rebuild | — | T6 the 7-day window, T7 the generous edge rule |
| P1 | The fleet's traces | the customer (telematics export) | local file | `vehicle_id, time, lat, lon` (any other column ignored) | — | *"loaded file · first → last day"* | — | as §2.7 | SR-4 |
| P2 | The customer's service points (optional) | the customer | local file | `id, lat, lon` | — | *"loaded file"* | — | — | SR-4 |

**Recorded absent (cited in About):** open commercial telematics (none exists — why the demo is
SYNTHETIC-DEMO); **public-fleet GTFS-Realtime as a stand-in — not bound in v1**: four keyless Los
Angeles-area feeds answer, but at the hours sampled they carried 0–24 vehicles, Long Beach Transit's
catalogued host does not resolve, LA Metro's positions are key-gated, and a bus against residential blocks
reads as a transit app to a hauler (T11); **CHP QuickMap incidents — not bound**: the KML sends no CORS
header and this app's server relays nothing (T12); the hauler's route maps and service days (not public in
machine-readable form — the franchise text says they are filed with the city).

## 4. Verify — commands and literal responses

Run on 2026-11-15 from a Windows build machine. Every block below is the literal output; the offline suite
(§6) compares the shipped tables with §4.2 and §4.3 and fails on any drift. Each ArcGIS probe asks the layer
JSON for `objectIdField`, then `returnIdsOnly=true` for `objectIdFieldName` — the OID is **read, never
assumed** — with `Origin: http://localhost:8161` to see the CORS answer the app will get.

### 4.1 The services (D1–D4)

```
$ python -I tools/reprobe.py          # layer JSON + returnCountOnly + returnIdsOnly, Origin http://localhost:8161
2026-11-15T15:19:16Z tigerweb-blocks-2020-L2
  name='2020 Census Blocks' objectIdField(layer json)=None maxRecordCount=100000 geometryType=esriGeometryPolygon
  where="STATE='06' AND COUNTY='037' AND TRACT='300902'" count=20 ids.objectIdFieldName=OBJECTID ids=20 HTTP 200 ACAO=http://localhost:8161
2026-11-15T15:19:20Z tigerweb-places-2020-L25
  name='Incorporated Places' objectIdField(layer json)=None maxRecordCount=100000 geometryType=esriGeometryPolygon
  where="GEOID IN ('0611530','0628168','0630000','0632506','0644574')" count=5 ids.objectIdFieldName=OBJECTID ids=5 HTTP 200 ACAO=http://localhost:8161
2026-11-15T15:19:25Z caltrans-crs-functional-class
  name='CRS - Functional Classification' objectIdField(layer json)=OBJECTID maxRecordCount=2000 geometryType=esriGeometryPolyline
  where="F_System=7 AND County_label='LOS ANGELES'" count=103966 ids.objectIdFieldName=OBJECTID ids=103966 HTTP 200 ACAO=http://localhost:8161
2026-11-15T15:19:50Z cwwp2 d7/lcs/lcsStatusD07.json HTTP 200 bytes=11585682 Last-Modified=Sun, 15 Nov 2026 15:14:41 GMT ACAO=*
  records=3807 newest recordEpoch=1794755283 (2026-11-15T15:08:03Z) active(1097 true,1098 false,1022 false)=24 in five-city box=5
```

The first CRS probe used `County_label='LA'` and returned `count=0` with HTTP 200 and no error — the field
holds upper-case full names (`'LOS ANGELES'`, read with `returnDistinctValues`); T3. The five-city box is the
contract area's envelope, `-118.3265, 33.7925, -118.0612, 34.2672` (the app's `DEMO_BOUNDS`).

### 4.2 The build-time tables (D1–D3, D5)

```
$ python -I tools/fetch.py data/cache        # ids first, then 200 per request, outSR=4326, geometryPrecision=6
# fetch 2026-11-15T15:01:58+00:00
cities 5 ACAO http://localhost:8161
  blocks Hawaiian Gardens: ids 106 fetched 106 unique 106 ACAO http://localhost:8161
blocks 0632506 Hawaiian Gardens: 106 contained, HU100>0 89, sumHU 3807
  crs Hawaiian Gardens: ids 128 fetched 128 unique 128 ACAO http://localhost:8161
crs 0632506 Hawaiian Gardens: new unique 128
  blocks Lynwood: ids 615 fetched 615 unique 615 ACAO http://localhost:8161
blocks 0644574 Lynwood: 615 contained, HU100>0 524, sumHU 15846
  crs Lynwood: ids 651 fetched 651 unique 651 ACAO http://localhost:8161
crs 0644574 Lynwood: new unique 651
  blocks Gardena: ids 542 fetched 542 unique 542 ACAO http://localhost:8161
blocks 0628168 Gardena: 542 contained, HU100>0 475, sumHU 22393
  crs Gardena: ids 715 fetched 715 unique 715 ACAO http://localhost:8161
crs 0628168 Gardena: new unique 715
  blocks Carson: ids 840 fetched 840 unique 840 ACAO http://localhost:8161
blocks 0611530 Carson: 840 contained, HU100>0 595, sumHU 27699
  crs Carson: ids 1776 fetched 1776 unique 1776 ACAO http://localhost:8161
crs 0611530 Carson: new unique 1773
  blocks Glendale: ids 1563 fetched 1563 unique 1563 ACAO http://localhost:8161
blocks 0630000 Glendale: 1563 contained, HU100>0 1306, sumHU 80193
  crs Glendale: ids 2158 fetched 2158 unique 2158 ACAO http://localhost:8161
crs 0630000 Glendale: new unique 2158
total blocks 3666 HU>0 2989 crs unique 5425
```

Blocks with housing units: **2,989**, housing units **149,938** (27,699 + 22,393 + 80,193 + 3,807 + 15,846);
three CRS segments lie on the Carson–Gardena line and are counted once (5,428 → 5,425). Both equal the
category's first harvest (3,666 / 2,989 by server *contains* and by local internal-point test).

```
$ python -I tools/offset.py                  # CRS F3–F7 points every 50 m inside the cities → nearest block edge
points 35500 p50 1.1 p90 49.7 p95 90.5 p99 200.8 m
 F3 n 3945 p50 1.1 p95 10.8
 F4 n 4903 p50 1.0 p95 11.8
 F5 n 2965 p50 0.6 p95 1.2
 F7 n 23687 p50 1.1 p95 113.4
 within 10 m: 82.3 %
 within 15 m: 83.9 %
 within 20 m: 84.8 %
 within 25 m: 85.5 %
 within 30 m: 86.2 %
```

Road lines sit on block edges (median ≈ 1 m); the gain flattens past 10–15 m, so the pass tolerance is
**15 m** (§2.3 rule 4). The far tail is local roads *inside* blocks (courts, private streets), which credit by
containment.

```
$ python -I tools/build-demo-traces.py       # seed 20261115
{"segments_service": 13062, "never_driven": 196, "skips": 992, "event_dropped": 577, "filtered_outside": 108, "pings": 80066, "vehicles": 6}
$ md5sum data/traces-SYNTHETIC-DEMO.csv ; wc -c data/traces-SYNTHETIC-DEMO.csv
2507b0161f3033308df5d19ad8980cdf *data/traces-SYNTHETIC-DEMO.csv
4403655 data/traces-SYNTHETIC-DEMO.csv
$ head -3 data/traces-SYNTHETIC-DEMO.csv
vehicle_id,time,lat,lon
DEMO-CAR-1,2026-11-02T14:49:05Z,33.821230,-118.285994
DEMO-CAR-1,2026-11-02T14:49:15Z,33.821636,-118.285983
```

Before the contract-area filter was added the generator ran twice and wrote the same MD5 both times
(`c4a96633…`) — the seed reproduces the file byte for byte; the filtered run above is the shipped file.

### 4.3 The pass table and the window figures

```
$ python -I tools/passes.py data/traces-SYNTHETIC-DEMO.csv     # §2.3 rules 2–7 → data/block-days.json + figures
joined 78475 unjoined 1585 never14 5 hu 149938
                         no_pass  no_pass_hu  below  below_hu  passed
weekly 7 d  11-09..11-15     74       4086      0         0    2915   Carson 0/0hu/0b | Gardena 1/20hu/0b | Glendale 73/4066hu/0b | Hawaiian Gardens 0/0hu/0b | Lynwood 0/0hu/0b
weekly 14 d 11-02..11-15      5         24     69      4062    2915   Carson 0/0hu/0b | Gardena 1/20hu/0b | Glendale 4/4hu/69b | Hawaiian Gardens 0/0hu/0b | Lynwood 0/0hu/0b
weekly 7 d  11-02..11-08      5         24      0         0    2984   Carson 0/0hu/0b | Gardena 1/20hu/0b | Glendale 4/4hu/0b | Hawaiian Gardens 0/0hu/0b | Lynwood 0/0hu/0b
2/week 7 d  11-09..11-15     74       4086   2282    115269     633   Carson 0/0hu/467b | Gardena 1/20hu/360b | Glendale 73/4066hu/1056b | Hawaiian Gardens 0/0hu/53b | Lynwood 0/0hu/346b
2/week 14 d 11-02..11-15      5         24   2930    146059      54   Carson 0/0hu/579b | Gardena 1/20hu/457b | Glendale 4/4hu/1284b | Hawaiian Gardens 0/0hu/86b | Lynwood 0/0hu/524b
2/week 7 d  11-02..11-08      5         24   2234    109607     750   Carson 0/0hu/466b | Gardena 1/20hu/359b | Glendale 4/4hu/1010b | Hawaiian Gardens 0/0hu/53b | Lynwood 0/0hu/346b
days with a pass in 14 days -> blocks: [(0, 5), (1, 69), (2, 2548), (3, 62), (4, 286), (5, 6), (6, 13)]
$ md5sum data/block-days.json
80ab4cf00ad11182199c5e7b74beeab6 *data/block-days.json
```

The block table is the same under UTM 11N and the §2.3 plane (same MD5). Carson, Hawaiian Gardens and
Lynwood have no thin block under weekly in either window. The **2 per week**
rows show that the contract matters: the same traces, read against a twice-weekly contract, leave 2,282
blocks below in 7 days — the demo fleet runs weekly, so this is the expected answer, not a fault.

```
$ python -I tools/demo-rows.py
7d no-pass by HU desc (top 8 of 74):
  060373009022000 Glendale 263 hu  passes: ['Thu 11-05']
  060373020041001 Glendale 243 hu  passes: ['Thu 11-05']
  060373012042000 Glendale 221 hu  passes: ['Thu 11-05']
  060373011006006 Glendale 176 hu  passes: ['Thu 11-05']
  060373020041006 Glendale 167 hu  passes: ['Thu 11-05']
  060373021043001 Glendale 158 hu  passes: ['Thu 11-05']
  060373011006004 Glendale 139 hu  passes: ['Thu 11-05']
  060373021043007 Glendale 128 hu  passes: ['Thu 11-05']
never in 14d: [('060376033022010', 'Gardena', 20), ('060373004006011', 'Glendale', 1), ('060373004006007', 'Glendale', 1), ('060373009011018', 'Glendale', 1), ('060373009011009', 'Glendale', 1)]
7d no-pass by tract: [('300902', 16), ('301000', 16), ('302104', 14), ('300901', 9), ('301100', 6)]
city HU: {'Carson': 27699, 'Gardena': 22393, 'Glendale': 80193, 'Hawaiian Gardens': 3807, 'Lynwood': 15846}
```

The top thin-list row in the demo is **Glendale block `060373009022000`, 263 housing units, one pass (Thu
11-05)** — the card's demo block. Its longest run without a pass in the 14-day window is Fri 11-06 → Sun
11-15, **10 days**.

### 4.4 Traps

- **T1 — offset paging with a spatial filter repeats and drops rows.** On TIGERweb blocks (`MapServer/2`,
  `esriSpatialRelContains`, `orderByFields=OBJECTID`, `resultOffset` in 2,000s) Glendale returned **2,522**
  rows for **1,563** blocks; on the Caltrans CRS layer Carson's offset pages returned 2,498 rows with **3 of
  1,776** never returned. Fetch `returnIdsOnly` first, then 200 ids per request, and assert
  `unique == ids == fetched`.
- **T2 — TIGERweb layers report `objectIdField: null`**, and the blocks layer carries a **string field
  literally named `OID`**. `returnIdsOnly` names `OBJECTID`; page and select on that.
- **T3 — CRS `County_label` holds upper-case full names** (`'LOS ANGELES'`); `'LA'` returns `count: 0`,
  HTTP 200, no error.
- **T4 — CRS features are multi-part lines**: 5,425 features → 13,062 F3–F7 parts. Split before chaining
  or sampling, or a vehicle "jumps" between parts on a straight line.
- **T5 — CRS grouped statistics do not equal the plain count** for the same geometry (first harvest: Carson
  1,782 grouped vs 1,776 counted) — recount client-side before quoting a per-class figure.
- **T6 — a 7-day window cannot show "below weekly"** — one pass leaves no 7-day run; the ledger says so
  instead of printing a bare 0.
- **T7 — the edge rule is generous by design.** With street-bounded blocks a vehicle credits both sides
  and every corner block; in a first generation run with only the random 4 % skip, 9 of 2,989 blocks went
  unpassed in 7 days. A *no pass* block is one no vehicle came within 15 m of — strong evidence; a *passed*
  block is weak evidence (a pass is not a collection).
- **T8 — 15 % of local-road points lie more than 30 m from any block edge** — roads inside blocks. They
  credit by containment; do not raise the tolerance to catch them.
- **T9 — the Pacific day.** Use `Intl` with `America/Los_Angeles`; a fixed −8 h breaks across DST (the demo
  window is all PST: DST ended 2026-11-01).
- **T10 — Lane Closure System "now" is derived** (`code1097` true, `code1098` and `code1022` false); the D7
  file is 11.6 MB — poll only while the layer is on.
- **T11 — GTFS-Realtime stand-in feeds are thin and moving.** Sunday 2026-11-15T15:15:56Z (07:15 PST):
  Montebello 24 entities, Norwalk 2, Foothill 0, Torrance **HTTP 307** (it had answered 200 at 07:39Z and
  10:09Z); overnight samples carried 0–1. Not bound in v1.
- **T12 — CHP QuickMap KML sends no CORS header** — not readable by the browser without a relay; not bound.

## 5. Build steps — the house vanilla pattern

Follow `strata/docs/guide/building-apps.md` §1 (the deliverable), §1b (the shell) and §2 (the rules that
make numbers trustworthy) exactly; this section adds only what is specific to this app. Port **8161**.

### 5.0 Guided wizard — the answers that set the defaults

| Question | Default for the demo |
|---|---|
| Contract area | The five LA County cities (Census 2020 places), outlined per city |
| Traces | SYNTHETIC-DEMO, 2026-11-02 → 11-15 (Pacific), badged |
| Frequency | weekly (and *2 per week* in the menu) |
| Window | last 7 days (Mon 11-09 → Sun 11-15) |
| Theme | light; pair `vt-gray` / `vt-gray-dark` (§2.5) |

### 5.1 Prerequisites and vendoring

`cd strata && pnpm install && pnpm -r build`; vendor `@strata/map-controls` with
`node packages/map-controls/scripts/vendor.mjs <path-to>/app` — the script takes the **app directory** and
writes `app/map-controls/` itself; prove it with `check-drift.mjs <path-to>/app`. MapLibre GL JS **4.7.1**
from a pinned CDN build (a known limit: the app does not paint offline). **No Turf at runtime** — the pass
rule is a grid index plus point-to-polygon distance in `passes.mjs`. **No jsPDF** — a dependency-free
`pdf.mjs` (text + one embedded JPEG). Build tools: Python 3.12 with `shapely` 2.x, `numpy`, `pyproj` and
`requests` (pyproj only for the UTM cross-check).

### 5.2 Build-time tables (`tools/`, run once per vintage)

Downloads go into a fresh, empty `tools/cache/` directory; scripts never run from inside it.

1. **`tools/fetch.py`** — D2 places by `GEOID` (5), then per city D1 blocks (`esriSpatialRelContains`) and
   D3 segments (`esriSpatialRelIntersects`) by **ids first, 200 per request** (T1), `outSR=4326`,
   `geometryPrecision=6`; dedupe CRS by `OBJECTID` across cities. Assert §4.2: 3,666 blocks, 2,989 with
   `HU100 > 0`, 149,938 housing units, 5,425 CRS features. Write `data/cities.geojson` and
   `data/blocks.geojson` (all 3,666; 0-HU blocks kept as context) and keep CRS in the cache.
2. **`tools/offset.py`** — prints the §4.2 offset block (the evidence for the 15 m tolerance).
3. **`tools/build-demo-traces.py`** — the §2.3 generation rule, seed `20261115`; asserts the §4.2 stats
   line and MD5. Writes `data/traces-SYNTHETIC-DEMO.csv`.
4. **`tools/passes.py`** — the §2.3 pass rule over the demo CSV; writes `data/block-days.json`
   (`{day0, days, rule, passes: {GEOID: [day indexes]}}`) and prints §4.3.
5. **For another contract area:** download the Census TIGER/Line 2020 block file for the state in bulk
   (`www2.census.gov/geo/tiger/TIGER2020/TABBLOCK20/tl_2020_06_tabblock20.zip`, keyless) and clip it to the
   customer's area **on the build machine** — the customer's polygon is never sent to a service; then run
   step 1's assertions on the new counts and update §4.

### 5.3 Files

Everything — server, suites and build tools included — lives **inside `app/`**:

```
app/
  index.html            shell (header + chips, map, block card, window bar, ledger, horizon, thin list, footer); one inline module → globalThis.__app
  styles.css            tokens (§2.4), skeleton (§2.1), phone layout
  layers.mjs            LayerDescriptors (§2.5 Layers row), MAP_CONTROLS_SPEC, DEMO_BOUNDS
  frequency.json        §2.7 frequency + pass-rule config
  passes.mjs            pure: plane, grid index, join, credit, Pacific day → block × day; status per window; ledger figures (§2.3)
  passes.worker.mjs     runs passes.mjs on a loaded file off the main thread
  traces.mjs            CSV / GeoJSON readers (traces, service points, area) — browser only; ignores driver-like columns
  windowbar.mjs · card.mjs · ledger.mjs · thinlist.mjs   §2.9 blocks, ledger, paged thin list with local tags
  sheet.mjs · pdf.mjs   export: PDF (dependency-free) + CSV + GeoJSON (§5.7)
  server.mjs            static server on 8161 only (no upstream proxy — every runtime source answers CORS)
  test-render.mjs       offline suite (+ test-panels.inc.mjs: thin list, tags, export, loaders) · test-coverage.mjs live suite · drive.mjs browser suite (CDP 9161)
  tools/fetch.py · tools/offset.py · tools/build-demo-traces.py · tools/passes.py · tools/demo-rows.py · tools/reprobe.py
  map-controls/         vendored 1.0.4, never edited
  data/cities.geojson · data/blocks.geojson · data/traces-SYNTHETIC-DEMO.csv · data/block-days.json · shots/
  README.md             building-apps.md §5
```

### 5.4 `passes.mjs` — the domain (pure, no DOM)

`aggregate({ pings, blocks, rule })` → `{ blockDays: Map<GEOID, Set<dayIndex>>, day0, days, joined,
unjoined, outside }` (§2.3 rules 2–5). `status({ blockDays, blocks, from, to, perWeek })` → `{ rows:
[{blockId, city, housingUnits, passesInWindow, daysWithPass, longestGapDays, status}], figures: { noPass:
{blocks, housingUnits, denominatorBlocks, denominatorHousingUnits}, below: {…, minWindowDays}, passed:
{…}, byCity: {…} }, chips: {traces, method, truckNetwork: "not-checked", source, vintage} }`. Every figure
object carries `numerator`/`denominator`/`outside`/`source`/`vintage` (SR-8) and `traceSource`
(`SYNTHETIC-DEMO` | `loaded file`). Every number rounds once, at display. The offline suite runs it on the
demo CSV and asserts `data/block-days.json` and §4.3 exactly.

### 5.5 `layers.mjs` — the map spec

ESRI `drawingInfo` per layer: a unique-value renderer on `status` for the service blocks (§2.4 colours,
labels *no pass / below weekly / passed*), a simple outline for 0-HU blocks and the contract area, the road
class by `F_System` (z ≥ 14, viewport query, paged by ids — T1), `esriSMSSquare` for closures. Block features
carry `status`, `passes_in_window`, `longest_gap_days`, set on every window change (`setData`, never a layer
remount). `popupInfo` on blocks: block, city, housing units, status, passes in the window, longest gap,
method chip, badge.

### 5.6 The window bar, the card, the ledger and the thin list

As §2.1 / §2.7 / §2.9. The window clamps to the trace range; play advances once per 700 ms and stops at the
last day. The thin list pages 50 rows with *"1–50 of N · +M more"*, sorts by any column, filters by status
and city, has a local *find block* box (GEOID start or end; no request), and a **second click on a row releases it**.
The card's ✕ (and the first Esc) hides the card but keeps the block selected; the next Esc clears a list
filter, the one after releases the block. Tags
*driver check · re-sequence · tell the city* are **local — not shared**.

### 5.7 The export — the thin-service list

- **PDF** (letter, landscape): title *"Thin-service list — draft for dispatch"*; trace source
  (*SYNTHETIC-DEMO* badge or *loaded file*), window dates (Pacific), frequency; the method chip and the pass
  rule; the map snapshot; the ledger with the per-city split; the horizon line; the thin list (no pass, then
  below, every row); tag counts; "Standards named"; sources (layer · publisher · vintage · fetched); the
  not-of-record footer on every page.
- **CSV** `thin_service_<SYNTHETIC-DEMO|traces>_<from>_<to>_<weekly|2pw>.csv`:
  `block_id,city,housing_units,passes_in_window,days_with_pass,longest_gap_days,frequency_target,status,window_start,window_end,window_start_utc,window_end_utc,method,truck_network,trace_source,blocks_source,tag,not_of_record`
  — the allocation's shape, widened with city, longest gap, UTC dates and the source columns; every thin
  block, then a totals block (`denominator_blocks, denominator_housing_units, no_pass_blocks,
  no_pass_housing_units, below_blocks, below_housing_units, met_blocks`). **No `vehicle_id`, no ping, no
  time of day.**
- **GeoJSON** same stem: one polygon per thin block with the CSV properties and `draft: "dispatch"`.

### 5.8 Local state and the optional write-back

Window, frequency, filters, block tags and every loaded file: **local — not shared** (memory +
`localStorage` for tags only, try/catch; files never stored; tags and files never in the URL). A loaded file
is parsed in the browser and released on reload. **Optional, never required:** write the block coverage
layer (block id, status, passes, window) to the customer's own ArcGIS (`@strata/auth-arcgis` —
`assertEsriBackend`, a short-lived referer-bound token; never stored or printed). Off in the demo; the
signature loop never calls it.

### 5.9 Run

`node server.mjs` → `http://localhost:8161`. Only port 8161; the suites start and stop their own server.

## 6. Verify the app

The three harnesses of building-apps.md §3, and the build gate of §7. Each check below is a named assertion.

**Offline (`test-render.mjs`, deterministic, on the shipped tables):** `passes.mjs` aggregates the demo CSV
to **exactly** `data/block-days.json` (every GEOID, every day) with 78,475 joined and 1,585 unjoined pairs;
`status` reproduces §4.3 exactly — weekly 7 days 74 / 4,086 · 0 below · 2,915 passed; weekly 14 days
5 / 24 · 69 / 4,062 · 2,915; the 2-per-week rows; per-city sums equal the totals and `no pass + below +
passed = 2,989`; the 7-day weekly ledger carries the minimum-window note; the demo block `060373009022000`
has one pass (day index 3) and a longest gap of 10 days in 14; every figure carries `numerator`/
`denominator`/`outside`/`source`/`vintage` (SR-8), `truckNetwork: "not-checked"` (SR-3) and `traceSource`
(SR-4); a CSV with a `driver_name` column loads and the column is never read; a CSV with no `vehicle_id` is
refused; a ping 1 km outside the area is counted *outside* and credits nothing; DST: pings at 01:30 PDT and
01:30 PST on 2026-11-01 fall on the same Pacific day; the forbidden-word list (*route optimisation, routing
plan, optimal, optimised, ETA, drive time, served, collected, missed, verified*) never appears in rendered
text, the CSV or the PDF text layer; the CSV header has **no** `vehicle_id`, `time`, `lat` or `lon` column;
`check-drift.mjs` prints OK; no `openfreemap` string in the app; every §3 OID read from the layer, never
assumed.

**Live (`test-coverage.mjs`, against the services):** D1–D3 answer 200 with ACAO for
`http://localhost:8161`; per-city block counts and housing units as §4.2 (drift reported, not failed); OIDs
as §4.1; D4 parses, carries `recordEpoch`, and a forced fetch failure keeps the previous features (SR-1). The
suite's `pollClosures` replica has the app's shape (one fetch at a time, `CLOSURE_TIMEOUT_MS` = 150 s through an
`AbortController`): a stalled reply is aborted, recorded as a failure and keeps the last good copy, and a second poll
while one is in flight makes no second fetch. The offline suite asserts that `tools/reprobe.py`'s area box
equals `DEMO_BOUNDS` — one box everywhere.

**Browser (`drive.mjs`, headless Chrome over CDP) — general checks:** the opening frame holds the whole contract area (the map is re-framed once the chips, ledger and window bar have their height — framing at construction can cut Carson and Hawaiian Gardens off the first screen); first paint shows the shaded blocks,
the window at last 7 days and the ledger from the shipped tables within 3 s; map-controls conformance (§2.5
row) green; the block card never overlaps the cluster or an open drawer (bounding boxes); the window bar is
outside the map frame; Esc order popup → drawer → menu → play → card → list filter → selection; a thin-list
row adopts its block (flash + zoom + card) and **a second click releases it**; the Layers/Basemap drawer and
the thin list resize by drag and arrow keys; on a fresh load the basemap is `vt-gray` with no explicit pick,
light ↔ dark swaps the pair, and an explicit pick survives a theme change; no request to OpenFreeMap, a
geocoder or a router in the network log; no sideways scroll at 390 px; contrast re-measured ≥ 4.5:1 in both
modes; every designed state of §2.7 reached (through `window.__app` and CDP: a real trace CSV via
`DOM.setFileInputFiles`, a file with a driver column, an unreadable file, the LCS host blocked then
answered empty); screenshots of first paint, the 14-day window, the card, dark mode and phone width are
**looked at**, and the `vt-gray` vs `osm` choice is made on them (§2.5). On a phone (≤ 640 px) the card is a bottom sheet that stops 48 px short of the right edge so it never covers the cluster column, and the credits start collapsed (ⓘ). The card names days in words (*Thu 11-05*); the strip keeps one letter. **SR-1 in the browser** is proved twice: the live D7 fetch (parsed, or the designed timeout state — either passes, the run records which), then a reply in the real LCS shape fulfilled through CDP (3 active, 2 in the box) → host blocked (last good copy) → empty reply.

**Sector checks:** **load a trace CSV and assert zero network requests carry a ping, a vehicle id or the
file name** (request log), and that no trace, ping or vehicle layer exists in the style; the SYNTHETIC-DEMO
badge on the chip, legend, ledger, card, list, PDF header and every file name; the footer sentence on screen
and on every PDF page; `truck_network = not-checked` on every CSV row; the window label in Pacific dates and
the CSV's UTC columns; the lane-closure chip shows record and fetch time and the empty state renders.

**Demo path (the three moments, in the browser):** (1) open `/` → five cities outlined, blocks shaded,
window last 7 days, frequency weekly, badge visible — screenshot; (2) the ledger reads **74 of 2,989 ·
4,086 of 149,938 housing units · below weekly 0 (needs ≥ 8 days) · Glendale 73 · Gardena 1**; click the
first thin-list row → block `060373009022000`, 263 housing units, card strip one pass Thu 11-05; drag the
left handle to Mon 11-02 → **5 of 2,989 · 24 housing units · below weekly 69 · 4,062 housing units** —
screenshots; tag three rows; (3) Export ▾ → three files download with `SYNTHETIC-DEMO` in their names; the
CSV has one row per thin block plus the totals and the tags and no vehicle column; the PDF text has the
title, the badge, the window dates, the footer and the horizon line. The PDF is saved to
`shots/demo-3-sheet.pdf` and opened by hand.

## 7. Harvest — gaps into `strata/docs/troubleshooting.md`

Proposed entries (they reach the library in the sector merge, not from this recipe): **T1** (offset paging
with a spatial filter on TIGERweb and Caltrans layers repeats and drops rows — page by ids); **T3** (a
code-like attribute value that does not match returns `count: 0` with no error — read
`returnDistinctValues` first); **T4** (multi-part polylines must be split before chaining or sampling);
**T6** (a window no longer than the frequency period cannot show "below frequency" — say so, never print a
bare zero); **T9** (Pacific day via `Intl`, never a fixed offset). Already harvested in this sector and
referenced here: T2, T5, T10, T11, T12. **Library gaps noted:** no day-window bar over a map (the registry
`date-filter` drives a layer time field only — §2.9 fallback); no worker-backed aggregation helper for a
local point file against a polygon table; `sparkline` has no brush.

## 8. Sources

**Data** — after the sector merge, in `.private/data_sources/data_sources_national.md`: TIGERweb 2020 Census
Blocks (D1), TIGERweb Incorporated Places 2020 (D2), Census TIGER/Line 2020 tabulation blocks (bulk, §5.2
step 5); in `.private/data_sources/data_sources_ca.md` (*Recipe-verified external feeds —
California-operated*): Caltrans CRS Functional Classification (D3), Caltrans Lane Closure System D7 (D4),
and the GTFS-Realtime feeds recorded as not bound (T11). The demo traces (D5) are generated, not a source.

**Standards and practice (read 2026-11-15, §1.3):** a California city's executed residential franchise
agreement (2022) — weekly service on an established day, misses per complaint; the Census geography
glossary (tabulation blocks); the CPPA's published CCPA/CPRA text, Civ. Code §1798.140 (precise
geolocation, sensitive personal information); FHWA highway functional classification guidance; Caltrans
truck network (named); FMCSA HOS/ELD (named — not it).

**Library:** `recipes/README.md` (recipe anatomy) · `recipes/COMPONENT-MANIFEST.md` §3b (map controls) ·
`strata/docs/guide/app-design.md` · `strata/docs/guide/building-apps.md` · `strata/docs/troubleshooting.md`
· `strata/packages/map-controls` README.
