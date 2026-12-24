# Recipe — Enrolment & Demand Forecast (Education)

> **State: RECIPE COMPLETE — §1 2026-11-16 (Step 3a) · §2–§8 2026-11-16 (Step 3b).** §3/§4 carry
> literal probe output (2026-11-16, Origin `http://localhost:8193`). Market
> US-California · English only · read-only · house vanilla pattern · ports 8193–8195. No old recipe exists,
> so nothing is salvaged. **Self-contained:** builds with `strata/`, `recipes/`, `WebMaps/`, `.claude/` and
> `.private/data_sources/data_sources_*.md` only.

**Template:** `time-player` — "census-day player": a map of school districts plus a dominant time bar that
steps school years, with a labelled break where the published history ends.

**Published brief** (category "Education"): "Where demand is growing, by level and by district" — *level*
= grade band, *district* = CDE school district. The published name keeps "Forecast", but this app makes
**no forecast of record** (§1.4).

---

## 1. Study — the business, the decision, the number only this app gives

### 1.0 The one business question

> **For a sales or expansion region: which districts are gaining or losing pupils in the grade band I sell
> into or serve — the state's census-day history by school year, beside the Department of Finance's
> published county projection, never blended?**

Three things are kept apart on every screen:
1. **History** — the state's census-day count by district, grade band and school year (published).
2. **The published projection** — the Department of Finance's county series, under its series name and
   release, with its own break where *Projected* turns into *Extended*.
3. **Anything this app computes** — a change, a percentage, a sum of schools — labelled "computed by this
   app", with its method and the series it came from.

The protagonist is the **time bar**: the user plays the school years and watches the district colours
move, then crosses a visible break into the county projection.

### 1.1 The decision it drives, and who makes it

- **Decision:** where next year's sales territory, rep headcount, route fleet or meal volume goes up or
  down, and which districts on the account list carry churn risk because their grade band is shrinking.
- **Who decides:** the **sales-operations or market-planning lead** at a K-12 vendor — curriculum and
  edtech, school software, student transport, school meals. Second, the **growth lead of a charter
  management organisation** choosing a region. The **user** is their analyst, who is asked "is our grade
  band growing or shrinking in these districts, and what does the state project for the county?"
- **Partners, not buyers:** demographic consultancies. They write the district projections of record, and
  this app sits beside their work, never in place of it.
- **Cadence:** once a year when the state publishes the new census day (counts in spring), once a year
  when the Department of Finance releases its series (August), and ad hoc before territory planning.
- **Market:** US-California; demo region the **Sacramento region** (Sacramento · Placer · Yolo · El
  Dorado counties). The market is where the data is verifiable, not necessarily where the buyer is.
- **Not answered here:** what lies around one candidate site — the siting sibling (§1.1 below).

### 1.2 How the market does this today — benchmarks read 2026-11-16

19 pages were opened and read on 2026-11-16 (a sub-agent, WebFetch). I re-opened two myself and both
matched: the Department of Finance K-12 projections page and a vendor-side enrolment tracker. The claims
are each publisher's own.

These pages refused:
- the state's enrolment query tool and census-day file page (HTTP 303 to a WAF block page)
- a district-finance profile site (connection refused)
- four policy-institute enrolment pages (403)
- a school-ratings site (403), an Esri blog post on school enrolment (403)
- a district-software vendor's enrolment-analytics page (401) and blog (empty body)
- an old consultancy product path (404), a consultancy home page (TLS certificate mismatch)
- a Census Bureau school-district guidance page (404), a university enrolment dataset (500)

| Product / practice | What it does (as read) | Its data | District × grade band × year history? | Published projection beside history, computed kept apart? | Census day on each figure? | Loads a vendor's account list? | Source (page date) |
|---|---|---|---|---|---|---|---|
| **Department of Finance — K-12 graded enrolment projections** | "Enrollment projections are developed using a grade progression ratio (GPR), cohort-survival, projection model"; "Enrollment data used to produce this report was obtained from the California Department of Education" — **re-read by me** | CDE counts to 2025-26; projection by **county** × grade | County only | It *is* the published projection; no district history beside it | School year yes; census day no | No | dof.ca.gov/forecasting/demographics/public-k-12-graded-enrollment (2026 Series, Aug 2026) |
| **Department of Finance — demographics index** | "Forecasts of population, births and public school enrollment at the state and county level" | DOF | No | Projection only | n/a | No | dof.ca.gov/forecasting/demographics |
| **A district enrolment-forecasting suite** (consultancy software, Esri partner listing + help pages) | "Ten-year and maturation/build-out projections"; "Projections summarized by any grade configuration (K-5, K-6, 7-8, 6-8, etc.)" | The client district's own student records | One district only | Its own forecast; no state projection | Unclear | No (district-side) | partner listing (undated); help site (Oct 2026 build) |
| **The same consultancy — enrolment studies** | "Our studies empower you to adapt and plan for changes" | Not stated | Unclear | No | No | No | consultancy advisory page |
| **A planning consultancy — enrolment forecasting** | "use national and regional population and socioeconomic data in combination with local information"; "Spot trends that may lead to over- or underenrolled schools" | Consultancy scenarios (low/middle/high, search excerpt) | One client district | Own forecast | No | No | consultancy page (© 2026) |
| **A district-software vendor — predictive enrolment analytics** | "Produces school- and district-level projections using historical enrollment and demographic information"; "Planning teams distinguish modeled scenarios from enrolled students" | The district's own records | One district | **The only page that states actual vs modelled are kept apart**; no state projection | Unclear | No | third-party profile (© 2026) |
| **A district-software vendor — enrolment projection report** | "Forecasting your district's future just got simpler." | District history + regional births; cohort survival | One district × grade | Own forecast | Unclear | No | vendor page (© 2026) |
| **A vendor-side school enrolment tracker** | "provides comprehensive up-to-date district and grade level enrollment data"; "pulls data from state source sites which are updated 12-18 months in advance of publicly available Federal government data" — **re-read by me** | State source files, national | **Yes** | **No projection** | Unclear | Not mentioned | tracker page (© 2025) |
| **An education-marketing data vendor** | "Verified institution, enrollment, funding, and decision-maker data"; "a forward-looking read on where districts are heading" | Its own data | Unclear | A "forward-looking read", source not stated | No | Not mentioned | recap page (2025) |
| **An education contact-list vendor** | "Get help with file matching and data hygiene" | Educator contacts; enrolment not mentioned | No | No | No | **Partly** ("file matching") | vendor home (© 2024) |
| **A public-spend intelligence vendor** | "public sector intelligence" | Spend data; no enrolment | No | No | No | Not mentioned | vendor home (© 2026) |
| **Two comparison posts on K-12 sales-intelligence tools** | "load a set of districts you know into both and compare the K-12 fields directly" | None discuss enrolment trends | No | No | No | CRM links / "load a set of districts" | blog posts (2 Jun 2026, 24 Aug 2026) |
| **NCES CCD table generator** | "create custom tables for a state, district, or school"; data "beginning in 1986-87 to the most recent school year" | Federal CCD by grade (October 1 membership), latest 2024-25 | Yes, as a download | No projection | School year yes | No | nces.ed.gov/ccd/elsi |
| **A think-tank enrolment tracker** | "Author's calculations using R2L data and state enrollment data files" | State files; bands K · 1–6 · 7–8 · 9–12; 2019-20 → 2021-22 only | **Yes** (map of districts by band) | No projection | Years yes | No | tracker page (© 2026) |
| **An out-of-state university demographer** | projections "use GPRs derived from 2022-2025 enrollment data"; they "require the use of fall membership counts and birth data" | State demographer's per-division projections (Virginia) | Spreadsheets | Projection published; history beside it unclear | "fall membership" named | No | school-data page (26 Feb 2026) |
| **A policy think-tank report** | "Enrollment and school characteristics are sourced from the National Center for Education Statistics" | CCD history SY19-20 → SY23-24 by district; national projection only | District, no band | Both labelled; no district projection | Years yes | No | report (Aug 2025) |
| **Census SAIPE** | "estimates of school-age children in poverty for all 13,000+ school districts" | Model estimates, not enrolment | No | No | No | No | census.gov/programs-surveys/saipe |

**What the benchmarks teach the design.**

1. **Nobody puts the two series side by side.** No page read shows the state's census-day history by
   district and grade band next to the Department of Finance's published projection, with the break
   visible. The DOF publishes the projection by county. The CDE publishes the history but blocks automated
   access. **That pairing, with the break drawn, is the gap.**
2. **Two camps, neither does both.** District-side forecasting tools go deep on one district and sell
   their own cohort forecast; they never cite the state projection. Vendor-side intelligence tools cover
   the market, but only one clearly offers district × grade history, and none offers a projection. This
   app is the vendor-side view **with** the published projection and **without** a forecast of its own.
3. **Only one vendor says actual and modelled are kept apart.** The rest blend history and forecast into
   one curve or show only one. SR-6's computed-vs-published chip is the differentiator, not a footnote.
4. **The count date is almost never stated.** School years usually are; the census day, almost never
   (the DOF page itself says "school year" but not "census day"). Every figure here carries
   "Census Day, first Wednesday in October".
5. **No enrolment tool takes a vendor's account list.** List loading exists only in contact and spend
   tools, which carry no enrolment trend. Joining a local account list to grade-band trends is open — and
   it must stay local (SR-4).
6. **Free sources cover parts.** The federal table generator has district × grade history on a different
   date (October 1 membership). A think-tank tracker has district bands but stops at 2021-22. Neither has
   the state projection.

### 1.3 The standards it answers — read 2026-11-16

Read on 2026-11-16. The state code pages on leginfo and Justia refused this host (HTTP 403) and
`cde.ca.gov` sits behind a WAF (HTTP 303 to a block page), so the Education and Government Code sections
were read on FindLaw. **Step 3b re-checks every quoted section against leginfo** before its text appears
in the app.

| Standard | What it says (short quotes) | Design consequence |
|---|---|---|
| **DOF K-12 Graded Enrollment Projections by County — 2026 Series** (landing page + workbook, Aug 2026) | "a grade progression ratio (GPR), cohort-survival, projection model"; "Entering cohorts of transitional kindergartners, kindergarteners, and first graders are projected using actual and projected births"; the extended years "are a continuation of the Grade Progression Ratios used for the original projection, therefore they do not reflect any changes in assumptions after the initial 10-year period"; "CDE Enrollment data to 2025-26 school year"; TK "as a separate grade, reflecting the change made by CDE starting with the 2023-24 enrollment dataset". Workbook band row: *Actual (2025-26) · Projected (2026-27…2035-36) · Extended (2036-37…2050-51)* | The county layer shows the series **as published**, named "DOF 2026 Series (Aug 2026), GPR cohort-survival". **Two breaks**, both drawn: history → *Projected* after 2025-26, and *Projected* → *Extended* after 2035-36 (Extended styled apart, with DOF's own caveat). The app never re-runs or extends it |
| **CDE Fall 1 Census Day** (CDE ArcGIS item descriptions — the CDE site is WAF-gated) | DistrictAreas2526: "based on student enrollment counts collected on Fall Census Day (first Wednesday in October) in the 2025-26 academic year … collected by the CDE through the California Longitudinal Achievement System (CALPADS)". SchoolSitesEnrollGrade2425: "Census Day Fall 1 enrolllment counts … updated annually in Spring" [sic] | Every history figure reads "2025-26 · Census Day (first Wednesday in October)". The time bar's ticks are census days, one per school year |
| **CDE district frame** (DistrictAreas2526 item) | "Agencies considered school districts that do not use geographically defined service areas to determine enrollment are excluded"; the layer "includes areas of overlapping boundaries since elementary and high school districts each serve a different grade range" | Elementary and high-school districts **overlap**: they are never summed into one area total, and the map draws one district type at a time (unified + elementary, or unified + high), stated on the layer |
| **CDE school layer total** (SchoolSites2526 item) | "excludes nonpublic schools and district office schools … CDE's official Fall 1 2025-26 public school enrollment (5,731,260) - nonpublic school enrollment (8,645) - district office school enrollment (5,917) = 5,716,698" | A grade band summed from school points **falls short** of the district total. The band figure is labelled "sum of the layer's schools (excludes nonpublic and district-office schools)", and the district total is shown beside it, never forced to match |
| **Ed Code §48000(c)(1)** — universal transitional kindergarten (FindLaw) | "In the 2025-26 school year, and in each school year thereafter, a child who will have their fourth birthday by September 1". Eligibility widened year by year: 2022-23 fifth birthday Sep 2–Feb 2 · 2023-24 Sep 2–Apr 2 · 2024-25 Sep 2–Jun 2 · 2025-26 full | **TK growth 2023-24 → 2025-26 is a policy phase-in, not a demographic gain.** Any band containing TK carries a "TK phase-in to 2025-26 (Ed Code §48000)" chip, and the band picker offers K–12 without TK |
| **OPSC Form SAB 50-01** (REV 12/25, DGS) | "Districts may submit either a fifth-year or a tenth-year enrollment projection"; method "outlined in Sections 1859.42, 1859.42.1 and 1859.43"; the count includes "Students receiving Classroom-Based Instruction in Charter Schools located within the district boundaries … regardless if the district chartered the school" | The **district projection of record** for state facility funding is the district's SAB 50-01 — on a different count (in-boundary classroom-based charters). Named in the SR-2 line; never recomputed |
| **Ed Code §17620 / Gov Code §65995.6** — developer fees (FindLaw) | §17620: "The governing board of any school district is authorized to levy a fee"; §65995.6: a needs analysis "to determine the need for new school facilities for unhoused pupils that are attributable to projected enrollment growth from the development of new residential units over the next five years" | A fee justification is a five-year housing-driven needs analysis. The app is **not** one, and says so in the SR-2 line |
| **FERPA, 34 CFR §99.31(b)(1)** (Cornell LII) + the CDE reporting convention (search excerpt) | de-identified release requires "a reasonable determination that a student's identity is not personally identifiable"; CDE: data "may be suppressed (*) … cell sizes … that are 10 or fewer" | A suppressed cell renders "suppressed by publisher", never 0, and **no computed figure passes through it** (a band containing one reads "suppressed in part"). The bound ArcGIS counts carry no suppression (§1.4), so the SR-3 fixture is synthetic |
| **NCES CCD membership** | "membership (i.e., enrolled on the official CCD reporting day of October 1)" | If CCD is ever shown as a cross-check, it is labelled "NCES CCD, October 1 membership" — never merged with census-day counts |

**Corrections this read makes to the sector's working notes** (carried into §2–§8):

1. **The history is shorter than the allocation sketch.** The time bar was sketched as 2014-15…2025-26.
   The state's own files (DataQuest, census-day downloads) are **WAF-gated** from this host. The CDE's
   ArcGIS services give:
   - **district totals** (total · charter · non-charter): **2021-22 → 2025-26** (5 census days)
   - **district × grade band** (summed from school × grade): **2023-24 → 2025-26** (3 census days)
   - the **DOF county actuals** by grade go back to **1989-90** — a published series in its own right
   So the district layer plays 2021-22 → 2025-26 (totals) and 2023-24 → 2025-26 (bands), and the county
   layer plays DOF's actuals from 2014-15 to the break. The "no older district year in this source" state
   is designed, not hidden.
2. **TK is a policy series.** TK appears in CDE's grade data only from 2023-24, and its growth to 2025-26
   is the §48000 phase-in. The default band is **K–12 without TK** for a vendor view; TK–K is offered with
   the chip.
3. **Charters are counted to their authorising district.** CDE's district `EnrollTotal` =
   `EnrollCharter` + `EnrollNonCharter`. A district "trend" can be a charter authorisation change (Twin
   Rivers, below). The district line is **non-charter**; charter is a separate series, never summed in
   silently. DOF's county actuals include charters, so the county line carries the same anomaly.
4. **The 2025-26 school layer names grade 10 `Grad10`** (not `Grade10`; the 2024-25 layers use
   `Grade10`). A band reading it must use the right field per year.
5. **Elementary and high districts overlap**, so the map shows one type set at a time.

### 1.4 Honest scope

- **Not of record.** This is a screening view for territory planning. It is **not**:
  - a district enrolment projection — a facilities master plan, an OPSC **SAB 50-01** certification or a
    developer-fee justification study (Ed Code §17620, Gov Code §65995.6)
  - a **DOF projection** (the app shows DOF's series as published; it never re-runs or extends it)
  - a **CALPADS** submission or CDE's enrolment of record
  - a district attendance boundary

  Words the screen uses: *counted*, *published*, *computed by this app*, *change*. Words it never uses:
  *forecast* for anything the app computes, *predicted*, *expected demand*, *market size*, *opportunity*,
  *churn score*.
- **No forecast of record — the published name is kept, the claim is not.** The only projection on screen
  is DOF's, at county scale. No district projection exists in any bound source, so past the break the
  district layer **greys** with "no published district projection here — the district's own study is of
  record". The app computes only **changes between published counts** (labelled computed, with method and
  series). A trend line extended into the future is **not built**: it would be the forecast the name
  promises and SR-6 forbids. (Step 3b may add a dashed, labelled change line *over the history window
  only*.)
- **Read-only (the write rule).** Region, grade band, window and the account list are **local — not
  shared**. The account list loads from a local file, joined by **CDS code** (district code), parsed in
  the browser, and never sent anywhere. Exports: a **district × grade-band CSV** (district, CDS code, band,
  school year, census day, enrolment or "suppressed", source_kind, series) and a **one-page brief PDF**.
  Nothing writes back: the CRM takes the CSV. **The pick survives the write rule.**
- **Classes counted apart (SR-7).** Non-charter and charter enrolment are separate series. Private
  schools and early learning are out of scope here (they belong to the siting sibling) and are named as
  not counted. Exclusively-virtual schools inside a band sum are stated, not silently dropped.
- **Three counts, three meanings, never forced to agree.** The district total (CDE DistrictAreas), the
  band summed from the school layer (excludes nonpublic and district-office schools — 0.3–0.8 % lower in
  the demo districts), and the DOF county actual (includes charters). Each is labelled with what it
  includes.
- **SR-3.** The bound CDE ArcGIS counts publish small numbers unmasked (1s and 2s; no `*`). No bound
  source has a suppressed cell. The rule still binds: aggregates only, never a pupil; any customer
  aggregate applies a minimum cell size of 11; the suppression fixture is **synthetic and labelled**.
- **Anomalies are labelled, not smoothed.** Twin Rivers Unified 2024-25 → 2025-26 shows −11,772 total, of
  which −11,995 charter and **+223 non-charter**: one authorised charter (Highlands Community Charter)
  fell from 11,713 pupils in 2024-25 (9,815 of them in grade 9) to 487 in 2025-26. The same school
  drives the DOF Sacramento County grade-9 actuals (28,730 → 29,508 → **20,319**). The app flags a
  district-year whose charter count moves by more than a stated share, and says "charter authorisation
  change — see charter series".
- **No live feeds.** Annual registers only; EM-1…3 (liveness, last-good, empty feed) are not adopted.
- **Market: US-California, Sacramento region.** The market is where the data is verifiable.
- **English only.** A second-language audience is an **out-of-scope finding**, not a feature.

### 1.5 The new number — the demo story's "aha"

> **"Across the Sacramento region's 48 districts with three census days of grade data, non-charter
> enrolment TK–12 rose by 4,721 from 2023-24 to 2025-26 — but 3,917 of that is TK–K (the TK phase-in), and
> grades 1–5 fell by 820. Nine districts grew overall while their grades 1–5 shrank. Past the break, the
> Department of Finance's 2026 Series projects Sacramento County's grades 1–5 down from 89,897 to 78,563
> by 2035-36 (−11,334), while Placer's rise from 27,053 to 29,743."** — each figure with its census day or
> series chip, and every change labelled "computed by this app from CDE census-day counts".

Measured 2026-11-16 (CDE ArcGIS `SchoolSitesEnrollGrade2324`, `SchoolSitesEnrollGrade2425`,
`SchoolSites2526`, `DistrictAreas2122…2526`; DOF `CA_K-12_Enrollment_Series-2026.xlsx`), four counties
(Sacramento · Placer · Yolo · El Dorado; the 49 districts of the 2025-26 frame, 48 with school rows),
non-charter schools summed by the first seven digits of the CDS code (§4.3 carries the literal output):

| Band | 2023-24 | 2024-25 | 2025-26 | Change (computed) |
|---|---|---|---|---|
| TK–K | 27,703 | 29,144 | 31,620 | +3,917 |
| 1–5 | 117,166 | 117,530 | 116,346 | **−820** |
| 6–8 | 71,596 | 72,931 | 73,384 | +1,788 |
| 9–12 | 103,237 | 102,859 | 103,073 | −164 |
| K–12 (no TK) | 312,549 | 313,819 | 312,895 | +346 |
| TK–12 | 319,702 | 322,464 | 324,423 | +4,721 |

Statewide, on the same method, non-charter grades 1–5 fell from 1,845,396 (2023-24) to 1,765,327
(2025-26).

District examples (non-charter, 2023-24 → 2025-26):
- **Elk Grove Unified** TK–12 62,148 → 64,064; TK–K **+1,290**, grades 1–5 +166. District total (with
  charter) 2024-25 → 2025-26 **+1,125** — the region's largest gainer.
- **Sacramento City Unified** grades 1–5 **−443**, 9–12 −376, TK–K +347.
- **Twin Rivers Unified** non-charter TK–12 +673, grades 1–5 −19 — while its district total fell 11,772
  in one year (charter).

Beside them, the county lines as DOF publishes them (K-12 with TK): Sacramento 248,491 (2025-26 actual)
→ 232,149 (2035-36) → 218,925 (2043-44, Extended); Placer 77,889 → 84,580 (+6,691, "the largest increase
in county enrollment across the projection period") → 95,278.

Why only this app gives the number:
- the **grade band** splits the district total — the same district can rise overall and fall in the band
  a vendor sells;
- **TK is named as a policy series**, so the vendor does not read a phase-in as a market;
- **charter is apart**, so an authorisation change is not read as demand;
- the **published county projection sits beside the history** with the break drawn, and no computed
  figure crosses it.

The demo's three moments:
1. *Orient* — the four counties' districts coloured by change in grades 1–5, the time bar at 2023-24.
2. *The number* — play to 2025-26: TK–K lights up, 1–5 does not; select Sacramento City → its chart shows
   the census-day history, then the break, then DOF's county series; Twin Rivers' charter flag.
3. *The export* — the district × grade-band CSV and the brief, every row with census day, source_kind and
   series, and the not-of-record line.

## 1.1 Sibling collisions — what each neighbour owns, and what that forbids here

**The category's siting app** owns *place*: a ring around each candidate site on an operator's
shortlist, with children and competing seats by school class at the latest census day, side by side in
inset cards. **This app draws no ring, no candidate site and no inset.** It works at district and county
scale only, and it counts no private school or child-care centre. Its numbers are changes per district
per year; the siting app's are counts per site now.

**The category's campus-estate app** owns the *inside of one campus*: room capacity and load against a
named rulebook, with the arithmetic in a derivation card. **No rulebook rungs, no derivation card, no
building here.** Public K-12 district enrolment and an institution's term extract share no number.

**A marketing territory app** compares a current and a proposed set of sales territories with a sliding
divider and assigns accounts to reps. **This app draws no territory, assigns nothing and has no swipe or
divider.** It tells the territory planner where enrolment moves; the planner draws territories in their
own tool. The export is a district × grade-band table, not an alignment.

**A marketing whitespace app** ranks pockets with rank numerals. **This app's main panel is not a ranked
list.** A short "largest changes" list may sit inside the chart card, labelled computed, never as the
protagonist and never with rank numerals.

**A hydrology flood-warning app** (unbuilt) reserves the same time-player template for gauge series.
**Here the bar steps school years, not hours**, and ends at a labelled break into a publisher's
projection; nothing is live.

**Health and population apps** that chart a published projection share only the rule that computed and
published are kept apart; their denominators are not used here.

---

**Verdict (Step 3a):** the pick holds; nothing invalidates it and no write is needed. The study
**reshapes five design details** for Step 3b:
1. **the time bar is shorter and two-layered** — district totals 2021-22 → 2025-26, district bands
   2023-24 → 2025-26, DOF county actuals further back — then the break into *Projected*, then a second
   break into *Extended*;
2. **TK is a labelled policy series** (§48000), and the default band excludes it;
3. **the district line is non-charter**; charter is its own series, with an authorisation-change flag;
4. **elementary and high districts overlap** — one type set on the map at a time;
5. **no computed line crosses into the future** — past the break, only DOF's county series is drawn.

To confirm at Step 3b:
- the §48000, §17620 and §65995.6 quotes against leginfo
- whether DOF's Data Hub publishes district projections (the landing page links one; unconfirmed) — if
  it does, it is bound as published, never computed
- the charter-move flag threshold (Highlands Community Charter is still Active in 2025-26, at 487)
- the band sum vs district total gap for every demo district

## 2. UI design spec

`Template: time-player` — **"census-day player"**. Silhouette family: **map + dominant bottom time bar**.
One map of school districts, a time bar docked along the bottom below the map canvas, and a floating chart
card on the left. Light by default ("planning brief"), because the brief leaves the app.

**The signature loop.**
1. Pick a **region** (demo: Sacramento region — Sacramento · Placer · Yolo · El Dorado; or any set of
   California counties) and a **grade band** (TK–K · 1–5 · 6–8 · 9–12 · K–12 (no TK) · TK–12 · a custom
   grade range). The demo opens on **1–5**.
2. Districts are **coloured by the change in non-charter enrolment for the band** from the window start to
   the time bar's current school year — labelled *"change, computed by this app from CDE census-day
   counts"*.
3. **Press play**: the time bar steps census days. District colours move from 2023-24 (bands) or 2021-22
   (totals). After **2025-26** comes the **first break**: the district layer greys ("no published district
   projection here — the district's own study is of record") and the **county layer** carries the
   Department of Finance's published series, *Projected* to 2035-36. A **second break** marks *Extended*
   (2036-37 → 2050-51), styled apart with DOF's caveat.
4. **Select a district** (`featureSelect`) → the chart card loads two stacked panels, never one axis:
   - top: the district's **census-day history** (non-charter, the band) solid, and its **charter** series
     apart; a dashed **computed** change line over the history window only, labelled;
   - bottom: its county's **DOF series** — actuals, then *Projected*, then *Extended* — with both breaks.
5. **Brush** the history panel → the window start/end move (`rangeSelect`), and the map recolours.
6. **Load the account list** (local CSV of district codes) → account districts get a heavy outline and the
   chart card's *Accounts* tab lists each with its band change, coloured by direction — **local — not
   shared**.
7. **Export ▾** → the district × grade-band CSV and the one-page brief PDF.

**The three demo moments this must make possible** (measured in §4.3):
1. *Orient* — the four counties' districts coloured by change in grades 1–5, 2023-24 → 2025-26; the
   legend names the method and the census day; the time bar sits at 2023-24.
2. *The number* — play to 2025-26. The region strip reads **"1–5: 117,166 → 116,346 (−820) · TK–K
   +3,917 (TK phase-in) · TK–12 +4,721 — 9 of 48 districts up overall, down in 1–5"**. Select
   **Sacramento City Unified** → history 13,694 · 13,505 · 13,251, then the break, then Sacramento County's
   DOF 1–5 89,897 → 78,563 (2035-36). Select **Twin Rivers** → the charter flag: charter 20,712 → 8,717
   while non-charter rose 22,562 → 22,785.
3. *The export* — "District enrolment brief — screening only", every row with census day, `source_kind`
   and series, and the not-of-record line on every page.

### 2.0 The boundaries — rules this design is built inside

> This app is read-only and never the system of record. Everything the user builds in it — a shortlist, an
> account list, a rulebook pick, an interior extract, notes — lives in the browser, is labelled "local —
> not shared", and leaves only as an export the customer's own system ingests. Customer rows are never sent
> to any third-party service: no geocoder, tile host or API receives them. Demo lists are real public
> records labelled "stand-in", or generated rows labelled "SYNTHETIC-DEMO" placed only on real public
> geometry. No child or student is ever shown: every count is an aggregate a publisher released, and a cell
> the publisher suppressed stays suppressed — never filled, never back-computed, never shown as zero. Every
> count names its school year and census day, every population figure its survey span or projection
> series, and a ratio of two vintages says so. A catchment is a method, named with its parameters, never a
> boundary. A trend this app computes is labelled as computed and never blended with a publisher's
> projection. Public, charter, private and early-learning schools are counted apart. Every truncation says
> "+N more", every distance is straight-line unless a routing engine is named. Every screen and export
> carries a "Screening only — not of record" line naming the instrument it is not. Every map carries the
> standard map controls — the fixed top-right cluster and the full keyless basemap gallery — untouched.
> California data, English only.

**This app's sector rules, as rules (each with its on-screen and export form):**

| Rule | On screen | In every export |
|---|---|---|
| **SR-1 school year, census day, series** | A chip on every figure: history *"2025-26 · Census Day (first Wednesday in October) · CDE"*; DOF *"DOF 2026 Series (Aug 2026) · Actual / Projected / Extended"*. The time bar's ticks are census days. A change between two years names both years. **No ratio** is offered (no per-capita, no share) | `school_year`, `census_day`, `series` columns on every CSV row; the brief prints each date beside each figure |
| **SR-2 not of record** | Footer, always visible: *"Screening only — not a district enrolment projection (facilities master plan, OPSC SAB 50-01, developer-fee study under Ed Code §17620 / Gov Code §65995.6), not a DOF projection, not a CALPADS submission or CDE's enrolment of record."* | Brief title *"District enrolment brief — screening only"*; the footer sentence on every PDF page; CSV first line `# not_of_record: <sentence>` |
| **SR-3 no child shown** | Only district and county aggregates. No school-level demographic subgroup, no school list with small counts in the main view (a district popup lists totals only). A **suppressed** cell (none in the bound sources, §4.5) renders hatched *"suppressed by publisher"*; a band containing one reads *"suppressed in part"* and is **not** coloured or charted. A customer aggregate below **11** reads *"fewer than 11 — not shown"* | Suppressed cells exported as `suppressed`, never a number |
| **SR-4 the customer's people stay inside** | The account list loads from a local CSV (`cds_district_code[,account_name]`), parsed in the browser, joined to districts by 7-digit code. It never enters the URL and no request carries it. *"Local — not shared"* on the Accounts tab and every account outline | `account_list` column = `local` / `SYNTHETIC-DEMO`; export generated in the browser |
| **SR-5 a catchment is a method** | No catchment is drawn. District areas are **CDE's published district service areas** (2025-26), drawn as published boundaries (solid); the app draws no area of its own | `district_frame` = `CDE DistrictAreas2526` |
| **SR-6 computed ≠ published** | Every number carries a chip **published** or **computed**. History counts and DOF figures are *published*; every change, band sum and percentage is *computed by this app, method, from series*. **No computed line crosses the first break.** Two visible breaks (history → *Projected*; *Projected* → *Extended*). The chart never shares an axis between CDE and DOF | `source_kind` (`published` / `computed`) and `method` per row; no row mixes kinds |
| **SR-7 classes counted apart** | District line = **non-charter**; **charter** a separate series and legend row. A **charter-move flag** marks a district-year whose charter count changes by ≥ 500 pupils and ≥ 25 % ("charter authorisation change — see charter series"). Exclusively-virtual schools inside a band sum are counted and stated ("includes N exclusively-virtual schools, as in the district total"). Private schools and early learning: *"not counted here"* | `series` = `noncharter` / `charter` / `dof_county`; a `flags` column |
| **SR-8 standards** | About names: CDE Fall 1 Census Day (CALPADS), CDE district service areas, DOF K-12 projections 2026 Series (GPR cohort-survival), Ed Code §48000 (TK), OPSC SAB 50-01, Ed Code §17620 / Gov Code §65995.6 (as what it is **not**), NCES CCD (October 1 membership — not used, named), FERPA / 34 CFR §99.31 and CCPA (rules kept) | A "Standards named" block on the brief |

**Banned words** (asserted absent from rendered text and the PDF text layer): *forecast* (except inside the
app's published name and the phrase "no forecast of record"), *predicted*, *expected demand*, *market size*,
*opportunity*, *churn score*, *recommended*, *best district*.

**Sibling devices this design must not use (prose).**
- The category's **siting app** owns rings around candidate sites, inset cards and a site memo. Here: no
  ring, no candidate site, no inset, no private or child-care count.
- The category's **campus-estate app** owns rulebook rungs and a derivation card. Here: none.
- A **marketing territory app** owns territory drawing, rep assignment and a sliding comparison divider.
  Here: no drawing, no assignment, no divider; the export is a district table, not an alignment.
- A **marketing whitespace app** owns a ranked list with rank numerals as its main panel. Here: the main
  panel is the map and the time bar; a "largest changes" list sits inside the chart card, labelled
  computed, **without rank numerals**, capped at 10 with "+N more".
- A **flood-warning app** would use the same template for hourly gauges. Here: school years, nothing live.

### 2.1 The skeleton

**Desktop (≥ 1200 px).** Written out; the build follows it.

```
┌ HEADER ──────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│ Enrolment & Demand Forecast · region [Sacramento region ▾] · band [1–5 ▾] · districts [Unified + Elementary ▾]   │
│ [Load accounts…] [Export ▾] [About] [◐]                                                                          │
│ CDE census day (first Wednesday in October) 2021-22…2025-26 · DOF 2026 Series (Aug 2026) · accounts: 12          │
│ SYNTHETIC-DEMO — real districts, not any vendor's customers · local — not shared                                 │
├ CHART CARD (floating left, resizable 340–560) ─┬ MAP ─────────────────────────────────────────── [cluster ▸] ──┤
│ [District] [Accounts] [Largest changes]        │ districts filled by change in band (computed):               │
│ Sacramento City Unified · 1–5 · non-charter    │   ≤ −5 % · −5…−2 % · −2…+2 % · +2…+5 % · ≥ +5 %              │
│ ┌ HISTORY (CDE census day, published) ──────┐  │ account districts: heavy outline                             │
│ │ 13,694 ● 13,505 ● 13,251 ●   charter ◆…   │  │ high districts: outline only (overlap stated)                 │
│ │ - - - computed change −443 (−3.2 %) - - - │  │ county outlines; county label = DOF figure past the break    │
│ └───────────────────────────────────────────┘  │                                                               │
│ ┌ COUNTY — DOF 2026 Series (published) ──────┐ │                                         ┌ LEGEND ┐            │
│ │ actual ────┃ Projected ─────┃ Extended ░░ │ │                                         └────────┘            │
│ └───────────────────────────────────────────┘  │                                                               │
├════════════════════════════════════════════════╧═══════════════════════════════════════════════════════════════╡
│ TIME BAR  [▶] 2014-15 … 2021-22 2022-23 [2023-24] 2024-25 2025-26 ┃ BREAK ┃ 2026-27 … 2035-36 ┃ 2036-37 … 2050-51 │
│           county actuals (DOF) ───────── district totals ── bands ─┃ DOF Projected (county)  ┃ DOF Extended ░░░░   │
│           window ⟦2023-24 → 2025-26⟧ (brush the chart or drag the handles)                                       │
│ REGION STRIP  1–5 non-charter 117,166 → 116,346 (−820, computed) · TK–K +3,917 (TK phase-in, Ed Code §48000) ·   │
│               9 of 48 districts up overall, down in 1–5 · 1 charter-move flag                                    │
├──────────────────────────────────────────────────────────────────────────────────────────────────────────────────┤
│ FOOTER  Screening only — not a district enrolment projection (facilities master plan, OPSC SAB 50-01, …)        │
└──────────────────────────────────────────────────────────────────────────────────────────────────────────────────┘
```

- **Time bar** — a full-width band under the map (≈ 120 px), never over the canvas. Ticks are school years;
  the playhead steps one census day per 900 ms (reduced motion: no autoplay, step buttons only). Spans
  under the ticks say which series exists for each year (county actuals · district totals · district
  bands). The two breaks are vertical rules with text labels, not colour alone.
- **Chart card** — floats over the map's **left** edge (the cluster is top-right, so it never covers the
  cluster or its drawer); a `panel` with a drag + arrow-key grip (opens 420 px, 340–560). Three tabs:
  *District* (two stacked SVG panels), *Accounts*, *Largest changes* (≤ 10 rows, no numerals, "+N more").
- **Phone (≤ 640 px)** — header collapses to *band ▾ · Export ▾*; map 50 vh; time bar directly under it with
  horizontal scroll of ticks inside the bar (no page sideways scroll at 390 px) and ◀ ▶ ▶| in their own row
  above the tick scroller; the chart card becomes a bottom sheet below the strip (reset its `z-index`, or it
  paints over the footer); the attribution and the legend start closed, and the legend opens from the cluster;
  footer stays (11 px text), its measured height in `--footer-h`, reserved as `scroll-padding-bottom`.

### 2.2 The `AppLayout` sketch (for the record — the build ships the house vanilla pattern, §5)

```jsonc
{
  "id": "enrolment-and-demand-forecast",
  "title": "Enrolment & Demand Forecast",
  "theme": { "$ref": "§2.4" },
  "pages": [{
    "id": "player",
    "root": { "kind": "column", "mode": "fixed", "children": [
      { "kind": "widget", "id": "header", "widget": "app-header" },
      { "kind": "row", "mode": "fixed", "grow": 1, "children": [
        { "kind": "panel", "id": "chart", "width": 420, "minWidth": 340, "maxWidth": 560, "resizable": true,
          "children": [ { "kind": "widget", "id": "series", "widget": "custom:series-card" } ] },
        { "kind": "widget", "id": "map", "widget": "map", "grow": 1,
          "props": { "config": "layers.mjs", "mapControls": { "$ref": "§2.5" } } } ] },
      { "kind": "widget", "id": "timebar", "widget": "custom:census-day-bar" },
      { "kind": "widget", "id": "strip", "widget": "text" },
      { "kind": "widget", "id": "footer", "widget": "app-footer" } ] }
  }],
  "connections": [ { "$ref": "§2.6" } ]
}
```

`custom:series-card` and `custom:census-day-bar` are app modules (§2.9). The registry's `TimeSlider`
filters one layer by a `definitionExpression` on a time field; here the "time" is a school-year index over
pre-aggregated series and a break into a different publisher's layer, so the bar is an app module.

### 2.3 What is counted — the computation rules

- **District frame.** CDE `DistrictAreas2526` (936 districts: 515 Elementary · 345 Unified · 76 High),
  joined across years by `CDCode` (7 digits). A district in an older year but not in the 2025-26 frame
  (4 consolidated, §4.3) is listed in About and absent from the map. **Type set:** the band picks it —
  9–12 → Unified + High; TK–K, 1–5, 6–8 → Unified + Elementary; K–12 / TK–12 → Unified + Elementary
  filled, High drawn as outline only, with "elementary and high districts overlap — not summed".
- **District totals (published).** `EnrollTotal`, `EnrollCharter`, `EnrollNonCharter` from
  `DistrictAreas2122`, `2223`, `2324`, `SchoolDistrictAreas2425`, `DistrictAreas2526` — five census days.
- **District band (computed sum of published school counts).** For 2023-24, 2024-25 and 2025-26, every
  school row is assigned to the district `CDSCode.slice(0,7)` and split by `Charter` (`Yes`/`Y` →
  charter). The band sum uses that year's grade fields:
  - 2023-24 (`SchoolSitesEnrollGrade2324`, `GradeLevel='ALL'`): `TK, KG, Grade1 … Grade12`
  - 2024-25 (`SchoolSitesEnrollGrade2425`, `GradeLevel='ALL'`): `GradeTK, GradeKG, Grade1 … Grade12`
  - 2025-26 (`SchoolSites2526`, `Status='Active'`): `GradeTK, GradeKG, Grade1 … Grade9, **Grad10**,
    Grade11, Grade12` (T1)
  Bands: TK–K = TK+K · 1–5 · 6–8 · 9–12 · K–12 = K…12 · TK–12 = all · custom = a contiguous grade range.
  The sum **falls short** of the district total (the school layer excludes nonpublic and district-office
  schools; 18–299 pupils in the demo districts, §4.3) — shown side by side, never forced to match.
- **Change (computed).** `Δ = v(end) − v(start)` and `Δ% = Δ / v(start)`, for the window
  (default 2023-24 → 2025-26 for bands; 2021-22 → 2025-26 for totals). Classes: ≤ −5 % · −5…−2 % ·
  −2…+2 % · +2…+5 % · ≥ +5 %. A district with `v(start) = 0` or no school rows → *"no band count in this
  source"* (hatched), never 0 %. A district below **100 pupils** in the band at `start` is drawn but its %
  is shown as *"small base — count change only"*.
- **Computed change line.** In the history panel, a dashed straight segment from `v(start)` to `v(end)`
  over the window, labelled *"computed by this app — change between two census days, not a trend
  model"*. It never extends past 2025-26.
- **Charter-move flag.** `|ΔEnrollCharter| ≥ 500` and `≥ 25 %` between consecutive years (13 district-years
  statewide, §4.3).
- **TK chip.** Any band containing TK carries *"TK phase-in to 2025-26 (Ed Code §48000)"*. The TK grade is
  0 in DOF's actuals before 2023-24 (DOF counted TK inside K until CDE split it), so a TK-only custom band
  before 2023-24 reads *"TK not reported separately before 2023-24"*.
- **County (published).** DOF `2026 Series Table`, rows = 58 counties + California, by grade, 1989-90 →
  2050-51. *Actual* ≤ 2025-26, *Projected* 2026-27 … 2035-36, *Extended* 2036-37 … 2050-51 (from the
  `County Enrollment Projection` sheet's band row). The band is the sum of DOF's grade columns
  (labelled "sum of DOF grades, computed"); `Un Elm` / `Un Sec` are 0 for the demo counties and are shown
  if non-zero. The county series includes charters (DOF's actuals are CDE's county totals).
- **Region strip.** Sums over the region's districts in the 2025-26 frame — computed, labelled.
- **What the map colours.** With the playhead **at or before the window start**, the map, strip and legend show the
  **whole window** start → end, said in words ("playhead at the window start — the map shows the whole window
  2023-24 → 2025-26; press ▶ to step through it"). From the next census day ▶ colours start → playhead, clamped to
  the window end (2024-25 +364, 2025-26 −820). Past the break the legend title reads "none computed past 2025-26".
- **No ratio, no index, no extrapolation.** The app never divides a district by a county, never indexes
  two publishers to a common base, and never extends any line past its publisher's last year.
- **Tolerance.** The offline suite holds §4.3 **exactly** on the extract; the live suite reports drift.

### 2.4 Theme — `ThemeSpec` and measured contrast

**Character.** A planning brief: white paper, slate ink, a deep teal accent. History is blue, charter
violet, DOF ochre, computed plum; decline rust, growth teal — **never red/green**, and every class carries
its text label. Tabular numerals.

```jsonc
"theme": {
  "mode": "light",
  "colors": { "primary": "#1f5f7a", "secondary": "#56606b", "success": "#0f6b5c", "info": "#1d4f91",
              "warning": "#7a4a00", "danger": "#9a3b12", "light": "#f5f6f4", "dark": "#121519" },
  "fonts": { "scale": "default" },
  "variables": { "--strata-radius-md": "4px", "--strata-motion-base": "180ms" },
  "basemap": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" }
}
```

**Measured** 2026-11-16 (WCAG 2.x relative luminance; §4.6):

| Token | Role | Light | on panel `#ffffff` | on bg `#f5f6f4` | Dark | on panel `#1b1f24` | on bg `#121519` |
|---|---|---|---|---|---|---|---|
| `--fg` | text | `#1a1e23` | 16.75 | 15.45 | `#eceff2` | 14.35 | 15.86 |
| `--muted` | vintages, local — not shared | `#56606b` | 6.40 | 5.90 | `#a7b1bc` | 7.62 | 8.42 |
| `--accent` | primary, buttons, time-bar head | `#1f5f7a` | 7.06 | 6.51 | `#7cc4e0` | 8.54 | 9.44 |
| `--history` | CDE census-day history (published) | `#1d4f91` | 8.14 | 7.51 | `#8fb9f0` | 8.17 | 9.04 |
| `--charter` | charter series (apart) | `#6b3fa0` | 7.38 | 6.81 | `#c6a6f2` | 7.99 | 8.84 |
| `--dof` | DOF published projection | `#7a4a00` | 7.48 | 6.90 | `#f0b860` | 9.25 | 10.23 |
| `--extended` | DOF Extended (caveat) | `#6e5a3a` | 6.59 | 6.08 | `#d6c3a0` | 9.60 | 10.61 |
| `--computed` | computed by this app | `#8a2d55` | 8.12 | 7.49 | `#ef9ac0` | 7.93 | 8.76 |
| `--decline` | change ≤ −2 % label | `#9a3b12` | 6.98 | 6.44 | `#f2a07a` | 7.95 | 8.79 |
| `--growth` | change ≥ +2 % label | `#0f6b5c` | 6.41 | 5.91 | `#7fd6c4` | 9.71 | 10.74 |
| `--tk` | TK phase-in chip | `#5c5a12` | 7.18 | 6.62 | `#d9d27a` | 10.61 | 11.73 |
| `--synthetic` | SYNTHETIC-DEMO chip | `#6a4e1f` | 7.71 | 7.12 | `#d8bf8a` | 9.26 | 10.23 |
| footer | `--fg` on `--footer-bg` | `#1a1e23` on `#fff4dc` | 15.33 | | `#eceff2` on `#2a2418` | 13.34 | |

**Worst case 5.90:1** (light `--muted` and `--growth` on the background). Every pair clears 4.5:1 in both
modes. The build re-measures in the browser (each pair painted to a 1×1 canvas) and fails below 4.5:1.

**Data colours.**
- District fill by change class (alpha 110/255 over `vt-gray`; text label in every legend row):
  ≤ −5 % `#9a3b12` · −5…−2 % `#d9895a` · −2…+2 % `#c9cdd2` · +2…+5 % `#5fb3a3` · ≥ +5 % `#0f6b5c`;
  *no band count* → hatched `#9aa0a6` at 60/255; past the break → `#c9cdd2` at 50/255 with the grey note.
  In **dark**, the neutral `#c9cdd2` would be the brightest fill, so dark draws it `#5c636b` at the same alpha.
- District outline 0.6 px `#56606b`; High districts in an overlapping set: 1.2 px dashed outline, no fill.
- Account districts: 3 px outline `--accent`; flash: 4 px `#1f5f7a` pulse ×2.
- County outline 1.5 px `#3b4148`; county label past the break: DOF value with "DOF Projected" chip.
- Chart: history `--history` solid 2 px + dots; charter `--charter` 1.5 px with ◆; computed `--computed`
  dashed 4/3; DOF actual `--dof` solid 2 px; DOF *Projected* `--dof` solid 2 px on a 12 % tinted
  background; DOF *Extended* `--extended` 1.5 px over a hatched background, labelled "Extended — DOF: no
  change in assumptions after 10 years".

### 2.5 Map controls — **mandatory** (one map)

```jsonc
"mapControls": {
  "title": "Enrolment & Demand Forecast",
  "basemap": {
    "initial": "vt-gray",
    "recommendedExtras": ["osm", "usgs-topo"],
    "theme": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" }
  }
}
```

| Requirement | This app |
|---|---|
| Package | `@strata/map-controls` **1.0.4**, **vendored** into `app/map-controls/` with `strata/packages/map-controls/scripts/vendor.mjs`; `check-drift.mjs` prints **OK**. Never edited |
| Cluster | Top-right inside the map: **zoom in · zoom out · home \| layers · basemap · legend · full screen** — never reordered, hidden or removed. The chart card floats at the map's **left**, the time bar sits **below** the canvas; neither covers the cluster or its drawer |
| Basemap catalog | The **full keyless catalog** via the gallery — *Follow the theme* · *Recommended* · *More basemaps* (OpenStreetMap · Esri · USGS · CARTO, licence-tagged). **Never trimmed or replaced** |
| `recommendedExtras` (2) | `osm` — town names and roads to place a district; `usgs-topo` — terrain for large rural districts; public domain, commercial-safe |
| Theme pair | **`vt-gray` / `vt-gray-dark`** — a choropleth needs a quiet base: on `osm` the green parks and national forests read as the teal growth classes. Confirm the pair by screenshot. Mounted as Follow the theme (`"auto"`); the authored basemap wins on mount; an explicit pick outranks the theme |
| OpenFreeMap | **Never.** No request to it may appear in the network log (§6) |
| Tools | **None.** No search (an address typed would go to a geocoder; districts are picked on the map or by name from the local district list). No draw / measure (no area or distance is this app's question). No locate. No print (the brief is the print product) |
| Scale bar | **Off** — district and county scale; no distance is read (allocation G.2) |
| Interaction mode | `identify` only; a district click selects it |
| Drawer | Resizable (260–520 px), arrow-key operable |
| Esc | `if (controls.escape()) return;` first (popup → tool → drawer), then: stop playback → close the Export menu → close "+N more" → clear the selected district. Esc never clears the account list |
| Layers | One `LayerDescriptor` per layer, top first: account outlines · districts (change) · high districts (outline) · counties (DOF) · charter-move flags. Each has `about` (what · publisher · census day/series · coverage), `services`, legend HTML and `zoomTo()`. **Cited absences** (no toggle): CDE DataQuest / census-day files (gated, T6), district projections ("not published by the state — the district's own study is of record"), private schools and early learning ("not counted here") |
| Labels | `text-font: DEFAULT_TEXT_FONT`; no app `setGlyphs` |
| Map | `preserveDrawingBuffer: true` (the brief embeds a snapshot); `transformRequest: basemapTransformRequest(catalog)` |
| Conformance | `drive.mjs` runs `runMapControlsConformance({ tools: {}, expect: { minLayers: 4 } })` — no scale expected |

### 2.6 Connections — the wiring contract (floor 3; this app wires 12)

| # | from | trigger | to | action | options | What the reader sees | React path today |
|---|---|---|---|---|---|---|---|
| 1 | `band` | `filterChange` | `map`, `series`, `strip`, `timebar` | recompute (app-local) | `{ band }` | Districts recolour; type set follows the band; chart and strip update; TK chip appears for TK bands | app-local |
| 2 | `region` | `filterChange` | `map`, `strip`, `series` | `zoomTo` + recompute | `{ counties }` | Map frames the counties; strip sums the region | dispatcher ships (`zoomTo`) |
| 3 | `timebar` (playhead) | `extentChange` (time) | `map`, `series`, `strip` | recolour (app-local) | `{ year }` | Colours step; past 2025-26 districts grey and counties take DOF | app-local |
| 4 | `series` (history panel) | `brush` | `timebar`, `map`, `strip` | set window (`rangeSelect`) | `{ start, end }` | Window handles move; change recomputed | app-local |
| 5 | `timebar` (handles) | `rangeSelect` | `map`, `series`, `strip` | set window | `{ start, end }` | Same as 4 | app-local |
| 6 | `map` (district) | `featureSelect` | `series` | load series | `{ cdCode }` | Chart card shows the district + its county | identify → app-local |
| 7 | `map` (district) | `featureSelect` | popup | show `popupInfo` | name, type, CDCode, county, totals by year, charter, flags | Popup | identify → popup |
| 8 | `series` (Largest changes / Accounts row) | `rowSelect` | `map` | `zoomTo` + `flash` | `{ cdCode }` | Map frames and flashes the district; chart loads it | dispatcher ships |
| 9 | `legend` (change class) | `categorySelect` | `map` | `showHide` | that class | Class hides on the map; **counts never change** ("hidden on map — still counted") | dispatcher ships |
| 10 | `load` | file chosen | `map`, `series` | load accounts (app-local, in-browser) | CSV `cds_district_code[,account_name]` | Outlines + Accounts tab; unmatched codes counted | `upload` widget path (`onLoad`) |
| 11 | `export` | `buttonClick` | — | `export` (app-local) | `{ shape: "district-band-csv" \| "brief-pdf" }` | Downloads | `export` has no dispatcher; app-local |
| 12 | band / region / window / year / demo | change | — | `setUrlParam` | `{ keys: ["band","region","from","to","year","demo"] }` (+ `fixture`, only when present) | Deep link round-trips; **accounts never enter the URL** | dispatcher ships |

The theme switch swaps the basemap pair (built in, not counted).

### 2.7 The designed states

| State | When | What renders |
|---|---|---|
| **Past the break (district)** | playhead > 2025-26 | Districts greyed: "No published district projection here — the district's own study is of record (e.g. its SAB 50-01 or facilities master plan)". Counties carry DOF *Projected* |
| **Extended** | playhead ≥ 2036-37 | County fill hatched; chip "DOF Extended — continuation of the GPRs, no change in assumptions after 10 years" |
| **No district count for the year** | band years < 2023-24, total years < 2021-22 | "No district count for <year> in this source (CDE ArcGIS services from 2021-22; grades from 2023-24)"; county DOF actuals still play |
| **No band count in this source** | district with no school rows (e.g. a charter-only district) | Hatched, "no band count in this source — district total <n> (CDE)" |
| **Small base** | band at start < 100 | count change only, "small base" |
| **Suppressed (fixture)** | a cell carries the publisher's marker | Hatched "suppressed by publisher"; the band "suppressed in part"; not coloured, not charted |
| **Charter-move flag** | §2.3 rule | ⚑ on the map and in the chart; "charter authorisation change — see charter series" |
| **Accounts: unmatched** | a code not in the 2025-26 frame | "N codes not matched — not drawn" with the codes listed locally (and "consolidated since 2021-22" if in an older frame) |
| **Accounts: none loaded** | default (non-demo) | "No account list — load one (stays on this machine)" |
| **Region with no data** | a county set with no district in the frame | "No CDE district in this region" |
| **Data file failed to load** | an extract file 404s | That layer reads "data file missing — rebuild the extract"; other layers stand. A missing `dof-2026.json` marks the **counties** layer and the card's county panel; the district layer, strip and history stand |
| **Offline** | always — the app runs from the build-time extract | Header chip "data extract built <date> from CDE ArcGIS + DOF 2026 Series" |

### 2.8 Capability sweep

| Capability | Used? | How / why not |
|---|---|---|
| Map + standard controls | yes | one map, §2.5 |
| Time bar | yes | app module `census-day-bar` (school years + breaks) |
| Charts | yes | two stacked SVG panels; never a shared axis |
| Legend filter | yes | show/hide only; counts unchanged |
| Popups (ESRI `popupInfo`) | yes | districts, counties |
| Local file load | yes | account list, in-browser |
| Export (CSV / PDF) | yes | district × grade-band CSV + brief |
| URL state | yes | band, region, window, year, demo |
| Runtime service reads | **no** | annual registers; build-time extract + live drift suite (no customer row can reach a host) |
| Rings / insets / site memo | **no** | siting sibling |
| Territory drawing / swipe | **no** | marketing sibling |
| Search / geocoder | **no** | SR-4; districts are picked by click or from a local name list |
| Editing / write-back | **no** | §F ruling: the CRM takes the CSV |
| "Ask the map" AI | **no** | off in this release |
| **i18n / bilingual** | **deliberately not used** | **English-only product decision** |

### 2.9 New-widget blocks — each ships with its fallback

| App module | What it does | Fallback if it cannot ship |
|---|---|---|
| `census-day-bar` | school-year ticks, play/pause/step, two breaks, window handles, series spans | step buttons + a year select; the breaks as text |
| `series-card` | two stacked SVG panels, brush, three tabs | a two-table view (history; DOF) with the same chips |
| `brief` | dependency-free PDF (text + one map JPEG) + CSV | CSV only, labelled "PDF not available" |

## 3. Data sources

| # | Role | Authority · URL | Fields used | Vintage · cadence | Empty state | Trap |
|---|---|---|---|---|---|---|
| D1 | District frame + 2025-26 totals (build-time, generalised polygons) | California Department of Education · `https://services3.arcgis.com/fdvHcZVgB2QSRNkL/arcgis/rest/services/DistrictAreas2526/FeatureServer/0` | `OBJECTID` (OID, read), `CDCode, DistrictName, CountyName, DistrictType, EnrollTotal, EnrollCharter, EnrollNonCharter, Year` | 2025-26, Census Day; annual, **a new service each year** | district missing → not drawn, listed | T3, T4, T5 |
| D2 | District totals 2021-22 … 2024-25 (build-time, attributes) | CDE · `…/DistrictAreas2122/FeatureServer/0`, `…/DistrictAreas2223/…`, `…/DistrictAreas2324/…`, `…/SchoolDistrictAreas2425/FeatureServer/0` | as D1 (no geometry) | one per census day | code missing that year → "no count" | T4, **2024-25 service name differs** |
| D3 | School × grade 2023-24 (build-time) | CDE · `…/SchoolSitesEnrollGrade2324/FeatureServer/0` (`GradeLevel='ALL'`) | `OBJECTID`, `CDSCode, Charter, AcademicYear, TK, KG, Grade1…Grade12` | 2023-24 | — | T1, T2 |
| D4 | School × grade 2024-25 (build-time) | CDE · `…/SchoolSitesEnrollGrade2425/FeatureServer/0` (`GradeLevel='ALL'`) | `OBJECTID`, `CDSCode, Charter, Year, GradeTK, GradeKG, Grade1…Grade12` | 2024-25 | — | T1, T2 |
| D5 | School × grade 2025-26 (build-time) | CDE · `…/SchoolSites2526/FeatureServer/0` (`Status='Active'`) | `OBJECTID`, `CDSCode, Charter, Virtual, Year, GradeTK, GradeKG, Grade1…Grade9, Grad10, Grade11, Grade12` | 2025-26 | — | T1, T2 |
| D6 | County projection (build-time, bundled — no CORS) | California Department of Finance · `https://dof.ca.gov/media/docs/forecasting/Demographics/public-k-12-graded-enrollment/CA_K-12_Enrollment_Series-2026.xlsx` | sheet `2026 Series Table` (County, Year, TK, K, 1…8, Un Elm, 9…12, Un Sec, K-12); sheet `County Enrollment Projection` band row | 2026 Series, August 2026; annual | county missing → "no DOF row" | T7, T8 |
| D7 | County polygons (build-time, generalised) | U.S. Census Bureau TIGERweb · `https://tigerweb.geo.census.gov/arcgis/rest/services/TIGERweb/tigerWMS_ACS2024/MapServer/82` | `OBJECTID` (from `returnIdsOnly`), `GEOID, NAME, BASENAME` | ACS 2024 geography | — | T9 |

**Named, not bound.**
- **CDE DataQuest and the census-day download files** — the state's own multi-year district × grade files
  (back to the 1990s). `cde.ca.gov` refuses this host (T6). Cited absence: "gated — the CDE ArcGIS
  services are the same publisher's census-day counts, from 2021-22".
- **District projections** — not published by the state; each district's study (SAB 50-01, facilities
  master plan, fee study) is of record and is the customer's to bring.
- **NCES CCD** — October 1 membership; a different date; named in About as a cross-check the user may run.
- **Private schools, early learning** — the siting sibling's registers; "not counted here".

## 4. Verify — commands and literal responses

Probed 2026-11-16 with `Origin: http://localhost:8193` and `User-Agent: strata-ed12-probe/1.0` (Node
`fetch`).

### 4.1 Every bound layer — count, OID, page size, CORS

```
cde-district-2122 · HTTP 200 · 615 ms · ACAO * · "DistrictAreas2122" · esriGeometryPolygon · maxRecordCount 2000 · objectIdField(layer) OBJECTID · objectIdFieldName(ids) OBJECTID · count(1=1) 940 · ids 940 · lastEdit 2023-05-02T09:20:01.264Z · fields used present 7/7
cde-district-2223 · HTTP 200 · 249 ms · ACAO * · "DistrictAreas2223" · esriGeometryPolygon · maxRecordCount 2000 · objectIdField(layer) OBJECTID · objectIdFieldName(ids) OBJECTID · count(1=1) 939 · ids 939 · lastEdit 2023-12-18T18:24:35.435Z · fields used present 7/7
cde-district-2324 · HTTP 200 · 210 ms · ACAO * · "DistrictAreas2324" · esriGeometryPolygon · maxRecordCount 2000 · objectIdField(layer) OBJECTID · objectIdFieldName(ids) OBJECTID · count(1=1) 938 · ids 938 · lastEdit 2024-08-12T20:26:43.539Z · fields used present 7/7
cde-district-2425 · HTTP 200 · 220 ms · ACAO * · "DistrictAreas2425" · esriGeometryPolygon · maxRecordCount 2000 · objectIdField(layer) OBJECTID · objectIdFieldName(ids) OBJECTID · count(1=1) 937 · ids 937 · lastEdit 2026-03-10T17:33:57.653Z · fields used present 7/7
cde-district-2526 · HTTP 200 · 284 ms · ACAO * · "DistrictAreas2526" · esriGeometryPolygon · maxRecordCount 2000 · objectIdField(layer) OBJECTID · objectIdFieldName(ids) OBJECTID · count(1=1) 936 · ids 936 · lastEdit 2026-10-14T10:01:50.000Z · fields used present 8/8
cde-grade-2324 · HTTP 200 · 319 ms · ACAO * · "SchoolSitesEnrollGrade2324" · esriGeometryPoint · maxRecordCount 2000 · objectIdField(layer) OBJECTID · objectIdFieldName(ids) OBJECTID · count(GradeLevel='ALL') 9996 · ids 9996 · lastEdit 2024-05-13T17:15:17.962Z · fields used present 12/12
cde-grade-2425 · HTTP 200 · 264 ms · ACAO * · "SchoolSitesEnrollGrade2425" · esriGeometryPoint · maxRecordCount 2000 · objectIdField(layer) OBJECTID · objectIdFieldName(ids) OBJECTID · count(GradeLevel='ALL') 9982 · ids 9982 · lastEdit 2026-06-15T17:28:45.266Z · fields used present 12/12
cde-schools-2526 · HTTP 200 · 305 ms · ACAO * · "California Public Schools 2025-26" · esriGeometryPoint · maxRecordCount 2000 · objectIdField(layer) OBJECTID · objectIdFieldName(ids) OBJECTID · count(Status='Active') 9944 · ids 9944 · lastEdit 2026-08-27T23:47:31.309Z · fields used present 14/14
tigerweb-counties · HTTP 200 · 694 ms · ACAO http://localhost:8193 · "Counties" · esriGeometryPolygon · maxRecordCount 100000 · objectIdField(layer) (none) · objectIdFieldName(ids) OBJECTID · count(STATE='06') 58 · ids 58 · lastEdit null · fields used present 3/3
trap Grade10 on 2526: {"error":{"code":400,"message":"Cannot perform query. Invalid query parameters.","details":["'outFields' parameter is invalid"]}}
trap Grad10 on 2425: {"error":{"code":400,"message":"Cannot perform query. Invalid query parameters.","details":["'outFields' parameter is invalid"]}}
2023-24 statewide sum TK/KG (school layer): {"tk":151336,"kg":370602}
Highlands Community Charter in SchoolSites2526: [{"SchoolName":"Highlands Community Charter","Status":"Active","DistrictName":"Twin Rivers Unified","EnrollTotal":487}]
DistrictAreas2526 statewide sums: {"t":5592337,"nc":4981467,"c":610870}
DOF HEAD 200 577787 B · last-modified Fri, 28 Aug 2026 18:06:23 GMT · ACAO null
https://leginfo.legislature.ca.gov/faces/codes_displaySection.xhtml?lawCode=EDC&sectionNum=48000 HTTP 403 
https://www.cde.ca.gov/ds/ad/filesenrcensus.asp HTTP 303 https://www6.cde.ca.gov/wafalert.html?_event_transid=a094cbd
https://dq.cde.ca.gov/dataquest/ HTTP 303 https://www6.cde.ca.gov/wafalert.html?_event_transid=66f805f
```

CDE's own item text (read 2026-11-16 on arcgis.com — the CDE site is WAF-gated):

```
DistrictAreas2526: "based on student enrollment counts collected on Fall Census Day (first Wednesday in October) in the
2025-26 academic year … collected by the CDE through the California Longitudinal Achievement System (CALPADS)" ·
"Agencies considered school districts that do not use geographically defined service areas to determine enrollment
are excluded" · "includes areas of overlapping boundaries since elementary and high school districts each serve a
different grade range"
SchoolSites2526: "This layer excludes nonpublic schools and district office schools … CDE's official Fall 1 2025-26
public school enrollment (5,731,260) - nonpublic school enrollment (8,645) - district office school enrollment
( 5,917) = 5,716,698."
SchoolSitesEnrollGrade2425: "This layer contains Census Day Fall 1 enrolllment counts and is updated annually in Spring."
```

**Three state totals, three meanings** (2025-26): official CDE Fall 1 **5,731,260** (= DOF's California
actual, D6) · school layer **5,716,698** (excludes nonpublic and district-office schools) · sum of the 936
district areas **5,592,337** (non-charter 4,981,467 + charter 610,870; agencies without geographic service
areas excluded). The app shows whichever it uses, labelled; it never calls one "official" unless it is.

### 4.2 The county projection (D6)

```
DOF HEAD 200 · 577,787 B · last-modified Fri, 28 Aug 2026 18:06:23 GMT · ACAO (none)  → bundled at build time
sheet "2026 Series Table" rows 3666 · title 'California Public K-12 Enrollment Projections, 2026 Series, Extended' · header ['County', 'Year', 'TK', 'K', 1, 2, 3, 4, 5, 6, 7, 8, 'Un Elm', 9, 10, 11, 12, 'Un Sec', 'Grads', 'K-8', '9-12', 'K-12']
Sacramento 2014-15 TK–K 19582 · 1–5 93698 · 6–8 54351 · 9–12 72687 · K-12 (col, incl. TK) 241022
Sacramento 2021-22 TK–K 18480 · 1–5 88781 · 6–8 53632 · 9–12 82109 · K-12 (col, incl. TK) 243002
Sacramento 2023-24 TK–K 21065 · 1–5 89291 · 6–8 54631 · 9–12 88344 · K-12 (col, incl. TK) 253331
Sacramento 2025-26 TK–K 24489 · 1–5 89897 · 6–8 56164 · 9–12 77941 · K-12 (col, incl. TK) 248491
Sacramento 2035-36 TK–K 24648 · 1–5 78563 · 6–8 52584 · 9–12 76354 · K-12 (col, incl. TK) 232149
Sacramento 2050-51 TK–K 28734 · 1–5 86009 · 6–8 50469 · 9–12 67000 · K-12 (col, incl. TK) 232212
Placer     2014-15 TK–K 5426 · 1–5 25810 · 6–8 16180 · 9–12 23006 · K-12 (col, incl. TK) 70496
Placer     2021-22 TK–K 6332 · 1–5 26513 · 6–8 16886 · 9–12 24715 · K-12 (col, incl. TK) 74446
Placer     2023-24 TK–K 6774 · 1–5 26991 · 6–8 17438 · 9–12 24847 · K-12 (col, incl. TK) 76050
Placer     2025-26 TK–K 7725 · 1–5 27053 · 6–8 17948 · 9–12 25163 · K-12 (col, incl. TK) 77889
Placer     2035-36 TK–K 10294 · 1–5 29743 · 6–8 18841 · 9–12 25702 · K-12 (col, incl. TK) 84580
Placer     2050-51 TK–K 11193 · 1–5 33920 · 6–8 22485 · 9–12 32878 · K-12 (col, incl. TK) 100476
Yolo       2014-15 TK–K 2461 · 1–5 11026 · 6–8 6741 · 9–12 9113 · K-12 (col, incl. TK) 29345
Yolo       2021-22 TK–K 2450 · 1–5 11069 · 6–8 6741 · 9–12 9429 · K-12 (col, incl. TK) 29689
Yolo       2023-24 TK–K 2685 · 1–5 11205 · 6–8 6812 · 9–12 9348 · K-12 (col, incl. TK) 30050
Yolo       2025-26 TK–K 2821 · 1–5 10611 · 6–8 6882 · 9–12 9150 · K-12 (col, incl. TK) 29464
Yolo       2035-36 TK–K 3261 · 1–5 9254 · 6–8 5369 · 9–12 7692 · K-12 (col, incl. TK) 25576
Yolo       2050-51 TK–K 3821 · 1–5 11547 · 6–8 6827 · 9–12 9042 · K-12 (col, incl. TK) 31237
El Dorado  2014-15 TK–K 2130 · 1–5 9799 · 6–8 6096 · 9–12 8888 · K-12 (col, incl. TK) 26960
El Dorado  2021-22 TK–K 2596 · 1–5 11177 · 6–8 7016 · 9–12 9848 · K-12 (col, incl. TK) 30637
El Dorado  2023-24 TK–K 3040 · 1–5 11676 · 6–8 7274 · 9–12 9905 · K-12 (col, incl. TK) 31895
El Dorado  2025-26 TK–K 3491 · 1–5 11580 · 6–8 7382 · 9–12 9757 · K-12 (col, incl. TK) 32210
El Dorado  2035-36 TK–K 3832 · 1–5 10995 · 6–8 7046 · 9–12 9641 · K-12 (col, incl. TK) 31514
El Dorado  2050-51 TK–K 4039 · 1–5 12658 · 6–8 8175 · 9–12 10765 · K-12 (col, incl. TK) 35637
Sacramento grade 9 actuals [('2021-22', 22440), ('2022-23', 26303), ('2023-24', 28730), ('2024-25', 29508), ('2025-26', 20319)]
CEP: ['Projected California Public Total Enrollment by County by School Year']
CEP: ['2026 Series', 'Actual', 'Projected', 'Projected', 'Projected', 'Projected', 'Projected', 'Projected']
CEP: ['County', '2025-26', '2026-27', '2027-28', '2028-29', '2029-30', '2030-31', '2031-32']
CEP: ['Alameda', 209199, 206144, 203437, 200531, 197493, 195177, 192538]
CEP: ['Alpine', 74, 82, 72, 71, 67, 65, 61]
state 2025-26 row: [('California', 5731260)]
```

DOF's landing page carries one data link (the workbook); **no district projection** is linked from its HTML
(2026-11-16). The *Extended* band runs to **2050-51** (the workbook's band row), not 2043-44.

### 4.3 The headline — region, demo districts, flags (the aha)

`measure.mjs`: D3–D5 statewide (paged on the read OID), school rows assigned by `CDSCode.slice(0,7)`;
D1–D2 statewide. Literal:

```
school layer SchoolSitesEnrollGrade2324 (GradeLevel='ALL') rows 9996
school layer SchoolSitesEnrollGrade2425 (GradeLevel='ALL') rows 9982
school layer SchoolSites2526 (Status='Active') rows 9944
district layer DistrictAreas2122 rows 940
district layer DistrictAreas2223 rows 939
district layer DistrictAreas2324 rows 938
district layer SchoolDistrictAreas2425 rows 937
district layer DistrictAreas2526 rows 936
frame: in 2021-22 not 2025-26: 1062323 Monroe Elementary; 1262851 Green Point Elementary; 4570037 Indian Springs Elementary; 4770292 Forks of Salmon Elementary
frame: in 2025-26 not 2021-22: none
region districts (2025-26 frame) 49 {"Elementary":27,"High":4,"Unified":18}
region districts with school rows in 2023-24 and 2025-26: 48 · without: Ackerman Charter (Elementary)

REGION non-charter band sums (sum of the layer's schools, by CDS district code):
  TK–K   2023-24 27703 · 2024-25 29144 · 2025-26 31620 · change +3917 (computed)
  1–5    2023-24 117166 · 2024-25 117530 · 2025-26 116346 · change -820 (computed)
  6–8    2023-24 71596 · 2024-25 72931 · 2025-26 73384 · change +1788 (computed)
  9–12   2023-24 103237 · 2024-25 102859 · 2025-26 103073 · change -164 (computed)
  K–12   2023-24 312549 · 2024-25 313819 · 2025-26 312895 · change +346 (computed)
  TK–12  2023-24 319702 · 2024-25 322464 · 2025-26 324423 · change +4721 (computed)

districts TK–12 up but 1–5 down (2023-24→2025-26): 9 of 48: Dry Creek Joint Elementary 5/-145; Newcastle Elementary 20/-1; Tahoe-Truckee Unified 45/-27; Galt Joint Union Elementary 100/-6; Robla Elementary 22/-33; Twin Rivers Unified 673/-19; Winters Joint Unified 85/-3; Indian Diggings Elementary 1/-2; Rescue Union Elementary 31/-46
districts K–12 (no TK) up but 1–5 down: 4

DEMO DISTRICTS:
Elk Grove Unified (3467314, Unified) totals/charter/non-charter: 2021-22:63041/1056/61985  2022-23:62957/1191/61766  2023-24:63518/1201/62317  2024-25:64358/1199/63159  2025-26:65483/1227/64256
   bands non-charter 23-24/24-25/25-26: TK–K 5100/5706/6390 · 1–5 22501/22504/22667 · 6–8 14495/14820/14912 · 9–12 20052/19940/20095 · K–12 60815/61232/61602 · TK–12 62148/62970/64064
   band sum TK–12 vs district non-charter: 2324 62148 vs 62317 (gap 169) · 2425 62970 vs 63159 (gap 189) · 2526 64064 vs 64256 (gap 192)
   charter TK–12 23-24/24-25/25-26: 1201/1199/1227
Sacramento City Unified (3467439, Unified) totals/charter/non-charter: 2021-22:43830/5785/38045  2022-23:43066/5777/37289  2023-24:42554/5792/36762  2024-25:42337/5914/36423  2025-26:41868/5732/36136
   bands non-charter 23-24/24-25/25-26: TK–K 3050/3251/3397 · 1–5 13694/13505/13251 · 6–8 8802/8690/8604 · 9–12 10970/10721/10594 · K–12 35892/35399/34883 · TK–12 36516/36167/35846
   band sum TK–12 vs district non-charter: 2324 36516 vs 36762 (gap 246) · 2425 36167 vs 36423 (gap 256) · 2526 35846 vs 36136 (gap 290)
   charter TK–12 23-24/24-25/25-26: 5792/5914/5732
Folsom-Cordova Unified (3467330, Unified) totals/charter/non-charter: 2021-22:20344/256/20088  2022-23:20550/164/20386  2023-24:21075/247/20828  2024-25:21944/314/21630  2025-26:22509/342/22167
   bands non-charter 23-24/24-25/25-26: TK–K 1653/1818/2036 · 1–5 7531/7840/7830 · 6–8 4689/4829/4971 · 9–12 6886/7062/7234 · K–12 20394/21067/21365 · TK–12 20759/21549/22071
   band sum TK–12 vs district non-charter: 2324 20759 vs 20828 (gap 69) · 2425 21549 vs 21630 (gap 81) · 2526 22071 vs 22167 (gap 96)
   charter TK–12 23-24/24-25/25-26: 247/314/342
Twin Rivers Unified (3476505, Unified) totals/charter/non-charter: 2021-22:32514/10795/21719  2022-23:37651/15705/21946  2023-24:41467/19365/22102  2024-25:43274/20712/22562  2025-26:31502/8717/22785
   bands non-charter 23-24/24-25/25-26: TK–K 2154/2304/2431 · 1–5 8861/8886/8842 · 6–8 4624/4852/4771 · 9–12 6395/6441/6663 · K–12 21482/21811/21841 · TK–12 22034/22483/22707
   band sum TK–12 vs district non-charter: 2324 22034 vs 22102 (gap 68) · 2425 22483 vs 22562 (gap 79) · 2526 22707 vs 22785 (gap 78)
   charter TK–12 23-24/24-25/25-26: 19365/20712/8717
San Juan Unified (3467447, Unified) totals/charter/non-charter: 2021-22:49220/11143/38077  2022-23:49036/11134/37902  2023-24:49857/11646/38211  2024-25:51289/12089/39200  2025-26:52069/12599/39470
   bands non-charter 23-24/24-25/25-26: TK–K 3079/3232/3450 · 1–5 14403/14693/14575 · 6–8 8458/8810/8959 · 9–12 12015/12190/12187 · K–12 37383/38172/38211 · TK–12 37955/38925/39171
   band sum TK–12 vs district non-charter: 2324 37955 vs 38211 (gap 256) · 2425 38925 vs 39200 (gap 275) · 2526 39171 vs 39470 (gap 299)
   charter TK–12 23-24/24-25/25-26: 11646/12089/12599
Natomas Unified (3475283, Unified) totals/charter/non-charter: 2021-22:16093/5327/10766  2022-23:16421/5444/10977  2023-24:16813/5605/11208  2024-25:16773/5744/11029  2025-26:16664/5799/10865
   bands non-charter 23-24/24-25/25-26: TK–K 1290/1241/1337 · 1–5 4404/4301/4211 · 6–8 1916/1985/1932 · 9–12 3576/3481/3367 · K–12 10759/10539/10229 · TK–12 11186/11008/10847
   band sum TK–12 vs district non-charter: 2324 11186 vs 11208 (gap 22) · 2425 11008 vs 11029 (gap 21) · 2526 10847 vs 10865 (gap 18)
   charter TK–12 23-24/24-25/25-26: 5605/5744/5799

charter-move flag (|Δcharter| ≥ 500 and ≥ 25 %) statewide: 13: Richland Union Elementary 2324→2425 810→80; Baldwin Park Unified 2122→2223 2307→480; Duarte Unified 2122→2223 1990→3387; Duarte Unified 2223→2324 3387→4485; Placentia-Yorba Linda Unified 2324→2425 0→753; Twin Rivers Unified 2122→2223 10795→15705; Twin Rivers Unified 2425→2526 20712→8717; Adelanto Elementary 2425→2526 803→1857; Warner Unified 2324→2425 2329→3054; Banta Unified 2122→2223 1863→2389; San Jose Unified 2425→2526 956→230; Vacaville Unified 2425→2526 2040→1502; Bennett Valley Union Elementary 2425→2526 0→705
statewide non-charter 1–5 (districts in the 2025-26 frame): 2023-24 1845396 · 2025-26 1765327
```

**What this fixes for the build.**
- Region = the **49 districts of the 2025-26 frame** in the four counties (27 Elementary · 4 High · 18
  Unified); **48** have school rows (Ackerman Charter, an Elementary charter-only district, has none → "no
  band count in this source").
- **1–5 non-charter 117,166 → 116,346 (−820)**; TK–K +3,917; TK–12 +4,721; K–12 (no TK) only **+346**.
  **9 of 48** districts are up in TK–12 but down in 1–5; **4** are up in K–12 (no TK) but down in 1–5.
- Band sums sit **18–299** pupils below the district non-charter totals (T3).
- **Highlands Community Charter** (Twin Rivers) is still Active in 2025-26 at 487 — the Twin Rivers drop is
  a charter shrinking, not a closure (T5).
- Region sums **include** overlapping High districts' pupils once each: a High district's 9–12 and its
  feeder Elementary districts' 1–8 are different grades, so the region strip sums by band without double
  counting; a K–12 region figure adds them and says "elementary + high + unified".
- Statewide non-charter 1–5: **1,845,396 → 1,765,327**.

### 4.4 The demo account list (SYNTHETIC-DEMO)

Twelve **real public districts**, chosen by this recipe to exercise every state; **not any vendor's
customers**, labelled SYNTHETIC-DEMO wherever shown:

```
cds_district_code,account_name
3467314,Elk Grove Unified
3467439,Sacramento City Unified
3467330,Folsom-Cordova Unified
3476505,Twin Rivers Unified
3467447,San Juan Unified
3475283,Natomas Unified
3166910,Roseville City
3175085,Rocklin Unified
5772678,Davis Joint Unified
5772710,Woodland Joint Unified
0961978,Rescue Union Elementary
3166803,Dry Creek Joint Elementary
```

All 12 codes are in the 2025-26 frame (§4.1 query of 2026-11-16). The fixture also carries a 13th line,
`1062323,Monroe Elementary` (consolidated, in 2021-22 only), to exercise "not matched — consolidated".

### 4.5 SR-3 — no suppressed cell in any bound source

```
CDE SchoolSitesEnrollGrade2425: EnrollGrade IS NULL → 0 · < 0 → 0 · = 0 → 0 · 1..10 → 5,723 rows   (small counts published)
CDE SchoolSites2526 Active EnrollTotal < 11 → 166
```

SR-3 therefore binds the app's own aggregates of a customer file (minimum cell 11), and the suites use a
**synthetic, labelled** suppressed fixture (a district-year with one grade = `"*"`).

### 4.6 Theme contrast (measured, §2.4)

```
worst 5.90  (light --muted #56606b and --growth #0f6b5c on bg #f5f6f4); every pair ≥ 4.5:1 in both modes
```

### 4.7 Traps (numbered; §5 and §6 refer to them)

- **T1 — grade-field names change by year.** 2023-24 uses `TK, KG`; 2024-25 `GradeTK, GradeKG … Grade10`;
  2025-26 **`Grad10`**. Asking the wrong name returns a bare `400 'outFields' parameter is invalid` (§4.1,
  both directions). Read each layer's field list; never build names from a pattern.
- **T2 — `Charter` values change by year.** `Yes`/`No` in 2023-24, `Y`/`N` after. Test the first letter.
- **T3 — three totals.** Official 5,731,260 · school layer 5,716,698 · district areas 5,592,337. A band
  summed from schools is below the district total (18–299 in the demo districts). Label each; never force.
- **T4 — the district frame shrinks.** 940 → 939 → 938 → 937 → 936 over five years (4 consolidations,
  §4.3). Join by `CDCode`; list districts missing in the current frame; never interpolate. The 2024-25
  service is **`SchoolDistrictAreas2425`**, not `DistrictAreas2425` (that name is the Locale variant).
- **T5 — charters count to the authorising district.** `EnrollTotal = EnrollCharter + EnrollNonCharter`.
  Twin Rivers 2024-25 → 2025-26: total −11,772 = charter −11,995 + non-charter +223 (one charter,
  11,713 → 487). The district line is non-charter; charter is a series with a flag.
- **T6 — gated hosts.** `www.cde.ca.gov` and `dq.cde.ca.gov` answer `303` to a WAF page; leginfo answers
  `403` (§4.1). Nothing is substituted silently.
- **T7 — DOF counties include charters and carry the same anomaly.** Sacramento County grade 9 actuals
  22,440 → 26,303 → 28,730 → 29,508 → **20,319** (§4.2). The county chart shows it as published, with the
  charter note.
- **T8 — TK before 2023-24.** DOF's TK column is 0 before 2023-24 (TK was inside K); CDE's grade services
  start at 2023-24. TK growth to 2025-26 is the §48000 phase-in.
- **T9 — the OID is read, never assumed.** TIGERweb MapServer layer JSON has no `objectIdField`;
  `returnIdsOnly` gives `OBJECTID`. Every query pages on the returned name.
- **T10 — DOF workbook has no CORS.** Bundle it as JSON at build time; never fetch it from the browser.
- **T11 — elementary and high districts overlap.** Never sum their areas or their K–12 totals into one
  geography; the type set follows the band.

## 5. Build steps — the house vanilla pattern

Follow `strata/docs/guide/building-apps.md` §1 (the deliverable), §1b (the shell) and §2 (the rules that
make numbers trustworthy) exactly; this section adds only what is specific to this app. Port **8193**
(browser suite CDP port **9193**). Spare ports 8194–8195.

### 5.0 Guided wizard — the answers that set the defaults

| Question | Default for the demo |
|---|---|
| Region | Sacramento region (Sacramento · Placer · Yolo · El Dorado) |
| Grade band | 1–5 |
| Window | 2023-24 → 2025-26 (bands); totals 2021-22 → 2025-26 |
| Account list | the 12-district SYNTHETIC-DEMO list (§4.4) with `?demo=1`; none otherwise |
| Theme | light; pair `vt-gray` / `vt-gray-dark` |

### 5.1 Prerequisites and vendoring

- **Library.** `cd strata && pnpm install && pnpm -r build`, once before the wave. In a wave only check
  that `strata/packages/map-controls/dist/` exists.
- **Map controls.** `node packages/map-controls/scripts/vendor.mjs <path-to>/app`, then
  `check-drift.mjs <path-to>/app` → OK.
- **Pinned builds.** MapLibre GL JS **4.7.1** from a pinned CDN build. No chart library (two SVG panels).
- **No PDF library.** The brief comes from a small dependency-free writer (text + one JPEG of the map).
- **Build-time only:** a spreadsheet reader for D6 (`tools/extract.py` with `openpyxl`, run with
  `python -I`), or a Node unzip of the `.xlsx` XML — the browser never sees the workbook.

### 5.2 Build-time extract (`tools/extract.mjs` + `tools/dof.py`, run once per vintage)

1. **Districts** — D1, `where=1=1`, attributes + geometry with `maxAllowableOffset=0.002&geometryPrecision=4`,
   paged on the OID from `returnIdsOnly` (T9). Write `data/districts-2526.geojson` (all 936).
2. **District totals** — D2 + D1 attributes → `data/district-totals.json` `{CDCode: {"2021-22": {t,c,nc}, …}}`.
3. **Bands** — D3, D4, D5 statewide (paged), assigned by `CDSCode.slice(0,7)`, split by charter, per grade
   (T1, T2) → `data/district-grades.json` `{CDCode: {year: {charter: [14 grades], noncharter: [14 grades]}}}`
   — grades kept, bands summed in the browser (so a custom band works). Exclusively-virtual school counts
   per district recorded.
4. **DOF** — D6 → `data/dof-2026.json` `{county: {year: [TK,K,1…8,UnElm,9…12,UnSec]}}` + `bands`
   (`actualTo: "2025-26"`, `projectedTo: "2035-36"`, `extendedTo: "2050-51"`) + release metadata.
5. **Counties** — D7, `STATE='06'`, generalised → `data/counties.geojson` (58).
6. Every file carries `generated`, `vintage`, `source_url`, and the extract **fails** on a missing field
   (T1), a frame code with no geometry, or a county with no DOF row.

**Rules for the extract.**
- **Polygon size.** `maxAllowableOffset=0.002` still leaves ≈ 596k vertices (12 MB); add a local simplification
  (0.0015°, ≈ 150 m) to bring `districts-2526.geojson` to about 1.3 MB.
- **"With school rows" means non-charter rows.** Ackerman Charter has school rows, all charter; its
  non-charter band is "no band count in this source", never 0 — this is how 48 of 49 holds.
- **DOF ungraded columns are not 0 before 2021-22** (2014-15: Sacramento 704 · Placer 74 · Yolo 4 · El
  Dorado 47). Bands sum the grade columns only (so §4.2 holds); ungraded is carried apart, and the suite
  checks band + ungraded = DOF's K-12 column.

**Rules for the app.**
- **Regions.** The picker offers the preset, any one of the 58 counties (`region=county:<Name>`) and any custom set
  (`region=counties:<A>|<B>`); an empty set is the "No CDE district in this region" state.
- **SR-3 fixture in the app.** `?fixture=suppressed` draws the synthetic district on Sacramento County's published
  outline. A label on the map names it "SYNTHETIC fixture (SR-3)", since its hatch lies over the county's real districts.
- **The CSV covers all six standard bands** (plus the active custom band) for the region. District totals export as
  band `all grades (district total)`, `published`. A DOF row is `computed` when its band sums several DOF grades and
  `published` for a single grade.
- **The history panel's charter row is the band's charter sum** (school layer), on its own scale. The ⚑ flag text
  quotes the district totals (`EnrollCharter`, e.g. Twin Rivers 20,712 → 8,717).
- **Live suite** reads through `tools/read.mjs`: an `{error}` body is "query failed".
- **Esc** also closes About and the custom-region chooser, before playback.
- **Contrast.** Tints, hatch stripes and hover fills are measured too, and clear 4.5:1.
- **Input.** `[hidden]` must beat `display` rules (chips, custom-band pickers). The playhead line takes
  `pointer-events: none`, so the window-start handle under it can be dragged; the dot, ticks and keys move the playhead.
- **County labels avoid the app's panels.** One label point per county. MapLibre symbol collision ignores HTML, so on
  every move a label whose box hits the attribution, card, legend, cluster or map edge moves to the nearest point
  inside its county that is clear.
- **County panel text** (panel 182 px tall). The break labels sit on two rows above the year axis. A DOF value label
  takes the first side whose box its own line does not cross.
- **Card chips wrap** inside the card.
- **The legend fits at 1920 × 1080:** a two-column class grid, its top below the cluster and its bottom above the
  attribution.
- **The PDF prints "→" as "->"** (WinAnsi Helvetica, no embedded font); state it in the README's honest limits.

### 5.3 Files

```
app/
  index.html          shell (header + badges, chart card, map, time bar, region strip, footer); one inline module → globalThis.__app
  styles.css          tokens (§2.4), skeleton (§2.1), phone layout
  layers.mjs          LayerDescriptors (5 layers + 3 cited absences), MAP_CONTROLS_SPEC (§2.5), popupInfo
  enrol.mjs           pure: bands, change, classes, flags, region strip, DOF bands, chips (§2.3); no DOM
  timebar.mjs         census-day bar (ticks, play/step, breaks, window handles)
  series.mjs          two-panel SVG chart card + tabs + brush
  accounts.mjs        the customer's account list (CSV), parsed in the browser only
  brief.mjs · pdf.mjs export: CSV + PDF (§5.7)
  server.mjs          static server; port from argv/env, refuses a port outside 8193–8195
  test-render.mjs     offline suite · test-enrol.mjs live suite · drive.mjs browser suite (CDP 9193)
  tools/extract.mjs · tools/dof.py   build-time extract (§5.2) · tools/read.mjs   the live suite's reader
  map-controls/       vendored 1.0.4, never edited
  data/               districts-2526.geojson · district-totals.json · district-grades.json · dof-2026.json · counties.geojson
  test-fixtures/      suppressed-synthetic.json (labelled) · demo-accounts.csv (SYNTHETIC-DEMO, §4.4; its Monroe Elementary line is the unmatched-code case)
  shots/              screenshots + the demo PDF
  README.md           building-apps.md §5
```

### 5.4 `enrol.mjs` — the domain (pure, no DOM)

- `bandSum(grades, band, year)` → `{ value | "suppressed" | null, partial }` — any `"*"` cell makes the
  band `suppressed`; never subtracts.
- `change(series, start, end)` → `{ delta, pct, smallBase, sourceKind: "computed", method, from }`.
- `classOf(pct)` → one of five labelled classes, or `no-data` / `suppressed` / `past-break`.
- `charterFlags(totals)` → district-years by the §2.3 rule.
- `regionStrip(region, band, window)` → sums, flips (up overall, down in band), flags — all `computed`.
- `dofSeries(county, band)` → `[{ year, value, kind: "actual"|"projected"|"extended", sourceKind:
  "published" }]` — the band sum is marked `computed` from published grades.
- `typeSet(band)` → which district types fill and which outline.

There is **no function that projects, extrapolates, indexes, ranks with numerals or forms a ratio**. Every
return value carries `sourceKind` and its census day or series.

### 5.5 `layers.mjs` — the map spec

Five `LayerDescriptor`s top first as §2.5, `MAP_CONTROLS_SPEC` exactly as the §2.5 block, three cited
absences. Popups as ESRI `popupInfo`: district — name, type, CDCode, county, totals/charter/non-charter by
census day, flags; county — DOF series name, actual 2025-26, projected 2035-36, extended 2050-51.

### 5.6 The time bar and the chart card

**Time bar** follows §2.1: years 2014-15 … 2050-51 (the 2014-15 start shows twelve DOF actual years; the
user can scroll back to 1989-90 in the county panel only). Play steps the playhead; the window handles
default to the band window. **Chart card**: *District* tab two panels (history; county DOF), brush on the
history panel only; *Accounts* tab (loaded list, each row: account name · district · band start → end ·
change, computed · flags); *Largest changes* tab (region districts by |Δ| in the band, top 10 of N, no
numerals, "+N more" opens the full list).

### 5.7 The export — the district × grade-band CSV and the brief

- **CSV** (UTF-8 with BOM, CRLF). First line `# not_of_record: <sentence>`. Columns: `district_name,
  cds_district_code, county, district_type, band, school_year, census_day, series` (`noncharter` ·
  `charter` · `district_total` · `dof_county`)`, value` (number or `suppressed`)`, source_kind, method,
  flags, account_list` (`local` · `SYNTHETIC-DEMO` · blank)`, generated`. One row per district × band ×
  year × series in the region, plus the county DOF rows.
- **PDF** "District enrolment brief — screening only": page 1 — map snapshot at the current year, the
  region strip, the legend with method, the account summary; page 2 — the selected district's two panels
  and its numbers table; last block — Sources and Standards named; footer sentence on every page.
- Filenames `enrolment-brief_<demo-synthetic_>?<yyyy-mm-dd>.{csv,pdf}`.

### 5.8 Local state

Region, band, window, year and the account list live in the page and `localStorage` (try/catch; renders
without it), labelled *"local — not shared"*. The URL carries band, region, window, year and the demo
flag only. **No write-back** (allocation ruling: the CRM takes the CSV).

### 5.9 Run

1. `node tools/extract.mjs` (and `python -I tools/dof.py <xlsx>`) — once per vintage
2. `node server.mjs 8193`
3. open `http://localhost:8193/?demo=1`

## 6. Verify the app

The three harnesses of `building-apps.md` §3 and the build gate of §7. Each check below is a named
assertion.

**Offline (`test-render.mjs`, deterministic, on the extract):** `node --check` on every module first.
- `enrol.mjs` reproduces §4.3 **exactly**: the region band table (6 bands × 3 years), 9 of 48 and 4 of 48
  flips, the six demo districts' bands and totals, the 18–299 gaps, the 13 charter flags, statewide 1–5.
- DOF: §4.2's 24 county rows exactly; band kinds (actual ≤ 2025-26, projected ≤ 2035-36, extended ≤
  2050-51).
- **T1/T2:** the extract read `Grad10` for 2025-26 and `Grade10` before; `Yes` and `Y` both count as charter.
- **T4:** the four consolidated codes are listed and not drawn; Monroe Elementary in the account fixture →
  "not matched — consolidated".
- **SR-3:** the synthetic suppressed fixture stays `suppressed` through `bandSum`, `change`, the region
  strip, the CSV and the chart; no code path subtracts a total; a customer aggregate below 11 → "fewer
  than 11 — not shown".
- **SR-6:** every series has `sourceKind`; no series mixes kinds; no computed point has a year > 2025-26;
  no function in the module returns a projection (introspection of exports + a fixture asking for 2026-27).
- **Rendered text:** every figure has a census-day or series chip; banned words absent; TK chip on TK bands.
- **Exports:** not-of-record sentence in the CSV first line and PDF footer; CSV columns exactly §5.7;
  `account_list` = `SYNTHETIC-DEMO` for demo rows.
- **Map spec:** `check-drift.mjs` OK; no `openfreemap` string; every §3 OID read, never assumed.

**Live (`test-enrol.mjs`, against the services):**
- D1–D5 and D7 answer 200 with ACAO for `http://localhost:8193`; counts, OIDs and `maxRecordCount` match
  §4.1 (drift reported, not failed).
- T1 both directions return an `error` object and the reader reports "query failed", never empty.
- The D1 item text still says "first Wednesday in October".
- D6 `HEAD` 200, 577,787 B, last-modified 28 Aug 2026 (a new series → reported as "new DOF release —
  rebuild").
- Re-measure the region 1–5 band live and print drift against §4.3.
- `cde.ca.gov` still `303` (T6) — if it opens, report "CDE files reachable — consider binding DataQuest".

**Browser (`drive.mjs`, headless Chrome over CDP 9193) — general checks:**
- First paint from the extract within 3 s warm; cold printed.
- Map-controls conformance green (§2.5 row).
- The chart card and time bar never cover the cluster or its open drawer.
- Esc order: popup → drawer → playback → Export menu → "+N more" → selected district.
- The drawer and the chart card are resizable by drag and arrow keys.
- Light ↔ dark swaps `vt-gray` ↔ `vt-gray-dark`; an explicit pick survives a theme change.
- Network log: no request to OpenFreeMap, a geocoder, `cde.ca.gov` or `dof.ca.gov` at runtime.
- No sideways scroll at 390 px; contrast ≥ 4.5:1 re-measured in both modes.
- Every §2.7 state reachable; a data file blocked → "data file missing"; screenshots of first paint, each
  break, Extended, the open basemap gallery, dark, phone — **looked at**.
- Layout is measured, not only looked at: county label boxes clear of the attribution, card, legend and cluster;
  no two chart-card SVG labels collide and no value sits on its own line; no card chip runs past the card; the
  legend fits inside the map (no clipped row); on a phone the time bar's buttons are on top, above the footer.

**Sector checks:**
- **SR-2** footer on screen and every PDF page. **SR-1** chip on every figure; time-bar ticks are census
  days. **SR-6** play past 2025-26 → districts grey, no computed line beyond the break, two breaks drawn.
- **SR-7** charter series and flag on Twin Rivers; "private and early learning — not counted here" in About.
- **SR-4** load `demo-accounts.csv` from disk → **0 requests** carry a code (every URL and body inspected);
  accounts absent from the URL.
- **SR-3** the suppressed fixture renders hatched. **SR-8** About lists the standards.

**Demo path (the three moments, in the browser):**
1. `/?demo=1` → four counties, band 1–5, playhead 2023-24, SYNTHETIC-DEMO chip on the accounts — screenshot.
2. Play to 2025-26 → strip reads 117,166 → 116,346 (−820) · TK–K +3,917 · 9 of 48; select Sacramento City
   → history 13,694 · 13,505 · 13,251 and DOF Sacramento 89,897 → 78,563; play past the break → greyed
   districts, county DOF; select Twin Rivers → charter flag 20,712 → 8,717 — screenshots.
3. Export ▾ → CSV + PDF with `demo-synthetic` in the names; the PDF text contains the title, footer, census
   day and series names — saved to `shots/`, its text layer read and its pages opened by hand.

## 7. Harvest — gaps into `strata/docs/troubleshooting.md`

Proposed entries (they reach the library in the sector merge, not from this recipe):
- **T1/T2:** CDE grade-field and `Charter` values change by year (`TK`/`GradeTK`, `Grade10`/`Grad10`,
  `Yes`/`Y`).
- **T3:** three different California K-12 totals for one census day.
- **T4:** the CDE district frame shrinks yearly, and the 2024-25 service name differs.
- **T5/T7:** charter enrolment counts to the authorising district and moves both district and DOF county
  series.
- **T8:** TK appears as its own grade from 2023-24; growth to 2025-26 is the phase-in.

- **Layout and input traps** — filed for `strata/docs/troubleshooting.md`: a line over a drag handle
  swallows the drag; the dark-mode neutral out-shouts the classes; a flex item keeps its z-index; a sticky footer
  hides the phone's first-screen controls; MapLibre labels do not avoid HTML panels; `--hide-scrollbars` hides a
  scrolling panel; a value label above its point sits on a falling line. The second occurrences (`[hidden]` vs a
  display rule, the `innerWidth` check, the WinAnsi PDF arrow) are listed there too.

**Library gap (reported, not fixed):** the registry's `TimeSlider` filters a layer by a time field; it has
no **multi-series school-year bar with labelled breaks into a second publisher's layer**. A
`census-day-bar` / "series with breaks" control is a candidate library module.

## 8. Sources

**Data.** Every layer in §3 is in `.private/data_sources/data_sources_ca.md` after the sector merge:
- D1–D5: *Education [EDU]*
- D6: *Recipe-verified external feeds — California-operated* (DOF)
- D7: *national feeds used for California*

| # | Authority |
|---|---|
| D1–D5 | California Department of Education, CDE ArcGIS services (item descriptions quoted §4.1) |
| D6 | California Department of Finance, Demographic Research Unit — K-12 Graded Enrollment Projections, 2026 Series (Aug 2026) |
| D7 | U.S. Census Bureau TIGERweb (ACS 2024 geography) |

**Standards and rules.**

| Instrument | Read on (2026-11-16) |
|---|---|
| DOF 2026 Series method page | dof.ca.gov |
| CDE Fall 1 Census Day (CALPADS) | CDE ArcGIS item descriptions (cde.ca.gov WAF-gated, T6) |
| Education Code §48000, §17620; Government Code §65995.6 | FindLaw — leginfo refused this host (403, T6); re-check on leginfo before quoting in the app |
| OPSC Form SAB 50-01 (REV 12/25) | dgs.ca.gov |
| 34 CFR §99.31 | Cornell LII |
| NCES CCD key concepts | nces.ed.gov |
| FERPA (20 USC §1232g), CCPA/CPRA | kept as rules |

**Benchmarks.** The pages listed in §1.2, read 2026-11-16.
