# Recipe — Competitor & Whitespace Map (Marketing)

> **Researched** — §1 written 2026-10-29 (Step 3a); §2–§8 written and every cited source re-probed
> 2026-10-29 (Step 3b). Market US-California · English only · read-only · house vanilla pattern · port 8130.

**Template:** `ranked-list` — Ranked List (Countdown).

**Published brief** (category "Marketing"): "Competitor locations, density and whitespace opportunity" ·
Standard: Market intelligence practice.

---

## 1. Study — the business, the decision, the number only this app gives

### 1.0 The one business question

> **For one restaurant format in one region, which pockets of households lie beyond a stated
> straight-line reach of every outlet in that format's competitive set — and which of those pockets stay
> whitespace when the competitive set is counted from a second, independent register?**

It is asked so the development team knows **which ground to send the broker to next**. The answer is a
ranked list of pockets, each with its households, its nearest competitor and distance, and a badge saying
whether it survives both registers. The published line is answered literally: *competitor locations* (the
map), *density* (outlets per pocket and its surround), *whitespace opportunity* (the ranked list).

### 1.1 The decision it drives, and who makes it

- **Decision:** which pockets go on the shortlist the real-estate committee reviews — and therefore where
  brokers, site tours and the next quarter's pipeline go. A pocket that does not survive the second
  register is a question for the data, not a site tour.
- **Who decides:** the **development / real-estate lead** of a multi-unit restaurant chain or franchisor
  with a unit-growth programme (VP Real Estate, Chief Development Officer, VP Franchise Development). The
  user is their **analyst or GIS lead**, who builds the committee pack and is asked "is that whitespace
  real, or a hole in the file we bought?"
- **Cadence:** before each committee meeting (monthly or quarterly); the region and format change per
  meeting, the method does not.

### 1.2 How the market does this today — benchmarks read 2026-10-29

Each was opened and read on the date above; claims are the vendor's own unless marked.

| Product | What it does for whitespace (as read) | Its denominator | Source (page date) |
|---|---|---|---|
| **Esri ArcGIS Business Analyst Web — Void analysis** | "A void means that a business or business type exists in the reference area but not in the analysis area"; a gap is "fewer of these businesses in the analysis area than in the reference area." The reference area defaults to a buffer around the analysis area (×2) | "Esri-provided business data" by default; a custom layer can replace it; one POI source chosen from a menu | doc.arcgis.com/en/business-analyst/web/void-analysis.htm (undated) — Advanced licence |
| **Esri ArcGIS Business Analyst Web — Suitability analysis** | Ranks sites, standard geographies or hexagons on **weighted** criteria; "Changing the weight of criteria significantly impacts the results and is a subjective part of the analysis" | Esri demographics + the user's criteria | doc.arcgis.com/en/business-analyst/web/suitability-analysis.htm (undated) — Advanced licence |
| **Esri Business Analyst trade areas** | Rings, threshold rings, drive times, threshold drive times, customer-derived trade areas, Huff (calibrated attractiveness) — the working trade-area vocabulary | street network + Esri data | Business Analyst toolbox / help (search result read; current Pro index page moved, not re-read) |
| **Placer.ai — Site selection** | Ranks candidate sites on "real visits and trade-area fit"; compares "visits, dwell time and trade-area reach"; "vacant boxes and pad sites" via visits to surrounding properties | its own visitation data ("aggregated and stripped of personal identifiers") | placer.ai/site-selection-analytics (© 2026, undated) |
| **Audiense / Buxton — In-Person (SCOUT)** | "How many locations a market can support", whitespace and trade areas with the strongest opportunities; site scores from consumers, competitors and conditions; scenario comparisons | customer profiles + "44 billion foot traffic data points" | audiense.com/products/audiense-in-person (© 2026, image path June 2026) — the old Buxton whitespace page now redirects here |
| **SiteZeus (Atlas)** | Whitespace modelling inside Locate, relaunched as Atlas in May 2026 with automated territory generation | not described | growthfactor.ai/compare/growthfactor-vs-sitezeus (2026-07-23, updated 2026-10-28 — a **competitor's** page) |
| **GrowthFactor — Market Planning** | Checks "every block in a target market against the user's rules, such as income, population, distance from existing stores, and distance to named brands"; whitespace "starts from your own criteria" | the user's rules over its data | same page (vendor, self-described) |
| **Kalibrate — cannibalisation** | Chains have opened units with "projected sister store cannibalization impacts of 25% and higher"; franchisors weigh encroachment on franchisees | "massive mobile data (MMD)" for customer distribution + before/after surveys | kalibrate.com/?p=16908 (2025-06-05) |
| **huq — practitioner definition** | "Retail whitespace is a market or catchment where demand for a brand exists, but isn't currently being served"; three conditions: target customer present, demand unmet by you **or a close competitor**, economics work | footfall estimates | huq.io/blog/retail-whitespace-analysis (2026-09-10) |

**What the benchmarks teach the design.**

1. **Whitespace is always relative to one competitive register, and every vendor sells its own.** Esri
   defaults to its business data (one source from a menu), Placer and Buxton to their visitation panels,
   Kalibrate to mobile data. None of the pages read shows the same whitespace recomputed under a second,
   independent register. **That is the gap this app fills.**
2. **Esri's void is a comparative absence** (a brand present nearby, missing here); the practitioner
   whitespace is **unmet demand beyond the competitive set**. This app does the second — and does not
   imitate the first.
3. **Weighted ranking is the incumbents' (and the real-estate site-selection app's) device**, and Esri's
   own page calls the weights subjective. This app ranks on **one named metric** (households beyond the
   reach) with **no weights**.
4. **"Economics work" and sales potential need a model** (site scores, forecasts, panels). No open,
   commercial-OK California source supports one; every open visit column is the spring-2020 lockdown
   window. So this app makes **no forecast, no footfall claim, no Huff** — it stops at "this ground is
   unserved under both registers" and hands the shortlist to the committee and its paid model.
5. **Cannibalisation is a policy the buyer sets** (25 %+ accepted by some chains, encroachment-limited
   for franchisors). The app gives at most a straight-line distance from each pocket to the nearest
   stand-in "ours" outlet — a column, never a percentage.

### 1.3 The standards it answers — read 2026-10-29

- **NAICS 2022, U.S. industry 722513 Limited-Service Restaurants** (read on naics.com, cross-references
  to the 2022 edition): "establishments primarily engaged in providing food services (except snack and
  nonalcoholic beverage bars) where patrons generally order or select items and pay before eating. Food
  and drink may be consumed on premises, taken out, or delivered…" Cross-references put **cafeterias and
  buffets in 722514, full-service restaurants (served seated, pay after) in 722511, snack and nonalcoholic
  beverage bars — ice cream, coffee-type beverage bars — in 722515**. *Consequence:* the competitive set
  is a **named crosswalk**, never an exact NAICS count. Neither bound register is NAICS-coded: OSM
  `amenity=fast_food` and Overture `taxonomy.primary = fast_food_restaurant` approximate 722513; a
  "coffee" format is 722515 and needs a different tag (`amenity=cafe` / an Overture coffee category). The
  crosswalk is printed on every pocket card and in every export.
- **Census statistical geography — the census tract** (Census Geography Program glossary, read
  2026-10-29): tracts "generally have a population size between 1,200 and 8,000 people, with an optimum
  size of 4,000"; their purpose is "a stable set of geographic units for the presentation of statistical
  data." *Consequence:* the tract is the demand unit and its **centroid** is the test point; a pocket is a
  group of contiguous tracts; tract vintage (TIGER) and the households' estimate year are stated.
- **Trade-area convention (practice, not a standards body)** — the Business Analyst vocabulary above:
  simple rings (straight-line radius), drive times (engine-dependent), customer-derived and Huff. This app
  uses **simple rings only** (1 · 2 · 3 · 5 mi), says "straight-line" on screen, and names an engine only
  if a drive-time reach is ever precomputed.
- **2020 Census urban-area criteria** (87 FR 16706, 2022-03-24, read 2026-10-29): "425 housing units per
  square mile (HPSM) to identify the initial core of urban block agglomerations." *Consequence:* a tract at
  or above 425 housing units per square mile of land is **urban-density**, below it **low-density** — the
  Census applies the threshold to blocks, so its use on tracts is an adaptation, said so in About.
- **CCPA as amended by the CPRA** (Cal. Civ. Code §1798.100 ff.; California Attorney General's CCPA page,
  updated 2026-08-28, read): "Personal information is information that identifies, relates to, or could
  reasonably be linked with you or your household"; publicly available information is excluded; CPRA
  "amends the CCPA; it does not create a separate, new law." *Consequence:* the public registers and
  tract aggregates carry no personal information; the **customer's own unit file** stays on the machine
  (it is commercial, not personal, but the category's promise is the same) and nothing loaded is sent to a
  geocoder, router or tile host. Spoken, never claimed as compliance. PDPL / GDPR stay on the category's
  published line for buyers outside California and are not bound here.

### 1.4 Honest scope

- **Not of record.** A draft shortlist for the real-estate committee — **not a site recommendation, not
  a forecast, not a market measurement, not a franchise territory of record.** It finds *ground*, never a
  parcel or a candidate site.
- **Read-only (the write rule).** The question is answered entirely from read-only public registers plus
  the customer's own file loaded locally. Format, region, reach, the chosen "ours" and the pinned tray are
  **local — not shared**, exportable as a shortlist CSV + GeoJSON + one-page PDF titled *"draft for the
  real-estate committee"*. Nothing needs a shared write; no write-back is offered.
- **The registers (licence ruling applied).** Register 1 = **OpenStreetMap** via Overpass
  (`amenity=fast_food`, with `brand:wikidata`; ODbL; `timestamp_osm_base` stated; **extracted at build
  time**, last good copy kept — the public endpoint answered 502 "at capacity" and 33–60 s per query in
  both probe passes). Register 2 = **Overture Maps places** (`fast_food_restaurant`, not
  permanently closed; CDLA-Permissive-2.0 / CC0 / Apache sources; release date stated). The SafeGraph
  restaurant register (NAICS 722513, spring-2020 extract) is **not bound**: its published licence is
  non-commercial and this is a sales demo — the About panel names it as a known register excluded for
  licence, so the absence is visible, not silent.
- **Demand** = households and median income per tract from an Esri-enriched California tract layer, over
  TIGERweb tract geometry, with both vintages stated. Its item carries **no licence text**, and its summary
  says "ArcGIS Online account required for use" although the layer answers anonymously; the app states that
  in Layer information and claims no licence it was not given (§2.6, §4.1).
- **"Ours" is a stand-in**: a public brand drawn from register 1, labelled "stand-in" everywhere; the
  customer's own unit file replaces it locally. No synthetic outlets, no SYNTHETIC-DEMO layer.
- **What the test can and cannot say.** A tract counts as whitespace when its **centroid** lies beyond the
  reach of every outlet; households near the tract's edge may be closer. The card says "tract centroid,
  straight-line". Large rural tracts make centroid tests coarse, so each tract is classed **urban-density**
  or **low-density** (§1.3) and the two are never mixed in one pocket. Disagreement between the registers can be **time** (OSM is current to the hour; Overture
  is a monthly release) as well as coverage; the card says so.
- **Never silently truncated** ("+N more"); "no pocket under this reach" is a designed state.
- **Market: US-California, Riverside + San Bernardino counties.** The market is where the data is
  verifiable, not necessarily where the buyer is — the Inland Empire is where the chains' California
  growth is going, and every input above was probed there twice (2026-10-28 and 2026-10-29).
- **English only.** The category's published roster carries an Arabic name for this solution; a
  second-language audience is an **out-of-scope finding**, not a feature.

### 1.5 The new number — the demo story's "aha"

Computed 2026-10-29 in Riverside + San Bernardino counties (984 tracts, 1,466,026 households), registers
extracted 5 mi beyond the region, straight-line from each tract centroid, pockets per §2.6 (§4.6 literal):

> **At 1 mile, 73 urban-density pockets hold 322,832 households beyond every fast-food outlet in either
> register — 206,717 of them under both. The other 116,115 households (36 %) are whitespace in one register
> only.** 32 pockets are confirmed by both registers throughout; 20 exist in only one file.

The 3-mile figure first measured in the study still holds as tracts — **76 tracts, 96,548 households under
both** — but grouping shows what it is: **75 of those 76 tracts are low-density ground**; in urban-density
ground only one 3-mile pocket survives both registers (1,149 households). So the app opens at 1 mile, the
urban trade-area ring, and says which ground every figure stands on. No benchmark read shows the register
disagreement or the density split.

### 1.6 Salvage from the earlier (banking) draft

The earlier draft of this solution was a bank-branch competitor map (deposit share, concentration index,
yearly deposit slider, Voronoi trade areas, own-vs-competitor swipe, synthetic own branches, two states,
bilingual). **Kept:** the Ranked List template, the pin-to-compare tray, "the rank order is the app", the
`rowSelect` → zoom + flash + popup and map `featureSelect` → scroll-to-card wiring, its honest-scope habit
(distance not drive time, not a gravity forecast). **Not carried:** every banking source and KPI (share is
the category's catchment app's job; a one-vintage register must not animate; Voronoi is a catchment),
synthetic own units (a labelled public stand-in instead), the second state and the second language.

## 1.1 Sibling collisions — what each neighbour owns, and what that forbids here

The category's **catchment and market-share app** owns the question *how much*: it builds catchments
around our own outlets, prints our share as a live fraction, lays the competing registers out as a bench
of denominators the user navigates, and draws the spread between them as a band. This app asks *where*,
on regional ground, so it prints **no share of any kind**, has no catchment tabs and no same-ground brand
table, and never makes the register the navigation — register agreement appears only as a badge on each
pocket card and as a list filter.

The category's **sales-territory app** assigns existing accounts to reps and balances them on a named
metric. This app is about where to **open**, not how to cover what exists: no reps, no ZIP assignments,
no balance metric, and its unit is the pocket of tracts, not the ZIP.

A **real-estate site-selection app** ranks candidate sites on weighted criteria and shows how the ranking
swings with the weights. This app has **no weights, no candidate sites and no parcels**, ranks ground on
one named metric, and never says "best site".

A **real-estate tenant-mix app** reads which tenants are missing around one shopping centre. This app is
chain-wide, format-specific and regional, and uses no brushable category bars.

The **financial-services branch and inclusion apps** map bank branches and keep a stat strip that
recomputes "who is outside" on every pan. This app uses no banking source, and its numbers live on the
ranked cards, not in a pan-driven strip.

A **health network-planning app** uses the same ranked-list template to rank capacity need; this app ranks
commercial whitespace and carries no need score and no capacity. A **health shortage-area app** and a
**telecom coverage-gap app** own the coverage-gap choropleth as protagonist, the two-classification
cross-tab and the draw-and-accumulate tray; here the tract shading is context, the ranked pockets are the
protagonist, and there is no cross-tab and no drawn tray.

**Verdict (Step 3a):** the pick holds and nothing invalidates it. Three design consequences for Step 3b:
(1) the register-agreement badge reads **both · OSM only · Overture only** (Overture replaces the
non-commercial SafeGraph register); (2) the format selector is a **NAICS-named crosswalk** — "coffee"
(722515, `amenity=cafe`) is a separate extract that was **not probed** in the region, so Step 3b probes it
or drops coffee from the selector; (3) the enriched-tract layer's blank licence field is stated, not
assumed. **Applied in Step 3b:** (1) as designed; (2) coffee probed — OSM `amenity=cafe` 527 vs Overture
`coffee_shop`+`cafe` 1,133 in the region — and **kept** as the second format, the disagreement shown;
"fast casual" is not a separate format (it sits inside 722513 and neither register tags it); (3) stated, with
the summary's "account required" line; (4) new: pockets group urban-density tracts only, and the demo reach
is 1 mi (§1.5).

---

## 2. UI design spec

`Template: ranked-list` — Ranked List (Countdown). Family: **map + left list**. Light "development desk"
theme by default (a committee pack built in daylight, not a control room); the screenshot in §6 confirms it
against dark.

**The signature loop.** Pick a **format** (the NAICS-named crosswalk) and a **reach** (1 · 2 · 3 · 5 mi,
straight-line) → the rank panel lists **whitespace pockets** #1…N with rank numerals, ranked by **households
whitespace under both registers**, each card carrying its **register-agreement badge** (both · mixed · OSM
only · Overture only) and its **density badge** (urban-density pocket · low-density tract) → select a card
(`rowSelect`) and the map zooms to the pocket, flashes its tracts and opens its popup; click a pocket on the
map (`featureSelect`) and its card scrolls into view and highlights — one gesture adopts, the same gesture
releases → **pin** pockets into the compare tray, whose totals recompute (`recordsChange`) → **Export** the
tray as the shortlist, titled *"Draft for the real-estate committee"*.

**The three demo moments this must make possible.**
1. *Orient* — the app opens on Riverside + San Bernardino counties, format **Limited-service (NAICS
   722513)**, reach **1 mi**: tracts shaded by households, fast-food outlets from both registers (OSM
   circles, Overture diamonds), the 111 in-region outlets of the stand-in "ours" brand ringed and tagged
   *"stand-in"*, county and city outlines.
2. *The number only this app gives* — the panel header reads **"73 urban-density pockets · 322,832
   households beyond 1 mi of every fast-food outlet in either register — 206,717 of them under both. 116,115
   households (36 %) are whitespace in one register only."** Toggle the agreement chip to **both** and the
   list keeps the 32 pockets wholly confirmed by both registers; toggle to **one register only** and the 20
   pockets that exist in only one file appear. Switch reach to **3 mi** and the header says the honest thing:
   *"76 tracts · 96,548 households under both registers — 75 of them low-density ground; 1 urban-density
   pocket (1,149 households)."*
3. *The export* — pin #1, #2 and #5, open the tray (3 pockets · 36 tracts · 50,459 households under both),
   **Export** → CSV + GeoJSON + one-page PDF, *"Draft for the real-estate committee — not a site
   recommendation, not a forecast"*.

### 2.0 The boundaries — rules this design is built inside

> **Never the system of record.** Nothing this app does changes a source another user reads. Workflow
> state is local and propose-only, labelled **"local — not shared"**, and exportable for the customer's own
> system. Optional write-back goes only to the customer's own authenticated ArcGIS and is never required.
> **Seeded state**, if any, meets four conditions: seeded · derived from published records or aggregates,
> never invented geometry · filtered so it cannot attach to the wrong feature · labelled on screen
> (SYNTHETIC-DEMO, or "stand-in" for a public brand playing "ours"). It is never mixed into a measured
> figure. **Every figure names its denominator** — register, filter, method, vintage (and fetch time for a
> live fetch; a failed fetch keeps the last good copy and says so); where two defensible registers exist,
> show the spread or the agreement, never a silent pick. **The customer's file stays on this machine** —
> no row is sent to a geocoder, router or tile host; individuals are drawn as aggregates, cells under 5
> show "< 5". **Distance, not drive time**, unless a routing engine and where it runs are named. **No Huff
> or gravity model, no footfall** (the only open visit columns are the spring-2020 lockdown window), **no
> forecast**; a dollar figure only via a cited multiplier, labelled an assumption. **Never truncate
> silently** ("+N more"; registers cap at 2,000 rows — page them). **Keyless only**: a gated feed is
> labelled, never substituted. **English only.** **Brand names are nominative text** — no logos; nameless
> outlets never merge into a phantom chain. **Not a CRM, not a DMP, not an ad server, not audited market
> measurement, not a comp plan, not a franchise territory of record.** **Every map** carries the standard
> map controls (zoom in · zoom out · home | layers · basemap · legend · full screen, top-right, never
> reordered or hidden), the full keyless basemap catalog through the gallery (Follow the theme ·
> Recommended · More basemaps, ≤ 3 recommended extras), the theme-following pair (`osm`/`osm-dark`, or
> `vt-gray`/`vt-gray-dark` under faint choropleth — chosen by screenshot), tools only where §2 argues for
> them, and Esc closing popup → tool → drawer → app steps. **No OpenFreeMap.** Exports are titled "draft
> for <the system that is the record>".

**The sector rules, as this app binds them.**

| Rule | The rule here | On screen | In every export |
|---|---|---|---|
| **Name the denominator** | Every pocket figure names the register(s) and filter (OSM `amenity=fast_food` / Overture `fast_food_restaurant`, not permanently closed — or the coffee pair), the method (tract centroid, straight-line, reach N mi, extract buffered 5 mi beyond the region), the density rule and both vintages (OSM `timestamp_osm_base` of the extract; Overture release `2026-10-21.0`; tracts Census 2020 geometry with Esri Updated Demographics 2023 values). **Register agreement is shown, never resolved**: a pocket whitespace in one register only is listed and badged, not dropped and not counted as confirmed. A disagreement can be **time** (OSM current to the minute; Overture a monthly release) as well as coverage | The denominator line under the header; a chip on every card: *"both registers · OSM as of 2026-10-29T07:26Z · Overture 2026-10-21.0"*; the agreement badge | Columns `register_osm_base`, `overture_release`, `filter_osm`, `filter_overture`, `reach_mi`, `method`, `density_rule`, `tract_vintage`, `demand_vintage` on every row |
| **Customer data stays inside** | The customer's own unit file (CSV with lat/lon, or GeoJSON) loads through the `upload` widget, is parsed in the browser and replaces the stand-in; **no request carries a row** (no geocoder is injected — rows without coordinates stay null-geometry and are counted). Units are business locations, not people; no suppression applies, but the line is shown | Persistent line: *"Your file stays on this machine — nothing you load is sent anywhere"* | Footer repeats the line; an export made with a loaded file says *"computed with your unit file (local)"* |
| **SYNTHETIC-DEMO** | **Not used.** "Ours" is a **public-brand stand-in**: the OSM outlets tagged `brand=Del Taco` (`brand:wikidata=Q1183818`), real geometry, filtered on the brand id, labelled. It never enters a whitespace figure (the competitive set counts every outlet, the stand-in included, because unserved ground is unserved by anyone) — it appears only as the "nearest stand-in outlet" distance column | *"stand-in: a public brand plays your network — load your own file to replace it"* on the layer row, legend entry and the card column | Column `nearest_ours_mi` headed `nearest_ours_mi (stand-in: Del Taco, OSM)` until a file is loaded |
| **Method named, no invented model** | Reach is a **straight-line** ring from the tract centroid (haversine, 3,958.8 mi Earth radius); no drive time is offered in this release. **No Huff, no gravity, no footfall, no sales forecast, no cannibalisation percentage** — the stand-in distance is a column, never a percentage | Method chip *"straight-line from tract centroid · 1 mi"*; the About panel says what is not modelled | `method` column + the PDF method box |
| **Not of record** | *"Draft shortlist for your real-estate committee — not a site recommendation, not a forecast, not a market measurement, not a franchise territory of record."* | Persistent footer, never dismissible | PDF title and footer; first CSV row |
| **Standards spoken** | NAICS 2022 (722513 / 722515 crosswalk, printed) · Census statistical geography (Census 2020 tracts, GEOID) · the 2020 Census urban-area density criterion (425 housing units per sq mi, applied to tracts as an adaptation) · trade-area convention, simple rings only (as practice) · CCPA/CPRA (spoken, not claimed) | About panel, each with its source and the date read | PDF "Standards" box |
| **Brand identity honest** | Brand roll-ups key on OSM `brand:wikidata`; Overture keys on its brand name (its `brand.wikidata` is ~1 % filled); an outlet with no brand is an **independent** under its own name; an outlet with no brand, name or operator gets a **unique key** (`osm:<type>/<id>`, `ovt:<id>`) and the label *"unnamed outlet"* — never a phantom chain. No logos, no trade dress | Popup: brand, key used, *"independent"* or *"unnamed outlet"* | The nearest-outlet columns carry the key |

**Sibling devices this app must not carry.** The category's catchment and market-share app owns the
denominator bench, the live share fraction, the spread band between registers, the catchment-definition tabs
and the same-ground brand table: none appears here, no share of any kind is printed, and the register is
never the navigation — agreement is a badge and a list filter only. The category's sales-territory app owns
the two synced Current | Proposed panes, click-to-reassign and the balance strip: this app has one map, no
reps, no ZIP assignments, no balance metric. A real-estate site-selection app owns weighted ranking of
candidate sites and the weight-sensitivity read-out: this app has no weights, no candidate sites, no
parcels, and never says "best site". A real-estate tenant-mix app owns the missing-tenant bars around one
centre: nothing here is brushable, and the frame is a region. A financial-services inclusion app owns the
stat strip that recomputes on every pan: these numbers live on the ranked cards and the tray, and panning
changes nothing. A health network-planning app ranks capacity need on the same template: no need score, no
capacity. Health shortage-area and telecom coverage-gap apps own the gap choropleth as protagonist, the
two-classification cross-tab and the draw-and-accumulate tray: here the tract shading is context, there is
no cross-tab, and the tray is filled by pinning ranked cards, never by drawing.

### 2.1 The skeleton

**Desktop (≥ 1280 px).** The rank panel docks left (opens at 400 px; 320–620 px, resizable); the map fills the
rest with the standard cluster top-right inside it; the pin tray docks at the foot of the rank panel; the
Layers/Basemap drawer opens beside the cluster, one at a time, never over the rank panel.

```
┌ HEADER: Competitor & Whitespace Map · format ▾ [Limited-service · NAICS 722513 | Coffee & snack bars · NAICS 722515] ·
│         reach [1][2][3][5] mi · region: Riverside + San Bernardino counties · ours ▾ (stand-in: Del Taco · load your file) · [Export ▾] · ◐ ┐
├ DENOMINATOR LINE: OSM amenity=fast_food as of 2026-10-29T07:26Z · Overture fast_food_restaurant 2026-10-21.0 · tracts Census 2020 /     ┤
│ Esri Updated Demographics 2023 · straight-line from tract centroid · local — not shared · Your file stays on this machine             │
├ RANK PANEL (400 px, resizable) ──────────────────┬ MAP ───────────────────────────────────────── ┌ map-controls ┐ ┤
│ 73 urban-density pockets · 322,832 hh beyond 1 mi │                                               │ + − ⌂ │ ☰ ▦ ◧ ⛶ │ │
│ 206,717 under both registers · 116,115 (36 %) in  │  tracts shaded by households (context)         └──────────────┘ │
│ one register only                                 │  pockets outlined, rank numerals at centroid                     │
│ agreement [all][both 32][mixed 21][one only 20]   │  OSM outlets ● · Overture outlets ◆ (by register)                │
│ density   [urban-density 73][low-density 186]     │  stand-in "ours" ◎ (tagged)                                      │
│ ─────────────────────────────────────────────────│  county + city outlines                                          │
│ 1  Lake Elsinore · Riverside            [pin]     │  selected pocket: halo + flash                                   │
│    20,925 hh both · 30,911 hh · 14 tracts         │                                                                  │
│    ◐ mixed · OSM 0.8 mi · Overture 0.4 mi         │                                                                  │
│    stand-in 1.1 mi · income $55,176–$125,219      │                                                                  │
│ 2  Chino · San Bernardino               [pin]     │                                                                  │
│ …                                  +63 more ▾     │                                          ┌ LEGEND ───────────┐  │
│ ┌ PIN TRAY · local — not shared ─────────────────┐│                                          │ register · vintage │  │
│ │ 3 pockets · 36 tracts · 50,459 hh both [Export]││                                          └───────────────────┘  │
│ └────────────────────────────────────────────────┘│                                    scale ▭ (bottom-left)        │
├───────────────────────────────────────────────────┴──────────────────────────────────────────────────────────────────┤
│ FOOTER: Draft shortlist for your real-estate committee — not a site recommendation, not a forecast, not a market        │
│ measurement, not a franchise territory of record.                                                                       │
└ STATUS (transient only) ───────────────────────────────────────────────────────────────────────────────────────────────┘
```

**Phone (≤ 640 px).** Header wraps to two rows (format ▾ and reach stay on row 1); the denominator line and
footer wrap and are never hidden; the map takes 55 vh with the cluster top-right; the rank panel becomes a
bottom sheet (cards ≥ 44 px tall, pin button ≥ 44 px); the tray is a tab of that sheet.

### 2.2 The `AppLayout` sketch (for the record — the build ships the house vanilla pattern, §5)

The registry has no rank-card list with numerals and a pin action; the vanilla build implements it
app-locally (§2.8). The sketch names it as a placeholder with its fallback.

```jsonc
{
  "version": "1",
  "theme": { "$ref": "§2.3 ThemeSpec" },
  "pages": [{
    "id": "whitespace", "type": "fixed",
    "header": { "kind": "flow-row", "children": [
      { "kind": "widget", "widget": { "id": "title", "type": "text", "props": { "as": "h1", "content": "Competitor & Whitespace Map" } } },
      { "kind": "widget", "widget": { "id": "format", "type": "filter", "props": { "label": "Format", "options": ["Limited-service · NAICS 722513", "Coffee & snack bars · NAICS 722515"], "multiple": false } } },
      { "kind": "widget", "widget": { "id": "reach", "type": "filter", "props": { "label": "Reach (straight-line)", "options": ["1 mi", "2 mi", "3 mi", "5 mi"], "multiple": false } } },
      { "kind": "widget", "widget": { "id": "ours", "type": "upload", "props": { "title": "Your units (replaces the stand-in)", "mapping": { "id": "unit_id", "label": "name", "lat": "lat", "lon": "lon" } } } },
      { "kind": "widget", "widget": { "id": "export", "type": "button", "props": { "label": "Export ▾", "variant": "primary" } } },
      { "kind": "widget", "widget": { "id": "theme", "type": "theme-switch", "props": { "initial": "light" } } },
      { "kind": "widget", "widget": { "id": "denominator", "type": "text", "props": { "as": "p", "content": "computed — §2.6" } } } ] },
    "root": { "kind": "row", "mode": "fixed", "style": { "height": "100%" }, "children": [
      { "kind": "panel", "dock": "left", "width": 400, "minWidth": 320, "maxWidth": 620, "title": "Whitespace pockets", "children": [
        { "kind": "widget", "widget": { "id": "agreement", "type": "filter", "props": { "label": "Register agreement", "options": ["both", "mixed", "OSM only", "Overture only"], "multiple": true } } },
        { "kind": "widget", "widget": { "id": "density", "type": "filter", "props": { "label": "Density", "options": ["urban-density pocket", "low-density tract"], "multiple": true } } },
        { "kind": "widget", "widget": { "id": "ranked", "type": "placeholder", "props": { "label": "rank-cards (§2.8 — fallback: table sorted by hh_both, loses numerals and pin)" } } },
        { "kind": "widget", "widget": { "id": "tray", "type": "table", "dataSource": { "fromWidget": "ranked" },
            "props": { "columns": ["rank", "name", "tracts", "hh_both", "hh_union", "agreement", "density"], "oidField": "pocket_id" } } } ] },
      { "kind": "section", "mode": "fixed", "style": { "flex": "1" }, "children": [
        { "kind": "widget", "widget": { "id": "map", "type": "map", "props": {
            "config": { "$ref": "layers.json" },
            "mapControls": { "basemap": { "initial": "vt-gray", "recommendedExtras": ["esri-light-gray", "usgs-imagery-topo", "osm"],
                                          "theme": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" } },
                             "tools": { "search": { "placeholder": "Find a place in the region" } },
                             "scale": { "units": "imperial" } } } } },
        { "kind": "widget", "widget": { "id": "legend", "type": "legend", "props": { "title": "Register · vintage" } } } ] } ] },
    "footer": { "kind": "widget", "widget": { "id": "not-of-record", "type": "text", "props": { "content": "Draft shortlist for your real-estate committee — not a site recommendation, not a forecast, not a market measurement, not a franchise territory of record." } } }
  }],
  "connections": [ "§2.5 — the table is the contract" ]
}
```

### 2.3 Theme — `ThemeSpec` and measured contrast

**Character.** A development desk: cool paper, a deep green accent for "unserved ground", tabular numerals;
the agreement badges are the only saturated marks in the panel.

```jsonc
"theme": {
  "mode": "light",
  "colors": { "primary": "#0b6e4f", "secondary": "#55605a", "success": "#0b6e4f", "info": "#2f5d8a",
              "warning": "#8a4b00", "danger": "#a2361b", "light": "#f5f6f4", "dark": "#0f1412" },
  "fonts": { "scale": "comfortable" },
  "variables": { "--strata-radius-md": "6px", "--strata-motion-base": "200ms" },
  "basemap": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" }
}
```

House tokens (`:root` / `[data-theme=dark]`). Every state is **text plus colour**, never colour alone
("both registers", "OSM only", "low-density tract", "stand-in"). **Measured** 2026-10-29 (WCAG 2.x relative
luminance; text on the opaque panel and on the app background):

| Token | Role | Light | on panel `#ffffff` | on bg `#f5f6f4` | Dark | on panel `#18201c` | on bg `#0f1412` |
|---|---|---|---|---|---|---|---|
| `--fg` | text | `#1b1f1d` | 16.66 | 15.37 | `#e8eee9` | 14.13 | 15.80 |
| `--muted` | secondary · "local — not shared" | `#55605a` | 6.55 | 6.04 | `#a9b5ae` | 7.85 | 8.77 |
| `--accent` | primary · rank numerals · selection | `#0b6e4f` | 6.25 | 5.77 | `#5fd3a5` | 8.99 | 10.05 |
| `--both` | badge "both registers" | `#0b6e4f` | 6.25 | 5.77 | `#5fd3a5` | 8.99 | 10.05 |
| `--osm-only` | badge "OSM only" | `#8a4b00` | 6.80 | 6.27 | `#f0b25a` | 8.89 | 9.94 |
| `--ovt-only` | badge "Overture only" | `#5b3fa0` | 7.88 | 7.27 | `#c4a8ff` | 8.23 | 9.20 |
| `--low` | badge "low-density tract" | `#4a5866` | 7.29 | 6.73 | `#a8b8c8` | 8.20 | 9.17 |
| `--standin` | "stand-in" tag | `#a2361b` | 6.82 | 6.29 | `#ff8f73` | 7.47 | 8.35 |
| `--local` | pin tray · local state | `#2f5d8a` | 6.88 | 6.34 | `#8fb8e8` | 8.07 | 9.02 |
| notice | `--fg` on `--notice-bg` | `#1b1f1d` on `#eef4ef` | 14.93 | | `#e8eee9` on `#1d2a24` | 12.66 | |

**Worst case 5.77:1** (light `--accent`/`--both` on the background); every pair clears 4.5:1 in both modes.
The "mixed" badge uses `--fg` text on a split `--both`/`--osm-only` outline. The build re-measures in the
browser by painting each pair into a 1×1 canvas and fails below 4.5:1.

**Data colours (identical in both themes; halos change).** Tracts: households, 5 quantile classes,
sequential `#e7f0ea → #9cc5ad → #5a9c7b → #2c6e52 → #0d4430` at alpha 60/255, outline 0.3 px `#868e96`
(the context layer — faint, hence the gray basemap). Pockets: 2 px outline `--accent`, no fill; a
low-density whitespace tract: 1.5 px dashed `--low`. Rank numerals: white-haloed `--accent` text at the
pocket's largest tract centroid, z ≥ 8. OSM outlets: circle r 3 px `#8a4b00`; Overture outlets: diamond
(rotated square marker, never `esriSMSPath`) 3.5 px `#5b3fa0`; stand-in "ours": ring 10 px diameter `#a2361b` 1.5 px
stroke (built at 12 px / 2 px first: 111 rings drowned the outlet marks — MK.08; still dense at region zoom, crisp from z 9). Counties: 1.5 px `#495057`; cities: 0.8 px `#868e96`, labels z ≥ 9. Selected pocket: `flash` ring
+ 3 px halo. Halos `#ffffff` light / `#0f1412` dark.

### 2.4 Map controls — **mandatory** (one map)

The app has **exactly one map**; it carries the standard controls.

```jsonc
"mapControls": {
  "basemap": {
    "initial": "vt-gray",
    "recommendedExtras": ["esri-light-gray", "usgs-imagery-topo", "osm"],
    "theme": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" }
  },
  "tools": { "search": { "placeholder": "Find a place in the region" } },
  "scale": { "units": "imperial" }
}
```

| Requirement | This app |
|---|---|
| Package | `@strata/map-controls` **1.0.4** (current 2026-10-29), **vendored** into `app/map-controls/` with `strata/packages/map-controls/scripts/vendor.mjs`; `check-drift.mjs` prints **OK**; never edited — an app-level CSS override is the only customisation |
| Cluster | Top-right inside the map: **zoom in · zoom out · home \| layers · basemap · legend · full screen** — never reordered, hidden or removed. The rank panel docks left of the map, never over it; the drawer opens beside the cluster (asserted in §6) |
| Basemap catalog | The **full keyless catalog** through the gallery — *Follow the theme* · *Recommended* · *More basemaps* (OpenStreetMap · Esri · USGS · CARTO, licence-tagged). **Never trimmed or replaced** |
| `recommendedExtras` (3) | `esri-light-gray` — a second quiet ground for the choropleth (licence-tagged `non-commercial`; the gallery shows the tag, the default never uses it); `usgs-imagery-topo` — to see whether a pocket is rooftops or open desert (public domain); `osm` — street detail when the committee asks "where exactly" |
| Theme pair | **`vt-gray` / `vt-gray-dark`** — the content is a faint household choropleth with small outlet marks, which a colourful ground drowns; chosen against `osm` by screenshot in §6. The authored basemap wins on mount; light ↔ dark swaps the pair; an explicit pick outranks the theme. Note: `basemap.initial` makes `controls.getBasemap()` report `vt-gray` as if picked, yet the theme swap still follows the pair (asserted in the browser suite, B7) — do not read `getBasemap()` as "the user chose" |
| OpenFreeMap | **Never.** No request to it may appear in the network log (§6) |
| Tools | **search** — on: the committee asks "show me Menifee"; the analyst types a place, the map flies there. Provider `photon` (keyless, OSM); the query is a place name typed by the user, never a row of the customer's file. **locate · measure · draw · print — off**: nobody is located; distances are computed, not measured; drawing an area is a sibling's device; the PDF export is the print product |
| Scale bar | **On, imperial** — the reach is stated in miles and the committee reads distances off the map |
| Drawer | Resizable (260–520 px), arrow-key operable |
| Esc | `if (controls.escape()) return;` first (popup → tool → drawer), then the app's steps: restore the legend filter → close the Export menu → release the selected card → clear the agreement/density chips → close the tray. Esc never clears the pins |
| Layers | One `LayerDescriptor` per layer, top first — `flash`, `selected`, stand-in "ours", OSM outlets, Overture outlets, pockets, low-density tracts, tracts by households, cities, counties — each with `about` (what · publisher · vintage · licence · coverage), `services` (URL for *Technical details*), legend HTML and `zoomTo()`. `topLayers: ["flash", "selected"]` |
| Labels | `text-font: DEFAULT_TEXT_FONT`; no app `setGlyphs` |
| Map | `preserveDrawingBuffer: true` (the PDF embeds a snapshot); `transformRequest: basemapTransformRequest(catalog)` |
| Conformance | `drive.mjs` runs `runMapControlsConformance({ tools: { search: true }, expect: { minLayers: 8, scale: { units: "imperial" } } })` |

### 2.5 Connections — the wiring contract (floor 3; this app wires 10)

| # | from | trigger | to | action | options | What the reader sees | React path today |
|---|---|---|---|---|---|---|---|
| 1 | `format` | `filterChange` | `map`, `ranked` | `filter` + recompute (app-local) | `{ format: "qsr" \| "coffee" }` — swaps both register layers' `definitionExpression` and recomputes pockets | Outlets, pockets, header and cards change together; the denominator line names the new filters | `filter` dispatcher ships; recompute app-local |
| 2 | `reach` | `filterChange` | `ranked`, `map` | recompute (app-local) | `{ reachMi: 1 \| 2 \| 3 \| 5 }` | Pockets re-form; rank numerals renumber; pins on pockets that no longer exist are kept and marked *"not whitespace at 3 mi"* | app-local |
| 3 | `agreement` | `filterChange` | `ranked`, `map` | `filter` | `{ field: "agreement" }` | List and pocket outlines narrow; the header says *"showing 32 of 73"* | one `filter` per emitter |
| 4 | `density` | `filterChange` | `ranked`, `map` | `filter` | `{ field: "density" }` | As 3 for urban-density / low-density | as 3 |
| 5 | `ranked` | `rowSelect` | `map` | `zoomTo` + `flash` | `{ layerId: "pockets" }` | The map frames the pocket, flashes its tracts, opens its popup; a second click releases | `AttributeTablePanel` emits `source:"table"` |
| 6 | `map` | `featureSelect` | `ranked` | scroll + highlight (app-local) | `{ layerId: "pockets", key: "pocket_id" }` | The pocket's card scrolls into view and highlights; a second click releases | the map is a bus sink; app-local |
| 7 | `ranked` | pin (app-local) → `recordsChange` | `tray` | recompute totals | `{ key: "pocket_id" }` | The tray totals update: pockets · tracts · households under both · in one register | `recordsChange` ships |
| 8 | `ours` | `recordsChange` | `map`, `ranked` | replace stand-in (app-local) | rows with coordinates only | The stand-in layer is replaced by *"your units (local)"*; the `nearest_ours_mi` column recomputes; null-geometry rows are counted *"12 rows have no coordinates — not placed"* | `upload` publishes an output |
| 9 | `export` | `buttonClick` | — | `export` (app-local) | `{ shape: "shortlist", rows: tray }` | CSV + GeoJSON + PDF | `export` has no dispatcher; app-local |
| 10 | `theme` | mode change | `map` | basemap follows (built in) | — | `vt-gray` ↔ `vt-gray-dark` | built in (§6c) |

**Keyboard.** `↑`/`↓` move through cards · `Enter` adopts / releases · `P` pins / unpins · `1`–`4` set the
reach · `L` `B` `G` `F` the map keys · `Esc` unwinds one step per press (§2.4). **Deep link:**
`?format=&reach=&agreement=&density=&pocket=&pins=` round-trips.

### 2.6 The pocket rules, the cards and the designed states

**Registers (per format, the crosswalk printed in About and in every export).**

| Format | NAICS 2022 | Register 1 — OSM | Register 2 — Overture `2026-10-21.0` | Not counted |
|---|---|---|---|---|
| **Limited-service** | 722513 | `amenity=fast_food` | `taxonomy.primary = fast_food_restaurant`, `operating_status ≠ permanently_closed` | Full-service (722511), cafeterias/buffets (722514), snack bars (722515) |
| **Coffee & snack bars** | 722515 (coffee-type beverage bars only) | `amenity=cafe` | `coffee_shop` + `cafe`, not permanently closed | ice cream, donut, juice, bagel, tea room (also 722515, not in this crosswalk) — named in About |

*"Fast casual" is not a separate format*: it sits inside 722513 and neither register tags it; the selector says
so in its help text.

**Extract.** Each register is extracted for the region's bbox **buffered ≈ 5 mi** (`33.35,-117.90 →
35.89,-114.03`), so tracts on the region's edge see the outlets across the county line; the header counts only
outlets inside the two counties.

**Whitespace test.** A tract is whitespace under a register when its **centroid** (the tract layer's returned
centroid) lies more than the reach from **every** outlet in that register's extract — great-circle distance,
haversine, 3,958.8 mi. Agreement per tract: **both** · **OSM only** · **Overture only**.

**Density.** A tract is **urban-density** when Esri 2023 housing units (`TOTHU_CY`) per square mile of
**Census 2020 land area** (`AREALAND` ÷ 2,589,988.11) is **≥ 425** — the 2020 Census urban-area core
threshold, applied to tracts as an adaptation (the Census applies it to blocks); otherwise **low-density**.

**Pockets.** Urban-density whitespace tracts (under either register) that **share an edge** (≥ ~30 m of common
boundary — corners do not join) form one pocket. A low-density whitespace tract is **its own entry**, never
joined: large rural tracts touch across hundreds of square miles and would chain the desert into one region-
sized "pocket". The pocket's **agreement badge**: *both* (every tract both) · *OSM only* / *Overture only*
(every tract that class) · *mixed* (otherwise; the card shows the split).

**Rank metric — one, named, no weights.** **Households in the pocket's tracts that are whitespace under both
registers** (`hh_both`, Esri 2023 `TOTHH_CY`), ties broken by all households (`hh_union`). Pockets whitespace
in one register only have `hh_both = 0`, so they rank after every confirmed pocket — listed, badged, never
hidden.

**Card.** Rank numeral · pocket name (the incorporated city holding its largest-household tract's centroid,
else *"unincorporated, near <nearest city>"*) · county · `hh_both` · `hh_union` · tracts · agreement badge ·
density badge · *closest outlet to any tract centroid in the pocket*: OSM N mi, Overture N mi (each with its
brand or *"independent"* / *"unnamed outlet"*; equal distances break by outlet key, so the named outlet is stable run to run — e.g. a Chino Hills coffee tie at 2.7 mi) · nearest stand-in "ours" outlet (N mi, tagged *"stand-in"*) ·
tract median household income, min–max (Esri 2023, *"tract medians, not a pocket median"*) · `[pin]`.

**Header.** *"N urban-density pockets · X households beyond R mi of every <noun> outlet in either register
— Y of them under both. Z households (P %) are whitespace in one register only."* + *"Low-density ground:
M tracts · W households (listed singly)"*. `<noun>` is the format's plain word — **fast-food** (722513) or **coffee** (722515), never the NAICS label. Counts come from state, never hard-coded.

**Designed states.**

| State | Copy |
|---|---|
| No pocket under this reach | *"No urban-density pocket lies beyond 5 mi of every fast-food outlet in either register. Low-density ground: 47 tracts · 47,143 households (listed singly)."* |
| Agreement filter leaves nothing | *"No pocket is whitespace in both registers at 5 mi."* + "clear filters" |
| Tract with no households | `TOTHH_CY` 0 or null (3 tracts in the region): drawn hatched, never a pocket member, *"no households estimated (Esri 2023)"* |
| Tract with no income | `MEDHINC_CY` 0 or null (6 tracts): *"income not estimated"* — the range ignores it |
| Register extract stale or failed | The last good extract is served; the chip reads *"OSM extract as of <base> — refresh failed <time>; last good copy"* |
| Overture-only disagreement | Popup: *"This tract is whitespace in OpenStreetMap only. Overture lists an outlet 0.4 mi away. The registers differ in coverage and in time (OSM current to the minute; Overture monthly)."* |
| Customer file empty / invalid | *"Your unit file: load a CSV with lat/lon or a GeoJSON of points — held in this browser, never uploaded."* |
| Demand licence | About → Layer information: *"Esri Updated Demographics 2023 as republished by Cal OES. The item carries no licence text; its summary says an ArcGIS Online account is required for use, although the layer answers anonymously. Confirm your right to use it before you rely on it."* |

### 2.7 Capability sweep

| Capability | Where this design uses it — or why it does not |
|---|---|
| Rank cards (app-local `rank-cards`) | **The signature** — numerals, badges, pin; the rank order is the app |
| `map` + `mapControls` | One map; §2.4 |
| `legend` (interactive) | Register · vintage per entry; click hides a layer (the entry stays, struck through — filters, never fades), shift-click shows only that layer, Esc restores; the header counts never move. Per layer, not per class (built at MK.10) |
| `filter` | Format, reach, agreement, density chips |
| `table` | The pin tray (sortable) and the CSV preview |
| `upload` | The customer's own unit file replaces the stand-in — browser only |
| `button` + menu | Export ▾ (CSV · GeoJSON · PDF) |
| `theme-switch` | Light / dark; the basemap follows |
| `panel` (resizable, docked) | The rank panel (320–620 px) |
| `text` | Denominator line, footer, designed states, About |
| Processing (distance, adjacency) | In the domain module: haversine nearest-outlet, edge-sharing groups — no engine |
| Export / report | CSV + GeoJSON + one-page PDF (§5.7) |
| `setUrlParam` / deep link | `?format=&reach=&agreement=&density=&pocket=&pins=` |
| `search` tool | On (§2.4) — place names only |
| `kpi` / `gauge` | Not used — the header sentence carries the numbers with their denominators; a gauge implies a target |
| `chart` | Not used — the rank order is the chart; a histogram of pockets would compete with it |
| `views` / `autoPlay` / `splash` | Not used — one reading; the footer carries the caveat |
| `swipe` / `compare` / insets | Not used — the split screen is the territory app's; one map here |
| `carto` / `query` / `date-filter` / time slider | Not used — no time dimension; registers are one vintage each |
| `data-actions` / `share` / `bookmarks` | Not used — pin and Export are the actions; the deep link is the share |
| `measure` · `draw` · `locate` · `print` | Off (§2.4) |
| Routing / isochrones / drive time | **Not used** — straight-line only; no engine named in this release |
| Buffer / hexbin / hotspot / weighted overlay / suitability | **Never** — no weights, no score (a sibling's device) |
| Huff / gravity / footfall / forecast / share | **Never** — sector rule |
| Live polling / `StreamDataSource` | Not used — registers are extracted at build time; no live feed |
| `edit` · `updateRecord` · `@strata/auth-arcgis` | Not used — nothing to write back |
| Arcade | Not used — every renderer is field-based |
| Ask (AI) | Off in this release |
| **i18n / bilingual** | **Deliberately not used: English-only product decision** |

### 2.8 New-widget blocks — each ships with its fallback

1. **`rank-cards`** — a ranked card list with rank numerals, two badge slots, a pin toggle, `+N more`, keyboard
   navigation and adopt/release on click. Props `{ rows, rankField, badges: ["agreement", "density"], pinKey }`.
   Emits `rowSelect`, `recordsChange` (pins). **Fallback:** `table` sorted by `hh_both` (loses numerals and
   pin) — the vanilla build implements the cards app-locally.

## 3. Data sources

Six bound layers plus two build-time register extracts, all keyless. Every ArcGIS layer answered with CORS for
`Origin: http://localhost:8130` on 2026-10-29 (§4), so `server.mjs` opens no sockets of its own; the two
registers are **extracted at build time** (Overpass answered 502 "at capacity" before every served query and
took 33–45 s; Overture is a 60–80 s DuckDB read of S3 Parquet) and served from `app/data/`. "OID" is what each
service declares — never assumed. Every ArcGIS query asks `outSR=4326`.

| # | Role (layer id) | Authority | URL | Fields bound | Vintage | Empty state | Traps |
|---|---|---|---|---|---|---|---|
| D1 | **Register 1 — OSM outlets** (`osm-outlets`), the current register | OpenStreetMap contributors (ODbL 1.0), via the Overpass API | `POST https://overpass-api.de/api/interpreter` — `[out:json][timeout:180];nwr["amenity"="fast_food"](33.35,-117.90,35.89,-114.03);out tags center;` (and `"cafe"`) → `app/data/osm-<tag>.json` | `type` `id` `lat`/`lon` or `center` · tags `name` `brand` `brand:wikidata` `operator` `cuisine` · key `osm:<type>/<id>` | `osm3s.timestamp_osm_base` of the extract (2026-10-29T07:26:25Z fast food; 07:27:27Z cafe) | `elements: []` (HTTP 200) ⇒ designed state | T1 T2 T3 |
| D2 | **Register 2 — Overture outlets** (`ovt-outlets`), the wide register | Overture Maps Foundation, places theme (row sources CDLA-Permissive-2.0 / CC0-1.0 / Apache-2.0) | `s3://overturemaps-us-west-2/release/2026-10-21.0/theme=places/type=place/*` (anonymous, region `us-west-2`), bbox pushdown on `bbox.xmin/ymin` → `app/data/overture-<format>.csv` | `id` `taxonomy.primary` `names.primary` `brand.names.primary` `operating_status` `confidence` `geometry` → `lon` `lat` · key `ovt:<id>` | release `2026-10-21.0` (newest in the bucket listing 2026-10-29) | zero rows ⇒ designed state | T4 T5 |
| D3 | **Tracts — demand** (`tracts`) | Cal OES (republishing Esri Updated Demographics 2023 by tract) | `https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/CA_CensusTracts_2023/FeatureServer/0` `where COUNTY_NAME IN ('Riverside County','San Bernardino County')` `returnCentroid=true` | `ID` (= Census 2020 GEOID) `NAME` `COUNTY_NAME` `TOTHH_CY` `TOTHU_CY` `MEDHINC_CY` · OID `OBJECTID` · polygon · sr 3857 · `maxRecordCount 2000` | values Esri 2023 (data edit 2023-10-30); geometry Census 2020 tracts | — | T6 T7 T8 |
| D4 | **Tract land area** (no layer; joined into D3) | U.S. Census Bureau, TIGERweb | `https://tigerweb.geo.census.gov/arcgis/rest/services/TIGERweb/Tracts_Blocks/MapServer/10` `where STATE='06' AND COUNTY IN ('065','071')` | `GEOID` `AREALAND` · OID `OBJECTID` (from `returnIdsOnly`) · `maxRecordCount 100000` | Census 2020 (parent group "Census 2020") | — | T9 T10 |
| D5 | **Counties** (`counties`) | California Department of Technology (Geoportal) | `https://services.gis.ca.gov/arcgis/rest/services/Boundaries/CA_Counties/FeatureServer/0` `where County IN ('Riverside','San Bernardino')` | `County` `FIPS` · OID `OBJECTID` · `maxRecordCount 1000` | static | — | T11 |
| D6 | **Cities** (`cities`) — pocket names and frame | CAL FIRE (Board of Equalization boundaries) | `https://services1.arcgis.com/jUJYIo9tSA7EHvfZ/arcgis/rest/services/California_Incorporated_City_Boundaries/FeatureServer/0` `where COUNTY IN ('Riverside','San Bernardino')` | `CITY` `COUNTY` · OID `OBJECTID` | data edit 2025-02-26 | outside every city ⇒ *"unincorporated, near <city>"* | T12 |
| S | **Stand-in "ours"** (`ours`) | D1, filtered | D1 rows with `brand:wikidata=Q1183818` — **153** in the buffered extract, 111 inside the two counties; every `brand=Del Taco` row carries the id. A brand-*or-name* match gives 155: the 2 extras are name-only rows with no brand tags, excluded | as D1 | as D1 | replaced by the customer's file | T13 |

**Proprietary lane (the customer's own).** The customer's unit file (CSV with `lat`/`lon`, or GeoJSON points)
loads in the browser through `upload` and replaces S. It is never sent anywhere; no geocoder is injected.

**Not bound, and why.** The Cal OES SafeGraph restaurant register (NAICS 722513, spring-2020 extract): its
published licence is non-commercial and this is a commercial demo — About names it as excluded for licence.
The Living Atlas ACS tract layers (households `B25009_001E`, income `B19049_001E`, ACS 2019-2023): Esri Master
License Agreement, 50 rows per page, marked "(Retiring)" — no cleaner than D3. The Census Data API (ACS):
keyed. OSRM public demo: a drive-time reach would need precomputation and an engine named on screen; not in
this release.

## 4. Verify — commands and literal responses

Probed **2026-10-29 07:24–07:28Z** (10:24–10:28 local) by Node 22 `fetch` with `Origin: http://localhost:8130`
and `User-Agent: strata-mk06-probe/1.0`, and by DuckDB 1.5.3 (`httpfs`, `spatial`, anonymous S3). For each
ArcGIS layer: `?f=json`, `returnIdsOnly`, `returnCountOnly` with the bound `where`, an empty `where 1=0`, then a
paged `query` (`orderByFields=OBJECTID`, `outSR=4326`); for D3 and D6 the item (`/sharing/rest/content/items/
<serviceItemId>?f=json`). Earlier passes of the same layers (2026-10-28 16:05 and 2026-10-29 09:57 local) gave
the same counts.

### 4.1 D3 — tracts (demand)

```
### tracts  2026-10-29T07:24:51.820Z
URL https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/CA_CensusTracts_2023/FeatureServer/0
name "CA_CensusTracts_2023" · HTTP 200 · 1015 ms · ACAO * · objectIdField OBJECTID · returnIdsOnly objectIdFieldName OBJECTID · maxRecordCount 2000 · geometryType esriGeometryPolygon · sr 3857 · lastEditDate 2023-10-30T17:35:45.960Z · copyright "" · serviceItemId 4888452834874b5db31ef2376bda2989
where COUNTY_NAME IN ('Riverside County','San Bernardino County') → count 984 · ids 984 · empty where 1=0 → features 0 error none
paged 2000/page, orderBy OBJECTID, outSR=4326 → 984 rows in 1 page(s)
Σ TOTHH_CY 1466026 · centroid 984 · TOTHH_CY 0/null 3 · MEDHINC_CY 0/null 6
sample {"OBJECTID":2332,"ID":"06071008901","NAME":"89.01","COUNTY_NAME":"San Bernardino County","TOTHH_CY":811,"MEDHINC_CY":48482,"TOTPOP_CY":1920} centroid {"x":-117.27615,"y":35.5378}
item 4888452834874b5db31ef2376bda2989: title "CA_CensusTracts_2023" · owner Hans.Frederiksen@CalOES.ca.gov_CalEMA · access public · modified 2023-10-30T17:35:57.000Z · licenseInfo "" · accessInformation "" · snippet "This layer shows a subset of popular demographic variables from Esri's Updated Demographics 2023 vintage. This is shown by tract boundaries. ArcGIS Online accou"
snippet: This layer shows a subset of popular demographic variables from Esri's Updated Demographics 2023 vintage. This is shown by tract boundaries. ArcGIS Online account required for use.
desc:
tags ['Census', 'Census Tracts 2023']
hu rows 984 {"ID":"06071008901","TOTHU_CY":1151,"TOTHH_CY":811}
```

**T6** the licence text is blank and the summary says an ArcGIS Online account is required, while the layer
answers anonymously — state it (§2.6), never claim a licence. **T7** 3 tracts have no households and 6 no
income — designed states. **T8** `maxRecordCount 2000`: the region fits one page (984), but page with
`resultOffset` and assert `count` anyway; the statewide layer is 9,107.

### 4.2 D4 — TIGERweb Census 2020 tracts (vintage + land area)

```
### tiger  2026-10-29T07:25:23.418Z
URL https://tigerweb.geo.census.gov/arcgis/rest/services/TIGERweb/Tracts_Blocks/MapServer/10
name "Census Tracts" · HTTP 200 · 1269 ms · ACAO http://localhost:8130 · objectIdField undefined · returnIdsOnly objectIdFieldName OBJECTID · maxRecordCount 100000 · geometryType esriGeometryPolygon · sr 3857 · lastEditDate null · copyright "Source: U.S. Census Bureau" · serviceItemId -
where STATE='06' AND COUNTY IN ('065','071') → count 984 · ids 984 · empty where 1=0 → features 0 error none
paged 2000/page, orderBy OBJECTID, outSR=4326 → 984 rows in 1 page(s)
sample {"OBJECTID":119,"GEOID":"06071000819","COUNTY":"071","TRACT":"000819","CENTLAT":"+34.1262202","CENTLON":"-117.6325862"}
Cal OES ID in TIGERweb Census 2020 GEOID: 984 of 984
tiger area rows 984
```

**T9** the layer JSON has **no `objectIdField`**; `returnIdsOnly` says `OBJECTID` — read it from there.
**T10** TIGERweb group layers are renumbered when a vintage arrives: `/10` sits under the "Census 2020" group
today (2026-10-28: `/4` BAS 2026 · `/7` ACS 2025 · `/10` Census 2020) — assert the parent group name at build.

### 4.3 D5 / D6 — frames

```
### counties  2026-10-29T07:25:42.684Z
URL https://services.gis.ca.gov/arcgis/rest/services/Boundaries/CA_Counties/FeatureServer/0
name "CA_Counties" · HTTP 200 · 1889 ms · ACAO http://localhost:8130 · objectIdField OBJECTID · returnIdsOnly objectIdFieldName OBJECTID · maxRecordCount 1000 · geometryType esriGeometryPolygon · sr 3857 · lastEditDate null · copyright "" · serviceItemId -
where County IN ('Riverside','San Bernardino') → count 2 · ids 2 · empty where 1=0 → features 0 error none
paged 1000/page, orderBy OBJECTID, outSR=4326 → 2 rows in 1 page(s)
sample {"OBJECTID":49,"County":"San Bernardino","FIPS":"071"}
### cities  2026-10-29T07:25:44.760Z
URL https://services1.arcgis.com/jUJYIo9tSA7EHvfZ/arcgis/rest/services/California_Incorporated_City_Boundaries/FeatureServer/0
name "City Boundaries" · HTTP 200 · 692 ms · ACAO * · objectIdField OBJECTID · returnIdsOnly objectIdFieldName OBJECTID · maxRecordCount 2000 · geometryType esriGeometryPolygon · sr 3857 · lastEditDate 2025-02-26T16:55:00.756Z · copyright "Board of Equalization" · serviceItemId 1925b9b9f68140aaa59f4e062163f032
where COUNTY IN ('Riverside','San Bernardino') → count 52 · ids 52 · empty where 1=0 → features 0 error none
paged 2000/page, orderBy OBJECTID, outSR=4326 → 52 rows in 1 page(s)
sample {"OBJECTID":1,"CITY":"Adelanto","COUNTY":"San Bernardino"}
item 1925b9b9f68140aaa59f4e062163f032: title "California Incorporated City Boundaries" · owner prefire.calfire · access public · modified 2026-07-10T21:45:03.000Z · licenseInfo "DISCLAIMER: The State of California and the Department of Forestry and Fire Protection make no representations or warranties regarding the accuracy of data or maps. The user will not seek to hold the " · accessInformation "Board of Equalization" · snippet "California Incorporated Cities (with standard hatched symbology).  Hosted on AGOL."
```

**T11** the county name column is `County` (mixed case, no " County" suffix) while D3's is `COUNTY_NAME`
("Riverside County") — two spellings of one key. **T12** the city layer excludes unincorporated territory: a
point in no city is "unincorporated", never a gap.

### 4.4 D1 — OpenStreetMap via Overpass

```
two-county area (Riverside County + San Bernardino County, admin_level 6), out tags center:
fast_food HTTP 502 ms 716 at 2026-10-29T07:24:25.349Z # 502 Gateway Timeout This Overpass API server is currently at capacity. All query worker
fast_food HTTP 200 ms 45273 acao * at 2026-10-29T07:24:29.086Z base 2026-10-29T07:23:19Z els=2211 · brand:wikidata 1719 (77.7 %) · no name/brand/operator 60
cafe HTTP 502 ms 456 at 2026-10-29T07:25:15.570Z # 502 Gateway Timeout This Overpass API server is currently at capacity. All query worker
cafe HTTP 200 ms 32754 acao * at 2026-10-29T07:25:19.030Z base 2026-10-29T07:24:20Z els=527 · brand:wikidata 271 (51.4 %) · no name/brand/operator 10
buffered bbox (33.35,-117.90,35.89,-114.03), out tags center — the build extract:
fast_food HTTP 502 ms 636 at 2026-10-29T07:27:02.002Z # 502 Gateway Timeout This Overpass API server is currently at capacity. All query worker
fast_food HTTP 502 ms 320 at 2026-10-29T07:27:05.655Z # 502 Gateway Timeout This Overpass API server is currently at capacity. All query worker
fast_food HTTP 200 ms 35994 acao * at 2026-10-29T07:27:11.984Z base 2026-10-29T07:26:25Z els=3587 · brand:wikidata 2764 (77.1 %) · no name/brand/operator 80
cafe HTTP 200 ms 45021 acao * at 2026-10-29T07:27:48.965Z base 2026-10-29T07:27:27Z els=1076 · brand:wikidata 516 (48.0 %) · no name/brand/operator 20
stand-in: brand=Del Taco in the buffered extract 155 · brand:wikidata Q1183818 on 153
```

(Corrected at MK.10: the "155" line above matched **brand or name** — the 2 extras are name-only rows; `brand=Del Taco` alone is 153, all with the id. The live suite prints both: *brand/name 155 · brand:wikidata 153*.) The shipped `app/data/` extract was re-run at build (MK.07) with `timestamp_osm_base` **2026-10-29T08:00:11Z**; every count above (3,587 · 1,076 · 2,211 · 527) is identical, so the §2.1 skeleton's "07:26Z" is the recipe-time base and the app shows 08:00:11Z.

Two-county fast food **2,211** — identical on 2026-10-28 13:13Z and 2026-10-29 07:03Z. **T1** 502 "at
capacity" before a served query, every time: back off 3 · 6 · 12 · 24 · 48 s and extract at build time,
never at page load; keep the last good extract (SR: a failed fetch keeps the last good copy and says so).
**T2** ways and relations carry no `lat`/`lon` — use `out center` and read `center`. **T3** 60 fast-food
outlets have no name, brand or operator — each gets a unique key, never a shared "unknown" chain.

### 4.5 D2 — Overture places `2026-10-21.0`

```
DuckDB 1.5.3 release 2026-10-21.0 N1 bbox -117.75,33.40 -> -114.13,35.81 · 80 s
   (taxonomy.primary, all, not permanently_closed, brand name present)
   ('fast_food_restaurant', 2021, 1979, 1231)
   ('coffee_shop', 1161, 1115, 516)
   ('ice_cream_shop', 548, 521, 188)
   ('cafe', 420, 397, 40)
   ('donut_shop', 394, 381, 71)
   ('smoothie_juice_bar', 376, 356, 147)
   ('bagel_shop', 58, 56, 23)
   ('tea_room', 49, 42, 0)
DuckDB 1.5.3 release 2026-10-21.0 buffered bbox -117.90,33.35 -> -114.03,35.89 · 59 s
   ('fast_food_restaurant', 2500, 2438, 1515)
   ('coffee_shop', 1635, 1565, 720)
   ('cafe', 637, 597, 70)
in the two counties (point in the D5 polygons), not permanently closed:
   fast_food_restaurant 1685 · coffee_shop + cafe 1133
```

**T4** the category column is `taxonomy.primary` (the old `categories` column is gone — "Binder Error:
Referenced table "categories" not found!" on 2026-10-28). **T5** `brand.wikidata` is ~1 % filled — key
Overture brands on the brand name; and `operating_status` is null on ~30 % of rows, so filter on
`≠ permanently_closed`, not `= open`.

### 4.6 The computed reading — whitespace and pockets (the headline numbers)

The domain module's own algorithm (§2.6), run against the extracts above (Python 3.12 + shapely 2.1.2; the
build ports it to `whitespace.mjs` and the live suite asserts the same numbers):

```
tracts 984 · households 1,466,026 · rook adjacency pairs 2662
urban-density (TOTHU_CY / TIGER Census-2020 AREALAND >= 425 housing units per sq mi): 767 tracts 1,171,837 hh · below 217 / 294,189
stand-in 'Del Taco' (OSM brand, buffered extract) 155

== qsr: OSM amenity=fast_food 3587 buffered / 2211 in counties · base 2026-10-29T07:26:25Z · Overture fast_food_restaurant (not permanently_closed) 2438 / 1685
  1 mi · tracts OSM 356/532,948 hh · Overture 327/497,604 · both 299/448,642 · OSM only 57/84,306 · Overture only 28/48,962
     pockets 259: urban-density 73 pockets / 198 tracts / 322,832 hh, 206,717 under both · badge both 32 · mixed 21 · OSM only 13 · Overture only 7 · largest 17 tracts
     low-density (single tracts) 186 / 259,078 hh, 241,925 under both
     #1 Lake Elsinore (Riverside) · 14 tr · 20,925 both / 30,911 hh · mixed · OSM 0.8 mi · Ovt 0.4 mi · stand-in 1.1 mi · inc $55,176–$125,219
     #2 Chino (San Bernardino) · 17 tr · 17,496 both / 32,081 hh · mixed · OSM 0.7 mi · Ovt 0.4 mi · stand-in 1.1 mi · inc $72,847–$135,590
     #3 Apple Valley (San Bernardino) · 10 tr · 16,039 both / 17,737 hh · mixed · OSM 1.1 mi · Ovt 0.4 mi · stand-in 1.3 mi · inc $46,067–$101,049
     #4 Palm Desert (Riverside) · 11 tr · 15,227 both / 19,680 hh · mixed · OSM 1.0 mi · Ovt 0.6 mi · stand-in 1.3 mi · inc $52,187–$112,431
     #5 unincorporated, near Menifee (Riverside) · 5 tr · 12,038 both / 12,038 hh · both · OSM 1.4 mi · Ovt 1.3 mi · stand-in 1.7 mi* · inc $113,918–$123,327
     #6 Apple Valley (San Bernardino) · 7 tr · 7,901 both / 11,690 hh · mixed · OSM 1.0 mi · Ovt 0.9 mi · stand-in 1.0 mi · inc $45,846–$159,214
     #7 Temecula (Riverside) · 4 tr · 7,101 both / 7,101 hh · both · OSM 1.1 mi · Ovt 1.1 mi · stand-in 1.8 mi · inc $103,782–$127,832
     #8 Rancho Cucamonga (San Bernardino) · 5 tr · 6,611 both / 7,905 hh · mixed · OSM 1.3 mi · Ovt 0.3 mi · stand-in 1.5 mi · inc $143,107–$200,001
     #9 unincorporated, near Riverside (Riverside) · 3 tr · 6,312 both / 6,312 hh · both · OSM 1.0 mi · Ovt 1.0 mi · stand-in 1.1 mi · inc $80,764–$93,268
     #10 unincorporated, near Menifee (Riverside) · 2 tr · 5,548 both / 5,548 hh · both · OSM 1.1 mi · Ovt 1.1 mi · stand-in 1.4 mi · inc $69,493–$121,195
     … +63 more urban-density pockets
     (* corrected at MK.10: the Python run used the name-match stand-in (155); with the id filter (153) #5's nearest stand-in is 1.68 mi. Every other figure unchanged — re-computed in JS on app/data.)
  2 mi · tracts OSM 148/207,951 hh · Overture 144/196,862 · both 131/179,558 · OSM only 17/28,393 · Overture only 13/17,304
     pockets 155: urban-density 15 pockets / 21 tracts / 32,670 hh, 12,740 under both · badge both 6 · mixed 2 · OSM only 5 · Overture only 2 · largest 4 tracts
     low-density (single tracts) 140 / 192,585 hh, 166,818 under both
  3 mi · tracts OSM 93/119,752 hh · Overture 87/113,285 · both 76/96,548 · OSM only 17/23,204 · Overture only 11/16,737
     pockets 102: urban-density 7 pockets / 9 tracts / 13,051 hh, 1,149 under both · badge both 1 · mixed 0 · OSM only 4 · Overture only 2 · largest 2 tracts
     low-density (single tracts) 95 / 123,438 hh, 95,399 under both
  5 mi · tracts OSM 44/45,389 hh · Overture 45/46,129 · both 40/40,365 · OSM only 4/5,024 · Overture only 5/5,764
     pockets 49: urban-density 2 pockets / 2 tracts / 4,010 hh, 0 under both · badge both 0 · mixed 0 · OSM only 2 · Overture only 0 · largest 1 tracts
     low-density (single tracts) 47 / 47,143 hh, 40,365 under both

== coffee: OSM amenity=cafe 1076 buffered / 527 in counties · base 2026-10-29T07:27:27Z · Overture coffee_shop+cafe (not permanently_closed) 2162 / 1133
  1 mi · tracts OSM 519/759,907 hh · Overture 354/527,576 · both 346/517,302 · OSM only 173/242,605 · Overture only 8/10,274
     pockets 264: urban-density 68 pockets / 331 tracts / 500,448 hh, 260,388 under both · badge both 17 · mixed 29 · OSM only 21 · Overture only 1 · largest 31 tracts
     low-density (single tracts) 196 / 269,733 hh, 256,914 under both
  2 mi · tracts OSM 207/299,391 hh · Overture 124/173,240 · both 121/169,148 · OSM only 86/130,243 · Overture only 3/4,092
     pockets 185: urban-density 39 pockets / 64 tracts / 101,410 hh, 18,475 under both · badge both 7 · mixed 3 · OSM only 29 · Overture only 0 · largest 8 tracts
     low-density (single tracts) 146 / 202,073 hh, 150,673 under both
  3 mi · tracts OSM 111/143,336 hh · Overture 74/86,082 · both 71/82,781 · OSM only 40/60,555 · Overture only 3/3,301
     pockets 108: urban-density 8 pockets / 14 tracts / 20,943 hh, 1,555 under both · badge both 1 · mixed 0 · OSM only 7 · Overture only 0 · largest 5 tracts
  5 mi · tracts OSM 49/51,256 hh · Overture 29/26,834 · both 29/26,834 · OSM only 20/24,422 · Overture only 0/0
     pockets 49: urban-density 2 pockets / 2 tracts / 4,010 hh, 0 under both · badge both 0 · mixed 0 · OSM only 2 · Overture only 0 · largest 1 tracts
     low-density (single tracts) 47 / 47,246 hh, 26,834 under both
```

Earlier, ungrouped and with an in-county-only OSM register (2026-10-29 07:03Z), the 3 mi test gave 94 tracts /
120,369 households under OSM; the buffered extract gives **93 / 119,752** — one edge tract is served from across
the county line (**T14**). The first grouping attempt (corner-touching, every density) produced one 85-tract
"pocket" at 3 mi and one of 331 tracts at 1 mi (**T15**) — hence the edge-sharing, urban-density-only rule.

**T13** a name match finds 155 "Del Taco" rows, but 2 are name-only rows with no `brand` / `brand:wikidata` — filter on the id (153), not the name, and say so; the two filters move pocket #5's stand-in distance (1.4 vs 1.7 mi).
**T14** extract the registers beyond the region's edge, or edge tracts read as whitespace. **T15** contiguity
over low-density tracts chains the desert.

**The density threshold, read.** Federal Register, *Urban Area Criteria for the 2020 Census — Final
Criteria*, 87 FR 16706 (2022-03-24), read 2026-10-29 on govinfo.gov: the Census Bureau uses "425 housing units
per square mile (HPSM) to identify the initial core of urban block agglomerations"; an urban area must
"encompass at least 2,000 housing units or at least 5,000 persons" (p. 16711).

## 5. Build steps — the house vanilla pattern

The house pattern of `strata/docs/guide/building-apps.md` §1 — no bundler, no npm dependencies, MapLibre from
a CDN, the map controls vendored. Port **8130** (the app's server); nothing else listens.

### 5.0 Guided wizard — the answers that set the defaults

| Question | Default |
|---|---|
| Region | Riverside + San Bernardino counties (FIPS 065, 071) |
| Format | Limited-service · NAICS 722513 |
| Reach | 1 mi (straight-line) |
| "Ours" | the stand-in brand (S) until a file is loaded |
| Theme | light; basemap `vt-gray` / `vt-gray-dark` |

### 5.1 Prerequisites and vendoring

Node 22 (Node 20.20 works for every suite, but `drive.mjs` then needs `node --experimental-websocket`) · Python 3.12 with `duckdb` 1.5.x (the Overture extract only). Vendor the controls:
`node strata/packages/map-controls/scripts/vendor.mjs <app>/map-controls` (version 1.0.4), then
`node <app>/map-controls/check-drift.mjs` → **OK**.

### 5.2 Extract the registers (build time, `build-registers.mjs` + `build-overture.py`)

1. Overpass: the two queries in §3 D1 (`fast_food`, `cafe`) with `User-Agent` set and backoff 3·6·12·24·48 s
   on 502/504; write `data/osm-fast_food.json`, `data/osm-cafe.json`; record `timestamp_osm_base`. A failed
   run keeps the previous files and exits non-zero.
2. Overture: list `release/` and take the newest prefix; DuckDB query of §3 D2 for the buffered bbox and the
   six categories of §2.6; write `data/overture-qsr.csv`, `data/overture-coffee.csv` with `release`.
3. ArcGIS: page D3 (with `returnCentroid=true`), D4, D5, D6 into `data/*.json` (GeoJSON, EPSG:4326, the OID
   read from `returnIdsOnly`); assert `count` per layer and D4's parent group "Census 2020".
4. Write `data/manifest.json`: every file's source URL, fetch time, vintage, row count.

### 5.3 Files

```
app/
  index.html               shell, theme tokens, the inline module
  whitespace.mjs           the domain: crosswalk, haversine nearest, density, edge-sharing groups, rank, tray, exports — DOM-free, net injectable
  layers.mjs               the map spec as ESRI Web Map JSON (drawingInfo per §2.3), Esri→GeoJSON, LayerDescriptors
  server.mjs               zero-dependency static server on :8130
  build-registers.mjs      §5.2 steps 1, 3, 4
  build-overture.py        §5.2 step 2
  data/                    the extracts + manifest.json (generated, never hand-edited)
  map-controls/            VENDORED @strata/map-controls 1.0.4
  test-whitespace.mjs      LIVE suite
  test-render.mjs          OFFLINE suite
  drive.mjs                BROWSER suite (headless Chrome over CDP)
  README.md · shots/
```

### 5.4 `whitespace.mjs` — the domain

Exports `computePockets({ tracts, osm, overture, reachMi, densityMin: 425 })` → `{ pockets, lowDensity,
header }`; `nearest(points, outlets)`; `adjacency(tracts)` (edge-sharing, ≥ 3e-4° of common boundary,
precomputed once at load); `brandKey(outlet)` (SR brand rule); `trayTotals(pins)`; `toCsv`, `toGeoJSON`,
`pdfModel`. Every figure object carries `register`, `filter`, `method`, `vintage` (SR denominator rule).
Pocket ids are stable: `<format>-<reach>-<smallest tract GEOID in the pocket>`.

### 5.5 `layers.mjs` — the map spec

`operationalLayers` (top first): `ours` (S) · `osm-outlets` · `ovt-outlets` · `pockets` (dissolved per
pocket, client-side) · `low-density` · `tracts` (class breaks on `TOTHH_CY`, 5 quantiles) · `cities` ·
`counties`; each a `FeatureCollection` layer with genuine ESRI `drawingInfo` (`esriSMSCircle`,
`esriSMSDiamond`, `esriSFSSolid` at alpha 60) and `popupInfo` (pocket popup = the card's fields; outlet popup
= brand · key · register · vintage · *"independent"* / *"unnamed outlet"*). `baseMap` = `vt-gray`;
`initialState.viewpoint` = the two counties' extent.

### 5.6 The rank panel and the tray

Cards render from `computePockets` state, `+N more` after 25 (expands in steps of 25, never silently). Pins
are kept in `sessionStorage` under `mk-cw-pins` (wrapped in try/catch) and in the deep link; the tray title
says *"local — not shared"*.

### 5.7 The export

**CSV** (UTF-8 with BOM) — first row two cells: *"Draft for the real-estate committee — not a site recommendation, not a forecast, not a
market measurement, not a franchise territory of record"* , *local — not shared*; columns `rank,pocket_id,name,county,density,
agreement,tracts,hh_both,hh_union,osm_nearest_mi,osm_nearest_key,overture_nearest_mi,overture_nearest_key,
nearest_ours_mi (stand-in: Del Taco, OSM),income_min,income_max,register_osm_base,overture_release,
filter_osm,filter_overture,reach_mi,method,density_rule,tract_vintage,demand_vintage`. **GeoJSON** — the
pinned pockets' tracts with the same properties. **PDF** (one page) — map snapshot, the tray table, the method
box (crosswalk, test, density rule, vintages, the demand-licence note), the footer line and *"Your file stays
on this machine"*.

### 5.8 Local state

Format, reach, chips, pins, the loaded unit file: **local — not shared**, never written anywhere but the
browser; the unit file lives in memory only and is gone on reload.

### 5.9 Run

`node build-registers.mjs && python -I build-overture.py && node server.mjs` → `http://localhost:8130/` (a busy port steps up to 8138; 8139 stays spare).
Suites: `node test-whitespace.mjs` (live) · `node test-render.mjs` (offline) · with the server up,
`CDP_PORT=9130 node drive.mjs 8130` (browser; P3: app port + 1000). Screenshots are taken with CDP
`Page.captureScreenshot` — Chrome's `--screenshot` flag paints before the map loads and gives a blank map.

## 6. Verify the app

| Suite | What it proves (floor; the shipped bar is the guide's) |
|---|---|
| **Live** `test-whitespace.mjs` | Every §4 contract re-probed: counts (984 tracts · 2 counties · 52 cities · OSM ≥ 2,000 two-county fast food), OID read from `returnIdsOnly`, D4 parent "Census 2020", Overture `taxonomy.primary` present; 984/984 GEOID join; the §4.6 numbers recomputed from the build extracts (73 · 322,832 · 206,717 at 1 mi; 76 · 96,548 / 75 low-density at 3 mi) — a moved register turns it red on purpose |
| **Offline** `test-render.mjs` | The shipped module against a DOM + MapLibre stub and a 12-tract synthetic fixture: haversine to 0.01 mi; a corner-touching pair does **not** join; a low-density tract never joins; agreement classes; rank order by `hh_both`; `+N more`; unique keys for unnamed outlets (SR brand rule); every figure carries `register/filter/vintage`; CSV first row and columns; designed states |
| **Browser** `drive.mjs` | First paint with real data; `runMapControlsConformance({ tools: { search: true }, expect: { minLayers: 8, scale: { units: "imperial" } } })`; Esc order popup → tool → drawer → legend filter → Export menu → release card → clear chips → tray (pins kept); legend click / shift-click / Esc by real pointer and key events; rank panel and drawer resize by drag and arrow keys; light ↔ dark swaps `vt-gray` ↔ `vt-gray-dark`, an explicit pick outranks it; contrast pairs re-measured ≥ 4.5:1; **no request to OpenFreeMap**; a loaded unit file produces **zero** outbound requests carrying its rows (request log); footer and export titles asserted |

**Sector checks.** The denominator chip text on every card · the stand-in tag on layer, legend and column ·
"Your file stays on this machine" visible · footer never dismissible · no `Huff`/`footfall`/`forecast`/
`share` in any rendered figure label · no brand image assets.

**Demo path (browser, scripted).** (1) open → header reads the §2 moment-1 state, legend shows both registers
with vintages, stand-in ringed; (2) the header reads *"73 urban-density pockets · 322,832 households … 206,717
of them under both … 116,115 (36 %) in one register only"*; chip **both** → 32 cards; reach **3 mi** → the
*"75 of them low-density"* sentence; (3) back to 1 mi, pin #1, #2, #5 → tray *"3 pockets · 36 tracts ·
50,459 households under both"*; Export → the three files exist and carry the title. Screenshots of each moment
in light and dark are **looked at** before the gate.

**Verified at MK.10 (2026-10-29, 14:06–14:20 local).** **1,073 assertions green**: live `test-whitespace.mjs`
**163/0** (D3 984 · D4 parent "Census 2020" · counties 2 · cities 52; Overpass fast_food 3,587 / cafe 1,076 =
the extract, base 11:05:51Z, after 502s; Overture 2026-10-21.0 still newest; §4.6 exact) · offline
`test-render.mjs` **709/0** · browser `drive.mjs` **201/0** with `runMapControlsConformance` **25/0**;
`check-drift` **OK** 1.0.4 (40 files). No OpenFreeMap request, console clean, no network blip. Screenshots looked
at: `basemap-gallery` (Follow the theme + Recommended, `vt-gray` ticked), `demo-1-orient-legend`,
`demo-2-card-1-selected-dark`, `demo-3-tray`, `phone-tray`. Self-containment: the build read no `.private` file
except `data_sources_*.md`; the runtime never reads a `.private` path (offline asserts it). Silhouette = the
`ranked-list` of `ALLOCATION.md`; the first screen's header is the §2 purpose sentence.
**Honest limits.** At region zoom the stand-in rings and outlet marks are dense (they separate from z 9). MapLibre's
expanded attribution stays light in dark mode. The legend filters whole layers, not single classes. Distances are
straight-line. The demand-layer licence is unconfirmed and labelled. **Unverified:** Firefox/Safari, a printed PDF.

## 7. Harvest — gaps into `strata/docs/troubleshooting.md`

- **Edge effect** — a whitespace test needs the register extracted beyond the region (T14).
- **Rural chaining** — contiguity over low-density tracts makes one region-sized pocket; group urban-density
  tracts by shared edge only (T15).
- **Snippet vs access** — a public layer whose summary says an account is required (T6): read the item, state
  the licence status.
- **TIGERweb `/10` without `objectIdField`** (T9) — read the OID from `returnIdsOnly`.
- **Library gap** — no rank-card widget with numerals, badges and pin (§2.8); the vanilla build implements it.

## 8. Sources

Every source below is (or, after the next inventory merge, will be) recorded in
`.private/data_sources/data_sources_ca.md` or `data_sources_national.md`:

- D1 OpenStreetMap via Overpass — `data_sources_ca.md` § "OpenStreetMap via Overpass — marketing categories"
  and § "OpenStreetMap `amenity=cafe` — Riverside + San Bernardino".
- D2 Overture Maps places `2026-10-21.0` — `data_sources_national.md` § "Overture Maps places 2026-10-21.0".
- D3 Cal OES `CA_CensusTracts_2023` — `data_sources_ca.md` § "Marketing — Catchment & Market Share — [MKT]"
  (Demand base).
- D4 TIGERweb Census 2020 tracts `/10` — `data_sources_ca.md` § "TIGERweb Census 2020 tracts (/10) — AREALAND
  for density" and § "TIGERweb Tracts_Blocks — group renumbering".
- D5 CA Counties, D6 CA Incorporated City Boundaries — `data_sources_ca.md` § "Marketing — Catchment & Market
  Share — [MKT]" (Catchment frame).
- Not bound: Cal OES Restaurants (SafeGraph 2020) — `data_sources_ca.md` § "Cal OES Restaurants (SafeGraph
  2020)"; Census API — `data_sources_national.md` § "Census API (ACS 5-year, CBP)".
- Standards read 2026-10-29: NAICS 2022 722513 / 722515 (naics.com) · Census Geography Program glossary
  (census tract) · 87 FR 16706, *Urban Area Criteria for the 2020 Census — Final Criteria* (govinfo.gov) ·
  California Attorney General, CCPA page (updated 2026-08-28).
- Benchmarks read 2026-10-29: as listed in §1.2.
- Build and design: `recipes/README.md` · `recipes/COMPONENT-MANIFEST.md` §3b, §6c ·
  `strata/docs/guide/app-design.md` · `strata/docs/guide/building-apps.md` ·
  `strata/docs/guide/map-controls.md` · `strata/docs/troubleshooting.md`.
