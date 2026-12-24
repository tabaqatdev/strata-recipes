# Recipe — Airports & Aviation Operations (Transportation)

> **State: BUILT (§1 TR.17 · §2–§8 TR.18 · app 3c-1…3c-4 TR.19–TR.22, 2026-11-16; live 75 · offline 374 · browser 273, §6.1; rulings §6.2).** Buildable. Market US-California ·
> English only · read-only · house vanilla pattern · port 8162. **Self-contained:** builds with `strata/`,
> `recipes/`, `WebMaps/`, `.claude/` and `.private/data_sources/data_sources_*.md` only. The v1 app and
> recipe (July 2026) are frozen as version v1 beside this folder — read once for the study, never a source.

`Template: open-design "height-ladder"` — a vertical feet-MSL rail beside the map: pin + proposed
height → every ceiling that governs that spot, the binding one named, the margin in feet. Three pages:
**Constraints** (the ladder) · **Assets** (the airfield bench) · **Catchment** (ground access).

**Published brief** (category "Transportation"): "Airside and landside assets, catchment and constraints on
one map" · Standard (published): "ICAO / airport asset practice".

---

## 1. Study — the business, the decision, the number only this app gives

### 1.0 The one business question

> **For one spot near a California public-use airport and a proposed height, which federal notice slope,
> obstruction standard or Part 77 surface binds first, by how many feet, and whether the county's airport
> land use commission must review it — with the airport's assets and ground-access catchment around it —
> so the facility development lead at an FBO or cargo handler knows whether to file a 7460-1 before
> design, not after.**

The published line is answered literally: **constraints** = the ladder (page 1), **assets** = the airfield
bench (page 2), **catchment** = ground access (page 3). "On one map" = one map per page, each with the
standard controls. The protagonist is **the height axis**: the same hangar reads differently at 35 ft and
at 60 ft, and the rail shows the rung it crosses.

### 1.1 The decision it drives, and who makes it

- **Decision:** one of three, per structure, at pre-design — **file the 7460-1 now** (the height crosses a
  notice rung), **design below the binding rung** (and say by how many feet), or **take it to the county's
  land use commission early** (the spot lies in an airport influence area). The app ranks the rungs; the
  development lead decides; the FAA and the commission determine.
- **When it bites (read today, §1.3):** the 7460-1 is due **45 days before the earlier of construction
  start and the construction-permit application**. For a developer that makes notice a **pre-permit**
  item — the deadline is set by the day the building permit goes in, not the day the slab is poured. The
  app prints that sentence beside every *notice required* verdict.
- **Who decides:** the **facility development lead** of an FBO chain or an air-cargo handler — the person
  who takes a hangar, a warehouse or a crane lift from lease to design. The **user** is that lead or the
  planner on their team, asked after an FBO purchase or a new leasehold: *"how tall can the new hangar be
  on this pad before the FAA and the county get a say?"* An airport-planning consultancy uses it as a
  channel (screening before a full obstruction study). A city permit counter is a second audience, not
  the lead.
- **Cadence:** per project, at lease, at concept design and again before the permit application; a batch
  of a client's planned structures in one sitting for a portfolio review.
- **Buyer evidence:** California FBO purchases, new hangar openings and cargo-warehouse lease awards are
  on the public record in 2024–2026; named only in the internal brief.

### 1.2 How the market does this today — benchmarks read 2026-11-16

Each page was opened and read on that date. Products the v1 recipe named but that were **not re-read
today** (the single-airport public height maps, the overseas aerodrome-safeguarding permit pages, the
digital-twin vendors, the catchment-data vendors) are **not cited** here.

| Product / practice | What it does (as read) | Who it is for | A one-spot answer with every rung, its source and the referral gate? | Source |
|---|---|---|---|---|
| **ArcGIS Aviation Airports** (Esri) | "create 3D surfaces for airport obstacle analysis"; "create obstruction identification surfaces, obstacle charts, and signs/markings to specifications"; "automating obstacle surface creation and obstacle analysis"; analysis of "proposed construction projects that can impact airport airspace"; names CFR Part 77 under "Airport GIS compliance"; eTOD; no mention of Form 7460 | Airports and airport operators; "stakeholders and other agencies" | No — the airport's own surface production; no notice-deadline or county-referral answer on the page | esri.com product overview (undated page) |
| **Transoft SkySAFE** | "CAD-based" obstacle analysis against obstacle limitation surfaces; checks whether "buildings, cranes, and power lines" penetrate protected airspace and "reports the delta elevation above each surface"; surfaces for ICAO, EASA, FAA, Transport Canada; runs inside AutoCAD, Civil 3D and BricsCAD; cites FAA AC 150/5300-13B, **not Part 77** | "airport planners, operators and safety managers" | No — a licensed CAD tool on the airport side; a margin per surface, but no notice rung, no deadline, no county gate | transoftsolutions.com SkySAFE page (current release) |
| **FAA OE/AAA public site** (the filing system; its menu lists a Notice Criteria Tool) | On 2026-11-16 the public page shows a banner: it is *"unable to accept any new notices under 14 CFR Part 77"*; *"all submittals should be presumed to be a hazard to air navigation until advised otherwise"*; *"Processing of new case submissions and previously submitted cases will be delayed."* The tool's form did not render behind the banner — **not described here** | Anyone filing; the sponsor | The record — it decides. The free tool is one point, one answer, no context | oeaaa.faa.gov (read 2026-11-16) |
| **Los Angeles County Airport Land Use Commission** (the county gate) | ALUC FAQ: a "Major AV Case is for projects located within Airport Influence Areas (AIA)s or that may impact AIAs such as a plan or zoning update"; the airport directory lists a **Van Nuys Airport Influence Area** map | Local agencies and applicants | It *is* the gate, published as a map per airport; it says nothing about heights in feet | case.planning.lacounty.gov ALUC FAQ (archive site, ©2025) |
| **LAWA — VNY Vision Study** (the airport's planning context) | launched Nov 2022 as "a land use vision for VNY as a general aviation airport" to "guide future development procurements at VNY"; paused when City Council (Mar/Nov 2023) directed a **Van Nuys Airport Specific Plan** | The city, the airport, the community | Context only — why development at the field is moving | iflyvny.com/vision-study |

**What the benchmarks teach the design.**

1. **The incumbents sell the surfaces to the airport; nobody sells the answer to the tenant.** Both
   products read today are airport-side surface production (3D OIS, CAD OLS, delta per surface). Neither
   page answers the tenant's three questions together — *which rung binds, by how many feet, and is the
   county involved* — nor the deadline. That combined answer, with each rung's rule, formula, inputs and
   sources, is this app's product. An airport that owns those tools publishes its authoritative surfaces
   into this app (coexistence).
2. **The FAA system is the record and it can stop.** Today's banner — new Part 77 notices not accepted,
   submittals presumed a hazard, processing delayed — is a live example of why a developer screens early:
   the queue is not under their control. The app never imitates a determination; its export is a
   **draft for OE/AAA**, and its words are *notice required* / *below notice criteria on these inputs*.
3. **The county gate is a map, not a height.** The LA County commission triggers on location (inside an
   influence area) and on plan/zoning changes. So the ladder's county rung is **a yes/no by polygon with
   its source**, never a height, and where a county publishes no polygon it renders a cited absence.
4. **SkySAFE prints a delta per surface — so the margin is table stakes; the ranking is not.** The rail
   must name the *binding* rung (lowest ceiling over the spot) and print the margin to it, then the next
   rung up — the "how much more could we build" that a single-surface delta does not give.

### 1.3 The standards and rules it answers — read 2026-11-16

The published standard is "ICAO / airport asset practice". What the app actually binds, with what was read:

| Rule / document | What it says (as read) | Design consequence |
|---|---|---|
| **14 CFR §77.7(b)** (eCFR, via its versioner API; Part 77 latest amendment 2016-12-30) | the 7460-1 must be submitted "at least 45 days before the start date of the proposed construction or alteration **or the date an application for a construction permit is filed, whichever is earliest**" | The verdict line names the deadline rule with both dates; the 7460-1 draft sheet has a "permit application date" field and computes the latest filing day from the earlier date |
| **14 CFR §77.9(a)–(b)** | notice for "more than 200 ft. AGL at its site"; or exceeding a surface at **100 to 1 for 20,000 ft** "from the nearest point of the nearest runway" where the longest runway is "more than 3,200 ft. in actual length", **50 to 1 for 10,000 ft** where it is "no more than 3,200 ft.", **25 to 1 for 5,000 ft** from a heliport's landing and takeoff area | Slope chosen from the **longest** runway; distance to the **nearest point of the nearest runway** (the runway area, not only its centreline — named); the surface starts at that runway point's elevation, which no open layer carries. **Measured at Step 3b (§4.2):** along VNY 16R/34L the runway falls from 801.9 ft (north end) to 745.5 ft (south end), so starting the slope at the airport elevation (802.1 ft) can overstate the ceiling by up to 56.6 ft. The rung therefore starts at the **3DEP elevation of the nearest runway point** and prints the airport-elevation reading beside it as the *upper bound, not used* (§2.3 rule 4) |
| **14 CFR §77.17(a)(1)–(2)** | an obstruction is higher than "**499 feet AGL** at the site"; or "200 feet AGL, or above the established airport elevation, whichever is higher, within 3 nautical miles of the **established reference point** of an airport … with its longest runway more than 3,200 feet … increases … 100 feet for each additional nautical mile … up to a maximum of **499 feet**" | **Two corrections to v1:** the cap is **499 ft, not 500**, and the (a)(2) distance is measured from the **airport reference point**, not from the nearest runway. Units: (a)(2) in **nautical miles**, §77.9 in **feet** — never mixed silently |
| **14 CFR §77.19(a)–(c)** + §77.3 definitions | horizontal surface "150 feet above the established airport elevation", arcs of **5,000 ft** for runways "designated as utility or visual" and **10,000 ft** for all others; conical "20 to 1 for a horizontal distance of 4,000 feet"; the primary surface "extends 200 feet beyond each end" **only where the runway has a specially prepared hard surface**; "utility runway" = propeller aircraft of 12,500 lb or less; "visual runway" = no straight-in instrument approach | The designation is **asked**, defaulting to *other* when an instrument approach exists or the runway is longer than 3,200 ft, and the branch used is printed; the +200 ft extension applies only to a paved runway (surface type read from the source, else asked) |
| **Los Angeles County Airport Land Use Plan** (countywide compatibility plan, 74 pp, text extracted and read) | "Height Restriction boundaries are based on FAR Part 77 guidelines"; "Proposed projects that exceed the height limit set by Part 77 must submit approval from FAA to the local jurisdiction"; general/specific plan amendments and zoning changes within planning boundaries go to the commission for a consistency determination. Its appendix reprints the **pre-2010** Part 77 (notice under "§77.13", "at least 30 days") | The county rung pairs the influence-area polygon with this sentence: a height above a Part 77 rung here also means **FAA paperwork reaches the city**. The app quotes the **current eCFR**, never the county appendix (named as a trap) |
| **PUC §21670 ff.** (State Aeronautics Act, as reprinted in that plan's appendix) | commissions rely on "the height, use, noise, safety, and density criteria … referred to as the Airport Land Use Planning Handbook … and any applicable federal aviation regulations, including … Part 77" | The ladder's federal rungs are the commission's height criteria too; the county rung says so |
| **Noise — California quarterly CNEL** (county layer, probed 2026-11-15) | VNY 65/70 dB CNEL polygons, data received 6 Oct 2026; the Part 150 noise exposure map exists only as PDF (2011/2016) | A CNEL lane on the Constraints page labelled *quarterly CNEL — not the Part 150 map*; no height depends on it |
| **ICAO Annex 14** (the published "ICAO" parent) | named | Named as the international parent of the same surfaces; nothing computed to it in California |

**Sector rules as they bind here:** **SR-1 binds** — the FAA sources run on the 28-day NASR cycle: a
cycle chip (cycle date + fetch time + last good); a failed refresh keeps the last ladder; no live feed is
bound. **SR-2** — the catchment page is **straight-line**, labelled, statute miles; distances to runways in
feet, to the reference point in NM. **SR-3** — n/a (no vehicle); the About says so. **SR-4 binds, and v1
broke it quietly:** the pin is the client's proposed structure; v1 sent its coordinate to the USGS
elevation service on every click without saying so. v2 either reads ground elevation from a
**build-time 3DEP grid around the demo airport** (no request carries the pin) or asks before the one
call, disclosed on screen; a batch site list never leaves the machine — decided at Step 3b. **SR-5** footer
*"Screening pre-check — the FAA's OE/AAA determination and the county commission's consistency
determination are the record"*; words *notice required* / *below notice criteria on these inputs* /
*exceeds an obstruction standard (presumed — the FAA determines)*; never *approved*, *clear*, *clear to
build*. **SR-6 binds hardest** — every height AGL or MSL; FAA elevation and 3DEP are both feet above NAVD88
in practice, but the 3DEP reply carries no datum field (probed) — the sheet says which source each height
came from. **SR-7** — the rows above. **SR-8** — the catchment population names ACS and its vintage; the
competing-airport count names the state register.

### 1.4 Honest scope

- **Not of record.** A screening pre-check — **not an FAA determination, not a county consistency
  determination, not an airport layout plan, not a Part 150 noise map, not a Part 139 record, not an
  obstruction study.** It does not compute **approach or transitional surfaces, TERPS or one-engine-
  inoperative surfaces** — each renders as a *not computed* rung, because at a runway end those are often
  the ones that bind. It never prints a verdict over a **military field** (UFC 3-260-01 governs, not
  Part 77) and says why.
- **Read-only (the write rule).** Public registers plus the pin, the height, the designation choice and an
  optional batch site list — **local, not shared**, exported as a **7460-1 field sheet** (PDF + CSV: every
  rung with rule, formula, inputs, sources, datum) titled *"draft for OE/AAA — screening only, the FAA
  determines"*. v1's obstruction-case status write is **not carried**. **No shared write is needed — the
  pick survives the write rule.**
- **Catchment is geometric.** Straight-line rings and census counts, labelled; not an air-service leakage
  study, not a drive-time isochrone.
- **The county gate is only as good as the county's map.** LA County publishes VNY's influence area — a
  small polygon around the field and its runway ends, **not a two-mile ring** (probed) — plus runway
  protection and inner safety zones; a county with no published geometry gets a cited absence.
- **Market: US-California, demo at Van Nuys (VNY)**, where every input is verified (elevation 802.1 ft MSL,
  instrument approach present, runways 16R/34L 8,001 × 150 ft and 16L/34R 4,013 × 75 ft, 154 charted
  obstacles within 3 NM, influence area and safety zones published). The v1 San José case is kept as the
  regression fixture, not the demo.
- **English only.** A second-language audience is an **out-of-scope finding**, not a feature.

### 1.5 The new number — the demo story's "aha"

> **"A 45-ft hangar on this pad: the lowest ceiling over it is <rung> at X ft MSL — margin ±Y ft —
> so *notice required* / *below notice criteria on these inputs*. The pad is inside the county's VNY
> influence area. If notice is required, the 7460-1 is due 45 days before the building-permit
> application, not before the slab."** — with the formula, the three inputs (airport elevation 802.1 ft
> MSL · distance to the nearest runway point in ft · 3DEP ground in ft) and their sources on the sheet.

What makes it this app's number: **the binding rung, the margin to it and the date that follows from it,
in one line.** The benchmarks give a surface (the airport's tools) or a yes/no (the FAA tool); none ranks
every ceiling over one spot against the county's gate and the filing clock. The inputs are **measured**.

**Fixed at Step 3b (§4.2–§4.3):** the demo pad is a spot in VNY's **west-side hangar row** (−118.4935,
34.2050; inside the airport property and the county's VNY influence area; imagery looked at). For a 45-ft
hangar there: ground **766.0 ft**, top **811.0 ft MSL**; nearest runway point (16R/34L) **996 ft** away at
**766.8 ft** → **§77.9(b) binds at 776.7 ft MSL, margin −34.3 ft → notice required.** Started from the
airport elevation instead (the v1 reading), the same rung reads 812.1 ft and the hangar passes by **+1.1 ft**
(812.06 − 811.01 = 1.05, printed to 0.1 ft)
— the two readings of one rule disagree on this pad, and only the measured one is used. The transitional
surface, which may bind this close to a runway, is a visible *not computed* rung.

### 1.6 The rebuild — what v1 got right, what it got wrong, what changes

**Right (kept):** the thesis — a height question read on a vertical feet-MSL axis; every rung carrying its
rule, formula, inputs and source, feeding ladder, verdict, margin, section and sheet from one object; the
three field-found traps (the runway table joins on a GUID, not the ident; some runway lines are closed
rectangle outlines whose centreline must be derived; obstacle type codes are space-padded) plus the
coded-value domains of the airport-mapping database; advisory drone ceilings kept out of the verdict;
TERPS/OEI as a visible *not computed* rung; the military-field refusal; the honest scope.

**Wrong (found by today's read):**
1. §77.17(a)(1) and the (a)(2) cap used **500 ft**; the rule says **499 ft**.
2. §77.17(a)(2) measured NM from the **nearest runway**; the rule measures from the **airport reference
   point**.
3. §77.9(b)'s surface started at the **airport elevation** without saying it is an approximation of the
   nearest runway point's elevation.
4. The filing deadline read "45 days before construction" — the permit-application branch was missing;
   the v1 article's claims note put the 45 days under §77.9 (it is §77.7).
5. The verdict badge read **"CLEAR of notice criteria"** — "clear" is a forbidden word here.
6. The pin went to a third-party elevation service on every click, undisclosed (SR-4).
7. Defaults on non-commercial basemaps; port outside this sector's range; an obstruction-case write;
   no server, no suites in the working copy.

**Changes for the private buyer:** the developer's question leads (the counter is second); pages titled
*Constraints · Assets · Catchment* to answer the published line; the deadline sentence and a permit-date
field on the sheet; the county rung reads the LA County polygons at VNY; a NASR cycle chip (SR-1); a
quarterly CNEL lane labelled as not the Part 150 map; the house build (vanilla, vendored controls,
three suites) on port 8162.

## 1.1 Sibling collisions — what each neighbour owns, and what that forbids here

In this category, the **station coverage app** owns stations, delivery promises in miles and a draggable
divider comparing straight-line with road reach. This app's catchment page stays **straight-line and
labelled** and **never** offers a road-distance divider or a reach band built from a road engine; it has
no station. The **fleet coverage app** owns a dominant bottom window bar over finished days and vehicle
traces against service blocks; this app has **no time window, no vehicle and no trace** — airside ground
fleets are a lane in neither.

A **telecom tower viewer** shows obstacles and towers because towers trigger Part 77 too; it owns radio
coverage. This app answers airspace and airport constraints **at one spot on a vertical axis**: no signal
model, no tower inventory as the subject.

An **energy renewables-siting app** owns yield and turbine siting; turbines also meet Part 77. This app
computes no yield and ranks no sites.

**Real-estate development-pipeline and land-bank apps** own a pipeline of projects and an accumulating tray
of screened parcels. This app screens **one spot (or a short local batch)** and keeps no pipeline and no
tray.

A **financial-services exposure app** also uses a ladder, on a **return-period** axis for hazard exposure.
This app's axis is **feet MSL**; the two share a silhouette, not a question, a sector or a buyer.

An **emergency-management critical-infrastructure app** treats airports as lifelines for a public buyer.
This app treats the airport as a set of constraints and assets for a private tenant.

---

**Verdict (Step 3a):** the pick holds; nothing invalidates it. Today's read **corrects the arithmetic and
reshapes five details** for §2–§8: (1) **499 ft, from the airport reference point** for §77.17 — v1 was off
by one foot and measured (a)(2) from the wrong point; (2) **the filing deadline counts back from the earlier
of construction start and the permit application** — printed with every *notice required* and a permit-date
field on the sheet; (3) **the §77.9(b) surface's starting elevation is a named approximation**, bounded at
3b with 3DEP along the runway; (4) **SR-4: the pin never reaches a third-party service silently** — a
build-time ground grid or a disclosed, asked-for call (decided at 3b); (5) **the county rung is a polygon
yes/no with the plan's "FAA paperwork to the city" sentence**, never a height. Watch: the FAA filing site
showed a "no new Part 77 notices" banner today — the export stays a draft whatever the queue does.

---

## 2. UI design spec

`Template: open-design "height-ladder"` — a **vertical feet-MSL rail** (the ladder) beside one map, a
**section strip** under the map (runway point → site, the slope drawn to scale) and a **neighbours table**
of charted obstacles. Family: **instrument**. Dark "sectional chart at night" theme by default (the ladder,
the verdict and the aeronautical linework are the only saturated objects); a light "chart paper" mode for
print and the permit counter; the basemap follows the theme. Three pages behind a page switch in the
header — **Constraints** (the product; page 1 alone answers the question) · **Assets** · **Catchment** —
each with one map and the standard controls.

**The signature loop.** Pick the airport (VNY opens) → click a spot (or type a coordinate) and set the
proposed height (ft AGL) → the app reads **three measured inputs** — the airport elevation (FAA, ft MSL),
the distance to the nearest point of the nearest runway (ft, straight-line, computed in the browser) and
the ground at the spot (3DEP, ft) — plus the ground at that runway point and the county polygon under the
pin → **every rung** recomputes on the feet-MSL axis → the **binding rung** names itself with the margin in
feet and the next rung up → the map draws the rung's geometry (the runway point, the slope band, the
horizontal arc, the county polygon) and the section strip draws the slope → the **verdict line** prints the
words and the filing-clock sentence → **Export ▾** writes the 7460-1 field sheet, *draft for OE/AAA*.

**The three demo moments this must make possible** (measured, §4.2–§4.3):

1. *Orient* — the app opens on **Van Nuys (VNY)**: the airport property, both runways (16R/34L 8,001 ft,
   16L/34R 4,013 ft) with derived centrelines, the 10,000-ft horizontal-surface arcs, the county's VNY
   influence area (and its two runway protection zones and two inner safety zones), the 154 charted
   obstacles within 3 NM, and the header chip **"NASR cycle 2026-10-29 (#11) · next 2026-11-26 · fetched
   hh:mm"**. The ladder is empty and says *"Click a spot on the map, or type a coordinate, then set a
   height."*
2. *The number* — the demo pad (west-side hangar row, −118.4935, 34.2050) is one click on the **Demo pad**
   chip; height **45 ft AGL** → the ladder reads, bottom to top: ground **766.0** · **§77.9(b) 100:1 —
   776.7 ft MSL ◀ binding** · your structure top **811.0** · §77.19(a) horizontal 952.1 · §77.9(a) 200 ft
   AGL 966.0 · §77.17(a)(2) 1,002.1 · §77.17(a)(1) 1,265.0 · and the *not computed* rungs (transitional,
   approach, TERPS, one-engine-inoperative) at the top of the rail, unvalued. The verdict line: **"Notice
   required — the structure is 34.3 ft above §77.9(b). File Form 7460-1 at least 45 days before the
   earlier of construction start and the building-permit application."** Beneath it, greyed: *"Upper
   bound, not used: started at the airport elevation (802.1 ft MSL) the same slope reads 812.1 ft — +1.1
   ft."* The county rung: **"Inside the Van Nuys Airport Influence Area (LA County ALUC) — a plan or zoning
   change here goes to the commission; a height above a Part 77 rung also means FAA paperwork reaches the
   city."** Drag the height down: the verdict turns to *below notice criteria on these inputs* at **10.7 ft
   AGL** (the break-even, §4.3) — a 45-ft hangar on this pad cannot avoid notice.
3. *The export* — "7460-1 field sheet — draft for OE/AAA — screening only, the FAA determines" (PDF + CSV):
   one row per rung with rule, formula, every input with value, unit, datum and source, the binding rung,
   the margin, the upper-bound line, the county result with its source, the deadline arithmetic from the
   two dates the lead typed, the NASR cycle and every fetch time, and the footer sentence on every page.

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

**Seeded state — none.** No row in this app is generated. The **demo pad** is a coordinate on public
geometry (inside the FAA/Caltrans airport property, in a row of existing hangars on imagery) chosen by the
recipe author; while it is the active site it carries the chip **"Demo pad — a spot chosen for the demo,
not a proposed project"** in the ladder header, on its map label and in the sheet title. Every figure on
the ladder is computed from published records.

**This app's sector rules, as rules (each with its on-screen and export form):**

| Rule | On screen | In every export |
|---|---|---|
| **Units and datums are stated** (binds hardest) | Every rung value is **ft MSL**; the structure is entered in **ft AGL** and drawn at ground + height in ft MSL; each input names its datum source: *"airport elevation 802.1 ft MSL — FAA (NASR 2026-10-29)"*, *"ground 766.0 ft — USGS 3DEP 1 m, NAVD88 (the service reply carries no datum field; NAVD88 is 3DEP's published datum)"*. Horizontal distances: **ft** to the runway point, **NM** to the airport reference point (§77.17), **statute mi** on the catchment page — never mixed in one figure | Columns `value`, `unit`, `datum`, `source` on every row; a units block on the sheet |
| **Freshness / last good** (FAA 28-day cycle; no live feed is bound) | Header chip *"NASR cycle 2026-10-29 (#11) · next 2026-11-26 · fetched hh:mm"*; per runtime service a fetch time in the Layers drawer's *About*; a failed refresh keeps the last ladder and its inputs and the chip reads *"last good copy, fetched hh:mm"*; a failed cycle call reads *"cycle computed from the 28-day schedule — not confirmed"* (§2.7) | Cycle date, cycle number, `cycle_source` (FAA API \| computed), every fetch time |
| **Not of record** | Footer, always visible: *"Screening pre-check — the FAA's OE/AAA determination and the county commission's consistency determination are the record."* Verdict words only: **notice required** · **below notice criteria on these inputs** · **exceeds an obstruction standard (presumed — the FAA determines)**. The words *approved, clear, cleared, clear to build, safe to build, compliant, no hazard, determination* (outside the footer sentence) never appear in rendered text (offline suite) | Title *"7460-1 field sheet — draft for OE/AAA — screening only, the FAA determines"*; footer sentence on every PDF page; `not_of_record` column |
| **The operator's data stays inside** (the proposed structure is the client's plan) | Persistent line *"Your sites stay on this machine — the ground comes from a grid shipped with the app; nothing you place or load is sent anywhere."* Inside the shipped VNY grid **no request carries the pin**. Outside it, the app **asks once per site**: *"Send this one coordinate (no name, no height) to USGS to read the ground? — Send once · Enter ground myself"*; a **batch list is never sent** — a row outside the grid needs its own `ground_ft` column or stays *ground not known* (no ladder) | `ground_source` per row: `3DEP grid (shipped 2026-11-16)` \| `USGS EPQS (asked, hh:mm)` \| `entered` |
| **Distance is named** | *"996 ft to the nearest point of runway 16R/34L — straight-line, horizontal"*; *"0.34 NM to the airport reference point"*; catchment bands *"straight-line 10 / 25 / 50 statute mi from the reference point"*. No drive time, no isochrone, no road distance anywhere | `method = straight-line` on every distance |
| **Standards spoken** | About names: 14 CFR §77.7(b), §77.9(a)–(b), §77.17(a)(1)–(2), §77.19(a)–(c) and §77.3 definitions (eCFR, latest amendment 2016-12-30) · Form 7460-1 / OE/AAA · PUC §21670 ff. and the county airport land use plan · Part 150 and California's quarterly CNEL (named — the CNEL lane is not the Part 150 map) · AC 150/5300-13B and Part 139 (context) · UFC 3-260-01 (why military fields get no verdict) · ICAO Annex 14 (the international parent; nothing computed to it) | A "Standards named" block on the sheet; each rung row names its clause |
| **Coverage names its denominator** (catchment page) | *"Households within 10 mi, straight-line: N of M within 50 mi (ACS 2024 5-year, B11001, by block-group internal point) — K beyond 10 mi"*; competing airports *"2 public-use airports within 10 mi (Caltrans public airports register, 242 rows)"* | Same numerator · denominator · outside + source + vintage on every catchment row |
| **Truck network** | **n/a** — no vehicle; the About says so | — |

**Sibling devices this design must not use (prose).** In this category the station-coverage app owns
stations, delivery promises in miles and a draggable divider comparing straight-line reach with road reach:
this app's catchment page stays straight-line, offers no road-distance divider and no reach band from a road
engine, and has no station. The fleet-coverage app owns a dominant bottom window bar over finished days and
vehicle traces against service blocks: this app has no time window, no play button, no vehicle and no trace,
and airside ground fleets are not a lane. A telecom tower viewer owns radio coverage and a tower inventory:
obstacles appear here only as the charted neighbours of one spot. An energy siting app owns turbine yield and
ranks sites: this app ranks rungs over one spot, never sites. Real-estate pipeline and land-bank apps own a
pipeline of projects and an accumulating tray of screened parcels: here a short local site list is screened
and exported, never kept as a pipeline. A financial-services exposure app owns a ladder on a return-period
axis: this ladder's axis is feet MSL, its rungs are rules, and it draws no hazard curve. An
emergency-management lifelines app treats airports as public infrastructure: here the airport is the
tenant's constraint set.

### 2.1 The skeleton

```
┌ HEADER ✈ Airports & Aviation · [Constraints|Assets|Catchment] · airport ▾ VNY · NASR 2026-10-29 #11 ⓘ · Sites ▾ · Export ▾ · ◐ ┐
├ LADDER (rail 360 px, resizable 300–520) ──┬ MAP ───────────────────────────── + − ⌂ │ ▦ ◐ ≣ ⛶ ┤
│ ⚑ Demo pad — not a proposed project       │                                                   │
│ site −118.49350, 34.20500  ✎ ✕ remove site│  ◯ pin ── 996 ft ──▶ ● runway point 16R/34L     │
│ height [ 45 ] ft AGL   − +                │  ▒ §77.9(b) band through the pin (100:1)        │
│ ┌ ft MSL ─────────────────────────────┐   │  ◠ 10,000-ft horizontal arcs                    │
│ │  —   transitional · not computed    │   │  ▧ VNY influence area · ▨ RPZ · ▨ inner safety  │
│ │  —   approach · not computed        │   │  ▲ charted obstacles (DOF) ≤ 3 NM              │
│ │  —   TERPS / OEI · not computed     │   │  ⌒ CNEL 65 / 70 (quarterly — not Part 150) off  │
│ │ 1265 ─ §77.17(a)(1) 499 ft AGL      │   │                                                   │
│ │ 1002 ─ §77.17(a)(2) ≤ 3 NM of ARP   │   │                                                   │
│ │  966 ─ §77.9(a) 200 ft AGL          │   │                                                   │
│ │  952 ─ §77.19(a) horizontal         │   │                                                   │
│ │  811 ▓▓ YOUR STRUCTURE 45 ft AGL    │   │                                                   │
│ │  777 ━━ §77.9(b) 100:1 ◀ binding    │   │                                                   │
│ │  766 ─ ground (3DEP)                │   │                                                   │
│ │  ⬤ county: inside VNY influence area│   ├ SECTION runway point ── 996 ft ──▶ site (to scale) ┤
│ └─────────────────────────────────────┘   │ 766.8 ●━━━━━━━━━ 100:1 ━━━━━━ 776.7 ┃▓ 811.0      │
│ VERDICT Notice required — 34.3 ft above   ├ NEIGHBOURS 83 charted obstacles ≤ 1 NM of the site ┤
│ §77.9(b). File 7460-1 ≥ 45 days before the│ type · AGL · AMSL · verified · study · date · dist  │
│ earlier of construction start and permit  │ rows 1–25 of 83 · +58 more ▸                        │
│ application. upper bound, not used: 812.1 │                                                   │
│ inputs ▾ (each with value, datum, source) │                                                   │
├ FOOTER Screening pre-check — the FAA's OE/AAA determination and the county commission's consistency determination are the record. ┤
│ Your sites stay on this machine · sources · local — not shared                                                                    │
└───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┘
```

- **Assets** page: same header; the map (full width) and a right **bench panel** (resizable 320–560) with
  four tabs — *Airside* (runways with designator, length × width, surface, derived-centreline length and
  the difference from the published length; heliport pads where present; the FAA airport-mapping layers
  where they cover the field, else the cited absence *"no airport-mapping (AMDB) coverage at VNY — FAA
  covers 10 California fields"*), *Landside* (airport property, county influence area, safety zones, CNEL
  contours, each with source and date), *Obstruction register* (DOF within 3 NM of the reference point,
  paged, sortable), *Airspace* (Class airspace over the field with floor and ceiling and their units; UAS
  facility-map cells labelled *advisory drone ceilings — not part of any verdict*). The client's loaded
  **sites** show here too.
- **Catchment** page: a left **bands panel** and the map: three straight-line rings (10 / 25 / 50 statute
  mi) from the reference point, households per band with numerator · denominator · outside, and the
  competing public-use airports per band (named, with distance). The method chip *"straight-line from the
  airport reference point — not drive time"* sits on the panel and in the legend.
- **Phone (≤ 760 px):** the ladder is the page (verdict pinned on top, rungs scroll); map, section and
  neighbours collapse into a three-tab strip under it; the page switch becomes a select; the footer
  sentence stays.

### 2.2 The `AppLayout` sketch (for the record — the build ships the house vanilla pattern, §5)

```jsonc
{ "title": "Airports & Aviation Operations",
  "theme": { "mode": "dark" },
  "pages": [
    { "id": "constraints", "type": "fixed", "root": { "kind": "row", "children": [
        { "kind": "panel", "id": "ladder", "width": 360, "minWidth": 300, "maxWidth": 520, "children": [
            { "kind": "widget", "type": "site-form", "id": "site" },
            { "kind": "widget", "type": "height-ladder", "id": "rail", "dataSource": { "fromWidget": "probe" } },
            { "kind": "widget", "type": "text", "id": "verdict", "dataSource": { "fromWidget": "probe" } } ] },
        { "kind": "column", "children": [
            { "kind": "widget", "type": "map", "id": "map",
              "mapControls": { "tools": { "measure": true }, "scale": { "units": "imperial" },
                               "basemap": { "initial": "vt-gray-dark", "recommendedExtras": ["usgs-imagery", "usgs-topo"] } } },
            { "kind": "widget", "type": "section-profile", "id": "section", "dataSource": { "fromWidget": "probe" } },
            { "kind": "widget", "type": "table", "id": "neighbours", "dataSource": { "layerId": "dof" } } ] } ] } },
    { "id": "assets", "type": "fixed", "root": { "kind": "row", "children": [
        { "kind": "widget", "type": "map", "id": "benchmap", "mapControls": { "scale": { "units": "imperial" } } },
        { "kind": "panel", "id": "bench", "width": 420, "minWidth": 320, "maxWidth": 560, "children": [
            { "kind": "views", "nav": "tabs", "children": ["airside", "landside", "register", "airspace"] } ] } ] } },
    { "id": "catchment", "type": "fixed", "root": { "kind": "row", "children": [
        { "kind": "panel", "id": "bands", "width": 340, "minWidth": 280, "maxWidth": 480 },
        { "kind": "widget", "type": "map", "id": "catchmap", "mapControls": { "scale": { "units": "imperial" } } } ] } } ],
  "connections": "§2.6" }
```

`site-form`, `height-ladder` and `section-profile` are app-local (§2.9). The shipped `table` serves the
neighbours and the bench tables.

### 2.3 The ladder — the computation rules

One pure domain module computes every rung from one `probe` object (§5.4); the ladder, verdict, section,
neighbours and sheet all read that object, so no two panels can disagree. All arithmetic in full precision;
display rounds to 0.1 ft, 0.01 NM.

1. **The airport.** FAA airports layer, `IDENT` → `GLOBAL_ID`, `ELEVATION` (ft MSL — the established airport
   elevation), `IAPEXISTS`, `TYPE_CODE`, `PRIVATEUSE`, `MIL_CODE`, point geometry = the **airport reference
   point (ARP)**. The picker offers **public-use** California airports only (`STATE='CA' AND PRIVATEUSE=0`:
   244 on 2026-11-16). A field on the Caltrans military-airports register (23) or with `MIL_CODE='MILITARY'`
   gets **no ladder**: *"Military field — UFC 3-260-01 governs, not Part 77; no verdict here."* Joint-use
   (`MIL_CODE='ALL'`, 2) is screened and says *"joint-use — the military criteria may also apply"*;
   **joint-use wins** over the Caltrans military register (PMD and RIV are on both — they are screened
   with the caveat, not refused).
2. **The runways.** FAA runways layer, **`AIRPORT_ID = <the airport's GLOBAL_ID>`** (a GUID — never the
   ident; trap T1). Polygons; `LENGTH`, `WIDTH` (`DIM_UOM='FT'`), `COMP_CODE`. The **longest runway** is the
   largest published `LENGTH`. A centreline is **derived** from each polygon (drop the closing vertex; the
   longest edge gives the axis; project every vertex onto it through the centroid; keep the two extremes —
   trap T2); the derived length is shown beside the published one (VNY: 8,014 vs 8,001 ft; 4,019 vs 4,013).
3. **The plane.** Distances are computed in a local plane about the ARP: 364,567.2 ft per degree of
   latitude and that times cos(ARP latitude) per degree of longitude. Inside 20,000 ft it agrees with the
   geodesic to better than 0.1 % (asserted offline against haversine). Distance to a runway = the shortest
   distance from the pin to the runway **polygon's boundary** — *"the nearest point of the nearest runway"*
   is the paved area, not the centreline (VNY pad: 996.1 ft to the polygon, 1,070.9 ft to the centreline).
   A pin inside a runway polygon gets the state *"on the runway — no screening"*.
4. **§77.9(b) — the notice slope** (binds the demo). Slope by the longest runway: **100:1 for 20,000 ft**
   if it is longer than 3,200 ft, else **50:1 for 10,000 ft**; a public-use heliport (`TYPE_CODE='HP'`,
   none public-use in California today) **25:1 for 5,000 ft** from its point. Ceiling = **start elevation +
   d / slope**. The rule names a point, not an elevation, and no open layer carries the runway point's
   elevation, so: **start elevation = the 3DEP ground at the nearest runway point** (from the shipped grid);
   the airport-elevation reading (`ELEVATION + d/slope`) is printed beside it as *"upper bound, not used"*
   with its own margin. The upper bound is never the binding value. If the runway point's ground is not
   known (outside the grid and the lead declined the asked call), the rung uses the airport elevation and
   is labelled **approximate — may overstate the ceiling** and the verdict line carries *(approximate)*.
   Beyond the extent the rung reads *"n/a — beyond 20,000 ft of the nearest runway"*. Every other
   public-use, non-military airport whose **reference point** lies within 20,000 ft of the pin (straight
   line; the other field's runways are not loaded, so a runway end can reach a little further — a
   screening reading) is listed under the ladder: *"§77.9(b)
   also applies for <airport> — screen against it"* (one click switches; VNY pad: none — the nearest,
   Whiteman, is 5.55 mi away).
5. **§77.9(a)** — ground + 200 ft.
6. **§77.17(a)(1)** — ground + 499 ft (499, not 500).
7. **§77.17(a)(2)** — only where the longest runway is longer than 3,200 ft. d<sub>NM</sub> = distance to
   the **ARP** in nautical miles (6,076.115 ft). Base = max(ground, airport elevation); height above base =
   200 ft within 3 NM, then 200 + 100 × (d<sub>NM</sub> − 3) — read as linear, and printed as the app's
   reading — capped at 499 ft; *"n/a"* where the cap is reached (d<sub>NM</sub> ≥ 5.99). VNY pad: 0.34 NM →
   802.1 + 200 = 1,002.1 ft MSL.
8. **§77.19(a) — horizontal** — airport elevation + 150 ft, applying where the pin is within the arc radius
   R of the **primary-surface ends** (runway ends extended **200 ft** when the runway is paved — `COMP_CODE`
   ∈ ASPH, CONC, ASPH-CONC, PEM, BIT …; otherwise not extended, and the branch is printed). R = **10,000 ft**
   unless the lead sets every runway to *utility* or *visual* (then 5,000 ft). **The designation is asked**
   (a select under the height), defaulting to *other than utility or visual* where `IAPEXISTS=1` or a
   runway is longer than 3,200 ft; the branch used is printed on the rung and the sheet.
9. **§77.19(b) — conical** — airport elevation + 150 + (d<sub>h</sub> − R) / 20 for R < d<sub>h</sub> ≤
   R + 4,000 ft (d<sub>h</sub> = distance to the extended centreline segment); *"n/a — inside the horizontal
   surface"* within R (the VNY pad), *"n/a — beyond the conical"* outside.
10. **Not computed — always on the rail, never valued:** §77.19(c) primary, §77.19(d) approach, §77.19(e)
    transitional, TERPS (FAA Order 8260.3) and one-engine-inoperative surfaces. Each carries a flag when it
    **may bind here**: primary/transitional when the pin is within 1,550 ft of a runway centreline (a
    1,000-ft primary plus a 7:1 transitional reach the horizontal surface by then); approach/TERPS/OEI when
    the pin lies within the extended-centreline sector off a runway end — beyond a primary-surface end,
    lateral offset ≤ half the primary width + 0.15 × distance beyond the end, out to 50,000 ft (a
    screening splay, the app's reading, not the §77.19(d) dimensions). VNY pad: transitional flagged
    (1,071 ft from the 16R/34L centreline). The flag text: *"may be lower than the binding rung here — the
    FAA's study computes it."*
11. **Binding and verdict.** The binding rung is the **lowest valued rung** of §77.9(a)–(b), §77.17(a)(1)–(2)
    and §77.19(a)–(b). Margin = binding ceiling − structure top (negative = above). *Exceeds* means strictly
    greater. Verdict: structure top above any §77.17 or §77.19 rung → **exceeds an obstruction standard
    (presumed — the FAA determines)** (notice is then also required); else above a §77.9 rung → **notice
    required**; else **below notice criteria on these inputs**. The next rung up and its margin are printed
    too. §77.9(e) exceptions (shielding, temporary equipment) are **not evaluated** — named on the sheet.
12. **The filing clock (§77.7(b)).** Two optional date fields: *construction start* and *building-permit
    application*. Latest filing day = (the earlier of the two) − 45 days. Blank → the sentence alone. A
    latest day before today → *"the 45-day window has passed for the dates entered."*
13. **The county rung (yes/no by polygon).** Point-in-polygon against the county's published layers: Los
    Angeles County influence areas (15 airports) and runway protection / inner safety zones (96); San Diego
    County Regional Airport Authority influence areas (37) and safety zones (216, joined on `NAME` — the
    airport id column is empty, trap T7); Monterey County safety zones (48, `zone` has nulls). Result:
    inside / outside + zone + source + date. A county with no published geometry → *"No published influence
    area for <county> — ask the county's airport land use commission"* — **never** a green tick. Never a
    height.
14. **Context lanes, never in the verdict:** CNEL 65/70 (*quarterly CNEL — not the Part 150 noise map*),
    UAS facility-map ceilings (*advisory drone ceilings*), Class airspace floor/ceiling (each value with its
    own `_UOM`).
15. **Ground.** Inside the shipped VNY grid (bbox −118.55, 34.1498 → −118.43, 34.2698; 1,200 × 1,200 cells
    of 0.0001°; 3DEP 1 m resampled bilinear) the ground is read in the browser, bilinear, in ft. Outside it:
    the asked call (§2.0) or an entered value. Every ground value says where it came from.

### 2.4 Theme — `ThemeSpec` and measured contrast

**Character.** A sectional chart at night: deep navy ground, chart-blue for *your structure*, brick red for
the binding rung and *notice required*, magenta for *presumed obstruction*, green for *below notice criteria*,
violet for the county gate, grey for *not computed*, amber for the cycle chip. Tabular numerals on the rail.
Every state is **text plus colour**.

```jsonc
"theme": {
  "mode": "dark",
  "colors": { "primary": "#1f4e9c", "secondary": "#4f5d6b", "success": "#0b6e4f", "info": "#1f4e9c",
              "warning": "#8a5a00", "danger": "#a8321d", "light": "#f3f5f8", "dark": "#0d1622" },
  "fonts": { "scale": "default" },
  "variables": { "--strata-radius-md": "4px", "--strata-motion-base": "180ms" },
  "basemap": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" }
}
```

House tokens (`:root` / `[data-theme=dark]`), **measured** 2026-11-16 (WCAG 2.x relative luminance):

| Token | Role | Light | on panel `#ffffff` | on bg `#f3f5f8` | Dark | on panel `#152030` | on bg `#0d1622` |
|---|---|---|---|---|---|---|---|
| `--fg` | text, rung values | `#16202b` | 16.46 | 15.07 | `#e8edf2` | 13.91 | 15.43 |
| `--muted` | secondary, vintages, "local — not shared" | `#4f5d6b` | 6.75 | 6.18 | `#9fb0c0` | 7.37 | 8.18 |
| `--accent` | pin, Export, your structure | `#1f4e9c` | 7.99 | 7.32 | `#8ab4f8` | 7.78 | 8.63 |
| `--binding` | binding rung, "notice required" | `#a8321d` | 6.69 | 6.13 | `#ff8a70` | 7.12 | 7.90 |
| `--below` | "below notice criteria on these inputs" | `#0b6e4f` | 6.25 | 5.73 | `#6fd6a8` | 9.26 | 10.27 |
| `--obstruct` | "exceeds an obstruction standard (presumed)" | `#8f1d5c` | 8.41 | 7.70 | `#f08cc0` | 7.19 | 7.98 |
| `--county` | county gate rung | `#6b4fa0` | 6.46 | 5.91 | `#c3a8ff` | 8.09 | 8.97 |
| `--notcomputed` | "not computed" rungs | `#5c5c5c` | 6.69 | 6.12 | `#b0b0b0` | 7.56 | 8.38 |
| `--cycle` | NASR chip, "computed" / "last good" | `#8a5a00` | 5.93 | 5.43 | `#f0b94a` | 9.17 | 10.17 |
| footer | `--fg` on `--footer-bg` | `#16202b` on `#fff4dc` | 15.07 | | `#e8edf2` on `#2a2418` | 13.07 | |
| verdict chip | filled | `#ffffff` on `#a8321d` | 6.69 | | `#0d1622` on `#ff8a70` | 7.90 | |
| structure bar | filled | `#ffffff` on `#1f4e9c` | 7.99 | | `#0d1622` on `#8ab4f8` | 8.63 | |

**Worst case 5.43:1** (light `--cycle` on the background); every pair clears 4.5:1 in both modes. The build
re-measures in the browser (each pair painted into a 1×1 canvas) and fails below 4.5:1.

**Data colours (both themes; halos change).** Runways fill `#9aa5b1` alpha 160/255 with a 1 px outline;
derived centrelines 1.5 px dashed in `--fg` — **re-painted on every theme swap** (MapLibre paint cannot read
CSS variables, trap T9); the runway point a 6 px `--binding` circle; the §77.9(b) band through the pin a
`--binding` line at alpha 200; horizontal arcs 1.5 px `#4a6f8a`, fill alpha 24/255; county influence area
`--county` fill alpha 40/255 + 1.5 px outline; RPZ / inner safety zone hatched `--county` alpha 64/255;
CNEL 65/70 (off by default) `#c2711b` outlines 1 / 2 px; DOF obstacles `esriSMSTriangle` 7 px `#b5197f`
(lit obstacles with a 1 px white halo); the pin `esriSMSCircle` 10 px `--accent` with a 2 px halo; the demo
pad label carries its chip text. Fills stay ≤ 40/255 so arcs, zones and contours stack readably —
**except the runways** (160/255, ruled TR.22): a runway is a paved surface, not a thematic overlay — it is
the reference every rung is measured from and nothing is meant to read through it.

### 2.5 Map controls — **mandatory** (three maps, one per page)

Every page's map carries the standard controls. Only the Constraints map has a tool.

```jsonc
// Constraints
"mapControls": { "tools": { "measure": true }, "scale": { "units": "imperial" },
  "basemap": { "initial": "vt-gray-dark", "recommendedExtras": ["usgs-imagery", "usgs-topo"],
               "theme": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" } } }
// Assets and Catchment
"mapControls": { "scale": { "units": "imperial" },
  "basemap": { "initial": "vt-gray-dark", "recommendedExtras": ["usgs-imagery", "usgs-topo"],
               "theme": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" } } }
```

| Requirement | This app |
|---|---|
| Package | `@strata/map-controls` **1.0.4** (current on 2026-11-16), **vendored** into `app/map-controls/` with `strata/packages/map-controls/scripts/vendor.mjs`; `check-drift.mjs` prints **OK**; never edited — an app-level CSS override is the only customisation |
| Cluster | Top-right inside **each** map: **zoom in · zoom out · home \| layers · basemap · legend · full screen** — never reordered, hidden or removed. The section strip and the neighbours table sit **below** the map frame, the bench and bands panels **beside** it, so nothing covers the cluster, the scale bar or the attribution |
| Basemap catalog | The **full keyless catalog** (33: OpenStreetMap · Esri · USGS · CARTO, licence-tagged) through the gallery — *Follow the theme* · *Recommended* · *More basemaps*. **Never trimmed or replaced** |
| `recommendedExtras` (2) | `usgs-imagery` — the lead checks on imagery whether the pin sits on an apron, a hangar or a taxiway; `usgs-topo` — contours explain why the ground at the pin differs from the airport elevation. Both USGS, public domain, commercial-safe |
| Theme pair | **`vt-gray-dark` / `vt-gray`** — the bands, arcs and zones are low-alpha (≤ 40/255) and must read over a quiet ground; **provisional, confirmed by screenshot at 3c-3** against `osm-dark` / `osm`. The authored basemap wins on mount **without being passed as `initialBasemap`** (that would be an explicit pick that stops the theme swap); light ↔ dark swaps the pair; an explicit pick outranks the theme |
| OpenFreeMap | **Never.** No request to it may appear in the network log (§6) |
| Tools | **Constraints: measure only** — every distance on this page is straight-line and horizontal, and the lead checks one by hand (pin to a runway end, to a property line, to an obstacle); it reverts to identify on close. **No search** — a typed address of a proposed structure would go to a geocoder (the operator's data stays inside); the site form takes a coordinate and the airport picker searches the shipped register locally. **No draw** — the pin is the input; footprints are a design tool. **No locate**, **no print** (the field sheet is the print product). **Assets, Catchment: no tools** |
| Scale bar | **On, imperial**, bottom-left, on all three maps — ft and statute mi (NM is printed on the ladder, never on the scale bar) |
| Interaction mode | `identify`; on Constraints a map click **moves the pin** (a feature click on an obstacle opens its popup instead); measure suspends both and reverts |
| Drawer | Resizable (260–520 px), arrow-key operable |
| Esc | `if (controls.escape()) return;` first (popup → measure → drawer), then the app's steps: close an open menu (airport, Sites, Export) → close the asked-ground dialog (as *Enter ground myself*) → close the inputs disclosure → release the selected neighbour / bench row. **Esc never clears the pin, the height or a loaded site list** (only ✕ clear does) |
| Layers (Constraints) | One `LayerDescriptor` per layer, top first, each with `about` (what · publisher · vintage · fetch time), `services`, legend HTML, `zoomTo()`: pin & runway point · §77.9(b) band · DOF obstacles ≤ 3 NM · runways + derived centrelines · horizontal arcs · county influence area · RPZ / inner safety zones · CNEL 65/70 (off) · airport property · UAS facility map (off, *advisory*) · Class airspace (off). `topLayers: ["pin", "runway-point", "flash"]` |
| Labels | `text-font: DEFAULT_TEXT_FONT`; no app `setGlyphs` |
| Map | `dragRotate: false`, `touchPitch: false`; `preserveDrawingBuffer: true` (the sheet embeds a snapshot); `transformRequest: basemapTransformRequest(catalog)` |
| Conformance | `drive.mjs` runs `runMapControlsConformance` **per map**: Constraints `{ tools: { measure: true }, expect: { minLayers: 8, scale: { units: "imperial" } } }`; Assets `{ tools: {}, expect: { minLayers: 6, scale: { units: "imperial" } } }`; Catchment `{ tools: {}, expect: { minLayers: 3, scale: { units: "imperial" } } }` |

### 2.6 Connections — the wiring contract (floor 3; this app wires 15)

| # | from | trigger | to | action | options | What the reader sees |
|---|---|---|---|---|---|---|
| 1 | `map` | click (no feature) | `probe` | set site (app-local) | `{ lon, lat }` | The pin moves; ladder, verdict, section, neighbours recompute from one object |
| 2 | `site` (coordinate / height / designation / dates) | change | `probe` | recompute (app-local) | `{ heightAgl, designation, start, permit }` | Rungs move on the rail; the binding rung re-names itself |
| 3 | `site` (Demo pad chip) | click | `probe` | set site (app-local) | `{ demo: true }` | The pad, 45 ft; the *Demo pad* chip appears |
| 4 | `airport` picker | `filterChange` | `map`, `probe`, bench, bands | `zoomTo` + reload (app-local) | `{ ident }` | The field, its runways, arcs, county layers; the ladder clears |
| 5 | `rail` (rung) | `categorySelect` | `map` | `showHide` (app-local) | `{ rung }` | Only that rung's geometry is emphasised (band, arcs, zone); the others dim |
| 6 | `rail` (rung) | `categorySelect` | `verdict` | `viewInTable` | `{ rung }` | The inputs disclosure opens on that rung's formula, values, datums, sources |
| 7 | `section` | `hover` | `map` | `flash` | `{ along }` | A marker runs along the pin–runway line at the hovered distance |
| 8 | `neighbours` | `rowSelect` | `map` | `zoomTo` + `flash` | `{ layerId: "dof", key: "OBJECTID" }` | The obstacle flashes; its popup opens (study number linked to OE/AAA) |
| 9 | `map` (obstacle) | `featureSelect` | `neighbours` | `viewInTable` | `{ key: "OBJECTID" }` | The table scrolls to the row (and pages to it) |
| 10 | `sites` (loaded list) | `rowSelect` | `probe` | set site (app-local) | `{ row }` | The ladder shows that site; the list keeps every site's verdict |
| 11 | `bench` table | `rowSelect` | `benchmap` | `zoomTo` + `flash` | `{ layerId, key: "OBJECTID" }` | The runway / zone / obstacle flashes |
| 12 | `bench` tab | change | `benchmap` | `showHide` (app-local) | `{ tab }` | Airside · Landside · Register · Airspace layer sets |
| 13 | `bands` row | `categorySelect` | `catchmap` | `filter` | `{ band }` | That ring and its airports emphasised; the others dim |
| 14 | `export` | `buttonClick` | — | `export` (app-local) | `{ shape: "7460-1-field-sheet" }` | PDF + CSV download |
| 15 | airport / site / height / designation / page | change | — | `setUrlParam` | `{ keys: ["apt", "lon", "lat", "h", "des", "page"] }` | `?apt=VNY&lon=-118.4935&lat=34.205&h=45` round-trips (dates, site lists and a loaded file never enter the URL) |

Plus the built-in: `theme` mode change → basemap follows (`vt-gray-dark` ↔ `vt-gray`) and the centrelines
re-paint. **Zero-connection links:** `rail`, `verdict`, `section`, `neighbours` and the sheet all read
`probe` (`dataSource.fromWidget: "probe"`).

**Keyboard.** `↑`/`↓` on the height field ±1 ft (`Shift` ±10) · `D` demo pad · `1` `2` `3` pages · `L` `B`
`G` `F` the map keys · `M` measure · `Esc` unwinds one step per press (§2.5).

### 2.7 Designed states

| State | What renders |
|---|---|
| No pin | Ladder axis with the airport elevation marked; *"Click a spot on the map, or type a coordinate, then set a height."* The neighbours table lists the 154 charted obstacles within 3 NM of the reference point until a site is set |
| Pin, no height | Rungs valued; the structure bar absent; verdict *"Set a height to compare"* |
| Pin outside the shipped grid | Dialog *"Send this one coordinate (no name, no height) to USGS to read the ground? — Send once · Enter ground myself"*; while asking, the rail shows no rungs (no ground, no rung — an approximate rail was not built; the approximate §77.9(b) reading of §2.3 rule 4 applies only once a ground is entered) |
| USGS asked call slow / failed | Spinner with *"USGS elevation can take 5–20 s"* (measured 1.8–18.6 s); a 30 s timeout → *"USGS did not answer — enter the ground yourself"*; nothing retried silently |
| Beyond 20,000 ft and 6 NM | §77.9(b) and §77.17(a)(2) *n/a*; the ladder still shows §77.9(a), §77.17(a)(1) |
| On a runway | *"On the runway — no screening"* |
| Military field | *"Military field — UFC 3-260-01 governs, not Part 77; no verdict here."* No rail |
| County with no published geometry | Cited absence (§2.3 rule 13), never a tick |
| NASR cycle call failed | Chip *"cycle computed from the 28-day schedule (2026-10-29 + 28 n) — not confirmed"* in `--cycle`; the cycle call goes through the app's own server (the FAA endpoint sends no CORS header) and the last good reply is kept on disk |
| A runtime FAA / county service failed | The last good copy stays drawn; that layer's *About* reads *"last good copy, fetched hh:mm"*; the ladder keeps its inputs and marks the stale one |
| No airport-mapping coverage | Bench *Airside*: *"no airport-mapping (AMDB) coverage at VNY — FAA covers 10 California fields"*; runways from the FAA runways layer |
| No obstacle within 1 NM | *"No charted obstacle within 1 NM of this site (DOF, cycle 2026-09-28) — the DOF charts only objects that affect charting"* |
| Site list with unreadable rows | *"Loaded 12 sites · 2 skipped (no coordinate) · 1 outside the grid without ground_ft — not screened"*; each skipped row named |
| Phone | §2.1 |

### 2.8 Capability sweep

| Capability | Used? | How / why not |
|---|---|---|
| Standard map controls | **Yes, three maps** | §2.5 |
| Measure | Yes (Constraints only) | §2.5 |
| Search / geocoder | **No** | SR-4 — a proposed structure's address never leaves the machine; local coordinate box + local airport register search |
| Draw / locate / print tool | No | §2.5 |
| Scale bar | Yes, imperial, all maps | §2.5 |
| Legend | Yes (cluster) | Per-layer legend HTML |
| Popups (`popupInfo`) | Yes | DOF obstacle (type trimmed, AGL/AMSL ft, verified, lighting, marking, study number + a link to the OE/AAA portal root — the portal has no stable deep link (old search form and root both 301 to the SPA home), Julian date decoded), runway, county zone, CNEL, airspace (with `_UOM`) |
| Attribute table | Yes | Neighbours + bench tables, paged *"1–25 of N · +M more"* |
| Time slider | **No** | The NASR cycle is a label, not an animation |
| Charts | Small | Bench register: obstacles by trimmed type (bar); no chart on Constraints (the rail is the chart) |
| `connections` | Yes, 15 | §2.6 |
| Spatial analysis | In the domain module | Distance to polygon, point-in-polygon, arcs; no hexbin/hotspot |
| Routing / isochrones | **No** | Catchment is straight-line by rule |
| File input | Yes | Sites list CSV (`name,lon,lat,height_agl_ft[,ground_ft]`), parsed in the browser |
| Export | Yes | 7460-1 field sheet PDF + CSV; sites CSV |
| Deep link | Yes | Row 15 |
| Editing / write-back | **No** | Read-only; the old obstruction-case write is not carried; no write-back documented (§5.8) |
| Auth | No | All sources keyless |
| "Ask the map" AI | **Off** | Release rule |
| **i18n / bilingual** | **Deliberately not used** | **English-only product decision** — the verdict quotes US CFR clauses; a second language invites a dispute about which text governs |

### 2.9 New-widget blocks — each ships with its fallback

| App-local widget | Purpose | Emits | Fallback if it cannot ship |
|---|---|---|---|
| `height-ladder` | The rail: rungs on one ft-MSL axis, binding highlighted, not-computed rungs at the top | `categorySelect` | A sorted rung `table` (value, rule, margin) + a `kpi` naming the binding rung |
| `section-profile` | Runway point → site to scale: ground (grid samples every 25 ft), slope, structure | `hover` | A `text` block printing the formula with the values |
| `site-form` | Coordinate, height, designation, dates, Demo pad chip | change | The shipped `filter`-style inputs in a panel |

All three use `--strata-*` tokens only, logical CSS properties, read `probe` only, and never call the map
except through the store.

## 3. Data sources

All keyless. OIDs **read from each layer's own query reply**, never assumed (§4.1). Everything is drawn in
EPSG:4326 (the FAA layers are served in 4269/3857, Caltrans 3857/2875, LA County 2229 — always request
`outSR=4326`).

| # | Role | Authority · URL | Fields used | Vintage · cadence | Empty / failure state | Trap |
|---|---|---|---|---|---|---|
| D1 | Airport (datum, ARP, approach, use) | FAA Aeronautical Information Services · `https://services6.arcgis.com/ssFJjBXIUyZDrSYZ/ArcGIS/rest/services/US_Airport/FeatureServer/0` | `OBJECTID` `GLOBAL_ID` `IDENT` `NAME` `ELEVATION` (ft MSL) `IAPEXISTS` `TYPE_CODE` `PRIVATEUSE` `MIL_CODE` `STATE` | lastEdit 2026-10-29 = NASR cycle; runtime fetch | last good; ladder keeps its inputs | national 19,558 rows — always filter `STATE='CA'` (873) |
| D2 | Runways (slope selector, geometry) | FAA · `…/Runways/FeatureServer/0` | `OBJECTID` `AIRPORT_ID` `DESIGNATOR` `LENGTH` `WIDTH` `DIM_UOM` `COMP_CODE` | 2026-10-29; runtime | last good | T1 GUID join · T2 centreline derived |
| D3 | Charted obstacles | FAA · `…/Digital_Obstacle_File/FeatureServer/0` | `OBJECTID` `OAS_Number` `Verified` `City` `Type_Code` `AGL` `AMSL` `Lighting` `Marking` `Study` `Date` | item modified 2026-09-28; runtime, by distance | *"No charted obstacle within 1 NM"* | T3 space-padded text; `Date` Julian `YYYYDDD`; `Study` blank = 14 spaces |
| D4 | Ground (site and runway point) | USGS 3DEP · build-time grid from `https://elevation.nationalmap.gov/arcgis/rest/services/3DEPElevation/ImageServer/exportImage`; asked point calls to `https://epqs.nationalmap.gov/v1/json` | grid F32 metres → ft; EPQS `value` (ft with `units=Feet`) | grid exported 2026-11-16; static per release | outside grid → asked call or entered | T4 metres vs feet; T5 no datum field; EPQS 1.8–18.6 s |
| D5 | NASR cycle | FAA APRA · `https://external-api.faa.gov/apra/nfdc/nasr/info?edition=current` (+ `edition=next`) via the app's server | `editionDate` `editionNumber` | 28-day | computed from the schedule, labelled | T6 no CORS; intermittent 502 |
| D6 | County gate — Los Angeles | LA County DRP · `https://arcgis.gis.lacounty.gov/arcgis/rest/services/DRP/Open_Data/MapServer/43` (influence areas) · `/44` (RPZ + inner safety) · `/47` (CNEL, context) | 43: `OBJECTID` `AIRPORT` `AIRPORT_NAME` · 44: `ZONE_TYPE` `AIRPORT_NAME` · 47: `CLASS` `AIRPORT_NAME` `DATE_RECEIVED` `SOURCE` | plan 1991 / rev. 2004; VNY CNEL received 2026-10-06 | outside → *"outside the VNY influence area"* | layer JSON `objectIdField: null` but queries return `OBJECTID`; ACAO echoes the Origin |
| D7 | County gate — San Diego | SDCRAA · `https://services9.arcgis.com/o1Ymusx9Tbw3ER88/arcgis/rest/services/ALUCP_Mapping_Tool_Updates_6_10_24_WFL1/FeatureServer/5` (AIA) · `/8` (safety) | `OBJECTID` `AIA` `Airport` · `NAME` `DESCRIP` | item modified 2025-03 | — | T7 `IDARPT` all null — join on `NAME`; old city host dead |
| D8 | County gate — Monterey | Monterey County · `https://maps.co.monterey.ca.us/server/rest/services/Planning/Airport_Safety_Zones/FeatureServer/0` | `OBJECTID` `zone` `Airport` `Definition` `ALUCP_link` | item 2026-07-23 | — | `zone` has nulls; OPTIONS /query 404 (GET works) |
| D9 | Airport property | Caltrans Aeronautics · `https://caltrans-gis.dot.ca.gov/arcgis/rest/services/CHaviation/Airport_Boundaries/FeatureServer/0` | `OBJECTID` `AIRPORTID` `FACILITY` | no edit date published — *"Caltrans, date not published"* | — | slow (26.8 s once) — fetch per airport, cache |
| D10 | Public airports register (catchment competitors) | Caltrans · `…/CHaviation/Public_Airport/FeatureServer/0` | `OBJECTID` `AIRPORTID` `FACILITY` `COUNTY` `FNCTNLCLSS` `LATDD` `LONGDD` | no edit date — *"Caltrans register, 242 rows, fetched <date>"* | — | — |
| D11 | Military fields (refusal) | Caltrans · `…/CHaviation/Military_Airport/FeatureServer/0` | `OBJECTID` `AIRPORTID` `FACILITY` | — | — | — |
| D12 | Airspace (context) | FAA · `…/Class_Airspace/FeatureServer/0` | `NAME` `CLASS` `LOWER_VAL` `LOWER_UOM` `UPPER_VAL` `UPPER_UOM` | 2026-10-29 | — | each value has its own `_UOM` |
| D13 | Drone ceilings (advisory, context) | FAA · `…/FAA_UAS_FacilityMap_Data_V5/FeatureServer/0` | `CEILING` `UNIT` `APT1_FAAID` | last edit 2023-04-03 | — | `maxRecordCount` 1,000 — query by extent, page |
| D14 | Airport-mapping (where covered) | FAA · `…/AM_Runway/FeatureServer/0` | `FAA_ID` `RWY_ID` `SURFACE` `RWY_OPER` | 2026-10-29 | VNY: none → cited absence | T8 coded domains; `DESIGNATOR` null |
| D15 | Catchment households | Census ACS 2024 5-year, table B11001, keyless bulk file `https://www2.census.gov/programs-surveys/acs/summary_file/2024/table-based-SF/data/5YRData/acsdt5y2024-b11001.dat` + block-group internal points from TIGERweb `https://tigerweb.geo.census.gov/arcgis/rest/services/TIGERweb/tigerWMS_ACS2024/MapServer/10` | `GEO_ID`, `B11001_E001`; `GEOID` `INTPTLAT` `INTPTLON` | ACS 2024 5-yr (file 2026-01-29) | — | the Census API is keyed (302 → missing_key); the bulk file is the lane; TIGERweb layer JSON OID null, ids `OBJECTID` |

Not bound: the airport 5010 master record (ADIP needs an `Authorization` header; the Caltrans 5010 link is
dead) — the About says so. The Part 150 noise exposure map for VNY (2011/2016) exists only as PDF —
reference only.

## 4. Verify — commands and literal responses

Run on 2026-11-15 (Step 2 harvest and re-probe, two sessions 2 h 39 min apart) and **2026-11-16 (this
recipe)**. Times are UTC.

### 4.1 The services (D1–D14)

```
# D1 · 2026-11-15T07:33:12Z GET .../US_Airport/FeatureServer/0/query?where=IDENT='VNY'&outFields=GLOBAL_ID,IDENT,NAME,ELEVATION,IAPEXISTS,TYPE_CODE,PRIVATEUSE,MIL_CODE,LATITUDE,LONGITUDE&returnGeometry=true&f=json
HTTP 200 time=0.79s   Access-Control-Allow-Origin: *   objectIdFieldName OBJECTID   SR 4269
{'GLOBAL_ID':'F0AFB4E6-592A-46B2-A76A-5376CC5A0016','IDENT':'VNY','NAME':'Van Nuys','ELEVATION':802.1,'IAPEXISTS':1,
 'TYPE_CODE':'AD','PRIVATEUSE':0,'MIL_CODE':'CIVIL','LATITUDE':'34-12-35.3000N','LONGITUDE':'118-29-23.9000W'}
 geometry {'x': -118.48997222199995, 'y': 34.20980555600005}
# D1 · 2026-11-16T05:02:42Z where=STATE='CA' AND PRIVATEUSE=0 returnCountOnly -> {"count":244}
#   group by TYPE_CODE, MIL_CODE -> [{'n': 2, 'TYPE_CODE': 'AD', 'MIL_CODE': 'ALL'}, {'n': 241, 'TYPE_CODE': 'AD', 'MIL_CODE': 'CIVIL'}, {'n': 1, 'TYPE_CODE': 'SP', 'MIL_CODE': 'CIVIL'}]
# D1 · 2026-11-15 C1 re-probe: faa-us-airport | 873 (STATE='CA') | OID OBJECTID (layer json) | OBJECTID (ids) | ACAO *

# D2 · 2026-11-16T04:56:42Z GET Runways AIRPORT_ID=<VNY GUID> outSR=4326 -> HTTP 200 ACAO * objectIdFieldName OBJECTID n 2
2453 16L/34R LENGTH 4013 WIDTH 75 ASPH vertices 5 derived 4019.3 ft ends (-118.490016, 34.219001) (-118.488977, 34.20801)
2454 16R/34L LENGTH 8001 WIDTH 150 ASPH vertices 5 derived 8014.4 ft ends (-118.489181, 34.196999) (-118.491252, 34.218915)

# D3 · 2026-11-15T07:33:53Z point -118.48997,34.20981 distance=5556 m (3.0 NM) returnCountOnly -> {"count":154}
# D3 · 2026-11-16T04:59:10Z DOF within 1 NM of the pad count HTTP 200 ACAO * t 0.43 s -> 84
# D3 · TR.20/TR.21: the app filters the 3-NM set to 1 NM in the browser by haversine -> 83 (OID 59690 sits at
#      1.00033 NM: inside by the server's distance, outside by haversine). The app's figure is 83 (haversine).
# D3 · 2026-11-16T04:59:10Z DOF within 1 NM top AMSL HTTP 200 ACAO * t 0.59 s -> [{"OBJECTID": 59583, "OAS_Number": "06-001034", "Type_Code": "TOWER             ", "AGL": 81, "AMSL": 874, "Verified": "O", "Study": "              ", "Date": "2012171"}, {"OBJECTID": 59396, "OAS_Number": "06-029637", "Type_Code": "CTRL TWR          ", "AGL": 95, "AMSL": 868, "Verified": "O", "Study": "              ", "Date": "2013073"}, {"OBJECTID": 59582, "OAS_Number": "06-029715", "Type_Code": "TOWER             ", "AGL": 74, "AMSL": 867, "Verified": "O", "Study": "              ", "Date": "2013073"}, {"OBJECTID": 59655, "OAS_Number": "06-029718", "Type_Code": "TOWER             ", "AGL": 69, "AMSL": 867, "Verified": "O", "Study": "              ", "Date": "2013073"}, {"OBJECTID": 59448, "OAS_Number": "06-029717", "Type_Code": "TOWER             ", "AGL": 85, "AMSL": 866, "Verified": "O", "Study": "2024AWP04522OE", "Date": "2025263"}]
# D3 · fields: OBJECTID(OID) OAS_Number Verified Country State City Lat_DMS Long_DMS Lat_DD Long_DD Type_Code Quantity AGL(SmallInteger) AMSL(SmallInteger) Lighting Horizontal Vertical Marking Study Action Date ; maxRec 2000
# D3 · CA: faa-dof | 51770 (State='CA') | OID OBJECTID | ACAO *

# D5 · 2026-11-15T07:34:34Z .../nasr/info?edition=current, Accept: application/json -> HTTP 200 Content-Type: application/json (no access-control-allow-origin header)
{"status":{"code":200,"message":"OK"},"edition":[{"editionName":"CURRENT","format":"ZIP","editionDate":"10/29/2026","editionNumber":11,"product":{...}}]}
# 07:34:22Z ...?edition=next -> editionDate 11/26/2026, editionNumber 12
# 2026-11-15T10:15:39Z nasr chart (Accept: application/json) -> 502  ·  10:15:53Z curl -> HTTP 502 (122 B)
# 2026-11-16T05:01:45Z NASR info current HTTP 200 0.681791s
{"status":{"code":200,"message":"OK"},"edition":[{"editionName":"CURRENT","format":"ZIP","editionDate":"10/29/2026","editionNumber":11}]}
# 2026-11-16T05:01:46Z NASR info current HTTP 200 0.493623s   (same body)

# D6 · 2026-11-15T07:30:31Z GET .../DRP/Open_Data/MapServer/43?f=json
HTTP 200 time=1.61s   Access-Control-Allow-Origin: http://localhost:8162
layer JSON "objectIdField": null (MapServer layer); fields: OBJECTID(esriFieldTypeOID), AIRPORT, Shape, AIRPORT_NAME
# 07:30:33Z .../43/query?where=1=1&returnCountOnly=true&f=json -> HTTP 200 {"count":15}
# 07:30:34Z .../43/query?where=1=1&returnIdsOnly=true&f=json -> {"objectIdFieldName":"OBJECTID","objectIds":[12,8,16,416,5,14,7,3,2,1,9,6,15,4,11]}
# layer 44  polygon, fields OBJECTID(OID) AIRPORTS_R AIRPORTS_1 ZONE_TYPE ZONE_TYPE_2 AIRPORT_NAME ; count {"count":96}
# 07:31:02Z envelope -118.53,34.17,-118.45,34.25 (4326) -> OID 21 Inner Safety Zone Van Nuys | OID 23 Runway Protection Zone Van Nuys | OID 29 Runway Protection Zone Van Nuys | OID 31 Inner Safety Zone Van Nuys
# layer 47  fields OBJECTID(OID) CLASS AIRPORT_NAME DATE_RECEIVED SOURCE ; {"count":35}
{'AIRPORT_NAME':'Van Nuys','CLASS':'65','DATE_RECEIVED':'10/6/2026','SOURCE':'CA Airport Noise Standards Quarterly Report – 2nd Quarter - Van Nuys (2026)'}
{'AIRPORT_NAME':'Van Nuys','CLASS':'70','DATE_RECEIVED':'10/6/2026', same source}

# D7 · 2026-11-15T07:32:10Z GET .../ALUCP_Mapping_Tool_Updates_6_10_24_WFL1/FeatureServer?f=json -> HTTP 200 ACAO * maxRecordCount 2000
layer 5 AIA      objectIdField OBJECTID, maxRec 2000/std 2000, fields OBJECTID AIA Airport ReviseDate ... ; count+extent -> {"count":37,...}
layer 8 Safety   objectIdField OBJECTID, fields NAME DESCRIP STATUS RUNWAYENDD ... IDARPT ... -> {"count":216,...}
# 07:39:09Z layer 8 returnDistinctValues IDARPT -> only None (all null)
# 2026-11-15T07:31:30Z and 07:38:27Z GET https://webmaps.sandiego.gov/arcgis/rest/services?f=json -> curl: (28) Failed to connect ... HTTP 000 (twice)

# D8 · monterey-aluc-zones | 48 | OID OBJECTID | ACAO http://localhost:8162 (TR.04) ; OPTIONS /query 404 ; fields OBJECTID, zone, Airport, IATAcode, Definition, Acres, ALUCP_link
# D9 · caltrans-airport-boundaries | 221 | OID OBJECTID | ACAO http://localhost:8162
# D10 · caltrans-public-airports | 242 | OID OBJECTID | ACAO http://localhost:8162 ; fields OBJECTID, FACILITY, MAPLABEL, AIRPORTID, CITY, COUNTY, FNCTNLCLSS, ... LATDD, LONGDD
# D11 · caltrans-military-airports | 23 | OID OBJECTID ; fields(21): OBJECTID, FACILITY, FACWEB, AIRPORTID, CITY, COUNTY, FNCTNLCLSS, STATECLASS, FACUSETYPE, OWNERSHIP, OWNER, ...
# D12 · faa-class-airspace | 6041 | OID OBJECTID | ACAO * ; demo box vny_3nm: 10
#   fields(39): OBJECTID, GLOBAL_ID, IDENT, ICAO_ID, NAME, UPPER_DESC, UPPER_VAL, UPPER_UOM, UPPER_CODE, LOWER_DESC, LOWER_VAL, LOWER_UOM, LOWER_CODE, TYPE_CODE, LOCAL_TYPE, CLASS, ...
# D13 · faa-uasfm | 370441 | OID OBJECTID | maxRecordCount=1000 | page 5000 -> returned 1000 exceededTransferLimit=true ; vny_3nm: 239
# D12/D13 · TR.19: the app's 3-NM box (ARP ± 3 NM envelope, layers.mjs) returns airspace 9 / UAS 208; the 10 / 239
#      above came from the Step-2 probe box vny_3nm -118.55,34.15,-118.43,34.27 (wider). Box counts, never in a verdict.
#   fields(43): OBJECTID, CEILING, UNIT, MAP_EFF, LAST_EDIT, LATITUDE, LONGITUDE, GLOBALID, ARPT_COUNT, APT1_FAAID, APT1_ICAO, APT1_NAME, APT1_LAANC, ...
# D14 · faa-amdb-runway | 502 | OID OBJECTID ; demo boxes {"vny_3nm":0,"sjc":2} ; fields OBJECTID, FAA_ID, ICAO_ID, DESIGNATOR, SURFACE, RWY_OPER, RWY_ID

# D15 · 2026-11-15T07:32:27Z curl -sI .../5YRData/acsdt5y2024-b11001.dat -> HTTP/1.1 200 OK  Content-Length: 45827971  Last-Modified: Thu, 29 Jan 2026 12:42:57 GMT
GEO_ID|B11001_E001|B11001_M001|B11001_E002|B11001_M002|...
CA BG rows (^1500000US06):    25607
# D15 · 2026-11-16T04:59:44Z TIGERweb ACS2024 L10 Census Block Groups fields ['MTFCC', 'OID', 'GEOID', 'STATE', 'COUNTY', 'TRACT', 'BLKGRP', 'BASENAME', 'NAME', 'LSADC', 'FUNCSTAT', 'AREALAND', 'AREAWATER', 'STGEOMETRY', 'STGEOMETRY.LEN', 'CENTLAT', 'CENTLON', 'INTPTLAT', 'INTPTLON', 'OBJECTID', 'STGEOMETRY_Length', 'STGEOMETRY_Area'] ACAO http://localhost:8162
# D15 · 2026-11-15T10:15:38Z census_api (2024 ACS BG, no key) -> 302 https://api.census.gov/data/missing_key.html
```

### 4.2 The demo pad and the ground (D2, D4, D6, D9)

```
# imagery looked at 2026-11-16 (USGS/Esri tiles, z16, reference only): the pad sits in the row of hangars and aprons
# west of runway 16R/34L, east of the airport's west perimeter road.
# pad (-118.4935, 34.205) (WGS84)  ARP (-118.48997222199995, 34.20980555600005)
# distance pad->ARP ft 2049.5  NM 0.3373
# 16L/34R: nearest point of runway polygon 1719.5 ft at (-118.489101, 34.208002); to centreline 1750.3 ft at (-118.488977, 34.20801) (t=1 from end_a)
# 16R/34L: nearest point of runway polygon 996.1 ft at (-118.490206, 34.205213); to centreline 1070.9 ft at (-118.489959, 34.205229) (t=0.376 from end_a)
# 2026-11-16T04:57:38Z EPQS pad (-118.4935, 34.205) HTTP 200 ACAO * t 5.93 s value 765.7014786461474 res 1 rasterId 105942
# 2026-11-16T04:57:39Z EPQS near-poly 16R/34L (-118.49020611047833, 34.2052128927835) HTTP 200 ACAO * t 5.78 s value 766.5045675629223 res 1 rasterId 105942
# 2026-11-16T04:57:41Z EPQS 16R/34L cl 0 ft from end_a (-118.489181, 34.196999) HTTP 200 ACAO * t 1.76 s value 745.4628569683277 res 1 rasterId 105942
# 2026-11-16T04:57:41Z EPQS 16R/34L cl 1002 ft from end_a (-118.48944, 34.199738) HTTP 200 ACAO * t 5.18 s value 752.56199879655 res 1 rasterId 105942
# 2026-11-16T04:57:41Z EPQS 16R/34L cl 2004 ft from end_a (-118.489699, 34.202478) HTTP 200 ACAO * t 5.24 s value 759.9683689384096 res 1 rasterId 105942
# 2026-11-16T04:57:41Z EPQS 16R/34L cl 3005 ft from end_a (-118.489958, 34.205218) HTTP 200 ACAO * t 1.75 s value 767.629552861389 res 1 rasterId 105942
# 2026-11-16T04:57:43Z EPQS 16R/34L cl 4007 ft from end_a (-118.490217, 34.207957) HTTP 200 ACAO * t 6.45 s value 774.5514263998181 res 1 rasterId 105942
# 2026-11-16T04:57:43Z EPQS 16R/34L cl 5009 ft from end_a (-118.490475, 34.210696) HTTP 200 ACAO * t 18.59 s value 781.8609773227001 res 1 rasterId 105942
# 2026-11-16T04:57:44Z EPQS 16R/34L cl 6011 ft from end_a (-118.490734, 34.213436) HTTP 200 ACAO * t 5.74 s value 789.3085482007862 res 1 rasterId 105942
# 2026-11-16T04:57:44Z EPQS 16R/34L cl 7013 ft from end_a (-118.490993, 34.216176) HTTP 200 ACAO * t 4.91 s value 795.8610168586279 res 1 rasterId 105942
# 2026-11-16T04:57:44Z EPQS 16R/34L cl 8014 ft from end_a (-118.491252, 34.218915) HTTP 200 ACAO * t 5.65 s value 801.8796281273388 res 1 rasterId 105942
# 2026-11-16T04:57:38Z EPQS 16L/34R cl 0 ft from end_a (-118.490016, 34.219001) HTTP 200 ACAO * t 5.56 s value 800.3277671787292 res 1 rasterId 105942
# 2026-11-16T04:57:39Z EPQS 16L/34R cl 4019 ft from end_a (-118.488977, 34.20801) HTTP 200 ACAO * t 2.79 s value 771.9725507923597 res 1 rasterId 105942
# 2026-11-15T10:10:27Z  16R/34L (8001 ft) end -118.4915,34.218899  EPQS 801.72 ft     (TR.04, other day: same end within 0.2 ft)

# 2026-11-16T04:58:40Z LA L43 AIA HTTP 200 ACAO http://localhost:8162 t 1.72 s -> [{"OBJECTID": 5, "AIRPORT": "Van Nuys", "AIRPORT_NAME": "Van Nuys"}]
# 2026-11-16T04:58:42Z LA L44 RPZ/ISZ HTTP 200 ACAO http://localhost:8162 t 0.61 s -> []
# 2026-11-16T04:58:42Z LA L47 CNEL HTTP 200 ACAO http://localhost:8162 t 0.6 s -> []
# 2026-11-16T04:58:43Z Caltrans Airport_Boundaries HTTP 200 ACAO http://localhost:8162 t 26.78 s -> [{"OBJECTID": 20, "AIRPORTID": "VNY", "FACILITY": "VAN NUYS AIRPORT"}]
# 2026-11-16T05:02:41Z US_Airport within 5,000 ft (1524 m) of pad -> [{"IDENT":"VNY","NAME":"Van Nuys","TYPE_CODE":"AD","PRIVATEUSE":0,"ELEVATION":802.1,"MIL_CODE":"CIVIL"}]

# the build-time grid (D4)
# 2026-11-16T04:59:11Z 3DEPElevation ImageServer info HTTP 200 ACAO * t 1.36 s {'currentVersion': 11.3, 'name': '3DEPElevation', 'pixelType': 'F32', 'pixelSizeX': 0.9999999900119095, 'pixelSizeY': 0.9999999900119095, 'maxImageWidth': 8000, 'maxImageHeight': 8000, 'bandCount': 1, 'capabilities': 'Image,Metadata,Catalog'} SR 3857
# 2026-11-16T04:59:12Z getSamples pad + nearest runway point HTTP 200 ACAO * t 7.12 s -> [('233.389022827', 765.71, 1), ('233.639343262', 766.53, 1)]      (metres, ft, resolution)
# 2026-11-16T04:59:19Z exportImage bbox -118.5500,34.1498,-118.4300,34.2698 1200x1200 F32 tiff HTTP 200 ACAO * type image/tiff t 6.12 s bytes 6555206   md5 9503bbff20505f426aeca5258b4fc0f4
# grid mode F size (1200, 1200) tags compression 1
# grid pad: 766.01 ft vs EPQS 765.70 ft  diff +0.31
# grid near 16R/34L: 766.77 ft vs EPQS 766.50 ft  diff +0.26
# grid 16R/34L N end: 801.81 ft vs EPQS 801.88 ft  diff -0.07
# grid 16R/34L S end: 745.41 ft vs EPQS 745.46 ft  diff -0.05
# grid ARP: 776.16 ft vs EPQS 776.03 ft  diff +0.13
#   (this check point is the ARP rounded to 4 decimals, -118.4898, 34.2098 — the offline suite and tools/grid.py read the same point)
# cell size deg 9.999999999999194e-05 ~ ft E-W 30.1  N-S 36.5
# grid extrema m (188.55702209472656, 372.356689453125) ft [618.6, 1221.6]
```

### 4.3 The demo ladder (computed from §4.2; the offline suite reproduces it)

```
# [grid] ground 766.01 ft · runway point 766.77 ft · top of 45-ft hangar 811.01 ft MSL · d 996.1 ft · ARP 0.3373 NM
     776.73 ft MSL  margin  -34.28  §77.9(b) 100:1 from the runway point (3DEP)
     812.06 ft MSL  margin   +1.05  §77.9(b) 100:1 from the airport elevation (upper bound, not used)
     952.10 ft MSL  margin +141.09  §77.19(a) horizontal: airport elev + 150
     966.01 ft MSL  margin +155.00  §77.9(a) 200 ft AGL
    1002.10 ft MSL  margin +191.09  §77.17(a)(2) within 3 NM of ARP: max(200 AGL, apt elev + 200)
    1265.01 ft MSL  margin +454.00  §77.17(a)(1) 499 ft AGL
# [EPQS] ground 765.70 ft · runway point 766.50 ft · top of 45-ft hangar 810.70 ft MSL · d 996.1 ft · ARP 0.3373 NM
     776.47 ft MSL  margin  -34.24  §77.9(b) 100:1 from the runway point (3DEP)
     812.06 ft MSL  margin   +1.36  §77.9(b) 100:1 from the airport elevation (upper bound, not used)
     952.10 ft MSL  margin +141.40  §77.19(a) horizontal: airport elev + 150
     965.70 ft MSL  margin +155.00  §77.9(a) 200 ft AGL
    1002.10 ft MSL  margin +191.40  §77.17(a)(2) within 3 NM of ARP: max(200 AGL, apt elev + 200)
    1264.70 ft MSL  margin +454.00  §77.17(a)(1) 499 ft AGL
```

**Reads:** binding **§77.9(b) at 776.7 ft MSL, margin −34.3 ft → notice required**; break-even height
776.73 − 766.01 = **10.7 ft AGL**; next rung up §77.19(a) at 952.1 (+141.1). The grid and the point
service agree to 0.04 ft on the margin. Conical: n/a (inside the 10,000-ft horizontal surface).
Transitional: not computed, flagged *may bind* (1,070.9 ft from the centreline < 1,550 ft). The runway
falls 56.4 ft along 16R/34L (801.9 → 745.5), which is the size of the error the airport-elevation reading
can make.

**Regression fixture (v1, San José, arithmetic only — inputs not re-measured today except the SJC ground,
45.60 ft by EPQS on 2026-11-15):** airport elevation 62.3 ft MSL, longest runway 11,000 ft (100:1), site
14,000 ft from the nearest runway point and 2.30 NM from the ARP, ground 85 ft, height 130 ft AGL → top 215;
with the slope started at the airport elevation: §77.9(b) 202.3 (−12.7), §77.9(a) 285, §77.17(a)(2)
max(85, 62.3) + 200 = 285, §77.17(a)(1) 584 (v1 printed 585 with the 500-ft cap). The offline suite holds
this as a pure-arithmetic fixture with the start elevation passed in.

### 4.4 Catchment (D10, D15)

```
# 2026-11-16T05:00:21Z Public_Airport all rows HTTP 200 ACAO http://localhost:8162 n 242 exceeded None
# within 10 statute mi (haversine, ARP->register point, excl. VNY): 2
# within 25 statute mi (haversine, ARP->register point, excl. VNY): 6
# within 50 statute mi (haversine, ARP->register point, excl. VNY): 18
# nearest 12:
   (0.0, 'VNY', 'VAN NUYS AIRPORT', 'Los Angeles', 'Metropolitan')
   (5.55, 'WHP', 'WHITEMAN AIRPORT', 'Los Angeles', 'Metropolitan')
   (7.53, 'BUR', 'BOB HOPE AIRPORT', 'Los Angeles', 'Commercial/Primary')
   (13.58, 'SMO', 'SANTA MONICA MUNICIPAL AIRPORT', 'Los Angeles', 'Metropolitan')
   (19.07, 'LAX', 'LOS ANGELES INTERNATIONAL AIRPORT', 'Los Angeles', 'Commercial/Primary')
   (21.72, 'HHR', 'JACK NORTHROP FIELD/HAWTHORNE MUNICIPAL AIRPORT', 'Los Angeles', 'Metropolitan')
   (22.57, 'L70', 'AGUA DULCE AIRPARK', 'Los Angeles', 'Limited Use')
   (26.21, 'CPM', 'COMPTON/WOODLEY AIRPORT', 'Los Angeles', 'Metropolitan')
   (27.39, 'EMT', 'SAN GABRIEL VALLEY AIRPORT', 'Los Angeles', 'Metropolitan')
   (29.37, 'TOA', 'ZAMPERINI FIELD AIRPORT', 'Los Angeles', 'Metropolitan')
   (33.3, 'LGB', 'LONG BEACH AIRPORT DAUGHERTY FIELD', 'Los Angeles', 'Commercial/Primary')
   (33.99, 'SZP', 'SANTA PAULA AIRPORT', 'Ventura', 'Community')
```

Households per band are **computed at the build (3c-1)** from D15: every California block-group row of the
bulk file joined to its TIGERweb internal point (the join must leave **0 rows without a point**, as it did
for 11,309 Southern California rows on 2026-11-15), haversine distance to the ARP, bands 10 / 25 / 50 mi;
denominator = households within 50 mi; the offline suite asserts numerator + outside = denominator per
band and records the three figures in §6.1.

### 4.5 Traps (numbered; each inverted in a suite)

| # | Trap | Guard |
|---|---|---|
| T1 | `Runways.AIRPORT_ID` is the airport's **GUID** (`GLOBAL_ID`), not the ident — `AIRPORT_ID='VNY'` returns nothing | live suite asserts the ident query returns 0 and the GUID query 2 |
| T2 | Runway geometry is a **polygon** (FAA) or a closed rectangle outline (Caltrans) — a first/last-vertex "centreline" has zero length | derive by the longest-edge axis; offline asserts derived vs published within 0.5 % (VNY 8,014.4 vs 8,001; 4,019.3 vs 4,013) |
| T3 | DOF text fields are **space-padded** (`Type_Code` 18 chars, `Study` 14 spaces when empty); `Date` is Julian `YYYYDDD` | trim everywhere; blank study renders *"no study number"*; `2025263` → 2025-09-20 |
| T4 | 3DEP ImageServer values are **metres**; EPQS returns feet only with `units=Feet` | the grid tool converts once (× 3.280839895) and the offline suite checks five points against EPQS within ±0.5 ft |
| T5 | The elevation reply carries **no datum field** | the datum is named from 3DEP's documentation (NAVD88) on screen and sheet; never inferred from the payload |
| T6 | The NASR cycle endpoint sends **no CORS header** and returned **502 twice** on 2026-11-15 | called by `server.mjs` only; last good on disk; computed fallback labelled |
| T7 | San Diego safety zones' `IDARPT` is **all null**; the city's old ALUC host is dead | join on `NAME`; bind the SDCRAA ArcGIS Online service |
| T8 | Airport-mapping (AMDB) uses **coded-value domains** (`SURFACE` 1 = hard/paved …, `RWY_OPER` 2 = open …) and `DESIGNATOR` is null for runways | decode from the layer's domains; never print a raw code; identifier from `RWY_ID` |
| T9 | MapLibre paint cannot read CSS variables — ink-coloured lines vanish on a theme swap | re-paint centrelines and labels on every theme change (browser suite screenshots both) |
| T10 | **Starting §77.9(b) at the airport elevation overstates the ceiling** where the runway falls away (VNY: by 35.3 ft at the pad, up to 56.6 ft) and flips the demo verdict | rule 4: the runway point's ground; upper bound printed, never binding (offline asserts both values) |
| T11 | §77.17 cap is **499 ft**, and (a)(2) is measured from the **ARP** in NM | offline asserts 499 and the ARP distance; grep for `500` in the domain module fails the suite |
| T12 | The county plan's appendix reprints the **pre-2010** Part 77 (notice "§77.13", "30 days") | the app quotes the current eCFR only (§77.7(b), 45 days); offline greps rendered text for "77.13" and "30 days" |
| T13 | The national FAA layers return **national** totals for `1=1` (19,558 airports; 656,884 obstacles) | always filter `STATE='CA'` / by distance |
| T14 | UAS facility-map `maxRecordCount` is **1,000** | query by extent and page; never claim a complete set from one page |
| T15 | Caltrans services can take **~27 s** to answer a point query | fetch the airport's features once per airport switch, cache, show a fetching chip; never block the ladder on Caltrans |

## 5. Build steps — the house vanilla pattern

### 5.0 Guided wizard — the answers that set the defaults

| Question | Default | Effect |
|---|---|---|
| Airport | **VNY** | the opening field; the grid shipped for it |
| Demo pad | **−118.4935, 34.2050, 45 ft AGL** | the *Demo pad* chip |
| Runway designation default | *other than utility or visual* where `IAPEXISTS=1` or a runway > 3,200 ft | §2.3 rule 8 |
| Theme | dark | §2.4 |
| Port | **8162** (this sector's range 8160–8169) | `server.mjs` |

### 5.1 Prerequisites and vendoring

`strata/packages/map-controls/dist/` must exist (built once before the wave; do not rebuild). Then:

```bash
cd strata
node packages/map-controls/scripts/vendor.mjs <app>
node packages/map-controls/scripts/check-drift.mjs <app>     # must print OK
```

The old working `app/` is replaced wholesale only after its frozen v1 copy is confirmed (count + bytes).

### 5.2 Build-time tables (`tools/`, run once per release)

1. `tools/grid.py` — export the D4 box (exactly the §4.2 call), convert to ft, write `data/ground-vny.bin`
   (Uint16, tenths of a foot, row-major, north-up) + `data/ground-vny.json` (bbox, size, cell, units, source
   URL, export time, md5 of the TIFF); assert the five §4.2 points within ±0.5 ft of EPQS.
2. `tools/airports.py` — D1 public-use CA (244) + D11 military register → `data/airports.json` (ident,
   GLOBAL_ID, name, elevation, IAPEXISTS, type, use, military flag, ARP); the picker reads it locally.
3. `tools/catchment.py` — D15 bulk file + TIGERweb internal points → `data/catchment-vny.json` (bands,
   households numerator / denominator / outside, BG count, vintage) and the D10 competitors per band.
4. `tools/reprobe.py` — re-runs §4.1 counts and OIDs and the §4.2 pad inputs; fails on drift.

### 5.3 Files

```
app/
  index.html            header, page switch, three pages, footer
  ladder.mjs            the domain (pure, no DOM): plane, runway centreline, distances, rungs, binding, verdict, clock, county test
  layers.mjs            per-page layer descriptors, the house ESRI drawingInfo → MapLibre compiler, MAP_CONTROLS_SPEC per map
  sheet.mjs + pdf.mjs   the 7460-1 field sheet (CSV + PDF)
  sites.mjs             local site-list reader (CSV), batch screening
  styles.css            §2.4 tokens
  server.mjs            static + /api/nasr (cycle proxy with last-good file), port 8162 only
  test-render.mjs       offline suite
  test-aviation.mjs     live suite
  drive.mjs             browser suite (CDP 9162)
  data/                 ground-vny.bin/.json · airports.json · catchment-vny.json · nasr-last-good.json
  map-controls/         vendored 1.0.4
  tools/                §5.2
  README.md
```

### 5.4 `ladder.mjs` — the domain

`probe(input, ctx)` → `{ site, heightAgl, ground: {value, unit:'ft', datum:'NAVD88', source}, airport,
runways[], nearest: {runway, point, dFt, groundFt}, arpNm, designation, rungs[], binding, next, margin,
verdict, upperBound, county, notComputed[], clock, cycle }`. Every rung: `{ id, clause, label, valueFt,
unit:'ft MSL', formula, inputs: [{name, value, unit, datum, source}], applies, note }`. The same function
runs in the browser and in both suites (no DOM, no fetch).

### 5.5 `layers.mjs` — the map spec

One descriptor list per page (§2.5 *Layers*); ESRI `drawingInfo` for every layer (no invented styling);
`esriSMSTriangle` / `esriSMSCircle` only (never `esriSMSPath`); fills ≤ 40/255; DOF fetched by distance and
paged (`resultOffset` is safe here — ≤ 2,000 rows by distance; assert `exceededTransferLimit` false or page).

### 5.6 The ladder, the section and the neighbours

The rail is an SVG on a linear ft-MSL scale from (ground − 20) to (highest valued rung + 40), labels never
overlapping (nudged, with leader lines); not-computed rungs sit above the scale in their own band. The
section samples the grid every 25 ft along pin → runway point. The neighbours table pages 25 rows.

### 5.7 The export — the 7460-1 field sheet

CSV columns: `site_name, lon, lat, height_agl_ft, ground_ft, ground_source, top_msl_ft, rung_id, clause,
rule_text, formula, value_ft_msl, unit, datum, inputs, sources, applies, binding, margin_ft, verdict,
upper_bound_ft, county_result, county_source, designation, construction_start, permit_application,
latest_filing_day, nasr_cycle, cycle_source, fetch_times, method, not_of_record`. PDF: page 1 title + badge
(demo pad / site) + verdict + the rail **as text** (rung, value, margin — one line each; the rail is HTML,
not a canvas) + map snapshot; page 2 the rung table; page 3 inputs, sources,
standards named, not computed, §77.9(e) not evaluated; footer sentence on every page. File stem
`7460-1-field-sheet_<airport>_<lon>_<lat>_<h>ft_DRAFT` (`_DEMO-PAD` while the demo pad is active). PDF text
is WinAnsi: no `⚑` or other glyph outside it (use words).

### 5.8 Local state and write-back

Site, height, designation, dates, loaded site list: in the page (and `localStorage` behind try/catch for the
last site only), labelled *local — not shared*. **No write-back is documented**: the old obstruction-case
write is not carried, and nothing in the loop needs one.

### 5.9 Run

```bash
node app/server.mjs 8162
node app/test-render.mjs          # offline
node app/test-aviation.mjs        # live
CDP_PORT=9162 node app/drive.mjs 8162   # browser
```

## 6. Verify the app

**Three suites.** Offline (`node --check` first): the §4.3 ladder reproduced to 0.01 ft from the shipped
grid; the SJC fixture; T2, T4, T10, T11, T12 inverted; every rung object carries value + unit + datum +
source; forbidden words absent from rendered strings; contrast pairs ≥ 4.5:1; the catchment numerator +
outside = denominator per band. Live: §4.1 counts and OIDs re-read; T1 inverted; county point tests at the
pad; the NASR cycle via the server; a blocked FAA host keeps last good. Browser (`drive.mjs`, real headless
Chrome over CDP): first paint, the three pages, the demo path, Esc order, resizable rail / bench / bands
and drawer, light ↔ dark basemap swap with centrelines re-painted, map-controls conformance on each of the
three maps (§2.5), the network log.

**General checks:** *local — not shared* on the site state and the list, and their export opens · the
not-of-record footer on screen and on every sheet page · vintage on every figure (cycle, ACS, county dates,
grid export date) · "no data here" states (§2.7) render · every distance labelled straight-line with its
unit · "+N more" on every paged table · the cluster in order on all three maps, the gallery lists the full
catalog (screenshot of it open) · `check-drift` OK · **no OpenFreeMap request** in the network log.

**Sector checks:** SR-6 — every number on the rail and sheet has a unit and every height a datum (DOM
assertion) · SR-1 — the cycle chip, a forced cycle failure shows *computed*, a blocked FAA host keeps the
last ladder · SR-5 — footer, sheet title, forbidden words · SR-4 — **zero requests carry the pin** while
the pin is inside the grid (request log over the whole demo path), and the asked call happens only after
*Send once* · SR-2 — no road distance, no drive time · SR-8 — catchment rows carry numerator, denominator,
outside, source and vintage.

**Demo path (screenshots feed the hand-off pack):** (1) first paint at VNY with the cycle chip; (2) *Demo
pad* → 45 ft → the rail reads §77.9(b) 776.7 binding, −34.3 ft, *notice required*, the upper-bound line,
the county rung inside the VNY influence area, transitional flagged; height to 10 ft → *below notice
criteria on these inputs*; (3) Export → the sheet opens with the title, the demo-pad badge, every rung row
and the footer on every page.

**Old vs new (3c-3):** open the frozen v1 app on port 8163 beside the new one; confirm everything v1 did
well is kept (ladder thesis, rung sources, traps, military refusal, not-computed rung) and record each
dropped v1 feature with its reason (the obstruction-case write; CARTO default basemaps; address search;
draw/locate; the 2,339-service catalog drawer — not carried: the bench lists the bound sources instead;
the **feed-status bar** — replaced by the NASR chip, the *fetching:* chip and each layer's *About* line
("fetched hh:mm" / "last good copy, fetched hh:mm"), so freshness sits on the figure it qualifies (SR-1);
the **height slider** — replaced by the height field, ↑/↓ ±1 ft and Shift ±10, exact feet from the
keyboard). Loaded sites are listed on the Assets bench (row → ladder, connection 10), **not drawn** on the
map — a site list is the lead's private input and stays a table. Full table: `OLD-VS-NEW.md`.

### 6.1 Handback — TR.22, 2026-11-16

> **722 assertions green** (75 live + 374 offline + 273 browser, the browser count including map-controls
> conformance 75/0 — 25 × 3 maps), verified 2026-11-16 (live 07:50Z, 0 drift; browser on my server :8162 + Chrome
> :9162, both stopped by the suite). `check-drift` OK — `@strata/map-controls` 1.0.4, 40 files identical. Runs at
> `node app/server.mjs 8162` → `http://localhost:8162/`. The v1 app and recipe stay frozen beside this folder as version v1 (verified at TR.17/TR.19).
>
> **Fixed in TR.22** (a first browser run read 268/5 during a transient outage of the LA County and Caltrans hosts):
> (1) the county rung read **"outside"** when the county layers had not loaded — now *"Not determined — the … layer
> did not load"* (`countyInput` marks unread layers; `countyRung` returns `unknown`; +6 offline assertions);
> (2) the maps had no `error` listener, so a failed tile/source fetch printed a console error — now a warning naming
> the source, kept in `S.mapErrors`; (3) the site button reads **✕ remove site** (the word *clear* is off the screen).
> The v1 failures in that run were v1's own "Caltrans registry unreachable"; the re-run loaded v1 and confirmed it.
>
> **Honest limits:** a screening pre-check — approach, transitional, TERPS and OEI surfaces are not computed (flagged
> where they may bind); §77.9(e) not evaluated; the ground is a shipped VNY 3DEP grid, elsewhere one asked USGS call;
> the county rung covers LA, San Diego and Monterey geometry only; distances straight-line; the map needs the
> MapLibre CDN build; LA County / Caltrans services are intermittent (a failure now reads *not determined*).
>
> **Unverified / watch:** the PDF is checked through its text layer and by eye on `shots/demo-3-sheet.pdf`, never
> rendered by a PDF engine here; FAA 7400.2 text on the §77.9(b) start elevation not found (rule 4 is a stated
> screening convention); the OE/AAA portal has no deep link.
>
> **Demo-path screenshots** (looked at): `app/shots/1-first-paint-vny.png`, `3-demo-pad-45ft.png` (§77.9(b) 776.7
> binding, −34.3 ft, notice required, +1.1 ft upper bound, county inside VNY AIA, 83 neighbours),
> `3b-demo-pad-10ft.png`, `12-export-menu.png` + `demo-3-sheet.pdf/.csv`; gallery `2-basemap-gallery-constraints.png`;
> dark `8-dark-demo-pad.png`; phone `14-phone-ladder.png`; old vs new `15-old-v1-8163.png` / `15b-new-v2-8162.png`.

### 6.2 Build rulings — settled at TR.22 (what the build does, where it differs from the first draft)

| Item | Ruling |
|---|---|
| Joint-use fields on the military register (PMD, RIV) | Screened with the joint-use caveat — joint-use wins (§2.3 rule 1) |
| Approach / TERPS / OEI *may bind* flag | Splay: half the primary width + 0.15 × distance beyond the end, to 50,000 ft — a screening reading (§2.3 rule 10) |
| Runway fill alpha | 160/255 — the one exception to fills ≤ 40/255 (§2.4) |
| §4.2 ARP grid check | Taken at the rounded point (−118.4898, 34.2098), as the suite and `tools/grid.py` |
| DOF ≤ 1 NM of the pad | **83** (browser haversine over the 3-NM read); the server's `distance=1852` gives 84 — OID 59690 at 1.00033 NM |
| Airspace / UAS in the 3-NM box | 9 / 208 in the app's ARP ± 3 NM box (10 / 239 was the wider Step-2 probe box) |
| *§77.9(b) also applies* | Measured pin → the other airport's reference point (§2.3 rule 4) |
| Pin outside the grid, before the ground is known | No rungs (no approximate rail) (§2.7) |
| PDF rail | Text lines, not a snapshot (§5.7) |
| OE/AAA link | The portal root + the study number (§2.8) |
| Upper-bound line | +1.1 ft (812.06 − 811.01 = 1.05) (§1.5, §2 demo story) |
| Margin sign | Probe / CSV: ceiling − top (−34.28 = above); words: *"34.3 ft above"* — both kept, the CSV column is `margin_ft` |
| Loaded sites | Listed on the bench and in Sites ▾, not drawn on the map (§6 old vs new) |
| v1 feed-status bar, height slider | Dropped with reasons (§6 old vs new, `OLD-VS-NEW.md`) |
| Site-removal button | **✕ remove site** (not *clear*) |
| County layers not loaded | *Not determined*, never *outside* |

## 7. Harvest — gaps into `strata/docs/troubleshooting.md`

Carried to the sector's harvest file (merged later): T10 (start elevation of the §77.9(b) surface), T4/T5
(3DEP units and missing datum), T6 (NASR endpoint without CORS, intermittent), T7 (San Diego join), T15
(Caltrans point-query latency), and *"the 3DEP ImageServer exportImage gives a whole airport's ground in one
6.5 MB call — prefer it to per-click point calls"*. Library gap noted, not fixed: no shipped vertical-axis
widget (the ladder stays app-local).

## 8. Sources

- 14 CFR Part 77 — eCFR current text (§77.3, §77.7, §77.9, §77.17, §77.19), read 2026-11-16.
- FAA OE/AAA public site (`oeaaa.faa.gov`) — banner read 2026-11-16; Form 7460-1.
- FAA Aeronautical Information Services layers D1–D3, D12–D14; FAA APRA NASR endpoint D5.
- USGS 3DEP (EPQS and the 3DEPElevation ImageServer) D4.
- Los Angeles County Department of Regional Planning open data D6; Los Angeles County Airport Land Use
  Plan (1991, rev. 2004); California Public Utilities Code §21670 ff.
- San Diego County Regional Airport Authority ALUCP service D7; Monterey County D8.
- Caltrans Division of Aeronautics services D9–D11.
- U.S. Census Bureau ACS 2024 5-year summary file (B11001) and TIGERweb ACS2024 D15.
- After the sector's harvest is merged, these sources are listed in `.private/data_sources/data_sources_ca.md`
  (aviation and county ALUC sections) and `data_sources_national.md` (FAA, USGS, Census).
