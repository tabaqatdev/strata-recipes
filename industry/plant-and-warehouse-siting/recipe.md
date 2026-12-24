# Recipe — Plant & Warehouse Siting (Industry)

> **State: RECIPE COMPLETE (§1 2026-11-12 Step 3a · §2–§8 2026-11-12 Step 3b).**
> Market US-California · English only · read-only · house vanilla pattern · port 8140. No old recipe exists,
> so nothing is salvaged. **Self-contained:** builds with `strata/`, `recipes/`, `WebMaps/`, `.claude/` and
> `.private/data_sources/data_sources_*.md` only.

**Template:** `compare-swipe` — one map with a draggable swipe divider (not two panes).

**Published brief** (category "Industry"): "Where to build next: land, access, utilities, labour and
hazard" · Standard: Site selection practice.

---

## 1. Study — the business, the decision, the number only this app gives

### 1.0 The one business question

> **For one candidate site and one logistics or industrial use, how much of the site can hold a truck
> loading bay at the distance California's logistics-use statute sets from every sensitive receptor's
> property line, how far is the designated truck network, and what changes between the rule version the
> site's entitlement falls under and the one in force — so the development lead can take a screened
> site, not an opinion, to the investment committee.**

The published line is answered one site at a time: *where to build next* is the site in front of the
committee (a pipeline is screened sheet by sheet, never ranked); *land, access, utilities, labour and
hazard* are a strip of cited distances and flags under the result, each with its vintage — never a score.
The protagonist is the **dock envelope**: the part of the site where a loading-bay opening may sit under a
named rule version.

### 1.1 The decision it drives, and who makes it

- **Decision:** does the site go forward to entitlement counsel and a pursuit budget — or is it dropped,
  re-planned (bays turned, building moved) or kept only if it can stay on industrial zoning.
- **Who decides:** the **investment committee** of an industrial developer or logistics REIT, on the
  recommendation of the **VP / director of development** (or head of acquisitions for an infill buy). A
  manufacturer's **operations / capital-projects lead** asks the same question before pre-FEED, with a
  plant instead of a warehouse. The **user** is their development analyst or GIS lead, who builds the
  committee pack and is asked "does this survive the statute, and can our trucks get in?"
- **Cadence:** per deal, before the committee (weekly to monthly across a pipeline); and once more on any
  entitlement approved before the statute, to see what a re-application would face.

### 1.2 How the market does this today — benchmarks read 2026-11-12

Each page was opened and read on that date (vendor's own claims). Pages that refused: CoStar industrial
(403), a CBRE location-incentives page (404), the Attorney General's warehouse page (404).

| Product / practice | What it does for an industrial site (as read) | Its data | Statutory setback or rule version? | Source (page date) |
|---|---|---|---|---|
| **LightBox LandVision** | "compare multiple sites using interactive maps"; "zoning overlays"; environmental due diligence (EDR) beside it | "nationwide property data, parcel boundaries, building footprints, zoning, and demographics" | No | lightboxre.com/product/landvision (© 2026) |
| **Regrid** | "the full geographic context behind every site"; lists transportation and logistics as a sector; a county coverage map shows "refresh dates, and attribute completeness" | "100% U.S. Parcel data coverage", zoning attributes, footprints | No | regrid.com (undated) |
| **Kalibrate** | "identify new sites", whitespace, sales forecasting — retail, restaurant, fuel, grocery, healthcare | consumer and mobile data | No — **no industrial or warehouse use at all** | kalibrate.com (© 2026) |
| **Buxton** (now Audiense In-Person) | "Score sites and analyze trade areas" — healthcare, restaurants, retail | consumer and foot-traffic data | No — **retail lineage, no industrial** | audiense.com/products/audiense-in-person (© 2026) |
| **Esri ArcGIS Business Analyst Web — Suitability analysis** | ranks sites, "adjusts the rankings as you add, remove, or change weights"; weighting is "a subjective part of the analysis"; criteria include "distance to nearest point" | Esri variables + the user's layers; a 0–1 score | No — a weighted ranker | doc.esri.com/en/arcgis-business-analyst/latest/web/suitability-analysis.html (undated) |
| **Site Selection Group** (location advisory) | distribution-centre and manufacturing location advisory: "labor, supply chain, customer", incentives | not named | Not stated — the deliverable is advice | siteselectiongroup.com (© 2026) |
| **City of San Diego, Information Bulletin 498** — AB 98 standards | 300 ft (industrial zone) / 500 ft (otherwise) from a receptor's property line to the nearest bay opening, "as measured in a straight line", within 900 ft; plans must show receptors and each bay's distance | the applicant's plans | **Yes — as a checklist the applicant fills in by hand**; no map, no calculator | sandiego.gov information bulletin 498 (Feb 2026) |
| **San Bernardino County, AB 98 Quick Reference Guide** | tier tables: ≥ 250,000 sq ft, industrial zone, bay within 900 ft → "Truck bays setback 300ft from property line of sensitive receptor" | the statute | Yes — but **revision 2025-06-11, before SB 415**; the version is not stated on the result | lus.sbcounty.gov AB-98 Quick Reference Guide REV-06-11-25 (June 2025) |
| **San Bernardino County, AB 98 truck routes** | "adopted regional truck routes on December 16, 2025"; a County Truck Route GIS layer on its open-data hub, a web map and a truck-data dashboard; "Trucks must be routed to minimize exposure to sensitive receptors" | adopted routes, **unincorporated county only** | No setback; mentions AB 98, **not SB 415** | lus.sbcounty.gov/truckroutes (re-read here 2026-11-12) |
| **California Attorney General — truck-route enforcement advisory** | advisory to Warehouse Concentration Region jurisdictions; cites §65302.02(g) (truck routes "publicly available in GIS format") and the 2028 accessibility rule; names "AB 98 … amended by Senate Bill 415" | the statute | Names the version; no map | oag.ca.gov press release, truck-route advisory (2026-10-05) |
| **SCAQMD Rule 2305 (WAIRE)** | applies to "100,000 square feet or more of indoor floor space in a single building"; reporting portal + an XLSX points calculator | operator reports | No setback; no map | aqmd.gov WAIRE program (© 2026) |

**What the benchmarks teach the design.**

1. **Nobody draws the dock envelope.** The parcel platforms stop at parcels, zoning and footprints;
   Business Analyst measures distance to any point; the agencies apply 300 / 500 ft as a **checklist on the
   applicant's plans**. A map that shows where a bay opening may sit on a candidate site, ring by ring
   from receptor property lines, has no counterpart found. **That is the gap.**
2. **Rule versions are invisible.** The county's own guide still reads pre-SB 415 and does not say so; the
   Attorney General cites "AB 98 as amended by SB 415". Stamping every figure with its version, and showing
   two versions on one map, is new.
3. **Access means designated routes.** The statute and the Attorney General point to published GIS truck
   routes; the county publishes one for unincorporated land only. Measure to the designated network, name
   which layer, and say "no local route layer published here" where none is bound.
4. **Industrial site selection is advisory work, and the retail siting lineage does not fit.** Kalibrate and
   Buxton serve retail and consumer demand — the published "modelled on" pair is a weak fit and is not
   imitated. The advisors' methods are unpublished; a cited source per distance is the difference.
5. **No weighted score.** Esri's own page calls weighting subjective; the statute is a distance, so the
   result is *inside / outside the ring* with a rule chip — not a 0–1 suitability.
6. **Show what the record cannot.** Only Regrid shows completeness, and only per field. The statute turns
   on facts no public register holds (entitlement dates, receptor permit dates, in-home daycare, bay
   positions); the screen names them under every result.

### 1.3 The standards it answers — read 2026-11-12

**The statute — AB 98 (Stats. 2024, ch. 931), as amended by SB 415 (Stats. 2025, ch. 316): Government
Code Chapter 2.8, §65098 ff., and §65302.02.** Both chaptered texts were read in full on leginfo
(`billTextClient.xhtml?bill_id=202320240AB98` and `…202520260SB415`) on 2026-11-12 — the codified-section
pages refused this host (HTTP 403), the bill-text pages did not. AB 98 was approved 2024-09-29; SB 415 was
approved and filed 2025-10-03 and, as a regular-session statute with no urgency clause, took effect on
2026-01-01 — **the same day the siting standards became operative**. What the text says, and what it
means for the design:

| Provision (as amended) | Text (short quotes) | Design consequence |
|---|---|---|
| §65098(d) *logistics use development* | "a building that is primarily used as a warehouse for the movement or the storage of cargo, goods, or products … heavy-duty trucks are primarily involved"; excludes buildings "primarily served by rail", Strategic Intermodal Facilities, public-facing food/household sales, and short-season agricultural use | The **use** is a parameter the user confirms (warehouse, rail-served, intermodal, agricultural ≤ 90 days). A rail-served building or a plant that is not a warehouse is **outside the chapter** — the app says "the chapter does not reach this use" and still shows the strip. AB 98's term was "logistics use"; SB 415 renamed it |
| §65098(e) *sensitive receptor* | (1) a residence (home, apartment, condo, group home, dormitory, retirement home) · (2) a school incl. preschool and K–12 · (3) "a daycare facility, including, but not limited to, in-home daycare" · (4) publicly owned parks, playgrounds and recreation areas "primarily used by children" · (5) nursing homes, long-term care, hospices, convalescent or similar live-in housing · (6) hospitals (H&SC §128700) | Six receptor **classes**, each a layer with its own register and vintage. Two have **no keyless register**: in-home daycare, and "primarily used by children" (no park register flags it). SB 415 added park **exclusions** (coastal/public-access land; airport or seaport buffer land) |
| §65098(h) *Warehouse Concentration Region* | AB 98: "the Counties of Riverside and San Bernardino and the Cities of Chino, Colton, Fontana, …" · SB 415: "**the unincorporated areas within** the Counties of Riverside and San Bernardino and the Cities of …" (the same 12) | **A geography that changed between versions.** Under SB 415 an incorporated city in either county that is not one of the 12 (e.g. Victorville, Temecula) left the region. The region outline is drawn per rule version |
| §65098.1(a) — industrial-zoned site, **≥ 250,000 sq ft**, a loading bay **within 900 ft** of a receptor | Tier 1 design elements; bays oriented away from the nearest receptor "to the extent feasible"; "Locate truck loading bays a minimum of **300 feet** from the property line of the nearest sensitive receptor to the nearest truck loading bay opening using a **direct straight-line method**"; separate heavy-duty truck entrance; no diesel drive aisles beside a receptor's property line | The 300 ft ring is drawn **from receptor property lines**, and the envelope is where a **bay opening** may sit. The 900 ft trigger is itself a ring: no bay within 900 ft ⇒ the subdivision does not apply |
| §65098.1(b) — **not** zoned industrial (or needs rezoning), bay within 900 ft · (c) same, inside the region | Any size: Tier 1 at ≥ 250,000 sq ft, 21st-century elements below; bays "a minimum of **500 feet**" from the receptor's property line, same method | **On non-industrial land the 500 ft ring applies at any building size.** The zoning path (industrial / rezone) is a use parameter the user sets — no statewide zoning layer exists, so the app never infers it |
| §65098.1(d) — industrial-zoned, **< 250,000 sq ft**, bay within 900 ft | orientation, circulation, buffering, energy standards — **no setback distance** | Below 250,000 sq ft on industrial land the envelope is the whole site (the app says why) |
| §65098.2 — buffer | "50 feet in width" (subdivisions (a)/(d)) or "100 feet" ((b)/(c)) "measured from the property line of all adjacent sensitive receptors", with a wall or berm ≥ 10 ft and two rows of trees | A second, inner ring where **nothing but buffer** may sit — drawn under the setback ring |
| §65098.1.5 · **§65098.1.6 (added by SB 415)** | 1.5: existing buildings, and expansions or entitlements in process by 2024-09-30, are not subject to the setback if a receptor arrives after the chapter's effective date · 1.6: "this chapter shall not apply to any logistics use development that was subject to a local entitlement process that began before September 30, 2024" or that received an approval (CEQA Guidelines §15352(a)) before the chapter took effect | **The rule version is chosen by the entitlement's dates, which the app cannot see.** The user states them; the app labels the result "on your stated dates". A receptor's own permit date is **not in any register** — an evidence-horizon line |
| §65098.2.7 — roadway siting | new developments "sited on" arterial roads, collector roads, major thoroughfares, or local roads where "more than 50 percent of the properties fronting the road within 1,000 feet of the site's truck entrances and exits" are commercial, agricultural or industrial (AB 98: "commercial uses", no reference to truck entrances) | The access leg names the road class the site fronts where a published classification exists; the 50 %-frontage test needs local zoning and is a horizon line |
| §65302.02 (as amended) | region cities and counties update circulation elements with truck routes by **2026-01-01**; others adopt a truck-route ordinance by **2028-01-01** (§65098.2.8); from 2028-01-01 every logistics use "shall be accessible via arterial roads, major thoroughfares, or local roads that predominantly serve commercial, agricultural, or industrial uses"; cities "shall make truck routes publicly available in geographic information system (GIS) format" | **A local truck-route layer is a statutory publication** — Step 3b looks for Fontana's. Until one is bound, access is measured to the Caltrans truck network and the local layer is "not published here" |
| §65098.4 — truck routing plan | before a certificate of occupancy, a routing plan "to and from the state highway system based on the latest truck route map", avoiding receptors | Named in the export as a downstream duty the screen does not perform |
| §65098.5 | a city or county "shall not approve" a development that does not meet the chapter | Why the screen matters to the buyer — and why it must never say "approvable" |

**Corrections this read makes to the sector's working notes** (carried into §2–§8): the setback distances
are **§65098.1(a)(3), (b)(3), (c)(3)** — §65098.2 is the buffer, not the setback; on industrial land the
250,000 sq ft figure **switches the 300 ft setback on**, it is not a general trigger; and a Fontana site on
industrial zoning takes **300 ft**, not 500 ft — 500 ft applies only if the site needs rezoning.

**Also bound, by name:**

- **CEQA and the Cortese List (Gov. Code §65962.5)** — the contamination leg shows the DTSC EnviroStor half
  of the list; the Water Board's GeoTracker half is not keyless (recorded absent) and says so.
- **CalEnviroScreen 4.0 (OEHHA) / SB 535 disadvantaged communities** — the burden leg's percentile, adopted
  version only; the 5.0 draft is labelled draft and never preferred.
- **Caltrans STAA / truck network** — the access leg's network, with its date of record.
- **CGS Seismic Hazard Zones and Alquist-Priolo fault zones** — the hazard leg; Fontana lies in CGS
  *Unevaluated Areas*, so "no liquefaction zone" there reads **"not evaluated by CGS"**, never "outside".
- **SCAQMD Rule 2305 (WAIRE)** — named as a downstream operating obligation for warehouses ≥ 100,000 sq ft;
  not computed (no public warehouse register exists to compute it from).
- **NAICS 2022 sector 493 (Warehousing and Storage)** — names the use class in the export.

### 1.4 Honest scope

- **Not of record.** A draft screen for the investment committee — **not an AB 98 or zoning compliance
  determination (the city or county decides, §65098.5), not a CEQA document, not a Phase I ESA, not a
  survey, not an entitlement opinion, not a truck routing plan.** Screen words only: *inside / outside the
  ring*, *meets the published distance on this data*; never *compliant, buildable, entitled, approvable*.
- **Read-only (the write rule).** Everything comes from read-only public registers plus the user's own
  site, which is either a public parcel clicked on the map or a footprint drawn on it (labelled "drawn").
  The site, the use parameters, the stated entitlement dates and the two rule versions are **local — not
  shared**, exported as a one-site screen sheet (PDF + CSV + GeoJSON of footprint and envelope) titled
  *"draft for the investment committee — screening only"*. No shared write is needed. Writing the
  footprint and envelope to the customer's own authenticated ArcGIS is documented as optional and never
  required. **The pick survives the write rule.**
- **What the register cannot show — the evidence horizon, one line under every result:** in-home daycare
  (a §65098(e)(3) receptor with no public register); whether a park is "primarily used by children";
  receptor property lines where the register is a point (schools, licensed care, hospitals) — the ring is
  drawn from the point and says so; the site's zoning and the receptor's permit date (both decide the
  version, both stated by the user); the 50 %-frontage roadway test; a CGS-unevaluated hazard area.
- **No SYNTHETIC-DEMO.** The demo site is a real public parcel; no invented geometry.
- **Truck reality.** Access is straight-line distance to the designated truck network with its date of
  record; no drive time is shown unless a truck-profile engine is named (none is bound).
- **Market: US-California, a candidate site in Fontana** (inside the Warehouse Concentration Region under
  both versions). The market is where the data is verifiable, not necessarily where the buyer is — and the
  statute exists only here.
- **English only.** The category's published roster carries an Arabic name; a second-language audience is
  an **out-of-scope finding**, not a feature.

### 1.5 The new number — the demo story's "aha"

> **"Under the rules in force, N % of this site can hold a loading-bay opening — the rest lies inside the
> 300 ft ring drawn from M residential property lines and K registered receptors; under the version its
> entitlement was granted on, it was 100 %. The nearest receptor is a <class> at F ft. The truck network is
> D mi straight-line."** — each figure with its rule chip (Gov. Code §65098.1(a)(3), operative
> 2026-01-01, as amended by Stats. 2025 ch. 316) and the horizon line.

Three things make this the number only this app gives: the ring is drawn **from receptor property lines**
(parcel polygons for residences — 51,740 residential parcels in Fontana on the county layer), the envelope
is computed **on the footprint**, and the same site is read under **two named rule versions** on one map.
The swipe pair for the demo is **"not subject — entitlement begun before 2024-09-30 (§65098.1.6)" |
"in force since 2026-01-01"**; the zoning path (industrial 300 ft / rezone 500 ft) is a second comparison
the user can put on the divider. **The values N, M, K, F, D are measured in Step 3b** (§4, literal output) on
the chosen demo parcel — §1 does not probe. *(Measured in §4.2 on APN 0236-191-25: **N = 78.3 %**, **M = 62**
residential parcels, **K = 0** other registered receptors within 900 ft, **F = a residence at 143 ft**,
**D = 1.08 mi** to the state truck network — and the site fronts Fontana's designated local truck route at
52 ft. On the rezone path the share falls to **49.5 %** from 157 parcels. Computed with Turf in EPSG:4326 the same envelope is **78.4 %** (691,668 of 882,125 sq ft) and **49.7 %** — inside the ±0.5 pp tolerance of §6; the Turf numbers are the ones the screen and the demo use.)* If the chosen parcel sits more than 900 ft from every receptor,
the chapter's setback does not reach it and Step 3b picks a parcel where it does (the demo needs a
receptor within reach to show anything).

## 1.1 Sibling collisions — what each neighbour owns, and what that forbids here

The category's **mine-compliance app** applies a statute as config too, but its object is the mine and its
List flag, and it navigates by an **elimination rail** that narrows a register rung by rung and ends in an
evidence-horizon **panel**. This app reads no mine register and no List; its navigation is the
rule-version divider, and its horizon is **one line under the result**, never a panel.

The category's **supply-chain app** works on a company's own network of many nodes and asks which demand
falls outside a service band when a node opens or closes. This app has **one site, no demand figure, no
coverage band, no node scenario** — and that app applies no setback and screens no parcel. Both read the
truck network, for different questions.

A **real-estate site-selection app** ranks several candidate sites on weighted criteria and shows how the
ranking swings with the weights. This app has **no weights, no score and no ranking**; it screens one site
against distances written in statute, and never says "best site".

A **real-estate land-bank app** sketches a raw-land footprint and accumulates every constraint layer's
findings in a tray that ends in a screening memo, for any future use. This app's unit is **the industrial
use** — its size, its zoning path, its loading bays — and it has **no accumulating tray, no generic
constraint list and no memo**; zoning is a parameter the user states, not a layer it screens. Its export is
a one-site sheet.

**Energy siting apps** read hosting capacity, interconnection queues or yield; here utilities are only a
straight-line distance to a substation and the water system that serves the site. **Property hazard and
peril apps** score hazard at an address; here hazard is a flag in the strip with its vintage, never a
score or cost. A **marketing swipe app** compares two panes of current and proposed territories; this is
one map, one site, two rule versions.

---

**Verdict (Step 3a):** the pick holds; nothing invalidates it. Reading the statute **reshapes three design
details** for Step 3b: (1) the version pair is **"not subject (§65098.1.6, entitlement before
2024-09-30)" | "in force 2026-01-01"**, with **AB 98-as-enacted vs SB 415** offered as a third version
whose visible difference is the **Concentration Region outline** (whole counties → unincorporated areas +
12 cities) and the park exclusions — the setback distances themselves did not change; (2) **zoning path and
building size are use parameters**: industrial ≥ 250,000 sq ft → 300 ft · industrial < 250,000 → no
distance · non-industrial any size → 500 ft, plus the 50 / 100 ft buffer ring and the 900 ft reach ring;
(3) rule chips cite **§65098.1(a)(3)/(b)(3)/(c)(3)**, not §65098.2. New leads for Step 3b: Fontana's own
published truck-route GIS layer (§65302.02(g)); San Bernardino County's Truck Route GIS layer (adopted
2025-12-16, unincorporated land only — open-data hub item `45dec3390f4c46a598419b842ce69e8d`); and a road
functional-classification layer for the §65098.2.7 road-class line.

---

## 2. UI design spec

`Template: compare-swipe` — **one map with a draggable swipe divider** (not two panes). Family: **compare**.
Light "committee document" theme by default: the screen is a page the development lead will print.

**The signature loop.** Pick a site (click a public parcel, or draw a footprint — labelled *drawn*) → set
the use (logistics use · building sq ft · zoning path · stated entitlement dates) → choose **rule A | rule
B** → the one map shows the **dock envelope** under A left of the divider and under B right of it (site
minus the setback rings drawn from every receptor's property line, rings hatched) → the **diff strip**
reads "dock-eligible share A → B · nearest receptor · truck network" with a rule chip per figure → the
**leg strip** under it gives land, utilities, labour, hazard, contamination and burden as cited distances
and flags → **Export ▾** writes the site screen sheet.

**The three demo moments this must make possible** (measured on the demo parcel, §4.2):

1. *Orient* — the map opens on **APN 0236-191-25** (20.41 ac, vacant, county assessor class INDUSTRIAL,
   inside Fontana's Southwest Industrial Park Specific Plan), the Warehouse Concentration Region outline,
   receptors by class (323 residential parcels inside the 900 ft reach, no school, licensed care, hospital or
   park within it), the state truck network and Fontana's designated local truck routes — every legend
   entry with publisher and vintage.
2. *The number* — drag the divider across the site with **A = "Not subject — entitlement begun before
   2024-09-30 (§65098.1.6)"** and **B = "In force since 2026-01-01 (AB 98 as amended by SB 415)"**: the
   strip reads **"Dock-eligible share 100 % → 78.4 % · 691,668 of 882,125 sq ft · the 300 ft ring from 62
   residential property lines · nearest receptor a residence at 143 ft · state truck network 1.08 mi
   straight-line (I-10) · fronts Fontana's designated local truck route (Jurupa Ave) at 52 ft"**, each with
   its chip (*Gov. Code §65098.1(a)(3) · 300 ft · operative 2026-01-01 · Stats. 2025 ch. 316*). Flip the
   zoning path to *rezone*: **49.7 %** from 157 parcels (*§65098.1(b)(3) · 500 ft*). The horizon line names
   what the record cannot show.
3. *The export* — "Site screen sheet — draft for the investment committee — screening only" (PDF + CSV +
   GeoJSON), every figure with rule id, version, vintage and method.

### 2.0 The boundaries — rules this design is built inside

> **Never the system of record.** Nothing this app does changes a source another user reads. Workflow
> state is local and propose-only, labelled **"local — not shared"**, and exportable. Optional write-back
> goes only to the customer's own authenticated ArcGIS and is never required. **Not a CEQA document, not an
> AB 98 or zoning compliance determination, not a Rule 2305 report, not a SMARA lead-agency determination
> or the AB 3098 List, not a Phase I ESA or survey, not an S-K 1300 statement, not an ERP, WMS, TMS, EAM or
> plant control system, not a route plan.** **Every threshold is config** — statute, section, value,
> effective date and source — shown as a rule chip beside the result and carried into every export; a
> change of rule is a config edit. **Screening, never determination** — inside / outside the screen, on /
> off the List as flagged on a date; never "compliant", "eligible", "entitled", "buildable", "approved",
> "permitted", "safe", "optimal"; every result carries a line naming what the public record cannot show.
> **Truck reality** — access is measured to the designated truck network; distance is straight-line unless
> a routing engine with a truck profile, and where it runs, are named; a car time is never truck access.
> **The customer's file stays on this machine** — no row is sent to a geocoder, router or tile host; any
> layer with no open source is **SYNTHETIC-DEMO**, placed only on real public geometry, labelled on the
> layer, legend, every derived figure and every export. **Every figure shows its vintage**; a runtime fetch
> shows its fetch time and keeps the last good copy on failure; a draft dataset is labelled draft and never
> preferred over the adopted one. **Never truncate silently** ("+N more"; page past the server cap).
> **Keyless only**: a gated feed is labelled, never substituted. **English only.** **Every map** carries the
> standard map controls (zoom in · zoom out · home | layers · basemap · legend · full screen, top-right,
> never reordered or hidden), the full keyless basemap catalog through the gallery (Follow the theme ·
> Recommended · More basemaps, ≤ 3 recommended extras), the theme-following pair (`osm`/`osm-dark`, or
> `vt-gray`/`vt-gray-dark` under faint shading — chosen by screenshot), tools only where §2 argues for
> them, and Esc closing popup → tool → drawer → app steps. **No OpenFreeMap.** Exports are titled "draft
> for <audience>".

**This app's sector rules, as rules (each with its on-screen and export form):**

| Rule | On screen | In every export |
|---|---|---|
| **Not of record** | Footer, always visible: *"Screening only — the city or county decides AB 98 and zoning compliance (Gov. Code §65098.5); this is not a CEQA document, a Phase I ESA, a survey, an entitlement opinion or a truck routing plan."* | Sheet title *"Site screen sheet — draft for the investment committee — screening only"*; the footer sentence on every page; a `not_of_record` column in the CSV |
| **Rule as config** | One versioned rule config (§2.7); every figure carries a chip *section · value · version · operative date*; the rule line in the header names A and B | Each CSV row carries `rule_id, rule_version, section, value_ft, operative, source_url` |
| **Screening, never determination** | Words: *inside / outside the ring*, *dock-eligible on this data*, *meets the published distance on this data*, *the chapter does not reach this use*. The words *compliant, buildable, entitled, approvable, eligible (alone), safe, optimal* never appear (asserted by the offline suite). **Horizon line** under the diff strip (§2.7) | The horizon line printed under the result; same word list asserted on the PDF text |
| **Truck reality** | Access = straight-line to the Caltrans truck network (and, where published, the local designated routes), with layer name and vintage; *"straight-line — no truck routing engine is bound"* | `method = straight-line`, `network = <layer>`, `network_vintage` |
| **The customer's file stays here** | A site list (CSV of APNs or a GeoJSON of footprints) loads through the browser only; APNs are looked up against the public parcel layer, never sent to a geocoder. **No SYNTHETIC-DEMO** in this app — the demo site is a real public parcel | Footprint source = `parcel <APN>` or `drawn` |
| **Vintage, fetch, last good** | Each receptor class, the truck layers, CES and hazard layers carry a vintage chip; the per-site receptor fetch shows *"fetched hh:mm"* and, on failure, the last good copy for that site with *"last good copy, fetched <time>"*; CES 5.0 is shown only as *"5.0 draft — not adopted"*, never preferred | `vintage`, `fetched_at` per layer |
| **Standards spoken** | Gov. Code §65098 ff. (AB 98 as amended by SB 415) · §65302.02 · CEQA / Cortese §65962.5 (EnviroStor half; GeoTracker not keyless — named absent) · CalEnviroScreen 4.0 / SB 535 · Caltrans truck network · SCAQMD Rule 2305 (downstream, not computed) · NAICS 493 · §65098.4 routing plan (downstream) | A "Standards named" block on the sheet; ISO 55001 §6.2.2 named only as a place the sheet can feed, never as conformance |

**Sibling devices this design must not use (prose).** The category's mine-compliance app owns navigation by
an elimination rail that narrows a register rung by rung and ends in an evidence-horizon panel — here the
navigation is the rule-version divider and the horizon is one line under the result. The category's
supply-chain app owns many nodes, service bands and open/close scenarios — here there is one site, no
demand figure and no band. A real-estate site-selection app owns weighted ranking of candidate sites and a
flip margin — this app has no weights, no score and no ranking, and never says "best site". A real-estate
land-bank app owns a sketched footprint feeding an accumulating constraint tray and a screening memo — this
app has no tray and no generic constraint list; its unit is the industrial use, and zoning is a stated
parameter. A marketing swipe app owns two panes of current and proposed territories — this is one map,
one site, two rule versions. Energy siting apps own hosting capacity and queues — here utilities are two
straight-line facts. Property hazard apps own scores — here hazard is a flag with its vintage.

### 2.1 The skeleton

**Desktop (≥ 1280 px).** One map, full-bleed between the header (with its rule line) and the strips. The
swipe divider is a vertical rule across the map with a round handle at **mid-height**; the divider's top
stops **below the standard cluster** (it never crosses or covers the cluster or its drawer). The diff strip
and leg strip dock **below** the map, never over it. The site/use card floats top-left.

```
┌ HEADER: Plant & Warehouse Siting · site ▾ (parcel · drawn · my list) · use: logistics use ▾ · 250,000 sq ft · zoning path: industrial ▾ · [Export ▾] · ◐ ┐
│ RULE LINE: A = "Not subject — entitlement begun before 2024-09-30 (§65098.1.6)" ▾  |  B = "In force since 2026-01-01 (AB 98 as amended by SB 415)" ▾  │
│            stated dates: entitlement began —, approval — (local — not shared) · receptors fetched 10:12 · vintages ▸                                   │
├ MAP (one) ──────────────────────────────────────────────────┬────────────────────────────────────────────────────────── ┌ cluster ┐ ┤
│ ┌ SITE CARD (floating, resizable) ────────┐                 ┃                                                        │ + − ⌂ │ ☰ ▦ ◧ ⛶ │ │
│ │ APN 0236-191-25 · 20.41 ac · parcel     │   LEFT: envelope under A           ┃   RIGHT: envelope under B          └──────────┘ │
│ │ county class INDUSTRIAL / vacant land   │   (whole site — "not subject")     ┃   site minus 300 ft rings (hatched)            │
│ │ city zoning layer: SP — Southwest       │                                    ◉ handle                                        │
│ │   Industrial Park S.P. (you confirm)    │   receptors by class · 900 ft reach ring (dashed) · WCR outline · truck network   │
│ │ use: logistics use · ≥ 250,000 sq ft    │                                    ┃                                                │
│ │ [change site] [draw footprint]          │                                    ┃                       ┌ LEGEND (publisher · vintage) ┐ │
│ └─────────────────────────────────────────┘                                    ┃                       └──────────────────────────────┘ │
├════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════┤
│ DIFF STRIP: Dock-eligible share  A 100 %  →  B 78.4 %  (691,668 of 882,125 sq ft) [§65098.1(a)(3) · 300 ft · 2026-01-01]                        │
│             inside the ring: 62 residential parcels · other registered receptors within 900 ft: 0 · nearest receptor: residence 143 ft            │
│             truck network: 1.08 mi straight-line (Caltrans, I-10) · local designated truck route 52 ft (Jurupa Ave, City of Fontana 2022-06-28)  │
│ LEG STRIP:  land: Urban & Built-Up (FMMP 2022), no Williamson contract · utilities: substation 1.98 mi (OSM), water: SAN GABRIEL VALLEY WC -      │
│             FONTANA · labour: 560,054 jobs within 10 mi (98,278 transport & warehousing; LODES 2023) · hazard: no A-P zone within 1 mi; liquefaction │
│             not evaluated by CGS · contamination: EnviroStor cleanup site 190 ft (certified O&M, land-use restrictions) · burden: CES 4.0 71st pctl  │
│ WHAT THE RECORD CAN'T SHOW: in-home daycare · whether a park is "primarily used by children" · point receptors ringed from the point · your     │
│             entitlement and receptor permit dates · the 50 % frontage test · bay positions                                                       │
├────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┤
│ FOOTER: Screening only — the city or county decides AB 98 and zoning compliance (Gov. Code §65098.5) · local — not shared                      │
└────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┘
```

**Phone (≤ 640 px).** The header wraps (site ▾ and Export stay); the rule line collapses to two chips
"A ▾" / "B ▾"; the map takes 55 vh with the divider handle ≥ 44 px; the diff strip stays docked under the
map; the leg strip and the horizon line become a bottom sheet with two tabs ("Legs", "Can't show"); the
site card becomes a header row; the cluster stays top-right inside the map. No sideways page scroll.

### 2.2 The `AppLayout` sketch (for the record — the build ships the house vanilla pattern, §5)

The registry's `swipe` widget overlays **two panes** (`left`/`right` ReactNodes); this template is one map,
so the vanilla build implements the divider app-locally (§2.9) and the sketch names it as a placeholder with
the registry fallback.

```jsonc
{
  "version": "1",
  "theme": { "$ref": "§2.4 ThemeSpec" },
  "pages": [{
    "id": "screen", "type": "fixed",
    "header": { "kind": "flow-row", "children": [
      { "kind": "widget", "widget": { "id": "title", "type": "text", "props": { "as": "h1", "content": "Plant & Warehouse Siting" } } },
      { "kind": "widget", "widget": { "id": "site", "type": "filter", "props": { "label": "Site", "options": ["Parcel", "Drawn", "My list"] } } },
      { "kind": "widget", "widget": { "id": "use", "type": "filter", "props": { "label": "Use", "options": ["Logistics use (warehouse)", "Primarily rail-served", "Strategic intermodal", "Agricultural ≤ 90 days", "Not a warehouse (plant)"] } } },
      { "kind": "widget", "widget": { "id": "zoning", "type": "filter", "props": { "label": "Zoning path", "options": ["Industrial", "Not industrial / needs rezoning"] } } },
      { "kind": "widget", "widget": { "id": "rule-a", "type": "filter", "props": { "label": "Rule A", "options": ["not-subject-65098-1-6", "ab98-as-enacted", "sb415-in-force"] } } },
      { "kind": "widget", "widget": { "id": "rule-b", "type": "filter", "props": { "label": "Rule B", "options": ["not-subject-65098-1-6", "ab98-as-enacted", "sb415-in-force"] } } },
      { "kind": "widget", "widget": { "id": "export", "type": "button", "props": { "label": "Export ▾", "variant": "primary" } } },
      { "kind": "widget", "widget": { "id": "theme", "type": "theme-switch", "props": { "initial": "light" } } } ] },
    "root": { "kind": "column", "mode": "fixed", "style": { "height": "100%" }, "children": [
      { "kind": "section", "mode": "fixed", "style": { "flex": "1" }, "children": [
        { "kind": "widget", "widget": { "id": "map", "type": "map", "props": {
            "config": { "$ref": "layers.json" },
            "mapControls": { "$ref": "§2.5" } } } },
        { "kind": "widget", "widget": { "id": "divider", "type": "placeholder",
            "props": { "label": "rule-divider (§2.9 — fallback: swipe with two synced maps, loses the single cluster)" } } },
        { "kind": "panel", "dock": "left", "floating": true, "width": 340, "minWidth": 280, "maxWidth": 520, "title": "Site", "children": [
          { "kind": "widget", "widget": { "id": "site-card", "type": "text", "props": { "content": "" } } } ] },
        { "kind": "widget", "widget": { "id": "legend", "type": "legend", "props": { "title": "Publisher · vintage" } } } ] },
      { "kind": "card", "children": [
        { "kind": "widget", "widget": { "id": "k-share", "type": "kpi", "props": { "label": "Dock-eligible share A → B" } } },
        { "kind": "widget", "widget": { "id": "k-near",  "type": "kpi", "props": { "label": "Nearest receptor" } } },
        { "kind": "widget", "widget": { "id": "k-truck", "type": "kpi", "props": { "label": "Truck network (straight-line)" } } } ] },
      { "kind": "widget", "widget": { "id": "legs", "type": "placeholder", "props": { "label": "leg-strip (§2.9 — fallback: a row of kpi)" } } },
      { "kind": "widget", "widget": { "id": "horizon", "type": "text", "props": { "as": "p", "content": "What the record can't show: …" } } },
      { "kind": "widget", "widget": { "id": "footer", "type": "text", "props": { "as": "p", "content": "Screening only — the city or county decides AB 98 and zoning compliance (Gov. Code §65098.5) · local — not shared" } } } ] }
  }],
  "connections": [ "§2.6 — the table is the contract" ]
}
```

### 2.3 What the envelope is — the computation rules

- **Site** = the clicked parcel's polygon (San Bernardino County parcel layer, keyed by **`ParcelNumber`**,
  never by `OBJECTID` — the layer carries duplicate rows for some APNs, §4 T5) or a drawn polygon (labelled
  *drawn*). One site at a time.
- **Receptors** (Gov. Code §65098(e)), fetched per site inside the site's bounding box + 1,000 ft, kept
  if their geometry lies **within 900 ft of the site boundary**:
  - (1) residences — county parcels with `AssessClass IN ('SINGLE FAMILY RESIDENTIAL','MULTIPLE FAMILY
    RESIDENTIAL')`, **the parcel polygon** (the ring is drawn from the property line, as the statute says);
  - (2) schools — CDE public schools `Status='Active'`, **a point**;
  - (3) daycare — CCL `FAC_TYPE_DESC IN ('DAY CARE CENTER','INFANT CENTER','SCHOOL-AGE DC CENTER','ADULT DAY
    CARE')`, **a point**; never filtered on `STATUS` except to exclude `12` (§4 T7);
  - (5) live-in care — CCL `FAC_TYPE_DESC IN ('RESIDENTIAL-ELDERLY','ADULT RESIDENTIAL','SMALL FAMILY HOME',
    'GROUP HOME','SHORT TERM RESIDENTI','SOCIAL REHABILITATIO','TRANSITIONAL HOUSING')` and HCAI `Skilled
    Nursing Facility`, `Hospice`, `Intermediate Care Facility`, `Congregate Living Health Facility`, **points**;
  - (6) hospitals — HCAI `General Acute Care Hospital`, `Acute Psychiatric Hospital`, **points**;
  - (4) public parks — CPAD holdings with `AGNCY_LEV IN ('City','County')`, **polygons**; labelled *"all
    city and county park holdings — the register cannot tell which are primarily used by children"*.
  - Rows with a 0 / null coordinate are dropped and counted (*"N rows without a location, not drawn"*).
- **Rings.** For the rule version in force on each side: **setback ring** = union of buffers of `value_ft`
  around every receptor geometry within 900 ft; **buffer ring** (§65098.2: 50 ft for (a)/(d), 100 ft for
  (b)/(c)) = the strip of the site within that distance of an adjacent receptor's property line, drawn
  inside the setback ring; **reach ring** = 900 ft, dashed.
- **Dock envelope** = site − setback ring. **Dock-eligible share** = envelope area ÷ site area, one decimal.
  A version with no setback (*not subject*, industrial < 250,000 sq ft, a use the chapter does not reach)
  gives 100 % and says why in the chip (*"§65098.1(d): no distance below 250,000 sq ft on industrial land"*).
- **Engine and tolerance.** The browser computes in a local equidistant projection centred on the site
  (Turf `buffer` / `difference` / `area`); §4.2 measured in EPSG:2229 (US survey feet). The offline suite
  holds the browser's share to **±0.5 percentage points** and its nearest distance to **±3 ft** of §4.2.
- **Counts.** "Inside the ring" = receptors whose geometry lies **closer than** `value_ft` to the site;
  "within reach" = within 900 ft. Residences count **parcels**, never people or units.
- **Truck access.** Straight-line from the site boundary to the nearest segment of (a) the Caltrans truck
  network (any `DESIG`), (b) Fontana's local truck routes (where the site is inside that layer's extent),
  (c) the county's adopted truck routes (unincorporated land). Each reported with its own vintage; (b) and
  (c) say *"not published here"* outside their coverage.
- **Road class (§65098.2.7 context).** The HPMS `F_System` class of road segments within 100 ft of the site
  (Caltrans functional classification), decoded 1 Interstate · 2 Other freeway/expressway · 3 Other
  principal arterial · 4 Minor arterial · 5 Major collector · 6 Minor collector · 7 Local. The 50 %-frontage
  test is a horizon item.

### 2.4 Theme — `ThemeSpec` and measured contrast

**Character.** A committee document: white paper, slate ink, one deep teal accent; the two loud things are
the envelope (green outline) and the ring hatch (brick red). Tabular numerals in both strips.

```jsonc
"theme": {
  "mode": "light",
  "colors": { "primary": "#0f5f73", "secondary": "#55606a", "success": "#2f6b1f", "info": "#0f5f73",
              "warning": "#8a5a00", "danger": "#a8321d", "light": "#f3f4f1", "dark": "#111315" },
  "fonts": { "scale": "default" },
  "variables": { "--strata-radius-md": "4px", "--strata-motion-base": "180ms" },
  "basemap": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" }
}
```

House tokens (`:root` / `[data-theme=dark]`). Every state is **text plus colour** ("dock-eligible", "inside
the 300 ft ring", "within 900 ft reach"). **Measured** 2026-11-12 (WCAG 2.x relative luminance):

| Token | Role | Light | on panel `#ffffff` | on bg `#f3f4f1` | Dark | on panel `#1a1d1f` | on bg `#111315` |
|---|---|---|---|---|---|---|---|
| `--fg` | text | `#1b1f22` | 16.59 | 15.03 | `#eef0ec` | 14.77 | 16.24 |
| `--muted` | secondary, vintages, "local — not shared" | `#55606a` | 6.43 | 5.82 | `#a9b3bb` | 7.95 | 8.74 |
| `--accent` | primary, rule chips, divider handle | `#0f5f73` | 7.23 | 6.55 | `#6cc7dd` | 8.75 | 9.62 |
| `--eligible` | "dock-eligible" text + envelope outline | `#2f6b1f` | 6.47 | 5.86 | `#8fd16a` | 9.28 | 10.19 |
| `--ring` | "inside the setback ring" text | `#a8321d` | 6.69 | 6.06 | `#ff8a70` | 7.36 | 8.09 |
| `--reach` | "within 900 ft reach" text | `#8a5a00` | 5.93 | 5.37 | `#f0b94a` | 9.47 | 10.41 |
| `--version-a` | rule A chip (left) | `#5b3f99` | 8.03 | 7.27 | `#c3a8ff` | 8.36 | 9.19 |
| `--version-b` | rule B chip (right) | `#0f5f73` | 7.23 | 6.55 | `#6cc7dd` | 8.75 | 9.62 |
| `--horizon` | "what the record can't show" line | `#6a4e1f` | 7.71 | 6.99 | `#d8bf8a` | 9.47 | 10.41 |
| `--draft` | Export ▾, draft tag | `#7a2e6b` | 8.64 | 7.83 | `#e59ad5` | 8.00 | 8.79 |
| footer | `--fg` on `--footer-bg` | `#1b1f22` on `#fff4dc` | 15.19 | | `#eef0ec` on `#2a2418` | 13.42 | |

**Worst case 5.37:1** (light `--reach` on the background); every pair clears 4.5:1 in both modes. The build
re-measures in the browser (paint each pair into a 1×1 canvas) and fails below 4.5:1.

**Data colours (both themes; halos change).** Site outline 2.5 px `--fg`. Dock envelope: fill `#2f9e44`
alpha 64/255, outline 2 px `#2f6b1f`. Setback ring ∩ site: hatch pattern `#c92a2a` alpha 110 over fill
alpha 40. Buffer ring: solid `#c92a2a` alpha 90. Reach ring: 1.5 px dashed `#8a5a00`, no fill. Receptors —
residential parcels: fill `#e8590c` alpha 40, outline 0.6 px (z ≥ 15); points: circles 6 px, `esriSMSCircle`
— school `#1971c2`, daycare `#ae3ec9`, live-in care `#f08c00`, hospital `#c92a2a` — 1 px halo; parks fill
`#37b24d` alpha 40. Warehouse Concentration Region: 2 px outline `#5b3f99` (version-coloured), no fill.
Truck networks: Caltrans 3 px `#0b7285`; Fontana local routes 2 px `#0f5f73` dashed; county routes 2 px
`#5c940d` dashed. Parcels (picker, z ≥ 15): outline `#868e96` 0.5 px, no fill. Halos `#ffffff` light /
`#111315` dark. Polygon fills stay ≤ 64/255 so layers read through each other.

### 2.5 Map controls — **mandatory** (one map)

The app has **exactly one map**; it carries the standard controls.

```jsonc
"mapControls": {
  "tools": { "draw": { "filename": "candidate-footprint.geojson" }, "measure": { "units": "imperial" } },
  "scale": { "units": "imperial" },
  "basemap": {
    "initial": "vt-gray",
    "recommendedExtras": ["usgs-imagery", "usgs-imagery-topo"],
    "theme": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" }
  }
}
```

| Requirement | This app |
|---|---|
| Package | `@strata/map-controls` **1.0.4** (current on 2026-11-12), **vendored** into `app/map-controls/` with `strata/packages/map-controls/scripts/vendor.mjs`; `check-drift.mjs` prints **OK**; never edited — an app-level CSS override is the only customisation |
| Cluster | Top-right inside the map: **zoom in · zoom out · home \| layers · basemap · legend · full screen** — never reordered, hidden or removed. **The divider's top ends 12 px below the cluster's bottom edge** and its handle sits at mid-height; when the Layers/Basemap drawer is open the divider is clamped left of the drawer (asserted in §6) |
| Basemap catalog | The **full keyless catalog** through the gallery — *Follow the theme* · *Recommended* · *More basemaps* (OpenStreetMap · Esri · USGS · CARTO, licence-tagged). **Never trimmed or replaced** |
| `recommendedExtras` (2) | `usgs-imagery` and `usgs-imagery-topo` — a development lead reads a footprint, its yard and its neighbours on imagery; USGS orthoimagery is public domain (the Esri imagery entries in the universal 8 are `non-commercial`, so the commercial-safe imagery is offered beside them) |
| Theme pair | **`vt-gray` / `vt-gray-dark`** — hatched rings, a green envelope and low-alpha parcels need a quiet ground. `vt-gray` rather than `osm`, because on `osm` the hatch competes with the pink landuse fill; confirm by screenshot. *Demo risk on `osm`:* the `osm` school polygon shows Kaiser High School inside the 900 ft reach while the CDE school **point** lies outside it (receptors are ringed from the point — `pointCaveat`); if a viewer switches to `osm`, say so before they ask. The authored basemap wins on mount; light ↔ dark swaps the pair; an explicit pick outranks the theme |
| OpenFreeMap | **Never.** No request to it may appear in the network log (§6) |
| Tools | **draw** — a candidate footprint without a parcel (a plant inside a larger holding, a pad on a phased site); the drawn polygon becomes the site, labelled *drawn*. **measure** (imperial) — setbacks and the reach are distances in feet; the analyst checks a bay position against a ring. **No** search (an address would be sent to a geocoder — the customer's site list stays local; APN lookup is local), **no** locate, **no** print (the sheet is the print product) |
| Scale bar | **On, imperial**, bottom-left — the rings are feet and the committee reads them off the map |
| Interaction mode | `draw` and `measure` set the mode; closing either **reverts to identify**; the divider drag never changes the mode |
| Drawer | Resizable (260–520 px), arrow-key operable |
| Esc | `if (controls.escape()) return;` first (popup → tool → drawer), then the app's steps: close the rule menu → release the selected receptor → cancel an unfinished drawn footprint. Esc never clears the site or the stated dates |
| Layers | One `LayerDescriptor` per layer, top first, each with `about` (what · publisher · vintage · coverage), `services` (URL for *Technical details*), legend HTML and `zoomTo()`. GeoTracker and the Rule 2305 list appear as **cited absences** (no toggle). `topLayers: ["site-hit", "site-line", "flash-line"]` (bottom → top). There is no `divider-clip` layer — the divider clips by rewriting each side's **source** geometry (`divider.mjs`), not with a layer |
| Labels | `text-font: DEFAULT_TEXT_FONT`; no app `setGlyphs` |
| Map | `dragRotate: false`, `touchPitch: false` (the divider clip assumes north-up); `preserveDrawingBuffer: true` (the PDF embeds a snapshot); `transformRequest: basemapTransformRequest(catalog)` |
| Conformance | `drive.mjs` runs `runMapControlsConformance({ tools: { draw: true, measure: true }, expect: { minLayers: 10, scale: { units: "imperial" } } })` — the scale expectation names the units, so a metric bar fails |

### 2.6 Connections — the wiring contract (floor 3; this app wires 12)

| # | from | trigger | to | action | options | What the reader sees | React path today |
|---|---|---|---|---|---|---|---|
| 1 | `map` (parcels) | `featureSelect` | site (app-local) | set site | `{ key: "ParcelNumber" }` | The site outline draws; receptors fetch; strips recompute | the map is a bus sink; app-local |
| 2 | `map` (draw tool) | draw complete | site (app-local) | set site | `{ source: "drawn" }` | The drawn polygon becomes the site, labelled *drawn* | `tools.draw`; app-local |
| 3 | `rule-a` / `rule-b` | `filterChange` | `map`, `diff` | recompute (app-local) | `{ side: "left" \| "right", ruleVersion }` | Envelope on that side redraws; share and chips update; rule line updates | app-local |
| 4 | `use` / `zoning` / size | `filterChange` | `map`, `diff` | recompute (app-local) | `{ use, zoningPath, sqft }` → picks subdivision (a)/(b)/(c)/(d) | 300 ↔ 500 ft ↔ no distance; the chip names the subdivision | app-local |
| 5 | `divider` | drag / key | `map` | clip (app-local) | `{ x }` | Left shows A, right shows B; the share strip highlights the side under the pointer | app-local |
| 6 | `map` (receptor) | `featureSelect` | `map` | `flash` | `{ layerId: <class> }` | Ring on that receptor; its own 300/500 ft ring outlined | dispatcher ships |
| 7 | `map` (receptor) | `featureSelect` | popup | show `popupInfo` | class, register, vintage, distance to site, CCLD lookup link for CCL rows | Popup | identify → popup |
| 8 | `diff` (nearest chip) | click | `map` | `zoomTo` + `flash` | the nearest receptor | Map frames site + nearest receptor | dispatcher ships |
| 9 | `legs` (chip) | click | `map` | `showHide` | that leg's layer | e.g. EnviroStor layer turns on and flashes the 190 ft site | dispatcher ships |
| 10 | `export` | `buttonClick` | — | `export` (app-local) | `{ shape: "site-screen-sheet" }` | PDF + CSV + GeoJSON download | `export` has no dispatcher; app-local |
| 11 | site / rules | change | — | `setUrlParam` | `{ keys: ["apn","a","b","use","zoning","sqft"] }` | `?apn=023619125&a=not-subject-65098-1-6&b=sb415-in-force` round-trips (dates are **never** put in the URL) | dispatcher ships |
| 12 | `theme` | mode change | `map` | basemap follows (built in) | — | `vt-gray` ↔ `vt-gray-dark` | built in |

**Keyboard.** `[` / `]` move the divider 5 % · `Home` / `End` divider to 10 % / 90 % · `A` / `B` open the
rule menus · `D` draw · `M` measure · `L` `B` `G` `F` the map keys (the rule menu key is `Shift+B` to leave
`B` to the basemap drawer) · `Esc` unwinds one step per press (§2.5). **Deep link** as in row 11.

### 2.7 The rule config, the strips and the designed states

**Rule config** (`rules.json`, one file; a change of rule is an edit here, never in code):

```jsonc
{
  "versions": [
    { "id": "not-subject-65098-1-6", "label": "Not subject — entitlement begun before 2024-09-30",
      "statute": "Gov. Code §65098.1.6 (added by SB 415, Stats. 2025 ch. 316)", "operative": "2026-01-01",
      "setback": null, "buffer": null, "region": "sb415",
      "why": "This chapter does not apply to a logistics use development whose local entitlement process began before 2024-09-30, or that received an approval before the chapter took effect — on your stated dates." },
    { "id": "ab98-as-enacted", "label": "AB 98 as enacted (never operative — amended on its operative date)",
      "statute": "Gov. Code §65098 ff. (AB 98, Stats. 2024 ch. 931)", "operative": "2026-01-01 (superseded the same day)",
      "setback": { "a": 300, "b": 500, "c": 500, "d": null }, "buffer": { "a": 50, "d": 50, "b": 100, "c": 100 },
      "reach": 900, "region": "ab98" },
    { "id": "sb415-in-force", "label": "In force since 2026-01-01 (AB 98 as amended by SB 415)",
      "statute": "Gov. Code §65098 ff., as amended by SB 415 (Stats. 2025 ch. 316)", "operative": "2026-01-01",
      "setback": { "a": 300, "b": 500, "c": 500, "d": null }, "buffer": { "a": 50, "d": 50, "b": 100, "c": 100 },
      "reach": 900, "region": "sb415" }
  ],
  "subdivisions": {
    "a": "§65098.1(a)(3) — industrial-zoned, ≥ 250,000 sq ft, a bay within 900 ft of a receptor",
    "b": "§65098.1(b)(3) — not industrial-zoned or needs rezoning, outside the Concentration Region",
    "c": "§65098.1(c)(3) — not industrial-zoned or needs rezoning, inside the Concentration Region",
    "d": "§65098.1(d) — industrial-zoned, < 250,000 sq ft — no setback distance"
  },
  "regions": {
    "ab98":  { "counties": ["Riverside", "San Bernardino"], "cities": ["Chino","Colton","Fontana","Jurupa Valley","Moreno Valley","Ontario","Perris","Redlands","Rialto","Riverside","San Bernardino","Rancho Cucamonga"], "rule": "whole counties + cities" },
    "sb415": { "counties": ["Riverside", "San Bernardino"], "cities": "same 12", "rule": "unincorporated areas of the counties + the 12 cities" }
  },
  "useOutOfChapter": ["Primarily rail-served", "Strategic intermodal", "Agricultural ≤ 90 days", "Not a warehouse (plant)"],
  "source": "leginfo.legislature.ca.gov bill text AB 98 (2023-24) and SB 415 (2025-26), read 2026-11-12"
}
```

> **Verified 2026-11-12** against both bill texts (§4.5b, literal) — the same 12 cities in both versions;
> only "the unincorporated areas within" changed. The build still re-reads §65098(h) on the SB 415
> bill-text page (§5.2.3) and blocks on a mismatch, so a later amendment cannot slip past the config.

**The diff strip** (always three figures, each with a chip): *dock-eligible share A → B* (with sq ft) ·
*nearest receptor* (class and distance; "none within 900 ft — the subdivision's setback does not reach this
site") · *truck network* (Caltrans straight-line, then local route where published). Under it, one line of
counts: *inside the ring* by class, *within reach* by class.

**The leg strip** — cited facts, never a score, each with publisher and vintage:

| Leg | Figure | Source (vintage) | "No data here" copy |
|---|---|---|---|
| Land | FMMP class at the site; Williamson contract yes/no | DLRP Important Farmland 2022; Williamson Act 2025 | *"Not mapped by FMMP here"* |
| Utilities | nearest substation (name, voltage, operator as tagged), straight-line; water system serving the site | OSM via Overpass (extract date); Water Board service areas (boundary `VERIFIED_STATUS` shown) | *"No substation within 5 mi in OSM"* · *"No public water system boundary here"* |
| Labour | jobs at workplaces in tracts whose internal point is within 10 mi; of which transport & warehousing (CNS08) and manufacturing (CNS05) | LODES8 WAC 2023 (released 2025-12-03), extracted at build | — |
| Hazard | Alquist-Priolo zone within 1 mi yes/no; liquefaction zone at the site | CGS (service, no edit date); **"not evaluated by CGS"** where the site is in Unevaluated Areas | never "outside the zone" unless evaluated |
| Contamination | nearest EnviroStor cleanup site and distance; any within 0.25 mi; hazardous-waste facility | DTSC EnviroStor (edited date) — the Cortese half; **GeoTracker: not keyless, not shown** | *"No EnviroStor site within 1 mi"* |
| Burden | CES 4.0 percentile of the tract; SB 535 by CES ≥ 75th yes/no; 5.0 draft beside it, labelled | OEHHA CES 4.0 (adopted); CES 5.0 draft — not adopted, never preferred | — |

**The horizon line** (one line, always under the diff strip, in `--horizon`): *"What the record can't
show: in-home daycare (a receptor with no public register) · whether a park is primarily used by children ·
point receptors are ringed from the point, not their property line · your entitlement and approval dates
and each receptor's permit date (they choose the version — stated by you) · the 50 % frontage test
(§65098.2.7) · where the bays will be."* Plus, when they apply: *"liquefaction not evaluated by CGS here"*,
*"licence status not decoded — check a facility on the CCLD lookup"*, *"no residential register bound in this
county"* (outside San Bernardino County).

**Designed states.**

| State | Copy |
|---|---|
| No site yet | *"Click a parcel (zoom in to see them) or draw a footprint. Your site list stays in this browser."* |
| Use outside the chapter | *"The chapter does not reach this use (Gov. Code §65098(d) excludes buildings primarily served by rail, strategic intermodal facilities and short-season agricultural use). The strip still shows access, land, utilities, labour, hazard, contamination and burden."* Envelope = whole site, both sides |
| No receptor within 900 ft | *"No registered receptor within 900 ft — no setback ring reaches this site on this data."* + the horizon line (in-home daycare still unregistered) |
| Industrial, < 250,000 sq ft | *"§65098.1(d): no setback distance below 250,000 sq ft on industrial land — design standards still apply."* |
| Site outside the Concentration Region under one version | Region outline per side; *"Outside the Concentration Region under SB 415 (incorporated city not named in §65098(h))"* |
| Outside San Bernardino County | *"No parcel or residential register bound here — draw the footprint; residences are not screened (named in the horizon line)."* |
| Receptor fetch failed | *"Receptors could not be fetched (hh:mm) — showing the last good copy for this site, fetched <time>."* or, with none, *"No receptor data for this site — the envelope is not computed."* (never a 100 % share by default) |
| Local truck routes absent | *"No local truck-route layer published here (Gov. Code §65302.02 requires one in GIS format) — state network only."* |
| Stated dates missing | Rule A defaults to the version in force and the chip says *"dates not stated — version in force assumed"* |
| Customer list import | *"Your sites (CSV of APNs or GeoJSON) — held in this browser, never uploaded. N of M APNs found on the county parcel layer; K not found (listed)."* |

### 2.8 Capability sweep

| Capability | Where this design uses it — or why it does not |
|---|---|
| Swipe / compare (app-local `rule-divider`, one map) | **The signature.** Left = rule A, right = rule B |
| `map` + `mapControls` | One map; §2.5 |
| `legend` (interactive) | Publisher · vintage per entry |
| `kpi` | The three diff figures |
| `filter` | Site source, use, zoning path, rule A, rule B |
| `button` + menu | Export ▾ |
| `theme-switch` | Light / dark; basemap follows |
| `panel` (resizable, floating) | The site card (280–520 px) |
| `text` | Rule line, horizon line, footer, designed states |
| Processing (Turf buffer / difference / union / area / pointToLineDistance) | The envelope and every distance (§2.3) |
| Upload (local import) | The customer's site list — browser only |
| Draw / measure / scale bar | On, argued in §2.5 |
| Export / report | PDF + CSV + GeoJSON (§5.7) |
| `setUrlParam` / deep link | Row 11 of §2.6 |
| Optional write-back (`@strata/auth-arcgis`, `assertEsriBackend`) | Documented in §5.8, **never required**; off in the demo |
| `table` | Not used — one site; the counts are a line, not a table |
| `chart` / `gauge` / `sparkline` | Not used — no series, no target; a gauge would read as a score |
| `views` / `autoPlay` / time slider | Not used — no time series; the rule versions are the comparison |
| Insets / multi-map | Not used — the supply-chain app's device |
| Weighted overlay / suitability / hexbin / score / rank | **Never** — no weights, no score, no ranking |
| Routing / isochrones / drive time | **Never** — no truck-profile engine bound; straight-line only |
| Geocoder / place search | **Never** — the customer's sites stay local |
| Live polling / `StreamDataSource` | Not used — per-site fetch on demand, with fetch time and last good |
| `edit` / `updateRecord` | Not used — read-only |
| `data-actions`, `share`, `bookmarks`, `splash` | Not used — the deep link is the share; the footer carries the caveat |
| Arcade | Not used — renderers are field-based |
| Ask (AI) | Off in this release |
| **i18n / bilingual** | **Deliberately not used: English-only product decision** |

### 2.9 New-widget blocks — each ships with its fallback

1. **`rule-divider`** — a vertical divider over **one** map: a handle (≥ 44 px, `role="slider"`,
   `aria-valuenow` 0–100, arrow / `[` `]` keys), label chips "A: <version>" / "B: <version>" either side.
   On move it unprojects the divider's top and bottom screen points to a north-up **clip polygon** and sets
   two GeoJSON sources: `envelope-a ∩ left-of-divider`, `envelope-b ∩ right-of-divider` (same for rings,
   region outline per version). Recomputes on divider move and map `move` (rAF-throttled). Props
   `{ left: ruleId, right: ruleId, initial: 50, topInset: <cluster bottom + 12> }`. Emits `change { x }`.
   **Fallback:** the registry `swipe` with two synced map panes — loses the single cluster (each pane would
   need its own), so the fallback is for a React port only, never shipped in the vanilla build.
2. **`leg-strip`** — a wrapping row of cited fact chips (figure · publisher · vintage · "no data here"
   copy), each a button emitting `showHide` for its layer. **Fallback:** a row of `kpi`.

## 3. Data sources

Thirteen bound ArcGIS layers, one OSM extract, one Census file, all keyless. Every ArcGIS layer answered with
CORS for `Origin: http://localhost:8140` (§4), so `server.mjs` is a static server and opens no upstream
sockets. **Receptor and access layers are fetched per site at runtime** (bounding box + 1,000 ft, paged past
`maxRecordCount`) — fetch time shown, last good copy per site kept in memory and `localStorage` (try/catch).
A **build-time snapshot** of the demo site's receptors and legs (`data/demo-snapshot.json`) backs the offline
suite and first paint, labelled *"snapshot 2026-11-12"* until the live fetch lands. "OID" is what each layer
reports — **never assumed**.

| # | Role | Authority | URL (layer) | Fields used | OID | Vintage shown | Cadence | Empty state | Trap |
|---|---|---|---|---|---|---|---|---|---|
| D1 | Site picker + residences (§65098(e)(1)) | San Bernardino County (Assessor / GIS) | `services.arcgis.com/aA3snZwJfFkVyDuP/arcgis/rest/services/Parcels_for_San_Bernardino_County/FeatureServer/0` | `ParcelNumber, Acreage, AssessClass, AssessDescription, Zoning, Jurisdiction` | `OBJECTID` | layer edit 2026-09-30 | county refresh | outside the county → draw (§2.7) | T4 zoning reads "CITY OF FONTANA"; T5 duplicate APNs; max 1000; 840,110 rows — envelope only |
| D2 | Schools (e)(2) | CDE | `services3.arcgis.com/fdvHcZVgB2QSRNkL/arcgis/rest/services/SchoolSites2526/FeatureServer/0` | `SchoolName, SchoolLevel, Status` | `OBJECTID` | 2025-26 school year (edit 2026-07-09) | annual | "no school within 900 ft" | point, not parcel |
| D3 | Daycare (e)(3) + live-in care (e)(5) | CDSS Community Care Licensing | `services.arcgis.com/XLPEppdz2H9dOiqp/arcgis/rest/services/CDSS_CCL_Facilities/FeatureServer/0` | `NAME, FAC_TYPE_DESC, FAC_NBR, STATUS, CAPACITY` | `ObjectId` | layer edit (2026-11-10) | frequent | — | T6 0,0 rows; T7 `STATUS` undecodable; no family child-care homes (horizon) |
| D4 | Hospitals (e)(6) + nursing / hospice (e)(5) | HCAI | `services5.arcgis.com/fMBfBrOnc6OOzh7V/arcgis/rest/services/Current_Healthcare_Facility_Listing/FeatureServer/0` | `FACILITY_NAME, LICENSE_CATEGORY_DESC, FACILITY_STATUS_DESC` | `ObjectId` | edit 2026-10-14 | monthly | — | T6 0,0 rows |
| D5 | Public parks (e)(4) | GreenInfo Network (CPAD 2024a) | `services1.arcgis.com/4ZKi1B1zTblbwgWB/arcgis/rest/services/cpad_2024a_holdingsgdb/FeatureServer/0` | `SITE_NAME, AGNCY_NAME, AGNCY_LEV, ACCESS_TYP` | `OBJECTID` | CPAD 2024a | annual | — | no "children" attribute (horizon); disclaimer credit |
| D6 | State truck network | Caltrans | `caltrans-gis.dot.ca.gov/arcgis/rest/services/CHhighway/Truck_Network/FeatureServer/0` | `RT, DESIG, BEGIN_LOCA, END_LOCATI` | `OBJECTID` | **"fetched <date>"** — no edit date in the service | irregular | — | ACAO reflects the Origin; 825 rows, one page |
| D7 | Local truck routes (Fontana) | City of Fontana | `services1.arcgis.com/XhE4Nx2bBPScQrhF/arcgis/rest/services/Truck_Route_WFL1/FeatureServer/4` | `SNG_ST_STR, SNG_ST_TY, SNG_COM_ID` | `OBJECTID` | edit 2022-06-28 | rare | "not published here" outside the layer extent | T8 layer ids 4 and 10 (no 0); licence field empty — a public agency's statutory publication, credited "City of Fontana" |
| D8 | County adopted truck routes | San Bernardino County | `services.arcgis.com/aA3snZwJfFkVyDuP/arcgis/rest/services/County_Truck_Routes/FeatureServer/0` | `st_name, type` | `OBJECTID` | adopted 2025-12-16 (edit 2026-01-27) | rare | unincorporated land only | 13 rows |
| D9 | Road class (§65098.2.7 context) | Caltrans (HPMS functional classification) | `caltrans-gis.dot.ca.gov/arcgis/rest/services/CHhighway/CRS_Functional_Classification/FeatureServer/0` | `F_System, RouteID` | `OBJECTID` | "fetched <date>" | — | "no classified road within 100 ft" | 779,834 rows — envelope only; `F_System` has no domain (decode table in §2.3) |
| D10 | Region + city frames | CA State Geoportal (cities); CA counties | `services1.arcgis.com/jUJYIo9tSA7EHvfZ/arcgis/rest/services/California_Incorporated_City_Boundaries/FeatureServer/0` · `services.gis.ca.gov/arcgis/rest/services/Boundaries/CA_Counties/FeatureServer/0` | `CITY, COUNTY` · county name field read from the layer | `OBJECTID` | edit 2025-02-26 · — | — | — | counties: a guessed `NAME` filter 400s — read the field list |
| D11 | City zoning hint | City of Fontana | `services1.arcgis.com/XhE4Nx2bBPScQrhF/arcgis/rest/services/Zoning2/FeatureServer/1` · specific plans `…/LandUseSpecificPlan_021616/FeatureServer/0` | `FINAL_ZONE` · `SP_NAME` | `FID` · `OBJECTID` | edit 2025-01-09 | — | outside Fontana: "no zoning layer bound" | OID is **`FID`**; a hint the user confirms, never the zoning path itself |
| D12 | Burden | OEHHA CES 4.0 (adopted) · CES 5.0 draft | `services1.arcgis.com/PCHfdHz4GlDNAhBb/arcgis/rest/services/CalEnviroScreen_4_0_Results_/FeatureServer/0` · `…/CES5_Draft/FeatureServer/0` | `tract, CIscoreP` · `tract, CIscore_Pctl` | `OBJECTID` | CES 4.0 (2021 release) · "5.0 draft" | — | — | different tract vintages (2010 vs 2020 numbering, §4.4) |
| D13 | Contamination | DTSC EnviroStor | `services3.arcgis.com/Oy2JTCD10wkoelxS/arcgis/rest/services/Envirostor_Public_Data_Export/FeatureServer/0` (cleanup) · `/1` (hazardous waste) | `project_name, site_type, status` · `facility_name, facility_status` | `OBJECTID` | edit 2026-11-11 | daily | "no site within 1 mi" | T9 field names are lower-case; an invalid field 400s and must not read as "none" |
| D14 | Hazard | CGS | `services.gis.ca.gov/arcgis/rest/services/GeoscientificInformation/Fault_Lines/MapServer/4` · `…/Liquefaction/MapServer/0` and `/4` (Unevaluated) | geometry only | `objectIdField` **null** (ids say `OBJECTID`) | no edit date | — | "not evaluated by CGS" | T10 polygon queries 403 — envelope or point only; zero ≠ outside |
| D15 | Land | DLRP | `gis.conservation.ca.gov/server/rest/services/DLRP/CaliforniaImportantFarmland_2022/FeatureServer/0` · `…/CaliforniaWilliamsonActEnrollment_2025/FeatureServer/9` | `polygon_ty` (D = Urban & Built-Up …) · presence | `OBJECTID` | 2022 · 2025 | biennial · annual | — | Williamson layer index 9 |
| D16 | Water system | State Water Board | `gispublic.waterboards.ca.gov/portalserver/rest/services/Drinking_Water/California_Drinking_Water_System_Area_Boundaries/FeatureServer/0` | `WATER_SYSTEM_NAME, WATER_SYSTEM_NUMBER, VERIFIED_STATUS` | **`OBJECTID_1`** | per-row `LAST_EDITED_DATE` | — | — | OID is not `OBJECTID` |
| D17 | Substations | OpenStreetMap contributors (ODbL) via Overpass | `overpass-api.de/api/interpreter` — `power=substation` around the site, **build-time** for the demo snapshot and on demand per site | `name, voltage, operator` | — | `osm3s.timestamp_osm_base` | live | "none within 5 mi in OSM" | T11 Overpass 502 at capacity — retry, then last good |
| D18 | Labour | US Census LEHD LODES8 + TIGERweb tracts | `lehd.ces.census.gov/data/lodes/LODES8/ca/wac/ca_wac_S000_JT00_2023.csv.gz` (no CORS — **build-time** tract table `data/lodes-wac-2023-tract.json`) · `tigerweb.geo.census.gov/arcgis/rest/services/TIGERweb/Tracts_Blocks/MapServer/10` (`GEOID, INTPTLAT, INTPTLON`) | `C000, CNS05, CNS08` | TIGERweb `objectIdField` null (ids `OBJECTID`) | LODES 2023 (file 2025-12-03) | annual | — | tract internal point, not block — said in the chip |

**Recorded absent (cited absences in the Layers list):** GeoTracker (the Water Board half of the Cortese
list) — not keyless; SCAQMD Rule 2305 warehouse list — no public register found; in-home (family) child
care — not in the CCL layer; SCAG 2019 land use by parcel — a cross-check for residences, not bound (the
county layer is newer, 2026-09-30).

## 4. Verify — commands and literal responses

All requests from Node 20 / Python 3.12 with `Origin: http://localhost:8140`. Every line below is verbatim
as printed; the only edits are omitted lines and very long JSON rows cut with `…`.

### 4.1 Every bound ArcGIS layer — count, OID, page size, CORS (2026-11-12)

```
started 2026-11-12T08:12:58.188Z finished 2026-11-12T08:15:24.373Z
cde-public-schools-2526              200 count 9946    ids 9946    oid OBJECTID  /OBJECTID   max 2000   acao *
cdss-ccl-facilities                  200 count 37897   ids 37897   oid ObjectId  /ObjectId   max 1000   acao *
hcai-healthcare-facilities           200 count 10961   ids 10961   oid ObjectId  /ObjectId   max 1000   acao *
cpad-2024a-holdings                  200 count 139106  ids 139106  oid OBJECTID  /OBJECTID   max 2000   acao *
sbco-parcels                         200 count 840110  ids 840110  oid OBJECTID  /OBJECTID   max 1000   acao *
caltrans-truck-network               200 count 825     ids 825     oid OBJECTID  /OBJECTID   max 2000   acao http://localhost:8140
ca-counties                          200 count 58      ids 58      oid OBJECTID  /OBJECTID   max 1000   acao http://localhost:8140
ca-incorporated-cities               200 count 483     ids 483     oid OBJECTID  /OBJECTID   max 2000   acao *
ces-4-0                              200 count 8035    ids 8035    oid OBJECTID  /OBJECTID   max 2000   acao *
ces-5-0-draft                        200 count 9106    ids 9106    oid OBJECTID  /OBJECTID   max 2000   acao *
envirostor-0                         200 count 14062   ids 14062   oid OBJECTID  /OBJECTID   max 2000   acao *
envirostor-1                         200 count 906     ids 906     oid OBJECTID  /OBJECTID   max 2000   acao *
```

```
GET https://services.gis.ca.gov/arcgis/rest/services/GeoscientificInformation/Fault_Lines/MapServer/4?f=json   [Origin: http://localhost:8140 · UA strata-in03-probe/1.0]   probed 2026-11-12T07:53:21.783Z
  HTTP 200 · 1034 ms · Access-Control-Allow-Origin: http://localhost:8140
  objectIdField (layer JSON) None · returnIdsOnly objectIdFieldName OBJECTID
  count(where=1=1) 547 · objectIds returned 547
GET https://services.gis.ca.gov/arcgis/rest/services/GeoscientificInformation/Liquefaction/MapServer/0?f=json   [Origin: http://localhost:8140 · UA strata-in03-probe/1.0]   probed 2026-11-12T07:53:24.819Z
  HTTP 200 · 6119 ms · Access-Control-Allow-Origin: http://localhost:8140
  objectIdField (layer JSON) None · returnIdsOnly objectIdFieldName OBJECTID
  count(where=1=1) 738 · objectIds returned 738
GET https://gispublic.waterboards.ca.gov/portalserver/rest/services/Drinking_Water/California_Drinking_Water_System_Area_Boundaries/FeatureServer/0?f=json   [Origin: http://localhost:8140 · UA strata-in03-probe/1.0]   probed 2026-11-12T07:53:32.667Z
  HTTP 200 · 2071 ms · Access-Control-Allow-Origin: http://localhost:8140
  objectIdField (layer JSON) OBJECTID_1 · returnIdsOnly objectIdFieldName OBJECTID_1
  count(where=1=1) 5086 · objectIds returned 5086
GET https://gis.conservation.ca.gov/server/rest/services/DLRP/CaliforniaImportantFarmland_2022/FeatureServer/0?f=json   [Origin: http://localhost:8140 · UA strata-in03-probe/1.0]   probed 2026-11-12T07:53:53.653Z
  HTTP 200 · 880 ms · Access-Control-Allow-Origin: http://localhost:8140
  objectIdField (layer JSON) OBJECTID · returnIdsOnly objectIdFieldName OBJECTID
  count(where=1=1) 170177 · objectIds returned 170177
GET https://gis.conservation.ca.gov/server/rest/services/DLRP/CaliforniaWilliamsonActEnrollment_2025/FeatureServer/9?f=json   [Origin: http://localhost:8140 · UA strata-in03-probe/1.0]   probed 2026-11-12T07:54:22.061Z
  HTTP 200 · 263 ms · Access-Control-Allow-Origin: http://localhost:8140
  objectIdField (layer JSON) OBJECTID · returnIdsOnly objectIdFieldName OBJECTID
  count(where=1=1) 123980 · objectIds returned 123980
GET https://tigerweb.geo.census.gov/arcgis/rest/services/TIGERweb/Tracts_Blocks/MapServer/10?f=json   [Origin: http://localhost:8140 · UA strata-in03-probe/1.0]   probed 2026-11-12T07:54:34.680Z
  HTTP 200 · 1112 ms · Access-Control-Allow-Origin: http://localhost:8140
  objectIdField (layer JSON) None · returnIdsOnly objectIdFieldName OBJECTID
  count(where=STATE='06') 9129 · objectIds returned 9129
```

Field lists as returned (the fields §2/§3 read):

```
SchoolSites2526/0      OBJECTID:OID … SchoolName:String SchoolType:String Status:String … SchoolLevel:String … Latitude:Double Longitude:Double
CDSS_CCL_Facilities/0  FAC_LATITUDE:String FAC_LONGITUDE:String FAC_NBR:Integer TYPE:Integer PROGRAM_TYPE:String STATUS:Integer CLIENT_SERVED:Integer CAPACITY:Integer NAME:String … FAC_TYPE_DESC:String ObjectId:OID
Current_Healthcare_Facility_Listing/0  … FACILITY_NAME:String … FACILITY_STATUS_DESC:String … LICENSE_CATEGORY_DESC:String LATITUDE:Double LONGITUDE:Double ObjectId:OID
cpad_2024a_holdingsgdb/0  OBJECTID:OID … AGNCY_NAME:String AGNCY_LEV:String AGNCY_TYP:String … SITE_NAME:String … ACCESS_TYP:String …
Parcels_for_San_Bernardino_County/0  OBJECTID:OID ParcelNumber:String OwnerName:String … Acreage:Double … Zoning:String ZoningDescription:String Jurisdiction:String … AssessDescription:String AssessClass:String
Truck_Network/0        OBJECTID:OID RT:String DT:String CNY:String … DESIG:String KPRA:String BEGIN_LOCA:String END_LOCATI:String COMMENT:String
CalEnviroScreen_4_0_Results_/0  OBJECTID OBJECTID_1 tract ACS2019TotalPop CIscore CIscoreP CIdecile CIvigintile ozone ozoneP pm pmP diesel dieselP …
```

### 4.2 The headline — the demo site's envelope (the aha)

Candidate search (vacant county-class INDUSTRIAL parcels ≥ 12 ac whose representative point is inside
Fontana's city polygon; residential parcels from D1; EPSG:2229 feet):

```
city area sqmi 43.344271296233494
candidates 329
in city 102
484851 025614145 20.25 res<=900 73 res<300 2 nearest ft 100 eligible % 84.5 site sqft 882038
532422 023208158 12.120000000000001 res<=900 148 res<300 37 nearest ft 59 eligible % 63.2 site sqft 526594
762695 023806230 19.05 res<=900 0 res<300 0 nearest ft None eligible % 100.0 site sqft 839288
796812 023618117 19.25 res<=900 221 res<300 33 nearest ft 146 eligible % 88.8 site sqft 838587
797102 023619125 20.41 res<=900 323 res<300 62 nearest ft 143 eligible % 78.3 site sqft 881908
830249 025613125 70.13 res<=900 99 res<300 30 nearest ft 50 eligible % 90.8 site sqft 3054793
```

*(6 of 14 vacant candidates shown; APN 0232-081-58 was set aside because its nearest "receptor" is the
Pacific Electric Trail — a CPAD holding at 0 ft whose status as a park primarily used by children the
register cannot tell, which would make the demo turn on a horizon item.)* The chosen site, every receptor
class (§2.3), both zoning paths:

```
probed 2026-11-12T08:45:13.941265+00:00 · Origin http://localhost:8140 · all distances EPSG:2229 (US ft), site boundary to receptor geometry
== site OBJECTID 797102 APN 023619125 · INDUSTRIAL / VACANT LAND · Acreage 20.41 · Zoning "CITY OF FONTANA" · centroid -117.48669,34.04923 · area 881,908 sq ft
receptors within 900 ft of the site boundary: {'residence (parcel)': 323}
   nearest: residence (parcel) · 023727121 · 143 ft
   nearest: residence (parcel) · 023727122 · 143 ft
   nearest: residence (parcel) · 023727208 · 143 ft
   nearest: residence (parcel) · 023727209 · 143 ft
   nearest: residence (parcel) · 023727210 · 143 ft
industrial ≥ 250k sq ft — §65098.1(a)(3) 300 ft: receptors whose ring reaches the site {'residence (parcel)': 62} · dock-eligible 690,537 of 881,908 sq ft = 78.3 %
not industrial / rezone — §65098.1(b)(3),(c)(3) 500 ft: receptors whose ring reaches the site {'residence (parcel)': 157} · dock-eligible 436,286 of 881,908 sq ft = 49.5 %
buffer §65098.2 50 ft (a)/(d): receptors closer than 50 ft: 0
buffer §65098.2 100 ft (b)/(c): receptors closer than 100 ft: 0
Caltrans truck network: 6 segments within 40,000 ft envelope · nearest Rte 10 DESIG NN (Los Angeles / San Bernardino County Line → San Bernardino / Riverside County Line) at 5,720 ft = 1.08 mi straight-line
```

```
where ParcelNumber='023619125' -> 1 row(s), OBJECTID [797102]
duplicate check ParcelNumber='025506128' -> {'count': 2}
residential parcels within 900 ft: 323 {'SINGLE FAMILY RESIDENTIAL': 323}
site inside the 900 ft reach: 881,908 sq ft = 100.0 % · beyond reach 0.0 %
site bbox 1,273 ft E-W × 704 ft N-S · perimeter 3,876 ft
```

### 4.3 Access — local and county truck routes, road class (new feeds, probed 2026-11-12)

```
### fontana-truck-route  https://services1.arcgis.com/XhE4Nx2bBPScQrhF/arcgis/rest/services/Truck_Route_WFL1/FeatureServer  ACAO * · 656 ms · layers [(10, 'Bridges'), (4, 'Local truck routes')]
  layer 4 Local truck routes · esriGeometryPolyline · sr 102100 · objectIdField OBJECTID · returnIdsOnly objectIdFieldName OBJECTID · count 1107 · maxRecordCount 2000 · lastEdit 2022-06-28T14:16:17.152000+00:00 · ACAO *
   extent 4326 [-117.5311, 34.0335, -117.4053, 34.1824]
   SNG_COM_ID: CALTRANS 510 · 1473 10 · 3324 10 · 3303 10 · 4496 7 · 1481 5 · 1108 5 · 3297 5 · 3646 5 · 1067 5 · 3963 5 · 1487 5 
   SNG_ST_STR: CA-210 194 · I-15 166 · I-10 150 · ALDER 145 · CITRUS 56 · ARROW 55 · SIERRA 46 · FOOTHILL 45 · BASELINE 41 · SAN BERNARDINO 35 · SLOVER 29 · CHERRY 29 
### fontana-zoning  https://services1.arcgis.com/XhE4Nx2bBPScQrhF/arcgis/rest/services/Zoning2/FeatureServer  ACAO * · 520 ms · layers [(1, 'Zoning')]
  layer 1 Zoning · esriGeometryPolygon · sr 102645 · objectIdField FID · returnIdsOnly objectIdFieldName FID · count 458 · maxRecordCount 1000 · lastEdit 2025-01-09T23:56:16.073000+00:00 · ACAO *
   FINAL_ZONE: SP 177 · P-PF 66 · R-2 26 · M-1 25 · R-4 20 · C-2 19 · R-5 18 · R-1 18 ·   13 · C-1 12 · R-PC 11 · FBC 10 
### sbco-truck-routes  https://services.arcgis.com/aA3snZwJfFkVyDuP/arcgis/rest/services/County_Truck_Routes/FeatureServer  ACAO * · 500 ms · layers [(0, 'County_TruckRoutes_adopted_251216')]
  layer 0 County_TruckRoutes_adopted_251216 · esriGeometryPolyline · sr 102645 · objectIdField OBJECTID · returnIdsOnly objectIdFieldName OBJECTID · count 13 · maxRecordCount 2000 · lastEdit 2026-01-27T20:17:28.661000+00:00 · ACAO *
   extent 4326 [-117.5244, 34.0293, -117.2006, 34.1049]
   type: County Truck Route 13 
Fontana truck item modified 1690309816000 licence '' snippet Truck routes for the city of fontana
Fontana zoning item modified 1766010294000 licence '' snippet Zoning
```

```
ACAO http://localhost:8140 layers [(0, 'CRS - Functional Classification')]
layer 0 CRS - Functional Classification · esriGeometryPolyline · objectIdField OBJECTID · idsOnly OBJECTID · count 779834 · maxRecordCount 2000 · lastEdit None
   fields: OBJECTID:OID EventID:String RouteID:String F_System:SmallInteger Shape__Length:Double County_label:String Caltrans_District:SmallInteger
   within 300 ft of the site: 31 ft · {'F_System': 7}
   within 300 ft of the site: 34 ft · {'F_System': 4}
   within 300 ft of the site: 36 ft · {'F_System': 4}
```

### 4.4 The legs at the demo site

```
probed 2026-11-12T08:47:05.077067+00:00 · site APN 023619125 (OBJECTID 797102) · centroid -117.48669,34.04923
parcel row: {'ParcelNumber': '023619125', 'Acreage': 20.41, 'Zoning': 'CITY OF FONTANA', 'ZoningDescription': 'City of Fontana', 'Jurisdiction': 'City of Fontana', 'AssessDescription': 'VACANT LAND', 'AssessClass': 'INDUSTRIAL', 'BaseYear': '2000', 'OwnerName': 'Protected Per CA Gov Code 7928.205 '}
Fontana zoning intersecting the site: [('SP', ' ', 100.0)]
Fontana local truck routes (non-Caltrans rows): 45 within 5,280 ft · nearest 52 ft = 0.01 mi · {'OBJECTID': 1637, 'SNG_ST_STR': 'JURUPA', 'SNG_ST_TY': 'AVE', 'SNG_COM_ID': '2055'}
SB County adopted truck routes (unincorporated): 5 within 15,840 ft · nearest 7,254 ft = 1.37 mi · {'OBJECTID': 9, 'st_name': 'Cherry Ave', 'type': 'County Truck Route'}
Caltrans truck network: 4 within 40,000 ft · nearest 5,720 ft = 1.08 mi · {'OBJECTID': 108, 'RT': '10', 'DESIG': 'NN'}
Water system at centroid: [{'OBJECTID_1': 9182773, 'SABL_PWSID': 'CA3610041', 'BOUNDARY_TYPE': 'Water Service Area', 'WATER_SYSTEM_NUMBER': 'CA3610041', 'WATER_SYSTEM_NAME': 'SAN GABRIEL VALLEY WC - FONTANA', … 'POPULATION': 228270, … 'SERVICE_CONNECTIONS': 47098, … 'VERIFIED_STATUS': 'Not Verified', …}]
Important Farmland 2022 at centroid: [{'OBJECTID': 6525420, 'county_nam': 'sbd', … 'polygon_ty': 'D', … 'upd_year': '2022', 'PopupInfo': '… <b>Farmland Type:</b> Urban and Built-Up Land …'}]
Williamson Act 2025 at centroid: none
CGS Liquefaction Unevaluated Areas (layer 4) at centroid: [{'OBJECTID': 2587}]
CGS Liquefaction ZRI (layer 0) at centroid: none
CGS Alquist-Priolo EFZ (layer 4, 1 mi): 0 within 5,280 ft · none in envelope
CES 5.0 draft at centroid: [{'OBJECTID': 5995, 'tract': 6071002609, 'ZIP': 92337, 'AppoxLoc': 'Fontana', 'county': 'San Bernardino', … 'CIscore': 48.0386795127293, 'CIscore_Pctl': 85.1810831764315, … 'DieselPM_Pctl': 86.2701989666923, …}]
```

```
CES4 fields (first 20): ['OBJECTID', 'OBJECTID_1', 'tract', 'ACS2019TotalPop', 'CIscore', 'CIscoreP', 'CIdecile', 'CIvigintile', 'ozone', 'ozoneP', 'pm', 'pmP', 'diesel', 'dieselP', 'pest', 'pestP', 'RSEIhaz', 'RSEIhazP', 'traffic', 'trafficP']
CES 4.0 at centroid: {'tract': 6071002601, 'CIscore': 37.40476150776, 'CIscoreP': 71.2052445789208, 'dieselP': 78.3074051026758}
Specific plan layers [(0, 'Fontana.COF.SpecificPlan')]
 SP layer 0 at centroid: [{'OBJECTID': 434, 'PERIMETER': None, 'NEWSP_': None, 'NEWSP_ID': None, 'SP_NAME': 'SOUTHWEST INDUSTRIAL PARK S.P.'}] ACAO *
```

```
EnviroStor layer 0 (cleanupsites, esriGeometryPoint): 11 in ±0.03° box  · nearest 190 ft = 0.04 mi · {'project_name': 'American Metal Recycling', 'site_type': 'Voluntary Cleanup', 'status': 'Certified O&M - Land Use Restrictions Only'}
EnviroStor layer 1 (hazardouswastesites, esriGeometryPoint): 4 in ±0.03° box  · nearest 7,139 ft = 1.35 mi · {'OBJECTID': 794, 'epa_id': 'CAD982484933', 'facility_name': 'ECOLOGY CONTROL INDUSTRIES', … 'facility_type': 'Historical - Non-Operating', 'facility_status': 'CLOSED', …}
Overpass power=substation within 5 mi (attempt 1): 200 · 23 · 37565 ms · ACAO * · osm_base 2026-11-12T08:48:02Z
   1.98 mi · way 1221495142 · name=Declez Substation · voltage=66000 · operator=Southern California Edison
   2.08 mi · way 1294858690 · name=Strip Substation · voltage=66000 · operator=Southern California Edison
```

```
WAC 200 6308415 B 31.379067s
TIGERweb tracts in box 498 · internal point within 10 mi 234
LODES8 WAC 2023 S000 JT00 — jobs at workplaces in tracts whose internal point is within 10 mi straight-line: 560,054 total · CNS08 transportation & warehousing 98,278 · CNS05 manufacturing 40,405
```

> **Name the origin and the extent of every leg.** The probe above measured the substation
> and the LODES ring **from the site centroid**, and the app does the same (**substation 1.98 mi**,
> about **233 tracts · 559,816 jobs** when the ring is cut in the browser); measured from the site boundary — the setback rings' origin —
> they read **1.91 mi** and **241 tracts**. So the chip names its origin: *"substation 1.98 mi from the site
> centre"*, *"jobs within 10 mi of the site centre"*. Likewise the Fontana truck-route count:
> **45 segments within 5,280 ft** here, **51** in a bounding-box fetch — a count names its extent
> (radius or box), never just "segments nearby".

### 4.5 Receptor registers — what they hold and cannot hold

```
CDSS_CCL_Facilities/0    FAC_TYPE_DESC: RESOURCE FAMILY HOME 166 · ADULT RESIDENTIAL 76 · DAY CARE CENTER 62 ·
                         RESIDENTIAL-ELDERLY 37 · INFANT CENTER 14 · SCHOOL-AGE DC CENTER 12 · SHORT TERM RESIDENTI 10 ·
                         SMALL FAMILY HOME 5 · GROUP HOME 3 · SOCIAL REHABILITATIO 2 · FOSTER FAMILY AGENCY 2 ·
                         ADOPTION AGENCY 2 · ADULT DAY CARE 2 · TRANSITIONAL HOUSING 1
                         -> NO "FAMILY CHILD CARE HOME" type in the layer: in-home daycare = evidence horizon
HCAI facilities          LICENSE_CATEGORY_DESC: Home Health 10 · Dialysis 7 · Community Clinic 3 · Hospice 2 · SNF 2 ·
                         Free Clinic 1 · General Acute Care Hospital 1      statewide LATITUDE 0/null -> 8
CPAD 2024a Holdings      AGNCY_TYP: City Agency 111 · County Agency 61 · Water District 1   (no children's-park flag)
SB County Parcels/0      AssessClass: SINGLE FAMILY RESIDENTIAL 88905 · INDUSTRIAL 3926 · COMMERCIAL 3258 ·
                         MULTIPLE FAMILY RESIDENTIAL 1747 · AGRICULTURAL 1091 · PUBLIC FACILITIES 1022 · MULTIPLE ZONINGS 283 …
```

```
STATUS x PROGRAM_TYPE:  3: CHILD CARE 12683 · ADULT AND SENIOR 16548 · CHILDRENS RESIDENTIAL 1216
                       12: CHILDRENS RESIDENTIAL 6240 (RESOURCE FAMILY HOME 6239 · FOSTER FAMILY AG-SUB 1)
CCLD transparency API  GET https://www.ccld.dss.ca.gov/transparencyapi/api/FacilityDetail/<FAC_NBR>
                       200 · ~1–2 s · ACAO * · keyless · ONE facility per call
  STATUS 3  306007055 -> "Licensed"     198018558 -> "Licensed"     376701626 -> "Pending"
  STATUS 4  337900346 -> "Provisional License"  93623346 -> "Licensed"  344500640 -> "Licensed"
  STATUS 12 909424377 -> "Facility Number Not Found"   (resource family homes are not published)
```

```
Liquefaction/MapServer layers: 0 Liquefaction ZRI · 1 "< 1:24000" · 2 Liquefaction ZRI · 3 Liquefaction And
  Landslide Overlap Areas · 4 Unevaluated Areas
Point -117.435,34.092 (Fontana civic centre) in layer 4                    -> {"count":1}
GET with the Fontana polygon (5,235-char URL) on layers 0/2/3/4           -> 403 (WAF); POST also 403
```

### 4.5b The Concentration Region, both versions (bill text, tags stripped)

```
202520260SB415 200 145829
202320240AB98 200 124357
202520260SB415:
(h) “Warehouse concentration region” includes the unincorporated areas within the Counties of Riverside and San Bernardino and the Cities of Chino, Colton, Fontana, Jurupa Valley, Moreno Valley, Ontario, Perris, Rancho Cucamonga, Redlands, Rialto, Riverside, and San Bernardino.
202320240AB98:
  the Counties of Riverside and San Bernardino and the Cities of Chino, Colton, Fontana, Jurupa Valley, Moreno Valley, Ontario, Perris, Rancho Cucamonga, Redlands, Rialto, Riverside, and San Bernardino.
```

### 4.6 Theme contrast (measured, §2.4) — worst case

```
worst 5.37
```

### 4.7 Traps (numbered; §5 and §6 refer to them)

- **T1 — The statute's codified-section pages refuse scripted clients (403); the bill-text pages answer.**
  Read and re-read §65098 ff. on the AB 98 / SB 415 bill-text pages.
- **T2 — The rule version is chosen by facts no register holds** (entitlement start, approval date, a
  receptor's permit date). The user states them; the app labels the result "on your stated dates".
- **T3 — §65098.2 is the buffer, not the setback.** The setback distances are §65098.1(a)(3)/(b)(3)/(c)(3).
- **T4 — The county parcel layer's `Zoning` reads `CITY OF FONTANA` for incorporated land** — it holds no
  city zoning. Fontana's own zoning layer reads `SP` for the demo site; the governing designation is the
  Southwest Industrial Park Specific Plan. The zoning path is a stated parameter with the city layer as a hint.
- **T5 — Duplicate APN rows in the county parcel layer** (`ParcelNumber='025506128'` → 2 rows). Key the
  site by APN, dedupe receptors by APN, never by `OBJECTID`.
- **T6 — Null-island rows**: CCL and HCAI layer extents touch 0,0; drop and count rows outside California.
- **T7 — CCL `STATUS` is an undecodable integer**: the same code returns "Licensed", "Pending",
  "Provisional License". Do not filter on it except to exclude `12` (foster homes — not an AB 98 class, not published).
- **T8 — Layer index is not 0**: Fontana truck routes are layer **4** (bridges 10); Williamson is layer 9;
  Fontana zoning is layer 1 with OID **`FID`**; the water systems OID is **`OBJECTID_1`**.
- **T9 — An error response must never read as an empty result.** EnviroStor field names are lower-case
  (`project_name`, `site_type`, `status`); an upper-case `outFields` returns HTTP 200 with an `error` object
  and **no `features`**, which a naive pager reports as "no site within 1 mi". Found in this part: the first
  run said "none in envelope" at 1 mi; the corrected run found a cleanup site at **190 ft**. Every fetch
  checks for `error` and shows *"query failed"*, never "none". *(EnviroStor can also
  accept upper-case `outFields` and return lower-case attributes, so do not rely on case to raise the error;
  an unknown field still does — keep the guard, and keep the field names lower-case.)*
- **T10 — CGS MapServer: polygon queries 403 (WAF); zero in a zone ≠ outside.** Query with an envelope or a
  point; check Unevaluated Areas (layer 4) before any "outside" wording.
- **T11 — Overpass answers 502 "at capacity"** at random; retry with backoff, then last good copy.
- **T12 — Caltrans truck network and functional classification carry no edit date**; the vintage chip
  reads "fetched <date>". The Caltrans layers reflect the request's Origin in ACAO (not `*`).
- **T13 — CES 4.0 and the CES 5.0 draft use different tract numbering** (the demo site: 4.0 tract
  `6071002601`, 5.0 draft tract `6071002609`); look each up at the site, never join them by tract id.
- **T14 — The nearest receptor is a tie.** At least five residential parcels sit at ≈ 143 ft from the demo
  site. Show the distance, never one parcel as "the" nearest; tests assert the distance (±3 ft), never the
  identity.
- **T15 — `resultOffset` paging without `orderByFields` repeats rows.** The parcel fetch for the demo bbox
  + 3,000 ft returned 1,515 rows of which 1,392 were unique. Order every paged read on the layer's recorded
  OID field, then dedupe by APN (T5).
- **T16 — Clipping a polygon to the divider's half can leave empty parts.** `bboxClip` returns
  MultiPolygons with empty parts; MapLibre's worker throws on them and that side's source stops drawing.
  Drop empty parts before `setData`.
- **T17 — The SB 415 rule check is "not re-checked" on a 403 (T1).** The build and the live suite record a
  refusal as *not re-checked* — never a pass, never a mismatch — and the last recorded MATCH stands
  (`ruleCheckHistory` in the snapshot). A page that answers without the clause, or with another list, fails.

## 5. Build steps — the house vanilla pattern

Follow `strata/docs/guide/building-apps.md` §1 (the deliverable), §1b (the shell) and §2 (the rules that
make numbers trustworthy) exactly; this section adds only what is specific to this app. Port **8140**.

### 5.0 Guided wizard — the answers that set the defaults

| Question | Default for the demo |
|---|---|
| Site | APN `023619125` (parcel) |
| Use | Logistics use (warehouse) · 250,000 sq ft · zoning path **industrial** (hint: Fontana zoning `SP`, Southwest Industrial Park S.P. — confirm) |
| Rule A / B | `not-subject-65098-1-6` / `sb415-in-force` |
| Stated dates | none (chip: "dates not stated — version in force assumed" for B; side A's "not subject" reason then reads *"no dates stated — shown for comparison, not a finding that the chapter does not apply"* — it says *"on your stated dates"* only once dates are stated) |
| Theme | light; pair `vt-gray` / `vt-gray-dark` |

### 5.1 Prerequisites and vendoring

`cd strata && pnpm install && pnpm -r build`; vendor `@strata/map-controls` with
`node packages/map-controls/scripts/vendor.mjs <path-to>/app` — the script takes the **app directory** and
writes `app/map-controls/` itself (passing `…/app/map-controls` nests it one level too deep); prove it with
`check-drift.mjs <path-to>/app`. MapLibre GL JS **4.7.1** from a pinned CDN build (unpkg — a known limit: the
app does not paint offline); Turf **7.2.0** vendored to `app/vendor/turf.min.js`. **No jsPDF** — the sheet's
PDF is written by a dependency-free `pdf.mjs` (text + one embedded JPEG).

### 5.2 Build-time extracts (`tools/extract.mjs`, run once per vintage)

1. **Demo snapshot** — run the §4.2 / §4.4 queries for APN `023619125` and write `data/demo-snapshot.json`
   (site polygon in EPSG:4326, receptors within 900 ft by class with their geometry, legs, truck
   distances, each with `fetched_at` and layer vintage). The offline suite reads only this file.
2. **LODES tract table** — download the WAC 2023 file (no CORS, so never fetched by the browser), sum
   `C000`, `CNS05`, `CNS08` by the first 11 digits of `w_geocode`, write `data/lodes-wac-2023-tract.json`
   for California (≈ 9,100 tracts). The browser sums tracts whose TIGERweb internal point lies within 10 mi.
3. **Rule check** — fetch the SB 415 bill-text page, extract §65098(h)'s city list, assert it equals
   `rules.json` (T1); fail the build on a mismatch or a page without the clause; a 403 is *not re-checked* (T17).

### 5.3 Files

Everything — server, suites and build tools included — lives **inside `app/`**:

```
app/
  index.html            shell (header + rule line, map, divider, strips, footer); one inline module → globalThis.__app
  styles.css            tokens (§2.4), skeleton (§2.1), phone layout, divider below the cluster
  layers.mjs            LayerDescriptors (§2.5 Layers row) for 16 layers + 2 cited absences, MAP_CONTROLS_SPEC
  rules.json            §2.7 rule config
  envelope.mjs          pure: site + receptors + rule + use → envelope, rings, share, counts, nearest (§2.3)
  fetch-site.mjs        per-site paged queries ordered on the OID (T15), error ≠ empty (T9), last good copy
  divider.mjs           rule-divider (§2.9): clip boxes from screen x, side-tagged sources, empty parts dropped (T16)
  legs.mjs              leg strip (§2.7)
  sheet.mjs · pdf.mjs   export: PDF (dependency-free) + CSV + GeoJSON (§5.7)
  sitelist.mjs          the site-list import, parsed in the browser
  server.mjs            static server on 8140 only (no upstream proxy — every source answers CORS)
  test-render.mjs       offline suite · test-siting.mjs live suite · drive.mjs browser suite (CDP 9140)
  tools/extract.mjs     build-time extracts (§5.2)
  map-controls/         vendored 1.0.4, never edited · vendor/turf.min.js
  data/demo-snapshot.json · data/lodes-wac-2023-tract.json · shots/ (screenshots + the demo PDF)
  README.md             building-apps.md §5
```

### 5.4 `envelope.mjs` — the domain (pure, no DOM)

`computeEnvelope({ site, receptors, rule, use, zoningPath, sqft })` → `{ subdivision, setbackFt, bufferFt,
reachFt, envelope, setbackRing, bufferRing, reachRing, share, insideRing: {class: n}, withinReach: {class:
n}, nearest: {class, label, ft}, chip }`. Subdivision: use outside the chapter → none · industrial and sqft ≥
250,000 → (a) · industrial and < 250,000 → (d) · not industrial → (c) if the site is in the version's region,
else (b). Every number rounds once, at display. The offline suite runs it on the snapshot and asserts §4.2
within tolerance (share ±0.5 pp, nearest ±3 ft, counts exact).

### 5.5 `layers.mjs` — the map spec

ESRI `drawingInfo` per layer (simple renderers, `esriSMSCircle` for points, fills ≤ 64/255 — §2.4); parcels
and residences at `minScale` ≈ z15; receptors drawn only within 900 ft of the site (plus the full layer at
z ≥ 15 for context, off by default); `popupInfo` per receptor class (name, class, register, vintage, distance
to the site; CCL rows link to the CCLD lookup by `FAC_NBR`).

### 5.6 The divider, the strips and the site card

As §2.1 / §2.7 / §2.9. The divider is clamped between 5 % and 95 % of the map width and never enters the
cluster's column above its bottom edge + 12 px.

### 5.7 The export — the site screen sheet

- **PDF** (letter, portrait): title *"Site screen sheet — draft for the investment committee — screening
  only"*; site (APN or *drawn*), use parameters, stated dates; the map snapshot with the divider; the diff
  strip with chips; the leg strip; the horizon line; "Standards named"; data table (layer · publisher ·
  vintage · fetched); the not-of-record footer on every page.
- **CSV** `site_screen_<apn|drawn>_<yyyymmdd>.csv`: `figure,value,unit,rule_id,rule_version,section,value_ft,
  operative,source_url,layer,vintage,fetched_at,method,not_of_record`.
- **GeoJSON** `site_screen_<apn|drawn>_<yyyymmdd>.geojson`: site footprint, envelope A, envelope B, rings —
  each feature with `rule_id`, `source` (`parcel <APN>` | `drawn`), `draft: "investment committee — screening only"`.

### 5.8 Local state, and the optional write-back

Site, use parameters, stated dates, rule A/B, the imported site list: **local — not shared** (memory +
`localStorage`, try/catch; dates never in the URL). **Optional, never required:** write the footprint and
envelope as a feature layer to the customer's own ArcGIS (`@strata/auth-arcgis` — `assertEsriBackend`, a
short-lived referer-bound token; never stored or printed). Off in the demo; the signature loop never calls it.

### 5.9 Run

`node server.mjs` → `http://localhost:8140`. Only port 8140; the suites start and stop their own server.

## 6. Verify the app

The three harnesses of building-apps.md §3, and the build gate of §7. Each check below is a named assertion.

**Offline (`test-render.mjs`, deterministic, on the snapshot):** `envelope.mjs` reproduces §4.2 — share
78.3 % ±0.5 (300 ft; Turf gives 78.4 %) and 49.5 % ±0.5 (500 ft; Turf gives 49.7 %), 62 / 157 parcels
inside the ring, 323 within reach, nearest 143 ft ±3 (a tie — T14), truck 1.08 mi ±0.01; `not-subject` → 100 %; industrial < 250,000 sq ft → 100 % with the (d)
chip; rail-served → "the chapter does not reach this use"; the region per version (an incorporated city not
in the 12 is inside under `ab98-as-enacted`, outside under `sb415-in-force`); `rules.json` has 12 cities;
the banned-word list never appears in rendered text or the PDF text layer; every figure has a chip and a
vintage; T9 — a fetch returning `{error}` renders "query failed", never "none"; every §3 OID read from the
layer, never assumed; `check-drift.mjs` prints OK; no `openfreemap` string in the app.

**Live (`test-siting.mjs`, against the services):** every D-layer answers 200 with ACAO for
`http://localhost:8140`; counts, OIDs and `maxRecordCount` as §4.1 (drift reported, not failed, for counts);
the paged parcel fetch for the demo bbox crosses `maxRecordCount` and returns all rows; APN `023619125`
returns exactly one row; the Fontana truck layer is index 4; the CGS liquefaction layer 4 contains the
demo point; Overpass retry path (T11) exercised; the SB 415 city-list check (§5.2.3) passes — or is reported
SKIPPED *not re-checked (403, T1)*, never counted as a pass (T17).

**Browser (`drive.mjs`, headless Chrome over CDP) — general checks:** first paint shows the demo site
within 3 s from the snapshot, then "fetched hh:mm"; map-controls conformance (§2.5 Conformance row) green;
**the divider never overlaps the cluster or its open drawer** (bounding boxes); Esc order popup → tool →
drawer → rule menu → selection; the Layers/Basemap drawer is resizable by drag and arrow keys; light ↔ dark
swaps `vt-gray` ↔ `vt-gray-dark` and an explicit basemap pick survives a theme change; `draw` and `measure`
revert to identify on close; no request to OpenFreeMap, a geocoder or a router in the network log; no
sideways scroll at 390 px; contrast re-measured ≥ 4.5:1 in both modes; every designed state of §2.7 is
reachable and rendered (forced by URL flags in the test build); screenshots of first paint, the divider at
30 % / 70 %, dark mode and phone width are **looked at**, and the `vt-gray` over `osm` choice (§2.5) is confirmed on them. Run `node server.mjs 8140 &` then `CDP_PORT=9140 node drive.mjs 8140`;
`?offline=1` boots from the snapshot so the demo figures are fixed; one section boots live.

**Sector checks:** the footer sentence on screen and on every PDF page; the horizon line under every result;
CES 5.0 never shown without "draft — not adopted"; "straight-line" on every truck figure; the drawn
footprint labelled *drawn* in the map, the sheet and the GeoJSON; the imported site list never leaves the
browser (no request carries an APN except to the county parcel layer); the export titles carry "draft for
the investment committee — screening only".

**Demo path (the three moments, in the browser):** (1) open `/` → the site, region outline, 323 residential
parcels in reach, truck networks, legend with vintages — screenshot; (2) drag the divider from 80 % to 20 %
across the site → the right side shows the hatched 300 ft ring and the strip reads *100 % → 78.4 %, 62
residential parcels, nearest residence 143 ft, truck network 1.08 mi straight-line, local route 52 ft* with
chips — screenshot; flip the zoning path to *rezone* → *49.7 %* and the (b)/(c) chip; (3) Export ▾ → the
three files download; the PDF text contains the title, the footer and the horizon line. Headless Chrome has no
PDF viewer, so the PDF itself is saved to `shots/demo-3-sheet.pdf` and opened by hand; the suite takes no
screenshot of page 1.

**Watch-points:** at 390 px keep the header and the rule line compact, or they fill the first screen and push
the map below it; with the Layers/Basemap drawer open, keep side chip *B* clear of the drawer as well as the
divider and its handle; MapLibre loads from unpkg, so the app needs the network to paint.

## 7. Harvest — gaps into `strata/docs/troubleshooting.md`

Proposed entries (they reach the library in the sector merge, not from this recipe): **T9** (an `error`
object in an HTTP 200 must not read as an empty result — a pager must check `error` before `features`);
**T5** (duplicate parcel rows per APN on a county layer — key by APN); **T4** (a county parcel layer's
`Zoning` field can name the jurisdiction instead of a zone in incorporated areas); **T13** (two releases of
one index on different tract vintages — never join by tract id). Already harvested in this sector and
referenced here: T1, T6, T7, T8, T10, T11, T12. **Library gap noted:** the registry `swipe` widget overlays
two panes; a **single-map divider** (one map, two layer sets, clip by screen x) has no component — reported
for the library (§2.9 fallback), not built in the library here.

## 8. Sources

**Data** — every layer in §3 is in `.private/data_sources/data_sources_ca.md` (*Recipe-verified external
feeds — California-operated*) after the sector merge: D1, D3, D5, D6 and the CGS Unevaluated Areas layer
under their 2026-11-12 entries; **new in this recipe**, entered in that same section at the merge: City of Fontana
local truck routes (D7), San Bernardino County adopted truck routes (D8), Caltrans CRS Functional
Classification (D9), City of Fontana zoning and specific plans (D11). LODES8 and TIGERweb (D18) are in
`.private/data_sources/data_sources_national.md`. Shared feeds already recorded there by other recipes:
CDE schools, HCAI facilities, CES 4.0 / 5.0 draft, EnviroStor, CGS fault zones, DLRP farmland and
Williamson, water system boundaries, city and county frames, Overpass.

**Statute and standards (read 2026-11-12):** AB 98 (Stats. 2024, ch. 931) and SB 415 (Stats. 2025, ch. 316),
bill text on leginfo.legislature.ca.gov (`billTextClient.xhtml?bill_id=202320240AB98`, `…202520260SB415`) —
Gov. Code §65098, §65098.1, §65098.1.5, §65098.1.6, §65098.2, §65098.2.7, §65098.4, §65098.5, §65302.02;
CEQA Guidelines §15352(a); Gov. Code §65962.5 (Cortese list); OEHHA CalEnviroScreen 4.0; SCAQMD Rule 2305;
NAICS 2022 sector 493; FHWA HPMS functional system codes (the `F_System` decode).

**Library:** `recipes/README.md` (recipe anatomy) · `recipes/COMPONENT-MANIFEST.md` §3b (map controls) ·
`strata/docs/guide/app-design.md` · `strata/docs/guide/building-apps.md` · `strata/docs/troubleshooting.md` ·
`strata/packages/map-controls` README.
