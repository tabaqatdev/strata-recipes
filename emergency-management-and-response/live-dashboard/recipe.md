# Recipe — The Watch Wall (Live Operations Dashboard, reinvented)

A reproducible path to an **unattended watch wall** for California on strata-app-builder. It is one
full-bleed map that **rotates five panes on its own through a shift** — overview · by area · weather and
hydrology · resources · power. **Every number on it shows its age against two clocks**: the feed's (did the
last poll succeed, against that feed's cadence) and the record's (when was this number last reported,
against the obligation to report it). **A high-severity change breaks the rotation** and snaps the wall to an
escalation pane that exists only while something has fired. The one question it answers is the §1
sentence: *unattended through a shift, across the whole jurisdiction, what has changed — and does anything
need a person now?*

> **Scope (honest).** A situational-awareness wall **beside** command, built only from feeds that agencies
> already publish. It is not CAD, not WebEOC, not the SIT-209 application, not a warning originator and not a
> resource-ordering system, and the notice bar and every export say so. "Live" means **polling at a printed
> cadence per feed** — never push, never "real-time". A failed refresh **keeps the last good data**; only
> that feed's dot degrades. There is **no write path**: the operator's only acts — Hold and Acknowledge an
> escalation — are session state on this screen, labelled **"local — not shared"**. The shift brief is a
> **PDF**. Nothing is seeded; a quiet shift is a designed pane. Gated feeds (PSPS, CAISO, CHP CAD) are grey
> with their citation, never substituted.

**Status: Researched** — §§1–5 complete; every endpoint probed 2026-10-21 and §4 carries the literal
responses. Build it with `/recipe` pointed at this file; it targets the **house vanilla pattern**
(`strata/docs/guide/building-apps.md` §1). ESRI Web Map JSON is the map contract; everything EPSG:4326;
keyless basemaps from the `@strata/map-controls` catalog.

---

## 1. Study — what a watch wall is for, and who already sells one (research 2026-10-21)

**The one business question.**

> *Unattended through a shift, across the whole jurisdiction, what has changed — and does anything need
> a person now?*

**The decision it drives.** **When to break in and escalate**: put an incident in front of the duty
officer and open it in the operating picture. The wall makes that call on the glass, in the room, against
thresholds the watch centre sets. A person then decides what to do about it. The wall never decides to
evacuate, dispatch, warn or request resources, and it notifies nobody outside the room: no page, no SMS,
no e-mail. Every other screen in the building, and every phone, belongs to someone else's system.

**The standard that governs it — and what the standard says about time.** The published standard is
*ICS 209 situation reporting*. I read the form, the two documents that set its clock in California, and
the national product built from it (PDF text extracted and quoted, 2026-10-21):

- **The ICS 209 Incident Status Summary (FEMA NIMS ICS Forms, v3)**, from training.fema.gov's ICS Forms
  page:
  - It "contains basic information elements needed to support decisionmaking at all levels above the
    incident", and its named readers include "dispatch centers, emergency operations centers".
  - **It is a snapshot, and it says so.** It "is designed to provide a 'snapshot in time'", and "readers
    of the ICS 209 may have access to more up-to-date or real-time information".
  - It is completed "either once daily or for each operational period", by the Situation Unit Leader or
    Planning Section Chief at the incident. Its time period runs from the last 209 submitted.
  - **The blocks the wall reads**, via the public feeds: 3 report version (initial · update · final),
    7 size or area, 8 percent contained, 11 the time period, and the personnel total. The resources block
    (49, by category, kind and type) is not published openly (below).
  - The signed originals "MUST be given to the incident's Documentation Unit". **The 209 has a record
    holder, and it is not this app.**
- **The 2023 NWCG ICS-209 User Guide (nifc.gov)**: the SIT-209 application gives "daily 'snapshots'" and
  "is also a system of record for data on incident activity".
- **The 2026 California Interagency Standards for Resource Mobilization, Chapter 60 (gacc.nifc.gov)**:
  - Significant wildfires "submit an ICS-209 form once daily by 1800 hours PST".
  - Incidents "should be prepared to provide more frequent updates outside of the once daily reporting
    cadence".
  - **The cadence slows on purpose.** A weekly 209, "submitted Thursdays by 1800 hours PST", may be
    negotiated once "Containment is 90% or greater".
  - A final 209 follows 100 % containment or control.
- **The national June 2026 errata (NIFC mobilization guide)**: every large fire submits a 209 "by 0200
  Mountain Time to report the previous day's activity", and the national situation report "will be
  issued seven days a week".
- **"Understanding the IMSR – 2026" (NICC)** — the closest thing to a published staleness rule for 209
  numbers:
  - The IMSR is "derived from the SIT-209 Application". It shows incidents, cumulative acres, crews,
    engines, helicopters, total personnel and change in personnel, by geographic area.
  - **NICC already treats an overdue 209 as a state.** "The table values shown are carried forward from
    the last approved ICS-209." An incident with no update "in over a week" is excluded from the
    statistics. "After six consecutive missed ICS-209 updates, the incident is removed from the IMSR
    completely."
- **The NIMS doctrine, Third Edition (October 2017)** sets the wall's place in the EOC:
  - EOC activation level 3, "Normal Operations/Steady State", includes "Routine watch and warning
    activities". Level 2 activates staff "to monitor a credible threat". **The wall is a steady-state
    watch tool.** It is what runs between activations.
  - **Its escalation is a status report, not a SITREP.** NIMS defines status reports, "such as spot
    reports", as "vital and/or time-sensitive information outside regularly scheduled situation reports",
    "not always issued on a specific schedule". SITREPs carry "confirmed or verified information".
  - Validation tests whether data is "incomplete, inaccurate, embellished, outdated, or misleading".
    **Outdated is a doctrinal test**, so the age of every number is part of the contract.
- **WFIGS "Current Wildland Fire Incident Locations" (NIFC item description)** is how the 209 reaches an
  open feed:
  - "Data are refreshed from IRWIN every 5 minutes", but the 209 fields carry their own clock:
    `ICS209ReportDateTime` is "the date and time of the latest approved ICS-209 report", and
    `ICS209ReportStatus` is its version.
  - The layer holds only fires "not … declared contained, controlled, nor out". Fires over 100 acres
    fall off after 14 days without an update.
  - IRWIN itself is an authenticated integration service. The app binds WFIGS and says it is downstream
    of IRWIN; it never claims an IRWIN integration.
- **California's 24/7 watch is a human function.** Cal OES describes the State Warning Center as
  "California's 24/7 intelligence hub for monitoring imminent, active, and potential threats", which
  supports the Executive Duty Officers and publishes the Cal OES Daily Situation Report "daily at 1000
  hours". The wall supports a watch desk like that one. It is not one.

**What the standard does to this product.** A watch wall polls every few minutes, but its most important
numbers are refreshed **once a day at best, weekly late in a fire**. The national IMSR and California's
own rules make that explicit. **The feed being up does not mean the number is current.** A wall that
colours a dot green because WFIGS answered is green over a 209 that may be three days old. So the wall's
freshness has **two clocks**: the feed's (did the last poll succeed, against its stated cadence) and the
record's (when was this number last reported, against its reporting obligation). The second clock follows
the obligations above: due daily by 1800 PST, weekly once 90 % contained, carried forward when missed,
dropped nationally after six misses. These are NICC's and California's rules, not this app's.

**Not read, and so not cited:**
- FEMA's EOC Skillsets guide (the URL tried returned 404), so no published duty-officer task list is
  cited.
- SEMS Parts II–VI. Part I sets SEMS (Government Code §8607(a)) but gives no situation-status cadence.
- The IRWIN data dictionary. The WFIGS item description is the field source.
- NFPA 1660 and ISO 22320 are category vocabulary. No claim here rests on them.

**The market, read from the products' own pages (all read 2026-10-21; "not stated" means the pages read
do not say).** The test is four things: **(a)** unattended rotation on a timer · **(b)** the age of each
feed visible · **(c)** an interrupt that breaks the rotation on a severity change · **(d)** 209-style
content (incidents by area and status, acres, containment, resources).

*The EOC platforms — where the buyer's wall usually comes from.*
- **Esri — Emergency Management Operations** (doc.arcgis.com solution pages) and **ArcGIS Dashboards**
  (configure-an-element):
  - The Incident Status Dashboard is "used by command staff to monitor response activities and measure
    progress on incident objectives". Version 2.1 added "a 3-minute refresh interval".
  - **Dashboards is the only platform with a documented age mechanism.** Its "Last update" text "displays
    the last time the element's layer was refreshed". That is the feed clock, not the record clock, and
    it appears in the 11.4 docs but not the latest configure-an-element page.
  - (a) not stated (only "focus mode") · (c) not stated · (d) partial: incidents, overview and lifeline
    conditions, with no acres, containment or resources on the pages read.
  - **It is the stack the buyer may already own**, and this app runs on it.
- **Juvare WebEOC (Nexus)** (juvare.com/webeoc; docs.juvare.com board list): boards that "collect,
  analyze, and present information", including Situation Report, Facility Status and resource boards.
  **It is the system of record most EOC buyers already own.** (a), (b), (c) not stated.
- **Intterra** (intterra.io): "the common operating platform", "create, view, and share incidents" for
  fire agencies. (a), (b), (c) not stated; acres, containment and resources not stated. A Ventura County
  case study quoted in search snippets as "a live dashboard showing current incident status" now loads a
  generic page, so it is not cited.
- **Veoci** (veoci.com situational awareness pages): "Tailored dashboards let you push relevant
  information to specific roles"; "real time". (a)–(d) not stated beyond generic dashboards.

*The wall tools — the in-house alternative.*
- **Grafana** (grafana.com docs: playlists, kiosk, Geomap, standard options):
  - **The only product read that rotates a wall unattended.** "A playlist is a list of dashboards that
    are displayed in a sequence", each shown for an interval you set. Kiosk mode hides the menus.
  - Geomap has "nine data layer types and five basemap layer types".
  - (b) not built in: "No value" handles empty or null values, not stale ones. (c) not stated: a
    playlist stops only when someone presses Esc. (d) none; it is built by hand.
- **Microsoft Power BI — automatic page refresh** (learn.microsoft.com, updated 2026-10-01):
  - It queries "at a predefined cadence", or by "change detection".
  - The minimum interval on shared and Pro workspaces is 30 minutes.
  - The last refresh time is in the author's "Show details" pane, not on the viewer's page.
  - No page rotation or TV mode is documented.

*Detection and alerting — the private watch centre's layer.*
- **Everbridge Visual Command Center** (everbridge.com): it "integrate[s] asset and risk data into a
  common operating picture". Its "channels can be broadcast on your command center video wall", with
  "Intelligent Alerting™" over "over 100 different sources". (c) yes, as asset-correlated alerting; (a),
  (b) not stated; corporate risk content, not 209.
- **Dataminr First Alert** ("real-time critical event discovery … for the public sector") and **Pulse**
  (corporate security), and **Samdesk** ("real-time crisis alerts", "monitor threats near facilities"):
  (c) yes, as event discovery. (a), (b), (d) not stated.
- **Watch Duty** (watchduty.org; solutions overview):
  - Information is verified and published by "real active and retired emergency dispatchers, first
    responders, and reporters".
  - **It now sells into this room**: "designed for operational use across control rooms, emergency
    operations centers", to "display Watch Duty intelligence within internal monitoring environments,
    dashboards" and to "trigger automated alerts to your own employees".
  - It is a **feed for the buyer's wall**, not a rotating wall. (a), (b) not stated.

*Collaborative pictures — the operated, editable kind.*
- **Perimeter** (perimeterplatform.com): "changes you make sync instantly to everyone's device from the
  EOC to the fire truck". It is a shared, editable picture, the opposite of a read-only wall.
- **Genasys Protect** (genasys.com): zone-based evacuation and alerting, plus a "visual common operating
  picture of operations".
- **Motorola CommandCentral Aware** and **Hexagon HxGN OnCall**: the official pages were truncated or
  returned 403. **Not page-verified, so not cited.** The old study's claims about both, and about Palantir
  Gotham, are retired.

*The free public situation pages — what the duty officer already opens.*
- **The NICC IMSR** (nifc.gov sitreprt.pdf, the 20 October 2026 issue, "0730 MDT", National Preparedness
  Level 1):
  - **It is the 209 roll-up the wall competes with.** Columns by geographic area are "Incidents,
    Cumulative Acres, Crews, Engines, Helicopters, Total Personnel, Change in Personnel". Per fire:
    total acres, change in acres, % contained, personnel and change, crews, engines, helicopters,
    structures lost, cost to date.
  - It is a static daily PDF with one timestamp.
- **CAL FIRE incidents** (fire.ca.gov/incidents/): incident, counties, started, acres, containment.
  **No per-incident updated time is shown in the table.**
- **Hazardscape** (hazardscape.ca) is Canadian and covers no California data. **It is the closest open
  analogue to the wall's honesty**:
  - a published table of feed refresh intervals ("5 min" for wildfires)
  - alerts "issued HH:MM:SS ago"
  - fires not updated in 14 days "shown dimmed"
  - immediate alerts that "flash continuously" for their duration
  - a fullscreen control and a scrolling bottom bar
  - and the disclaimer that data "may be delayed, incomplete, or inaccurate"

  It has no rotation, so nothing to interrupt, and no acres or containment.

**What the field shows (only what was read):**
- **Nobody combines the four.** On every page read, no product pairs (a) timed rotation with (c) an
  interrupt that breaks it. The one that rotates (Grafana) has no age and no interrupt. The ones that
  alert (Everbridge, Dataminr, Samdesk, Watch Duty) alert people, not a wall, and carry no 209 content.
- **Age is a feed clock where it exists at all.** Esri shows when an element's layer last refreshed;
  Power BI shows the last refresh to the author. **No product read shows how old a reported number is
  against the obligation to report it.** The IMSR applies that rule in its own tables but publishes no
  live view of it.
- **The 209 numbers are free and static.** The IMSR and CAL FIRE publish acres, containment and
  personnel daily. Neither shows a change since a given hour, and CAL FIRE's table carries no update
  time.
- **The private watch centre's tools are detection, not status.** They answer "what just happened near
  our sites"; none answers "what has changed across the jurisdiction since handover, and how much of it
  is current".

**The new number — what this app says that the benchmarks cannot.** **What changed since the shift
began, counted only from numbers that are current against their own reporting clock.** For the
jurisdiction, at any moment of an unattended shift:

1. **Changed since handover** — new incidents; acres and containment moved; personnel moved; warnings
   issued or upgraded; quakes above the set magnitude. Each change is measured from the shift's start
   time, not from midnight and not from the previous day.
2. **Reported on time** — each 209-derived number carries its report time and version, judged against
   California's 1800 PST daily obligation (weekly once 90 % contained): **current · due · overdue ·
   carried forward**.
3. **Feeds alive** — each feed judged against its stated or measured cadence: green · amber · red ·
   grey (dead, gated or unverified, with its citation).

Example: *"Since 06:00 — 2 new incidents · 1 grew 3,400 ac (38 % → 31 % contained) · 1 Red Flag Warning
issued · 4 of 9 large fires reported on time, 3 due 18:00 PST, 2 overdue (values carried forward) · 11 of
14 feeds green, PSPS grey (no keyless feed)."* The IMSR gives a previous-day change once a day. Esri gives
a refresh time. Grafana gives a rotation. **None says how much of what changed this shift can be trusted
right now.**

**Honest scope (never the system of record).**
- **Beside command, not in it.** It is not CAD, not WebEOC, not the SIT-209 application or the incident's
  Documentation Unit, not the State Warning Center and not an alert originator. A notice bar on the face
  of the wall says the ICS 209 of record is the incident's, through SIT-209, and every export repeats it.
- **It reads 209 numbers; it never states them.** Each number shows the report it came from. An overdue
  report is labelled **carried forward**, never refreshed.
- **The interrupt is a status report on the glass, nothing more.** It sends nothing outside the room.
- **The question survives the write rule.** It is answered entirely from published feeds. The one
  operator act, **Hold or acknowledge an escalation**, is session state, labelled **"local — not
  shared"**. A second screen in the same room does not know it was acknowledged, and the wall says so.
  The shift brief is a **PDF export**. There is **no write-back**, even optionally: what the duty officer
  does next happens in their own systems.
- **Nothing is seeded.** Quiet is a designed pane — "no new incidents since 06:00, as of 14:05" — never a
  fake event to fill it.
- **Coverage that Step 2's probe records today** (the lanes this question needs):
  - WFIGS incidents: live, with a 5-minute refresh. **The resource side of the 209 is thin**: one
    posture number, `TotalIncidentPersonnel`, on 10 of 91 California incidents. Engines, crews, dozers
    and aircraft by type are **not published**, so those render absent with their citation.
  - **Contained fires leave the WFIGS current layer**, so a shift's containment change needs the
    record's last value kept in the session, or another source. That is a §2/§4 design obligation.
  - NWS warning polygons reload about every two minutes and **read zero for 5–10 seconds on each
    reload**. USGS quakes are a rolling 24-hour window, so counts fall with no event ending. **A drop to
    zero is never an "all clear" without a second read.**
  - PSPS (no live keyless feed), CAISO (proxy only) and CHP (unverified) render grey with their
    citation.
  - Power is a customers-out count. The outage-area polygons are one utility's only, so the statewide
    count comes from the outage incident points.

**Buyer of record.** The **watch-centre manager and the duty officer** — the role is the same in a
county or state warning point and in a private one. **Private watch centres are an equal buyer**:
industrial, energy and campus security operations centres that watch public incidents across the region
they operate in. Their own sites and continuity plans are a sibling's question (§1.1). The way in is the
wall the buyer already built in-house on Dashboards, Grafana or Power BI. This app is measured against
that wall, not against WebEOC.

**Market.** **California.** CAL FIRE, WFIGS, the California 209 rules, Cal OES, NWS and USGS make it the
place where every number on the wall, and the clock it is judged against, can be **verified** against a
published source. That is where the data is verifiable, not necessarily where the buyer is. **English
only.** The old app shipped English and Arabic; this research found no second-language audience for an
internal watch wall, and any buyer's need for one is an **out-of-scope finding**, not built. The
capability sweep records *"i18n / bilingual — deliberately not used: English-only product decision."*

**For the rebuild — kept, wrong, changed.**

*What the old app got right, and what is kept:*
- the rotating stage, running a shift with nobody at the mouse
- a freshness dot per feed, with its cadence printed, going grey when a feed dies
- the escalation interrupt that breaks the rotation, with its Hold
- hover and an open drawer pausing the rotation
- keeping the last good data on a failed refresh, degrading only the dot
- a shift brief generated, not typed
- "live" said as polling at a stated cadence

The research confirms each as a gap: only Grafana rotates, and nothing read interrupts itself.

*What it got wrong:*
- **Its dots judged the feed, not the number.** They aged off the last successful poll, so a 209 that was
  days old sat under a green dot.
- **It carried an eight-lifeline stoplight**, coloured automatically with no person confirming it. That is
  the lifeline board's question without its safeguard.
- **It substituted a CAISO "DEMO (proxy)" fuel mix** for a gated feed, and its article called CAISO live.
- **It visited the escalation pane once a loop** showing "no active escalation", so the interrupt pane
  was also a rotation pane.
- **It invented a posture figure**, "resources committed" from distance to incidents, and promised
  shelter capacity that no California feed now publishes.
- It recomputed KPIs when someone panned — nobody pans a wall.
- It shipped Arabic and RTL, a per-solution 2,339-layer catalog, CARTO basemaps and a hand-built legend.
- **It cited what does not survive a re-read**: the Motorola, Hexagon and Palantir framings; an unsourced
  composite "complaint" attributed to after-action reports; "no data leaving the building" while the
  browser fetched public feeds directly; and a July escalation example that cannot be re-checked.

*What changes:*
- **The anchor standard.** The wall is anchored on **the ICS 209's own clock** — daily by 1800 PST,
  weekly once 90 % contained, carried forward when missed, as California and NICC publish it. Freshness
  runs on two clocks, the feed's and the record's.
- **The number on the wall becomes the shift delta**, counted from handover and marked by each source's
  currency.
- **The escalation pane exists only when triggered**, and is a status report on the glass.
- **No lifeline colour anywhere**; power is a customers-out count.
- **Posture is personnel only**, with its 209 date; everything else renders absent with its citation.
- **Gated feeds are grey, never substituted.** Quiet and empty states are designed first.
- **The standard map controls go on every pane's map**, with the full keyless basemap gallery.
- English only.

### 1.1 Sibling collisions (confirmed)

This app is anchored on **the whole jurisdiction, watched by nobody through a shift**, and ends in **a
break-in on the glass and a shift brief**. Every sibling below is anchored on something else. Where a
device belongs to a sibling, it is barred here.

**The operating picture** is anchored on **one incident, operated by one person at a desk**. It owns:
- the incident rail and the spotlight on the selected incident
- the verified-update feed and per-element validation
- operational-period replay
- the briefing draft shaped on the ICS 209

The wall has no incident rail, validates nothing and drafts no 209. When it escalates, it points the
duty officer to the operating picture; it does not become one. Its brief is per shift, never per incident
per operational period.

**The lifeline board** owns:
- the eight Community Lifelines, each with a suggested-then-confirmed colour
- the outage-and-asset fusion and the cascade lens

The wall shows **no lifeline colour, no lifeline row and no confirm control**. A lifeline turning red is
never an escalation trigger here, because no lifeline is coloured here.

**The unit tracker** is anchored on units. It owns:
- availability
- the age of each position fix
- the nearest available unit of a type
- the follow card

The wall shows no unit positions. Its only resource number is a reported personnel total per incident.

**The data exchange** owns:
- sharing agreements and the grant matrix
- declaration-triggered activation
- data requests

The wall shows no agreements and requests nothing.

**The hazard analyzer** owns the drawn, buffered or imported zone and the count of people, buildings and
assets inside it. The wall has no drawing tool and counts no exposure.

**The public crisis map** is the public surface: official sources only, a clickable class legend, built
for a phone. The wall is internal and has no public view.

**The evacuation lookup** owns the address-to-zone card and the nearest open shelters for an address. The
wall has no address search. Evacuation orders appear only as a count of changes since handover.

**The CAP console** owns the alert lifecycle timeline and the CAP 1.2 draft composer. The wall originates
nothing and has no compose or send control. An issued warning appears only as a change since handover or
as an escalation trigger.

**The damage viewer** and **the after-action story** run after the event. They own counts by damage
class and the photo pager, and the narrative of a closed incident with warning lead time. The wall
watches open incidents and keeps no history beyond the shift.

**The mutual-aid board** owns typed resource request lines. The wall shows no resource needs and drafts
no request.

**The site-risk app** owns a customer's own site register, distance from hazards to those sites, and the
invoke / pre-stage / watch marks. A private watch centre uses the wall for the public incidents across its
region and that app for its own sites. The wall takes no site register.

**The defensible-space programme** owns the **stat strip that recomputes when someone pans**. Nobody pans
a wall, so the wall's numbers are jurisdiction-wide and never follow the map's extent.

**The NG9-1-1 readiness portal** is a desk data-quality product with no event clock. Its template's dark
wall mode was dropped so that **the wall belongs to this app alone**.

**The mitigation planner** and **the plan atlas** have no live clock; nothing is shared.

**Across categories:** the utilities operator's stress ranking, de-energization lens and PSPS notice
never appear. Outages are read only as a published customers-out count. Health has already ceded the
live incident clock to this category, and its barred lists name this wall's devices, which therefore
stay here.

## 2. UI design spec

`Template: open-design` — **"watch-wall"**. Designed freely under the freestyle charter
(`recipes/COMPONENT-MANIFEST.md` §10). No library silhouette runs **unattended**, ages every number on two
clocks, and **interrupts itself**; the extent scoreboard was rejected because it recomputes when a person
pans, and nobody pans a wall. Family: **dashboard**, headerless kiosk, dark. Harvest candidate (§7).

**The signature loop.** The wall advances itself → each pane shows what changed since handover, and how
old each figure is → a high-severity change halts the rotation and snaps to the escalation pane → it
resumes on its own, with the banner kept until someone acknowledges.

### 2.0 The boundaries — rules this design is built inside

| Rule | What it means on this wall |
|---|---|
| **Beside command, never the system of record** | No write to any source another user reads. Hold and Acknowledge are **session state on this screen**, labelled **"local — not shared"** where shown and in the brief. A second screen in the same room does not know, and the wall says so. Export = the **shift brief PDF**. **No write-back is documented, even optionally**: what the duty officer does next happens in their own systems |
| **Never an authoritative channel** | Not a warning originator (NWS and IPAWS / WEA / EAS originators are), not CAD, not a resource-ordering system, not the ICS 209 of record (the incident's Documentation Unit and SIT-209 are). The **notice bar** says it on the face of the wall; **every brief page** repeats it in its footer. The interrupt sends nothing outside the room — no page, no SMS, no e-mail |
| **Seeded state** | **None.** No proprietary lane exists here (resources are a published count or absent). Quiet is a pane — *"No new incidents since 06:00 — as of 14:05"* — never a seeded event. The only non-live data the app ever shows is the **test fixture mode** (§5.9), which paints a full-width *"FIXTURE DATA — test run, not live"* band and is never the default |
| **Liveness** | Every feed shows **time of record + time of fetch + cadence** in the feed bar and in the brief. A failed refresh keeps last-good and degrades only that dot. A zero after a non-zero on a feed that blanks during reload is held until a second read confirms it (§2.6). Empty and "no feed here" are designed screens (§2.6) |
| **Distance** | The wall computes **no distance and no drive-time**. The only distance on screen is USGS's own `place` text ("16 km ESE of Anza, CA"), shown in quotes as USGS's straight-line description |
| **Never silently truncate** | Every list says how many it shows of how many (`6 of 6 in force`, `+3 more`); a capped request says *"capped, not complete"*; the escalation queue says `+N more` |
| **Keyless only** | Every bound feed answered without a key and with CORS on 2026-10-21 (§4). PSPS (token-gated / 2021 fossil), CAISO (no CORS) and CHP CAD (unreachable) are **grey dots with their citation**; the Caltrans QuickMap CHP KML that could stand in for CHP is **not** substituted (no CORS, undocumented, HTML-in-CDATA — T21) |
| **English only** | No `lang-switch`, no locale, no RTL, no bilingual labels. Sweep row: *"i18n / bilingual — deliberately not used: English-only product decision."* |
| **Market** | California — where every number on the wall, and the clock it is judged against, can be verified against a published source; not necessarily where the buyer is |
| **Standard map controls** | On the wall's map, on every pane (§2.4). Never OpenFreeMap |

**Sibling devices this wall must not carry.** The **operating picture** is anchored on one incident operated
by one person: its incident rail, spotlight, verified-update feed, per-element validation, operational-period
replay and ICS 209-shaped briefing draft stay there — when this wall escalates, it *points* to the operating
picture and never becomes one, and its brief is per shift, never per incident. The **lifeline board's**
eight-lifeline colours and confirm control never appear; power is a customers-out count and no lifeline
turning red is ever a trigger. The **unit tracker's** positions, fix age and nearest-unit belong to it; the
only resource number here is a reported personnel total. No **stat strip that recomputes when someone
pans** (the defensible-space scoreboard's): every number here is jurisdiction-wide. No drawn or buffered
zone and no exposure count (the hazard analyzer's), no address search or zone card (the evacuation lookup's),
no CAP composer (the CAP console's), no site register or invoke marks (the site-risk app's), no resource
request lines (the mutual-aid board's), no public view (the public crisis map's). Across categories, the
utility operator's stress ranking, de-energization lens and PSPS notice never appear.

### 2.1 The skeleton

**Desktop / wall (1920×1080 and 4K).** One full-bleed map under everything. The reading panel, the wall
strip, the legend and the feed bar float over it; the standard cluster sits top-right **inside the map**,
and nothing the app draws covers it.

```
┌ NOTICE (persistent, one line — not a header) ───────────────────────────────────────────────────────────┐
│ Situational awareness only — not a system of record. The ICS 209 of record is the incident's (SIT-209);   │
│ warnings are issued by NWS and IPAWS originators. Hold / Acknowledge on this screen: local — not shared.  │
├─────────────────────────────────────────────────────────────────────────────────────────────────────────┤
│ ┌ WALL STRIP ─────────────────────────────────────────────┐                     ┌ map-controls cluster ┐│
│ │ ● LIVE · Since 06:00 PDT · now 14:05 · Overview  ●○○○○ 1/5│                     │ + − ⌂ │ ☰ ▦ ◧ ⛶     ││
│ │ [⏸ Pause]  [Brief]  [⚙ Shift]        ⚠ 1 unacknowledged  │                     └──────────────────────┘│
│ └─────────────────────────────────────────────────────────┘                       drawer opens here,     │
│ ┌ READING (panel, docked left, resizable) ┐                                        one at a time         │
│ │ OVERVIEW — since 06:00 PDT              │                                                              │
│ │ +2   new incidents (WF)                 │            FULL-BLEED MAP — one map, every pane              │
│ │ +3,400 ac on 1 incident                 │            reframed by the pane's mapState                   │
│ │ 1    warning issued · 0 upgraded        │                                                              │
│ │ 0    earthquakes ≥ M3.5                 │                                                              │
│ │ 2,451 customers out  (−1,120)           │                                                              │
│ │ ICS 209: 4 current · 0 due · 0 overdue  │                                                              │
│ │          · 0 carried forward · 6 final  │                                    ┌ LEGEND (G) ───────────┐ │
│ │ "Since 06:00 — 2 new incidents · …"     │                                    │ this pane's classes   │ │
│ └─────────────────────────────────────────┘                                    │ click hide · ⇧ isolate │ │
│                                                                                 └───────────────────────┘ │
├ FEED BAR (footer) ──────────────────────────────────────────────────────────────────────────────────────┤
│ ●WFIGS 2m·5m ●YTD on demand ●FIRIS 4m·10m ●NWS alerts 1m·2m ●WWA 1m·2m ●Quakes 1m·2m ●Gauges 6m·10m       │
│ ●AirNow 14m·15m ●Outages 3m·5m ●Outage areas (PG&E only) 3m·5m ●Evac zones 2m·5m                         │
│ ◌PSPS — no keyless feed  ◌CAISO — proxy only  ◌CHP CAD — unverified           11 of 14 feeds green       │
└─────────────────────────────────────────────────────────────────────────────────────────────────────────┘
```

**Escalation (exists only while something has fired — never a rotation stop).**

```
┌ NOTICE … ───────────────────────────────────────────────────────────────────────────────────────────────┐
├ BANNER (danger, full width): ⚠ ESCALATION 14:02 — Red Flag Warning issued · Mono (NWS, sent 13:58 PDT)  +1 more ┤
│ ┌ ESCALATION CARD (replaces the reading) ┐      map flown to the trigger · danger frame on the map edge   │
│ │ What changed  Red Flag Warning issued   │                                                               │
│ │ Since         06:00 handover            │                                                               │
│ │ Source        NWS CAP · sender name     │                                                               │
│ │ Record        sent 13:58 PDT            │                                                               │
│ │ Fetched       14:01:12 · every 2 min    │                                                               │
│ │ [Hold]  [Acknowledge]  local — not shared│                                                              │
│ │ Open in your operating picture ↗ (when configured)                                                      │
│ └─────────────────────────────────────────┘                                                               │
├ FEED BAR … ─────────────────────────────────────────────────────────────────────────────────────────────┤
```

**The five panes** (plus the escalation pane, which is never in the rotation):

| # | Pane | The reading (left panel) | The map (`mapState`) |
|---|---|---|---|
| 1 | **Overview** | The shift delta (§2.6): new incidents · acres moved · containment moved · personnel moved · warnings issued / upgraded / cancelled · quakes ≥ the set magnitude · customers out (Δ) · evacuation-zone changes · incidents that left "Current" · the ICS 209 clock summary · the one-line sentence | Statewide. Active WF incidents, newest active perimeter per incident, WWA polygons, quakes since handover |
| 2 | **By area** | A bar chart of changes since handover **by county** (incidents new or moved, warnings, outages), every county with a change listed, "N of 58 counties changed" | Counties outlined; counties with a change filled low-alpha; a bar click isolates that county on map and reading |
| 3 | **Weather & hydrology** | NWS alerts in force for California (event · area · sent · expires · message type), `N of N in force`; gauges at action or above; AirNow PM2.5 AQI ≥ 101 sites; quakes since handover | WWA polygons (by `sig`), river gauges by status, AirNow sites by AQI class, quakes |
| 4 | **Resources** | The **ICS 209 ledger**: every CA incident that carries a 209 — name · county · acres · % contained · personnel · report time (Pacific) · version (U / F) · clock state. Engines, crews, dozers and aircraft by type: **"not published — WFIGS carries total personnel only"** | Incidents with a 209, labelled with personnel |
| 5 | **Power** | Customers out statewide and by utility (stacked bar) with Δ since handover; counties with outages; "restore time passed" count; the PG&E-only note on areas; **PSPS — "No PSPS data published (Cal OES PSPS layers: 2021 snapshot / token-gated)"**; **CAISO — "grid conditions not shown: CAISO publishes no CORS (needs a server proxy)"** | Outage incidents sized by customers; outage areas (PG&E only) |

**Phone (≤ 640 px).** The stage becomes one pane at a time, swiped left/right; **auto-rotate defaults off**;
the reading stacks under a 45 vh map; the feed bar collapses to one chip (*"11 of 14 green ▸"*) that opens
the full list; the notice bar wraps to two lines and is never hidden.

### 2.2 The `AppLayout` sketch (for the record — the build ships the house vanilla pattern, §5)

```jsonc
{
  "version": "1",
  "theme": { "$ref": "§2.3 ThemeSpec" },
  "pages": [
    { "id": "wall", "type": "fixed",
      "header": { "kind": "widget", "widget": { "id": "notice", "type": "text", "props": { "as": "p",
        "content": "Situational awareness only — not a system of record. The ICS 209 of record is the incident's (SIT-209); warnings are issued by NWS and IPAWS originators. Hold / Acknowledge on this screen: local — not shared." } } },
      "root": { "kind": "section", "mode": "fixed", "style": { "height": "100%" }, "children": [
        { "kind": "widget", "widget": { "id": "wall-map", "type": "map", "props": {
            "config": { "$ref": "layers.json" },
            "mapControls": { "basemap": { "initial": "vt-gray-dark",
                                          "recommendedExtras": ["usgs-topo", "usgs-hydro", "opentopomap"],
                                          "theme": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" } } } } } },
        { "kind": "row", "mode": "flow", "style": { "position": "absolute", "top": "12px", "left": "12px" }, "children": [
          { "kind": "widget", "widget": { "id": "strip-clock", "type": "text", "props": { "content": "● LIVE · Since 06:00 PDT · now —" } } },
          { "kind": "widget", "widget": { "id": "btn-pause", "type": "button", "props": { "label": "Pause", "variant": "ghost" } } },
          { "kind": "widget", "widget": { "id": "btn-brief", "type": "button", "props": { "label": "Brief", "variant": "ghost" } } },
          { "kind": "widget", "widget": { "id": "btn-shift", "type": "button", "props": { "label": "Shift", "variant": "ghost" } } },
          { "kind": "widget", "widget": { "id": "theme", "type": "theme-switch", "props": { "initial": "dark" } } } ] },
        { "kind": "views", "nav": "slides", "animate": "fade",
          "autoPlay": { "intervalMs": 20000, "loop": true },
          "views": [
            { "id": "overview", "title": "Overview",
              "mapState": { "viewpoint": { "center": [-119.4, 37.2], "zoom": 5.4 },
                            "activeLayers": ["incidents", "perimeters", "wwa", "quakes", "counties"] },
              "content": { "kind": "panel", "dock": "left", "width": 420, "minWidth": 320, "maxWidth": 640, "title": "Since handover", "children": [
                { "kind": "grid", "columns": 2, "gap": 8, "children": [
                  { "kind": "widget", "widget": { "id": "k-new",   "type": "kpi", "props": { "label": "New incidents (WF)", "deltaLabel": "since 06:00" } } },
                  { "kind": "widget", "widget": { "id": "k-acres", "type": "kpi", "props": { "label": "Acres moved", "unit": "ac", "deltaLabel": "since 06:00" } } },
                  { "kind": "widget", "widget": { "id": "k-warn",  "type": "kpi", "props": { "label": "Warnings issued · upgraded" } } },
                  { "kind": "widget", "widget": { "id": "k-quake", "type": "kpi", "props": { "label": "Earthquakes ≥ M3.5" } } },
                  { "kind": "widget", "widget": { "id": "k-power", "type": "kpi", "props": { "label": "Customers out", "deltaLabel": "since 06:00" } } } ] },
                { "kind": "widget", "widget": { "id": "clock-summary", "type": "text", "props": { "content": "ICS 209: —" } } },
                { "kind": "widget", "widget": { "id": "delta-sentence", "type": "text", "props": { "content": "—" } } } ] } },
            { "id": "by-area", "title": "By area",
              "mapState": { "viewpoint": { "center": [-119.4, 37.2], "zoom": 5.4 }, "activeLayers": ["counties", "incidents"] },
              "content": { "kind": "panel", "dock": "left", "width": 420, "minWidth": 320, "maxWidth": 640, "children": [
                { "kind": "widget", "widget": { "id": "area-chart", "type": "chart", "props": { "charts": [
                  { "id": "by-county", "kind": "bar", "title": "Changes since handover, by county", "data": [] } ] } } } ] } },   // data: computed by the app each poll (§2.6)
            { "id": "wx-hydro", "title": "Weather & hydrology",
              "mapState": { "activeLayers": ["wwa", "gauges", "airnow", "quakes", "counties"] },
              "content": { "kind": "panel", "dock": "left", "width": 460, "minWidth": 320, "maxWidth": 720, "children": [
                { "kind": "widget", "widget": { "id": "alerts-table", "type": "table", "dataSource": { "sourceId": "nws-alerts" },
                    "props": { "columns": ["event", "areaDesc", "sent", "expires", "messageType"], "oidField": "id" } } } ] } },
            { "id": "resources", "title": "Resources",
              "mapState": { "activeLayers": ["incidents-209", "counties"] },
              "content": { "kind": "panel", "dock": "left", "width": 560, "minWidth": 380, "maxWidth": 860, "children": [
                { "kind": "widget", "widget": { "id": "ledger", "type": "table", "dataSource": { "layerId": "incidents-209" },
                    "props": { "columns": ["IncidentName", "POOCounty", "IncidentSize", "PercentContained", "TotalIncidentPersonnel", "ICS209ReportDateTime", "ICS209ReportStatus"], "oidField": "OBJECTID" } } },
                { "kind": "widget", "widget": { "id": "absent-posture", "type": "text", "props": { "content": "Engines, crews, dozers, aircraft by type: not published — WFIGS carries total personnel only." } } } ] } },
            { "id": "power", "title": "Power",
              "mapState": { "activeLayers": ["outage-incidents", "outage-areas", "counties"] },
              "content": { "kind": "panel", "dock": "left", "width": 440, "minWidth": 320, "maxWidth": 640, "children": [
                { "kind": "widget", "widget": { "id": "k-cust", "type": "kpi", "props": { "label": "Customers out", "stat": { "field": "ImpactedCustomers", "op": "sum" } }, "dataSource": { "layerId": "outage-incidents" } } },
                { "kind": "widget", "widget": { "id": "by-utility", "type": "stacked-bar", "props": { "title": "By utility", "series": [] } } },
                { "kind": "widget", "widget": { "id": "psps-gap", "type": "text", "props": { "content": "No PSPS data published (Cal OES PSPS layers: 2021 snapshot / token-gated)." } } },
                { "kind": "widget", "widget": { "id": "caiso-gap", "type": "text", "props": { "content": "Grid conditions not shown: CAISO publishes no CORS — needs a server proxy." } } } ] } },
            { "id": "escalation", "title": "Escalation",
              "content": { "kind": "panel", "dock": "left", "width": 460, "children": [
                { "kind": "widget", "widget": { "id": "esc-card", "type": "placeholder", "props": { "label": "escalation-interrupt (§2.8 — fallback: text + buttons)" } } },
                { "kind": "widget", "widget": { "id": "btn-hold", "type": "button", "props": { "label": "Hold" } } },
                { "kind": "widget", "widget": { "id": "btn-ack",  "type": "button", "props": { "label": "Acknowledge", "variant": "primary" } } } ] } } ] },
        { "kind": "widget", "widget": { "id": "legend", "type": "legend", "props": { "title": "This pane" } } } ] },
      "footer": { "kind": "flow-row", "children": [
        { "kind": "widget", "widget": { "id": "feed-bar", "type": "placeholder", "props": { "label": "feed-bar (§2.8 — fallback: list of text chips)" } } } ] } },
    { "id": "brief", "type": "scroll", "root": { "kind": "column", "children": [
        { "kind": "widget", "widget": { "id": "brief-doc", "type": "text", "props": { "content": "Shift brief — composed from live state (§5.8)" } } } ] } }
  ],
  "connections": [ "§2.5 — the table is the contract" ]
}
```

### 2.3 Theme — `ThemeSpec` and measured contrast

**Character.** An airport departures board for disasters: calm, dark and self-running until it is not —
then one colour, everywhere at once. Large tabular numerals, few of them, legible at 15 ft on 4K.

```jsonc
// dark (the wall's mode); the light spec is the same keys with the light column of the table below
"theme": {
  "mode": "dark",
  "colors": { "primary": "#6cb4ff", "secondary": "#a3aec0", "success": "#3fd07a", "info": "#6cb4ff",
              "warning": "#f2b53c", "danger": "#ff7a7a", "light": "#eef1f5", "dark": "#0b0f17" },
  "fonts": { "scale": "spacious" },
  "variables": { "--strata-radius-md": "6px", "--strata-motion-base": "240ms" },
  "basemap": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" }
}
```

House tokens for the vanilla build (`index.html` `:root` / `[data-theme=light]`). Every informational state
is **text**, never colour alone — each dot carries its word (`fresh`, `stale`, `grey: gated`) and each 209
chip its state. **Measured** (WCAG 2.x relative luminance, computed 2026-10-21, text on the opaque panel and
on the app background):

| Token | Role | Dark | on panel `#141b28` | on bg `#0b0f17` | Light | on panel `#ffffff` | on bg `#eef1f5` |
|---|---|---|---|---|---|---|---|
| `--fg` | text | `#e8edf5` | 14.68 | 16.31 | `#101826` | 17.79 | 15.70 |
| `--muted` | secondary text, "local — not shared" | `#a3aec0` | 7.70 | 8.56 | `#4b5768` | 7.34 | 6.48 |
| `--accent` | primary | `#6cb4ff` | 7.90 | 8.78 | `#1b5fb5` | 6.27 | 5.53 |
| `--fresh` / `--current` | feed fresh · 209 current | `#3fd07a` | 8.64 | 9.60 | `#12753c` | 5.78 | 5.10 |
| `--aging` / `--due` | feed aging · 209 due | `#f2b53c` | 9.41 | 10.46 | `#8a5600` | 6.16 | 5.43 |
| `--stale` / `--overdue` | feed stale · 209 overdue | `#ff7a7a` | 6.83 | 7.60 | `#b3261e` | 6.54 | 5.77 |
| `--carried` | 209 carried forward | `#d9a7ff` | 8.97 | 9.97 | `#7a3fb0` | 6.63 | 5.86 |
| `--dead` / `--final` | feed grey · 209 final | `#a8b1be` | 7.97 | 8.86 | `#566170` | 6.29 | 5.55 |
| notice | `--fg` on `--notice-bg` | `#e8edf5` on `#1c2433` | 13.24 | | `#101826` on `#fff6e0` | 16.53 | |
| banner | white on `--banner-bg` (both modes) | `#ffffff` on `#b3261e` | 6.54 | | same | 6.54 | |

**Worst case 5.10:1** (light `--fresh` on the app background) — every state clears 4.5:1 in both modes.
The build re-measures in the browser by painting into a 1×1 canvas (never by parsing a computed colour
string) and fails below 4.5:1.

**Data colours are identical in both themes** (only label halos change): WF active incident `#ff6b1a`
circle; contained (100 %) `#8c96a5`; prescribed (RX) hollow `#c9a227`; active perimeter outline `#ff6b1a`
with fill alpha **40/255**; WWA by `sig` — W `#e03131`, A `#f59f00`, Y `#e6c229`, S `#4dabf7`, fill alpha
40; quakes `#d6336c` radius by `mag`; gauges by `status` — action `#f2b53c`, minor `#ff922b`, moderate
`#e03131`, major `#b82ad6`, no_flooding `#3fa7d6`, not_defined / obs_not_current / out_of_service hollow
`#8c96a5`; AirNow PM2.5 AQI on the EPA bands — 0–50 `#00e400`, 51–100 `#ffff00`, 101–150 `#ff7e00`,
151–200 `#ff0000`, 201–300 `#8f3f97`, 301+ `#7e0023`, ND hollow grey; outage incidents `#4c6ef5` (not
planned) / `#868e96` (planned) radius by `ImpactedCustomers`; outage areas `#4c6ef5` alpha 40; counties
outline `#8c96a5` 0.8 px, changed counties fill `#6cb4ff` alpha 40. Halos: `#0b0f17` dark, `#ffffff` light.
Both grounds of the pair are checked by screenshot in §6 — alpha tuned for one is invisible on the other.

### 2.4 Map controls — **mandatory** (one map, shown on every pane)

The wall has **exactly one map**, full-bleed beneath every pane and the escalation pane, reframed by each
pane's `mapState`. One map means one cluster that is visible on every pane, one set of sources and one
WebGL context for a shift; it is still "every map carries the controls" because there is no other map.

```jsonc
"mapControls": {
  "basemap": {
    "initial": "vt-gray-dark",
    "recommendedExtras": ["usgs-topo", "usgs-hydro", "opentopomap"],
    "theme": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" }
  }
  // tools: none · scale: false (the default — omitted)
}
```

| Requirement | This wall |
|---|---|
| Package | `@strata/map-controls` **1.0.4**, **vendored** into `app/map-controls/` (`vendor.mjs`), `check-drift.mjs` prints **OK**; never edited — an app-level CSS override is the only customisation |
| Cluster | Top-right inside the map: **zoom in · zoom out · home \| layers · basemap · legend · full screen** — never reordered, hidden or removed. The reading panel docks left, the wall strip sits top-left, the legend bottom-right above the feed bar; none of them overlaps the cluster or the drawer (asserted in §6) |
| Basemap catalog | The **full 33-entry keyless catalog** through the gallery — *Follow the theme* · *Recommended* (the universal 8, both halves of the `vt-gray` pair, plus the 3 extras) · *More basemaps* (OpenStreetMap · Esri · USGS · CARTO). **Never trimmed or replaced.** |
| `recommendedExtras` (3) | `usgs-topo` and `opentopomap` — terrain for fire and flood context; `usgs-hydro` — river context for the gauge pane. All three are keyless; USGS is public domain (`commercial-ok`); OpenTopoMap is `commercial-ok` with credit and fair use |
| Theme pair | **`vt-gray` / `vt-gray-dark`** — the map carries low-alpha (40/255) perimeters, warning polygons and county fills, which OpenStreetMap's colourful ground competes with. Mounts on `vt-gray-dark` (the wall is dark); light ↔ dark swaps the pair; the authored basemap wins on mount; an explicit pick outranks the theme |
| OpenFreeMap | **Never.** Deny-listed; no request to it may appear in the network log (§6) |
| Tools | **None.** The wall is unattended: no one searches, locates, measures, draws or prints at it. The shift brief is the print product (§5.8), not the map's print tool |
| Scale bar | **Off.** No distance is read off this map (§2.0 Distance) |
| Drawer | Resizable (default 260–520 px). **Rotation pauses while a drawer is open** and resumes when it closes |
| Esc | `controls.escape()` first: a popup → the drawer → then the app's own steps (a county isolate, an adopted ledger row). **Esc never acknowledges an escalation** — that is a deliberate act |
| Layers | One `LayerDescriptor` per layer, top first, each with `about` (what · publisher · how current · coverage) and `services` (the URL whose `?f=json` feeds *Technical details*), `legend` HTML and `zoomTo()`. `topLayers: ["flash", "adopted"]` keeps the flash ring and the adopted-record halo above the data |
| Labels | Label layers use `text-font: DEFAULT_TEXT_FONT`; no app `setGlyphs` |
| Map | `preserveDrawingBuffer: true` (the brief embeds a snapshot); `transformRequest: basemapTransformRequest(catalog)` |
| Conformance | `drive.mjs` runs `runMapControlsConformance({ tools: {}, expect: { minLayers: 1, scale: false } })` |

### 2.5 Connections — the wiring contract (floor 3; this wall wires 16)

The vanilla build implements every row; the right-hand column records how the same row behaves in the
React path today, so the two can be reconciled.

| # | from | trigger | to | action | options | What the reader sees | React path today |
|---|---|---|---|---|---|---|---|
| 1 | `views` | `viewChange` | `feed-bar`, `strip-clock` | `message` | `{}` | The pane name, dots and `n/5` follow the rotation | `ViewsRenderer` emits `source:"views"` (a literal) — address it as `views` |
| 2 | timer per feed | `timer` | each feed source | `refresh` | `{ sourceId }` — the timer carries `intervalMs` (§3 cadence) | Each feed re-polls on its own clock; the dot and "fetched Nm ago" update | `<StrataApp>` mounts no `TimerSource`; use `refreshIntervalSeconds` on the `arcgis-feature` layers and say so |
| 3 | escalation source | `countChange` | `views` | `navigate` | `{ viewId: "escalation" }` | Rotation halts; the escalation pane opens; the map flies to the trigger | `onNavigate` handles `pageId`/`url` only — view navigation is app-local |
| 4 | escalation source | `countChange` | — | `message` | `{ level: "error", text }` | The red banner, with `+N more` | dispatcher ships |
| 5 | `ledger` | `rowSelect` | `wall-map` | `zoomTo` | `{ layerId: "incidents-209" }` — payload `{ oids, zoom: true, popup: true }` | Adopt: the map flies to that incident and opens its popup; rotation holds while a row is adopted | `AttributeTablePanel` emits `source:"table"` |
| 6 | `ledger` | `rowSelect` | `wall-map` | `flash` | `{ layerId: "incidents-209" }` | The flash ring; a second click on the row **releases** (empty `oids`): popup closed, rotation resumes | as 5 |
| 7 | `alerts-table` | `rowSelect` | `wall-map` | `zoomTo` | `{ layerId: "wwa" }` (joined on `cap_id`) | The alert's polygons light; an alert with no polygon says *"no polygon published — zone alert"* | as 5 |
| 8 | `area-chart` | `categorySelect` | `wall-map` | `filter` | `{ layerId: "incidents" }` — the `where` derives from the payload `{ field: "POOCounty", value }` | Isolate one county on the map **and** the reading; chip *"Kern ×"*; Esc clears; rotation holds while isolated | emits; one `filter` per emitter (layer-scoped) |
| 9 | `legend` | `categorySelect` | — | `filter` (built in) | — | Click a class to hide it, shift-click to isolate, `n of N` kept; Esc clears | built in |
| 10 | `btn-pause` | `buttonClick` | `views` | pause / resume (app-local) | — | Pause / resume; the strip says *"Paused by hand"* | `button` emits no `buttonClick`; app-local |
| 11 | `btn-brief` | `buttonClick` | — | `export` (app-local) | — | Composes the shift brief and opens the print dialog (save as PDF) | `export` has no dispatcher; app-local |
| 12 | `btn-hold` | `buttonClick` | `views` | `navigate` + hold (app-local) | `{ viewId: "escalation" }` | Pins the escalation pane; strip: *"Held on this screen — local, not shared"* | app-local |
| 13 | `btn-ack` | `buttonClick` | — | clear the banner + resume (app-local) | — | Clears the banner, logs *"Acknowledged 14:03 on this screen (local — not shared)"*, resumes | app-local |
| 14 | `btn-shift` | `buttonClick` | `shift-window` | `showHide` | `{ hidden: false }` | The ⚙ settings dialog (handover times, dwell, thresholds) — local to this browser | `showHide` ships |
| 15 | `wall-map` | `mapClick` | — | identify popup (app-local) | a 7-px box over every listed layer | A themed popup for the feature under the click; rotation holds while it is open | the map is a bus sink; app-local |
| 16 | `theme` | (mode change) | `wall-map` | the basemap follows (built in) | — | Light ↔ dark flips the UI and swaps `vt-gray-dark` ↔ `vt-gray` | built in (§6c) |

**Rotation holds while a person is present** — hover over the stage, an open drawer, an open popup, an
adopted row, an isolated county, the ⚙ dialog — and resumes 10 s after the last of them clears. A held
rotation says why in the strip (*"Paused — drawer open"*). There is no declarative form for this rule (§7).

**Keyboard.** `←` / `→` step panes · `Space` pause / resume · `L` `B` `G` `F` the map keys · `Esc` unwinds one
thing per press (popup → drawer → county isolate → adopted row) and never acknowledges. **Deep link:**
`?pane=power&paused=1&handover=06:00` round-trips (the URL updates on every pane change).

### 2.6 The clocks, the shift delta, escalation and the designed states

**Clock 1 — the feed.** Per feed: `fetchedAt` (the last **successful** poll), `recordAt` (the newest time of
record the payload carries — the field per feed is in §3), `cadence` (the poll interval). Dot:
**fresh** when the last success is within 2 × cadence · **aging** within 4 × · **stale** beyond 4 × (last-good
still drawn, *"stale since 13:20"*) · **grey** when it never succeeded this session, or the lane is gated /
unverified (with its citation in the tooltip and the brief). A poll that fails, answers non-JSON, answers an
HTML page at 200 or 404 (T7), or carries an ArcGIS `{error}` is a failure — it never becomes "no
features". **"Live" = polling at the printed cadence.**

**Blank guard (T13, T22).** On WWA and the evacuation view, a zero after a non-zero is **held**: the dot says
*"re-checking"*, the last good set stays drawn, and the zero is accepted only when a second read **≥ 15 s
later** agrees. A disappearance never escalates.

**Clock 2 — the record (the ICS 209).** For each incident with `ICS209ReportDateTime` (10 of 92 on
2026-10-21), on **Pacific local time** (`America/Los_Angeles`, DST-aware — T4):
- `ICS209ReportStatus = 'F'` → **final** — no further 209 due (T3).
- Otherwise the report satisfies the deadline `D` = the first 18:00 Pacific at or after the report time.
  Rule **weekly** when `PercentContained ≥ 90` (next due = the first Thursday 18:00 Pacific after `D`),
  else **daily** (next due = `D` + 1 day).
- **current** — now is more than 6 h before next due · **due** — within 6 h of it · **overdue** — past it,
  one cycle missed · **carried forward** — two or more cycles missed (*"carried forward from 17 May — 6+
  missed: NICC would drop it from the IMSR"*). Overdue and carried-forward values are drawn with their
  report date and never as refreshed.
- Every chip names the rule it applied (*"weekly — ≥ 90 % contained (if negotiated)"*): the app cannot see
  whether a weekly cadence was negotiated, and says so.
- Incidents with no 209 (82 of 92 — small or new fires) read *"no 209 published"*, never "overdue".

**The shift delta.** Handover times are a local setting (default **06:00 and 18:00 Pacific**); "since
handover" = the most recent one at or before now.
- **Exact from timestamps** (independent of when the wall started): new WF incidents
  (`FireDiscoveryDateTime ≥ handover`, `IncidentTypeCategory = 'WF'`; RX counted separately, never mixed);
  NWS alerts **issued** (`messageType = 'Alert'`, `sent ≥ handover`), **upgraded** (an `Update` whose
  `references[]` point at a Watch or Advisory, now a Warning — resolved within the same 7-day `/alerts`
  response), **cancelled** (`messageType = 'Cancel'` — only `/alerts` carries them, T11); quakes
  (`time ≥ handover`, `mag ≥` the set magnitude, inside the county polygons, T15); evacuation zones updated
  (`last_updated ≥ handover`).
- **Against a baseline** (acres, containment, personnel, customers out): the first successful read at or
  after handover, kept in this browser per handover (local — not shared). If the wall started later, those
  figures say *"since 09:12 (wall started after the 06:00 handover)"*.
- **Departures:** an incident in the baseline that leaves WFIGS Current is looked up in Year-to-Date by
  `UniqueFireIdentifier` (POST, T6, T7) → *"left Current — contained 13:20"* / *"out"* / *"no published
  reason"*. Never a silent disappearance.

The overview sentence is composed from those counts only, e.g. *"Since 06:00 — 2 new incidents · 1 grew
3,400 ac (38 % → 31 % contained) · 1 Red Flag Warning issued · 4 of 10 incidents with a 209 current, 0 due,
0 overdue, 6 final · 11 of 14 feeds green, PSPS grey (no keyless feed)."*

**Escalation triggers** (defaults; editable in ⚙, local to this browser; each fires **once per key per
shift**; queued one at a time with `+N more`, **most severe first** — ruled 2026-10-21: 0 an Evacuation Order or
an NWS warning CAP-rated Extreme · 1 an earthquake at the trigger · 2 another listed warning · 3 a new or growing
fire · 4 containment fell; ties keep the order they fired; a more severe arrival takes the screen unless the
current one is held, and the displaced one goes back in the queue unacknowledged; only CAP `status` Actual
counts — a Test or Exercise never escalates):

| Trigger | Rule | Key |
|---|---|---|
| Warning | NWS alert `sent ≥ handover` with `severity = 'Extreme'`, or an event on the list (Red Flag Warning · Fire Warning · Flash Flood Warning · Tsunami Warning · Extreme Heat Warning · Evacuation Immediate · Civil Emergency Message), issued or upgraded | alert `id` |
| Earthquake | USGS event inside the county polygons, `time ≥ handover`, `mag ≥ 5.0` | event `id` |
| Fire growth | a WF incident discovered since handover with `IncidentSize ≥ 1,000`, or one whose `IncidentSize` rose ≥ 1,000 ac over its baseline, or whose `PercentContained` fell | `UniqueFireIdentifier` + rule |
| Evacuation order | a zone with `zone_status = 'Evacuation Order'` and `last_updated ≥ handover` | `zone_id` |

The escalation pane shows **what changed, since when, the source, time of record and time of fetch**, flies
the map, frames it in `--banner-bg`, and dwells **2 × the pane dwell** (40 s default). Then rotation resumes
and the **banner stays** — with *"⚠ 1 unacknowledged"* in the strip — until **Acknowledge**. **Hold** pins
the pane until released. Both are local to this screen and listed in the brief. *"Open in your operating
picture ↗"* appears only when ⚙ holds a URL template (`{UniqueFireIdentifier}`, `{IrwinID}`); otherwise the
card shows the identifier to copy.

**Designed empty and gap states** (each names its source and time):

| State | Copy |
|---|---|
| Quiet shift | Overview headline *"Quiet since 06:00 — as of 14:05"* with each zero listed (never a blank pane) |
| No new incidents | *"No new incidents since 06:00 — as of 14:05 (WFIGS, 92 current California incidents, newest edit 13:58)"* |
| No CA incidents at all | *"No current California incidents in WFIGS — as of 14:05"* (`features: []`) |
| No alerts | *"No NWS watches, warnings or advisories in force for California — as of 14:05"* |
| No quakes | *"No earthquakes ≥ M3.5 in California since 06:00 — USGS, generated 14:04"* |
| No outages | *"No outages reported to Cal OES — as of 14:05 (record 13:56)"* |
| No evacuation changes | *"No evacuation-zone changes since 06:00 — Zonehaven/Genasys statewide view; 7 counties do not feed it"* |
| Stale-retained orders | an order last updated > 30 days ago: *"unverified — last updated 21 Sep 2023, check the county"* (T22) |
| No feed here | PSPS · CAISO · CHP CAD · engines/crews/dozers/aircraft · outage areas outside PG&E — each with its one-line citation (§3) |
| Feed down | dot stale/grey, last-good drawn, *"WWA — stale since 13:20 (last good 13:18)"* |

### 2.7 Capability sweep

| Capability | Where this design uses it — or why it does not |
|---|---|
| `views` + `autoPlay` + `mapState` | **The signature.** Five rotating panes + the escalation view; each pane's `mapState` reframes the one map |
| `map` + `mapControls` | One full-bleed map; §2.4 |
| `legend` (interactive) | Per pane, bottom-right; filters, never fades; `n of N` |
| `table` | The ICS 209 ledger (adopt / release) and the alerts list |
| `chart` (bar) | Changes since handover by county; `categorySelect` isolates a county |
| `kpi` | The five overview numbers, each with `deltaLabel` "since 06:00" |
| `stacked-bar` | Customers out by utility |
| `sparkline` | Customers out across the shift, from **this wall's own polls** (labelled "this screen's reads") |
| `text` | Notice bar, quiet and gap copy, the delta sentence |
| `button` | Pause · Brief · Shift · Hold · Acknowledge |
| `theme-switch` | Light / dark, `initial: "dark"`; the basemap follows |
| `window` | The ⚙ Shift dialog (modal, z ≥ 50) |
| `panel` (resizable) | The reading panel on every pane (starts 420–560 px, bounded) |
| App-shell `header` / `footer` | `header` holds **only the notice bar** (headerless kiosk — no title bar); `footer` is the feed bar |
| `animate` | `fade` between panes; `prefers-reduced-motion` turns it off |
| DataSource — `StreamDataSource` (poll) · `RestDataSource` · statistics | Every feed polls on its own cadence (§3); NWS and USGS are REST JSON; outage totals use `outStatistics` sums |
| Processing (`pointsWithin`) | Quakes and gauges clipped to the 58 county polygons (the CA bbox catches Nevada and Baja, T15) |
| Export / report | The shift brief PDF (§5.8) |
| `layer-panel` / `basemap` widgets | Not used — the cluster's Layers and Basemap drawers are the layer and basemap controls |
| `feature-info` | Not used — the identify popup is enough; a pinned panel would compete with the reading on a wall |
| `filter` / `query` / `date-filter` | Not used — nobody composes a query at a wall; the scope is fixed (California, since handover) |
| `carto` | Not used — the bar chart carries the one category reading |
| `gauge` | Not used — a radial % contained implies a target; containment is a number with its 209 date |
| `data-actions` | Not used — there is no selection workflow |
| `share` | Not used — the wall URL is the share; `?pane=&paused=&handover=` round-trips |
| `bookmarks` | Not used — each pane carries its own viewpoint |
| `splash` | Not used — a wall must never wait on a dismiss |
| `accordion` / `splitter` / `swipe` / `controller` | Not used — one reading per pane; no compare |
| `measure` · `draw` · `search` · `locate` · `print` tools, scale bar | Off — unattended, and no distance is read off the map (§2.4) |
| `status-bar` (coordinates) | Not used — nobody points at a wall; documented deviation from the house readout |
| Routing / isochrones | Not used — distance, not drive-time; the wall computes no distance at all |
| Time slider / `TimeSeries` | Not used — the wall keeps no history beyond the shift; replay is the operating picture's |
| Buffer / hexbin / hotspot / overlay / weighted overlay | Not used — exposure counting and prioritisation belong to the hazard analyzer and the mitigation planner |
| Atlas | Not used — one brief per shift, not a per-county book |
| `edit` · `updateRecord` · reporter · `upload` · `attachment` | Not used — read-only, no write-back by ruling; no register; no media |
| Arcade | Not used — every renderer is field-based |
| `@strata/auth-arcgis` / `feature-arcgis` | Not used — nothing is written |
| Ask (AI) | Off in this release; nothing depends on it |
| **i18n / bilingual** | **Deliberately not used: English-only product decision** |

### 2.8 New-widget blocks (§10.3) — each ships with its fallback

1. **`feed-bar`** — one chip per feed: dot + word + `fetched Nm ago · every Nm` + `record HH:MM`, tooltip with
   the citation; a summary *"11 of 14 green"*. Props `{ feeds: FeedState[] }`. Emits `clear` on a chip click
   (opens the feed's Layer information). `dataSource`: none (reads the feed registry). **Fallback:** a
   `flow-row` of `text` chips re-rendered on every poll (the vanilla build).
2. **`report-clock`** — the ICS 209 state chip (current · due · overdue · carried forward · final · no 209)
   with the rule it applied. Props `{ reportAt, status, percentContained, tz: "America/Los_Angeles" }`.
   **Fallback:** a `table` column whose text is the state word, tinted by token.
3. **`shift-delta`** — a KPI that knows its handover and its baseline (*"since 09:12 — wall started after
   handover"*). Props `{ handover, baselineAt, value, delta }`. **Fallback:** `kpi` with `delta` and a
   `deltaLabel` the app writes.
4. **`escalation-interrupt`** — evaluates the §2.6 triggers, queues keys, drives `navigate` + `message`,
   renders the card with Hold / Acknowledge, dwells, resumes. Emits `countChange`; honours `clear`.
   **Fallback:** `countChange → navigate { viewId: "escalation" }` + `message`, with the card as `text` +
   two `button`s (the vanilla build implements this app-locally).

## 3. Data sources

Fourteen feeds on the feed bar (eleven bound, three grey) plus one static reference layer. All bound feeds
are keyless with CORS for a browser origin, so **the app needs no proxy and `server.mjs` opens no sockets**.
Every feed is recorded in `.private/data_sources/data_sources_national.md` (national, CA-filtered) or
`.private/data_sources/data_sources_ca.md` (California). "OID" is what the service itself declares — never
assumed. Native spatial references vary; every query asks `outSR=4326`.

| # | Role (layer id) | Authority | URL | Fields bound | Time of record · vintage | Poll · measured cadence | Empty state | Traps |
|---|---|---|---|---|---|---|---|---|
| F1 | **Incidents** (`incidents`, `incidents-209`) — the 209 numbers | NIFC / WFIGS (downstream of IRWIN; national, filtered to CA) | `https://services3.arcgis.com/T4QMspbfLg3qTGWY/arcgis/rest/services/WFIGS_Incident_Locations_Current/FeatureServer/0` `where POOState='US-CA'` | `UniqueFireIdentifier` `IrwinID` `IncidentName` `IncidentTypeCategory` `POOCounty` `FireDiscoveryDateTime` `IncidentSize` `PercentContained` `TotalIncidentPersonnel` `ICS209ReportDateTime` `ICS209ReportStatus` `ModifiedOnDateTime_dt` · OID `OBJECTID` (published) · point · sr 4269 | feed: max `ModifiedOnDateTime_dt` (epoch ms UTC); record: `ICS209ReportDateTime` per incident | **5 min** · one data edit inside 28 min; CA 91 → 92 between 11:25Z and 12:45Z | HTTP 200 `features: []` | T1 T2 T3 T4 T5 |
| F2 | **Departed incidents** (no map layer) | NIFC / WFIGS | `…/WFIGS_Incident_Locations_YearToDate/FeatureServer/0` | as F1 + `ContainmentDateTime` `FireOutDateTime` · OID `OBJECTID` · sr 4269 | `ContainmentDateTime` / `FireOutDateTime` | **on demand** — only when an incident leaves F1 | as F1 | T6 T7 |
| F3 | **Perimeters** (`perimeters`) | CAL FIRE (FIRIS + WFIGS combined) | `https://services1.arcgis.com/jUJYIo9tSA7EHvfZ/arcgis/rest/services/CA_Perimeters_NIFC_FIRIS_public_view/FeatureServer/0` `where displayStatus='Active'` | `incident_name` `source` `area_acres` `poly_DateCurrent` `displayStatus` · OID `OBJECTID` · polygon · sr 4269 | `poly_DateCurrent` (epoch ms UTC); newest edit 13 h old at probe | **10 min** · event-driven (flights / IR missions) | HTTP 200 `features: []` | T8 |
| F4 | **NWS alerts** (`nws-alerts` — the list; no geometry) | National Weather Service (CAP 1.2) | `https://api.weather.gov/alerts/active?area=CA` · and for issued / upgraded / cancelled since handover `https://api.weather.gov/alerts?area=CA&limit=500` | `id` `event` `severity` `messageType` `sent` `effective` `expires` `ends` `areaDesc` `senderName` `references[]` `affectedZones[]` | `sent` (ISO with local offset) | **2 min** · collection regenerated ~10 min; CDN max-age 5 s | HTTP 200 `features: []` with `title` + `updated` | T9 T10 T11 |
| F5 | **Alert polygons** (`wwa`) | NWS (watch / warning / advisory MapServer) | `https://mapservices.weather.noaa.gov/eventdriven/rest/services/WWA/watch_warn_adv/MapServer/1` (CA by envelope) | `cap_id` `prod_type` `sig` `phenom` `issuance` `expiration` `idp_ingestdate` · **OID `objectid` (by field type — `objectIdField` absent)** · sr 3857 | `idp_ingestdate` (epoch ms UTC) | **2 min** · reload ~2 min with a 5–10 s blank | HTTP 200 `count 0`, `features: []` — **also returned mid-reload** | T12 T13 T14 |
| F6 | **Earthquakes** (`quakes`) | USGS (public domain) | `https://earthquake.usgs.gov/earthquakes/feed/v1.0/summary/all_day.geojson` | `id` (top level) `mag` `place` `time` `updated` `alert` `status` | `time` (epoch ms UTC); `metadata.generated` | **2 min** · regenerated every minute | HTTP 200 `features: []`, `count 0` | T15 |
| F7 | **River gauges** (`gauges`) | NWS (observed river stages) | `https://mapservices.weather.noaa.gov/eventdriven/rest/services/water/riv_gauges/MapServer/0` `where state='CA'` | `gaugelid` `location` `waterbody` `status` `observed` `units` `action` `flood` `moderate` `major` `obstime` `url` `idp_filedate` · **OID `objectid` (by field type)** · sr 4759 | `idp_filedate` (file); `obstime` (UTC string, no zone) | **10 min** · file ~19–20 min | HTTP 200 `features: []` | T16 |
| F8 | **Air quality** (`airnow`) | US EPA AirNow | `https://services.arcgis.com/cJ9YHowT8TU7DUyn/arcgis/rest/services/Air%20Now%20Current%20Monitor%20Data%20Public/FeatureServer/0` `where StateName='CA'` | `SiteName` `PM25_AQI` `PM25_AQI_LABEL` `Status` `ValidTime` `DataSource` · OID **`ObjectId`** · sr 3857 | `ValidTime` (observation hour, epoch ms UTC) | **15 min** · hourly observation, layer rewritten ~30 min | HTTP 200 `features: []` | T17 |
| F9 | **Outages** (`outage-incidents`, by county) | Cal OES (from the utilities) | `https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/Power_Outages_%28View%29/FeatureServer/0` and `/2` | `/0`: `UtilityCompany` `ImpactedCustomers` `County` `OutageStatus` `OutageType` `StartDate` `EstimatedRestoreDate` `IncidentId` · `/2`: `NAME` `Number_Impacted_Customers` `Number_Incidents` · OID `OBJECTID` · sr 3857 | `Last-Modified` / `editingInfo.lastEditDate`; `StartDate` | **5 min** · writes every **30 min** | HTTP 200 `features: []` | T18 |
| F10 | **Outage areas** (`outage-areas`) | Cal OES | `…/Power_Outages_%28View%29/FeatureServer/1` | as `/0` (polygon) | as F9 | **5 min** · 30 min | HTTP 200 `features: []` | T18 (PG&E only) |
| F11 | **Evacuation zones** (`evac`) | CAL FIRE statewide view (Zonehaven / Genasys zones; counties issue) | `https://services5.arcgis.com/bz1uwWPKUInZBK94/arcgis/rest/services/California_Combined_Statewide_Evacuation_Public_View/FeatureServer/0` | `zone_id` `zone_status` `county_name` `data_source_name` `url` `last_updated` · OID `OBJECTID` · sr 3857 | `last_updated` per zone | **5 min** · event-driven (unchanged 01:30Z → 12:45Z) | HTTP 200 `features: []` | T22 |
| F12 | **PSPS** — grey | Cal OES | `…/Statewide_PSPS_Active_Outage_Areas_%28Public%29/FeatureServer/0` (2021 fossil) · `…/Statewide_PSPS_Current_Active_Outage_Areas_%28Public%29/FeatureServer/0` (499 Token Required) | — | — | not polled | *"No PSPS data published (Cal OES PSPS layers: 2021 snapshot / token-gated)"* | T19 |
| F13 | **CAISO grid** — grey | California ISO | `https://www.caiso.com/outlook/current/fuelsource.csv` (no CORS; preflight 403) | — | — | not polled | *"Grid conditions not shown: CAISO publishes no CORS — needs a server proxy"* | T20 |
| F14 | **CHP CAD** — grey | California Highway Patrol | `https://media.chp.ca.gov/sa_xml/sa.xml` (unreachable from two vantages; payload unverified) | — | — | not polled | *"CHP incidents not shown: the CHP feed could not be verified (re-test from a US browser)"* | T21 |
| R1 | **Counties** (`counties`) — static reference, not on the feed bar | California Department of Technology (CA Geoportal) | `https://services.gis.ca.gov/arcgis/rest/services/Boundaries/CA_Counties/FeatureServer/0` | `County` `POLYGON_NM` `FIPS` · OID `OBJECTID` · polygon · sr 3857 · fetched once, `maxAllowableOffset=0.01` (65 KB) | static | once per session | — | T23 |

**Absent lanes, rendered with their citation.** Engines, crews, dozers, helicopters and aircraft by type —
*"not published: WFIGS carries total personnel only (`TotalIncidentPersonnel`, on 10 of 92 CA
incidents)"*. Outage areas outside PG&E — *"Cal OES publishes outage polygons for PG&E only; other
utilities appear as incident points"*. Evacuation issuer — *"County of <county_name> via
<data_source_name>"*, with the zone `url` as the link; seven counties do not feed the statewide view.

**Not bound, and why.** CAL FIRE incidents API (`incidents.fire.ca.gov` GeoJsonList) — keyless and live but
no CORS (needs a proxy); WFIGS F1 covers the same incidents. WFIGS perimeters — only 8 CA perimeters vs 60
Active in F3. Caltrans QuickMap CHP KML — no CORS, undocumented, attributes are HTML in CDATA (T21); never a
silent substitute for CHP. GDACS — capped at 100 global events, not a California lane.

## 4. Verify — commands and literal responses (2026-10-21)

Every request below was probed on **2026-10-21 between 10:55Z and 12:47Z** from a workstation with a
browser-shaped request (Python 3.12 `urllib`, Chrome User-Agent, `Origin: http://localhost:8041`); the curl
line is the same request for reproduction. **Responses are literal excerpts** — every line is verbatim; lines
not needed for a trap are left out, and `…` marks an elision inside the original output. Re-run all of them before building; if a count or a field
moved, the trap it guards is re-read before code is written.

### 4.1 F1 — WFIGS Incident Locations Current (California)

```bash
U=https://services3.arcgis.com/T4QMspbfLg3qTGWY/arcgis/rest/services/WFIGS_Incident_Locations_Current/FeatureServer/0
curl -s -H "Origin: http://localhost:8041" "$U?f=json"
curl -s "$U/query?where=POOState%3D%27US-CA%27&returnCountOnly=true&f=json"
curl -s "$U/query?where=POOState%3D%27US-CA%27&returnIdsOnly=true&f=json"
curl -s "$U/query?where=POOState%3D%27US-ZZ%27&f=json"                      # empty state
curl -si -X OPTIONS -H "Origin: http://localhost:8041" -H "Access-Control-Request-Method: GET" "$U/query?where=1%3D1&f=json"
```
```
-- identity
 "name": "Incidents",
 "objectIdField(published)": "OBJECTID",
 "OID-typed field": ["OBJECTID"],
 "geometryType": "esriGeometryPoint",
 "maxRecordCount": 2000,
 "capabilities": "Query,Extract",
 "sr": {"wkid": 4269, "latestWkid": 4269},
 "editingInfo": {"lastEditDate": "2026-10-21T10:32:15Z", "schemaLastEditDate": "2026-10-21T03:17:36Z", "dataLastEditDate": "2026-10-21T10:16:19Z"},
-- counts (where=1=1)              {"count": 432, "ids_len": 432, "ids_objectIdFieldName": "OBJECTID"}
-- counts (where=POOState='US-CA') {"count": 91,  "ids_len": 91,  "ids_objectIdFieldName": "OBJECTID"}
-- page size (resultRecordCount=5000, where=1=1)
{"ids_returned": 432, "features_returned": 432, "exceededTransferLimit": null}
-- group-by IncidentTypeCategory (CA)  [["WF", 71], ["RX", 20]]
-- POOState value form (top): ["US-CA", 91], ["US-OR", 50], ["US-WI", 43] … 31 groups
-- min/max FireDiscoveryDateTime (CA)  max 2026-10-21T09:31:20Z  min 2026-01-01T18:33:55Z
-- min/max ModifiedOnDateTime_dt (CA)  max 1792580055493 = 2026-10-21T10:54:15Z  min 2026-10-12T20:33:44Z
-- containment buckets (CA): PercentContained IS NULL 81 | <100 4 | =100 6 | FireOutDateTime NOT NULL 0 | ContainmentDateTime NOT NULL 0
-- extent outSR=4326 (CA)   {"xmin": -123.902, "ymin": 32.832, "xmax": -115.594, "ymax": 41.983}
-- CORS
 GET 200      Access-Control-Allow-Origin: *   Access-Control-Allow-Credentials: true   Vary: X-Esri-Authorization
 OPTIONS 200  Access-Control-Allow-Origin: *   Access-Control-Allow-Headers: Content-Type, Authorization, X-Esri-Authorization
-- empty-state where=POOState='US-ZZ'
{"objectIdFieldName": "OBJECTID", "uniqueIdField": {"name": "OBJECTID", "isSystemMaintained": true}, "globalIdFieldName": "GlobalID", "features": []}
```
Liveness, three reads 14 min apart:
```
10:57:20Z CA count 91  lastEditDate 10:32:15Z dataLastEditDate 10:16:19Z  max ModifiedOnDateTime_dt 10:54:15Z  CA body sha1 1765e0c80595  ALL sha1 7f8709341dc7
11:11:24Z CA count 91  lastEditDate 11:05:39Z dataLastEditDate 10:56:54Z  max ModifiedOnDateTime_dt 10:54:15Z  CA body sha1 1765e0c80595  ALL sha1 51e2f495a9be
11:25:26Z CA count 91  lastEditDate 11:05:39Z dataLastEditDate 10:56:54Z  max ModifiedOnDateTime_dt 10:54:15Z  CA body sha1 1765e0c80595  ALL sha1 51e2f495a9be
```
- **T1** The state filter is the ISO form `POOState='US-CA'`; native sr **4269** → `outSR=4326`.
- **T2** "Current" ≠ burning: 20 `RX` prescribed burns, 6 rows at 100 % contained, `PercentContained` NULL on
  81 (fires never reported on a 209), `ContainmentDateTime` 0/91. New-incident counts filter
  `IncidentTypeCategory='WF'`; RX is counted apart, never mixed.

### 4.2 F1 — the ICS 209 clock fields

```bash
curl -s "$U/query?where=POOState%3D%27US-CA%27+AND+ICS209ReportDateTime+IS+NOT+NULL&outFields=IncidentName,IncidentSize,PercentContained,TotalIncidentPersonnel,ICS209ReportDateTime,ICS209ReportStatus,POOCounty,ModifiedOnDateTime_dt&orderByFields=ICS209ReportDateTime+DESC&returnGeometry=false&f=json"
curl -s "$U/query?where=POOState%3D%27US-CA%27&groupByFieldsForStatistics=ICS209ReportStatus&outStatistics=%5B%7B%22statisticType%22%3A%22count%22%2C%22onStatisticField%22%3A%22ICS209ReportStatus%22%2C%22outStatisticFieldName%22%3A%22n%22%7D%5D&f=json"
```
```
### P2 · WFIGS Incident Locations Current — the ICS-209 clock fields  2026-10-21T12:45:05Z
 fields with '209' or used by the wall: ContainmentDateTime:Date, ControlDateTime:Date, IncidentSize:Double, FireDiscoveryDateTime:Date, FireOutDateTime:Date, ICS209ReportDateTime:Date, ICS209ReportForTimePeriodFrom:Date, ICS209ReportForTimePeriodTo:Date, ICS209ReportStatus:String, IncidentTypeCategory:String, IrwinID:String, PercentContained:Double, POOCounty:String, TotalIncidentPersonnel:Integer, UniqueFireIdentifier:String, ModifiedOnDateTime_dt:Date
 counts where "POOState='US-CA'": {'count': 92} | ids_len 92 ids_objectIdFieldName 'OBJECTID'
 populated (of 92): ContainmentDateTime 0 · ControlDateTime 0 · IncidentSize 41 · FireDiscoveryDateTime 92 · FireOutDateTime 0 · ICS209ReportDateTime 10 · ICS209ReportForTimePeriodFrom 10 · ICS209ReportForTimePeriodTo 10 · ICS209ReportStatus 10 · IncidentTypeCategory 92 · PercentContained 10 · TotalIncidentPersonnel 10 · UniqueFireIdentifier 92 · ModifiedOnDateTime_dt 92
 group-by ICS209ReportStatus: [('F', 6), ('U', 4), (None, 0)]
 group-by IncidentTypeCategory: [('WF', 72), ('RX', 20)]
 CA rows with a 209 (newest report first):
   {'IncidentName': 'BRYSON', 'IncidentSize': 146.2, 'PercentContained': 98, 'TotalIncidentPersonnel': 19, 'ICS209ReportDateTime': '2026-10-21T00:57:31Z', 'ICS209ReportStatus': 'U', 'POOCounty': 'Los Angeles', 'ModifiedOnDateTime_dt': '2026-10-21T00:57:31Z'}
   {'IncidentName': 'COOLEY', 'IncidentSize': 1365, 'PercentContained': 67, 'TotalIncidentPersonnel': 586, 'ICS209ReportDateTime': '2026-10-21T00:36:48Z', 'ICS209ReportStatus': 'U', 'POOCounty': 'Mendocino', 'ModifiedOnDateTime_dt': '2026-10-21T00:36:47Z'}
   {'IncidentName': 'NORTE', 'IncidentSize': 570, 'PercentContained': 92, 'TotalIncidentPersonnel': 239, 'ICS209ReportDateTime': '2026-10-21T00:18:40Z', 'ICS209ReportStatus': 'U', 'POOCounty': 'Orange', 'ModifiedOnDateTime_dt': '2026-10-21T00:18:40Z'}
   {'IncidentName': 'Timber', 'IncidentSize': 25350, 'PercentContained': 97, 'TotalIncidentPersonnel': 141, 'ICS209ReportDateTime': '2026-10-21T00:10:51Z', 'ICS209ReportStatus': 'U', 'POOCounty': 'Monterey', 'ModifiedOnDateTime_dt': '2026-10-21T00:10:50Z'}
   {'IncidentName': 'HENDERSON', 'IncidentSize': 3260, 'PercentContained': 100, 'TotalIncidentPersonnel': 251, 'ICS209ReportDateTime': '2026-10-20T00:08:21Z', 'ICS209ReportStatus': 'F', 'POOCounty': 'San Diego', 'ModifiedOnDateTime_dt': '2026-10-20T00:08:21Z'}
   {'IncidentName': 'CYRUS', 'IncidentSize': 543, 'PercentContained': 100, 'TotalIncidentPersonnel': 12, 'ICS209ReportDateTime': '2026-10-18T23:02:31Z', 'ICS209ReportStatus': 'F', 'POOCounty': 'Kern', 'ModifiedOnDateTime_dt': '2026-10-18T23:02:31Z'}
   {'IncidentName': 'DOME', 'IncidentSize': 6788, 'PercentContained': 100, 'TotalIncidentPersonnel': 235, 'ICS209ReportDateTime': '2026-10-18T00:11:17Z', 'ICS209ReportStatus': 'F', 'POOCounty': 'Mariposa', 'ModifiedOnDateTime_dt': '2026-10-18T00:11:17Z'}
   {'IncidentName': 'DANNY', 'IncidentSize': 150, 'PercentContained': 100, 'TotalIncidentPersonnel': 5, 'ICS209ReportDateTime': '2026-10-13T17:35:43Z', 'ICS209ReportStatus': 'F', 'POOCounty': 'Los Angeles', 'ModifiedOnDateTime_dt': '2026-10-13T17:35:43Z'}
   {'IncidentName': 'BOUQUET', 'IncidentSize': 1048, 'PercentContained': 100, 'TotalIncidentPersonnel': 46, 'ICS209ReportDateTime': '2026-10-13T01:59:16Z', 'ICS209ReportStatus': 'F', 'POOCounty': 'Los Angeles', 'ModifiedOnDateTime_dt': '2026-10-13T05:21:21Z'}
   {'IncidentName': 'NEURALIA', 'IncidentSize': 1196, 'PercentContained': 100, 'TotalIncidentPersonnel': 25, 'ICS209ReportDateTime': '2026-05-17T00:52:30Z', 'ICS209ReportStatus': 'F', 'POOCounty': 'Kern', 'ModifiedOnDateTime_dt': '2026-10-20T18:42:57Z'}
 empty-state POOState='US-ZZ' -> {"objectIdFieldName": "OBJECTID", "features": []}
```
- **T3** `ICS209ReportStatus` is one letter: `U` update · `F` final, on 10 of 92 (NULL on 82). All six `F` rows
  are at 100 %. **A final 209 has no next report due** — judged "daily by 1800", HENDERSON and NEURALIA
  would both read overdue; neither is.
- **T4** The four `U` reports landed 00:10–00:57Z = **17:10–17:57 PDT** — the 18:00 deadline is read on the
  Pacific clock. `ModifiedOnDateTime_dt` moves without a new 209 (NEURALIA: modified 2026-10-20, 209 dated
  2026-05-17) — the record clock reads `ICS209ReportDateTime` only.
- **T5** Personnel is the only posture number. The 97-field schema has no engine, crew, dozer, helicopter or
  aircraft field:
```
-- 97-field list contains no Engine/Crew/Dozer/Helicopter/Aircraft/Overhead field (TotalIncidentPersonnel is the only resource count)
```

### 4.3 F2 — WFIGS Year-to-Date (where an incident goes when it leaves "Current")

```bash
Y=https://services3.arcgis.com/T4QMspbfLg3qTGWY/arcgis/rest/services/WFIGS_Incident_Locations_YearToDate/FeatureServer/0
curl -s "$Y?f=json"
curl -s "$Y/query?where=POOState%3D%27US-CA%27&returnCountOnly=true&f=json"
curl -s -X POST "$Y/query" --data-urlencode "where=UniqueFireIdentifier IN ('…','…')" -d "outFields=IncidentName,IncidentSize,PercentContained,ContainmentDateTime,FireOutDateTime&returnGeometry=false&f=json"
```
```
### P3 · WFIGS Incident Locations Year-to-Date (where contained fires go)  2026-10-21T12:45:17Z
 name 'Incidents' | objectIdField(published) 'OBJECTID' | OID-typed ['OBJECTID']
 geometryType esriGeometryPoint | maxRecordCount 2000 | capabilities Query,Extract
 sr {'wkid': 4269, 'latestWkid': 4269} | editingInfo {'lastEditDate': 1792585877492, 'schemaLastEditDate': 1792585640904, 'dataLastEditDate': 1792585877492}
 counts where "POOState='US-CA'": {'count': 9324} | ids_len 9324 ids_objectIdFieldName 'OBJECTID'
 populated (of 9324): PercentContained 79 · ContainmentDateTime 4097 · ControlDateTime 3039 · FireOutDateTime 739 · ICS209ReportDateTime 81 · TotalIncidentPersonnel 72
 group-by IncidentTypeCategory: [('WF', 8805), ('RX', 516), ('CX', 3)]
 max ModifiedOnDateTime_dt 2026-10-21T12:06:22Z · min FireDiscoveryDateTime 2026-01-01T04:32:59Z
 newest contained/out CA fires >100 ac (left Current):
   {'IncidentName': 'PICO', 'IncidentSize': 173, 'PercentContained': None, 'ContainmentDateTime': '2026-10-07T01:28:00Z', 'FireOutDateTime': None, 'ICS209ReportDateTime': None, 'IrwinID': '{EC53A222-7963-481B-AB34-DB63ABB46C53}'}
   {'IncidentName': 'FLORISTON', 'IncidentSize': 622, 'PercentContained': 100, 'ContainmentDateTime': '2026-10-05T01:20:40Z', 'FireOutDateTime': None, 'ICS209ReportDateTime': '2026-09-25T00:02:15Z', 'IrwinID': '{80DC9935-6CE8-4B42-B4EC-2BA47CE13AA5}'}
   {'IncidentName': 'LUCAS', 'IncidentSize': 4128, 'PercentContained': 100, 'ContainmentDateTime': '2026-09-21T15:00:00Z', 'FireOutDateTime': None, 'ICS209ReportDateTime': '2026-09-21T00:48:04Z', 'IrwinID': '{0330E46B-236E-4706-8A32-04AC4A27AC1F}'}
 CORS GET 200 ACAO '*' | OPTIONS 200 ACAO '*'
join on UniqueFireIdentifier: 92 of 92 Current CA rows found in YTD
IrwinID IN-list chunks of 40: GET url len ~785 · statuses [200, 404] · found 12 of 92
IrwinID IN-list chunks of 10: GET url len ~275 · statuses [200] · found 92 of 92
GET IN-list of 30 GUIDs: url 1703 chars -> HTTP 200 {'count': 30}
GET IN-list of 40 GUIDs: url 2213 chars -> HTTP 404 b'<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">\r\n<html xml'
POST IN-list of 40 GUIDs -> HTTP 200 b'{"count":40}\r\n'
```
- **T6** YTD holds every Current CA incident (92/92 on `UniqueFireIdentifier`) and the year's departed ones
  (`ContainmentDateTime` on 4,097 of 9,324, vs 0 on Current). A baseline incident that leaves F1 is read
  here — never left to vanish.
- **T7** **A GET over ~2,048 characters answers HTTP 404 with an HTML page** — not 414, not an ArcGIS
  `{error}`. The first join reported 12/92 because the 404 chunks parsed as "no match". IN-lists go by
  **POST**; any non-JSON or HTML body is a failed poll, never an empty result.

### 4.4 F3 — CAL FIRE FIRIS + WFIGS combined perimeters

```bash
P=https://services1.arcgis.com/jUJYIo9tSA7EHvfZ/arcgis/rest/services/CA_Perimeters_NIFC_FIRIS_public_view/FeatureServer/0
curl -s "$P?f=json"; curl -s "$P/query?where=displayStatus%3D%27Active%27&returnCountOnly=true&f=json"
```
```
 "name": "FIRIS WFIGS ComboLayer", "objectIdField(published)": "OBJECTID", "OID-typed field": ["OBJECTID"],
 "geometryType": "esriGeometryPolygon", "maxRecordCount": 2000, "capabilities": "Query",
 "sr": {"wkid": 4269, "latestWkid": 4269}, "copyrightText": "",
 "editingInfo": {"lastEditDate": "2026-10-20T22:00:17Z", "schemaLastEditDate": "2026-10-19T15:24:43Z", "dataLastEditDate": "2026-10-20T22:00:17Z"},
 fields: OBJECTID GlobalID type source poly_DateCurrent mission incident_name incident_number area_acres description FireDiscoveryDate CreationDate EditDate displayStatus
-- counts {"count": 493, "ids_len": 493}   -- page size (5000) {"ids_returned": 493, "features_returned": 493, "exceededTransferLimit": null}
-- field population: "incident_name": "362/493", "area_acres": "490/493", "displayStatus": "493/493", "poly_DateCurrent": "484/493",
-- displayStatus [["Inactive", 433], ["Active", 60]]
-- CORS  GET 200 Access-Control-Allow-Origin: *  |  OPTIONS 200 Access-Control-Allow-Origin: *
-- empty-state where incident_name='zzzz_no_such_fire' → {"objectIdFieldName": "OBJECTID", …, "features": []}
-- newest rows: BLIND WFIGS Active 43 ac 1792533375684 · Willow WFIGS Active 0.03 · COOLEY "CAL FIRE INTEL FLIGHT DATA" Active 1364.9 (1792441560000)
   · COOLEY … 1155.96 (1792366200000) · COOLEY … 1036.76 · COOLEY … 731.42 · COOLEY … 557.48 · NORTE FIRIS Active 570.26 · NORTE FIRIS 465.39 …
```
```
### P4 · third liveness read of every wall feed  2026-10-21T12:45:25Z
 FIRIS combo Active: status 200 · count 60
```
- **T8** Every mapped version of a perimeter is kept (COOLEY ×5 as it grew 557 → 1,365 ac); 131 of 493 have no
  `incident_name`. Draw only `displayStatus='Active'` and only the newest `poly_DateCurrent` per
  (`incident_name`, `source`), else polygons stack. sr 4269 → `outSR=4326`.

### 4.5 F4 — NWS CAP alerts for California

```bash
curl -s -H "Origin: http://localhost:8041" "https://api.weather.gov/alerts/active?area=CA"
curl -s "https://api.weather.gov/alerts?area=CA&limit=500"
curl -s "https://api.weather.gov/alerts/active?area=GU"                     # empty state
```
```
GET https://api.weather.gov/alerts/active?area=CA 200 application/geo+json t= 1.04 Last-Modified: None Expires: Wed, 21 Oct 2026 10:55:47 GMT Cache-Control: public, max-age=5, s-maxage=5
features 6 updated: 2026-10-21T10:55:21+00:00 title: Current watches, warnings, and advisories for California
geometry: {'null': 6}
sample keys: ['@id', '@type', 'affectedZones', 'areaDesc', 'category', 'certainty', 'code', 'description', 'effective', 'ends', 'event', 'eventCode', 'expires', 'geocode', 'headline', 'id', 'instruction', 'language', 'messageType', 'note', 'onset', 'parameters', 'references', 'response', 'scope', 'sender', 'senderName', 'sent', 'severity', 'status', 'urgency', 'web']
messageType {'Update': 4, 'Alert': 2}
severity {'Moderate': 3, 'Severe': 3}
event {'Winter Weather Advisory': 2, 'Flood Watch': 3, 'Beach Hazards Statement': 1}
with references: 4
ends null: 0 onset null: 0
sent oldest/newest: ['2026-10-19T12:31:00-07:00'] ['2026-10-21T01:39:00-07:00']
sample: {"id": "urn:oid:2.49.0.1.840.0.fb98c9c05bc2ad5d0ad47e9fe1e9cb912bd8d82e.001.1", "sent": "2026-10-21T01:39:00-07:00", "effective": "2026-10-21T01:39:00-07:00", "onset": "2026-10-21T11:00:00-07:00", "expires": "2026-10-22T05:00:00-07:00", "ends": "2026-10-22T17:00:00-07:00", "messageType": "Update", "status": "Actual", "event": "Winter Weather Advisory", "severity": "Moderate", "areaDesc": "Mono"}
CORS GET 200 {'Access-Control-Allow-Origin': '*', 'Access-Control-Expose-Headers': 'X-Correlation-Id, X-Request-Id, X-Server-Id'}
CORS OPTIONS 200 {'Access-Control-Allow-Methods': 'GET', 'Access-Control-Allow-Headers': 'API-Key, User-Agent', 'Access-Control-Max-Age': '86400', 'Access-Control-Allow-Origin': '*'}
area GU 200 features 0
zone CAZ999 200 {'@context': {'@version': '1.1'}, 'type': 'FeatureCollection', 'features': [], 'title': 'Current watches, warnings, and advisories for CAZ999', 'updated': '2026-10-21T10:55:21+00:00'}
GET https://api.weather.gov/alerts?area=CA&limit=500 200 features 255 pagination: {'next': 'https://api.weather.gov/alerts?area%5B0%5D=CA&limit=500&cursor=eyJ0Ijox...'}
status {'Actual': 255} messageType {'Update': 180, 'Alert': 61, 'Cancel': 14}
sent range ['2026-10-14T06:09:00-07:00'] ['2026-10-21T01:39:00-07:00']
geometry {'null': 253, 'Polygon': 2}
cancel sample: {"sent": "2026-10-17T22:10:00-07:00", "expires": "2026-10-17T22:25:57-07:00", "ends": "2026-10-18T00:00:00-07:00", "messageType": "Cancel", "event": "High Wind Warning", "headline": "The High Wind Warning has been cancelled.", "description": "The High Wind Warning has been cancelled and is no longer in effect."}
page2 200 0 [] [] next: False
```
```
[t0] NWS CA active: status=200 n=6 updated=2026-10-21T11:05:19+00:00 newest sent=2026-10-21T01:39:00-07:00 idhash=7c39f92303 Expires=Wed, 21 Oct 2026 11:07:01 GMT Cache-Control=public, max-age=5, s-maxage=5
[t1] NWS CA active: status=200 n=6 updated=2026-10-21T11:15:20+00:00 newest sent=2026-10-21T01:39:00-07:00 idhash=7c39f92303 Expires=Wed, 21 Oct 2026 11:18:17 GMT Cache-Control=public, max-age=5, s-maxage=5
 NWS CA active: status 200 · n 6 updated 2026-10-21T12:45:20+00:00 events ['Beach Hazards Statement', 'Flood Watch', 'Winter Weather Advisory']
```
- **T9** Geometry is null on 6/6 active and 253/255 in 7 days. Alert polygons come from F5 by
  `cap_id` = alert `id`; an alert with none says *"zone alert — no polygon published"*.
- **T10** Times carry a **local offset** (`-07:00`); normalise to UTC before any comparison with handover.
- **T11** **Cancels are only on `/alerts`** (14 in 7 days), never on `/active`, where an alert simply
  vanishes; `/alerts` keeps **7 days** and paginates (`pagination.next` — followed until empty, or the list
  says *"capped, not complete"*). Send no custom header from the browser (a header triggers a preflight; the
  browser's own User-Agent is sent).

### 4.6 F5 — NWS watch / warning / advisory polygons

```bash
W=https://mapservices.weather.noaa.gov/eventdriven/rest/services/WWA/watch_warn_adv/MapServer/1
curl -s -H "Origin: http://localhost:8041" "$W?f=json"
curl -s "$W/query?where=1%3D1&returnCountOnly=true&f=json"
curl -s "$W/query?where=1%3D1&returnIdsOnly=true&f=json"
curl -s "$W/query?where=wfo%3D%27ZZZ%27&f=json"                              # empty state
```
```
/1 200 WatchesWarnings objectIdField: None geom esriGeometryPolygon maxRec 4000 caps Map,Query,Data sr {'wkid': 102100, 'latestWkid': 3857} editingInfo None
 OID-type fields: ['objectid']
 fields: [('objectid', 'OID'), ('prod_type', 'String'), ('msg_type', 'String'), ('phenom', 'String'), ('url', 'String'), ('expiration', 'String'), ('onset', 'String'), ('ends', 'String'), ('issuance', 'String'), ('event', 'String'), ('sig', 'String'), ('wfo', 'String'), ('idp_filedate', 'Date'), ('idp_ingestdate', 'Date'), ('cap_id', 'String'), ('shape', 'Geometry')]
 count {'count': 887} ids 887 oidFieldName(ids): objectid
 page5000 features 887 exceeded None err None
 empty where wfo='ZZZ' count: {'count': 0}
CORS GET 200 {'Access-Control-Allow-Origin': 'http://localhost:8041', 'Access-Control-Allow-Credentials': 'true'}
CORS OPTIONS 200 {'Access-Control-Allow-Origin': 'http://localhost:8041', 'Access-Control-Allow-Private-Network': 'true', 'Access-Control-Allow-Methods': 'GET,HEAD,POST,OPTIONS', 'Access-Control-Allow-Headers': 'Content-Type, X-Esri-Authorization, Authorization', 'Access-Control-Allow-Credentials': 'true'}
wfo groups: [(' ', 221), ('PAFC', 91), ('PAJK', 84), ('KAKQ', 71), ... ('KHNX', 19), ('KLOX', 15), ... ('KMTR', 3), ... ('KVEF', 1), ('KREV', 1)]
CA-ish WFO count (3-letter 'LOX','SGX',...) {'count': 0}
CA WFO (K-prefixed) count {'count': 37}
CA bbox intersect: 48
  {'prod_type': 'Winter Weather Advisory', 'wfo': 'KREV', 'issuance': '2026-10-21T01:39:00-07:00', 'expiration': '2026-10-22T05:00:00-07:00', 'cap_id': 'urn:oid:2.49.0.1.840.0.fb98c9c05bc2ad5d0ad47e9fe1e9cb912bd8d82e.001.1', 'msg_type': 'WSW'}
newest ingest: [{'idp_filedate': 1792580139000, 'idp_ingestdate': 1792580173000, 'issuance': '2026-10-21T03:45:00-07:00'}, ...]
```
The reload blank, measured (t1 mid-reload, then a 4-s loop for 240 s):
```
[t0] WWA /1: count=902 ETag(count)="9c5ea641" max idp_ingestdate=1792580782000 (2026-10-21T11:06:22Z) max idp_filedate=2026-10-21T11:05:50Z
[t1] WWA /1: count=0 ETag(count)="53cf146c" max idp_ingestdate=None (None) max idp_filedate=None
2026-10-21T11:18:36Z /0 s=200 count=1 ETag="53cf148b" max_ingest=11:18:10Z | /1 s=200 count=929 ETag="9c5eae9c" max_ingest=11:18:10Z | /1 CA bbox None
ANOMALY ('2026-10-21T11:22:13Z', 200, 0, 0, 'http://localhost:8041')
ANOMALY ('2026-10-21T11:22:18Z', 200, 0, 0, 'http://localhost:8041')
ANOMALY ('2026-10-21T11:24:12Z', 200, 0, 0, 'http://localhost:8041')
ANOMALY ('2026-10-21T11:24:18Z', 200, 0, 0, 'http://localhost:8041')
samples 44 count=0: 4 features=0: 4 non-int: 0 ACAO values Counter({'http://localhost:8041': 44})
count values Counter({929: 40, 0: 4})
 WWA /1: status 200 · count 944
```
- **T12** `objectIdField` is **absent**; the OID is the field typed OID, lowercase **`objectid`**, and every
  field is lowercase. Never `OBJECTID`.
- **T13** **The layer blanks for 5–10 s during its ~2-minute reload** — HTTP 200, CORS fine, `count 0`,
  indistinguishable from "no alerts" (4 of 44 reads). Keep last-good; accept an empty set only when a second
  read ≥ 15 s later agrees.
- **T14** `wfo` is 4-letter (`KLOX`) and 221 rows carry a single space; a 3-letter filter returns 0 silently.
  Filter by the California envelope (48 rows) and draw only polygons whose `cap_id` is in F4's California set.
  Times are strings with a local offset; `idp_ingestdate` is epoch ms UTC.

### 4.7 F6 — USGS earthquakes, past day

```bash
curl -si -H "Origin: http://localhost:8041" "https://earthquake.usgs.gov/earthquakes/feed/v1.0/summary/all_day.geojson" | head -20
curl -s "https://earthquake.usgs.gov/fdsnws/event/1/query?format=geojson&minlatitude=32.4&maxlatitude=42.1&minlongitude=-124.5&maxlongitude=-114&minmagnitude=7.5&starttime=2026-10-01"   # empty state
```
```
GET …/all_day.geojson  status=200 bytes=122772  Content-Type: application/json; charset=utf-8
  Access-Control-Allow-Origin: *  Access-Control-Allow-Methods: GET, OPTIONS  Access-Control-Allow-Headers: *  Access-Control-Max-Age: 86400
  Cache-Control: public, max-age=60  Last-Modified: Wed, 21 Oct 2026 11:00:11 GMT  Age: 48
  metadata {"generated": 1792580411000, "title": "USGS All Earthquakes, Past Day", "status": 200, "api": "2.7.0", "count": 172}
  features 172 ; CA-bbox(-124.5,32.4,-114.0,42.1) features 69 ; newest time 2026-10-21T10:43:17Z ; generated 2026-10-21T11:00:11Z
  sample {"type": "Feature", "properties": {"mag": 2.1, "place": "16 km ESE of Anza, CA", "time": 1792579397730, "updated": 1792580052130, "tz": null,
   "mmi": null, "alert": null, "status": "automatic", "tsunami": 0, "sig": 68, "net": "ci", "code": "41350015", … "title": "M 2.1 - 16 km ESE of Anza, CA"}, "geometry" …, "id": …}
  net (CA bbox) [('nc', 31), ('ci', 29), ('nn', 9)] ; CA mag max 2.51 ; alert non-null 0
empty-state GET …/fdsnws/event/1/query?format=geojson&minlatitude=32.4&maxlatitude=42.1&minlongitude=-124.5&maxlongitude=-114&minmagnitude=7.5&starttime=2026-10-01
  status=200 body {"type":"FeatureCollection","metadata":{…,"status":200,"api":"2.8.2","count":0},"features":[]}
```
```
10:57:20Z n 172 CA-bbox 69 generated 10:57:11Z max time 10:43:17Z sha1 c8aeea50966f
11:11:24Z n 168 CA-bbox 66 generated 11:11:11Z max time 10:43:17Z sha1 c8b745e0bdc9
11:25:26Z n 166 CA-bbox 64 generated 11:25:11Z max time 10:43:17Z sha1 b0a0935f5472
 USGS all_day: status 200 · n 162 CA-bbox 63 generated 2026-10-21T12:45:11Z CA max mag 2.51
```
- **T15** A **rolling 24-hour window**: 172 → 168 → 166 → 162 with no new event — rows age out. A falling count is
  never a change, never an escalation, never an "all clear". The CA bounding box catches Nevada (`nn` 9) and
  Baja — clip to the 58 county polygons (R1). `id` is top level; `time` is epoch ms UTC.

### 4.8 F7 — NWS river gauges (California)

```bash
G=https://mapservices.weather.noaa.gov/eventdriven/rest/services/water/riv_gauges/MapServer/0
curl -s "$G?f=json"; curl -s "$G/query?where=state%3D%27CA%27&returnCountOnly=true&f=json"
```
```
name: Observed River Stages | type: Feature Layer
objectIdField (literal): None | esriFieldTypeOID field(s): ['objectid']
geometryType: esriGeometryPoint | maxRecordCount: 10000
capabilities: Map,Query,Data
sr: 4759 | serviceItemId: None
fields (26): objectid:OID, gaugelid:String, status:String, location:String, waterbody:String, state:String, obstime:String, wfo:String, url:String, action:String, units:String, lowthresh:String, lowthreshu:String, secvalue:String, secunit:String, flood:String, moderate:String, major:String, observed:String, latitude:Double, longitude:Double, hdatum:String, pedts:String, idp_filedate:Date, idp_ingestdate:Date, shape:Geometry
count: 866 | ids length: 866 | ids objectIdFieldName: objectid
where state='CA' AND (latitude<32 OR latitude>42.1 OR longitude<-125 OR longitude>-114) -> 1
  [{'gaugelid': 'OCIC1', 'location': 'Coney Island', 'latitude': 0.0, 'longitude': 0.0}]
populated flood: 277 / 866
populated observed: 733 / 866
group-by status (5 values): [('not_defined', 424), ('no_flooding', 297), ('obs_not_current', 92), ('out_of_service', 51), ('action', 2)]
group-by units (3 values): [('ft', 719), ('', 133), ('kcfs', 14)]
newest obstime [{'attributes': {'obstime': '2026-10-21 10:20:00'}}]   oldest obstime [{'attributes': {'obstime': '2026-10-01 15:00:00'}}]
time idp_filedate newest: 1792579744000 2026-10-21T10:49:04+00:00
sample: {"objectid": 14, "gaugelid": "ABDC1", "status": "obs_not_current", "obstime": "N/A", "observed": "", ...}
CORS GET status 200 | Access-Control-Allow-Origin: http://localhost:8041 | ETag: "48936ba0"
CORS OPTIONS status 200 | Access-Control-Allow-Origin: http://localhost:8041 | Allow-Methods: GET,HEAD,POST,OPTIONS
--- t1 11:09:41Z
time idp_filedate newest: 1792580885000 2026-10-21T11:08:05+00:00
CORS GET ... ETag: "85f845d2"
--- t2
time idp_filedate newest: 1792582065000 2026-10-21T11:27:45+00:00
CORS GET ... ETag: "48936ba0"   <- same ETag as t0 although the data changed
 NWS riv_gauges CA: status 200 · n 866 max idp_filedate 2026-10-21T12:43:03Z
```
- **T16** `objectIdField` absent; OID is lowercase `objectid`. **Every value is a string** (`''` empty,
  `'N/A'` missing time) — cast before comparing; `obstime` is UTC without a zone. Flood stage is published
  on 277 of 866; `not_defined` on 424 — those draw hollow, never "no flooding". One gauge sits at (0, 0) —
  drop it before any fit. The ETag is **not** a change signal — poll on `idp_filedate`. sr 4759 → `outSR=4326`.

### 4.9 F8 — EPA AirNow current monitors (California)

```bash
A="https://services.arcgis.com/cJ9YHowT8TU7DUyn/arcgis/rest/services/Air%20Now%20Current%20Monitor%20Data%20Public/FeatureServer/0"
curl -s "$A?f=json"; curl -s "$A/query?where=StateName%3D%27CA%27&returnCountOnly=true&f=json"; curl -s "$A/query?where=StateName%3D%27California%27&returnCountOnly=true&f=json"
```
```
name: Air_Now_Current_Site_Data | type: Feature Layer
objectIdField (literal): 'ObjectId' | esriFieldTypeOID field(s): ['ObjectId']
geometryType: esriGeometryPoint | maxRecordCount: 10000 | capabilities: Query,Extract | sr: 3857
editingInfo.lastEditDate: 1792579608106 2026-10-21T10:46:48.106000+00:00
fields (40): AQSID:String, CountryCode:String, DataSource:String, ..., OZONE_AQI:Double, ..., PM25:Double, PM25_AQI:Double, PM25_AQI_LABEL:String, ..., PM_AQI:Double, ..., SiteName:String, StateName:String, Status:String, ValidTime:Date, ObjectId:OID, MonitorType:String
count: 338 | ids length: 338 | ids objectIdFieldName: ObjectId
populated PM25_AQI: 123 / 338
group-by PM25_AQI_LABEL (51 values): [('ND', 215), ('22', 7), ('0', 5), ('33', 5), ('57', 5), ...]
group-by Status (2 values): [('Active', 224), ('Inactive', 114)]
time ValidTime newest: 1792576800000 2026-10-21T10:00:00+00:00   oldest: 1792576800000 2026-10-21T10:00:00+00:00
where StateName='California' -> 0
CORS GET status 200 | Access-Control-Allow-Origin: * | Last-Modified: Wed, 21 Oct 2026 10:46:48 GMT | ETag: -1534529295
--- t2
editingInfo.lastEditDate: 1792581403209 2026-10-21T11:16:43.209000+00:00
time ValidTime newest: 1792580400000 2026-10-21T11:00:00+00:00
 AirNow CA: status 200 · n 338 max ValidTime 2026-10-21T12:00:00Z
```
- **T17** `StateName` is the two-letter code — `'California'` returns 0, silently. PM2.5 AQI on 123 of 338;
  `ND` (no data) on 215 → draw *"no data"*, never "good"; `*_SORT = -999` is a sentinel. OID is **`ObjectId`**.

### 4.10 F9 / F10 — Cal OES power outages (incidents `/0`, by county `/2`, areas `/1`)

```bash
O="https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/Power_Outages_%28View%29/FeatureServer"
curl -s "$O/0?f=json"; curl -s "$O/1?f=json"; curl -s "$O/2?f=json"
curl -s "$O/0/query?where=1%3D1&outStatistics=%5B%7B%22statisticType%22%3A%22sum%22%2C%22onStatisticField%22%3A%22ImpactedCustomers%22%2C%22outStatisticFieldName%22%3A%22cust%22%7D%5D&f=json"
```
```
/0 Power Outage Incidents
objectIdField (literal): 'OBJECTID' | geometryType: esriGeometryPoint | maxRecordCount: 2000 | sr: 3857
fields (13): OBJECTID:OID, UtilityCompany:String, StartDate:Date, EstimatedRestoreDate:Date, Cause:String, ImpactedCustomers:Integer, County:String, OutageStatus:String, OutageType:String, GlobalID:GlobalID, OutageTypeColor:String, OutageStatusColor:String, IncidentId:String
count: 65 | ids length: 65 | ids objectIdFieldName: OBJECTID
group-by UtilityCompany (4 values): [('PGE', 29), ('SCE', 24), ('SDGE', 10), ('SMUD', 2)]
group-by OutageType (4 values): [('Planned', 33), ('Not Planned', 30), ('Planned maintenance', 1), ('Unplanned', 1)]
where EstimatedRestoreDate < CURRENT_TIMESTAMP -> 16
CORS GET status 200 | Access-Control-Allow-Origin: * | Last-Modified: Wed, 21 Oct 2026 10:56:12 GMT | ETag: 846523331
/2 Power Outages by County   (where Number_Incidents>0)
fields (11): OBJECTID:OID, NAME:String, REGION_:Double, ADMREGION:String, MUTREGION:Double, Number_Impacted_Customers:Integer, Number_Incidents:Integer, Impacted_Customers_Planned:Integer, Impacted_Cutomers_Not_Planned:Integer, Shape__Area:Double, Shape__Length:Double
count: 24 | ids length: 24
name: Power Outage Areas | type: Feature Layer
objectIdField (literal): 'OBJECTID' | esriFieldTypeOID field(s): ['OBJECTID']
geometryType: esriGeometryPolygon | maxRecordCount: 2000
group-by UtilityCompany (1 values): [('PGE', 29)]
where EstimatedRestoreDate < CURRENT_TIMESTAMP -> 9
EMPTY-STATE where County='ALPINE_NONE' -> {"objectIdFieldName": "OBJECTID", ..., "features": []}
CORS GET status 200 | Access-Control-Allow-Origin: * | Last-Modified: Wed, 21 Oct 2026 10:56:12 GMT | ETag: -1231690368
--- t2
/0 editingInfo.lastEditDate: 1792581972941 2026-10-21T11:26:12.941000+00:00
/0 count: 62 | group-by UtilityCompany (4 values): [('PGE', 32), ('SCE', 19), ('SDGE', 9), ('SMUD', 2)]
 Cal OES outages /0: status 200 · incidents 51 customers out 2451 Last-Modified Wed, 21 Oct 2026 12:41:11 GMT
```
- **T18** Areas `/1` carry **PG&E only** (29/29) while incidents `/0` carry PGE / SCE / SDGE / SMUD — the
  statewide count comes from `/0`. `OutageType` has four spellings for two classes (Planned · Planned
  maintenance → planned; Not Planned · Unplanned → not planned). The `/2` field is misspelled
  **`Impacted_Cutomers_Not_Planned`** — bind it literally. 16 of 65 incidents are `Active` with a restore time
  already passed → *"restore time passed"*, never an ETR. Writes land every **30 min**; encode `%28View%29`.

### 4.11 F11 — evacuation zones (statewide view)

```bash
E=https://services5.arcgis.com/bz1uwWPKUInZBK94/arcgis/rest/services/California_Combined_Statewide_Evacuation_Public_View/FeatureServer/0
curl -s "$E?f=json"; curl -s "$E/query?where=1%3D1&returnCountOnly=true&f=json"
```
```
  layer 0 Zonehaven_Evacuation_Status_exp3 geom=esriGeometryPolygon oid(pub)=OBJECTID sr=3857 mrc=2000 cap=Query,ChangeTracking
    editingInfo {'lastEditDate': '2026-10-21T01:30:23Z', 'schemaLastEditDate': '2026-10-17T06:50:40Z', 'dataLastEditDate': '2026-10-21T01:30:23Z'}
    counts {'count': 9, 'ids_len': 9, 'ids_objectIdFieldName': 'OBJECTID'}
    fields zone_id zone_status zone_status_reason … county_name … data_source_name … url … (Genasys schema, same as A-11)
    max/min last_updated 2026-09-29T07:05:38Z / 2023-09-21T05:33:08Z
    grp zone_status {'groups': [('Evacuation Order', 8), ('Advisory', 1)]}   grp county_name {'groups': [('Tulare', 8), ('Kern', 1)]}
    CORS GET 200 * | OPTIONS 200 *
liveness 11:09:23Z count 9 lastEditDate 01:30:23Z sha1 a3fbb1f90547 ; 11:21:08Z identical
 Evac successor: status 200 · count 9
```
The Cal OES aggregation of the same zones (`…/CA_EVACUATIONS_CalOESHosted_view/FeatureServer/0`, not bound) describes its own rebuild:
```
-- item "California Evacuation Aggregation Layer", owner CalOESLaw_DM: "aggregated via FME every 5 minutes … fully updated every 5 minutes.
   During the update, there may be a brief period (10 sec) where the service is rebuilding and not all features are visible."
```
- **T22** Eight Tulare "Evacuation Order" zones were last updated **2023-09-21** and are still published as
  current — any order older than 30 days reads *"unverified — last updated <date>, check the county"*, and
  never counts as a change. No issuer field: *"County of <county_name> via <data_source_name>"* + `url`. The
  view is Zonehaven / Genasys zones only (seven counties do not feed it). The blank guard (§2.6) applies as a
  precaution: Cal OES's aggregation of the same zones documents a 10-second rebuild window with a partial set.

### 4.12 R1 — California counties

```bash
C=https://services.gis.ca.gov/arcgis/rest/services/Boundaries/CA_Counties/FeatureServer/0
curl -s -H "Origin: http://localhost:8041" "$C?f=json"
curl -s "$C/query?where=1%3D1&outFields=County,POLYGON_NM,FIPS&returnGeometry=true&outSR=4326&maxAllowableOffset=0.01&f=geojson"
```
```
### P1 · CA Geoportal Boundaries/CA_Counties  2026-10-21T12:44:56Z
 name 'CA_Counties' | objectIdField(published) 'OBJECTID' | OID-typed ['OBJECTID']
 geometryType esriGeometryPolygon | maxRecordCount 1000 | capabilities Query
 sr {'wkid': 102100, 'latestWkid': 3857} | editingInfo None
 fields (17): OBJECTID:OID, AREA_ID:Integer, NM_AREA_ID:Integer, POLYGON_NM:String, NM_LANGCD:String, POLY_NM_TR:String, TRANS_TYPE:String, FEAT_TYPE:String, DETAIL_CTY:String, FEAT_COD:Integer, COVERIND:String, CLAIMED_BY:String, CONTROL_BY:String, STATE_NM:String, County:String, FIPS:String, Population:Double
 counts where '1=1': {'count': 58} | ids_len 58 ids_objectIdFieldName 'OBJECTID'
 page (resultRecordCount=5000): 58 exceededTransferLimit None
 extent 4326 {"xmin": -124.40962000005564, "ymin": 32.534289999877586, "xmax": -114.13084000006587, "ymax": 42.00945999986801, "spatialReference": {"wkid": 4326, "latestWkid": 4326}}
 geojson generalised maxAllowableOffset=0.01: features 58 bytes 65160
 empty-state where 1=0 -> {"objectIdFieldName": "OBJECTID", "features": []}
 CORS GET 200 ACAO 'http://localhost:8041' | OPTIONS 200 ACAO 'http://localhost:8041'
CA_Counties County == POLYGON_NM on 58 of 58
WFIGS CA POOCounty distinct 28 · not in CA_Counties.County: []
WFIGS YTD CA POOCounty distinct 58 · not in County: []
```
- **T23** Two name columns, `County` and `POLYGON_NM`, equal on 58/58 — bind `County` and assert the equality;
  WFIGS `POOCounty` joins it exactly (no case folding, no " County" suffix). The by-area pane groups incidents
  by `POOCounty`, never by a spatial join, so a point on a county line cannot move between counties.

### 4.13 F12–F14 — the three grey lanes

```bash
curl -s "https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/Statewide_PSPS_Current_Active_Outage_Areas_%28Public%29/FeatureServer/0?f=json"
curl -si -H "Origin: http://localhost:8041" "https://www.caiso.com/outlook/current/fuelsource.csv" | head -8
curl -s -m 25 -o /dev/null -w "%{http_code} %{time_total}\n" "https://media.chp.ca.gov/sa_xml/sa.xml"
```
```
name: Statewide_PSPS_Active_Outage_Areas | type: Feature Layer
editingInfo.lastEditDate: 1618361414694 2021-04-14T00:50:14.694000+00:00
count: 1 | ids length: 1 | ids objectIdFieldName: OBJECTID
sample: {"UTILITY": "SCE", "OUTAGE_ID": "BIRCHIM", "COUNTY": "Inyo", "CITY": null, "SF_LOAD_TIMESTAMP": 1618365000000, "OBJECTID": 1, ...}
11:00:06Z caloes-psps-current GET 200 | Content-Type: application/json; charset=utf-8 | Access-Control-Allow-Origin: * | Cache-Control: no-cache
   body: {"error":{"code":499,"message":"Token Required","messageCode":"GWM_0003","details":["Token Required"]}}
11:32:06Z caloes-psps-current GET 200 | ... body: {"error":{"code":499,"message":"Token Required","messageCode":"GWM_0003","details":["Token Required"]}}
psps current: status=200 ACAO=* :: {"error":{"code":499,"message":"Token Required","messageCode":"GWM_0003","details":["Token Required"]}}
== fuelsource.csv 11:01:28Z
HTTP/1.1 200 OK
Content-Type: text/csv
Last-Modified: Wed, 21 Oct 2026 10:58:38 GMT
== OPTIONS fuelsource
HTTP/1.1 403 Forbidden   Server: caiso-content   X-Cache: Error from cloudfront
11:02:02Z https://media.chp.ca.gov/sa_xml/sa.xml   http=000 ip= t=21.042695  exit 28
11:03:05Z https://www.chp.ca.gov/                  http=200 ip=172.64.149.71 t=1.160300
WebFetch (second vantage): connect ECONNREFUSED 168.145.116.55:443
11:32:07Z chp-sa-xml GET EXC URLError(TimeoutError(10060, ...))
https://quickmap.dot.ca.gov/data/chp-only.kml http=200 size=98371
OPTIONS (Origin http://localhost:8041) -> HTTP/1.1 200 OK, no Access-Control-Allow-Origin; GET likewise no ACAO
```
- **T19** PSPS: the "Active" layer is a single 2021 row — never an active PSPS; the "Current" layer answers
  **HTTP 200 carrying `{"error":{"code":499}}`** (token required). A 200 is not success: the app checks the
  body. Grey, with its citation.
- **T20** CAISO: keyless and live, but **no `Access-Control-Allow-Origin`** and preflight 403 — a browser cannot
  read it. Grey; the old wall's "demo" fuel mix is not carried forward.
- **T21** CHP CAD: unreachable from two vantages (timeout; connection refused) while `www.chp.ca.gov`
  answers — payload unverified. QuickMap's CHP KML is live but has no CORS and is undocumented; it is
  **recorded, not substituted**. Grey, *"re-test from a US browser"*.

### 4.14 Every feed on its own clock — a third read 80 minutes later

```
### P4 · third liveness read of every wall feed  2026-10-21T12:45:25Z
 WFIGS CA: status 200 · n 92 max ModifiedOnDateTime_dt 2026-10-21T11:24:43Z
 FIRIS combo Active: status 200 · count 60
 NWS CA active: status 200 · n 6 updated 2026-10-21T12:45:20+00:00 events ['Beach Hazards Statement', 'Flood Watch', 'Winter Weather Advisory']
 WWA /1: status 200 · count 944
 USGS all_day: status 200 · n 162 CA-bbox 63 generated 2026-10-21T12:45:11Z CA max mag 2.51
 Cal OES outages /0: status 200 · incidents 51 customers out 2451 Last-Modified Wed, 21 Oct 2026 12:41:11 GMT
 NWS riv_gauges CA: status 200 · n 866 max idp_filedate 2026-10-21T12:43:03Z
 AirNow CA: status 200 · n 338 max ValidTime 2026-10-21T12:00:00Z
 Evac successor: status 200 · count 9
```
- **T24** Each feed moved on its own clock (WFIGS newest edit 80 min old; gauges 2 min; AirNow on the hour;
  evacuation unchanged for 11 h). One global "refreshed at" would be wrong for nine of nine — each dot carries
  its own fetch time, record time and cadence. `lastEditDate` is not a freshness signal where it ticks
  without a data change (WFIGS perimeters tick hourly) — the record time is read from the data field in §3.
- **T25** Every bound feed's empty state is **HTTP 200 with `features: []`** (or `count 0`) — the designed
  empty screens in §2.6 are keyed on that, and on nothing else. A non-200, a non-JSON body, an HTML page or an
  `{error}` object is a **failed poll** (last-good kept), never "empty".

## 5. Build steps — the house vanilla pattern

**Path: house vanilla pattern** (`strata/docs/guide/building-apps.md` §1) — MapLibre from a CDN, no bundler,
no npm dependencies, no keys, the standard map controls vendored. The `AppLayout` in §2.2 is the record for a
later React reconciliation; the rows of §2.5 marked *app-local* are why the vanilla build ships first. How to
write the three harnesses: the `strata-app-build` skill. **No write-back** is built or documented — by
ruling, this wall writes nothing anywhere.

### 5.0 Guided wizard — the answers that set the app's defaults

| # | Question | Options → **default** | Sets |
|---|---|---|---|
| 1 | Title and region | → **"Watch Wall — California"** | notice-bar title, statewide viewpoint, `POOState='US-CA'` |
| 2 | Shift handovers (Pacific) | 06:00 + 18:00 · 07:00 + 19:00 · custom → **06:00 + 18:00** | "since handover", baselines, brief title |
| 3 | Pane dwell | 15 · **20** · 30 s | the rotation interval; escalation dwell = 2 × |
| 4 | Panes `[multi]` | **overview · by area · weather & hydrology · resources · power** | which panes rotate (overview is always first) |
| 5 | Escalation thresholds | warning list (§2.6) · quake **M5.0** · growth **1,000 ac** · new evacuation orders **on** | the four triggers |
| 6 | Change-count quake magnitude | M2.5 · **M3.5** · M4.5 | the "earthquakes ≥ M" figure |
| 7 | Operating-picture link | URL template with `{UniqueFireIdentifier}` / `{IrwinID}` · **none** | the "Open in your operating picture ↗" link |
| 8 | Mode | **dark (wall)** · light (desk) | `theme.mode`, `theme-switch initial`, mount basemap |

Then echo: *"California · handovers 06:00 / 18:00 PDT · 5 panes at 20 s · escalate on {listed warnings, M5.0+,
+1,000 ac or containment falling, new evacuation orders} · quakes counted from M3.5 · dark"* — and build.

### 5.1 Prerequisites and vendoring (mandatory)

```bash
cd strata
pnpm install
pnpm -r build                                   # workspace packages resolve from dist/
pnpm test
pnpm --filter @strata/map-controls build
node packages/map-controls/scripts/vendor.mjs <path-to-this-recipe>/app
node packages/map-controls/scripts/check-drift.mjs <path-to-this-recipe>/app   # must print OK
```

### 5.2 Files

```
app/
  index.html        shell (notice · wall strip · reading panel · legend · feed bar · banner · ⚙ window), theme tokens, one inline module
  watch.mjs         the domain — DOM-free; every network call through an injectable net.fetch
  layers.mjs        the map spec as genuine ESRI Web Map JSON (drawingInfo + popupInfo per layer), palette, Esri→GeoJSON
  server.mjs        zero-dependency static server; opens no sockets; next free port; traversal guard
  map-controls/     VENDORED @strata/map-controls 1.0.4 (never edited)
  fixtures/         static JSON for the offline and browser suites (quiet shift, escalation, WWA blank, feed down)
  test-watch.mjs    LIVE suite — the traps of §4 inverted, the clocks, the delta arithmetic
  test-render.mjs   OFFLINE suite — node --check first, then the shipped module over fixtures, every gesture
  drive.mjs         BROWSER suite — real headless Chrome over CDP, map-controls conformance
  README.md         the record (building-apps.md §5)
```
No catalog file: the wall binds fourteen named feeds, not a library.

### 5.3 `watch.mjs` — the domain

1. **The feed registry** — one entry per §3 row: `id`, `label`, `url`, query (`where`, `outFields`,
   `outSR=4326`, `f=json` or `geojson`), `cadenceMs`, `recordTime(payload)`, `empty(payload)`, `guard`
   (`"blank"` for F5 and F11), `grey` + `citation` for F12–F14. Grey feeds are never fetched.
2. **The poller** — per feed, on its own interval; jitter ±10 %; `document.hidden` does not stop it (a wall
   tab may be backgrounded on a kiosk). A response is accepted only when it is HTTP 200, parses as JSON,
   carries no `error` object and carries `features` (or `count`) — otherwise it is a failure (T7, T19, T25)
   and `last-good` stands. Every success records `fetchedAt` and `recordAt`; every failure `failedAt` and the
   reason.
3. **The blank guard** (T13, T22) — for guarded feeds, a zero after non-zero sets `rechecking`, schedules a
   re-read 15 s later, and accepts the zero only if it repeats.
4. **The feed clock** — `dotState(feed, now)` → fresh · aging · stale · grey, per §2.6.
5. **The record clock** — `reportClock(incident, now)` → `{ state, rule, nextDue, missed }`, per §2.6, on
   `America/Los_Angeles` via `Intl.DateTimeFormat` (no hand-rolled DST arithmetic).
6. **The shift** — `handoverAt(now, handovers)`; `baseline` (first success at/after handover; kept in
   `localStorage` keyed by handover ISO, wrapped in try/catch; labelled local); `delta(state, baseline)` →
   the §2.6 counts; departures → one **POST** to F2 by `UniqueFireIdentifier` (T7).
7. **Normalisers** — F1/F2 newest-first; F3 newest `poly_DateCurrent` per (`incident_name`, `source`), Active
   only (T8); F4 offsets → UTC (T10), `/alerts` pagination followed (T11), upgrade detection through
   `references[]`; F5 `cap_id` join, lowercase fields, OID `objectid` (T12, T14); F6 clipped to the county
   polygons (T15); F7 string casts, `''`/`'N/A'` → null, (0,0) dropped (T16); F8 `ND` → no data (T17); F9
   `OutageType` 4 → 2, `/2` misspelt field bound literally, restore-time-passed (T18); F11 stale-order flag
   at 30 days (T22).
8. **Escalation** — `evaluate(state, baseline, settings)` → new keys only (once per key per shift),
   queued; a disappearance never escalates; a zero never escalates.
9. **The brief model** — `briefModel(state)` → every section of §5.8 as data, so the suites assert it.

### 5.4 `layers.mjs` — the map spec (ESRI Web Map JSON)

`operationalLayers`, top first: `adopted` / `flash` (overlays, `topLayers`) · `quakes` · `incidents` ·
`incidents-209` · `gauges` · `airnow` · `outage-incidents` · `perimeters` · `wwa` · `outage-areas` · `evac` ·
`counties`. Each layer's `drawingInfo` is a genuine ESRI renderer — `uniqueValue` on `IncidentTypeCategory` +
a contained class (`esriSMSCircle`, never `esriSMSPath`); `uniqueValue` on `sig` for `wwa`; `classBreaks` on
`mag`, on `PM25_AQI` (EPA bands), on `ImpactedCustomers`; `uniqueValue` on `status` for gauges and
`zone_status` for evacuation; polygon fills at alpha **40/255** — colours from §2.3. `popupInfo` per layer,
**only fields §4 showed**:

| Layer | Popup title | Fields (in order) |
|---|---|---|
| incidents / incidents-209 | `{IncidentName}` | `IncidentTypeCategory` · `POOCounty` · `IncidentSize` (ac) · `PercentContained` · `TotalIncidentPersonnel` · `ICS209ReportDateTime` (Pacific) · `ICS209ReportStatus` · `FireDiscoveryDateTime` · clock state · *"WFIGS — record of the incident's ICS 209; not this app's"* |
| perimeters | `{incident_name}` | `area_acres` · `source` · `poly_DateCurrent` · `displayStatus` |
| wwa | `{prod_type}` | `issuance` · `expiration` · `sig` · `cap_id` → the NWS alert's `senderName` and `headline` from F4 |
| quakes | `{title}` | `mag` · `place` (*"USGS's description"*) · `time` · `status` · `alert` |
| gauges | `{location}` | `waterbody` · `status` · `observed` `units` · `action` / `flood` / `moderate` / `major` · `obstime` (UTC) · `url` |
| airnow | `{SiteName}` | `PM25_AQI` · `PM25_AQI_LABEL` · `Status` · `ValidTime` · `DataSource` |
| outage-incidents | `{UtilityCompany}` | `ImpactedCustomers` · `County` · `OutageType` (normalised) · `StartDate` · `EstimatedRestoreDate` (or *"restore time passed"*) · `Cause` |
| outage-areas | `{UtilityCompany} outage area` | as above + *"Cal OES publishes outage areas for PG&E only"* |
| evac | `{zone_id}` | `zone_status` · `last_updated` (+ *"unverified"* past 30 days) · *"County of {county_name} via {data_source_name}"* · `url` |
| counties | `{County}` | changes since handover in this county |

Each layer also yields its `LayerDescriptor` for the controls (§2.4): `about.what / publisher / current /
coverage`, `services: [{ title, url }]`, `legend` HTML, `zoomTo()`.

### 5.5 `index.html` — the shell and the stage

1. The **notice bar** (§2.1 copy) — persistent, never overwritten by status; a fixture run adds the
   full-width *"FIXTURE DATA — test run, not live"* band beneath it.
2. **One map** (`preserveDrawingBuffer: true`, `transformRequest: basemapTransformRequest(catalog)`), then
   `mountMapControls(map, { container, catalog, layers, themeBasemaps: { light: "vt-gray", dark:
   "vt-gray-dark" }, recommendedExtras: ["usgs-topo", "usgs-hydro", "opentopomap"], initialBasemap: "vt-gray-dark", topLayers: ["flash",
   "adopted"], onRestyle, onFit, onToggleLegend, legendOpen, closePopup, keyboard: false })` — no `tools`, no
   `scale`. The map's first style is the catalog's `vt-gray-dark` (the package README: `initialStyle()`), never an
   authored OpenFreeMap style. `onRestyle`
   re-adds every source from last-good and calls `controls.applyLayerState()`; identify returns early while
   `controls.isBusy()`.
3. The **reading panel** — docked left, resizable (pointer and ←/→ on the grip, `Shift` for big steps), bounds
   per pane from §2.2; `map.resize()` after every size change.
4. The **wall strip**, the **legend** (bottom-right, per pane, interactive), the **feed bar** (footer).
5. Theme tokens from §2.3 on `:root` and `[data-theme="light"]`; the theme switch persists per viewer.
6. A global error handler that writes to the notice bar (never a confident dash); a favicon.

### 5.6 The rotation

`setInterval`-free: one scheduler advances `pane = (pane + 1) % panes.length` every dwell **unless held**
(§2.5: hover · drawer · popup · adopted row · isolated county · ⚙ open · paused by hand · held escalation),
and resumes 10 s after the last hold clears. Each step applies the pane's `mapState` (viewpoint via
`fitBounds` on the statewide extent with padding for the reading panel and feed bar, active layers via the
descriptors' `setVisible`), re-renders the reading from current state, updates the URL (`?pane=`) and the
strip. Phone: no auto-advance by default; swipe steps.

### 5.7 The escalation

On every successful poll, `evaluate()`. A new key → banner (`+N more`), strip *"⚠ N unacknowledged"*, the
escalation pane with the card (§2.1), `flyTo` the trigger, the danger frame, a flash ring. Dwell 2 × pane
dwell, then rotation resumes with the banner kept. **Hold** pins; **Acknowledge** clears that key's banner
and logs `{ key, at, action }` to session state labelled *"local — not shared"*. Esc never acknowledges.

### 5.8 The shift brief — PDF

**Brief** composes a print document from `briefModel()` and opens the browser's print dialog (*Save as
PDF*). Pages:
1. **Title** — *"Shift brief — California — since 06:00 PDT, as of 14:05 PDT"*.
2. **The delta** — the sentence and every count, each with its source and time of record.
3. **ICS 209 ledger** — every incident with a 209, all rows (no top-N), its clock state and rule.
4. **Warnings** — issued · upgraded · cancelled since handover; in force now (`N of N`).
5. **Earthquakes, power, evacuation** — since handover; PG&E-only and stale-order notes.
6. **Escalations** — fired, held, acknowledged, each *"on this screen — local, not shared"*.
7. **Feeds** — the 14 rows: state, time of record, time of fetch, cadence, citation for the grey three.
8. **Map** — a snapshot of the overview pane.

**Every page footer:** *"Situational awareness only — not a system of record. The ICS 209 of record is the
incident's (SIT-209); warnings are issued by NWS and IPAWS originators. Generated <time> from public feeds;
Hold / Acknowledge entries are local to this screen. No distances are computed."*

### 5.9 Fixture mode (tests only)

`?fixture=<name>` routes `net.fetch` to `fixtures/<name>/<feed>.json`; `server.mjs` serves them as static
files. Fixtures: `quiet` (every feed `features: []`), `escalation` (one Red Flag Warning issued after
handover, one M5.3 quake, one +1,200 ac growth), `wwa-blank` (non-zero, zero, non-zero), `feed-down` (F5
answering 503), `departed` (a baseline incident missing from F1, present in F2 contained). The band in §5.5.1
is always shown in fixture mode, and fixtures never load without the parameter.

### 5.10 Run

```bash
cd <path-to-this-recipe>/app
node test-watch.mjs         # live
node test-render.mjs        # offline — node --check first
node server.mjs &           # prints the port it found
node drive.mjs <port>       # browser — real headless Chrome over CDP
```

## 6. Verify the app

All three suites must be green; the handback states the three counts, the date, the run command, the honest
limits and anything unverified. **Never a partial pass reported as a pass.**

| Check | Pass | Suite |
|---|---|---|
| **First screen answers the question** — the overview opens with the shift delta, its handover and every figure's age visible without a click; screenshot | ☐ | drive |
| **Rotation** — five panes advance at the dwell, loop, apply each `mapState`; `?pane=` round-trips; ←/→ and Space work | ☐ | render + drive |
| **Holds** — hover, an open drawer, a popup, an adopted row, an isolated county and ⚙ each stop the advance; it resumes 10 s after the last clears; the strip names the reason | ☐ | render + drive |
| **Escalation** (`?fixture=escalation`) — banner, `+N more`, pane opens, map flies, dwell then resume with banner kept; Hold pins; Acknowledge clears and logs *"local — not shared"*; each key fires once per shift; Esc does not acknowledge | ☐ | render + drive |
| **Escalation pane never rotates in** — over a full loop with nothing fired, the escalation pane is never shown | ☐ | render |
| **No escalation on a drop** — quakes 172 → 162 and a WWA blank fire nothing | ☐ | render |
| **The record clock** — at a fixed `now`: BRYSON/COOLEY/NORTE/Timber current, the six `F` rows final, synthetic reports at due / overdue / carried-forward / 6+ missed read as such; DST boundary covered | ☐ | live (today's rows) + render |
| **The delta** — new WF since handover from `FireDiscoveryDateTime`; RX apart; issued / upgraded / cancelled from `/alerts`; baseline figures say *"since <time> (wall started after handover)"* when late | ☐ | render |
| **Departure** (`?fixture=departed`) — *"left Current — contained <time>"* via one POST to F2 | ☐ | render + live (POST of 40 ids → 200; GET > 2,048 chars → 404 HTML, asserted present) |
| **EM: freshness on screen** — every feed's dot shows fetch time, record time and cadence; the brief repeats them | ☐ | drive |
| **EM: a failed refresh keeps last-good** — block the WWA host in `drive.mjs` (`Fetch.enable` + fail the request): polygons stay drawn, dot goes aging → stale, nothing else changes | ☐ | drive |
| **EM: the blank guard** (`?fixture=wwa-blank`) — the zero is held as *"re-checking"* and the set stays drawn | ☐ | render |
| **EM: empty state renders** (`?fixture=quiet`) — *"Quiet since 06:00 — as of …"* and every §2.6 empty copy, on the map where the emptiness is | ☐ | render + drive |
| **EM: no feed here** — PSPS, CAISO, CHP grey with citation; posture-by-type absent with citation; PG&E-only note on the power pane; never a substitute | ☐ | render |
| **EM: local state labelled and exported** — Hold / Acknowledge say *"local — not shared"* on screen; the brief lists them with the same words; the brief opens | ☐ | render + drive |
| **EM: nothing seeded** — no record exists that a fixture or a feed did not supply; the fixture band shows whenever `?fixture=` is set and never otherwise | ☐ | render |
| **EM: no screen claims authority** — the notice bar is present on every pane and on the escalation pane; every brief page footer carries the not-of-record line | ☐ | render + drive |
| **EM: distance** — no distance is computed anywhere; the only distance text is USGS `place`, quoted | ☐ | render |
| **Never truncated** — every list `N of N`; `/alerts` pagination followed or *"capped, not complete"*; escalation queue `+N more` | ☐ | render |
| **Traps inverted on purpose** — T1, T3, T7, T9, T12, T13, T14, T15, T16, T17, T18, T19, T22, T23 each asserted *present* against the live service | ☐ | live |
| **Map controls on the map** — cluster in order; `runMapControlsConformance({ tools: {}, expect: { minLayers: 1, scale: false } })` green; `check-drift` OK; a screenshot of the open basemap gallery (Follow the theme · Recommended with `vt-gray`, `vt-gray-dark`, `usgs-topo`, `usgs-hydro`, `opentopomap` · More basemaps) in the handback | ☐ | drive |
| **No OpenFreeMap** — no request to it in the network log and none in `styleDelegateUrls(map.getStyle())`; mount basemap is `vt-gray-dark` | ☐ | drive |
| **Theme** — light ↔ dark flips UI and swaps `vt-gray-dark` ↔ `vt-gray`; an explicit pick outranks the theme; contrast re-measured in the browser ≥ 4.5:1 for every token in both modes; data symbols visible on both grounds (two screenshots) | ☐ | drive |
| **Chrome geometry** — the reading panel, strip, legend and feed bar never cover the cluster, the open drawer or the attribution; the drawer opens beside the cluster; resizing the reading panel changes the map's box | ☐ | drive |
| **Esc order** — popup → drawer → county isolate → adopted row, one per press; never the escalation | ☐ | drive |
| **Phone** — at 390 px: one pane, swipe, auto-rotate off, the feed chip, the notice bar visible | ☐ | drive |
| **A full shift unattended** — a 30-minute accelerated run (dwell 2 s, cadences ÷ 10, fixtures) leaves no growing listeners, sources or DOM; memory flat within 10 % | ☐ | drive |
| **Server** — next free port; traversal guard against encoded payloads; opens no sockets (imports only `fs`/`http`/`path`/`url`; no `fetch(`) | ☐ | render |

**Judged, not asserted** (say so in the handback): legibility at 15 ft on a 4K panel; whether the
thresholds suit a given watch centre; the Pacific reading of "by 1800 hours PST" (§2.6) against how a
given geographic area enforces it.

## 7. Harvest — gaps into `strata/docs/troubleshooting.md`

**Harvested now** (data traps verified by this recipe's probes, 2026-10-21; added to
`strata/docs/troubleshooting.md` and the help site regenerated):
1. §2 — *A GET over ~2,048 characters answers HTTP 404 with an HTML page, and a join silently reads it as "no
   match"* (T7).
2. §2 — *A feed that blanks during its own reload is indistinguishable from "nothing here"* (T13).
3. §2 — *A rolling-window feed's count falls with no event ending* (T15).
4. §3 — *"Current" layers drop the incidents that just finished, and a one-letter status means "final"* (T3,
   T6).
5. §3 — *The feed being up does not mean the number is current: a record has its own reporting clock* (T4,
   T24).

**For the build to harvest** (library gaps this design works around; log them with the build's evidence):
- `views` `autoPlay` has no pause / resume input — a hover, a drawer, a popup or an adopted row cannot hold
  the rotation declaratively, and nothing can make one view interrupt-only (the escalation pane must never
  rotate in). Proposal: `autoPlay.pauseOn` + `views[].rotate: false`.
- `navigate { viewId }` is unreachable through `<StrataApp>`'s `onNavigate`; `countChange → navigate` is the
  escalation loop.
- `timer → refresh` mounts no `TimerSource`; `button` emits no `buttonClick`; `export` has no dispatcher —
  all four are app-local here.
- New-widget candidates (§2.8): `feed-bar`, `report-clock`, `shift-delta`, `escalation-interrupt`.
- Template candidate: **"watch-wall"** — serialize to `strata/templates/` when a second recipe uses it.

## 8. Sources

**Standards and published rules** (read 2026-10-21; quoted in §1): FEMA NIMS ICS Forms — ICS 209 Incident
Status Summary (training.fema.gov) · NWCG ICS-209 User Guide 2023 (nifc.gov) · 2026 California Interagency
Standards for Resource Mobilization, Chapter 60 (gacc.nifc.gov) · NIFC national mobilization guide, June 2026
errata · NICC "Understanding the IMSR – 2026" and the IMSR of 20 Oct 2026 (nifc.gov) · NIMS doctrine, Third
Edition, October 2017 (fema.gov) · WFIGS "Current Wildland Fire Incident Locations" item description (NIFC) ·
Cal OES State Warning Center (caloes.ca.gov).

**Market** (product pages read 2026-10-21; §1): Esri Emergency Management Operations and ArcGIS Dashboards ·
Juvare WebEOC · Intterra · Veoci · Grafana playlists and kiosk · Microsoft Power BI automatic page refresh ·
Everbridge Visual Command Center · Dataminr First Alert and Pulse · Samdesk · Watch Duty · Perimeter ·
Genasys Protect · CAL FIRE incidents · Hazardscape. *Esri, ArcGIS and the other marks are used nominatively;
strata-app-builder is not affiliated with or endorsed by them.*

**Data** (probed 2026-10-21, §4; recorded in `.private/data_sources/data_sources_national.md` and
`.private/data_sources/data_sources_ca.md`): NIFC / WFIGS Incident Locations Current and Year-to-Date ·
CAL FIRE FIRIS + WFIGS combined perimeters · NWS `api.weather.gov` CAP alerts · NWS WWA MapServer · USGS
earthquake summary feeds · NWS river gauges · EPA AirNow · Cal OES Power Outages (View) `/0` `/1` `/2` · CAL FIRE
statewide evacuation zones (services5) · CA Geoportal `CA_Counties` · Cal OES PSPS layers (gated / frozen) ·
CAISO Today's Outlook (no CORS) · CHP CAD `sa.xml` (unreachable) · Caltrans QuickMap CHP KML (recorded, not
used).

**Build references:** `recipes/README.md` (the recipe contract) · `recipes/COMPONENT-MANIFEST.md` §2–§4, §3b,
§6b–§6c, §10 · `strata/docs/guide/app-design.md` · `strata/docs/guide/building-apps.md` ·
`strata/docs/guide/map-controls.md` · `strata/packages/map-controls/README.md` · `strata/docs/troubleshooting.md`
(§2, §3, §5, §7, §8) · the `strata-app-build` skill.
