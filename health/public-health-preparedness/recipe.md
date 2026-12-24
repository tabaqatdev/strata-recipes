# Recipe — Public Health Preparedness (Health & Community)

> **State: RESEARCHED — buildable.** §§1–5 are complete, every endpoint is curl-verified, and §4 carries
> its literal output. Traps are numbered **PHP-1 … PHP-27** and cited by number from §3, §5 and §6.

**Template:** **`ops-command` — Operations Command Board, re-scoped.** Header **scenario** selectors filter
everything; a **full-width KPI strip** in big numerals; a gauge/site column, a **boxed centre map**, and a
**break-first list**; a serial chart and a tab-stacked table below. *The KPI strip is full-width and the map
is boxed centre — the silhouette is **not** a map with a side column, and **not** a full-bleed map under a
floating strip.* **Light theme; the template's dark wall mode is dropped deliberately** — this board is read
in a planning meeting, not on a wall, and dropping the wall mode is also part of what keeps this app off
incident-response ground. The shape is fixed; §2 writes it out in full so no other file is needed to build it.

**Published brief** — verbatim from the product site's Health category page, read 2026-08-23:

> **Public Health Preparedness** · جاهزية الصحة العامة · Status: **Soon**
> EN: "Surveillance and response mapping tied to the emergency COP"
> AR: "الترصّد ورسم الاستجابة مرتبطاً بالصورة التشغيلية للطوارئ."
> Standard: **NIMS health annex**

*The brief is quoted as published, in both languages. **The application itself ships English only** — one
language, LTR throughout, no language switcher and no bilingual labels.*

---

## 0. Purpose — **RULED AND RE-SCOPED 2026-08-23**

> **If a surge of this size arrived in this jurisdiction, where does the health system break first — and
> which populations are behind the break?**

> **⚠ THIS SOLUTION WAS RE-SCOPED, and the re-scope is the ruling.** The provisional purpose — *"is the
> health sector's capacity holding across this jurisdiction right now, and where does it break first?"* —
> was **a common operating picture with a health skin**, and it lost twice. It lost on **ground**: a
> different product family already owns the live incident clock, with an incident anchor and a
> feed-freshness apparatus this app would have had to imitate. And it lost on **data**: no open statewide
> bed or staffing feed is on the record, so its headline lane would have been a *generated* live status
> board — the least defensible artefact this category could ship. **The incident-clock health-status board
> is ruled back to the emergency category.**

**The decision it drives.** **Pre-position, resource, or write the mutual-aid annex — before an incident.**
This is a **planning clock**, not an incident clock, and the distinction is the product.

**The buyer of record — RULED: PUBLIC.** A county or state public-health emergency-preparedness lead
operating under the NIMS health annex.

**The unit of answer — RULED.** A **break-point per area under a chosen scenario**, with the population
denominator behind it named.

**The number that is new.** **Health-sector-specific capability under a hypothetical load** — the health
annex's own resource categories (bed and isolation capability, emergency-service level, points of
dispensing, air transport) measured against a surge the analyst chooses, with **who depends on each site
that breaks**.

**What the re-scope bought, and it is the reason to prefer it.** The surge screen is computed from
**licensed** attributes that are already verified and published — the licensed-facility inventory with its
facility levels and emergency-service level, heliports, the vulnerability index, tract population. It needs
**no live feed at all**, and therefore **the synthetic headline lane disappears entirely**. That is
strictly better than any framing of the original.

**Two lanes ruled, so §1 does not re-open them.** **Live bed / staffing status is OUT OF SCOPE** — not
synthetic, not empty-but-planned: the incident clock is another product's, and this app does not render it.
**Surveillance indicators**, if unprobed or blocked, render **empty with their citation** and are never
generated — a generated surveillance indicator is indistinguishable from a fabricated public-health claim.

---

## 0.1 Sibling devices this app may not reuse — **RULED 2026-08-23**

| Sibling | The device it owns | What that forbids here |
|---|---|---|
| **A shipped sibling in this category** | the draggable **coverage curve** (a cumulative population distribution with the governing rule drawn on it and moved by hand), the **"who's outside" cohort list**, the **closure page** (remove a facility, read before / after / who moves), the **hearing packet** (a printable evidence document generated from live state), **population-anchored origins** | none of these may be reused, in any skin, at any scale. No draggable threshold on a distribution · no "how many people are beyond X" curve · no named cohort-of-the-excluded as the signature list · no re-answering "what does closing this unit do to the drive" · no hearing-style evidence packet as the centrepiece |
| **an adjacent product family — the incident common operating picture** | an **incident rail**, a **self-assembling incident picture** (perimeter, damage, shelters, closures, cameras), **live freshness badges**, a **human-verified update feed**, a **generated situation report**, an **operational-period replay** | **none of these, in any skin.** This app is pre-incident. It has no incident anchor, no feed to age, no report to generate from live state, and nothing to replay |
| **an adjacent product family — the unattended watch wall** | **per-feed freshness dots with cadence labels**, an **unattended self-rotating** view cycle, a high-severity **anomaly interrupt** that breaks the rotation | **none of these.** No rotation, no freshness dot, no escalation break-in. Nothing on this board moves unless the analyst moves it |
| the **CoC divergence panes** | two synced panes comparing counted need against funded inventory | **do not build a two-count divergence panel.** This app's device is a **scenario**, and that sibling has none |
| the **coverage scoreboard** | affected-population totals that recompute as you pan | do not make the stat strip the app |

**The recorded limit that constrains the design.** The mapped ambulance layer carries **base-of-operations
addresses only — no units, no staffing, no response zones**, so **no response time may be computed from
it**. Say so on screen rather than implying one.

---

## 0.2 Data — the lanes, as probed

*Every row below was probed on **2026-08-24**; the literal output is in §4 of this file, not anywhere else.
Recorded California lanes live in `.private/data_sources/data_sources_ca.md` and
`.private/data_sources/data_sources_national.md`.*

| Lane | Source | Status after §4 |
|---|---|---|
| **Capability spine** | **HCAI licensed-facility listing** — 10,961 rows, of which **458 General Acute Care Hospitals** carry `ER_SERVICE_LEVEL_DESC` and `TOTAL_NUMBER_BEDS` | **bound.** 332 open ED-capable sites · 72,826 licensed beds |
| **The statutory rating** | **HCAI `SPC_Buildings`** — 43 facilities carrying at least one **SPC-1** building, 100 buildings in all | **bound, with its 2021-12-29 vintage on screen** (PHP-6) |
| **Population + vulnerability** | **Cal OES republication of CDC/ATSDR SVI 2022**, tract, 9,109 rows, 39,356,104 people, `RPL_THEMES` · `EP_NOVEH` · `EP_UNINSUR` | **bound.** 68 tracts suppressed as `-999`, holding 99,070 people (PHP-16) |
| **Operational Area frame** | **HCAI `CA_Counties`** layer **15** — 58 counties carrying **both** county-name forms | **bound** — it is the join reconciliation key (PHP-21) |
| **Air transport** | **Caltrans Hospital Heliports** — 170 permitted pads | **bound as labelled context only** — no key to the licence register (PHP-14) |
| **Ambulance bases** | Cal OES `AmbulanceServices` layer 1 — 209 base-of-operations addresses | **bound as labelled context only.** No response time may be computed from it. **Since 2026-10-13 the service answers `499 Token Required` and is gone from the publisher’s listing** — the app ships the 2026-08-24 snapshot and says so |
| **Surveillance** | **CDC NSSP ED-visit trajectories** (open, keyless, weekly) | **statewide only.** California publishes **zero** county-level values — 11,774 of 11,977 CA rows read `Data Unavailable` (PHP-18). The county slot renders **empty with its citation** |
| Syndromic detail (CalSyS / ESSENCE) | credentialed | **401, zero-byte body** (PHP-19). Named on screen as the slot the customer fills behind its own perimeter. **Never generated** |
| Alternate-care-site inventory | Cal OES `COVID19_Medical_Surge_Facilities_ESF8` | ⛔ **DISQUALIFIED.** 919 of 955 rows carry no attributes and stack on one identical coordinate (PHP-15). The lane renders **EMPTY with its citation** |
| **Live bed / staffing status** | — | **OUT OF SCOPE.** Not synthetic, not empty-but-planned: the incident clock is another product's, and this app does not render it |

**After the re-scope this app has no generated lane at all.** Every number on its face is computed from
licensed and rated attributes the state publishes. That is the strongest data position available here, and
it is why the re-scope is worth its cost.

---

## 0.3 The boundaries this design is built inside — **stated here as rules, in this app's own words**

These are hard constraints, not preferences. Every one of them is enforced somewhere in §2, and §6 tests
several of them.

- **Never patient-level data**, under any framing — not de-identified, not sampled, not "just for the demo".
  PHI stays inside the customer's perimeter, always.
- **A suppressed cell says "suppressed"** on screen and in every export, and **never renders as zero**. A
  blank a reader will take for a zero is a disclosure defect, not a formatting choice.
- **A model-based estimate carries its interval**, and a geography the model does not cover reads
  **"no estimate"**, never `0`. Zero is a measurement; absence is not.
- **A generated lane is labelled generated**, on screen, wherever the number appears, and is never mixed
  into a measured figure. *This app has no generated lane.*
- **Read-only.** No write path, no per-feature edit, no case-management surface, no queue. The app runs
  identically on Strata Serve and on ArcGIS **because it never writes to either**.
- **A geographic screen, never a certification.** Not a network-adequacy determination, not a provider
  directory, not an appointment-availability or wait-time measure, not a legal determination — and
  **every screen and every export says so**.
- **A travel-time claim names its routing engine and where it runs**, and inside a customer deployment that
  engine is **self-hosted**; a public router receiving the customer's geography is a security finding, not a
  rate-limit inconvenience. **No engine is named in this recipe, and therefore this app publishes no travel
  time and no distance at all** — its proximity assignment is a **labelled straight-line nearest-site
  assignment**, said on screen and in every export. §2.9 states what that simplification costs.
- **Every travel number says "car assumed."** This app emits none; where the assumption would otherwise be
  invisible it is *measured* instead, from the published no-vehicle-household rate on the same tract layer.
- **No keyed provider, no cloud round-trip.** Basemaps are the keyless open set. Every bound host is
  reachable from inside a health organisation's network or is cached at build time.
- **Never truncate silently.** A cap says what it measured and offers to measure the rest.
- **English only**, LTR, one language. The capability sweep records *i18n — deliberately not used:
  English-only product decision*.

**Devices already shipped in this product family, and reserved.** A sibling application in this category has
shipped and owns five devices. **None of them may be reused, in any skin, at any scale:**

1. **The coverage curve** — a cumulative distribution of population against a travel measure with the
   governing rule drawn onto it as a **draggable rule**, where moving the rule re-reads a deficit.
2. **The "who's outside" cohort list** — the named list of places and populations on the far side of that
   rule, adopted row by row into the map and back.
3. **The closure page** — remove a facility from supply and read the same measure **before / after /
   who moves**.
4. **The hearing packet** — a printable, dark-on-white evidence document generated from the app's live
   state, carrying the finding, the threshold and its authority, the bands, the cohort with its intervals,
   the provenance and the limits.
5. **Population-anchored origins** — measuring from population-weighted settlement anchors rather than
   tract internal points, with the alternative policy **badging every number it emits**.

**Concretely, this application must not:** lead with a draggable threshold on a distribution · render a
"how many people are beyond X" curve · make a named cohort-of-the-excluded its signature list · re-answer
"what does closing this unit do to the drive" · or generate a hearing-style evidence packet as its
centrepiece. An export is fine; **an export shaped as that packet is not.**

*The adjacent-family prohibitions — no incident rail, no self-assembling incident picture, no verified update
feed, no generated situation report, no operational-period replay, no per-feed freshness dot, no unattended
rotation, no anomaly interrupt, no two-count divergence panes, no extent-recomputing scoreboard as the app —
are written out in full in §1.1 above, which is standalone prose by construction.*

---

## 1. Study — **COMPLETE 2026-08-24.** Business first, then the rule, then the boundary.

*Everything below was read on **2026-08-24** unless dated otherwise. Benchmarks are recorded with **what
was actually opened** and **where the fetch failed**; a row that could not be page-verified says so and is
not used as evidence. Nothing here is quoted from an internal assignment list.*

---

### 1.A · The business, as the market actually runs it today

The buyer's problem is not that nobody has mapped health facilities. It is that **the surge question and
the capability record live in different tools, and neither one carries the other's half.** Four distinct
product families were opened, and each stops in the same place.

| What was opened | What it actually does | Where it stops — and why that leaves this app room |
|---|---|---|
| **Juvare `EMResource` / `BedSync`** — the live-status incumbent (`juvare.com/emresource/`, `…/bedsync/`) | Real-time regional bed availability, ventilator and PPE counts, EMS diversion status, facility status boards. Vendor states **4,000+ client organisations across all 50 states** | It answers **"what is free right now."** It cannot answer *"what happens if."* It is also **already bought** — this app must not try to be a cheaper EMResource, and does not render a status lane at all |
| **ASPR TRACIE — Healthcare Coalition Surge Estimator Tool** (2019, `asprtracie.hhs.gov/…/resource/7159`) | The federal method for a coalition surge number. An **`.xlsm` spreadsheet**: each hospital submits conventional and contingency capacity to its coalition, which aggregates it for local, state and federal planning | **It has no geography and no denominator.** It produces a coalition total; it cannot say *which places* break or *who is behind the break*. It also **depends on every hospital choosing to report** — a reporting burden, not a data source |
| **PACER "Surge" — Hospital Surge Capacity, a web-based simulation tool** (Toerper, Kelen, Sauer et al., 2017; `asprtracie.hhs.gov/…/resource/6377`) | A simulation of **one hospital's** response strategies, by archetype (large urban / midsize community / small rural). Published finding: combining all strategies simulated surge capacity at **30–40 % of staffed beds** | **Not a map, and one facility at a time.** It is the closest thing to a surge model in the literature and it is explicitly aspatial. Its 30–40 % figure is a *citable published multiplier*, not a competitor |
| **HHS emPOWER Map** (`empowerprogram.hhs.gov/about-empowermap.html`) | De-identified Medicare totals — enrollees, and those with claims for **electricity-dependent durable medical equipment** — at national / state / county / **ZIP** level, **updated monthly**, with near-real-time natural-hazard overlays. Stated purpose: shelter siting, resource allocation, evacuation assistance, power-restoration priority | Verified on the page: it shows **no health-care facility capacity, no bed counts, no emergency-service capability and no scenario modelling**. It is the demand side with **no supply side**, and its ZIP geography does not align to the tract denominators everything else here uses |
| **HCAI "Hospital Earthquake Safety: Then and Now"** (`hcai.ca.gov/visualizations/facility-earthquake-safety-progress/`) — the publisher's own atlas | Hover a ratings bar, see where SPC-1…SPC-5 buildings are; hover a facility diamond, see how many rated buildings sit there. Temporal coverage **2001–2021**, annual, building granularity | **It is a compliance-progress chart with a locator map.** It renders the rating and stops. **No population, no scenario, no capability arithmetic.** Re-rendering the rating on a map is therefore *not* a product — the join to who depends on the building is |
| **Esri health preparedness** (`esri.com/en-us/industries/health/focus-areas/health-preparedness`) | Page-verified: ArcGIS Pro, ArcGIS Online, **Survey123**, Dashboards, Business Analyst, Spatial Analyst, plus a *Situation Awareness* widget and a **Hospitalization & PPE Inventory** solution | A **capability stack plus a data-collection form**, not a surge answer. The named solution's core is a **survey a hospital fills in** — a write path, which this category forbids outright. Coexist; never claim to replace |
| **FEMA RAPT** (`fema.gov/emergency-managers/practitioners/resilience-analysis-and-planning-tool`) | **403 to a machine fetch, twice.** Present on the roster by reputation only | **Not usable as evidence.** Step 3b re-checks it in a browser. What is claimed about RAPT here: **nothing** |

**The pattern the roster reveals, and it is the business case.** The framework tools carry the **rule but no
geography** (the Surge Estimator). The mapping tools carry the **geography but no rule** (emPOWER, the
HCAI atlas). The commercial platform carries **now but never "if"** (EMResource). The academic tool
carries the **model but one hospital at a time** (PACER Surge). **Nobody joins a licensed, rated capability
record to a population denominator under a chosen scenario.** That gap is the product.

**One more market fact, recorded because it changes the sales motion, not the design.** The surge estimate
federal guidance actually asks for is assembled **from hospital self-report**. An app that produces a
first-pass answer from **published attributes with no reporting burden at all** is not competing with that
spreadsheet — it is what a planner opens *before* sending it, and what they use to see whose returns are
missing. Say that; never claim to replace the coalition process.

---

### 1.B · The rules that decide it — named, cited and read

*A health app whose §1 cannot name the rule is a topic, not a product. Five instruments govern this one and
they are not interchangeable: two create the **obligation**, two define the **capability** the app
measures, and one is the **coordination doctrine** the published brief gestures at.*

**The obligation — why anyone must answer this question at all.**

1. **42 CFR § 482.15 — CMS Condition of Participation: Emergency Preparedness** (read in full at
   `law.cornell.edu/cfr/text/42/482.15`; `ecfr.gov` redirected to an unblock gateway and did not serve).
   Four paragraphs are load-bearing, quoted because the app is built to feed them:
   - **(a)(1)** the emergency plan must *"Be based on and include a documented, **facility-based and
     community-based risk assessment**, utilizing an all-hazards approach."* → The **community-based**
     half is the half no hospital can produce alone, and it is exactly what this app renders.
   - **(a)(3)** the plan must *"Address patient population, including, but not limited to, **persons
     at-risk**; the type of services the hospital has the ability to provide in an emergency."* → The
     regulation itself pairs *at-risk population* with *services available*. That pairing **is** this
     app's unit of answer, written into federal law.
   - **(b)(6)** surge staffing, including integration of State and Federally designated professionals
     *"to address **surge** needs during an emergency."*
   - **(b)(7)** *"The development of **arrangements with other hospitals and other providers to receive
     patients** in the event of limitations or cessation of operations."* → The mutual-aid annex. This
     app's output is the evidence behind who those partners should be.

2. **California Health & Safety Code § 1797.153 — the MHOAC Program** (read at
   `codes.findlaw.com/ca/health-and-safety-code/hsc-sect-1797-153/`). Every California county
   (Operational Area) must ensure development of a **medical and health disaster plan**, and the statute
   enumerates the functions it must cover — among them, verbatim: *"Assessment of immediate medical
   needs," "Coordination of disaster medical and health resources," "Coordination of patient distribution
   and medical evaluations," "Coordination with inpatient and emergency care providers," "Coordination of
   out-of-hospital medical care providers,"* and *"Coordination of the establishment of temporary field
   treatment sites."* → **This statute names the buyer and names the deliverable.** It is the single most
   important citation in this section.

**The capability — what the app is actually allowed to count.**

3. **California Code of Regulations, Title 22, Division 5, Chapter 1, Article 6 — the licensed emergency
   service levels.** § 70411 defines *"Basic emergency medical service, physician on duty"* as *"the
   provision of emergency medical care in a specifically designated area of the hospital which is staffed
   and equipped **at all times** to provide prompt care for any patient presenting urgent medical
   problems"*; **Comprehensive** and **Standby** are separately defined licensed levels in the same
   article. → The emergency-service-level field carried on the licensed-facility inventory is **not a
   descriptive label — it is a regulatory status with a definition**, which is precisely why a break point
   computed on it is defensible and one computed on a bed guess is not. (`law.cornell.edu` served § 70411;
   the neighbouring section numbers are confirmed in Step 3b, not asserted here.)

4. **The Alfred E. Alquist Hospital Facilities Seismic Safety Act as amended by SB 1953 (1994), H&SC
   §§ 130000–130070 — the SPC / NPC ratings and the 1 January 2030 operability deadline.** SPC runs **1 to
   5**: **SPC-1** is a building that **may be at risk of collapse** in a strong earthquake; **SPC-5** is a
   building *"reasonably capable of providing services to the public **following** a strong earthquake."*
   By **1 January 2030**, acute-care hospital buildings must not merely survive a major earthquake but be
   **capable of providing ongoing services after one**. → **This is the rule that turns a hazard into a
   capability verdict.** It is a statutory rating, per building, already assigned by the regulator.
   *(Both `hcai.ca.gov` seismic pages returned **403 to a machine fetch**; the definitions above come from
   the published dataset description and from STRUCTURE magazine's account of the statute —
   `structuremag.org/article/seismic-safety-in-california-hospitals/`. Step 3b transcribes the official
   definitions in a browser rather than citing a secondary source.)*

**The doctrine — and a correction the published brief needs.**

5. The brief names the standard as the **"NIMS health annex."** Read precisely, **NIMS is a management
   system, not a scoring rule**, and there is no document by that name. What actually governs is **ESF-8,
   Public Health and Medical Services** — federally the National Response Framework's ESF #8 Annex,
   coordinated by HHS through ASPR; in California, **Cal OES's State Emergency Plan Public Health and
   Medical (ESF-8) Annex** and the **CDPH/EMSA Public Health and Medical Emergency Operations Manual**,
   operating through the MHOAC and RDMHC structure of § 1797.153. Alongside it sits **ASPR's *Health Care
   Preparedness and Response Capabilities* (2016)**, whose **Capability 4, Medical Surge**, ASPR states as:
   health-care organisations *deliver timely and efficient care to their patients even when the demand for
   health-care services exceeds available supply*, with the coalition supporting the transition from
   **conventional → contingency → crisis** surge response. → **The app says ESF-8 and § 1797.153 on
   screen, and treats NIMS as the coordination doctrine it sits inside — not as a rule it scores against.**
   *(The ASPR capabilities PDF 404'd on its redirect host; the catalogue record at
   `asprtracie.hhs.gov/…/resource/4271` — title, agency, 2016 — and ASPR's own Capability 4 goal statement
   are what is cited. Step 3b pastes the literal fetch.)*

---

### 1.C · The ONE business question, the decision, and the unit of answer

> ### If a surge of this size arrived in this jurisdiction, where does the health system break first — and which populations are behind the break?

**The decision it drives — three named acts, each with a rule behind it.** ① **Pre-position and resource:**
which parts of the operational area get the cache, the alternate-care-site plan, the air-transport
assumption. ② **Write the mutual-aid annex:** who the receiving partners are when a site is limited or
ceases operating — the **§ 482.15(b)(7)** arrangement, and § 1797.153's *"coordination of patient
distribution."* ③ **Supply the community half of every member hospital's risk assessment** — the
**§ 482.15(a)(1)** community-based, all-hazards assessment that no single facility can author for itself.

**The clock is a planning clock, and the distinction is the product.** This app is read **before** anything
happens, in a planning meeting, against a scenario the analyst chooses. It has no incident, no feed, and
nothing that ages.

**The unit of answer.** A **break point per area under a chosen scenario**, with the **population
denominator named**. One row of the answer reads: *under this scenario, this area's rated qualifying
capability falls below its assumed demand; the sites that cause it are these; the people behind them are
this many, with this vulnerability profile.*

---

### 1.D · The buyer of record — **PUBLIC. Picked, not split.**

**The county Operational Area's Medical Health Operational Area Coordinator (MHOAC) and the county
public-health emergency-preparedness lead** — the office **§ 1797.153 makes legally responsible** for the
operational area's medical and health disaster plan. Second reader: the **regional health care coalition**
assembling its Capability 4 surge picture. State ESF-8 staff read the same screen one level up.

**The private buyer is refused here, deliberately.** A hospital system asking *"can my site absorb more,
and what is my return"* is a different product with a different denominator, and letting it in would drag
this app toward a facility ledger or an investment ranking. This app measures **outward from the
jurisdiction's population to the capability that serves it** — a public act, funded by preparedness money,
answering a statutory planning duty. **What kills this sale** is an app that overstates a screen as a
determination, or that cannot show its arithmetic in front of a coalition that will argue with it.

---

### 1.E · PHI — settled here, in §1, as the category requires

**The question survives as an aggregate question. It was tested, not assumed.**

Answering it honestly at the *individual* level would require four things, and **all four are refused or
reshaped in this section**, not deferred to a design:

| What a patient-level answer would need | Ruling, made here |
|---|---|
| Modelled casualties as people | **Refused.** Demand is **resident population** from published tract counts, multiplied by a **stated, cited surge assumption**. The app forecasts no casualties |
| Real-time occupancy — who is in which bed | **Out of scope entirely**, and a live status board is another product's ground |
| Transfer and patient-distribution histories | **Refused.** The app renders *rated capability and who depends on it*, never where patients actually went |
| Syndromic / notifiable-condition case detail | **Never rendered at person level.** See the surveillance ruling below |

**The reshaping this forces, stated plainly because it is a real loss.** The app **cannot** say *"this
scenario produces 400 patients needing a burn bed."* It says *"this area's population, under the stated
multiplier, exceeds the capability licensed and rated to serve it — by this much, and with these people
behind it."* That is a **screen on a stated assumption, not a casualty forecast**, and every screen and
export says so. Anyone who wants the first sentence needs patient-level data, and that data never enters
this template under any framing — not de-identified, not sampled, not "just for the demo."

**Two aggregate lanes are usable precisely because someone else already did the suppression.** The
vulnerability index is a **place-based index built from 5-year American Community Survey estimates across
16 variables in four themes** (socioeconomic status; household characteristics and disability; racial and
ethnic minority status; housing type and transportation), published by CDC/ATSDR at **census-tract** level.
The electricity-dependent DME totals are **de-identified Medicare aggregates**. Both are published to be
used this way. **Neither is a person.**

**The surveillance lane — now a finding, not a guess.** California's syndromic surveillance is **CalSyS**,
which runs on CDC's **BioSense platform** and is read through **ESSENCE**; **SB-159, effective 1 July
2024**, gives CDPH authority to require syndromic submissions from hospitals with emergency departments.
The data therefore **exists and is legally mandated — and access is authorised through health departments,
not published.** That flips the design consequence: this is **not a dead lane, it is a credentialed lane
the buyer already holds the credential for.** The app ships it as a **named, empty, citation-bearing slot
the customer fills behind their own perimeter** — never generated, because a generated surveillance
indicator is indistinguishable from a fabricated public-health claim.

---

### 1.F · The number that would be NEW

> **Rated capability at risk, with its population denominator** — for each area under a chosen scenario,
> **the share of the population whose nearest qualifying emergency capability sits at a site the scenario
> disqualifies**, and the named sites that cause it.

**Why no benchmark can emit it**, one line each, from what was read above: the regulator publishes the
**rating** with no population; the federal at-risk map publishes the **population** with no capability, at
a ZIP geography that does not align; the vulnerability index publishes **vulnerability** with no supply at
all; the coalition spreadsheet publishes a **total** with no geography, and only for hospitals that chose
to report; the academic simulator publishes a **per-hospital percentage** with no map; and the commercial
platform publishes **now**, never *if*.

**What makes it computable rather than aspirational, and this is the finding of the study.** California
publishes, per **hospital building**, its **statutory SPC and NPC ratings together with a HAZUS-assessed
probability of collapse in a significant earthquake** — an open **CC-BY** dataset from the licensing
regulator, its main CSV resource **updated 12 August 2026**, with an API. That means the **hazard verdict
is already assigned by the rule-maker**: the app does not model whether a building survives, it **reads
the rating the statute produced** and joins it to the population that depends on that building. A screen
built on a regulator's own rating is defensible in a room that will argue with it; a screen built on a
modelled fragility curve is not.

*(Provenance, honestly: `data.chhs.ca.gov` returned **403** to both a machine fetch and its CKAN
`package_show` API; the dataset was read through the state's mirror at
`lab.data.ca.gov/dataset/seismic-ratings-and-collapse-probabilities-of-california-hospitals`, which gave
publisher, licence, resource dates and the row grain. **Column names and row counts are asserted nowhere
in this recipe** — Step 3b's §4 pastes the literal output, and the 403 is itself a §4 finding.)*

---

### 1.G · The honest scope — and the ceiling no app in this family may exceed

**What it is.** A **pre-incident geographic screen** over **licensed and rated** health-system attributes,
run against a scenario the analyst chooses, reporting where capability falls below assumed demand and who
is behind each break.

**What it is not, and every screen and every export says so:** not a certification, not a determination,
not a network-adequacy finding, not a provider directory, not an appointment-availability or wait-time
measure, and **not situational awareness**.

**The one limit that matters most here, stated first because it is the one a hospital will challenge:**
**licensed and rated is not staffed and open.** A site licensed for a Comprehensive emergency service and
rated to remain operable can still be unable to take a patient tonight, for staffing reasons no open
statewide layer carries. The app measures **the capability the state has licensed and rated**, and says so
on its face. Anyone who needs *staffed and open* needs the live platform the buyer already owns.

**Carried down, unchanged, from what this product family has already proved it may not claim:**

- **No response time is computed from the mapped ambulance layer** — it carries **base-of-operations
  addresses only: no units, no staffing, no response zones.** Rendered as context, labelled as such.
- **No live bed or staffing status**, in any form. Not synthetic, not "empty but planned."
- **A model-based estimate carries its interval**; a geography the model does not cover reads **"no
  estimate,"** never `0`. **A suppressed cell says "suppressed"** on screen and in every export.
- **Every travel number says "car assumed"**, and a travel-time claim **names its routing engine and where
  it runs** — self-hosted inside a customer perimeter, or it is a **labelled straight-line buffer**.
- **Read-only.** No write path, no per-feature edit, no case-management surface — it runs identically on
  either backend because it never writes to either.
- **Never truncate silently:** a cap says what it measured and offers to measure the rest.
- **A generated lane is labelled generated** wherever it appears — and after the re-scope **this app has no
  generated headline lane at all**, which is the strongest data position it could have taken.

---

### 1.H · The market mismatch, stated plainly — and sharper than usual for this one

**The verified market is US-California, because California is where this data is *verifiable*, not
necessarily where the buyer is.** Every layer this app stands on is either a California regulator's
publication or a national dataset filtered to California.

**And here the mismatch has a second edge that must not be glossed.** The strongest scenario this app can
run — **the seismic one — is the least portable thing in it.** The building-by-building SPC/NPC rating with
a collapse probability exists because **California, alone, legislated it** (SB 1953 and the Alquist Act);
no other state issues an equivalent per-building operability rating. So:

- **What is portable:** the obligation (**42 CFR § 482.15** is federal), the coalition framing (ASPR's
  capabilities), the vulnerability index, and the national multi-peril risk substrate — all national.
- **What is California-only:** the rated-operability spine, and with it the sharpest form of the new
  number.
- **The honest consequence:** outside California this app **degrades to licensed emergency-service level
  against hazard exposure and population**, losing the rating join. **That is still a real product outside
  California, and a materially better one inside it.** Any claim of national parity would be false, and
  this recipe makes none.

---

### 1.I · Language — English only, and no promise is made

The application ships **English only, LTR, one language, with no language switcher and no bilingual
labels.** The published brief is quoted bilingually as positioning; **that name does not enter the app, a
field alias, a popup label or a presentation.** The capability sweep records *i18n — deliberately not used:
English-only product decision*.

**One out-of-scope finding, recorded and not acted on.** California's *public-facing* emergency health
communication carries genuine threshold-language obligations, and products aimed at residents inherit
them. **This app's reader is a planner, not a resident** — a county MHOAC, a preparedness lead, a coalition
convening — so the obligation does not attach to this surface. If a resident-facing derivative is ever
wanted, the language question changes with the audience, and that is **an allocation decision, not a §1
one**.

---

### 1.J · What the study changes

1. **The re-scope is confirmed by the market, not only by the data.** The live-status question is not
   merely unsourced for us — it is **owned by an entrenched platform the buyer very likely already
   licenses**, on the vendor's own claim of 4,000+ client organisations across all fifty states. Building
   a thin version of it would have been the worst available outcome. **Nothing about the pre-incident
   framing needs revisiting.**
2. **The scenario gains a spine that was not in the plan.** A **statutory, per-building operability rating
   with a hazard-specific collapse probability, published open by the regulator and refreshed this
   month**, is a stronger scenario input than the scaffold anticipated. The scenario's *hazard* axis
   should lead with the one the rule already adjudicates.
3. **The surveillance lane is upgraded from "expected to fail" to "credentialed, and the buyer holds the
   credential."** It renders empty with its citation **and names CalSyS / ESSENCE as what fills it** —
   a sales asset rather than a hole.
4. **Three fetch failures are logged as §4 work, not written around.** `hcai.ca.gov`, `data.chhs.ca.gov`
   (page **and** CKAN API) and `fema.gov`'s RAPT page all refused a machine fetch, and ASPR TRACIE's
   surge-capacity pilot summary is a **scanned document whose body text would not extract** — only its
   section headings did. **No claim in this section rests on any of them.**
5. **One denominator caution for the design.** The at-risk electricity-dependent totals are **ZIP-level**
   while every other denominator here is **tract-level**. That lane is a **badge and a context read, never
   a denominator** — mixing the two geographies silently is exactly the class of error this category
   cannot survive.

---

## 1.1 · Sibling collisions — confirmed, and written to stand alone

*This section is **standalone prose by construction.** The finished recipe cannot reference a sibling file,
so every prohibition below is **stated in full here**, in this app's own words. §0.1 above is the ruling's
audit trail; **this is the text that governs the build.***

### 1.1.a · Against the shipped application in this product family

**A sibling application in this family has already shipped, and it owns five devices. None of them may be
reused here, in any skin, at any scale.**

1. **The coverage curve** — a cumulative distribution of population against a travel measure, with the
   governing rule drawn onto it as a **draggable rule**, where moving the rule re-reads a deficit.
   → **Forbidden here.** This app must **never lead with a draggable threshold on a distribution**, and
   must render **no cumulative population-against-a-measure curve** anywhere. Its scenario controls are
   **discrete selectors** — hazard, severity, affected area — that filter a board; never a rule slid along
   an axis to see who crosses it.
2. **The "who's outside" cohort list** — a named list of the places and populations on the far side of that
   rule, adopted row by row into the map and back.
   → **Forbidden here.** This app's signature list is a **break-first list of areas ordered by how early
   they fail under the chosen scenario** — a list of *places whose capability gives way*, never a named
   **cohort-of-the-excluded** presented as the app's protagonist. The population behind a break is an
   **attribute of the break**, reported on the row; it is never the list itself.
3. **The closure page** — remove a facility from supply and read the same measure **before / after / who
   moves**.
   → **Forbidden here**, and this is the sharpest line in this section, because the two look similar and
   are not. That sibling asks *what does closing this unit do to the drive.* **This app never removes a
   site to re-measure travel.** A site fails here because **a rule and a rating say it fails under a stated
   hazard**, and the read is *capability against assumed demand*, not *before-and-after distance*. **No
   before/after travel comparison, no who-moves reallocation, no remove-a-facility control.**
4. **The hearing packet** — a printable, dark-on-white evidence document generated from the app's live
   state, carrying the finding, the threshold and its authority, the bands, the cohort with its intervals,
   the provenance and the limits.
   → **Forbidden here as a centrepiece.** An export is fine; **an export shaped as that packet is not.**
   This app's printable output is a **planning read-out of a scenario** — its assumptions, the break-first
   ordering, the sites and the denominators — and it is **not laid out as a narrative evidence document
   for a hearing**, because this app is not evidence for a proceeding. It is an input to a plan.
5. **Population-anchored origins** — measuring from population-weighted settlement anchors rather than
   tract internal points, with that alternative policy **badging every number it emits**.
   → **Forbidden here.** This app does not adopt that origin policy and **carries no origin-policy badge**,
   because it is not a travel-measurement product. Where it needs proximity at all, that is **secondary
   context**, labelled, and never the axis of the answer.

**The one-line test.** That sibling's answer is **a population count against a movable threshold**. This
app's answer is **a break point per area under a chosen scenario**. If a screen here can be read as *"how
many people are beyond X,"* it has drifted into the sibling and must be re-cut.

### 1.1.b · Against the incident common operating picture (an adjacent product family)

That family's product assembles an **incident-anchored picture**: an incident rail down the side, a
selected incident whose perimeter, damage, shelters, evacuation zones, closures and cameras **assemble
themselves** around it, each carrying a **live freshness badge**, a dossier with a **human-verified update
feed**, a **generated situation report**, and an **operational-period scrubber** for replay.

→ **None of it, in any skin.** This app has **no incident rail, no incident anchor, no self-assembling
incident picture, no verified update feed, no generated situation report and no operational-period
replay.** It is **pre-incident by construction**: there is nothing to anchor on, no feed to age, no live
state to report from and nothing to replay. **It says on screen that it is a scenario screen, not
situational awareness** — and that sentence is a design requirement, not a caption.

### 1.1.c · Against the unattended watch wall (an adjacent product family)

That family's product runs **unattended**: a self-rotating cycle of panes for a whole shift, **per-feed
freshness dots with cadence labels**, and a high-severity **anomaly interrupt** that breaks the rotation
and snaps to an escalation pane.

→ **None of it.** **No rotation, no auto-play, no freshness dot, no cadence label, no escalation
break-in.** **Nothing on this board moves unless the analyst moves it.** The board is read by a person in a
planning meeting, in a **light theme**, and the dark wall mode that shape usually carries is **deliberately
dropped** — which is also part of what keeps this app off incident-response ground.

### 1.1.d · Against the two-count divergence sibling

Another sibling in this category compares **two published annual counts** — a counted need beside a funded
inventory — in **two synced panes** with one legend and one class-break set, reporting a **standing
shortfall** with both vintages on screen.

→ **Do not build a two-count divergence panel, and do not build synced comparison panes.** That sibling has
**no scenario at all**; a standing shortfall between two published counts is a different question with a
different arithmetic. **This app's device is the scenario**, and it is the thing that sibling may never
have. The separation only holds if this app does not borrow the pane pair.

### 1.1.e · Against the extent-recomputing scoreboard sibling

Another sibling leads with a **bold stat strip over a full-bleed map that recomputes affected-population
totals on every pan and zoom**, with the *uncovered cell* as its protagonist.

→ **Do not let the stat strip become the app.** This app's KPI strip reports the **chosen scenario's**
verdict; a pan may recompute what is in view, but the strip is **the scenario's read-out, not the
navigation**, and the map is a **boxed centre panel between a gauge column and the break-first list** —
explicitly **not** a full-bleed map under a floating strip.

### 1.1.f · Against the per-facility record sibling

A further sibling opens **one facility's record** as a two-sided ledger — what it is licensed to do and how
much of that is used, beside where its patients actually come from and how much of its catchment leaves.

→ **This app never opens a facility profile as its protagonist**, and never renders a per-site utilisation
ledger or an origin distribution. A site appears here **only as a cause of a break** — named on a row,
flashed on the map, carrying the rule that disqualified it and the population behind it. **It never ranks a
site as an investment** either; another sibling owns ranking, and this app's ordering is *how early an area
fails*, not *what to buy first*.

### 1.1.g · The recorded limit that constrains the design, restated in this app's own words

The mapped ambulance layer carries **base-of-operations addresses only — no units, no staffing, no response
zones. No response time may be computed from it, ever.** It renders as labelled context, and the app **says
so on screen** rather than implying a response capability it cannot measure.

---

**Verdict.** **Nothing invalidates the solution — the study strengthens it, and it reshapes the design in
one place.** The re-scope is confirmed from the market side as well as the data side (the live-status lane
is *owned* by an entrenched national platform, not merely unsourced), and the surge screen's **hazard axis
should now lead with the one California's own statute already adjudicates** — the per-building **SPC/NPC
operability rating with its HAZUS collapse probability**, published open by the licensing regulator and
refreshed this month — at the honest cost, stated in §1.H, that this strongest scenario is also the **least
portable** part of the product outside California.

---

## 2. UI design spec

**Template: `ops-command` — Operations Command Board, re-scoped, light.** The shape is fixed and is written
out below in full; nothing outside this file is needed to build it.

### 2.0 · The app in one line, and the loop that is the app

> **Set a scenario in the header; read where the health system breaks first and who is behind each break.**

**The signature loop, end to end:** *pick a disqualifying rule and a surge posture in the header → the KPI
strip, the gauges, the map and the break-first list all recompute → click a break-first row → the map flies
to that Operational Area and **flashes the sites that caused its break** → the site column names each one,
the rule that disqualified it, its licensed beds and the population behind it.* Nothing on this board moves
unless the analyst moves it.

**The unit of answer, on one row:** *under this scenario, this Operational Area's rated qualifying
capability falls short for this share of its population; the sites that cause it are these; the people
behind them are this many, with this vulnerability profile.*

### 2.1 · Three cuts inside the assigned shape — and the pick

The silhouette is given. What is not given is which reading occupies its centre. Three were drawn:

| Cut | What the board leads with | Why it was rejected / picked |
|---|---|---|
| **A · Rate board** | every Operational Area's *qualifying beds per 10,000* against a chosen comparison line | **Rejected as the lead.** The comparison line is a number *this app chooses*, and a screen whose headline rests on a line nobody legislated loses the room it is read in. It also destabilises on small denominators (**PHP-25**: Modoc reads 141.02 beds/10,000 off 1,692 people). Kept as the **second** reading, in the gauge column, permanently labelled *a chosen comparison, not a standard* |
| **B · Site ledger** | a ranked list of hospitals by risk, with each site's record as the protagonist | **Rejected outright.** A per-facility record opened as the protagonist, and a ranking of sites, are both devices other products in this family own. This app's ordering is *how early an area fails*, never *what to buy first*, and a site appears here only as the **cause of a break** |
| **C · Exposure board** ✅ | **the share of each Operational Area's population whose nearest qualifying emergency capability sits at a site the scenario disqualifies** | **Picked.** The verdict is **the regulator's own rating**, not a line this app invented — SPC-1 is a statutory category meaning *may be at risk of collapse in a strong earthquake*. There is no threshold to argue with, only a rating and a denominator. It is also the only cut of the three that produces a **break-first ordering** rather than a ranking |

**The measured headline the pick produces** (default scenario · seismic rule · conventional posture ·
statewide): **4,430,506 Californians — 11.26 % — live in a tract whose nearest ED-capable licensed hospital
carries at least one SPC-1 building.** 35 of 332 sites disqualified, 10,100 of 72,826 licensed beds removed,
22 of 58 Operational Areas exposed, and **48.09 % of the exposed population lives in a top-quartile-SVI
tract**. Every one of those figures is reproduced from §4.

### 2.2 · Layout skeleton — desktop

```
┌──────────────────────────────────────────────────────────────────────────────────────────────────┐
│ HEADER (app-shell)                                                                               │
│  Break First · Public Health Preparedness            [ Board | Assumptions ]   [◐ theme]         │
│  SCENARIO ▸ Disqualifying rule: (•) Seismic — SPC-1 out  ( ) Standby out  ( ) Comprehensive only  │
│                                 ( ) Baseline — none out                                          │
│             Surge posture:      (•) Conventional  ( ) Contingency +30%  ( ) Crisis +40%           │
│             Operational Area:   [ All 58 ▾ ]                                    [ Clear all × ]   │
├──────────────────────────────────────────────────────────────────────────────────────────────────┤
│ NOTICE BAR  (persistent — true as long as the data is on screen)                                 │
│  Pre-incident scenario screen — not situational awareness, not a certification. Licensed and      │
│  rated ≠ staffed and open. Rating vintage 2021-12-29 · licence register 2026-08-24.               │
├──────────────────────────────────────────────────────────────────────────────────────────────────┤
│ KPI STRIP — full width, five cards, big tabular numerals                                          │
│ ┌────────────┐┌────────────┐┌────────────┐┌──────────────┐┌────────────────────────────────────┐ │
│ │ 4,430,506  ││ 35 of 332  ││ 22 of 58   ││10,100 of     ││ 48.1 %                             │ │
│ │ people     ││ ED-capable ││ Operational││72,826        ││ of the exposed live in a           │ │
│ │ behind a   ││ sites      ││ Areas      ││licensed beds ││ top-quartile-SVI tract             │ │
│ │ disqualified│ disqualified│ exposed    ││ removed      ││ 8 tracts / 9,217 people: no estimate│ │
│ │ site 11.26%││            ││            ││              ││                                    │ │
│ └────────────┘└────────────┘└────────────┘└──────────────┘└────────────────────────────────────┘ │
├──────────────┬───────────────────────────────────────────────┬───────────────────────────────────┤
│ GAUGE + SITE │  BOXED CENTRE MAP  (framed, rounded, inset)   │  BREAK-FIRST LIST                 │
│ COLUMN 300px │  ┌─────────────────────────────────────────┐  │  380px                            │
│ ┌──────────┐ │  │  Operational Areas shaded by exposure    │  │  ordered by the share of the      │
│ │  ◕ 11.3% │ │  │    clear · break · break-severe · ▨ no   │  │  area's population behind a       │
│ │ statewide│ │  │      estimate (hatched, never blank)     │  │  disqualified site                │
│ │ exposure │ │  │  ● qualifying ED site                    │  │ ┌───────────────────────────────┐ │
│ └──────────┘ │  │  ▲ DISQUALIFIED ED site (flashes on a    │  │ │ Yuba County        91.78 %   │ │
│ ┌──────────┐ │  │      break-first row click)              │  │ │   74,990 of 81,705 · SVI 0.82│ │
│ │  ◕ 15.94 │ │  │  ✚ heliport (context)  ▫ ambulance base  │  │ │ Sutter County      83.16 %   │ │
│ │ beds/10k │ │  │      (context — no response time)        │  │ │ Imperial County    72.99 %   │ │
│ │ statewide│ │  │  ─ Operational Area outline              │  │ │ Trinity County     70.60 %   │ │
│ │ a chosen │ │  │                                          │  │ │ Inyo County        70.38 %   │ │
│ │ comparison│ │  │  [legend — filters]      [lng/lat/zoom]  │  │ │ … 17 more areas exposed      │ │
│ └──────────┘ │  └─────────────────────────────────────────┘  │ └───────────────────────────────┘ │
│ SITES        │  straight-line nearest-site assignment ·      │  SURVEILLANCE SLOT                │
│ CAUSING THIS │  no routing engine · no travel time claimed   │ ┌───────────────────────────────┐ │
│ AREA'S BREAK │                                               │ │ Respiratory ED visits         │ │
│ ┌──────────┐ │                                               │ │ this Operational Area:        │ │
│ │ADVENTIST │ │                                               │ │   NO ESTIMATE PUBLISHED       │ │
│ │HEALTH AND│ │                                               │ │ California, week to 2026-08-15│ │
│ │RIDEOUT   │ │                                               │ │   0.43 % ▁▂▃▂▁▂▄  Increasing  │ │
│ │221 beds  │ │                                               │ │ NSSP · state level only       │ │
│ │1 SPC-1   │ │                                               │ └───────────────────────────────┘ │
│ │157,402   │ │                                               │  [ data actions on selection ]    │
│ │behind it │ │                                               │                                   │
│ └──────────┘ │                                               │                                   │
├──────────────┴───────────────────────────────────────────────┴───────────────────────────────────┤
│ BOTTOM BAND                                                                                       │
│ ┌──────────────────────────────┐ ┌──────────────────────────────────────────────────────────────┐│
│ │ SERIAL CHART                 │ │ TAB-STACKED TABLE                                            ││
│ │ areas by exposure share      │ │ [ Areas ] [ Disqualified sites ] [ Tracts behind the break ] ││
│ │ ▇▇▇▇▇▇▇▇▇ Yuba               │ │ [ Assumptions & provenance ]                                 ││
│ │ ▇▇▇▇▇▇▇▇  Sutter             │ │  sortable · CSV / GeoJSON export · suppressed cells say so    ││
│ │ ▇▇▇▇▇▇▇   Imperial …         │ │  "+N more · capped, not complete" on every cap                ││
│ └──────────────────────────────┘ └──────────────────────────────────────────────────────────────┘│
├──────────────────────────────────────────────────────────────────────────────────────────────────┤
│ FOOTER  A geographic screen on licensed and rated attributes — not a certification, not a network- │
│  adequacy finding, not a provider directory, not situational awareness. Read-only. English only.  │
└──────────────────────────────────────────────────────────────────────────────────────────────────┘
```

**Phone / `responsive.small`.** The three-column band collapses to a single column in reading order —
**KPI strip → break-first list → map → gauge + site column** — because on a phone the *ordering* is the
product and the map is the evidence. The bottom band stacks under it; the header's scenario control
collapses to a single summary chip that expands on tap. Every `row` in §2.3 carries the collapse.

### 2.3 · The `AppLayout` sketch

Only registry widgets and only manifest config keys. `$ref` marks the map spec this app reads.

```jsonc
{
  "version": "1",
  "theme": { /* §2.4 */ },
  "splash": { "title": "This is a scenario screen, not a status board",
              "body": "Nothing here is live. Pick a disqualifying rule and a surge posture; the board reports where rated capability falls short and who is behind each break. Licensed and rated is not staffed and open.",
              "dismissible": true, "once": true },
  "pages": [
    {
      "id": "board", "title": "Board", "type": "fixed",
      "header": { "kind": "column", "gap": 6, "children": [
        { "kind": "row", "gap": 12, "children": [
          { "kind": "widget", "widget": { "id": "title", "type": "text",
              "props": { "as": "h2", "content": "Break First — Public Health Preparedness" } } },
          { "kind": "widget", "widget": { "id": "nav", "type": "page-nav", "props": { "variant": "tabs" } } },
          { "kind": "widget", "widget": { "id": "theme", "type": "theme-switch",
              "props": { "initial": "light" } } }
        ]},
        { "kind": "widget", "widget": { "id": "scn", "type": "filter",
            "props": { "layerId": "oa-board", "title": "Scenario",
              "fields": [
                { "name": "RULE",    "label": "Disqualifying rule", "type": "string" },
                { "name": "POSTURE", "label": "Surge posture",      "type": "string" },
                { "name": "OA_NAME", "label": "Operational Area",   "type": "string" }
              ] } } }
      ]},
      "root": { "kind": "column", "gap": 8, "children": [

        { "kind": "widget", "widget": { "id": "notice", "type": "text", "props": { "as": "p",
            "content": "Pre-incident scenario screen — not situational awareness, not a certification. Licensed and rated is not staffed and open. Rating vintage 2021-12-29 · licence register 2026-08-24 · vulnerability 2018–2022 ACS." } } },

        { "kind": "row", "gap": 8, "responsive": { "small": { "kind": "column" } }, "children": [
          { "kind": "widget", "widget": { "id": "kpi-exposed", "type": "kpi",
              "props": { "label": "People behind a disqualified site", "unit": "people", "status": "critical" },
              "dataSource": { "layerId": "oa-board", "where": "EXPOSED_POP > 0", "fields": ["EXPOSED_POP"] } } },
          { "kind": "widget", "widget": { "id": "kpi-sites", "type": "kpi",
              "props": { "label": "ED-capable sites disqualified", "deltaLabel": "of 332 open ED-capable sites" },
              "dataSource": { "layerId": "ed-sites", "where": "QUALIFIES = 0" } } },
          { "kind": "widget", "widget": { "id": "kpi-areas", "type": "kpi",
              "props": { "label": "Operational Areas exposed", "deltaLabel": "of 58" },
              "dataSource": { "layerId": "oa-board", "where": "EXPOSED_POP > 0" } } },
          { "kind": "widget", "widget": { "id": "kpi-beds", "type": "kpi",
              "props": { "label": "Licensed beds removed", "unit": "beds", "status": "warn",
                         "stat": { "field": "BEDS", "op": "sum" } },
              "dataSource": { "layerId": "ed-sites", "where": "QUALIFIES = 0" } } },
          { "kind": "widget", "widget": { "id": "kpi-svi", "type": "kpi",
              "props": { "label": "Exposed in a top-quartile-SVI tract", "unit": "%",
                         "stat": { "field": "EXPOSED_HI_SVI_PCT", "op": "avg" } },
              "dataSource": { "layerId": "oa-board" } } }
        ]},

        { "kind": "row", "gap": 8, "style": { "flex": "1 1 auto", "minHeight": 0 },
          "responsive": { "small": { "kind": "column" } }, "children": [

          { "kind": "column", "gap": 8, "style": { "width": "300px" }, "children": [
            { "kind": "widget", "widget": { "id": "g-exposure", "type": "gauge",
                "props": { "label": "Statewide exposure %", "thresholds": [5, 15], "size": 120,
                           "stat": { "field": "EXPOSED_PCT_STATE", "op": "max" } },
                "dataSource": { "layerId": "oa-board" } } },
            { "kind": "widget", "widget": { "id": "g-rate", "type": "gauge",
                "props": { "label": "Qualifying beds per 10,000 — a chosen comparison, not a standard",
                           "thresholds": [8, 16], "invertColors": true, "size": 120,
                           "stat": { "field": "RATE_PER_10K", "op": "avg" } },
                "dataSource": { "layerId": "oa-board" } } },
            { "kind": "widget", "widget": { "id": "site-rail", "type": "table",
                "props": { "title": "Sites causing this area's break", "oidField": "SITE_UID",
                           "columns": ["FACILITY_NAME", "ER_LEVEL", "BEDS", "SPC1_COUNT", "CATCHMENT_POP", "DISQ_REASON"],
                           "fieldAliases": { "FACILITY_NAME": "Site", "ER_LEVEL": "Licensed emergency service",
                             "BEDS": "Licensed beds", "SPC1_COUNT": "SPC-1 buildings",
                             "CATCHMENT_POP": "People nearest to it", "DISQ_REASON": "Disqualified by" },
                           "viewportHeight": 300, "resizable": true, "minWidth": 260 },
                "dataSource": { "layerId": "ed-sites", "where": "QUALIFIES = 0" } } },
            { "kind": "widget", "widget": { "id": "acts", "type": "data-actions",
                "props": { "hideWhenEmpty": true } } }
          ]},

          { "kind": "section", "mode": "fixed", "style": { "flex": "1 1 auto", "minWidth": 0,
              "border": "1px solid var(--strata-border)", "borderRadius": "var(--strata-radius-lg)",
              "overflow": "hidden" },
            "children": [
              { "kind": "widget", "widget": { "id": "map", "type": "map",
                  "props": { "config": { "$ref": "layers.json" },
                    /* the standard map controls: the fixed cluster top-right, resizable drawers,
                       Esc = popup → panels → app. No tools. */
                    "mapControls": { "scale": true,
                                     "basemap": { "theme": { "light": "vt-gray", "dark": "vt-gray-dark" } } } } } },
              { "kind": "widget", "widget": { "id": "map-note", "type": "text", "props": { "as": "p",
                  "content": "Straight-line nearest-site assignment · no routing engine · no travel time or distance is claimed. 9.2 % of the exposed population lives in a household with no vehicle (measured, tract level)." } } }
            ]},

          { "kind": "column", "gap": 8, "style": { "width": "380px" }, "children": [
            { "kind": "widget", "widget": { "id": "oa-list", "type": "table",
                "props": { "title": "Break-first — Operational Areas", "oidField": "OA_UID",
                           "columns": ["OA_NAME", "EXPOSED_PCT", "EXPOSED_POP", "AREA_POP", "EXPOSED_HI_SVI", "RATE_PER_10K"],
                           "fieldAliases": { "OA_NAME": "Operational Area", "EXPOSED_PCT": "% behind a disqualified site",
                             "EXPOSED_POP": "People exposed", "AREA_POP": "Area population",
                             "EXPOSED_HI_SVI": "…in a top-quartile-SVI tract", "RATE_PER_10K": "Qualifying beds / 10k" },
                           "virtualize": true, "viewportHeight": 340, "minWidth": 300 },
                "dataSource": { "layerId": "oa-board", "where": "EXPOSED_POP > 0" } } },
            { "kind": "card", "children": [
              { "kind": "widget", "widget": { "id": "surv-oa", "type": "kpi",
                  "props": { "label": "Respiratory ED visits — this Operational Area",
                             "value": null, "status": "warn",
                             "delta": null, "deltaLabel": "no estimate published for any California county" } } },
              { "kind": "widget", "widget": { "id": "surv-state", "type": "sparkline",
                  "props": { "data": [], "width": 320, "height": 28 } } },
              { "kind": "widget", "widget": { "id": "surv-note", "type": "text", "props": { "as": "p",
                  "content": "California, week ending 2026-08-15: 0.43 % of ED visits, trend Increasing. CDC NSSP publishes California at STATE level only — 11,774 of 11,977 California rows read “Data Unavailable”. A county figure comes from CalSyS/ESSENCE, which is authorised through your health department and is never generated here." } } }
            ]},
            { "kind": "widget", "widget": { "id": "oa-detail", "type": "feature-info",
                "props": { "title": "Selected Operational Area", "emptyText": "Pick a row or a county on the map." } } }
          ]}
        ]},

        { "kind": "row", "gap": 8, "style": { "height": "260px" },
          "responsive": { "small": { "kind": "column" } }, "children": [
          { "kind": "widget", "widget": { "id": "oa-chart", "type": "chart",
              "props": { "charts": [ { "id": "break-order", "kind": "bar", "title": "Areas by exposure share",
                           "layerId": "oa-board", "field": "OA_NAME", "valueField": "EXPOSED_PCT",
                           "operation": "max", "limit": 22 } ] },
              "dataSource": { "layerId": "oa-board", "where": "EXPOSED_POP > 0" } } },
          { "kind": "views", "nav": "tabs", "views": [
            { "id": "v-areas", "title": "Areas", "content": { "kind": "widget", "widget": {
                "id": "tbl-areas", "type": "table", "props": { "oidField": "OA_UID", "virtualize": true },
                "dataSource": { "layerId": "oa-board" } } } },
            { "id": "v-sites", "title": "Disqualified sites", "content": { "kind": "widget", "widget": {
                "id": "tbl-sites", "type": "table", "props": { "oidField": "SITE_UID" },
                "dataSource": { "layerId": "ed-sites", "where": "QUALIFIES = 0" } } } },
            { "id": "v-tracts", "title": "Tracts behind the break", "content": { "kind": "widget", "widget": {
                "id": "tbl-tracts", "type": "table",
                "props": { "oidField": "TRACT_UID", "virtualize": true,
                  "columns": ["FIPS", "OA_NAME", "POP", "SVI", "SVI_LABEL", "NOVEH", "NEAR_SITE", "EXPOSED"],
                  "fieldAliases": { "SVI": "Social vulnerability (0–1)", "SVI_LABEL": "Vulnerability",
                    "NOVEH": "Households with no vehicle %", "NEAR_SITE": "Nearest qualifying site (straight-line)" } },
                "dataSource": { "layerId": "oa-tracts", "where": "EXPOSED = 1" } } } },
            { "id": "v-assume", "title": "Assumptions & provenance", "content": { "kind": "column", "children": [
                { "kind": "widget", "widget": { "id": "assume", "type": "text", "props": { "as": "p",
                    "content": "…the scenario read-out: the rule in force and the statute behind it, the posture and its published source, the origin policy, every layer with its vintage and publisher, every cap, every suppression, and the sentence that this is a screen and not a determination. This tab is what prints." } } },
                { "kind": "widget", "widget": { "id": "print", "type": "placeholder",
                    "props": { "label": "Print the scenario read-out — `print` widget (Phase 7, shipped) wired in build step G", "minHeight": 44 } } }
            ]}}
          ]}
        ]}
      ]},
      "footer": { "kind": "widget", "widget": { "id": "foot", "type": "text", "props": { "as": "p",
        "content": "A geographic screen on licensed and rated attributes — not a certification, not a network-adequacy finding, not a provider directory, not an appointment-availability or wait-time measure, not situational awareness. Read-only. English only. Sources: HCAI · Cal OES · CDC/ATSDR · CDC NSSP · Caltrans · US Census Bureau — no warranty; screening use only." } } }
    },
    {
      "id": "assumptions", "title": "Assumptions", "type": "scroll",
      "root": { "kind": "section", "animate": "scroll-reveal", "children": [
        { "kind": "widget", "widget": { "id": "a-body", "type": "text", "props": { "as": "p",
            "content": "The long-form method page: what a break point is, what SPC-1 means and which statute assigns it, what the surge posture multiplies and where the multiplier is published, why the origin is a published tract centroid and not a population-weighted anchor, and the full limits list." } } }
      ]}
    }
  ],
  "connections": [ /* §2.6 */ ]
}
```

### 2.4 · `ThemeSpec` — and the measured contrast

**Visual character, in two sentences.** A **light**, flat, high-legibility planning board: white cards on a
faint blue-grey ground, hairline borders, one deep teal accent, tabular numerals sized so the KPI strip reads
from across a conference table. Nothing glows, nothing pulses and nothing rotates — the only motion is a
120 ms state transition, because a board that animates reads as a live feed and this board is not one.

```jsonc
"theme": {
  "mode": "light",
  "colors": {
    "primary":   "#0b6b78",
    "secondary": "#5b4b9e",
    "success":   "#186a3b",
    "info":      "#0f5c9c",
    "warning":   "#8a5300",
    "danger":    "#a32020",
    "light":     "#f4f6f8",
    "dark":      "#16202a"
  },
  "fonts": { "scale": "default",
             "family": "Inter, 'Segoe UI', system-ui, sans-serif",
             "mono": "'IBM Plex Mono', ui-monospace, monospace" },
  "variables": {
    "--strata-app-bg": "#f4f6f8", "--strata-panel-bg": "#ffffff",
    "--strata-fg": "#16202a", "--strata-muted": "#4a5a68", "--strata-border": "#d3dbe3",
    "--strata-radius-lg": "10px", "--strata-motion-base": "120ms",
    "--strata-elevation-1": "0 1px 2px rgba(22,32,42,.08)"
  },
  "overrides": { "kpi":   { "--strata-mono": "'IBM Plex Mono', ui-monospace, monospace" },
                 "gauge": { "--strata-mono": "'IBM Plex Mono', ui-monospace, monospace" } },
  "basemap": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" }
}
```

**Measured contrast — computed, not eyeballed** (WCAG 2.1 relative luminance; `panel` = the card background,
`app` = the page ground). **Every informational state clears 4.5:1 in both modes.**

| Role | Light hex | vs panel `#ffffff` | vs app `#f4f6f8` | Dark hex | vs panel `#16202b` | vs app `#0e1620` |
|---|---|---|---|---|---|---|
| `fg` | `#16202a` | **16.48:1** | **15.21:1** | `#e6edf4` | **13.94:1** | **15.41:1** |
| `muted` | `#4a5a68` | **7.11:1** | **6.56:1** | `#9fb0bf` | **7.40:1** | **8.18:1** |
| `primary` | `#0b6b78` | **6.20:1** | **5.72:1** | `#4fc4d4` | **7.98:1** | **8.82:1** |
| `secondary` | `#5b4b9e` | **7.13:1** | **6.58:1** | `#b3a4ee` | **7.42:1** | **8.20:1** |
| `success` | `#186a3b` | **6.64:1** | **6.13:1** | `#5fd08a` | **8.53:1** | **9.42:1** |
| `warning` | `#8a5300` | **6.33:1** | **5.84:1** | `#f0b357` | **8.85:1** | **9.78:1** |
| `danger` | `#a32020` | **7.54:1** | **6.96:1** | `#ff8f8f` | **7.51:1** | **8.30:1** |
| `info` | `#0f5c9c` | **6.93:1** | **6.39:1** | `#7db9ee` | **7.88:1** | **8.70:1** |

**Data colours are identical in both modes** and are graphical objects, not text — measured against the
**3:1** graphical-object floor on **both** grounds:

| Class | Hex | on `#ffffff` | on `#0e1620` |
|---|---|---|---|
| `clear` — no exposure | `#2e9e63` | **3.39:1** | **5.36:1** |
| `break` — exposed | `#d97706` | **3.19:1** | **5.71:1** |
| `break-severe` — majority exposed | `#c0392b` | **5.44:1** | **3.35:1** |
| qualifying ED site | `#1a8f9e` | **3.84:1** | **4.74:1** |
| disqualified ED site | `#c0392b` | **5.44:1** | **3.35:1** |
| context (heliport · ambulance) | `#8894a0` | **3.09:1** | **5.88:1** |

Two rules fall out of the measurement and both are load-bearing:

1. **No data colour is ever used as text.** No amber or gold clears 4.5:1 on white (`#c9a227` measures
   **2.42:1**), so every status *word* — "exposed", "clear", "no estimate", "suppressed" — is drawn from the
   role palette above, and the data colour appears only as a fill with a full-opacity outline.
2. **"No estimate" is a hatch, not a shade.** A grey light enough to read on dark is too light on white
   (`#9aa1a8` measures **2.61:1** on white), and more importantly a *shade* of the ramp reads as a low value.
   An unmodelled or suppressed geography is drawn as a **diagonal hatch in `#8894a0` over the panel ground,
   labelled in words**, in the map, the legend, the table and the export.

Polygon fills are drawn at **alpha 40/255** with a 1 px full-opacity outline so overlapping Operational Areas
stay readable.

### 2.5 · Capability sweep — every major capability, used or refused with a reason

| Capability | Where this design uses it — or the reason it does not |
|---|---|
| **Layout — `row`/`column`** | The whole board: header column, KPI strip row, the three-column band, the bottom band |
| **`section` + `mode:"fixed"`** | The **boxed centre map**, so the straight-line-assignment note can sit absolutely inside the map's box |
| **`card`** | The surveillance slot, so an empty lane still reads as a deliberate container rather than a hole |
| **`grid`** | **Not used** — a card gallery is a different silhouette and this board's regions are unequal by design |
| **`accordion`** | **Not used** — every region on this board is meant to be read at once; hiding one would hide a denominator |
| **`splitter`** | **Not used as the top-level split.** The three-column band is a `row` with authored widths and `minWidth` grips on the panels, because the map is not subordinate to either column and a draggable divider would invite the reader to collapse the evidence |
| **`panel` (dockable)** | **Not used** — nothing here is a dismissible tool drawer; every region is content |
| **`window` (modal)** | **Not used.** The scenario read-out is a **tab**, not a modal — a modal read-out would drift toward the reserved hearing-packet device, and its open/close needs the not-yet-shipped `buttonClick` emitter |
| **`views` + `nav:"tabs"`** | The bottom **tab-stacked table**: Areas · Disqualified sites · Tracts behind the break · Assumptions & provenance |
| **`views` + `nav:"slides"` + `mapState`** | **Not used** — a guided sequence is a narrative device and this app is operated, not read through |
| **`views.autoPlay`** | **Deliberately not used.** A self-rotating view cycle is a device an adjacent product family owns, and nothing on this board may move unless the analyst moves it |
| **Multi-page** | Two pages: the **Board** (fixed) and **Assumptions** (scroll, the long-form method). `page-nav` in the header |
| **App-shell `header`/`footer`** | Header carries the title, the scenario control, page-nav and the theme switch; footer carries the not-a-certification line, which must be true as long as the data is on screen |
| **`splash`** | One dismissible `once:true` overlay whose entire job is the sentence *"this is a scenario screen, not a status board"* |
| **`map`** | The boxed centre map, with the standard map-controls cluster (zoom in · zoom out · home \| layers · basemap · legend · full screen); one drawer at a time, **resizable** by its edge grip (drag or arrow keys, 260–520 px); `Esc` closes an open popup first, then the drawer, then the app's own steps. Basemap: the faint-shading pair `vt-gray` / `vt-gray-dark`, so the 40/255 choropleth and the area outlines read on a quiet ground |
| **`legend` (interactive)** | On by default and **filters rather than fades** — click an exposure class to hide it, shift-click to isolate, `Esc` clears. Counts show `n of N` |
| **`layer-panel`** | **Not used as a widget** — the map's own layer drawer is the house chrome and a second layer list on a board this dense is noise |
| **`basemap` widget** | **Not used as a widget** — the basemap radio lives in the map's drawer, where the reader already is |
| **`measure` / `draw`** | **Deliberately not used.** This app publishes no distance and no travel time (§0.3); shipping a measuring tool beside a board that refuses to measure would invite exactly the claim the boundary forbids |
| **`status-bar`** | Coordinate/zoom readout via the map's own chrome (`controls.scale`), bottom-right |
| **`bookmarks`** | **Not used** — the Operational Area selector *is* the viewpoint control, and a second one would give two answers to "where am I" |
| **`near-me` / `add-data`** | **Not used** — `near-me` is a ring-and-what-is-inside-it device that another product in this family owns; `add-data` is an authoring affordance and this is a read board |
| **`elevation`** | **Not used** — no elevation question is asked |
| **`table`** | Three of them: the **break-first list** (the signature list), the **site rail**, and the bottom tab stack. Row click adopts (fly + flash + popup), row click again **releases** |
| **`chart`** | The **serial bar chart** of areas by exposure share — a *bar chart of discrete areas*, never a cumulative curve of population against a measure |
| **`carto`** | **Not used** — its category/formula/histogram stack duplicates the chart and the tab-stacked table, and a CARTO-style layer list is a second layer control |
| **`filter`** | The **header scenario control** (rule · posture · Operational Area). Its `filterChange` is what makes the board recompute |
| **`query`** | **Not used** — a free-form where-builder over a precomputed board invites queries the arithmetic does not support |
| **`date-filter` / time slider** | **Deliberately not used.** This app is **pre-incident**: it has no incident, no feed and nothing that ages, so a time control would imply a clock it does not have |
| **`feature-info`** | The selected-Operational-Area detail, tracking both the list's `rowSelect` and the map's `featureSelect` |
| **`data-actions`** | Quick actions on a selection (zoom · flash · view in table · export), auto-tracking the bus |
| **`kpi`** | The five-card full-width strip. Bound with `stat` + `dataSource` so they recompute on the scenario filter **with no `connections`** |
| **`gauge`** | Two: statewide exposure %, and qualifying beds per 10,000 — the second permanently labelled *a chosen comparison, not a standard* |
| **`sparkline`** | The statewide weekly surveillance series — the only open value in that lane |
| **`stacked-bar`** | **Not used** — a stacked composition of the exposed population by vulnerability band would read as the reserved cohort list; the profile stays an *attribute of the break*, on the row |
| **`text` / `image` / `video` / `embed`** | `text` for the notice bar, footer, map note and method page. No `image`/`video`/`embed` — nothing here is illustrated or embedded |
| **`button` / `menu`** | **Not used.** Their `buttonClick` emitter is **not yet shipped** (bus layer present, widget emitter pending), so a button here would be a wire that never fires |
| **`list` / `gallery`** | **Not used** — the break-first ordering is tabular and needs sorting, alignment and export |
| **`share`** | **Not used as a widget** — the deep link is produced by `setUrlParam` on the scenario, which round-trips the reading without a panel |
| **`theme-switch`** | In the header, `initial:"light"` matching `theme.mode`, so the app and the switch agree at load and the basemap follows a real change of mode |
| **`lang-switch` / i18n / bilingual** | **Deliberately not used: English-only product decision.** One language, LTR throughout, no RTL mirroring, no bilingual field aliases and no bilingual popup, legend or export labels |
| **`weighted-overlay`** | **Not used** — a suitability model with adjustable weights is precisely the invented-threshold apparatus §2.1 rejected |
| **`analysis` (Turf registry)** | **Used at build time, not at run time** — `nearest`, `overlay` and `aggregate` produce the three precomputed sources in build step D. The panel is not shipped in the app, because a reader re-running the analysis could produce a number the read-out does not describe |
| **Processing — buffer / hexbin / hotspot** | **Not used.** A buffer would be a travel claim in disguise; hexbin and hotspot would replace a published reporting geography with an invented one |
| **DataSource — `layerId` + `where`** | Every KPI, gauge, table and chart. Two widgets on the same `layerId` link with no `connections` |
| **DataSource — `fromWidget`** | **Not used** — no widget here publishes records another consumes; the scenario is a filter, not a query result |
| **`FileDataSource` / `RestDataSource`** | `FileDataSource` is how the three precomputed sources and the NSSP weekly series load; both are build-time bundled so nothing leaves the perimeter at run time |
| **`StreamDataSource`** | **Deliberately not used.** A polling or push source is the freshness apparatus of an adjacent product family, and this app has nothing that ages |
| **Search plugin (Nominatim)** | **Not used** — a geocoder is an external round-trip, and the reading unit is a published Operational Area, not an address |
| **Routing plugin (OSRM / Valhalla)** | **Deliberately not used, and this is a design decision with a cost** — see §2.9. No engine is named, so this app publishes no travel time and no distance |
| **Export / atlas / report** | CSV and GeoJSON from every table; the `print` widget renders the **Assumptions & provenance** tab as the scenario read-out. **Not an atlas, and not a narrative evidence document** |
| **Arcade** | Used only for label and popup expressions on the map (composing "74,990 of 81,705 · 91.78 %"). No Arcade computes a headline figure — those are precomputed and testable |
| **Structured theme — roles / type scale / motion / states** | §2.4, with the contrast measured in both modes |
| **Animation** | `scroll-reveal` on the Assumptions page only. **No motion on the board** — see the visual character note |
| **Responsive collapse** | Every side-by-side `row` carries `responsive.small` |
| **Editing / `updateRecord` / reporter** | **Refused by the category.** No write path, no per-feature edit, no queue, no triage surface |

### 2.6 · `connections` — 17 wires, every one on a shipped emitter

| # | from | trigger | to | action | options | User-visible behaviour |
|---|---|---|---|---|---|---|
| 1 | `scn` | `filterChange` | `map` | `filter` | — | Changing the rule, posture or Operational Area re-shades every county and re-symbolises every site |
| 2 | `scn` | `filterChange` | `oa-list` | `filter` | — | The break-first list re-orders under the new scenario |
| 3 | `scn` | `filterChange` | `oa-chart` | `filter` | — | The serial bar chart re-orders with it |
| 4 | `scn` | `filterChange` | `site-rail` | `filter` | — | The site column shows only the sites this rule disqualifies |
| 5 | `scn` | `filterChange` | `tbl-tracts` | `filter` | — | The tract tab shows only the tracts behind a break under this rule |
| 6 | `scn` | `filterChange` | — | `setUrlParam` | `{ "param": "scenario" }` | The scenario is in the URL, so a planning meeting can be re-opened on the same reading |
| 7 | `oa-list` | `rowSelect` | `map` | `zoomTo` | `{ "layerId": "oa-board" }` | **Signature loop.** Click an area → the map flies to it; click again → release, and the map returns |
| 8 | `oa-list` | `rowSelect` | `map` | `flash` | `{ "layerId": "ed-sites" }` | **Signature loop.** The sites that caused that area's break flash on the map |
| 9 | `oa-list` | `rowSelect` | `site-rail` | `filter` | — | **Signature loop.** The site column names them, with the rule that disqualified each one |
| 10 | `oa-list` | `rowSelect` | `oa-detail` | `viewInTable` | — | The detail panel opens that area's record: both denominators, the vulnerability profile, the vintages |
| 11 | `map` | `featureSelect` | `oa-detail` | `viewInTable` | — | Clicking a county on the map opens the same record — the loop is bidirectional |
| 12 | `map` | `featureSelect` | `oa-list` | `filter` | — | …and scopes the break-first list to it, so map and list never disagree |
| 13 | `map` | `extentChange` | `kpi-areas` | `showStatistics` | — | The "Operational Areas exposed" card reports **`n` in view of `N` in the scenario** — a denominator, never a bare count |
| 14 | `oa-chart` | `categorySelect` | `map` | `filter` | — | Click a bar → the map isolates that Operational Area |
| 15 | `oa-chart` | `categorySelect` | `oa-list` | `filter` | — | …and the list scopes with it; filters stack as removable chips |
| 16 | `site-rail` | `rowSelect` | `map` | `zoomTo` | `{ "layerId": "ed-sites" }` | Click a disqualified site → the map flies to it and opens its popup (rule, rating, beds, catchment) |
| 17 | `site-rail` | `rowSelect` | `map` | `flash` | `{ "layerId": "ed-sites" }` | …and flashes it, so the reader sees which pin it is before the popup lands |

**Emitters used are all shipped:** `filter` → `filterChange`, `table` → `rowSelect` (adopt / release), `chart`
→ `categorySelect`, `map` → `featureSelect` / `extentChange`, `legend` → `categorySelect` (via the map's own
control). **`button` / `menu` → `buttonClick` is not yet shipped and is therefore not wired anywhere.**

**Whatever adopts also releases.** A second click on a break-first row clears the selection: the map drops
the highlight, closes the popup, stops flying, the site column returns to the full disqualified set and the
detail panel returns to its empty text. `Esc` unwinds one thing at a time — an open popup first, then an open
drawer (the standard map-controls order), then the map selection, then the chart filter, then the scenario.

### 2.7 · Data bindings — widget → layer → fields → where verified

| Widget | Layer | Fields | Verified in |
|---|---|---|---|
| `map` (choropleth) | `oa-board` | `OA_NAME` `RULE` `POSTURE` `EXPOSED_PCT` `EXPOSED_POP` `AREA_POP` `RATE_PER_10K` `EXPOSED_HI_SVI` | §4 probes 1, 4, 8 — derived in build step D from verified fields only |
| `map` (sites) | `ed-sites` | `FACILITY_NAME` `ER_LEVEL` `BEDS` `QUALIFIES` `SPC1_COUNT` `DISQ_REASON` `CATCHMENT_POP` | §4 probes 1, 2, 3 |
| `map` (context) | `heliports` | `FACILITY` `CITY` `COUNTY` `AGL_FT` `FAACODE` | §4 probe 5 |
| `map` (context) | `ambulance` | `NAME` `ADDRESS` `CITY` | §4 probe 6 |
| `map` (frame) | `oa-frame` | `NAME20` `NAMELSAD20` `GEOID20` | §4 probe 9 |
| `kpi-exposed` · `kpi-areas` · `kpi-svi` · `g-exposure` · `g-rate` · `oa-list` · `oa-chart` · `tbl-areas` | `oa-board` | as above | §4 probes 1, 4, 8 |
| `kpi-sites` · `kpi-beds` · `site-rail` · `tbl-sites` | `ed-sites` | `BEDS` `QUALIFIES` | §4 probes 1, 2, 3 |
| `tbl-tracts` | `oa-tracts` | `FIPS` `OA_NAME` `POP` `SVI` `SVI_LABEL` `NOVEH` `NEAR_SITE` `EXPOSED` `RULE` | §4 probe 4 |
| `surv-state` · `surv-note` | `nssp-weekly` | `week_end` `geography` `county` `percent_visits_covid` `ed_trends_covid` `trend_source` | §4 probe 7 |
| `surv-oa` | — | **intentionally unbound** — renders "no estimate published for any California county" | §4 probe 7 |

**No field name in this recipe entered the design before a response showed it.** `EXPOSED_POP`,
`EXPOSED_PCT`, `RATE_PER_10K`, `QUALIFIES`, `DISQ_REASON`, `CATCHMENT_POP`, `SVI_LABEL` and `NEAR_SITE` are
**computed columns this build writes**, each named in build step D and each derived only from fields §4
returned.

### 2.8 · One §10.3 New-widget block — with its day-1 fallback

Everything on this board is a registry widget except one affordance, and the design ships either way.

> **New widget — `segmented`**
> **Registry key:** `segmented`
> **Purpose:** a discrete, mutually-exclusive option-set selector — the scenario control this board wants in
> its header. Three or four labelled options in a row, one always in force, arrow-key steppable.
> **Props:** `label` (string) · `options` `{value,label,hint?}[]` · `value?` (controlled) · `field` (the
> column the selection writes) · `layerId?` (the target layer for the derived `definitionExpression`).
> **Emitted triggers:** `categorySelect` `{layerId, field, value}` — nothing new.
> **Honored actions:** `filter` (to set its own value from elsewhere) · `showHide`.
> **`dataSource` shape:** `{ layerId, fields:[field] }` — it reads the field's distinct values to build its
> options when `options` is omitted.
> **Visual contract:** `--strata-*` tokens only; the in-force option carries the `primary` role.
> **Day-1 fallback (what this recipe actually builds):** the **`filter`** widget, configured with the three
> string fields `RULE`, `POSTURE`, `OA_NAME`. It is shipped, it emits `filterChange`, and `<StrataApp>`
> already turns `filterChange` into `store.setDefinition` on every bound source — so wires 1–6 are live on
> day one. The cost is only ergonomic: a query builder asks the reader to *compose* a scenario where a
> segmented control would let them *pick* one. §7 harvests this.

**§10.2 was not otherwise invoked.** Every other behaviour on this board is an existing widget wired
differently.

### 2.9 · What this design refuses, and what each refusal costs

Stated here rather than discovered later, because each is a real loss and a reader is entitled to the price.

1. **No routing engine, therefore no travel time and no distance.** The proximity assignment is
   **straight-line nearest site**, said on the map, in every table header and in every export. **The cost is
   real and it is concentrated in exactly the counties this board ranks first**: in mountain and desert
   California a straight-line nearest site can be the wrong one, because the road does not go that way. The
   honest mitigation is the one this app takes — publish the *assignment* and never a *time*, and say which
   it is. A deployment that wants travel time must stand up a **self-hosted OSRM or Valhalla inside its own
   perimeter and name it in its own recipe**; a public router receiving a health organisation's geography is
   a security finding, not a rate-limit inconvenience.
2. **The origin is the published tract centroid, and it is labelled.** No population-weighted anchor is
   used — that origin policy is a device another product in this family owns. The centroid is read from the
   service with `returnCentroid=true` (**PHP-17**) and every screen that reports an assignment says
   *"origin: published tract centroid."*
3. **The measured before/after reallocation is deliberately not rendered.** §4 measures it — under the
   seismic rule the population-weighted straight-line distance from an exposed tract to its nearest ED site
   moves from **4.1 km to 8.6 km**, and 1,085 tracts reassign. **That number is not on any screen**, because a
   *before / after / who-moves* read is a reserved device (§0.3). It is recorded here as a finding and stops
   there.
4. **No live status, in any form.** Not synthetic, not empty-but-planned. Anyone who needs *staffed and open*
   needs the live platform their organisation already licenses.
5. **`licensed and rated` is not `staffed and open`,** and the notice bar says so on every screen. A site
   licensed Comprehensive and rated operable can still be unable to take a patient tonight, for staffing
   reasons no open statewide layer carries.
6. **The bed-rate gauge is a comparison, not a standard.** It is labelled that way permanently, it is capped
   for display, and **no area is ever ordered by it** (**PHP-25**: Modoc reads 141.02 beds/10,000 off 1,692
   people). The ordering is exposure, which needs no invented line.

---

## 3. Data sources

Everything is **EPSG:4326** on the wire (request `outSR=4326` where the service serves something else) and
every host below is **keyless**. Traps are `PHP-n` and are reproduced literally in §4.

### 3.1 · Bound layers

| Layer id | Role | Authority | URL | Fields used | Vintage | The trap |
|---|---|---|---|---|---|---|
| **`ed-sites`** | **The capability spine.** The licensed emergency-service universe and its licensed beds | California Department of Health Care Access and Information (**HCAI**) | `https://services5.arcgis.com/fMBfBrOnc6OOzh7V/arcgis/rest/services/Current_Healthcare_Facility_Listing/FeatureServer/0` | `OSHPD_ID` `PERM_ID` `FACILITY_NAME` `LICENSE_CATEGORY_DESC` `ER_SERVICE_LEVEL_DESC` `TOTAL_NUMBER_BEDS` `FACILITY_STATUS_DESC` `COUNTY_NAME` `LATITUDE` `LONGITUDE` | Current listing, `lastEditDate` **2026-08-24** | **PHP-3** `ER_SERVICE_LEVEL_DESC` is populated **only on the 458 General Acute Care Hospitals**; the other 10,503 rows read **`Not Applicable`**, which is *not* `None`. **PHP-4** `TOTAL_NUMBER_BEDS` is null on 9,052 rows and on 2 of the 458; `= 0` never occurs, so a null is not a zero. **PHP-2** the ids channel and the feature channel page differently. **PHP-1** `objectIdFieldName` is `null`; the real OID is `ObjectId`. **PHP-21** `COUNTY_NAME` is the **bare** form (`Trinity`) |
| **`spc-ratings`** *(joined into `ed-sites`, not drawn)* | **The statutory rating** — which hospitals hold a building the state rates as at risk of collapse | HCAI (Facilities Development Division, under the Alquist Act as amended by SB 1953) | `https://services5.arcgis.com/fMBfBrOnc6OOzh7V/arcgis/rest/services/SPC_Buildings/FeatureServer/0` | `Facility_Name` `Perm_ID` `SPC_Rating_Display` `SPC1_Count` `County_Code` | `lastEditDate` **2021-12-29** | **PHP-6** it is a **2021 snapshot** of a dataset whose CSV was refreshed 2026-08-12 — and the CSV host **403s** every machine fetch. **PHP-7** 3 of its 43 facilities are no longer on the current licence register. **PHP-8** `SPC_Rating_Display` has exactly **one** value (`SPC-1`) — it is the at-risk subset, not the 1–5 scale. **PHP-5** the join key `Perm_ID` is a **String** here and an **Integer** on the spine, and is null on 9,399 spine rows |
| **`oa-tracts`** | **The population denominator and the vulnerability profile** | California Governor's Office of Emergency Services (**Cal OES**), republishing CDC/ATSDR SVI 2022 | `https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/CA_SVI_2022_tract/FeatureServer/0` | `FIPS` `COUNTY` `E_TOTPOP` `RPL_THEMES` `EP_NOVEH` `EP_UNINSUR` `E_AGE65` + `returnCentroid` | Index vintage **SVI 2022** on **2018–2022 ACS**; `lastEditDate` **2024-11-04** | **PHP-16** suppression is a **populated `-999`**, never null — `IS NULL` returns 0 on every field. 68 California tracts are suppressed on the overall index and they hold **99,070 people**. **PHP-17** `returnCentroid=true` works although the layer does not advertise `supportsReturnGeometryCentroid`, and returns the layer's own SR unless `outSR` is set. **PHP-23** the layer advertises `Create,Delete,Update,Editing` **unauthenticated** — bind read-only |
| **`oa-frame`** | **The Operational Area frame** — 58 counties, and the name-join reconciliation key | HCAI, republishing US Census TIGER 2020 | `https://services5.arcgis.com/fMBfBrOnc6OOzh7V/arcgis/rest/services/CA_Counties/FeatureServer/15` | `NAME20` `NAMELSAD20` `GEOID20` `INTPTLAT20` `INTPTLON20` | TIGER **2020**; `lastEditDate` **2023-04-17** | **PHP-22 there is no layer 0** — it is layer **15**, and the layer name (`tl_2020_06_county20`) differs from the service name. **PHP-21** it carries **both** join forms — `NAME20` = `Yuba` matches the licence spine, `NAMELSAD20` = `Yuba County` matches the tract layer. It is the only layer in this set that does |
| **`heliports`** | **Air-transport context** — permitted hospital heliports | California Department of Transportation (**Caltrans**), Division of Aeronautics | `https://caltrans-gis.dot.ca.gov/arcgis/rest/services/CHaviation/Hospital_Heliports/FeatureServer/0` | `FACILITY` `MAPLABEL` `CITY` `COUNTY` `AGL_FT` `FAACODE` `URL` | No `editingInfo` published — **no machine-readable vintage** | **PHP-9** served in **wkid 2875** (California State Plane Zone 5, **US survey feet**) — the layer `extent` is in feet and is useless as a viewpoint. **PHP-10** `FAACODE`/`FAANUM` are a **single space** on 44 of 170 and `COUNTY` on 1, so `IS NOT NULL` reports 170 populated on all three. **PHP-11** `AGL_FT = 0` on 71 of 170. **PHP-12** 164 of 170 `URL`s are plain `http://`. **PHP-13** the permitted coordinate differs from the plotted one on 131 of 170. **PHP-14** **there is no key to the licence register** — 1 exact name match of 170 |
| **`ambulance`** | **Ambulance-base context, labelled as such** | Cal OES, from USGS structures | `https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/AmbulanceServices/FeatureServer/1` | `NAME` `ADDRESS` `CITY` `ZIPCODE` | Source `LOADDATE` **2016-08-12**; republished 2025-08-28. **2026-10-13: `499 Token Required` on root, `/0` and `/1`; absent from the 959-service listing, so withdrawn rather than renamed — snapshot of 2026-08-24 kept, no token added** | **PHP-22 no layer 0** — it is `/1`. And the substantive one: the layer carries **base-of-operations addresses only — no units, no staffing, no response zones**, so **no response time may ever be computed from it.** The app says this on screen rather than implying a capability it cannot measure |
| **`nssp-weekly`** | **The surveillance lane — the only open value in it** | US Centers for Disease Control and Prevention, **National Syndromic Surveillance Program** | `https://data.cdc.gov/resource/rdmq-nq56.json` | `week_end` `geography` `county` `percent_visits_covid` `percent_visits_influenza` `percent_visits_rsv` `ed_trends_covid` `trend_source` `fips` | Rows updated **2026-08-19**; latest week ending **2026-08-15** | **PHP-18 California publishes no county-level value at all.** 11,774 of 11,977 California rows read `Data Unavailable`; the 203 rows that carry a value are all `county = 'All'`, `trend_source = 'State'`. Texas publishes **49,735** county-level values on the same feed. **The lane is real, national, and empty here** |

### 3.2 · Lanes that render EMPTY, with their citation

**Nothing below is generated.** A generated surveillance indicator is indistinguishable from a fabricated
public-health claim, and a generated bed count is indistinguishable from the live status board this app
was re-scoped away from.

| Lane | What was probed | Ruling |
|---|---|---|
| **County syndromic / notifiable-condition detail** | CDC NSSP **ESSENCE** API — **HTTP 401, zero-byte body**. `www.cdph.ca.gov` — **TLS certificate verification failure** to a machine fetch, on both hosts. `data.chhs.ca.gov` and `data.ca.gov` CKAN search — **HTTP 403 site-wide** (**PHP-19**) | **EMPTY with its citation, and named.** California's syndromic surveillance is **CalSyS**, running on CDC's **BioSense** platform and read through **ESSENCE**; access is authorised through health departments. The app ships a named, empty, citation-bearing county slot **the buyer already holds the credential to fill**, behind its own perimeter. Never generated |
| **Alternate-care-site / surge-facility inventory** | Cal OES `COVID19_Medical_Surge_Facilities_ESF8` — 955 rows, of which **919 carry no attributes at all** and **stack on one identical coordinate** (`-122.429655, 37.728171`); `OperationalBeds > 0` on **1** row; `lastEditDate` **2021-06-29** (**PHP-15**) | ⛔ **The source disqualifies itself.** Rendering 919 attribute-less points on one coordinate, or a 2021 `TotalBeds` figure as current surge capacity, would repeat the fossil-presented-as-current-state failure exactly. **The lane renders EMPTY with its citation**, and the finding is part of the product |
| **The refreshed seismic ratings** | `data.chhs.ca.gov` CKAN page, `package_show` API and the CSV download — **403 on all three**, from three different user agents. The package metadata was read from the state's mirror at `lab.data.ca.gov`, which gives publisher (HCAI), licence (**CC-BY**), resource date (**2026-08-12**) and row grain — but **no column names and no rows** (**PHP-6**) | **The app binds the 2021 ArcGIS republication and prints its vintage.** The refreshed CSV is the **customer refresh path**: downloaded in a browser behind the perimeter and dropped in. **No column name from that CSV appears anywhere in this recipe**, because no response has shown one |
| **Live bed / staffing status** | — | **OUT OF SCOPE, and not a gap.** The incident clock belongs to a different product family; this app does not render a status lane in any form |
| **Per-building SPC 2–5 ratings** | `SPC_Buildings` publishes exactly one value, `SPC-1` (**PHP-8**) | **Not claimed.** The app screens on *"holds at least one building the state rates SPC-1"* — the disqualifying category — and never draws a five-class ratings legend it does not have |

### 3.3 · Licence and attribution — authored, because the wire does not carry it

**PHP-24: six of the seven bound services publish an empty `copyrightText`.** Only Caltrans states anything
(`California Department of Transportation`). Attribution is therefore authored from the publishing agency
and printed in the footer and in every export:

> California Department of Health Care Access and Information (HCAI) · California Governor's Office of
> Emergency Services (Cal OES) · California Department of Transportation (Caltrans) · US Centers for Disease
> Control and Prevention / Agency for Toxic Substances and Disease Registry (CDC/ATSDR Social Vulnerability
> Index 2022) · US Centers for Disease Control and Prevention (National Syndromic Surveillance Program) ·
> US Census Bureau · OpenStreetMap contributors · ESA WorldCover 2021 · VersaTiles (basemap) — **no warranty; screening use only.**

The seismic ratings dataset is published **CC-BY** by HCAI; the SVI carries CDC/ATSDR's own attribution
string on its CDC-hosted original.

### 3.4 · Sovereignty — what runs behind the perimeter

Every bound host answers with permissive CORS (**§4 probe 10**) and every one of them is **cacheable at
build time**. The deployed posture is: **page and cache all seven sources at build, serve them from inside
the perimeter, and make no external call at run time.** Two consequences follow — the app has no
freshness apparatus because it has nothing live to be fresh about, and the refresh cadence is a documented
build step rather than a badge on a screen.

---

## 4. Verify each URL first (terminal) — literal output, complete in this file

*Run 2026-08-24. Every response below is pasted as it came back. Traps are numbered **PHP-1 … PHP-27** and
are cited by number from §3, §5 and §6.*

### PROBE 1 · HCAI `Current_Healthcare_Facility_Listing` — the capability spine

```
### PROBE  https://services5.arcgis.com/fMBfBrOnc6OOzh7V/arcgis/rest/services/Current_Healthcare_Facility_Listing/FeatureServer/0
-- 1. IDENTITY ------------------------------------------------------------------
  objectIdFieldName = None      esriFieldTypeOID = ['ObjectId']      column named OBJECTID? YES ['ObjectId']
  geometryType = esriGeometryPoint   maxRecordCount = 1000   sr = 102100  (request outSR=4326)
  fields: OSHPD_ID(Integer) PERM_ID(Integer) FACILITY_NAME(String) LICENSE_NUM(String)
          FACILITY_LEVEL_DESC(String) DBA_ADDRESS1 DBA_CITY DBA_ZIP_CODE COUNTY_CODE(Integer)
          COUNTY_NAME(String) ER_SERVICE_LEVEL_DESC(String) TOTAL_NUMBER_BEDS(Integer)
          FACILITY_STATUS_DESC(String) FACILITY_STATUS_DATE(String) LICENSE_TYPE_DESC(String)
          LICENSE_CATEGORY_DESC(String) LATITUDE(Double) LONGITUDE(Double) ObjectId(OID)
  editingInfo.lastEditDate = 1787558429686  ->  2026-08-24
  copyrightText = ''                                            <-- PHP-24

-- 2. COUNT ---------------------------------------------------------------------
  where 1=1                                                  -> {"count":10961}
  where FACILITY_STATUS_DESC='Open'                          -> {"count":10946}
  where LICENSE_CATEGORY_DESC='General Acute Care Hospital'   -> {"count":458}
  where LICENSE_CATEGORY_DESC='General Acute Care Hospital'
        AND FACILITY_STATUS_DESC='Open'                       -> {"count":454}
  groupBy FACILITY_STATUS_DESC ->
     [{"n":10946,"FACILITY_STATUS_DESC":"Open"},
      {"n":14,"FACILITY_STATUS_DESC":"Suspense"},
      {"n":1,"FACILITY_STATUS_DESC":"Closed"}]

-- 3. THE ASSIGNED PROBE: ER_SERVICE_LEVEL_DESC DISTRIBUTION over all 10,961 ------
  groupBy ER_SERVICE_LEVEL_DESC, count ->
     [{"n":295,  "ER_SERVICE_LEVEL_DESC":"Emergency - Basic"},
      {"n":123,  "ER_SERVICE_LEVEL_DESC":"None"},
      {"n":9,    "ER_SERVICE_LEVEL_DESC":"Emergency - Comprehensive"},
      {"n":31,   "ER_SERVICE_LEVEL_DESC":"Emergency - Standby"},
      {"n":10503,"ER_SERVICE_LEVEL_DESC":"Not Applicable"}]
  same, restricted to FACILITY_STATUS_DESC='Open' ->
     [{"n":293,"Emergency - Basic"},{"n":122,"None"},{"n":9,"Emergency - Comprehensive"},
      {"n":30,"Emergency - Standby"},{"n":10492,"Not Applicable"}]

  where ER_SERVICE_LEVEL_DESC<>'Not Applicable'                       -> {"count":458}
  where ER_SERVICE_LEVEL_DESC<>'Not Applicable'
        AND LICENSE_CATEGORY_DESC='General Acute Care Hospital'        -> {"count":458}
  where LICENSE_CATEGORY_DESC='General Acute Care Hospital'
        AND ER_SERVICE_LEVEL_DESC='Not Applicable'                     -> {"count":0}
  where ER_SERVICE_LEVEL_DESC IS NULL                                  -> {"count":0}
  groupBy LICENSE_CATEGORY_DESC over the 458 ->
     [{"n":458,"LICENSE_CATEGORY_DESC":"General Acute Care Hospital"}]   <-- exactly one category
```

> **PHP-3 — `Not Applicable` is not `None`, and the capability universe is 458 rows, not 10,961.**
> `295 + 123 + 9 + 31 = 458` — precisely the General Acute Care Hospital count. `ER_SERVICE_LEVEL_DESC` is
> a **hospital licence attribute**, and every non-hospital row carries the literal string `Not Applicable`.
> The two strings mean opposite things: **`None` is 123 licensed hospitals with no emergency service** —
> a real capability finding; **`Not Applicable` is a dialysis clinic.** An app that treats them as one
> value reports 10,626 California facilities with "no emergency capability" and is wrong by two orders of
> magnitude. **The ED-capable universe this app screens is 332 open sites**
> (293 Basic + 9 Comprehensive + 30 Standby).

```
-- 4. LICENSED BEDS ---------------------------------------------------------------
  where TOTAL_NUMBER_BEDS IS NULL                                      -> {"count":9052}
  where TOTAL_NUMBER_BEDS = 0                                          -> {"count":0}
  where ER_SERVICE_LEVEL_DESC<>'Not Applicable' AND TOTAL_NUMBER_BEDS IS NULL -> {"count":2}
  where ER_SERVICE_LEVEL_DESC<>'Not Applicable' AND TOTAL_NUMBER_BEDS > 0     -> {"count":456}
  outStatistics over the 458 ->
     [{"sum_beds":84754,"min_beds":10,"max_beds":919,"n":456}]
  sum by ER level, Open only ->
     [{"sum_beds":66697,"n":293,"ER_SERVICE_LEVEL_DESC":"Emergency - Basic"},
      {"sum_beds":4640, "n":9,  "ER_SERVICE_LEVEL_DESC":"Emergency - Comprehensive"},
      {"sum_beds":1489, "n":30, "ER_SERVICE_LEVEL_DESC":"Emergency - Standby"},
      {"sum_beds":11621,"n":122,"ER_SERVICE_LEVEL_DESC":"None"}]
   => ED-capable open licensed beds = 66,697 + 4,640 + 1,489 = 72,826 across 332 sites

-- 5. THE JOIN KEY ------------------------------------------------------------------
  where PERM_ID IS NULL                                                -> {"count":9399}
  where PERM_ID IS NOT NULL                                            -> {"count":1562}
  where PERM_ID IS NULL AND LICENSE_CATEGORY_DESC='General Acute Care Hospital' -> {"count":8}
  where OSHPD_ID IS NULL                                               -> {"count":0}
  over the 458 GACH: distinct OSHPD_ID = 458   distinct PERM_ID = 451   PERM_ID null = 8

-- 6. GEOMETRY ------------------------------------------------------------------------
  where LATITUDE IS NULL                                               -> {"count":0}
  where LICENSE_CATEGORY_DESC='General Acute Care Hospital' AND LATITUDE=0 -> {"count":0}

-- 7. PAGING --------------------------------------------------------------------------
  asked  1000 -> ids  1000 (exceededTransferLimit=True)   features  1000 (exceeded=True)
  asked  2000 -> ids  2000 (exceededTransferLimit=True)   features  1000 (exceeded=True)
  asked  5000 -> ids  5000 (exceededTransferLimit=True)   features  1000 (exceeded=True)

-- 8. A REAL ROW ----------------------------------------------------------------------
  {"OSHPD_ID":106430883,"PERM_ID":10935,"FACILITY_NAME":"SANTA CLARA VALLEY MEDICAL CENTER",
   "LICENSE_NUM":"070000085","FACILITY_LEVEL_DESC":"General Acute Care Hospital",
   "DBA_ADDRESS1":"751 SOUTH BASCOM AVENUE","DBA_CITY":"SAN JOSE","DBA_ZIP_CODE":"95128",
   "COUNTY_CODE":43,"COUNTY_NAME":"Santa Clara","ER_SERVICE_LEVEL_DESC":"Emergency - Comprehensive",
   "TOTAL_NUMBER_BEDS":628,"FACILITY_STATUS_DESC":"Open","FACILITY_STATUS_DATE":"1953-01-01",
   "LICENSE_TYPE_DESC":"Hospital","LICENSE_CATEGORY_DESC":"General Acute Care Hospital",
   "LATITUDE":37.3156102,"LONGITUDE":-121.932964,"ObjectId":75}
```

> **PHP-1 — never assume the OID.** `objectIdFieldName` is `null` on **every layer this app binds**; the
> real OID must be read from `esriFieldTypeOID`, per layer. Across the seven bound layers **three different
> OID names** appear — `ObjectId`, `FID`, `OBJECTID` — and on this layer a column literally named
> `ObjectId` *is* the OID while on other layers in the same organisation a column named `OBJECTID` sits
> beside a `FID` OID and is **not** it. Selecting on the assumed field highlights the wrong feature,
> silently.
>
> **PHP-2 — the ids channel and the feature channel page differently.** Asking for 5,000 returns 5,000
> **ids** and 1,000 **features**, and `exceededTransferLimit` is `True` on **both**, so it cannot tell them
> apart. Page with `resultOffset` until a **short page** comes back, and assert the total against
> `returnCountOnly`.
>
> **PHP-4 — a null bed count is not a zero.** `TOTAL_NUMBER_BEDS = 0` returns **{"count":0}** — the value
> zero never occurs — while `IS NULL` returns 9,052. Two of the 458 hospitals carry a null. Summing with a
> null-as-zero coalesce is silently correct for the total and silently wrong for any per-site rate, so
> those two sites render **"beds not published"**, never `0`.
>
> **PHP-5 — the seismic join key is sparse and mistyped.** `PERM_ID` is present on only **1,562 of 10,961**
> rows (it identifies facilities under HCAI's seismic and construction jurisdiction) and is **null on 8 of
> the 458 hospitals**. It is `Integer` here and `String` on the ratings layer — cast on both sides or the
> join returns nothing while looking like a data gap.

### PROBE 2 · HCAI `SPC_Buildings` — the statutory rating, and the fossil under it

```
### PROBE  https://services5.arcgis.com/fMBfBrOnc6OOzh7V/arcgis/rest/services/SPC_Buildings/FeatureServer/0
  service root: layers = [(0,'SPC_Buildings')]   tables = []   copyrightText = ''
  objectIdFieldName = None   esriFieldTypeOID = ['ObjectId']   maxRecordCount = 2000  sr = 102100
  fields: Facility_Name(String) County_Code(String) Perm_ID(String) Perm_ID_Display(String)
          SPC_Rating_Display(String) SPC1_Count(Integer) Latitude(Double) Longitude(Double) ObjectId(OID)
  editingInfo = {'lastEditDate': 1640806616010, ...}   ->  2021-12-29T19:36:56Z

  where 1=1 -> {"count":43}
  distinct SPC_Rating_Display -> ['SPC-1']                       <-- ONE value only
  SPC1_Count: sum = 100   min = 1   max = 9

  a real row:
  {"Facility_Name":"Alameda Hospital","County_Code":"01 - Alameda","Perm_ID":"11210",
   "Perm_ID_Display":"Perm-ID-11210","SPC_Rating_Display":"SPC-1","SPC1_Count":2,
   "Latitude":37.7626572,"Longitude":-122.2538986,"ObjectId":1}

### PROBE  the two sibling snapshots on the same organisation
  SPC1_Buildings_2001/FeatureServer/0 -> {"count":321}   OID ['FID']   lastEditDate -> 2017-03-23
  SPC1_Buildings_2017/FeatureServer/0 -> {"count": 91}   OID ['FID']   lastEditDate -> 2017-03-23
   => 321 (2001) -> 91 (2017) -> 43 (2021): the published remediation ladder
```

> **PHP-8 — this is the at-risk subset, not the 1–5 scale.** `SPC_Rating_Display` returns exactly one
> distinct value. The layer answers *"which hospitals hold at least one building the state rates SPC-1"* —
> a building the statute describes as **at risk of collapse in a strong earthquake**. It does **not**
> publish SPC-2…SPC-5, and this app never draws a five-class ratings legend from it.

```
### PROBE  the refreshed source behind it — three attempts, three refusals
  GET https://data.chhs.ca.gov/api/3/action/package_show?id=seismic-ratings-and-...  -> HTTP 403 (HTML)
  GET https://data.chhs.ca.gov/dataset/seismic-ratings-and-collapse-probabilities-... -> HTTP 403 (HTML)
  GET https://data.ca.gov/api/3/action/package_show?id=seismic-ratings-...           -> HTTP 403 (HTML)
  GET .../download/ca-hcai-seismic-ratings-and-collapse-probabilities-08072026.csv
      user-agent curl/8.18.0                       -> HTTP 403  8143 bytes  text/html
      user-agent Mozilla/5.0 ... Chrome/128         -> HTTP 403  8143 bytes  text/html
      user-agent python-requests/2.32              -> HTTP 403  8143 bytes  text/html

### PROBE  the state mirror, which DOES serve the package metadata
  GET https://lab.data.ca.gov/dataset/seismic-ratings-and-collapse-probabilities-of-california-hospitals
   -> HTTP 200, 36112 bytes
   notes: "This dataset lists the Structural Performance Category or 'SPC rating' and Nonstructural
           Performance Category or 'NPC rating' of all General Acute Care Hospitals in California,
           including a building's probability of collapse in a significant earthquake as assessed by
           Multi-Hazard Loss Estimation Technology (HAZUS)."
   license_id     : cc-by        license_title : Creative Commons Attribution
   organization   : Department of Health Care Access and Information
   resources:
     "Seismic Ratings and Collapse Probabilities of California Hospitals (CSV)"  CSV
        metadata_modified 2026-08-12T07:15:17
     "Data Dictionary - Seismic Ratings and Collapse Probabilities ..."          CSV
        metadata_modified 2026-08-24T07:15:14
     "All resource data"                                                        ZIP
   Timeframe: Last updated August 24, 2026 · Created August 11, 2023
```

> **PHP-6 — the readable copy is four and a half years older than the authoritative one, and the
> authoritative one cannot be read by a machine.** The ArcGIS layer this app binds was last edited
> **2021-12-29**; the CSV it mirrors was refreshed **2026-08-12**, is licensed **CC-BY**, and returns
> **403 to every machine fetch** — page, CKAN API and download, from three user agents. **No column name
> from that CSV appears anywhere in this recipe**, because no response has shown one. The app therefore
> **binds the 2021 layer and prints its vintage in the notice bar**, and the refreshed CSV is documented as
> the customer refresh path: downloaded in a browser behind the perimeter and dropped in. The 403 is not an
> outage — it is the same standing block the whole `data.chhs.ca.gov` / `data.ca.gov` estate applies, and
> designing a discovery path through it would fail in production.

### PROBE 3 · The join — rating to licence register

```
### PROBE  43 Perm_IDs from SPC_Buildings against Current_Healthcare_Facility_Listing.PERM_ID
  ['11210','11288','11242','10184','10180','10190','10200','11399','11480','11792','12024','11722',
   '11733','11776','11976','11858','11847','12042','11731','11966','13085','11848','12180','10273',
   '10458','10541','10556','10619','10685','10677','10694','10753','10801','10919','10935','10943',
   '11000','11098','11125','11159','13181','11162','11205']

  where PERM_ID IN (<the 43>)  ->  40 rows returned
  joined: 40 of 43
  UNJOINED:
    ('10180','The General Hospital',          '12 - Humboldt')
    ('11792','Community Hospital Long Beach', '19 - Los Angeles')
    ('12024','Docs Surgical Hospital',        '19 - Los Angeles')

  chasing each one on the current register:
    PERM_ID 10180 -> 0 rows.   name-like 'THE'       -> no match
    PERM_ID 11792 -> 0 rows.   name-like 'COMMUNITY' -> no match
    PERM_ID 12024 -> 0 rows.   name-like 'DOCS'      -> [('DOCS SURGICAL HOSPITAL', PERM_ID=None,
                                                          FACILITY_STATUS_DESC='Suspense')]

  the 40 that DO join:
    ER level     : {'Emergency - Basic':31, 'None':5, 'Emergency - Comprehensive':2, 'Emergency - Standby':2}
    status       : {'Open':40}
    licence cat  : {'General Acute Care Hospital':40}
    licensed beds: 10,567
    counties     : 18  ['Alameda','Humboldt','Imperial','Inyo','Los Angeles','Marin','Orange','Riverside',
                        'Sacramento','San Bernardino','San Joaquin','San Mateo','Santa Clara','Shasta',
                        'Stanislaus','Trinity','Ventura','Yuba']
   => ED-CAPABLE sites carrying an SPC-1 building = 35   (31 Basic + 2 Comprehensive + 2 Standby)
      licensed beds at those 35 = 10,100 of the 72,826 ED-capable total
```

> **PHP-7 — three rated facilities have left the register since the rating was published.** A naive inner
> join **silently drops** them; a naive outer join renders **three phantom hospitals** with capability they
> no longer have. One of the three is still findable by name and carries `PERM_ID = None` with status
> `Suspense`, which is the tell. The app renders all three in the Assumptions tab as
> **"rated 2021, no longer on the current licence register"** and counts them in **neither** the capability
> total nor the disqualified total.

### PROBE 4 · Cal OES `CA_SVI_2022_tract` — the denominator and the vulnerability profile

```
### PROBE  https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/CA_SVI_2022_tract/FeatureServer/0
  objectIdFieldName = None   esriFieldTypeOID = ['FID']   no column named OBJECTID
  maxRecordCount = 2000   sr = 102100   fieldCount = 163
  capabilities = "Create,Delete,Query,Update,Editing"                       <-- PHP-23
  editingInfo.lastEditDate = 1730747468196  ->  2024-11-04
  supportsReturnGeometryCentroid = None   supportsPagination = None
  copyrightText = ''

  where 1=1                     -> {"count":9109}
  outStatistics sum E_TOTPOP    -> [{"pop":39356104}]
  where RPL_THEMES = -999       -> {"count":68}
  where RPL_THEMES IS NULL      -> {"count":0}
  sum E_TOTPOP where RPL_THEMES=-999 -> [{"pop":99070,"n":68}]
  where E_TOTPOP = 0            -> {"count":29}

  returnCentroid=true (parameter NOT advertised on the layer) -> WORKS:
  {"attributes":{"FIPS":"06037125102","E_TOTPOP":1948,"RPL_THEMES":0.2009,"COUNTY":"Los Angeles County"},
   "centroid":{"x":-13179351.68376889,"y":4050474.931522726}}      <-- Web Mercator, NOT 4326
  same call with outSR=4326 ->
   "centroid":{"x":-118.39...,"y":34.05...}      response spatialReference {"wkid":4326}

  paged with resultOffset, outSR=4326, returnCentroid=true:
    page -> 2000 | 2000 | 2000 | 2000 | 1109      total 9109      tracts without a centroid: 0
```

> **PHP-16 — suppression is a populated `-999`, and it is not an empty set.** `IS NULL` returns **0** on
> every field in this layer; a suppressed cell is a **populated `-999`**, and on a 0–1 percentile ramp
> `-999` renders as *the least vulnerable tract in California*. **68 California tracts are suppressed on
> the overall index and they hold 99,070 people.** Every read filters `>= 0`; the excluded tracts render
> **"no estimate"** as a hatch and are counted in the KPI strip's fifth card by name.
>
> **PHP-17 — `returnCentroid` works but is not advertised, and it ignores your assumption about SR.** The
> layer reports `supportsReturnGeometryCentroid = None`, yet the parameter is honoured — and returns the
> centroid in the layer's own **Web Mercator**, not in 4326, unless `outSR` is set. A build that trusts the
> capability flag would hand-compute centroids it did not need to; a build that forgets `outSR` places
> every origin at roughly `(-13179351, 4050474)` and assigns every tract in California to the same
> hospital.
>
> **PHP-23 — a public, unauthenticated service advertising `Create,Delete,Update,Editing`.** Bind
> read-only, and never report this as a capability of the app.

### PROBE 5 · Caltrans `Hospital_Heliports` — the assigned probe, and five traps

```
### PROBE  https://caltrans-gis.dot.ca.gov/arcgis/rest/services/CHaviation/Hospital_Heliports/FeatureServer
  service root: layers = [(0,'Hospital Heliports')]   copyrightText = ''
### PROBE  .../FeatureServer/0
  name = "Hospital Heliports"   type = "Feature Layer"   objectIdFieldName = None
  esriFieldTypeOID = ['OBJECTID']   column named OBJECTID? YES ['OBJECTID']  (here it IS the OID)
  geometryType = esriGeometryPoint   maxRecordCount = 2000
  supportsPagination = None          capabilities = "Query,Extract"
  copyrightText = "California Department of Transportation"
  editingInfo = None                                            <-- no machine-readable vintage
  extent.spatialReference = {"wkid":2875,"latestWkid":2875, ... "xyUnits":3048.0060960121928}
  extent = {"xmin":4137092.919681096,"ymin":1853067.6541589536,
            "xmax":6775941.165978589,"ymax":5064888.448544603}   <-- US SURVEY FEET
  fields: OBJECTID(OID) FACILITY(String) MAPLABEL(String) CITY(String) COUNTY(String)
          FAACODE(String) FAANUM(String) AGL_FT(Integer) AGL_M(Double) PMTLAT(String) PMTLONG(String)
          LATDMS(String) LONGDMS(String) LATDMS_D(Double) LONGDMS_D(Double) URL(String) FILE_NAME(String)

  where 1=1                      -> {"count":170}
  returnIdsOnly  asked 5000      -> 170 ids,      exceededTransferLimit = None
  FEATURES       asked 5000      -> 170 features, exceededTransferLimit = None   (all of it in one call)

-- FIELD POPULATION — and why "populated" is a lie here ---------------------------
  FACILITY IS NOT NULL -> 170     COUNTY IS NOT NULL -> 170     AGL_FT IS NOT NULL -> 170
  URL IS NOT NULL      -> 170     FAACODE IS NOT NULL -> 170    LATDMS_D IS NOT NULL -> 170
  ...but:
  where FAACODE = ' '            -> {"count":44}
  where FAANUM  = ' '            -> {"count":44}
  where COUNTY  = ' '            -> {"count":1}
  where AGL_FT  = 0              -> {"count":71}      AGL_FT > 0 -> {"count":99}   max 205, min 0
  where URL LIKE 'http:%'        -> {"count":164}     URL LIKE 'https%' -> {"count":6}
  groupBy COUNTY (first rows)    -> [{"COUNTY":" ","n":1},{"COUNTY":"Alameda","n":4},
                                     {"COUNTY":"Amador","n":1},{"COUNTY":"Butte","n":2}, ...]

-- PERMITTED vs PLOTTED COORDINATE --------------------------------------------------
  rows where PMTLAT != LATDMS  ->  131 of 170        (the geometry follows LATDMS_D/LONGDMS_D)

-- A REAL ROW, outSR=4326 ------------------------------------------------------------
  {"OBJECTID":2,"FACILITY":"Antelope Valley Hospital Medical Center HP","MAPLABEL":"Antelope Valley",
   "CITY":"Lancaster","COUNTY":"Los Angeles","FAACODE":" ","FAANUM":" ","AGL_FT":0,"AGL_M":0.0,
   "PMTLAT":"34-41-17.000N","PMTLONG":"118-09-31.000W",
   "LATDMS":"34 41 15.950N","LONGDMS":"118 09 35.900W",
   "LATDMS_D":34.68776389,"LONGDMS_D":-118.15997222,
   "URL":"http://www.dot.ca.gov/hq/planning/aeronaut/helipads/dataplates/pdfs/Antelope_Valley_Hospital_Medical_Center_HP.pdf"}
  geometry {"x":-118.1599722219965,"y":34.6877638887141}     response sr {"wkid":4326}

-- THE JOIN THAT DOES NOT EXIST -------------------------------------------------------
  heliport FACILITY matched exactly against the 458 GACH FACILITY_NAME (upper, trimmed)
   -> 1 of 170
  after stripping a trailing ' HP'
   -> 47 of 170
```

> **PHP-9 — the native SR is `wkid 2875`, California State Plane Zone 5, US survey feet.** The layer
> `extent` is `(4137092, 1853067) → (6775941, 5064888)`. Handed to a map as an initial viewpoint it puts
> the reader somewhere off the coast of West Africa. Always request `outSR=4326`, and never read the
> layer's own extent.
>
> **PHP-10 — a single space is not a null, and this layer is full of them.** `FAACODE`, `FAANUM` and
> `COUNTY` all report **170 of 170 populated** under `IS NOT NULL`, while `FAACODE = ' '` returns **44** and
> `COUNTY = ' '` returns **1**. A county roll-up silently loses one pad; an "FAA-coded" filter silently
> passes 44 uncoded ones. Test the empty string, not the null.
>
> **PHP-11 — `AGL_FT = 0` on 71 of 170 is ambiguous.** It means either a ground-level pad or an unrecorded
> height, and nothing in the layer distinguishes them. The app renders it as **"0 ft AGL (ground pad or
> not recorded)"** and never bands on it.
>
> **PHP-12 — 164 of 170 heliport data-plate links are plain `http://`.** An https app cannot open them:
> the browser blocks them as mixed content, and the failure is silent. The app renders the link **only**
> where the URL is already https (6 of 170) and otherwise shows the plate's file name with the note that
> the publisher serves it over http.
>
> **PHP-13 — two coordinates per pad, and they disagree on 131 of 170.** `PMTLAT`/`PMTLONG` is the
> **permitted** location; `LATDMS`/`LONGDMS` is the **plotted** one, and the served geometry follows the
> plotted pair. The app plots the geometry it is given and says which one that is.
>
> **PHP-14 — there is no key between the heliport register and the licence register.** One exact name
> match in 170; 47 after stripping a trailing `" HP"`. The two publishers do not share an identifier.
> **Heliports are therefore drawn as labelled context and are never joined to a hospital record**, and no
> screen implies that a given hospital has, or lacks, air transport.

### PROBE 6 · Cal OES `AmbulanceServices` — context, and the limit that constrains the design

```
### PROBE  https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/AmbulanceServices/FeatureServer/0
  -> {"error":{"code":400,"message":"Unable to complete operation",
               "details":["The requested layer (layerId: 0) was not found."]}}
### PROBE  .../FeatureServer/1
  name = "AmbulanceServices"   objectIdFieldName = None   esriFieldTypeOID = ['OBJECTID']
  where 1=1 -> {"count":209}
  fields: OBJECTID PERMANENT_IDENTIFIER SOURCE_FEATUREID SOURCE_DATASETID SOURCE_DATADESC
          SOURCE_ORIGINATOR DATA_SECURITY DISTRIBUTION_POLICY LOADDATE FTYPE FCODE NAME ISLANDMARK
          POINTLOCATIONTYPE ADMINTYPE ADDRESSBUILDINGNAME ADDRESS CITY STATE ZIPCODE GNIS_ID
          FOOT_ID COMPLEX_ID GLOBALID
  a real row:
  {"OBJECTID":74,"SOURCE_ORIGINATOR":"U.S. Geological Survey","LOADDATE":1471005108000,
   "NAME":"East Bay Regional Park District Ambulance Station 1",
   "ADDRESS":"2501 Grizzly Peak Boulevard","CITY":"Orinda","STATE":"CA","ZIPCODE":"94563"}
   LOADDATE 1471005108000 -> 2016-08-12
```

> **The recorded limit, restated as a design rule.** The field list is the whole argument: `NAME`,
> `ADDRESS`, `CITY`, `ZIPCODE` and USGS structure identifiers. **There are no units, no staffing and no
> response zones on this layer**, so **no response time may ever be computed from it.** It renders as
> labelled context and the app says so on screen rather than implying a response capability it cannot
> measure. **PHP-22:** `FeatureServer/0` does not exist — it is `/1`.

### PROBE 7 · The surveillance lane — the assigned probe, and the finding that reshaped it

```
### PROBE  the credentialed route
  GET https://essence.syndromicsurveillance.org/nssp_essence/api/alerts/regionSyndromeAlerts
   -> HTTP 401, Content-Length 0, empty body
  GET https://www.cdph.ca.gov/Programs/CID/DCDC/Pages/CalSyS.aspx
   -> SSLError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: unable to get local
      issuer certificate    (identical on https://cdph.ca.gov/)
  GET https://data.chhs.ca.gov/api/3/action/package_search?q=syndromic   -> HTTP 403 (HTML)
  GET https://data.ca.gov/api/3/action/package_search?q=syndromic        -> HTTP 403 (HTML)

### PROBE  the OPEN route, which does answer
  GET https://data.cdc.gov/api/views/rdmq-nq56.json
   name: "NSSP Emergency Department Visit Trajectories by State and Sub State Regions-
          COVID-19, Flu, RSV, Combined"
   rowsUpdatedAt 1787159254 -> 2026-08-19T17:07:34Z
   columns: week_end geography county percent_visits_combined percent_visits_covid
            percent_visits_influenza percent_visits_rsv percent_visits_smoothed
            percent_visits_smoothed_covid percent_visits_smoothed_1 percent_visits_smoothed_rsv
            ed_trends_covid ed_trends_influenza ed_trends_rsv hsa hsa_counties hsa_nci_id
            fips trend_source buildnumber

  $select=count(*)                                                   -> [{"count":"648179"}]
  $where=geography='California'                                      -> [{"count":"11977"}]
  $select=max(week_end)                                              -> [{"max_week_end":"2026-08-15"}]
  distinct ed_trends_covid -> ["Data Unavailable","Decreasing","Increasing","Limited Data",
                               "No Change","No Data","Sparse"]

-- THE FINDING ------------------------------------------------------------------------
  CA rows with a usable covid trend
    (NOT IN 'Data Unavailable','No Data','Sparse','Limited Data')     -> [{"count":"203"}]
  CA rows with percent_visits_covid IS NOT NULL                       -> [{"count":"203"}]
  CA rows where county='All'                                          -> [{"count":"203"}]
  CA rows where county<>'All' AND percent_visits_covid IS NOT NULL    -> [{"count":"0"}]
  CA distinct county                                                  -> 59
  CA distinct week_end                                                -> 203
  CA groupBy trend_source -> [{"trend_source":"State","count":"203"},
                              {"trend_source":"HSA","count":"11774"}]
  CA groupBy ed_trends_covid -> [{"Increasing":80},{"Data Unavailable":11774},
                                 {"No Change":44},{"Decreasing":79}]

-- IS IT CALIFORNIA, OR IS IT THE DATASET? --------------------------------------------
  county-level rows carrying a value, by state:
    Texas 49735 · Georgia 30247 · Virginia 24969 · Kentucky 23954 · Missouri 23345 ·
    Kansas 21112 · Illinois 20300 · North Carolina 19894 · Iowa 19404 · Tennessee 19285 ·
    Indiana 18473 · Nebraska 17661 · Mississippi 16646 · Michigan 15834 · Minnesota 15428 ·
    Wisconsin 14616 · Louisiana 12789 · New York 11571 ...
    California 0 · Florida 0 · Arizona 0

-- THE ONE CALIFORNIA VALUE THAT EXISTS ------------------------------------------------
  {"week_end":"2026-08-15T00:00:00.000","geography":"California","county":"All",
   "percent_visits_covid":"0.43","percent_visits_influenza":"0.13","percent_visits_rsv":"0.01",
   "percent_visits_smoothed_covid":"0.36","ed_trends_covid":"Increasing",
   "ed_trends_influenza":"No Change","ed_trends_rsv":"No Change",
   "hsa":"All","hsa_nci_id":"All","fips":"6000","trend_source":"State","buildnumber":"2026-08-19"}
  previous week 2026-08-08 -> percent_visits_covid 0.37, ed_trends_covid "Increasing"
```

> **PHP-18 — the surveillance lane is real, national, keyless and weekly, and California is empty in it.**
> **11,774 of California's 11,977 rows read `Data Unavailable`**, and every row that carries a value is
> `county = 'All'`, `trend_source = 'State'`. Texas publishes **49,735** county-level values on the same
> feed on the same day, so this is not a dataset limitation — **it is a California publication posture.**
> Every CA county row is stamped `trend_source = 'HSA'`, meaning a Health-Service-Area trend was *expected*
> and none arrived.
>
> **The design consequence, and it is not a footnote.** Rendering 58 empty counties on a map would produce
> a blank surface a reader takes for *no respiratory pressure* — exactly the disclosure defect this
> category cannot survive. So the app renders **one statewide weekly figure with its week-ending date and
> its trend word**, and a **county slot that says "no estimate published for any California county"** in so
> many words, naming **CalSyS / ESSENCE** as what fills it behind the customer's own perimeter. **Nothing
> in this lane is ever generated**: a generated surveillance indicator is indistinguishable from a
> fabricated public-health claim.
>
> **PHP-19 — three different refusals, and none of them is an outage.** ESSENCE answers **401 with a
> zero-byte body** (credentialed, as expected — and the buyer of record already holds the credential).
> `www.cdph.ca.gov` **fails TLS certificate verification** to a machine fetch on both hostnames.
> `data.chhs.ca.gov` and `data.ca.gov` **403 site-wide** on their CKAN search APIs, the same block that
> defeats the seismic CSV. Do not design a discovery path through any of the three.

### PROBE 8 · Cal OES `COVID19_Medical_Surge_Facilities_ESF8` — the source that disqualifies itself

```
### PROBE  https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/COVID19_Medical_Surge_Facilities_ESF8/FeatureServer/0
  layers = [(0,'2020 COVID19 Medical Surge Facilities')]   copyrightText = ''
  objectIdFieldName = None   esriFieldTypeOID = ['OBJECTID']   maxRecordCount = 2000
  fields: OBJECTID PHMRank FacilityStatus FacilityType FacilityName County Address OperationalBeds
          TotalBeds Level_of_Care COVID_Positive Federal_Lead State_Lead Assement_Lead_Agency_AST
          Equipment_Req Staffing_Req GlobalID CreationDate Creator EditDate Editor Beds_In_Warm_Status
  editingInfo.lastEditDate = 1625007677863  ->  2021-06-29T23:01:17Z

  where 1=1 -> {"count":955}

  groupBy FacilityStatus (count, sum TotalBeds) ->
    [{"FacilityStatus":null,          "n":919, "beds":null},
     {"FacilityStatus":"ColdStatus",  "n":11,  "beds":128},
     {"FacilityStatus":"Demobilized", "n":13,  "beds":0},
     {"FacilityStatus":"Ready",       "n":1,   "beds":94},
     {"FacilityStatus":"WARM Status", "n":11,  "beds":2436}]
  groupBy FacilityType ->
    [{null:919},{"Alternate Care Site":7},{"Alternative Care Facility":4},
     {"Federal Medical Station":12},{"Hospital":2},{"Residential Alternate Care Site":10},
     {"Skilled Nursing Facility":1}]

  where TotalBeds > 0        -> {"count":21}
  where OperationalBeds > 0  -> {"count":1}
  where TotalBeds IS NULL    -> {"count":919}
  where County    IS NULL    -> {"count":919}
  sum over all rows          -> {"s":2658,"o":94}

  the 919 attribute-less rows, with geometry, outSR=4326:
    {"OBJECTID":46,"FacilityName":null,"FacilityType":null}  geometry {"x":-122.42965499999997,"y":37.72817100000004}
    {"OBJECTID":47,"FacilityName":null,"FacilityType":null}  geometry {"x":-122.42965499999997,"y":37.72817100000004}
    {"OBJECTID":48,"FacilityName":null,"FacilityType":null}  geometry {"x":-122.42965499999997,"y":37.72817100000004}
                                                              ^^^ ONE IDENTICAL COORDINATE
```

> **PHP-15 — the alternate-care-site lane disqualifies itself, and the finding is part of the product.**
> **919 of 955 rows carry no attributes at all** and **all of them sit on the same coordinate** — one point
> in San Francisco that would render as a 919-deep stack of markers. Of the 36 rows that do carry
> attributes, **13 are `Demobilized`** and **exactly one has `OperationalBeds > 0`**. The whole layer was
> last edited **2021-06-29**. There is no honest reading of it as current surge capacity, and there is no
> honest reading of a 2021 `TotalBeds` figure as anything a 2026 planner can act on.
>
> **So the lane renders EMPTY with its citation** — a named, empty container in the Assumptions tab saying
> what was probed and why it was refused. It is **not** filled with a generated inventory: a generated
> alternate-care-site register is a list of places the app is telling a planner they can open, and that is
> the single most consequential thing this app could get wrong.

### PROBE 9 · The frame, the name join, and the layer-id trap

```
### PROBE  https://services5.arcgis.com/fMBfBrOnc6OOzh7V/arcgis/rest/services/CA_Counties/FeatureServer
  layers = [(15,'tl_2020_06_county20')]        <-- NOT layer 0, and the layer name != the service name
  copyrightText = ''
### PROBE  .../FeatureServer/15
  esriFieldTypeOID = ['FID']    where 1=1 -> {"count":58}
  editingInfo.lastEditDate = 1681739929201 -> 2023-04-17
  a real row:
  {"FID":1,"STATEFP20":"06","COUNTYFP20":"115","COUNTYNS20":"00277322","GEOID20":"06115",
   "NAME20":"Yuba","NAMELSAD20":"Yuba County","LSAD20":"06","CLASSFP20":"H1","MTFCC20":"G4020",
   "ALAND20":1636887865,"AWATER20":31084093,
   "INTPTLAT20":"+39.2701300","INTPTLON20":"-121.3442587"}

### PROBE  the name-form collision the join has to survive
  Current_Healthcare_Facility_Listing  where COUNTY_NAME='Trinity'         -> {"count":2}
  Current_Healthcare_Facility_Listing  where COUNTY_NAME='Trinity County'  -> {"count":0}
  CA_SVI_2022_tract                    COUNTY values are 'Trinity County'  (full form)
  CA_Counties/15                       NAME20='Yuba'  AND  NAMELSAD20='Yuba County'  (BOTH forms)

### PROBE  the layer-id trap across this substrate
  AmbulanceServices/FeatureServer/0    -> ERROR "The requested layer (layerId: 0) was not found."   real: 1
  CA_Counties/FeatureServer/0          -> not present                                              real: 15
  SPC_Buildings/FeatureServer/0        -> OK                                                       real: 0
  Current_Healthcare_.../FeatureServer/0 -> OK                                                     real: 0
```

> **PHP-21 — the county-name join is between two incompatible forms, and exactly one layer reconciles
> them.** The licence spine says `Trinity`; the tract layer says `Trinity County`; asking the spine for
> `'Trinity County'` returns **`{"count":0}`** — a join that silently returns nothing looks exactly like a
> data gap, and would render every Operational Area as "no estimate" while looking like missing data rather
> than a bug. **HCAI's own county layer carries both forms on the same row** (`NAME20` and `NAMELSAD20`)
> and is therefore bound as the reconciliation key, not merely as a frame.
>
> **PHP-22 — never hard-code `/0`.** Two of the four services here have no layer 0, and one of them
> publishes its single layer at **15** under a different name from the service. Read
> `{service}/FeatureServer?f=json` and take `layers[].id`.
>
> **PHP-27** — the California state geoportal's own county layer (`services.gis.ca.gov`) answers a GET but
> **fails the CORS preflight with 403**, so it serves simple GETs only. HCAI's copy is on a `*` host and
> carries both name forms, so this app binds HCAI's and the geoportal's is not used.

### PROBE 10 · CORS, probed **with** an `Origin` header, and the vintage table

```
### PROBE  CORS, Origin: http://localhost:8060, 2026-08-24
  HOST / SERVICE                                 GET   ACAO                       | OPTIONS  ACAO
  services5.arcgis.com  SPC_Buildings            200   '*'                        | 200      '*'
  services5.arcgis.com  CA_Counties/15           200   '*'                        | 200      '*'
  services5.arcgis.com  Current_Healthcare_...   200   '*'                        | 200      '*'
  services.arcgis.com   CA_SVI_2022_tract        200   '*'                        | 200      '*'
  services.arcgis.com   COVID19_Medical_Surge    200   '*'                        | 200      '*'
  caltrans-gis.dot.ca.gov  Hospital_Heliports    200   'http://localhost:8060'    | 200      'http://localhost:8060'
  data.cdc.gov (Socrata)                         200   '*'                        | 200      '*'

### PROBE  editingInfo / copyrightText on every bound layer
  HCAI Current_Healthcare_Facility_Listing   lastEditDate 1787558429686 -> 2026-08-24  copyrightText ''
  HCAI SPC_Buildings                         lastEditDate 1640806616010 -> 2021-12-29  copyrightText ''
  HCAI CA_Counties/15                        lastEditDate 1681739929201 -> 2023-04-17  copyrightText ''
  Cal OES CA_SVI_2022_tract                  lastEditDate 1730747468196 -> 2024-11-04  copyrightText ''
  Caltrans Hospital_Heliports                lastEditDate None          -> (none)     copyrightText
                                             'California Department of Transportation'
```

> **PHP-24 — six of the seven bound services publish an empty `copyrightText`.** Attribution cannot be read
> from the wire in this substrate; it is authored from the publishing agency (§3.3) and printed in the
> footer and every export.
>
> **Every bound host is browser-reachable and every one is cacheable at build time**, which is what makes
> the on-prem posture in §3.4 real rather than aspirational.

### PROBE 11 · The HCAI service's failure mode under load

```
### PROBE  repeated outStatistics calls against Current_Healthcare_Facility_Listing
  ...
  where OSHPD_ID IS NULL -> The service is unavailable.
  ...
  (HTTP-level success; body is the literal plain-text string, no JSON error envelope)
  retried after 3 s -> {"count":0}
```

> **PHP-20 — the service answers with a plain-text body, not an error envelope.** Under load HCAI's ArcGIS
> Online organisation returns **`The service is unavailable.`** as a bare string. `response.json()` raises
> a decode error at character 0, which surfaces as a *parser* bug rather than a *service* one. Every fetch
> in this build checks that the body starts with `{` or `[` before parsing, retries with a short backoff,
> and surfaces "source unavailable — retrying" rather than a stack trace.

### PROBE 12 · The computation this app exists for — measured end to end

*Origins: published tract centroids, `returnCentroid=true` with `outSR=4326`, all 9,109. Assignment:
straight-line nearest qualifying site, equirectangular at latitude 37°. **No routing engine is used and no
travel time or distance is published by the app** — see §2.9.*

```
### PROBE  THE BOARD, computed over the verified inputs
  tracts paged: 2000|2000|2000|2000|1109 = 9109   tracts without a centroid: 0
  ED-capable OPEN sites: 332            SPC-1 facilities: 43
  ED-capable open sites carrying an SPC-1 building: 35
  licensed beds: all ED-capable 72826   qualifying under the seismic rule 62726   removed 10100

  population behind a disqualified nearest site:  4,430,506 of 39,356,104  =  11.26 %
    of the exposed, in a tract with SVI >= 0.75:  2,130,734  =  48.09 %
    of the exposed, in a tract with NO SVI estimate (-999): 8 tracts, 9,217 people
    population-weighted SVI of the exposed:       0.6677
    population-weighted no-vehicle households:    9.18 %
    population-weighted uninsured 18-64:          8.27 %
    aged 65+ among the exposed:                   644,708
  tracts reassigned when the rule applies: 1,085   (4,430,506 people)

  BREAK-FIRST LIST — share of the Operational Area's population behind a disqualified site
    Operational Area        exposed%     exposed /   area pop    high-SVI among exposed
    Yuba County              91.78 %      74,990 /     81,705               47,514
    Sutter County            83.16 %      82,412 /     99,101               44,835
    Imperial County          72.99 %     131,070 /    179,578              111,441
    Trinity County           70.60 %      11,218 /     15,889                3,877
    Inyo County              70.38 %      13,252 /     18,829                    0
    Marin County             44.50 %     115,909 /    260,485               15,494
    Humboldt County          39.96 %      54,405 /    136,132               30,274
    Ventura County           22.42 %     188,760 /    842,009               34,280
    Alameda County           20.79 %     345,829 /  1,663,823              127,456
    Los Angeles County       19.58 %   1,945,506 /  9,936,690            1,167,362
    Modoc County             19.56 %       1,692 /      8,651                    0
    San Mateo County         17.47 %     131,796 /    754,250               26,371
    Santa Clara County       17.07 %     327,110 /  1,916,831               48,247
    Riverside County         15.48 %     376,112 /  2,429,487              179,823
    San Bernardino County     9.90 %     215,925 /  2,180,563              157,604
    Sacramento County         9.02 %     142,446 /  1,579,211               55,888
    Orange County             5.08 %     161,225 /  3,175,227               38,132
    San Joaquin County        4.80 %      37,403 /    779,445               17,337
    San Francisco County      4.28 %      36,407 /    851,036                6,153
    Shasta County             3.88 %       7,054 /    181,852                7,054
    Kern County               3.01 %      27,311 /    906,883               11,592
    Contra Costa County       0.23 %       2,674 /  1,162,648                    0
    ---- 36 Operational Areas with zero exposure under this scenario ----

  THE 35 DISQUALIFIED ED-CAPABLE SITES, with the catchment they carried before the rule
    CALIFORNIA HOSPITAL MEDICAL CENTER - LOS ANGELES  Los Angeles     279,497  392 beds  1 SPC-1  Basic
    PIH HEALTH GOOD SAMARITAN HOSPITAL                Los Angeles     252,430  408 beds  2 SPC-1  Basic
    ANTELOPE VALLEY MEDICAL CENTER                    Los Angeles     223,604  420 beds  1 SPC-1  Basic
    POMONA VALLEY HOSPITAL MEDICAL CENTER             Los Angeles     215,158  427 beds  4 SPC-1  Basic
    HIGHLAND HOSPITAL                                 Alameda         208,641  169 beds  1 SPC-1  Basic
    HUNTINGTON HOSPITAL                               Los Angeles     191,234  534 beds  3 SPC-1  Basic
    HEMET GLOBAL MEDICAL CENTER                       Riverside       191,020  327 beds  1 SPC-1  Basic
    PROVIDENCE ST. JUDE MEDICAL CENTER                Orange          186,455  320 beds  3 SPC-1  Basic
    USC ARCADIA HOSPITAL                              Los Angeles     185,215  348 beds  1 SPC-1  Basic
    RIVERSIDE COMMUNITY HOSPITAL                      Riverside       185,092  517 beds  1 SPC-1  Basic
    ST. BERNARDINE MEDICAL CENTER                     San Bernardino  183,166  342 beds  1 SPC-1  Basic
    ADVENTIST HEALTH AND RIDEOUT                      Yuba            157,402  221 beds  1 SPC-1  Basic
    PACIFICA HOSPITAL OF THE VALLEY                   Los Angeles     156,128  231 beds  3 SPC-1  Basic
    SANTA CLARA VALLEY MEDICAL CENTER                 Santa Clara     146,505  628 beds  5 SPC-1  Comprehensive
    AHMC SETON MEDICAL CENTER                         San Mateo       146,017  256 beds  2 SPC-1  Basic
    UNIVERSITY OF CALIFORNIA DAVIS MEDICAL CENTER     Sacramento      142,446  653 beds  1 SPC-1  Comprehensive
    EL CENTRO REGIONAL MEDICAL CENTER                 Imperial        131,070  161 beds  5 SPC-1  Basic
    MISSION COMMUNITY HOSPITAL - PANORAMA CAMPUS      Los Angeles     126,207  145 beds  1 SPC-1  Basic
    HOLLYWOOD PRESBYTERIAN MEDICAL CENTER             Los Angeles     123,914  434 beds  2 SPC-1  Basic
    MARINHEALTH MEDICAL CENTER                        Marin           115,909  327 beds  3 SPC-1  Basic
    SOUTHERN CALIFORNIA HOSPITAL AT CULVER CITY       Los Angeles     112,808  410 beds  2 SPC-1  Basic
    O'CONNOR HOSPITAL                                 Santa Clara     104,716  358 beds  2 SPC-1  Basic
    STANFORD HEALTH CARE                              Santa Clara      98,075  254 beds  6 SPC-1  Basic
    ALAMEDA HOSPITAL                                  Alameda          92,931  101 beds  2 SPC-1  Basic
    ST. JOHN'S HOSPITAL CAMARILLO                     Ventura          90,027  132 beds  1 SPC-1  Basic
    PROVIDENCE CEDARS-SINAI TARZANA MEDICAL CENTER    Los Angeles      81,392  204 beds  1 SPC-1  Basic
    VENTURA COUNTY MEDICAL CENTER                     Ventura          63,988  180 beds  5 SPC-1  Basic
    PROVIDENCE ST. JOSEPH HOSPITAL                    Humboldt         54,405  138 beds  1 SPC-1  Basic
    UCSF BENIOFF CHILDREN'S HOSPITAL OAKLAND          Alameda          46,931  163 beds  2 SPC-1  Basic
    SAN JOAQUIN GENERAL HOSPITAL                      San Joaquin      37,403  152 beds  2 SPC-1  Basic
    COMMUNITY MEMORIAL HOSPITAL-SAN BUENAVENTURA      Ventura          34,745  250 beds  4 SPC-1  Basic
    LOMA LINDA UNIVERSITY MEDICAL CENTER              San Bernardino   32,759  320 beds  2 SPC-1  Basic
    NORTHERN INYO HOSPITAL                            Inyo             13,252   25 beds  1 SPC-1  Basic
    TRINITY HOSPITAL                                  Trinity          11,218   38 beds  1 SPC-1  Standby
    MAYERS MEMORIAL HOSPITAL                          Shasta            8,746  115 beds  1 SPC-1  Standby

### PROBE  the full scenario matrix — every rule x posture the header offers
  rule           posture       statewide rate   qualifying beds   areas below the statewide line
  baseline       conventional      18.50 /10k            72,826       40 of 58
  baseline       contingency       24.06 /10k            94,674       40 of 58
  baseline       crisis            25.91 /10k           101,956       40 of 58
  spc1           conventional      15.94 /10k            62,726       38 of 58
  spc1           contingency       20.72 /10k            81,544       38 of 58
  spc1           crisis            22.31 /10k            87,816       38 of 58
  standby        conventional      18.13 /10k            71,337       45 of 58
  standby        contingency       23.56 /10k            92,738       45 of 58
  standby        crisis            25.38 /10k            99,872       45 of 58
  comprehensive  conventional       1.18 /10k             4,640       14 of 58
  comprehensive  contingency        1.53 /10k             6,032       14 of 58
  comprehensive  crisis             1.65 /10k             6,496       14 of 58

### PROBE  the small-denominator artefact, isolated
  Modoc County   area pop 8,651   exposed 1,692 (19.56 %)   qualifying beds / 10k = 141.02
   (Modoc has no ED-capable licensed hospital of its own; its tracts are nearest to sites in
    Shasta and Siskiyou, and the proportional bed attribution therefore hands it a large share
    of an out-of-county site's capacity against a very small denominator.)

### PROBE  the reallocation that is measured and DELIBERATELY NOT RENDERED
  population-weighted straight-line km to the nearest ED-capable site, exposed tracts only:
    before the rule 4.1 km  ->  after the rule 8.6 km      (1,085 tracts reassigned)
```

> **PHP-25 — the bed rate is unstable on a small denominator, so nothing is ever ordered by it.** Modoc
> County reads **141.02 qualifying beds per 10,000** off a population of 8,651, because it has no
> ED-capable hospital of its own and a proportional attribution hands it a slice of a large out-of-county
> site. The figure is not wrong — it is *unstable*, and a board that ranked on it would put Modoc at the
> top of a list of the best-resourced counties in California. The gauge is capped for display, labelled
> **"a chosen comparison, not a standard"**, and **the break-first ordering is exposure**, which needs no
> invented line and no denominator smaller than the population it describes.
>
> **PHP-26 — the before/after reallocation is measured here and appears on no screen.** Under the seismic
> rule the population-weighted straight-line distance from an exposed tract to its nearest ED-capable site
> moves from **4.1 km to 8.6 km** and **1,085 tracts reassign**. That is a genuine finding and it is
> **deliberately not rendered**: a *before / after / who-moves* read is a reserved device (§0.3, §1.1.a).
> It is recorded in §4 as a measurement and stops there.
>
> **The scenario matrix carries one reading worth stating plainly.** Under the **comprehensive-only** rule
> the statewide qualifying rate collapses to **1.18 beds per 10,000** across **9** hospitals. That is not a
> finding about California's capacity; it is what happens when a screen is run against the narrowest
> licensed category, and the app labels that scenario **"9 sites statewide — a stress test, not a plan"**
> so no reader mistakes it for a capacity statement.

### 4.1 · Trap index — PHP-1 … PHP-27

| # | Trap |
|---|---|
| **PHP-1** | `objectIdFieldName` is `null` on **every** bound layer; three OID names across the seven (`ObjectId`, `FID`, `OBJECTID`), and a column named `OBJECTID` is the OID on one layer and not on another. Derive from `esriFieldTypeOID`, per layer, always |
| **PHP-2** | The ids channel and the feature channel page differently on HCAI; `exceededTransferLimit` is `True` on both. Page with `resultOffset` until a short page returns |
| **PHP-3** | `ER_SERVICE_LEVEL_DESC` is populated only on the **458** General Acute Care Hospitals; the other 10,503 read **`Not Applicable`**, which is **not** `None`. The ED-capable universe is **332 open sites** |
| **PHP-4** | `TOTAL_NUMBER_BEDS = 0` never occurs; `IS NULL` returns 9,052 (and 2 of the 458). A null is not a zero — those two render "beds not published" |
| **PHP-5** | The seismic join key `PERM_ID` is present on only 1,562 of 10,961 rows and null on 8 of the 458; it is `Integer` on the spine and `String` on the ratings layer |
| **PHP-6** | The readable SPC layer is a **2021-12-29** snapshot; the authoritative CSV was refreshed **2026-08-12** and **403s** every machine fetch, from three user agents, on page, API and download |
| **PHP-7** | **3 of the 43 rated facilities are no longer on the current licence register.** Inner join drops them silently; outer join renders three phantom hospitals |
| **PHP-8** | `SPC_Rating_Display` has exactly one distinct value (`SPC-1`) — the at-risk subset, not the 1–5 scale |
| **PHP-9** | Heliports are served in **wkid 2875** (State Plane, US survey feet); the layer `extent` is in feet and is useless as a viewpoint |
| **PHP-10** | Heliport `FAACODE`/`FAANUM` are a **single space** on 44 of 170 and `COUNTY` on 1 — `IS NOT NULL` reports 170 populated on all three |
| **PHP-11** | Heliport `AGL_FT = 0` on 71 of 170 — ground pad or unrecorded, indistinguishable |
| **PHP-12** | 164 of 170 heliport data-plate links are plain `http://` — silently blocked as mixed content from an https app |
| **PHP-13** | The permitted heliport coordinate differs from the plotted one on **131 of 170**; the geometry follows the plotted pair |
| **PHP-14** | **No key exists between the heliport register and the licence register** — 1 exact name match of 170, 47 after stripping `" HP"` |
| **PHP-15** | The Cal OES alternate-care-site register **disqualifies itself**: 919 of 955 rows carry no attributes and stack on one identical coordinate; `OperationalBeds > 0` on 1 row; last edited 2021-06-29 |
| **PHP-16** | SVI suppression is a **populated `-999`**, never null. 68 California tracts, **99,070 people** |
| **PHP-17** | `returnCentroid=true` works although unadvertised, and returns the layer's own SR unless `outSR` is set |
| **PHP-18** | **California publishes no county-level NSSP value at all** — 11,774 of 11,977 CA rows read `Data Unavailable`, while Texas publishes 49,735 |
| **PHP-19** | ESSENCE **401, zero-byte body**; `www.cdph.ca.gov` **TLS verification failure**; `data.chhs.ca.gov` and `data.ca.gov` **403 site-wide** |
| **PHP-20** | HCAI's organisation returns the plain-text body **`The service is unavailable.`** under load, with no JSON error envelope |
| **PHP-21** | County names collide: `Trinity` on the spine, `Trinity County` on the tract layer, `{"count":0}` across them. **HCAI's `CA_Counties` layer 15 carries both forms** and is the reconciliation key |
| **PHP-22** | Never hard-code `/0`: `AmbulanceServices` is `/1`, `CA_Counties` is `/15` under a different layer name |
| **PHP-23** | `CA_SVI_2022_tract` advertises `Create,Delete,Update,Editing` **unauthenticated** — bind read-only |
| **PHP-24** | Six of the seven bound services publish an **empty `copyrightText`** — author attribution from the publishing agency |
| **PHP-25** | The bed rate is unstable on a small denominator (Modoc: **141.02 / 10,000** off 8,651 people). Cap, label, and **never order by it** |
| **PHP-26** | The before/after reallocation is measured (**4.1 → 8.6 km**, 1,085 tracts) and **deliberately not rendered** — it is a reserved device |
| **PHP-27** | `services.gis.ca.gov` answers a GET but **fails the CORS preflight with 403** — simple GETs only. HCAI's county copy is used instead |

---

## 5. Build steps — **target: the React `<StrataApp config={AppLayout}>` path**

**Which path, and why.** This app is an `AppLayout` rendered by **`<StrataApp>`** — the layout-engine path,
not the vanilla-map path. It needs the KPI/gauge `stat` bindings, the `views` tab stack, the connections bus
and the structured theme, all of which are `<StrataApp>` features. `layers.json` stays the map spec that
`<StrataMap>` reads inside it; the app **references** it and never replaces it.

Run the prompts in order.

```
A. /new-app — a "Break First — Public Health Preparedness" app on the ops-command silhouette.
   TWO pages: `board` (type fixed) and `assumptions` (type scroll).
   Structured LIGHT ThemeSpec exactly as §2.4 (primary #0b6b78, secondary #5b4b9e,
   success #186a3b, info #0f5c9c, warning #8a5300, danger #a32020, light #f4f6f8, dark #16202a;
   app-bg #f4f6f8, panel-bg #ffffff, fg #16202a, muted #4a5a68, border #d3dbe3;
   radius-lg 10px, motion-base 120ms; kpi + gauge overrides to IBM Plex Mono for tabular numerals;
   theme.basemap { follow:true, light:"vt-gray", dark:"vt-gray-dark" }).
   App-shell HEADER: title + page-nav (tabs) + theme-switch with initial:"light" (match theme.mode)
   + the scenario `filter`. App-shell FOOTER: the not-a-certification line from §2.3 verbatim.
   splash { once:true } carrying ONE sentence: "This is a scenario screen, not a status board."
   ENGLISH ONLY — no lang-switch, no I18nProvider locale, no RTL, no bilingual aliases. LTR throughout.
   Install deps + print the run command.

B. /add-data — the SEVEN verified sources from §3.1, and nothing else.
   ⚠ Read {service}/FeatureServer?f=json and take layers[].id on EVERY one — do not hard-code /0
     (PHP-22: AmbulanceServices is /1, CA_Counties is /15 under the layer name tl_2020_06_county20).
   ⚠ Read the OID from esriFieldTypeOID per layer — objectIdFieldName is null on all seven (PHP-1).
   ⚠ Page with resultOffset until a SHORT page comes back; assert the total against returnCountOnly.
     Never page on the number you asked for (PHP-2).
   ⚠ Guard every fetch: if the body does not start with { or [, retry with backoff and surface
     "source unavailable — retrying" (PHP-20).
   1. HCAI Current_Healthcare_Facility_Listing  -> raw `facilities`, outSR=4326, 11 pages of 1000,
      points from LATITUDE/LONGITUDE.
   2. HCAI SPC_Buildings (43)                   -> raw `spc`.
   3. Cal OES CA_SVI_2022_tract (9,109)         -> raw `svi`, outSR=4326,
      returnCentroid=true (PHP-17 — set outSR or the centroid comes back in Web Mercator),
      5 pages of 2000.
   4. HCAI CA_Counties layer 15 (58)            -> `oa-frame`.
   5. Caltrans Hospital_Heliports (170)         -> `heliports`, outSR=4326 (PHP-9). Do NOT read the
      layer extent — it is in US survey feet.
   6. Cal OES AmbulanceServices layer 1 (209)   -> `ambulance`.
   7. data.cdc.gov rdmq-nq56 filtered geography='California' -> `nssp-weekly` (a FileDataSource,
      bundled at build time; 203 rows carry a value, 11,774 do not — PHP-18).
   Cache all seven behind the perimeter at build time; the app makes NO external call at run time (§3.4).

C. /analyze — build the three precomputed sources. This is where the app's arithmetic lives, and
   every column below is derived only from a field §4 returned.
   C1. THE CAPABILITY UNIVERSE.  From `facilities`, keep
         FACILITY_STATUS_DESC='Open' AND ER_SERVICE_LEVEL_DESC IN
           ('Emergency - Basic','Emergency - Comprehensive','Emergency - Standby')
       -> assert 332 rows and 72,826 licensed beds.
       ⚠ Do NOT filter on ER_SERVICE_LEVEL_DESC='None' as "no emergency service" without also
         excluding 'Not Applicable' — they are different strings meaning different things (PHP-3).
       ⚠ TOTAL_NUMBER_BEDS null on 2 of the 458: carry them as "beds not published", never 0 (PHP-4).
   C2. THE RATING JOIN.  CAST both sides of PERM_ID <-> Perm_ID to string (PHP-5). Expect 40 of 43
       to join. Carry the 3 unjoined as a named "rated 2021, no longer on the current licence
       register" list for the Assumptions tab, and count them in NEITHER total (PHP-7).
       -> assert 35 ED-capable sites carrying an SPC-1 building, 10,100 licensed beds.
   C3. THE COUNTY-NAME RECONCILIATION.  Normalise through `oa-frame`: NAME20 matches the facility
       spine, NAMELSAD20 matches the tract layer (PHP-21). Assert the map is 58<->58 and that
       'Trinity' and 'Trinity County' resolve to the same Operational Area BEFORE any join runs.
   C4. THE ORIGINS.  Tract centroid from `returnCentroid`, outSR=4326. Filter RPL_THEMES >= 0;
       the 68 suppressed tracts (99,070 people) are carried with SVI_LABEL='no estimate' and are
       counted in the denominator but never given a vulnerability band (PHP-16).
   C5. THE ASSIGNMENT.  `nearest` — per tract, the nearest QUALIFYING site under each of the four
       rules, straight-line, equirectangular at 37 deg N. Record NEAR_SITE and EXPOSED (1 when the
       tract's nearest site under `baseline` is one the rule disqualifies).
       ⚠ Emit NO distance and NO travel time on any output column (§2.9).
   C6. THE ROLL-UP.  `aggregate` tracts to Operational Area to produce `oa-board`:
         one row per (Operational Area x RULE x POSTURE) = 58 x 4 x 3 = 696 rows.
         columns: OA_UID OA_NAME RULE POSTURE EXPOSED_POP AREA_POP EXPOSED_PCT EXPOSED_HI_SVI
                  EXPOSED_HI_SVI_PCT EXPOSED_NO_ESTIMATE_POP RATE_PER_10K EXPOSED_PCT_STATE
                  QUALIFYING_BEDS VINTAGE_RATING VINTAGE_LICENCE
       Beds are attributed to an Operational Area in proportion to each qualifying site's catchment
       population. ⚠ CAP RATE_PER_10K for display and label it "a chosen comparison, not a standard";
       never order by it (PHP-25 — Modoc reads 141.02).
   C7. `ed-sites`: one row per (site x RULE) = 332 x 4 = 1,328 points.
         columns: SITE_UID FACILITY_NAME OSHPD_ID ER_LEVEL BEDS QUALIFIES SPC1_COUNT DISQ_REASON
                  CATCHMENT_POP OA_NAME RULE
   C8. `oa-tracts`: one row per (tract x RULE) = 9,109 x 4 = 36,436 rows, NON-SPATIAL (a table lane).
         columns: TRACT_UID FIPS OA_NAME POP SVI SVI_LABEL NOVEH UNINSUR AGE65 NEAR_SITE EXPOSED RULE
   C9. ASSERT the headline before writing anything: 4,430,506 exposed of 39,356,104 = 11.26 %,
       35 of 332 sites, 22 of 58 areas, 10,100 of 72,826 beds, 48.09 % of the exposed in a
       top-quartile-SVI tract, 8 tracts / 9,217 people with no estimate. If any of these moves,
       the source moved — re-run §4 before shipping, do not adjust the assertion.

D. /create-map — layers.json, EPSG:4326, keyless OSM-derived basemap (vt-gray; the theme owns the pair).
   Operational layers in draw order: oa-frame (outline) · oa-board (choropleth) · ambulance (context)
   · heliports (context) · ed-sites (on top). initialState.viewpoint framed on California.

E. /symbology — genuine ESRI drawingInfo on verified/derived fields only, palette from §2.4,
   polygon fills at alpha 40/255 with a full-opacity outline.
   oa-board  : classBreaks on EXPOSED_PCT — 0 clear #2e9e63 · >0-50 break #d97706 ·
               >50 break-severe #c0392b; and a FOURTH class drawn as a DIAGONAL HATCH in #8894a0
               for "no estimate", never as a shade of the ramp and never blank.
   ed-sites  : uniqueValue on QUALIFIES — 1 -> esriSMSCircle #1a8f9e; 0 -> esriSMSSquare #c0392b,
               sized on CATCHMENT_POP. ⚠ Do NOT use esriSMSPath custom markers.
   heliports : esriSMSCross #8894a0, small, labelled "context".
   ambulance : esriSMSX #8894a0, small, labelled "context — base of operations only".
   ⚠ No data colour is used as text anywhere (§2.4 rule 1).

F. /popup — genuine ESRI popupInfo, and every one of them carries its limits.
   oa-board popup : Operational Area · "X of Y people behind a disqualified site (Z%)" ·
                    high-SVI count · no-estimate count IN WORDS · qualifying beds/10k WITH the
                    "a chosen comparison, not a standard" caption · rating vintage 2021-12-29 ·
                    licence vintage 2026-08-24 · "a screen, not a determination".
   ed-sites popup : FACILITY_NAME · ER_LEVEL · BEDS (or "beds not published") · SPC1_COUNT ·
                    DISQ_REASON · CATCHMENT_POP · rating vintage.
   heliports popup: FACILITY · CITY · COUNTY (or "county not recorded" for the blank — PHP-10) ·
                    AGL_FT rendered "N ft AGL (ground pad or not recorded)" when 0 (PHP-11) ·
                    the data-plate link ONLY where the URL is https (6 of 170 — PHP-12) ·
                    "not linked to a hospital record — no key exists between the two registers"
                    (PHP-14).
   ambulance popup: NAME · ADDRESS · "base of operations only — no units, no staffing, no response
                    zones; no response time is computed from this layer".
   ⚠ Never render a suppressed or unmodelled value as 0 — the string is "no estimate" or
     "suppressed", in the popup and in the export.

G. /panel + widgets — the board, exactly as the §2.3 AppLayout.
   KPI strip (5, big tabular numerals): people behind a disqualified site (with %) · sites
   disqualified (of 332) · Operational Areas exposed (of 58) · licensed beds removed (of 72,826) ·
   exposed in a top-quartile-SVI tract % (with the no-estimate count on its face).
   Bind every one with dataSource {layerId, where} + props.stat so they recompute on the scenario
   filter with NO connections. ⚠ Assert in a test that dataSource.where STACKS with the
   store.setDefinition the scenario filter writes — if it replaces instead of stacking, move the
   rule into the where and the scenario into props.
   Gauges (2): statewide exposure % (thresholds 5/15) · qualifying beds/10k (thresholds 8/16,
   invertColors) with its permanent "a chosen comparison, not a standard" label.
   Tables (3): oa-list (the break-first list, virtualized, the signature list) · site-rail ·
   the bottom tab stack (Areas / Disqualified sites / Tracts behind the break / Assumptions).
   Chart (1): a BAR chart of areas by exposure share. ⚠ NOT a cumulative curve of population
   against a measure, and NOT a draggable rule on a distribution (§0.3).
   feature-info (1) · data-actions (1) · sparkline (1, the statewide weekly series).
   Wire `print` (Phase 7, shipped) to render the Assumptions & provenance tab as the scenario
   read-out. ⚠ It is a planning read-out — assumptions, ordering, sites, denominators, vintages,
   limits — and it is NOT laid out as a narrative evidence document (§0.3).

H. Connections — author all 17 from §2.6, in that order, and verify each one fires.
   ⚠ Do not wire button/menu -> buttonClick anywhere: the emitter is not shipped, and a connection
     that never fires is worse than none.
   ⚠ Wire the release: a second click on a break-first row clears the map highlight, closes the
     popup, returns the site rail to the full disqualified set and empties the detail panel.

I. Honesty pass — the surfaces the category requires, checked one by one.
   - notice bar (persistent, not the status line) carrying: pre-incident scenario screen · not
     situational awareness · not a certification · licensed and rated is not staffed and open ·
     rating vintage 2021-12-29 · licence register 2026-08-24.
   - every filtered count keeps its denominator ("22 of 58", "n in view of N").
   - every cap says "+N more · capped, not complete".
   - every active filter is a labelled chip with an x, plus Clear all.
   - suppressed / unmodelled -> the words "suppressed" / "no estimate", on screen AND in every CSV,
     GeoJSON and printed export. Never a blank, never a 0.
   - the empty lanes are NAMED containers, not absences: the alternate-care-site lane with its
     citation and the reason it was refused (PHP-15); the county surveillance slot with CalSyS /
     ESSENCE named as what fills it (PHP-18/19).
   - keyboard: L layers · B basemap · G legend · F fit · Esc unwinds ONE thing at a time (popup → drawer → app).
   - a deep link round-trips the scenario (connection 6).
```

---

## 6. Verify the app

Three suites plus a drive-through. **Every number below is asserted against §4, not against the app.**

### 6.1 · Data suite — the sources still say what §4 says

| # | Assertion | Expected | Trap it guards |
|---|---|---|---|
| 1 | `Current_Healthcare_Facility_Listing` `where 1=1` | `10961` | — |
| 2 | `where LICENSE_CATEGORY_DESC='General Acute Care Hospital'` | `458` | — |
| 3 | `where ER_SERVICE_LEVEL_DESC<>'Not Applicable'` | `458`, and every one a GACH | **PHP-3** |
| 4 | Open ED-capable rows | `332` (293 + 9 + 30) | **PHP-3** |
| 5 | Σ `TOTAL_NUMBER_BEDS` over the 332 | `72826` | **PHP-4** |
| 6 | `where TOTAL_NUMBER_BEDS=0` | `0` — a null is not a zero | **PHP-4** |
| 7 | `SPC_Buildings` `where 1=1` | `43`, Σ `SPC1_Count` = `100`, one distinct rating | **PHP-8** |
| 8 | `SPC_Buildings` `lastEditDate` | `2021-12-29` — **fails the suite if it moves**, because the notice bar prints it | **PHP-6** |
| 9 | The rating join, cast to string both sides | `40` of 43 join; the 3 unjoined are exactly `10180`, `11792`, `12024` | **PHP-5, PHP-7** |
| 10 | `CA_SVI_2022_tract` `where 1=1` / Σ `E_TOTPOP` | `9109` / `39356104` | — |
| 11 | `where RPL_THEMES IS NULL` / `= -999` | `0` / `68`, holding `99070` people | **PHP-16** |
| 12 | `returnCentroid=true&outSR=4326` returns a lon/lat, not a Mercator pair | `x` in `[-125,-114]` | **PHP-17** |
| 13 | `Hospital_Heliports` `where 1=1` / `FAACODE=' '` / `COUNTY=' '` / `AGL_FT=0` | `170` / `44` / `1` / `71` | **PHP-10, PHP-11** |
| 14 | `URL LIKE 'http:%'` | `164` — the app links only the 6 https ones | **PHP-12** |
| 15 | `AmbulanceServices/0` errors and `/1` returns `209` | both | **PHP-22** |
| 16 | `CA_Counties/FeatureServer` layers | `[(15,'tl_2020_06_county20')]` | **PHP-22** |
| 17 | `CA_Counties/15` carries `NAME20`='Yuba' **and** `NAMELSAD20`='Yuba County` on one row | true | **PHP-21** |
| 18 | Facility spine `where COUNTY_NAME='Trinity County'` | `0` — proves the collision is live | **PHP-21** |
| 19 | NSSP: CA rows `11977`; CA rows with a value `203`; CA `county<>'All'` with a value | `0` | **PHP-18** |
| 20 | NSSP: Texas `county<>'All'` with a value | `> 0` — proves it is a CA posture, not a dataset limit | **PHP-18** |
| 21 | Every bound layer's `objectIdFieldName` | `null` on all seven; OID read from `esriFieldTypeOID` | **PHP-1** |
| 22 | Every bound layer answers a GET with an `Origin` header | 200 with an ACAO | **PHP-27** |
| 23 | A response body that does not start with `{`/`[` is retried, not parsed | the guard fires | **PHP-20** |

### 6.2 · Arithmetic suite — the board reproduces §4 exactly

| # | Assertion | Expected |
|---|---|---|
| 24 | Exposed population, seismic rule | `4430506` |
| 25 | Exposed share | `11.26 %` of `39356104` |
| 26 | Disqualified ED-capable sites | `35` of `332` |
| 27 | Licensed beds removed | `10100` of `72826` |
| 28 | Operational Areas with any exposure | `22` of `58` |
| 29 | Break-first order, first five | Yuba `91.78` · Sutter `83.16` · Imperial `72.99` · Trinity `70.60` · Inyo `70.38` |
| 30 | Exposed in a top-quartile-SVI tract | `2130734` = `48.09 %` of the exposed |
| 31 | Exposed with **no** SVI estimate | `8` tracts, `9217` people — rendered "no estimate", **never 0** |
| 32 | Statewide qualifying rate, seismic + conventional | `15.94` beds / 10,000 |
| 33 | The full 12-cell scenario matrix | matches §4 probe 12, cell for cell |
| 34 | Every tract is assigned exactly once under every rule | `9109 × 4` assignments, no orphans |
| 35 | **The join asserts itself.** Deliberately break the county-name normalisation and confirm the suite **fails** | a silent zero-join must not be able to ship dressed as "no estimate" |

### 6.3 · Honesty suite — the category's rules are testable, so they are tested

| # | Assertion |
|---|---|
| 36 | No screen, popup, table column, CSV, GeoJSON or printed export contains a **travel time** or a **distance**. Grep the built output for `min`, `minutes`, `km`, `mi`, `drive` in a value position — zero hits |
| 37 | Every screen and every export carries the **not-a-certification** line and the **not-situational-awareness** line |
| 38 | A suppressed or unmodelled cell renders the **word** "suppressed" / "no estimate" in the UI **and** in every export. Zero occurrences of a bare `0` standing for an absent value |
| 39 | The "no estimate" class is a **hatch**, not a shade of the ramp, in the map, the legend and the print |
| 40 | No data colour is used as text anywhere; every status word resolves to a role token measuring ≥ 4.5:1 in the active mode |
| 41 | Contrast: all eight roles ≥ 4.5:1 against both panel and app backgrounds, **in both modes**, measured in the test, not eyeballed |
| 42 | The app issues **zero** external network requests at run time (all seven sources served from the build cache) |
| 43 | The app issues **zero** write requests. `applyEdits` appears nowhere in the bundle |
| 44 | The bundle contains **no** `lang-switch`, **no** I18nProvider locale other than English, **no** `dir="rtl"`, and no bilingual field alias, popup label, legend label or export header |
| 45 | No layer, popup or export exposes a person-level row. The finest grain anywhere is a census tract |
| 46 | Every cap renders "+N more · capped, not complete"; no list truncates silently |
| 47 | The alternate-care-site lane and the county surveillance slot render as **named empty containers with their citation**, not as absences |
| 48 | Grep for the reserved devices: no draggable rule on a distribution · no cumulative population-against-a-measure curve · no before/after or who-moves comparison · no remove-a-facility control · no incident rail · no freshness dot or cadence label · no auto-rotation or `autoPlay` · no two-count divergence pane |

### 6.4 · Drive it in a browser — the loop, in order

1. Load. **The splash says the app is a scenario screen, not a status board.** Dismiss it.
2. The KPI strip reads **4,430,506 · 35 of 332 · 22 of 58 · 10,100 of 72,826 · 48.1 %** and the notice bar
   carries both vintages.
3. Click **Yuba County** at the top of the break-first list. The map flies to Yuba, **Adventist Health and
   Rideout flashes**, the site column names it — 221 licensed beds, 1 SPC-1 building, 157,402 people
   nearest to it — and the detail panel opens Yuba's record with both denominators.
4. Click the row again. **Everything releases**: highlight gone, popup closed, site column back to all 35,
   detail panel back to its empty text.
5. Switch the rule to **Standby out**. The strip, the gauges, the map, the list and the chart all recompute;
   the statewide qualifying rate moves to **18.13 / 10,000** and **45 of 58** areas fall below it.
6. Switch the posture to **Contingency +30 %**. Qualifying beds move from **62,726 to 81,544**; the exposure
   figure does **not** move, because a posture scales supply and not the rating.
7. Switch the rule to **Comprehensive only**. The board labels itself **"9 sites statewide — a stress test,
   not a plan."**
8. Pan the map. The "Operational Areas exposed" card reports **n in view of N**, never a bare count.
9. Open the **Tracts behind the break** tab. Find a row whose vulnerability reads **"no estimate"** — it
   does not read `0`, and it is one of eight.
10. Read the **surveillance slot**: the county line says **"no estimate published for any California
    county"**, the statewide line says **0.43 %, week ending 2026-08-15, Increasing**, and the note names
    CalSyS / ESSENCE.
11. Export the areas table to CSV. The suppression words, both vintages, the straight-line note and the
    not-a-certification line are all in the file.
12. Toggle the theme to dark. Every role still clears 4.5:1, the data colours are unchanged, and the
    basemap swaps to its pair.
13. Copy the URL, open it in a new tab. **The same scenario comes back.**

### 6.5 · The gate

**Ship only if all of §6.1–§6.3 pass and the §6.4 walk-through runs end to end without a caveat being
spoken aloud rather than displayed.** If a caveat has to be explained, it is not on the screen, and on this
board that is a defect and not a style note.

---

## 7. Harvest gaps into `strata/docs/troubleshooting.md`

Nine findings from this build belong in the shared trap catalogue. Each is written there against the
current core, not restated here.

| # | Finding | Where it goes |
|---|---|---|
| 1 | **A single space is not a null.** `IS NOT NULL` reported 170 of 170 populated on three heliport fields while 44 held `' '`. The house rule "check field population before binding" must become "check `IS NOT NULL` **and** `= ' '` **and** `= ''`" | reading traps — field population |
| 2 | **`returnCentroid` works on layers that do not advertise it, and honours the layer SR, not yours.** `supportsReturnGeometryCentroid` was `null`; the parameter worked and returned Web Mercator. Add to the geometry section, with the `outSR` rule | reading traps — geometry |
| 3 | **A plain-text error body with an HTTP 200.** `The service is unavailable.` from an ArcGIS Online organisation, with no JSON envelope. Every fetch helper should sniff the first character before parsing | reading traps — transport |
| 4 | **Two vintages of one dataset, and only the stale one is machine-readable.** The pattern — an ArcGIS republication frozen years behind an open CSV whose host 403s every machine fetch — is not specific to this dataset and will recur. Record the shape and the honest response (bind the readable one, print its vintage, document the browser-download refresh path) | publishing/consuming traps — vintage |
| 5 | **A key that exists on 14 % of rows.** `PERM_ID` is present on 1,562 of 10,961 and mistyped across the two layers that share it. Generalise: before a join, count the key's population on **both** sides and assert the expected overlap | reading traps — joins |
| 6 | **A register that outlives its rows.** Three of 43 rated facilities had left the licence register; one survives by name with a null key and a `Suspense` status. Inner join drops silently, outer join invents. Record the three-way outcome (joined / delicensed / phantom) as the pattern | reading traps — joins |
| 7 | **A national feed that is empty for one state.** 11,774 of 11,977 California rows read `Data Unavailable` while Texas published 49,735 values on the same day. A coverage check must be **per reporting unit**, never per dataset, and a blank map must be proven to be *absence* before it is drawn | reading traps — coverage |
| 8 | **A layer where 96 % of rows carry no attributes and share one coordinate.** The disqualification test that caught it — count rows where the *primary* attribute is null, and count distinct geometries — belongs beside the existing "count that disagrees with its ids" test | reading traps — disqualification |
| 9 | **The measured-but-not-rendered pattern.** §4 measured a real reallocation (4.1 → 8.6 km) that the design is not permitted to show. Recording a measurement *and its deliberate omission* is the honest form, and the docs should name it so the next build does not read the silence as an oversight | design/honesty guidance |

**One product gap, harvested for the registry rather than the docs.** The header scenario control wants a
**discrete option-set selector** (§2.8's `segmented`) and the shipped stand-in is the `filter` query
builder. A segmented control emitting `categorySelect` would serve every ops-command board in the library,
not just this one. Proposed under §10.3 with `filter` as the named day-1 fallback, so this app ships either
way.

**Two capability gaps noted, not worked around.** `button` / `menu` → `buttonClick` emitters are not yet
shipped, which is why no button on this board is wired; and `animateOptions.exit` is declared but not
wired, which this design does not need.

---

## 8. Sources

**Data — bound, and probed in §4 of this file**

| Source | Publisher | Endpoint |
|---|---|---|
| Current Healthcare Facility Listing (10,961) | California Department of Health Care Access and Information | `https://services5.arcgis.com/fMBfBrOnc6OOzh7V/arcgis/rest/services/Current_Healthcare_Facility_Listing/FeatureServer/0` |
| SPC Buildings (43 facilities, 100 SPC-1 buildings) | HCAI, Facilities Development Division | `https://services5.arcgis.com/fMBfBrOnc6OOzh7V/arcgis/rest/services/SPC_Buildings/FeatureServer/0` |
| Social Vulnerability Index 2022, California tracts (9,109) | Cal OES, republishing CDC/ATSDR | `https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/CA_SVI_2022_tract/FeatureServer/0` |
| California Counties (58) | HCAI, republishing US Census TIGER 2020 | `https://services5.arcgis.com/fMBfBrOnc6OOzh7V/arcgis/rest/services/CA_Counties/FeatureServer/15` |
| Hospital Heliports (170) | Caltrans, Division of Aeronautics | `https://caltrans-gis.dot.ca.gov/arcgis/rest/services/CHaviation/Hospital_Heliports/FeatureServer/0` |
| Ambulance Services (209) | Cal OES, from USGS structures | `https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/AmbulanceServices/FeatureServer/1` |
| NSSP ED Visit Trajectories | US CDC, National Syndromic Surveillance Program | `https://data.cdc.gov/resource/rdmq-nq56.json` |

**Data — probed and refused, with the reason in §3.2 and the literal output in §4**

| Source | Publisher | Endpoint | Refusal |
|---|---|---|---|
| Seismic Ratings and Collapse Probabilities of California Hospitals (CSV, CC-BY, refreshed 2026-08-12) | HCAI | `https://data.chhs.ca.gov/dataset/seismic-ratings-and-collapse-probabilities-of-california-hospitals` | **403** to every machine fetch; package metadata read from the state mirror at `https://lab.data.ca.gov/dataset/seismic-ratings-and-collapse-probabilities-of-california-hospitals` |
| COVID-19 Medical Surge Facilities ESF-8 (955) | Cal OES | `https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/COVID19_Medical_Surge_Facilities_ESF8/FeatureServer/0` | **Disqualified** — 919 attribute-less rows on one coordinate, 2021 vintage |
| NSSP ESSENCE | US CDC / state health departments | `https://essence.syndromicsurveillance.org/nssp_essence/api/…` | **401**, zero-byte body — credentialed, and the buyer holds the credential |
| CalSyS programme page | California Department of Public Health | `https://www.cdph.ca.gov/Programs/CID/DCDC/Pages/CalSyS.aspx` | **TLS certificate verification failure** to a machine fetch |

**Rules, standards and doctrine — read, cited in §1.B**

| Instrument | Where it was read |
|---|---|
| 42 CFR § 482.15 — CMS Condition of Participation: Emergency Preparedness | `https://www.law.cornell.edu/cfr/text/42/482.15` (`ecfr.gov` redirected to an unblock gateway) |
| California Health & Safety Code § 1797.153 — the MHOAC Program | `https://codes.findlaw.com/ca/health-and-safety-code/hsc-sect-1797-153/` |
| 22 CCR § 70411 — Basic emergency medical service, physician on duty | `https://www.law.cornell.edu/regulations/california/…` |
| Alfred E. Alquist Hospital Facilities Seismic Safety Act as amended by SB 1953 (1994), H&SC §§ 130000–130070 — SPC/NPC ratings, 1 January 2030 operability deadline | HCAI's own dataset description (via the state mirror) and `https://www.structuremag.org/article/seismic-safety-in-california-hospitals/`; **`hcai.ca.gov`'s seismic pages return 403 to a machine fetch** |
| ESF #8 — Public Health and Medical Services; Cal OES State Emergency Plan ESF-8 Annex; CDPH/EMSA Public Health and Medical Emergency Operations Manual | named in §1.B; the app prints **ESF-8 and § 1797.153**, and treats NIMS as the coordination doctrine it sits inside rather than a rule it scores against |
| ASPR *Health Care Preparedness and Response Capabilities* (2016), **Capability 4 — Medical Surge** | catalogue record `https://asprtracie.hhs.gov/technical-resources/resource/4271` (the PDF 404'd on its redirect host) |

**Benchmarks — opened and read, cited in §1.A**

| Benchmark | Where |
|---|---|
| Juvare EMResource / BedSync — the live-status incumbent | `https://www.juvare.com/emresource/`, `https://www.juvare.com/bedsync/` |
| ASPR TRACIE — Healthcare Coalition Surge Estimator Tool (2019, `.xlsm`) | `https://asprtracie.hhs.gov/technical-resources/resource/7159` |
| PACER "Surge" — Hospital Surge Capacity web simulation (Toerper, Kelen, Sauer et al., 2017) | `https://asprtracie.hhs.gov/technical-resources/resource/6377` |
| HHS emPOWER Map — electricity-dependent DME, ZIP level, monthly | `https://empowerprogram.hhs.gov/about-empowermap.html` |
| HCAI "Hospital Earthquake Safety: Then and Now" — the publisher's own atlas | `https://hcai.ca.gov/visualizations/facility-earthquake-safety-progress/` |
| Esri health preparedness focus area | `https://www.esri.com/en-us/industries/health/focus-areas/health-preparedness` |
| FEMA RAPT | `https://www.fema.gov/emergency-managers/practitioners/resilience-analysis-and-planning-tool` — **403 to a machine fetch, twice; nothing is claimed from it** |

**Attribution line, printed in the footer and in every export**

> California Department of Health Care Access and Information (HCAI) · California Governor's Office of
> Emergency Services (Cal OES) · California Department of Transportation (Caltrans) · US Centers for Disease
> Control and Prevention / Agency for Toxic Substances and Disease Registry (CDC/ATSDR Social Vulnerability
> Index 2022) · US Centers for Disease Control and Prevention (National Syndromic Surveillance Program) ·
> US Census Bureau · OpenStreetMap contributors · ESA WorldCover 2021 · VersaTiles — **no warranty; screening use only.**


> **Basemap set — superseded 2026-09-01.** Every reference above to a CARTO raster basemap has been
> rewritten to the keyless **OpenFreeMap** vector pair. CARTO's raster CDN is no longer keyless: it
> answers HTTP 200 with real map content and composites *"API KEY REQUIRED · carto.com/basemaps/apikey"*
> across every tile, so a guard checking status code, host or the absence of a `key=` parameter passes
> while the map is visibly branded. `tile.openstreetmap.org` fails the same way with a fixed
> *"418 · Access blocked"* image. Only a screenshot caught either. The pair is now
> `tiles.openfreemap.org/styles/{positron,dark}` — keyless end to end, style JSON, vector tiles,
> glyphs and sprite alike — with Versatiles Eclipse, OpenFreeMap Liberty and OpenTopoMap offered
> alongside. A vector basemap is authored as a genuine ESRI `VectorTileLayer` with a `styleUrl`;
> only the raster entry keeps `templateUrl` and its `{level}/{col}/{row}` tokens. The suites assert
> **behaviour**, not the URL: two different tiles must differ in bytes, and a style must parse with
> every host it delegates to keyless too. See `strata/docs/troubleshooting.md` §5.

> **Basemap set and map controls — superseded 2026-10-13.** OpenFreeMap is removed from the catalog (and
> deny-listed); the pair above is now the catalog's faint-shading pair `vt-gray` / `vt-gray-dark`
> (VersaTiles GL — style, tiles, glyphs and sprite on `tiles.versatiles.org`, `commercial-ok`). The map
> widget's legacy `controls` flags are now `mapControls`: the standard cluster, one resizable drawer at a
> time (edge grip, drag or arrow keys, 260–520 px), and Esc closes one layer per press — an open popup first,
> then the drawer, then the app's own steps. Since map-controls 1.0.3 the library stacks a popup above an open
> drawer (drawer 40 < popup 42 < cluster 43; the splash at 50), so the app carries no popup z-index of its own. The recipe keeps `scale: true`; the shipped app has never rendered a scale bar.
