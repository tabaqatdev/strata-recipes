# Recipe — Lifelines (Critical Infrastructure · FEMA Community Lifelines board, California)

**Template: `open-design`** — "lifeline-board". A board for the infrastructure branch of a California EOC:
the **eight FEMA Community Lifelines as a ledger** of their 30 fixed components, each colour **suggested
only where a live, keyless feed measures an impact**, **recommended by a person** (held locally, labelled
*local — not shared*), and shown beside **the evidence and its age**; a map that joins the **Cal OES power
outage feed to the lifeline assets** inside it; a **cascade lens** that lists what an outage area touches
next, labelled heuristic; and a **lifeline status briefing** shaped like the Senior Leadership Brief's
Tier I / Tier II grid. Built on the house vanilla pattern (`strata/docs/guide/building-apps.md` §1).

> **Scope (honest).** One component in thirty — **Energy · Power Grid** — can carry a suggested colour
> today, from the Cal OES outage incidents (four utilities: PG&E, SCE, SDG&E, SMUD). Outage **areas** are
> published for **PG&E only**, so asset exposure is PG&E-territory only, and says so. The other 29
> components are **grey — needs report**, each with the reason no keyless feed exists (§3.2). Hospitals
> come from the HCAI facility listing (the Cal OES hospital layer and the old HIFLD mirror are gone);
> substations, PSPS areas, CAISO grid condition and fuel stations are **gated** and shown as gated. The
> cascade is **geographic co-location, never topology** — every downstream item says *"inferred — validate
> with the utility"*. Nothing is seeded. Recommendations live in this browser until exported.

---

## 1. Study — what a lifeline colour is, who fills it in, and who already sells the board (research 2026-10-21)

**The one business question.**

> *Which of the eight Community Lifelines is degraded here, on what evidence, and has a person confirmed
> the colour?*

**The decision it drives.** **The lifeline status the infrastructure branch recommends for this
operational period, and which lifeline lead is tasked.** The board puts each lifeline's evidence, and
the age of that evidence, next to a colour. A person sets the colour. Leadership validates it in the
EOC's own system. The app never decides a colour, never validates one, and never tasks anyone itself.
It shows which lifelines have evidence behind their colour and which are grey because nobody has
reported.

**The standard that governs it, read from the documents (2026-10-21).** The published standard is *FEMA
Community Lifelines · HIFLD sectors*. I read the toolkit, the guide it supersedes in part, FEMA's
lifelines page, the reporting form it is not on, and the dependency and sector documents that sit
beside it (FEMA PDFs extracted to text and quoted).

- **The FEMA Community Lifelines Implementation Toolkit, Version 2.1, July 2023** (fema.gov; still
  the current version on the toolkit page, last updated 18 February 2025):
  - **There are eight lifelines.** The 2.1 changes include "Adding an eighth lifeline focused on 'Water
    Systems'" and "Renaming the 'Food, Water, Shelter' lifeline to 'Food, Hydration, Shelter'" (slide 5).
  - **30 fixed components** (slide 13 lists five, four, five, two, five, five, two and two), for example Energy = Power Grid · Fuel; Water Systems = Potable
    Water Infrastructure · Wastewater Management; Health and Medical = Medical Care · Public Health ·
    Patient Movement · Medical Supply Chain · Fatality Management. "Lifelines and components are fixed,
    but the subcomponents may be adjusted as necessary" (slide 11).
  - **The colours mean impact, not progress.** Slide 25: **Grey** — "the extent of disruption and
    impacts to lifeline services is unknown"; **Red** — "Significant Impact"; **Yellow** — "Moderate
    Impact … disruptions or limitations to the delivery of normal, pre-incident services", including
    restoration "through temporary means"; **Green** — "Minimal Impact … functioning at pre-incident
    levels, with only minor disruptions or limitations"; **Blue** — "Administrative … does not indicate
    an operational status". The 2.1 revision moved the scheme "to focus on community impact reporting,
    rather than progress toward reaching stabilization targets" (slide 5). The 2019 stabilization
    meanings are superseded.
  - **The colour is a dated judgement against a baseline.** "A color designation represents a snapshot
    in time for that response operational period … The baseline … is how the lifeline itself functions
    in pre-incident conditions" (slide 26).
  - **People set it, and leadership validates it.** "Assessing and reporting on lifeline conditions is
    recommended by Situation Unit and validated by leadership" (slide 32).
  - **Components roll up.** A "component-level assessment is required to determine the condition of
    each lifeline". It "is informed by situational awareness reports, impact assessments, and conversing
    with partners" (slides 13, 22).
  - **Each assessment has six parts**: Component · Status · Impacts · Actions · Limiting Factors ·
    Estimated Time to Status Change (slide 23). **The products are the Senior Leadership Brief.** Tier I
    gives "high level status, impacts, actions … or limiting factors for each lifeline". Tier II adds "an
    anticipated timeline to re-establish each lifeline component". Tier III's information collection
    names "Geographic Information System (GIS) products" (slide 31).
  - **The nearest thing to a data standard is a list of planning factors** (slide 48): "# of households
    w/o power on H+1", "#/% of gas stations w/o power or out of fuel", "# of households w/o potable
    water on H+1", "#/% of water systems with at least moderate damage". Each is a measured impact, not
    an exposure.
  - **There is no trend indicator** in the toolkit. The templates are slide, document and spreadsheet
    files; FEMA ships no dashboard.
- **The Incident Stabilization Guide, November 2019 (Operational Draft, "for developmental purposes
  only")**: "response leadership … determines the status of the lifelines and components" (p. 13), and
  statuses "should be determined collaboratively and continually assessed" (p. 14). At regional and
  national level, "The SLB Tiers I and II will be used in place of the … ICS Form 209a" (p. D-5).
- **FEMA's lifelines page, "2024 Community Lifelines Doctrine Update"** (fema.gov, last updated 8 March
  2024, read 2026-10-21). FEMA asks the question this product answers: *"What are the standard impact
  data and data sources for each lifeline component that SLTTs may use to assess the condition of
  community lifelines during an incident?"* It also asks how colour classification can be refined "to
  simplify how lifeline status is identified and communicated". It estimated a launch of the updates
  for "January 2025". **The page and the toolkit are unchanged since then**, so the question is still
  open in FEMA's own doctrine.
- **The ICS 209 (v3)** carries no lifeline block. Block 30 asks for "critical infrastructure or key
  resources damaged/destroyed/impacted … and any known cascading impacts". The SLB, not the 209, is
  the lifeline report.
- **"HIFLD sectors"**, which the published line pairs with the lifelines:
  - **NSM-22 (April 2024)** "identifies 16 critical infrastructure sectors" and "rescinds and replaces
    Presidential Policy Directive 21". Executive Order 14239 (March 2025, §3(b)) orders a review of
    NSM-22; no rescission was found. **Neither the toolkit nor the guide maps the 16 sectors to the
    eight lifelines**, so any crosswalk the app shows is its own and labelled as such.
  - **HIFLD Open no longer exists.** The Homeland Security Digital Library says "In August 2025, HIFLD
    Open … was shut down", with an archive preserved there; the FGDC says "The HIFLD Open part of the
    program has been decommissioned". DHS now describes only HIFLD Secure (account and data-use
    agreement). "HIFLD sectors" survives as a **classification**. It is not a live source, and the app
    binds the original owners' layers.
- **CISA's Infrastructure Dependency Primer**: dependencies "can be physical, geographic, cyber, or
  logical"; "one-directional or bi-directional (also known as interdependencies), upstream or
  downstream". These are the edge types the cascade uses. (Rinaldi, Peerenboom and Kelly, IEEE Control
  Systems, December 2001 — citation confirmed by DOI; the paper itself was not read, so nothing rests
  on it.)

**Not read, and so not cited:** the National Response Framework, 4th edition (the toolkit says it
"formalizes the community lifelines construct"); the full FEMA Review Council report of May 2026 (its
advisory does not mention lifelines); the original DHS notice retiring HIFLD Open.

**What the standard does to this product.**

1. **A feed can only suggest. A person recommends, and leadership validates elsewhere.** The doctrine
   has the Situation Unit recommend and leadership validate. So the app's "confirm" is the infrastructure
   branch's **recommendation, held locally**. Validation happens in the EOC's system of record, and the
   app says so.
2. **A suggestion must be a measured impact against a pre-incident baseline**, the way slide 48's
   planning factors are ("households without power"). **An asset inside an outage area is exposure, not
   impact**: a hospital inside an outage polygon may be on backup power. Exposure is **evidence under a
   component**. It never sets a colour by itself.
3. **Suggestions are made per component, and most components have no feed.** That is what the doctrine's
   own **Grey — Unknown** is for. It is not a failure state. The lifeline's colour rolls up from
   components a person has assessed.
4. **Green is a claim, not a default.** Green means "functioning at pre-incident levels". The app may
   suggest it only where a feed covers the whole jurisdiction for that component and reads normal. An
   absence of reports is grey.
5. **Every colour is a snapshot of one operational period**, so every suggestion carries its record
   time, fetch time and cadence. Every recommendation carries who, when, and which period.
6. **The cascade is the doctrine's "interdependencies" made visible, typed by CISA's four kinds.** Real
   topology (feeder to facility) is gated, so every edge is labelled heuristic.

**The market, read from the products' own pages (2026-10-21; "not stated" means the pages read do not
say).** The test is five things: **(a)** eight lifelines with the toolkit's colours · **(b)** the colour
*suggested from live data* and then set by a person · **(c)** the evidence and its age shown with the
colour · **(d)** live outages joined to lifeline assets · **(e)** dependencies or cascades.

*Lifeline status tools — what the infrastructure branch already uses.*
- **DHS S&T / G&H International — Community Lifeline Status System (CLSS)** (cusec.org/clss; DHS S&T
  news, March 2025; CLSS newsletters September 2024 and May 2025):
  - **The closest rival, and free.** It is "still available at no cost to all government agencies",
    runs on the agency's own ArcGIS Online, and counts Maryland and Virginia as first deployments.
  - (a) yes: "Weighted indicators score each component", which emergency managers customise to judge
    "minimal, moderate, or significant impacts". (b) **the colour is scored from human assessments**;
    no page read names a live feed behind it. (c) no data age shown on the pages read. The DHS fact sheet
    reportedly promises "relevant evidence supporting the status selection", but it would not open, so
    that is not cited. (d) not described. (e) not mentioned.
  - **Its future is uncertain.** The May 2025 newsletter says "continued federal funding is a
    possibility but has not yet been guaranteed". No later status was found.
- **Esri — Emergency Management Operations** (doc.arcgis.com, the solution's introduction and use
  pages; Eau Claire County story on esri.com):
  - The "Community Lifelines Editor" is "An ArcGIS Survey123 form used by operations staff to
    communicate disruptions to critical services and plans to restore them". It feeds "Lifeline
    Conditions" and "Past Conditions" tabs on the Incident Status Dashboard.
  - (a) yes, colour values not listed · (b) **typed by a person** · (c) history only · (d) none: Eau
    Claire mapped shelters and infrastructure by hand in a power-outage exercise · (e) no.
  - A free template on ArcGIS Online. **It is the stack the buyer may already own, and this app runs
    beside it.**
- **Juvare WebEOC — "Situation Report with Community Lifelines" premium board** (docs.juvare.com board
  list): lists the lifelines as "Safety and Security, Food, Water, Shelter, Health, Energy,
  Communications, and Transportation", with "customizable status labels". That is **the pre-2023 seven,
  with no Water Systems lifeline**. Components are "assigned to one or more positions", so status is
  typed. A separately licensed board. (c), (d), (e) not described. **WebEOC is the system of record most
  EOC buyers already own.**
- **D4H — FEMA Community Lifelines Extension Pack** (d4h.com): "covers all seven FEMA Community
  Lifelines", again **the pre-2023 set**, with "color-coded statuses". You "update the condition and
  functionality of each lifeline component" by hand and may geotag components. (d), (e) no.
- **Veoci** (its January 2022 blog) explains the framework. **No lifeline product was found.**
- **FEMA RAPT** (fema.gov/rapt): "more than 100 preloaded layers" of population, infrastructure and
  hazards. No lifeline status, no live outages. It is free, and it is what the planner already opens.

*Outage and asset fusion — the live half.*
- **Juvare + PowerOutage.com** (partnership announced 2 December 2025; Juvare's partner page as read by
  the research agent; Juvare's own page now refuses direct fetches): outage data inside WebEOC, to
  "Overlay outage information with other WebEOC data, such as critical facilities". It alerts on "impact
  thresholds (e.g., number or % of customers affected) or proximity thresholds". **(d) yes — this is now
  an incumbent outage-and-facility overlay for an EOC.** It is paid, needs WebEOC, and colours no
  lifeline. (e) no.
- **PowerOutage.us** (poweroutage.us products and use-our-data pages): "96% US Coverage", a live
  outage API "refreshed every 10 minutes … plus precision GeoJSON shapes". "Free access for utilities
  and emergency management departments" to the dashboard; the API is an enterprise sale. You can "Look
  up outages by GPS coordinate, county, utility service territory, or polygon", and "There's no
  predictive modeling here". The join is the buyer's to build.
- **DOE EAGLE-I and ORNL ODIN** (ODIN's February 2026 webinar deck; EAGLE-I's descriptor in *Scientific
  Data*, 2024, seen in search only): county outages at 15-minute intervals for federal, state and local
  responders, **by account**. ODIN is "an interoperability standard", "Near-Real-Time - Updates every
  5-15 minutes", by subscription request. **Government-gated, not keyless.**
- **Watch Duty** (its California power-outage layer post) shows statewide outage information in a free
  public app. No facility join, no API.
- **Utility public-safety partner portals** (PG&E, SCE; search only — the hosts would not resolve)
  give PSPS maps and critical-facility customer lists to authorised partners. **Gated.**

*Dependency and cascade models — who has the topology.*
- **CISA Gateway Dependency Tool and MapView** (CISA fact sheets, 2021 and 2024): facilities "can have
  their upstream and downstream dependencies displayed along with simulating a compromise of a
  facility and viewing the cascading impacts over time". Service-provider territories are "only
  available to Federal/Federal Contractor Dependency Analysts and PSAs". **A real cascade model, gated,
  and built on assessed facilities, not live outages.**
- **Idaho National Laboratory All Hazards Analysis** (inl.gov): "nodes (representing infrastructure)
  and links (depicting dependency relationships)"; "Access … is restricted to authorized users".
- **Argonne EPfast / NGfast** (anl.gov): tools "to examine the impacts of power outages on large
  electric grid systems", coupled for power and gas. Analyst tools, no public access.
- **One Concern Domino** (oneconcern.com): "Identify your assets with the highest structural and
  dependency-level risk"; "Project operational downtime". It is sold to "financial services, insurance,
  real estate, and capital markets". Scenario-based, not live, and not for EOCs.
- **UrbanFootprint Grid Resilience Insights** (urbanfootprint.com): "Where are critical assets most at
  risk and require timely hardening?" A utility planning tool, not live.

*The private watch centre's layer.* **Everbridge Visual Command Center** matches risk events to "your
organizational assets"; **Samdesk** alerts with "proximity to your people, assets, facilities, or
routes". Both alert on events near sites. Neither, on the pages read, names utility outage polygons as
an input, colours a lifeline or models a cascade.

**Not page-verified, so not cited:** Intterra, Hazardscape, Genasys, DisasterLAN, Crisis Track,
Palantir, Disaster Tech PRATUS (its reseller page claims "power outage analytics for predicting and
monitoring critical infrastructure impacts", but the page was mostly unreadable), DataCapable, Dataminr,
the FCC DIRS pages (fcc.gov refused; the Congressional Research Service report R48776, December 2025,
was read instead — below), and MITRE's Project Homeland demonstration.

**What the field shows (only what was read):**
- **Every lifeline colour on the market is typed or scored by a person.** Esri, WebEOC and D4H take it
  typed; CLSS scores human assessments. **No product read suggests a colour from a live feed.** Two of
  the four still carry seven lifelines, three years after Water Systems was added.
- **Outage-and-facility overlay now exists**, in WebEOC with PowerOutage.com. **The old claim that
  "nobody joins them" is retired.** The overlay colours no lifeline and says nothing about whether the
  facility is affected.
- **Cascades exist only behind accounts** (CISA Gateway, INL, Argonne) or for insurers (One Concern).
  None is driven by a live outage feed, and none is open to a county EOC without an analyst.
- **FEMA itself says the data question is open**, and its own planning factors are the right shape for
  an answer: measured impacts per component.

**The new number — what this app says that the benchmarks cannot.** **For each lifeline: how much of
its colour rests on evidence, how old that evidence is, and whether the person's colour agrees with it.**
For the jurisdiction, each operational period:

1. **Evidence coverage** — how many of the lifeline's components have a live, keyless measured impact
   behind them, and how many are grey for want of a report. In California today, the only component
   with one is **Energy · Power Grid**, from the Cal OES outage feed. The other 29 render grey until a
   person reports, with the gap's citation.
2. **The measured impact and its age** — the planning-factor number (customers without power, against
   the utilities that serve this jurisdiction), with record time, fetch time and cadence, and the
   suggested colour that number supports.
3. **Exposure as evidence, not colour** — the lifeline assets inside current outage areas (open acute
   hospitals, drinking-water systems, plants), with the coverage caveat printed: *"outage areas cover
   PG&E only; backup power not published"*.
4. **Agreement** — the person's recommendation against the suggestion: **agrees · overrides · no
   suggestion possible**, with who and when.

Example: *"Energy — suggested Moderate: 61,400 customers without power, 4 of the 4 reporting utilities
(record 11:26, fetched 11:31, published every 15 min, measured 15). Exposure: 6 of 454 open acute
hospitals and 14 drinking-water systems inside PG&E outage areas. Recommended Yellow by the branch,
11:40 — agrees. Local, not shared. 1 of 2 components evidenced; Fuel grey — no keyless feed."* CLSS
gives a scored colour, Esri and WebEOC a typed one, and PowerOutage.com an overlay. **None says how much
of the colour the evidence supports, how old the evidence is, or whether the person agreed with it.**

**Honest scope (never the system of record).**
- **Beside command, not in it.** It is not WebEOC, CLSS or the EOC's lifeline record. It is not the
  Situation Unit's validated SLB, not a utility outage system and not a source of restoration times. A
  notice bar on the face of the board says the lifeline status of record is the one leadership
  validates in the EOC's own system, and every export repeats it.
- **Suggestions come only from measured impacts.** Exposure never colours a lifeline. Green is suggested
  only where the feed covers the jurisdiction. **The Cal OES feed reports four utilities (PG&E, SCE,
  SDG&E, SMUD)**, so a jurisdiction served by a municipal utility outside the feed gets **grey, not
  green**, with that reason.
- **The question survives the write rule.** The suggestion and the evidence come entirely from
  published feeds. The one operator act, **recommend, override or return to suggested**, is
  attributed, held in this browser and labelled **"local — not shared"**. It exports as a **lifeline
  status briefing PDF** shaped like the Tier I / Tier II grid (status, impacts, limiting factors,
  estimated time, with every number's age) and a **status JSON** for the EOC's system to ingest. An
  optional write-back to the customer's own authenticated lifeline-status table may be documented in
  §5; the board works fully without it. No shared write is needed, so nothing is reshaped by the rule.
- **The cascade is labelled heuristic, everywhere.** It is driven by a selected outage only. The edges
  are typed by CISA's four kinds and are geographic (assets inside the outage, water systems whose
  service area the outage overlaps). Utility topology is gated, so each downstream item says
  *"inferred — validate with the utility"*.
- **Nothing is seeded.** No outage is invented when the feed fails: the board keeps last-good data and
  degrades the freshness only. Quiet is a designed state: *"No outages reported in this jurisdiction by
  the 4 reporting utilities, as of 11:26."*
- **What Step 2's probe records today** (the lanes this question needs):
  - **Power.** Outage incidents (points) and by-county counts cover the four utilities statewide.
    **Outage areas (polygons) are PG&E only**, so exposure is PG&E-territory only, and says so.
    data.ca.gov publishes "automatically updated every 15 minutes"; consecutive edits at 12:56:10Z and
    13:11:12Z **measured 15** (an earlier two-read probe that suggested 30 could not see an 11:11 publish).
    Claim and measurement are both printed. Some rows stay "Active" after their estimated restore time has passed, so the board shows
    *"restore time passed"* and never trusts the ETR as the toolkit's "estimated time".
  - **Health.** The HCAI current healthcare facility listing is the asset spine (454 open general acute
    care hospitals). The Cal OES hospitals layer is now token-gated, and the old HIFLD mirror is dead.
  - **Water.** State Water Board drinking-water system service areas are live; there is **no system
    status feed**.
  - **Communications.** FCC DIRS publishes "the number of nonoperational cell sites in each county" per
    activation (CRS R48776). It is not a live feed and the raw data is restricted, so comms is grey with
    that citation.
  - **Transportation.** The Caltrans lane closure feed is **planned work**, not incident closures, so it
    suggests nothing. It may appear as evidence labelled *"planned lane closures"*.
  - **Fuel, PSPS, substations, CAISO**: no keyless feed (NREL keyed; PSPS layers a 2021 snapshot or
    token-gated; CEC substations token-gated; CAISO needs a proxy). Each renders grey with its citation.

**Buyer of record.** The **infrastructure branch chief at the EOC**, who owns the lifeline desk and is
the one the Situation Unit's recommendation comes from. The way in is **beside CLSS or the Esri
Community Lifelines Editor**, not against them. Both are free and both take a typed colour; this board
supplies the evidence and its age for the colour they already record, and exports what they ingest. The
**private half** is the **industrial or energy operator's own emergency centre**. Its "lifelines" are
the same power, water and fuel inputs to its own plant, and outage evidence with its age is the part it
cannot get from the public picture. Its own site register and continuity plan belong to a sibling
(§1.1).

**Market.** **California.** The Cal OES outage feed, HCAI, the State Water Board and the California
Energy Commission make it the place where every suggested colour can be traced to a published, keyless
source, and where the gaps can be cited. That is where the data is verifiable, not necessarily where the
buyer is. The free benchmark's first deployments were Maryland and Virginia; the demo stays in
California because Maryland's equivalent outage and facility lanes were not probed for this app.
**English only.** The old app shipped English and Arabic; this research found no second-language
audience for an internal lifeline desk, and any buyer's need for one is an **out-of-scope finding**, not
built. The capability sweep records *"i18n / bilingual — deliberately not used: English-only product
decision."*

**For the rebuild — kept, wrong, changed.**

*What the old app got right, and what is kept:*
- the lifeline ledger of eight fixed rows, with **suggested shown hollow and confirmed shown solid**
- confirm, override and **back to suggested**, attributed and timestamped
- **grey "needs report"** where there is no feed
- the fusion strip: assets inside current outage areas
- the cascade lens, labelled heuristic, with a downstream list
- a briefing generated from state, with the age of every feed printed on it

The research confirms each as a gap: no product read suggests a colour, shows its evidence age, or
offers a cascade without an account.

*What it got wrong:*
- **It suggested green from missing evidence.** Transportation was green with "no live closure feed
  wired". Food, Hydration, Shelter and Safety and Security were green when no shelter or station sat
  inside an outage. The doctrine's Green means "functioning at pre-incident levels"; nothing had shown
  that.
- **It turned exposure into colour.** Five health facilities inside outage areas made Health and
  Medical red. Stations inside an outage made Safety and Security yellow.
- **Its energy thresholds were absolute statewide customer counts** (over 250,000 = red), not an impact
  against the jurisdiction's baseline. It ignored which utilities the feed covers.
- **It fell back to a synthetic outage set**, labelled DEMO, when the feed failed: invented geometry,
  which no seeded record may be.
- It **printed a 15-minute cadence it never measured** (it holds — measured in §4.1), and treated PG&E-only
  polygons as statewide.
- It **bound the HIFLD mirror** (now dead) and labelled it "archive-2019".
- It carried a **sketch-a-hazard what-if**, which is the hazard analyzer's question.
- It shipped a Wall button, the 2,339-layer catalog drawer, Arabic and RTL, and a hand-built legend.
- **Its article claimed "a solved problem"** and that no one joins live feeds to assets. The first is
  retired. The second is now false (WebEOC with PowerOutage.com).

*What changes:*
- **The anchor standard is the 2.1 toolkit, read literally**: impact colours against a pre-incident
  baseline, 33 components, a snapshot per operational period, recommended by the Situation Unit and
  validated by leadership.
- **Suggestions are made per component, from measured impacts only.** Exposure is evidence. Green
  needs coverage.
- **The number on the board becomes the evidence behind each colour**: coverage, the measured impact
  and its age, exposure with its caveat, and agreement.
- **The confirm becomes a branch recommendation**, local, and exported in the SLB grid's shape.
- **The cascade is driven by outages only**, typed by CISA's dependency kinds, and labelled heuristic.
- **Hospitals from HCAI.** No synthetic outage. No what-if sketch, no Wall, no drawer.
- **The standard map controls go on the map**, with the full keyless basemap gallery.
- English only.

### 1.1 Sibling collisions (confirmed)

This app is anchored on **the eight Community Lifelines across a jurisdiction**, operated by the
infrastructure branch. It ends in **a recommended colour per lifeline, with its evidence, and a lifeline
status briefing**. Every sibling below is anchored on something else. Where a device belongs to a
sibling, it is barred here.

**The operating picture** is anchored on **one incident**. It owns:
- the incident rail and the spotlight on the selected incident
- the picture that assembles around an incident, with an age per role
- the verified-update feed
- operational-period replay
- the incident SITREP
- the catalog drawer

The lifeline board has no incident rail and no verified feed. Its colours are jurisdiction-wide, never
per incident, and it opens no layer catalog.

**The watch wall** runs **unattended through a shift**. It owns:
- the rotating stage
- the escalation interrupt with its Hold
- the shift brief
- the wall mode

Power appears there only as a customers-out count, with no lifeline colour. The board does not rotate,
does not interrupt itself and has no wall mode. A person sits at it.

**The hazard analyzer** owns the **drawn, buffered, imported or live zone** and the count of people,
buildings and lifeline assets inside it. That bars the board's old sketch-a-hazard what-if. The board's
cascade starts only from a published outage, and its exposure counts are evidence under a lifeline
component, never a zone report.

**The unit tracker** owns unit positions, availability, fix age and the nearest available unit. The
board shows no units, and fire stations appear only as Safety and Security assets.

**The data exchange** owns sharing agreements, the grant matrix and data requests. The board reads
published feeds and requests nothing.

**The public crisis map** is the public surface: official sources only, a clickable class legend,
built for a phone. The board is internal and has no public view. A lifeline colour is never published to
the public from here.

**The evacuation lookup** owns the address-to-zone card and the nearest open shelters for an address.
The board has no address search. Shelters appear only as Food, Hydration, Shelter assets.

**The CAP console** owns the alert lifecycle and the CAP 1.2 draft. The board originates no message, and
Alerts, Warnings and Messages is a Communications component with no feed here, so it is grey.

**The damage viewer** owns counts by damage class and the photo pager, after the event. The board does
not count damage. "Water systems with at least moderate damage" stays a component a person reports.

**The after-action story** owns the narrative of a closed incident. The board keeps colours for the
current operational period only, with no replay.

**The mitigation planner**, **the plan atlas** and **the defensible-space programme** run before the
event, on months and plan cycles. The board has no live overlap with them. The defensible-space app's
stat strip, which recomputes when someone pans, is barred: lifeline colours are jurisdiction-wide and
never follow the map's extent.

**The site-risk app** owns a customer's own site register, distance from hazards to those sites, and
the invoke / pre-stage / watch marks. A private operator uses the board for the public lifeline inputs
to its region, and that app for its own sites. The board takes no site register.

**The mutual-aid board** owns typed resource request lines. A lifeline's limiting factor may say a
resource is short. The board drafts no request.

**The NG9-1-1 readiness portal** validates address and boundary data, with no event clock. 911 and
Dispatch is a Communications component with no feed here.

**Across categories:** the utilities operator's **territory stress ranking, de-energization lens and
PSPS notice** never appear. The board reads outage polygons and PSPS areas as published inputs to the
Energy lifeline, nothing more. It never ranks territories, never shows who loses power before a switch
is pulled and never writes a shutoff notice. Health has ceded the live incident clock to this category.
Hospitals appear here only as Health and Medical assets inside an outage, never as a capacity or
readiness picture.

**One device is barred everywhere, including here:** a **ranked list**. The lifelines have no order, and
the old ranked-list design was retired for that reason.

## 2. UI design spec

**Template: `open-design`** — "lifeline-board". Designed under the freestyle charter
(`recipes/COMPONENT-MANIFEST.md` §10). Eight fixed categories, each with a suggested-then-recommended state,
is a ledger no library silhouette carries — a ranked list would imply an order the lifelines do not have, and
a KPI board would put a number where the doctrine puts a judgement. The skeleton below is written out in full
so a builder never needs to look anything up. **Build path: the house vanilla pattern**
(`strata/docs/guide/building-apps.md` §1). The `AppLayout` in §2.3 is the record of the design for the React
path; §5 builds the same design as a no-build app.

### 2.0 The boundaries this design is built inside — rules, not prose

These hold on every screen and in every export. A builder who finds one of them inconvenient has found a
defect in the build, not in the rule.

1. **Beside command, never the system of record.** The app reads public feeds and writes to none of them.
   Nothing it does changes a source another user reads. The one operator act — **recommend a colour, write
   the component assessment, override the suggestion, or return to suggested** — is attributed, timestamped,
   **held in this browser**, labelled **"LOCAL — NOT SHARED"** wherever it is shown and in every export, and
   leaves only as an export the customer's own system can ingest: the **lifeline status briefing (PDF,
   browser print)** and the **status JSON**. An optional write of recommended colours to the customer's
   **own** authenticated ArcGIS lifeline-status table is documented in §5.9; the signature loop never needs
   it and the board is complete without it.
2. **Never an authoritative channel.** It is not the lifeline status of record, not the Situation Unit's
   validated Senior Leadership Brief, not a utility outage system, not a source of restoration times, not a
   warning originator (IPAWS / WEA / EAS and the National Weather Service are), not CAD and not a
   resource-ordering system. The notice bar says so on the face of the board — *the lifeline status of
   record is the one leadership validates in the EOC's own system* — and every export repeats it word for
   word.
3. **Nothing seeded.** This app's only proprietary lane is the operator's own recommendations, and that lane
   is **local state that starts empty**: every lifeline opens *"not assessed this period"*. There is no seed
   function, no sample colour and no demo outage. A feed that fails renders its failure and keeps its last
   good data; it is never replaced by invented geometry. Should any future build seed anything, it must meet
   all four conditions — seeded · derived from published records or aggregates, never invented geometry ·
   filtered so it cannot attach to the wrong feature · labelled generated on screen and in exports — and it
   never enters a measured figure. This recipe seeds nothing, so the clause has no customer here.
4. **A suggestion comes only from a measured impact.** Exposure (an asset inside an outage area) is evidence
   under a component; it **never** sets or suggests a colour. **Green is a claim**: it is suggested only
   where the feed covers the whole jurisdiction for that component, is fresh, and reads below the Moderate
   threshold. An absence of reports is **grey**.
5. **Every live number shows its age.** Each feed carries **time of record**, **time of fetch** and its
   **polling cadence** — and the cadence is the **measured** one (15 min for the outage feed, 12:56:10Z →
   13:11:12Z, §4.1), printed beside the publisher's claim, with the CDN's 300 s cache stated (T2). "Live" means *polling at that cadence*. A failed refresh **keeps the last
   good data** and degrades only the freshness indicator; a suggestion whose evidence is stale is withdrawn
   to grey (*"evidence stale — last good 14:26"*), never left standing.
6. **Empty and "no feed here" are designed screens, and they are different screens.** *Empty* means the feed
   answered and has nothing (*"No outages reported in Calaveras County by the 4 reporting utilities, as of
   14:26"*). *No feed here* means no public keyless feed covers this component, with its citation (*"Fuel —
   no keyless feed: the national station API needs a key"*). Neither is ever drawn as zero or as green.
7. **No distance is computed.** The board's every spatial statement is **containment or overlap** — inside an
   outage area, a service area that overlaps one — never a proximity, so no straight-line or drive-time
   figure exists to label. If a builder adds one, it is straight-line and says so.
8. **Never silently truncated.** Every list says *n of N*; every hidden class is a counted chip; a page cap
   says *"capped at N — not complete"*.
9. **Keyless only.** A gated or proxy-only feed (substations, PSPS current, Cal OES hospitals, CAISO, fuel
   stations) is named as such and left out — never substituted with a look-alike. The conversational Ask
   layer is off; nothing here depends on it.
10. **English only.** No `lang-switch`, no second locale, no RTL, no bilingual aliases or popup labels.
11. **California** is the market because every suggestion can be traced to a published, keyless California
    source and every gap can be cited — not because the buyer is there.
12. **The standard map controls on the one map** — §2.5 is the binding block.

**Sibling devices this app must avoid** (the reasons are in §1.1; restated here as build rules). No incident
rail, no per-incident colour, no verified-update feed, no SITREP and **no operational-period replay** — the
board keeps the current period and shows only the previous period's colour as a reference. No layer catalog
drawer. No unattended rotation, escalation interrupt, wall or kiosk mode, shift brief. **No drawn, buffered or
imported what-if zone** and no exposure count for a zone — the cascade starts only from a published outage
area. No unit positions or nearest unit. No sharing agreements or data requests. No public view and no
clickable public legend presented as a public map. No address search. No alert compose. No damage counts. No
narrative of a closed incident. No stat strip that recomputes when someone pans — lifeline colours are
jurisdiction-wide and never follow the map extent. No site register. No resource request lines. **No territory
stress ranking, no de-energisation lens, no PSPS notice** — outages and PSPS are inputs to the Energy row,
nothing more. **No ranked list of lifelines** — the eight rows sit in the toolkit's fixed order.

### 2.1 The signature loop — the thing that *is* the app

> **Open the board on a jurisdiction. Each of the eight lifelines shows its colour — hollow while only a feed
> suggests it, solid once a person recommends it — and under it how many of its components have evidence,
> the measured impact and its age, the exposure with its coverage caveat, and whether the person's colour
> agrees with the suggestion.**

Then: **recommend** a component (the toolkit's six-part assessment, held locally) and the lifeline's
agreement line moves; **click an outage area** on the map and the cascade lens lists what it touches next,
typed and tagged; **click a cascade item** and the map flies to it; **export the briefing** and every colour,
evidence line, age and caveat goes with it.

**The new number — per lifeline, four parts, printed on the row.**

| Part | What it says | Example (Energy, Calaveras County, data of 2026-10-21 13:05Z, §4) |
|---|---|---|
| **Evidence coverage** | how many of the lifeline's components have a live keyless **measured impact** behind them, of how many | *"1 of 2 components evidenced · Fuel: no keyless feed"* |
| **Measured impact + age** | the planning-factor number, its rate against the baseline, the suggestion it supports, time of record · time of fetch · measured cadence | *"134 customers without power (unplanned) · 3.0 per 1,000 residents · suggested Green — Minimal · rec 12:56Z · fetched 13:04Z · publishes every 15 min (measured) · served through a 5-min cache"* |
| **Exposure as evidence** | lifeline assets inside current outage areas, with the coverage caveat | *"0 of 454 open acute hospitals inside outage areas — outage areas cover PG&E only; backup power not published"* |
| **Agreement** | the person's recommendation against the suggestion | *"Recommended Green by J.M., Infrastructure Branch, 14:10 PDT — agrees · LOCAL — NOT SHARED"* · or *overrides* · or *no suggestion possible* |

The row's chip is **hollow** while only a suggestion exists, **solid** once recommended, and carries its
**word** (*Minimal · Moderate · Significant · Unknown · Administrative*) as well as its colour — colour is
never the only channel.

**The 30 components** (FEMA Community Lifelines Toolkit 2.1, July 2023, slide 13 — fixed; the ledger shows
them in this order and never re-sorts):

| Lifeline | Components | Evidence on this board | Suggests a colour? |
|---|---|---|---|
| **Safety and Security** | Law Enforcement/Security · Fire Service · Search and Rescue · Government Service · Community Safety | Fire Service: CAL FIRE active stations inside outage areas (exposure) | No — no measured impact |
| **Food, Hydration, Shelter** | Food · Hydration · Shelter · Agriculture | Shelter: open shelters (CHHS, FEMA ESF-6) and those inside outage areas (exposure) | No |
| **Health and Medical** | Medical Care · Public Health · Patient Movement · Medical Supply Chain · Fatality Management | Medical Care: HCAI open acute hospitals inside outage areas (exposure) | No |
| **Energy** | Power Grid · Fuel | **Power Grid: customers without power (measured, Cal OES)**; plants inside outage areas (exposure); transmission (context) · Fuel: none | **Power Grid only** |
| **Communications** | Infrastructure · Responder Communications · Alerts, Warnings, and Messages · Finance · 911 and Dispatch | none | No |
| **Transportation** | Highway/Roadway/Motor Vehicle · Mass Transit · Railway · Aviation · Maritime | none (planned lane closures are the pre-incident baseline — §3.2) | No |
| **Hazardous Materials** | Facilities · HAZMAT, Pollutants, Contaminants | none | No |
| **Water Systems** | Potable Water Infrastructure · Wastewater Management | Potable Water: drinking-water service areas overlapping outage areas (exposure) | No |

**The Energy · Power Grid suggestion — the only rule that colours anything.** Inputs for the jurisdiction
*J* (California, or one of 58 counties):

- **U** = Σ `ImpactedCustomers` of outage **incidents** in *J* whose `OutageType` is `Not Planned` or
  `Unplanned` (T4). Planned rows (`Planned`, `Planned maintenance`) are printed beside it, never added —
  planned work is part of the pre-incident baseline.
- **Pop** = `Population` of *J* from the California counties layer (T9).
- **rate** = U ÷ Pop × 1,000 — *customers without power per 1,000 residents*. Labelled as a proxy on screen:
  *"no keyless source publishes customers served per county"*.
- **coverage** = *full* when no electric distribution territory outside the feed's four utilities covers
  ≥ 0.5 % of *J*'s area (T7, T8), else *partial*, naming the territories and their shares. California as a
  whole is always partial (40 of 58 counties, §4.4).
- **fresh** = the outage feed's newest time of record is within **40 min** of now (2 × the measured 15-min
  cadence + the 5-min cache, T2) and its last poll succeeded or failed less than 40 min after a success.

| Condition (in order) | Suggested | Copy on the row |
|---|---|---|
| not fresh | — (grey) | *"Evidence stale — last good fetch 14:26 PDT. No suggestion."* |
| rate ≥ **25** | **Red — Significant** (*"at least"* when coverage is partial) | *"≥ 25 per 1,000 residents"* |
| rate ≥ **5** | **Yellow — Moderate** (*"at least"* when partial) | *"5–25 per 1,000 residents"* |
| rate < 5 and coverage **full** | **Green — Minimal** | *"below 5 per 1,000; the 4 reporting utilities cover this county"* |
| rate < 5 and coverage **partial** | — (grey) | *"Partial coverage — Los Angeles Department of Water & Power (11.83 % of the county's area) and 2 more are not in the outage feed. No suggestion."* |

The thresholds (5 and 25 per 1,000) are **this app's**, set in the wizard (§5.0), printed on screen and in
both exports as *"suggestion thresholds set by this app, not by FEMA"*. **A lifeline's suggestion** is its
worst suggested component when that is Yellow or Red; a lifeline is never suggested Green while any of its
components is grey (so Energy is never suggested Green while Fuel has no feed — the row says *"Power Grid
suggested Green · Fuel not assessed · no lifeline suggestion"*).

**Agreement**, per component that has a suggestion: **agrees** (same colour) · **overrides** (different
colour; the override reason is required) · **no suggestion possible** (component grey for want of a feed, or
withdrawn as stale). A recommendation made against a suggestion that later changes reads *"suggestion changed
since recommended — 14:56 now Yellow; review"* — the person's colour is never changed by the app.

**The cascade lens — what an outage area touches next** (CISA dependency kinds; every edge heuristic).

| Hop | Edge | Kind (CISA) | Test | Tag |
|---|---|---|---|---|
| 1 | outage area → hospital · power plant · fire station · shelter | **geographic** | the asset point is inside the outage polygon | *"inside the outage area — backup power not published"* |
| 1 | outage area → drinking-water system | **geographic** | the system's service area intersects the outage polygon; **overlap share** = share of the service area inside the outage area (T12) | **large** ≥ 25 % · **partial** 5–25 % · **touches** < 5 % |
| 2 | water system → hospital | **physical, inferred** | the hospital is inside the service area of a hop-1 system whose overlap is *large* or *partial* | *"inferred — validate with the utility"* |

Hop-2 items under a *touches* system are **counted, not listed** — *"City of Fresno — touches (0.005 %): 9
hospitals in its service area not listed; show"* — so the lens never implies that a one-customer outage at
the edge of a 545,970-person system threatens nine hospitals (§4.6, T12). No population is summed anywhere
in the lens. Arcs are dashed lines from the outage area's label point to each item, opacity by tag (large
0.9 · partial 0.6 · touches 0.3 · hop 2 0.45). The lens header reads **"HEURISTIC — geographic co-location,
not network topology. Validate every item with the utility."** and never scrolls away.

**What opens first.** With no deep link the board opens on **California** with every lifeline *not assessed
this period*, Energy's evidence line filled, the map on the state with current outage areas and the
fusion strip — so the first screen shows the suggestion, its evidence and its age, and the coverage reason
California cannot be suggested Green.

### 2.2 The inlined layout skeleton — desktop

Dark, header + notice bar, the ledger left, the map right, the feed bar along the bottom.

```
┌ HEADER ───────────────────────────────────────────────────────────────────────────────────────────────┐
│ ◆ Lifelines · California   Jurisdiction [California ▾]   Period P0 2026-10-21 07:00–19:00 PDT         │
│ FEEDS 7 current · 0 stale · 0 failed ▾          [⤓ Lifeline briefing] [⤓ Status JSON] [◐ theme]       │
├ NOTICE (persistent) ──────────────────────────────────────────────────────────────────────────────────┤
│ Not the lifeline status of record — leadership validates lifeline status in the EOC's own system.     │
│ Not a utility outage system or a source of restoration times. Suggestions come from published feeds; │
│ recommendations are LOCAL — NOT SHARED. Suggestion thresholds are this app's, not FEMA's.             │
├────────────────────────────────────┬──────────────────────────────────────────────────────────────────┤
│ LIFELINE LEDGER  380 px ⇔          │ MAP                                              ┌───────────┐   │
│ (300–560, resizable)               │                                                  │+ − ⌂│▤◫≡⛶│   │
│ ┌────────────────────────────────┐ │  county outline (selected) · outage AREAS        └───────────┘   │
│ │◌ Safety and Security  UNKNOWN  │ │  (PG&E, hatched red) · outage INCIDENTS (all 4   │               │
│ │  0 of 5 evidenced · not assessed│ │  utilities, points) · hospitals ✚ · water       │               │
│ ├────────────────────────────────┤ │  systems overlapping outages ▢ · plants ⚡ ·     │               │
│ │◌ Food, Hydration, Shelter  …   │ │  stations ▲ · shelters ■                         │               │
│ ├────────────────────────────────┤ │ ┌ FUSION STRIP (top-left card) ──────────────┐   │               │
│ │◌ Health and Medical  UNKNOWN   │ │ │ Inside current outage areas (PG&E only):    │   │               │
│ ├────────────────────────────────┤ │ │ ✚ 0 of 454 hospitals · ⚡ 2 of 2,082 plants │   │               │
│ │▼ ◍ Energy   no suggestion      │ │ │ ▲ 0 of 931 stations · ■ 0 shelters ·        │   │               │
│ │  1 of 2 evidenced              │ │ │ ▢ 14 water systems overlap (2 large)        │   │               │
│ │  Power Grid  ◍ suggested —     │ │ └─────────────────────────────────────────────┘   │               │
│ │   partial coverage: 54 terr.   │ │                                ┌ CASCADE LENS (right, on click) ┐ │
│ │   1,073 unplanned out · 0.028  │ │                                │ HEURISTIC — co-location, not   │ │
│ │   /1,000 · rec 12:56Z · fetched│ │                                │ topology. Validate with utility│ │
│ │   13:04Z · every 15 min (meas.)│ │                                │ Area 11282648 · Placer · PG&E  │ │
│ │   exposure: 2 plants in areas  │ │                                │ 4 cust · Planned · restore time│ │
│ │   [Recommend…]                 │ │                                │ passed 00:00Z                  │ │
│ │  Fuel  ◌ NO FEED — needs report│ │                                │ ⚡ Drum #1 · Drum #2  inside   │ │
│ ├────────────────────────────────┤ │                                │ ▢ none overlap                 │ │
│ │◌ Communications  NO FEED       │ │ ┌ LEGEND (G) ─────┐              └────────────────────────────────┘ │
│ │◌ Transportation  NO FEED       │ │ │ filters on click│                                  lon/lat/zoom │
│ │◌ Hazardous Materials NO FEED   │ │ └─────────────────┘                                               │
│ │◌ Water Systems  UNKNOWN        │ │                                                                  │
│ └────────────────────────────────┘ │                                                                  │
│ 8 lifelines · 30 components · 1 suggestible                                                          │
├────────────────────────────────────┴──────────────────────────────────────────────────────────────────┤
│ FEED BAR  ● Outages (Cal OES) rec 12:56Z · fetched 13:04Z · every 15 min · PG&E areas only            │
│ ● Hospitals (HCAI) rec 10-14 · ● Water systems (SWRCB) · ● Plants (CEC 06-12) · ● Shelters (CHHS 0)  │
│ ⊘ Substations — token-gated · ⊘ PSPS — 2021 snapshot / token-gated · ⊘ CAISO — no CORS · ⊘ Fuel — key│
└───────────────────────────────────────────────────────────────────────────────────────────────────────┘
```

Glyphs: `◌` hollow (suggested only, or nothing), `●` solid (recommended), `◍` the suggestion ring when no
colour can be suggested. Each lifeline row expands (`▼`) to its components; each component row has
**Recommend…**, and once recommended **Override…** (when it differs it is an override) and **Back to
suggested** (clears the local recommendation for that component, keeping it in the history).

The map-controls cluster sits **top-right inside the map**; its drawer opens beside it. The cascade lens
docks **below the cluster on the right edge of the map** (it never covers the cluster or the drawer); the
fusion strip is a card top-left; the app's legend sits bottom-left. No scale bar (§2.5).

**Phone (`small`).** **The ledger is the page**: the eight rows full width, each expanding to its
components; a *Map* tab per lifeline opens the map filtered to that lifeline's layers as a full-screen
sheet, with the fusion strip collapsed to one line and the cascade lens as a bottom sheet. The notice bar
wraps and is never hidden; the header keeps the title, the jurisdiction and an overflow menu holding the
two exports and the theme. The feed bar becomes a *Feeds n current* button opening the list.

**Why this silhouette.** Three were considered. *A map with a lifeline filter panel* is rejected: it makes the
map the answer, and the doctrine's answer is a colour per lifeline with its evidence — the map is evidence.
*A Tier I slide rendered live (eight tiles in a grid)* is rejected: tiles have no room for the evidence line
and the agreement, which are the product, and a grid of eight tiles is the watch wall's old stoplight. **The
ledger wins** because the question is *"which lifeline is degraded, on what evidence, and has a person
confirmed it"* — eight rows, each holding a colour, its evidence and its agreement, read top to bottom in the
toolkit's order, with the map one click away for the evidence that is spatial.

### 2.3 The `AppLayout` sketch

Widget ids are the connection endpoints in §2.4. `config: { "$ref": "layers.json" }` is the map spec of §5.4.
Three app-local widgets (§2.9) carry the parts no registry widget can; each has a named fallback that ships.

```jsonc
{
  "version": "1",
  "theme": { "$ref": "§2.6 ThemeSpec" },
  "pages": [{
    "id": "board", "title": "Lifelines", "type": "fixed",
    "header": { "kind": "column", "gap": 0, "children": [
      { "kind": "row", "mode": "flow", "gap": 12, "children": [
        { "kind": "widget", "widget": { "id": "title", "type": "text",
            "props": { "content": "◆ Lifelines · California", "as": "h3" } } },
        { "kind": "widget", "widget": { "id": "jurisdiction", "type": "filter",
            "props": { "layerId": "counties", "fields": [{ "name": "County", "label": "Jurisdiction", "type": "string" }] } } },
        { "kind": "widget", "widget": { "id": "period", "type": "text",
            "props": { "as": "p", "content": "Period P0 — 12 h from 07:00 PT" } } },
        { "kind": "widget", "widget": { "id": "feeds", "type": "feed-bar",
            "props": { "summary": true, "sources": ["outage-incidents","outage-areas","counties","territories",
                       "hospitals","water","plants","transmission","shelters-chhs","shelters-fema","stations"],
                       "gated": ["substations","psps-current","caiso","fuel","hospitals-caloes"] } } },
        { "kind": "widget", "widget": { "id": "btn-brief", "type": "button", "props": { "label": "⤓ Lifeline briefing", "variant": "primary" } } },
        { "kind": "widget", "widget": { "id": "btn-json",  "type": "button", "props": { "label": "⤓ Status JSON", "variant": "ghost" } } },
        { "kind": "widget", "widget": { "id": "theme", "type": "theme-switch", "props": { "initial": "dark" } } }
      ]},
      { "kind": "widget", "widget": { "id": "notice", "type": "text", "props": { "as": "p", "content":
        "Not the lifeline status of record — leadership validates lifeline status in the EOC's own system. Not a utility outage system or a source of restoration times. Suggestions come from published feeds; recommendations are LOCAL — NOT SHARED. Suggestion thresholds are this app's, not FEMA's." } } }
    ]},
    "root": { "kind": "row", "gap": 0, "style": { "height": "100%" },
      "responsive": { "small": { "kind": "column" } },
      "children": [
        { "kind": "panel", "id": "ledger-panel", "dock": "left", "title": "Lifelines",
          "width": 380, "minWidth": 300, "maxWidth": 560, "collapsible": false,
          "responsive": { "small": { "dock": "top", "width": 360 } },
          "children": [
            { "kind": "widget", "widget": { "id": "ledger", "type": "lifeline-ledger",
                "props": { "toolkit": "2.1", "store": "local", "label": "LOCAL — NOT SHARED",
                           "thresholdsPer1000": { "moderate": 5, "significant": 25 },
                           "coverageMinShare": 0.005, "staleAfterMinutes": 40 } } }
          ]},
        { "kind": "section", "mode": "fixed", "style": { "flex": 1, "position": "relative" }, "children": [
          { "kind": "widget", "widget": { "id": "the-map", "type": "map",
              "props": { "config": { "$ref": "layers.json" }, "mapControls": { "$ref": "§2.5" } } } },
          { "kind": "widget", "widget": { "id": "fusion", "type": "table",
              "props": { "columns": ["asset","inside","of","caveat"],
                         "fieldAliases": { "asset": "Lifeline asset", "inside": "Inside outage areas", "of": "Of", "caveat": "Coverage" },
                         "viewportHeight": 150 },
              "dataSource": { "fromWidget": "ledger" } } },
          { "kind": "widget", "widget": { "id": "lens", "type": "cascade-lens",
              "props": { "tiers": { "large": 0.25, "partial": 0.05 }, "hop2From": ["large","partial"],
                         "banner": "HEURISTIC — geographic co-location, not network topology. Validate every item with the utility." },
              "dataSource": { "layerId": "outage-areas" } } },
          { "kind": "widget", "widget": { "id": "legend", "type": "legend",
              "props": { "title": "Lifeline evidence", "interactive": true } } },
          { "kind": "widget", "widget": { "id": "detail", "type": "feature-info",
              "props": { "title": "Selected", "emptyText": "Click an outage area to open the cascade lens." } } }
        ]}
      ]},
    "footer": { "kind": "row", "mode": "flow", "children": [
      { "kind": "widget", "widget": { "id": "feedbar", "type": "feed-bar",
          "props": { "summary": false, "sources": "all" } } }
    ]}
  }],
  "connections": [ "— §2.4 —" ]
}
```

`fusion` binds `fromWidget: "ledger"` — the ledger publishes the fusion rows (asset class · inside · of ·
coverage caveat) as an output each time the outage feed refreshes (`recordsChange`), so the strip and the
ledger can never disagree. `jurisdiction` is a `filter` over the `counties` layer rendered as one select
(*California* = no filter).

### 2.4 Connections

Floor three; this ships **twenty-two**, of seven trigger kinds. Every widget with an id participates.

| # | from | trigger | to | action | options | What the user sees |
|---|---|---|---|---|---|---|
| 1 | `jurisdiction` | `filterChange` | `ledger` | `refresh` | `{ "widgetId": "ledger" }` | Pick *Calaveras*: every lifeline re-reads for the county — U, rate, coverage, exposure — and the suggestion recomputes (§2.1). Recommendations are per jurisdiction, so the county opens *not assessed* until someone recommends. |
| 2 | `jurisdiction` | `filterChange` | `the-map` | `filter` | `{ "layerId": "counties" }` | The county outline is emphasised; others fade to an outline. |
| 3 | `jurisdiction` | `filterChange` | `the-map` | `zoomTo` | `{ "layerId": "counties" }` | The map fits the county (California's bounds for no filter). |
| 4 | `jurisdiction` | `filterChange` | — | `setUrlParam` | `{ "param": "j" }` | `?j=Calaveras` deep link. |
| 5 | `ledger` | `rowSelect` | `the-map` | `flash` | `{ "layerId": "<that lifeline's asset layer>" }` | Select *Health and Medical*: its evidence layer (hospitals) flashes, and the house build dims every other lifeline's asset layer to 25 % (a layer-visibility change is not a registry action — §7); select it again to release. |
| 6 | `ledger` | `rowSelect` | `fusion` | `filter` | `{ "where": "<that lifeline's asset classes>" }` | The fusion strip narrows to the selected lifeline's rows. |
| 7 | `ledger` | `rowSelect` | — | `setUrlParam` | `{ "param": "lifeline" }` | `?lifeline=energy`. |
| 8 | `ledger` | `buttonClick` | — | `message` | `{ "text": "Recommendation saved in this browser — local, not shared.", "level": "info" }` | Recommend / Override / Back to suggested → the six-part dialog → saved locally → the agreement line moves. |
| 9 | `fusion` | `rowSelect` | `the-map` | `zoomTo` | `{ "layerId": "<the row's asset layer>" }` | Click *⚡ 2 plants*: the map fits the two plants inside outage areas. |
| 10 | `fusion` | `rowSelect` | `the-map` | `flash` | `{ "layerId": "<the row's asset layer>" }` | They flash. |
| 11 | `the-map` | `featureSelect` | `lens` | `refresh` | `{ "widgetId": "lens" }` | **The cascade loop**: click an outage area → the lens lists hop-1 assets inside it and water systems overlapping it with their share tag, hop-2 hospitals under large/partial systems, and draws the arcs. |
| 12 | `the-map` | `featureSelect` | `detail` | `refresh` | `{ "widgetId": "detail" }` | The outage area's own attributes: utility, customers, cause, type, start, estimated restore (or *"restore time passed"*, T3). |
| 13 | `the-map` | `featureSelect` | — | `setUrlParam` | `{ "param": "outage" }` | `?outage=<IncidentId>`. |
| 14 | `lens` | `rowSelect` | `the-map` | `zoomTo` | `{ "layerId": "<the item's layer>" }` | Click *CITY OF FRESNO — touches* and the map fits that service area; click again to release. |
| 15 | `lens` | `rowSelect` | `the-map` | `flash` | `{ "layerId": "<the item's layer>" }` | The item flashes so the eye finds it among the outage polygons. |
| 16 | `legend` | `categorySelect` | `the-map` | `filter` | `{ "layerId": "<class's layer>" }` | Click *Planned* to hide planned outage areas; shift-click isolates; `Esc` clears. A real filter; counts keep their denominator. |
| 17 | `btn-brief` | `buttonClick` | `ledger` | `export` | — | The lifeline status briefing (§2.10) opens as a print sheet → *Save as PDF*. |
| 18 | `btn-json` | `buttonClick` | `ledger` | `export` | — | The status JSON (§2.10) downloads. |
| 19 | `timer` (outages) | `timer` | `outage-incidents`, `outage-areas` | `refresh` | `{ "sourceId": "<source>" }` | Every **5 min** the outage layers re-poll (the CDN caches each response for 300 s, so polling faster returns the same bytes; a 15-min publish is seen within 10 min); the ledger, fusion strip and an open lens recompute; a failed poll keeps last-good and ages the feed bar. |
| 20 | `timer` (static) | `timer` | `hospitals`, `water`, `plants`, `shelters-*`, `stations` | `refresh` | `{ "sourceId": "<source>" }` | Daily sources re-read hourly; time labels re-age every 30 s. |
| 21 | `feedbar` | `rowSelect` | `the-map` | `zoomTo` | `{ "layerId": "<the feed's layer>" }` | Click a feed: the map fits that feed's features (a gated or no-feed row opens its citation instead and does nothing to the map). |
| 22 | `ledger` | `recordsChange` | `fusion` | `refresh` | `{ "widgetId": "fusion" }` | The fusion strip re-reads the ledger's output on every recompute (the `fromWidget` binding, made explicit). |

**Two gaps, stated rather than faked.** (1) No registry action sets a **layer's** visibility, so connection 5 flashes the selected lifeline's layer and the house build dims the others itself. (2) The operational-period boundary (07:00 / 19:00 PT) moving the board
into a new period is not a connection — no trigger fires on a clock boundary. The house build checks the
period on the 30 s re-age tick; §7 harvests the gap.

### 2.5 `mapControls` — the one map (mandatory block)

This app has **one map** (`the-map`). It carries the standard `@strata/map-controls` cluster, vendored, never
hand-built.

```jsonc
"mapControls": {
  "tools": {},                                         // none — reasons below
  "basemap": {
    "initial": "vt-gray-dark",
    "recommendedExtras": ["usgs-imagery-topo", "usgs-topo", "vt-muted-dark"],
    "theme": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" }
  },
  "scale": false,
  "title": "Lifelines — California"
}
```

| Requirement | This app |
|---|---|
| **Cluster** | Top-right, inside the map: **zoom in · zoom out · home \| layers · basemap · legend · full screen**. Never reordered, hidden or moved. *Home* flies to the selected jurisdiction (California `-124.5, 32.4, -114.0, 42.1` with none); shift-click always goes to California. The old app's floating "Drawer" and "⌂" buttons do not exist — home and layers are in the cluster. |
| **Basemap gallery** | The **full keyless catalog — 33 basemaps** in four groups (OpenStreetMap · Esri · USGS · CARTO), through *Follow the theme*, *Recommended* (the universal 8: `osm`, `osm-dark`, `esri-light-gray`, `esri-dark-gray`, `vt-gray`, `esri-streets`, `esri-imagery-hybrid`, `esri-topo` — plus both halves of the theme pair and the 3 extras) and *More basemaps*. **Never trimmed, never replaced.** |
| **Extras (3 of 3)** | `usgs-imagery-topo` — to see a plant, an intake or a hospital campus on the ground; `usgs-topo` — water infrastructure reads against hydrography and terrain; `vt-muted-dark` — a second dark ground for the dark ops surface when the gray pair washes out the outage hatch. All three `commercial-ok`. Esri and CARTO entries stay in the gallery with their `non-commercial` tags visible; none is a default. |
| **Theme pair** | `vt-gray-dark` / `vt-gray` (VersaTiles, keyless, `commercial-ok`): outage areas are small low-alpha polygons (fill alpha 56 of 255) and water service areas are outlines; a colourful ground drowns both. The authored basemap wins on mount; a theme flip swaps the pair; an explicit pick outranks the theme. **Chosen by screenshot at build** (§6.3 captures the same view on `osm-dark` and `vt-gray-dark`); if the screenshot overturns it, the recipe's pair changes, not the catalog. |
| **No deny-listed basemap** | The old app mounted an authored dark style from a host the catalog now deny-lists; it is **not carried forward**. No basemap from `BASEMAP_DENY`, no authored style URL on mount — the map's style is `controls.initialStyle()`. The browser suite asserts `styleDelegateUrls(map.getStyle())` ⊂ `BASEMAP_HOSTS`. |
| **Tools — all off** | **search** off: the board has no address question, and address search is the evacuation lookup's device. **locate** off: the branch sits at an EOC desk. **measure** off: the board states no distance (§2.0 rule 7); a ruler invites proximity claims. **draw** off: a drawn zone is the hazard analyzer's device and the old what-if sketch is retired. **print** off: the generic PNG carries no not-of-record line; the lifeline briefing is the app's print product. |
| **Scale bar — off** | Nothing on this board is read as a distance; every spatial statement is containment or overlap. |
| **Legend** | The cluster's legend button (`G`) toggles the app's evidence key (`onToggleLegend` + `legendOpen`): outage areas by `ci_type` (*Unplanned · Planned*), incidents by utility, asset classes, water systems by overlap tag. It **filters, never fades**, and keeps every denominator. |
| **Layers drawer** | One descriptor per layer, top first: selection halo · cascade arcs · shelters · fire stations · hospitals · power plants · water systems (overlapping outages) · outage incidents · outage areas · transmission (off by default) · counties. Each with `about` text from §3 and `services` URLs so *Layer information → Technical details* reads the service's own `?f=json` — and so shows the OID it declares (T10, T11). |
| **`topLayers`** | `["sel-halo", "lens-arcs"]` — the selection halo and the cascade arcs stay above every listed layer after any reorder or basemap change. |
| **Esc** | The recommendation dialog is an **app modal** (z-index ≥ 50) and is checked **first**; then `controls.escape()` (popup → tool → drawer); then the app: close the cascade lens → release the selected lifeline row → clear the jurisdiction to California. |
| **Drawer** | Resizable, 260–520 px (default limits). Popups stack above it. |
| **Vendored** | `strata/packages/map-controls/scripts/vendor.mjs` into `app/map-controls/` at the version current at build (1.0.4 on 2026-10-21); `check-drift.mjs` must print `OK`. Never edit the vendored files. |
| **Proved** | `drive.mjs` runs `runMapControlsConformance({ tools: {}, expect: { scale: false, minLayers: 1 } })`; its counts join the browser suite's total. |

> **Build note (2026-10-21) — library gap, not fixable in the app.** The vendored `@strata/map-controls`
> 1.0.4 gallery does **not render the licence tag** (`commercial-ok` / `non-commercial`) on its cards,
> although the catalog tags 21 of its 33 entries `non-commercial`; the *Extras* row's "tags visible" cannot
> be met without editing vendored files, which is never done. The default and the theme pair are
> `commercial-ok`, so nothing non-commercial is shown unless an operator picks it. Recorded in
> `strata/docs/troubleshooting.md` §5 as `[core: open]`. The theme pair `vt-gray-dark` / `vt-gray` was kept
> **by screenshot** (`shots/10a` `osm-dark` vs `shots/10b` `vt-gray-dark`: OSM Dark's vegetation greens
> compete with the evidence). The controls are mounted **without `initialBasemap`** — passing it silently
> switched *Follow the theme* off. `topLayers` shipped as `["lens-arcs", "sel-halo-line", "sel-halo"]`.

### 2.5b Symbology — data colours are identical in both themes

| Layer | Renderer (genuine ESRI `drawingInfo`, §5.4) | Colours |
|---|---|---|
| Counties | simple fill, outline only; selected county by `ci_selected` | outline `#8a93a6` 0.75 px; selected `#6cb6ff` 2.5 px; no fill |
| Outage areas (PG&E) | `uniqueValue` on `ci_type` (`unplanned` · `planned`) | unplanned fill `#e03131` alpha 56, outline `#e03131` 1.5 px · planned fill `#f08c00` alpha 40, outline dashed `#f08c00` 1 px · *restore time passed* adds a `#ffffff` dotted 1 px inner outline (`ci_etr_passed`) |
| Outage incidents (4 utilities) | `uniqueValue` on `UtilityCompany`, size by `ImpactedCustomers` (`sizeInfo` 5–16 px for 1–5,000) | PGE `#e03131` · SCE `#d6336c` · SDGE `#ae3ec9` · SMUD `#f08c00`; `esriSMSCircle`, white 1 px outline |
| Hospitals (HCAI, open acute) | `uniqueValue` on `ci_inside` (`inside` · `outside`) | `esriSMSSquare` `#12b886` 8 px; inside: 11 px with a `#e03131` 2 px outline |
| Water systems (overlapping) | `uniqueValue` on `ci_overlap` (`large` · `partial` · `touches`) | outline-only `#4dabf7`, 2.5 · 1.5 · 0.75 px; fill `#4dabf7` alpha 30 only for `large` |
| Power plants (operating) | simple marker, `uniqueValue` on `ci_inside` | `esriSMSDiamond` `#f5c542` 6 px; inside 10 px with `#e03131` outline |
| Transmission (context, off) | `classBreaks` on `kV_Sort` (T14) | `#8a93a6` 0.5 px < 115 kV · 1 px 115–229 · 1.5 px 230–499 · 2 px ≥ 500 |
| Fire stations (CAL FIRE active) | simple marker, `ci_inside` | `esriSMSTriangle` `#4dabf7` 6 px; inside 9 px `#e03131` outline |
| Shelters (CHHS · FEMA) | `uniqueValue` on `ci_source` | `#2f9e44` `esriSMSSquare` (CHHS) · `esriSMSDiamond` (FEMA) |
| Cascade arcs | app overlay (`lens-arcs`) | `#c9b3ff` dashed 1.5 px, opacity by tag (§2.1) |
| Selection halo | app overlay (`sel-halo`) | `#ffffff` 3 px under the feature |

Polygon fills stay at low alpha (30–56 of 255). Markers are `esriSMSCircle` / `Square` / `Diamond` /
`Triangle` only — never `esriSMSPath`.

### 2.6 `ThemeSpec`, and its measured contrast

**Visual character in two sentences.** A dark operations ledger where colour is spent on exactly one thing —
the FEMA status of each lifeline — and every colour also carries its word and a hollow-or-solid shape that
says whether a feed or a person put it there. Everything else is grey, so a red row is the only red on the
page and the eye goes to it, then to its evidence line.

```jsonc
"theme": {
  "mode": "dark",
  "colors": {
    "primary":   "#6cb6ff",
    "secondary": "#9ba6b4",
    "success":   "#57d17a",
    "info":      "#8fb4ff",
    "warning":   "#f5c542",
    "danger":    "#ff7b72",
    "light":     "#f4f5f7",
    "dark":      "#0f1216"
  },
  "fonts": { "scale": "compact" },
  "variables": { "--strata-radius-md": "8px", "--strata-motion-base": "120ms" },
  "basemap": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" }
}
```

House tokens (vanilla build) per mode — **dark** (default): `--bg #0f1216 · --panel #171b21 · --panel2
#1f242c · --border #2b313b · --fg #e8ecf1 · --muted #9ba6b4 · --accent #6cb6ff`; **light**: `--bg #f4f5f7 ·
--panel #ffffff · --panel2 #eceff3 · --border #d5dae1 · --fg #16191d · --muted #545e6b · --accent #1f5fae`.
Status **word** tokens differ per mode (below); **solid chip fills and map data colours do not**.

**Measured, not eyeballed** — WCAG 2.x relative luminance, computed 2026-10-21 on the terminal. Every
informational text clears 4.5:1 on every surface it is drawn on, in both modes; the lowest is **4.67:1**.

| Role | Dark hex | on panel | on panel2 | on bg | Light hex | on panel | on panel2 | on bg |
|---|---|---:|---:|---:|---|---:|---:|---:|
| body text | `#e8ecf1` | 14.57 | 13.14 | 15.83 | `#16191d` | 17.63 | 15.29 | 16.16 |
| muted caption | `#9ba6b4` | 7.00 | 6.32 | 7.61 | `#545e6b` | 6.58 | 5.71 | 6.03 |
| accent / link / focus | `#6cb6ff` | 8.04 | 7.26 | 8.74 | `#1f5fae` | 6.35 | 5.51 | 5.82 |
| word: Green — Minimal | `#57d17a` | 8.89 | 8.02 | 9.66 | `#1d7a3a` | 5.39 | 4.67 | 4.94 |
| word: Yellow — Moderate | `#f5c542` | 10.66 | 9.61 | 11.58 | `#7d5a00` | 6.30 | 5.46 | 5.77 |
| word: Red — Significant | `#ff7b72` | 6.85 | 6.18 | 7.45 | `#b42318` | 6.57 | 5.70 | 6.03 |
| word: Grey — Unknown | `#aab3c2` | 8.18 | 7.38 | 8.88 | `#565f6d` | 6.45 | 5.60 | 5.92 |
| word: Blue — Administrative | `#8fb4ff` | 8.34 | 7.53 | 9.07 | `#1f4fae` | 7.53 | 6.53 | 6.91 |
| "SUGGESTED" (hollow) label | `#c9d1dc` | 11.22 | 10.12 | 12.19 | `#3b4450` | 9.87 | 8.55 | 9.04 |
| "LOCAL — NOT SHARED" label | `#f0b44c` | 9.33 | 8.42 | 10.14 | `#8a5a00` | 5.93 | 5.14 | 5.43 |
| evidence stale / refresh failed | `#ff9b6a` | 8.35 | 7.53 | 9.07 | `#a03c00` | 6.69 | 5.80 | 6.13 |
| "HEURISTIC — validate with the utility" | `#c9b3ff` | 9.36 | 8.45 | 10.17 | `#5b3ea8` | 7.78 | 6.75 | 7.13 |

**Solid chips** (a recommended colour) — fill and word, identical in both modes:

| Status | Fill | Text | Contrast |
|---|---|---|---:|
| Green — Minimal | `#267d38` | `#ffffff` | 5.16 |
| Yellow — Moderate | `#f5c542` | `#1a1a1a` | 10.73 |
| Red — Significant | `#c92a2a` | `#ffffff` | 5.46 |
| Grey — Unknown | `#8a93a6` | `#111418` | 5.98 |
| Blue — Administrative | `#2f5fc4` | `#ffffff` | 5.91 |

The FEMA green the old app used (`#2b8a3e`) measures **4.37:1** under white text and is replaced by
`#267d38`. **Hollow chips** (suggested only) draw a 2 px ring in the per-mode word colour on the panel —
ring contrast 6.85–10.66 (dark) and 5.39–7.53 (light), all above the 3:1 non-text floor — and the word inside
in the same token. Primary button: `#ffffff` on `#1f5fae` **6.35:1** (light) · `#0f1216` on `#6cb6ff`
**8.74:1** (dark). The hairline border (`#2b313b` on panel 1.32:1; `#d5dae1` on white 1.41:1) carries no
information. **Colour is never the only channel**: every status carries its word and its hollow/solid shape,
on screen and in the briefing (which also prints a pattern key for monochrome printers).

Overlays drawn over the map (fusion card, cascade lens, legend, popups) paint a one-colour
`linear-gradient(C, C)` fill, not a plain colour, so Chrome's software compositor cannot punch a blank box
through the map.

### 2.7 Keyboard

`L` layers · `B` basemap · `G` legend · `F` home (the map controls) · `↑`/`↓` step lifeline rows and `Enter`
expands · `→`/`←` into / out of a lifeline's components · `R` opens *Recommend…* on the focused component ·
`J` focuses the jurisdiction select · `Esc` unwinds one thing at a time (§2.5). A focused resize grip takes
`←`/`→` (`Shift` for a bigger step).

### 2.8 Capability sweep

Every major capability, with where this design uses it **or the reason it does not**.

| Capability | Where used, or why not |
|---|---|
| `map` + standard map controls | The evidence surface, right of the ledger (§2.5). |
| `table` | The fusion strip (adopt/release on row click → zoom + flash); the fallback of both app-local widgets. |
| `feature-info` | The selected outage area's own attributes beside the lens. |
| `legend` (interactive) | The evidence key behind the cluster's legend button; filters, isolates, keeps denominators. |
| `filter` | The jurisdiction select over the counties layer (one field). |
| `button` | The two exports. Recommend / Override / Back to suggested live inside the ledger (they emit `buttonClick`). |
| `text` | Title, operational period, the notice bar — the not-of-record line lives here, never in the status line. |
| `theme-switch` | Dark (default) ↔ light; `initial: "dark"` matches `theme.mode`; the basemap pair follows. |
| `kpi` / `gauge` / `sparkline` | **Not used.** A lifeline's state is a judgement with evidence, not a value; a KPI tile would strip the evidence line and the agreement, which are the product. No trend is shown — the toolkit has no trend indicator (§1), and the old app's trend arrow is retired. |
| `chart` / `stacked-bar` / `carto` | **Not used.** Counting outages by utility or county is the watch wall's device; the board turns counts into one rate per jurisdiction. |
| `query` / `date-filter` | **Not used.** The only slices that mean anything are the jurisdiction and the lifeline. |
| `data-actions` | **Not used.** The fusion and lens rows' own click (zoom + flash) is the quick action. |
| `bookmarks` | **Not used.** The jurisdiction is the bookmark, and it is a deep link. |
| `search` / `near-me` / `directions` / routing plugin / isochrones | **Not used.** No address question (a sibling's device); **no distance is computed at all** (§2.0 rule 7), so no routing engine is implied. |
| `measure` / `draw` / `analysis` / `weighted-overlay` | **Not used.** The retired what-if sketch is the hazard analyzer's device; the cascade starts only from a published outage area. |
| Processing — point-in-polygon, overlap share | **Used, in the domain module** (§5.2): the fusion join is point-in-polygon; the water overlap tag is an area share by grid sampling; coverage shares are computed at build (§5.3). Buffer / hexbin / hotspot / overlay: **not used** — no zone is drawn and nothing is aggregated spatially. |
| `status-bar` | The lon/lat/zoom readout bottom-right (house pattern). |
| `attachment` / `elevation` / `upload` / `edit` | **Not used.** No media, no terrain question, nothing imported, and **no edit path** — the HCAI service advertises `Create,Delete,Update` and is still bound read-only (T10); §5.9's optional write-back is a plain `addFeatures` to the customer's own table, off by default, never in the loop. |
| `share` | The deep link (`?j=…&lifeline=…&outage=…`) is written by `setUrlParam`. |
| `swipe` | **Not used.** Before/after compare is the mitigation planner's device. |
| `time-slider` plugin | **Not used.** The board keeps the current operational period; replay is the operating picture's device. |
| `embed` / `video` / `image` | **Not used.** |
| Layout: `panel` | The ledger (left, resizable 300–560). |
| Layout: `section` (`mode: fixed`) | The map with its absolutely positioned fusion card, lens, legend and detail. |
| Layout: `window` / `splitter` / `grid` / `accordion` / `views` + `mapState` | **Not used.** Lifeline rows expand in place (the ledger's own disclosure); there is one working page; a `mapState` view would re-filter live layers, which the jurisdiction already does. |
| App shell: `header` / `footer` | Header (title, jurisdiction, period, feed summary, exports, theme) and footer (the feed bar). |
| App shell: `splash` | **Not used.** The not-of-record line is a persistent notice, not a dismissible splash. |
| Animation (`animate`, `autoPlay`) | **Not used, and `autoPlay` is barred** — self-advancing views are the watch wall's device. |
| DataSource linking (`sourceId` / `layerId` / `fromWidget`) | `fusion` reads `fromWidget: "ledger"`; `lens` reads `outage-areas`; `jurisdiction` filters `counties`. |
| `RestDataSource` | **Not used** — every bound source is an ArcGIS FeatureServer; the build-time `coverage-ca.json` is read once at boot. |
| `StreamDataSource` | **Not used.** "Live" means polling at a stated cadence, never push. |
| `refreshIntervalSeconds` / `timer → refresh` | Outages every 5 min; daily sources hourly (§3). |
| Triggers used | `filterChange`, `rowSelect`, `buttonClick`, `featureSelect`, `categorySelect`, `recordsChange`, `timer`. |
| Triggers not used | `extentChange` (colours never follow the pan — the wildfire scoreboard's device), `brush` / `rangeSelect` / `chartClick` (no charts), `sketchComplete` / `mapClick` (no sketch), `search`, `hover` (popups on click), `viewChange` / `pageChange` (one page, no views). |
| Actions used | `refresh`, `filter`, `zoomTo`, `flash`, `setUrlParam`, `message`, `export`. |
| Actions not used | `showHide` (no widget is shown or hidden — the lens opens on its own `refresh`), `panTo` (`zoomTo` fits), `viewInTable` (no attribute table), `showStatistics` (no KPI), `navigate` (one page), `selectByGeometry` (the cascade is computed by the domain from a published outage polygon, not from a sketch), **`updateRecord` (no write path in the loop — §5.9 is outside the bus, off by default)**. |
| Arcade `valueExpression` | **Not used.** `ci_type`, `ci_inside`, `ci_overlap`, `ci_etr_passed`, `ci_selected` are materialised by the domain module so the map, the ledger, the lens, the popups and both exports read the same value. |
| Export | **Lifeline status briefing PDF** (print sheet) and **status JSON** — the two formats this solution's write ruling names. No atlas, no feature report, no CSV. |
| Theme: structured `ThemeSpec` | §2.6, measured in both modes. |
| **i18n / bilingual** | **Deliberately not used: English-only product decision.** No `lang-switch`, no second locale, no RTL, no bilingual aliases or labels; LTR throughout. The old app's Arabic is not carried forward. |
| Backend portability | Reads only — runs identically against Strata Serve or ArcGIS. The optional write-back (§5.9) is ArcGIS-only and asserts it. |

### 2.9 New widgets — §10.3 blocks, each with a fallback that ships

All three are app-local (`<StrataApp registry={…}>` on the React path; plain modules in the house build),
emit only existing trigger types with their own `id`, read data through their `dataSource`, and are styled
with `--strata-*` tokens only.

**1 · `lifeline-ledger`** — the eight rows, their 30 components, suggestions, recommendations, agreement.
- *Props:* `toolkit` (`"2.1"`), `store` (`"local"`), `label`, `thresholdsPer1000` `{moderate, significant}`,
  `coverageMinShare`, `staleAfterMinutes`.
- *Reads:* the jurisdiction (`filterChange` on `counties`), the outage sources, the asset sources, the
  build-time coverage table.
- *Emits:* `rowSelect` `{ layerId, oids }` for a lifeline row (empty `oids` = release); `buttonClick` for
  Recommend / Override / Back to suggested; **publishes the fusion rows as an output** (`recordsChange`).
- *Honours:* `refresh`, `export` (briefing / JSON).
- *Fallback:* one `table` of eight rows (`lifeline · suggested · recommended · evidence · agreement`) bound
  to the ledger model's output, a second `table` of 30 component rows, a `text` line *"Recommendations need
  the lifeline-ledger widget — this view is read-only"*; the suggestions, evidence and ages are unchanged.

**2 · `cascade-lens`** — what a selected outage area touches next.
- *Props:* `tiers` `{large, partial}`, `hop2From`, `banner`.
- *Reads:* the selected outage area (`featureSelect` on `outage-areas`), hospitals, plants, stations,
  shelters, water systems.
- *Emits:* `rowSelect` `{ layerId, oids }` per item (empty = release).
- *Honours:* `refresh`.
- *Fallback:* a `table` over an output source of lens rows (`hop · kind · item · tag · layer`) with the
  banner as a `text` above it; arcs not drawn, and the caption says so.

**3 · `feed-bar`** — the feeds' freshness, gaps and gates.
- *Props:* `summary` (header pill or full footer), `sources`, `gated`.
- *Emits:* `rowSelect` for a feed row.
- *Fallback:* a `text` widget re-rendered by `timer → refresh`, listing each source's time of record, time of
  fetch, measured cadence, last error — and each gated feed with its citation.

### 2.10 Designed states and exports — the exact copy

**Ledger.**
- Loading: *"Reading the Cal OES outage feed…"* (each row shows *"checking…"* until its sources answer; a
  row is never blank).
- First run: every lifeline *"◌ not assessed this period"*; Energy · Power Grid's evidence line filled.
- Empty outage feed (quiet): *"No outages reported in Calaveras County by the 4 reporting utilities (PG&E,
  SCE, SDG&E, SMUD), as of 12:56Z (fetched 13:04Z; publishes every 15 min, measured)."* → with full
  coverage that is a Green suggestion, with partial coverage no suggestion.
- Failed with last-good: rows keep their evidence; the feed bar reads *"refresh failed 14:07 — showing data
  fetched 13:56"*; once the newest time of record is older than 40 min the Power Grid suggestion is withdrawn:
  *"Evidence stale — last good fetch 13:56 PDT. No suggestion."*
- Failed with nothing ever loaded: *"The Cal OES outage feed did not answer at 14:07. Retrying every 60 s.
  Nothing is suggested rather than something invented."*
- A no-feed component: *"◌ NO FEED HERE — needs report. Fuel: the national alternative-fuel station API
  needs a key; no keyless California fuel-status feed was found."* Each component's citation is in §3.2.
- Partial coverage: *"No suggestion — partial coverage. Not in the outage feed: Los Angeles Department of
  Water & Power (11.83 % of the county's area), Glendale Water & Power (0.75 %), Pasadena Water & Power
  (0.56 %). Territories as published 2024-08-28."*
- Planned outages: *"Planned outages (not counted): 642 customers — planned work is the pre-incident
  baseline."*
- Restore time: *"9 of 30 outage areas are still Active past their estimated restore time — restore times
  are the utilities' estimates, not this board's."*

**Recommendation dialog** (the toolkit's six parts, slide 23). Required: *Status* (Green · Yellow · Red ·
Grey · Blue) · *By* (initials, role — typed; no login exists). Optional: *Impacts* · *Actions* · *Limiting
factors* · *Estimated time to status change* (free text — never prefilled from a utility's restore time,
T3). *Override reason* is required when the status differs from the suggestion. Printed in the dialog:
*"This is the infrastructure branch's recommendation for this operational period. It is held in this
browser — LOCAL — NOT SHARED — and leadership validates lifeline status in the EOC's own system."* Each
saved entry: `14:10 PDT · J.M., Infrastructure Branch · Energy / Power Grid · Green · agrees · LOCAL — NOT
SHARED`. Entries are superseded, never deleted (the history is kept and exported).

**Fusion strip.** *"Inside current outage areas (PG&E areas only — SCE, SDG&E and SMUD publish points, not
areas): ✚ 0 of 454 open acute hospitals · ⚡ 2 of 2,082 operating plants · ▲ 0 of 931 CAL FIRE stations
(not every municipal station) · ■ 0 of 1 open shelters · ▢ 14 drinking-water systems overlap (2 large · 0
partial · 12 touches). Backup power is not published for any asset."*

**Cascade lens.** Header: the banner (§2.1) + *"Area <IncidentId> · <County> · PG&E · <n> customers ·
<Unplanned|Planned> · started <t> · estimated restore <t> | restore time passed"*. Empty: *"Nothing inside
or overlapping this outage area among the bound lifeline assets."* Each item: *"⚡ Drum #1 — inside the
outage area · geographic"* · *"▢ CITY OF FRESNO — touches (≈ 0.005 % of its service area) · geographic ·
9 hospitals in its service area not listed (show)"* · *"✚ <hospital> — in the service area of <system>
(partial) · physical, inferred — validate with the utility"*.

**Lifeline status briefing (print sheet → PDF).** Shaped on the Senior Leadership Brief, Tier I and II.
- Banner, top and bottom of every page: **"LOCAL — NOT SHARED · NOT THE LIFELINE STATUS OF RECORD —
  leadership validates lifeline status in the EOC's own system · prepared in Lifelines"**.
- Header: jurisdiction · operational period (from–to) · prepared at · prepared by (the last recommender) ·
  *"Suggestion thresholds set by this app, not by FEMA: Moderate ≥ 5, Significant ≥ 25 unplanned customers
  without power per 1,000 residents."*
- **Tier I grid** — eight rows in the toolkit order: lifeline · recommended colour (word + fill + pattern) or
  *"not assessed"* · suggested colour or *"no suggestion — <reason>"* · agreement · impacts · actions ·
  limiting factors.
- **Tier II grid** — per assessed component: component · status · impacts · actions · limiting factors ·
  **estimated time to status change** (the person's text, or *"not stated"*).
- **Evidence** — for every component with evidence: the measured impact, rate, coverage, time of record,
  time of fetch, measured cadence and the publisher's claimed cadence; exposure counts with their caveat;
  gated and no-feed components with their citations.
- **Map** — the jurisdiction with outage areas and the assets inside, legend and attribution
  (`map.getCanvas().toDataURL()` with `preserveDrawingBuffer: true`).
- Footer: the notice-bar text verbatim, the data attributions, *"Exposure is co-location, not impact. The
  cascade is heuristic: geographic co-location, not network topology."*

**Status JSON** (`lifelines-<jurisdiction>-<yyyymmddThhmm>.json`):

```jsonc
{
  "format": "lifeline-status/1",
  "notice": "LOCAL — NOT SHARED. Not the lifeline status of record — leadership validates lifeline status in the EOC's own system. Prepared in a browser; nothing here was sent anywhere.",
  "toolkit": "FEMA Community Lifelines Toolkit 2.1 (July 2023)",
  "exportedAt": "2026-10-21T14:30:00-07:00",
  "jurisdiction": { "name": "Calaveras", "fips": "009", "population": 44650, "populationSource": "CA_Counties.Population (vintage not stated by the layer)" },
  "operationalPeriod": { "id": "P0", "start": "2026-10-21T07:00:00-07:00", "end": "2026-10-21T19:00:00-07:00" },
  "thresholds": { "per1000Residents": { "moderate": 5, "significant": 25 }, "setBy": "this app, not FEMA" },
  "lifelines": [
    { "id": "energy", "name": "Energy",
      "recommended": { "status": "green", "by": "…", "at": "…" },
      "suggested": null, "suggestedReason": "Fuel has no keyless feed — no lifeline suggestion",
      "components": [
        { "id": "power-grid", "name": "Power Grid",
          "suggested": { "status": "green", "rule": "rate < 5 and coverage full",
                         "measured": { "unplannedCustomersOut": 134, "plannedCustomersOut": 0, "per1000Residents": 3.0,
                                       "source": "Cal OES Power Outage Incidents", "timeOfRecord": "2026-10-21T12:56:10Z",
                                       "timeOfFetch": "2026-10-21T13:04:09Z", "cadenceMeasuredMin": 15, "cadenceClaimedMin": 15, "cdnCacheSeconds": 300 },
                         "coverage": { "full": true, "outsideFeed": [] } },
          "exposure": [ { "asset": "open acute hospitals", "inside": 0, "of": 454, "caveat": "outage areas cover PG&E only; backup power not published" } ],
          "assessment": { "status": "green", "impacts": "…", "actions": "…", "limitingFactors": "…", "etaToStatusChange": "…", "by": "…", "at": "…", "agreement": "agrees" },
          "history": [] },
        { "id": "fuel", "name": "Fuel", "suggested": null, "noFeed": "the national alternative-fuel station API needs a key; no keyless California fuel-status feed", "assessment": null }
      ] }
  ]
}
```

The Calaveras figures above are the ones §4 returned at 13:05Z; `recommended`, `assessment` and `history`
are empty in a real export until an operator writes to them.

## 3. Data sources

Every layer the app binds, with the trap that governs it (numbered in §4). All are **keyless**, all answer a
browser `GET` with CORS, all were probed on 2026-10-21. Everything is reprojected to EPSG:4326 on the way in
(`outSR=4326`). **The OID is read from each layer's own metadata at boot — never assumed** (T10, T11, T20).

### 3.1 The bound layers

| Role | Authority | URL | Fields used | Vintage / time field | Poll | Empty state | Trap |
|---|---|---|---|---|---|---|---|
| **Outage incidents** — the measured impact (Energy · Power Grid), all four reporting utilities | Cal OES — "Statewide Power Outages (Public View)" | `https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/Power_Outages_%28View%29/FeatureServer/0` | `UtilityCompany`, `ImpactedCustomers`, `County`, `OutageType`, `OutageStatus`, `StartDate`, `EstimatedRestoreDate`, `IncidentId` | live; publishes every **15 min (measured)**; time of record = the response's `Last-Modified` (= `editingInfo.lastEditDate`); epoch-ms UTC dates | 5 min | `200` `features: []` → *"No outages reported in <J> by the 4 reporting utilities"* | T1 T2 T3 T4 T5 T22 |
| **Outage areas** — exposure and the cascade's start (PG&E only) | Cal OES (same item) | `…/Power_Outages_%28View%29/FeatureServer/1` | `OBJECTID`, `UtilityCompany`, `ImpactedCustomers`, `County`, `OutageType`, `OutageStatus`, `StartDate`, `EstimatedRestoreDate`, `IncidentId` | as above | 5 min | `features: []` → fusion strip *"no outage areas published"* | T1 T2 T3 T4 T22 |
| **Outages by county** — cross-check only (never displayed as a second figure) | Cal OES (same item) | `…/Power_Outages_%28View%29/FeatureServer/2` | `NAME`, `Number_Impacted_Customers`, `Impacted_Customers_Planned`, `Impacted_Cutomers_Not_Planned` (sic) | as above | 5 min (live suite only) | 58 rows always; zeros | T5 T6 |
| **Counties** — jurisdiction geometry and the population baseline | California Geoportal — `Boundaries/CA_Counties` | `https://services.gis.ca.gov/arcgis/rest/services/Boundaries/CA_Counties/FeatureServer/0` | `County`, `FIPS`, `Population` | static; **population vintage not stated by the layer** | once | — | T5 T9 |
| **Electric territories, investor-owned** — the coverage test | Cal OES (CEC-derived), item edited 2024-08-28 | `https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/CAInvestorOwnedUtilityServiceTerritories_ExportFeatures/FeatureServer/1` | `Name` | static (2024-08-28) | **build time** → `coverage-ca.json` (§5.3) | — | T7 T8 |
| **Electric territories, publicly owned / co-op** — the coverage test | Cal OES (CEC-derived), item edited 2024-08-28 | `https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/CANonInvestorOwnedUtilityServiceTerritories_ExportFeatures/FeatureServer/1` | `Utility`, `Type` | static (2024-08-28) | build time | — | T7 T8 |
| **Hospitals** — Health · Medical Care exposure | HCAI — Current Healthcare Facility Listing | `https://services5.arcgis.com/fMBfBrOnc6OOzh7V/arcgis/rest/services/Current_Healthcare_Facility_Listing/FeatureServer/0` — where `LICENSE_CATEGORY_DESC='General Acute Care Hospital' AND FACILITY_STATUS_DESC='Open' AND LATITUDE<>0` | `ObjectId`, `FACILITY_NAME`, `COUNTY_NAME`, `ER_SERVICE_LEVEL_DESC`, `TOTAL_NUMBER_BEDS` | weekly-ish; `dataLastEditDate` 2026-10-14 | 60 min | 454 rows; never empty | T10 |
| **Drinking-water systems** — Water · Potable Water exposure and cascade hop 1 | State Water Board, Division of Drinking Water — System Area Boundary Layer | `https://gispublic.waterboards.ca.gov/portalserver/rest/services/Drinking_Water/California_Drinking_Water_System_Area_Boundaries/FeatureServer/0` — queried **by geometry** (each outage area, `esriSpatialRelIntersects`) | `OBJECTID_1`, `WATER_SYSTEM_NUMBER`, `WATER_SYSTEM_NAME`, `POPULATION`, `SERVICE_CONNECTIONS`, `COUNTY` — **never** `AC_PHONE_NUMBER`, `AC_EMAIL` | maintained (edits to 2026-10-19) | with each outage refresh | 0 overlapping → *"no drinking-water service area overlaps an outage area"* | T11 T12 |
| **Power plants** — Energy · Power Grid exposure | California Energy Commission | `https://services3.arcgis.com/bWPjFyq029ChCGur/arcgis/rest/services/Power_Plant/FeatureServer/0` — where `Retired_Plant=0` | `OBJECTID`, `PlantName`, `PriEnergySource`, `Capacity_Latest`, `County` | 2026-06-12 | once | — | T13 |
| **Transmission** — Energy context (off by default) | California Energy Commission | `https://services3.arcgis.com/bWPjFyq029ChCGur/arcgis/rest/services/Transmission_Line/FeatureServer/2` | `kV_Sort`, `kV`, `Owner`, `Status` | 2025-07-10 | once (4 pages) | — | T14 |
| **Open shelters (state)** — Food, Hydration, Shelter · Shelter | CHHS — "California Open Shelters" | `https://services7.arcgis.com/vA61DZby76ncaItU/arcgis/rest/services/Open_Shelters_Public/FeatureServer/0` | `name`, `city`, `county`, `site_type`, `report_date` | daily, rebuilt 07:00 PT, open as of the previous day | 60 min | **`count 0` today — a real empty state** | T20 |
| **Open shelters (national)** | FEMA ESF-6 Open Shelters | `https://gis.fema.gov/arcgis/rest/services/NSS/OpenShelters/FeatureServer/0` — where `state='CA'` | `objectid`, `shelter_name`, `city`, `shelter_status`, `org_name` | no `editingInfo` — time of fetch only | 60 min | 0 CA rows → empty | T20 |
| **Fire stations** — Safety and Security · Fire Service exposure | CAL FIRE — Facilities for Wildland Fire Protection, Public View | `https://services1.arcgis.com/jUJYIo9tSA7EHvfZ/arcgis/rest/services/CAL_FIRE_Facilities_for_Wildland_Fire_Protection_-_Public_View/FeatureServer/0` — where `TYPE LIKE 'FS%' AND FACILITY_STATUS='Active'` | `OBJECTID`, `NAME`, `TYPE`, `COUNTY`, `OWNER` | 2026-08-05 | once | — | T21 |

**Attribution line** (map credits, briefing footer): *Cal OES · California Geoportal · HCAI · State Water
Resources Control Board (Division of Drinking Water) · California Energy Commission · CHHS · FEMA ESF-6 ·
CAL FIRE · basemap © its provider (from the catalog's own credit).*

**Licences, as the items state them.** Cal OES outage layers: public, *"for use by Cal OES personnel and
supporting partners to conduct emergency management operations"* — the board is exactly that use, and
credits Cal OES. HCAI: blank on this item; its sibling asks *"Provide attribution to HCAI/OSHPD
(hcai.ca.gov)"*, which the board does. SWRCB: *"service areas may change without notice"*. CEC: its
conditions of use (energy.ca.gov). CHHS Open Shelters: *"provided AS-IS · not to be aggregated"* — its rows are
shown beside FEMA's, labelled by source, never merged. CAL FIRE: no warranty on accuracy.

### 3.2 Considered and not bound — each with its reason (each is a "no feed here" citation on screen)

| Feed / component | Why not | Shown on the board as |
|---|---|---|
| CEC Substations (`Substation/0`) | **Token-gated** — HTTP 200 carrying `{"error":{"code":499,"message":"Token Required"}}` (T15). OSM substations via Overpass are an intermittent substitute and are not substituted | Feed bar: *"⊘ Substations — token-gated (CEC). Not substituted."* |
| Cal OES PSPS — Active (Public) / Current (Public) | Active is a **2021 fossil** (1 row, loaded 2021-04-14, T16); Current is **token-gated** (T15) | Energy · Power Grid sub-line: *"⊘ PSPS: no live keyless feed (2021 snapshot / token-gated)."* Planned outages in the incident feed include routine maintenance and are **not** PSPS |
| Cal OES `Hospitals` | **Token-gated** since August 2026 (T15); HCAI replaces it | not shown; HCAI is the hospital source |
| HIFLD NASA mirror | **Dead** — no IPv4 address (T19) | not shown |
| CAISO Today's Outlook (grid condition) | Keyless and live, but **no CORS** (`OPTIONS` 403); the house server opens no sockets, so nothing can proxy it (T17) | Feed bar: *"⊘ CAISO grid condition — not browser-readable."* |
| Fuel — alternative-fuel stations (NREL / now `developer.nlr.gov`) | **Needs an API key** (T18); no keyless California fuel-status feed found | Energy · Fuel: *"NO FEED HERE — needs report"* |
| Communications — all five components | The FCC's DIRS publishes non-operational cell sites per county **per activation**, not as a live feed, and its raw data is restricted; no keyless browser-readable source for LMR, PSAP, alerting capability, finance or broadcast status | each component: *"NO FEED HERE — needs report (FCC DIRS is per activation and restricted)"* |
| Transportation — Caltrans Lane Closure System | Keyless and CORS-open, but it is **planned work** (8,472 of 11,038 statewide rows start in the future): the pre-incident baseline, not an impact. Emergency closures (CHP / QuickMap) have no keyless browser-readable feed | each component: *"NO FEED HERE — needs report (planned lane closures are the baseline, not an impact)"* |
| Hazardous Materials — both components | No keyless live release or facility-status feed was recorded | *"NO FEED HERE — needs report"* |
| Water Systems — system **status** | SABL publishes service areas, not operating status; no system-status feed exists | Potable Water carries **exposure only**; Wastewater: *"NO FEED HERE — needs report"* |
| HCAI `facilitylist` | A seismic subset (1,686 rows, 431 acute hospitals), not the facility spine | not shown |
| USACE National Inventory of Dams API | Per-dam JSON, no CORS, bulk routes unstable — and not a lifeline status | not shown |

## 4. Verify each URL first (terminal)

Every response below is **literal terminal output**, run on **2026-10-21 between 13:04Z and 13:27Z** from a
Windows workstation (Git-Bash, Python 3.12 `urllib`, curl; §4.6–§4.7 need `pip install shapely pyproj`). The
probe scripts are printed in §4.0 so a builder can re-run them; re-run them before building — the numbers
will have moved. Section headers in the captures used `·` and `—`; the first terminal printed them as `�`
(a console code-page artefact, not data) and they are shown here as the characters the script wrote. Blocks
marked **shared probe** are the category's double-probe of the same morning, pasted verbatim. Traps are
numbered **T1…T22** inline; §4.10 indexes them.

### 4.0 The probe scripts (save beside each other; `python -I probe.py <part>`)

`probe.py` holds the helpers and the parts `outages` · `territory` · `baseline` · `assets` · `fusion` ·
`gated` · `liveness`; `cascade.py`, `coverage.py` and `shares.py` reuse its helpers. Every request carries
`Origin: http://localhost:8041` and a Chrome User-Agent, so each printed `ACAO` is what a browser on the house
server would get.

```python
import json, sys, urllib.request, urllib.parse, datetime as D, collections

ORIGIN = "http://localhost:8041"
UA = "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/130.0 Safari/537.36"
OUT = "https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/Power_Outages_%28View%29/FeatureServer"
IOU = "https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/CAInvestorOwnedUtilityServiceTerritories_ExportFeatures/FeatureServer/1"
POU = "https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/CANonInvestorOwnedUtilityServiceTerritories_ExportFeatures/FeatureServer/1"
SCOUT = "https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/California_Electric_Utility_Service_Territory_SCOUT/FeatureServer"
CNTY = "https://services.gis.ca.gov/arcgis/rest/services/Boundaries/CA_Counties/FeatureServer/0"
HCAI = "https://services5.arcgis.com/fMBfBrOnc6OOzh7V/arcgis/rest/services/Current_Healthcare_Facility_Listing/FeatureServer/0"
SABL = "https://gispublic.waterboards.ca.gov/portalserver/rest/services/Drinking_Water/California_Drinking_Water_System_Area_Boundaries/FeatureServer/0"
PLANT = "https://services3.arcgis.com/bWPjFyq029ChCGur/arcgis/rest/services/Power_Plant/FeatureServer/0"
TX = "https://services3.arcgis.com/bWPjFyq029ChCGur/arcgis/rest/services/Transmission_Line/FeatureServer/2"
CHHS = "https://services7.arcgis.com/vA61DZby76ncaItU/arcgis/rest/services/Open_Shelters_Public/FeatureServer/0"
FEMA = "https://gis.fema.gov/arcgis/rest/services/NSS/OpenShelters/FeatureServer/0"
FAC = "https://services1.arcgis.com/jUJYIo9tSA7EHvfZ/arcgis/rest/services/CAL_FIRE_Facilities_for_Wildland_Fire_Protection_-_Public_View/FeatureServer/0"

def now(): return D.datetime.now(D.UTC).strftime("%Y-%m-%dT%H:%M:%SZ")
def iso(ms): return D.datetime.fromtimestamp(ms/1000, D.UTC).isoformat().replace("+00:00","Z") if ms else None

def get(url, params=None, post=False, raw=False, timeout=90):
    data = None
    if params is not None:
        enc = urllib.parse.urlencode(params)
        if post: data = enc.encode()
        else: url = url + "?" + enc
    req = urllib.request.Request(url, data=data, headers={"Origin": ORIGIN, "User-Agent": UA})
    with urllib.request.urlopen(req, timeout=timeout) as r:
        body = r.read(); h = {k.lower(): v for k, v in r.headers.items()}
        if raw: return r.status, h, body
        return json.loads(body), h

def meta(url, label):
    d, h = get(url, {"f": "json"})
    if "error" in d:
        print(f"{label}: HTTP 200 body error {json.dumps(d['error'])}"); return d
    e = d.get("editingInfo") or {}
    oidt = [f["name"] for f in d.get("fields", []) if f["type"] == "esriFieldTypeOID"]
    print(f"{label}: name {d.get('name')!r} | objectIdField {d.get('objectIdField')!r} | OID-typed {oidt} | {d.get('geometryType')} | maxRecordCount {d.get('maxRecordCount')} | capabilities {d.get('capabilities')} | wkid {(d.get('extent') or {}).get('spatialReference',{}).get('latestWkid') or (d.get('extent') or {}).get('spatialReference',{}).get('wkid')}")
    if e: print(f"   lastEditDate {iso(e.get('lastEditDate'))} | dataLastEditDate {iso(e.get('dataLastEditDate'))}")
    print("   fields: " + ", ".join(f"{f['name']}:{f['type'].replace('esriFieldType','')}" for f in d.get("fields", [])))
    print(f"   ACAO {h.get('access-control-allow-origin')!r} | Last-Modified {h.get('last-modified')}")
    return d

def q(url, **p):
    p.setdefault("f", "json")
    d, _ = get(url + "/query", p, post=True)
    return d

def count(url, where="1=1", **p):
    return q(url, where=where, returnCountOnly="true", **p)

def feats(url, where="1=1", fields="*", **p):
    p.setdefault("outSR", "4326"); p.setdefault("returnGeometry", "true")
    d = q(url, where=where, outFields=fields, **p)
    if "error" in d: raise SystemExit(f"error {d}")
    return d.get("features", []), d.get("exceededTransferLimit")

# ---- geometry helpers (ray casting on Esri rings, outSR 4326)
def pip(x, y, rings):
    inside = False
    for ring in rings:
        n = len(ring); j = n - 1
        for i in range(n):
            xi, yi = ring[i]; xj, yj = ring[j]
            if (yi > y) != (yj > y) and x < (xj - xi) * (y - yi) / (yj - yi) + xi: inside = not inside
            j = i
    return inside

def section(t): print(f"\n## {t}  {now()}")

which = sys.argv[1] if len(sys.argv) > 1 else "all"

if which in ("all", "outages"):
    section("P1 · Cal OES Power Outage Areas /1, Incidents /0, by County /2")
    for lid, lab in ((1, "/1 Areas"), (0, "/0 Incidents"), (2, "/2 by County")):
        meta(f"{OUT}/{lid}", lab)
        c = count(f"{OUT}/{lid}"); ids = q(f"{OUT}/{lid}", where="1=1", returnIdsOnly="true")
        print(f"   count {c.get('count')} | ids {len(ids.get('objectIds') or [])} objectIdFieldName {ids.get('objectIdFieldName')!r}")
    fs, ex = feats(f"{OUT}/1", fields="UtilityCompany,ImpactedCustomers,County,OutageStatus,OutageType,StartDate,EstimatedRestoreDate,IncidentId", returnGeometry="false")
    print(f"/1 features {len(fs)} exceededTransferLimit {ex}")
    print("/1 by UtilityCompany", collections.Counter(f['attributes']['UtilityCompany'] for f in fs).most_common())
    print("/1 by OutageType", collections.Counter(f['attributes']['OutageType'] for f in fs).most_common())
    print("/1 newest StartDate", iso(max(f['attributes']['StartDate'] for f in fs)) if fs else None)
    print("/1 where EstimatedRestoreDate < CURRENT_TIMESTAMP AND OutageStatus='Active' ->", count(f"{OUT}/1", "EstimatedRestoreDate < CURRENT_TIMESTAMP AND OutageStatus='Active'").get("count"))
    fs0, ex0 = feats(f"{OUT}/0", fields="UtilityCompany,ImpactedCustomers,County,OutageType,OutageStatus,StartDate,EstimatedRestoreDate", returnGeometry="false")
    print(f"/0 features {len(fs0)} exceededTransferLimit {ex0}")
    byu = collections.defaultdict(lambda: [0, 0])
    for f in fs0:
        a = f['attributes']; byu[a['UtilityCompany']][0] += 1; byu[a['UtilityCompany']][1] += a['ImpactedCustomers'] or 0
    print("/0 by UtilityCompany [incidents, ImpactedCustomers]", sorted(byu.items(), key=lambda kv: -kv[1][1]))
    print("/0 ImpactedCustomers total", sum(v[1] for v in byu.values()))
    print("/0 by OutageType", collections.Counter(f['attributes']['OutageType'] for f in fs0).most_common())
    print("/0 County null/blank", sum(1 for f in fs0 if not (f['attributes']['County'] or '').strip()))
    print("/0 County values sample", sorted({(f['attributes']['County'] or '') for f in fs0})[:12])
    print("/0 where EstimatedRestoreDate < CURRENT_TIMESTAMP ->", count(f"{OUT}/0", "EstimatedRestoreDate < CURRENT_TIMESTAMP").get("count"))
    s = q(f"{OUT}/0", where="1=1", outStatistics=json.dumps([{"statisticType": "sum", "onStatisticField": "ImpactedCustomers", "outStatisticFieldName": "cust"}, {"statisticType": "count", "onStatisticField": "OBJECTID", "outStatisticFieldName": "n"}]))
    print("/0 outStatistics", json.dumps(s.get("features")))
    c2, _ = feats(f"{OUT}/2", fields="NAME,Number_Impacted_Customers,Number_Incidents,Impacted_Customers_Planned,Impacted_Cutomers_Not_Planned", returnGeometry="false")
    print(f"/2 rows 1=1: {len(c2)} | with Number_Incidents>0: {sum(1 for f in c2 if (f['attributes']['Number_Incidents'] or 0) > 0)}")
    top = sorted(c2, key=lambda f: -(f['attributes']['Number_Impacted_Customers'] or 0))[:6]
    for f in top: print("   /2", json.dumps(f['attributes']))
    print("/2 NAME sample", sorted(f['attributes']['NAME'] for f in c2)[:5], "…")
    print("/2 sum Number_Impacted_Customers", sum(f['attributes']['Number_Impacted_Customers'] or 0 for f in c2))
    e = q(f"{OUT}/1", where="County='ALPINE_NONE'", outFields="*")
    print("EMPTY-STATE /1 where County='ALPINE_NONE' ->", json.dumps({k: e[k] for k in ('objectIdFieldName', 'features') if k in e}))

if which in ("all", "territory"):
    section("P2 · Electric utility service territories (IOU /1, POU /1, SCOUT) — the coverage test")
    for u, lab in ((IOU, "IOU /1"), (POU, "POU /1")):
        meta(u, lab)
        fs, ex = feats(u, returnGeometry="false")
        print(f"   features {len(fs)} exceededTransferLimit {ex}")
        keys = list(fs[0]['attributes'].keys()) if fs else []
        nm = [k for k in keys if k.lower() in ("name", "utility", "acronym", "type")]
        for f in fs[:60]: print("     ", json.dumps({k: f['attributes'][k] for k in nm}))
    d, h = get(SCOUT, {"f": "json"})
    print("SCOUT service:", json.dumps({k: d.get(k) for k in ("layers", "error")})[:600], "| ACAO", h.get("access-control-allow-origin"))

if which in ("all", "baseline"):
    section("P3 · CA Counties — jurisdiction geometry and the population baseline")
    meta(CNTY, "CA_Counties/0")
    fs, ex = feats(CNTY, fields="County,FIPS,Population", returnGeometry="false")
    print(f"   features {len(fs)} exceededTransferLimit {ex} | Population sum {sum(f['attributes']['Population'] or 0 for f in fs):.0f} | null {sum(1 for f in fs if f['attributes']['Population'] is None)}")
    for n in ("Alpine", "Butte", "Los Angeles", "Sacramento", "Imperial", "Humboldt"):
        print("   ", json.dumps([f['attributes'] for f in fs if f['attributes']['County'] == n][0]))

if which in ("all", "assets"):
    section("P4 · Lifeline assets — HCAI, SABL, CEC plants + transmission, shelters, CAL FIRE facilities")
    meta(HCAI, "HCAI Current_Healthcare_Facility_Listing/0")
    W = "LICENSE_CATEGORY_DESC='General Acute Care Hospital' AND FACILITY_STATUS_DESC='Open'"
    print("   count 1=1", count(HCAI).get("count"), "| GAC open", count(HCAI, W).get("count"), "| GAC open AND LATITUDE<>0", count(HCAI, W + " AND LATITUDE<>0").get("count"), "| any LATITUDE=0 OR NULL", count(HCAI, "LATITUDE=0 OR LATITUDE IS NULL OR LONGITUDE=0").get("count"))
    s = q(HCAI, where=W, groupByFieldsForStatistics="ER_SERVICE_LEVEL_DESC", outStatistics=json.dumps([{"statisticType": "count", "onStatisticField": "ObjectId", "outStatisticFieldName": "n"}]))
    print("   GAC open by ER_SERVICE_LEVEL_DESC", json.dumps([f['attributes'] for f in s.get('features', [])]))
    meta(SABL, "SABL/0")
    print("   count", count(SABL).get("count"))
    s = q(SABL, where="1=1", outStatistics=json.dumps([{"statisticType": "count", "onStatisticField": "OBJECTID_1", "outStatisticFieldName": "n"}]))
    print("   outStatisticFieldName 'n' comes back as:", json.dumps(s.get("features")))
    r, _ = get(SABL + "/query", {"where": "1=1", "outFields": "OBJECTID_1,OBJECTID,WATER_SYSTEM_NUMBER", "returnGeometry": "false", "resultRecordCount": "3", "orderByFields": "OBJECTID_1", "f": "json"})
    print("   OBJECTID_1 vs OBJECTID:", json.dumps([f['attributes'] for f in r.get('features', [])]))
    meta(PLANT, "CEC Power_Plant/0")
    print("   count", count(PLANT).get("count"), "| Retired_Plant=0", count(PLANT, "Retired_Plant=0").get("count"))
    meta(TX, "CEC Transmission_Line/2")
    print("   count", count(TX).get("count"))
    meta(CHHS, "CHHS Open_Shelters_Public/0"); print("   count", count(CHHS).get("count"))
    meta(FEMA, "FEMA NSS/OpenShelters/0"); print("   count", count(FEMA).get("count"), "| state='CA'", count(FEMA, "state='CA'").get("count"))
    meta(FAC, "CAL FIRE Facilities public view/0")
    print("   count", count(FAC).get("count"), "| TYPE LIKE 'FS%' AND FACILITY_STATUS='Active'", count(FAC, "TYPE LIKE 'FS%' AND FACILITY_STATUS='Active'").get("count"))

if which in ("all", "fusion"):
    section("P5 · Fusion + cascade on today's outage areas (client point-in-polygon; server intersects for water)")
    areas, ex = feats(f"{OUT}/1", fields="OBJECTID,UtilityCompany,ImpactedCustomers,County,IncidentId,OutageType")
    print(f"outage areas {len(areas)} exceededTransferLimit {ex}")
    hosp, ex = feats(HCAI, "LICENSE_CATEGORY_DESC='General Acute Care Hospital' AND FACILITY_STATUS_DESC='Open' AND LATITUDE<>0", "ObjectId,FACILITY_NAME,COUNTY_NAME,ER_SERVICE_LEVEL_DESC")
    print(f"GAC hospitals fetched {len(hosp)} exceededTransferLimit {ex}")
    plants, ex = feats(PLANT, "Retired_Plant=0", "OBJECTID,PlantName,PriEnergySource,Capacity_Latest")
    print(f"operating plants fetched {len(plants)} exceededTransferLimit {ex}")
    fac, ex = feats(FAC, "TYPE LIKE 'FS%' AND FACILITY_STATUS='Active'", "OBJECTID,NAME,COUNTY")
    print(f"active CAL FIRE stations fetched {len(fac)}")
    tot = collections.Counter(); hits = collections.defaultdict(list)
    water_ids = set(); water_pop = 0
    for a in areas:
        rings = a['geometry']['rings']; aid = a['attributes']['OBJECTID']
        for lab, pts, key in (("hospital", hosp, "FACILITY_NAME"), ("plant", plants, "PlantName"), ("station", fac, "NAME")):
            for p in pts:
                if pip(p['geometry']['x'], p['geometry']['y'], rings): tot[lab] += 1; hits[lab].append((aid, p['attributes'][key]))
        r = q(SABL, geometry=json.dumps({"rings": rings, "spatialReference": {"wkid": 4326}}), geometryType="esriGeometryPolygon", inSR="4326", spatialRel="esriSpatialRelIntersects", where="1=1", outFields="OBJECTID_1,WATER_SYSTEM_NUMBER,WATER_SYSTEM_NAME,POPULATION", returnGeometry="false")
        if "error" in r: print("SABL intersect error", r["error"]); break
        for f in r.get("features", []):
            if f['attributes']['OBJECTID_1'] not in water_ids:
                water_ids.add(f['attributes']['OBJECTID_1']); water_pop += f['attributes']['POPULATION'] or 0
    print("inside current outage areas:", dict(tot))
    for lab in hits: print(f"   {lab}s:", hits[lab][:8], "…" if len(hits[lab]) > 8 else "")
    print(f"drinking-water systems whose service area intersects an outage area: {len(water_ids)} (POPULATION sum {water_pop})")

if which in ("all", "gated"):
    section("P6 · Gated / dead / no-CORS lanes (re-test)")
    for u, lab in ((
        "https://services3.arcgis.com/bWPjFyq029ChCGur/arcgis/rest/services/Substation/FeatureServer/0", "CEC Substation/0"),
        ("https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/Hospitals/FeatureServer/0", "Cal OES Hospitals/0"),
        ("https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/Statewide_PSPS_Current_Active_Outage_Areas_%28Public%29/FeatureServer/0", "PSPS Current (Public)/0")):
        try:
            st, h, b = get(u, {"f": "json"}, raw=True); print(f"{lab}: HTTP {st} ACAO {h.get('access-control-allow-origin')!r} body {b[:140].decode(errors='replace')}")
        except Exception as ex: print(f"{lab}: EXC {ex!r}")
    u = "https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/Statewide_PSPS_Active_Outage_Areas_%28Public%29/FeatureServer/0"
    d = meta(u, "PSPS Active (Public)/0"); print("   count", count(u).get("count"))
    for u, lab in (("https://www.caiso.com/outlook/current/stats.txt", "CAISO stats.txt"), ("https://developer.nlr.gov/api/alt-fuel-stations/v1.json?state=CA&limit=1", "NREL AFDC (no key)")):
        try:
            st, h, b = get(u, raw=True); print(f"{lab}: HTTP {st} ACAO {h.get('access-control-allow-origin')!r} Last-Modified {h.get('last-modified')} body {b[:100].decode(errors='replace')}")
        except urllib.error.HTTPError as ex: print(f"{lab}: HTTP {ex.code} ACAO {ex.headers.get('access-control-allow-origin')!r} body {ex.read()[:140].decode(errors='replace')}")
        except Exception as ex: print(f"{lab}: EXC {ex!r}")
    try:
        get("https://maps.nccs.nasa.gov/mapping/rest/services/hifld_open/public_health/MapServer/0", {"f": "json"}); print("HIFLD NASA mirror: answered")
    except Exception as ex: print(f"HIFLD NASA mirror: EXC {ex!r}")

if which == "liveness":
    section("P7 · Liveness read — outage layers")
    for lid in (1, 0):
        d, h = get(f"{OUT}/{lid}", {"f": "json"}); e = d.get("editingInfo") or {}
        c = count(f"{OUT}/{lid}")
        print(f"/{lid} lastEditDate {iso(e.get('lastEditDate'))} | dataLastEditDate {iso(e.get('dataLastEditDate'))} | count {c.get('count')} | Last-Modified {h.get('last-modified')} | ETag {h.get('etag')}")
```

```python
import json, sys, collections
sys.argv = ["x", "none"]
exec(open("probe.py", encoding="utf-8").read().split("which = sys.argv")[0])
section("P5b · Cascade per outage area — water systems whose service area intersects it, hospitals inside those service areas")
areas, _ = feats(f"{OUT}/1", fields="OBJECTID,UtilityCompany,ImpactedCustomers,County,IncidentId,OutageType,StartDate,EstimatedRestoreDate")
hosp, _ = feats(HCAI, "LICENSE_CATEGORY_DESC='General Acute Care Hospital' AND FACILITY_STATUS_DESC='Open' AND LATITUDE<>0", "ObjectId,FACILITY_NAME,COUNTY_NAME,ER_SERVICE_LEVEL_DESC")
allsys = {}
rows = []
for a in areas:
    at = a['attributes']; rings = a['geometry']['rings']
    r = q(SABL, geometry=json.dumps({"rings": rings, "spatialReference": {"wkid": 4326}}), geometryType="esriGeometryPolygon", inSR="4326", spatialRel="esriSpatialRelIntersects", where="1=1", outFields="OBJECTID_1,WATER_SYSTEM_NUMBER,WATER_SYSTEM_NAME,POPULATION,SERVICE_CONNECTIONS,COUNTY", returnGeometry="false")
    ws = [f['attributes'] for f in r.get('features', [])]
    for w in ws: allsys[w['OBJECTID_1']] = w
    rows.append((at, ws))
rows.sort(key=lambda t: -(t[0]['ImpactedCustomers'] or 0))
print("area OBJECTID | utility | county | customers | type | start | ETR | water systems intersecting")
for at, ws in rows:
    print(f"  {at['OBJECTID']} | {at['UtilityCompany']} | {at['County']} | {at['ImpactedCustomers']} | {at['OutageType']} | {iso(at['StartDate'])} | {iso(at['EstimatedRestoreDate'])} | {len(ws)}")
print("distinct systems", len(allsys), "| largest by POPULATION:")
for w in sorted(allsys.values(), key=lambda w: -(w['POPULATION'] or 0))[:6]: print("   ", json.dumps(w))
ids = list(allsys.keys())
sg, _ = feats(SABL, f"OBJECTID_1 IN ({','.join(map(str, ids))})", "OBJECTID_1,WATER_SYSTEM_NAME") if ids else ([], None)
inws = []
for s in sg:
    for h in hosp:
        if pip(h['geometry']['x'], h['geometry']['y'], s['geometry']['rings']): inws.append((s['attributes']['WATER_SYSTEM_NAME'], h['attributes']['FACILITY_NAME'], h['attributes']['ER_SERVICE_LEVEL_DESC']))
print(f"open acute hospitals inside those {len(sg)} service areas: {len(inws)}")
for t in inws[:12]: print("   ", t)
cn, _ = feats(CNTY, fields="County", returnGeometry="false")
c2, _ = feats(f"{OUT}/2", fields="NAME", returnGeometry="false")
names = {f['attributes']['County'] for f in cn}; up = {f['attributes']['NAME'] for f in c2}
print("join /2 NAME = CA_Counties County exact:", len(names & up), "| case-folded:", len({n.upper() for n in names} & up))
```

```python
import json, sys
sys.argv = ["x", "none"]
exec(open("probe.py", encoding="utf-8").read().split("which = sys.argv")[0])
sys.stdout.reconfigure(encoding="utf-8")
section("P8 · Coverage test — which electric territories intersect a county (geometry from CA_Counties, server-side intersects)")
REPORTING_IOU = {"Pacific Gas and Electric", "Southern California Edison", "San Diego Gas and Electric"}
for name in ("Fresno", "Alameda", "Sacramento", "Los Angeles", "Alpine", "Imperial"):
    cf, _ = feats(CNTY, f"County='{name}'", "County,Population", maxAllowableOffset="0.005")
    g = json.dumps({"rings": cf[0]['geometry']['rings'], "spatialReference": {"wkid": 4326}})
    out = {}
    for u, lab, fld in ((IOU, "IOU", "Name"), (POU, "POU", "Utility")):
        r = q(u, geometry=g, geometryType="esriGeometryPolygon", inSR="4326", spatialRel="esriSpatialRelIntersects", where="1=1", outFields=fld + (",Type" if lab == "POU" else ""), returnGeometry="false")
        if "error" in r: print(lab, "error", r["error"]); continue
        out[lab] = [f['attributes'][fld] + (f" [{f['attributes'].get('Type')}]" if lab == "POU" and (f['attributes'].get('Type') or '').strip() else "") for f in r['features']]
    nonrep = [n for n in out.get("IOU", []) if n not in REPORTING_IOU] + [n for n in out.get("POU", []) if not n.startswith("Sacramento Municipal") and "[CCA]" not in n]
    print(f"{name} (pop {cf[0]['attributes']['Population']:.0f}): IOU {out.get('IOU')} | POU {out.get('POU')}")
    print(f"   -> distribution territories not in the outage feed: {len(nonrep)} {nonrep[:8]}{' …' if len(nonrep) > 8 else ''}")
```

```python
import json, sys
sys.argv = ["x", "none"]
exec(open("probe.py", encoding="utf-8").read().split("which = sys.argv")[0])
sys.stdout.reconfigure(encoding="utf-8")
from shapely.geometry import shape, Polygon, MultiPolygon
from shapely.ops import transform, unary_union
from shapely.validation import make_valid
import pyproj
P = pyproj.Transformer.from_crs(4326, 3310, always_xy=True).transform
def geom(f):
    polys = [Polygon(r) for r in f['geometry']['rings'] if len(r) >= 4]
    g = unary_union([make_valid(p) for p in polys])  # rings of one feature: union is a fair approximation (holes rare)
    return transform(P, make_valid(g))
section("P9 · Area shares (EPSG:3310 equal-area, shapely) — coverage per county; overlap per water system")
REP_IOU = {"Pacific Gas and Electric", "Southern California Edison", "San Diego Gas and Electric"}
iou, _ = feats(IOU, fields="Name"); pou, _ = feats(POU, fields="Utility,Type")
nonrep = [(f['attributes']['Name'], geom(f)) for f in iou if f['attributes']['Name'] not in REP_IOU]
nonrep += [(f['attributes']['Utility'], geom(f)) for f in pou if not f['attributes']['Utility'].startswith("Sacramento Municipal") and (f['attributes']['Type'] or '').strip() != "CCA"]
print(f"non-reporting distribution territories: {len(nonrep)} (IOU {sum(1 for f in iou if f['attributes']['Name'] not in REP_IOU)} + POU {len(nonrep) - sum(1 for f in iou if f['attributes']['Name'] not in REP_IOU)}; SMUD and Type='CCA' excluded)")
cn, _ = feats(CNTY, fields="County,Population", maxAllowableOffset="0.001")
c2, _ = feats(f"{OUT}/2", fields="NAME,Number_Impacted_Customers,Impacted_Customers_Planned,Impacted_Cutomers_Not_Planned", returnGeometry="false")
byname = {f['attributes']['NAME']: f['attributes'] for f in c2}
rows = []
for c in cn:
    g = geom(c); a = c['attributes']
    parts = [(n, t.intersection(g).area / g.area) for n, t in nonrep if t.intersects(g)]
    parts = [(n, s) for n, s in parts if s > 0]
    big = [(n, s) for n, s in parts if s >= 0.005]
    o = byname[a['County'].upper()]
    rows.append((a['County'], a['Population'], o['Impacted_Cutomers_Not_Planned'], o['Impacted_Customers_Planned'], sum(s for _, s in parts), parts, big))
full = [r for r in rows if not r[6]]
print(f"counties with no non-reporting territory >= 0.5 % of area: {len(full)} of 58 -> {[r[0] for r in full]}")
for name in ("Fresno", "Alameda", "Sacramento", "Los Angeles", "Alpine", "Imperial", "Placer", "Calaveras"):
    r = [x for x in rows if x[0] == name][0]
    per = r[2] / r[1] * 1000
    print(f"  {name}: pop {r[1]:.0f} | unplanned customers out {r[2]} ({per:.3f} per 1,000) | planned {r[3]} | slivers<0.5% {[(n, round(s*100,3)) for n, s in r[5] if s < 0.005]} | >=0.5% {[(n, round(s*100,2)) for n, s in r[6]]}")
st_un = sum(r[2] for r in rows); st_pl = sum(r[3] for r in rows); pop = sum(r[1] for r in rows)
print(f"STATEWIDE unplanned {st_un} ({st_un/pop*1000:.3f} per 1,000 of {pop:.0f}) | planned {st_pl}")
areas, _ = feats(f"{OUT}/1", fields="OBJECTID,ImpactedCustomers,County")
A = [(a['attributes'], geom(a)) for a in areas]
ua = unary_union([g for _, g in A])
ids = set()
for at, g in A:
    gg = transform(pyproj.Transformer.from_crs(3310, 4326, always_xy=True).transform, g)
    r = q(SABL, geometry=json.dumps({"rings": [list(gg.exterior.coords)] if gg.geom_type == "Polygon" else [list(p.exterior.coords) for p in gg.geoms], "spatialReference": {"wkid": 4326}}), geometryType="esriGeometryPolygon", inSR="4326", spatialRel="esriSpatialRelIntersects", where="1=1", outFields="OBJECTID_1", returnGeometry="false")
    ids |= {f['attributes']['OBJECTID_1'] for f in r.get('features', [])}
sg, _ = feats(SABL, f"OBJECTID_1 IN ({','.join(map(str, sorted(ids)))})", "OBJECTID_1,WATER_SYSTEM_NUMBER,WATER_SYSTEM_NAME,POPULATION")
bysys = {}
for s in sg:
    k = s['attributes']['WATER_SYSTEM_NUMBER']; bysys.setdefault(k, [s['attributes'], []])[1].append(geom(s))
print(f"SABL polygons {len(sg)} -> distinct WATER_SYSTEM_NUMBER {len(bysys)}")
out = []
for k, (at, gs) in bysys.items():
    g = unary_union(gs); share = g.intersection(ua).area / g.area
    out.append((share, k, at['WATER_SYSTEM_NAME'], at['POPULATION'], len(gs)))
for share, k, n, p, np_ in sorted(out, reverse=True):
    tier = "large (>=25 %)" if share >= .25 else "partial (5-25 %)" if share >= .05 else "touches (<5 %)"
    print(f"   {share*100:7.3f} % | {k} | {n} | POPULATION {p} | polygons {np_} | {tier}")
```

### 4.1 Outages — identity, counts, vocabulary, the empty state, and the cadence (re-probe)

`python -I probe.py liveness` (five reads, minutes apart) and `python -I probe.py outages`; then the cache
headers with curl (`curl -s -D - -o body -H "Origin: http://localhost:8041" "https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/Power_Outages_%28View%29/FeatureServer/0/query?where=1%3D1&returnCountOnly=true&f=json&_=$RANDOM"`).

```
## P7 · Liveness read — outage layers  2026-10-21T13:04:09Z
/1 lastEditDate 2026-10-21T12:56:10.719000Z | dataLastEditDate 2026-10-21T12:56:03.398000Z | count 30 | Last-Modified Wed, 21 Oct 2026 12:56:10 GMT | ETag -1965935708
/0 lastEditDate 2026-10-21T12:56:10.719000Z | dataLastEditDate 2026-10-21T12:56:10.719000Z | count 49 | Last-Modified Wed, 21 Oct 2026 12:56:10 GMT | ETag -1095114429
```
```
## P1 · Cal OES Power Outage Areas /1, Incidents /0, by County /2  2026-10-21T13:04:11Z
/1 Areas: name 'Power Outage Areas' | objectIdField 'OBJECTID' | OID-typed ['OBJECTID'] | esriGeometryPolygon | maxRecordCount 2000 | capabilities Query | wkid 3857
   lastEditDate 2026-10-21T12:56:10.719000Z | dataLastEditDate 2026-10-21T12:56:03.398000Z
   fields: OBJECTID:OID, UtilityCompany:String, StartDate:Date, EstimatedRestoreDate:Date, Cause:String, ImpactedCustomers:Integer, Shape__Area:Double, Shape__Length:Double, County:String, OutageStatus:String, OutageType:String, IncidentId:String
   ACAO '*' | Last-Modified Wed, 21 Oct 2026 12:56:10 GMT
   count 30 | ids 30 objectIdFieldName 'OBJECTID'
/0 Incidents: name 'Power Outage Incidents' | objectIdField 'OBJECTID' | OID-typed ['OBJECTID'] | esriGeometryPoint | maxRecordCount 2000 | capabilities Query | wkid 3857
   lastEditDate 2026-10-21T12:56:10.719000Z | dataLastEditDate 2026-10-21T12:56:10.719000Z
   fields: OBJECTID:OID, UtilityCompany:String, StartDate:Date, EstimatedRestoreDate:Date, Cause:String, ImpactedCustomers:Integer, County:String, OutageStatus:String, OutageType:String, GlobalID:GlobalID, OutageTypeColor:String, OutageStatusColor:String, IncidentId:String
   ACAO '*' | Last-Modified Wed, 21 Oct 2026 12:56:10 GMT
   count 49 | ids 49 objectIdFieldName 'OBJECTID'
/2 by County: name 'Power Outages by County' | objectIdField 'OBJECTID' | OID-typed ['OBJECTID'] | esriGeometryPolygon | maxRecordCount 2000 | capabilities Query | wkid 3857
   lastEditDate 2026-10-21T12:56:10.719000Z | dataLastEditDate 2026-10-21T12:56:08.970000Z
   fields: OBJECTID:OID, NAME:String, REGION_:Double, ADMREGION:String, MUTREGION:Double, Number_Impacted_Customers:Integer, Number_Incidents:Integer, Impacted_Customers_Planned:Integer, Impacted_Cutomers_Not_Planned:Integer, Shape__Area:Double, Shape__Length:Double
   ACAO '*' | Last-Modified Wed, 21 Oct 2026 12:56:10 GMT
   count 58 | ids 58 objectIdFieldName 'OBJECTID'
/1 features 30 exceededTransferLimit None
/1 by UtilityCompany [('PGE', 30)]
/1 by OutageType [('Not Planned', 21), ('Planned', 9)]
/1 newest StartDate 2026-10-21T12:44:39Z
/1 where EstimatedRestoreDate < CURRENT_TIMESTAMP AND OutageStatus='Active' -> 9
/0 features 49 exceededTransferLimit None
/0 by UtilityCompany [incidents, ImpactedCustomers] [('SCE', [14, 1264]), ('PGE', [30, 1141]), ('SMUD', [2, 9]), ('SDGE', [3, 2])]
/0 ImpactedCustomers total 2416
/0 by OutageType [('Not Planned', 31), ('Planned', 16), ('Unplanned', 1), ('Planned maintenance', 1)]
/0 County null/blank 0
/0 County values sample ['ALAMEDA', 'CALAVERAS', 'COLUSA', 'CONTRA COSTA', 'EL DORADO', 'FRESNO', 'HUMBOLDT', 'KERN', 'LAKE', 'LOS ANGELES', 'NEVADA', 'ORANGE']
/0 where EstimatedRestoreDate < CURRENT_TIMESTAMP -> 13
/0 outStatistics [{"attributes": {"cust": 2416, "n": 49}}]
/2 rows 1=1: 58 | with Number_Incidents>0: 25
   /2 {"NAME": "LOS ANGELES", "Number_Impacted_Customers": 723, "Number_Incidents": 3, "Impacted_Customers_Planned": 642, "Impacted_Cutomers_Not_Planned": 81}
   /2 {"NAME": "FRESNO", "Number_Impacted_Customers": 543, "Number_Incidents": 3, "Impacted_Customers_Planned": 21, "Impacted_Cutomers_Not_Planned": 522}
   /2 {"NAME": "VENTURA", "Number_Impacted_Customers": 357, "Number_Incidents": 3, "Impacted_Customers_Planned": 328, "Impacted_Cutomers_Not_Planned": 29}
   /2 {"NAME": "ALAMEDA", "Number_Impacted_Customers": 237, "Number_Incidents": 4, "Impacted_Customers_Planned": 0, "Impacted_Cutomers_Not_Planned": 237}
   /2 {"NAME": "CALAVERAS", "Number_Impacted_Customers": 134, "Number_Incidents": 1, "Impacted_Customers_Planned": 0, "Impacted_Cutomers_Not_Planned": 134}
   /2 {"NAME": "ORANGE", "Number_Impacted_Customers": 125, "Number_Incidents": 5, "Impacted_Customers_Planned": 5, "Impacted_Cutomers_Not_Planned": 120}
/2 NAME sample ['ALAMEDA', 'ALPINE', 'AMADOR', 'BUTTE', 'CALAVERAS'] …
/2 sum Number_Impacted_Customers 2416
EMPTY-STATE /1 where County='ALPINE_NONE' -> {"objectIdFieldName": "OBJECTID", "features": []}
```
```
## P7 · Liveness read — outage layers  2026-10-21T13:10:03Z
/1 lastEditDate 2026-10-21T12:56:10.719000Z | dataLastEditDate 2026-10-21T12:56:03.398000Z | count 30 | Last-Modified Wed, 21 Oct 2026 12:56:10 GMT | ETag -1965935708
/0 lastEditDate 2026-10-21T12:56:10.719000Z | dataLastEditDate 2026-10-21T12:56:10.719000Z | count 49 | Last-Modified Wed, 21 Oct 2026 12:56:10 GMT | ETag -1095114429
## P7 · Liveness read — outage layers  2026-10-21T13:17:21Z
/1 lastEditDate 2026-10-21T13:11:12.438000Z | dataLastEditDate 2026-10-21T13:11:04.745000Z | count 28 | Last-Modified Wed, 21 Oct 2026 13:11:12 GMT | ETag 586157597
/0 lastEditDate 2026-10-21T13:11:12.438000Z | dataLastEditDate 2026-10-21T13:11:12.438000Z | count 48 | Last-Modified Wed, 21 Oct 2026 13:11:12 GMT | ETag 145302403
## P7 · Liveness read — outage layers  2026-10-21T13:21:27Z
/1 lastEditDate 2026-10-21T13:11:12.438000Z | dataLastEditDate 2026-10-21T13:11:04.745000Z | count 28 | Last-Modified Wed, 21 Oct 2026 13:11:12 GMT | ETag 586157597
/0 lastEditDate 2026-10-21T13:11:12.438000Z | dataLastEditDate 2026-10-21T13:11:12.438000Z | count 48 | Last-Modified Wed, 21 Oct 2026 13:11:12 GMT | ETag 145302403
## P7 · Liveness read — outage layers  2026-10-21T13:27:05Z
/1 lastEditDate 2026-10-21T13:26:12.465000Z | dataLastEditDate 2026-10-21T13:26:04.902000Z | count 27 | Last-Modified Wed, 21 Oct 2026 13:26:12 GMT | ETag -776956270
/0 lastEditDate 2026-10-21T13:26:12.465000Z | dataLastEditDate 2026-10-21T13:26:12.465000Z | count 46 | Last-Modified Wed, 21 Oct 2026 13:26:12 GMT | ETag -1836496701
```
```
## cache headers 2026-10-21T13:21:29Z
HTTP/1.1 200 OK
Cache-Control: public, max-age=300, s-maxage=300
Last-Modified: Wed, 21 Oct 2026 13:11:12 GMT
Access-Control-Allow-Origin: *
X-Cache: TCP_MISS
body: {"count":48}
```

The category's shared probe of the same morning (literal, pasted):

```
## C-1 · Cal OES Power Outage Areas — probed t0 2026-10-21T10:57:16Z · t1 11:09:14Z · t2 11:30:43Z
editingInfo.lastEditDate: 1792580172502 2026-10-21T10:56:12.502000+00:00
--- t1 11:09:14Z
editingInfo.lastEditDate: 1792580172502 2026-10-21T10:56:12.502000+00:00
--- t2
editingInfo.lastEditDate: 1792581972941 2026-10-21T11:26:12.941000+00:00
```

- **T1 — Outage areas are PG&E only.** `/1` carries `PGE` on 30 of 30 rows while `/0` carries `SCE`, `PGE`,
  `SMUD`, `SDGE`. Exposure (anything *inside an outage area*) is PG&E-territory only and the fusion strip says
  so; the measured impact comes from `/0`, which covers all four.
- **T2 — The cadence is 15 minutes; the morning's "30" was a sampling artefact; responses are CDN-cached
  300 s.** `lastEditDate` moved 12:56:10 → 13:11:12 (15 min) and again 13:11:12 → 13:26:12 (15 min). The morning's reads at 11:09 and 11:30
  could not see an 11:11 publish, so 10:56 → 11:26 looked like 30. Every response carries `Cache-Control:
  public, max-age=300`; at 13:12:13 the count had already fallen 30 → 28 while `?f=json` still served 12:56:10.
  **Time of record is the `Last-Modified` header of the response that carried the rows** — it equals
  `lastEditDate` to the second. Poll every 5 min; withdraw a suggestion when the newest record is older than
  40 min (2 × 15 + the 5-min cache + 5 min slack).
- **T3 — Restore times pass while rows stay Active.** 9 of 30 areas and 13 of 49 incidents are `Active` with
  `EstimatedRestoreDate` in the past; areas 11282645 and 11282637 publish no estimate (`None`, §4.6). The
  board prints *"restore time passed"* / *"no estimate published"* and never offers a utility's estimate as
  the toolkit's *estimated time to status change*. *(Re-probe 2026-10-21 15:25–15:31Z: **27 outage rows
  published no restore estimate** — the null case is common, not an edge case.)*
- **T4 — `OutageType` has four spellings for two classes**: `Not Planned` · `Unplanned` → unplanned; `Planned`
  · `Planned maintenance` → planned. Planned work is the pre-incident baseline and is printed, never counted.
- **T5 — County names are upper-case in the outage layers** (`ALAMEDA`) and title case in the counties layer —
  0 of 58 exact, 58 of 58 folded (§4.6). Statewide, `/2`'s Σ `Number_Impacted_Customers` (2,416) equals `/0`'s
  Σ `ImpactedCustomers` (2,416) at the same edit — the live suite keeps that cross-check.
- **T6 — `/2`'s field is spelled `Impacted_Cutomers_Not_Planned`.** Bind it literally (cross-check only).
- The empty state is a normal `200` with `"features": []`.

### 4.2 The coverage test — who the feed does not cover (re-probe)

`python -I probe.py territory`, `python -I coverage.py`

```
## P2 · Electric utility service territories (IOU /1, POU /1, SCOUT) — the coverage test  2026-10-21T13:04:28Z
IOU /1: name 'CAInvestorOwnedUtilityServiceTerritories_ExportFeatures' | objectIdField 'OBJECTID' | OID-typed ['OBJECTID'] | esriGeometryPolygon | maxRecordCount 2000 | capabilities Query | wkid 3857
   lastEditDate 2024-08-28T17:16:43.281000Z | dataLastEditDate 2024-08-28T17:16:43.281000Z
   fields: OBJECTID:OID, Name:String, GlobalID:GlobalID, Shape__Area:Double, Shape__Length:Double
   ACAO '*' | Last-Modified Wed, 28 Aug 2024 17:16:43 GMT
   features 6 exceededTransferLimit None
      {"Name": "PacifiCorp"}
      {"Name": "Bear Valley Electric Service"}
      {"Name": "San Diego Gas and Electric"}
      {"Name": "Southern California Edison"}
      {"Name": "Pacific Gas and Electric"}
      {"Name": "Liberty Utilities"}
POU /1: name 'CANonInvestorOwnedUtilityServiceTerritories_ExportFeatures' | objectIdField 'OBJECTID' | OID-typed ['OBJECTID'] | esriGeometryPolygon | maxRecordCount 2000 | capabilities Query | wkid 3857
   lastEditDate 2024-08-28T17:14:47.158000Z | dataLastEditDate 2024-08-28T17:14:47.158000Z
   fields: OBJECTID:OID, Acronym:String, Utility:String, Type:String, Shape__Area_2:Double, Shape__Length_2:Double, GlobalID:GlobalID, Shape__Area:Double, Shape__Length:Double
   ACAO '*' | Last-Modified Wed, 28 Aug 2024 17:14:47 GMT
   features 53 exceededTransferLimit None
      {"Acronym": "", "Utility": "Surprise Valley Electrification Corporation", "Type": "Co-op"}
      {"Acronym": "", "Utility": "Plumas-Sierra Rural Electric Cooperative", "Type": "Co-op"}
      {"Acronym": " ", "Utility": "Shelter Cove Resort Improvement District", "Type": "Special"}
      {"Acronym": " ", "Utility": "Valley Electrical Association", "Type": "Co-op"}
      {"Acronym": " ", "Utility": "Anza Electric Cooperative, Inc.", "Type": "Co-op"}
      {"Acronym": null, "Utility": "Sonoma Clean Power", "Type": "CCA"}
      {"Acronym": " ", "Utility": "Morongo Band of Mission Indians", "Type": "Tribal"}
      {"Acronym": "AMPS", "Utility": "Aha Macav Power Service", "Type": "Tribal"}
      {"Acronym": " ", "Utility": "Biggs Municipal Utilities", "Type": ""}
      {"Acronym": "IID", "Utility": "Imperial Irrigation District", "Type": ""}
      {"Acronym": " ", "Utility": "Port of Stockton", "Type": ""}
      {"Acronym": " ", "Utility": "City of Pittsburg", "Type": ""}
      {"Acronym": " ", "Utility": "Lathrop Irrigation District", "Type": ""}
      {"Acronym": " ", "Utility": "City of Riverside", "Type": ""}
      {"Acronym": " ", "Utility": "Rancho Cucamonga Municipal Utility", "Type": ""}
      {"Acronym": " ", "Utility": "City of Industry", "Type": ""}
      {"Acronym": " ", "Utility": "Lassen Municipal Utility District", "Type": ""}
      {"Acronym": " ", "Utility": "Alameda Power & Telecom", "Type": ""}
      {"Acronym": " ", "Utility": "Redding Electric Utility", "Type": ""}
      {"Acronym": " ", "Utility": "Colton Electric Utility Department", "Type": ""}
      {"Acronym": "MVU", "Utility": "Moreno Valley Utility", "Type": ""}
      {"Acronym": " ", "Utility": "City of Lompoc Electric Division", "Type": ""}
      {"Acronym": " ", "Utility": "Port of Oakland", "Type": ""}
      {"Acronym": "MID", "Utility": "Modesto Irrigation District", "Type": ""}
      {"Acronym": "PWRPA", "Utility": "Power and Water Resource Pooling Authority", "Type": ""}
      {"Acronym": " ", "Utility": "City of Healdsburg Electric Department", "Type": ""}
      {"Acronym": " ", "Utility": "Roseville Electric", "Type": ""}
      {"Acronym": " ", "Utility": "Pasadena Water & Power", "Type": ""}
      {"Acronym": "TID", "Utility": "Turlock Irrigation District", "Type": ""}
      {"Acronym": " ", "Utility": "City of Palo Alto", "Type": ""}
      {"Acronym": " ", "Utility": "Trinity Public Utilities District", "Type": ""}
      {"Acronym": "SVP", "Utility": "Silicon Valley Power", "Type": ""}
      {"Acronym": "LADWP", "Utility": "Los Angeles Department of Water & Power", "Type": ""}
      {"Acronym": " ", "Utility": "City of Needles", "Type": ""}
      {"Acronym": "SMUD", "Utility": "Sacramento Municipal Utility District", "Type": ""}
      {"Acronym": " ", "Utility": "City of Cerritos", "Type": ""}
      {"Acronym": "MeID", "Utility": "Merced Irrigation District", "Type": ""}
      {"Acronym": null, "Utility": "Eastside Power Authority", "Type": ""}
      {"Acronym": " ", "Utility": "Truckee Donner Public Utilities District", "Type": ""}
      {"Acronym": " ", "Utility": "Azusa Light & Power", "Type": ""}
      {"Acronym": " ", "Utility": "City of Corona Department of Water & Power", "Type": ""}
      {"Acronym": " ", "Utility": "City of Banning Electric Department", "Type": ""}
      {"Acronym": " ", "Utility": "City of Anaheim Public Utilities Department", "Type": ""}
      {"Acronym": " ", "Utility": "Lodi Electric Utility", "Type": ""}
      {"Acronym": " ", "Utility": "Kirkwood Meadows Public Utility District", "Type": "IOU"}
      {"Acronym": " ", "Utility": "City of Ukiah Electric Utilities Division", "Type": ""}
      {"Acronym": " ", "Utility": "Gridley Electric Utility", "Type": ""}
      {"Acronym": " ", "Utility": "City of Vernon Municipal Light Department", "Type": ""}
      {"Acronym": " ", "Utility": "Burbank Water & Power", "Type": ""}
      {"Acronym": "CCSF", "Utility": "City and County of San Francisco - Hetch Hetchy Water and Power", "Type": ""}
      {"Acronym": " ", "Utility": "Glendale Water & Power", "Type": ""}
      {"Acronym": " ", "Utility": "City of Shasta Lake", "Type": ""}
      {"Acronym": " ", "Utility": "Victorville Municipal Utilities Services", "Type": ""}
SCOUT service: {"layers": [{"id": 0, "name": "Electric Service Areas", "parentLayerId": -1, "defaultVisibility": true, "subLayerIds": null, "minScale": 0, "maxScale": 0, "type": "Feature Layer", "geometryType": "esriGeometryPolygon"}], "error": null} | ACAO *
```
```
## P8 · Coverage test — which electric territories intersect a county (geometry from CA_Counties, server-side intersects)  2026-10-21T13:09:49Z
Fresno (pop 964040): IOU ['Southern California Edison', 'Pacific Gas and Electric'] | POU ['Power and Water Resource Pooling Authority', 'Los Angeles Department of Water & Power']
   -> distribution territories not in the outage feed: 2 ['Power and Water Resource Pooling Authority', 'Los Angeles Department of Water & Power']
Alameda (pop 1573254): IOU ['Pacific Gas and Electric'] | POU ['Alameda Power & Telecom', 'Port of Oakland', 'Modesto Irrigation District', 'Power and Water Resource Pooling Authority']
   -> distribution territories not in the outage feed: 4 ['Alameda Power & Telecom', 'Port of Oakland', 'Modesto Irrigation District', 'Power and Water Resource Pooling Authority']
Sacramento (pop 1454406): IOU ['Pacific Gas and Electric'] | POU ['Roseville Electric', 'Sacramento Municipal Utility District']
   -> distribution territories not in the outage feed: 1 ['Roseville Electric']
Los Angeles (pop 10041797): IOU ['Southern California Edison', 'Pacific Gas and Electric'] | POU ['City of Industry', 'Pasadena Water & Power', 'Los Angeles Department of Water & Power', 'City of Cerritos', 'Azusa Light & Power', 'City of Vernon Municipal Light Department', 'Burbank Water & Power', 'Glendale Water & Power']
   -> distribution territories not in the outage feed: 8 ['City of Industry', 'Pasadena Water & Power', 'Los Angeles Department of Water & Power', 'City of Cerritos', 'Azusa Light & Power', 'City of Vernon Municipal Light Department', 'Burbank Water & Power', 'Glendale Water & Power']
Alpine (pop 1079): IOU ['Southern California Edison', 'Pacific Gas and Electric', 'Liberty Utilities'] | POU ['Kirkwood Meadows Public Utility District [IOU]']
   -> distribution territories not in the outage feed: 2 ['Liberty Utilities', 'Kirkwood Meadows Public Utility District [IOU]']
Imperial (pop 180672): IOU ['San Diego Gas and Electric', 'Southern California Edison'] | POU ['Imperial Irrigation District']
   -> distribution territories not in the outage feed: 1 ['Imperial Irrigation District']
```

- **T7 — "Intersects" is not "served by".** By plain intersection, LADWP sits in Fresno County and Modesto
  Irrigation District in Alameda — boundary slivers (0.016 % and 0.005 %, §4.4). Coverage is an **area share
  with a 0.5 % floor**, computed at build (§5.3).
- **T8 — The publicly-owned layer is not all wires utilities.** It carries a CCA (`Sonoma Clean Power`, typed
  `CCA`), joint powers authorities (`Power and Water Resource Pooling Authority`, `Eastside Power
  Authority`), a row typed `IOU` (`Kirkwood Meadows Public Utility District`), and acronyms that are `""`,
  `" "` or `null`. The reporting list is explicit (PG&E, SCE, SDG&E, SMUD) and the only exclusion is `Type =
  'CCA'`; everything else counts as outside the feed — conservative, because a wrong inclusion can only
  withhold a Green, never create one. Both layers were last edited **2024-08-28**; the board prints that.

### 4.3 The jurisdiction baseline (re-probe)

`python -I probe.py baseline`

```
## P3 · CA Counties — jurisdiction geometry and the population baseline  2026-10-21T13:04:30Z
CA_Counties/0: name 'CA_Counties' | objectIdField 'OBJECTID' | OID-typed ['OBJECTID'] | esriGeometryPolygon | maxRecordCount 1000 | capabilities Query | wkid 3857
   fields: OBJECTID:OID, AREA_ID:Integer, NM_AREA_ID:Integer, POLYGON_NM:String, NM_LANGCD:String, POLY_NM_TR:String, TRANS_TYPE:String, FEAT_TYPE:String, DETAIL_CTY:String, FEAT_COD:Integer, COVERIND:String, CLAIMED_BY:String, CONTROL_BY:String, STATE_NM:String, County:String, FIPS:String, Population:Double
   ACAO 'http://localhost:8041' | Last-Modified None
   features 58 exceededTransferLimit None | Population sum 38340074 | null 0
    {"County": "Alpine", "FIPS": "003", "Population": 1079}
    {"County": "Butte", "FIPS": "007", "Population": 222316}
    {"County": "Los Angeles", "FIPS": "037", "Population": 10041797}
    {"County": "Sacramento", "FIPS": "067", "Population": 1454406}
    {"County": "Imperial", "FIPS": "025", "Population": 180672}
    {"County": "Humboldt", "FIPS": "023", "Population": 134648}
```

- **T9 — The population baseline is undated.** `CA_Counties` has no `editingInfo` and no vintage field; its
  58 counties sum to **38,340,074**, while FEMA's National Risk Index counties sum to 39,501,350 (the
  category's shared probe, literal: `CA sums [{'attributes': {'pop': 39501350, 'eal': 30211220241.188576, 'bv': 7743807734947}}]`).
  The board uses one baseline only — this layer, whose geometry it already needs — and prints *"population as
  published in CA_Counties (vintage not stated by the layer)"*. CORS echoes the `Origin`.

### 4.4 Equal-area shares — coverage per county, overlap per water system (re-probe)

`pip install shapely pyproj`, then `python -I shares.py`. Areas in EPSG:3310 (California Albers, equal-area).

```
## P9 · Area shares (EPSG:3310 equal-area, shapely) — coverage per county; overlap per water system  2026-10-21T13:11:12Z
non-reporting distribution territories: 54 (IOU 3 + POU 51; SMUD and Type='CCA' excluded)
counties with no non-reporting territory >= 0.5 % of area: 18 of 58 -> ['San Luis Obispo', 'Monterey', 'Mariposa', 'Madera', 'San Mateo', 'Santa Barbara', 'Marin', 'Mendocino', 'Yuba', 'Amador', 'Napa', 'Solano', 'Humboldt', 'Calaveras', 'Lake', 'Tehama', 'Sacramento', 'Ventura']
  Fresno: pop 964040 | unplanned customers out 522 (0.541 per 1,000) | planned 21 | slivers<0.5% [('Los Angeles Department of Water & Power', 0.016)] | >=0.5% [('Power and Water Resource Pooling Authority', 14.32)]
  Alameda: pop 1573254 | unplanned customers out 6 (0.004 per 1,000) | planned 0 | slivers<0.5% [('Modesto Irrigation District', 0.005), ('Power and Water Resource Pooling Authority', 0.329)] | >=0.5% [('Alameda Power & Telecom', 1.39), ('Port of Oakland', 0.68)]
  Sacramento: pop 1454406 | unplanned customers out 9 (0.006 per 1,000) | planned 0 | slivers<0.5% [('Roseville Electric', 0.0)] | >=0.5% []
  Los Angeles: pop 10041797 | unplanned customers out 53 (0.005 per 1,000) | planned 642 | slivers<0.5% [('City of Industry', 0.296), ('City of Cerritos', 0.216), ('Azusa Light & Power', 0.245), ('City of Vernon Municipal Light Department', 0.127), ('Burbank Water & Power', 0.441)] | >=0.5% [('Pasadena Water & Power', 0.56), ('Los Angeles Department of Water & Power', 11.83), ('Glendale Water & Power', 0.75)]
  Alpine: pop 1079 | unplanned customers out 0 (0.000 per 1,000) | planned 0 | slivers<0.5% [('Kirkwood Meadows Public Utility District', 0.068)] | >=0.5% [('Liberty Utilities', 54.19)]
  Imperial: pop 180672 | unplanned customers out 0 (0.000 per 1,000) | planned 0 | slivers<0.5% [] | >=0.5% [('Imperial Irrigation District', 97.99)]
  Placer: pop 366115 | unplanned customers out 21 (0.057 per 1,000) | planned 4 | slivers<0.5% [('Truckee Donner Public Utilities District', 0.002)] | >=0.5% [('Liberty Utilities', 17.28), ('Roseville Electric', 2.87)]
  Calaveras: pop 44650 | unplanned customers out 134 (3.001 per 1,000) | planned 0 | slivers<0.5% [('Modesto Irrigation District', 0.038)] | >=0.5% []
STATEWIDE unplanned 1073 (0.028 per 1,000 of 38340074) | planned 1136
SABL polygons 16 -> distinct WATER_SYSTEM_NUMBER 14
    99.928 % | CA5205007 | RANCHO TEHAMA ELEM SCHOOL | POPULATION 90 | polygons 1 | large (>=25 %)
    97.649 % | CA4100502 | UC ELKUS RANCH | POPULATION 34 | polygons 1 | large (>=25 %)
     1.058 % | CA4110006 | CALIFORNIA WATER SERVICE - BEAR GULCH | POPULATION 60382 | polygons 1 | touches (<5 %)
     0.349 % | CA3410021 | SAN JUAN WATER DISTRICT | POPULATION 29738 | polygons 1 | touches (<5 %)
     0.291 % | CA1210013 | HUMBOLDT BAY MWD | POPULATION 680 | polygons 1 | touches (<5 %)
     0.137 % | CA3110003 | FORESTHILL PUBLIC UTILITY DIST | POPULATION 6811 | polygons 1 | touches (<5 %)
     0.096 % | CA4110016 | TOWN OF HILLSBOROUGH | POPULATION 11766 | polygons 1 | touches (<5 %)
     0.032 % | CA4210016 | GOLDEN STATE WATER COMPANY - ORCUTT | POPULATION 34267 | polygons 1 | touches (<5 %)
     0.029 % | CA4010002 | ATASCADERO MUTUAL WATER CO | POPULATION 33307 | polygons 1 | touches (<5 %)
     0.016 % | CA0910001 | EL DORADO ID - MAIN | POPULATION 128408 | polygons 2 | touches (<5 %)
     0.012 % | CA4310020 | CITY OF SAN JOSE - EVG/EDV/COY | POPULATION 99783 | polygons 1 | touches (<5 %)
     0.005 % | CA4110011 | COASTSIDE COUNTY WATER DISTRICT | POPULATION 19033 | polygons 1 | touches (<5 %)
     0.005 % | CA0110006 | CITY OF HAYWARD | POPULATION 162954 | polygons 1 | touches (<5 %)
     0.005 % | CA1010007 | CITY OF FRESNO | POPULATION 545970 | polygons 2 | touches (<5 %)
```

> **Correction (build, 2026-10-21).** The probe output above is kept literally, but its LADWP share is
> wrong: `shares.py` built each territory from **filled** rings (every ring treated as an outer ring and
> unioned), so LADWP's hole rings were counted as covered ground. With the holes kept, LADWP covers
> **11.54 %** of Los Angeles County (the build's `areaShare`; shapely with holes kept: **11.519 %**), not
> 11.83 %. `coverage-ca.json` carries 11.54 %, the live suite asserts 11.519 % ± 0.25 pt, and the on-screen
> copy in §2.1 and §2.10 reads *11.54 %*; the 11.83 % figures there and in the bullet below are this
> probe's filled-ring value. The set of 18 full-coverage counties is unchanged. Near the 0.5 % floor:
> **Solano / City of Pittsburg is 0.498 %** — within 0.002 pt of the floor, so the build re-measures any
> share within ± 0.2 pt of 0.5 % with a finer grid (shapely agrees: Solano stays full).

- **18 of 58 counties have full coverage** — the only counties where Energy · Power Grid can be suggested
  Green. California as a whole is always partial. Los Angeles: LADWP covers 11.83 % of the county's area;
  Fresno: the Power and Water Resource Pooling Authority 14.32 %; Imperial: Imperial Irrigation District
  97.99 %. `coverage-ca.json` must reproduce the 18 and every share printed here within 0.25 points (§5.3).
- **The worked suggestion (Calaveras, data of 12:56:10Z).** 134 unplanned customers out ÷ 44,650 residents ×
  1,000 = **3.001 per 1,000** < 5, coverage full → **suggested Green — Minimal**. Fresno: 0.541 per 1,000,
  coverage partial → **no suggestion**. California: 0.028 per 1,000, partial → **no suggestion**.
- Between §4.6 (13:05–13:06Z, 30 areas) and this block (13:11Z, 28 areas) the feed published (T2), so the
  water counts differ (20 polygons → 16; 14 distinct systems here).

### 4.5 Assets — the lifeline spine (re-probe)

`python -I probe.py assets`

```
## P4 · Lifeline assets — HCAI, SABL, CEC plants + transmission, shelters, CAL FIRE facilities  2026-10-21T13:04:33Z
HCAI Current_Healthcare_Facility_Listing/0: name 'Current_Healthcare_Facility_Listing' | objectIdField 'ObjectId' | OID-typed ['ObjectId'] | esriGeometryPoint | maxRecordCount 1000 | capabilities Create,Delete,Query,Update,Editing | wkid 3857
   lastEditDate 2026-10-14T08:00:39.749000Z | dataLastEditDate 2026-10-14T08:00:39.749000Z
   fields: OSHPD_ID:Integer, PERM_ID:Integer, FACILITY_NAME:String, LICENSE_NUM:String, FACILITY_LEVEL_DESC:String, DBA_ADDRESS1:String, DBA_CITY:String, DBA_ZIP_CODE:String, COUNTY_CODE:Integer, COUNTY_NAME:String, ER_SERVICE_LEVEL_DESC:String, TOTAL_NUMBER_BEDS:Integer, FACILITY_STATUS_DESC:String, FACILITY_STATUS_DATE:String, LICENSE_TYPE_DESC:String, LICENSE_CATEGORY_DESC:String, LATITUDE:Double, LONGITUDE:Double, ObjectId:OID
   ACAO '*' | Last-Modified Wed, 14 Oct 2026 08:00:39 GMT
   count 1=1 10961 | GAC open 454 | GAC open AND LATITUDE<>0 454 | any LATITUDE=0 OR NULL 8
   GAC open by ER_SERVICE_LEVEL_DESC [{"n": 293, "ER_SERVICE_LEVEL_DESC": "Emergency - Basic"}, {"n": 9, "ER_SERVICE_LEVEL_DESC": "Emergency - Comprehensive"}, {"n": 30, "ER_SERVICE_LEVEL_DESC": "Emergency - Standby"}, {"n": 122, "ER_SERVICE_LEVEL_DESC": "None"}]
SABL/0: name 'System Area Boundary Layer' | objectIdField 'OBJECTID_1' | OID-typed ['OBJECTID_1'] | esriGeometryPolygon | maxRecordCount 10000 | capabilities Query,Extract | wkid 3857
   fields: OBJECTID_1:OID, SABL_PWSID:String, BOUNDARY_TYPE:String, WATER_SYSTEM_NUMBER:String, WATER_SYSTEM_NAME:String, CREATED_USER:String, CREATED_DATE:Date, LAST_EDITED_USER:String, LAST_EDITED_DATE:Date, OBJECTID:Integer, ACTIVITY_STATUS_CD:String, ACTIVITY_DATE:Date, OWNER_TYPE_CODE:String, COUNTY:String, POPULATION:Integer, REGULATING_AGENCY:String, FEDERAL_CLASSIFICATION:String, STATE_CLASSIFICATION:String, ADDR_LINE_ONE_TXT:String, ADDR_LINE_TWO_TXT:String, ADDRESS_CITY_NAME:String, ADDRESS_STATE_CODE:String, ADDRESS_ZIP_CODE:String, SERVICE_CONNECTIONS:Integer, GLOBALID:GlobalID, AC_PHONE_NUMBER:String, AC_EMAIL:String, BOUNDARY_FILETYPE:String, DT_VERIFIED:Date, VERIFIED_STATUS:String, VERIFIED_NAME:String, VERIFIED_TYPE:String, Shape__Area:Double, Shape__Length:Double
   ACAO 'http://localhost:8041' | Last-Modified None
   count 4991
   outStatisticFieldName 'n' comes back as: [{"attributes": {"N": 4991}}]
   OBJECTID_1 vs OBJECTID: [{"OBJECTID_1": 8890801, "OBJECTID": 133, "WATER_SYSTEM_NUMBER": "CA1100445"}, {"OBJECTID_1": 8890802, "OBJECTID": 134, "WATER_SYSTEM_NUMBER": "CA3200054"}, {"OBJECTID_1": 8890803, "OBJECTID": 135, "WATER_SYSTEM_NUMBER": "CA5201140"}]
CEC Power_Plant/0: name 'California Power Plants' | objectIdField 'OBJECTID' | OID-typed ['OBJECTID'] | esriGeometryPoint | maxRecordCount 3000 | capabilities Query,Extract | wkid 4269
   lastEditDate 2026-06-12T18:12:21.802000Z | dataLastEditDate 2026-06-12T18:12:21.802000Z
   fields: OBJECTID:OID, CECPlantID:String, PlantName:String, Retired_Plant:Double, OperatorCompanyID:String, County:String, Capacity_Latest:Double, Units:String, PriEnergySource:String, StartDate:Date, CEC_Jurisdictional:String
   ACAO '*' | Last-Modified Fri, 12 Jun 2026 18:12:21 GMT
   count 2378 | Retired_Plant=0 2082
CEC Transmission_Line/2: name 'TransmissionLine_CEC' | objectIdField 'OBJECTID' | OID-typed ['OBJECTID'] | esriGeometryPolyline | maxRecordCount 2000 | capabilities Query,Extract | wkid 3857
   lastEditDate 2025-07-10T17:37:53.225000Z | dataLastEditDate 2025-07-10T17:37:53.225000Z
   fields: OBJECTID:OID, Name:String, kV:String, kV_Sort:Double, Owner:String, Status:String, Circuit:String, Type:String, Legend:String, Length_Mile:Double, Length_Feet:String, TLine_Name:String, Source:String, Comments:String, Creator:String, Creator_Date:Date, Last_Editor:String, Last_Editor_Date:Date, GlobalID:GlobalID, Shape__Length:Double
   ACAO '*' | Last-Modified Thu, 10 Jul 2025 17:37:53 GMT
   count 6839
CHHS Open_Shelters_Public/0: name 'Shelter_Sites' | objectIdField 'OBJECTID' | OID-typed ['OBJECTID'] | esriGeometryPoint | maxRecordCount 2000 | capabilities Query | wkid 3857
   lastEditDate 2026-10-20T14:03:18.890000Z | dataLastEditDate 2026-10-20T14:03:18.890000Z
   fields: OBJECTID:OID, GlobalID:GlobalID, address:String, city:String, state:String, zipcode:Integer, county:String, site_type:String, name:String, report_date:Date
   ACAO '*' | Last-Modified Tue, 20 Oct 2026 14:03:18 GMT
   count 0
FEMA NSS/OpenShelters/0: name 'FEMA Open Shelters' | objectIdField 'objectid' | OID-typed ['objectid'] | esriGeometryPoint | maxRecordCount 2000 | capabilities Query | wkid 4326
   fields: objectid:OID, shelter_id:Integer, shelter_name:String, address:String, city:String, state:String, zip:String, shelter_status:String, evacuation_capacity:Integer, post_impact_capacity:Integer, total_population:Integer, hours_open:String, hours_close:String, org_name:String, org_id:Integer, match_type:String, subfacility_code:String, ada_compliant:String, pet_accommodations_code:String, wheelchair_accessible:String, latitude:Double, longitude:Double
   ACAO '*' | Last-Modified None
   count 4 | state='CA' 1
CAL FIRE Facilities public view/0: name 'Facilities' | objectIdField 'OBJECTID' | OID-typed ['OBJECTID'] | esriGeometryPoint | maxRecordCount 2000 | capabilities Query,Extract | wkid 3310
   lastEditDate 2026-08-20T18:11:10.908000Z | dataLastEditDate 2026-08-05T22:52:49.961000Z
   fields: OBJECTID:OID, FACILITY_STATUS:String, NAME:String, CAD_NAME:String, AKA:String, TYPE:String, UNIT:String, CDF_UNIT:String, COUNTY:String, OWNER:String, FUNDING:String, STAFFING:String, ADDRESS:String, CITY:String, ZIP:String, PHONE_NUM:String, LAT:Double, LON:Double, GlobalID:GlobalID
   ACAO '*' | Last-Modified Thu, 20 Aug 2026 18:11:10 GMT
   count 1617 | TYPE LIKE 'FS%' AND FACILITY_STATUS='Active' 931
```

- **T10 — HCAI: the OID is `ObjectId`; 1,000 rows per page; 8 rows at (0, 0); the public service advertises
  `Create,Delete,Query,Update,Editing`.** Filter `LATITUDE<>0`; page; bind read-only — the capability is not an
  invitation. **454 open general acute care hospitals** (9 Comprehensive · 293 Basic · 30 Standby emergency
  departments · 122 none).
- **T11 — SABL: the OID is `OBJECTID_1`, beside an ordinary Integer column named `OBJECTID`** (8890801 vs 133
  on the same row); statistics aliases come back **upper-cased** (`"n"` → `"N"`); the layer carries contact
  PII (`AC_PHONE_NUMBER`, `AC_EMAIL`) that is never requested. CORS echoes the `Origin`. 4,991 rows (4,989 in
  the morning) — maintained.
- **T13 — CEC plants are native NAD83 (wkid 4269)** → `outSR=4326`; **2,082 of 2,378 are operating**
  (`Retired_Plant=0`); `PriEnergySource` is a code (SUN, NG, WAT, …) that needs a label lookup.
- **T14 — Transmission is layer `/2`**, **6,839 lines > the 2,000 page** (four pages), and **`kV` is a string**
  (the category's shared probe, literal: `group-by kV (23 values): [('66', 1498), ('60', 1466), ('115', 1380), …, ('500DC', 7), …]`) —
  classify on `kV_Sort`. Vintage 2025-07-10.
- **T20 — Shelters: CHHS's open-shelter list is empty today — a real empty state** (rebuilt daily at 07:00 PT;
  licence *"not to be aggregated"*); **FEMA's OID is lower-case `objectid`**; 1 California row is open.
  *(Re-probe 2026-10-21 15:25–15:31Z: FEMA ESF-6 `state='CA'` still **1 row**; the app counts CHHS and FEMA
  shelters **separately**, by source, never summed — CHHS's licence says "not to be aggregated".)*
- **T21 — CAL FIRE facilities are native California Albers (wkid 3310)** → `outSR=4326`; **931 active fire
  stations** (`TYPE LIKE 'FS%'`); CAL FIRE and contract-county stations, not every municipal station — the
  fusion strip says so.

### 4.6 Fusion and cascade on today's outage areas (re-probe)

`python -I probe.py fusion`, `python -I cascade.py`

```
## P5 · Fusion + cascade on today's outage areas (client point-in-polygon; server intersects for water)  2026-10-21T13:05:16Z
outage areas 30 exceededTransferLimit None
GAC hospitals fetched 454 exceededTransferLimit None
operating plants fetched 2082 exceededTransferLimit None
active CAL FIRE stations fetched 931
inside current outage areas: {'plant': 2}
   plants: [(11282648, 'Drum #1'), (11282648, 'Drum #2')] 
drinking-water systems whose service area intersects an outage area: 20 (POPULATION sum 2837834)
```
```
## P5b · Cascade per outage area — water systems whose service area intersects it, hospitals inside those service areas  2026-10-21T13:06:12Z
area OBJECTID | utility | county | customers | type | start | ETR | water systems intersecting
  11282653 | PGE | FRESNO | 521 | Not Planned | 2026-10-21T11:53:00Z | 2026-10-21T19:30:00Z | 0
  11282655 | PGE | ALAMEDA | 228 | Not Planned | 2026-10-21T11:20:08Z | 2026-10-21T18:15:00Z | 1
  11282647 | PGE | CALAVERAS | 134 | Not Planned | 2026-10-21T11:23:00Z | 2026-10-21T18:45:00Z | 0
  11282641 | PGE | SAN MATEO | 70 | Not Planned | 2026-10-21T08:09:25Z | 2026-10-21T18:15:00Z | 3
  11282656 | PGE | SUTTER | 58 | Not Planned | 2026-10-21T11:36:30Z | 2026-10-21T17:00:00Z | 0
  11282638 | PGE | SONOMA | 35 | Planned | 2026-10-20T15:37:09Z | 2026-10-20T23:30:00Z | 0
  11282651 | PGE | FRESNO | 21 | Planned | 2026-10-21T04:39:00Z | 2026-10-21T14:30:00Z | 2
  11282635 | PGE | PLACER | 11 | Not Planned | 2026-10-21T10:52:31Z | 2026-10-21T16:15:00Z | 1
  11282639 | PGE | SANTA CLARA | 11 | Planned | 2026-10-20T15:31:31Z | 2026-10-21T00:00:00Z | 1
  11282627 | PGE | COLUSA | 8 | Planned | 2026-10-20T16:33:34Z | 2026-10-20T20:30:00Z | 0
  11282642 | PGE | ALAMEDA | 6 | Not Planned | 2026-10-21T08:39:48Z | 2026-10-21T13:15:00Z | 1
  11282645 | PGE | SOLANO | 6 | Not Planned | 2026-10-21T12:44:39Z | None | 2
  11282654 | PGE | SAN MATEO | 5 | Planned | 2026-10-20T16:00:00Z | 2026-10-21T06:30:00Z | 1
  11282634 | PGE | PLACER | 4 | Not Planned | 2026-10-21T02:02:25Z | 2026-10-21T05:15:00Z | 1
  11282648 | PGE | PLACER | 4 | Planned | 2026-10-19T16:52:00Z | 2026-10-21T00:00:00Z | 0
  11282632 | PGE | PLACER | 3 | Not Planned | 2026-10-21T10:53:00Z | 2026-10-21T16:15:00Z | 1
  11282636 | PGE | ALAMEDA | 2 | Not Planned | 2026-10-21T11:19:21Z | 2026-10-21T14:30:00Z | 1
  11282650 | PGE | NEVADA | 2 | Not Planned | 2026-10-20T23:51:02Z | 2026-10-21T06:00:00Z | 0
  11282628 | PGE | FRESNO | 1 | Not Planned | 2026-10-21T01:10:00Z | 2026-10-21T17:00:00Z | 2
  11282629 | PGE | PLACER | 1 | Not Planned | 2026-10-21T02:05:16Z | 2026-10-21T05:15:00Z | 1
  11282630 | PGE | ALAMEDA | 1 | Not Planned | 2026-10-21T07:08:31Z | 2026-10-21T15:30:00Z | 1
  11282631 | PGE | EL DORADO | 1 | Planned | 2026-10-21T08:35:00Z | 2026-10-21T16:00:00Z | 2
  11282633 | PGE | SUTTER | 1 | Not Planned | 2026-10-21T12:04:41Z | 2026-10-21T16:45:00Z | 0
  11282637 | PGE | CONTRA COSTA | 1 | Not Planned | 2026-10-21T12:38:09Z | None | 2
  11282640 | PGE | KERN | 1 | Planned | 2026-10-21T06:59:46Z | 2026-10-21T14:00:00Z | 1
  11282643 | PGE | SANTA BARBARA | 1 | Not Planned | 2026-10-21T11:41:07Z | 2026-10-21T20:15:00Z | 1
  11282644 | PGE | PLACER | 1 | Not Planned | 2026-10-21T11:57:37Z | 2026-10-21T16:45:00Z | 1
  11282646 | PGE | SHASTA | 1 | Not Planned | 2026-10-21T08:52:29Z | 2026-10-21T18:00:00Z | 0
  11282649 | PGE | HUMBOLDT | 1 | Planned | 2026-10-20T14:30:12Z | 2026-10-20T21:15:00Z | 1
  11282652 | PGE | HUMBOLDT | 1 | Not Planned | 2026-10-21T10:29:29Z | 2026-10-21T17:00:00Z | 1
distinct systems 20 | largest by POPULATION:
    {"OBJECTID_1": 8891029, "WATER_SYSTEM_NUMBER": "CA1010007", "WATER_SYSTEM_NAME": "CITY OF FRESNO", "POPULATION": 545970, "SERVICE_CONNECTIONS": 145072, "COUNTY": "FRESNO"}
    {"OBJECTID_1": 8891026, "WATER_SYSTEM_NUMBER": "CA1010007", "WATER_SYSTEM_NAME": "CITY OF FRESNO", "POPULATION": 545970, "SERVICE_CONNECTIONS": 145072, "COUNTY": "FRESNO"}
    {"OBJECTID_1": 8895690, "WATER_SYSTEM_NUMBER": "CA0110001", "WATER_SYSTEM_NAME": "ALAMEDA COUNTY WATER DISTRICT", "POPULATION": 344000, "SERVICE_CONNECTIONS": 86959, "COUNTY": "ALAMEDA"}
    {"OBJECTID_1": 8891808, "WATER_SYSTEM_NUMBER": "CA1510003", "WATER_SYSTEM_NAME": "CWS - BAKERSFIELD", "POPULATION": 268129, "SERVICE_CONNECTIONS": 65279, "COUNTY": "KERN"}
    {"OBJECTID_1": 8892436, "WATER_SYSTEM_NUMBER": "CA0710003", "WATER_SYSTEM_NAME": "CONTRA COSTA WATER DISTRICT", "POPULATION": 210500, "SERVICE_CONNECTIONS": 60905, "COUNTY": "CONTRA COSTA"}
    {"OBJECTID_1": 8893240, "WATER_SYSTEM_NUMBER": "CA0110006", "WATER_SYSTEM_NAME": "CITY OF HAYWARD", "POPULATION": 162954, "SERVICE_CONNECTIONS": 36765, "COUNTY": "ALAMEDA"}
open acute hospitals inside those 20 service areas: 39
    ('CITY OF FRESNO', 'COMMUNITY REGIONAL MEDICAL CENTER-FRESNO', 'Emergency - Comprehensive')
    ('CITY OF FRESNO', 'ST. AGNES MEDICAL CENTER', 'Emergency - Basic')
    ('CITY OF FRESNO', 'COMMUNITY BEHAVIORAL HEALTH CENTER', 'None')
    ('CITY OF FRESNO', 'SAN JOAQUIN VALLEY REHABILITATION HOSPITAL', 'None')
    ('CITY OF FRESNO', 'FRESNO SURGICAL HOSPITAL', 'None')
    ('CITY OF FRESNO', 'KAISER FOUNDATION HOSPITAL - FRESNO', 'Emergency - Basic')
    ('CITY OF FRESNO', 'FRESNO HEART AND SURGICAL HOSPITAL', 'None')
    ('CITY OF FRESNO', 'BURNETT EXTENDED CARE CENTER', 'None')
    ('CITY OF FRESNO', 'COMMUNITY SUBACUTE AND TRANSITIONAL CARE CENTER', 'None')
    ('CITY OF FRESNO', 'COMMUNITY REGIONAL MEDICAL CENTER-FRESNO', 'Emergency - Comprehensive')
    ('CITY OF FRESNO', 'ST. AGNES MEDICAL CENTER', 'Emergency - Basic')
    ('CITY OF FRESNO', 'COMMUNITY BEHAVIORAL HEALTH CENTER', 'None')
join /2 NAME = CA_Counties County exact: 0 | case-folded: 58
```

- **The fusion today: 0 of 454 hospitals, 2 of 2,082 operating plants (Drum #1 and Drum #2, both in area
  11282648 — Placer, Planned, 4 customers, restore time passed), 0 of 931 stations inside PG&E outage areas.**
- **T12 — Co-location is not dependency.** A **1-customer** unplanned outage in Fresno (area 11282628)
  intersects the City of Fresno's service area, a system serving **545,970** people; naive chaining then lists
  nine hospitals *"downstream"*, among them the region's comprehensive emergency department. §4.4 measures the
  overlap: **0.005 %** of that service area. So every water item carries its **overlap share and tag**; hop-2
  hospitals are listed only under *large* or *partial* systems and counted under *touches*; **no population is
  summed** (the naive sum here is 2,837,834). Every item says *"inferred — validate with the utility"*.
- **T11 (again) — one system, several polygons.** `CA1010007 CITY OF FRESNO` comes back as `OBJECTID_1` 8891029
  **and** 8891026; counting polygons double-counts systems and their hospitals (39 listed, with repeats).
  Group by `WATER_SYSTEM_NUMBER`.
- **T5 (again)** — `join /2 NAME = CA_Counties County exact: 0 | case-folded: 58`.

### 4.7 Gated, dead and not browser-readable (re-probe)

`python -I probe.py gated`; CAISO with public DNS (this workstation's resolver fails on `caiso.com` — an
environment issue): `curl -s -o /dev/null -D - --doh-url https://dns.google/dns-query -H "Origin: http://localhost:8041" https://www.caiso.com/outlook/current/stats.txt`, then the same with `-X OPTIONS -H "Access-Control-Request-Method: GET"`
(headers filtered to `HTTP`, `Content-Type`, `Last-Modified`, `Access-Control-*`).

```
## P6 · Gated / dead / no-CORS lanes (re-test)  2026-10-21T13:04:55Z
CEC Substation/0: HTTP 200 ACAO '*' body {"error":{"code":499,"message":"Token Required","messageCode":"GWM_0003","details":["Token Required"]}}
Cal OES Hospitals/0: HTTP 200 ACAO '*' body {"error":{"code":499,"message":"Token Required","messageCode":"GWM_0003","details":["Token Required"]}}
PSPS Current (Public)/0: HTTP 200 ACAO '*' body {"error":{"code":499,"message":"Token Required","messageCode":"GWM_0003","details":["Token Required"]}}
PSPS Active (Public)/0: name 'Statewide_PSPS_Active_Outage_Areas' | objectIdField 'OBJECTID' | OID-typed ['OBJECTID'] | esriGeometryPolygon | maxRecordCount 2000 | capabilities Query | wkid 3857
   lastEditDate 2021-04-14T00:50:14.694000Z | dataLastEditDate 2021-04-14T00:50:14.694000Z
   fields: UTILITY:String, OUTAGE_ID:String, COUNTY:String, CITY:String, SF_LOAD_TIMESTAMP:Date, OBJECTID:OID, SHAPE__Area:Double, SHAPE__Length:Double
   ACAO '*' | Last-Modified Wed, 14 Apr 2021 00:50:14 GMT
   count 1
CAISO stats.txt: EXC URLError(gaierror(11002, 'getaddrinfo failed'))
NREL AFDC (no key): HTTP 403 ACAO '*' body {
  "error": {
    "code": "API_KEY_MISSING",
    "message": "No api_key was supplied. Get one at https://developer.nrel.gov/signup/"
  }
}
HIFLD NASA mirror: EXC URLError(gaierror(11001, 'getaddrinfo failed'))
```
```
2026-10-21T13:05:50Z
HTTP/1.1 200 OK
Content-Type: text/plain
Last-Modified: Wed, 21 Oct 2026 13:03:38 GMT
OPTIONS:
HTTP/1.1 403 Forbidden
```

Caltrans Lane Closure System, statewide (the category's shared probe, 11:03:02Z — literal):

```
STATEWIDE (11:03:02Z) {'rows': 11038, 'future(start>now)': 8472, 'in_window': 1742, '1097_in_place(1097 & !1098 & !1022)': 518, '1098_done': 648,
  '1022_cancelled': 1178, 'Full': 4802, 'lat_ok': 11038, 'indefinite': 40}
```

- **T15 — A token gate answers HTTP 200.** CEC Substations, Cal OES Hospitals and Cal OES PSPS Current each
  return `200` with `{"error":{"code":499,"message":"Token Required"}}` (and `ACAO *`). Check `body.error`,
  never the status code; label the feed gated; do not substitute.
- **T16 — "PSPS Active" is a 2021 fossil**: one row, `lastEditDate` 2021-04-14. Never draw it as an active
  shutoff. There is no live keyless PSPS feed.
- **T17 — CAISO is keyless and live but not browser-readable**: no `Access-Control-Allow-Origin` on `GET`,
  `OPTIONS` 403. The house server opens no sockets — not bound.
- **T18 — Fuel needs a key**: `403 API_KEY_MISSING` (the API moved to `developer.nlr.gov`).
- **T19 — The HIFLD NASA mirror is dead** (no IPv4 address: `getaddrinfo failed`).
- **T22 — Lane closures are planned work**: 8,472 of 11,038 statewide rows start in the future; 518 closures
  were in place. Planned work is the baseline, so Transportation is *no feed here* (§3.2).

### 4.8 Trap index

| # | Trap | Where it bites | Guard |
|---|---|---|---|
| T1 | outage areas PG&E only | exposure, fusion, lens | caveat on every exposure figure; impact from incidents |
| T2 | cadence 15 min (not 30); CDN cache 300 s; `?f=json` and `/query` from different fills | freshness, stale rule | time of record from the rows' response `Last-Modified`; poll 5 min; stale at 40 min |
| T3 | Active rows past their restore time; null estimate | lens header, briefing | "restore time passed" / "no estimate published"; never the toolkit ETA |
| T4 | four `OutageType` spellings | U vs planned | map 4 → 2; planned never counted |
| T5 | county case differs between layers | jurisdiction join | fold to upper case |
| T6 | `Impacted_Cutomers_Not_Planned` | cross-check | bind literally |
| T7 | intersects ≠ served (boundary slivers) | coverage | area share ≥ 0.5 %, at build |
| T8 | POU layer mixes CCAs, JPAs, a typed-IOU row; 2024 vintage | coverage | explicit reporting list; conservative exclusion; print vintage |
| T9 | undated population; differs from NRI | rate | one baseline, labelled undated |
| T10 | HCAI `ObjectId`; 1,000 page; 8 at (0,0); editable public service | hospitals | read OID; page; `LATITUDE<>0`; read-only |
| T11 | SABL `OBJECTID_1` + decoy `OBJECTID`; upper-cased stats alias; PII; one system → many polygons | water | read OID; read `N`; never request PII; group by system number |
| T12 | co-location ≠ dependency; population sums explode | lens | overlap share + tiers; hop 2 only under large/partial; no sums |
| T13 | plants wkid 4269; retired rows; energy codes | plants | `outSR=4326`; `Retired_Plant=0`; label lookup |
| T14 | transmission `/2`; 6,839 > 2,000; `kV` string | transmission | page; `kV_Sort` |
| T15 | token gate answers 200 + `{error 499}` | substations, hospitals, PSPS | read `body.error`; label gated |
| T16 | PSPS Active is a 2021 row | PSPS | never drawn; "no live PSPS feed" |
| T17 | CAISO no CORS | grid condition | not bound; stated |
| T18 | fuel API keyed | Fuel | no feed here |
| T19 | HIFLD mirror dead | — | not bound |
| T20 | CHHS empty is real; FEMA `objectid` lower-case | shelters | empty ≠ gap; read OID; label by source |
| T21 | CAL FIRE facilities wkid 3310; not every station | stations | `outSR=4326`; caveat |
| T22 | lane closures are planned work | Transportation | not bound; no feed here |

## 5. Build steps

**Path: the house vanilla pattern** (`strata/docs/guide/building-apps.md` §1) — MapLibre from a CDN, no
bundler, no npm dependencies, no keys, run with `node server.mjs`. How to write the three harnesses is the
`strata-app-build` skill. Build into this recipe's own `app/` folder, replacing whatever is there.

### 5.0 The wizard — the only choices a builder asks

| # | Question | Options → **default** | Sets |
|---|---|---|---|
| 1 | Jurisdiction on open | **California** · one county | `?j=` default, the first screen |
| 2 | Suggestion thresholds (unplanned customers without power per 1,000 residents) | **Moderate ≥ 5 · Significant ≥ 25** · custom pair | `THRESHOLDS`, printed on screen and in both exports as *"set by this app, not by FEMA"* |
| 3 | Operational period | **12 h from 07:00 PT** · 24 h from 07:00 · other start | `PERIOD = { lengthHours, anchor, timeZone: "America/Los_Angeles" }` |
| 4 | Theme on open | **dark** · light | `theme.mode`, the authored half of the basemap pair |
| 5 | Optional write-back to your own ArcGIS lifeline-status table | **off** · on (§5.9) | `WRITEBACK` |

Echo before building: *"California · thresholds 5 / 25 per 1,000 residents (this app's) · 12 h periods from
07:00 PT · dark · write-back off"* → confirm.

### 5.1 Files

```
app/
  index.html                 shell (§2.2), house tokens per mode (§2.6), one inline module
  lifelines.mjs              the domain — DOM-free; every network call through an injectable net.fetch
  layers.mjs                 the map spec (ESRI Web Map JSON), drawingInfo (§2.5b), Esri→GeoJSON, descriptors
  toolkit.mjs                the 8 lifelines × 30 components (§2.1), their evidence bindings and no-feed citations (§3.2)
  server.mjs                 zero-dependency static server; opens no sockets of its own
  scripts/build-coverage.mjs fetches the two electric-territory layers + the counties → coverage-ca.json
  coverage-ca.json           GENERATED — never hand-edited
  map-controls/              VENDORED @strata/map-controls dist/ — never hand-edited
  test-lifelines.mjs         LIVE suite
  test-render.mjs            OFFLINE suite
  drive.mjs                  BROWSER suite (headless Chrome over CDP)
  README.md                  the record (building-apps.md §5)
  shots/                     screenshots from drive.mjs
```

### 5.2 `lifelines.mjs` — the domain

DOM-free; imported unchanged by `index.html` and all three suites. It owns every number on the screen.

1. **Sources.** One descriptor per §3.1 row: `{ id, url, where, outFields, poll, oidField: null }`. At boot
   each source reads its `?f=json` and fills `oidField` from `objectIdField` — `OBJECTID` (Cal OES, CEC,
   counties, CAL FIRE, CHHS), **`ObjectId`** (HCAI, T10), **`OBJECTID_1`** (SABL, T11), **`objectid`**
   (FEMA, T20). Selection, flash and the lens key on it; the SABL decoy column `OBJECTID` is never read.
2. **`fetchJson(net, url, body?)`** — `GET`, or a form-encoded `POST` for geometry queries, with **no custom
   headers**. A `200` whose body is `{ error }` is a **failure** (T15), never zero rows. A timeout is a
   failure. On failure the source keeps its **last good** payload and records `{ failedAt, error }`; only the
   freshness indicator degrades. **Time of record** for the outage layers is the `Last-Modified` header *of
   the same response that carried the rows* — never a separate `?f=json` read, which may come from a
   different 300 s cache fill (T2).
3. **Outages.** Normalise each incident and area to `{ oid, utility, customers, county: COUNTY.toUpperCase(),
   type: 'unplanned'|'planned', status, start, etr, etrPassed, incidentId }`: `type` maps `Not Planned` and
   `Unplanned` → `unplanned`, `Planned` and `Planned maintenance` → `planned`, anything else → `unplanned`
   with a counted warning (T4); `etrPassed` = `status === 'Active' && etr != null && etr < now`; a null `etr`
   prints *"no estimate published"* (T3).
4. **Jurisdiction.** `California` or one county. The outage layers' `County`/`NAME` are **upper-case**, the
   counties layer's `County` is title case — join on `toUpperCase()` (0 of 58 exact, 58 of 58 folded, T5).
5. **`energyPowerGrid(J, outages, counties, coverage, now)`** → `{ U, P, pop, rate, coverage: { full,
   outside: [{ name, share }] }, fresh, suggested, rule, reason }` exactly per the §2.1 table. California is
   the sum of the 58 counties and is always partial. The rate is rounded for display to 3 significant figures
   and never to zero (*"< 0.01 per 1,000"*).
6. **Fusion.** Point-in-polygon (ray casting over the area's rings, holes respected) of hospitals, plants,
   stations and shelters against the current **outage areas** (PG&E only, T1); each asset gets `ci_inside`.
   Counts always carry their denominators and the caveat. **Water**: for each outage area, a `POST` query to
   SABL with the area's own rings (`geometryType=esriGeometryPolygon`, `inSR=4326`,
   `spatialRel=esriSpatialRelIntersects`, `returnGeometry=false`); collect `OBJECTID_1`s; fetch their
   geometry once (`outSR=4326`, `maxAllowableOffset=0.0005`); **group polygons by `WATER_SYSTEM_NUMBER`** (T11);
   **overlap share** = share of the system's area inside the union of outage areas, by `areaShare()` below;
   tag `large` ≥ 0.25 · `partial` ≥ 0.05 · `touches` (T12). **No population is ever summed.**
7. **`areaShare(target, mask, step)`** — deterministic grid sampling: points every `step` degrees over the
   target's bounding box (default: the larger of 0.0005° and bbox/200), weighted by `cos(lat)`, share = Σw
   inside target ∧ mask ÷ Σw inside target. Tested against the §4 equal-area values (tags must match; shares
   within ± 1 percentage point).
8. **`lens(area)`** — hop 1: assets with `ci_inside` in *this* area; water systems overlapping *this* area
   with their share against this area alone. Hop 2: hospitals inside the service area of a hop-1 system tagged
   `large` or `partial`; under `touches` systems, only the count (*"9 hospitals in its service area not
   listed — show"*), expandable. Each item: `{ hop, kind: 'geographic'|'physical-inferred', layerId, oid,
   label, tag }`. Arc endpoints: the area's label point → the item (centroid for a system).
9. **Toolkit roll-up** (`toolkit.mjs`): 8 lifelines × 30 components in the toolkit's order; each component
   `{ id, name, evidence: [...], suggestible: bool, noFeed: citation|null }`. `suggestible` is true **only**
   for Energy · Power Grid. Lifeline suggestion = worst suggested component when Yellow or Red, else none (a
   grey component blocks a Green lifeline suggestion). Evidence coverage = components with a measured impact ÷
   components.
10. **Recommendations and agreement.** `recommend({ jurisdiction, period, componentId | lifelineId, status,
    impacts, actions, limitingFactors, eta, by, overrideReason, suggestedAtTime })` → stored with `at`;
    `agreement(component)` → `agrees` · `overrides` · `no-suggestion` · `suggestion-changed` (when the current
    suggestion differs from the one recorded at recommendation time). *Back to suggested* writes a
    `cleared` entry; nothing is deleted.
11. **Periods.** `periodOf(t, { lengthHours, anchor, timeZone })` → `{ id, start, end, label }` in
    `America/Los_Angeles` with `Intl.DateTimeFormat` (DST-safe; tested on 2026-11-01). On a period boundary
    the board shows each component's previous-period status as *"P-1: Yellow"* beside a *not assessed this
    period* chip — the doctrine's colour is a snapshot per period; nothing carries forward silently.
12. **Local store** — one interface, `localStorage` in the browser and a `Map` in the suites; every read and
    write in `try/catch` (private windows throw). Keys `ci:v1:rec:<jurisdiction>:<periodId>`. Capped at 500
    entries per jurisdiction-period with *"capped at 500 — the oldest N were dropped from this browser"*.
    **There is no seed function.** A first run has an empty store.
13. **Exports.** `briefingModel(...)` → the §2.10 print structure; `statusJson(...)` → the §2.10 JSON. Both
    carry the notice text verbatim and the thresholds line.

### 5.3 `scripts/build-coverage.mjs` — the coverage table

Fetches the investor-owned and the publicly-owned electric territories (`/1` of each; static, edited
2024-08-28) and the 58 counties (`outSR=4326`). **Reporting** = `Pacific Gas and Electric`, `Southern
California Edison`, `San Diego Gas and Electric`, and the POU whose `Utility` starts `Sacramento Municipal`.
**Excluded as not distribution** = POU rows with `Type = 'CCA'`. Everything else is **outside the feed** —
including joint powers authorities and the row typed `IOU` inside the POU layer (T8); the rule is
conservative on purpose: a wrong inclusion can only withhold a Green suggestion, never create one. For each
county, `areaShare(county, territory)` for every territory whose bbox meets the county's; keep shares > 0.
Writes `coverage-ca.json = { source: [<two URLs>], territoriesEdited: "2024-08-28", generatedAt, minShare:
0.005, reporting: [...], counties: { "<County>": { full: bool, outside: [{ name, share }] } } }`. **The build
fails** if the result disagrees with §4.4 on the set of 18 full-coverage counties, or on any share printed
there by more than 0.25 percentage points — a sampling or parsing defect is what this guards.

> **Build note (2026-10-21) — the sampling step changed.** §5.2's default step `max(0.0005°, bbox/200)` put
> Placer / Liberty Utilities 0.281 pt from §4.4 — over the 0.25-pt check on resolution alone — so the build
> samples at **bbox/400** (max Δ 0.03 pt; `--div` may tighten it, never loosen the check). A target holding
> fewer than **2,000** samples at that step (a small water system) is **re-sampled** to ≥ 2,000, never
> reported as "no samples". A share within ± 0.2 pt of the 0.5 % floor is re-measured on a finer grid (Solano
> / City of Pittsburg, 0.498 %). Territories are built **with hole rings respected**; for LADWP the check
> also samples §4.4's filled-ring way and compares like with like (11.54 % holes kept vs 11.83 % filled —
> see the correction under §4.4).

### 5.4 `layers.mjs` — the map spec

`layers.json`-shaped (genuine ESRI Web Map JSON, EPSG:4326), held in `layers.mjs` and compiled to MapLibre
there. `baseMap` is the catalog's `vt-gray-dark`, resolved through the vendored `basemaps.js` — never a style
URL written by hand. Operational layers (top first): `sel-halo` · `lens-arcs` · `shelters` · `stations` ·
`hospitals` · `plants` · `water` · `outage-incidents` · `outage-areas` · `transmission` (visibility off) ·
`counties`. Two renderers in full (the rest follow §2.5b):

```jsonc
{ "id": "outage-areas", "title": "Power outage areas (Cal OES — PG&E areas only)", "layerType": "GeoJSON",
  "layerDefinition": { "drawingInfo": { "renderer": {
    "type": "uniqueValue", "field1": "ci_type",
    "uniqueValueInfos": [
      { "value": "unplanned", "label": "Unplanned outage", "symbol": { "type": "esriSFS", "style": "esriSFSSolid", "color": [224,49,49,56],  "outline": { "type": "esriSLS", "style": "esriSLSSolid", "color": [224,49,49,255],  "width": 1.5 } } },
      { "value": "planned",   "label": "Planned outage",   "symbol": { "type": "esriSFS", "style": "esriSFSSolid", "color": [240,140,0,40],   "outline": { "type": "esriSLS", "style": "esriSLSDash",  "color": [240,140,0,255],  "width": 1 } } }
    ] } } },
  "popupInfo": { "title": "Outage {IncidentId} — {UtilityCompany}", "fieldInfos": [
    { "fieldName": "County", "label": "County", "visible": true },
    { "fieldName": "ImpactedCustomers", "label": "Customers without power", "visible": true },
    { "fieldName": "OutageType", "label": "Type (as published)", "visible": true },
    { "fieldName": "Cause", "label": "Cause", "visible": true },
    { "fieldName": "StartDate", "label": "Started", "visible": true, "format": { "dateFormat": "shortDateShortTime24" } },
    { "fieldName": "ci_etr_text", "label": "Estimated restore (the utility's estimate)", "visible": true } ] } }
```

```jsonc
{ "id": "water", "title": "Drinking-water systems overlapping outage areas (SWRCB)", "layerType": "GeoJSON",
  "layerDefinition": { "drawingInfo": { "renderer": {
    "type": "uniqueValue", "field1": "ci_overlap",
    "uniqueValueInfos": [
      { "value": "large",   "label": "Overlap ≥ 25 % of the service area", "symbol": { "type": "esriSFS", "style": "esriSFSSolid", "color": [77,171,247,30], "outline": { "type": "esriSLS", "style": "esriSLSSolid", "color": [77,171,247,255], "width": 2.5 } } },
      { "value": "partial", "label": "Overlap 5–25 %",                     "symbol": { "type": "esriSFS", "style": "esriSFSNull",  "color": [0,0,0,0],      "outline": { "type": "esriSLS", "style": "esriSLSSolid", "color": [77,171,247,255], "width": 1.5 } } },
      { "value": "touches", "label": "Touches (< 5 %)",                    "symbol": { "type": "esriSFS", "style": "esriSFSNull",  "color": [0,0,0,0],      "outline": { "type": "esriSLS", "style": "esriSLSDash",  "color": [77,171,247,255], "width": 0.75 } } }
    ] } } },
  "popupInfo": { "title": "{WATER_SYSTEM_NAME}", "fieldInfos": [
    { "fieldName": "WATER_SYSTEM_NUMBER", "label": "System number", "visible": true },
    { "fieldName": "ci_overlap_text", "label": "Share of the service area inside outage areas", "visible": true },
    { "fieldName": "POPULATION", "label": "Population served (the system's whole service area)", "visible": true } ] } }
```

`ci_*` fields are materialised by `lifelines.mjs` (never Arcade). `AC_PHONE_NUMBER` and `AC_EMAIL` are never
requested (`outFields` lists the fields of §3.1 only). Polygon fills stay at low alpha; markers are
`esriSMSCircle` / `Square` / `Diamond` / `Triangle` only.

### 5.5 `index.html` — the shell and the loop, in order

1. **Shell** per §2.2: header, notice bar (persistent; the status line never carries a caveat), the ledger
   panel, the map section, the feed bar. The ledger is resizable by pointer **and** keyboard (300–560),
   `map.resize()` after every change. A global error handler; a favicon; `file://` refused with a one-line
   message.
2. **Map + controls.** `mountMapControls(null, { container: <map section>, catalog, theme: { mode },
   themeBasemaps: { light: "vt-gray", dark: "vt-gray-dark" }, recommendedExtras: ["usgs-imagery-topo",
   "usgs-topo", "vt-muted-dark"], layers: descriptors, topLayers: ["sel-halo", "lens-arcs"], onRestyle,
   onFit, onToggleLegend, legendOpen, closePopup, onError })` — **no `scale`** — then `new maplibregl.Map({
   style: controls.initialStyle(), transformRequest: basemapTransformRequest(catalog), preserveDrawingBuffer:
   true })` and `controls.setMap(map)`. `onRestyle` re-adds the app's sources **only when one is missing**,
   then `controls.applyLayerState()`. Identify clicks return early while `controls.isBusy()`.
3. **Boot.** Read the deep link (`j`, `lifeline`, `outage`). Load `coverage-ca.json`, the counties, the
   outage layers, then the asset layers in parallel. Render the ledger as each source lands (a row is never
   blank: *"checking…"*). Compute Energy · Power Grid, the fusion strip, the water overlaps.
4. **Jurisdiction.** The select lists *California* then the 58 counties. Changing it recomputes every row,
   emphasises the county, fits the map, writes `?j=` and switches the recommendation store to that
   jurisdiction.
5. **Ledger.** Eight rows in the toolkit order (never re-sorted), each with chip (hollow / solid / ring),
   word, evidence coverage, the measured-impact line (Energy), the exposure line, the agreement line, and
   the expander to its components. Component rows: their evidence, their no-feed citation, *Recommend…* /
   *Override…* / *Back to suggested*. Selecting a lifeline row flashes its asset layer and dims the others
   to 25 % (connection 5).
6. **Recommend** opens the app modal (z-index ≥ 50) with the §2.10 dialog; saved locally; the agreement line
   and the chip update; a toast *"Recommendation saved in this browser — local, not shared."*
7. **Fusion strip** (top-left card over the map): the §2.10 copy with denominators; rows adopt/release →
   zoom + flash that asset class's features inside outage areas.
8. **Cascade lens.** Click an outage area → `featureSelect` → the lens opens docked under the cluster with
   the banner, the area's header (restore time passed flagged), hop 1, hop 2 and the counted *touches*
   lines; arcs drawn on `lens-arcs`; item click → zoom + flash; second click releases. `Esc` closes it.
9. **Poll** outages every 5 min and daily sources hourly (`setTimeout` chains, not `setInterval`, so a slow
   fetch cannot stack); re-age every time label every 30 s; withdraw a stale suggestion at 40 min (§2.1);
   check the operational-period boundary on the same tick.
10. **Feed bar** — one row per bound source (time of record · time of fetch · measured cadence · last error)
    and one per gated / no-feed source with its §3.2 citation.
11. **Exports.** *Lifeline briefing* renders §2.10 into a print sheet (map image from
    `map.getCanvas().toDataURL()`), then `window.print()`. *Status JSON* downloads a Blob.
12. **Legend** — the evidence key, bottom-left, painted with a one-colour `linear-gradient` fill; click hides
    a class, shift-click isolates, `Esc` clears, each row `n of N`.
13. **Esc chain** exactly as §2.5. **Keyboard** exactly as §2.7.

### 5.6 `server.mjs`

Static files only; imports only `fs`, `http`, `path`, `url`; steps to the next free port (bounded, and says so);
path-traversal guard tested with encoded payloads; correct `Content-Type` for `.mjs` / `.json` / `.png`.
**No proxy** — which is why CAISO is not bound (T17).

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
A. Vendor the map controls (§5.7). Run scripts/build-coverage.mjs; confirm the 18 full-coverage counties of §4.4.
B. Write toolkit.mjs (8 lifelines × 30 components, §2.1) and lifelines.mjs (§5.2); write test-lifelines.mjs
   against the live services, inverting every trap T1–T22 on purpose.
C. Write layers.mjs (§5.4) and index.html (§5.5) — the shell, the controls, the jurisdiction, the ledger,
   Energy · Power Grid's suggestion with its evidence and age, the fusion strip.
D. Add Recommend / Override / Back to suggested and agreement — LOCAL — NOT SHARED, no seed path.
E. Add the cascade lens and its arcs, the feed bar, the legend, the Esc chain, the period boundary.
F. Add the lifeline briefing print sheet and the status JSON (§2.10).
G. Write test-render.mjs (node --check first) and drive.mjs (§6); screenshot; write README.md.
H. Walk the gate in §6.4. Harvest §7 into strata/docs/troubleshooting.md and regenerate the help site.
```

**The builder must refuse to:** seed any recommendation; suggest any colour for a component other than
Energy · Power Grid; suggest Green from an empty or partial-coverage feed; let exposure set a colour; add
planned outages to the measured impact; sum a water system's population as people affected; list hop-2
hospitals under a *touches* system without the user asking; read the SABL `OBJECTID` column; request
`AC_PHONE_NUMBER` or `AC_EMAIL`; wire an edit to HCAI; bind any feed in §3.2; show a utility's restore time
as the toolkit's *estimated time to status change*; re-sort the lifelines; hand-edit `map-controls/`; mount a
style URL on the map; add a public view, a sketch tool or a replay.

### 5.9 Optional write-back — your own ArcGIS lifeline-status table (off by default)

Coexistence only. **The signature loop never calls it, the board is complete without it, and with it off
nothing leaves the browser.**

- **Configuration** (`WRITEBACK`, entered in a settings dialog, never in the URL): the customer's table URL
  and a **field map** from `jurisdiction` · `periodStart` · `periodEnd` · `lifeline` · `component` · `status` ·
  `impacts` · `actions` · `limitingFactors` · `eta` · `by` · `at` · `agreement` to *their* field names.
  Nothing is assumed: the dialog reads the layer's `?f=json` and refuses unless `capabilities` contains
  `Create`, the server answers as an ArcGIS Server (`currentVersion` present — a read-only Strata Serve host
  is refused, as `@strata/auth-arcgis`'s `assertEsriBackend` does on the React path), every mapped field
  exists with a compatible type, and `objectIdField` is read from the metadata.
- **Token.** A short-lived, referer-bound token the customer's administrator issues, pasted into the dialog,
  **held in memory only** — never stored, never logged, never in an export or a screenshot. No password field
  exists.
- **Post.** On the operator's explicit *Also post to my ArcGIS table* on one recommendation: `POST
  <layer>/addFeatures` with the mapped attributes and no geometry. On `addResults[0].success` the entry
  shows *"local copy — also posted to <table title> at 14:25 (objectId N)"*; on failure it stays local and
  says why. **Never** to HCAI, Cal OES or any source the board reads (T10).
- **Tests.** The live suite runs the dialog's checks against a public read-only layer and asserts
  **refusal**; the offline suite asserts no network call is made while `WRITEBACK` is off.

## 6. Verify the app — in its own terms

### 6.1 `test-lifelines.mjs` — live (target ≥ 150 assertions)

- **Service contracts** for every §3.1 layer: identity, the OID read from metadata (`OBJECTID` · `ObjectId` ·
  `OBJECTID_1` · `objectid`), `outSR=4326` geometry in California, the empty-state shape (`County='ALPINE_NONE'`
  → `features: []`).
- **Each trap asserted present, on purpose** (T1–T22): outage areas carry only `PGE` while incidents carry
  four utilities; the response's `Last-Modified` equals `editingInfo.lastEditDate` to the second and the
  `Cache-Control` is `max-age=300`; ≥ 1 Active row with a past restore time (the day there is none, the suite
  says so rather than failing silently); the `OutageType` vocabulary has more than two strings; the county
  join is 0 exact and 58 folded; `/2`'s sum of `Number_Impacted_Customers` equals `/0`'s Σ `ImpactedCustomers`
  at the same `Last-Modified`; the misspelled `Impacted_Cutomers_Not_Planned` exists; SABL's
  `outStatisticFieldName:"n"` returns `N`; at least one `WATER_SYSTEM_NUMBER` has two polygons; HCAI has 8
  rows at (0, 0); CEC transmission `kV` is a string and `/0` does not exist; the three gated layers answer 200
  with `{error:{code:499}}`; the PSPS Active row is dated 2021; CAISO sends no `Access-Control-Allow-Origin`.
- **Arithmetic:** the suggestion table on fixed inputs (every row of §2.1, both coverage states, stale);
  `areaShare` against the §4 equal-area values (tags equal, shares ± 1 pt); ray casting with holes; the
  period function across the DST change; `coverage-ca.json` agrees with §4.4.
- **Cadence:** two reads of the outage layer ≥ 16 min apart see a new `Last-Modified` (or the suite prints
  that none was published and why it does not fail).

### 6.2 `test-render.mjs` — offline (target ≥ 200 assertions)

`node --check` the shipped module first (and a negative test: a duplicate `const` must fail and name the line).
Boot the real `index.html` body against the DOM + MapLibre stub (faithful `setStyle` / `styledata` / `idle`)
over synthetic payloads, and drive: eight rows in the toolkit order; 30 components; only Power Grid
suggestible; California → no suggestion (partial); Calaveras-shaped fixture → Green suggested, hollow; rate
5.0 → Yellow; 25 → Red; partial + 30 per 1,000 → *"at least Significant"*; empty feed + full coverage →
Green with the empty copy; empty feed + partial → grey; stale (record 41 min old) → withdrawn; failed refresh
keeps last-good and degrades only the feed bar; recommend → solid chip, *agrees*; different colour without a
reason → refused; with a reason → *overrides*; suggestion changes after → *suggestion changed*; back to
suggested → hollow, history kept; period boundary → *not assessed this period* + *P-1*; exposure never changes
a chip; planned customers never in U; the lens: hop 1, hop 2 under *partial*, counted under *touches*, no
population sum anywhere in the DOM text; the briefing model's Tier I and II grids, banner on every page, the
thresholds line, the notice; the JSON shape; **no seed path** (fresh store → *not assessed* everywhere);
write-back off → no network call; legend filter / isolate / Esc; Esc order; keyboard; ledger resize by
keyboard.

### 6.3 `drive.mjs` — real headless Chrome over CDP (target ≥ 150 assertions)

Drive the signature loop on live data; screenshot the first screen (California, the ledger with Energy's
evidence line and the coverage reason — **the board opens on its signature**), a county with full coverage,
both themes, the open basemap gallery, a cascade lens on a live outage area, the recommendation dialog, the
briefing print sheet and the phone layout. Plus:
- **Map controls conformance** — `runMapControlsConformance({ tools: {}, expect: { scale: false, minLayers: 1 } })`;
  its passed/failed counts join the total.
- **Basemap** — the gallery lists all 33 catalog entries (Recommended + More); no request to a host matching
  `BASEMAP_DENY`; `styleDelegateUrls(map.getStyle())` all match `BASEMAP_HOSTS`; theme swap
  moves `vt-gray-dark` ↔ `vt-gray`; an explicit pick survives a theme swap. Screenshot the same view on
  `osm-dark` and `vt-gray-dark` and keep the pair the screenshot supports.
- **Liveness** — block the Cal OES host mid-session (`Fetch.enable` + `Fetch.failRequest`): the ledger keeps
  its evidence, the feed bar says *refresh failed … showing …*; advance the clock past 40 min → the Power
  Grid suggestion is withdrawn; unblock → recovers.
- **Empty state** — fulfil the outage query with `features: []`: the designed empty copy; the map stays drawn.
- **Software compositor** — one run with `--disable-gpu`: nothing over the map paints a blank box.
- **Geometry** — the lens and the drawer clear the cluster; resizing the ledger changes the map canvas box;
  nothing overlaps the attribution.

### 6.4 The gate — the emergency checks, every one

- [ ] **Freshness on screen** for every source — time of record (from the same response), time of fetch,
      measured cadence — and a forced refresh failure keeps last-good data and withdraws a stale suggestion (§6.3).
- [ ] **The empty state renders** against an empty outage response (§6.3); every no-feed component shows its
      citation (§6.2).
- [ ] **Every local state says "LOCAL — NOT SHARED"** — the ledger's recommendations, the dialog, the toast,
      both exports — and both exports open.
- [ ] **Nothing seeded** — a fresh browser shows *not assessed this period* on every lifeline; there is no
      seed code path to label.
- [ ] **No screen claims authority** — the notice bar on screen, the banner on every briefing page, the
      notice in the JSON; restore times labelled as the utility's estimates.
- [ ] **No distance anywhere** — the board states containment and overlap only; no km, mile or drive-time
      word in the DOM or the exports.
- [ ] **Never silently truncated** — fusion counts with denominators; *touches* hop-2 hospitals counted; the
      store cap prints its message.
- [ ] **Exposure never colours** and **Green only with full coverage** — asserted offline and on live data.
- [ ] **The standard map controls** — cluster in order, gallery with the full catalog, `check-drift` **OK**,
      conformance green, a screenshot of the open basemap gallery in the handback.
- [ ] **No deny-listed basemap request**; basemap from the catalog; theme swap works.
- [ ] **English only**; no `lang-switch`; LTR.
- [ ] **The build used no private file except `.private/data_sources/data_sources_*.md`** — and in fact
      none: every URL is in §3.
- [ ] **The first screen answers the question** — eight lifelines, Energy's evidence, its age and the reason
      for its suggestion, by screenshot.
- [ ] Three suites green; the README states **N assertions (a live + b offline + c browser)**, the date, the
      run command, the honest limits and anything unverified.

**Honest limits to print in the README.** One component in thirty can be suggested from a keyless feed.
Outage areas are PG&E only, so exposure is PG&E-territory only. The population baseline is undated and the
rate is a proxy (no keyless source publishes customers served per county). The coverage test uses utility
territories edited 2024-08-28. Utility restore times are the utilities' estimates and are often past. The
cascade is co-location, never topology; no backup-power status is published for any asset. Substations,
PSPS, CAISO and fuel are gated. Recommendations are one operator's, in one browser, until exported.

## 7. Harvest into `strata/docs/troubleshooting.md`

Add each as *symptom → cause → guard*, marked, after the build confirms it (then regenerate the help site with
`python3 strata/docs/help/build_site.py`).

**Data traps** `[data]`
1. **A cadence "measured" from two reads can be a sampling artefact.** Reads at 11:09 and 11:30 saw
   `lastEditDate` jump 10:56 → 11:26 and were recorded as a 30-min cadence; reads at 13:04, 13:10, 13:12, 13:17
   saw 12:56:10 → 13:11:12 — 15 minutes. Guard: measure cadence from consecutive *changes*, polling at a
   fraction of the claimed interval, and print the claim beside the measurement (§5 *Services and hosts*).
2. **Metadata and data come from different cache fills.** ArcGIS Online answers both `?f=json` and `/query`
   with `Cache-Control: max-age=300` from a CDN; a count read at 13:12 had already changed while `?f=json`
   still showed the previous edit. Guard: take the time of record from the `Last-Modified` header of the
   response that carried the rows.
3. **"Intersects" a utility territory is not "served by" it** — a county test by `esriSpatialRelIntersects`
   reported LADWP inside Fresno County on a 0.016 % boundary sliver. Guard: an area share with a stated floor.
4. **A publicly-owned-utility layer mixes wires utilities with CCAs and joint powers authorities**, and one row
   is typed `IOU`; acronyms are `""`, `" "` or null. Guard: an explicit, conservative reporting list.
5. **County names differ in case between two state layers** (`FRESNO` vs `Fresno`): 0 of 58 exact matches,
   58 of 58 folded (§1 *Identity*).
6. **One water system, several polygons** — the same `WATER_SYSTEM_NUMBER` under two `OBJECTID_1`s; counting
   polygons double-counts systems and everything downstream (§1 *Identity*).
7. **Co-location is not dependency** — a one-customer outage area intersects the service area of a
   545,970-person water system (0.005 % overlap) and, by naive chaining, "reaches" nine hospitals. Guard: an
   overlap share, tiers, and never a population sum (§4 *Geometry*).
8. **A public service that advertises `Create,Delete,Update`** (HCAI's facility listing) — bind it read-only;
   the capability is not an invitation.
9. **An undated baseline** — a county layer's `Population` with no vintage, summing to 38,340,074 where
   FEMA's NRI says 39,501,350. Print it as undated; never mix two baselines in one rate.

**App and library gaps** `[core: open]`
10. **No connection action sets a layer's visibility** — "select a lifeline, show its layers" cannot be
    authored in `connections`. Candidate action: `setLayerVisibility { layerIds, visible }`.
11. **No trigger on a clock boundary** — operational periods (07:00 / 19:00) need a `timer` with a wall-clock
    anchor, not an interval. Candidate: `TimerSource` `{ at: "07:00", timeZone }`.
12. **Freshness capture is per app** — time of record from the same response, measured cadence, CDN age,
    last-good. Candidate: a freshness block on `@strata/data-source` sources, read by a registry `feed-bar`.
13. **Area share is not available to a vanilla app** — `@strata/processing` is Turf-backed but needs a build;
    the house pattern re-implements grid-sampled `areaShare`. Candidate: ship `areaShare` and ray casting as a
    plain ES module beside the vendored map controls.
14. **Three widget candidates** shipped app-local with fallbacks — `lifeline-ledger`, `cascade-lens`,
    `feed-bar` (§2.9). Promote under `COMPONENT-MANIFEST.md` §10.2 when a second recipe needs one; the
    silhouette is a template candidate, **"lifeline-board"** (a fixed-category status ledger with
    suggested-then-recommended chips — grid operations, ports, campuses).

## 8. Sources

**Standards and doctrine** (read for §1)
- FEMA, *Community Lifelines Toolkit*, Version 2.1, July 2023 — slide 13 *Community Lifeline Components*
  (the 30 components, read 2026-10-21 from the toolkit pages as republished by the City of Bellevue,
  `bellevuewa.gov/…/pages-from-fema_lifelines-toolkit-v2.1_2023.pdf`, because `fema.gov` refused a scripted
  download), slides 23, 25, 26, 31, 32, 48.
- FEMA, *Incident Stabilization Guide* (Operational Draft), November 2019.
- FEMA, Community Lifelines page — *2024 Community Lifelines Doctrine Update* (last updated 8 March 2024).
- CISA, *Infrastructure Dependency Primer* (dependency kinds: physical, cyber, geographic, logical).
- NSM-22, April 2024 (16 critical infrastructure sectors).

**Data** (all probed 2026-10-21; URLs in §3)
- Cal OES — Statewide Power Outages (Public View) `/0` `/1` `/2`; Statewide PSPS Active / Current (Public);
  `Hospitals` (gated); investor-owned and publicly-owned electric service territories.
- California Geoportal — `Boundaries/CA_Counties`.
- HCAI — Current Healthcare Facility Listing; `facilitylist` (not bound).
- State Water Resources Control Board, Division of Drinking Water — System Area Boundary Layer.
- California Energy Commission — Power Plants; Transmission Lines `/2`; Substations (gated).
- CHHS — California Open Shelters. FEMA — ESF-6 Open Shelters.
- CAL FIRE — Facilities for Wildland Fire Protection (Public View).
- CAISO — Today's Outlook (not browser-readable). NREL / NLR — alternative-fuel stations API (keyed).
- The California inventory — `.private/data_sources/data_sources_ca.md`; national feeds —
  `.private/data_sources/data_sources_national.md`.

**Library** — `recipes/README.md` (recipe anatomy) · `recipes/COMPONENT-MANIFEST.md` (§3b `mapControls`, §4
connections, §6c theme-following basemap, §10 freestyle charter) · `strata/docs/guide/app-design.md` ·
`strata/docs/guide/building-apps.md` · `strata/docs/guide/map-controls.md` · `strata/docs/troubleshooting.md` ·
`strata/docs/how-to/find-and-verify-data.md` · `strata/packages/map-controls/README.md` · the
`strata-app-build` skill.

*Esri, ArcGIS and CARTO are used nominatively to identify their services; this app is not affiliated with or
endorsed by them. It coexists with the EOC's own systems of record — WebEOC, the Community Lifeline Status
System, Esri's Community Lifelines Editor — and replaces none of them.*
