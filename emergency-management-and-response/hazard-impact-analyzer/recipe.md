# Recipe — Impact Zone (Hazard & Impact Zone Analyzer · ICS 209 "Threatened", California)

**Template: `select-export`** — Select & Export. A drafting table for the county emergency-management
office during an event: **set a zone** — draw it, buffer it, import it, or adopt a live fire perimeter, a
National Weather Service warning polygon or a published evacuation zone — and everything inside it is
counted at once: **structures in the ICS 209 Block 30 classes**, **people as an estimate with its method on
its face**, and **named lifeline assets** (open acute-care hospitals, CAL FIRE facilities, public schools,
your own imported sites). Every zone edit adds a line to a **change log** — what came in, what went out,
when — and the reading leaves as an **event impact summary** (PDF), an **exposed-assets CSV** and the
**zone as GeoJSON**. Built on the house vanilla pattern (`strata/docs/guide/building-apps.md` §1).

> **Scope (honest).** The count is the shape of Block 30 column **B — "# Threatened"** for a zone the
> operator stands behind: never *Damaged* or *Destroyed*, never the 209 of record. Structures are counted
> from **individual FEMA USA Structures footprints**, whose imagery pre-dates recent fires, and every count
> prints that imagery range. **People are estimated** from FEMA National Risk Index tract populations,
> areal-weighted, uniform density assumed, two significant digits — never a census count. No dollars, no
> damage functions, no casualties (that is Hazus), no drive-time and no evacuation routing (distance is
> straight-line and says so). Flood context is the **Cal OES extract of FEMA flood zones** (2022-08),
> because FEMA's own flood service refuses connections; it is labelled a substitute. Nothing is generated:
> every point on the map is a published record or the operator's own import. The zone and the imports
> live in this browser until exported.

---

## 1. Study — what is inside an event's zone, who already counts it, and what the count is for (research 2026-10-21)

**The one business question.**

> *For this zone — drawn, buffered, imported or a live footprint — how many people, buildings and
> lifeline assets are inside it, and which ones?*

**The decision it drives.** **Who to warn and what to protect, and how big the response must be**, for
this event, this operational period. The answer is a count with its method and its age, plus a list of
named assets. Someone else acts on it: the evacuation order comes from the county, the warning from its
originator, and the threat figures in the incident's status summary are the Planning Section's to report.
The app never issues any of them.

**The standard that governs it, read from the documents (2026-10-21).** The published standard is *Hazus
exposure*. Read literally, Hazus is a loss estimator. The document that actually asks an EOC for "what is
inside the zone" during an event is the **ICS 209**. All of the following were read this session (PDFs
extracted to text and quoted, except where noted).

- **ICS Form 209, Incident Status Summary (v3)** (FEMA, part of the NIMS ICS Forms Booklet, FEMA 502-2;
  no newer FEMA revision was found), plus the NIFC wildland variant (2015):
  - **Block 30, "Damage Assessment Information"**, has the columns "A. Structural Summary | B. # Threatened
    (72 hrs) | C. # Damaged | D. # Destroyed". Its rows are "Single Residences", "Nonresidential Commercial
    Property", "Other Minor Structures" and "Other". The NIFC form adds "Multiple Residences" and "Mixed
    Commercial / Residential", and reads "# Threatened (up to 72 hrs)".
  - **Threatened is defined** (instructions, Block 30B): "Enter the number of structures potentially
    threatened by the incident within the next 72 hours, based on currently available information." The
    same page adds: "Note in table or in text block if numbers entered are estimates or are confirmed."
  - **Critical infrastructure** (Block 30): "Include any critical infrastructure or key resources
    damaged/destroyed/impacted by the incident, the kind of infrastructure, and the extent of damage
    and/or impact and any known cascading impacts."
  - **People** (Block 31, Public Status Summary): "H. Evacuated (note if estimated)" and "I. Sheltering in
    Place (note if estimated)". The 31H instruction: "These are likely to be best estimates, but indicate
    if they are estimated."
  - **Block 38** asks the team to summarise "primary incident threats to life, property, communities and
    community stability, residences, health care facilities, other critical infrastructure and key
    resources".
- **FEMA Hazus** (the fema.gov Hazus page, last updated 14 September 2026: "Hazus 7.2 is available",
  "built on Esri's ArcGIS Pro desktop software"). From the **Hazus Inventory Technical Manual, Hazus 6.0,
  November 2022** (the newest inventory manual found):
  - "An important requirement for estimating losses is the identification and valuation of the building
    stock, systems, and population exposed to a hazard, i.e., an inventory" (p. 2-2).
  - "Most of the commercial, industrial, and residential buildings in a region are not considered
    individually … Buildings within Census subdivisions (either Census tract or block, depending on the
    hazard) are aggregated", drawing on "NSI data, USA Structures and other best-available public
    sources" (p. 2-3). By contrast, for essential facilities "damage and loss-of-function are evaluated on
    a building-by-building basis".
  - Hazus "can estimate building damage, economic losses, displaced households, casualties, debris
    generation and more" (fema.gov).
- **44 CFR 201.6(c)(2)(ii)** (read on Cornell LII, because eCFR returned a bot wall; re-check against eCFR
  before publishing): the plan should describe vulnerability in terms of "(A) The types and numbers of
  existing and future buildings, infrastructure, and critical facilities located in the identified hazard
  areas" and "(B) An estimate of the potential dollar losses to vulnerable structures". **This is the
  same count, made for a plan's standing hazard areas.** It belongs to the plan atlas (§1.1).
- **USGS PAGER** (background and onePAGER guide pages): "The number of people exposed to various levels of
  shaking is … calculated by combining the maps of predicted ground shaking with Oak Ridge National
  Laboratory's Landscan global population database." Its table is titled "Estimated Population Exposed to
  Earthquake Shaking". **This is the published convention for "people exposed": a banded estimate, said
  to be one, and kept apart from loss.**
- **The FEMA Community Lifelines** (fema.gov, last updated 8 March 2024): Safety and Security · Food,
  Hydration, Shelter · Health and Medical · Energy · Communications · Transportation · Hazardous Materials
  · Water Systems. They are used here only as the **grouping for named assets**, never as a status.
- **The exposure sources themselves:**
  - **FEMA USA Structures** (data.gov): "the nation's first comprehensive inventory of all structures
    larger than 450 square feet … for use in … Emergency Preparedness and Response". Each footprint
    carries an occupancy class (`OCC_CLS`, "as defined by … FEMA Data Standard; July 31, 2018") and a
    `POP_MEDIAN` building-population field. The hosted item says "checked annually", and California is
    not in its list of states updated in the current cycle.
  - **FEMA National Risk Index**, v1.20.0 (December 2025 documentation): "Exposure is the representative
    value of buildings, population, or agriculture potentially exposed to a natural hazard occurrence",
    reported "for each county and Census tract". **It is a per-tract input to expected annual loss, not a
    count for a drawn zone.** The NRI exposure pages and technical documentation would not open; nothing
    else from them is cited.
  - **CDC/ATSDR SVI 2022** (documentation, October 2024): "RPL_THEMES … Overall percentile ranking".
    2022 is still the latest release.
- **A private-sector rule with the same shape:** EPA's **40 CFR 68.30** (Cornell LII; summarised by the
  fetch tool, not read in full). A Risk Management Program facility must estimate the "population within a
  circle with its center at the point of the release", note institutions such as "schools, hospitals, and
  prisons", may use "the most recent Census data", and reports to "two significant digits".

**Not read, and so not cited:** the NRI technical documentation (fema.gov would not serve it), any Hazus
7.x inventory manual, the USA Structures hub page, and whether USA Structures was ever on HIFLD Open.

**What the standard does to this product.**

1. **The count is a "Threatened", never a "Damaged" or "Destroyed".** Block 30 keeps those columns
   separate, and C and D need field inspection (the damage viewer's ground). The app fills the shape of
   column B only, and only for the zone the operator stands behind.
2. **Structures are counted in the 209's own classes.** Footprint occupancy is mapped to Single
   Residences · Multiple Residences · Nonresidential Commercial · Other. The crosswalk is the app's own
   and says so. "Unclassified" footprints stay a visible row; they are never spread across the other
   classes.
3. **Every people figure says "estimated"**, as Blocks 30 and 31 ask and as PAGER does, together with its
   method (which tracts, what share of each is inside the zone, the assumption of uniform density) and
   its vintage. It is never presented as a census count.
4. **Not Hazus.** No damage functions, no dollars, no casualties, no displaced households. Hazus
   aggregates the building stock by block or tract; this app counts **individual footprints and named
   assets** inside an arbitrary polygon. That is the part Hazus deliberately does not do.
5. **The zone is an event's zone**: drawn, buffered, imported or adopted from a live footprint, with a
   time. A standing hazard layer (the 100-year floodplain, a tsunami hazard area, a fault zone) is
   context to draw against, not a plan-wide hazard area to tabulate by jurisdiction. That would be
   201.6(c)(2)(ii)(A), the atlas's evidence.

**The market, read from the products' own pages (2026-10-21; "not stated" means the pages read do not
say).** A research agent opened each page this session and quoted it; the claims below rest on those
quotes only. The test has five parts: **(a)** any drawn or imported zone · **(b)** a live footprint adopted
as the zone · **(c)** people, structures and named facilities in one summary, listed · **(d)** a stated
population method, labelled as an estimate · **(e)** price, access and where the data goes.

- **FEMA RAPT** (fema.gov RAPT page, last updated 18 August 2026; *RAPT User Guide 2025*, read through
  a mirror because the fema.gov PDF redirected):
  - **The free tool the buyer already opens, and the closest match.** It is "a free, publicly available
    geographic information systems (GIS) analysis tool".
  - (a) yes. Incident Analysis lets you "create a shape (single point, linear, and polygonal) and a buffer
    zone around that shape … identify and visualize infrastructure datapoints within this incident area …
    export a report", and "Users can use shapefiles to set the incident area".
  - (b) partly: current weather watches and warnings can be the incident area. A fire perimeter as the
    zone is not stated.
  - (c) **split**. Facilities come out "one infrastructure layer at a time". Population is a separate
    "Population Counter" that selects "all whole or partial census tracts". **No structure count.**
  - (d) "estimated", from whole or partial tracts. How a partial tract is weighted is not stated. The
    guide warns the counter's results "are updated when other RAPT users run the tool" and tells users to
    screenshot them.
  - (e) free; ArcGIS-hosted.
- **Esri — Emergency Management Operations** (doc.arcgis.com, the solution's use and introduction
  pages; the GeoEnrichment data-apportionment and credits pages):
  - (a) yes: "draw the impacted area on the map". Buffer and import not stated.
  - (b) not stated.
  - (c) yes, as an infographic: "The Critical Infrastructure, Shelters, Road Closures and USA Structures
    features within the impacted area will be summarized." Listing assets by name is not stated.
  - (d) population is a sum of census-block points inside the polygon ("the sum of the population
    attribute for the points inside the enrichment polygon"). No estimate label is stated.
  - (e) it needs "the privilege to conduct GeoEnrichment and Network Analysis". GeoEnrichment costs "1
    credit per 100 attributes"; infographics cost "10 credits per 1,000 views" and "10 credits per
    export". Esri cloud. **It is the stack the buyer may already own, and this app runs beside it.**
  - Esri's **Flood Impact Analysis** needs "ArcGIS Pro 3.5 or later" and a "Professional Plus" user: a
    desktop analyst workflow, not an event-time screen.
- **FEMA Hazus 7.2** (fema.gov): loss estimation on ArcGIS Pro desktop. It answers a different
  question: damage, dollars, casualties.
- **USGS PAGER and ShakeCast** (usgs.gov PAGER pages; the ShakeCast package page, MIT licence, last
  release March 2022):
  - The zone is always the ShakeMap, earthquake only.
  - PAGER bands population by intensity. ShakeCast monitors "facility … earthquake impacts" for your own
    inventory.
- **Pacific Disaster Center DisasterAWARE** (its geospatial-layers and asset-protection pages):
  - "Exposure Analysis: Visualize populations, infrastructure, and critical services that may be impacted
    by evolving events".
  - **The zone is PDC's own hazard model.** A user-drawn zone is not stated. Paid tiers "starting at
    $299/month for developers".
- **Kontur Disaster Ninja** (kontur.io):
  - (a) yes: "load your geometries to retrieve insights" for "any area of interest", "available with most
    functionality for free". Population from Kontur's own grid.
  - **No named lifeline facilities** on the pages read. It is built for humanitarian mapping triage.
- **InaSAFE** (its GitHub repository, active to 20 October 2026): "QGIS plugin for estimating impact from
  natural disasters". Open source, desktop, analyst-run.
- **Live-footprint and alerting products, whose zone is their own:**
  - **Technosylva Wildfire Analyst** (Esri partner listing): "evacuation and impact analysis during an
    incident" on a modelled fire. Counts not stated.
  - **Watch Duty**: perimeters and warnings. Counts not stated.
  - **Perimeter**: "Create your zones … tag critical infrastructure". Pre-authored zones; counts not
    stated.
  - **Genasys Protect** (a county page; the vendor pages would not open): pre-built evacuation zones, and
    it "isn't an alert and warning system".
  - **Everbridge Visual Command Center**: "correlates those risk events to your assets". **Samdesk**:
    "Automatically maps incidents to specific asset locations". Both cover **your own assets only**, with
    no public population or lifelines.
- **Portfolio risk scorers, a different question.** **Jupiter Intelligence** ("Asset-level, multi-peril
  projections", for "financial institutions") and **One Concern** ("Bridging Climate Risk to Financial
  Risk") score long-horizon risk, not an event's zone.

**Not page-verified, so not cited:** Intterra (DNS failure), Genasys' own product pages and brochure (the
"20,200 people in 11,807 structures" testimonial appeared in a search snippet only), PDC's exposure
methodology and its population model, the HDX page for Kontur's population dataset, the USGS ShakeCast
page, and Esri's Target Hazard Analysis page (seen in a search result only; it scores buildings for fire
pre-planning, a different question).

**What the field shows (only what was read):**
- **Nobody combines all three of an arbitrary zone, a live footprint as the zone, and people, structures
  and named facilities in one summary.** RAPT has the zone but splits people from facilities, takes one
  layer at a time and counts no buildings. Esri has the one summary but needs a licensed org and
  per-run credits, and states no estimate label.
- **Only RAPT says "estimated"**, and only it and Esri state any population method. No page read
  describes how a partial polygon is weighted.
- **The live-footprint products fix the zone to their own model**, and the corporate ones count only
  the customer's own assets.
- **In California, no public source publishes a threatened-structures count per incident today.** Cal
  OES's public tracked-fires layer carries `ThreatenedStructures` / `DamagedStructures` /
  `DestroyedStructures` fields, but it has been **empty since 2024-04-09** (Step 2 probe). The 209 asks
  for the number; nobody publishes it.

**The new number — what this app says that the benchmarks cannot.** **For any event zone: a Block 30
"Threatened" table, plus named lifeline assets, each count carrying its method, its source vintage and how
it changed since the last zone edit.** Concretely:

1. **Structures inside, by the 209's classes.** Counted from individual footprints, not from aggregated
   stock. Each count prints the **imagery date** of the footprints it rests on. Step 2 found every USA
   Structures footprint in Paradise imaged on or before 2018-09-10, two months before the Camp Fire, so a
   count inside a past burn scar overcounts, and the table says so.
2. **People inside: an estimate, with its method on its face.** The share of each National Risk Index
   tract's population (v1.20.0) inside the zone, assuming uniform density inside each tract, rounded to
   two significant digits (the convention 40 CFR 68.30 uses for the same act). It is labelled
   *"estimated, not a census count"*, with how many tracts it touched and how many lie only partly
   inside. Where the zone is banded (buffer rings), it is reported per band, the way PAGER reports per
   intensity.
3. **Named lifeline assets inside, listed**: open acute-care hospitals, fire facilities, schools and the
   customer's own imported assets, grouped under the eight lifelines. Each row says which layer it came
   from and that layer's age. "Not covered by an open source here" is a row, not a silence.
4. **The ledger as the zone changes.** Every buffer step, redraw or newer perimeter adds a line: what
   came in, what went out, and when. That is what "within the next 72 hours, based on currently available
   information" needs as the zone moves.

Illustrative shape (the figures are placeholders, not a measurement): *"Zone: FIRIS perimeter 'X', 14:05 + 1 km buffer (local, drawn 14:20). Structures threatened
(est.): 2,310 single residences · 140 multiple · 96 nonresidential commercial · 410 other · 880
unclassified — USA Structures, imagery 2014–2018. People (est.): 6,800 — 4 NRI tracts, 3 partial, uniform
density assumed. Inside: 1 open acute-care hospital (HCAI, 2026-10-14) · 2 CAL FIRE stations · schools:
not probed. +1 km step: +410 structures, +1 hospital. Not a 209 of record; local — not shared."* RAPT gives
facilities one layer at a time and a tract population. Esri gives an infographic for credits. **None gives
the 209's threatened-structures shape for an arbitrary zone, with the estimate, the vintage and the change
printed beside each number.**

**Honest scope (never the system of record).**
- **Beside command, not in it.** It is not the ICS 209 of record, the Planning Section's status
  summary, an evacuation order, a warning, a damage assessment or a Hazus run. A notice bar on the face
  of the app says the threat figures of record are the ones the incident's Planning Section reports in
  its 209, and every export repeats it.
- **The question survives the write rule.** The answer is computed entirely from published layers. The
  operator's own inputs — **the zone** and **any imported assets** — are held in this browser and
  labelled **"local — not shared"**. The exports are an **event impact summary PDF**, an **exposed-assets
  CSV** and the **zone as GeoJSON**, for the customer's own systems to ingest. No write-back is
  documented in §5, because none is needed. No shared write is required, so nothing is reshaped by the
  rule.
- **Nothing is generated.** No responder or structure point is ever invented. Stations come from a
  published facilities layer, structures from a published footprint layer, and population from a
  published tract figure. A lane with no keyless source renders **empty with its citation**.
- **The summary is about this event's zone**: dated, with the zone's source (drawn, buffered, imported,
  or adopted from a named footprint with its record time). It never rolls up by jurisdiction or hazard
  for a plan.
- **Live means polling.** An adopted footprint shows its record time, fetch time and cadence. A failed
  refresh keeps the last good footprint and degrades only the freshness indicator. "No active perimeters
  in California as of 14:05" is a designed state.
- **Distance is straight-line and says so.** No drive-time, no evacuation routing.
- **What Step 2's probe records today** (the lanes this question needs):
  - **Flood.** FEMA's NFHL refused connections at host level (12 of 12 attempts), so flood binds the
    **Cal OES 100- and 500-year extracts** (2022-08), labelled a substitute for the NFHL. The "500-year"
    layer **contains the 100-year zones**, so the 500-only band is `FLD_ZONE='X'`.
  - **Seismic and tsunami.** CGS fault traces are lines, so a "within a fault zone" test needs the
    polygon zones. The CGS tsunami layer holds each county's hazard area *and* its complement, so it
    must be filtered.
  - **Structures.** USA Structures holds 10,931,401 California footprints, keyless, CC BY 4.0. Filter on
    `STATE_FIPS='06'`, because `PROP_ST` holds the full state name. Query only inside the zone's extent,
    since the layer will not draw below 1:80,000. **`POP_MEDIAN` was empty in the probe box**, so
    footprints cannot carry the people figure.
  - **A better population lane, not bound.** The USACE National Structure Inventory 2022 carries
    day/night population per building. The Cal OES copy carries a "for use by Cal OES personnel"
    licence line, so it stays a §2 decision.
  - **Population.** NRI tracts, v1.20.0 (December 2025).
  - **Vulnerability.** SVI 2022, CDC layer `/2`. Suppressed tracts are `-999` and must be excluded, never
    painted as the least vulnerable.
  - **Hospitals.** HCAI's current facility listing. The Cal OES hospitals layer is token-gated.
  - **Stations.** CAL FIRE's facilities public view: 1,617 facilities, 1,566 active.
  - **Not probed in Step 2.** Schools and roads are not probed, so §4 probes them before binding.
  - **Shelters.** The Cal OES shelter layer is a 2019 snapshot with every site closed: empty, with its
    citation.

**Buyer of record.** **The county emergency-management / resilience office**, and within it the person
who must put a defensible "threatened" figure in front of the Planning Section during an event. Between
events, the same office's **mitigation planner** uses it to size a scenario zone. The way in is **beside
RAPT and Esri's Emergency Management Operations, not against them**. RAPT is free and already opened, and
EMO may already be licensed. This app adds the structure count in the 209's shape, the estimate label
and the change log, and its exports drop into what they already use. **The private half, recorded as a
finding, not a ruling:** an industrial or energy operator's own emergency centre needs the same count
around its plant (EPA's 40 CFR 68.30 asks it for exactly that shape in its risk management plan). It
starts from a zone around a release, not from its own site register and continuity plan, so it does not
reach the continuity app's ground. The app would **not** be that operator's RMP offsite-consequence
analysis of record.

**Market.** **California.** The CAL FIRE / NIFC perimeters, the Cal OES flood extracts, the CGS hazard
zones, USA Structures, HCAI and the NRI and SVI tracts make it the place where every count can be traced
to a published, keyless layer and every gap cited. **The market is where the data is verifiable, not
necessarily where the buyer is.** **English only.** The old app shipped English and Arabic with
right-to-left; this research found no second-language need for an internal EOC exposure tool, and any
buyer's need for one is an **out-of-scope finding**, not built. The capability sweep records *"i18n /
bilingual — deliberately not used: English-only product decision."*

**For the rebuild — kept, wrong, changed.**

*What the old app got right, and what is kept:*
- **The zone is the input.** Four ways in: draw · buffer (stepper) · import · tap a live footprint.
- **An exposure ledger whose cards stay hollow until analysed**, so "not yet computed" is visible.
- **The exception banner**: the worst exposure first, one click to isolate it.
- **The exposed-assets table**: row → zoom and flash; CSV export.
- **"Population is an estimate" said on screen.**

The research confirms each as a gap: no product read combines the four zone inputs with listed
facilities, or labels a partial-polygon estimate beyond "estimated".

*What it got wrong (confirmed in its code):*
- **Population was a flat 180 people per km² for the whole state**, multiplied by the zone's area. It
  was labelled an estimate, but it used no tract, no source and no vintage.
- **The "SVI band" was a random number** keyed to the zone's longitude, presented beside real counts.
- **Responders and structures were generated points** scattered around five city centres, "so counts
  look realistic". This is invented geometry.
- **It sold "the 44-CFR-201 impact packet"**, which is the plan atlas's question, and claimed a "solved
  problem".
- **It bound the FEMA NFHL**, which is unreachable, and the keyed Census ACS API.
- It mounted a basemap style from a host the catalog now deny-lists. It also shipped a hand-built legend, a Wall button, an
  all ⟷ inside swipe, a chart rail, and Arabic with right-to-left.

*What changes:*
- **The anchor document is the ICS 209, read literally.** The count is Block 30B "Threatened" in its
  classes, people are "estimated" as Block 31 asks, and named critical infrastructure follows Block 30's
  text.
- **The number becomes the threatened table with method, vintage and change log.**
- **Population comes from NRI tracts**, areal-weighted, labelled, two significant digits.
- **SVI is real** (CDC `/2`, suppression excluded), or absent.
- **Assets come from published layers or the customer's import.** Nothing is generated.
- **Flood comes from the Cal OES extracts**, labelled a substitute for the NFHL.
- **The export is an event impact summary**, not a plan packet.
- **The standard map controls go on the map**, with the full keyless basemap gallery. **draw** is
  opted in because the zone is the input.
- English only.

### 1.1 Sibling collisions (confirmed)

This app is anchored on **an event's zone**: a polygon the operator draws, buffers, imports or adopts
from a live footprint. It ends in **a count of people, structures and named lifeline assets inside that
zone, and an event impact summary**. Every sibling below is anchored on something else. Where a device
belongs to a sibling, it is barred here.

**The operating picture** is anchored on **one incident**. It owns:
- the incident rail and the spotlight on the selected incident
- the picture that assembles around an incident, with an age per role
- the verified-update feed
- operational-period replay
- the SITREP
- the catalog drawer

The analyzer may adopt that incident's perimeter as a zone, but it has no incident rail and no verified
feed. Its export is not a SITREP, and it opens no layer catalog.

**The watch wall** runs **unattended through a shift**. It owns:
- the rotating stage
- the escalation interrupt with its Hold
- the per-feed freshness dots
- the shift brief
- the wall mode

The analyzer is operated by a person, does not rotate, and has no wall mode.

**The lifeline board** owns **the colour of each of the eight lifelines**: suggested from feeds,
confirmed by a person, with the cascade lens and the lifeline briefing. The analyzer groups named assets
under the lifelines but **never colours a lifeline and shows no status chips**. An asset inside the zone
is exposure, not impact. The board's old sketch-a-hazard what-if moved here; nothing of the board's
moved the other way.

**The unit tracker** owns unit positions, availability, fix age and the nearest available unit. Fire
facilities appear here only as fixed published sites inside the zone: never a unit, never availability,
never "nearest".

**The data exchange** owns sharing agreements, the grant matrix and data requests. The analyzer reads
published layers and requests nothing.

**The public crisis map** is the public surface: official sources only, built for a phone. The analyzer
is internal and has no public view. Its counts are never published to the public from here.

**The evacuation lookup** owns the address-to-zone card, the zone's order status from the issuing
agency, and the nearest open shelters. The analyzer has **no address search** and shows **no order
status**. A published evacuation zone may be adopted as geometry to count what is inside it, but never as
an instruction to leave.

**The CAP console** owns the alert lifecycle and the CAP 1.2 draft. The analyzer composes and sends no
message. A warning polygon may be adopted as a zone; the warning itself is not shown as the analyzer's.

**The damage viewer** owns counts **by damage class** after the event, and the inspection photos. That
bars Block 30's *Damaged* and *Destroyed* columns here. The analyzer counts **threatened only**.

**The after-action story** owns the narrative of a closed incident and warning lead time. The analyzer's
change log covers the current event only, with no replay.

**The mitigation planner** owns the project portfolio under a funding line and the benefit-cost ratios.
The analyzer shows **no dollars, no projects and no "mitigated" map**.

**The plan atlas** owns **the 44 CFR 201.6 evidence per hazard and participating jurisdiction**, and its
requirement cards. That bars a plan packet, any rollup by jurisdiction or hazard for a plan, and any
"evidence present / missing" state. The analyzer's summary is dated to one event's zone.

**The defensible-space programme** owns the standing FHSZ ground before the season, and the stat strip
that recomputes when someone pans. The analyzer's counts **never follow the map's extent**; they change
only when the zone changes.

**The site-risk app** owns **a customer's own site register**, straight-line distance from live hazards
to those sites, the site's continuity plan card, and the invoke / pre-stage / watch marks. The
analyzer's imported assets are counted as one more layer inside the zone. It has **no register view, no
distance-ranked site list, no plan card and no invoke marks**.

**The mutual-aid board** and **the NG9-1-1 portal** share nothing with the analyzer: no requests, no
typing, no data-model checks.

**Barred by the allocation rather than by a sibling:** a rail of brushable charts (the chart-board shape,
released), and the all ⟷ inside swipe.

## 2. UI design spec

**Template: `select-export`** — Select & Export (lineage: Instant Apps *Public Notification*). The library
silhouette is *sketch or buffer → select what falls inside → an accumulating tray → summarise → export*,
and that is this app's loop with one change of meaning: **the tray accumulates zone edits, not
selections.** Each change of the zone appends a line to the change log; the ledger always reads the zone
as it stands now. Everything the template needs is written out below, so a builder never needs to look
anything up. **Build path: the house vanilla pattern** (`strata/docs/guide/building-apps.md` §1). The
`AppLayout` in §2.3 is the record of the design for the React path; §5 builds the same design as a
no-build app.

### 2.0 The boundaries this design is built inside — rules, not prose

These hold on every screen and in every export. A builder who finds one of them inconvenient has found a
defect in the build, not in the rule.

1. **Beside command, never the system of record.** The app reads published layers and writes to none of
   them. Nothing it does changes a source another user reads. The operator's own inputs — **the zone** (its
   geometry, its source, its buffer) and **any imported assets** — are **held in this browser**, labelled
   **"LOCAL — NOT SHARED"** wherever they are shown and in every export, and leave only as the three exports
   this recipe names: the **event impact summary (PDF, browser print)**, the **exposed-assets CSV** and the
   **zone GeoJSON**, for the customer's own systems to ingest. **No write-back is documented** — none is
   needed, and none is ruled in for this app.
2. **Never an authoritative channel.** It is not the ICS 209 of record, not the Planning Section's status
   summary, not an evacuation order, not a warning (IPAWS / WEA / EAS and the National Weather Service are
   the originators), not a damage assessment, not a Hazus loss estimate, not dispatch and not a
   resource-ordering system. The notice bar says so on the face of the app — *the threatened-structure and
   people figures of record are the ones the incident's Planning Section reports in its ICS 209* — and every
   export repeats it word for word. An adopted warning or evacuation zone is **geometry to count inside**,
   never an instruction: its status words are shown as the issuer published them, with the issuer and age,
   and never restyled as the app's own.
3. **Nothing seeded, nothing generated.** No responder, structure or population point is ever invented.
   Facilities come from published facility layers, structures from a published footprint layer, people from
   a published tract figure. A lane with no keyless source renders **empty with its citation** (schools if
   the chosen layer fails; shelters always, §3.2). The customer's own assets are an **import**, never a
   seed. Should any future build seed anything, it must meet all four conditions — seeded · derived from
   published records or aggregates, never invented geometry · filtered so it cannot attach to the wrong
   feature · labelled generated on screen and in exports — and never enter a measured figure. This recipe
   seeds nothing.
4. **Every people figure says "estimated", with its method.** *"People (estimated) 5,200 — 10 NRI tracts,
   9 only partly inside; uniform density inside each tract assumed; FEMA NRI December 2025 (1.20.0)."*
   Rounded to **two significant digits**, never to zero (*"fewer than 10"*). Per band when the zone is
   buffered (core · ring), the way PAGER reports per intensity. Never summed with a different baseline.
5. **Structures are counted, never listed, and their vintage is printed.** Counts in the 209's classes,
   with *Unclassified* a visible row (never spread across the others), the **imagery date range** of the
   footprints counted, and the burn-scar caveat when a historic fire newer than that imagery crossed the
   zone (§2.1).
6. **The counts follow the zone, never the map.** Panning, zooming or switching context layers changes
   nothing in the ledger. Only a zone edit recomputes, and every recompute is a change-log line.
7. **Every live number shows its age.** Each adoptable feed carries **time of record**, **time of fetch**
   and its **polling cadence** on the feed bar, and an adopted zone carries its record time for ever:
   *"FIRIS perimeter COOLEY · mapped 2026-10-19 13:26 PDT · fetched 14:05 · polled every 10 min"*. A failed
   refresh **keeps the last good** footprints and degrades only the freshness dot. A **newer version of the
   adopted footprint is offered, never applied** — *"A newer COOLEY perimeter (15:20) is published — adopt
   it?"* — because the zone is the operator's to change.
8. **Empty and "no feed here" are designed screens, and they are different screens.** *Empty* means the
   feed answered and has nothing (*"No active perimeters in California as of 14:05 (fetched 14:05; polled
   every 10 min)"*). *No feed here* means no keyless source covers the lane, with its citation (*"Shelters —
   no live keyless California shelter feed publishes capacity; not counted"*). An empty zone is a third
   designed screen: *"Nothing from the bound layers is inside this zone."* None is ever drawn as zero people.
9. **Distance is straight-line and says so.** The buffer is a straight-line buffer (*"+ 1 km,
   straight-line"*), on screen and in every export. No drive-time, no routing, no "nearest", no ETA.
10. **Never silently truncated.** Every list says *n of N*; footprints drawn on the map say *"drawn 10,000 of
    23,410 — capped, not complete; the count is complete"*; a capped import says how many rows it dropped
    and why.
11. **Keyless only.** FEMA's own flood service (host-level reset), Cal OES Hospitals and Cal OES Structures
    (token-gated) and the restricted national structure inventory copy are **named as such and not
    substituted silently** — the flood substitute is labelled a substitute (§3.2). The conversational Ask
    layer is off; nothing here depends on it.
12. **English only.** No `lang-switch`, no second locale, no RTL, no bilingual aliases or popup labels.
13. **California** is the market because every count can be traced to a published, keyless California or
    national layer and every gap can be cited — not because the buyer is there.
14. **The standard map controls on the one map** — §2.5 is the binding block.

**Sibling devices this app must avoid** (the reasons are in §1.1; restated here as build rules). **No
incident rail**, no spotlight that assembles a picture around an incident, no verified-update feed, no
SITREP, no operational-period replay and no layer-catalog drawer — an incident's perimeter may be
*adopted as a zone*, nothing more. **No rotation, escalation interrupt, Hold, wall or kiosk mode, shift
brief.** **No lifeline colours and no status chips** — assets are *grouped* under the eight lifelines as
exposure, never coloured as impact. No unit positions, availability, fix age or "nearest available"; a fire
facility is a fixed published site inside the zone. No sharing agreements, grant matrix or data requests.
**No public view** — the analyzer is internal and its counts are never published from here. **No address
search** and **no evacuation-order status of its own**. No alert compose. **No Damaged or Destroyed
columns** and no inspection photos. No narrative of a closed incident and no replay — the change log covers
the current zone's edits only. **No dollars, no projects, no benefit-cost ratios, no "mitigated" map.** **No
plan packet**, no rollup by jurisdiction or hazard for a plan, no "evidence present / missing" state. **No
stat strip that recomputes on pan.** **No site register, no distance-ranked site list, no continuity-plan
card, no invoke / pre-stage / watch marks** — imported assets are one more layer counted inside the zone.
**No rail of brushable charts** and **no all ⟷ inside swipe**.

### 2.1 The signature loop — the thing that *is* the app

> **Set a zone. Everything inside it is counted at once — people (estimated, with the method), structures
> in the ICS 209 classes (with their imagery date), and the named lifeline assets — and the change log
> records what the edit brought in and took out. Export the impact summary.**

The four ways to set a zone, all in the **zone card** (top-left over the map):

| Way in | Gesture | Provenance recorded on the zone |
|---|---|---|
| **Draw** | *✎ Draw* opens the map-controls **draw** tool in polygon mode; finishing the polygon (double-click or `Enter`) and closing the tool adopts it | *"drawn by operator · 14:20 PDT"* |
| **Buffer** | the stepper *‹ 0 · 0.5 · 1 · 2 · 5 km ›* (`[` / `]`) grows the current zone by a straight-line distance; 0 removes the ring | *"+ 1 km, straight-line"*; the core and the ring are counted separately |
| **Import** | *⬆ Import zone* takes a GeoJSON Polygon / MultiPolygon (the first polygon feature; others counted and reported) | *"imported from cooley-ops.geojson · 14:22"* |
| **Adopt a live footprint** | click a fire perimeter, a warning polygon or an evacuation zone on the map → its popup's **Adopt as zone** | *"FIRIS perimeter COOLEY · mapped 13:26 PDT · source CAL FIRE INTEL FLIGHT DATA · fetched 14:05"* · *"NWS Red Flag Warning · issued … · expires …"* · *"Evacuation zone US-CA-XTU-PVL-E038 · Evacuation Order (as published by County of Tulare via Zonehaven) · last updated 2026-09-29 — 22 days old"* |

**The reading — five parts, printed in the ledger and in every export.**

| Part | What it says | Example (reference zone of §4.6) |
|---|---|---|
| **Zone** | source, record time, area, buffer, local label | *"Drawn zone · drawn by operator 14:14 UTC · core 66.6 km² + 1 km straight-line ring 35.8 km² = 102.4 km² (25,307 ac) · LOCAL — NOT SHARED"* |
| **People (estimated)** | NRI tract population × share of each tract inside the zone; uniform density assumed; 2 significant digits; tracts touched, partly inside; per band when buffered | *"People (estimated) 5,200 — core 4,000 · ring 1,100 · 10 NRI tracts, 9 only partly inside · uniform density inside each tract assumed · FEMA NRI December 2025 (1.20.0)"* |
| **Structures threatened** (Block 30, column B shape) | footprints inside by the 209 class crosswalk (below); *Unclassified* kept; imagery range; burn-scar caveat | *"10,233 footprints: Single Residences 3,913 · Multiple Residences 318 · Residences, type not published 2,493 · Nonresidential Commercial 315 · Other 126 · Unclassified 3,068 · imagery 2014-07-25 → 2018-09-10 · ⚠ 9,074 of the core's 9,075 footprints were imaged before the CAMP fire (alarm 2018-11-08) crossed this zone"* |
| **Lifeline assets inside** | named hospitals, CAL FIRE facilities and imported assets grouped under the eight FEMA lifelines, state-highway route-km under Transportation, and public schools as their own group (places with children — not a lifeline component); each with its source and age; a lifeline with no bound layer says so | *"Safety and Security ▲ 3 — Paradise Fire Department Station 81, Paradise Fire Department Station 82, Paradise FS (CAL FIRE, layer of 2026-08-05) · Health and Medical ✚ 0 open acute-care hospitals (HCAI, 2026-10-14) · Transportation — Route 191, 3.7 route-km · Schools ■ 8, one primarily virtual (CDE 2025-26; not a lifeline component) · five lifelines: no open layer bound"* |
| **Vulnerability context** | SVI 2022 of the touched tracts: the estimate living in tracts with overall percentile ≥ 0.75; suppressed tracts counted, never painted least-vulnerable | *"Core: about 1,600 of the estimated 4,000 people live in 3 tracts with SVI ≥ 0.75 (0.78–0.84); 0 tracts suppressed"* |

**The ICS 209 class crosswalk** (this app's own, printed in the summary as *"crosswalk: this app's, from
FEMA USA Structures occupancy"*). USA Structures carries `OCC_CLS` (occupancy class) and `PRIM_OCC`
(primary occupancy); §4.6 prints the values found inside the reference zone.

| ICS 209 Block 30 row | USA Structures `OCC_CLS` × `PRIM_OCC` | Note |
|---|---|---|
| **Single Residences** | Residential × Single Family Dwelling · Residential × Manufactured Home | |
| **Multiple Residences** | Residential × Multi - Family Dwelling · Temporary Lodging · Institutional Dormitory · Nursing Home | the NIFC form's row; lodging and care homes hold many people under one roof |
| **Residences, type not published** | Residential × Unclassified | its own row — never split between single and multiple (T11) |
| **Nonresidential Commercial Property** | Commercial × any · Industrial × any | |
| **Other** | Assembly · Education · Government · Agriculture · Utility and Misc (× any) | churches, school buildings, emergency-response buildings, utilities |
| **Other Minor Structures** | — | **not in the inventory**: USA Structures holds only structures larger than 450 sq ft; printed as *"not counted — below the inventory's 450 sq ft floor"* |
| **Unclassified** | Unclassified × Unclassified | kept visible, never spread (§1) |

Every pair seen in the five reference zones and in a whole county is in this table (§4.6); a pair the table
does not map goes to *Unclassified* and is counted as *unmapped* on screen, and the live suite fails on it.

**The change log — the tray.** Every zone edit appends one line, newest first, never edited, never
deleted (cleared only by *Clear log*, which itself writes a line). Each line: time · the edit · the zone's
new provenance · Δ structures by class · Δ people (estimated) · assets **in** and **out** by name. Example
(the +1 km step of §4.6): *"14:15 · + 1 km, straight-line · footprints +1,158 (Single +458 · Multiple +28 · type not published +252 · Nonresidential Commercial +19 · Other +11 · Unclassified +390) · people (est.) +1,100 · assets in: none · out: none · Route 191 +1.0 route-km · LOCAL — NOT SHARED"*; on the TIMBER perimeter the + 5 km step reads *"… assets in: Captain Cooper Elementary (school, 52 pupils)"*. The log is **local — not shared**, survives a reload
(`localStorage`, try/catch), is capped at 200 lines with *"capped at 200 — the oldest N lines were dropped
from this browser"*, and is printed in full in the impact summary.

**The exception banner — the worst exposure first.** Above the ledger, one line, ordered: an **open
acute-care hospital** inside → a **school** inside → a **fire facility** inside → **≥ 25 % of the people
estimate in tracts with SVI ≥ 0.75** → none (*"No hospital, school or fire facility inside this zone"*).
Click it: the table isolates those rows and the map flashes them; click again to release.

**The burn-scar caveat.** When the zone intersects a CAL FIRE historic perimeter (**`ALARM_DATE` later than the newest
`IMAGE_DATE`** of the footprints counted — a test on the year alone misses a fire in the imagery's own year, T27), the structures part reads: *"⚠ N footprints were imaged
before the <FIRE_NAME> fire (alarm <ALARM_DATE>) crossed part of this zone — some may no longer stand. Damaged and
destroyed counts come from field inspection, not from this app."*

**What opens first.** With no deep link the app opens on **California** with the context layers
(flood zones off, live perimeters on) and **the most recently mapped active fire perimeter (newest
`poly_DateCurrent`, T3) already adopted as the zone, + 1 km** — so the first screen shows the whole reading, its method and its age. When no perimeter is
active, it opens with **no zone** and the ledger's cards hollow (*"No zone yet — draw one, import one, or
adopt a live footprint"*), with the empty-feed line from rule 8. A deep link (`?zone=…`) restores a zone.

### 2.2 The inlined layout skeleton — desktop

Light "drafting table": header + notice bar, the map left with the zone card over it, the exposure ledger
right, the exposed-assets table across the bottom, the feed bar under it.

```
┌ HEADER ─────────────────────────────────────────────────────────────────────────────────────────────────┐
│ ◇ Impact Zone · California   Context ( Flood · Seismic · Tsunami · [Fire] · Warnings · Evacuation )      │
│ FEEDS 4 live · 0 stale · 0 failed ▾        [⤓ Impact summary] [⤓ Assets CSV] [⤓ Zone GeoJSON] [◐ theme]  │
├ NOTICE (persistent) ────────────────────────────────────────────────────────────────────────────────────┤
│ Not an ICS 209 of record — the incident's Planning Section reports threatened structures and people in  │
│ its 209. Not a warning, an evacuation order, a damage assessment or a loss estimate. People are          │
│ ESTIMATED. Distances are straight-line. Your zone and imports are LOCAL — NOT SHARED.                    │
├─────────────────────────────────────────────────────────────────┬───────────────────────────────────────┤
│ MAP                                              ┌────────────┐  │ EXPOSURE LEDGER  400 px ⇔ (320–600)   │
│ ┌ ZONE CARD ────────────────────────────┐        │+ − ⌂│▤◫≡⛶│✎│  │ ┌ ⚠ EXCEPTION ──────────────────────┐ │
│ │ ZONE  drawn by operator · 14:14 UTC    │        └────────────┘  │ │ 8 public schools inside the zone  │ │
│ │ core 66.6 km² · LOCAL — NOT SHARED     │                        │ │ (1 primarily virtual) → isolate   │ │
│ │ + 1 km, straight-line · ring 35.8 km²  │                        │ └───────────────────────────────────┘ │
│ │ [✎ Draw] [⬆ Import zone] [⬆ Assets]    │   zone: magenta outline│ ZONE  drawn + 1 km · 102.4 km²        │
│ │ Buffer ‹ 0 · 0.5 · [1] · 2 · 5 km ›    │   ring: hatched band   │ PEOPLE (estimated)        5,200       │
│ │ [Clear zone]                           │                        │   core 4,000 · ring 1,100 · 10 NRI    │
│ └────────────────────────────────────────┘                        │   tracts, 9 partial · uniform density │
│                                                                    │   NRI 12/2025 · core: 1,600 in tracts │
│   live perimeters (orange outline) · warning polygons (dashed)     │   with SVI ≥ 0.75                     │
│   footprints inside (zoom ≥ 13) · ✚ hospitals · ▲ CAL FIRE         │ STRUCTURES THREATENED (209 · 30B)     │
│   facilities · ■ schools · ◆ your assets · flood / fault /         │   Single residences           3,913   │
│   tsunami context (low alpha)                                      │   Multiple residences           318   │
│                                                                    │   Residences, type n/p        2,493   │
│ ┌ LEGEND (G) ─────┐                                               │   Nonresidential commercial     315   │
│ │ filters on click│                              lon/lat/zoom     │   Other                         126   │
│ └─────────────────┘                                               │   Unclassified                3,068   │
│                                                                    │   imagery 2014-07 → 2018-09 ⚠ CAMP   │
│                                                                    │ ASSETS INSIDE (by lifeline)           │
│                                                                    │   Safety ▲ 3 · Health ✚ 0 · Schools ■ 8│
│                                                                    │   Transport: Rte 191 3.7 route-km     │
│                                                                    │   Comms · Energy · … no open layer    │
│                                                                    │ CHANGE LOG (LOCAL — NOT SHARED)  2 ▾  │
│                                                                    │   +1 km: +1,158 footprints, +1,100 …  │
├─────────────────────────────────────────────────────────────────┴───────────────────────────────────────┤
│ EXPOSED ASSETS — 11 of 11 inside · [Schools ×] [Clear all]   Asset · Group · Source · Band · Age        │
│ row click adopts (fly + popup) · click again releases · 220 px ⇕ (120–480)                              │
├─────────────────────────────────────────────────────────────────────────────────────────────────────────┤
│ FEED BAR ● FIRIS newest mapped 10-20 21:56Z · fetched 14:05 · every 10 min ● WFIGS … ● NWS … ● Evac …    │
│ ○ Flood: Cal OES extract 2022-08 (FEMA NFHL refuses connections) ○ Structures: imagery 2014–2018 …      │
└─────────────────────────────────────────────────────────────────────────────────────────────────────────┘
```

The map-controls cluster sits **top-right inside the map**, with the opt-in **draw** button (✎) after the
fixed seven; its drawer and the draw panel open beside it. The **zone card** is a floating card top-left
(it never covers the cluster, the drawer or the attribution). The legend sits bottom-left; the lon/lat/zoom
readout bottom-right. No scale bar (§2.5). The ledger panel is resizable by pointer and keyboard
(320–600 px); the table strip by its top edge (120–480 px).

**Ledger cards are hollow until a zone exists** (dashed outline, 50 % opacity, the word *"not computed — no
zone"*), so "not yet computed" is never read as zero. While a recompute runs, each card shows *"counting…"*
and keeps the previous figure greyed beside it; a card whose source failed shows *"failed — <source> did
not answer at 14:07; last good count 14:05"*, never a stale number as current.

**Phone (`small`).** **The ledger is the page**: the zone line, the exception, people, structures,
assets, the change log, full width. *Set zone* opens the map as a full-screen sheet with the zone card
collapsed to one row (*Draw · Import · Adopt · Buffer*); finishing returns to the ledger. The table becomes
an *Assets n* tab. The notice bar wraps and is never hidden; the header keeps the title and an overflow
menu holding context, the three exports and the theme. The feed bar becomes a *Feeds n live* button.

**Why this silhouette.** Three were considered. *A distribution board* (brushable histograms of exposed
population and sector) is rejected: it makes the charts the protagonist and the zone a side control, and
that rail is barred in this sector. *A two-pane compare* (all assets ⟷ assets inside) is rejected: the
reveal is visceral but it answers "what does the zone remove", not "how many, which, and how sure", and
it is a sibling's silhouette. **Select & Export wins** because the question is literally *"set a zone,
see what is inside, hand the count on"*: the zone card is the select, the ledger is the summary, the change
log is the accumulating tray, and the impact summary is the export — the output document is the product.

### 2.3 The `AppLayout` sketch

Widget ids are the connection endpoints in §2.4. `config: { "$ref": "layers.json" }` is the map spec of
§5.4. Three app-local widgets (§2.9) carry the parts no registry widget can; each has a named fallback that
ships.

```jsonc
{
  "version": "1",
  "theme": { "$ref": "§2.6 ThemeSpec" },
  "pages": [{
    "id": "analyze", "title": "Impact Zone", "type": "fixed",
    "header": { "kind": "column", "gap": 0, "children": [
      { "kind": "row", "mode": "flow", "gap": 12, "children": [
        { "kind": "widget", "widget": { "id": "title", "type": "text",
            "props": { "content": "◇ Impact Zone · California", "as": "h3" } } },
        { "kind": "widget", "widget": { "id": "context", "type": "menu",
            "props": { "items": [
              { "label": "Flood (Cal OES extract of FEMA zones)" }, { "label": "Seismic (AP fault zones · liquefaction)" },
              { "label": "Tsunami (CGS hazard area)" }, { "label": "Fire (live perimeters)" },
              { "label": "Warnings (NWS)" }, { "label": "Evacuation zones (published)" } ] } } },
        { "kind": "widget", "widget": { "id": "feeds", "type": "text",
            "props": { "as": "p", "content": "FEEDS — n live · n stale · n failed (re-rendered by timer → refresh)" } } },
        { "kind": "widget", "widget": { "id": "btn-summary", "type": "button", "props": { "label": "⤓ Impact summary", "variant": "primary" } } },
        { "kind": "widget", "widget": { "id": "btn-csv",     "type": "button", "props": { "label": "⤓ Assets CSV", "variant": "ghost" } } },
        { "kind": "widget", "widget": { "id": "btn-zone",    "type": "button", "props": { "label": "⤓ Zone GeoJSON", "variant": "ghost" } } },
        { "kind": "widget", "widget": { "id": "theme", "type": "theme-switch", "props": { "initial": "light" } } }
      ]},
      { "kind": "widget", "widget": { "id": "notice", "type": "text", "props": { "as": "p", "content":
        "Not an ICS 209 of record — the incident's Planning Section reports threatened structures and people in its 209. Not a warning, an evacuation order, a damage assessment or a loss estimate. People are ESTIMATED. Distances are straight-line. Your zone and imports are LOCAL — NOT SHARED." } } }
    ]},
    "root": { "kind": "column", "gap": 0, "style": { "height": "100%" }, "children": [
      { "kind": "row", "gap": 0, "style": { "flex": 1 },
        "responsive": { "small": { "kind": "column" } },
        "children": [
          { "kind": "section", "mode": "fixed", "style": { "flex": 1, "position": "relative" }, "children": [
            { "kind": "widget", "widget": { "id": "the-map", "type": "map",
                "props": { "config": { "$ref": "layers.json" }, "mapControls": { "$ref": "§2.5" } } } },
            { "kind": "widget", "widget": { "id": "zone", "type": "zone-card",
                "props": { "bufferStepsKm": [0, 0.5, 1, 2, 5], "defaultBufferKm": 1,
                           "adoptFrom": ["firis", "wfigs", "wwa", "evac"], "store": "local",
                           "label": "LOCAL — NOT SHARED", "distanceLabel": "straight-line" } } },
            { "kind": "widget", "widget": { "id": "own-assets", "type": "upload",
                "props": { "title": "Import your assets (CSV or GeoJSON — stays in this browser)", "previewRows": 5 } } },
            { "kind": "widget", "widget": { "id": "legend", "type": "legend",
                "props": { "title": "Inside the zone", "interactive": true } } }
          ]},
          { "kind": "panel", "id": "ledger-panel", "dock": "right", "title": "Exposure",
            "width": 400, "minWidth": 320, "maxWidth": 600, "collapsible": false,
            "responsive": { "small": { "dock": "top", "width": 360 } },
            "children": [
              { "kind": "widget", "widget": { "id": "exception", "type": "button",
                  "props": { "label": "No zone yet", "variant": "ghost" } } },
              { "kind": "widget", "widget": { "id": "ledger", "type": "exposure-ledger",
                  "props": { "people": { "source": "nri", "sigFigs": 2, "assumption": "uniform density inside each tract" },
                             "structures": { "source": "structures", "crosswalk": "ics209-30", "keepUnclassified": true },
                             "assets": ["hospitals", "calfire-fac", "schools", "own-assets"],
                             "svi": { "source": "svi", "highAt": 0.75 }, "hollowUntilZone": true },
                  "dataSource": { "fromWidget": "zone" } } },
              { "kind": "widget", "widget": { "id": "log", "type": "change-log",
                  "props": { "cap": 200, "label": "LOCAL — NOT SHARED" },
                  "dataSource": { "fromWidget": "ledger" } } }
          ]}
        ]},
      { "kind": "panel", "id": "table-panel", "dock": "bottom", "title": "Exposed assets",
        "width": 220, "minWidth": 120, "maxWidth": 480,
        "children": [
          { "kind": "widget", "widget": { "id": "assets", "type": "table",
              "props": { "columns": ["name", "lifeline", "kind", "band", "source", "age"],
                         "fieldAliases": { "name": "Asset", "lifeline": "Lifeline", "kind": "Type", "band": "Inside", "source": "Source", "age": "Source age" },
                         "oidField": "hia_key", "viewportHeight": 180 },
              "dataSource": { "fromWidget": "ledger" } } }
        ]}
    ]},
    "footer": { "kind": "row", "mode": "flow", "children": [
      { "kind": "widget", "widget": { "id": "feedbar", "type": "text", "props": { "as": "p", "content": "— the feed bar: one line per source (time of record · time of fetch · cadence · last error) —" } } }
    ]}
  }],
  "connections": [ "— §2.4 —" ]
}
```

`ledger` binds `fromWidget: "zone"` — the zone card publishes the current zone (geometry, core and ring,
provenance) as an output each time it changes (`recordsChange`), and the ledger recounts. `assets` and `log`
bind `fromWidget: "ledger"` so the table, the log and the ledger can never disagree. `hia_key` is the
app's own row key (`<layerId>:<that layer's OID>`), because the bound layers declare **six different OID
spellings** (T1) and a table needs one. On the bottom-docked `table-panel`, `width` / `minWidth` /
`maxWidth` are the panel's height (the dock axis).

### 2.4 Connections

Floor three; this ships **twenty-five**, of seven trigger kinds. Every widget with an id participates.

| # | from | trigger | to | action | options | What the user sees |
|---|---|---|---|---|---|---|
| 1 | `zone` | `sketchComplete` | `zone` | `selectByGeometry` | `{ "predicate": "intersects" }` | **The loop, way 1**: finish a polygon in the draw tool → it becomes the zone (core) and the current buffer is re-applied. |
| 2 | `zone` | `recordsChange` | `ledger` | `refresh` | `{ "widgetId": "ledger" }` | **Every zone edit recounts** people, structures, assets and SVI, card by card (*"counting…"*). |
| 3 | `zone` | `recordsChange` | `the-map` | `zoomTo` | `{ "layerId": "zone" }` | The map fits the new zone (once per edit; never on a poll). |
| 4 | `zone` | `recordsChange` | — | `setUrlParam` | `{ "param": "zone" }` | `?zone=firis:12345&buf=1` (adopted) or `?zone=g:<encoded>&buf=1` (drawn, when short enough — else *"too large to link — export the zone"*). |
| 5 | `zone` | `buttonClick` | `zone` | `refresh` | `{ "widgetId": "zone" }` | Buffer stepper `‹ 1 km ›` → the ring is rebuilt straight-line → connection 2 fires. |
| 6 | `the-map` | `featureSelect` | `zone` | `selectByGeometry` | `{ "predicate": "adopt" }` | **The loop, way 4**: a perimeter / warning / evacuation-zone popup's *Adopt as zone* → that feature's geometry and record time become the zone. |
| 7 | `ledger` | `recordsChange` | `assets` | `refresh` | `{ "widgetId": "assets" }` | The table re-reads the named assets inside (core and ring), *n of N*. |
| 8 | `ledger` | `recordsChange` | `log` | `refresh` | `{ "widgetId": "log" }` | A change-log line is appended: Δ by class, Δ people (est.), assets in / out by name. |
| 9 | `ledger` | `recordsChange` | `exception` | `refresh` | `{ "widgetId": "exception" }` | The exception banner re-reads: worst exposure first. |
| 10 | `exception` | `buttonClick` | `assets` | `filter` | `{ "where": "<the exception's rows>" }` | Click *8 public schools inside the zone*: the table isolates them (chip *Exception ×*); click again releases. |
| 11 | `exception` | `buttonClick` | `the-map` | `flash` | `{ "layerId": "<the exception's layer>" }` | …and it flashes on the map. |
| 12 | `assets` | `rowSelect` | `the-map` | `zoomTo` | `{ "layerId": "<the row's layer>" }` | Row click **adopts** the asset: the map flies to it and opens its popup (§5.4); a second click **releases** (empty `oids`). |
| 13 | `assets` | `rowSelect` | `the-map` | `flash` | `{ "layerId": "<the row's layer>" }` | It flashes so the eye finds it inside the hatch. |
| 14 | `ledger` | `categorySelect` | `assets` | `filter` | `{ "field": "lifeline" }` | Click *Safety and Security ▲ 3* in the ledger → the table narrows to that lifeline (chip, `×`, *Clear all*). |
| 15 | `ledger` | `categorySelect` | `the-map` | `filter` | `{ "layerId": "<that lifeline's layers>" }` | …and the map shows only that lifeline's asset layers inside the zone (a real filter; denominators kept). |
| 16 | `legend` | `categorySelect` | `the-map` | `filter` | `{ "layerId": "<class's layer>" }` | Click a legend class to hide it, shift-click to isolate, `Esc` clears — **the ledger does not change** (rule 6). |
| 17 | `context` | `buttonClick` | `the-map` | `showHide` | `{ "to": "<context group>", "hidden": false }` | *Flood* turns on the 100-yr zones and the 500-yr-only band; *Seismic* the fault zones and liquefaction; etc. Counts unchanged (rule 6). |
| 18 | `own-assets` | `recordsChange` | `ledger` | `refresh` | `{ "widgetId": "ledger" }` | **Import your assets** (CSV / GeoJSON, parsed in the browser): they join the count as *Your assets ◆ — LOCAL — NOT SHARED*. |
| 19 | `own-assets` | `recordsChange` | — | `message` | `{ "text": "Imported in this browser — local, not shared. Identity columns dropped: <names>.", "level": "info" }` | The upload rules' report: rows, dropped identity columns, rows with no usable coordinate (kept, counted, unmapped). |
| 20 | `log` | `rowSelect` | `the-map` | `flash` | `{ "layerId": "zone-history" }` | Click a change-log line → that edit's previous zone outline flashes over the current one (an outline only; nothing recounts). |
| 21 | `btn-summary` | `buttonClick` | `ledger` | `export` | `{ "format": "pdf" }` | The **event impact summary** (§2.10) opens as a print sheet → *Save as PDF*. |
| 22 | `btn-csv` | `buttonClick` | `assets` | `export` | `{ "format": "csv" }` | The **exposed-assets CSV** (§2.10) downloads, notice in its header rows. |
| 23 | `btn-zone` | `buttonClick` | `zone` | `export` | `{ "format": "geojson" }` | The **zone GeoJSON** (core, ring, provenance, notice) downloads. |
| 24 | `timer` (live) | `timer` | `firis`, `wfigs`, `wwa`, `evac` | `refresh` | `{ "sourceId": "<source>" }` | Live footprints re-poll (§3 cadences); a failed poll keeps last-good and ages the feed dot; a newer version of the **adopted** footprint raises the *"newer perimeter — adopt?"* offer (rule 7) and changes nothing by itself. |
| 25 | `feedbar` | `rowSelect` | `the-map` | `zoomTo` | `{ "layerId": "<the feed's layer>" }` | Click a feed row: the map fits that feed's features (a gated row opens its citation instead). |

**Three gaps, stated rather than faked.** (1) The map-controls draw tool publishes no "sketch finished" event:
the house build adopts the newest polygon from `controls.tools.toGeoJSON()` when the tool hands the map
back to identify mode (the `interaction.setMode("identify")` hook), which is what connection 1 stands for;
§7 harvests the gap. (2) No registry action sets a **layer group's** visibility; connection 17 is
`showHide` on the house build's context groups, and §7 harvests a `setLayerVisibility` action. (3) The `buttonClick` emitter on `menu` / `button` and `sketchComplete` are Phase 2 emitters still pending in `<StrataApp>`, as is its `onSelectByGeometry` host callback; on the React path connections 1, 5, 6 and 17 wait for them, and the house build wires them directly.

### 2.5 `mapControls` — the one map (mandatory block)

This app has **one map** (`the-map`). It carries the standard `@strata/map-controls` cluster, vendored,
never hand-built.

```jsonc
"mapControls": {
  "tools": { "draw": { "title": "Draw a zone", "filename": "impact-zone-sketch.geojson" } },
  "basemap": {
    "initial": "vt-gray",
    "recommendedExtras": ["usgs-imagery-topo", "usgs-topo", "vt-muted"],
    "theme": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" }
  },
  "scale": false,
  "title": "Impact Zone — California"
}
```

| Requirement | This app |
|---|---|
| **Cluster** | Top-right, inside the map: **zoom in · zoom out · home \| layers · basemap · legend · full screen**, then the one opt-in tool (**draw**). Never reordered, hidden or moved. *Home* fits the current zone (California `-124.5, 32.4, -114.0, 42.1` with none); shift-click always goes to California. |
| **Basemap gallery** | The **full keyless catalog — 33 basemaps** in four groups (OpenStreetMap · Esri · USGS · CARTO), through *Follow the theme*, *Recommended* (the universal 8: `osm`, `osm-dark`, `esri-light-gray`, `esri-dark-gray`, `vt-gray`, `esri-streets`, `esri-imagery-hybrid`, `esri-topo` — plus both halves of the theme pair and the 3 extras) and *More basemaps*. **Never trimmed, never replaced.** |
| **Extras (3 of 3)** | `usgs-imagery-topo` — to see whether the footprints counted still stand on the ground, and where a perimeter meets a subdivision; `usgs-topo` — flood and tsunami zones read against hydrography and contours; `vt-muted` — a second light ground when the gray pair is too quiet for a planning-meeting projector. All three `commercial-ok`. Esri and CARTO entries stay in the gallery with their `non-commercial` tags visible; none is a default. |
| **Theme pair** | `vt-gray` / `vt-gray-dark` (VersaTiles, keyless, `commercial-ok`): the map carries low-alpha hazard fills (flood 40/255, tsunami 36/255), a hatched buffer ring and small asset markers; a colourful ground drowns all three. The authored basemap wins on mount; a theme flip swaps the pair; an explicit pick outranks the theme. **Chosen by screenshot at build** (§6.3 captures the reference zone on `osm` and `vt-gray`); if the screenshot overturns it, the recipe's pair changes, not the catalog. |
| **No deny-listed basemap** | The old app mounted an authored dark style from a host the catalog now deny-lists; it is **not carried forward**. No basemap from `BASEMAP_DENY`, no authored style URL on mount — the map's style is `controls.initialStyle()`. The browser suite asserts `styleDelegateUrls(map.getStyle())` ⊂ `BASEMAP_HOSTS`. |
| **Tools** | **draw — on**, reason: *the zone is the input* (way 1 of §2.1); polygon mode is preselected when the zone card opens it, and the tool's own GeoJSON download stays (it is the operator's sketch, not the zone export). **search — off**: an address search is the evacuation lookup's device, and the zone is drawn on the ground, not looked up. **locate — off**: the office sits at a desk; the zone is not "near me". **measure — off**: the buffer stepper is the only distance this app states, labelled straight-line; a free ruler invites drive-time readings. **print — off**: the generic PNG carries no not-of-record line; the impact summary is the print product. |
| **Scale bar — off** | Distances are stated in words beside the buffer (*"+ 1 km, straight-line"*) and the zone's area in km² and acres; a scale bar adds nothing the ledger does not already say. |
| **Interaction mode** | `identify` by default. Opening draw sets `draw`; finishing, closing, `Esc`, or opening a drawer reverts to `identify` — the house build adopts the newest polygon at that moment (§2.4 gap 1). The map is never left in draw mode. |
| **Legend** | The cluster's legend button (`G`) toggles the app's key (`onToggleLegend` + `legendOpen`): zone core · ring · live perimeters · warning polygons · evacuation zones · footprints by 209 class · hospitals · CAL FIRE facilities by kind · schools · your assets · flood 100-yr · 500-yr-only · AP fault zones · liquefaction · tsunami. It **filters, never fades**, keeps every denominator, and changes **nothing in the ledger** (rule 6). |
| **Layers drawer** | One descriptor per layer, top first: selection halo · zone history (off) · zone core · zone ring · your assets · schools · CAL FIRE facilities · hospitals · footprints inside · evacuation zones · warning polygons · WFIGS perimeters · FIRIS perimeters · SVI tracts inside the zone (off) · tsunami · liquefaction · AP fault zones · flood 500-yr-only · flood 100-yr · historic perimeters (off). Each with `about` text from §3 and `services` URLs so *Layer information → Technical details* reads the service's own `?f=json` — and so shows the OID each layer declares (§4). |
| **`topLayers`** | `["sel-halo", "zone-core", "zone-ring"]` — the zone and the selection halo stay above every listed layer after any reorder or basemap change. |
| **Esc** | The *Adopt newer perimeter?* prompt and the import dialog are **app modals** (z-index ≥ 50) and are checked **first**; then `controls.escape()` (popup → tool → drawer); then the app: release the adopted table row → clear the exception isolate → clear the lifeline filter. **Esc never clears the zone** — *Clear zone* is a button, and it writes a change-log line. |
| **Drawer** | Resizable, 260–520 px (default limits). Popups stack above it. |
| **Vendored** | `strata/packages/map-controls/scripts/vendor.mjs` into `app/map-controls/` at the version current at build (1.0.4 on 2026-10-21); `check-drift.mjs` must print `OK`. Never edit the vendored files. |
| **Proved** | `drive.mjs` runs `runMapControlsConformance({ tools: { draw: true }, expect: { scale: false, minLayers: 1 } })`; its counts join the browser suite's total. |

### 2.5b Symbology — data colours are identical in both themes

| Layer | Renderer (genuine ESRI `drawingInfo`, §5.4) | Colours |
|---|---|---|
| Zone core | simple fill | fill `#a3195b` alpha 28, outline `#a3195b` 2.5 px solid |
| Zone ring (buffer) | simple fill, hatched (`esriSFSBackwardDiagonal`) | `#a3195b` hatch alpha 90, outline `#a3195b` 1.5 px dashed |
| Zone history (off) | simple line | `#a3195b` 1 px dotted, opacity 0.6 |
| FIRIS perimeters (newest per incident, Active) | `uniqueValue` on `hia_adopted` | outline `#d9480f` 2 px, fill `#d9480f` alpha 24; adopted: no fill (the zone draws it) |
| WFIGS perimeters (CA) | simple fill | outline `#e8590c` 1.5 px dashed, fill none |
| NWS warning polygons | `uniqueValue` on `sig` (`W` warning · `A` watch · `Y` advisory · other) | outline `#7048e8` 2 · 1.5 · 1 · 1 px, dashed; fill none |
| Evacuation zones (published) | `uniqueValue` on `zone_status` (as published) | outline `#495057` 1.5 px; fill none; label = the published status word (never recoloured as the app's) |
| Footprints inside (zoom ≥ 13) | `uniqueValue` on `hia_class` (5 classes) | single `#3b5bdb` · multiple `#1971c2` · commercial `#e67700` · other `#868e96` · unclassified `#ced4da` with a `#495057` 0.5 px outline; fill alpha 160 |
| Hospitals (HCAI open acute) | `uniqueValue` on `hia_band` (`core` · `ring` · `outside`) | `esriSMSSquare` `#2b8a3e` 9 px; core 12 px with `#a3195b` 2 px outline; ring 12 px dashed-look (double outline); outside 7 px alpha 120 |
| CAL FIRE facilities (Active) | `uniqueValue` on `hia_band` | `esriSMSTriangle` `#c92a2a` 8 px; same band rule |
| Schools (open) | `uniqueValue` on `hia_band` | `esriSMSSquare` `#1864ab` 7 px; same band rule |
| Your assets (import) | `uniqueValue` on `hia_band` | `esriSMSDiamond` `#5f3dc4` 9 px; same band rule |
| Flood 100-yr | `uniqueValue` on `FLD_ZONE` (A · AE · AH · AO · A99 · V · VE) | A-family `#1c7ed6` alpha 40; V-family `#0b7285` alpha 48; outline none |
| Flood 500-yr only (`FLD_ZONE='X'` on the 500-yr layer, T19) | simple fill | `#74c0fc` alpha 32 |
| AP fault zones | simple fill | `#ae3ec9` alpha 36, outline `#ae3ec9` 1 px |
| Liquefaction zones | simple fill | `#f59f00` alpha 32 |
| Tsunami hazard area (`Evacuate='Yes, Tsunami Hazard Area'`) | simple fill | `#15aabf` alpha 36, outline `#0c8599` 1 px |
| SVI tracts inside the zone (off) | `classBreaks` on `RPL_THEMES` (suppressed `-999` excluded, T15) | 0–0.25 `#fff5eb` · 0.25–0.5 `#fdd0a2` · 0.5–0.75 `#fd8d3c` · ≥ 0.75 `#d94801`, alpha 70; suppressed: outline only, hatched, labelled *"suppressed"* |
| Historic perimeters (off) | simple line | `#8d6e63` 1 px |
| Selection halo | app overlay (`sel-halo`) | `#ffffff` 3 px under the feature, `#17201c` 1 px over it |

Polygon fills stay at low alpha (24–48 of 255, footprints excepted because they are only drawn at zoom ≥
13). Markers are `esriSMSCircle` / `Square` / `Diamond` / `Triangle` only — never `esriSMSPath`. Shape
carries the asset kind and size carries the band, so colour is never the only channel.

### 2.6 `ThemeSpec`, and its measured contrast

**Visual character in two sentences.** A light drafting table — white paper, graphite type, one teal for
the controls — on which the only strong colour is the operator's zone, in magenta, so the eye always finds
the thing the counts belong to. Every number in the ledger carries its qualifier in a second colour of its
own: violet for *estimated*, amber for *local — not shared*, rust for *stale or failed*.

```jsonc
"theme": {
  "mode": "light",
  "colors": {
    "primary":   "#0b6660",
    "secondary": "#525d57",
    "success":   "#1d7a3a",
    "info":      "#6a3d9a",
    "warning":   "#8a5a00",
    "danger":    "#b42318",
    "light":     "#f4f5f2",
    "dark":      "#0f1316"
  },
  "fonts": { "scale": "compact" },
  "variables": { "--strata-radius-md": "6px", "--strata-motion-base": "120ms" },
  "basemap": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" }
}
```

House tokens (vanilla build) per mode — **light** (default): `--bg #f4f5f2 · --panel #ffffff · --panel2
#eceee9 · --border #d3d8d2 · --fg #17201c · --muted #525d57 · --accent #0b6660`; **dark**: `--bg #0f1316 ·
--panel #171c20 · --panel2 #1f252a · --border #2c343a · --fg #e7ecef · --muted #9aa6ad · --accent #4fc3b9`.
Qualifier and status **text** tokens differ per mode (below); **map data colours and solid chips do not**.
Numerals are tabular (`font-variant-numeric: tabular-nums`) in the ledger and the table.

**Measured, not eyeballed** — WCAG 2.x relative luminance, computed 2026-10-21 on the terminal (the
script is §4.0's `contrast.py`). Every informational text clears 4.5:1 on every surface it is drawn on, in
both modes; the lowest is **4.61:1**.

| Role | Light hex | on panel | on panel2 | on bg | Dark hex | on panel | on panel2 | on bg |
|---|---|---:|---:|---:|---|---:|---:|---:|
| body text | `#17201c` | 16.67 | 14.27 | 15.23 | `#e7ecef` | 14.42 | 13.01 | 15.68 |
| muted caption | `#525d57` | 6.86 | 5.87 | 6.27 | `#9aa6ad` | 6.89 | 6.22 | 7.49 |
| accent / link / focus | `#0b6660` | 6.81 | 5.83 | 6.22 | `#4fc3b9` | 8.04 | 7.25 | 8.75 |
| "ESTIMATED" qualifier | `#6a3d9a` | 7.64 | 6.54 | 6.99 | `#c9a7ff` | 8.55 | 7.71 | 9.29 |
| "LOCAL — NOT SHARED" | `#8a5a00` | 5.93 | 5.07 | 5.42 | `#f0b44c` | 9.27 | 8.36 | 10.08 |
| stale / refresh failed | `#a03c00` | 6.69 | 5.72 | 6.11 | `#ff9b6a` | 8.30 | 7.48 | 9.02 |
| exception (hospital / school inside) | `#b42318` | 6.57 | 5.63 | 6.01 | `#ff7b72` | 6.81 | 6.14 | 7.40 |
| live / current | `#1d7a3a` | 5.39 | **4.61** | 4.92 | `#57d17a` | 8.83 | 7.97 | 9.61 |
| zone label text | `#a3195b` | 7.38 | 6.31 | 6.74 | `#ff7eb6` | 7.28 | 6.57 | 7.92 |
| hollow card ("not computed") | `#3c4641` | 9.79 | 8.38 | 8.95 | `#c6cfd4` | 10.85 | 9.79 | 11.80 |

**Fills and chips**, identical in both modes: primary button `#ffffff` on `#0b6660` **6.81:1** (light) ·
`#0f1316` on `#4fc3b9` **8.75:1** (dark); exception banner `#ffffff` on `#a3195b` **7.38:1**; "local" chip
`#3d2a00` on `#f6dfae` **10.52:1**; "estimated" chip `#3b1f63` on `#e6dcf5` **10.19:1**; notice bar
`#17201c` on `#fff4d6` **15.21:1** (light) · `#f3e7c8` on `#2a2414` **12.55:1** (dark). The hairline border
(`#d3d8d2` on white 1.45:1; `#2c343a` on panel 1.36:1) carries no information. **Colour is never the only
channel**: every qualifier is a word, every band is a marker size and an outline, every class has a label.

Overlays drawn over the map (zone card, legend, popups) paint a one-colour `linear-gradient(C, C)` fill,
not a plain colour, so Chrome's software compositor cannot punch a blank box through the map.

### 2.7 Keyboard

`L` layers · `B` basemap · `G` legend · `F` home (the map controls) · `D` opens draw (polygon) · `[` / `]`
step the buffer down / up · `A` adopts the perimeter whose popup is open · `I` opens *Import zone* · `↑`/`↓`
step table rows, `Enter` adopts / releases · `E` focuses the exception · `Esc` unwinds one thing at a time
(§2.5). A focused resize grip takes `←`/`→` (ledger) or `↑`/`↓` (table), `Shift` for a bigger step.

### 2.8 Capability sweep

Every major capability, with where this design uses it **or the reason it does not**.

| Capability | Where used, or why not |
|---|---|
| `map` + standard map controls | The drafting table (§2.5), with the **draw** tool opted in. |
| `draw` (tool / widget) | Way 1 of setting a zone — the map-controls draw tool, polygon mode (§2.1). |
| `upload` | **Your assets** — CSV or GeoJSON parsed in the browser, identity columns dropped and named, blank coordinates never read as zero, no geocoding (`geocode` not passed: an address column without coordinates is reported, not looked up). The zone import uses the same parser for one polygon. |
| `table` | The exposed-assets strip (adopt / release, filter chips, *n of N*); the fallback of every app-local widget. |
| `legend` (interactive) | The key behind the cluster's legend button; filters the map, never the ledger. |
| `button` | The exception banner, the three exports, the zone card's actions (they emit `buttonClick`). |
| `menu` | The context switcher (which standing hazard layers and adoptable footprints are shown). |
| `text` | Title and the notice bar — the not-of-record line lives here, never in the status line. |
| `theme-switch` | Light (default) ↔ dark; `initial: "light"` matches `theme.mode`; the basemap pair follows. |
| `kpi` / `gauge` | **Not used as such.** A KPI tile strips the qualifier, the method and the vintage, which are the product; the ledger cards are KPI-shaped but carry all three (and the `exposure-ledger` fallback is `kpi` cards plus a `table`). No gauge — there is no threshold to read against. |
| `chart` / `stacked-bar` / `carto` / `sparkline` | **Not used.** A rail of distributions is barred in this sector, and the 209's own shape is a table of classes, not a chart. |
| `filter` / `query` / `date-filter` | **Not used.** The zone *is* the query; a where-builder over assets would answer a different question. |
| `feature-info` | **Not used.** The popup (on adopt) carries the asset's own fields; a pinned card would duplicate it. |
| `data-actions` | **Not used.** Row click (fly + popup + flash) is the quick action. |
| `bookmarks` / `share` | The deep link (`?zone=…&buf=…&ctx=…`) is written by `setUrlParam`; no bookmark list. |
| `search` / `near-me` / `directions` / routing plugin / isochrones | **Not used.** No address question (a sibling's device) and **no drive-time**: the only distance is the straight-line buffer, labelled. Naming a routing engine is out of scope. |
| `measure` | **Not used** (§2.5). |
| `analysis` / processing (buffer · clip · intersect · area) | **Used, in the domain module**: the buffer, the core/ring split, each tract's share inside the zone and the point-in-zone tests run on a vendored Turf build (§5.2); structure counts run server-side as zone queries. Hexbin / hotspot / dissolve: **not used** — nothing is aggregated spatially. |
| `weighted-overlay` | **Not used.** A pop × SVI "vulnerability surface" is a score the app cannot defend; SVI is shown as context beside the estimate, never multiplied into it. |
| `swipe` | **Not used — barred** (§2.0). |
| `time-slider` plugin | **Not used.** The zone is now; replay is a sibling's device. |
| `status-bar` | The lon/lat/zoom readout bottom-right (house pattern). |
| `attachment` / `elevation` / `edit` / `embed` / `video` / `image` | **Not used.** No media, no terrain question, **no edit path** (HCAI and the SVI copy advertise `Create,Delete,Update` and are bound read-only, T16). |
| Layout: `panel` | The ledger (right, 320–600) and the table strip (bottom, 120–480), both resizable. |
| Layout: `section` (`mode: fixed`) | The map with its absolutely positioned zone card, upload, legend. |
| Layout: `window` / `splitter` / `grid` / `accordion` / `views` + `mapState` | **Not used.** One working page; the change log expands in place; the context switcher toggles layer groups rather than re-filtering through a `mapState`. |
| App shell: `header` / `footer` | Header (title, context, feed summary, exports, theme) and footer (the feed bar). |
| App shell: `splash` | **Not used.** The not-of-record line is a persistent notice, not a dismissible splash. |
| Animation (`animate`, `autoPlay`) | **Not used; `autoPlay` barred** (rotation is a sibling's device). |
| DataSource linking (`sourceId` / `layerId` / `fromWidget`) | `ledger` ← `fromWidget: "zone"`; `assets`, `log` ← `fromWidget: "ledger"`; `own-assets` publishes an output the ledger reads. |
| `FileDataSource` | The zone import and the asset import (GeoJSON / CSV), via `upload`. |
| `RestDataSource` / `StreamDataSource` | **Not used.** Every bound source is an ArcGIS FeatureServer / MapServer; "live" means polling at a stated cadence, never push. |
| `timer → refresh` | Live footprints on their §3 cadences; static sources once per session. |
| Triggers used | `sketchComplete`, `recordsChange`, `buttonClick`, `featureSelect`, `rowSelect`, `categorySelect`, `timer`. |
| Triggers not used | `extentChange` (**counts never follow the map** — rule 6; the scoreboard's device), `brush` / `rangeSelect` / `chartClick` (no charts), `filterChange` (no filter panel), `search`, `hover` (popups on click), `viewChange` / `pageChange` (one page), `mapClick` (identify is the map's own). |
| Actions used | `selectByGeometry`, `refresh`, `zoomTo`, `flash`, `filter`, `showHide`, `setUrlParam`, `message`, `export`. |
| Actions not used | `panTo` (`zoomTo` fits), `viewInTable` (the table always shows the zone), `showStatistics` (the ledger is the statistic), `navigate` (one page), **`updateRecord` (no write path, by ruling)**. |
| Arcade `valueExpression` | **Not used.** `hia_class`, `hia_band`, `hia_adopted`, `hia_key` are materialised by the domain module so the map, the ledger, the table, the popups and the exports read the same value. |
| Export | **Event impact summary PDF** (print sheet), **exposed-assets CSV**, **zone GeoJSON** — the three formats this solution's write ruling names. No atlas, no per-county report, no plan packet. |
| Theme: structured `ThemeSpec` | §2.6, measured in both modes. |
| **i18n / bilingual** | **Deliberately not used: English-only product decision.** No `lang-switch`, no second locale, no RTL, no bilingual aliases or labels; LTR throughout. The old app's Arabic is not carried forward. |
| Backend portability | Reads only — runs identically against Strata Serve or ArcGIS. No write path exists. |

### 2.9 New widgets — §10.3 blocks, each with a fallback that ships

All three are app-local (`<StrataApp registry={…}>` on the React path; plain modules in the house build),
emit only existing trigger types with their own `id`, read data through their `dataSource`, and are styled
with `--strata-*` tokens only.

**1 · `zone-card`** — the four ways in, the buffer, the zone's provenance.
- *Props:* `bufferStepsKm`, `defaultBufferKm`, `adoptFrom` (layer ids whose popups offer *Adopt as zone*),
  `store` (`"local"`), `label`, `distanceLabel`.
- *Emits:* `sketchComplete` (draw finished), `buttonClick` (buffer step, clear, import), and **publishes the
  zone as an output** (`recordsChange`: `{ core, ring, bufferKm, source, recordTime, fetchTime, label }`).
- *Honours:* `selectByGeometry` (adopt / draw), `refresh` (re-buffer), `export` (zone GeoJSON).
- *Fallback:* a `controller` with three tools — the map's **draw** tool, an `upload` for the zone file, and a
  `menu` of buffer distances — plus a `text` line for the provenance; adopting a live footprint falls back to
  *"Adopt"* in the feature's popup, which the house build wires directly.

**2 · `exposure-ledger`** — people (estimated), structures by 209 class, lifeline assets, SVI, hollow until
a zone exists.
- *Props:* `people`, `structures`, `assets`, `svi`, `hollowUntilZone` (as in §2.3).
- *Reads:* the zone (`fromWidget: "zone"`), the NRI tracts, the structures service, the four asset layers,
  the SVI tracts, the historic perimeters.
- *Emits:* `categorySelect` `{ field: "lifeline", value }` for a lifeline line; **publishes the named
  assets and the reading as outputs** (`recordsChange`).
- *Honours:* `refresh`, `export` (impact summary).
- *Fallback:* a `column` of `kpi` cards (people · each 209 class · each lifeline) each carrying the
  qualifier in its `label` and the vintage in `deltaLabel`, plus a `table` of the 209 classes; the method
  line as a `text`. Nothing about the numbers changes.

**3 · `change-log`** — the accumulating tray of zone edits.
- *Props:* `cap`, `label`.
- *Emits:* `rowSelect` `{ layerId: "zone-history", oids: [line] }` (empty = release).
- *Fallback:* a `table` over the log output (`time · edit · Δ structures · Δ people (est.) · in · out`)
  with the label as a `text` above it.

(The **feed bar** is the house pattern's own freshness strip — a `text` widget re-rendered by
`timer → refresh` on the React path — and needs no new widget.)

### 2.10 Designed states and exports — the exact copy

**Zone card.**
- No zone: *"No zone yet — draw one, import one, or adopt a live footprint."*
- Adopted: *"ZONE · FIRIS perimeter <incident_name> · mapped <poly_DateCurrent, PDT> · source <source> ·
  fetched <t> · <area> km² (<acres> ac)"*; with a buffer *"+ <d> km, straight-line · core <a> km² · ring
  <b> km²"*. Label: *LOCAL — NOT SHARED*.
- Adopted footprint has a newer version: *"A newer <incident_name> perimeter (<t>) is published. Your zone
  still uses the <t0> perimeter. [Adopt newer] [Keep mine]"* (app modal; Esc = keep).
- Adopted footprint no longer published (dropped from the feed or marked Inactive): *"<incident_name> is no
  longer in the active perimeter feed (last seen <t>). Your zone keeps the <t0> geometry."*
- Import rejected: *"<file> has no Polygon or MultiPolygon — nothing adopted."* · *"<file> has 3 polygons —
  the first was adopted; 2 were not (export your zone as one polygon to use all of it)."*
- Draw finished with a self-intersecting ring: *"That polygon crosses itself — redraw it."*
- Very large zone (> 5,000 km²): *"This zone is <a> km² — counting may take a minute; footprints will not be
  drawn above 10,000."* (counts proceed; nothing is refused).

**Ledger.**
- Hollow (no zone): every card *"not computed — no zone"*.
- Counting: *"counting…"* with the previous figure greyed beside it.
- People: *"People (estimated) <n, 2 s.f.> — <k> NRI tracts touched, <p> only partly inside; uniform
  density inside each tract assumed; FEMA National Risk Index, December 2025 (1.20.0). Not a census count."*
  Buffered: *"core <n1> · ring <n2>"*. Under 10: *"fewer than 10 (estimated)"*. A zone touching no tract
  (offshore): *"No populated tract inside this zone."*
- Structures: one row per 209 class with its count, then *"Unclassified <n> — footprints with no occupancy
  class, kept apart"*, then *"Footprints: FEMA USA Structures, imagery <min> → <max> (CC BY 4.0). Counts
  are footprints inside the zone, not a field count. Threatened, not damaged."* Burn-scar caveat as §2.1.
  An empty count: *"No footprints inside this zone."*
- Assets, per lifeline (the FEMA eight, fixed order): bound ones list *"✚ 1 open acute-care hospital
  (HCAI, listing of 2026-10-14)"*, *"▲ 2 CAL FIRE facilities (fire stations and others; CAL FIRE and
  contract counties only — not every municipal station; layer of 2026-08-05)"*, *"■ 8 public schools — 1 primarily virtual (CDE
  2025-26) — places with children, not a lifeline component"*, *"◆ Your assets — none imported"*. Unbound ones, one line each: *"Communications
  · Energy · Hazardous Materials · Transportation · Water Systems · Food, Hydration, Shelter — no open
  statewide asset layer bound here; import your own."*
- SVI: *"<n> of the estimated people live in tracts with an overall SVI percentile ≥ 0.75 (CDC/ATSDR SVI
  2022). <s> tracts suppressed — not ranked, not shown as low."*
- A source failed: *"<card> — <source> did not answer at <t>; last good count <t0> (for the zone as it was
  then)."* If the zone changed since, the card goes hollow: *"not computed — <source> unavailable"* —
  never an old count against a new zone.

**Exception banner** — as §2.1, one line, e.g. *"⚠ 8 public schools inside the zone (1 primarily virtual) — isolate"*.

**Feed bar** — per live source: *"● FIRIS perimeters · newest mapped <t> · data edited <t> · fetched <t> ·
polled every 10 min"*; stale (no successful fetch in 3 × cadence): *"◐ … last good <t>"*; failed: *"○ …
refresh failed <t> — showing data fetched <t0>"*. Static sources: *"● USA Structures · imagery 2014–2018 ·
service edited 2025-09-23"*. Gated: *"⊘ FEMA flood service (NFHL) — refuses connections; the Cal OES
extract (2022-08) is shown instead, labelled."* · *"⊘ Cal OES Hospitals — token-gated; HCAI used."* ·
*"⊘ Cal OES Structures — token-gated; FEMA USA Structures used."*

**Empty live feed** (rule 8): *"No active perimeters in California as of <t> (fetched <t>; polled every 10
min)."* · *"No National Weather Service watch, warning or advisory polygons over California as of <t>."*

**Event impact summary (print sheet → PDF).** Shaped on ICS 209 Blocks 30 and 31, with the zone in
place of the incident.
- Banner, top and bottom of every page: **"LOCAL — NOT SHARED · NOT AN ICS 209 OF RECORD — the incident's
  Planning Section reports threatened structures and people in its 209 · prepared in Impact Zone"**.
- Header: prepared at · zone source and record time · buffer (*straight-line*) · area · the method line.
- **Block 30 shape — Structural summary, column B "# Threatened" only**: the 209 rows (Single Residences ·
  Multiple Residences · Nonresidential Commercial Property · Other Minor Structures / Other — per the
  crosswalk) + *Unclassified*; core · ring · total; *"Estimated — counted from footprints inside the zone;
  not confirmed."* Columns C and D are printed as *"not assessed here — field inspection"*.
- **Block 31 shape — people**: *"Estimated people inside the zone: <n> (<method>)"*; *"Evacuated / sheltering
  in place — not known to this app."*
- **Critical infrastructure inside** (Block 30's text): the named assets by lifeline, each with source and
  vintage; unbound lifelines listed as not covered.
- **Vulnerability context**: the SVI line.
- **Change log**: every line, in order.
- **Map**: the zone with core, ring and assets, legend and attribution (`map.getCanvas().toDataURL()`
  with `preserveDrawingBuffer: true`).
- Footer: the notice-bar text verbatim, the data attributions, the crosswalk note, *"Distances are
  straight-line. No drive-time, damage, loss or casualty estimate is made."*

**Exposed-assets CSV** (`impact-zone-assets-<yyyymmddThhmm>.csv`). First rows are `#`-comments: the
notice, *LOCAL — NOT SHARED*, the zone line, the method. Columns: `asset, lifeline, kind, band (core|ring),
source_layer, source_oid_field, source_oid, source_record_date, longitude, latitude`. Imported assets carry
`source_layer = "your import: <file>"`. Structures are **not** rows (counts only).

**Zone GeoJSON** (`impact-zone-<yyyymmddThhmm>.geojson`): a FeatureCollection of two features (`core`,
`ring`), each with `properties: { band, source, recordTime, fetchTime, bufferKm, bufferMethod:
"straight-line", areaKm2, preparedAt, notice: "LOCAL — NOT SHARED. Not an ICS 209 of record …",
reading: { people_estimated, structures_by_class, assets_inside } }`, coordinates in EPSG:4326.

## 3. Data sources

Every layer the app binds, with the trap that governs it (numbered in §4). All are **keyless**, all answer a
browser request with CORS (`*`, or the request's own `Origin` echoed), all were probed on 2026-10-21.
Everything is reprojected to EPSG:4326 on the way in (`outSR=4326`). **The OID is read from each layer's own
metadata at boot — never assumed** (T1): this app binds **six different OID spellings**.

### 3.1 The bound layers

| Role | Authority | URL | Fields used | Vintage / time field | Poll | Empty state | Trap |
|---|---|---|---|---|---|---|---|
| **Live fire perimeters** — adoptable zone (California's dense lane) | CAL FIRE — "CA Perimeters CAL FIRE NIFC FIRIS public view" | `https://services1.arcgis.com/jUJYIo9tSA7EHvfZ/arcgis/rest/services/CA_Perimeters_NIFC_FIRIS_public_view/FeatureServer/0` — where `displayStatus='Active'`, newest `poly_DateCurrent` per (upper-cased `incident_name`, `source`) | `OBJECTID`, `incident_name`, `source`, `poly_DateCurrent`, `area_acres`, `displayStatus`, `type` | event-driven (flights / IR missions); `dataLastEditDate` 2026-10-20 22:00Z, unchanged across 22 min of reads; time of record = `poly_DateCurrent` | 10 min | `features: []` → *"No active perimeters in California as of …"* | T1 T2 T3 T4 |
| **Live fire perimeters (interagency)** — adoptable zone, cross-state record | NIFC — WFIGS Interagency Perimeters Current | `https://services3.arcgis.com/T4QMspbfLg3qTGWY/arcgis/rest/services/WFIGS_Interagency_Perimeters_Current/FeatureServer/0` — where `attr_POOState='US-CA'` | `OBJECTID`, `poly_IncidentName`, `poly_GISAcres`, `poly_DateCurrent`, `poly_FeatureCategory`, `attr_IrwinID` | `dataLastEditDate` moves every ~15 min while CA rows stay the same — **time of record = `poly_DateCurrent`**, never the edit stamp | 10 min | as above | T1 T2 T3 |
| **Warning polygons** — adoptable zone (geometry only) | National Weather Service — `WWA/watch_warn_adv` | `https://mapservices.weather.noaa.gov/eventdriven/rest/services/WWA/watch_warn_adv/MapServer/1` — intersecting the California envelope (POST) | `objectid`, `prod_type`, `sig`, `phenom`, `wfo`, `issuance`, `expiration`, `cap_id`, `idp_ingestdate` | live; `idp_ingestdate` (epoch ms UTC) seconds old at every read; issuance / expiration are local-offset strings | 5 min | empty accepted only after **two polls ≥ 15 s apart** | T1 T2 T5 T6 |
| **Published evacuation zones** — adoptable zone (geometry only) | CAL FIRE — "California Evacuation Status Zones" (Zonehaven / Genasys platform) | `https://services5.arcgis.com/bz1uwWPKUInZBK94/arcgis/rest/services/California_Combined_Statewide_Evacuation_Public_View/FeatureServer/0` | `OBJECTID`, `zone_id`, `zone_status`, `county_name`, `data_source_name`, `url`, `last_updated`, `est_population`, `structure_count` | `last_updated` per zone (newest 2026-09-29; oldest 2023) | 10 min | `features: []` → *"No published evacuation zones in force in California as of …"* | T1 T7 |
| **Structures** — the Block 30 count | FEMA / ORNL — USA Structures (Esri US Federal Data host), CC BY 4.0 | `https://services2.arcgis.com/FiaPA4ga0iQKduv3/arcgis/rest/services/USA_Structures_View/FeatureServer/0` — where `STATE_FIPS='06'`, **always with the zone geometry** (POST) | `OBJECTID`, `OCC_CLS`, `PRIM_OCC`, `IMAGE_DATE` | static; `dataLastEditDate` 2025-09-23; imagery per footprint (2014–2018 where probed) | per zone edit | `count 0` → *"No footprints inside this zone."* | T2 T8 T9 T10 T11 T12 T13 |
| **People** — the estimate's population | FEMA — National Risk Index, census tracts | `https://services.arcgis.com/XG15cJAlne2vxtgt/arcgis/rest/services/National_Risk_Index_Census_Tracts/FeatureServer/0` — intersecting the zone (POST) | `OBJECTID`, `TRACTFIPS`, `POPULATION`, `NRI_VER` | static; `NRI_VER = 'December 2025'` (1.20.0) | per zone edit | `features: []` → *"No populated tract inside this zone."* | T2 T14 T15 |
| **Vulnerability context** | CDC/ATSDR SVI 2022, tract index (Cal OES copy for `*` CORS; CDC `/2` the source of record) | `https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/CA_SVI_2022_tract/FeatureServer/0` — where `FIPS IN (<touched TRACTFIPS>)` (POST) | `FID`, `FIPS`, `RPL_THEMES`, `LOCATION` | static (ACS 2018–2022; copy edited 2024-07-25) | per zone edit | a touched tract with no SVI row → *"not ranked"* | T1 T2 T15 T16 |
| **Hospitals** — Health and Medical | HCAI — Current Healthcare Facility Listing | `https://services5.arcgis.com/fMBfBrOnc6OOzh7V/arcgis/rest/services/Current_Healthcare_Facility_Listing/FeatureServer/0` — where `LICENSE_CATEGORY_DESC='General Acute Care Hospital' AND FACILITY_STATUS_DESC='Open' AND LATITUDE<>0` | `ObjectId`, `FACILITY_NAME`, `ER_SERVICE_LEVEL_DESC`, `TOTAL_NUMBER_BEDS`, `COUNTY_NAME` | `dataLastEditDate` 2026-10-14 | once per session | 454 rows; never empty | T1 T16 T17 |
| **CAL FIRE facilities** — Safety and Security | CAL FIRE — Facilities for Wildland Fire Protection, Public View | `https://services1.arcgis.com/jUJYIo9tSA7EHvfZ/arcgis/rest/services/CAL_FIRE_Facilities_for_Wildland_Fire_Protection_-_Public_View/FeatureServer/0` — where `FACILITY_STATUS='Active'` | `OBJECTID`, `NAME`, `TYPE`, `UNIT`, `COUNTY`, `OWNER` | `dataLastEditDate` 2026-08-05 | once | 1,566 rows | T1 T4 T18 |
| **Public schools** — their own group: places with children (not a FEMA lifeline component) | California Department of Education — "California Public Schools 2025-26" | `https://services3.arcgis.com/fdvHcZVgB2QSRNkL/arcgis/rest/services/SchoolSites2526/FeatureServer/0` — where `Status='Active'` | `OBJECTID`, `SchoolName`, `SchoolType`, `EnrollTotal`, `Virtual`, `CountyName`, `Year` | `Year = '2025-26'` on every row; `dataLastEditDate` 2026-07-09 | once | 9,944 rows | T1 T23 |
| **State highways** — Transportation (exposure, not closure) | Caltrans — State Highway Network | `https://caltrans-gis.dot.ca.gov/arcgis/rest/services/CHhighway/SHN_Lines/FeatureServer/0` — intersecting the zone (POST) | `OBJECTID`, `Route`, `RouteType`, `Direction`, `AlignCode` | **undated** (no `editingInfo`; item not on ArcGIS Online) | per zone edit | none inside → *"No state highway inside this zone."* | T2 T24 T25 |
| **All public roads by class** — Transportation | Caltrans — CRS Functional Classification (FHWA `F_System` 1–7) | `https://caltrans-gis.dot.ca.gov/arcgis/rest/services/CHhighway/CRS_Functional_Classification/FeatureServer/0` — intersecting the zone (POST) | `OBJECTID`, `RouteID`, `F_System` | **undated** | per zone edit | none → *"No public road inside this zone."* | T2 T24 T25 |
| **Flood context — 100-yr** | Cal OES (State Hazard Mitigation Plan account) — extract of FEMA flood zones, **a substitute for FEMA's NFHL** | `https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/100_Year_Floodplain/FeatureServer/4` | `OBJECTID`, `FLD_ZONE`, `SFHA_TF` | static, 2022-08-09 | once (by view) | — | T19 T20 |
| **Flood context — 500-yr-only band** | Cal OES (same) | `https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/500_Year_Floodplain/FeatureServer/5` — where `FLD_ZONE='X'` | `OBJECTID`, `FLD_ZONE` | static, 2022-08-09 | once (by view) | — | T19 |
| **Seismic context — Alquist-Priolo fault zones** | California Geological Survey via the California Geoportal | `https://services.gis.ca.gov/arcgis/rest/services/GeoscientificInformation/Fault_Lines/MapServer/4` | `OBJECTID` (from the OID-typed field), `FAULT_ZONE`, `Zone_Name` | no `editingInfo` | once | — | T1 T22 |
| **Seismic context — liquefaction zones** | California Geological Survey via the California Geoportal | `https://services.gis.ca.gov/arcgis/rest/services/GeoscientificInformation/Liquefaction/MapServer/0` | `OBJECTID` | no `editingInfo`; **Bay Area + Southern California only** | once | outside the extent → *"not evaluated here"*, never "no hazard" | T1 T22 |
| **Tsunami context** | California Geological Survey | `https://gis.conservation.ca.gov/server/rest/services/CGS/IW_Tsunami_Hazard_Area/FeatureServer/0` — where `Evacuate='Yes, Tsunami Hazard Area'` | `OBJECTID`, `County`, `Evacuate`, `Map_Link` | no `editingInfo` | once | — | T21 |
| **Burn-scar check** — imagery vintage | CAL FIRE — California Historic Fire Perimeters (FRAP) | `https://services1.arcgis.com/jUJYIo9tSA7EHvfZ/arcgis/rest/services/California_Historic_Fire_Perimeters/FeatureServer/0` — intersecting the zone, `YEAR_ > <imagery max year>` | `OBJECTID`, `FIRE_NAME`, `YEAR_`, `ALARM_DATE`, `GIS_ACRES` | annual release (data 2026-05-21; newest `YEAR_` 2025 — **2026 fires are not in it**) | per zone edit | none → no caveat | T2 T27 |

**Attribution line** (map credits, summary footer): *CAL FIRE · NIFC / WFIGS · National Weather Service ·
FEMA / ORNL USA Structures (CC BY 4.0) · FEMA National Risk Index · CDC/ATSDR SVI 2022 (via Cal OES) ·
HCAI · California Department of Education · Caltrans · Cal OES (flood extract) · California Geological
Survey · basemap © its provider (from the catalog's own credit).*

**Licences, as the items state them.** USA Structures: CC BY 4.0. CAL FIRE layers: *"no representations or
warranties regarding the accuracy of data or maps"* — repeated in the summary footer. HCAI: blank on this
item (its sibling asks for attribution to HCAI/OSHPD, which the app gives). CDE: no licence text;
attribution *"California Department of Education (CDE), United States Census Bureau"*. Cal OES SVI copy and
flood extracts: public, no licence text; CDC/ATSDR credited as the source of record. NRI: public; attribute
*"FEMA National Risk Index, December 2025 (1.20.0)"*. Caltrans: copyright *"California Department of
Transportation (Caltrans)"*.

### 3.2 Considered and not bound — each with its reason (each is a "no feed here" or "gated" line on screen)

| Feed / lane | Why not | Shown in the app as |
|---|---|---|
| FEMA NFHL `hazards.fema.gov/…/NFHL/MapServer/28` | **TCP connection reset** at the TLS handshake on every try (T20); the house server opens no sockets, so nothing could proxy it, and a proxy around a block is not built | Feed bar: *"⊘ FEMA flood service (NFHL) — refuses connections; the Cal OES extract (2022-08) is shown instead, labelled a substitute."* |
| Cal OES `Hospitals` | **Token-gated** — HTTP 200 + `{"error":{"code":499}}` (T26); HCAI replaces it | *"⊘ Cal OES Hospitals — token-gated; HCAI used."* |
| Cal OES `Structures` · `CA_Schools` · `Schools` | **Token-gated** (T26) | *"⊘ … token-gated."* |
| USACE National Structure Inventory 2022 (Cal OES copy) | Day / night population per building would be a better people lane, but the copy carries a *"for use by Cal OES personnel and supporting partners"* licence line, its ids cap at 1,000,000, and it adds dollar values this app must not show | not shown; named in the README's honest limits |
| Cal OES `CaliforniaPublicSchools` · CA Geoportal `California_Schools` · CSCD centroids · orgData `cde_school_public` | Frozen (2018 / 2015 / 2022 subset), administrator e-mails on every row, points outside California, or stacked third-party centroids (T23) | not shown |
| Caltrans `All_Roads` | The same network as the functional classification without a class | not shown |
| Shelters (Cal OES 2019 snapshot · CDSS 2023 · CHHS open shelters) | No live keyless California shelter feed publishes capacity; the CHHS daily list is empty off-event | Food, Hydration, Shelter: *"no open statewide asset layer bound here"* |
| Communications · Energy · Hazardous Materials · Water Systems assets | No open statewide keyless asset layer bound by this app (the lifeline board binds outages and water systems for a different question) | one *"no open statewide asset layer bound here; import your own"* line |
| `POP_MEDIAN` on USA Structures | **0 % populated** in every zone probed (T10) | never used |
| NRI `EAL_*`, `BUILDVALUE` | Dollar figures — loss estimation is out of scope | never requested |

## 4. Verify each URL first (terminal)

Every response below is **literal terminal output**, run on **2026-10-21 between 13:49Z and 14:17Z** from a
Windows workstation (Git-Bash, Python 3.12 `urllib`, curl; the zone parts need `pip install shapely
pyproj`). Every request carries `Origin: http://localhost:8041` and a Chrome User-Agent, so each printed
`ACAO` is what a browser on the house server would get. Lines are trimmed only where marked `…`. The
scripts are printed in §4.0 so a builder can re-run them — **re-run them before building; the numbers will
have moved** (perimeters change, a new school year means a new schools URL, T23). Traps are numbered
**T1…T28** inline; §4.7 indexes them.

### 4.0 The probe scripts (save beside each other; `python -I probe.py <part>`)

`probe.py` holds the helpers and the parts `hazards` · `footprints` · `exposure` · `schools` · `roads` ·
`liveness` · `gated`. `zone.py` computes the reference zones A (an adopted perimeter) and B (A + 1 km);
`zone2.py` the drawn zone C, D (C + 1 km) and E (A + 5 km); `burn2.py` the burn-scar check; `zone_check.py`
the carriageway check and the nearest assets; `crosswalk.py` the occupancy pairs for one county;
`contrast.py` the theme measurement of §2.6.

```python
import json, sys, time, urllib.request, urllib.parse, urllib.error, datetime as D, collections, re

ORIGIN = "http://localhost:8041"
UA = "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/130.0 Safari/537.36"

FLD100 = "https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/100_Year_Floodplain/FeatureServer/4"
FLD500 = "https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/500_Year_Floodplain/FeatureServer/5"
APEFZ = "https://services.gis.ca.gov/arcgis/rest/services/GeoscientificInformation/Fault_Lines/MapServer/4"
LIQ = "https://services.gis.ca.gov/arcgis/rest/services/GeoscientificInformation/Liquefaction/MapServer/0"
TSU = "https://gis.conservation.ca.gov/server/rest/services/CGS/IW_Tsunami_Hazard_Area/FeatureServer/0"
FIRIS = "https://services1.arcgis.com/jUJYIo9tSA7EHvfZ/arcgis/rest/services/CA_Perimeters_NIFC_FIRIS_public_view/FeatureServer/0"
WFIGS = "https://services3.arcgis.com/T4QMspbfLg3qTGWY/arcgis/rest/services/WFIGS_Interagency_Perimeters_Current/FeatureServer/0"
WWA1 = "https://mapservices.weather.noaa.gov/eventdriven/rest/services/WWA/watch_warn_adv/MapServer/1"
EVAC = "https://services5.arcgis.com/bz1uwWPKUInZBK94/arcgis/rest/services/California_Combined_Statewide_Evacuation_Public_View/FeatureServer/0"
STRUCT = "https://services2.arcgis.com/FiaPA4ga0iQKduv3/arcgis/rest/services/USA_Structures_View/FeatureServer/0"
NRI = "https://services.arcgis.com/XG15cJAlne2vxtgt/arcgis/rest/services/National_Risk_Index_Census_Tracts/FeatureServer/0"
SVI_CDC = "https://onemap.cdc.gov/onemapservices/rest/services/SVI/CDC_ATSDR_Social_Vulnerability_Index_2022_USA/FeatureServer/2"
SVI_OES = "https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/CA_SVI_2022_tract/FeatureServer/0"
HCAI = "https://services5.arcgis.com/fMBfBrOnc6OOzh7V/arcgis/rest/services/Current_Healthcare_Facility_Listing/FeatureServer/0"
FAC = "https://services1.arcgis.com/jUJYIo9tSA7EHvfZ/arcgis/rest/services/CAL_FIRE_Facilities_for_Wildland_Fire_Protection_-_Public_View/FeatureServer/0"
# schools candidates
CDE = "https://services3.arcgis.com/fdvHcZVgB2QSRNkL/arcgis/rest/services/SchoolSites2526/FeatureServer/0"
OES_PUBSCH = "https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/CaliforniaPublicSchools/FeatureServer/0"
OES_CASCH = "https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/CA_Schools/FeatureServer/0"
OES_SCH = "https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/Schools/FeatureServer/0"
GIO_SCH = "https://services.gis.ca.gov/arcgis/rest/services/Society/California_Schools/MapServer"
CSCD = "https://services1.arcgis.com/4ZKi1B1zTblbwgWB/arcgis/rest/services/California_School_Campus_Database_2025/FeatureServer"
# roads
CT = "https://caltrans-gis.dot.ca.gov/arcgis/rest/services/CHhighway"
SHN = CT + "/SHN_Lines/FeatureServer/0"
ALLRD = CT + "/All_Roads/FeatureServer/0"
CRSFC = CT + "/CRS_Functional_Classification/FeatureServer/0"
NFHL = "https://hazards.fema.gov/arcgis/rest/services/public/NFHL/MapServer/28?f=json"
OESHOSP = "https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/Hospitals/FeatureServer/0?f=json"

EMAIL = re.compile(r"[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}")
ROLE = ("gis", "info", "help", "support", "data", "svc", "admin", "webmaster", "noreply", "esri")
def redact(s):
    s = str(s)
    return EMAIL.sub(lambda m: m.group(0) if m.group(0).split("@")[0].lower().startswith(ROLE) else "<named-staff e-mail redacted>", s)

def now(): return D.datetime.now(D.UTC).strftime("%Y-%m-%dT%H:%M:%SZ")
def iso(ms):
    try: return D.datetime.fromtimestamp(ms/1000, D.UTC).isoformat().replace("+00:00", "Z") if ms else None
    except Exception: return repr(ms)

def get(url, params=None, post=False, raw=False, timeout=120, method=None, extra=None):
    data = None
    if params is not None:
        enc = urllib.parse.urlencode(params)
        if post: data = enc.encode()
        else: url = url + ("&" if "?" in url else "?") + enc
    hd = {"Origin": ORIGIN, "User-Agent": UA}
    if post: hd["Content-Type"] = "application/x-www-form-urlencoded"
    if extra: hd.update(extra)
    req = urllib.request.Request(url, data=data, headers=hd, method=method)
    try:
        with urllib.request.urlopen(req, timeout=timeout) as r:
            body = r.read(); h = {k.lower(): v for k, v in r.headers.items()}; st = r.status
    except urllib.error.HTTPError as e:
        body = e.read(); h = {k.lower(): v for k, v in e.headers.items()}; st = e.code
    if raw: return st, h, body
    try: return json.loads(body), h
    except Exception: return {"error": {"http": st, "body": body[:160].decode("utf-8", "replace")}}, h

def q(url, **p):
    p.setdefault("f", "json")
    d, _ = get(url + "/query", p, post=True)
    return d

def count(url, where="1=1", **p):
    d = q(url, where=where, returnCountOnly="true", **p)
    return d.get("count", d)

def feats(url, where="1=1", fields="*", **p):
    p.setdefault("outSR", "4326"); p.setdefault("returnGeometry", "true")
    d = q(url, where=where, outFields=fields, **p)
    if "error" in d: raise SystemExit(f"error {d}")
    return d.get("features", []), d.get("exceededTransferLimit")

def allfeats(url, where="1=1", fields="*", page=1000, **p):
    """page by OID ids (robust to maxRecordCount)"""
    ids = q(url, where=where, returnIdsOnly="true", **{k: v for k, v in p.items() if k in ("geometry", "geometryType", "inSR", "spatialRel")})
    oid = ids.get("objectIdFieldName"); ids = sorted(ids.get("objectIds") or [])
    out = []
    for i in range(0, len(ids), page):
        chunk = ids[i:i+page]
        f, _ = feats(url, f"{oid} IN ({','.join(map(str, chunk))})", fields, **{k: v for k, v in p.items() if k not in ("geometry", "geometryType", "inSR", "spatialRel")})
        out += f
    return out, oid

def grp(url, field, where="1=1", top=40, **p):
    d = q(url, where=where, groupByFieldsForStatistics=field, outStatistics=json.dumps([{"statisticType": "count", "onStatisticField": field, "outStatisticFieldName": "n"}]), **p)
    if "error" in d: return d["error"]
    rows = sorted(((f["attributes"].get(field), f["attributes"].get("n") if "n" in f["attributes"] else f["attributes"].get("N")) for f in d.get("features", [])), key=lambda r: -(r[1] or 0))
    return rows[:top] + ([f"… {len(rows)-top} more"] if len(rows) > top else [])

def stat(url, field, kind, where="1=1", **p):
    d = q(url, where=where, outStatistics=json.dumps([{"statisticType": kind, "onStatisticField": field, "outStatisticFieldName": "v"}]), **p)
    if "error" in d: return d["error"]
    a = d["features"][0]["attributes"]
    return a.get("v", a.get("V"))

def cors(url):
    st, h, _ = get(url, {"f": "json", "where": "1=1", "returnCountOnly": "true"} if url.rstrip("/").split("/")[-1].isdigit() else {"f": "json"}, raw=True)
    u2 = url + ("/query?where=1%3D1&returnCountOnly=true&f=json" if url.rstrip("/").split("/")[-1].isdigit() else "?f=json")
    try:
        st2, h2, _ = get(u2, raw=True, method="OPTIONS", extra={"Access-Control-Request-Method": "GET", "Access-Control-Request-Headers": "content-type"})
    except Exception as e:
        st2, h2 = repr(e)[:80], {}
    print(f"   CORS GET {st} ACAO {h.get('access-control-allow-origin')!r} | OPTIONS {st2} ACAO {h2.get('access-control-allow-origin')!r} methods {h2.get('access-control-allow-methods')!r}")

def meta(url, label, fields_full=True):
    t = time.time()
    d, h = get(url, {"f": "json"})
    if "error" in d:
        print(f"{label}: body error {redact(json.dumps(d['error']))}"); return d
    e = d.get("editingInfo") or {}
    oidt = [f["name"] for f in d.get("fields") or [] if f["type"] == "esriFieldTypeOID"]
    sr = (d.get("extent") or {}).get("spatialReference", {}) or d.get("sourceSpatialReference") or {}
    print(f"{label}: name {d.get('name')!r} | objectIdField {d.get('objectIdField')!r} | OID-typed {oidt} | {d.get('geometryType')} | maxRecordCount {d.get('maxRecordCount')} | capabilities {d.get('capabilities')} | wkid {sr.get('latestWkid') or sr.get('wkid')}  ({time.time()-t:.2f}s)")
    print(f"   lastEditDate {iso(e.get('lastEditDate'))} | dataLastEditDate {iso(e.get('dataLastEditDate'))} | schemaLastEditDate {iso(e.get('schemaLastEditDate'))}")
    if d.get("copyrightText"): print(f"   copyrightText {redact(d.get('copyrightText'))[:200]!r}")
    fl = d.get("fields") or []
    s = ", ".join(f"{f['name']}:{f['type'].replace('esriFieldType','')}" for f in fl)
    print(f"   fields ({len(fl)}): " + (s if fields_full or len(s) < 900 else s[:900] + " …"))
    print(f"   ACAO {h.get('access-control-allow-origin')!r}")
    return d

def counts(url, where="1=1"):
    c = count(url, where)
    ids = q(url, where=where, returnIdsOnly="true")
    n = len(ids.get("objectIds") or []) if "error" not in ids else ids["error"]
    print(f"   count where {where!r}: {c} | returnIdsOnly len {n} objectIdFieldName {ids.get('objectIdFieldName')!r}")
    return c

def pagesize(url, where="1=1"):
    d = q(url, where=where, outFields="*", returnGeometry="false", resultRecordCount="5000")
    print(f"   page (resultRecordCount=5000, no geom): {len(d.get('features', [])) if 'error' not in d else d['error']} exceededTransferLimit {d.get('exceededTransferLimit')}")

def item(itemid):
    d, _ = get(f"https://www.arcgis.com/sharing/rest/content/items/{itemid}", {"f": "json"})
    if "error" in d: print(f"   item {itemid}: {d['error']}"); return d
    lic = re.sub("<[^>]+>", " ", d.get("licenseInfo") or "").strip()
    print(f"   item {itemid} {d.get('title')!r} owner {redact(d.get('owner'))} access {d.get('access')} modified {iso(d.get('modified'))}")
    print(f"   licenseInfo {redact(lic)[:260]!r}{' …' if len(lic) > 260 else ''} | accessInformation {redact(d.get('accessInformation'))[:160]!r}")
    return d

def section(t): print(f"\n### {t}  {now()}", flush=True)

def timed(fn, *a, **k):
    t = time.time(); r = fn(*a, **k); return r, time.time() - t

which = sys.argv[1] if len(sys.argv) > 1 else "all"
if which != "none": sys.stdout.reconfigure(encoding="utf-8")

# ---------------------------------------------------------------- liveness
if which in ("liveness",):
    section("LIVENESS · FIRIS combo / WFIGS CA / WWA /1")
    d, _ = get(FIRIS, {"f": "json"}); e = d.get("editingInfo") or {}
    print(f" {now()} FIRIS  count {count(FIRIS)} | Active {count(FIRIS, "displayStatus='Active'")} | dataLastEditDate {iso(e.get('dataLastEditDate'))} | max poly_DateCurrent {iso(stat(FIRIS, 'poly_DateCurrent', 'max'))}")
    d, _ = get(WFIGS, {"f": "json"}); e = d.get("editingInfo") or {}
    print(f" {now()} WFIGS  CA {count(WFIGS, "attr_POOState='US-CA'")} / ALL {count(WFIGS)} | dataLastEditDate {iso(e.get('dataLastEditDate'))} | max poly_DateCurrent(CA) {iso(stat(WFIGS, 'poly_DateCurrent', 'max', "attr_POOState='US-CA'"))}")
    env = json.dumps({"xmin": -124.5, "ymin": 32.5, "xmax": -114.1, "ymax": 42.0, "spatialReference": {"wkid": 4326}})
    c = count(WWA1); cca = count(WWA1, geometry=env, geometryType="esriGeometryEnvelope", inSR="4326", spatialRel="esriSpatialRelIntersects")
    if isinstance(cca, dict):
        print(f" {now()} WWA/1  CA-bbox error -> {cca}; retry in 15 s"); time.sleep(15)
        c = count(WWA1); cca = count(WWA1, geometry=env, geometryType="esriGeometryEnvelope", inSR="4326", spatialRel="esriSpatialRelIntersects")
    print(f" {now()} WWA/1  count {c} | CA-bbox {cca} | max idp_ingestdate {iso(stat(WWA1, 'idp_ingestdate', 'max'))} (no editingInfo on MapServer)")

# ---------------------------------------------------------------- hazards
if which in ("all", "hazards"):
    section("H1 · Cal OES 100_Year_Floodplain/4")
    meta(FLD100, "100yr", False); counts(FLD100); pagesize(FLD100); cors(FLD100); item("d6742bb6fd674d18a5d4afb46f15971f")
    section("H2 · Cal OES 500_Year_Floodplain/5")
    meta(FLD500, "500yr", False); counts(FLD500); print(f"   FLD_ZONE='X' count {count(FLD500, "FLD_ZONE='X'")} of {count(FLD500)} total"); pagesize(FLD500); cors(FLD500)
    section("H3 · CA GIO Fault_Lines/4 (AP Earthquake Fault Zones)")
    meta(APEFZ, "APEFZ"); counts(APEFZ); pagesize(APEFZ); cors(APEFZ)
    section("H4 · CA GIO Liquefaction/0")
    meta(LIQ, "LIQ"); counts(LIQ); pagesize(LIQ); cors(LIQ)
    section("H5 · CGS IW_Tsunami_Hazard_Area/0")
    meta(TSU, "TSU"); counts(TSU); pagesize(TSU); print(f"   groupby Evacuate {grp(TSU, 'Evacuate')}"); cors(TSU)

# ---------------------------------------------------------------- footprints
if which in ("all", "footprints"):
    section("F1 · CAL FIRE FIRIS + WFIGS combo perimeters /0")
    meta(FIRIS, "FIRIS"); counts(FIRIS); pagesize(FIRIS)
    print(f"   groupby displayStatus {grp(FIRIS, 'displayStatus')}")
    print(f"   groupby source (Active) {grp(FIRIS, 'source', "displayStatus='Active'")}")
    print(f"   max poly_DateCurrent {iso(stat(FIRIS, 'poly_DateCurrent', 'max'))} | min {iso(stat(FIRIS, 'poly_DateCurrent', 'min'))}")
    print(f"   incident_name IS NULL: {count(FIRIS, 'incident_name IS NULL')} (Active: {count(FIRIS, "incident_name IS NULL AND displayStatus='Active'")})")
    act, _ = feats(FIRIS, "displayStatus='Active'", "OBJECTID,incident_name,source,poly_DateCurrent,area_acres", returnGeometry="false")
    newest = {}
    for f in act:
        a = f["attributes"]; k = (a["incident_name"], a["source"])
        if k not in newest or (a["poly_DateCurrent"] or 0) > (newest[k]["poly_DateCurrent"] or 0): newest[k] = a
    named = {k: v for k, v in newest.items() if k[0]}
    print(f"   Active rows {len(act)} -> distinct (incident_name, source) {len(newest)} (named {len(named)}, null-name keys {len(newest)-len(named)}) | distinct incident_name {len({k[0] for k in named})}")
    for a in sorted(named.values(), key=lambda a: -(a["area_acres"] or 0))[:12]:
        print(f"     {a['incident_name']!r:22} {a['source']!r:30} {iso(a['poly_DateCurrent'])} {a['area_acres']} ac OID {a['OBJECTID']}")
    print(f"     … ({max(0, len(named)-12)} more)")
    d = q(FIRIS, where="incident_name='zzzz_no_such_fire'", outFields="*")
    print(f"   empty-state -> {json.dumps({k: d.get(k) for k in ('objectIdFieldName', 'features')})}")
    cors(FIRIS)
    section("F2 · WFIGS Interagency Perimeters Current — attr_POOState='US-CA'")
    meta(WFIGS, "WFIGS", False); counts(WFIGS, "attr_POOState='US-CA'"); counts(WFIGS)
    fw, _ = feats(WFIGS, "attr_POOState='US-CA'", "poly_IncidentName,poly_GISAcres,poly_DateCurrent,attr_IncidentTypeCategory", returnGeometry="false")
    for f in sorted(fw, key=lambda f: -(f["attributes"]["poly_GISAcres"] or 0)):
        a = f["attributes"]; print(f"     {a['poly_IncidentName']!r:20} {a['poly_GISAcres']} ac {iso(a['poly_DateCurrent'])} {a['attr_IncidentTypeCategory']}")
    cors(WFIGS)
    section("F3 · NWS WWA watch_warn_adv/MapServer/1 — CA bbox (envelope, POST)")
    meta(WWA1, "WWA/1", False)
    env = json.dumps({"xmin": -124.5, "ymin": 32.5, "xmax": -114.1, "ymax": 42.0, "spatialReference": {"wkid": 4326}})
    gp = dict(geometry=env, geometryType="esriGeometryEnvelope", inSR="4326", spatialRel="esriSpatialRelIntersects")
    print(f"   count all {count(WWA1)} | CA-bbox {count(WWA1, **gp)}")
    ids = q(WWA1, where="1=1", returnIdsOnly="true", **gp); print(f"   CA-bbox ids len {len(ids.get('objectIds') or [])} objectIdFieldName {ids.get('objectIdFieldName')!r}")
    fw, _ = feats(WWA1, "1=1", "prod_type,wfo,cap_id", returnGeometry="false", **gp)
    print(f"   CA-bbox prod_type {collections.Counter(f['attributes']['prod_type'] for f in fw).most_common()}")
    cors(WWA1)
    section("F4 · CAL FIRE California_Combined_Statewide_Evacuation_Public_View /0 (services5)")
    meta(EVAC, "EVAC", False); counts(EVAC); pagesize(EVAC)
    print(f"   groupby zone_status {grp(EVAC, 'zone_status')}")
    print(f"   groupby county_name {grp(EVAC, 'county_name')}")
    print(f"   max last_updated {iso(stat(EVAC, 'last_updated', 'max'))}")
    cors(EVAC); item("38ad47533c2f41e2a7b65d2934b47d6b")

# ---------------------------------------------------------------- exposure
if which in ("all", "exposure"):
    section("E1 · USA_Structures_View/0")
    meta(STRUCT, "STRUCT", False)
    r, t = timed(count, STRUCT, "STATE_FIPS='06'"); print(f"   count STATE_FIPS='06' {r} ({t:.2f}s)")
    r, t = timed(count, STRUCT, "PROP_ST='CA'"); print(f"   count PROP_ST='CA' {r} ({t:.2f}s)")
    r, t = timed(count, STRUCT, "PROP_ST='California'"); print(f"   count PROP_ST='California' {r} ({t:.2f}s)")
    ids = q(STRUCT, where="STATE_FIPS='06' AND PROP_CNTY='Alpine'", returnIdsOnly="true"); print(f"   ids (Alpine) len {len(ids.get('objectIds') or [])} objectIdFieldName {ids.get('objectIdFieldName')!r}")
    pagesize(STRUCT, "STATE_FIPS='06' AND PROP_CNTY='Alpine'")
    cors(STRUCT)
    section("E2 · NRI census tracts /0")
    meta(NRI, "NRI", False); counts(NRI, "STATEABBRV='CA'"); pagesize(NRI, "STATEABBRV='CA'")
    print(f"   NRI_VER distinct (CA) {grp(NRI, 'NRI_VER', "STATEABBRV='CA'")}")
    print(f"   sum POPULATION (CA) {stat(NRI, 'POPULATION', 'sum', "STATEABBRV='CA'")}")
    cors(NRI)
    for u, lab in ((SVI_CDC, "CDC SVI 2022 /2"), (SVI_OES, "Cal OES CA_SVI_2022_tract/0")):
        section(f"E3 · {lab}")
        meta(u, lab, False); counts(u, "ST='06'")
        print(f"   RPL_THEMES<0 (ST='06') {count(u, "ST='06' AND RPL_THEMES<0")}")
        cors(u)
    section("E4 · HCAI Current_Healthcare_Facility_Listing/0")
    meta(HCAI, "HCAI", False); counts(HCAI)
    gac = "LICENSE_CATEGORY_DESC='General Acute Care Hospital' AND FACILITY_STATUS_DESC='Open'"
    print(f"   open GAC {count(HCAI, gac)} | open GAC with LATITUDE<>0 {count(HCAI, gac + ' AND LATITUDE<>0')} | LATITUDE=0 rows (all) {count(HCAI, 'LATITUDE=0')}")
    cors(HCAI)
    section("E5 · CAL FIRE Facilities public view/0")
    meta(FAC, "FAC", False); counts(FAC)
    print(f"   Active {count(FAC, "FACILITY_STATUS='Active'")} | TYPE LIKE 'FS%' Active {count(FAC, "TYPE LIKE 'FS%' AND FACILITY_STATUS='Active'")}")
    cors(FAC)

# ---------------------------------------------------------------- gated
if which in ("all", "gated"):
    section("G · gated re-tests")
    for lab, u in (("FEMA NFHL /28", NFHL), ("Cal OES Hospitals", OESHOSP)):
        t = time.time()
        try:
            st, h, b = get(u, raw=True, timeout=30, extra={"Accept": "text/html,application/json", "Referer": "https://msc.fema.gov/portal/home"})
            print(f" {now()} {lab} -> HTTP {st} t={time.time()-t:.2f}s ACAO {h.get('access-control-allow-origin')!r} body {b[:130]!r}")
        except Exception as e:
            print(f" {now()} {lab} -> status None t={time.time()-t:.2f}s {e!r}"[:300])

def grp_or_count(url, field, where="1=1"):
    g = grp(url, field, where)
    if isinstance(g, dict):
        d = q(url, where=where, outFields=field, returnDistinctValues="true", returnGeometry="false")
        vals = [f["attributes"][field] for f in d.get("features", [])]
        return f"groupBy -> {g}; returnDistinctValues -> " + str([(v, count(url, f"{field}='{v}'" if v is not None else f"{field} IS NULL")) for v in vals])
    return g

# ---------------------------------------------------------------- schools
if which in ("all", "schools"):
    CSCD1 = CSCD + "/1"
    ORGD = "https://services3.arcgis.com/i2dkYWmb4wHvYPda/arcgis/rest/services/cde_school_public/FeatureServer/0"
    cands = [
        ("S1 · CDE 'California Public Schools 2025-26' SchoolSites2526/0", CDE, "0cab44bcfd9a44eb88197147e4d37e8b", "Status", ["Year", "SchoolType", "SchoolLevel", "FundingType"], "OpenDate", None),
        ("S2 · Cal OES CaliforniaPublicSchools/0 (old recipe candidate)", OES_PUBSCH, "be40deef3e9f4c39a51248bdf690f10e", "USER_StatusType", ["Status", "USER_EdOpsName"], "USER_LastUpDate", "USER_AdmEmail1"),
        ("S3 · CA GIO Society/California_Schools/MapServer/0 'Public Schools'", GIO_SCH + "/0", None, "StatusType", ["EdOpsName"], "LastUpdate", "AdmEmail1"),
        ("S4 · CSCD 2025 /1 School_Centroids", CSCD1, "2e8960604b7143828c1c01a724c67960", "Status", ["Ed_Type", "Level_", "Pb_Prv_BIE", "Stacked"], None, None),
        ("S5 · orgData 'Schools - Public' cde_school_public/0 (AGOL search hit)", ORGD, "d8db4bac652a40e5b68a79ac4fd1ec73", "statustype", ["county"], None, "admemail"),
    ]
    for lab, u, it, st, more, tf, pii in cands:
        section(lab)
        m = meta(u, lab.split(" ")[0], False)
        if "error" in m: continue
        counts(u); pagesize(u)
        print(f"   group {st}: {grp_or_count(u, st)}")
        for f in more:
            print(f"   group {f}: {grp_or_count(u, f)}")
        if tf: print(f"   {tf} max {iso(stat(u, tf, 'max')) if 'date' in tf.lower() else stat(u, tf, 'max')}")
        if pii: print(f"   PII: {pii} IS NOT NULL -> {count(u, pii + ' IS NOT NULL')} rows carry an administrator e-mail (values not printed)")
        d = q(u, where="1=1", returnExtentOnly="true", outSR="4326"); print(f"   extent 4326 {json.dumps(d.get('extent') or d.get('error'))[:200]}")
        cors(u)
        if it: item(it)
    section("S6 · gated Cal OES school services")
    for nm in ("CA_Schools", "Schools", "CaliforniaPrivateSchools"):
        u = f"https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/{nm}/FeatureServer"
        d, h = get(u, {"f": "json"}); print(f"   {nm}: {json.dumps(d.get('error')) if 'error' in d else [(l['id'], l['name']) for l in d.get('layers', [])]} ACAO {h.get('access-control-allow-origin')!r}")
    section("S7 · CDE open-school filter on the chosen layer")
    print(f"   Status='Active' {count(CDE, "Status='Active'")} of {count(CDE)} | Latitude=0 or NULL {count(CDE, 'Latitude=0 OR Latitude IS NULL')} | EnrollTotal>0 {count(CDE, 'EnrollTotal>0')} | Virtual groups {grp(CDE, 'Virtual')}")
    print(f"   sample {json.dumps(feats(CDE, "Status='Active'", 'CDSCode,SchoolName,SchoolType,SchoolLevel,Status,Year,EnrollTotal,CountyName', returnGeometry='false', resultRecordCount='2')[0])}")

# ---------------------------------------------------------------- roads
if which in ("all", "roads"):
    for lab, u, it, gfs in (("R1 · Caltrans SHN_Lines/0 (State Highway Network)", SHN, "c560ab5abb2c489f9110a711618a09ba", ["RouteType", "District", "Direction", "AlignCode"]),
                            ("R2 · Caltrans CRS_Functional_Classification/0 (all public roads, FHWA F_System)", CRSFC, "d32d291e47dc4ebbbd4d4699ca753a49", ["F_System", "Caltrans_District"]),
                            ("R3 · Caltrans All_Roads/0 (LRS network, no class)", ALLRD, "93d1cf08155c4999893318ea33025ec8", [])):
        section(lab)
        meta(u, lab.split(" ")[0]); r, t = timed(counts, u); pagesize(u)
        for g in gfs: print(f"   group {g}: {grp_or_count(u, g)}")
        if u == SHN:
            print(f"   distinct Route {len(q(u, where='1=1', outFields='Route', returnDistinctValues='true', returnGeometry='false').get('features', []))}")
            print(f"   sample {json.dumps(feats(u, '1=1', 'Route,RouteS,County,District,RouteType,Direction,bPM,ePM', returnGeometry='false', resultRecordCount='2')[0])}")
        if u == CRSFC:
            print(f"   sample {json.dumps(feats(u, '1=1', 'RouteID,F_System,County_label', returnGeometry='false', resultRecordCount='3')[0])}")
            print(f"   F_System IS NULL {count(u, 'F_System IS NULL')}")
        if u == ALLRD:
            print(f"   max LastEditedDate {iso(stat(u, 'LastEditedDate', 'max'))} | max LRSFromDate {iso(stat(u, 'LRSFromDate', 'max'))} | LRSToDate IS NULL {count(u, 'LRSToDate IS NULL')}")
        d = q(u, where="1=1", returnExtentOnly="true", outSR="4326"); print(f"   extent 4326 {json.dumps(d.get('extent') or d.get('error'))[:200]}")
        cors(u); item(it)
```

```python
import json, sys, time, math
sys.argv = ["x", "none"]
exec(open("probe.py", encoding="utf-8").read())
sys.stdout.reconfigure(encoding="utf-8")
from shapely.geometry import Polygon, MultiPolygon, Point, LineString, MultiLineString, box
from shapely.geometry.polygon import orient
from shapely.ops import transform, unary_union
from shapely.validation import make_valid
import pyproj

TO = pyproj.Transformer.from_crs(4326, 3310, always_xy=True).transform
FROM = pyproj.Transformer.from_crs(3310, 4326, always_xy=True).transform
GAC = "LICENSE_CATEGORY_DESC='General Acute Care Hospital' AND FACILITY_STATUS_DESC='Open' AND LATITUDE<>0"

def polys_only(g):
    if g.geom_type == "Polygon": return g
    if g.geom_type == "MultiPolygon": return g
    return unary_union([p for p in getattr(g, "geoms", []) if p.geom_type in ("Polygon", "MultiPolygon")])

def esri_to_shape(rings):
    shells, holes = [], []
    for r in rings:
        if len(r) < 4: continue
        lr = Polygon(r)
        (holes if lr.exterior.is_ccw else shells).append(r)   # Esri: outer rings clockwise, holes counter-clockwise
    out = []
    for s in shells:
        sp = Polygon(s); hs = [h for h in holes if sp.contains(Point(h[0]))]
        out.append(make_valid(Polygon(s, hs)))
    return polys_only(make_valid(unary_union(out)))

def shape_to_esri(g):
    polys = [g] if g.geom_type == "Polygon" else list(g.geoms)
    rings = []
    for p in polys:
        p = orient(p, sign=-1.0)                      # exterior clockwise for Esri
        rings.append([list(c) for c in p.exterior.coords])
        rings += [[list(c) for c in i.coords] for i in p.interiors]
    return json.dumps({"rings": rings, "spatialReference": {"wkid": 4326}})

def nverts(g):
    polys = [g] if g.geom_type == "Polygon" else list(g.geoms)
    return sum(len(p.exterior.coords) + sum(len(i.coords) for i in p.interiors) for p in polys)

def tq(url, **p):
    t = time.time(); d = q(url, **p); return d, time.time() - t

def sig2(x):
    if x <= 0: return 0
    return int(round(x, 1 - int(math.floor(math.log10(abs(x))))))

def run(label, g4326):
    R = {}
    G = shape_to_esri(g4326)
    gp = dict(geometry=G, geometryType="esriGeometryPolygon", inSR="4326", spatialRel="esriSpatialRelIntersects")
    g3310 = transform(TO, g4326)
    print(f"\n######## ZONE {label}  {now()}")
    print(f"   zone area (EPSG:3310) {g3310.area/1e6:.3f} km² = {g3310.area/4046.8564224:.1f} acres | parts {1 if g4326.geom_type=='Polygon' else len(g4326.geoms)} | vertices {nverts(g4326)} | POST body geometry {len(G)} chars | bounds {tuple(round(b, 4) for b in g4326.bounds)}")
    # ---------------- structures
    section(f"{label} · Structures (USA_Structures_View, STATE_FIPS='06', server-side intersects)")
    d, t = tq(STRUCT, where="STATE_FIPS='06'", returnCountOnly="true", **gp); print(f"   returnCountOnly -> {d} ({t:.2f}s)")
    R["struct_n"] = d.get("count")
    d, t = tq(STRUCT, where="STATE_FIPS='06'", returnIdsOnly="true", **gp); print(f"   returnIdsOnly -> len {len(d.get('objectIds') or [])} objectIdFieldName {d.get('objectIdFieldName')!r} ({t:.2f}s)")
    st = json.dumps([{"statisticType": "count", "onStatisticField": "OBJECTID", "outStatisticFieldName": "n"}])
    d, t = tq(STRUCT, where="STATE_FIPS='06'", groupByFieldsForStatistics="OCC_CLS", outStatistics=st, **gp)
    if "error" in d:
        print(f"   groupBy OCC_CLS -> ERROR {d['error']} ({t:.2f}s) — falling back to ids + attribute pages")
        fs, _ = allfeats(STRUCT, "STATE_FIPS='06'", "OCC_CLS,PRIM_OCC,IMAGE_DATE,POP_MEDIAN", page=1000, returnGeometry="false", **gp)
        occ = collections.Counter(f["attributes"]["OCC_CLS"] for f in fs); R["occ"] = dict(occ)
        print(f"   METHOD client-side over {len(fs)} rows: OCC_CLS {occ.most_common()}")
    else:
        occ = {f["attributes"]["OCC_CLS"]: f["attributes"]["n"] for f in d["features"]}; R["occ"] = occ
        print(f"   METHOD server-side outStatistics groupBy OCC_CLS ({t:.2f}s): {sorted(occ.items(), key=lambda x: -x[1])}  sum {sum(occ.values())}")
    d, t = tq(STRUCT, where="STATE_FIPS='06'", groupByFieldsForStatistics="OCC_CLS,PRIM_OCC", outStatistics=st, **gp)
    if "error" in d: print(f"   groupBy OCC_CLS,PRIM_OCC -> ERROR {d['error']} ({t:.2f}s)"); R["prim"] = {}
    else:
        rows = sorted(((f["attributes"]["OCC_CLS"], f["attributes"]["PRIM_OCC"], f["attributes"]["n"]) for f in d["features"]), key=lambda r: (str(r[0]), -r[2]))
        R["prim"] = {(a, b): n for a, b, n in rows}
        print(f"   groupBy OCC_CLS,PRIM_OCC ({t:.2f}s) — raw values for the ICS-209 Block 30 crosswalk:")
        for a, b, n in rows: print(f"      {a!r:16} | {b!r:36} | {n}")
    d, t = tq(STRUCT, where="STATE_FIPS='06'", outStatistics=json.dumps([{"statisticType": "min", "onStatisticField": "IMAGE_DATE", "outStatisticFieldName": "mn"}, {"statisticType": "max", "onStatisticField": "IMAGE_DATE", "outStatisticFieldName": "mx"}]), **gp)
    a = d["features"][0]["attributes"] if "features" in d and d["features"] else d
    print(f"   IMAGE_DATE min {iso(a.get('mn'))} max {iso(a.get('mx'))} ({t:.2f}s)")
    d, t = tq(STRUCT, where="STATE_FIPS='06' AND POP_MEDIAN IS NOT NULL", returnCountOnly="true", **gp); print(f"   POP_MEDIAN IS NOT NULL -> {d.get('count', d)} ({t:.2f}s)")
    # ---------------- people
    section(f"{label} · People ESTIMATE (NRI tracts, areal weighting in EPSG:3310, uniform density assumed)")
    d, t = tq(NRI, where="1=1", outFields="TRACTFIPS,POPULATION,NRI_VER", returnGeometry="true", outSR="4326", **gp)
    if "error" in d: print(f"   NRI intersect -> ERROR {d['error']}"); tracts = []
    else: tracts = d["features"]
    print(f"   NRI intersect -> {len(tracts)} tracts exceeded {d.get('exceededTransferLimit')} ({t:.2f}s)")
    tot = 0.0; part = 0; R["tracts"] = {}
    print("      TRACTFIPS   | POPULATION | share inside | contribution | NRI_VER")
    for f in sorted(tracts, key=lambda f: f["attributes"]["TRACTFIPS"]):
        a = f["attributes"]; tg = transform(TO, esri_to_shape(f["geometry"]["rings"]))
        share = tg.intersection(g3310).area / tg.area if tg.area else 0
        c = (a["POPULATION"] or 0) * share; tot += c; part += share < 0.999
        R["tracts"][a["TRACTFIPS"]] = (a["POPULATION"], share, c)
        print(f"      {a['TRACTFIPS']} | {a['POPULATION']:>10} | {share:12.6f} | {c:12.1f} | {a['NRI_VER']}")
    R["people_raw"] = tot; R["people"] = sig2(tot)
    print(f"   PEOPLE ESTIMATE raw {tot:.1f} -> 2 significant digits ≈ {sig2(tot):,} | tracts touched {len(tracts)} | tracts only partly inside {part}")
    # ---------------- SVI
    section(f"{label} · SVI 2022 (Cal OES CA_SVI_2022_tract, FIPS = NRI TRACTFIPS)")
    if tracts:
        fl = ",".join(f"'{k}'" for k in R["tracts"])
        d, t = tq(SVI_OES, where=f"FIPS IN ({fl})", outFields="FIPS,RPL_THEMES,E_TOTPOP,LOCATION", returnGeometry="false")
        sv = {f["attributes"]["FIPS"]: f["attributes"] for f in d.get("features", [])}
        print(f"   SVI rows {len(sv)} of {len(R['tracts'])} TRACTFIPS ({t:.2f}s)")
        for k in R["tracts"]:
            s = sv.get(k); print(f"      {k} | RPL_THEMES {s['RPL_THEMES'] if s else 'NO MATCH'} | E_TOTPOP {s['E_TOTPOP'] if s else ''} | NRI POPULATION {R['tracts'][k][0]} | {s['LOCATION'] if s else ''}")
        sup = [k for k, s in sv.items() if s["RPL_THEMES"] is not None and s["RPL_THEMES"] < 0]
        print(f"   suppressed (-999) {len(sup)} {sup} | unmatched {[k for k in R['tracts'] if k not in sv]}")
        R["svi"] = {k: s["RPL_THEMES"] for k, s in sv.items()}
    # ---------------- assets
    bb = g4326.bounds
    env = dict(geometry=json.dumps({"xmin": bb[0], "ymin": bb[1], "xmax": bb[2], "ymax": bb[3], "spatialReference": {"wkid": 4326}}), geometryType="esriGeometryEnvelope", inSR="4326", spatialRel="esriSpatialRelIntersects")
    for key, lab, url, where, flds, namef in (("hosp", "Hospitals (HCAI open GAC, LATITUDE<>0)", HCAI, GAC, "FACILITY_NAME,ER_SERVICE_LEVEL_DESC,DBA_CITY", "FACILITY_NAME"),
                                         ("fac", "CAL FIRE facilities (FACILITY_STATUS='Active')", FAC, "FACILITY_STATUS='Active'", "NAME,TYPE,UNIT", "NAME"),
                                         ("sch", "Schools (CDE SchoolSites2526, Status='Active')", CDE, "Status='Active'", "SchoolName,SchoolType,Virtual,EnrollTotal,CDSCode", "SchoolName")):
        section(f"{label} · {lab}")
        d, t = tq(url, where=where, outFields=flds, returnGeometry="true", outSR="4326", **gp)
        srv = d.get("features", []) if "error" not in d else []
        print(f"   server intersects -> {len(srv)} {'ERROR ' + str(d['error']) if 'error' in d else ''} ({t:.2f}s)")
        for f in srv: print(f"      {json.dumps(f['attributes'], ensure_ascii=False)}")
        d2, t2 = tq(url, where=where, outFields=flds, returnGeometry="true", outSR="4326", **env)
        cli = [f for f in d2.get("features", []) if g4326.contains(Point(f["geometry"]["x"], f["geometry"]["y"]))]
        print(f"   client cross-check (server bbox {len(d2.get('features', []))} candidates -> shapely contains) -> {len(cli)} ({t2:.2f}s) | names agree: {sorted(f['attributes'][namef] for f in srv) == sorted(f['attributes'][namef] for f in cli)}")
        R[key] = sorted(f["attributes"][namef] for f in srv)
    # ---------------- roads
    section(f"{label} · Roads — Caltrans SHN_Lines clipped in EPSG:3310")
    d, t = tq(SHN, where="1=1", outFields="Route,RouteS,RouteType,Direction,AlignCode,County", returnGeometry="true", outSR="4326", **gp)
    rows = d.get("features", []) if "error" not in d else []
    print(f"   SHN intersects -> {len(rows)} line rows ({t:.2f}s) {'ERROR ' + str(d['error']) if 'error' in d else ''}")
    byr = collections.defaultdict(float)
    for f in rows:
        a = f["attributes"]; ln = MultiLineString([p for p in f["geometry"]["paths"] if len(p) >= 2])
        L = transform(TO, ln).intersection(g3310).length / 1000
        byr[(a["RouteS"], a["RouteType"], a["Direction"], a["AlignCode"])] += L
    routes = collections.defaultdict(dict)
    for (r, ty, di, al), L in sorted(byr.items()): print(f"      Route {r:>5} {ty:10} {di} {al:18} {L:8.3f} km"); routes[(r, ty)][di] = routes[(r, ty)].get(di, 0) + L
    R["shn"] = {}
    for (r, ty), dd in routes.items():
        R["shn"][r] = sum(dd.values()) / max(1, len(dd))
        print(f"   Route {r} ({ty}): per-direction {{{', '.join(f'{k} {v:.3f}' for k, v in dd.items())}}} -> route-km (mean of directions) {R['shn'][r]:.3f}")
    print(f"   SHN total route-km {sum(R['shn'].values()):.3f} | carriageway-km (both directions summed) {sum(byr.values()):.3f}")
    section(f"{label} · Roads — Caltrans CRS_Functional_Classification (all public roads) by F_System, clipped in EPSG:3310")
    d, t = tq(CRSFC, where="1=1", returnCountOnly="true", **gp); print(f"   count intersects {d.get('count', d)} ({t:.2f}s)")
    t = time.time(); fs, oid = allfeats(CRSFC, "1=1", "F_System,RouteID", page=1000, outSR="4326", returnGeometry="true", **gp)
    fc = collections.defaultdict(float)
    for f in fs:
        ln = MultiLineString([p for p in f["geometry"]["paths"] if len(p) >= 2])
        fc[f["attributes"]["F_System"]] += transform(TO, ln).intersection(g3310).length / 1000
    R["fc"] = dict(fc)
    print(f"   paged {len(fs)} rows via ids ({oid}) ({time.time()-t:.2f}s): " + " · ".join(f"F{k} {v:.2f} km" for k, v in sorted(fc.items())) + f" | total {sum(fc.values()):.2f} km")
    return R

# ---------------------------------------------------------------- choose the zone
section("ZONE SELECTION · FIRIS combo, displayStatus='Active'")
act, _ = feats(FIRIS, "displayStatus='Active'", "OBJECTID,incident_name,source,poly_DateCurrent,area_acres,displayStatus", outSR="4326")
newest = {}
for f in act:
    a = f["attributes"]; k = ((a["incident_name"] or "").upper(), a["source"])
    if k not in newest or (a["poly_DateCurrent"] or 0) > (newest[k]["attributes"]["poly_DateCurrent"] or 0): newest[k] = f
print(f"   Active rows {len(act)} | newest per (UPPER(incident_name), source) {len(newest)} | distinct UPPER(incident_name) {len({k[0] for k in newest})}: {sorted({k[0] for k in newest})}")
big = max(newest.values(), key=lambda f: f["attributes"]["area_acres"] or 0)
inc = (big["attributes"]["incident_name"] or "").upper()
print(f"   largest newest-per-key perimeter: {big['attributes']['incident_name']!r} / {big['attributes']['source']!r} {big['attributes']['area_acres']} ac {iso(big['attributes']['poly_DateCurrent'])}")
allv = [f for f in act if (f["attributes"]["incident_name"] or "").upper() == inc]
for f in sorted(allv, key=lambda f: -(f["attributes"]["poly_DateCurrent"] or 0)):
    a = f["attributes"]; print(f"      {inc} version OID {a['OBJECTID']} {a['source']!r:30} {iso(a['poly_DateCurrent'])} {a['area_acres']} ac")
inact = q(FIRIS, where=f"UPPER(incident_name)='{inc}' AND displayStatus='Inactive'", outStatistics=json.dumps([{"statisticType": "max", "onStatisticField": "poly_DateCurrent", "outStatisticFieldName": "mx"}, {"statisticType": "count", "onStatisticField": "OBJECTID", "outStatisticFieldName": "n"}]))
print(f"   Inactive {inc} rows: {inact.get('features', [{}])[0].get('attributes') if 'features' in inact else inact}")
zf = max(allv, key=lambda f: f["attributes"]["poly_DateCurrent"] or 0)
za = zf["attributes"]
A = esri_to_shape(zf["geometry"]["rings"])
print(f"   ZONE A = newest Active version of {inc}: OID {za['OBJECTID']} | incident_name {za['incident_name']!r} | source {za['source']!r} | poly_DateCurrent {iso(za['poly_DateCurrent'])} | area_acres (record) {za['area_acres']}")
print(f"   age of the perimeter at probe time: {(time.time()*1000 - za['poly_DateCurrent'])/86400000:.1f} days")
B = polys_only(make_valid(transform(FROM, transform(TO, A).buffer(1000, quad_segs=16))))
print(f"   ZONE B = Zone A buffered 1,000 m straight-line in EPSG:3310 (shapely buffer, quad_segs 16)")

RA = run("A (perimeter)", A)
RB = run("B (perimeter + 1 km)", B)

section("CHANGE A -> B")
print(f"   structures {RA['struct_n']} -> {RB['struct_n']} (+{RB['struct_n'] - RA['struct_n']})")
for k in sorted(set(RA["occ"]) | set(RB["occ"]), key=str): print(f"      OCC_CLS {k!r:16} {RA['occ'].get(k, 0):>6} -> {RB['occ'].get(k, 0):>6} (+{RB['occ'].get(k, 0) - RA['occ'].get(k, 0)})")
for k in sorted(set(RA["prim"]) | set(RB["prim"]), key=str):
    if RA["prim"].get(k, 0) != RB["prim"].get(k, 0): print(f"      PRIM_OCC {k!r:56} +{RB['prim'].get(k, 0) - RA['prim'].get(k, 0)}")
print(f"   people estimate {RA['people']:,} -> {RB['people']:,} (raw {RA['people_raw']:.1f} -> {RB['people_raw']:.1f}, +{RB['people_raw'] - RA['people_raw']:.1f}) | tracts {len(RA['tracts'])} -> {len(RB['tracts'])} new {sorted(set(RB['tracts']) - set(RA['tracts']))}")
for k, lab in (("hosp", "hospitals"), ("fac", "CAL FIRE facilities"), ("sch", "schools")):
    print(f"   {lab}: {len(RA[k])} -> {len(RB[k])} | added {sorted(set(RB[k]) - set(RA[k]))}")
print(f"   SHN route-km {sum(RA['shn'].values()):.3f} -> {sum(RB['shn'].values()):.3f} (+{sum(RB['shn'].values()) - sum(RA['shn'].values()):.3f}) | by route: " + ", ".join(f"{r} +{RB['shn'].get(r, 0) - RA['shn'].get(r, 0):.3f}" for r in sorted(set(RA['shn']) | set(RB['shn']))))
print(f"   all public roads km {sum(RA['fc'].values()):.2f} -> {sum(RB['fc'].values()):.2f} (+{sum(RB['fc'].values()) - sum(RA['fc'].values()):.2f}) | by F_System: " + ", ".join(f"F{k} +{RB['fc'].get(k, 0) - RA['fc'].get(k, 0):.2f}" for k in sorted(set(RA['fc']) | set(RB['fc']))))

E = box(-126.0, 36.0, -125.9, 36.1)
section("EMPTY ZONE · Pacific box (-126.0, 36.0, -125.9, 36.1) — raw returns")
gpE = dict(geometry=shape_to_esri(E), geometryType="esriGeometryPolygon", inSR="4326", spatialRel="esriSpatialRelIntersects")
st = json.dumps([{"statisticType": "count", "onStatisticField": "OBJECTID", "outStatisticFieldName": "n"}])
for lab, url, p in (("STRUCT count", STRUCT, dict(where="STATE_FIPS='06'", returnCountOnly="true")),
                    ("STRUCT ids", STRUCT, dict(where="STATE_FIPS='06'", returnIdsOnly="true")),
                    ("STRUCT groupBy OCC_CLS", STRUCT, dict(where="STATE_FIPS='06'", groupByFieldsForStatistics="OCC_CLS", outStatistics=st)),
                    ("STRUCT min/max IMAGE_DATE", STRUCT, dict(where="STATE_FIPS='06'", outStatistics=json.dumps([{"statisticType": "max", "onStatisticField": "IMAGE_DATE", "outStatisticFieldName": "mx"}]))),
                    ("NRI tracts", NRI, dict(where="1=1", outFields="TRACTFIPS,POPULATION", returnGeometry="false")),
                    ("HCAI GAC", HCAI, dict(where=GAC, outFields="FACILITY_NAME", returnGeometry="false")),
                    ("CAL FIRE FAC", FAC, dict(where="FACILITY_STATUS='Active'", outFields="NAME", returnGeometry="false")),
                    ("CDE schools", CDE, dict(where="Status='Active'", outFields="SchoolName", returnGeometry="false")),
                    ("SHN", SHN, dict(where="1=1", outFields="Route", returnGeometry="false")),
                    ("CRS FC count", CRSFC, dict(where="1=1", returnCountOnly="true"))):
    d, t = tq(url, **p, **gpE)
    s = json.dumps(d); print(f"   {lab:26} ({t:.2f}s) -> {s[:300]}{' …' if len(s) > 300 else ''}")
print(f"-- done {now()}")
```

```python
# zones C (Paradise bbox, drawn-zone stand-in), D = C + 1 km, E = TIMBER A + 5 km; burn-scar check; combined OCC_CLS x PRIM_OCC table
import sys
src = open("zone.py", encoding="utf-8").read().split("# ---------------------------------------------------------------- choose the zone")[0]
exec(src)
HIST = "https://services1.arcgis.com/jUJYIo9tSA7EHvfZ/arcgis/rest/services/California_Historic_Fire_Perimeters/FeatureServer/0"

def buf(g, m): return polys_only(make_valid(transform(FROM, transform(TO, g).buffer(m, quad_segs=16))))
def gpar(g): return dict(geometry=shape_to_esri(g), geometryType="esriGeometryPolygon", inSR="4326", spatialRel="esriSpatialRelIntersects")
STAT = json.dumps([{"statisticType": "count", "onStatisticField": "OBJECTID", "outStatisticFieldName": "n"}])

def prim_only(g):
    d = q(STRUCT, where="STATE_FIPS='06'", groupByFieldsForStatistics="OCC_CLS,PRIM_OCC", outStatistics=STAT, **gpar(g))
    return {(f["attributes"]["OCC_CLS"], f["attributes"]["PRIM_OCC"]): f["attributes"]["n"] for f in d.get("features", [])}

def burn(label, g):
    section(f"BURN-SCAR · {label} · CAL FIRE California_Historic_Fire_Perimeters/0 with YEAR_ > year(max IMAGE_DATE in zone)")
    d, t = tq(STRUCT, where="STATE_FIPS='06'", outStatistics=json.dumps([{"statisticType": "max", "onStatisticField": "IMAGE_DATE", "outStatisticFieldName": "mx"}]), **gpar(g))
    mx = d["features"][0]["attributes"]["mx"]; y = int(iso(mx)[:4])
    print(f"   footprints max IMAGE_DATE {iso(mx)} -> imagery year {y} ({t:.2f}s)")
    d, t = tq(HIST, where=f"YEAR_ > {y}", outFields="OBJECTID,FIRE_NAME,YEAR_,ALARM_DATE,GIS_ACRES,IRWINID", returnGeometry="true", outSR="4326", **gpar(g))
    fs = d.get("features", []) if "error" not in d else []
    print(f"   perimeters intersecting zone with YEAR_ > {y}: {len(fs)} {'ERROR ' + str(d.get('error')) if 'error' in d else ''} ({t:.2f}s)")
    if not fs: return 0, 0
    parts = []
    for f in sorted(fs, key=lambda f: (f["attributes"]["YEAR_"] or 0, f["attributes"]["FIRE_NAME"] or "")):
        a = f["attributes"]; pg = esri_to_shape(f["geometry"]["rings"]); ins = pg.intersection(g)
        parts.append(ins)
        print(f"      FIRE_NAME {a['FIRE_NAME']!r} | YEAR_ {a['YEAR_']} | ALARM_DATE {iso(a['ALARM_DATE'])} | GIS_ACRES {a['GIS_ACRES']:.1f} | OID {a['OBJECTID']} | share of zone burned {transform(TO, ins).area / transform(TO, g).area:.4f}")
    P = polys_only(make_valid(unary_union(parts)))
    d, t = tq(STRUCT, where="STATE_FIPS='06'", returnCountOnly="true", **gpar(P)); srv = d.get("count", d)
    d2, t2 = tq(STRUCT, where="STATE_FIPS='06'", returnCountOnly="true", **gpar(g)); tot = d2.get("count")
    print(f"   SERVER: footprints intersecting (burn perimeters ∩ zone) {srv} of {tot} in zone ({t:.2f}s; geometry {nverts(P)} vertices)")
    fsx, _ = allfeats(STRUCT, "STATE_FIPS='06'", "LATITUDE,LONGITUDE", page=2000, returnGeometry="false", **gpar(g))
    cin = sum(1 for f in fsx if f["attributes"]["LONGITUDE"] is not None and P.contains(Point(f["attributes"]["LONGITUDE"], f["attributes"]["LATITUDE"])))
    print(f"   CLIENT: footprint LATITUDE/LONGITUDE points inside (burn perimeters ∩ zone) {cin} of {len(fsx)} fetched (centroid-in-polygon; server counts any footprint that touches)")
    return srv, tot

section("ZONE DEFINITIONS")
ZC = box(-121.65, 39.73, -121.55, 39.80)
ZD = buf(ZC, 1000)
a1479, _ = feats(FIRIS, "OBJECTID=1479", "OBJECTID,incident_name,source,poly_DateCurrent,area_acres", outSR="4326")
A = esri_to_shape(a1479[0]["geometry"]["rings"]); aa = a1479[0]["attributes"]
B = buf(A, 1000); ZE = buf(A, 5000)
print(f"   C = bbox (-121.65, 39.73, -121.55, 39.80) Paradise, Butte County (drawn-zone stand-in) | D = C + 1,000 m (EPSG:3310)")
print(f"   A = FIRIS OID {aa['OBJECTID']} {aa['incident_name']} {aa['source']} {iso(aa['poly_DateCurrent'])} {aa['area_acres']} ac | B = A + 1,000 m | E = A + 5,000 m")

RC = run("C (Paradise bbox)", ZC)
RD = run("D (C + 1 km)", ZD)
section("CHANGE C -> D")
print(f"   structures {RC['struct_n']} -> {RD['struct_n']} (+{RD['struct_n'] - RC['struct_n']})")
for k in sorted(set(RC["occ"]) | set(RD["occ"]), key=str): print(f"      OCC_CLS {k!r:18} {RC['occ'].get(k, 0):>6} -> {RD['occ'].get(k, 0):>6} (+{RD['occ'].get(k, 0) - RC['occ'].get(k, 0)})")
print(f"   people estimate {RC['people']:,} -> {RD['people']:,} (raw {RC['people_raw']:.1f} -> {RD['people_raw']:.1f}) | tracts {len(RC['tracts'])} -> {len(RD['tracts'])} new {sorted(set(RD['tracts']) - set(RC['tracts']))}")
for k, lab in (("hosp", "hospitals"), ("fac", "CAL FIRE facilities"), ("sch", "schools")):
    print(f"   {lab}: {len(RC[k])} -> {len(RD[k])} | added {sorted(set(RD[k]) - set(RC[k]))}")
print(f"   SHN route-km {sum(RC['shn'].values()):.3f} -> {sum(RD['shn'].values()):.3f} | by route: " + ", ".join(f"{r} {RC['shn'].get(r, 0):.3f}->{RD['shn'].get(r, 0):.3f}" for r in sorted(set(RC['shn']) | set(RD['shn']))))

burn("C (Paradise bbox)", ZC)
burn("A (TIMBER perimeter)", A)

RE = run("E (TIMBER A + 5 km)", ZE)
section("CHANGE B (+1 km) -> E (+5 km)")
PB = prim_only(B)
nB = sum(PB.values())
print(f"   structures {nB} -> {RE['struct_n']} (+{RE['struct_n'] - nB})")
for k in sorted(set(PB) | set(RE["prim"]), key=str):
    if PB.get(k, 0) != RE["prim"].get(k, 0): print(f"      {k!r:60} {PB.get(k, 0):>5} -> {RE['prim'].get(k, 0):>5} (+{RE['prim'].get(k, 0) - PB.get(k, 0)})")
print(f"   people estimate B 420 (raw 417.2, zone.py 14:00:34Z) -> E {RE['people']:,} (raw {RE['people_raw']:.1f})")
print(f"   assets in E: hospitals {RE['hosp']} | CAL FIRE {RE['fac']} | schools {RE['sch']} (B had 0 / 0 / 0)")

section("COMBINED OCC_CLS x PRIM_OCC across zones A-E (structures, STATE_FIPS='06')")
PA = prim_only(A)
cols = {"A": PA, "B": PB, "C": RC["prim"], "D": RD["prim"], "E": RE["prim"]}
keys = sorted(set().union(*[set(v) for v in cols.values()]), key=lambda k: (str(k[0]), str(k[1])))
print(f"   {'OCC_CLS':18} | {'PRIM_OCC':36} | " + " | ".join(f"{c:>5}" for c in cols))
for k in keys: print(f"   {str(k[0]):18} | {str(k[1]):36} | " + " | ".join(f"{cols[c].get(k, 0):>5}" for c in cols))
print(f"   {'TOTAL':18} | {'':36} | " + " | ".join(f"{sum(v.values()):>5}" for v in cols.values()) + f"   ({len(keys)} distinct pairs)")
print(f"-- done {now()}")
```

```python
# zones C (Paradise bbox, drawn-zone stand-in), D = C + 1 km, E = TIMBER A + 5 km; burn-scar check; combined OCC_CLS x PRIM_OCC table
import sys
src = open("zone.py", encoding="utf-8").read().split("# ---------------------------------------------------------------- choose the zone")[0]
exec(src)
HIST = "https://services1.arcgis.com/jUJYIo9tSA7EHvfZ/arcgis/rest/services/California_Historic_Fire_Perimeters/FeatureServer/0"

def buf(g, m): return polys_only(make_valid(transform(FROM, transform(TO, g).buffer(m, quad_segs=16))))
def gpar(g): return dict(geometry=shape_to_esri(g), geometryType="esriGeometryPolygon", inSR="4326", spatialRel="esriSpatialRelIntersects")
STAT = json.dumps([{"statisticType": "count", "onStatisticField": "OBJECTID", "outStatisticFieldName": "n"}])

def prim_only(g):
    d = q(STRUCT, where="STATE_FIPS='06'", groupByFieldsForStatistics="OCC_CLS,PRIM_OCC", outStatistics=STAT, **gpar(g))
    return {(f["attributes"]["OCC_CLS"], f["attributes"]["PRIM_OCC"]): f["attributes"]["n"] for f in d.get("features", [])}

def burn(label, g):
    section(f"BURN-SCAR · {label} · CAL FIRE California_Historic_Fire_Perimeters/0 with YEAR_ > year(max IMAGE_DATE in zone)")
    d, t = tq(STRUCT, where="STATE_FIPS='06'", outStatistics=json.dumps([{"statisticType": "max", "onStatisticField": "IMAGE_DATE", "outStatisticFieldName": "mx"}]), **gpar(g))
    mx = d["features"][0]["attributes"]["mx"]; y = int(iso(mx)[:4])
    print(f"   footprints max IMAGE_DATE {iso(mx)} -> imagery year {y} ({t:.2f}s)")
    d, t = tq(HIST, where=f"YEAR_ > {y}", outFields="OBJECTID,FIRE_NAME,YEAR_,ALARM_DATE,GIS_ACRES,IRWINID", returnGeometry="true", outSR="4326", **gpar(g))
    fs = d.get("features", []) if "error" not in d else []
    print(f"   perimeters intersecting zone with YEAR_ > {y}: {len(fs)} {'ERROR ' + str(d.get('error')) if 'error' in d else ''} ({t:.2f}s)")
    if not fs: return 0, 0
    parts = []
    for f in sorted(fs, key=lambda f: (f["attributes"]["YEAR_"] or 0, f["attributes"]["FIRE_NAME"] or "")):
        a = f["attributes"]; pg = esri_to_shape(f["geometry"]["rings"]); ins = pg.intersection(g)
        parts.append(ins)
        print(f"      FIRE_NAME {a['FIRE_NAME']!r} | YEAR_ {a['YEAR_']} | ALARM_DATE {iso(a['ALARM_DATE'])} | GIS_ACRES {a['GIS_ACRES']:.1f} | OID {a['OBJECTID']} | share of zone burned {transform(TO, ins).area / transform(TO, g).area:.4f}")
    P = polys_only(make_valid(unary_union(parts)))
    d, t = tq(STRUCT, where="STATE_FIPS='06'", returnCountOnly="true", **gpar(P)); srv = d.get("count", d)
    d2, t2 = tq(STRUCT, where="STATE_FIPS='06'", returnCountOnly="true", **gpar(g)); tot = d2.get("count")
    print(f"   SERVER: footprints intersecting (burn perimeters ∩ zone) {srv} of {tot} in zone ({t:.2f}s; geometry {nverts(P)} vertices)")
    fsx, _ = allfeats(STRUCT, "STATE_FIPS='06'", "LATITUDE,LONGITUDE", page=2000, returnGeometry="false", **gpar(g))
    cin = sum(1 for f in fsx if f["attributes"]["LONGITUDE"] is not None and P.contains(Point(f["attributes"]["LONGITUDE"], f["attributes"]["LATITUDE"])))
    print(f"   CLIENT: footprint LATITUDE/LONGITUDE points inside (burn perimeters ∩ zone) {cin} of {len(fsx)} fetched (centroid-in-polygon; server counts any footprint that touches)")
    return srv, tot


def burn2(label, g):
    section(f"BURN-SCAR (corrected) · {label} · YEAR_ >= imagery year, then ALARM_DATE > max IMAGE_DATE (server where, timestamp literal)")
    d, t = tq(STRUCT, where="STATE_FIPS='06'", outStatistics=json.dumps([{"statisticType": "max", "onStatisticField": "IMAGE_DATE", "outStatisticFieldName": "mx"}]), **gpar(g))
    mx = d["features"][0]["attributes"]["mx"]; ts = iso(mx)[:19].replace("T", " ")
    y = int(ts[:4])
    for w in (f"YEAR_ >= {y}", f"ALARM_DATE > timestamp '{ts}'", f"YEAR_ >= {y} AND (ALARM_DATE > timestamp '{ts}' OR ALARM_DATE IS NULL)"):
        r, t = tq(HIST, where=w, outFields="OBJECTID,FIRE_NAME,YEAR_,ALARM_DATE,GIS_ACRES", returnGeometry="false", **gpar(g))
        print(f"   where {w!r} -> {len(r.get('features', [])) if 'error' not in r else r['error']} ({t:.2f}s) " + "; ".join(f"{f['attributes']['FIRE_NAME']} {f['attributes']['YEAR_']} {iso(f['attributes']['ALARM_DATE'])}" for f in r.get('features', [])))
    w = f"YEAR_ >= {y} AND (ALARM_DATE > timestamp '{ts}' OR ALARM_DATE IS NULL)"
    d, t = tq(HIST, where=w, outFields="OBJECTID,FIRE_NAME,YEAR_,ALARM_DATE,GIS_ACRES", returnGeometry="true", outSR="4326", **gpar(g))
    fs = d.get("features", [])
    if not fs: print("   no post-imagery perimeter in zone"); return
    parts = []
    for f in fs:
        a = f["attributes"]; ins = esri_to_shape(f["geometry"]["rings"]).intersection(g); parts.append(ins)
        print(f"      FIRE_NAME {a['FIRE_NAME']!r} | YEAR_ {a['YEAR_']} | ALARM_DATE {iso(a['ALARM_DATE'])} | GIS_ACRES {a['GIS_ACRES']:.1f} | OID {a['OBJECTID']} | share of zone burned {transform(TO, ins).area / transform(TO, g).area:.4f}")
    P = polys_only(make_valid(unary_union(parts)))
    d, t = tq(STRUCT, where="STATE_FIPS='06'", returnCountOnly="true", **gpar(P)); tot = q(STRUCT, where="STATE_FIPS='06'", returnCountOnly="true", **gpar(g)).get("count")
    print(f"   SERVER: footprints intersecting (burn perimeters ∩ zone) {d.get('count', d)} of {tot} ({t:.2f}s; geometry {nverts(P)} vertices)")
    fsx, _ = allfeats(STRUCT, "STATE_FIPS='06'", "LATITUDE,LONGITUDE", page=2000, returnGeometry="false", **gpar(g))
    cin = sum(1 for f in fsx if f["attributes"]["LONGITUDE"] is not None and P.contains(Point(f["attributes"]["LONGITUDE"], f["attributes"]["LATITUDE"])))
    print(f"   CLIENT: footprint LATITUDE/LONGITUDE inside {cin} of {len(fsx)} (centroid-in-polygon)")

ZC = box(-121.65, 39.73, -121.55, 39.80)
a1479, _ = feats(FIRIS, "OBJECTID=1479", "OBJECTID", outSR="4326")
A = esri_to_shape(a1479[0]["geometry"]["rings"])
burn2("C (Paradise bbox)", ZC)
burn2("A (TIMBER perimeter)", A)
print(f"-- done {now()}")
```

```python
# companion: carriageway check on CRS FC + nearest-asset distances from Zone A (positive control for the asset pipeline)
import sys
src = open("zone.py", encoding="utf-8").read().split("RA = run(")[0]
exec(src)
gB = transform(TO, B); gA = transform(TO, A)
gp = dict(geometry=shape_to_esri(B), geometryType="esriGeometryPolygon", inSR="4326", spatialRel="esriSpatialRelIntersects")
section("CHECK · CRS_Functional_Classification rows inside Zone B by RouteID")
fs, _ = allfeats(CRSFC, "1=1", "RouteID,F_System,County_label", page=1000, outSR="4326", returnGeometry="true", **gp)
agg = collections.defaultdict(float)
for f in fs:
    a = f["attributes"]; ln = MultiLineString([p for p in f["geometry"]["paths"] if len(p) >= 2])
    agg[(a["RouteID"], a["F_System"])] += transform(TO, ln).intersection(gB).length / 1000
for (r, s), L in sorted(agg.items(), key=lambda x: -x[1]): print(f"   {r!r:28} F{s} {L:8.3f} km")
section("CHECK · nearest open asset to Zone A (client-side, EPSG:3310 distance to the perimeter)")
for lab, url, where, nf in (("HCAI open GAC", HCAI, GAC, "FACILITY_NAME"), ("CAL FIRE Active", FAC, "FACILITY_STATUS='Active'", "NAME"), ("CDE Active", CDE, "Status='Active'", "SchoolName")):
    t = time.time(); pts, oid = allfeats(url, where, nf, page=1000, outSR="4326", returnGeometry="true")
    dd = sorted(((gA.distance(transform(TO, Point(p["geometry"]["x"], p["geometry"]["y"]))) / 1000, p["attributes"][nf]) for p in pts))
    print(f"   {lab}: {len(pts)} rows paged by {oid} ({time.time()-t:.1f}s) | nearest 3: " + " · ".join(f"{n} {d:.1f} km" for d, n in dd[:3]))
print(f"-- {now()}")
```

```python
# companion: full OCC_CLS x PRIM_OCC value list (the crosswalk evidence beyond one zone)
import sys, json, time
sys.argv = ["x", "none"]; exec(open("probe.py", encoding="utf-8").read()); sys.stdout.reconfigure(encoding="utf-8")
st = json.dumps([{"statisticType": "count", "onStatisticField": "OBJECTID", "outStatisticFieldName": "n"}])
for where in ("STATE_FIPS='06'", "FIPS='06053'"):
    section(f"USA_Structures_View groupBy OCC_CLS,PRIM_OCC where {where}")
    t = time.time(); d = q(STRUCT, where=where, groupByFieldsForStatistics="OCC_CLS,PRIM_OCC", outStatistics=st)
    if "error" in d: print(f"   ERROR ({time.time()-t:.1f}s) {d['error']}"); continue
    rows = sorted(((f["attributes"]["OCC_CLS"], f["attributes"]["PRIM_OCC"], f["attributes"]["n"]) for f in d["features"]), key=lambda r: (str(r[0]), -r[2]))
    print(f"   {len(rows)} combinations ({time.time()-t:.1f}s) sum {sum(r[2] for r in rows)}")
    for a, b, n in rows: print(f"      {a!r:18} | {b!r:40} | {n}")
```

```python
def L(h):
    h=h.lstrip('#'); c=[int(h[i:i+2],16)/255 for i in (0,2,4)]
    c=[x/12.92 if x<=0.03928 else ((x+0.055)/1.055)**2.4 for x in c]
    return 0.2126*c[0]+0.7152*c[1]+0.0722*c[2]
def cr(a,b):
    la,lb=L(a),L(b); hi,lo=max(la,lb),min(la,lb); return (hi+0.05)/(lo+0.05)
modes={
 'light':dict(bg='#f4f5f2',panel='#ffffff',panel2='#eceee9',roles=dict(
   body='#17201c',muted='#525d57',accent='#0b6660',estimate='#6a3d9a',local='#8a5a00',stale='#a03c00',
   danger='#b42318',success='#1d7a3a',zone='#a3195b',hollow='#3c4641',notrecord='#17201c')),
 'dark':dict(bg='#0f1316',panel='#171c20',panel2='#1f252a',roles=dict(
   body='#e7ecef',muted='#9aa6ad',accent='#4fc3b9',estimate='#c9a7ff',local='#f0b44c',stale='#ff9b6a',
   danger='#ff7b72',success='#57d17a',zone='#ff7eb6',hollow='#c6cfd4',notrecord='#e7ecef')),
}
for m,d in modes.items():
    print('==',m)
    for r,h in d['roles'].items():
        print(f"{r:10s} {h}  panel {cr(h,d['panel']):5.2f}  panel2 {cr(h,d['panel2']):5.2f}  bg {cr(h,d['bg']):5.2f}")
print('== buttons/chips')
for name,fg,bg in [('primary btn light','#ffffff','#0b6660'),('primary btn dark','#0f1316','#4fc3b9'),
  ('exception banner','#ffffff','#a3195b'),('hospital chip','#ffffff','#1d7a3a'),('local chip light','#3d2a00','#f6dfae'),
  ('estimate chip light','#3b1f63','#e6dcf5'),('notice light','#17201c','#fff4d6'),('notice dark','#f3e7c8','#2a2414'),
  ('border light','#d3d8d2','#ffffff'),('border dark','#2c343a','#171c20')]:
    print(f"{name:20s} {fg} on {bg}: {cr(fg,bg):.2f}")
```

### 4.1 Hazard context — identity, OIDs, counts, the 500-yr superset, the tsunami complement

`python -I probe.py hazards`

```

### H1 · Cal OES 100_Year_Floodplain/4  2026-10-21T13:50:18Z
100yr: name '100 Year Floodplain' | objectIdField 'OBJECTID' | OID-typed ['OBJECTID'] | esriGeometryPolygon | maxRecordCount 2000 | capabilities Query | wkid 3857  (0.39s)
   lastEditDate 2022-08-09T23:57:07.438000Z | dataLastEditDate 2022-08-09T23:57:07.438000Z | schemaLastEditDate 2022-08-09T23:57:07.438000Z
   fields (23): OBJECTID:OID, DFIRM_ID:String, VERSION_ID:String, FLD_AR_ID:String, STUDY_TYP:String, FLD_ZONE:String, ZONE_SUBTY:String, SFHA_TF:String, STATIC_BFE:Double, V_DATUM:String, DEPTH:Double, LEN_UNIT:String, VELOCITY:Double, VEL_UNIT:String, AR_REVERT:String, AR_SUBTRV:String, BFE_REVERT:Double, DEP_REVERT:Double, DUAL_ZONE:String, SOURCE_CIT:String, GFID:String, Shape__Area:Double, Shape__Length:Double
   ACAO '*'
   count where '1=1': 31658 | returnIdsOnly len 31658 objectIdFieldName 'OBJECTID'
   page (resultRecordCount=5000, no geom): 2000 exceededTransferLimit True
   CORS GET 200 ACAO '*' | OPTIONS 200 ACAO '*' methods None
   item d6742bb6fd674d18a5d4afb46f15971f '100 Year Floodplain' owner SHMP_DM access public modified 2022-08-09T23:53:12Z
   licenseInfo '' | accessInformation ''

### H2 · Cal OES 500_Year_Floodplain/5  2026-10-21T13:50:24Z
500yr: name '500 Year Floodplain' | objectIdField 'OBJECTID' | OID-typed ['OBJECTID'] | esriGeometryPolygon | maxRecordCount 2000 | capabilities Query | wkid 3857  (0.35s)
   lastEditDate 2022-08-09T23:41:36.360000Z | dataLastEditDate 2022-08-09T23:41:36.360000Z | schemaLastEditDate 2022-08-09T23:41:36.360000Z
   fields (23): OBJECTID:OID, DFIRM_ID:String, VERSION_ID:String, FLD_AR_ID:String, STUDY_TYP:String, FLD_ZONE:String, ZONE_SUBTY:String, SFHA_TF:String, STATIC_BFE:Double, V_DATUM:String, DEPTH:Double, LEN_UNIT:String, VELOCITY:Double, VEL_UNIT:String, AR_REVERT:String, AR_SUBTRV:String, BFE_REVERT:Double, DEP_REVERT:Double, DUAL_ZONE:String, SOURCE_CIT:String, GFID:String, Shape__Area:Double, Shape__Length:Double
   ACAO '*'
   count where '1=1': 65685 | returnIdsOnly len 65685 objectIdFieldName 'OBJECTID'
   FLD_ZONE='X' count 34027 of 65685 total
   page (resultRecordCount=5000, no geom): 2000 exceededTransferLimit True
   CORS GET 200 ACAO '*' | OPTIONS 200 ACAO '*' methods None

### H3 · CA GIO Fault_Lines/4 (AP Earthquake Fault Zones)  2026-10-21T13:50:30Z
APEFZ: name 'Earthquake Fault Zone of Required Investigation  ' | objectIdField None | OID-typed ['OBJECTID'] | esriGeometryPolygon | maxRecordCount 1000 | capabilities Map,Query,Data | wkid 3857  (0.85s)
   lastEditDate None | dataLastEditDate None | schemaLastEditDate None
   copyrightText 'California Department of Conservation (http://www.conservation.ca.gov/cgs/rghm/ap/Pages/Index.aspx)'
   fields (6): OBJECTID:OID, Shape:Geometry, FAULT_ZONE:String, Zone_Name:String, Shape_Length:Double, Shape_Area:Double
   ACAO 'http://localhost:8041'
   count where '1=1': 547 | returnIdsOnly len 547 objectIdFieldName 'OBJECTID'
   page (resultRecordCount=5000, no geom): 547 exceededTransferLimit None
   CORS GET 200 ACAO 'http://localhost:8041' | OPTIONS 200 ACAO 'http://localhost:8041' methods None

### H4 · CA GIO Liquefaction/0  2026-10-21T13:50:36Z
LIQ: name 'Liquefaction Zone of Required Investigation ' | objectIdField None | OID-typed ['OBJECTID'] | esriGeometryPolygon | maxRecordCount 1000 | capabilities Map,Query,Data | wkid 3857  (0.89s)
   lastEditDate None | dataLastEditDate None | schemaLastEditDate None
   copyrightText 'California Geological Survey'
   fields (5): Shape:Geometry, Id:Integer, OBJECTID:OID, Shape_Length:Double, Shape_Area:Double
   ACAO 'http://localhost:8041'
   count where '1=1': 738 | returnIdsOnly len 738 objectIdFieldName 'OBJECTID'
   page (resultRecordCount=5000, no geom): 738 exceededTransferLimit None
   CORS GET 200 ACAO 'http://localhost:8041' | OPTIONS 200 ACAO 'http://localhost:8041' methods None

### H5 · CGS IW_Tsunami_Hazard_Area/0  2026-10-21T13:50:42Z
TSU: name 'CA_Tsunami_Hazard_Area' | objectIdField 'OBJECTID' | OID-typed ['OBJECTID'] | esriGeometryPolygon | maxRecordCount 2000 | capabilities Query | wkid 3857  (0.86s)
   lastEditDate None | dataLastEditDate None | schemaLastEditDate None
   fields (9): OBJECTID:OID, Evacuate:String, County:String, GIS_Link:String, KMZ_Link:String, Map_Link:String, Label:String, Shape__Area:Double, Shape__Length:Double
   ACAO 'http://localhost:8041'
   count where '1=1': 40 | returnIdsOnly len 40 objectIdFieldName 'OBJECTID'
   page (resultRecordCount=5000, no geom): 40 exceededTransferLimit None
   groupby Evacuate [('No, Outside Hazard Area', 20), ('Yes, Tsunami Hazard Area', 20)]
   CORS GET 200 ACAO 'http://localhost:8041' | OPTIONS 200 ACAO 'http://localhost:8041' methods 'GET,HEAD,POST,OPTIONS'
```

- **T1** — two of these five layers declare **`objectIdField: None`**; the OID is the `esriFieldTypeOID`
  field (`OBJECTID`), confirmed by `returnIdsOnly`. Read it from the field list, never from the key alone.
- **T19** — the "500 Year Floodplain" holds 65,685 polygons of which 34,027 are `X`; the other 31,658 are
  exactly the 100-yr layer. The 500-yr-**only** band is `FLD_ZONE='X'` on `/5`; drawing both layers whole
  double-paints every 100-yr polygon.
- **T21** — the tsunami layer holds **two polygons per county** (`Yes, Tsunami Hazard Area` and its
  complement `No, Outside Hazard Area`). Unfiltered, every coastal county reads as hazard.
- **T22** — the California Geoportal hosts echo the request's `Origin` (fine for a browser), carry no
  `editingInfo`, and the liquefaction zones cover only the Bay Area and Southern California: outside that
  extent *"no zone"* means *"not evaluated"*. (`groupByFieldsForStatistics` on this host returns a generic
  400 with empty details — use `returnDistinctValues`.)
- The flood extract was last edited **2022-08-09**; it is shown as *"Cal OES extract of FEMA flood zones,
  2022-08 — a substitute for FEMA's NFHL"* (T20, §4.5).

### 4.2 The live zone sources — perimeters, warnings, evacuation zones; the liveness reads

`python -I probe.py footprints`, then `python -I probe.py liveness` three times, about 10 minutes apart.

```

### F1 · CAL FIRE FIRIS + WFIGS combo perimeters /0  2026-10-21T13:50:56Z
FIRIS: name 'FIRIS WFIGS ComboLayer' | objectIdField 'OBJECTID' | OID-typed ['OBJECTID'] | esriGeometryPolygon | maxRecordCount 2000 | capabilities Query | wkid 4269  (0.19s)
   lastEditDate 2026-10-20T22:00:17.722000Z | dataLastEditDate 2026-10-20T22:00:17.722000Z | schemaLastEditDate 2026-10-19T15:24:43.910000Z
   fields (14): OBJECTID:OID, GlobalID:GlobalID, type:String, source:String, poly_DateCurrent:Date, mission:String, incident_name:String, incident_number:String, area_acres:Double, description:String, FireDiscoveryDate:Date, CreationDate:Date, EditDate:Date, displayStatus:String
   ACAO '*'
   count where '1=1': 493 | returnIdsOnly len 493 objectIdFieldName 'OBJECTID'
   page (resultRecordCount=5000, no geom): 493 exceededTransferLimit None
   groupby displayStatus [('Inactive', 433), ('Active', 60)]
   groupby source (Active) [('CAL FIRE INTEL FLIGHT DATA', 30), ('USFS', 16), ('FIRIS', 7), ('EGP', 4), ('WFIGS', 2), ('NIFC', 1)]
   max poly_DateCurrent 2026-10-20T21:56:15.684000Z | min 2026-01-07T00:05:00Z
   incident_name IS NULL: 131 (Active: 0)
   Active rows 60 -> distinct (incident_name, source) 13 (named 13, null-name keys 0) | distinct incident_name 8
     'Timber'               'NIFC'                         2026-09-16T00:20:00Z 25435.152717709745 ac OID 1366
     'TIMBER'               'CAL FIRE INTEL FLIGHT DATA'   2026-09-29T19:15:00Z 25351.91 ac OID 1479
     'TIMBER'               'USFS'                         2026-09-28T20:02:09Z 25349.478290320516 ac OID 1476
     'TIMBER'               'FIRIS'                        2026-08-26T23:26:25.207000Z 19296.16238977843 ac OID 1389
     'TIMBER'               'EGP'                          2026-08-12T16:53:12Z 3774.65 ac OID 1341
     'HENDERSON'            'USFS'                         2026-10-16T18:53:46Z 2079.45223282197 ac OID 1513
     'HENDERSON'            'FIRIS'                        2026-10-16T03:06:01.388000Z 1404.1574964598383 ac OID 1512
     'COOLEY'               'CAL FIRE INTEL FLIGHT DATA'   2026-10-19T20:26:00Z 1364.9 ac OID 1522
     'NORTE'                'FIRIS'                        2026-10-17T02:22:39.319000Z 570.2580591852749 ac OID 1516
     'SURGONE'              'CAL FIRE INTEL FLIGHT DATA'   2026-10-13T21:30:00Z 64.47 ac OID 1508
     'BLIND'                'WFIGS'                        2026-10-20T21:56:15.684000Z 43 ac OID 1524
     'SURGONE'              'FIRIS'                        2026-10-11T23:29:03.153000Z 28.482253082424524 ac OID 1505
     … (1 more)
   empty-state -> {"objectIdFieldName": "OBJECTID", "features": []}
   CORS GET 200 ACAO '*' | OPTIONS 200 ACAO '*' methods None

### F2 · WFIGS Interagency Perimeters Current — attr_POOState='US-CA'  2026-10-21T13:51:03Z
WFIGS: name 'Perimeters' | objectIdField 'OBJECTID' | OID-typed ['OBJECTID'] | esriGeometryPolygon | maxRecordCount 2000 | capabilities Query,Extract | wkid 4326  (0.16s)
   lastEditDate 2026-10-21T13:44:00.720000Z | dataLastEditDate 2026-10-21T13:44:00.720000Z | schemaLastEditDate 2026-10-21T12:57:21.332000Z
   fields (119): OBJECTID:OID, poly_SourceOID:Integer, poly_IncidentName:String, poly_FeatureCategory:String, poly_MapMethod:String, poly_GISAcres:Double, poly_DeleteThis:String, poly_FeatureAccess:String, poly_FeatureStatus:String, poly_IsVisible:String, poly_CreateDate:Date, poly_DateCurrent:Date, poly_PolygonDateTime:Date, poly_IRWINID:String, poly_FORID:String, poly_Acres_AutoCalc:Double, poly_SourceGlobalID:String, poly_Source:String, attr_SourceOID:Integer, attr_ABCDMisc:String, attr_ADSPermissionState:String, attr_CalculatedAcres:Double, attr_ContainmentDateTime:Date, attr_ControlDateTime:Date, attr_CreatedBySystem:String, attr_IncidentSize:Double, attr_DiscoveryAcres:Double, attr_DispatchCenterID:String, attr_EstimatedCostToDate:Double, attr_FinalAcres:Double, attr_FFReportApprovedByTitle:String, attr_FFReportApprovedByUnit:String, attr_FFReportApprovedDate:Date, attr_FireBehaviorGeneral:String,  …
   ACAO '*'
   count where "attr_POOState='US-CA'": 8 | returnIdsOnly len 8 objectIdFieldName 'OBJECTID'
   count where '1=1': 113 | returnIdsOnly len 113 objectIdFieldName 'OBJECTID'
     'Timber'             25349.505227651814 ac 2026-10-09T09:18:42Z WF
     'Dome'               6787.904257490478 ac 2026-10-11T12:02:51Z WF
     'COOLEY'             1370.2310066516034 ac 2026-10-20T00:04:55Z WF
     'SRF 2026 Rx'        1156 ac 2026-10-19T03:28:57Z RX
     'Norte'              570.3758044278342 ac 2026-10-20T18:19:11.461000Z WF
     'CYRUS'              543 ac 2026-10-13T21:54:46.361000Z WF
     'HENDERSON'          79.41170238146942 ac 2026-10-19T18:37:10Z WF
     'Bryson'             None ac 2026-10-17T17:49:04Z WF
   CORS GET 200 ACAO '*' | OPTIONS 200 ACAO '*' methods None

### F3 · NWS WWA watch_warn_adv/MapServer/1 — CA bbox (envelope, POST)  2026-10-21T13:51:07Z
WWA/1: name 'WatchesWarnings' | objectIdField None | OID-typed ['objectid'] | esriGeometryPolygon | maxRecordCount 4000 | capabilities Map,Query,Data | wkid 3857  (0.89s)
   lastEditDate None | dataLastEditDate None | schemaLastEditDate None
   fields (16): objectid:OID, prod_type:String, msg_type:String, phenom:String, url:String, expiration:String, onset:String, ends:String, issuance:String, event:String, sig:String, wfo:String, idp_filedate:Date, idp_ingestdate:Date, cap_id:String, shape:Geometry
   ACAO 'http://localhost:8041'
   count all 799 | CA-bbox 51
   CA-bbox ids len 51 objectIdFieldName 'objectid'
   CA-bbox prod_type [('Flood Watch', 22), ('Marine Weather Statement', 11), ('Small Craft Advisory', 8), ('Winter Weather Advisory', 7), ('Beach Hazards Statement', 3)]
   CORS GET 200 ACAO 'http://localhost:8041' | OPTIONS 200 ACAO 'http://localhost:8041' methods 'GET,HEAD,POST,OPTIONS'

### F4 · CAL FIRE California_Combined_Statewide_Evacuation_Public_View /0 (services5)  2026-10-21T13:51:12Z
EVAC: name 'Zonehaven_Evacuation_Status_exp3' | objectIdField 'OBJECTID' | OID-typed ['OBJECTID'] | esriGeometryPolygon | maxRecordCount 2000 | capabilities Query,ChangeTracking | wkid 3857  (0.36s)
   lastEditDate 2026-10-21T01:30:23.859000Z | dataLastEditDate 2026-10-21T01:30:23.859000Z | schemaLastEditDate 2026-10-17T06:50:40.709000Z
   fields (37): OBJECTID:OID, zone_id:String, zone_status:String, zone_status_reason:String, country_abbr:String, state_abbr:String, county_abbr:String, north_of:String, east_of:String, south_of:String, west_of:String, known_as:String, acreage:Integer, est_population:SmallInteger, city_abbr:String, zone_sequence:String, zone_approval_status:String, last_updated:Date, url:String, county_name:String, sub_zone_id:String, community:String, structure_count:Integer, zone_number:String, source_layer_objectid:String, source_layer_global_id:String, data_source_name:String, points:Integer, original_source_url:String, location_description:String, GlobalID:GlobalID, CreationDate:Date, Creator:String, EditDate:Date, Editor:String, Shape__Area:Double, Shape__Length:Double
   ACAO '*'
   count where '1=1': 9 | returnIdsOnly len 9 objectIdFieldName 'OBJECTID'
   page (resultRecordCount=5000, no geom): 9 exceededTransferLimit None
   groupby zone_status [('Evacuation Order', 8), ('Advisory', 1)]
   groupby county_name [('Tulare', 8), ('Kern', 1)]
   max last_updated 2026-09-29T07:05:38Z
   CORS GET 200 ACAO '*' | OPTIONS 200 ACAO '*' methods None
   item 38ad47533c2f41e2a7b65d2934b47d6b 'California Evacuation Status Zones' owner ITS.CALFIRE access public modified 2026-10-17T06:48:31Z
   licenseInfo '' | accessInformation ''
```

```

### LIVENESS · FIRIS combo / WFIGS CA / WWA /1  2026-10-21T13:49:36Z
 2026-10-21T13:49:36Z FIRIS  count 493 | Active 60 | dataLastEditDate 2026-10-20T22:00:17.722000Z | max poly_DateCurrent 2026-10-20T21:56:15.684000Z
 2026-10-21T13:49:38Z WFIGS  CA 8 / ALL 113 | dataLastEditDate 2026-10-21T13:44:00.720000Z | max poly_DateCurrent(CA) 2026-10-20T18:19:11.461000Z
 2026-10-21T13:49:41Z WWA/1  count 799 | CA-bbox {'error': {'code': 400, 'extendedCode': -2147467259, 'message': 'Unable to complete operation.', 'details': ['Underlying DBMS error[ERROR:  ST_Intersects: Operation on mixed SRID geometries (Polygon, 3857) != (Polygon, 0)::SQLSTATE=XX000]']}} | max idp_ingestdate 2026-10-21T13:49:07Z (no editingInfo on MapServer)

### WWA/1 CA-bbox re-test after the 13:49:41Z 400 (inline script, same helpers; 4 geometry forms x 2 + GET)
2026-10-21T13:49:52Z env json+sr, inSR 4326, POST 51
2026-10-21T13:49:53Z env json+sr, inSR 4326, POST 51
2026-10-21T13:49:53Z env json no sr, inSR 4326, POST 51
2026-10-21T13:49:54Z env json no sr, inSR 4326, POST 51
2026-10-21T13:49:55Z env csv, inSR 4326, POST 51
2026-10-21T13:49:55Z env csv, inSR 4326, POST 51
2026-10-21T13:49:56Z polygon json+sr 4326, POST 51
2026-10-21T13:49:57Z polygon json+sr 4326, POST 51
2026-10-21T13:49:58Z env csv GET {'count': 51}

### LIVENESS · FIRIS combo / WFIGS CA / WWA /1  2026-10-21T14:01:22Z
 2026-10-21T14:01:22Z FIRIS  count 493 | Active 60 | dataLastEditDate 2026-10-20T22:00:17.722000Z | max poly_DateCurrent 2026-10-20T21:56:15.684000Z
 2026-10-21T14:01:24Z WFIGS  CA 8 / ALL 113 | dataLastEditDate 2026-10-21T13:59:00.654000Z | max poly_DateCurrent(CA) 2026-10-20T18:19:11.461000Z
 2026-10-21T14:01:27Z WWA/1  CA-bbox error -> {'error': {'code': 400, 'extendedCode': -2147467259, 'message': 'Unable to complete operation.', 'details': ['Underlying DBMS error[ERROR:  ST_Intersects: Operation on mixed SRID geometries (Polygon, 3857) != (Polygon, 0)::SQLSTATE=XX000]']}}; retry in 15 s
 2026-10-21T14:01:43Z WWA/1  count 0 | CA-bbox 51 | max idp_ingestdate 2026-10-21T14:01:25Z (no editingInfo on MapServer)

### LIVENESS · FIRIS combo / WFIGS CA / WWA /1  2026-10-21T14:11:42Z
 2026-10-21T14:11:44Z FIRIS  count 493 | Active 60 | dataLastEditDate 2026-10-20T22:00:17.722000Z | max poly_DateCurrent 2026-10-20T21:56:15.684000Z
 2026-10-21T14:11:47Z WFIGS  CA 8 / ALL 113 | dataLastEditDate 2026-10-21T14:08:44.491000Z | max poly_DateCurrent(CA) 2026-10-20T18:19:11.461000Z
 2026-10-21T14:11:50Z WWA/1  count 789 | CA-bbox 51 | max idp_ingestdate 2026-10-21T14:10:03Z (no editingInfo on MapServer)
```

- **T3** — the FIRIS combo keeps **every mapped version** of a perimeter: 60 `Active` rows reduce to 13
  newest-per-(name, source) keys and 7 fires. One fire is spelled `Timber` and `TIMBER` (key on the
  upper-cased name). **"Active" can be weeks old** — TIMBER's newest Active version is 2026-09-29, 21.8 days
  before the probe — and the interagency layer held a **newer** TIMBER perimeter (2026-10-09). The zone
  card prints each perimeter's own date and its source; it never calls a perimeter current because the
  layer says Active.
- **T4** — FIRIS is published in wkid **4269** and the CAL FIRE facilities in **3310**: always `outSR=4326`.
- **T28** — WFIGS's `dataLastEditDate` moved 13:44 → 13:59 → 14:08 while the California rows and their
  newest `poly_DateCurrent` (2026-10-20 18:19Z) did not change. Time of record is `poly_DateCurrent`, never
  the layer's edit stamp.
- **T5** — the warnings layer **reloads in place**: at 13:49:41Z and 14:01:27Z the California-envelope
  query answered **HTTP 200 with a 400 "mixed SRID geometries" error**, and at 14:01:43Z the plain count said
  **0** while the envelope query said 51. A failed or empty read keeps the last good polygons; empty is
  accepted only after two polls ≥ 15 s apart.
- **T6** — the warnings layer has no `objectIdField`; its OID is lower-case `objectid`, every field is
  lower-case, and `wfo` is a 4-letter code (some rows carry a single space) — filter spatially, never by
  office.
- **T7** — the published evacuation zones are **9 rows, 8 of them Orders in one county**, the newest updated
  2026-09-29 and the oldest in 2023; no field names the issuing agency (the issuer is *"County of
  <county_name> via <data_source_name>"*, with `url` as the link). Each zone carries the publisher's own
  `est_population` and `structure_count`: when a zone is adopted they are shown **beside** this app's
  figures, labelled *"as published by the zone's platform"*, never merged and never replacing the estimate.
- Empty state: `incident_name='zzzz_no_such_fire'` → `{"objectIdFieldName": "OBJECTID", "features": []}`.

### 4.3 The exposure layers — structures, tracts, SVI, hospitals, CAL FIRE facilities

`python -I probe.py exposure`

```

### E1 · USA_Structures_View/0  2026-10-21T13:51:18Z
STRUCT: name 'USA_Structures_B' | objectIdField 'OBJECTID' | OID-typed ['OBJECTID'] | esriGeometryPolygon | maxRecordCount 2000 | capabilities Query | wkid 3857  (0.36s)
   lastEditDate 2026-06-08T18:21:34.830000Z | dataLastEditDate 2025-09-23T21:20:35.029000Z | schemaLastEditDate 2025-10-14T22:09:11.713000Z
   fields (36): OBJECTID:OID, BUILD_ID:Integer, OCC_CLS:String, PRIM_OCC:String, SEC_OCC:String, PROP_ADDR:String, PROP_CITY:String, PROP_ST:String, PROP_ZIP:String, OUTBLDG:String, HEIGHT:Single, SQMETERS:Single, SQFEET:Single, H_ADJ_ELEV:Single, L_ADJ_ELEV:Single, FIPS:String, CENSUSCODE:String, PROD_DATE:Date, SOURCE:String, USNG:String, LONGITUDE:Double, LATITUDE:Double, IMAGE_NAME:String, IMAGE_DATE:Date, VAL_METHOD:String, REMARKS:String, UUID:String, STATE_FIPS:String, B_CODE:String, POP_MEDIAN:Integer, PROP_CNTY:String, GlobalID:GlobalID, Shape__Area:Double, Shape__Length:Double, POP_CI95_LOWER:Integer, POP_CI95_UPPER:Integer
   ACAO '*'
   count STATE_FIPS='06' 10931401 (0.93s)
   count PROP_ST='CA' 0 (0.80s)
   count PROP_ST='California' 10931401 (0.73s)
   ids (Alpine) len 1063 objectIdFieldName 'OBJECTID'
   page (resultRecordCount=5000, no geom): 1063 exceededTransferLimit None
   CORS GET 200 ACAO '*' | OPTIONS 200 ACAO '*' methods None

### E2 · NRI census tracts /0  2026-10-21T13:51:25Z
NRI: name 'NRI_CensusTracts_Prod' | objectIdField 'OBJECTID' | OID-typed ['OBJECTID'] | esriGeometryPolygon | maxRecordCount 2000 | capabilities Query,Extract,ChangeTracking | wkid 3857  (0.73s)
   lastEditDate 2025-12-16T08:10:40.702000Z | dataLastEditDate 2025-12-16T07:40:18.438000Z | schemaLastEditDate 2025-12-16T08:10:40.702000Z
   fields (469): OBJECTID:OID, NRI_ID:String, STATE:String, STATEABBRV:String, STATEFIPS:String, COUNTY:String, COUNTYTYPE:String, COUNTYFIPS:String, STCOFIPS:String, TRACT:String, TRACTFIPS:String, POPULATION:Integer, BUILDVALUE:Double, AGRIVALUE:Double, AREA:Double, RISK_VALUE:Double, RISK_SCORE:Double, RISK_RATNG:String, RISK_SPCTL:Double, EAL_SCORE:Double, EAL_RATNG:String, EAL_SPCTL:Double, EAL_VALT:Double, EAL_VALB:Double, EAL_VALP:Double, EAL_VALPE:Double, EAL_VALA:Double, ALR_VALB:Double, ALR_VALP:Double, ALR_VALA:Double, ALR_NPCTL:Double, ALR_VRA_NPCTL:Double, SOVI_SCORE:Double, SOVI_RATNG:String, SOVI_SPCTL:Double, RESL_SCORE:Double, RESL_RATNG:String, RESL_SPCTL:Double, RESL_VALUE:Double, CRF_VALUE:Double, AVLN_EVNTS:Double, AVLN_AFREQ:Double, AVLN_EXP_AREA:Double, AVLN_EXPB:Double, AVLN_EXPP:Double, AVLN_EXPPE:Double, AVLN_EXPT:Double, AVLN_HLRB:Double, AVLN_HLRP:Double, AVLN_HLRR:String, AVL …
   ACAO '*'
   count where "STATEABBRV='CA'": 9106 | returnIdsOnly len 9106 objectIdFieldName 'OBJECTID'
   page (resultRecordCount=5000, no geom): 2000 exceededTransferLimit True
   NRI_VER distinct (CA) [('December 2025', 9106)]
   sum POPULATION (CA) 39501350
   CORS GET 200 ACAO '*' | OPTIONS 200 ACAO '*' methods None

### E3 · CDC SVI 2022 /2  2026-10-21T13:51:38Z
CDC SVI 2022 /2: name 'SVI2022 US tract' | objectIdField 'GRASP_ID' | OID-typed ['GRASP_ID'] | esriGeometryPolygon | maxRecordCount 2000 | capabilities Query,Extract | wkid 3857  (0.65s)
   lastEditDate None | dataLastEditDate None | schemaLastEditDate None
   copyrightText 'CDC\\ATSDR\\Office of Innovation and Analytics\\Geospatial Research, Analysis, and Services Program (GRASP)'
   fields (161): ST:String, STATE:String, ST_ABBR:String, STCNTY:String, COUNTY:String, FIPS:String, LOCATION:String, AREA_SQMI:Double, E_TOTPOP:Integer, M_TOTPOP:Integer, E_HU:Integer, M_HU:Integer, E_HH:Integer, M_HH:Integer, E_POV150:Integer, M_POV150:Integer, E_UNEMP:Integer, M_UNEMP:Integer, E_HBURD:Integer, M_HBURD:Integer, E_NOHSDP:Integer, M_NOHSDP:Integer, E_UNINSUR:Integer, M_UNINSUR:Integer, E_AGE65:Integer, M_AGE65:Integer, E_AGE17:Integer, M_AGE17:Integer, E_DISABL:Integer, M_DISABL:Integer, E_SNGPNT:Integer, M_SNGPNT:Integer, E_LIMENG:Integer, M_LIMENG:Integer, E_MINRTY:Integer, M_MINRTY:Integer, E_MUNIT:Integer, M_MUNIT:Integer, E_MOBILE:Integer, M_MOBILE:Integer, E_CROWD:Integer, M_CROWD:Integer, E_NOVEH:Integer, M_NOVEH:Integer, E_GROUPQ:Integer, M_GROUPQ:Integer, EP_POV150:Double, MP_POV150:Double, EP_UNEMP:Double, MP_UNEMP:Double, EP_HBURD:Double, MP_HBURD:Double, EP_NOHSDP:Double, MP_ …
   ACAO 'http://localhost:8041'
   count where "ST='06'": 9109 | returnIdsOnly len 9109 objectIdFieldName 'GRASP_ID'
   RPL_THEMES<0 (ST='06') 68
   CORS GET 200 ACAO 'http://localhost:8041' | OPTIONS 200 ACAO 'http://localhost:8041' methods 'GET, POST, PUT, DELETE, PATCH'

### E3 · Cal OES CA_SVI_2022_tract/0  2026-10-21T13:51:42Z
Cal OES CA_SVI_2022_tract/0: name 'CA_SVI_2022_tract' | objectIdField 'FID' | OID-typed ['FID'] | esriGeometryPolygon | maxRecordCount 2000 | capabilities Create,Delete,Query,Update,Editing | wkid 3857  (0.54s)
   lastEditDate 2024-11-04T19:11:08.196000Z | dataLastEditDate 2024-07-25T15:49:06.509000Z | schemaLastEditDate 2024-11-04T19:11:08.196000Z
   fields (163): FID:OID, ST:String, STATE:String, ST_ABBR:String, STCNTY:String, COUNTY:String, FIPS:String, LOCATION:String, AREA_SQMI:Double, E_TOTPOP:Integer, M_TOTPOP:Integer, E_HU:Integer, M_HU:Integer, E_HH:Integer, M_HH:Integer, E_POV150:Integer, M_POV150:Integer, E_UNEMP:Integer, M_UNEMP:Integer, E_HBURD:Integer, M_HBURD:Integer, E_NOHSDP:Integer, M_NOHSDP:Integer, E_UNINSUR:Integer, M_UNINSUR:Integer, E_AGE65:Integer, M_AGE65:Integer, E_AGE17:Integer, M_AGE17:Integer, E_DISABL:Integer, M_DISABL:Integer, E_SNGPNT:Integer, M_SNGPNT:Integer, E_LIMENG:Integer, M_LIMENG:Integer, E_MINRTY:Integer, M_MINRTY:Integer, E_MUNIT:Integer, M_MUNIT:Integer, E_MOBILE:Integer, M_MOBILE:Integer, E_CROWD:Integer, M_CROWD:Integer, E_NOVEH:Integer, M_NOVEH:Integer, E_GROUPQ:Integer, M_GROUPQ:Integer, EP_POV150:Double, MP_POV150:Double, EP_UNEMP:Double, MP_UNEMP:Double, EP_HBURD:Double, MP_HBURD:Double, EP_NOHSDP:Do …
   ACAO '*'
   count where "ST='06'": 9109 | returnIdsOnly len 9109 objectIdFieldName 'FID'
   RPL_THEMES<0 (ST='06') 68
   CORS GET 200 ACAO '*' | OPTIONS 200 ACAO '*' methods None

### E4 · HCAI Current_Healthcare_Facility_Listing/0  2026-10-21T13:51:46Z
HCAI: name 'Current_Healthcare_Facility_Listing' | objectIdField 'ObjectId' | OID-typed ['ObjectId'] | esriGeometryPoint | maxRecordCount 1000 | capabilities Create,Delete,Query,Update,Editing | wkid 3857  (0.54s)
   lastEditDate 2026-10-14T08:00:39.749000Z | dataLastEditDate 2026-10-14T08:00:39.749000Z | schemaLastEditDate 2026-10-14T08:00:39.749000Z
   fields (19): OSHPD_ID:Integer, PERM_ID:Integer, FACILITY_NAME:String, LICENSE_NUM:String, FACILITY_LEVEL_DESC:String, DBA_ADDRESS1:String, DBA_CITY:String, DBA_ZIP_CODE:String, COUNTY_CODE:Integer, COUNTY_NAME:String, ER_SERVICE_LEVEL_DESC:String, TOTAL_NUMBER_BEDS:Integer, FACILITY_STATUS_DESC:String, FACILITY_STATUS_DATE:String, LICENSE_TYPE_DESC:String, LICENSE_CATEGORY_DESC:String, LATITUDE:Double, LONGITUDE:Double, ObjectId:OID
   ACAO '*'
   count where '1=1': 10961 | returnIdsOnly len 10961 objectIdFieldName 'ObjectId'
   open GAC 454 | open GAC with LATITUDE<>0 454 | LATITUDE=0 rows (all) 8
   CORS GET 200 ACAO '*' | OPTIONS 200 ACAO '*' methods None

### E5 · CAL FIRE Facilities public view/0  2026-10-21T13:51:50Z
FAC: name 'Facilities' | objectIdField 'OBJECTID' | OID-typed ['OBJECTID'] | esriGeometryPoint | maxRecordCount 2000 | capabilities Query,Extract | wkid 3310  (0.60s)
   lastEditDate 2026-10-19T19:33:09.404000Z | dataLastEditDate 2026-08-05T22:52:49.961000Z | schemaLastEditDate 2026-08-20T18:11:10.908000Z
   copyrightText 'California Department of Forestry and Fire Protection, Contract Counties.'
   fields (19): OBJECTID:OID, FACILITY_STATUS:String, NAME:String, CAD_NAME:String, AKA:String, TYPE:String, UNIT:String, CDF_UNIT:String, COUNTY:String, OWNER:String, FUNDING:String, STAFFING:String, ADDRESS:String, CITY:String, ZIP:String, PHONE_NUM:String, LAT:Double, LON:Double, GlobalID:GlobalID
   ACAO '*'
   count where '1=1': 1617 | returnIdsOnly len 1617 objectIdFieldName 'OBJECTID'
   Active 1566 | TYPE LIKE 'FS%' Active 931
   CORS GET 200 ACAO '*' | OPTIONS 200 ACAO '*' methods None
```

- **T8** — `PROP_ST` holds the **full state name**: `PROP_ST='CA'` returns **0** while `'California'` and
  `STATE_FIPS='06'` return 10,931,401. Filter on `STATE_FIPS`.
- **T14** — the NRI version is on every row as `NRI_VER = 'December 2025'`; the semantic version `1.20.0`
  is only in the item description. Print both. The layer pages at 2,000 (`exceededTransferLimit`).
- **T15** — SVI suppression is **`-999`, not null**: 68 California tracts have `RPL_THEMES < 0`. The CDC
  service's `/2` is the overall tract index (its `/8` is *Theme 2*). Its OID is `GRASP_ID`; the Cal OES
  copy's is `FID`.
- **T16** — the Cal OES SVI copy and the HCAI listing both advertise **`Create,Delete,Query,Update,Editing`**
  to anonymous callers. Both are bound read-only; no code path writes to either.
- **T17** — HCAI's OID is mixed-case **`ObjectId`**, it pages at **1,000**, and **8 rows sit at (0, 0)** —
  the hospital where clause carries `LATITUDE<>0`.
- **T18** — CAL FIRE facilities: 1,566 Active of 1,617, of which 931 are fire stations (`TYPE LIKE 'FS%'`);
  the rest are air-attack bases, helibases, camps, lookouts and offices. It covers CAL FIRE and contract
  counties, **not every municipal station** — the ledger says so.

### 4.4 Schools and roads — new lanes, and the candidates that lost

`python -I probe.py schools`, `python -I probe.py roads`

```

### S1 · CDE 'California Public Schools 2025-26' SchoolSites2526/0  2026-10-21T13:54:31Z
S1: name 'California Public Schools 2025-26' | objectIdField 'OBJECTID' | OID-typed ['OBJECTID'] | esriGeometryPoint | maxRecordCount 2000 | capabilities Query,Extract | wkid 3857  (0.24s)
   lastEditDate 2026-08-27T23:47:31.309000Z | dataLastEditDate 2026-07-09T18:21:52.418000Z | schemaLastEditDate 2026-08-27T23:47:31.309000Z
   fields (96): OBJECTID:OID, Year:String, FedID:String, CDSCode:String, CDCode:String, SCode:String, Region:String, CountyName:String, DistrictName:String, SchoolName:String, SchoolType:String, Status:String, OpenDate:Date, ClosedDate:Date, SchoolLevel:String, GradeLow:String, GradeHigh:String, Charter:String, CharterNum:String, FundingType:String, Virtual:String, Magnet:String, TitleIStatus:String, DASS:String, AssistStatusESSA:String, Street:String, City:String, Zip:String, State:String, Locale:String, Website:String, EnrollTotal:Integer, AAcount:Integer, AApct:Single, AIcount:Integer, AIpct:Single, AScount:Integer, ASpct:Single, FIcount:Integer, FIpct:Single, HIcount:Integer, HIpct:Single, PIcount:Integer, PIpct:Single, WHcount:Integer, WHpct:Single, MRcount:Integer, MRpct:Single, NRcount:Integer, NRpct:Single, ELcount:Integer, ELpct:Single, FOScount:Integer, FOSpct:Single, HOMcount:Integer, HOMpct: …
   ACAO '*'
   count where '1=1': 9946 | returnIdsOnly len 9946 objectIdFieldName 'OBJECTID'
   page (resultRecordCount=5000, no geom): 2000 exceededTransferLimit True
   group Status: [('Active', 9944), ('Closed', 2)]
   group Year: [('2025-26', 9946)]
   group SchoolType: [('Elementary', 5841), ('Middle', 1299), ('High', 1295), ('Continuation', 417), ('K-12', 373), ('Alternative Schools of Choice', 332), ('Special Education', 131), ('Community Day', 119), ('County Community', 72), ('Juvenile Court', 47), ('Opportunity', 17), ('State Special', 3)]
   group SchoolLevel: [('Elementary', 5913), ('High', 2084), ('Middle', 1339), ('Elem-High Combo', 559), ('Ungraded', 51)]
   group FundingType: [('', 8684), ('Directly funded', 975), ('Locally funded', 287)]
   OpenDate max 2025-09-02T00:00:00Z
   extent 4326 {"xmin": -124.28570581941611, "ymin": 32.548104750218556, "xmax": -114.39036551063202, "ymax": 41.96374430981347, "spatialReference": {"wkid": 4326, "latestWkid": 4326}}
   CORS GET 200 ACAO '*' | OPTIONS 200 ACAO '*' methods None
   item 0cab44bcfd9a44eb88197147e4d37e8b 'California Public Schools 2025-26' owner GregnCA access public modified 2026-09-29T21:42:55Z
   licenseInfo '' | accessInformation 'California Department of Education (CDE), United States Census Bureau'

### S2 · Cal OES CaliforniaPublicSchools/0 (old recipe candidate)  2026-10-21T13:54:38Z
S2: name 'CaliforniaPublicSchools' | objectIdField 'OBJECTID' | OID-typed ['OBJECTID'] | esriGeometryPoint | maxRecordCount 2000 | capabilities Create,Delete,Query,Update,Editing,Extract | wkid 4326  (0.47s)
   lastEditDate 2022-10-18T20:24:31.466000Z | dataLastEditDate 2022-10-18T20:24:31.466000Z | schemaLastEditDate 2022-10-18T20:24:31.466000Z
   fields (119): OBJECTID:OID, Loc_name:String, Status:String, Score:Double, Match_type:String, Match_addr:String, LongLabel:String, ShortLabel:String, Addr_type:String, Type:String, PlaceName:String, Place_addr:String, Phone:String, URL:String, Rank:Double, AddBldg:String, AddNum:String, AddNumFrom:String, AddNumTo:String, AddRange:String, Side:String, StPreDir:String, StPreType:String, StName:String, StType:String, StDir:String, BldgType:String, BldgName:String, LevelType:String, LevelName:String, UnitType:String, UnitName:String, SubAddr:String, StAddr:String, Block:String, Sector:String, Nbrhd:String, District:String, City:String, MetroArea:String, Subregion:String, Region:String, RegionAbbr:String, Territory:String, Zone:String, Postal:String, PostalExt:String, Country:String, LangCode:String, Distance:Double, X:Double, Y:Double, DisplayX:Double, DisplayY:Double, Xmin:Double, Xmax:Double, Ymin:Doubl …
   ACAO '*'
   count where '1=1': 17981 | returnIdsOnly len 17981 objectIdFieldName 'OBJECTID'
   page (resultRecordCount=5000, no geom): 2000 exceededTransferLimit True
   group USER_StatusType: [('Active', 11760), ('Closed', 4771), ('Merged', 1444), ('Pending', 5), (None, 0)]
   group Status: [('M', 17366), ('T', 476), ('U', 139)]
   group USER_EdOpsName: [('Traditional', 10362), ('No Data', 5703), ('Continuation School', 541), ('Community Day School', 489), ('Alternative School of Choice', 335), ('Special Education School', 245), ('County Community School', 135), ('Juvenile Court School', 94), ('Opportunity School', 47), ('Youth Authority School', 9), ('ROP', 7), ('District Special Education Consortia School', 5), ('Home and Hospital', 5), ('State Special School', 3), (None, 0)]
   USER_LastUpDate max 2018-11-10T00:00:00Z
   PII: USER_AdmEmail1 IS NOT NULL -> 17980 rows carry an administrator e-mail (values not printed)
   extent 4326 {"xmin": -124.27659512287259, "ymin": 32.54793299985706, "xmax": -114.14508876165097, "ymax": 41.983450741134625, "spatialReference": {"wkid": 4326, "latestWkid": 4326}}
   CORS GET 200 ACAO '*' | OPTIONS 200 ACAO '*' methods None
   item be40deef3e9f4c39a51248bdf690f10e 'California Public Schools' owner CalOES_SOC_GIS access public modified 2022-10-07T17:54:31Z
   licenseInfo 'Public Use   \n\n   This\nproduct is for use by Cal OES personnel and supporting partners to conduct\nemergency management operations. The information contained herein has been\ncompiled from various local, state, and federal agencies. This information is\nconstantl' … | accessInformation 'CDE, CalOES'

### S3 · CA GIO Society/California_Schools/MapServer/0 'Public Schools'  2026-10-21T13:54:49Z
S3: name 'Public Schools' | objectIdField None | OID-typed ['OBJECTID'] | esriGeometryPoint | maxRecordCount 1000 | capabilities Map,Query,Data | wkid 3857  (1.08s)
   lastEditDate None | dataLastEditDate None | schemaLastEditDate None
   fields (49): OBJECTID:OID, CDSCode:Double, NCESDist:Integer, NCESSchool:Integer, StatusType:String, County:String, District:String, School:String, Street:String, StreetAbr:String, City:String, Zip:String, State:String, MailStreet:String, MailStrAbr:String, MailCity:String, MailZip:String, MailState:String, Phone:String, Ext:Integer, Website:String, OpenDate:Date, ClosedDate:Date, Charter:String, CharterNum:Integer, FundingType:String, DOC:Integer, DOCType:String, SOC:Integer, SOCType:String, EdOpsCode:String, EdOpsName:String, EILCode:String, EILName:String, GSoffered:String, GSserved:String, Latitude:Double, Longitude:Double, AdmFName1:String, AdmLName1:String, AdmEmail1:String, AdmFName2:String, AdmLName2:String, AdmEmail2:String, AdmFName3:String, AdmLName3:String, AdmEmail3:String, LastUpdate:Date, Shape:Geometry
   ACAO 'http://localhost:8041'
   count where '1=1': 10650 | returnIdsOnly len 10650 objectIdFieldName 'OBJECTID'
   page (resultRecordCount=5000, no geom): 1000 exceededTransferLimit True
   group StatusType: [('Active', 10636), ('Pending', 14)]
   group EdOpsName: [('Traditional', 9171), ('Continuation School', 480), ('Alternative School of Choice', 261), ('Community Day School', 253), ('Special Education School', 194), ('County Community School', 95), ('Juvenile Court School', 78), (None, 70), ('Opportunity School', 27), ('Home and Hospital', 5), ('ROP', 5), ('Youth Authority School', 4), ('District Special Education Consortia School', 4), ('State Special School', 3)]
   LastUpdate max 2015-01-03T00:00:00Z
   PII: AdmEmail1 IS NOT NULL -> 10564 rows carry an administrator e-mail (values not printed)
   extent 4326 {"xmin": -124.27296000024386, "ymin": 32.54773699966797, "xmax": -78.79796700013318, "ymax": 44.21930499986458, "spatialReference": {"wkid": 4326, "latestWkid": 4326}}
   CORS GET 200 ACAO 'http://localhost:8041' | OPTIONS 200 ACAO 'http://localhost:8041' methods None

### S4 · CSCD 2025 /1 School_Centroids  2026-10-21T13:55:05Z
S4: name 'School_Centroids' | objectIdField 'OBJECTID' | OID-typed ['OBJECTID'] | esriGeometryPoint | maxRecordCount 2000 | capabilities Query | wkid 3857  (0.34s)
   lastEditDate 2026-01-26T22:48:40.368000Z | dataLastEditDate 2026-01-26T22:48:40.368000Z | schemaLastEditDate 2026-01-26T22:48:40.368000Z
   fields (24): OBJECTID:OID, CDSCode:String, CDS_uniq:String, School:String, Status:String, District:String, County:String, Ed_Type:String, Level_:String, GrdOffered:String, GrdServed:String, Charter:String, Street:String, City:String, State:String, Zip:String, Source:String, Locations:String, Stacked:String, Stack_cnt:Integer, PartCount:Integer, Pb_Prv_BIE:String, POINT_X:Double, POINT_Y:Double
   ACAO '*'
   count where '1=1': 10036 | returnIdsOnly len 10036 objectIdFieldName 'OBJECTID'
   page (resultRecordCount=5000, no geom): 2000 exceededTransferLimit True
   group Status: [('Active', 10035), ('Pending', 1)]
   group Ed_Type: [('Traditional', 8851), ('Continuation School', 427), ('Alternative School of Choice', 232), ('Community Day School', 162), ('Special Education School', 150), ('County Community School', 73), ('Regional Occupational Center/Program', 58), ('Juvenile Court School', 51), ('Opportunity School', 20), ('District Special Education Consortia School', 4), ('State Special School', 3), ('Home and Hospital', 3), ('Off-Reservation', 1), ('BIA School', 1)]
   group Level_: [('Elementary', 5012), ('High School', 1919), ('Intermediate/Middle/Junior High', 1390), ('Elementary - Intermediate/Middle/Junior High Combination', 1049), ('Elementary - High Combination', 335), ('Intermediate/Middle/Junior High - High Combination', 331)]
   group Pb_Prv_BIE: [('Public', 10034), ('BIE', 2)]
   group Stacked: [('No', 7738), ('Yes', 2298)]
   extent 4326 {"xmin": -124.28446342437321, "ymin": 32.54752280550823, "xmax": -114.39038467989248, "ymax": 41.989235744176916, "spatialReference": {"wkid": 4326, "latestWkid": 4326}}
   CORS GET 200 ACAO '*' | OPTIONS 200 ACAO '*' methods None
   item 2e8960604b7143828c1c01a724c67960 'California School Campus Database 2025' owner GreenInfoNetwork access public modified 2025-12-16T00:34:05Z
   licenseInfo '' | accessInformation 'None'

### S5 · orgData 'Schools - Public' cde_school_public/0 (AGOL search hit)  2026-10-21T13:55:12Z
S5: name 'cde_school_public' | objectIdField 'OBJECTID' | OID-typed ['OBJECTID'] | esriGeometryPoint | maxRecordCount 2000 | capabilities Query,Extract | wkid 4326  (0.38s)
   lastEditDate 2022-11-03T20:43:41.556000Z | dataLastEditDate 2022-11-03T20:43:41.556000Z | schemaLastEditDate 2022-11-03T20:43:41.556000Z
   fields (48): OBJECTID:OID, cdscode:String, ncesdist:String, ncesschool:String, statustype:String, county:String, district:String, school:String, street:String, streetabr:String, city:String, state_:String, zip:String, mailstreet:String, mailstrabr:String, mailcity:String, mailstate:String, mailzip:String, phone:String, ext:String, faxnumber:String, email:String, website:String, opendate:String, closeddate:String, charter:String, charternum:String, fundingtyp:String, doc:String, doctype:String, soc:String, soctype:String, edopscode:String, edopsname:String, eilcode:String, eilname:String, gsoffered:String, gsserved:String, virtual:String, magnet:String, yrroundyn:String, fdfcdistid:String, latitude:Double, longitude:Double, admfname:String, admlname:String, admemail:String, lastupdate:String
   ACAO '*'
   count where '1=1': 3314 | returnIdsOnly len 3314 objectIdFieldName 'OBJECTID'
   page (resultRecordCount=5000, no geom): 2000 exceededTransferLimit True
   group statustype: [('Active', 3311), ('Pending', 3)]
   group county: [('Santa Clara', 425), ('Alameda', 402), ('Sacramento', 395), ('Contra Costa', 288), ('San Joaquin', 252), ('Stanislaus', 196), ('San Mateo', 180), ('Sonoma', 180), ('Monterey', 156), ('San Francisco', 132), ('Merced', 116), ('Solano', 108), ('Santa Cruz', 86), ('Marin', 79), ('Mendocino', 71), ('Yolo', 67), ('Sutter', 46), ('Lake', 45), ('Napa', 41), ('San Benito', 29), ('Colusa', 20)]
   PII: admemail IS NOT NULL -> 3314 rows carry an administrator e-mail (values not printed)
   extent 4326 {"xmin": -123.89863999999994, "ymin": 35.86331500000006, "xmax": -120.25151999999997, "ymax": 39.91841000000005, "spatialReference": {"wkid": 4326, "latestWkid": 4326}}
   CORS GET 200 ACAO '*' | OPTIONS 200 ACAO '*' methods None
   item d8db4bac652a40e5b68a79ac4fd1ec73 'Schools - Public' owner orgData access public modified 2025-11-13T18:59:46Z
   licenseInfo 'The California School Directory and related public school and district data files (collectively referred to as the “Directory”), contain information about California schools, districts, and school/district administrators that is voluntarily self-reported by lo' … | accessInformation 'California Department of Education, 2022 and Metropolitan Transportation Commission, 2022'

### S6 · gated Cal OES school services  2026-10-21T13:55:19Z
   CA_Schools: {"code": 499, "message": "Token Required", "messageCode": "GWM_0003", "details": ["Token Required"]} ACAO '*'
   Schools: {"code": 499, "message": "Token Required", "messageCode": "GWM_0003", "details": ["Token Required"]} ACAO '*'
   CaliforniaPrivateSchools: [(0, 'CaliforniaPrivateSchools')] ACAO '*'

### S7 · CDE open-school filter on the chosen layer  2026-10-21T13:55:19Z
   Status='Active' 9944 of 9946 | Latitude=0 or NULL 0 | EnrollTotal>0 9946 | Virtual groups [('N', 8566), ('C', 1157), ('V', 168), ('F', 55)]
   sample [{"attributes": {"CDSCode": "01100170112607", "SchoolName": "Envision Academy for Arts & Technology", "SchoolType": "K-12", "SchoolLevel": "Elem-High Combo", "Status": "Active", "Year": "2025-26", "EnrollTotal": 171, "CountyName": "Alameda"}}, {"attributes": {"CDSCode": "01100170123968", "SchoolName": "Community School for Creative Education", "SchoolType": "Elementary", "SchoolLevel": "Elementary", "Status": "Active", "Year": "2025-26", "EnrollTotal": 165, "CountyName": "Alameda"}}]
```

```

### R1 · Caltrans SHN_Lines/0 (State Highway Network)  2026-10-21T13:55:23Z
R1: name 'SHN Lines' | objectIdField 'OBJECTID' | OID-typed ['OBJECTID'] | esriGeometryPolyline | maxRecordCount 2000 | capabilities Query,Extract | wkid 3857  (1.23s)
   lastEditDate None | dataLastEditDate None | schemaLastEditDate None
   copyrightText 'California Department of Transportation (Caltrans)'
   fields (19): OBJECTID:OID, Route:SmallInteger, RteSuffix:String, RouteS:String, PMRouteID:String, County:String, District:SmallInteger, PMPrefix:String, bPM:Double, ePM:Double, PMSuffix:String, bPMc:String, ePMc:String, bOdometer:Double, eOdometer:Double, AlignCode:String, RouteType:String, Direction:String, Shape__Length:Double
   ACAO 'http://localhost:8041'
   count where '1=1': 5266 | returnIdsOnly len 5266 objectIdFieldName 'OBJECTID'
   page (resultRecordCount=5000, no geom): 2000 exceededTransferLimit True
   group RouteType: [('State', 4138), ('Interstate', 584), ('US', 544)]
   group District: [(4, 738), (3, 620), (10, 524), (2, 487), (5, 480), (6, 471), (1, 417), (8, 411), (7, 405), (11, 357), (9, 214), (12, 142)]
   group Direction: [('SB', 1331), ('NB', 1328), ('EB', 1304), ('WB', 1303)]
   group AlignCode: [('Right', 2503), ('Left', 2501), ('Left Independent', 133), ('Right Independent', 129)]
   distinct Route 242
   sample [{"attributes": {"Route": 80, "RouteS": "80", "County": "PLA", "District": 3, "RouteType": "Interstate", "Direction": "WB", "bPM": 18.822, "ePM": 23.612}}, {"attributes": {"Route": 80, "RouteS": "80", "County": "PLA", "District": 3, "RouteType": "Interstate", "Direction": "WB", "bPM": 0.0, "ePM": 18.822}}]
   extent 4326 {"xmin": -124.2648724848089, "ymin": 32.54430676617108, "xmax": -114.29830844383291, "ymax": 42.005476933924854, "spatialReference": {"wkid": 4326, "latestWkid": 4326}}
   CORS GET 200 ACAO 'http://localhost:8041' | OPTIONS 200 ACAO 'http://localhost:8041' methods None
   item c560ab5abb2c489f9110a711618a09ba: {'code': 400, 'messageCode': 'CONT_0001', 'message': 'Item does not exist or is inaccessible.', 'details': []}

### R2 · Caltrans CRS_Functional_Classification/0 (all public roads, FHWA F_System)  2026-10-21T13:55:47Z
R2: name 'CRS - Functional Classification' | objectIdField 'OBJECTID' | OID-typed ['OBJECTID'] | esriGeometryPolyline | maxRecordCount 2000 | capabilities Query,Extract | wkid 3857  (0.80s)
   lastEditDate None | dataLastEditDate None | schemaLastEditDate None
   copyrightText 'California Department of Transportation (Caltrans)'
   fields (7): OBJECTID:OID, EventID:String, RouteID:String, F_System:SmallInteger, Shape__Length:Double, County_label:String, Caltrans_District:SmallInteger
   ACAO 'http://localhost:8041'
   count where '1=1': 779834 | returnIdsOnly len 779834 objectIdFieldName 'OBJECTID'
   page (resultRecordCount=5000, no geom): 2000 exceededTransferLimit True
   group F_System: [(7, 719611), (5, 21337), (4, 12448), (1, 8570), (3, 7715), (2, 7325), (6, 2828)]
   group Caltrans_District: [(7, 133576), (4, 127427), (8, 96645), (3, 74086), (11, 64733), (6, 58927), (12, 51893), (10, 44911), (5, 41559), (2, 40427), (1, 27221), (9, 18250), (0, 179)]
   sample [{"attributes": {"RouteID": "SHS_009._P", "F_System": 4, "County_label": "SANTA CRUZ"}}, {"attributes": {"RouteID": "SHS_009._P", "F_System": 3, "County_label": "SANTA CLARA"}}, {"attributes": {"RouteID": "SHS_009._P", "F_System": 5, "County_label": "SAN MATEO"}}]
   F_System IS NULL 0
   extent 4326 {"xmin": -124.40644184965679, "ymin": 32.53477374102697, "xmax": -114.1349014758983, "ymax": 42.008809273065964, "spatialReference": {"wkid": 4326, "latestWkid": 4326}}
   CORS GET 200 ACAO 'http://localhost:8041' | OPTIONS 200 ACAO 'http://localhost:8041' methods None
   item d32d291e47dc4ebbbd4d4699ca753a49: {'code': 400, 'messageCode': 'CONT_0001', 'message': 'Item does not exist or is inaccessible.', 'details': []}

### R3 · Caltrans All_Roads/0 (LRS network, no class)  2026-10-21T13:56:54Z
R3: name 'All Roads' | objectIdField 'OBJECTID' | OID-typed ['OBJECTID'] | esriGeometryPolyline | maxRecordCount 2000 | capabilities Query,Extract | wkid 3310  (0.82s)
   lastEditDate None | dataLastEditDate None | schemaLastEditDate None
   fields (10): OBJECTID:OID, RouteId:String, LRSFromDate:Date, LRSToDate:Date, CreatedUser:String, CreatedDate:Date, LastEditedUser:String, LastEditedDate:Date, GlobalID:GlobalID, Shape__Length:Double
   ACAO 'http://localhost:8041'
   count where '1=1': 723692 | returnIdsOnly len 723692 objectIdFieldName 'OBJECTID'
   page (resultRecordCount=5000, no geom): 2000 exceededTransferLimit True
   max LastEditedDate 2026-05-21T21:42:07Z | max LRSFromDate 2026-05-14T00:00:00Z | LRSToDate IS NULL 667536
   extent 4326 {"xmin": -124.40644184959577, "ymin": 32.534773741006475, "xmax": -114.1349014755619, "ymax": 42.00880927315726, "spatialReference": {"wkid": 4326, "latestWkid": 4326}}
   CORS GET 200 ACAO 'http://localhost:8041' | OPTIONS 200 ACAO 'http://localhost:8041' methods None
   item 93d1cf08155c4999893318ea33025ec8: {'code': 400, 'messageCode': 'CONT_0001', 'message': 'Item does not exist or is inaccessible.', 'details': []}
```

- **T23** — CDE's layer is **per school year**: the year is in the service name (`SchoolSites2526`) and in
  the `Year` field, so next year is a **new URL** — the live suite fails on a `Year` older than the current
  school year, so the swap is noticed. Filter `Status='Active'`; read `Virtual` (`N` not virtual · `C`
  primarily classroom · `V` primarily virtual · `F` exclusively virtual — no pupils on site) and print it.
  The older statewide school layers are frozen (2018, 2015, a 2022 regional subset), carry an
  administrator e-mail on nearly every row, and two Cal OES school services are token-gated (T26). None is
  bound; no `Adm*` or e-mail field is ever requested.
- **T24** — Caltrans road layers carry a divided state highway **once per carriageway** (`SHN_Lines` by
  `Direction` NB/SB; the functional classification as `SHS_001._P` and `._S`). Summed, every highway
  kilometre counts twice. The app reports **route-km** (one direction per route) and labels the
  all-roads figure *"centreline km"* with state highways counted once.
- **T25** — neither Caltrans layer carries `editingInfo`, and neither item is on ArcGIS Online; the vintage
  is printed as *"undated (Caltrans)"*.

### 4.5 Gated and unreachable (re-test)

`python -I probe.py gated` (twice, minutes apart), then curl:

```

### G · gated re-tests  2026-10-21T14:02:54Z
 2026-10-21T14:02:54Z FEMA NFHL /28 -> status None t=0.47s URLError(ConnectionResetError(10054, 'An existing connection was forcibly closed by the remote host', None, 10054, None))
 2026-10-21T14:02:55Z Cal OES Hospitals -> HTTP 200 t=0.38s ACAO '*' body b'{"error":{"code":499,"message":"Token Required","messageCode":"GWM_0003","details":["Token Required"]}}'

### G · gated re-tests  2026-10-21T14:07:27Z
 2026-10-21T14:07:27Z FEMA NFHL /28 -> status None t=0.38s URLError(ConnectionResetError(10054, 'An existing connection was forcibly closed by the remote host', None, 10054, None))
 2026-10-21T14:07:27Z Cal OES Hospitals -> HTTP 200 t=0.27s ACAO '*' body b'{"error":{"code":499,"message":"Token Required","messageCode":"GWM_0003","details":["Token Required"]}}'
curl 2026-10-21T14:07:27Z
curl: (35) Recv failure: Connection was reset
000 0.311326s
```

- **T20** — FEMA's NFHL host **resets the TCP connection during the TLS handshake** (curl exit 35, Python
  `ConnectionResetError 10054`), on every try today as on every try recorded since August. The service is
  not dead; it is unreachable from this kind of client. It is not proxied (the house server opens no
  sockets) and not silently substituted: the Cal OES extract is shown and labelled as the substitute.
- **T26** — a token gate answers **HTTP 200** with `{"error":{"code":499,"message":"Token Required"}}` — a
  status check calls it healthy. Read the body; a 200 carrying `error` is a failure.

### 4.6 The reference zones — the whole reading, computed

`python -I zone.py` (A, B, the empty zone), `python -I zone_check.py`, `python -I crosswalk.py`, then
`python -I zone2.py` (C, D, E, the combined occupancy table) and `python -I burn2.py` (the burn-scar check).
Zone **A** is the newest Active version of the largest active perimeter, **B** = A + 1 km straight-line,
**C** a drawn rectangle over Paradise (Butte County) — the drawn-zone case with assets inside — **D** = C +
1 km, **E** = A + 5 km. Areas and shares are computed in EPSG:3310 (California Albers, equal-area); every
count is server-side, with the asset lists cross-checked client-side.

```

### ZONE SELECTION · FIRIS combo, displayStatus='Active'  2026-10-21T13:59:42Z
   Active rows 60 | newest per (UPPER(incident_name), source) 13 | distinct UPPER(incident_name) 7: ['BLIND', 'COOLEY', 'HENDERSON', 'NORTE', 'SURGONE', 'TIMBER', 'WILLOW']
   largest newest-per-key perimeter: 'Timber' / 'NIFC' 25435.152717709745 ac 2026-09-16T00:20:00Z
      TIMBER version OID 1479 'CAL FIRE INTEL FLIGHT DATA'   2026-09-29T19:15:00Z 25351.91 ac
      TIMBER version OID 1476 'USFS'                         2026-09-28T20:02:09Z 25349.478290320516 ac
      TIMBER version OID 1473 'USFS'                         2026-09-27T19:59:11Z 25345.616706186516 ac
      TIMBER version OID 1470 'USFS'                         2026-09-26T20:02:28Z 25350.17935900913 ac
      TIMBER version OID 1466 'USFS'                         2026-09-24T22:51:01Z 25512.610792975058 ac
      TIMBER version OID 1462 'USFS'                         2026-09-24T00:24:31Z 25452.380639187068 ac
      TIMBER version OID 1456 'USFS'                         2026-09-21T21:02:25Z 25437.02181734283 ac
      TIMBER version OID 1451 'USFS'                         2026-09-20T21:22:21Z 25436.1927910558 ac
      TIMBER version OID 1449 'USFS'                         2026-09-19T22:02:43Z 25435.571566074024 ac
      TIMBER version OID 1446 'USFS'                         2026-09-19T17:42:26Z 25435.157231478246 ac
      TIMBER version OID 1441 'USFS'                         2026-09-16T21:42:26Z 25435.423863654793 ac
      TIMBER version OID 1366 'NIFC'                         2026-09-16T00:20:00Z 25435.152717709745 ac
      TIMBER version OID 1435 'USFS'                         2026-09-14T21:42:19Z 25426.368745596254 ac
      TIMBER version OID 1432 'USFS'                         2026-09-12T18:02:26Z 25426.24556625932 ac
      TIMBER version OID 1430 'USFS'                         2026-09-11T19:02:23Z 25420.418271630413 ac
      TIMBER version OID 1428 'CAL FIRE INTEL FLIGHT DATA'   2026-09-09T22:21:00Z 25168.19 ac
      TIMBER version OID 1423 'CAL FIRE INTEL FLIGHT DATA'   2026-09-08T19:43:00Z 25164.74 ac
      TIMBER version OID 1420 'CAL FIRE INTEL FLIGHT DATA'   2026-09-07T19:44:00Z 25168.54 ac
      TIMBER version OID 1418 'CAL FIRE INTEL FLIGHT DATA'   2026-09-06T19:43:00Z 25158.47 ac
      TIMBER version OID 1417 'CAL FIRE INTEL FLIGHT DATA'   2026-09-05T19:28:00Z 25147.77 ac
      TIMBER version OID 1412 'CAL FIRE INTEL FLIGHT DATA'   2026-09-03T19:40:00Z 25121.38 ac
      TIMBER version OID 1409 'CAL FIRE INTEL FLIGHT DATA'   2026-09-02T20:10:00Z 25000.63 ac
      TIMBER version OID 1403 'CAL FIRE INTEL FLIGHT DATA'   2026-09-01T20:19:00Z 24999.18 ac
      TIMBER version OID 1401 'CAL FIRE INTEL FLIGHT DATA'   2026-08-31T20:50:00Z 24951.2 ac
      TIMBER version OID 1397 'CAL FIRE INTEL FLIGHT DATA'   2026-08-30T19:09:00Z 24727.93 ac
      TIMBER version OID 1395 'CAL FIRE INTEL FLIGHT DATA'   2026-08-29T23:07:00Z 24601.04 ac
      TIMBER version OID 1393 'CAL FIRE INTEL FLIGHT DATA'   2026-08-29T00:43:00Z 23364.45 ac
      TIMBER version OID 1389 'FIRIS'                        2026-08-26T23:26:25.207000Z 19296.16238977843 ac
      TIMBER version OID 1388 'FIRIS'                        2026-08-26T22:51:30.158000Z 18988.51633676185 ac
      TIMBER version OID 1382 'CAL FIRE INTEL FLIGHT DATA'   2026-08-24T00:19:00Z 12615.53 ac
      TIMBER version OID 1381 'CAL FIRE INTEL FLIGHT DATA'   2026-08-23T19:50:00Z 12108.1 ac
      TIMBER version OID 1371 'CAL FIRE INTEL FLIGHT DATA'   2026-08-18T19:42:00Z 5268.94 ac
      TIMBER version OID 1363 'CAL FIRE INTEL FLIGHT DATA'   2026-08-17T19:05:00Z 5189.32 ac
      TIMBER version OID 1358 'CAL FIRE INTEL FLIGHT DATA'   2026-08-15T20:05:00Z 4868.6 ac
      TIMBER version OID 1355 'CAL FIRE INTEL FLIGHT DATA'   2026-08-15T00:21:10Z 4654.96 ac
      TIMBER version OID 1348 'CAL FIRE INTEL FLIGHT DATA'   2026-08-13T00:55:01Z 4044.7 ac
      TIMBER version OID 1341 'EGP'                          2026-08-12T16:53:12Z 3774.65 ac
      TIMBER version OID 1333 'CAL FIRE INTEL FLIGHT DATA'   2026-08-11T22:55:00Z 2989.07 ac
      TIMBER version OID 1330 'EGP'                          2026-08-11T17:41:21Z 2478.04 ac
      TIMBER version OID 1327 'CAL FIRE INTEL FLIGHT DATA'   2026-08-10T21:46:00Z 1723.38 ac
      TIMBER version OID 1324 'EGP'                          2026-08-10T17:50:03Z 1330.2 ac
      TIMBER version OID 1323 'EGP'                          2026-08-10T05:10:07Z 681.67 ac
      TIMBER version OID 1322 'CAL FIRE INTEL FLIGHT DATA'   2026-08-09T23:13:00Z 376.43 ac
      TIMBER version OID 1318 'FIRIS'                        2026-08-09T19:13:00.648000Z 180.29469349257852 ac
   Inactive TIMBER rows: {'mx': None, 'n': 0}
   ZONE A = newest Active version of TIMBER: OID 1479 | incident_name 'TIMBER' | source 'CAL FIRE INTEL FLIGHT DATA' | poly_DateCurrent 2026-09-29T19:15:00Z | area_acres (record) 25351.91
   age of the perimeter at probe time: 21.8 days
   ZONE B = Zone A buffered 1,000 m straight-line in EPSG:3310 (shapely buffer, quad_segs 16)

######## ZONE A (perimeter)  2026-10-21T13:59:48Z
   zone area (EPSG:3310) 102.595 km² = 25351.9 acres | parts 14 | vertices 10496 | POST body geometry 409417 chars | bounds (-121.7911, 36.1923, -121.6219, 36.3105)

### A (perimeter) · Structures (USA_Structures_View, STATE_FIPS='06', server-side intersects)  2026-10-21T13:59:48Z
   returnCountOnly -> {'count': 13} (1.94s)
   returnIdsOnly -> len 13 objectIdFieldName 'OBJECTID' (2.00s)
   METHOD server-side outStatistics groupBy OCC_CLS (2.27s): [('Residential', 11), ('Unclassified', 2)]  sum 13
   groupBy OCC_CLS,PRIM_OCC (1.92s) — raw values for the ICS-209 Block 30 crosswalk:
      'Residential'    | 'Single Family Dwelling'             | 11
      'Unclassified'   | 'Unclassified'                       | 2
   IMAGE_DATE min 2017-01-30T00:00:00Z max 2017-01-30T00:00:00Z (1.96s)
   POP_MEDIAN IS NOT NULL -> 0 (2.09s)

### A (perimeter) · People ESTIMATE (NRI tracts, areal weighting in EPSG:3310, uniform density assumed)  2026-10-21T14:00:01Z
   NRI intersect -> 2 tracts exceeded None (6.15s)
      TRACTFIPS   | POPULATION | share inside | contribution | NRI_VER
      06053011002 |       2557 |     0.006616 |         16.9 | December 2025
      06053011502 |       1458 |     0.153221 |        223.4 | December 2025
   PEOPLE ESTIMATE raw 240.3 -> 2 significant digits ≈ 240 | tracts touched 2 | tracts only partly inside 2

### A (perimeter) · SVI 2022 (Cal OES CA_SVI_2022_tract, FIPS = NRI TRACTFIPS)  2026-10-21T14:00:07Z
   SVI rows 2 of 2 TRACTFIPS (1.24s)
      06053011002 | RPL_THEMES 0.311 | E_TOTPOP 2487 | NRI POPULATION 2557 | Census Tract 110.02; Monterey County; California
      06053011502 | RPL_THEMES 0.393 | E_TOTPOP 2036 | NRI POPULATION 1458 | Census Tract 115.02; Monterey County; California
   suppressed (-999) 0 [] | unmatched []

### A (perimeter) · Hospitals (HCAI open GAC, LATITUDE<>0)  2026-10-21T14:00:08Z
   server intersects -> 0  (1.92s)
   client cross-check (server bbox 0 candidates -> shapely contains) -> 0 (0.69s) | names agree: True

### A (perimeter) · CAL FIRE facilities (FACILITY_STATUS='Active')  2026-10-21T14:00:11Z
   server intersects -> 0  (1.43s)
   client cross-check (server bbox 0 candidates -> shapely contains) -> 0 (0.64s) | names agree: True

### A (perimeter) · Schools (CDE SchoolSites2526, Status='Active')  2026-10-21T14:00:13Z
   server intersects -> 0  (2.35s)
   client cross-check (server bbox 0 candidates -> shapely contains) -> 0 (0.55s) | names agree: True

### A (perimeter) · Roads — Caltrans SHN_Lines clipped in EPSG:3310  2026-10-21T14:00:16Z
   SHN intersects -> 2 line rows (4.46s) 
      Route     1 State      NB Right                 0.069 km
      Route     1 State      SB Left                  0.069 km
   Route 1 (State): per-direction {NB 0.069, SB 0.069} -> route-km (mean of directions) 0.069
   SHN total route-km 0.069 | carriageway-km (both directions summed) 0.138

### A (perimeter) · Roads — Caltrans CRS_Functional_Classification (all public roads) by F_System, clipped in EPSG:3310  2026-10-21T14:00:20Z
   count intersects 14 (2.94s)
   paged 14 rows via ids (OBJECTID) (5.26s): F4 0.14 km · F7 29.95 km | total 30.09 km

######## ZONE B (perimeter + 1 km)  2026-10-21T14:00:28Z
   zone area (EPSG:3310) 167.197 km² = 41315.2 acres | parts 1 | vertices 783 | POST body geometry 32984 chars | bounds (-121.8022, 36.1833, -121.6108, 36.3195)

### B (perimeter + 1 km) · Structures (USA_Structures_View, STATE_FIPS='06', server-side intersects)  2026-10-21T14:00:28Z
   returnCountOnly -> {'count': 129} (1.08s)
   returnIdsOnly -> len 129 objectIdFieldName 'OBJECTID' (1.11s)
   METHOD server-side outStatistics groupBy OCC_CLS (0.60s): [('Residential', 91), ('Unclassified', 26), ('Commercial', 11), ('Utility and Misc', 1)]  sum 129
   groupBy OCC_CLS,PRIM_OCC (1.04s) — raw values for the ICS-209 Block 30 crosswalk:
      'Commercial'     | 'Entertainment and Recreation'       | 5
      'Commercial'     | 'Professional/Technical Services'    | 4
      'Commercial'     | 'Retail Trade'                       | 2
      'Residential'    | 'Single Family Dwelling'             | 71
      'Residential'    | 'Temporary Lodging'                  | 18
      'Residential'    | 'Manufactured Home'                  | 1
      'Residential'    | 'Multi - Family Dwelling'            | 1
      'Unclassified'   | 'Unclassified'                       | 26
      'Utility and Misc' | 'Ground'                             | 1
   IMAGE_DATE min 2017-01-30T00:00:00Z max 2018-02-03T00:00:00Z (1.20s)
   POP_MEDIAN IS NOT NULL -> 0 (1.03s)

### B (perimeter + 1 km) · People ESTIMATE (NRI tracts, areal weighting in EPSG:3310, uniform density assumed)  2026-10-21T14:00:34Z
   NRI intersect -> 2 tracts exceeded None (1.56s)
      TRACTFIPS   | POPULATION | share inside | contribution | NRI_VER
      06053011002 |       2557 |     0.031351 |         80.2 | December 2025
      06053011502 |       1458 |     0.231136 |        337.0 | December 2025
   PEOPLE ESTIMATE raw 417.2 -> 2 significant digits ≈ 420 | tracts touched 2 | tracts only partly inside 2

### B (perimeter + 1 km) · SVI 2022 (Cal OES CA_SVI_2022_tract, FIPS = NRI TRACTFIPS)  2026-10-21T14:00:36Z
   SVI rows 2 of 2 TRACTFIPS (0.69s)
      06053011002 | RPL_THEMES 0.311 | E_TOTPOP 2487 | NRI POPULATION 2557 | Census Tract 110.02; Monterey County; California
      06053011502 | RPL_THEMES 0.393 | E_TOTPOP 2036 | NRI POPULATION 1458 | Census Tract 115.02; Monterey County; California
   suppressed (-999) 0 [] | unmatched []

### B (perimeter + 1 km) · Hospitals (HCAI open GAC, LATITUDE<>0)  2026-10-21T14:00:37Z
   server intersects -> 0  (1.19s)
   client cross-check (server bbox 0 candidates -> shapely contains) -> 0 (0.67s) | names agree: True

### B (perimeter + 1 km) · CAL FIRE facilities (FACILITY_STATUS='Active')  2026-10-21T14:00:39Z
   server intersects -> 0  (0.53s)
   client cross-check (server bbox 0 candidates -> shapely contains) -> 0 (0.59s) | names agree: True

### B (perimeter + 1 km) · Schools (CDE SchoolSites2526, Status='Active')  2026-10-21T14:00:40Z
   server intersects -> 0  (1.08s)
   client cross-check (server bbox 0 candidates -> shapely contains) -> 0 (0.91s) | names agree: True

### B (perimeter + 1 km) · Roads — Caltrans SHN_Lines clipped in EPSG:3310  2026-10-21T14:00:42Z
   SHN intersects -> 2 line rows (2.83s) 
      Route     1 State      NB Right                15.014 km
      Route     1 State      SB Left                 15.014 km
   Route 1 (State): per-direction {NB 15.014, SB 15.014} -> route-km (mean of directions) 15.014
   SHN total route-km 15.014 | carriageway-km (both directions summed) 30.028

### B (perimeter + 1 km) · Roads — Caltrans CRS_Functional_Classification (all public roads) by F_System, clipped in EPSG:3310  2026-10-21T14:00:44Z
   count intersects 40 (17.70s)
   paged 40 rows via ids (OBJECTID) (5.50s): F4 30.03 km · F7 55.33 km | total 85.36 km

### CHANGE A -> B  2026-10-21T14:01:08Z
   structures 13 -> 129 (+116)
      OCC_CLS 'Commercial'          0 ->     11 (+11)
      OCC_CLS 'Residential'        11 ->     91 (+80)
      OCC_CLS 'Unclassified'        2 ->     26 (+24)
      OCC_CLS 'Utility and Misc'      0 ->      1 (+1)
      PRIM_OCC ('Commercial', 'Entertainment and Recreation')           +5
      PRIM_OCC ('Commercial', 'Professional/Technical Services')        +4
      PRIM_OCC ('Commercial', 'Retail Trade')                           +2
      PRIM_OCC ('Residential', 'Manufactured Home')                     +1
      PRIM_OCC ('Residential', 'Multi - Family Dwelling')               +1
      PRIM_OCC ('Residential', 'Single Family Dwelling')                +60
      PRIM_OCC ('Residential', 'Temporary Lodging')                     +18
      PRIM_OCC ('Unclassified', 'Unclassified')                         +24
      PRIM_OCC ('Utility and Misc', 'Ground')                           +1
   people estimate 240 -> 420 (raw 240.3 -> 417.2, +176.8) | tracts 2 -> 2 new []
   hospitals: 0 -> 0 | added []
   CAL FIRE facilities: 0 -> 0 | added []
   schools: 0 -> 0 | added []
   SHN route-km 0.069 -> 15.014 (+14.945) | by route: 1 +14.945
   all public roads km 30.09 -> 85.36 (+55.27) | by F_System: F4 +29.89, F7 +25.38

### EMPTY ZONE · Pacific box (-126.0, 36.0, -125.9, 36.1) — raw returns  2026-10-21T14:01:08Z
   STRUCT count               (0.80s) -> {"count": 0}
   STRUCT ids                 (0.79s) -> {"objectIdFieldName": "OBJECTID", "objectIds": []}
   STRUCT groupBy OCC_CLS     (2.31s) -> {"objectIdFieldName": "OBJECTID", "uniqueIdField": {"name": "OBJECTID", "isSystemMaintained": true}, "globalIdFieldName": "GlobalID", "geometryProperties": {"shapeAreaFieldName": "Shape__Area", "shapeLengthFieldName": "Shape__Length", "units": "esriMeters"}, "features": []}
   STRUCT min/max IMAGE_DATE  (0.40s) -> {"objectIdFieldName": "OBJECTID", "uniqueIdField": {"name": "OBJECTID", "isSystemMaintained": true}, "globalIdFieldName": "GlobalID", "geometryProperties": {"shapeAreaFieldName": "Shape__Area", "shapeLengthFieldName": "Shape__Length", "units": "esriMeters"}, "geometryType": "esriGeometryPolygon", "s …
   NRI tracts                 (0.73s) -> {"objectIdFieldName": "OBJECTID", "uniqueIdField": {"name": "OBJECTID", "isSystemMaintained": true}, "globalIdFieldName": "", "serverGens": {"minServerGen": 187760764, "serverGen": 187760764}, "features": []}
   HCAI GAC                   (0.75s) -> {"objectIdFieldName": "ObjectId", "uniqueIdField": {"name": "ObjectId", "isSystemMaintained": true}, "globalIdFieldName": "", "features": []}
   CAL FIRE FAC               (0.62s) -> {"objectIdFieldName": "OBJECTID", "uniqueIdField": {"name": "OBJECTID", "isSystemMaintained": true}, "globalIdFieldName": "GlobalID", "features": []}
   CDE schools                (0.56s) -> {"objectIdFieldName": "OBJECTID", "uniqueIdField": {"name": "OBJECTID", "isSystemMaintained": true}, "globalIdFieldName": "", "features": []}
   SHN                        (0.82s) -> {"objectIdFieldName": "OBJECTID", "globalIdFieldName": "", "geometryType": "esriGeometryPolyline", "spatialReference": {"wkid": 102100, "latestWkid": 3857}, "hasM": false, "features": []}
   CRS FC count               (0.81s) -> {"count": 0}
-- done 2026-10-21T14:01:16Z

######## APPENDIX — zone_check.py


### CHECK · CRS_Functional_Classification rows inside Zone B by RouteID  2026-10-21T14:02:14Z
   'MON_CO_COAST RIDGE RD_P'    F7   18.244 km
   'SHS_001._P'                 F4   15.014 km
   'SHS_001._S'                 F4   15.014 km
   'STREET-UNNAMED_121443_P'    F7    8.839 km
   'STREET-UNNAMED_124002_P'    F7    7.244 km
   'MON_CO_PFEIFFER RIDGE RD_P' F7    3.383 km
   'BIKEPED_VENTANA TRL_P'      F7    2.376 km
   'MON_CO_PFEIFFER BIG SUR_P'  F7    2.092 km
   'MON_CO_TERRACE CREEK TRL_P' F7    1.883 km
   'MON_CO_PARTINGTON RIDGE RD_P' F7    1.839 km
   'MON_CO_PFEIFFER BIG SUR_SPUR_1_P' F7    1.443 km
   'MON_CO_PARTINGTON CREEK RD_P' F7    1.083 km
   'MON_CO_S FORK TRL_P'        F7    0.968 km
   'MON_CO_SYCAMORE CANYON RD_P' F7    0.885 km
   'MON_CO_COAST RIDGE RD_SPUR_2_P' F7    0.854 km
   'MON_CO_PFEIFFER BIG SUR_SPUR_3_P' F7    0.535 km
   'MON_CO_CASTRO ARROYO CANYON RD_P' F7    0.461 km
   'STREET-UNNAMED_127214_P'    F7    0.426 km
   'MON_CO_PFEIFFER BIG SUR_SPUR_4_P' F7    0.325 km
   'MON_CO_RANCHO RICO P RD_P'  F7    0.323 km
   'MON_CO_TORRES CANYON RD_P'  F7    0.303 km
   'MON_CO_PFEIFFER BIG SUR_SPUR_2_P' F7    0.298 km
   'STREET-UNNAMED_127099_P'    F7    0.223 km
   'STREET-UNNAMED_124753_P'    F7    0.202 km
   'MON_CO_COASTLANDS RD_P'     F7    0.197 km
   'MON_CO_PFEIFFER BIG SUR_SPUR_5_P' F7    0.196 km
   'MON_CO_PFEIFFER BIG SUR_SPUR_6_P' F7    0.184 km
   'MON_CO_GRANGE RD_P'         F7    0.114 km
   'STREET-UNNAMED_542863_P'    F7    0.102 km
   'STREET-UNNAMED_130205_P'    F7    0.064 km
   'STREET-UNNAMED_542861_P'    F7    0.062 km
   'MON_CO_GRANGE RD_SPUR_1_P'  F7    0.061 km
   'STREET-UNNAMED_126889_P'    F7    0.060 km
   'MON_CO_PFEIFFER RD_P'       F7    0.049 km
   'STREET-UNNAMED_126106_P'    F7    0.012 km

### CHECK · nearest open asset to Zone A (client-side, EPSG:3310 distance to the perimeter)  2026-10-21T14:02:17Z
   HCAI open GAC: 454 rows paged by ObjectId (1.9s) | nearest 3: WESTLAND HOUSE 33.5 km · COMMUNITY HOSPITAL OF THE MONTEREY PENINSULA 34.0 km · SALINAS VALLEY HEALTH MEDICAL CENTER 39.2 km
   CAL FIRE Active: 1566 rows paged by OBJECTID (2.8s) | nearest 3: Little River Hill COM 8.5 km · Pt. Sur COM 10.5 km · Tularcitos FS 15.2 km
   CDE Active: 9944 rows paged by OBJECTID (14.5s) | nearest 3: Captain Cooper Elementary 2.5 km · Tularcitos Elementary 19.3 km · Washington Elementary 25.3 km
-- 2026-10-21T14:02:36Z

### EMPTY ZONE · STRUCT max(IMAGE_DATE) features (untrimmed, inline re-run)  2026-10-21T14:05:08Z
2026-10-21T14:05:08Z [{"attributes": {"mx": null}}]
```

```

### USA_Structures_View groupBy OCC_CLS,PRIM_OCC where STATE_FIPS='06'  2026-10-21T14:02:55Z
   ERROR (56.0s) {'code': 400, 'message': '', 'details': ['Unable to perform query. Please check your parameters.']}

### USA_Structures_View groupBy OCC_CLS,PRIM_OCC where FIPS='06053'  2026-10-21T14:03:51Z
   35 combinations (1.3s) sum 109967
      'Agriculture'      | 'Agriculture'                            | 4540
      'Assembly'         | 'Community Center'                       | 1011
      'Assembly'         | 'Religious'                              | 402
      'Assembly'         | 'Indoor Arena'                           | 2
      'Commercial'       | 'Retail Trade'                           | 2169
      'Commercial'       | 'Professional/Technical Services'        | 798
      'Commercial'       | 'Entertainment and Recreation'           | 461
      'Commercial'       | 'Personal and Repair Services'           | 411
      'Commercial'       | 'Medical Office/Clinic'                  | 163
      'Commercial'       | 'Hospital'                               | 96
      'Commercial'       | 'Theaters'                               | 9
      'Commercial'       | 'Parking'                                | 5
      'Commercial'       | 'Wholesale Trade'                        | 4
      'Commercial'       | 'Banks'                                  | 1
      'Education'        | 'Pre-K - 12 Schools'                     | 965
      'Education'        | 'Colleges/Universities'                  | 562
      'Education'        | 'Other Educational Buildings'            | 184
      'Government'       | 'Non-Civilian Structures'                | 910
      'Government'       | 'Emergency Response'                     | 62
      'Government'       | 'General Services'                       | 11
      'Industrial'       | 'Light'                                  | 1032
      'Industrial'       | 'Food/Drugs/Chemicals'                   | 322
      'Industrial'       | 'Heavy'                                  | 49
      'Industrial'       | 'Metals/Minerals Processing'             | 22
      'Residential'      | 'Single Family Dwelling'                 | 75531
      'Residential'      | 'Multi - Family Dwelling'                | 10949
      'Residential'      | 'Manufactured Home'                      | 3258
      'Residential'      | 'Unclassified'                           | 1663
      'Residential'      | 'Temporary Lodging'                      | 646
      'Residential'      | 'Institutional Dormitory'                | 147
      'Residential'      | 'Nursing Home'                           | 47
      'Unclassified'     | 'Unclassified'                           | 3112
      'Utility and Misc' | 'Ground'                                 | 277
      'Utility and Misc' | 'Aviation'                               | 140
      'Utility and Misc' | 'Energy Control Monitoring'              | 6
```

```

### ZONE DEFINITIONS  2026-10-21T14:14:26Z
   C = bbox (-121.65, 39.73, -121.55, 39.80) Paradise, Butte County (drawn-zone stand-in) | D = C + 1,000 m (EPSG:3310)
   A = FIRIS OID 1479 TIMBER CAL FIRE INTEL FLIGHT DATA 2026-09-29T19:15:00Z 25351.91 ac | B = A + 1,000 m | E = A + 5,000 m

######## ZONE C (Paradise bbox)  2026-10-21T14:14:29Z
   zone area (EPSG:3310) 66.596 km² = 16456.2 acres | parts 1 | vertices 5 | POST body geometry 137 chars | bounds (-121.65, 39.73, -121.55, 39.8)

### C (Paradise bbox) · Structures (USA_Structures_View, STATE_FIPS='06', server-side intersects)  2026-10-21T14:14:29Z
   returnCountOnly -> {'count': 9075} (0.89s)
   returnIdsOnly -> len 9075 objectIdFieldName 'OBJECTID' (1.26s)
   METHOD server-side outStatistics groupBy OCC_CLS (0.77s): [('Residential', 5986), ('Unclassified', 2678), ('Commercial', 282), ('Education', 57), ('Assembly', 54), ('Industrial', 14), ('Government', 4)]  sum 9075
   groupBy OCC_CLS,PRIM_OCC (0.78s) — raw values for the ICS-209 Block 30 crosswalk:
      'Assembly'       | 'Religious'                          | 54
      'Commercial'     | 'Personal and Repair Services'       | 125
      'Commercial'     | 'Retail Trade'                       | 97
      'Commercial'     | 'Professional/Technical Services'    | 49
      'Commercial'     | 'Entertainment and Recreation'       | 8
      'Commercial'     | 'Medical Office/Clinic'              | 2
      'Commercial'     | 'Hospital'                           | 1
      'Education'      | 'Pre-K - 12 Schools'                 | 52
      'Education'      | 'Other Educational Buildings'        | 5
      'Government'     | 'Emergency Response'                 | 3
      'Government'     | 'General Services'                   | 1
      'Industrial'     | 'Light'                              | 14
      'Residential'    | 'Single Family Dwelling'             | 3019
      'Residential'    | 'Unclassified'                       | 2241
      'Residential'    | 'Manufactured Home'                  | 436
      'Residential'    | 'Multi - Family Dwelling'            | 281
      'Residential'    | 'Nursing Home'                       | 9
      'Unclassified'   | 'Unclassified'                       | 2678
   IMAGE_DATE min 2014-07-25T00:00:00Z max 2018-09-10T00:00:00Z (0.76s)
   POP_MEDIAN IS NOT NULL -> 0 (0.82s)

### C (Paradise bbox) · People ESTIMATE (NRI tracts, areal weighting in EPSG:3310, uniform density assumed)  2026-10-21T14:14:34Z
   NRI intersect -> 10 tracts exceeded None (1.57s)
      TRACTFIPS   | POPULATION | share inside | contribution | NRI_VER
      06007001601 |       1696 |     0.000336 |          0.6 | December 2025
      06007001602 |       3738 |     0.001670 |          6.2 | December 2025
      06007001702 |       3574 |     0.217083 |        775.9 | December 2025
      06007001800 |        840 |     0.858362 |        721.0 | December 2025
      06007001900 |        675 |     0.870669 |        587.7 | December 2025
      06007002000 |        886 |     1.000000 |        886.0 | December 2025
      06007002100 |        926 |     0.750975 |        695.4 | December 2025
      06007002200 |       1791 |     0.060858 |        109.0 | December 2025
      06007002300 |       1851 |     0.109987 |        203.6 | December 2025
      06007002401 |       1418 |     0.017922 |         25.4 | December 2025
   PEOPLE ESTIMATE raw 4010.8 -> 2 significant digits ≈ 4,000 | tracts touched 10 | tracts only partly inside 9

### C (Paradise bbox) · SVI 2022 (Cal OES CA_SVI_2022_tract, FIPS = NRI TRACTFIPS)  2026-10-21T14:14:36Z
   SVI rows 10 of 10 TRACTFIPS (0.74s)
      06007001601 | RPL_THEMES 0.2616 | E_TOTPOP 1910 | NRI POPULATION 1696 | Census Tract 16.01; Butte County; California
      06007001602 | RPL_THEMES 0.2402 | E_TOTPOP 3122 | NRI POPULATION 3738 | Census Tract 16.02; Butte County; California
      06007001702 | RPL_THEMES 0.5734 | E_TOTPOP 4450 | NRI POPULATION 3574 | Census Tract 17.02; Butte County; California
      06007001800 | RPL_THEMES 0.7941 | E_TOTPOP 1403 | NRI POPULATION 840 | Census Tract 18; Butte County; California
      06007001900 | RPL_THEMES 0.4303 | E_TOTPOP 1006 | NRI POPULATION 675 | Census Tract 19; Butte County; California
      06007002000 | RPL_THEMES 0.2804 | E_TOTPOP 1391 | NRI POPULATION 886 | Census Tract 20; Butte County; California
      06007002100 | RPL_THEMES 0.8426 | E_TOTPOP 1393 | NRI POPULATION 926 | Census Tract 21; Butte County; California
      06007002200 | RPL_THEMES 0.2269 | E_TOTPOP 2109 | NRI POPULATION 1791 | Census Tract 22; Butte County; California
      06007002300 | RPL_THEMES 0.7785 | E_TOTPOP 1823 | NRI POPULATION 1851 | Census Tract 23; Butte County; California
      06007002401 | RPL_THEMES 0.5789 | E_TOTPOP 1016 | NRI POPULATION 1418 | Census Tract 24.01; Butte County; California
   suppressed (-999) 0 [] | unmatched []

### C (Paradise bbox) · Hospitals (HCAI open GAC, LATITUDE<>0)  2026-10-21T14:14:37Z
   server intersects -> 0  (0.76s)
   client cross-check (server bbox 0 candidates -> shapely contains) -> 0 (0.69s) | names agree: True

### C (Paradise bbox) · CAL FIRE facilities (FACILITY_STATUS='Active')  2026-10-21T14:14:38Z
   server intersects -> 3  (0.73s)
      {"NAME": "Paradise Fire Department Station 82", "TYPE": "FSA", "UNIT": "PRA"}
      {"NAME": "Paradise FS", "TYPE": "FSB", "UNIT": "BTU"}
      {"NAME": "Paradise Fire Department Station 81", "TYPE": "FSA", "UNIT": "PRA"}
   client cross-check (server bbox 3 candidates -> shapely contains) -> 3 (0.58s) | names agree: True

### C (Paradise bbox) · Schools (CDE SchoolSites2526, Status='Active')  2026-10-21T14:14:40Z
   server intersects -> 8  (3.74s)
      {"SchoolName": "Paradise Ridge Elementary", "SchoolType": "Elementary", "Virtual": "N", "EnrollTotal": 529, "CDSCode": "04615310139329"}
      {"SchoolName": "Children's Community Charter", "SchoolType": "Elementary", "Virtual": "N", "EnrollTotal": 220, "CDSCode": "04615316113765"}
      {"SchoolName": "Paradise Junior High", "SchoolType": "Middle", "Virtual": "C", "EnrollTotal": 223, "CDSCode": "04615316003321"}
      {"SchoolName": "Paradise Charter Middle", "SchoolType": "Middle", "Virtual": "N", "EnrollTotal": 145, "CDSCode": "04615316112999"}
      {"SchoolName": "Ridgeview High (Continuation)", "SchoolType": "Continuation", "Virtual": "C", "EnrollTotal": 56, "CDSCode": "04615310432856"}
      {"SchoolName": "Paradise eLearning Academy", "SchoolType": "K-12", "Virtual": "V", "EnrollTotal": 32, "CDSCode": "04615310121715"}
      {"SchoolName": "HomeTech Charter", "SchoolType": "K-12", "Virtual": "N", "EnrollTotal": 145, "CDSCode": "04615316112585"}
      {"SchoolName": "Paradise Senior High", "SchoolType": "High", "Virtual": "C", "EnrollTotal": 502, "CDSCode": "04615310437350"}
   client cross-check (server bbox 8 candidates -> shapely contains) -> 8 (2.57s) | names agree: True

### C (Paradise bbox) · Roads — Caltrans SHN_Lines clipped in EPSG:3310  2026-10-21T14:14:46Z
   SHN intersects -> 2 line rows (0.84s) 
      Route   191 State      NB Right                 2.685 km
      Route   191 State      SB Left                  2.685 km
   Route 191 (State): per-direction {NB 2.685, SB 2.685} -> route-km (mean of directions) 2.685
   SHN total route-km 2.685 | carriageway-km (both directions summed) 5.370

### C (Paradise bbox) · Roads — Caltrans CRS_Functional_Classification (all public roads) by F_System, clipped in EPSG:3310  2026-10-21T14:14:47Z
   count intersects 983 (0.88s)
   paged 983 rows via ids (OBJECTID) (8.57s): F3 22.13 km · F4 7.85 km · F5 36.43 km · F7 252.58 km | total 319.00 km

######## ZONE D (C + 1 km)  2026-10-21T14:14:56Z
   zone area (EPSG:3310) 102.413 km² = 25306.8 acres | parts 1 | vertices 69 | POST body geometry 2945 chars | bounds (-121.6617, 39.721, -121.5383, 39.809)

### D (C + 1 km) · Structures (USA_Structures_View, STATE_FIPS='06', server-side intersects)  2026-10-21T14:14:56Z
   returnCountOnly -> {'count': 10233} (0.79s)
   returnIdsOnly -> len 10233 objectIdFieldName 'OBJECTID' (2.81s)
   METHOD server-side outStatistics groupBy OCC_CLS (1.12s): [('Residential', 6724), ('Unclassified', 3068), ('Commercial', 301), ('Education', 60), ('Assembly', 59), ('Industrial', 14), ('Government', 4), ('Agriculture', 3)]  sum 10233
   groupBy OCC_CLS,PRIM_OCC (0.77s) — raw values for the ICS-209 Block 30 crosswalk:
      'Agriculture'    | 'Agriculture'                        | 3
      'Assembly'       | 'Religious'                          | 59
      'Commercial'     | 'Personal and Repair Services'       | 141
      'Commercial'     | 'Retail Trade'                       | 100
      'Commercial'     | 'Professional/Technical Services'    | 49
      'Commercial'     | 'Entertainment and Recreation'       | 8
      'Commercial'     | 'Medical Office/Clinic'              | 2
      'Commercial'     | 'Hospital'                           | 1
      'Education'      | 'Pre-K - 12 Schools'                 | 55
      'Education'      | 'Other Educational Buildings'        | 5
      'Government'     | 'Emergency Response'                 | 3
      'Government'     | 'General Services'                   | 1
      'Industrial'     | 'Light'                              | 14
      'Residential'    | 'Single Family Dwelling'             | 3435
      'Residential'    | 'Unclassified'                       | 2493
      'Residential'    | 'Manufactured Home'                  | 478
      'Residential'    | 'Multi - Family Dwelling'            | 309
      'Residential'    | 'Nursing Home'                       | 9
      'Unclassified'   | 'Unclassified'                       | 3068
   IMAGE_DATE min 2014-07-25T00:00:00Z max 2018-09-10T00:00:00Z (0.70s)
   POP_MEDIAN IS NOT NULL -> 0 (0.77s)

### D (C + 1 km) · People ESTIMATE (NRI tracts, areal weighting in EPSG:3310, uniform density assumed)  2026-10-21T14:15:03Z
   NRI intersect -> 10 tracts exceeded None (1.63s)
      TRACTFIPS   | POPULATION | share inside | contribution | NRI_VER
      06007001601 |       1696 |     0.010016 |         17.0 | December 2025
      06007001602 |       3738 |     0.007147 |         26.7 | December 2025
      06007001702 |       3574 |     0.380115 |       1358.5 | December 2025
      06007001800 |        840 |     0.969773 |        814.6 | December 2025
      06007001900 |        675 |     0.951139 |        642.0 | December 2025
      06007002000 |        886 |     1.000000 |        886.0 | December 2025
      06007002100 |        926 |     0.928577 |        859.9 | December 2025
      06007002200 |       1791 |     0.104248 |        186.7 | December 2025
      06007002300 |       1851 |     0.165739 |        306.8 | December 2025
      06007002401 |       1418 |     0.040613 |         57.6 | December 2025
   PEOPLE ESTIMATE raw 5155.8 -> 2 significant digits ≈ 5,200 | tracts touched 10 | tracts only partly inside 9

### D (C + 1 km) · SVI 2022 (Cal OES CA_SVI_2022_tract, FIPS = NRI TRACTFIPS)  2026-10-21T14:15:05Z
   SVI rows 10 of 10 TRACTFIPS (0.86s)
      06007001601 | RPL_THEMES 0.2616 | E_TOTPOP 1910 | NRI POPULATION 1696 | Census Tract 16.01; Butte County; California
      06007001602 | RPL_THEMES 0.2402 | E_TOTPOP 3122 | NRI POPULATION 3738 | Census Tract 16.02; Butte County; California
      06007001702 | RPL_THEMES 0.5734 | E_TOTPOP 4450 | NRI POPULATION 3574 | Census Tract 17.02; Butte County; California
      06007001800 | RPL_THEMES 0.7941 | E_TOTPOP 1403 | NRI POPULATION 840 | Census Tract 18; Butte County; California
      06007001900 | RPL_THEMES 0.4303 | E_TOTPOP 1006 | NRI POPULATION 675 | Census Tract 19; Butte County; California
      06007002000 | RPL_THEMES 0.2804 | E_TOTPOP 1391 | NRI POPULATION 886 | Census Tract 20; Butte County; California
      06007002100 | RPL_THEMES 0.8426 | E_TOTPOP 1393 | NRI POPULATION 926 | Census Tract 21; Butte County; California
      06007002200 | RPL_THEMES 0.2269 | E_TOTPOP 2109 | NRI POPULATION 1791 | Census Tract 22; Butte County; California
      06007002300 | RPL_THEMES 0.7785 | E_TOTPOP 1823 | NRI POPULATION 1851 | Census Tract 23; Butte County; California
      06007002401 | RPL_THEMES 0.5789 | E_TOTPOP 1016 | NRI POPULATION 1418 | Census Tract 24.01; Butte County; California
   suppressed (-999) 0 [] | unmatched []

### D (C + 1 km) · Hospitals (HCAI open GAC, LATITUDE<>0)  2026-10-21T14:15:06Z
   server intersects -> 0  (0.78s)
   client cross-check (server bbox 0 candidates -> shapely contains) -> 0 (0.65s) | names agree: True

### D (C + 1 km) · CAL FIRE facilities (FACILITY_STATUS='Active')  2026-10-21T14:15:07Z
   server intersects -> 3  (0.59s)
      {"NAME": "Paradise Fire Department Station 82", "TYPE": "FSA", "UNIT": "PRA"}
      {"NAME": "Paradise FS", "TYPE": "FSB", "UNIT": "BTU"}
      {"NAME": "Paradise Fire Department Station 81", "TYPE": "FSA", "UNIT": "PRA"}
   client cross-check (server bbox 4 candidates -> shapely contains) -> 3 (0.59s) | names agree: True

### D (C + 1 km) · Schools (CDE SchoolSites2526, Status='Active')  2026-10-21T14:15:08Z
   server intersects -> 8  (1.60s)
      {"SchoolName": "Paradise Ridge Elementary", "SchoolType": "Elementary", "Virtual": "N", "EnrollTotal": 529, "CDSCode": "04615310139329"}
      {"SchoolName": "Children's Community Charter", "SchoolType": "Elementary", "Virtual": "N", "EnrollTotal": 220, "CDSCode": "04615316113765"}
      {"SchoolName": "Paradise Junior High", "SchoolType": "Middle", "Virtual": "C", "EnrollTotal": 223, "CDSCode": "04615316003321"}
      {"SchoolName": "Paradise Charter Middle", "SchoolType": "Middle", "Virtual": "N", "EnrollTotal": 145, "CDSCode": "04615316112999"}
      {"SchoolName": "Ridgeview High (Continuation)", "SchoolType": "Continuation", "Virtual": "C", "EnrollTotal": 56, "CDSCode": "04615310432856"}
      {"SchoolName": "Paradise eLearning Academy", "SchoolType": "K-12", "Virtual": "V", "EnrollTotal": 32, "CDSCode": "04615310121715"}
      {"SchoolName": "HomeTech Charter", "SchoolType": "K-12", "Virtual": "N", "EnrollTotal": 145, "CDSCode": "04615316112585"}
      {"SchoolName": "Paradise Senior High", "SchoolType": "High", "Virtual": "C", "EnrollTotal": 502, "CDSCode": "04615310437350"}
   client cross-check (server bbox 8 candidates -> shapely contains) -> 8 (2.89s) | names agree: True

### D (C + 1 km) · Roads — Caltrans SHN_Lines clipped in EPSG:3310  2026-10-21T14:15:13Z
   SHN intersects -> 2 line rows (0.85s) 
      Route   191 State      NB Right                 3.711 km
      Route   191 State      SB Left                  3.711 km
   Route 191 (State): per-direction {NB 3.711, SB 3.711} -> route-km (mean of directions) 3.711
   SHN total route-km 3.711 | carriageway-km (both directions summed) 7.421

### D (C + 1 km) · Roads — Caltrans CRS_Functional_Classification (all public roads) by F_System, clipped in EPSG:3310  2026-10-21T14:15:14Z
   count intersects 1121 (0.87s)
   paged 1121 rows via ids (OBJECTID) (19.72s): F3 24.88 km · F4 10.59 km · F5 41.45 km · F6 0.48 km · F7 308.68 km | total 386.07 km

### CHANGE C -> D  2026-10-21T14:15:34Z
   structures 9075 -> 10233 (+1158)
      OCC_CLS 'Agriculture'           0 ->      3 (+3)
      OCC_CLS 'Assembly'             54 ->     59 (+5)
      OCC_CLS 'Commercial'          282 ->    301 (+19)
      OCC_CLS 'Education'            57 ->     60 (+3)
      OCC_CLS 'Government'            4 ->      4 (+0)
      OCC_CLS 'Industrial'           14 ->     14 (+0)
      OCC_CLS 'Residential'        5986 ->   6724 (+738)
      OCC_CLS 'Unclassified'       2678 ->   3068 (+390)
   people estimate 4,000 -> 5,200 (raw 4010.8 -> 5155.8) | tracts 10 -> 10 new []
   hospitals: 0 -> 0 | added []
   CAL FIRE facilities: 3 -> 3 | added []
   schools: 8 -> 8 | added []
   SHN route-km 2.685 -> 3.711 | by route: 191 2.685->3.711

### BURN-SCAR · C (Paradise bbox) · CAL FIRE California_Historic_Fire_Perimeters/0 with YEAR_ > year(max IMAGE_DATE in zone)  2026-10-21T14:15:34Z
   footprints max IMAGE_DATE 2018-09-10T00:00:00Z -> imagery year 2018 (0.87s)
   perimeters intersecting zone with YEAR_ > 2018: 0  (0.31s)

### BURN-SCAR · A (TIMBER perimeter) · CAL FIRE California_Historic_Fire_Perimeters/0 with YEAR_ > year(max IMAGE_DATE in zone)  2026-10-21T14:15:35Z
   footprints max IMAGE_DATE 2017-01-30T00:00:00Z -> imagery year 2017 (1.94s)
   perimeters intersecting zone with YEAR_ > 2017: 0  (1.64s)

######## ZONE E (TIMBER A + 5 km)  2026-10-21T14:15:39Z
   zone area (EPSG:3310) 428.314 km² = 105838.6 acres | parts 1 | vertices 237 | POST body geometry 10020 chars | bounds (-121.8468, 36.1473, -121.5663, 36.3555)

### E (TIMBER A + 5 km) · Structures (USA_Structures_View, STATE_FIPS='06', server-side intersects)  2026-10-21T14:15:39Z
   returnCountOnly -> {'count': 362} (0.78s)
   returnIdsOnly -> len 362 objectIdFieldName 'OBJECTID' (0.35s)
   METHOD server-side outStatistics groupBy OCC_CLS (0.73s): [('Residential', 287), ('Unclassified', 56), ('Commercial', 16), ('Education', 1), ('Government', 1), ('Utility and Misc', 1)]  sum 362
   groupBy OCC_CLS,PRIM_OCC (0.75s) — raw values for the ICS-209 Block 30 crosswalk:
      'Commercial'     | 'Professional/Technical Services'    | 7
      'Commercial'     | 'Entertainment and Recreation'       | 5
      'Commercial'     | 'Retail Trade'                       | 4
      'Education'      | 'Other Educational Buildings'        | 1
      'Government'     | 'Emergency Response'                 | 1
      'Residential'    | 'Single Family Dwelling'             | 241
      'Residential'    | 'Temporary Lodging'                  | 42
      'Residential'    | 'Multi - Family Dwelling'            | 2
      'Residential'    | 'Manufactured Home'                  | 2
      'Unclassified'   | 'Unclassified'                       | 56
      'Utility and Misc' | 'Ground'                             | 1
   IMAGE_DATE min 2017-01-30T00:00:00Z max 2018-09-09T00:00:00Z (0.34s)
   POP_MEDIAN IS NOT NULL -> 0 (0.83s)

### E (TIMBER A + 5 km) · People ESTIMATE (NRI tracts, areal weighting in EPSG:3310, uniform density assumed)  2026-10-21T14:15:43Z
   NRI intersect -> 2 tracts exceeded None (1.42s)
      TRACTFIPS   | POPULATION | share inside | contribution | NRI_VER
      06053011002 |       2557 |     0.171246 |        437.9 | December 2025
      06053011502 |       1458 |     0.446675 |        651.3 | December 2025
   PEOPLE ESTIMATE raw 1089.1 -> 2 significant digits ≈ 1,100 | tracts touched 2 | tracts only partly inside 2

### E (TIMBER A + 5 km) · SVI 2022 (Cal OES CA_SVI_2022_tract, FIPS = NRI TRACTFIPS)  2026-10-21T14:15:44Z
   SVI rows 2 of 2 TRACTFIPS (0.78s)
      06053011002 | RPL_THEMES 0.311 | E_TOTPOP 2487 | NRI POPULATION 2557 | Census Tract 110.02; Monterey County; California
      06053011502 | RPL_THEMES 0.393 | E_TOTPOP 2036 | NRI POPULATION 1458 | Census Tract 115.02; Monterey County; California
   suppressed (-999) 0 [] | unmatched []

### E (TIMBER A + 5 km) · Hospitals (HCAI open GAC, LATITUDE<>0)  2026-10-21T14:15:45Z
   server intersects -> 0  (0.85s)
   client cross-check (server bbox 0 candidates -> shapely contains) -> 0 (0.90s) | names agree: True

### E (TIMBER A + 5 km) · CAL FIRE facilities (FACILITY_STATUS='Active')  2026-10-21T14:15:47Z
   server intersects -> 0  (0.58s)
   client cross-check (server bbox 0 candidates -> shapely contains) -> 0 (0.30s) | names agree: True

### E (TIMBER A + 5 km) · Schools (CDE SchoolSites2526, Status='Active')  2026-10-21T14:15:48Z
   server intersects -> 1  (3.82s)
      {"SchoolName": "Captain Cooper Elementary", "SchoolType": "Elementary", "Virtual": "N", "EnrollTotal": 52, "CDSCode": "27659876026025"}
   client cross-check (server bbox 1 candidates -> shapely contains) -> 1 (1.05s) | names agree: True

### E (TIMBER A + 5 km) · Roads — Caltrans SHN_Lines clipped in EPSG:3310  2026-10-21T14:15:53Z
   SHN intersects -> 2 line rows (2.67s) 
      Route     1 State      NB Right                24.115 km
      Route     1 State      SB Left                 24.115 km
   Route 1 (State): per-direction {NB 24.115, SB 24.115} -> route-km (mean of directions) 24.115
   SHN total route-km 24.115 | carriageway-km (both directions summed) 48.230

### E (TIMBER A + 5 km) · Roads — Caltrans CRS_Functional_Classification (all public roads) by F_System, clipped in EPSG:3310  2026-10-21T14:15:55Z
   count intersects 58 (1.00s)
   paged 58 rows via ids (OBJECTID) (13.17s): F4 48.23 km · F7 115.78 km | total 164.01 km

### CHANGE B (+1 km) -> E (+5 km)  2026-10-21T14:16:09Z
   structures 129 -> 362 (+233)
      ('Commercial', 'Professional/Technical Services')                4 ->     7 (+3)
      ('Commercial', 'Retail Trade')                                   2 ->     4 (+2)
      ('Education', 'Other Educational Buildings')                     0 ->     1 (+1)
      ('Government', 'Emergency Response')                             0 ->     1 (+1)
      ('Residential', 'Manufactured Home')                             1 ->     2 (+1)
      ('Residential', 'Multi - Family Dwelling')                       1 ->     2 (+1)
      ('Residential', 'Single Family Dwelling')                       71 ->   241 (+170)
      ('Residential', 'Temporary Lodging')                            18 ->    42 (+24)
      ('Unclassified', 'Unclassified')                                26 ->    56 (+30)
   people estimate B 420 (raw 417.2, zone.py 14:00:34Z) -> E 1,100 (raw 1089.1)
   assets in E: hospitals [] | CAL FIRE [] | schools ['Captain Cooper Elementary'] (B had 0 / 0 / 0)

### COMBINED OCC_CLS x PRIM_OCC across zones A-E (structures, STATE_FIPS='06')  2026-10-21T14:16:11Z
   OCC_CLS            | PRIM_OCC                             |     A |     B |     C |     D |     E
   Agriculture        | Agriculture                          |     0 |     0 |     0 |     3 |     0
   Assembly           | Religious                            |     0 |     0 |    54 |    59 |     0
   Commercial         | Entertainment and Recreation         |     0 |     5 |     8 |     8 |     5
   Commercial         | Hospital                             |     0 |     0 |     1 |     1 |     0
   Commercial         | Medical Office/Clinic                |     0 |     0 |     2 |     2 |     0
   Commercial         | Personal and Repair Services         |     0 |     0 |   125 |   141 |     0
   Commercial         | Professional/Technical Services      |     0 |     4 |    49 |    49 |     7
   Commercial         | Retail Trade                         |     0 |     2 |    97 |   100 |     4
   Education          | Other Educational Buildings          |     0 |     0 |     5 |     5 |     1
   Education          | Pre-K - 12 Schools                   |     0 |     0 |    52 |    55 |     0
   Government         | Emergency Response                   |     0 |     0 |     3 |     3 |     1
   Government         | General Services                     |     0 |     0 |     1 |     1 |     0
   Industrial         | Light                                |     0 |     0 |    14 |    14 |     0
   Residential        | Manufactured Home                    |     0 |     1 |   436 |   478 |     2
   Residential        | Multi - Family Dwelling              |     0 |     1 |   281 |   309 |     2
   Residential        | Nursing Home                         |     0 |     0 |     9 |     9 |     0
   Residential        | Single Family Dwelling               |    11 |    71 |  3019 |  3435 |   241
   Residential        | Temporary Lodging                    |     0 |    18 |     0 |     0 |    42
   Residential        | Unclassified                         |     0 |     0 |  2241 |  2493 |     0
   Unclassified       | Unclassified                         |     2 |    26 |  2678 |  3068 |    56
   Utility and Misc   | Ground                               |     0 |     1 |     0 |     0 |     1
   TOTAL              |                                      |    13 |   129 |  9075 | 10233 |   362   (21 distinct pairs)
-- done 2026-10-21T14:16:13Z

######## ADDENDUM — burn2.py (the YEAR_ > imagery-year rule above missed a same-year fire)

### BURN-SCAR (corrected) · C (Paradise bbox) · YEAR_ >= imagery year, then ALARM_DATE > max IMAGE_DATE (server where, timestamp literal)  2026-10-21T14:16:39Z
   where 'YEAR_ >= 2018' -> 1 (5.01s) CAMP 2018 2018-11-08T00:00:00Z
   where "ALARM_DATE > timestamp '2018-09-10 00:00:00'" -> 1 (5.25s) CAMP 2018 2018-11-08T00:00:00Z
   where "YEAR_ >= 2018 AND (ALARM_DATE > timestamp '2018-09-10 00:00:00' OR ALARM_DATE IS NULL)" -> 1 (0.52s) CAMP 2018 2018-11-08T00:00:00Z
      FIRE_NAME 'CAMP' | YEAR_ 2018 | ALARM_DATE 2018-11-08T00:00:00Z | GIS_ACRES 153335.6 | OID 2879 | share of zone burned 0.9992
   SERVER: footprints intersecting (burn perimeters ∩ zone) 9074 of 9075 (0.79s; geometry 25 vertices)
   CLIENT: footprint LATITUDE/LONGITUDE inside 9064 of 9075 (centroid-in-polygon)

### BURN-SCAR (corrected) · A (TIMBER perimeter) · YEAR_ >= imagery year, then ALARM_DATE > max IMAGE_DATE (server where, timestamp literal)  2026-10-21T14:17:02Z
   where 'YEAR_ >= 2017' -> 0 (1.37s) 
   where "ALARM_DATE > timestamp '2017-01-30 00:00:00'" -> 0 (2.38s) 
   where "YEAR_ >= 2017 AND (ALARM_DATE > timestamp '2017-01-30 00:00:00' OR ALARM_DATE IS NULL)" -> 0 (1.40s) 
   no post-imagery perimeter in zone
-- done 2026-10-21T14:17:11Z
```

What this proves, and the traps it found:

- **The reading works end to end on a live perimeter and on a drawn zone.** A (TIMBER, 102.6 km²): 13
  footprints, people (estimated) 240, nothing named inside. B (+ 1 km): 129 footprints, 420 people (est.),
  Route 1 for 15.0 route-km. E (+ 5 km): 362 footprints, 1,100 people (est.), and the first named asset —
  **Captain Cooper Elementary** (52 pupils). C (Paradise, 66.6 km²): 9,075 footprints, people (estimated)
  4,000 over 10 tracts (9 partly inside), **3 CAL FIRE facilities** (Paradise Fire Department Stations 81
  and 82, Paradise FS) and **8 public schools** (one primarily virtual). D (+ 1 km): 10,233 footprints, 5,200
  people (est.), no new named asset.
- **T9** — **the footprints pre-date the fire that burned them.** In C, imagery runs 2014-07-25 →
  2018-09-10; the **CAMP** fire (alarm 2018-11-08, 153,335.6 ac) covers 99.9 % of the zone, and **9,074 of
  9,075** footprints intersect it. Without the caveat, the app would report nine thousand threatened
  structures in a town most of which burned eight years ago. Every count prints its imagery range, and the
  burn-scar line fires on **`ALARM_DATE` > the newest `IMAGE_DATE`** — a test by year alone (`YEAR_ >
  2018`) returns **0** and misses it (T27).
- **T27** — the historic perimeters are an **annual release whose newest year is 2025**: the current
  season's fires are never in it (the live layers carry them), `YEAR_` is a small integer, not a date, and
  `ALARM_DATE` is missing on about a quarter of rows (the check treats a null alarm date in a qualifying
  year as a match and says *"date not published"*).
- **T10** — `POP_MEDIAN` is populated on **0** footprints in all five zones: people never come from the
  footprints.
- **T11** — `OCC_CLS='Residential'` includes **Temporary Lodging, Nursing Home and Institutional
  Dormitory**, and in C **2,241 of 9,075 footprints (25 %)** are `Residential` / `Unclassified` — a house of
  unknown type. The 209 crosswalk is therefore on `PRIM_OCC`, and the unknown-type residences get their own
  row (§2.1), never folded into single or multiple.
- **T12** — a statewide `groupBy OCC_CLS, PRIM_OCC` **fails after 56 s** with a generic 400; the same
  query scoped to a county answers in 1.3 s, to a zone in under 2 s. Every structures query carries the zone
  geometry. (The layer also refuses to draw below 1:80,000 — `minScale 80000` — so footprints are fetched
  as GeoJSON for the zone, not drawn as a service.)
- **T13** — in an empty zone, an **ungrouped** statistics query returns **one row of nulls**
  (`[{"attributes": {"mx": null}}]`), not an empty list; a grouped one returns `features: []`. Treat a null
  statistic as "none", never as zero-dated.
- **T2** — the adopted TIMBER perimeter is **14 parts, 10,496 vertices, 409,417 characters** of geometry.
  Every geometry query is a form-encoded **POST**; a GET of any zone ring longer than ~2,048 characters
  returns a 404 HTML page, which a naive client reads as "no data".
- **T15 (again)** — SVI's `E_TOTPOP` and NRI's `POPULATION` differ for the same tract (2,487 vs 2,557; 4,450
  vs 3,574). The estimate uses NRI only; SVI contributes its percentile, never a population.
- The people estimate is **areal**: in C, tract 06007002000 lies wholly inside (886 people, share 1.0) and
  tract 06007001601 contributes 0.6 people from a 0.03 % sliver. Uniform density inside a tract is the
  stated assumption; it is wrong wherever people cluster, and the ledger says so.

**The crosswalk applied to the reference zones** (the §2.1 table, from the combined occupancy output):

| ICS 209 row | A | B | C | D | E |
|---|---:|---:|---:|---:|---:|
| Single Residences | 11 | 72 | 3,455 | 3,913 | 243 |
| Multiple Residences | 0 | 19 | 290 | 318 | 44 |
| Residences, type not published | 0 | 0 | 2,241 | 2,493 | 0 |
| Nonresidential Commercial Property | 0 | 11 | 296 | 315 | 16 |
| Other | 0 | 1 | 115 | 126 | 3 |
| Unclassified | 2 | 26 | 2,678 | 3,068 | 56 |
| **Total footprints** | **13** | **129** | **9,075** | **10,233** | **362** |

**The GET limit, measured the same morning on an ArcGIS Online host** (a shared probe of the WFIGS layer,
2026-10-21 12:47:18Z — an IN-list query grown until it fails):

```
GET IN-list of 10 GUIDs: url 683 chars -> HTTP 200 {'count': 10}
GET IN-list of 20 GUIDs: url 1193 chars -> HTTP 200 {'count': 20}
GET IN-list of 30 GUIDs: url 1703 chars -> HTTP 200 {'count': 30}
GET IN-list of 40 GUIDs: url 2213 chars -> HTTP 404 b'<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">\r\n<html xml'
POST IN-list of 40 GUIDs -> HTTP 200 b'{"count":40}\r\n'
```

### 4.7 Trap index

| # | Trap | Where it bites | Guard |
|---|---|---|---|
| T1 | six OID spellings: `OBJECTID` · `ObjectId` (HCAI) · `GRASP_ID` (CDC SVI) · `FID` (Cal OES SVI) · `objectid` (NWS) · `objectIdField: None` (Geoportal MapServers) | selection, table key, exports | read `objectIdField`, else the OID-typed field; key rows as `<layer>:<oid>` |
| T2 | zone geometry up to 409 KB; GET > 2,048 chars → 404 HTML | every zone query | POST, form-encoded; non-JSON body = failure |
| T3 | FIRIS keeps every version; name case differs; "Active" weeks old; WFIGS may be newer | adopt, first screen | newest per (upper name, source); print the perimeter's own date and source |
| T4 | wkid 4269 (FIRIS), 3310 (CAL FIRE facilities) | geometry | `outSR=4326` |
| T5 | warnings layer blanks / 400s during reload | adopt, feed bar | keep last good; empty only after 2 polls ≥ 15 s |
| T6 | warnings: no `objectIdField`, lower-case fields, 4-letter `wfo`, blank-space rows | adopt | spatial filter; lower-case names |
| T7 | evacuation zones stale (2023 rows), no issuer field, carry their own population and structure counts | adopt | print age and "County via platform"; show publisher figures beside, never merged |
| T8 | `PROP_ST='CA'` → 0 | structures | `STATE_FIPS='06'` |
| T9 | footprints imaged before the fire that burned them (Paradise 9,074 of 9,075) | structures | imagery range on every count; burn-scar line on `ALARM_DATE` > newest `IMAGE_DATE` |
| T10 | `POP_MEDIAN` 0 % populated | people | never used; NRI tracts |
| T11 | `Residential` includes lodging, nursing homes, dormitories; 25 % `Residential`/`Unclassified` in Paradise | 209 classes | crosswalk on `PRIM_OCC`; own row for type not published |
| T12 | statewide groupBy fails after 56 s; `minScale 80000` | structures | always zone-scoped; footprints fetched, capped |
| T13 | empty-zone ungrouped statistic = one row of nulls | structures | null → none |
| T14 | NRI version only `December 2025` on rows; `1.20.0` in the item; page 2,000 | people | print both; page |
| T15 | SVI `-999` suppression (68 CA tracts); `/2` not `/8`; `E_TOTPOP` ≠ NRI `POPULATION` | SVI | `RPL_THEMES >= 0`; never mix populations |
| T16 | public services advertise Create / Update / Delete (HCAI, Cal OES SVI copy) | — | read-only; no write path |
| T17 | HCAI `ObjectId`, page 1,000, 8 rows at (0, 0) | hospitals | read OID; page; `LATITUDE<>0` |
| T18 | CAL FIRE facilities ≠ every station; `TYPE` codes; decommissioned rows | Safety and Security | `FACILITY_STATUS='Active'`; label the coverage; type lookup |
| T19 | the 500-yr layer contains the 100-yr zones | flood context | `FLD_ZONE='X'` for the 500-only band |
| T20 | FEMA NFHL TCP reset | flood context | not bound; Cal OES extract labelled a substitute |
| T21 | tsunami layer = hazard area + complement | tsunami context | `Evacuate='Yes, Tsunami Hazard Area'` |
| T22 | Geoportal: no `editingInfo`, `objectIdField` null, liquefaction partial coverage, groupBy 400 | seismic context | "not evaluated here"; distinct values |
| T23 | CDE schools: year in the URL; `Status`; `Virtual` codes; old layers frozen with PII | schools | current-year check; filter; print Virtual; never request admin fields |
| T24 | divided highways once per carriageway | Transportation | route-km; centreline km with highways once |
| T25 | Caltrans road vintage undated | Transportation | "undated (Caltrans)" |
| T26 | token gate = HTTP 200 + 499 body | gated lanes | read the body |
| T27 | historic perimeters annual, newest 2025; year test misses a same-year fire | burn-scar | `ALARM_DATE` > newest `IMAGE_DATE`; current season from live layers |
| T28 | WFIGS `dataLastEditDate` moves without data change | freshness | time of record = `poly_DateCurrent` |

## 5. Build steps

**Path: the house vanilla pattern** (`strata/docs/guide/building-apps.md` §1) — MapLibre from a CDN, no
bundler, no npm dependencies, no keys, run with `node server.mjs`. How to write the three harnesses is the
`strata-app-build` skill. Build into this recipe's own `app/` folder, replacing whatever is there.

### 5.0 The wizard — the only choices a builder asks

| # | Question | Options → **default** | Sets |
|---|---|---|---|
| 1 | What opens first | **the newest active fire perimeter, adopted, + 1 km** · no zone | the first screen |
| 2 | Buffer steps (km, straight-line) | **0 · 0.5 · 1 · 2 · 5** · custom list | `BUFFER_STEPS_KM`, default step 1 |
| 3 | Context on open | **Fire (live perimeters)** · Flood · Seismic · Tsunami · Warnings · Evacuation | the context switcher's initial group |
| 4 | Theme on open | **light** · dark | `theme.mode`, the authored half of the basemap pair |

There is no write-back question: none is ruled in for this app (§2.0 rule 1).

Echo before building: *"Opens on the newest active perimeter + 1 km · buffer 0 / 0.5 / 1 / 2 / 5 km
straight-line · Fire context · light"* → confirm.

### 5.1 Files

```
app/
  index.html            shell (§2.2), house tokens per mode (§2.6), one inline module
  impact.mjs            the domain — DOM-free; every network call through an injectable net.fetch
  layers.mjs            the map spec (ESRI Web Map JSON), drawingInfo (§2.5b), Esri→GeoJSON, descriptors
  crosswalk.mjs         USA Structures OCC_CLS / PRIM_OCC → ICS 209 Block 30 classes (§2.1), with its note
  server.mjs            zero-dependency static server; opens no sockets of its own
  vendor/turf.min.js    VENDORED @turf/turf 7.2.0 UMD build (MIT) — never hand-edited; sha256 in vendor/VENDOR.json
  map-controls/         VENDORED @strata/map-controls dist/ — never hand-edited
  test-impact.mjs       LIVE suite
  fixtures/             reference-zone.geojson (zones A and C of §4.6, saved once from the probe) — test input only
  test-render.mjs       OFFLINE suite
  drive.mjs             BROWSER suite (headless Chrome over CDP)
  README.md             the record (building-apps.md §5)
  shots/                screenshots from drive.mjs
```

**Why a vendored Turf.** The buffer, the core/ring split and each tract's share inside the zone need
polygon buffer, intersection and geodesic area. The house pattern has no build, so `@strata/processing`
(Turf-backed) cannot be imported; the UMD build of `@turf/turf@7.2.0` is fetched once from
`https://cdn.jsdelivr.net/npm/@turf/turf@7.2.0/turf.min.js`, saved to `vendor/`, its sha256 recorded, and
loaded by `index.html` as a classic script and by both node suites through `vm.runInNewContext` — so the
browser and the suites run the same bytes. `impact.mjs` takes it as an injected `geo` argument and never
imports it.

### 5.2 `impact.mjs` — the domain

DOM-free; imported unchanged by `index.html` and all three suites. It owns every number on the screen.

1. **Sources.** One descriptor per §3.1 row: `{ id, url, where, outFields, poll, oidField: null }`. At boot
   each source reads its `?f=json` and fills `oidField` from `objectIdField`, falling back to the
   `esriFieldTypeOID` field when `objectIdField` is null or absent — `OBJECTID` (most layers), **`ObjectId`** (HCAI), **`FID`** (the Cal OES SVI copy), **`GRASP_ID`** (CDC SVI), **`objectid`** (NWS warnings, where `objectIdField` is absent) and the OID-typed `OBJECTID` where `objectIdField` is null (the California Geoportal MapServers) — T1. Never `OBJECTID` by
   default. `hia_key = <sourceId>:<oid>` is the only key the table, the selection and the exports use.
2. **`fetchJson(net, url, body?)`** — `GET` for short reads, a form-encoded **`POST` for every geometry
   query** (a zone ring in a query string passes 2,048 characters and the host answers 404 HTML, T2),
   with **no custom headers**. A `200` whose body is `{ error }` is a **failure** (token gates answer 200 +
   499), never zero rows; a non-JSON body is a failure. On failure the source keeps its **last good**
   payload and records `{ failedAt, error }`; only the freshness indicator degrades.
3. **Live footprints.** FIRIS: keep only the **newest `poly_DateCurrent` per (`incident_name`, `source`)**
   among `displayStatus='Active'` (T3 — the layer keeps every mapped version); rows with a null
   `incident_name` are kept as *"unnamed perimeter <OBJECTID>"*, never merged. WFIGS: `attr_POOState='US-CA'`.
   NWS warnings: the WWA polygons intersecting the California envelope; an empty read is accepted only when
   it persists across **two polls ≥ 15 s apart** (T5 — the layer blanks while it reloads). Evacuation
   zones: as published, each with its `zone_status` word, `county_name`, `data_source_name`, `url` and
   `last_updated` age. All with `outSR=4326`.
4. **`setZone({ geometry, source, recordTime, fetchTime })`** → validates (Polygon / MultiPolygon, closed
   rings, no self-intersection via `geo.kinks`), stores the core, rebuilds the ring for the current buffer,
   writes the change-log line after the recount, and publishes. `buffer(km)` → `ring = geo.difference(
   geo.buffer(core, km, { units: "kilometers" }), core)`; 0 km → no ring. Areas by `geo.area` (geodesic).
5. **`countStructures(zonePart)`** — one `POST` per part to USA Structures `/query` with `geometry=<the
   part's rings>`, `geometryType=esriGeometryPolygon`, `inSR=4326`, `spatialRel=esriSpatialRelIntersects`,
   `where=STATE_FIPS='06'` (T8), `outStatistics=[{count OBJECTID}]`, `groupByFieldsForStatistics=
   OCC_CLS,PRIM_OCC`, plus `IMAGE_DATE` min / max. The rows go through `crosswalk.mjs`; every pair not in
   the table goes to *Unclassified* **and is counted as an unmapped pair** in the method line, so a new
   occupancy value can never vanish. Footprints for the map are fetched separately, paged, only while the
   map is at zoom ≥ 13 and capped at 10,000 (*"drawn n of N — capped"*).
6. **`estimatePeople(zonePart)`** — `POST` to the NRI tracts with the part's envelope (`returnGeometry=true`,
   `outSR=4326`, `outFields=TRACTFIPS,POPULATION,NRI_VER`, paged at the layer's 2,000); for each tract
   `share = area(tract ∩ part) / area(tract)` (geodesic, `geo.intersect` + `geo.area`); `people = Σ
   POPULATION × share`; report `{ raw, display: sig2(raw), tracts, partial: count(0 < share < 0.999),
   nriVersion }`. `sig2` rounds to two significant digits and returns *"fewer than 10"* under 10. Tested
   against §4.6 within ± 1 %.
7. **`assetsInside(zonePart)`** — for hospitals (`LICENSE_CATEGORY_DESC='General Acute Care Hospital' AND
   FACILITY_STATUS_DESC='Open' AND LATITUDE<>0`), CAL FIRE facilities (`FACILITY_STATUS='Active'`), schools
   (§3.1's where) — a server `POST` intersects query per part, **cross-checked client-side** with
   `geo.booleanPointInPolygon`; a disagreement is logged and the client answer wins (it uses the same
   geometry the screen shows). Imported assets: client-side only. Each asset `{ hia_key, name, lifeline,
   kind, band: 'core'|'ring', source, sourceDate }`; schools also carry `Virtual` and `EnrollTotal` (T23).
   **Roads** (Transportation): SHN lines intersecting the part, clipped to it, **route-km = per route the
   mean of its per-direction lengths**; centreline km from the functional-class layer with the `._S` side
   of every `SHS_` row dropped (T24); both labelled *"undated (Caltrans)"* (T25).
8. **`sviContext(tracts)`** — the SVI rows for the touched `TRACTFIPS` (`FIPS` on the CDC layer); people
   (estimated) in tracts with `RPL_THEMES >= 0.75`; tracts with `RPL_THEMES < 0` counted as suppressed
   (T15), never ranked.
9. **`burnScar(zone, imageryMax)`** — CAL FIRE historic perimeters intersecting the zone where `YEAR_ >=
   year(imageryMax) AND (ALARM_DATE > imageryMax OR ALARM_DATE IS NULL)` (a year-only test misses a
   same-year fire, T27; a null alarm date prints *"date not published"*), then the count of the zone's
   footprints intersecting those perimeters (server-side); returns `[{ FIRE_NAME, YEAR_, ALARM_DATE, n }]`.
10. **`reading()`** → `{ zone, people: {core, ring, total}, structures: {core, ring, total, byClass,
    unmapped, imagery}, assets: [...], roads, svi, burnScar, exception }`. A null statistic from an empty
    zone is *none* (T13); structures are never grouped statewide (T12). `exception` follows §2.1's order.
11. **Change log.** `diff(prev, next)` → `{ at, edit, provenance, dStructures: {byClass}, dPeople, in: [names],
    out: [names] }`; appended newest first; capped at 200 with the cap message. Store: `localStorage` in the
    browser and a `Map` in the suites; every read and write in `try/catch`. Keys `hia:v1:zone`,
    `hia:v1:log`, `hia:v1:assets`. **There is no seed function.**
12. **Upload.** The asset import parses CSV (`lat`/`lon` columns guessed, then confirmed) or GeoJSON points;
    identity columns (owner, contact, phone, e-mail, person-name) are dropped before mapping and **named**
    in the report; a blank coordinate is a null geometry, counted and listed as *"not placed"*, never (0,0).
    Capped at 5,000 rows with the cap message.
13. **Exports.** `summaryModel(reading, log)` → §2.10's print structure; `assetsCsv(reading)`;
    `zoneGeoJSON(reading)`. All three carry the notice text verbatim.

### 5.3 `crosswalk.mjs` — the ICS 209 classes

The table of §2.1 as data, plus `classify(OCC_CLS, PRIM_OCC) → { class, mapped: bool }`. The live suite
re-reads the distinct `OCC_CLS` / `PRIM_OCC` pairs inside the §4.6 zone and **fails** on any pair the
table does not map, so a new occupancy value is a red test, not a silent *Unclassified*.

### 5.4 `layers.mjs` — the map spec

`layers.json`-shaped (genuine ESRI Web Map JSON, EPSG:4326), held in `layers.mjs` and compiled to MapLibre
there. `baseMap` is the catalog's `vt-gray`, resolved through the vendored `basemaps.js` — never a style
URL written by hand. Operational layers (top first): `sel-halo` · `zone-history` (off) · `zone-core` ·
`zone-ring` · `own-assets` · `schools` · `calfire-fac` · `hospitals` · `footprints` · `evac` · `wwa` ·
`wfigs` · `firis` · `svi` (off) · `tsunami` · `liquefaction` · `apzones` · `flood500x` · `flood100` ·
`frap` (off). Context groups: *Fire* = `firis`, `wfigs` · *Warnings* = `wwa` · *Evacuation* = `evac` ·
*Flood* = `flood100`, `flood500x` · *Seismic* = `apzones`, `liquefaction` · *Tsunami* = `tsunami`. Two
renderers in full (the rest follow §2.5b):

```jsonc
{ "id": "zone-ring", "title": "Zone — buffer ring (straight-line)", "layerType": "GeoJSON",
  "layerDefinition": { "drawingInfo": { "renderer": { "type": "simple",
    "symbol": { "type": "esriSFS", "style": "esriSFSBackwardDiagonal", "color": [163,25,91,90],
                "outline": { "type": "esriSLS", "style": "esriSLSDash", "color": [163,25,91,255], "width": 1.5 } } } } },
  "popupInfo": { "title": "Buffer ring — {hia_buffer_text}", "fieldInfos": [
    { "fieldName": "hia_area_text", "label": "Area", "visible": true },
    { "fieldName": "hia_people_text", "label": "People (estimated) in the ring", "visible": true },
    { "fieldName": "hia_structures_text", "label": "Footprints in the ring", "visible": true } ] } }
```

```jsonc
{ "id": "hospitals", "title": "Open acute-care hospitals (HCAI)", "layerType": "GeoJSON",
  "layerDefinition": { "drawingInfo": { "renderer": {
    "type": "uniqueValue", "field1": "hia_band",
    "uniqueValueInfos": [
      { "value": "core",    "label": "Inside the zone",  "symbol": { "type": "esriSMS", "style": "esriSMSSquare", "color": [43,138,62,255], "size": 12, "outline": { "color": [163,25,91,255], "width": 2 } } },
      { "value": "ring",    "label": "Inside the ring",  "symbol": { "type": "esriSMS", "style": "esriSMSSquare", "color": [43,138,62,255], "size": 12, "outline": { "color": [163,25,91,160], "width": 1.5 } } },
      { "value": "outside", "label": "Outside the zone", "symbol": { "type": "esriSMS", "style": "esriSMSSquare", "color": [43,138,62,120], "size": 7,  "outline": { "color": [255,255,255,255], "width": 0.5 } } }
    ] } } },
  "popupInfo": { "title": "{FACILITY_NAME}", "fieldInfos": [
    { "fieldName": "hia_band_text", "label": "Inside", "visible": true },
    { "fieldName": "ER_SERVICE_LEVEL_DESC", "label": "Emergency service level", "visible": true },
    { "fieldName": "TOTAL_NUMBER_BEDS", "label": "Licensed beds", "visible": true },
    { "fieldName": "COUNTY_NAME", "label": "County", "visible": true },
    { "fieldName": "hia_source_text", "label": "Source", "visible": true } ] } }
```

`hia_*` fields are materialised by `impact.mjs` (never Arcade). `outFields` lists §3.1's fields only.
Perimeter, warning and evacuation-zone popups carry an **Adopt as zone** button (house build) and their
record time.

### 5.5 `index.html` — the shell and the loop, in order

1. **Shell** per §2.2: header, notice bar (persistent; the status line never carries a caveat), the map
   section with the zone card, the ledger panel, the table strip, the feed bar. The ledger and the strip are
   resizable by pointer **and** keyboard; `map.resize()` after every change. A global error handler; a
   favicon; `file://` refused with a one-line message.
2. **Map + controls.** `mountMapControls(null, { container: <map section>, catalog, theme: { mode },
   themeBasemaps: { light: "vt-gray", dark: "vt-gray-dark" }, recommendedExtras: ["usgs-imagery-topo",
   "usgs-topo", "vt-muted"], tools: { draw: { title: "Draw a zone", filename: "impact-zone-sketch.geojson" } },
   layers: descriptors, topLayers: ["sel-halo", "zone-core", "zone-ring"], interaction: { setMode },
   onRestyle, onFit, onToggleLegend, legendOpen, closePopup, onError })` — **no `scale`** — then `new
   maplibregl.Map({ style: controls.initialStyle(), transformRequest: basemapTransformRequest(catalog),
   preserveDrawingBuffer: true })` and `controls.setMap(map)`. `onRestyle` re-adds the app's sources **only
   when one is missing**, then `controls.applyLayerState()`. Identify clicks return early while
   `controls.isBusy()`.
3. **Draw → zone.** *✎ Draw* calls `controls.tools.open("draw")` and selects polygon mode. The
   `interaction.setMode` hook, on the change back to `"identify"`, reads `controls.tools.toGeoJSON()`, takes
   the newest Polygon added since the tool opened, and calls `setZone` with *"drawn by operator"* — if none
   was added, nothing changes.
4. **Boot.** Read the deep link (`zone`, `buf`, `ctx`). Load the live footprints, then the static context
   in parallel; with no deep link and an active perimeter, adopt the newest one (§5.0 Q1) + 1 km.
5. **Recount** on every zone change: the ledger cards go to *counting…*, the five readers of §5.2 run in
   parallel per part (core, ring), the cards fill as each lands, then the change-log line, the exception,
   the table, the map's `hia_band` recolour, the URL.
6. **Adopt.** A perimeter / warning / evacuation-zone popup carries *Adopt as zone*; adopting records its
   source and record time. A newer version of the adopted perimeter on a later poll raises the §2.10 modal.
7. **Import.** *⬆ Import zone* (GeoJSON) and *⬆ Assets* (CSV / GeoJSON) through §5.2 step 12; both
   labelled *LOCAL — NOT SHARED*.
8. **Table.** Named assets inside (core first, then ring), *n of N*; row click adopts (fly + popup + flash),
   a second click releases; chips for the exception and the lifeline filter with `×` and *Clear all*.
9. **Poll** live footprints on their §3 cadences (`setTimeout` chains, not `setInterval`, so a slow fetch
   cannot stack); re-age every time label every 30 s. **Polling never recounts** — only a zone edit does.
10. **Feed bar** — one row per source (time of record · time of fetch · cadence · last error), one per gated
    source with its §3.2 citation.
11. **Exports.** *Impact summary* renders §2.10 into a print sheet (map image from
    `map.getCanvas().toDataURL()`), then `window.print()`. *Assets CSV* and *Zone GeoJSON* download Blobs.
12. **Legend** — bottom-left, one-colour `linear-gradient` fill; click hides a class, shift-click isolates,
    `Esc` clears, each row `n of N`; the ledger is untouched.
13. **Esc chain** exactly as §2.5. **Keyboard** exactly as §2.7.

### 5.6 `server.mjs`

Static files only; imports only `fs`, `http`, `path`, `url`; steps to the next free port (bounded, and says
so); path-traversal guard tested with encoded payloads; correct `Content-Type` for `.mjs` / `.js` / `.json`
/ `.png` / `.geojson`. **No proxy** — which is why FEMA's own flood service is not bound (§3.2).

### 5.7 Vendor the map controls and Turf

```bash
cd strata
pnpm install && pnpm -r build                      # workspace packages resolve from dist/
pnpm --filter @strata/map-controls build
node packages/map-controls/scripts/vendor.mjs      <absolute path of this recipe's app/ folder>
node packages/map-controls/scripts/check-drift.mjs <absolute path of this recipe's app/ folder>   # must print OK
mkdir -p <app>/vendor
curl -sL https://cdn.jsdelivr.net/npm/@turf/turf@7.2.0/turf.min.js -o <app>/vendor/turf.min.js
sha256sum <app>/vendor/turf.min.js    # record in vendor/VENDOR.json with the URL, version, licence (MIT) and date
```

Import `./map-controls/map-controls.js` and `./map-controls/basemaps.js`; the thumbnails resolve without
`setThumbBase()`.

### 5.8 The prompt-script — the successive prompts

```
A. Vendor the map controls and Turf (§5.7); check-drift OK; record turf's sha256.
B. Write crosswalk.mjs (§2.1, §5.3) and impact.mjs (§5.2); write test-impact.mjs against the live services,
   inverting every trap of §4.7 on purpose and re-computing the §4.6 reference zone within tolerance.
C. Write layers.mjs (§5.4) and index.html (§5.5) — the shell, the controls with draw, the zone card, the
   ledger hollow until a zone, the recount, the table.
D. Add the four ways in (draw · buffer · import · adopt), the newer-perimeter offer, the change log —
   LOCAL — NOT SHARED, no seed path — and the asset import with the upload rules.
E. Add the exception banner, the context switcher, the feed bar, the legend, the Esc chain, the deep link.
F. Add the impact summary print sheet, the assets CSV and the zone GeoJSON (§2.10).
G. Write test-render.mjs (node --check first) and drive.mjs (§6); screenshot; write README.md.
H. Walk the gate in §6.4. Harvest §7 into strata/docs/troubleshooting.md and regenerate the help site.
```

**The builder must refuse to:** generate any responder, structure or population point; scatter points on
city centres; use a flat persons-per-km² rate; show a people figure without "estimated" and its method; sum
whole intersecting tracts; spread *Unclassified* footprints across the other classes; print a *Damaged* or
*Destroyed* count; compute dollars, casualties or displaced households; let the map extent change a count;
apply a newer perimeter without the operator; call anything drive-time or "nearest"; bind FEMA's flood
service through a proxy or present the Cal OES extract as FEMA's live layer; filter USA Structures on
`PROP_ST='CA'`; paint suppressed SVI tracts; assume any OID; send a geometry query by GET; wire an edit to
HCAI or the Cal OES SVI copy; add a lifeline colour, a status chip, a swipe, a chart rail, an address
search, a public view or a plan packet; hand-edit `map-controls/` or `vendor/`; mount a style URL on the
map.

## 6. Verify the app — in its own terms

### 6.1 `test-impact.mjs` — live (target ≥ 150 assertions)

- **Service contracts** for every §3.1 layer: identity, **the OID read from metadata** (`OBJECTID` (most layers), **`ObjectId`** (HCAI), **`FID`** (the Cal OES SVI copy), **`GRASP_ID`** (CDC SVI), **`objectid`** (NWS warnings, where `objectIdField` is absent) and the OID-typed `OBJECTID` where `objectIdField` is null (the California Geoportal MapServers) — T1),
  `outSR=4326` geometry in California, the empty-state shape of each live feed.
- **Each trap asserted present, on purpose** (every row of §4.7): the FIRIS layer holds more rows than
  distinct active incidents (versions kept); `PROP_ST='CA'` returns 0 and `STATE_FIPS='06'` does not;
  `POP_MEDIAN` is empty inside the reference zone; the 500-yr layer's non-`X` count equals the 100-yr
  layer's count; the CGS tsunami layer holds a `No, Outside Hazard Area` row per county; SVI has `RPL_THEMES
  < 0` rows; HCAI has rows at (0, 0) and its OID is `ObjectId`; a geometry GET over 2,048 characters fails
  and the same query by POST succeeds; the NFHL host resets (or, the day it answers, the suite says so
  rather than failing silently); the gated layers answer 200 + `{error:{code:499}}`.
- **The reference zone, re-computed** (§4.6) through `impact.mjs` itself, on the zone's stored geometry
  (saved from §4.6 as `fixtures/reference-zone.geojson`): structures by class equal to the server's counts
  for that geometry today; people within ± 1 % of a fresh equal-area computation; the named assets equal to
  the server intersects; the ring's delta equal to (B − A).
- **Arithmetic**: `sig2` (0 → *fewer than 10*, 9 → *fewer than 10*, 1,234 → 1,200, 98,765 → 99,000);
  shares 0 and 1 at the extremes; core + ring = total for every count; the crosswalk maps every pair seen.

### 6.2 `test-render.mjs` — offline (target ≥ 200 assertions)

`node --check` the shipped module first (and a negative test: a duplicate `const` must fail and name the
line). Boot the real `index.html` body against the DOM + MapLibre stub (faithful `setStyle` / `styledata` /
`idle`) over synthetic payloads, and drive: hollow cards with no zone; adopt → five cards fill; buffer 0 →
1 → 2 → three log lines with correct deltas; draw (a polygon added through the stubbed tools handle, then
`setMode("identify")`) → zone adopted; draw closed with nothing added → nothing changes; import of a
FeatureCollection with three polygons → the first adopted and the message names the other two; a
self-intersecting ring → refused; a newer perimeter on poll → modal, zone unchanged until *Adopt newer*;
the adopted perimeter vanishing from the feed → the §2.10 copy, zone kept; **panning and zooming change no
ledger text** (snapshot before / after); legend hide / isolate / Esc leaves the ledger unchanged; the
exception order (hospital > school > facility > SVI > none); exception click isolates and releases; table
adopt / release; lifeline filter chip and *Clear all*; upload: identity columns dropped and named, a blank
coordinate counted as *not placed* and never at (0, 0), the 5,000 cap message; a failed source → *failed —
last good* and, after a zone change, hollow; **no "drive", "nearest" or "ETA" anywhere in the DOM or the
exports**; every people figure followed by *estimated*; *Unclassified* always rendered; the summary model's
banner on every page, columns C and D *not assessed here*, the change log in full; the CSV's comment rows
and columns; the GeoJSON's two features and notice; **no seed path** (fresh store → no zone, empty log);
Esc order; keyboard; ledger and table resize by keyboard.

### 6.3 `drive.mjs` — real headless Chrome over CDP (target ≥ 150 assertions)

Drive the signature loop on live data; screenshot the first screen (**the app opens on its signature**: an
adopted perimeter + 1 km with every card filled — or, with no active perimeter, the designed empty state),
a drawn zone, buffer steps 1 → 2 km with the change log, an imported zone, the impact summary print sheet,
both themes, the open basemap gallery and the phone layout. Plus:
- **Map controls conformance** — `runMapControlsConformance({ tools: { draw: true }, expect: { scale:
  false, minLayers: 1 } })`; its passed / failed counts join the total. Draw opens in polygon mode from the
  zone card and the map returns to identify on close.
- **Basemap** — the gallery lists all 33 catalog entries (Recommended + More); no request to a host matching
  `BASEMAP_DENY`; `styleDelegateUrls(map.getStyle())` all match `BASEMAP_HOSTS`; theme swap moves `vt-gray`
  ↔ `vt-gray-dark`; an explicit pick survives a theme swap. Screenshot the reference zone on `osm` and
  `vt-gray` and keep the pair the screenshot supports.
- **Liveness** — block the FIRIS host mid-session (`Fetch.enable` + `Fetch.failRequest`): the perimeters
  stay drawn, the feed bar says *refresh failed … showing …*, the ledger is untouched; unblock → recovers.
  Fulfil one WWA poll with `features: []` → the polygons stay (T5) until a second empty poll ≥ 15 s later.
- **Empty states** — fulfil the FIRIS query with `features: []`: *"No active perimeters in California as of
  …"* and the hollow ledger; an offshore drawn zone: *"Nothing from the bound layers is inside this zone"*
  and *"No populated tract inside this zone"*.
- **Software compositor** — one run with `--disable-gpu`: nothing over the map paints a blank box.
- **Geometry** — the zone card, the drawer and the draw panel clear the cluster; resizing the ledger and the
  table changes the map canvas box; nothing overlaps the attribution.

### 6.4 The gate — the emergency checks, every one

- [ ] **Freshness on screen** for every live source — time of record, time of fetch, cadence — and a forced
      refresh failure keeps last-good data (§6.3). The adopted zone carries its record time in the ledger and
      every export.
- [ ] **The empty states render** — no active perimeter, an empty warning feed (after the two-poll rule), an
      empty zone (§6.3); every no-feed lane shows its citation (§6.2).
- [ ] **Every local state says "LOCAL — NOT SHARED"** — the zone line, the change log, the imported assets,
      the toast, all three exports — and all three exports open.
- [ ] **Nothing seeded or generated** — a fresh browser shows no zone and an empty log; no point on the map
      lacks a published source or the operator's import.
- [ ] **No screen claims authority** — the notice bar on screen, the banner on every summary page, the notice
      in the CSV and the GeoJSON; adopted warnings and evacuation zones keep their issuer's words and age.
- [ ] **People always "estimated"** with the method, 2 significant digits; **structures with their imagery
      range**; *Unclassified* visible; no Damaged / Destroyed figure.
- [ ] **Distance labelled straight-line**; no drive-time, route, "nearest" or ETA word in the DOM or exports.
- [ ] **Counts follow the zone, never the map** — asserted offline and in the browser.
- [ ] **Never silently truncated** — table *n of N*; footprints *drawn n of N*; log and import caps print.
- [ ] **The standard map controls** — cluster in order with draw after it, gallery with the full catalog,
      `check-drift` **OK**, conformance green, a screenshot of the open basemap gallery in the handback.
- [ ] **No deny-listed basemap request**; basemap from the catalog; theme swap works.
- [ ] **English only**; no `lang-switch`; LTR.
- [ ] **The build used no private file except `.private/data_sources/data_sources_*.md`** — and in fact none:
      every URL is in §3.
- [ ] **The first screen answers the question** — a zone, its people (estimated), its structures by class,
      its named assets and their ages, by screenshot.
- [ ] Three suites green; the README states **N assertions (a live + b offline + c browser)**, the date, the
      run command, the honest limits and anything unverified.

**Honest limits to print in the README.** People are an areal-weighted estimate from 2025 NRI tract
populations, assuming uniform density inside each tract — wrong wherever people cluster, and said to be.
Footprints were imaged 2014–2018 in the places probed, so they over-count inside newer burn scars and miss
newer construction; the count is *threatened-shaped*, never a field count. The 209 class crosswalk is this
app's own. CAL FIRE facilities are CAL FIRE and contract-county sites, not every municipal station. Five
lifelines have no open statewide asset layer bound. Flood context is a 2022 extract, not FEMA's live layer.
Warnings and evacuation zones are adopted as geometry only. The zone, the log and the imports are one
operator's, in one browser, until exported.

## 7. Harvest into `strata/docs/troubleshooting.md`

Add each as *symptom → cause → guard*, marked, after the build confirms it (grep the file first — a trap
already recorded is cross-referenced, not restated), then regenerate the help site with
`python3 strata/docs/help/build_site.py`.

**Data traps** `[data]`
1. **The footprints pre-date the fire that burned them** (§3 *Field semantics*). In a drawn zone over
   Paradise, 9,074 of 9,075 USA Structures footprints were imaged on or before 2018-09-10 and lie inside
   the CAMP perimeter (alarm 2018-11-08). A "structures exposed" count there is a count of a town that is
   mostly gone. Guard: print the imagery range on every count, and flag historic perimeters whose
   **`ALARM_DATE` is later than the newest `IMAGE_DATE`** — a test on `YEAR_` alone returns 0 for a fire
   in the imagery's own year.
2. **An occupancy class that is not the class its name says** (§3). `OCC_CLS='Residential'` contains
   Temporary Lodging, Nursing Home and Institutional Dormitory, and `Residential` / `Unclassified` is 25 %
   of footprints in one town and absent in another. Guard: map on the primary occupancy, give the
   unknown-type rows their own line, and fail the suite on an unmapped pair.
3. **A "current perimeters" layer that keeps every version** (§2 *Counting*). 60 Active rows were 13
   (name, source) keys and 7 fires; one fire spelled two ways; "Active" 21.8 days after the newest
   version; a sibling layer held a newer perimeter. Guard: newest per (upper-cased name, source), and
   print each perimeter's own date and source.
4. **A layer that reloads in place answers HTTP 200 with a database error** (§5 *Services and hosts*): the
   NWS warnings MapServer returned `400 … mixed SRID geometries` inside a 200 and, 15 s later, `count 0`
   while an envelope query said 51. Guard: keep last good; accept empty only after two polls ≥ 15 s apart.
   (Cross-reference the existing "blank during reload" entry if present.)
5. **Divided highways counted twice** (§4 *Geometry*). Caltrans' highway and functional-class layers carry
   each carriageway as its own line, so summed length doubles. Guard: route-km per route; drop the `._S`
   side of state-highway rows from centreline totals.
6. **A dataset whose URL changes every year** (§5): CDE's public-school layer is `SchoolSites2526`; next
   year's is a new service. Guard: assert the `Year` field against the current school year in the live
   suite.
7. **An ungrouped statistic over an empty selection returns one row of nulls**, not an empty list
   (§2). Guard: treat a null statistic as "none".
8. **A statewide group-by times out after 56 s with a generic 400** on a 135-million-row layer, while the
   same query scoped to a county answers in 1.3 s (§5). Guard: always scope by geometry or a small
   attribute filter; never group statewide from a browser.
9. **An edit stamp that moves without the data moving** (§3): WFIGS's `dataLastEditDate` advanced three
   times in 25 minutes while California's rows and their newest `poly_DateCurrent` did not change. Guard:
   time of record from the row's own date field.

**App and library gaps** `[core: open]`
10. **The map-controls draw tool emits no "finished" event and exposes no last-sketch accessor** — an app
    that uses the sketch as input polls `controls.tools.toGeoJSON()` on the interaction-mode change.
    Candidate: `tools.draw.onFinish(feature)` (or a `draw:finish` event) in `@strata/map-controls`.
11. **No connection action sets a layer group's visibility** — the context switcher cannot be authored in
    `connections`. Candidate: `setLayerVisibility { layerIds, visible }` (also asked for by the lifeline
    board).
12. **The Phase 2 emitters are still pending** for `menu` / `button` (`buttonClick`) and the sketch
    (`sketchComplete`), and `<StrataApp>` does not yet supply `onSelectByGeometry` — this recipe's signature
    connections 1, 5, 6 and 17 run in the house build until they land.
13. **Buffer, intersection and geodesic area are not available to a vanilla app** — `@strata/processing`
    needs a build, so the house pattern vendors Turf's UMD build. Candidate: a plain-ES geometry module
    (buffer, intersect, area, point-in-polygon) vendored beside the map controls, with its own drift check.
14. **Three widget candidates** shipped app-local with fallbacks — `zone-card`, `exposure-ledger`,
    `change-log` (§2.9). Promote under `COMPONENT-MANIFEST.md` §10.2 when a second recipe needs one. The
    select-export variant here — *a tray of zone edits, each with its delta* — is worth recording on the
    template as an option: "the tray accumulates edits, not selections".

## 8. Sources

**Standards and doctrine** (read for §1, 2026-10-21)
- FEMA, *ICS Form 209, Incident Status Summary* (v3), NIMS ICS Forms Booklet (FEMA 502-2) — Blocks 30, 31,
  38 and their instructions; and the NIFC wildland ICS-209 (2015).
- FEMA, *Hazus Inventory Technical Manual*, Hazus 6.0 (November 2022); the fema.gov Hazus page (Hazus 7.2).
- 44 CFR 201.6(c)(2)(ii) (read on Cornell LII; re-check against eCFR before publishing).
- 40 CFR 68.30 (Cornell LII) — population within a circle around a release, two significant digits.
- USGS PAGER background and onePAGER guide — "Estimated Population Exposed to Earthquake Shaking".
- FEMA Community Lifelines page (last updated 8 March 2024).
- FEMA National Risk Index technical documentation, v1.20.0 (December 2025) — not retrievable this
  session; the version is read from the service (§4.3).
- CDC/ATSDR SVI 2022 documentation (October 2024).

**Market** (§1; pages read 2026-10-21) — FEMA RAPT page and *RAPT User Guide 2025*; Esri Emergency
Management Operations (use and introduction pages; GeoEnrichment data-apportionment and credits pages);
Esri Flood Impact Analysis; USGS PAGER and ShakeCast; Pacific Disaster Center DisasterAWARE; Kontur Disaster
Ninja; InaSAFE; Technosylva Wildfire Analyst; Watch Duty; Perimeter; Genasys Protect (a county page);
Everbridge Visual Command Center; Samdesk; Jupiter Intelligence; One Concern.

**Data** (all probed 2026-10-21; URLs in §3)
- CAL FIRE — CA Perimeters CAL FIRE NIFC FIRIS public view; Facilities for Wildland Fire Protection
  (Public View); California Historic Fire Perimeters; California Evacuation Status Zones.
- NIFC — WFIGS Interagency Perimeters Current. National Weather Service — `WWA/watch_warn_adv` MapServer.
- FEMA / ORNL — USA Structures. FEMA — National Risk Index census tracts; NFHL (unreachable).
- CDC/ATSDR — SVI 2022 (`/2`), and the Cal OES copy `CA_SVI_2022_tract`.
- HCAI — Current Healthcare Facility Listing. California Department of Education — California Public
  Schools 2025-26.
- Caltrans — State Highway Network lines; CRS Functional Classification.
- Cal OES — 100- and 500-Year Floodplain extracts; `Hospitals`, `Structures`, `CA_Schools`, `Schools`
  (gated). California Geological Survey — Alquist-Priolo Earthquake Fault Zones, Liquefaction Zones,
  Tsunami Hazard Area.
- The California inventory — `.private/data_sources/data_sources_ca.md`; national feeds —
  `.private/data_sources/data_sources_national.md`.

**Library** — `recipes/README.md` (recipe anatomy) · `recipes/COMPONENT-MANIFEST.md` (§2 layout nodes, §3b
`mapControls` and `upload`, §4 connections, §6c theme-following basemap, §10 freestyle charter) ·
`strata/docs/guide/app-design.md` · `strata/docs/guide/building-apps.md` · `strata/docs/guide/map-controls.md`
· `strata/docs/troubleshooting.md` · `strata/docs/how-to/find-and-verify-data.md` ·
`strata/packages/map-controls/README.md` · the `strata-app-build` skill.

*Esri, ArcGIS and CARTO are used nominatively to identify their products and services; this app is not
affiliated with or endorsed by them. It coexists with the county's own systems of record — the incident's
ICS 209, FEMA RAPT, Esri's Emergency Management Operations, Hazus — and replaces none of them.*
