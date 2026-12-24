# Recipe — Facility Capacity & Catchment (Health & Community)

**Template:** **`open-design` ("catchment-ledger").** Allocated and **binding**. Justified on the standard
terms — **no library shape carries a facility record whose catchment is derived from an observed origin
distribution and paired with an outbound share.** A **reading-pane + map** grid: pick a facility, and its
record fills a two-sided ledger. The freestyle charter applies (`recipes/COMPONENT-MANIFEST.md` §10 —
registry widgets and manifest config keys only, the §10.2 escape hatch with a named fallback, and at least
three live connections on first render). §2 writes the silhouette out in full, so a builder never has to
look an identifier up.

**Published brief** — verbatim from the solution catalogue, read 2026-08-23:

> **Facility Capacity & Catchment** · سعة المنشأة ونطاق خدمتها · Status: **Soon**
> EN: "Capacity, utilisation and realistic catchment per facility"
> AR: "السعة ومعدّل الاستخدام والنطاق الواقعي لكل منشأة."
> Standard: **WHO SARA / healthsites schema**

*The brief is quoted as published, in both languages. **The application itself ships English only** — one
language, LTR throughout, no language switcher and no bilingual labels.*

---

## 0. Purpose — ruled 2026-08-23

> **For this facility: what is it licensed to do, how much of that is used, which places actually depend on
> it, and how much of its own catchment goes elsewhere?**

> **⚠ THIS SOLUTION ABSORBED A SIBLING.** A patient-origin / referral-leakage solution was **merged into
> this one** — it was the likeliest merge in the set. A realistic catchment **is** an origin distribution,
> and two applications cannot own the two ends of one derivation without one of them being the other's
> input panel. **The outbound share (leakage) survives the merge as the ledger's second column** — it was
> the sharper of the two new numbers and it is kept. There is no sibling left to defer to on origin, and
> none to collide with on it.

**The decision it drives.** Whether a site can absorb more, and whether a service line is bleeding. Read at
**service-planning and facility-review** — not at capital-allocation time, which belongs to a different
application (§1.1).

**The buyer of record — PUBLIC. Picked, not split.** A state facility-planning / licensing reviewer, who
reads capability against a licensing schedule and a published reporting series. The private reading of the
same map — *where does the next unit of capacity return the most* — is a ranking question answered against a
budget, and a ranking is not this product. §1 argues the pick and what it does to the denominator.

**The unit of answer.** A **single facility's record** — capability, utilisation, observed inbound origins,
outbound share. **Not** a rank, and **not** a population count against a threshold.

**The number that is new.** A **realistic** catchment — derived from the origins that are actually observed
rather than from a drawn radius — paired with a **capability profile** (what this site is licensed to offer
beside what it last reported doing) and an **outbound share**: how much of its own catchment's demand went
elsewhere.

**The data ruling that shaped §1 rather than §2.** Going in, the origin lane was expected to render **empty
with its citation**: a synthetic origin flow would have to be spatially allocated to origins, and spatial
allocation **is** derivation from geometry, which the synthetic-lane conditions forbid. §1 found a
**published, machine-bindable origin aggregate instead**, and §4 binds it. The utilisation lane was
expected to need generating; §1 found a **published, per-facility, measured** series and §4 binds that too.
**Nothing in this application is synthetic.** What did render empty is a third lane nobody expected to lose
— the **catchment population denominator** (§4.8) — and the design carries that emptiness on screen.

---

## 0.1 The boundaries this design is built inside — stated here in full

*These are rules, not prose, and nothing outside this file has to be read to obey them.*

- **Never patient-level data**, under any framing — not de-identified, not sampled, not "just for the demo".
  Person-level discharge records stay inside the customer's perimeter, always.
- **A suppressed cell says "suppressed"** — on screen and in every export, never as zero and never as a
  blank. A blank a reader will take for zero is a disclosure defect, not a cosmetic one.
- **A model-based estimate carries its interval**, and a geography the model does not cover reads
  **"no estimate"**, never `0`. Zero is a measurement; absence is not.
- **A generated lane is labelled generated**, wherever the number appears, and is never mixed into a
  measured figure. *This application generates nothing* — see §3.
- **Read-only.** No write path, no per-feature edit, no case-management surface. The app runs identically
  on Strata Serve and on ArcGIS **because it never writes to either**.
- **A geographic screen, never a certification.** Not a network-adequacy determination, not a provider
  directory, not an appointment-availability or wait-time measure, not a legal determination about a
  facility's licence, its need or its entitlement. **Every screen and every export says so.**
- **A travel-time claim names its routing engine and where it runs**, and inside a customer deployment that
  engine is **self-hosted**; a public router receiving the customer's geography is a security finding, not
  a rate-limit inconvenience. **No engine is named here, so this application makes no travel-time claim at
  all** — no isochrone, no drive-time ring, no "minutes to care". Any distance rendered anywhere is a
  **labelled straight-line reference**, on screen and in every export, and §2.7 states what that costs.
- **Every travel number says "car assumed"** until a vehicle-availability variable is wired. None is wired
  here, and none is needed, because no travel number is produced.
- **No keyed provider, no cloud round-trip.** The deployed application makes no runtime call to a public
  host; everything is ingested at build time behind the perimeter.
- **Never truncate silently** — every cap says what it measured and offers the rest (`+N more`,
  `capped, not complete`, `measured 28 of 206 origin cells`).
- **English only**, LTR throughout. §2.6's capability sweep records *i18n — deliberately not used:
  English-only product decision*, because an omitted row reads as an oversight rather than a decision.

---
## 1. Study — how the market frames this

*Written 2026-08-25. Every claim below was page-verified on that date; what could not be reached from
this network is marked as owed to §4 rather than asserted.*

**The question the buyer asks.** *"For this facility: what is it licensed to do, how much of that is
used, which places actually depend on it, and how much of its own catchment goes elsewhere?"*

Every incumbent answers one quarter of that and sells it separately. The publisher of the data answers
two of them — **on two different screens, with no way to put them on one record.**

**The gap in one sentence.** **A facility's capability, its utilisation and its real catchment are all
published, and nobody joins them** — so the capacity question gets answered against a *county*, a *drawn
radius*, or a *plurality-assigned market area*, none of which is the set of places that actually use the
building.

---

### The buyer of record — **PUBLIC. Picked, not split.**

**The buyer is a public health-facility planning analyst** — the desk inside the state health-planning
agency, and its county counterparts, that has to form a defensible view of *one named facility* when
something is proposed there or something is going wrong there.

**Why public, and what the pick does to the denominator.** The private reading of this same map — *where
does the next unit of capacity return the most* — is a ranking question answered against a budget, and a
ranking is not this product. The public reading is a **profile** question answered against a **licensing
schedule and a published reporting series**, and that fixes the denominator: **the facility's own
observed catchment population**, not a market's addressable revenue. The two cannot share one app,
because they are not even ordered the same way — a dossier is read one site at a time, an investment case
is read as an ordering — and an app that tried to do both would have to choose its navigation, at which
point it would be one of them anyway.

**The decision it drives.** Whether this site can absorb more, and whether a service line is bleeding —
read at a **service-planning and facility-review desk**, not at a capital committee. In practice that is
the judgement behind a material-change notice screening, a bed-classification filing, a distressed-facility
watch, or a county asking what a change at one hospital would mean for the places that use it.

**What kills this sale, stated so the design can avoid it:** an app that cannot show its arithmetic, or
that lets a screen be mistaken for a determination. Both are design constraints, not disclaimers.

---

### The rules and obligations that decide it — **named**

A health app whose §1 cannot name the rule is a topic, not a product. Here are the five that apply, what
each one supplies, and one that is conspicuously **absent**.

| Rule | What it is | What it supplies here |
|---|---|---|
| **Cal. Health & Safety Code §128735** | Every organisation that "operates, conducts, owns, or maintains a health facility, and the officers thereof" must file financial and clinical reports with the state, including hospital discharge abstract records. The section itself exempts "patient social security numbers and other data elements that the department believes could be used to determine the identity of an individual patient" from public-records disclosure | **The existence of the ledger — and the PHI line, drawn by the statute rather than by us.** Everything public downstream of §128735 is the aggregate side of a line the legislature already drew |
| **Cal. Health & Safety Code §128740** | Summary financial **and utilisation** data reported quarterly, "within 45 days of the end of a calendar quarter": **licensed and staffed beds**, discharges, inpatient days, outpatient visits, broken down by payer | **The utilisation column.** Note that the statute itself distinguishes *licensed* from *staffed* beds — the honest limit is in the reporting law, not an editorial caveat we added |
| **Title 22 CCR §§70411, 70413, 70649** (and the comprehensive level) | The emergency-service licensing schedule. §70411: *basic* emergency service is care "in a specifically designated area of the hospital which is staffed and equipped at all times to provide prompt care for any patient presenting urgent medical problems"; §70649: *standby* is an area "equipped and maintained at all times… capable of providing physician service within a reasonable time"; *comprehensive* carries "in-house capabilities for managing all medical situations on a definitive and continuing basis" | **The capability column has a published vocabulary with legal meaning.** "Licensed to do" is not a marketing adjective here — it is a level on a schedule, and the levels are ordered |
| **Title 22 CCR §70217** (nurse-to-patient ratios) | Minimum licensed-nurse staffing ratios by unit type | **Why a licensed bed is not a staffable bed.** It is the reason the ledger's left column must carry licensed capacity and reported activity as two different numbers rather than one "capacity" figure |
| **Cal. Health & Safety Code §127507** (health care affordability oversight) | Material-change transaction notice, in force for transactions closing on or after **1 April 2024**, and the discretionary **Cost and Market Impact Review**, which asks whether a transaction would "have a negative impact on availability/accessibility of services or quality of services", "lessen competition", or form part of a series trending toward consolidation | **The live public decision that consumes exactly this app's four clauses.** As of mid-2025 the office had received 26 notices and waived full review in 23 — so the screening judgement is made repeatedly, quickly, and one facility at a time |

**The rule that is absent, and it matters more than any of the five.** **California repealed its
Certificate of Need programme in 1987** and has never restored it. There is therefore **no need test** in
California: no statutory occupancy threshold a facility must clear before adding beds, no service-area
finding a regulator is obliged to make. The consequence for this product is sharp, and belongs in §1
rather than in a sales call — **in California this app informs a judgement; it does not feed a
determination.** Roughly **35 states plus the District of Columbia still operate some form of CON**, and
in those states the same four numbers are inputs to a decision with a statutory test attached. See
*Honest mismatch*, below.

**And the published framework the brief names.** **WHO's Service Availability and Readiness Assessment
(SARA), Reference Manual v2.2 (WHO/HIS/HSI/2014.5 Rev.1, revised July 2015)** — read directly, not
summarised from a vendor page. SARA structures a facility record into three domains: **service
availability** (health infrastructure, health workforce, service utilisation), **general service
readiness** (five domains, scored as the mean of the domain scores) and **service-specific readiness**
(tracer items: trained staff, guidelines, equipment, diagnostic capacity, medicines and commodities). Its
availability tracers are densities — *facilities per 10,000 population*, *inpatient beds per 10,000
population*, *maternity beds per 1,000 pregnant women*, *outpatient visits per capita per year*,
*discharges per 100 population per year*.

Two sentences in that manual shape this design more than anything a vendor publishes:

1. Service availability *"does not include more complex dimensions such as geographical barriers, travel
   time and user behaviour, which require more complex input data."* **The standard the brief cites
   explicitly declines to model the catchment.** The right-hand column of this ledger is precisely what
   SARA leaves out — which is how it can be new without contradicting the standard it is measured against.
2. *"these indicators should not be calculated for a sample of facilities. Data must be available for ALL
   facilities in an administrative unit… All service availability measures require data that link the
   numerator… to the denominator (e.g. population size)."* **SARA's densities are area-level.** Ours are
   facility-level, and the denominator is the facility's own observed catchment. That is a deliberate,
   statable departure from the standard rather than a misreading of it — and stating it is the difference
   between a professional product and a borrowed vocabulary.

---

### PHI — settled here, in §1, because the honest question depends on it

**The question as first written cannot be answered exactly without patient-level data.** "Which places
actually depend on it" is, at full resolution, a statement about individual discharges — records that live
in the state's patient discharge data and reach an analyst only through a limited-data request under a
data-use agreement, inside the requester's own perimeter. **That data may never enter this template**,
under any framing: not de-identified, not sampled, not "just for the demo".

**So the question is reshaped to what an aggregate can answer, and the reshaping is precise:**

> For this facility: what is it licensed to do, how much of that did it report using, **which ZIP codes
> depend on it above the publisher's own disclosure floor**, and **what share of the demand in those ZIP
> codes went somewhere else**?

That is not a softened version of the question. It is the same question at the resolution the public
record supports — and the floor is a published number, not a guess. The state's public patient-origin
product applies **two** disclosure rules, both verified: **patient counts of 11 or fewer (but greater than
zero) are suppressed**, and **ZIP codes providing 10 percent or fewer of the patients for the selected
facility and patient type are removed** from the origin view and its accompanying dataset. In the paired
market-share view a ZIP shows the shares of **up to five** facilities, and everything below 10 percent is
collapsed into a single **"Other Facilities"** bucket.

**Three consequences, and they are design instructions, not caveats:**

- **A suppressed or withheld cell says so.** Never zero, never blank. The floor is part of the reading:
  *"below the publisher's disclosure floor"* is a legitimate value in this ledger and appears as one.
- **The tail is the publisher's to withhold, not ours to invent.** The app never interpolates a suppressed
  cell, never smooths the distribution, and never renders a modelled origin as an observed one.
- **The collapsed bucket is not a defect — it is the outbound number's honest home.** "Other Facilities"
  *is* the share going elsewhere, already computed by the publisher and then discarded by the publisher's
  own screen. Reading it back out is most of the new value.

**And the upgrade path is stated without ever shipping the data.** A customer holding its own discharge
extract behind its own perimeter can raise the resolution without changing the app's shape, because the
app consumes an aggregate schema either way. That is an ingestion path, not a feature of the template.

---

### The lanes — and the biggest finding of this study

The expectation going into this study was that both headline lanes were the risk: utilisation unprobed,
and the origin lane likely to render **empty with its citation**, because a synthetic origin flow would
have to be spatially allocated to origins and spatial allocation is derivation from geometry, which is
forbidden. **Both lanes turned out to be published.** That is the finding that most reshapes the design.

| Lane | What was found | State |
|---|---|---|
| **Utilisation** | **Hospital Annual Utilization Report & Pivot Tables**, published by the state health-planning department under a **CC-BY** licence: *"basic licensing information including bed classifications; patient demographics including occupancy rates, the number of discharges and patient days by bed classification, and the number of live births; as well as information on the type of services provided including the number of surgical operating rooms, number of surgeries performed (both inpatient and outpatient), the number of cardiovascular procedures performed, and licensed emergency medical services provided."* XLSX **2012–2024** plus 2025 preliminary, a **machine-readable CSV** series 2012–current, pivot tables 2012–2023, and per-year reporting forms. Catalogue record last updated **2026-05-29** | **PUBLISHED. Not synthetic, not empty.** The standing permission to generate a synthetic utilisation lane is not needed and must not be used |
| **Patient origin & outbound share** | **Patient Origin/Market Share (Pivot Profile) — Inpatient, Emergency Department, and Ambulatory Surgery**, on the state open-data portal: *"annual Excel pivot tables that identify where a facility's patients come from (Patient Origin) and where patients from a specific area go to (Market Share)"*, as year-pair XLSX files from **2012-2013 through 2024** plus an all-years ZIP. Physician-owned ambulatory surgery clinics do not report and are absent | **PUBLISHED, with a stated floor.** The lane is real. It is **truncated by the publisher**, and the truncation is disclosed and reproducible |
| **National fallback, and the tail** | The federal **Hospital Service Area** file — Medicare inpatient claims summarised by **hospital provider number × beneficiary ZIP code** (discharges, total days of care, total charges), annual, first year **2015**, with **totals suppressed for rows of fewer than 11 cases** since October 2020 | **PUBLISHED.** Single-payer and older-skewed, but **not** subject to a ten-percent head-of-distribution rule, so it carries the tail the state file drops. A genuine complement — and a way to show one catchment at two resolutions |

**Reachability is owed to §4, and is not assumed here.** On 2026-08-25 the publisher's own web estate and
both state open-data portals returned **HTTP 403 from a Cloudflare edge** to every non-browser request
made from this environment — landing pages and resource URLs alike. The catalogue records were verified
through the federal open-data mirror instead. **The bytes have not been fetched from this network**, and
§4 must either establish a working fetch path or record a browser-side acquisition step honestly. An app
whose data arrives by hand says so.

**The trap this study partially dissolves.** The standing warning is that **no open California layer
carries service-line status** — the only mapped birthing indicator is a licence snapshot whose newest
expiry is **2021-11-15** — so a capability profile built from licence fields describes what a site is
*licensed* for, not what it *does*. That warning stands, and every screen must carry it. But the annual
utilisation series reports **volumes, not just licences**: live births, inpatient and outpatient surgeries,
cardiovascular procedures, patient days by bed classification. **A licensed service with a reported volume
of zero in the latest filing is an observation, not an inference** — and it is a far stronger signal than a
stale licence flag. The capability column therefore reads as a **pair** — *licensed for X* beside *last
reported doing Y, in year Z* — and the gap between the two is the most interesting thing on that side of
the ledger. It remains **annual and retrospective**: it can say a service was used last year; it can never
say the unit is open this morning, and no screen may imply otherwise.

---

### The number that would be new

Two numbers, and they are the two halves of one derivation — which is exactly why they belong in one
product rather than two.

**1 · Capacity denominated by the catchment that actually exists.** SARA's inpatient-bed density — *beds
per 10,000 population* — computed **not** against a county, a state or a drawn ring, but against the
facility's **observed catchment population**: the ZIPs that supply its patients, weighted by how much of
its volume each one supplies. Nobody publishes this:

- **SARA** defines the density but computes it on administrative units, and explicitly excludes geographic
  behaviour from the availability domain.
- **The state publisher** holds both halves and ships them on **separate screens** — a utilisation
  dashboard with seven metrics behind a dropdown (annual licensed beds, discharges, patient days,
  outpatient visits, productive FTEs, surgery counts, average length of stay), and a separate
  origin/market-share visualisation covering two years at a time. **Neither screen can be the other's
  denominator.**
- **The federal catchment standard** — hospital service areas — assigns each ZIP to **exactly one**
  hospital area "based on where the greatest proportion of Medicare residents were hospitalized",
  producing **3,436 HSAs** and **306 hospital referral regions**. Plurality assignment is winner-take-all
  by construction: a ZIP split 45/40/15 between three hospitals is recorded as belonging wholly to one of
  them. **A shared ZIP cannot be expressed** — and therefore neither can the second number.

**2 · The outbound share of the facility's own catchment.** For each ZIP that materially depends on this
facility, the share of that ZIP's demand that went **elsewhere**, aggregated to a single facility-level
figure weighted by each ZIP's contribution to the facility. This is the number the publisher computes and
then throws away: its own map collapses every facility under 10 percent into "Other Facilities" and shows
at most five. Reading that residual back out, at the facility level, with the withheld portion labelled as
withheld, is a number no incumbent puts on a public screen — and it is the one a planning analyst actually
asks for, because a facility drawing 80 percent of its volume from ZIPs where it holds 20 percent of the
demand is in a completely different position from one that holds 70 percent, even when their bed counts and
occupancy are identical.

**Stated as one sentence for the buyer:** *this facility serves these places, holds this much of their
demand, loses this much of it, and has this much licensed capacity per ten thousand of the people who
actually use it.* Four clauses, one record, all four from published aggregates.

**What this app does not need, and the discipline that buys.** The catchment is derived from **observed
origins**, not from travel. **The headline numbers require no routing engine, so the app makes no
travel-time claim at all** — no isochrone, no drive-time ring, no "minutes to care" figure. Any distance
rendered anywhere is a **labelled straight-line reference**, and says so on screen and in every export.
That is a real advantage over every incumbent in this space, and it is also what keeps this product a safe
distance from its siblings.

---

### Reference solutions — page-verified, and what each one actually is

*Every entry below was opened and read on 2026-08-25. Anything that could not be opened is marked as such
rather than repeated from a summary.*

**The free incumbents, and they are the ones that bite.**

- **The state health-planning department's own interactive series.** *Hospital Financial Data Interactive
  Series: Hospital Utilization* lets a user switch between **seven** utilisation topics — annual licensed
  beds, discharges, patient days, outpatient visits, productive full-time equivalents, inpatient and
  outpatient surgery counts, and average length of stay — filtered by county, city or individual facility,
  or by teaching/rural designation and control type. Separately, *Facility Market Share and Patient Origin,
  2017 and 2022* (with earlier 2013/2018 and 2015/2020 editions) maps origin and share. **This is the
  closest thing to this product that exists, it is free, it is authoritative, and it is the benchmark to
  beat.** What it does not do: put the two on one facility record, use either as the other's denominator,
  or expose the residual it collapses into "Other Facilities". *(Verified from search-result text and the
  paired open-data catalogue records; the publisher's own pages returned 403 to this environment.)*
- **The federally funded health-centre mapper** — directed by a primary-care policy centre and built by a
  health-geography group: *"By Patient Origin, users can select individual… grantees and see their service
  areas according to patient-reported Zip Codes"*, with patient and demographic data by ZCTA. **It is the
  same device for a different supply set** — federally funded health-centre grantees, not licensed
  hospitals — free and login-gated. It is the strongest available proof that this shape is wanted; it is
  also confined to one programme and carries no licensed-capability column at all.
- **The state foundation almanac tier** — a *California Hospitals Almanac* plus a quarterly dashboard of
  cost and revenue estimates covering roughly **326 comparable facilities, about 80 percent of hospital
  capacity in the state**, built on the same mandatory financial filings. Financial framing; no catchment.
- **The public reference atlases** — the federal designation warehouse's map tools, the national
  chronic-disease prevalence atlas, the social-vulnerability atlas. Excellent indicator-on-a-geography
  tools; none of them profiles a facility.

**The paid incumbents, and who they are actually sold to.**

- **Sg2 (a Vizient company)** — market intelligence, demand forecasting and operational analytics for
  hospitals, health systems, IDNs and academic medical centres: *Share of Care* competitive analysis,
  Impact of Change forecasting, patient-flow and provider-connection mapping. Its **Share of CARE** data
  solution (launched **15 August 2024**) advertises *"site-, system-, facility-, practice-, provider-,
  service line-, and procedure-level detail across the local competitive landscape for access and capacity
  planning."* **That is our four clauses, sold to the other buyer, at enterprise price.**
- **Trella Health** — analyses *"8.5 billion medical and pharmacy claims annually"* across **63,000+ users
  in 17,000+ organisations**, measuring referral patterns, patient movement between care settings, market
  share and payer mix. Its centre of gravity is **post-acute** — home health, hospice, skilled nursing,
  infusion — plus discharge automation for health systems. Claims-derived, subscription, private buyer.
- **Definitive Healthcare** — **9,000+ hospital and IDN profiles**, 100,000+ post-acute organisations,
  60,000+ health centres and clinics, 14,000+ ambulatory surgery centres, on top of *"billions of medical
  and prescription claims"*. Sold to life sciences, to providers (market share, patient retention, service
  line planning), and to other industries for market sizing.
- **The service-line planning suite formerly sold as Stratasan.** Acquired by Syntellis (completed
  **1 August 2022**); Syntellis was then acquired by Roper Technologies for a net **US$1.25 billion**
  (**8 August 2023**) and folded into a healthcare financial-planning business. **Anyone still naming those
  as two separate incumbents is two acquisitions out of date** — the capability now sits inside a financial
  planning suite, which is a different sale to a different committee.
- **Maptitude (Caliper)** — **there is no separate "Maptitude for Health Care" edition.** It is the general
  GIS product marketed to healthcare at **US$795**, offering unlimited local batch geocoding of patient and
  facility files, locally built drive-time rings and service areas "with no metered service-area credits",
  and gap analysis. **The correction matters:** the desktop alternative is cheap and general-purpose, so
  the competitive claim here cannot be *cheaper GIS* — it has to be *the specific record*.
- **Esri, health and human services** — verified as a **capability stack, not a solution app**: the
  platform, six focus areas, grants and curriculum, with **no packaged application** for facility capacity,
  service-area analysis, patient origin or market share. Coexist, never "replace".
- **The certification layer** — the network-adequacy platforms health plans and federal programmes use to
  certify networks. **A different product for a different obligation.** This app is a geographic screen, it
  does not compete with them, and it must never be positioned as if it did.

**Open-source and academic.** No open-source web application was found that profiles a single facility
against an observed catchment with an outbound share. What exists is hospital-management and EMR software,
and one substantial **methods repository on defining geographic health-care markets** — a guided tour of
plurality assignment, localisation indices and ZIP-cluster construction, which is candid that the choice of
market definition changes every downstream answer. **The method is public and contested; the product is not
built.** That is the space this app occupies.

**Our edge.** AI-authored, MIT/open, runs on **Strata *or* ArcGIS**, sovereign and on-premises — and the
decisive one: **we can show the arithmetic, and we can join the two halves the publisher keeps apart.** The
paid incumbents are claims-derived and closed, sold by subscription to the operator being analysed; the free
incumbents are authoritative and deliberately partial. A public analyst needs a record they can defend line
by line to someone who disagrees with them, and that is only possible if every number on the screen traces
to a published file, a stated floor and a named year.

---

### Standards, specifications and organisations to speak fluently

- **WHO SARA v2.2** — service availability (facility density, inpatient bed density, maternity bed density,
  workforce density, outpatient visits per capita, discharges per 100 population), general service readiness
  (basic amenities, basic equipment, standard precautions, diagnostic capacity, essential medicines) and
  service-specific readiness (tracer items). Know that its availability domain **excludes travel time and
  geographic barriers by design**.
- **The open health-facility attribute schema** paired with SARA in the published brief. *(Not reachable
  from this environment on 2026-08-25 — 403. Its applicability to a US-California supply set is owed to §4
  and must not be assumed; the licensed-facility inventory is the spine either way.)*
- **The state licensing vocabulary** — bed classifications, the emergency-service levels *basic ·
  comprehensive · standby · none* as defined in Title 22, and the distinction between **licensed** and
  **staffed** beds that the reporting statute itself draws.
- **The state reporting series** — the annual utilisation report and its pivot tables; the quarterly
  financial and utilisation filing; the patient origin / market share pivot profile; and, underneath them,
  the patient discharge, emergency department and ambulatory surgery data — **aggregate products only**.
- **The federal catchment vocabulary** — hospital service areas and hospital referral regions, plurality
  assignment, the localisation index; the Medicare hospital service area file and its fewer-than-11
  suppression.
- **Health-facility oversight** — the material-change transaction notice and cost-and-market-impact review;
  certificate-of-need regimes in the states that have them, and their absence in the verified market.
- **Geography** — ZIP code versus **ZCTA**. The origin files are ZIP; population is published on ZCTA; the
  two are not the same geography, and reconciling them is a step this design owes and must **report**,
  never join silently. Census tracts, TIGER, EPSG:4326 throughout.

---

### Honest mismatch — the verified market is US-California, and that is a data fact, not a buyer fact

**Say it plainly: the build is Californian because California is where this is verifiable, not because
California is where the buyer is.** California publishes, as open data under a permissive licence, both a
per-facility utilisation series with bed classifications and reported volumes, and a per-facility patient
origin and market share series with a disclosed suppression floor. Few jurisdictions publish either; the
number publishing both, annually, at facility resolution, is smaller still.

**And the mismatch here is sharper than the usual one, because the rule and the data live in different
places.** The decision this app most directly serves — a capacity or service-area finding with a statutory
test attached — belongs to **certificate-of-need review**, which operates in roughly 35 states and the
District of Columbia and **not** in California, where it was repealed in 1987. In California the app informs
a screening judgement; in a CON state the same record is an exhibit in a proceeding. **The build is
Californian; the sharpest buyer may not be.** That is recorded as a finding, and it is a reason to keep
every derivation portable — the origin file, the utilisation series and the licensing schedule all have
analogues elsewhere, and the federal hospital service area file is national by construction.

---

### Honest scope — what this is not

- **A geographic screen, never a certification.** Not a network-adequacy determination, not a provider
  directory, not an appointment-availability or wait-time measure, and not a legal determination about a
  facility's licence, its need, or its entitlement. Every screen and every export says so.
- **Not a current-state monitor.** Every number is an **annual or quarterly published filing**. It can say
  what a facility reported last year. It cannot say whether a unit is staffed tonight, whether a bed is
  free, or whether a service line is still running this week — and it never renders a filing as if it were
  current state.
- **Not a service-line status register.** A licence says what a site is permitted to offer; a reported
  volume says what it did in a stated year. The app shows both, labels both, and infers neither.
- **Not a travel or access measure.** It computes no drive time and draws no isochrone. Any distance shown
  is a labelled straight-line reference.
- **Not a patient-level system, at any resolution or under any framing.** No person-level record, no
  de-identified extract, no case-management surface. A cell below the publisher's floor reads *suppressed*
  or *withheld*, never zero.
- **Not a ranking, a scorecard or an investment case.** It profiles one facility at a time.
- **Read-only.** No write path anywhere, so it runs identically on Strata Serve and on ArcGIS.
- **English only**, LTR throughout, with no language switcher and no bilingual labels.

---

### Findings recorded, but out of scope for this recipe

1. **A second-language audience exists and is not served here.** The origin ZIPs of many facilities in this
   market are majority non-English-speaking, and state health-planning material carries threshold-language
   obligations. **This app ships English only**, by product decision. Whether any app in this family should
   carry a second language is not a §1 decision; it is recorded here for a later allocation pass and is not
   acted on.
2. **The certificate-of-need states are the sharper market.** Recorded above. Acting on it would mean a
   second verified data spine, which this build does not have.
3. **A commercial-name collision exists in this exact vertical** — a major health-facility financial
   planning suite trades under a name very close to this library's. Not a design matter; a positioning one,
   and it belongs to whoever writes the go-to-market copy.
4. **The publisher's estate is machine-hostile from this network.** Three separate state hosts returned
   Cloudflare 403s to every scripted request on 2026-08-25, while the federal mirror served the same
   catalogue records. §4 must resolve this into a stated acquisition path rather than a silent manual step.

---

## 1.1 Devices this application may not use — and why

**Read this as a rule, not as background.** Several applications in this product family have already
shipped or been designed, and each of them **owns** a device. A device is owned when a reader who has seen
it once will recognise it instantly and conclude that two products are one product wearing different
colours. **None of the devices below may be reused here, in any skin, at any scale, under any renaming.**
This section is written to stand alone: everything it forbids is stated here in full, so that nothing
outside this file has to be consulted in order to obey it.

**One thing is *not* forbidden, and it should be said first.** The origin distribution and the outbound
share are **this application's own ground**. There is no sibling holding the other end of that derivation —
a realistic catchment *is* an origin distribution, and the two were deliberately made one product rather
than two, precisely so that no boundary has to be policed between them. This app derives its catchment from
observed origins **as its central act**, and it is the only one that may.

### The shipped coverage application — five reserved devices

This is the application whose question is *"for this service line and the standard that actually applies
here, how many people are outside it — and where are they?"* Its unit of answer is a **population count
against a movable threshold**, and it owns five devices:

1. **The coverage curve** — a cumulative distribution of population against a travel measure, with the
   governing standard drawn onto it as a **draggable rule**, where moving the rule re-reads a deficit.
2. **The "who's outside" cohort list** — the named list of places and populations on the far side of that
   rule, adopted row by row into the map and back.
3. **The closure page** — remove a facility from the supply set and read the same measure **before / after
   / who moves**.
4. **The hearing packet** — a printable, dark-on-white evidence document generated from the app's live
   state, carrying the finding, the threshold and its authority, the bands, the cohort with its intervals,
   the provenance and the limits.
5. **Population-anchored origins** — measuring from population-weighted settlement anchors rather than tract
   internal points, with the alternative policy badging every number it emits.

**Concretely, this application must not:** lead with a draggable threshold on a distribution · render a
"how many people are beyond X" curve · make a named cohort-of-the-excluded its signature list · re-answer
*"what does closing this unit do to the drive"* · or generate a hearing-style evidence packet as its
centrepiece. An export is fine; **an export shaped as that packet is not.**

**The one that bites hardest here, stated at length because it is the tempting one.** *"What does closing
this unit do?"* is answered elsewhere and **may not be re-answered here in any framing** — not as a
what-if, not as a scenario toggle, not as a removal from the ledger's supply set, not as a before/after
column, not as a greyed-out row labelled "if this closed". A public analyst looking at a struggling facility
will want that button, and it is not ours to give them. **The ledger describes what is.** It has no
counterfactual mode at all.

**A boundary that needs care, because this app also uses a population denominator.** The reserved device is
a **population count against a movable threshold** — a mass of people on the far side of a rule the user can
drag. This app's catchment-denominated density is a **per-facility ratio with a fixed published
definition**: no threshold, nothing draggable, no cumulative distribution, no cohort of the excluded, and
the answer is an attribute of a building rather than a count of people. If any screen here ever renders a
population total as its headline finding, the boundary has been crossed and the design is wrong.

### The network-ranking application — the rank itself is the device

A sibling ranks candidate capacity additions across an estate **#1..N**, and **the rank order is the app**:
cards that decompose into demand won from competitors versus demand transferred from the operator's own
sites, with a pin-two-to-compare tray.

**This forbids, here:** any ranking or scoring of a candidate, an investment or an opportunity · any ordered
slate as the navigation · any "top N facilities" list presented as the product's spine · any decomposition
of a projected gain. **This application is single-facility, always.** A list exists only in order to
*choose* the facility whose record fills the ledger, and it is ordered by name, geography or filter — never
by a computed merit score.

### The designation register — the designation is the device

Another sibling renders published administrative designations covering an area: which criterion carried each
one, its score decomposition, and its expiry date, accumulated into an exportable register.

**This forbids, here:** rendering designation polygons as a primary layer · reproducing a score
decomposition or an expiry state as a headline · shaping this app's export as a register of designations. A
designation covers an **area**; capability covers a **site**. This app never profiles a designation, and
that app never profiles a facility.

### The equity overlay — brushing to a residual is the device

Another sibling brushes an outcome-versus-expected residual across every small area, cross-filtering a map
and sibling charts, with filters stacking into a chip row.

**This forbids, here:** a brushable chart rail as the signature loop · any residual, expected-value or
"worse than predicted" framing · cross-filtering charts as the primary navigation. This app's charts
describe one facility's record; they are not an analysis surface over a population of areas.

### The preparedness screen — the scenario is the device

Another sibling multiplies demand by a chosen surge and reads where a system breaks first.

**This forbids, here:** any scenario control, surge multiplier, hazard selector or what-if input of any
kind. **This ledger has no adjustable assumptions.** Every number on it is a published figure for a stated
year, and the only thing the user changes is which facility they are looking at.

### The two-count comparison — the synced divergence pane is the device

Another sibling puts two published annual counts that ought to agree side by side in two synced panes with
one legend, and names the divergence.

**This forbids, here:** a swipe or synced dual-map comparison as the silhouette · a "these two published
numbers disagree" readout as the protagonist. This app's two columns sit in **one reading pane on one
record**, not in two mirrored maps.

### The narrative retrospective — the pinned scrolling story is the device

Another sibling tells a retrospective, editorial story over a pinned map stage that changes state as
sections scroll into view.

**This forbids, here:** scroll-driven map states · an editorial narrative silhouette · any year-over-year
"did it move" framing as the app's spine. The ledger is a working instrument, read at a desk — not a story.

### What is left, and it is enough

A **reading pane beside a map**. Choose one facility; its record fills a two-sided ledger — **licensed
capability and reported utilisation against it** on one side, **the observed inbound origin distribution and
the outbound share** on the other — and the map draws the catchment those origins imply, with every withheld
cell labelled as withheld. No threshold to drag, no rank, no scenario, no counterfactual, no second pane, no
story. **One facility, four clauses, all four published.**


---

## 2. UI design spec

**Template:** **`open-design` ("catchment-ledger")** — a bespoke silhouette, written out below so this
recipe stands alone. Grid family (*reading-pane + map*), **light** theme, **boxed ledger**.

### 2.1 Silhouette & the signature loop

**The silhouette.** A **boxed, printed-looking ledger beside a map** — the reading pane is a bordered
document with two ruled columns and a provenance footer, and the map sits beside it as the ledger's own
illustration rather than as the page's hero. A facility chooser docks at the left. Nothing on the page is
a KPI wall, a rank, a chart rail or a scrolling story: the eye lands on a **record**, and the map explains
where that record's patients came from.

Why it reads as its own product at a glance, beside the other applications in this family: a large
distribution curve with a draggable rule is one of them; a right rail of brushable charts cross-filtering a
map is another; a full-width numeral strip around a boxed centre map is a third; a full-bleed map under a
bold stat strip is a fourth; a rank of numbered cards is a fifth; two synced panes over one geography is a
sixth; a pinned map under a scrolling narrative is a seventh. **This one is a two-column ledger with a map
to its right** — a dossier, read one site at a time.

**The signature loop — *pick a facility, and the ledger fills on both sides while the map draws the
catchment its origins imply*.**

1. **Choose a facility** in the left chooser → `categorySelect → filter` on `facilities` **and** on
   `origins`. The ledger's left column fills with the licensing schedule and the reported activity against
   it; the right column fills with the origin distribution and the outbound share; the map redraws the
   catchment as the **ZIP-code areas that actually supplied this facility's patients**, graduated by
   measured cases, with the cells the publisher withheld drawn as **dashed outlines and no fill**.
2. **Read one place in that catchment** — click a cell on the map or a row in the ZIP list → the map flies
   to it, flashes it, and the pinned detail states, for that place: how many cases it sent, **what share of
   its own measured demand this facility held**, what share went elsewhere, and how many of its cells the
   publisher withheld. Click the row again to release.
3. **Re-scope the chooser** — county, emergency-service level, ledger completeness → `filterChange → filter`
   on the context layer, so the map keeps showing which hospitals are in scope while the ledger stays on
   the one you chose. The choice round-trips in a link (`setUrlParam`).

**The one sentence the first screen answers:** *this facility is licensed for X, last reported doing Y,
draws its patients from these places, and holds this much of their demand while this much goes elsewhere.*

**What the loop must never become.** The ledger **describes what is**. It has **no counterfactual mode at
all** — no closure toggle, no "if this unit shut", no scenario multiplier, no draggable threshold, no rank.
If a control ever appears that changes an *assumption* rather than the *facility*, the design is wrong
(§1.1).

### 2.2 The layout skeleton — written out in full

*The catchment-ledger shape, inlined. A dockable chooser on the left; a **boxed two-column ledger** as the
reading pane; the map to its right, framed rather than full-bleed. Desktop first; phone behaviour below.
Numbers shown are the real ones from §4.7, not placeholders.*

```
+- HEADER (app-shell) ------------------------------------------------------------------------------+
| Facility Capacity & Catchment - California      ledger: COMPLETE    [ Light v ]   [ Export v ]     |
+- NOTICE BAR - persistent, never the status line --------------------------------------------------+
| ! A geographic screen, not a certification, a network-adequacy finding or a licensing decision.    |
|   Capability = what the site is LICENSED for. Activity = what it REPORTED, for a stated year.      |
|   No drive times: this app computes none. Origins are ZIP of residence, not addresses.             |
+--------------+-------------------------------------------------+----------------------------------+
| CHOOSER      |  THE LEDGER - one facility, two sides           |  MAP - the catchment its origins |
| (panel,      |  +---------------------------------------------+ |       imply. Framed, not bleed. |
|  dock left,  |  | CEDARS-SINAI MEDICAL CENTER                 | | +------------------------------+ |
|  collapsible)|  | Los Angeles County . 90048 . OSHPD 106190555| | |         (o) the facility     | |
|              |  | CCN 050625 . matched: NPI + name/ZIP, agree | | |   ####  200+ cases           | |
| [ county v ] |  +------------------+--------------------------+ | |   ###   60-199               | |
| [ ER level v]|  | LICENSED TO DO   | WHO DEPENDS ON IT        | | |   ##    20-59                | |
| [ ledger  v ]|  | -- capability -- | -- observed origins ---- | | |   #     1-19                 | |
| [ name ____ ]|  | General Acute    |  _..:||  top origin ZIPs | | |   - -   suppressed (no fill) | |
|              |  |  Care Hospital   |  90046  1,070            | | |                              | |
| -- facilities|  | ER: Basic        |  90035    788            | | | +- READING IN FORCE -------+ | |
| CEDARS-SINAI |  | Licensed beds    |  90210    762            | | | | capability: licence      | | |
| UCLA RONALD..|  |        919       |  90036    729            | | | |   fields, current list   | | |
| GOOD SAMARIT.|  | -- activity ---- |  90048    626            | | | | activity: cost report    | | |
| ...          |  | FY 2023-07-01 -> |  ! 1,088 of 1,407 cells  | | | |   FY 2023-07 -> 2024-06  | | |
| + 448 more   |  |    2024-06-30    |    SUPPRESSED (77.3%)    | | | | origins: CY2025 claims   | | |
|              |  | Reported beds 908|  ! 156 cells OFF-MAP     | | | | distance: none computed  | | |
| 309 of 458   |  | Bed-days 332,335 | -- outbound share -----  | | | +--------------------------+ | |
| hospitals    |  | Patient days     |  held        56.5%       | | |                              | |
| carry a      |  |      303,507     |  elsewhere   43.5%       | | |         [zoom . scale . CRS] | |
| complete     |  | Discharges 50,304|  withheld  see note      | | +------------------------------+ |
| ledger       |  | (o) occupancy    |                          | | +- ZIP LIST - adopt / release -+ |
|              |  |        91.3%     |  beds per 10,000 of the  | | | ZIP   cases  held%  out%  sup| |
|              |  | FTE 17,201       |  catchment: NO ESTIMATE  | | | 90046 1,070   66.6  33.4  120| |
|              |  +------------------+--------------------------+ | | 90035   788   60.2  39.8   93| |
|              |  | PROVENANCE - three vintages, three sources  | | | ... 319 of 1,407 measured    | |
|              |  +---------------------------------------------+ | +------------------------------+ |
+--------------+-------------------------------------------------+----------------------------------+
```

**Phone (`responsive.small`).** The three-way row collapses to a column in reading order: the ledger first,
then the map at a fixed 320 px height, then the ZIP list as a bottom `panel` that opens on demand. The
chooser stops being a docked rail and becomes a collapsed left `panel` (`open:false`) opened from the
header. The ledger's two columns stack — **capability above origins**, which is the sentence's own order.
The reading-in-force card moves out of the map and into the top of the ledger, so it never covers a small
map.

**It is not a dashboard.** There is no KPI strip. Every number sits **inside a ruled ledger column with the
year that produced it printed beside it**. Lift a number out of the ledger and it loses its caption, which
is exactly the failure this design exists to prevent.

**It is not a league table.** The chooser is ordered by **name within county**, never by occupancy, volume
or any computed merit. A ranked chooser would make this the ranking application it is explicitly not
(§1.1).

### 2.3 The `AppLayout` sketch

*Registry widgets and manifest config keys only. Ids are the connection endpoints in §2.5. Field names are
only those §4 has shown on the wire, or those §5 builds and names.*

**One structural decision governs the whole sketch, and it comes from the engine rather than from taste.**
`store.setDefinition(layerId, where)` **replaces** a layer's `definitionExpression`; it does not stack.
Two widgets filtering the same layer therefore overwrite each other, and the second gesture silently
discards the first. So **every filterable layer in this app has exactly one filter source**:

| Layer | Its one filter source | Why |
|---|---|---|
| `hospitals_context` | `fac-scope` (the scope builder) | the map keeps showing which hospitals are in scope |
| `facilities` | `fac-picker` (the chooser) | the ledger must read **one** facility, never a scope aggregate |
| `origins` | `fac-picker` | the catchment belongs to the chosen facility |
| `counties` | *(never filtered)* | frame |

`facilities` and `hospitals_context` are the **same 458 rows published twice** — the duplication is what
buys each surface a single, unambiguous filter, and it costs a few hundred kilobytes.

```jsonc
{
  "version": "1",
  "theme": { /* §2.4 */ },
  "connections": [ /* §2.5 */ ],
  "pages": [{
    "id": "ledger",
    "title": "Facility Capacity & Catchment — California",
    "type": "fixed",

    "header": { "kind": "row", "gap": 12, "style": { "alignItems": "center" }, "children": [
      { "kind": "widget", "widget": { "id": "hdr-title", "type": "text",
          "props": { "content": "Facility Capacity & Catchment — California", "as": "h2" } } },
      { "kind": "widget", "widget": { "id": "theme-sw", "type": "theme-switch",
          "props": { "initial": "light" } } },
      { "kind": "widget", "widget": { "id": "act-export", "type": "data-actions",
          "props": { "hideWhenEmpty": false } } }
    ]},

    "root": { "kind": "column", "gap": 0, "style": { "height": "100%" }, "children": [

      { "kind": "widget", "widget": { "id": "notice", "type": "text", "props": { "as": "p",
          "content": "A geographic screen — not a certification, a network-adequacy finding, a provider directory or a licensing decision. CAPABILITY is what the site is LICENSED for; ACTIVITY is what it REPORTED, for the year printed beside it. Origins are the patient's ZIP of residence, not an address. This application computes no drive time and draws no isochrone. Cells the publisher withheld read SUPPRESSED, never zero." } } },

      { "kind": "row", "gap": 0, "style": { "flex": "1 1 auto", "minHeight": 0 },
        "responsive": { "small": { "kind": "column" } },
        "children": [

        /* ---------- 1 · the chooser ---------- */
        { "kind": "panel", "dock": "left", "title": "Choose a facility", "open": true,
          "collapsible": true, "width": 300, "minWidth": 240, "maxWidth": 420,
          "responsive": { "small": { "open": false } },
          "children": [
            { "kind": "widget", "widget": { "id": "fac-scope", "type": "filter",
                "props": { "layerId": "hospitals_context",
                  "fields": [
                    { "name": "COUNTY_NAME",           "label": "County",                 "type": "string" },
                    { "name": "ER_SERVICE_LEVEL_DESC", "label": "Emergency service level", "type": "string" },
                    { "name": "LEDGER_STATE",          "label": "Ledger completeness",     "type": "string" },
                    { "name": "FACILITY_NAME",         "label": "Name contains",           "type": "string" }
                  ] } } },
            { "kind": "widget", "widget": { "id": "fac-picker", "type": "carto",
                "props": { "title": "Facilities in scope",
                  "widgets": [
                    { "id": "pick", "kind": "category", "layerId": "hospitals_context",
                      "field": "LEDGER_KEY", "operation": "count", "title": "Pick one", "limit": 40 }
                  ] } } },
            { "kind": "widget", "widget": { "id": "chooser-note", "type": "text", "props": { "as": "p",
                "content": "309 of 458 licensed general acute care hospitals carry a complete ledger. 25 carry capability + activity only, 10 capability + origins only, and 114 capability only — the list says which, and never hides one." } } }
          ]},

        /* ---------- 2 · the ledger ---------- */
        { "kind": "column", "gap": 0, "style": { "flex": "0 0 42%", "minWidth": 0, "overflowY": "auto" },
          "responsive": { "small": { "style": { "flex": "1 1 auto" } } },
          "children": [
          { "kind": "card", "gap": 10, "children": [

            /* identity band — the live filtered view of `facilities` is exactly one row */
            { "kind": "widget", "widget": { "id": "fac-ident", "type": "table",
                "props": { "oidField": "OBJECTID", "layerId": "facilities",
                  "virtualize": false, "viewportHeight": 96,
                  "columns": ["FACILITY_NAME","COUNTY_NAME","DBA_CITY","DBA_ZIP_CODE","OSHPD_ID","CCN_LIST","MATCH_ROUTE","LEDGER_STATE"],
                  "fieldAliases": { "FACILITY_NAME":"Facility", "COUNTY_NAME":"County", "DBA_CITY":"City",
                    "DBA_ZIP_CODE":"ZIP", "OSHPD_ID":"OSHPD id", "CCN_LIST":"Medicare CCN(s)",
                    "MATCH_ROUTE":"How the CCN was matched", "LEDGER_STATE":"Ledger" } },
                "dataSource": { "layerId": "facilities" } } },

            { "kind": "widget", "widget": { "id": "rule-1", "type": "divider", "props": { "orientation": "horizontal" } } },

            { "kind": "grid", "columns": 2, "gap": 14,
              "responsive": { "small": { "columns": 1 } },
              "children": [

              /* ----- LEFT COLUMN — licensed to do, and what it reported doing ----- */
              { "kind": "column", "gap": 8, "children": [
                { "kind": "widget", "widget": { "id": "cap-head", "type": "text",
                    "props": { "as": "h3", "content": "Licensed to do" } } },
                { "kind": "widget", "widget": { "id": "cap-schedule", "type": "table",
                    "props": { "oidField": "OBJECTID", "layerId": "facilities", "virtualize": false, "viewportHeight": 150,
                      "columns": ["LICENSE_CATEGORY_DESC","FACILITY_LEVEL_DESC","ER_SERVICE_LEVEL_DESC","LICENSE_TYPE_DESC","FACILITY_STATUS_DESC","TRAUMA_CTR","CRITICAL_ACCESS_HOSPITAL"],
                      "fieldAliases": { "LICENSE_CATEGORY_DESC":"Licence category","FACILITY_LEVEL_DESC":"Facility level",
                        "ER_SERVICE_LEVEL_DESC":"Emergency service level","LICENSE_TYPE_DESC":"Licence type",
                        "FACILITY_STATUS_DESC":"Status","TRAUMA_CTR":"Trauma centre (2021 listing)",
                        "CRITICAL_ACCESS_HOSPITAL":"Critical access (2021 listing)" } },
                    "dataSource": { "layerId": "facilities" } } },
                { "kind": "widget", "widget": { "id": "kpi-lic-beds", "type": "kpi",
                    "props": { "label": "Licensed beds — current licence listing", "unit": "beds",
                      "stat": { "field": "TOTAL_NUMBER_BEDS", "op": "max" } },
                    "dataSource": { "layerId": "facilities" } } },
                { "kind": "widget", "widget": { "id": "cap-caption", "type": "text", "props": { "as": "p",
                    "content": "A licence says what the site is PERMITTED to offer. It is not a service-line status and never a statement about tonight. The trauma and critical-access flags come from a 2021 listing and are shown for identification only." } } },

                { "kind": "widget", "widget": { "id": "act-head", "type": "text",
                    "props": { "as": "h3", "content": "What it reported doing" } } },
                { "kind": "widget", "widget": { "id": "act-period", "type": "table",
                    "props": { "oidField": "OBJECTID", "layerId": "facilities",
                      "virtualize": false, "viewportHeight": 78,
                      "columns": ["CR_FY_BEGIN","CR_FY_END","CR_FY_DAYS","CR_FILINGS"],
                      "fieldAliases": { "CR_FY_BEGIN":"Fiscal year begins","CR_FY_END":"ends",
                        "CR_FY_DAYS":"days in the filed period","CR_FILINGS":"filings in this release" } },
                    "dataSource": { "layerId": "facilities" } } },
                { "kind": "widget", "widget": { "id": "kpi-rep-beds", "type": "kpi",
                    "props": { "label": "Beds reported in the cost report", "unit": "beds",
                      "stat": { "field": "CR_BEDS", "op": "max" } },
                    "dataSource": { "layerId": "facilities" } } },
                { "kind": "widget", "widget": { "id": "kpi-beddays", "type": "kpi",
                    "props": { "label": "Bed-days available in the filed period",
                      "stat": { "field": "CR_BED_DAYS_AVAIL", "op": "max" } },
                    "dataSource": { "layerId": "facilities" } } },
                { "kind": "widget", "widget": { "id": "kpi-patdays", "type": "kpi",
                    "props": { "label": "Patient days (all payers reported)",
                      "stat": { "field": "CR_PATIENT_DAYS", "op": "max" } },
                    "dataSource": { "layerId": "facilities" } } },
                { "kind": "widget", "widget": { "id": "kpi-disch", "type": "kpi",
                    "props": { "label": "Discharges (all payers reported)",
                      "stat": { "field": "CR_DISCHARGES", "op": "max" } },
                    "dataSource": { "layerId": "facilities" } } },
                { "kind": "widget", "widget": { "id": "gauge-occ", "type": "gauge",
                    "props": { "label": "Occupancy — patient days ÷ bed-days available",
                      "size": 132, "thresholds": [55, 85],
                      "stat": { "field": "OCCUPANCY_PCT", "op": "max" } },
                    "dataSource": { "layerId": "facilities" } } },
                { "kind": "widget", "widget": { "id": "kpi-fte", "type": "kpi",
                    "props": { "label": "Employees on payroll (FTE, as filed)",
                      "stat": { "field": "CR_FTE", "op": "max" } },
                    "dataSource": { "layerId": "facilities" } } },
                { "kind": "widget", "widget": { "id": "act-caption", "type": "text", "props": { "as": "p",
                    "content": "Occupancy is computed on the bed-days the filing itself reports, not on beds × 365 — filed periods in this release run from 37 to 397 days. Three California filings report more patient days than bed-days available; those render as filed, flagged, and are never clamped to 100." } } }
              ]},

              /* ----- RIGHT COLUMN — who depends on it, and how much goes elsewhere ----- */
              { "kind": "column", "gap": 8, "children": [
                { "kind": "widget", "widget": { "id": "org-head", "type": "text",
                    "props": { "as": "h3", "content": "Who depends on it" } } },
                { "kind": "widget", "widget": { "id": "kpi-cases", "type": "kpi",
                    "props": { "label": "Inpatient cases in measured origin cells", "unit": "cases",
                      "stat": { "field": "ORG_CASES", "op": "max" } },
                    "dataSource": { "layerId": "facilities" } } },
                { "kind": "widget", "widget": { "id": "kpi-cells", "type": "kpi",
                    "props": { "label": "Origin cells measured, of all cells reported",
                      "stat": { "field": "ORG_MEASURED", "op": "max" } },
                    "dataSource": { "layerId": "facilities" } } },
                { "kind": "widget", "widget": { "id": "kpi-supp", "type": "kpi",
                    "props": { "label": "Cells SUPPRESSED by the publisher (11 or fewer cases)",
                      "status": "warn", "stat": { "field": "ORG_SUPPRESSED", "op": "max" } },
                    "dataSource": { "layerId": "facilities" } } },
                { "kind": "widget", "widget": { "id": "kpi-offmap", "type": "kpi",
                    "props": { "label": "Cells OFF-MAP — an out-of-state or non-areal ZIP",
                      "status": "warn", "stat": { "field": "ORG_OFFMAP", "op": "max" } },
                    "dataSource": { "layerId": "facilities" } } },

                { "kind": "widget", "widget": { "id": "out-head", "type": "text",
                    "props": { "as": "h3", "content": "How much of it goes elsewhere" } } },
                { "kind": "widget", "widget": { "id": "kpi-held", "type": "kpi",
                    "props": { "label": "Share of its catchment's MEASURED demand this facility held",
                      "unit": "%", "stat": { "field": "HELD_PCT", "op": "max" } },
                    "dataSource": { "layerId": "facilities" } } },
                { "kind": "widget", "widget": { "id": "kpi-out", "type": "kpi",
                    "props": { "label": "Share that went to another hospital (outbound)",
                      "unit": "%", "status": "critical", "stat": { "field": "OUTBOUND_PCT", "op": "max" } },
                    "dataSource": { "layerId": "facilities" } } },
                { "kind": "widget", "widget": { "id": "out-caption", "type": "text", "props": { "as": "p",
                    "content": "Both shares are computed over MEASURED demand only. The publisher withholds every cell of 11 or fewer cases, so the denominator is a floor and the withheld tail belongs to neither share. It is reported as withheld, never distributed and never modelled." } } },

                { "kind": "widget", "widget": { "id": "kpi-density", "type": "kpi",
                    "props": { "label": "Beds per 10,000 of the observed catchment population",
                      "value": "no estimate", "status": "warn" } } },
                { "kind": "widget", "widget": { "id": "density-caption", "type": "text", "props": { "as": "p",
                    "content": "EMPTY LANE, with its citation. No verifiable open population denominator exists at ZIP-area grain from this network: the Census centres-of-population series publishes state, county, tract and block group but no ZCTA; the ZCTA boundary layer carries no population; and the one republished ZIP-area population layer disagrees with itself by 854,538 people across two of its own fields and covers 1,721 of 1,802 areas. §4.8 records the probes. This cell will never render a zero." } } }
              ]}
            ]},

            { "kind": "widget", "widget": { "id": "rule-2", "type": "divider", "props": { "orientation": "horizontal" } } },
            { "kind": "widget", "widget": { "id": "provenance", "type": "text", "props": { "as": "p",
                "content": "PROVENANCE — three sources, three vintages, never blended. Capability: California licensed-facility listing, current, read 2026-08-25. Activity: Medicare hospital cost report, FY2023 final release, published 2026-01-08 — the filed fiscal year is printed above. Origins and shares: Medicare Hospital Service Area, calendar year 2025, published 2026-07-06, inpatient fee-for-service and Medicare Advantage claims only. A Medicare-derived catchment is older and sicker than the whole population; it is the observed origin of one payer's inpatients, and the app says so wherever the number appears." } } }
          ]}
        ]},

        /* ---------- 3 · the map and the ZIP list ---------- */
        { "kind": "column", "gap": 0, "style": { "flex": "1 1 auto", "minWidth": 0 }, "children": [
          { "kind": "section", "mode": "fixed", "style": { "flex": "1 1 auto", "minHeight": 0, "position": "relative" },
            "responsive": { "small": { "style": { "flex": "0 0 320px" } } },
            "children": [
              { "kind": "widget", "widget": { "id": "the-map", "type": "map",
                  "props": { "config": { "$ref": "layers.json" },
                    "mapControls": { "scale": true,
                      "basemap": { "theme": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" } } } } } },
              { "kind": "card", "style": { "position": "absolute", "left": "12px", "bottom": "12px", "maxWidth": "300px" },
                "children": [
                  { "kind": "widget", "widget": { "id": "reading-note", "type": "text", "props": { "as": "p",
                      "content": "Capability: licence fields, current listing. Activity: cost report, the fiscal year printed in the ledger. Origins: Medicare inpatient claims, CY2025, ZIP of residence. Distance: none computed — this app draws no ring and no isochrone. Suppressed cells are outlined and unfilled." } } }
                ]}
            ]},
          { "kind": "panel", "dock": "bottom", "title": "Origin cells — this facility's catchment", "open": true,
            "collapsible": true, "width": 260, "minWidth": 140, "maxWidth": 520,
            "responsive": { "small": { "open": false } },
            "children": [
              { "kind": "widget", "widget": { "id": "zip-table", "type": "table",
                  "props": { "oidField": "OBJECTID", "layerId": "origins",
                    "viewportHeight": 240,
                    "columns": ["ZIP","CELL_STATE","CASES","HELD_PCT","OUT_PCT","ZIP_CELLS","ZIP_SUPPRESSED"],
                    "fieldAliases": { "ZIP":"ZIP of residence","CELL_STATE":"Cell","CASES":"Cases to this facility",
                      "HELD_PCT":"Held here %","OUT_PCT":"Went elsewhere %","ZIP_CELLS":"Hospitals reported from this ZIP",
                      "ZIP_SUPPRESSED":"of which suppressed" } },
                  "dataSource": { "layerId": "origins" } } },
              { "kind": "widget", "widget": { "id": "zip-detail", "type": "feature-info",
                  "props": { "title": "The place you clicked",
                    "emptyText": "Click a cell on the map or a row in the list. Cells the publisher withheld carry no case count — they read SUPPRESSED, and that is a value, not a gap." },
                  "dataSource": { "layerId": "origins" } } }
            ]}
        ]}
      ]}
    ]}
  }]
}
```

### 2.4 `ThemeSpec` — with measured contrast

Light-first, **document register**: this is a record a reviewer prints, annotates and argues from, not an
operations console. Warm paper ground, one deep-teal accent, ruled dividers, generous type. Nothing on the
page glows, pulses or implies liveness — every number is a filing for a stated year.

```jsonc
"theme": {
  "mode": "light",
  "colors": {
    "primary":   "#0F5C6B",
    "secondary": "#4A5560",
    "success":   "#12664A",
    "info":      "#0F5C6B",
    "warning":   "#8A5200",
    "danger":    "#A02C2C",
    "light":     "#F5F3EE",
    "dark":      "#14181C"
  },
  "fonts":     { "scale": "spacious" },
  "variables": {
    "--strata-radius-md": "4px",
    "--strata-elevation-1": "0 1px 2px rgba(0,0,0,.08)",
    "--strata-elevation-2": "0 2px 6px rgba(0,0,0,.10)"
  },
  "basemap":   { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" }
}
```

Dark-mode role hexes (applied by the `theme-switch` preset; listed so **both** modes are measured rather
than eyeballed): fg `#E8EDF2` · muted `#A9B5C0` · primary `#6FC5D6` · warning `#F0B357` · danger `#FF9E9E`
· success `#5FD0A3` · app bg `#0E1419` · panel `#182029`.

**Measured contrast — WCAG 2.1 relative-luminance ratios, computed, not judged.** Every informational
**text** state clears **4.5:1 in both modes**:

| Informational text state | Light hex | on `#FFFFFF` | on panel `#F5F3EE` | Dark hex | on `#0E1419` | on panel `#182029` |
|---|---|---:|---:|---|---:|---:|
| Body / ledger numerals | `#14181C` | **17.84** | **16.09** | `#E8EDF2` | **15.74** | **13.96** |
| Muted captions (the vintage under each number) | `#4A5560` | **7.61** | **6.86** | `#A9B5C0` | **8.88** | **7.87** |
| Primary / links / *held* share | `#0F5C6B` | **7.60** | **6.85** | `#6FC5D6` | **9.39** | **8.32** |
| Warning — *suppressed*, *off-map*, *no estimate* | `#8A5200` | **6.39** | **5.76** | `#F0B357` | **9.97** | **8.84** |
| Danger — the *outbound* share | `#A02C2C` | **7.26** | **6.55** | `#FF9E9E` | **9.39** | **8.33** |
| Success — headroom against licensed beds | `#12664A` | **6.94** | **6.26** | `#5FD0A3` | **9.74** | **8.64** |

**Data colours are identical in both modes** and are used as **map fills and bordered legend swatches only
— never as text.** They are non-text informational content, so the bar is WCAG's 3:1:

| Map class (catchment intensity) | Fill | vs `#FFFFFF` | vs light panel | vs dark bg | vs dark panel | Outline |
|---|---|---:|---:|---:|---:|---|
| 200+ measured cases | `#0B3D4A` | **11.79** | **10.64** | 1.57 | 1.39 | solid hairline |
| 60–199 | `#1D6E80` | **5.84** | **5.27** | **3.17** | 2.81 | solid hairline |
| 20–59 | `#5AA3AF` | 2.88 | 2.60 | **6.44** | **5.71** | solid hairline |
| 1–19 | `#A8CDD4` | 1.70 | 1.53 | **10.90** | **9.67** | solid hairline |
| **suppressed — no fill** | `#6E7A87` | **4.38** | **3.95** | **4.23** | **3.75** | **dashed** |

Every legend swatch carries a **1 px `--strata-border` ring** — the house remedy for a fill that falls
below 3:1 against one of the two surfaces — and the class name beside it is body-fg at 13.96:1 or better.
On the map the fills sit on a basemap, not on a panel, at the house alpha of **40/255**.

**The encoding is two-channel on purpose.** *Lightness* carries **magnitude**: adjacent classes separate by
**2.02 · 2.03 · 1.69** and the ends by 6.9:1, which survives greyscale and colour-vision deficiency.
*Outline style* carries **the epistemic state**: every measured class is a **solid hairline**, and the
**suppressed** class is **no fill at all with a dashed outline** — a shape difference, not a hue
difference, so a reader cannot mistake "withheld" for "few". The facility itself is an `esriSMSCircle` in
`#B3261E` (6.54:1 on white, 2.84:1 on the dark ground) carried on a **2 px casing** in the app background
colour, so the marker reads on either basemap.

> **A shipped-capability constraint, recorded rather than wished away.** A hatch fill is the natural
> encoding for "withheld", and the style compiler renders every non-solid `esriSFS` `style` as **solid with
> a warning**, while a **dashed `esriSLS` outline is genuinely compiled**. The design therefore puts the
> second channel where it actually renders — an unfilled polygon with a dashed outline. Harvested in §7.

**Only five map classes, and no continuous ramp.** A ramp would invite a reader to eyeball a boundary
between "important origin" and "minor origin"; the classes are printed with their break values in the
legend and repeated in every export.

### 2.5 Connections — the wiring table (floor is 3; this ships 9)

| # | from | trigger | to | action | options | User-visible behaviour |
|---|---|---|---|---|---|---|
| 1 | `fac-picker` | `categorySelect` | `the-map` | `filter` | `{ "layerId": "facilities" }` | Click a facility in the chooser and it becomes **the** record: the identity band, the capability schedule, every ledger number and the occupancy gauge all recompute for that one row, because they are `stat`-bound to the same filtered source. |
| 2 | `fac-picker` | `categorySelect` | `the-map` | `filter` | `{ "layerId": "origins" }` | The same click redraws the map: the catchment becomes the ZIP areas that actually supplied this facility's patients, graduated by measured cases, with withheld cells unfilled and dashed. |
| 3 | `fac-picker` | `categorySelect` | *(global)* | `setUrlParam` | `{ "param": "facility" }` | The record round-trips in a link — a colleague opens the URL on the same facility. |
| 4 | `fac-scope` | `filterChange` | `the-map` | `filter` | `{ "layerId": "hospitals_context" }` | Narrowing to a county, an emergency-service level or a ledger state re-scopes the context markers on the map **and** the chooser list beneath it, while the ledger stays on the facility you already chose. |
| 5 | `fac-scope` | `filterChange` | *(global)* | `setUrlParam` | `{ "param": "scope" }` | The scope round-trips in the same link as the facility. |
| 6 | `zip-table` | `rowSelect` | `the-map` | `zoomTo` | `{ "layerId": "origins" }` | Click a ZIP row and the map flies to **that cell** and opens its popup, which prints the cases, the held and outbound shares and how many of that ZIP's cells the publisher withheld. Click the row again and it releases: highlight cleared, popup closed. |
| 7 | `zip-table` | `rowSelect` | `the-map` | `flash` | `{ "layerId": "origins" }` | The adopted cell flashes on arrival, so the eye finds it without hunting a 200-polygon catchment. |
| 8 | `fac-ident` | `rowSelect` | `the-map` | `zoomTo` | `{ "layerId": "facilities" }` | Clicking the record's own identity row flies the map back to the facility — the way home from anywhere in the catchment. Clicking again releases. |
| 9 | `fac-ident` | `rowSelect` | `the-map` | `flash` | `{ "layerId": "facilities" }` | The facility marker flashes on arrival. |

**Linked for free, with no connection.** `fac-ident`, `cap-schedule`, `act-period`, `kpi-lic-beds`,
`kpi-rep-beds`, `kpi-beddays`, `kpi-patdays`, `kpi-disch`, `gauge-occ`, `kpi-fte`, `kpi-cases`,
`kpi-cells`, `kpi-supp`, `kpi-offmap`, `kpi-held` and `kpi-out` all bind `layerId: "facilities"`, so
connection #1 moves all sixteen at once through the shared `DataSource`. `zip-table` and `zip-detail` bind
`layerId: "origins"`, so connection #2 moves both. `zip-detail` (`feature-info`) additionally tracks the
bus's `featureSelect`/`rowSelect` on its own, which is why clicking a **polygon on the map** fills the
pinned detail with **no connection at all** — and why the release gesture works from either end.

**Two wirings that look obvious and are deliberately absent, each for a reason read out of the engine:**

- **No second filter on `origins`** — no "click a ZIP in a chart to isolate it". `setDefinition` replaces
  rather than stacks, so a ZIP clause would silently discard the facility clause and the map would show
  that ZIP's cells for *every* hospital. The ZIP-level gesture is therefore **selection** (#6/#7), never
  filtering.
- **No `categorySelect → viewInTable`** anywhere. The `viewInTable` dispatcher re-emits the trigger's
  payload as a `featureSelect`, and a `categorySelect` payload carries no `oids` — which the engine reads
  as a **release**. Wiring it would clear the selection on every click. Both findings go to §7.

### 2.6 Capability sweep — every major capability, used or refused with a reason

| Capability | Where this design uses it — or why not |
|---|---|
| `map` widget + `layers.json` | The catchment surface. Four operational layers (§3), the standard map controls (`mapControls`: the fixed cluster zoom · home | layers · basemap · legend · full screen, with resizable Layers / Basemap drawers), the keyless faint-shading basemap pair VersaTiles Gray / Gray Dark (`vt-gray` / `vt-gray-dark`, a `VectorTileLayer` + `styleUrl`), EPSG:4326. |
| `kpi` (+ `stat`) | Twelve ledger numbers, all `stat`-computed live from the bound source so they cannot drift from the filter. `kpi-density` is a `kpi` carrying the literal string **"no estimate"** — the empty lane, rendered as a value rather than omitted. |
| `kpi.sparkline` / `sparkline` widget | **Not used.** `sparkline` takes a static `number[]`, so it cannot follow the selected facility; and a trend line would imply a series this app does not have — the cost report is one filed year and the origin file is one calendar year. |
| `gauge` (+ `stat`) | Occupancy, the one ratio on the page, with thresholds at 55/85. Source-bound so it moves with the facility. |
| `table` | Four of them: the identity band, the capability schedule, the reporting period, and the ZIP list with adopt/release and CSV export. The ledger *is* a table of numbers; that is what a ledger is. |
| `feature-info` | The pinned ZIP detail. Tracks the bus itself, so a map click fills it with no wiring. |
| `filter` | The scope builder — the only shipped emitter that turns user-chosen criteria into a `filterChange`. |
| `carto` | The facility chooser: one `category` widget on `LEDGER_KEY`, `limit: 40`, emitting the `categorySelect` that is this application's signature gesture. |
| `chart` | **Deliberately not used.** The origin distribution is the ZIP list itself, sorted by measured cases. A second, clickable rendering of the same distribution could only be wired two ways, and both are wrong here: `categorySelect → filter` on `origins` would replace the facility clause, and `categorySelect → viewInTable` emits a `featureSelect` with no `oids`, which is a release (§2.5). One distribution, one surface, one gesture. |
| `stacked-bar` | **Not used.** It takes a static `series` prop and cannot follow the selected facility, so the held / outbound split is two source-bound `kpi`s instead — which also lets each carry its own caption. |
| `legend` (interactive) | the map's legend (the standard cluster's Legend button, `G`) — the class list with live counts. Its `categorySelect` is **not** wired to a filter, for the `setDefinition` reason above; it is read as the key to the five classes, which is the honest job here. |
| `layer-panel`, `basemap` widgets | **Not used as separate widgets** — the house map chrome already puts layers and basemap *on the map*, and a reader should not travel to a page header to change what the map shows. |
| `data-actions` | The export menu in the header, and quick actions on the current selection. |
| `text` | The persistent notice bar, the reading-in-force card, the provenance footer, and a caption under every group of numbers. This app has more prose than most, on purpose: an uncaptioned number here is a defect. |
| `divider` | The two rules that make the reading pane read as a ruled document rather than a card stack. |
| `theme-switch` | Light↔dark, `initial` matched to `theme.mode`, basemap following via `theme.basemap` (§2.4). |
| `button` / `menu` | **Not used as connection endpoints** — `buttonClick` is a declared-but-unwired Phase-2 emitter, and a design that assumed it would be invalid. Export is `data-actions`. |
| `swipe` | **Not used.** A draggable divider between two states is another application's silhouette, and this record has no two states to compare. |
| `controller` / `window` | **Not used.** Nothing here is a summoned tool; every control is load-bearing and permanently visible. |
| `measure`, `draw`, `near-me`, `add-data`, `bookmarks`, `elevation` | **Not used.** A measuring tape or a proximity search would let a reader produce a **distance** — and this application's whole position is that it makes no travel claim (§0.1). `near-me` in particular would draw the ring the design exists without. |
| `status-bar` | Coordinates / zoom / scale readout only. **No lasting caveat ever goes in the status line** — load progress overwrites it; the notice bar carries the caveats permanently. |
| `image`, `video`, `embed`, `list`/`gallery`, `share`, `page-nav` | **Not used** — one page, one record, no media, no gallery, nothing to navigate to. `share` is superseded by connections #3 and #5. |
| `query` | **Not used** — `filter` covers the scope, and a second where-builder publishing its own output would give two competing definitions of "the facility in force". |
| `date-filter` / `plugin-timeslider` | **Not used.** Every number is a single filed period, and the three periods differ from each other (§2.3 provenance). A time slider over three mismatched vintages would manufacture a series that does not exist. |
| Layout: `row`/`column`/`grid`/`card`/`section`/`panel` | The whole skeleton: a three-way row, a bordered ledger card, a two-column grid inside it, a `section mode:"fixed"` for the map so the reading-in-force card can be absolutely placed, a left dock for the chooser and a bottom dock for the ZIP list. |
| Layout: `accordion`, `flow-row`, `splitter`, `views`, `window` | **Not used.** `views` would put a second reading of the same record behind a tab, which re-introduces the ambiguity the ledger exists to remove. `splitter` was considered for ledger-vs-map and rejected: the map is the ledger's illustration, so it is subordinate, and a `panel`/fixed-flex pair is the honest node. |
| `responsive` overrides | Required and used: the three-way row collapses to a column, the ledger's two-column grid becomes one column in the sentence's own order, the chooser and the ZIP list become closed panels, the map takes a fixed 320 px. |
| Panel resizing | On by default and left on everywhere. `width` is where each panel **opens**; `minWidth` is the width at which its labels are still readable (240 px for the chooser, 140 px for the ZIP dock). **No `resizable:false` anywhere** — nothing here has a load-bearing size. |
| Animation (`animate`, `stagger`, `autoPlay`) | **Deliberately not used.** Motion reads as liveness, and every figure on this page is an annual filing. |
| App-shell `header`/`footer`, `splash` | `header` used; `footer` not needed (the provenance footer belongs inside the ledger, where it prints). **`splash` not used** — a dismissible overlay in front of a record hides the very caveat that must never be hidden. |
| Connections matrix (§2.5) | 9 live connections across 3 trigger types and 4 actions, plus 18 widgets linked for free through two shared `DataSource`s. |
| `DataSource` linking (`layerId` / `sourceId` / `fromWidget`) | Sixteen widgets share `layerId:"facilities"` and two share `layerId:"origins"`. `fromWidget` **not used** — no widget here publishes a derived record set, and chaining one would put a second, competing definition of the current record on the page. |
| `@strata/processing` (buffer/hexbin/hotspot/overlay/weighted-overlay) | **Build-time only, and only `overlay`** — the ZIP-to-ZCTA match and the county frame join. **`buffer` is explicitly not used**: a ring around a facility is the one thing this app must never draw, because the catchment is *observed*, not assumed. `hexbin`/`hotspot` would smooth a distribution whose gaps are legally required. |
| `analysis` / `weighted-overlay` widgets | **Not used.** A run-it-yourself analysis panel would let a reader produce an uncaptioned number; a weighted overlay implies a composite score, and this app computes no score of any kind. |
| `@strata/plugin-routing` (isochrones, directions) | **Not used, and this is the category's stated boundary.** A drive-time reading needs a **self-hosted routing engine inside the perimeter**; none is named here, so none ships and **no travel figure is produced at all**. A public keyless router is disqualified as a *security* finding — it would send a health organisation's facility and patient-origin geography to a third party. §2.7 states what the simplification costs. |
| `@strata/plugin-search` | **Not used.** No address search: the unit is a **facility record**, chosen by name from a register, and a per-address answer is a different product. |
| `@strata/plugin-statusbar` | See `status-bar`. |
| `@strata/export` | `exportPDF` for the composed ledger sheet — it **must** carry the identity band, both columns, the three vintages, every suppression and off-map count, and the "geographic screen, not a certification" line — and `exportLayerData` CSV from the ZIP list, in which **`CELL_STATE` is a column and a suppressed row prints the word `suppressed`**, never an empty cell. |
| `@strata/export` atlas / feature report | **Not used.** An atlas of per-ZIP pages would turn a catchment into a set of place verdicts, which is a different unit of answer. |
| `@strata/arcade` | **Not used.** Every derived value (`OCCUPANCY_PCT`, `HELD_PCT`, `OUT_PCT`, `LEDGER_STATE`, `CELL_STATE`, `MATCH_ROUTE`) is computed at build time and stored as a real field, so it is inspectable in a CSV export and reproducible from §4. An expression evaluated at draw time would put the app's central claim somewhere a reviewer cannot audit. |
| Structured theme (roles, type scale, motion, states) | Used — §2.4, contrast measured in both modes. |
| **i18n / bilingual** | **Deliberately not used: English-only product decision.** No `lang-switch`, no `I18nProvider` locale, no RTL mirroring, no bilingual field aliases and no bilingual popup or legend labels; LTR throughout, and every label, alias, caption, chip, export header and PDF string is English. The published solution name is bilingual; the product is not, and a half-built second language would be worse than none. |
| Editing (`@strata/feature-arcgis`, `EditPanel`, `updateRecord`) | **Not used and not possible.** Analytics only, no per-feature write path — and there is nothing here a user should be able to edit, because every value is somebody else's filing. |
| `refreshIntervalSeconds` / `timer → refresh` | **Not used.** The honest mechanism for near-real-time, and nothing here is near-real-time: a refresh timer on an annual filing would be a lie told by a spinner. |
| `splash`, `bookmarks`, `share` | Covered above — all three refused. |

### 2.7 The sibling devices this design must avoid — the layout-level checklist

*§1.1 argues each one at length and in this recipe's own words. This is the short list a builder checks a
layout against.*

- **No cumulative distribution with a draggable rule**, and no "population beyond X" curve. The only
  distribution on the page is a list of origin cells sorted by measured cases, with fixed published
  classes and nothing to drag.
- **No cohort-of-the-excluded list.** The ZIP list is the set of places that **do** depend on this
  facility, named by the publisher's own file — not a list of the people outside a standard.
- **No closure page, in any framing** — no what-if, no scenario toggle, no removal from a supply set, no
  before/after column, no greyed-out "if this closed" row. The ledger has **no counterfactual mode**.
- **No hearing-style evidence packet.** The export is a **record sheet** for one facility with its three
  vintages, not a narrative evidence document generated from live state. An export is fine; an export
  shaped as that packet is not.
- **No population-anchored origin measurement**, because there is no origin measurement at all: the app
  measures no distance and anchors nothing.
- **No rank numerals, no merit ordering, no pin-to-compare tray, no investment score.** The chooser is
  ordered by name within county. Ordering it by occupancy would make this the ranking application.
- **No designation polygons as a primary layer**, no score decomposition, no expiry state.
- **No brushable chart rail**, no residual, no "worse than expected" framing, no cross-filtering charts as
  navigation.
- **No scenario control of any kind** — no surge multiplier, no hazard selector, no adjustable assumption.
- **No swipe divider and no synced dual map.** The two columns sit in **one reading pane on one record**.
- **No scroll-driven map states and no editorial narrative.**

**And the cost of the travel-time abstention, stated rather than hidden.** A catchment derived from
observed origins answers *where the patients came from*; it cannot answer *how long it took them*, and it
cannot tell a reviewer whether an origin ZIP is thirty minutes away or three hours. A customer that
deploys a self-hosted OSRM or Valhalla inside its own perimeter can add that reading without changing the
app's shape — the origin cells are already the right unit for it. Until such an engine is **named in a
recipe**, this application prints no minutes, draws no ring, and says so on every screen and in every
export.

---

## 3. Data sources

Every source is **keyless, public-domain or open, and ingested at build time** into GeoParquet /
`layers.json`. The shipped application makes **no runtime call to a public host** — which is what an
on-premises health deployment requires, and what makes the "no cloud round-trip" boundary checkable rather
than aspirational. Verification with literal output is §4; the trap numbers below are §4's numbering.

**Nothing in this application is synthetic.** Two lanes that the design was braced to generate turned out
to be published and measured, and one lane nobody expected to lose turned out to be unobtainable and
therefore renders empty. The four operational layers are `facilities`, `hospitals_context` (the same rows,
published twice so each surface owns exactly one filter — §2.3), `origins` and `counties`.

| # | Role | Layer | Authority | URL | Fields used | Vintage | The trap |
|---|---|---|---|---|---|---|---|
| 1 | **The spine and the capability column** — what the site is licensed to do | `facilities`, `hospitals_context` | California Department of Health Care Access and Information (HCAI) | `https://services5.arcgis.com/fMBfBrOnc6OOzh7V/arcgis/rest/services/Current_Healthcare_Facility_Listing/FeatureServer/0` (`outSR=4326`) | `OSHPD_ID`, `FACILITY_NAME`, `LICENSE_NUM`, `FACILITY_LEVEL_DESC`, `LICENSE_TYPE_DESC`, `LICENSE_CATEGORY_DESC`, `ER_SERVICE_LEVEL_DESC`, `TOTAL_NUMBER_BEDS`, `FACILITY_STATUS_DESC`, `DBA_ADDRESS1`, `DBA_CITY`, `DBA_ZIP_CODE`, `COUNTY_NAME`, `LATITUDE`, `LONGITUDE` | current listing, re-read **2026-08-25**; 10,961 rows, of which **458** are `LICENSE_CATEGORY_DESC = 'General Acute Care Hospital'` | **T1** `objectIdFieldName` is `None`; the real OID is `ObjectId`, derived from `esriFieldTypeOID`. **T2** the ids channel returns what you asked for while the feature channel returns `maxRecordCount` **1000** — page on features, and `exceededTransferLimit` is `True` on both so it cannot tell them apart. **T3** never hard-code `/0` on an HCAI service. **T4** `COUNTY_NAME` is **bare** (`Trinity`), while every California tract layer says `Trinity County`. **T13** `ER_SERVICE_LEVEL_DESC` is `Not Applicable` on **10,503 of 10,961** rows and `TOTAL_NUMBER_BEDS` is null on **9,052** — capability is a hospital-only attribute and must read *not applicable to this facility type*, never `0`. **T22** four facility names are shared by two facilities and seventeen contain an apostrophe, so the app keys on a built `LEDGER_KEY`, not on the name. Geometry is served **wkid 3857**; request `outSR=4326`. |
| 2 | **The identification enrichment and the NPI crosswalk** | *(build-time join, no layer)* | HCAI republication of the CDPH facility register | `https://services5.arcgis.com/fMBfBrOnc6OOzh7V/arcgis/rest/services/CDPH_healthcare_facility_locations/FeatureServer/0` | `NPI`, `OSHPD_ID`, `FACID`, `TRAUMA_CTR`, `CRITICAL_ACCESS_HOSPITAL` | **2021 licence snapshot** — the newest `LICENSE_EXPIRATION_DATE` in the layer is **2021-11-15** | **T5 — the fossil.** This layer is a 2021 licence snapshot and its `BIRTHING_FACILITY_FLAG` is **never rendered**, in any form: it is a facility-level licence fact from 2021, not a service-line status, and 56 California maternity units have closed since 2012. Trauma and critical-access flags are shown **for identification only**, labelled with their 2021 vintage. **T1** applies again (`ObjectId`). NPI is present on **7,083 of 11,309** rows, and **1,950** of those carry no `OSHPD_ID`. |
| 3 | **The CCN crosswalk** — the key that lets a federal filing reach a California facility | *(build-time join, no layer)* | Centers for Medicare & Medicaid Services | `https://data.cms.gov/data-api/v1/dataset/f6f6505c-e8b0-4d57-b258-e2b94133aaf2/data` (`filter[a][path]=STATE`) | `CCN`, `NPI`, `ORGANIZATION NAME`, `DOING BUSINESS AS NAME`, `ADDRESS LINE 1`, `CITY`, `STATE`, `ZIP CODE`, `PRACTICE LOCATION TYPE`, `MULTIPLE NPI FLAG` | monthly (`R/P1M`); this release **2026-08-17**, 9,161 rows nationally, **553** in California. Public domain | **T8 — the trap that decides whether this application works at all.** This file stores the CCN **without its leading zero** — `50002`, five characters — while the origin file stores it **zero-padded** — `050002`, six. **399 of 552** California rows are five characters. A naive equality join resolves **13 of 442** facilities; zero-padding both sides resolves **287**. The failure is silent and looks exactly like sparse federal coverage. **T9** the field names contain **spaces**, and **NPI is not unique to a CCN** (553 CCNs → 523 NPIs): a hospital with a psychiatric and a rehabilitation unit files three CCNs under one NPI. |
| 4 | **The utilisation column** — what the facility reported doing | `facilities`, `hospitals_context` (attributes) | Centers for Medicare & Medicaid Services, hospital annual cost report (HCRIS) | `https://data.cms.gov/data-api/v1/dataset/44060663-47d8-4ced-a115-b53b4c270acb/data` (`filter[a][path]=State Code`) | `Provider CCN`, `Fiscal Year Begin Date`, `Fiscal Year End Date`, `Number of Beds`, `Total Bed Days Available`, `Total Days (V + XVIII + XIX + Unknown)`, `Total Discharges (V + XVIII + XIX + Unknown)`, `FTE - Employees on Payroll`, `CCN Facility Type` | **FY2023 final release**, published **2026-01-08**; temporal 2011–2023, annual. 6,103 rows nationally, **407** in California. Public domain. **Since 2026-10-13 the same id serves the 2024 release** (modified 2026-10-05; 6,109 rows nationally, **413** in California; 15 California filings under 360 days; 4 above 100 % occupancy) — the app is rebuilt from it | **T11 — the period is not a year.** Filed fiscal periods in this release run from **37 to 397 days** and **12 of 407** California filings are shorter than 360, so occupancy **must** be `Total Days ÷ Total Bed Days Available` and never `beds × 365`. **T12** **two** California CCNs file **twice** in one release; **nine** rows carry a blank `Total Bed Days Available` (rendered *not reported*, never `0`); and **three** filings report **more patient days than bed-days available** — a published occupancy above 100 %, shown **as filed with a flag** and never clamped. Every value arrives as a **string**. |
| 5 | **The origin column and the outbound share** — which places depend on it, and how much goes elsewhere | `origins` (attributes), `facilities` (aggregates) | Centers for Medicare & Medicaid Services, Hospital Service Area | `https://data.cms.gov/data-api/v1/dataset/8708ca8b-8636-44ed-8303-724cbfaf78ad/data` | `MEDICARE_PROV_NUM`, `ZIP_CD_OF_RESIDENCE`, `TOTAL_CASES`, `TOTAL_DAYS_OF_CARE`, `TOTAL_CHARGES` | **calendar year 2025**, published **2026-07-06**, annual (`R/P1Y`); *"Medicare inpatient hospital fee-for-service and Medicare Advantage claims … summarized by hospital provider number and the ZIP code of the Medicare beneficiary."* 1,175,708 rows nationally, **110,295** on California provider numbers. Public domain | **T6 — suppression is a literal asterisk in a string column.** A withheld cell is `"*"`, not null and not zero, and **87.8 %** of California cells are withheld (96,880 of 110,295). Any numeric cast drops them silently, and any pipeline that treats a non-numeric as zero publishes a disclosure defect. **T7** `ZIP_CD_OF_RESIDENCE` is an **empty string** on 156 California rows — an unknown-origin bucket that must be counted, not dropped. **T18** 314 of 1,801 distinct origin ZIPs do not resolve to a California ZCTA. **And the reading that follows from all three:** every share this app prints is a share of **measured** demand, the withheld tail belongs to neither share, and the denominator is a floor. |
| 6 | **The cell geometry** — the shape a catchment is drawn from | `origins` (geometry) | US Census Bureau, TIGERweb | `https://tigerweb.geo.census.gov/arcgis/rest/services/TIGERweb/tigerWMS_ACS2023/MapServer/2` | `GEOID`, `ZCTA5`, `INTPTLAT`, `INTPTLON`, `AREALAND` | *"ZIP Code Tabulation Areas; 2020 Census — January 1, 2020 vintage"*, read 2026-08-25. **1,802** California areas. Public domain | **T16 — the WAF answers a bulk pull with HTTP 200 and an HTML body.** `resultRecordCount` ≥ 500 with geometry returns **`<html><head><title>Request Rejected</title>`** under a **200**; the identical query with **`geometryPrecision=5`** succeeds. Parse before you trust the status. **T17** the layer carries **no state field** — California is the string range `GEOID >= '90001' AND GEOID <= '96162'`, and `LIKE '9%'` pulls in Oregon, Washington, Hawaii and the military prefixes. **T1 again:** `objectIdField` is null in the layer document while the query response names `OBJECTID`. And **a ZCTA is not a ZIP code** — it is an areal approximation built from census blocks, while a USPS ZIP is a delivery route; the app labels the cell *"ZIP Code Tabulation Area"* on screen. |
| 7 | **The frame** | `counties` | California Department of Finance, via the state geoportal | `https://services.gis.ca.gov/arcgis/rest/services/Boundaries/CA_Counties/FeatureServer/0` | `COUNTY_NAME`, `OBJECTID` | 58 counties, `copyrightText` *"CA Department of Finance"* | **T21** this host **answers the GET but fails the CORS preflight with 403**, so it serves simple GETs only — which is moot here because the frame is ingested at build time, and is recorded so a later recipe does not discover it at runtime. |
| 8 | **The catchment population denominator** — the SARA-style density | *(no layer — the lane renders EMPTY)* | — | **none reachable** | — | — | **T19 — this lane renders EMPTY with its citation, and never as zero.** Three independent routes were probed and all three fail: the Census **Centers of Population** series publishes state, county, tract and block group but **has no ZCTA directory** (HTTP 404); the Census **API** (ACS 5-year and 2020 DHC) answers a keyless request with a **302 carrying zero bytes** that resolves to an **HTTP 200 HTML page titled "Missing Key"** — a gate that a pipeline reads as success; and the one republished California ZIP-area population layer **disagrees with itself by 854,538 people across two of its own population fields**, covers **1,721 of 1,802** areas, carries **no vintage and no attribution**, and is published for a hazard-mitigation exercise. A density anchored on any of those would be a headline the recipe cannot defend line by line, which is this product's entire claim. **Never synthesized.** |
| 9 | **California's own utilisation and patient-origin series** | *(not bound — see the note below)* | HCAI | `https://data.chhs.ca.gov/…` · `https://data.ca.gov/…` · `https://hcai.ca.gov/…` | — | — | **T14 — all three state hosts return HTTP 403 with a 17-byte `error code: 1009` body**, from a plain client **and** from a full browser user agent. Cloudflare `1009` is a **client-geography block**, not a bot challenge, so no header, referer or user-agent gets past it. California's own per-facility annual utilisation series and its patient-origin / market-share pivot profile — the two files §1 identified as the ideal spine — are therefore **not machine-bindable from this network**, and a recipe that cannot fetch a file may not claim to bind it. |

> **The reshaping this caused, stated plainly.** §1 found California's own two series and expected to bind
> them. §4 could not fetch them. Rather than assert a source it has never seen on the wire, the recipe
> **rebinds both lanes onto federal equivalents that were probed end to end** — the Medicare cost report
> for utilisation and the Medicare Hospital Service Area file for origins — and pays a real price for it,
> which the application states on every screen: **the catchment is one payer's inpatients**, older and
> sicker than the whole population, and the utilisation figures are Medicare-defined bed-days rather than
> California's licensed-bed reporting. The compensation is that the design becomes **portable**: the same
> two federal files exist for every state, so the shape is not Californian even though this build is.

> **What is measured and what is generated, said once and repeated on screen.** The capability schedule,
> the reporting period, every utilisation figure, every origin cell, both shares and every suppression and
> off-map count are **measured, from public files, and reproducible from §4**. **Nothing is generated.**
> The one lane with no source — the catchment population denominator — renders as the words *no estimate*
> with its citation, in the ledger and in every export.

---

## 4. Verify — commands and literal output

*Run on Windows / Git-Bash, `curl 8.18.0` and Python 3.12 `urllib` (schannel TLS), **2026-08-25**. Every
block below is literal terminal output, complete in this file — nothing is summarised and nothing is
deferred to another document. Traps are numbered **T1 … T22** and are cited by §3, §5 and §6.*

### 4.1 The spine and the capability schedule — HCAI licensed facilities

```
### PROBE  https://services5.arcgis.com/fMBfBrOnc6OOzh7V/arcgis/rest/services/Current_Healthcare_Facility_Listing/FeatureServer/0?f=json
HTTP 200 bytes=13813
name: Current_Healthcare_Facility_Listing | geomType: esriGeometryPoint | maxRec: 1000
objectIdField: ObjectId | objectIdFieldName: None
sr: {'wkid': 102100, 'latestWkid': 3857}
fieldCount: 19
   OSHPD_ID esriFieldTypeInteger | OSHPD_ID
   PERM_ID esriFieldTypeInteger | PERM_ID
   FACILITY_NAME esriFieldTypeString | FACILITY_NAME
   LICENSE_NUM esriFieldTypeString | LICENSE_NUM
   FACILITY_LEVEL_DESC esriFieldTypeString | FACILITY_LEVEL_DESC
   DBA_ADDRESS1 esriFieldTypeString | DBA_ADDRESS1
   DBA_CITY esriFieldTypeString | DBA_CITY
   DBA_ZIP_CODE esriFieldTypeString | DBA_ZIP_CODE
   COUNTY_CODE esriFieldTypeInteger | COUNTY_CODE
   COUNTY_NAME esriFieldTypeString | COUNTY_NAME
   ER_SERVICE_LEVEL_DESC esriFieldTypeString | ER_SERVICE_LEVEL_DESC
   TOTAL_NUMBER_BEDS esriFieldTypeInteger | TOTAL_NUMBER_BEDS
   FACILITY_STATUS_DESC esriFieldTypeString | FACILITY_STATUS_DESC
   FACILITY_STATUS_DATE esriFieldTypeString | FACILITY_STATUS_DATE
   LICENSE_TYPE_DESC esriFieldTypeString | LICENSE_TYPE_DESC
   LICENSE_CATEGORY_DESC esriFieldTypeString | LICENSE_CATEGORY_DESC
   LATITUDE esriFieldTypeDouble | LATITUDE
   LONGITUDE esriFieldTypeDouble | LONGITUDE
   ObjectId esriFieldTypeOID | ObjectId
```

**T1 — never assume the OID.** `objectIdFieldName` is `None`; the real OID is `ObjectId`, and it is only
knowable by filtering the field list on `esriFieldTypeOID`. This is the house pattern across this whole
substrate, and it has two sharper forms recorded in the shared record: **two layers carry a non-OID column
literally named `OBJECTID` beside their real `FID` OID**, and one layer carries **two** `esriFieldTypeOID`
fields, of which the `/query` response names the *second*. The guard used at build time:

```js
export function oidFieldOf(meta) {
  if (meta?.objectIdFieldName) return meta.objectIdFieldName;   // absent on every layer here
  const typed = (meta?.fields ?? []).filter((f) => f.type === "esriFieldTypeOID");
  if (typed.length === 1) return typed[0].name;
  if (typed.length > 1) return null;   // read objectIdFieldName from a returnIdsOnly response
  return null;                          // bind read-only
}
```

**T2 / T3 / T4 — counts, paging and the county-name form.** Reproduced from the shared California health
record, whose block for this layer is written to be copy-pastable and which this recipe re-read on
2026-08-25 with identical results:

```
### PROBE  HCAI Current_Healthcare_Facility_Listing
-- 1. IDENTITY -------------------------------------------------
  objectIdFieldName=None   esriFieldTypeOID=['ObjectId']   maxRecordCount=1000   sr=102100 (request outSR=4326)
-- 2. COUNT ----------------------------------------------------
  where 1=1                                            -> {"count": 10961}
  where FACILITY_STATUS_DESC='Open'                    -> {"count": 10946}
  where LICENSE_CATEGORY_DESC='General Acute Care Hospital' -> {"count": 458}
  where LATITUDE IS NULL                               -> {"count": 0}
  where COUNTY_NAME='Trinity'                          -> {"count": 2}      <- BARE county name
  where COUNTY_NAME='Trinity County'                   -> {"count": 0}      <- the tract layers' form matches NOTHING
-- 3. REAL PAGE SIZE -------------------------------------------
  returnIdsOnly resultRecordCount=5000 -> 5000 ids, exceededTransferLimit=True
  FEATURES      resultRecordCount=5000 -> 1000 features, exceededTransferLimit=True   <- page on THIS one
-- 5. VALUE SHAPE ----------------------------------------------
  FACILITY_LEVEL_DESC  18 distinct (Community Clinic, Free Clinic, Chronic Dialysis Clinic,
                       Psychiatric Health Facility, Alternative Birthing Center, Surgical Clinic,
                       Skilled Nursing Facility, ...)
  ER_SERVICE_LEVEL_DESC 5 distinct (Emergency - Basic | Comprehensive | Standby | None | Not Applicable)
-- 7. CORS -----------------------------------------------------
  GET Origin: http://localhost:8060 -> HTTP 200  Access-Control-Allow-Origin: '*'
  OPTIONS preflight -> HTTP 200  ACAO: '*'
```

**The capability schedule itself, paged in full (11 pages of 1,000) and counted:**

```
### PROBE  HCAI capability schedule (10,961 rows, paged 2026-08-25)
ER_SERVICE_LEVEL_DESC:
   'Not Applicable'              10503
   'Emergency - Basic'             295
   'None'                          123
   'Emergency - Standby'            31
   'Emergency - Comprehensive'       9
LICENSE_CATEGORY_DESC (top 12 of 18):
   Home Health Agency                               4333
   Hospice                                          2706
   Community Clinic                                 1251
   Skilled Nursing Facility                         1078
   Chronic Dialysis Clinic                           642
   General Acute Care Hospital                       458
   Congregate Living Health Facility                 267
   Free Clinic                                        48
   Acute Psychiatric Hospital                         42
   Psychiatric Health Facility                        37
   Surgical Clinic                                    35
   Psychology Clinic                                  16
TOTAL_NUMBER_BEDS: null 9052 | zero 0 | >0 1909 | max 1500
General Acute Care Hospital rows: 458
   of those TOTAL_NUMBER_BEDS null/0: 2
   ER level distribution: [('Emergency - Basic', 295), ('None', 123), ('Emergency - Standby', 31), ('Emergency - Comprehensive', 9)]
FACILITY_STATUS_DESC: [('Open', 10946), ('Suspense', 14), ('Closed', 1)]
```

**T13 — capability is a hospital-only attribute, and the app must say so.** `ER_SERVICE_LEVEL_DESC` reads
`Not Applicable` on **10,503 of 10,961** rows and `TOTAL_NUMBER_BEDS` is null on **9,052**. A dialysis
clinic has no emergency level and no beds; rendering either as `0` would state that it has none, which is
a different claim. The ledger prints *not applicable to this facility type*. Note also that the four
emergency levels are the licensing schedule's own ordered vocabulary — **nine comprehensive emergency
departments exist in the whole state**, beside 295 basic and 31 standby — which is why "licensed to do" is
a level on a schedule here rather than an adjective.

**T22 — the facility name is not a key.**

```
### PROBE  FACILITY_NAME uniqueness across the 458 acute hospitals
  distinct names: 454 of 458
  names shared by more than one facility: 4
    STANFORD HEALTH CARE TRI-VALLEY                         x2
    PROVIDENCE ST. JOSEPH HOSPITAL                          x2
    UCI HEALTH-FOUNTAIN VALLEY                              x2
    STANFORD HEALTH CARE                                    x2
  apostrophes in names (SQL-quoting hazard): 17
  example: ["UCSF BENIOFF CHILDREN'S HOSPITAL OAKLAND", "CHILDREN'S HOSPITAL OF LOS ANGELES", "SAINT JOHN'S HEALTH CENTER"]

### PROBE  a key that is actually unique
NAME + CITY              distinct 456 of 458, collisions 2 ['UCI HEALTH-FOUNTAIN VALLEY - FOUNTAIN VALLEY', 'STANFORD HEALTH CARE - PALO ALTO']
NAME + CITY + OSHPD_ID   distinct 458 of 458, collisions 0 []
```

The app therefore keys the chooser on a built **`LEDGER_KEY = "<FACILITY_NAME> - <DBA_CITY> (<OSHPD_ID>)"`**,
unique on all 458. (The `filter`/`categorySelect` dispatchers escape `'` to `''` before building the
`definitionExpression`, so the seventeen apostrophes are safe — but only because the key is built from a
field the engine escapes, not concatenated by hand into SQL.)

### 4.2 The 2021 fossil, and what may be taken from it

```
### PROBE  HCAI CDPH_healthcare_facility_locations
  where 1=1                              -> {"count": 11309}
  where BIRTHING_FACILITY_FLAG='YES'     -> {"count": 257}
  where TRAUMA_CTR IS NOT NULL           -> {"count": 77}
  where CRITICAL_ACCESS_HOSPITAL IS NOT NULL -> {"count": 34}
  distinct BIRTHING_FACILITY_FLAG        -> [null, "YES"]
  max(LICENSE_EXPIRATION_DATE)           -> 1636934400000 = 2021-11-15    <- the newest licence in the layer
  objectIdFieldName=None  esriFieldTypeOID=['ObjectId']  maxRecordCount=2000
  fieldCount: 41
  ['FACID','NPI','FACNAME','FAC_TYPE_CODE','FAC_FDR','LTC','CAPACITY','ADDRESS','CITY','ZIP','ZIP9',
   'FACADMIN','CONTACT_EMAIL','CONTACT_FAX','CONTACT_PHONE_NUMBER','COUNTY_CODE','COUNTY_NAME',
   'DISTRICT_NUMBER','DISTRICT_NAME','ISFACMAIN','LICENSE_NUMBER','BUSINESS_NAME','INITIAL_LICENSE_DATE',
   'LICENSE_EFFECTIVE_DATE','LICENSE_EXPIRATION_DATE','ENTITY_TYPE_DESCRIPTION','LATITUDE','LONGITUDE',
   'LOCATION','OSHPD_ID','STREETNUM','STREETNAME','CCLHO_CODE','CCLHO_NAME','FIPS_COUNTY_CODE',
   'BIRTHING_FACILITY_FLAG','TRAUMA_PED_CTR','TRAUMA_CTR','TYPE_OF_CARE','CRITICAL_ACCESS_HOSPITAL','ObjectId']

### PROBE  the NPI -> OSHPD_ID crosswalk this layer supplies
  count NPI not null: {'count': 7083}
  count NPI null:     {'count': 4226}
  paged rows: 7083
  distinct NPI with an OSHPD_ID: 5092
  rows with NPI but NO OSHPD_ID: 1950
  NPIs mapping to >1 OSHPD_ID: 30
```

**T5 — the maternity trap, and the rule that follows.** The newest licence expiry in this layer is
**2021-11-15**. Its `BIRTHING_FACILITY_FLAG` is the only mapped birthing indicator in open California data
and it is a **2021 facility-level licence snapshot, not a service-line status**. This application **never
renders it**, in any form. What it does take is `NPI` (the bridge to the federal filings), `TRAUMA_CTR` and
`CRITICAL_ACCESS_HOSPITAL` — shown for identification only, with their 2021 vintage printed beside them.

### 4.3 The CCN crosswalk — and the trap that decides whether this application works

```
### PROBE  https://data.cms.gov/data-api/v1/dataset/f6f6505c-e8b0-4d57-b258-e2b94133aaf2/data?size=1
HTTP 200 bytes=1225
keys: ['ENROLLMENT ID', 'ENROLLMENT STATE', 'PROVIDER TYPE CODE', 'PROVIDER TYPE TEXT', 'NPI',
 'MULTIPLE NPI FLAG', 'CCN', 'ASSOCIATE ID', 'ORGANIZATION NAME', 'DOING BUSINESS AS NAME',
 'INCORPORATION DATE', 'INCORPORATION STATE', 'ORGANIZATION TYPE STRUCTURE', 'ORGANIZATION OTHER TYPE TEXT',
 'PROPRIETARY NONPROFIT', 'ADDRESS LINE 1', 'ADDRESS LINE 2', 'CITY', 'STATE', 'ZIP CODE',
 'PRACTICE LOCATION TYPE', 'LOCATION OTHER TYPE TEXT', 'SUBGROUP - GENERAL', 'SUBGROUP - ACUTE CARE', ... ]
{"found_rows":9161,"total_rows":9161}

### PROBE  ...&filter[a][path]=STATE&filter[a][operator]==&filter[a][value]=CA
CA Hospital Enrollments rows: 553
distinct non-blank CCN: 553
rows with blank CCN: 0
distinct NPI: 523
rows with blank NPI: 0
MULTIPLE NPI FLAG=Y: 39
PRACTICE LOCATION TYPE: [('MAIN/PRIMARY HOSPITAL LOCATION', 257), ('OTHER HOSPITAL PRACTICE LOCATION', 143),
                         ('HOSPITAL PSYCHIATRIC UNIT', 54), ('HOSPITAL REHABILITATION UNIT', 54),
                         ('HOSPITAL SWING-BED UNIT', 25), ('', 20)]
```

**T8 — the CCN is stored without its leading zero here, and zero-padded in the origin file.**

```
### PROBE  is CCN 050002 in this file?
CCN 050002 rows: 0
ENROLLMENT STATE=CA rows: 552     of those, STATE=CA: 552
CCN lengths among CA rows: Counter({5: 399, 6: 152, 7: 1})
sample CCNs: ['50128','53300','50060','54078','52037','50056','54032','51320','54110','54104',
              '54087','50090','52032','50492','50295','50121','50283','50320','50441','50022']
sample 050-prefixed: []
```

`050002` is absent because the file spells it `50002`. **399 of 552** California rows are five characters
long; the 152 six-character rows are the alphabetic classes (`05S…`, `05T…`, `05Z…`) that happen to be six
wide already. The consequence, measured end to end in §4.4, is that a naive equality join finds **13 of
442** facilities and a zero-padded one finds **287** — and the naive result looks exactly like sparse
federal coverage rather than like a bug.

**T9 — one NPI, several CCNs.** 553 California CCNs resolve to **523** NPIs: a hospital with a psychiatric
unit and a rehabilitation unit files three CCNs under one NPI. A facility's ledger therefore aggregates
**all** the CCNs that resolve to it, and the identity band prints the list — **86 of the 348 matched
hospitals carry more than one**.

### 4.4 The join, measured end to end

```
### PROBE  THE CHAIN, naive equality on CCN
CA providers with >=1 measured origin cell: 442
  step 1  CCN found in CMS Hospital Enrollments: 86
  step 2  its NPI carries an OSHPD_ID in the CDPH layer: 13
  step 3  that OSHPD_ID is present in the HCAI spine: 13
END-TO-END: 13 of 442 (2.9%)

### PROBE  THE CHAIN, with the CCN zero-padded to six characters on both sides
CA providers with >=1 measured origin cell: 442
  step 1  CCN found in CMS Hospital Enrollments (zero-padded): 437
  step 2  its NPI carries an OSHPD_ID in the CDPH layer: 290
  step 3  that OSHPD_ID is present in the HCAI spine: 287
END-TO-END: 287 of 442 (64.9%)
lost at 1: 5   lost at 2: 147   lost at 3: 3
```

**T10 — a second, independent route, and what the two disagree about.** 147 facilities are lost at step 2
because the CDPH layer's NPI coverage is partial. A second route — **exact five-digit ZIP plus exact
normalised facility name**, matched against either the enrolment record's legal name or its
doing-business-as name — recovers most of them, and running both makes the result checkable:

```
### PROBE  TWO INDEPENDENT ROUTES, and their agreement
resolved by NPI chain      : 290
resolved by ZIP5+name      : 335
resolved by both           : 235
  of those, the two routes agree on at least one OSHPD_ID: 232 (98.7%)
  DISAGREE outright: 3
resolved by either         : 390 of 442 = 88.2%
UNRESOLVED                 : 52
providers resolving to MORE THAN ONE OSHPD_ID: 5
```

**The rule the build follows, and the app prints.** The two routes agree on **232 of 235** facilities where
both fire. The **3 disagreements** and the **5 one-to-many resolutions** are **never silently arbitrated** —
they are flagged in a `MATCH_ROUTE` field the identity band shows (`npi` · `name+zip` · `both, agree` ·
`both, DISAGREE — verify` · `one CCN, several facilities — verify`), so a reviewer can see which of this
app's records rest on a fuzzy match. The **52 unresolved** providers keep their origin data and simply
never appear, because there is no mapped California facility to attach them to; the chooser's footer states
the count.

### 4.5 The utilisation lane — the Medicare cost report

```
### PROBE  https://data.cms.gov/data-api/v1/dataset/44060663-47d8-4ced-a115-b53b4c270acb/data?size=1
HTTP 200 bytes=4254    fieldCount: 117
   rpt_rec_num = '747534'
   Provider CCN = '110130'
   Hospital Name = 'IRWIN COUNTY HOSPITAL'
   State Code = 'GA'
   Zip Code = '31774'
   CCN Facility Type = 'STH'
   Fiscal Year Begin Date = '2022-12-01'
   Fiscal Year End Date = '2023-01-31'
   FTE - Employees on Payroll = '97.15'
   Total Days (V + XVIII + XIX + Unknown) = '286'
   Number of Beds = '34'
   Total Bed Days Available = '2108'
   Total Discharges (V + XVIII + XIX + Unknown) = '77'
   ... 117 fields in all; every value arrives as a STRING
{"found_rows":6103,"total_rows":6103}

### PROBE  ...&filter[a][path]=State Code&filter[a][operator]==&filter[a][value]=CA
CA cost-report rows: 407
distinct CCN: 405
CCNs filed MORE THAN ONCE in this file: 2 ['053045', '052043']
CCN Facility Type: [('STH', 280), ('PH', 41), ('CAH', 37), ('LTCH', 21), ('RH', 15), ('CH', 10), ('RNMHC', 3)]
blank Total Bed Days Available: 9   blank Total Days: 9
fiscal period length days: min 37  max 397  median 365
periods shorter than 360 days: 12 of 407
rows with a computable occupancy: 398
occupancy min 0.001  median 0.608  max 1.193
occupancy > 1.0 (impossible on its face): 3
```

**T11 — the filed period is not a year, so the denominator is not `beds × 365`.** The very first row in the
national file is the demonstration: `2022-12-01 → 2023-01-31`, 62 days, 34 beds, `Total Bed Days
Available = 2108` — which is exactly `34 × 62`. California periods run **37 to 397 days** and twelve are
shorter than 360. Occupancy is therefore **always** `Total Days ÷ Total Bed Days Available`.

**T12 — three published impossibilities, and none of them is repaired.** Two CCNs file **twice** in one
release (the app sums nothing across filings; it takes the **latest fiscal year end** and prints the
period). Nine rows carry a **blank** bed-days figure and render *not reported*, never `0`. Three filings
report **more patient days than bed-days available** — a maximum of **1.193** — and are shown **as filed**
with a flag, because clamping a publisher's number to 100 % is editing the record.

### 4.6 The origin lane — the Hospital Service Area file and its disclosure floor

```
### PROBE  https://data.cms.gov/data.json  -> the Hospital Service Area record
title: Hospital Service Area
identifier: https://data.cms.gov/data-api/v1/dataset/8708ca8b-8636-44ed-8303-724cbfaf78ad/data-viewer
modified: 2026-07-06     temporal: 2015-01-01/2025-12-31     accrualPeriodicity: R/P1Y
license: https://www.usa.gov/government-works
publisher: Centers for Medicare & Medicaid Services
description: "The Hospital Service Area data is a summary of calendar year Medicare inpatient hospital
  fee-for-service and Medicare Advantage claims data. It contains number of discharges, total days of care,
  and total charges summarized by hospital provider number and the ZIP code of the Medicare beneficiary."
distributions:
  API https://data.cms.gov/data-api/v1/dataset/8708ca8b-8636-44ed-8303-724cbfaf78ad/data          (2025)
  CSV https://data.cms.gov/sites/default/files/2026-06/.../Hospital_Service_Area_2025.csv
  API https://data.cms.gov/data-api/v1/dataset/b53af434-fbf7-44f1-898d-da73c45a767e/data          (2024)
  API https://data.cms.gov/data-api/v1/dataset/22e11819-48e8-44a8-a036-fd6351f4173a/data          (2023)

### PROBE  .../data?size=2
HTTP 200 bytes=249
[
  { "MEDICARE_PROV_NUM": "01M307", "ZIP_CD_OF_RESIDENCE": "01730",
    "TOTAL_DAYS_OF_CARE": "*", "TOTAL_CHARGES": "*", "TOTAL_CASES": "*" },
  { "MEDICARE_PROV_NUM": "01M307", "ZIP_CD_OF_RESIDENCE": "30240",
    "TOTAL_DAYS_OF_CARE": "*", "TOTAL_CHARGES": "*", "TOTAL_CASES": "*" }
]

### PROBE  .../data/stats
{"found_rows":1175708,"total_rows":1175708}

### PROBE  .../data/stats  filter MEDICARE_PROV_NUM STARTS_WITH 05
{"found_rows":110295,"total_rows":1175708}

### PROBE  .../data/stats  filter STARTS_WITH 05  AND  TOTAL_CASES <> '*'
{"found_rows":13415,"total_rows":1175708}

### PROBE  .../data/stats  filter STARTS_WITH 05  AND  ZIP_CD_OF_RESIDENCE = ''
{"found_rows":156,"total_rows":1175708}

### PROBE  .../data?filter[a][value]=050&operator=STARTS_WITH&size=5
[{"MEDICARE_PROV_NUM":"050002","ZIP_CD_OF_RESIDENCE":"",     "TOTAL_DAYS_OF_CARE":"*","TOTAL_CHARGES":"*","TOTAL_CASES":"*"},
 {"MEDICARE_PROV_NUM":"050002","ZIP_CD_OF_RESIDENCE":"04631","TOTAL_DAYS_OF_CARE":"*","TOTAL_CHARGES":"*","TOTAL_CASES":"*"},
 {"MEDICARE_PROV_NUM":"050002","ZIP_CD_OF_RESIDENCE":"10708","TOTAL_DAYS_OF_CARE":"*","TOTAL_CHARGES":"*","TOTAL_CASES":"*"},
 {"MEDICARE_PROV_NUM":"050002","ZIP_CD_OF_RESIDENCE":"30519","TOTAL_DAYS_OF_CARE":"*","TOTAL_CHARGES":"*","TOTAL_CASES":"*"},
 {"MEDICARE_PROV_NUM":"050002","ZIP_CD_OF_RESIDENCE":"30736","TOTAL_DAYS_OF_CARE":"*","TOTAL_CHARGES":"*","TOTAL_CASES":"*"}]
```

**T6 — suppression is a literal `"*"` in a string column, and it is the majority of the file.** Of
**110,295** California cells, **13,415** carry a number and **96,880 (87.8 %)** are withheld. The
encoding matters more than the proportion: `"*"` is neither null nor zero, so `int()` throws, `float()`
throws, and any pipeline with a `try/except: 0` around the cast **publishes a suppressed cell as a zero** —
which states that no patients came from that place. Every cell in this application therefore carries an
explicit **`CELL_STATE`** of `measured` or `suppressed`, and the word `suppressed` reaches the screen, the
popup and the CSV.

**T7 — the empty ZIP is a real bucket.** 156 California rows carry `ZIP_CD_OF_RESIDENCE = ""`. They are
counted as *origin not recorded* and reported; they are never dropped and never merged into a neighbour.

**The CMS documentation itself could not be fetched to confirm the "fewer than 11" threshold in the
publisher's own words** — the dataset landing page returns a 2,974-byte application shell to a scripted
request and `.../data-api/v1/dataset/<id>` (without `/data`) answers `404 {"errors":[{"title":"Request not
found"}]}`. The **behaviour** above is measured; the threshold is stated in the recipe as *"11 or fewer
cases"* on the strength of CMS's long-standing cell-suppression policy, and the app's own wording on
screen is the safer *"withheld by the publisher as a small cell"*, which is true regardless of the exact
integer.

### 4.7 The cell geometry — TIGERweb ZCTAs, and a WAF that answers with HTTP 200

```
### PROBE  https://tigerweb.geo.census.gov/arcgis/rest/services/TIGERweb/tigerWMS_ACS2023/MapServer/2?f=json
HTTP 200 bytes=5352
name: 2020 Census ZIP Code Tabulation Areas
desc: ZIP Code Tabulation Areas; 2020 Census - January 1, 2020 vintage
objectIdField: None | maxRecordCount: 100000
OID typed fields: ['OBJECTID']
fields: ['OID','ZCTA5','GEOID','BASENAME','LSADC','NAME','MTFCC','ZCTA5CC','FUNCSTAT','AREALAND',
         'AREAWATER','STGEOMETRY','CENTLAT','CENTLON','INTPTLAT','INTPTLON','OBJECTID']

### PROBE  .../query?where=GEOID >= '90001' AND GEOID <= '96162'&returnCountOnly=true
{"count":1802}

### PROBE  .../query  returnGeometry=true  f=geojson  -- WITHOUT geometryPrecision
resultRecordCount=200   -> HTTP 200,    949658 bytes, parses, features=200
resultRecordCount=500   -> HTTP 200,       189 bytes, PARSE FAIL
     starts: <html><head><title>Request Rejected</title></head><body>The requested URL was re
resultRecordCount=1000  -> HTTP 200,       189 bytes, PARSE FAIL   (same HTML)
resultRecordCount=2000  -> HTTP 200,       189 bytes, PARSE FAIL   (same HTML)

### PROBE  .../query  returnGeometry=true  f=geojson  geometryPrecision=5
resultRecordCount=500   -> HTTP 200,  19243361 bytes, parses, features=500   (123 s)
resultRecordCount=200   -> HTTP 200,    510375 bytes, parses, features=200
```

**T16 — the failure has no error signal at all.** The rejection is **HTTP 200**, 189 bytes, `text/html`,
with no ArcGIS error envelope; `json.loads` throws and the failure reads as a server fault or a network
blip. `geometryPrecision=5` — about a metre, far finer than a ZCTA boundary means — is the fix. **Parse
before you trust the status, and send `geometryPrecision` on every bulk polygon pull.**

**T17 — no state field, so the state subset is a string range on `GEOID`**, `'90001' … '96162'` → 1,802.
`LIKE '9%'` would pull in Oregon, Washington, Hawaii and the military prefixes.

**The per-facility pull the app actually makes** — only the chosen facility's origin cells, batched by URL
length:

```
### PROBE  .../query?where=GEOID IN ('90046','90035', ... 60 ZIPs)&geometryPrecision=5&f=geojson
URL length: 1043
HTTP 200  bytes=548355  features=60  time=5.7s
asked 60 ZIPs, got 60 ZCTAs -> 0 had no ZCTA
```

**T18 — a seventh of the origin cells cannot be drawn on a California map, and they carry 1.3 % of the
volume.**

```
### PROBE  ZIP -> ZCTA resolution across the measured California origin set
CA ZCTA GEOIDs pulled: 1802
distinct origin ZIPs in the CA measured set: 1801
  resolving to a CALIFORNIA ZCTA: 1487
  not a CA ZCTA (out-of-state or non-areal ZIP): 314
  measured cases from a CA ZCTA: 1228504 of 1244472 (98.7%)
  examples not matched: ['', '07042', '29585', '30331', '37212', '64123', '85019', '85364', '86426',
                         '89123', '89141', '89448', '89449', '89450', '89451']
```

Those 314 are out-of-state ZIPs (Nevada border communities dominate — `894xx` is Lake Tahoe) plus the
empty-string bucket. They are **counted and reported as off-map**, per facility, in `ORG_OFFMAP`; they are
never dropped, and the ledger's caption says what they are.

### 4.8 The catchment population denominator — verified ABSENT, three ways

*This is the lane the design lost, and the probes are recorded in full because an absent lane is only
honest if it is checkable.*

```
### PROBE  Census 2020 Centers of Population — is there a ZCTA series?
https://www2.census.gov/geo/docs/reference/cenpop2020/tract/   -> HTTP 200
https://www2.census.gov/geo/docs/reference/cenpop2020/county/  -> HTTP 200
https://www2.census.gov/geo/docs/reference/cenpop2020/blkgrp/  -> HTTP 200
https://www2.census.gov/geo/docs/reference/cenpop2020/zcta/    -> HTTP 404
https://www2.census.gov/geo/docs/reference/cenpop2020/zip/     -> HTTP 404
directory listing of /cenpop2020/ : CenPop2020_Mean_ST.txt, CenPop2020_Mean_US.txt,
                                    CenPop2020_Median_US.txt, blkgrp/, county/, tract/
```

```
### PROBE  Census API, no key
https://api.census.gov/data/2020/dec/dhc?get=NAME,P1_001N&for=zip%20code%20tabulation%20area:*
   -> HTTP 302   bytes=0
   -> following the redirect: HTTP 200  bytes=8531  final=https://api.census.gov/data/missing_key.html
      <html ...><head><title>Missing Key</title>
https://api.census.gov/data/2023/acs/acs5?get=NAME,B01003_001E&for=zip%20code%20tabulation%20area:*
   -> HTTP 302   bytes=0   (same gate)
```

```
### PROBE  the one republished California ZIP-area population layer
https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/CA_ZCTA_2020/FeatureServer/0
   count 1802 | fields: FID, ZCTA5CE20, GEOID20, CLASSFP20, MTFCC20, FUNCSTAT20, ALAND20, AWATER20,
                        INTPTLAT20, INTPTLON20, Shape__Area, Shape__Length      <- NO population field

https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/CA_Social_Vulnerability_by_ZCTA_FIXED/FeatureServer/0
   serviceDescription: "Social Vulnerability Index Data by Zip Code Tabulation Area. For use in the
                        State Hazard Mitigation Plan (SHMP) Data Exploration Tool."
   description: ''     copyrightText: ''        count: 1721        (of 1,802 California ZCTAs)
   outStatistics: {'pop_sum': 39771612, 'tot_sum': 38917074, 'n': 1721}
      -> two population fields on one row, disagreeing by 854,538
   L0CA_Zip_Codes3_POPULATION       IS NULL -> {'count': 52}
   L0CA_Zip_Codes3_Total_Populatio  IS NULL -> {'count': 62}      <- the field NAME is truncated
   PctHHNoVehicle_Num               IS NULL -> {'count': 62}
   SVI_Num1                         IS NULL -> {'count': 172}
   sample ZIP 90048: POPULATION 23309 | Total_Populatio 22860 | PctHHNoVehicle 7.14 | PctOver65 20.6
```

**T19 — the lane renders EMPTY, and the reasons are three different kinds of failure.** The Census
publishes population-weighted centres for four geographies and **not for ZCTAs**. The Census API is
**key-gated**, and the gate is worse than a 403: an unauthenticated request answers **302 with zero bytes**
and resolves to an **HTTP 200 HTML page**, so a pipeline that follows redirects and checks only the status
records a success and writes an HTML document where a table should be. And the one layer that does carry a
ZIP-area population **disagrees with itself by 854,538 people across two of its own fields**, covers
1,721 of 1,802 areas, is published for a hazard-mitigation exercise, and carries neither a vintage nor an
attribution — while also, incidentally, carrying the vehicle-availability variable this category asks for,
on the same disqualified footing.

**Therefore `kpi-density` renders the literal string `no estimate`, with the citation beside it. It is
never `0`, never blank, and never modelled.** A customer with a Census API key, or with its own population
table behind its perimeter, can fill it without changing the app's shape — the origin cell is already the
right unit.

### 4.9 California's own two series — verified BLOCKED, and the block is geographic

```
### PROBE  the three California hosts that publish the ideal spine
https://data.chhs.ca.gov/api/3/action/package_search?q=utilization&rows=3
   -> HTTP 403  bytes=17  content-type: text/plain; charset=UTF-8
   -> body: error code: 1009
https://data.ca.gov/api/3/action/package_search?q=patient+origin&rows=3
   -> HTTP 403  bytes=17
   -> body: error code: 1009
https://hcai.ca.gov/
   -> HTTP 403  bytes=179  content-type: text/html

### PROBE  the same request with a full desktop browser user agent
curl -A "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko)
         Chrome/131.0.0.0 Safari/537.36"  https://data.chhs.ca.gov/api/3/action/package_search?...
   -> HTTP 403  bytes=17     (identical)
```

**T14 — Cloudflare `error code: 1009` is an "access denied by country/region" rule, not a bot challenge.**
A user agent does not help, a referer does not help, and no header will: the block is on where the request
comes from. California's own per-facility annual utilisation series and its patient-origin / market-share
pivot profile — the two files §1 identified and the ones a Californian analyst would reach for first — are
**not machine-bindable from this network**, and this recipe does not claim to bind what it has never seen
on the wire.

```
### PROBE  the federal catalogue, as a route to the same records
https://catalog.data.gov/api/3/action/package_search?q=hospital+annual+utilization&rows=5
   -> HTTP 404  bytes=36   {"detail":{},"message":"Not Found"}
https://catalog.data.gov/api/3/action/package_list        -> HTTP 404
https://catalog.data.gov/api/action/package_search?q=...  -> HTTP 404
https://catalog.data.gov/dataset?q=hospital+annual+utilization
   -> HTTP 301 -> https://catalog.data.gov/   (the search redirects to the site root)
```

**T15 — the federal open-data catalogue's CKAN API is gone as of this read**, and its dataset search
redirects to the home page. The route that did work is each publisher's **own** `data.json` —
`https://data.cms.gov/data.json`, 3,019,383 bytes, 159 datasets — which is how §4.6's record was obtained.
Record it: *when a catalogue disappears, go to the publisher's `data.json`, not to a mirror.*

### 4.10 The measurement — this application's own numbers, reproduced

**A · How much of California gets a ledger.**

```
### PROBE  FORWARD COVERAGE — what share of California's acute hospitals gets a full ledger
HCAI General Acute Care Hospital rows: 458
  with at least one CCN resolved:             348
  with a MEASURED origin distribution:        319
  with a cost-report utilisation filing:      334
  with BOTH (a complete two-sided ledger):    309 = 67.5% of the 458
  capability only (licence fields, no lanes): 114
  facilities carrying MORE THAN ONE CCN:       86
```

Four ledger states, and the chooser names each one rather than hiding the incomplete ones:
**complete 309** · **capability + activity, no origins 25** · **capability + origins, no activity 10** ·
**capability only 114**. 309 + 25 + 10 + 114 = 458.

**B · How big the shipped `origins` layer is, and how much of it is withheld.**

```
### PROBE  the origin cells belonging to a ledger facility
ledger facilities (GAC, both lanes): 309
origin cells belonging to a ledger facility: 95490
  measured: 12488   suppressed: 83002 (86.9%)
  cells whose ZIP resolves to a California ZCTA: 68406 (71.6%)
  OFF-MAP cells (out-of-state or non-areal ZIP): 27084
  MAPPABLE MEASURED cells (the polygons the app must ship): 11911
  MAPPABLE SUPPRESSED cells: 56495
  per facility, mappable measured cells:   min 1  median 28  max 312
  per facility, mappable suppressed cells: min 1  median 178  max 561
```

The shipped `origins` layer is **68,406 rows** — one per facility × mappable origin cell — and a reader
ever sees only the chosen facility's share of it: a **median of 206 polygons**, which is what
`store.setDefinition` fetches when the picker fires.

**C · Worked example 1 — a large urban hospital.**

```
### WORKED EXAMPLE 1
CCN 050625 -> OSHPD_ID ['106190555']
  HCAI: FACILITY_NAME 'CEDARS-SINAI MEDICAL CENTER' | COUNTY_NAME 'Los Angeles'
        TOTAL_NUMBER_BEDS 919 | ER_SERVICE_LEVEL_DESC 'Emergency - Basic'
        LICENSE_CATEGORY_DESC 'General Acute Care Hospital' | FACILITY_STATUS_DESC 'Open' | DBA_ZIP_CODE '90048'
  COST REPORT: 'CEDARS-SINAI MEDICAL CENTER'  FY 2023-07-01 -> 2024-06-30
        Number of Beds 908 | Total Bed Days Available 332335 | Total Days 303507
        Total Discharges 50304 | FTE - Employees on Payroll 17201
  occupancy = 303507 / 332335 = 91.3%

  Cedars-Sinai total origin cells in file: 1407
    measured: 319   suppressed: 1088   (77.3% suppressed)
    measured cases total: 20993
    top origin ZIPs: 90046:1070  90035:788  90210:762  90036:729  90048:626  90069:566  90019:538  90016:477

OUTBOUND SHARE, per ZIP, over the MEASURED denominator:
  ZIP 90046  cells  135 (measured  15, suppressed 120)  measured demand   1607  this facility  1070  held  66.6%  outbound  33.4%
  ZIP 90035  cells  104 (measured  11, suppressed  93)  measured demand   1309  this facility   788  held  60.2%  outbound  39.8%
  ZIP 90210  cells   77 (measured   9, suppressed  68)  measured demand   1064  this facility   762  held  71.6%  outbound  28.4%
  ZIP 90036  cells  101 (measured  11, suppressed  90)  measured demand   1047  this facility   729  held  69.6%  outbound  30.4%
  ZIP 90048  cells   87 (measured   9, suppressed  78)  measured demand    817  this facility   626  held  76.6%  outbound  23.4%
  ZIP 90069  cells   75 (measured   9, suppressed  66)  measured demand    731  this facility   566  held  77.4%  outbound  22.6%
  ZIP 90019  cells  150 (measured  19, suppressed 131)  measured demand   1612  this facility   538  held  33.4%  outbound  66.6%
  ZIP 90016  cells  134 (measured  23, suppressed 111)  measured demand   1652  this facility   477  held  28.9%  outbound  71.1%

FACILITY-LEVEL over these eight ZIPs: own 5556 / measured demand 9839 = 56.5% held, 43.5% went elsewhere
```

**This is the product, in one block.** 919 licensed beds against 908 reported — the licensed-versus-staffed
distinction the reporting law itself draws, arriving as two measured numbers rather than as a caveat. And
the two ZIPs at the bottom are the reading no incumbent screen produces: **90019 and 90016 are among this
hospital's largest origins and it holds barely a third of their measured demand**, while it holds
three-quarters of the ZIP it sits in. A facility drawing heavily from places where it is not the plurality
provider is in a different position from one that is, even at identical bed counts and occupancy.

**D · Worked example 2 — a critical-access hospital, where suppression dominates.**

```
### WORKED EXAMPLE 2
  HCAI: BANNER LASSEN MEDICAL CENTER | Lassen County | licensed beds 25 | ER 'Emergency - Basic' | OSHPD_ID 106184008
  CCN: 051320 | cost report FY 2023-01-01 -> 2023-12-31
  reported beds 25 | bed-days available 9125 | patient days 2958 | discharges 798
  occupancy = 32.4%
  origin cells: 28   measured: 2   suppressed: 26 (92.9%)
  measured cases: 209
    ZIP 96130  cells  65 (measured  7)  measured demand   552  this facility  186  held  33.7%  outbound  66.3%
    ZIP 96114  cells  19 (measured  2)  measured demand    92  this facility   23  held  25.0%  outbound  75.0%
```

**And this is why the suppression rule is a design requirement rather than a footnote.** Twenty-six of this
hospital's twenty-eight origin cells are withheld. An application that rendered a withheld cell as zero
would draw a rural hospital with almost no catchment; this one draws **two measured cells and twenty-six
dashed outlines**, and says so in the ledger, in the popup and in the CSV. The reading that survives is
still substantive — a 25-bed hospital at 32.4 % occupancy holding a third of its own town's measured
demand — and it is honest about how little of the picture is visible.

### 4.11 CORS and on-prem posture, probed with an `Origin` header

```
### PROBE  CORS, Origin: http://localhost:8060, 2026-08-25
  HOST                                              GET   ACAO
  services5.arcgis.com (HCAI)                       200   '*'
  data.cms.gov (data-api)                           200   'http://localhost:8060'
  tigerweb.geo.census.gov                           200   'http://localhost:8060'
  services.arcgis.com (Cal OES)                     200   '*'
  services.gis.ca.gov (CA geoportal)                200   'http://localhost:8060'   | OPTIONS 403
  data.chhs.ca.gov / data.ca.gov / hcai.ca.gov      403   — (error code: 1009)
```

**T21** `services.gis.ca.gov` answers the GET and **fails the preflight with 403**, so it serves simple
GETs only — a custom request header would break it. Moot for this build, which ingests the frame offline,
and recorded so a later recipe does not find it at runtime.

**The posture that matters for this category.** Every source above is fetched **once, at build time**, and
converted to EPSG:4326 GeoParquet. The deployed application makes **no runtime call to any of these hosts**,
needs no key, and reaches no router — which is why it can run inside a health organisation's perimeter
without a single outbound request, and why that claim is checkable rather than asserted.

---

## 5. Build steps

**Path: the React `<StrataApp config={AppLayout}>` path** — `@strata/core-map` registry widgets, a shared
`store`, declarative `connections`. Not the vanilla house pattern: this application's entire behaviour is
`DataSource` linking (eighteen widgets moving off two shared sources) plus the trigger→action matrix, and
both are the React path's own machinery.

**No seed is recorded, because nothing is generated.** Every value in the app is a published figure or is
arithmetic over published figures, and §4.10 is the assertion set the build must reproduce exactly.

1. **Ingest the spine.** Page `Current_Healthcare_Facility_Listing/FeatureServer/0` with
   `resultOffset` on the **feature** channel at 1,000 per page (T2), `outSR=4326`, deriving the OID from
   `esriFieldTypeOID` (T1). Assert **10,961** rows and **458** with
   `LICENSE_CATEGORY_DESC = 'General Acute Care Hospital'`. Keep the 458 as `facilities`, and publish the
   identical rows a second time as `hospitals_context` (§2.3 — one filter source per layer).
   Normalise `COUNTY_NAME` on both sides of every future join (T4).
2. **Build `LEDGER_KEY`** = `"<FACILITY_NAME> - <DBA_CITY> (<OSHPD_ID>)"` and **assert 458 distinct
   values** (T22). Fail the build if not — the chooser's whole gesture keys on it.
3. **Render capability honestly.** Carry `LICENSE_CATEGORY_DESC`, `FACILITY_LEVEL_DESC`,
   `ER_SERVICE_LEVEL_DESC`, `LICENSE_TYPE_DESC`, `FACILITY_STATUS_DESC`, `TOTAL_NUMBER_BEDS`. Where a value
   is `Not Applicable` or null, write the string **`not applicable to this facility type`** into the
   display field rather than leaving a blank a reader will take for zero (T13).
4. **Ingest the identification enrichment.** From `CDPH_healthcare_facility_locations`, take `NPI`,
   `TRAUMA_CTR`, `CRITICAL_ACCESS_HOSPITAL`, keyed on `OSHPD_ID`, and stamp every one of those three
   columns with the vintage **2021**. **Do not ingest `BIRTHING_FACILITY_FLAG` at all** (T5) — an
   un-ingested field cannot be rendered by accident.
5. **Ingest the CCN crosswalk** from CMS Hospital Enrollments, `filter[a][path]=STATE`, value `CA`
   (553 rows). **Zero-pad every CCN to six characters on both sides before comparing (T8)** — this single
   line moves the join from 13 facilities to 287 — and remember the field names contain spaces.
6. **Resolve CCN → OSHPD_ID by two independent routes and record which fired.** Route A: `CCN → NPI →`
   the CDPH `NPI → OSHPD_ID` map. Route B: exact five-digit ZIP **plus** exact normalised name, against
   both `ORGANIZATION NAME` and `DOING BUSINESS AS NAME`. Assert the §4.4 numbers reproduce — **290 · 335 ·
   390 of 442, 232 of 235 agreeing, 3 disagreeing, 5 one-to-many**. Write `MATCH_ROUTE` and `CCN_LIST`
   onto `facilities`; a disagreement or a one-to-many is flagged for a reviewer (T10), **never arbitrated
   silently**.
7. **Ingest the utilisation lane** from the Hospital Provider Cost Report, `filter[a][path]=State Code`,
   value `CA` (407 rows). Cast every string. Where a CCN filed twice, take the **latest
   `Fiscal Year End Date`** and record `CR_FILINGS` (T12). Compute
   `OCCUPANCY_PCT = 100 × Total Days ÷ Total Bed Days Available` — **never `beds × 365`** (T11) — and
   `CR_FY_DAYS` from the two dates. A blank bed-days figure yields `OCCUPANCY_PCT = null` and the display
   string **`not reported`**, never `0` (T12). An occupancy above 100 is written **as filed** with
   `OCC_FLAG = 'as filed — exceeds bed-days available'`; assert **exactly 3** such rows in California.
8. **Ingest the origin lane** from the Hospital Service Area file, `MEDICARE_PROV_NUM STARTS_WITH '05'`,
   paged at 5,000 (23 pages, 110,295 rows). **Read `TOTAL_CASES` as a string first** and set
   `CELL_STATE = 'suppressed'` wherever it is `"*"` (T6) — assert **96,880** suppressed of 110,295 — and
   `'origin not recorded'` wherever `ZIP_CD_OF_RESIDENCE` is `""` (T7, 156 rows). **A numeric cast may
   never run before this classification**, and there is no `except: 0` anywhere in the loader.
9. **Compute the two shares, over a denominator that is explicitly a floor.** For each origin ZIP, the
   **measured demand** is the sum of `TOTAL_CASES` over *all* providers reporting that ZIP with
   `CELL_STATE='measured'` (national, not California-only — a border ZIP's patients leave the state).
   Then per cell: `HELD_PCT = 100 × CASES ÷ measured demand`, `OUT_PCT = 100 − HELD_PCT`, plus
   `ZIP_CELLS` and `ZIP_SUPPRESSED` so the row carries how much of its own denominator is withheld. Per
   facility, `HELD_PCT`/`OUTBOUND_PCT` are the volume-weighted roll-up across its measured cells. Assert
   the §4.10 C worked example reproduces to one decimal: **56.5 % / 43.5 %** across Cedars-Sinai's top
   eight ZIPs, and its per-ZIP rows exactly.
10. **Build the cell geometry.** Pull the 1,802 California ZCTAs from TIGERweb with
    **`geometryPrecision=5` on every request** (T16) and the `GEOID` string range (T17), then simplify to
    **0.001°** for display and record the tolerance in the layer's metadata. Join origin cells to ZCTAs on
    `ZIP = GEOID`; assert **1,487 of 1,801** distinct measured origin ZIPs match and the rest are written
    to `ORG_OFFMAP` per facility (T18) — **never dropped**.
11. **Publish `origins`** as one row per facility × mappable origin cell — **assert 68,406 rows** — with
    `LEDGER_KEY`, `OSHPD_ID`, `FACILITY_NAME`, `COUNTY_NAME`, `ER_SERVICE_LEVEL_DESC` and `LEDGER_STATE`
    **denormalised onto it**, because a `filter` action applies the trigger's own `where` to the target
    layer and a cross-layer key translation is not expressible in `connections` (§2.3).
12. **Write `LEDGER_STATE`** on both facility layers from what actually resolved — `complete` ·
    `capability + activity` · `capability + origins` · `capability only` — and assert
    **309 · 25 · 10 · 114 = 458** (§4.10 A). Fail the build on any other split.
13. **Author the symbology as genuine ESRI `drawingInfo`.** `origins` gets a `classBreaks` renderer on
    `CASES` with the four §2.4 fills at **alpha 40/255** and a solid hairline outline, plus a
    `uniqueValue` case for `CELL_STATE = 'suppressed'` with **no fill and a dashed `esriSLS` outline** —
    dashed outlines compile genuinely while a hatch fill would be flattened to solid (§2.4). `facilities`
    is an `esriSMSCircle` in `#B3261E` on a 2 px casing; `hospitals_context` is a small hollow circle.
    **Never `esriSMSPath`.**
14. **Author both popups as genuine ESRI `popupInfo`.** The **facility** popup prints the identity, the
    capability schedule with *licensed, not a service-line status*, the reporting period with its day
    count, the utilisation figures, the occupancy with its denominator spelled out, and the line
    *"A geographic screen, not a certification."* The **origin-cell** popup prints the ZIP, the cell state,
    the cases (or the word **`suppressed`**), the held and outbound shares **with the sentence that the
    denominator is measured demand only**, how many of that ZIP's cells are withheld, and *"ZIP Code
    Tabulation Area, 2020 Census — a ZCTA is not a USPS ZIP."*
15. **Author `layers.json`** with `facilities` carrying an **opening `definitionExpression`** of one
    facility, so the app opens on a filled ledger and a drawn catchment rather than on an empty frame —
    the ship checklist's "opens on a view where its own signature is visible", confirmed by screenshot.
    Basemap keyless VersaTiles Gray (`vt-gray`, a `VectorTileLayer` with its catalog `styleUrl`), EPSG:4326.
16. **Compose the `AppLayout`** exactly as §2.3, wire the nine `connections` of §2.5, apply the `ThemeSpec`
    of §2.4 with `theme-switch` `initial` matching `theme.mode`.
17. **Wire the export.** `@strata/export` `exportPDF` for the composed ledger sheet — it **must** carry the
    identity band, both columns, the three vintages, every suppression and off-map count, the
    `no estimate` density cell and the not-a-certification line — and `exportLayerData` CSV from the ZIP
    list, in which `CELL_STATE` is a column and a withheld row prints the word **`suppressed`**.
18. **Run the gate** — §6, then the suites, then a real browser drive.

---

## 6. Verify the app

Every check below is pass/fail with a number attached, so a reviewer never has to take a screenshot's word
for it.

**The record is visible and load-bearing**
1. On **first paint**, without scrolling and without opening anything, the ledger shows a named facility,
   its licensed beds, its reported beds, its occupancy, its measured cases, its suppressed-cell count and
   both shares — and the map shows a drawn catchment. An empty first screen is a fail.
2. Every number in the ledger has a **vintage within two lines of it**. Cover the captions and the app is
   broken by design.
3. The provenance footer names **three sources and three different years** and does not blend them.

**The signature loop**
4. Choosing a different facility in the chooser moves **all eighteen** bound widgets and redraws the
   catchment, in one gesture. If any number is stale by one selection, the `DataSource` binding is wrong.
5. Clicking a ZIP row flies the map to **that cell**, flashes it, and opens its popup; clicking the same
   row again **clears the highlight and closes the popup**. Nothing is left selected on the map with
   nothing selected in the list.
6. Clicking a **polygon** on the map fills the pinned detail with **no connection wired** — the shared
   source and the bus do it — and the release gesture works from that end too.
7. The scope builder narrows the chooser and the context markers **without changing the ledger**.
8. `?facility=…&scope=…` in the URL reproduces the reading exactly.

**The honesty surfaces — these are the checks that matter most in this category**
9. Pick **BANNER LASSEN MEDICAL CENTER**. The map draws **2 filled cells and 26 dashed, unfilled ones**;
   the ledger reads **2 measured / 26 suppressed**; the CSV export has **26 rows whose `CELL_STATE`
   column reads `suppressed`** and whose case column is empty rather than `0`. A `0` anywhere in that
   export is a disclosure defect and fails the build.
10. Pick **CEDARS-SINAI MEDICAL CENTER**. Occupancy reads **91.3 %**, licensed beds **919**, reported beds
    **908**, measured cases **20,993**, suppressed cells **1,088 of 1,407**, held **56.5 %**, outbound
    **43.5 %** — every figure matching §4.10 C.
11. The **beds per 10,000 of the observed catchment** cell reads the words **`no estimate`**, in the ledger
    **and** in the PDF. It is never `0`, never blank and never a computed number.
12. Pick a facility whose `LEDGER_STATE` is `capability only`. The activity and origin columns read
    **`not reported`** and **`no origin data published for this provider number`** — they are not hidden,
    and the chooser still lists the facility.
13. Pick a facility with `MATCH_ROUTE = 'both, DISAGREE — verify'`. The identity band says so on its face.
    There are **3** such facilities and **5** with a one-to-many resolution; all 8 are findable from the
    chooser.
14. Every filtered count keeps its denominator on screen: `28 of 206 cells measured`,
    `309 of 458 hospitals`, `+N more` on the chooser list.
15. Search the whole rendered DOM and the PDF for the words *drive time*, *minutes*, *isochrone* and
    *within N miles*. **Zero hits** — this app makes no travel claim.
16. Search the rendered DOM for a birthing or maternity indicator. **Zero hits** — the field is not
    ingested (§5 step 4).

**Chrome, theme and accessibility**
17. One control cluster on the map — the standard `@strata/map-controls` set (zoom in · zoom out · home |
    layers · basemap · legend · full screen) — one drawer at a time, resizable from its edge grip by pointer
    and keyboard (the library's 260–520 px range), and MapLibre's own zoom suppressed. The basemap drawer
    ticks the basemap actually in force. `Esc` closes one thing at a time: an open **popup** first, then an
    open drawer, then the app's own steps (menu → isolate → hidden classes → selection → home → scope).
18. Flipping to dark swaps the basemap to its pair; the authored basemap survives first paint; the
    `theme-switch` `initial` matches `theme.mode`.
19. Every informational text state measures **≥ 4.5:1 in both modes** (§2.4, recomputed by the suite, not
    eyeballed). Every legend swatch carries its 1 px ring.
20. In greyscale, the four measured classes remain distinguishable and **suppressed remains obviously
    different in kind** — unfilled and dashed, not a lighter shade.
21. Every panel resizes from the pointer **and** the keyboard, down to a floor at which its labels are
    still readable. **No `resizable:false` anywhere**, so there is nothing to justify.
22. At phone width the three-way row is a column, the ledger's grid is one column in capability-then-origins
    order, the chooser and ZIP list are closed panels, and the page does not scroll horizontally.

**Data honesty, asserted in a suite rather than observed**
23. The loader **fails the build** if any `CELL_STATE` is null, if any suppressed cell carries a numeric
    case count, or if the four `LEDGER_STATE` counts are not **309 / 25 / 10 / 114**.
24. The ZIP→ZCTA join is **asserted**, not assumed: 1,487 matches and 314 off-map, with the off-map cells
    present in `ORG_OFFMAP`. A silent join failure and a genuine data gap look identical on a map, so the
    suite must distinguish them.
25. The build re-fetches nothing at runtime. A run with the network disabled after ingest renders the
    complete application.

---

## 7. Harvest — gaps to carry into `strata/docs/troubleshooting.md`

1. **A `definitionExpression` is replaced, not stacked, and two filter sources on one layer silently
   overwrite each other.** `store.setDefinition(layerId, where)` assigns; the `filter` dispatcher calls it
   with whatever `whereFromTrigger` derived. Any design that wires two `categorySelect`/`filterChange`
   sources at the same layer loses the first clause on the second gesture, with no warning and a
   plausible-looking map. **Trap entry + the two workarounds** used here: give every layer exactly one
   filter source, and publish a second copy of a layer when two surfaces genuinely need independent
   filters. Candidate follow-up: a `filter` option to **compose** with the layer's existing expression.
2. **`viewInTable` on a `categorySelect` is a release, not a navigation.** The dispatcher re-emits the
   trigger payload as a `featureSelect`; a `categorySelect` payload carries no `oids`; an empty `oids` is
   documented as a **release**. So the natural wiring "click a category, show it in the table" silently
   clears the selection. Worth a named entry, because the connection *fires* — it just does the opposite
   of what it reads like.
3. **A `kpi`/`gauge` `stat` follows the filter, never the selection.** `getStatistics` computes over
   `getFilteredView()`; a `selectionChange` merely triggers a recompute of the same number. Designs that
   assume "click a row, the KPIs follow" are wrong, and the failure is invisible because the KPI does
   re-render. **Trap entry + the rule:** drive per-record numbers with a filter, and use selection only for
   map gestures.
4. **A "record header" is a missing primitive.** Several recipes now need a block that renders the *single
   row currently in force* as an identity band — name, ids, provenance. `text` is static, `feature-info`
   tracks a selection, `kpi` is numeric. Here it is met by a one-row `table`, which works and reads
   acceptably as a ledger header but is a workaround. **Harvest candidate:** a `record-header` widget bound
   to a source, rendering a field template of its filtered view's first row.
5. **A suppression sentinel inside a numeric column.** CMS encodes a withheld cell as the **string `"*"`**
   in a column that otherwise holds integers, and 87.8 % of the California rows carry it. This is the
   fourth distinct suppression encoding now recorded across the shared data record — `-999`, a null, an
   omitted row, and now `"*"`. Generalise it: **classify before you cast, and never wrap a cast in
   `except: 0`.** A recipe that writes zero for a suppressed cell has published a disclosure defect, not a
   rendering bug.
6. **An identifier that is stored zero-padded in one federal file and unpadded in another.** CMS's own
   Hospital Enrollments file spells a CCN `50002` while its own Hospital Service Area file spells it
   `050002`. The join fails at **2.9 %** instead of **64.9 %**, and the result looks like sparse coverage
   rather than a bug. Generalise: **assert a join rate against an expected floor**, and when a rate looks
   plausible-but-low, test the key's *width* before testing its *content*.
7. **A WAF that rejects with HTTP 200 and an HTML body.** TIGERweb answers a bulk geometry pull with
   `200`, 189 bytes, `<title>Request Rejected</title>`, no ArcGIS error envelope — and
   `geometryPrecision=5` is the fix. This is the second host family now recorded doing it. Generalise:
   **parse before you trust the status**, and send `geometryPrecision` on every bulk polygon pull.
8. **A key gate that answers 302-with-zero-bytes and resolves to HTTP 200 HTML.** `api.census.gov` without
   a key redirects to `missing_key.html`, which returns **200**. A pipeline that follows redirects and
   checks only the status writes an HTML page where a data table should be. Pairs with the existing
   blocked-source traps, and is nastier than any of them because it never fails.
9. **A country-level block that no header defeats.** Three California state hosts return HTTP 403 with a
   17-byte `error code: 1009` body — Cloudflare's *access denied by country/region* — identically to a
   plain client and a full browser user agent. This is categorically different from the bot challenges
   already recorded (which a UA or a referer defeats). **Trap entry: distinguish `1009` from a challenge,
   and stop retrying** — the correct response is to rebind onto another source and say so, which is what
   §3 did.
10. **A catalogue can disappear.** The federal open-data catalogue's CKAN API now returns 404 on every
    action and its dataset search 301s to the site root. The route that works is each publisher's own
    `data.json`. Worth one line in the source-finding how-to: **prefer the publisher's `data.json` to any
    mirror or aggregator.**
11. **Non-solid ESRI fill styles are flattened to solid, while dashed outlines compile.** Confirmed again
    here, and it decided this app's encoding: "withheld" is an **unfilled polygon with a dashed outline**
    rather than a hatch. Already a known gap; this is a second recipe reaching for the same missing
    `fill-pattern` path, which is worth recording as demand.
12. **A published figure that is impossible on its face, and the rule for it.** Three California cost-report
    filings report more patient days than bed-days available. The temptation is to clamp to 100 %. The rule
    this recipe adopts and would like written down: **render the publisher's number as filed, flag it, and
    never repair it** — a repaired number cannot be traced back to its source, which is the only thing that
    makes this class of application defensible.

---

## 8. Sources

**The rules and frameworks named in §1**
- California Health & Safety Code **§128735** (mandatory facility reporting; the statutory exemption of
  patient identifiers from public disclosure) and **§128740** (quarterly summary financial and utilisation
  data — licensed and staffed beds, discharges, inpatient days, outpatient visits, by payer).
- Title 22 CCR **§§70411, 70413, 70649** and the comprehensive level — the emergency-service licensing
  schedule whose four levels (*basic · comprehensive · standby · none*) are the capability column's
  published vocabulary; **§70217**, nurse-to-patient ratios, which is why a licensed bed is not a staffable
  bed.
- California Health & Safety Code **§127507** — material-change transaction notice, in force for
  transactions closing on or after **1 April 2024**, and the discretionary Cost and Market Impact Review.
- **Certificate of need:** repealed in California in **1987** and never restored; roughly 35 states and the
  District of Columbia still operate some form of it. Recorded in §1 as the market mismatch.
- **WHO Service Availability and Readiness Assessment (SARA), Reference Manual v2.2**
  (WHO/HIS/HSI/2014.5 Rev.1, revised July 2015) — the availability / general-readiness /
  service-specific-readiness structure, the density tracers, and the two sentences that shape this design:
  that service availability *"does not include more complex dimensions such as geographical barriers,
  travel time and user behaviour"*, and that its indicators *"should not be calculated for a sample of
  facilities"* because they are area-level.

**The data — every URL probed in §4, with its vintage**
- **HCAI Current Healthcare Facility Listing** —
  `https://services5.arcgis.com/fMBfBrOnc6OOzh7V/arcgis/rest/services/Current_Healthcare_Facility_Listing/FeatureServer/0`
  · 10,961 rows, 458 general acute care hospitals, read 2026-08-25. `copyrightText` is **empty**;
  attribute to HCAI by hand.
- **HCAI republication of the CDPH facility register** —
  `https://services5.arcgis.com/fMBfBrOnc6OOzh7V/arcgis/rest/services/CDPH_healthcare_facility_locations/FeatureServer/0`
  · 11,309 rows, newest licence expiry **2021-11-15**. Used for `NPI`, `TRAUMA_CTR`,
  `CRITICAL_ACCESS_HOSPITAL` only.
- **CMS Hospital Enrollments** —
  `https://data.cms.gov/data-api/v1/dataset/f6f6505c-e8b0-4d57-b258-e2b94133aaf2/data` · 9,161 rows
  nationally / 553 California, release **2026-08-17**, monthly. Public domain
  (`https://www.usa.gov/government-works`).
- **CMS Hospital Provider Cost Report** —
  `https://data.cms.gov/data-api/v1/dataset/44060663-47d8-4ced-a115-b53b4c270acb/data` · 6,103 rows
  nationally / 407 California, **FY2023 final**, published **2026-01-08**, annual. Public domain.
  **2026-10-13 data refresh:** the same dataset id now serves the **2024 release** (data.cms.gov
  `data.json`: *Hospital Provider Cost Report : 2024*, temporal 2024-01-01 → 2024-12-31, modified
  **2026-10-05**) — **6,109** rows nationally / **413** California. The app was rebuilt from it; see the app
  README's data-refresh note.
- **CMS Hospital Service Area** —
  `https://data.cms.gov/data-api/v1/dataset/8708ca8b-8636-44ed-8303-724cbfaf78ad/data` · 1,175,708 rows
  nationally / 110,295 on California provider numbers, **calendar year 2025**, published **2026-07-06**,
  annual. Medicare inpatient fee-for-service **and** Medicare Advantage claims, by provider number and
  beneficiary ZIP. Public domain. Catalogue record read from `https://data.cms.gov/data.json`.
- **US Census Bureau TIGERweb, 2020 Census ZIP Code Tabulation Areas** —
  `https://tigerweb.geo.census.gov/arcgis/rest/services/TIGERweb/tigerWMS_ACS2023/MapServer/2` ·
  *January 1, 2020 vintage*, 1,802 California areas. Public domain.
- **California county frame** — `https://services.gis.ca.gov/arcgis/rest/services/Boundaries/CA_Counties/FeatureServer/0`
  · 58 counties, `copyrightText` *"CA Department of Finance"*.
- Shared data record, carrying the literal probe output for the California health substrate this recipe
  consumes and the entries this build added:
  `.private/data_sources/data_sources_ca.md` and `.private/data_sources/data_sources_national.md`.

**Recorded as absent or unreachable, with the probe (§4.8, §4.9)**
- **A ZIP-area population denominator** — US Census Centers of Population 2020 publishes state, county,
  tract and block group and **has no ZCTA series** (`/cenpop2020/zcta/` → HTTP 404); the Census API is
  key-gated and the gate resolves to an HTTP **200** *Missing Key* HTML page; and
  `CA_Social_Vulnerability_by_ZCTA` (Cal OES, for the State Hazard Mitigation Plan) carries two population
  fields disagreeing by **854,538**, covers 1,721 of 1,802 areas, and states no vintage or attribution.
  **The lane renders empty.**
- **California's own per-facility utilisation and patient-origin series** — `data.chhs.ca.gov`,
  `data.ca.gov` and `hcai.ca.gov` all return **HTTP 403 with a 17-byte `error code: 1009` body**
  (Cloudflare access-denied-by-country), to a plain client and to a full browser user agent alike.
  **Not machine-bindable from this network**; both lanes are rebound onto the federal equivalents above,
  at the stated cost.
- **The federal open-data catalogue API** — `catalog.data.gov/api/3/action/*` returns HTTP 404 and
  `catalog.data.gov/dataset?q=` 301s to the site root.

**The market, page-verified 2026-08-25** (read for §1; listed so a reader can check the claims)
- The publishing department's own interactive series — *Hospital Financial Data Interactive Series:
  Hospital Utilization* (seven utilisation topics behind a dropdown) and *Facility Market Share and
  Patient Origin* (two years at a time). Free, authoritative, and the benchmark to beat; it does not put
  the two on one facility record and does not expose the residual it collapses into *"Other Facilities"*.
- The federally funded health-centre mapper (a primary-care policy centre with a health-geography group) —
  patient-origin service areas by ZIP for grantees; the same device for a different supply set.
- The state foundation almanac tier — *California Hospitals Almanac* plus a quarterly cost-and-revenue
  dashboard over roughly 326 comparable facilities (~80 % of hospital capacity). Financial framing, no
  catchment.
- **Sg2 (a Vizient company)** — *Share of Care*, Impact of Change forecasting, patient-flow mapping; its
  **Share of CARE** data solution (launched **15 August 2024**) advertises site-, system-, facility-,
  practice-, provider-, service-line- and procedure-level detail for access and capacity planning.
- **Trella Health** — 8.5 billion medical and pharmacy claims annually, 63,000+ users in 17,000+
  organisations; centre of gravity post-acute.
- **Definitive Healthcare** — 9,000+ hospital and IDN profiles on billions of claims.
- **The service-line planning suite formerly sold as Stratasan** — acquired by Syntellis (completed
  **1 August 2022**), Syntellis acquired by Roper Technologies for a net **US$1.25 bn** (**8 August 2023**);
  the capability now sits inside a healthcare financial-planning suite.
- **Maptitude (Caliper)** — **no separate healthcare edition**; the general GIS product at **US$795** with
  unlimited local geocoding and locally built drive-time rings.
- **Esri, health and human services** — a capability stack, not a packaged application for facility
  capacity, service-area analysis, patient origin or market share. Coexist, never "replace".
- **The network-adequacy certification platforms** — a different product for a different obligation. This
  application is a geographic screen and must never be positioned against them.
- **Open source and academic** — no open-source web application was found that profiles a single facility
  against an observed catchment with an outbound share; what exists is a substantial methods literature on
  defining geographic health-care markets (plurality assignment, localisation indices, ZIP-cluster
  construction), candid that the choice of market definition changes every downstream answer.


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

> **Basemap set — superseded again 2026-10-13.** OpenFreeMap is no longer offered: the shared basemap
> catalog (`@strata/map-controls`) removed and deny-lists it, and its old ids resolve to survivors
> (`ofm-positron` → `vt-gray`). The pair is now the catalog's **faint-shading pair**, VersaTiles
> **Gray / Gray Dark** (`vt-gray` / `vt-gray-dark`, keyless and `commercial-ok`), chosen over the
> catalog default OpenStreetMap / OpenStreetMap Dark by screenshot: the 110/255 class fills and the
> dashed withheld cells read on the quiet grey ground and sank into the busy OSM raster in both themes.
