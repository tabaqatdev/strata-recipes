# Recipe — Counted Need & Funded Inventory (Health & Community)

> **State: RESEARCHED — buildable.** §§1–8 are complete; the endpoints in §4 are probed with their literal
> output, and every field name in §2 is verified there. `/recipe` may run this file.

**Template:** **`compare-swipe` — Compare / Swipe.** Two synced panes over the same reporting geography,
**one legend and one class-break set**, extents synced **bidirectionally**, with a slim bottom strip
carrying the shared stepper and a **divergence readout**. The template is written out in full in §2.0, so
a builder never needs to look the identifier up. **A table-first console built around a worked queue was
considered for this solution and rejected** — not because its writes are forbidden, but because the shape
lies about the product: a queue with a status column reads, in ten seconds and without instructions, as
case management on people, which is the one reading an application bounded by beneficiary confidentiality
must never invite. §1.1 and §2.12 restate the boundary in this file's own words.

**Published brief** — quoted verbatim from the published solution catalogue, read 2026-08-23,
when the solution was still published under its former name. It was renamed to **Counted Need &
Funded Inventory** on 2026-08-30; the brief below is left exactly as it was read:

> **Housing & Homelessness Services** · خدمات الإسكان والتشرّد · Status: **Soon**
> EN: "Shelter locations, capacity and service availability"
> AR: "مواقع المآوي وسعتها وتوافر الخدمات."
> Standard: **HUD CoC reporting practice**

*The brief is quoted as published, in both languages. **The application itself ships English only** — one
language, LTR throughout, no language switcher and no bilingual labels.*

---

## 1. Study — **Step 3a, written 2026-08-24**

*Written in English only; the application ships English only, LTR throughout, with no language switcher
and no bilingual labels.*

---

### 1.a The business first — what already exists, page-verified

**Method.** Every product below was opened and read; nothing here is carried from an internal list without
verification. Where a page could not be read (several HUD PDFs return 403 or are not text-extractable),
that is said, and the claim is sourced from a page that could be read. This is a **deliberately non-Esri**
survey: the incumbents in this market are a federal data-submission platform, a tier of per-agency PDF
reports, a small vendor set built around the count itself, and a national advocacy dashboard. Esri is
present, but it is not the centre of gravity.

**1 · The authority's own platform — HDX 2.0** (`hudhdx2.info`). Every Continuum of Care submits its
Housing Inventory Count, Point-in-Time count, Longitudinal Systems Analysis and System Performance
Measures through HUD's Homelessness Data Exchange 2.0, which also carries HUD's "strategy and analysis
tools." **It is login-gated and it is a submission system.** It is where the numbers are born; it is not
where anybody looks at them across a geography.

**2 · The authority's own published reports — per CoC, as PDFs.** HUD publishes, annually and per
Continuum: **CoC Dashboard Reports** (the PIT presented as household types and subpopulations; the HIC
presented as **beds by target population and bed type**; plus the CoC's awards, and a note that the data
"has not been independently verified by HUD"); **CoC Performance Profile Reports** (a snapshot compiling
PIT, HIC, system performance measures and competition data, most recent year available 2024); **CoC
Housing Inventory Count Reports**; and **CoC Homeless Populations and Subpopulations Reports**. The
California HIC report ships as a single state PDF — `CoC_HIC_State_CA_2025.pdf`. **This is the closest
existing artefact to this application, and its shape is the opportunity: the two halves of the answer are
already published, in two different charts, in one PDF per Continuum, once a year, with no way to set one
against the other and no way to compare one Continuum to the next.**

**3 · The authority's own GIS — a desktop toolkit, not an application.** HUD publishes CoC boundary
shapefiles and a national boundaries geodatabase, plus per-state **CoC GIS Toolkits** carrying boundaries,
HUD geocodes, Preliminary Pro Rata Need, Housing Inventory Count data and census demographics. The
toolkits are documented as "meant to be used with professional GIS software such as ESRI's ArcGIS Pro,"
with a viewer path through the free **ArcReader**. The federal open-data catalogue record for this
resource carries a **last-updated date of 31 December 2019** and cites **ACS 2010–14** demographics, and
**no web service or REST endpoint is named** — files only. **HUD has already decided that the geographic
read of this data is valuable. It shipped it as a download for desktop GIS, to an audience that mostly
does not run desktop GIS.**

**4 · Esri — three adjacent solutions, none of them this one.** Esri's health-and-human-services set
carries **Homeless Point-in-Time Counts** (field survey collection by staff and volunteers, sheltered and
unsheltered), **Health Resource Inventory** (inventorying providers), **Homeless Service Locator** (a
public finder for people seeking services), **Homeless Risk Reduction** (which areas are at risk of
generating homelessness), and separately **Emergency Shelter Management** with a **Shelter Status
Dashboard** for live occupancy and open/close decisions. Read across them and the position is clear:
**Esri owns the collection leg and the live-operations leg. Nobody owns the read.** Two of these are also
shapes this application is forbidden to become — a person-level survey collector, and a live
shelter-status board.

**5 · The vendor tier, built around the count.** Simtech Solutions ships **Counting Us** (the PIT mobile
app, in 50+ regions, licensed by HUD and subsequently purchased by the federal agency), a **PIT Regional
Command Center**, an HMIS data warehouse at HomelessData.com, a **Data Quality Scorecard**, and **Show The
Way** (a resource locator). The HMIS platforms themselves — Clarity/Bitfocus, WellSky, Eccovia, and
regional administrators such as the Institute for Community Alliances — carry the federal reports inside
the system of record. **All of it is client-level and login-gated.** It is the inside of the perimeter.

**6 · The person-level incumbent — and the shape this application must not wear.** Built for Zero
(Community Solutions), across 100+ communities, runs on the **by-name list**: every person experiencing
homelessness in a community, updated in real time, monthly inflow and outflow, Tableau run charts, aimed
at "functional zero." It is a real and respected practice. **It is also exactly the thing a template may
not imitate**, because its unit is a person, its home is inside the HMIS, and a public artefact shaped
like it reads as case management on people.

**7 · The closest published product — and what it does not do.** The National Alliance to End
Homelessness's **State of Homelessness** dashboards are built on **2025 PIT, 2025 HIC**, Fair Market Rent
and Census population, published at national, state **and Continuum of Care** level. **This is the only
verified product that puts both of this application's inputs into one place.** It is interactive charts,
national and state trend framing, and disparity analysis — **not a map, and it does not resolve the two
counts against each other by project type and dedicated subpopulation.**

**8 · The in-house tier — the real alternative to buying anything.** San Francisco's PIT Count Dashboard
covers 2019–2024 by household type, subpopulation, demographics, citywide and by supervisor district, and
its documentation records the honest caveats (sheltered annually, unsheltered biennially, definition
limits, "year over year changes in demographic categories are due to changes in HUD data standards").
**It has no map and it makes no comparison against inventory.** A California analyst publication laying
out the state's beds — 2019, **137,292 beds** across the six project types, HMIS coverage **74.3%** —
presents it as a **single table**: no chart, no map, no PIT comparison.

**9 · And the thing the rule actually asks for, as it exists today.** The Southern Nevada CoC's **Gaps
Analysis & Needs Assessment** is the honest example of the regulated deliverable: editions in 2013, 2015,
2017 and 2022, each a **PDF**, assembled from provider surveys, focus groups, stakeholder meetings and key
informant interviews, with no stated formula for computing a gap. **The annual gaps analysis that federal
rule requires is, in practice, a consultant report produced every few years from interviews — while the
two published counts that could answer a large part of it are already sitting in the authority's own
files.** That sentence is the product.

---

### 1.b The published framework this application is built on — the rule, named

An application in this category whose §1 cannot name the rule is a topic, not a product. Here the rule is
unusually explicit, and it names the application's own verb.

**24 CFR 578.7(c) — the Continuum's planning responsibilities.** The Continuum must develop a plan that
includes:

- **578.7(c)(1)** — *"Coordinating the implementation of a housing and service system within its
  geographic area that meets the needs of the homeless individuals (including unaccompanied youth) and
  families."*
- **578.7(c)(2)** — *"At least biennially, a point-in-time count of homeless persons,"* including those
  *"living in a place not designed or ordinarily used as a regular sleeping accommodation."*
- **578.7(c)(3)** — ***"Conducting an annual gaps analysis of the homeless needs and services available
  within the geographic area."*** **This is the obligation the application serves, verbatim.**
- **578.7(c)(4)** — providing the information required to complete the **Consolidated Plan(s)** within the
  Continuum's geographic area.
- **578.7(c)(5)** — consulting with State and local **Emergency Solutions Grants** recipients on the plan
  for allocating and evaluating those funds.

**HUD Notice CPD-23-11 — the HIC and PIT Count Data Collection Notice.** Issued 2 November 2023 ahead of
the 2024 count and **still in effect for the 2026 count**, it sets what must be collected: the **Housing
Inventory Count** of beds and units dedicated to people experiencing homelessness, and the **Point-in-Time
count** of sheltered and unsheltered people, both on the same night — one night in the **last ten days of
January**. Project targeting for **veterans, youth, and people experiencing chronic homelessness** is
collected **at the bed level**, through the Bed and Unit Inventory data elements. Submission is through
**HDX 2.0**, and both the HIC module and the PIT module must be submitted to count as complete.

**The federal money that scores it.** In the FY2025 CoC Program Competition, **System Performance is worth
40 points** of the CoC Application, alongside CoC Coordination and Engagement and project review and
ranking. One long-standing scored figure is computed directly from the HIC: the **HMIS bed coverage
rate** — year-round HMIS-participating beds divided by total year-round beds **by project type**,
**excluding beds in projects serving victims of domestic violence**. Reported coverage runs roughly 70% of
emergency shelter beds, 65.8% of transitional housing, 93.5% of safe haven, 92.5% of rapid re-housing,
73.6% of permanent supportive housing and 58.2% of other permanent housing. **The inventory and the
case-level system do not describe the same universe, and the rule itself says so.**

**24 CFR 578.57 — HMIS, and the domestic-violence boundary.** A victim services provider or legal services
provider *"may use Continuum of Care funds to establish and operate a comparable database that complies
with HUD's HMIS requirements."* The consequence for this application is concrete and must be stated on
screen: **DV beds appear in the Housing Inventory Count while the people in them are, by design, outside
the HMIS** — so an inventory figure and any HMIS-derived figure are not comparable without saying so.

**California, where the buyer sits.** **AB 977** requires grantees of state-funded homelessness programmes
to enter specified data elements into their local HMIS, which flows to the state's **Homeless Data
Integration System (HDIS)**, compiled by the California Interagency Council on Homelessness from CoC
submissions. **HHAP** — the Homeless Housing, Assistance and Prevention programme — requires applicants to
be signatories to a state-approved **Regionally Coordinated Homelessness Action Plan**; the Round 5 plan
requires, among its seven components, key actions to improve **system performance measures**, and Round 6
upgrades that to a required **system performance and improvement plan**. **California therefore layers a
second, state-level reporting obligation on top of the federal one, read by the same staff, from the same
counts.**

---

### 1.c The one business question

> **Between the population this Continuum of Care counted and the beds and services it funded, where does
> the two-sided picture diverge — by subpopulation and by project type?**

**The decision it drives.** Where to fund or open capacity, and what goes into the Continuum's own
reporting — the annual gaps analysis required by 578.7(c)(3), the homeless-needs input to the Consolidated
Plan under 578.7(c)(4), the System Performance section of the CoC Application, and in California the
system performance and improvement plan inside the regional action plan.

**Deliberately not** "find a bed for this person tonight." That is a case-management action, it requires a
write path, and it touches beneficiary data. **This is a planning surface, and the application says so on
screen and in every export.**

**The unit of answer.** A **divergence between two published annual counts**, per Continuum of Care,
sliced by subpopulation and by project type. Not a queue. Not a ranking. Not a population count against a
travel threshold.

**The buyer of record — PUBLIC, picked and not split.** A **CoC lead agency / collaborative applicant**,
or a **county human-services department**. This is not a hedge: in California **30 of the 44 Continuums of
Care are government entities** — 23 counties, three joint powers authorities, one consolidated
city-county, three cities — and the remaining 14 non-profit collaborative applicants file the same federal
application against the same rule. **The person who owes the gaps analysis is the person who buys the
application.** There is no private-buyer reading of this product, and none is offered.

---

### 1.d The number that is new

**What the authority already derives from these two counts is a *utilization rate*.** HUD's own framing is
that the HIC provides "information on the capacity of the crisis response system which is combined with
PIT data to determine utilization of the inventory." Utilization is a ratio of the sheltered count to the
beds that held it. **It is not a gap, and it is structurally blind to the half of the count that was
outside.**

**What no verified product publishes is the divergence, resolved and mapped.** Specifically:

1. **The dedication gap.** The rule requires bed-level targeting for exactly **three** categories —
   **people experiencing chronic homelessness, veterans, and youth** — and the PIT counts those same three
   as subpopulations. For each of the three, per Continuum, on the same night: **the counted subpopulation
   set against the beds dedicated to it.** Three, not "any subpopulation you like" — that limit comes from
   the rule, and the application must not exceed it.
2. **The unsheltered residual, held separate from utilization.** The people the funded inventory did not
   hold on the reference night, reported as its own quantity rather than absorbed into an occupancy
   percentage.
3. **Both of these across a geography, in one view.** Today the two halves live in one PDF per Continuum
   per year. Set side by side across the 44 Californian Continuums — or across the national set — the
   question *"which Continuums are furthest from their own counted need, and in which project type"*
   becomes answerable for the first time, from data that has been published all along.

**And the honest arithmetic rule that makes the number defensible, stated here because it is a purpose
concern and not a design detail.** The sheltered PIT counts **only** people in **emergency shelter,
transitional housing and safe havens**; people in **permanent supportive housing, rapid re-housing and
other permanent housing are not counted in the PIT at all**, because they are not homeless. Therefore:

- **Total HIC beds minus total PIT is arithmetic nonsense, and the application must never compute it.** A
  product that subtracts all beds from all counted people would report the largest surplus in the
  Continuums that built the most permanent housing — the exact inversion of the truth.
- **Crisis inventory (ES / TH / SH) may be read against the sheltered count** — that is the utilization
  the rule already contemplates, with the unsheltered residual beside it, never folded into it.
- **Permanent inventory (RRH / PSH / OPH) may only be read as a dedication gap** against the counted
  subpopulation, never as utilization.

This split is not a nicety. **It is the single most likely way an application in this space ships a
confident, inverted, wrong answer**, and it is why the two-sided read has to be built on the project-type
axis from the first line.

---

### 1.e PHI — settled here, in §1, not deferred to the design

**The question as ruled survives on aggregates, and it survives cleanly.** The Point-in-Time count and the
Housing Inventory Count are **published aggregates by design** — that is what this reporting practice
produces, and they are published per Continuum and per state. Nothing in §1.c requires a person.

**The adjacent questions do not survive, and they are named here so they cannot be smuggled back in
later:**

| The question | Why it is out |
|---|---|
| *Who, specifically, is unserved?* | A by-name list. Person-level, lives inside the HMIS, and is the incumbent practice for exactly this — which is why a public artefact shaped like it is worse than useless; it is misleading |
| *Where should this household be placed tonight?* | Coordinated-entry case management. Requires a write path, which does not exist here, and beneficiary data, which may never enter a template |
| *How long did people stay, and who returned?* | Derived from client-level records. Published aggregates of it exist as system performance measures, but those are **outcome** measures, not the two-count divergence this application answers — **context at most, never the headline** |
| *Which shelter has a bed free right now?* | Live availability. Ruled out of scope entirely — see §1.f |

**Beneficiary records, client records and HMIS rows are forbidden here under any framing** — not
de-identified, not sampled, not "just for the demo." Everything the application renders is an aggregate.

**Two aggregate-level disclosure rules follow, and they are §1 commitments:**

- **Subpopulation × project type × Continuum gets small fast.** A small Continuum's dedicated youth beds,
  or its counted veteran subpopulation, is a handful. **A suppressed cell says "suppressed" on screen and
  in every export. It never renders as zero, and it never renders as a gap of zero.**
- **The domestic-violence boundary is a data boundary, not a footnote.** DV beds are inside the HIC; the
  people in them are, by rule, in a comparable database rather than the HMIS, and the scored bed-coverage
  figure excludes them explicitly. Any figure the application puts beside an HMIS-derived one carries that
  difference on its face.

---

### 1.f Honest scope — what this application is, and what it refuses to be

**It is:** a read-only, aggregate, planning screen that sets a Continuum's **counted need** beside its
**funded inventory** for a single reference night, by subpopulation and by project type, across a
geography, with both vintages visible.

**It is not, and it says so on screen and in every export:**

- **Not a live bed-availability surface, in any form, generated or otherwise.** The counts are **annual,
  point-in-time** figures. Rendering either as current state would repeat a failure already on this
  category's record — a licensing snapshot read as live service availability — and here it would be worse,
  because a person could act on it. **The application never renders availability.**
- **Not a shelter finder or service locator.** That product exists, several times over, and it is a
  different application for a different reader.
- **Not case management, and not a queue.** No worked list, no status column, no assignee, no saved-view
  worklist, no per-feature edit, no write path of any kind. The application runs identically on Strata
  Serve and on ArcGIS **because it never writes to either.**
- **Not a determination.** It does not certify a Continuum's compliance, does not score it, and does not
  substitute for the gaps analysis the rule requires — **it is an instrument the person writing that
  analysis uses.**

**The honest limits of the inputs themselves, all of which sit on screen:**

- **The Point-in-Time count is a floor, not a census.** One night in the last ten days of January.
  Methodology varies between Continuums. It excludes people doubled up, in institutions, or otherwise
  outside the literal-homelessness definition.
- **Unsheltered counts are required only biennially** (578.7(c)(2)), while sheltered counts are annual.
  **A Continuum's "counted need" may therefore be a year older than its inventory, and a comparison that
  does not say so is dishonest.** This is a first-order consequence for the design, not a caveat.
- **Both vintages sit beside every number**, on screen and in every export. No exceptions.
- **Definitions move between years.** Changes to the federal data standards make some year-over-year
  subpopulation comparisons invalid; a multi-year read must check each category rather than assume
  continuity.
- **The geography is the Continuum of Care polygon** — 44 in California — and nothing finer. Not a tract,
  not a neighbourhood, not an address. The application compares administrative reporting areas, and must
  not imply a precision the published data does not carry.
- **Whether the two counts and the CoC boundaries are reachable as services, and at what geometry, is not
  yet established.** They are published; their served form is unprobed, and it is settled in §4, not
  assumed here. **Nothing in §1 depends on a lane that has not been verified**, and the honest fallback if
  a lane cannot be served is that it renders **empty with its citation** — never generated. Live bed
  availability is not a synthetic lane either: it is **out of scope**, permanently.

---

### 1.g The market mismatch, stated plainly

**The verified market for this category is US-California, because that is where the data is verifiable —
not necessarily where the buyer is.** That decision is the category's, and it holds.

**For this solution the mismatch runs the other way, and honesty requires saying so.** The spine of this
application — the Point-in-Time count, the Housing Inventory Count, the Continuum of Care boundaries and
the reporting rule that produces all three — is **federal and national**. Nothing about it is Californian.
A build for any of the several hundred Continuums in the United States would rest on the same published
material and the same rule. **California is chosen because it is the category's decided market, because
the surrounding context layers were already verified there, and because it is where a second reporting
obligation exists** — AB 977 and the HHAP regional action plan give a Californian Continuum a state-level
reason to want this read as well as a federal one. It is a genuinely good fit; it is **not** a data
constraint, and this recipe does not pretend it is one.

**Recorded as an out-of-scope finding, for an allocation pass and not for this study:** the international
analogue of this question — counted need against funded shelter capacity in a displacement or refugee
response — is a different actor set, a different reporting cycle and a different geography, and it is not
this application. **No second language is proposed, promised or designed for anywhere in this solution.**
The application ships **English only**, LTR throughout, no language switcher, no bilingual field aliases
and no bilingual popup labels; the capability sweep records *i18n — deliberately not used: English-only
product decision.*

---

### 1.h The boundaries this design is built inside — restated here, in full

*These are rules, not prose, and they are stated in this file rather than referenced, because the finished
recipe must stand alone.*

**Never patient-level or beneficiary-level data**, under any framing — not de-identified, not sampled, not
"just for the demo" · **a suppressed cell says "suppressed"** on screen and in every export, never renders
as zero · **a model-based estimate carries its interval**, and a geography the model does not cover reads
**"no estimate"**, never `0` · **a generated lane is labelled generated**, on screen wherever the number
appears, and is never mixed into a measured figure · **read-only** — no write path, no per-feature edit,
no case-management surface · **a geographic screen, never a certification** — not a determination, not a
directory, not an availability or wait-time measure, and every screen and every export says so · **a
travel-time claim names its routing engine and where it runs**, and inside a customer deployment that
engine is self-hosted; with no engine named it is a **labelled straight-line buffer**, and every travel
number says **"car assumed"** — *and this application makes no travel claim at all, which is deliberate
and is the boundary in §1.1 below* · **no keyed provider, no cloud round-trip** · **never truncate
silently** — a cap says what it measured and offers to measure the rest · **English only**, LTR.

**And the two rules specific to this solution, which outrank convenience:**

1. **Both vintages on screen beside every number**, in the application and in every export.
2. **The project-type split is load-bearing** — crisis inventory against the sheltered count, permanent
   inventory only as a dedication gap. **Never subtract all beds from all counted people.**

---

## 1.1 · Sibling collisions — confirmed, and written to stand alone

*Nine applications in this product family were compared against this one. What follows names, for each,
the device it owns and what that forbids here. It is written as standalone prose and refers to no other
file, because the finished recipe cannot reference one.*

### The shipped sibling, and the five devices it owns

**One application in this family is already built and live**, and it answers a different question with a
different denominator: *for a service line and the standard that applies to it, how many people are
outside that standard, and where are they* — a **population count against a movable threshold**, measured
along **travel**. Five devices belong to it, and **none may be reused here, in any skin, at any scale:**

1. **The coverage curve** — a cumulative distribution of population against a measure, with the governing
   rule drawn onto it as a **draggable rule**, where moving the rule re-reads a deficit.
2. **The "who's outside" cohort list** — the named list of places and populations on the far side of that
   rule, adopted row by row into the map and back.
3. **The closure page** — remove a facility from supply and read the same measure **before / after / who
   moves**.
4. **The hearing packet** — a printable, dark-on-white evidence document generated from the application's
   live state, carrying the finding, the threshold and its authority, the bands, the cohort with its
   intervals, the provenance and the limits.
5. **Population-anchored origins** — measuring from population-weighted settlement anchors rather than
   administrative internal points, with the alternative policy badging every number it emits.

**Concretely, this application must not:** lead with a draggable threshold on a distribution · render a
"how many people are beyond X" curve · make a named cohort-of-the-excluded its signature list · re-answer
what closing a unit does to a journey · or generate a hearing-style evidence packet as its centrepiece. An
export is fine; **an export shaped as that packet is not.**

**And the hard framing boundary, which is where these two would collide if anything did: do not frame the
shortfall as a travel-distance coverage curve, and make no travel claim at all.** The axis here is
**counted need against funded inventory**. It is never distance, never drive time, never a catchment. The
two applications share no denominator: one measures people against a journey, this one measures a
published count against a published inventory on the same night.

### The surge screen — the scenario is not available here

A sibling reads what happens to a system's capacity **under a hypothetical load**: a header scenario
selector — a surge multiplier, a hazard, an affected area — driving a break-first read across a
jurisdiction. **That application owns the scenario.**

**This application must not build a scenario control of any kind** — no multiplier, no what-if, no
projected demand, no modelled future state. **It reads a standing divergence between two counts that have
already happened**, and that is precisely and only what separates the two products. The moment a
projection appears here, the two become one application in two skins.

Reciprocally, and stated so the boundary holds from both sides: **the two-count divergence panel belongs
to this application**, and the surge screen does not build one.

### The worked queue — barred in this sector entirely

A table-first console whose protagonist is a **worked queue with a status column** was considered for this
solution and **barred**, for a reason that belongs in §1 rather than in a design note: **the shape lies
about the product.** A queue reads, in ten seconds and without instructions, as **case management on
people** — the one reading an application bounded by patient and beneficiary confidentiality must never
invite — and it contradicts this application's own stated purpose, which is a planning surface and
explicitly not "find a bed for this person tonight." A propose-only, local version of the queue would have
kept exactly the misleading half and dropped the useful one.

**Forbidden here: no worked queue, no status column, no assignee, no saved-view worklist, and no
case-oriented row-by-row navigation of anything that could be read as people.**

### The coverage scoreboard — the extent-driven strip is not available here

A sibling built around a live response reads **counted need against delivered assistance**, with a bold
statistics strip whose totals **recompute as the reader pans and zooms**, and the uncovered
sector-by-place cell as its protagonist.

**This application must not make an extent-driven statistics strip its signature loop.** Its numbers are
tied to a **Continuum** — an administrative reporting area with a boundary — not to whatever happens to be
on screen. A gap that changed when the reader panned would be a different and much weaker claim than the
one the published counts support.

The two are also separated by their denominators, and it is worth stating: that application measures
counted need against **delivered assistance during a response**; this one measures counted need against
**funded inventory in an annual reporting cycle**. Different actor set, different cycle, different
geography.

### The equity overlay — no brushed residual here

A sibling brushes a **residual** — an outcome against what circumstance alone would predict — across every
small area, with cross-filtering charts as the protagonist and an uncertainty band on every value.

**This application must not build a scatter-brush or a residual as its signature loop.** Its number is a
**difference between two counted, published figures**, not a modelled expectation; it carries no
regression, no expected value and no residual. A brushable distribution would make this application read
as that one at a glance while answering a question it cannot support.

### The designation register — no accumulating tray, no register export

A sibling renders **published administrative determinations** — which criterion carried each one, by how
much, and when it expires — with selections accumulating into a tray that exports as an evidence register.

**This application must not use an accumulating selection tray as its navigation, and must not shape its
export as a register of records.** It renders two counts over one geography, not a set of records
collected one at a time.

### The facility ledger — no per-site record

A sibling opens **one facility's record** as a two-sided ledger: what it is licensed to do and how much of
that is used on one side, and where its users come from on the other.

**This application must not open a per-site profile as its protagonist.** Its unit is the **Continuum**,
not a shelter, not a project, not a building. Individual projects appear, if at all, as what composes a
Continuum's inventory — never as a page with a record of its own.

### The ranked investment case — no ranking

A sibling produces a **ranked slate of candidate capacity additions**, #1 to N, each decomposed into what
it wins and what it takes from the operator's own sites — the rank order *is* that application.

**This application must not rank.** It does not score Continuums, does not order them best-to-worst, and
does not produce an investment case. A divergence is a **quantity with a direction**, and turning it into
a league table would both borrow the sibling's device and misrepresent what two point-in-time counts can
support.

### The retrospective narrative — no scrolling story, no annual-report section

A sibling tells a **retrospective, annual story for funders**: a vertical narrative over a pinned map,
asking whether published measures moved differently where an organisation worked than where it did not.

**This application must not be editorial and must not narrate.** It is read by the person who owes a
report, not by the person who receives one. Its output is an instrument, not a story, and its printable
form is neither an evidence packet nor an annual-report section.

### The summary rule

Every one of the nine differs from this application on the **unit of the answer**, the **tempo**, or both.
This one is alone in the family in producing **a divergence between two published annual counts over one
administrative geography, by subpopulation and by project type — with no threshold to drag, no scenario to
choose, no ranking, no residual, no queue, and no travel measure anywhere.**

---

## 2. UI design spec

**Template:** **`compare-swipe`** — assigned and binding. The skeleton is written out below in full;
nothing in this section requires looking an identifier up anywhere else.

### 2.0 The inlined template skeleton — what `compare-swipe` is

> **`compare-swipe` — Compare / Swipe.** Two synced map panes (A│B) — or one map with a draggable divider
> between two layer sets — over the **same geography**, with **one legend and one class-break set** shared
> by both, and extents synced **bidirectionally** (`extentChange` on either pane drives `panTo`/`zoomTo`
> on the sibling). A **slim bottom strip** carries the shared stepper and a **divergence readout**.
> Nothing else in the shape library has this silhouette: it is the only one whose argument is *two things
> that should agree, set side by side*. Widgets: two `map`s plus `legend`, `filter`, `kpi`, `table`.
> Wiring: `extentChange` → `zoomTo`/`panTo` on the sibling, both ways; the stepper → `filter` on both
> panes.

**Why the shape is right here, in one line.** The business question is a divergence between two published
counts over one administrative geography; a silhouette that showed one of them at a time would be arguing
for a different product.

**Silhouette family: Grid** (synced multi-map). Secondary levers, so this app separates at a glance from
every neighbour: **light theme · two flush panes with no gutter · map chrome on the panes, not in a page
header · a slim strip rather than a KPI wall · no side rail at all.** It is not a dashboard, not a
map-with-a-left-panel, and not editorial.

**Complexity tier: Interactive** — one signature loop *is* the product.

**ASCII skeleton — desktop**

```
┌ HEADER ───────────────────────────────────────────────────────────────────────────────────┐
│ Counted need │ Funded inventory — Continuums of Care        [scope ▾] [theme] [export ▾]  │
├ NOTICE (persistent; never in the status line) ─────────────────────────────────────────────┤
│ Planning surface, not availability. One night in Jan 2025. PIT 2025 · HIC 2025 · CoC FY24. │
├───────────────────────────────────────────╥───────────────────────────────────────────────┤
│ PANE A — COUNTED NEED                     ║ PANE B — FUNDED INVENTORY                     │
│   44 CoC polygons, shared class breaks    ║   the SAME 44 polygons, the SAME breaks        │
│                                           ║              ▸drawer (resizable) ┌──┐ cluster  │
│                                           ║                ONE for both panes └──┘          │
│   [ CA-600  23,362 counted ]              ║   [ CA-600  25,585 beds ]                      │
│   lon/lat/zoom ───────────────────────▏   ║   lon/lat/zoom ────────────────────────────    │
│                                       ▏   ║                                                │
│                     the divider is a grip: drag it, or arrow-key it                        │
├───────────────────────────────────────────╨───────────────────────────────────────────────┤
│ STRIP (slim, always visible, never scrolls away)                                           │
│  ◀  READ 1 of 9 — Crisis · all people · UTILISATION READ  ▶      ⟨● ○ ○ ○ ○ ○ ○ ○ ○⟩       │
│  DIVERGENCE  −9,843 beds  (long)    │   UNSHELTERED RESIDUAL  115,583  (held separate)     │
│  counted 66,351 (PIT 2025) · funded 76,194 (HIC 2025) · 14 of 44 sheltered-only counts     │
├────────────────────────────────────────────────────────────────────────────────────────────┤
│ DETAIL PANEL (docked bottom · collapsible · resizable)                                      │
│  ┌ table — 44 rows ─────────────────────────────┬ selected Continuum ────────────────────┐ │
│  │ CoC     name        Geo  counted funded  div │ CA-600 Los Angeles City & County       │ │
│  │ CA-600  Los Angeles Maj   23,362 25,585 −2,223│ permanent inventory ▇▇▇▇ RRH PSH OPH  │ │
│  │ CA-602  Santa Ana   Maj    3,537  4,025   −488│ (shown, never differenced)            │ │
│  │ …                              44 of 44 shown │ count type · both vintages · flags    │ │
│  └───────────────────────────────────────────────┴───────────────────────────────────────┘ │
└ STATUS — transient progress only ──────────────────────────────────────────────────────────┘
```

**Read that strip carefully, because it is the product's whole argument in one line.** For read 1 across
California the divergence is **−9,843 — *long*, not short**: on that night the funded crisis inventory held
more beds than the sheltered count filled, at 87.1% utilisation. And **115,583 people were outside it**,
sitting beside the divergence and never inside it. A utilisation percentage alone would have reported a
system with room to spare.

**Phone (`small`).** The `splitter` between the panes collapses to a **column** — Pane A over Pane B, each
40 vh, the divider becoming a horizontal grip. The strip stays pinned beneath them, because a divergence
readout that scrolled away would be a different app. The detail panel collapses to its header and opens
over the panes when tapped. The stepper keeps `◀ ▶` at 44 px. Both panes stay live and stay synced: a
phone build that showed one pane at a time would not be this product.

### 2.1 The signature loop — the one thing that *is* this app

> **Step the read; both panes advance together; the divergence readout renames itself, and both vintages
> move with it.**

`◀` / `▶` — or `←` / `→` on the keyboard — walks a **fixed set of nine reads**. Each read is a *pair*:
one counted-need measure and one funded-inventory measure. The pairing is fixed by the reporting rule, not
chosen by the reader, which is what stops this becoming a chart builder. On each step:

1. Both panes re-symbolise on **one shared 5-class break set**, computed from the **pooled** values of
   both measures across the Continuums in scope — so a colour means the same quantity in both panes. This
   is the whole reason the panes can be read against each other.
2. The strip's **divergence readout** recomputes: `counted − funded`, signed, in the read's own unit, and
   **labelled with which of the two kinds of read it is** (§2.2).
3. The **unsheltered residual** recomputes *beside* it — never inside it, never folded into a percentage.
4. The table re-titles and re-sorts on the new divergence; a selected Continuum keeps its selection so the
   reader can walk one place through all nine reads.
5. Both vintages reprint. They are never off screen.

**The release.** A second press on the current dot, or `Esc`, returns to read 1 and clears any Continuum
selection. Whatever adopts, releases.

**The second way in.** Click a Continuum in either pane → both panes flash it, the table scrolls to and
adopts that row, the detail pane fills. Click the same table row again → released everywhere: selection
cleared, both popups closed. Bidirectional, or not at all.

### 2.2 The two kinds of read, and the arithmetic this app refuses

This is a design rule before it is a data rule, and the strip names which kind is on screen at all times.

| Kind | What it pairs | Why it is legitimate |
|---|---|---|
| **Utilisation read** (reads 1–4) | the **sheltered** count against **crisis** inventory (ES / TH / SH) | the sheltered Point-in-Time count counts exactly the people who were in those beds that night |
| **Dedication read** (reads 5–9) | a **counted subpopulation** against the **beds dedicated to it** | bed-level targeting for chronic, veteran and youth is what the reporting rule collects, at the bed level |

**The app never computes total beds minus total counted people — at any zoom, in any export, through any
control.** People in permanent supportive housing, rapid re-housing and other permanent housing are not
homeless and are **not in the Point-in-Time count at all**, so that subtraction reports the largest
surplus in the Continuums that built the most permanent housing: the exact inversion of the truth. It is
the single most likely way an application in this space ships a confident, inverted, wrong answer.

Permanent inventory therefore appears in exactly one place — a labelled `stacked-bar` in the detail pane,
captioned *"permanent inventory — shown, never differenced against a count."* There is **no control
anywhere in this interface that can produce the forbidden number**, which is a stronger guarantee than a
footnote saying not to.

### 2.3 The nine reads — the stepper's entire vocabulary

Every field name below is verified in §4 against a real response; none is taken from a catalogue's claim.

| # | Read | Kind | Counted need — PIT 2025 | Funded inventory — HIC 2025 | Residual shown beside it |
|---|---|---|---|---|---|
| 1 | Crisis · all people | utilisation | `Sheltered Total Homeless` | `Total Year-Round Beds (ES, TH, SH)` | `Unsheltered Homeless` |
| 2 | Crisis · emergency shelter | utilisation | `Sheltered ES Homeless` | `Total Year-Round Beds (ES)` | `Unsheltered Homeless` |
| 3 | Crisis · transitional housing | utilisation | `Sheltered TH Homeless` | `Total Year-Round Beds (TH)` | `Unsheltered Homeless` |
| 4 | Crisis · safe haven | utilisation | `Sheltered SH Homeless` | `Total Year-Round Beds (SH)` | `Unsheltered Homeless` |
| 5 | Dedication · chronically homeless | dedication | `Overall Chronically Homeless` | `Dedicated Chronically Homeless Beds (PSH)` | `Unsheltered Chronically Homeless` |
| 6 | Dedication · veterans, crisis | dedication | `Sheltered Total Homeless Veterans` | `Dedicated Veteran Beds (ES, TH, SH)` | `Unsheltered Homeless Veterans` |
| 7 | Dedication · veterans, permanent | dedication | `Overall Homeless Veterans` | `Dedicated Veteran Beds (RRH)` + `(PSH)` + `(OPH)` | `Unsheltered Homeless Veterans` |
| 8 | Dedication · youth, crisis | dedication | `Sheltered Total Homeless Unaccompanied Youth (Under 25)` | `Dedicated Youth Beds (ES, TH, SH)` | `Unsheltered Homeless Unaccompanied Youth (Under 25)` |
| 9 | Dedication · youth, permanent | dedication | `Overall Homeless Unaccompanied Youth (Under 25)` | `Dedicated Youth Beds (RRH)` + `(PSH)` + `(OPH)` | `Unsheltered Homeless Unaccompanied Youth (Under 25)` |

**Three subpopulations, not four, and the limit is the rule's.** Bed-level dedication is collected for
**chronically homeless people, veterans and youth**, and for nobody else. The stepper stops there. A tenth
read on a subpopulation with no dedicated-bed field would be a comparison against a number that does not
exist — and §4 shows that HUD's own served copy of this data has exactly that hole, which is why this is a
design rule and not a nicety.

**Reads 6/7 and 8/9 are split on purpose.** A veteran or youth read that folded crisis and permanent
inventory into one denominator would smuggle the forbidden subtraction back in through a side door,
because permanent dedicated beds hold people who are **no longer counted**. Splitting them is the honest
form — and it is also where the interesting answer is: across California in 2025 the crisis side is short
(8,686 counted veterans against 2,553 dedicated crisis beds) while the permanent side is long (29,786
dedicated permanent veteran beds). One combined number would have hidden both facts and reported a
comfortable surplus.

### 2.4 The honesty surfaces — each one exists because a probe found something

None of these is a disclaimer bolted on at the end. Each is a rendering state that exists because §4
produced a value which would otherwise reach the screen as a confident lie.

| State on screen | What triggers it | What it must never render as |
|---|---|---|
| **`not counted — sheltered-only count, 2025`** | the Continuum's `Count Types` says sheltered-only **and** no unsheltered figure is present | `0` |
| **`carried forward — this unsheltered figure is not from this year's night`** | `Count Types` says sheltered-only **and** a non-zero unsheltered figure *is* present — 14 of California's 44 in 2025 | a same-night number |
| **`n/a — no beds of this type`** | the HIC cell is the literal string `.` — 447 cells in the 2025 sheet, every one an HMIS-participation rate over a zero denominator | `0%` coverage |
| **`no published count for this Continuum`** | a boundary with no HIC/PIT row (`AS-500`, `MP-500` nationally) | an empty choropleth class, which reads as "lowest" |
| **`no boundary published for this Continuum`** | a HIC/PIT row with no polygon (`TX-625`) | silent omission from the totals |
| **`suppressed`** | any cell the publisher withholds | a blank, and never a gap of zero |
| **`DV beds are inside this inventory; the people in them are outside HMIS by rule`** | always, on every crisis-inventory number | an unqualified comparison |
| **`capped, not complete — showing 44 of N`** | any list or export that truncates | a silent top-N |
| **both vintages, beside every number** | always | one date, or none |

**On suppression, stated honestly rather than implied.** HUD does **not** suppress the Continuum-level bed
counts — §4 probe 9 found no suppressed cell in the 2025 Housing Inventory Count. The suppressed state is
nevertheless built, styled, exercised by the export and asserted by a suite, for two reasons: the *rate*
cells genuinely go undefined, and a customer who points this app at its own finer aggregation behind their
perimeter meets a suppressed cell on the first afternoon. A suppressed cell reads **`suppressed`** on
screen and the literal word `suppressed` in the export cell — never a blank, never a zero, never a
computed gap of zero.

### 2.5 ThemeSpec — with the measurement, not the assertion

Light, deliberately: this is read in a planning meeting and pasted into a report, not watched on a wall.

```jsonc
"theme": {
  "mode": "light",
  "colors": {
    "primary":  "#0E6C78",   "secondary": "#4E6072",
    "success":  "#1B6B41",   "info":      "#1B5A8E",
    "warning":  "#7A5200",   "danger":    "#A22C2C",
    "light":    "#F4F6F8",   "dark":      "#16202B"
  },
  "fonts": {
    "scale":  "compact",
    "family": "system-ui, -apple-system, 'Segoe UI', sans-serif",
    "mono":   "ui-monospace, SFMono-Regular, Menlo, monospace"
  },
  "variables": {
    "--strata-app-bg":   "#F4F6F8",
    "--strata-panel-bg": "#FFFFFF",
    "--strata-fg":       "#16202B",
    "--strata-muted":    "#4E6072",
    "--strata-border":   "#7C90A0",
    "--strata-radius-md":     "6px",
    "--strata-motion-base":   "140ms"
  },
  "basemap": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" }
}
```

The pair is the catalog's **faint-shading pair** — OSM Gray (`vt-gray`) ↔ OSM Gray Dark (`vt-gray-dark`),
keyless VersaTiles GL styles tagged `commercial-ok` and paired with each other — not the default
`osm` / `osm-dark`: the ramp's two lowest classes (`#DCEFF3`, `#A2D5DE` at 170/255) disappear into
OpenStreetMap's green-and-beige ground, and a quiet grey keeps all five classes legible in both modes
(decided by screenshot, 2026-10-13). A vector basemap is authored as a genuine ESRI `VectorTileLayer`
with the catalog's `styleUrl`.

Dark mode is a real second mode, not an afterthought — the same page at night — and it ships with a
`theme-switch` whose `initial` is `"light"`, so widget and theme agree at load and the authored basemap
survives first paint.

**Measured contrast.** sRGB relative luminance, WCAG 2.x formula; the script and its literal output are
§4 probe 12. Every informational state clears **4.5:1 in both modes**; the border clears **3:1**, the bar
for a non-text UI boundary.

| Role | Light | on panel `#FFFFFF` | on app `#F4F6F8` | Dark | on panel `#18222C` | on app `#0F1720` |
|---|---|---|---|---|---|---|
| foreground | `#16202B` | **16.46:1** | 15.20:1 | `#E9EFF5` | **13.90:1** | 15.58:1 |
| muted | `#4E6072` | **6.48:1** | 5.98:1 | `#A5B6C4` | **7.74:1** | 8.67:1 |
| primary | `#0E6C78` | **6.11:1** | 5.64:1 | `#54C7D2` | **8.03:1** | 9.00:1 |
| success | `#1B6B41` | **6.51:1** | 6.01:1 | `#5FD293` | **8.53:1** | 9.56:1 |
| warning | `#7A5200` | **6.92:1** | 6.39:1 | `#E4AC3E` | **7.88:1** | 8.82:1 |
| danger | `#A22C2C` | **7.16:1** | 6.61:1 | `#F27C74` | **6.07:1** | 6.80:1 |
| info | `#1B5A8E` | **7.24:1** | 6.69:1 | `#74B9F2` | **7.64:1** | 8.56:1 |
| border *(non-text, 3:1 bar)* | `#7C90A0` | **3.31:1** | 3.05:1 | `#5A7189` | **3.19:1** | 3.57:1 |

**The shared 5-class ramp is identical in both themes.** A data colour that changed with the UI would make
two screenshots of the same reading disagree — and this app's entire argument is that two pictures of the
same thing can be compared.

| class | hex | white label | dark label `#0F1720` | label used |
|---|---|---|---|---|
| 1 (lowest) | `#DCEFF3` | 1.19:1 | **15.20:1** | dark |
| 2 | `#A2D5DE` | 1.60:1 | **11.26:1** | dark |
| 3 | `#63B3C2` | 2.40:1 | **7.53:1** | dark |
| 4 | `#2A7C8D` | **4.81:1** | 3.75:1 | white |
| 5 (highest) | `#0E5064` | **8.94:1** | 2.02:1 | white |

The label colour flips at class 4, which is why the ramp is those five hexes and not five prettier ones.
Adjacent classes separate by 1.35 – 2.01:1 in luminance, so the five steps are distinguishable without
relying on hue.

**Where one hue must be both a fill and text, it is two tokens.** Divergence direction needs a colour in
the strip and in the table, and the fill value and the text value are not the same:

| Direction | Light text | on `#FFFFFF` | Dark text | on `#18222C` |
|---|---|---|---|---|
| counted exceeds funded — **short** | `#B2432F` | **5.62:1** | `#F0907A` | **6.88:1** |
| funded exceeds counted — **long** | `#2F6FB2` | **5.20:1** | `#7FB8EE` | **7.66:1** |
| not comparable / no data | `#4E6072` | **6.48:1** | `#A5B6C4` | **7.74:1** |

Direction is **never carried by colour alone**: every divergence prints its sign *and* the word `short` or
`long`, so the reading survives a monochrome print and a colour-vision difference.

**Polygon fill alpha — a stated deviation from the house default.** The house rule is ~40/255 so
overlapping layers stay readable. Continuum of Care boundaries **partition** their state; nothing underlies
anything, and each pane draws a single non-overlapping choropleth. At 40/255 the five classes are not
distinguishable, and distinguishing them is the reading. Fills are **170/255**, with a `#FFFFFF` 0.8 px
casing and a `#16202B` 0.4 px outline so the boundaries survive on both basemaps. It is written down
because a silent deviation is indistinguishable from an oversight.

### 2.6 The `AppLayout` sketch

Registry widget types and manifest config keys only. Exactly one `placeholder` — named, explained, and
carried into §7 — is the honest record of the single thing the shipped React path cannot yet express
(§2.8).

```jsonc
{
  "version": "1",
  "theme": { "…": "the ThemeSpec in §2.5" },
  "splash": {
    "title": "Counted need │ Funded inventory",
    "body": "A planning surface for the annual gaps analysis. It sets a Continuum's counted need beside its funded inventory for one reference night. It is not a bed-availability surface, not a shelter finder, and it never says where anyone should go tonight.",
    "dismissible": true,
    "once": true
  },
  "pages": [{
    "id": "compare",
    "type": "fixed",

    "header": { "kind": "row", "gap": 12, "children": [
      { "kind": "widget", "widget": { "id": "title", "type": "text",
          "props": { "as": "h3", "content": "Counted need │ Funded inventory — Continuums of Care" } } },
      { "kind": "widget", "widget": { "id": "scope", "type": "filter",
          "props": { "layerId": "coc-need", "title": "Scope",
                     "fields": [ { "name": "ST_1",     "label": "State",   "type": "string" },
                                 { "name": "Geo_Type", "label": "CoC type","type": "string" } ] } } },
      { "kind": "widget", "widget": { "id": "themer", "type": "theme-switch",
          "props": { "initial": "light" } } },
      { "kind": "widget", "widget": { "id": "printer", "type": "print",
          "props": { "mapId": "pane-need", "title": "Export" } } },
      { "kind": "widget", "widget": { "id": "acts", "type": "data-actions",
          "props": { "hideWhenEmpty": true } } }
    ] },

    "root": { "kind": "column", "gap": 0, "children": [

      { "kind": "widget", "widget": { "id": "notice", "type": "text", "props": { "as": "p",
          "content": "Planning surface — not a bed-availability, shelter-finder or case-management screen, and not a determination of any Continuum's compliance. Both counts are one night in the last ten days of January 2025. Point-in-Time 2025 · Housing Inventory Count 2025 · boundaries FY2024. Beds dedicated to domestic-violence programmes are inside this inventory while the people in them are, by rule, outside HMIS." } } },

      { "kind": "splitter", "orientation": "h", "sizes": [50, 50], "minSizes": [20, 20],
        "resizable": true,
        "responsive": { "small": { "orientation": "v", "sizes": [50, 50] } },
        "children": [

          { "kind": "section", "mode": "fixed", "style": { "flex": "1 1 auto", "height": "100%" },
            "children": [
              { "kind": "widget", "widget": { "id": "pane-need", "type": "map",
                  "props": { "config": { "$ref": "layers.need.json" },
                             "mapControls": { "scale": true } } } },
              { "kind": "widget", "widget": { "id": "coords-need", "type": "coordinates",
                  "props": { "mapId": "pane-need" } } }
            ] },

          { "kind": "section", "mode": "fixed", "style": { "flex": "1 1 auto", "height": "100%" },
            "children": [
              { "kind": "widget", "widget": { "id": "pane-inventory", "type": "map",
                  "props": { "config": { "$ref": "layers.inventory.json" },
                             "mapControls": { "scale": true } } } },
              { "kind": "widget", "widget": { "id": "coords-inv", "type": "coordinates",
                  "props": { "mapId": "pane-inventory" } } }
            ] }
        ] },

      { "kind": "row", "gap": 16, "style": { "flex": "0 0 auto", "alignItems": "center" },
        "responsive": { "small": { "kind": "column" } },
        "children": [

          { "kind": "views", "nav": "slides", "animate": "fade", "views": [
            { "id": "r1", "title": "Crisis · all people",
              "content": { "kind": "widget", "widget": { "id": "cap-r1", "type": "text",
                "props": { "as": "p", "content": "READ 1 of 9 — Crisis · all people · UTILISATION READ. The sheltered count against emergency shelter, transitional housing and safe haven beds." } } } },
            { "id": "r2", "title": "Crisis · emergency shelter",
              "content": { "kind": "widget", "widget": { "id": "cap-r2", "type": "text",
                "props": { "as": "p", "content": "READ 2 of 9 — Crisis · emergency shelter · UTILISATION READ." } } } },
            { "id": "r5", "title": "Dedication · chronically homeless",
              "content": { "kind": "widget", "widget": { "id": "cap-r5", "type": "text",
                "props": { "as": "p", "content": "READ 5 of 9 — Chronically homeless · DEDICATION READ. Counted chronically homeless people against the permanent supportive housing beds dedicated to chronic homelessness. Not a utilisation rate." } } } }
          ] },

          { "kind": "widget", "widget": { "id": "read-wire", "type": "placeholder",
              "props": { "minHeight": 0,
                         "label": "read → per-pane re-symbolise · house-pattern wire · per-pane store scoping is not yet in <StrataApp> (§2.8, §7)" } } },

          { "kind": "widget", "widget": { "id": "kpi-divergence", "type": "kpi",
              "props": { "label": "Divergence · counted − funded", "unit": "beds", "status": "warn",
                         "stat": { "field": "divergence", "op": "sum" } },
              "dataSource": { "fromWidget": "coc-table" } } },

          { "kind": "widget", "widget": { "id": "kpi-residual", "type": "kpi",
              "props": { "label": "Unsheltered residual · held separate, never folded in", "unit": "people",
                         "stat": { "field": "residual", "op": "sum" } },
              "dataSource": { "fromWidget": "coc-table" } } },

          { "kind": "widget", "widget": { "id": "kpi-scope", "type": "kpi",
              "props": { "label": "Continuums in scope", "unit": "CoCs",
                         "stat": { "field": "COCNUM", "op": "count" } },
              "dataSource": { "fromWidget": "coc-table" } } },

          { "kind": "widget", "widget": { "id": "legend-shared", "type": "legend",
              "props": { "title": "One class-break set — both panes",
                         "interactive": true, "visibleOnly": false, "includeUnstyled": false,
                         "layers": [ { "id": "shared-breaks",
                                       "title": "counted people / funded beds",
                                       "classes": [ "0 – 249", "250 – 999", "1,000 – 2,999",
                                                    "3,000 – 9,999", "10,000 +" ] } ] } } },

          { "kind": "widget", "widget": { "id": "vintages", "type": "text",
              "props": { "as": "p",
                         "content": "Point-in-Time 2025 · Housing Inventory Count 2025 · boundaries FY2024" } } }
        ] },

      { "kind": "panel", "dock": "bottom", "title": "The Continuums behind this read",
        "collapsible": true, "open": true, "resizable": true,
        "width": 300, "minWidth": 160, "maxWidth": 640,
        "responsive": { "small": { "open": false } },
        "children": [
          { "kind": "row", "gap": 12, "responsive": { "small": { "kind": "column" } }, "children": [

            { "kind": "widget", "widget": { "id": "coc-table", "type": "table",
                "props": { "oidField": "OBJECTID_1", "layerId": "coc-need", "virtualize": true,
                           "fieldAliases": { "COCNUM": "CoC", "COCNAME": "Continuum",
                                             "Geo_Type": "Type", "counted": "Counted need",
                                             "funded": "Funded inventory", "divergence": "Divergence",
                                             "residual": "Unsheltered residual",
                                             "count_type": "Count type", "flag": "Flags" } },
                "dataSource": { "layerId": "coc-need" } } },

            { "kind": "column", "gap": 8, "children": [
              { "kind": "widget", "widget": { "id": "coc-detail", "type": "feature-info",
                  "props": { "title": "Selected Continuum",
                             "emptyText": "Click a Continuum in either pane, or a row in the table." } } },
              { "kind": "widget", "widget": { "id": "perm-inventory", "type": "stacked-bar",
                  "props": { "title": "Permanent inventory — shown, never differenced against a count",
                             "horizontal": true, "thickness": 18,
                             "series": [ { "label": "RRH", "value": 0, "color": "#63B3C2" },
                                         { "label": "PSH", "value": 0, "color": "#2A7C8D" },
                                         { "label": "OPH", "value": 0, "color": "#0E5064" } ] } } }
            ] }
          ] }
        ] },

      { "kind": "widget", "widget": { "id": "status", "type": "text",
          "props": { "as": "p", "content": "" } } }
    ] }
  }],

  "connections": [ "… the fifteen rows in §2.7" ]
}
```

### 2.7 Connections — the wiring table

The floor is three. This ships **fifteen**, and every widget that can participate does.

| # | from | trigger | to | action | options | user-visible behaviour |
|---|---|---|---|---|---|---|
| 1 | `pane-need` | `extentChange` | `pane-inventory` | `panTo` | — | pan or zoom the left pane and the right pane follows in the same frame |
| 2 | `pane-inventory` | `extentChange` | `pane-need` | `panTo` | — | and back the other way — the sync is **bidirectional**, which is what makes this a comparison rather than two maps side by side |
| 3 | `legend-shared` | `categorySelect` | `pane-need` | `filter` | `{"layerId":"coc-need"}` | click a class chip and that class leaves the left pane — a real `definitionExpression`, not a fade |
| 4 | `legend-shared` | `categorySelect` | `pane-inventory` | `filter` | `{"layerId":"coc-inventory"}` | **the same chip drives the right pane too** — one legend, one break set, both panes. Shift-click isolates; `Esc` clears both |
| 5 | `coc-table` | `rowSelect` | `pane-need` | `zoomTo` | `{"layerId":"coc-need"}` | click a row and the left pane flies to that Continuum and opens its popup |
| 6 | `coc-table` | `rowSelect` | `pane-need` | `flash` | `{"layerId":"coc-need"}` | it flashes on arrival, so the eye finds it without hunting |
| 7 | `coc-table` | `rowSelect` | `pane-inventory` | `zoomTo` | `{"layerId":"coc-inventory"}` | the right pane flies to the same Continuum — you are always looking at one place in two readings |
| 8 | `coc-table` | `rowSelect` | `pane-inventory` | `flash` | `{"layerId":"coc-inventory"}` | and flashes there too. A second click on the row **releases** both: selection cleared, both popups closed |
| 9 | `pane-need` | `featureSelect` | `coc-table` | `viewInTable` | `{"layerId":"coc-need"}` | click a Continuum on the left pane and the table scrolls to and highlights its row |
| 10 | `pane-inventory` | `featureSelect` | `coc-table` | `viewInTable` | `{"layerId":"coc-inventory"}` | the right pane does the same — master–detail in both directions, from either pane |
| 11 | `scope` | `filterChange` | `pane-need` | `filter` | `{"layerId":"coc-need"}` | narrow to a state or a Continuum type and the left pane re-scopes |
| 12 | `scope` | `filterChange` | `pane-inventory` | `filter` | `{"layerId":"coc-inventory"}` | and the right pane with it — the two panes are never scoped differently, which would be a lie by construction |
| 13 | `scope` | `filterChange` | — | `setUrlParam` | `{"param":"scope"}` | the reading is a link: the scope round-trips in the address bar |
| 14 | `coc-table` | `recordsChange` | `kpi-divergence` | `showStatistics` | — | the divergence readout recomputes over exactly the rows on screen, with the denominator visible |
| 15 | `coc-table` | `recordsChange` | `kpi-residual` | `showStatistics` | — | the unsheltered residual recomputes beside it — and stays beside it, never inside it |

**Linked with no wiring at all** (the shipped DataSource model): `kpi-scope`, `coc-detail` and
`perm-inventory` bind to the same source as the table, so they follow its filter and its selection without
a `connections` entry. `data-actions` tracks the bus selection on its own.

**Deliberately not wired, with the reason.** Map `extentChange` is **not** wired to any statistic. Every
number in this app belongs to a Continuum — an administrative reporting area with a published boundary —
and a gap that changed when the reader panned would be a weaker and different claim than the one two
published counts can support.

### 2.8 The one gap, named — and what it costs

**`<StrataApp>` holds a single map-spec store.** It will mount two `map` widgets with different `config`
objects, and `MapRegistry` keys their live instances by widget id, so connections 1–12 above are all
expressible and all shipped. What is **not** modelled is **per-pane store scoping**: a `views` node's
`mapState`, or anything else that writes to the store, addresses *the* store — not pane A's layer set as
distinct from pane B's. The stepper therefore cannot re-symbolise one pane independently of the other
through the shipped React path.

Consequences, taken rather than hidden:

- **§5 targets the house vanilla pattern**, which owns both MapLibre instances directly. The silhouette is
  fully buildable there and **nothing in the shipped app is stubbed**.
- **§2.6 keeps the silhouette and stubs exactly one thing** — the `read-wire` `placeholder`, labelled with
  what it stands for. Every other node in that sketch is a real registry widget with real config keys.
- **§7 records the missing primitive** and what it would take to close it.
- The cost is one integration, not one feature: when per-pane scoping lands, the `placeholder` is replaced
  by two `mapState` assignments and the React path renders this same app.

**Two further stated deviations.** `legend-shared` authors its `layers` array, against the house default of
omitting it — because this legend is the **shared class-break authority for two panes**, not a live mirror
of one store's visibility. The manifest warns that an authored array cannot follow visibility; here that is
precisely the intent. And `resizable:false` appears **nowhere** in this app: the divider between the panes,
the detail panel and every drawer all resize by pointer and by arrow key.

**The map controls.** Both map widgets carry `mapControls` (the legacy `controls` block is retired; the
standard cluster — zoom in · zoom out · home | layers · basemap · legend · full screen — is always on and
cannot be configured away, so only the opt-ins are written). `scale: true` is converted faithfully from
the legacy block; the shipped vanilla build renders **no** scale bar and no tools. The vanilla build
mounts **one** `@strata/map-controls` cluster for the comparison, on the two panes together, with the
need pane as its map and the inventory pane as its secondary map (`maps: [inventory]`): a basemap change
is one `setStyle` per pane, `onRestyle(map)` re-adds the reading to the pane it is handed, and the layer
list's order / visibility / transparency reach both panes. The Layers / Basemap drawer is **resizable**
(the package's edge grip, drag or arrow keys, clamped 260–520 px; the dragged width is session state).

### 2.9 Capability sweep — every major capability, used or refused with a reason

"Didn't think of it" is not an acceptable reason, so there are none of those.

| Capability | Where this design uses it — or why it deliberately does not |
|---|---|
| **`map` widget** | Twice. Two panes over the same geography *is* the app |
| **`legend`** | The shared class-break authority; interactive, and it filters **both** panes (connections 3–4) |
| **`table`** | The 44 rows behind the current read; adopt on row click, release on the second |
| **`feature-info`** | The selected Continuum's detail, tracking the shared source's selection |
| **`filter`** | Scope by state and Continuum type; drives both panes and the URL |
| **`kpi`** | Three, and only three — divergence, residual, Continuums in scope. Big and few |
| **`stacked-bar`** | Permanent inventory composition (RRH/PSH/OPH), captioned *never differenced* |
| **`text`** | Title, the persistent notice, the vintage line, the transient status line |
| **`theme-switch`** | Light↔dark, `initial:"light"` so it agrees with `theme.mode` at load |
| **`print`** | The two-pane export (§2.10) |
| **`data-actions`** | Quick actions on a Continuum selection |
| **`coordinates`** | lon/lat/zoom inside each pane's own box |
| **`placeholder`** | Exactly one, for the gap in §2.8 — labelled, not hidden |
| **`splitter` node** | The two panes; its divider *is* the compare gesture, draggable and arrow-key operable |
| **`panel` node** | The detail region, docked bottom, collapsible, resizable |
| **`views` node (`nav:"slides"`)** | The read stepper — a prev/next stepper is exactly what this template asks for |
| **`section` (`mode:"fixed"`)** | Each pane's box, so the coordinate readout can be absolutely placed inside it |
| **`row`/`column`/`grid`** | Header, strip, detail; `responsive.small` collapses every side-by-side row |
| **`card` / `accordion` / `flow-row`** | **Not used.** The strip is one row of five items; a card border around each would add chrome and no information, and an accordion would let a number that must never be off screen be hidden |
| **`window` node** | **Not used.** Nothing here is summoned on demand; both panes and the strip are always visible by design |
| **`controller` / floating tool dock** | **Not used.** A floating dock is the launchpad silhouette and would blur the compare shape |
| **`swipe` widget** | **Considered and refused.** The template offers two panes *or* a draggable divider over one map. A swipe divider shows each measure over only part of the geography at a time, and the whole point is reading all 44 Continuums in both measures at once. Two panes with a draggable `splitter` between them keeps the gesture and loses nothing |
| **App-shell `header` / `footer`** | `header` carries title, scope, theme, export. **No `footer`** — the strip already owns the bottom edge, and a second bottom band would compete with the readout that matters |
| **`splash`** | Used, `once:true`. It states the scope refusals — not availability, not a finder, not case management — before the first pixel of data |
| **Animation** | `animate:"fade"` on the stepper's `views`, and nothing else. **No `scroll-reveal`, no `stagger`, no `autoPlay`** — an app whose numbers must be trusted should not have moving furniture, and `autoPlay` would turn it into a slideshow, which is a different product |
| **`views` `mapState`** | **Cannot be used for the stepper** — §2.8. Not omitted by choice |
| **`chart` / `carto`** | **Not used.** A brushable chart rail is a sibling product's protagonist and would make this app read as that one at a glance. The comparison here is between two maps, not between a chart and a map |
| **`gauge` / `sparkline`** | **Not used.** A gauge implies a published target, and there is no published target for a gap. A sparkline implies a trend, and this app is deliberately single-vintage |
| **`query` widget** | **Not used** — `filter` covers the two scope fields, and a free where-builder over a 44-row table is more machinery than the question needs |
| **`draw` / `measure`** | **Not used** — nothing here is measured on the map; the unit is an administrative area, not a distance |
| **`search` / `near-me` / `directions`** | **Not used, and barred by the question.** This app makes **no travel claim at all**: no ring, no drive time, no catchment, no isochrone. Its axis is counted need against funded inventory, never distance |
| **`bookmarks`** | **Not used** — the scope filter plus the URL parameter restores a reading, and does it better |
| **`add-data`** | **Not used.** A read-only planning surface with a fixed, cited spine; letting a reader add a layer would put an uncited number on a screen whose argument is provenance |
| **`elevation` / `status-bar` widget** | **Not used** — no terrain question, and `coordinates` covers the readout inside each pane's box |
| **`embed` / `video` / `image`** | **Not used** — there is no media in this product |
| **`button` / `menu` as connection sources** | **Not used.** The manifest records `buttonClick` as a trigger whose *widget emitter is still pending*; wiring a control that never fires is worse than not having it. The stepper uses the `views` slides nav, which is shipped |
| **`list` / `gallery`** | **Not used** — the table is the list, and it carries numbers a card cannot |
| **`share` widget** | **Not used as a widget** — the deep link is connection 13, which puts the reading in the address bar without another panel |
| **`analysis` / `weighted-overlay` / processing (buffer, hexbin, hotspot, overlay)** | **Not used.** Every number here is published; deriving one would replace a measured figure with a modelled one, which is the failure this category is most exposed to |
| **DataSource `layerId` / `sourceId` / `fromWidget`** | All three. The table binds `layerId`; the three KPIs bind `fromWidget:"coc-table"`; detail and stacked-bar share the table's source and need no wiring |
| **`FileDataSource` / `RestDataSource` / `StreamDataSource`** | `FileDataSource` **in spirit** — the two workbooks are converted at build time (§5) because the publisher sends no `Access-Control-Allow-Origin` (T15). `StreamDataSource` **refused**: a polling source over annual counts would imply a currency the data does not have, which is precisely the failure this recipe exists to avoid |
| **Time slider / `date-filter` / time-aware layers** | **Not used.** The workbooks carry 2007–2025 and a year stepper is the most tempting wrong feature here: federal data-standard changes make some year-over-year subpopulation comparisons invalid, and a retrospective is a different product in this family. Single-vintage, deliberately, and the app says so on screen |
| **Arcade / `valueExpression`** | **Not used** — the class breaks are computed once from the pooled values and written as genuine ESRI `classBreaks` `drawingInfo`. An Arcade expression would move that arithmetic somewhere a test cannot reach it |
| **Popups (`popupInfo`)** | Used, per pane: the Continuum's number and name, the read's own counted or funded value, the divergence with its sign and its word, the count-type flag, and both vintages |
| **Export / print** | `print` for the two panes; a CSV of the current read across every Continuum in scope (§2.10) |
| **Atlas / feature report** | **Not used.** An atlas of 44 per-Continuum pages is a different deliverable, and a per-site record page is a sibling product's protagonist |
| **Routing / isochrones plugin** | **Not used** — see travel above. No routing engine is named because none is called, and that is the honest state rather than an unnamed one |
| **`refreshIntervalSeconds`** | **Not used** — a refresh interval over an annual count would be theatre, and would suggest live state on exactly the screen that must not suggest it |
| **Editing / `updateRecord` / reporter form** | **Not used, and structurally impossible here.** No write path of any kind; the app runs identically on Strata Serve and on ArcGIS because it never writes to either |
| **`selectByGeometry` / `sketchComplete`** | **Not used** — selection is by Continuum, which is a published boundary, not a drawn one |
| **`navigate` / multi-page** | **Not used** — one page, because there is one question |
| **`timer` trigger** | **Not used** — nothing here changes on a clock |
| **`message` action** | Used for the honesty toasts: `capped, not complete`, `no published count for this Continuum` |
| **`showHide`** | Used by the detail panel's own collapse control |
| **i18n / bilingual** | **Deliberately not used: English-only product decision.** One language, LTR throughout — no `lang-switch`, no Arabic locale, no RTL mirroring, no bilingual field aliases, and no bilingual popup or legend labels |
| **Structured theme (roles, type scale, motion, states)** | Fully used — §2.5. Hover / active / focus and motion come from the theme stylesheet, not hand-rolled |

### 2.10 The export — and the shape it deliberately is not

Two outputs, both carrying their caveats **in the artefact** rather than in the covering email:

1. **`gaps-read-<n>-<scope>-2025.csv`** — one row per Continuum in scope: `COCNUM`, `COCNAME`, `Geo_Type`,
   `counted`, `funded`, `divergence`, `read`, `read_kind`, `unsheltered_residual`, `count_type`,
   `pit_vintage`, `hic_vintage`, `flags`. Every honesty state from §2.4 appears as its **literal word** in
   the cell — `suppressed`, `not counted`, `carried forward`, `n/a — no beds of this type`,
   `no published count`. A header block above the rows carries the read and its kind, both vintages, the
   scope, the row count against its denominator, and the four scope refusals.
2. **A two-pane print** (PNG / PDF) — both panes, the shared legend, the strip, and a caption block
   carrying the same header text.

**It is not an evidence packet.** A sibling product in this family generates a printable, dark-on-white
narrative document from its live state — finding, threshold, authority, cohort, provenance, limits — and
that document is *its* signature. This export is a worksheet: a table of every Continuum in scope and a
picture of two maps. It has no narrative, no argument and no recommended action, because the person who
receives it is the person writing the argument.

**It is not a register of records either.** A different sibling accumulates selections into a tray and
exports them as a register of administrative determinations. Nothing accumulates here: the export is
always the **full population of the current read**, never a basket assembled one click at a time.

### 2.11 The boundaries this design is built inside — restated as rules, in this file

*Repeated here rather than referenced, because a recipe that cannot be read on its own is not finished.*

**Never patient-level or beneficiary-level data**, under any framing — not de-identified, not sampled, not
"just for the demo"; everything rendered is a published aggregate · **a suppressed cell says
`suppressed`** on screen and in every export, and never renders as zero or as a gap of zero · **a
model-based estimate carries its interval**, and a geography the model does not cover reads `no estimate`,
never `0` — this app publishes no modelled value, which is why it has no interval to carry · **a generated
lane is labelled generated** wherever the number appears and is never mixed into a measured figure —
**this app generates nothing**; every number on every screen is published · **read-only** — no write path,
no per-feature edit, no case-management surface, so the app runs identically on Strata Serve and on ArcGIS
because it never writes to either · **a geographic screen, never a certification** — not a
network-adequacy determination, not a provider directory, not an availability or wait-time measure, not a
legal determination, and every screen and every export says so · **a travel-time claim names its routing
engine and where it runs**, and inside a customer deployment that engine is self-hosted; with no engine
named it is a labelled straight-line buffer, and every travel number says "car assumed" — **and this app
makes no travel claim at all**, which is a deliberate boundary and not an omission · **no keyed provider,
no cloud round-trip**: the basemaps are the keyless open set and every data host is public and reachable
from inside a health organisation's network · **never truncate silently** — every cap says what it
measured and keeps its denominator · **English only**, LTR throughout.

**And the two rules specific to this product, which outrank convenience:**

1. **Both vintages on screen beside every number**, in the application and in every export.
2. **The project-type split is load-bearing** — crisis inventory against the sheltered count, permanent
   inventory only as a dedication read. **The app never subtracts all beds from all counted people**, and
   §2.2 records that there is no control anywhere in the interface capable of producing that number.

### 2.12 The devices this design may not reuse — the family it ships beside

*Written as standalone prose. Each sibling is described by what it does, not by where it lives.*

**The shipped exemplar owns five devices, and none may be reused in any skin at any scale:** the
**coverage curve** — a cumulative distribution of population against a measure, with the governing rule
drawn onto it as a draggable rule, where moving the rule re-reads a deficit · the **"who's outside" cohort
list** — the named list of places and populations on the far side of that rule, adopted row by row into
the map and back · the **closure page** — remove a facility from supply and read the same measure
before / after / who moves · the **hearing packet** — a printable, dark-on-white evidence document
generated from live state, carrying the finding, the threshold and its authority, the bands, the cohort
with its intervals, the provenance and the limits · **population-anchored origins** — measuring from
population-weighted settlement anchors rather than administrative internal points, badging every number
it emits. Concretely, this application must not lead with a draggable threshold on a distribution, must not
render a "how many are beyond X" curve, must not make a named cohort-of-the-excluded its signature list,
must not re-answer what closing a unit does to a journey, and must not generate a hearing-style evidence
packet as its centrepiece. **It does none of these**, and §2.10 states the export boundary explicitly.

**The surge screen owns the scenario.** A sibling reads a system's capacity under a hypothetical load
through a header scenario selector — a multiplier, a hazard, an affected area. **This application has no
scenario control of any kind**: no multiplier, no what-if, no projected demand, no modelled future state.
It reads a standing divergence between two counts that have already happened, and that is precisely and
only what separates the two products. Reciprocally, the two-count divergence panel belongs here, and the
surge screen does not build one.

**The worked queue is barred in this category entirely.** A table-first console whose protagonist is a
worked queue with a status column reads, in ten seconds and without instructions, as case management on
people — the one reading an application bounded by beneficiary confidentiality must never invite.
**This application has no queue, no status column, no assignee, no saved-view worklist and no
case-oriented row-by-row navigation of anything that could be read as people.** Its table is a population
of 44 administrative areas sorted by a number, with no state to advance.

**The coverage scoreboard owns the extent-driven strip.** A sibling recomputes a bold statistics strip on
every pan and zoom, with the uncovered sector-by-place cell as its protagonist. **This application never
wires `extentChange` to a statistic** — §2.7 says so, and gives the reason.

**The equity overlay owns the brushed residual.** A sibling brushes a residual — an outcome against what
circumstance alone would predict — with cross-filtering charts as the protagonist. **This application has
no scatter-brush, no regression, no expected value and no residual**, and no chart rail at all. Its number
is a difference between two counted, published figures.

**The designation register owns the accumulating tray.** A sibling collects selections into a tray that
exports as an evidence register of administrative determinations. **Nothing accumulates here** — §2.10.

**The facility ledger owns the per-site record.** A sibling opens one facility's record as a two-sided
ledger. **This application's unit is the Continuum**, never a shelter, a project or a building; individual
projects appear only as what composes a Continuum's inventory, never as a page of their own.

**The ranked investment case owns the rank order.** A sibling produces a ranked slate of candidate
capacity additions, #1 to N, and the rank order *is* that application. **This application does not rank.**
The table sorts, which is a reader's convenience, but there is no rank numeral, no league table and no
investment case — a divergence is a quantity with a direction, not a position.

**The retrospective narrative owns the story.** A sibling tells an annual, editorial story for funders over
a pinned map. **This application is not editorial and does not narrate.** It is read by the person who owes
the report, not by the person who receives one, and it is single-vintage precisely so that it cannot drift
into that shape.

---

## 3. Data sources

**Solution recipe.** Every lane below binds a real agency source chosen for one business problem, and each
carries its trap. Probed **2026-08-24**; literal output in §4, traps numbered `T1`…`T20` there and cited
here. The register of verified feeds for this product family lives in
`.private/data_sources/data_sources_national.md` and `.private/data_sources/data_sources_ca.md`; this
section is complete without it.

**Everything is EPSG:4326 in the app.** One source serves NAD83 and is re-projected on request (`T2`); the
two workbooks carry no geometry at all.

### 3.1 The spine — three lanes and one context lane

| Lane | Role in the app | Authority | URL | Fields used | Vintage | The trap |
|---|---|---|---|---|---|---|
| **Reporting geography** | the 387 Continuum of Care polygons both panes draw — **the only geometry in the app** | U.S. Department of Housing and Urban Development (AGOL org `VTyQ9soqVukalItT`, org name *Department of Housing and Urban Development*) | `https://services.arcgis.com/VTyQ9soqVukalItT/arcgis/rest/services/CoC_Geo_Type/FeatureServer/0` | `OBJECTID_1` (the real OID), `COCNUM`, `COCNAME`, `ST_1`, `Geo_Type` | boundaries **FY2024**, item created and last modified 2025-02-03 | **`objectIdFieldName` is `null` and the layer carries a decoy `esriFieldTypeInteger` column literally named `ObjectID` whose values are unrelated to the real OID `OBJECTID_1`** (`T1`). Geometry is served **wkid 4269 (NAD83)** — not 4326, not Web Mercator (`T2`). Full-resolution California is **14,088,190 bytes in one response** (`T3`). `Geo_Type` is null on 4 of 387 rows (`T19`) |
| **Counted need** | the left pane, and the `counted` column | HUD Office of Policy Development and Research — *2025 Annual Homelessness Assessment Report, Part 1* | `https://www.huduser.gov/portal/sites/default/files/xls/2007-2025-PIT-Counts-by-CoC.xlsb` — sheet **`2025`** | `CoC Number`, `CoC Name`, `CoC Category`, `Count Types`, and the nine counted-need columns in §2.3 (indices 4 / 36 / 68 / 100 / 132 / 164 / 553 / 556 / 557 / 567 / 667 / 692 / 717 / 817 / 842) | **PIT January 2025**; file `Last-Modified: Fri, 29 May 2026 18:22:57 GMT` | It is **`.xlsb`, not `.xlsx`** — binary Excel; `openpyxl` cannot open it. 1,019 columns. `Count Types = 'Sheltered-Only Count'` **does not** mean the unsheltered figure is missing — 14 of California's 44 carry a non-zero unsheltered number from a **prior** night (`T8`). The sheet's last row is a **footnote paragraph in the key column**, and Kansas City is keyed **`MO-604a`** (`T10`). The host answers a default `curl` with **HTTP 202 and an empty body** (`T14`) and sends **no `Access-Control-Allow-Origin`** (`T15`) |
| **Funded inventory** | the right pane, and the `funded` column | HUD Office of Policy Development and Research — *2025 AHAR Part 1* | `https://www.huduser.gov/portal/sites/default/files/xls/2007-2025-HIC-Counts-by-CoC.xlsx` — sheet **`2025`** | `CoC Number`, and the columns in §2.3 by **index** (1, 2, 4, 12, 13, 14, 26, 36, 46, 54, 55, 56, 64, 65, 66, 67, 75, 76) | **HIC January 2025**; same file date | **Duplicate column headers** — `Total Year-Round Beds (ES)` appears at index 5 *and* 14, `(TH)` at 6 and 26, `(SH)` at 7 and 36; a header-keyed read collapses them (`T11`). The sheet's **last row is a `Total`** carrying the national inventory (`T9`). `'.'` is a **string in a numeric column**, 447 cells (`T12`). Same host traps `T14`, `T15` |
| **Continuum type** (context) | the `Geo_Type` scope filter and the table's `Type` column | HUD, same layer as the geography lane | as above | `Geo_Type` | FY2024 | Its vocabulary (`Major Cities` / `Other Urban CoCs` / `Rural CoCs` / `Suburban CoCs`) is **not** the vocabulary of the PIT workbook's `CoC Category` (`Major City CoC` / `Other Largely Urban CoC` / `Largely Rural CoC` / `Largely Suburban CoC`) — neither spelling is a superset of the other (`T16`) |

### 3.2 Two HUD layers that look like the spine and are not

Both were probed to completion because a builder searching for this data finds them first.

| Layer | What it looks like | What it actually is | Verdict |
|---|---|---|---|
| `Continuum_of_Care_Grantee_Areas/FeatureServer/0` — HUD, item modified **2025-08-19** | 387 CoC polygons carrying **33 HIC and PIT fields** — exactly this app's two lanes, already joined and already served | **Every one of those 33 fields is blank on all 387 rows.** So are `YEAR`, `STUSAB` and `STATE`. The only populated bed fields are `PSH_U_*` — beds **under development** (`T4`) | **Rejected as a data lane.** Binding it produces an app whose entire inventory is "not yet built", with no vintage anywhere on screen. Retained only as a cross-check that the 387 keys match (`T13`) |
| `CoCandPIT/FeatureServer/25` (`PITCount`) — HUD, item modified **2022-04-18** | a 355-field PIT table joined to CoC polygons — the counted-need lane, served, with a relationship already in place | The **2021** count, taken during the federal unsheltered-count waiver. **`Unsheltered_Homeless__2021 = 0` for 36 of California's 44 Continuums**, and `Type_of_Count = 'Sheltered-Only Count'` for exactly those 36 (`T7`). 167 zeros nationally. Field names are truncated to 31 characters and de-duplicated with numeric suffixes, so only the **alias** disambiguates them (`T6`) | **Rejected.** A published zero that means *not counted*, in the one column this app's residual is built on, is the single most dangerous cell in this data. Recorded so nobody binds it |

**And the reason it matters that both were probed:** the two rejections *are* part of the design. §2.4's
`not counted` and `carried forward` states exist because these two layers showed what happens when a
system renders an uncounted night as a number.

### 3.3 What has no source, and therefore is not in this app

| Lane | Status | What the app does |
|---|---|---|
| **Live bed availability** | **Out of scope, permanently — not "unavailable"**. The Point-in-Time and Housing Inventory counts are annual, single-night figures; rendering either as current state would let a reader act on a year-old number | The app **never renders availability**, in any form, generated or otherwise. There is no control that could produce it |
| **Person-level or HMIS records** | **Forbidden under any framing** — not de-identified, not sampled, not "for the demo" | Everything rendered is a published aggregate, which this reporting practice produces by design |
| **Domestic-violence programme detail** | Published only as an exclusion — `Total Non-DV Year-Round Beds` beside `Total Year-Round Beds` | The difference is shown as a figure (California 2025: 76,194 − 72,800 = **3,394 crisis beds**) and captioned with the rule, never silently netted out |
| **Any travel or catchment measure** | **Not attempted** | No routing engine is named because none is called. No ring, no drive time, no isochrone, no "car assumed" caption — because there is no travel number to caption |

**Nothing in this application is synthetic.** There is no generated lane, no seeded inventory, no
placeholder row and no plausible filler. Every number on every screen came out of one of the four sources
in §3.1, and §4 shows the response it came from.

### 3.4 Basemaps and delivery

Keyless catalog only — OSM Gray (`vt-gray`, light) paired with OSM Gray Dark (`vt-gray-dark`, dark), the
faint-shading pair from the `@strata/map-controls` catalog, pinned on `theme.basemap` so the swap is
deterministic; the reader can pick any other keyless catalog basemap from the gallery. The two ArcGIS lanes answer `Access-Control-Allow-Origin: *`
on both `GET` and the `OPTIONS` preflight, so the polygons are fetched **browser-direct**. The two
workbooks are **build-time inputs** and can never be a runtime lane (`T15`), which is a design fact and is
stated in §5, not discovered later.

---

## 4. Verify each URL first (terminal)

Probed **2026-08-24** from a Windows workstation, Git Bash, `curl 8.x`, Python 3.12. `jq` is not installed
here, so the JSON filters are `python -c`. Traps are numbered inline and cited from §2, §3, §5 and §6.
**Every response below is literal.**

Two shell variables are used throughout:

```bash
G="https://services.arcgis.com/VTyQ9soqVukalItT/arcgis/rest/services/CoC_Geo_Type/FeatureServer/0"
UA="Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/126 Safari/537.36"
```

### Probe 1 — find the publisher's own catalogue, and read what is in it

```bash
curl -s "https://services.arcgis.com/VTyQ9soqVukalItT/arcgis/rest/services?f=json" -o hudsvc.json
python -c "
import json,re
d=json.load(open('hudsvc.json')); n=[s['name'] for s in d['services']]
print('TOTAL',len(n))
for x in n:
    if re.search(r'coc|homeless|point.?in.?time|inventory|shelter|hic', x, re.I): print(x)
"
```

```
TOTAL 292
ACS_5YR_Demographic_Estimate_Data_by_County
ACS_5YR_Demographic_Estimate_Data_by_Place
ACS_5YR_ESTIMATES_DEMOGRAPHIC_STATE
ACS_5YR_ESTIMATES_DEMOGRAPHIC_TRACT
CAA_CoC_point
CoC_CAA_and_PHA
CoC_Geo_Type
CoCandPIT
Homeless_Shelter_COVID_Vaccine_Priority_Map_with_Parameters_Set
Homeless_Shelters_COVID_Vaccine_Sites_Priority_Map
LED_for_COC_Grantee_Areas
TotalHAHomeless
Tribal_COC_Intersection
```

Confirming the host is the authority, not a republication:

```bash
curl -s "https://www.arcgis.com/sharing/rest/portals/VTyQ9soqVukalItT?f=json" \
 | python -c "import json,sys;d=json.load(sys.stdin);print('name',d.get('name'),'| urlKey',d.get('urlKey'))"
```

```
name Department of Housing and Urban Development | urlKey HUD
```

**`T1a` — the whole catalogue of 292 services contains no Housing Inventory Count layer.** The item search
below confirms it across the org's homelessness holdings; the inventory half of this application's
question **is not served by its own publisher**, and that finding is what sends §3.1 to the workbooks.

```bash
curl -s "https://www.arcgis.com/sharing/rest/search?q=orgid%3AVTyQ9soqVukalItT%20AND%20(homeless%20OR%20continuum)&f=json&num=40&sortField=modified&sortOrder=desc" \
 | python -c "
import json,sys,datetime
d=json.load(sys.stdin); print('total',d.get('total'))
for r in d['results'][:9]:
    m=datetime.datetime.fromtimestamp(r['modified']/1000,datetime.UTC).date()
    print(' ',r['type'],'|',r['title'][:52],'|',m)
"
```

```
total 28
  Feature Service | Fair Market Rents | 2026-04-20
  Feature Service | Continuum of Care (CoC) Grantee Areas | 2025-08-19
  Feature Service | Local Employment Dynamics (LED) for ESG Areas | 2025-07-29
  Feature Service | Local Employment Dynamics (LED) for COC Grantee Areas | 2025-07-29
  Feature Service | Emergency Solutions Grantee (ESG) Areas | 2025-07-29
  Dashboard | CoC Geography Type | 2025-02-10
  Web Map | CoC Geography Type | 2025-02-04
  Feature Service | CoC_Geo_Type | 2025-02-03
  Feature Service | granteelayer | 2024-01-09
```

### Probe 2 — identity of the geography lane. Read the OID; never assume it

```bash
curl -s "$G?f=json" -o geo0.json
python -c "
import json; d=json.load(open('geo0.json'))
for k in ['name','geometryType','objectIdField','objectIdFieldName','displayField','maxRecordCount']:
    print(k,'=',repr(d.get(k)))
print('extent sr:',d.get('extent',{}).get('spatialReference'))
for f in d['fields']: print('  ',f['name'],'|',f['type'],'|',repr(f.get('alias')))
"
```

```
name = 'CoC_Geo_type'
geometryType = 'esriGeometryPolygon'
objectIdField = 'OBJECTID_1'
objectIdFieldName = None
displayField = 'STATE_NAME'
maxRecordCount = 2000
extent sr: {'wkid': 4269, 'latestWkid': 4269}
   OBJECTID_1 | esriFieldTypeOID | 'OBJECTID_1'
   ST_1 | esriFieldTypeString | 'ST'
   STATE_NAME | esriFieldTypeString | 'STATE_NAME'
   COCNUM | esriFieldTypeString | 'COCNUM'
   COCNAME | esriFieldTypeString | 'COCNAME'
   HudNum | esriFieldTypeString | 'HudNum'
   Geo_Type | esriFieldTypeString | 'Geo_Type'
   ObjectID | esriFieldTypeInteger | 'ObjectID'
   Shape__Area | esriFieldTypeDouble | 'Shape__Area'
   Shape__Length | esriFieldTypeDouble | 'Shape__Length'
```

> **`T1` — THE DECOY OID, LITERALLY.** `objectIdFieldName` is **`null`**. The real object id is
> `OBJECTID_1` (`esriFieldTypeOID`). Sitting beside it is `ObjectID` — an `esriFieldTypeInteger` column,
> literally named `ObjectID`, carrying **different values**. Probe 4 shows a row where the real OID is
> `20` and the decoy is `198`. Selecting, highlighting or joining on the assumed field highlights the
> wrong Continuum, silently. **Derive the OID from `esriFieldTypeOID`, per layer, always.**

> **`T2` — NAD83, not Web Mercator and not WGS84.** `extent.spatialReference` is **`wkid 4269`**. Every
> query in this app appends `outSR=4326`. `Shape__Area` and `Shape__Length` are in the source CRS and are
> never measured.

> **`T18` — the item description over-claims.** HUD's own description of this item says it *"includes
> funding status information, as well as select Housing Inventory Count and Point-In-Time variables, as
> available."* The layer carries **ten fields**, and not one of them is a count. The catalogue's claim
> about a field is not a field.

### Probe 3 — count, and whether the count is honest

```bash
curl -s "$G/query?where=1%3D1&returnCountOnly=true&f=json"
curl -s "$G/query?where=1%3D1&returnIdsOnly=true&f=json" \
 | python -c "import json,sys;d=json.load(sys.stdin);print('objectIdFieldName:',d.get('objectIdFieldName'),'| n ids:',len(d['objectIds']))"
curl -s "$G/query?where=ST_1%3D%27CA%27&returnCountOnly=true&f=json"
```

```
{"count":387}
objectIdFieldName: OBJECTID_1 | n ids: 387
{"count":44}
```

The count and the ids agree. **California is 44 Continuums**, which is the number the study assumed and is
now measured.

### Probe 4 — the decoy, shown side by side

```bash
curl -s "$G/query?where=ST_1%3D%27CA%27&outFields=OBJECTID_1,ObjectID,COCNUM,COCNAME,HudNum,Geo_Type,ST_1&returnGeometry=false&resultRecordCount=6&f=json" \
 | python -c "
import json,sys
for f in json.load(sys.stdin)['features']: print(f['attributes'])
"
```

```
{'OBJECTID_1': 20, 'ObjectID': 198, 'COCNUM': 'CA-500', 'COCNAME': 'San Jose/Santa Clara City & County CoC', 'HudNum': 'CA-500', 'Geo_Type': 'Major Cities', 'ST_1': 'CA'}
{'OBJECTID_1': 21, 'ObjectID': 161, 'COCNUM': 'CA-501', 'COCNAME': 'San Francisco CoC', 'HudNum': 'CA-501', 'Geo_Type': 'Major Cities', 'ST_1': 'CA'}
{'OBJECTID_1': 22, 'ObjectID': 183, 'COCNUM': 'CA-502', 'COCNAME': 'Oakland, Berkeley/Alameda County CoC', 'HudNum': 'CA-502', 'Geo_Type': 'Major Cities', 'ST_1': 'CA'}
{'OBJECTID_1': 23, 'ObjectID': 373, 'COCNUM': 'CA-503', 'COCNAME': 'Sacramento City & County CoC', 'HudNum': 'CA-503', 'Geo_Type': 'Major Cities', 'ST_1': 'CA'}
{'OBJECTID_1': 24, 'ObjectID': 190, 'COCNUM': 'CA-504', 'COCNAME': 'Santa Rosa, Petaluma/Sonoma County CoC', 'HudNum': 'CA-504', 'Geo_Type': 'Other Urban CoCs', 'ST_1': 'CA'}
{'OBJECTID_1': 25, 'ObjectID': 214, 'COCNUM': 'CA-505', 'COCNAME': 'Contra Costa County CoC', 'HudNum': 'CA-505', 'Geo_Type': 'Suburban CoCs', 'ST_1': 'CA'}
```

> **`T17` — names drift between sources on the same key.** `CA-505` is **`Contra Costa County CoC`** here
> and **`Richmond/Contra Costa County CoC`** in both the Grantee layer and the Point-in-Time workbook
> (probe 8). **Join on `COCNUM`, never on a name**, and print the name from one nominated source so the
> table does not change wording when a lane is refreshed.

### Probe 5 — value shape of the category field, and the parser trap on the way

```bash
curl -s "$G/query?where=1%3D1&outFields=Geo_Type&returnDistinctValues=true&f=json" | python -c "import sys;print(repr(sys.stdin.read()[:80]))"
```

```
''
```

> **`T20` — an empty body where JSON was promised.** `returnDistinctValues=true` on this endpoint returned
> a **zero-byte body** on two of three attempts. `json.load` then raises a decode error at character 0, so
> the failure surfaces as a parser bug and gets debugged in the wrong place. Every fetch helper in this
> app sniffs the first character for `{` or `[` before parsing, retries once with a short backoff, and
> surfaces **`source unavailable — retrying`**. The `groupByFieldsForStatistics` form is the reliable one:

```bash
curl -s --get "$G/query" --data-urlencode "where=1=1" \
  --data-urlencode "groupByFieldsForStatistics=Geo_Type" \
  --data-urlencode 'outStatistics=[{"statisticType":"count","onStatisticField":"COCNUM","outStatisticFieldName":"n"}]' \
  --data-urlencode "f=json" \
 | python -c "
import json,sys
for f in json.load(sys.stdin)['features']: print(' ',f['attributes'])
"
```

```
  {'n': 4, 'Geo_Type': None}
  {'n': 48, 'Geo_Type': 'Major Cities'}
  {'n': 58, 'Geo_Type': 'Other Urban CoCs'}
  {'n': 111, 'Geo_Type': 'Rural CoCs'}
  {'n': 166, 'Geo_Type': 'Suburban CoCs'}
```

And for California:

```
  {'n': 9, 'Geo_Type': 'Major Cities'}
  {'n': 5, 'Geo_Type': 'Other Urban CoCs'}
  {'n': 11, 'Geo_Type': 'Rural CoCs'}
  {'n': 19, 'Geo_Type': 'Suburban CoCs'}
```

9 + 5 + 11 + 19 = **44**. ✔

> **`T19` — `Geo_Type` is `null` on 4 of 387 rows nationally** (0 of 44 in California). A category filter
> that does not model null drops those four Continuums out of a national scope without saying so. The
> scope filter carries an explicit **`type not published`** option.

> **`T16` — two vocabularies for one concept.** These four values are **not** the four the Point-in-Time
> workbook uses in its `CoC Category` column (`Major City CoC`, `Other Largely Urban CoC`,
> `Largely Rural CoC`, `Largely Suburban CoC`). Neither spelling is a superset of the other. The app takes
> its category from **one** source — this layer — and never cross-filters the two.

### Probe 6 — extent, geometry payload, and the size that decides the build

```bash
curl -s "$G/query?where=ST_1%3D%27CA%27&returnExtentOnly=true&outSR=4326&f=json"
```

```
{"extent":{"xmin":-124.41516320421759,"ymin":32.5342686623688,"xmax":-114.13122234529855,"ymax":42.009508987209109,"spatialReference":{"wkid":4326,"latestWkid":4326}}}
```

```bash
curl -s "$G/query?where=ST_1%3D%27CA%27&outFields=COCNUM,COCNAME,Geo_Type&returnGeometry=true&outSR=4326&f=geojson" \
     -o ca_cocs.geojson -w "bytes=%{size_download}\n"
for off in 0.001 0.005 0.01; do
  curl -s "$G/query?where=ST_1%3D%27CA%27&outFields=COCNUM,COCNAME,Geo_Type&returnGeometry=true&outSR=4326&maxAllowableOffset=$off&f=geojson" \
       -o "ca_$off.geojson" -w "maxAllowableOffset=$off bytes=%{size_download}\n"
done
```

```
bytes=14088190
maxAllowableOffset=0.001 bytes=371586
maxAllowableOffset=0.005 bytes=116780
maxAllowableOffset=0.01 bytes=66857
```

Every one of those responses carried **44 features**.

> **`T3` — 14 MB per pane, 28 MB for the app, before a single number is drawn.** Full-resolution
> California is **14,088,190 bytes** in one response; at `maxAllowableOffset=0.001` it is **371,586
> bytes** — **38× smaller** with no visible difference at the zoom levels this app opens on. **Drawing
> geometry is generalised; the join and every count use the full-resolution attributes.** This is the
> house rule *full resolution to measure, generalised to draw*, and here it is the difference between an
> app that opens and one that does not.

One California Continuum, at full resolution, to see why:

```bash
curl -s "$G/query?where=COCNUM%3D%27CA-507%27&outFields=COCNUM&returnGeometry=true&outSR=4326&f=geojson" \
     -o ca507.json -w "bytes=%{size_download}\n"
python -c "
import json; f=json.load(open('ca507.json'))['features'][0]
print('type',f['geometry']['type'],'| parts',len(f['geometry']['coordinates']))
"
```

```
bytes=440137
type MultiPolygon | parts 9
```

Marin County alone is 440 KB across 9 parts — these are coastline-following administrative boundaries, not
generalised county shapes.

### Probe 7 — the layer that looks like the whole answer, and is empty

```bash
L="https://services.arcgis.com/VTyQ9soqVukalItT/arcgis/rest/services/Continuum_of_Care_Grantee_Areas/FeatureServer/0"
curl -s "$L?f=json" | python -c "
import json,sys; d=json.load(sys.stdin)
print('objectIdField',repr(d.get('objectIdField')),'| objectIdFieldName',repr(d.get('objectIdFieldName')))
print('nfields',len(d['fields']))
"
curl -s "$L/query?where=1%3D1&outFields=*&returnGeometry=false&f=json" -o coc_all.json
python -c "
import json; fs=[f['attributes'] for f in json.load(open('coc_all.json'))['features']]
print('features returned:',len(fs))
for k in fs[0]:
    nn=sum(1 for a in fs if a[k] not in (None,''))
    print(f'{k:24s} populated {nn:4d} / {len(fs)}')
"
```

```
objectIdField 'OBJECTID' | objectIdFieldName None
nfields 61
features returned: 387
OBJECTID                 populated  387 / 387
COCNAME                  populated  387 / 387
STUSAB                   populated    0 / 387
COCNUM                   populated  387 / 387
STATE_NAME               populated  387 / 387
PPRN                     populated  387 / 387
ES_CN_HWACW              populated    0 / 387
ES_CN_HWOA_TOT           populated    0 / 387
ES_CN_HWOC               populated    0 / 387
ES_CN_VET                populated    0 / 387
ES_VSO_HWAC_TOT          populated    0 / 387
ES_VSO_HWOA_TOT          populated    0 / 387
ES_VSO_HWOC_TOT          populated    0 / 387
ES_VSO_VET_TOT           populated    0 / 387
TH_CN_HWAC_TOT           populated    0 / 387
TH_CN_HWOA               populated    0 / 387
TH_CN_HWOC               populated    0 / 387
TH_CN_VET                populated    0 / 387
RRH_CN_HWAC_TOT          populated    0 / 387
RRH_CN_HWOA              populated    0 / 387
RRH_CN_HWOC              populated    0 / 387
RRH_CN_VET               populated    0 / 387
PSH_CN_HWAC_TOT          populated    0 / 387
PSH_CN_HWOA              populated    0 / 387
PSH_CN_HWOC              populated    0 / 387
PSH_CN_VET               populated    0 / 387
PSH_CN_CH                populated    0 / 387
PSH_U_HWAC_TOT           populated  385 / 387
PSH_U_HWOA               populated  385 / 387
PSH_U_HWOC               populated  385 / 387
PSH_U_VET                populated  385 / 387
PSH_U_CH                 populated  385 / 387
SH_CN_HWOA               populated    0 / 387
SH_CN_HWOC               populated    0 / 387
SH_CN_VET                populated    0 / 387
SH_PERS_HWOA             populated    0 / 387
UNSH_PERS_HWOA           populated  385 / 387
SH_PERS_HWOC             populated  385 / 387
UNSH_PERS_HWOC           populated  385 / 387
SH_PERS_HWAC             populated  385 / 387
UNSH_PERS_HWAC           populated  385 / 387
SH_CH                    populated  385 / 387
UNSH_CH                  populated  385 / 387
SH_UY                    populated    0 / 387
UNSH_UY                  populated    0 / 387
SH_VETS                  populated  385 / 387
UNSH_VETS                populated  385 / 387
STATE                    populated    0 / 387
CONTACT_TYPE             populated    0 / 387
PREFIX                   populated    0 / 387
FIRST_NAME               populated    0 / 387
LAST_NAME                populated    0 / 387
SUFFIX                   populated    0 / 387
TITLE                    populated    0 / 387
PRIMARY_PHONE            populated    0 / 387
PRIMARY_PHONE_EXT        populated    0 / 387
FAX                      populated    0 / 387
EMAIL_ADDRESS            populated    0 / 387
YEAR                     populated    0 / 387
Shape__Area              populated  387 / 387
Shape__Length            populated  387 / 387
```

> **`T4` — THE WHOLE SCHEMA, NONE OF THE DATA.** This layer advertises every field this application needs
> — emergency shelter, transitional housing, safe haven, rapid re-housing and permanent supportive housing
> beds, veteran and chronic dedication, sheltered and unsheltered persons — and **every one of them is
> blank on all 387 rows**. So are `YEAR`, `STUSAB` and `STATE`, so a build on this layer would have **no
> vintage to print**, which alone disqualifies it against this recipe's own §1 commitment. The only
> populated bed fields are `PSH_U_*`: **beds under development**. An app built here would report that
> every Continuum's entire inventory is not yet built. *This is why the rule is that a field name may not
> enter a design until a response has shown it — a schema is not data.*

> **`T5` — `SH` means two different things in the same table.** `SH_CN_*` is **Safe Haven** beds;
> `SH_PERS_*` is **Sheltered** persons. Read as one prefix family, an app pairs a project-type inventory
> with a whole-system count and inverts its own answer. Anyone tempted back to this layer must read the
> prefix twice.

> **`T4a` — and even the populated half is half-populated.** `SH_PERS_HWOA` (sheltered adult-only
> households) is blank on all 387 while `UNSH_PERS_HWOA` is populated on 385. `SH_UY` and `UNSH_UY`
> (unaccompanied youth, both sides) are blank on all 387. The youth subpopulation — one of the three the
> rule collects bed-level targeting for — **does not exist in HUD's served copy at all.**

### Probe 8 — the served Point-in-Time table, and the published zero that means "not counted"

```bash
T="https://services.arcgis.com/VTyQ9soqVukalItT/arcgis/rest/services/CoCandPIT/FeatureServer/25"
curl -s "$T?f=json" | python -c "
import json,sys;d=json.load(sys.stdin)
print('name',d.get('name'),'| objectIdFieldName',repr(d.get('objectIdFieldName')),'| nfields',len(d['fields']))
for f in d['fields'][:8]: print('  ',f['name'],'|',repr(f.get('alias')))
"
curl -s "$T/query?where=1%3D1&returnCountOnly=true&f=json"
curl -s "$T/query?where=1%3D1&outFields=Type_of_Count&returnDistinctValues=true&f=json" \
 | python -c "import json,sys;print([f['attributes'] for f in json.load(sys.stdin)['features']])"
```

```
name PITCount | objectIdFieldName None | nfields 355
   OBJECTID | 'OBJECTID'
   CoC_Number | 'CoC Number'
   CoC_Name | 'CoC Name'
   CoC_Category | 'CoC Category'
   Type_of_Count | 'Type of Count'
   Overall_Homeless__2021 | 'Overall Homeless, 2021'
   Sheltered_ES_Homeless__2021 | 'Sheltered ES Homeless, 2021'
   Sheltered_ES_Homeless___Under_1 | 'Sheltered ES Homeless - Under 18, 2021'
{"count":392}
[{'Type_of_Count': None}, {'Type_of_Count': 'Sheltered and full unsheltered'}, {'Type_of_Count': 'Sheltered and partial unsheltered'}, {'Type_of_Count': 'Sheltered-Only Count'}]
```

```bash
curl -s "$T/query?where=CoC_Number+LIKE+%27CA-%25%27&outFields=CoC_Number,CoC_Name,Type_of_Count,Overall_Homeless__2021,Sheltered_Total_Homeless__2021,Unsheltered_Homeless__2021,Sheltered_Total_Chronically_Hom&returnGeometry=false&resultRecordCount=6&f=json" \
 | python -c "
import json,sys
for f in json.load(sys.stdin)['features']: print(f['attributes'])
"
```

```
{'CoC_Number': 'CA-500', 'CoC_Name': 'San Jose/Santa Clara City & County CoC', 'Type_of_Count': 'Sheltered-Only Count', 'Overall_Homeless__2021': 2301, 'Sheltered_Total_Homeless__2021': 2301, 'Unsheltered_Homeless__2021': 0, 'Sheltered_Total_Chronically_Hom': 1028}
{'CoC_Number': 'CA-501', 'CoC_Name': 'San Francisco CoC', 'Type_of_Count': 'Sheltered-Only Count', 'Overall_Homeless__2021': 4000, 'Sheltered_Total_Homeless__2021': 4000, 'Unsheltered_Homeless__2021': 0, 'Sheltered_Total_Chronically_Hom': 1668}
{'CoC_Number': 'CA-502', 'CoC_Name': 'Oakland, Berkeley/Alameda County CoC', 'Type_of_Count': 'Sheltered-Only Count', 'Overall_Homeless__2021': 2546, 'Sheltered_Total_Homeless__2021': 2546, 'Unsheltered_Homeless__2021': 0, 'Sheltered_Total_Chronically_Hom': 950}
{'CoC_Number': 'CA-503', 'CoC_Name': 'Sacramento City & County CoC', 'Type_of_Count': 'Sheltered-Only Count', 'Overall_Homeless__2021': 1885, 'Sheltered_Total_Homeless__2021': 1885, 'Unsheltered_Homeless__2021': 0, 'Sheltered_Total_Chronically_Hom': 634}
{'CoC_Number': 'CA-504', 'CoC_Name': 'Santa Rosa, Petaluma/Sonoma County CoC', 'Type_of_Count': 'Sheltered-Only Count', 'Overall_Homeless__2021': 787, 'Sheltered_Total_Homeless__2021': 787, 'Unsheltered_Homeless__2021': 0, 'Sheltered_Total_Chronically_Hom': 245}
{'CoC_Number': 'CA-505', 'CoC_Name': 'Richmond/Contra Costa County CoC', 'Type_of_Count': 'Sheltered-Only Count', 'Overall_Homeless__2021': 820, 'Sheltered_Total_Homeless__2021': 820, 'Unsheltered_Homeless__2021': 0, 'Sheltered_Total_Chronically_Hom': 396}
```

Six Continuums, six `Sheltered-Only Count` flags, six published zeros. The census over all 392 rows:

```bash
curl -s "$T/query?where=1%3D1&outFields=CoC_Number,Type_of_Count,Unsheltered_Homeless__2021&returnGeometry=false&resultRecordCount=5000&f=json" -o pitrows.json
python -c "
import json,collections
fs=[f['attributes'] for f in json.load(open('pitrows.json'))['features']]
print('rows returned:',len(fs))
for k,v in collections.Counter(a['Type_of_Count'] for a in fs).most_common(): print(' ',repr(k),v)
ca=[a for a in fs if (a['CoC_Number'] or '').startswith('CA-')]
print('CA rows:',len(ca))
print('CA Type_of_Count:',collections.Counter(a['Type_of_Count'] for a in ca))
print('CA unsheltered == 0:',sum(1 for a in ca if a['Unsheltered_Homeless__2021']==0))
print('national unsheltered == 0:',sum(1 for a in fs if a['Unsheltered_Homeless__2021']==0))
print('rows with a null CoC_Number:',sum(1 for a in fs if not a['CoC_Number']))
"
```

```
rows returned: 392
  'Sheltered-Only Count' 162
  'Sheltered and full unsheltered' 150
  'Sheltered and partial unsheltered' 76
  None 4
CA rows: 44
CA Type_of_Count: Counter({'Sheltered-Only Count': 36, 'Sheltered and full unsheltered': 4, 'Sheltered and partial unsheltered': 4})
CA unsheltered == 0: 36
national unsheltered == 0: 167
rows with a null CoC_Number: 2
```

> **`T7` — A PUBLISHED ZERO THAT MEANS "NOT COUNTED".** In HUD's served 2021 table,
> **`Unsheltered_Homeless__2021 = 0` for 36 of California's 44 Continuums** — and `Type_of_Count` says
> `Sheltered-Only Count` for exactly those 36. 167 zeros nationally. 2021 is the year the federal
> unsheltered count was waived. An application that painted this column would report that thirty-six
> Californian Continuums have **no unsheltered homelessness**, from a source that never says otherwise.
> This is the single most dangerous cell in this data, and §2.4's `not counted — sheltered-only count`
> state exists because of it.

> **`T6` — truncated names, disambiguated only by the alias.** Field names are cut to 31 characters and
> de-duplicated with numeric suffixes: `Sheltered_ES_Homeless___Under_1` is *"Under 18"*, while
> `Sheltered_ES_Homeless___Age_18_` is *"Age 18 to 24"*. Nothing in the name says which. Read the alias,
> or bind the wrong age band.

> **Vintage.** The item behind this table was last modified **2022-04-18** and every alias ends `, 2021`.
> **It is four counts out of date**, which is the second reason §3.1 goes to the workbooks.

### Probe 9 — the publisher's actual data files, and the two gates in front of them

```bash
curl -sI "https://www.huduser.gov/portal/sites/default/files/xls/2007-2025-HIC-Counts-by-CoC.xlsx" | head -1
curl -sI -A "$UA" -H "Origin: http://localhost:8041" \
     "https://www.huduser.gov/portal/sites/default/files/xls/2007-2025-HIC-Counts-by-CoC.xlsx" \
 | grep -i "HTTP/\|content-type\|content-length\|access-control-allow-origin\|last-modified"
curl -sI "https://www.hudexchange.info/programs/hdx/pit-hic/" | head -1
```

```
HTTP/1.1 202 Accepted
HTTP/1.1 200 OK
Content-Type: application/vnd.openxmlformats-officedocument.spreadsheetml.sheet
Content-Length: 2598803
Last-Modified: Fri, 29 May 2026 18:22:57 GMT
```

```
HTTP/1.1 404 Not Found
```

> **`T14` — TWO DIFFERENT REFUSALS, NEITHER OF THEM AN ERROR MESSAGE.** `huduser.gov` answers a default
> `curl` with **`HTTP 202 Accepted` and a zero-byte body** — a bot challenge that looks like a success. A
> browser `User-Agent` gets `200` and the file. `hudexchange.info` answers a default `curl` with
> **`404 Not Found` at every path including the site root**, and `200` with a browser UA. Neither host
> says "blocked". A fetch helper that trusts the status line reports "downloaded 0 bytes, HTTP 202" and
> the failure gets debugged as a parsing problem.

> **`T15` — NO CORS, SO THIS IS NEVER A RUNTIME LANE.** The response carries **no
> `Access-Control-Allow-Origin` header at all**. The two workbooks that hold both halves of this
> application's question **cannot be fetched browser-direct, ever**. They are a build-time input, fetched
> server-side with a browser `User-Agent` and converted (§5). This is a design fact, decided here, and not
> a runtime surprise.

The file listing that names them, from the 2025 AHAR page:

```bash
curl -sL -A "$UA" "https://www.huduser.gov/portal/datasets/ahar/2025-ahar-part-1-pit-estimates-of-homelessness-in-the-us.html" -o ahar25.html
python -c "
import re
h=open('ahar25.html',encoding='utf-8',errors='replace').read()
for m in re.finditer(r'href=\"([^\"]+)\"[^>]*>(.{0,140}?)</a>', h, re.S):
    u,t=m.group(1),re.sub(r'<[^>]+>','',m.group(2)).strip()
    if re.search(r'\.xlsx|\.xlsb|\.csv', u, re.I): print(u,'||',t[:60])
"
```

```
/portal/sites/default/files/xls/2007-2025-PIT-Counts-by-CoC.xlsb || 2007 - 2025 Point-in-Time Estimates by CoC
/portal/sites/default/files/xls/2007-2025-PIT-Counts-by-State.xlsb || 2007 - 2025 Point-in-Time Estimates by State
/portal/sites/default/files/xls/2007-2025-HIC-Counts-by-CoC.xlsx || 2007 - 2025 Housing Inventory Count by CoC
/portal/sites/default/files/xls/2007-2025-HIC-Counts-by-State.xlsx || 2007 - 2025 Housing Inventory Count by State
/portal/sites/default/files/xls/2011-2025-PIT-Veteran-Counts-by-CoC.xlsx || 2011 - 2025 PIT Veteran Counts by CoC
/portal/sites/default/files/xls/2025-HIC-Counts-by-State.csv || 2025 Housing Inventory Count (Raw File)
```

```bash
for f in 2007-2025-HIC-Counts-by-CoC.xlsx 2007-2025-PIT-Counts-by-CoC.xlsb; do
  curl -sL -A "$UA" -o "$f" -w "$f http=%{http_code} type=%{content_type} bytes=%{size_download}\n" \
    "https://www.huduser.gov/portal/sites/default/files/xls/$f"
done
```

```
2007-2025-HIC-Counts-by-CoC.xlsx http=200 type=application/vnd.openxmlformats-officedocument.spreadsheetml.sheet bytes=2598803
2007-2025-PIT-Counts-by-CoC.xlsb http=200 type=application/vnd.ms-excel.sheet.binary.macroEnabled.12 bytes=8859426
```

> **The counted-need file is `.xlsb`** — binary Excel. `openpyxl` cannot open it; `pyxlsb` can
> (`pip install pyxlsb`). The build step names the dependency rather than discovering it.

### Probe 10 — the Housing Inventory Count sheet: schema, the `Total` row, the duplicate headers

```bash
python -c "
import openpyxl
wb=openpyxl.load_workbook('2007-2025-HIC-Counts-by-CoC.xlsx', read_only=True, data_only=True)
print('sheets:',wb.sheetnames)
ws=wb['2025']; print('dims:',ws.max_row,'x',ws.max_column)
hdr=next(ws.iter_rows(min_row=1,max_row=1,values_only=True))
for i in (0,1,2,4,5,6,7,12,13,14,26,36,46,54,55,56,64,65,66,67,75,76): print(i,repr(hdr[i]))
"
```

```
sheets: ['2025', '2024', '2023', '2022', '2021', '2020', '2019', '2018', '2017', '2016', '2015', '2014', '2013', '2012', '2011', '2010', '2009', '2008', '2007', 'Revisions']
dims: 388 x 77
0 'CoC Number'
1 'Total Year-Round Beds (ES, TH, SH)'
2 'Total Non-DV Year-Round Beds (ES, TH, SH)'
4 'HMIS Participation Rate for Year-Round Beds (ES, TH, SH)'
5 'Total Year-Round Beds (ES)'
6 'Total Year-Round Beds (TH)'
7 'Total Year-Round Beds (SH)'
12 'Dedicated Veteran Beds (ES, TH, SH)'
13 'Dedicated Youth Beds (ES, TH, SH)'
14 'Total Year-Round Beds (ES)'
26 'Total Year-Round Beds (TH)'
36 'Total Year-Round Beds (SH)'
46 'Total Year-Round Beds (RRH)'
54 'Dedicated Veteran Beds (RRH)'
55 'Dedicated Youth Beds (RRH)'
56 'Total Year-Round Beds (PSH)'
64 'Dedicated Veteran Beds (PSH)'
65 'Dedicated Youth Beds (PSH)'
66 'Dedicated Chronically Homeless Beds (PSH)'
67 'Total Year-Round Beds (OPH)'
75 'Dedicated Veteran Beds (OPH)'
76 'Dedicated Youth Beds (OPH)'
```

> **`T11` — DUPLICATE COLUMN HEADERS.** `Total Year-Round Beds (ES)` is at index **5 and 14**; `(TH)` at
> **6 and 26**; `(SH)` at **7 and 36**. `pandas.read_excel` de-duplicates them into `...(ES).1`; a
> hand-written `{header: index}` dict silently keeps whichever it saw last. **Read by index**, and assert
> the header text at that index in the live suite so a republished workbook goes red instead of quietly
> wrong.

> **The three dedication categories are all here, and only here.** `Dedicated Veteran Beds`,
> `Dedicated Youth Beds` and `Dedicated Chronically Homeless Beds (PSH)` — chronic dedication on PSH only,
> exactly as the rule collects it. Compare probe 7: the youth column that HUD's served copy does not have
> at all.

```bash
python -c "
import openpyxl
wb=openpyxl.load_workbook('2007-2025-HIC-Counts-by-CoC.xlsx', read_only=True, data_only=True)
rows=[list(r) for r in wb['2025'].iter_rows(values_only=True)]
print('row count incl header =',len(rows))
print('last row[:8] =',rows[-1][:8])
"
```

```
row count incl header = 388
last row[:8] = ['Total', 488985, 444472, 385199, 0.7878, 402719, 83957, 2309]
```

> **`T9` — THE `Total` ROW IS INSIDE THE DATA.** The 2025 sheet's last row is keyed `'Total'` and carries
> the **national** inventory — 488,985 crisis beds, and a national HMIS participation rate of 78.78%. A
> naive read makes it a 388th Continuum whose inventory is the whole country's, at the top of every class
> break and in every statewide sum. Drop the row whose key is not a Continuum number, and **assert 386
> rows**, not 387.

### Probe 11 — the Point-in-Time sheet: 1,019 columns, and where the nine reads live

```bash
python -c "
from pyxlsb import open_workbook
wb=open_workbook('2007-2025-PIT-Counts-by-CoC.xlsb')
print('sheets:',wb.sheets[:12])
with wb.get_sheet('2025') as ws:
    for row in ws.rows(): hdr=[c.v for c in row]; break
print('ncols',len(hdr))
open('pit2025_hdr.txt','w',encoding='utf-8').write('\n'.join(f'{i}\t{h}' for i,h in enumerate(hdr)))
want={'CoC Number','CoC Name','CoC Category','Count Types','Overall Homeless','Sheltered ES Homeless','Sheltered TH Homeless','Sheltered SH Homeless','Sheltered Total Homeless','Unsheltered Homeless','Overall Chronically Homeless','Sheltered Total Chronically Homeless','Unsheltered Chronically Homeless','Overall Homeless Veterans','Sheltered Total Homeless Veterans','Unsheltered Homeless Veterans','Overall Homeless Unaccompanied Youth (Under 25)','Sheltered Total Homeless Unaccompanied Youth (Under 25)','Unsheltered Homeless Unaccompanied Youth (Under 25)'}
for i,h in enumerate(hdr):
    if h in want: print(i,'|',h)
"
```

```
sheets: ['2025', '2024', '2023', '2022', '2021', '2020', '2019', '2018', '2017', '2016', '2015', 'Table_categories']
ncols 1019
0 | CoC Number
1 | CoC Name
2 | CoC Category
3 | Count Types
4 | Overall Homeless
36 | Sheltered ES Homeless
68 | Sheltered TH Homeless
100 | Sheltered SH Homeless
132 | Sheltered Total Homeless
164 | Unsheltered Homeless
553 | Overall Chronically Homeless
556 | Sheltered Total Chronically Homeless
557 | Unsheltered Chronically Homeless
567 | Overall Homeless Veterans
667 | Sheltered Total Homeless Veterans
692 | Unsheltered Homeless Veterans
717 | Overall Homeless Unaccompanied Youth (Under 25)
817 | Sheltered Total Homeless Unaccompanied Youth (Under 25)
842 | Unsheltered Homeless Unaccompanied Youth (Under 25)
```

All nineteen columns the design depends on exist and are named unambiguously in the workbook — unlike the
served copy in probe 8.

```bash
python -c "
from pyxlsb import open_workbook
import collections
wb=open_workbook('2007-2025-PIT-Counts-by-CoC.xlsb')
with wb.get_sheet('2025') as ws: rows=[[c.v for c in r] for r in ws.rows()]
data=[r for r in rows[1:] if r[0] and len(str(r[0]))<=8]
print('data rows:',len(data))
print('Count Types:',collections.Counter(r[3] for r in data))
ca=[r for r in data if str(r[0]).startswith('CA-')]
print('CA rows:',len(ca),'| CA Count Types:',collections.Counter(r[3] for r in ca))
print('last key in the sheet:',repr(rows[-1][0])[:110])
"
```

```
data rows: 386
Count Types: Counter({'Sheltered and Unsheltered Count': 357, 'Sheltered-Only Count': 29, None: 1})
CA rows: 44 | CA Count Types: Counter({'Sheltered and Unsheltered Count': 30, 'Sheltered-Only Count': 14})
last key in the sheet: '"a MO-604 covers territory in both Missouri and Kansas. The record described in this file represents the CoC\'s'
```

> **`T10` — A FOOTNOTE IN THE KEY COLUMN, AND A KEY WITH A FOOTNOTE MARKER ON IT.** The sheet's last row
> is a **paragraph of prose in the `CoC Number` column**. And Kansas City is keyed **`MO-604a`** here while
> the Housing Inventory Count workbook and both boundary layers say **`MO-604`**. A straight key join
> drops that Continuum from the comparison without a word. Normalise the trailing footnote marker, and
> reject any key that is not `^[A-Z]{2}-\d{3}[a-z]?$`.

```bash
python -c "
from pyxlsb import open_workbook
wb=open_workbook('2007-2025-PIT-Counts-by-CoC.xlsb')
I={'num':0,'ct':3,'overall':4,'shTot':132,'unsh':164,'chOv':553,'chUn':557,'vetOv':567,'vetSh':667,'yOv':717,'ySh':817}
with wb.get_sheet('2025') as ws:
    for r in ws.rows():
        v=[c.v for c in r]
        if v[0] in ('CA-500','CA-501','CA-600','CA-602'):
            print({k:v[i] for k,i in I.items()})
"
```

```
{'num': 'CA-500', 'ct': 'Sheltered and Unsheltered Count', 'overall': 10711.0, 'shTot': 3239.0, 'unsh': 7472.0, 'chOv': 4650.0, 'chUn': 3219.0, 'vetOv': 378.0, 'vetSh': 80.0, 'yOv': 349.0, 'ySh': 144.0}
{'num': 'CA-501', 'ct': 'Sheltered-Only Count', 'overall': 8671.0, 'shTot': 4317.0, 'unsh': 4354.0, 'chOv': 3214.0, 'chUn': 1314.0, 'vetOv': 580.0, 'vetSh': 112.0, 'yOv': 1118.0, 'ySh': 323.0}
{'num': 'CA-600', 'ct': 'Sheltered and Unsheltered Count', 'overall': 67777.0, 'shTot': 23362.0, 'unsh': 44415.0, 'chOv': 27561.0, 'chUn': 21066.0, 'vetOv': 3050.0, 'vetSh': 594.0, 'yOv': 2307.0, 'ySh': 1192.0}
{'num': 'CA-602', 'ct': 'Sheltered-Only Count', 'overall': 7710.0, 'shTot': 3537.0, 'unsh': 4173.0, 'chOv': 3227.0, 'chUn': 1600.0, 'vetOv': 303.0, 'vetSh': 55.0, 'yOv': 255.0, 'ySh': 119.0}
```

> **`T8` — `Sheltered-Only Count` DOES NOT MEAN THE UNSHELTERED NUMBER IS MISSING — IT MEANS IT IS FROM A
> DIFFERENT NIGHT.** San Francisco (`CA-501`) is flagged `Sheltered-Only Count` in 2025 and still carries
> **4,354 unsheltered**: HUD carries the Continuum's most recent unsheltered count forward, because the
> unsheltered count is required only biennially while the sheltered count is annual. **14 of California's
> 44 are in this state in 2025.** Two halves of one row, from two different Januaries. §2.4's
> `carried forward` state exists for exactly this, and it is a first-order design consequence rather than
> a footnote: a comparison that does not say so is dishonest.

### Probe 12 — value shape: the string in the numeric column

```bash
python -c "
import openpyxl, collections
wb=openpyxl.load_workbook('2007-2025-HIC-Counts-by-CoC.xlsx', read_only=True, data_only=True)
rows=[list(r) for r in wb['2025'].iter_rows(values_only=True)]
hdr=rows[0]; data=[r for r in rows[1:] if r[0] and r[0]!='Total']
odd=collections.Counter()
for r in data:
    for v in r[1:]:
        if v is not None and not isinstance(v,(int,float)): odd[repr(v)]+=1
print('non-numeric cell values:',odd.most_common(5))
print('None cells:',sum(1 for r in data for v in r[1:] if v is None))
col=collections.Counter(); rowc=collections.Counter()
for r in data:
    for i,v in enumerate(r):
        if v=='.': col[f'{hdr[i]} [col {i}]']+=1; rowc[r[0]]+=1
for k,v in col.most_common(): print('  ',k,'->',v)
print('rows carrying a \".\":',len(rowc),'of',len(data))
print('CA rows carrying a \".\":',len([k for k in rowc if str(k).startswith('CA-')]))
"
```

```
non-numeric cell values: [("'.'", 447)]
None cells: 0
   HMIS Participation Rate for Year-Round Beds (SH) [col 39] -> 303
   HMIS Participation Rate for Year-Round Beds (OPH) [col 70] -> 109
   HMIS Participation Rate for Year-Round Beds (TH) [col 29] -> 19
   HMIS Participation Rate for Year-Round Beds (RRH) [col 49] -> 8
   HMIS Participation Rate for Year-Round Beds (PSH) [col 59] -> 7
   HMIS Participation Rate for Year-Round Beds (ES) [col 17] -> 1
rows carrying a ".": 318 of 386
CA rows carrying a ".": 36
```

> **`T12` — `'.'` IS A STRING IN AN OTHERWISE NUMERIC COLUMN, AND IT MEANS "UNDEFINED", NOT "ZERO".**
> 447 cells in the 2025 sheet, all of them HMIS-participation *rates* over a zero denominator — the
> Continuum has no beds of that project type, so a participation rate does not exist. Coerced to a number
> it becomes `0`, and **"0% HMIS coverage" is a completely different claim from "this Continuum has no
> safe haven beds"** — one is a data-quality failure, the other is an inventory fact. §2.4's
> `n/a — no beds of this type` state exists for this.
>
> **And the honest corollary:** there is **no suppressed cell anywhere in the 2025 Housing Inventory
> Count**. HUD publishes the Continuum-level bed counts unsuppressed. The suppressed state in §2.4 is
> built and tested anyway, because the customer's own finer aggregation will meet one.

### Probe 13 — the join, reconciled across all four sources

```bash
curl -s "$G/query?where=1%3D1&outFields=COCNUM,COCNAME,ST_1,Geo_Type&returnGeometry=false&f=json" -o geo_all.json
curl -s "https://services.arcgis.com/VTyQ9soqVukalItT/arcgis/rest/services/Continuum_of_Care_Grantee_Areas/FeatureServer/0/query?where=1%3D1&outFields=COCNUM&returnGeometry=false&f=json" -o gr_all.json
python -c "
import json, openpyxl
from pyxlsb import open_workbook
geo=[f['attributes'] for f in json.load(open('geo_all.json'))['features']]
gr =[f['attributes'] for f in json.load(open('gr_all.json'))['features']]
gset={a['COCNUM'] for a in geo}; grset={a['COCNUM'] for a in gr}
print('CoC_Geo_Type rows:',len(geo),' Grantee rows:',len(gr))
print('geo vs grantee symmetric difference:',sorted(gset^grset))
wb=openpyxl.load_workbook('2007-2025-HIC-Counts-by-CoC.xlsx',read_only=True,data_only=True)
hic=[r[0] for r in wb['2025'].iter_rows(values_only=True)][1:]
hic=[h for h in hic if h and h!='Total']
pb=open_workbook('2007-2025-PIT-Counts-by-CoC.xlsb')
import re; KEY=re.compile(r'^[A-Z]{2}-[0-9]{3}[a-z]?$')
pk=[]
with pb.get_sheet('2025') as ws:
    for row in ws.rows():
        k=[c.v for c in row][0]
        if isinstance(k,str) and KEY.match(k): pk.append(k.rstrip('a') if k.endswith('a') else k)
print('HIC real rows:',len(hic),'PIT real rows:',len(pk))
print('HIC not in polygons:',sorted(set(hic)-gset))
print('polygons not in HIC :',sorted(gset-set(hic)))
print('PIT not in polygons:',sorted(set(pk)-gset))
print('polygons not in PIT :',sorted(gset-set(pk)))
print('CA - polygons',len([a for a in geo if a['ST_1']=='CA']),
      '| HIC',len([h for h in hic if h.startswith('CA-')]),
      '| PIT',len([p for p in pk if p.startswith('CA-')]))
"
```

```
CoC_Geo_Type rows: 387  Grantee rows: 387
geo vs grantee symmetric difference: []
HIC real rows: 386 PIT real rows: 386
HIC not in polygons: ['TX-625']
polygons not in HIC : ['AS-500', 'MP-500']
PIT not in polygons: ['TX-625']
polygons not in PIT : ['AS-500', 'MP-500']
CA - polygons 44 | HIC 44 | PIT 44
```

> **`T13` — THE JOIN IS NOT ONE-TO-ONE, AND THE APP MUST SAY SO.** 387 boundaries, 386 inventory rows,
> 386 count rows. **`TX-625` has both counts and no published boundary**; **`AS-500` (American Samoa) and
> `MP-500` (Northern Mariana Islands) have boundaries and no counts.** A left join on the polygons silently
> loses Texas-625 from every national total; a left join on the counts silently paints American Samoa in
> the lowest class. §2.4 carries a named state for each direction, and the national scope prints
> **`386 of 387 boundaries carry a 2025 count · 1 Continuum has counts and no boundary`**.
>
> **California joins cleanly: 44 = 44 = 44**, and the two HUD boundary layers agree on all 387 keys —
> which is the one useful thing the empty Grantee layer contributes.
>
> **Two guards are doing work in that script.** The regex `^[A-Z]{2}-[0-9]{3}[a-z]?$` rejects the
> footnote paragraph *and* a blank key row — without it the Point-in-Time side reports **387** rows and an
> empty string appears in the difference. And `k.rstrip('a')` normalises the footnote marker; without it
> the difference carries both `MO-604a` and `MO-604`, and one more Continuum falls out silently (`T10`).

### Probe 14 — the numbers this app will put on screen, computed from the two workbooks

Statewide roll-ups for California, 2025 — reproducible from the two files above, and the source of every
figure quoted in §2:

```bash
python -c "
import openpyxl
from pyxlsb import open_workbook
wb=openpyxl.load_workbook('2007-2025-HIC-Counts-by-CoC.xlsx',read_only=True,data_only=True)
rows=[list(r) for r in wb['2025'].iter_rows(values_only=True)]
hdr=rows[0]; data=[r for r in rows[1:] if r[0] and r[0]!='Total']
idx=lambda n,o=0:[i for i,h in enumerate(hdr) if h==n][o]
ca=[r for r in data if str(r[0]).startswith('CA-')]
s=lambda i: sum(r[i] for r in ca if isinstance(r[i],(int,float)))
for lbl,i in [('ES',idx('Total Year-Round Beds (ES)',1)),('TH',idx('Total Year-Round Beds (TH)',1)),
              ('SH',idx('Total Year-Round Beds (SH)',1)),('RRH',idx('Total Year-Round Beds (RRH)')),
              ('PSH',idx('Total Year-Round Beds (PSH)')),('OPH',idx('Total Year-Round Beds (OPH)')),
              ('crisis (ES,TH,SH)',idx('Total Year-Round Beds (ES, TH, SH)')),
              ('crisis non-DV',idx('Total Non-DV Year-Round Beds (ES, TH, SH)')),
              ('vet dedicated, crisis',idx('Dedicated Veteran Beds (ES, TH, SH)')),
              ('youth dedicated, crisis',idx('Dedicated Youth Beds (ES, TH, SH)')),
              ('chronic dedicated (PSH)',idx('Dedicated Chronically Homeless Beds (PSH)'))]:
    print(f'  HIC {lbl:26s}', s(i))
print('  HIC vet dedicated, permanent  ', s(idx('Dedicated Veteran Beds (RRH)'))+s(idx('Dedicated Veteran Beds (PSH)'))+s(idx('Dedicated Veteran Beds (OPH)')))
print('  HIC youth dedicated, permanent', s(idx('Dedicated Youth Beds (RRH)'))+s(idx('Dedicated Youth Beds (PSH)'))+s(idx('Dedicated Youth Beds (OPH)')))
pb=open_workbook('2007-2025-PIT-Counts-by-CoC.xlsb')
P={'overall':4,'shES':36,'shTH':68,'shSH':100,'shTot':132,'unsh':164,'chOv':553,'chSh':556,'chUn':557,'vetOv':567,'vetSh':667,'vetUn':692,'yOv':717,'ySh':817,'yUn':842}
with pb.get_sheet('2025') as ws: pit=[[c.v for c in r] for r in ws.rows()]
pca=[r for r in pit[1:] if r[0] and str(r[0]).startswith('CA-')]
print('  --- PIT, n =',len(pca))
for k,i in P.items(): print(f'  PIT {k:26s}', int(sum(r[i] for r in pca if isinstance(r[i],(int,float)))))
"
```

```
  HIC ES                         62521
  HIC TH                         13292
  HIC SH                         381
  HIC RRH                        32272
  HIC PSH                        85629
  HIC OPH                        29712
  HIC crisis (ES,TH,SH)          76194
  HIC crisis non-DV              72800
  HIC vet dedicated, crisis      2553
  HIC youth dedicated, crisis    3308
  HIC chronic dedicated (PSH)    23833
  HIC vet dedicated, permanent   29786
  HIC youth dedicated, permanent 3239
  --- PIT, n = 44
  PIT overall                    181934
  PIT shES                       56290
  PIT shTH                       9739
  PIT shSH                       322
  PIT shTot                      66351
  PIT unsh                       115583
  PIT chOv                       68949
  PIT chSh                       21621
  PIT chUn                       47328
  PIT vetOv                      8686
  PIT vetSh                      2498
  PIT vetUn                      6188
  PIT yOv                        8086
  PIT ySh                        3503
  PIT yUn                        4583
```

**Internal consistency, checkable by eye:** 62,521 + 13,292 + 381 = **76,194**, the crisis total. 56,290 +
9,739 + 322 = **66,351**, the sheltered total. The **DV exclusion is 76,194 − 72,800 = 3,394 beds**.

**And the reading the app opens on.** Read 1 across California, 2025: **66,351 counted sheltered against
76,194 crisis beds** — 87.1% of the funded crisis inventory holding people that night — with **115,583
unsheltered beside it, never inside it**. Read 5: **68,949 counted chronically homeless against 23,833
permanent supportive housing beds dedicated to chronic homelessness** — a dedication gap of **45,116**.
Read 6 against read 7 is the split that matters: **8,686 counted veterans against 2,553 dedicated crisis
beds** (short), and **29,786 dedicated permanent veteran beds** holding people who are no longer counted
(§2.3).

### Probe 15 — six Continuums, the way the table will show them

```bash
python -c "
import openpyxl
from pyxlsb import open_workbook
wb=openpyxl.load_workbook('2007-2025-HIC-Counts-by-CoC.xlsx',read_only=True,data_only=True)
rows=[list(r) for r in wb['2025'].iter_rows(values_only=True)]
hdr=rows[0]; hic={r[0]:r for r in rows[1:] if r[0] and r[0]!='Total'}
idx=lambda n,o=0:[i for i,h in enumerate(hdr) if h==n][o]
CR=idx('Total Year-Round Beds (ES, TH, SH)'); CH=idx('Dedicated Chronically Homeless Beds (PSH)')
pb=open_workbook('2007-2025-PIT-Counts-by-CoC.xlsb'); pit={}
with pb.get_sheet('2025') as ws:
    for row in ws.rows():
        v=[c.v for c in row]; k=v[0]
        if isinstance(k,str) and len(k)<=8: pit[k.rstrip('a') if k.endswith('a') else k]=v
print('CoC      sheltered  crisisBeds  util%   unsheltered  countType                        chronPIT  chBeds  dedGap')
for k in ['CA-500','CA-501','CA-600','CA-602','CA-519','CA-530','CA-511']:
    p,h=pit[k],hic[k]; sh,un,ct,ch=p[132],p[164],p[3],p[553]
    print(f'{k:8s} {int(sh):9d} {h[CR]:11d} {100*sh/h[CR]:6.1f}% {int(un):12d}  {str(ct):32s} {int(ch):8d} {h[CH]:7d} {int(ch)-h[CH]:7d}')
"
```

```
CoC      sheltered  crisisBeds  util%   unsheltered  countType                        chronPIT  chBeds  dedGap
CA-500        3239        3468   93.4%         7472  Sheltered and Unsheltered Count      4650    2579    2071
CA-501        4317        4837   89.2%         4354  Sheltered-Only Count                 3214    2582     632
CA-600       23362       25585   91.3%        44415  Sheltered and Unsheltered Count     27561    4030   23531
CA-602        3537        4025   87.9%         4173  Sheltered-Only Count                 3227     787    2440
CA-519         786         934   84.2%          606  Sheltered and Unsheltered Count       550      27     523
CA-530          26          28   92.9%           98  Sheltered and Unsheltered Count        18       0      18
CA-511        1291        1702   75.9%         3469  Sheltered-Only Count                 1134     278     856

```

This is the product in seven rows, and every honesty state is exercised by it. **`CA-600`** — Los Angeles
City & County — runs its crisis inventory at 91.3%, which looks like a system near capacity, while
**44,415 people were outside it that night**; and it holds 4,030 chronic-dedicated permanent supportive
housing beds against 27,561 counted chronically homeless people. **`CA-501`** and **`CA-602`** are
`Sheltered-Only Count` rows carrying a non-zero unsheltered figure — §2.4's `carried forward` state
(`T8`). **`CA-530`** publishes a legitimate **zero** dedicated chronic bed against 18 counted people: a
real zero, not an absence, and the app must be able to tell them apart, which is why the two render
differently.

### Probe 16 — CORS posture, which decides the delivery route

```bash
curl -sI -H "Origin: http://localhost:8041" "$G?f=json" | grep -i "HTTP/\|access-control"
curl -sI -X OPTIONS -H "Origin: http://localhost:8041" -H "Access-Control-Request-Method: GET" "$G/query" | grep -i "HTTP/\|access-control"
curl -sI -H "Origin: http://localhost:8041" "https://services.arcgis.com/VTyQ9soqVukalItT/arcgis/rest/services/Continuum_of_Care_Grantee_Areas/FeatureServer/0?f=json" | grep -i "HTTP/\|access-control-allow-origin"
```

```
HTTP/1.1 200 OK
Access-Control-Expose-Headers: Request-Context
Access-Control-Allow-Origin: *
Access-Control-Allow-Headers: Content-Type, Authorization, X-Esri-Authorization
Access-Control-Allow-Credentials: true
HTTP/1.1 200 OK
Access-Control-Allow-Origin: *
Access-Control-Allow-Headers: Content-Type, Authorization, X-Esri-Authorization
Access-Control-Allow-Credentials: true
HTTP/1.1 200 OK
Access-Control-Allow-Origin: *
```

| Host | `GET` ACAO | Preflight | Delivery |
|---|---|---|---|
| `services.arcgis.com` (HUD) | `*` | 200 | **browser-direct**, any headers |
| `www.huduser.gov` | **absent** | — | **build-time only** (`T15`), fetched server-side with a browser UA (`T14`) |
| `www.hudexchange.info` | not applicable — documentation only | — | reference, never fetched by the app |

**Sovereignty.** Every runtime host is a public U.S. federal endpoint on `https`, reachable from inside a
health organisation's network, with no API key anywhere and no credential of any kind. The two build-time
workbooks are fetched once, converted, and committed with the app, so the deployed application makes
**exactly two kinds of outbound call**: HUD's ArcGIS host for the boundaries and the keyless basemap host
(VersaTiles, `tiles.versatiles.org` — style, vector tiles, glyphs and sprite — for the default pair).

### Probe 17 — the theme measurement

```bash
cat > contrast.py <<'PY'
def lin(c):
    c = c/255
    return c/12.92 if c <= 0.04045 else ((c+0.055)/1.055)**2.4
def L(h):
    h = h.lstrip('#'); r,g,b = (int(h[i:i+2],16) for i in (0,2,4))
    return 0.2126*lin(r) + 0.7152*lin(g) + 0.0722*lin(b)
def cr(a,b):
    la, lb = L(a), L(b); hi, lo = max(la,lb), min(la,lb)
    return (hi+0.05)/(lo+0.05)
light = {'app':'#F4F6F8','panel':'#FFFFFF','fg':'#16202B','muted':'#4E6072','border':'#7C90A0',
         'primary':'#0E6C78','success':'#1B6B41','warning':'#7A5200','danger':'#A22C2C','info':'#1B5A8E'}
dark  = {'app':'#0F1720','panel':'#18222C','fg':'#E9EFF5','muted':'#A5B6C4','border':'#5A7189',
         'primary':'#54C7D2','success':'#5FD293','warning':'#E4AC3E','danger':'#F27C74','info':'#74B9F2'}
for name, t in (('LIGHT', light), ('DARK', dark)):
    print('==', name)
    for role in ('fg','muted','primary','success','warning','danger','info','border'):
        print(f"  {role:8s} on panel {cr(t[role],t['panel']):5.2f}:1   on app {cr(t[role],t['app']):5.2f}:1")
ramp = ['#DCEFF3','#A2D5DE','#63B3C2','#2A7C8D','#0E5064']
print('== SHARED 5-CLASS RAMP — identical in both themes')
for i,c in enumerate(ramp,1):
    print(f"  c{i} {c}  white label {cr(c,'#FFFFFF'):5.2f}:1   dark label {cr(c,'#0F1720'):5.2f}:1")
print('  adjacent-step luminance separation:')
for a,b in zip(ramp, ramp[1:]): print(f'    {a} -> {b}  {cr(a,b):4.2f}:1')
print('== DIVERGENCE DIRECTION — two tokens per direction')
for c in ('#B2432F','#2F6FB2','#4E6072'): print(f"  light {c} on #FFFFFF {cr(c,'#FFFFFF'):5.2f}:1")
for c in ('#F0907A','#7FB8EE','#A5B6C4'): print(f"  dark  {c} on #18222C {cr(c,'#18222C'):5.2f}:1")
PY
python contrast.py
```

```
== LIGHT
  fg       on panel 16.46:1   on app 15.20:1
  muted    on panel  6.48:1   on app  5.98:1
  primary  on panel  6.11:1   on app  5.64:1
  success  on panel  6.51:1   on app  6.01:1
  warning  on panel  6.92:1   on app  6.39:1
  danger   on panel  7.16:1   on app  6.61:1
  info     on panel  7.24:1   on app  6.69:1
  border   on panel  3.31:1   on app  3.05:1
== DARK
  fg       on panel 13.90:1   on app 15.58:1
  muted    on panel  7.74:1   on app  8.67:1
  primary  on panel  8.03:1   on app  9.00:1
  success  on panel  8.53:1   on app  9.56:1
  warning  on panel  7.88:1   on app  8.82:1
  danger   on panel  6.07:1   on app  6.80:1
  info     on panel  7.64:1   on app  8.56:1
  border   on panel  3.19:1   on app  3.57:1
== SHARED 5-CLASS RAMP — identical in both themes
  c1 #DCEFF3  white label  1.19:1   dark label 15.20:1
  c2 #A2D5DE  white label  1.60:1   dark label 11.26:1
  c3 #63B3C2  white label  2.40:1   dark label  7.53:1
  c4 #2A7C8D  white label  4.81:1   dark label  3.75:1
  c5 #0E5064  white label  8.94:1   dark label  2.02:1
  adjacent-step luminance separation:
    #DCEFF3 -> #A2D5DE  1.35:1
    #A2D5DE -> #63B3C2  1.50:1
    #63B3C2 -> #2A7C8D  2.01:1
    #2A7C8D -> #0E5064  1.86:1
== DIVERGENCE DIRECTION — two tokens per direction
  light #B2432F on #FFFFFF  5.62:1
  light #2F6FB2 on #FFFFFF  5.20:1
  light #4E6072 on #FFFFFF  6.48:1
  dark  #F0907A on #18222C  6.88:1
  dark  #7FB8EE on #18222C  7.66:1
  dark  #A5B6C4 on #18222C  7.74:1
```

Every informational state clears **4.5:1 in both modes**; the border clears **3:1** in both. Measured, not
eyeballed, and the script is here so the next reader can rerun it rather than trust it.

### 4.1 The traps, collected

| # | Trap | Where it bites |
|---|---|---|
| `T1` | `objectIdFieldName` is `null`; the real OID is `OBJECTID_1`; a **decoy `esriFieldTypeInteger` column literally named `ObjectID`** carries unrelated values | selection, highlight, popup, join |
| `T2` | geometry served **wkid 4269 (NAD83)** | every query needs `outSR=4326`; `Shape__*` never measured |
| `T3` | full-resolution California is **14,088,190 bytes**; `maxAllowableOffset=0.001` is **371,586** | first paint, and two panes double it |
| `T4` | the served Grantee layer publishes the **whole HIC/PIT schema and none of the data**; only `PSH_U_*` (under development) is populated; `YEAR` blank on all 387 | disqualifies the obvious lane |
| `T4a` | in the same layer, `SH_PERS_HWOA`, `SH_UY` and `UNSH_UY` are blank on all 387 — **the youth subpopulation does not exist in HUD's served copy** | one of the three rule-mandated dedications |
| `T5` | `SH_CN_*` = **Safe Haven** beds; `SH_PERS_*` = **Sheltered** persons — same prefix, different universes | inverts the answer if read as one family |
| `T6` | served PIT field names truncated to 31 chars and de-duplicated; only the **alias** disambiguates `Under 18` from `Age 18 to 24` | binds the wrong age band |
| `T7` | served 2021 PIT: **`Unsheltered = 0` for 36 of California's 44**, `Type_of_Count = 'Sheltered-Only Count'` for exactly those 36; 167 nationally | a published zero that means *not counted* |
| `T8` | 2025 workbook: `Sheltered-Only Count` still carries a **carried-forward** unsheltered figure — 14 of 44 in California | two halves of one row, two different Januaries |
| `T9` | the HIC 2025 sheet's **last row is `Total`**, the national inventory | a 388th "Continuum" at the top of every class break |
| `T10` | the PIT 2025 sheet's last row is a **footnote paragraph in the key column**; Kansas City is keyed **`MO-604a`** | silently drops a Continuum from the join |
| `T11` | **duplicate column headers** in the HIC sheet — `(ES)` at 5 and 14, `(TH)` at 6 and 26, `(SH)` at 7 and 36 | a header-keyed read collapses them |
| `T12` | `'.'` is a **string in a numeric column** — 447 cells, all undefined rates | parsed as `0`, which is a different claim |
| `T13` | 387 boundaries · 386 HIC · 386 PIT; `TX-625` has counts and no boundary; `AS-500`, `MP-500` have boundaries and no counts | silent loss in one direction, a painted zero in the other |
| `T14` | `huduser.gov` answers default `curl` with **202 and an empty body**; `hudexchange.info` with **404 at every path** | a refusal that reads as a success |
| `T15` | `huduser.gov` sends **no `Access-Control-Allow-Origin`** | the workbooks can never be a runtime lane |
| `T16` | two vocabularies for the Continuum category — `Major Cities` vs `Major City CoC`, etc. | never cross-filter the two |
| `T17` | Continuum **names drift between sources on the same key** (`CA-505`) | join on `COCNUM`, print the name from one nominated source |
| `T18` | the boundary layer's item description **claims** HIC and PIT variables; the layer has ten fields and no count | the catalogue's claim is not a field |
| `T19` | `Geo_Type` is `null` on 4 of 387 rows | a category filter without a null option drops them |
| `T20` | `returnDistinctValues=true` intermittently returns a **zero-byte body**, and `json.load` fails at character 0 | the failure gets debugged as a parser bug |

---

## 5. Build steps

**Path: the house vanilla pattern.** MapLibre from a CDN, no bundler, no dependencies, no API keys; runs
from a folder with `node server.mjs`. The reason is §2.8 and it is not a preference: `<StrataApp>` holds a
single map-spec store, and this silhouette needs two panes with independent layer sets and a stepper that
re-symbolises each of them. The vanilla path owns both MapLibre instances directly. **§2.6's `AppLayout`
is the specification the React path must reach**, and §7 records the one primitive that is missing.

Everything is built beside this recipe:

```
app/
  index.html                     the shipped app — theme tokens, the two-pane shell, one inline module
  gaps.mjs                       the domain. DOM-free. Every network call through an injectable net.fetch
  layers.mjs                     presentation — two map specs as genuine ESRI Web Map JSON, the shared
                                 class-break ramp, Esri -> GeoJSON
  data/hic-pit-2025.json         the converted counts, one record per Continuum — build output, committed
  data/coc-2024-generalised.json the drawing geometry at maxAllowableOffset=0.001 — build output, committed
  build/fetch-hud.mjs            the build-time fetch + convert (§5.2). Not shipped to the browser
  server.mjs                     zero-dependency static server, steps to the next free port
  test-gaps.mjs                  LIVE suite     — arithmetic, service contracts, the twenty traps
  test-render.mjs                OFFLINE suite  — boots the shipped module against a DOM + MapLibre stub
  drive.mjs                      BROWSER suite  — real headless Chrome over CDP, no dependencies
  README.md                      the record
  gaps-catalog-ca.json           generated, never hand-edited
```

### 5.1 Prerequisites, named rather than discovered

- **Node ≥ 20** (the suites and the server use only `fs` / `http` / `path` / `url`).
- **Python 3.12 with `openpyxl` and `pyxlsb`** for the one-off conversion. `pyxlsb` is required because the
  counted-need file is **`.xlsb`**, which `openpyxl` cannot open (§4 probe 9).
- **No API key of any kind**, at build time or at runtime. If a step asks for one, the step is wrong.

### 5.2 Build the two data files — the only step that touches `huduser.gov`

Run once, and again when HUD republishes. `build/fetch-hud.mjs` (or the equivalent Python) must:

1. **Fetch with a browser `User-Agent`.** A default agent gets `HTTP 202` and a zero-byte body (`T14`).
   Assert `Content-Length > 1_000_000` on each workbook — a 202 with an empty body otherwise reads as a
   success.
2. **Record `Last-Modified` from the response** into `gaps-catalog-ca.json` as the file vintage
   (`Fri, 29 May 2026 18:22:57 GMT` at the time of writing) alongside the count year, `2025`.
3. **Read the Housing Inventory Count sheet `2025` by column index, never by header** (`T11`), using the
   eighteen indices in §4 probe 10, and **assert the header text at each index** so a re-ordered
   republication goes red rather than silently wrong.
4. **Drop the `Total` row** (`T9`) and assert the remaining count is **386**.
5. **Read the Point-in-Time sheet `2025`** with `pyxlsb`, by the nineteen indices in §4 probe 11, accepting
   only keys matching `^[A-Z]{2}-\d{3}[a-z]?$` — which rejects both the footnote paragraph and the blank
   row — and **normalise the trailing footnote marker** so `MO-604a` becomes `MO-604` (`T10`, `T13`).
   Assert **386** rows.
6. **Map `'.'` to the sentinel `"n/a"`, never to `0`** (`T12`). Map a missing unsheltered figure to
   `"not counted"`, and a present one on a `Sheltered-Only Count` row to `"carried forward"` (`T7`, `T8`).
7. **Join on `COCNUM`** — never on a name (`T17`) — and **write the reconciliation into the file**:
   `{polygons: 387, hic: 386, pit: 386, counts_without_boundary: ["TX-625"], boundaries_without_counts:
   ["AS-500","MP-500"]}` (`T13`). The app prints these, it does not hide them.
8. **Emit `data/hic-pit-2025.json`** as one record per Continuum carrying: `COCNUM`, `COCNAME`, `ST`,
   `Geo_Type`, the nine `counted` values, the nine `funded` values, the three residuals, `count_type`, and
   the per-cell flags. Roughly 386 records; assert the California subset is **44**.

Then the geometry, in the same script:

9. **Fetch the drawing geometry generalised** — `maxAllowableOffset=0.001`, `outSR=4326`, and
   `outFields=COCNUM,COCNAME,ST_1,Geo_Type` — and write `data/coc-2024-generalised.json`. Assert the file
   is **under 500 KB** for California; full resolution is 14 MB per pane (`T3`).
10. **Derive the object id from `esriFieldTypeOID`**, which is `OBJECTID_1`, and **never read the
    `ObjectID` column** — it is a decoy carrying unrelated integers (`T1`). The build script should not
    even request it.

### 5.3 `layers.mjs` — two map specs and one class-break set

- **Two ESRI Web Map JSON specs**, `layers.need.json` and `layers.inventory.json`, each with a single
  operational layer of `layerType: "GeoJSON"` over `data/coc-2024-generalised.json`, joined in memory to
  the counts.
- **One `classBreaks` renderer, computed once** from the **pooled** values of both measures for the
  current read across the Continuums in scope, and written identically into both specs. The five class
  colours are §2.5's ramp; fills at alpha **170** with a `#FFFFFF` casing and a `#16202B` outline, and the
  deviation from the ~40/255 house default is stated in §2.5.
- **`esriSMSCircle` never appears** — this app draws polygons only. There is no marker in it.
- **A sixth, non-class symbol** for `no published count for this Continuum`: a hatched grey with no class
  value, sitting outside the ramp in the legend so it can never read as "lowest" (`T13`).
- **Basemaps**: OSM Gray (`vt-gray`) paired with OSM Gray Dark (`vt-gray-dark`), pinned on `theme.basemap`,
  keyless; authored as a genuine ESRI `VectorTileLayer` with the catalog's `styleUrl`.
- **`popupInfo` per pane**, carrying the Continuum's number and name, the read's value, the divergence with
  its sign and word, the count-type flag and both vintages.

### 5.4 `gaps.mjs` — the domain, and the arithmetic it will not do

DOM-free; `net.fetch` is a parameter, which is what lets the offline suite run a synthetic dataset through
the real logic in a second.

- `READS` — the nine pairs from §2.3, as data, each carrying `{id, label, kind, needField, fundedFields,
  residualField}`. **The stepper walks this array and nothing else.**
- `divergence(read, record)` → `{value, direction: 'short'|'long', kind}`. It **throws** if asked to pair a
  crisis need with a permanent inventory, or to sum inventory across the crisis/permanent boundary. The
  forbidden subtraction is not merely absent from the UI; **it is not expressible in the domain module**,
  and `test-gaps.mjs` asserts the throw.
- `classBreaks(records, read)` → the five pooled breaks, returned with their bounds so the legend can print
  them.
- `flagsFor(record, read)` → the §2.4 state, one of `ok | not counted | carried forward | n/a — no beds of
  this type | suppressed | no published count | no boundary published`. **Every render path goes through
  this function**, so a new surface cannot forget a state.
- `toCsv(records, read, scope)` → the §2.10 export, header block first, literal words in every flagged
  cell.
- **Derive every count from state.** No hardcoded 44, no hardcoded 386. A hardcoded total means adding a
  Continuum silently moves a number, and a test asserting the constant is itself wrong.

### 5.5 `index.html` — the shell

- The house shell: `header` · persistent `#notice` · the two panes · the slim strip · the detail panel ·
  transient `#status`. The notice bar carries the vintages and the scope refusals for as long as data is on
  screen; **nothing lasting ever goes in the status line**, because load progress overwrites it.
- **Two MapLibre instances**, extents synced both ways. Guard the sync with a re-entrancy flag: A moves B,
  B's `moveend` must not move A back, or the two panes oscillate.
- **The standard map controls** (`@strata/map-controls`, vendored): **one** cluster for the comparison,
  top-right of the two panes — zoom in · zoom out · home | layers · basemap · legend · full screen —
  MapLibre's own zoom suppressed, one drawer at a time opening *beside* the cluster, **resizable** by its
  edge grip (drag or arrow keys, 260–520 px). The inventory pane is the controls' secondary map
  (`maps: [inventory]`), so a basemap change and the layer list reach both panes. The basemap drawer is
  the catalog gallery (Recommended, More, *Follow the theme*); the layer list is the Map Viewer-style list.
- **One shared legend** in the strip, driving both panes: click a class to hide it, shift-click to isolate,
  `Esc` clears — a real filter on both panes, never a fade.
- **Keyboard**: `←`/`→` step the read · `L` layers · `B` basemap · `G` legend · `F` fit both panes ·
  `Esc` unwinds **one** thing per press, in the standard order: an open **popup** first (both panes' popups), then
  an open **panel / drawer**, then the app's own steps (a menu, the legend filter, then the selection, then
  back to read 1). A focused resize grip takes arrow keys, `Shift` for a bigger step.
- **Every panel edge is a grip** — the divider between the panes, the detail panel's top edge, every
  drawer — draggable and arrow-key operable, with a floor at which the panel is still readable, and
  `map.resize()` on both maps after any box changes.
- **`server.mjs` steps to the next free port**, bounded, and says so. Path-traversal guard tested against
  encoded payloads. A global error handler, so a boot failure is not a confident dash. A real favicon.
- **Report your own state**: the status readout distinguishes `44 of 44 Continuums drawn` from
  `44 drawn · 1 has counts and no boundary` from `source unavailable — retrying` (`T20`).

### 5.6 The three suites

- **`test-gaps.mjs` (live)** — asserts against the real services and the committed conversion, on purpose,
  so a republication goes red rather than quietly stale. It must cover: the OID is `OBJECTID_1` and the
  `ObjectID` column is never read (`T1`); `outSR=4326` on every query (`T2`); the generalised file is under
  500 KB and has 44 features (`T3`); the header text at each of the eighteen HIC indices (`T11`); 386 rows
  after the `Total` drop (`T9`); the key regex and the `MO-604a` normalisation (`T10`); `'.'` becomes
  `"n/a"` and never `0` (`T12`); the full four-way reconciliation (`T13`); the fourteen California
  `carried forward` rows (`T8`); the CORS posture (`T16` in probe 16); and **the divergence function
  throwing on a crisis/permanent pairing**.
- **`test-render.mjs` (offline)** — boots the shipped module against a DOM stub and a faithful MapLibre
  stub, with a synthetic dataset through the real logic. Asserts: the nine reads render in order; the
  shared class breaks are byte-identical between the two specs; every §2.4 state renders its literal
  words; the legend keeps `n of N`; the export carries the header block and the literal flag words; **and
  the join is asserted, not assumed** — a join that silently returns nothing looks exactly like a data gap,
  so a fixture with a deliberately mismatched key must fail the suite.
- **`drive.mjs` (browser)** — real headless Chrome over CDP, no dependencies. Drives the signature loop:
  step the read and confirm both panes repaint; pan pane A and confirm pane B's centre follows and does not
  oscillate; click a Continuum in pane B and confirm the table row highlights; click the row again and
  confirm the release clears both popups; drag the divider and confirm both maps resize; arrow-key the
  divider; `Esc` unwinds one level at a time; and **screenshot the opening view** to confirm the app opens
  where its own argument is visible.

### 5.7 The opening view — decided here, not left to chance

The app opens on **California, read 1**, fitted to the California extent from §4 probe 6
(`-124.415, 32.534 → -114.131, 42.010`). That view shows 44 Continuums in two panes with a visible
divergence and a visible residual — the argument, on first paint, without a click. An app has shipped
before that opened on the one view where its argument was invisible with every non-visual test green;
`drive.mjs` confirms this one by screenshot.

---

## 6. Verify the app

Run every line. None is a judgement call. **Never report a partial pass as a pass.**

### 6.1 Data honesty — the questions this app exists to answer correctly

- [ ] **No screen anywhere computes total beds minus total counted people.** Confirmed by the domain
      function throwing, not by inspection.
- [ ] Read 1 across California reads **66,351 counted against 76,194 crisis beds**, with **115,583
      unsheltered shown separately** and never folded into the utilisation figure.
- [ ] Read 5 reads **68,949 counted chronically homeless against 23,833 dedicated PSH beds**.
- [ ] Reads 6 and 7 are separate, and the app never adds 2,553 crisis to 29,786 permanent veteran beds into
      one denominator.
- [ ] **Both vintages are on screen** — PIT 2025, HIC 2025, boundaries FY2024 — in the notice bar, in every
      popup, in the strip and in both exports.
- [ ] `CA-501` and `CA-602` render **`carried forward`**, not a same-night number (`T8`).
- [ ] `CA-530` renders a real **`0`** dedicated chronic bed against 18 counted people, and it is visually
      distinguishable from **`not counted`** and from **`no published count`**.
- [ ] A suppressed cell renders the literal word `suppressed` on screen **and** in the CSV.
- [ ] In national scope, `AS-500` and `MP-500` render **`no published count`** — hatched, outside the ramp
      — and `TX-625` produces the on-screen line `1 Continuum has counts and no boundary` (`T13`).
- [ ] An HMIS participation rate of `.` renders **`n/a — no beds of this type`**, never `0%` (`T12`).
- [ ] The DV line is on every crisis-inventory number, and the statewide figure **3,394** is reproducible.
- [ ] **Nothing is synthesized.** Grep the build output for any generated row: there should be none, and
      the README says so.
- [ ] Every cap says so on screen with its denominator (`44 of 44`, `+N more`, `capped, not complete`).

### 6.2 The silhouette and the loop

- [ ] The one-sentence purpose is answerable on the first screen, with no click.
- [ ] Two panes, one legend, one class-break set — and the breaks are **byte-identical** between the specs.
- [ ] `←`/`→` steps all nine reads; both panes advance together; the strip renames itself and names the
      **kind** of read.
- [ ] Extents sync **both ways**, and do not oscillate.
- [ ] Click a Continuum in either pane → both panes flash it and the table adopts the row. Click the row
      again → released everywhere.
- [ ] The divider drags and arrow-keys; both maps `resize()` after it moves.
- [ ] `Esc` unwinds one thing at a time: popup → drawer → legend filter → selection → back to read 1.
- [ ] The app **opens on a view where its signature is visible** — confirmed by screenshot, not reasoning.
- [ ] At phone width the splitter collapses to a column, both panes stay live and synced, and the strip
      stays pinned.
- [ ] No queue, no status column, no rank numeral, no scenario control, no draggable threshold, no
      brushable residual, no accumulating tray, no travel measure, no per-site record page. Read §2.12 and
      confirm each line against the running app.

### 6.3 The shell, the theme and the chrome

- [ ] One standard control cluster for the comparison (`@strata/map-controls`, the inventory pane as its
      secondary map); MapLibre's own zoom suppressed; one drawer at a time, opening beside the cluster and
      resizable by its grip; the basemap drawer ticks the basemap **actually in force**.
- [ ] The legend filters rather than fades, isolates on shift-click, clears on `Esc`, keeps its
      denominators, and drives **both** panes.
- [ ] Every panel resizes by pointer **and** by keyboard, within a floor that keeps it readable. There is
      no `resizable:false` anywhere.
- [ ] Theme: one accent, light by default, `theme-switch` `initial` matching `theme.mode`; the basemap
      swaps with the theme and the authored basemap survives first paint.
- [ ] Contrast **re-measured** with the §4 probe 17 script after any colour change: every informational
      state ≥ 4.5:1 in both modes, border ≥ 3:1.
- [ ] The class ramp is identical in both themes, and divergence direction prints its sign and its word so
      colour is never the only carrier.
- [ ] Basemaps keyless; nothing blocks first paint on a slow tile.
- [ ] **English only** — grep the built app for any second locale, RTL rule or bilingual alias; there
      should be none.

### 6.4 The build gate

- [ ] `node server.mjs` starts, steps past a busy port, and says which one it took.
- [ ] Path traversal is refused, including encoded payloads.
- [ ] The console is clean — no favicon 404, no uncaught error.
- [ ] All three suites green. Report the counts: **N assertions green (a live + b offline + c browser)**,
      with the date.
- [ ] `README.md` §4 enumerates every wired behaviour, **numbered**. The floor is 3; §2.7 already ships 15
      before the shell's own behaviours are counted, and the shipped bar is ~40. Before calling it done,
      read your own numbered list and ask what a reader would reach for next that is not on it.
- [ ] `gaps-catalog-ca.json` is generated, carries the `Last-Modified` vintage of both workbooks, and has
      not been hand-edited.

### 6.5 The handback

> **N assertions green** (a live + b offline + c browser), verified `<date>`. Runs at `node server.mjs` →
> `http://localhost:<port>/`.
> **Honest limits:** the counts are one night in January 2025 and are never current state; 14 of
> California's 44 Continuums carry a carried-forward unsheltered figure from a previous January; the
> unsheltered count is required only biennially while the sheltered count is annual; federal data-standard
> changes make some year-over-year subpopulation comparisons invalid, which is why the app is
> single-vintage; the geography is the Continuum polygon and nothing finer; domestic-violence beds are
> inside the inventory while the people in them are outside HMIS by rule; and the two workbooks are a
> build-time snapshot, because the publisher sends no CORS header.
> **Unverified:** …

---

## 7. Harvest gaps into `strata/docs/troubleshooting.md`

Each entry is **symptom → cause → guard**, with its marker, in the named section.

| # | Section | Marker | Entry |
|---|---|---|---|
| 1 | §1 Identity | `[data]` | **A decoy column literally named `ObjectID`.** *Symptom:* selecting a feature highlights a different one; a join produces plausible but wrong rows. *Cause:* `objectIdFieldName` is `null`, the real OID is `OBJECTID_1` (`esriFieldTypeOID`), and a second `esriFieldTypeInteger` column **literally named `ObjectID`** carries unrelated values — real OID `20` beside decoy `198`. *Guard:* derive the OID from `esriFieldTypeOID`, per layer, always; never request a column named `ObjectID` unless it *is* the OID field |
| 2 | §3 Field semantics | `[data]` | **The whole schema, none of the data.** *Symptom:* a layer advertises exactly the fields your app needs and every chart renders empty. *Cause:* HUD's CoC Grantee Areas publishes 33 inventory and count fields **blank on all 387 rows**, plus a blank `YEAR`; the only populated bed columns are `PSH_U_*`, beds *under development*. *Guard:* the field-reality step is not optional. Census every field the design depends on against the row count before designing, and treat a blank `YEAR` on a vintage-bearing dataset as disqualifying on its own |
| 3 | §3 Field semantics | `[data]` | **A published zero that means "not counted".** *Symptom:* a choropleth reports that thirty-six regions have none of the thing being measured. *Cause:* HUD's served 2021 PIT table carries `Unsheltered = 0` for 36 of California's 44 Continuums, with a sibling column `Type_of_Count = 'Sheltered-Only Count'` saying the count was never taken. *Guard:* wherever a dataset carries a *method* column beside a *value* column, read the method first and render the value as `not counted`. Absence is not a measurement |
| 4 | §3 Field semantics | `[data]` | **A flag that means the number is from a different night.** *Symptom:* two halves of one row are compared as if simultaneous. *Cause:* in the 2025 PIT workbook a `Sheltered-Only Count` row still carries a non-zero unsheltered figure — the publisher carries the previous count forward because that half is collected biennially. 14 of California's 44. *Guard:* a `carried forward` state distinct from both a value and an absence, and both vintages on screen |
| 5 | §3 Field semantics | `[data]` | **The same prefix meaning two different things in one table.** *Symptom:* an inventory figure is compared with a whole-system count and the answer inverts. *Cause:* `SH_CN_*` is *Safe Haven* beds; `SH_PERS_*` is *Sheltered* persons — one table, one prefix, two universes. *Guard:* expand every abbreviated prefix against the publisher's dictionary before grouping fields by name |
| 6 | §3 Field semantics | `[data]` | **Truncated field names disambiguated only by the alias.** *Symptom:* an age band binds to the wrong column. *Cause:* names cut to 31 characters and de-duplicated with numeric suffixes — `..._Under_1` is *"Under 18"* and `..._Age_18_` is *"Age 18 to 24"*. *Guard:* bind by alias on any layer whose names are 31 characters long; assert the alias in the suite |
| 7 | §3 Field semantics | `[data]` | **A string in a numeric column that means "undefined", not "zero".** *Symptom:* a coverage rate reads 0%, which is a data-quality alarm, when the truth is "no beds of this type exist". *Cause:* 447 cells in one published sheet hold the literal string `'.'` — a rate over a zero denominator. *Guard:* census non-numeric values in every numeric column; map the sentinel to a named state, never through `Number()` |
| 8 | §2 Counting and paging | `[data]` | **A `Total` row inside the data.** *Symptom:* one "region" sits at the top of every class break and every statewide sum is doubled. *Cause:* the published sheet's last row is keyed `Total` and carries the national roll-up. *Guard:* validate the key against the identifier's own pattern and assert the row count you expect (386, not 387) |
| 9 | §2 Counting and paging | `[data]` | **A footnote paragraph in the key column, and a footnote marker on a key.** *Symptom:* one region silently vanishes from a join. *Cause:* the same sheet ends with prose in the key column, and keys one region `MO-604a` where every sibling source says `MO-604`. *Guard:* a key regex, plus normalisation of trailing footnote markers, plus a symmetric-difference report printed rather than logged |
| 10 | §3 Field semantics | `[data]` | **Duplicate column headers.** *Symptom:* a header-keyed read silently returns the wrong column. *Cause:* `Total Year-Round Beds (ES)` appears at index 5 **and** 14 in one sheet; `pandas` renames the second, a hand-written dict keeps the last. *Guard:* read by index and assert the header text at that index |
| 11 | §1 Identity | `[data]` | **Names drift between sources on the same key.** *Symptom:* a table's labels change wording when one lane is refreshed. *Cause:* `CA-505` is *Contra Costa County CoC* in one publisher layer and *Richmond/Contra Costa County CoC* in two others. *Guard:* join on the code, print the label from one nominated source, and never key on a name |
| 12 | §5 Services and hosts | `[data]` | **HTTP 202 with a zero-byte body as a bot challenge.** *Symptom:* "downloaded 0 bytes, HTTP 202" and the failure gets debugged as a parsing problem. *Cause:* `huduser.gov` refuses a default `curl` User-Agent with `202 Accepted` and an empty body; `hudexchange.info` refuses with `404` at every path including the site root. *Guard:* send a browser User-Agent for federal document hosts, and assert `Content-Length` rather than trusting the status line |
| 13 | §5 Services and hosts | `[data]` | **The data file with no CORS header is not a lane, it is a build input.** *Symptom:* a design assumes it can fetch the publisher's spreadsheet in the browser. *Cause:* `huduser.gov` sends no `Access-Control-Allow-Origin` at all. *Guard:* probe CORS with an `Origin` header **before** the design depends on the source, and decide build-time versus runtime there, not later |
| 14 | §5 Services and hosts | `[data]` | **An empty body where JSON was promised.** *Symptom:* `json.load` raises at character 0 and the bug is chased in the parser. *Cause:* `returnDistinctValues=true` on this endpoint returned a zero-byte body on two of three attempts. *Guard:* sniff the first character for `{`/`[` before parsing, retry once with backoff, surface `source unavailable — retrying`; prefer `groupByFieldsForStatistics` for distinct values |
| 15 | §4 Geometry | `[data]` | **38× — administrative boundaries at full resolution.** *Symptom:* two map panes take 28 MB before a number is drawn. *Cause:* 44 coastline-following Continuum polygons are 14,088,190 bytes; at `maxAllowableOffset=0.001` they are 371,586. *Guard:* full resolution to measure, generalised to draw — and assert the generalised file's size in the suite so a regenerated file cannot quietly go back to full |
| 16 | §4 Geometry | `[data]` | **NAD83 on an ArcGIS Online feature service.** *Symptom:* a layer lands offset from every sibling. *Cause:* `extent.spatialReference.wkid` is `4269`, neither 4326 nor 3857. *Guard:* read the wkid rather than assuming one of the two usual values, and request `outSR=4326` unconditionally |
| 17 | §1 Identity | `[data]` | **The catalogue's claim about a field is not a field.** *Symptom:* a design is built around variables the item description promises. *Cause:* HUD's own description says the layer *"includes select Housing Inventory Count and Point-In-Time variables"*; the layer has ten fields and none of them is a count. *Guard:* the one rule — a field name may not enter a design until a response has shown it |
| 18 | §3 Field semantics | `[data]` | **A category field null on a handful of rows, and a second vocabulary for the same concept.** *Symptom:* a category filter silently drops four regions, and a cross-source filter matches nothing. *Cause:* `Geo_Type` is null on 4 of 387; and the same concept is spelled `Major Cities` in one source and `Major City CoC` in another. *Guard:* an explicit *not published* option in every category filter, and one nominated source per vocabulary |
| 19 | §7 Rendering | `[app]` | **Two synced panes oscillate.** *Symptom:* the maps drift apart after a drag, or judder. *Cause:* A's `moveend` moves B, B's `moveend` moves A. *Guard:* a re-entrancy flag around the programmatic move, released on the next frame; assert the centres converge in the browser suite |
| 20 | §9 Suites | `[app]` | **A join that silently returns nothing looks exactly like a data gap.** *Symptom:* an app that renders `no published count` honestly ships a binding bug dressed as candour. *Cause:* the honest empty state is indistinguishable from a broken key. *Guard:* assert the join positively — a fixture with a deliberately mismatched key must **fail** the suite, and the live suite must assert the exact reconciliation counts (387 / 386 / 386, one without boundary, two without counts) |

### 7.1 Two `[core: open]` gaps, for the interactivity surface

| Gap | What is missing | Why this app met it | Proposed shape |
|---|---|---|---|
| **Per-pane store scoping** | `<StrataApp>` holds a **single** map-spec store. Two `map` widgets can render different `config`s and sync through `MapRegistry`, but nothing that writes to the store — a `views` node's `mapState`, a `filter`'s `setDefinition`, a `legend`'s class filter — can address **one** pane's layer set rather than the app's | The `compare-swipe` silhouette needs a stepper that re-symbolises each pane independently. §2.6 stubs it with one labelled `placeholder`; §5 ships the app on the vanilla path instead | A `mapId` (or `scopeId`) on `mapState`, on the `filter` action's `options`, and on `store.setDefinition`, resolving through the existing `MapRegistry`. Everything else in §2.7 already works |
| **`buttonClick` / `viewChange` widget emitters** | The manifest records both triggers as shipped at the bus layer with the **widget emitters still pending** | The read stepper is the app's signature control. It could not be wired from a `button`, so §2.6 uses the `views` slides nav, and §2.9 records the refusal rather than wiring a control that never fires | Emit `buttonClick` from `button`/`menu` and `viewChange` from `views`, with the widget id as the trigger source |

Both are recorded as `[core: open]` in §11's companion listing, **not** as workarounds to be applied
forever, and neither is presented as a shipped capability anywhere in this recipe.

---

## 8. Sources

Every URL below was opened and read on **2026-08-24** unless another date is given. Where a page could not
be read, that is said.

### 8.1 The data this application binds

| Source | URL | Read |
|---|---|---|
| HUD, *CoC_Geo_Type* feature layer — the FY2024 Continuum of Care boundaries and category | `https://services.arcgis.com/VTyQ9soqVukalItT/arcgis/rest/services/CoC_Geo_Type/FeatureServer/0` | 2026-08-24, §4 probes 2–6, 13, 16 |
| HUD, item record for the same layer (vintage, licence, description) | `https://www.arcgis.com/sharing/rest/content/items/072906191ba24b64aea3daaaafa7c1ae` | 2026-08-24 |
| HUD Office of Policy Development and Research, *2007–2025 Point-in-Time Estimates by CoC* (`.xlsb`) | `https://www.huduser.gov/portal/sites/default/files/xls/2007-2025-PIT-Counts-by-CoC.xlsb` | 2026-08-24, §4 probes 9, 11, 14, 15 |
| HUD PD&R, *2007–2025 Housing Inventory Count by CoC* (`.xlsx`) | `https://www.huduser.gov/portal/sites/default/files/xls/2007-2025-HIC-Counts-by-CoC.xlsx` | 2026-08-24, §4 probes 9, 10, 12, 14, 15 |
| HUD PD&R, *2025 AHAR Part 1* — the page that publishes both files | `https://www.huduser.gov/portal/datasets/ahar/2025-ahar-part-1-pit-estimates-of-homelessness-in-the-us.html` | 2026-08-24 |

### 8.2 Sources probed and rejected — the rejections are part of the design

| Source | URL | Why it is not bound |
|---|---|---|
| HUD, *Continuum of Care (CoC) Grantee Areas* | `https://services.arcgis.com/VTyQ9soqVukalItT/arcgis/rest/services/Continuum_of_Care_Grantee_Areas/FeatureServer/0` | 33 inventory and count fields **blank on all 387 rows**; `YEAR` blank; only under-development beds populated (§4 probe 7, `T4`) |
| HUD, *CoCandPIT* / `PITCount` table | `https://services.arcgis.com/VTyQ9soqVukalItT/arcgis/rest/services/CoCandPIT/FeatureServer/25` | The **2021** count, four years stale, with `Unsheltered = 0` on 36 of California's 44 meaning *not counted* (§4 probe 8, `T7`) |
| The publisher's whole ArcGIS catalogue — 292 services | `https://services.arcgis.com/VTyQ9soqVukalItT/arcgis/rest/services?f=json` | Crawled in full; **contains no Housing Inventory Count layer**. The finding is what sends §3.1 to the workbooks (§4 probe 1) |

### 8.3 The rule this application serves

| Source | Reference | Read |
|---|---|---|
| **24 CFR 578.7(c)(3)** — *"Conducting an annual gaps analysis of the homeless needs and services available within the geographic area."* The obligation this application serves, verbatim | 24 CFR Part 578, Subpart B | §1.b |
| **24 CFR 578.7(c)(2)** — the point-in-time count, *"at least biennially"* — the reason a Continuum's counted need may be a year older than its inventory | as above | §1.b, `T8` |
| **24 CFR 578.57** — a victim services provider *"may use Continuum of Care funds to establish and operate a comparable database"* — why DV beds are inside the inventory while the people in them are outside HMIS | as above | §1.b, §2.4 |
| **HUD Notice CPD-23-11** — the HIC and PIT Count Data Collection Notice: one night in the last ten days of January; bed-level targeting collected for **veterans, youth and chronically homeless people** | `https://www.hud.gov/sites/dfiles/OCHCO/documents/2023-11cpdn.pdf` | **Not machine-readable here** — the host returns `HTTP 403 Forbidden` even with a browser User-Agent (checked 2026-08-24). The notice's content is sourced in §1.b from pages that could be read; the three dedication categories it defines are independently confirmed by the workbook columns in §4 probe 10 (`Dedicated Veteran Beds`, `Dedicated Youth Beds`, `Dedicated Chronically Homeless Beds (PSH)`) |
| **HUD Exchange, Point-in-Time Count and Housing Inventory Count** — the programme page describing HDX 2.0 submission | `https://www.hudexchange.info/programs/hdx/pit-hic/` | 2026-08-24. **Requires a browser User-Agent**; a default `curl` gets `404` at every path (`T14`) |
| **HUD Exchange, CoC Housing Inventory Count Reports** — the per-Continuum PDF this application replaces the reading of | `https://www.hudexchange.info/programs/coc/coc-housing-inventory-count-reports/` | 2026-08-24, same User-Agent condition |

### 8.4 The house rules this recipe is built against

| Source | What it settles here |
|---|---|
| `recipes/README.md`, *Recipe anatomy — the contract* | The required sections, the three states, and the rule that a recipe whose data is unverified may not be built |
| `recipes/COMPONENT-MANIFEST.md` | Every widget type, config key, layout node, trigger and action used in §2.6 and §2.7 — and §10, the freestyle charter, for the one `placeholder` |
| `strata/docs/guide/app-design.md` | The house defaults (§0), the silhouette families, the interaction floor, the theme rules and the ship checklist §6.2–§6.3 is written against |
| `strata/docs/guide/building-apps.md` | The vanilla deliverable shape, the three harnesses, the honesty rules and the build gate §6.4 is written against |
| `strata/docs/how-to/find-and-verify-data.md` | The seven-step probe §4 follows, and the rule that a field name may not enter a design until a response has shown it |
| `strata/docs/troubleshooting.md` | Where §7's twenty entries land |

### 8.5 Prior art, read for §1 and named so this application's difference is checkable

HUD's **HDX 2.0** submission platform (`hudhdx2.info`) · HUD's per-Continuum **CoC Dashboard**,
**Performance Profile**, **Housing Inventory Count** and **Homeless Populations and Subpopulations**
reports, published annually as PDFs · HUD's per-state **CoC GIS Toolkits**, documented for desktop GIS ·
**Esri**'s Homeless Point-in-Time Counts, Health Resource Inventory, Homeless Service Locator, Homeless
Risk Reduction and Emergency Shelter Management solutions · **Simtech Solutions**' Counting Us, PIT
Regional Command Center, HomelessData.com and Show The Way · the HMIS platforms (Clarity/Bitfocus,
WellSky, Eccovia) · **Built for Zero** (Community Solutions) and the by-name list · the National Alliance
to End Homelessness **State of Homelessness** dashboards · San Francisco's **PIT Count Dashboard** · the
Southern Nevada CoC **Gaps Analysis & Needs Assessment** editions. Each was read for §1; the finding
that none of them sets the two published counts against each other by project type and dedicated
subpopulation, over a geography, is the reason this application exists.

### 8.6 Reproducibility

Every figure quoted anywhere in this recipe is reproducible from §4. The two workbooks carried
`Last-Modified: Fri, 29 May 2026 18:22:57 GMT` when probed; if a rerun of §4 probe 14 does not return
`PIT overall 181934` and `HIC crisis (ES,TH,SH) 76194` for California, HUD has republished and **the app's
numbers, this recipe's numbers and the live suite must all move together**. That is the point of asserting
against live sources rather than fixtures.

---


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
>
> **Basemap set — superseded again 2026-10-13.** OpenFreeMap is gone from the catalog (deny-listed);
> retired `ofm-*` ids still resolve through the catalog's aliases. The pair is now the catalog's
> faint-shading pair, OSM Gray (`vt-gray`) ↔ OSM Gray Dark (`vt-gray-dark`), on `tiles.versatiles.org`.
