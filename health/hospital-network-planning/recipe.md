# Recipe — Hospital Network Planning (Health & Community)

> **State: RESEARCHED — buildable.** §§1–5 are complete, every endpoint is probed and §4 carries its
> **literal output**, so `/recipe` will run this file (`recipes/README.md`, "Three states, and only one is
> buildable"). §2 was written 2026-08-26; §§3–4 were probed the same day.

**Template:** **`ranked-list` — Ranked List (Countdown).** **BINDING** — it is the look-alike this sector
spends its second and last budget slot on, and its accent is what earns it: **rank numerals and the
pin-to-compare tray**. Rank panel at most one third of the width beside the map; candidates symbolized
**#1..N** with a selection halo; `rowSelect` ⇄ `featureSelect`. **The rank ORDER is the app.** The template
is written out in full in §2.0 — a builder never has to look the id up anywhere.

**Published brief**, as published on the solutions site:

> **Hospital Network Planning** · Status: **Soon**
> "Where to add capacity across a private hospital group"
> Standard: **Network planning practice**

*The application ships **English only** — one language, LTR throughout, no language switcher and no
bilingual labels. §2.8 records that as a decision rather than an omission.*

---

## 0. Purpose — **RULED 2026-08-23**

> **Across this group's estate, where does the next unit of capacity return the most — and how much of that
> return is taken from our own sites?**

> **⚠ THIS SOLUTION ABSORBED A SIBLING.** The clinic-and-pharmacy siting solution was **merged into this
> one**. Its new number — *cannibalisation*, the share of a candidate's demand
> already served by the operator's own nearest site — **is this app's *internal transfer* computed at a
> smaller radius**, and scale alone is not a product axis. This app therefore absorbs the **candidate-address
> read as a mode** of its ranking: a candidate may be a proposed unit at an existing site **or** a new
> address. There is no sibling left to defer to on siting.

**The decision it drives.** **Capital allocation across a portfolio**, read at a board's capital committee.
Not "is this site busy" (that is the facility ledger) and not a lease signature in isolation — the output is
a **ranked investment case with the internal trade-off named**.

**The buyer of record — RULED: PRIVATE.** A hospital-group strategy lead or CFO. The published brief says
"private hospital group" explicitly, which settles the buyer question this category usually has to argue.

**The unit of answer — RULED.** A **ranked slate of candidate additions**, each decomposed. **Not** a
per-facility dossier, and **not** a population count against a threshold.

**The number that is new.** The **internal trade-off**: how much of a proposed unit's demand is
*transferred* from the group's own sites rather than won from a competitor. Market-analytics vendors size
the market; they are weaker at telling an operator what it takes from itself.

**Why it survives against the facility ledger.** Same denominator, different verb —
**rank a slate** versus **profile one site**, an investment case versus a dossier, a capital committee
versus a service-planning desk. *The losing option, named: one "capacity" product covering both.*

**The data ruling that must shape §1, not §2.** The **estate** lane is the
customer's, and in the template it is **synthetic under all four conditions**: seeded · derived from
published facility-type and bed aggregates, never from geometry · filtered to hospital-type facilities so a
unit cannot attach to a clinic · **labelled on screen as generated** wherever it appears, and never mixed
into a measured figure. The **rent / footfall / payback** lanes inherited from the merged sibling are
different: a rent is a *place-specific* value, so generating one would be derivation from geometry, which
the conditions forbid. **Those lanes render EMPTY with their citation, and the ranking is computed on
modelled demand and internal transfer only — never on a money figure.** A siting app that quietly invents
a rent is the worst failure mode available here.

**One obligation this recipe carries first in the category.** It is the first solution here obliged to
**name a self-hosted routing engine and where it runs** — a public router receiving the customer's
geography is a security finding, not a rate-limit inconvenience.

---

## 0.1 Sibling devices this app may not reuse — **RULED 2026-08-23**

| Sibling | The device it owns | What that forbids here |
|---|---|---|
| **A shipped sibling in this category** | the draggable **coverage curve** (a cumulative population distribution with the governing rule drawn on it and moved by hand), the **"who's outside" cohort list**, the **closure page** (remove a facility, read before / after / who moves), the **hearing packet** (a printable evidence document generated from live state), **population-anchored origins** | none of these may be reused, in any skin, at any scale. No draggable threshold on a distribution · no "how many people are beyond X" curve · no named cohort-of-the-excluded as the signature list · no re-answering "what does closing this unit do to the drive" · no hearing-style evidence packet as the centrepiece |
| the **facility ledger** | one facility's licensed capability, utilisation and observed catchment, as a two-sided record | **this app never opens a per-facility capability/utilisation profile as its protagonist.** It consumes those figures as inputs to a card |
| the **designation register** | the designation, its score decomposition and its expiry | do not render designation polygons as the primary layer |
| the **equity overlay** | brushing outcome × vulnerability | do not use a chart rail as the navigation |

**The reserved device that bites hardest here: the closure page.** A shipped sibling owns *what does
removing this site do*. **This app's counterfactual is an ADDITION, never a removal** — no close-a-site
mode, no remove-from-estate what-if.

---

## 0.2 Data — the lanes, and their status after §4

*Every feed below was probed on 2026-08-26 and its **literal output is in §4 of this file**. The verified
feeds are also recorded in `.private/data_sources/data_sources_ca.md` and
`.private/data_sources/data_sources_national.md`. **§3 is the authority; this table is the one-screen
summary.***

| Lane | Source | Status |
|---|---|---|
| The group's own estate | the customer's own facility register | **proprietary.** Upload-only in a deployment; **GENERATED under all four conditions** in the template, labelled on every screen |
| Competing supply | HCAI `Current_Healthcare_Facility_Listing` — **458 general acute care hospitals, 84,754 licensed beds** | `verified-live` §4/1 |
| **Statutory exposure — the new term** | HCAI `SPC_Buildings` — **43 facilities, 100 SPC-1 buildings** | `verified-live-**vintage-2021**` §4/2–3. **SPC-1 subset only; NPC absent** |
| The complete SPC + **NPC** + collapse-probability building file | HCAI, via the state open-data portal | ⛔ **403 from outside California — EMPTY with its citation** §4/13. The customer's own refresh path |
| Demand — population | HCAI `MSSA2024_Tract` — **9,106 tracts, 38,589,882 people** | `verified-live` §4/8 |
| Demand — need | CDC PLACES layer 3 — **9,070 CA tracts, every measure with its 95 % CI** | `verified-live` §4/9 |
| Case mix — the demand lens | CMS *Medicare Inpatient Hospitals by Provider and Service* — **13,302 CA rows, 272 CCNs, 410 DRGs** | `verified-live` §4/4–6 |
| The CCN ↔ facility bridge | CMS *Hospital Enrollments* — **553 CA rows** | `verified-live` §4/7 |
| Observed patient origin | CMS *Hospital Service Area* — **87.8 % of California withheld** | `verified-live` but **deliberately NOT bound** §4/14 |
| Frame — counties | HCAI `CA_Counties/FeatureServer/15` | `verified-live` §4/10 |
| Travel | self-hosted Valhalla 3.8.3 / OSRM 5.x on the Geofabrik CA extract (**1.23 GiB, 2026-08-26**) | `verified` §4/11. Community endpoints are **demo-only** |
| California's own per-facility utilisation | HCAI *Hospital Annual Utilization Report* | ⛔ **403 from outside California — EMPTY with its citation** §4/13 |
| Rent · footfall · payback · any money figure | — | **EMPTY with its citation.** May not be generated, and the ranking never touches one |

**The proprietary lane, stated honestly before any design.** A hospital group's estate, its case mix and
its financials are the customer's. In the template that lane is **generated under four conditions, all of
which must hold** — seeded · derived from **published aggregate figures, never from geometry** · filtered
to hospital-type facilities so a proposed unit cannot attach to a clinic · **labelled on screen as
generated** — and it is **never mixed into a figure that is measured**. The public layers supply the
competitive, demand and statutory context; the generated layer supplies only the estate.

**A recorded trap that matters here.** There is a widely-indexed California hospitals layer of
emergency-management lineage, roughly 2019 vintage and thin, that a search finds before the licence
register. **Binding it as the supply spine would look right and be wrong** — it carries no licence
category, no bed count and no emergency-service level. The supply spine is HCAI's licensed facility
register, and nothing else.

---

## 0.3 The boundaries this design is built inside

**Never patient-level data**, under any framing · **a suppressed cell says "suppressed"**, never renders
as zero · **a model-based estimate carries its interval**, and a geography the model does not cover reads
*"no estimate"*, never `0` · **a generated lane is labelled generated** wherever it appears and is never
mixed into a measured figure · **a geographic screen, never a certification** — a planning screen, not a
compliance determination and not a business case of record · **a travel-time claim names its routing
engine and where it runs**, or the ring is a **labelled straight-line buffer** on screen and in every
export, and every travel number says **"car assumed"** · **analytics only**, no write path, no queue, no
per-feature edit · **on-prem behind the perimeter** — no keyed provider and no outbound call the app
cannot make from inside a health organisation's network · **never truncate silently** · **English only**,
LTR throughout.

**These are restated as enforceable rules, one by one, in §2.9**, and each has an assertion in §6.

---

## 1. Study — **WRITTEN 2026-08-26 (Step 3a).**

*Business research first, design second. Everything below was read on the open web on 2026-08-26 and is
cited where it is claimed. Where a page did not resolve from this machine, that is recorded as a research
limit rather than papered over. §§2–8 follow, written and probed on the same day.*

---

### 1.a The one business question

> **Across this group's estate, where does the next unit of capacity return the most — and how much of
> that return is taken from our own sites?**

**The decision it drives.** **Capital allocation across a portfolio**, read at a board's capital committee:
a slate of proposed capacity additions, ordered, each with its return decomposed and its internal
trade-off named. It is not "is this site busy", and it is not a lease signature considered on its own. The
output is a **ranked investment case**, and the rank order is the artefact the meeting argues over.

**The unit of answer.** A **ranked slate of candidate additions**, each decomposed. A candidate is either a
**proposed unit at a site the group already runs** or a **new address** — the two are modes of the same
ranking, not two products. It is not a per-facility dossier and not a population count against a
threshold.

---

### 1.b The rules that decide it — named

A health app whose §1 cannot name the rule is a topic, not a product. Here the rule is unusual, and the
research turned up something that changes the shape of the answer: **in California, no rule gates the
decision to add capacity, and a hard rule gates the capacity that already exists.**

**What does *not* apply, and this matters.** California **repealed its Certificate of Need programme in
1987**, in the wave that followed the federal repeal of the CON mandate; by 1990 twelve states had done
the same, and as of the most recent state-by-state counts roughly 35 states and DC still operate some form
of CON while California does not ([Mercatus, *Certificate-of-Need Laws: How They Affect Healthcare Access,
Quality, and Cost*](https://www.mercatus.org/economic-insights/features/certificate-need-laws-how-they-affect-healthcare-access-quality-and-cost);
[Definitive Healthcare, *Why do some states still require certificates of
need*](https://www.definitivehc.com/blog/why-do-some-states-still-require-certificates-of-need)). So there
is **no need-determination hearing** to win in this market, and no published bed-need formula the app
could render as its governing rule. **An app that borrowed a CON-shaped device here would be modelling a
rule that does not exist in the jurisdiction whose data it can verify.**

**What does apply, in the order it bites:**

| # | The rule | What it obliges, and where it bites on this decision |
|---|---|---|
| 1 | **The Alquist Hospital Facilities Seismic Safety Act, as amended — Health & Safety Code §130060** | A hospital building used for **general acute care inpatient services after 1 January 2030** must meet the 2030 structural and nonstructural deadline requirements. Buildings assessed as collapse or life-safety risks must be **retrofitted, replaced, or converted to non-acute use** by the deadline. §130060 as it currently stands was last amended by **Stats. 2022, Ch. 28, §113 (SB 1380)**, effective 1 January 2023 ([Health & Safety Code §130060, leginfo](https://leginfo.legislature.ca.gov/faces/codes_displaySection.xhtml?lawCode=HSC&sectionNum=130060)) |
| 2 | **The SPC / NPC rating system administered by HCAI** | Every general acute care hospital building carries a **Structural Performance Category (SPC 1–5)** and a **Nonstructural Performance Category (NPC)**. SPC 1 is a building that may be at risk of collapse in a strong earthquake; SPC 5 is one reasonably capable of providing services after one. **2030-compliant SPC ratings are 3, 4, 4D or 5; the 2030-compliant NPC rating is NPC 5.** Everything else must leave general acute care service on 1 January 2030 |
| 3 | **AB 869 (2023–24), Chapter 801, chaptered 28 September 2024** | Authorises HCAI to **delay the 2030 deadline by up to three years (to 1 Jan 2033)**, plus a further discretionary two years to a **maximum of 1 January 2035**, for a defined eligible set — Distressed Hospital Loan Program recipients, small hospitals (50 beds or fewer), rural, critical access and health care district hospitals, with exceptions for integrated systems holding multiple facilities. It amends **HSC §130065** and adds **§§130065.1, 130065.15, 130078.5, 130078.6**. NPC-5 evaluation report due **1 Jan 2025**; seismic compliance plan and delay application due **1 January 2026** — a date that has now passed. **§130065.15 requires HCAI to annually post the list of hospitals granted a delay**, with name, location and projected compliance date ([AB 869 bill text, leginfo](https://leginfo.legislature.ca.gov/faces/billNavClient.xhtml?bill_id=202320240AB869)) |
| 4 | **AB 1882 (2021–22) — annual services reporting and public notice** | Requires the owner of a general acute care hospital to demolish, replace, convert to non-acute use or seismically retrofit non-compliant buildings by 1 Jan 2030, and requires an **annual status report, per building, of its SPC rating, its NPC rating and the services provided in that building**, submitted to HCAI **between 1 November and 1 December each year**. Non-compliant buildings have carried **public notices in lobbies and waiting areas since 1 January 2024** ([AB 1882 bill text, leginfo](https://leginfo.legislature.ca.gov/faces/billTextClient.xhtml?bill_id=202120220AB1882); [California Hospital Association, *HCAI Releases Revised Guidance on AB 1882 Signage and Reporting Requirements*](https://calhospital.org/hcai-releases-revised-guidance-on-ab-1882-signage-and-reporting-requirements/)) |
| 5 | **22 CCR §70105 — change of licensed bed capacity** | An **increase or decrease in a general acute care hospital's licensed bed capacity requires a verified application** to the California Department of Public Health, Licensing & Certification. Adding beds is a licensure act, not a market act ([22 CCR §70105, Justia](https://regulations.justia.com/states/california/title-22/division-5/chapter-1/article-2/section-70105); [22 CCR §71105, Cornell LII](https://www.law.cornell.edu/regulations/california/22-CCR-71105)) |
| 6 | **OHCA material change transaction notice — 22 CCR §97431 et seq.** | Effective **1 April 2024**. Where capacity is added by **acquisition, affiliation, joint venture or leaseback** rather than construction, the parties must notify the Office of Health Care Affordability **at least 90 days before closing**; OHCA responds within 45 days (60 if it opens a **Cost and Market Impact Review**), and a CMIR runs a further 90 days, extendable by 30. Thresholds include a **transaction value of \$25 million or more**, or a transaction increasing annual revenue by **\$10 million or 20% of California-derived revenue**. **AB 1415 extended the notice duty to private equity groups, hedge funds and MSOs from 1 January 2026**, with implementing regulations proposed 15 May 2026 ([Goodwin, *State Healthcare Transaction Notification Laws — California*](https://www.goodwinlaw.com/en/resource/state-healthcare-transaction-notification-laws/california); [Mintz, *OHCA Releases Proposed Regulations Broadening Health Care Transaction Oversight in California*](https://www.mintz.com/insights-center/viewpoints/2146/2026-06-04-ohca-releases-proposed-regulations-broadening-health)) |

**The consequence for the product, stated once and load-bearing for the whole design.** Rules 1–4 mean
that in this market **a large part of "the next unit of capacity" is not growth — it is mandated
replacement on a published date.** The board is not choosing between expanding and standing still; it is
choosing between expanding and being smaller in 2030 than it is now. RAND's costing of the mandate put the
statewide compliance bill at **\$34–143 billion**, with an average retrofit at **more than \$92 million per
building**, found **34% of hospitals already in some form of financial distress** and warned that the
requirement itself may lead to reduced hospital capacity, reduction of service lines, or outright closure
([RAND, *Updating the Costs of Compliance for California's Hospital Seismic Safety Standards*,
RR3059](https://www.rand.org/pubs/research_reports/RR3059.html) — read via the publisher's abstract and
press release; the report page itself returned HTTP 403 to a machine fetch from here, see §1.g). The
California Hospital Association states the deadline plainly: hospitals that fail to comply by 1 January
2030 "will be forced to close and patient care will cease", and notes that by mid-2026 all California
hospitals will have met the earlier **life-safety** standard — it is the **operational** 2030 standard that
is still open ([CHA, *2030 Seismic Requirements*](https://calhospital.org/issues/2030-seismic-requirements/)).

---

### 1.c The market that can be verified, and the mismatch — stated honestly

**The verified market is US-California, because that is where the health data is verifiable, not
necessarily where the buyer is.** HCAI's facility register, the seismic ratings, the AB 1882 services
report, CDPH licensure and the national demographic and prevalence layers filtered to California are all
published, addressable and checkable. That is why the build is Californian.

**And there is a second, sharper mismatch that the research forced, which must be recorded before the
design starts.** The rule that gives this app its new number is a **California statute with no analogue
anywhere else.** The frame ports — rank candidate additions, decompose the return, name what is taken from
your own estate — but the **2030 term does not**. In a CON state the equivalent gate is a
certificate-of-need determination against a published bed-need formula; in a non-US market it is that
jurisdiction's own licensing, building-code or seismic rule. **Any deployment outside California must name
its own rule in the same slot, or ship without that term.** This is a real portability risk, it is the
price of having a rule to name at all, and it is a design input rather than a disqualifier: the ranking and
the internal-transfer decomposition stand on their own, and the 2030 term is the third column that makes
the answer new *here*.

---

### 1.d PHI, decided here and not deferred to the design

**The honest reading of the question is that half of it cannot be measured from open data at all.** "How
much of that return is taken from our own sites" is, strictly, a **patient-flow question** — you would
answer it by following patients from where they live to where they are treated, before and after. That is
patient-level data, or a licensed claims product built on patient-level data. **Neither may enter this
template, under any framing — not de-identified, not sampled, not for a demo.** So the question is
reshaped now, in §1, to what an aggregate can honestly answer:

1. **Demand is estimated, never observed.** Population and age structure from published tract-level
   aggregates, need from model-based small-area prevalence. No person is ever a row.
2. **Transfer is modelled, never measured.** Estimated demand is allocated to sites by a **stated
   travel-based choice rule with its parameter written on the screen**. Every transfer figure is therefore
   a **modelled allocation**, labelled as such wherever it appears.
3. **The claim is restricted to match.** The app may say *"under this allocation rule, N% of this
   candidate's modelled demand is currently allocated to sites this group already operates."* It may
   **never** say *"N% of this candidate's patients would come from our own sites."* The second sentence is
   a claim about people, and the app has no standing to make it.
4. **Any published aggregate that suppresses a small cell renders "suppressed"**, on screen and in every
   export, never zero.

**Does the solution survive that reshape? Yes — and it survives for a specific reason worth stating.** The
decision is **comparative**. A ranked slate is defensible under a stated, uniform allocation rule even
though every absolute figure in it is modelled, because the rule applies identically to every candidate;
what the committee needs is the order and the shape of the decomposition, not a certified percentage. And
critically, **the term that makes this app new is not modelled at all.** A building's SPC and NPC rating,
its statutory 2030 fate, its posted AB 869 delay and the services it houses are **published facts about
buildings**, not inferences about patients. The newest column in the table is also the most measured one.
That is the strongest position this solution has, and it is why it survives a PHI boundary that would gut
a claims-based competitor.

---

### 1.e The buyer of record — **PRIVATE. Picked, not split.**

**A hospital-group strategy lead or CFO, reading a ranked slate at a capital committee.** The published
brief names the private buyer explicitly, which settles a question this category otherwise has to argue.

The app is built for that reader and no other. It does **not** also try to serve the public reader who
wants to know who is underserved — those are opposite readings of an identical map, and an app built for
both is built for neither. Two consequences follow, and both are design constraints:

- **The app must ingest the customer's own estate.** What kills a sale to this buyer is an app that can
  only read open data. The design owes a named upload path for the group's real facility register from the
  first sketch, not as an afterthought.
- **The demo cannot contain that estate.** The group's own facility register, its case mix and its
  financials are the customer's. In the template the estate lane is **generated under four conditions, all
  of which must hold** — seeded, derived from published facility-type and bed aggregates and never from
  geometry, filtered to hospital-type facilities so a proposed unit cannot attach to a clinic, and
  **labelled on screen as generated wherever it appears**, in the UI and in every export. It is never
  mixed into a figure that is measured.

**And the money lanes stay empty.** Rent, footfall and payback are the commercial-property variables a
siting product would normally carry. **They may not be generated**, because a rent is a *place-specific*
value and producing one would be derivation from geometry — the condition a generated lane may not break.
**They render EMPTY with their citation, and the ranking is computed on modelled demand, modelled internal
transfer and published statutory exposure only — never on a money figure.** A siting app that quietly
invents a rent is the worst failure available in this category, and this ranking is designed from §1 not to
need one.

---

### 1.f The competitive picture — page-verified, not assumed

**Verified by opening the page:**

| Product | What it actually is | What it can say | What it cannot say |
|---|---|---|---|
| **Sg2 / Vizient** | Advisory plus analytics, not a map tool. The Vizient service-line page is framed as "strategic advisory expertise, financial insight, and peer intelligence"; the growth engine is the **Impact of Change® forecast**, a ten-year demand projection over roughly 27,000 disease-and-procedure combinations. It projects outpatient surgical volumes **+18% by 2033 to 109.5M cases**, home care **+20%**, virtual at **28% of 1.67B E&M visits**, with case mix index **+5%** and average length of stay **+10%** since 2019, against roughly **30,000 beds closed 2019–2022** | The most authoritative **demand curve** in the market, by service line, out ten years | It is a forecast and an advisory relationship, **not a ranked slate of places**. Nothing on the pages read addresses site placement, and neither page uses the word cannibalisation ([Vizient, *Service line optimization*](https://www.vizient.com/what-we-do/strategic-growth/service-line-optimization); [Sg2 press release](https://www.sg2.com/press-releases/sg2-forecasts-continued-hospital-capacity-challenges-as-patient-acuity-rises)) |
| **Esri ArcGIS Business Analyst** | A **capability stack, not a solution app** — Esri's own health strategic-planning page lists ArcGIS Pro, Business Analyst, Indoors, Insights and demographic data, and names **no packaged solution template** for this problem | Genuine site selection: drive-time trade areas, Huff-model probabilistic allocation, and a **Measure Cannibalization** tool | The cannibalisation tool is **geometric overlap only** — its documentation states it "calculates the amount of overlap between two or more trade areas" and derives the result "by comparing the sizes of the market areas as well as the extent of the overlap." **No demand is allocated.** The Huff model does allocate, but it is a desktop analyst's workflow, not a committee-facing ranked artefact ([Esri, *Health-Care Strategic Planning*](https://www.esri.com/en-us/industries/health/focus-areas/strategic-planning); [*How Measure Cannibalization works*](https://desktop.arcgis.com/en/arcmap/10.3/tools/business-analyst-toolbox/how-measure-cannibalization-works.htm)) |
| **Caliper Maptitude for Health Care** | Desktop GIS with bundled health data at a price the smaller buyer can reach — **5,428 hospitals** with type, network and bed count where available, plus HRSA Primary Care Service Areas carrying 600+ ACS fields and 400+ HRSA fields | Territory building by drive time or distance, gap-spotting, hospital mapping | A **desktop mapping product with data attached**, not a decision artefact. No capacity ranking, no internal-transfer decomposition, and the bundled health data carries its own vintage problem ([Caliper, *Health Care Mapping with Maptitude*](https://www.caliper.com/maptitude/solutions/health-center-service-area-overlap-mapping-software.htm); [*Healthcare Data for Maptitude*](https://www.caliper.com/mapping-software-data/maptitude-healthcare-data.htm)) |
| **Placer.ai** | Foot-traffic location intelligence from aggregated mobile-device data, refreshed daily, with an explicit healthcare solution: site selection, market analysis, competitive benchmarking, audience targeting | Where people actually go, at visit level, near-real-time — the one thing on this list that is **observed rather than modelled** | It observes **visits to places**, not **capacity or licensure**. It carries no bed, no licence, no service line and no regulatory state; its own framing is expansion of "ambulatory footprints and clinics" ([Placer.ai, *Healthcare Location Intelligence*](https://www.placer.ai/solutions/healthcare)) |
| **Trella Health** | Claims-derived referral and post-acute growth platform — "100% Medicare Part A and B plus Medicare Advantage and Commercial claims", positioned around converting referrals to admissions | Referral relationships and patient transitions with real claims behind them | A **sales-and-referral workflow product**, built on licensed claims. It answers who refers to whom, not where to put a building ([Trella Health, *Discharge Solutions for Health Systems*](https://www.trellahealth.com/solutions/hospitals-and-health-systems/)) |
| **Definitive Healthcare** | Reference and firmographic data at scale — HospitalView (9K+ hospitals/IDNs), PhysicianView (3M+), plus an all-payor claims dataset and de-identified consumer audiences | The most complete **directory** of providers, facilities and affiliations in the market | Its own product listing describes market intelligence, targeting and go-to-market. **No site-selection or capacity-planning product appears** ([Definitive Healthcare](https://www.definitivehc.com/)) |
| **PolicyMap** | Indicator mapping on standard geographies — thousands of socio-economic datasets, used across government, non-profits, academia and health systems | Fast, credible **indicator-on-a-geography** reference | Indicator mapping, not capacity modelling. No site selection, no allocation ([PolicyMap](https://www.policymap.com/)) |
| **HCAI's own seismic dashboard** | The regulator publishes an interactive map of SPC-rated buildings — hover the ratings bars to locate each SPC category, hover the map markers to read the number of SPC-rated buildings at a facility, refreshed roughly every two weeks | **The authoritative picture of which buildings are rated what** | It maps **buildings against a rating**. It carries no demand, no catchment, no candidate and no rank. It tells an operator the state of its walls, not the consequence for its market ([HCAI, *Structural and Non-Structural Performance Categories*](https://hcai.ca.gov/facilities/building-safety/seismic-compliance-and-safety/seismic-performance-ratings/) — content read via search indexing; the URL itself returned HTTP 403 to a machine fetch, see §1.g) |

**Roster entries checked and found not to bite on this product**, recorded so the omission is deliberate.
HRSA's Data Warehouse map tools, the CDC PLACES and CDC/ATSDR SVI atlases, UDS Mapper / HealthLandscape,
County Health Rankings and the California Healthy Places Index are **public-buyer reference surfaces** —
they answer who is underserved, which is a different reading of the same map and a different product.
**Quest Analytics** is the network-adequacy certification layer for health plans and the incumbent for the
access question; it is not a capital-allocation tool, and this app never enters its ground. The
**2SFCA / E2SFCA literature** is the methodological spine for accessibility scoring rather than a
competitor — though its documented failure modes (uniform access inside a catchment, abrupt threshold
discontinuities, edge effects, catchment rules that transfer badly between dense and sparse geography) are
the failure modes of any allocation rule this app writes, including its own.

**Two findings the starting list did not have, both material:**

- **Stratasan, the closest thing to a direct competitor, has been absorbed twice.** Syntellis acquired it
  on **1 August 2022**; **Roper acquired Syntellis for a \$1.25 billion net purchase price in August 2023**
  and combined it with **Strata Decision Technology** ([Strata Decision Technology press
  release](https://www.stratadecision.com/press-release/syntellis-performance-solutions-completes-acquisition-stratasan);
  [*Strata & Syntellis Coming Together*](https://www.globenewswire.com/news-release/2023/08/08/2720852/0/en/Strata-Syntellis-Coming-Together-to-Accelerate-Innovation-and-Deliver-World-Class-Service.html)).
  The surviving line offers ZIP-level **Market Dominance Maps**, Market Opportunity Visualization and a
  concierge GIS analytics service — market share and demand visualisation, delivered partly as a service.
  **This is the incumbent to be measured against, and it competes on market share, not on regulatory
  capacity state.** *Positioning consequence, recorded and out of scope for the design:* the combined
  entity trades as **Strata Decision Technology**, and this product is built on a library called
  **Strata**. A name collision with the nearest incumbent in the exact same buyer's meeting is a
  go-to-market fact, not a design one, and it belongs to whoever owns naming.
- **Buxton no longer resolves as a healthcare site-selection benchmark.** Buxton acquired **Elevar**
  (2024) and **Audiense** (completed **12 March 2025**), and in **July 2026** brought all three companies
  under the **Audiense** name; `buxtonco.com/industries/healthcare` now redirects to an Audiense audience
  page. The company has moved toward consumer and social intelligence ([Buxton newsroom, *Buxton Acquires
  Audiense*](https://www.buxtonco.com/newsroom/buxton-takes-next-step-in-revolutionizing-consumer-insights-with-acquisition-of-audiense);
  [Fort Worth Report](https://fortworthreport.org/2025/03/25/buxton-acquires-consumer-intelligence-social-insights-platform/)).

**And the gap the whole competitive read comes down to.** Searching for a product that binds seismic
compliance state to capacity planning returns **construction cost consultants, structural engineers and
commercial real-estate advisors** — and no health-market analytics vendor at all. Colliers' own advisory
describes the three compliance options (retrofit, **relocate services to compliant facilities**, build
new), warns that smaller providers face a transition to non-overnight care that reduces their service
capacity, and cites the RAND \$92M-per-building figure — but it reasons about **buildings and money**, and
stops at the market's edge ([Colliers Knowledge Leader, *Adapting to OSHPD: How California Hospitals Are
Preparing for 2030*](https://knowledge-leader.colliers.com/sid-ewing/adapting-to-oshpd-how-california-hospitals-are-preparing-for-2030/)).
**The two halves of one decision are held by two industries that do not share a map:** the market analysts
model demand and never look at the walls; the construction advisors cost the walls and never look at the
demand. **That gap is this product's whole opening.**

---

### 1.g The number that would be NEW

**Every candidate's captured demand splits three ways, and the third way is the new number.**

| Term | What it is | Status |
|---|---|---|
| **Won from competitors** | modelled demand currently allocated to another operator's site | modelled — the benchmarks do this |
| **Transferred from our own sites** | modelled demand currently allocated to a site this group already operates | modelled — **and honestly, not unique.** Esri Business Analyst Pro's Huff model allocates demand, and retail siting practice has decomposed capture this way for years. The earlier claim in this file that market-analytics vendors are simply "weaker at telling an operator what it takes from itself" **does not survive the research and is corrected here** |
| **Displaced by statute — the 2030 exposure** | modelled demand currently allocated to a general acute care building whose **published SPC or NPC rating is not 2030-compliant**, which Health & Safety Code §130060 removes from general acute care service on **1 January 2030** unless retrofitted, replaced, converted, or covered by a posted AB 869 delay | **NEW — and the least modelled term in the table.** The building rating, the statutory date, the posted delay and the services the building houses are all published facts |

**The headline each card carries: the 2030 share.** What fraction of a candidate's captured demand sits in
capacity that state law removes on a published date. It turns the rank from a market question into a
**capital question with a deadline on it**:

- a candidate whose demand is mostly **won** is growth;
- a candidate whose demand is mostly **transferred** is an internal reshuffle wearing a growth costume;
- a candidate whose demand is mostly **displaced** is **not an addition at all — it is a replacement the
  statute has already scheduled**, and it belongs at the top of a capital plan for a reason that has
  nothing to do with market share.

**Why no benchmark can produce it.** Sg2 forecasts demand and has no building rating. Esri and Caliper map
and allocate and have no regulatory state. Placer.ai observes visits and has no licence. Trella and
Definitive hold claims and directories and have no walls. HCAI publishes the ratings and has no demand.
**The number requires the join, and nobody holds both sides.** The join itself is public and annual:
**AB 1882's per-building services report carries the SPC rating, the NPC rating and the services provided
in that building**, submitted to HCAI every November — precisely the bridge from *a building's seismic
fate* to *a service line's demand*.

**A second figure, and it belongs in the header rather than the rank.** The group's **own 2030 exposure** —
how much of its existing licensed capacity sits in buildings that are not 2030-compliant. It is a standing
fact about the estate, not a score for a candidate, and it is the number that tells the committee whether
this slate is a growth plan or a survival plan.

**The data this rests on, named but NOT probed — Step 3b owes the literal §4 output.** *Seismic Ratings and
Collapse Probabilities of California Hospitals* (per-building SPC and NPC plus HAZUS collapse probability),
*Hospital Building Data* (per-building height, storeys, design code, year completed, SPC), *Seismic
Compliance Data By County for General Acute Care Hospitals* (the county rollup), HCAI's published SPC/NPC
list, HCAI's AB 1882 annual hospital seismic performance report, and the §130065.15 annually posted list of
granted delays. **Recorded as candidates only.**

**A research limit that must be carried into Step 3b as a real risk.** Every `*.ca.gov` host attempted from
this machine on 2026-08-26 — `hcai.ca.gov` pages and PDFs, `data.chhs.ca.gov` dataset pages, and the CHHS
CKAN `package_show` API — returned **HTTP 403 to a machine fetch**, including with a browser user-agent.
This matches the already-recorded 403 trap on the state's health-services estate. **The seismic lane's
authority pages and its portal metadata are therefore unverified from here**, and everything asserted about
those datasets above comes from search indexing and third-party citation, not from a page this study
opened. Step 3b must probe them for real and paste the literal output; **if the portal blocks the runner
too, the 2030 term has no substrate and this solution loses its new number.** That is the single largest
open risk on the solution, and it is named here rather than discovered in §4.

---

### 1.h The honest scope

**What this app is.** A **planning screen for a private operator's capital committee**: a ranked slate of
candidate capacity additions over open California supply and demand data plus the customer's own estate,
each candidate decomposed into won / transferred / statutorily displaced demand, with the governing rule
and its date named on the card.

**What it is not, and every screen and every export says so:**

- **A geographic screen, never a certification.** Not a network-adequacy determination, not a provider
  directory, not an appointment-availability or wait-time measure, not a legal determination, and **not a
  business case of record**. A capital committee's decision needs a financial model this app does not
  contain and does not pretend to.
- **Not a compliance determination**, and this bears repeating because the 2030 term invites exactly that
  mistake. The app reports a **published rating and a statutory date**. It does not assert that any
  building will close. Retrofits complete, compliance plans get approved, delays get granted, and **HCAI is
  the authority on all three** — the app renders what HCAI published, with its vintage beside it, and says
  who decides.
- **Not a measure of patient flow.** Transfer is a modelled allocation under a stated rule, never an
  observed movement of people (§1.d).
- **Not a money model.** No rent, no footfall, no payback, no capital cost, no dollar return. Those lanes
  are empty with their citation and the ranking never touches one.
- **Not a removal tool.** There is no mode in which the user takes a facility out of supply (§1.1).
- **Read-only.** No write path, no per-feature edit, no case-management surface — so the app runs
  identically on Strata Serve and on ArcGIS **because it never writes to either**.
- **Travel is named or it is a labelled straight-line buffer.** This is the first solution in this category
  obliged to **name a self-hosted routing engine and where it runs**: inside a customer deployment the
  engine is self-hosted, because a public router receiving the customer's estate geography is a security
  finding, not a rate-limit inconvenience. With no engine named, every ring is a **labelled straight-line
  buffer** on screen and in every export. **Every travel number says "car assumed."**
- **Model-based estimates carry their intervals**, a geography the model does not cover reads **"no
  estimate"** and never `0`, a suppressed cell says **"suppressed"** and never renders as zero, and a
  generated lane is **labelled generated** wherever it appears.
- **Never truncated silently** — a cap says what it measured and offers to measure the rest.

**Language — English only, LTR, and no second-language promise anywhere.** Nothing in the verified
California substrate, in the named rules, or in the buyer's meeting requires a second language: the
statutes, the ratings, the licensure record and the committee are all English. There is **no language
switcher, no bilingual field alias, no bilingual popup label and no RTL mirroring**, and §2's capability
sweep will record **"i18n — deliberately not used: English-only product decision."** *Recorded as an
out-of-scope finding rather than acted on:* the published positioning for this solution names a
second-language audience, and if a future allocation pass moves the verified market off California the
language question moves with it. **That decision is not a §1's to make, and is not made here.**

---

### 1.1 Sibling collisions — confirmed, and written to stand alone

*This block is deliberately self-contained prose. It names no other file, no other recipe and no sibling
slug, because the finished recipe cannot reference one: a reader of this file must be able to obey every
prohibition below without opening anything else. Each collision names **the device the sibling owns** and
**what owning it forbids here**.*

---

#### The shipped coverage application — the collision that bites hardest

**An application in this product family has already shipped, and it owns five devices.** It answers a
public-sector question — for a given service line and the standard that actually applies in a county, how
many people are outside that standard and where they are — and it produces a **population count against a
movable threshold**. Its five devices are reserved. **None of them may be reused here, in any skin, at any
scale, under any renaming:**

1. **The coverage curve** — a cumulative distribution of population plotted against a travel measure, with
   the governing rule drawn onto it as a **draggable rule**, where moving the rule re-reads a deficit.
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

**And the reserved device that bites hardest here is the closure page, because §1's new number stands
close enough to it to be mistaken for it.** The 2030 exposure term is about capacity leaving service — so
the boundary has to be drawn precisely, and it is drawn here rather than left to the design:

- **This application's counterfactual is an ADDITION, never a removal.** There is **no close-a-site mode,
  no remove-from-estate what-if, and no control anywhere that takes a facility out of supply.**
- **There is no before/after read.** No "today versus 2030" toggle, no swipe, no time slider across the
  deadline, no paired panes. The 2030 status is a **published attribute of a building**, computed once into
  a candidate's decomposition — **it is a column on a card, never a mode of the map.**
- **There is no "who moves" list.** The app never enumerates the people affected by capacity leaving
  service. That is the reserved cohort list wearing a different label, and it is also a claim about people
  this app has no standing to make.
- **The measure is captured demand for a candidate, never a population count against a travel standard.**
  If a number in this app can be read as "how many people are outside a rule", it is the wrong number.

The separation that keeps both products honest is simple to state: **the shipped application measures from
the population inward to the nearest site and reports a count; this one measures from a candidate outward
and reports a rank.** Same road network, opposite direction, incompatible answers.

---

#### The facility ledger — one site's record

**A sibling owns the per-facility record**: what a single site is licensed to do, how much of that
capability is used, which places actually depend on it, and how much of its own catchment leaves. Its unit
is one facility, read as a two-sided dossier, one site at a time.

**What that forbids here.** **This application never opens a per-facility capability or utilisation profile
as its protagonist.** It consumes those figures as **inputs to a candidate's card** and nothing more. There
is no facility detail page, no navigable per-site record, and no utilisation profile anywhere in the
navigation.

**The one place this needs care, ruled now.** The 2030 exposure term is computed from *buildings*, and a
reader will reasonably want to know which buildings produced a candidate's number. That is permitted only
as **a line-item list inside the ranked candidate's card, ordered by contribution to that candidate's
figure, with no navigation out of the card into a record of its own, and carrying no utilisation.** A
supporting list inside a ranked card is not a dossier; the moment it becomes something you can open, sort
and browse on its own terms, this application has built the sibling's product.

The verbs are what hold the two apart: **that one profiles, this one ranks.** That one describes what is;
this one scores an addition. That one is read one site at a time at a service-planning desk; this one is
read as an ordered slate at a capital committee.

---

#### The designation register — the administrative determination

**A sibling owns published shortage and underservice designations**: which criterion carried each one,
when it lapses, and what it unlocks, assembled into an evidence register.

**What that forbids here.** **Do not render designation polygons as a primary layer.** A designation may
appear only as a candidate attribute if it appears at all, never as the surface the user navigates, and
this application never renders a designation's score decomposition or its expiry.

---

#### The equity overlay — the residual, and the chart rail

**A sibling owns the read of which places are worse than their circumstances alone predict**, brushing a
residual distribution as its protagonist with charts cross-filtering the map.

**What that forbids here.** **Do not use a chart rail as the navigation.** The decomposition of a
candidate's captured demand renders **inside its card**, as part of the ranked row, and never as a
brushable distribution the user works through to reach the map. **The rank order is the navigation.** Nor
does this application render a vulnerability residual, or any outcome-versus-expected read, anywhere.

---

#### The merged siting question — absorbed, not deferred to

**There is no sibling left to defer to on siting.** The one-address, does-it-earn-its-rent question was
merged into this application, because its distinctive number — the share of a candidate's demand already
served by the operator's own nearest site — is **this application's internal transfer computed at a smaller
radius**, and scale alone is not a product axis. This application therefore absorbs the **candidate-address
read as a mode of its ranking**: a candidate may be a proposed unit at an existing site **or** a new
address, ranked in the same slate, decomposed the same way.

**What that obliges here.** It obliges the ranking to work at both scales without becoming two apps, and it
obliges the money lanes to stay empty (§1.e) — because rent, footfall and payback were exactly what the
merged question would have brought with it, and they are the lanes that may not be generated.

---

#### The one-line test

**If a screen in this application can be described as a distribution with a rule on it, a list of the
people left out, a site removed to see what happens, a printable hearing document, a single facility's
record, a designation's score, or a brushable residual — it is a sibling's product and it does not ship
here.** What ships here is **an ordered slate of candidate additions, each decomposed, with the statute's
date on the card.** The rank ORDER is the app.

---

## 2. UI design spec

### 2.0 The template, inlined — the skeleton, and the rules it fixes

**`Template: ranked-list`** ("Ranked List / Countdown"). Declared for the record; **a builder never has to
look the id up, because the whole silhouette is written out below.** The template is **binding** — it fixes
the *shape*. This recipe supplies the business, the theme, and the number that is new.

```
┌ RANK PANEL (≤ ⅓ of the width) ─┬─ MAP ───────────────────────────────┐
│  #1  ████████░░  card           │   candidates symbolized 1..N         │
│  #2  ██████░░░░  card      ⇄    │   selection halo on the adopted one  │
│  #3  ████░░░░░░  card           │                                      │
│  …                              │                                      │
│  [ summary stats ]              │   [ pin-to-compare tray ]            │
└─────────────────────────────────┴──────────────────────────────────────┘
```

**Widgets the template names:** `map` · `list` · `card` · `kpi` · `data-actions`.
**Wiring the template names:** `rowSelect` → `zoomTo` + `flash` + popup · map `featureSelect` → scroll and
highlight the card · a *pin* gesture collecting a compare tray.
**The one sentence that governs every later decision: THE RANK ORDER IS THE APP.**

Five rules follow from that sentence, and this design is held to all five.

| # | The rule the template fixes | How this app obeys it |
|---|---|---|
| 1 | The rank panel is **at most one third** of the width and sits **beside** the map — never above it, never a full-width table | `splitter` `orientation:"h"`, `sizes:[32,68]`, `minSizes:[22,50]`. The rail's floor is the width at which a rank numeral, a title and the decomposition bar are all still readable |
| 2 | Candidates are **symbolized #1..N on the map**, with a selection halo on the adopted one | a `uniqueValue` renderer on `RANK` for 1–9 and a `classBreaks` band beyond, with a halo ring — a per-mode pair, `#5aa9ff` / `#1d4ed8`, **measured 6.08:1** against the dark basemap (`vt-gray-dark`) and **6.15:1** against the light one (`vt-gray`; 4.17:1 on its darkest fill) |
| 3 | The loop is **`rowSelect` ⇄ `featureSelect` — bidirectional or not at all** | four wires, C1–C4 in §2.7. A second click on an adopted row **releases** it: an empty `oids` clears the halo, closes the popup and stops the fly |
| 4 | **Pin two and compare** | the pin toggle publishes the pinned set as an output; the tray is a non-modal `window` that a `showHide` opens on the first pin |
| 5 | The **summary stats sit at the foot of the rail**, not in a header band | four `kpi` cards in the rail's footer, carrying the group's own standing exposure figure (§2.5) |

**The look-alike accent this template is spending.** `ranked-list` belongs to a family of "map + left
panel" shapes and a suite may show at most two of them. This one's licence to exist is its accent:
**rank numerals and the pin-to-compare tray.** So the numerals are large, tabular and the first thing in
every row, and the sort control sits directly above them — because **changing the sort renumbers the
map**, and that is the most visible moment in the app.

**What the template does NOT get to be here** — §0.1's and §1.1's boundaries restated as layout rules:

- **No chart rail as the navigation.** The decomposition renders *inside the ranked card*, as part of the
  row. It is never a brushable distribution the reader works through to reach the map.
- **No per-facility record page.** A candidate card may list the buildings behind its statutory figure,
  ordered by contribution, **with no navigation out of the card and no utilisation on it**. The moment
  that list becomes something you can open, sort and browse on its own terms, this app has built another
  product.
- **No before/after mode, no closure control, no remove-from-supply gesture** anywhere. The counterfactual
  is an **addition**. The 2030 status is a *column on a card*, never a mode of the map.
- **No draggable rule on a distribution**, no cumulative "how many people are beyond X" curve, no named
  cohort-of-the-excluded list, and **no hearing-style evidence document as the export** — the export is a
  one-page ranked slate sheet (§2.5), not a narrative packet.

---

### 2.1 Layout — the ASCII skeleton

**Desktop (≥ 1,240 px).** One page, `type:"fixed"`: an app-shell `header`, a `splitter` body, and a
`footer` notice bar carrying what stays true as long as the data is on screen.

```
┌ HEADER ──────────────────────────────────────────────────────────────────────────────────┐
│ ▣ Hospital Network Planning     Where the next unit of capacity returns most — and what  │
│                                 it takes from our own sites.            [ Light / Dark ] │
│ ┌ WHAT IS BEING RANKED ───────────────────────────────────────────────────────────────┐  │
│ │ Estate: Demo estate (GENERATED) ▾   County: All ▾   Emergency level: Any ▾           │  │
│ │ Demand lens: All inpatient ▾        Travel: Straight line (labelled) ▾   [ Export ]  │  │
│ └─────────────────────────────────────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────────────────────────────────┘
┌ RANK RAIL  32 % (drag) ────────┬─ MAP  68 % ────────────────────────────────────────────┐
│ Sort ▾ [ Won from competitors ]│                                          ┌──────────┐  │
│        Total captured          │                     ● 3                  │ + − ⤢    │  │
│        2030-held share         │      ● 1                                 │ ▤ ◑ ≡    │  │
│        Transferred from us     │                                          └──────────┘  │
│ ─────────────────────────────  │           ● 2   ◎ ← adopted (halo)                     │
│ ┏━ 1 ━━━━━━━━━━━━━━━━━━━━ 📌 ┓ │                                                        │
│ ┃ Riverside East — 24 beds   ┃ │      ▒▒▒ tracts, shaded by the site they allocate to    │
│ ┃ ████████████│░░░░░  1,830  ┃ │      ▲ facility with an SPC-1 rated building (2021)     │
│ ┃ won 1,240 · transferred 590┃ │      ● competitor GACH    ◆ our site  ▨ GENERATED       │
│ ┃ ▨▨ 2030-held 34 %          ┃ │                                                        │
│ ┗━━━━━━━━━━━━━━━━━━━━━━━━━━━┛ │  ┌ PINNED FOR COMPARISON (window; opens on 1st pin) ──┐ │
│ ┏━ 2 ━━━━━━━━━━━━━━━━━━━━ 📌 ┓ │  │  #1 Riverside East      │  #4 Bakersfield South    │ │
│ ┃ Fresno North — 18 beds     ┃ │  │  won 1,240  transf 590  │  won  980  transf 120    │ │
│ ┃ █████████│░░░░░░░░  1,410  ┃ │  │  2030-held 34 %         │  2030-held  4 %          │ │
│ ┃ won 980 · transferred 430  ┃ │  │  ▨ estate GENERATED     │  ▨ estate GENERATED      │ │
│ ┃ ▨ 2030-held 12 %           ┃ │  └────────────────────────────────────────────────────┘ │
│ ┗━━━━━━━━━━━━━━━━━━━━━━━━━━━┛ │                                                        │
│ … the rail scrolls — 17 of 17  │                                    ┌ LEGEND ──────────┐ │
│    shown, nothing truncated    │                                    │ ● competitor 418 │ │
│ ─────────────────────────────  │                                    │ ◆ our sites   12 │ │
│ ┌ SUMMARY  (rail footer) ────┐ │                                    │ ▲ SPC-1 rated 40 │ │
│ │ Candidates 17 │ In view  9 │ │                                    │ ▨ = GENERATED    │ │
│ │ Our 2030 exposure   12.5 % │ │                                    └──────────────────┘ │
│ │ Beds behind it      1,314  │ │                            −119.33, 35.59 · z7 · 4326   │
│ └────────────────────────────┘ │                                                        │
└────────────────────────────────┴────────────────────────────────────────────────────────┘
┌ FOOTER — notice bar, true for as long as the data is on screen ───────────────────────────┐
│ A geographic screen, not a certification and not a business case of record. Demand is     │
│ estimated; transfer is a modelled allocation under a stated rule, never observed patient  │
│ movement. The estate is GENERATED. Travel: straight line, labelled · car assumed.         │
│ Seismic ratings: HCAI, rated 2021-12-29, SPC-1 subset only.                               │
└───────────────────────────────────────────────────────────────────────────────────────────┘
```

**Phone (< 720 px).** `responsive.small` collapses the `splitter` to a `column`: **the rank rail is the
page**, the map becomes a 45 vh section beneath the first three cards, and the header control group folds
behind one **"What is being ranked"** disclosure. The tray window goes full-screen. The rail footer stays —
the estate-exposure figure is the one number that must survive every breakpoint.

**Tablet (720–1,239 px).** The `splitter` stays, opening at `sizes:[40,60]`; the header control group wraps
to a second line. Every side-by-side `row` in the header has its `responsive.small` column collapse.

---

### 2.2 The `AppLayout` sketch

Authored as **TypeScript** (`app/src/layout.ts`), not JSON, for two reasons named rather than assumed: the
rail's row renderer and the tray card bodies are React nodes, and the one new widget (§2.6) is registered
through an app-local `registry` override. Everything below uses registry widget types and manifest config
keys only.

```jsonc
{
  "version": "1",
  "theme": { /* §2.3 */ },
  "splash": {
    "title": "Hospital Network Planning",
    "body": "Candidate capacity additions across this group's estate, ranked. Each card separates what a candidate wins from competitors from what it takes from your own sites, and flags how much of it sits in capacity the 2030 seismic deadline removes. A planning screen — not a certification, and not a business case of record.",
    "dismissible": true, "once": true
  },
  "pages": [{
    "id": "slate", "type": "fixed",

    "header": { "kind": "row", "gap": 16, "responsive": { "small": { "kind": "column" } }, "children": [
      { "kind": "column", "children": [
        { "kind": "widget", "widget": { "id": "title", "type": "text",
            "props": { "content": "Hospital Network Planning", "as": "h3" } } },
        { "kind": "widget", "widget": { "id": "purpose", "type": "text",
            "props": { "content": "Where the next unit of capacity returns most — and what it takes from our own sites.", "as": "p" } } }
      ]},
      { "kind": "flow-row", "gap": 8, "children": [
        { "kind": "widget", "widget": { "id": "scope", "type": "filter",
            "props": { "layerId": "competitors",
                       "fields": [ { "name": "COUNTY_NAME",           "label": "County",          "type": "string" },
                                   { "name": "ER_SERVICE_LEVEL_DESC", "label": "Emergency level", "type": "string" },
                                   { "name": "TOTAL_NUMBER_BEDS",     "label": "Licensed beds",   "type": "number" } ] } } },
        { "kind": "widget", "widget": { "id": "lens", "type": "query",
            "props": { "title": "Demand lens",
                       "fields": [ { "name": "DRG_Desc", "label": "MS-DRG (as published)", "type": "string" } ] },
            "dataSource": { "layerId": "casemix" } } },
        { "kind": "widget", "widget": { "id": "print", "type": "print",
            "props": { "title": "Export the slate" } } },
        { "kind": "widget", "widget": { "id": "mode", "type": "theme-switch",
            "props": { "initial": "dark" } } }
      ]}
    ]},

    "root": { "kind": "splitter", "orientation": "h", "sizes": [32, 68], "minSizes": [22, 50],
      "responsive": { "small": { "kind": "column" } },
      "children": [

        { "kind": "column", "gap": 0, "children": [
          { "kind": "widget", "widget": { "id": "rail", "type": "rank-rail",
              "props": { "sortOptions": [
                           { "id": "won",      "label": "Won from competitors" },
                           { "id": "net",      "label": "Total captured" },
                           { "id": "exposed",  "label": "2030-held share" },
                           { "id": "transfer", "label": "Transferred from our own sites" } ],
                         "defaultSort": "won",
                         "segments": [ { "field": "WON_EST",      "role": "success", "label": "won from competitors" },
                                       { "field": "TRANSFER_EST", "role": "warning", "label": "transferred from our own sites" } ],
                         "overlay":  { "field": "EXPOSED_SHARE",  "role": "danger",  "pattern": "hatch",
                                       "label": "held in 2030-rated capacity" },
                         "generatedFlag": "IS_GENERATED",
                         "intervalFields": { "WON_EST": "WON_CI", "TRANSFER_EST": "TRANSFER_CI" },
                         "pinLimit": 2,
                         "capNotice": "The rail scrolls — every candidate is listed." },
              "dataSource": { "layerId": "candidates" } } },

          { "kind": "grid", "columns": 2, "gap": 8, "children": [
            { "kind": "widget", "widget": { "id": "kpi-count", "type": "kpi",
                "props": { "label": "Candidates", "stat": { "field": "RANK", "op": "count" } },
                "dataSource": { "layerId": "candidates" } } },
            { "kind": "widget", "widget": { "id": "kpi-inview", "type": "kpi",
                "props": { "label": "In view", "stat": { "field": "RANK", "op": "count" } },
                "dataSource": { "layerId": "candidates" } } },
            { "kind": "widget", "widget": { "id": "kpi-exposure", "type": "kpi",
                "props": { "label": "Our 2030 exposure", "unit": "%", "status": "warn",
                           "stat": { "field": "EXPOSED_BED_SHARE", "op": "max" } },
                "dataSource": { "layerId": "estate" } } },
            { "kind": "widget", "widget": { "id": "kpi-beds", "type": "kpi",
                "props": { "label": "Beds behind it", "stat": { "field": "EXPOSED_BEDS", "op": "sum" } },
                "dataSource": { "layerId": "estate" } } }
          ]}
        ]},

        { "kind": "section", "mode": "fixed", "children": [
          { "kind": "widget", "widget": { "id": "map", "type": "map",
              "props": { "config": { "$ref": "layers.json" },
                         "mapControls": {
                           "scale": true,
                           "basemap": {
                             "recommendedExtras": ["opentopomap", "vt-colorful-dark"],
                             "theme": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" } } } } } },
          { "kind": "widget", "widget": { "id": "acts", "type": "data-actions",
              "props": { "hideWhenEmpty": true } } },
          { "kind": "window", "id": "tray", "title": "Pinned for comparison",
            "modal": false, "open": false, "children": [
              { "kind": "grid", "columns": 2, "gap": 12,
                "responsive": { "small": { "columns": 1 } }, "children": [
                { "kind": "widget", "widget": { "id": "pin-a", "type": "feature-info",
                    "props": { "title": "Pin A", "emptyText": "Pin a candidate to compare." },
                    "dataSource": { "fromWidget": "rail" } } },
                { "kind": "widget", "widget": { "id": "pin-b", "type": "feature-info",
                    "props": { "title": "Pin B", "emptyText": "Pin a second candidate." },
                    "dataSource": { "fromWidget": "rail" } } }
              ]},
              { "kind": "widget", "widget": { "id": "kpi-pinned", "type": "kpi",
                  "props": { "label": "Combined transfer from our own sites",
                             "stat": { "field": "TRANSFER_EST", "op": "sum" } },
                  "dataSource": { "fromWidget": "rail" } } }
            ]}
        ]}
      ]},

    "footer": { "kind": "widget", "widget": { "id": "notice", "type": "text",
        "props": { "as": "p",
          "content": "A geographic screen, not a certification and not a business case of record. Demand is estimated from published aggregates; transfer is a modelled allocation under the rule named in the header, never observed patient movement. The estate lane is GENERATED. Travel: straight line, labelled — car assumed. Seismic ratings: HCAI, rated 2021-12-29, SPC-1 subset only." } } }
  }],
  "connections": [ /* §2.7 — twelve wires */ ]
}
```

**Three notes a builder needs.**

- Every map carries the **standard map controls** (`@strata/map-controls`, configured by
  `map.props.mapControls`): one fixed 32 px cluster top-right — zoom in · zoom out · home | layers ·
  basemap · legend · full screen — with the Layers / Basemap drawer opening beside it, one at a time,
  **resizable** by its edge grip (pointer and `←`/`→`, `Shift` for a bigger step, `Home`/`End`); the
  app opens it at 272 px within a 210–460 px range (`drawer: { width, minWidth, maxWidth }`). No tools
  are enabled. `Esc` unwinds one layer per press: an open **popup** first, then the open **drawer**,
  then the app's own steps (isolate → hidden classes → selection → pins → scope). Stacking
  (`@strata/map-controls` 1.0.3): drawer 40 < map popup 42 < cluster 43 < the app's status line (50) and
  splash (60). Both halves of the theme pair appear under Recommended without being listed as extras. Beside the chrome:
  the interactive legend bottom-left **filtering rather than fading**, and the coordinate/zoom/CRS
  readout bottom-right. **Do not author
  `legend.props.layers`** — with the prop omitted the legend reads the store's layers live, so hiding
  `spc1` in the drawer drops it from the legend in the same frame.
- Every panel and the splitter are **resizable by default**. `sizes` is where the rail *opens*;
  `minSizes:[22,50]` is the range it stays useful in. **Nothing in this app sets `resizable:false`** —
  there is no fixed-ratio surface here, and a rank rail is precisely the region whose right width only the
  reader knows.
- `feature-info` tracks the bus's `featureSelect`/`rowSelect` **and** a bound source's selection with no
  wiring, which is why the two pin panes need no `connections` of their own.

---

### 2.3 Theme — `ThemeSpec`, and the contrast **measured**

**Mode: dark, floating rounded cards.** Deliberate, and the reason is the artefact rather than the taste:
this is a working console a strategy lead drags a sort across for minutes at a time, with a small number
of saturated marks (rank numerals, halo, three semantic segments) on a large quiet ground. **Light is the
committee mode** — it is what the exported slate sheet prints as, and what the app looks like on a
projector in a board room. Both modes are first class and both are measured below.

```jsonc
"theme": {
  "mode": "dark",
  "colors": {
    "primary":   "#5aa9ff",   // rank numerals, the selection halo, focus rings
    "secondary": "#8cc0ee",   // the allocation-rule chip and other stated-parameter ink
    "success":   "#4ecf94",   // WON from competitors  — growth
    "warning":   "#f0b64a",   // TRANSFERRED from our own sites — an internal reshuffle
    "danger":    "#ff7b7b",   // held in 2030-rated capacity — the statutory band
    "info":      "#8cc0ee",
    "light":     "#f4f7fb",
    "dark":      "#0b1220"
  },
  "fonts": { "scale": "default" },
  "variables": {
    "--strata-app-bg":       "#0b1220",
    "--strata-panel-bg":     "#131c2e",
    "--strata-fg":           "#e8eef8",
    "--strata-muted":        "#9fb0c9",
    "--strata-border":       "#26334a",   // decorative separators only
    "--strata-border-strong":"#61789c",   // every border that CARRIES MEANING
    "--strata-mono":         "ui-monospace, 'SF Mono', 'Cascadia Mono', monospace",
    "--strata-radius-md":    "10px",
    "--strata-radius-lg":    "14px",
    "--strata-elevation-1":  "0 1px 2px rgb(0 0 0 / .40)",
    "--strata-elevation-2":  "0 6px 18px rgb(0 0 0 / .45)",
    "--strata-motion-fast":  "120ms"
  },
  "overrides": { "kpi": { "--strata-mono": "ui-monospace, 'SF Mono', monospace" } },
  "basemap": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" }
}
```

The light preset swaps six tokens and nothing else: `--strata-app-bg` `#ffffff` · `--strata-panel-bg`
`#f4f7fb` · `--strata-fg` `#0f172a` · `--strata-muted` `#4a5a72` · `--strata-border` `#dbe3ee` ·
`--strata-border-strong` `#6e849f`, with roles `primary #1d4ed8` · `success #15803d` · `warning #a35a06` ·
`danger #b91c1c` · `info #0b5f8a`.

**The `theme-switch` carries `initial:"dark"` to match `theme.mode`**, so the two agree at load and the
authored basemap is never silently discarded on first paint. `basemap.follow` pins the pair explicitly:
the catalog's **faint-shading pair** — `vt-gray-dark` in dark, `vt-gray` in light (VersaTiles gray GL
styles; keyless, OSM-derived, `commercial-ok`, one host for style, tiles, glyphs and sprite,
on-prem-cacheable through the catalog's `setUrlRewrite` hook). The demand layer is a 40/255 choropleth,
and on OpenStreetMap's busy green ground it disappears; on the quiet gray it reads (compared by
screenshot in both modes, 2026-10-13). OpenStreetMap stays in the gallery as an explicit pick.

#### The measurement, not an impression

WCAG 2.1 relative luminance, computed on the exact hexes above. **Every informational state clears 4.5:1
in both modes.**

| Token | on dark app `#0b1220` | on dark panel `#131c2e` | on light app `#ffffff` | on light panel `#f4f7fb` |
|---|---|---|---|---|
| `fg` | **16.06** | **14.61** | **17.85** | **16.61** |
| `muted` | **8.49** | **7.73** | **7.01** | **6.52** |
| `primary` | **7.63** | **6.94** | **6.70** | **6.24** |
| `success` (won) | **9.52** | **8.66** | **5.02** | **4.67** |
| `warning` (transferred) | **10.25** | **9.32** | **5.22** | **4.86** |
| `danger` (2030-held) | **7.46** | **6.79** | **6.47** | **6.02** |
| `info` | **9.71** | **8.83** | **6.96** | **6.48** |

Meaningful non-text (WCAG 1.4.11, needs **3.0:1**):

| | dark | light |
|---|---|---|
| focus ring / selection halo (`primary` on panel) | **6.94** | **6.24** |
| `border-strong` on panel | **3.79** | **3.58** |
| `border-strong` on app bg | **4.17** | **3.84** |
| halo on the basemap it sits over | **6.08** (`vt-gray-dark` `#272727`) | **6.15** (`vt-gray` `#f5f5f5`; **4.17** on its darkest fill `#cccccc`) |

`--strata-border` (`1.4–1.6:1`) is **decorative only** — card hairlines and grid rules. Anything that
carries meaning (a selected card's edge, a pinned card's edge, a focus ring, the tray's frame) uses
`--strata-border-strong` or `primary`.

**The one measurement that failed, and what the design does about it.** The three semantic fills are
luminance-matched by construction, so they do **not** separate from each other on contrast alone —
won × transferred measures **1.08:1** in dark and **1.04:1** in light; transferred × 2030-held **1.37:1**
and **1.24:1**. A stacked bar whose only channel is hue is unreadable to a large minority of readers and
illegible in a photocopied board pack. So the decomposition bar carries **three channels, not one**:

1. **hue** — green / amber, with the 2030 band in red;
2. **a 1px `--strata-fg` divider** at every segment boundary, so the split is visible with no colour at all;
3. **texture and text** — the 2030 band is a **45° hatch**, and every segment prints its own number and
   word in the card body (`won 1,240 · transferred 590 · ▨ 2030-held 34 %`). **The bar is a picture of a
   sentence that is also written out.**

Data colours are **identical hex in both modes** for the map marks (rank numerals, site symbols); only the
UI chrome swaps. MapLibre paint cannot read CSS custom properties, so the map ink is a second, explicit
palette re-applied on every `styledata` after a theme flip.

---

### 2.4 The ranked card — what the decomposition actually draws

**A correction §1 owes the design, made here rather than discovered in the build.** §1.g sets out three
terms — *won from competitors*, *transferred from our own sites*, *displaced by statute* — and describes
a candidate's captured demand as "splitting three ways". **It does not split three ways, and it must not
be drawn as if it did.** Displacement is a property of the **incumbent building**; ownership is a property
of the **incumbent operator**. Every unit of displaced demand is *also* either won or transferred, so the
three terms are not a partition and a three-segment bar would double-count. The design therefore renders:

- a **two-segment partition** — `WON_EST` + `TRANSFER_EST` = the candidate's captured demand; and
- the **2030 share as a cross-cutting hatch band** laid over both segments, because that is what it is.

Nothing in §1's argument is lost: the 2030 term is still the headline, still the least modelled number on
the card, and still the thing no benchmark can produce. It is simply drawn honestly.

**The card, field by field.** Every field name below is verified in §4; nothing here is invented.

```
┏━ 1 ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 📌 ┓
┃ Riverside East — 24 med/surg beds        ▨ GENERATED
┃ ████████████████│░░░░░░░░           1,830 / yr
┃ ▨▨▨▨▨▨░░░░░░░░░░░░░░░░░░  2030-held  34 %
┃ won from competitors      1,240   (± 180)
┃ transferred from our own    590   (± 140)
┃ buildings behind the 2030 figure:
┃   · Perm-ID-11242  3 SPC-1 buildings   ~410
┃   · Perm-ID-10184  1 SPC-1 building    ~ 92
┃   (rated 2021-12-29 · SPC-1 subset only · HCAI decides, not this app)
┗━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┛
```

| Element | Source | The rule it obeys |
|---|---|---|
| rank numeral | `RANK`, recomputed on every sort change | the rank order is the app — a sort change **renumbers the map**, not just the list |
| title + unit | `CAND_NAME`, `CAND_BEDS` | a candidate is a proposed unit at an existing site **or** a new address; both are modes of one slate |
| `▨ GENERATED` chip | `IS_GENERATED` | the estate lane is generated; the chip appears **on every screen and in every export**, never once in a footnote |
| the two-segment bar | `WON_EST`, `TRANSFER_EST` | a modelled allocation, never observed movement — the words on the card say so |
| `(± n)` | `WON_CI`, `TRANSFER_CI` | a model-based estimate carries its interval. A candidate whose two segments' intervals **overlap** renders **"not separable at this rule"** and is excluded from the top of the sort rather than ranked on noise |
| the hatch band | `EXPOSED_SHARE` | published fact, not a model — but rated **2021**, SPC-1 subset only, and the card says so |
| buildings list | `EXPOSED_BUILDINGS` (an array on the candidate) | permitted **only** as a contribution-ordered list inside the card, with no navigation out, no utilisation, and no sortable header |
| `no estimate` | any tract the demand model does not cover | renders the words **"no estimate"**, never `0` |
| `suppressed` | any published cell the publisher withheld | renders the word **"suppressed"**, never `0`, on screen **and in the export** |

**Rank order — the four sorts, and the default.** `won` is the default because it is the literal business
sentence: *where does the next unit return most, net of what it takes from ourselves.* The other three are
`net` (total captured), `exposed` (2030-held share), and `transfer`. A rank is never a score out of ten and
never a money figure.

**Money is absent by construction, and the app says so.** Rent, footfall, payback, capital cost and dollar
return **render EMPTY with their citation** — a rent is a place-specific value and producing one would be
derivation from geometry, which a generated lane may not do. The published case-mix file this app binds
does carry three money columns (`Avg_Submtd_Cvrd_Chrg`, `Avg_Tot_Pymt_Amt`, `Avg_Mdcr_Pymt_Amt`) and
**this app deliberately binds none of them** (§3, §4/T11): a half-rendered money column invites the reader
to finish the business case in their head, which is exactly the failure this ranking is designed not to
enable.

---

### 2.5 KPIs, honesty surfaces and the export

**Four KPIs, at the foot of the rail** (big and few, tabular numerals):

| KPI | What it is | Binding |
|---|---|---|
| **Candidates** | how many are in the slate | `kpi.stat {field:"RANK", op:"count"}` on `candidates` |
| **In view** | how many of them are on screen | the same, recomputed by `map extentChange → showStatistics` (C7) |
| **Our 2030 exposure** | the share of the group's own licensed beds sitting in a facility with at least one SPC-1 rated building | `EXPOSED_BED_SHARE` on `estate`. *This is the number that tells a committee whether the slate is a growth plan or a survival plan* |
| **Beds behind it** | the bed count under that share | `EXPOSED_BEDS`, sum |

The two exposure KPIs are **standing facts about the estate**, not scores for a candidate — which is why
they live in the summary block and never on a card.

**Honesty surfaces, each with a home on screen:**

- **The notice bar** (page `footer`) carries everything true for as long as the data is on screen: screen
  not certification · demand estimated · transfer modelled · estate generated · travel mode and "car
  assumed" · the seismic vintage. **Never in the status line** — load progress overwrites it and it never
  reaches anyone.
- **The rule chip** in the header names the allocation rule and the travel measure *in force right now*,
  and the same string is stamped into the export: `Nearest-site allocation · straight line (labelled) ·
  car assumed` or `Nearest-site allocation · Valhalla 3.8.3, self-hosted, CA extract 2026-08-26 · car
  assumed`.
- **Every filtered count keeps its denominator** — `9 of 17 in view`, `418 of 458 competitors`.
- **Every cap says so.** The rail scrolls rather than truncating, and says `17 of 17 shown`. Where a lane
  is capped by a publisher rather than by us, the words are the publisher's: `capped, not complete`.
- **Layers are labelled with their real state** — *off* · *N in view* · *none in this view* ·
  *not mappable* · **`▨ GENERATED`**.

**The export is a slate sheet, not a packet.** One landscape page, dark-on-white whichever theme is on
screen (an `@media print` block forces the light tokens): the ranked table with rank · candidate · unit ·
won · transferred · 2030-held share, the rule chip, every vintage, the generated-lane declaration, and the
limits paragraph. **It is not a narrative evidence document and it is not laid out as one** — no finding
paragraph, no authority citation block, no cohort appendix. `print` (PNG/PDF via `@strata/export`) plus the
`table` CSV that `data-actions` already offers.

---

### 2.6 The one new widget (§10.2 / §10.3) and its named fallback

The registry has no widget that renders an ordered card rail with rank numerals, a multi-segment
decomposition bar and a pin toggle — and, decisively, **`list`/`gallery` emits no trigger**, so the
template's own `rowSelect ⇄ featureSelect` loop cannot be built from it. Rather than fall back to a
generic dashboard, this design invokes the §10.2 escape hatch **once**, and ships a named fallback so the
app builds either way.

> #### New widget — `rank-rail`
>
> - **Registry key:** `rank-rail` (app-local, registered via `<StrataApp registry={{ "rank-rail": RankRail }}>`).
> - **Purpose:** the ranked candidate rail — the app's protagonist. An ordered list of cards, each carrying
>   a rank numeral, a two-segment decomposition bar with a cross-cutting overlay band, its intervals, its
>   generated flag and a pin toggle; a sort control above; a summary slot below.
> - **Props:** `sortOptions {id,label}[]` · `defaultSort` · `segments {field,role,label}[]` ·
>   `overlay {field,role,label,pattern}` · `intervalFields {valueField: ciField}` · `generatedFlag` ·
>   `pinLimit` · `capNotice` · the shared `PanelShell` chrome (`mode`, `defaultWidth`, `resizable`,
>   `minWidth`, `maxWidth`).
> - **Emitted triggers:** `rowSelect` `{oids, zoom:true, popup:true}` on adopt, **`{oids:[]}` on release**
>   (a second click on the adopted card) · `recordsChange` `{widgetId, records}` publishing **the pinned
>   set** as an output data source.
> - **Honored actions:** `flash` (scroll the named record's card into view and pulse it — this is how the
>   map drives the rail) · `filter` (re-scope the rail from the header's `filterChange`) · `showHide`.
> - **`dataSource` shape:** `{ layerId: "candidates" }`; resolved through the standard `DataSource`, never
>   fetching around it.
> - **Visual contract:** `--strata-*` tokens only; states from the theme stylesheet; drives the map only
>   through the store.
> - **THE FALLBACK, named so the app ships on day 1:** a **`table`** bound to the same `candidates` source,
>   with `RANK` as the first column and `WON_EST` / `TRANSFER_EST` / `EXPOSED_SHARE` as numeric columns —
>   it already emits `rowSelect` with adopt/release and honors `viewInTable`, so **C1–C4 wire unchanged** —
>   plus a **`stacked-bar`** beneath it for the adopted candidate and `data-actions` for the pin gesture.
>   What degrades is the per-row bar and the pin toggle; **the silhouette, the rank numerals and the
>   signature loop do not.** Recorded in §7.

No other unshipped capability is assumed anywhere in this design. `placeholder` is not used, because
nothing here needs stubbing.

---

### 2.7 `connections` — twelve wires, every one on a shipped emitter

The floor is three. This design ships **twelve**, and three more widgets link with **no wire at all** via
`dataSource` (`pin-a`, `pin-b`, `kpi-pinned` on `fromWidget:"rail"`; `kpi-*` on `layerId`).

| # | from | trigger | to | action | options | The user-visible behavior |
|---|---|---|---|---|---|---|
| C1 | `rail` | `rowSelect` | `map` | `zoomTo` | `{layerId:"candidates"}` | Click a rank card — the map flies **to that candidate**. Click it again and the fly stops: an empty `oids` is a release |
| C2 | `rail` | `rowSelect` | `map` | `flash` | `{layerId:"candidates"}` | …and the candidate pulses under the halo, so the eye finds it before the fly settles |
| C3 | `map` | `featureSelect` | `rail` | `flash` | — | Click a numbered dot on the map — the rail **scrolls that card into view and pulses it**. This is the loop's other direction, and it is what makes it bidirectional rather than decorative |
| C4 | `map` | `featureSelect` | `acts` | `viewInTable` | — | …and the quick-action menu appears for the selected candidate (zoom · flash · table · export · clear) |
| C5 | `scope` | `filterChange` | `map` | `filter` | `{layerId:"competitors"}` | Narrow to a county or an emergency level and the **supply set on the map re-queries server-side** (`definitionExpression`), it does not fade |
| C6 | `scope` | `filterChange` | `rail` | `filter` | — | …and the slate re-scopes and **renumbers** to match. The rank order is the app, so the rank must follow the scope |
| C7 | `map` | `extentChange` | `kpi-inview` | `showStatistics` | — | Every pan and zoom recomputes **"In view: 9 of 17"** — the cheapest way to make the slate feel live, and it keeps its denominator |
| C8 | `rail` | `recordsChange` | `tray` | `showHide` | `{hidden:false}` | Pin a candidate and the **compare tray opens itself**. Unpin both and it closes |
| C9 | `rail` | `recordsChange` | `kpi-pinned` | `showStatistics` | — | The tray's combined-transfer figure recomputes as pins change — the number a committee argues over when two candidates overlap |
| C10 | `scope` | `filterChange` | — | `setUrlParam` | `{param:"where"}` | The scope round-trips in the URL, so a slate can be **sent to the committee as a link** and open on the same reading |
| C11 | `lens` | `recordsChange` | `rail` | `filter` | — | Pick a published MS-DRG as the demand lens and the slate re-weights and renumbers. Default is **all inpatient**, and the lens names the DRG verbatim as CMS publishes it |
| C12 | `legend` | `categorySelect` | `map` | `filter` | — | The legend **filters rather than fades** — click a class to hide it, shift-click to isolate, `Esc` clears, counts keep `n of N` (house default; wired explicitly so it is not an accident) |

**Emitters used, all shipped:** `table`/`rank-rail` → `rowSelect` · `filter` → `filterChange` · `query` →
`recordsChange` · `map` → `featureSelect`, `extentChange` · `legend` → `categorySelect` ·
`rank-rail` → `recordsChange`. **Nothing is wired to `buttonClick`, `mapClick`, `sketchComplete`,
`viewChange`, `pageChange` or `timer`** — the bus carries those trigger types but the widget emitters are
not yet wired, and a connection that never fires is worse than none.

---

### 2.8 Capability sweep

Every major capability: where this design uses it, or the one-line reason it is deliberately not used.
"Didn't think of it" is not on the list.

| Capability | Used here / deliberately not |
|---|---|
| `map` (StrataMap) | **Used** — the ranked map, 68 % of the body, boxed inside a `section mode:"fixed"` |
| `map.mapControls` — the standard map controls | **Used** — one fixed 32 px cluster top-right; zoom in · zoom out · home \| layers · basemap · legend · full screen; resizable drawers; no tools; MapLibre's own zoom suppressed |
| `legend` (interactive) | **Used** — filters via `definitionExpression`, isolates on shift-click, `Esc` clears, counts keep `n of N` (C12) |
| `layer-panel` | **Not used** — the map-controls drawer already gives visibility and reordering; a second layer surface in a 32 % rail would evict the rank |
| `basemap` (widget) | **Not used as a widget** — reached through the map-controls drawer, which is the house default and ticks the basemap actually in force |
| `measure` · `draw` | **Not used** — this app measures capacity, not geometry. A sketch tool implies a catchment the reader draws, and this app's catchment is computed under a stated rule |
| `status-bar` | **Used** — the coordinate/zoom/CRS readout bottom-right (via `mapControls.scale` + the standard map controls) |
| `bookmarks` | **Not used** — the reading a committee returns to is a *scope*, and C10 already round-trips it in the URL |
| `near-me` · `add-data` · `elevation` | **Not used** — no proximity search (that shape belongs to a different product), no ad-hoc layer loading in a committee-facing surface, no terrain question |
| `table` | **Used as the named fallback** for `rank-rail` (§2.6), and reachable from `data-actions` for a CSV of the slate. **Never the protagonist** — a table-first console reads as case management on people, which this category must not invite |
| `chart` | **Not used** — a chart rail as the navigation belongs to a sibling product; the decomposition renders **inside the ranked card** |
| `carto` | **Not used** — same reason; cross-filtering panels are another product's protagonist |
| `filter` | **Used** — the header scope (county · emergency level · licensed beds), driving both the map and the rail (C5, C6) |
| `query` | **Used** — the demand lens over the published MS-DRG list, publishing its rows as an output (C11) |
| `date-filter` | **Not used** — the app has no time axis. There is deliberately **no "today versus 2030" toggle**: the 2030 status is a published attribute, a column on a card, never a mode of the map |
| `feature-info` | **Used** — the two pin panes in the compare tray, bound `fromWidget:"rail"` with no wiring |
| `data-actions` | **Used** — quick actions on the selected candidate (C4) |
| `text` · `button` · `menu` | `text` **used** (title, purpose line, notice bar). `button`/`menu` **not used** — they do not yet emit `buttonClick` on the bus, and a control that cannot be wired is worse than none |
| `list` / `gallery` | **Not used** — it emits no trigger, so the template's own `rowSelect ⇄ featureSelect` loop cannot be built from it. This is precisely why §2.6 exists |
| `kpi` | **Used** — four, in the rail footer, live via `stat` + `dataSource` |
| `gauge` | **Not used** — a gauge implies a target the app does not have. There is no capital budget in this app and no dial to fill |
| `sparkline` | **Not used** — a sparkline implies a series; every figure here is a single modelled snapshot |
| `stacked-bar` | **Used in the fallback path** (§2.6) for the adopted candidate; in the shipped path the bar lives inside the rank card |
| `share` | **Not used** — C10's `setUrlParam` already gives the link, and an embed snippet on a capital-planning surface invites publication of a generated estate |
| `theme-switch` | **Used** — `initial:"dark"` matching `theme.mode`; light is the committee/print mode |
| `lang-switch` · i18n / bilingual | **Deliberately not used: English-only product decision.** One language, LTR throughout — no locale table, no RTL mirroring, no bilingual field aliases, popup labels, legend labels, KPI captions, chips, export headers or PDF strings |
| `page-nav` / multi-page | **Not used** — one page. The purpose sentence is answerable on the first screen, and a second page would dilute the one thing the template is for |
| `swipe` | **Not used** — a swipe is a before/after device, and this app has no before/after (a sibling owns removal) |
| `controller` | **Not used** — floating tool cards are the launchpad shape; the header is the control surface here |
| `embed` · `video` · `image` | **Not used** — no media in a capital-committee screen |
| `weighted-overlay` | **Not used** — a weights panel would let the reader tune the ranking until it agrees with them. The allocation rule is **stated and fixed**, which is what makes a comparative ranking defensible |
| `analysis` (Turf shell) | **Not used at runtime** — the allocation is precomputed in a build step (§5) so first paint never waits on it and so the routing engine can be swapped without touching the app |
| processing: buffer · hexbin · hotspot · overlay | **Not used** — a buffer ring is another product's signature device; hexbin/hotspot would re-bin published tract geography and lose the join to the demand model |
| Layout: `splitter` | **Used** — the rail/map divider, resizable, `minSizes` set |
| Layout: `panel` | **Not used** — nothing here is a dismissible tool drawer; both sides of the splitter are content |
| Layout: `window` | **Used** — the pin-to-compare tray, `modal:false`, `open:false`, opened by C8 |
| Layout: `views` + `mapState` | **Not used** — a `views` node is a state machine over map states, and every state machine this app could carry (before/after, today/2030) is a device a sibling owns |
| Layout: `grid` · `row` · `column` · `flow-row` · `section` | **Used** — KPI grid, header rows, the map section, the header chip row |
| Layout: `accordion` · `card` · `divider` | `card` **used** inside the rail rows and the tray. `accordion` **used once**, at the small breakpoint, as the header's "What is being ranked" disclosure. `divider` **not used** — the theme's borders carry it |
| Scroll pages | **Not used** — this is an operational surface, `type:"fixed"` all the way down |
| App-shell: `header` · `footer` · `splash` | **All three used** — identity + controls, the notice bar, and a one-screen splash that teaches the idea and carries the scope disclaimer |
| Animation (`animate`, `animateOptions`, `stagger`) | **Used sparingly** — `fly` with a 40 ms `stagger` on the rail's cards so a re-sort visibly **renumbers** rather than silently swapping. Never on the map container |
| `views.autoPlay` | **Not used** — an unattended rotation is a watch-wall device from a different product family; this app is read by a person in a meeting |
| DataSource linking (`sourceId` / `layerId` / `fromWidget`) | **Used heavily** — three widgets link with no `connections` at all |
| `FileDataSource` (CSV/GeoJSON upload) | **Used** — the named upload path for the customer's **own estate register**, which is what makes this app sellable to the buyer of record. Upload-only; nothing is written back |
| `RestDataSource` | **Used** — the CMS JSON API lanes (case mix) behind a build-time cache; at runtime the app reads the cached extract so it makes **no call out of the customer's network** |
| `StreamDataSource` (poll/push) | **Not used** — there is no live lane here, by design. This is a planning clock, not an incident clock |
| Plugin: search / geocode | **Not used for the demo estate.** A geocoder is needed only for the *new-address* candidate mode, and it is named rather than assumed: a **self-hosted Nominatim** behind the perimeter. With none configured the app accepts a pasted lon/lat and says so |
| Plugin: routing + isochrones | **Named, and switchable** — see §2.9. Default: labelled straight line. Deployed: self-hosted OSRM or Valhalla on a named extract |
| Plugin: time slider | **Not used** — no time axis (see `date-filter`) |
| Plugin: status bar | **Used** — see `status-bar` |
| Export / print | **Used** — the one-page slate sheet (§2.5) |
| Atlas / feature report | **Not used** — a per-feature report page is a facility dossier, which is another product's protagonist |
| Arcade (`valueExpression`) | **Used, minimally** — one expression in the `candidates` renderer to band ranks above 9 into a single "10+" class, so the numeral symbology stays legible. No business logic lives in Arcade |
| Structured theme (roles · type scale · motion · states) | **Used** — §2.3, one `primary`, five semantic roles, tokens rather than magic numbers |
| Theme → basemap follow | **Used** — `basemap.follow` pinned to the faint-shading pair `vt-gray` / `vt-gray-dark`; `theme-switch.initial` matches `theme.mode` |
| Writes (`updateRecord`, edit panel, attachments) | **Not used, and cannot be** — this app is read-only analytics. No write path, no per-feature edit, no queue, no case-management surface. It runs identically on Strata Serve and on ArcGIS **because it never writes to either** |

---

### 2.9 The boundaries this design is built inside — restated, in this recipe's own words

These are rules, not prose. They bind the build, the suites and every export.

1. **Never patient-level data**, under any framing — not de-identified, not sampled, not "just for the
   demo". Every figure this app renders comes from a published aggregate or from a model over one. No row
   is ever a person.
2. **A suppressed cell says "suppressed"** — on screen and in every export — and never renders as `0`.
   Three of this app's published lanes suppress, each differently (§4/T10, T11): withheld cells written as
   a literal `"*"`, and rows omitted entirely below a publisher's floor. A total computed over an omitted
   row is a **floor**, and the app labels it as one.
3. **A model-based estimate carries its interval.** `WON_EST` and `TRANSFER_EST` are modelled allocations
   and travel with `± n`; the prevalence lane behind demand publishes a 95 % CI on every measure and it is
   never rendered bare. **A geography the model does not cover reads "no estimate", never `0`.**
4. **A generated lane is labelled generated**, wherever the number appears, and is **never mixed into a
   measured figure.** The estate lane is generated under four conditions, all of which hold: **seeded** ·
   derived from **published facility-type and bed aggregates, never from geometry** · **filtered to
   hospital-type facilities** so a proposed unit cannot attach to a clinic · **labelled on screen**.
5. **Rent, footfall, payback and every other money figure render EMPTY with their citation.** A rent is a
   place-specific value, and producing one would be derivation from geometry — the condition a generated
   lane may not break. **The ranking never touches a money figure**, including the published payment
   columns it could have bound (§2.4).
6. **Analytics only — no write path.** No per-feature edit, no queue, no triage surface, no
   case-management shape anywhere.
7. **A geographic screen, never a certification.** Not a network-adequacy determination, not a provider
   directory, not an appointment-availability or wait-time measure, not a legal determination, **not a
   compliance determination**, and **not a business case of record**. The app reports a published rating
   and a statutory date; it does not assert that any building will close — retrofits complete, plans get
   approved, delays get granted, and **the regulator decides all three**. Every screen and every export
   says so.
8. **Travel names its engine and where it runs**, or it is a labelled straight line.
   - **Default (public demo and first render): a labelled straight-line allocation.** Badged on every
     screen and stamped into every export. **What the simplification costs, stated:** a straight line
     ignores terrain, water and the road network, so it *under*-states travel wherever a mountain, a bay
     or a river sits between an origin and a site — which in California is a large minority of the state.
     A candidate's rank is comparative and the error applies uniformly, but a candidate across a range
     from its demand will rank too high, and the app says so on the card.
   - **Deployed, inside a customer's perimeter: a self-hosted router, named.** **Valhalla 3.8.3** (MIT) or
     **OSRM 5.x** (BSD-2), built on the **Geofabrik `north-america/us/california-latest.osm.pbf`** extract —
     **1,325,644,963 bytes, dated 2026-08-26 00:03:48 GMT** (§4/T13) — running on the customer's own host.
     Valhalla is the recommended build because it publishes its own data vintage
     (`/status?verbose=true` → `tileset_last_modified`) and because `sources_to_targets` takes a **POST
     body**, so a many-origin matrix has no URL-length limit. **A public router receiving the customer's
     estate geography is a security finding, not a rate-limit inconvenience** — the community endpoints are
     demo-only and are never configured for a deployment.
   - **Every travel number says "car assumed."** No vehicle-availability variable is wired in this app;
     the moment one is, the badge changes and the recipe says which variable and from where.
9. **On-prem behind the perimeter.** No keyed provider, no cloud round-trip, no basemap that needs an API
   key. Every lane this app binds is keyless, and the runtime reads a **cached extract** rather than
   calling out — see §5. A source that can only be answered by a live call out of the customer's network
   **disqualifies itself for the deployed product**, and the recipe says so rather than working around it.
10. **Never truncate silently.** The rail scrolls and states `n of n`. Every filtered count keeps its
    denominator. Where a publisher capped the answer, the app uses the publisher's words —
    `capped, not complete` · `measured 268 of 272` · `+N more`.
11. **English only.** The app ships **one language**, LTR throughout: no language switcher, no
    `I18nProvider` locale table, no RTL mirroring, no bilingual field aliases, and no bilingual popup,
    legend or KPI labels. Every label, alias, caption, chip, export header and PDF string is English. The
    capability sweep records it as a decision, not an omission.
12. **Nothing synthesized outside the one declared lane.** A lane with no source renders **empty with its
    citation**, and that finding is part of the product.

---

## 3. Data sources

Everything is **EPSG:4326** on the way in (three of the seven services publish something else; request
`outSR=4326`). **`objectIdFieldName` is `null` on every ArcGIS layer this app binds** — derive the OID from
the field list by `esriFieldTypeOID`, per layer, and never assume `OBJECTID`. Two of the layers below carry
a *different, non-OID* column beside the real one, and one carries **two id systems on the same row**.
Trap numbers `T1…T14` are defined with their literal output in §4 and cited from §5 and §6.

### 3.1 The layers this app binds

| # | Role | Authority | URL | Fields used | Vintage | The trap |
|---|---|---|---|---|---|---|
| 1 | **Supply spine — competing capacity.** The 458 licensed general acute care hospitals the candidates compete with, and the source of every bed count in the app | California Department of Health Care Access and Information (**HCAI**) | `https://services5.arcgis.com/fMBfBrOnc6OOzh7V/arcgis/rest/services/Current_Healthcare_Facility_Listing/FeatureServer/0` | `OSHPD_ID` · `PERM_ID` · `FACILITY_NAME` · `LICENSE_CATEGORY_DESC` · `FACILITY_STATUS_DESC` · `TOTAL_NUMBER_BEDS` · `ER_SERVICE_LEVEL_DESC` · `COUNTY_NAME` · `LATITUDE`/`LONGITUDE` | current listing, re-read **2026-08-26**; 10,961 rows, unchanged | **T1** OID is `ObjectId`, `objectIdFieldName` absent; geometry **wkid 3857** → request `outSR=4326`; `maxRecordCount` **1000**. **T2** the **ids channel returns what you ask for and the feature channel returns 1,000**, with `exceededTransferLimit` `True` on both — page on features. **T3** `COUNTY_NAME` is **bare** (`Trinity`) while every tract layer says `Trinity County`. **T4** capability is a hospital-only attribute: `ER_SERVICE_LEVEL_DESC` is `Not Applicable` on 95.8 % of rows and `TOTAL_NUMBER_BEDS` is null on 82.6 % — **write *not applicable to this facility type*, never `0`** |
| 2 | **The statutory exposure lane — the number that is new.** Facilities carrying at least one building rated **SPC-1** (the Alquist Act's at-risk category) under the 2030 operability deadline | **HCAI** | `https://services5.arcgis.com/fMBfBrOnc6OOzh7V/arcgis/rest/services/SPC_Buildings/FeatureServer/0` | `Facility_Name` · `County_Code` · `Perm_ID` · `SPC_Rating_Display` · `SPC1_Count` · `Latitude`/`Longitude` | ⚠ **rated 2021-12-29** (`editingInfo.lastEditDate`); **43 facilities, 100 SPC-1 buildings** | **T5 — the join key is `PERM_ID`, not `OSHPD_ID`, and the two ids never coincide.** The facility spine carries **both**; `OSHPD_ID` is a 9-digit licence id and `PERM_ID` a 5-digit building-permit id, equal on **0 of 458** hospitals. Joining SPC to the spine on `OSHPD_ID` returns **0 of 43** and reads as "the seismic layer doesn't join". **T6** `Perm_ID` here is a **String**, `PERM_ID` on the spine is an **Integer** — cast, do not compare types. **T7** `SPC_Rating_Display` has exactly **one** distinct value (`SPC-1`): this is the **at-risk subset, not the 1–5 scale** — do not draw a five-class legend. **T8** **3 of the 43 have left the licence register** (16 of the 100 buildings): an inner join drops them silently, an outer join renders three phantom hospitals |
| 3 | **Case mix — the demand lens.** What California's acute hospitals actually do inpatient, by published MS-DRG | US **Centers for Medicare & Medicaid Services** | `https://data.cms.gov/data-api/v1/dataset/690ddc6c-2767-4618-b277-420ffb2bf27c/data` | `Rndrng_Prvdr_CCN` · `Rndrng_Prvdr_Org_Name` · `Rndrng_Prvdr_Zip5` · `Rndrng_Prvdr_State_Abrvtn` · `DRG_Cd` · `DRG_Desc` · `Tot_Dschrgs` | CY2024 release, `modified` **2026-04-23**, annual; **13,302 California rows · 272 CCNs · 410 DRGs** | **T9 — the API silently caps a filtered page at 6,500 rows.** `size=5000` → 5,000; `size=10000` → **6,500**; `size=20000` → **6,500** — all HTTP 200, no error, no flag. Page at ≤5,000 with `offset` until a short page. **T10 — suppression here is row omission, not a sentinel:** the minimum `Tot_Dschrgs` across all 13,302 California rows is exactly **11** and nothing sits below it, so a provider total from this file is a **floor**. **T11** three money columns are published (`Avg_Submtd_Cvrd_Chrg`, `Avg_Tot_Pymt_Amt`, `Avg_Mdcr_Pymt_Amt`) and **this app binds none of them** (§2.4). **T12** it covers **272 of 458** licensed acute hospitals — a "market total" from it is Medicare fee-for-service inpatient at **59.4 %** of licensed hospitals, and the app says so |
| 4 | **The CCN ↔ facility bridge.** Joins the case-mix lane to the California licence spine | US **CMS** | `https://data.cms.gov/data-api/v1/dataset/f6f6505c-e8b0-4d57-b258-e2b94133aaf2/data` | `CCN` · `NPI` · `ORGANIZATION NAME` · `DOING BUSINESS AS NAME` · `CITY` · `STATE` · `ZIP CODE` | monthly, `modified` **2026-08-17**; **553 California rows, 523 NPIs** | **T13 — the CCN is spelled two ways by one publisher.** The case-mix file writes it **zero-padded to six** (`050002`); this file writes it **unpadded** (`50002`). Naive equality across the two resolves **0 of 272** — a *zero* join, which reads as the wrong file rather than a bug; `zfill(6)` resolves **268 of 272**. Field names contain **spaces**. One CCN is **seven characters** (`5203900`) |
| 5 | **Demand — population and the origin geography.** The 9,106-tract California universe and its population | **HCAI** (TIGER 2020 lineage) | `https://services5.arcgis.com/fMBfBrOnc6OOzh7V/arcgis/rest/services/MSSA2024_Tract/FeatureServer/0` | `GEOID` · `COUNTY` · `TRACK_POP` · `DEFINITION` · `INTPTLAT`/`INTPTLON` | `lastEditDate` **2024-06-20**; **9,106 tracts, `sum(TRACK_POP)` = 38,589,882** | **T14** OID is `FID`; served **wkid 4269** (NAD83) → request `outSR=4326`. **`AREA_SQMI` is a String** — `orderBy`, `where >` and `outStatistics max()` all lie about it; this app does not bind it. **`INTPTLAT`/`INTPTLON` are TIGER *geometric* internal points, not population-weighted** — see the origin policy below |
| 6 | **Demand — need.** Model-based small-area prevalence, used to weight a tract's demand for the selected service line | US **CDC**, Division of Population Health | `https://services3.arcgis.com/ZvidGQkLaDJxRSJ2/arcgis/rest/services/PLACES_LocalData_for_BetterHealth/FeatureServer/3` | `TractFIPS` · `TotalPopulation` · `CHD_CrudePrev`/`_Crude95CI` · `DIABETES_*` · `COPD_*` (40 measures available) | 2024 release; **9,070 California tracts** | The service says **MODEL-BASED ESTIMATES** in its own description. **All 40 measures publish a 95 % CI and all 40 are populated on all 9,070 California tracts** — there is no excuse for a bare value here. The CI is a **String** of the form `"( 5.0,  6.4)"` with variable padding — parse it, do not assume two numeric fields. **PLACES omits 36 of the 9,106 tracts** (water, zero-population and institutional): those render **"no estimate"**, never `0`. Layer 1 renames the settlement field and layer 4 has no `StateAbbr` — bind **layer 3** |
| 7 | **Frame — counties, and the name reconciliation.** | **HCAI** (TIGER 2020) | `https://services5.arcgis.com/fMBfBrOnc6OOzh7V/arcgis/rest/services/CA_Counties/FeatureServer/15` | `GEOID20` · `NAME20` · `NAMELSAD20` | `lastEditDate` **2023-04-17**; 58 rows | **This is the layer that fixes T3** — it carries **both** name forms on one row: `NAME20` = `Yuba` matches the facility spine, `NAMELSAD20` = `Yuba County` matches the tract layers. ⚠ **the service has no layer 0** — the only layer is **15**, and its name (`tl_2020_06_county20`) differs from the service name |
| 8 | **Travel.** The allocation rule's measure | OpenStreetMap contributors · Valhalla (MIT) / OSRM (BSD-2) · Geofabrik extract | *self-hosted*; extract `https://download.geofabrik.de/north-america/us/california-latest.osm.pbf` | — | extract **2026-08-26 00:03:48 GMT**, 1,325,644,963 bytes | Community endpoints are **demo-only and disqualified for a deployment** — every request sends origin and destination coordinates out of the customer's network. See §2.9 rule 8 |

### 3.2 The generated lane — one, declared

| Lane | Rule |
|---|---|
| **The group's own estate** (`estate`) and the candidate slate derived from it (`candidates`) | **GENERATED, under four conditions, all of which hold.** **Seeded** — a fixed seed in `scripts/build-slate.mjs`, so the demo is reproducible to the row. **Derived from published aggregate figures, never from geometry** — the estate's size and shape come from HCAI's own published distribution (458 licensed general acute care hospitals holding **84,754** licensed beds; a 12-site group at the observed mean bed count), not from anything read off a map. **Filtered** to `LICENSE_CATEGORY_DESC = 'General Acute Care Hospital'` so a proposed inpatient unit cannot attach to a dialysis or community clinic. **Labelled on screen as generated** — a `▨ GENERATED` chip on every card, in the legend, in the KPI block and in every export. **Never mixed into a measured figure**: the competitor set, the bed counts, the SPC-1 ratings, the case mix and the population are all measured, and the app never sums a generated figure into a measured one |
| **The customer's real estate** | **Upload-only** (`FileDataSource`, CSV/GeoJSON). Never synthesised, never shipped, never written back. This is the path that makes the app sellable to the buyer of record, and it is named from the first sketch rather than bolted on |

### 3.3 The lanes that render EMPTY, with their citation

**A lane with no source renders empty and says so on screen. None of these is generated, and the design was
built around their absence rather than discovering it in §4.**

| Lane | Why it is empty | What the app shows |
|---|---|---|
| **Rent · footfall · payback · capital cost · dollar return** | A rent is a *place-specific* value; producing one would be derivation from geometry, which a generated lane may not do | The money slot on every card reads **"not published — the ranking is computed on modelled demand and internal transfer only"**, and no sort option touches a money figure |
| **California's own per-facility utilisation** (the state's Hospital Annual Utilization Report — bed classifications, occupancy, discharges, patient days, licensed emergency services) | The publishing hosts answer **HTTP 403** to every request from outside the state (§4/T15). It is *strictly better* than the federal substitute — all payers rather than Medicare only, licensed-bed reporting rather than Medicare bed-days — **and it cannot be fetched** | The utilisation slot names the state series, states that it is reachable **inside the customer's perimeter and not from a build machine outside it**, and offers the same upload path as the estate |
| **The complete SPC/NPC + collapse-probability building file** (Structural *and* Nonstructural Performance Category per building, plus a HAZUS collapse probability — the file the 2030 term deserves) | Same block: **HTTP 403** at the dataset page, the CKAN API, `datastore_search` **and** the direct resource download, from both a browser user agent and `curl` (§4/T15). Its metadata is readable on a state mirror and confirms it was refreshed **2026-08-26** under **CC-BY** — but the mirror publishes **no column names and no rows**, so **no column name from it enters this design** | The card's 2030 band renders from the readable substitute — the **SPC-1 subset, 43 facilities, rated 2021-12-29** — and says exactly that. **The NPC half of the statutory test is absent and the card says "NPC: not published to this app"**, never `0` and never "compliant" |
| **Observed patient origin** (which places actually send a facility its inpatients) | Two reasons, and the second is the load-bearing one. (a) The one machine-bindable federal origin file withholds **87.8 %** of California (§4/T16). (b) It is **the observed inbound origin distribution of an existing facility** — the protagonist of a different product in this family — and this app measures **from a candidate outward**, not from a facility inward | Not bound at all. §4/T16 records the probe so no later pass re-runs it, and the app's transfer figure is a **modelled allocation** that says so on every card |
| **Vehicle availability** | No vehicle-availability variable is wired in this app | Every travel number says **"car assumed"** |
| **Live bed or staffing status** | Out of scope, not synthetic. This is a **planning clock**, not an incident clock | No live lane exists in the app at all |

### 3.4 The origin policy, and what it costs

**No population-weighted tract centroid is published anywhere in this substrate.** The tract layer's
`INTPTLAT`/`INTPTLON` are TIGER **geometric** internal points, and in a large rural tract the geometric
point can sit tens of miles from where anyone lives. This app therefore:

- allocates demand from the **tract internal point**, because that is what is published; and
- **badges every number produced from it**, in the rail footer and in the export:
  *"origins: tract internal points (TIGER) — not population-weighted"*.

**Why that is tolerable here and would not be everywhere.** This app's answer is a **rank**, and the origin
error applies to every candidate under one rule, so the *order* is far more robust than any absolute
figure — which is also why no absolute figure on a card is presented without its interval. It is stated
rather than hidden because a reader who does not know the origin policy cannot know which of the two the
number in front of them is.

### 3.5 Attribution

`copyrightText` is **empty on both HCAI service roots and on the county layer**, so attribution is authored
from the publishing agency rather than read from the wire. The block, in full:

> California Department of Health Care Access and Information (HCAI) · US Centers for Medicare & Medicaid
> Services (CMS) · US Centers for Disease Control and Prevention (CDC PLACES) · US Census Bureau (TIGER) ·
> OpenStreetMap contributors, routed with Valhalla / OSRM — each with **"no warranty; screening use only."**

CMS publishes its own line (`usa.gov/government-works`, public domain) and CDC PLACES publishes
*"Division of Population Health, National Center for Chronic Disease Prevention and Health Promotion,
Centers for Disease Control and Prevention, Atlanta, GA"* — both are used **verbatim**.

### 3.6 CORS and sovereignty

Every host this app reads is browser-reachable with an `Origin` header, probed as such (§4/T17): the three
HCAI layers, the county layer and CDC PLACES all answer `Access-Control-Allow-Origin: *` on both GET and
preflight; the three CMS endpoints **echo the Origin** on both. **Nothing here needs a key.**

For a deployment, that is not the end of it: the app's runtime reads a **build-time cached extract** of
every lane (§5), so a customer install makes **no outbound call at all** — not to HCAI, not to CMS, not to
a router, not to a basemap CDN. The basemap tiles ship from the customer's own tile cache or from a
self-hosted OSM style; the router is self-hosted; the case-mix and facility extracts are refreshed by a
scheduled job the customer runs. **A lane that can only be answered by a live call out of the customer's
network disqualifies itself for the deployed product**, and this design has none.

---

## 4. Verify each URL first (terminal) — literal output, complete in this file

Every command below was run on **2026-08-26** from a Windows/Git-Bash terminal (Python 3.12 `urllib`,
schannel TLS) and **every block is literal output, not a summary.** Traps are numbered `T1…T17` and cited
from §3, §5 and §6. `curl` equivalents are given; the outputs are the ones the runs actually returned.

```bash
HCAI=https://services5.arcgis.com/fMBfBrOnc6OOzh7V/arcgis/rest/services
PLACES=https://services3.arcgis.com/ZvidGQkLaDJxRSJ2/arcgis/rest/services/PLACES_LocalData_for_BetterHealth/FeatureServer/3
CMS=https://data.cms.gov/data-api/v1/dataset
```

### 1 · The supply spine — identity, counts, capability · **T1 T2 T3 T4**

```
### PROBE  HCAI Current_Healthcare_Facility_Listing   (2026-08-26)
curl -s "$HCAI/Current_Healthcare_Facility_Listing/FeatureServer/0?f=json"
  objectIdFieldName=None  esriFieldTypeOID=['ObjectId']  maxRecordCount=1000  sr={'wkid': 102100, 'latestWkid': 3857}
  fields: OSHPD_ID PERM_ID FACILITY_NAME LICENSE_NUM FACILITY_LEVEL_DESC DBA_ADDRESS1 DBA_CITY
          DBA_ZIP_CODE COUNTY_CODE COUNTY_NAME ER_SERVICE_LEVEL_DESC TOTAL_NUMBER_BEDS
          FACILITY_STATUS_DESC FACILITY_STATUS_DATE LICENSE_TYPE_DESC LICENSE_CATEGORY_DESC
          LATITUDE LONGITUDE ObjectId

  where 1=1                                                                        -> {"count": 10961}
  where FACILITY_STATUS_DESC='Open'                                                -> {"count": 10946}
  where LICENSE_CATEGORY_DESC='General Acute Care Hospital'                        -> {"count": 458}
  where LICENSE_CATEGORY_DESC='General Acute Care Hospital' AND FACILITY_STATUS_DESC='Open'
                                                                                   -> {"count": 454}
  where ER_SERVICE_LEVEL_DESC='Emergency - Comprehensive'                          -> {"count": 9}
  where COUNTY_NAME='Trinity'                                                      -> {"count": 2}      <- BARE
  where COUNTY_NAME='Trinity County'                                               -> {"count": 0}      <- the tract layers' form
  outStatistics sum(TOTAL_NUMBER_BEDS), count(OSHPD_ID) on GACH
                                                     -> [{"attributes": {"beds": 84754, "n": 458}}]

-- REAL PAGE SIZE ---------------------------------------------------------------
  asked 1000  -> ids  1000 (exceeded=True)   features  1000 (exceeded=True)
  asked 2000  -> ids  2000 (exceeded=True)   features  1000 (exceeded=True)
  asked 5000  -> ids  5000 (exceeded=True)   features  1000 (exceeded=True)

-- VALUE SHAPE ------------------------------------------------------------------
  distinct ER_SERVICE_LEVEL_DESC -> ['Emergency - Basic', 'None', 'Emergency - Comprehensive',
                                     'Emergency - Standby', 'Not Applicable']
  where ER_SERVICE_LEVEL_DESC='Not Applicable'  -> {"count": 10503}    (95.8 % of all rows)
  where TOTAL_NUMBER_BEDS IS NULL               -> {"count": 9052}     (82.6 % of all rows)
```

**T1** — `objectIdFieldName` is **absent**; the real OID is **`ObjectId`**, derived from the field list by
`esriFieldTypeOID`. Geometry is served **wkid 3857**; request `outSR=4326`.
**T2** — the **ids channel returns what you asked for (5,000) and the feature channel returns 1,000**, with
`exceededTransferLimit` `True` on **both**, so the flag cannot tell them apart. Page on **features**, with
`resultOffset`, until a short page comes back; assert the total against `returnCountOnly`. Eleven pages.
**T3** — `COUNTY_NAME` is **bare**. Command 7 supplies the layer that reconciles it.
**T4** — **capability is a hospital-only attribute, and a zero is a different claim from a blank.** Render
the words *not applicable to this facility type*; never let either field reach a numeric formatter.

### 2 · The statutory exposure lane — the whole layer · **T7**

```
### PROBE  HCAI SPC_Buildings   (2026-08-26)
curl -s "$HCAI/SPC_Buildings/FeatureServer?f=json"
  layers: [(0, 'SPC_Buildings')]   tables: []
  copyrightText: ''    serviceDescription: ''
curl -s "$HCAI/SPC_Buildings/FeatureServer/0?f=json"
  name='SPC_Buildings'  geom=esriGeometryPoint  objectIdFieldName=None  typedOID=['ObjectId']
  maxRecordCount=2000   sr={'wkid': 102100, 'latestWkid': 3857}
  editingInfo: {'lastEditDate': 1640806616010, 'schemaLastEditDate': 1640806616010,
                'dataLastEditDate': 1640806616010}          =  2021-12-29T19:36:56Z
  fields: [('Facility_Name','String'), ('County_Code','String'), ('Perm_ID','String'),
           ('Perm_ID_Display','String'), ('SPC_Rating_Display','String'), ('SPC1_Count','Integer'),
           ('Latitude','Double'), ('Longitude','Double'), ('ObjectId','OID')]
  where 1=1 -> {"count": 43}
  sample: {"Facility_Name":"Alameda Hospital","County_Code":"01 - Alameda","Perm_ID":"11210",
           "Perm_ID_Display":"Perm-ID-11210","SPC_Rating_Display":"SPC-1","SPC1_Count":2,
           "Latitude":37.7626572,"Longitude":-122.2538986,"ObjectId":1}

-- the whole layer, paged --------------------------------------------------------
  rows returned          : 43
  sum(SPC1_Count)        : 100
  distinct SPC_Rating_Display : ['SPC-1']                   <<< ONE value, not a 1-5 scale
  SPC1_Count distribution: {1:20, 2:10, 3:4, 4:2, 5:5, 6:1, 9:1}
  counties               : 18   {'19 - Los Angeles':16, '01 - Alameda':3, '36 - San Bernardino':3,
                                 '43 - Santa Clara':3, '56 - Ventura':3, '12 - Humboldt':2,
                                 '33 - Riverside':2, '13 - Imperial':1, '14 - Inyo':1, '21 - Marin':1}
  Perm_ID null/blank     : 0

-- paging: the whole layer fits in one call -------------------------------------
  ids asked 1000  -> 43 ids       exceededTransferLimit=None
  features asked 1000 -> 43       exceededTransferLimit=None
  ids asked 5000  -> 43 ids       exceededTransferLimit=None

-- the published remediation ladder, for context --------------------------------
  SPC1_Buildings_2001/FeatureServer/0  -> {"count": 321}   OID ['FID']   lastEditDate 2017-03-23
  SPC1_Buildings_2017/FeatureServer/0  -> {"count":  91}   OID ['FID']   lastEditDate 2017-03-23
```

**T7 — `SPC_Rating_Display` has exactly ONE distinct value.** This is the **SPC-1 at-risk subset**, not the
statute's 1–5 scale. Do not draw a five-class legend, do not describe it as "the seismic rating layer", and
**do not let its absence be read as compliance**: a hospital not in these 43 rows is a hospital this layer
says nothing about. The 2030-compliant categories are SPC 3, 4, 4D and 5 and the compliant nonstructural
category is NPC 5; **neither appears anywhere in the machine-readable substrate** (see command 13).

### 3 · The join — and the id that looks right and returns zero · **T5 T6 T8**

```
### PROBE  SPC_Buildings x Current_Healthcare_Facility_Listing   (2026-08-26)

-- the obvious key, and it is wrong ---------------------------------------------
  where OSHPD_ID IN ('11210','11288', ... 43 values)          -> 0 features
  Perm_ID x OSHPD_ID direct match: 0 of 43

-- OSHPD_ID and PERM_ID are two id systems on one row ----------------------------
  spine field types: [('OSHPD_ID','Integer'), ('PERM_ID','Integer'), ('LICENSE_NUM','String'),
                      ('COUNTY_CODE','Integer'), ('TOTAL_NUMBER_BEDS','Integer')]
  sample (OSHPD_ID, PERM_ID) over the 458 GACH:
      (106010042, 10041) (106010735, 11210) (106010739, 11214) (106010776, 11242) (106010811, 11268)
  OSHPD_ID == PERM_ID on : 0 of 458
  PERM_ID null on GACH   : 8   ['GLENN MEDICAL CENTER',
                                'HENRY MAYO NEWHALL MEMORIAL HOSPITAL D/P APH',
                                'CITY OF HOPE ORANGE COUNTY CANCER SPECIALTY HOSPITAL',
                                'PACIFIC GARDENS MEDICAL CENTER', 'OLYMPIA MEDICAL CENTER',
                                'DOCS SURGICAL HOSPITAL', 'PORTERVILLE DEVELOPMENTAL CENTER',
                                'VENTURA COUNTY MEDICAL CENTER INPATIENT D/P APH']
  PERM_ID appearing more than once on GACH : {}        <- unique where present

-- the key that works ------------------------------------------------------------
  where PERM_ID IN (11210, 11288, ... )                        -> 40 features
  PERM_ID x PERM_ID match: 40 facilities of 43
  MISSING: ['10180', '11792', '12024']
     10180  The General Hospital           SPC1_Count 5   12 - Humboldt
     11792  Community Hospital Long Beach  SPC1_Count 9   19 - Los Angeles
     12024  Docs Surgical Hospital         SPC1_Count 2   19 - Los Angeles
  register lookup of those three ids, no status filter          -> []
  license categories of the 40 matches : {'General Acute Care Hospital': 40}
  statuses of the 40 matches           : {'Open': 40}
  ER levels of the 40 matches          : {'Emergency - Basic': 31, 'None': 5,
                                          'Emergency - Comprehensive': 2, 'Emergency - Standby': 2}
  sum(TOTAL_NUMBER_BEDS) over the 40   : 10567      (null on 0 of the 40)
  sample matched: {"OSHPD_ID":106010735,"PERM_ID":11210,"FACILITY_NAME":"ALAMEDA HOSPITAL",
                   "LICENSE_CATEGORY_DESC":"General Acute Care Hospital","FACILITY_STATUS_DESC":"Open",
                   "TOTAL_NUMBER_BEDS":101,"ER_SERVICE_LEVEL_DESC":"Emergency - Basic",
                   "COUNTY_NAME":"Alameda"}
```

**T5 — the join key is `PERM_ID`, not `OSHPD_ID`, and the wrong choice returns a clean zero.** The spine
carries **both** ids on every row: `OSHPD_ID` is the 9-digit licence id and `PERM_ID` the 5-digit
building-permit id, and they are **equal on 0 of 458** hospitals. `OSHPD_ID` is the id every other lane in
this substrate uses, so it is the one a builder reaches for first — and it returns `0 of 43`, which reads
as *"the seismic layer doesn't join"* rather than *"you used the wrong id"*.
**T6** — `Perm_ID` is a **String** on the seismic layer and `PERM_ID` an **Integer** on the spine. Cast
explicitly on one side; do not rely on the server coercing a quoted `IN` list.
**T8 — 3 of the 43 have left the licence register**, carrying **16 of the 100 SPC-1 buildings** with them.
An inner join drops them **silently**; an outer join renders **three phantom hospitals**. The app keeps
them, in a separate class, labelled *"rated 2021; no longer in the current licence register"*.

**The exposure arithmetic this app's header KPI is built on, in full:**

```
  California licensed general acute care hospitals            458
  their licensed beds                                      84,754
  facilities with >=1 SPC-1 rated building (rated 2021)        43
  SPC-1 rated buildings                                       100
  of the 43, still in the current licence register             40   (3 gone, 16 buildings)
  licensed beds in those 40                                10,567
  => 12.47 % of California's licensed acute beds sit in a facility
     with at least one building the state rated at risk of collapse
  of the 40: 2 hold one of California's 9 comprehensive emergency departments
```

### 4 · Case mix — the demand lens · **T12**

```
### PROBE  CMS Medicare Inpatient Hospitals - by Provider and Service   (2026-08-26)
curl -s "$CMS/690ddc6c-2767-4618-b277-420ffb2bf27c/data/stats"
  {"found_rows": 145879, "total_rows": 145879}
curl -s "$CMS/690ddc6c-2767-4618-b277-420ffb2bf27c/data?size=1"
  columns: ['Rndrng_Prvdr_CCN','Rndrng_Prvdr_Org_Name','Rndrng_Prvdr_City','Rndrng_Prvdr_St',
            'Rndrng_Prvdr_State_FIPS','Rndrng_Prvdr_Zip5','Rndrng_Prvdr_State_Abrvtn',
            'Rndrng_Prvdr_RUCA','Rndrng_Prvdr_RUCA_Desc','DRG_Cd','DRG_Desc','Tot_Dschrgs',
            'Avg_Submtd_Cvrd_Chrg','Avg_Tot_Pymt_Amt','Avg_Mdcr_Pymt_Amt']
  filter[a][path]=Rndrng_Prvdr_State_Abrvtn&filter[a][operator]==&filter[a][value]=CA  (stats)
  -> {"found_rows": 13302, "total_rows": 145879}

-- paged in full ------------------------------------------------------------------
  CA rows paged      : 13302
  distinct CA CCNs   :   272
  distinct DRGs      :   410
  CCN length distribution: {6: 272}      CCN sample: ['050002','050006','050007','050008','050009','050013']
  Tot_Dschrgs  min/max/sum : 11 / 2399 / 462315
  top CA DRGs by discharges:
     71060  SEPTICEMIA OR SEVERE SEPSIS WITHOUT MV >96 HOURS WITH MCC
     26610  HEART FAILURE AND SHOCK WITH MCC
     13549  SEPTICEMIA OR SEVERE SEPSIS WITHOUT MV >96 HOURS WITHOUT MCC
     12929  RESPIRATORY INFECTIONS AND INFLAMMATIONS WITH MCC
     12363  SIMPLE PNEUMONIA AND PLEURISY WITH MCC
      9630  MISCELLANEOUS DISORDERS OF NUTRITION, METABOLISM, FLUIDS AND ELECTROLYTES WITH MCC
  provider discharge totals: min 13   median ~941   max 15641
  sample row: {"Rndrng_Prvdr_CCN":"050002","Rndrng_Prvdr_Org_Name":"St Rose Hospital",
               "Rndrng_Prvdr_City":"Hayward","Rndrng_Prvdr_Zip5":"94545","DRG_Cd":"177",
               "DRG_Desc":"RESPIRATORY INFECTIONS AND INFLAMMATIONS WITH MCC","Tot_Dschrgs":"22", ...}
  release: modified 2026-04-23   temporal 2013-01-01/2024-12-31   accrualPeriodicity R/P1Y
```

**T12 — coverage is 272 of California's 458 licensed acute hospitals (59.4 %).** This file is Medicare
fee-for-service inpatient, so it is a *lens on demand*, not a market total, and **the app says so beside
the lens control** rather than in a footnote. **Every value arrives as a string.**

### 5 · The silent page cap — and it is new · **T9**

```
### PROBE  CMS data-api page size, filtered to California   (2026-08-26)
  asked size=1000   -> HTTP 200  rows=1000  bytes=  587881
  asked size=5000   -> HTTP 200  rows=5000  bytes= 2943163
  asked size=10000  -> HTTP 200  rows=6500  bytes= 3831806     <<< SILENT CAP
  asked size=20000  -> HTTP 200  rows=6500  bytes= 3831806     <<< SILENT CAP
```

**T9 — the API caps a filtered page at 6,500 rows with HTTP 200, no error envelope and no flag.** A loader
that asks for 20,000 and trusts the answer publishes **6,500 of 13,302 rows as if it were the whole
state** — a 51 % answer that looks complete. **Page at ≤5,000 with `offset` until a short page comes back,
and assert the total against `/stats`.**

### 6 · Suppression, and the money columns this app does not bind · **T10 T11**

```
### PROBE  suppression encoding in the case-mix file   (2026-08-26)
  non-numeric Tot_Dschrgs values across all 13,302 CA rows : none
  min(Tot_Dschrgs)                                          : 11
  rows with Tot_Dschrgs < 11                                : 0
```

**T10 — suppression here is ROW OMISSION, not a sentinel.** Nothing is written as `*`, `-999` or null:
a DRG a hospital performed fewer than eleven of simply **has no row**. So a provider's total from this file
is a **floor**, never a total, and the app labels it one. This is the fifth distinct suppression encoding
recorded across this substrate, and the most dangerous, because **there is nothing in the response to
notice.**

**T11** — the file publishes `Avg_Submtd_Cvrd_Chrg`, `Avg_Tot_Pymt_Amt` and `Avg_Mdcr_Pymt_Amt`. They were
probed (values present and numeric on every row) and **this app binds none of them.** §2.9 rule 5: the
ranking never touches a money figure, and a half-rendered money column invites the reader to finish the
business case in their head.

### 7 · The CCN bridge — one publisher, two spellings, a ZERO join · **T13**

```
### PROBE  CMS Hospital Enrollments   (2026-08-26)
  stats -> {"found_rows": 9161, "total_rows": 9161}
  columns: ['ENROLLMENT ID','ENROLLMENT STATE','PROVIDER TYPE CODE','PROVIDER TYPE TEXT','NPI',
            'MULTIPLE NPI FLAG','CCN','ASSOCIATE ID','ORGANIZATION NAME','DOING BUSINESS AS NAME',
            'INCORPORATION DATE','INCORPORATION STATE','ORGANIZATION TYPE STRUCTURE', ...,
            'ADDRESS LINE 1','CITY','STATE','ZIP CODE','PRACTICE LOCATION TYPE',
            'SUBGROUP - ACUTE CARE', ...]                     <- field names contain SPACES
  filter STATE='CA'                     -> 553 rows
  CCN length distribution               -> {5: 400, 6: 152, 7: 1}
  CCN sample                            -> ['50128','53300','50060','54078','52037','50056', ...]
  is '050002' present verbatim?  False        is '50002'?  True
  distinct NPIs 523   distinct CCNs 553
  the 7-character CCN                   -> ('5203900', 'THC - ORANGE COUNTY LLC',
                                            'PART A PROVIDER - HOSPITAL')

-- the join, measured both ways --------------------------------------------------
  case-mix CCNs                                    : 272
  naive equality against Hospital Enrollments      :   0        <<< A ZERO JOIN
  after zfill(6) on the enrollments side           : 268
  case-mix CCNs still unresolved                   : ['050125','050570','050589','050785']
     Regional Medical Center Of San Jose · Uci Health-Fountain Valley ·
     Uci Health-Placentia Linda · Docs Surgical Hospital
  release: modified 2026-08-17   accrualPeriodicity R/P1M
```

**T13 — the CCN is spelled two ways by one publisher, and the mismatch resolves to ZERO, not to "sparse".**
The case-mix file zero-pads to six (`050002`); Hospital Enrollments does not (`50002`). A zero join reads
as *"I fetched the wrong file"* and gets debugged in the wrong place. `zfill(6)` on the unpadded side
resolves **268 of 272**; the four residuals are named above and are carried as *unresolved*, never dropped.

**One facility fails every join in this substrate, and it is worth naming as a test case.** `DOCS SURGICAL
HOSPITAL` is (a) in the licence register with a **null `PERM_ID`**, (b) absent from the SPC join on
`PERM_ID` although it holds two SPC-1 buildings, (c) present in the case-mix file as CCN `050785`, and
(d) absent from Hospital Enrollments. **A pipeline that inner-joins drops it four times without a
message.** §6's suite asserts it survives to the slate as an explicitly incomplete row.

### 8 · Demand — population and the origin geography · **T14**

```
### PROBE  HCAI MSSA2024_Tract   (2026-08-26)
  objectIdFieldName=None   typedOID=['FID']   maxRecordCount=2000   sr={'wkid':4269,'latestWkid':4269}
  editingInfo: {'lastEditDate': 1718842188307, ...}    = 2024-06-20
  fields: FID STATEFP GEOID MSSA_ID MSSA_NAME COUNTY CNTY_FIPS ALAND AWATER AREA_SQMI(String!)
          MSSA_AREA MSSA_POP TRACK_POP INTPTLAT(String) INTPTLON(String) TRACTCE DEFINITION
  where 1=1                                   -> {"count": 9106}
  outStatistics sum(TRACK_POP), count(GEOID)  -> [{"attributes": {"pop": 38589882, "n": 9106}}]
  sample: {"GEOID":"06029004402","MSSA_ID":"029.2","MSSA_NAME":"Delano city, Wasco city",
           "COUNTY":"Kern County","TRACK_POP":5204,"INTPTLAT":"+35.5917343",
           "INTPTLON":"-119.3337642","DEFINITION":"Urban"}
```

**T14** — OID is **`FID`**; served **wkid 4269** → request `outSR=4326`. `AREA_SQMI` is a **String**, so
`orderBy`, `where >` and even `outStatistics max()` lie about it — **this app does not bind it**.
`INTPTLAT`/`INTPTLON` are TIGER **geometric** internal points, not population-weighted; the origin policy
and what it costs are stated in §3.4 and badged on screen.

### 9 · Demand — need, with its interval

```
### PROBE  CDC PLACES /3 (Tracts)   (2026-08-26)
  where StateAbbr='CA'  -> {"count": 9070}
  sample: {"TractFIPS":"06001400100","TotalPopulation":3038,
           "CHD_CrudePrev":5.6,      "CHD_Crude95CI":"( 5.0,  6.4)",
           "DIABETES_CrudePrev":9.8, "DIABETES_Crude95CI":"( 8.6, 11.4)",
           "COPD_CrudePrev":3.8,     "COPD_Crude95CI":"( 3.2,  4.5)"}
  serviceDescription: "...this service provides Centers for Disease Control and Prevention (CDC)
                       MODEL-BASED ESTIMATES for 40 chronic disease and other health related
                       measures at county, place, census tract, and ZCTA levels."
  copyrightText: "Division of Population Health, National Center for Chronic Disease Prevention and
                  Health Promotion, Centers for Disease Control and Prevention, Atlanta, GA"
```

The publisher calls it model-based in its own description, all 40 measures publish a 95 % CI, and the CI is
a **String** with variable internal padding — parse it. **9,070 of the tract layer's 9,106**: the 36
missing tracts render **"no estimate"**, never `0`.

### 10 · Frame — the county-name reconciliation

```
### PROBE  HCAI CA_Counties   (2026-08-26)
  .../CA_Counties/FeatureServer/15   name='tl_2020_06_county20'   objectIdFieldName=None
  typedOID=['FID']    where 1=1 -> {"count": 58}
  fields: FID STATEFP20 COUNTYFP20 COUNTYNS20 GEOID20 NAME20 NAMELSAD20 LSAD20 CLASSFP20 MTFCC20
          CSAFP20 CBSAFP20 METDIVFP20 FUNCSTAT20 ALAND20 AWATER20 INTPTLAT20 INTPTLON20
```

⚠ **The service has no layer 0** — the only layer is **15**, and its name differs from the service name.
`NAME20` matches the facility spine's bare form and `NAMELSAD20` matches the tract layers' long form, on
the same row: **this is what fixes T3.**

### 11 · Routing — the engine, the extract, and where it runs

```
### PROBE  the self-hosted substrate   (2026-08-26)
curl -sI https://download.geofabrik.de/north-america/us/california-latest.osm.pbf
  -> HTTP 200   Content-Length=1325644963   Last-Modified=Wed, 26 Aug 2026 00:03:48 GMT
                Content-Type=application/octet-stream
curl -s https://download.geofabrik.de/north-america/us/california-updates/state.txt
  -> # original OSM minutely replication sequence number 7258624
     timestamp=2026-08-25T20:21:40Z    sequenceNumber=4891

### PROBE  Valhalla — it publishes its own data vintage; OSRM does not
curl -s https://valhalla1.openstreetmap.de/status?verbose=true
  -> {"version":"3.8.3-49cd28b","tileset_last_modified":1787731342,          = 2026-08-26T08:02:22Z
      "available_actions":["tile","status","centroid","expansion","transit_available",
       "trace_attributes","trace_route","isochrone","optimized_route","sources_to_targets",
       "height","route","locate"]}
curl -s -X POST https://valhalla1.openstreetmap.de/sources_to_targets \
     -H 'Content-Type: application/json' -d '{"sources":[...],"targets":[...],"costing":"auto"}'
  -> {"sources_to_targets": [[{"from_index":0,"to_index":0,"time":729,"distance":6.902,...},
                              {"from_index":0,"to_index":1,"time":671,"distance":6.928,...}]], ...}
curl -s https://router.project-osrm.org/nearest/v1/driving/-121.4944,38.5816
  -> {"code":"Ok","waypoints":[{"nodes":[...],"location":[-121.49441,38.581603],
      "name":"9th Street", ...}]}      -- no version, no data timestamp anywhere in the API
```

**The routing statement this recipe owes, in full.** The deployed engine is **Valhalla 3.8.3** (MIT) or
**OSRM 5.x** (BSD-2), **self-hosted on the customer's own host**, built from the Geofabrik
`north-america/us/california-latest.osm.pbf` extract measured above — **1.23 GiB, dated 2026-08-26** — with
minutely replication available from the same directory. Valhalla is recommended: it **publishes its own
tileset date**, which the app reads and prints beside every travel number, and its `sources_to_targets`
takes a **POST body**, so a many-origin matrix has no URL-length ceiling. The community endpoints above
were probed to characterise the engines and are **demo-only**: every request sends origin and destination
coordinates out of the customer's network, which in a health deployment is a security finding. **With no
engine configured the app allocates on a labelled straight line and says so on every screen and in every
export** — and §2.9 rule 8 states what that costs.

### 12 · CORS, probed **with** an `Origin` header · **T17**

```
### PROBE  CORS, Origin: http://localhost:8060   (2026-08-26)
  HOST                     GET  ACAO                      OPTIONS  ACAO
  HCAI SPC_Buildings       200  '*'                        200     '*'
  HCAI facility spine      200  '*'                        200     '*'
  HCAI MSSA2024_Tract      200  '*'                        200     '*'
  HCAI CA_Counties/15      200  '*'                        200     '*'
  CDC PLACES /3            200  '*'                        200     '*'
  CMS case mix             200  'http://localhost:8060'    200     'http://localhost:8060'
  CMS enrollments          200  'http://localhost:8060'    200     'http://localhost:8060'
  CMS service area         200  'http://localhost:8060'    200     'http://localhost:8060'
  Valhalla status          200  '*'                        204     '*'
```

**T17** — every host is browser-reachable; the ArcGIS hosts answer `*`, the CMS hosts **echo the Origin**.
Nothing needs a key. For a deployment this is background only: the runtime reads a build-time cache (§5).

### 13 · The blocked lanes — probed, and the block characterised · **T15**

```
### PROBE  the California state data hosts   (2026-08-26)
  hcai.ca.gov root                     [chrome-UA] -> HTTP 403  bytes=581  text/html
  hcai.ca.gov root                     [curl-UA  ] -> HTTP 403  bytes=179  text/html
     body: '<html><head><title>403 Forbidden</title></head><body><center><h1>403 Forbidden</h1>...'
  hcai.ca.gov  seismic-performance-ratings page  [both UAs] -> HTTP 403
  data.chhs.ca.gov /api/3/action/package_show?id=seismic-ratings-and-collapse-probabilities-...
                                       [both UAs] -> HTTP 403  bytes=17  text/plain
     body: 'error code: 1009\n'
  data.ca.gov      /api/3/action/package_search?q=seismic+hospital
                                       [both UAs] -> HTTP 403  bytes=17  'error code: 1009\n'
  data.chhs.ca.gov /api/3/action/datastore_search?resource_id=8f804127-...  -> HTTP 403  'error code: 1009'
  the CSV itself  .../download/ca-hcai-seismic-ratings-and-collapse-probabilities-08202026.csv
                                                  -> HTTP 403  bytes=17  'error code: 1009'
  the data dictionary CSV                          -> HTTP 403  bytes=17  'error code: 1009'

### PROBE  the state mirror — metadata only
  https://lab.data.ca.gov/dataset/seismic-ratings-and-collapse-probabilities-of-california-hospitals
                                                  -> HTTP 200  bytes=36112
  PACKAGE  "Seismic Ratings and Collapse Probabilities of California Hospitals"
    organization : Department of Health Care Access and Information
    license      : Creative Commons Attribution  (cc-by)
    created      : 2023-08-11      modified : 2026-08-26T07:15:16Z
    notes        : "This dataset lists the Structural Performance Category or SPC rating and
                    Nonstructural Performance Category or NPC rating of all General Acute Care
                    Hospitals in California, including a building's probability of collapse in a
                    significant earthquake as assessed by Multi-Hazard Loss Estimation Technology
                    (HAZUS)."
    RESOURCE  ...(CSV)      CSV  2026-08-26T07:15:16Z
    RESOURCE  Data Dictionary  CSV  2023-08-11
    RESOURCE  All resource data  ZIP  2026-08-26T07:15:16Z
  https://lab.data.ca.gov/api/3/action/package_show?id=...   -> HTTP 404, 13,829-byte HTML app shell
                                                                (the mirror has NO CKAN API)

### PROBE  is there an ArcGIS service that carries it instead?   (2026-08-26)
  https://services5.arcgis.com/fMBfBrOnc6OOzh7V/arcgis/rest/services?f=json  -> 82 services
    match 'seismic'    -> []
    match 'spc'        -> ['SPC1_Buildings_2001','SPC1_Buildings_2017','SPC_Buildings']
    match 'npc'        -> []
    match 'struct'     -> []      match 'retrofit'   -> []      match 'compliance' -> []
    match 'bed'        -> []      match 'util'       -> []      match 'hospital'   -> []
```

**T15 — the file the 2030 term deserves exists, is CC-BY, was refreshed on the day of this probe, and
cannot be fetched.** Two different blocks sit in front of it: `hcai.ca.gov` answers a plain **403** from
its edge, and `data.chhs.ca.gov` / `data.ca.gov` answer **HTTP 403 with a 17-byte `error code: 1009`
body** — a client-geography rule, identical to `curl` and to a full desktop Chrome user agent, on the
dataset page, the CKAN API, `datastore_search` **and** the direct resource download. No header defeats it.

**What that means for the product, decided here rather than deferred.** §1.g named this as the single
largest open risk and said that if the portal blocked the runner too, the solution *"loses its new
number"*. **It does not — it loses half of it, and the honest response reshapes the design rather than
abandoning it:**

- The 2030 term ships from the **readable substitute**: `SPC_Buildings`, **SPC-1 subset only, 43
  facilities, 100 buildings, rated 2021-12-29**. Every card that carries the term carries that sentence.
- **The NPC half of the statutory test is absent**, and the card says **"NPC: not published to this app"** —
  never `0`, never "compliant". A building can be SPC-compliant and NPC-non-compliant, so **the app's
  figure is a floor on exposure, not a measure of it**, and it says so.
- The complete file is the **customer refresh path**: a California health organisation sits *inside* the
  geography the block admits, so it can download the CC-BY CSV in a browser and drop it into the same
  upload lane the estate uses. The recipe names the dataset, its licence and its refresh cadence; **it
  asserts no column name from it**, because the mirror publishes none.
- **This is a finding, not a failure.** The product's opening — that the market analysts model demand and
  never look at the walls while the construction advisors cost the walls and never look at the demand — is
  unchanged. What changed is that the walls half arrives degraded from outside the perimeter and complete
  from inside it, which is itself an argument for an on-prem product.

### 14 · The observed-origin lane — probed, and deliberately NOT bound · **T16**

```
### PROBE  CMS Hospital Service Area   (2026-08-26)
  stats                                    -> {"found_rows": 1175708, "total_rows": 1175708}
  columns: ['MEDICARE_PROV_NUM','ZIP_CD_OF_RESIDENCE','TOTAL_DAYS_OF_CARE','TOTAL_CHARGES','TOTAL_CASES']
  filter MEDICARE_PROV_NUM STARTS_WITH '05' -> {"found_rows": 110295, "total_rows": 1175708}
  CA rows paged                             : 110295
  TOTAL_CASES classification                : {'suppressed *': 96880, 'numeric': 13415}
                                              => 87.8 % of California WITHHELD
  measured cases  n=13415  sum=1,244,472  min=11  max=2421
  blank ZIP_CD_OF_RESIDENCE rows            : 156        distinct ZIPs: 9830
  distinct CA provider numbers              : 511
  row 0 (national): {"MEDICARE_PROV_NUM":"01M307","ZIP_CD_OF_RESIDENCE":"01730",
                     "TOTAL_DAYS_OF_CARE":"*","TOTAL_CHARGES":"*","TOTAL_CASES":"*"}
  release: modified 2026-07-06   temporal 2015-01-01/2025-12-31   accrualPeriodicity R/P1Y
```

**T16 — suppression is a literal `"*"` string inside an otherwise-integer column, and it is the majority of
the file.** `int()` and `float()` both throw on it; any loader with `except: 0` around the cast
**publishes a withheld cell as a zero**, which asserts that no patients came from that place. Classify
before you cast.

**And this app does not bind it — a decision, with two reasons.** (a) At **87.8 % withheld** it cannot
carry a per-candidate figure without the app inventing the missing 87.8 % or rendering almost every cell
"suppressed". (b) More importantly, it is **the observed inbound origin distribution of an existing
facility** — a different product's protagonist — and this app measures **from a candidate outward**, not
from a facility inward. The probe is recorded so that no later pass spends the search again, and so that
the app's transfer figure is unambiguously what it says it is: **a modelled allocation under a stated
rule, never observed patient movement.**

---

## 5. Build steps

**The path this targets: the React `<StrataApp config={AppLayout}>` engine.** Not the vanilla pattern, and
the reason is named rather than assumed — the one new widget (§2.6) is delivered as an **app-local registry
override** (`<StrataApp registry={{ "rank-rail": RankRail }}>`), which is a React-path capability, and the
rail's row renderer is a React node. `layers.json` stays a plain JSON file and keeps the ESRI Web Map JSON
contract on every path.

```
app/
  layers.json                 the map spec (ESRI Web Map JSON, EPSG:4326)
  src/
    layout.ts                 the AppLayout (§2.2), authored in TS
    theme.ts                  the ThemeSpec (§2.3), both modes
    widgets/RankRail.tsx      the §10.2 widget, with the `table` fallback behind a flag
    main.tsx                  <StrataApp config={layout} registry={{ "rank-rail": RankRail }} />
  data/                       the build-time cache (git-ignored; regenerated by step 2)
  scripts/
    fetch-cache.mjs           step 2 — page every lane, assert every total, write data/
    build-slate.mjs           step 3 — allocation + decomposition -> candidates.geojson
  tests/
    test-bench.mjs            suite 1 — the live services
    test-slate.mjs            suite 2 — the arithmetic and the joins
    test-render.mjs           suite 3 — the shipped page's wiring
```

### Step 1 — scaffold

Run `/new-app`, choose the **React `<StrataApp>`** path, name it `hospital-network-planning`, and take the
starter map for **California** from `WebMaps/` so the canvas is never empty. Then replace `layers.json`
with §5.4's spec.

### Step 2 — cache every lane, and assert every total (`scripts/fetch-cache.mjs`)

**The runtime never calls a source.** Everything is paged once at build time into `app/data/`, so a
customer install makes no outbound call (§3.6). Rules the script must obey, each traceable to a trap:

1. **Derive the OID per layer** from `esriFieldTypeOID`; refuse to proceed if a layer reports more than one
   or none. **Never assume `OBJECTID`.** *(T1)*
2. **Page the ArcGIS lanes on the FEATURE channel with `resultOffset`** until a short page, then assert the
   total against `returnCountOnly`. Never page against the number you asked for; never trust
   `exceededTransferLimit`. *(T2)*
3. **Request `outSR=4326` everywhere** — the spine is 3857, the tract layer 4269. *(T1, T14)*
4. **Page the CMS lanes at `size=5000` with `offset`** until a short page, then assert against `/stats`.
   **Never ask for more than 5,000** — 10,000 and 20,000 both return 6,500 with HTTP 200 and no flag.
   *(T9)*
5. **Sniff the first byte of every response for `{` or `[` before parsing.** Two hosts in this substrate
   answer HTTP 200 with a non-JSON body under load or behind a WAF, and the failure then surfaces as a
   parser bug rather than a service one. Retry with a short backoff and surface *"source unavailable —
   retrying"*.
6. **Classify before you cast.** Any cell that is not numeric is a **class**, not a zero — `"*"` is
   *suppressed*, an absent row is *below the publisher's floor*, a null is *not reported*. `except: 0`
   around a cast is a disclosure defect. *(T10, T16)*
7. **Write a `provenance.json`** beside the cache: per lane, the URL, the row count, the publisher's own
   `modified`/`lastEditDate`, and the fetch timestamp. The app reads it for the notice bar and the export;
   nothing is hard-coded.

### Step 3 — build the slate (`scripts/build-slate.mjs`, seeded)

```
 1. SUPPLY      458 GACH from the cached spine. Split into `estate` (generated) and
                `competitors` (the rest).  Assert 458 and 84,754 beds.
 2. ESTATE      GENERATE the 12-site demo estate: seeded; sizes drawn from the published
                bed distribution; every site is an existing GACH row so a unit cannot attach
                to a clinic; every generated row carries IS_GENERATED = 1.
 3. EXPOSURE    Join SPC_Buildings -> spine ON PERM_ID (cast String -> Integer).      (T5, T6)
                Expect 40 of 43 matched; carry the 3 unmatched in their own class.    (T8)
                EXPOSED_BEDS / EXPOSED_BED_SHARE per site and for the estate as a whole.
 4. DEMAND      Tract population from MSSA2024_Tract.TRACK_POP (9,106 / 38,589,882),
                weighted by the selected lens's prevalence from CDC PLACES (9,070 tracts,
                each value with its 95 % CI). The 36 tracts PLACES omits render
                "no estimate", never 0.
 5. LENS        Case mix from the cached CMS file, joined to the spine through the CCN
                bridge with zfill(6) on the unpadded side.                            (T13)
                Expect 268 of 272 resolved; the 4 residuals stay, labelled unresolved.
 6. ALLOCATE    Nearest-site allocation from each tract's internal point over the
                configured travel measure. PARAMETER-FREE by design: no attractiveness
                term is invented, so nothing in the ranking is tunable until it agrees
                with the reader.
 7. CANDIDATES  For each candidate (a unit at an existing site, or a new address):
                re-run 6 with the candidate in supply.
                  WON_EST      = captured demand previously allocated to a competitor
                  TRANSFER_EST = captured demand previously allocated to one of our sites
                  EXPOSED_SHARE= share of captured demand currently allocated to a site
                                 with >=1 SPC-1 building  -- ORTHOGONAL, not a third
                                 segment (§2.4)
                  *_CI         = the interval propagated from the prevalence lane
 8. RANK        Sort by WON_EST desc -> RANK 1..N. A candidate whose WON/TRANSFER
                intervals overlap is flagged "not separable at this rule" and is not
                ranked above a separable one.
 9. EMIT        candidates.geojson, estate.geojson, allocation.json, provenance.json.
```

**The seed is fixed and printed in `provenance.json`**, so the demo is reproducible to the row and a
reviewer can tell a generated figure from a measured one without reading the code.

### Step 4 — the map spec (`layers.json`)

Six operational layers, all `spatialReference: {wkid: 4326}`, basemap the catalog's **`vt-gray`**
paired to **`vt-gray-dark`** (§2.3), authored as an ESRI `VectorTileLayer` whose `styleUrl` is the
catalog entry's own style (`https://tiles.versatiles.org/assets/styles/gray/style.json`).

| `id` | source | `drawingInfo` | `popupInfo` |
|---|---|---|---|
| `counties` | cached HCAI `CA_Counties/15` | simple line, no fill | none — frame only |
| `demand` | cached `MSSA2024_Tract` + PLACES + allocation | `uniqueValue` on `ALLOC_SITE_ID`, **fill alpha 40/255** so the stack stays readable | population, the lens value **with its CI**, the allocated site, or the words **"no estimate"** |
| `competitors` | cached spine, GACH minus estate | `esriSMSCircle` (never `esriSMSPath`) | name, licensed beds, emergency level *(or "not applicable to this facility type")*, county |
| `estate` | generated | `esriSMSSquare`, with the **`▨ GENERATED`** label in the layer title itself | the same, plus the generated declaration |
| `spc1` | cached `SPC_Buildings` joined on `PERM_ID` | `esriSMSTriangle`, graduated on `SPC1_Count` | facility, SPC-1 building count, **"rated 2021-12-29 · SPC-1 subset only · NPC not published to this app · HCAI decides"** |
| `candidates` | built in step 3 | `uniqueValue` on `RANK` 1–9 + an Arcade `valueExpression` banding 10+ into one class; `#5aa9ff` halo on selection | the whole card, in words |

**Genuine ESRI `drawingInfo`/`popupInfo` JSON throughout** — the style compiler maps it to MapLibre.
Never a styling DSL.

### Step 5 — the app

Author `layout.ts` from §2.2 and `theme.ts` from §2.3, register `rank-rail`, and wire the twelve
connections from §2.7 verbatim. Then, in order:

1. **Ship the loop first.** C1–C4 (`rowSelect ⇄ featureSelect`) before any other wiring. If the loop is not
   bidirectional it does not ship.
2. **Then the scope** (C5, C6, C10) and **the extent stat** (C7).
3. **Then the tray** (C8, C9), the lens (C11) and the legend (C12).
4. **Then the honesty surfaces** — the notice bar, the rule chip, the `▨ GENERATED` chips, the denominators
   and the `no estimate` / `suppressed` strings. **These are not polish; a build without them is not
   shippable in this category.**
5. **Then the export** (§2.5), with the `@media print` block forcing the light tokens whichever theme is on
   screen.

### Step 6 — the customer's estate

Wire the `FileDataSource` upload path (CSV or GeoJSON: site id, name, lon, lat, licensed beds, service
lines). On upload the app **replaces** the generated estate, drops the `▨ GENERATED` chips for the sites
that came from the file, and re-runs step 3's allocation locally. **Nothing is written back anywhere** —
the app has no write path, so it runs identically on Strata Serve and on ArcGIS.

---

## 6. Verify the app

Three suites plus a browser drive, then the gate. **A suite that only asserts "it rendered" is not a
suite here** — the failures this category actually ships are silent joins, suppressed cells rendered as
zero and generated figures mixed into measured ones, and each has an assertion below.

### Suite 1 — `test-bench.mjs` · the live services

| # | Assertion | Why it exists |
|---|---|---|
| B1 | Every bound ArcGIS layer's OID is **derived**, and equals `ObjectId` (spine, SPC), `FID` (tracts, counties), `OBJECTID` (PLACES) | T1 — `objectIdFieldName` is null on all of them; a hard-coded `OBJECTID` selects the wrong feature silently |
| B2 | The spine returns **10,961** rows and **458** GACH; **`sum(TOTAL_NUMBER_BEDS)` over GACH = 84,754** | the denominator every exposure figure divides by |
| B3 | Asking the spine for 5,000 returns **5,000 ids and 1,000 features**, both with `exceededTransferLimit=True` | T2 — asserts the trap still holds, so the pager is never "simplified" |
| B4 | `SPC_Buildings` returns **43** rows, `sum(SPC1_Count)` = **100**, and `distinct SPC_Rating_Display` has **exactly one** value | T7 — the day a second rating appears, the legend and the wording must change, and this test is how we find out |
| B5 | The SPC → spine join **on `PERM_ID`** resolves **40**; **on `OSHPD_ID` it resolves 0** | T5 — asserts the *wrong* key still fails, so a future refactor cannot quietly switch to it |
| B6 | The three unmatched `Perm_ID`s are exactly `10180`, `11792`, `12024` | T8 — a change here means the register moved and the phantom/dropped-hospital handling needs re-reading |
| B7 | The CMS case-mix file returns **13,302** California rows and **272** CCNs, and `size=10000` returns **6,500** | T9, T12 — the silent cap is asserted, not assumed |
| B8 | `min(Tot_Dschrgs)` over the California rows is **11**, and no row is below it | T10 — the omission floor is the reason a provider total is a floor |
| B9 | CCN join: naive equality resolves **0**; `zfill(6)` resolves **268 of 272**; the four residuals are named | T13 — a zero join must stay visibly a *format* failure, not a coverage one |
| B10 | The tract layer returns **9,106** rows summing to **38,589,882**; PLACES returns **9,070**; the difference is **36** tracts | the join universe, asserted as a *size*, never as a success rate |
| B11 | Every PLACES measure bound by the lens has a populated `_Crude95CI` on **all 9,070** rows | a bare model-based value must be impossible to ship |
| B12 | Every host answers with an `Origin` header (`*` or echoed) | T17 |
| B13 | `hcai.ca.gov` and `data.chhs.ca.gov` still refuse (403 / `error code: 1009`) | T15 — **this test is expected to fail one day, and that day is good news**: it means the complete SPC/NPC file became fetchable and the 2030 term can be upgraded |

Suite 1 talks to live services, so a handful of assertions may **downgrade to warnings** on a bad day —
they are recorded as such rather than being allowed to fail the build silently.

### Suite 2 — `test-slate.mjs` · the arithmetic, the joins and the honesty rules (deterministic)

| # | Assertion |
|---|---|
| S1 | **The join is asserted, not assumed.** The SPC join produces **40** matched facilities holding **10,567** beds → **12.47 %** of 84,754. A join returning 0 must fail loudly, because *a join that silently returns nothing looks exactly like a data gap* |
| S2 | `DOCS SURGICAL HOSPITAL` **survives to the slate** as an explicitly incomplete row — null `PERM_ID`, present in case mix, absent from enrollments. An inner-join regression drops it four times without a message (§4/7) |
| S3 | `WON_EST + TRANSFER_EST` equals the candidate's captured demand **exactly**; `EXPOSED_SHARE` is **not** added to them anywhere (§2.4). A three-segment bar is a double count and this test forbids it |
| S4 | **No generated value is ever summed into a measured one.** Every field is tagged at build time and the test walks every aggregate |
| S5 | Every tract PLACES omits renders the string **"no estimate"** — never `0`, never blank |
| S6 | Every withheld published cell renders **"suppressed"** — on screen **and in the CSV and the PDF** |
| S7 | Every modelled figure carries a non-null interval, and a candidate whose two intervals overlap is flagged **"not separable at this rule"** |
| S8 | `ER_SERVICE_LEVEL_DESC = 'Not Applicable'` and a null bed count render **words**, never `0` (T4) |
| S9 | The rank is stable under the seed, and **changing the sort renumbers every candidate and every map symbol** — asserted on the emitted `RANK` field, not on the DOM |
| S10 | The export contains: the rule chip, every vintage (spine, SPC **2021-12-29**, PLACES release, CMS `modified`), the generated declaration, `car assumed`, and the scope line. A missing string fails the suite |
| S11 | No money field from any lane reaches a rendered figure or a sort option (T11) |
| S12 | The travel badge string matches the engine actually in force, including the extract date when one is configured |

### Suite 3 — `test-render.mjs` · the shipped page's wiring

| # | Assertion |
|---|---|
| R1 | All **twelve** connections are present in the built `AppLayout` and every `from`/`to` id exists |
| R2 | Every trigger used is one its source widget actually emits — no `buttonClick`, `mapClick`, `sketchComplete`, `viewChange`, `pageChange` or `timer` anywhere |
| R3 | **The loop is bidirectional:** `rowSelect` reaches the map (C1, C2) *and* `featureSelect` reaches the rail (C3) |
| R4 | **Adopt and release:** a second `rowSelect` on the adopted row emits an **empty `oids`**, and the map clears the halo, closes the popup and stops flying |
| R5 | Exactly one population is selected at a time |
| R6 | `responsive.small` collapses the `splitter` and every header row; at 390 px the rail is the page and the KPI block is still present |
| R7 | The splitter and every panel resize **from the pointer and from the keyboard** (`←`/`→`, `Shift` for a bigger step), within `minSizes` |
| R8 | One control cluster on the map (the standard seven, in the fixed order), MapLibre's own zoom suppressed, one drawer at a time, **resizable** within its range, the basemap drawer ticking the basemap **actually in force**, and `Esc` closing a popup before a drawer before the app's own steps |
| R9 | The legend **filters** (writes a `definitionExpression`) rather than fades, isolates on shift-click, clears on `Esc`, and keeps `n of N` |
| R10 | `theme-switch.initial` equals `theme.mode`, and flipping the theme swaps the basemap to its pinned pair **without** entering the undo history or the saved spec |
| R11 | **Contrast, measured in code, not eyeballed:** every informational token pair in §2.3 computes ≥ 4.5:1 in **both** modes, and every meaningful non-text pair ≥ 3.0:1. The test recomputes the ratios from the theme file, so a token edit cannot quietly break it |
| R12 | The decomposition bar renders **three channels** — hue, a 1px divider, and the number-plus-word in the card body — so it survives greyscale. Asserted by rendering the card with hue stripped |
| R13 | The notice bar is in the page **`footer`**, never in the status line |
| R14 | No string in the built app is non-English, and no `lang-switch`/`I18nProvider`/RTL rule is present |

### The browser drive

Headless Chrome, and **it is confirmed by screenshot, not by reasoning** — an app has shipped before that
opened on the one view where its argument was invisible with every non-visual test green.

1. Boot → **the app opens on the slate with rank #1 visible in the rail and numbered dots on the map.**
   The signature is on screen at first paint.
2. Click rank #1 → the map flies and pulses. Click it again → everything releases.
3. Click dot #4 on the map → the rail scrolls to card #4 and pulses it.
4. Change the sort to *2030-held share* → **the rail reorders and the map renumbers.** Screenshot both.
5. Pin two → the tray opens, the combined-transfer figure appears.
6. Scope to one county → the map re-queries, the rail renumbers, the URL gains its `where`.
7. Flip to light → the basemap swaps to `vt-gray` and every measured contrast still holds.
8. Export → open the PDF and read the rule chip, the vintages, the generated declaration and the limits.
9. Console clean, zero failed requests, **and zero outbound requests to a source host** (everything from
   the cache).

### The gate

**The app does not ship unless all of the following are true.**

- [ ] The purpose sentence is answerable on the first screen, and the app **opens** on it.
- [ ] The signature loop works end-to-end and **bidirectionally**; adopt has a visible release.
- [ ] ≥3 connections fire — this ships twelve.
- [ ] Every `layerId` and field name traces to a §4 probe. **Nothing invented.**
- [ ] Every generated figure carries `▨ GENERATED`, on screen and in every export, and none is summed into
      a measured one.
- [ ] Every modelled figure carries its interval; every uncovered geography says **"no estimate"**; every
      withheld cell says **"suppressed"**.
- [ ] The 2030 term states its vintage (**2021-12-29**), its subset (**SPC-1 only**) and its absence
      (**NPC not published to this app**) wherever it appears.
- [ ] The travel badge names the engine and the extract, or says **straight line, labelled**; and every
      travel number says **car assumed**.
- [ ] No money figure is rendered and no sort touches one.
- [ ] No write path, no queue, no per-feature edit, no removal or closure control, no before/after mode.
- [ ] Every cap says so; every filtered count keeps its denominator.
- [ ] Contrast measured in both modes; the decomposition survives greyscale.
- [ ] Responsive at 390 px; every panel resizes from pointer and keyboard.
- [ ] English only, LTR, no language switcher.
- [ ] The runtime makes **no outbound call to a source host**.

### What it is measured against

Not a rendering benchmark — a **capability** one. The app is measured against what the market's incumbents
can and cannot say: the ten-year demand forecasters (a demand curve by service line, no building rating),
the desktop GIS and business-analyst stacks (drive-time trade areas and geometric trade-area overlap, no
regulatory state), the foot-traffic platforms (observed visits, no licence and no beds), the claims-derived
referral platforms (who refers to whom, not where to put a building), the reference-data directories (the
most complete provider list, no capacity model) and the regulator's own seismic map (the authoritative
picture of which buildings are rated what, with no demand, no catchment, no candidate and no rank).
**The test this app has to pass is the join none of them makes** — a candidate's captured demand read
against the statutory state of the capacity it would take that demand from. §4/13 is the honest record of
how far the open substrate lets that join go.

---

## 7. Harvest gaps into `strata/docs/troubleshooting.md`

Seven findings from this pass generalise past this recipe. Each is written for the traps catalogue as a
rule with the measurement behind it, and each carries the reading it would otherwise get.

| # | Trap to add | The rule | The misreading it prevents |
|---|---|---|---|
| 1 | **Two id systems on one row, and the familiar one returns a clean zero.** A layer can carry a licence id *and* a permit id side by side (`OSHPD_ID` 9-digit, `PERM_ID` 5-digit) that are **equal on 0 of 458 rows**. Joining a sibling layer on the familiar id returns **0 of 43** | **Before joining, prove the key**: join both ways on a sample and print both counts. Never let a zero result be interpreted without testing the alternative key | A zero join reads as *"that layer is broken / doesn't cover us"*, which is why it gets abandoned instead of fixed |
| 2 | **Cross-type keys.** The same id is a `String` on one layer and an `Integer` on another. A quoted `IN` list may coerce and work; an equality join in application code will not | Cast explicitly on one side and assert the match count. Do not rely on a server's coercion, and do not carry the coercion assumption into the client | A join that works in the terminal and fails in the app |
| 3 | **A REST API that silently caps a page.** `size=5000` → 5,000 rows; `size=10000` → **6,500**; `size=20000` → **6,500** — HTTP 200 every time, no error envelope, no `exceeded` flag | **Never page against the number you asked for.** Ask ≤ the proven page size, `offset` until a short page, and assert the total against the API's own `/stats`. Add the *cap probe* to the seven-step probe: ask above the documented limit and compare | Publishing **6,500 of 13,302 rows as the whole state** — a 51 % answer that looks complete |
| 4 | **A fifth suppression encoding: row omission.** After `-999`, `null`, the omitted geography and the literal `"*"`, this substrate now also suppresses by **not emitting the row** — the minimum published value is exactly the publisher's floor and nothing sits below it | Probe `min()` on any count column. If it equals a round floor (11, 10, 5) with nothing beneath it, **the file suppresses by omission and every total from it is a floor.** Label it one | A "total discharges" figure that is quietly a partial sum, presented as complete |
| 5 | **One publisher, two spellings of one key — and the failure mode is ZERO, not sparse.** A zero-padded CCN in one file and an unpadded one in a sibling file from the same publisher resolve **0 of 272** naively and **268 of 272** after `zfill(6)` | Normalise every fixed-width identifier (zero-pad, case-fold, trim) **before** joining, and assert the resolved count. Treat a 0 % join as a **format** hypothesis first and a coverage hypothesis second | A zero join is read as "wrong file" and the pipeline is rebuilt around a source that was fine |
| 6 | **A dataset can be open-licensed, freshly refreshed and still unreachable — and the mirror will not save you.** A CC-BY file refreshed the same day returns **403 with a 17-byte `error code: 1009`** on the dataset page, the CKAN API, `datastore_search` **and** the direct resource download, from `curl` and from a full Chrome user agent alike; the state mirror answers 200 with **metadata only, no column names and no rows** | **Never assert a column name from a catalogue page.** Record the block, bind the readable substitute, state what the substitute *lacks*, and name the file as the customer's own refresh path. A geography block is not a bot block: **no header defeats it**, so do not spend a pass on user agents | Designing around field names nobody has seen, or quietly dropping a lane the customer can fetch perfectly well from inside their own network |
| 7 | **A "rating" layer that publishes only one class is a membership set, not a scale.** A field with exactly one distinct value across every row is the at-risk **subset**; absence from it is *not* the good class | Probe `returnDistinctValues` on any status/rating field before designing its legend. If there is one value, **absence means "this layer says nothing", not "compliant"**, and the UI must say so | A five-class legend over a one-class field, and — far worse — reading a facility's absence as a clean bill of health |

**Two additions the shipped core should carry, not just the docs:**

- **A `list`-family widget that emits.** `list`/`gallery` renders repeated content but emits no trigger, so
  the whole "ordered rail ⇄ map" archetype is unbuildable from the registry today — this recipe had to
  invoke §10.2 for it. `rank-rail` (§2.6) is the harvest candidate: an ordered, decomposable, pinnable rail
  emitting `rowSelect` (with release) and `recordsChange`. Promote it after it proves out.
- **A `suppressed` / `no estimate` formatter in the widget layer.** Every recipe in this category
  re-implements the rule that a non-numeric cell is a *class*, not a zero. A shared formatter that refuses
  to coerce, and that carries the class into CSV and PDF export, would make the failure impossible rather
  than merely forbidden.

---

## 8. Sources

**Data — probed in §4, with their literal output.**

| Source | Publisher | Read |
|---|---|---|
| `Current_Healthcare_Facility_Listing/FeatureServer/0` — the licensed facility register | California Department of Health Care Access and Information (HCAI) | 2026-08-26 |
| `SPC_Buildings/FeatureServer/0` — Structural Performance Category, SPC-1 subset | HCAI | 2026-08-26 (rated 2021-12-29) |
| `SPC1_Buildings_2001` · `SPC1_Buildings_2017` — the published remediation ladder 321 → 91 → 43 | HCAI | 2026-08-26 |
| `MSSA2024_Tract/FeatureServer/0` — the 9,106-tract origin geography and its population | HCAI | 2026-08-26 |
| `CA_Counties/FeatureServer/15` — the county-name reconciliation | HCAI (TIGER 2020) | 2026-08-26 |
| Medicare Inpatient Hospitals — by Provider and Service (CY2024) | US Centers for Medicare & Medicaid Services | 2026-08-26 |
| Hospital Enrollments (monthly) — the CCN ↔ NPI ↔ name/address bridge | US CMS | 2026-08-26 |
| Hospital Service Area (CY2025) — **probed, deliberately not bound** | US CMS | 2026-08-26 |
| PLACES: Local Data for Better Health, layer 3 (Tracts) | US Centers for Disease Control and Prevention | 2026-08-26 |
| `north-america/us/california-latest.osm.pbf` — the routing extract | Geofabrik, from OpenStreetMap (ODbL) | 2026-08-26 |
| Valhalla `/status?verbose=true` · OSRM `/nearest` — engine characterisation | FOSSGIS · Project OSRM | 2026-08-26 |
| **Seismic Ratings and Collapse Probabilities of California Hospitals** (SPC + **NPC** + HAZUS collapse probability, per building; CC-BY; CSV refreshed 2026-08-26) | HCAI, via the California open-data portal | **metadata only — the file itself returns 403 from outside California** (§4/13) |
| **Hospital Annual Utilization Report** (bed classifications, occupancy, discharges, patient days, licensed emergency services) | HCAI, via the California open-data portal | **not fetchable — 403** (§3.3) |

**Attribution block, authored from the publishing agency because 3 of the 5 ArcGIS service roots publish an
empty `copyrightText`:**

> California Department of Health Care Access and Information (HCAI) · US Centers for Medicare & Medicaid
> Services (CMS) · US Centers for Disease Control and Prevention (CDC PLACES) · US Census Bureau (TIGER) ·
> OpenStreetMap contributors, routed with Valhalla / OSRM — each with **"no warranty; screening use only."**

CMS publishes `usa.gov/government-works` (public domain) and CDC PLACES publishes *"Division of Population
Health, National Center for Chronic Disease Prevention and Health Promotion, Centers for Disease Control
and Prevention, Atlanta, GA"*; both are used verbatim.

**The rules named in §1**, each read on the open web on 2026-08-26 and cited there in full: California
Health & Safety Code **§130060** (the 2030 general acute care operability deadline, as last amended by
Stats. 2022 Ch. 28 §113); the HCAI-administered **SPC 1–5 / NPC** rating system (2030-compliant: SPC 3, 4,
4D, 5 and NPC 5); **AB 869** (2023–24, Ch. 801) amending §130065 and adding §§130065.1, 130065.15,
130078.5, 130078.6 — the delay to 2033, extensible to 2035, with §130065.15 requiring HCAI to post the
granted-delay list annually; **AB 1882** (2021–22) — the annual per-building report of SPC rating, NPC
rating and the services housed, filed each November, and the lobby notices in force since 2024-01-01;
**22 CCR §70105** — a change in licensed bed capacity requires a verified application to CDPH; and the
**OHCA material-change notice** (22 CCR §97431 et seq., effective 2024-04-01, extended to private equity,
hedge funds and MSOs from 2026-01-01). California **repealed its Certificate of Need programme in 1987**,
which is why no need-determination hearing and no published bed-need formula appear anywhere in this design.

**The competitive picture** — the demand forecasters, the GIS and business-analyst stacks, the foot-traffic
platform, the claims-derived referral and reference-data vendors, the indicator-mapping service, the
regulator's own seismic dashboard, and the market-analytics line that absorbed the closest direct
competitor — is page-verified in §1.f, with the two acquisitions and the one redirect that changed the
board recorded there.

**Library references used to build this** — the component configuration reference
(`recipes/COMPONENT-MANIFEST.md`: widgets, layout nodes, the trigger→action matrix, the DataSource
model, the structured theme, and the §10 freestyle charter that governs §2.6), the application design
guideline (`strata/docs/guide/app-design.md`: the four silhouette families, the look-alike ration,
the house defaults and the ship checklist), the recipe contract (`recipes/README.md`), the data
verification method (`strata/docs/how-to/find-and-verify-data.md` §2, the seven-step probe), and the
traps catalogue (`strata/docs/troubleshooting.md`, which §7 adds to).


> **Basemap set — superseded again 2026-10-13.** The basemaps are the `@strata/map-controls` catalog
> (vendored, 1.0.2; 1.0.3 since the same day): the theme pair is the faint-shading pair `vt-gray` / `vt-gray-dark`, and
> OpenFreeMap is removed — the catalog deny-lists it. Retired ids (`ofm-*`, `versatiles-*`) resolve
> through the catalog's aliases. The note below is kept as history.
>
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
