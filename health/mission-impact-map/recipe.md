# Recipe — Mission Impact Map (Health & Community)

> **State: BUILT — 2026-08-25.** The application is in **`app/`** and its record is `app/README.md`.
> Three suites green: **158 live · 209 offline · 126 browser = 493 assertions**, verified 2026-08-25.
> §§1–8 are complete, every endpoint in §4 carries its literal terminal output, and the traps are
> numbered `MI-1 … MI-21` (**MI-21 was found during the build** — see §4.2 and §4.9).
>
> **Two corrections the build made to this file, recorded rather than silently applied:**
> **(a)** §4.6's seeded draw does **not** re-execute — the *pool* reproduces exactly, but no standard
> generator seeded `20260825` drops exactly Glenn and Imperial, so the twelve are carried as this
> file's **named** membership with the four conditions checked programmatically (`app/README.md` §6.1).
> **(b)** §4.7's pre-period footprint median prints `7,630.6` here and `7,630.7` in the build: the
> underlying published value ends `.65` and the probe was produced under banker's rounding. Every
> *change* and every differential is computed before rounding and matches this file to the decimal.
>
> **⚠ §4 reshaped the data spine, and §0.2 below records the outcome.** §1 ruled that the change lane must
> be **measured, not modelled**, and named California's counted ZIP-grain vital-statistics publications as
> the first candidate. **Those publications cannot be reached**: `data.ca.gov` and `data.chhs.ca.gov`
> answer **HTTP 403 `error code: 1009`** to every machine fetch, from three user agents (§4.5, **MI-14**).
> Nothing is invented in their place — **the ZIP-grain lane renders empty with its citation**, and the
> change lane binds the one published series whose publisher **declares its own comparability in a
> column**: County Health Rankings & Roadmaps' trend file, at **county**. The app therefore answers at
> county grain and **says on screen that it cannot answer for a footprint smaller than a county.**

**Template:** **`scroll-story` — Scroll Story / Sidecar** (ships as `scrollingStoryTemplate`; the
serialized reference in this repo is `strata/templates/parallax.json`). **Binding.** A vertical scrolling
page over a **pinned map stage** that changes state as each section is brought into view. **Reads as
editorial, not GIS — the most un-dashboard silhouette available**, and this sector's only entry in the
web-page & narrative family. The skeleton is written out in full in **§2.2**, so a builder never has to
look the template id up.

**Published brief** — quoted as published from the solution catalogue, read 2026-08-23:

> **Mission Impact Map** · خريطة أثر الرسالة · Status: **Soon**
> EN: "Where a non-profit works and what changed — for funders and boards"
> AR: "أين تعمل المنظمة وما الذي تغيّر — للمانحين والمجلس."
> Standard: **Impact reporting practice**

*The brief is quoted as published, in both languages. **The application itself ships English only** — one
language, LTR throughout, no language switcher and no bilingual labels.*

---

## 0. Purpose

> **Where this organisation worked last year, did the published measures move differently than where it did
> not?**

**The decision it drives.** Renew or expand a grant; sign off an annual report. The reader is a **funder or
a board**, not an operator, and the tempo is **annual**.

**The buyer of record — PUBLIC / NGO.** A non-profit's executive or development lead, producing something a
programme officer will read.

**The unit of answer.** A **change-versus-comparison read**: what moved where the organisation worked,
beside what moved where it did not. Retrospective, always.

**The number that is new.** The **counterfactual context** — what changed where the organisation worked,
shown beside what changed where it did not, from **published** measures rather than from the organisation's
own reporting alone. A story map shows where the work happened; almost none of them show whether the places
worked in moved differently.

**Why it survives beside the operational sibling.** The axis is **retrospective-for-funders** against
**operational-now**, and each is held to it. Concretely: **this app ships no extent-recomputing coverage
strip and no sector-gap surface.** The survival argument is the **counterfactual**, not the scroll — a
narrative silhouette is easy to build and hard to make distinct, so §1 carries the counterfactual, not the
format.

**The honest limit, and it is part of the design rather than a caveat on it.** **Attribution is not
causation.** Two published measures moving differently in two sets of places is a **screen**, not an
evaluation, and every screen and every export says so — the same rule that makes every other app in this
category a screen rather than a certification.

**The one place synthesis is legitimate.** The organisation's programme record is the customer's. In the
template it is **synthetic under all four conditions**: seeded · derived from **published aggregate
figures, never from geometry** · **filtered so an activity attaches only to a real administrative unit** ·
**labelled on screen as generated**. The published measures supply the **context** and stay **measured**;
the synthetic lane supplies only the **footprint**, and **the two are never mixed in one figure.**

---

## 0.1 Sibling devices this app may not reuse

*Standalone prose and a standalone table, deliberately: a reader of this recipe cannot open a file that
would explain a cross-reference, so every boundary below is stated rather than cited.*

**Devices already shipped in this product family, and reserved.** A sibling application in this category
has shipped and owns five devices. **None of them may be reused here, in any skin, at any scale:**

1. **The coverage curve** — a cumulative distribution of population against a travel measure with the
   governing rule drawn onto it as a **draggable rule**, where moving the rule re-reads a deficit.
2. **The "who's outside" cohort list** — the named list of places and populations on the far side of that
   rule, adopted row by row into the map and back.
3. **The closure page** — remove a facility from supply and read the same measure **before / after / who
   moves**.
4. **The hearing packet** — a printable, dark-on-white evidence document generated from the app's live
   state, carrying the finding, the threshold and its authority, the bands, the cohort with its intervals,
   the provenance and the limits.
5. **Population-anchored origins** — measuring from population-weighted settlement anchors rather than
   tract internal points, with the alternative policy **badging every number it emits**.

**Concretely, this application must not:** lead with a draggable threshold on a distribution · render a
"how many people are beyond X" curve · make a named cohort-of-the-excluded its signature list · re-answer
"what does closing this unit do to the drive" · or generate a hearing-style evidence packet as its
centrepiece. **An export is fine; an export shaped as that packet is not.**

| Sibling | The device it owns | What that forbids here |
|---|---|---|
| the **coverage exemplar** | the five devices above | none of them, in any skin, at any scale |
| the **operational coverage scoreboard** | the live 3W picture of a response, recomputing as you pan; the uncovered sector × place cell | **this app is retrospective.** It never renders a live operational state and never builds an extent-recomputing coverage strip |
| the **equity overlay** | brushing a residual distribution — outcome against a modelled expectation — so map and charts cross-filter | no scatter-brush as the signature loop, no brushable residual, and **never a predicted-versus-observed gap for a place** |
| the **surge screen** | health-sector capability under a chosen scenario, on a planning clock | no scenario control, no multiplier, no break-first list, no capability indicator board — **no forward-looking control of any kind** |
| the **designation register** | a scope that accumulates matching records into a persistent **selection tray**, exported as an evidence register | no selection tray, no accumulating basket; this app's navigation is the story's own order |
| the **two-count divergence** | two synced panes over one geography, one legend, one class-break set, extents locked, reading out the gap between two different published counts | no swipe, no synced pair, no locked-extent pair, no shared-legend comparison; **this app compares one measure at two times, not two measures at one time** |
| the **facility ledger** and the **ranked investment list** | a per-facility two-sided record; candidates ranked #1..N and decomposed | never profile a facility, never derive a catchment, never rank anything, never produce an investment case |

**The reserved device that bites hardest here: the hearing packet.** This application has a printable
output and it is meant to be printed — that is most of the point. **But its printable output is an
annual-report section**: continuous prose with the map stage and the figures set into it, in the register
of a document a board reads and a programme officer files. It is **not** a
finding-plus-authority-plus-cohort-plus-provenance dossier assembled from live state, it carries no
threshold and no authority for one, it is not organised as evidence for a hearing, and it never borrows
that document's dark-on-white evidentiary styling.

---

## 0.2 Data — the lanes, and what became of each

| Lane | What it is | What became of it |
|---|---|---|
| **The change lane** | County Health Rankings & Roadmaps **2025 trend file** — 15 measures, county, up to 24 year-spans, carrying the publisher's own **`trendbreak`** comparability flag | **BOUND.** The only published series in this substrate whose publisher states, in a column, where a comparison may not be made (§4.2) |
| The change lane, first candidate | CDPH **Death Profiles by ZIP Code** · **Live Birth Profiles by ZIP Code** — counted events by ZIP of residence, masked under eleven | **EMPTY with its citation.** `data.ca.gov` and `data.chhs.ca.gov` return **403 `error code: 1009`** to every machine fetch, from three user agents (§4.5, **MI-14**). Nothing is generated in their place, and the app says so on screen |
| The change lane, disqualified | CDC PLACES across releases | **DISQUALIFIED, and measured.** The feature service carries **no year field at all**; the six Socrata releases **overlap by a data year**; **21 of 44 measures** are absent from at least one release; and the California tract universe changes **8,005 → 9,070** at the 2024 release (§4.1, **MI-1 … MI-5**) |
| Level context — prevalence | CDC PLACES **county** measures, **one vintage**, always with the 95 % CI | **BOUND as context.** Never the thing that moved (§4.4) |
| Reporting geography | California county boundaries, 58 | **BOUND.** Joins to the change lane **58 of 58** on a three-digit FIPS string (§4.3) |
| Where the organisation worked | the customer's own programme record | **SYNTHETIC under all four conditions**, labelled generated wherever it appears (§4.6) |

---

## 0.3 The boundaries this design is built inside — stated in full, as rules

*Inlined rather than cross-referenced. These are rules, not prose, and nothing later in this file
negotiates them.*

1. **Never patient-level data**, under any framing — not de-identified, not sampled, not "just for the
   demo". The programme record reaches this app as **one row per administrative unit per period**, and the
   footprint is **never disaggregated by age, race, sex or condition**.
2. **A suppressed cell says "suppressed"** on screen and in every export, and **never renders as zero**. A
   blank a reader will read as zero is a disclosure defect.
3. **A model-based estimate carries its interval**, and a geography the model does not cover reads
   **"no estimate"**, never `0`.
4. **A generated lane is labelled generated** — on screen, in the legend, in the popup and in every export
   — and is **never mixed into a figure that is measured**.
5. **Read-only.** No write path, no per-feature edit, no case-management surface. The app runs identically
   on Strata Serve and on ArcGIS **because it never writes to either**.
6. **A geographic screen, never a certification** — and here, never an **evaluation** either. Not a
   network-adequacy determination, not a provider directory, not an appointment-availability or wait-time
   measure, not a legal determination, and **every screen and every export says so**.
7. **A travel-time claim names its routing engine and where it runs**, and inside a customer deployment
   that engine is **self-hosted**; with no engine named, a ring is a **labelled straight-line buffer** on
   screen and in every export, and every travel number says **"car assumed"** until an ACS
   vehicle-availability variable is wired. **This application has no travel axis at all** (§1.1), so the
   rule is satisfied by there being nothing for it to govern.
8. **On-prem behind the perimeter.** No keyed provider, and no external call the app cannot make from
   inside a health organisation's network. Every lane in §3 is either a keyless read or a **dated snapshot
   carried inside the perimeter**.
9. **Never truncate silently** — a cap says what it measured and offers to measure the rest
   (`+N more`, `capped, not complete`, `measured 46 of 58 counties`).
10. **English only.** One language, LTR throughout: no `lang-switch`, no `I18nProvider` locale, no RTL
    mirroring, no bilingual field aliases, and no bilingual popup, legend or export labels. §2.6 records
    this as a decision rather than an omission.

---

## 1. Study — **WRITTEN 2026-08-25 (Step 3a).**

### 1.a What was read, and what was only looked at

**Page-verified benchmarks and frameworks** (read 2026-08-25; a row that could not be read says so):

| Read | What it is | What it settled |
|---|---|---|
| **The Results-Based Accountability™ Guide** (Results Leadership Group, 2010, 13 pp., **read in full**; built on Mark Friedman, *Trying Hard Is Not Good Enough*) — [copy read](https://www.mchevidence.org/documents/RBA_Guide_Clear_Impact-1.pdf) | The **impact-reporting framework** the US public and non-profit sector actually runs on, and the published standard this solution is measured against | The rule that decides what this app may claim, in the framework's own words: the population/performance distinction *"also recognizes that a **single program, agency or service system cannot take sole responsibility (or credit) for achieving a desired result**."* And the device it legitimises: *"Graph the historic baseline and forecast for the indicator"* — *"(a) an historic baseline (at least 5 years of data, if available) and (b) a forecast assuming no change in your current level of effort"* — then *"What is the story behind the curve of the baseline?"* |
| [**26 CFR § 1.501(r)-3** — Community health needs assessments](https://law.cornell.edu/cfr/text/26/1.501(r)-3) | The **binding federal rule** on every non-profit hospital facility, triennial | The CHNA report must contain *"an evaluation of the impact of any actions that were taken, since the hospital facility finished conducting its immediately preceding CHNA, to address the significant health needs identified in the hospital facility's prior CHNA(s)."* And the geography is not free: a facility *"may not define its community to exclude medically underserved, low-income, or minority populations who live in the geographic areas from which the hospital facility draws its patients."* The report must also *"describe the data and other information used in the assessment, as well as the methods of collecting and analyzing this data"* |
| **California Health & Safety Code §§ 127340–127360** (SB 697, Chapter 812, Statutes of 1994; **AB 204**, Chapter 535, Statutes of 2019), and HCAI's community-benefit programme | The **California** version of the same obligation, and the one that makes this a Californian product | Private not-for-profit hospitals complete a community needs assessment, update it **at least once every three years**, and **annually** adopt, submit to HCAI and post a community benefits plan; AB 204 fixes the valuation methodology and the submission format. HCAI publishes the filed plans per facility. *(HCAI's own pages returned **HTTP 403** to a machine fetch; read via the statute text and HCAI's published rulemaking notice and submission template.)* |
| [**2 CFR § 200.329** — Monitoring and reporting program performance](https://www.law.cornell.edu/cfr/text/2/200.329) | The obligation on any federal grantee, and the one that sets the tempo | Recipients must *"relate financial data and project or program accomplishments to the performance goals and objectives of the Federal award"*, report *"a comparison of accomplishments to the objectives of the Federal award established for the reporting period"* and give *"explanations on why established goals or objectives were not met"*, at intervals *"no less frequent than annually nor more frequent than quarterly"* |
| **OMB M-20-12 program evaluation standards** and the **CDC Program Evaluation Framework, 2024** ([PMC11444645](https://pmc.ncbi.nlm.nih.gov/articles/PMC11444645/)) | The federal standards a funded evaluation is held to, and public health's own framework | Five standards — **relevance and utility, rigor, independence and objectivity, transparency, ethics**. CDC's 2024 update renames step 1 to **"Assess context"**, adopts the five federal standards, and adds three cross-cutting actions: **engage collaboratively, advance equity, learn from and use insights**. And the distinction that governs this app: monitoring yields descriptive information about what happened, but **causality cannot be attributed from it** |
| [**CDC PLACES — *PLACES: Local Data for Better Health***](https://pmc.ncbi.nlm.nih.gov/articles/PMC9258452/), the methodology article behind the lane this file's scaffold assumed | The publisher's own account of the modelled prevalence lane | **The finding that reshapes this design.** PLACES uses **multilevel regression and post-stratification** over BRFSS; 29 measures at county, place, tract and ZCTA; every value is a mean with a **95 % CI**. And the authors *"caution against using the estimates for assessing changes or evaluating intervention effects over time"* — because sub-county estimates rest on a fixed decennial post-stratification and the model *"does not consider any local policy or intervention effects"* |
| [PolicyMap's data record for CDC PLACES](https://www.policymap.com/data/sources/cdc-population-level-analysis-and-community-estimates-places) | An independent hosting record of the same lane's release history | Confirms the releases are not a series: the **2024 release was the first to use Census 2020 population data and geographic boundaries**; the cervical-cancer-screening measure disappeared after the **BRFSS 2022 question change**; and *"consider differences in data collection and potential impacts of the COVID-19 pandemic when comparing 2020 BRFSS estimates with other years"* |
| [**CDC/ATSDR SVI 2022 documentation**](https://svi.cdc.gov/map/data/docs/SVI2022Documentation_5.17.2024.pdf) (read) and the [ATSDR SVI FAQ](https://www.atsdr.cdc.gov/place-health/php/svi/svi-frequently-asked-questions-faqs.html) (read) | The vulnerability lane, and whether it can carry change | Built on **ACS 2018–2022 5-year**; rankings are **percentiles relative to the set of tracts being compared**, so a value is a position in one year's field rather than a level; and *"For each SVI release, we review the American Community Survey (ACS) for any changes to the variables"* — the 2022 database remapped some. The FAQ records a **two-yearly** update cycle and **says nothing at all about comparing across years**. Silence is not permission |
| [**County Health Rankings & Roadmaps — 2025 Technical Documentation**](https://www.countyhealthrankings.org/sites/default/files/media/document/CHRR%20Technical%20Documentation%202025_2.pdf) (24 pp., **read in full**) and [Measuring Progress & Change](https://www.countyhealthrankings.org/health-data/measuring-progress-change) | The free public reference tier — and the only benchmark that publishes measured trends | Trend data exist for exactly **twelve Select measures** (Premature Death, Alcohol-Impaired Driving Deaths, Sexually Transmitted Infections, Uninsured, Primary Care Physicians, Dentists, Preventable Hospital Stays, Mammography Screening, Flu Vaccinations, Unemployment, Children in Poverty, Air Pollution) **plus three Additional measures**. *"Our linear regression includes at least eight years of data and is conducted using a significance test with **80% confidence**."* The only comparison offered is the **state and national trend**. The phrase "census tract" appears nowhere in the document — it is **county-only**, and it says so: *"Variation may also exist between neighborhoods or ZIP codes."* Its own hedge on attribution: trends *"may reflect the impact of local efforts"* |
| [**Charity Navigator — Rating Methodology Guide, updated March 2026**](https://www.charitynavigator.org/content/dam/cn/cn/landing-pages/Rating%20Methodology%20Guide%20(Updated%20March%202026).pdf) (61 pp., **read in full**) | The sector's dominant public rating of non-profit impact | The Impact evaluation area is **self-attestation**: the Impact Model metric scores *"Has the Impact Report Builder been submitted?"*; Data Quality scores *"If measured, then score = 1 · If estimated, then score = .9 · **If guess, then score = .6**"*; *"Cost-effective evaluations will retire by 2027"*; the Impact metric itself is *"not required until 2027."* Its stated limitation: Measurement and Learning *"limits the use of cause-specific measures and does not guarantee effective execution, even when strong data collection practices are reported."* **Across 61 pages "geograph" appears once; "county" and "ZIP" not at all.** The sector's headline impact rating contains no place |
| [**Candid — Foundation Maps**](https://maps.foundationcenter.org/) and its [product description](https://learning.candid.org/foundation-maps/374582) | The grants-mapping incumbent | *"who is funding what and where"* — **3 million+ grants, 38,000 foundations, 350,000 recipients**, with an **"Area Served"** geography that maps where grant dollars are targeted rather than where the recipient sits, plus a funder–grantee *"Constellations"* view. It maps **money**, at high fidelity. It never asks what moved |
| [**ArcGIS StoryMaps**](https://storymaps.arcgis.com/) and [Esri — Storytelling for Nonprofits](https://www.esri.com/en-us/c/product/storytelling-for-nonprofits) | The incumbent that owns this app's *silhouette* | Non-profits use it to *"see, understand, and tell the stories of their communities"*, bringing *"social, environmental, and economic data in an immersive, multimedia environment"*; the impact-report pattern is sidecar blocks, map tours, timelines and charts over the organisation's own data. **Presentation, not analysis** — no comparison, no change read, no statistical claim. *(Esri's own impact-report blog post returned HTTP 403 to a machine fetch; read via the product pages, and recorded here as partially verified.)* |
| [**UpMetrics**](https://upmetrics.com/platform) | The funder-first impact-reporting platform | *"the only tool purpose-built to manage the complete impact reporting lifecycle"* — define metrics, collect through grantee portals, dashboard, share. **No mapping or geographic analysis anywhere in the platform description, and no comparison against external or published data**; it benchmarks *"across programs"*, inside one portfolio |
| [**Sopact**](https://www.sopact.com/use-case/impact-reporting-software) · [**ImpactMapper**](https://www.impactmapper.com/) · **Clear Impact Scorecard** | The rest of the impact-reporting field | Sopact codes qualitative data and measures outcomes on one participant ID; ImpactMapper treats qualitative evidence as evidence; Clear Impact Scorecard is the RBA scorecard — indicator baselines with turn-the-curve narratives, published **per indicator**, not per place. All three are **participant- or indicator-anchored**; none is place-anchored |
| [**SparkMap Community Needs Assessment**](https://sparkmap.org/community-needs-assessment/) (CARES, University of Missouri) | The closest existing thing to this app | *"390+ custom-picked, benchmarked indicators"*, *"Build custom area reports using the Draw My Area Tool"*, state / county / ZIP / tract, one-click downloadable report. **It is a needs report for one area at one time.** Its own product page documents **no time-period comparison and no served-versus-comparison-area device** |
| [**PolicyMap — Community Health**](https://www.policymap.com/industries/community-health) | The public tier's default indicator-on-a-geography tool | Life expectancy, insurance, disease prevalence and healthcare access at *"census tract and zip code geographic level"*, for *"data-driven Community Health Needs Assessments, Strategic Plans, Primary Care Needs Assessments"*. Benchmarks are named; **no comparison methodology and no trend feature are documented**, and it makes no impact or attribution claim |
| [**Success Measures**](https://successmeasures.org/healthtools) (NeighborWorks America) | What the sector actually does instead | *"more than 65 data collection tools"* so an organisation can gather evidence of health-related outcomes from its own participants, used with 1,000+ organisations. **The incumbent answer to "did we make a difference" is to survey the people you served** — person-level evidence, and the reason this app answers a *place* question instead |
| [**Caliper Maptitude for Health Care**](https://www.caliper.com/maptitude/publichealth/mapping-software-for-healthcare.htm) | The desktop analysis tool at a price a small non-profit can reach | *"Map and analyze patient distribution to optimize clinic locations, mobile unit deployment, or outreach programs"*, territory planning, drive-time and demographic overlay; desktop, from **US$795**. **No temporal analysis and no served-versus-comparison-area outcome device** |
| [**CDPH County Health Status Profiles**](https://www.cdph.ca.gov/Programs/CHSI/Pages/County-Health-Status-Profiles.aspx) · [**Death Profiles by ZIP Code**](https://data.ca.gov/dataset/death-profiles-by-zip-code) · [**Live Birth Profiles by ZIP Code**](https://data.chhs.ca.gov/dataset/cdph_live-birth-by-zip-code) | California's **measured** published lanes | Annual, for all 58 counties, age-adjusted and crude rates with **95 % confidence limits** and three-year averages ranked against Healthy People objectives; and, below the county, annual **counted** deaths and births by ZIP code of residence with **counts under eleven masked** under the CHHS Data De-Identification Guidelines. These are counted events rather than model output — they are what a change read can honestly stand on |
| [**Census Bureau — Comparing ACS Data**](https://www.census.gov/programs-surveys/acs/guidance/comparing-acs-data.html) | The rule for the demographic-context lane | Overlapping five-year periods must not be compared — *"compare non-overlapping datasets (i.e., 2015-2019 to 2020-2024) but not compare overlapping datasets (i.e., 2019-2023 to 2020-2024)"* |

**Looked at and could not read, recorded as such.** `cdc.gov/places/faqs`, `cdc.gov/pcd`, `hcai.ca.gov`, `data.chhs.ca.gov`, `communitycommons.org` and Esri's impact-report blog post all returned **HTTP 403** to a machine fetch; `evaluation.gov` and `udsmapper.org` returned TLS certificate-name mismatches; HRSA's Data Warehouse *"Build Your Own Map"* page carries no feature description to verify. Where a fact from one of those sources appears above it is sourced to a readable mirror, to the statute, or to the publisher's own PDF, and is marked as such. **None of this is a data probe** — endpoint behaviour, field lists, record counts and vintages belong to Step 3b's §4.

**Roster rows checked and set aside as out of frame, with the reason.** Sg2 / Vizient, Trella Health, Definitive Healthcare, Stratasan / Syntellis, Buxton and Placer.ai are **private-buyer market, referral and siting analytics** sold to hospital strategy and retail expansion teams; Quest Analytics is the **network-adequacy certification** layer for health plans. None answers a retrospective question for a funder, none holds a programme footprint, and none is a competitor for this application — they are competitors for other products. HRSA's designation map tools and the CDC PLACES and SVI atlases are the **publishers' own atlases** for lanes this app consumes; they render levels for everybody and know nothing about an organisation. March of Dimes PeriStats, the HUD CoC / HMIS surface and the HDX / IASC tooling belong to other subjects entirely.

### 1.b The one business question

> **Where this organisation worked last year, did the published measures move differently than where it did not?**

That is the ruled purpose sentence, and the research sharpens exactly one clause in it: **"the published measures" is not a free choice.** Most published sub-county health measures in the United States are **modelled**, and their publishers say in writing that they may not be used this way. CDC PLACES' own authors *"caution against using the estimates for assessing changes or evaluating intervention effects over time"* — a sentence that is, word for word, this application's purpose stated as a prohibition. The question therefore survives only if it binds to a **measured** lane and to **vintages the publisher itself calls comparable**. It does bind to one, and §1.i sets out which.

The second sharpening is the verb. The question asks whether measures **moved differently**. It does not ask whether the organisation moved them, and the app is built so that it cannot be read as asking that. The framework this solution is published against says so itself: a **single program, agency or service system cannot take sole responsibility — or credit — for achieving a desired result.**

**The unit of answer.** One **published, measured indicator**, at the geography its publisher publishes it at, changed between **two vintages that publisher calls comparable**, read across the units where the organisation worked **beside** the same change over the same two vintages across a set of units where it did not. Retrospective, annual, and stated as a **difference**, never as an effect.

### 1.c The decision it drives

**Renew or expand a grant; sign off an annual report.** The reader is a **funder or a board**, reached through a programme officer, and the tempo is annual. Concretely, the app produces the evidence section of a document somebody is already obliged to write — and there are four such documents, each with its own clock:

- the **annual Form 990 statement of program service accomplishments**, which every 501(c)(3) files;
- the **community benefits plan** a private non-profit hospital in California must adopt, submit to the state and post on its own website **every year**, over a needs assessment refreshed at least every three;
- the **CHNA report** a non-profit hospital facility must publish every three years, which must contain **an evaluation of the impact of the actions taken since the last one**; and
- the **performance report** any federal grantee owes at least annually, comparing accomplishments to the objectives set for the period and explaining why goals were not met.

None of these asks for a causal estimate. All four ask for the same thing this app produces: **what happened, where, beside what else was happening.**

### 1.d The rules that decide it — named

A health app whose §1 cannot name the rule is a topic, not a product. Six rules, and each does specific work in the design:

1. **Results-Based Accountability (Friedman; the RBA Guide, Results Leadership Group, 2010).** The published impact-reporting framework, and the one that both licenses and limits this app. It separates **population accountability** — a *result* for a whole population in a geographic area, gauged by an **indicator** — from **performance accountability**, how a named programme is doing, gauged by a **performance measure**. Published measures are **indicators**; an organisation's own numbers are **performance measures**; and the framework's own footnote is the boundary this app is built on: *"a single program, agency or service system cannot take sole responsibility (or credit) for achieving a desired result."* It also hands the app its legitimate device — the **historic baseline** (at least five years where available) with a **forecast assuming no change in the current level of effort**, followed by *"the story behind the curve."* **This application produces an input to that story. It never produces the verdict.**
2. **26 CFR § 1.501(r)-3 — the CHNA rule.** Federal, triennial, binding on every non-profit hospital facility, and the rule that makes both of this app's objects legally required rather than invented. The CHNA report must carry *"an evaluation of the impact of any actions that were taken, since the … immediately preceding CHNA, to address the significant health needs identified in the … prior CHNA(s)"*, and the community it covers is a **geography that may not be drawn to exclude medically underserved, low-income, or minority populations** living where the facility draws its patients. A footprint and a defensible surrounding area are objects the rule already demands — and the rule also demands that the report describe the data and the methods used to analyse it.
3. **California Health & Safety Code §§ 127340–127360** (SB 697, 1994; **AB 204**, 2019). The Californian instance, and the reason this product's evidence is Californian: private not-for-profit hospitals must complete and triennially update a community needs assessment and **annually** adopt, file with the state and publish a community benefits plan, in a prescribed format with a prescribed valuation methodology. The filings are public. **This is an annual, statutory, published version of the same deadline.**
4. **2 CFR § 200.329 — federal award performance reporting.** Any federally funded programme must *"relate financial data and project or program accomplishments to the performance goals and objectives of the Federal award"*, submit *"a comparison of accomplishments to the objectives … established for the reporting period"*, and give *"explanations on why established goals or objectives were not met"*, at least annually. This is the rule that makes an unexplained flat line a reporting obligation rather than an embarrassment.
5. **The five federal program evaluation standards (OMB M-20-12): relevance and utility, rigor, independence and objectivity, transparency, ethics.** **Rigor** binds hardest: findings must be ones stakeholders can confidently rely on, **with clear explanations of limitations**, and the method must match the claim — monitoring describes what happened and cannot attribute causality. **Transparency** requires the method and its limits to travel with the finding, which is why in this app the arithmetic, the vintages, the comparison rule and the limits sit on the same screen as the number.
6. **The CDC Program Evaluation Framework, 2024.** Public health's own six-step framework, now opening with **"Assess context"** and carrying three cross-cutting actions through every step: **engage collaboratively, advance equity, learn from and use insights.** Two land in this design directly — *assess context* is the whole justification for showing a comparison set at all, and *advance equity* is why that set is built by a stated rule rather than picked to flatter.

### 1.e The honest scope

**A geographic screen and a reporting input. Never an evaluation, never an attribution, never a certification.**

- It reads **one published, measured indicator at a time**, at the publisher's own geography, between **two vintages the publisher calls comparable**, and shows the change across the units where the organisation worked beside the change across a comparison set.
- The output is stated as a **difference between two observed changes**. It is never labelled an effect, an impact, a result attributable to the organisation, or a return on anything.
- It is **not** an outcome evaluation, **not** a cost-per-outcome or cost-effectiveness figure, **not** a beneficiary count, **not** a service-quality measure, **not** a needs assessment, and **not** a legal or funding determination.
- Every number carries **its own lane's vintage and its own uncertainty** — a confidence interval where the publisher issues one, a suppression state where the publisher suppresses.
- **No travel axis anywhere.** No ring, no isochrone, no drive time, no distance measure, no population-to-provider ratio. Two independent reasons converge, and they are set out in §1.1.
- **Read-only.** No write path, no per-feature edit, no case-management surface; the app runs identically on either backend because it never writes to either.
- **Exactly one lane is generated, and it is labelled.** The organisation's programme footprint is the customer's own data. In the shipped template it is **synthetic under all four conditions** — seeded, derived from published sector aggregates and never from geometry, filtered so an activity can only attach to a real administrative unit, and **labelled on screen as generated wherever it appears**. **The measured lanes are never generated, and the two are never mixed in one figure.**

### 1.f PHI — settled here, not deferred to the design

**The business question as ruled is already an aggregate question, and the research confirms the aggregate is the only honest form of it.** But the honest answer is not "no PHI, therefore no concern" — because the *tempting* answer to "did we make a difference" is the person-level one, and that is precisely what the incumbents sell. Success Measures ships **65+ data-collection instruments** so an organisation can survey the people it served; Sopact measures outcomes on **one participant ID**; Charity Navigator's Impact area is a self-attested submission that scores an outright **guess at 0.6**. The sector's real answer to this question is a participant record. **That answer is permanently out of scope here** — a participant-outcome surface over people receiving health-related services is patient-level data in everything but name, and building one would require the case-management shape this product family forbids under every framing.

**So the question is reshaped, here in §1, to what an aggregate can honestly answer, with five rules that hold from the design onward:**

- **The footprint enters as geography, never as people.** The programme record reaches the app as **one row per administrative unit per period** — did the organisation work here, and in the template a labelled generated activity count. **No beneficiary rows, no participant identifiers, no demographics, no addresses. Not de-identified, not sampled, not "just for the demo."**
- **The footprint is never disaggregated by person attributes.** A small footprint sliced by age, race, sex or condition is demographically identifiable information over a tiny denominator, and it is the one object in this app that could re-identify a real person. The app offers no such slice, and that is a design rule rather than a missing feature.
- **The measured lanes arrive already suppressed, and the suppression is rendered.** California masks vital-statistics counts **under eleven** by rule; a suppressed cell reads **"suppressed"** on screen and in every export and **never renders as zero**. A geography a model does not cover reads **"no estimate"**, never `0`.
- **The footprint is never rendered finer than the outcome lane beside it.** If the measure is published by ZIP, the footprint is read by ZIP. No downscaling, no dasymetric re-allocation, no interpolation onto a finer grid, and no join that would sharpen a cell the publisher deliberately coarsened.
- **The generated lane says it is generated, everywhere** — on screen, in the legend, in every export — and never inside a figure that is measured.

**The solution survives this test, and survives it better than most of its family:** the one lane that would have been sensitive is the one lane ruled synthetic, and the synthetic form of it is a **presence flag on an administrative unit**, the least disclosive object the question admits.

### 1.g The buyer of record — PUBLIC / NGO, picked not split

A **non-profit organisation's executive or development lead**, writing something a **programme officer or a board** will read. Not a hospital-group strategy team, not a capital committee, not a payer network team, not a donor-facing marketing function.

This matters because the adjacent reader wants the opposite artefact. A strategy or capital reader wants to know where the next unit of capacity earns its place — forward-looking, at a facility or a site. This reader wants to know what a year of money bought — backward-looking, across a footprint. An app serving both would have to lead with one, at which point it is that one. **It leads with the retrospective reader, and every forward-looking device is refused.**

The strongest verifiable Californian instance of that same reader is the **community-benefit function of a private non-profit hospital**: statutorily obliged to file with the state every year, and obliged every three years to publish an evaluation of what its prior actions did. That is the same person doing the same job under a harder deadline, not a different buyer.

### 1.h The number that would be NEW

> **The differential move** — for one published, **measured** indicator, the change between two of the publisher's own comparable vintages across the units where the organisation worked, set beside the change over the same two vintages across a comparison set of units where it did not, both carrying their own uncertainty and their own suppression, with the comparison rule named on screen and the causal claim **explicitly withheld**.

Held against what was actually read, nothing currently produces that number — and the reason is structural rather than technical. **The incumbents split into two camps, and neither camp holds both halves.**

**The camp that holds the footprint has no measures.**

- **UpMetrics** manages *"the complete impact reporting lifecycle"* over metrics the organisation and its grantees submit. It has **no mapping and no geographic analysis**, and it benchmarks *"across programs"* inside one portfolio — never against published data outside it.
- **Sopact** and **ImpactMapper** are participant- and evidence-anchored: outcomes measured on one ID, qualitative data coded as evidence. Neither is place-anchored.
- **Clear Impact Scorecard** publishes exactly the right object — an indicator with its baseline and a turn-the-curve narrative — **per indicator, for a jurisdiction**. It never splits that baseline by where an organisation worked, which is the one cut this app makes.
- **ArcGIS StoryMaps** owns this app's silhouette and nothing else. Its impact-report pattern is sidecar blocks, map tours, timelines and charts over the organisation's own data, to *"see, understand, and tell the stories of their communities."* It is **presentation, not analysis** — it draws *where*, never *whether*.
- **Candid's Foundation Maps** maps the money at genuinely high fidelity — **3 million+ grants, 38,000 foundations**, with an *"Area Served"* geography distinct from where the recipient sits. It answers *where the dollars went*. It never asks what moved.
- **Charity Navigator**, the sector's dominant public rating of impact, has **no place in it at all**: across a 61-page March 2026 methodology guide "geograph" appears **once**, "county" and "ZIP" **not at all**; the Impact metric is a self-reported portal submission; data quality scores a *guess* at **0.6**; and cost-effective evaluations **retire by 2027**.

**The camp that holds the measures has no footprint.**

- **SparkMap** is the closest existing product: 390+ benchmarked indicators, a **Draw My Area** custom service area, ZIP and tract and county, one-click report. It produces a **needs assessment for one area at one time** — its own product page documents no time-period comparison and no served-versus-comparison device.
- **PolicyMap** puts indicators at tract and ZIP for CHNAs and strategic plans, names benchmarks, and documents **no comparison methodology and no trend feature**. It makes no impact claim, correctly.
- **County Health Rankings & Roadmaps** is the one free public tool that publishes measured trends — and it is **county-only**, **fifteen measures deep**, derived from linear regressions at **80 % confidence**, with **the state and national trend** as the only comparison offered. Its own hedge is exact: trends *"may reflect the impact of local efforts."*
- **The publishers' own atlases** — CDC PLACES, CDC/ATSDR SVI, HRSA's designation maps — render levels for everybody. None of them knows that an organisation exists.
- **Caliper Maptitude for Health Care** does territory, drive time and demographic overlay on the desktop from **US$795**, with **no temporal analysis** and no comparison-area outcome device.

**What is genuinely new is therefore small, specific and defensible.** It is not a new measurement and not a new method — a two-period, two-group comparison is a century old, and this app does not even claim that much of it. It is one cut nobody makes: **a published measured indicator's change, split by an organisation's footprint, with a named comparison set and the causal claim withheld on the face of the product.** Both halves exist in public. Nobody joins them, because the products that hold one half were never built to hold the other.

### 1.i The finding that reshapes the design — the change lane moves off the modelled measures

**The scaffold's outcome lane was CDC PLACES, and PLACES cannot carry this application.** The publisher's own methodology paper *"caution[s] against using the estimates for assessing changes or evaluating intervention effects over time."* The reasons are structural, not fixable by care: sub-county estimates rest on a **fixed decennial post-stratification**, so a given year's tract estimate assumes the tract's population is what the census measured; and the model *"does not consider any local policy or intervention effects"*, so by construction it cannot show one. The releases are not a series either — the **2024 release was the first on Census 2020 population and boundaries**, a measure vanished when the **BRFSS question changed in 2022**, and the 2020 vintage carries a COVID collection caveat the publisher asks users to weigh.

**The same disqualification lands on SVI, for a different reason.** SVI values are **percentile ranks relative to the set of tracts being compared** — a position in one year's field, not a level — and the publisher reviews and remaps variables at each release. ATSDR's own FAQ, read in full, **says nothing about comparing across years**. Silence is not permission.

**The ruling this §1 takes, and it changes what the design is built on:**

- **The change lane must be measured, not modelled.** In California that means **counted** published aggregates: CDPH's annual **Death Profiles by ZIP Code** and **Live Birth Profiles by ZIP Code** (counts by ZIP of residence, **under eleven masked** under the CHHS De-Identification Guidelines), CDPH's annual **County Health Status Profiles** (58 counties, age-adjusted rates with **95 % confidence limits**, ranked against Healthy People objectives), HCAI's annually aggregated **emergency-department and inpatient utilisation by patient ZIP**, and County Health Rankings' **fifteen trend measures** at county.
- **PLACES and SVI stay in the app, demoted to context at a single vintage** — the *what was the level here* backdrop, PLACES always with its 95 % CI, SVI always as a rank inside its own year. **Neither is ever the thing that moved.** This supersedes the lane sketch earlier in this file.
- **ACS supplies demographic context only across non-overlapping five-year periods** — 2015–2019 against 2020–2024, never 2019–2023 against 2020–2024.
- **The vintage rule the app lives by.** A change is rendered only between two vintages the publisher itself calls comparable. Where the publisher says no, or says nothing, the measure renders as a **level with its vintage**, and the app states why it is not shown as a change. **A measure that cannot be compared is not quietly dropped — it is shown as a level, with the reason.**
- **The geography follows the publisher, not the organisation.** The footprint is read at whatever unit the chosen measure is published at — ZIP for the vital-statistics lanes, county for the profile and ranking lanes. The organisation's footprint is snapped **up** to those units, never the measures **down** to the footprint.

**This reshapes the design without invalidating the solution.** The app is still a scroll story over a pinned map stage, still retrospective, still built on the comparison read. What changes is which measures it may put in front of a funder, and at what geography — and the honest set turns out to be smaller, coarser and **countable**, which is a stronger position than the modelled set it started from.

### 1.j The market mismatch, said plainly

**This category's verified market is US-California, because that is where the health data can be *proved* — not because the buyer is necessarily there.** For this solution the mismatch is real but mild, and it runs in the product's favour rather than against it. The **evidence** is Californian by necessity: the measured, sub-county, annually published lanes this app now depends on are state publications, and the statutory annual deadline that gives the app its clock — a community benefits plan filed with the state and posted publicly every year, over a needs assessment refreshed every three — is a Californian statute. The **buyer** is not Californian by necessity: a funder, a board and a programme officer sit wherever the money does, and the federal obligations behind the same document apply nationally. **Say so on the face of the product:** the method is general, the data behind the shipped build is California's, and the app names the state whose figures are on screen.

**Language, recorded rather than acted on.** This study is **English only**, LTR, with no language switcher, no bilingual labels and no promise of a bilingual audience anywhere in the design. The research did surface one audience question worth recording: a **community-facing** rendering of this same artefact — shown to the residents of the places being discussed rather than to a funder — would plausibly need Spanish in California. **That is an out-of-scope finding for an allocation pass, not a §1 decision, and nothing in this recipe acts on it.** The reader this app is built for reads the funder's language, and that settles the shipped build.

### 1.k The ceiling — what no app in this family may claim, applied here

**Inherited, unchanged:** a geographic screen and never a certification, an evaluation or a legal determination · a model-based estimate carries its interval, and a geography the model does not cover reads **"no estimate"**, never `0` · a suppressed cell says **"suppressed"** on screen and in every export · a generated lane is labelled generated wherever it appears and is never mixed into a measured figure · read-only throughout · never truncate silently — a cap says what it measured and offers to measure the rest.

**Specific to this application, and all four load-bearing:**

1. **Attribution is not causation, and here it is not even correlation done carefully.** Two published measures moving differently across two sets of places is a **screen**, and three specific things stand between that screen and a finding. **Organisations choose where they work, and they choose where need is worst** — so the worked set starts further from the mean and drifts back toward it whether or not anyone does anything. **A difference between two changes means something only if the two sets were moving together before the work began** — so the app renders the **pre-period** for both sets rather than assuming it, and a pair that was already diverging is shown as already diverging. And **the framework this solution is published against says the credit is not available**: a single programme, agency or service system cannot take sole responsibility, or credit, for a result. Every screen and every export says so.
2. **The comparison set is a choice, and the choice moves the answer.** The app never picks one silently. The rule that built the comparison set is named on screen, the number of units it contains is shown beside the number in the footprint, and changing the rule visibly changes the number. A comparison set assembled to flatter is the single failure this product could not survive, and the defence against it is that the rule is always visible.
3. **A flat line is a finding, and it is rendered as one.** The federal reporting rule requires an explanation when goals were not met, and the impact framework requires a story behind the curve whichever way the curve went. An app that only lights up when the number is good is a fundraising instrument, not a reporting one.
4. **The measures and the footprint sit on different clocks, and both clocks are shown.** Vital statistics, utilisation aggregates and ranking releases arrive on their own lags; the programme year is the organisation's. **The app never presents a measure vintage as if it were the programme year**, and every figure carries the vintage of its own lane.

**And one limit specific to the coarsening.** Because the geography follows the publisher, a footprint smaller than the published unit is **not measurable by this app at all** — a programme working three blocks cannot be read against a ZIP-code death count, and the app says so rather than rendering the ZIP as though it were the programme. That is a real ceiling on who this product serves: it answers for organisations whose footprint is at least as large as the unit its measure is published at, and it **refuses the question** for organisations whose footprint is smaller.

### 1.l Verdict

**The solution survives, reshaped rather than merely confirmed.** The purpose sentence, the buyer, the tempo and the comparison read all stand exactly as ruled, and the business case is stronger than the scaffold assumed — the two halves of this number sit in public, split between two camps of incumbent products, and the sector's dominant impact rating contains no geography at all. What does not survive is the **data lane the scaffold sketched**: CDC PLACES is disqualified as the change measure by its own publisher, SVI with it, and the change lane moves onto counted California publications read at the geography those publications use.

---

## 1.1 Sibling collisions — what this app may not do, and why

*Standalone prose, and deliberately so: a reader of this recipe cannot open the files that would explain a cross-reference, so every boundary below is stated rather than cited. This is the finished form of the ruling recorded earlier in this file.*

**A shipped application in this product family owns coverage-against-a-standard, and five devices with it.** That application asks, for a service line and the standard that actually applies, how many people are outside it and where they are. Its protagonist is a **cumulative distribution of population against a travel measure, with the governing rule drawn onto it as a draggable rule** that a reader moves by hand to re-read a deficit. Beside it sits a **"who's outside" cohort list** — the named list of places and populations on the far side of that rule, adopted row by row into the map and back. It answers a **closure** question on its own page: remove a facility from supply, and read the same measure before, after, and who moves. It produces a **hearing packet**: a printable, dark-on-white evidence document generated from the app's live state, carrying the finding, the threshold and its authority, the bands, the cohort with its intervals, the provenance and the limits. And it measures from **population-anchored origins** — population-weighted settlement anchors rather than area centroids — badging every number that choice touches.

**None of those five may be reused here, in any skin, at any scale.** Concretely, this application must not lead with a draggable threshold on a distribution; must not render a "how many people are beyond X" curve; must not make a named cohort-of-the-excluded its signature list; must not re-answer what removing a facility does to a travel measure; and must not generate a hearing-style evidence document as its centrepiece.

**Two of those bite hardest here, and both are settled explicitly.**

*The hearing packet.* This application has a printable output and it is meant to be printed — that is most of the point. **But its printable output is an annual-report section**: continuous prose with the map stage and the figures set into it, in the register of a document a board reads and a programme officer files. **It is not a finding-plus-authority-plus-cohort-plus-provenance dossier assembled from live state.** It carries no threshold and no authority for one, it is not organised as evidence for a hearing, and it never borrows that document's dark-on-white evidentiary styling. An export is fine. An export shaped as that packet is not.

*The curve.* This application legitimately draws a **line over time** — the framework it answers to asks for exactly that: a historic baseline with a forecast, and the story behind it. That is not the reserved device, and the difference is not a matter of degree. **The reserved curve is a cumulative distribution of population against a travel measure with a movable rule on it; this app's line is one measured indicator against calendar years, with no rule, nothing draggable, and no population-beyond-a-threshold reading anywhere on it.** To keep that unambiguous: **this application has no travel axis at all** — no ring, no isochrone, no drive time, no distance, no population-to-provider ratio — so there is no distance on which a threshold could hang and no deficit a threshold could define. The collision is settled at the root rather than at the surface.

**A sibling owns the live operational picture of a response.** That application asks, during a response, which sector-by-place cells nobody is covering, measured against counted need; its stat strip recomputes on every pan and zoom, and its protagonist is an absence that is open **now**. **This application is retrospective, always.** It renders **no live operational state**, ships **no extent-recomputing coverage strip** of any kind, and builds **no sector-gap surface**. Nothing in it recomputes because the map moved: the map stage changes because a reader scrolled into a section written in advance, and the figures in that section belong to that section. The axis between the two is operational-now against retrospective-for-funders, and either violation collapses the pair — so the refusal is absolute rather than a matter of emphasis. In the other direction, that sibling ships no year-over-year comparison and no narrative sections, and this app does not borrow its instrumentation to compensate.

**A sibling owns outcome-versus-expected across every tract.** That application asks which places are worse than their vulnerability alone predicts, and whether that difference is separable from noise; its signature loop is **brushing a residual distribution** so that map and sibling charts cross-filter, with a band crossing zero rendered as *not separable*. **This application builds no scatter-brush and no residual, and the distinction is substantive rather than cosmetic.** That sibling's axis is one measure against a **modelled expectation** at a **single point in time**, computed for **every** tract in the state. This app's axis is one measure's **change between two vintages**, conditioned entirely on **whether an organisation worked there** — a cut that does not exist for a place no organisation touched, and a comparison that sibling's residual cannot express. There is no brushable distribution here, no cross-filtering chart rail, and no residual as protagonist; and this app never renders a predicted-versus-observed gap for a place, because that is the other application's number.

**A sibling owns health-sector capability under a scenario.** That application asks where the health system breaks first if a surge of a chosen size arrives, on a planning clock, reading licensed capability as an indicator board. **This application has no scenario control, no multiplier, no break-point list and no capability indicator board.** It looks only backward, at what was published, and it never asks what would happen — a forward-looking control of any kind would put it on that sibling's clock.

**A sibling owns the designation register.** That application scopes published designations by discipline, score band and expiry window, accumulates matching records into a **selection tray** that persists as the scope changes, and exports the tray as an evidence register. **This application has no selection tray and no accumulating basket.** Its navigation is **the scroll**: sections advance in a written order, and there is no state a reader builds up by picking things. It renders no designation polygon as a primary layer and produces no register of records.

**A sibling owns the two-count divergence, and it is the closest call in this set.** That application puts **counted need** and **funded inventory** side by side as two synced panes over the same geography — one legend, one class-break set, extents locked together — stepping through subpopulation and project type, and reads out the **divergence between two different published counts**. The surface similarity is obvious: both apps set two things beside each other and name a gap. **They are held apart on what the two things are, and the devices follow from it.** That sibling compares **two different measures at one time**; this app compares **one measure at two times**, split by a footprint. So, concretely: **no swipe, no two synced panes, no locked-extent pair, no shared-legend comparison, and no divergence readout between two different counts.** This application's comparison happens **inside one measure**, on one map stage, in prose, as a reader scrolls.

**Two siblings own the facility and the portfolio, and neither shape appears here.** One opens a single facility's record as a two-sided ledger of licensed capability and utilisation against an observed origin distribution; the other ranks candidate capacity additions #1..N and decomposes each into what it wins and what it takes from the group's own sites. **This application never profiles a facility, never derives a catchment, never ranks anything, and never produces an investment case.** Its unit is an administrative area, its verb is *changed*, and its reader is not buying anything.

**One boundary that is not a sibling but behaves like one.** The dominant product outside this family for a non-profit's annual story is a narrative map-and-scroll builder — sidecar sections, map tours, timelines and charts laid over the organisation's own data, to tell the story of a community. It owns this application's **silhouette** entirely, and there is no point pretending otherwise. **What separates them is that it presents and this app computes.** That product makes no comparison, reads no change, states no uncertainty and cites no vintage; this one puts the arithmetic, the two vintages, the comparison rule, the intervals and the suppression on the same screen as the claim, and withholds the causal reading in writing. **If the arithmetic ever leaves the screen, this application is that product with a different logo** — which is why the numbers, their limits and their sources are not an appendix here but the body of the page.

---

## 2. UI design spec

**Template: `scroll-story` — Scroll Story / Sidecar** (`scrollingStoryTemplate`). Binding, and written out
below so that a builder never needs to look the id up.

### 2.0 What the build binds, and what the data ruled out

§1 ruled the change lane onto **counted** California publications and named CDPH's **Death Profiles by ZIP
Code** and **Live Birth Profiles by ZIP Code** first. §4 could not reach them: `data.ca.gov` and
`data.chhs.ca.gov` return **HTTP 403 with the body `error code: 1009`** to `curl`, to a Chrome user agent
and to the CKAN API alike (§4.5, **MI-14**). That is a Cloudflare client-geography rule rather than a bot
rule, so the lane is reachable from inside California and not from here — which makes it exactly the kind
of source that **may not be assumed**. Nothing is generated in its place. **The ZIP-grain lane renders
empty with its citation, and the app says on screen that it is empty and why.**

What the build binds instead is the one published series in this substrate whose publisher **states its
own comparability inside the data**: **County Health Rankings & Roadmaps' 2025 trend file**, whose
`trendbreak` column is documented as *"a flag to indicate that the year of the estimate represents the
start of a new trend. The data from that point forward should not be used with prior years of data to
estimate trends"* (§4.2). §1 asked for two vintages the publisher itself calls comparable; this file is
that sentence, as a column.

**Three consequences, and they are the design.**

1. **The grain is the county.** The comparable series is published at county and nowhere finer, so the
   footprint is read at county. §1's ceiling now bites in a stated place: **an organisation whose footprint
   is smaller than a county cannot be answered by this app**, and the app refuses the question rather than
   rendering a county as though it were the programme.
2. **One measure carries the full apparatus, and the app says so.** Of the 15 measures in the comparable
   series, **exactly one** — *Premature death* (years of potential life lost before 75, per 100,000,
   age-adjusted) — carries a change, a **95 % confidence interval on every county**, a denominator, and the
   publisher's own break flags. Six more are rates with real precision but **no interval in the comparable
   file**. The remaining eight are **proportions rounded to two decimal places** — `Uninsured children` has
   **four distinct values across all 58 California counties** — so a change read on them is arithmetic on
   rounding (§4.2, **MI-8**). Those eight render as **levels with the reason**, exactly as §1 required, and
   never as a change.
3. **Every numeral is computed at build time, from the snapshot, and asserted.** Not because live is hard,
   but because the shipped core gives a `layers.json`-bound data source **no rows** (§4.7, **MI-18**), so a
   `kpi` with `stat` over an operational layer renders a confident **`0`**. The build script writes the
   figures into the layout and §6.1 recomputes every one of them from the snapshot. Nothing on screen is
   typed by hand.

**The worked example this recipe ships.** A generated non-profit working in **12 California counties**,
drawn under all four synthesis conditions (§4.6), read on *Premature death* between the publisher's
**2013–2015** and **2018–2020** spans, against three named comparison rules. Every number in §2 below is
reproducible from §4.

### 2.1 The signature loop — the thing that *is* the app

> **Advance the story. The pinned map stage changes state under it — and at the section that matters,
> the reader changes the comparison rule and watches the app's own headline number move from
> `+337.1` to `+378.9` to `+15.5`.**

That is the whole interaction model. There is no threshold to drag, no scenario, no extent that recomputes,
no incident to select, no tray to fill and nothing that advances on its own. The story runs in a written
order; the only thing a reader chooses is **which comparison they are being shown**, and the app makes that
choice visibly change the answer.

**The number that is new — `THE DIFFERENTIAL MOVE`.** For one published, measured indicator, the change
between two of the publisher's own comparable spans across the counties where the organisation worked, set
beside the change over the same two spans across a comparison set built by a **named** rule — both carrying
their own suppression, both drawn from a balanced panel, and the causal claim **withheld in writing on the
same screen**.

*Premature death — years of potential life lost before age 75 per 100,000, age-adjusted. County Health
Rankings & Roadmaps 2025 trend file. Median county value; counties present in **both** spans only.*

| | 2013–2015 | 2018–2020 | change | n |
|---|---:|---:|---:|---:|
| **Where the organisation worked** | 7,592.6 | 8,620.4 | **+1,027.9** | 11 of 12 |
| **Comparison — the rest of California** | 5,700.9 | 6,391.7 | **+690.8** | 46 of 46 |
| **THE DIFFERENTIAL MOVE** | | | **+337.1** | |

**Alpine County is in the footprint and is not in that arithmetic.** It has no published value for the
2013–2015 span, and it carries the publisher's **Unreliable** flag in the 2025 annual release (§4.2,
**MI-9**). It renders as **"suppressed — not published for this span"** on the map, in the table, in the
popup and in every export, it is named in the caption as *11 of 12 counties measured*, and it is **never
rendered as zero and never silently dropped**.

**The three comparison rules, and what each does to the answer.**

| Rule, as it is named on screen | Comparison set | Its change | The differential move |
|---|---:|---:|---:|
| **A · The rest of California** | 46 counties | +690.8 | **+337.1** |
| **B · Counties whose 2013–2015 level was inside the footprint's own range (6,592–11,667)** | 14 counties | +649.0 | **+378.9** |
| **C · The other counties in the worst quartile of published child poverty** | 2 counties — Imperial, Glenn | +1,012.4 | **+15.5** |

**A twenty-two-fold swing, from changing nothing but the comparison.** This is not a weakness the app
apologises for; it is the product. A comparison set assembled to flatter is the single failure this
application could not survive, and the defence is that the rule is always named, its membership is always
listed, and switching it is a control the reader can reach.

**And the pre-period says the two sets were already diverging.** Over the previous five-year step —
2008–2010 to 2013–2015, both spans the publisher calls comparable — the footprint moved **−38.1** and the
comparison moved **−107.6**: a differential of **+69.5** *before the programme year being reported on*.
Read further back and it is not a wobble: the gap between the two medians was **+1,277.4** in 1997–1999 and
**+1,891.7** by 2013–2015. **The app draws all 24 spans**, and the reader sees the main-period difference
sitting inside a 27-year drift.

**The section that must exist, and does: a flat line is a finding.** Both sets got **worse** on this
measure. The app does not hide that, does not reframe it, and states in the same breath that a rising YPLL
rate across a whole state between 2013–2015 and 2018–2020 is not evidence that anybody's programme harmed
anybody — it is what the published series records, for reasons the series cannot separate.

### 2.2 The inlined layout skeleton — desktop

A single **scroll page**, light, editorial, one column of prose at reading width beside a **pinned map
stage** that stays put while the story moves. Header present and slim. Nothing floats over the map.

```
┌ HEADER (persistent) ─────────────────────────────────────────────────────────────────────────┐
│  Mission Impact Map · One measure, two vintages, two sets of counties        [ light / dark ] │
└──────────────────────────────────────────────────────────────────────────────────────────────┘
┌ HERO (full width, animate: fade) ────────────────────────────────────────────────────────────┐
│   Where we worked, and what moved                                                            │
│   A geographic screen, not an evaluation. Two published measures moving differently in two    │
│   sets of places is a screen. This page never claims an effect, and never claims credit.     │
└──────────────────────────────────────────────────────────────────────────────────────────────┘
┌ BODY — row; responsive.small collapses to a column ──────────────────────────────────────────┐
│ ┌ NARRATIVE RAIL (44 %) — a `views` node, nav:"slides" ──┐ ┌ STAGE (56 %) — position:sticky ┐ │
│ │  ◀ Back            3 of 8             Next ▶           │ │ ┌──────────────────────────────┐│ │
│ │                                                        │ │ │                              ││ │
│ │  3 · THE MEASURE                                       │ │ │   PINNED MAP — 58 California ││ │
│ │  Premature death — years of potential life lost        │ │ │   counties. The section       ││ │
│ │  before 75, per 100,000, age-adjusted. Published by    │ │ │   changes what is painted:    ││ │
│ │  County Health Rankings & Roadmaps, 2025 release,      │ │ │   the footprint · the         ││ │
│ │  from NCHS mortality files.                            │ │ │   comparison set · the change ││ │
│ │                                                        │ │ │                              ││ │
│ │  ┌ 7,592.6 ┐ ┌ 8,620.4 ┐ ┌ +1,027.9 ┐                  │ │ │                    ┌────────┐││ │
│ │  │ 2013-15 │ │ 2018-20 │ │  change  │   ← per-section  │ │ │                    │ KEY    │││ │
│ │  └─────────┘ └─────────┘ └──────────┘      numerals    │ │ │                    │■ worked│││ │
│ │                                                        │ │ │                    │■ compar│││ │
│ │  [ the 24-span line — footprint vs comparison ]        │ │ │                    │▨ not in│││ │
│ │  ▲ trend break 2004-2006   ▲ trend break 2019-2021     │ │ │                    │▧ suppr.│││ │
│ │                                                        │ │ └──────────────────────────────┘│ │
│ │  ─────────────────────────────────────────────────     │ │ ┌ THE READING (under the map) ─┐│ │
│ │  Section 6 only:                                       │ │ │ THE DIFFERENTIAL MOVE        ││ │
│ │  Which comparison are you being shown?                 │ │ │        +337.1                ││ │
│ │  [ A · rest of California ] [ B · same starting band ] │ │ │ years of potential life lost  ││ │
│ │  [ C · other worst-quartile child-poverty counties ]   │ │ │ per 100,000, 2013-15 → 2018-20││ │
│ │  Rule A · 46 counties · named on screen, always        │ │ │ Rule A · 46 comparison counties││ │
│ └────────────────────────────────────────────────────────┘ │ │ NOT an effect. NOT causation. ││ │
│                                                            │ └──────────────────────────────┘│ │
│                                                            └─────────────────────────────────┘ │
└──────────────────────────────────────────────────────────────────────────────────────────────┘
┌ THE ANNUAL-REPORT SECTION (full width, below the story) ─────────────────────────────────────┐
│  County table — 58 rows, every one carrying its two spans, its change, its interval, its      │
│  publisher flag, its role under the rule in force, and its vintages.  "58 of 58 shown"        │
│  [ Export CSV ]  [ Export GeoJSON ]  [ Compose PDF ]  [ Share this reading ]                  │
└──────────────────────────────────────────────────────────────────────────────────────────────┘
┌ FOOTER (persistent) ─────────────────────────────────────────────────────────────────────────┐
│  Change: County Health Rankings & Roadmaps 2025 trend file, retrieved 2026-08-25 · Level      │
│  context: CDC PLACES 2025 release (model-based, 95 % CI) · Boundaries: CA Dept of Finance /   │
│  California state geoportal · Programme footprint: GENERATED, seeded, labelled · ZIP-grain    │
│  vital statistics: NOT AVAILABLE — see the note in section 8                                  │
└──────────────────────────────────────────────────────────────────────────────────────────────┘
```

**Phone (`small`).** The body row collapses to a column: the map stage moves **above** the narrative rail
and keeps `position:sticky` at a reduced height (44 vh), so the reader still sees the stage change as the
section advances. The per-section numerals become a two-column grid and **none is dropped** — dropping the
`n of 12` counter and keeping the headline is the failure mode this app is most exposed to. The key
collapses into the map-controls drawer. The county table scrolls horizontally inside its own container.

**Why this silhouette and not another.** Three were considered.

- *A two-pane compare — the footprint beside the comparison set, extents locked* was rejected twice over:
  it is a sibling's device outright, and differencing two choropleths invites the reader to do the
  arithmetic by eye, which is precisely the arithmetic this app exists to do carefully and caption.
- *A dashboard — KPI strip, boxed map, a chart rail* was rejected because the numbers here are not
  monitorable. They move once a year, they need three paragraphs of qualification each, and a KPI strip is
  a shape that says *watch this*. It also puts the app in the crowded dashboard family where three siblings
  already sit.
- **The scroll story wins** because the honest form of this answer is an *argument*, not a readout: the
  footprint, then the comparison rule, then the pre-period, then the difference, then the limits — in that
  order, because any other order lets a reader take the number without the caveat. The pinned stage is what
  keeps it a map product rather than a memo: the geography is continuously present while the argument is
  made over it.

**And the boundary against the product that owns this silhouette.** The dominant non-profit story-map
builder owns the shape entirely. **What separates them is that it presents and this computes.** That
product makes no comparison, reads no change, states no uncertainty and cites no vintage. Here the
arithmetic, both spans, the comparison rule, the intervals, the suppression and the withheld causal claim
sit **on the same screen as the number** — which is why they are the body of this page and not an appendix.

### 2.3 The `AppLayout` sketch

Widget ids are the connection endpoints. `config: { "$ref": "layers.json" }` is the map spec of §5.3.
Numerals are written by `build-sets.mjs` (§5.2) and asserted in §6.1 — **none is typed by hand.**

```jsonc
{
  "version": "1",
  "theme": { /* §2.5 */ },
  "splash": {
    "title": "A screen, not an evaluation",
    "body": "This page sets the change in one published measure where an organisation worked beside the change in the same measure where it did not. That is a geographic screen. It is not an evaluation, not an attribution, not a certification and not a legal or funding determination — a single programme, agency or service system cannot take sole responsibility, or credit, for a population result. The programme footprint on this page is GENERATED and labelled; the measured lanes are never generated and the two are never mixed in one figure.",
    "dismissible": true,
    "once": false
  },
  "pages": [{
    "id": "story",
    "title": "Mission Impact Map",
    "type": "scroll",
    "header": { "kind": "row", "gap": 12, "style": { "alignItems": "center", "padding": "10px 20px" },
      "children": [
        { "kind": "widget", "widget": { "type": "text", "props": { "content": "Mission Impact Map", "as": "h4" } } },
        { "kind": "widget", "widget": { "type": "text",
            "props": { "content": "One measure, two vintages, two sets of counties",
                       "style": { "opacity": "0.72" } } } },
        { "kind": "widget", "widget": { "id": "theme", "type": "theme-switch", "props": { "initial": "light" } } }
      ] },
    "footer": { "kind": "widget", "widget": { "id": "provenance", "type": "text",
      "props": { "content": "Change: County Health Rankings & Roadmaps 2025 trend file (retrieved 2026-08-25) · Level context: CDC PLACES 2025 release — model-based, 95% CI · Boundaries: California state geoportal, CA Dept of Finance · Programme footprint: GENERATED, seeded, labelled · ZIP-grain vital statistics: NOT AVAILABLE (see section 8)",
                 "style": { "fontSize": "12px", "opacity": "0.78", "padding": "14px 20px" } } } },

    "root": { "kind": "column", "gap": 0, "style": { "maxWidth": "1240px", "margin": "0 auto" },
      "children": [

        { "kind": "section", "animate": "fade", "gap": 10, "style": { "padding": "56px 24px 24px" },
          "children": [
            { "kind": "widget", "widget": { "type": "text", "props": { "content": "Where we worked, and what moved", "as": "h1" } } },
            { "kind": "widget", "widget": { "type": "text",
                "props": { "content": "A geographic screen, not an evaluation. Two published measures moving differently in two sets of places is a screen — this page never claims an effect and never claims credit.",
                           "style": { "fontSize": "17px", "maxWidth": "62ch" } } } }
          ] },

        { "kind": "row", "gap": 24, "style": { "padding": "0 24px 40px", "alignItems": "flex-start" },
          "responsive": { "small": { "kind": "column", "gap": 16 } },
          "children": [

            /* ---- the narrative rail: the story, in a written order ---- */
            { "kind": "column", "gap": 0, "style": { "flex": "0 0 44%", "minWidth": "0" },
              "responsive": { "small": { "style": { "flex": "1 1 auto", "order": "2" } } },
              "children": [ {
                "kind": "views", "nav": "slides", "animate": "fade",
                "views": [

                  { "id": "s1-footprint", "title": "Where the organisation worked",
                    "mapState": { "viewpoint": { "center": [-119.6, 37.2], "zoom": 5.4 },
                                  "definitionExpression": { "sets": "rule = 'A'", "change": "1=0" },
                                  "activeLayers": ["sets"] },
                    "content": { "kind": "column", "gap": 12, "style": { "padding": "16px 4px" }, "children": [
                      { "kind": "widget", "widget": { "type": "text", "props": { "content": "1 · Where the organisation worked", "as": "h3" } } },
                      { "kind": "widget", "widget": { "type": "text", "props": { "content": "Twelve California counties, over the reporting year. The footprint reaches this page as one row per county — did the organisation work here — and nothing else. No beneficiary rows, no participant identifiers, no demographics, no addresses." } } },
                      { "kind": "widget", "widget": { "id": "gen-note", "type": "text",
                          "props": { "content": "GENERATED LANE — the programme footprint on this page is generated, not measured: seeded (20260825), drawn from a published aggregate rather than from geometry, and filtered so it can only attach to a real county. It is labelled wherever it appears and is never mixed into a measured figure.",
                                     "style": { "fontSize": "13px", "padding": "10px 12px", "borderRadius": "8px",
                                                "border": "1px dashed var(--strata-warning)", "color": "var(--strata-warning)" } } } },
                      { "kind": "grid", "columns": 3, "gap": 10, "children": [
                        { "kind": "widget", "widget": { "id": "k-foot-n", "type": "kpi", "props": { "label": "Counties worked in", "value": 12 } } },
                        { "kind": "widget", "widget": { "id": "k-comp-n", "type": "kpi", "props": { "label": "Counties not worked in", "value": 46 } } },
                        { "kind": "widget", "widget": { "id": "k-grain", "type": "kpi", "props": { "label": "Reporting grain", "value": "County" } } }
                      ] },
                      { "kind": "widget", "widget": { "type": "text",
                          "props": { "content": "The grain is the publisher's, not the organisation's. The comparable series is published at county and nowhere finer, so the footprint is read at county. A programme working three blocks cannot be read against a county measure, and this app refuses that question rather than answering it badly.",
                                     "style": { "fontSize": "13px", "opacity": "0.8" } } } }
                    ] } },

                  { "id": "s2-measure", "title": "The measure",
                    "mapState": { "definitionExpression": { "sets": "1=0", "change": "span_pair = '2013-2015>2018-2020'" },
                                  "activeLayers": ["change"] },
                    "content": { "kind": "column", "gap": 12, "style": { "padding": "16px 4px" }, "children": [
                      { "kind": "widget", "widget": { "type": "text", "props": { "content": "2 · The measure, and why it is this one", "as": "h3" } } },
                      { "kind": "widget", "widget": { "type": "text", "props": { "content": "Premature death — years of potential life lost before age 75 per 100,000 population, age-adjusted — published by County Health Rankings & Roadmaps from National Center for Health Statistics mortality files. Of the fifteen measures in the publisher's comparable series it is the only one that carries a change, a 95% confidence interval on every county, a denominator, and the publisher's own break flags." } } },
                      { "kind": "grid", "columns": 3, "gap": 10, "children": [
                        { "kind": "widget", "widget": { "id": "k-base", "type": "kpi", "props": { "label": "2013–2015 · footprint median", "value": "7,592.6", "unit": "per 100k" } } },
                        { "kind": "widget", "widget": { "id": "k-end", "type": "kpi", "props": { "label": "2018–2020 · footprint median", "value": "8,620.4", "unit": "per 100k" } } },
                        { "kind": "widget", "widget": { "id": "k-foot-change", "type": "kpi", "props": { "label": "Footprint change", "value": "+1,027.9", "status": "warn" } } }
                      ] },
                      { "kind": "widget", "widget": { "id": "sup-note", "type": "text",
                          "props": { "content": "Alpine County is in the footprint and is not in that arithmetic: the publisher does not publish a 2013–2015 value for it, and flags its most recent value Unreliable. It renders as \"suppressed — not published for this span\" on the map, in the table, in the popup and in every export. Measured on 11 of 12 counties.",
                                     "style": { "fontSize": "13px", "color": "var(--strata-secondary)" } } } }
                    ] } },

                  { "id": "s3-preperiod", "title": "Were they moving together before?",
                    "mapState": { "definitionExpression": { "sets": "1=0", "change": "span_pair = '2008-2010>2013-2015'" } },
                    "content": { "kind": "column", "gap": 12, "style": { "padding": "16px 4px" }, "children": [
                      { "kind": "widget", "widget": { "type": "text", "props": { "content": "3 · Were the two sets moving together before the work began?", "as": "h3" } } },
                      { "kind": "widget", "widget": { "type": "text", "props": { "content": "A difference between two changes means something only if the two sets were moving together beforehand. They were not. Over the previous comparable step the footprint moved −38.1 and the comparison moved −107.6 — a differential of +69.5 before the reporting year. Read the whole series and the gap has been widening since 1997." } } },
                      { "kind": "grid", "columns": 3, "gap": 10, "children": [
                        { "kind": "widget", "widget": { "id": "k-pre-f", "type": "kpi", "props": { "label": "Footprint, pre-period", "value": "−38.1" } } },
                        { "kind": "widget", "widget": { "id": "k-pre-c", "type": "kpi", "props": { "label": "Comparison, pre-period", "value": "−107.6" } } },
                        { "kind": "widget", "widget": { "id": "k-pre-d", "type": "kpi", "props": { "label": "Pre-period differential", "value": "+69.5", "status": "warn" } } }
                      ] },
                      { "kind": "widget", "widget": { "id": "series", "type": "chart",
                          "props": { "charts": [
                            { "id": "gap", "title": "The gap between the two medians, 1997–1999 → 2020–2022 (per 100,000). ▲ = the publisher's own trend break", "kind": "line", "data": [] },
                            { "id": "levels-foot", "title": "Footprint median, all 24 spans", "kind": "line", "data": [] },
                            { "id": "levels-comp", "title": "Comparison median, all 24 spans", "kind": "line", "data": [] }
                          ] } } },
                      { "kind": "widget", "widget": { "type": "text",
                          "props": { "content": "Organisations choose where they work, and they choose where need is worst — so a footprint starts further from the mean and drifts back toward it whether or not anyone does anything. This section exists so that a reader can see that happening rather than take the next number on trust.",
                                     "style": { "fontSize": "13px", "opacity": "0.8" } } } }
                    ] } },

                  { "id": "s4-difference", "title": "The differential move",
                    "mapState": { "definitionExpression": { "sets": "1=0", "change": "span_pair = '2013-2015>2018-2020'" } },
                    "content": { "kind": "column", "gap": 12, "style": { "padding": "16px 4px" }, "children": [
                      { "kind": "widget", "widget": { "type": "text", "props": { "content": "4 · The differential move", "as": "h3" } } },
                      { "kind": "widget", "widget": { "id": "k-difference", "type": "kpi",
                          "props": { "label": "THE DIFFERENTIAL MOVE · Rule A · 46 comparison counties",
                                     "value": "+337.1", "unit": "YPLL per 100,000", "status": "warn" } } },
                      { "kind": "widget", "widget": { "id": "bars", "type": "stacked-bar",
                          "props": { "title": "Change by county, 2013–2015 → 2018–2020 (footprint)", "horizontal": true, "series": [] } } },
                      { "kind": "widget", "widget": { "id": "withheld", "type": "text",
                          "props": { "content": "This is a difference between two observed changes. It is NOT an effect, NOT an impact, NOT a result attributable to the organisation and NOT a return on anything. A single programme, agency or service system cannot take sole responsibility, or credit, for a population result.",
                                     "style": { "fontWeight": "600", "padding": "12px 14px", "borderRadius": "8px",
                                                "border": "1px solid var(--strata-border)" } } } }
                    ] } },

                  { "id": "s5-rule", "title": "Which comparison are you being shown?",
                    "mapState": { "definitionExpression": { "sets": "rule = 'A'", "change": "1=0" },
                                  "activeLayers": ["sets"] },
                    "content": { "kind": "column", "gap": 12, "style": { "padding": "16px 4px" }, "children": [
                      { "kind": "widget", "widget": { "type": "text", "props": { "content": "5 · Which comparison are you being shown?", "as": "h3" } } },
                      { "kind": "widget", "widget": { "type": "text", "props": { "content": "The comparison set is a choice, and the choice moves the answer. This app never picks one silently: the rule is named on screen, its membership is listed, and changing it visibly changes the number." } } },
                      { "kind": "flow-row", "gap": 8, "children": [
                        { "kind": "widget", "widget": { "id": "rule-a", "type": "button", "props": { "label": "A · The rest of California (46)", "value": "A", "variant": "primary" } } },
                        { "kind": "widget", "widget": { "id": "rule-b", "type": "button", "props": { "label": "B · Same 2013–2015 band (14)", "value": "B", "variant": "ghost" } } },
                        { "kind": "widget", "widget": { "id": "rule-c", "type": "button", "props": { "label": "C · Other worst-quartile child-poverty counties (2)", "value": "C", "variant": "ghost" } } }
                      ] },
                      { "kind": "grid", "columns": 3, "gap": 10, "children": [
                        { "kind": "widget", "widget": { "id": "k-rule-a", "type": "kpi", "props": { "label": "Rule A · differential", "value": "+337.1" } } },
                        { "kind": "widget", "widget": { "id": "k-rule-b", "type": "kpi", "props": { "label": "Rule B · differential", "value": "+378.9" } } },
                        { "kind": "widget", "widget": { "id": "k-rule-c", "type": "kpi", "props": { "label": "Rule C · differential", "value": "+15.5" } } }
                      ] },
                      { "kind": "widget", "widget": { "id": "rule-members", "type": "text",
                          "props": { "content": "Rule C is two counties — Imperial and Glenn. A two-county comparison is shown with its n on the face of it, because a differential computed against two counties is not the same object as one computed against forty-six, and the app will not let those two numbers look alike.",
                                     "style": { "fontSize": "13px", "opacity": "0.8" } } } }
                    ] } },

                  { "id": "s6-levels", "title": "What could not be shown as a change",
                    "mapState": { "definitionExpression": { "sets": "1=0", "change": "span_pair = '2013-2015>2018-2020'" } },
                    "content": { "kind": "column", "gap": 12, "style": { "padding": "16px 4px" }, "children": [
                      { "kind": "widget", "widget": { "type": "text", "props": { "content": "6 · What could not be shown as a change, and why", "as": "h3" } } },
                      { "kind": "widget", "widget": { "type": "text", "props": { "content": "A measure that cannot be compared is not quietly dropped here — it is shown as a level, with the reason. Eight of the publisher's fifteen measures are proportions rounded to two decimal places in the comparable file: Uninsured children takes four distinct values across all 58 California counties, so a change read on it would be arithmetic on rounding. Six more are rates with real precision but carry no interval in that file. One measure — the one on this page — carries the whole apparatus." } } },
                      { "kind": "widget", "widget": { "id": "levels-table", "type": "table",
                          "props": { "rows": [], "oidField": "OBJECTID",
                                     "columns": ["measure", "value_kind", "spans", "interval", "distinct_values_ca", "how_this_app_renders_it", "reason"],
                                     "resizable": true, "minWidth": 320 } } },
                      { "kind": "widget", "widget": { "id": "context-note", "type": "text",
                          "props": { "content": "Level context on the map popup comes from CDC PLACES, one vintage, always with its 95% confidence interval — and never as the thing that moved. The publisher's own methodology cautions against using PLACES estimates to assess change or evaluate intervention effects over time, and section 4 measures why: no year field in the service at all, releases that overlap by a data year, and a California tract universe that changes from 8,005 to 9,070 mid-series.",
                                     "style": { "fontSize": "13px", "opacity": "0.8" } } } }
                    ] } },

                  { "id": "s7-missing", "title": "What is not on this page",
                    "mapState": { "definitionExpression": { "sets": "1=0", "change": "1=0" } },
                    "content": { "kind": "column", "gap": 12, "style": { "padding": "16px 4px" }, "children": [
                      { "kind": "widget", "widget": { "type": "text", "props": { "content": "7 · What is not on this page", "as": "h3" } } },
                      { "kind": "widget", "widget": { "id": "empty-lane", "type": "placeholder",
                          "props": { "label": "ZIP-CODE VITAL STATISTICS — EMPTY. CDPH publishes counted deaths and live births by ZIP code of residence, masked under eleven. Both are hosted on data.ca.gov / data.chhs.ca.gov, which return HTTP 403 (error code 1009) to every machine fetch attempted for this build. Nothing has been generated in their place. A customer inside California can supply these files behind their own perimeter, and this lane fills.",
                                     "minHeight": 130 } } },
                      { "kind": "widget", "widget": { "type": "text",
                          "props": { "content": "Also absent, deliberately: any travel or distance measure · any live or operational state · any forward-looking scenario · any facility profile, ranking or investment case · any beneficiary, participant or person-level record, in any form.",
                                     "style": { "fontSize": "13px", "opacity": "0.8" } } } }
                    ] } },

                  { "id": "s8-limits", "title": "The limits, in full",
                    "mapState": { "viewpoint": { "center": [-119.6, 37.2], "zoom": 5.4 },
                                  "definitionExpression": { "sets": "rule = 'A'", "change": "1=0" } },
                    "content": { "kind": "column", "gap": 12, "style": { "padding": "16px 4px" }, "children": [
                      { "kind": "widget", "widget": { "type": "text", "props": { "content": "8 · The limits, in full", "as": "h3" } } },
                      { "kind": "widget", "widget": { "id": "limits", "type": "text",
                          "props": { "content": "1. Attribution is not causation, and here it is not even correlation done carefully. 2. The comparison set is a choice; the rule is named and switching it changes the answer by a factor of twenty-two on this page. 3. A flat line — or a worse line — is a finding, and it is rendered as one. 4. The measures and the footprint sit on different clocks, and every figure carries the vintage of its own lane. 5. A footprint smaller than a county cannot be answered by this app at all. 6. The programme footprint is generated; the measured lanes are not; the two are never mixed in one figure." } } },
                      { "kind": "widget", "widget": { "id": "detail", "type": "feature-info",
                          "props": { "title": "County detail", "emptyText": "Select a county on the map or in the table below." } } }
                    ] } }
                ] } ] },

            /* ---- the pinned stage ---- */
            { "kind": "column", "gap": 12,
              "style": { "flex": "1 1 56%", "position": "sticky", "top": "16px", "minWidth": "0" },
              "responsive": { "small": { "style": { "flex": "1 1 auto", "order": "1", "position": "sticky", "top": "0" } } },
              "children": [
                { "kind": "section", "mode": "fixed",
                  "style": { "height": "62vh", "borderRadius": "12px", "overflow": "hidden",
                             "border": "1px solid var(--strata-border)" },
                  "responsive": { "small": { "style": { "height": "44vh" } } },
                  "children": [
                    { "kind": "widget", "widget": { "id": "stage", "type": "map",
                        "props": { "config": { "$ref": "layers.json" },
                                   /* the standard map controls: the fixed cluster, resizable drawers,
                                      Esc = popup → panels → app. No tools. */
                                   "mapControls": { "scale": true,
                                                    "basemap": { "theme": { "light": "vt-gray", "dark": "vt-gray-dark" } } } } } }
                  ] },
                { "kind": "card", "gap": 8, "style": { "padding": "14px 16px" }, "children": [
                  { "kind": "widget", "widget": { "id": "reading", "type": "kpi",
                      "props": { "label": "THE DIFFERENTIAL MOVE · years of potential life lost per 100,000 · 2013–2015 → 2018–2020",
                                 "value": "+337.1", "status": "warn" } } },
                  { "kind": "widget", "widget": { "id": "reading-basis", "type": "text",
                      "props": { "content": "Rule A · 46 comparison counties · median county value, counties present in both spans · 11 of 12 footprint counties measured (Alpine suppressed) · a screen, NOT an evaluation and NOT an attribution.",
                                 "style": { "fontSize": "12px", "opacity": "0.82" } } } }
                ] }
              ] }
          ] },

        /* ---- the annual-report section ---- */
        { "kind": "section", "gap": 12, "style": { "padding": "8px 24px 56px" }, "animate": "scroll-reveal",
          "children": [
            { "kind": "widget", "widget": { "type": "text", "props": { "content": "The figures, county by county", "as": "h3" } } },
            { "kind": "widget", "widget": { "id": "county-table", "type": "table",
                "props": { "rows": [], "oidField": "OBJECTID", "layerId": "change",
                           "columns": ["county", "role", "value_2013_2015", "value_2018_2020", "change",
                                       "ci_low_2018_2020", "ci_high_2018_2020", "publisher_flag",
                                       "trend_break_note", "programme_generated", "change_basis", "context_basis"],
                           "fieldAliases": { "value_2013_2015": "2013–2015 (YPLL/100k)",
                                             "value_2018_2020": "2018–2020 (YPLL/100k)",
                                             "publisher_flag": "Publisher flag",
                                             "programme_generated": "Footprint lane" },
                           "viewportHeight": 460, "virtualize": true } } },
            { "kind": "flow-row", "gap": 8, "children": [
              { "kind": "widget", "widget": { "id": "actions", "type": "data-actions", "props": { "hideWhenEmpty": false } } },
              { "kind": "widget", "widget": { "id": "compose", "type": "print", "props": { "title": "Compose the annual-report section" } } },
              { "kind": "widget", "widget": { "id": "share", "type": "share", "props": { "title": "Share this reading" } } }
            ] }
          ] }
      ] }
  }],
  "connections": [ /* §2.4 */ ]
}
```

### 2.4 Connections

Floor is three; this ships **twelve**, of five kinds, and every widget carrying an id either participates
or is a deliberate non-participant named in §2.6.

| # | from | trigger | to | action | options | User-visible behaviour |
|---|---|---|---|---|---|---|
| — | `views` | `viewChange` | *(the map, via `mapState`)* | — | *(no connection needed)* | **The signature loop's first half.** Advancing a section applies that section's `mapState` — viewpoint, per-layer `definitionExpression`, active layer — straight onto the shared store, so the pinned stage repaints as the argument moves. This is shipped behaviour of the `views` node, not wiring, and it therefore cannot fall out of step with the story. |
| 1 | `views` | `viewChange` | — | `setUrlParam` | `{ "param": "section" }` | The reader's position in the story is in the URL, so a development lead can send a programme officer **the section that carries the caveat**, not just the page. |
| 2 | `rule-a` | `buttonClick` | `stage` | `filter` | `{ "layerId": "sets", "where": "rule = 'A'" }` | **The signature loop's second half.** The map repaints to the footprint against the rest of California. |
| 3 | `rule-b` | `buttonClick` | `stage` | `filter` | `{ "layerId": "sets", "where": "rule = 'B'" }` | The comparison narrows to the 14 counties whose 2013–2015 level sat inside the footprint's own range; the headline reading moves to **+378.9**. |
| 4 | `rule-c` | `buttonClick` | `stage` | `filter` | `{ "layerId": "sets", "where": "rule = 'C'" }` | The comparison narrows to Imperial and Glenn; the headline reading moves to **+15.5** — the same footprint, the same measure, the same two spans, a twenty-two-fold different answer. |
| 5 | `rule-a` | `buttonClick` | — | `setUrlParam` | `{ "param": "rule" }` | The comparison rule is deep-linkable, so a reading cannot be quoted without the rule that produced it. |
| 6 | `rule-b` | `buttonClick` | — | `setUrlParam` | `{ "param": "rule" }` | as above |
| 7 | `rule-c` | `buttonClick` | — | `setUrlParam` | `{ "param": "rule" }` | as above |
| 8 | `county-table` | `rowSelect` | `stage` | `zoomTo` | `{ "layerId": "change" }` | Click a county in the report table and the stage flies to it and opens its popup. **Click it again and the stage releases it** — highlight cleared, popup closed (an empty `oids` is a release, not a no-op). |
| 9 | `county-table` | `rowSelect` | `stage` | `flash` | `{ "layerId": "change" }` | The adopted county flashes on arrival, so the eye finds it in a field of 58. |
| 10 | `stage` | `featureSelect` | `county-table` | `viewInTable` | — | Click a county on the map and the report table scrolls to and highlights its row. The master–detail loop is **bidirectional or it is not shipped**. |
| 11 | `stage` | `featureSelect` | `detail` | `viewInTable` | — | The limits section's `feature-info` pane opens that county's record — its two spans, its interval, its publisher flag and both vintages — beside the paragraph that says what the number is not. |
| 12 | `rule-c` | `buttonClick` | — | `message` | `{ "text": "Rule C compares against 2 counties. A differential computed against two counties is not the same object as one computed against forty-six.", "level": "warn" }` | The one place this app interrupts: choosing a two-county comparison says so out loud, once, at the moment of choosing. |

> **Why the key is `interactive: false`, and it is a decision rather than an oversight.** An interactive
> legend filters by writing a `definitionExpression` on the renderer's field through the store — and the
> store's `setDefinition` **replaces** a layer's filter rather than composing with it. A legend filtering
> on `role` and a rule button filtering on `rule` would therefore clobber each other, last writer wins, and
> the stage would silently show a comparison the buttons no longer name. **The rule buttons own the filter;
> the key is a key.** The same reasoning bars a `filter` or `query` panel on these layers (§2.6).

> **Why `views` connections say `from: "views"`.** The shipped `views` renderer emits `viewChange` with the
> literal source string `"views"` rather than with the node's own id, so a connection from a `views` node
> must name `"views"` — and **only one `views` node per app can be addressed**. This app has one. Harvested
> as a general trap in §7.

### 2.5 `ThemeSpec`, and its measured contrast

**Visual character in two sentences.** Warm paper, a serif-weighted reading column and one restrained ink
colour — a page that looks like something a board reads rather than something an operator drives. All the
loud colour is spent on two things and nothing else: **the direction the measure moved**, and **the states
where the app is telling you it does not know**.

```jsonc
"theme": {
  "mode": "light",
  "colors": {
    "primary":   "#0f6b63",
    "secondary": "#5c554c",
    "success":   "#256b3c",
    "info":      "#0f6b63",
    "warning":   "#7a5312",
    "danger":    "#9c2b2b",
    "light":     "#faf9f7",
    "dark":      "#191714"
  },
  "fonts": { "scale": "spacious" },
  "variables": {
    "--strata-radius-md": "10px",
    "--strata-space-4": "20px",
    "--strata-elevation-1": "0 1px 2px rgba(25,23,20,0.06)",
    "--strata-elevation-2": "0 8px 28px rgba(25,23,20,0.10)",
    "--strata-motion-base": "160ms"
  },
  "basemap": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" }
}
```

**Measured contrast.** Computed with the WCAG 2.x relative-luminance formula. The rule applied is that
**every informational state clears 4.5:1 in both modes** — a state that carries meaning is never allowed to
be a decorative tint. Light panel `#ffffff`, light app background `#faf9f7`; dark panel `#16181c`, dark app
background `#0e1013`.

| Role / state | Light | on panel | on app bg | Dark | on panel | on app bg |
|---|---|---:|---:|---|---:|---:|
| Body text | `#191714` | **17.89:1** | **17.00:1** | `#ece9e4` | **14.68:1** | **15.73:1** |
| Muted caption / `secondary` | `#5c554c` | **7.35:1** | **6.98:1** | `#a49c92` | **6.56:1** | **7.03:1** |
| Accent, links, `primary` | `#0f6b63` | **6.36:1** | **6.04:1** | `#4fc3b6` | **8.31:1** | **8.90:1** |
| **WORSE — the measure rose** | `#9c2b2b` | **7.52:1** | **7.14:1** | `#ff9a92` | **8.71:1** | **9.34:1** |
| **BETTER — the measure fell** | `#256b3c` | **6.47:1** | **6.15:1** | `#6fd39a` | **9.70:1** | **10.40:1** |
| **GENERATED — the footprint lane** | `#7a5312` | **6.83:1** | **6.49:1** | `#e0bd63` | **9.84:1** | **10.55:1** |
| **SUPPRESSED / not published** | `#5c554c` | **7.35:1** | **6.98:1** | `#a49c92` | **6.56:1** | **7.03:1** |
| **UNRELIABLE — publisher flag** | `#8a3b5c` | **7.34:1** | **6.98:1** | `#f2a0c0` | **8.94:1** | **9.59:1** |
| **TREND BREAK — publisher flag** | `#6b3fa0` | **7.38:1** | **7.02:1** | `#c3a4ff` | **8.53:1** | **9.14:1** |

The only tokens below 4.5:1 are the hairlines — `#e3ded6` on white (**1.34:1**) and `#2a2e35` on the dark
panel (**1.30:1**) — and they carry no information: they separate, they do not state.

**Colour is never the only channel.** `SUPPRESSED` carries `esriSFSBackwardDiagonal`, `UNRELIABLE` carries
`esriSFSDiagonalCross`, and the `GENERATED` footprint carries a heavy dashed outline — plus a spelled-out
word in the table, the popup and every export, because states distinguished only by hue fail for a reader
who cannot separate them. **The two map fill hues that carry data — worse and better — keep the same hex in
both themes**, because a reader comparing a printed page against the screen must see the same colour mean
the same thing; only the text and label tokens take per-mode variants, which is where the contrast rule
actually bites.

**Basemap.** Keyless OSM-derived throughout, from the one basemap catalog — the faint-shading pair, VersaTiles
**OSM Gray** (`vt-gray`) in light and **OSM Gray Dark** (`vt-gray-dark`) in dark, both `commercial-ok` — so the
low-alpha footprint and comparison fills read on a quiet ground — and the map follows the theme by default. The authored `layers.json` basemap wins on mount, and the `theme-switch`
declares `initial: "light"` to match `theme.mode`. No proprietary or API-keyed provider appears anywhere.

### 2.6 Capability sweep

Every major capability, with where this design uses it **or a stated reason it does not**. "Didn't think of
it" is not a reason.

| Capability | Where used, or why not |
|---|---|
| `map` widget | The pinned stage. Two operational layers — the sets layer and the change layer — one visible at a time, switched by each section's `mapState`. |
| Layout: `views` + `mapState` | **The spine.** Eight sections, each carrying a viewpoint and a per-layer `definitionExpression`; the stage repaints with no wiring at all. |
| Layout: scroll page (`type: "scroll"`) | The page itself. The stage is a `position: sticky` column, so the geography stays present while the argument moves over it. |
| Layout: `row` + `responsive.small` | The body; collapses to a column on phones with the stage moved **above** the rail so it stays visible. |
| Layout: `section` (`mode: "fixed"`), `card`, `grid`, `flow-row`, `column` | The map's box, the reading card, the numeral grids and the rule-button row. |
| `kpi` | Per-section numerals and the headline reading. **Static `value`, deliberately** — see the next row. |
| `kpi` / `gauge` with `stat` + a `layerId` source | **Deliberately not used, and it is a defect avoidance rather than a preference.** A `FeatureLayerDataSource` auto-wrapped from a `layers.json` layer carries **no rows** in the shipped core, so `stat` computes over an empty set and renders a confident **`0`** — it does not fall back to the static `value` (§4.7, **MI-18**). Every numeral here is computed by the build script and asserted in §6.1. |
| `chart` (`line`) | The 24-span series: the gap, and the two medians. Three single-series `line` charts rather than one two-series chart, because `SavedChart.data` is a single `{label,value}` series (**MI-19**) — the *gap* line is therefore the protagonist, which is also the right editorial choice. |
| `stacked-bar` | Change by county across the footprint — the one place a reader sees that Lake County went **down** while Trinity went up by 3,902.7, and that a 12-county median hides both. |
| `table` | Two: the report table (58 counties, every column carrying its own vintage and flag) and the measures table in section 6. Never truncated silently — the caption reads `58 of 58 shown`. |
| `feature-info` | The county detail pane in the limits section, tracking the stage's selection, so the record and the caveat are read together. |
| `button` | The three comparison rules. The only controls in the application. |
| `text` | The prose. In this app the prose is not chrome — it is where the method, the vintages and the withheld claim live. |
| `placeholder` | The **empty ZIP-grain lane**, labelled with what it would have been and why it is empty. A labelled absence, on screen, is the honest rendering of a source that disqualified itself. |
| `data-actions` | Quick actions on a selected county (zoom / flash / view in table / export). |
| `print` | The **annual-report section** as a composed PDF. Not a hearing packet: continuous prose with the stage and figures set into it, in the register of a document a board files. |
| `share` | Deep link + embed snippet, carrying `section` and `rule` so a quoted number arrives with its comparison rule attached. |
| `theme-switch` | Header. `initial: "light"` matches `theme.mode`; the basemap follows. |
| `legend` | The key. **`interactive: false`** on purpose — an interactive legend's `setDefinition` would clobber the rule filter (§2.4). |
| `layer-panel` / `basemap` / `status-bar` controls | Present through the standard map-controls cluster (`mapControls`): one fixed cluster, one drawer at a time beside it — **resizable** by its edge grip (drag or arrow keys, 260–520 px). `Esc` closes an open popup first, then the drawer, then the app's own steps. `status-bar` as a widget is **not used** — a coordinate readout is operator chrome and this page is read, not operated. |
| `filter` / `query` / `date-filter` panels | **Not used.** A query builder over a 58-county snapshot invites arbitrary SQL whose only honest slices are *rule* and *span pair*, both of which the story already owns; and a second filter surface on the same layer collides with the rule buttons exactly as the legend would. `date-filter` has nothing to bind to — there is no time field, only two named spans. |
| `carto` panel | **Not used.** A CARTO-style cross-filter list is a sibling's analytics silhouette and would make the app read as a data explorer rather than a report. |
| `swipe` | **Not used, and barred.** Two synced panes over one geography is a sibling's signature device, and this app compares **one measure at two times**, not two measures at one time. |
| `bookmarks` | **Not used.** The story is the tour; a second, unwritten tour would compete with it. |
| `near-me` / `search` / `directions` / routing plugin / isochrones / `measure` | **Not used — there is no travel axis anywhere in this application** (§0.3 rule 7, §1.1). Nothing to route between, no distance claim to make, and no threshold that could hang on one. |
| `draw` / `analysis` / `weighted-overlay` / processing (buffer, hexbin, hotspot, overlay) | **Not used.** Every one of them derives a new geography, and this app renders published aggregates at the publisher's own administrative level and **never finer** — no downscaling, no dasymetric re-allocation, no interpolation, no join that would sharpen a cell the publisher coarsened. |
| `elevation` / `attachments` / `edit` | **Not used.** No terrain question, no media, and **no write path exists in this category**. |
| `embed` / `video` / `image` | **Not used.** The build ships no media assets, and an app that cites its sources in prose should not import a picture it cannot attribute. |
| `add-data` | **Not used.** A reader adding an arbitrary layer to an evidence page is how an unsourced number gets into a board paper. |
| `time-slider` plugin / temporal `definitionExpression` | **Not used.** There is no time field: the lane is two named spans out of 24, and the spans are *chosen and captioned*, never scrubbed. A slider would imply that any pair may be compared, which is exactly what the publisher's `trendbreak` column forbids. |
| Layout: `splitter` | **Not used.** A draggable split would let a reader shrink the stage to nothing and read the argument without the geography — and the ratio here is an editorial decision, not a preference. |
| Layout: `panel` (dockable) | **Not used.** A dismissible drawer is a tool surface; there are no tools. |
| Layout: `window` (modal) | **Not used.** The one thing worth interrupting for is the disclaimer, and `splash` does that better. Connection 12's `message` is the single transient interrupt, and it fires on one deliberate choice. |
| Layout: `accordion` | **Not used.** Collapsing the limits is how the limits stop being read. |
| Multi-page / `page-nav` | **Not used.** One question, one page, one written order. A second page is a second question. |
| App shell: `header` / `footer` | Both used. The footer carries the four provenance lines **and the empty lane**, so a printed page cannot lose them. |
| App shell: `splash` | Used, `once: false` — the screen-not-an-evaluation statement is shown **every session**, not once per browser. |
| Animation (`animate`, `animateOptions`) | `fade` on the hero and the section content, `scroll-reveal` on the report section. Nothing on the map's own container. |
| `views.autoPlay` | **Not used, and barred.** A self-advancing narrative is an unattended watch wall, which is an adjacent product's device — and an argument that advances without the reader is an argument the reader did not follow. |
| DataSource linking (`sourceId` / `layerId` / `fromWidget`) | `layerId` on the report table only, for its field schema and selection round-trip. **`fromWidget` is not used**: no widget in this design publishes an output (`table` does not publish `recordsChange` in the shipped core, **MI-18**), so a `fromWidget` binding would resolve to an empty source. |
| DataSource kinds `File` / `Rest` / `Stream` | **Not used.** `Stream` is barred outright — nothing here is near-real-time. `Rest` is barred by the perimeter rule: the change file serves **no `Access-Control-Allow-Origin` header at all** (§4.2, **MI-13**), so it is read once, as a dated snapshot, and carried inside. |
| `refreshIntervalSeconds` on a layer | **Deliberately zero.** The measures move once a year. A refreshing evidence page is a lie about its own tempo. |
| Triggers used | `viewChange`, `buttonClick`, `rowSelect`, `featureSelect`. |
| Triggers not used | `extentChange` (an extent-recomputing strip is a sibling's device and this app is retrospective) · `categorySelect` / `rangeSelect` / `brush` (their emitters are the chart panels this design refuses, and a brushable residual is a sibling's signature) · `filterChange` (the rule buttons carry an explicit `where`) · `sketchComplete` / `mapClick` / `timer` / `pageChange` / `recordsChange` / `hover` / `search` / `clear` (no sketch, no timer, one page, no publishing widget, no hover semantics on a static choropleth). |
| Actions used | `filter`, `zoomTo`, `flash`, `viewInTable`, `setUrlParam`, `message`. |
| Actions not used | `panTo` (a fly is the right gesture at this scale) · `showStatistics` (nothing recomputes from a trigger; every figure is built) · `showHide` (nothing hides) · `export` via the bus (the table and `print` own export) · `navigate` / `refresh` / `selectByGeometry` / `updateRecord` (one page; no refresh; no sketch; **no write path, ever**). |
| Arcade `valueExpression` | **Not used.** Every derived state — role, change, direction, flag — is materialised as a real column at build time, so the map, the table, the popup and the CSV read the *same* field. A renderer-only expression would let the map and the export disagree, which on an evidence page is the whole failure. |
| Export: `print` PDF · `table` CSV/GeoJSON · `share` link | All three. Every exported row carries `publisher_flag`, `trend_break_note`, `programme_generated`, `change_basis` and `context_basis` as **columns**, because a caveat that does not ride in the data is a caveat that does not ride at all. |
| Export: atlas / feature report | **Not used.** A per-feature report is the hearing-packet shape a sibling owns, and an atlas of 58 counties is a document nobody reads. |
| Theme: structured `ThemeSpec` (roles, type scale, motion, states) | Used, §2.5, with measured contrast in both modes. |
| **i18n / bilingual** | **Deliberately not used: English-only product decision.** No `lang-switch`, no `I18nProvider` locale, no RTL mirroring, no bilingual aliases, popup labels, legend labels or export headers; `dir` is `ltr` throughout. |
| Backend portability | Runs identically on Strata Serve and on ArcGIS **because it never writes to either**. The build ships GeoJSON, so it also runs with no server at all — which is what makes it deployable inside a health organisation's perimeter. |

### 2.7 No new widget — and the one template gap, recorded

**This design uses only registry widgets and only manifest config keys.** The escape hatch was not needed,
and that is worth stating because the neighbouring silhouette in this family did need it.

**The gap that remains, and it is a real one.** The scroll-story archetype's advertised gesture is *"a
section scrolls into view → apply a map state diff."* **The shipped core has no scroll-position emitter.**
`animate: "scroll-reveal"` is an entrance animation, not a trigger; the `views` node applies `mapState` and
emits `viewChange`, but it advances on a **click** — the slide stepper, or an inline button. So the
silhouette is kept and honest: the stage is pinned, the sections are written in a fixed order, each one
repaints the geography, and the reader advances with **Next / Back**. What the reader does not get is
advance-on-scroll.

That is a degradation of the gesture, not of the argument, and it is **recorded in §7** rather than
absorbed silently. The alternative — an app-local scroll sentinel emitting `viewChange` from an
`IntersectionObserver` — is a small widget and an obvious future promotion, but it is **not** built here:
the business need is "sections advance in a written order", and the stepper satisfies it. Building a widget
to change *how* a reader advances, in an app whose whole risk is over-claiming, is effort spent in the
wrong place.

---

## 3. Data sources

Four lanes reach the build: **one change lane**, **one geography**, **one context lane**, and **one
generated lane**. A fifth is **empty with its citation**. All four bound lanes are read as a **dated
snapshot carried inside the perimeter** — nothing in the running app makes an outbound call — and the
retrieval date sits in the footer beside every number.

| Lane | Role | Authority | URL | Fields used | Vintage | The trap |
|---|---|---|---|---|---|---|
| **Change** | the thing that moved | County Health Rankings & Roadmaps (University of Wisconsin Population Health Institute / RWJF); *Premature death* is built from **NCHS** Natality & Mortality files and Census population estimates | `https://www.countyhealthrankings.org/sites/default/files/media/document/chr_trends_csv_2025.csv` | `yearspan` `measurename` `statecode` `countycode` `county` `state` `numerator` `denominator` `rawvalue` `cilow` `cihigh` `measureid` `chrreleaseyear` `differflag` **`trendbreak`** | **2025 release**, `last-modified: Thu, 06 Mar 2025 15:59:41 GMT`, 60,386,144 bytes; 24 spans, 1997–1999 → 2020–2022 | **MI-7** thousands separators inside quoted values · **MI-8** every proportion rounded to 2 dp · **MI-9** suppression is a blank cell with no flag column · **MI-10** no `denominator` before 2011–2013 · **MI-12** the file and the publisher's own documentation disagree about breaks · **MI-13** no CORS header at all |
| **Change — the flag** | the publisher's own reliability state | as above | `https://www.countyhealthrankings.org/sites/default/files/media/document/analytic_data2025_v3.csv` | `Premature Death raw value` · **`Premature Death flag (0 = No Flag/1=Unreliable/2=Suppressed)`** | 2025 annual release, 13,085,361 bytes | **MI-15** `_v2` and `_v3` serve identical bytes · **MI-16** the file has **two header rows** |
| **Change — the rule** | what the publisher says may be compared | as above | `https://www.countyhealthrankings.org/sites/default/files/media/document/Trends%20documentation%202025.pdf` | the `Trendbreak` definition; the per-measure *"Are there any breaks in the trends for this measure?"* answer | 2025, 343,283 bytes | **MI-12** — it is not the same set of breaks the data file flags |
| **Geography** | the reporting unit and the join key | California state geoportal; boundaries and population from the **California Department of Finance** | `https://services.gis.ca.gov/arcgis/rest/services/Boundaries/CA_Counties/FeatureServer/0` | `FIPS` (3-digit String) · `County` · `OBJECTID` | boundaries current; **`Population` is a 2014 DOF estimate**, stated only in the service description | **MI-17** `objectIdFieldName` is `null` in the layer document and `OBJECTID` in the query response; served in **wkid 102100** so `outSR=4326` is required; **never use its `Population` as a denominator** |
| **Level context** | *what the level was here*, never what moved | CDC, Division of Population Health, NCCDPHP — **model-based** | `https://services3.arcgis.com/ZvidGQkLaDJxRSJ2/arcgis/rest/services/PLACES_LocalData_for_BetterHealth/FeatureServer/2` | `CountyName` `CountyFIPS` `TotalPopulation` `GHLTH_CrudePrev` `GHLTH_Crude95CI` | **2025 release, one vintage.** The service carries **no year field** | **MI-1** no year field, so it cannot express a change at all · **MI-6** the CI is a *string* `"( 4.4,  7.2)"` and `CountyFIPS` is 5-digit against the boundary layer's 3-digit `FIPS` |
| **Programme footprint** | where the organisation worked | **the customer's own record.** In the template: **GENERATED** | *(none — built by `build-sets.mjs`)* | `role` `rule` `programme_activities` `programme_generated` | seeded `20260825` | **It is generated, and it says so** — on screen, in the legend, in the popup and in every export. Never mixed into a measured figure |
| **ZIP-grain vital statistics** | *would have been* the sub-county counted lane | CDPH / CHHS | `https://data.ca.gov/dataset/death-profiles-by-zip-code` · `https://data.chhs.ca.gov/dataset/cdph_live-birth-by-zip-code` | — | — | **MI-14 — EMPTY.** HTTP **403** `error code: 1009` to `curl`, to a Chrome user agent and to the CKAN API. **Nothing is generated in its place** |

**Licence and attribution.** County Health Rankings & Roadmaps data is published for public use with
attribution to the University of Wisconsin Population Health Institute and the Robert Wood Johnson
Foundation; the underlying *Premature death* figures are NCHS vital statistics, US federal public domain.
CDC PLACES carries `copyrightText: "Division of Population Health, National Center for Chronic Disease
Prevention and Health Promotion, Centers for Disease Control and Prevention, Atlanta, GA"` on the wire.
The counties layer carries `copyrightText: 'CA Department of Finance'`. **Attribution is authored from the
publishing agency, never inferred from an empty `copyrightText`.**

---

## 4. Verify each URL first (terminal)

Every command below was run on **2026-08-25** and every response is the literal one. Traps are numbered
**MI-1 … MI-20** and are cited by number in §5 and §6.

### 4.1 CDC PLACES across releases — the disqualification, measured

§1 ruled PLACES out on the publisher's own words. This section measures *why*, because a method finding is
only worth having if it can be reproduced.

```
### PROBE  the PLACES feature service — is there a vintage in it at all?
$ curl -s ".../PLACES_LocalData_for_BetterHealth/FeatureServer?f=json"
serviceDescription: PLACES: Local Data for Better Health --- This service provides Centers for Disease
Control and Prevention (CDC) model-based estimates for 40 chronic disease and other health related
measures at county, place, census tract, and ZCTA levels.
copyrightText: Division of Population Health, National Center for Chronic Disease Prevention and Health
Promotion, Centers for Disease Control and Prevention, Atlanta, GA
 layer 0 PlacePoints
 layer 1 PlaceBoundaries
 layer 2 Counties
 layer 3 Tracts
 layer 4 ZCTAs

$ curl -s ".../FeatureServer/3?f=json"
name: Tracts
objectIdFieldName: None            <-- absent from the layer document
maxRecordCount: 2000
OID-typed: ['OBJECTID']
nfields: 90
year-ish fields: []                <-- NO year, date or vintage field anywhere in 90 fields
```

> **MI-1 — the PLACES feature service publishes exactly one release and does not say which.** There is no
> year, date or vintage column in any of the 90 fields, and no release identifier on the service. **A
> change cannot be expressed from this service at all**, and a build that reads it twice a year apart gets
> two different numbers with nothing on the wire to say they came from different models. *Guard:* bind
> PLACES as a **level at a stated vintage**, and write the vintage into the data from the release notes,
> not from the service.

```
### PROBE  the six Socrata releases — measure inventory and data years
$ for id in 4ai3-zynv 373s-ayzu nw2y-v4gm em5e-5hvn ai6z-tcin cwsq-ngmh; do
    curl -s "https://data.cdc.gov/resource/$id.json?\$select=year,measureid,count(1)&\$group=year,measureid&\$limit=500"
  done
release 2020 (4ai3-zynv): data years=['2017', '2018']  n_measures=28
release 2021 (373s-ayzu): data years=['2018', '2019']  n_measures=30
release 2022 (nw2y-v4gm): data years=['2019', '2020']  n_measures=30
release 2023 (em5e-5hvn): data years=['2020', '2021']  n_measures=37
release 2024 (ai6z-tcin): data years=['2021', '2022']  n_measures=40
release 2025 (cwsq-ngmh): data years=['2022', '2023']  n_measures=40

measures NOT present in all six releases (X = present, . = absent; columns 2020…2025):
  CERVICAL       XXXX..      COGNITION      ...XXX      DEPRESSION     .XXXXX
  COREM          XXXX..      DISABILITY     ...XXX      GHLTH          .XXXXX
  COREW          XXXX..      HEARING        ...XXX      EMOTIONSPT     ....XX
  KIDNEY         XXXX..      INDEPLIVE      ...XXX      FOODINSECU     ....XX
  ISOLATION      ....X.      MOBILITY       ...XXX      FOODSTAMP      ....XX
  LONELINESS     .....X      SELFCARE       ...XXX      HOUSINSECU     ....XX
                             VISION         ...XXX      LACKTRPT       ....XX
                                                        SHUTUTILITY    ....XX
```

> **MI-2 — consecutive PLACES releases overlap by a data year.** The 2024 release carries BRFSS 2021 and
> 2022; the 2025 release carries 2022 and 2023. Differencing them is differencing two overlapping periods,
> which is the same error the Census Bureau names explicitly for overlapping ACS five-year files.
>
> **MI-3 — 21 of the 44 measures ever published are absent from at least one release.** Four disappear
> after the 2023 release (`CERVICAL`, `COREM`, `COREW`, `KIDNEY`); `ISOLATION` exists in the 2024 release
> and **not** in the 2025 one. Only 19 measures appear in all six. *Guard:* a measure's presence in the
> current release says nothing about whether it existed in the base release.

```
### PROBE  the California universe, per release
$ curl -s "https://data.cdc.gov/resource/<id>.json?\$select=count(distinct%20locationname)&stateabbr=CA"
2020 4ai3-zynv  CA distinct locationname= 8005 | CA rows= 224085 | datavaluetypeid=[('CrdPrv','224085')]
2021 373s-ayzu  CA distinct locationname= 8005 | CA rows= 240095
2022 nw2y-v4gm  CA distinct locationname= 8005 | CA rows= 240095
2023 em5e-5hvn  CA distinct locationname= 8005 | CA rows= 296130
2024 ai6z-tcin  CA distinct locationname= 9070 | CA rows= 362792     <-- the universe changes here
2025 cwsq-ngmh  CA distinct locationname= 9070 | CA rows= 362792

### PROBE  do the tract ids survive the change?  (full paged key sets, compared)
2023 release CA tract ids: 8005
2024 release CA tract ids: 9070
intersection: 6826    only-2023: 1179    only-2024: 2244
sample only-2023: ['06001402800', '06001403300', '06001403400', '06001420300', '06001420400']
sample only-2024: ['06001402801', '06001402802', '06001403301', '06001403302', '06001403401']
```

> **MI-4 — the PLACES California tract universe changes 8,005 → 9,070 at the 2024 release, and a GEOID
> join across it SUCCEEDS for 6,826 tracts and is wrong.** The 2024 release moves to 2020 Census
> boundaries; the ids that survive are the tracts that kept their GEOID, **not** the tracts that kept their
> shape — the split children in the sample above (`…402801`, `…402802`) are the visible half of a change
> that also redrew tracts which kept a single id. A join returning 6,826 of 8,005 rows looks like a good
> join with a small data gap. It is neither. *Guard:* never compare PLACES across the 2023/2024 boundary,
> and assert the universe size in a suite rather than the join's success rate.

```
### PROBE  does the measure text warn you?
2020 ACCESS2 -> {'measure': 'Current lack of health insurance among adults aged 18-64 years', 'year': '2018'}
2023 ACCESS2 -> {'measure': 'Current lack of health insurance among adults aged 18-64 years', 'year': '2021'}
2024 ACCESS2 -> {'measure': 'Current lack of health insurance among adults aged 18-64 years', 'year': '2022'}
2025 ACCESS2 -> {'measure': 'Current lack of health insurance among adults aged 18-64 years', 'year': '2023'}
```

> **MI-5 — the measure label is byte-identical across all six releases.** Nothing in the row says the
> model, the post-stratification or the geography underneath it changed. **A comparable-looking name is the
> whole trap**, and it is the reason §1's ruling had to come from the publisher's methodology rather than
> from the data.

### 4.2 The change lane — County Health Rankings, and the publisher's own comparability column

```
### PROBE  reachability, size and vintage
$ curl -sI "https://www.countyhealthrankings.org/sites/default/files/media/document/chr_trends_csv_2025.csv"
HTTP/1.1 200 OK
Content-Type: application/octet-stream
Content-Length: 60386144
etag: "67c9c66d-3996b60"
last-modified: Thu, 06 Mar 2025 15:59:41 GMT

$ head -1 chr_trends_2025.csv
yearspan,measurename,statecode,countycode,county,state,numerator,denominator,rawvalue,cilow,cihigh,measureid,chrreleaseyear,differflag,trendbreak

$ wc -l chr_trends_2025.csv
745089
```

**The column that makes this lane bindable**, quoted from the publisher's own *2025 Trends Data
Documentation* (343,283 bytes, fetched and text-extracted):

> **`Trendbreak`** — *"A flag to indicate that the year of the estimate represents the start of a new
> trend. The data from that point forward should not be used with prior years of data to estimate
> trends."*
>
> **`Differflag`** — *"A flag to indicate that the estimate included in this release differs from the data
> included in the corresponding Annual Data Release."*

```
### PROBE  California: the 15 measures, their precision, their intervals, their breaks
measure                               id spans      first       last dp distinct/58   CI  den blank trendbreak
Air pollution - particulate matter   125    19       2002       2020  2          48    0    0     0 []
Alcohol-impaired driving deaths      134    15       2008       2022  2          29   57   58     7 []
Children in poverty                   24    22       2002       2023  2          23   58    0     0 []
Dentists                              88    13       2010       2022  2          57    0   58     6 []
Flu vaccinations                     155    11       2012       2022  2          27    0    0     0 []
Mammography screening                 50    11       2012       2022  2          19    0    0     0 []
Premature death                        1    24  1997-1999  2020-2022  2          58   58   58    24 ['2004-2006','2019-2021']
Preventable hospital stays             5    11       2012       2022  2          57    0    0     2 []
Primary care physicians                4    12       2010       2021  2          56    0   58     8 []
School funding                       169    13       2010       2022  2          58    0    0    10 []
Sexually transmitted infections       45    16       2007       2022  2          56    0    0    16 []
Unemployment rate                     23    22       2002       2023  2          10    0   58     0 ['2010']
Uninsured                             85    15       2008       2022  2           8   58   58     0 ['2008']
Uninsured adults                       3    15       2008       2022  2          11   58   58     0 []
Uninsured children                   122    15       2008       2022  2           4   58   58     0 []
     (dp = decimal places in rawvalue; distinct/58 = distinct values across all 58 CA counties in the
      last span; CI/den = counties carrying an interval / a denominator in that span; blank = cells with
      no rawvalue at all)
```

> **MI-8 — every proportion in the comparable series is rounded to two decimal places, and the rounding
> destroys the change read.** `Uninsured children` takes **four distinct values across all 58 California
> counties**; `Uninsured` takes eight; `Unemployment rate` ten. A county moving 6.4 % → 5.6 % renders
> `0.06 → 0.06` (no change) while one moving 6.5 % → 6.4 % renders `0.07 → 0.06` (a one-point fall).
> *Confirmed measure-specific rather than file-wide:* in the **annual** file the same measures carry
> `Uninsured raw value = 0.0954837794` and `Unemployment raw value = 0.036390896`, while
> `Children in Poverty = 0.16` and `Flu Vaccinations = 0.48` are 2 dp **at source**. But the annual files
> are not a comparable series — the trends file is the series, and in the series everything is 2 dp.
> *Guard:* **eight measures render as levels with the reason, never as a change.** One measure — *Premature
> death* — carries a change, an interval on every county, a denominator and the publisher's break flags;
> six more are rates with precision but no interval.

```
### PROBE  the parse trap
$ python -c "import csv; ..."
rawvalue literal: '5,217.15'
float(rawvalue)             -> ERROR ValueError: could not convert string to float: '5,217.15'
float(rawvalue.replace(',','')) -> 5217.15
```

```
### PROBE  the county-name column, found while building (2026-08-25)
CA Premature-death rows: distinct countycode = 58   distinct county NAME = 60
  code 071  "San Bernardino County" (21 ch)  19 spans
  code 071  "San Bernardino Count"  (20 ch)   5 spans: 2013-2015 ... 2017-2019
  code 079  "San Luis Obispo County" (22 ch) 19 spans
  code 079  "San Luis Obispo Coun"  (20 ch)   5 spans: 2013-2015 ... 2017-2019
max county-name length in the whole file: 33      distinct 20-char names nationally: 53
analytic_data2025_v3.csv, same release: 58 CA rows, 58 distinct names, none truncated
```

> **MI-21 - the trend file truncates `county` to exactly 20 characters for the spans 2013-2015 through
> 2017-2019, and `2013-2015` is this application's base span.** Sixty distinct names for fifty-eight
> counties. It is not a column width - the longest name in the same file is 33 characters, and the annual
> file of the same release carries every name in full; one release's rows were written through a narrower
> field. A join or a label on `county` would have split San Bernardino and San Luis Obispo in half in the
> very span the headline is computed from, and a `GROUP BY` on it looks merely like two extra counties.
> *Guard:* **join on `countycode`, take every display name from the boundary layer, and assert that the
> distinct name count equals the distinct code count** on the built layer.

> **MI-7 — `rawvalue`, `cilow`, `cihigh`, `numerator` and `denominator` carry thousands separators inside
> quoted CSV fields.** A naive `float()` throws (loudly, which is the good case); a naive
> `strip('"').split(',')[0]` silently reads **5** for 5,217.15. *Guard:* strip separators, and assert a
> known value (Alameda County, 2020–2022 = 5,217.15) in the suite.

```
### PROBE  the breaks, as the file flags them — nationally
NATIONAL trendbreak=1 (measure, yearspan) -> rows
   ('Premature death', '2004-2006') 3181
   ('Premature death', '2019-2021') 3186
   ('Unemployment rate', '2010')    3181
   ('Uninsured', '2008')            3181
Children in poverty trendbreak spans nationally: NONE

### PROBE  the breaks, as the publisher's documentation states them
"Are there any breaks in the trends for this measure?"
  Premature Death   -> "Yes, the methods used for population estimates changed with data years 2004-2006
                        and again with data years 2019-2021. Due to these denominator changes, use caution
                        when comparing this measure across affected years."
  Flu Vaccinations  -> No        Uninsured        -> No        Primary Care Physicians -> No
  Dentists          -> No        Preventable Hospital Stays -> No   Mammography Screening -> No
  Unemployment      -> No
  Children in Poverty -> "Yes, data from 2005-2023 are based on the American Community Survey, while data
                          from 2002-2004 were derived from the Current Population Survey."
  Air Pollution -> No   Alcohol-Impaired Driving Deaths -> No   Sexually Transmitted Infections -> No
  Uninsured Adults -> No   Uninsured Children -> No   School Funding -> No
```

> **MI-12 — the data file and the publisher's own documentation disagree about breaks, in three places,
> in both directions.** The file flags `Unemployment rate` at 2010 and `Uninsured` at 2008, neither of
> which the documentation mentions; the documentation states a break for `Children in poverty` at 2005
> which the file flags **nowhere**. (`Uninsured`'s flagged span is also the **first** span in the file, so
> there the flag is a series-start marker rather than a break within a series.) *Guard:* **render the union
> and name the source of each.** This application's entire comparability rule rests on this flag, and the
> flag is not a complete statement of the publisher's own caveats.

```
### PROBE  where the weights are, and are not
span        n  withRaw  withDen  withNum  withCI  chrreleaseyear
1997-1999  58       56        0       57      56  ''
2008-2010  58       57        0       57      57  '2013'
2009-2011  58       57        0        0      57  ''      <-- no numerator at all, this span
2010-2012  58       57        0       57      57  '2015'
2011-2013  58       57       57       57      57  '2016'  <-- denominators start here
2014-2016  58       58       58       58      58  '2018'
2020-2022  58       58       58       58      58  '2025'
```

> **MI-10 — `denominator` is empty for every span before 2011–2013, and `numerator` is empty for the whole
> of 2009–2011.** A population-weighted set aggregate therefore **divides by zero on the pre-period** — the
> first version of this recipe's arithmetic did exactly that, and the failure mode a `try/except` would
> have produced is worse: a silently empty pre-period rendered as *flat*. *Guard:* this app's set
> aggregate is the **unweighted median of the published county values**, which is computable on all 24
> spans, and it says so in the caption. **MI-11 —** `chrreleaseyear` is empty on **9 of 24** spans, so it
> cannot be used to date a figure.

```
### PROBE  the suppression state, and where the flag actually lives
$ curl -s ".../analytic_data2025_v3.csv"    # 13,085,361 bytes
CA county rows: 58 | Premature Death flag distribution: {'0': 56, '1': 2}
flagged rows: [('Alpine County', '27650.288753', '1'), ('Sierra County', '4389.3184297', '1')]
   flag legend, from the column header itself: 0 = No Flag / 1 = Unreliable / 2 = Suppressed

$ # the same county in the TRENDS file:
CA blank rawvalue cells by (measure, county):
    ('Premature death','Alpine County') 17    ('Premature death','Sierra County') 7
    ('Dentists','Alpine County') 6            ('Primary care physicians','Alpine County') 6
    ('School funding','Alpine County') 10     ('Sexually transmitted infections','Alpine County') 8
    ('Alcohol-impaired driving deaths','Inyo County') 2   ... (Modoc, Mono, Sierra)
   and Alpine's most recent value appears as the literal string  27,650.29  with NO flag column present
```

> **MI-9 — the comparable series communicates suppression as a blank cell and carries no flag column at
> all.** The distinction between *suppressed*, *unreliable* and *not published* lives only in the annual
> analytic file. Alpine County's 2020–2022 value is published in the trends file as `27,650.29` — five
> times the state median, and the highest value in California — with **nothing** to say the publisher
> considers it unreliable. *Guard:* **join the annual file's flag onto every trend row**, render `blank →
> "suppressed — not published for this span"` and `flag 1 → "unreliable"` as words on screen and in every
> export, and **never render either as zero**. This is the disclosure defect this category names first.

```
### PROBE  does the series get revised between trend-file releases?
$ curl -s -o chr_trends_2024.csv ".../chr_trends_csv_2024.csv"     # 57,163,007 bytes
2024 file CA premature-death cells: 1334 | 2025 file: 1392 | common: 1334
cells whose value CHANGED between the two trend-file releases: 0
spans only in the 2025 file: ['2020-2022']    spans only in the 2024 file: []
```

> **A verification that passed, and it is why this lane is bindable.** The 2025 trend file is a strict
> superset of the 2024 one for this measure — **zero revised cells**. The series is stable across
> releases, which is exactly what PLACES is not. §6.1 asserts this as a regression test.

```
### PROBE  CORS, with an Origin header
$ curl -s -D - -H "Origin: http://localhost:8060" ".../chr_trends_csv_2025.csv"
HTTP/1.1 200 OK
   (no Access-Control-Allow-Origin header of any kind)
$ curl -s -D - -H "Origin: http://localhost:8060" ".../CA_Counties/FeatureServer/0/query?..."
HTTP/1.1 200 OK
Access-Control-Allow-Origin: http://localhost:8060
$ curl -s -D - -H "Origin: http://localhost:8060" ".../PLACES.../FeatureServer/2/query?..."
HTTP/1.1 200 OK
Access-Control-Allow-Origin: *
```

> **MI-13 — the change lane cannot be fetched from a browser at all.** No `Access-Control-Allow-Origin`
> header is sent, so the file is unreadable from the app at runtime. This is **confirming rather than
> blocking**: the perimeter rule already required a snapshot, and a lane that cannot be fetched live is a
> lane that cannot leak a query. It is retrieved once, deliberately, and carried inside (§5.1).

### 4.3 The geography, and the join

```
### PROBE  https://services.gis.ca.gov/arcgis/rest/services/Boundaries/CA_Counties/FeatureServer/0
name: CA_Counties | type: Feature Layer | geometryType: esriGeometryPolygon
objectIdFieldName: None                      <-- absent from the layer document
maxRecordCount: 1000
sr: {'wkid': 102100, 'latestWkid': 3857}     <-- request outSR=4326
OID-typed fields: ['OBJECTID']
fields: OBJECTID(OID) AREA_ID NM_AREA_ID POLYGON_NM NM_LANGCD POLY_NM_TR TRANS_TYPE FEAT_TYPE
        DETAIL_CTY FEAT_COD COVERIND CLAIMED_BY CONTROL_BY STATE_NM County FIPS(String) Population(Double)
count: {'count': 58}

$ .../query?where=1=1&outFields=*&returnGeometry=false&resultRecordCount=2&f=json
objectIdFieldName in the QUERY response: 'OBJECTID'      <-- present here, absent in the layer document
  {'OBJECTID': 1, 'POLYGON_NM': 'Mono',   'STATE_NM': 'California', 'County': 'Mono',   'FIPS': '051', 'Population': 14143}
  {'OBJECTID': 2, 'POLYGON_NM': 'Fresno', 'STATE_NM': 'California', 'County': 'Fresno', 'FIPS': '019', 'Population': 964040}

$ curl -s ".../CA_Counties/FeatureServer?f=json"
copyrightText: 'CA Department of Finance'
serviceDescription: 'This dataset contains boundaries for California counties, their associated FIPS code
                     and 2014 population estimates as calculated by CA Department of Finance.'
```

> **MI-17 — two traps in one layer.** (1) `objectIdFieldName` is **absent from the layer document and
> present in the query response**; derive the OID from the `esriFieldTypeOID` field, per layer, always.
> (2) **`Population` is a 2014 Department of Finance estimate** — stated only in the service description,
> nowhere in the field metadata — and it sums to **38,340,074** against a 2020 Census California of
> 39,538,223. *Guard:* the app never uses it as a denominator; the only population figures on screen come
> from the change lane's own `denominator` column or from PLACES' `TotalPopulation`, each labelled.

```
### PROBE  the join — CHR countycode against the boundary layer's FIPS
layer FIPS count: 58   exceededTransferLimit: None
CHR CA countycodes: 58
matched: 58   only-layer: []   only-CHR: []
name mismatches beyond the " County" suffix: []
layer Population sum: 38340074

### PROBE  the geometry pull
$ curl -s ".../query?where=1=1&outFields=FIPS,County,Population&returnGeometry=true&outSR=4326&geometryPrecision=5&f=geojson"
HTTP 200  4,450,500 bytes
type: FeatureCollection | features: 58
extent: x -124.40962 … -114.13084   y 32.53429 … 42.00946
geometry types: {'MultiPolygon', 'Polygon'}
sample props: {'County': 'Mono', 'FIPS': '051', 'Population': 14143}
```

**58 of 58, in both directions, with no name matching.** The change lane's `countycode` is a three-digit
zero-padded string and so is the boundary layer's `FIPS`; the only difference is the `" County"` suffix on
the CHR `county` label, which is a display string and is never the key.

### 4.4 The level-context lane

```
### PROBE  .../PLACES_LocalData_for_BetterHealth/FeatureServer/2   (Counties)
name: Counties | maxRecordCount: 2000 | objectIdFieldName: None | OID-typed: ['OBJECTID'] | nfields: 170
first fields: OBJECTID StateAbbr StateName CountyName CountyFullName CountyFIPS
              ACCESS2_CrudePrev ACCESS2_Crude95CI ACCESS2_AdjPrev ACCESS2_Adj95CI ...
CA county count: {'count': 58}
CA counties with a NULL ACCESS2 value: {'count': 0}
Alpine: {'CountyName': 'Alpine', 'CountyFIPS': '06003', 'TotalPopulation': 1141, 'TotalPop18plus': 955,
         'ACCESS2_CrudePrev': 5.7, 'ACCESS2_Crude95CI': '( 4.4,  7.2)',
         'GHLTH_CrudePrev': 18.8,  'GHLTH_Crude95CI': '(15.8, 22.5)'}
```

> **MI-6 — the interval is a *string*, and the key is the wrong width.** `*_Crude95CI` arrives as
> `"( 4.4,  7.2)"` — parentheses, a comma and **leading spaces inside the string**; a naive split on `,`
> yields `" 7.2)"`. And the county layer's `CountyFIPS` is the **5-digit** state+county code (`06003`)
> while the boundary layer's `FIPS` is the **3-digit** county code (`003`). *Guard:* parse the interval
> with an explicit regex and assert both bounds are numeric; slice `CountyFIPS[2:]` for the join and assert
> 58 matches. **The county layer also carries both `_CrudePrev` and `_AdjPrev`, while the tract layer
> carries only `_CrudePrev`** — three schemas inside one service.

**The context this app actually renders**, so it is reproducible — *Fair or poor health* (`GHLTH`), CDC
PLACES 2025 release, model-based, with the 95 % interval that travels with every value:

```
Alpine       18.8 %  95% CI (15.8, 22.5)   pop 1,141
Del Norte    24.5 %  95% CI (21.0, 28.0)   pop 26,589
Fresno       27.6 %  95% CI (23.8, 31.7)   pop 1,017,162
Kern         28.1 %  95% CI (24.4, 31.9)   pop 913,820
Lake         26.3 %  95% CI (22.4, 30.3)   pop 67,878
Madera       30.5 %  95% CI (26.3, 34.9)   pop 162,858
Mendocino    24.8 %  95% CI (21.1, 29.2)   pop 89,108
Merced       29.4 %  95% CI (25.1, 33.7)   pop 291,920
Modoc        26.2 %  95% CI (21.9, 30.6)   pop 8,500
Stanislaus   25.5 %  95% CI (21.9, 29.3)   pop 551,430
Trinity      27.4 %  95% CI (23.6, 31.4)   pop 15,670
Tulare       29.4 %  95% CI (25.3, 33.9)   pop 479,468
   footprint median 26.9 %   comparison median 21.9 %   n = 12 / 46
```

**This is a level, at one vintage, and the app says so on every surface it appears on.** It is never
differenced, never trended and never placed on the same axis as the change lane.

### 4.5 The lane that disqualified itself

```
### PROBE  CDPH / CHHS — the counted ZIP-grain lane §1 named first
$ curl -s -A "curl/8.5.0" "https://data.ca.gov/api/3/action/package_show?id=death-profiles-by-zip-code"
HTTP 403   17 bytes   content-type: text/plain; charset=UTF-8
body: error code: 1009

$ curl -s -A "curl/8.5.0" "https://data.chhs.ca.gov/api/3/action/package_show?id=cdph_live-birth-by-zip-code"
HTTP 403   17 bytes   body: error code: 1009

$ curl -s -A "Mozilla/5.0 (Windows NT 10.0; Win64; x64) ... Chrome/131.0 Safari/537.36" \
       "https://data.ca.gov/dataset/death-profiles-by-zip-code"
HTTP 403
$ curl -s -A "Mozilla/5.0 ... Chrome/131.0 ..." "https://data.chhs.ca.gov/dataset/cdph_live-birth-by-zip-code"
HTTP 403

### PROBE  the state mirror
$ curl -s "https://lab.data.ca.gov/api/3/action/package_search?q=death%20profiles"
HTTP 404   13,829 bytes   content-type: text/html    (a Next.js application shell — there is no CKAN API here)

### PROBE  the alternative national route
$ curl -s -X POST "https://wonder.cdc.gov/controller/datarequest/D76"
HTTP 411     (CDC WONDER requires an XML request body and a session; not a machine-bindable lane)
```

> **2026-10-13 re-probe:** `data.ca.gov` (dataset page 308 → 200; CKAN `package_show` 200) now answers, but every
> resource it lists is a `data.chhs.ca.gov` URL, and `data.chhs.ca.gov` still returns 403 `error code: 1009` to the
> page, the API and the file itself. The lane stays empty; the live suite asserts the block where the files live.
>
> **MI-14 — `error code: 1009` is a Cloudflare *client-geography* rule, not a bot rule.** It is returned
> identically to `curl`, to a Chrome user agent and to the CKAN API, on both hosts, and it is the same
> standing block that defeats every discovery path on these two portals. **The important consequence is
> that this lane is reachable from inside California and not from here** — which makes it precisely the
> kind of source a recipe may not assume. *Guard, and it is the design:* **the lane renders EMPTY with its
> citation, on screen, in the footer and in the exports.** A customer inside their own perimeter can drop
> these files in and the lane fills; until then the app says what is missing and why, and **nothing is
> generated in its place.**

### 4.6 The generated lane — the four conditions, and how each is met

The programme footprint is the customer's own record. In the shipped template it is **generated**, and
every one of the four conditions is met explicitly:

| Condition | How it is met, exactly |
|---|---|
| **Seeded** | `Random(20260825)`. The same seed produces the same twelve counties on every build, and §6.1 asserts the membership by name. **Build note (2026-08-25):** the *pool* below reproduces exactly, but the *shuffle* does not re-execute from any standard generator seeded `20260825` (mulberry32, sfc32, xorshift32, an LCG; either candidate ordering; Fisher-Yates or sort-key). The build therefore carries the twelve **named** below as the membership - strictly more stable than a generator - and checks the other three conditions programmatically rather than assuming them. The seed still drives the generated activity counts. |
| **Derived from published aggregate figures, never from geometry** | The candidate pool is *the counties in the worst quartile of published **Children in poverty**, 2013* — a published County Health Rankings figure, read from the same trend file (14 counties). Twelve are drawn from that pool. **No distance, no adjacency, no centroid, no buffer, no area and no shape enters the draw.** The generated activity count per county is scaled to that county's published `denominator` from the change lane — again a published aggregate, never geometry. |
| **Filtered so it cannot attach to the wrong feature** | The draw is over a list of **three-digit county FIPS codes that exist in the boundary layer**, asserted 58/58 in §4.3. An activity cannot attach to a non-county, a lapsed county, or a geography from another vintage. |
| **Labelled on screen as generated** | A dashed amber callout in section 1, the `GENERATED` legend class with a heavy dashed outline on the map, a `programme_generated` column in the table **and in every export**, and a line in the popup. §6.2 asserts the word appears on all five surfaces. |

**The draw, reproduced:**

```
### PROBE  the seeded footprint
worst-quartile Children-in-poverty (2013) pool: 14 counties
FOOTPRINT (seed 20260825, 12 of 14):
   003 Alpine · 015 Del Norte · 019 Fresno · 029 Kern · 033 Lake · 039 Madera ·
   045 Mendocino · 047 Merced · 049 Modoc · 099 Stanislaus · 105 Trinity · 107 Tulare
COMPARISON A (the rest of California): 46 counties
```

> **The draw is deliberately correlated with need, and that is the point.** Organisations choose where
> they work and they choose where need is worst. A footprint drawn at random from all 58 counties would
> have flattered the design by removing the regression-to-the-mean problem that §1 names as the first
> thing standing between this screen and a finding. Drawing from the worst-quartile pool reproduces the
> real bias, and §2.1's pre-period section then shows it happening.

### 4.7 The app's own numbers, computed from the above

Every figure on screen, reproducible by re-running `build-sets.mjs` against the snapshot. *Median county
value; counties present in **both** spans only; Alpine excluded from the footprint arithmetic and named.*

```
### PROBE  the differential move
PRE  2008-2010 -> 2013-2015
   footprint    7630.6 ->  7592.6   change   -38.1   n=11   excluded=['Alpine']
   comparison   5808.5 ->  5700.9   change  -107.6   n=46   excluded=[]
   DIFFERENCE  +69.5
MAIN 2013-2015 -> 2018-2020
   footprint    7592.6 ->  8620.4   change +1027.9   n=11   excluded=['Alpine']
   comparison   5700.9 ->  6391.7   change  +690.8   n=46   excluded=[]
   DIFFERENCE  +337.1

RULE A  the rest of California (n=46)
     comparison  5700.9 -> 6391.7   change  +690.8  n=46   DIFFERENCE  +337.1
RULE B  counties inside the footprint's 2013-2015 range 6,592-11,667 (n=14)
     comparison  7337.3 -> 7986.3   change  +649.0  n=14   DIFFERENCE  +378.9
     members: Butte Calaveras Glenn Humboldt Mariposa Plumas San Joaquin Shasta Sierra
              Siskiyou Sutter Tehama Tuolumne Yuba
RULE C  the other worst-quartile child-poverty counties (n=2: Imperial, Glenn)
     comparison  6495.5 -> 7507.9   change +1012.4  n=2    DIFFERENCE  +15.5

### PROBE  the 24-span series the chart draws  (median county YPLL/100,000)
span        footprint  n   comparison  n      gap   trendbreak
1997-1999      8320.9 11       7043.5 45  +1277.4
2004-2006      8420.8 11       6345.8 46  +2075.0   1   <-- publisher break
2008-2010      7630.6 11       5808.5 46  +1822.2
2013-2015      7592.6 11       5700.9 46  +1891.7
2018-2020      8677.8 12       6391.7 46  +2286.1
2019-2021      9861.3 12       6540.6 46  +3320.8   1   <-- publisher break
2020-2022     10395.1 12       7065.5 46  +3329.5
   (all 24 spans are drawn; seven are shown here)

### PROBE  change by county across the footprint, 2013-2015 -> 2018-2020
  Alpine              — ->  28548.7          —   SUPPRESSED in the base span; UNRELIABLE flag in 2025
  Del Norte      8127.9 ->   9204.9   +1077.0
  Fresno         6961.0 ->   7511.3    +550.3
  Kern           7592.6 ->   8735.1   +1142.6
  Lake          11667.0 ->  11558.9    -108.1   <-- the one footprint county that improved
  Madera         6592.1 ->   7197.4    +605.2
  Mendocino      8000.3 ->   8620.4    +620.1
  Merced         6748.7 ->   7371.9    +623.2
  Modoc         10390.8 ->  10678.9    +288.2
  Stanislaus     7148.5 ->   7821.0    +672.5
  Trinity       10404.5 ->  14307.2  +3902.7   <-- a 3,600-person county; the median is why this is not the headline
  Tulare         7224.9 ->   7363.5    +138.7
```

**Two readings the app must not let a reader take.** The main-period difference of **+337.1** sits inside a
gap that was **+1,891.7** before the period began and had been widening since 1997 — so the difference is
not a step out of a stable relationship. And the direction is **worse for both sets**: a rising YPLL rate
across a whole state between these spans is what the published series records, not evidence that anybody's
programme harmed anybody. **Both statements are on screen, in prose, in the sections that carry the
numbers.**

### 4.8 The three framework gaps found in the shipped core

These are not data traps; they are shipped-core behaviours this design had to route around, and they are harvested
in §7.

```
### PROBE  a kpi bound to a layers.json layer      (read from the shipped source, then reproduced)
registerAppDataSources() -> manager.fromLayer(layer, store)          // no `rows` argument
FeatureLayerDataSource: this.rows = opts.rows ?? []
getStatistics(defn) -> computeStatistics(this.getFilteredView().rows, defn)   // over []
KpiCard: const shownValue = computed !== undefined ? computed.toLocaleString() : value ?? "—"
         computed = Number(res.rows?.[0]?.v ?? 0)  ->  0
$ grep -n "rows\|features" strata/packages/state/src/store.ts
   (no matches — the store carries no feature rows at all)
```

> **MI-18 — a `kpi`/`gauge` `stat` bound to a `layers.json` `layerId` renders a confident `0`, and does
> not fall back to its static `value`.** The auto-wrapped `FeatureLayerDataSource` is constructed with no
> rows and the store holds none, so `getStatistics` aggregates an empty set and `computed` is `0` rather
> than `undefined` — which means the static `value` is never reached. Separately,
> `AttributeTablePanel` does not publish to the `OutputRegistry`, so a `dataSource.fromWidget` binding
> against a `table` resolves to an empty source too. *Guard, and it is this app's rule:* **every numeral is
> computed at build time and asserted against a recomputation** (§6.1).

> **MI-19 — `SavedChart.data` is a single `{label, value}` series.** A two-line chart — footprint against
> comparison on one axis — cannot be expressed by one `SavedChart`. *Guard:* the app draws **the gap** as
> the protagonist single series, with the two levels beside it as separate charts, which is also the
> better editorial choice.

> **MI-20 — a `views` node emits `viewChange` with the literal source string `"views"`, not with its own
> id.** `ViewsRenderer` calls `env.bus.emit({ type: "viewChange", source: "views", … })`, and
> `wireConnections` matches on `trigger.source`, so a connection from a `views` node must be written
> `from: "views"` — and **only one addressable `views` node can exist per app**. *Guard:* one `views` node
> here, and §6.2 asserts there is exactly one.

### 4.9 Trap index

| # | Trap | Lane | Where it bites |
|---|---|---|---|
| **MI-1** | The PLACES feature service has **no year field**; one release, unlabelled | context | §5.2, §6.1 |
| **MI-2** | Consecutive PLACES releases **overlap by a data year** | context | §2.0 |
| **MI-3** | **21 of 44** PLACES measures absent from at least one release | context | §2.0 |
| **MI-4** | PLACES CA tract universe **8,005 → 9,070**; a GEOID join succeeds for 6,826 and is wrong | context | §6.1 |
| **MI-5** | The PLACES measure label is **identical across releases** | context | §2.0 |
| **MI-6** | PLACES CI is a **string** with leading spaces; `CountyFIPS` is 5-digit against a 3-digit key | context | §5.2, §6.1 |
| **MI-7** | CHR values carry **thousands separators** inside quoted fields | change | §5.2, §6.1 |
| **MI-8** | Every proportion in the comparable series is **2 dp**; 4 distinct values across 58 counties | change | §2.0, §2.6, §6.2 |
| **MI-9** | Suppression is a **blank cell**; the reliability flag lives in a **different file** | change | §5.2, §6.1, §6.2 |
| **MI-10** | **No `denominator` before 2011–2013**; none at all in 2009–2011 | change | §5.2, §6.1 |
| **MI-11** | `chrreleaseyear` empty on **9 of 24** spans | change | §5.2 |
| **MI-12** | The file and the publisher's documentation **disagree about breaks**, both directions | change | §5.2, §6.1 |
| **MI-13** | The change file sends **no CORS header at all** | change | §5.1 |
| **MI-14** | `data.ca.gov` / `data.chhs.ca.gov` → **403 `error code: 1009`**, a client-geography block. **2026-10-13:** `data.ca.gov`’s catalogue now answers 200, but every file it lists is on `data.chhs.ca.gov`, still 403 | empty lane | §2.6, §6.2 |
| **MI-15** | `analytic_data2025_v2` and `_v3` serve **identical bytes** | change | §5.1 |
| **MI-16** | The analytic CSV has **two header rows** | change | §5.2 |
| **MI-17** | Counties layer: `objectIdFieldName` absent in the doc, present in the query; **`Population` is a 2014 estimate** | geography | §5.2, §6.1 |
| **MI-18** | `kpi.stat` over a `layerId` source renders **`0`**; `table` publishes no output | framework | §2.6, §6.1 |
| **MI-19** | `SavedChart.data` is a **single series** | framework | §2.6 |
| **MI-20** | `views` emits `viewChange` with the literal source **`"views"`** | framework | §2.4, §6.2 |
| **MI-21** | The trend file's `county` is **truncated to 20 characters** for the spans 2013-2015 ... 2017-2019 - 60 names for 58 counties, in this app's own base span | change | §4.2, §5.2, §6.1 |

---

## 5. Build steps

**The path: React `<StrataApp config={AppLayout}>`.** The J.5 layout engine, the `views` node's `mapState`,
the structured `ThemeSpec` and the WIF `connections` are all load-bearing here, and none of them exists on
the vanilla path. Two build-time GeoJSON files, one `layers.json`, one `AppLayout`.

### 5.1 Retrieve the snapshot — once, deliberately, and never at runtime

```bash
mkdir -p data/snapshot
# the change lane, and the flag file that completes it
curl -fsS -o data/snapshot/chr_trends_2025.csv \
  "https://www.countyhealthrankings.org/sites/default/files/media/document/chr_trends_csv_2025.csv"
curl -fsS -o data/snapshot/chr_analytic_2025.csv \
  "https://www.countyhealthrankings.org/sites/default/files/media/document/analytic_data2025_v3.csv"
# the geography
curl -fsS -o data/snapshot/ca_counties.geojson \
  "https://services.gis.ca.gov/arcgis/rest/services/Boundaries/CA_Counties/FeatureServer/0/query?where=1%3D1&outFields=FIPS,County&returnGeometry=true&outSR=4326&geometryPrecision=5&f=geojson"
# the level context
curl -fsS -o data/snapshot/places_counties_ca.json \
  "https://services3.arcgis.com/ZvidGQkLaDJxRSJ2/arcgis/rest/services/PLACES_LocalData_for_BetterHealth/FeatureServer/2/query?where=StateAbbr%3D%27CA%27&outFields=CountyName,CountyFIPS,TotalPopulation,GHLTH_CrudePrev,GHLTH_Crude95CI&returnGeometry=false&f=json"
# stamp the retrieval, and the sizes, so the footer prints a provenance that was actually retrieved
python - <<'PY' > data/snapshot/SNAPSHOT.json
import json,os,datetime
f=lambda p: {"bytes": os.path.getsize(p)}
print(json.dumps({
 "retrieved": datetime.date.today().isoformat(),
 "change":  {"file":"chr_trends_2025.csv","release":"2025","last_modified":"2025-03-06", **f("data/snapshot/chr_trends_2025.csv")},
 "flags":   {"file":"chr_analytic_2025.csv","release":"2025", **f("data/snapshot/chr_analytic_2025.csv")},
 "geography":{"file":"ca_counties.geojson","publisher":"CA Dept of Finance / California state geoportal", **f("data/snapshot/ca_counties.geojson")},
 "context": {"file":"places_counties_ca.json","release":"2025","model_based":True, **f("data/snapshot/places_counties_ca.json")},
 "empty_lane":{"name":"CDPH ZIP-code death and live-birth profiles",
               "status":"EMPTY — HTTP 403 error code 1009 from data.ca.gov and data.chhs.ca.gov",
               "generated_substitute": None}
}, indent=2))
PY
```

**Rules that are rules, not preferences.**

- **`-f` on every fetch.** MI-14's host answers **403 with a 17-byte body**; without `-f` that lands on
  disk as a file and the build parses an error page as data.
- **`geometryPrecision=5`** on the polygon pull — about a metre, far beyond what a county line means, and
  it keeps the file at 4.45 MB.
- **The `_v3` filename is recorded in `SNAPSHOT.json` but proves nothing** (MI-15) — the byte count and the
  retrieval date are the provenance, not the URL suffix.
- **Nothing is fetched at run time.** The app makes no outbound call; MI-13 makes that mandatory for the
  change lane anyway, and the perimeter rule makes it mandatory for all of them.

### 5.2 Build the two layers — `scripts/build-sets.mjs`

One script, deterministic, no network. It emits `data/sets.geojson` (58 × 3 = **174** features) and
`data/change.geojson` (58 × 2 = **116** features), plus `data/figures.json` — every numeral the layout
prints.

1. **Parse the change lane, defensively.** Strip thousands separators from `rawvalue`, `cilow`, `cihigh`,
   `numerator`, `denominator` (**MI-7**) and **throw** on a value that will not parse — never coerce to
   `0`. Read `trendbreak` and `differflag` as flags, and **do not** read `chrreleaseyear` as a date
   (**MI-11**).
2. **Join the reliability flag.** Read `chr_analytic_2025.csv` skipping **two** header rows (**MI-16**) and
   carry `Premature Death flag` onto every county. Materialise one column, `publisher_flag`, with the
   literal values `ok` · `unreliable` · `suppressed`, where **`suppressed` is a blank `rawvalue` in the
   trend file** and `unreliable` is the annual file's flag `1` (**MI-9**).
3. **Build the comparability rule as data, from the union of both sources** (**MI-12**). A span pair is
   comparable only if no span between them carries `trendbreak=1` **and** the publisher's documentation
   states no break across them. Write the result as a `trend_break_note` column carrying the human
   sentence, or empty. The build **throws** if the recipe's chosen pair is not comparable — the two chosen
   pairs, `2008-2010 → 2013-2015` and `2013-2015 → 2018-2020`, both clear it, and `2018-2020 → 2020-2022`
   deliberately does **not** (the 2019-2021 break sits between them).
4. **Aggregate with the median, on a balanced panel** (**MI-10**). For each set and each span pair, keep
   only counties with a published value in **both** spans, take the median of the published county values,
   and record `n` and the names of the excluded counties. **Do not weight by `denominator`** — it does not
   exist before 2011–2013 and a weighted pre-period silently divides by zero.
5. **Draw the footprint** under the four conditions of §4.6, seeded `20260825`, from the worst-quartile
   child-poverty pool, over the 58 FIPS codes present in the boundary layer.
6. **Build the three comparison rules** and, for each, a full `role` assignment per county:
   `footprint` · `comparison` · `not in this comparison`.
7. **Join the level context**, slicing `CountyFIPS[2:]` to three digits (**MI-6**) and parsing
   `GHLTH_Crude95CI` with an explicit regex — `/^\(\s*([\d.]+),\s*([\d.]+)\)$/` — asserting both bounds are
   numeric.
8. **Emit `sets.geojson`** — one feature per county per rule, carrying `fips` `county` `rule` `role`
   `rule_label` `rule_n` `programme_activities` `programme_generated`.
9. **Emit `change.geojson`** — one feature per county per span pair, carrying `fips` `county` `span_pair`
   `value_a` `value_b` `change` `ci_low_a` `ci_high_a` `ci_low_b` `ci_high_b` `direction`
   (`worse`/`better`/`suppressed`/`unreliable`) `publisher_flag` `trend_break_note` `role_a` `role_b`
   `role_c` `places_ghlth` `places_ghlth_ci` `change_basis` `context_basis`.
10. **Emit `figures.json`** and **inject it into the `AppLayout`** at build time, so no numeral is typed by
    hand (**MI-18**).
11. **Assert the snapshot's own shape before writing anything:** 58 counties in the boundary file, 58
    matched on FIPS, 15 measures in the trend file, 24 spans for measure id `1`, and Alameda 2020–2022
    equal to `5217.15`. A build that cannot reproduce those **fails** rather than emitting a plausible file.

### 5.3 Write `layers.json`

Two operational layers, keyless OSM basemap, everything EPSG:4326.

```jsonc
{
  "version": "1",
  "spatialReference": { "wkid": 4326 },
  "initialState": { "viewpoint": { "targetGeometry": {
    "xmin": -124.41, "ymin": 32.53, "xmax": -114.13, "ymax": 42.01,
    "spatialReference": { "wkid": 4326 } } } },
  "baseMap": { "title": "OSM Gray (VersaTiles)", "baseMapLayers": [ {
    "id": "vt-gray", "layerType": "VectorTileLayer",
    "styleUrl": "https://tiles.versatiles.org/assets/styles/gray/style.json",
    "copyright": "© OpenStreetMap contributors · ESA WorldCover 2021 · style © VersaTiles" } ] },
  "operationalLayers": [
    {
      "id": "sets", "title": "Where the organisation worked, and what it is compared against",
      "layerType": "GeoJSON",
      "source": { "kind": "geojson", "url": "data/sets.geojson" },
      "visibility": true, "opacity": 1,
      "attribution": "Boundaries: California state geoportal / CA Department of Finance · Programme footprint: GENERATED (seeded 20260825), not measured",
      "layerDefinition": {
        "definitionExpression": "rule = 'A'",
        "drawingInfo": { "renderer": {
          "type": "uniqueValue", "field1": "role", "defaultSymbol": null,
          "uniqueValueInfos": [
            { "value": "footprint", "label": "Where the organisation worked — GENERATED lane",
              "symbol": { "type": "esriSFS", "style": "esriSFSSolid", "color": [122, 83, 18, 46],
                "outline": { "type": "esriSLS", "style": "esriSLSDash", "color": [122, 83, 18, 255], "width": 1.8 } } },
            { "value": "comparison", "label": "Comparison set — under the rule named on screen",
              "symbol": { "type": "esriSFS", "style": "esriSFSSolid", "color": [15, 107, 99, 34],
                "outline": { "type": "esriSLS", "style": "esriSLSSolid", "color": [15, 107, 99, 150], "width": 0.7 } } },
            { "value": "not in this comparison", "label": "Not in this comparison",
              "symbol": { "type": "esriSFS", "style": "esriSFSNull",
                "outline": { "type": "esriSLS", "style": "esriSLSSolid", "color": [92, 85, 76, 90], "width": 0.5 } } }
          ] } },
        "fields": [
          { "name": "OBJECTID", "type": "esriFieldTypeOID", "alias": "ID" },
          { "name": "county", "type": "esriFieldTypeString", "alias": "County" },
          { "name": "fips", "type": "esriFieldTypeString", "alias": "County FIPS" },
          { "name": "rule", "type": "esriFieldTypeString", "alias": "Comparison rule" },
          { "name": "rule_label", "type": "esriFieldTypeString", "alias": "The rule, in words" },
          { "name": "rule_n", "type": "esriFieldTypeInteger", "alias": "Counties in the comparison set" },
          { "name": "role", "type": "esriFieldTypeString", "alias": "Role under this rule" },
          { "name": "programme_activities", "type": "esriFieldTypeInteger", "alias": "Activities (GENERATED)" },
          { "name": "programme_generated", "type": "esriFieldTypeString", "alias": "Footprint lane" }
        ]
      },
      "popupInfo": {
        "title": "{county} County",
        "fieldInfos": [
          { "fieldName": "role", "label": "Role under this rule", "visible": true },
          { "fieldName": "rule_label", "label": "The comparison rule in force", "visible": true },
          { "fieldName": "rule_n", "label": "Counties in the comparison set", "visible": true },
          { "fieldName": "programme_activities", "label": "Activities in the reporting year (GENERATED, not measured)", "visible": true },
          { "fieldName": "programme_generated", "label": "Footprint lane", "visible": true }
        ]
      }
    },
    {
      "id": "change", "title": "Change in years of potential life lost before 75, per 100,000",
      "layerType": "GeoJSON",
      "source": { "kind": "geojson", "url": "data/change.geojson" },
      "visibility": true, "opacity": 1,
      "attribution": "County Health Rankings & Roadmaps 2025 trend file (University of Wisconsin Population Health Institute / RWJF); measure built from NCHS Natality and Mortality files · Level context: CDC PLACES 2025 release, model-based",
      "layerDefinition": {
        "definitionExpression": "span_pair = '2013-2015>2018-2020'",
        "drawingInfo": { "renderer": {
          "type": "classBreaks", "field": "change", "defaultSymbol": null,
          "classBreakInfos": [
            { "classMaxValue": -250, "label": "Fell more than 250",
              "symbol": { "type": "esriSFS", "style": "esriSFSSolid", "color": [37, 107, 60, 90],
                "outline": { "type": "esriSLS", "style": "esriSLSSolid", "color": [37, 107, 60, 160], "width": 0.6 } } },
            { "classMaxValue": 0, "label": "Fell",
              "symbol": { "type": "esriSFS", "style": "esriSFSSolid", "color": [37, 107, 60, 45],
                "outline": { "type": "esriSLS", "style": "esriSLSSolid", "color": [37, 107, 60, 130], "width": 0.6 } } },
            { "classMaxValue": 750, "label": "Rose up to 750",
              "symbol": { "type": "esriSFS", "style": "esriSFSSolid", "color": [156, 43, 43, 45],
                "outline": { "type": "esriSLS", "style": "esriSLSSolid", "color": [156, 43, 43, 130], "width": 0.6 } } },
            { "classMaxValue": 100000, "label": "Rose more than 750",
              "symbol": { "type": "esriSFS", "style": "esriSFSSolid", "color": [156, 43, 43, 95],
                "outline": { "type": "esriSLS", "style": "esriSLSSolid", "color": [156, 43, 43, 170], "width": 0.8 } } }
          ] } },
        "fields": [
          { "name": "OBJECTID", "type": "esriFieldTypeOID", "alias": "ID" },
          { "name": "county", "type": "esriFieldTypeString", "alias": "County" },
          { "name": "span_pair", "type": "esriFieldTypeString", "alias": "Spans compared" },
          { "name": "value_a", "type": "esriFieldTypeDouble", "alias": "First span (YPLL per 100,000)" },
          { "name": "value_b", "type": "esriFieldTypeDouble", "alias": "Second span (YPLL per 100,000)" },
          { "name": "change", "type": "esriFieldTypeDouble", "alias": "Change" },
          { "name": "ci_low_b", "type": "esriFieldTypeDouble", "alias": "Second span, 95% CI low" },
          { "name": "ci_high_b", "type": "esriFieldTypeDouble", "alias": "Second span, 95% CI high" },
          { "name": "publisher_flag", "type": "esriFieldTypeString", "alias": "Publisher flag" },
          { "name": "trend_break_note", "type": "esriFieldTypeString", "alias": "Comparability note" },
          { "name": "places_ghlth", "type": "esriFieldTypeDouble", "alias": "Fair or poor health, % (model-based)" },
          { "name": "places_ghlth_ci", "type": "esriFieldTypeString", "alias": "…95% CI" },
          { "name": "change_basis", "type": "esriFieldTypeString", "alias": "Change: source and vintage" },
          { "name": "context_basis", "type": "esriFieldTypeString", "alias": "Context: source and vintage" }
        ]
      },
      "popupInfo": {
        "title": "{county} County",
        "fieldInfos": [
          { "fieldName": "value_a", "label": "First span", "visible": true, "format": { "digitSeparator": true, "places": 1 } },
          { "fieldName": "value_b", "label": "Second span", "visible": true, "format": { "digitSeparator": true, "places": 1 } },
          { "fieldName": "change", "label": "Change", "visible": true, "format": { "digitSeparator": true, "places": 1 } },
          { "fieldName": "ci_low_b", "label": "Second span, 95% CI low", "visible": true, "format": { "digitSeparator": true, "places": 1 } },
          { "fieldName": "ci_high_b", "label": "Second span, 95% CI high", "visible": true, "format": { "digitSeparator": true, "places": 1 } },
          { "fieldName": "publisher_flag", "label": "Publisher flag", "visible": true },
          { "fieldName": "trend_break_note", "label": "Comparability note", "visible": true },
          { "fieldName": "places_ghlth", "label": "Fair or poor health, % — MODEL-BASED, one vintage, never the thing that moved", "visible": true },
          { "fieldName": "places_ghlth_ci", "label": "…95% confidence interval", "visible": true },
          { "fieldName": "change_basis", "label": "Change: source and vintage", "visible": true },
          { "fieldName": "context_basis", "label": "Context: source and vintage", "visible": true }
        ]
      }
    }
  ]
}
```

**Choices that are rules, not taste.** Polygon fills at **α ≈ 34–95 / 255** so the county lines stay
readable under paint. The `GENERATED` footprint carries a **dashed** outline, so the generated lane is
distinguishable from the measured classes without colour. `defaultSymbol: null` on both renderers, so a
value the build did not anticipate paints **nothing** rather than a default-coloured polygon that would
read as an unexplained state. `esriSMSPath` appears nowhere — there are no markers at all. **No
`refreshIntervalSeconds`** on either layer: these numbers move once a year. A section hides a layer by
setting its `definitionExpression` to `1=0`, which is a filter that matches nothing rather than a
visibility toggle — deliberate, because it keeps the layer in the legend and in the layer list, where its
absence from the current section is visible rather than silent.

### 5.4 Prompt-script — the successive `.claude` prompts

Run in a fresh project, in order.

1. **`/new-app`** — *"A light, editorial scroll page for one non-profit's annual impact reporting. A
   persistent header, a hero, then a two-column body: a narrative rail of eight sections on the left and a
   pinned map stage on the right that repaints as each section is advanced. Below the story, a 58-row
   county table and the export row. React `<StrataApp>`. English only, LTR."*
2. **`/create-map`** — *"Create `layers.json` from `data/sets.geojson` and `data/change.geojson`,
   EPSG:4326, OSM Gray (`vt-gray`) basemap, initial viewpoint −124.41,32.53 → −114.13,42.01, opening with `sets`
   filtered to `rule = 'A'` and `change` filtered to `span_pair = '2013-2015>2018-2020'`."*
3. **`/symbology`** — *"Give `sets` a uniqueValue renderer on `role` with three classes — footprint
   (amber, dashed outline, labelled GENERATED), comparison (teal), not in this comparison (hollow). Give
   `change` a four-class classBreaks renderer on `change`, green below zero and red above, `defaultSymbol`
   null on both."*
4. **`/popup`** — *"On `change`, a popup titled `{county} County` showing both spans, the change, the
   second span's 95 % interval, the publisher flag, the comparability note, the model-based level context
   with its interval, and both basis strings. On `sets`, the role, the rule in force, the comparison-set
   size and the generated activity count labelled GENERATED."*
5. **`/app`** — *"Author the `AppLayout` of §2.3: header with the title and a `theme-switch`; a hero; a row
   of a `views` node (nav slides, eight views each with a `mapState`) beside a sticky map column carrying
   the stage and the reading card; then the report section with the county table, `data-actions`, `print`
   and `share`; a footer carrying the four provenance lines and the empty lane. Structured light theme,
   `fonts.scale: spacious`, primary `#0f6b63`."*
6. **`/panel`** — *"Add the county attribute table bound to the `change` layer, virtualized, with the
   twelve columns of §2.3 and the aliases given there."*
7. **`/export`** — *"Wire the CSV/GeoJSON export on the table and a composed PDF via `print`, and make
   `publisher_flag`, `trend_break_note`, `programme_generated`, `change_basis` and `context_basis` columns
   in every export."*

### 5.5 What the builder must refuse

- **To fill the ZIP-grain lane.** It is empty because a publisher's host refused a machine fetch. It stays
  empty, labelled, with its citation. **Generating a counted-events lane is fabricating a public-health
  figure**, and no framing makes it acceptable.
- **To render a suppressed or unreliable cell as a number without its word**, or as zero, anywhere —
  screen, popup, table, CSV, GeoJSON or PDF.
- **To compare a span pair the build's own comparability rule rejects.** `2018-2020 → 2020-2022` looks like
  the most current and most interesting comparison on the page and is barred by the publisher's own
  2019-2021 break. The build throws; it does not warn.
- **To show a proportion measure as a change.** Eight of the fifteen are levels here, with the reason.
- **To sum, average or weight the footprint's counties by the boundary layer's `Population`** (a 2014
  estimate, MI-17) or by the change lane's `denominator` on any span before 2011–2013 (MI-10).
- **To add a travel, distance, drive-time or ratio-to-provider axis of any kind**, a live status lane, a
  forward-looking scenario, a selection tray, a swipe pane, a brushable residual, a facility profile or a
  ranking. Each belongs to a sibling, and §0.1 names them.
- **To write anything, anywhere.** There is no write path in this category and this app never acquires one.

---

## 6. Verify the app — in its own terms

Three suites plus a driven pass. The test of this application is not "does it render" but **"can it be made
to over-claim"** — every case below is an attempt to get a number off this page without the thing that
qualifies it.

### 6.1 `data.test.ts` — the snapshot, the joins and the arithmetic (offline, against the built GeoJSON)

| # | Assertion | Guards |
|---|---|---|
| D1 | `ca_counties.geojson` has **58** features and **58** distinct three-digit `FIPS` | the geography |
| D2 | CHR CA `countycode` ∩ boundary `FIPS` = **58**, and the set difference is **empty in both directions** | the silent-join bug — a join that returns nothing looks exactly like a data gap |
| D3 | Alameda County, `Premature death`, `2020-2022` parses to **5217.15** — and the raw cell is the literal string `5,217.15` | **MI-7** |
| D4 | The build **throws** on a `rawvalue` it cannot parse; no code path coerces an unparseable value to `0` | **MI-7** |
| D5 | `publisher_flag` is `suppressed` for Alpine in `2013-2015`, `unreliable` for Alpine and Sierra in the 2025 annual file, and `ok` for the other 56 | **MI-9** |
| D6 | **No `change` value exists where either span was blank** — the count of `change = null` equals the count of `publisher_flag = 'suppressed'` in that span pair, and **no such feature carries `change = 0`** | the zero-for-absence defect |
| D7 | The comparability rule is the **union** of the file's `trendbreak` and the documentation's stated breaks: the build knows about `Premature death` 2004-2006 and 2019-2021, `Unemployment rate` 2010, `Uninsured` 2008 **and** `Children in poverty` 2005 | **MI-12** |
| D8 | The build **throws** for the span pair `2018-2020 → 2020-2022`, and succeeds for `2013-2015 → 2018-2020` and `2008-2010 → 2013-2015` | **MI-12**, §5.5 |
| D9 | No aggregate anywhere uses `denominator` on a span before `2011-2013`; a lint case asserts the median path is the only set aggregate | **MI-10** |
| D10 | The footprint under seed `20260825` is exactly the twelve counties named in §4.6, **by name** | the four conditions |
| D11 | The footprint's candidate pool is derived from `Children in poverty` values only — a lint case asserts **no geometry function** (`area`, `centroid`, `distance`, `buffer`, `intersects`) appears anywhere in the draw | condition 2 of the four |
| D12 | Every footprint FIPS exists in the boundary layer; the draw over a fixture with an invented FIPS **throws** | condition 3 of the four |
| D13 | `sets.geojson` has **174** features (58 × 3 rules); each rule's `role` counts are A 12/46/0, B 12/14/32, C 12/2/44 | §2.1 |
| D14 | The differential move reproduces **+337.1 (A) · +378.9 (B) · +15.5 (C)** and the pre-period **+69.5**, to one decimal, from the snapshot | every number in §2.1 |
| D15 | Every set aggregate carries its `n` and the **names** of the counties excluded from it; the footprint main-period `n` is **11** and the excluded name is `Alpine` | the denominator that moves |
| D16 | The 24-span series has **24** points per set, and the two spans carrying `trendbreak = 1` are marked in the series data | §2.1's chart |
| D17 | `places_ghlth_ci` parses to two numeric bounds for all 58 counties, and `CountyFIPS[2:]` matches 58 of 58 | **MI-6** |
| D18 | No PLACES value is differenced anywhere; a lint case asserts no arithmetic operator is applied between two `places_*` fields | **MI-1 … MI-5** |
| D19 | Every feature in both layers carries `change_basis` and `context_basis`, both non-empty, both read from `SNAPSHOT.json` rather than hard-coded — mutate the fixture and assert the strings change | provenance that was never retrieved |
| D20 | `OBJECTID` is 1…174 and 1…116, unique and integer; no feature carries an inherited OID or a field named `objectIdFieldName` | **MI-17** |
| D21 | Nothing in the build reads the boundary layer's `Population` field | **MI-17** |
| D22 | Re-running the build twice produces **byte-identical** GeoJSON | seeded, and reproducible |

### 6.2 `render.test.ts` — the page, offline (jsdom + the compiled style)

| # | Assertion | Guards |
|---|---|---|
| R1 | `sets` compiles **three** `uniqueValue` classes and `change` **four** `classBreaks` classes; `defaultSymbol` is `null` on both — a value the build did not anticipate paints nothing | an unexplained state |
| R2 | The `footprint` class compiles a **dashed** outline; the generated lane is distinguishable without colour | §2.5 |
| R3 | Measured contrast: every one of the nine informational roles in §2.5 clears **4.5:1** against both its panel and its app background, **in light and in dark** | measured, not asserted in prose |
| R4 | The literal word **GENERATED** appears on five surfaces: the section-1 callout, the legend label, the popup, the table column and the CSV header | condition 4 of the four |
| R5 | A suppressed county renders the literal string **"suppressed — not published for this span"** in the popup and the table, and **never** `0` or a blank | §0.3 rule 2 |
| R6 | An `unreliable` county renders the literal word **"unreliable"** beside its value, everywhere the value appears | **MI-9** |
| R7 | Every visible surface carries *"a screen, not an evaluation"* and *"a single programme, agency or service system cannot take sole responsibility, or credit"* — hero, splash, reading card, PDF and **CSV header row** | §0.3 rule 6 |
| R8 | The reading card names the comparison rule **and** its `n` in the same string; a fixture with a changed rule changes both | §2.1 |
| R9 | The eight proportion measures appear in the section-6 table with `how_this_app_renders_it = "level only"` and a non-empty `reason`; **none of them appears in `change.geojson`** | **MI-8** |
| R10 | The section-7 `placeholder` renders the empty-lane text including the literal strings `403` and `error code: 1009` | **MI-14** |
| R11 | The layout contains exactly **one** `views` node, and every `viewChange` connection is written `from: "views"` | **MI-20** |
| R12 | No `kpi` or `gauge` in the layout carries a `stat` property; every numeral is a literal injected from `figures.json` | **MI-18** |
| R13 | No `dataSource.fromWidget` binding appears anywhere in the layout | **MI-18** |
| R14 | The layout declares no `lang-switch`, no locale table, and `dir` is `ltr` on the root | §0.3 rule 10 |
| R15 | The layout declares no `updateRecord` action, no editable widget and no `refreshIntervalSeconds` | §0.3 rule 5 |
| R16 | No `autoPlay`, no `timer` connection, no `extentChange` connection, no `swipe`, no `carto`, no travel or routing widget anywhere | §0.1 |
| R17 | The county table caption reads **"58 of 58 shown"**, and a truncated fixture changes it to `"N of 58 shown — capped, not complete"` | never truncate silently |
| R18 | The footer renders all four provenance lines **and** the empty lane, and the `print` composition includes the footer | a caveat that does not ride in the output |

### 6.3 `drive.mjs` — the real browser (headless Chrome over CDP)

| # | Step | Assertion |
|---|---|---|
| B1 | Load; the splash appears | It appears **on every load** (`once: false`) and its body carries the screen-not-an-evaluation sentence and the generated-lane sentence |
| B2 | Dismiss; read the opening view | The app opens on **section 1 with the footprint painted** — the signature is visible on the first screen, not three sections in |
| B3 | Press **Next** to section 2 | The stage repaints from the `sets` layer to the `change` layer, the viewpoint holds, and the section's three numerals read 7,592.6 / 8,620.4 / +1,027.9 |
| B4 | Advance to section 3 | The stage repaints to the pre-period span pair; the three-line chart renders 24 points per series; the two break spans are marked |
| B5 | Advance to section 4 | The reading card reads **+337.1** and its basis line names Rule A and 46 counties |
| B6 | Section 5 — click **Rule B** | The stage repaints; the reading moves to **+378.9**; the URL gains `rule=B` |
| B7 | Click **Rule C** | The reading moves to **+15.5**; a `warn` message appears naming the two-county comparison; the URL reads `rule=C` |
| B8 | Reload the URL from B7 | The page returns to the same section **and** the same rule — a quoted reading cannot arrive without its rule |
| B9 | Scroll to the report table; click a county row | The stage flies to that county, flashes it and opens its popup |
| B10 | Click the **same row again** | The selection **releases** — highlight cleared, popup closed, no fly |
| B11 | Click a county on the map | The table scrolls to and highlights its row, and the section-8 detail pane fills. Master–detail is bidirectional |
| B12 | Click **Alpine County** | Popup, table row and detail pane all read **"suppressed — not published for this span"** and **"unreliable"**; no cell shows `0` or a blank |
| B13 | Export the CSV | Open it: `publisher_flag`, `trend_break_note`, `programme_generated`, `change_basis` and `context_basis` are present as **columns**; a suppressed row's change cell is **empty with `publisher_flag = suppressed`**, never `0` |
| B14 | Compose the PDF | The composed page carries the hero disclaimer, the reading with its rule and `n`, the footer's four provenance lines and the empty-lane note. **It does not read as an evidence dossier** — no threshold, no authority, no cohort list |
| B15 | Toggle to dark | Every informational role still clears 4.5:1 against computed styles; the basemap swaps to OSM Gray Dark (`vt-gray-dark`); the two data hues are unchanged; no numeral changes |
| B16 | Resize to `small` | The body collapses to a column, the stage moves **above** the rail and stays sticky at 44 vh, the numerals become a two-column grid and **none is dropped** |
| B17 | Watch the page for 120 s with no input | **Nothing changes.** No auto-advance, no rotation, no refresh, no freshness indicator, no interrupt |
| B18 | Search the DOM and the network log | **Zero outbound requests** after first paint other than basemap tiles; no request to `countyhealthrankings.org`, `data.cdc.gov`, `services.gis.ca.gov` or any CDPH host |

### 6.4 The gate

The recipe ships when: all three suites are green; **B2 passes** — the app opens on a view where its own
signature is visible, confirmed by screenshot rather than by reasoning; every number in §2.1 and §4.7 is
reproducible by re-running `build-sets.mjs` from the snapshot; the CSV and the PDF both carry the withheld
causal claim; and a reader who has seen the other applications in this family would name this one on sight
as a different product — an argument read down a page with a map holding still beside it, not a curve with
a rule on it, not a brushable residual, not a scoreboard that recomputes when you pan, and not a hearing
packet in an editorial cover.

---

## 7. Harvest into `strata/docs/troubleshooting.md`

Seven entries. Each cost something in this build, and each is written **symptom → cause → guard**.

**§1 · Services and fields**

1. **`[data]` A published time series can round its comparable file and keep full precision in its
   non-comparable one.** *Symptom:* a change read across a whole state produces a handful of distinct
   values, and the choropleth looks like a four-class map that nobody classified. *Cause:* the publisher
   rounds proportions to two decimal places in the file it declares comparable across years, while the
   per-year file carries ten significant figures — the precision and the comparability live in different
   files and you can have either, not both. *Guard:* count the **distinct values across all units in one
   period** before binding a measure to a change read. Four distinct values across 58 counties is not a
   measure, it is a bucket. Render such a measure as a level, with the reason on screen.

2. **`[data]` The suppression flag and the suppressed value can live in different files.** *Symptom:* one
   unit renders five times the state median and leads every ranking; nothing in the row says the publisher
   distrusts it. *Cause:* the comparable file communicates suppression as a **blank cell** and carries no
   flag column at all; the `0 = No Flag / 1 = Unreliable / 2 = Suppressed` column exists only in the annual
   release. *Guard:* join the flag file, materialise one `publisher_flag` column with literal words, and
   render **"suppressed"** and **"unreliable"** as words on every surface. A blank a reader will read as
   zero is a disclosure defect; a flagged outlier rendered bare is worse, because it will be quoted.

3. **`[data]` A publisher's data file and a publisher's documentation can disagree about which years are
   comparable — in both directions.** *Symptom:* a comparability rule built from the data flags breaks the
   documentation does not mention, and misses one the documentation states. *Cause:* the flag column and
   the prose are maintained separately. *Guard:* build the rule from the **union**, record which source
   asserted each break, and **throw** rather than warn when a requested comparison crosses one. Neither
   source alone is a complete statement.

4. **`[data]` `error code: 1009` is a client-geography block, not a bot block.** *Symptom:* a state open-data
   portal returns HTTP 403 with a 17-byte `text/plain` body to `curl`, to a browser user agent and to the
   CKAN API alike, while the same dataset is plainly reachable for colleagues elsewhere. *Cause:* a
   Cloudflare rule keyed on the requesting client's country, not on the request's shape. *Guard:* do not
   spend a day on user agents and headers. Record the lane as **reachable from inside the customer's
   geography and not from the build machine**, render it **empty with its citation**, and design the app so
   the customer can fill it behind their own perimeter. Never generate a substitute. And always fetch with
   `curl -f`: a 17-byte error page written to disk is parsed by the next step as data.

5. **`[data]` A version-suffixed download URL can prove nothing about which version you hold.**
   *Symptom:* `…_v2.csv` and `…_v3.csv` return the same byte count and identical values. *Cause:* the
   publisher republishes under a new name without changing content, and leaves the old name resolving.
   *Guard:* record the **byte count, `last-modified` and retrieval date** in a snapshot manifest; those are
   the provenance. The filename is not.

**§2 · The app framework**

6. **`[app]` A `kpi`/`gauge` `stat` bound to a `layers.json` `layerId` renders a confident `0`, and never
   falls back to its static `value`.** *Symptom:* every KPI on a GeoJSON-backed page reads `0`; nothing
   errors, no test fails, and the page looks finished. *Cause:* `registerAppDataSources` auto-wraps the
   layer with `manager.fromLayer(layer, store)` and passes **no rows**; `FeatureLayerDataSource` defaults
   `rows` to `[]` and the store carries no feature rows at all, so `getStatistics` aggregates an empty set
   and `KpiCard` sets `computed = Number(res.rows?.[0]?.v ?? 0)` — which is `0`, not `undefined`, so the
   `value ?? "—"` fallback is unreachable. The same shape bites `dataSource.fromWidget` against a `table`:
   `AttributeTablePanel` does not publish to the `OutputRegistry`, so the output source is empty too.
   *Guard:* on a snapshot-backed app, **compute every numeral at build time and inject it as a literal**,
   and assert in the render suite that no `kpi` carries a `stat`. Reach for `stat` only where the app
   itself registers a source with rows.

7. **`[app]` A `views` node emits `viewChange` with the literal source `"views"`, and a scroll page does not
   advance one by scrolling.** *Symptom (a):* a connection written `from: "<my-views-id>"` never fires.
   *Cause (a):* `ViewsRenderer` emits `{ type: "viewChange", source: "views" }` — a constant, not the
   node's id — and `wireConnections` matches on `trigger.source`, so the connection must be written
   `from: "views"` and **only one `views` node per app is addressable**. *Symptom (b):* a scroll-story
   layout is authored expecting sections to advance as they scroll into view, and nothing happens.
   *Cause (b):* `animate: "scroll-reveal"` is an **entrance animation**, not a trigger, and there is no
   scroll-position emitter in the shipped core. *Guard:* write `from: "views"`, keep one `views` node, and
   author the story to advance on the slide stepper or an inline `button`. `mapState` still applies on
   every advance with no wiring, so the pinned-stage silhouette survives intact — what is missing is
   advance-on-scroll, and a recipe that wants it must say so.

---

## 8. Sources

**The change lane.**

- County Health Rankings & Roadmaps — **2025 Trends CSV**,
  `https://www.countyhealthrankings.org/sites/default/files/media/document/chr_trends_csv_2025.csv`
  (60,386,144 bytes, `last-modified` 2025-03-06; 745,088 rows; 15 measures; California 13,572 county rows
  across 58 counties).
- County Health Rankings & Roadmaps — **2025 Annual Analytic CSV**,
  `…/analytic_data2025_v3.csv` (13,085,361 bytes; 796 columns; the `0/1/2` reliability flag).
- County Health Rankings & Roadmaps — **2025 Trends Data Documentation**,
  `…/Trends%20documentation%202025.pdf` (343,283 bytes) — the definitions of `Trendbreak` and `Differflag`,
  and the per-measure statement of breaks.
- County Health Rankings & Roadmaps — **2025 Technical Documentation**,
  `…/CHRR%20Technical%20Documentation%202025_2.pdf`, and *Measuring Progress & Change*,
  `https://www.countyhealthrankings.org/health-data/measuring-progress-change`.
- Underlying data system for *Premature death*: **NCHS Natality and Mortality files** and the **Census
  Population Estimates Program**, via CDC WONDER `https://wonder.cdc.gov/ucd-icd10.html`.

**The geography.**

- California state geoportal — **CA_Counties**,
  `https://services.gis.ca.gov/arcgis/rest/services/Boundaries/CA_Counties/FeatureServer/0`
  (58 features; `copyrightText: 'CA Department of Finance'`; `Population` is a **2014** DOF estimate).

**The level context.**

- CDC **PLACES: Local Data for Better Health**, county layer,
  `https://services3.arcgis.com/ZvidGQkLaDJxRSJ2/arcgis/rest/services/PLACES_LocalData_for_BetterHealth/FeatureServer/2`
  (2025 release; model-based; 58 California counties; every estimate with its 95 % CI).
- The six PLACES tract releases used only to measure the multi-vintage finding of §4.1:
  `4ai3-zynv` (2020) · `373s-ayzu` (2021) · `nw2y-v4gm` (2022) · `em5e-5hvn` (2023) · `ai6z-tcin` (2024) ·
  `cwsq-ngmh` (2025), all at `https://data.cdc.gov/resource/<id>.json`.
- CDC PLACES methodology — *PLACES: Local Data for Better Health*,
  `https://pmc.ncbi.nlm.nih.gov/articles/PMC9258452/` — the publisher's own caution against using the
  estimates to assess change or evaluate intervention effects over time.

**The lane that is empty, cited so its absence is legible.**

- CDPH — **Death Profiles by ZIP Code**, `https://data.ca.gov/dataset/death-profiles-by-zip-code`
  (HTTP **403**, `error code: 1009`, 2026-08-25).
- CDPH — **Live Birth Profiles by ZIP Code**,
  `https://data.chhs.ca.gov/dataset/cdph_live-birth-by-zip-code` (HTTP **403**, `error code: 1009`,
  2026-08-25).
- Counts under eleven are masked in both under the **CHHS Data De-Identification Guidelines**.

**The rules the app is measured against** (read in §1, restated here so the sources travel with the build).

- **26 CFR § 1.501(r)-3** — community health needs assessments, including the required evaluation of the
  impact of actions taken since the prior CHNA — `https://law.cornell.edu/cfr/text/26/1.501(r)-3`.
- **2 CFR § 200.329** — monitoring and reporting program performance —
  `https://www.law.cornell.edu/cfr/text/2/200.329`.
- **California Health & Safety Code §§ 127340–127360** (SB 697, 1994; AB 204, 2019) — the triennial
  community needs assessment and the **annual** community benefits plan filed with HCAI.
- **OMB M-20-12** program evaluation standards, and the **CDC Program Evaluation Framework, 2024** —
  `https://pmc.ncbi.nlm.nih.gov/articles/PMC11444645/`.
- **Results-Based Accountability™ Guide** (Results Leadership Group, 2010) —
  `https://www.mchevidence.org/documents/RBA_Guide_Clear_Impact-1.pdf` — the population/performance
  distinction, the historic-baseline-and-forecast device, and the sentence this application is built
  around: *"a single program, agency or service system cannot take sole responsibility (or credit) for
  achieving a desired result."*
- **US Census Bureau — Comparing ACS Data** —
  `https://www.census.gov/programs-surveys/acs/guidance/comparing-acs-data.html` — the non-overlapping
  period rule that the PLACES release overlap of §4.1 mirrors.

**Basemap.** VersaTiles OSM Gray / OSM Gray Dark over OpenStreetMap data — keyless, from the `@strata/map-controls`
catalog: © OpenStreetMap contributors · ESA WorldCover 2021 · style © VersaTiles.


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
> widget's legacy `controls` flags are now `mapControls`: the standard cluster (zoom in · zoom out · home |
> layers · basemap · legend · full screen), one resizable drawer at a time (edge grip, drag or arrow keys,
> 260–520 px), and Esc closes one layer per press — an open popup first, then the drawer, then the app's own steps
> (since map-controls 1.0.3: drawer 40 < popup 42 < cluster 43; the status line 60 and splash 100 stay above). The recipe keeps `scale: true`; the shipped app has never rendered a scale bar.
