# Recipe — Unit Tracker (Resource & Asset (AVL) Tracker · NIMS "nearest available of a type", California)

**Template: `launchpad`** — Launchpad, live variant. A unit picture **beside dispatch** for the operations
chief, the duty officer or the EOC resource desk — and, in the private half, the security-operations
supervisor of a campus or airport fleet: **where every unit is, which are available, how old each
position is, and which available unit of the type you need is nearest — straight-line — to this
incident.** A full-bleed map with nothing docked; a **pinned vitals card** that cannot be closed (FRESH *n*
of *m* available, by kind and type); a floating dock — **Nearest · Units · Follow · Status**. Click an
incident: the nearest available units of the chosen NIMS kind and type rank by straight-line distance,
**each with its fix age as a clock**, the first flashes, and one sentence carries the recommendation and
its evidence. Recommended marks and a follow list stay in this browser and leave as a **situation summary
(PDF)** and a **units CSV**. Built on the house vanilla pattern (`strata/docs/guide/building-apps.md` §1).

> **Scope (honest).** A recommendation **beside** dispatch, never a dispatch: not CAD, not a
> resource-ordering system, not a radio gateway, not the resource inventory of record, and it has no
> status control. Positions are **polled** at the feed's stated cadence from the **customer's own
> published AVL layer** — no live unit position is published openly for California, so in the demo that
> lane is **empty with its citation**, and the units on screen are a **generated demo fleet**: one unit at
> each active CAL FIRE fire station (real geometry), kinds and types from a published Cal OES roster
> aggregate, states and fix ages seeded, never moving, labelled *generated* everywhere. Distances are
> **straight-line (great-circle), not travel time**; CAD and its run cards decide timeliness. CAL FIRE's
> helicopter water drops are shown as **events, not positions**. Read-only on Strata and ArcGIS alike.

---

## 1. Study — what a unit tracker beside dispatch is for, and who already sells one (research 2026-10-21)

**The one business question.**

> *Of the units I can see, which are available, how old is each fix, and which available unit of the
> type I need is nearest — straight-line — to this incident?*

**The decision it drives.** **Which unit to recommend to dispatch.** Dispatch decides, in CAD. The user is
the person beside dispatch who answers "what have we got, and what is closest?":
- the operations chief or duty officer of a fire / EMS agency
- the EOC resource desk
- in a private fleet, the security operations supervisor

The output is a recommendation sentence and a ranked list, each line carrying its distance, its type and
the age of its fix. It is never a dispatch, an assignment or a status change. Those belong to CAD and to
the radio.

**The standard that governs it — and what the standard does not say.** I read the **NIMS doctrine, Third
Edition (October 2017)** in full text (fema.gov/sites/default/files/2020-07/fema_nims_doctrine-2017.pdf,
read 2026-10-21). It governs three of the question's four parts.

- **"The type I need" is NIMS resource typing.** NIMS defines it as "defining and categorizing incident
  resources by capability" (p.6), by **category**, **kind** and **type**.
  - A type is "a resource's level of minimum capability to perform its function". "Type 1 is a higher
    capability than Type 2", based on "size, power, and capacity (for equipment)" (p.7).
  - A typed resource "can be identified, inventoried, and tracked to determine availability" (p.7).
  - So "nearest available unit of a type" is a NIMS-shaped query. The type filter is part of the
    question, not a convenience.
- **"Available" is a NIMS resource status.** The Resources Unit "track[s] the location and status of all
  resources assigned to an incident" (Appendix A, p.91). It uses three states (pp.91–92):
  - **Assigned** — "checked in and assigned work tasks"
  - **Available** — "checked in, and available for a mission assignment"
  - **Out of Service** — "not available for assignment for mechanical, rest, or personnel reasons"

  The **ICS 219 T-Card** (FEMA ICS forms, v3) carries the same boxes, split further: Assigned · Available ·
  O/S Rest · O/S Pers · O/S Mech · ETR. It also has a "Cat/Kind/Type" field filled "based on NIMS,
  discipline, or jurisdiction guidance".

  **Caveat:** these are **incident-scoped** states, for resources checked in to an incident. A CAD's
  day-to-day statuses (en route, on scene, at hospital) are the customer's own codebook. The app **maps
  that codebook onto the three NIMS states**. It never invents a lifecycle: en route and on scene are
  sub-states of Assigned.
- **"Where" is resource tracking.** The inventory record carries a **Present Location** "with associated
  latitude/longitude" (p.10). Resource tracking "tracks resource location" through "location-enabled
  situational awareness and decision support tools with resource tracking that links to the entity's
  resource inventory(s)" (p.16). That sentence describes this app's place exactly: a decision-support
  tool, not the inventory.

**The type definitions this app reads.**
- **RTLT — FEMA's online catalog of NIMS resource typing definitions and job titles/position
  qualifications** (rtlt.preptoolkit.fema.gov, v1.9.8, read 2026-10-21). Example: **Engine – Fire
  (Pumper)**, ID 4-508-1276, version 1.2, September 2025, "Interim Guidance". It defines Types 1–4 by
  pump (1,000 / 500 / 150 / 50 GPM), tank and minimum personnel (Type 2 = 4, Type 3 = 3, Type 4 = 2; Type
  1 "same as Type 2"). Its note says the wildland standard has seven engine types and this definition
  covers the first four.
- **The wildland engine Types 1–7** come from NWCG. I read them through the **NIFC Red Book, Chapter 14
  (January 2023), p.307**:
  - tank minimum 300 / 300 / 500 / 750 / 400 / 150 / 50 gal
  - pump minimum 1,000 / 500 / 150 / 50 / 50 / 50 / 10 GPM
  - personnel 4 / 3 / 3 / 2 / 2 / 2 / 2
  - Types 1–2 "Structure", Types 3–7 "Wildland"
- **EMS does not type ambulances by number.** FEMA's Ambulance Ground Team (BLS) definition is a
  September 2023 **draft** with a single type, distinguished by level of care (BLS vs ALS). The app's
  type picker must allow **a kind with no numbered type**.
- **The RTLT API is available only on request.** The RTLT says third-party systems can consume it
  "using the … web services application programming interface (API)" but must "contact the Help Desk …
  to obtain the RTLT API Guide". So it is not an open, keyless source. The app carries the typing
  definitions as a **dated extract**, labelled with its retrieval date.

**"Nearest" is California's word; "timeliest" is the plan's standard.**
- Cal OES's **Operations Bulletin 1, "Closest Resources Concept"** (April 2022, read 2026-10-21) lets an
  operational area or region "directly order and fill initial attack and/or immediate need … resources
  from one adjacent … Op Area and/or Region based on the closest resource concept".
- The **California Fire Service and Rescue Emergency Mutual Aid Plan** (revised 1 February 2023) never
  says "closest" or "nearest". Its standard is the resources "which can provide the **timeliest**
  assistance" (Part IX.B.c, pp.19–20).
- So **a straight-line rank is a proxy for the decision, not the decision**. The app labels every
  distance "straight-line — not travel time" and names CAD (or a stated routing engine) as where
  timeliness is decided.

**What none of these documents says:** none sets a **fix-age threshold**, and none prescribes straight-line
or drive-time distance. Freshness is the customer's own AVL cadence. The app states that cadence and never
invents a standard one.

**Not read, and so not cited:**
- NWCG PMS 200 itself (nwcg.gov 403; the Red Book table above stands in for it)
- NFPA 1221 / 1225 / 1710 (behind an NFPA login)
- NENA's AVL definition (kb.nena.org 503)
- the California Fire Assistance Agreement text

NENA's standards page lists **EIDO as NENA-STA-021.1b-2021**, "Currently Under Revision", conveyed by
**NENA-STA-024.1.1-2025**. The app does **not** claim EIDO interoperability. That claim is retired (see
"For the rebuild" below).

**The market, read from the products' own pages (all read 2026-10-21; "not stated" means the page does
not say; pages that would not load are named and not cited beyond that).**

*CAD — where the recommendation of record is made.*
- **Motorola Solutions.**
  - PremierOne "What's new", release 4.6.21 (March 2026): unit icons "now include real-time GPS status
    (yellow for Stale, red for Inactive)". The thresholds are not stated.
  - Release 4.6.17 (March 2025): recommendations now include "unit recommendations from outside the
    primary unit agency".
  - Spillman Flex Mobile AVL datasheet (2018): "Instead of dispatching by proximity only, the Mobile AVL
    Mapping module calculates actual drive time in order to recommend units that can arrive on scene
    first."
- **CentralSquare** (CAD Enterprise / Pro pages): "Advanced unit recommendations instantly identify the
  best available resources"; "the closest, most appropriate unit". The method is not stated. "More than
  8,000 agencies".
- **Mark43 CAD**: "unit recommendations using real-time locations, ESRI data, vehicle specs, and
  localized insights". The method is not stated.
- **Tyler Enterprise CAD**: the product page returned 403. Its published specification says the client
  supplies "the appropriate polygon layers needed for Unit Recommendations and Run Cards in an industry
  standard Esri file format".
- **Hexagon (HxGN OnCall Dispatch)**: hexagon.com returned 403 on every page. **Not cited.**
- **This app coexists with every CAD above.** Recommending a unit is CAD's feature, and CAD decides.

*Overlay and awareness tools — position without the recommendation.*
- **Tablet Command** (tabletcommand.com, /integrations, 4.3 release notes):
  - "Track real-time unit locations with AVL", device-, modem- and CAD-based, plus "Shared AVL" for
    mutual aid.
  - Statuses through "two-way CAD sync".
  - A **closest-unit function is not stated**, nor is GPS refresh.
  - Sold to fire departments and EMS.
- **Intterra** (intterra.io, /aware, /metro):
  - AVL is not stated on the pages read.
  - "AwareCA is California's source for authoritative emergency information directly from public safety
    agencies"; "2/3 of California's population is covered".
  - A **closest-unit function is not stated.**
- **Zetron** (AVL At-A-Glance, May 2026):
  - It "pulls multiple AVL feeds, even from other vendors".
  - "AVL fencing" alerts dispatch when a radio leaves a designated area.
  - **The plainest staleness statement read anywhere:** "If a unit's AVL connection to dispatch is
    disrupted, the unit is highlighted in yellow … After an interval of time, that can be set by the
    system administrator, the unit turns red, alerting the dispatch to check on the unit via radio or
    escalate the problem."
- **CompassCom** (compasscom.com, CompassAVL, CompassRespond): "Esri®-based AVL" for public safety.
  - "Supervisor Location Polling … request updated radio locations on demand".
  - It can "configure how much location delay is shown to the public".
  - A closest-unit function and fix age are **not stated**.
- **BCS MARVLIS**: the vendor's site did not resolve. **Not cited.** The old study's "Impedance Monitor"
  and its response-time claim are not carried forward.

*Esri — the stack the buyer may already own, and the one this app runs on.*
- **ArcGIS Velocity**:
  - "monitoring real-time vehicle locations" from "nearly any source".
  - Its Samsara feed "can be polled as often as every five seconds" (subscription and API key required).
  - Its Geotab feed recommends polling "every 30 seconds or greater" and warns: **"Provided data may be
    older than the time stamp of the last poll made by the feed."** That is Esri's own documentation
    saying that the poll time is not the fix time.
- **Location sharing (Field Maps / Track)**:
  - Its last-known-locations layer is "a single record for each user representing their most recently
    reported location".
  - It carries both `location_timestamp` (when the device recorded the fix) and `created_date` (when the
    server received it).
  - The data to compute fix age is in the schema. **No page read says it is displayed.**
- **Network Analyst closest facility**: the worked example is "the three closest fire stations to a
  fire incident using `DriveTime` as the impedance". No capability or type filter is described.

*Fleet telematics — the private buyer's AVL.*
- **Samsara**: dispatchers "identify the nearest officer" (Washington County Sheriff). The City of Cocoa
  case study finds "the nearest driver (even factoring in live traffic)". No refresh rate is stated.
- **Geotab**: "The Nearest feature leverages real-time traffic data to provide you with accurate distance
  and estimated arrival times". Logging is adaptive ("curve logging"), not a fixed ping.
- **Verizon Connect** (reseller pages): "quickly locate the closest unit"; "Native integration with Esri
  ArcGIS".
- **Motive**: "GPS and telematics updates every 1-2 seconds".
- **None of the four shows a per-unit fix age, and none is incident- or type-aware.**

*Private security and airside — the named private half.*
- **Trackforce TrackTik** (security guard dispatch): "The system identifies the closest available
  officer by live status and ETA"; "Automatic nearest-officer matching". It is the closest private
  analogue to this question. It is ETA-based, and refresh is not stated.
- **Genetec Security Center** ("Replaying patrol vehicle routes", 5.12): it can "track the patrol
  vehicle's live position on a map".
- **Airside**:
  - uAvionix Surface Awareness: "a live view of vehicles on runways and taxiways"; users include "airport
    operations, ramp towers, ARFF".
  - FreeFlight VMAT: "every vehicle is positively identified and visible".
  - Both are surface awareness for controllers, with no nearest or dispatch logic.
- **No port product was page-verified.**

*Aircraft.*
- **Watch Duty**'s "Firefighting Aircraft Tracker" is a paid "Member Feature". The ADS-B Exchange case
  study says it is configured "to display only fixed-wing air attack aircraft and rotary firefighting
  assets". It shows no ground units.
- **ADS-B Exchange** shows "all aircraft broadcasts as received".
- **Not cited:** Watch Duty's own help article (403) and the wildland TAK feed page (fetch failed).

*Open source.* **Traccar** (Apache 2.0): "Follow your devices in real time", geofencing, alarms. Nearest
and last-seen are not stated.

**What the field shows (only what was read):**
- **Recommending a unit is a CAD feature, and every vendor that states its method uses drive time or
  ETA.** That covers Spillman Flex, Samsara, Geotab, TrackTik and Esri closest facility. **None
  advertises straight-line distance.** So this app must never look like it is competing on the ranking.
  Its straight-line rank is a labelled screen beside the decision.
- **Fix age is shown by 2 of the 20 products read, and only as a colour.** Zetron goes yellow → red
  after an admin-set interval. PremierOne 4.6.21 shows "yellow for Stale, red for Inactive" and states
  no threshold. **No page shows the age as a clock** ("fix 4 min old"). None puts the age next to the
  distance it qualifies.
- **The data to compute fix age is everywhere.** Esri's schema separates fix time from upload time.
  Velocity's own docs warn that the data may be older than the poll. A mixed fleet reports at different
  rates: one product polls every 1–2 seconds, another recommends 30 seconds or more, and logging can be
  adaptive. **The age of a position differs unit by unit, and the field hides it.**
- **NIMS resource typing appears on none of the vendor pages read.** "Most appropriate" (CentralSquare),
  "vehicle specs" (Mark43) and "run cards" (Tyler) are the nearest phrases, and none names a type.
- **No published live unit position exists for California.** Step 2's probe found:
  - CAL FIRE's aircraft-tracking view is now token-gated.
  - Both Cal OES fleet layers are frozen. One is an August 2024 vendor dump. The other is a 2022
    assignment roster of 258 Cal OES engines, with no fix time.
  - CAL FIRE's helicopter water-drop log is live, each drop written about a minute after it happens
    (Step 3b re-probe). It records drop **events**, not positions.
  - Keyless ADS-B sources exist but serve no CORS headers, and one is self-declared deprecated.

  The live lane is, and can only be, **the customer's own AVL**.

**The new number — what this app says that the benchmarks cannot.** For the clicked incident and the
stated kind and type, the app gives **one recommendation sentence that carries its own evidence**:

> *"Nearest available Engine Type 3: E-14 — 2.1 km straight-line (not travel time) — fix 0:32 old. 3 of
> 5 available Type 3 engines have a fix inside the feed's 60 s cadence; 2 are stale and ranked with their
> age."*

Behind it, the **fleet figure**: **FRESH n of m available**. Of the units in the NIMS Available state, it
counts how many have a fix inside the feed's own stated cadence. It is broken down by kind and type and
shown beside the counts of Assigned and Out of Service. Every ranked line carries its distance, type and
fix age as a clock. A stale unit is ranked, never hidden, and wears its age.

No product read today:
- puts fix age as a clock next to the distance it qualifies
- counts how much of the available fleet of a type is fresh enough to trust
- filters "nearest" by NIMS type

CAD keeps the decision. **In the demo every figure is computed over the generated fleet and labelled
"generated — demo fleet"**. The numbers become measured only on the customer's own AVL.

**Honest scope (never the system of record).**
- **Beside dispatch, not in it.** The app is not CAD, not a resource-ordering system, not a radio gateway
  and not the resource inventory of record. The notice bar says CAD dispatches. It also says the
  ranking is straight-line and not travel time.
- **Positions are read on a stated polling cadence** from the customer's published AVL layer. The
  supported routes are Velocity / GeoEvent output, Esri location sharing's last-known-locations layer, or
  a telematics vendor's layer. "Live" means polling at that cadence. Raw telemetry ingest is out of scope.
- **The customer's AVL is the headline lane.** In the demo it is **empty, with its citation**: "your AVL
  feed connects here — none is published openly for California".
- **The demo fleet** is generated and placed **at real published station points**: CAL FIRE Facilities
  for Wildland Fire Protection, 931 active stations.
  - Types are seeded under NIMS / NWCG typing, and status is seeded.
  - The units **never move**.
  - It is a separate source, never joined to a real unit or incident.
  - "Generated — demo fleet" is on every row, popup and export.
- **One real air-activity lane** binds, CAL FIRE's helicopter water drops. It is labelled "drop events,
  not positions" with its own age. It never enters a fleet figure.
- **The question survives the write rule.**
  - A recommendation is said, not written. The "recommended" marks and the follow list are local to
    this browser, labelled "local — not shared".
  - They leave as a situation PDF and a units CSV.
  - Status changes belong to CAD, so the app has no status control.
  - **No shared write is needed, and no write-back is documented.** Positions come from the customer's
    AVL; dispatch is CAD's.
- **Typing definitions are a dated extract**, because the RTLT API is available only on request. A
  customer's own type codebook replaces the extract.

**Buyer of record.** The **operations chief of a fire or EMS agency**, and the duty officer or EOC resource
desk beside dispatch.

**Named private buyers:**
- **campus and giga-project security fleets**, whose dispatch analogue (TrackTik) ranks by ETA
- **airport and port operations**, whose airside systems show vehicles but recommend nothing

Their AVL is the telematics they already pay for (Samsara, Geotab, Esri location sharing), read through
the same connector.

**Market.** **California.** CAL FIRE's facilities and water-drop layers, Cal OES's closest-resource bulletin
and the national typing definitions make it the place where the station seed, the typing and the
"no open AVL" finding can be **verified**. That is not necessarily where the buyer is. **English only.**
The old design carried an optional Arabic/RTL locale. This research found no second-language audience for
an internal operations tool, and any buyer's need for one is an **out-of-scope finding**, not built. The
capability sweep records *"i18n / bilingual — deliberately not used: English-only product decision."*

**For the rebuild — kept, wrong, changed.**

*What the old app got right, and what is kept:*
- the units as the anchor, not the incident
- one click on an incident ranks the nearest **available** units and flashes the first
- distance as the honest default, with drive time only where a routing engine is named
- heading-rotated markers
- the **fix-age fade with a red-ringed stale beacon**. Zetron and PremierOne's yellow → red confirm the
  pattern, and the research shows no one goes further
- the exception banner (stale · out of service)
- the follow card
- a situation export with the feed vintage printed on it

*What it got wrong:*
- Its default was a **synthetic moving fleet**: invented tracks, presented as the populated picture.
- It sold a **"genuinely-live aircraft feed"**. That layer had three rows and was months stale in July,
  and it is token-gated now.
- It claimed **"interoperates via EIDO"**, which was never built.
- Its **nearest ignored type**: availability only, so "nearest unit" could be the wrong kind of unit.
- It mapped Cal OES vendor codes 0/2/3 as if they were statuses.
- It framed itself as a **dispatch board** ("commit it now"), with the 911 dispatcher as its persona.
  That is CAD's seat.
- It carried a **Wall** button, a 2,339-layer catalog drawer and a docked status rail that its own
  template (launchpad) did not have.
- It carried an optional Arabic/RTL locale.
- It mounted MapLibre's zoom, a hand-built legend and a deny-listed basemap.
- It **cited figures this study could not re-read**: market shares, contract values, MARVLIS's
  response-time result and acquisition prices. None is carried forward.

*What changes:*
- **The question is NIMS-shaped.** "Nearest" is always "nearest **available** unit **of a stated kind
  and type**". Status is mapped onto Assigned / Available / Out of Service from the customer's codebook.
- **Fix age becomes a clock next to every distance**, and the fleet figure counts **FRESH n of m
  available**.
- **The persona moves beside dispatch.** The output is a recommendation sentence; CAD decides.
- **The data premise changes.** The customer's AVL is the headline lane, empty with its citation in the
  demo. The demo fleet is static at real stations and labelled generated. The water drops are a
  labelled event lane, not a fleet.
- **The layout becomes a true launchpad.** The vitals are a pinned card that cannot be closed. The Wall,
  the drawer and the docked rail leave.
- **The standard map controls arrive**, with the full keyless basemap gallery.

### 1.1 Sibling collisions (confirmed)

This app is anchored on **units across the fleet**. It ends in **a recommendation beside dispatch**: which
available unit of a stated type is nearest, and how old its position is. Every sibling below is anchored on
something else. Where a device belongs to a sibling, it is barred here.

**The operating picture** is anchored on one incident and owns:
- the incident rail
- the dossier of essential elements with their briefable count
- the SITREP draft
- the operational-period bar
- the catalog drawer

Here an incident is only a **target to click**. There is no incident rail, no dossier, no drawer and no
briefing.

**The watch wall** watches the jurisdiction unattended through a shift. It owns:
- the rotating stage
- the escalation interrupt with its Hold
- the feed-bar dots
- the shift brief
- wall mode

This app is operated, not watched. Its exception banner lists stale and out-of-service **units**. It never
breaks in, rotates or holds, and it has no Wall button.

**The lifeline board** owns:
- the eight Community Lifelines with their suggested-then-confirmed chips
- the cascade lens

This app colours units by NIMS status only, never a lifeline.

**The mutual-aid board** owns:
- typed **request lines** for resources we do not have
- their routing chain
- the typing-definition detail
- the EDXL-RM preview

It shows no unit positions. This app uses typing only to **filter units we can see**. It drafts no request
and exports no EDXL-RM. Cal OES's closest-resource bulletin is cited here only for the word "closest",
never for ordering.

**The hazard analyzer** owns:
- the drawn, buffered or imported zone
- the exposure ledger

Fire facilities appear there as fixed sites. Here stations are only where generated units sit. There is no
zone and no exposure count.

**The data exchange** owns:
- sharing agreements
- the grant matrix
- data requests

This app shows none.

**The evacuation lookup** owns:
- the address-to-zone card
- the nearest open shelters for one address

Its "nearest" is shelters for a resident. This app's is units for an incident, and it has no address card.

**The damage viewer** owns class counts and the photo pager after the event. **The after-action story**
owns:
- the narrative of a closed incident
- warning lead time
- the empty CAD-response-time lane

This app records **no response times and replays no track history**. The old breadcrumb time slider is
retired.

**The CAP console** owns the alert timeline and the CAP 1.2 composer. Here alerts are not even targets.

**The public crisis map** is public. This app is **internal**: unit positions are never published, and it
has no public view or share-to-public mode.

**The site-risk app** owns a customer's own site register and the invoke / pre-stage / watch marks. A
private security fleet uses this app for its vehicles and that one for its sites.

**The NG9-1-1 portal** validates address points, road centrelines and PSAP boundaries. This app claims no
NENA conformance.

**The defensible-space programme** is pre-season, with no units.

**Across categories:** none is on the record for this app. Telematics for a utility's or a city's
work fleet would be a different question — no incident, no NIMS type — and is not built here.

## 2. UI design spec

**Template: `launchpad`** — Launchpad (lineage: Experience Builder *Launchpad* / Web AppBuilder classic),
its **live variant**. The library silhouette is *a full-bleed map with nothing docked; a floating icon dock
at the bottom centre opens each tool as a floating card; a "follow" card tracks one moving feature*. This
app is that silhouette with two changes the business forces. **The vitals card is pinned and cannot be
closed** — a fleet figure that can be hidden is a fleet figure nobody reads. **The dock holds only this
app's four tools — Nearest · Units · Follow · Status** — and never layers, basemap or legend, which live in
the standard map-controls cluster. Everything the template needs is written out below, so a builder never
looks anything up. **Build path: the house vanilla pattern** (`strata/docs/guide/building-apps.md` §1). The
`AppLayout` in §2.3 is the record of the design for the React path; §5 builds the same design as a
no-build app.

### 2.0 The boundaries this design is built inside — rules, not prose

These hold on every screen and in every export. A builder who finds one of them inconvenient has found a
defect in the build, not in the rule.

1. **Beside dispatch, never the system of record.** The app reads published layers and the customer's own
   AVL layer, and writes to none of them. Nothing it does changes a source another user reads. The
   operator's own marks — **"recommended" marks** (target · unit · distance · fix age · time) and the
   **follow list** — are **held in this browser**, labelled **"LOCAL — NOT SHARED"** wherever they are
   shown and in every export, and leave only as the two exports this recipe names: the **situation
   summary (PDF, browser print)** and the **units CSV**, for the customer's own systems to ingest. **No
   write-back is documented** — positions come from the customer's AVL and dispatch is CAD's; there is
   nothing for this app to write. **There is no status control**: a unit's state changes in CAD and on the
   radio, never here.
2. **Never an authoritative channel.** It is not CAD, not dispatch, not a resource-ordering system, not a
   radio gateway and not the resource inventory of record. The notice on the face of the app says so —
   *"A recommendation beside dispatch, not a dispatch. CAD decides, by its own run cards and travel times.
   Distances here are straight-line, not travel time."* — and every export repeats it word for word.
3. **Seeded records meet all four conditions, and are never measured.** The **demo fleet** is the one
   seeded lane: one generated unit per **active CAL FIRE fire station** (real published geometry — never an
   invented coordinate), its kind and type mix taken from a **published roster aggregate** (Cal OES Fire
   Resource roster: Type 1 117 · Type 3 117 · Hazmat 24 of 258, §4.4), its state and fix age seeded by a
   stated rule (§2.1), held in **its own source** that is never joined to a real unit or a real incident,
   **never moved**, and labelled **"GENERATED — DEMO FLEET"** on every marker popup, row, card line and
   export line. Every figure computed over it says *generated*. It never mixes into a figure computed from
   the customer's AVL: when the customer's feed is connected the two lanes are counted **separately**, and
   the demo lane can be switched off.
4. **The customer's AVL is the headline lane, and in the demo it is empty with its citation.** *"Your AVL —
   not connected. No live unit position is published openly for California: CAL FIRE's aircraft tracking
   view is token-gated, and both Cal OES fleet layers are frozen (August 2024 and April 2022). Connect your
   own AVL layer here."* Never substituted by a look-alike.
5. **Every live number shows its age.** Each feed carries **time of record**, **time of fetch** and its
   **polling cadence** in the vitals card's feed lines; each unit carries **its own fix time and fix age as
   a clock** (*"fix 0:26 old"*), next to every distance it qualifies. **Poll time is never a fix time.** A
   failed refresh **keeps the last good** units and incidents and degrades only the feed line; the unit
   markers keep ageing on the clock (a unit whose feed failed does not freeze young).
6. **Empty and "no feed here" are designed screens, and they are different screens.** *Empty* means the
   feed answered and has nothing (*"No wildfire incidents in California in the WFIGS current feed as of
   16:31 (fetched 16:31; polled every 5 min) — click any map point to rank from it"*). *No feed here*
   means no open source exists (rule 4). *No candidate* is a third: *"No available Engine Type 3 in this
   tracker — 0 of 425 Engine Type 3 are Available (122 Assigned · 42 Out of Service)."*
7. **Distance is straight-line and says so.** Great-circle distance from the incident's **point of
   origin** (or the operator's map point) to the unit's **last fix**, haversine on a 6,371.0088 km sphere,
   labelled *"straight-line — not travel time"* on the card, on every ranked line's hover, on the drawn
   rank lines, in the PDF and in the CSV column name. **No drive-time, no ETA, no route.** Naming a routing
   engine is out of scope for this build (§2.8).
8. **A stale unit is ranked, never hidden.** Availability and fix age are separate facts: an available unit
   whose fix is stale is ranked by its last fix and **wears its age and a red ring**; the recommendation
   sentence then names both the nearest-by-last-fix and the nearest **fresh** unit (§2.1).
9. **Never silently truncated.** Every list says *n of N*; the ranked list says *"+256 more of 261
   available — ranked, not shown"*; the exception list says how many it isolates; a capped CSV or PDF list
   says what it dropped.
10. **Keyless only.** CAL FIRE's aircraft-tracking view and Cal OES's `FireStations` are **token-gated** —
    named as such, not bound, not substituted. Keyless ADS-B sources are recorded and **not bound** (no
    CORS, one self-declared deprecated, and not a fleet). The conversational Ask layer is off; nothing here
    depends on it.
11. **Internal.** Unit positions are never published from this app: no public view, no share-to-public
    mode, no embed. The deep link carries the **target and the type**, never a unit position and never the
    connector URL.
12. **English only.** No `lang-switch`, no second locale, no RTL, no bilingual aliases or popup labels. The
    old app's optional Arabic locale is not carried forward.
13. **California** is the market because the station seed, the incident targets, the air-activity lane and
    the "no open AVL" finding can all be verified there — not because the buyer is there.
14. **The standard map controls on the one map** — §2.5 is the binding block.

**Sibling devices this app must avoid** (the reasons are in §1.1; restated here as build rules). **No
incident rail**, no dossier of essential elements, no SITREP, no operational-period bar and no catalog
drawer — an incident is only a **target to click**. **No rotation, escalation interrupt, Hold, feed-bar
dots of a wall, shift brief, wall or kiosk mode, and no Wall button.** **No lifeline colours** — units are
coloured by NIMS state only. **No request lines, no routing chain, no typing-definition detail (pump, tank,
crew minimums), no EDXL-RM** — typing is used only as a **filter on units we can see**, by name. No drawn,
buffered or imported zone and no exposure count. No sharing agreements, grant matrix or data requests. **No
address search and no address card.** No damage classes, no photo pager. **No response times, no track
history, no breadcrumb replay, no time slider.** No alert timeline or composer. **No public view.** No site
register. No NENA conformance claim. **No EIDO interoperability claim.**

### 2.1 The signature loop — the thing that *is* the app

> **Click an incident. The nearest available units of the type you need rank by straight-line distance,
> each with its fix age as a clock; the first flashes; one sentence carries the recommendation and its
> evidence. Follow a unit, mark the recommendation (local), and hand the situation on — CAD decides.**

**The recommendation sentence** — the app's one output, printed on the Nearest card and in the PDF. Literal
from §4.8 (generated demo fleet, Timber incident, 2026-10-21):

> *"Nearest available Engine Type 3: E3-8 — 39.8 km straight-line (not travel time) — fix 0:20 old. 4 of
> the 5 ranked have a fix inside the 60 s cadence; 0 late, 1 stale — ranked with their age, never hidden.
> Generated — demo fleet."*

When the nearest available unit's fix is **not fresh**, the sentence names both (literal, §4.8, Engine
Type 1 at Timber):

> *"Nearest available Engine Type 1 by last fix: E1-6 — 46.2 km straight-line (not travel time) — fix
> 33:45 old (STALE — it may have moved). Nearest with a fresh fix: E1-309 — 63.0 km. …"*

**The fleet figure — FRESH *n* of *m* available.** Of the units in the NIMS **Available** state, how many
have a fix no older than the feed's **stated cadence**. Shown for the selected kind and type (the vitals
headline) and for every kind and type (the Status card), beside the Assigned and Out of Service counts.
Literal from §4.8: *"FRESH 208 of 261 available — Engine Type 3 · assigned 122 · out of service 42"*, and
fleet-wide *"FRESH 444 of 561 available"*.

**Fix-age bands** (the colour is never the only channel — each band is a word on the line):

| Band | Rule | On the map | On a line |
|---|---|---|---|
| **fresh** | fix age ≤ the feed's stated cadence (demo: 60 s) | full opacity | `0:26` in the live colour |
| **late** | cadence < fix age ≤ the stale threshold | opacity 0.75 | `2:41 · late` in the late colour |
| **stale** | fix age > the stale threshold (default **5 min**, the customer sets theirs) | opacity 0.45 + **red ring** | `33:45 · STALE` in the stale colour |

No standard sets a fix-age threshold (§1). The app prints the cadence and the threshold it is using on the
vitals card — *"fresh ≤ 60 s (feed cadence) · stale > 5 min (default — set yours)"* — and never presents
either as a standard.

**NIMS states — the only colours a unit wears.** Every unit is in one of three NIMS resource states, with
the ICS 219 sub-state where the feed carries one:

| NIMS state | Sub-states shown | Colour (map, identical both themes) | Counts as a candidate |
|---|---|---|---|
| **Available** | — | `#39d98a` | **yes** — the only state that does |
| **Assigned** | en route · on scene | en route `#f5a623` · on scene `#4aa3ff` | no |
| **Out of Service** | O/S Rest · O/S Pers · O/S Mech | `#8a8f98` | no |
| **Unmapped** | the source's code, verbatim | `#8a8f98`, dashed outline | **no — never treated as Available** |

A customer's CAD codebook (en route, on scene, at hospital, …) maps onto these through the connector's
**codebook** (§3.2); a code the codebook does not name is **Unmapped**, counted on the vitals card, listed
in the exception banner, and never ranked.

**Kind and type — a filter on units we can see.** The Nearest card's picker carries a **dated extract of
NIMS / NWCG kind and type names** (*"typing names: NIMS RTLT and NWCG, extract of 2026-10-21"*): *Engine
Type 1 … 7*, *Hazmat unit (no numbered type)*, *Ambulance — BLS / ALS (no numbered type)*, and any kind a
connected roster adds. Two rules: **exact** (default — "Engine Type 3") or
**this type or higher capability** (*"Engine Type 3 or higher capability (Types 1–3)"*, because Type 1 is
the higher capability, §1). A kind with no numbered type has only *exact*. The picker shows names only —
**no pump, tank or crew definition** (a sibling's device).

**The lanes, top first.**

| Lane | What it is | In the demo |
|---|---|---|
| **Your AVL** (headline) | the customer's published AVL layer, read through the connector (§3.2) at its stated cadence | **empty with its citation** (rule 4) |
| **Demo fleet** — *generated* | 931 units at the 931 active CAL FIRE fire stations, seeded (below) | on, labelled on every line; switchable off |
| **Incidents** — targets | WFIGS current wildfire incidents in California (point of origin) | live, 5-min poll |
| **CAL FIRE helicopter water drops** — air activity | drop **events**, written about a minute after each drop — **not positions** | live, last 7 days, 2-min poll; never a target, never in a figure |
| **CAL FIRE stations** — context (off) | active fire stations, air-attack bases, helibases | the seed geometry |
| **Cal OES fire mutual-aid regions** — context (off) | the six regions, number only | geometry only |

**The demo-fleet seed rule** (implemented once in `fleet.mjs`, re-run by the live suite; §4.8 prints its
output). For each station row with `TYPE LIKE 'FS%' AND FACILITY_STATUS='Active'`, read in `OBJECTID` order:
- `h(salt) = first 8 hex digits of SHA-1("avl-demo-v1:" + salt + ":" + GlobalID)` as an unsigned integer.
- **Kind / type** from `h("kind") mod 258`: `< 117` → *Engine Type 1* (`E1-<OBJECTID>`); `< 234` →
  *Engine Type 3* (`E3-<OBJECTID>`); else *Hazmat unit, no numbered type* (`HM-<OBJECTID>`) — the
  published Cal OES roster's 117 / 117 / 24 mix.
- **State** from `h("status") mod 100`: `< 62` Available · `< 80` Assigned, en route · `< 88` Assigned, on
  scene · `< 93` O/S Mech · `< 96` O/S Rest · else O/S Pers. **These proportions are the demo's own** (no
  published status aggregate exists), printed on the Status card.
- **Reporting** from `h("report") mod 100`: `< 12` **silent** — last fix `360 + h("phase") mod 3300`
  seconds before the demo started, and it only ages; `< 22` **slow** — reports every 180 s; else reports
  every 60 s. A reporting unit's fix age at time *t* is `(t + h("phase") mod every) mod every` seconds.
- **Position** = the station's point (`outSR=4326`). **No heading, speed 0.** Units never move.
- **Station name** carried for the popup (*"at Hopland FS (MEU Hopland FS) — generated unit"*).

**What opens first.** With no deep link the app opens on **California** with the Nearest card open,
**Engine Type 3** chosen, and the **largest wildfire incident not yet 100 % contained** in the WFIGS
California feed as the target (`IncidentSize DESC`, `PercentContained IS NULL OR < 100`) — so the first
screen shows the recommendation sentence, its ranked lines and the fleet figure. With no wildfire incident
it opens with no target and the empty-feed line (rule 6), the Nearest card asking for a map point. A deep
link (`?target=…&kind=…&type=…&rule=…`) restores a target.

### 2.2 The inlined layout skeleton — desktop

Dark control-room surface: a full-bleed map; floating, rounded cards; nothing docked.

```
┌ MAP (full-bleed) ─────────────────────────────────────────────────────────────────────────────────────┐
│ ┌ TITLE CARD (pinned) ──────────────────────────────────┐   ┌ ⚠ 96 units stale · 94 out of service ┐    │
│ │ ◉ Unit Tracker · California          [⤓ PDF][⤓ CSV][◐]│   └──── exception pill — click: isolate ─┘    │
│ │ A recommendation beside dispatch, not a dispatch. CAD  │                         ┌────────────────┐    │
│ │ decides. Distances are straight-line, not travel time. │                         │+ − ⌂│▤ ◫ ≡ ⛶   │    │
│ ├ VITALS (pinned — cannot close) ───────────────────────┤                         └────────────────┘    │
│ │ FRESH 208 of 261 available · Engine Type 3             │   ┌ NEAREST (floating, draggable) ──────────┐ │
│ │ GENERATED — DEMO FLEET · 931 units                     │   │ Target  Timber · Monterey · 25,350 ac  │ │
│ │ Available 561 · Assigned 276 (en route 194 ·           │   │ 97 % · WFIGS record 10-21 00:10 UTC    │ │
│ │ on scene 82) · Out of Service 94 · Unmapped 0          │   │ [Engine ▾][Type 3 ▾] (•) exact ( ) ≥   │ │
│ │ Online (fix ≤ 60 s) 750 · late 73 · stale 108          │   │ ── Nearest available Engine Type 3: E3-8│ │
│ │ fix age avg 4:12 · median 0:39 · oldest 1:00:53        │   │ — 39.8 km straight-line (not travel     │ │
│ │ fresh ≤ 60 s (feed) · stale > 5 min (default — set     │   │ time) — fix 0:20 old. 4 of 5 fresh …   │ │
│ │ yours)                                                 │   │  1 E3-8     39.8 km  0:20         ●    │ │
│ │ FEEDS                                                  │   │  2 E3-1066  42.1 km  0:58         ●    │ │
│ │ ○ Your AVL — not connected (none published openly in   │   │  3 E3-1613  72.5 km  0:31         ●    │ │
│ │   CA) [Connect…]                                       │   │  4 E3-147   83.4 km  31:35 STALE  ◎    │ │
│ │ ● Demo fleet · generated 16:31 · every 60 s            │   │  5 E3-327   86.6 km  0:56         ●    │ │
│ │ ● Incidents · record 00:36 · fetched 16:31 · 5 min     │   │  +256 more of 261 available — show     │ │
│ │ ● Water drops · newest drop 16:20 · written per event │   │ [★ Mark recommended — local] [Clear]   │ │
│ │   (~1 min) · fetched 16:31 · every 2 min · events, not │   │ Recommended (LOCAL — NOT SHARED) 0 ▾   │ │
│ │   positions                                            │   └─────────────────────────────────────────┘ │
│ └────────────────────────────────────────────────────────┘                                              │
│              units: ● available ● en route ● on scene ● out of service ◎ stale ring · ◇ generated       │
│              ‒ ‒ ‒ dashed rank lines target → ranked units, labelled "39.8 km straight-line"            │
│              ✚ incidents (target ringed) · 💧 water drops (7 d) · stations / regions (off)               │
│                                                                                                         │
│ ┌ LEGEND (G) ┐                  ┌──── DOCK ────────────────────────────┐              lon/lat/zoom      │
│ └────────────┘                  │  ✚ Nearest   ▤ Units   ◎ Follow   ▦ Status │                        │
│                                 └──────────────────────────────────────┘                                │
└─────────────────────────────────────────────────────────────────────────────────────────────────────────┘
```

The map-controls cluster sits **top-right inside the map**, fixed; its drawer opens beside it. The
**title + vitals card** is one pinned floating card top-left (320–480 px wide, resizable by its right edge
and by keyboard; it collapses to its headline line with `V` but **never closes**). The **exception pill**
floats top-centre and exists only while there is an exception. The **dock** floats bottom-centre and never
covers the attribution. Tool cards open **right of centre, below the cluster** (Nearest, Follow) or **left,
above the dock** (Units, Status); each is draggable by its header, resizable by its edge and corner, and
closes with `✕` or `Esc`. A card never covers the cluster or the open drawer. Legend bottom-left (toggled by
the cluster's legend button); lon/lat/zoom bottom-right. **No scale bar** (§2.5).

**Units card** (dock ▤): *"931 units · 931 of 931 shown"* · chips: state (Available · Assigned · Out of
Service · Unmapped), band (fresh · late · stale), lane (Your AVL · Demo fleet) · table *Unit · Kind/type ·
State · Fix age · Straight-line to target · Where (station, generated)* · row click adopts (fly + popup +
flash + follow card), a second click releases · *[Connect your AVL…]* on the Your AVL lane line.
**Follow card** (dock ◎): the adopted unit — id, lane label, kind/type, NIMS state and sub-state (and the
source code when mapped from a codebook), fix time (UTC and local), fix age as a ticking clock, received
time when the feed carries one, heading and speed when it carries them, straight-line distance to the
target, *[◎ Follow — pan on each poll]*, *[☆ Add to follow list]*; below it the **follow list (LOCAL — NOT
SHARED)**, each line with its fix age ticking. A generated unit's card says *"Generated — demo fleet. This
unit sits at a real station and never moves."*
**Status card** (dock ▦): the fleet figure by kind and type × state (*FRESH n of m available · assigned ·
out of service · unmapped*), a fix-age stacked bar per state (fresh · late · stale), the demo's seeded
proportions, the codebook in force, and the stale threshold control (*"stale after [5] min — this
browser"*, local).

**Phone (`small`).** The map stays full-bleed; the cluster stays top-right. The title + vitals card
collapses to a **one-line strip at the top** — *"FRESH 208 of 261 · Engine T3 · GENERATED"* — that expands
on tap and never closes; the notice line wraps beneath it and is never hidden. The dock stays bottom-centre
as four icons; each tool card opens as a **bottom sheet** (60 % height, drag to full). The exception pill
sits under the strip.

**Why this silhouette.** Three were considered. *A status board* (a big unit table with a small map) is
rejected: it is the dispatcher's CAD screen again, makes the table the protagonist, and pushes the
distance — the thing being judged — off the map; a table-first silhouette also belongs to a sibling. *A
split ops console* (KPI strip over a boxed map, ranked list docked right) is rejected: it turns the vitals
into a dashboard that someone has to read across, and it is the old app's docked status rail that the
template never had. **The launchpad wins** because the question is literally *"where is everything, and
what is nearest to this point?"* — a map question — and the floating cards let the operator keep the
target, the ranked units and the straight lines on one uncluttered surface, with the fleet figure pinned
where it cannot be dismissed. It reads as the opposite of a dashboard, which is the point: this app sits
**beside** the dashboards and CAD screens, not in place of them.

### 2.3 The `AppLayout` sketch

Widget ids are the connection endpoints in §2.4. `config: { "$ref": "layers.json" }` is the map spec of
§5.4. Four app-local widgets (§2.9) carry the parts no registry widget can; each has a named fallback that
ships. Windows follow the launchpad idiom: declared `open:false` (Nearest `open:true`), non-modal,
opened and closed by the dock through `showHide`.

```jsonc
{
  "version": "1",
  "theme": { "$ref": "§2.6 ThemeSpec" },
  "pages": [{
    "id": "tracker", "title": "Unit Tracker", "type": "fixed",
    "root": { "kind": "section", "mode": "fixed", "style": { "height": "100%", "position": "relative" }, "children": [
      { "kind": "widget", "widget": { "id": "the-map", "type": "map",
          "props": { "config": { "$ref": "layers.json" }, "mapControls": { "$ref": "§2.5" } } } },

      { "kind": "panel", "id": "vitals-panel", "dock": "float", "collapsible": false, "resizable": true,
        "width": 360, "minWidth": 320, "maxWidth": 480,
        "style": { "position": "absolute", "top": "12px", "left": "12px", "zIndex": 6 },
        "responsive": { "small": { "width": 360, "style": { "top": "0", "left": "0", "right": "0" } } },
        "children": [
          { "kind": "row", "mode": "flow", "gap": 8, "children": [
            { "kind": "widget", "widget": { "id": "title", "type": "text", "props": { "content": "◉ Unit Tracker · California", "as": "h3" } } },
            { "kind": "widget", "widget": { "id": "btn-pdf", "type": "button", "props": { "label": "⤓ Situation PDF", "variant": "primary" } } },
            { "kind": "widget", "widget": { "id": "btn-csv", "type": "button", "props": { "label": "⤓ Units CSV", "variant": "ghost" } } },
            { "kind": "widget", "widget": { "id": "theme", "type": "theme-switch", "props": { "initial": "dark" } } }
          ]},
          { "kind": "widget", "widget": { "id": "notice", "type": "text", "props": { "as": "p", "content":
            "A recommendation beside dispatch, not a dispatch. CAD decides, by its own run cards and travel times. Distances here are straight-line, not travel time." } } },
          { "kind": "widget", "widget": { "id": "vitals", "type": "unit-vitals",
              "props": { "headlineFollows": "nearest", "freshRule": "cadence", "staleAfterMin": 5,
                         "lanes": ["your-avl", "demo-fleet"], "generatedLabel": "GENERATED — DEMO FLEET" },
              "dataSource": { "fromWidget": "fleet" } } },
          { "kind": "widget", "widget": { "id": "feeds", "type": "text",
              "props": { "as": "p", "content": "FEEDS — one line per source: time of record · time of fetch · cadence · last error (re-rendered by timer → refresh)" } } }
        ]},

      { "kind": "widget", "widget": { "id": "exception", "type": "button",
          "props": { "label": "⚠ — units stale · — out of service — isolate", "variant": "primary" } } },

      { "kind": "widget", "widget": { "id": "fleet", "type": "unit-fleet",
          "props": { "lanes": {
              "your-avl": { "connector": "local", "emptyText": "Your AVL — not connected. No live unit position is published openly for California." },
              "demo-fleet": { "seed": "avl-demo-v1", "stations": "calfire-stations", "label": "GENERATED — DEMO FLEET" } },
            "states": ["Available", "Assigned", "Out of Service", "Unmapped"] } } },

      { "kind": "row", "mode": "flow",
        "style": { "position": "absolute", "bottom": "18px", "left": "50%", "transform": "translateX(-50%)", "zIndex": 6 },
        "children": [
          { "kind": "widget", "widget": { "id": "dock", "type": "controller", "props": { "tools": [
            { "id": "nearest", "label": "Nearest", "icon": "✚", "content": "Opens the Nearest card (nearestWin)" },
            { "id": "units",   "label": "Units",   "icon": "▤", "content": "Opens the Units card (unitsWin)" },
            { "id": "follow",  "label": "Follow",  "icon": "◎", "content": "Opens the Follow card (followWin)" },
            { "id": "status",  "label": "Status",  "icon": "▦", "content": "Opens the Status card (statusWin)" } ] } } }
        ]},

      { "kind": "window", "id": "nearestWin", "title": "Nearest available", "modal": false, "open": true, "children": [
        { "kind": "widget", "widget": { "id": "nearest", "type": "nearest-card",
            "props": { "targets": ["incidents", "map-point"], "defaultKind": "Engine", "defaultType": "3",
                       "rule": "exact", "show": 5, "distance": "straight-line", "earthRadiusKm": 6371.0088,
                       "marks": { "store": "local", "label": "LOCAL — NOT SHARED" } },
            "dataSource": { "fromWidget": "fleet" } } } ]},

      { "kind": "window", "id": "unitsWin", "title": "Units", "modal": false, "open": false, "children": [
        { "kind": "widget", "widget": { "id": "units", "type": "table",
            "props": { "columns": ["unit_id", "kind_type", "state", "fix_age", "dist_km", "where"],
                       "fieldAliases": { "unit_id": "Unit", "kind_type": "Kind / type", "state": "State",
                                         "fix_age": "Fix age", "dist_km": "Straight-line to target (km)", "where": "Where" },
                       "oidField": "avl_key", "viewportHeight": 320 },
            "dataSource": { "fromWidget": "fleet" } } } ]},

      { "kind": "window", "id": "followWin", "title": "Follow", "modal": false, "open": false, "children": [
        { "kind": "widget", "widget": { "id": "follow", "type": "follow-card",
            "props": { "list": { "store": "local", "label": "LOCAL — NOT SHARED" }, "panOnPoll": false },
            "dataSource": { "fromWidget": "fleet" } } } ]},

      { "kind": "window", "id": "statusWin", "title": "Fleet status", "modal": false, "open": false, "children": [
        { "kind": "column", "gap": 8, "children": [
          { "kind": "widget", "widget": { "id": "status", "type": "table",
              "props": { "columns": ["kind_type", "fresh_of_available", "assigned", "oos", "unmapped"],
                         "fieldAliases": { "kind_type": "Kind / type", "fresh_of_available": "FRESH of available",
                                           "assigned": "Assigned", "oos": "Out of Service", "unmapped": "Unmapped" },
                         "oidField": "kt_key", "viewportHeight": 200 },
              "dataSource": { "fromWidget": "vitals" } } },
          { "kind": "widget", "widget": { "id": "fixbands", "type": "stacked-bar",
              "props": { "title": "Fix age by state — fresh · late · stale", "horizontal": true,
                         "series": [ { "label": "fresh", "value": 0, "color": "#39d98a" },
                                     { "label": "late",  "value": 0, "color": "#f5c26b" },
                                     { "label": "stale", "value": 0, "color": "#ff7b72" } ] } } }
        ]} ]},

      { "kind": "window", "id": "connectWin", "title": "Connect your AVL", "modal": true, "open": false, "children": [
        { "kind": "column", "gap": 8, "children": [
          { "kind": "widget", "widget": { "id": "connector", "type": "avl-connector",
              "props": { "store": "local", "label": "LOCAL — NOT SHARED",
                         "fields": ["unitId", "fixTime", "receivedTime", "heading", "speed", "status", "kind", "type"],
                         "defaults": { "cadenceSeconds": 30, "staleAfterMin": 5 } } } },
          { "kind": "widget", "widget": { "id": "roster", "type": "upload",
              "props": { "title": "Unit roster — unit id, kind, type (CSV; stays in this browser)", "previewRows": 5 } } }
        ]} ]}
    ]}
  }],
  "connections": [ "— §2.4 —" ]
}
```

`fleet` is the app's data spine: it publishes **every unit of every lane** as one output (`recordsChange`,
records `{ avl_key, lane, unit_id, kind, type, state, sub, code, fix_time, fix_age_s, band, received_time,
heading, speed, lon, lat, station, generated }`), so the vitals, the Nearest card, the Units table and the
Follow card can never disagree. `avl_key` is the app's own row key (`<lane>:<unit_id>`), because the
customer's layer declares its own OID (T1) and the demo fleet has none. `vitals` publishes the fleet figure
by kind and type, which the Status table binds. The **`timer → refresh`** connections drive the polls.

### 2.4 Connections

Floor three; this ships **twenty-six**, of eight trigger kinds. Every widget with an id participates.

| # | from | trigger | to | action | options | What the user sees |
|---|---|---|---|---|---|---|
| 1 | `the-map` | `featureSelect` | `nearest` | `refresh` | `{ "widgetId": "nearest" }` | **The loop**: click a wildfire incident → it becomes the target (ringed); the ranked list recomputes. |
| 2 | `the-map` | `mapClick` | `nearest` | `refresh` | `{ "widgetId": "nearest", "target": "map-point" }` | With the Nearest card open, a click on empty map drops a **map point** target (*"map point · operator · local"*). With it closed, the click is identify. |
| 3 | `nearest` | `recordsChange` | `the-map` | `zoomTo` | `{ "layerId": "rank-lines" }` | The map fits the target and the first three ranked units — once per new target, never on a poll. |
| 4 | `nearest` | `recordsChange` | `the-map` | `flash` | `{ "layerId": "units" }` | The first ranked unit flashes. |
| 5 | `nearest` | `recordsChange` | — | `setUrlParam` | `{ "param": "target" }` | `?target=wfigs:{IrwinID}&kind=Engine&type=3&rule=exact` (or `pt:-121.71752,36.21590`) — never a unit position. |
| 6 | `nearest` | `categorySelect` | `vitals` | `refresh` | `{ "widgetId": "vitals" }` | Change the kind/type picker → the vitals headline follows (*"FRESH 202 of 256 available · Engine Type 1"*). |
| 7 | `nearest` | `rowSelect` | `follow` | `refresh` | `{ "widgetId": "follow" }` | Click a ranked line → the Follow card shows that unit (and opens). |
| 8 | `nearest` | `rowSelect` | `the-map` | `zoomTo` | `{ "layerId": "units" }` | …the map flies to it and opens its popup; a second click releases. |
| 9 | `nearest` | `rowSelect` | `the-map` | `flash` | `{ "layerId": "units" }` | …and it flashes. |
| 10 | `nearest` | `buttonClick` | — | `message` | `{ "text": "Marked as recommended — local to this browser, not shared. CAD decides.", "level": "info" }` | *★ Mark recommended* records target · unit · straight-line km · fix age · time in the local list. |
| 11 | `units` | `rowSelect` | `the-map` | `zoomTo` | `{ "layerId": "units" }` | Row click adopts the unit: fly + popup; again releases (empty `oids`). |
| 12 | `units` | `rowSelect` | `the-map` | `flash` | `{ "layerId": "units" }` | …and flashes it. |
| 13 | `units` | `rowSelect` | `follow` | `refresh` | `{ "widgetId": "follow" }` | …and fills the Follow card. |
| 14 | `vitals` | `categorySelect` | `units` | `filter` | `{ "field": "state" }` | Click *Out of Service 94* on the vitals card → the Units table narrows (chip, `×`, *Clear all*). |
| 15 | `vitals` | `categorySelect` | `the-map` | `filter` | `{ "layerId": "units", "field": "state" }` | …and the map shows only those units (a real filter on `avl_state`; the figures keep their denominators). |
| 16 | `exception` | `buttonClick` | `units` | `filter` | `{ "where": "band = 'stale' AND state <> 'Out of Service' OR state IN ('Out of Service','Unmapped')" }` | Click the exception pill → the table isolates stale, out-of-service and unmapped units; click again releases. |
| 17 | `exception` | `buttonClick` | `the-map` | `filter` | `{ "layerId": "units", "where": "<same>" }` | …and the map shows only them. |
| 18 | `status` | `rowSelect` | `units` | `filter` | `{ "field": "kind_type" }` | Click *Hazmat unit* in the Status table → the Units table narrows to that kind. |
| 19 | `status` | `rowSelect` | `the-map` | `filter` | `{ "layerId": "units", "field": "kind_type" }` | …and the map. |
| 20 | `dock` | `buttonClick` | `nearestWin` | `showHide` | `{ "hidden": false, "toggle": true }` | ✚ opens / closes the Nearest card. |
| 21 | `dock` | `buttonClick` | `unitsWin` | `showHide` | `{ "hidden": false, "toggle": true }` | ▤ opens / closes the Units card. |
| 22 | `dock` | `buttonClick` | `followWin` | `showHide` | `{ "hidden": false, "toggle": true }` | ◎ opens / closes the Follow card. |
| 23 | `dock` | `buttonClick` | `statusWin` | `showHide` | `{ "hidden": false, "toggle": true }` | ▦ opens / closes the Status card. |
| 24 | `timer` (live) | `timer` | `fleet`, `the-map` | `refresh` | `{ "sourceId": "<source>" }` | **Polls**: your AVL at its stated cadence, demo fleet re-issue every 60 s, incidents every 5 min, water drops every 2 min. A failed poll keeps last-good and degrades its feed line; fix ages keep ticking. A poll **never re-targets** and never re-flashes. |
| 25 | `roster` | `recordsChange` | `fleet` | `refresh` | `{ "widgetId": "fleet" }` | A roster CSV (unit id, kind, type) joins the customer's AVL units by id — LOCAL — NOT SHARED; identity columns dropped and named. |
| 26 | `btn-pdf` · `btn-csv` | `buttonClick` | `nearest` · `units` | `export` | `{ "format": "pdf" }` · `{ "format": "csv" }` | **Situation summary** print sheet → *Save as PDF*; **units CSV** download (§2.10). |

Also wired, not counted: the `legend` (cluster `G`) emits `categorySelect` and filters the map's unit
classes **without changing any figure**; the connector's *Connect* writes its config to the local store and
refreshes `fleet`.

**Three gaps, stated rather than faked.** (1) `mapClick`, `buttonClick` and `timer` are Phase 2 emitters
still pending in `<StrataApp>` (the bus layer ships; the widget emitters and the `TimerSource` mount do
not); on the React path connections 2, 10, 16–17, 20–24 and 26 wait for them, and the house build wires
them directly. (2) `showHide` has no `toggle` option in the dispatcher (it reads `to` + `hidden`); the house
build toggles, and §7 harvests the gap. (3) No registry action re-targets a widget with a geometry from a
map click, and `recordsChange` carries records, not `oids` — connection 2's `target` option and connections
3–4's use of the ranking's first line are read by the app-local `nearest-card`, not by a shipped
dispatcher.

### 2.5 `mapControls` — the one map (mandatory block)

This app has **one map** (`the-map`). It carries the standard `@strata/map-controls` cluster, vendored,
never hand-built.

```jsonc
"mapControls": {
  "basemap": {
    "initial": "vt-gray-dark",
    "recommendedExtras": ["usgs-imagery-topo", "usgs-topo", "opentopomap"],
    "theme": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" }
  },
  "scale": false,
  "title": "Unit Tracker — California"
}
```

| Requirement | This app |
|---|---|
| **Cluster** | Top-right, inside the map: **zoom in · zoom out · home \| layers · basemap · legend · full screen** — nothing after it (no opt-in tool). Never reordered, hidden or moved, and **never duplicated in the dock**. *Home* fits the current target and its first three ranked units; with no target, California `-124.5, 32.4, -114.0, 42.1`; shift-click always goes to California. |
| **Basemap gallery** | The **full keyless catalog — 33 basemaps** in four groups (OpenStreetMap · Esri · USGS · CARTO), through *Follow the theme*, *Recommended* (the universal 8: `osm`, `osm-dark`, `esri-light-gray`, `esri-dark-gray`, `vt-gray`, `esri-streets`, `esri-imagery-hybrid`, `esri-topo` — plus both halves of the theme pair and the 3 extras) and *More basemaps*. **Never trimmed, never replaced.** |
| **Extras (3 of 3)** | `usgs-imagery-topo` — to see the station, the ground and the access road behind a generated unit or a real fix; `usgs-topo` — wildland terrain and roads under a straight line that may cross a ridge no engine can; `opentopomap` — contours on an open, commercial-OK ground for the same reading, when the USGS service is slow. All three `commercial-ok`. Esri and CARTO entries stay in the gallery with their `non-commercial` tags visible; none is a default. |
| **Theme pair** | `vt-gray` / `vt-gray-dark` (VersaTiles, keyless, `commercial-ok`). The units carry four state colours, a red stale ring, a violet *generated* outline and dashed rank lines — a colourful ground competes with every one of them. Dark is the default (`initial: "vt-gray-dark"` matches `theme.mode`); the authored basemap wins on mount; a theme flip swaps the pair; an explicit pick outranks the theme. **Chosen by screenshot at build** (§6.3 captures the reference target on `osm-dark` and `vt-gray-dark`); if the screenshot overturns it, the recipe's pair changes, not the catalog. |
| **No deny-listed basemap** | The old app mounted an authored style from a host the catalog now deny-lists; it is **not carried forward**. No basemap from `BASEMAP_DENY`, no authored style URL on mount — the map's style is `controls.initialStyle()`. The browser suite asserts `styleDelegateUrls(map.getStyle())` ⊂ `BASEMAP_HOSTS`. |
| **Tools — all off** | **search — off**: an address box is the evacuation lookup's device, and a target is an incident or a clicked point. **locate — off**: the operator sits beside dispatch, not in the field; "near me" is not the question. **measure — off**: the only distance this app states is the labelled straight-line rank; a free ruler invites readings of road distance. **draw — off**: no zone, no sketch (a sibling's device). **print — off**: the generic PNG carries no not-of-record line; the situation summary is the print product. |
| **Scale bar — off** | Every distance the app means is printed in words beside the unit (*"39.8 km straight-line"*) and on the drawn rank line; a scale bar invites measuring a route off the map. |
| **Interaction mode** | `identify` always (no tools to switch it). The Nearest card's map-point capture is an app state, not a map-controls mode: while the card is open a click on empty map sets the target; a click on a feature identifies it. |
| **Legend** | The cluster's legend button (`G`) toggles the app's key (`onToggleLegend` + `legendOpen`): unit states (Available · Assigned en route · Assigned on scene · Out of Service · Unmapped), fix-age bands (fresh · late · stale ring), lanes (your AVL · generated — demo fleet, violet outline), kind shapes (engine ● · hazmat ■ · heading ▲ where the feed carries one), target, rank lines (straight-line), incidents, water drops, stations, regions. It **filters, never fades**, each row *n of N*, and changes **no figure** — the vitals, the ranking and the fleet figure read the fleet, never the legend. |
| **Layers drawer** | One descriptor per layer, top first: selection halo · target · rank lines (straight-line) · your AVL units · demo fleet units (generated) · stale rings · water drops (7 d) · incidents · CAL FIRE stations (off) · fire mutual-aid regions (off). Each with `about` text from §3 and `services` URLs so *Layer information → Technical details* reads the service's own `?f=json` — and so shows the OID each layer declares (§4). The demo-fleet layer's `about` begins *"GENERATED — DEMO FLEET."* |
| **`topLayers`** | `["sel-halo", "target", "rank-lines"]` — the target and its straight lines stay above every unit after any reorder or basemap change. |
| **Esc** | The *Connect your AVL* window is an **app modal** (z-index ≥ 50) and is checked **first**; then `controls.escape()` (the app's unit popup registered as `closePopup` → MapLibre popups → drawer); then the app: close the top-most open tool card → release the adopted unit → clear the exception isolate → clear the state filter. **Esc never clears the target** — *Clear* on the Nearest card does — and never closes the vitals card. |
| **Drawer** | Resizable, 260–520 px (default limits). Popups stack above it; tool cards sit below popups (z 41) and above the map. |
| **Vendored** | `strata/packages/map-controls/scripts/vendor.mjs` into `app/map-controls/` at the version current at build (1.0.4 on 2026-10-21); `check-drift.mjs` must print `OK`. Never edit the vendored files. |
| **Proved** | `drive.mjs` runs `runMapControlsConformance({ tools: {}, expect: { scale: false, minLayers: 1 } })`; its counts join the browser suite's total. |

### 2.5b Symbology — data colours are identical in both themes (the stale ring excepted)

| Layer | Renderer (genuine ESRI `drawingInfo`, §5.4) | Colours |
|---|---|---|
| Units — your AVL and demo fleet (two layers, one renderer) | `uniqueValue` on `avl_state` (`available` · `enroute` · `onscene` · `oos` · `unmapped`); **visual variables**: `opacityInfo` on `avl_opacity` (fresh 1 · late 0.75 · stale 0.45), `rotationInfo` on `avl_heading` (geographic; only where the feed carries a heading) | available `#39d98a` · en route `#f5a623` · on scene `#4aa3ff` · out of service `#8a8f98` · unmapped `#8a8f98` with a dashed outline; size 10 px; outline `#0e1116` 1 px (your AVL) or **`#c4a5ff` 1.5 px (generated)** |
| Unit shape | `uniqueValue` second field `avl_shape` | engine `esriSMSCircle` · hazmat / other kinds `esriSMSSquare` · **with a heading** `esriSMSTriangle` rotated by `avl_heading` (the demo fleet has none) |
| Stale ring | `simple`, where `avl_band='stale'` | `esriSMSCircle` 18 px, no fill, outline **`#ff5252` 2 px (dark)** · **`#d7263d` 2 px (light)** — the one data colour that changes with the theme, because it must clear 3:1 against both grounds (§2.6) |
| Target | `uniqueValue` on `avl_target_kind` (`incident` · `map-point`) | `esriSMSCircle` 22 px no fill, outline `#ffffff` 3 px over `#0e1116` 5 px; map point adds a `+` label |
| Rank lines | `simple` line, label `avl_km_text` | `#c6d0da` 1.5 px dashed (dark) · `#3d4852` (light); label *"39.8 km straight-line"* along the line, halo |
| Incidents (WFIGS CA wildfire) | `uniqueValue` on `avl_contained` (`active` · `100`) | `esriSMSDiamond` `#e34a33` 9 px active; `#e34a33` alpha 110, 7 px at 100 % contained; label `IncidentName` at zoom ≥ 8 |
| Water drops (7 d) | `classBreaks` on `avl_drop_age_h` | ≤ 24 h `esriSMSCircle` `#3fa9f5` 5 px; 1–7 d `#3fa9f5` alpha 110, 4 px; no labels |
| CAL FIRE stations (off) | `uniqueValue` on `avl_fac_kind` (`station` · `air` · `other`) | `esriSMSSquare` `#9aa7b4` 5 px · air bases / helibases `esriSMSTriangle` `#9aa7b4` 6 px |
| Fire mutual-aid regions (off) | `simple` fill | fill `#5eb0ff` alpha 18, outline `#5eb0ff` 1 px; label *"Region {CalOESRegion}"* |
| Selection halo | app overlay (`sel-halo`) | `#ffffff` 3 px under the unit, `#0e1116` 1 px over it |

**When the customer's AVL is connected** the demo fleet defaults **off**, and when switched on it draws
**recessive** — 7 px, fill alpha 0.5, its violet outline kept — so the measured lane leads and the
generated one stays legible as provenance, not as the picture.

Polygon fills stay at low alpha (18 of 255). Markers are `esriSMSCircle` / `Square` / `Triangle` / `Diamond`
only — never `esriSMSPath`. State is colour **and** a word on every line; band is opacity **and** a word
**and** the ring; generated is an outline **and** a word; kind is shape. Colour is never the only channel.

### 2.6 `ThemeSpec`, and its measured contrast

**Visual character in two sentences.** A dark control-room surface — near-black ground, slate cards with
rounded corners floating over a quiet grey map — on which the only strong colours are the four NIMS states,
so the eye reads availability before anything else. Every figure carries its qualifier in a colour of its
own: violet for *generated*, amber for *local — not shared*, red for *stale or failed*, and a cool grey for
*straight-line*.

```jsonc
"theme": {
  "mode": "dark",
  "colors": {
    "primary":   "#5eb0ff",
    "secondary": "#9aa7b4",
    "success":   "#3ddc8a",
    "info":      "#c4a5ff",
    "warning":   "#f2b84b",
    "danger":    "#ff7b72",
    "light":     "#f1f4f7",
    "dark":      "#0e1116"
  },
  "fonts": { "scale": "compact" },
  "variables": { "--strata-radius-md": "12px", "--strata-radius-lg": "16px",
                 "--strata-elevation-2": "0 8px 24px rgba(0,0,0,.45)", "--strata-motion-base": "120ms" },
  "basemap": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" }
}
```

House tokens (vanilla build) per mode — **dark** (default): `--bg #0e1116 · --panel #161b22 · --panel2
#1f2630 · --border #2d3642 · --fg #e8eef5 · --muted #9aa7b4 · --accent #5eb0ff`; **light**: `--bg #e9edf1 ·
--panel #ffffff · --panel2 #f1f4f7 · --border #cfd6dd · --fg #12171d · --muted #4f5a65 · --accent #0a5cad`.
Qualifier and state **text** tokens differ per mode (below); **map marker fills do not** (the stale ring
excepted, §2.5b). Numerals are tabular (`font-variant-numeric: tabular-nums`) everywhere a figure or a clock
is shown, so a ticking fix age never shifts its line.

**Measured, not eyeballed** — WCAG 2.x relative luminance, computed 2026-10-21 on the terminal (the script
is §4.0's `contrast.py`). Every informational text clears 4.5:1 on every surface it is drawn on, in both
modes; the lowest is **4.58:1**.

| Role | Light hex | on panel | on panel2 | on bg | Dark hex | on panel | on panel2 | on bg |
|---|---|---:|---:|---:|---|---:|---:|---:|
| body text | `#12171d` | 18.01 | 16.31 | 15.31 | `#e8eef5` | 14.81 | 13.05 | 16.19 |
| muted caption | `#4f5a65` | 7.04 | 6.38 | 5.98 | `#9aa7b4` | 7.05 | 6.21 | 7.71 |
| accent / link / focus | `#0a5cad` | 6.67 | 6.04 | 5.67 | `#5eb0ff` | 7.52 | 6.62 | 8.22 |
| "GENERATED" qualifier | `#6a3d9a` | 7.64 | 6.93 | 6.50 | `#c4a5ff` | 8.38 | 7.38 | 9.16 |
| "LOCAL — NOT SHARED" | `#8a5a00` | 5.93 | 5.37 | 5.04 | `#f2b84b` | 9.67 | 8.51 | 10.57 |
| stale / refresh failed | `#b42318` | 6.57 | 5.96 | 5.59 | `#ff7b72` | 6.86 | 6.04 | 7.50 |
| live / fresh | `#1a7a3f` | 5.39 | 4.88 | **4.58** | `#3ddc8a` | 9.72 | 8.56 | 10.63 |
| Available (text) | `#1a7a3f` | 5.39 | 4.88 | **4.58** | `#39d98a` | 9.45 | 8.32 | 10.33 |
| Assigned · en route (text) | `#8a5000` | 6.51 | 5.89 | 5.53 | `#f5a623` | 8.53 | 7.52 | 9.33 |
| Assigned · on scene (text) | `#0a5cad` | 6.67 | 6.04 | 5.67 | `#4aa3ff` | 6.57 | 5.79 | 7.18 |
| Out of Service (text) | `#56606b` | 6.40 | 5.80 | 5.44 | `#a3aab3` | 7.38 | 6.50 | 8.07 |
| late fix (text) | `#8a5000` | 6.51 | 5.89 | 5.53 | `#f5c26b` | 10.55 | 9.30 | 11.54 |
| "straight-line" label | `#3d4852` | 9.34 | 8.47 | 7.94 | `#c6d0da` | 11.07 | 9.75 | 12.10 |

**Fills and chips**: primary button `#ffffff` on `#0a5cad` **6.67:1** (light) · `#0e1116` on `#5eb0ff`
**8.22:1** (dark); exception pill `#ffffff` on `#b42318` **6.57:1** (both); "generated" chip `#2c1a4d` on
`#e4d9fb` **11.47:1**; "local" chip `#3d2a00` on `#f6dfae` **10.52:1**; notice line `#17201c` on `#fff4d6`
**15.21:1** (light) · `#f3e7c8` on `#2a2414` **12.55:1** (dark); dock icons `#e8eef5` on `#1f2630`
**13.05:1** · `#12171d` on `#f1f4f7` **16.31:1**. **Non-text marks** (WCAG 1.4.11, 3:1): the stale ring
`#ff5252` on the dark ground (approximated `#2b2b2b`) **4.44:1**, `#d7263d` on the light ground
(approximated `#e4e4e4`) **3.90:1** — the grounds are approximations of the VersaTiles land fill, re-checked
by screenshot in §6.3. The hairline border carries no information. **Colour is never the only channel**
(§2.5b).

Floating cards paint a one-colour `linear-gradient(C, C)` fill, not a plain colour, so Chrome's software
compositor cannot punch a blank box through the map; `--strata-surface-blur` is **not** used (a blurred card
over a moving map costs a frame on the operations PCs it runs on).

### 2.7 Keyboard

`L` layers · `B` basemap · `G` legend · `F` home (the map controls) · `N` Nearest · `U` Units · `O` Follow ·
`S` Status (the dock) · `V` collapses / expands the vitals card (never closes it) · `T` cycles the target
through the WFIGS incidents largest-first · `K` focuses the kind/type picker · `1`–`5` adopt that ranked
line · `R` marks the adopted ranked line recommended (local) · `↑`/`↓` step table rows, `Enter` adopts /
releases · `E` focuses the exception pill · `Esc` unwinds one thing at a time (§2.5). A focused resize grip
takes `←`/`→` (and `↑`/`↓` on a card's height grip), `Shift` for a bigger step.

### 2.8 Capability sweep

Every major capability, with where this design uses it **or the reason it does not**.

| Capability | Where used, or why not |
|---|---|
| `map` + standard map controls | The full-bleed surface (§2.5); no opt-in tool. |
| `controller` | **The dock** — Nearest · Units · Follow · Status, each opening a non-modal `window`. Never layers, basemap or legend. |
| Layout: `window` | The four tool cards (non-modal, draggable, resizable) and *Connect your AVL* (modal). |
| Layout: `panel` (`dock: "float"`) | The pinned title + vitals card (`collapsible:false`, resizable 320–480). |
| Layout: `section` (`mode: fixed`) | The full-bleed map with its absolutely positioned cards, pill and dock. |
| `table` | The Units card (adopt / release, chips, *n of N*, CSV) and the Status card's fleet figure by kind/type. |
| `stacked-bar` | Fix age by state (fresh · late · stale) on the Status card — the one chart, because the split is the question. |
| `kpi` / `gauge` | **Not used as such.** A KPI tile drops the qualifier (*generated*), the band and the cadence, which are the product; the vitals card is KPI-shaped but carries all three (its fallback *is* `kpi` cards). No gauge: "% available" hides the fix age the figure exists to show. |
| `button` | The exception pill, the two exports, *Mark recommended*, *Connect…* (they emit `buttonClick`). |
| `text` | Title, the notice line, the feed lines. |
| `upload` | The **unit roster** (CSV: unit id, kind, type) joined onto the customer's AVL by id — parsed in the browser, identity columns dropped and named, **local — not shared**, no geocoding. |
| `theme-switch` | Dark (default) ↔ light; `initial: "dark"` matches `theme.mode`; the basemap pair follows. |
| `legend` (interactive) | The key behind the cluster's legend button; filters the map's classes, never a figure. |
| `feature-info` | **Not used.** The Follow card is the pinned detail (its fallback is `feature-info`); a second pinned card would duplicate it. |
| `data-actions` | **Not used.** The ranked line and the table row carry the quick actions (fly · flash · follow · mark). |
| `share` / `bookmarks` | The deep link (`?target=…&kind=…&type=…&rule=…`) via `setUrlParam`; **no share panel** — positions are internal (rule 11). No bookmarks: the target is the viewpoint. |
| `search` / `near-me` / `directions` / routing plugin / isochrones | **Not used.** No address question (a sibling's device); **no drive-time** — CAD owns timeliness, and a travel-time rank needs a named routing engine with the place it runs, which this build does not name. The straight-line rank is the honest default, labelled. |
| `measure` / `draw` | **Not used** (§2.5). |
| `analysis` / processing | **Not used as a widget.** The only geometry is a great-circle distance and a point-in-region test; both are a few lines in the domain module (tested), so no Turf is vendored. Buffer / hexbin / hotspot: **not used** — nothing is aggregated spatially, and a "units within R km" ring is the nearby-finder's silhouette, barred here. |
| `weighted-overlay` | **Not used.** No suitability question. |
| `swipe` / `views` + `mapState` / `splitter` / `grid` / `accordion` | **Not used.** One surface; the cards are summoned, not tabbed. |
| `time-slider` plugin / `date-filter` | **Not used — barred.** No track history, no replay (§1.1). Water drops show a fixed 7-day window, labelled. |
| `filter` / `query` | **Not used.** The state, band, lane and kind/type chips are the filters; a where-builder over units answers no question this app asks. |
| `chart` / `carto` / `sparkline` | **Not used.** One stacked bar; a chart rail would make the app a dashboard (§2.2). |
| `status-bar` | The lon/lat/zoom readout bottom-right (house pattern). |
| `edit` / `attachment` / `elevation` / `embed` / `video` / `image` | **Not used.** **No edit path** — there is no status control (§2.0 rule 1). No media, no terrain profile. |
| App shell: `header` / `footer` / `splash` | **Not used.** The launchpad has no header bar: the title, notice and exports live on the pinned card. No splash — the not-of-record line is persistent, never a dismissible intro. |
| Animation (`animate`, `autoPlay`) | Window open/close fade only (`--strata-motion-base`, honours `prefers-reduced-motion`); **`autoPlay` barred** (rotation is a sibling's device). |
| DataSource linking (`fromWidget`) | `vitals`, `nearest`, `units`, `follow` ← `fromWidget: "fleet"`; `status` ← `fromWidget: "vitals"`; `roster` publishes an output `fleet` reads. |
| `FileDataSource` | The roster CSV via `upload`. |
| `StreamDataSource` | **Not used as push.** The customer's AVL is **polled** at its stated cadence — "live" means polling, never a socket (§1). |
| `RestDataSource` | **Not used.** Every bound source is an ArcGIS FeatureServer. |
| `timer → refresh` | Your AVL (its cadence), demo fleet (60 s), incidents (5 min), water drops (2 min); stations and regions once per session. |
| Triggers used | `featureSelect`, `mapClick`, `recordsChange`, `categorySelect`, `rowSelect`, `buttonClick`, `timer` — and the `legend`'s `categorySelect`. |
| Triggers not used | `extentChange` (no figure follows the map — the fleet figure reads the fleet, not the view), `brush` / `rangeSelect` / `chartClick` (no brushable chart), `filterChange` (no filter panel), `search`, `hover` (popups on click), `viewChange` / `pageChange` (one page), `sketchComplete` (no sketch), `countChange` (counts come from `fleet`). |
| Actions used | `refresh`, `zoomTo`, `flash`, `filter`, `showHide`, `setUrlParam`, `message`, `export`. |
| Actions not used | `panTo` as a connection (follow-mode pans inside the Follow card on each poll), `viewInTable` (the Units card *is* the table), `showStatistics` (the vitals card is the statistic), `selectByGeometry` (no zone), `navigate` (one page), **`updateRecord` (no write path, by ruling)**. |
| Arcade `valueExpression` | **Not used.** `avl_state`, `avl_band`, `avl_opacity`, `avl_heading`, `avl_shape`, `avl_key`, `avl_km_text` are materialised by `fleet.mjs` so the map, the cards, the table, the popups and the exports read the same value. |
| Export | **Situation summary PDF** (print sheet) and **units CSV** — the two formats this solution's write ruling names. No atlas, no share-to-public, no EDXL-RM, no EIDO. |
| Theme: structured `ThemeSpec` | §2.6, measured in both modes. |
| **i18n / bilingual** | **Deliberately not used: English-only product decision.** No `lang-switch`, no second locale, no RTL, no bilingual aliases or labels; LTR throughout. The old app's optional Arabic locale is not carried forward. |
| Backend portability | Reads only — runs identically against Strata Serve or ArcGIS. No write path exists. |

### 2.9 New widgets — §10.3 blocks, each with a fallback that ships

All four are app-local (`<StrataApp registry={…}>` on the React path; plain modules in the house build),
emit only existing trigger types with their own `id`, read data through their `dataSource`, and are styled
with `--strata-*` tokens only.

**1 · `unit-fleet`** — the data spine: every lane's units, normalised, aged, banded.
- *Props:* `lanes` (`your-avl` connector store; `demo-fleet` seed + station source + label), `states`.
- *Reads:* the customer's AVL layer (through the connector config), the CAL FIRE stations layer (seed
  geometry), the roster output.
- *Publishes:* the units as an output (`recordsChange`, records as §2.3).
- *Honours:* `refresh` (a poll, a roster, a connector change).
- *Fallback:* none needed on the React path for the data itself — a `StreamDataSource` in `poll` mode per
  lane, registered by `sourceId`, plus the domain module's normaliser; the house build is this module.

**2 · `unit-vitals`** — the pinned fleet figure.
- *Props:* `headlineFollows` (`"nearest"`), `freshRule` (`"cadence"`), `staleAfterMin`, `lanes`,
  `generatedLabel`.
- *Emits:* `categorySelect` `{ field: "state", value }` when a state count is clicked; **publishes** the
  fleet figure by kind/type (`recordsChange`).
- *Honours:* `refresh`.
- *Fallback:* a `column` of `kpi` cards (FRESH *n* of *m* · Available · Assigned · Out of Service ·
  Unmapped · Online · fix age), each with the lane qualifier in its `label` and the cadence / threshold in
  `deltaLabel`, plus the feed lines as `text`. Nothing about the numbers changes.

**3 · `nearest-card`** — target · kind/type · the sentence · the ranked lines · marks.
- *Props:* `targets`, `defaultKind`, `defaultType`, `rule`, `show`, `distance`, `earthRadiusKm`, `marks`.
- *Emits:* `rowSelect` `{ layerId: "units", oids: [avl_key] }` (empty = release), `categorySelect` `{ field:
  "kind_type", value }` on a picker change, `buttonClick` (mark, clear); **publishes** the ranking
  (`recordsChange`: target, rule, ranked lines, sentence).
- *Honours:* `refresh` (new target from `featureSelect` / `mapClick`; new fleet), `export` (situation PDF).
- *Fallback:* a `text` for the target and the sentence, a `menu` for kind/type, and a `table` of the ranked
  units (`rank · unit · km straight-line · fix age · band`) with *"+N more"* as its caption; *Mark* as a
  `button`.

**4 · `follow-card`** — one adopted unit, its ticking fix age, and the follow list.
- *Props:* `list` (`store: "local"`, `label`), `panOnPoll`.
- *Emits:* `rowSelect` for a follow-list line; `buttonClick` (follow, add, remove).
- *Honours:* `refresh`.
- *Fallback:* `feature-info` bound to the fleet output's selection for the detail, and a `table` over the
  follow list.

(The **`avl-connector`** in *Connect your AVL* is a form — URL, cadence, stale threshold, field map,
codebook — whose fallback is a `text` block of instructions plus the `?` config keys the house build reads
from the local store; it publishes nothing but its config, so it needs no §10.3 block of its own beyond
§3.2's field contract.)

### 2.10 Designed states and exports — the exact copy

**Nearest card.**
- Ranked: the sentence (§2.1), then lines *"1 · E3-389 · 21.2 km (13.2 mi) · fix 0:32 · Available ·
  generated"*; hover on a distance: *"straight-line from the incident's point of origin to the unit's last
  fix — not travel time"*.
- Nearest not fresh: the two-unit sentence (§2.1).
- More than shown: *"+256 more of 261 available — ranked, not shown · [show 25]"*; at 25: *"25 of 261 —
  [show all]"*.
- No candidate: *"No available Engine Type 3 in this tracker — 0 of 425 are Available (122 Assigned · 42
  Out of Service · 0 Unmapped)."*
- A kind with no numbered type: the rule radio shows *exact* only, with *"(no numbered type)"*.
- No target: *"No target — click a wildfire incident, or any map point."*
- Map-point target: *"Target · map point −121.71752, 36.21590 · set by operator 16:31 · LOCAL — NOT
  SHARED"*.
- Target incident left the feed on a poll: *"Timber is no longer in the WFIGS current feed (last seen
  16:31). Ranking kept from its last position."*
- Marked: *"★ E3-389 recommended for COOLEY · 21.2 km straight-line · fix 0:32 old · 16:02 · LOCAL — NOT
  SHARED"*; the list counts *"Recommended (LOCAL — NOT SHARED) 3"*, newest first, capped at 200 with
  *"capped at 200 — the oldest N were dropped from this browser"*.

**Vitals card.**
- Headline: *"FRESH 208 of 261 available · Engine Type 3"*; with both lanes: *"FRESH 12 of 15 available ·
  Engine Type 3 · your AVL"* above *"FRESH 208 of 261 · generated — demo fleet"* — two lines, never summed.
- Lane label: *"GENERATED — DEMO FLEET · 931 units"*; with the demo switched off: *"Demo fleet off."*
- Thresholds: *"fresh ≤ 60 s (feed cadence) · stale > 5 min (default — set yours)"*.
- Feed lines: *"● Incidents · WFIGS · newest record 00:36 UTC · fetched 16:31 · every 5 min"* · *"● Water
  drops · CAL FIRE · newest drop 16:20 UTC · layer written 16:21 · fetched 16:31 · every 2 min · written
  per event — drop events, not positions"* · *"● Demo fleet · generated 16:31 · re-issued every 60 s"* ·
  *"○ Your AVL — not connected. No live unit position is published openly for California … [Connect…]"*.
  Stale (no successful fetch in 3 × cadence): *"◐ … last good 15:41"*. Failed: *"○ … refresh failed 16:02
  — showing data fetched 16:31; fix ages keep counting"*.

**Exception pill** — *"⚠ 96 units stale (no fix for > 5 min) · 94 out of service · 0 unmapped —
isolate"*; isolated: *"Showing 190 exception units — click to release"*; none: the pill is absent.

**Empty feeds.** *"No wildfire incidents in California in the WFIGS current feed as of 16:31 (fetched
16:31; polled every 5 min) — click any map point to rank from it."* · *"No CAL FIRE helicopter water drops
recorded in the last 7 days as of 16:31 (layer last written <t>)."*

**Your AVL — connected.** Feed line *"● Your AVL · <layer name> · newest fix 16:31:31 · fetched 16:31:40
· every 30 s (stated) · 214 units"*; units with no fix time: *"12 units have no fix time — shown as stale,
never as fresh"*; a status code the codebook does not name: *"3 units Unmapped (code 'AQ') — not ranked"*;
the roster join: *"roster: 198 of 214 units typed; 16 untyped — rankable only under 'any kind'"*.

**Situation summary (print sheet → PDF).**
- Banner, top and bottom of every page: **"NOT A DISPATCH — CAD decides · straight-line distances, not
  travel time · prepared in Unit Tracker"**, and where the demo fleet is on: **"GENERATED — DEMO FLEET:
  units are generated at real CAL FIRE stations; states and fix ages are seeded"**.
- Header: prepared at (UTC and Pacific) · the feeds with time of record, time of fetch and cadence · the
  thresholds.
- **Target and recommendation**: the target line, the sentence, the ranked lines (up to 10, then *"+N more
  of M"*) with straight-line km, fix age at the moment of printing, band, state, lane.
- **Fleet figure**: FRESH *n* of *m* available by kind and type · Assigned · Out of Service · Unmapped, per
  lane, never summed across lanes.
- **Recommended (LOCAL — NOT SHARED)**: every mark, newest first.
- **Follow list (LOCAL — NOT SHARED)**.
- **Exceptions**: stale, out of service and unmapped units (up to 50, then *"+N more — see the units CSV"*).
- **Map**: the target, the rank lines and the units, legend and attribution (`map.getCanvas().toDataURL()`
  with `preserveDrawingBuffer: true`).
- Footer: the notice text verbatim, the data attributions and the licence lines (§3.1), *"Distances are
  great-circle (haversine, R = 6,371.0088 km) from the incident's point of origin to the unit's last fix.
  No travel time, route or ETA is computed. Water drops are events, not positions."*

**Units CSV** (`unit-tracker-units-<yyyymmddThhmm>.csv`). First rows are `#`-comments: the notice, the
generated-lane line, *"LOCAL — NOT SHARED: recommended and followed flags"*, the target, the thresholds,
prepared at. Columns: `unit_id, lane (your_avl|generated_demo_fleet), kind, type, nims_state, sub_state,
source_status_code, fix_time_utc, fix_age_s, fix_band, received_time_utc, heading_deg, speed,
longitude, latitude, station (generated only), straight_line_km_to_target, rank, recommended_local,
followed_local`. Every unit of every lane — no cap; water drops and incidents are not rows.

## 3. Data sources

Every layer the app binds, with the trap that governs it (numbered in §4). All are **keyless**, all answer a
browser request with `Access-Control-Allow-Origin: *`, all were probed on 2026-10-21. Everything is
reprojected to EPSG:4326 on the way in (`outSR=4326`): the bound layers arrive natively in **three other
spatial references** (T2). **The OID is read from each layer's own metadata at boot — never assumed** (T1).

### 3.1 The bound layers

| Role | Authority | URL | Fields used | Vintage / time field | Poll | Empty state | Trap |
|---|---|---|---|---|---|---|---|
| **Your AVL** — the headline lane | **the customer** — their agency AVL, Esri location sharing's last-known-locations layer, a Velocity / GeoEvent output, or a telematics vendor's layer | the customer's FeatureServer layer URL, entered in *Connect your AVL* (§3.2); **none in the demo** | per the connector's field map (§3.2) | the mapped **fix-time** field per unit | the feed's stated cadence (default 30 s) | **demo: empty with its citation** (§2.0 rule 4); connected and empty: *"Your AVL answered with 0 units at 16:31"* | T1 T11 T12 |
| **Demo fleet — seed geometry** (generated units sit here) | CAL FIRE — "CAL FIRE Facilities for Wildland Fire Protection — Public View" | `https://services1.arcgis.com/jUJYIo9tSA7EHvfZ/arcgis/rest/services/CAL_FIRE_Facilities_for_Wildland_Fire_Protection_-_Public_View/FeatureServer/0` — where `TYPE LIKE 'FS%' AND FACILITY_STATUS='Active'` | `OBJECTID`, `GlobalID`, `NAME`, `CAD_NAME`, `TYPE`, `UNIT`, `OWNER`, `COUNTY` | `dataLastEditDate` 2026-08-05 (static between edits) | once per session | 931 rows today; 0 would print *"No active stations returned — demo fleet not generated"* | T1 T2 T3 |
| **Kind / type mix of the demo fleet** — a published aggregate | Cal OES — "Cal OES Fire Resource AVL" (a 2022 engine **roster**, not AVL) | `https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/Fire_Rescue_Unit_Location/FeatureServer/0` — read **once at build** for `group by Type` | `ObjectId`, `Type` | data 2022-04-08 | **never at runtime** — the 117 / 117 / 24 mix is a constant in `fleet.mjs`, re-asserted by the live suite | — | T1 T9 |
| **Incidents** — the targets | NIFC — WFIGS Incident Locations Current | `https://services3.arcgis.com/T4QMspbfLg3qTGWY/arcgis/rest/services/WFIGS_Incident_Locations_Current/FeatureServer/0` — where `POOState='US-CA' AND IncidentTypeCategory='WF'` | `OBJECTID`, `IrwinID`, `IncidentName`, `POOCounty`, `IncidentSize`, `PercentContained`, `FireDiscoveryDateTime`, `ModifiedOnDateTime_dt` | time of record = `ModifiedOnDateTime_dt` (epoch ms UTC); the layer's edit stamp moves without CA rows changing | 5 min | `features: []` → *"No wildfire incidents in California in the WFIGS current feed as of …"* | T1 T2 T6 T7 T17 |
| **Air activity** — events, not positions | CAL FIRE — "Helicopter Water Drops (CAL FIRE AIRCRAFT ONLY)" | `https://services1.arcgis.com/jUJYIo9tSA7EHvfZ/arcgis/rest/services/Helicopter_Water_Drops_%28CAL_FIRE_AIRCRAFT_ONLY%29/FeatureServer/0` — where `dropStartTime IS NOT NULL AND dropStartTime >= TIMESTAMP '<now − 7 d>'` | `OBJECTID`, `unitId`, `dropStartTime`, `incidentName`, `dropDurationSeconds` | time of record = newest `dropStartTime`; layer write = `editingInfo.lastEditDate` — **written per event, ~64 s after the drop** (an unchanged layer means no flying) | 2 min | `features: []` → *"No CAL FIRE helicopter water drops recorded in the last 7 days as of …"* | T1 T2 T4 T5 T18 |
| **Context — Cal OES fire mutual-aid regions** (off) | Cal OES — "CalOES Fire Mutual Aid Regions" (public view) | `https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/CalOES_Fire_Mutual_Aid_Regions_view/FeatureServer/0` | `OBJECTID`, `CalOESRegion` **only** | `dataLastEditDate` 2026-10-01 | once | — | T1 T14 |

**Attribution line** (map credits, summary footer): *CAL FIRE (facilities; helicopter water drops) · NIFC /
WFIGS · Cal OES (fire mutual-aid regions; roster aggregate) · your AVL provider when connected · basemap ©
its provider (from the catalog's own credit). Demo fleet: generated by this app.*

**Licences, as the items state them.** CAL FIRE facilities: *"The State of California and the Department of
Forestry and Fire Protection make no representations or warranties regarding the accuracy of data or
maps"* — repeated in the summary footer; the water-drops item carries no licence text (credited to CAL
FIRE). WFIGS: *"The National Interagency Fire Center shall not be held liable for improper or incorrect use
of the data"*. Cal OES regions and roster: public, no licence text.

### 3.2 The customer's AVL — the connector contract (the headline lane)

The connector reads **one FeatureServer point layer** the customer names, at the cadence the customer
states. It is configured in the running app (*Connect your AVL…*), stored in this browser (**LOCAL — NOT
SHARED**), never in the deep link, never in an export. A layer that needs a token gets one minted outside
this app — short-lived and referer-bound (`@strata/auth-arcgis`) — passed for the session only; no password
is ever entered, stored or printed, and no sign-in flow lives in this app.

| Setting | Meaning | Default | Esri location sharing (§4.6) |
|---|---|---|---|
| `url` | the layer, e.g. `…/FeatureServer/0` | — | the last-known-locations layer |
| `cadenceSeconds` | how often the feed is stated to report — the *fresh* line | 30 | the org's tracking interval |
| `staleAfterMinutes` | the *stale* line — the customer's own threshold | 5 | — |
| `fields.unitId` | the unit's id as dispatch knows it | — | `full_name` / `created_user` identify a **person** — map a vehicle or call-sign field if one exists; a person field shows a warning *"this layer tracks people; units are labelled by a person field"* |
| `fields.fixTime` | **when the device recorded the fix** | — | `location_timestamp` |
| `fields.receivedTime` | when the server received it (shown, never used for age) | none | `created_date` |
| `fields.heading`, `fields.speed` + `speedUnits` | optional; speed is converted for display only | none; `speedUnits` `"m/s"` | `course` (0–360°), `speed` — **metres per second** (T12) |
| `fields.status` + `codebook` | the source's status code and its mapping to Available / Assigned (en route, on scene) / Out of Service (Rest, Pers, Mech) | none → every unit **Unmapped, not ranked**, with *"no status field — this feed cannot say which units are available"* | **not in the schema** — status needs a CAD-fed field (Velocity output) or none |
| `fields.kind`, `fields.type` | NIMS kind and type | none → join the **roster** upload by unit id | **not in the schema** — use the roster |
| roster (`upload`) | CSV `unit_id, kind, type` (optional `level`) | none | the agency's own unit list |

Location-sharing layers are **org-internal** (track views), so a customer's will normally need its token
(T12). Its documentation describes the layer's spatial reference in two contradictory ways; the connector
reads `extent.spatialReference` from the layer and always queries with `outSR=4326`.

The OID is read from the layer (`objectIdField`, else the OID-typed field) and used only to key popups;
`avl_key` is the unit id. Every poll pages with `exceededTransferLimit`, `outSR=4326`; a failure keeps the
last good units. **A unit with no fix time is stale, never fresh** (T11).

### 3.3 Considered and not bound — each with its reason (each is a "no feed here" or "gated" line on screen)

| Feed / lane | Why not | Shown in the app as |
|---|---|---|
| CAL FIRE `CAL_FIRE_Aircraft_Tracking_public_view` | **Token-gated** — HTTP 200 + `{"error":{"code":499}}`, and no longer listed in the org's anonymous directory (T8); July held 3 rows months stale | Your AVL citation: *"CAL FIRE's aircraft tracking view is token-gated."* |
| Cal OES `Fire_and_Rescue_Fleet_Layer_08152024` /4 | **Frozen** — one vendor dump, newest fix 2024-08-16; `Status` is a vendor code `0`/`2`/`3`, not a state; lat/lon are strings; a (0, 0) row (T10) | Your AVL citation: *"Cal OES fleet layers are frozen (August 2024 …)"* |
| Cal OES `Fire_Rescue_Unit_Location` ("Fire Resource AVL") | **A 2022 roster, not AVL** — no time field, no fix (T9); used only for its published Type aggregate | Your AVL citation: *"… and April 2022)"*; the Status card's seed line |
| Cal OES `FireStations` | **Token-gated** (T8) | not shown (CAL FIRE facilities used) |
| Cal OES `CAL_FIRE_Facilities_2019` | Superseded 2020 copy — fewer rows, no `FACILITY_STATUS` | not shown |
| Keyless ADS-B (adsb.lol · OpenSky anonymous · airplanes.live) | **No CORS** for a browser (adsb.lol: no `Access-Control-Allow-Origin`, `OPTIONS 405`; OpenSky: allows only its own origin), adsb.lol v2 self-declared **deprecated**, airplanes.live **403 "contact us"**, rate-limited; and transponder aircraft are **not a fleet** — firefighting aircraft may be filtered (T13) | not shown; named in the README's honest limits |
| A drive-time / closest-facility rank | Needs a named routing engine and the place it runs; CAD decides timeliness (§1) | the notice: *"straight-line, not travel time"* |
| Cal OES `Fire & Rescue Contact Information` | Contact polygons (regions, LA County areas, Tahoe districts), not stations | not shown |
| **Any published, keyless, live California emergency-vehicle feed** | **Absent.** A search of ArcGIS Online (489 hits → 154 public California feature services → 35 with an AVL term, all 35 probed, §4.5) found none: the "AVL"-named layers are the frozen pair above, a signal-count layer, transit speed lines, chargers and a host that does not resolve (T15) | the Your AVL citation |
| Cal OES `WFTIIC_Initial_Attack_Incident_Locations` | Live (a new row about every minute) and keyless — but **mostly unconfirmed reports**: 1,119 of 1,357 rows in 7 days are PulsePoint, CHP-CAD or satellite detections with no IRWIN id; only 55 of its 238 IRWIN rows match WFIGS California; OID `objectid` (T16). A target the app would have to call "a report, not a fire" — WFIGS is the target of record here | not shown; named in the README as the next target candidate |
| San Diego MTS `MTS_AVL` ("MTS Live AVL") | **Live and keyless — transit buses and trolleys, not emergency units.** Out of scope as a lane; used **only** by `drive.mjs` as a test-only connector config (§6.3), never shipped | not shown |
| LA Metro "Bus Last Known Locations" (public) · `LastKnownTest_VIEW` · Civil Air Patrol aircraft status | Frozen at 2024-04-15 · 0 rows at both reads · a status roster with no fix time (T15) | not shown |

## 4. Verify each URL first (terminal)

Every response below is **literal terminal output**, run on **2026-10-21** from a Windows workstation
(Git-Bash, Python 3.12 `urllib` run with `-I`): the layer probes **15:58Z–16:25Z**, the reference reading
**16:31Z**, the mutual-aid regions **11:10Z**. Every request carries `Origin: http://localhost:8041`, a
Chrome User-Agent and a `Referer`, so each printed `ACAO` is what a browser on the house server would get;
CORS is read on a `GET` **and** on an `OPTIONS` preflight. The OID is printed three ways for every layer —
`objectIdField`, the `esriFieldTypeOID` field(s), and `objectIdFieldName` from `returnIdsOnly` — and never
assumed. Lines are trimmed only where marked `…` (field lists over 170 characters in the §4.5 sweep).
Named-staff e-mail addresses are redacted. **Re-run before building; the numbers will have moved** —
incidents change by the hour, drops land by the minute, and the reference reading's fix ages depend on the
clock. Traps are numbered **T1–T18** (§4.9); the `EM-…` ids in the findings are the shared probe log's
own trap ids, kept so a reader can cross-check them.

### 4.0 The scripts (save beside each other; run with `python -I`)

**`avl_reference.py`** — the demo-fleet seed rule of §2.1 and the reference reading of §4.8. `fleet.mjs`
implements the same rule; the live suite must reproduce its ids, kinds, states and distances exactly.

```python
"""avl_reference.py — the demo-fleet seed rule and the reference recommendation, computed from live data.

python -I avl_reference.py            # prints the literal blocks used in the recipe's §4.6
The seed rule here is the one the app's domain module implements (fleet.mjs seedUnit()); the live
suite re-runs it and must reproduce the same ids, kinds, types and states for the same station rows.
"""
import hashlib, json, math, sys, time, urllib.error, urllib.parse, urllib.request
from datetime import datetime, timezone

UA = "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/130.0 Safari/537.36"
HDR = {"User-Agent": UA, "Accept": "application/json", "Origin": "http://localhost:8041", "Referer": "http://localhost:8041/"}
STATIONS = "https://services1.arcgis.com/jUJYIo9tSA7EHvfZ/arcgis/rest/services/CAL_FIRE_Facilities_for_Wildland_Fire_Protection_-_Public_View/FeatureServer/0"
WFIGS = "https://services3.arcgis.com/T4QMspbfLg3qTGWY/arcgis/rest/services/WFIGS_Incident_Locations_Current/FeatureServer/0"

def now(): return datetime.now(timezone.utc).strftime("%Y-%m-%dT%H:%M:%SZ")
def get(url, **q):
    q.setdefault("f", "json")
    req = urllib.request.Request(url + "?" + urllib.parse.urlencode(q), headers=HDR)
    for attempt in range(3):                       # a timeout is retried twice, 10 s apart, then raised
        try:
            with urllib.request.urlopen(req, timeout=60) as r:
                body = json.loads(r.read().decode("utf-8"))
            break
        except urllib.error.URLError:
            if attempt == 2: raise
            time.sleep(10)
    if isinstance(body, dict) and "error" in body: raise RuntimeError(json.dumps(body["error"]))
    return body

# ---- the seed rule (generated — demo fleet) -------------------------------------------------------
# One unit per ACTIVE fire station (TYPE LIKE 'FS%' AND FACILITY_STATUS='Active'), placed AT the station.
# Kind/type mix = the published Cal OES Fire Resource roster aggregate (Type 1: 117 · Type 3: 117 · Hazmat: 24 of 258).
# Status mix and fix ages are this demo's own, printed, labelled generated. Units never move; no heading, speed 0.
SEED = "avl-demo-v1"
def h32(gid, salt):
    return int(hashlib.sha1(f"{SEED}:{salt}:{gid}".encode()).hexdigest()[:8], 16)

def seed_unit(st):
    gid = st["GlobalID"]
    r = h32(gid, "kind") % 258
    if r < 117:   kind, typ, pre = "Engine", "1", "E1"
    elif r < 234: kind, typ, pre = "Engine", "3", "E3"
    else:         kind, typ, pre = "Hazmat unit", None, "HM"
    s = h32(gid, "status") % 100
    if   s < 62: nims, sub = "Available", None
    elif s < 80: nims, sub = "Assigned", "en route"
    elif s < 88: nims, sub = "Assigned", "on scene"
    elif s < 93: nims, sub = "Out of Service", "O/S Mech"
    elif s < 96: nims, sub = "Out of Service", "O/S Rest"
    else:        nims, sub = "Out of Service", "O/S Pers"
    rep = h32(gid, "report") % 100
    if rep < 12:   every_s = None                           # silent: stopped reporting; its last fix only ages
    elif rep < 22: every_s = 180                            # slow: reports every 3 min (a mixed fleet)
    else:          every_s = 60                             # reports every 60 s
    phase_s = h32(gid, "phase") % (every_s or 3300)         # silent: last fix 6..61 min before the demo started
    return {"unit_id": f"{pre}-{st['OBJECTID']}", "kind": kind, "type": typ, "nims": nims, "sub": sub,
            "every_s": every_s, "phase_s": phase_s, "station": st["NAME"], "cad": st.get("CAD_NAME"),
            "lon": st["lon"], "lat": st["lat"], "generated": True}

CADENCE_S = 60       # the demo feed's stated cadence: fresh = a fix no older than 60 s
STALE_AFTER_S = 300  # default stale threshold (customer-set on a real feed)

def fix_age_s(u, t0, t):
    if u["every_s"] is None: return (t - t0) + 360 + u["phase_s"]   # silent
    return (int(t) + u["phase_s"]) % u["every_s"]                   # reports at its own phase every every_s

def band(age):
    return "fresh" if age <= CADENCE_S else ("late" if age <= STALE_AFTER_S else "stale")

def hav_km(a, b):
    R = 6371.0088; r = math.radians
    dla, dlo = r(b[1] - a[1]), r(b[0] - a[0])
    x = math.sin(dla/2)**2 + math.cos(r(a[1]))*math.cos(r(b[1]))*math.sin(dlo/2)**2
    return 2*R*math.asin(math.sqrt(x))

def clock(s):
    s = int(round(s)); h, m, sec = s//3600, (s % 3600)//60, s % 60
    return f"{h}:{m:02d}:{sec:02d}" if h else f"{m}:{sec:02d}"

def stations():
    out, off = [], 0
    while True:
        d = get(STATIONS + "/query", where="TYPE LIKE 'FS%' AND FACILITY_STATUS='Active'",
                outFields="OBJECTID,GlobalID,NAME,CAD_NAME,TYPE,UNIT,OWNER,COUNTY", outSR=4326,
                orderByFields="OBJECTID", resultOffset=off, resultRecordCount=2000)
        for f in d["features"]:
            a = dict(f["attributes"]); a["lon"], a["lat"] = f["geometry"]["x"], f["geometry"]["y"]; out.append(a)
        if not d.get("exceededTransferLimit"): break
        off += len(d["features"])
    return out

def main():
    sys.stdout.reconfigure(encoding="utf-8")
    print(f"### R1 · demo fleet seeded from CAL FIRE active fire stations  {now()}")
    sts = stations()
    gids = [s["GlobalID"] for s in sts]
    print(f"stations (TYPE LIKE 'FS%' AND FACILITY_STATUS='Active'): {len(sts)} | GlobalID populated: {sum(1 for g in gids if g)} | distinct: {len(set(gids))}")
    t0 = time.time()
    fleet = [seed_unit(s) for s in sts if s["GlobalID"]]
    from collections import Counter
    print("kind/type:", sorted(Counter((u['kind'], u['type']) for u in fleet).items(), key=lambda kv: -kv[1]))
    print("NIMS state:", sorted(Counter(u['nims'] for u in fleet).items(), key=lambda kv: -kv[1]))
    print("sub-state:", sorted(Counter((u['nims'], u['sub']) for u in fleet).items(), key=lambda kv: -kv[1]))
    print("reporting:", sorted(Counter('silent' if u['every_s'] is None else f"every {u['every_s']} s" for u in fleet).items()))
    print("first 3 units:", json.dumps([{k: u[k] for k in ('unit_id','kind','type','nims','sub','every_s','phase_s','station','cad')} for u in fleet[:3]]))
    t = int(t0)
    ages = {u['unit_id']: fix_age_s(u, t0, t) for u in fleet}
    print(f"\n### R2 · the fleet figure at reference time T = {datetime.fromtimestamp(t, timezone.utc).strftime('%Y-%m-%dT%H:%M:%SZ')} (cadence {CADENCE_S} s, stale after {STALE_AFTER_S} s)")
    avail = [u for u in fleet if u['nims'] == 'Available']
    fresh = [u for u in avail if band(ages[u['unit_id']]) == 'fresh']
    print(f"FRESH {len(fresh)} of {len(avail)} available (all kinds)")
    for key in [("Engine", "1"), ("Engine", "3"), ("Hazmat unit", None)]:
        a = [u for u in avail if (u['kind'], u['type']) == key]; fr = [u for u in a if band(ages[u['unit_id']]) == 'fresh']
        lab = f"{key[0]}{' Type '+key[1] if key[1] else ' (no numbered type)'}"
        print(f"  {lab}: FRESH {len(fr)} of {len(a)} available · assigned {sum(1 for u in fleet if (u['kind'],u['type'])==key and u['nims']=='Assigned')} · out of service {sum(1 for u in fleet if (u['kind'],u['type'])==key and u['nims']=='Out of Service')}")
    bands = Counter(band(ages[u['unit_id']]) for u in fleet)
    print("fix-age bands, all units:", dict(bands))
    oos = sum(1 for u in fleet if u['nims'] == 'Out of Service'); stale_live = sum(1 for u in fleet if u['nims'] != 'Out of Service' and band(ages[u['unit_id']]) == 'stale')
    print(f"exception banner: {stale_live} units stale (not out of service) · {oos} out of service")
    srt = sorted(ages.values())
    print(f"fix age: average {clock(sum(srt)/len(srt))} · median {clock(srt[len(srt)//2])} · oldest {clock(srt[-1])}")

    print(f"\n### R3 · target incidents (WFIGS current, POOState='US-CA' AND IncidentTypeCategory='WF')  {now()}")
    d = get(WFIGS + "/query", where="POOState='US-CA' AND IncidentTypeCategory='WF'",
            outFields="OBJECTID,IrwinID,IncidentName,POOCounty,IncidentSize,PercentContained,FireDiscoveryDateTime,ModifiedOnDateTime_dt",
            outSR=4326, orderByFields="IncidentSize DESC", resultRecordCount=2000)
    incs = d["features"]
    print(f"WF incidents in CA: {len(incs)} | objectIdFieldName: {d.get('objectIdFieldName')}")
    def iso(ms): return datetime.fromtimestamp(ms/1000, timezone.utc).strftime('%Y-%m-%dT%H:%M:%SZ') if ms else None
    for f in incs[:5]:
        a = f["attributes"]
        print(f"  OBJECTID {a['OBJECTID']} · {a['IncidentName']} · {a['POOCounty']} · {a['IncidentSize']} ac · {a['PercentContained']} % · discovered {iso(a['FireDiscoveryDateTime'])} · modified {iso(a['ModifiedOnDateTime_dt'])} · ({f['geometry']['x']:.5f}, {f['geometry']['y']:.5f})")
    if not incs:
        print("EMPTY — no WF incidents in California (the designed empty state)"); return
    open_ = [f for f in incs if (f["attributes"]["PercentContained"] is None or f["attributes"]["PercentContained"] < 100)]
    print(f"not yet 100 % contained: {len(open_)} of {len(incs)} (PercentContained NULL: {sum(1 for f in incs if f['attributes']['PercentContained'] is None)})")
    refs = [open_[0]] + [f for f in incs if f["attributes"]["IncidentName"] == "COOLEY"][:1]
    for ref in refs:
        rank_for(ref, fleet, ages, t)

def rank_for(ref, fleet, ages, t):
    from collections import Counter
    ra = ref["attributes"]; tgt = (ref["geometry"]["x"], ref["geometry"]["y"])
    for key, lab in [(("Engine", "3"), "Engine Type 3"), (("Engine", "1"), "Engine Type 1"), (("Hazmat unit", None), "Hazmat unit (no numbered type)")]:
        print(f"\n### R4 · nearest AVAILABLE {lab} to {ra['IncidentName']} (OBJECTID {ra['OBJECTID']}, IrwinID {ra['IrwinID']}) — straight-line, haversine R=6371.0088 km  T={datetime.fromtimestamp(t, timezone.utc).strftime('%Y-%m-%dT%H:%M:%SZ')}")
        cands = [u for u in fleet if u['nims'] == 'Available' and (u['kind'], u['type']) == key]
        ranked = sorted(((hav_km(tgt, (u['lon'], u['lat'])), u) for u in cands), key=lambda x: (x[0], x[1]['unit_id']))
        for i, (km, u) in enumerate(ranked[:5], 1):
            ag = ages[u['unit_id']]
            print(f"  {i}. {u['unit_id']} · {u['station']} ({u['cad']}) · {km:.1f} km · fix {clock(ag)} old · {band(ag).upper()}")
        more = len(ranked) - 5
        print(f"  +{more} more of {len(ranked)} available — ranked, not shown" if more > 0 else f"  all {len(ranked)} shown")
        top5 = ranked[:5]; nb = Counter(band(ages[u['unit_id']]) for _, u in top5)
        first_fresh = next(((km, u) for km, u in ranked if band(ages[u['unit_id']]) == 'fresh'), None)
        if ranked:
            km, u = ranked[0]; ag = ages[u['unit_id']]
            if band(ag) == 'fresh':
                s = f"Nearest available {lab}: {u['unit_id']} — {km:.1f} km straight-line (not travel time) — fix {clock(ag)} old."
            else:
                s = (f"Nearest available {lab} by last fix: {u['unit_id']} — {km:.1f} km straight-line (not travel time) — fix {clock(ag)} old ({band(ag).upper()} — it may have moved)."
                     + (f" Nearest with a fresh fix: {first_fresh[1]['unit_id']} — {first_fresh[0]:.1f} km." if first_fresh else " No available unit of this type has a fresh fix."))
            s += (f" {nb['fresh']} of the {len(top5)} ranked have a fix inside the 60 s cadence; {nb['late']} late, {nb['stale']} stale"
                  " — ranked with their age, never hidden. Generated — demo fleet.")
            print("SENTENCE:", s)
        else:
            print(f"SENTENCE: No available {lab} in this tracker. Generated — demo fleet.")
        if key != ("Engine", "3") and ra["IncidentName"] == "COOLEY": break

if __name__ == "__main__":
    main()
```

**`contrast.py`** — the WCAG 2.x contrast table of §2.6.

```python
import sys
sys.stdout.reconfigure(encoding="utf-8")
def lum(h):
    h=h.lstrip('#'); c=[int(h[i:i+2],16)/255 for i in (0,2,4)]
    c=[x/12.92 if x<=0.03928 else ((x+0.055)/1.055)**2.4 for x in c]
    return 0.2126*c[0]+0.7152*c[1]+0.0722*c[2]
def cr(a,b):
    la,lb=lum(a),lum(b); hi,lo=max(la,lb),min(la,lb); return (hi+0.05)/(lo+0.05)
SURF={"light":{"panel":"#ffffff","panel2":"#f1f4f7","bg":"#e9edf1"},
      "dark":{"panel":"#161b22","panel2":"#1f2630","bg":"#0e1116"}}
ROLES=[("body text","#12171d","#e8eef5"),("muted caption","#4f5a65","#9aa7b4"),("accent / link / focus","#0a5cad","#5eb0ff"),
 ("GENERATED qualifier","#6a3d9a","#c4a5ff"),("LOCAL — NOT SHARED","#8a5a00","#f2b84b"),("stale / refresh failed","#b42318","#ff7b72"),
 ("live / fresh","#1a7a3f","#3ddc8a"),("Available (text)","#1a7a3f","#39d98a"),("Assigned · en route (text)","#8a5000","#f5a623"),
 ("Assigned · on scene (text)","#0a5cad","#4aa3ff"),("Out of Service (text)","#56606b","#a3aab3"),("late fix (text)","#8a5000","#f5c26b"),
 ("straight-line label","#3d4852","#c6d0da")]
print("role | light hex | on panel | on panel2 | on bg | dark hex | on panel | on panel2 | on bg")
mins=[]
for name,l,d in ROLES:
    rl=[cr(l,SURF['light'][k]) for k in ('panel','panel2','bg')]; rd=[cr(d,SURF['dark'][k]) for k in ('panel','panel2','bg')]
    mins+= [(min(rl),name,'light'),(min(rd),name,'dark')]
    print(f"{name} | {l} | {rl[0]:.2f} | {rl[1]:.2f} | {rl[2]:.2f} | {d} | {rd[0]:.2f} | {rd[1]:.2f} | {rd[2]:.2f}")
print("lowest:", "%.2f %s (%s)" % min(mins))
print("--- fills and chips (text on fill)")
for name,fg,bg in [("primary button light","#ffffff","#0a5cad"),("primary button dark","#0e1116","#5eb0ff"),
  ("exception banner (both)","#ffffff","#b42318"),("GENERATED chip (both)","#2c1a4d","#e4d9fb"),("LOCAL chip (both)","#3d2a00","#f6dfae"),
  ("notice bar light","#17201c","#fff4d6"),("notice bar dark","#f3e7c8","#2a2414"),("FRESH n of m figure light","#12171d","#ffffff"),
  ("stale ring vs dark basemap vt-gray-dark land (approx #2b2b2b)","#ff5252","#2b2b2b"),("stale ring vs light basemap vt-gray land (approx #e4e4e4)","#d7263d","#e4e4e4"),
  ("dock icon dark","#e8eef5","#1f2630"),("dock icon light","#12171d","#f1f4f7")]:
    print(f"{name}: {fg} on {bg} = {cr(fg,bg):.2f}:1")
```

The layer probes (§4.1–§4.6) follow `strata/docs/how-to/find-and-verify-data.md` §2 — identity and the
three OID readings, count vs ids, a page request above `maxRecordCount`, field population, value shape,
extent at `outSR=4326`, CORS on GET and preflight, the item licence — plus the emergency probes: the time
field and its encoding, the newest value's age, liveness at two reads ten or more minutes apart, the empty
state, and gate re-tests minutes apart. Each fenced block's first line names the probe and its UTC time.

### 4.1 The station seed — CAL FIRE Facilities for Wildland Fire Protection

#### AVL-1 · CAL FIRE Facilities for Wildland Fire Protection — Public View `/0` — `verified-live`

URL: `https://services1.arcgis.com/jUJYIo9tSA7EHvfZ/arcgis/rest/services/CAL_FIRE_Facilities_for_Wildland_Fire_Protection_-_Public_View/FeatureServer/0`
```
### P1 · CAL FIRE Facilities for Wildland Fire Protection — Public View /0  2026-10-21T15:58:44Z
   P1: name 'Facilities' | type 'Feature Layer' | objectIdField 'OBJECTID' | OID-typed ['OBJECTID'] | esriGeometryPoint | maxRecordCount 2000 | capabilities Query,Extract | sr {"wkid": 3310, "latestWkid": 3310}
   editingInfo lastEditDate 2026-10-19T19:33:09Z | dataLastEditDate 2026-08-05T22:52:49Z | schemaLastEditDate 2026-08-20T18:11:10Z | serviceItemId '9e99328b43bc4e448ad5758790d17d4b'
   copyrightText 'California Department of Forestry and Fire Protection, Contract Counties.'
   fields (19): OBJECTID:OID, FACILITY_STATUS:String, NAME:String, CAD_NAME:String, AKA:String, TYPE:String, UNIT:String, CDF_UNIT:String, COUNTY:String, OWNER:String, FUNDING:String, STAFFING:String, ADDRESS:String, CITY:String, ZIP:String, PHONE_NUM:String, LAT:Double, LON:Double, GlobalID:GlobalID
   alias FACILITY_STATUS -> 'Facility Status'
   alias NAME -> 'Facility Name'
   alias CAD_NAME -> 'CAD Name'
   alias TYPE -> 'Facility Type'
   alias UNIT -> 'Unit (Firescope three letter identifier)'
   alias CDF_UNIT -> 'CALFIRE Unit'
   alias COUNTY -> 'County'
   alias OWNER -> 'Owner'
   alias FUNDING -> 'Funding'
   alias STAFFING -> 'Staffing'
   alias ADDRESS -> 'Address'
   alias CITY -> 'City'
   alias PHONE_NUM -> 'Phone (xxx-xxx-xxxx)'
   alias LAT -> 'Latitude'
   alias LON -> 'Longitude'
   fields with a domain: ['FACILITY_STATUS', 'TYPE', 'CDF_UNIT', 'COUNTY', 'OWNER', 'FUNDING', 'STAFFING']
   domain FACILITY_STATUS ('FacilityStatus'): Active=Active; Decommissioned=Decommissioned; Temporarily Decommissioned=Temporarily Decommissioned
   domain TYPE ('Type_1'): ADM=Sacramento Administration; RHQ=Region Headquarters; SFM=State Fire Marshal Office; OC=Operations Center; AAB=Air Attack Base; HB=Helitack Base; NUR=Nursery; CC=Conservation Camp; YCC=Youth Conservation Camp; LO=Lookout; COM=Communications Site; COM/LO=Combined Communications Site and Lookout; ECC=Emergency Command Center; ICC=Interagency Emergency Command Center; EQF=Equipment Facility; VC=State Forest Visitor Center; DSA=Demonstration Site Area; TC=Training Center; FSB=Fire Station - Schedule B; FSA=Fire Station - Schedule A; FSAB=Fire Station - Schedule A/B; FSL=Fire Station - Local; FSCC=Fire Station - Contract County (Greybook); FSO=Fire Station - Other; CNA=Fire Center - CMD; FCCCC=Fire Center - CCC; FCFFC=Fire Center - Firefighter Crews; HQ=Unit/CC Headquarters; FxCS=Fuels Crews - Statewide; FxCC=Fuels Crews - Contract County
   domain CDF_UNIT ('CALFIRE Unit Code'): AEU=AEU; BDU=BDU; BEU=BEU; BTU=BTU; CZU=CZU; FKU=FKU; HUU=HUU; KRN=KRN; LAC=LAC; LMU=LMU; LNU=LNU; MEU=MEU; MMU=MMU; MRN=MRN; MVU=MVU; NEU=NEU; ORC=ORC; RRU=RRU; SBC=SBC; SCU=SCU; SHU=SHU; SKU=SKU; SLU=SLU; TCU=TCU; TGU=TGU; TUU=TUU; VNC=VNC
   domain COUNTY ('County'): Alameda=Alameda; Alpine=Alpine; Amador=Amador; Butte=Butte; Calaveras=Calaveras; Colusa=Colusa; Contra Costa=Contra Costa; Del Norte=Del Norte; El Dorado=El Dorado; Fresno=Fresno; Glenn=Glenn; Humboldt=Humboldt; Imperial=Imperial; Inyo=Inyo; Kern=Kern; Kings=Kings; Lake=Lake; Lassen=Lassen; Los Angeles=Los Angeles; Madera=Madera; Marin=Marin; Mariposa=Mariposa; Mendocino=Mendocino; Merced=Merced; Modoc=Modoc; Mono=Mono; Monterey=Monterey; Napa=Napa; Nevada=Nevada; Orange=Orange; Placer=Placer; Plumas=Plumas; Riverside=Riverside; Sacramento=Sacramento; San Benito=San Benito; San Bernardino=San Bernardino; San Diego=San Diego; San Francisco=San Francisco; San Joaquin=San Joaquin; San Luis Obispo=San Luis Obispo; San Mateo=San Mateo; Santa Barbara=Santa Barbara; Santa Clara=Santa Clara; Santa Cruz=Santa Cruz; Shasta=Shasta; Sierra=Sierra; Siskiyou=Siskiyou; Solano=Solano; Sonoma=Sonoma; Stanislaus=Stanislaus; Sutter=Sutter; Tehama=Tehama; Trinity=Trinity; Tulare=Tulare; Tuolumne=Tuolumne; Ventura=Ventura; Yolo=Yolo; Yuba=Yuba
   domain OWNER ('Owner_1'): STATE=State Owned; COUNTY=County Owned; CITY=City Owned; FEDERAL=Federal Agency Owned; TRIBAL=Tribal Owned; FIRE DISTRICT=Fire District Owned; DISTRICT OTHER=Other District Owned; PRIVATE=Privately Owned
   domain FUNDING ('Funding'): B=Schedule B; A=Schedule A; L=Local; C=Combined Schedule A/B; G=Greybook (may include county funded resources); F=Federal
   domain STAFFING ('Staffing_1'): P=Paid; V=Volunteer; C=Combined Paid/Volunteer; N=Not Staffed
   subtypes/types: 28 typeIdField 'TYPE'
   count where '1=1': 1617 | returnIdsOnly len 1617 objectIdFieldName 'OBJECTID'
   page (resultRecordCount=5000, no geom): 1617 exceededTransferLimit None
   populated: NAME 1617/1617 · CAD_NAME 1284/1617 · TYPE 1617/1617 · UNIT 1617/1617 · OWNER 1512/1617 · STAFFING 1318/1617 · COUNTY 1612/1617 · FACILITY_STATUS 1617/1617 · GlobalID 1617/1617
   distinct GlobalID count (returnDistinctValues+returnCountOnly): 1617
   GlobalID fetched 1617 | distinct 1617 | null 0
   group TYPE (ALL): [('FSL', 370), ('COM', 329), ('FSA', 225), ('FSB', 209), ('FSCC', 96), ('FSAB', 38), ('COM/LO', 36), ('CC', 36), ('HQ', 28), ('LO', 26), ('TC', 22), ('FCFFC', 21), ('ECC', 20), ('FSO', 19), ('HB', 18), ('SFM', 18), ('AAB', 16), ('FCCCC', 15), ('EQF', 12), ('ICC', 12), ('CNA', 10), ('FxCC', 8), ('FxCS', 7), ('ADM', 6), ('NUR', 6), ('OC', 5), ('VC', 3), ('DSA', 3), ('RHQ', 2), ('YCC', 1)]
   group FACILITY_STATUS: [('Active', 1566), ('Decommissioned', 39), ('Temporarily Decommissioned', 12)]
   group STAFFING: [('P', 1156), ('V', 122), ('C', 20), ('N', 20), (None, 0)]
   group OWNER: [('COUNTY', 694), ('STATE', 511), ('FIRE DISTRICT', 139), ('CITY', 97), ('FEDERAL', 42), ('PRIVATE', 15), ('DISTRICT OTHER', 11), ('TRIBAL', 3), (None, 0)]
   cross-tab TYPE x OWNER (FACILITY_STATUS='Active'):
      FSL      total  359 {"CITY": 25, "COUNTY": 315, "DISTRICT OTHER": 1, "FIRE DISTRICT": 17, "TRIBAL": 1}
      COM      total  327 {"null": 84, "CITY": 6, "COUNTY": 94, "DISTRICT OTHER": 5, "FEDERAL": 14, "FIRE DISTRICT": 46, "PRIVATE": 1, "STATE": 75, "TRIBAL": 2}
      FSA      total  214 {"null": 1, "CITY": 59, "COUNTY": 113, "DISTRICT OTHER": 3, "FIRE DISTRICT": 36, "STATE": 2}
      FSB      total  206 {"COUNTY": 2, "DISTRICT OTHER": 1, "FEDERAL": 1, "FIRE DISTRICT": 6, "STATE": 196}
      FSCC     total   96 {"null": 2, "CITY": 1, "COUNTY": 76, "FIRE DISTRICT": 17}
      FSAB     total   38 {"CITY": 1, "COUNTY": 12, "FIRE DISTRICT": 3, "STATE": 22}
      COM/LO   total   36 {"FEDERAL": 8, "STATE": 28}
      CC       total   31 {"FIRE DISTRICT": 1, "STATE": 30}
      HQ       total   27 {"COUNTY": 5, "FIRE DISTRICT": 1, "PRIVATE": 1, "STATE": 20}
      LO       total   25 {"null": 1, "COUNTY": 2, "FEDERAL": 3, "PRIVATE": 2, "STATE": 17}
      TC       total   21 {"null": 2, "CITY": 1, "COUNTY": 10, "FIRE DISTRICT": 2, "STATE": 6}
      FCFFC    total   20 {"COUNTY": 7, "FEDERAL": 2, "PRIVATE": 3, "STATE": 8}
      ECC      total   19 {"null": 2, "COUNTY": 4, "STATE": 13}
      FSO      total   18 {"COUNTY": 6, "FEDERAL": 5, "FIRE DISTRICT": 3, "STATE": 4}
      HB       total   17 {"CITY": 1, "COUNTY": 6, "STATE": 10}
      AAB      total   16 {"null": 1, "COUNTY": 2, "FEDERAL": 2, "STATE": 11}
      SFM      total   14 {"null": 3, "PRIVATE": 1, "STATE": 10}
      FCCCC    total   13 {"null": 1, "FEDERAL": 1, "PRIVATE": 1, "STATE": 10}
      ICC      total   12 {"COUNTY": 2, "FEDERAL": 3, "STATE": 7}
      EQF      total   11 {"null": 2, "COUNTY": 4, "FIRE DISTRICT": 2, "STATE": 3}
      CNA      total   10 {"null": 1, "COUNTY": 1, "FEDERAL": 1, "PRIVATE": 3, "STATE": 4}
      FxCC     total    8 {"null": 1, "COUNTY": 5, "FEDERAL": 1, "FIRE DISTRICT": 1}
      FxCS     total    7 {"CITY": 2, "COUNTY": 1, "STATE": 4}
      OC       total    5 {"COUNTY": 1, "PRIVATE": 1, "STATE": 3}
      ADM      total    5 {"PRIVATE": 1, "STATE": 4}
      NUR      total    4 {"COUNTY": 3, "STATE": 1}
      DSA      total    3 {"COUNTY": 1, "STATE": 2}
      RHQ      total    2 {"STATE": 2}
      VC       total    2 {"STATE": 2}
   count where TYPE LIKE 'FS%' AND FACILITY_STATUS='Active': 931
   count where TYPE IN ('AAB','HB') AND FACILITY_STATUS='Active': 33
   count where TYPE='ECC' AND FACILITY_STATUS='Active': 19
   count where FACILITY_STATUS<>'Active': 51
   extent 4326 active FS: {"xmin": -124.2272232176943, "ymin": 32.481635216636704, "xmax": -113.97603766642973, "ymax": 41.858998155942096, "spatialReference": {"wkid": 4326, "latestWkid": 4326}}
   extent 4326 all: {"xmin": -124.41764554236136, "ymin": 32.47923072049558, "xmax": -113.90587174716843, "ymax": 42.01178695069557, "spatialReference": {"wkid": 4326, "latestWkid": 4326}}
   sample {"OBJECTID": 1, "FACILITY_STATUS": "Active", "NAME": "Highland FS 541", "CAD_NAME": "HIG 541", "AKA": "Highland", "TYPE": "FSA", "UNIT": "BDU", "CDF_UNIT": "BDU", "COUNTY": "San Bernardino County", "OWNER": "CITY", "FUNDING": "A", "STAFFING": "V", "CITY": "Highland", "LAT": 34.12142497731394, "LON": -117.21609009989659, "GlobalID": "87bc0bab-3cd9-43ba-b9e0-01e16410de70", "x": -117.21609, "y": 34.12143}
   sample {"OBJECTID": 2, "FACILITY_STATUS": "Active", "NAME": "East Highland FS 542", "CAD_NAME": "HIG 542", "AKA": "East Highland", "TYPE": "FSA", "UNIT": "BDU", "CDF_UNIT": "BDU", "COUNTY": "San Bernardino County", "OWNER": "CITY", "FUNDING": "A", "STAFFING": "P", "CITY": "Highland", "LAT": 34.12093063662116, "LON": -117.15971717461214, "GlobalID": "6e36ced8-6151-445d-a720-858211e4b1a2", "x": -117.15972, "y": 34.12094}
   sample {"OBJECTID": 3, "FACILITY_STATUS": "Active", "NAME": "Sterling FS 543", "CAD_NAME": "HIG 543", "AKA": "Sterling", "TYPE": "FSA", "UNIT": "BDU", "CDF_UNIT": "BDU", "COUNTY": "San Bernardino County", "OWNER": "CITY", "FUNDING": "A", "STAFFING": "P", "CITY": "Highland", "LAT": 34.11475508828196, "LON": -117.24351782724186, "GlobalID": "032f6d5f-19a2-4851-98e3-eadc82367ca2", "x": -117.24352, "y": 34.11476}
   CORS GET 200 ACAO '*' ACAC 'true' Last-Modified 'Mon, 19 Oct 2026 19:33:09 GMT' ETag '-523092062' Cache-Control 'public, max-age=30, s-maxage=30'
   CORS OPTIONS 200 ACAO '*' methods None headers 'Content-Type, Authorization, X-Esri-Authorization'
   item 9e99328b43bc4e448ad5758790d17d4b title 'CAL FIRE Facilities for Wildland Fire Protection - Public View' owner prefire.calfire orgId 'jUJYIo9tSA7EHvfZ' access 'public' modified 2026-08-05T23:16:11Z
   licenseInfo ' &nbsp;   The State of California and the Department of Forestry and Fire Protection make no representations or warranties regarding the accuracy of data or maps. Neither the State nor the Department shall be liable under any circumstances for any direct, special, incidental, or consequential damages with respect to any claim by any user or third party on account of, or arising from, the use of data or maps.   &nbsp;   For more information about this product, date or terms of use, contact    <named-staff e-mail redacted>   .       '
   accessInformation ''
   item description (983 chars): ' This dataset is intended to provide a statewide depiction of CALFIRE and contract facilities for fire suppression. It includes state and local funded fire stations, stations providing wildland firefighting services to the state under contract Schedule A agreements, air attack bases and helitack bases, conservation camps, youth conservation camps, lookouts, nurseries, operations centers, regional headquarters, unit headquarters, state forest visitor centers, fire centers, and communications infrastructure. This dataset is specific to state and local fire stations and other facilities used for wildland fire protection within California. It does not include all fire stations that could potentially be used for such purposes (e.g., federal). This service represents the latest release of the dataset, and is updated annually when a new version is released. As of May 2026 it represents facility26_1. Note: This item is merely a reference of the syncable data, found here: LINK '
   item snippet 'State and local facilities for wildland fire protection. Hosted on CAL FIRE AGOL.'
   description mentions 'FSL': False
   description mentions 'FSA': False
   description mentions 'FSB': False
   description mentions 'FSCC': False
   description mentions 'COM': False
   description mentions 'AAB': False
   description mentions 'HB': False
   description mentions 'ECC': False
   description mentions 'FCFFC': False
   empty-state where TYPE='ZZZ': {"objectIdFieldName": "OBJECTID", "uniqueIdField": {"name": "OBJECTID", "isSystemMaintained": true}, "globalIdFieldName": "GlobalID", "features": []}
   empty-state where 1=0: {"objectIdFieldName": "OBJECTID", "uniqueIdField": {"name": "OBJECTID", "isSystemMaintained": true}, "globalIdFieldName": "GlobalID", "features": []}
   item metadata.xml GET 200 application/xml len 17671
   metadata.xml attrlabl entries: []
   metadata.xml edomv FSL: not found
   metadata.xml edomv FSA: not found
   metadata.xml edomv FSB: not found
   metadata.xml edomv FSCC: not found
   metadata.xml edomv COM: not found
   metadata.xml edomv AAB: not found
   metadata.xml edomv HB: not found
   metadata.xml edomv ECC: not found
   FRAP gis-data GET 200 len 70359
   FRAP text 'Facilities for Wildland': not found
   FRAP text 'Facilities': not found
   FRAP text 'FSL': not found
   FRAP text 'fire station': not found
   FRAP links containing 'facilit': []
   AGOL search hit 47b46525803448df853c23d6bb40ef24 'Feature Service' 'CAL FIRE Facilities for Wildland Fire Protection' orgId 'BLN4oKB0N1YSgvY8' access 'public'
   AGOL search hit c53f27c6587c4d92bec3734964b249ab 'Feature Service' 'CAL FIRE Facilities for Wildland Fire Protection' orgId None access 'public'
   AGOL search hit 9e99328b43bc4e448ad5758790d17d4b 'Feature Service' 'CAL FIRE Facilities for Wildland Fire Protection - Public View' orgId None access 'public'
   AGOL search hit facfb3f8aebe4f079fcb64e64030a9f4 'Feature Service' 'Viaje_de_CAL_FIRE_Facilities_for_Wildland_Fire_Protection___Facilities_(30_Minutos)' orgId None access 'public'
   AGOL search hit fdab2667f6ca469588975b8c39d1ab2e 'Feature Service' 'REA Web Map__Public_WFL1' orgId None access 'public'
   AGOL search hit 9f114e12fe91482da83db25dbde07a15 'Feature Service' 'California Wildfires with Nonspatial Table' orgId None access 'public'
   AGOL search hit 2490f3d2c76a4835aaa75f0876b68851 'Feature Service' 'Basic_Datasets_WFL1' orgId None access 'public'
   AGOL search hit e0247a0a60ff4709bd8ee04b75223929 'Feature Service' 'California Wildfires Nonspatial Table' orgId None access 'public'
   AGOL search hit ffd29773ba064912b7f70952a5dc75e8 'Feature Service' 'California Wildfires _ Editable_WFL1' orgId None access 'public'
   AGOL search hit 36e225195b984589afa067b8d4cdcfb7 'Feature Service' 'cal fire_WFL1' orgId None access 'public'
   AGOL search hit 01aeee829390445cb8d81737564b2915 'Feature Service' 'California Wildfire Data' orgId None access 'public'
   AGOL search hit 67bdbe4b7738466c800eff36999cc5cc 'Feature Service' 'Relationships and attachments' orgId None access 'public'
   AGOL search hit 42a8467c5cd149e3a4e56183972e72d6 'Feature Service' 'California Wildfire Facilities ' orgId None access 'public'
   AGOL search hit aa743d861e5f4e1ba3bdb7350cfbc698 'Feature Service' 'CAL_FIRE_Facilities_for_Wildland_Fire_Protection' orgId None access 'public'
   AGOL search hit f6985ee4581b41a0bbb122dbbe7e7a5e 'Feature Service' 'Cal Fires' orgId None access 'public'
### P1c · CAL FIRE Facilities — COUNTY values vs the COUNTY domain; UNIT vs CDF_UNIT; types[] vs TYPE values  2026-10-21T15:59:40Z
   COUNTY distinct values 65 | values in domain 11 | NOT in domain 54 (rows 1499)
   NOT-in-domain values (first 12): [('Los Angeles County', 302), ('Riverside County', 128), ('Orange County', 127), ('San Diego County', 86), ('Ventura County', 68), ('Butte County', 58), ('Shasta County', 49), ('Santa Barbara County', 45), ('Fresno County', 44), ('San Luis Obispo County', 33), ('Tehama County', 33), ('Monterey County', 31)]
   TYPE values not in TYPE domain: []
   types[] (subtypes) ids: ['RHQ', 'HQ', 'SFM', 'ADM', 'AAB', 'HB', 'ECC', 'ICC', 'EQF', 'OC', 'TC', 'CC', 'YCC', 'FCCCC', 'FCFFC', 'CNA', 'FSA', 'FSB', 'FSAB', 'FSCC', 'FSL', 'FSO', 'DSA', 'NUR', 'VC', 'COM', 'LO', 'COM/LO']
   TYPE values without a types[] entry: [('FxCC', 8), ('FxCS', 7)]
   UNIT<>CDF_UNIT: 171 | CDF_UNIT IS NULL: 4 | distinct UNIT 51
   CAD_NAME empty among active FS: 63 of 931
   group STAFFING (active FS): [('P', 801), ('V', 94), ('C', 17), (None, 0)]
   group FUNDING (active FS): [('L', 339), ('A', 231), ('B', 204), ('G', 100), ('C', 33), ('F', 5), (None, 0)]
   in-domain COUNTY values: [('Kern', 83), ('Marin', 15), ('Orange', 4), ('Tulare', 3), ('Ventura', 2), ('Santa Clara', 1), ('San Luis Obispo', 1), ('El Dorado', 1), ('Fresno', 1), ('Siskiyou', 1), ('Riverside', 1)]
```
Findings
- **The `TYPE` codes are not undocumented** — C-25 said "need a lookup"; the layer itself carries a coded-value domain
  `Type_1` (30 codes, printed above, e.g. `FSB=Fire Station - Schedule B`, `FSA=Fire Station - Schedule A`,
  `FSL=Fire Station - Local`, `FSCC=Fire Station - Contract County (Greybook)`, `AAB=Air Attack Base`, `HB=Helitack Base`,
  `ECC=Emergency Command Center`, `COM=Communications Site`) and 28 subtypes keyed on `TYPE`. `OWNER`, `STAFFING`
  (`P/V/C/N`), `FUNDING` (`A/B/L/C/G/F`), `FACILITY_STATUS`, `CDF_UNIT` and `COUNTY` are domain-coded too. The item
  description, `metadata.xml` (200, no `attrlabl`/`edomv` entries) and the FRAP gis-data page (200, no facilities text in
  the served HTML) carry no code list — **read the domain from the layer JSON** (EM-AVL-1).
- Unchanged against C-25: 1,617 rows, count = ids, page 1,617 in one go, OID `OBJECTID` (published), sr **3310** →
  `outSR=4326`, CORS `*` on GET and preflight. `GlobalID` populated and unique (1,617 / 1,617 distinct) — the stable key
  for a seeded fleet's home base. Station seed = `TYPE LIKE 'FS%' AND FACILITY_STATUS='Active'` → **931**; air bases
  `AAB`/`HB` active **33**; ECCs active **19**; 51 rows not Active. Active FS extent −124.227…−113.976, 32.482…41.859.
- `editingInfo.lastEditDate` moved to 2026-10-19 while `dataLastEditDate` is still 2026-08-05 (schema 2026-08-20) —
  vintage is the data date; item says "updated annually … As of May 2026 it represents facility26_1" (EM-AVL-3).
- **EM-AVL-2** `COUNTY` values break their own domain: the domain codes are bare names (`Los Angeles`) but 54 of 65
  distinct values (1,499 rows) are `'<name> County'`; 11 values (113 rows, 83 of them `Kern`) are bare. Normalise
  (`strip ' County'`) before joining to a county layer or filtering by county.
- `CAD_NAME` empty on 63 of 931 active stations; `STAFFING` null on 299 of 1,617; `OWNER` null on 105 rows (84 of them active `COM`
  sites, 17 other active rows); 171 rows `UNIT<>CDF_UNIT` (contract counties keep their own unit code). Licence text is
  CAL FIRE's no-warranty clause with a named-staff contact (redacted); `accessInformation` empty.

### 4.2 The targets — WFIGS Incident Locations Current, California

#### AVL-6 · WFIGS Incident Locations Current (CA) — the nearest-unit target — `verified-live`

URL: `https://services3.arcgis.com/T4QMspbfLg3qTGWY/arcgis/rest/services/WFIGS_Incident_Locations_Current/FeatureServer/0`
```
### P6 · WFIGS Incident Locations Current /0 — the nearest-unit target (CA)  2026-10-21T15:59:51Z
   P6: name 'Incidents' | type 'Feature Layer' | objectIdField 'OBJECTID' | OID-typed ['OBJECTID'] | esriGeometryPoint | maxRecordCount 2000 | capabilities Query,Extract | sr {"wkid": 4269, "latestWkid": 4269}
   editingInfo lastEditDate 2026-10-21T15:56:56Z | dataLastEditDate 2026-10-21T15:56:56Z | schemaLastEditDate 2026-10-21T15:50:10Z | serviceItemId '4181a117dc9e43db8598533e29972015'
   fields: 97
   count where "POOState='US-CA'": 91 | returnIdsOnly len 91 objectIdFieldName 'OBJECTID'
   count where "POOState='US-CA' AND IncidentTypeCategory='WF'": 70 | returnIdsOnly len 70 objectIdFieldName 'OBJECTID'
   populated: IncidentName 91/91 · IncidentSize 39/91 · PercentContained 10/91 · FireDiscoveryDateTime 91/91 · ModifiedOnDateTime_dt 91/91 · POOCounty 91/91 · IncidentTypeCategory 91/91 · UniqueFireIdentifier 91/91 · IrwinID 91/91
   max ModifiedOnDateTime_dt (CA) 1792595596050 = 2026-10-21T15:13:16Z
   group IncidentTypeCategory (CA): [('WF', 70), ('RX', 21)]
   10 most recently discovered CA WF (where POOState='US-CA' AND IncidentTypeCategory='WF', order FireDiscoveryDateTime DESC):
      OID 603269 {74E560B3-2214-44F4-BA7E-8054D348C4FF} 'LAC-380451'                 Los Angeles      size None pct None disc 2026-10-21T11:24:28Z x -118.37009 y 33.96995
      OID 603266 {7A242943-782D-43D9-AD58-BF663DB4EECB} 'LAC-380413'                 Los Angeles      size None pct None disc 2026-10-21T09:31:20Z x -118.11646 y 34.57944
      OID 603268 {540FF21D-C46A-42BD-B106-D3C9F37E2D55} 'Gravel'                     Trinity          size 0.1 pct None disc 2026-10-21T08:02:58Z x -123.57011 y 40.89555
      OID 603263 {5C138E5F-85C4-4ADA-8544-71C6FD6CD026} 'LAC-380312'                 Los Angeles      size None pct None disc 2026-10-21T06:15:19Z x -118.02901 y 34.55012
      OID 603259 {25BEA139-4E9D-4E33-8304-ACAE6A8897BF} 'LAC-380214'                 Los Angeles      size None pct None disc 2026-10-21T04:24:04Z x -118.20171 y 33.92199
      OID 603252 {D8C18D6C-F4C9-42CB-80A1-46B87B4B922F} 'LAC-380165'                 Los Angeles      size None pct None disc 2026-10-21T03:17:57Z x -118.17989 y 33.99099
      OID 603248 {0CCAE2DF-6264-472E-A571-20C0FEC38311} 'CARBON'                     Los Angeles      size None pct None disc 2026-10-21T02:44:07Z x -117.85364 y 33.97035
      OID 603245 {F7279294-0C87-4E52-B304-DC4FE29F3366} 'LAC-380082'                 Los Angeles      size None pct None disc 2026-10-21T02:07:57Z x -118.16936 y 34.00197
      OID 603216 {FE4FB578-A41A-4449-BE0F-63FBD6DAF1DD} 'LAC-379818'                 Los Angeles      size None pct None disc 2026-10-20T22:42:04Z x -117.95932 y 34.10175
      OID 603206 {DA868C2D-04DC-4DC7-AB8A-5C1AD7099207} 'JASPER'                     Los Angeles      size None pct None disc 2026-10-20T21:53:42Z x -118.00552 y 34.68999
   5 largest CA WF by IncidentSize (where POOState='US-CA' AND IncidentTypeCategory='WF' AND IncidentSize IS NOT NULL, order IncidentSize DESC):
      OID 583729 {51374D2C-D96B-40F7-940B-6CB8E0A483A2} 'Timber'                     Monterey         size 25350 pct 97 disc 2026-08-09T03:35:00Z x -121.71752 y 36.21590
      OID 595584 {AACFD673-4C1B-4CDF-B9DD-128E34BD7272} 'DOME'                       Mariposa         size 6788 pct 100 disc 2026-09-15T15:28:00Z x -119.61618 y 37.56621
      OID 602242 {AD30FEBB-78D6-48C2-B71C-DA2CC3A9331C} 'HENDERSON'                  San Diego        size 3260 pct 100 disc 2026-10-15T21:00:31Z x -117.40939 y 33.34329
      OID 602505 {730A7DAE-E447-4B05-BFF0-CCC274788DE5} 'COOLEY'                     Mendocino        size 1365 pct 67 disc 2026-10-17T00:05:39Z x -123.18807 y 38.81973
      OID 553946 {5BE7B8CC-2C09-4F31-BF3B-5F1D26D5ADCD} 'NEURALIA'                   Kern             size 1196 pct 100 disc 2026-05-13T23:07:00Z x -117.98597 y 35.23579
   extent 4326 CA WF: {"xmin": -123.90151401437153, "ymin": 33.34329446941189, "xmax": -115.88561372337732, "ymax": 41.982872835864924, "spatialReference": {"wkid": 4326, "latestWkid": 4326}}
   empty-state where POOState='US-ZZ': {"objectIdFieldName": "OBJECTID", "uniqueIdField": {"name": "OBJECTID", "isSystemMaintained": true}, "globalIdFieldName": "GlobalID", "features": []}
   CORS GET 200 ACAO '*' ACAC 'true' Last-Modified 'Wed, 21 Oct 2026 15:56:56 GMT' ETag '-1785594363' Cache-Control 'public, max-age=300, s-maxage=300'
   CORS OPTIONS 200 ACAO '*' methods None headers 'Content-Type, Authorization, X-Esri-Authorization'
```
Liveness (t0 / t1 / t2, shared snapshot script with AVL-2):
```
### LIVE · liveness snapshot t0 — water drops + WFIGS CA  2026-10-21T15:58:13Z
   DROPS  count 45955 | lastEditDate 2026-10-20T21:45:24Z | newest dropStartTime 2026-10-20T21:40:16Z | query Last-Modified 'Tue, 20 Oct 2026 21:45:24 GMT' ETag 'sd51295_2057748467'
   WFIGS  count CA 91 | CA WF 70 | lastEditDate 2026-10-21T15:56:56Z | dataLastEditDate 2026-10-21T15:56:56Z | max ModifiedOnDateTime_dt (CA) 2026-10-21T15:13:16Z
### LIVE · liveness snapshot t1 — water drops + WFIGS CA  2026-10-21T16:08:50Z
   DROPS  count 45955 | lastEditDate 2026-10-20T21:45:24Z | newest dropStartTime 2026-10-20T21:40:16Z | query Last-Modified 'Tue, 20 Oct 2026 21:45:24 GMT' ETag 'sd51295_2057748467'
   WFIGS  count CA 91 | CA WF 70 | lastEditDate 2026-10-21T16:07:00Z | dataLastEditDate 2026-10-21T16:07:00Z | max ModifiedOnDateTime_dt (CA) 2026-10-21T15:13:16Z
### LIVE · liveness snapshot t2 — water drops + WFIGS CA  2026-10-21T16:25:19Z
   DROPS  count 45956 | lastEditDate 2026-10-21T16:21:49Z | newest dropStartTime 2026-10-21T16:20:45Z | query Last-Modified 'Wed, 21 Oct 2026 16:21:49 GMT' ETag 'sd51295_1618731215'
   WFIGS  count CA 92 | CA WF 71 | lastEditDate 2026-10-21T16:22:07Z | dataLastEditDate 2026-10-21T16:22:07Z | max ModifiedOnDateTime_dt (CA) 2026-10-21T16:17:39Z
### P2c · Water Drops — the new drop seen at t2: newest rows + write latency  2026-10-21T16:25:39Z
   count 45956 | lastEditDate 2026-10-21T16:21:49Z | dataLastEditDate 2026-10-21T16:21:49Z
   last 24 h: where dropStartTime >= TIMESTAMP '2026-10-20 16:25:39' -> 16
   row OID 57044 unitId 'C605' start 2026-10-21T16:20:45Z finish 2026-10-21T16:20:46Z incident 'MITCHELL' dur 1 x -116.69761 y 33.5692
   row OID 57043 unitId 'C603' start 2026-10-20T21:40:16Z finish 2026-10-20T21:40:16Z incident 'FOSTER' dur 0 x -116.91257 y 32.92971
   row OID 57042 unitId 'C603' start 2026-10-20T21:38:28Z finish 2026-10-20T21:38:29Z incident 'FOSTER' dur 1 x -116.90927 y 32.93333
   row OID 57041 unitId 'C603' start 2026-10-20T21:25:55Z finish 2026-10-20T21:25:55Z incident 'WILDCAT 2' dur 0 x -116.89509 y 32.94491
   write latency newest drop -> lastEditDate: 64.236 s
```
Findings
- Live: CA 91 → **92** rows (WF 70 → 71) and `max(ModifiedOnDateTime_dt)` 15:13:16Z → **16:17:39Z** between t1 and t2;
  `lastEditDate` stepped 15:56:56Z → 16:07:00Z → 16:22:07Z. OID `OBJECTID`, sr **4269** → `outSR=4326`, CORS `*`
  (GET + preflight), `Cache-Control: max-age=300`. Empty state = `{"features": []}`.
- Target filter: `POOState='US-CA' AND IncidentTypeCategory='WF'` (70 at 15:59Z; 21 `RX` excluded). Field population on
  CA: `IncidentSize` **39/91**, `PercentContained` **10/91** — "nearest unit to the largest fire" works only on the
  sized minority; rank by distance, show size when present.
- **EM-AVL-6** The newest CA WF rows are dominated by LA County dispatch numbers (`LAC-380451` …, 7 of the 10 newest,
  no size, no containment) — a "most recent incident" picker lands on a curb fire. Default the target list to sized
  incidents (or `IncidentSize >= 10`), keep the rest behind a toggle. Largest now: `Timber` 25,350 ac 97 %, `DOME` 6,788,
  `HENDERSON` 3,260, `COOLEY` 1,365 ac 67 %.

### 4.3 Air activity — CAL FIRE helicopter water drops (events, not positions)

#### AVL-2 · CAL FIRE Helicopter Water Drops (`Helicopter_Water_Drops_(CAL_FIRE_AIRCRAFT_ONLY)/0`) — `verified-live`

URL: `https://services1.arcgis.com/jUJYIo9tSA7EHvfZ/arcgis/rest/services/Helicopter_Water_Drops_%28CAL_FIRE_AIRCRAFT_ONLY%29/FeatureServer/0`
```
### P2 · CAL FIRE Helicopter Water Drops (CAL FIRE AIRCRAFT ONLY) /0  2026-10-21T15:58:59Z
   P2: name 'Drop Points' | type 'Feature Layer' | objectIdField 'OBJECTID' | OID-typed ['OBJECTID'] | esriGeometryPoint | maxRecordCount 2000 | capabilities Query | sr {"wkid": 102100, "latestWkid": 3857}
   editingInfo lastEditDate 2026-10-20T21:45:24Z | dataLastEditDate 2026-10-20T21:45:24Z | schemaLastEditDate 2024-07-30T19:15:31Z | serviceItemId '249b15882d5d40ad9ed2c6de7e6ebe8d'
   fields (11): OBJECTID:OID, dropDurationSeconds:BigInteger, startGeometryEqualToFinish:String, unitId:String, dropStartTime:Date, dropFinishEventTime:Date, eventId:String, incidentUniqueId:String, incidentName:String, incidentDataverseId:String, aircraftDataverseId:String
   count where '1=1': 45955 | returnIdsOnly len 45955 objectIdFieldName 'OBJECTID'
   newest dropStartTime 1792532416000 = 2026-10-20T21:40:16Z | oldest None = None
   last 24 h: where dropStartTime >= TIMESTAMP '2026-10-20 15:59:00' -> 15
   last 7 d: where dropStartTime >= TIMESTAMP '2026-10-14 15:59:00' -> 559
   last 30 d: where dropStartTime >= TIMESTAMP '2026-09-21 15:59:00' -> 1705
   top incidents last 7 d (dropStartTime >= TIMESTAMP '2026-10-14 15:59:00'): [('COOLEY', 228), ('CRUZ', 47), ('ROMEO', 40), ('MUTUAL AID/AMQ', 36), ('GRANITE OAKS DR SOUTH_PLACER_FD1', 35), ('RAILROAD FLAT RD N/ HWY 26', 31), ('MUTUAL AID/ MESA', 20), ('MORGAN VALLEY RD LOWER_LAKE', 16), ('COTTONWOOD', 11), ('JADE', 9), ('MIRADA', 8), ('UNKNOWN', 6), ('JOHNTOWN CREEK RD GARDEN_VALLEY', 5), ('HILL', 5), ('NORTE', 5)]
   distinct unitId last 7 d: 30 | top 10: [('C616', 125), ('C605', 80), ('C607', 75), ('C610', 48), ('C609', 26), ('C611', 23), ('T90', 23), ('T91', 22), ('C614', 16), ('C604', 13)]
   newest row OID 57043 unitId 'C603' dropStartTime 2026-10-20T21:40:16Z incident 'FOSTER' dur 0 x -116.91257 y 32.92971
   newest row OID 57042 unitId 'C603' dropStartTime 2026-10-20T21:38:28Z incident 'FOSTER' dur 1 x -116.90927 y 32.93333
   newest row OID 57041 unitId 'C603' dropStartTime 2026-10-20T21:25:55Z incident 'WILDCAT 2' dur 0 x -116.89509 y 32.94491
   newest row OID 57040 unitId 'C603' dropStartTime 2026-10-20T21:24:43Z incident 'WILDCAT 2' dur 2 x -116.89502 y 32.94489
   newest row OID 57038 unitId 'C603' dropStartTime 2026-10-20T21:19:30Z incident 'WILDCAT 2' dur 0 x -116.89573 y 32.94469
   time encoding: raw dropStartTime 1792532416000 (type int) -> epoch ms; field type ['esriFieldTypeDate']
   extent 4326 last 7 d: {"xmin": -123.7255159575569, "ymin": 32.57826991612524, "xmax": -116.69336999495877, "ymax": 41.65734385422897, "spatialReference": {"wkid": 4326, "latestWkid": 4326}}
   outside CA bbox (x<-124.5 or x>-114.1 or y<32.5 or y>42.1) — count via 4326 envelope NOT-intersect not supported; rows with incidentName='UNKNOWN': 2436 | unitId IS NULL: 255
   CORS GET 200 ACAO '*' ACAC 'true' Last-Modified 'Tue, 20 Oct 2026 21:45:24 GMT' ETag '-1887530868' Cache-Control 'public, max-age=30, s-maxage=30'
   CORS OPTIONS 200 ACAO '*' methods None headers 'Content-Type, Authorization, X-Esri-Authorization'
   item 249b15882d5d40ad9ed2c6de7e6ebe8d owner ITS.GIS.CALFIRE access 'public' modified 2026-02-11T16:53:49Z licenseInfo ''
### P2b · Water Drops — nulls, OID gaps, out-of-CA drops  2026-10-21T15:59:35Z
   dropStartTime IS NULL: 255
   oldest non-null dropStartTime 1717823225000 = 2024-06-08T05:07:05Z
   max OBJECTID 57043 | min OBJECTID 100 | count 45955
   where 1=1: total 45955 | inside CA bbox (-124.5,32.5,-114.1,42.1) 45759 | outside 196
   where dropStartTime >= TIMESTAMP '2026-09-21 15:59:36': total 1705 | inside CA bbox (-124.5,32.5,-114.1,42.1) 1705 | outside 0
   where dropStartTime >= TIMESTAMP '2026-01-01 00:00:00': total 15941 | inside CA bbox (-124.5,32.5,-114.1,42.1) 15941 | outside 0
   east-of-CA drop: 'C616' 2025-07-23T20:58:11Z 'UNKNOWN' x -104.52127 y 39.78677
   east-of-CA drop: 'C616' 2025-07-23T20:54:22Z 'UNKNOWN' x -104.52133 y 39.78496
   east-of-CA drop: 'C616' 2025-07-23T20:49:43Z 'UNKNOWN' x -104.52140 y 39.78558
   east-of-CA drop: 'C616' 2025-07-23T20:48:42Z 'UNKNOWN' x -104.52144 y 39.78596
   east-of-CA drop: 'C616' 2025-07-22T19:52:21Z 'UNKNOWN' x -104.52133 y 39.78522
   unconditional query #1: HTTP 200 len 469 Last-Modified 'Tue, 20 Oct 2026 21:45:24 GMT' ETag 'sd51295_2057748467' body '{"objectIdFieldName":"OBJECTID","uniqueIdField":{"name":"OBJECTID","isSystemMaintained":true},"globalIdFieldName":"","ge'
   unconditional query #2: HTTP 200 len 469 Last-Modified 'Tue, 20 Oct 2026 21:45:24 GMT' ETag 'sd51295_2057748467' body '{"objectIdFieldName":"OBJECTID","uniqueIdField":{"name":"OBJECTID","isSystemMaintained":true},"globalIdFieldName":"","ge'
   unconditional query #3: HTTP 200 len 469 Last-Modified 'Tue, 20 Oct 2026 21:45:24 GMT' ETag 'sd51295_2057748467' body '{"objectIdFieldName":"OBJECTID","uniqueIdField":{"name":"OBJECTID","isSystemMaintained":true},"globalIdFieldName":"","ge'
```
Liveness (t0 / t1 / t2, then the new row):
```
### LIVE · liveness snapshot t0 — water drops + WFIGS CA  2026-10-21T15:58:13Z
   DROPS  count 45955 | lastEditDate 2026-10-20T21:45:24Z | newest dropStartTime 2026-10-20T21:40:16Z | query Last-Modified 'Tue, 20 Oct 2026 21:45:24 GMT' ETag 'sd51295_2057748467'
   WFIGS  count CA 91 | CA WF 70 | lastEditDate 2026-10-21T15:56:56Z | dataLastEditDate 2026-10-21T15:56:56Z | max ModifiedOnDateTime_dt (CA) 2026-10-21T15:13:16Z
### LIVE · liveness snapshot t1 — water drops + WFIGS CA  2026-10-21T16:08:50Z
   DROPS  count 45955 | lastEditDate 2026-10-20T21:45:24Z | newest dropStartTime 2026-10-20T21:40:16Z | query Last-Modified 'Tue, 20 Oct 2026 21:45:24 GMT' ETag 'sd51295_2057748467'
   WFIGS  count CA 91 | CA WF 70 | lastEditDate 2026-10-21T16:07:00Z | dataLastEditDate 2026-10-21T16:07:00Z | max ModifiedOnDateTime_dt (CA) 2026-10-21T15:13:16Z
### LIVE · liveness snapshot t2 — water drops + WFIGS CA  2026-10-21T16:25:19Z
   DROPS  count 45956 | lastEditDate 2026-10-21T16:21:49Z | newest dropStartTime 2026-10-21T16:20:45Z | query Last-Modified 'Wed, 21 Oct 2026 16:21:49 GMT' ETag 'sd51295_1618731215'
   WFIGS  count CA 92 | CA WF 71 | lastEditDate 2026-10-21T16:22:07Z | dataLastEditDate 2026-10-21T16:22:07Z | max ModifiedOnDateTime_dt (CA) 2026-10-21T16:17:39Z
### P2c · Water Drops — the new drop seen at t2: newest rows + write latency  2026-10-21T16:25:39Z
   count 45956 | lastEditDate 2026-10-21T16:21:49Z | dataLastEditDate 2026-10-21T16:21:49Z
   last 24 h: where dropStartTime >= TIMESTAMP '2026-10-20 16:25:39' -> 16
   row OID 57044 unitId 'C605' start 2026-10-21T16:20:45Z finish 2026-10-21T16:20:46Z incident 'MITCHELL' dur 1 x -116.69761 y 33.5692
   row OID 57043 unitId 'C603' start 2026-10-20T21:40:16Z finish 2026-10-20T21:40:16Z incident 'FOSTER' dur 0 x -116.91257 y 32.92971
   row OID 57042 unitId 'C603' start 2026-10-20T21:38:28Z finish 2026-10-20T21:38:29Z incident 'FOSTER' dur 1 x -116.90927 y 32.93333
   row OID 57041 unitId 'C603' start 2026-10-20T21:25:55Z finish 2026-10-20T21:25:55Z incident 'WILDCAT 2' dur 0 x -116.89509 y 32.94491
   write latency newest drop -> lastEditDate: 64.236 s
```
Findings
- **Corrects C-20 / EM-C-43 ("batch-updated")**: the layer stood still from t0 to t1 (45,955; `lastEditDate`
  2026-10-20T21:45:24Z) because nothing was dropped — at t2 one new row appeared (OID 57044, `C605`, `MITCHELL`,
  dropStartTime 16:20:45Z) and `lastEditDate` became 16:21:49Z: **written per event, 64 s after the drop**. The quiet
  18 h overnight is operational, not a pipeline lag. Poll at 1–2 min; the query `Last-Modified`/`ETag` change with the
  layer (CORS-safelisted, usable as a change signal) (EM-AVL-4).
- Time = `esriFieldTypeDate`, epoch ms UTC (`1792532416000` = 2026-10-20T21:40:16Z). Windows (now-relative
  `TIMESTAMP` literals printed above): 24 h **15** (16 after the new drop), 7 d **559**, 30 d **1,705**. Last 7 d: 30
  distinct `unitId`s, top `C616` 125 / `C605` 80 / `C607` 75; incidents led by `COOLEY` 228.
- **EM-AVL-5** `orderByFields=dropStartTime ASC` returns a **null** first (255 rows have no `dropStartTime`, the same 255
  with null `unitId`) — always add `dropStartTime IS NOT NULL`; oldest real drop 2024-06-08T05:07:05Z. OIDs are sparse
  (min 100, max 57,044 for 45,956 rows) — never infer row count or order from OID.
- 196 drops lie outside the CA bbox (e.g. `C616` at −104.52, 39.79 on 2025-07-22/23, incident `UNKNOWN`) — **none since
  2026-01-01**, none in the last 30 d. Clip to CA or label mutual-aid points. The 304-with-empty-body seen at C-20 t2 did
  **not** recur (three unconditional queries → 200, same ETag).
- These are drop **events** (`unitId` = aircraft call sign like `C605`, `T90`), not tracks; usable as "last seen
  dropping at" per aircraft, never as a live position.

### 4.4 The lanes that are not live — frozen and gated

#### AVL-3 · Cal OES Fire & Rescue Fleet AVL (`Fire_and_Rescue_Fleet_Layer_08152024/4`) — `frozen-snapshot`

URL: `https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/Fire_and_Rescue_Fleet_Layer_08152024/FeatureServer/4`
```
### P3 · Cal OES Fire & Rescue Fleet AVL (Fire_and_Rescue_Fleet_Layer_08152024/4)  2026-10-21T15:59:05Z
   P3: name 'ATT_Fleet_Complete_AVL_081524' | type 'Feature Layer' | objectIdField 'OBJECTID' | OID-typed ['OBJECTID'] | esriGeometryPoint | maxRecordCount 2000 | capabilities Query | sr {"wkid": 4326, "latestWkid": 4326}
   editingInfo lastEditDate 2024-08-21T21:45:22Z | dataLastEditDate 2024-08-21T21:45:22Z | schemaLastEditDate 2024-08-21T21:45:22Z | serviceItemId '2ec5708ea8ce483cb21c5eeed6eb7aa4'
   count where '1=1': 380 | returnIdsOnly len 380 objectIdFieldName 'OBJECTID'
   newest Position_TimeStamp 1723823880000 = 2024-08-16T15:58:00Z
   group Status: [('0', 289), ('3', 54), ('2', 37)]
   CORS GET 200 ACAO '*' ACAC 'true' Last-Modified 'Wed, 21 Aug 2024 21:45:22 GMT' ETag '812366651' Cache-Control 'public, max-age=30, s-maxage=30'
   CORS OPTIONS 200 ACAO '*' methods None headers 'Content-Type, Authorization, X-Esri-Authorization'
```
Findings
- Still frozen: `lastEditDate` 2024-08-21, newest `Position_TimeStamp` 2024-08-16T15:58:00Z (796 days at probe), 380
  rows, `Status` `0/3/2` unchanged. Seed attributes only (EM-C-35). Layer id is **4** — `/0` does not exist.

#### AVL-4 · Cal OES "Fire Resource AVL" (`Fire_Rescue_Unit_Location/0`) — `frozen-snapshot`

URL: `https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/Fire_Rescue_Unit_Location/FeatureServer/0`
```
### P4 · Cal OES 'Fire Resource AVL' (Fire_Rescue_Unit_Location/0)  2026-10-21T15:59:08Z
   P4: name 'Cal OES Fire Resource AVL' | type 'Feature Layer' | objectIdField 'ObjectId' | OID-typed ['ObjectId'] | esriGeometryPoint | maxRecordCount 1000 | capabilities Query | sr {"wkid": 102100, "latestWkid": 3857}
   editingInfo lastEditDate 2022-04-08T18:17:44Z | dataLastEditDate 2022-04-08T18:17:44Z | schemaLastEditDate 2022-04-08T18:17:44Z | serviceItemId '2f84d6479d0d4c61adf84d3922529176'
   fields (8): UNIT__:String, OES_ID__:String, ASSIGNEE:String, REG:String, OP_AREA:String, LOCATION:String, Type:String, ObjectId:OID
   date-typed fields: NONE
   count where '1=1': 258 | returnIdsOnly len 258 objectIdFieldName 'ObjectId'
   group Type: [('1', 117), ('3', 117), ('Hazmat', 24)]
   CORS GET 200 ACAO '*' ACAC 'true' Last-Modified 'Fri, 08 Apr 2022 18:17:44 GMT' ETag '-1407753895' Cache-Control 'public, max-age=30, s-maxage=30'
   CORS OPTIONS 200 ACAO '*' methods None headers 'Content-Type, Authorization, X-Esri-Authorization'
```
Findings
- Still the 2022-04-08 roster: OID **`ObjectId`** (published and in `returnIdsOnly`), 258 rows, **no date-typed field**,
  `Type` `1`/`3`/`Hazmat`, maxRecordCount 1000, sr 3857. A name that says "AVL" over an assignment roster (EM-C-36).

#### AVL-5 · CAL FIRE Aircraft Tracking public view · Cal OES FireStations — `gated`

URLs: `https://services1.arcgis.com/jUJYIo9tSA7EHvfZ/arcgis/rest/services/CAL_FIRE_Aircraft_Tracking_public_view/FeatureServer/0` ·
`https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/FireStations/FeatureServer/0`
```
### P5 · gated re-test — CAL FIRE Aircraft Tracking public view /0  2026-10-21T15:58:16Z
   2026-10-21T15:58:16Z calfire-aircraft GET 200 | Content-Type 'application/json; charset=utf-8' | ACAO '*'
      body: {"error":{"code":499,"message":"Token Required","messageCode":"GWM_0003","details":["Token Required"]}}
      /query count GET 200 body: {"error":{"code":499,"message":"Token Required","messageCode":"GWM_0003","details":["Token Required"]}}
### P5 · gated re-test — CAL FIRE Aircraft Tracking public view /0 + Cal OES FireStations /0  2026-10-21T16:09:00Z
   2026-10-21T16:09:00Z calfire-aircraft GET 200 | Content-Type 'application/json; charset=utf-8' | ACAO '*'
      body: {"error":{"code":499,"message":"Token Required","messageCode":"GWM_0003","details":["Token Required"]}}
      /query count GET 200 body: {"error":{"code":499,"message":"Token Required","messageCode":"GWM_0003","details":["Token Required"]}}
   2026-10-21T16:09:01Z caloes-firestations GET 200 | Content-Type 'application/json; charset=utf-8' | ACAO '*'
      body: {"error":{"code":499,"message":"Token Required","messageCode":"GWM_0003","details":["Token Required"]}}
      /query count GET 200 body: {"error":{"code":499,"message":"Token Required","messageCode":"GWM_0003","details":["Token Required"]}}
### P5 · gated re-test — CAL FIRE Aircraft Tracking public view /0  2026-10-21T16:25:22Z
   2026-10-21T16:25:23Z calfire-aircraft GET 200 | Content-Type 'application/json; charset=utf-8' | ACAO '*'
      body: {"error":{"code":499,"message":"Token Required","messageCode":"GWM_0003","details":["Token Required"]}}
      /query count GET 200 body: {"error":{"code":499,"message":"Token Required","messageCode":"GWM_0003","details":["Token Required"]}}
```
Findings
- Aircraft tracking: **499 Token Required** on the layer and on `/query` at 15:58:16Z, 16:09:00Z and 16:25:23Z (27 min
  apart; and C-23's six tries 10:58–11:32Z) — HTTP 200 with an error body, ACAO `*`. Gated, not intermittent (EM-C-37).
- FireStations: 499 at 16:09:01Z (and C-27 ×4). Use AVL-1 (EM-C-40). Treat an HTTP 200 as failure until the body parses
  without `error`.

#### C-24 · Keyless ADS-B options (recorded, not adopted) — adsb.lol `verified-live` (no CORS) · airplanes.live `gated` · OpenSky anon `verified-live` (CORS own-origin only)  *(probed 11:07Z)*

- urls: `https://api.adsb.lol/v2/point/37.5/-120.5/250` · `https://api.airplanes.live/v2/point/37.5/-120.5/250` · `https://opensky-network.org/api/states/all?lamin=32.5&lomin=-124.5&lamax=42&lomax=-114`
- probed: 2026-10-21T11:07:25Z–11:07:27Z and t2 (below)

```
11:07:25Z adsb-lol GET 200 len=21259 | Content-Type: application/json | Cache-Control: no-store | X-RateLimit-Remaining: 3 | X-Ratelimit-Limit: 4, 4;w=1, 60;w=60, 500;w=86400
   head: {"ac":[ {"hex":"0d0ed6","type":"adsb_icao","flight":"AMX058  ","r":"XA-DHN","t":"B789","alt_baro":35000, ...
11:07:25Z adsb-lol OPTIONS 405 len=0
   ac: 47 now: 1792580846001 keys: ['hex', 'type', 'flight', 'r', 't', 'alt_baro', 'alt_geom', 'gs', 'track', 'geom_rate', 'squawk', 'emergency', 'category', ... 'lat', 'lon', ... 'seen_pos', ...]
11:07:26Z airplanes-live GET 403 len=164
   head: {"error": "Please contact us at contact@airplanes.live. Your email MUST include any links, a description of the project, and any information you deem appropriate."}
11:07:26Z opensky-states GET 200 len=6875 | Access-Control-Allow-Origin: https://opensky-network.org | Cache-Control: no-cache, no-store, max-age=0, must-revalidate
   time: 1792580844 states: 51
11:07:27Z opensky-states OPTIONS 200 | Access-Control-Allow-Origin: https://opensky-network.org
--- t2
11:32:03Z adsb-lol GET 200 len=22654 | X-RateLimit-Remaining: 3   ac: 51 now: 1792582324002
11:32:04Z adsb-lol OPTIONS 405
11:32:04Z opensky-states GET 200 | Access-Control-Allow-Origin: https://opensky-network.org   time: 1792582321 states: 37
```
Terms, literal:
- adsb.lol docs (`https://www.adsb.lol/docs/open-data/api/`): "license: [ODbL 1.0]"; "the API is available to everyone"; "this API is deprecated, please use re-api instead". Rate-limit header above (4/s, 60/min, 500/day).
- OpenSky REST docs (`openskynetwork.github.io/opensky-api/rest.html`): anonymous — "Only the most recent state vectors are available", "Time resolution is 10 seconds", 400 credits per day; "OpenSky exclusively supports the OAuth2 client credentials flow"; "Basic authentication with username and password is no longer accepted". Terms-of-use page `opensky-network.org/about/terms-of-use`: **HTTP 403 to the fetcher — not read** (commercial-use terms unverified).
- airplanes.live: 403 + "contact us" body — gated.

Findings
- Keyless ADS-B exists but: adsb.lol sends **no ACAO** (OPTIONS 405) → proxy; its v2 API is self-declared **deprecated**; ODbL = attribution + share-alike. OpenSky CORS allows **only its own origin** → proxy; 400 credits/day anonymous. airplanes.live gated. ADS-B shows transponder-broadcasting aircraft only — not a fleet AVL, and firefighting aircraft may be blocked/filtered (EM-C-38). Recorded only.

### 4.5 The search for a published, live California AVL feed — the headline lane's citation

#### AVL-7 · SEARCH — a published, keyless, live CA emergency-vehicle position feed — `absent`

Search API `https://www.arcgis.com/sharing/rest/search?f=json&num=100&q=…` (nine queries below), then layer 0 (or the
first layer) of every hit that is a public Feature Service, has a CA word or a CA-contained extent, **and** an AVL term
in title / snippet / tags / name. 489 unique items → 154 public CA Feature Services → **35 AVL-term candidates, 35
probed** (cap 40 not reached; nothing truncated).
```
### P7 · SEARCH — published, keyless, live vehicle/unit position feeds in California (ArcGIS Online search API)  2026-10-21T16:09:02Z
   q='(AVL OR "vehicle location" OR "vehicle tracking" OR "unit location" OR "last known locations" OR fleet) AND type:"Feature Service" AND access:public AND California'
      total 50 returned 50
   q='(AVL OR "vehicle location" OR "vehicle tracking" OR "unit location" OR "last known locations" OR fleet) AND type:"Feature Service" AND access:public AND ("Los Angeles" OR "San Diego" OR Sacramento)'
      total 31 returned 31
   q='(AVL OR "vehicle location" OR "vehicle tracking") AND type:"Feature Service" AND access:public AND (fire OR ambulance OR EMS OR sheriff OR police)'
      total 83 returned 83
   q='title:"Last Known Locations" AND type:"Feature Service"'
      total 52 returned 52
   q='title:AVL AND type:"Feature Service"'
      total 306 returned 100
   q='tags:AVL AND type:"Feature Service"'
      total 243 returned 100
   q='(snowplow OR "snow plow" OR sweeper OR "street sweeping") AND (tracking OR AVL OR location) AND type:"Feature Service" AND California'
      total 2 returned 2
   q='(Caltrans OR "CAL FIRE" OR "Cal OES") AND (AVL OR vehicle OR fleet OR tracking) AND type:"Feature Service"'
      total 414 returned 100
   q='"location tracking" AND type:"Feature Service" AND California'
      total 5 returned 5
   unique items over all queries: 489
   public Feature Services with a CA word or a CA-contained extent: 154
   ... of which an AVL word in title/snippet/tags/name ((\bavl\b|vehicle|fleet|tracking|tracker|\btracks?\b|last known|unit.?location|\bgps\b|location.?sharing|apparatus|snow ?plow|sweeper)): 35 (cap 40 probed)
   [ 1] ea95cbbf56f54192a11c43001170a515 'Fleet Services' org mXNwDpiENQiMIzRv modified 2026-09-24T21:12:51Z caWord True caExtent True url https://services9.arcgis.com/mXNwDpiENQiMIzRv/arcgis/rest/services/Fleet_Services/FeatureServer
   [ 2] ad7400430abb4cb29b7c8fedd536890c 'Infrastructure Project Point Prod' org 8CpMUd3fdw6aXef7 modified 2026-09-16T17:59:42Z caWord True caExtent True url https://services1.arcgis.com/8CpMUd3fdw6aXef7/arcgis/rest/services/Infrastructure_Project_Point_Prod/FeatureServer
   [ 3] 934224f0175541b38779d7c1da3fc32b 'Fleet Share' org mXNwDpiENQiMIzRv modified 2026-09-02T20:31:21Z caWord True caExtent True url https://services9.arcgis.com/mXNwDpiENQiMIzRv/arcgis/rest/services/Fleet_Share/FeatureServer
   [ 4] 4937eeb59fdb4e56ae75e64688c7f2c0 'Average Transit Speeds by Stop' org (not AGOL-hosted) modified 2026-08-27T18:32:54Z caWord True caExtent True url https://caltrans-gis.dot.ca.gov/arcgis/rest/services/CHrailroad/Speeds_by_Stop_Segments/FeatureServer
   [ 5] 071df783099f4224b7ebb54839eae007 'Average Transit Speeds by Route' org (not AGOL-hosted) modified 2026-08-24T17:02:26Z caWord True caExtent True url https://caltrans-gis.dot.ca.gov/arcgis/rest/services/CHrailroad/Speeds_by_Route_Time_of_Day/FeatureServer
   [ 6] baa3faadb1f84eca807f255dac5da775 'Express_Lanes' org ivgOteCWSY7ZTRyd modified 2026-08-21T18:18:48Z caWord True caExtent True url https://services3.arcgis.com/ivgOteCWSY7ZTRyd/arcgis/rest/services/Express_Lanes/FeatureServer
   [ 7] dfebf11773d04ef3ab393e68dc6db401 'WFTIIC California Initial Attack Incident Locations' org BLN4oKB0N1YSgvY8 modified 2026-08-19T22:25:19Z caWord True caExtent True url https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/WFTIIC_Initial_Attack_Incident_Locations/FeatureServer
   [ 8] f055c85dec2c43f19e3e1132b48dd659 'Medium and Heavy Duty Infrastructure' org bWPjFyq029ChCGur modified 2026-08-12T23:04:27Z caWord True caExtent True url https://services3.arcgis.com/bWPjFyq029ChCGur/arcgis/rest/services/MDHD_Dashboard_ArcGIS_Updated_Nov/FeatureServer
   [ 9] e9cfd2b5601149dbb537a55574d51347 'Commercial Vehicle Enforcement Facilities' org (not AGOL-hosted) modified 2026-08-11T21:23:37Z caWord True caExtent True url https://caltrans-gis.dot.ca.gov/arcgis/rest/services/CHhighway/Vehicle_Enforcement_Facilities/FeatureServer/0
   [10] f42004e4069744d5830e39424225ae59 'Express Lanes' org (not AGOL-hosted) modified 2026-08-11T21:22:37Z caWord True caExtent True url https://caltrans-gis.dot.ca.gov/arcgis/rest/services/CHhighway/Express_Lanes/FeatureServer/0
   [11] aea15307150f4463909d5cc1b8da6232 'High Occupancy Vehicle' org (not AGOL-hosted) modified 2026-08-11T21:11:05Z caWord True caExtent True url https://caltrans-gis.dot.ca.gov/arcgis/rest/services/CHhighway/HOV/FeatureServer/0
   [12] 895a5d92bbb0480c95be7e06e54aeb6f 'Preferred Hotel Program ' org a4GMqC2tQHvYiVtK modified 2026-08-03T16:13:19Z caWord True caExtent False url https://services8.arcgis.com/a4GMqC2tQHvYiVtK/arcgis/rest/services/Travel_Program_Hotels_05062025/FeatureServer
   [13] e78ecbb5536d4aba896184bd3fb656f2 'AVL Signaled Intersection' org F1v0ufATbBQScMtY modified 2026-04-27T18:15:21Z caWord False caExtent True url https://services1.arcgis.com/F1v0ufATbBQScMtY/arcgis/rest/services/AVL_Signaled_Intersection/FeatureServer
   [14] 27efdbb3059647aa863718aa9ce8f386 'TRANSIT AVL' org gSnomI5tqpro2j55 modified 2026-02-16T17:07:32Z caWord False caExtent True url https://services6.arcgis.com/gSnomI5tqpro2j55/arcgis/rest/services/MTS_AVL/FeatureServer
   [15] e86e57b51e314c9cb52a67b366690e61 'AVL Main' org (not AGOL-hosted) modified 2026-02-15T19:47:49Z caWord False caExtent True url https://drpep.sce.com/arcgis_server/rest/services/Hosted/AVL_LOAD_CAP_TOGGLE/FeatureServer/1
   [16] 61eb896390514a6186dcce3ba0368abb 'Private County Operated Chargers view (09/17/24)' org RmCCgQtiZLDCtblq modified 2025-12-23T16:36:09Z caWord True caExtent True url https://services.arcgis.com/RmCCgQtiZLDCtblq/arcgis/rest/services/Private_County_Operated_Chargers_20240917_2_view/FeatureServer
   [17] d9316855c3834df1b3828baf6455a14f 'County Operated Chargers' org RmCCgQtiZLDCtblq modified 2025-12-23T16:34:57Z caWord True caExtent True url https://services.arcgis.com/RmCCgQtiZLDCtblq/arcgis/rest/services/County_Operated_Chargers_20250226/FeatureServer
   [18] 94e9e1ea61584ab2b0e4bb6ca7de2f11 'Private County Operated Chargers view (02/26/25)' org RmCCgQtiZLDCtblq modified 2025-12-23T16:34:42Z caWord True caExtent True url https://services.arcgis.com/RmCCgQtiZLDCtblq/arcgis/rest/services/Private_County_Operated_Chargers_20250226_view/FeatureServer
   [19] 1df8f23115ca404e8aa6ba016817f790 'Methane Emissions Leaks by Zip Code Border' org mJaJSax0KPHoCNB6 modified 2025-10-07T18:07:44Z caWord True caExtent True url https://services2.arcgis.com/mJaJSax0KPHoCNB6/arcgis/rest/services/Zip_Code_Area_Border/FeatureServer
   [20] a799e6a0ebc547b3bdfbd166732e842c 'Methane Emissions Hatching View' org mJaJSax0KPHoCNB6 modified 2025-09-22T22:47:56Z caWord True caExtent True url https://services2.arcgis.com/mJaJSax0KPHoCNB6/arcgis/rest/services/Methane_Emissions_Hatching_view/FeatureServer
   [21] 9c52d8247e8e4695bbe818f760206922 'Methane Emissions' org mJaJSax0KPHoCNB6 modified 2025-09-22T22:47:37Z caWord True caExtent True url https://services2.arcgis.com/mJaJSax0KPHoCNB6/arcgis/rest/services/Methane_Emissions/FeatureServer
   [22] 8439c4e091a2434aafee1cf888b061f0 'City of Sacramento Shared Rideables Opportunity Areas' org 54falWtcpty3V47Z modified 2025-05-29T17:32:15Z caWord True caExtent True url https://services5.arcgis.com/54falWtcpty3V47Z/arcgis/rest/services/Shared_Rideables_Opportunity_Zones/FeatureServer
   [23] 1ff8b8d56a704d02a9840c99d64b80f9 'AB841 Communities' org mJaJSax0KPHoCNB6 modified 2025-02-28T00:53:43Z caWord True caExtent False url https://services2.arcgis.com/mJaJSax0KPHoCNB6/arcgis/rest/services/AB841_Communities/FeatureServer
   [24] 2ec5708ea8ce483cb21c5eeed6eb7aa4 'Fire and Rescue Fleet (August 15, 2024)' org BLN4oKB0N1YSgvY8 modified 2024-11-19T20:00:58Z caWord True caExtent False url https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/Fire_and_Rescue_Fleet_Layer_08152024/FeatureServer
   [25] e40bd107ff4f4e2e8c31e2ce102038c5 'LastKnownTest_VIEW' org ceLnGXX8aWBjc5h0 modified 2024-10-22T16:18:07Z caWord False caExtent True url https://services3.arcgis.com/ceLnGXX8aWBjc5h0/arcgis/rest/services/LastKnownTest_VIEW/FeatureServer
   [26] cb50f5f989f3478fa2877d444b369935 'FireCADJurisdiction' org (not AGOL-hosted) modified 2024-06-25T21:30:30Z caWord False caExtent True url https://utility.arcgis.com/usrsvcs/servers/cb50f5f989f3478fa2877d444b369935/rest/services/FireOperations/FireCADJurisdiction/FeatureServer
   [27] 9dbf17851dda4fde970ecedb378bd1fd 'FireResponseAreas-Outlines' org (not AGOL-hosted) modified 2024-06-25T21:29:47Z caWord False caExtent True url https://utility.arcgis.com/usrsvcs/servers/cb50f5f989f3478fa2877d444b369935/rest/services/FireOperations/FireCADJurisdiction/FeatureServer
   [28] d24533a49dae45338480348dc99c383c 'LA Metro Bus Last Known Locations (public)' org TNoJFjk1LsD45Juj modified 2024-04-12T00:12:37Z caWord False caExtent True url https://services8.arcgis.com/TNoJFjk1LsD45Juj/arcgis/rest/services/LA_Metro_Bus_Last_Known_Locations_(public)/FeatureServer
   [29] f7729735443c4582aeff65032008ba1d 'Last Known Location' org Xis6pmWfNBp6lSFb modified 2023-05-04T13:06:37Z caWord False caExtent True url https://services9.arcgis.com/Xis6pmWfNBp6lSFb/arcgis/rest/services/Last_Known_Location/FeatureServer
   [30] 565954f457e047d1a24951da85ad2403 'First Due 2022' org 0U8EQ1FrumPeIqDb modified 2022-12-16T21:06:08Z caWord True caExtent False url https://services1.arcgis.com/0U8EQ1FrumPeIqDb/arcgis/rest/services/First_Due_2021/FeatureServer
   [31] 86dcbe04ae934c9c84cc01d76e540f42 'CAP Aircraft Status and Locations' org BLN4oKB0N1YSgvY8 modified 2022-08-31T16:11:15Z caWord True caExtent False url https://services9.arcgis.com/U0vgiXgwLpyQDfbW/arcgis/rest/services/CAP_Aircraft_Status_and_Locations/FeatureServer
   [32] 7f8a6a50150544288afee7d1f2ca8387 'CAP Unit Meeting Locations - PRIMARY' org BLN4oKB0N1YSgvY8 modified 2022-08-31T16:08:54Z caWord True caExtent False url https://services9.arcgis.com/U0vgiXgwLpyQDfbW/arcgis/rest/services/CAP_Unit_Meeting_Locations_PRIMARY/FeatureServer
   [33] 2f84d6479d0d4c61adf84d3922529176 'Cal OES Fire Resource AVL' org BLN4oKB0N1YSgvY8 modified 2022-04-08T18:17:46Z caWord True caExtent True url https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/Fire_Rescue_Unit_Location/FeatureServer
   [34] 5ad4f65b41274e03a6a11a40d431c5df 'San Diego Charging Stations' org gFqWrLF7jCTW9q6S modified 2021-12-02T02:03:43Z caWord True caExtent False url https://services1.arcgis.com/gFqWrLF7jCTW9q6S/arcgis/rest/services/San_Diego_Charging_Stations_WFL1/FeatureServer
   [35] ff0caff4d82a49c79a17a4dc898b3bfa 'Animal Rescue Centers in California' org oNj7i3UB9cjxvxwj modified 2019-03-07T00:24:37Z caWord True caExtent False url https://services4.arcgis.com/oNj7i3UB9cjxvxwj/arcgis/rest/services/Animal_Rescue_Centers_in_California/FeatureServer
### P7b · probe layer 0 of each candidate (35)  2026-10-21T16:09:05Z
-- [1] 'Fleet Services' org mXNwDpiENQiMIzRv item ea95cbbf56f54192a11c43001170a515
   url https://services9.arcgis.com/mXNwDpiENQiMIzRv/arcgis/rest/services/Fleet_Services/FeatureServer/0
   layer 0 missing -> service lists [(1, 'Points Of Interest (POI)')]
   using https://services9.arcgis.com/mXNwDpiENQiMIzRv/arcgis/rest/services/Fleet_Services/FeatureServer/1
   name 'Points Of Interest (POI)' | objectIdField 'OBJECTID' | OID-typed ['OBJECTID'] | esriGeometryPoint | sr 102646 | count 3 | ids 3 oidName 'OBJECTID'
   lastEditDate 2026-10-16T20:26:36Z | dataLastEditDate 2026-10-16T20:26:36Z
   no date fields
   fields (14): UpdatedName:String, Class:String, SubtypeID:Integer, Subclass:String, Floor:String, Status:String, ContactInformation:String, FacilityLongName:String, Glo …
   extent 4326 {"xmin": -117.22912780514008, "ymin": 32.8804881970874, "xmax": -117.22139140113157, "ymax": 32.883694755479354, "spatialReference": {"wkid": 4326, "latestWkid": 4326}}
   CORS GET 200 ACAO '*'
-- [2] 'Infrastructure Project Point Prod' org 8CpMUd3fdw6aXef7 item ad7400430abb4cb29b7c8fedd536890c
   url https://services1.arcgis.com/8CpMUd3fdw6aXef7/arcgis/rest/services/Infrastructure_Project_Point_Prod/FeatureServer/0
   name 'Infrastructure_Project_Point_Prod' | objectIdField 'OBJECTID' | OID-typed ['OBJECTID'] | esriGeometryMultipoint | sr 102100 | count 32020 | ids 32020 oidName 'OBJECTID'
   lastEditDate 2026-10-16T22:17:18Z | dataLastEditDate 2026-10-16T22:17:18Z
   newest EstEndDate 3038-06-30T00:00:00Z (age -369512 d 16 h)
   newest EstStartDate 2038-02-15T00:00:00Z (age -4135 d 16 h)
   newest created_date: {"_status": 503, "_raw": "The service is unavailable."}
   newest last_edited_date 2026-10-16T22:17:18Z (age 4 d 17 h)
   fields (42): OBJECTID:OID, GlobalID:GlobalID, ProjectTitle:String, ProjectDescription:String, SB1Funds:Integer, IIJAFunds:Integer, TotalCost:Double, TotalCostText:Stri …
   extent 4326 {"xmin": -124.3483414194383, "ymin": 32.54462944305059, "xmax": -114.30146440958066, "ymax": 42.000283518895884, "spatialReference": {"wkid": 4326, "latestWkid": 4326}}
   CORS GET 200 ACAO '*'
-- [3] 'Fleet Share' org mXNwDpiENQiMIzRv item 934224f0175541b38779d7c1da3fc32b
   url https://services9.arcgis.com/mXNwDpiENQiMIzRv/arcgis/rest/services/Fleet_Share/FeatureServer/0
   layer 0 missing -> service lists [(1, 'Points Of Interest (POI)')]
   using https://services9.arcgis.com/mXNwDpiENQiMIzRv/arcgis/rest/services/Fleet_Share/FeatureServer/1
   name 'Points Of Interest (POI)' | objectIdField 'OBJECTID' | OID-typed ['OBJECTID'] | esriGeometryPoint | sr 102646 | count 2 | ids 2 oidName 'OBJECTID'
   lastEditDate 2026-10-16T20:26:36Z | dataLastEditDate 2026-10-16T20:26:36Z
   no date fields
   fields (12): C3DMarkerID:Double, UpdatedName:String, Class:String, SubtypeID:Integer, Subclass:String, Floor:String, Status:String, FacilityLongName:String, GlobalID:G …
   extent 4326 {"xmin": -117.23523735746137, "ymin": 32.87745518942077, "xmax": -117.22871577444104, "ymax": 32.883529256040916, "spatialReference": {"wkid": 4326, "latestWkid": 4326}}
   CORS GET 200 ACAO '*'
-- [4] 'Average Transit Speeds by Stop' org (not AGOL-hosted) item 4937eeb59fdb4e56ae75e64688c7f2c0
   url https://caltrans-gis.dot.ca.gov/arcgis/rest/services/CHrailroad/Speeds_by_Stop_Segments/FeatureServer/0
   name 'Speeds by Stop Segments' | objectIdField 'OBJECTID' | OID-typed ['OBJECTID'] | esriGeometryPolyline | sr 102100 | count 544016 | ids 544016 oidName 'OBJECTID'
   lastEditDate None | dataLastEditDate None
   no date fields
   fields (18): OBJECTID:OID, shape_id:String, route_id:String, direction_id:Double, segment_id:String, stop_pair_name:String, time_period:String, p50_mph:Double, n_trips …
   extent 4326 {"xmin": -124.22637000002878, "ymin": 32.71984800051911, "xmax": -114.5626229999841, "ymax": 41.95690800022153, "spatialReference": {"wkid": 4326, "latestWkid": 4326}}
   CORS GET 200 ACAO 'http://localhost:8041'
-- [5] 'Average Transit Speeds by Route' org (not AGOL-hosted) item 071df783099f4224b7ebb54839eae007
   url https://caltrans-gis.dot.ca.gov/arcgis/rest/services/CHrailroad/Speeds_by_Route_Time_of_Day/FeatureServer/0
   name 'Speeds by Route Time of Day' | objectIdField 'OBJECTID' | OID-typed ['OBJECTID'] | esriGeometryPolyline | sr 102100 | count 5521 | ids 5521 oidName 'OBJECTID'
   lastEditDate None | dataLastEditDate None
   no date fields
   fields (10): OBJECTID:OID, route_id:String, direction_id:Double, time_period:String, speed_mph:Double, route_name:Double, base64_url:String, district_name:String, agen …
   extent 4326 {"xmin": -124.21828999989951, "ymin": 32.716894999657775, "xmax": -114.5626229999841, "ymax": 41.95690800022153, "spatialReference": {"wkid": 4326, "latestWkid": 4326}}
   CORS GET 200 ACAO 'http://localhost:8041'
-- [6] 'Express_Lanes' org ivgOteCWSY7ZTRyd item baa3faadb1f84eca807f255dac5da775
   url https://services3.arcgis.com/ivgOteCWSY7ZTRyd/arcgis/rest/services/Express_Lanes/FeatureServer/0
   name 'Express_Lanes' | objectIdField 'OBJECTID' | OID-typed ['OBJECTID'] | esriGeometryPolyline | sr 102643 | count 31 | ids 31 oidName 'OBJECTID'
   lastEditDate 2026-08-21T18:18:44Z | dataLastEditDate 2026-08-21T18:18:44Z
   no date fields
   fields (18): OBJECTID:OID, District:String, Route:String, Direction:String, Begin_County:String, Begin_Post_Mile:String, End_County:String, End_Post_Mile:String, Begin …
   extent 4326 {"xmin": -122.41331246447588, "ymin": 32.85973009929826, "xmax": -116.8411532160585, "ymax": 38.01613580226912, "spatialReference": {"wkid": 4326, "latestWkid": 4326}}
   CORS GET 200 ACAO '*'
-- [7] 'WFTIIC California Initial Attack Incident Locations' org BLN4oKB0N1YSgvY8 item dfebf11773d04ef3ab393e68dc6db401
   url https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/WFTIIC_Initial_Attack_Incident_Locations/FeatureServer/0
   name 'WFTIIC_IA_INCIDENTS_V1' | objectIdField 'objectid' | OID-typed ['objectid'] | esriGeometryPoint | sr 102100 | count 175667 | ids 175667 oidName 'objectid'
   lastEditDate 2026-10-21T16:09:08Z | dataLastEditDate 2026-10-21T16:09:08Z
   newest CreatedOnDateTime 2026-10-21T16:01:03Z (age 0 d 0 h)
   newest FireDiscoveryDateTime 2026-10-21T15:58:00Z (age 0 d 0 h)
   newest CreationDate 2026-10-21T16:01:09Z (age 0 d 0 h)
   newest EditDate 2026-10-21T16:09:08Z (age 0 d 0 h)
   fields (20): IrwinID:String, IncidentName:String, InitialLatitude:Double, InitialLongitude:Double, County:String, Agency:String, FireIdentifier:String, CreatedOnDateTi …
   extent 4326 {"xmin": -124.40012984782125, "ymin": 32.543369, "xmax": -114.13976, "ymax": 42.00527799999999, "spatialReference": {"wkid": 4326, "latestWkid": 4326}}
   CORS GET 200 ACAO '*'
-- [8] 'Medium and Heavy Duty Infrastructure' org bWPjFyq029ChCGur item f055c85dec2c43f19e3e1132b48dd659
   url https://services3.arcgis.com/bWPjFyq029ChCGur/arcgis/rest/services/MDHD_Dashboard_ArcGIS_Updated_Nov/FeatureServer/0
   name 'MDHD_Dashboard_ArcGIS_Updated' | objectIdField 'OBJECTID' | OID-typed ['OBJECTID'] | esriGeometryPoint | sr 4326 | count 105 | ids 105 oidName 'OBJECTID'
   lastEditDate 2026-03-11T15:59:44Z | dataLastEditDate 2026-03-11T15:59:44Z
   no date fields
   fields (16): OBJECTID:OID, Charging_or_Hydrogen:String, Charger_or_Dispenser_Count:String, Nozzle_Count:String, Address:String, Latitude:Double, Longitude:Double, Fund …
   extent 4326 {"xmin": -122.73666609999998, "ymin": 32.557383980000054, "xmax": -116.06549599999994, "ymax": 40.50436178000007, "spatialReference": {"wkid": 4326, "latestWkid": 4326}}
   CORS GET 200 ACAO '*'
-- [9] 'Commercial Vehicle Enforcement Facilities' org (not AGOL-hosted) item e9cfd2b5601149dbb537a55574d51347
   url https://caltrans-gis.dot.ca.gov/arcgis/rest/services/CHhighway/Vehicle_Enforcement_Facilities/FeatureServer/0
   name 'Vehicle_Enforcement_Facilites' | objectIdField 'OBJECTID' | OID-typed ['OBJECTID'] | esriGeometryPoint | sr 4326 | count 53 | ids 53 oidName 'OBJECTID'
   lastEditDate None | dataLastEditDate None
   no date fields
   fields (10): OBJECTID:OID, FACILITY_NAME:String, ROUTE:Integer, DIRECTION:String, LOCATION:String, COUNTY:String, POST_MILE:String, DISTRICT:Integer, Latitude:Double,  …
   extent 4326 {"xmin": -124.10771499984979, "ymin": 32.5546250001924, "xmax": -114.7413969995612, "ymax": 41.27075099973193, "spatialReference": {"wkid": 4326, "latestWkid": 4326}}
   CORS GET 200 ACAO 'http://localhost:8041'
-- [10] 'Express Lanes' org (not AGOL-hosted) item f42004e4069744d5830e39424225ae59
   url https://caltrans-gis.dot.ca.gov/arcgis/rest/services/CHhighway/Express_Lanes/FeatureServer/0
   name 'Express_Lanes' | objectIdField 'OBJECTID' | OID-typed ['OBJECTID'] | esriGeometryPolyline | sr 4326 | count 31 | ids 31 oidName 'OBJECTID'
   lastEditDate None | dataLastEditDate None
   no date fields
   fields (18): OBJECTID:OID, District:String, Route:String, Direction:String, Begin_County:String, Begin_Post_Mile:String, End_County:String, End_Post_Mile:String, Begin …
   extent 4326 {"xmin": -122.40353443229493, "ymin": 32.860785355910664, "xmax": -117.06884274921113, "ymax": 38.02077812052732, "spatialReference": {"wkid": 4326, "latestWkid": 4326}}
   CORS GET 200 ACAO 'http://localhost:8041'
-- [11] 'High Occupancy Vehicle' org (not AGOL-hosted) item aea15307150f4463909d5cc1b8da6232
   url https://caltrans-gis.dot.ca.gov/arcgis/rest/services/CHhighway/HOV/FeatureServer/0
   name 'HOV' | objectIdField 'OBJECTID' | OID-typed ['OBJECTID'] | esriGeometryPolyline | sr 4326 | count 124 | ids 124 oidName 'OBJECTID'
   lastEditDate None | dataLastEditDate None
   no date fields
   fields (17): OBJECTID:OID, Route:String, Direction:String, Begin_County:String, Begin_Post_Mile:String, End_County:String, End_Post_Mile:String, Begin_Abs_Post_Mile:St …
   extent 4326 {"xmin": -122.8075089499606, "ymin": 32.54448909325575, "xmax": -116.93823508745854, "ymax": 38.77645513909726, "spatialReference": {"wkid": 4326, "latestWkid": 4326}}
   CORS GET 200 ACAO 'http://localhost:8041'
-- [12] 'Preferred Hotel Program ' org a4GMqC2tQHvYiVtK item 895a5d92bbb0480c95be7e06e54aeb6f
   url https://services8.arcgis.com/a4GMqC2tQHvYiVtK/arcgis/rest/services/Travel_Program_Hotels_05062025/FeatureServer/0
   name 'PrefferedHotel20260731__XYTableToPoint' | objectIdField 'OBJECTID' | OID-typed ['OBJECTID'] | esriGeometryPoint | sr 4326 | count 1100 | ids 1100 oidName 'OBJECTID'
   lastEditDate 2026-08-03T16:13:16Z | dataLastEditDate 2026-08-03T16:13:16Z
   no date fields
   fields (18): OBJECTID:OID, Hotel_Name:String, Street_Address:String, City:String, Zip:Double, County:String, State:String, Status:String, LRA:String, Airport_Transfer: …
   extent 4326 {"xmin": -124.19176999999996, "ymin": 28.33616600000005, "xmax": -71.04220699999996, "ymax": 47.61271300000004, "spatialReference": {"wkid": 4326, "latestWkid": 4326}}
   CORS GET 200 ACAO '*'
-- [13] 'AVL Signaled Intersection' org F1v0ufATbBQScMtY item e78ecbb5536d4aba896184bd3fb656f2
   url https://services1.arcgis.com/F1v0ufATbBQScMtY/arcgis/rest/services/AVL_Signaled_Intersection/FeatureServer/0
   name 'AVL Signaled Intersection' | objectIdField 'OBJECTID' | OID-typed ['OBJECTID'] | esriGeometryPoint | sr 102707 | count 517 | ids 517 oidName 'OBJECTID'
   lastEditDate 2026-04-27T18:15:18Z | dataLastEditDate 2026-04-27T18:15:18Z
   no date fields
   fields (2): OBJECTID:OID, Point_Count:Integer
   extent 4326 {"xmin": -115.65285683482321, "ymin": 35.12217640138214, "xmax": -114.0644091176588, "ymax": 36.8270825849829, "spatialReference": {"wkid": 4326, "latestWkid": 4326}}
   CORS GET 200 ACAO '*'
-- [14] 'TRANSIT AVL' org gSnomI5tqpro2j55 item 27efdbb3059647aa863718aa9ce8f386
   url https://services6.arcgis.com/gSnomI5tqpro2j55/arcgis/rest/services/MTS_AVL/FeatureServer/0
   name 'MTS Live AVL' | objectIdField 'OBJECTID' | OID-typed ['OBJECTID'] | esriGeometryPoint | sr 4326 | count 410 | ids 410 oidName 'OBJECTID'
   lastEditDate 2026-10-21T16:10:27Z | dataLastEditDate 2026-10-21T16:10:27Z
   newest gps_timestamp 2026-10-21T16:09:08Z (age 0 d 0 h)
   newest update_time 2026-10-21T16:10:19Z (age 0 d 0 h)
   newest next_stop_eta 2026-10-21T16:43:00Z (age -1 d 23 h)
   fields (20): OBJECTID:OID, vehicle_id:String, route_id:String, route_name:String, route_long_name:String, route_color:String, trip_id:String, headsign:String, directio …
   extent 4326 {"xmin": -117.27404022216797, "ymin": 32.54287338256836, "xmax": -116.70587158203125, "ymax": 33.118282318115234, "spatialReference": {"wkid": 4326, "latestWkid": 4326}}
   CORS GET 200 ACAO '*'
-- [15] 'AVL Main' org (not AGOL-hosted) item e86e57b51e314c9cb52a67b366690e61
   url https://drpep.sce.com/arcgis_server/rest/services/Hosted/AVL_LOAD_CAP_TOGGLE/FeatureServer/1
   META {"_status": null, "_raw": "<URLError: <urlopen error [Errno 11002] getaddrinfo failed>>"}
-- [16] 'Private County Operated Chargers view (09/17/24)' org RmCCgQtiZLDCtblq item 61eb896390514a6186dcce3ba0368abb
   url https://services.arcgis.com/RmCCgQtiZLDCtblq/arcgis/rest/services/Private_County_Operated_Chargers_20240917_2_view/FeatureServer/0
   name 'County_Operated_Chargers_20240917' | objectIdField 'ObjectID' | OID-typed ['ObjectID'] | esriGeometryPoint | sr 102645 | count 45 | ids 45 oidName 'ObjectID'
   lastEditDate 2024-09-18T07:03:48Z | dataLastEditDate 2024-09-18T07:03:42Z
   no date fields
   fields (27): ObjectID:OID, Address:String, Access:String, Availability:String, BIS_Number:String, DCFC_Ports:Integer, Effective_Date:String, Facility_Type:String, Manu …
   extent 4326 {"xmin": -118.71968442975827, "ymin": 33.84934728972392, "xmax": -117.78505936942594, "ymax": 34.69920780788424, "spatialReference": {"wkid": 4326, "latestWkid": 4326}}
   CORS GET 200 ACAO '*'
-- [17] 'County Operated Chargers' org RmCCgQtiZLDCtblq item d9316855c3834df1b3828baf6455a14f
   url https://services.arcgis.com/RmCCgQtiZLDCtblq/arcgis/rest/services/County_Operated_Chargers_20250226/FeatureServer/0
   name 'EV_Chargers' | objectIdField 'OBJECTID' | OID-typed ['OBJECTID'] | esriGeometryPoint | sr 102645 | count 141 | ids 141 oidName 'OBJECTID'
   lastEditDate 2025-10-30T06:17:42Z | dataLastEditDate 2025-10-30T06:17:42Z
   no date fields
   fields (45): OBJECTID:OID, Site_Name:String, Address:String, City:String, Zip_Code:Integer, Latitude:Double, Longitude:Double, SD:Integer, DAC__Yes__No__Next_To___with …
   extent 4326 {"xmin": -118.84362921327441, "ymin": 33.78345553055793, "xmax": -117.78551377969124, "ymax": 34.70518074313745, "spatialReference": {"wkid": 4326, "latestWkid": 4326}}
   CORS GET 200 ACAO '*'
-- [18] 'Private County Operated Chargers view (02/26/25)' org RmCCgQtiZLDCtblq item 94e9e1ea61584ab2b0e4bb6ca7de2f11
   url https://services.arcgis.com/RmCCgQtiZLDCtblq/arcgis/rest/services/Private_County_Operated_Chargers_20250226_view/FeatureServer/0
   name 'County_Operated_Chargers_20250226' | objectIdField 'ObjectID' | OID-typed ['ObjectID'] | esriGeometryPoint | sr 102645 | count {'error': {'code': 400, 'message': '', 'details': ['Unable to perform query. Please check your parameters.']}} | ids 0 oidName None
   lastEditDate 2025-10-30T06:17:42Z | dataLastEditDate 2025-10-30T06:17:42Z
   no date fields
   fields (11): ObjectID:OID, Site_Name:String, Address:String, City:String, Zip_Code:Integer, Latitude:Double, Longitude:Double, L2_Port_Count:Integer, DCFC_Port_Count:I …
   extent 4326 {"error": {"code": 400, "message": "", "details": ["Unable to perform query. Please check your parameters."]}}
   CORS GET 200 ACAO '*'
-- [19] 'Methane Emissions Leaks by Zip Code Border' org mJaJSax0KPHoCNB6 item 1df8f23115ca404e8aa6ba016817f790
   url https://services2.arcgis.com/mJaJSax0KPHoCNB6/arcgis/rest/services/Zip_Code_Area_Border/FeatureServer/0
   layer 0 missing -> service lists [(1, 'Zip_Code_Border')]
   using https://services2.arcgis.com/mJaJSax0KPHoCNB6/arcgis/rest/services/Zip_Code_Area_Border/FeatureServer/1
   name 'Zip_Code_Border' | objectIdField 'OBJECTID' | OID-typed ['OBJECTID'] | esriGeometryPolygon | sr 102100 | count 591 | ids 591 oidName 'OBJECTID'
   lastEditDate 2025-10-07T20:09:38Z | dataLastEditDate 2025-10-07T20:09:38Z
   no date fields
   fields (26): OBJECTID:OID, ZIP_CODE:String, PO_NAME:String, Emissions_Mcf_2018:Double, F_Surveyed_2018:Double, Emissions_Mcf_2019:Double, F_Surveyed_2019:Double, Emiss …
   extent 4326 {"xmin": -124.31266799988076, "ymin": 34.07257840020365, "xmax": -114.64498509969066, "ymax": 41.64732200037689, "spatialReference": {"wkid": 4326, "latestWkid": 4326}}
   CORS GET 200 ACAO '*'
-- [20] 'Methane Emissions Hatching View' org mJaJSax0KPHoCNB6 item a799e6a0ebc547b3bdfbd166732e842c
   url https://services2.arcgis.com/mJaJSax0KPHoCNB6/arcgis/rest/services/Methane_Emissions_Hatching_view/FeatureServer/0
   name 'Methane_Emissions' | objectIdField 'OBJECTID' | OID-typed ['OBJECTID'] | esriGeometryPolygon | sr 102100 | count 7678 | ids 7678 oidName 'OBJECTID'
   lastEditDate 2026-03-10T23:34:04Z | dataLastEditDate 2026-03-10T23:34:04Z
   no date fields
   fields (8): OBJECTID:OID, ZIP_CODE:String, PO_NAME:String, Emissions_Year:String, Emissions_McfYr:Double, PctSurveyed:Double, Shape__Area:Double, Shape__Length:Double
   extent 4326 {"xmin": -124.31266799988076, "ymin": 34.07257840020365, "xmax": -114.64498509969066, "ymax": 41.64732200037689, "spatialReference": {"wkid": 4326, "latestWkid": 4326}}
   CORS GET 200 ACAO '*'
-- [21] 'Methane Emissions' org mJaJSax0KPHoCNB6 item 9c52d8247e8e4695bbe818f760206922
   url https://services2.arcgis.com/mJaJSax0KPHoCNB6/arcgis/rest/services/Methane_Emissions/FeatureServer/0
   name 'Methane_Emissions' | objectIdField 'OBJECTID' | OID-typed ['OBJECTID'] | esriGeometryPolygon | sr 102100 | count 7678 | ids 7678 oidName 'OBJECTID'
   lastEditDate 2026-03-10T23:34:04Z | dataLastEditDate 2025-10-07T17:55:42Z
   no date fields
   fields (8): OBJECTID:OID, ZIP_CODE:String, PO_NAME:String, Emissions_Year:String, Emissions_McfYr:Double, PctSurveyed:Double, Shape__Area:Double, Shape__Length:Double
   extent 4326 {"xmin": -124.31266799988076, "ymin": 34.07257840020365, "xmax": -114.64498509969066, "ymax": 41.64732200037689, "spatialReference": {"wkid": 4326, "latestWkid": 4326}}
   CORS GET 200 ACAO '*'
-- [22] 'City of Sacramento Shared Rideables Opportunity Areas' org 54falWtcpty3V47Z item 8439c4e091a2434aafee1cf888b061f0
   url https://services5.arcgis.com/54falWtcpty3V47Z/arcgis/rest/services/Shared_Rideables_Opportunity_Zones/FeatureServer/0
   name 'Opportunity Areas (Manual)' | objectIdField 'OBJECTID_1' | OID-typed ['OBJECTID_1'] | esriGeometryPolygon | sr 102642 | count 135 | ids 135 oidName 'OBJECTID_1'
   lastEditDate 2025-05-29T17:32:42Z | dataLastEditDate 2025-05-29T17:32:42Z
   no date fields
   fields (15): OBJECTID_1:OID, OBJECTID:Integer, STATEFP10:String, COUNTYFP10:String, TRACTCE10:String, BLKGRPCE10:String, GEOID10:String, Minority:SmallInteger, Poverty …
   extent 4326 {"xmin": -121.55060454357542, "ymin": 38.43744013502874, "xmax": -121.36780003504654, "ymax": 38.68558056224298, "spatialReference": {"wkid": 4326, "latestWkid": 4326}}
   CORS GET 200 ACAO '*'
-- [23] 'AB841 Communities' org mJaJSax0KPHoCNB6 item 1ff8b8d56a704d02a9840c99d64b80f9
   url https://services2.arcgis.com/mJaJSax0KPHoCNB6/arcgis/rest/services/AB841_Communities/FeatureServer/0
   name 'AB841 Communities' | objectIdField 'OBJECTID' | OID-typed ['OBJECTID'] | esriGeometryPolygon | sr 26910 | count 167 | ids 167 oidName 'OBJECTID'
   lastEditDate 2025-02-05T21:36:11Z | dataLastEditDate 2025-02-05T21:36:11Z
   newest PGE_UPDATED 2025-02-01T00:00:00Z (age 627 d 16 h)
   fields (6): OBJECTID:OID, PGE_CONTACT:String, PGE_UPDATED:Date, DATA_SOURCE:String, Shape__Area:Double, Shape__Length:Double
   extent 4326 {"xmin": -124.44967982107883, "ymin": 32.37961822560482, "xmax": -113.19149348927488, "ymax": 42.025039147232356, "spatialReference": {"wkid": 4326, "latestWkid": 4326}}
   CORS GET 200 ACAO '*'
-- [24] 'Fire and Rescue Fleet (August 15, 2024)' org BLN4oKB0N1YSgvY8 item 2ec5708ea8ce483cb21c5eeed6eb7aa4
   url https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/Fire_and_Rescue_Fleet_Layer_08152024/FeatureServer/0
   layer 0 missing -> service lists [(4, 'ATT_Fleet_Complete_AVL_081524')]
   using https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/Fire_and_Rescue_Fleet_Layer_08152024/FeatureServer/4
   name 'ATT_Fleet_Complete_AVL_081524' | objectIdField 'OBJECTID' | OID-typed ['OBJECTID'] | esriGeometryPoint | sr 4326 | count 380 | ids 380 oidName 'OBJECTID'
   lastEditDate 2024-08-21T21:45:22Z | dataLastEditDate 2024-08-21T21:45:22Z
   newest Position_TimeStamp 2024-08-16T15:58:00Z (age 796 d 0 h)
   fields (46): OBJECTID:OID, F_creation_instance:Integer, F_response_body:String, F_http_status_code:String, json_type:String, json_index:Integer, DeviceID:String, Statu …
   extent 4326 {"xmin": -124.16813700009493, "ymin": 0, "xmax": 0, "ymax": 42.543300000161146, "spatialReference": {"wkid": 4326, "latestWkid": 4326}}
   CORS GET 200 ACAO '*'
-- [25] 'LastKnownTest_VIEW' org ceLnGXX8aWBjc5h0 item e40bd107ff4f4e2e8c31e2ce102038c5
   url https://services3.arcgis.com/ceLnGXX8aWBjc5h0/arcgis/rest/services/LastKnownTest_VIEW/FeatureServer/0
   name 'Last Known Locations' | objectIdField 'objectid' | OID-typed ['objectid'] | esriGeometryPoint | sr 4326 | count 0 | ids 0 oidName 'objectid'
   lastEditDate 2024-10-22T16:17:24Z | dataLastEditDate 2024-10-22T16:17:24Z
   newest esrignss_fixdatetime: {"objectIdFieldName": "objectid", "uniqueIdField": {"name": "objectid", "isSystemMaintained": true}, "globalIdFieldName": "globalid", "features": []}
   newest location_timestamp: {"objectIdFieldName": "objectid", "uniqueIdField": {"name": "objectid", "isSystemMaintained": true}, "globalIdFieldName": "globalid", "features": []}
   newest created_date: {"objectIdFieldName": "objectid", "uniqueIdField": {"name": "objectid", "isSystemMaintained": true}, "globalIdFieldName": "globalid", "features": []}
   newest last_edited_date: {"objectIdFieldName": "objectid", "uniqueIdField": {"name": "objectid", "isSystemMaintained": true}, "globalIdFieldName": "globalid", "features": []}
   fields (46): objectid:OID, globalid:GlobalID, activity:Integer, altitude:Double, app_id:String, battery_percentage:Double, battery_state:Integer, course:Double, device …
   extent 4326 null
   CORS GET 200 ACAO '*'
-- [26] 'FireCADJurisdiction' org (not AGOL-hosted) item cb50f5f989f3478fa2877d444b369935
   url https://utility.arcgis.com/usrsvcs/servers/cb50f5f989f3478fa2877d444b369935/rest/services/FireOperations/FireCADJurisdiction/FeatureServer/0
   name 'FireStation' | objectIdField 'OBJECTID' | OID-typed ['OBJECTID'] | esriGeometryPoint | sr 102100 | count 7 | ids 7 oidName 'OBJECTID'
   lastEditDate None | dataLastEditDate None
   newest created_date: {"objectIdFieldName": "OBJECTID", "globalIdFieldName": "GlobalID", "geometryType": "esriGeometryPoint", "spatialReference": {"wkid": 102100, "latestWk
   newest last_edited_date: {"objectIdFieldName": "OBJECTID", "globalIdFieldName": "GlobalID", "geometryType": "esriGeometryPoint", "spatialReference": {"wkid": 102100, "latestWk
   fields (17): OBJECTID:OID, FACILITYID:String, NAME:String, OWNER:String, OWNTYPE:String, FULLADDR:String, AGENCYURL:String, OPERDAYS:String, OPERHOURS:String, CONTACT: …
   extent 4326 {"xmin": -117.33988884101849, "ymin": 33.094347498470924, "xmax": -117.22587123291959, "ymax": 33.16428846315781, "spatialReference": {"wkid": 4326, "latestWkid": 4326}}
   CORS GET 200 ACAO 'http://localhost:8041'
-- [27] 'FireResponseAreas-Outlines' org (not AGOL-hosted) item 9dbf17851dda4fde970ecedb378bd1fd
   url https://utility.arcgis.com/usrsvcs/servers/cb50f5f989f3478fa2877d444b369935/rest/services/FireOperations/FireCADJurisdiction/FeatureServer/0
   name 'FireStation' | objectIdField 'OBJECTID' | OID-typed ['OBJECTID'] | esriGeometryPoint | sr 102100 | count 7 | ids 7 oidName 'OBJECTID'
   lastEditDate None | dataLastEditDate None
   newest created_date: {"objectIdFieldName": "OBJECTID", "globalIdFieldName": "GlobalID", "geometryType": "esriGeometryPoint", "spatialReference": {"wkid": 102100, "latestWk
   newest last_edited_date: {"objectIdFieldName": "OBJECTID", "globalIdFieldName": "GlobalID", "geometryType": "esriGeometryPoint", "spatialReference": {"wkid": 102100, "latestWk
   fields (17): OBJECTID:OID, FACILITYID:String, NAME:String, OWNER:String, OWNTYPE:String, FULLADDR:String, AGENCYURL:String, OPERDAYS:String, OPERHOURS:String, CONTACT: …
   extent 4326 {"xmin": -117.33988884101849, "ymin": 33.094347498470924, "xmax": -117.22587123291959, "ymax": 33.16428846315781, "spatialReference": {"wkid": 4326, "latestWkid": 4326}}
   CORS GET 200 ACAO 'http://localhost:8041'
-- [28] 'LA Metro Bus Last Known Locations (public)' org TNoJFjk1LsD45Juj item d24533a49dae45338480348dc99c383c
   url https://services8.arcgis.com/TNoJFjk1LsD45Juj/arcgis/rest/services/LA_Metro_Bus_Last_Known_Locations_(public)/FeatureServer/0
   name 'LA_Metro_Bus_Last_Known_Locations_(public)' | objectIdField 'objectid' | OID-typed ['objectid'] | esriGeometryPoint | sr 4326 | count 1989 | ids 1989 oidName 'objectid'
   lastEditDate 2024-04-15T20:38:37Z | dataLastEditDate 2024-04-15T20:38:37Z
   newest vehicle_timestamp 2024-04-15T20:34:56Z (age 918 d 19 h)
   fields (16): id:String, vehicle_trip_tripId:String, vehicle_trip_startDate:String, vehicle_trip_routeId:String, vehicle_position_latitude:Double, vehicle_position_long …
   extent 4326 {"xmin": -118.861046, "ymin": 33.707317, "xmax": -117.491234, "ymax": 34.326015, "spatialReference": {"wkid": 4326, "latestWkid": 4326}}
   CORS GET 200 ACAO '*'
-- [29] 'Last Known Location' org Xis6pmWfNBp6lSFb item f7729735443c4582aeff65032008ba1d
   url https://services9.arcgis.com/Xis6pmWfNBp6lSFb/arcgis/rest/services/Last_Known_Location/FeatureServer/0
   layer 0 missing -> service lists [(7, 'Last Known Location')]
   using https://services9.arcgis.com/Xis6pmWfNBp6lSFb/arcgis/rest/services/Last_Known_Location/FeatureServer/7
   name 'Last Known Location' | objectIdField 'OBJECTID' | OID-typed ['OBJECTID'] | esriGeometryPoint | sr 102100 | count 1 | ids 1 oidName 'OBJECTID'
   lastEditDate 2023-05-04T13:05:08Z | dataLastEditDate 2023-05-04T13:05:08Z
   no date fields
   fields (1): OBJECTID:OID
   extent 4326 {"xmin": -122.42824048056474, "ymin": 37.8608495322187, "xmax": -122.42823558343521, "ymax": 37.86085082578142, "spatialReference": {"wkid": 4326, "latestWkid": 4326}}
   CORS GET 200 ACAO '*'
-- [30] 'First Due 2022' org 0U8EQ1FrumPeIqDb item 565954f457e047d1a24951da85ad2403
   url https://services1.arcgis.com/0U8EQ1FrumPeIqDb/arcgis/rest/services/First_Due_2021/FeatureServer/0
   META {"_status": 503, "_raw": "The service is unavailable."}
-- [31] 'CAP Aircraft Status and Locations' org BLN4oKB0N1YSgvY8 item 86dcbe04ae934c9c84cc01d76e540f42
   url https://services9.arcgis.com/U0vgiXgwLpyQDfbW/arcgis/rest/services/CAP_Aircraft_Status_and_Locations/FeatureServer/0
   name 'CAP_Aircraft_Status_and_Locations' | objectIdField 'ObjectId' | OID-typed ['ObjectId'] | esriGeometryPoint | sr 102100 | count 422 | ids 422 oidName 'ObjectId'
   lastEditDate 2026-10-21T01:13:17Z | dataLastEditDate 2026-10-21T01:13:17Z
   newest CreationDate: {"objectIdFieldName": "ObjectId", "uniqueIdField": {"name": "ObjectId", "isSystemMaintained": true}, "globalIdFieldName": "", "features": []}
   newest EditDate: {"objectIdFieldName": "ObjectId", "uniqueIdField": {"name": "ObjectId", "isSystemMaintained": true}, "globalIdFieldName": "", "features": []}
   fields (19): TailNo:String, YearMnf:Integer, Make:String, Model:String, SerialNumber:String, AircraftStatus:String, MissionStatus:String, LimitationStatus:String, Unit …
   extent 4326 {"xmin": -158.197, "ymin": 18.456800000000015, "xmax": -66.0985, "ymax": 64.8151, "spatialReference": {"wkid": 4326, "latestWkid": 4326}}
   CORS GET 200 ACAO '*'
-- [32] 'CAP Unit Meeting Locations - PRIMARY' org BLN4oKB0N1YSgvY8 item 7f8a6a50150544288afee7d1f2ca8387
   url https://services9.arcgis.com/U0vgiXgwLpyQDfbW/arcgis/rest/services/CAP_Unit_Meeting_Locations_PRIMARY/FeatureServer/0
   layer 0 missing -> service lists []
   META {"error": {"code": 400, "message": "Invalid URL", "details": ["Invalid URL"]}}
-- [33] 'Cal OES Fire Resource AVL' org BLN4oKB0N1YSgvY8 item 2f84d6479d0d4c61adf84d3922529176
   url https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/Fire_Rescue_Unit_Location/FeatureServer/0
   name 'Cal OES Fire Resource AVL' | objectIdField 'ObjectId' | OID-typed ['ObjectId'] | esriGeometryPoint | sr 102100 | count 258 | ids 258 oidName 'ObjectId'
   lastEditDate 2022-04-08T18:17:44Z | dataLastEditDate 2022-04-08T18:17:44Z
   no date fields
   fields (8): UNIT__:String, OES_ID__:String, ASSIGNEE:String, REG:String, OP_AREA:String, LOCATION:String, Type:String, ObjectId:OID
   extent 4326 {"xmin": -122.81636903181123, "ymin": 32.63154002012114, "xmax": -115.99425286070594, "ymax": 41.19758305234745, "spatialReference": {"wkid": 4326, "latestWkid": 4326}}
   CORS GET 200 ACAO '*'
-- [34] 'San Diego Charging Stations' org gFqWrLF7jCTW9q6S item 5ad4f65b41274e03a6a11a40d431c5df
   url https://services1.arcgis.com/gFqWrLF7jCTW9q6S/arcgis/rest/services/San_Diego_Charging_Stations_WFL1/FeatureServer/0
   name 'San Diego Gas Stations' | objectIdField 'OBJECTID' | OID-typed ['OBJECTID'] | esriGeometryPoint | sr 102100 | count 1105 | ids 1105 oidName 'OBJECTID'
   lastEditDate 2021-12-02T01:59:08Z | dataLastEditDate 2021-12-02T01:59:08Z
   no date fields
   fields (36): OBJECTID:OID, FID_GAS_STATIONS:Integer, LICENSE_NU:String, BUSINESS_N:String, ADDRESS_LI:String, CITY:String, ZIP:String, DEVICE_TYP:String, NUMBER_OF_:Do …
   extent 4326 {"xmin": -117.3923050800819, "ymin": 32.548516939271785, "xmax": -116.16456207574302, "ymax": 33.41825727367607, "spatialReference": {"wkid": 4326, "latestWkid": 4326}}
   CORS GET 200 ACAO '*'
-- [35] 'Animal Rescue Centers in California' org oNj7i3UB9cjxvxwj item ff0caff4d82a49c79a17a4dc898b3bfa
   url https://services4.arcgis.com/oNj7i3UB9cjxvxwj/arcgis/rest/services/Animal_Rescue_Centers_in_California/FeatureServer/0
   name 'Animal Rescue centers, CA' | objectIdField 'OBJECTID' | OID-typed ['OBJECTID'] | esriGeometryPoint | sr 102100 | count 7 | ids 7 oidName 'OBJECTID'
   lastEditDate 2020-06-20T13:55:24Z | dataLastEditDate 2020-06-20T13:55:24Z
   newest CreationDate 2019-03-07T00:46:10Z (age 2785 d 15 h)
   newest EditDate 2019-03-07T00:47:48Z (age 2785 d 15 h)
   fields (11): OBJECTID:OID, Accuracy:Double, GlobalID:GlobalID, CreationDate:Date, Creator:String, EditDate:Date, Editor:String, NameOfAnimalCenter:String, Rating:Strin …
   extent 4326 {"xmin": -119.77463367187501, "ymin": 33.01965273788189, "xmax": -117.202017116394, "ymax": 36.741158626463346, "spatialReference": {"wkid": 4326, "latestWkid": 4326}}
   CORS GET 200 ACAO '*'
```
The finds, probed in full:
```
### P7d · Cal OES WFTIIC California Initial Attack Incident Locations /0 — full probe (found by the P7 search)  2026-10-21T16:13:11Z
   P7d: name 'WFTIIC_IA_INCIDENTS_V1' | type 'Feature Layer' | objectIdField 'objectid' | OID-typed ['objectid'] | esriGeometryPoint | maxRecordCount 10000 | capabilities Query | sr {"wkid": 102100, "latestWkid": 3857}
   editingInfo lastEditDate 2026-10-21T16:13:09Z | dataLastEditDate 2026-10-21T16:13:09Z | schemaLastEditDate 2026-05-09T16:05:50Z | serviceItemId 'dfebf11773d04ef3ab393e68dc6db401'
   fields (20): IrwinID:String, IncidentName:String, InitialLatitude:Double, InitialLongitude:Double, County:String, Agency:String, FireIdentifier:String, CreatedOnDateTime:Date, DataSource:String, IncidentNumber:String, FireDiscoveryDateTime:Date, PulsepointID:Double, UNIT:String, UNITCODE:String, REGION:String, FireMAR:String, objectid:OID, globalid:GlobalID, CreationDate:Date, EditDate:Date
   fields with a domain: NONE
   count where '1=1': 175667 | returnIdsOnly len 175667 objectIdFieldName 'objectid'
   page (resultRecordCount=5000, no geom): 5000 exceededTransferLimit True
   populated: IrwinID 60419/175667 · IncidentName 172348/175667 · County 175667/175667 · Agency 60375/175667 · FireIdentifier 175667/175667 · CreatedOnDateTime 175667/175667 · DataSource 175667/175667 · IncidentNumber 60419/175667 · FireDiscoveryDateTime 175667/175667 · PulsepointID 41855/175667 · UNIT 175667/175667 · UNITCODE 175667/175667 · REGION 175667/175667 · FireMAR 175667/175667
   oldest CreatedOnDateTime 2025-01-08T06:12:00Z | newest 2026-10-21T16:01:18Z
   discovered last 24 h: where FireDiscoveryDateTime >= TIMESTAMP '2026-10-20 16:13:46' -> 118
   discovered last 7 d: where FireDiscoveryDateTime >= TIMESTAMP '2026-10-14 16:13:46' -> 1357
   discovered last 365 d: where FireDiscoveryDateTime >= TIMESTAMP '2025-10-21 16:13:46' -> 87263
   group DataSource (last 7 d): [('CHP', 527), ('PulsePoint', 486), ('IRWIN', 238), ('NOAA NGFS', 106)]
   group Agency (last 7 d, top 12 of 9): [('CAL FIRE', 102), ('C&L', 81), ('USFS', 40), ('BLM', 9), ('NPS', 3), ('TRIBE', 1), ('USFWS', 1), ('INTER', 1), (None, 0)]
   group REGION (last 7 d): [('Southern', 1008), ('Northern', 349)]
   group DataSource (all): [('CHP', 65162), ('IRWIN', 60419), ('PulsePoint', 41855), ('NOAA NGFS', 8231)]
   newest row {"objectid": 300870, "IrwinID": null, "IncidentName": null, "County": "Fresno County", "Agency": null, "FireDiscoveryDateTime": "2026-10-21T16:01:18Z", "CreatedOnDateTime": "2026-10-21T16:01:18Z", "DataSource": "NOAA NGFS", "UNIT": "Fresno-Kings Unit", "REGION": "Southern", "PulsepointID": null} x -118.98362 y 36.75424
   newest row {"objectid": 301513, "IrwinID": null, "IncidentName": "PulsePoint-Reported Fire", "County": "Los Angeles", "Agency": null, "FireDiscoveryDateTime": "2026-10-21T15:58:00Z", "CreatedOnDateTime": "2026-10-21T16:01:03Z", "DataSource": "PulsePoint", "UNIT": "Los Angeles County", "REGION": "Southern", "PulsepointID": 2592072913} x -118.29187 y 33.91635
   newest row {"objectid": 301512, "IrwinID": null, "IncidentName": "PulsePoint-Reported Fire", "County": "Marin", "Agency": null, "FireDiscoveryDateTime": "2026-10-21T15:55:00Z", "CreatedOnDateTime": "2026-10-21T15:56:44Z", "DataSource": "PulsePoint", "UNIT": "Marin County", "REGION": "Northern", "PulsepointID": 2592070017} x -122.51893 y 37.97034
   newest row {"objectid": 301511, "IrwinID": "6c2f5112-209b-49ec-8154-02ff4d8e32a2", "IncidentName": "PARK PILE RX", "County": "Tulare", "Agency": "INTER", "FireDiscoveryDateTime": "2026-10-21T15:11:19Z", "CreatedOnDateTime": "2026-10-21T15:13:16Z", "DataSource": "IRWIN", "UNIT": "Tulare Unit", "REGION": "Southern", "PulsepointID": null} x -118.83200 y 36.62958
   newest row {"objectid": 301510, "IrwinID": null, "IncidentName": "PulsePoint-Reported Fire", "County": "Los Angeles", "Agency": null, "FireDiscoveryDateTime": "2026-10-21T14:14:00Z", "CreatedOnDateTime": "2026-10-21T14:17:01Z", "DataSource": "PulsePoint", "UNIT": "Los Angeles County", "REGION": "Southern", "PulsepointID": 2592011465} x -118.08258 y 33.90221
   extent 4326 (all): {"xmin": -124.40012984782125, "ymin": 32.543369, "xmax": -114.13976, "ymax": 42.00527799999999, "spatialReference": {"wkid": 4326, "latestWkid": 4326}}
   extent 4326 (last 7 d): {"xmin": -124.1795938427816, "ymin": 32.57461476008051, "xmax": -114.61245799999999, "ymax": 42.00102978746735, "spatialReference": {"wkid": 4326, "latestWkid": 4326}}
   empty-state where 1=0: {"objectIdFieldName": "objectid", "uniqueIdField": {"name": "objectid", "isSystemMaintained": true}, "globalIdFieldName": "globalid", "features": []}
   CORS GET 200 ACAO '*' ACAC 'true' Last-Modified 'Wed, 21 Oct 2026 16:13:09 GMT' ETag '99997953' Cache-Control 'public, max-age=120, s-maxage=120'
   CORS OPTIONS 200 ACAO '*' methods None headers 'Content-Type, Authorization, X-Esri-Authorization'
   item dfebf11773d04ef3ab393e68dc6db401 title 'WFTIIC California Initial Attack Incident Locations' owner WFTIIC_DM orgId 'BLN4oKB0N1YSgvY8' access 'public' modified 2026-08-19T22:25:19Z
   licenseInfo ' This data is provided for informational purposes only.  It may not be completely accurate or up-to-the-minute due to the rapidly changing nature of wildfire situations.  Always consult official sources for the latest information and guidance during a wildfire event. '
   accessInformation 'IRWIN, PulsePoint, CHP'
   description (1235 chars): ' Overview This feature service provides public point locations for recently reported wildland fire incidents across California. It combines incident reports from IRWIN , PulsePoint , NOAA NGFS Sattelite Detections and California Highway Patrol computer aided dispatch alerts to support timely situational awareness and wildfire monitoring. It is updated every minute. Feature Layer WFTIIC_IA_INCIDENTS_V1 : Point incident records for California wildland fire activity, including incident identity, reported location, discovery and creation timing, source attribution, agency and unit information, and mutual aid region context. Geographic Coverage The service covers California and supports statewide monitoring of reported wildfire incident locations. Use Cases Wildfire situational awareness and operational monitoring Public information displays for recent incident locations Incident tracking by '
   snippet 'Public point locations for recently reported California wildland fire incidents. Data is sourced from IRWIN, PulsePoint, NOAA NGFS and California Highway Patrol alerts.'
   sibling WFTIIC_IA_INCIDENTS_V1_PublicView_2/0: name 'WFTIIC_IA_INCIDENTS_V1' OID 'objectid' count 119 lastEditDate 2026-10-21T16:14:08Z
   sibling WFTIIC_IA_Incidents_Past_Year_Public_View/0: name 'WFTIIC_IA_INCIDENTS_V1' OID 'objectid' count 1078 lastEditDate 2026-10-21T16:14:08Z
### P7e · WFTIIC IA (discovered last 7 d) IrwinID vs WFIGS CA IrwinID  2026-10-21T16:14:27Z
   IA last-7-d rows 1357 with IrwinID 238 | WFIGS CA IrwinIDs 91 | in both 55 | IA-only 183 | WFIGS-only 36
   IrwinID raw form IA None vs WFIGS '{8206BF50-90EF-4111-95A8-1E48A6C73BB5}'
### P7f · liveness t0 — WFTIIC IA + MTS AVL  2026-10-21T16:14:38Z
   t0 2026-10-21T16:14:40Z IA count 175667 | created last 24 h (CreatedOnDateTime >= TIMESTAMP '2026-10-20 16:14:40') 119 | lastEditDate 2026-10-21T16:13:09Z | newest CreatedOnDateTime 2026-10-21T16:01:18Z | newest EditDate 2026-10-21T16:14:08Z
   t0 2026-10-21T16:14:42Z MTS count 407 | lastEditDate 2026-10-21T16:14:27Z | newest gps_timestamp 2026-10-21T16:13:44Z | oldest gps_timestamp 2026-10-21T16:04:30Z
### P7f · liveness t1 — WFTIIC IA + MTS AVL  2026-10-21T16:25:05Z
   t1 2026-10-21T16:25:10Z IA count 175668 | created last 24 h (CreatedOnDateTime >= TIMESTAMP '2026-10-20 16:25:10') 120 | lastEditDate 2026-10-21T16:24:09Z | newest CreatedOnDateTime 2026-10-21T16:17:34Z | newest EditDate 2026-10-21T16:24:09Z
   t1 2026-10-21T16:25:14Z MTS count 405 | lastEditDate 2026-10-21T16:25:02Z | newest gps_timestamp 2026-10-21T16:24:42Z | oldest gps_timestamp 2026-10-21T16:15:38Z
```
Transit and aircraft-status candidates:
```
### P7g · San Diego MTS 'MTS Live AVL' /0 — transit AVL (considered, not bound)  2026-10-21T16:14:29Z
   P7g: name 'MTS Live AVL' | type 'Feature Layer' | objectIdField 'OBJECTID' | OID-typed ['OBJECTID'] | esriGeometryPoint | maxRecordCount 500 | capabilities Query | sr {"wkid": 4326, "latestWkid": 4326}
   editingInfo lastEditDate 2026-10-21T16:14:27Z | dataLastEditDate 2026-10-21T16:14:27Z | schemaLastEditDate 2026-02-15T20:57:09Z | serviceItemId '27efdbb3059647aa863718aa9ce8f386'
   count where '1=1': 407 | returnIdsOnly len 407 objectIdFieldName 'OBJECTID'
   group route_type: [('Bus', 390), ('Trolley - Blue Line', 10), ('Trolley - Green Line', 3), ('Trolley - Orange Line', 2), ('Trolley - Copper Line', 2)]
   vehicle_id distinct: 407
   t0 2026-10-21T16:14:32Z MTS count 407 | lastEditDate 2026-10-21T16:14:27Z | newest gps_timestamp 2026-10-21T16:13:44Z | oldest gps_timestamp 2026-10-21T16:04:30Z
   CORS GET 200 ACAO '*' ACAC 'true' Last-Modified 'Wed, 21 Oct 2026 16:14:27 GMT' ETag '140729983' Cache-Control 'public, max-age=30, s-maxage=30'
   CORS OPTIONS 200 ACAO '*' methods None headers 'Content-Type, Authorization, X-Esri-Authorization'
   item 27efdbb3059647aa863718aa9ce8f386 title 'TRANSIT AVL' orgId None access 'public' licenseInfo ''
   snippet ''
### P7i · Civil Air Patrol 'CAP Aircraft Status and Locations' /0  2026-10-21T16:14:33Z
   P7i: name 'CAP_Aircraft_Status_and_Locations' | type 'Feature Layer' | objectIdField 'ObjectId' | OID-typed ['ObjectId'] | esriGeometryPoint | maxRecordCount 2000 | capabilities Query | sr {"wkid": 102100, "latestWkid": 3857}
   editingInfo lastEditDate 2026-10-21T01:13:17Z | dataLastEditDate 2026-10-21T01:13:17Z | schemaLastEditDate 2026-10-21T01:13:17Z | serviceItemId 'e05f1fdd4aab40d1b2e650d1d85c1eb2'
   fields: TailNo:String, YearMnf:Integer, Make:String, Model:String, SerialNumber:String, AircraftStatus:String, MissionStatus:String, LimitationStatus:String, Unit:String, Location:String, Facility:String, Tach:Double, Latitude:Double, Longitude:Double, CreationDate:Date, Creator:String, EditDate:Date, Editor:String, ObjectId:OID
   count where '1=1': 422 | returnIdsOnly len 422 objectIdFieldName 'ObjectId'
   group AircraftStatus: [('Deferred', 211), ('Grounded', 134), ('Serviceable', 77)]
   group MissionStatus: [('Full Mission Capable', 240), ('Not Mission Capable', 139), ('Partial Mission Capable', 43)]
   group LimitationStatus: [('No Flight Restrictions', 178), ('Inspection Required', 20), ('IFR Flight Prohibited', 15), ('Night Flight Prohibited', 3), (None, 0)]
   CreationDate IS NOT NULL 0 | EditDate IS NOT NULL 0
   sample {"TailNo": "N409CV", "YearMnf": 2016, "Make": "Cessna", "Model": "182T", "SerialNumber": "18282443", "AircraftStatus": "Serviceable", "MissionStatus": "Full Mission Capable", "LimitationStatus": null, "Unit": "SER-TN-001", "Location": "CHA", "Facility": null, "Tach": 1609.2, "Latitude": 35.0352, "Longitude": -85.2036, "CreationDate": null, "Creator": null, "EditDate": null, "Editor": null, "ObjectId": 1}
   sample {"TailNo": "N767CA", "YearMnf": 2008, "Make": "Cessna", "Model": "182T", "SerialNumber": "18282120", "AircraftStatus": "Deferred", "MissionStatus": "Full Mission Capable", "LimitationStatus": "No Flight Restrictions", "Unit": "NER-NH-001", "Location": "KLEB", "Facility": null, "Tach": 2250.2, "Latitude": 43.6261, "Longitude": -72.3042, "CreationDate": null, "Creator": null, "EditDate": null, "Editor": null, "ObjectId": 2}
```
The two "last known" candidates, twice:
```
### P7h · dead/empty candidates re-probe t0  2026-10-21T16:14:42Z
   2026-10-21T16:14:43Z LA Metro Bus Last Known Locations (public): OID 'objectid' count 1989 lastEditDate 2024-04-15T20:38:37Z newest vehicle_timestamp 2024-04-15T20:34:56Z
      Last-Modified 'Mon, 15 Apr 2024 20:38:37 GMT' ACAO '*'
   2026-10-21T16:14:44Z LastKnownTest_VIEW: OID 'objectid' count 0 lastEditDate 2024-10-22T16:17:24Z newest location_timestamp {"objectIdFieldName": "objectid", "uniqueIdField": {"name": "objectid", "isSystemMaintained": true}, "globalIdFieldName": "globalid", "features": []}
      Last-Modified 'Tue, 22 Oct 2024 16:17:24 GMT' ACAO '*'
   LastKnownTest_VIEW fields: objectid:OID, globalid:GlobalID, activity:Integer, altitude:Double, app_id:String, battery_percentage:Double, battery_state:Integer, course:Double, device_id:String, floor:Integer, horizontal_accuracy:Double, location_source:String, location_timestamp:Date, session_id:String, signal_strength:Double, speed:Double, vertical_accuracy:Double, full_name:String, category:String, created_user:String, created_date:Date, last_edited_user:String, last_edited_date:Date, level_id:String, esrignss_speed:Double, esrignss_direction:Double, esrisnsr_azimuth:Double, esrignss_positionsourcetype:Integer, esrignss_receiver:String, esrignss_h_rms:Double, esrignss_v_rms:Double, esrignss_latitude:Double, esrignss_longitude:Double, esrignss_altitude:Double, esrignss_pdop:Double, esrignss_hdop:Double, esrignss_vdop:Double, esrignss_fixtype:SmallInteger, esrignss_correctionage:Double, esrignss_stationid:SmallInteger, esrignss_numsats:SmallInteger, esrignss_fixdatetime:Date, esrignss_avg_h_rms:Double, esrignss_avg_v_rms:Double, esrignss_avg_positions:Integer, esrignss_h_stddev:Double
   LA Metro fields: id:String, vehicle_trip_tripId:String, vehicle_trip_startDate:String, vehicle_trip_routeId:String, vehicle_position_latitude:Double, vehicle_position_longitude:Double, vehicle_position_bearing:Double, vehicle_position_speed:Double, vehicle_currentStopSequence:Double, vehicle_currentStatus:String, vehicle_timestamp:Date, vehicle_stopId:String, vehicle_vehicle_id:String, vehicle_vehicle_label:String, objectid:OID, globalid:GlobalID
### P7h · dead/empty candidates re-probe t1  2026-10-21T16:25:15Z
   2026-10-21T16:25:16Z LA Metro Bus Last Known Locations (public): OID 'objectid' count 1989 lastEditDate 2024-04-15T20:38:37Z newest vehicle_timestamp 2024-04-15T20:34:56Z
      Last-Modified 'Mon, 15 Apr 2024 20:38:37 GMT' ACAO '*'
   2026-10-21T16:25:17Z LastKnownTest_VIEW: OID 'objectid' count 0 lastEditDate 2024-10-22T16:17:24Z newest location_timestamp {"objectIdFieldName": "objectid", "uniqueIdField": {"name": "objectid", "isSystemMaintained": true}, "globalIdFieldName": "globalid", "features": []}
      Last-Modified 'Tue, 22 Oct 2024 16:17:24 GMT' ACAO '*'
```
Findings
- **No published, keyless, live position feed for emergency vehicles exists in California on ArcGIS Online** (35 of
  35 candidates probed). The AVL-named hits are a 2024 vendor dump (AVL-3), a 2022 roster (AVL-4), traffic-signal
  counts (`AVL Signaled Intersection`, 2 fields), an SCE load-capacity layer on a host that does not resolve
  (`drpep.sce.com`, getaddrinfo failed), Caltrans transit-speed / HOV / express-lane lines, chargers and hotels. The
  headline lane stays **the customer's own AVL** — demo empty with this citation + a labelled seeded fleet on AVL-1.
- **New find — Cal OES `WFTIIC_Initial_Attack_Incident_Locations/0` — `verified-live`, an incident feed, not AVL.**
  175,667 rows since 2025-01-08 (OID **`objectid`**, lower-case; maxRecordCount **10000**; sr 3857), fed by CHP CAD,
  PulsePoint, IRWIN and NOAA NGFS satellite detections, "updated every minute" — measured: `lastEditDate` 16:13:09Z →
  16:24:09Z, one new row (175,667 → 175,668), newest `CreatedOnDateTime` 16:01:18Z → 16:17:34Z. 118 discovered in 24 h,
  1,357 in 7 d. CORS `*` (GET + preflight). It is the earliest CA ignition signal and a richer nearest-unit target than
  WFIGS — but see EM-AVL-7. Public views: `WFTIIC_IA_INCIDENTS_V1_PublicView_2` (119 rows ≈ the 24 h window) and
  `WFTIIC_IA_Incidents_Past_Year_Public_View` (1,078). Already listed in the library (`caloes:WFTIIC_Initial_Attack_Incident_Locations`, role `avl: incident`) but never probed before.
- **EM-AVL-7** IA rows are mostly **unconfirmed reports**: 486 PulsePoint + 527 CHP + 106 NGFS of 1,357 in 7 d carry no
  `IrwinID`/`Agency` (`IncidentName` `'PulsePoint-Reported Fire'` or null); only the 238 IRWIN rows join WFIGS, and
  only **55** of those are in today's WFIGS CA set (183 IA-only, 36 WFIGS-only). Label the source per point, never call
  a PulsePoint/CHP/NGFS point a "fire", and dedupe against WFIGS by `IrwinID` (WFIGS braces + upper-case
  `{8206BF50-…}`, IA bare lower-case). `objectid` order ≠ time order (the newest-discovered row has a lower OID) — sort
  by `CreatedOnDateTime`.
- **Considered, not bound — San Diego MTS `MTS_AVL/0` ("MTS Live AVL")**: 407 → 405 vehicles, `gps_timestamp` spanning the
  last ~10 min, CORS `*`, maxRecordCount 500 (one vehicle per row; > 500 would need
  paging); `lastEditDate` 16:14:27Z → 16:25:02Z, newest `gps_timestamp` 16:13:44Z → 16:24:42Z), licence empty. Keyless and live, but **transit buses/trolleys, not emergency units** — out of scope; it is
  the only keyless live CA vehicle feed found and proves the rendering path (EM-AVL-8).
- **LA Metro Bus Last Known Locations (public)** — 1,989 rows, newest `vehicle_timestamp` 2024-04-15T20:34:56Z at both
  reads (16:14Z / 16:25Z): `frozen-snapshot`. **LastKnownTest_VIEW** — a genuine location-sharing LKL schema, **0 rows**
  at both reads, last edit 2024-10-22: `dead`. **Civil Air Patrol aircraft** — 422 aircraft nationwide (status, home
  airport lat/lon), `CreationDate`/`EditDate` null on all 422: a status roster with no fix time — `not-mappable` as AVL.
- **EM-AVL-8** "AVL" / "Last Known Location(s)" in a title is no evidence of liveness — of the public CA layers so named,
  one is live (transit), LA Metro is frozen, LastKnownTest is empty, `Last_Known_Location/7` holds 1 point (last edit
  2023) with no date field, and the Cal OES "AVL" pair are a 2024 dump and a 2022 roster. Probe the time field at t0 and t1 before believing the name.

### 4.6 The connector's shape — Esri location sharing, last known locations (documentation)

#### AVL-8 · Esri location sharing — tracks / last known locations schema — documented

URLs (fetched with the same browser-shaped request): `https://doc.arcgis.com/en/arcgis-online/reference/use-tracks.htm`
(200) · `https://enterprise.arcgis.com/en/portal/11.4/use/use-tracks.htm` (200). 404s:
`…/arcgis-online/reference/location-tracking-layers.htm`, `…/tracker/help/location-tracking-layers.htm`,
`…/field-maps/latest/prepare-maps/configure-location-sharing.htm` (twice), `…/tracker/help/track-viewer.htm`,
`…/arcgis-online/administer/location-tracking-service.htm`. `…/administer/configure-location-tracking.htm` (200) has
no field table.
```
### P8 · Esri location sharing — tracks / last known locations schema (documentation probe)  2026-10-21T16:15:17Z
   2026-10-21T16:15:18Z GET 200 len 26639 https://doc.arcgis.com/en/arcgis-online/administer/configure-location-tracking.htm
      title 'Configure organization extensions—ArcGIS Online Help | Documentation'
      field names present: []
      ctx 'last known': … only see their own tracks, and additional permissions are required to view the tracks of others. If location sharing is enabled, organization administrators can use the Track Viewer web app to share last known locations of users and track data with other users in the organization by creating track views. Track views define which users have tracks included in the view and who can view those tracks. The Field Maps , QuickCapture , and Survey123 mobile apps are optimized for sharing locations in the background, minimizing the impact on the device battery. The mobile apps record tracks with or without a data connection and provide mobile users with control of when they are and are not tracked. …
   2026-10-21T16:15:18Z GET 404 len 9374 https://doc.arcgis.com/en/field-maps/latest/prepare-maps/configure-location-sharing.htm
   2026-10-21T16:15:19Z GET 200 len 45975 https://doc.arcgis.com/en/arcgis-online/reference/use-tracks.htm
      title 'Track layers—ArcGIS Online Help | Documentation'
      field names present: ['location_timestamp', 'created_date', 'created_user', 'last_edited_date', 'last_edited_user', 'full_name', 'course', 'speed', 'horizontal_accuracy', 'vertical_accuracy', 'altitude', 'battery_percentage', 'battery_state', 'floor', 'signal_strength', 'session_id', 'globalid', 'objectid', 'location_source']
      row | Field | Description
      row | activity | This represents the activity of a mobile user at the time a track is recorded. There are six possible values for this field: Unknown (0) Stationary (1) Walking (2) Running (3) Cycling (4) Automotive (5) The activity is determined by Core Motion on iOS and ActivityRecognitionClient on Android , with ArcGIS Field Maps , ArcGIS QuickCapture , Survey123 , and ArcGIS Indoors honoring the act
      row | altitude | The altitude of the device measured in meters above mean sea level (MSL).
      row | battery_percentage | The battery percentage of the device. This range is 0 to 100.
      row | battery_state | This represents the state of the device battery. There are four possible values that can be recorded: Unknown (0) Unplugged (1) Charging (2) Plugged and fully charged (3)
      row | course | The direction of travel in units of 0 to 360 degrees.
      row | created_user | The username of the mobile user.
      row | created_date | The date and time when the point was uploaded to the server.
      row | floor | The floor number reported by the location service provider.
      row | globalid | The global ID of the feature generated by the server.
      row | full_name | The full name of the user.
      row | horizontal_accuracy | The horizontal accuracy of the recorded location measured in meters.
      row | last_edited_date | The date and time when the point was last edited on the server.
      row | last_edited_user | The username of the user who last edited the feature.
      row | level_id | The floor level recorded when using ArcGIS IPS
      row | location_source | The source of the location (Wi-Fi, GPS, fused, and so on). This is only recorded on Android devices.
      row | location_timestamp | The date and time when the location was recorded by the device.
      row | objectid | The system-managed ID field.
      row | session_id | A unique ID that is generated every time tracking is turned on.
      row | signal_strength | The signal strength of the device. This field is not currently populated in the location sharing layer.
      row | speed | The speed of the device recorded in meters per second.
      row | vertical_accuracy | The vertical accuracy of the recorded location measured in meters.
      row | Field | Description
      row | avg_altitude | The average altitude based on the track points used to generate the line, measured in meters above mean sea level (MSL).
      row | avg_horizontal_accuracy | The average horizontal accuracy based on the track points used to generate the line, measured in meters.
      row | avg_speed | The average speed of the user based on the track points used to generate the line, measured in meters per second.
      row | avg_vertical_accuracy | The average vertical accuracy based on the track points used to generate the line, measured in meters.
      row | created_date | The date and time when the line was created.
      row | created_user | The username of the mobile user.
      row | full_name | The full name of the user.
      row | globalid | The global ID of the feature generated by the server.
      row | max_altitude | The highest altitude measured in meters above mean sea level (MSL).
      row | max_battery_percentage | The highest battery percentage of the device. This range is 0 to 100.
      row | max_horizontal_accuracy | The maximum horizontal accuracy measured in meters.
      row | max_speed | The maximum speed measured in meters per second.
      row | max_vertical_accuracy | The maximum vertical accuracy measured in meters.
      row | min_altitude | The lowest altitude measured in meters above mean sea level (MSL).
      row | min_battery_percentage | The lowest battery percentage of the device. This range is 0 to 100.
      row | min_horizontal_accuracy | The minimum horizontal accuracy measured in meters.
      row | min_speed | The minimum speed measured in meters per second.
      row | min_vertical_accuracy | The minimum vertical accuracy measured in meters.
      row | objectid | The system-managed ID field.
      row | last_edited_date | The date and time when the point was last edited on the server.
      row | last_edited_user | The username of the user who last edited the feature.
      row | predominant_activity | The mobile user's most common activity. There are six possible values for this field: Unknown (0) Stationary (1) Walking (2) Running (3) Cycling (4) Automotive (5) The activity is determined by Core Motion on iOS and ActivityRecognitionClient on Android , with ArcGIS Field Maps , ArcGIS QuickCapture , Survey123 , and ArcGIS Indoors honoring the activities common between the 
      row | predominant_battery_state | The most common battery state of the device. There are four possible values that can be recorded: Unknown (0) Unplugged (1) Charging (2) Plugged and fully charged (3)
      ctx 'last known': …nalysis of tracks, you can view tracks in the Track Viewer web app. Location sharing schema When location sharing is enabled for your organization, a Location sharing layer is created that stores the last known location of mobile users, as well as full historical tracks of where mobile users have been. This information is stored in three sublayers, each with a predefined schema: last known locations , tracks , and track lines . When you create track views in the Track Viewer web app, a hosted feature layer view is created for each of these track layers. The location sharing feature layer and hosted feature layer views are created in a Location sharing folder in the contents of the administra…
   2026-10-21T16:15:21Z GET 200 len 59179 https://enterprise.arcgis.com/en/portal/11.4/use/use-tracks.htm
      title 'Track layers—Portal for ArcGIS | Documentation for ArcGIS Enterprise'
      field names present: ['location_timestamp', 'created_date', 'created_user', 'last_edited_date', 'last_edited_user', 'full_name', 'course', 'speed', 'horizontal_accuracy', 'vertical_accuracy', 'altitude', 'battery_percentage', 'battery_state', 'floor', 'signal_strength', 'session_id', 'globalid', 'objectid', 'location_source']
      row | Field | Description
      row | activity | This represents the activity of a mobile user at the time a track is recorded. There are six possible values for this field: Unknown (0) Stationary (1) Walking (2) Running (3) Cycling (4) Automotive (5) The activity is determined by Core Motion on iOS and ActivityRecognitionClient on Android , with ArcGIS Field Maps , ArcGIS QuickCapture , Survey123 , and ArcGIS Indoors honoring the act
      row | altitude | The altitude of the device measured in meters above mean sea level (MSL).
      row | battery_percentage | The battery percentage of the device. This range is 0 to 100.
      row | battery_state | This represents the state of the device battery. There are four possible values that can be recorded: Unknown (0) Unplugged (1) Charging (2) Plugged and fully charged (3)
      row | course | The direction of travel in units of 0 to 360 degrees.
      row | created_user | The username of the mobile user.
      row | created_date | The date and time when the point was uploaded to the server.
      row | floor | The floor number reported by the location service provider.
      row | globalid | The global ID of the feature generated by the server.
      row | full_name | The full name of the user.
      row | horizontal_accuracy | The horizontal accuracy of the recorded location measured in meters.
      row | last_edited_date | The date and time when the point was last edited on the server.
      row | last_edited_user | The username of the user who last edited the feature.
      row | level_id | The floor level recorded when using ArcGIS IPS
      row | location_source | The source of the location (Wi-Fi, GPS, fused, and so on). This is only recorded on Android devices.
      row | location_timestamp | The date and time when the location was recorded by the device.
      row | objectid | The system-managed ID field.
      row | session_id | A unique ID that is generated every time tracking is turned on.
      row | signal_strength | The signal strength of the device. This field is not currently populated in the location sharing layer.
      row | speed | The speed of the device recorded in meters per second.
      row | vertical_accuracy | The vertical accuracy of the recorded location measured in meters.
      ctx 'last known': …nalysis of tracks, you can view tracks in the Track Viewer web app. Location sharing schema When location sharing is enabled for your organization, a Location sharing layer is created that stores the last known location of mobile users, as well as full historical tracks of where mobile users have been. This information is stored in two sublayers, both with a predefined schema: last known locations and tracks . When you create track views in the Track Viewer web app, a hosted feature layer view is created for each of these track layers. The location sharing feature layer and hosted feature layer views are created in a Location sharing folder in the contents of the administrator account that w…
### P8b · Esri 'Track layers' page — last known locations layer definition sentences  2026-10-21T16:15:28Z
   2026-10-21T16:15:29Z GET 200 https://doc.arcgis.com/en/arcgis-online/reference/use-tracks.htm
   'single record': …wn ID (WKID) 4326. Last known locations (LKL) feature layer The last known locations feature layer (and any hosted feature layer view based on it) is a point layer that contains a single record for each user representing their most recently reported location. It has the same fields and information as the tracks feature layer, and is also in the WGS84 coordinate system. The following table lists the fields for both the tracks feature lay…
   'WGS': …ile app and are never updated or deleted. No filtering is applied to the points that are recorded, and they reflect the raw data from the mobile user's device. The layer is in the WGS 1984 Web Mercator (Auxiliary Sphere) [WGS84] coordinate system, which has the well-known ID (WKID) 4326. Last known locations (LKL) feature layer The last known locations feature layer (and any hosted feature layer view based on it) is a point layer that c…
   'WGS': …No filtering is applied to the points that are recorded, and they reflect the raw data from the mobile user's device. The layer is in the WGS 1984 Web Mercator (Auxiliary Sphere) [WGS84] coordinate system, which has the well-known ID (WKID) 4326. Last known locations (LKL) feature layer The last known locations feature layer (and any hosted feature layer view based on it) is a point layer that contains a single record for each user repr…
   'UTC': …ed in meters per second. vertical_accuracy The vertical accuracy of the recorded location measured in meters. Note: All datetime values are recorded in coordinated universal time (UTC). The location_timestamp represents the date and time when a location was recorded by the mobile app. The last_edited_date represents when the feature was last changed in the server database. Track lines feature layer The track lines feature layer (and any…
   'UTC': …: Unknown (0) Unplugged (1) Charging (2) Plugged and fully charged (3) start_time The start time of the line. Note: All datetime values are recorded in coordinated universal time (UTC). Advanced analysis and configuration To use the location sharing schema for advanced analysis and configuration, use ArcGIS API for Python . It provides a module to automate the management of track layers, track viewers, and mobile users. In addition to m…
   'track views': …nization, track layers are created that contain information about where mobile users are and where they have been. You can use hosted feature layer views of these layers (known as track views ) in your maps and apps, allowing you to understand where mobile users have been in relation to other assets and information. You can also use track layers to perform advanced analysis in ArcGIS. Note: If you want a more high-level overview of trac…
   'track views': …ks of where mobile users have been. This information is stored in three sublayers, each with a predefined schema: last known locations , tracks , and track lines . When you create track views in the Track Viewer web app, a hosted feature layer view is created for each of these track layers. The location sharing feature layer and hosted feature layer views are created in a Location sharing folder in the contents of the administrator acco…
   'Track Viewer': …anced analysis in ArcGIS. Note: If you want a more high-level overview of track information and want to perform simple filtering and analysis of tracks, you can view tracks in the Track Viewer web app. Location sharing schema When location sharing is enabled for your organization, a Location sharing layer is created that stores the last known location of mobile users, as well as full historical tracks of where mobile users have been. Th…
   'Track Viewer': …users have been. This information is stored in three sublayers, each with a predefined schema: last known locations , tracks , and track lines . When you create track views in the Track Viewer web app, a hosted feature layer view is created for each of these track layers. The location sharing feature layer and hosted feature layer views are created in a Location sharing folder in the contents of the administrator account that was used t…
```
Findings
- The LKL layer is "a point layer that contains a single record for each user representing their most recently reported
  location", same fields as tracks. Fields that matter to an AVL consumer: **`location_timestamp`** ("recorded by the
  device") vs **`created_date`** ("uploaded to the server") vs **`last_edited_date`**; `full_name`, `created_user`
  (username), `course` (0–360°), `speed` (**m/s**), `horizontal_accuracy` (m), `battery_percentage`, `activity`
  (0–5), `session_id`. All datetimes UTC. The live layer found in AVL-7 (`LastKnownTest_VIEW`) carries exactly these
  plus the `esrignss_*` receiver fields — the doc is the shape a customer's Field Maps / QuickCapture AVL will have.
- **EM-AVL-9** Freshness of a unit = `location_timestamp` (device time), never `last_edited_date`/`created_date`
  (server time; offline-cached points upload late). `speed` is m/s — ×3.6 for km/h, ×2.237 for mph. `signal_strength`
  "is not currently populated"; `location_source` is Android-only. The AGOL page calls the layer "WGS 1984 Web
  Mercator (Auxiliary Sphere) [WGS84] … WKID 4326" — self-contradictory; the probed LKL view is wkid 4326 — read the
  layer's sr. LKL / tracks are **org-internal (track views)**: a customer's AVL needs their token
  (`@strata/auth-arcgis`), never a keyless bind.

### 4.7 Context — Cal OES fire mutual-aid regions (probed 11:10Z)

#### D-20 · Cal OES mutual-aid regions + operational areas — `verified-live`

URLs (all `https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/`):
`CalOES_Fire_Mutual_Aid_Regions_view/FeatureServer/0` · `CalOES_Admin_Mutual_Aid_Regions_Public_View/FeatureServer/7` ·
`OP_AREAS_BY_REGION/FeatureServer/0…6` · `CalOES_Regions_MARs/FeatureServer/0,1,2` · also listed: `CalOES_Law_Mutual_Aid_Regions_Public_View/FeatureServer/11`,
`CalOES_Fire_and_Law_Mutual_Aid_Regions_(MARs)_(public_view)/FeatureServer/5`, `CalOES_Logistics_Mutual_Aid_Regions_Public_View`.
Probed 2026-10-21T11:10:49–11:11:30Z. Static reference geography.
```
Fire MARs: {"name": "CalOES Fire Mutual Aid Regions", "geometryType": "esriGeometryPolygon", "objectIdField": "OBJECTID", "maxRecordCount": 2000, "serviceItemId": "83f23f5b1c514df6bfb85235c97530be"}
  editingInfo: {'lastEditDate': 1790870846514, 'dataLastEditDate': 1790870467142}     # 2026-10-01
  fields (23): OBJECTID:OID, STATE_NAME, STATE_ABBR, CalOESRegion:SmallInteger, AssistantChief1_Name, AssistantChief1_Address, AssistantChief1_City, AssistantChief1_Zip:Integer, AssistantChief1_OfficeNumber, AssistantChief1_CellNumber, AssistantChief1_FaxNumber, AssistantChief1_Email, AssistantChief2_…, Counties:String, Shape__Area, Shape__Length
  count: 6 · ids: 6 · groupby CalOESRegion: [(1, 1), (2, 1), (3, 1), (4, 1), (5, 1), (6, 1)]
  Counties: (1, 'North: San Luis Obispo, Santa Barbara, Ventura; South: Los Angeles, Orange.'), (2, 'Alameda, Contra Costa, Del Norte, Humboldt, …'), (3, 'Butte, Colusa, Glenn, …'), (4, 'Alpine, Amador, …'), (5, 'Fresno, Kern, Tulare, …'), (6, 'North: Mono, Inyo, San Bernardino; South: Imperial, Riverside, San Diego.')
  extent 4326: {'xmin': -124.415, 'ymin': 32.534, 'xmax': -114.131, 'ymax': 42.010}
  CORS GET/OPTIONS -> 'Access-Control-Allow-Origin: *'
  item: {"title": "CalOES_Fire_Mutual_Aid_Regions_PublicView", "owner": "Response_DM", "access": "public", "licenseInfo": null}
Admin MARs (operational areas): {"name": "CalOES Admin Mutual Aid Regions", "objectIdField": "OBJECTID", "serviceItemId": "532200ed498c467d8a01b4622e7f9028"}
  editingInfo: {'lastEditDate': 1792444773657, 'schemaLastEditDate': 1790899853834, 'dataLastEditDate': 1792444773657}     # 2026-10-19
  fields (34): OBJECTID:OID, NAME, STATE_NAME, STATE_ABBR, adminregion, ra, racellphone, raofficephone, dra, dracellphone, …, esc, eqtu, phc, outreach, comm, … GlobalID, DRA3, DRA3OfficePhone
  count: 62 · ids: 62
  adminregion [(16, 'Coastal'), (35, 'Inland'), (11, 'Southern')]
  NAME (62): ['Alameda County', 'Alpine County', … 'Yuba County'] = 58 counties + 'unassigned' ×4
  racellphone populated {'count': 51}
  CORS GET/OPTIONS -> 'Access-Control-Allow-Origin: *'
OP_AREAS_BY_REGION: /0 LAKE TAHOE 1 (oid OBJECTID_1) · /1 REGION_I_OP_AREAS 10 (oid FID) · /2 REGION_II 16 · /3 REGION_III 13 · /4 REGION_IV 12 · /5 REGION_V 7 · /6 REGION_VI_OP_AREA 6 · total 65 · field OP_AREA · lastEdit 2026-01-03
  CORS GET/OPTIONS -> 'Access-Control-Allow-Origin: *'
CalOES_Regions_MARs: layers [(0, 'CalOES Administrative Regions'), (1, 'CalOES Fire Mutual Aid Regions'), (2, 'CalOES Law Mutual Aid Regions')]
  /0 count: 3 · fields OBJECTID, AdminRegion · lastEdit 2022-03-15
  item licenseInfo: "Public Use … This product is for use by Cal OES personnel and supporting partners to conduct emergency management operations. …"
```
Findings
- Operational areas = counties: the Admin-MAR public view gives **58 named county OAs + 4 `unassigned` slivers** with the Coastal/Inland/Southern admin region — the best single OA layer. `OP_AREAS_BY_REGION` splits OAs by mutual-aid region across 7 sublayers with **different OIDs per sublayer** (`OBJECTID_1` on /0, `FID` on /1–/6).
- **EM-D-23** Fire MARs carry **Region numbers 1–6** and a free-text `Counties` list with "North:/South:" sub-region prefixes (Regions 1 and 6) — split on that text only with care; join by polygon, not by parsing.
- **EM-D-24** These are **contact directories**: names, office/cell numbers, e-mails of named Cal OES staff (cell numbers on 51/62 OA rows). Show the region and the role; do not print personal cell numbers in a public app.

### 4.8 The reference reading — the seeded demo fleet, ranked against live targets

`python -I avl_reference.py` at 16:31Z. This is the output the app's first screen reproduces (Timber,
Engine Type 3) and the live suite re-computes; the COOLEY rankings are the second reference.

```
### R1 · demo fleet seeded from CAL FIRE active fire stations  2026-10-21T16:31:36Z
stations (TYPE LIKE 'FS%' AND FACILITY_STATUS='Active'): 931 | GlobalID populated: 931 | distinct: 931
kind/type: [(('Engine', '1'), 427), (('Engine', '3'), 425), (('Hazmat unit', None), 79)]
NIMS state: [('Available', 561), ('Assigned', 276), ('Out of Service', 94)]
sub-state: [(('Available', None), 561), (('Assigned', 'en route'), 194), (('Assigned', 'on scene'), 82), (('Out of Service', 'O/S Mech'), 35), (('Out of Service', 'O/S Pers'), 33), (('Out of Service', 'O/S Rest'), 26)]
reporting: [('every 180 s', 112), ('every 60 s', 711), ('silent', 108)]
first 3 units: [{"unit_id": "E1-1", "kind": "Engine", "type": "1", "nims": "Available", "sub": null, "every_s": null, "phase_s": 2141, "station": "Highland FS 541", "cad": "HIG 541"}, {"unit_id": "E1-2", "kind": "Engine", "type": "1", "nims": "Assigned", "sub": "en route", "every_s": 60, "phase_s": 28, "station": "East Highland FS 542", "cad": "HIG 542"}, {"unit_id": "HM-3", "kind": "Hazmat unit", "type": null, "nims": "Assigned", "sub": "en route", "every_s": 60, "phase_s": 14, "station": "Sterling FS 543", "cad": "HIG 543"}]

### R2 · the fleet figure at reference time T = 2026-10-21T16:31:44Z (cadence 60 s, stale after 300 s)
FRESH 444 of 561 available (all kinds)
  Engine Type 1: FRESH 202 of 256 available · assigned 128 · out of service 43
  Engine Type 3: FRESH 208 of 261 available · assigned 122 · out of service 42
  Hazmat unit (no numbered type): FRESH 34 of 44 available · assigned 26 · out of service 9
fix-age bands, all units: {'stale': 108, 'fresh': 750, 'late': 73}
exception banner: 96 units stale (not out of service) · 94 out of service
fix age: average 4:12 · median 0:39 · oldest 1:00:53

### R3 · target incidents (WFIGS current, POOState='US-CA' AND IncidentTypeCategory='WF')  2026-10-21T16:31:44Z
WF incidents in CA: 71 | objectIdFieldName: OBJECTID
  OBJECTID 583729 · Timber · Monterey · 25350 ac · 97 % · discovered 2026-08-09T03:35:00Z · modified 2026-10-21T00:10:50Z · (-121.71752, 36.21590)
  OBJECTID 595584 · DOME · Mariposa · 6788 ac · 100 % · discovered 2026-09-15T15:28:00Z · modified 2026-10-18T00:11:17Z · (-119.61618, 37.56621)
  OBJECTID 602242 · HENDERSON · San Diego · 3260 ac · 100 % · discovered 2026-10-15T21:00:31Z · modified 2026-10-20T00:08:21Z · (-117.40939, 33.34329)
  OBJECTID 602505 · COOLEY · Mendocino · 1365 ac · 67 % · discovered 2026-10-17T00:05:39Z · modified 2026-10-21T00:36:47Z · (-123.18807, 38.81973)
  OBJECTID 553946 · NEURALIA · Kern · 1196 ac · 100 % · discovered 2026-05-13T23:07:00Z · modified 2026-10-20T18:42:57Z · (-117.98597, 35.23579)
not yet 100 % contained: 65 of 71 (PercentContained NULL: 61)

### R4 · nearest AVAILABLE Engine Type 3 to Timber (OBJECTID 583729, IrwinID {51374D2C-D96B-40F7-940B-6CB8E0A483A2}) — straight-line, haversine R=6371.0088 km  T=2026-10-21T16:31:44Z
  1. E3-8 · Rio Road FS (BEU Rio Road FS) · 39.8 km · fix 0:20 old · FRESH
  2. E3-1066 · Soledad FS (BEU Soledad FS) · 42.1 km · fix 0:58 old · FRESH
  3. E3-1613 · Bolado  (Bolado) · 72.5 km · fix 0:31 old · FRESH
  4. E3-147 · Oak Shores FS (SLU Oak Shores Stn) · 83.4 km · fix 31:35 old · STALE
  5. E3-327 · Corralitos FS (CZU Corralitos FS) · 86.6 km · fix 0:56 old · FRESH
  +256 more of 261 available — ranked, not shown
SENTENCE: Nearest available Engine Type 3: E3-8 — 39.8 km straight-line (not travel time) — fix 0:20 old. 4 of the 5 ranked have a fix inside the 60 s cadence; 0 late, 1 stale — ranked with their age, never hidden. Generated — demo fleet.

### R4 · nearest AVAILABLE Engine Type 1 to Timber (OBJECTID 583729, IrwinID {51374D2C-D96B-40F7-940B-6CB8E0A483A2}) — straight-line, haversine R=6371.0088 km  T=2026-10-21T16:31:44Z
  1. E1-6 · Pebble Beach FS (BEU Pebble Beach FS) · 46.2 km · fix 33:45 old · STALE
  2. E1-308 · King City FS (BEU King City FS) · 52.7 km · fix 46:29 old · STALE
  3. E1-309 · Lockwood FS (BEU Lockwood FS) · 63.0 km · fix 0:33 old · FRESH
  4. E1-10 · Aromas FS (BEU Aromas FS) · 74.1 km · fix 0:47 old · FRESH
  5. E1-1110 · San Ardo FS (BEU San Ardo FS) · 76.2 km · fix 16:03 old · STALE
  +251 more of 256 available — ranked, not shown
SENTENCE: Nearest available Engine Type 1 by last fix: E1-6 — 46.2 km straight-line (not travel time) — fix 33:45 old (STALE — it may have moved). Nearest with a fresh fix: E1-309 — 63.0 km. 2 of the 5 ranked have a fix inside the 60 s cadence; 0 late, 3 stale — ranked with their age, never hidden. Generated — demo fleet.

### R4 · nearest AVAILABLE Hazmat unit (no numbered type) to Timber (OBJECTID 583729, IrwinID {51374D2C-D96B-40F7-940B-6CB8E0A483A2}) — straight-line, haversine R=6371.0088 km  T=2026-10-21T16:31:44Z
  1. HM-25 · Pajaro Dunes FS (PAD Pajaro Dunes FS) · 72.9 km · fix 0:26 old · FRESH
  2. HM-80 · Santa Nella Fire Station 72 (MRD 72) · 115.8 km · fix 52:36 old · STALE
  3. HM-204 · Shandon FS (SLU Shandon Stn) · 135.4 km · fix 0:32 old · FRESH
  4. HM-394 · Hornitos FS (MMU HORNITOS) · 194.9 km · fix 0:58 old · FRESH
  5. HM-851 · Woodacre HQ FS (MRN Woodacre HQ FS) · 215.2 km · fix 0:55 old · FRESH
  +39 more of 44 available — ranked, not shown
SENTENCE: Nearest available Hazmat unit (no numbered type): HM-25 — 72.9 km straight-line (not travel time) — fix 0:26 old. 4 of the 5 ranked have a fix inside the 60 s cadence; 0 late, 1 stale — ranked with their age, never hidden. Generated — demo fleet.

### R4 · nearest AVAILABLE Engine Type 3 to COOLEY (OBJECTID 602505, IrwinID {730A7DAE-E447-4B05-BFF0-CCC274788DE5}) — straight-line, haversine R=6371.0088 km  T=2026-10-21T16:31:44Z
  1. E3-389 · Hopland FS (MEU Hopland FS) · 21.2 km · fix 0:32 old · FRESH
  2. E3-46 · Cobb FS 62 (MDT Cobb FS) · 40.5 km · fix 0:54 old · FRESH
  3. E3-387 · Point Arena FS (MEU Point Arena FS) · 45.6 km · fix 27:29 old · STALE
  4. E3-369 · Wilbur Springs FS 35 (LNU Wilbur Springs FS) · 75.0 km · fix 48:55 old · STALE
  5. E3-368 · Leesville FS 36 (LNU Leesville FS) · 76.7 km · fix 0:07 old · FRESH
  +256 more of 261 available — ranked, not shown
SENTENCE: Nearest available Engine Type 3: E3-389 — 21.2 km straight-line (not travel time) — fix 0:32 old. 3 of the 5 ranked have a fix inside the 60 s cadence; 0 late, 2 stale — ranked with their age, never hidden. Generated — demo fleet.

### R4 · nearest AVAILABLE Engine Type 1 to COOLEY (OBJECTID 602505, IrwinID {730A7DAE-E447-4B05-BFF0-CCC274788DE5}) — straight-line, haversine R=6371.0088 km  T=2026-10-21T16:31:44Z
  1. E1-1059 · The Sea Ranch FS 44 (The_Sea_Ranch) · 24.6 km · fix 31:58 old · STALE
  2. E1-386 · Ukiah FS (MEU Ukiah FS) · 40.7 km · fix 0:46 old · FRESH
  3. E1-43 · Loch Lomond FS 64 (MDT Loch Lomond FS) · 41.0 km · fix 0:35 old · FRESH
  4. E1-44 · Middletown FS 60 (MDT Middletown FS) · 49.6 km · fix 0:36 old · FRESH
  5. E1-376 · Occidental FS 42 (LNU Occidental FS) · 49.8 km · fix 0:56 old · FRESH
  +251 more of 256 available — ranked, not shown
SENTENCE: Nearest available Engine Type 1 by last fix: E1-1059 — 24.6 km straight-line (not travel time) — fix 31:58 old (STALE — it may have moved). Nearest with a fresh fix: E1-386 — 40.7 km. 4 of the 5 ranked have a fix inside the 60 s cadence; 0 late, 1 stale — ranked with their age, never hidden. Generated — demo fleet.
```

Read against §2: the kind/type split **427 / 425 / 79** is the 117 / 117 / 24 roster mix of §4.4 applied to
931 stations; the **two-unit sentence** appears exactly where the nearest available unit's fix is stale
(Engine Type 1 at Timber and at COOLEY); the stale units are ranked in place, with their age.

**Contrast** — `python -I contrast.py`, 2026-10-21:

```
role | light hex | on panel | on panel2 | on bg | dark hex | on panel | on panel2 | on bg
body text | #12171d | 18.01 | 16.31 | 15.31 | #e8eef5 | 14.81 | 13.05 | 16.19
muted caption | #4f5a65 | 7.04 | 6.38 | 5.98 | #9aa7b4 | 7.05 | 6.21 | 7.71
accent / link / focus | #0a5cad | 6.67 | 6.04 | 5.67 | #5eb0ff | 7.52 | 6.62 | 8.22
GENERATED qualifier | #6a3d9a | 7.64 | 6.93 | 6.50 | #c4a5ff | 8.38 | 7.38 | 9.16
LOCAL — NOT SHARED | #8a5a00 | 5.93 | 5.37 | 5.04 | #f2b84b | 9.67 | 8.51 | 10.57
stale / refresh failed | #b42318 | 6.57 | 5.96 | 5.59 | #ff7b72 | 6.86 | 6.04 | 7.50
live / fresh | #1a7a3f | 5.39 | 4.88 | 4.58 | #3ddc8a | 9.72 | 8.56 | 10.63
Available (text) | #1a7a3f | 5.39 | 4.88 | 4.58 | #39d98a | 9.45 | 8.32 | 10.33
Assigned · en route (text) | #8a5000 | 6.51 | 5.89 | 5.53 | #f5a623 | 8.53 | 7.52 | 9.33
Assigned · on scene (text) | #0a5cad | 6.67 | 6.04 | 5.67 | #4aa3ff | 6.57 | 5.79 | 7.18
Out of Service (text) | #56606b | 6.40 | 5.80 | 5.44 | #a3aab3 | 7.38 | 6.50 | 8.07
late fix (text) | #8a5000 | 6.51 | 5.89 | 5.53 | #f5c26b | 10.55 | 9.30 | 11.54
straight-line label | #3d4852 | 9.34 | 8.47 | 7.94 | #c6d0da | 11.07 | 9.75 | 12.10
lowest: 4.58 Available (text) (light)
--- fills and chips (text on fill)
primary button light: #ffffff on #0a5cad = 6.67:1
primary button dark: #0e1116 on #5eb0ff = 8.22:1
exception banner (both): #ffffff on #b42318 = 6.57:1
GENERATED chip (both): #2c1a4d on #e4d9fb = 11.47:1
LOCAL chip (both): #3d2a00 on #f6dfae = 10.52:1
notice bar light: #17201c on #fff4d6 = 15.21:1
notice bar dark: #f3e7c8 on #2a2414 = 12.55:1
FRESH n of m figure light: #12171d on #ffffff = 18.01:1
stale ring vs dark basemap vt-gray-dark land (approx #2b2b2b): #ff5252 on #2b2b2b = 4.44:1
stale ring vs light basemap vt-gray land (approx #e4e4e4): #d7263d on #e4e4e4 = 3.90:1
dock icon dark: #e8eef5 on #1f2630 = 13.05:1
dock icon light: #12171d on #f1f4f7 = 16.31:1
```

### 4.9 Trap index

| # | Trap | Where it bites | Guard | Shown in |
|---|---|---|---|---|
| T1 | OID spellings: `OBJECTID` (stations, drops, WFIGS, regions) · `ObjectId` (the Cal OES roster) · `objectid` (WFTIIC, the location-sharing test view) · the customer's own | popups, keys, the live suite | read `objectIdField`, else the OID-typed field; key units as `<lane>:<unit_id>` | §4.1–§4.7 identity lines |
| T2 | native sr 3310 (stations) · 3857 (drops, roster) · 4269 (WFIGS) | every geometry | `outSR=4326` on every query | §4.1, §4.2, §4.3 |
| T3 | stations: 1,617 rows, 51 not Active, 30 `TYPE` codes (radio sites, ECCs, bases); labels only in the layer's domain; `COUNTY` breaks its domain; `CAD_NAME` empty on 63 active stations; `lastEditDate` moves without data | the seed, popups | `TYPE LIKE 'FS%' AND FACILITY_STATUS='Active'` (931); domain labels; strip `' County'`; vintage from `dataLastEditDate`; fall back to `NAME` | §4.1 (EM-AVL-1..3) |
| T4 | drops: events, not positions; history since 2024-06; 255 rows with no time sort first; 196 drops outside California (none since 2026-01-01); `'UNKNOWN'` names; sparse OIDs | the air lane | `dropStartTime IS NOT NULL` + a 7-day window; label outside-CA drops; never a target or a fleet | §4.3 (EM-AVL-5) |
| T5 | one HTTP 304 with an empty body to an unconditional query (11:31Z; not recurring at 15:58–16:25Z) | every poll | a 304 or an empty body is a failed read; keep last good | §4.3 |
| T6 | WFIGS "current" ≠ burning: `RX` rows, 100 %-contained rows, `IncidentSize` on 39 of 91, `PercentContained` on 10 of 91, the newest rows LA County dispatch numbers with no size | the default target, `T` cycling | `IncidentTypeCategory='WF'`; default = largest sized not 100 % contained; unsized incidents clickable, never auto-picked | §4.2 (EM-AVL-6), §4.8 R3 |
| T7 | `POOState` is ISO form `'US-CA'` | the target filter | literal `'US-CA'` | §4.2 |
| T8 | token gate = HTTP 200 + `{"error":{"code":499}}`, and the withdrawn view leaves the org's directory | gated lanes | read the body; label gated, never substitute | §4.4 |
| T9 | a layer named "Fire Resource AVL" is a 2022 roster: no time field, no fix | the Your AVL lane | used only for its Type aggregate, read once | §4.4 |
| T10 | the Cal OES fleet layer is a 2024 dump: `Status` `0`/`2`/`3` is a vendor code, lat/lon strings, a (0, 0) row, layer id 4 | the Your AVL lane | not bound; a (0, 0) or null geometry is "not placed" in any feed | §4.4 |
| T11 | poll time ≠ fix time; received time ≠ fix time | fix age, bands, the sentence | age from the mapped fix-time field only; null → stale | §4.6 (EM-AVL-9) |
| T12 | location sharing: no status, no kind/type, person-name fields, speed in m/s, a self-contradicting sr sentence, org-internal views | the connector | codebook or Unmapped; roster join; a person-field warning; `speedUnits`; read the layer's sr; the customer's token | §4.6 |
| T13 | ADS-B: no CORS for a browser, a deprecated API, a 403 gate, rate limits — and not a fleet | air lane | not bound | §4.4 (11:07Z), §3.3 |
| T14 | the mutual-aid regions are contact directories (names, cell numbers) | the regions layer | `outFields=OBJECTID,CalOESRegion` only | §4.7 |
| T15 | "AVL" or "Last Known Location(s)" in a title proves nothing: one live transit feed, one frozen, one empty, one undated point | the search, any future candidate | two reads ≥ 10 min apart of a fix-time field | §4.5 (EM-AVL-8) |
| T16 | WFTIIC initial attack mixes IRWIN incidents with unconfirmed PulsePoint, CHP and satellite reports; id forms differ from WFIGS; `objectid` order ≠ time | a tempting second target layer | not bound; if ever bound: label source per point, normalise ids | §4.5 (EM-AVL-7) |
| T17 | WFIGS `lastEditDate` moves without California rows changing | the incidents feed line | time of record = `max(ModifiedOnDateTime_dt)` | §4.2 |
| T18 | drops: time of record (`dropStartTime`) ≠ layer write (`lastEditDate`); a still layer means no flying, not a stalled pipeline | the drops feed line | print both; never infer a cadence from a quiet window | §4.3 (EM-AVL-4) |

## 5. Build steps

**Path: the house vanilla pattern** (`strata/docs/guide/building-apps.md` §1) — MapLibre from a CDN, no
bundler, no npm dependencies, no keys, run with `node server.mjs`. How to write the three harnesses is the
`strata-app-build` skill. Build into this recipe's own `app/` folder, replacing whatever is there.

### 5.0 The wizard — the only choices a builder asks

| # | Question | Options → **default** | Sets |
|---|---|---|---|
| 1 | Demo fleet on open | **on (generated, labelled)** · off | the demo lane's initial visibility; the Your AVL lane is always shown, empty until connected |
| 2 | Kind / type on open | **Engine Type 3, exact** · any kind/type from §2.1's list · "or higher capability" | the Nearest card's picker and the vitals headline |
| 3 | Stale threshold (default) | **5 min** · 2 · 10 · 15 · custom | `STALE_AFTER_S` — printed as *"default — set yours"* |
| 4 | First target | **the largest wildfire incident not yet 100 % contained** · none (wait for a click) | what opens first (§2.1) |
| 5 | Theme on open | **dark** · light | `theme.mode`, the authored half of the basemap pair |

There is no write-back question and no routing question: neither is ruled in for this app (§2.0 rules 1
and 7). Connecting the customer's AVL is done **in the running app** (*Connect your AVL…*), never baked into
the build — the build ships with the lane empty and its citation.

Echo before building: *"Demo fleet on (generated) · Engine Type 3 exact · stale after 5 min · first target =
largest uncontained wildfire · dark"* → confirm.

### 5.1 Files

```
app/
  index.html            shell (§2.2), house tokens per mode (§2.6), one inline module
  fleet.mjs             the domain — DOM-free; every network call through an injectable net.fetch
  typing.mjs            the dated kind/type NAME extract (§2.1) and the capability order — names only
  layers.mjs            the map spec (ESRI Web Map JSON), drawingInfo (§2.5b), Esri→GeoJSON, descriptors
  server.mjs            zero-dependency static server; opens no sockets of its own
  map-controls/         VENDORED @strata/map-controls dist/ — never hand-edited
  test-fleet.mjs        LIVE suite
  fixtures/             last-known-locations.json — a SYNTHETIC payload in the Esri location-sharing
                        schema (§4.6), test input for the connector only; never loaded by index.html
  test-render.mjs       OFFLINE suite
  drive.mjs             BROWSER suite (headless Chrome over CDP)
  README.md             the record (building-apps.md §5)
  shots/                screenshots from drive.mjs
```

No Turf and no per-app catalog: the only geometry is a haversine distance and a point-in-polygon test for
the region label, both a few tested lines in `fleet.mjs`; every URL is in §3.

### 5.2 `fleet.mjs` — the domain

DOM-free; imported unchanged by `index.html` and all three suites. It owns every number on the screen.

1. **Sources.** One descriptor per §3.1 row: `{ id, url, where, outFields, poll, oidField: null }`. At boot
   each reads its `?f=json` and fills `oidField` from `objectIdField`, falling back to the
   `esriFieldTypeOID` field — never `OBJECTID` by default (T1). The customer's AVL layer is read the same
   way when connected.
2. **`fetchJson(net, url, params)`** — `GET` (every query here is short), `f=json`, **no custom headers**. A
   `200` whose body is `{ error }` is a **failure** (token gates answer 200 + 499, T8); a non-JSON body, an
   empty body or an HTTP 304 to an unconditional request is a **failure** (T5) — never zero rows. On failure
   the source keeps its **last good** payload and records `{ failedAt, error }`.
3. **Paging.** Every query pages with `resultOffset` + `resultRecordCount` = the layer's own
   `maxRecordCount`, until `exceededTransferLimit` is falsy; the count is cross-checked with
   `returnCountOnly` and a mismatch is a red feed line, never silence.
4. **Stations** (once): `TYPE LIKE 'FS%' AND FACILITY_STATUS='Active'`, `orderByFields=OBJECTID`,
   `outSR=4326` (T2, T3); stations for the context layer add `TYPE IN ('AAB','HB')` (T3).
5. **`seedUnit(station)`** — exactly the rule of §2.1 (SHA-1 over `"avl-demo-v1:<salt>:<GlobalID>"`, the
   258-mix, the 100-state split, the report split, the phase). `demoFleet(stations, t0)` → units with
   `generated: true`, `lane: "generated_demo_fleet"`, no heading, speed 0. **No other seed path exists.**
   A station with a null `GlobalID` is skipped and counted (*"n stations without a GlobalID — no unit"*).
6. **`fixAgeSeconds(unit, now)`** — for the customer's AVL: `now − fixTime` from the **mapped fix-time
   field** (never the fetch time, never `created_date` / received time, T11); a null fix time is
   `Infinity` (stale, *"no fix time"*). For the demo fleet: §2.1's formula. **`band(age, cadenceS,
   staleAfterS)`** → `fresh | late | stale`.
7. **`normaliseAvl(rows, config)`** — the connector (§3.2): maps the configured fields; status through the
   **codebook** to `{ state, sub }`, an unknown code → `Unmapped` (T12); kind/type from the configured
   fields or the roster join by unit id; heading in degrees clockwise from north, `null` when absent;
   coordinates from the geometry (`outSR=4326`), a null or (0, 0) geometry → *not placed*, counted, never
   ranked (T10). `avl_key = "your_avl:" + unitId`; a duplicate unit id keeps the **newest fix** and counts
   the duplicate on the feed line.
8. **`fleetFigure(units, { kind, type, rule })`** → per lane `{ freshOfAvailable: [n, m], assigned,
   enroute, onscene, oos, unmapped, online, late, stale, fixAge: { avg, median, oldest } }`, and the same
   by kind/type. **Lanes are never summed.**
9. **`haversineKm(a, b)`** with `R = 6371.0088`. **`rankNearest(units, target, { kind, type, rule, lane
   })`** → candidates = `state === "Available"` and placed and kind/type matching (`exact`, or `atLeast`:
   same kind, numbered type ≤ the chosen number); sort by km, then `unit_id`; **stale units are kept**.
   Returns `{ ranked, total, sentence }`; the sentence is §2.1's template, built from the ranked lines —
   tested word for word against §4.8.
10. **Targets.** WFIGS incidents (`POOState='US-CA' AND IncidentTypeCategory='WF'`, `outSR=4326`,
    T6, T7); `defaultTarget(incidents)` = largest `IncidentSize` with `PercentContained IS NULL OR < 100`;
    map point `{ lon, lat, setAt }`. A target incident missing from a later poll keeps its last position
    with §2.10's copy.
11. **Water drops.** `dropStartTime IS NOT NULL AND dropStartTime >= TIMESTAMP '<now − 7 d, UTC>'` paged (T4; 255
    rows carry no time and would sort first); a drop outside California is kept and labelled *"outside
    California (mutual aid)"*; time of record = newest
    `dropStartTime`, layer write = `editingInfo.lastEditDate` — both on the feed line (T18). Never a target,
    never in a figure.
12. **Regions** (context): Fire MARs with `outFields=OBJECTID,CalOESRegion` **only** (T14);
    `regionOf(point)` by ray-casting for the target line (*"Cal OES Fire Region 2"*).
13. **Exceptions.** `exceptions(units)` → stale (state ≠ Out of Service) · Out of Service · Unmapped, with
    counts; the pill's text and the isolate filter come from here.
14. **Local stores.** Marks and the follow list: `localStorage` keys `avl:v1:marks`, `avl:v1:follow`,
    `avl:v1:connector`, `avl:v1:staleAfter` — every read and write in `try/catch`, a `Map` in the suites;
    marks capped at 200 with the cap message. **There is no write to any service.**
15. **Exports.** `summaryModel(state)` → §2.10's print structure; `unitsCsv(state)` → §2.10's columns with
    the `#` header rows. Both carry the notice text verbatim and the generated-lane line when the demo
    fleet is on.

### 5.3 `typing.mjs` — kind and type names, dated

`KINDS = [{ kind: "Engine", types: ["1","2","3","4","5","6","7"] }, { kind: "Hazmat unit", types: [] },
{ kind: "Ambulance", types: [], levels: ["BLS","ALS"] }]`,
`EXTRACT = "NIMS RTLT and NWCG typing names, extract of 2026-10-21"`, and `atLeast(type, chosen)` (a lower
number is a higher capability). **Names and order only** — no pump, tank or crew figures (a sibling's
device). A connected roster may add kinds; an unknown kind is listed as it arrives.

### 5.4 `layers.mjs` — the map spec

`layers.json`-shaped (genuine ESRI Web Map JSON, EPSG:4326), held in `layers.mjs` and compiled to MapLibre
there. `baseMap` is the catalog's `vt-gray-dark`, resolved through the vendored `basemaps.js` — never a
style URL written by hand. Operational layers (top first): `sel-halo` · `target` · `rank-lines` ·
`stale-rings` · `units-your-avl` · `units-demo` · `drops` · `incidents` · `stations` (off) · `fire-mars`
(off). Two renderers in full (the rest follow §2.5b):

```jsonc
{ "id": "units-demo", "title": "Demo fleet — GENERATED (at real CAL FIRE stations)", "layerType": "GeoJSON",
  "layerDefinition": { "drawingInfo": { "renderer": {
    "type": "uniqueValue", "field1": "avl_state", "field2": "avl_shape", "fieldDelimiter": ",",
    "uniqueValueInfos": [
      { "value": "available,circle", "label": "Available — engine",  "symbol": { "type": "esriSMS", "style": "esriSMSCircle", "color": [57,217,138,255],  "size": 10, "outline": { "color": [196,165,255,255], "width": 1.5 } } },
      { "value": "available,square", "label": "Available — other kind", "symbol": { "type": "esriSMS", "style": "esriSMSSquare", "color": [57,217,138,255], "size": 10, "outline": { "color": [196,165,255,255], "width": 1.5 } } },
      { "value": "enroute,circle",   "label": "Assigned — en route", "symbol": { "type": "esriSMS", "style": "esriSMSCircle", "color": [245,166,35,255],  "size": 10, "outline": { "color": [196,165,255,255], "width": 1.5 } } },
      { "value": "onscene,circle",   "label": "Assigned — on scene", "symbol": { "type": "esriSMS", "style": "esriSMSCircle", "color": [74,163,255,255],  "size": 10, "outline": { "color": [196,165,255,255], "width": 1.5 } } },
      { "value": "oos,circle",       "label": "Out of Service",      "symbol": { "type": "esriSMS", "style": "esriSMSCircle", "color": [138,143,152,255], "size": 10, "outline": { "color": [196,165,255,255], "width": 1.5 } } }
    ],
    "visualVariables": [
      { "type": "opacityInfo", "field": "avl_opacity", "stops": [ { "value": 0.45, "opacity": 0.45 }, { "value": 1, "opacity": 1 } ] }
    ] } } },
  "popupInfo": { "title": "{unit_id} — GENERATED (demo fleet)", "fieldInfos": [
    { "fieldName": "avl_kind_type", "label": "Kind / type", "visible": true },
    { "fieldName": "avl_state_text", "label": "State (NIMS)", "visible": true },
    { "fieldName": "avl_fix_text", "label": "Fix age", "visible": true },
    { "fieldName": "avl_km_text", "label": "Straight-line to target", "visible": true },
    { "fieldName": "station", "label": "At (real CAL FIRE station; unit generated)", "visible": true } ] } }
```

(The remaining `uniqueValueInfos` — every state × shape pair — follow the same pattern; the `units-your-avl`
layer is the same renderer with a `#0e1116` 1 px outline, plus `{ "value": "<state>,triangle" }` entries and
a `rotationInfo` visual variable on `avl_heading`, `"rotationType": "geographic"`.)

```jsonc
{ "id": "drops", "title": "CAL FIRE helicopter water drops — last 7 days (events, not positions)", "layerType": "GeoJSON",
  "layerDefinition": { "drawingInfo": { "renderer": {
    "type": "classBreaks", "field": "avl_drop_age_h", "minValue": 0,
    "classBreakInfos": [
      { "classMaxValue": 24,  "label": "Drop in the last 24 h", "symbol": { "type": "esriSMS", "style": "esriSMSCircle", "color": [63,169,245,255], "size": 5, "outline": { "color": [14,17,22,255], "width": 0.5 } } },
      { "classMaxValue": 168, "label": "Drop 1–7 days ago",    "symbol": { "type": "esriSMS", "style": "esriSMSCircle", "color": [63,169,245,110], "size": 4, "outline": { "color": [14,17,22,110], "width": 0.5 } } }
    ] } } },
  "popupInfo": { "title": "Water drop — {unitId}", "fieldInfos": [
    { "fieldName": "incidentName", "label": "Incident (as recorded)", "visible": true },
    { "fieldName": "avl_drop_time_text", "label": "Drop started", "visible": true },
    { "fieldName": "dropDurationSeconds", "label": "Duration (s)", "visible": true },
    { "fieldName": "avl_drop_note", "label": "Note", "visible": true } ] } }
```

`avl_drop_note` is always *"A drop event — not the aircraft's position now."* `avl_*`
fields are materialised by `fleet.mjs` (never Arcade). `outFields` lists §3.1's fields only.

### 5.5 `index.html` — the shell and the loop, in order

1. **Shell** per §2.2: the full-bleed map; the pinned title + vitals card (resizable by pointer **and**
   keyboard, `V` collapses, never closes); the exception pill; the dock; four non-modal tool windows and the
   *Connect your AVL* modal. `map.resize()` after every card resize that changes the map's box (none should;
   assert it). A global error handler; a favicon; `file://` refused with a one-line message.
2. **Map + controls.** `mountMapControls(null, { container: <map section>, catalog, theme: { mode: "dark" },
   themeBasemaps: { light: "vt-gray", dark: "vt-gray-dark" }, recommendedExtras: ["usgs-imagery-topo",
   "usgs-topo", "opentopomap"], layers: descriptors, topLayers: ["sel-halo", "target", "rank-lines"],
   onRestyle, onFit, onToggleLegend, legendOpen, closePopup, onError })` — **no `tools`, no `scale`** —
   then `new maplibregl.Map({ style: controls.initialStyle(), transformRequest:
   basemapTransformRequest(catalog), preserveDrawingBuffer: true })` and `controls.setMap(map)`. `onRestyle`
   re-adds the app's sources **only when one is missing**, then `controls.applyLayerState()`. Identify
   clicks return early while `controls.isBusy()`.
3. **Boot.** Read the deep link (`target`, `kind`, `type`, `rule`). Load stations → seed the demo fleet;
   load incidents, drops and regions in parallel; read the local connector config and, if present, the
   customer's AVL. With no deep link pick the default target (§5.2 step 10) and rank.
4. **Rank** on every target or picker change: `rankNearest` → the sentence, the ranked lines, the rank
   lines on the map (dashed, labelled *"<km> km straight-line"*), the target ring, the flash of the first,
   the URL, the vitals headline. **A poll re-ranks in place** (fix ages and states change) but never
   re-targets, re-zooms or re-flashes.
5. **Map click.** On a unit → its popup (registered as `closePopup`). On an incident → it becomes the
   target. On empty map with the Nearest card open → a map-point target. Otherwise identify.
6. **Clocks.** One `requestAnimationFrame`-throttled 1 s tick re-ages every visible fix-age label and the
   follow card; bands re-evaluate on the tick (a fresh unit turns late on screen without a poll).
7. **Poll** each lane on its cadence (`setTimeout` chains, not `setInterval`, so a slow fetch cannot stack):
   your AVL at its stated cadence, demo fleet re-issue at 60 s, incidents 5 min, drops 2 min. Failure keeps
   last-good and degrades the feed line only.
8. **Cards.** Units (chips, *n of N*, adopt / release), Follow (detail + local list), Status (fleet figure
   by kind/type, fix-age stacked bar, the seed proportions, the stale threshold control), Connect (§3.2
   form + roster upload with the upload rules: identity columns dropped and named, blank coordinate never
   zero — though the roster carries no coordinates, the rule stands).
9. **Exception pill** from `exceptions()`; click isolates on the map and in the Units card; again releases.
10. **Exports.** *Situation PDF* renders §2.10 into a print sheet (map image from
    `map.getCanvas().toDataURL()`), then `window.print()`. *Units CSV* downloads a Blob.
11. **Legend** — bottom-left, one-colour `linear-gradient` fill; click hides a class, shift-click isolates,
    `Esc` clears, each row *n of N*; no figure changes.
12. **Esc chain** exactly as §2.5. **Keyboard** exactly as §2.7.

### 5.6 `server.mjs`

Static files only; imports only `fs`, `http`, `path`, `url`; steps to the next free port (bounded, and says
so); path-traversal guard tested with encoded payloads; correct `Content-Type` for `.mjs` / `.js` / `.json`
/ `.png`. **No proxy** — which is one reason the keyless ADS-B sources (no CORS) are not bound (§3.3).

### 5.7 Vendor the map controls

```bash
cd strata
pnpm install && pnpm -r build                      # workspace packages resolve from dist/
pnpm --filter @strata/map-controls build
node packages/map-controls/scripts/vendor.mjs      <absolute path of this recipe's app/ folder>
node packages/map-controls/scripts/check-drift.mjs <absolute path of this recipe's app/ folder>   # must print OK
```

Import `./map-controls/map-controls.js` and `./map-controls/basemaps.js`; the thumbnails resolve without
`setThumbBase()`.

### 5.8 The prompt-script — the successive prompts

```
A. Vendor the map controls (§5.7); check-drift OK.
B. Write typing.mjs (§5.3) and fleet.mjs (§5.2); write test-fleet.mjs against the live services, inverting
   every trap of §4.9 on purpose and re-computing the §4.8 reference reading (ids, kinds, states, distances
   exactly; fix ages by formula at the suite's own clock).
C. Write layers.mjs (§5.4) and index.html (§5.5) — the full-bleed map, the controls, the pinned title +
   vitals card, the dock and the four tool windows, the default target and its ranking.
D. Add the map-point target, the ticking clocks, the polls with last-good, the exception pill, the follow
   card and list, the recommended marks — LOCAL — NOT SHARED.
E. Add Connect your AVL (field map, codebook, cadence, stale threshold, roster upload) and drive it with
   fixtures/last-known-locations.json in the offline suite only.
F. Add the situation summary print sheet and the units CSV (§2.10); the legend; the Esc chain; the deep link.
G. Write test-render.mjs (node --check first) and drive.mjs (§6); screenshot; write README.md.
H. Walk the gate in §6.4. Harvest §7 into strata/docs/troubleshooting.md and regenerate the help site.
```

**The builder must refuse to:** move a generated unit, give it a heading or a speed, or place one anywhere
but a published station point; generate any unit in the Your AVL lane; sum the demo fleet and a real feed
into one figure; drop the *generated* label from any marker, row, line or export; treat a poll time or a
received time as a fix time; hide a stale unit from a ranking; rank a unit that is not Available, or one
whose status code is unmapped; call any distance drive-time, travel time, ETA or "closest by road"; draw a
route; add a status control, a dispatch button or any write; bind CAL FIRE's aircraft-tracking view, Cal
OES `FireStations`, the Cal OES fleet snapshot or roster as a live lane; bind an ADS-B source; print a
mutual-aid region's contact fields; show pump, tank or crew definitions; claim EIDO interoperability; add a
Wall button, rotation, a time slider, a track replay, an incident rail, an address search or a public view;
assume any OID; hand-edit `map-controls/`; mount a style URL on the map.

## 6. Verify the app — in its own terms

### 6.1 `test-fleet.mjs` — live (target ≥ 150 assertions)

- **Service contracts** for every §3.1 layer: identity, **the OID read from metadata** (`OBJECTID` on all
  four bound layers today, read never assumed — and the roster's `ObjectId` asserted to differ, T1), the
  native `sr` (3310 · 3857 · 4269) and `outSR=4326` geometry inside California, page size, count vs ids,
  and the empty-state shape of each live feed (`features: []`, HTTP 200).
- **Each trap asserted present, on purpose** (every row of §4.9): the stations layer holds decommissioned
  rows and non-station types; the drops layer's history reaches 2024 and 255 rows carry no `dropStartTime`;
  drops exist outside California's longitude range; `'UNKNOWN'` incident names exist; WFIGS California
  rows include `RX` and 100 %-contained rows; the aircraft-tracking view and `FireStations` answer HTTP 200
  + `{error:{code:499}}`; the Cal OES fleet snapshot's newest `Position_TimeStamp` is 2024-08-16 and its
  `Status` values are `0`/`2`/`3`; the roster has no date or fix field.
- **The reference reading, re-computed** (§4.8) through `fleet.mjs` itself: 931 stations → 931 units; the
  kind/type split, the state split and the reporting split **exactly** as §4.8; the first three unit ids;
  for each §4.8 target the five ranked unit ids and their km **exactly**; the sentence **word for word**
  with the suite's own fix ages.
- **Arithmetic**: haversine against known pairs (0 km for identical points; one degree of latitude =
  111.195 km on R = 6,371.0088); bands at the edges (60 s fresh, 61 s late, 300 s late, 301 s stale);
  `atLeast` (Type 1 qualifies for "Type 3 or higher", Type 4 does not; a kind with no numbered type only
  exact); the codebook (an unknown code is Unmapped and never ranked); lanes never summed.

### 6.2 `test-render.mjs` — offline (target ≥ 200 assertions)

`node --check` the shipped module first (and a negative test: a duplicate `const` must fail and name the
line). Boot the real `index.html` body against the DOM + MapLibre stub (faithful `setStyle` / `styledata` /
`idle`) over synthetic payloads, and drive: the default target and its five lines; picker change → the
vitals headline follows; *or higher capability* widens the candidates; a kind with no numbered type hides
the rule; a stale nearest → the two-unit sentence; no candidate → §2.10's copy with the counts; map-point
target; target incident vanishing on a poll → kept with the copy; **a poll never re-targets, re-zooms or
re-flashes**; the 1 s tick turns a fresh label late without a poll; a failed poll keeps last-good and ages
on; the exception pill text, isolate and release; Units chips and *n of N*; adopt / release; follow and the
local follow list; mark recommended → the toast, the list, the cap message at 201; **the connector** over
`fixtures/last-known-locations.json`: fix age from the fix-time field and not `created_date`, a null fix time
→ stale *"no fix time"*, an unmapped code → Unmapped and unranked, a (0, 0) geometry → not placed, a
duplicate unit id keeps the newest fix, the roster join and its *n of N typed* line, identity columns
dropped and named, both lanes on the vitals card **as two lines**; demo lane off → *"Demo fleet off."*;
**every demo-fleet marker popup, row, card line and export line carries "GENERATED"**; **no "drive",
"travel time" except in the negation, "ETA" or "route" anywhere in the DOM or the exports**; the summary
model's banner on every page and the CSV's `#` rows and columns; no status control exists; Esc order;
keyboard; card resize by keyboard.

### 6.3 `drive.mjs` — real headless Chrome over CDP (target ≥ 150 assertions)

Drive the signature loop on live data; screenshot the first screen (**the app opens on its signature**: a
target, the sentence, five ranked lines with their clocks, the rank lines, the pinned vitals — or, with no
wildfire incident, the designed empty state), a second target clicked, the picker changed to Engine Type 1
(a stale nearest), the Units card isolated by the exception pill, the Follow card ticking, *Connect your
AVL* open, the situation summary print sheet, both themes, the open basemap gallery and the phone layout.
Plus:
- **Map controls conformance** — `runMapControlsConformance({ tools: {}, expect: { scale: false, minLayers:
  1 } })`; its passed / failed counts join the total. The dock holds exactly four buttons and none of them
  is layers, basemap or legend.
- **Basemap** — the gallery lists all 33 catalog entries (Recommended + More); no request to a host matching
  `BASEMAP_DENY`; `styleDelegateUrls(map.getStyle())` all match `BASEMAP_HOSTS`; theme swap moves
  `vt-gray-dark` ↔ `vt-gray`; an explicit pick survives a theme swap. Screenshot the reference target on
  `osm-dark` and `vt-gray-dark` and keep the pair the screenshot supports; sample the stale ring against the
  ground in both (≥ 3:1).
- **Liveness** — block the WFIGS host mid-session (`Fetch.enable` + `Fetch.failRequest`): the incidents and
  the ranking stay, the feed line says *refresh failed … showing …*, the clocks keep ticking; unblock →
  recovers. Fulfil one drops poll with HTTP 304 and an empty body → treated as a failure (T5), not as zero
  drops.
- **The connector against a real live feed (test-only)** — connect San Diego MTS `MTS_AVL/0` (§3.3) through
  *Connect your AVL* with `unitId = vehicle_id`, `fixTime = gps_timestamp`, `kind = route_type`, no status
  field: every vehicle the feed returns renders (count varies with service hours — 400-odd by day, 41–120
  at night, re-probed 2026-10-22; assert > 0 and print it) in the Your AVL lane with ticking fix ages from `gps_timestamp`; the vitals
  card says *"no status field — this feed cannot say which units are available"*; every unit is Unmapped and
  **none is ranked**; the demo fleet turns recessive; the two lanes stay two lines. The config lives only in
  `drive.mjs`; the shipped app never names MTS.
- **Empty states** — fulfil the WFIGS query with `features: []`: the empty-feed copy, no target, the card
  asking for a map point; then a map click ranks from the point. Fulfil the drops window with `features:
  []`: the drops empty copy.
- **Software compositor** — one run with `--disable-gpu`: no floating card paints a blank box.
- **Geometry** — no tool card covers the cluster or the open drawer; the dock never covers the attribution;
  the vitals card resizes by keyboard and the map canvas box does not change; on phone width the vitals
  strip and the dock leave the cluster clear.

### 6.4 The gate — the emergency checks, every one

- [ ] **Freshness on screen** for every feed — time of record, time of fetch, cadence — and **every unit
      carries its own fix age as a clock**; a forced refresh failure keeps last-good data (§6.3).
- [ ] **The empty states render** — no wildfire incident, no drops in the window, no candidate of the
      chosen type; **Your AVL renders empty with its citation** in the demo (§6.2, §6.3).
- [ ] **Every local state says "LOCAL — NOT SHARED"** — recommended marks, the follow list, the map-point
      target, the connector config, the stale threshold, both exports — and both exports open.
- [ ] **Every seeded record is labelled generated** — every demo-fleet marker popup, row, card line, the
      vitals lane label and both exports; the demo lane is never summed with a real lane.
- [ ] **No screen claims authority** — the notice on the pinned card, the banner on every summary page, the
      notice in the CSV; **no status control and no write path exist**.
- [ ] **Distance labelled straight-line** on the card, the rank lines, the PDF and the CSV column; no
      drive-time, route or ETA word except in the negation.
- [ ] **A stale unit is ranked, not hidden**, and the sentence names the nearest fresh unit when the nearest
      is not fresh.
- [ ] **Never silently truncated** — *+N more of M*; *n of N* on every list; mark cap prints.
- [ ] **The standard map controls** — cluster in order, no tools, gallery with the full catalog,
      `check-drift` **OK**, conformance green, a screenshot of the open basemap gallery in the handback.
- [ ] **No deny-listed basemap request**; basemap from the catalog; theme swap works.
- [ ] **English only**; no `lang-switch`; LTR.
- [ ] **The build used no private file except `.private/data_sources/data_sources_*.md`** — and in fact none:
      every URL is in §3.
- [ ] **The first screen answers the question** — a target, the nearest available units of a type with
      their straight-line distances and fix ages, and FRESH *n* of *m* available, by screenshot.
- [ ] Three suites green; the README states **N assertions (a live + b offline + c browser)**, the date, the
      run command, the honest limits and anything unverified.

**Honest limits to print in the README.** The fleet on screen in the demo is **generated**: real station
points, seeded kinds, states and fix ages; it measures nothing and never moves. No live unit position is
published openly for California, so the headline lane stays empty until a customer connects its own AVL.
Distances are great-circle from the incident's point of origin to a unit's last fix — a ridge, a river or a
closed road is invisible to them; CAD and its run cards decide timeliness. Fix age is only as good as the
feed's own fix-time field; a feed that stamps the upload time as the fix time hides its own staleness. The
kind/type list is a dated extract of names. CAL FIRE stations are CAL FIRE and contract-county stations,
not every municipal station. Water drops are events written about a minute after each drop, not positions — an aircraft between
drops is invisible. The
marks and the follow list are one operator's, in one browser, until exported.

## 7. Harvest into `strata/docs/troubleshooting.md`

Add each as *symptom → cause → guard*, marked, after the build confirms it (grep the file first — a trap
already recorded is cross-referenced, not restated), then regenerate the help site with
`python3 strata/docs/help/build_site.py`.

**Data traps** `[data]`
1. **A layer named "AVL" that is not AVL** (§3 *Field semantics*). Cal OES's "Fire Resource AVL" is a 2022
   assignment roster of 258 engines geocoded to their host departments — no fix time, no position fix; its
   sibling "Fire and Rescue Fleet" is a one-time August 2024 vendor dump whose `Status` is a numeric vendor
   code (`0`/`2`/`3`), not a state. Across California's public ArcGIS Online layers named "AVL" or "Last Known
   Location(s)", one is live (a transit fleet), one is frozen at 2024, one is empty and one holds a single
   undated point. Guard: a vehicle-position layer is live only if it carries a fix-time field whose newest
   value is minutes old at two probes ten minutes apart; a name is not evidence.
2. **The poll time is not the fix time** (§3). Esri's own Velocity documentation warns the data may be older
   than the poll that fetched it, and the location-sharing schema separates the device's fix time
   (`location_timestamp`) from the server's receipt (`created_date`). An app that ages a unit from the fetch
   — or from the receipt — shows a silent unit as fresh. Guard: age every unit from its own fix-time field;
   a null fix time is stale, never fresh. (Cross-reference *the feed is up but the number is old*.)
3. **An event log mistaken for a live position feed — and a quiet layer mistaken for a stalled one** (§3).
   CAL FIRE's helicopter water drops are live, dense and keyless — and are drop **events**, with full history
   since 2024-06, 255 rows with no time, and drops outside California. A morning probe saw the layer
   unchanged for 34 minutes with the newest drop 13 h old and called it batch-updated; the afternoon probe
   watched one drop land in the layer **64 s** after it happened — the quiet was no flying. Guard: window by
   the event time (`IS NOT NULL` first), label *"events, not positions"*, show the event time and the layer's
   write time separately, and never infer a pipeline cadence from a quiet window.
4. **A layer answered an unconditional query with HTTP 304 and an empty body** (§5). The water-drops layer
   returned `304` with no body, once (11:31Z), to a request that sent no `If-None-Match` /
   `If-Modified-Since`; three later reads were 200. Guard:
   a 304 to an unconditional request, or any empty body, is a failed read — keep last good; never read it
   as zero rows.
5. **A public view that dies by being unshared answers `499`, and the org's directory stops listing it**
   (§5). CAL FIRE's aircraft-tracking view — three sparse rows in July — now answers HTTP 200 +
   `{"error":{"code":499}}` and is absent from the org's anonymous services list. Guard: cross-reference the
   existing *renamed service answers 499* entry; add that a vanished directory entry plus a 499 means
   "withdrawn", and the lane renders gated with its citation.
6. **An initial-attack feed that mixes confirmed incidents with unconfirmed reports** (§3). Cal OES's WFTIIC
   initial-attack layer is live and keyless, but most of its rows are PulsePoint, CHP-CAD or satellite
   reports with no IRWIN id, and its IRWIN ids are bare lower-case where WFIGS braces them upper-case. Guard:
   label the source of every point, never call a report a fire, normalise the id before any dedupe.
7. **A statewide station layer is not every station** (§3). CAL FIRE's facilities layer holds CAL FIRE and
   contract-county facilities — 1,617 rows, 51 decommissioned, 30 `TYPE` codes, 931 active fire stations —
   in EPSG:3310; its `TYPE` labels live in the layer's own coded-value domain (no other document lists
   them), and its `COUNTY` values break their own domain (`'Kern'` beside `'Los Angeles County'`). Guard:
   filter `FACILITY_STATUS='Active'` and the station types, read labels from the domain, strip `' County'`
   before a join, request `outSR=4326`, and label the coverage on every figure that counts stations.

**App and library gaps** `[core: open]`
8. **No fix-age primitive** — every live-position app hand-writes "age from the record's own time, band it
   against a stated cadence, tick it every second without a poll". Candidate: a `fixAge` helper and a
   `freshness` visual variable in `@strata/core-map` (opacity + ring by band), next to the `freshness` block
   the file already asks for (cross-reference *freshness is re-implemented in every app*).
9. **No nearest-of-a-type primitive** — rank available features of a kind/type by great-circle distance
   with stale candidates kept and labelled. Candidate: `nearest(points, target, { filter, keep })` in
   `@strata/processing` with a straight-line label contract; a `nearest-card` widget once a second recipe
   needs one.
10. **`showHide` cannot toggle** — the dispatcher reads `to` + `hidden`; a dock button that opens and closes
   the same window needs a `toggle` option. Candidate: `showHide { toggle: true }`.
11. **The Phase 2 emitters are still pending** for `map` (`mapClick`), `button` / `controller`
    (`buttonClick`) and the `timer` mount — this recipe's connections 2, 10, 16–17, 20–24 and 26 run in the
    house build until they land.
12. **A generated lane beside a real one** — when the customer's AVL is connected, the demo fleet must draw
    recessive and default off. Cross-reference *a generated lane drawn at the same weight as the measured
    one takes the map over*; no new entry unless the build finds something new.
13. **Four widget candidates** shipped app-local with fallbacks — `unit-fleet`, `unit-vitals`,
    `nearest-card`, `follow-card` (§2.9). Promote under `COMPONENT-MANIFEST.md` §10.2 when a second recipe
    needs one. Worth recording on the `launchpad` template as an option: *"a pinned, un-closable vitals card
    is allowed in the live variant; the dock never holds the cluster's controls."*

## 8. Sources

**Standards and doctrine** (read for §1, 2026-10-21)
- FEMA, *National Incident Management System*, Third Edition (October 2017) — resource typing (pp. 6–7),
  resource inventory and tracking (pp. 10, 16), the Resources Unit's three states (Appendix A, pp. 91–92).
- FEMA, *ICS Form 219, Resource Status Card (T-Card)*, ICS forms v3.
- FEMA Resource Typing Library Tool (RTLT), v1.9.8 — *Engine – Fire (Pumper)* 4-508-1276 v1.2 (September
  2025, interim); *Ambulance Ground Team (BLS)* (September 2023 draft).
- NIFC, *Interagency Standards for Fire and Fire Aviation Operations* (Red Book), Chapter 14 (January 2023),
  p. 307 — wildland engine Types 1–7.
- Cal OES, *Operations Bulletin 1 — Closest Resources Concept* (April 2022); *California Fire Service and
  Rescue Emergency Mutual Aid Plan* (revised 1 February 2023), Part IX.B.c.
- NENA standards list — EIDO (NENA-STA-021.1b-2021, under revision; NENA-STA-024.1.1-2025). Cited only to
  retire the old EIDO claim.

**Market** (§1; pages read 2026-10-21) — Motorola Solutions PremierOne release notes 4.6.17 and 4.6.21,
Spillman Flex Mobile AVL datasheet; CentralSquare CAD; Mark43 CAD; Tyler Enterprise CAD specification;
Tablet Command; Intterra; Zetron AVL At-A-Glance; CompassCom; Esri ArcGIS Velocity (Samsara and Geotab feed
documentation), location sharing, Network Analyst closest facility; Samsara; Geotab; Verizon Connect;
Motive; Trackforce TrackTik; Genetec Security Center 5.12; uAvionix; FreeFlight; Watch Duty; ADS-B
Exchange; Traccar.

**Data** (all probed 2026-10-21; URLs in §3)
- CAL FIRE — Facilities for Wildland Fire Protection (Public View); Helicopter Water Drops (CAL FIRE
  aircraft only); Aircraft Tracking public view (token-gated).
- NIFC — WFIGS Incident Locations Current.
- Cal OES — Fire Mutual Aid Regions (public view); Fire & Rescue Fleet (August 15, 2024) layer 4; Fire
  Resource AVL roster (2022); `FireStations` (token-gated).
- Esri — location sharing / last known locations schema (documentation).
- adsb.lol, OpenSky Network, airplanes.live — recorded, not bound.
- The California inventory — `.private/data_sources/data_sources_ca.md`; national feeds —
  `.private/data_sources/data_sources_national.md`.

**Library** — `recipes/README.md` (recipe anatomy) · `recipes/COMPONENT-MANIFEST.md` (§2 layout nodes —
`panel`, `window`; §3 `controller`, `table`, `stacked-bar`, `upload`, §3b `mapControls`; §4 connections; §6c
theme-following basemap; §10 freestyle charter) · `strata/docs/guide/app-design.md` ·
`strata/docs/guide/building-apps.md` · `strata/docs/guide/map-controls.md` · `strata/docs/troubleshooting.md`
· `strata/docs/how-to/find-and-verify-data.md` · `strata/packages/map-controls/README.md` · the
`strata-app-build` skill.

*Esri, ArcGIS, Motorola Solutions, CentralSquare, Mark43, Tyler, Samsara, Geotab and the other products
named are used nominatively to identify their products and services; this app is not affiliated with or
endorsed by them. It sits beside the agency's CAD, radio and resource inventory of record and replaces none
of them.*
