# Recipe — The Picture (Emergency Common Operating Picture)

A reproducible path to an **incident-anchored common operating picture** for an EOC's Situational Awareness
section, built on strata-app-builder from live, keyless California and national public feeds. Pick an incident
in the left rail: it lights up, everything else dims, a straight-line ring is drawn round its point of origin,
and the dossier assembles **seven essential elements of information** — incident area, evacuation zones,
shelters, road closures, cameras, damage inspections, significant weather — each with its time of record, time
of fetch, cadence and one of four states, under one number: **BRIEFABLE n of 7** for the current operational
period. Verified updates, validations and snapshots stay in the browser, labelled **"LOCAL — NOT SHARED"**, and
leave as an ICS 209-shaped **SITREP draft** (PDF) and a **feed JSON**. A period bar replays only what this
browser actually recorded and what FIRIS actually published.

> **Scope (honest).** Beside command, never the system of record: not a warning originator, not CAD, not
> resource ordering, and its SITREP is not the ICS 209 of record. Every bound feed was probed on 2026-10-21 and
> its literal output is in §4. **Empty and "no feed here" are this app's normal states** — California published
> no damage inspections for 2026, the state's open-shelter list was empty, seven counties publish no evacuation
> zones, and emergency road closures have no keyless feed — so §2 designs those screens first. Nothing is
> seeded. Built on the house vanilla pattern; one map, with the standard map controls and the full keyless
> basemap catalog.

---

## 1. Study — what an operating picture is for, and who already sells one (research 2026-10-21)

**The one business question.**

> *For the incident I pick, what is around it right now — perimeter, damage, shelters, evacuation
> zones, closures, cameras, each with its age — and which of it is verified enough to brief this
> operational period?*

**The decision it drives.** **What goes into this operational period's briefing, and what to chase for
verification before it does.** The operator is the person in the EOC who assembles the situation
picture for the incident — in NIMS terms the EOC's Situational Awareness function or the Situation
Unit. The output is a briefing draft and a list of items still to validate. It is never a decision to
evacuate, dispatch or warn: those belong to the incident commander, to CAD and to the alert originator.

**The standard that governs it — and what the standard does not say.** I read the **NIMS doctrine,
Third Edition (October 2017)** in full text
(fema.gov/sites/default/files/2020-07/fema_nims_doctrine-2017.pdf, read 2026-10-21). FEMA's NIMS pages
(updated July and December 2025) still link this edition as current. **NIMS does not define a "common
operating picture" anywhere.** The phrase is not in its glossary or its body. The product category is
named after a concept the doctrine never specifies, so the app must not cite one. NIMS governs the
**activities underneath** the phrase, and those are this app's contract:

- **Situational awareness is built by "continually monitoring, verifying, integrating, and analyzing"**
  information (§IV, p.56).
- **Validation is a named step.** Staff "review data to determine if it is incomplete, inaccurate,
  embellished, outdated, or misleading" and "use a variety of sources to validate data" (p.56).
  **Outdated is one of the five failure tests.** That makes the age of every element a doctrinal
  requirement, not a nice-to-have.
- **A Situation Report is "confirmed or verified information"** (glossary p.70). Each one is "a snapshot
  of the incident status during the past operational period" (p.54).
- **The operational period is "typically 12 to 24 hours"**, as set in the IAP (glossary p.68). The
  planning cycle repeats "each operational period", "informed by ongoing situational awareness"
  (Planning P, p.106).
- **Essential Elements of Information (EEI)** are "important and standard information items, which
  support timely and informed decisions" (glossary p.64). The data-collection plan the IC, UC or EOC
  director sets lists them: incident area boundaries, jurisdictional boundaries, transportation status,
  critical-facility status and significant weather (p.55). **The app's roles are EEI, not "every layer
  we can find".**
- **In the EOC's ICS-like structure, the Situation Unit is elevated to a Situational Awareness section
  that reports to the EOC director** and "integrate[s] geospatial and technical information" (EOC
  Tab 2, p.120). The ICS Situation Unit "produces Situation Reports" with GIS specialists who "produce
  maps" (p.92). **That section is the user of this app.**

The briefing's shape comes from the **ICS 209 Incident Status Summary (FEMA v3)**, which I read on
training.fema.gov's ICS Forms page on 2026-10-21:

- **Who and when.** The Situation Unit Leader or Planning Section Chief prepares it "either once daily
  or for each operational period", "with the best possible, currently available, and verifiable
  information". EOCs are among its named readers.
- **The blocks this app can honestly pre-fill from public feeds:**
  - Block 7, size or area
  - Block 8, % contained
  - Block 11, time period from/to
  - Block 28, significant events, including evacuations
  - Block 30, structures threatened/damaged/destroyed, where a damage feed exists
  - Block 34, evacuation status
- **The blocks it cannot fill and leaves blank:**
  - Block 39, critical resource needs
  - Block 41, planned actions
  - Block 36, projected activity

  These are judgments the Situation Unit makes, not feeds.

**FEMA's Community Lifelines Toolkit v2.1 (July 2023) reports conditions by lifeline**, "recommended by
Situation Unit and validated by leadership". That is the lifeline board's question, so this app
borrows only the recommend-then-validate pattern. I read a county-hosted copy because FEMA's own PDF
returned an error.

**Not read, and so not cited:**
- ISO 22320:2018's definitions. The ISO OBP preview returned 403.
- NIMS's EOC Skillsets guide.
- **IRWIN** is an authenticated integration service. The public data is WFIGS, whose NIFC item pages
  say "Data are refreshed from IRWIN every 5 minutes" (incident locations) and "refreshed every 5
  minutes … may take up to 15 minutes to display" (perimeters). Records fall off after 3, 8 or 14 days
  without an update, depending on size. The app binds WFIGS and says it is downstream of IRWIN. It
  never claims an IRWIN integration.

**The market, read from the products' own pages (all read 2026-10-21; "not stated" means the page does
not say).**

*EOC and watch-centre platforms — where most "COPs" live.*
- **Juvare WebEOC / WebEOC Nexus** (juvare.com/webeoc, /products/boards, docs.juvare.com "types of
  boards"):
  - Boards are the product. The Significant Events map can be "embed[ded]… in the Event Reporting
    board".
  - The Situation Report board rolls sections up for approval and is "typically published at least
    once every 24 hours".
  - Its COP language appears only in a case-study headline.
  - It is **the system of record most EOC buyers already own**. This app coexists with it.
- **Veoci** (veoci.com/emergency-management/situational-awareness) offers "a virtual EOC" and "a single
  source of truth". GIS mapping is one bullet: "centralize communications, weather, maps, and ongoing
  tasks into one dashboard."
- **D4H** (d4h.com/features/emergency-gis-mapping, /status-boards):
  - "Easily create a common operating picture".
  - The map opens from the sidebar beside status boards.
  - The Situation Report's location is "pinned to the map". SITREP is listed as a feature name only.
  - It offers a public share link.
- **Noggin** (noggin.io/solutions/emergency-management): "Create a common operating picture"; "prepare
  custom sitreps, briefings, objectives, incident action plans"; the map is one of eight feature areas.
- **Hexagon OnCall Planning and Response**, now on octave.com: "allows agencies to maintain a common
  operating picture"; no map, SITREP or period handling is stated.
- **Esri**:
  - The ArcGIS Emergency Management Operations solution (doc.arcgis.com) is an Incident Status
    Dashboard of "maps, lists, charts, and gauges".
  - It is **the only vendor page that shows a concrete freshness mechanism**: "last update" times and
    a 3-minute refresh.
  - Public information goes through a separate Hub site.
  - **It is the stack the buyer may already own**, and this app runs on it.
- **Everbridge Visual Command Center** (everbridge.com/products/visual-command-center) "integrate[s]
  asset and risk data into a common operating picture" for "security and risk professionals". It
  briefs upward with a risk-events summary report, not a SITREP.
- **Dataminr** (Pulse for corporate security; First Alert for the public sector), **Samdesk** ("one
  evolving incident view"; "automated incident briefs") and **AlertMedia** ("visualize employees,
  assets, and risks in a common operating environment") are the **private watch centre's** detection
  and briefing layer. Their briefs are AI-generated or executive summaries, not ICS products.

*Map-first and incident-first products — the ones people actually trust.*
- **Watch Duty** (watchduty.org — how-it-works, code of conduct, solutions/public-safety, 2025 annual
  report published 2026-02-17):
  - **Trust:** reporting is done by "real people, not machines or crowdsourcing"; it "awaits an
    official report… from on-scene personnel"; "accuracy is more important than speed". Everything is
    discussed internally before it is published, and it pushes only when an incident "has a threat to
    life or property".
  - **Reach:** 8MM users during the January 2025 Los Angeles fires, and 16.8MM yearly active users.
    Reporting is done by 26 paid staff reporters and 292 volunteers.
  - **Corrected from the old study:** the "7.2M" figure is NBC News's 8 January 2025 number for
    2024's yearly users. It is not current.
  - **New since July:** Watch Duty now sells **"a common operating picture"** to public-safety agencies
    (Professional tiers, ArcGIS feature services, a Tablet Command integration, SOC 2 Type II). **The
    consumer benchmark has entered the agency market.**
  - Its pages state **no data-age display**.
- **Perimeter** (perimeterplatform.com):
  - "A True Common Operating Picture" for agencies, plus a no-sign-up public map.
  - Day-by-day incident replay.
  - "280+" agencies.
  - Changes "sync instantly", with no latency figure.
  - Offline operation is **not stated** on the page; the old study's "low connectivity" claim is not
    carried forward.
- **Genasys Protect**, formerly Zonehaven (genasys.com; help.genasys.com zone-status article):
  - It is **zone-anchored, not incident-anchored**.
  - California's status set is Evacuation Order, Evacuation Warning, Shelter in Place, Advisory,
    Evacuation Order Lifted and Normal, each with its own colour.
  - It has an agency console and a public map.
- **Intterra** (intterra.io): a "map-based connected ecosystem" for fire agencies with "create, view,
  and share incidents". It also runs FIRIS intel viewing through Next-Gen SCOUT (Cal OES FIRIS page)
  and public AwareUS / AwareCA apps.
- **Tablet Command** ("run incidents on a digital command board"; "71,000+" responders) and
  **Technosylva fiResponse** ("coordinate emergency response across all hazard incidents") are
  incident-anchored and on scene. They are command tools, not the EOC's picture.
- **TAK / CivTAK** (civtak.org) is team-awareness and position-centric. tak.gov was unreachable, so
  Cursor-on-Target is not cited from an official page.

*Open and public sources this app is closest to in pattern.*
- **Hazardscape** (hazardscape.ca) is Canadian and covers no California data. It is the one free
  aggregator that **prints its freshness**:
  - "issued … ago" counters
  - a 10-second CAP poll and 5-minute overlays
  - fires dimmed after 14 days without an update

  It also disclaims use for "life-safety decisions".
- **Caltrans QuickMap** (quickmap.dot.ca.gov FAQ):
  - The page refreshes every 3 minutes.
  - CHP, message-sign and chain-control layers update every 1 minute, and lane closures every 5.
  - Cameras update "every 20 minutes or less".
- **ALERTCalifornia** (UC San Diego): "more than 1,200" pan-tilt-zoom cameras. **The old study's "AI
  beats 911 more than 50% of the time" claim is not on the page and is retired.**
- **Ushahidi:** a role-limited under-review → publish workflow.
- **MapAction:** pre-prepared "core products" deployed in 24–48 hours.
- **Not opened** (blocked to our client, so not cited beyond what is shown above): **InciWeb** (403)
  and **fire.ca.gov incidents** (Access Denied).

**What the field shows (only what was read):**
- **Most COPs are boards with a map.** In 6 of the 10 EOC and watch-centre platforms read, the map is a
  widget or panel among boards.
- **No vendor page handles the operational period.** None of the 10 states any handling of it, and
  **none names the ICS 209**. The ICS-oriented ones stop at "ICS forms".
- **Freshness is a slogan.** All 10 say "real-time" or "near-real-time". Only Esri states a refresh
  interval and a last-update stamp, and only the public feeds (WFIGS, QuickMap, Hazardscape) publish
  cadences.
- **Verification is what public products sell** (Watch Duty, Genasys's "verified" public map,
  Ushahidi's review step). **No EOC platform page shows which element of the picture is verified and
  which is not.**
- **The documented failure is an alert, not a map.** On 9 January 2025 an alert meant for West Hills
  "was erroneously sent out to nearly 10 million residents across the County", and a second erroneous
  alert followed the next morning (LAist, 9 January 2025, updated 19 February 2025). This app
  originates nothing, and says so.

**The new number — what this app says that the benchmarks cannot.** For the selected incident and the
current operational period, the app shows **how much of the picture is briefable**: each essential
element is counted in one of four states.

1. **Validated this period** — an operator has passed it against NIMS's five tests.
2. **Current but unvalidated** — inside its source's own published cadence.
3. **Stale** — past that cadence.
4. **No feed here** — a gap, shown with its citation.

Each element carries its time of record, time of fetch and source cadence. Example: *"Perimeter
validated 14:05 · DINS no 2026 event layer · shelters 0 open as of 07:00 PT · 2 of 6 briefable."* No
platform read today shows the age of each element against its own cadence or separates verified from
unverified per element. None ties either to the operational period whose SITREP it feeds.

**Honest scope (never the system of record).**
- **Beside command, not in it.** The app sits beside WebEOC, CAD, IPAWS and the IMT's own ICS 209 in
  the incident's reporting system. It is not one of them.
- **The briefing export is a pre-filled draft** shaped on ICS 209 blocks, labelled *"draft — not the
  ICS 209 of record"*, for the Situation Unit to finish in its own system.
- **The verified feed and the validation marks are local to this browser.** They start empty, are
  labelled "local — not shared", and are exported as JSON and PDF.
- **Nothing is seeded.** The old app's two fake "verified" entries on real incidents are gone.
- **The question survives the write rule because it is a desk decision.** One person decides what goes
  into their briefing, and the briefing itself is the shared artifact. It leaves as an export, not as
  a shared write.
- **Optional write-back (§5 only).** Validated updates can go to the customer's own authenticated
  incident-log layer on ArcGIS. The signature loop never needs it.
- **Coverage that Step 2's probe records today:**
  - WFIGS incidents and perimeters, and the FIRIS combined perimeters: live.
  - DINS: absent for the 2026 season, with the newest event from November 2025.
  - California's open-shelter feed: live but empty; the state's older shelter layers are frozen.
  - Statewide evacuation views: live, with per-county coverage gaps.
  - Caltrans closures: live.
  - Caltrans cameras: live, with about a quarter serving a placeholder image.
  - USGS: live.
  - The CAL FIRE incidents API: live, but needs a proxy because it serves no CORS headers.

  So **empty and "no feed here" are the app's normal states, not edge cases**, and §2 must design them
  first.

**Buyer of record.** The **EOC director and the county or state emergency management office**. Their
Situational Awareness section or Situation Unit is the daily user. **Named second buyer: an industrial,
energy or giga-project watch centre** that needs the same picture of a public incident near its
operations. Its own site register and continuity plans are a sibling's question (§1.1).

**Market.** **California** — CAL FIRE / FIRIS, WFIGS, Cal OES, CHHS, Caltrans and USGS make it the
place where every role is **verifiable** against a live public source. That is not necessarily where
the buyer is. **English only.** The old design carried EN + Arabic/RTL. An internal EOC picture has no
second-language audience in this research, and any buyer's need for one is an **out-of-scope
finding**, not built. The capability sweep records *"i18n / bilingual — deliberately not used:
English-only product decision."*

**For the rebuild — kept, wrong, changed.**

*What the old app got right, and what is kept:*
- the incident as the anchor
- the selected incident lit and the rest dimmed
- a picture that assembles by role, each role showing its age and an honest "no feed here"
- the SITREP generated rather than re-typed
- the verified-feed idea, borrowed from Watch Duty's discipline
- the operational-period bar
- the catalog drawer

The research confirms each of these as a gap no platform fills.

*What it got wrong:*
- It **seeded two fake "verified" updates onto real incidents** with no label. That is the exact defect
  the NIMS validation step exists to prevent.
- It **carried a PUBLIC mode and a Wall** that belong to other products.
- It **replayed periods by filter**, not by snapshots it actually took.
- It **sorted by a "threat" score** that no field supports.
- It mounted MapLibre's zoom, a hand-built legend and OpenFreeMap.
- It **fanned out 13 tag-matched roles**, including contacts and mutual-aid boundaries. That is a layer
  list, not the EEI.
- It **cited figures that do not survive a re-read**: 7.2M users as current, the ALERTCalifornia
  "AI beats 911" claim, and Perimeter's "low connectivity".
- Its SITREP had no published shape.

*What changes:*
- **The anchor standard.** The picture is now anchored on **NIMS's situational-awareness and
  validation activities and the ICS 209 blocks**, not on a "COP" the doctrine never defines.
- **Roles shrink to the essential elements of information.** Each element carries a validation state,
  its age against its own cadence and the operational period it belongs to.
- **The SITREP becomes an ICS 209-shaped draft.** The pre-fillable blocks are filled and the
  judgment blocks are left blank, under the "draft — not of record" line.
- **Replay replays only snapshots this app took, or says it filters the local feed.**
- **The app is internal-only.** The PUBLIC mode and the Wall leave it.
- **The standard map controls arrive**, with the full keyless basemap gallery.
- **The drawer is regenerated at build** from the current California inventory. July's count of 2,339
  services is a lead, not a fact.

### 1.1 Sibling collisions (confirmed)

This app is anchored on **one incident, operated by one person at a desk**, and ends in **a briefing for
this operational period**. Every sibling below is anchored on something else. Where a device belongs to a
sibling, it is barred here.

**The watch wall** watches the whole jurisdiction unattended through a shift. It owns:
- the rotating stage
- the escalation interrupt with its Hold
- the shift brief
- wall mode

This picture is operated, not watched: it has no rotation, no interrupt and no wall toggle. Its
briefing is per incident per operational period, never per shift.

**The lifeline board** owns:
- the eight Community Lifelines, each with a suggested-then-confirmed colour chip
- the cascade lens

This app never colours a lifeline and has no confirm/override chip. Its validation mark says only that
an element passed the NIMS tests, never what a lifeline's status is.

**The unit tracker** is anchored on units. It owns:
- availability
- the age of each fix
- the nearest available unit of a type
- the follow card

This app shows no unit positions and recommends nothing.

**The data exchange** is anchored on sharing agreements. It owns:
- the grant matrix
- declaration-triggered activation
- data requests

It does not read this app's catalog, and this app shows no agreements.

**The hazard analyzer** owns:
- the drawn, buffered or imported zone
- the exposure ledger of people, buildings and assets counted inside it

This app has no drawing tool for a what-if zone and counts no exposed population. Its roles are what is
published around the incident, not what is inside a modelled footprint.

**The public crisis map** is the public surface. It shows official sources only, with a clickable class
legend. This app is **internal and has no public view**. Its feed may hold unvalidated items, which is
exactly why it must never be published.

**The evacuation lookup** owns:
- the address-to-zone card
- the nearest open shelters for one address

This app has no address search. It shows zones and shelters only as roles of the incident.

**The damage viewer** owns, after the event:
- counts by damage class
- the photo-first pager

Here damage points are context during the event, counted only as ICS 209 block 30 totals where a feed
exists.

**The after-action story** owns:
- the narrative of a closed incident
- warning lead time

This app's period bar replays the open incident for the next briefing, never a closed one's story.

**The CAP console** owns:
- the alert timeline
- the CAP 1.2 draft composer

This app originates no message, has no compose or send control, and shows issued alerts only as context.

**The mutual-aid board** owns typed resource request lines. ICS 209's critical-resource-needs block is
left blank here, never drafted.

**The site-risk app** owns a customer's own site register and the invoke / pre-stage / watch marks. A
private watch centre uses this app for the public incident and that one for its own sites.

**The defensible-space programme** is pre-season and has no live incident.

**Across categories:** the utilities operator's de-energization lens and PSPS notice never appear.
Health has already ceded the live incident clock to this category.

## 2. UI design spec

**Template: `open-design`** — "incident-anchor". Designed under the freestyle charter
(`recipes/COMPONENT-MANIFEST.md` §10). No library silhouette anchors a whole picture on one selected record,
so none is adapted here; the skeleton below is written out in full so a builder never needs to look anything
up. **Build path: the house vanilla pattern** (`strata/docs/guide/building-apps.md` §1). The `AppLayout` in
§2.3 is the record of the design for the React path; §5 builds the same design as a no-build app.

### 2.0 The boundaries this design is built inside — rules, not prose

These hold on every screen and in every export. A builder who finds one of them inconvenient has found a
defect in the build, not in the rule.

1. **Beside command, never the system of record.** The app reads public feeds and writes to none of them.
   Nothing it does changes a source another user reads. Everything an operator does that feels like a
   write — a verified update, a validation mark, a snapshot — is **held in this browser**, labelled
   **"LOCAL — NOT SHARED"** wherever it is shown and in every export, and leaves only as an export the
   customer's own system can ingest: **SITREP draft as PDF** (browser print) and **feed as JSON**. An
   optional write to the customer's **own** authenticated ArcGIS incident-log layer is documented in §5.9;
   the signature loop never needs it and the app is complete without it.
2. **Never an authoritative channel.** It is not a warning originator (IPAWS / WEA / EAS and the National
   Weather Service are), not CAD, not a resource-ordering system, not a damage assessment of record, and
   its SITREP is **not the ICS 209 of record**. The notice bar says so on the face of the app, naming what
   *is* of record — the incident management team's ICS 209, the issuing county for each evacuation zone,
   NWS and IPAWS for alerts — and every export repeats it word for word.
3. **Nothing seeded.** This app has one proprietary lane — the EOC's own verified updates — and it is
   **local state that starts empty**: *"No verified updates for this incident — local to this browser."*
   There is no seed function, no sample entry and no demo incident. A feed that fails renders its failure;
   it is never replaced by invented geometry. If a future build ever seeds anything it must meet all four
   conditions — seeded · derived from published records or aggregates, never invented geometry · filtered
   so it cannot attach to the wrong feature · labelled generated on screen and in exports — and it must
   never enter a counted figure. This recipe seeds nothing, so that clause has no customer here.
4. **Every live number shows its age.** Each feed carries **time of record** (the newest record time the
   source publishes), **time of fetch** and its **polling cadence**, on screen. "Live" means *polling at
   that cadence*. A failed refresh **keeps the last good data** and degrades only the freshness indicator
   (*"refresh failed 14:07 — showing data fetched 14:02"*). Never a blank map mid-shift.
5. **Empty and "no feed here" are designed screens, and they are different screens.** *Empty* means the
   feed answered and has nothing ("0 shelters open in the California Open Shelters list as of its 07:00 PT
   rebuild"). *No feed here* means no public feed covers this place or this element, and it carries its
   citation ("Merced County publishes no evacuation zones to the statewide aggregation — check the county").
   Empty is a current state; no-feed-here is a gap. Neither is ever drawn as zero.
6. **Distance, not drive-time.** Every proximity in this app — the picture radius, "within 15 km", a
   closure's distance — is **straight-line (great-circle) from the incident's point of origin**, labelled
   *straight-line* on screen and in every export. No routing engine is named, so none is implied.
7. **Never silently truncated.** Every list says how many it shows of how many (*"72 of 72 shown"*); every
   cap says so (*"capped at 2,000 — not complete"*); every hidden class is a counted chip (*"Prescribed
   burns 20 · hidden"*).
8. **Keyless only.** A gated or proxy-only feed is named as such and left out — never substituted with a
   look-alike. The conversational Ask layer is off; nothing here depends on it.
9. **English only.** No `lang-switch`, no second locale, no RTL, no bilingual aliases or popup labels.
10. **California** is the market because every element is verifiable against a live California or
    national public source today — not because the buyer is there.
11. **The standard map controls on the one map** — §2.5 is the binding block.

**Sibling devices this app must avoid** (the reasons are in §1.1; restated here as build rules). No
unattended rotation, no escalation interrupt, no wall or kiosk mode, no shift brief — this picture is
operated, not watched. No lifeline status chip and no suggested-then-confirmed colour: a validation mark here
says only that an element passed the NIMS tests. No address search and no address-to-zone card: zones and
shelters appear only as elements of the selected incident. No clickable public class legend presented as a
public map, and **no public view of any kind** — the verified feed may hold unvalidated material. No drawn,
buffered or imported what-if zone and no exposure count. No unit positions, availability or nearest-unit
ranking. No photo pager and no damage-by-class board (block 30 totals only). No compose or send control for
any alert. No resource-request lines (block 39 stays blank). No narrative of a closed incident. No
de-energisation lens and no PSPS notice.

### 2.1 The signature loop — the thing that *is* the app

> **Pick an incident in the rail. It lights up and everything else dims; a straight-line ring is drawn
> round its point of origin; and the dossier assembles the seven essential elements of information for
> that incident — each with its count, its time of record, its time of fetch, its cadence and its state —
> and heads them with one number: how many are briefable this operational period.**

Then: **validate** an element (the NIMS five tests, held locally) and the number moves; **add a verified
update** (local) and it lands in block 28 of the SITREP draft; **step the period bar back** and the dossier
shows the snapshot this browser actually took then, with the perimeter version FIRIS actually published then;
**export the SITREP draft** and every one of those states, times and caveats goes with it.

**The new number — "BRIEFABLE: n of 7".** Each element is in exactly one of four states for the selected
incident and the current operational period:

| State | Glyph + word (colour is never the only channel) | Rule |
|---|---|---|
| **Validated this period** | ✓ `VALIDATED` | An operator passed the element against the five NIMS tests (not incomplete · not inaccurate · not embellished · not outdated · not misleading) inside the current operational period, **and** the element's data has not changed since (same time of record, same count). If the data changes after validation the mark reads *"superseded — data changed 14:32, re-validate"* and the element drops to the next state. |
| **Current, unvalidated** | ● `CURRENT` | The feed answered at its last poll and the element passes its own staleness rule (table below). |
| **Stale** | ◷ `STALE` | The last successful fetch is older than twice the poll cadence, **or** the element's own staleness rule fires (e.g. the perimeter was not re-mapped this period; an evacuation order is more than 30 days old). The reason is printed beside it. |
| **No feed here** | ⊘ `NO FEED HERE` | No public, keyless, browser-readable feed covers this element for this incident. Printed with its citation. |

The denominator is always **7** — a gap is counted, never dropped. "Briefable" = validated this period.

**The seven essential elements** (NIMS's data-collection plan names incident area boundaries, transportation
status, critical-facility status and significant weather; §1 adds the evacuation, shelter, camera and damage
roles the published line names). Every source, field and trap below is shown in a §4 response.

| # | Element | Source (§3) | Inside the picture when | Time of record | Stale when | "No feed here" when |
|---|---|---|---|---|---|---|
| E1 | **Incident area** (perimeter) | WFIGS perimeter joined by IRWIN ID; else the newest FIRIS version matched by name | the join or name match succeeds (T5) | `poly_DateCurrent` | perimeter not re-mapped since the **start of the current operational period**, or fetch stale | neither source publishes a perimeter for this incident (most small fires; every earthquake) |
| E2 | **Evacuation zones** | Cal OES aggregation (`CA_EVACUATIONS`), enriched from the CAL FIRE statewide status view | zone polygon intersects the ring (server-side distance query) | `EDIT_DATE`; else the status view's `last_updated`; else *"source date not published"* | any zone in the ring is **> 30 days** old (T9), or fetch stale | the incident's county is a gap in the county evacuation inventory (T12) |
| E3 | **Shelters open** | CHHS California Open Shelters + FEMA ESF-6 Open Shelters | shelter point within the ring | CHHS: layer `dataLastEditDate` (daily 07:00 PT rebuild); FEMA: time of fetch only (T14) | CHHS rebuild older than 26 h, or fetch stale | — (the feeds are statewide; an empty list is *empty*, not a gap) |
| E4 | **Road closures** | Caltrans Lane Closure System, only the districts the ring touches | closure in place now (T16) with its begin point within the ring | newest `recordEpoch` in the district file | district file `Last-Modified` older than 15 min | **emergency** closures (CHP / incident closures) — no keyless browser-readable feed; always shown as a sub-line gap under E4 |
| E5 | **Cameras** | Caltrans CCTV inventory + each camera's current image | `inService='True'` camera within the ring | each image's `Last-Modified` | image older than 3 × its own `currentImageUpdateFrequency` | — |
| E6 | **Damage inspections** | CAL FIRE DINS master | inspection point within the ring **and** `INCIDENTSTARTDATE` in the current year | layer `dataLastEditDate` | — | no inspection published for the current year (T15) — today's state for every incident |
| E7 | **Significant weather** | NWS alerts in effect **at the point of origin** | the alert's zone contains the point (`?point=` query) | response `updated`; each alert's `sent` | fetch stale | — (an empty answer is *"0 alerts in effect at the point of origin"*) |

**Context layers that are not elements** (drawn, never counted): all California incidents (the dimmed
field), all current perimeters, USGS earthquakes of the past 24 h, and anything pinned from the catalog drawer.

**The ring.** Default **15 km straight-line** from the incident's point of origin (WFIGS point; USGS epicentre
for an earthquake), choosable 8 / 15 / 30 km. Drawn as a dashed circle labelled *"15 km straight-line
(9.3 mi)"*. Server-side, the ArcGIS layers are asked with `distance` + `units=esriSRUnit_Kilometer`; the
one layer that refuses that (T15) and the two non-ArcGIS feeds (Caltrans LCS, USGS) are filtered client-side
with the haversine formula, which the live suite asserts agrees with the server's count within one feature
on a fixture.

**What opens first.** With no deep link, the app **auto-selects the wildfire whose WFIGS perimeter (joined
by IRWIN ID) has the newest `poly_DateCurrent`** and says so in the dossier header (*"auto-selected: newest perimeter — pick any incident"*),
so the first screen shows the signature, not an empty dossier. On 2026-10-21 12:27Z that is NORTE, Orange
County (perimeter 2026-10-20 18:19Z, §4.2).

### 2.2 The inlined layout skeleton — desktop

Dark, header + notice bar, three columns over a full-bleed map, a period bar along the bottom.

```
┌ HEADER ─────────────────────────────────────────────────────────────────────────────────────────────────┐
│ ▲ The Picture · California      FEEDS 6 current · 1 stale · 0 failed ▾     [▦ Catalog] [⤓ SITREP draft] │
│                                                                             [⤓ Feed JSON] [◐ theme]      │
├ NOTICE (persistent, never overwritten) ────────────────────────────────────────────────────────────────┤
│ Not the system of record. Not a warning originator, CAD, resource ordering or the ICS 209 of record. Of  │
│ record: the IMT's ICS 209 · the issuing county for each evacuation zone · NWS & IPAWS for alerts.        │
│ Distances are straight-line. Verified updates and validations are LOCAL — NOT SHARED.                    │
├──────────────────────────┬──────────────────────────────────────────────────┬────────────────────────────┤
│ INCIDENT RAIL  300 px ⇔  │ FULL-BLEED MAP                       ┌─────────┐ │ DOSSIER  380 px ⇔          │
│ (240–440, resizable)     │                                      │+ − ⌂ │▤◫≡⛶│ │ (300–560, resizable)       │
│ [Wildfires 72]           │   all incidents dimmed (35 %)        └─────────┘ │ NORTE · Orange County      │
│ [Prescribed burns 20 ·   │   NORTE lit; its perimeter emphasised         │ │ size 570 ac (ICS 209) ·    │
│   hidden]                │   dashed ring "15 km straight-line (9.3 mi)"  │ │ 92 % contained · updated   │
│ [Earthquakes M4.0+ 24h 0]│   evacuation zones by status, inside the ring │ │ 2026-10-21 00:18Z ● 12 h   │
│ [Hide 100 % contained]   │   shelters ■  closures ●  cameras ▣           │ │ auto-selected: newest      │
│ filter: name or county…  │                                               │ │ perimeter — pick any       │
│ sort: last updated ▾     │                                               │ │ ring ( 8 | •15 | 30 ) km   │
│ ┌──────────────────────┐ │                                               │ │ ── BRIEFABLE 0 of 7 · P0 ──│
│ │▸ NORTE      Orange   │ │                                               │ │ ● E1 Incident area  CURRENT│
│ │  570 ac · 92 % · ●12h│ │                                               │ │   WFIGS by IRWIN ID ·      │
│ ├──────────────────────┤ │                                               │ │   rec 10-20 18:19Z · fetched│
│ │▸ COOLEY   Mendocino  │ │                                               │ │   12:27Z · polls 5 min     │
│ │  1,365 ac · 67 % ·●12h│ │                                               │ │   [Validate]               │
│ ├──────────────────────┤ │                                               │ │ ● E2 Evacuation  1 order   │
│ │▸ LAC-380451  LA      │ │                                               │ │ ● E3 Shelters  0 open      │
│ │  size not reported   │ │                                               │ │ ● E4 Closures 0 in place   │
│ │  · ● 1 h             │ │                                               │ │   ⊘ emergency closures:    │
│ └──────────────────────┘ │ ┌ LEGEND (G) ───────────┐                     │ │     no feed here           │
│ 72 of 72 shown           │ │ role key, filters on  │       lon/lat/zoom  │ │ ● E5 Cameras 32 live · 7   │
│                          │ │ click · shift isolates│                     │ │   error                    │
│                          │ └───────────────────────┘                     │ │ ⊘ E6 Damage  NO FEED HERE  │
│                          │ ▬▬ 5 km  ▬▬ 3 mi   (scale, bottom-left)       │ │ ● E7 Weather 0 alerts      │
│                          │                                               │ │ ── VERIFIED FEED ───────── │
│                          │                                               │ │ LOCAL — NOT SHARED         │
│                          │                                               │ │ No verified updates for    │
│                          │                                               │ │ this incident — local to   │
│                          │                                               │ │ this browser.              │
│                          │                                               │ │ [+ Add verified update]    │
├──────────────────────────┴───────────────────────────────────────────────┴────────────────────────────┤
│ PERIOD BAR  12 h from 07:00 PT   ◄  P-3 · P-2 · P-1 · ● P0 2026-10-21 07:00–19:00 PDT  ►              │
│ snapshots taken by this browser in P0: 3 · [Take snapshot]          LOCAL — NOT SHARED                 │
└─────────────────────────────────────────────────────────────────────────────────────────────────────────┘
```

The map-controls cluster sits **top-right inside the map, left of the dossier**; its drawer opens beside it
and never under the dossier. The app's role key is the legend the cluster's **legend** button (`G`) shows.

**Phone (`small`).** The rail becomes a bottom sheet listing incidents (half height, draggable); selecting
one opens the dossier as a full-screen sheet over the map with a *Map* button to return; the period bar
collapses to `◄ P0 ►`; the notice bar wraps to two lines and is never hidden; the header keeps the title, the
feed summary and an overflow menu holding Catalog · SITREP draft · Feed JSON · theme.

**Why this silhouette.** Three were considered. *A board of tiles with a map widget* is rejected: §1 found
that six of ten EOC platforms already sell exactly that, and it turns the incident into a filter rather than
an anchor. *A single-incident scrolling briefing page* is rejected: it makes the operator read rather than
operate, and the narrative shape belongs to the after-action story. **The incident anchor wins** because the
question begins with *"for the incident I pick"* — the selection must re-assemble everything, and the
number that answers *"what can I brief"* must sit next to the evidence for it.

### 2.3 The `AppLayout` sketch

Widget ids are the connection endpoints in §2.4. `config: { "$ref": "layers.json" }` is the map spec of §5.4.
Four app-local widgets (§2.9) carry the parts no registry widget can; each has a named fallback.

```jsonc
{
  "version": "1",
  "theme": { "$ref": "§2.6 ThemeSpec" },
  "pages": [{
    "id": "picture", "title": "The Picture", "type": "fixed",
    "header": { "kind": "column", "gap": 0, "children": [
      { "kind": "row", "mode": "flow", "gap": 12, "children": [
        { "kind": "widget", "widget": { "id": "title", "type": "text",
            "props": { "content": "▲ The Picture · California", "as": "h3" } } },
        { "kind": "widget", "widget": { "id": "feeds", "type": "freshness-strip",
            "props": { "sources": ["incidents","perimeters-wfigs","perimeters-firis","evac","evac-status",
                                   "evac-inventory","shelters-chhs","shelters-fema","lcs","cctv","dins",
                                   "nws-point","quakes"] } } },
        { "kind": "widget", "widget": { "id": "btn-drawer",   "type": "button", "props": { "label": "▦ Catalog", "variant": "ghost" } } },
        { "kind": "widget", "widget": { "id": "btn-sitrep",   "type": "button", "props": { "label": "⤓ SITREP draft", "variant": "primary" } } },
        { "kind": "widget", "widget": { "id": "btn-feedjson", "type": "button", "props": { "label": "⤓ Feed JSON", "variant": "ghost" } } },
        { "kind": "widget", "widget": { "id": "theme", "type": "theme-switch", "props": { "initial": "dark" } } }
      ]},
      { "kind": "widget", "widget": { "id": "notice", "type": "text", "props": { "as": "p", "content":
        "Not the system of record. Not a warning originator, CAD, resource ordering or the ICS 209 of record. Of record: the IMT's ICS 209 · the issuing county for each evacuation zone · NWS & IPAWS for alerts. Distances are straight-line. Verified updates and validations are LOCAL — NOT SHARED." } } }
    ]},
    "root": { "kind": "row", "gap": 0, "style": { "height": "100%" },
      "responsive": { "small": { "kind": "column" } },
      "children": [
        { "kind": "panel", "id": "rail-panel", "dock": "left", "title": "Incidents",
          "width": 300, "minWidth": 240, "maxWidth": 440, "collapsible": true,
          "responsive": { "small": { "dock": "bottom", "width": 320 } },
          "children": [
            { "kind": "flow-row", "gap": 6, "children": [
              { "kind": "widget", "widget": { "id": "chip-wf",   "type": "button", "props": { "label": "Wildfires" } } },
              { "kind": "widget", "widget": { "id": "chip-rx",   "type": "button", "props": { "label": "Prescribed burns · hidden", "variant": "ghost" } } },
              { "kind": "widget", "widget": { "id": "chip-eq",   "type": "button", "props": { "label": "Earthquakes M4.0+ 24 h", "variant": "ghost" } } },
              { "kind": "widget", "widget": { "id": "chip-c100", "type": "button", "props": { "label": "Hide 100 % contained", "variant": "ghost" } } }
            ]},
            { "kind": "widget", "widget": { "id": "rail", "type": "table",
                "props": { "columns": ["IncidentName","POOCounty","IncidentSize","PercentContained","ModifiedOnDateTime_dt"],
                           "fieldAliases": { "IncidentName": "Incident", "POOCounty": "County",
                                             "IncidentSize": "Size (ac, ICS 209)", "PercentContained": "% contained",
                                             "ModifiedOnDateTime_dt": "Updated" },
                           "viewportHeight": 520 },
                "dataSource": { "layerId": "incidents" } } }
          ]},
        { "kind": "section", "mode": "fixed", "style": { "flex": 1, "position": "relative" }, "children": [
          { "kind": "widget", "widget": { "id": "the-map", "type": "map",
              "props": { "config": { "$ref": "layers.json" }, "mapControls": { "$ref": "§2.5" } } } },
          { "kind": "widget", "widget": { "id": "legend", "type": "legend",
              "props": { "title": "The picture", "interactive": true } } }
        ]},
        { "kind": "panel", "id": "dossier-panel", "dock": "right", "title": "Dossier",
          "width": 380, "minWidth": 300, "maxWidth": 560, "collapsible": true,
          "responsive": { "small": { "dock": "float" } },
          "children": [
            { "kind": "widget", "widget": { "id": "head", "type": "feature-info",
                "props": { "title": "Incident", "emptyText": "Pick an incident — the picture assembles round it." },
                "dataSource": { "layerId": "incidents" } } },
            { "kind": "widget", "widget": { "id": "picture", "type": "picture-elements",
                "props": { "radiusKm": 15, "radiusChoices": [8, 15, 30], "elements": ["E1","E2","E3","E4","E5","E6","E7"] } } },
            { "kind": "widget", "widget": { "id": "feed", "type": "incident-feed",
                "props": { "store": "local", "label": "LOCAL — NOT SHARED",
                           "discipline": "Post only what affects life or property, and only what you verified. Every entry is attributed and timestamped." } } }
          ]}
      ]},
    "footer": { "kind": "row", "mode": "flow", "children": [
      { "kind": "widget", "widget": { "id": "period", "type": "period-bar",
          "props": { "lengthHours": 12, "anchor": "07:00", "timeZone": "America/Los_Angeles", "keep": 4 } } },
      { "kind": "widget", "widget": { "id": "btn-snap", "type": "button", "props": { "label": "Take snapshot", "variant": "ghost" } } }
    ]}
  },
  {
    "id": "drawer-host", "type": "fixed",
    "root": { "kind": "window", "id": "drawer-win", "title": "Catalog — California public services (crawled 2026-07-16)",
      "modal": false, "open": false, "children": [
        { "kind": "widget", "widget": { "id": "drawer-note", "type": "text", "props": { "content":
          "2,553 service URLs from the California inventory, crawled 2026-07-16 and not re-probed. Each is probed when you pin it." } } },
        { "kind": "widget", "widget": { "id": "drawer-table", "type": "table",
            "props": { "columns": ["agency","name","kind","host"], "virtualize": true },
            "dataSource": { "sourceId": "drawer-library" } } }
      ]}
  }],
  "connections": [ "— §2.4 —" ]
}
```

`drawer-library` is a `RestDataSource` over the build-time file `drawer-library-ca.json` (§5.3). The
`window` is hosted on its own page node only because `AppPage.root` needs a node to hang it on; in the house
build it is an overlay inside the map section.

### 2.4 Connections

Floor three; this ships **twenty-six**, of eight kinds. Every widget with an id participates.

| # | from | trigger | to | action | options | What the user sees |
|---|---|---|---|---|---|---|
| 1 | `rail` | `rowSelect` | `the-map` | `zoomTo` | `{ "layerId": "incidents" }` | The map flies to the incident's ring (not to the layer's extent). **Click the row again and it releases**: ring, emphasis and dossier clear (an empty `oids` is a release). |
| 2 | `rail` | `rowSelect` | `the-map` | `flash` | `{ "layerId": "incidents" }` | The incident flashes on arrival; every other incident dims to 35 %. |
| 3 | `rail` | `rowSelect` | `picture` | `refresh` | `{ "widgetId": "picture" }` | **The signature loop**: the seven elements assemble for that incident, each with count, times, cadence and state, under "BRIEFABLE n of 7". |
| 4 | `rail` | `rowSelect` | `feed` | `refresh` | `{ "widgetId": "feed" }` | The verified feed switches to that incident's local entries (or its empty state). |
| 5 | `rail` | `rowSelect` | `period` | `refresh` | `{ "widgetId": "period" }` | The period bar shows how many snapshots this browser holds for that incident per period. |
| 6 | `rail` | `rowSelect` | — | `setUrlParam` | `{ "param": "incident" }` | The selection is a deep link (`?incident=<IrwinID>`). |
| 7 | `the-map` | `featureSelect` | `rail` | `viewInTable` | `{ "layerId": "incidents" }` | Click an incident on the map and its rail row scrolls into view and is adopted — the second way in, same loop. |
| 8 | `the-map` | `featureSelect` | `picture` | `refresh` | `{ "widgetId": "picture" }` | Map click assembles the picture exactly as a rail click does. |
| 9 | `picture` | `rowSelect` | `the-map` | `zoomTo` | `{ "layerId": "<the element's layer>" }` | Click an element row (e.g. E2) and the map fits that element's features inside the ring; click again to release. |
| 10 | `picture` | `rowSelect` | `the-map` | `flash` | `{ "layerId": "<the element's layer>" }` | The element's features flash, so the eye finds the one evacuation order among the perimeters. |
| 11 | `picture` | `buttonClick` | — | `message` | `{ "text": "Validated in this browser — local, not shared.", "level": "info" }` | Validate → the five-test dialog → the mark is stored locally and the BRIEFABLE number moves. |
| 12 | `chip-wf` | `buttonClick` | `rail` | `filter` | `{ "layerId": "incidents", "where": "IncidentTypeCategory = 'WF'" }` | Wildfires only; the chip shows its count. |
| 13 | `chip-wf` | `buttonClick` | `the-map` | `filter` | `{ "layerId": "incidents", "where": "IncidentTypeCategory = 'WF'" }` | The map agrees with the rail. |
| 14 | `chip-rx` | `buttonClick` | `rail` | `filter` | `{ "layerId": "incidents", "where": "IncidentTypeCategory IN ('WF','RX')" }` | Shows the 20 prescribed burns the default hides (T1); the chip reads "· shown". |
| 15 | `chip-rx` | `buttonClick` | `the-map` | `filter` | same | — |
| 16 | `chip-c100` | `buttonClick` | `rail` | `filter` | `{ "layerId": "incidents", "where": "PercentContained IS NULL OR PercentContained < 100" }` | Hides fully contained fires; **null containment stays visible** (T2) — "not reported" is not "contained". |
| 17 | `chip-eq` | `buttonClick` | `rail` | `filter` | `{ "layerId": "incidents", "where": "cop_kind IN ('wildfire','contained','earthquake')" }` | Earthquakes M4.0+ of the past 24 h join the rail as anchors; today the chip reads 0 and the rail shows the designed empty line. |
| 18 | `legend` | `categorySelect` | `the-map` | `filter` | `{ "layerId": "<class's layer>" }` | Click a class (e.g. *Evacuation Warning*) to hide it, shift-click to isolate, `Esc` clears — a real filter, never a fade; counts keep their denominator. |
| 19 | `period` | `viewChange` | `picture` | `refresh` | `{ "widgetId": "picture" }` | Step to P-1: the dossier shows **the snapshot this browser took** in P-1, stamped with its time — or *"no snapshot — this browser was not open during P-1"*. |
| 20 | `period` | `viewChange` | `the-map` | `filter` | `{ "layerId": "perimeter-versions", "where": "<newest FIRIS version ≤ period end>" }` | The perimeter FIRIS actually published by the end of that period is drawn, labelled with its own `poly_DateCurrent` (T6). |
| 21 | `period` | `viewChange` | `feed` | `filter` | `{ "where": "<entries inside the period>" }` | The verified feed scopes to that period. |
| 22 | `period` | `viewChange` | — | `setUrlParam` | `{ "param": "period" }` | The replayed period is in the deep link. |
| 23 | `btn-sitrep` | `buttonClick` | `the-map` | `export` | — | The SITREP draft (§2.10) opens as a print sheet → *Save as PDF*. |
| 24 | `btn-feedjson` | `buttonClick` | `feed` | `export` | — | Downloads the incident's feed, validations and snapshots as JSON (§2.10). |
| 25 | `btn-drawer` | `buttonClick` | `drawer-win` | `showHide` | `{ "to": "drawer-win", "hidden": false }` | The catalog drawer opens over the rail. |
| 26 | `timer` (per source) | `timer` | each source | `refresh` | `{ "sourceId": "<source>" }` | Each feed re-polls at its own cadence (§3); the freshness strip and every element row re-age every 30 s. |

**One gap, stated rather than faked.** Pinning a drawer row into the map is not expressible as a
connection — there is no registry action that *adds* a layer. The house build implements it inside the
drawer (a pinned layer becomes a new descriptor in the controls' layer list); §7 harvests the gap.

### 2.5 `mapControls` — the one map (mandatory block)

This app has **one map** (`the-map`). It carries the standard `@strata/map-controls` cluster, vendored, never
hand-built.

```jsonc
"mapControls": {
  "tools": {},                                         // none — reasons below
  "basemap": {
    "initial": "vt-gray-dark",
    "recommendedExtras": ["usgs-topo", "usgs-imagery-topo", "opentopomap"],
    "theme": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" }
  },
  "scale": { "units": "both" },
  "title": "The Picture — California"
}
```

| Requirement | This app |
|---|---|
| **Cluster** | Top-right, inside the map, left of the dossier: **zoom in · zoom out · home \| layers · basemap · legend · full screen**. Never reordered, hidden or moved. *Home* flies to the selected incident's ring, or to California (`-124.5, 32.4, -114.0, 42.1`) with nothing selected — shift-click always goes to California. |
| **Basemap gallery** | The **full keyless catalog — 33 basemaps** in four groups (OpenStreetMap · Esri · USGS · CARTO), through *Follow the theme*, *Recommended* (the universal 8: `osm`, `osm-dark`, `esri-light-gray`, `esri-dark-gray`, `vt-gray`, `esri-streets`, `esri-imagery-hybrid`, `esri-topo` — plus both halves of the theme pair and the 3 extras) and *More basemaps*. **Never trimmed, never replaced.** |
| **Extras (3 of 3)** | `usgs-topo`, `usgs-imagery-topo`, `opentopomap` — terrain is what a fire picture is read against, and all three are tagged `commercial-ok`. Esri and CARTO entries stay in the gallery with their `non-commercial` tags visible; none is a default. |
| **Theme pair** | `vt-gray-dark` / `vt-gray` (VersaTiles OSM Gray, keyless, `commercial-ok`), because the picture is drawn in low-alpha fills (perimeters ~18 %, zones ~25 %) and thin outlines that a colourful ground drowns. The authored basemap wins on mount; a theme flip swaps the pair; an explicit pick outranks the theme. **Chosen by screenshot at build** (§6.3 captures the same view on `osm-dark` and on `vt-gray-dark`); if the screenshot overturns it, the recipe's pair changes, not the catalog. |
| **Deny-list** | No basemap from the catalog's `BASEMAP_DENY` list and no authored style URL on mount — the map's style is `controls.initialStyle()`. The browser suite asserts it from `styleDelegateUrls(map.getStyle())` ⊂ `BASEMAP_HOSTS`. |
| **Tools — all off** | **search** off: the rail's own filter finds an incident, and an address search is the evacuation lookup's device. **locate** off: the operator is at an EOC desk, not at the incident. **measure** off: every distance the app states is already computed and labelled straight-line; a free ruler invites drive-time readings. **draw** off: a drawn zone is the hazard analyzer's device. **print** off: the generic PNG print carries no not-of-record line; the SITREP draft is the app's print product. |
| **Scale bar — on** `{ "units": "both" }` | The ring is the app's reading, stated in km **and** miles; a bottom-left scale in both units lets a reader check it against the map. The app's legend sits bottom-left **above** the scale bar (`bottom: 44px`); the lon/lat/zoom readout is bottom-right. |
| **Legend** | The cluster's legend button (`G`) toggles the app's role key (`onToggleLegend` + `legendOpen`). It **filters, never fades** (click hides a class, shift-click isolates, `Esc` clears) and keeps every denominator. |
| **Layers drawer** | One descriptor per layer, top first: drawer pins · ring · cameras · closures · shelters · evacuation zones · selected perimeter · perimeter versions (replay) · all perimeters · earthquakes · incidents. Each with `about` text from §3 and `services` URLs so *Layer information → Technical details* reads the service's own `?f=json` (and so shows the OID the service declares — T24). |
| **`topLayers`** | `["sel-halo", "ring-line", "ring-label"]` — the selection halo and the ring stay above every listed layer after any reorder or basemap change. |
| **Esc** | `controls.escape()` first (popup → drawer), then the app: close the drawer window → exit replay to P0 → release the selected incident. The validation dialog is an **app modal** (z-index ≥ 50) and is checked **before** `controls.escape()`. |
| **Drawer** | Resizable, 260–520 px (default limits). Popups stack above it. |
| **Vendored** | `strata/packages/map-controls/scripts/vendor.mjs` into `app/map-controls/` at the version current at build (1.0.4 on 2026-10-21); `check-drift.mjs` must print `OK`. Never edit the vendored files. |
| **Proved** | `drive.mjs` runs `runMapControlsConformance({ tools: {}, expect: { scale: { units: "both" }, minLayers: 1 } })`; its counts join the browser suite's total. |

### 2.5b Symbology — data colours are identical in both themes

| Layer | Renderer (genuine ESRI `drawingInfo`, §5.4) | Colours |
|---|---|---|
| Incidents | `uniqueValue` on the app-derived `cop_kind` (`wildfire` · `contained` · `prescribed` · `earthquake`) | `#e34a33` · `#9aa8ba` · `#b07aa1` · `#4dabf7`; `esriSMSCircle` 9 px, white 1 px outline; non-selected at 35 % opacity |
| Selected incident halo | app overlay (`sel-halo`) | `#ffffff` ring 3 px under a `#e34a33` dot |
| Ring | simple line, dashed | `#58b0f5` 1.5 px, label in `--fg` |
| Perimeters (all / selected) | simple fill | fill `#e34a33` at alpha 46 (~18 %), outline `#e34a33` 1 px; selected outline 3 px |
| Perimeter version (replay) | simple fill | fill `#ffa657` alpha 46, outline `#ffa657` 2 px dashed |
| Evacuation zones | `uniqueValue` on `cop_class` | Evacuation Order `#d7301f` · Evacuation Warning `#fc8d59` · Advisory `#fdcc8a` · Shelter in Place `#9e9ac8` · Evacuation Order Lifted `#74c476` (outline only) · Normal `#969696` (outline only) · **Unverified > 30 d** `#c9b3ff` (dashed outline, alpha 40 fill). Fills alpha 64 (~25 %) |
| Shelters | `uniqueValue` on `cop_source` | CHHS `#1b9e77` `esriSMSSquare` · FEMA `#1b9e77` `esriSMSDiamond` |
| Closures | simple marker at the begin point | `#e7298a` `esriSMSCircle` 7 px |
| Cameras | `uniqueValue` on `cop_camera` (`live` · `unavailable` · `error` · `unchecked`) | `#7570b3` solid · `#9aa8ba` solid · `#9aa8ba` hollow · `#7570b3` hollow; `esriSMSSquare` |
| Earthquakes (context) | simple marker + `sizeInfo` on `mag` | `#4dabf7` at 50 % fill, 4–16 px for M2.5–M6 |
| Drawer pins | by geometry type | `#f0b44c` |

### 2.6 `ThemeSpec`, and its measured contrast

**Visual character in two sentences.** A dark operations surface where colour is spent only on hazard and on
state — red-orange for fire, the evacuation status ramp for zones, and four state words that each carry their
own glyph. Everything that is chrome is grey, so the eye goes to the incident and then to the one number that
says how much of it can be briefed.

```jsonc
"theme": {
  "mode": "dark",
  "colors": {
    "primary":   "#58b0f5",
    "secondary": "#9aa8ba",
    "success":   "#4cd38a",
    "info":      "#8fc7ff",
    "warning":   "#f0b44c",
    "danger":    "#ff7b72",
    "light":     "#f3f5f8",
    "dark":      "#0d1117"
  },
  "fonts": { "scale": "compact" },
  "variables": { "--strata-radius-md": "10px", "--strata-motion-base": "120ms" },
  "basemap": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" }
}
```

House tokens (vanilla build) per mode — **dark** (default): `--bg #0d1117 · --panel #141a22 · --panel2
#1b2330 · --border #2a3445 · --fg #e6edf5 · --muted #9aa8ba · --accent #58b0f5`; **light**: `--bg #f3f5f8 ·
--panel #ffffff · --panel2 #eef1f5 · --border #d3dae3 · --fg #15202b · --muted #556270 · --accent #1d64b8`.
State text tokens differ per mode (below); **data colours (§2.5b) do not**.

**Measured, not eyeballed** — WCAG 2.x relative luminance, computed 2026-10-21 on the terminal. Every
informational state clears 4.5:1 on every surface it is drawn on, in both modes; the lowest is **4.72:1**.

| Role | Dark hex | on panel | on panel2 | on bg | Light hex | on panel | on panel2 | on bg |
|---|---|---:|---:|---:|---|---:|---:|---:|
| body text | `#e6edf5` | 14.82 | 13.38 | 16.04 | `#15202b` | 16.49 | 14.56 | 15.10 |
| muted caption | `#9aa8ba` | 7.23 | 6.53 | 7.83 | `#556270` | 6.24 | 5.50 | 5.71 |
| accent / link / focus | `#58b0f5` | 7.45 | 6.73 | 8.06 | `#1d64b8` | 5.89 | 5.20 | 5.39 |
| state: validated this period | `#4cd38a` | 9.16 | 8.27 | 9.91 | `#1d7a46` | 5.35 | 4.72 | 4.90 |
| state: current, unvalidated | `#8fc7ff` | 9.81 | 8.86 | 10.62 | `#1d5fa8` | 6.45 | 5.70 | 5.91 |
| state: stale | `#f0b44c` | 9.44 | 8.53 | 10.22 | `#8a5a00` | 5.93 | 5.23 | 5.43 |
| state: no feed here | `#9aa8ba` | 7.23 | 6.53 | 7.83 | `#556270` | 6.24 | 5.50 | 5.71 |
| refresh failed (last-good kept) | `#ff7b72` | 6.94 | 6.26 | 7.51 | `#b42318` | 6.57 | 5.80 | 6.02 |
| evac chip: Evacuation Order | `#ff7b72` | 6.94 | 6.26 | 7.51 | `#b42318` | 6.57 | 5.80 | 6.02 |
| evac chip: Evacuation Warning | `#ffa657` | 9.03 | 8.16 | 9.77 | `#9a4a00` | 6.26 | 5.53 | 5.73 |
| evac chip: Advisory | `#e3c46a` | 10.30 | 9.30 | 11.15 | `#6f5600` | 6.98 | 6.16 | 6.39 |
| evac chip: unverified > 30 d | `#c9b3ff` | 9.47 | 8.55 | 10.25 | `#5b3ea8` | 7.78 | 6.87 | 7.12 |
| "LOCAL — NOT SHARED" label | `#f0b44c` | 9.44 | 8.53 | 10.22 | `#8a5a00` | 5.93 | 5.23 | 5.43 |
| "DRAFT — not of record" label | `#ff7b72` | 6.94 | 6.26 | 7.51 | `#b42318` | 6.57 | 5.80 | 6.02 |

Primary button text: `#ffffff` on `#1d64b8` **5.89:1** (light) · `#0d1117` on `#58b0f5` **8.06:1** (dark). The
hairline border (`#2a3445` on panel 1.40:1; `#d3dae3` on white 1.41:1) carries no information — it separates,
it does not state. **A hue that serves as both fill and text is two tokens**: the evacuation fills of §2.5b are
data colours; the chip *text* uses the per-mode tokens above. **Colour is never the only channel** — every state
carries its glyph and its word, on screen and in the SITREP.

Scrollers drawn over the map (the legend, the drawer window, popups) paint a one-colour
`linear-gradient(C, C)` fill, not a plain colour, so Chrome's software compositor cannot punch a blank box
through the map.

### 2.7 Keyboard

`L` layers · `B` basemap · `G` legend · `F` home (the map controls) · `↑`/`↓` step incidents in the rail and
`Enter` adopts · `←`/`→` step operational periods · `/` focuses the rail filter · `Esc` unwinds one thing at a
time (§2.5). A focused resize grip takes `←`/`→` (`Shift` for a bigger step).

### 2.8 Capability sweep

Every major capability, with where this design uses it **or the reason it does not**.

| Capability | Where used, or why not |
|---|---|
| `map` + standard map controls | The stage. One map, full-bleed between the rail and the dossier (§2.5). |
| `table` | The incident rail (adopt / release on row click) and the drawer list. |
| `feature-info` | The dossier header for the selected incident. |
| `legend` (interactive) | The role key behind the cluster's legend button; filters, isolates, keeps denominators. |
| `button` | Type chips, SITREP draft, Feed JSON, Catalog, Take snapshot. |
| `text` | Title and the notice bar — the not-of-record line lives here, never in the status line. |
| `theme-switch` | Dark (default) ↔ light; `initial: "dark"` matches `theme.mode`; the basemap pair follows. |
| `kpi` / `gauge` / `sparkline` | **Not used.** The one number (BRIEFABLE n of 7) lives inside the element ledger because it is meaningless without the seven rows beside it; a containment gauge would restate one WFIGS field that is blank on 62 of 72 California wildfires (T2). No series exists to spark. |
| `stacked-bar` / `chart` / `carto` | **Not used.** Counting incidents by type or county is the watch wall's and the board's device; this app is anchored on one incident. |
| `filter` / `query` / `date-filter` | **Not used.** The only slices that mean something are the four chips; a free where-builder over WFIGS invites the wrong population (T1). |
| `data-actions` | **Not used.** The element ledger's own row click (zoom + flash) is the quick action; a second menu would duplicate it. |
| `bookmarks` | **Not used.** The incident *is* the bookmark, and it is a deep link. |
| `search` / `near-me` / `directions` / routing plugin / isochrones | **Not used.** No address search (a sibling's device) and **no routing engine is named**, so every distance is straight-line (§2.0 rule 6). |
| `measure` / `draw` / `analysis` / `weighted-overlay` / processing (buffer, hexbin, hotspot, overlay) | **Not used.** The ring is computed, not drawn; a drawn or buffered what-if zone is the hazard analyzer's device; no exposure is counted. |
| `status-bar` | The lon/lat/zoom readout bottom-right (house pattern). |
| `attachment` / `elevation` / `upload` / `edit` | **Not used.** No media pager (the damage viewer's device), no terrain question, nothing imported, and **no edit path** — §5.9's optional write-back is a plain `addFeatures` to the customer's own layer, off by default, never in the loop. |
| `share` | The deep link (`?incident=…&r=15&period=P0`) is written by `setUrlParam`; a share panel adds nothing. |
| `swipe` | **Not used.** Before/after compare is the planner's device; the period bar replays one picture at a time. |
| `time-slider` plugin | **Not used.** Operational periods are discrete, named ICS units — stepped, never scrubbed. |
| `embed` / `video` / `image` | **Not used.** Camera images are read into the element count (and shown on click in a popup), never as a video wall. |
| Layout: `panel` | Rail (left) and dossier (right), both resizable with floors; `small` re-docks them. |
| Layout: `flow-row`, `row`, `section` (`mode: fixed`) | Chips, header, and the absolutely-positioned overlays on the map. |
| Layout: `window` | The catalog drawer, non-modal, opened by `showHide`. |
| Layout: `splitter` / `grid` / `accordion` | **Not used.** The two panels are subordinate to the map, which is what `panel` expresses. |
| Layout: `views` + `mapState` | **Not used for replay.** A `mapState` re-filters live layers; it cannot show what a feed said yesterday. Replay is snapshots this browser took plus FIRIS's own published versions (§2.9 `period-bar`). |
| App shell: `header` / `footer` | Header (title, feed strip, exports, theme) and footer (period bar). |
| App shell: `splash` | **Not used.** The not-of-record line is a persistent notice, not a dismissible splash. |
| Animation (`animate`, `autoPlay`) | **Not used, and `autoPlay` is barred** — self-advancing views are the watch wall's device. |
| DataSource linking (`sourceId` / `layerId` / `fromWidget`) | `rail` and `head` share `incidents`; the drawer reads `drawer-library`. |
| `RestDataSource` | `drawer-library` (the build-time library file); the NWS point query and the USGS GeoJSON. |
| `StreamDataSource` | **Not used.** "Live" here means polling at a stated cadence, never push. |
| `refreshIntervalSeconds` / `timer → refresh` | Per source, at the cadences in §3. |
| Triggers used | `rowSelect`, `featureSelect`, `buttonClick`, `categorySelect`, `viewChange`, `timer`. |
| Triggers not used | `extentChange` (the picture follows the incident, not the pan), `brush` / `rangeSelect` / `chartClick` (no charts), `sketchComplete` / `mapClick` (no sketch; map clicks are `featureSelect`), `search` (no search tool), `hover` (popups on click only), `pageChange` (one working page). |
| Actions used | `zoomTo`, `flash`, `refresh`, `filter`, `viewInTable`, `setUrlParam`, `message`, `export`, `showHide`. |
| Actions not used | `panTo` (`zoomTo` fits the ring), `showStatistics` (no KPI tiles), `navigate` (one page), `selectByGeometry` (the ring is a server-side distance query, not a sketch), **`updateRecord` (no write path in the loop — §5.9 is outside the bus, off by default)**. |
| Arcade `valueExpression` | **Not used.** `cop_class`, `cop_camera`, `cop_kind` are materialised by the domain module so the map, the ledger, the popup and both exports read the same value. |
| Export | **SITREP draft PDF** (print sheet) and **feed JSON** — the two formats this solution's write ruling names. No atlas, no feature report. |
| Theme: structured `ThemeSpec` | §2.6, measured in both modes. |
| **i18n / bilingual** | **Deliberately not used: English-only product decision.** No `lang-switch`, no second locale, no RTL, no bilingual aliases or labels; LTR throughout. |
| Backend portability | Reads only — runs identically against Strata Serve or ArcGIS. The optional write-back (§5.9) is ArcGIS-only and asserts it. |

### 2.9 New widgets — §10.3 blocks, each with a fallback that ships

All four are app-local (`<StrataApp registry={…}>` on the React path; plain modules in the house build), emit
only existing trigger types with their own `id`, read data through their `dataSource`, and are styled with
`--strata-*` tokens only.

**1 · `picture-elements`** — the seven-element ledger and the BRIEFABLE number.
- *Props:* `radiusKm`, `radiusChoices`, `elements` (ids from §2.1), `periodLengthHours`.
- *Reads:* the selected incident (bus `rowSelect` / `featureSelect` on `incidents`) and one source per element.
- *Emits:* `rowSelect` `{ layerId, oids }` for an element row (empty `oids` = release); `buttonClick` for
  *Validate*.
- *Honours:* `refresh` (re-assemble), `filter` (replay: show a snapshot instead of live).
- *Fallback:* one `table` bound to an output source of seven rows (`element · state · count · record time ·
  fetch time · cadence · reason`), a `text` line above it carrying the BRIEFABLE count, and validation
  disabled with the caption *"validation needs the picture-elements widget"*.

**2 · `incident-feed`** — the verified-update feed (local).
- *Props:* `store: "local"`, `label`, `discipline`.
- *Emits:* `buttonClick` (post, retract, export).
- *Honours:* `refresh`, `filter` (period scope), `export` (JSON).
- *Fallback:* a `table` over the local entries, newest first, plus an *Add* `button` opening a `window` with a
  `text` instruction; the label and the empty state are unchanged.

**3 · `period-bar`** — operational periods and the snapshots this browser took.
- *Props:* `lengthHours` (12 · 24), `anchor` (`"07:00"`), `timeZone`, `keep` (periods shown, default 4).
- *Emits:* `viewChange` `{ viewId: "P0" | "P-1" | … }`.
- *Honours:* `refresh`.
- *Fallback:* four `button`s (P-3 … P0) emitting `buttonClick` → the same `refresh`/`filter` targets.

**4 · `freshness-strip`** — the header's feed summary and its drop-down.
- *Props:* `sources`.
- *Emits:* nothing (it is a read-out); clicking opens its own list.
- *Fallback:* a `text` widget re-rendered by `timer → refresh`, listing each source's record time, fetch
  time, cadence and last error.

### 2.10 Designed states and exports — the exact copy

**Rail.**
- Loading: *"Loading California incidents from WFIGS…"*
- Empty (quiet season): *"No active wildfires in California in WFIGS as of 14:05 PDT (fetched 14:05, polls
  every 5 min)."*
- Failed with last-good: rail stays; header strip turns `refresh failed 14:07 — showing 14:02`.
- Failed with nothing ever loaded: *"WFIGS did not answer at 14:07. Retrying every 60 s. Nothing is shown
  rather than something invented."*
- Earthquake chip at 0: *"No M4.0+ earthquakes in the California box in the past 24 h (USGS, fetched
  14:05)."*

**Element rows** — each prints `state glyph + word · count · "rec" time of record · "fetched" time of fetch ·
"polls" cadence`, and its reason when stale or no-feed. Examples of the exact copy:
- E1 no perimeter: *"⊘ NO FEED HERE — neither WFIGS nor FIRIS publishes a perimeter for this incident.
  Small fires are often never mapped."*
- E1 stale: *"◷ STALE — perimeter last mapped 2026-10-20 18:19Z, before this period began (07:00 PDT)."*
- E2 county gap: *"⊘ NO FEED HERE — Merced County publishes no evacuation zones to the statewide
  aggregation (county inventory: No Data). Check the county."* + the county's own map link where the
  inventory has one.
- E2 unverified order: *"◷ STALE — 8 Evacuation Orders in the ring were last updated 2023-09-21 (more than
  30 days). Unverified — check the issuer: County of Tulare via Zonehaven."* + each zone's issuer link.
- E2 source date missing: *"Evacuation Order · Orange County · source date not published (the aggregation
  wrote it 2026-10-18 01:01Z)."*
- E3 empty: *"● CURRENT — 0 shelters open within 15 km straight-line. California Open Shelters rebuilt
  2026-10-20 07:03 PDT (lists shelters open as of the previous day; no capacity published). FEMA ESF-6 Open
  Shelters: 0 in the ring."*
- E4: *"● CURRENT — 0 planned lane closures in place within 15 km (Caltrans LCS, districts 8 · 11 · 12).
  ⊘ Emergency closures: no keyless feed — not shown."*
- E5: *"● CURRENT — 39 cameras in service in the ring: 32 showing an image · 0 showing an 'unavailable' card
  · 7 not answering."*
- E6: *"⊘ NO FEED HERE — no damage inspections published for 2026 (CAL FIRE DINS; newest event 2025-11-23)."*
- E7 empty: *"● CURRENT — 0 NWS alerts in effect at the point of origin (updated 12:28Z)."*

**Verified feed.**
- Empty: *"No verified updates for this incident — local to this browser."*
- Composer: required fields *What happened* · *Verified against* (who / what / when — e.g. "IC briefing
  13:00") · *By* (initials, role — typed by the operator; no login exists) · optional *Element* (E1–E7).
  The discipline line is printed in the composer: *"Post only what affects life or property, and only what you
  verified. Every entry is attributed and timestamped."*
- Every entry: `14:22 PDT · JM, Sit Unit · E2 · "Zone US-CA-Orange3975 confirmed ORDER with OC Sheriff 14:10"
  · LOCAL — NOT SHARED`. Entries are **retracted**, never deleted (struck through, kept in the export).

**Period bar.** *"P-1 · 2026-10-20 19:00 – 2026-10-21 07:00 PDT · snapshot taken by this browser at 05:42
PDT"* · or *"P-2 · no snapshot — this browser was not open during P-2."* Snapshot cap: 200 per incident; when
reached, *"capped at 200 — the oldest 12 were dropped"*.

**SITREP draft (print sheet → PDF).** Shaped on the ICS 209 blocks §1 names.
- Banner, top and bottom of every page: **"DRAFT — NOT THE ICS 209 OF RECORD · prepared in The Picture ·
  LOCAL — NOT SHARED"**.
- Identification: incident name (`IncidentName`), IRWIN ID, county (`POOCounty`), prepared-at time.
- **Block 7** size: `IncidentSize` acres *"as reported on the ICS 209 feed"*, or *"not reported"*; the
  perimeter's own GIS acres printed beside it as a separate figure (T4).
- **Block 8** % contained: `PercentContained`, or *"not reported"* (never 0).
- **Block 11** for the time period: the operational period from/to.
- **Block 28** significant events: verified-feed entries of the period (each with *By* and *Verified against*,
  each marked LOCAL — NOT SHARED) and the evacuation orders / warnings in effect in the ring.
- **Block 30** structures: DINS counts by damage class where an inspection for the current year exists; else
  *"no damage inspections published for 2026 (CAL FIRE DINS, newest event 2025-11-23)"*.
- **Block 34** evacuation status: each zone in the ring with status, issuer (*County of X via Y*), time of
  record and the unverified flag.
- **Blocks 36, 39, 41** printed as empty boxes captioned *"Situation Unit judgment — left blank by this app"*.
- **The picture**: the seven elements with state, count, time of record, time of fetch, cadence, source —
  and **BRIEFABLE n of 7**; the map image with the ring labelled *"15 km straight-line (9.3 mi)"*, scale bar
  and attribution.
- Footer: the notice-bar text verbatim, the data attributions, *"Distances are straight-line from the point
  of origin; no routing engine was used."*

**Feed JSON** (`cop-feed-<IrwinID>-<yyyymmddThhmm>.json`):

```jsonc
{
  "format": "cop-verified-feed/1",
  "notice": "LOCAL — NOT SHARED. Not the system of record. Not the ICS 209 of record. Prepared in a browser; nothing here was sent anywhere.",
  "exportedAt": "2026-10-21T14:30:00-07:00",
  "incident": { "source": "WFIGS", "IrwinID": "{3C8A0BFF-1034-4509-917D-B3B2158C1239}", "IncidentName": "NORTE", "POOCounty": "Orange" },
  "operationalPeriod": { "lengthHours": 12, "anchor": "07:00", "timeZone": "America/Los_Angeles" },
  "radius": { "km": 15, "method": "straight-line from the point of origin" },
  "entries":     [ { "id": "…", "at": "…", "period": "P0", "by": "…", "element": "E2", "text": "…", "verifiedAgainst": "…", "retracted": false } ],
  "validations": [ { "element": "E1", "period": "P0", "at": "…", "by": "…",
                     "tests": { "incomplete": "pass", "inaccurate": "pass", "embellished": "pass", "outdated": "pass", "misleading": "pass" },
                     "note": "…", "dataAtValidation": { "timeOfRecord": "…", "count": 1 }, "superseded": false } ],
  "snapshots":   [ { "at": "…", "period": "P0", "elements": [ { "id": "E1", "state": "CURRENT", "count": 1, "timeOfRecord": "…", "timeOfFetch": "…" } ] } ]
}
```

The IRWIN ID and name above are the ones §4.1 returned for NORTE; the entry arrays are empty in a real export
until an operator writes to them.

## 3. Data sources

Every layer the app binds, with the trap that governs it (numbered in §4). All are **keyless**, all answer a
browser `GET` with CORS, all were probed on 2026-10-21. Everything is reprojected to EPSG:4326 on the way in
(`outSR=4326`). **The OID is read from each layer's own metadata at boot — never assumed** (T24).

### 3.1 The bound layers

| Role | Authority | URL | Fields used | Vintage / time field | Poll | Empty state | Trap |
|---|---|---|---|---|---|---|---|
| **Incidents** (the rail; anchor points) | NIFC / WFIGS — refreshed from IRWIN; downstream of IRWIN, never "an IRWIN integration" | `https://services3.arcgis.com/T4QMspbfLg3qTGWY/arcgis/rest/services/WFIGS_Incident_Locations_Current/FeatureServer/0` — where `POOState='US-CA'` | `IrwinID`, `IncidentName`, `POOCounty`, `IncidentSize`, `PercentContained`, `ModifiedOnDateTime_dt`, `IncidentTypeCategory`, `FireDiscoveryDateTime`, `UniqueFireIdentifier` | live; `ModifiedOnDateTime_dt` (epoch ms UTC); layer `dataLastEditDate` | 5 min | `200` `features: []` → the rail's quiet-season line | T1 T2 T3 |
| **Perimeters — primary** (E1, all-perimeter context) | NIFC / WFIGS | `https://services3.arcgis.com/T4QMspbfLg3qTGWY/arcgis/rest/services/WFIGS_Interagency_Perimeters_Current/FeatureServer/0` — where `attr_POOState='US-CA'` | `poly_IRWINID`, `attr_IrwinID`, `poly_IncidentName`, `poly_GISAcres`, `poly_DateCurrent`, `poly_FeatureCategory` | live; `poly_DateCurrent`; **not** `lastEditDate` nor `dataLastEditDate` (T7) | 5 min | `features: []` | T4 T5 T7 |
| **Perimeters — FIRIS** (E1 fallback; replay versions) | CAL FIRE (FIRIS + intel flights + WFIGS combined) | `https://services1.arcgis.com/jUJYIo9tSA7EHvfZ/arcgis/rest/services/CA_Perimeters_NIFC_FIRIS_public_view/FeatureServer/0` | `incident_name`, `source`, `poly_DateCurrent`, `area_acres`, `displayStatus`, `mission` | event-driven (flights); `poly_DateCurrent`; native sr 4269 | 10 min | `features: []` | T3 T5 T6 |
| **Evacuation zones** (E2) | Cal OES — "California Evacuation Aggregation Layer" (FME every 5 min, writes on change) | `https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/CA_EVACUATIONS_CalOESHosted_view/FeatureServer/0` | `ZONE_ID`, `STATUS`, `COUNTY`, `NOTES`, `EDIT_DATE`, `EditDate` | event-driven; show `EDIT_DATE` (source), never `EditDate` (aggregator write) | 5 min; a drop to 0 is re-read once after 15 s (T11) | `count 0` in a covered county = *"no zones in effect"* | T8 T9 T10 T11 |
| **Evacuation status enrichment** (E2 issuer link, reason, date) | CAL FIRE — "California Evacuation Status Zones" (Zonehaven / Genasys) | `https://services5.arcgis.com/bz1uwWPKUInZBK94/arcgis/rest/services/California_Combined_Statewide_Evacuation_Public_View/FeatureServer/0` | `zone_id`, `zone_status`, `zone_status_reason`, `county_name`, `data_source_name`, `last_updated`, `url` | event-driven; `last_updated` | 5 min | `count 0` | T8 T9 |
| **County evacuation coverage** (E2 "no feed here") | Cal OES — County Evacuation Inventory | `https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/County_Evacuation_Inventory_Public/FeatureServer/0` | `CountyName`, `Evacuation_Data`, `Source`, `DataAcqStatus`, `Reference_App` | static-ish (58 rows) | once per session | — | T12 |
| **Shelters — state** (E3) | CHHS — "California Open Shelters" (congregate + TEPs, rebuilt 07:00 PT, open as of the previous day) | `https://services7.arcgis.com/vA61DZby76ncaItU/arcgis/rest/services/Open_Shelters_Public/FeatureServer/0` | `name`, `address`, `city`, `county`, `site_type`, `report_date` | daily; layer `dataLastEditDate` | 60 min | `count 0`, extent null — **a real empty state** | T14 |
| **Shelters — national** (E3) | FEMA ESF-6 (National Shelter System) Open Shelters | `https://gis.fema.gov/arcgis/rest/services/NSS/OpenShelters/FeatureServer/0` | `shelter_name`, `city`, `shelter_status`, `evacuation_capacity`, `post_impact_capacity`, `total_population`, `org_name`, `state` | no `editingInfo` — time of fetch + body hash | 30 min | no CA row in the ring | T14 T24 T25 |
| **Caltrans districts** (which LCS files to read) | Caltrans | `https://caltrans-gis.dot.ca.gov/arcgis/rest/services/CHboundary/District_Tiger_Lines/FeatureServer/0` | `DISTRICT` | static | once per selection | — | T16 |
| **Lane closures** (E4) | Caltrans Lane Closure System (planned work) | `https://cwwp2.dot.ca.gov/data/d{N}/lcs/lcsStatusD{NN}.json` — only the districts the ring touches | `lcs.location.begin.beginLatitude/beginLongitude/beginRoute/beginLocationName`, `lcs.location.travelFlowDirection`, `lcs.closure.typeOfClosure/facility/typeOfWork/lanesClosed`, `closureTimestamp.closureStartEpoch`, `code1097/code1098/code1022`, `recordTimestamp.recordEpoch` | ~5 min (`Last-Modified`); epochs are UTC **seconds** as strings | 5 min, selected incident only | 0 in place in the ring | T16 T17 |
| **Cameras** (E5) | Caltrans CCTV inventory + current images (`cwwp2.dot.ca.gov`) | `https://caltrans-gis.dot.ca.gov/arcgis/rest/services/CHhighway/CCTV/FeatureServer/0` | `OBJECTID`, `district`, `locationName`, `inService`, `currentImageURL`, `currentImageUpdateFrequency` | inventory static; each image 1–5 min | images 5 min, selected incident only | 0 cameras in the ring | T18 T19 |
| **Damage inspections** (E6) | CAL FIRE DINS master (`POSTFIRE_MASTER_DATA_SHARE`) | `https://services1.arcgis.com/jUJYIo9tSA7EHvfZ/arcgis/rest/services/POSTFIRE_MASTER_DATA_SHARE/FeatureServer/0` | `INCIDENTSTARTDATE`, `DAMAGE` | per campaign; `dataLastEditDate` | 60 min | `count 0` for the current year — **today's state everywhere** | T15 |
| **Significant weather** (E7) | National Weather Service (CAP alerts, JSON) | `https://api.weather.gov/alerts/active?point=<lat>,<lon>` | `features[].properties.event/severity/certainty/urgency/messageType/sent/expires/senderName`; top-level `updated`, `title` | `max-age=5`; `updated` | 2 min, selected incident only | `features: []` with `title` + `updated` | T20 T21 |
| **Earthquakes** (context; M4.0+ anchors) | USGS Earthquake Hazards Program | `https://earthquake.usgs.gov/earthquakes/feed/v1.0/summary/all_day.geojson` | `id` (top-level string), `properties.mag/place/time/status`, `metadata.generated` | regenerated every minute; rolling 24 h | 5 min | `features: []`, `count 0` | T22 |
| **Catalog drawer** | The California inventory `.private/data_sources/data_sources_ca.md` (crawled 2026-07-16) → build-time file `app/drawer-library-ca.json` | each listed `…/FeatureServer` or `…/MapServer` URL | service URL, host, agency (from the inventory's server table), service name | **not re-probed** — probed when pinned | — | — | T27 |

**Attribution line** (map credits, SITREP footer): *NIFC/WFIGS · CAL FIRE · Cal OES · CHHS · FEMA ESF-6 ·
Caltrans · NWS · USGS · basemap © its provider (from the catalog's own credit).*

**Licences, as the items state them.** WFIGS: NIFC disclaims liability for improper use. FIRIS: the State of
California makes no warranty on accuracy. CHHS Open Shelters: *"provided AS-IS · not to be aggregated"* — so
the app shows its rows beside FEMA's, labelled by source, and never merges them into one list. Cal OES
evacuation layers: public, *"for use by Cal OES personnel and supporting partners"*. USGS: public domain.
Caltrans: *"Copyright © 2020 State of California"*.

### 3.2 Considered and not bound — each with its reason

| Feed | Why not | Shown in the app as |
|---|---|---|
| CAL FIRE incidents API (`incidents.fire.ca.gov/…/GeoJsonList`) | Keyless and live, but **no `Access-Control-Allow-Origin`** and it drops `OPTIONS`; the house `server.mjs` opens no sockets, so there is nothing to proxy through (T23) | The rail's footer: *"CAL FIRE's incident list is not browser-readable — WFIGS is shown."* |
| Cal OES `Combined_Statewide_Evacuation_Layer_view` (July's evacuation URL) | **Frozen at 2025-01-08** — ~200 phantom Los Angeles orders (T13) | not shown |
| CAL FIRE `Combined_Statewide_Evacuation_Public_View` (jUJY org) | Live, but the owner marks it **DEPRECATED** in favour of the services5 view | not shown |
| Cal OES `CalOESShelters3`, CDSS `Active_Shelter_Sites_View` | Frozen 2019 / 2023 snapshots; capacity fields populated but all 0 (T14) | not shown |
| NASA FIRMS hotspots | The keyless, CORS-open route is a Living Atlas feed under the **Esri Master License Agreement** (and its `esritimeutc` runs +7 h); NASA's own area API needs a `MAP_KEY`; NASA's CSV has no CORS (T26) | not shown — a gated feed is not substituted |
| CHP CAD / QuickMap emergency closures | No keyless browser-readable feed recorded | E4 sub-line *"⊘ Emergency closures: no keyless feed — not shown."* |
| WFIGS resource posture (`TotalIncidentPersonnel`) | Unit/personnel posture is the watch wall's and the unit tracker's lane | not shown |
| DINS per-event public views (photos) | The photo pager is the damage viewer's device; E6 needs counts only | not shown |

## 4. Verify each URL first (terminal)

Every block below is **literal terminal output**, run on 2026-10-21 from a Windows workstation (Git-Bash,
curl, Python 3.12 — `python3` below is `python` on that terminal; the CCTV image check needs
`pip install pillow`). Blocks marked **re-probe** were run for this recipe at 12:26–12:31Z; blocks marked
**liveness** are the category's shared double-probe of the same day (10:57–11:58Z), pasted verbatim because
cadence needs two reads minutes apart. The reference incident is **NORTE, Orange County** (`{3C8A0BFF-…}`)
because it is the one California wildfire today with a published evacuation order. Traps are numbered
**T1…T27** inline; §4.12 indexes them.

### 4.1 Incidents — WFIGS (re-probe)

```bash
WF="https://services3.arcgis.com/T4QMspbfLg3qTGWY/arcgis/rest/services/WFIGS_Incident_Locations_Current/FeatureServer/0"
curl -s "$WF?f=json" | python3 -I -c "import sys,json,datetime as D;d=json.load(sys.stdin);e=d['editingInfo'];print(d['name'],'| objectIdField',d['objectIdField'],'|',d['geometryType'],'| maxRecordCount',d['maxRecordCount'],'| wkid',d['extent']['spatialReference']['wkid'],'| dataLastEditDate',D.datetime.fromtimestamp(e['dataLastEditDate']/1000,D.UTC).isoformat())"
for W in "POOState='US-CA'" "POOState='US-CA' AND IncidentTypeCategory='WF'" "POOState='US-CA' AND IncidentTypeCategory='RX'" \
         "POOState='US-CA' AND IncidentTypeCategory='WF' AND IncidentSize IS NOT NULL" \
         "POOState='US-CA' AND IncidentTypeCategory='WF' AND PercentContained IS NOT NULL" "POOState='US-ZZ'"; do
  printf '%-80s ' "$W"; curl -s -G "$WF/query" --data-urlencode "where=$W" -d returnCountOnly=true -d f=json; echo; done
```
```
## probed 2026-10-21T12:26:53Z
Incidents | objectIdField OBJECTID | esriGeometryPoint | maxRecordCount 2000 | wkid 4269 | dataLastEditDate 2026-10-21T12:21:55.933000+00:00
POOState='US-CA'                                                                 {"count":92}
POOState='US-CA' AND IncidentTypeCategory='WF'                                   {"count":72}
POOState='US-CA' AND IncidentTypeCategory='RX'                                   {"count":20}
POOState='US-CA' AND IncidentTypeCategory='WF' AND IncidentSize IS NOT NULL      {"count":31}
POOState='US-CA' AND IncidentTypeCategory='WF' AND PercentContained IS NOT NULL  {"count":10}
POOState='US-ZZ'                                                                 {"count":0}
```

```bash
curl -s -G "$WF/query" --data-urlencode "where=POOState='US-CA' AND IncidentTypeCategory='WF'" \
  -d "outFields=IrwinID,IncidentName,POOCounty,IncidentSize,PercentContained,ModifiedOnDateTime_dt" \
  --data-urlencode "orderByFields=ModifiedOnDateTime_dt DESC" -d resultRecordCount=8 -d outSR=4326 -d f=json | python3 -I -c "
import sys,json,datetime as D
d=json.load(sys.stdin)
for f in d['features']:
  a=f['attributes'];g=f['geometry']
  print(a['IncidentName'],'|',a['POOCounty'],'|',a['IncidentSize'],'ac |',a['PercentContained'],'% |',D.datetime.fromtimestamp(a['ModifiedOnDateTime_dt']/1000,D.UTC).strftime('%Y-%m-%dT%H:%MZ'),'|',a['IrwinID'],'|',round(g['x'],4),round(g['y'],4))"
# … and the same with where "… AND IncidentSize>100" and orderByFields "IncidentSize DESC"
```
```
LAC-380451 | Los Angeles | None ac | None % | 2026-10-21T11:24Z | {74E560B3-2214-44F4-BA7E-8054D348C4FF} | -118.3701 33.97
Gravel | Trinity | 0.1 ac | None % | 2026-10-21T10:54Z | {540FF21D-C46A-42BD-B106-D3C9F37E2D55} | -123.5701 40.8956
LAC-380413 | Los Angeles | None ac | None % | 2026-10-21T09:31Z | {7A242943-782D-43D9-AD58-BF663DB4EECB} | -118.1165 34.5794
LAC-380312 | Los Angeles | None ac | None % | 2026-10-21T06:15Z | {5C138E5F-85C4-4ADA-8544-71C6FD6CD026} | -118.029 34.5501
LAC-380214 | Los Angeles | None ac | None % | 2026-10-21T04:24Z | {25BEA139-4E9D-4E33-8304-ACAE6A8897BF} | -118.2017 33.922
LAC-380165 | Los Angeles | None ac | None % | 2026-10-21T03:18Z | {D8C18D6C-F4C9-42CB-80A1-46B87B4B922F} | -118.1799 33.991
CARBON | Los Angeles | None ac | None % | 2026-10-21T02:46Z | {0CCAE2DF-6264-472E-A571-20C0FEC38311} | -117.8536 33.9704
LAC-380082 | Los Angeles | None ac | None % | 2026-10-21T02:08Z | {F7279294-0C87-4E52-B304-DC4FE29F3366} | -118.1694 34.002
---largest
Timber | Monterey | 25350 ac | 97 % | 2026-10-21T00:10Z | {51374D2C-D96B-40F7-940B-6CB8E0A483A2} | -121.7175 36.2159
DOME | Mariposa | 6788 ac | 100 % | 2026-10-18T00:11Z | {AACFD673-4C1B-4CDF-B9DD-128E34BD7272} | -119.6162 37.5662
HENDERSON | San Diego | 3260 ac | 100 % | 2026-10-20T00:08Z | {AD30FEBB-78D6-48C2-B71C-DA2CC3A9331C} | -117.4094 33.3433
COOLEY | Mendocino | 1365 ac | 67 % | 2026-10-21T00:36Z | {730A7DAE-E447-4B05-BFF0-CCC274788DE5} | -123.1881 38.8197
NEURALIA | Kern | 1196 ac | 100 % | 2026-10-20T18:42Z | {5BE7B8CC-2C09-4F31-BF3B-5F1D26D5ADCD} | -117.986 35.2358
BOUQUET | Los Angeles | 1048 ac | 100 % | 2026-10-13T05:21Z | {0BACAA4F-B941-4883-91AA-907242FBD87D} | -118.4018 34.5618
NORTE | Orange | 570 ac | 92 % | 2026-10-21T00:18Z | {3C8A0BFF-1034-4509-917D-B3B2158C1239} | -117.6348 33.4797
CYRUS | Kern | 543 ac | 100 % | 2026-10-18T23:02Z | {A5B711D9-8ACA-457B-9212-88FA8CA7C9D8} | -118.418 35.6988
DANNY | Los Angeles | 150 ac | 100 % | 2026-10-13T17:35Z | {22AECF2E-9675-4B7B-BC4B-9296CB98E3D9} | -118.7956 34.7546
BRYSON | Los Angeles | 146.2 ac | 98 % | 2026-10-21T00:57Z | {B96CBE52-F5CA-40B7-8857-1284FEAA99DC} | -118.8377 34.0909
```

The full field set and its population (liveness, 2026-10-21 10:58Z — the same layer, 91 CA rows then):

```
 "fields": "97 fields"   (… IncidentName, IncidentSize, PercentContained, FireDiscoveryDateTime, ModifiedOnDateTime_dt,
                            POOState, POOCounty, IncidentTypeCategory, TotalIncidentPersonnel, ICS209ReportDateTime,
                            ContainmentDateTime, FireOutDateTime, IrwinID, UniqueFireIdentifier, ActiveFireCandidate …)
-- field population (where=POOState='US-CA')
 "IncidentName": "91/91", "IncidentSize": "41/91", "PercentContained": "10/91", "FireDiscoveryDateTime": "91/91",
 "ModifiedOnDateTime_dt": "91/91", "POOCounty": "91/91", "IncidentTypeCategory": "91/91", "TotalIncidentPersonnel": "10/91",
 "ICS209ReportDateTime": "10/91", "EstimatedCostToDate": "10/91", "ContainmentDateTime": "0/91", "FireOutDateTime": "0/91",
 "IncidentManagementOrganization": "10/91", "UniqueFireIdentifier": "91/91", "IrwinID": "91/91", "FireCause": "84/91",
 "POOProtectingAgency": "91/91"
-- CORS
 GET 200      Access-Control-Allow-Origin: *   Access-Control-Allow-Credentials: true   Vary: X-Esri-Authorization
 OPTIONS 200  Access-Control-Allow-Origin: *   Access-Control-Allow-Headers: Content-Type, Authorization, X-Esri-Authorization
-- empty-state where=POOState='US-ZZ'
{"objectIdFieldName": "OBJECTID", "uniqueIdField": {"name": "OBJECTID", "isSystemMaintained": true}, "globalIdFieldName": "GlobalID", "features": []}
10:57:20Z CA count 91  lastEditDate 10:32:15Z dataLastEditDate 10:16:19Z  max ModifiedOnDateTime_dt 10:54:15Z  CA body sha1 1765e0c80595  ALL sha1 7f8709341dc7
11:11:24Z CA count 91  lastEditDate 11:05:39Z dataLastEditDate 10:56:54Z  max ModifiedOnDateTime_dt 10:54:15Z  CA body sha1 1765e0c80595  ALL sha1 51e2f495a9be
11:25:26Z CA count 91  lastEditDate 11:05:39Z dataLastEditDate 10:56:54Z  max ModifiedOnDateTime_dt 10:54:15Z  CA body sha1 1765e0c80595  ALL sha1 51e2f495a9be
```

- **T1 — "Current" is not "burning".** 92 California rows = **72 wildfires (`WF`) + 20 prescribed burns
  (`RX`)**; the set also holds fully contained fires (DOME, HENDERSON, NEURALIA, BOUQUET, CYRUS, DANNY at 100 %).
  The rail filters `IncidentTypeCategory='WF'` and puts `RX` behind a counted chip; containment is shown, not
  used to hide anything by default.
- **T2 — Size and containment are mostly unreported.** Of 72 wildfires, `IncidentSize` is set on **31** and
  `PercentContained` on **10**. The rail and block 7/8 print *"not reported"* — never 0, never blank — and the
  "Hide 100 % contained" chip keeps null-containment rows visible.
- **T3 — Native sr is 4269** (NAD83) for incidents and FIRIS. Ask `outSR=4326` on every query.
- The empty state is `200` with `features: []` — the rail's quiet-season line renders on exactly that.
- Time encoding: `ModifiedOnDateTime_dt` is epoch ms UTC (10:54:15Z record seen at 10:58Z). Measured: one data
  edit in a 28-min window — poll at 5 min.

### 4.2 Perimeters — the join, and FIRIS's versions (re-probe)

```bash
WP="https://services3.arcgis.com/T4QMspbfLg3qTGWY/arcgis/rest/services/WFIGS_Interagency_Perimeters_Current/FeatureServer/0"
FI="https://services1.arcgis.com/jUJYIo9tSA7EHvfZ/arcgis/rest/services/CA_Perimeters_NIFC_FIRIS_public_view/FeatureServer/0"
curl -s -G "$WP/query" --data-urlencode "where=attr_POOState='US-CA'" -d "outFields=poly_IncidentName,poly_IRWINID,attr_IrwinID,poly_GISAcres,poly_DateCurrent,poly_FeatureCategory" -d returnGeometry=false -d f=json > wp.json
curl -s -G "$WF/query" --data-urlencode "where=POOState='US-CA'" -d "outFields=IrwinID,IncidentName" -d returnGeometry=false -d f=json > wf.json
python3 -I -c "
import json,datetime as D
wp=json.load(open('wp.json'))['features'];wf=json.load(open('wf.json'))['features']
ids={f['attributes']['IrwinID'] for f in wf}; idsl={i.lower() for i in ids}
print('WFIGS CA perimeters',len(wp))
for f in wp:
  a=f['attributes']
  print(' ',a['poly_IncidentName'],'|',a['poly_IRWINID'],'| attr_IrwinID',a['attr_IrwinID'],'|',a['poly_GISAcres'],'ac |',D.datetime.fromtimestamp(a['poly_DateCurrent']/1000,D.UTC).strftime('%Y-%m-%dT%H:%MZ'),'|',a['poly_FeatureCategory'],'| exact-join',a['poly_IRWINID'] in ids,'| case-insensitive-join',(a['poly_IRWINID'] or '').lower() in idsl)"
curl -s -G "$FI/query" --data-urlencode "where=displayStatus='Active'" -d "outFields=incident_name,source,poly_DateCurrent,area_acres,mission" -d returnGeometry=false -d f=json > fi.json
python3 -I -c "
import json,datetime as D,collections as C
fi=json.load(open('fi.json'))['features'];wf=json.load(open('wf.json'))['features']
names={(f['attributes']['IncidentName'] or '').strip().upper() for f in wf}
print('FIRIS Active rows',len(fi),'| incident_name null',sum(1 for f in fi if not f['attributes']['incident_name']))
g=C.defaultdict(list)
for f in fi:
  a=f['attributes']; g[((a['incident_name'] or '').strip().upper(),a['source'])].append(a)
print('distinct (incident_name,source) among Active',len(g))
m=sorted({k[0] for k in g if k[0] and k[0] in names}); print('names matching a WFIGS CA incident (case-insensitive):',len(m),m)
for k in [k for k in g if k[0] in ('NORTE','COOLEY')]:
  v=sorted(g[k],key=lambda a:a['poly_DateCurrent'] or 0)
  print(' ',k,'versions',len(v),'newest',D.datetime.fromtimestamp(v[-1]['poly_DateCurrent']/1000,D.UTC).strftime('%Y-%m-%dT%H:%MZ'),v[-1]['area_acres'],'ac')"
```
```
## probed 2026-10-21T12:27:22Z
WFIGS CA perimeters 8
  Bryson | {B96CBE52-F5CA-40B7-8857-1284FEAA99DC} | attr_IrwinID {B96CBE52-F5CA-40B7-8857-1284FEAA99DC} | None ac | 2026-10-17T17:49Z | Wildfire Daily Fire Perimeter | exact-join True | case-insensitive-join True
  Timber | {51374D2C-D96B-40F7-940B-6CB8E0A483A2} | attr_IrwinID {51374D2C-D96B-40F7-940B-6CB8E0A483A2} | 25349.505227651814 ac | 2026-10-09T09:18Z | Wildfire Daily Fire Perimeter | exact-join True | case-insensitive-join True
  COOLEY | {730A7DAE-E447-4B05-BFF0-CCC274788DE5} | attr_IrwinID {730A7DAE-E447-4B05-BFF0-CCC274788DE5} | 1370.2310066516034 ac | 2026-10-20T00:04Z | Wildfire Daily Fire Perimeter | exact-join True | case-insensitive-join True
  Norte | {3C8A0BFF-1034-4509-917D-B3B2158C1239} | attr_IrwinID {3C8A0BFF-1034-4509-917D-B3B2158C1239} | 570.3758044278342 ac | 2026-10-20T18:19Z | Wildfire Daily Fire Perimeter | exact-join True | case-insensitive-join True
  HENDERSON | {AD30FEBB-78D6-48C2-B71C-DA2CC3A9331C} | attr_IrwinID {AD30FEBB-78D6-48C2-B71C-DA2CC3A9331C} | 79.41170238146942 ac | 2026-10-19T18:37Z | Wildfire Daily Fire Perimeter | exact-join True | case-insensitive-join True
  CYRUS | {A5B711D9-8ACA-457B-9212-88FA8CA7C9D8} | attr_IrwinID {A5B711D9-8ACA-457B-9212-88FA8CA7C9D8} | 543 ac | 2026-10-13T21:54Z | Wildfire Daily Fire Perimeter | exact-join True | case-insensitive-join True
  SRF 2026 Rx | {19A10646-8BD1-48E6-912B-B279F66FA992} | attr_IrwinID {19A10646-8BD1-48E6-912B-B279F66FA992} | 1156 ac | 2026-10-19T03:28Z | Prescribed Fire | exact-join True | case-insensitive-join True
  Dome | {AACFD673-4C1B-4CDF-B9DD-128E34BD7272} | attr_IrwinID {AACFD673-4C1B-4CDF-B9DD-128E34BD7272} | 6787.904257490478 ac | 2026-10-11T12:02Z | Wildfire Daily Fire Perimeter | exact-join True | case-insensitive-join True
---FIRIS
FIRIS Active rows 60 | incident_name null 0
distinct (incident_name,source) among Active 13
names matching a WFIGS CA incident (case-insensitive): 4 ['COOLEY', 'HENDERSON', 'NORTE', 'TIMBER']
  ('NORTE', 'FIRIS') versions 2 newest 2026-10-17T02:22Z 570.2580591852749 ac
  ('COOLEY', 'CAL FIRE INTEL FLIGHT DATA') versions 5 newest 2026-10-19T20:26Z 1364.9 ac
```

Liveness, the same two layers (2026-10-21, shared double-probe):

```
10:57:20Z CA 8 / ALL 107  lastEditDate 10:05:38Z  dataLastEditDate 10:02:05Z  max poly_DateCurrent(CA) 2026-10-20T18:19:11Z  sha1 9f3828d15c8c
11:11:24Z CA 8 / ALL 107  lastEditDate 11:05:37Z  dataLastEditDate 10:02:05Z  (same)                                        sha1 9f3828d15c8c
11:25:26Z CA 8 / ALL 107  lastEditDate 11:05:37Z  dataLastEditDate 10:02:05Z  (same)                                        sha1 9f3828d15c8c
-- FIRIS: "sr": {"wkid": 4269, "latestWkid": 4269} · displayStatus [["Inactive", 433], ["Active", 60]] · type [["Heat Perimeter", 492], ["Isolated Heat", 1]]
-- FIRIS: count 493, lastEditDate 2026-10-20T22:00:17Z, body sha1 3113e85e87ba at all three snapshots (no change in 28 min; newest edit 13 h old)
-- FIRIS newest rows: … COOLEY "CAL FIRE INTEL FLIGHT DATA" Active 1364.9 (1792441560000) · COOLEY … 1155.96 (1792366200000) · COOLEY … 1036.76 · COOLEY … 731.42 · COOLEY … 557.48 · NORTE FIRIS Active 570.26 · NORTE FIRIS 465.39 …
```

- **T4 — One incident, two sizes.** COOLEY is **1365 ac** on the incident (`IncidentSize`, the ICS 209 figure)
  and **1370.23 ac** on its WFIGS perimeter (`poly_GISAcres`). Block 7 prints the incident's figure, labelled;
  the perimeter's GIS acres sit beside it as a separate number. Never average, never pick silently.
- **T5 — Two perimeter lanes, two join methods.** WFIGS joins **exactly** on IRWIN ID (`poly_IRWINID` =
  `IrwinID`, braces and upper case, **8 of 8**) but California has only **8** WFIGS perimeters (one is a
  prescribed burn). FIRIS is denser but has no IRWIN ID; its `incident_name` matches a WFIGS incident for
  **4 of 13** active names, case-insensitively. E1 prints which method found the perimeter: *"WFIGS, by
  IRWIN ID"* or *"FIRIS, by name within the ring"*.
- **T6 — FIRIS keeps every mapped version** (NORTE 2, COOLEY 5). "Current" = the newest `poly_DateCurrent` per
  (`incident_name`, `source`); the older versions are what the period bar replays — the only replay geometry
  this app draws, because it is the only geometry a source actually published for a past period.
- **T7 — `lastEditDate` ticks hourly with no data change** (10:05 → 11:05, same `dataLastEditDate`, same hash).
  Freshness uses `dataLastEditDate` or the record's own `poly_DateCurrent`, never `lastEditDate`.
  **Re-probed 2026-10-21 13:21–13:32Z — CHANGED:** on *both* WFIGS layers `dataLastEditDate` now also ticks
  ~every 10 min with an identical body (incidents 13:21:53 → 13:31:17, sha1 `981ab845bfa5` both reads;
  perimeters 13:22:21 → 13:32:08, sha1 `5aa8b7e48cbf`), and `lastEditDate` = `dataLastEditDate`. **For WFIGS,
  freshness uses only record times (`poly_DateCurrent`, `ModifiedOnDateTime_dt`); change is detected by a body
  hash.** FIRIS and the Cal OES aggregation stayed stable across both reads.

### 4.3 Evacuation zones — two layers, two id forms, one county gap table (re-probe)

```bash
A13="https://services5.arcgis.com/bz1uwWPKUInZBK94/arcgis/rest/services/California_Combined_Statewide_Evacuation_Public_View/FeatureServer/0"
A14="https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/CA_EVACUATIONS_CalOESHosted_view/FeatureServer/0"
A15="https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/County_Evacuation_Inventory_Public/FeatureServer/0"
curl -s "$A13?f=json" | python3 -I -c "import sys,json,datetime as D;d=json.load(sys.stdin);print('A-13',d['name'],'| oid',d['objectIdField'],'| dataLastEditDate',D.datetime.fromtimestamp(d['editingInfo']['dataLastEditDate']/1000,D.UTC).isoformat(timespec='seconds'),'| fields',[f['name'] for f in d['fields']])"
curl -s -G "$A13/query" -d "where=1=1" -d "outFields=zone_id,zone_status,zone_status_reason,county_name,data_source_name,last_updated,url" -d returnGeometry=false -d f=json | python3 -I -c "
import sys,json,datetime as D
for f in json.load(sys.stdin)['features']:
  a=f['attributes'];lu=a['last_updated']
  print('  ',a['zone_id'],'|',a['zone_status'],'|',(a['zone_status_reason'] or '')[:40],'|',a['county_name'],'|',a['data_source_name'],'|',D.datetime.fromtimestamp(lu/1000,D.UTC).strftime('%Y-%m-%d') if lu else None,'|',a['url'])"
curl -s "$A14?f=json" | python3 -I -c "import sys,json,datetime as D;d=json.load(sys.stdin);print('A-14',d['name'],'| oid',d['objectIdField'],'| dataLastEditDate',D.datetime.fromtimestamp(d['editingInfo']['dataLastEditDate']/1000,D.UTC).isoformat(timespec='seconds'))"
curl -s -G "$A14/query" -d "where=1=1" -d "outFields=ZONE_ID,STATUS,COUNTY,NOTES,EDIT_DATE,EditDate" -d returnGeometry=false -d f=json | python3 -I -c "
import sys,json,datetime as D
t=lambda v:D.datetime.fromtimestamp(v/1000,D.UTC).strftime('%Y-%m-%dT%H:%MZ') if v else None
for f in json.load(sys.stdin)['features']:
  a=f['attributes'];print('  ',a['ZONE_ID'],'|',a['STATUS'],'|',a['COUNTY'],'|',a['NOTES'],'| EDIT_DATE',t(a['EDIT_DATE']),'| EditDate',t(a['EditDate']))"
curl -s -G "$A15/query" --data-urlencode "where=CountyName IN ('Orange','Mendocino','Merced','Sacramento')" -d "outFields=CountyName,Evacuation_Data,Source,DataAcqStatus,Reference_App" -d returnGeometry=false -d f=json | python3 -I -c "
import sys,json
for f in json.load(sys.stdin)['features']: print('A-15',f['attributes'])"
```
```
## probed 2026-10-21T12:29:28Z
A-13 Zonehaven_Evacuation_Status_exp3 | oid OBJECTID | dataLastEditDate 2026-10-21T01:30:23+00:00 | fields ['OBJECTID', 'zone_id', 'zone_status', 'zone_status_reason', 'country_abbr', 'state_abbr', 'county_abbr', 'north_of', 'east_of', 'south_of', 'west_of', 'known_as', 'acreage', 'est_population', 'city_abbr', 'zone_sequence', 'zone_approval_status', 'last_updated', 'url', 'county_name', 'sub_zone_id', 'community', 'structure_count', 'zone_number', 'source_layer_objectid', 'source_layer_global_id', 'data_source_name', 'points', 'original_source_url', 'location_description', 'GlobalID', 'CreationDate', 'Creator', 'EditDate', 'Editor', 'Shape__Area', 'Shape__Length']
   KRN-722-B | Advisory | September 29, 2026: Soil instability con | Kern | Zonehaven | 2026-09-29 | https://protect.genasys.com/zones/US-CA-XKE-KRN-722-B
   PVL-E042 | Evacuation Order | Flooding | Tulare | Zonehaven | 2023-09-21 | https://protect.genasys.com/zones/US-CA-XTU-PVL-E042
   PVL-E044 | Evacuation Order | Flooding | Tulare | Zonehaven | 2023-09-21 | https://protect.genasys.com/zones/US-CA-XTU-PVL-E044
   PVL-E038 | Evacuation Order | Flooding | Tulare | Zonehaven | 2023-09-21 | https://protect.genasys.com/zones/US-CA-XTU-PVL-E038
   PVL-E032 | Evacuation Order | Flooding | Tulare | Zonehaven | 2023-09-21 | https://protect.genasys.com/zones/US-CA-XTU-PVL-E032
   PVL-E036 | Evacuation Order | Flooding | Tulare | Zonehaven | 2023-09-21 | https://protect.genasys.com/zones/US-CA-XTU-PVL-E036
   PVL-E039 | Evacuation Order | Flooding | Tulare | Zonehaven | 2023-09-21 | https://protect.genasys.com/zones/US-CA-XTU-PVL-E039
   PVL-E030 | Evacuation Order | Flooding | Tulare | Zonehaven | 2023-09-21 | https://protect.genasys.com/zones/US-CA-XTU-PVL-E030
   PVL-E034 | Evacuation Order | Flooding | Tulare | Zonehaven | 2023-09-21 | https://protect.genasys.com/zones/US-CA-XTU-PVL-E034
A-14 CA_EVACUATIONS | oid OBJECTID | dataLastEditDate 2026-10-19T14:51:33+00:00
   US-CA-XTU-PVL-E044 | Evacuation Order | TULARE | Flooding | EDIT_DATE 2023-09-20T22:33Z | EditDate 2026-09-02T07:55Z
   US-CA-XTU-PVL-E036 | Evacuation Order | TULARE | Flooding | EDIT_DATE 2023-09-20T22:33Z | EditDate 2026-09-02T07:55Z
   US-CA-XTU-PVL-E039 | Evacuation Order | TULARE | Flooding | EDIT_DATE 2023-09-20T22:33Z | EditDate 2026-09-02T07:55Z
   US-CA-XTU-PVL-E034 | Evacuation Order | TULARE | Flooding | EDIT_DATE 2023-09-20T22:33Z | EditDate 2026-09-02T07:55Z
   US-CA-XTU-PVL-E042 | Evacuation Order | TULARE | Flooding | EDIT_DATE 2023-09-20T22:33Z | EditDate 2026-09-02T07:55Z
   US-CA-XTU-PVL-E032 | Evacuation Order | TULARE | Flooding | EDIT_DATE 2023-09-20T22:33Z | EditDate 2026-09-02T07:55Z
   US-CA-XTU-PVL-E030 | Evacuation Order | TULARE | Flooding | EDIT_DATE 2023-09-20T22:33Z | EditDate 2026-09-02T07:55Z
   US-CA-XTU-PVL-E038 | Evacuation Order | TULARE | Flooding | EDIT_DATE 2023-09-20T22:33Z | EditDate 2026-09-02T07:55Z
   US-CA-Orange3975 | Evacuation Order | Orange | Fire Perimeter | EDIT_DATE None | EditDate 2026-10-18T01:01Z
A-15 {'CountyName': 'Mendocino', 'Evacuation_Data': 'Yes', 'Source': 'Zonehaven', 'DataAcqStatus': 'Acquired', 'Reference_App': 'https://www.google.com/maps/d/viewer?mid=1ySfuUOCIBfrqInWtETptr5nAPhGRjYD9&ll=39.39078951750244%2C-123.11507686572419&z=9'}
A-15 {'CountyName': 'Merced', 'Evacuation_Data': 'No', 'Source': None, 'DataAcqStatus': 'No Data', 'Reference_App': None}
A-15 {'CountyName': 'Orange', 'Evacuation_Data': 'Yes', 'Source': 'County', 'DataAcqStatus': 'Acquired', 'Reference_App': 'https://ocsdssd.maps.arcgis.com/apps/instant/lookup/index.html?appid=951aef48994a46f6b5feec0096e3b9a2'}
A-15 {'CountyName': 'Sacramento', 'Evacuation_Data': 'No', 'Source': 'County', 'DataAcqStatus': 'Disabled', 'Reference_App': 'https://emergency-preparedness-sacramentocounty.hub.arcgis.com/'}
```

The aggregation's own description and the county coverage table (2026-10-21, shared probe — literal):

```
-- item "California Evacuation Aggregation Layer", owner CalOESLaw_DM: "aggregated via FME every 5 minutes … fully updated every 5 minutes.
   During the update, there may be a brief period (10 sec) where the service is rebuilding and not all features are visible."
liveness: count 9, lastEditDate 2026-10-19T14:51:33Z, sha1 bf937ce3defa at 10:57, 11:11, 11:25 (CDT: 33f35fd2d5cf at 11:09, 11:21)
-- County_Evacuation_Inventory_Public: counts {"count": 58, "ids_len": 58}
Evacuation_Data {'groups': [('Yes', 51), ('No', 7)]}   DataAcqStatus {'groups': [('Acquired', 51), ('No Data', 4), ('Disabled', 3)]}
| **Gap — county feed exists but Disabled (3)** | Alpine, Sacramento, Stanislaus |
| **Gap — no data (4)** | Imperial, Kings, Merced, San Francisco |
-- July's view: "name": "Zonehaven_Evacuation_Status_exp3", … "editingInfo": {"lastEditDate": "2025-01-08T20:09:13Z", … "dataLastEditDate": "2025-01-08T20:09:13Z"}
-- counts {"count": 206, "ids_len": 206}  zone_status [["Evacuation Order", 121], ["Evacuation Warning", 78], ["Advisory", 7]]  county_name [["Los Angeles", 195], …]
```

- **T8 — The same zones under two id forms.** The status view says `PVL-E042`; the aggregation says
  `US-CA-XTU-PVL-E042`. The join key is the **last path segment of the status view's `url`**
  (`…/zones/US-CA-XTU-PVL-E042`), which equals the aggregation's `ZONE_ID`. The Orange County zone
  (`US-CA-Orange3975`, county-sourced) exists **only** in the aggregation — so the aggregation is the primary
  layer and the status view only enriches it. Compare `COUNTY` to `POOCounty` case-insensitively (`TULARE` /
  `Orange`).
- **T9 — Orders that never expired.** 8 of 9 Evacuation Orders statewide are Tulare flood zones last updated
  **2023-09-21**, still published as current. Any zone older than **30 days** renders *"unverified — check the
  issuer"* in its own class and makes E2 stale; it is never drawn as a current order.
- **T10 — Two dates, one meaningful.** `EDIT_DATE` is the source's; `EditDate` is the aggregator's write
  (`2026-09-02` on rows whose source date is 2023). Orange's `EDIT_DATE` is **null** → *"source date not
  published (the aggregation wrote it 2026-10-18 01:01Z)"*. No issuing-agency field exists in either layer:
  issuer = *"County of `county_name` via `data_source_name`"*, linked to the zone's `url`; for an
  aggregation-only zone, *"County of `COUNTY`"* linked to the county's `Reference_App`.
- **T11 — A rebuild can read empty.** The aggregation states a ~10 s rebuild window in which *"not all features
  are visible"*. A drop to 0 zones is **re-read once after 15 s** before the app says *"no zones in effect"* —
  never *"lifted"*.
- **T12 — Seven counties are gaps.** Imperial, Kings, Merced, San Francisco (`No Data`) and Alpine, Sacramento,
  Stanislaus (`Disabled`). For an incident in one of them E2 is **NO FEED HERE** with the county's
  `Reference_App` link where one exists.
- **T13 — July's evacuation URL is a frozen moment.** 206 zones, 195 in Los Angeles, last edited 2025-01-08.
  Binding it would draw ~200 phantom orders. Not bound.

Server-side distance query round the reference incident (re-probe):

```bash
P="-117.6348,33.4797"
q(){ printf '%-34s ' "$1"; curl -s -G "$2/query" --data-urlencode "where=${3:-1=1}" -d "geometry=$P" -d geometryType=esriGeometryPoint -d inSR=4326 -d spatialRel=esriSpatialRelIntersects -d distance=15 -d units=esriSRUnit_Kilometer -d returnCountOnly=true -d f=json; echo; }
q "evac A-13 (services5)"            "$A13"
q "evac A-14 (Cal OES aggregation)"  "$A14"
q "evac A-12 (deprecated jUJY)"      "https://services1.arcgis.com/jUJYIo9tSA7EHvfZ/arcgis/rest/services/Combined_Statewide_Evacuation_Public_View/FeatureServer/0"
q "shelters CHHS A-9"                "https://services7.arcgis.com/vA61DZby76ncaItU/arcgis/rest/services/Open_Shelters_Public/FeatureServer/0"
q "shelters FEMA NSS A-10"           "https://gis.fema.gov/arcgis/rest/services/NSS/OpenShelters/FeatureServer/0"
q "CCTV A-18 (all)"                  "https://caltrans-gis.dot.ca.gov/arcgis/rest/services/CHhighway/CCTV/FeatureServer/0"
q "CCTV A-18 (inService)"            "https://caltrans-gis.dot.ca.gov/arcgis/rest/services/CHhighway/CCTV/FeatureServer/0" "inService='True'"
q "DINS master (all years)"          "https://services1.arcgis.com/jUJYIo9tSA7EHvfZ/arcgis/rest/services/POSTFIRE_MASTER_DATA_SHARE/FeatureServer/0"
q "DINS master (2026 starts)"        "https://services1.arcgis.com/jUJYIo9tSA7EHvfZ/arcgis/rest/services/POSTFIRE_MASTER_DATA_SHARE/FeatureServer/0" "INCIDENTSTARTDATE >= DATE '2026-01-01'"
q "WFIGS perimeters"                 "$WP"
q "Caltrans districts"               "https://caltrans-gis.dot.ca.gov/arcgis/rest/services/CHboundary/District_Tiger_Lines/FeatureServer/0"
```
```
## probed 2026-10-21T12:27:37Z — point NORTE -117.6348,33.4797, distance 15 km
evac A-13 (services5)              {"count":0,"serverGens":{"minServerGen":236503,"serverGen":238688}}
evac A-14 (Cal OES aggregation)    {"count":1}
evac A-12 (deprecated jUJY)        {"count":1}
shelters CHHS A-9                  {"count":0}
shelters FEMA NSS A-10             {"count":0}
CCTV A-18 (all)                    {"count":39}
CCTV A-18 (inService)              {"count":39}
DINS master (all years)            {"error":{"code":400,"message":"","details":["24204: The spatial reference identifier (SRID) is not valid. The specified SRID must match one of the supported SRIDs displayed in the sys.spatial_reference_systems catalog view.","Unable to perform query. Please check your parameters."]}}
DINS master (2026 starts)          {"error":{"code":400,"message":"","details":["24204: The spatial reference identifier (SRID) is not valid. The specified SRID must match one of the supported SRIDs displayed in the sys.spatial_reference_systems catalog view.","Unable to perform query. Please check your parameters."]}}
WFIGS perimeters                   {"count":1}
Caltrans districts                 {"count":3}
```

The distance query works on every ArcGIS layer the app binds **except the DINS master** — see T15 (§4.6). The
one evacuation zone in NORTE's ring is the Orange County order that only the aggregation carries (T8).

### 4.4 Shelters (re-probe)

```bash
curl -s -G "https://services7.arcgis.com/vA61DZby76ncaItU/arcgis/rest/services/Open_Shelters_Public/FeatureServer/0/query" -d "where=1=1" -d returnCountOnly=true -d f=json; echo " <- CHHS Open_Shelters_Public count"
curl -s "https://services7.arcgis.com/vA61DZby76ncaItU/arcgis/rest/services/Open_Shelters_Public/FeatureServer/0?f=json" | python3 -I -c "import sys,json,datetime as D;d=json.load(sys.stdin);print('CHHS',d['name'],'| oid',d['objectIdField'],'| dataLastEditDate',D.datetime.fromtimestamp(d['editingInfo']['dataLastEditDate']/1000,D.UTC).isoformat(timespec='seconds'),'| fields',[f['name'] for f in d['fields']])"
curl -s -G "https://gis.fema.gov/arcgis/rest/services/NSS/OpenShelters/FeatureServer/0/query" --data-urlencode "where=state='CA'" -d "outFields=shelter_name,city,shelter_status,evacuation_capacity,post_impact_capacity,total_population,org_name" -d returnGeometry=false -d f=json | python3 -I -c "import sys,json;d=json.load(sys.stdin);print('FEMA NSS CA rows',len(d['features']),'| objectIdFieldName',d.get('objectIdFieldName'));[print('  ',f['attributes']) for f in d['features']]"
```
```
## probed 2026-10-21T12:29:50Z
{"count":0} <- CHHS Open_Shelters_Public count
CHHS Shelter_Sites | oid OBJECTID | dataLastEditDate 2026-10-20T14:03:18+00:00 | fields ['OBJECTID', 'GlobalID', 'address', 'city', 'state', 'zipcode', 'county', 'site_type', 'name', 'report_date']
FEMA NSS CA rows 1 | objectIdFieldName objectid
   {'shelter_name': 'Bellevue Recreation Center', 'city': 'Los Angeles', 'shelter_status': 'OPEN', 'evacuation_capacity': 0, 'post_impact_capacity': 50, 'total_population': 26, 'org_name': 'ARC OF GREATER LOS ANGELES'}
```

The two old shelter layers (2026-10-21, shared probe — literal):

```
CalOESShelters3: "editingInfo": {"lastEditDate": "2022-03-17T03:30:11Z", "dataLastEditDate": "2022-03-17T03:30:11Z"} · counts {"count": 7} · status [["Closed", 7]] · date_opened max 2019-02-28T00:44:15Z
CDSS_Active_Shelter_Sites_View: "dataLastEditDate": "2023-08-01T18:11:11Z" · counts {"count": 234} · site_status [["Closed", 232], ["Open", 2]]
  -- overall_capacity>0: 0 · census>0: 0 · midnight_count>0: 0 · site_status='Open': 2 · close_date IS NULL: 18
Open_Shelters_Public item: "… updated at 7am each morning. It contains congregate shelters and TEPs open as of the previous day. … non-congregate shelters,
         such as hotel rooms, which are not included in this dataset …"   licence: This data is provided AS-IS  This data is not to be aggregated
FEMA CORS GET 200 {'Server': 'cloudflare', 'access-control-allow-origin': '*', 'access-control-allow-methods': 'GET, POST, OPTIONS', …}
## population (1=1): "evacuation_capacity": "2/4", "post_impact_capacity": "2/4", "total_population": "2/4", "pet_accommodations_code": "4/4"
```

- **T14 — Empty is a state; frozen is a trap.** California Open Shelters answers **0 rows** — a real empty
  state, rebuilt at 07:00 PT (its last rebuild, 2026-10-20 14:03Z = 07:03 PDT, is the time of record) and
  listing shelters open **as of the previous day**; it publishes **no capacity**. FEMA's list carries capacity
  and `total_population` and one California row (Los Angeles, outside NORTE's ring). Both are shown, labelled by
  source, never merged (CHHS: *"not to be aggregated"*). The two older layers are frozen (2019, 2023) with
  capacity fields that are populated but all 0 — not bound. FEMA blanks are `" "` (a space), not null.

### 4.5 Lane closures — which districts, and what is "in place" (re-probe)

```bash
P="-117.6348,33.4797"
curl -s -G "https://caltrans-gis.dot.ca.gov/arcgis/rest/services/CHboundary/District_Tiger_Lines/FeatureServer/0/query" -d "where=1=1" -d "geometry=$P" -d geometryType=esriGeometryPoint -d inSR=4326 -d spatialRel=esriSpatialRelIntersects -d distance=15 -d units=esriSRUnit_Kilometer -d outFields=DISTRICT -d returnGeometry=false -d f=json | python3 -I -c "import sys,json;print('districts within 15 km:',sorted(f['attributes']['DISTRICT'] for f in json.load(sys.stdin)['features']))"
for N in 07 08 12; do n=$((10#$N)); curl -s -D h$N.txt -o lcs$N.json "https://cwwp2.dot.ca.gov/data/d$n/lcs/lcsStatusD$N.json"; echo "d$n $(grep -i '^last-modified' h$N.txt | tr -d '\r') | bytes $(stat -c %s lcs$N.json) | $(grep -i '^access-control-allow-origin' h$N.txt | tr -d '\r')"; done
python3 -I -c "
import json,math,time
lon,lat=-117.6348,33.4797
def km(a,b,c,d):
  R=6371.0088;p=math.radians;dl=p(c-a);dp=p(d-b)
  h=math.sin(dp/2)**2+math.cos(p(b))*math.cos(p(d))*math.sin(dl/2)**2
  return 2*R*math.asin(math.sqrt(h))
for N in ('07','08','12'):
  rows=json.load(open(f'lcs{N}.json'))['data']
  inplace=[r for r in rows if r['lcs']['closure']['code1097']['isCode1097']=='true' and r['lcs']['closure']['code1098']['isCode1098']=='false' and r['lcs']['closure']['code1022']['isCode1022']=='false']
  near=[r for r in inplace if km(lon,lat,float(r['lcs']['location']['begin']['beginLongitude']),float(r['lcs']['location']['begin']['beginLatitude']))<=15]
  print(f'd{int(N)} rows',len(rows),'| in place now (1097 & !1098 & !1022)',len(inplace),'| begin point within 15 km straight-line',len(near))"
```
```
## probed 2026-10-21T12:28:19Z
districts within 15 km: [8, 11, 12]
d7 Last-Modified: Wed, 21 Oct 2026 12:25:00 GMT | bytes 14184163 | Access-Control-Allow-Origin: *
d8 Last-Modified: Wed, 21 Oct 2026 12:26:31 GMT | bytes 3729780 | Access-Control-Allow-Origin: *
d12 Last-Modified: Wed, 21 Oct 2026 12:27:20 GMT | bytes 2069465 | Access-Control-Allow-Origin: *
d7 rows 4652 | in place now (1097 & !1098 & !1022) 61 | begin point within 15 km straight-line 0
d8 rows 1229 | in place now (1097 & !1098 & !1022) 28 | begin point within 15 km straight-line 0
d12 rows 681 | in place now (1097 & !1098 & !1022) 6 | begin point within 15 km straight-line 0
```

(District 7 was fetched before the district query returned; it is printed because its size is the point of
T16. District 11 is read by the app the same way.) The record shape and the statewide picture (2026-10-21,
shared probe — literal):

```
OPTIONS https://cwwp2.dot.ca.gov/data/d3/lcs/lcsStatusD03.json  status=405 bytes=575  Content-Type: text/html
sample (d3) {"lcs": {"index": "C5BB-0001-2026-10-23-21:01:00", "recordTimestamp": {"recordDate": "2026-10-21", "recordTime": "03:58:01", "recordEpoch": "1792580281"},
 "location": {"travelFlowDirection": "North", "begin": {"beginDistrict": "3", "beginLocationName": "25th Ave", "beginNearbyPlace": "Sacramento",
   "beginLongitude": "-121.517051", "beginLatitude": "38.533955", "beginCounty": "Sacramento", "beginRoute": "I-5", "beginPostmile": "19.954" …}, "end": {…}},
 "closure": {"closureID": "C5BB", "closureTimestamp": {"closureStartDate": "2026-10-23", "closureStartTime": "21:01:00", "closureStartEpoch": "1792814460",
   "closureEndEpoch": "1792843140", "isClosureEndIndefinite": "false"}, "facility": "Mainline", "typeOfClosure": "Lane", "typeOfWork": "Utility Work",
   "durationOfClosure": "Standard", "estimatedDelay": "Not Reported", "lanesClosed": "4, RShoulder", "totalExistingLanes": "4", "isCHINReportable": "false",
   "code1097": {"isCode1097": "false", …}, "code1098": {"isCode1098": "false", …}, "code1022": {"isCode1022": "false", …}}}}
STATEWIDE (11:03:02Z) {'rows': 11038, 'future(start>now)': 8472, 'in_window': 1742, '1097_in_place(1097 & !1098 & !1022)': 518, '1098_done': 648,
  '1022_cancelled': 1178, 'Full': 4802, 'lat_ok': 11038, 'indefinite': 40}
d1  10:55:39 589 → 11:10:37 589 → 11:25:32 589      d7  10:53:41 4652 → 11:09:40 4652 → 11:25:05 4652
```

- **T16 — Lane closures are planned work, and one file is 14 MB.** 8,472 of 11,038 rows start in the future;
  *in place now* = `code1097` true and `code1098` / `code1022` false. E4 is labelled **"planned lane closures"**,
  and emergency closures are a stated gap. District 7 alone is **14.2 MB** per poll, so the app reads only the
  districts the ring touches (the `DISTRICT` distance query above — NORTE: 8, 11, 12) and only while an incident
  is selected. A closure is in the ring when its **begin point** is within the radius (the end point is not
  used — a design choice, not a data gap: re-probed 2026-10-21 13:2xZ, `end.endLatitude`/`endLongitude` are
  populated on 680 of 680 District 12 rows).
- **T17 — Plain GET only.** `OPTIONS` is 405; a simple `GET` with no custom headers returns
  `Access-Control-Allow-Origin: *`. Any added header (an `Accept`, a cache-buster header) triggers a
  preflight and fails. `recordDate`/`recordTime` are Pacific local; the epochs are UTC **seconds**, as strings.

### 4.6 Damage inspections — DINS (re-probe)

```bash
DM="https://services1.arcgis.com/jUJYIo9tSA7EHvfZ/arcgis/rest/services/POSTFIRE_MASTER_DATA_SHARE/FeatureServer/0"
E="-117.797,33.344,-117.473,33.615"
for W in "1=1" "INCIDENTSTARTDATE >= DATE '2026-01-01'"; do printf 'DINS envelope %-42s ' "$W"; curl -s -G "$DM/query" --data-urlencode "where=$W" -d "geometry=$E" -d geometryType=esriGeometryEnvelope -d inSR=4326 -d spatialRel=esriSpatialRelIntersects -d returnCountOnly=true -d f=json; echo; done
printf 'DINS 2026 statewide (no geometry)              '; curl -s -G "$DM/query" --data-urlencode "where=INCIDENTSTARTDATE >= DATE '2026-01-01'" -d returnCountOnly=true -d f=json; echo
printf 'DINS newest INCIDENTSTARTDATE                  '; curl -s -G "$DM/query" -d "where=1=1" -d 'outStatistics=[{"statisticType":"max","onStatisticField":"INCIDENTSTARTDATE","outStatisticFieldName":"newest"}]' -d f=json | python3 -I -c "import sys,json,datetime as D;d=json.load(sys.stdin);v=d['features'][0]['attributes']['newest'];print(D.datetime.fromtimestamp(v/1000,D.UTC).date())"
```
```
## probed 2026-10-21T12:27:59Z
DINS envelope 1=1                                        {"count":133}
DINS envelope INCIDENTSTARTDATE >= DATE '2026-01-01'     {"count":0}
DINS 2026 statewide (no geometry)              {"count":0}
DINS newest INCIDENTSTARTDATE                  2025-11-23
```

Identity and the damage classes (2026-10-21, shared probe — literal):

```
-- master identity: "name": "POSTFIRE", objectIdField "OBJECTID", geometryType esriGeometryPoint, maxRecordCount 2000,
   sr {"wkid": 102962, "latestWkid": 6414}, editingInfo {"lastEditDate": "2026-02-04T20:29:23Z", "dataLastEditDate": "2026-01-06T21:51:41Z"}
-- counts {"count": 132522, "ids_len": 132522}
-- page  {"ids_returned": 5000, "features_returned": 2000, "exceededTransferLimit": true}
-- DAMAGE [["Destroyed (>50%)", 70390], ["No Damage", 54414], ["Affected (>0-10%)", 5057], ["Minor (10-25%)", 1356], ["Major (25-50%)", 714], ["Inaccessible", 591]]
-- CORS GET 200 Access-Control-Allow-Origin: * | OPTIONS 200 *
```

- **T15 — The DINS master refuses a 4326 distance query.** Its native sr is **102962** (California Albers);
  `distance` + `inSR=4326` returns HTTP 200 carrying `{"error":{"code":400 … "24204: The spatial reference
  identifier (SRID) is not valid …"}}`. An **envelope** query in 4326 works (133 inspections ever in NORTE's
  box). The app queries the ring's bounding envelope, then keeps points within the radius by haversine, and
  treats any `{error}` body as a failed fetch, never as zero. **No inspection exists for 2026** (0 statewide;
  newest event 2025-11-23) → E6 is NO FEED HERE with that citation. The `dataLastEditDate` is the layer's
  time of record; the item's later `modified` date is a metadata edit.

### 4.7 Cameras — the image is not the camera (re-probe)

```bash
curl -s -G "https://caltrans-gis.dot.ca.gov/arcgis/rest/services/CHhighway/CCTV/FeatureServer/0/query" --data-urlencode "where=inService='True'" -d "geometry=-117.6348,33.4797" -d geometryType=esriGeometryPoint -d inSR=4326 -d distance=15 -d units=esriSRUnit_Kilometer -d "outFields=OBJECTID,district,locationName,route,currentImageURL,currentImageUpdateFrequency,streamingVideoURL" -d outSR=4326 -d f=json > cctv.json
curl -s -I -H "Origin: http://localhost:8041" "https://caltrans-gis.dot.ca.gov/arcgis/rest/services/CHhighway/CCTV/FeatureServer/0/query?where=1%3D1&returnCountOnly=true&f=json" | grep -i "^access-control-allow-origin\|^HTTP" | tr -d '\r'
python3 -I -c "
import json,urllib.request,io,collections as C
from PIL import Image
d=json.load(open('cctv.json'));fs=d['features']
print('CCTV inService within 15 km of NORTE:',len(fs),'| exceededTransferLimit',d.get('exceededTransferLimit'),'| districts',C.Counter(f['attributes']['district'] for f in fs))
res=C.Counter();ex=[]
for f in fs:
  a=f['attributes']
  try:
    r=urllib.request.urlopen(urllib.request.Request(a['currentImageURL'],headers={'User-Agent':'Mozilla/5.0'}),timeout=20)
    b=r.read();lm=r.headers.get('Last-Modified');acao=r.headers.get('Access-Control-Allow-Origin')
    im=Image.open(io.BytesIO(b)).convert('L');px=list(im.getdata());w=sum(1 for v in px if v>235)/len(px)
    k='placeholder' if w>0.6 else 'image';res[k]+=1
    if len(ex)<4 or k=='placeholder' and sum(1 for e in ex if e[1]=='placeholder')<2: ex.append((a['locationName'],k,round(w,2),r.status,r.headers.get('Content-Type'),len(b),lm,acao))
  except Exception as e:
    res['error:'+type(e).__name__+(':'+str(getattr(e,'code','')) if hasattr(e,'code') else '')]+=1
print('image classification (white-fraction > 0.6 = placeholder card):',dict(res))
for e in ex: print('  ',e)"
```
```
## probed 2026-10-21T12:30:09Z
HTTP/1.1 200 OK
Access-Control-Allow-Origin: http://localhost:8041
<string>:12: DeprecationWarning: Image.Image.getdata is deprecated and will be removed in Pillow 14 (2027-10-15). Use get_flattened_data instead.
CCTV inService within 15 km of NORTE: 39 | exceededTransferLimit None | districts Counter({12: 39})
image classification (white-fraction > 0.6 = placeholder card): {'error:HTTPError:500': 7, 'image': 32}
   ('I-5 : (211) Pico', 'image', 0.03, 200, 'image/jpeg', 22332, 'Wed, 21 Oct 2026 12:25:09 GMT', '*')
   ('I-5 : (235) SR73', 'image', 0.02, 200, 'image/jpeg', 25349, 'Wed, 21 Oct 2026 12:25:09 GMT', '*')
   ('I-5 : (89) North of La Paz Road (South of Alicia)', 'image', 0.04, 200, 'image/jpeg', 24706, 'Wed, 21 Oct 2026 12:28:06 GMT', '*')
   ('I-5 : (214) Camino De Estrella On', 'image', 0.02, 200, 'image/jpeg', 32003, 'Wed, 21 Oct 2026 12:28:06 GMT', '*')
```

The statewide classification and the card itself (2026-10-21, shared probe — literal):

```
-- counts {"count": 2936, "ids_len": 2936}
-- page size (5000) {"ids_returned": 2000, "features_returned": 2000, "exceededTransferLimit": true}
-- population "currentImageURL": "2936/2936", "streamingVideoURL": "1964/2936", "inService": "2936/2936", "imageDescription": "136/2936"
-- inService [["True", 2836], ["False", 100]]
-- currentImageUpdateFrequency [["5", 1057], ["2", 894], ["3", 468], ["1", 368], ["15", 74], ["10", 38], ["60", 29], ["Not Reported", 4], ["20", 4]]
-- full fleet (2836 inService='True'), white-fraction classifier (verified by eye on 4 images: real 0.14, placeholders 0.87/0.88/0.87):
STATEWIDE {'image': 2011, 'placeholder': 743, 'http500': 82}
  d4 {'placeholder': 271, 'image': 415, 'http500': 1}   d7 {'image': 108, 'placeholder': 207, 'http500': 3}   d12 {'image': 165, 'http500': 61, 'placeholder': 27}
Looked at: `cam0.jpg` (D4 TVH13, real night scene, burned-in "10/21/2026 04:00:08 PDT"); `cam_d7_ph1.jpg` (D7 I-5 Buena Vista) = white card
"**Temporarily Unavailable**", footer "Wednesday, October 21, 2026 04:27:59 PDT"
```

  **Build finding 2026-10-21 (live suite):** the SRID error occurs only when `outSR` is absent — the same
  distance query **with `outSR=4326`** returns `{"count":133}` and features (all within 9.94 km). The app keeps the
  envelope + haversine route as written; the live suite records the finding as a passing assertion.
- **T18 — "Image loads" is not "camera works".** Statewide, **743 of 2,836** in-service cameras (26 %) return
  HTTP 200 `image/jpeg` with a fresh `Last-Modified` — of a white *"Temporarily Unavailable"* card; 82 more
  return 500. In NORTE's ring today: **39 in service, 32 images, 0 cards, 7 HTTP 500**. Status, type, size and
  date all pass a card; only pixels catch it. The app draws each image to a canvas and counts the share of
  near-white pixels (`> 235` of 255); above **0.6** it is an *unavailable card*. The threshold is asserted in the
  live suite against one real image and one card.
  **Build finding 2026-10-21:** a card can also carry a **stale** burned-in date (*"Friday, September 04, 2026
  09:18:01 PDT"*) and, in one District 7 case (*I-5 : (7) Triggs*), a `Last-Modified` ~1,126 h old — neither
  header nor footer is reliable; the pixel test stays (live image 0.13 vs card 0.86).
- **T19 — Two CORS postures on one camera.** The inventory echoes the request's `Origin` (not `*`); the image
  host sends `*`, so `img.crossOrigin = "anonymous"` makes the image canvas-readable and `fetch()` can read its
  `Last-Modified`. `maxRecordCount` is 2000 below the 2,936 inventory — the ring query never approaches it, but
  any statewide read must page. `inService` is the **string** `'True'`.

### 4.8 Weather at the point of origin — NWS (re-probe)

```bash
UA="User-Agent: (strata-app-builder COP probe, info@example.invalid)"
for PT in "33.4797,-117.6348" "37.9,-119.0"; do curl -s -D nh.txt -H "$UA" -H "Accept: application/geo+json" "https://api.weather.gov/alerts/active?point=$PT" | python3 -I -c "
import sys,json
d=json.load(sys.stdin);fs=d['features']
print('NWS point $PT | HTTP 200 | features',len(fs),'| updated',d.get('updated'),'| title',d.get('title'))
for f in fs[:3]:
  p=f['properties'];print('   ',p['event'],'|',p['severity'],p['certainty'],p['urgency'],'|',p['messageType'],'| sent',p['sent'],'| expires',p['expires'],'| senderName',p['senderName'],'| geometry',None if f['geometry'] is None else f['geometry']['type'])"; grep -i "^access-control-allow-origin\|^cache-control" nh.txt | tr -d '\r'; done
curl -s -H "$UA" "https://api.weather.gov/alerts/active/count" | python3 -I -c "import sys,json;d=json.load(sys.stdin);print('NWS active count total',d['total'],'| CA',d['areas'].get('CA'))"
```
```
## probed 2026-10-21T12:29:50Z
NWS point 33.4797,-117.6348 | HTTP 200 | features 0 | updated 2026-10-21T12:28:39+00:00 | title Current watches, warnings, and advisories for 33.4797 N, 117.6348 W
Access-Control-Allow-Origin: *
Cache-Control: public, max-age=5, s-maxage=5
NWS point 37.9,-119.0 | HTTP 200 | features 1 | updated 2026-10-21T12:28:39+00:00 | title Current watches, warnings, and advisories for 37.9 N, 119 W
    Winter Weather Advisory | Moderate Likely Expected | Update | sent 2026-10-21T01:39:00-07:00 | expires 2026-10-22T05:00:00-07:00 | senderName NWS Reno NV | geometry None
Access-Control-Allow-Origin: *
Cache-Control: public, max-age=5, s-maxage=5
NWS active count total 405 | CA 6
```

The state-wide form (2026-10-21, shared probe — literal):

```
GET https://api.weather.gov/alerts/active?area=CA 200 application/geo+json … Cache-Control: public, max-age=5, s-maxage=5
features 6 … geometry: {'null': 6}
GET https://api.weather.gov/alerts?area=CA&limit=500 200 features 255 … messageType {'Update': 180, 'Alert': 61, 'Cancel': 14} … geometry {'null': 253, 'Polygon': 2}
CORS OPTIONS 200 {'Access-Control-Allow-Methods': 'GET', 'Access-Control-Allow-Headers': 'API-Key, User-Agent', 'Access-Control-Max-Age': '86400', 'Access-Control-Allow-Origin': '*'}
```

- **T20 — Alert geometry is almost always null** (6/6 active in California; 253/255 in seven days), so a map of
  alert polygons shows ~1 % of them. E7 asks the question the other way round — `?point=<lat>,<lon>` returns the
  alerts **in effect at the point of origin** (0 at NORTE; 1 at the Mono test point). The answer is counted and
  listed, not drawn. Times carry a local offset (`-07:00`) — normalise before comparing. Show `senderName`;
  never show the `sender` field (it can carry a staff e-mail).
- **T21 — Cancels are not in `/active`.** An alert that is cancelled simply disappears from the point answer; the
  app says *"no longer in effect at the point of origin (last seen 14:02)"*, never *"cancelled"*.
- A browser cannot set `User-Agent`; the request carries only `Accept: application/geo+json`, a CORS-safelisted
  header, so there is no preflight.

### 4.9 Earthquakes — USGS (re-probe)

```bash
curl -s "https://earthquake.usgs.gov/earthquakes/feed/v1.0/summary/all_day.geojson" | python3 -I -c "
import sys,json,datetime as D
d=json.load(sys.stdin);m=d['metadata']
ca=[f for f in d['features'] if -124.5<f['geometry']['coordinates'][0]<-114 and 32.4<f['geometry']['coordinates'][1]<42.1]
print('all_day generated',D.datetime.fromtimestamp(m['generated']/1000,D.UTC).isoformat(timespec='seconds'),'| count',m['count'],'| CA bbox',len(ca),'| CA bbox M>=4.0',sum(1 for f in ca if (f['properties']['mag'] or 0)>=4.0),'| CA max mag',max((f['properties']['mag'] or 0) for f in ca) if ca else None)
f=ca[0];p=f['properties'];print('  sample id',repr(f['id']),'| time',p['time'],'| mag',p['mag'],'|',p['place'],'| status',p['status'])"
curl -s "https://earthquake.usgs.gov/fdsnws/event/1/count?format=geojson&minlatitude=32.4&maxlatitude=42.1&minlongitude=-124.5&maxlongitude=-114&minmagnitude=4&starttime=$(date -u -d '-1 day' +%FT%T)"; echo " <- fdsnws count, M4.0+, CA box, last 24 h"
```
```
all_day generated 2026-10-21T12:29:11+00:00 | count 163 | CA bbox 63 | CA bbox M>=4.0 0 | CA max mag 2.51
  sample id 'nc75452851' | time 1792585189280 | mag 1.46 | 6 km WNW of Cobb, CA | status automatic
{"count":0,"maxAllowed":20000} <- fdsnws count, M4.0+, CA box, last 24 h
```
Liveness (2026-10-21, shared probe — literal):
```
10:57:20Z n 172 CA-bbox 69 generated 10:57:11Z max time 10:43:17Z sha1 c8aeea50966f
11:11:24Z n 168 CA-bbox 66 generated 11:11:11Z max time 10:43:17Z sha1 c8b745e0bdc9
11:25:26Z n 166 CA-bbox 64 generated 11:25:11Z max time 10:43:17Z sha1 b0a0935f5472
```

- **T22 — A rolling 24-hour window.** The count fell 172 → 168 → 166 with no new event: rows age out. A fall is
  never an alarm. The California box also catches Nevada and Baja — every quake card prints USGS's own `place`
  text, and the chip says *"California box"*, not *"California"*. Today: **0** events of M4.0+ → the earthquake
  chip's designed empty line. `id` is a top-level **string**; `time` is epoch ms UTC.

### 4.10 Browser reachability — every bound host, one `Origin` (re-probe)

```bash
for U in \
 "https://services3.arcgis.com/T4QMspbfLg3qTGWY/arcgis/rest/services/WFIGS_Incident_Locations_Current/FeatureServer/0/query?where=1%3D0&f=json" \
 "https://services3.arcgis.com/T4QMspbfLg3qTGWY/arcgis/rest/services/WFIGS_Interagency_Perimeters_Current/FeatureServer/0/query?where=1%3D0&f=json" \
 "https://services1.arcgis.com/jUJYIo9tSA7EHvfZ/arcgis/rest/services/CA_Perimeters_NIFC_FIRIS_public_view/FeatureServer/0/query?where=1%3D0&f=json" \
 "https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/CA_EVACUATIONS_CalOESHosted_view/FeatureServer/0/query?where=1%3D0&f=json" \
 "https://services5.arcgis.com/bz1uwWPKUInZBK94/arcgis/rest/services/California_Combined_Statewide_Evacuation_Public_View/FeatureServer/0/query?where=1%3D0&f=json" \
 "https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/County_Evacuation_Inventory_Public/FeatureServer/0/query?where=1%3D0&f=json" \
 "https://services7.arcgis.com/vA61DZby76ncaItU/arcgis/rest/services/Open_Shelters_Public/FeatureServer/0/query?where=1%3D0&f=json" \
 "https://gis.fema.gov/arcgis/rest/services/NSS/OpenShelters/FeatureServer/0/query?where=1%3D0&f=json" \
 "https://services1.arcgis.com/jUJYIo9tSA7EHvfZ/arcgis/rest/services/POSTFIRE_MASTER_DATA_SHARE/FeatureServer/0/query?where=1%3D0&f=json" \
 "https://caltrans-gis.dot.ca.gov/arcgis/rest/services/CHboundary/District_Tiger_Lines/FeatureServer/0/query?where=1%3D0&f=json" \
 "https://cwwp2.dot.ca.gov/data/d12/lcs/lcsStatusD12.json" \
 "https://api.weather.gov/alerts/active?area=CA" \
 "https://earthquake.usgs.gov/earthquakes/feed/v1.0/summary/all_day.geojson" \
 "https://incidents.fire.ca.gov/umbraco/api/IncidentApi/GeoJsonList?inactive=false" ; do
 h=$(curl -s -o /dev/null -D - -H "Origin: http://localhost:8041" -H "User-Agent: Mozilla/5.0" "$U" | tr -d '\r'); st=$(echo "$h" | head -1 | cut -d' ' -f2); ao=$(echo "$h" | grep -i '^access-control-allow-origin' | cut -d' ' -f2-)
 printf '%s  ACAO=%-24s %s\n' "$st" "${ao:-<none>}" "$(echo "$U" | sed -E 's#https://([^/]+)/.*/([^/]+)/(FeatureServer|MapServer).*#\1 … \2#; s#\?.*##')"; done
```
```
## probed 2026-10-21T12:31:04Z — GET with Origin: http://localhost:8041
200  ACAO=*                        services3.arcgis.com … WFIGS_Incident_Locations_Current
200  ACAO=*                        services3.arcgis.com … WFIGS_Interagency_Perimeters_Current
200  ACAO=*                        services1.arcgis.com … CA_Perimeters_NIFC_FIRIS_public_view
200  ACAO=*                        services.arcgis.com … CA_EVACUATIONS_CalOESHosted_view
200  ACAO=*                        services5.arcgis.com … California_Combined_Statewide_Evacuation_Public_View
200  ACAO=*                        services.arcgis.com … County_Evacuation_Inventory_Public
200  ACAO=*                        services7.arcgis.com … Open_Shelters_Public
200  ACAO=*                        gis.fema.gov … OpenShelters
200  ACAO=*                        services1.arcgis.com … POSTFIRE_MASTER_DATA_SHARE
200  ACAO=http://localhost:8041    caltrans-gis.dot.ca.gov … District_Tiger_Lines
200  ACAO=*                        https://cwwp2.dot.ca.gov/data/d12/lcs/lcsStatusD12.json
200  ACAO=*                        https://api.weather.gov/alerts/active
200  ACAO=*                        https://earthquake.usgs.gov/earthquakes/feed/v1.0/summary/all_day.geojson
200  ACAO=<none>                   https://incidents.fire.ca.gov/umbraco/api/IncidentApi/GeoJsonList
```

CAL FIRE's incidents API, three reads twenty minutes apart (2026-10-21, shared probe — literal):

```
GET …GeoJsonList?inactive=false
  status=200 bytes=4707
  Cache-Control: no-cache   Content-Type: application/json; charset=utf-8   Expires: -1   Date: Wed, 21 Oct 2026 11:00:41 GMT
  (no Access-Control-Allow-Origin header)
OPTIONS …GeoJsonList?inactive=false
  status=ERR err=RemoteDisconnected('Remote end closed connection without response')
 11:09:23Z inactive=false OPTIONS ERR RemoteDisconnected · GET 200 GET_ACAO [] ; inactive=true same
 11:21:08Z inactive=false OPTIONS ERR RemoteDisconnected · GET 200 GET_ACAO [] ; inactive=true same
```

- **T23 — Keyless is not browser-readable.** CAL FIRE's incident list is live and keyless but sends no CORS
  header and drops `OPTIONS`. The house server is a static server that opens no sockets, so there is no proxy
  to route it through: it is **not bound**, and the rail says so (§3.2).
- **T24 — Read the OID, every layer.** `OBJECTID` on most layers here, **`objectid`** (lower case) on FEMA's
  shelters, `ObjectId` on the deprecated evacuation view the app does not bind. The domain reads
  `objectIdField` / `objectIdFieldName` from each layer at boot and keys selection on it.
- **T25 — A lower-case CORS header is still a CORS header.** FEMA's host (Cloudflare) sends
  `access-control-allow-origin`; a case-sensitive header check reports "no CORS" wrongly. Browsers accept it.

### 4.11 Not bound — the hotspot route (2026-10-21, shared probe — literal)

```
LA Satellite_VIIRS_Thermal_Hotspots_and_Fire_Activity/FeatureServer/0 … datefields ['acq_date', 'acq_time', 'esritimeutc'] | count all 1245248 | CA bbox 2630
max esritimeutc=2026-10-21T15:16:00+00:00     (probe time 11:14:28Z — 4 h in the FUTURE)
item: "Satellite (VIIRS) Thermal Hotspots and Fire Activity" owner esri_livefeeds2 · licence: "This work is licensed under the Esri Master License Agreement."
FIRMS area API (11:14:04Z, 11:17:27Z, 11:26:09Z): 400 'Invalid MAP_KEY.' each time
FIRMS CSV HEAD 200 Last-Modified: Wed, 21 Oct 2026 10:47:24 GMT ETag: "c01176e3e53a62a0a99a3301cba17648" ACAO: NONE
```

- **T26 — Hotspots are gated three ways.** The keyless CORS-open route is licensed under the Esri Master License
  Agreement and its `esritimeutc` runs 7 h ahead of `acq_time`; NASA's area API needs a `MAP_KEY`; NASA's CSV has
  no CORS. A gated feed is labelled, never substituted — so the picture carries no hotspot layer.

### 4.12 The drawer's source — counted (re-probe)

```bash
grep -cE '^- https://[^ ]+/(FeatureServer|MapServer)$' .private/data_sources/data_sources_ca.md
grep -E '^- https://[^ ]+/(FeatureServer|MapServer)$' .private/data_sources/data_sources_ca.md | sed -E 's#^- (https://[^/]+)/.*#\1#' | sort | uniq -c | sort -rn
```
```
2553
   1183 https://services1.arcgis.com
    981 https://services.arcgis.com
    230 https://caltrans-gis.dot.ca.gov
    138 https://gis.water.ca.gov
     19 https://services.gis.ca.gov
      2 https://egis.fire.ca.gov
```

- **T27 — The drawer is a crawl, not a probe.** **2,553** service URLs (not the 2,339 an older count used),
  crawled **2026-07-16**, none re-probed for this recipe. The drawer prints the crawl date, and **pinning is the
  probe**: the app reads the service's `?f=json`, lists its layers, reads the chosen layer's `objectIdField`,
  geometry type and `maxRecordCount`, and only then queries the current view (`outSR=4326`, at most
  `maxRecordCount` features, *"capped at N — not complete"* when `exceededTransferLimit` is true). A service
  that no longer answers says *"not answering (checked 14:05)"*; one with no queryable layer says *"not mappable
  here"*.

### 4.13 Trap index

| # | Trap | Where it bites | Guard |
|---|---|---|---|
| T1 | WFIGS "current" includes prescribed burns and contained fires | rail | filter `WF`; counted RX chip |
| T2 | size 31/72, containment 10/72 populated | rail, blocks 7–8 | "not reported", never 0 |
| T3 | native sr 4269 | incidents, FIRIS | `outSR=4326` |
| T4 | two sizes for one incident | block 7 | print both, labelled |
| T5 | WFIGS joins by IRWIN ID (8 perimeters); FIRIS by name (4/13) | E1 | print the match method |
| T6 | FIRIS keeps every version | E1, replay | newest per (name, source); versions drive replay |
| T7 | `lastEditDate` (and, on WFIGS, `dataLastEditDate`) ticks without data | freshness | record time; body hash for change |
| T8 | same zones, two id forms; Orange only in the aggregation | E2 | join on `url` tail = `ZONE_ID`; aggregation primary |
| T9 | 2023 orders still current | E2 | > 30 d = unverified class, E2 stale |
| T10 | `EDIT_DATE` vs `EditDate`; null source date; no issuer field | E2, block 34 | show `EDIT_DATE`; "source date not published"; issuer = county via platform |
| T11 | ~10 s rebuild can read empty | E2 | re-read a drop to 0 after 15 s |
| T12 | 7 county gaps | E2 | NO FEED HERE + county link |
| T13 | July's evacuation view frozen 2025-01-08 | — | not bound |
| T14 | open-shelter list empty (real), no capacity; old layers frozen | E3 | empty ≠ gap; label by source; never merge |
| T15 | DINS master: 4326 distance query → 400 SRID; 0 for 2026 | E6 | envelope + haversine; `{error}` = failed; NO FEED HERE |
| T16 | LCS is planned work; D7 is 14 MB | E4 | in-place rule; districts in the ring only |
| T17 | LCS preflight 405 | E4 | plain GET, no headers |
| T18 | 26 % of cameras serve a card at HTTP 200 | E5 | pixel classifier, threshold 0.6 |
| T19 | inventory echoes Origin; images `*`; `inService` is a string | E5 | `crossOrigin="anonymous"`; compare `'True'` |
| T20 | alert geometry null ~99 %; local offsets | E7 | `?point=` query; normalise times; `senderName` only |
| T21 | cancels vanish from `/active` | E7 | "no longer in effect", never "cancelled" |
| T22 | USGS rolling window; box catches NV/Baja | quakes | never alarm on a fall; print `place` |
| T23 | CAL FIRE API: no CORS | rail | not bound; stated |
| T24 | OID name varies by layer | every query | read it from metadata |
| T25 | lower-case CORS header | FEMA | browsers accept it |
| T26 | hotspots gated (licence / key / CORS) | — | not bound; not substituted |
| T27 | drawer = July crawl, not probed | drawer | probe on pin; print crawl date; never silent caps |

## 5. Build steps

**Path: the house vanilla pattern** (`strata/docs/guide/building-apps.md` §1) — MapLibre from a CDN, no bundler,
no npm dependencies, no keys, run with `node server.mjs`. How to write the three harnesses is the
`strata-app-build` skill. Build into this recipe's own `app/` folder, replacing whatever is there.

### 5.0 The wizard — the only choices a builder asks

| # | Question | Options → **default** | Sets |
|---|---|---|---|
| 1 | Picture radius | 8 · **15** · 30 km (straight-line) | `RADIUS_KM`, the ring, every element query |
| 2 | Operational period | **12 h from 07:00** · 24 h from 07:00 · other start time | `PERIOD = { lengthHours, anchor, timeZone: "America/Los_Angeles" }` |
| 3 | Theme on open | **dark** · light | `theme.mode`, the authored basemap of the pair |
| 4 | Optional write-back to your own ArcGIS incident-log layer | **off** · on (§5.9) | `WRITEBACK` |

Echo before building: *"California · WFIGS anchor · 15 km straight-line · 12 h periods from 07:00 PT · dark ·
write-back off"* → confirm.

### 5.1 Files

```
app/
  index.html               shell (§2.2), house tokens per mode (§2.6), one inline module
  cop.mjs                  the domain — DOM-free; every network call through an injectable net.fetch
  layers.mjs               the map spec (ESRI Web Map JSON), drawingInfo (§2.5b), Esri→GeoJSON, descriptors
  server.mjs               zero-dependency static server; opens no sockets of its own
  scripts/build-drawer.mjs reads .private/data_sources/data_sources_ca.md → drawer-library-ca.json
  drawer-library-ca.json   GENERATED — never hand-edited
  map-controls/            VENDORED @strata/map-controls dist/ — never hand-edited
  test-cop.mjs             LIVE suite
  test-render.mjs          OFFLINE suite
  drive.mjs                BROWSER suite (headless Chrome over CDP)
  README.md                the record (building-apps.md §5)
  shots/                   screenshots from drive.mjs
```

### 5.2 `cop.mjs` — the domain

DOM-free; imported unchanged by `index.html` and both suites. It owns every number on the screen.

1. **Sources.** One descriptor per §3 row: `{ id, url, poll, timeField, staleRule, oidField: null }`. At boot each
   ArcGIS source reads its `?f=json` and fills `oidField` from `objectIdField` (T24); the `editingInfo`
   `dataLastEditDate` is kept as a time of record where §3 says so — **never for the two WFIGS layers**, whose
   `dataLastEditDate` ticks without data change (T7, re-probe); their time of record is the newest record time.
2. **`fetchJson(net, url)`** — `GET` with **no custom headers** (T17); a `200` whose body is `{ error }` is a
   **failure** (T15), never zero rows; a timeout is a failure. On failure the source keeps its **last good**
   payload and records `{ failedAt, error }`; the UI degrades only the freshness indicator.
3. **Incidents.** `POOState='US-CA'`; normalise each row to `{ key: IrwinID, kind: 'wildfire'|'prescribed'|
   'contained'|'earthquake', name, county, size|null, contained|null, updated, lon, lat }` (`contained` kind =
   `PercentContained === 100`). Earthquake anchors from USGS where `mag >= 4.0` inside the California box (T22),
   `key: id`. Sorts: last updated (default) · size (nulls last, labelled) · name. **No threat score.**
4. **Ring.** `circle(lon, lat, km, 64)` polygon; `haversineKm()` (R = 6371.0088 km). Both tested against fixed
   pairs.
5. **Element assemblers**, one per E1–E7, each returning `{ id, state, count, items, timeOfRecord, timeOfFetch,
   cadence, reason, citation, layerId }`:
   - **E1** WFIGS perimeter where `poly_IRWINID = <IrwinID>` (exact, T5) → else FIRIS `displayStatus='Active'`
     rows whose `incident_name` equals the incident name case-insensitively **and** intersect the ring; newest
     `poly_DateCurrent` per (`incident_name`, `source`) (T6) → else NO FEED HERE. Stale if `poly_DateCurrent` <
     the current period's start.
   - **E2** aggregation zones by distance query; enrich from the status view by `url` tail = `ZONE_ID` (T8);
     class = `STATUS`, or `unverified` when the zone's date is > 30 d old (T9); date = `EDIT_DATE` → status view
     `last_updated` → *"source date not published"* (T10); issuer per T10. A drop to 0 triggers one re-read after
     15 s (T11). County gap from the inventory (T12) → NO FEED HERE.
   - **E3** both shelter lists by distance query, kept as two lists (T14); CHHS stale after 26 h.
   - **E4** `DISTRICT` distance query → fetch those `lcsStatusD{NN}.json` → in place now (T16) → begin point within
     the radius by haversine. Always attach the emergency-closures gap line.
   - **E5** CCTV `inService='True'` by distance query → for each `currentImageURL` the browser classifies the
     image (the domain receives `{ whiteFraction, httpStatus, lastModified }` from an injected `net.image`);
     classes `live` · `unavailable` (white fraction > 0.6, T18) · `error` · `unchecked`.
   - **E6** DINS **envelope** query of the ring's bounds with `INCIDENTSTARTDATE >= DATE '<Jan 1 of this year>'`,
     then haversine (T15); 0 → NO FEED HERE with *"newest event <max INCIDENTSTARTDATE>"*; > 0 → counts by
     `DAMAGE` for block 30.
   - **E7** NWS `?point=lat,lon`; normalise every time to UTC (T20); keep the last-seen list to say *"no longer in
     effect"* (T21).
6. **States and the number.** `stateOf(element, validations, period, now)` per §2.1; `briefable(elements) →
   { validated, of: 7 }`. A validation is superseded when the element's `timeOfRecord` or `count` differs from
   `dataAtValidation`.
7. **Periods.** `periodOf(t, { lengthHours, anchor, timeZone })` → `{ index, start, end, label }` computed in
   `America/Los_Angeles` with `Intl.DateTimeFormat` (DST-safe; tested on the 2026-11-01 fall-back day).
8. **Local store** — one interface, backed by `localStorage` in the browser and a `Map` in the suites; every read
   and write in `try/catch` (private windows throw). Keys `cop:v1:feed:<key>`, `cop:v1:val:<key>`,
   `cop:v1:snap:<key>`. Snapshot = `{ at, period, elements:[{id,state,count,timeOfRecord,timeOfFetch}] }`, taken
   automatically when any element's `state`/`count`/`timeOfRecord` changes and on *Take snapshot*; deduplicated;
   capped at 200 per incident with the dropped count recorded (§2.10). **There is no seed function.** A first run
   has empty stores.
9. **Exports.** `sitrepModel(incident, elements, feed, validations, period)` → the §2.10 structure;
   `feedJson(...)` → the §2.10 JSON. Both carry the notice text verbatim. The UI renders the SITREP model to the
   print sheet.

### 5.3 `scripts/build-drawer.mjs` — the catalog drawer

Reads `.private/data_sources/data_sources_ca.md` (the only private file this build uses). Takes every line
matching `^- https://…/(FeatureServer|MapServer)$` (2,553 on 2026-10-21, §4.12); the **agency** comes from the
file's *ArcGIS servers (roots)* table by host; the **name** is the path segment before `/FeatureServer` or
`/MapServer`; the **folder** is the segment before that when present. Writes
`drawer-library-ca.json = { source: "data_sources_ca.md", crawled: "2026-07-16", generatedAt, count, byHost,
services: [{ url, kind, host, agency, folder, name }] }`. The build fails if `count` differs from the `grep -c`
of §4.12 on the same file — a parse that silently drops rows is the defect this guards.

### 5.4 `layers.mjs` — the map spec

`layers.json`-shaped (genuine ESRI Web Map JSON, EPSG:4326), held in `layers.mjs` and compiled to MapLibre
there. `baseMap` is the catalog's `vt-gray-dark`, resolved through the vendored `basemaps.js` — never a style
URL written by hand. Operational layers (top first): `drawer-pins` · `ring` · `cameras` · `closures` ·
`shelters` · `evac` · `perimeter-selected` · `perimeter-versions` · `perimeters` · `quakes` · `incidents`.
Example renderers (the rest follow §2.5b):

```jsonc
{ "id": "evac", "title": "Evacuation zones in the ring", "layerType": "GeoJSON",
  "layerDefinition": { "drawingInfo": { "renderer": {
    "type": "uniqueValue", "field1": "cop_class",
    "uniqueValueInfos": [
      { "value": "Evacuation Order",   "label": "Evacuation Order",   "symbol": { "type": "esriSFS", "style": "esriSFSSolid", "color": [215,48,31,64],   "outline": { "type": "esriSLS", "style": "esriSLSSolid", "color": [215,48,31,255],  "width": 1.5 } } },
      { "value": "Evacuation Warning", "label": "Evacuation Warning", "symbol": { "type": "esriSFS", "style": "esriSFSSolid", "color": [252,141,89,64],  "outline": { "type": "esriSLS", "style": "esriSLSSolid", "color": [252,141,89,255], "width": 1.5 } } },
      { "value": "Advisory",           "label": "Advisory",           "symbol": { "type": "esriSFS", "style": "esriSFSSolid", "color": [253,204,138,64], "outline": { "type": "esriSLS", "style": "esriSLSSolid", "color": [253,204,138,255],"width": 1.5 } } },
      { "value": "unverified",         "label": "Unverified — older than 30 days", "symbol": { "type": "esriSFS", "style": "esriSFSSolid", "color": [201,179,255,40], "outline": { "type": "esriSLS", "style": "esriSLSDash", "color": [201,179,255,255], "width": 1.5 } } }
    ],
    "defaultSymbol": { "type": "esriSFS", "style": "esriSFSSolid", "color": [150,150,150,40], "outline": { "type": "esriSLS", "style": "esriSLSSolid", "color": [150,150,150,255], "width": 1 } },
    "defaultLabel": "Other status" } } },
  "popupInfo": { "title": "{STATUS} — {ZONE_ID}", "fieldInfos": [
    { "fieldName": "COUNTY", "label": "County", "visible": true },
    { "fieldName": "NOTES", "label": "Reason", "visible": true },
    { "fieldName": "cop_date", "label": "Source date", "visible": true },
    { "fieldName": "cop_issuer", "label": "Issuer (no issuer field is published)", "visible": true } ] } }
```

```jsonc
{ "id": "incidents", "title": "California incidents (WFIGS; USGS M4.0+)", "layerType": "GeoJSON",
  "layerDefinition": { "drawingInfo": { "renderer": {
    "type": "uniqueValue", "field1": "cop_kind",
    "uniqueValueInfos": [
      { "value": "wildfire",   "label": "Wildfire",               "symbol": { "type": "esriSMS", "style": "esriSMSCircle", "color": [227,74,51,255],  "size": 9, "outline": { "color": [255,255,255,255], "width": 1 } } },
      { "value": "contained",  "label": "Wildfire, 100 % contained", "symbol": { "type": "esriSMS", "style": "esriSMSCircle", "color": [154,168,186,255], "size": 8, "outline": { "color": [255,255,255,255], "width": 1 } } },
      { "value": "prescribed", "label": "Prescribed burn",        "symbol": { "type": "esriSMS", "style": "esriSMSCircle", "color": [176,122,161,255], "size": 7, "outline": { "color": [255,255,255,255], "width": 1 } } },
      { "value": "earthquake", "label": "Earthquake M4.0+ (24 h)", "symbol": { "type": "esriSMS", "style": "esriSMSCircle", "color": [77,171,247,255],  "size": 9, "outline": { "color": [255,255,255,255], "width": 1 } } } ] } } },
  "popupInfo": { "title": "{IncidentName}", "fieldInfos": [
    { "fieldName": "POOCounty", "label": "County", "visible": true },
    { "fieldName": "IncidentSize", "label": "Size (acres, ICS 209)", "visible": true },
    { "fieldName": "PercentContained", "label": "% contained", "visible": true },
    { "fieldName": "ModifiedOnDateTime_dt", "label": "Updated", "visible": true, "format": { "dateFormat": "shortDateShortTime24" } } ] } }
```

`cop_*` fields are materialised by `cop.mjs` (never Arcade), so the map, the ledger, the popups and both exports
read the same value. Polygon fills stay at low alpha (40–64 of 255). Markers are `esriSMSCircle` / `Square` /
`Diamond` only.

### 5.5 `index.html` — the shell and the loop, in order

1. **Shell** per §2.2: header, notice bar (persistent; the status line never carries a caveat), rail panel,
   map section, dossier panel, period bar. Panels resizable by pointer **and** keyboard with the floors in §2.3,
   `map.resize()` after every change. A global error handler; a favicon; `file://` refused with a one-line
   message.
2. **Map + controls.** `mountMapControls(null, { container: <map section>, catalog, theme: { mode },
   themeBasemaps: { light: "vt-gray", dark: "vt-gray-dark" }, recommendedExtras: ["usgs-topo",
   "usgs-imagery-topo", "opentopomap"], scale: { units: "both" }, layers: descriptors, topLayers: ["sel-halo",
   "ring-line", "ring-label"], onRestyle, onFit, onToggleLegend, legendOpen, closePopup, onError })`, then
   `new maplibregl.Map({ style: controls.initialStyle(), transformRequest: basemapTransformRequest(catalog) })`
   and `controls.setMap(map)`. `onRestyle` re-adds the app's sources **only when one is missing** (guard on a
   missing source; an unconditional `applyLayerState()` there loops through `styledata`), then calls
   `controls.applyLayerState()`. Identify clicks return early while `controls.isBusy()`.
3. **Boot.** Read the deep link (`incident`, `r`, `period`). Load sources in parallel: incidents, all
   perimeters, quakes, the county inventory, the drawer file. Render the rail (count with denominator).
   Auto-select per §2.1 unless the link names an incident.
4. **Select (the loop).** Highlight the rail row; set the spotlight paint (selected 100 %, others 35 %); draw the
   ring; `fitBounds` to the ring; run the seven assemblers in parallel, rendering each row as it lands (a row is
   never blank: *"checking…"* until it answers); compute BRIEFABLE; take a snapshot if anything changed; write the
   deep link. Selecting the same row again **releases** everything.
5. **Poll** each source at its §3 cadence (`setTimeout` chains, not `setInterval`, so a slow fetch cannot stack);
   re-age every time label every 30 s; the header strip summarises current · stale · failed.
6. **Validate** opens the app modal (z-index ≥ 50): the element's current evidence, the five tests as five
   explicit checkboxes, *By*, optional note → stored locally → BRIEFABLE recomputed. *Remove validation* is
   available in the same period.
7. **Verified feed** composer and list per §2.10; *Retract* keeps the entry struck through.
8. **Period bar.** `←`/`→` and clicks step periods. A past period shows that period's newest snapshot in the
   dossier (or the designed *no snapshot* line), filters the feed to the period, and draws the FIRIS perimeter
   version newest ≤ the period's end on `perimeter-versions` labelled with its `poly_DateCurrent`; a banner reads
   *"Replaying P-1 — dossier from this browser's snapshot at 05:42 PDT · perimeter = FIRIS version mapped
   2026-10-17 02:22Z · other layers are live"*. `Esc` or *Back to now* returns to P0.
9. **Exports.** *SITREP draft* renders §2.10 into a print sheet (the map image from
   `map.getCanvas().toDataURL()` with `preserveDrawingBuffer: true`), then `window.print()`. *Feed JSON*
   downloads a Blob.
10. **Catalog drawer.** Search + host chips over `drawer-library-ca.json`, *"2,553 services · crawled
    2026-07-16 · probed when pinned"*; pin per T27; each pin becomes a new layer descriptor placed at the top
    (`controls.llMoveTo(null, id, 0)`, then `applyLayerState()` and `refreshLayers()`).
11. **Legend.** The role key, bottom-left above the scale bar, painted with a one-colour `linear-gradient` fill;
    click hides a class, shift-click isolates, `Esc` clears, each row `n of N`.
12. **Esc chain** exactly as §2.5. **Keyboard** exactly as §2.7.

### 5.6 `server.mjs`

Static files only; imports only `fs`, `http`, `path`, `url`; steps to the next free port (bounded, and says so);
path-traversal guard tested with encoded payloads; correct `Content-Type` for `.mjs` / `.json` / `.png`.
**No proxy** — which is why the CAL FIRE API is not bound (T23).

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
A. Vendor the map controls (§5.7) and generate drawer-library-ca.json (§5.3); confirm 2,553.
B. Write cop.mjs (§5.2) and test-cop.mjs against the live services, inverting every trap T1–T27 on purpose.
C. Write layers.mjs (§5.4) and index.html (§5.5) — the shell, the controls, the rail, the ring, E1–E7, BRIEFABLE.
D. Add validation, the verified feed, the period bar and snapshots — all LOCAL — NOT SHARED, no seed path.
E. Add the SITREP draft print sheet and the feed JSON export (§2.10), the drawer, the legend, the Esc chain.
F. Write test-render.mjs (node --check first) and drive.mjs (§6); screenshot; write README.md.
G. Walk the gate in §6.4. Harvest §7 into strata/docs/troubleshooting.md and regenerate the help site.
```

**The builder must refuse to:** seed any feed entry, validation or snapshot; bind any layer in §3.2; show a
size or containment of 0 where the field is null; draw an evacuation order older than 30 days as current; call
a drop to 0 zones "lifted"; count a camera card as a camera; claim drive-time; put the not-of-record line
anywhere it can be overwritten; hand-edit `map-controls/`; mount a style URL on the map; add a public view.

### 5.9 Optional write-back — your own ArcGIS incident-log layer (off by default)

Coexistence only. **The signature loop never calls it, the app is complete without it, and with it off nothing
leaves the browser.**

- **Configuration** (`WRITEBACK`, entered in a settings dialog, never in the URL): the customer's layer URL and a
  **field map** from the entry's `at` · `by` · `text` · `verifiedAgainst` · `incident` (IRWIN ID) to *their*
  field names. Nothing is assumed: the dialog reads the layer's `?f=json` and refuses unless `capabilities`
  contains `Create`, the server answers as an ArcGIS Server (`currentVersion` present — a read-only Strata Serve
  host is refused, as `@strata/auth-arcgis`'s `assertEsriBackend` does on the React path), every mapped field
  exists with a compatible type, and `objectIdField` is read from the metadata (T24).
- **Token.** A short-lived, referer-bound token the customer's administrator issues, pasted into the dialog,
  **held in memory only** — never stored, never logged, never in an export or a screenshot. No password field
  exists.
- **Post.** On the operator's explicit *Also post to my ArcGIS layer* on one entry: `POST <layer>/addFeatures`
  with the mapped attributes and no geometry unless the layer requires it (then the incident point). On
  `addResults[0].success` the entry shows *"local copy — also posted to <layer title> at 14:25 (objectId
  N)"*; on failure it stays local and says why.
- **Tests.** The live suite runs the dialog's checks against a public read-only layer and asserts **refusal**;
  the offline suite asserts no network call is made while `WRITEBACK` is off.

## 6. Verify the app — in its own terms

### 6.1 `test-cop.mjs` — live (target ≥ 150 assertions)

- **Service contracts** for every §3 layer: identity, the OID read from metadata, `outSR=4326` geometry in
  California, the empty-state shape (`US-ZZ`, an open-ocean point).
- **Each trap asserted present, on purpose** (T1–T27): `RX` rows exist (20 on 2026-10-21); null size/containment exist; the
  IRWIN join is exact for every WFIGS perimeter; FIRIS holds > 1 version for at least one incident; the two
  evacuation id forms differ and the `url` tail joins them; at least one order is > 30 days old (the day it is
  not, the suite goes red and the copy is re-read); the DINS distance query returns the SRID error **and** the
  envelope query works; 0 DINS rows for the current year; LCS rows with a future start exist; one card image
  (found at build time in district 7, where the statewide classification found 207) classifies `unavailable`
  and one real image `live`; NWS active alerts in California have null geometry;
  the CAL FIRE API sends no `Access-Control-Allow-Origin`.
- **Arithmetic:** haversine against fixed pairs; the ring polygon's vertices all at the radius ± 0.1 %; the
  server's distance count vs the client haversine count on the same layer and point agree within one feature;
  the operational-period function across the DST change.

### 6.2 `test-render.mjs` — offline (target ≥ 200 assertions)

`node --check` the shipped module first (and a negative test: a duplicate `const` must fail and name the line).
Boot the real `index.html` body against the DOM + MapLibre stub (faithful `setStyle` / `styledata` / `idle`)
over synthetic payloads, and drive: select → seven rows → BRIEFABLE 0 of 7; validate E1 → 1 of 7; change E1's
time of record → *superseded*, 0 of 7; each element's four states with its exact §2.10 copy; county gap, unverified
order, null source date, drop-to-0 re-read; empty rail; failed refresh keeps last-good and degrades only the
strip; release on second click; chips and their counts; period step with and without a snapshot; snapshot cap
message at 201; feed post / retract / export JSON shape; SITREP model blocks 7 · 8 · 11 · 28 · 30 · 34 filled and
36 · 39 · 41 blank; the notice text in every export; **no seed path** (fresh store → empty feed); write-back off →
no network call; legend filter / isolate / Esc; Esc order; keyboard; panel resize by keyboard.

### 6.3 `drive.mjs` — real headless Chrome over CDP (target ≥ 150 assertions)

Drive the signature loop on live data; screenshot the first screen (the auto-selected incident with its ring and
dossier — **the app opens on its signature**), both themes, the open basemap gallery, a replayed period, the
SITREP print sheet, the drawer with one pin, and the phone layout. Plus:
- **Map controls conformance** — `runMapControlsConformance({ tools: {}, expect: { scale: { units: "both" },
  minLayers: 1 } })`; its passed/failed counts join the total.
- **Basemap** — the gallery lists all 33 catalog entries (Recommended + More); no request to a host matching
  `BASEMAP_DENY`; `styleDelegateUrls(map.getStyle())` all match `BASEMAP_HOSTS`; theme swap moves
  `vt-gray-dark` ↔ `vt-gray`; an explicit pick then survives a theme swap. Screenshot the same view on
  `osm-dark` and `vt-gray-dark` and keep the pair the screenshot supports.
- **Liveness** — block the WFIGS host mid-session (`Fetch.enable` + `Fetch.failRequest`): the rail stays, the strip
  says *refresh failed … showing …*; unblock → recovers.
- **Empty state** — fulfil the WFIGS query with `features: []`: the rail shows the quiet-season line and the map
  stays drawn.
- **Software compositor** — one run with `--disable-gpu`: nothing over the map paints a blank box.
- **Geometry** — the drawer clears the cluster; resizing the rail or dossier changes the map canvas box; nothing
  overlaps the scale bar or the attribution.

### 6.4 The gate — the emergency checks, every one

- [ ] **Freshness on screen** for every source — time of record, time of fetch, cadence — and a forced refresh
      failure keeps last-good data (§6.3).
- [ ] **The empty state renders** against an empty incident response (§6.3) and every element's empty / no-feed
      copy renders (§6.2).
- [ ] **Every local state says "LOCAL — NOT SHARED"** — feed, validations, snapshots, period bar, both exports —
      and both exports open.
- [ ] **Nothing seeded** — a fresh browser has an empty feed, no validations, no snapshots; there is no seed code
      path to label.
- [ ] **No screen claims authority** — the notice bar on screen, *"DRAFT — NOT THE ICS 209 OF RECORD"* on every
      SITREP page, the notice in the JSON.
- [ ] **Distance is labelled straight-line** on the ring, in the dossier and in both exports; no drive-time word
      anywhere.
- [ ] **Never silently truncated** — rail, drawer, pins and snapshot cap all print *n of N* or *capped*.
- [ ] **The standard map controls** — cluster in order, gallery with the full catalog, `check-drift` **OK**,
      conformance green, a screenshot of the open basemap gallery in the handback.
- [ ] **No deny-listed basemap request**; basemap from the catalog; theme swap works.
- [ ] **English only**; no `lang-switch`; LTR.
- [ ] **The build used no private file except `.private/data_sources/data_sources_ca.md`.**
- [ ] **The first screen answers the question** — an incident, its ring, seven element states and BRIEFABLE n of
      7, by screenshot.
- [ ] Three suites green; the README states **N assertions (a live + b offline + c browser)**, the date, the run
      command, the honest limits and anything unverified.

**Honest limits to print in the README.** The picture is as good as the public feeds: WFIGS carries size on
under half and containment on one in seven California wildfires; California publishes no damage inspections
for 2026; emergency road closures have no keyless feed; CAL FIRE's own incident list is not browser-readable;
hotspots are gated. Snapshots exist only for the times this browser was open. Validations and the feed are one
operator's, in one browser, until exported.

## 7. Harvest into `strata/docs/troubleshooting.md`

Add each as *symptom → cause → guard*, marked, after the build confirms it (then regenerate the help site with
`python3 strata/docs/help/build_site.py`).

**Data traps** `[data]`
1. **An ArcGIS distance query fails on a layer stored in a state plane / Albers projection** *(build: only
   when `outSR` is absent)* — `distance` +
   `inSR=4326` returns HTTP 200 with `{"error":{"code":400 … "24204: The spatial reference identifier (SRID) is
   not valid"}}` (CAL FIRE DINS master, native 102962). Guard: query the envelope in 4326 and filter by
   haversine; treat an `{error}` body as a failure (§5 *Services and hosts*).
2. **The same zones under two id forms in two "statewide" layers** (`PVL-E042` vs `US-CA-XTU-PVL-E042`); the
   join key is the last segment of one layer's `url`, and one layer carries rows the other lacks (§1
   *Identity*).
3. **Orders that never expire** — evacuation orders last updated three years ago, still published as current
   in every statewide view. Guard: age every status; past a stated threshold it is "unverified — check the
   issuer", never current (§3 *Field semantics*).
4. **An aggregation's rebuild window reads empty** — a sudden drop to 0 is re-read before it means "none".
5. **"Image loads" is not "camera works"** — 26 % of in-service highway cameras answer 200 `image/jpeg`, fresh
   `Last-Modified`, current burned-in timestamp — of a "Temporarily Unavailable" card. Only pixels catch it;
   the same class as the keyless-placeholder entry in §5 (§5 *Services and hosts*).
6. **Planned lane closures are not incident closures**, and one district file is 14 MB — fetch only the
   districts the area touches.
7. **"Current" fire incidents include prescribed burns and fully contained fires**; size and containment are
   unpopulated on most rows — "not reported" is not 0.
8. **One incident, two sizes** (ICS 209 size vs perimeter GIS acres) — print both, labelled.
9. **A perimeter layer that keeps every mapped version** — dedupe to the newest per incident, and use the
   versions for honest replay.
10. **Alert geometry is null on ~99 % of NWS alerts** — ask `?point=` instead of drawing polygons; cancels vanish
    from `/active`.

**App and library gaps** `[core: open]`
11. **No connection action adds a layer** — pinning a catalog row into a map cannot be authored in
    `connections`; it lives inside the drawer widget. Candidate action: `addLayer`.
12. **Freshness capture is per app.** Every live app re-implements time of record / time of fetch / cadence /
    last-good. Candidate: a freshness block on `@strata/data-source` sources, read by a registry
    `freshness-strip`.
13. **Four widget candidates** shipped app-local with fallbacks — `picture-elements`, `incident-feed`,
    `period-bar`, `freshness-strip` (§2.9). Promote under `COMPONENT-MANIFEST.md` §10.2 when a second recipe
    needs one; the silhouette is a template candidate, **"incident-anchor"** (outages, spills, security
    incidents).
14. **A static house server cannot reach a keyless no-CORS feed** — the pattern needs a documented, opt-in,
    allow-listed proxy mode or such feeds stay out (CAL FIRE incidents, NASA FIRMS CSV).

## 8. Sources

**Standards and doctrine** (read for §1)
- FEMA, *National Incident Management System*, Third Edition, October 2017 —
  `fema.gov/sites/default/files/2020-07/fema_nims_doctrine-2017.pdf` (situational awareness and validation §IV
  p.56; EEI glossary p.64; operational period p.68; Situation Report p.70; EOC Tab 2 p.120).
- FEMA, *ICS 209 Incident Status Summary* (v3), ICS Forms — `training.fema.gov` (blocks 7, 8, 11, 28, 30, 34,
  36, 39, 41).
- FEMA, *Community Lifelines Toolkit* v2.1, July 2023.

**Data** (all probed 2026-10-21; URLs in §3)
- NIFC — WFIGS Incident Locations Current; WFIGS Interagency Perimeters Current.
- CAL FIRE — CA Perimeters NIFC FIRIS public view; DINS master (`POSTFIRE_MASTER_DATA_SHARE`); California
  Evacuation Status Zones (services5).
- Cal OES — California Evacuation Aggregation Layer (`CA_EVACUATIONS_CalOESHosted_view`); County Evacuation
  Inventory.
- CHHS — California Open Shelters (`Open_Shelters_Public`). FEMA — ESF-6 Open Shelters (`NSS/OpenShelters`).
- Caltrans — Lane Closure System (`cwwp2.dot.ca.gov`); CCTV; District boundaries (`CHboundary/District_Tiger_Lines`).
- National Weather Service — `api.weather.gov` alerts. USGS — Earthquake Hazards summary feeds and FDSN event
  service.
- The California inventory — `.private/data_sources/data_sources_ca.md` (crawled 2026-07-16; the drawer's
  source); national feeds — `.private/data_sources/data_sources_national.md`.

**Library** — `recipes/README.md` (recipe anatomy) · `recipes/COMPONENT-MANIFEST.md` (§3b `mapControls`, §6c
theme-following basemap, §10 freestyle charter) · `strata/docs/guide/app-design.md` ·
`strata/docs/guide/building-apps.md` · `strata/docs/guide/map-controls.md` · `strata/docs/troubleshooting.md` ·
`strata/docs/how-to/find-and-verify-data.md` · `strata/packages/map-controls/README.md` · the
`strata-app-build` skill.

*Esri, ArcGIS and CARTO are used nominatively to identify their services; this app is not affiliated with or
endorsed by them. It coexists with the EOC's own systems of record and replaces none of them.*
