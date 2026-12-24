# Recipe — School Siting & Catchment (Education)

> **State: RECIPE COMPLETE — §1 2026-11-16 (Step 3a) · §2–§8 2026-11-16 (Step 3b).** Researched: §3/§4 carry
> literal probe output (2026-11-16 15:17 UTC). Market US-California · English only · read-only · house vanilla pattern ·
> ports 8190–8192. No old recipe exists, so nothing is salvaged. **Self-contained:** builds with `strata/`,
> `recipes/`, `WebMaps/`, `.claude/` and `.private/data_sources/data_sources_*.md` only.

**Template:** `insets-grid` — "shortlist insets": a main map plus a grid of small inset maps, one per
candidate site.

**Published brief** (category "Education"): "Where the next school goes and which catchment it serves" ·
Standard: NCES EDGE locale & catchment method.

---

## 1. Study — the business, the decision, the number only this app gives

### 1.0 The one business question

> **For each site on an operator's shortlist: how many children of the grade band it would serve live
> within a stated straight-line ring, and how many seats do the public, charter, private and licensed
> early-learning schools already inside that ring hold — each class counted apart, each count dated?**

The published line is answered site by site and side by side: *where the next school goes* is the
shortlist the operator already has (the app never proposes a site and never ranks one); *which catchment it
serves* is a **named method** — a straight-line ring of a stated radius — never an attendance area. The
protagonist is the **inset**: one small map per candidate site with its dashed ring and a strip of dated
counts, so the committee reads the sites against each other at a glance.

### 1.1 The decision it drives, and who makes it

- **Decision:** which candidate site goes to the investment committee (or into a charter petition) first,
  and which is dropped before a lease, a letter of intent or a land deposit.
- **Who decides:** the **growth, new-schools or real-estate lead** of a private K-12 operator, an
  early-learning chain or a multi-unit franchisee, or a **charter management organisation's** new-schools
  director. The **user** is their analyst, who builds the committee pack and is asked "how many children
  of our grades live around this site, and who already teaches them?"
- **Cadence:** per site, before the committee — weekly to monthly across a pipeline — and once a year when
  the state's new school year is published (the census day moves every October).
- **Market:** US-California; demo region the Tri-Valley (Dublin · Pleasanton · Livermore · San Ramon). The
  market is where the data is verifiable, not necessarily where the buyer is. A national operator buys for
  every state; the demo stays in one California region.

### 1.2 How the market does this today — benchmarks read 2026-11-16

All 18 pages below were opened and read on 2026-11-16. The claims are each vendor's own, with short quotes.
I re-opened two pages myself and both matched: The Learning Experience and the California Child Care
Resource & Referral Network data tool.

These pages refused:
- two Esri blog posts (403)
- two Center for American Progress child-care-supply pages (403)
- Niche enrolment marketing (403)
- Cooperative Strategies (TLS certificate mismatch)
- a Goddard real-estate page and an Esri school-enrollment doc page (404)
- Decision Insite, now redirected to a PowerSchool page that came back empty
- Buxton, now redirected to Audiense (not followed)

| Product / practice | What it does for siting (as read) | Its data | Counts private and licensed child care as separate competitor classes, each dated? | Several candidate sites side by side? | Catchment | Source (page date) |
|---|---|---|---|---|---|---|
| **Esri ArcGIS Business Analyst** | "pinpoint the right growth sites, find where your target customers live"; "predict how proposed locations will perform" | Esri Demographics, "over 15,000" variables, plus the user's own data | No — education is not a use case on the page | Unclear | Rings and drive time | esri.com/…/arcgis-business-analyst (image dated 25 Jun 2025) |
| **Kalibrate — Education** | "help education operators make data-driven expansion decisions"; "Find and invest in new centers" | demographics, mobility, sales, competitor data, "enrollment forecasts" | Unclear — "competitor" data, but no classes or filing years named | Unclear (it prioritises locations) | Trade areas, method not stated | kalibrate.com/industries/education (© 2026) |
| **SiteZeus** | "compare sites quickly"; a sample prompt about competitor density (no childcare industry page — the URL lands on the general page) | "Olympus Data Exchange", demographic + mobile data | No | **Yes** | Trade areas, method not stated | sitezeus.com (© 2026) |
| **The Learning Experience — real estate** (franchisor screen) | Minimums: "Children under 6: 2,000+ (3 mi radius); 5,000+ (5 mi radius)"; household income "$85,000+"; "Competitive Tuition Cost Analysis in the Area" | not stated | No — competitors are not counted on the page | No | **Straight-line 3 and 5 mi rings** | thelearningexperience.com/real-estate-development (© 2026) — **re-read by me** |
| **A second early-learning franchisor — real estate / submit-a-site page** | "Consistent site requirements"; a site-submission form | not stated | No | No | Not stated | franchisor's real-estate page (© 2026) |
| **Kiddie Academy — real estate** | "Strong population growth preferred"; near elementary schools and commuter routes | not stated | No | No | Not stated | kiddieacademy.com/franchising/real-estate (© 2008–2026) |
| **MGT SchoolSite Suite** (formerly Davis Demographics) | "Modify attendance areas at the neighborhood level with precision"; "student enrollment projections using real GIS data" | "real GIS data" (sources not named) | No | No — it compares boundary scenarios | **Attendance boundaries** | mgt.us/?p=42117 (5 Jun 2025) |
| **FLO Analytics — school consolidation & siting** | New-school siting from forecasts, "proximity to other schools", land use, parcels; "Evaluate whether school boundaries should be adjusted" | historical enrolment, school choice and transfers, residential development | No | Unclear | Boundaries | flo-analytics.com (© 2026) |
| **UrbanFootprint** (the published brief's "modelled on") | planning scenarios; "Explore existing conditions anywhere in the U.S." — **no school-siting product** (the education URL redirects to an academic-institutions page) | built environment, households, hazards | No | Unclear | Not stated | urbanfootprint.com/solutions/academic-institutions (© 2026) |
| **GreatSchools NearbySchools API** | schools "based on proximity to a location" | "Public/private/charter designation", NCES and state ids, grades, rating bands | Private yes, child care no; **no enrolment and no data year** on the page | No | Proximity, radius not specified | greatschools.org/api (undated) |
| **SchoolDigger API** | search by name, ZIP or district; the Pro tier adds "Lat/long & advanced search" | enrolment, 1–20 years of metrics, "magnet/charter/virtual" flags | Charter yes; private and child care not mentioned | No | ZIP, district or lat/long | developer.schooldigger.com (© 2026) |
| **NCES Private School Search** | a locator: ZIP plus a radius of 1–500 mi; a "Number of Students" filter | PSS enrolment, grade span, affiliation | Private only; the **year sits behind an "About the Data" link** | No | ZIP-centred radius | nces.ed.gov/surveys/pss/privateschoolsearch (undated) |
| **NCES EDGE ACS-ED** | describes "school-age children and their families" | ACS 5-year: total, grade-relevant, enrolled and public-enrolled children | No school counts | No | **State and school district only** | nces.ed.gov/programs/edge/Demographic/ACS (profiles 2005-09…2019-23) |
| **NCES EDGE School Neighborhood Poverty** | "income-to-poverty ratio for neighborhoods around school buildings"; "2021-2022 … based on ACS 2018-2022" | ACS + public school points | Public only | No | Around each point, radius not stated | nces.ed.gov/programs/edge/Economic/NeighborhoodPoverty (SY 2015-16…2021-22) |
| **CA Child Care Resource & Referral Network — data tool** | licensed supply against children: "Center spaces", "Family child care home spaces", "Total spaces" = "Maximum licensed capacity for centers and family child care homes"; "Number of children 0-12"; "You can only look at one year of data at a time" | CDSS licensing + population, 1996–2023 | Child care yes — centres vs family homes, by year; **no schools** | No | **County and statewide only** | rrnetwork.org/research/child-care-data-tool — **re-read by me** |
| **AGS (Applied Geographic Solutions)** | a data vendor: "Essential demographics … including … education" | block-group "Estimates & Projections" | No | No | Not stated | appliedgeographic.com (undated) |
| **Esri Education overview** · **Placer.ai — education** | Esri: campus administration and teaching. Placer.ai: the page served grocery foot-traffic content, nothing on education | — | No | No | — | esri.com/…/industries/education; placer.ai/industries/education (© 2026) |

**What the benchmarks teach the design.**

1. **Nobody counts the four classes apart in one ring.**
   - GreatSchools labels public, private and charter, but gives no enrolment and no year.
   - SchoolDigger flags charter and virtual.
   - NCES's own search holds private schools only.
   - The child-care network's tool holds licensed spaces only, and only by county.

   Public · charter · private · licensed child care, each with its own count and its own date, inside
   one ring, has no counterpart found. **That is the gap.**
2. **Dates are hidden.** Two pages hide the year: PSS (behind a link) and the GreatSchools API (no year
   at all). Only NCES's school-neighbourhood page states the school year and the ACS span together, and
   the memo copies that form: every count carries "school year · census day / survey span".
3. **Operators screen on straight-line rings.** A national childcare franchisor publishes its own
   minimums as children under 6 inside 3- and 5-mile rings. NCES searches private schools by radius.
   District tools work in attendance boundaries, which is the public authority's question, not the
   operator's. **The ring is the buyer's own method.** The app names it and says it is neither drive time
   nor an attendance area.
4. **Side by side is rare.** Only one vendor states "compare sites quickly". Business Analyst and
   Kalibrate predict or prioritise locations, and district tools compare boundary scenarios. A
   multi-site inset grid plus a memo is the differentiator, and it needs **no score**: Esri and Kalibrate
   already sell prediction, and this app does not imitate it.
5. **Children by grade band at ring scale is not published.** It exists only by district or state (NCES
   ACS-ED) or by county (the child-care tool). Counting it inside a ring means apportioning ACS small
   areas. **The method and the margin of error are printed**, not hidden.
6. **Family child-care homes exist in the licensing data but not in the bound register.** The
   child-care network's tool counts family child-care home spaces, but the CDSS centre service bound
   here has none. The horizon line names them as **not counted here**.
7. The published brief's "modelled on" (UrbanFootprint) has **no school-siting product** on its site
   today. It is not imitated.

### 1.3 The standards it answers — read 2026-11-16

Sources read on 2026-11-16. The state code pages on leginfo refused this host (HTTP 403) and the CDE
website sits behind a WAF (HTTP 303 to a block page), so the Education Code sections below were read on
FindLaw ("current as of January 1, 2026"). The regulations were read on Cornell LII. **Step 3b re-checks
every quoted section against leginfo before any of this text appears in the app.**

| Standard | What it says (short quotes) | Design consequence |
|---|---|---|
| **5 CCR §14001, §14010** — the CDE's school-site standards | §14001: the standards cover "educational facilities planned by school districts". §14010: "All districts shall select a school site that provides safety and that supports learning". The criteria include a safety study within 1,500 ft of a railroad easement, power-line easement distances (100 / 150 / 350 ft by voltage), active faults, flood and dam inundation, pipelines, hazardous-waste sites within 2,000 ft, and site acreage set by CDE's 2000 guide | **These bind school districts.** No text read names private schools. Charters are not named either, so their status is **"not determined here"** — the app does not call them exempt. The app **screens no §14010 criterion**. Any hazard context a customer adds is labelled "context only — not a §14010 finding" |
| **5 CCR §14011 / §14012** — the approval route | §14011: a state-funded district must have "written approval from the California Department of Education" before acquiring title, and airports fall under §14011(k) ("within two miles … of the center line of an airport runway", Ed Code §17215). §14012: a locally funded district must "Evaluate the property using the standards established in Section 14010" | The app is **never** a CDE site approval or a district's §14012 evaluation. This goes into the SR-2 line |
| **Ed Code §17213** — hazardous-site findings | "The governing board of a school district shall not approve a project involving the acquisition of a schoolsite …" unless it finds the site is not a current or former hazardous- or solid-waste disposal site. It also covers hazardous-substance pipelines and emission sources "within one-fourth of a mile" | **The district board's finding, made through CEQA.** No badge in the app ever says "§17213 clear" |
| **Ed Code §33190** — the Private School Affidavit | It is filed by anyone "offering or conducting private school instruction on the elementary or high school level", "between the first and 15th day of October of each year". The filing includes "The school enrollment, by grades, number of teachers". The filing "shall not be interpreted to mean" any "evaluation, recognition, approval, or endorsement of the school or course" | The affidavit is the private register with the **right date** (October, like the public census day). But its directory file is **WAF-gated from this host**, so it cannot be bound. The private class therefore comes from **NCES PSS** (below), with a different publisher and year, and is labelled that way. Whatever its source, a private count is **self-reported, by grade** and **never** shown as approval or accreditation |
| **Ed Code §47614** — Prop 39 charter facilities | A district provides "facilities sufficient for the charter school to accommodate all of the charter school's in-district students". The request rests on "a reasonable projection of the charter school's average daily classroom attendance by in-district students" | A ring head-count is **not projected in-district ADA**. The app cannot support a Prop 39 request or offer, and the SR-2 line says so for a CMO user |
| **NCES Private School Universe Survey (PSS)** — the private register bound here | Biennial since 1989–90. The 2023–24 collection ran "September 2023 and continued until June 2024". Its scope is schools that "provide classroom instruction for one or more of grades kindergarten through 12 … and have one or more teachers". "The unweighted unit response rate was 77 percent". Missing items are filled by "donor imputation" (First Look, NCES 2026-015, May 2026). The public-use layout defines `NUMSTUDS` as "Total Number of Students (K-12, UG)" | The private count is **"PSS 2023-24, K–12 + ungraded"**. Pre-K is a **separate** figure (layout item P150). An **imputed** total (flag `F_P305 ≠ 0`) carries an "imputed by NCES" mark. A **pre-K-only provider is not in PSS** — it appears only in the child-care class |
| **CDE Census Day** — the public count's date | CDE's own description of its 2025-26 school-sites layer: "TK-12 public schools that were open in October 2025 to coincide with the official 2025-26 student enrollment counts collected on Fall Census Day in 2025 (first Wednesday in October)". The layer "excludes nonpublic schools and district office schools", so its total (5,716,698) differs from the official 5,731,260 | The public count is **"2025-26, Census Day 1 Oct 2025"**. The layer's own exclusion is stated in About: it is not the state total |
| **22 CCR §101152** — licensed child-care capacity | Capacity is "the maximum number of children authorized to be provided care and supervision at any one time" in "any licensed child care center". A centre is "any child care facility of any capacity, other than a family child care home" | The early-learning class is **licensed capacity (a maximum)**, never enrolment and never seats filled. It is **never summed** into an enrolment figure. Family child-care homes are outside the register, and the app says so |
| **ACS 5-year** (Census Bureau guidance + ACS General Handbook 2020) | "These estimates are meant to reflect the characteristics of a geographic area over the entire 5-year period." A 2014–2018 figure "should not be labeled '2016'". Unreliable small-area estimates are addressed by aggregating areas | Children are **"ACS 2020–2024"**, never "2022". The ring figure is a **sum of block groups**, so it carries the **MOE of the sum** (root-sum-of-squares of the block-group MOEs). The block-group **inclusion method** is part of the ring's method chip (SR-5) |
| **NCES EDGE locale** | "four types – City, Suburban, Town, and Rural", each split into three subtypes (12 codes; latest boundaries 2025) | The locale is a **descriptive chip** per site (e.g. "21 Suburb: Large"), never an eligibility rule. It is the published brief's standard and goes into the memo header |
| **Privacy law kept as rules** — FERPA, Ed Code §49073, CCPA | (rules the app keeps, not features) | The shortlist and any applicant-ZIP file stay local (SR-4), and the app shows only publisher aggregates (SR-3) |

**Corrections this read makes to the sector's working notes** (carried into §2–§8):

1. **The private register is NCES PSS 2023-24, not the affidavit.** The affidavit has the right October
   date and is the state's own filing, but it is gated from this host. Its year (2023-24) is two school
   years behind the public count, and the mixed-vintage badge says so.
2. **Age is not grade.** ACS B01001 publishes ages 5–9, 10–14 and 15–17. A grade band maps to the nearest
   age bands, and the mapping is named on the chip: K–8 → ages 5–14; 6–12 → ages 10–17. Because the age
   bands are coarse, the ring over-counts at the band edges, and the app says so.
3. **The CDE `Virtual` codes.** Per CDE's directory file structure (read from search excerpts — the CDE
   page itself is WAF-gated; Step 3b confirms it):
   - `F` = exclusively virtual — **excluded** by rule.
   - `V` = primarily virtual — **counted apart**.
   - `C` = primarily classroom — a **classroom school, counted as public**.
   - `N` = not virtual — counted as public.

   The first ring measurement (data harvest, 2026-11-16) set the four `C` schools apart. They belong in the public class.

### 1.4 Honest scope

- **Not of record.** This is a screening view for the committee. It is **not**:
  - a CDE school-site approval (5 CCR §14010–14012)
  - an Ed Code §17213 or CEQA hazard finding
  - a Prop 39 facilities request or offer, or a charter petition's enrolment projection
  - a district attendance boundary
  - a Private School Affidavit, or a licence or accreditation of any school
  - a CDSS child-care licence

  The screen uses only these words: *inside the ring*, *children counted*, *seats / enrolment / licensed
  capacity counted*. It never uses *demand met*, *unmet demand*, *market share*, *viable* or *best site*.
- **Read-only (the write rule).** Everything comes from read-only public registers plus the operator's
  shortlist. The shortlist is loaded from a local file, or clicked or drawn on the map (labelled "drawn").
  The shortlist, radius, grade band and notes are **local — not shared**. They leave only as exports:
  - a **site memo** (PDF: a side-by-side summary plus one page per site)
  - a **CSV**
  - a **GeoJSON** of sites and rings with `metadata`

  Writing the screened shortlist to the operator's own authenticated ArcGIS is documented in §5 as
  optional and never needed. **The pick survives the write rule.**
- **Four classes, three dates, never one sum (SR-1, SR-7).** Each class has its own figure and date:
  - **public** (CDE, 2025-26 census day): enrolment, split into non-charter and charter. Primarily-virtual
    schools are counted apart, and exclusively-virtual ones are excluded.
  - **private** (NCES PSS 2023-24): K–12 + ungraded enrolment, with pre-K separate.
  - **licensed child care** (CDSS, extract date): licensed capacity, a maximum, for centre types only.
  - **children** (ACS 2020–2024): a population count with its MOE.

  The strip shows them side by side and **never totals them**. "Children per seat" appears only as a
  ratio badged **mixed vintage**, if §2 keeps it at all.
- **What the registers cannot show — one horizon line under each inset:**
  - private schools that did not answer PSS, or opened after 2023-24
  - family child-care homes (not in the CDSS centre register)
  - in-home and unlicensed care
  - an announced campus that is not yet in any register
  - private-school **capacity** (registers hold enrolment, not seats)
  - household income at the ring (B19125 is tract-only, so if it is shown at all it is a **tract** figure
    and labelled so)
  - where families actually enrol (no attendance data)
- **No suppressed cell is bound.** CDE's ArcGIS counts and PSS both publish 1s and 2s, so no source here
  carries a publisher-suppressed cell. SR-3 still binds:
  - the app shows **only aggregates**, never a pupil, and never a school's demographic breakdown beyond
    what the publisher released
  - any **customer** aggregate (an applicant-ZIP file, if a pilot loads one) applies a minimum cell size
    before display
  - the SR-3 test fixture is **synthetic and labelled**
- **Distance, not drive time.** The ring is a straight-line radius, dashed, with a method chip ("straight
  line, 5 mi, block groups by internal point"). No routing engine is bound, so the app never says "school
  run" or "drive time". NCES attendance-zone boundaries (SABS 2015-16) are not drawn as "the catchment".
- **No SYNTHETIC-DEMO geometry.** The demo sites are real public records labelled **stand-in**: recent
  real openings at their public street addresses, geocoded by the Census geocoder (public addresses, never
  a customer row). They are **not one operator's list**, and the label says so.
  - **A private grades 6–12 campus at 7950 Dublin Blvd, Dublin** was announced in Jan 2025, and press
    reports it **opened in Aug 2026** with about 130 students (search excerpt, Step 3b re-reads). It is a
    working example of the horizon: open, yet in **no register** the app binds — PSS is 2023-24 and the CDE layer
    is public-only.
  - A public example of the same gap: **Shamrock Hills TK-8 (Dublin) opened Aug 2026**, after the
    2025-26 census day, so it is **absent** from the public count. The inset's horizon line names "schools
    opened after the census day".
  - Step 3b picks the second and third stand-ins. Candidates are an early-learning centre at 18080 San
    Ramon Valley Blvd, San Ramon (opened 1 Dec 2025) and one at 2745 S El Camino Real, San Mateo
    (under construction for 2026), so that one inset reads the pre-K grade band.
- **Mandatory CSCD note.** If any California School Campus Database layer is drawn at county scale or
  finer, the map carries its closed-campus note (licence condition).
- **Market: US-California, Tri-Valley.** The market is where the data is verifiable, not necessarily
  where the buyer is.
- **English only.** A second-language audience (the category roster carries Arabic names) is an
  **out-of-scope finding**, not a feature. No live feeds, so the liveness rules (EM-1…3) are not adopted.

### 1.5 The new number — the demo story's "aha"

> **"Around this site, 5 miles straight-line: N children aged 5–14 (ACS 2020–2024, ± MOE) — against P
> public K-8 pupils (2025-26 census day, charter split shown), R private K-12 pupils in S schools (PSS
> 2023-24, pre-K apart) and C licensed child-care places in D centres (CDSS, extract date). The next site
> on the shortlist reads differently."** — each figure with its own date chip, its class and the method
> chip, side by side across the insets.

**Measured once in the data harvest (2026-11-16)** for the stand-in site at 7950 Dublin Blvd, 5 mi ring:
- **25,871 children aged 5–14** in 97 block groups (internal point in the ring)
- **public K-8 22,028** in 41 schools, 0 charter
- **private 1,827 K-12** in 13 schools (1,378 K-8; 561 pre-K; none imputed)
- **8,556 licensed child-care places** in 96 centres

Step 3b re-measures these with two changes this study makes:
1. the four primarily-classroom (`C`) schools join the public count (+968 K-8 by the harvest figures);
2. the grade band follows the site. The Dublin campus's own page header says grades 5–12 and its release says
   6–12, so the demo inset reads **ages 10–17** for that site, and K-8 for the others.

Why only this app gives the number:
- the four classes are **counted apart**, each under its own register and date, around **several
  candidate sites at once**;
- the private class comes from a **national register** the commercial demographic tools do not split out
  (§1.2);
- the ring, the block-group method and the MOE are **printed**, not hidden in a score.

The demo's three moments:
1. the shortlist appears as insets;
2. one inset shows its counts and the next one reads differently;
3. the memo exports with every date and the not-of-record line.

## 1.1 Sibling collisions — what each neighbour owns, and what that forbids here

**The category's enrolment app** owns *time*. It shows districts × grade band × school year, the state's
census-day history beside the Department of Finance's published county projection, and a time bar the
user plays across a labelled break. **This app has no time bar, no series chart and no district
projection.** Its counts are the latest school year of each register. A "latest vs prior year" figure may
appear only as a one-line computed chip. It never draws a district coloured by change.

**The category's campus-estate app** owns the *inside of one campus*: room capacity and load against a
named rulebook, condition, and campus safety geography, with the arithmetic printed in a derivation card.
**This app never opens a building, prints no rulebook rungs and has no derivation card.** It works
*between* campuses.

**A marketing whitespace app** ranks pockets of a region by households against a store register.
**This app ranks nothing and lists no pockets.** The sites are the operator's own, in the operator's own
order (file order), with no rank numerals.

**A marketing market-share app** lets the user choose a denominator and benches a share. **This app's
denominator is fixed by rule** (children of the band's ages, ACS span named), and it computes no share.

**A marketing territory app** compares current and proposed territories with a swipe. **No swipe, no
divider and no territory here.**

**A real-estate site-selection app** weights criteria into a score and shows how the ranking swings.
**No weights, no composite, no ranking here.** A real-estate land-bank app screens constraint layers into a
memo. **This app screens no constraint** — §14010 hazards are named as what it does *not* do.

**An industry siting app** uses the same school and child-care registers as *sensitive receptors* (a
constraint), and an industry supply-chain app uses inset panes for *regions of a network*. Here the
schools are the *market*, and each inset is *one candidate site with its ring*.

**Health catchment apps** share only the method vocabulary (a catchment is a method, named with its
parameters). Their denominators and ledger devices are not used here.

---

**Verdict (Step 3a):** the pick holds; nothing invalidates it and no write is needed. The study **reshapes
four design details** for Step 3b:
1. **the private class is NCES PSS 2023-24**, self-reported and partly imputed, with pre-K apart. The
   affidavit is named as the state register this build cannot reach, never silently replaced.
2. **grade band → age band is an explicit, labelled mapping**, chosen per site from its announced grades
   (the Dublin stand-in: 10–17), and the ring's children carry an **MOE of the sum**.
3. **`Virtual` = `C` counts as public** (re-measure the aha). `V` is apart and `F` is excluded.
4. **no §14010 criterion is screened.** The district-only reach of §14010–14012 and §17213 is stated in
   About, and charters are "not determined here".

To confirm at Step 3b:
- the three Ed Code quotes against leginfo
- the CDE `Virtual` code definitions
- the PSS imputation flag on the 13 ring schools
- a second and third stand-in site with real public addresses

## 2. UI design spec

`Template: insets-grid` — **"shortlist insets"**. Silhouette family: **multi-pane grid**. One main map plus
a grid of inset **cards**, one per candidate site, each holding a small drawn picture of its ring. The theme
is a light "committee memo" by default, because the memo leaves the app.

**The insets are SVG cards, not map instances.** Constraint 11 says every map carries the standard
controls. The fixed cluster is about 240 px tall, and its drawers are 274–320 px wide, so it cannot fit a
240 × 180 px inset without covering it. So the app has **exactly one map** (the main map, with the full
cluster). Each inset draws its site, its dashed ring and the competing schools as an SVG picture, projected
locally, with no tiles and no map instance. This is a library gap, recorded in §7.

**The signature loop.**
1. Load the shortlist from a **local file**, or press **＋ Add site** and click the map. The demo opens
   with three **stand-in** sites.
2. Each site gets an **inset card**: the ring (dashed, with a method chip "straight line · 5 mi · block
   groups by internal point"), the schools inside it drawn by class, and a **count strip**:
   - children of the band's ages (ACS 2020–2024, ± MOE)
   - public · charter · private · licensed child care, each with its own date
   - primarily-virtual counted apart; exclusively-virtual excluded, and the exclusion stated
3. The shared **grade band** (TK–8 · 6–12 · TK–12 · Early learning) and **radius** (3 · 5 · 10 mi)
   controls recompute every inset at once (`filterChange`).
4. Clicking an inset flies the main map to that site and flashes its ring. Clicking a school opens its
   popup: class, register, school year or extract date, enrolment or capacity.
5. **Export ▾** writes the **site memo**: PDF (a side-by-side summary plus one page per site), CSV and
   GeoJSON.

**The three demo moments this must make possible** (measured in §4.3, band TK–8, radius 5 mi):
1. *Orient* — three stand-in insets in the Tri-Valley and on the Peninsula. Schools are drawn by class on
   the main map, and the legend separates the classes and names each register's date.
2. *The number* — the Dublin inset reads **"children 5–14: 25,871 ± 1,306 (ACS 2020–2024) · public
   TK–8: 24,161 in 35 schools (2025-26, Census Day 1 Oct 2025) · charter 0 · private TK–8: 1,378 in 12
   (PSS 2023-24) · licensed child care 8,778 places in 100 centres"**.
   - The San Mateo inset beside it reads differently: **private 4,720 in 29** against 29,304 children.
   - Switching the band to **6–12** shows the Dublin ring's **public 24,364** above its **21,509 ± 1,133
     children 10–17**. High schools draw from beyond the ring, and the horizon line says so.
3. *The export* — "Site memo — draft for the investment committee — screening only", with every figure
   dated, the method chip on every ring, and the not-of-record line on every page.

### 2.0 The boundaries — rules this design is built inside

> This app is read-only and never the system of record. Everything the user builds in it — a shortlist, a
> radius, a grade band, notes — lives in the browser, is labelled "local — not shared", and leaves only as
> an export the customer's own system ingests. Customer rows are never sent to any third-party service: no
> geocoder, tile host or API receives them. Demo lists are real public records labelled "stand-in", or
> generated rows labelled "SYNTHETIC-DEMO" placed only on real public geometry. No child or student is ever
> shown: every count is an aggregate a publisher released, and a cell the publisher suppressed stays
> suppressed — never filled, never back-computed, never shown as zero. Every count names its school year
> and census day, every population figure its survey span or projection series, and a ratio of two
> vintages says so. A catchment is a method, named with its parameters, never a boundary. A trend this app
> computes is labelled as computed and never blended with a publisher's projection. Public, charter,
> private and early-learning schools are counted apart. Every truncation says "+N more", every distance is
> straight-line unless a routing engine is named. Every screen and export carries a "Screening only — not
> of record" line naming the instrument it is not. Every map carries the standard map controls — the fixed
> top-right cluster and the full keyless basemap gallery — untouched. California data, English only.

**This app's sector rules, as rules (each with its on-screen and export form):**

| Rule | On screen | In every export |
|---|---|---|
| **SR-1 school year, census day, series** | A date chip on every figure:<br>• public "2025-26 · Census Day 1 Oct 2025"<br>• private "PSS 2023-24"<br>• child care "CDSS extract <lastEdit date>"<br>• children "ACS 2020–2024"<br>The strip carries a **"three dates side by side — never summed"** note. **No ratio is computed** (children per seat would mix three vintages, so the app does not offer one) | `school_year`, `census_day`, `series` columns on every CSV row; the memo prints each date beside each figure |
| **SR-2 not of record** | Footer, always visible: *"Screening only — not a CDE school-site approval (5 CCR §14010–14012), not an Ed Code §17213 / CEQA finding, not a Prop 39 request or offer, not a district attendance boundary, not a Private School Affidavit or licence."* | Memo title *"Site memo — draft for the investment committee — screening only"*; the footer sentence on every PDF page; CSV first line `# not_of_record: <sentence>`; GeoJSON `metadata.not_of_record` |
| **SR-3 no child shown** | Only publisher aggregates: school totals by grade and block-group totals by age. No pupil-level or demographic-subgroup figure is shown. A customer aggregate (a pilot's applicant-ZIP file, if loaded) is shown only for cells ≥ **11**; smaller cells read "fewer than 11 — not shown". No bound source has a suppressed cell (§4.6) | The same minimum on export; a suppressed cell is exported as the marker `suppressed`, never a number |
| **SR-4 the customer's people stay inside** | The shortlist loads from a local file, parsed in the browser. Each row needs `lat`/`lon`; **a row with only an address is not geocoded** and is counted as "no coordinate — not placed". "Local — not shared" sits on the site list and every site chip. The URL carries the demo site ids only, never a customer coordinate | `site_source` = `stand-in` / `file` / `clicked`; the export is generated in the browser |
| **SR-5 a catchment is a method** | Every ring is dashed and carries the method chip *"straight line · <r> mi · block groups counted by internal point · not drive time, not an attendance area"*. No published boundary is drawn as "the catchment" | `method`, `radius_mi`, `bg_rule`, `denominator` per row |
| **SR-6 computed ≠ published** | The app computes no trend and no projection. The only computed figures are ring sums and their MOE, labelled "summed by this app" | `source_kind` = `published` (register counts) / `computed` (ring sums) |
| **SR-7 classes counted apart** | Separate legend rows, strip cells, colours and popup class for: public (non-charter) · charter · primarily virtual (apart) · private · licensed child care. "Exclusively virtual: N schools excluded" is stated. "Enrolment" is used for schools and "licensed capacity" for centres — never "seats" for either | One `school_class` column; an `exclusions` column |
| **SR-8 standards** | The About panel names NCES EDGE (locale), NCES PSS, CDE Census Day, CDSS licensing (22 CCR §101152), ACS 5-year, and 5 CCR §14001 ff. · Ed Code §17213 · Ed Code §33190 · Ed Code §47614 — as what the app is **not**. FERPA / CCPA are rules kept | A "Standards named" block on the memo's last page |

**Banned words** (asserted absent from rendered text and the PDF text layer): *demand met*, *unmet demand*,
*market share*, *viable*, *best site*, *recommended*, *approved*, *compliant*, *capacity surplus*.

**Sibling devices this design must not use (prose).**
- The category's **enrolment app** owns the time bar, district series, the published projection and the
  history-to-projection break. Here: no time bar, no series chart, no district coloured by change.
- The category's **campus-estate app** owns rulebook rungs and a derivation card inside one campus. Here:
  no rungs, no derivation card, no building.
- A **marketing whitespace app** owns ranked pockets and rank numerals. Here: no ranks — sites appear in
  the user's own order.
- A **marketing share app** owns a denominator bench. Here: the denominator is fixed by rule, and no share
  is computed.
- A **marketing territory app** owns a swipe. Here: no swipe, no divider.
- A **real-estate site-selection app** owns weights, a composite score and a flip margin. Here: none of
  them.
- A **land-bank app** owns a constraint tray and memo. Here: no constraint layer is screened.
- An **industry supply-chain app** uses inset cards for the regions of a network. Here: each card is one
  candidate site with its ring.

### 2.1 The skeleton

**Desktop (≥ 1200 px).** Written out; the build follows it.

```
┌ HEADER ───────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│ School Siting & Catchment · band [TK–8 ▾] (ages 5–14) · radius [3 | 5 | 10] mi · [Load shortlist…] [＋ Add site]   │
│ [Export ▾] [About] [◐]                                                                                            │
│ sites: 3 stand-in — real public addresses, not one operator's list · local — not shared · ACS 2020–2024 ·         │
│ CDE 2025-26 (Census Day 1 Oct 2025) · PSS 2023-24 · CDSS extract 2026-11-12                                      │
├ MAIN MAP (the one map) ──────────────────────────── [cluster ▸] ┬ INSET GRID (panel, resizable 360–760 px) ───────┤
│ sites ◆ with dashed rings; schools by class:                    │ ┌ S1 Dublin · stand-in ─┐ ┌ S2 San Ramon ──────┐ │
│  ● public  ◆ charter  ◌ primarily virtual  ■ private            │ │ [svg: ring + dots]    │ │ [svg]              │ │
│  ▲ licensed child care                                          │ │ straight line · 5 mi  │ │ …                  │ │
│ (faint) block groups counted in the selected ring               │ │ children 5–14 25,871  │ │                    │ │
│                                                                 │ │   ±1,306 · ACS 20–24  │ │                    │ │
│                                                                 │ │ public 24,161 (35)    │ │                    │ │
│                                                                 │ │ charter 0 · virt. 64  │ │                    │ │
│                                                                 │ │ private 1,378 (12)    │ │                    │ │
│                                    [scale, mi]   ┌ LEGEND ┐     │ │ child care 8,778 (100)│ │                    │ │
│                                                  └────────┘     │ └───────────────────────┘ └────────────────────┘ │
│                                                                 │ ┌ S3 San Mateo ─────────┐   … "+N more ▾"      │
├═════════════════════════════════════════════════════════════════╧════════════════════════════════════════════════╡
│ SIDE BY SIDE  site | children (±MOE) | public (n) | charter | prim. virtual | private (n) | child care places (n) │
│               one row per site, in shortlist order — no rank column                                             │
│ HORIZON  Not counted: private schools that did not answer PSS or opened after 2023-24 · schools opened after the │
│          census day · family child-care homes · unlicensed care · private-school capacity (registers hold         │
│          enrolment) · where families actually enrol. Ages stand in for grades (coarse ACS bands).               │
├──────────────────────────────────────────────────────────────────────────────────────────────────────────────────┤
│ FOOTER  Screening only — not a CDE school-site approval (5 CCR §14010–14012), not an Ed Code §17213 / CEQA …      │
└──────────────────────────────────────────────────────────────────────────────────────────────────────────────────┘
```

- **Inset grid.** A resizable `panel` (opens at 560 px, 360–760 px, with a drag and arrow-key grip). Two
  cards per row at ≥ 520 px, one below that. Cards appear in shortlist order. Cards 7+ fold into
  **"+N more ▾"**, which opens a list (site · children · public · private · child care). The **side-by-side
  table always lists every site** (rows capped at 200 on screen, then "+N more — all rows are in the CSV").
- **The inset picture.** A local azimuthal-equidistant projection centred on the site. The ring fills 80 %
  of the card's short side. School dots use the class shapes and colours, with no tiles. The legend is
  shared with the main map.
- **Phone (≤ 640 px).** The header collapses to *band ▾ · radius · Export ▾*, with the badges on a second
  line. The map takes 50 vh. The side-by-side table sits under the map. The insets become a horizontal
  scroll strip below it (still ≤ 6, then "+N more"). The footer stays. No sideways page scroll at 390 px.

### 2.2 The `AppLayout` sketch (for the record — the build ships the house vanilla pattern, §5)

```jsonc
{
  "id": "school-siting-and-catchment",
  "title": "School Siting & Catchment",
  "theme": { "$ref": "§2.4" },
  "pages": [{
    "id": "shortlist",
    "root": { "kind": "column", "mode": "fixed", "children": [
      { "kind": "widget", "id": "header", "widget": "app-header" },
      { "kind": "row", "mode": "fixed", "grow": 1, "children": [
        { "kind": "widget", "id": "map", "widget": "map", "grow": 1,
          "props": { "config": "layers.mjs", "mapControls": { "$ref": "§2.5" } } },
        { "kind": "panel", "id": "insets", "width": 560, "minWidth": 360, "maxWidth": 760, "resizable": true,
          "children": [ { "kind": "widget", "id": "grid", "widget": "custom:inset-grid" } ] } ] },
      { "kind": "widget", "id": "compare", "widget": "custom:side-by-side" },
      { "kind": "widget", "id": "horizon", "widget": "text" },
      { "kind": "widget", "id": "footer", "widget": "app-footer" } ] }
  }],
  "connections": [ { "$ref": "§2.6" } ]
}
```

`custom:inset-grid` and `custom:side-by-side` are app modules (§2.9), not registry widgets. The registry
has no inset-card widget.

### 2.3 What a ring counts — the computation rules

- **Site.** A point (lon/lat, EPSG:4326) from:
  - a stand-in (geocoded at build time from its public street address, §4.2)
  - a customer file row with `lat`/`lon`
  - a map click

  Each site carries `id`, `name`, `site_source` and an optional `announced_grades` note (informational
  only).
- **Ring.** Radius `r` ∈ {3, 5, 10} mi, straight-line, great-circle (haversine, R = 6,371,008.8 m). Drawn as
  a 128-vertex dashed circle.
- **Children.** Block groups (TIGERweb ACS 2024 layer, statewide extract) whose **internal point**
  (`INTPTLAT`/`INTPTLON`) lies within `r`. The sum is taken over ACS 2020–2024 `B01001` estimates for the
  band's ages. The **90 % MOE of the sum** = √Σ MOEᵢ² (the Census Bureau's approximation for a sum).
  Grade band → ages, named on the chip:

  | Band | Ages | Fields |
  |---|---|---|
  | TK–8 | 5–14 | E004+E005+E028+E029 |
  | 6–12 | 10–17 | E005+E006+E029+E030 |
  | TK–12 | 5–17 | E004+E005+E006+E028+E029+E030 |
  | Early learning | under 5 | E003+E027 |

  The coarse bands over-count at the edges (10–14 includes the 10-year-olds of grade 5), and the chip
  says so.
- **Public (CDE 2025-26).** `Status='Active'` points within `r`, summed over the band's grade fields:
  - TK–8: `GradeTK, GradeKG, Grade1…Grade8`
  - 6–12: `Grade6…Grade9, Grad10, Grade11, Grade12` — **`Grad10`**, not `Grade10` (§4 T1)
  - Early learning: no public field — the public cell reads "not in the public register (TK counts under
    TK–8)"

  Classes, decided in this order:
  1. `Virtual='F'` → **excluded**, and counted in the exclusion note
  2. `Virtual='V'` → **primarily virtual, apart**
  3. `Charter='Y'` → **charter**
  4. else → **public** — `N` and `C`, where `C` = primarily classroom (§4 T2)

  A school is counted in a class only if its band sum is > 0. "n" = schools with > 0 in the band.
- **Private (NCES PSS 2023-24).** PSS geocodes within `r`, joined by `PPIN` to the public-use file. The
  sum covers the band's grade enrolment columns:
  - TK–8: `P160` K · `P170` TK · `P180` T1 · `P190…P260` grades 1–8
  - 6–12: `P240…P300`
  - Early learning: `P150` pre-K

  A blank cell means the grade is not offered. A school with `F_P305 ≠ 0` gets an **"imputed by NCES"**
  mark. A geocode with no PU row is counted as "location only — enrolment not in the file".
- **Licensed child care (CDSS).** Points within `r` where `FAC_TYPE_DESC` (trimmed — padded with spaces)
  is one of `DAY CARE CENTER`, `INFANT CENTER`, `SCHOOL-AGE DC CENTER`, `SINGLE CHILD CARE CE`. The
  figure is the **sum of `CAPACITY`** (licensed maximum, 22 CCR §101152), shown for every band. Under
  TK–8 it carries the note "includes school-age centres; capacity is not age-split". `STATUS` is **not**
  filtered (an undecodable integer, §4 T3). Rows with a null or 0 coordinate are dropped and counted.
- **No total and no ratio.** The four classes and the children figure stand side by side; the app never
  adds them up.
- **Tolerance.** The offline suite holds the app's figures **exactly** to §4.3 on the extract (same
  inputs, same rule). The live suite reports drift.

### 2.4 Theme — `ThemeSpec` and measured contrast

**Character.** A committee memo: white paper, slate ink and one steel-blue accent. The class colours do
the work — public blue, charter violet, private rust, child care green — with children in amber. Every
state is **text plus colour** (the class is written beside every dot in the legend, strip and popup).
Tabular numerals throughout.

```jsonc
"theme": {
  "mode": "light",
  "colors": { "primary": "#145c8c", "secondary": "#56606b", "success": "#2a6e36", "info": "#145c8c",
              "warning": "#8a5300", "danger": "#a8441a", "light": "#f4f5f3", "dark": "#121519" },
  "fonts": { "scale": "default" },
  "variables": { "--strata-radius-md": "4px", "--strata-motion-base": "180ms" },
  "basemap": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" }
}
```

**Measured** 2026-11-16 (WCAG 2.x relative luminance; §4.7):

| Token | Role | Light | on panel `#ffffff` | on bg `#f4f5f3` | Dark | on panel `#1b1f24` | on bg `#121519` |
|---|---|---|---|---|---|---|---|
| `--fg` | text | `#1a1e23` | 16.75 | 15.31 | `#eceff2` | 14.35 | 15.86 |
| `--muted` | vintages, "local — not shared" | `#56606b` | 6.40 | 5.85 | `#a7b1bc` | 7.62 | 8.42 |
| `--accent` | primary, method chip, buttons | `#145c8c` | 7.14 | 6.53 | `#7cc0ec` | 8.37 | 9.25 |
| `--public` | public class | `#1d5fa6` | 6.48 | 5.93 | `#86b8f0` | 7.99 | 8.83 |
| `--charter` | charter class | `#6b3fa0` | 7.38 | 6.75 | `#c6a6f2` | 7.99 | 8.84 |
| `--private` | private class | `#a8441a` | 5.99 | 5.48 | `#f2a07a` | 7.95 | 8.79 |
| `--childcare` | licensed child care class | `#2a6e36` | 6.21 | 5.68 | `#86d18f` | 9.09 | 10.05 |
| `--virtual` | primarily virtual (apart) | `#5f6670` | 5.80 | 5.30 | `#b3bac2` | 8.45 | 9.35 |
| `--children` | children (ACS) | `#8a5300` | 6.33 | 5.79 | `#f1bb5c` | 9.47 | 10.46 |
| `--mixed` | "three dates — never summed" badge | `#8a2d55` | 8.12 | 7.42 | `#ef9ac0` | 7.93 | 8.76 |
| `--standin` | stand-in chip | `#6a4e1f` | 7.71 | 7.05 | `#d8bf8a` | 9.26 | 10.23 |
| footer | `--fg` on `--footer-bg` | `#1a1e23` on `#fff4dc` | 15.33 | | `#eceff2` on `#2a2418` | 13.34 | |

**Worst case 5.30:1** (light `--virtual` on the background). Every pair clears 4.5:1 in both modes. The
build re-measures in the browser (each pair painted into a 1×1 canvas) and fails below 4.5:1.

**Data colours (both themes; halos change).**
- Site: `esriSMSDiamond` 14 px, `--accent` with a 2 px halo.
- Ring: 2 px dashed `--accent` (dash 4/3), no fill. The selected ring gets a 3 px line and a fill
  `#145c8c` at alpha 20/255.
- Schools are `esriSMSCircle`/`Square`/`Diamond`/`Triangle` by class, 7 px, 1 px halo:
  - public — circle `#1d5fa6`
  - charter — diamond `#6b3fa0`
  - primarily virtual — hollow circle `#5f6670`
  - private — square `#a8441a`
  - child care — triangle `#2a6e36`
- Block groups counted in the selected ring: fill `#8a5300` at alpha 28/255, outline 0.5 px (z ≥ 11).
- Halos: `#ffffff` light / `#121519` dark. Polygon fills stay ≤ 40/255.

### 2.5 Map controls — **mandatory** (one map)

The app has **exactly one map** (the insets are SVG cards, §2 intro), and it carries the standard
controls.

```jsonc
"mapControls": {
  "title": "School Siting & Catchment",
  "scale": { "units": "imperial" },
  "basemap": {
    "initial": "vt-gray",
    "recommendedExtras": ["osm", "usgs-imagery-topo"],
    "theme": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" }
  }
}
```

| Requirement | This app |
|---|---|
| Package | `@strata/map-controls` **1.0.4** (current on 2026-11-16), **vendored** into `app/map-controls/` with `strata/packages/map-controls/scripts/vendor.mjs`. `check-drift.mjs` prints **OK**. Never edited — an app-level CSS override is the only customisation |
| Cluster | Top-right inside the map: **zoom in · zoom out · home \| layers · basemap · legend · full screen** — never reordered, hidden or removed. The inset panel sits **beside** the map, never over it, so it never covers the cluster or its drawer |
| Basemap catalog | The **full keyless catalog** through the gallery — *Follow the theme* · *Recommended* · *More basemaps* (OpenStreetMap · Esri · USGS · CARTO, licence-tagged). **Never trimmed or replaced** |
| `recommendedExtras` (2) | `osm` — the full OpenStreetMap style, for reading streets, parks and land use around a ring. `usgs-imagery-topo` — reading a candidate building and its lot; public domain, so commercial-safe, unlike the Esri imagery entries, which are `non-commercial` |
| Theme pair | **`vt-gray` / `vt-gray-dark`** — a quiet base for the rings and the five class colours. On `osm` the green child-care triangles sink into OSM parkland and the full style competes with the dashed rings; `vt-gray` keeps streets and place names without that. `osm` stays in Recommended for land use. Confirm the pair by screenshot. Mounted as Follow the theme (`"auto"`), so the gallery switch reads on. The authored basemap wins on mount; light ↔ dark swaps the pair; an explicit pick outranks the theme |
| OpenFreeMap | **Never.** No request to it may appear in the network log (§6) |
| Tools | **None.** **No search**: a typed address would go to a geocoder (SR-4); stand-ins are geocoded at build time, and customer rows carry their own coordinates. **No draw**: a site is a point added by the app's own *＋ Add site* click mode, not a sketch. **No measure**: the ring is the distance, printed on its chip. **No locate.** **No print**: the memo is the print product. This departs from the allocation's suggested draw tool, for the reason given |
| Scale bar | **On, imperial**, bottom-left — the ring radius is read against it |
| Interaction mode | *＋ Add site* sets a one-shot add mode (crosshair cursor). One click adds a site and **reverts to identify**; Esc cancels it |
| Drawer | Resizable (260–520 px), arrow-key operable |
| Esc | `if (controls.escape()) return;` first (popup → tool → drawer), then the app's steps: cancel add-site mode → close "+N more" → close the Export menu → release the selected site. Esc never clears the shortlist |
| Layers | One `LayerDescriptor` per layer, top first: sites · rings · public · charter · primarily virtual · private · child care · counted block groups. Each has `about` (what · publisher · vintage · coverage), `services`, legend HTML and `zoomTo()`. **Cited absences** with no toggle: the Private School Affidavit directory (gated) and family child-care homes (not in the bound register). `topLayers: ["site-ring", "site-point", "flash"]` |
| Labels | `text-font: DEFAULT_TEXT_FONT`; no app `setGlyphs` |
| Map | `preserveDrawingBuffer: true` (the memo embeds a snapshot); `transformRequest: basemapTransformRequest(catalog)` |
| Conformance | `drive.mjs` runs `runMapControlsConformance({ tools: {}, expect: { minLayers: 7, scale: { units: "imperial" } } })` |

### 2.6 Connections — the wiring contract (floor 3; this app wires 11)

| # | from | trigger | to | action | options | What the reader sees | React path today |
|---|---|---|---|---|---|---|---|
| 1 | `band` | `filterChange` | `grid`, `compare`, `map` | recompute (app-local) | `{ band }` | Every inset strip, the table and the ages chip update; the counted block groups repaint | app-local |
| 2 | `radius` | `filterChange` | `grid`, `compare`, `map` | recompute (app-local) | `{ radiusMi }` | Rings redraw on the map and in every inset; counts update | app-local |
| 3 | `grid` (inset) | `featureSelect` | `map` | `zoomTo` + `flash` | the site and its ring | The map frames the ring; the ring flashes; that site's block groups shade | dispatcher ships |
| 4 | `compare` (row) | `rowSelect` | `map`, `grid` | `zoomTo` + `flash`; scroll the inset into view | `{ siteId }` | Same as 3; the inset outline highlights | dispatcher ships |
| 5 | `map` (school) | `featureSelect` | popup | show `popupInfo` | class, register, date, grades, enrolment / capacity, distance to each ring centre | Popup | identify → popup |
| 6 | `map` (site) | `featureSelect` | `grid` | scroll + highlight | `{ siteId }` | The inset is brought into view | app-local |
| 7 | `legend` (class) | `categorySelect` | `map`, `grid` | `showHide` | that class | The class hides on the map and its dots grey in the insets; **the counts never change** (a hidden class is still counted, with the note "hidden on map — still counted") | dispatcher ships |
| 8 | `add-site` | map click | `grid`, `compare` | add site (app-local) | `{ site_source: "clicked" }` | A new inset and row; mode reverts to identify | app-local |
| 9 | `load` | file chosen | `grid`, `compare`, `map` | load shortlist (app-local, in-browser) | CSV `name,lat,lon[,note]` or GeoJSON points | Sites replace the stand-ins; the "local — not shared" badge; rows without coordinates counted | `upload` widget path (`onLoad`, no `geocode`) |
| 10 | `export` | `buttonClick` | — | `export` (app-local) | `{ shape: "site-memo" }` | PDF + CSV + GeoJSON download | `export` has no dispatcher; app-local |
| 11 | band / radius / demo sites | change | — | `setUrlParam` | `{ keys: ["band", "r", "demo", "offline"] }` | `?band=k8&r=5&demo=1` round-trips; **customer sites never enter the URL** | dispatcher ships |

The theme switch swaps the basemap pair (built in, not counted).

### 2.7 The designed states

| State | When | What renders |
|---|---|---|
| **Empty shortlist** | the file had no placeable row, or every site was removed | Map at the California view. Grid: "No sites yet — load a shortlist (stays on this machine) or ＋ Add site". Export disabled |
| **Rows without coordinates** | file rows with an address but no `lat`/`lon` | "N rows have no coordinate — not placed. Add `lat`/`lon` in your own system; this app never sends an address to a geocoder" |
| **Ring with no school of a class** | e.g. charter 0 | "0 charter schools in the ring (CDE 2025-26)" — a real zero with its date, never blank |
| **Ring with no block group** | radius too small, or offshore | "No block group's internal point lies within 3 mi — children not counted (method)". It is never 0 children |
| **Early-learning band, public cell** | band = Early learning | "Not in the public register — TK is counted under TK–8" |
| **A register fetch failed** | CDE or CDSS query error | That cell reads "query failed — not counted" (an `error` object is never read as an empty result), with **Retry**. The other cells stand. The memo marks the cell `query failed` |
| **Imputed private total** | `F_P305 ≠ 0` | An "imputed by NCES" mark beside that school in the popup and the CSV; the strip says "includes N imputed" |
| **Outside California** | a site outside the state's block groups | "Outside California — the registers bound here are California's"; no counts |
| **More than 6 sites** | 7+ | "+N more ▾" on the grid; the table lists all |
| **Offline** | `?offline=1` | Everything from the extract and the last-good snapshots, with the label "offline snapshot, fetched <time>" on CDE and CDSS cells |

### 2.8 Capability sweep

| Capability | Used? | How / why not |
|---|---|---|
| Map + standard controls | yes | one map, §2.5 |
| Inset cards | yes | app module `inset-grid` (SVG) |
| Side-by-side table | yes | app module (no ranks) |
| Legend filter | yes | show/hide only; counts unchanged |
| Popups (ESRI `popupInfo`) | yes | per class |
| Local file load | yes | in-browser, no geocoder |
| Export (PDF / CSV / GeoJSON) | yes | the site memo |
| URL state | yes | band, radius, demo flag |
| Charts | **no** | a chart would read as a ranking or a trend (the siblings' devices) |
| Time slider | **no** | the enrolment sibling owns time |
| Search / geocoder | **no** | SR-4 |
| Drive time / routing | **no** | no engine bound; straight-line, labelled |
| Editing / write-back | optional, §5.8 | never in the loop |
| "Ask the map" AI | **no** | off in this release |
| **i18n / bilingual** | **deliberately not used** | **English-only product decision** |

### 2.9 New-widget blocks — each ships with its fallback

| App module | What it does | Fallback if it cannot ship |
|---|---|---|
| `inset-grid` | SVG inset cards: ring, class dots, count strip, chips; "+N more" | the side-by-side table alone (no pictures); the main map still draws every ring |
| `side-by-side` | one row per site, shortlist order, no rank column | a plain `table` widget with the same columns |
| `memo` | PDF writer (text + one embedded JPEG of the map, dependency-free) + CSV + GeoJSON | CSV + GeoJSON only, labelled "PDF not available" |

## 3. Data sources

| # | Role | Authority · URL | Fields used | Vintage · cadence | Empty state | Trap |
|---|---|---|---|---|---|---|
| D1 | Public schools (public · charter · virtual), runtime per ring + last-good snapshot | California Department of Education · `https://services3.arcgis.com/fdvHcZVgB2QSRNkL/arcgis/rest/services/SchoolSites2526/FeatureServer/0` | `OBJECTID` (OID, read), `CDSCode, SchoolName, DistrictName, Charter, Virtual, GradeLow, GradeHigh, EnrollTotal, GradeTK, GradeKG, Grade1…Grade9, Grad10, Grade11, Grade12, Year` | 2025-26, Census Day 1 Oct 2025 (first Wednesday in October); annual, **a new service each school year** | 0 in ring → "0 … (CDE 2025-26)" | T1, T2, T8 |
| D2 | Private school locations | NCES EDGE · `https://nces.ed.gov/opengis/rest/services/K12_School_Locations/EDGE_GEOCODE_PRIVATESCH_2324/MapServer/0` | `OBJECTID` (from `returnIdsOnly`), `PPIN, NAME, CITY, LAT, LON, SCHOOLYEAR` | PSS 2023-24; biennial | 0 → "0 private schools in PSS 2023-24" | T4, T6 |
| D3 | Private enrolment by grade (build-time) | NCES PSS public-use file · `https://nces.ed.gov/surveys/pss/zip/pss2324_pu_csv.zip` (layout: `https://nces.ed.gov/surveys/pss/pdf/layout2023_24.pdf`) | `PPIN, PSTABB, P150…P300 (even = enrolment), NUMSTUDS, F_P305` | 2023-24 | PU row missing → "location only" | T4 |
| D4 | Licensed child-care centres, runtime per ring + last-good snapshot | California Department of Social Services, Community Care Licensing · `https://services.arcgis.com/XLPEppdz2H9dOiqp/arcgis/rest/services/CDSS_CCL_Facilities/FeatureServer/0` | `ObjectId` (OID, read), `FAC_NBR, NAME, FAC_TYPE_DESC, CAPACITY, RES_CITY` (`STATUS` read, never filtered) | service lastEdit 2026-11-12 (shown as the extract date) | 0 → "0 licensed centres in the ring" | T3, T9 |
| D5 | Block-group internal points (build-time, statewide) | U.S. Census Bureau TIGERweb · `https://tigerweb.geo.census.gov/arcgis/rest/services/TIGERweb/tigerWMS_ACS2024/MapServer/10` | `OBJECTID` (from `returnIdsOnly`), `GEOID, INTPTLAT, INTPTLON` (+ simplified polygons for shading) | ACS 2024 geography | — | T6 |
| D6 | Children by age (build-time) | U.S. Census Bureau, ACS 5-year table-based summary file · `https://www2.census.gov/programs-surveys/acs/summary_file/2024/table-based-SF/data/5YRData/acsdt5y2024-b01001.dat` | `GEO_ID`; `B01001_E003…E006, E027…E030` + `M` twins | ACS 2020–2024 | BG missing → counted "not in file" | T5 |
| D7 | Locale chip per site | NCES EDGE · `https://nces.ed.gov/opengis/rest/services/Locale_Boundaries/EDGE_LOCALE25_US/MapServer/1` | `OBJECTID` (from `returnIdsOnly`), `LOCALE, GEO_YEAR` | 2025 | outside every polygon → "locale not assigned" | T6 |
| D8 | Stand-in site coordinates (build-time) | U.S. Census Bureau Geocoder · `https://geocoding.geo.census.gov/geocoder/locations/onelineaddress` | `coordinates.x/y`, `matchedAddress` | Public_AR_Current | no match → the stand-in is not used | T10 — **public addresses only, never a customer row** |

**Named, not bound.**
- **The CDE Private School Affidavit directory** (Ed Code §33190) is the state's own October private
  register. `cde.ca.gov` refuses this host (T7), so it is a cited absence on the Layers list: "gated —
  not substituted silently; PSS 2023-24 is the private register used".
- **Family child-care homes** are not in the bound CDSS service, and are named on the horizon line.
- **Commercial demographics, ratings and foot traffic** (Business Analyst, AGS, GreatSchools, Niche,
  Placer.ai) are what a customer may bring. They are named in About and never bound.
- **NCES SABS 2015-16 attendance zones** are not drawn: too old, and an attendance area is not this app's
  method.

## 4. Verify — commands and literal responses

Probed 2026-11-16 15:17 UTC with `Origin: http://localhost:8190` and `User-Agent: strata-ed06-probe/1.0`
(Node `fetch`).

### 4.1 Every bound layer — count, OID, page size, CORS

```
cde-public-2526 · HTTP 200 · 512 ms · ACAO * · "California Public Schools 2025-26" · esriGeometryPoint · maxRecordCount 2000 · objectIdField(layer) OBJECTID · objectIdFieldName(ids) OBJECTID · count(Status='Active') 9944 · ids 9944 · lastEdit 2026-08-27T23:47:31.309Z · fields used present 14/14
nces-pss-2324 · HTTP 200 · 1359 ms · ACAO http://localhost:8190 · "Private School Locations 2023-24" · esriGeometryPoint · maxRecordCount 2000 · objectIdField(layer) (none) · objectIdFieldName(ids) OBJECTID · count(STATE='CA') 2335 · ids 2335 · lastEdit null · fields used present 6/6
cdss-ccl · HTTP 200 · 420 ms · ACAO * · "Master_CCL_County_Intersect_2023" · esriGeometryPoint · maxRecordCount 1000 · objectIdField(layer) ObjectId · objectIdFieldName(ids) ObjectId · count(FAC_TYPE_DESC IN ('DAY CARE CENTER','INFANT CENTER','SCHOOL-AGE DC CENTER','SINGLE CHILD CARE CE')) 13257 · ids 13257 · lastEdit 2026-11-12T17:27:19.982Z · fields used present 6/6
tigerweb-bg-acs2024 · HTTP 200 · 845 ms · ACAO http://localhost:8190 · "Census Block Groups" · esriGeometryPolygon · maxRecordCount 100000 · objectIdField(layer) (none) · objectIdFieldName(ids) OBJECTID · count(STATE='06') 25607 · ids 25607 · lastEdit null · fields used present 3/3
nces-locale-25 · HTTP 200 · 898 ms · ACAO http://localhost:8190 · "EDGE_LOCALE25_US" · esriGeometryPolygon · maxRecordCount 2000 · objectIdField(layer) (none) · objectIdFieldName(ids) OBJECTID · count(STATEFP='06') 12 · ids 12 · lastEdit null · fields used present 2/2
trap Grade10 (field is Grad10): {"error":{"code":400,"message":"Cannot perform query. Invalid query parameters.","details":["'outFields' parameter is invalid"]}}
Virtual (Active): [{"n":8565,"Virtual":"N"},{"n":55,"Virtual":"F"},{"n":1156,"Virtual":"C"},{"n":168,"Virtual":"V"}]
https://leginfo.legislature.ca.gov/faces/codes_displaySection.xhtml?lawCode=EDC&sectionNum=33190 HTTP 403
https://www.cde.ca.gov/ds/si/ds/fspubschls.asp HTTP 303 https://www6.cde.ca.gov/wafalert.html?_event_transid=…
```

CDE's own item description for D1 (ArcGIS item `0cab44bcfd9a44eb88197147e4d37e8b`, read 2026-11-16):

```
"… restricted to TK-12 public schools that were open in October 2025 to coincide with the official 2025-26 student
enrollment counts collected on Fall Census Day in 2025 (first Wednesday in October). This layer excludes nonpublic
schools and district office schools … CDE's official Fall 1 2025-26 public school enrollment (5,731,260) - nonpublic
school enrollment (8,645) - district office school enrollment ( 5,917) = 5,716,698."
```

### 4.2 The stand-in sites (Census geocoder, public addresses)

```
S1 geocoder 200 1175 ms · 1 match "7950 DUBLIN BLVD, DUBLIN, CA, 94568" x -121.934696497736 y 37.702349236349
S2 geocoder 200 1046 ms · 1 match "18080 SAN RAMON VALLEY BLVD, SAN RAMON, CA, 94583" x -121.967018700273 y 37.758180827779
S3 geocoder 200 656 ms · 1 match "2745 EL CAMINO REAL, SAN MATEO, CA, 94403" x -122.302671323803 y 37.541809650792
```

- **S1:** a private grades 6–12 campus, announced Jan 2025 and reported opened Aug 2026.
- **S2:** an early-learning centre, opened 1 Dec 2025.
- **S3:** an early-learning centre under construction for 2026 — the geocoder dropped the "S", T10.

All three are labelled **"stand-in — a real public address, not one operator's list"**.

### 4.3 The headline — every ring, every band (the aha)

`measure.mjs`: block groups by internal point from D5 (live), B01001 from D6 (4 counties: 001, 013, 081,
085 — 3,515 block groups), CDE and CDSS live per ring envelope, PSS geocodes live and joined by `PPIN` to
the PU file (CA rows 2,334). Literal:

```
PSS PU CA rows 2334

### S1 stand-in — 7950 Dublin Blvd, Dublin (private 6–12 campus, opened Aug 2026)
geocoder 200 1175 ms · 1 match "7950 DUBLIN BLVD, DUBLIN, CA, 94568" x -121.934696497736 y 37.702349236349
ring 3 mi straight-line · BG intersecting envelope 66 · BG internal point in ring 40
  band K-8 (ages 5–14): children 8780 ±769 (90% MOE, root-sum-square; BG missing in B01001 0) · public 8835 in 12 · charter 0 in 0 · primarily-virtual 0 in 0 · excluded exclusively-virtual 0 in 0 · private 572 in 6 (imputed 0, PU unmatched 0)
  band 6-12 (ages 10–17): children 7046 ±683 (90% MOE, root-sum-square; BG missing in B01001 0) · public 7739 in 7 · charter 0 in 0 · primarily-virtual 4 in 1 · excluded exclusively-virtual 0 in 0 · private 237 in 3 (imputed 0, PU unmatched 0)
  band early (ages under 5): children 4461 ±609 (90% MOE, root-sum-square; BG missing in B01001 0) · public 0 in 0 · charter 0 in 0 · primarily-virtual 0 in 0 · excluded exclusively-virtual 0 in 0 · private 183 in 3 (imputed 0, PU unmatched 0)
  child-care centres 54 · licensed capacity 4435 · {"SINGLE CHILD CARE CE / 3":[12,1099],"DAY CARE CENTER / 3":[25,2118],"DAY CARE CENTER / 6":[2,140],"INFANT CENTER / 3":[6,161],"SCHOOL-AGE DC CENTER / 3":[7,835],"DAY CARE CENTER / 4":[1,60],"INFANT CENTER / 4":[1,22]}
  CDE schools in ring 17 (Virtual: {"N":15,"V":1,"C":1} · Charter Y 0) · PSS schools in ring 7
ring 5 mi straight-line · BG intersecting envelope 131 · BG internal point in ring 97
  band K-8 (ages 5–14): children 25871 ±1306 (90% MOE, root-sum-square; BG missing in B01001 0) · public 24161 in 35 · charter 0 in 0 · primarily-virtual 64 in 1 · excluded exclusively-virtual 0 in 0 · private 1378 in 12 (imputed 0, PU unmatched 0)
  band 6-12 (ages 10–17): children 21509 ±1133 (90% MOE, root-sum-square; BG missing in B01001 0) · public 24364 in 21 · charter 0 in 0 · primarily-virtual 118 in 2 · excluded exclusively-virtual 0 in 0 · private 919 in 7 (imputed 0, PU unmatched 0)
  band early (ages under 5): children 9545 ±897 (90% MOE, root-sum-square; BG missing in B01001 0) · public 0 in 0 · charter 0 in 0 · primarily-virtual 0 in 0 · excluded exclusively-virtual 0 in 0 · private 561 in 7 (imputed 0, PU unmatched 0)
  child-care centres 100 · licensed capacity 8778 · {"SINGLE CHILD CARE CE / 3":[18,2089],"DAY CARE CENTER / 3":[46,4185],"DAY CARE CENTER / 6":[2,140],"INFANT CENTER / 3":[14,464],"SCHOOL-AGE DC CENTER / 3":[18,1818],"DAY CARE CENTER / 4":[1,60],"INFANT CENTER / 4":[1,22]}
  CDE schools in ring 47 (Virtual: {"N":41,"C":4,"V":2} · Charter Y 0) · PSS schools in ring 13

### S2 stand-in — 18080 San Ramon Valley Blvd, San Ramon (early-learning centre, opened Dec 2025)
geocoder 200 1046 ms · 1 match "18080 SAN RAMON VALLEY BLVD, SAN RAMON, CA, 94583" x -121.967018700273 y 37.758180827779
ring 3 mi straight-line · BG intersecting envelope 68 · BG internal point in ring 40
  band K-8 (ages 5–14): children 10700 ±922 (90% MOE, root-sum-square; BG missing in B01001 0) · public 8214 in 13 · charter 0 in 0 · primarily-virtual 0 in 0 · excluded exclusively-virtual 0 in 0 · private 332 in 1 (imputed 0, PU unmatched 0)
  band 6-12 (ages 10–17): children 8916 ±818 (90% MOE, root-sum-square; BG missing in B01001 0) · public 4752 in 3 · charter 0 in 0 · primarily-virtual 0 in 0 · excluded exclusively-virtual 0 in 0 · private 123 in 2 (imputed 0, PU unmatched 0)
  band early (ages under 5): children 3390 ±524 (90% MOE, root-sum-square; BG missing in B01001 0) · public 0 in 0 · charter 0 in 0 · primarily-virtual 0 in 0 · excluded exclusively-virtual 0 in 0 · private 85 in 1 (imputed 0, PU unmatched 0)
  child-care centres 42 · licensed capacity 3568 · {"SINGLE CHILD CARE CE / 3":[6,782],"INFANT CENTER / 3":[7,208],"DAY CARE CENTER / 3":[14,1080],"SCHOOL-AGE DC CENTER / 3":[13,1179],"SCHOOL-AGE DC CENTER / 6":[1,307],"INFANT CENTER / 4":[1,12]}
  CDE schools in ring 14 (Virtual: {"N":14} · Charter Y 0) · PSS schools in ring 2
ring 5 mi straight-line · BG intersecting envelope 129 · BG internal point in ring 90
  band K-8 (ages 5–14): children 25365 ±1418 (90% MOE, root-sum-square; BG missing in B01001 0) · public 18344 in 29 · charter 0 in 0 · primarily-virtual 0 in 0 · excluded exclusively-virtual 0 in 0 · private 1172 in 7 (imputed 0, PU unmatched 0)
  band 6-12 (ages 10–17): children 21757 ±1324 (90% MOE, root-sum-square; BG missing in B01001 0) · public 14808 in 14 · charter 0 in 0 · primarily-virtual 4 in 1 · excluded exclusively-virtual 0 in 0 · private 465 in 4 (imputed 0, PU unmatched 0)
  band early (ages under 5): children 8877 ±836 (90% MOE, root-sum-square; BG missing in B01001 0) · public 0 in 0 · charter 0 in 0 · primarily-virtual 0 in 0 · excluded exclusively-virtual 0 in 0 · private 463 in 7 (imputed 0, PU unmatched 0)
  child-care centres 99 · licensed capacity 8054 · {"SINGLE CHILD CARE CE / 3":[16,1706],"INFANT CENTER / 3":[13,368],"DAY CARE CENTER / 3":[43,3236],"SCHOOL-AGE DC CENTER / 3":[18,1842],"DAY CARE CENTER / 6":[1,15],"SCHOOL-AGE DC CENTER / 6":[4,723],"DAY CARE CENTER / 4":[2,122],"INFANT CENTER / 4":[1,12],"SCHOOL-AGE DC CENTER / 4":[1,30]}
  CDE schools in ring 36 (Virtual: {"N":35,"V":1} · Charter Y 0) · PSS schools in ring 9

### S3 stand-in — 2745 S El Camino Real, San Mateo (early-learning centre, under construction 2026)
geocoder 200 656 ms · 1 match "2745 EL CAMINO REAL, SAN MATEO, CA, 94403" x -122.302671323803 y 37.541809650792
ring 3 mi straight-line · BG intersecting envelope 155 · BG internal point in ring 121
  band K-8 (ages 5–14): children 20112 ±1219 (90% MOE, root-sum-square; BG missing in B01001 0) · public 12350 in 28 · charter 367 in 1 · primarily-virtual 0 in 0 · excluded exclusively-virtual 0 in 0 · private 3807 in 21 (imputed 0, PU unmatched 0)
  band 6-12 (ages 10–17): children 17504 ±1109 (90% MOE, root-sum-square; BG missing in B01001 0) · public 11138 in 18 · charter 674 in 2 · primarily-virtual 0 in 0 · excluded exclusively-virtual 0 in 0 · private 4003 in 20 (imputed 0, PU unmatched 0)
  band early (ages under 5): children 10255 ±894 (90% MOE, root-sum-square; BG missing in B01001 0) · public 0 in 0 · charter 0 in 0 · primarily-virtual 0 in 0 · excluded exclusively-virtual 0 in 0 · private 316 in 9 (imputed 0, PU unmatched 0)
  child-care centres 105 · licensed capacity 6428 · {"SINGLE CHILD CARE CE / 3":[20,1251],"INFANT CENTER / 3":[14,381],"DAY CARE CENTER / 3":[60,3716],"SCHOOL-AGE DC CENTER / 3":[9,1008],"DAY CARE CENTER / 6":[1,42],"DAY CARE CENTER / 4":[1,30]}
  CDE schools in ring 37 (Virtual: {"N":35,"C":2} · Charter Y 2) · PSS schools in ring 26
ring 5 mi straight-line · BG intersecting envelope 226 · BG internal point in ring 171
  band K-8 (ages 5–14): children 29304 ±1418 (90% MOE, root-sum-square; BG missing in B01001 0) · public 19873 in 47 · charter 367 in 1 · primarily-virtual 0 in 0 · excluded exclusively-virtual 0 in 0 · private 4720 in 29 (imputed 0, PU unmatched 0)
  band 6-12 (ages 10–17): children 25066 ±1291 (90% MOE, root-sum-square; BG missing in B01001 0) · public 14984 in 26 · charter 674 in 2 · primarily-virtual 0 in 0 · excluded exclusively-virtual 0 in 0 · private 4344 in 25 (imputed 0, PU unmatched 0)
  band early (ages under 5): children 13779 ±1009 (90% MOE, root-sum-square; BG missing in B01001 0) · public 0 in 0 · charter 0 in 0 · primarily-virtual 0 in 0 · excluded exclusively-virtual 0 in 0 · private 326 in 10 (imputed 0, PU unmatched 0)
  child-care centres 157 · licensed capacity 10006 · {"SINGLE CHILD CARE CE / 3":[30,1958],"INFANT CENTER / 3":[18,589],"DAY CARE CENTER / 3":[77,4534],"SCHOOL-AGE DC CENTER / 3":[21,2133],"SCHOOL-AGE DC CENTER / 6":[1,90],"DAY CARE CENTER / 6":[4,317],"SINGLE CHILD CARE CE / 6":[1,40],"SCHOOL-AGE DC CENTER / 4":[2,231],"DAY CARE CENTER / 4":[3,114]}
  CDE schools in ring 58 (Virtual: {"N":56,"C":2} · Charter Y 2) · PSS schools in ring 34
```

**What this fixes for the build.**
- **The Dublin 5 mi TK–8 public figure is 24,161.** It includes TK and the four primarily-classroom (`C`)
  schools (T2).
- **The one primarily-virtual school counted apart holds 64** (`V`).
- **Child care is 100 centres / 8,778 places**, because `STATUS` is not filtered (T3).
- **Private 1,378 in 12** counts schools with any TK–8 enrolment, so 13 PSS points but 12 schools with
  TK–8 > 0.

### 4.4 Block-group extract (D6)

```
curl -C - --retry 3 https://www2.census.gov/…/acsdt5y2024-b01001.dat  → 200,356,282 B
header GEO_ID|B01001_E001|B01001_M001|B01001_E002|… (E/M interleaved)
CA block groups (^1500000US06) in counties 001, 013, 081, 085 → 3,515 rows; first row
1500000US060014001001|2074|418|1108|313|45|49|70|104|116|108|21|24|…
```

The build extract keeps **all CA block groups** (25,607) with the 8 age estimates + MOEs and the internal
point, joined by `GEOID`. It fails the build if any TIGERweb block group is missing in the file.

### 4.5 Private register (D3)

```
GET https://nces.ed.gov/surveys/pss/zip/pss2324_pu_csv.zip → 3,970,317 B → pss2324_pu.csv 39,521,631 B (359 cols)
PSTABB='CA' rows 2,334 · PSS geocodes STATE='CA' 2,335 (2 geocodes have no CA PU row → "location only")
layout (PDF): odd P-codes = offered, even = enrolment · P150 PK · P160 K · P170 TK · P180 T1 · P190 G1 … P300 G12 ·
NUMSTUDS = "Total Number of Students (K-12, UG)" (excludes PK) · F_P305 imputation flag (CA: 0 → 2,321 · 4 → 11 · 5 → 2)
```

### 4.6 SR-3 — no suppressed cell in any bound source

```
CDE SchoolSitesEnrollGrade2425: EnrollGrade IS NULL → 0 · < 0 → 0 · = 0 → 0 · 1..10 → 5,723 rows   (small counts published)
CDE SchoolSites2526 Active EnrollTotal < 11 → 166
PSS PU CA: 0 rows with 0 or negative grade values; minimum 1 (1s published); no disclosure-avoidance wording in the readme
```

SR-3 therefore binds the app's **own** aggregates of a customer file (minimum cell 11), and the suites use
a **synthetic, labelled** suppressed fixture.

### 4.7 Theme contrast (measured, §2.4)

```
worst 5.30  (light --virtual #5f6670 on bg #f4f5f3); every pair ≥ 4.5:1 in both modes
```

### 4.8 Traps (numbered; §5 and §6 refer to them)

- **T1 — `Grad10`.** The CDE grade-10 field is named `Grad10`. Asking for `Grade10` returns
  `400 'outFields' parameter is invalid` (§4.1). Read the field list; never build the name from a pattern.
- **T2 — CDE `Virtual` codes.** `F` exclusively virtual (55 active) is **excluded**. `V` primarily virtual
  (168) is **counted apart**. `C` primarily classroom (1,156) is a **classroom school** and counts as
  public. `N` not virtual (8,565). The meaning was read from search excerpts of CDE's directory file
  structure, because CDE's site is WAF-gated (T7). The live suite asserts that the four codes are still
  the only values.
- **T3 — CDSS `STATUS` is an undecodable integer.** The same code maps to "Licensed", "Pending" and
  "Provisional" on the public lookup, so it is never filtered.
  - `FAC_TYPE_DESC` is **space-padded** to 20 characters: trim it before comparing, or query with the
    padded value. `IN ('DAY CARE CENTER', …)` matched 13,257 rows (§4.1).
  - The service holds **all community care** — elderly, adult, foster homes — so filter to the four
    centre types. It holds **no family child-care homes**.
- **T4 — PSS has two halves.**
  - The geocode layer (D2) has **no enrolment**. Join it by `PPIN` to the PU file (D3).
  - `NUMSTUDS` **excludes pre-K**. Pre-K is `P150`.
  - The layout `.zip` link on the data page is **404**; the PDF is the source.
  - 13 CA totals are **imputed** (`F_P305 ≠ 0`).
- **T5 — ACS at block group only through the bulk file.**
  - The API needs a key (`302 missing_key`).
  - `B09001`, `B19125` and `B14003` are **tract-only** (no `1500000` rows).
  - The 200 MB `B01001` stream can reset mid-download. Resume with `curl -C -` and verify the byte count.
- **T6 — the OID is read, never assumed.** The NCES and TIGERweb **MapServer** layer JSON carries no
  `objectIdField` key. `returnIdsOnly` returns `objectIdFieldName: OBJECTID` (§4.1). CDSS uses `ObjectId`
  (mixed case). Every query pages on the name returned by `returnIdsOnly`.
- **T7 — gated hosts.** `www.cde.ca.gov` (and www3, dq) answers `303` to a WAF page, and leginfo answers
  `403` to this host (§4.1). Nothing is substituted silently: the private register is PSS, by name.
- **T8 — the CDE layer is not the state total.** It excludes nonpublic and district-office schools
  (5,716,698 vs 5,731,260 official). About says so. The app never presents a ring sum as "official
  enrolment".
- **T9 — CDSS points with bad coordinates.** The layer extent reaches longitude 0 (`[-124.2652,0,0,41.9645]`
  in the harvest). Drop rows with a null or 0 coordinate and count them.
- **T10 — the geocoder normalises.** "2745 S El Camino Real" matched as "2745 EL CAMINO REAL". Each
  stand-in's `matchedAddress` is printed in the build log and checked by eye.
- **T11 — public enrolment can exceed the ring's children.** In the Dublin 6–12 ring, public 24,364 is
  above 21,509 ± 1,133 children 10–17. High schools enrol from beyond any ring, and the ring counts
  schools by location, not by where pupils live. The horizon line says "schools are counted where they
  stand; their pupils may live outside the ring". The app never presents the difference as a surplus or
  a shortfall.

## 5. Build steps — the house vanilla pattern

Follow `strata/docs/guide/building-apps.md` §1 (the deliverable), §1b (the shell) and §2 (the rules that
make numbers trustworthy) exactly; this section adds only what is specific to this app. Port **8190**
(browser suite CDP port **9190**). Spare ports 8191–8192.

### 5.0 Guided wizard — the answers that set the defaults

| Question | Default for the demo |
|---|---|
| Sites | the three stand-ins of §4.2 (`?demo=1`) |
| Grade band | TK–8 (ages 5–14) |
| Radius | 5 mi straight-line (3 · 5 · 10 offered) |
| Theme | light; pair `vt-gray` / `vt-gray-dark` |

### 5.1 Prerequisites and vendoring

- **Library.** `cd strata && pnpm install && pnpm -r build`, run once before the wave. In a wave, only
  check that `strata/packages/map-controls/dist/` exists.
- **Map controls.** Vendor `@strata/map-controls` with
  `node packages/map-controls/scripts/vendor.mjs <path-to>/app`. The script takes the app directory and
  writes `app/map-controls/` itself. Prove it with `check-drift.mjs <path-to>/app`.
- **Pinned builds.** MapLibre GL JS **4.7.1** from a pinned CDN build (unpkg). No Turf (haversine and the
  local projection are a few lines).
- **No PDF library.** The memo's PDF comes from a small dependency-free writer: text plus one embedded JPEG
  of the map.

### 5.2 Build-time extract (`tools/extract.mjs`, run once per vintage)

1. **Block groups** — D5 statewide, `where=STATE='06'`, `outFields=GEOID,INTPTLAT,INTPTLON`, paged on the
   OID from `returnIdsOnly` (T6). Polygons for the shading come from a second pass with
   `maxAllowableOffset=0.0005&geometryPrecision=5`, kept only for the 4 demo counties (001, 013, 081, 085).
   - For a customer ring outside them the shading is omitted, labelled "block-group shading: demo
     counties only — counts are statewide".
2. **Children** — D6 (T5: resume and byte-check). Keep CA `1500000` rows with `E003–E006, E027–E030` and
   their MOEs. Join to step 1 by `GEOID`, and **fail the build** on any unjoined block group.
3. **Private** — D3: CA rows' `PPIN`, the even P-codes `P140…P300`, `NUMSTUDS`, `F_P305`. Join to D2
   geocodes (all CA, paged) by `PPIN`. Record unmatched geocodes as `location_only`.
4. **Stand-ins** — D8 for the three addresses. Write `matchedAddress` and coordinates, and fail if any has
   no match.
5. **Last-good snapshots** — D1 and D4 for the 10.5 mi envelope of each stand-in (paged, T6), stamped
   `fetched_at`. They are used when a live read fails and by `?offline=1`.
6. Write the data files, each with `generated`, `vintage` and `source_url` headers:
   - `data/bg-ca.json` — GEOID, internal point, 8 estimates + 8 MOEs
   - `data/bg-demo.geojson`
   - `data/private-ca.json`
   - `data/standins.json`
   - `data/lastgood-cde.json`, `data/lastgood-ccl.json`

### 5.3 Files

Everything — server, suites and build tools — lives **inside `app/`**:

```
app/
  index.html          shell (header + badges, map, inset panel, side-by-side, horizon, footer); one inline module → globalThis.__app
  styles.css          tokens (§2.4), skeleton (§2.1), phone layout
  layers.mjs          LayerDescriptors (8 layers + 2 cited absences), MAP_CONTROLS_SPEC (§2.5), popupInfo per class
  catchment.mjs       pure: sites + band + radius + registers → per-site counts, MOE, chips (§2.3); no DOM
  registers.mjs       runtime reads of D1, D4 per ring envelope (read once at 10.5 mi; a file or clicked site's box is snapped out to a 0.5° grid so no request names a site — SR-4), paged on the read OID, error ≠ empty, last-good fallback
  insets.mjs          SVG inset cards + "+N more" · compare.mjs — side-by-side table (shortlist order)
  fileload.mjs        the customer's shortlist (CSV / GeoJSON), parsed in the browser only, never geocoded
  memo.mjs · pdf.mjs  export: PDF + CSV + GeoJSON (§5.7)
  server.mjs          static server; port from argv/env, refuses a port outside 8190–8192
  test-render.mjs     offline suite · test-catchment.mjs live suite · drive.mjs browser suite (CDP 9190)
  tools/extract.mjs   build-time extract (§5.2)
  map-controls/       vendored 1.0.4, never edited
  data/               bg-ca.json · bg-demo.geojson · private-ca.json · standins.json · lastgood-*.json
  test-fixtures/      synthetic suppressed fixture (labelled), a 20-row shortlist CSV, a bad-coordinates CSV
  shots/              screenshots + the demo PDF
  README.md           building-apps.md §5
```

**Rules for these files.**
- **SR-4 and the register reads.** An envelope centred on a site names the site to the register host. Customer (file / clicked / unlabelled) sites therefore query a box snapped out to a 0.5° grid; labelled public stand-ins keep their exact box (first paint ≤ 3 s). Assert it offline, and in the browser after the 20-row load.
- **URL.** `offline=1` also round-trips (a boot mode, never a coordinate); a saved shortlist restores from `localStorage` unless `?demo=1`.
- **Offline coverage.** The last-good snapshots cover the 10.5 mi envelope of each stand-in only; a site elsewhere reads "query failed — not counted" offline (the designed state).
- **SR-3.** A publisher-suppressed grade cell makes that school's band sum `suppressed` (never 0); `catchment.mjs` routes every grade sum through `sumCells`.
- **Layout.** Ring and site labels use the theme's `--accent` in dark; the phone attribution starts collapsed, clear of the scale bar; the not-of-record footer is sticky (SR-2 with 20 sites); PDF insets draw circle classes as circles; the early-band table header reads "private pre-K"; method chips use a 6 px radius, so wrapped text is not clipped.
- **Zero cell.** It reads "0 charter schools in the ring (CDE 2025-26)" (§2.7) beside its date chip.

### 5.4 `catchment.mjs` — the domain (pure, no DOM)

- `ring(site, radiusMi)` → `{ centre, radiusMi, method:"straight-line", bgRule:"internal-point" }`.
- `children(ring, band, bg)` → `{ e, moe90, bgs, missing, ages }`.
- `publicCounts(ring, band, cdeRows)` → `{ public, charter, virtualApart, excluded:{n,enrol} }`, each
  `{ schools, enrol }`.
- `privateCounts(ring, band, pss)` → `{ schools, enrol, imputed, locationOnly }`.
- `childCare(ring, cclRows)` → `{ centres, capacity, byType, droppedNoCoord }`.
- `siteSummary(...)` → all of the above plus `vintages`, `method`, `notOfRecord`.

There is **no function that ranks, scores, totals across classes or forms a ratio**. Every return value
carries its `source_kind` and vintage.

### 5.5 `layers.mjs` — the map spec

- Eight `LayerDescriptor`s, top first as listed in §2.5, plus the two cited absences.
- `MAP_CONTROLS_SPEC` exactly as the §2.5 block.
- Popups as ESRI `popupInfo`, one per class:
  - title = school or centre name
  - fields: class · register · date · grades · enrolment (or "licensed capacity (maximum)")
  - distance to each ring centre (straight-line)
  - no phone, administrator or e-mail field (PII-shaped fields are never requested)

### 5.6 The insets and the table

**Insets** follow §2.1. Each card has a ring picture, a strip (children ± MOE with the ages chip;
public (n); charter; primarily virtual; private (n) with "imputed" if any; child care places (n)), a date
chip per figure, a method chip, and a `stand-in` / `file` / `clicked` chip.

**The table** has one row per site in shortlist order with the same figures. It has no rank column and no
sort-by-figure control (the user's order is the order).

### 5.7 The export — the site memo

Title *"Site memo — draft for the investment committee — screening only"*; filename
`site-memo_<demo-stand-in_>?<yyyy-mm-dd>.{pdf,csv,geojson}`.

- **PDF:**
  - page 1 — map snapshot, the side-by-side table, the method chip, the dates line and the horizon line
  - one page per site — its inset picture, its strip, the schools counted per class (name · grades ·
    enrolment or capacity · date), the exclusions
  - last page — Sources and Standards named
  - the footer sentence on every page
- **CSV** (UTF-8 with a byte-order mark, CRLF):
  - The first line is `# not_of_record: <sentence>`.
  - Columns: `row_type` (`site` · `school`) first, then `site_id, site_name, site_source, lat, lon,
    radius_mi, method, bg_rule, band, ages, children, children_moe90, school_class, school_name,
    register_id, grades, enrolment_or_capacity, measure` (`enrolment` / `licensed_capacity`)`,
    school_year, census_day, series, source_kind, imputed, exclusions, fetched_at`.
- **GeoJSON:** sites (points) + rings (polygons, `method`, `radius_mi`) + counted schools, with properties
  as the CSV and `metadata` {`not_of_record`, `generated`, `vintages`}.

### 5.8 Local state, and the optional write-back

The shortlist, band, radius and notes live in the page and in `localStorage` (try/catch; the page renders
correctly without it), labelled *"local — not shared"*. The URL carries only band, radius and the demo
flag.

**Optional, never required:** the screened shortlist (sites, rings and the strip figures as attributes) may
be written as a layer to the **customer's own** writable, authenticated ArcGIS service via
`@strata/auth-arcgis` (`assertEsriBackend`; short-lived, referer-bound token; never store or print a
password). The signature loop never depends on it; without it the app is read-only.

### 5.9 Run

1. `node tools/extract.mjs` (once per vintage)
2. `node server.mjs 8190`
3. open `http://localhost:8190/?demo=1`

`?offline=1` boots from the extract and the last-good snapshots only, with the fixed §4.3 figures.

## 6. Verify the app

The three harnesses of `building-apps.md` §3 and the build gate of §7. Each check below is a named
assertion.

**Offline (`test-render.mjs`, deterministic, on the extract):** `node --check` on every module first.

`catchment.mjs` reproduces §4.3 **exactly** for all 3 sites × 2 radii × 3 bands (children, MOE, public n
and enrolment, charter, primarily virtual, excluded, private n / enrolment / imputed, child-care centres /
capacity). It also holds:
- **T2:** `C` counts as public, `V` apart, `F` excluded — on a constructed fixture with one school of each
  code.
- **T1:** `Grad10` is read.
- **T3:** a padded `FAC_TYPE_DESC` matches; `RESOURCE FAMILY HOME` and `RESIDENTIAL-ELDERLY` never count.
- **T9:** a 0-coordinate row is dropped and counted.
- **T4:** a PSS geocode with no PU row → `location_only`; an imputed row is marked.
- **SR-3:** the synthetic suppressed fixture stays `suppressed` through every derived figure, and no code
  path subtracts a row total; a customer aggregate below 11 renders "fewer than 11 — not shown".
- No function returns a rank, score, cross-class total or ratio (introspection of the module's exports and
  of every return value).
- **Rendered text:** every figure has a date chip and every ring a method chip; the banned-word list
  (§2.0) is absent from rendered text and the PDF text layer.
- **Exports:** the not-of-record sentence is in the footer, the CSV first line and GeoJSON `metadata`; the
  CSV columns are exactly §5.7; a file row without `lat`/`lon` is counted "not placed".
- **Map spec:** `check-drift.mjs` prints OK; there is no `openfreemap` string in the app; every §3 OID is
  read, never assumed.

**Live (`test-catchment.mjs`, against the services):**
- D1, D2, D4, D5 and D7 answer 200 with ACAO for `http://localhost:8190`.
- Counts, OIDs and `maxRecordCount` match §4.1 (drift reported, not failed).
- `Virtual` takes only `F`/`V`/`C`/`N` (T2).
- `Grade10` returns an `error` object and the reader reports it as "query failed" (T1).
- The D1 item description still says "first Wednesday in October".
- Re-measure S1 at 5 mi TK–8 live and print drift against §4.3: public and child care may move with CDE or
  CDSS edits; children and private must not.
- The three stand-in geocodes still match (T10).
- D6 and D3 `HEAD` return 200 with the §4.4 / §4.5 byte counts (drift reported).

**Browser (`drive.mjs`, headless Chrome over CDP 9190) — general checks:**
- First paint from the extract within 3 s warm; cold printed, not asserted.
- Map-controls conformance (§2.5 row) is green.
- The inset panel never covers the cluster or its open drawer.
- Esc order: popup → drawer → add-site mode → "+N more" → Export menu → selected site.
- The Layers/Basemap drawer and the inset panel are resizable by drag and by arrow keys.
- Light ↔ dark swaps `vt-gray` ↔ `vt-gray-dark`, and an explicit basemap pick survives a theme change.
- The network log holds no request to OpenFreeMap, a geocoder or Overpass at runtime.
- No sideways scroll at 390 px.
- Contrast is re-measured ≥ 4.5:1 in both modes.
- Every designed state of §2.7 is reachable and renders. One CDE read is blocked → that cell reads "query
  failed — not counted"; then `?offline=1` → "offline snapshot".
- Screenshots of first paint, each band, the 6–12 Dublin inset, the open basemap gallery, dark and light,
  and phone width are **looked at**, with `osm` compared against `vt-gray` (§2.5).

**Sector checks:**
- **SR-2:** the footer sentence is on screen and on every PDF page.
- **SR-1:** every figure on every inset has its date chip, and the "never summed" note is present.
- **SR-5:** every ring has its method chip and is dashed.
- **SR-7:** the classes are separate in the legend, strip, table and CSV, and the exclusion note is stated.
- **SR-4:** a loaded 20-row shortlist never leaves the browser. **No request carries a row**: the suite
  inspects every request URL and body. An address-only file places 0 sites and reports "not placed".
- **SR-3:** the synthetic suppressed fixture renders hatched "suppressed by publisher".
- **SR-8:** About lists the standards.
- Stand-in chips are on every demo site, the table and the export filename.

**Demo path (the three moments, in the browser):**
1. Open `/?demo=1` → three insets, classes in the legend, dates in the header — screenshot.
2. The Dublin inset reads children 25,871 ± 1,306 · public 24,161 (35) · private 1,378 (12) · child care
   8,778 (100), and the San Mateo inset reads private 4,720 (29) — screenshot. Switch the band to 6–12 →
   Dublin public 24,364 above children 21,509 ± 1,133, with the T11 horizon note visible — screenshot.
   Click the San Mateo row → the map flies and the ring flashes.
3. Export ▾ → three files download with `demo-stand-in` in the names. The PDF text contains the title,
   footer, method chip, date line and horizon line. The PDF is saved to `shots/` and opened by hand.

## 7. Harvest — gaps into `strata/docs/troubleshooting.md`

Proposed entries (they reach the library in the sector merge, not from this recipe):
- **T1:** CDE `Grad10` — a malformed field name returns a bare 400.
- **T2:** CDE `Virtual` codes — `C` is a classroom school.
- **T3:** CDSS centre types, padded strings, undecodable `STATUS`, no family homes.
- **T4:** the two halves of PSS.
- **T6:** MapServer layer JSON has no `objectIdField`.
- **T11:** school-location counts are not resident counts.

**Library gap (reported, not fixed):** `@strata/map-controls` has **no compact cluster** for inset maps. An
`insets-grid` app therefore draws its insets as SVG cards and keeps one map. A `strata-catchment` helper (ring + block-group apportionment + MOE of sum)
is a candidate library module.

## 8. Sources

**Data.** Every layer in §3 is in `.private/data_sources/data_sources_ca.md` after the sector merge:
- D1, D4: *Education [EDU]*, and *Recipe-verified external feeds — California-operated*
- D2, D3, D5–D8: *national feeds used for California*

| # | Authority |
|---|---|
| D1 | California Department of Education (2025-26 school sites; item description quoted §4.1) |
| D2, D3 | NCES Private School Universe Survey 2023-24 (First Look NCES 2026-015, May 2026; public-use layout PDF) |
| D4 | CDSS Community Care Licensing |
| D5, D8 | U.S. Census Bureau TIGERweb and Geocoder |
| D6 | ACS 2020–2024 5-year table-based summary file `B01001` |
| D7 | NCES EDGE locale boundaries 2025 |

**Standards and rules.**

| Instrument | Read on (2026-11-16) |
|---|---|
| 5 CCR §14001, §14010, §14011, §14012 | Cornell LII |
| Education Code §17213, §33190, §47614 | FindLaw, current as of 1 Jan 2026 — leginfo refused this host (T7); re-check on leginfo before quoting in the app |
| 22 CCR §101152 | Cornell LII |
| Census Bureau, "When to use 1-year or 5-year estimates" (rev. 28 Oct 2026) and ACS General Handbook 2020 | census.gov |
| NCES EDGE locale classification | nces.ed.gov |
| FERPA (20 USC §1232g), Ed Code §49073, CCPA/CPRA | kept as rules |

**Benchmarks.** The pages listed in §1.2, read 2026-11-16.
