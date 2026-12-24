# Recipe — Development Pipeline Tracker (Real Estate)

> **State: RESEARCHED — buildable.** §§1–8 are complete; §4 carries literal probe output for every bound
> source, with twenty-two traps numbered `DP-1 … DP-22`. Probed and written **2026-09-07**. See
> [`recipes/README.md`](../../../../recipes/README.md), *"Three states, and only one is buildable"*.
>
> **§1's purpose sentence, §1.1 and the template are RULED and no longer provisional** — the category
> allocation pass ran 2026-09-02 and its rulings outrank anything a §1 might prefer. Start from the
> decision, not from a guess.
>
> **✅ GATE DISCHARGED — 2026-09-07.** This solution survived only on the condition that the study pass probe
> **California HCD Annual Progress Report** data into a **per-jurisdiction, per-stage, multi-year series**.
> **It probed, and it passed better than the condition required:** the department's own keyless ArcGIS
> feature service carries **464,059 reported rows across 521 jurisdictions and all 58 counties (2018–2021)**,
> with **entitlement, building-permit and certificate-of-occupancy dates on the same row** — so the stage lag
> is a subtraction, not a join — alongside a nine-county regional republication running to **2025**. The state
> open-data portal itself answers **HTTP 403** to a server-side request and is not the route. The solution
> does **not** return to the allocation pass.
>
> **What the §4 probe pass then changed, and it is not cosmetic.** Three findings reshaped the design after
> §1 was written, and each is carried in §§2–6 rather than footnoted. **The 464,059 rows are 313,397 distinct
> projects** — 32.5 % are a re-filing of an earlier reporting year — and de-duplicating moves the headline
> ninetieth percentile from 1,425 to **1,234 days** and cuts the jurisdictions carrying a hundred or more
> measurable projects from 83 to **62** (DP-9). **The nine-county current frame cannot measure a stage lag at
> all**: its join key is a project-*year* filing id, so its maximum measurable interval is 355 days and its
> over-two-years share is 0.0 % by construction, and the design therefore **removes the lag indicators from
> the board when that frame is selected** rather than caveating them (DP-13). And **165 of 521 filing
> jurisdictions support no timing read whatever** — San Jose files 3,248 rows and Sacramento 11,358, and
> neither carries a single row with both stage dates — so the coverage map paints **four states, not two**
> (DP-11).

> **✅ BUILT — 2026-09-07. The app is in `app/`, and this recipe has seven corrections against it.**
> Every §4 probe was re-run and reproduces exactly: 464,059 rows, 313,397 projects, p90 **1,234 d**,
> 15.0 % over two years, 29.8 % same-day, 4.9 % inconsistent, 33,179 measurable, 62/98/196/165 coverage
> states, DP-1 … DP-22 all still present. **678 assertions green** (346 live · 195 offline · 137 browser).
> The corrections, in full and with their mechanism, are in **`app/README.md` §6**; in brief:
>
> 1. **Both worked date examples are wrong.** On the stated epoch, serial `43973` is **2020-05-22** (not
>    05-23) and `43720` is **2019-09-12** (not 09-24). Neither moves a figure — a lag is a subtraction and
>    the epoch cancels — which also means **§6 check 26 is mis-stated**: a wrong epoch does *not* move
>    every figure by two days, and testing for that would mask a real defect.
> 2. **§4.8's DP-20 figures are ROW grain while §2.9 and §6 quote them as project grain.** At project
>    grain Hesperia is **236 of 236**, San Joaquin County **278 of 1,764 (15.8 %)**, and **22 of 65**
>    jurisdictions with n≥100 report zero inconsistency. The overall 1,714 / 4.9 % is unchanged.
> 3. **§2.9 says 34,893 project-grain rows; it is 34,894** (1,714 + 33,179 + 1).
> 4. **`jurisdictions.geojson` is 540 features, not 539.** 483 cities + **57** unincorporated territories:
>    San Francisco correctly gets none, but Lassen must have a polygon or §6 check 14 cannot render it as
>    DID NOT FILE.
> 5. **§2.2's `afford_level` filter has no field behind it.** No affordability column is on §3.3's
>    twelve-field allow-list, and the seven income columns are not either. The build ships **approval
>    pathway** and **structure type**, both verified and allow-listed. Affordability is not built.
> 6. **Moreno Valley's median is exactly 2,214.5 days.** §4.14 prints 2,214 (round-half-to-even); the app
>    publishes **2,215** (round-half-up). Nothing else in the demonstration read differs.
> 7. **The name join is 461 of 465 once diacritics are folded**, 460 if they are not. The five-entry alias
>    table is required either way and 18 cities genuinely filed nothing on both readings.
>
> **What shipped is the house pattern, not the React `<StrataApp>` path §5 targets** — a self-contained
> page with no bundler, where neither of §5's two reasons for React applies. The `AppLayout` of §2.2
> remains the design of record for reconciling the two. Nine core/data gaps were harvested into
> `strata/docs/troubleshooting.md` (17 entries), and four defects the harnesses found are recorded in
> `app/README.md` §6 — two of which every automated assertion missed and a screenshot caught.

**Template: `ops-command` — RULED 2026-09-02, CHANGED from `tabbed-workbench`** (released and unused in this
sector: the business is not composing your own layer view, and the library's own note says to use the
kitchen sink sparingly). **Signature loop:** header selectors (jurisdiction set · reporting cycle ·
affordability level · programme) `filter` everything → the full-width KPI strip and the stage gauges
recompute → the **slippage list re-orders**, `rowSelect → zoomTo + flash`. Widgets `map kpi gauge chart
sparkline list table filter date-filter`. Silhouette family: **dashboard** — **dark, wall mode, the sector's
only dark surface**, which is also what keeps it visually apart from the built exemplar. The KPI strip is
full-width and the map is boxed centre: **the silhouette must not be a map + side column**. Cross-sector
reuse of `ops-command` with marketing's store-network board is permitted and the content differs entirely.

**Published brief** — verbatim from `strata-website/src/pages/categories.rs`,
`Category { slug: "real-estate" }`, read 2026-09-02:

> **Development Pipeline Tracker** · متتبّع مشاريع التطوير · Status: **Soon**
> EN: "Projects from land bank through permit to delivery, on one map"
> AR: "المشاريع من بنك الأراضي إلى التصريح إلى التسليم، على خريطة واحدة."
> Standard: **Development reporting**

*The brief is quoted as published, in both languages. **The application ships English only** — ruled
by the allocation pass 2026-09-02 and binding: one language, LTR throughout, no language switcher, no
`I18nProvider` Arabic locale, no RTL mirroring and no bilingual field aliases, popup labels, legend labels,
KPI captions, chips, export headers or PDF strings. The §2 capability sweep carries the row *"i18n —
deliberately not used: English-only product decision"*; a sweep that omits the row reads as a gap, not as a
default. The Arabic name above is positioning quoted as published — it does not travel into design text, an app,
a field alias, a popup label or a presentation.*

---

## 1. Study — the business, the standards, and what the public record can and cannot answer

*Written 2026-09-07, replacing the scaffold. The purpose sentence, the buyer, the unit of answer, the
template and the collision rulings were ruled by the category allocation pass and are **not re-opened
here**. What follows is the business research behind them, the statutes this product is argued in, the
benchmarks as actually page-read on the dates given, the gate probe the allocation pass made this study
conditional on, and the **six places where the evidence reshapes the design**. Where the scaffold asserted
something this pass could not verify, it is corrected and said so.*

### 1.0 The question, the decision, the buyer, the act

**The one business question — RULED, unchanged.**

> In the jurisdictions this programme builds in, **how long does a project actually take to move from
> entitlement to permit to completion, how many never make it — and what does that do to the delivery date
> the board was given?**

**The decision it drives.** Where the next tranche of capital and attention goes, and which project to
re-phase. A programme director does not re-phase a project because it is late; they re-phase it because
the jurisdiction it sits in is slower than the plan assumed, and that is a different fact with a different
remedy. The first clause is a schedule. **The second clause is the product** — a jurisdiction's own
distribution of stage lag, measured from the state's own statutory return, which is the number the board
was never given when it approved the delivery date.

**The buyer of record — INVESTOR / DEVELOPER, picked and not split.** A programme or land director inside
a residential developer, a build-to-rent platform, a housing fund, or the development arm of a REIT:
someone who has committed a delivery date to an investment committee across several jurisdictions at once,
and who is judged on whether it holds. Not the occupier — there is no estate here to hold, cost or give
back. Not the public buyer — this app maintains no register, publishes nothing as a duty, and makes no
determination. An app built for two of the three is built for neither.

**The act it takes.** **Developer — build and deliver.** It re-phases a programme against measured
jurisdiction behaviour.

**The acts it is forbidden to take.** It is **not the publisher of record**: it maintains no permit
register, issues no determination, does not order anything by the reader's available recourse, and does not
print a statute beside each item as a device. It is **not a public capital-projects programme**: the money
in view is private, and no public scheme, budget line or ward is rendered. It is **not the lender's or
insurer's read**: it prices no construction exposure, computes no peril score, provisions nothing, and
ranks nothing by utilisation of a credit limit. And it is **not a determination** of entitlement, zoning or
CEQA status, and **not a forecast** — a point that §1.0d turns into a rule, because a delivery-date app is
one careless sentence away from selling a prediction it cannot defend.

**The unit of answer.** A **per-jurisdiction stage conversion rate and lag distribution**, applied to a
programme. Not a project bar, not a schedule and not a completion date: a distribution with a stated
denominator, and a programme read against it.

### 1.0a What the industry calls this, and what the market actually sells

The industry calls this **development pipeline tracking**, and it splits cleanly into two products that
share a name and share nothing else.

The first is **construction project intelligence** — Dodge, ConstructConnect, and more recently the permit
aggregators. It is a **lead product**. It exists so that a general contractor, a subcontractor or a
building-product manufacturer can find a project early enough to bid it. Its unit is a project record, its
value is recency and completeness, and its buyer is a salesperson. Dodge's own platform page, read
2026-09-07, names its audiences in this order: general contractors, building product manufacturers,
subcontractors, architects and engineers, distributors. **No developer is on that list**, because a
developer already knows about their own projects.

The second is **development management** — Northspyre, Rabbet, Procore and the project-controls tier. It is
a **system of record for one owner's own programme**: budgets, draws, schedules and change orders. It is
excellent at telling a developer what their own schedule says and useless at telling them whether that
schedule was ever plausible, because it holds only the customer's own history and a developer builds in
each jurisdiction too rarely to have a sample worth the name.

**The gap between them is the whole product.** The lead databases know every project and no developer's
plan; the management systems know one developer's plan and no comparison. Neither publishes the number a
programme director actually needs at re-phasing: **in this specific city, historically, how long has the
gap between an approved entitlement and an issued building permit actually been, and how much can that
number be trusted.** A city publishes its counts. It does not publish its own slippage, and it has no
incentive to.

There is one recent and serious exception, and it must be named rather than talked around: **Shovels**
computes approval and construction durations by jurisdiction from permit records at national scale. §1.0c
states exactly where that overlaps and where it does not.

### 1.0b The standards, statutes and obligations that decide the answer

**In this category the rule and the classification are the product**, and this solution is unusual in that
its stage model is not a vendor's taxonomy or a house convention. **It is a statutory return.**

**Government Code § 65400 — the annual progress report, and the source of the stage model.** Page-read on
`leginfo.legislature.ca.gov`, 2026-09-07. Every planning agency in California must **provide by April 1 of
each year an annual report** to its own legislative body, to the Office of Land Use and Climate Innovation
and to the Department of Housing and Community Development, covering the previous calendar year. Among the
things it must report is **housing production data — entitlements, permits and certificates of occupancy —
categorised by income level**, alongside progress against the regional housing need determined under
§ 65584, applications received and their approval or disapproval status, density bonus applications, and
(effective April 1, 2027) demolition and replacement housing. The report must be considered at an annual
public meeting at which the public may testify.

**That is the finding on which the whole design rests.** The three stages this application is built on —
**entitlement → building permit → certificate of occupancy** — are not invented, not borrowed from a
vendor's data model, and not a convenient simplification. They are the three categories a California
planning agency is required by statute to report, under those names, every year. A pipeline whose stages
are invented is a Gantt chart with a map behind it. **This one's stages are the statute's.**

**Government Code § 65950, the Permit Streamlining Act — the published clock the measured lag is read
against.** Page-read 2026-09-07. After the environmental step concludes, an agency must approve or
disapprove a development project within:

| Trigger | Deadline |
|---|---|
| Certification of an environmental impact report | **180 days** |
| Certification of an EIR, housing development project under § 65905.5 | **90 days** |
| Certification of an EIR, qualifying affordable housing project | **60 days** |
| Adoption of a negative declaration | **60 days** |
| Determination that the project is exempt from CEQA | **60 days** |
| Projects exempt under Public Resources Code § 21080.66 | **30 days** |

**The boundary this creates, and it is a real one.** § 65950 clocks the **approval decision**. What the
annual progress report measures is what happens **after** approval: the interval from the entitlement the
jurisdiction reported to the building permit it issued. **These are different intervals and the app must
never present one as compliance with the other.** The statutory clock belongs on the scope note as
published context — the reason stage timing is a governed thing at all — and it must not become a
per-stage compliance verdict.

**The ministerial pathways, which change how long a stage takes and are therefore a filter, not a
decoration.** **SB 35, as extended and expanded by SB 423** (Government Code § 65913.4; SB 423 signed
2023-10-11, effective 2024-01-01) creates a streamlined ministerial approval for qualifying urban infill
multifamily and mixed-use projects meeting affordability and objective-standards tests: **for projects of
150 or fewer units, a consistency determination within 60 days of application submittal and design review
complete within 90 days**, with no discretionary review and no public hearing. **AB 2011** and **SB 6**
open further ministerial paths on commercial land. The practical consequence for this application is
precise: a ministerially approved project has **no discretionary entitlement stage to lag**, and the
state's own record carries the flag — the reported field for approval under this pathway is present and
populated, and **1,935 statewide rows carry it**. A jurisdiction's lag computed without separating
ministerial approvals is a mixture of two different processes reported in one column.

**The California Building Standards Code (Title 24)** supplies the downstream sequence the permit and
certificate stages sit in — plan check, permit issue, inspection, certificate of occupancy — and **CEQA**
(Public Resources Code § 21000 et seq.) supplies the review step that § 65950's clock starts from. Both are
named as the frame; neither is bound as data.

### 1.0c The benchmarks — page-verified 2026-09-07, and what each one cannot do

*The category's internal roster was a starting list, not a finding. Each row below was opened. Where a page
could not be read, that is recorded as a failure rather than filled in from the roster.*

| Benchmark | Read on the page | What it cannot do here |
|---|---|---|
| **Dodge Construction Network — Dodge One** | Tracks commercial projects across a lifecycle from pre-planning through design, bidding and construction, with daily updates, push alerts and plain-language search, at a stated scale of 19,000+ web sources, 3,000 municipalities and 500+ field reporters. Named audiences: general contractors, building product manufacturers, subcontractors, architects and engineers, distributors. No pricing published; demo-gated | It is a **lead database**. Its page describes stage tracking but reports **no stage-to-stage duration and no jurisdiction approval lag**. Its buyer sells into projects; ours delivers them |
| **Shovels** | 170M+ building permits and 3M+ contractor records from 20,000+ jurisdictions since 2022, ~85 % of the US population, with a "Decisions" lane covering zoning changes and development-board approvals. Explicitly analyses **historical approval timelines and construction times by geography**, clickable per city, county or ZIP, to identify jurisdictions with faster and more predictable processes. Licensed API with SFTP, Snowflake, BigQuery and Databricks delivery; no public pricing | **The closest product in the market, and the honest overlap is real.** Two separations. First, it measures the **building-permit** interval — application to issue — from permit records; the interval this app measures is **discretionary entitlement approval to permit issue**, which needs the planning approval date and exists only because California compels it as a statutory return. Second, **it is licensed data we may never redistribute** — named as the incumbent and as an optional customer-supplied input, never a source |
| **CoStar** | Publishes construction pipeline aggregates: US apartment starts ~55,000 units in Q1 2026, down 73 % from the early-2022 peak; ~579,000 units under construction nationally; construction exposure as a share of standing stock by region; a separate hotel pipeline through its STR arm | **Market-grain, not jurisdiction-grain, and stock rather than transit time.** It reports how much is being built and where, never how long a named city takes to move a project between stages. It is also the licence boundary this category exists inside |
| **SF Planning — Pipeline Report and Housing Dashboard** | A quarterly snapshot of the development pipeline assembled from the building-inspection permit-tracking system and the planning department's project-tracking system; **74,888 total pipeline units as of April 2026**, of which 19,065 affordable; per-project records with address, block-lot and case number, published open | **The best public comparator in the state, and it is a stock rather than a flow.** It answers *what is in the pipeline now* for **one city**. It publishes no transit time between stages, and it compares that city to nowhere else |
| **HCD APR Dashboard** | ⛔ **Could not be page-verified.** `hcd.ca.gov` returned **HTTP 403 to a server-side fetch** on 2026-09-07, as did the whole state open-data portal (§1.0d). Recorded as the public reference tier on the strength of the statute and the underlying services, not on a page this pass read | Not claimed as verified. What **is** verified is the data behind it, and the dashboard's role in the market is to show a jurisdiction **its own counts against its housing allocation** — a compliance instrument for the publisher, not a delivery-risk instrument for the developer |
| **ConstructConnect** | ⛔ **Not page-verified** — the URL tried returned HTTP 404. Named as a roster incumbent of the same lead-database class as Dodge, on no page this pass read | Not claimed |

**The conclusion of the benchmark pass, and it survived contact.** Two whole product classes exist and
neither answers the question: the lead databases have every project and no developer, the management
systems have one developer and no comparison. One product — Shovels — genuinely computes jurisdiction
timing, from a different interval, on licensed data. **The entitlement-to-permit interval, per California
jurisdiction, from the jurisdictions' own statutory returns, is published by nobody read in this pass.**

### 1.0d THE DATA QUESTION — settled here, in §1, and not deferred

**The allocation pass made this solution conditional on one probe: can the annual progress report be turned
into a per-jurisdiction, per-stage, multi-year series? Probed 2026-09-07. It can. The gate is passed, and
it passed better than the condition required — the record carries all three stage dates on a single project
row, so the lag is a subtraction rather than a fragile cross-table join.**

**First, the route, because the obvious one is blocked.** The published CSV distribution lives on the
California open-data portal, and **that portal answers a server-side request with HTTP 403** — the dataset
page, the CKAN `package_show` API and the direct CSV download URLs all returned 403 on 2026-09-07. This is
the same portal-wide block already recorded in this repository against a different dataset, and it is now
confirmed as portal-wide rather than dataset-specific. **A browser reaches it; an application cannot.** The
usable route is the department's own ArcGIS feature services, which are keyless, queryable and
CORS-reachable, and that is what the design binds.

**Second, what the statewide record actually contains.** The department publishes the annual-report table
as a point feature service of **464,059 rows** covering **521 jurisdictions across all 58 counties**. Each
row is one reported project and carries, together on the same row: the jurisdiction and county, the
reporting year, the unit category and tenure, unit counts at each of the three stages broken out by
affordability level and deed restriction, the ministerial-approval flag, and **three stage dates —
entitlement approved, building permit issued, certificate of occupancy issued.** Measured populations:

| | Rows |
|---|---|
| Total reported project rows | **464,059** |
| Carrying an entitlement approval date | **78,381** |
| Carrying a building permit issue date | **320,881** |
| Carrying a certificate of occupancy date | **207,104** |
| **Carrying both entitlement and permit dates — the lag population** | **45,745** |
| **Carrying all three dates — the full path** | **20,157** |
| Approved under the streamlined ministerial pathway | **1,935** |

**Third, and this is the finding that reshapes the design: the naive number is wrong, and it is wrong in a
way that is invisible unless you compute it.** Parsing all 45,745 lag rows:

| Reading | Value |
|---|---|
| Rows whose stage dates could not be parsed at all | **3** |
| **Rows reporting a permit issued BEFORE the entitlement was approved** | **2,651 (5.8 %)** |
| Usable entitlement-to-permit intervals | **43,091** |
| **Reporting entitlement and permit on the identical day** | **13,023 — 30.2 %** |
| Median entitlement → permit | **41 days** |
| 25th / 75th percentile | **0 / 344 days** |
| 90th percentile | **1,425 days** |
| Share taking more than two years | **17.1 %** |
| Median entitlement → certificate of occupancy (n = 17,265) | **368 days** |
| 90th percentile, entitlement → completion | **2,469 days (6.8 years)** |

**A median of 41 days is an artefact and must never be printed as a headline.** Thirty per cent of the
population reports both dates as the same day, because for a ministerially approved project entitlement and
permit are effectively one act, and because a reporter filling in a form will copy a field. The
distribution is not one process; it is at least two processes reported in one column, and the design's job
is to separate them on screen rather than average across them. Meanwhile the 90th percentile of 1,425 days
and the 17.1 % of projects exceeding two years are the numbers a programme director actually needs, and
they survive the artefact.

**Fourth, the per-jurisdiction denominator, which is the honest limit on the whole product.** Of the
**356 jurisdictions** reporting at least one measurable interval, only **83 carry 100 or more**. Slowest by
median among those 83: Brawley 5,901 days (n=494), King City 5,131 (n=155), Imperial 3,985 (n=163),
Redding 3,003 (n=201), Moreno Valley 1,988 (n=1,714), San Juan Capistrano 1,919 (n=181), Perris 1,574
(n=406), Whittier 1,431 (n=1,677). At the other end, Bell Gardens, Fontana, Palo Alto, Los Altos and the
unincorporated territory of Santa Clara and Napa counties all return a median of **0 days**. **Neither end
should be read as speed.** A median of nearly sixteen years is a subdivision entitled long ago releasing
lots one permit at a time; a median of zero is same-day reporting. **The number this app publishes is a
distribution with its denominator and its same-day share beside it — never a single figure, and never a
league table of fast and slow cities.** That is a design rule, not a caveat.

**Fifth, the recent years, and the coverage trade this forces.** The statewide service covers
**2018–2021 only** — four years, and five years stale in 2026. The regional transportation commission for
the nine Bay Area counties republishes the same statutory return, geocoded and properly typed, as three
services — entitlements, permits and certificates — covering **2018–2025**: **21,880 entitlement rows,
69,433 permit rows and 53,051 certificate rows across 108 jurisdictions in 9 counties**, with a project-
phase field recording the furthest stage each entitled project has reached, and a parcel-number join that
was spot-checked and holds. Of the 21,880 entitlement rows, **12,627 remain at entitlement, 7,393 reached
permit and 1,860 reached certificate of occupancy** — a cohort conversion read, and one that is
**right-censored**, because a project entitled in 2025 has not yet had time to fail. The two frames answer
different halves, and **the application must carry both and stamp every number with the one it came from**:
statewide breadth on a stale window, or a current window on nine counties.

**Sixth, what is licensed inside an otherwise open lane, because it is not obvious.** The regional services
geocode by parcel identifier and expose a **Regrid** unique identifier as a field — **55,224 of 69,433
permit rows are matched by parcel number** and carry it. Regrid is a named licensed vendor in this
category's exclusion list. The position is: **the geometry the agency publishes is bound; the vendor
identifier is dropped from every popup, table and export; no Regrid attribute is re-derived; and the
dependency is named on the face of the app.** A further **4,050 rows (5.8 %) are not geocoded at all** and
render as *not mapped* — never dropped, never counted as zero. In the statewide table, **6 rows geocode
outside California entirely** and render as bad geocodes rather than being silently discarded.

**Seventh, the traps this probe already paid for, stated now so the design is built around them.**

1. **The stage dates are Excel serial numbers stored as strings.** A permit date reads `43720`, not
   `2019-09-24`. Every date is converted client-side from the 1900 serial epoch; a naive bind prints a
   five-digit integer where a date belongs.
2. **Missing dates are empty strings, not nulls.** A predicate of `IS NOT NULL` returns rows with no date
   in them; the correct test is `<> ''`. Every population count above uses the correct one.
3. **The service reports no object-id field name.** Bind read-only, and never assume the identifier.
4. **The unit-count column is misspelled in the schema** — the building-permit count is `NO_BILDING_PERMITS`.
   Bind it literally, or it returns nothing.
5. **Paging is mandatory**: 464,059 rows against a maximum record count of 2,000.
6. **Row counts and unit counts measure different things.** In the regional permit record, **28,681 rows
   are accessory dwelling units and 30,402 are single-family detached — 85 % of all rows, one unit each —
   while 3,501 rows in the five-or-more category carry 116,018 units.** A pipeline read that counts rows
   measures backyard construction; one that counts units measures multifamily. The application states which
   it counts, everywhere, and offers both.

**What is NOT obtainable, and is therefore a §1 finding rather than a probe failure.** Project cost,
internal delivery risk, financing status, contractor, construction schedule, and any developer's own
programme. None of it is published anywhere in California at any grain, and none of it can be bought and
shipped. **Cost and internal delivery risk render empty with their citation** and are never generated,
because a generated cost is the one number a board would act on. **The private programme lane is
synthetic**: its projects and stage dates are seeded from the department's own published per-jurisdiction
stage counts and lag distributions — a published aggregate, never geometry — filtered to jurisdictions that
actually filed, and labelled generated on every screen and in every export. **The benchmark it is read
against is never generated.** That is the condition that keeps something measured on screen, and it holds:
the jurisdiction lag is measured, the programme laid over it is generated and says so.

**The valuation-analogue boundary, and it is the sharpest line in this study.** The honest answer to *what
does this do to the delivery date the board was given* is **not a new delivery date**. A date this
application printed would be a forecast built on a generated programme, and it would be quoted back. So the
solution is reshaped the way a valuation solution is reshaped: **we assemble the evidence; the programme
director signs the date.** The application publishes a measured historical distribution and shows where a
programme's own assumed durations sit inside it — *half of comparable projects in this jurisdiction took
longer than N days, and one in ten took longer than M* — and it never states, implies or exports a
completion date, a probability of completion, or a schedule. **That boundary is persistent on screen and
repeated in every export.**

### 1.0e The honest scope, and the coverage that has to be stated

**The verified market is US-California, because that is where the property data is verifiable — not
necessarily where the buyer is.** A programme director in London, Riyadh or Toronto has exactly this
problem; California is where the answer can be evidenced, because California is close to unique in
compelling every one of its 500-plus planning agencies to report entitlements, permits and certificates of
occupancy annually, under one statute and in one schema. The app says so on its face.

**"California" is not a coverage claim in this category, so here is the coverage, stated as the two frames
it really is.** This application **binds no parcels** — the ruled unit of answer is a jurisdiction, not a
site — so the coverage statement is per frame and per year, printed beside the map:

- **Statewide frame: 521 jurisdictions across all 58 counties, 464,059 reported project rows, calendar
  years 2018–2021.** Jurisdictions that did not file render **NOT FILED**, never zero. Of the 356 that
  report a measurable interval, **83 reach 100 or more**, and the rest carry their thin denominator openly.
- **Current frame: 108 jurisdictions across 9 counties — Alameda, Contra Costa, Marin, Napa, San
  Francisco, San Mateo, Santa Clara, Solano and Sonoma — calendar years 2018–2025.** Everything outside
  those nine counties renders **NOT COVERED** for the recent window, never as empty ground.
- **Unincorporated territory is a reporting jurisdiction in its own right** and appears under its county's
  name. It is never folded into a city and never rendered as a gap.
- **Geocoding: 4,050 regional rows are not mapped, and 6 statewide rows geocode outside the state.** Both
  render as what they are.

**What this is not.** Not an entitlement, zoning or CEQA determination. Not a compliance finding against
any statutory deadline. Not a forecast, a completion date, a probability of delivery or a schedule. Not a
construction-exposure or credit read. Not a system of record for anybody's programme. Not a title search,
and not legal advice. **Every screen and every export says so, and every number carries its source, its
vintage and the frame it came from.**

**Identity, and the rule this study adds.** The state's record carries a street address, a current and a
prior parcel number, a local tracking identifier and a project name on every row — and **the project name
routinely carries the applicant**, sometimes a company and sometimes a natural person. On an accessory
dwelling unit or a single-family row, the street address **is** a natural person's home address, and those
two categories are 85 % of the record. The rule is therefore stronger than a field allow-list: **this
application renders no project address, no parcel number, no local tracking identifier and no project name,
anywhere — not in a popup, not in a table, not in an export.** The dropped fields are named:
`STREET_ADDRESS`, `APN`, `PRIOR_APN`, `JURS_TRACKING_ID`, `PROJECT_NAME`, and the vendor identifier
`ll_uuid`. This costs the design nothing, because the unit of answer is a jurisdiction; it is recorded here
so that a later pass cannot quietly re-add an address column to make a demo look richer.

**Licence, and the coexistence story.** The licensed vendors of this space — the permit aggregator, the
commercial-real-estate spine, the normalised parcel products — are named as incumbents and as optional
customer-supplied inputs, never shipped, mirrored or derived from. **Answering an anonymous HTTP request is
not a licence.** A developer who already licenses a permit feed pushes that extract **in** as an additional
lane; a developer who has their own programme pushes it in as the overlay that replaces the generated one.
The open frame stays open either way.

**Language.** This application ships **English only**, left-to-right throughout, with no language switcher,
no bilingual field aliases, popup labels, legend labels, indicator captions, chips, export headers or PDF
strings. Every statute, service, schema and standard this product is argued in is English, and nothing in
the verified California research surfaced an audience needing a second language. **Recorded as an
out-of-scope finding rather than a decision taken here:** if a deployment market genuinely needs one, that
is an allocation decision.

### 1.0f The number that would be NEW

Four, and the first is the one no benchmark read in this pass can produce.

**1 · The per-jurisdiction entitlement-to-permit distribution, with its denominator and its same-day cohort
separated.** Not a median: a distribution — median, upper quartile, ninetieth percentile, and the share
exceeding two years — computed from the jurisdictions' own statutory returns, printed beside **how many
measurable projects it was computed from** and **what share of those reported both dates on the same day**.
Statewide that is 43,091 usable intervals across 356 reporting jurisdictions, of which 83 carry a hundred
or more. **The lead databases do not compute it because their buyer is a salesperson. The management
systems cannot compute it because they hold one customer's history. The one product that does compute
jurisdiction timing measures the building-permit interval instead, on licensed data.** This one exists only
because a statute compels the discretionary approval date to be published.

**2 · The same-day share itself, published as a finding rather than hidden as a cleaning step.**
**30.2 % of all measurable California intervals report entitlement and permit on the identical day.** That
single number invalidates every naive median anyone would compute from this record — including the one this
application would have printed had the probe not been run. It is a real and interpretable fact: ministerial
approval collapses the two stages, and form-filling collapses the rest. No page read in this pass reports it.

**3 · The reported-consistency rate, which tells a developer whether a jurisdiction's own numbers can be
trusted.** **2,651 of 45,745 rows — 5.8 % — report a building permit issued before the entitlement that
authorised it was approved.** That is not noise to be quietly dropped; it is a per-jurisdiction quality
signal with direct operational value. A programme director reading a city's published lag needs to know
whether that city's returns are internally consistent before re-phasing a project on them. The publisher
has no reason to compute this about itself, and nobody else has.

**4 · The right-censored cohort conversion — how many entitled projects had reached permit, and how many
had reached completion, by the end of the record.** In the nine-county current frame, of 21,880 entitlement
rows, **12,627 remain at entitlement, 7,393 reached permit and 1,860 reached certificate of occupancy.**
This is the closest honest answer to *how many never make it*, and the honesty is in the label: **it is
censored, because a project entitled last year has not yet had the chance to fail**, and the application
says so beside the number rather than presenting an attrition rate it cannot support.

### 1.0g What this study reshapes in the design

*The purpose sentence, the buyer, the unit of answer, the template and the collision rulings are ruled and
stand. These six change what the build must do or say.*

1. **The headline indicator cannot be a median.** The statewide median is 41 days and it is an artefact of
   a 30 % same-day cohort. The full-width indicator strip leads with the **ninetieth percentile and the
   share exceeding two years**, and every lag figure anywhere in the application carries its **denominator
   and its same-day share** in the same visual unit. A bare median is a defect in this app, not a summary.
2. **The application carries two frames, not one, and every number is stamped with its frame.** Statewide
   breadth on 2018–2021 across 58 counties, and the current window on 2018–2025 across nine. The
   reporting-cycle selector in the header is therefore not a convenience filter — it **switches the
   coverage claim**, and the coverage line beside the map changes with it.
3. **Ministerial approval is a first-class filter, not a footnote.** The streamlined pathway removes the
   discretionary stage entirely, so a lag computed across both processes is a mixture. The header carries
   the split, and the same-day cohort is readable against it.
4. **No address, no parcel number, no project name, anywhere.** Ruled in §1.0e and repeated here because it
   is a build instruction: the identity fields are dropped at bind time, not hidden at render time, and the
   named dropped fields are listed in the data section.
5. **No delivery date is ever printed.** The programme overlay shows where its assumed durations sit inside
   the measured distribution and nothing further. There is no completion date, no probability, no schedule
   and no critical path in this application, and the boundary is persistent on screen and repeated in every
   export.
6. **Row counts and unit counts are never mixed.** 85 % of permit rows are one-unit accessory or
   single-family construction, while a 5 % slice carries most of the units. Every count in the application
   declares which it is, and the two are never summed into one figure.

### 1.1 Sibling collisions — RULED, and written out in full

*Standalone. This section names every neighbouring product this application could be confused with, the
device each one owns, and what that forbids here. Nothing below refers the reader to another file, because
a finished recipe cannot: everything a builder must respect is stated here, in words. The rulings were made
by the category allocation pass and are not re-opened; what this study adds is the evidence that the
condition one of them was made under has been discharged.*

**The ruling, restated: this solution survives, and the condition it survived on is discharged.** It was
allowed to proceed only if the statutory annual return could be probed into a per-jurisdiction, per-stage,
multi-year series — because per-city permit feeds cover one large city and carry no stage lag, and because
generating both the pipeline **and** its benchmark would leave nothing measured on screen. §1.0d discharges
that condition with measured counts: 464,059 statewide rows across 521 jurisdictions and 58 counties, with
three stage dates on a single row, plus 144,364 regional rows across 108 jurisdictions running to 2025. The
benchmark is measured. Only the private programme laid over it is generated, and it is labelled generated
everywhere it appears.

**Two options were rejected on the way here, and are named so they are not revisited.** Building this on
the one reachable city permit feed as a project map was rejected: that is a municipality's published record
with a private logo on it. Folding delivery risk into the land-acquisition sibling was rejected: that
solution's boundary is the acquisition decision, and delivery risk is entirely post-acquisition.

#### The publisher of the permit record

A neighbouring product family maintains and publishes the municipal permit and development-activity record
as a **duty**. Its reader is a resident, an applicant or a council member; its unit is an application with
a status; its act is *inform, and let the reader act on the record*.

**The axis, and it is a question rather than a colour.** That family publishes **counts**. It does not
publish **its own slippage**, and it has no incentive to. This application takes **stage conversion and lag
as a developer's delivery-risk read**; the permit record as published stays with the publisher.

**What that forbids here.** This application maintains no register and issues no determination. It renders
no application status, no applicant, no case number and no hearing date. It orders nothing by the reader's
available action, and it **does not print a statute beside each item as a device** — the statutory clock
appears once, in the scope note, as the published context that makes stage timing a governed thing, and
never as a per-stage compliance verdict or a per-rung annotation. It renders no empty rung whose own cause
is the content; where this application has nothing it says **NOT FILED** or **NOT COVERED**, which is a
coverage statement and must stay one.

#### The public capital programme

A neighbouring product in that same family maps a public authority's **own capital projects** — public
money, a published programme, a ward or district accountability. **What that forbids here:** the money in
view in this application is private, and it renders no public scheme, no budget line, no funding source, no
ward and no council district. A programme in this application is a developer's, and it is generated.

#### The sibling on the other side of the acquisition decision

A neighbouring application in this same family gates **one piece of land before it is a candidate at all**,
for a land team deciding whether to option it, walk away, or pay for an environmental site assessment. Its
criteria are binary or categorical and some are fatal; its unit is a **per-constraint finding with a
clearability state** — present, clearable, fatal, or unknowable from the public record — accumulated in a
**tray that survives navigation** against a **drawn footprint**, and exported as an unordered screening
memo with a coverage statement.

**The boundary is the acquisition decision itself: that application owns everything up to it, this one
everything after.** **What that forbids here:** this application renders no constraint verdict, no
clearability state, no fourth *unknowable from the public record* state, and no accumulating findings tray.
It offers no sketch or draw tool and queries nothing against a drawn footprint. Delivery risk is entirely
post-acquisition, and this application never reaches back across that line to screen a site.

#### The built exemplar of this product family

An application in this family is **built and live**, and it owns nine devices. **None may be reused here,
in any skin, at any scale, on any page:**

1. **The five-weight assumption rail that renormalises to 100** — a column of criterion weights where
   moving one silently rebalances the others so the set always sums to 100, and the whole application
   re-reads from it.
2. **The decomposed slate** — a ranked column of candidates where each row's score bar is broken into its
   weighted criterion contributions, read left to right inside the bar.
3. **The flip margin and its ROBUST / FRAGILE verdict** — between each adjacent pair of ranks, the smallest
   single-weight change that would reverse that pair, printed as a chip with a two-state verdict against a
   stated fragility threshold.
4. **The site dossier with its nine-bucket household-income distribution** — a per-candidate page carrying
   an income histogram in nine published buckets, a competitor table by industry code, an evidence list
   with per-source vintages and a statutory context note.
5. **The open · expand · close estate page** — the same score run over the customer's existing sites, with
   the three verbs as tabs, each carrying its own saved map state.
6. **The printable committee packet** — a modal, dark-on-white document generated from live application
   state, carrying the ranked table, each pair's flip margin, the fragility rule in words, the selected
   site's evidence and the scope disclaimer.
7. **Deep-linkable weights** — the weight set, the category and the trade-area band travelling in the URL
   so a generated packet is reproducible from its link.
8. **The incorporated-city versus unincorporated-county jurisdiction read** — resolving a point to a named
   city or, failing that, to *unincorporated — county jurisdiction*, never to a blank.
9. **Areal apportionment across partially covered tracts** — splitting a tract's population by the fraction
   of its area inside a study shape, with the alternative named as the error it is.

**Concretely, this application must not:** lead with a rail of weights; rank jurisdictions or projects by a
weighted composite score; print a sensitivity or flip margin between two ranks; generate a committee-style
decision packet as its centrepiece; run a three-verb estate page; or make a nine-bucket income histogram
its demographic device. **An export is fine; an export shaped as that packet is not.** Note the eighth
device specifically: this application never resolves a point to a jurisdiction, because the statutory
return **names its own filing jurisdiction** — including unincorporated county territory, which files in
its own right. It reads the reported name and never derives one.

**The separation from that exemplar in one line:** candidates **not yet owned** against projects **already
in a programme**. One unit is a site; the other is a jurisdiction's stage lag.

#### The estate register sibling

A neighbouring application in this family reads an organisation's owned and leased estate against a
planning horizon, repainting by tenure and by proximity to a lease or tenure event, driven by a dominant
bottom horizon bar with draggable window handles.

**An estate you hold, against projects you are building.** **What that forbids here:** **this application
never renders tenure** — not owned, not leased, not licensed, not a lease event, not a lease expiry, not a
horizon of tenure events — and that application never renders a construction stage. This application also
does not make a play-and-scrub horizon bar its protagonist: its time control selects a **reporting cycle**,
which is a statutory annual filing period, not a continuous horizon being animated.

#### The lender's and insurer's applications

A neighbouring product family is **built and live** across eleven applications, which makes any collision
there a collision with shipped software. It owns: the **per-address peril sheet** — one pin, one address, a
grid of synchronised single-peril panes each carrying its own class, its own vintage and its own dashed
line to the nearest differing boundary, assembled into a statutory-style disclosure sheet and deliberately
never averaged into one grade; the **per-asset exposure score** across perils and return periods on each
peril's own published severity rungs, with a stepper that re-scores a portfolio in place, a band-change
counter naming the movers and a per-asset decomposition; the **scenario-pathway comparison** of two synced
panes stepping a horizon with a divergence readout; and the **limit ledger**, ranking buckets by
utilisation of a board-approved line with breaches pinned to the top and the denominator always on screen.

**What that forbids here:** this application computes no peril score and no exposure band, prints no
return-period stepper, assembles no per-address hazard sheet, runs no two-pane scenario comparison, and
ranks nothing by utilisation of a limit. It takes no construction-lending and no construction-insurance
read of any kind. The regional services it binds happen to carry fire-hazard-severity and sea-level-rise
flags on every row; **those fields are deliberately not bound**, precisely because binding them would walk
this application into that family's act.

#### The brand's share question

A neighbouring product family measures a brand's share of a market against competitors, and owns the
**denominator bench** — a live share fraction as the navigation, competing register definitions as chips
above it, and the spread of every other defensible reading as a band beneath, where clicking a tick on the
band makes the whole application adopt that definition. It also owns a **store-network board** built on the
same command-centre skeleton this application uses.

**What that forbids here:** this application states no share, no share of a market and no competitor set,
and it runs no definition bench. Reusing the command-centre skeleton across the two is permitted and the
content differs entirely — that application's board is a retail network, this one's is a statutory
development record — but no board content, no share fraction and no definition chip row crosses between
them. Where this application shows a denominator it is a **measurability denominator** — how many projects
a lag was computed from — which is a coverage statement, not a share.

#### The land-use change application

A neighbouring product family owns the **from-class × to-class land-use transition matrix** — a grid of
origin classes against destination classes over successive official survey vintages, where clicking a cell
narrows the map, the table and the balance to exactly those acres, with a comparability ribbon greying the
cycles in which the classification scheme changed.

**What that forbids here, and this is a live risk in this design rather than a theoretical one.** A
three-stage conversion read — entitlement to permit to certificate of occupancy — invites exactly that
grid. **It is barred, including as an entitlement-conversion read.** This application draws no from-stage ×
to-stage matrix and uses no matrix grid as navigation. Stage conversion is rendered as **gauges and a
funnel**, read one stage at a time.

#### And the shape that would kill it

**Not a Gantt chart with a map behind it.** The protagonist is the **jurisdiction's own lag**, not the
project bar. A design in which the reader's eye lands first on a row of horizontal project bars against a
time axis has lost the product, whatever else is on the page — because at that moment the application is
displaying the customer's own generated data as its subject, and the one thing on screen that is measured
has become the background.

---

## 2. UI design spec

**Template: `ops-command`** — ruled for this solution and **binding**. There is no serialized file for this
silhouette in `strata/templates/`, so **the skeleton is written out in full below and a builder never needs
to look the id up.** Silhouette family: **dashboard**. Complexity tier: **wired** — many widgets
cross-filtering from one header.

> **The archetype, inlined so nothing has to be fetched.** An operations command board, in the lineage of a
> wall dashboard rather than a map viewer. Its shape is fixed:
>
> ```
> ┌ HEADER: selectors (category ▾ · date ▾ · number ○—○) ────────────┐
> │ KPI │ KPI │ KPI │ KPI │ KPI  (full-width strip, big numerals)     │
> ├───────────┬──────────────────────────────┬───────────────────────┤
> │ GAUGE     │                              │ LIST (latest/priority)│
> │ CHART bar │           MAP                │  • item → zoom/flash  │
> │ CHART line│      (center, boxed)         │  • item               │
> ├───────────┴──────────────────────────────┴───────────────────────┤
> │ SERIAL CHART (trend, full width)          │ TABLE (tab-stacked)  │
> └──────────────────────────────────────────────────────────────────┘
> ```
>
> Widgets: `map kpi gauge chart sparkline list table filter date-filter`. Canonical wiring: header
> selectors → `filter` on everything · map `extentChange` → `showStatistics` recompute on the indicator
> strip and the charts · chart `categorySelect` → `filter` + `flash` · list `rowSelect` → `zoomTo` +
> `flash`. **Dark theme, wall mode.** It must read as *dashboard*, never as *viewer*.
> **The indicator strip is full-width and the map is boxed centre — the silhouette must NOT be a map with
> a side column.**
>
> **This design takes the whole shape and departs from exactly one canonical wire** — the map
> `extentChange` → recompute leg, dropped for the reason in §2.6 — and it makes one substitution the
> business forces: the archetype's *latest/priority list* becomes an **exposure list of the reader's own
> programme**, because the thing this board exists to order is not an incident queue.

### 2.0 The one sentence, and the loop that is the app

> In the jurisdictions this programme builds in, how long does a project actually take to move from
> entitlement to permit to completion, how many never make it — and where does the plan's own assumed
> duration sit inside that measured distribution?

**The signature loop, in five steps.** Pick a **jurisdiction set** and a **reporting frame** in the header ·
every element on the page filters to it · the **full-width indicator strip** and the **stage gauges**
recompute, each carrying its own denominator · the **exposure list** re-orders, one row per programme
project, showing where the plan's assumed duration falls inside its jurisdiction's measured distribution ·
click a row and the map **zooms to that jurisdiction and flashes it**, and the distribution chart repaints
to that jurisdiction alone.

**The signature accent, and it is one shape:** a **short assumption marker sitting far to the left of a long
measured tail**. That gap is the product, and it is the only thing on screen allowed to look like an answer.

**The unit of answer.** A **per-jurisdiction stage lag distribution with its denominator**, and a programme
read against it. Printed as, for example: *"Moreno Valley — half of 1,120 comparable projects took longer
than 2,214 days and one in ten took longer than 5,401; 87.6 % took more than two years; 0.0 % reported both
stages on the same day. The plan assumes 540."* **Never as a completion date, never as a probability, and
never as a single number.**

**What the loop never does.** It never prints a delivery date, a probability of completion, a schedule or a
critical path. It never ranks jurisdictions against each other as fast and slow. It never draws a project
bar against a time axis. And it never renders a project point, an address, a parcel number or a project
name — see §2.7 rule 2, which is why this application binds no project geometry at all.

### 2.1 The layout skeleton, written out

```
┌──────────────────────────────────────────────────────────────────────────────────────────────────┐
│ HEADER  Development Pipeline Tracker   [programme: West Valley 2027 ▾]  [frame: STATEWIDE ▾]      │
│                                        [affordability: all ▾] [pathway: all ▾] [theme] [Print]   │
├──────────────────────────────────────────────────────────────────────────────────────────────────┤
│ NOTICE BAR  We assemble the evidence; the programme director signs the date. No completion date,  │
│             no probability, no schedule. Not an entitlement, zoning or CEQA determination.        │
│             Frame: 521 filing jurisdictions · 58 counties · reporting years 2018–2021.            │
├──────────────────────────────────────────────────────────────────────────────────────────────────┤
│  ENTITLEMENT → PERMIT      OVER TWO YEARS     SAME-DAY COHORT    REPORTED           MEASURABLE     │
│  90th percentile           15.0 %             29.8 %             INCONSISTENCY      33,179        │
│      1,234 days            4,982 of 33,179    9,884 of 33,179    4.9 %              of 313,397    │
│  ▁▂▃▅█ n=33,179 projects   ▁▂▃▅█              ← an artefact,     1,714 of 34,893    projects      │
│  356 jurisdictions          ← the number       not a speed        rows reporting     62 juris.    │
│  62 with 100 or more          that re-phases   reading            permit BEFORE      carry ≥100   │
│                                                                   entitlement                      │
├─────────────────────────┬──────────────────────────────────┬─────────────────────────────────────┤
│ THE STAGE READ          │                                  │  THE EXPOSURE LIST                  │
│ panel/left  380px       │      THE MAP (boxed centre)      │  panel/right  460px                 │
│                         │      section mode:"fixed"        │                                     │
│ ┌ CONVERSION ─────────┐ │                                  │  WHERE THE PLAN SITS INSIDE THE     │
│ │  entitlement→permit │ │ ┌ map chrome cluster, top-right ┐│  MEASURED DISTRIBUTION              │
│ │      ◕  33.8 %      │ │ │ zoom+ zoom− fit layers        ││  ┌───────────────────────────────┐  │
│ │  right-censored     │ │ │ basemap legend                ││  │ MORENO VALLEY   ⚑ GENERATED   │  │
│ │  permit→certificate │ │ └───────────────────────────────┘│  │ plan 540 d                    │  │
│ │      ◔  14.6 %      │ │                                  │  │ ├──┤·······················   │  │
│ └─────────────────────┘ │   jurisdictions, painted by the  │  │ p50 2,214   p90 5,401         │  │
│                         │   READ THEY SUPPORT — not by     │  │ n=1,120 · same-day 0.0 %      │  │
│ ┌ THE DISTRIBUTION ───┐ │   speed:                         │  │ 87.6 % took over two years    │  │
│ │ same day  ████ 29.8%│ │                                  │  ├───────────────────────────────┤  │
│ │ 1–90 d    ████ 32.0%│ │   ▓ p90 over 730 d               │  │ WHITTIER        ⚑ GENERATED   │  │
│ │ 91–365 d  ██   17.0%│ │   ▒ p90 365–730 d                │  │ plan 420 d                    │  │
│ │ 1–2 yr    █     6.3%│ │   ░ p90 90–365 d                 │  │ ├─┤·······················    │  │
│ │ over 2 yr ██   15.0%│ │   ▫ p90 under 90 d               │  │ p50 1,431   p90 1,556         │  │
│ │  ▲ plan 540 d       │ │   ⋯ thin — fewer than 30         │  │ n=793 · same-day 1.5 %        │  │
│ │  n=33,179 projects  │ │   ▨ FILED, NO MEASURABLE         │  ├───────────────────────────────┤  │
│ └─────────────────────┘ │     INTERVAL  (165 juris.)       │  │ FRESNO          ⚑ GENERATED   │  │
│                         │   □ DID NOT FILE (18 cities,     │  │ plan 180 d                    │  │
│ ┌ COST & DELIVERY ────┐ │     1 county)                    │  │ ├──────────────────────┤····  │  │
│ │ EMPTY — no open     │ │   ▪ NOT COVERED (current frame   │  │ p50 15   p90 59               │  │
│ │ California source   │ │     only: 49 counties)           │  │ n=4,262 · same-day 1.2 %      │  │
│ │ publishes project   │ │                                  │  ├───────────────────────────────┤  │
│ │ cost, financing,    │ │   NO PROJECT POINT IS DRAWN.     │  │ SAN JOSE                      │  │
│ │ contractor or an    │ │   The unit is a jurisdiction.    │  │ ⚠ FILED, NO MEASURABLE        │  │
│ │ internal schedule.  │ │                                  │  │   INTERVAL — 3,248 rows,      │  │
│ │ Never generated.    │ │                                  │  │   88 carry an entitlement     │  │
│ └─────────────────────┘ │                                  │  │   date, 0 carry both.         │  │
│                         │                                  │  │   No reading is offered.      │  │
│                         │                                  │  └───────────────────────────────┘  │
│                         │                                  │   8 programme projects · 6 read     │
├─────────────────────────┴──────────────────────────────────┴─────────────────────────────────────┤
│ THE REPORTING SERIES (full width)                    │ TABLE (tab-stacked)                        │
│  units permitted per reporting year, 1980–2020       │ [ jurisdictions ][ programme ][ coverage ] │
│  ▁▂▃▅▇█▇▆▅▄▃▂▁▂▃▅▆▇  ← measured, statewide           │  juris | n | p50 | p75 | p90 | same-day |  │
│  ── rows counted ── units counted ──  NEVER SUMMED   │  over-2yr | inconsistency | state           │
├──────────────────────────────────────────────────────────────────────────────────────────────────┤
│ FOOTER  Statewide frame: 521 jurisdictions, 58 counties, reporting years 2018–2021, 464,059       │
│  reported rows = 313,397 distinct projects (32.5 % are a re-filing of an earlier year, counted    │
│  once). Programme lane GENERATED. Cost and delivery risk EMPTY. Not a determination.              │
└──────────────────────────────────────────────────────────────────────────────────────────────────┘
```

**Responsive.** `responsive.small` collapses the middle `row` to a `column` in the order **indicator strip →
stage read → exposure list → map → series**. The indicator strip and the distribution chart carry the
signature, so they are the regions that must never fall off a phone; the map is evidence and degrades
gracefully. The bottom `row` (series + table) collapses to a column at `medium`.

**Panel sizing.** Both rails are `panel` nodes and therefore resizable by default. The stage read opens at
380 px (`minWidth` 300 — the width at which a gauge caption and its denominator still fit on two lines —
`maxWidth` 560); the exposure list opens at 460 px (`minWidth` 380 — below this the assumption marker and
the measured tail no longer render as two distinguishable lengths — `maxWidth` 680). **Nothing is
`resizable:false`**, so no lock needs a reason.

### 2.2 The AppLayout sketch

Authored as a **TypeScript object**, not a JSON file: `chart.props.onQueryData` is a function, the exposure
list's `renderItem` is a function, and the distribution is a percentile computation that no shipped widget
publishes. §5 explains the consequence. Widget types are registry keys only, with **one** bespoke widget
declared under the freestyle charter (`recipes/COMPONENT-MANIFEST.md` §10.2; the block is §2.10).

```ts
const app: AppLayout = {
  version: "1",
  theme: THEME,                                     // §2.4
  splash: {
    title: "Development Pipeline Tracker",
    body:
      "Pick a programme and a reporting frame. The board reports how long projects have actually taken " +
      "to move from entitlement to building permit in each jurisdiction the programme builds in, drawn " +
      "from the jurisdictions' own statutory annual returns, and shows where the plan's assumed " +
      "durations sit inside that measured distribution. It states no completion date, no probability " +
      "and no schedule, and it makes no entitlement, zoning or CEQA determination. The programme laid " +
      "over the measurement is GENERATED and labelled generated everywhere it appears.",
    dismissible: true, once: true,
  },
  pages: [{
    id: "board", type: "fixed",
    header: { kind: "row", gap: 12, children: [
      { kind: "widget", widget: { id: "ttl",  type: "text",
          props: { content: "Development Pipeline Tracker", as: "h3" } } },
      { kind: "widget", widget: { id: "prog", type: "menu",
          props: { items: PROGRAMMES } } },          // generated programmes; each is badged
      { kind: "widget", widget: { id: "frame", type: "menu",
          props: { items: FRAMES } } },              // STATEWIDE 2018-2021 · CURRENT 9-county 2018-2025
      { kind: "widget", widget: { id: "afford", type: "filter",
          props: { layerId: "jurisdictions",
                   fields: [{ name: "afford_level", label: "Affordability", type: "string" },
                            { name: "pathway",      label: "Approval pathway", type: "string" }] } } },
      { kind: "widget", widget: { id: "thm",  type: "theme-switch",
          props: { initial: "dark" } } },            // matches THEME.mode
      { kind: "widget", widget: { id: "prt",  type: "print",
          props: { mapId: "map", stamp: SCOPE_STAMP } } },
    ]},

    root: { kind: "column", gap: 0, children: [

      // ── THE NOTICE BAR ───────────────────────────────────────────────────────────────
      { kind: "widget", widget: { id: "notice", type: "text",
          props: { content: NOTICE, as: "p" } } },

      // ── THE FULL-WIDTH INDICATOR STRIP ───────────────────────────────────────────────
      { kind: "row", gap: 8, responsive: { small: { kind: "column" } }, children: [
        { kind: "widget", widget: { id: "k-p90", type: "kpi",
            props: { label: "Entitlement → permit, 90th percentile", unit: "days",
                     sparkline: [], status: "warn" },
            dataSource: { fromWidget: "lag-run" } } },
        { kind: "widget", widget: { id: "k-2yr", type: "kpi",
            props: { label: "Took more than two years", unit: "%" },
            dataSource: { fromWidget: "lag-run" } } },
        { kind: "widget", widget: { id: "k-same", type: "kpi",
            props: { label: "Reported both stages on the same day", unit: "%", status: "warn" },
            dataSource: { fromWidget: "lag-run" } } },
        { kind: "widget", widget: { id: "k-incon", type: "kpi",
            props: { label: "Permit reported BEFORE entitlement", unit: "%", status: "critical" },
            dataSource: { fromWidget: "lag-run" } } },
        { kind: "widget", widget: { id: "k-denom", type: "kpi",
            props: { label: "Measurable projects", unit: "" },
            dataSource: { fromWidget: "lag-run" } } },
      ]},

      // ── THE MIDDLE BAND ──────────────────────────────────────────────────────────────
      { kind: "row", gap: 0, style: { flex: "1 1 auto", minHeight: 0 },
        responsive: { small: { kind: "column" } }, children: [

        // left: the stage read
        { kind: "panel", dock: "left", title: "Stage read", width: 380, minWidth: 300, maxWidth: 560,
          children: [
            { kind: "card", title: "Conversion, right-censored", children: [
              { kind: "widget", widget: { id: "g-ent", type: "gauge",
                  props: { label: "Entitlement → permit", thresholds: [25, 60] },
                  dataSource: { fromWidget: "lag-run" } } },
              { kind: "widget", widget: { id: "g-co", type: "gauge",
                  props: { label: "Permit → certificate", thresholds: [25, 60] },
                  dataSource: { fromWidget: "lag-run" } } },
              { kind: "widget", widget: { id: "censor", type: "text",
                  props: { content: CENSORING_NOTE, as: "p" } } },
            ]},
            { kind: "widget", widget: { id: "dist", type: "chart",
                props: { charts: [DISTRIBUTION_BARS], onQueryData: queryDistribution },
                dataSource: { fromWidget: "lag-run" } } },
            { kind: "widget", widget: { id: "funnel", type: "stacked-bar",
                props: { title: "Entitled · permitted · completed", horizontal: true } } },
            { kind: "card", title: "Cost and delivery risk", children: [
              { kind: "widget", widget: { id: "empty", type: "text",
                  props: { content: EMPTY_LANE_STATEMENT, as: "p" } } },
            ]},
          ]},

        // centre: the map
        { kind: "section", mode: "fixed", style: { flex: "1 1 auto", minWidth: 0 }, children: [
          // the standard map controls: the fixed cluster (zoom in · zoom out · home | layers · basemap ·
          // legend · full screen) with a resizable Layers / Basemap drawer; no tools. `scale: true` is the
          // legacy `controls.scale` converted as-is (legacyControlsToMapControls) — the shipped board
          // draws no scale bar. The basemap follows the faint-shading pair (§2.4).
          { kind: "widget", widget: { id: "map", type: "map",
              props: { config: { $ref: "layers.json" },
                       mapControls: {
                         // map-controls 1.0.3 lists the pair's other half (vt-gray-dark) under
                         // Recommended by itself — no recommendedExtras
                         basemap: { theme: { light: "vt-gray", dark: "vt-gray-dark" } },
                         scale: true } } } },
          { kind: "widget", widget: { id: "acts", type: "data-actions", props: {} } },
        ]},

        // right: the exposure list
        { kind: "panel", dock: "right", title: "Exposure", width: 460, minWidth: 380, maxWidth: 680,
          children: [
            { kind: "widget", widget: { id: "expo", type: "table",
                props: { columns: EXPOSURE_COLUMNS, oidField: "juris_key",
                         fieldAliases: EXPOSURE_ALIASES, viewportHeight: 420 },
                dataSource: { fromWidget: "lag-run" } } },
            { kind: "widget", widget: { id: "expo-note", type: "text",
                props: { content: "8 programme projects · 6 read · 2 in jurisdictions with no " +
                                  "measurable interval. GENERATED programme.", as: "p" } } },
          ]},
      ]},

      // ── THE FULL-WIDTH SERIES AND THE TAB-STACKED TABLE ──────────────────────────────
      { kind: "row", gap: 8, style: { height: "220px" },
        responsive: { medium: { kind: "column" }, small: { kind: "column" } }, children: [
        { kind: "widget", widget: { id: "series", type: "chart",
            props: { charts: [PERMIT_SERIES], onQueryData: querySeries },
            dataSource: { layerId: "ca-permits-by-year" } } },
        { kind: "views", nav: "tabs", views: [
          { id: "v-juris", title: "Jurisdictions",
            content: { kind: "widget", widget: { id: "t-juris", type: "table",
                props: { columns: JURIS_COLUMNS, oidField: "juris_key" },
                dataSource: { layerId: "jurisdictions" } } } },
          { id: "v-prog", title: "Programme",
            content: { kind: "widget", widget: { id: "t-prog", type: "table",
                props: { columns: PROG_COLUMNS, oidField: "project_key" },
                dataSource: { layerId: "programme" } } } },
          { id: "v-cov", title: "Coverage",
            content: { kind: "widget", widget: { id: "t-cov", type: "table",
                props: { columns: COVERAGE_COLUMNS, oidField: "juris_key" },
                dataSource: { layerId: "jurisdictions" } } } },
        ]},
      ]},

      // the run itself — headless, publishes the distribution and the exposure rows
      { kind: "widget", widget: { id: "lag-run", type: "lag-run",
          props: { jurisdictionsLayerId: "jurisdictions", programmeLayerId: "programme",
                   frames: FRAME_DEFS, thinThreshold: 30, strongThreshold: 100,
                   percentiles: [25, 50, 75, 90], twoYearDays: 730 } } },
    ]},

    footer: { kind: "flow-row", gap: 8, children: [
      { kind: "widget", widget: { id: "chips",  type: "text", props: { content: "", as: "p" } } },
      { kind: "widget", widget: { id: "cover",  type: "text", props: { content: COVERAGE_LINE, as: "p" } } },
    ]},
  }],
  connections: CONNECTIONS,                          // §2.6
};
```

`lag-run` is the one bespoke widget: it holds the two frames, computes the percentile distribution over
whatever the header has selected, resolves each programme project's position inside its own jurisdiction's
distribution, and publishes both as an output source that every indicator, gauge, chart and table consumes
with `dataSource.fromWidget`. Its declaration and its named fallback are §2.10.

### 2.3 What is on screen at all times

Seven things, none dismissible, and none in the status line where load progress would overwrite them:

1. **The scope line**, in the notice bar — *we assemble the evidence; the programme director signs the
   date. No completion date, no probability, no schedule, and no entitlement, zoning or CEQA
   determination.*
2. **The frame and its coverage**, beside it — *statewide: 521 filing jurisdictions, 58 counties, reporting
   years 2018–2021* or *current: 108 jurisdictions, 9 counties, 2018–2025 — and no lag is measurable in this
   frame* (§2.6, wire 3). Switching the frame **changes the coverage claim**, visibly.
3. **Every lag figure with its denominator and its same-day share**, in the same visual unit as the figure.
   A bare median is a defect in this application, not a summary.
4. **The GENERATED badge** on every programme row, every programme point on the map, the programme tab and
   the footer. The measured benchmark is never badged, because it is measured.
5. **The empty-lane statement** — *cost, financing, contractor and internal delivery schedule: no open
   California source publishes them at any grain, and they are never generated.*
6. **The project-grain statement**, in the footer — *464,059 reported rows are 313,397 distinct projects;
   32.5 % of rows are a re-filing of a project already counted in an earlier reporting year, and are counted
   once.*
7. **The censoring note**, beside the two conversion gauges — *right-censored: a project entitled recently
   has not yet had time to fail, so this is a floor rather than an attrition rate.*

### 2.4 ThemeSpec, with its measured contrast

**Dark-first, and deliberately so.** This is the only dark surface in its product family, which is the
second thing that keeps it apart from the built site-scoring sibling — the first being that its left edge
carries a measured distribution rather than a rail of weights. A wall board of large numerals in a control
room is also what the buyer already reads. A `theme-switch` ships a full light pair and its `initial`
matches `theme.mode`.

```ts
const THEME: ThemeSpec = {
  mode: "dark",
  colors: {
    primary:   "#5AB0E8",   // the measured lag, and the building-permit stage
    secondary: "#A3B0BF",
    success:   "#4FBF8B",   // reached certificate of occupancy
    info:      "#B694E8",   // the streamlined ministerial pathway
    warning:   "#E0B45C",   // the same-day cohort — an artefact, never a speed reading
    danger:    "#F0736E",   // the reported inconsistency (a permit before its entitlement)
    light:     "#F4F6F9",
    dark:      "#0E1116",
  },
  fonts: { scale: "default" },
  variables: {
    "--strata-radius-md": "6px",
    "--strata-elevation-1": "0 1px 3px rgba(0,0,0,.45)",
    "--strata-app-bg": "#0E1116",
    "--strata-panel-bg": "#171D25",
  },
  // the catalog's faint-shading pair: the jurisdictions are a choropleth at alphas ≤ 90/255, which the
  // busy OpenStreetMap ground (osm / osm-dark, the catalog default) all but drowns
  basemap: { follow: true, light: "vt-gray", dark: "vt-gray-dark" },
};
// five states that are statements about data rather than semantic roles, so they are extra tokens:
//   --strata-entitlement  #8FA9C7 (dark) / #3F5C7D (light)   the entitlement stage
//   --strata-stalled      #E88A6A (dark) / #9A3B14 (light)   entitled, never permitted
//   --strata-generated    #D8A65B (dark) / #7A4B12 (light)   the programme lane
//   --strata-empty        #C0B49E (dark) / #5C5346 (light)   a lane with no open source
//   --strata-notfiled     #B9A99A (dark) / #5A4C40 (light)   FILED-NO-INTERVAL and DID-NOT-FILE
//   --strata-notcovered   #9AA5AF (dark) / #4C555E (light)   outside the frame's counties
```

**The two surface tokens ride in `variables`, and the fallback is named.** `colors` sets the eight
semantic roles and the compiler derives hover, active and contrast from them; the app and panel grounds
this design measures against — `#0E1116` and `#171D25` — are emitted through the structured theme's own
custom-property escape hatch. If a build finds `variables` restricted to the numeric tokens, **the named
fallback is a flat `--strata-*` map** carrying the same two values; the measured contrast is unaffected
either way, because it is a property of the hexes and not of how they are declared.

**Measured, not eyeballed.** WCAG 2.x relative-luminance contrast of every informational token against both
surfaces, in both modes. The script and its literal output are **§4, DP-19**.

| Token | DARK vs app-bg `#0E1116` | vs panel `#171D25` | LIGHT vs app-bg `#F4F6F9` | vs panel `#FFFFFF` |
|---|---|---|---|---|
| body text | 16.06 | 14.40 | 16.45 | 17.81 |
| muted / secondary | 8.57 | 7.68 | 5.91 | 6.40 |
| **primary — measured lag / permit stage** | 7.93 | 7.11 | 6.62 | 7.17 |
| **entitlement stage** | 7.81 | 7.00 | 6.38 | 6.91 |
| **certificate / delivered** | 8.25 | 7.39 | 6.03 | 6.53 |
| **entitled, never permitted** | 7.45 | 6.68 | 6.44 | 6.98 |
| **reported inconsistency** | 6.65 | 5.96 | 6.75 | 7.31 |
| **same-day cohort (the artefact)** | 9.77 | 8.76 | 6.39 | 6.92 |
| **ministerial pathway** | 7.56 | 6.77 | 7.47 | 8.09 |
| **GENERATED programme lane** | 8.58 | 7.69 | 6.82 | 7.39 |
| **EMPTY lane (no source)** | 9.24 | 8.28 | 6.98 | 7.55 |
| **NOT FILED / no measurable interval** | 8.29 | 7.43 | 7.63 | 8.26 |
| **NOT COVERED** | 7.54 | 6.76 | 7.01 | 7.59 |

**Fifty-six measurements. Every informational state clears 4.5:1 in both modes; the lowest measurement in
the set is 5.91:1.**

**The primary accent and the building-permit stage are the same hue on purpose.** The permit is the stage
this product exists to time, so it takes the accent rather than a fourth arbitrary colour, and the
entitlement and certificate stages read against it.

**The map fills are a separate set — identical in both themes, because data colour is not theme colour** —
authored as genuine ESRI `drawingInfo` at low alpha so overlapping layers stay readable. The map's classes
are **the read a jurisdiction supports**, not its speed, which is why the two non-measurable states carry
their own fills rather than a blank.

| Layer role | symbol | fill `[r,g,b,a]` | outline |
|---|---|---|---|
| p90 over 730 days | `esriSFS` | `[232, 138, 106, 90]` | `[232,138,106,220]`, width 0.9 |
| p90 365–730 days | `esriSFS` | `[224, 180, 92, 80]` | `[224,180,92,200]`, width 0.9 |
| p90 90–365 days | `esriSFS` | `[90, 176, 232, 70]` | `[90,176,232,200]`, width 0.9 |
| p90 under 90 days | `esriSFS` | `[79, 191, 139, 65]` | `[79,191,139,200]`, width 0.9 |
| thin — fewer than 30 measurable projects | `esriSFS` | `[143, 169, 199, 40]` | `[143,169,199,180]`, width 0.8, **dashed** |
| **FILED, NO MEASURABLE INTERVAL** | `esriSFS` | `[185, 169, 154, 55]` | `[185,169,154,200]`, width 0.8, **dashed** |
| **DID NOT FILE** | `esriSFS` | `[0,0,0,0]` — **unfilled** | `[185,169,154,200]`, width 0.8, **dotted** |
| **NOT COVERED** (current frame only) | `esriSFS` | `[154, 165, 175, 30]` | `[154,165,175,140]`, width 0.6 |
| programme project (GENERATED) | `esriSMSCircle`, size 12 | `[216, 166, 91, 170]` | `[216,166,91,255]`, width 2.0, **dashed** |

**Four things in that table are load-bearing.** **DID NOT FILE is unfilled and dotted** — it is an absence
of a return, not a low reading, and a fill would make it read as one. **FILED-NO-MEASURABLE-INTERVAL is
dashed and distinct from both** — a jurisdiction that filed 3,248 rows and can support no lag reading is a
different fact from one that filed nothing, and San Jose is exactly that case (§4, DP-11). **NOT COVERED is
drawn, faintly, rather than left blank** — empty ground reads as zero. And **the generated programme points
are dashed**, so a reader can tell the generated lane from the measured surface without reading a caption.
Point symbols are `esriSMSCircle` throughout, **never `esriSMSPath`**; polygon alphas are at or below
90/255 so overlapping jurisdictions stay readable.

### 2.5 Capability sweep

Every capability the component surface offers, against what this app does with it. **A reason is given for
every one left out**, so an omitted row reads as a decision rather than an oversight.

| Capability | Used? | Why |
|---|---|---|
| `map` + the standard map controls (`mapControls`) | **Yes** | The evidence surface, boxed centre. One cluster, one drawer at a time — and the drawer is **resizable** (the library grip, 260–520 px; never `resizable:false`) — MapLibre's own zoom suppressed |
| `kpi` × 5 (the full-width strip) | **Yes — the archetype's protagonist** | Leading with the **ninetieth percentile and the over-two-years share**, never a median (§1.0g rule 1). Each carries its own denominator in its own card |
| `gauge` × 2 | **Yes** | The two stage conversions, each captioned right-censored. Thresholds 25/60 |
| `chart` (bar) — the distribution | **Yes** | The five-bucket lag distribution with the plan's assumed duration marked on it. **This is where the signature accent lives** |
| `chart` (line) — the reporting series | **Yes** | Statewide units permitted per year, 1980–2020, from a properly typed published aggregate |
| `stacked-bar` | **Yes** | The entitled · permitted · completed funnel. A funnel, **never a from-stage × to-stage matrix** (§2.8) |
| `sparkline` | **Yes** | Inside two indicator cards, showing the distribution shape behind the single figure so the number is never read alone |
| `table` (the exposure list) | **Yes** | One row per programme project. It is the widget that emits `rowSelect`, which the loop needs — a `list` cannot |
| `table` (tab-stacked, ×3) | **Yes** | Jurisdictions, programme and coverage, behind a `views` tab bar — the archetype's own bottom-right region |
| `views` (tabs) | **Yes** | The tab-stacked table only. **Not** as page navigation, and never to put two frames side by side |
| `filter` (FilterPanel) | **Yes** | Affordability level and approval pathway on the jurisdictions layer, writing a real `definitionExpression`; emits `filterChange` into the chip row |
| `menu` × 2 | **Yes** | The programme selector and the frame selector in the header. The frame selector **changes the coverage claim**, which is why it is a first-class control |
| `data-actions` | **Yes** | Zoom, flash, view-in-table and **export** on the current selection. The export path, and there is no other |
| `print` | **Yes** | The map as PNG/PDF with the scope line, the frame, the coverage statement and the generated badge stamped in |
| `legend` (interactive) | **Yes** | Its classes are the eight map roles of §2.4; click hides, shift-click isolates, `Esc` clears, and it writes a real `definitionExpression`. Counts keep their denominators |
| `theme-switch` | **Yes** | `initial:"dark"` matching `theme.mode`; the basemap follows |
| `panel` (dockable, resizable) | **Yes** | Both rails. The authored width is where they open |
| `card` | **Yes** | The conversion block, the empty-lane statement |
| `flow-row` | **Yes** | The footer chip row wraps |
| `splash` | **Yes** | Carries the scope statement and the generated-lane statement on first load, `once:true` |
| `header` / `footer` app-shell | **Yes** | Header holds the programme, the frame and the two filters; footer holds the chip row and the coverage line |
| `text` | **Yes** | Every caption, the notice bar, the censoring note and the empty-lane statement |
| `placeholder` | **Yes**, as a declared fallback only | The named fallback for `lag-run` (§2.10). It does not appear in the shipped build |
| `animate` | Minimal | `fade` with a small `stagger` on the indicator strip as figures arrive. Never on the map container, and no self-running slideshow |
| **`swipe`** | No | A draggable divider comparing two surfaces is the assessment sibling's device, and comparing two frames side by side is precisely what §2.6 wire 3 forbids: the frames answer different questions and must never sit adjacent as if they were alternatives |
| **`splitter`** | No | The two rails are tool surfaces subordinate to the board, not co-equal panes, so `panel` is the right node |
| **`carto`** | No | A CARTO-style layer list with category and histogram cards is the leasing sibling's chart rail, and this board's charts are already bound to one computed output |
| **`date-filter` / TimeSlider** | No — **and this is deliberate, against the archetype** | The archetype offers a date control and the business forbids one. A **reporting cycle is a statutory annual filing period**, not a continuous horizon; a play-and-scrub bar over it is the estate-register sibling's protagonist and would also imply that a year can be part-selected. The reporting frame is a `menu`, and the year is a column |
| **`query` (where-builder)** | No | The two dimensions a reader may vary are published categories, so a `filter` with named fields is right; a free where-builder invites a cut the statutory return does not support |
| **`feature-info`** | No | There is no feature to inspect: no project point is rendered, and a jurisdiction's whole reading is already the exposure row and the distribution chart |
| **`search` / geocode** | No | The unit of answer is a **named filing jurisdiction that names itself in the return** — including unincorporated county territory, which files in its own right. Resolving a point to a jurisdiction is the built sibling's eighth device, and this application never does it |
| **`near-me` / a proximity ring** | No | Nothing here is measured from a point. There is no ring anywhere in this application |
| **`directions` / routing / drive time** | No | No travel claim is made or implied. This board runs behind a developer's perimeter; if a travel number is ever added it names a self-hosted OSRM or Valhalla and says *"car assumed"* |
| **`draw` / sketch** | No | A drawn footprint with an accumulating tray is the land-screening sibling's whole product, and it sits on the other side of the acquisition decision |
| **`measure`** | No | The only quantities here are durations and counts. A distance readout would be noise |
| **`weighted-overlay`** | No | It **is** a barred device: the five-weight rail that renormalises to 100, owned by the built site-scoring sibling |
| **`analysis` (Turf shell)** | No, as a widget | `@strata/processing`'s dissolve and difference are called **inside the build script**, to cut unincorporated territory out of each county. A programme director does not pick a geoprocessing operator |
| **`add-data`** | No | The bound sources in §3 are the product's claim. A reader who adds a layer produces a distribution this recipe has not verified |
| **`edit` / `updateRecord` / attachments** | No | Analytics only, no per-feature write path. The programme is loaded, never committed, and the app runs identically on Strata Serve and on ArcGIS because it writes to neither |
| **`share` / deep-linkable state** | No | Deep-linkable weights are a barred sibling device, and a link that reproduces someone else's programme invites a measured distribution being read against the wrong plan. The tables' own CSV is the shareable artifact |
| **A composed export document (a modal report)** | **No — deliberately** | A modal, dark-on-white document generated from live state is the built sibling's **committee packet**, and a delivery-risk memo in that shape would be the same furniture with different contents. The export here is the **tables' own CSV** plus the **map print**, both stamped with the seven permanent statements |
| **`status-bar` / `coordinates`** | No | A lasting caveat must never live where load progress overwrites it, and this app's seven permanent statements are in the notice bar and the footer |
| **`bookmarks`** | No | A saved viewpoint without a programme and a frame would restore a view and no reading |
| **`embed` / `video` / `image`** | No | Nothing here is media |
| **`page-nav` / multi-page** | No | One board, one question. A second page would be a second product |
| **`elevation`** | No | Not a terrain product |
| **`refreshIntervalSeconds` / `timer`** | No | Both frames are annual statutory returns. A ticking board would imply a currency neither source has — the statewide frame stops at reporting year 2021 |
| **`FileDataSource` (CSV/GeoJSON upload)** | **Declared, not exercised in the demo** | The path by which a developer's **real** programme replaces the generated one: a CSV of jurisdiction, project, assumed duration. Nothing posts anywhere; it is session state and clears on reload. The demo ships the generated lane and says so |
| **`RestDataSource` / `StreamDataSource`** | No | There is no live feed to poll and no API to bridge; every bound source is an ArcGIS feature service |
| **i18n / bilingual — deliberately not used: English-only product decision.** | **No** | One language, LTR throughout. No `lang-switch`, no `I18nProvider` locale, no RTL mirroring, and no bilingual field aliases, popup labels, legend labels, indicator captions, chips, export headers or PDF strings. Every instrument this product is argued in — the state Government Code, the Permit Streamlining Act, the statutory annual return and its schema — is published in English, and the buyer transacts in English |
| **3D / Scene, Survey/form** | No | On hold in core, and neither is needed |

### 2.6 Connections table

The interactivity floor is three. **This app ships twelve**, and the first five are the signature loop.

| # | from | trigger | to | action | options | User-visible behaviour |
|---|---|---|---|---|---|---|
| 1 | `prog` | `buttonClick` | `lag-run` | `filter` | `{ field: "programme" }` | Pick a programme and the exposure list rebuilds against it. Every row is badged **GENERATED** |
| 2 | `frame` | `buttonClick` | `lag-run` | `filter` | `{ field: "frame" }` | **The frame switch.** Choosing the current frame **removes the five lag indicators and the distribution chart**, replaces them with the cohort conversion, and rewrites the coverage line. It never shows a lag figure from a frame that cannot measure one (§4, DP-13) |
| 3 | `frame` | `buttonClick` | `cover` | `message` | `{ level: "info" }` | The footer coverage line changes with the frame, in words, in the same frame of the render |
| 4 | `lag-run` | `recordsChange` | `dist` | `filter` | — | The distribution chart paints the five buckets with the plan's assumed duration marked on it. **This is the signature accent** |
| 5 | `expo` | `rowSelect` | `map` | `zoomTo` | `{ layerId: "jurisdictions" }` | Click a programme row and the map frames that jurisdiction. Click again and the selection **releases** — highlight cleared, popup closed, the map stops flying |
| 6 | `expo` | `rowSelect` | `map` | `flash` | `{ layerId: "jurisdictions" }` | The jurisdiction flashes, so the row and the polygon are visibly the same object |
| 7 | `expo` | `rowSelect` | `dist` | `filter` | — | The distribution chart repaints to **that jurisdiction alone**, with its own denominator and same-day share, so the comparison against the plan is inspectable rather than asserted |
| 8 | `afford` | `filterChange` | `map` | `filter` | `{ layerId: "jurisdictions" }` | The affordability and pathway filters drive the live map through `store.setDefinition` |
| 9 | `afford` | `filterChange` | `lag-run` | `filter` | — | The whole board recomputes on the same subset, so the map and the indicators can never disagree |
| 10 | `afford` | `filterChange` | `chips` | `message` | `{ level: "info" }` | Every active filter appears in the footer chip row with an `×` and a **Clear all** |
| 11 | `map` | `featureSelect` | `dist` | `filter` | `{ layerId: "jurisdictions" }` | Click a jurisdiction on the map and the distribution chart adopts it — the same read as wire 7, reached from the other direction. Master–detail, bidirectional or not at all |
| 12 | `map` | `featureSelect` | `expo` | `filter` | — | The exposure list scopes to that jurisdiction's programme projects, or states that the programme has none there |

> **Three of these twelve depend on an emitter that is declared and not yet wired, and it is said here
> rather than discovered at runtime.** `buttonClick` exists in the trigger union and is routed by the bus,
> but **no shipped widget emits it** — the `button` and `menu` emitters are pending in core. So wires 1, 2
> and 3 are **authored declaratively and driven today by the `menu`'s own `onSelect` handler**, which calls
> `lag-run`'s honoured `filter` action through the injected bus. The behaviour is identical, the
> `connections` entries stay in the config so they light up the moment the emitter ships, and **the recipe
> does not claim a connection that never fires.** This is the second reason §5 targets the React path, and
> it is recorded in §7.

**The one canonical wire this design deliberately omits, and why.** The archetype wires map `extentChange`
→ `showStatistics` so panning recomputes the strip. **Here it would silently change the denominator.** The
population is defined by the selected programme, frame and filters; if panning re-derived it, the *33,179*
in *"one in ten of 33,179"* would move while the reader was looking at something else — and the number this
product exists to defend would become a function of the scroll wheel. **The selection defines the
population; the viewport never does**, and the footer says so.

**A second omission, and it is the sharper one.** The archetype also wires chart `categorySelect` →
`filter` + `flash`. Here the chart's categories are **the five lag buckets**, and letting a reader click
*"over two years"* to filter the map would produce a map of *slow jurisdictions* — a league table by another
route, and the thing §1.0d rules out. The distribution chart is therefore **read-only**: it emits nothing.
Every filter in this application is a **published category** — an affordability level, an approval pathway,
a reporting frame — never a bucket of a measured distribution.

**Keyboard.** `L` layers · `B` basemap · `G` legend · `F` fit to the programme's jurisdictions · `←`/`→`
step through the exposure list · `Esc` unwinds one thing at a time — **an open popup first, then an open
Layers / Basemap drawer** (the map controls), then clear the attribute filter, then the legend filter, then
release the selected programme row, then release the map selection. Both panel grips and the drawer's grip
take `←`/`→` (`Shift` for a bigger step). One layer per press (map-controls 1.0.3): the jurisdiction popup
is registered as `closePopup` and closes alone. The popup stacks above an open drawer (popup 42 > drawer 40;
cluster + grip 43); the splash sits at 60, above all of it.

### 2.7 The boundaries, restated as rules this design obeys

Not a summary of §1 — the operative list a builder checks the screen against.

1. **We assemble the evidence; the signer signs it.** No opinion of value on any property, no automated
   valuation model presented as a value, no *estimated market value* field a reader could quote. In this
   application the same rule bites on a different quantity: **no delivery date, no completion date, no
   probability of completion, no schedule and no critical path.** The application publishes a measured
   historical distribution and shows where a plan's own assumed durations sit inside it, and nothing
   further. Said in the notice bar, in the splash, and stamped into both exports.
2. **Never owner identity — and here the rule is stronger than a field allow-list.** No owner name and no
   natural person's address in any layer, popup, table, tooltip or export. The statutory return carries a
   street address, a current and a prior parcel number, a local tracking identifier and a project name on
   every row, **and the project name routinely carries the applicant** — sometimes a company, sometimes a
   natural person. On an accessory-dwelling-unit or single-family row the street address **is** a natural
   person's home, and those two categories are **87.0 % of the statewide record** (§4, DP-8). Two
   consequences, both binding: the identity fields are dropped by an explicit allow-list, **named in
   §3.3**; and **no project point is rendered anywhere in this application**, because a residential point
   at its own coordinates is an address whatever its attributes say. The unit of answer is a jurisdiction,
   so this costs the design nothing.
3. **Licensed data is named and excluded.** CoStar, LightBox, Regrid, ATTOM, Reonomy, Placer.ai,
   SafeGraph/Advan and Foursquare are named as the incumbent and as an optional customer-supplied input.
   Never shipped, mirrored, or used to derive a shipped figure. **Answering an anonymous HTTP request is
   not a licence.** This bites concretely: the regional republish geocodes by parcel and exposes a
   **Regrid `ll_uuid`** on 65,383 of its 69,433 permit rows (§4, DP-12). The agency's own geometry is read;
   **the vendor identifier is never requested, never rendered, never exported and never re-derived**, and
   the dependency is named on the face of the app.
4. **No footfall, no leakage or surplus, no sales forecast.** None of the three appears in this
   application in any form. There is no visit data, no retail receipts arithmetic and no demand model
   anywhere in it.
5. **The parcel frame is named, not assumed — and this app binds none.** There is no queryable statewide
   California parcel service. The unit of answer is a **filing jurisdiction**, so no parcel frame is
   required, and the price of that is stated on screen: this application cannot say anything about an
   individual site, and it says so. Where a jurisdiction read substitutes for a project read, the footer
   says what it costs.
6. **A ring is a labelled straight-line buffer — and there is no ring here.** No buffer, no catchment, no
   drive time and no travel number of any kind. If one is ever added it names a self-hosted routing engine
   and where it runs, and every travel number carries *"car assumed"*. Catchment figures are areally
   apportioned; **this application computes none**, because it apportions nothing.
7. **A screen, never a determination.** Not a title search, not an entitlement, zoning or CEQA
   determination, not a tax assessment of record, and not legal advice. **The statutory approval clock
   appears exactly once**, in the scope note, as the published context that makes stage timing a governed
   thing — and **never as a per-stage compliance verdict**, because the clock times the approval decision
   and what this application measures is what happens after it. Two different intervals, never presented as
   one.
8. **Analytics only — no per-feature write path.** The programme lane is **propose-only and local**: a
   loaded programme lives in session state, never posts, and clears on reload. Nothing in this application
   changes a status anywhere.
9. **On-prem behind the perimeter.** No keyed provider and no external call the app cannot make from inside
   a developer's network. Every bound source in §3 is keyless and browser-reachable with CORS verified
   under an `Origin` header (§4, DP-16); the one large read is a **build-time bake** and is named as baked.
10. **Never silently truncate.** `+N more` · `capped, not complete` · `62 of 521 jurisdictions carry 100 or
    more measurable projects` · `165 filed and support no lag reading` · `9 of 58 counties in the current
    frame`.
11. **English only.** One language, LTR throughout, and the capability sweep carries the row.
12. **Never assume the object-id field, and never assume a number is numeric.** The statewide layer
    document reports **`objectIdFieldName: null`** while carrying a field of OID type, and a
    `returnIdsOnly` response names it — read it there, never assume it (§4, DP-3). Its three stage dates
    are **Strings holding spreadsheet serial numbers**, and a lexicographic comparison silently returns a
    different count from a numeric one (§4, DP-5). Both are enforced in the build script's assertions.
13. **A generated lane is generated everywhere.** The programme is seeded from published aggregates,
    attaches to a jurisdiction rather than to any feature, and is badged **GENERATED** in the list, on the
    map, in the tab, in the footer and in both exports. **The benchmark it is read against is never
    generated**, which is the condition that keeps something measured on screen.

### 2.8 The devices this design must avoid — the build checklist

§1.1 states these in full, as prose, in this same file. What follows is the operative form a builder checks
a screen against. **None may be reused in any skin, at any scale, on any page.**

**From the built site-scoring sibling in this product family:** the five-weight assumption rail that
renormalises to 100 · the decomposed slate whose score bars break into weighted contributions · the flip
margin and its `ROBUST`/`FRAGILE` verdict · the site dossier with its nine-bucket household-income
distribution · the open · expand · close estate page · the printable committee packet · deep-linkable
weights · **the incorporated-city versus unincorporated-county jurisdiction read** — this application never
resolves a point to a jurisdiction, because the statutory return **names its own filing jurisdiction**,
including unincorporated county territory, which files in its own right · areal apportionment as a
per-candidate dossier finding.

**From the publisher of the permit record, next door:** the maintained register published as a duty · the
application status, the applicant, the case number and the hearing date · the recourse ladder, its per-rung
clock, its reachability bar and its statute printed beside each item · the empty rung that renders its own
cause as content. Where this application has nothing it says **NOT FILED**, **FILED — NO MEASURABLE
INTERVAL** or **NOT COVERED**, which are coverage statements and must stay coverage statements.

**From the public capital programme:** the public scheme, the budget line, the funding source, the ward and
the council district. The money in view here is private.

**From the land-screening sibling on the other side of the acquisition decision:** the sketch or draw tool ·
the query against a drawn footprint · the accumulating findings tray that survives navigation · the
per-constraint verdict with its four clearability states, including *unknowable from the public record* ·
the unordered screening memo.

**From the estate-register sibling:** tenure of any kind — owned, leased, licensed · a lease event or a
lease expiry · a horizon of tenure events · **the dominant bottom horizon bar with draggable window
handles**, which is why the reporting frame here is a `menu` and not a time slider.

**From the lender-and-insurer family:** the per-address peril sheet · the per-asset exposure score and its
return-period stepper · the scenario-pathway comparison · the limit ledger ranked by utilisation. Note
specifically that the regional services this application reads carry **`in_high_risk_fire`,
`fire_haz_class` and `in_slr`** on every row (§4, DP-12); **those fields are deliberately never requested**,
because requesting them is the first step into that family's act.

**From the brand's share question:** the share fraction as navigation · the denominator bench · the
competing-definition chip row · any statement of share of a market. Where this application shows a
denominator it is a **measurability denominator** — how many projects a distribution was computed from —
which is a coverage statement, not a share.

**From the land-use change application, and this is the live risk in this design rather than a theoretical
one:** the **from-class × to-class transition matrix** at any grain, **including its tempting form here —
a from-stage × to-stage grid of entitlement, permit and certificate**. It is barred. Stage conversion is
rendered as **two gauges and one funnel**, read one stage at a time, and no grid is ever the navigation.

**And the shape that would kill it: not a Gantt chart with a map behind it.** No project bar, no time axis,
no critical path, no milestone diamond. This application renders **no project geometry at all** (§2.7 rule
2), which removes the shape at the root rather than resisting it.

> **Three boundaries a builder will feel pressure on, resolved here so they are not re-argued.**
>
> **The exposure list is not the decomposed slate, and its order is not a rank.** A slate row is a
> *candidate* whose bar decomposes into weighted criterion contributions. An exposure row is a *programme
> project* carrying one assumed duration against one measured distribution, with no weight, no composite,
> no decomposition and no candidate. The list opens ordered by **how far the plan's assumption sits below
> its jurisdiction's measured distribution**, because that is what a programme director scans for — but it
> prints **no rank numeral**, names no single worst project, and the reader may re-sort by any column
> without changing what the app says. Two projects in the same jurisdiction can sit far apart on it,
> because their assumptions differ; a league table of cities could not do that.
>
> **The two gauges are not a transition matrix.** A matrix is a grid of origin classes against destination
> classes where clicking a cell narrows everything. Two gauges are two conversion rates, read
> independently, with the censoring stated on both. There is no grid, no cell, and no comparability
> ribbon.
>
> **A distribution is not a forecast.** *"Half of 1,120 comparable projects in this jurisdiction took
> longer than 2,214 days"* is a statement about a completed record. *"This project will take 2,214 days"*
> is a prediction. The application prints the first form only, always with its denominator, and there is
> no arithmetic anywhere in it that turns a percentile into a date.

### 2.9 The numbers that are new, and where they appear

**1 · The per-jurisdiction entitlement-to-permit distribution, at project grain, with its denominator and
its same-day cohort separated.** Not a median: median, upper quartile, ninetieth percentile and the share
exceeding two years, computed from the jurisdictions' own statutory returns and printed beside **how many
distinct projects it was computed from** and **what share of those reported both stages on the same day**.
Statewide that is **33,179 usable intervals across 356 jurisdictions, of which 62 carry a hundred or more**.
It lives in the indicator strip, in the distribution chart, in every exposure row and in the jurisdictions
table. The lead databases do not compute it because their buyer is a salesperson; the management systems
cannot because they hold one customer's history; the one product that does compute jurisdiction timing
measures the **building-permit** interval instead, on licensed data. This one exists only because a statute
compels the discretionary approval date to be published.

**2 · The same-day share, published as a finding rather than hidden as a cleaning step.** **29.8 % of all
measurable California intervals report entitlement and permit on the identical day** — and in individual
jurisdictions it reaches **99.5 %** (Fairfield, n=583) and **83.7 %** (San Joaquin County, n=1,486). That
single number invalidates every naive median anyone would compute from this record. It is real and
interpretable: a ministerial approval collapses the two stages, and a reporter filling in a form collapses
the rest. It appears as its own indicator card, as the first bar of the distribution chart, and as a column
in every exposure row and in the jurisdictions table.

**3 · The reported-consistency rate, which tells a developer whether a jurisdiction's own numbers can be
trusted.** **1,714 of 34,893 project-grain rows — 4.9 % — report a building permit issued before the
entitlement that authorised it was approved**, and the rate is wildly uneven: **Hesperia reports it on 472
of 472 rows, 100 %**, while 31 of the 85 jurisdictions with a hundred or more such rows report it on none.
**Ten jurisdictions carry both dates on every row and not one usable interval between them.** That is not
noise to be quietly dropped; it is a per-jurisdiction quality signal with direct operational value, and the
publisher has no reason to compute it about itself. It is an indicator card, a column, and a badge on any
exposure row whose jurisdiction exceeds a stated threshold.

**4 · The measurability map — four coverage states, not two.** **Of 521 filing jurisdictions, 62 carry 100
or more measurable projects, 98 carry 30–99, 196 carry 1–29, and 165 filed and carry none at all.** The
last bucket is the finding: **San Jose files 3,248 rows, 88 of them carrying an entitlement date, and not
one carrying both** — and Sacramento files 11,358 rows and reaches zero the same way. The largest cities are
the worst covered. Every published comparison of California jurisdictions this pass could find reports
counts and is silent about which of them can support a timing read at all. This application paints the
answer on the map as its own class, distinct from *did not file* and from *not covered*, and refuses to
print a distribution where there is none.

**5 · The right-censored cohort conversion — how many entitled projects had reached permit, and how many
had reached completion, by the end of the record.** In the nine-county current frame, of **21,880
entitlement rows, 12,627 remain at entitlement, 7,393 reached permit and 1,860 reached certificate of
occupancy**, and the per-year cohorts run from **21.8 % reaching permit for the 2018 cohort to 37.4 % for
the 2025 cohort** — which is not an improvement, it is the censoring. This is the closest honest answer to
*how many never make it*, and the honesty is in the label: it is a **floor**, because a project entitled
last year has not yet had the chance to fail, and the application says so beside the gauges rather than
presenting an attrition rate it cannot support.

**A sixth reading was available and is deliberately declined.** The percentile thresholds and the
thirty-project floor are both conventions, and it would be straightforward to report how far either must
move before the exposure order changes. **That is a sensitivity-of-ranking device and it belongs to the
built sibling in this product family.** It is not taken here in any skin. The thresholds are instead
**stated once, printed in the footer, and carried into both exports.**

### 2.10 New widget — `lag-run` (freestyle charter §10.2/§10.3)

| | |
|---|---|
| **Registry key** | `lag-run` |
| **Purpose** | Headless. Holds the two reporting frames, computes the percentile distribution of entitlement-to-permit lag over whatever the header has selected, resolves each programme project's position inside its own jurisdiction's distribution, and publishes both as an output data source |
| **Props** | `jurisdictionsLayerId` · `programmeLayerId` · `frames` (each frame's counties, reporting years, sources and **whether it can measure a lag at all**) · `thinThreshold` (30) · `strongThreshold` (100) · `percentiles` (`[25,50,75,90]`) · `twoYearDays` (730) — carried as props so the thresholds that produced the reading can be printed on screen rather than buried in a build script |
| **Emitted triggers** | `recordsChange` only, with its own `id` as the source |
| **Honoured actions** | `filter` — from the programme menu, the frame menu, the attribute filter, the exposure list and the map's `featureSelect` |
| **`dataSource` shape** | Consumes `jurisdictions` and `programme` through the injected `store`; publishes two record sets. Per jurisdiction: `{ juris_key, juris_name, county, n_projects, p25, p50, p75, p90, same_day_share, over_2y_share, inconsistency_rate, read_state }`. Per programme project: `{ project_key, juris_key, assumed_days, plan_percentile, read_state, generated: true }` |
| **Drives the map** | Only through `store.setDefinition` on the `jurisdictions` and `programme` layers. Never by ad-hoc map calls |
| **Visual contract** | Renders one `--strata-*`-styled status line naming the frame, the population and the thresholds, and nothing else |
| **Fallback** | **`placeholder`**, labelled `computeLagDistribution(frame, selection)`. The layout validates and the board renders with empty indicator cards carrying *"the distribution did not compute"* — a visible gap, never a silent zero |

**Why an existing widget cannot do it.** `kpi` and `gauge` take a live `stat: { field, op }` and the shipped
operations are `count | sum | avg | min | max`. **A percentile is not among them**, and the headline figure
of this application is a ninetieth percentile over a dynamically selected subset. `chart`'s `histogram` kind
auto-bins a field but publishes no summary, and `carto` counts features of one layer by one field. None can
express *"the ninetieth percentile of a computed interval, over the projects of the jurisdictions currently
selected, with the same-day cohort counted separately"*. §7 records the generic form as a candidate for
core: a **percentile statistic** on the `stat` contract would remove most of this widget.

---

## 3. Data sources

Every row below was reached **anonymously, keyless, from a browser Origin**, and each carries the trap that
would break it. **Four sources are bound live, three are read at build time, one artifact is derived and one
is generated.** Nothing in this section is a catalogue claim: every field name and every count appears in a
literal response in §4.

### 3.1 The bound, baked, derived and generated sources

| # | Layer | Role in the app | Authority | Fields used | Vintage | Licence posture | The trap |
|---|---|---|---|---|---|---|---|
| 1 | **`TableA2`** — 464,059 reported rows, 521 jurisdictions, 58 counties | **The measured distribution.** Read at build time; every lag figure in the application comes from here | California Department of Housing and Community Development, ArcGIS Online org `r537NjmK7zG2SbB9` | `JURS_NAME` · `CNTY_NAME` · `YEAR` · `ENT_APPROVE_DT` · `BP_ISSUE_DT` · `CO_ISSUE_DT` · `APPROVE_SB35` · `UNIT_CAT_DESC` · `TENURE` · `NO_ENTITLEMENTS` · `NO_BILDING_PERMITS` · `UniqueID` *(build-time key only)* | **Reporting years 2018–2021** — four years, five years stale at probe | `copyrightText` is an **empty string**. A statutory return published by the department that collects it; treated as a public record, read and never redistributed as a dataset | **Five traps in one layer.** The layer document reports **`objectIdFieldName: null`** while carrying an OID-typed field (DP-3). The three stage dates are **Strings holding spreadsheet serial numbers** — `43720`, not `2019-09-24` (DP-4) — and a lexicographic `WHERE` returns a different count from a numeric one (DP-5). Missing dates are **empty strings, not nulls**: `IS NOT NULL` returns all 464,059 rows (DP-6). The permit-count column is **misspelled `NO_BILDING_PERMITS`** (DP-7). And **464,059 rows are 313,397 distinct projects** — `UniqueID` + `YEAR` is the row key, `UniqueID` alone is the project key (DP-9) |
| 2 | **`mtc_apr_entitlements_2026`** — 21,880 rows, 108 jurisdictions, 9 counties | **The current frame's cohort conversion.** Bound live, **aggregate queries only** — `groupByFieldsForStatistics`, never `returnGeometry` | Metropolitan Transportation Commission / ABAG, org `i2dkYWmb4wHvYPda` | `juris_name` · `cnty_name` · `year` · `project_phase` · `is_mapped` · `geocode_type` · `rhna_cycle` · `no_entitlements` · `unit_cat` | **2018–2025**, `report_last_updated` = **2026-08-12** on every row | `copyrightText` empty. The same statutory return, republished with better hygiene | **`issue_date` is a name trap.** It is not the entitlement date — it is the date of the **furthest stage the project reached**, so `issue_date − ent_approve_dt1` is zero on every still-at-entitlement row (DP-14). And **`apr_uuid` is a project-YEAR filing id, not a project id**: every joined permit row carries the same reporting year as its entitlement row, so **this frame cannot measure a lag longer than one reporting cycle** (DP-13) |
| 3 | **`mtc_apr_permits_2026`** — 69,433 rows | The current frame's permit counts and the rows-versus-units split | as above | `juris_name` · `year` · `project_phase` · `no_building_permits` · `unit_cat` · `is_mapped` | as above | as above | **4,050 rows (5.8 %) are `NOT_GEOCODED`** and render as *not mapped*, never dropped and never counted as zero. **55,224 rows carry a licensed vendor identifier** (DP-12) |
| 4 | **`mtc_apr_certificates_2026`** — 53,051 rows | The current frame's completion counts | as above | `juris_name` · `year` · `no_other_forms_of_readiness` · `unit_cat` · `is_mapped` | as above | as above | 2,618 rows not geocoded. Same vendor identifier posture |
| 5 | **`CA_Permit_Data_by_Year`** (`Sheet1`) — 41 annual rows | **The reporting series** at the foot of the board, and **the published aggregate the generated programme is seeded from** | California HCD, org `r537NjmK7zG2SbB9` | `Year` · `Total_Units` · `Single_Family` · `Two_Unit` · `Three_Four_Unit` · `Five_Plus_Unit` · `Multi_Family_Sum` | **1980–2020**, statewide | Public record | Served as a **table**, not a layer — `layers[]` is empty and `tables[0]` is `Sheet1`. Expect no geometry, and bind the table id. `objectIdFieldName` is **null**; the OID column is `FID` |
| 6 | **`California_Incorporated_City_Boundaries`** — 483 polygons | City geometry for the jurisdiction frame. Read at build time | CAL FIRE, org `jUJYIo9tSA7EHvfZ` | `CITY` · `COUNTY` | Current | Agency layer | **The name join is 460 of 465, not 465 of 465.** Five filing jurisdictions carry a different published spelling — `ANGELS CAMP`/`ANGELS`, `CARMEL`/`CARMEL-BY-THE-SEA`, `CATHEDRAL`/`CATHEDRAL CITY`, `SAINT HELENA`/`ST. HELENA` and `LA CANADA FLINTRIDGE`/`LA CAÑADA FLINTRIDGE`, **which differs by a diacritic**. A naive join renders five real filers as blank ground (DP-10) |
| 7 | **`Boundaries/CA_Counties`** — 58 polygons | County geometry, and the base from which unincorporated territory is cut. Read at build time | California state geoportal, `services.gis.ca.gov` | `County` · `FIPS` | Current | Agency layer | The name column is **`County`** (mixed case), **not `POLYGON_NM`** — bind the wrong one and every group-by silently splits. `objectIdFieldName` null; `maxRecordCount` **1000** |
| 8 | **`jurisdictions.geojson`** — 539 polygons (483 cities + 56 unincorporated county territories) | **The map, and the source of every per-jurisdiction figure.** Baked by the build script | **Derived here**, from sources 1, 6 and 7 | `juris_key` · `juris_name` · `county` · `n_projects` · `p25` · `p50` · `p75` · `p90` · `same_day_share` · `over_2y_share` · `inconsistency_rate` · `read_state` | Inherits 2018–2021 from source 1 | Derived from public records; rebuilt from the live services by anyone who runs the build | **Unincorporated territory is a filing jurisdiction in its own right** and is cut as `county − union(its cities)`. It is never folded into a city and never rendered as a gap. **Lassen County filed nothing; San Francisco is a consolidated city-county** and correctly has no separate unincorporated polygon (DP-10) |
| 9 | **`programme.geojson`** — 8 points | **The GENERATED programme lane.** One point per programme project, at its jurisdiction's label point | **Generated here**, seeded from sources 1 and 5 | `project_key` · `juris_key` · `assumed_days` · `unit_cat` · `generated` | Seeded from 1980–2020 published aggregates and the 2018–2021 per-jurisdiction stage counts | Not a dataset. An app artifact, badged generated wherever it appears | **It attaches to a jurisdiction, never to a parcel, an address or a point of its own**, which is what stops it attaching to the wrong feature. It is drawn dashed, badged **GENERATED**, and **no measured figure is ever computed from it** |
| 10 | **Basemap — OSM Gray / OSM Gray Dark (VersaTiles), `vt-gray` / `vt-gray-dark` from the `@strata/map-controls` catalog** | The ground — the faint-shading pair, quiet enough for a low-alpha choropleth | VersaTiles, OpenStreetMap contributors, ESA WorldCover | — | Continuously updated OSM vector tiles | Keyless, ODbL data, tagged commercial-ok | **"Keyless" is a behaviour.** Verified as one in the live suite: both styles parse as styles, every host they delegate to (tiles, glyphs, sprite) answers without a key, no URL carries a query string, and two different vector tiles differ in bytes (DP-18). OpenFreeMap is no longer offered (on the catalog deny-list) |

**Coverage, stated as counts rather than as a claim.** The application carries **two frames and they answer
different halves of the question**, which is why every figure on screen is stamped with the frame it came
from:

- **Statewide frame — 521 filing jurisdictions across all 58 counties, reporting years 2018–2021.**
  464,059 reported rows = **313,397 distinct projects**. Of the 483 incorporated cities, **465 filed and 18
  did not**; of the 58 counties, **56 filed for their unincorporated territory** (Lassen did not; San
  Francisco is a consolidated city-county and correctly files once). Measurable entitlement-to-permit
  intervals exist for **356 jurisdictions**: **62 carry 100 or more, 98 carry 30–99, 196 carry 1–29, and
  165 filed and carry none at all.**
- **Current frame — 108 jurisdictions across 9 counties (Alameda, Contra Costa, Marin, Napa, San
  Francisco, San Mateo, Santa Clara, Solano, Sonoma), reporting years 2018–2025.** 21,880 entitlement rows,
  69,433 permit rows, 53,051 certificate rows. **This frame carries no lag at all** — §3.2 says why — so it
  supplies the cohort conversion and the counts, and the lag indicators are **removed from the board**, not
  filled with a stale figure, when it is selected. Everything outside those nine counties renders
  **NOT COVERED**.
- **Geocoding.** 4,050 current-frame permit rows and 910 entitlement rows are `NOT_GEOCODED` and render as
  *not mapped*. **Six statewide rows geocode into Puerto Rico** (five El Dorado County, one Santa Cruz
  County) and are reported as bad geocodes rather than silently discarded — which also means the map is
  **never fitted to the layer's own extent**, because that extent reaches −65.93 / 18.35.

### 3.2 The two frames, and why only one of them can time anything

**This is the finding that most shapes the build, and it was earned in §4 rather than assumed.**

The statewide return puts **all three stage dates on a single project row**. A project entitled in 2011 and
permitted in 2019 is reported in the 2019 annual report carrying both dates, so the interval is a
subtraction and there is no upper bound on it — the longest measured is **22,033 days**.

The regional republish splits the same return into **three services**, and its join key `apr_uuid`
identifies a **project-year filing**, not a project. Probed directly: **all 9,046 entitlement-to-permit
joins carry a year difference of exactly zero** (§4, DP-13). A project whose permit landed in a later
reporting cycle has an entitlement row in one service and a permit row in another **with a different
`apr_uuid`**, and nothing joins them. The consequence is precise and fatal for a timing read: the current
frame can only see projects that moved through both stages **inside one annual report**, so the population
it offers is exactly the fast projects — and the median it yields, **6 days over 8,863 intervals with a
maximum of 355**, is a survivorship artefact of the reporting structure rather than a measurement of
anything.

**So the frames are given different jobs and the application says so on screen.** The statewide frame is
the **only** source of a lag figure. The current frame supplies the **right-censored cohort conversion**
(21,880 entitlement rows: 12,627 still at entitlement, 7,393 reached permit, 1,860 reached certificate),
the recent counts, and the rows-versus-units split. Selecting it **removes the five lag indicators and the
distribution chart from the board**, replacing them with the conversion read and a line saying why. A
figure that cannot be measured is never rendered stale, and it is never rendered as zero.

### 3.3 The allow-list — the fields that are dropped, by name

The statutory return publishes **52 fields** and the build script requests **twelve**. `outFields=*` never
appears in any request, and `layerDefinition.fields` in `layers.json` is the allow-list that enforces it on
every bound layer.

| Dropped | Why |
|---|---|
| **`STREET_ADDRESS`** / `street_address` | On an accessory-dwelling-unit or single-family row this **is** a natural person's home address, and those two categories are **87.0 % of the statewide record**. Never requested, never rendered, never exported |
| **`APN`** and **`PRIOR_APN`** / `apn`, `prior_apn`, `apn_standardized` | A parcel number resolves to a single property and, with the public roll, to its owner. The unit of answer is a jurisdiction, so none is needed |
| **`PROJECT_NAME`** / `project_name` | **It routinely carries the applicant** — sometimes a company, sometimes a natural person |
| **`JURS_TRACKING_ID`** / `jurs_tracking_id` | A local case number: the publisher-of-record's device, and this application maintains no register |
| **`UniqueID`** | **An identity field disguised as a key.** Its values are the jurisdiction name concatenated with the street address and unit number — `MCFARLAND1020 Kendrea St #44`. It is used **once, inside the build script**, to collapse 464,059 rows to 313,397 distinct projects, and it is **never written into any artifact, rendered, or exported** |
| **`ll_uuid`** | The **Regrid** identifier on 65,383 of 69,433 current-frame permit rows. A named licensed vendor: never requested, never rendered, never exported, and no attribute is re-derived from it |
| **`address_standardized`**, **`apr_uuid`** | A standardised address is still an address. `apr_uuid` is a filing key with no reader value and, per §3.2, is not even a reliable project key |
| **`in_high_risk_fire`, `fire_haz_class`, `in_slr`** | Present on every current-frame row and **deliberately never requested**: a hazard read on a development pipeline is the lender-and-insurer family's act, and binding these fields is the first step into it |
| `NOTES`, `FIN_ASSIST_NAME`, `DR_TYPE`, `NO_FA_DR`, `TERM_AFF_DR`, `DEM_*`, `INFILL_UNITS`, `historic_sites`, `density_bonus_*`, `in_toc`, `in_pda`, `in_gg`, `gg_category`, `in_ugb` | Free text, financing-programme names, demolition detail and regional-planning flags. None bears on stage timing, and each is a surface a later pass could mistake for content |

**No county assessment roll, no parcel layer and no recorder feed is bound at all**, so the twelve
owner-identity fields one California county publishes on its parcels never come near this application. That
is a property of the design, not a filter applied to it.

### 3.4 The lanes with no source, rendered empty with their citation

**Four, and each is a design input rather than a missing feature.**

| Lane | Status | What the app shows |
|---|---|---|
| **Project cost, budget, draw schedule** | **No open California source publishes it at any grain.** The commercial products that hold it are development-management systems holding one owner's own books | **EMPTY, with its citation.** The card names the absence in words. **It is never generated** — a generated cost is the one number a board would act on |
| **Financing status, lender, capital stack** | Same. Private, and inside the developer's own systems | **EMPTY, with its citation** |
| **Contractor, construction schedule, critical path** | Same. The lead databases sell a project record to a bidder; none publishes a schedule, and none is redistributable | **EMPTY, with its citation.** There is no bar chart, no milestone and no critical path anywhere in this application |
| **Internal delivery risk, and any completion date** | **Excluded by rule, not by absence.** A delivery date built on a generated programme would be quoted back | **NEVER COMPUTED.** The application prints a measured distribution and where a plan's assumption sits inside it, and stops there. Said in the notice bar, in the splash and in both exports |

### 3.5 The synthetic lane, against the four conditions

The category boundaries permit a proprietary lane to ship **synthetic** under four conditions, all four.
**This application exercises exactly one lane and it meets all four.**

| Condition | How the programme lane meets it |
|---|---|
| **Seeded** | A fixed seed, written into `programme.geojson` and printed in the footer, so every run of the build produces the same eight projects and a reader can reproduce the demo exactly |
| **Derived from published aggregate figures, never from geometry** | The unit mix comes from **`CA_Permit_Data_by_Year`** — 41 years of statewide permit totals by structure type, a published aggregate — and the assumed durations from the **per-jurisdiction stage counts of the statutory return itself**. No geometry is consulted: a generated project's point is its **jurisdiction's label point**, computed after the project exists, never the other way round |
| **Filtered so it cannot attach to the wrong feature** | Every generated project attaches to a **filing jurisdiction**, and only to one that actually filed. It carries no parcel number, no address and no coordinates of its own, so **there is no feature for it to attach to wrongly.** It is also excluded by construction from the two jurisdictions in the demo set that carry no measurable interval — those rows render *no reading is offered* instead |
| **Labelled on screen as generated, wherever it appears** | Badged **GENERATED** in every exposure row, on every map point (dashed, in the generated token), on the programme tab, in the splash, in the footer, in the CSV header and on the printed map |

**And the condition behind the conditions holds: the benchmark is never generated.** Every lag figure, every
percentile, every denominator, every same-day share and every conversion rate on this board is measured from
a statutory return. **The only generated quantity in the application is the plan's own assumed duration**,
which is the developer's number in the first place — and in a real deployment it arrives as an upload and
replaces the generated one entirely. We never ship their data and they never lose it.

---

## 4. Verify each URL first (terminal)

**Probed 2026-09-07. Every block below is literal terminal output from this pass** — nothing is quoted from
a catalogue, nothing is cited to another file, and nothing is paraphrased. Twenty-two traps are numbered
`DP-1 … DP-22` and §§5, 6 and 7 cite them by number.

```bash
HCD=https://services6.arcgis.com/r537NjmK7zG2SbB9/arcgis/rest/services
MTC=https://services3.arcgis.com/i2dkYWmb4wHvYPda/arcgis/rest/services
CFR=https://services1.arcgis.com/jUJYIo9tSA7EHvfZ/arcgis/rest/services
GIO=https://services.gis.ca.gov/arcgis/rest/services
```

### 4.1 The obvious route is blocked — DP-1

The published CSV distribution of this return lives on the state open-data portal. It is not the route.

```bash
curl -s -o /dev/null -w '%{http_code}' \
  "https://data.ca.gov/api/3/action/package_show?id=housing-element-annual-progress-report-apr-data-by-jurisdiction-and-year"
curl -s -o /dev/null -w '%{http_code}' \
  "https://data.ca.gov/dataset/housing-element-annual-progress-report-apr-data-by-jurisdiction-and-year"
```

```
403      17 bytes
403      17 bytes
```

> **DP-1 — the state open-data portal answers a server-side request with HTTP 403 and a 17-byte body**, on
> both the CKAN API and the dataset page. A browser reaches it; an application cannot. This is portal-wide
> rather than dataset-specific, and it is why this design binds the department's own ArcGIS services
> instead. **Re-confirmed on this date; recorded previously against a different dataset.**

### 4.2 Identity — read, never assumed — DP-2 · DP-3

```bash
curl -s "$HCD/TableA2/FeatureServer/0?f=json"
```

```
name= TableA2 | type= Feature Layer | geomType= esriGeometryPoint
oidFieldName= None | globalId= ''
maxRecordCount= 2000 | supportsPagination= True
extent wkid= {'wkid': 4326, 'latestWkid': 4326}
copyrightText= ''
nFields= 52
  OBJECTID              esriFieldTypeOID
  JURS_NAME             esriFieldTypeString
  CNTY_NAME             esriFieldTypeString
  YEAR                  esriFieldTypeInteger
  PRIOR_APN             esriFieldTypeString
  APN                   esriFieldTypeString
  STREET_ADDRESS        esriFieldTypeString
  PROJECT_NAME          esriFieldTypeString
  JURS_TRACKING_ID      esriFieldTypeString
  UNIT_CAT_DESC         esriFieldTypeString
  TENURE                esriFieldTypeString
  VLOW_INCOME_DR … ABOVE_MOD_INCOME          esriFieldTypeInteger  (7 income columns)
  ENT_APPROVE_DT        esriFieldTypeString
  NO_ENTITLEMENTS       esriFieldTypeInteger
  BP_VLOW_INCOME_DR … BP_ABOVE_MOD_INCOME    esriFieldTypeInteger  (7 income columns)
  BP_ISSUE_DT           esriFieldTypeString
  NO_BILDING_PERMITS    esriFieldTypeInteger
  CO_VLOW_INCOME_DR … CO_ABOVE_MOD_INCOME    esriFieldTypeInteger  (7 income columns)
  CO_ISSUE_DT           esriFieldTypeString
  NO_OTHER_FORMS_OF_READINESS  esriFieldTypeInteger
  EXTR_LOW_INCOME_UNITS esriFieldTypeInteger
  APPROVE_SB35          esriFieldTypeString
  INFILL_UNITS          esriFieldTypeString
  FIN_ASSIST_NAME       esriFieldTypeString
  DR_TYPE               esriFieldTypeString
  NO_FA_DR              esriFieldTypeString
  TERM_AFF_DR           esriFieldTypeInteger
  DEM_DES_UNITS         esriFieldTypeInteger
  DEM_OR_DES_UNITS      esriFieldTypeString
  DEM_DES_UNITS_OWN_RENT esriFieldTypeString
  NOTES                 esriFieldTypeString
  UniqueID              esriFieldTypeString
  Longitude             esriFieldTypeDouble
  Latitude              esriFieldTypeDouble
```

```bash
curl -s "$HCD/TableA2/FeatureServer/0/query?where=1%3D1&returnCountOnly=true&f=json"
```

```
{"count":464059,
 "extent":{"xmin":-124.35645720999996,"ymin":18.346350000000029,
           "xmax":-65.934459999999945,"ymax":41.999531985000033,
           "spatialReference":{"wkid":4326,"latestWkid":4326}}}
```

> **DP-2 — the extent is geographically impossible for a California layer.** `xmax −65.93, ymin 18.35`
> reaches Puerto Rico, so a map fitted to this layer's own extent zooms to the Atlantic. **Never fit to the
> layer extent**; frame on a California extent and report the rows that fall outside it (§4.9).
>
> **DP-3 — the layer document reports `objectIdFieldName: null` while carrying an OID-typed field.** Never
> assume it from the field list. A `returnIdsOnly` query **names it in the response**, which is the safe
> read:
>
> ```
> returnIdsOnly (unbounded) -> ids returned 78381 | objectIdFieldName in response: 'OBJECTID'
> ```

### 4.3 The stage dates are Strings holding spreadsheet serials — DP-4 · DP-5 · DP-6

```bash
curl -s "$HCD/TableA2/FeatureServer/0/query?where=ENT_APPROVE_DT%20%3C%3E%20''&outFields=ENT_APPROVE_DT,BP_ISSUE_DT,CO_ISSUE_DT&returnGeometry=false&resultRecordCount=8&f=json"
```

```
sample raw date triples (ENT, BP, CO):
   ('43973', '43973', '44541')
   ('43973', '43973', '44541')
   ('44320', '44320', '44519')
   ('44320', '44320', '44519')
   ('44244', '44244', '44391')
   ('44244', '44244', '44391')
   ('44236', '44236', '')
   ('44257', '44257', '')

shape of the value, over all 45,745 rows carrying both an entitlement and a permit date:
  ENT_APPROVE_DT {'digits(5)': 45744, 'digits(6)': 1}
  BP_ISSUE_DT    {'digits(5)': 45745}
  CO_ISSUE_DT    {'empty': 25588, 'digits(5)': 20157}
```

> **DP-4 — every stage date is a String holding a spreadsheet serial number.** `43973` is 2020-05-23 on the
> 1900 serial epoch (day 0 = 1899-12-30, carrying the 1900 leap-year bug). A naive bind prints a five-digit
> integer where a date belongs, and no server-side date filter or date sort is available on any of the three
> columns.

```bash
# lexicographic vs numeric, on the same column
.../query?where=ENT_APPROVE_DT <> '' AND ENT_APPROVE_DT > '44000'                 &returnCountOnly=true
.../query?where=ENT_APPROVE_DT <> '' AND CAST(ENT_APPROVE_DT AS INTEGER) > 44000  &returnCountOnly=true
```

```
ENT_APPROVE_DT > '44000'                       -> {"count": 32874}
CAST(ENT_APPROVE_DT AS INTEGER) > 44000        -> {"count": 32875}
```

```bash
.../query?where=ENT_APPROVE_DT <> ''&outFields=ENT_APPROVE_DT&orderByFields=ENT_APPROVE_DT DESC&resultRecordCount=5
.../query?where=ENT_APPROVE_DT <> ''&outFields=ENT_APPROVE_DT&orderByFields=ENT_APPROVE_DT ASC &resultRecordCount=5
```

```
orderBy DESC (a String) top 5 = ['44736', '44734', '44734', '44655', '44655']
orderBy ASC  (a String) top 5 = ['22463', '22463', '22463', '22463', '22463']
```

> **DP-5 — the lexicographic comparison silently returns a different count from the numeric one: 32,874
> against 32,875.** The single differing row holds `335719`, a six-digit serial; lexicographically
> `'335719' < '44000'` because `'3' < '4'`, numerically it is eight times larger. **A one-row difference is
> exactly the size of error that passes review.** The `DESC` order confirms it — the true maximum is not at
> the top. Every comparison on these three columns is `CAST(… AS INTEGER)` server-side and an integer parse
> client-side, and the out-of-range value is reported rather than dropped (§4.4).

```bash
.../query?where=ENT_APPROVE_DT IS NOT NULL  &returnCountOnly=true
.../query?where=ENT_APPROVE_DT <> ''        &returnCountOnly=true
```

```
ENT_APPROVE_DT IS NOT NULL   -> {"count": 464059}     <-- every row in the table
ENT_APPROVE_DT <> ''         -> {"count":  78381}
```

> **DP-6 — a missing date is an empty string, not a null.** `IS NOT NULL` returns the entire table. Every
> population count in this recipe uses `<> ''`, and a predicate written the other way overstates the
> measurable population by **5.9×**.

### 4.4 The populations, and the distribution — DP-7 · DP-8

```bash
for W in "1=1" \
         "ENT_APPROVE_DT <> ''" \
         "BP_ISSUE_DT <> ''" \
         "CO_ISSUE_DT <> ''" \
         "ENT_APPROVE_DT <> '' AND BP_ISSUE_DT <> ''" \
         "ENT_APPROVE_DT <> '' AND BP_ISSUE_DT <> '' AND CO_ISSUE_DT <> ''" \
         "APPROVE_SB35='Y'"; do
  curl -s "$HCD/TableA2/FeatureServer/0/query?where=$W&returnCountOnly=true&f=json"; done
```

```
population                               rows   projects   re-filed
all rows                               464059     313397     32.5%
carrying an entitlement date            78381      58701     25.1%
carrying a building-permit date        320881     244153     23.9%
carrying a certificate date            207104     164666     20.5%
the lag population (ent AND permit)     45745      34894     23.7%
all three dates                         20157      15827     21.5%
streamlined ministerial (SB35='Y')       1935       1739     10.1%
```

*(the `projects` column is `returnDistinctValues` on `UniqueID` — see DP-9)*

```bash
.../query?where=1=1&outStatistics=[count OBJECTID, sum NO_ENTITLEMENTS, sum NO_BILDING_PERMITS]
         &groupByFieldsForStatistics=UNIT_CAT_DESC
```

```
Single-Family Detached Unit                rows=298179  ent= 140065  bp= 210885
Accessory Dwelling Unit                    rows=105710  ent=  28516  bp=  78991
5 or More Units Per Structure              rows= 18894  ent= 376671  bp= 287325
Single-Family Attached Unit                rows= 18439  ent=  18438  bp=  20758
2-, 3-, and 4-Plex Units per Structure     rows= 13974  ent=   8584  bp=  22967
Mobile Home Unit                           rows=  8863  ent=  11584  bp=  12912
TOTAL                                      rows=464059  ent= 583858  bp= 633838
```

> **DP-7 — the building-permit count column is misspelled `NO_BILDING_PERMITS`** (no `U`). Bind it
> literally or the statistic returns nothing. The entitlement column is spelled correctly.
>
> **DP-8 — rows and units measure opposite things, and the split is extreme.** Single-family detached plus
> accessory dwelling units are **403,889 of 464,059 rows — 87.0 %** — and carry **289,876 of 633,838 permit
> units, 45.7 %**. The 5-or-more category is **18,894 rows, 4.1 %**, and carries **287,325 units, 45.3 %**.
> **A pipeline read that counts rows measures backyard construction; one that counts units measures
> multifamily.** This application declares which it counts, everywhere, offers both, and never sums them
> into one figure.

### 4.5 The row is not the project — DP-9

```bash
.../query?where=1=1&outFields=UniqueID       &returnDistinctValues=true&returnCountOnly=true
.../query?where=1=1&outFields=UniqueID,YEAR  &returnDistinctValues=true&returnCountOnly=true
```

```
distinct UniqueID, whole table       -> {"count": 313397}
distinct UniqueID+YEAR, whole table  -> {"count": 464059}     <-- equals the row count exactly
distinct UniqueID, lag population    -> {"count":  34894}
distinct UniqueID+YEAR, lag pop      -> {"count":  45745}     <-- equals the row count exactly
```

One worked case, pulled with the identity fields **at build time only**:

```bash
.../query?where=JURS_NAME='MCFARLAND' AND ENT_APPROVE_DT='43921' AND BP_ISSUE_DT='43425'
         &outFields=OBJECTID,UniqueID,APN,YEAR,UNIT_CAT_DESC
```

```
rows returned: 69 | distinct UniqueID: 69 | distinct APN: 1 | YEARs: [2020]
   {'OBJECTID': 227677, 'UniqueID': 'MCFARLAND1020 Kendrea St #44', ...}
   {'OBJECTID': 227678, 'UniqueID': 'MCFARLAND1020 Kendrea St #34', ...}
   {'OBJECTID': 227679, 'UniqueID': 'MCFARLAND1020 Kendrea St #68', ...}
   {'OBJECTID': 227680, 'UniqueID': 'MCFARLAND1020 Kendrea St #8',  ...}
```

> **DP-9 — 464,059 rows are 313,397 distinct projects, and the excess is not a duplicate: it is a
> re-filing.** `UniqueID` + `YEAR` is unique on **every** row, and `UniqueID` alone is not — so a project
> entitled in 2019 is reported again in the 2020 and 2021 returns, and **32.5 % of all rows are a project
> already counted in an earlier reporting year**. A naive count over the table counts the same project up
> to four times.
>
> **Two further facts inside the same trap.** First, `UniqueID`'s values are the jurisdiction name
> concatenated with the street address and unit number, so **the only reliable project key in the record is
> an identity field** — used once, inside the build script, and never written into an artifact (§3.3).
> Second, the McFarland case shows the row is sometimes a **unit**, not a project: 69 rows, 69 distinct
> `UniqueID`s, **one parcel number**, one reporting year, one building. Deduplicating on `UniqueID`
> therefore removes the year re-filings and **does not** collapse a subdivision reported unit-by-unit —
> which is why every figure in this application is stated at project-row grain with the grain named.

**What de-duplication does to the headline.** Both computations below are on the same 45,745-row
population; the only difference is the grain.

```
--- PER ROW (naive)
   unparseable       : 1
   permit before ent : 2653 = 5.8%
   usable intervals  : 43091
   same day          : 13023 = 30.2%
   p25  =      0 d      p50  =     41 d      p75  =    344 d
   p90  =   1425 d      p95  =   2469 d      > 2 years : 7379 = 17.1%
--- PER PROJECT (de-duplicated to the project's first reporting year)
   unparseable       : 1
   permit before ent : 1714 = 4.9%
   usable intervals  : 33179
   same day          :  9884 = 29.8%
   p25  =      0 d      p50  =     29 d      p75  =    258 d
   p90  =   1234 d      p95  =   2416 d      > 2 years : 4982 = 15.0%

jurisdictions with >=1 measurable interval (project grain): 356
   with >=30: 160      with >=50: 110      with >=100: 62
```

The five buckets the distribution chart paints, over the same project-grain population:

```
same day               9884   29.8%
1-90 d                10603   32.0%
91-365 d               5624   17.0%
366-730 d (1-2 yr)     2086    6.3%
over 730 d (2 yr+)     4982   15.0%
TOTAL                 33179  100.0%
```

> **The ninetieth percentile moves by 191 days — 1,425 to 1,234 — and the number of jurisdictions carrying
> a hundred or more measurable projects falls from 83 to 62, purely by de-duplication.** This application
> publishes the **project-grain** figures and prints the grain beside them.
>
> **And the median is an artefact either way.** 29.8 % of the population reports both stages on the
> identical day. **A median of 29 days must never be a headline**; the strip leads with the ninetieth
> percentile and the over-two-years share (§2.5).

### 4.6 The one unparseable row, and the six bad geocodes — DP-2 (cont.)

```
rows that could not be parsed as a date at all: 1
    (OBJECTID 379758, 'SAN FERNANDO', ENT='335719', BP='43559')
ENT serial implying a date before 1990-01-01: 21   e.g. (391918, 'SAN JUAN CAPISTRANO', 2020, '22463')
```

```bash
.../query?where=Longitude > -114 OR Longitude < -125&outFields=OBJECTID,JURS_NAME,CNTY_NAME,YEAR,Longitude,Latitude
```

```
   OID 62708   EL DORADO COUNTY   EL DORADO    2021  lon -66.2768 lat 18.4731
   OID 62796   EL DORADO COUNTY   EL DORADO    2021  lon -66.2768 lat 18.4731
   OID 63215   EL DORADO COUNTY   EL DORADO    2021  lon -66.2807 lat 18.4406
   OID 63550   EL DORADO COUNTY   EL DORADO    2021  lon -66.2807 lat 18.4406
   OID 65284   EL DORADO COUNTY   EL DORADO    2020  lon -66.2903 lat 18.4534
   OID 409715  SANTA CRUZ COUNTY  SANTA CRUZ   2021  lon -65.9345 lat 18.3464
Longitude IS NULL OR Longitude = 0  -> {"count": 0}
```

> All six land in Puerto Rico — a geocoder falling back to a same-named street. They are **reported as bad
> geocodes, never silently discarded**, and the 21 pre-1990 entitlement serials are reported as long-dated
> approvals rather than cleaned away: a subdivision entitled decades ago and releasing lots one permit at a
> time is a real and important case in this record, not noise.

### 4.7 The ministerial pathway carries a third value — DP-17

```bash
.../query?where=1=1&outFields=APPROVE_SB35&returnDistinctValues=true
```

```
APPROVE_SB35 distinct = ['0', 'N', 'Y']
APPROVE_SB35='0' -> {"count":     21}
APPROVE_SB35='N' -> {"count": 462103}
APPROVE_SB35='Y' -> {"count":   1935}
SB35='Y' AND ENT_APPROVE_DT <> ''                       -> {"count": 433}
SB35='Y' AND ENT_APPROVE_DT <> '' AND BP_ISSUE_DT <> '' -> {"count": 254}

lag by pathway, per row:
  SB35=Y : n=  251  p50=305 d  same-day  40 (15.9%)
  SB35=N : n=42840  p50= 40 d  same-day 12983 (30.3%)
```

> **DP-17 — the ministerial flag is a String with three values, not two.** `'0'` appears on 21 rows and is
> neither yes nor no; a boolean coercion turns it into `false` and files it with the discretionary
> population. It is carried as its own *not stated* class.
>
> **And the split does not do what a reader would guess.** The streamlined ministerial cohort's median is
> **longer** (305 days against 40) and its same-day share **lower** (15.9 % against 30.3 %) — so the
> same-day cohort is not principally ministerial collapse, it is reporting practice. The pathway remains a
> first-class filter because it separates two different processes, but the application never claims that
> the ministerial route is the faster one on this record.

### 4.8 The reported-consistency rate, per jurisdiction — DP-20

```
jurisdictions with >=1 row carrying both dates : 366
jurisdictions with >=1 USABLE interval         : 356
jurisdictions where EVERY row is inconsistent  : 10
    HESPERIA                   472 rows, 0 usable
    BRENTWOOD                   66 rows, 0 usable
    CORNING                     46 rows, 0 usable
    SISKIYOU COUNTY             36 rows, 0 usable
    PARLIER                     35 rows, 0 usable
    WILLOWS                     12 rows, 0 usable
    REDLANDS / PORTERVILLE / MONTEREY PARK / CALAVERAS COUNTY   1 row each, 0 usable

highest reported-inconsistency rate, n>=100 rows carrying both dates:
    HESPERIA                   100.0%  (472 of 472 rows)
    SAN JOAQUIN COUNTY          33.9%  (782 of 2308 rows)
    TEHAMA COUNTY               31.3%  (107 of  342 rows)
    RIO VISTA                   28.4%  ( 64 of  225 rows)
    PICO RIVERA                 13.6%  ( 16 of  118 rows)
    LINCOLN                     11.1%  ( 83 of  750 rows)
    LOS ANGELES COUNTY           8.5%  ( 51 of  601 rows)
    LOMA LINDA                   6.5%  (  9 of  138 rows)
    FRESNO                       4.8%  (218 of 4503 rows)
    EL CENTRO                    4.5%  (  9 of  199 rows)
jurisdictions with n>=100 and a ZERO inconsistency rate: 31 of 85
```

> **DP-20 — 4.9 % of project-grain rows report a building permit issued before the entitlement that
> authorised it, and the rate is wildly uneven.** Hesperia reports it on **472 of 472 rows** — a return
> whose two date columns are systematically transposed — while 31 of the 85 jurisdictions with a hundred
> or more such rows report none. **Ten jurisdictions carry both dates on every row and not one usable
> interval between them.** These rows are **counted and reported as a per-jurisdiction quality signal**,
> never quietly dropped, and a jurisdiction above a stated threshold carries the badge on its exposure row.

### 4.9 The coverage is four states, not two — DP-10 · DP-11

```bash
curl -s "$CFR/California_Incorporated_City_Boundaries/FeatureServer/0?f=json"     # 483, CITY/COUNTY
curl -s "$GIO/Boundaries/CA_Counties/FeatureServer/0?f=json"                      # 58, County/FIPS
```

```
CITIES   City Boundaries | geom= esriGeometryPolygon | oid= None | max= 2000
   fields: OBJECTID(OID) COUNTY(String) CITY(String) Shape__Area Shape__Length      count 483
COUNTIES CA_Counties     | geom= esriGeometryPolygon | oid= None | max= 1000
   fields: OBJECTID(OID) … POLYGON_NM(String) … County(String) FIPS(String) Population(Double)  count 58
```

```
APR jurisdictions total : 521
  ending in " COUNTY"   :  56       -> all 56 match the county layer
  other (city filings)  : 465
  city names matching the 483-city layer exactly (case-folded): 460
  city names NOT matching: 5
    -> ['ANGELS CAMP', 'CARMEL', 'CATHEDRAL', 'LA CANADA FLINTRIDGE', 'SAINT HELENA']
  the nearest name in the city layer, for each:
       ANGELS CAMP          -> ANGELS
       CARMEL               -> CARMEL-BY-THE-SEA
       CATHEDRAL            -> CATHEDRAL CITY
       SAINT HELENA         -> ST. HELENA
       LA CANADA FLINTRIDGE -> LA CAÑADA FLINTRIDGE
cities in the 483 layer with NO APR filing: 23  (5 of them are the aliases above -> 18 genuinely did not file)
counties with NO unincorporated filing: ['LASSEN', 'SAN FRANCISCO']
```

> **DP-10 — the jurisdiction name join is 460 of 465, and every one of the five failures is a real filer
> under a different published spelling.** One of them, `LA CAÑADA FLINTRIDGE`, **differs only by a
> diacritic**. A naive join paints five cities that filed as blank ground. The build script carries a named
> five-entry alias table and **asserts that exactly 465 city filings and 56 county filings resolve**, or it
> stops. San Francisco's absence from the county list is correct — it is a consolidated city-county and
> files once; **Lassen County genuinely filed nothing.**

```bash
for J in 'SAN JOSE' 'SACRAMENTO' 'SAN FRANCISCO' 'LOS ANGELES' 'SAN DIEGO' 'FRESNO' 'LONG BEACH' 'OAKLAND'; do
  .../query?where=JURS_NAME='$J'                                          &returnCountOnly=true
  .../query?where=JURS_NAME='$J' AND ENT_APPROVE_DT <> ''                 &returnCountOnly=true
  .../query?where=JURS_NAME='$J' AND ENT_APPROVE_DT <> '' AND BP_ISSUE_DT <> '' &returnCountOnly=true
done
```

```
SAN JOSE         rows   3248 | carrying an entitlement date    88 | carrying both     0
SACRAMENTO       rows  11358 | carrying an entitlement date  1421 | carrying both     0
SAN FRANCISCO    rows   3246 | carrying an entitlement date   168 | carrying both     3
LOS ANGELES      rows  51336 | carrying an entitlement date  4915 | carrying both  1380
SAN DIEGO        rows   7563 | carrying an entitlement date   261 | carrying both    26
FRESNO           rows   8491 | carrying an entitlement date  5319 | carrying both  4503
LONG BEACH       rows   2423 | carrying an entitlement date   101 | carrying both     1
OAKLAND          rows   3894 | carrying an entitlement date  1716 | carrying both    38
```

```
STATEWIDE FRAME — 521 filing jurisdictions, project grain
   measurable projects >=100     62 jurisdictions
   measurable projects 30-99     98 jurisdictions
   measurable projects 1-29     196 jurisdictions
   filed, 0 measurable          165 jurisdictions
   total                        521
```

> **DP-11 — 165 of 521 filing jurisdictions file and support no timing read at all, and the largest cities
> are the worst covered.** San Jose files 3,248 rows, 88 of them carrying an entitlement date, and **not
> one carrying both**; Sacramento files 11,358 rows and reaches zero the same way; Long Beach reaches one
> and San Francisco three. **A two-state map — has data / no data — is therefore wrong**, because *filed
> 3,248 rows and cannot be timed* is a different fact from *did not file* and a different fact again from
> *outside the frame*. The application paints four states plus a thin-denominator state, and refuses to
> print a distribution where there is none.

### 4.10 The current frame, and why it cannot time anything — DP-12 · DP-13 · DP-14

```bash
for S in mtc_apr_entitlements_2026 mtc_apr_permits_2026 mtc_apr_certificates_2026; do
  curl -s "$MTC/$S/FeatureServer/0?f=json"; done
```

```
mtc_apr_entitlements_2026 | oidFieldName= None | max= 2000 | nFields= 59 | copyrightText= ''
   OBJECTID(OID) ll_uuid(GUID) apr_uuid(String) apn_standardized(String) address_standardized(String)
   geocode_type(String) entitlement_status(SmallInteger) issue_date(DateOnly) project_phase(String)
   is_mapped(SmallInteger) rhna_cycle(String) juris_name cnty_name year prior_apn apn street_address
   project_name jurs_tracking_id unit_cat tenure … ent_approve_dt1(DateOnly) no_entitlements(Integer)
   approve_sb35(String) … report_last_updated(DateOnly)
   in_toc in_pda in_gg gg_category in_ugb in_slr(SmallInteger) in_high_risk_fire(SmallInteger)
   fire_haz_class(String)
mtc_apr_permits_2026      | … bp_issue_dt1(DateOnly) no_building_permits(Integer)   <-- correctly spelled
mtc_apr_certificates_2026 | … co_issue_dt1(DateOnly) no_other_forms_of_readiness(Integer)
```

```
===== mtc_apr_entitlements_2026     count 21880
  year          : 2018 2019 2020 2021 2022 2023 2024 2025
  cnty_name     : Alameda, Contra Costa, Marin, Napa, San Francisco, San Mateo, Santa Clara, Solano, Sonoma
  juris_name    : 108
  project_phase : CERTIFICATE, ENTITLEMENT, PERMIT
  geocode_type  : ADDRESS_MATCH 1433 | APN_MATCH 19537 | NOT_GEOCODED 910
  is_mapped=0   : 910          ll_uuid non-null: 20970       distinct apr_uuid: 21880
===== mtc_apr_permits_2026          count 69433
  juris_name 109 | project_phase: CERTIFICATE, PERMIT
  geocode_type  : ADDRESS_MATCH 10159 | APN_MATCH 55224 | NOT_GEOCODED 4050
  is_mapped=0   : 4050         ll_uuid non-null: 65383       distinct apr_uuid: 69433
===== mtc_apr_certificates_2026     count 53051
  juris_name 109 | project_phase: CERTIFICATE
  geocode_type  : ADDRESS_MATCH  ... | NOT_GEOCODED 2618
  is_mapped=0   : 2618         ll_uuid non-null: 50433       distinct apr_uuid: 53051
report_last_updated distinct = ['2026-08-12']
```

> **DP-12 — the regional republish carries a licensed vendor identifier and two hazard flags on every
> row.** `ll_uuid` is a **Regrid** identifier, populated on **65,383 of 69,433** permit rows — the parcel
> match that geocodes the record. The agency's geometry is read; **the vendor identifier is never
> requested, never rendered, never exported and never re-derived**, and the dependency is named on the face
> of the app. `in_high_risk_fire`, `fire_haz_class` and `in_slr` are present on every row and **deliberately
> never requested** (§2.8).

```bash
# does the entitlements service carry the furthest-stage date, or the entitlement date?
.../mtc_apr_entitlements_2026/.../query?where=project_phase='PERMIT'&outFields=apr_uuid,juris_name,year,issue_date,ent_approve_dt1
```

```
{'apr_uuid': 'cc56becc-…', 'juris_name': 'Mill Valley',   'year': 2018, 'issue_date': '2018-06-28', 'ent_approve_dt1': '2018-01-23'}
{'apr_uuid': 'ef09fd2e-…', 'juris_name': 'Vacaville',     'year': 2021, 'issue_date': '2021-10-21', 'ent_approve_dt1': '2021-08-18'}
{'apr_uuid': '7cf7badd-…', 'juris_name': 'Alameda',       'year': 2021, 'issue_date': '2021-03-01', 'ent_approve_dt1': '2021-03-01'}
{'apr_uuid': '17c83b4e-…', 'juris_name': 'Los Altos',     'year': 2020, 'issue_date': '2020-09-15', 'ent_approve_dt1': '2020-01-03'}

# the same project on the permits service
.../mtc_apr_permits_2026/.../query?where=apr_uuid='cc56becc-…'
{'apr_uuid': 'cc56becc-…', 'juris_name': 'Mill Valley', 'year': 2018, 'issue_date': '2018-06-28',
 'bp_issue_dt1': '2018-06-28', 'project_phase': 'PERMIT'}

# rows still at entitlement
project_phase='ENTITLEMENT' -> issue_date == ent_approve_dt1 on all 12,627
entitlement rows where issue_date == ent_approve_dt1 : 16074
  of which project_phase = ENTITLEMENT : 12627
  of which project_phase ≠ ENTITLEMENT :  3447
```

> **DP-14 — `issue_date` on the entitlements service is a name trap.** It is not the entitlement date; it
> is the date of **the furthest stage the project reached**, equal to `ent_approve_dt1` on every row still
> at entitlement. A naive `issue_date − ent_approve_dt1` therefore returns **zero on 12,627 of 21,880
> rows** and drags any median it feeds toward nothing.

```bash
# join entitlements -> permits on apr_uuid, and compare the reporting years
```

```
joined pairs: 9046
permit-row year MINUS entitlement-row year, over all joined pairs: [(0, 9046)]
entitlement rows with no permit row: 12834
   of those, project_phase: ENTITLEMENT 12627 | CERTIFICATE 143 | PERMIT 64

=== the lag this frame yields, joined on apr_uuid
  entitled projects that reached permit or beyond : 9253
  no permit row / no permit date                  :  207
  permit issued BEFORE entitlement                :  183 = 2.0%
  usable intervals : 8863     same day : 3917 = 44.2%
  p25 = 0 d   p50 = 6 d   p75 = 74 d   p90 = 164 d   p95 = 208 d
  > 2 years : 0 = 0.0%        max : 355
```

> **DP-13 — and this is the finding that reshaped the design. `apr_uuid` is a project-YEAR filing id, not a
> project id: every one of the 9,046 joins carries a year difference of exactly zero.** A project whose
> permit landed in a later reporting cycle has an entitlement row in one service and a permit row in another
> under a **different** `apr_uuid`, and nothing joins them. So the current frame can only see projects that
> moved through both stages **inside one annual report** — its maximum measurable lag is **355 days** and
> its over-two-years share is **0.0 % by construction**. The 44.2 % same-day share and the 6-day median are
> **survivorship artefacts of the reporting structure**, not measurements.
>
> **The design consequence, taken rather than caveated:** the current frame is **barred from producing any
> lag figure**. It supplies the cohort conversion, the recent counts and the rows-versus-units split;
> selecting it **removes the lag indicators and the distribution chart from the board** and says why. Also
> note the internal inconsistency the same probe surfaced: **143 CERTIFICATE-phase and 64 PERMIT-phase
> entitlement rows have no permit row at all**, which is the current frame's own version of DP-20.

### 4.11 What the current frame *can* answer — the cohort conversion

```bash
.../query?where=1=1&outStatistics=[count OBJECTID]&groupByFieldsForStatistics=project_phase
```

```
entitlements by project_phase: CERTIFICATE 1860 | ENTITLEMENT 12627 | PERMIT 7393     (of 21,880)
permits      by project_phase: CERTIFICATE 10134 | PERMIT 59299                       (of 69,433)
certificates by project_phase: CERTIFICATE 53051

cohort conversion by entitlement year — RIGHT-CENSORED
   2018  n= 1920  still entitlement 1426 (74.3%)  reached permit  418 (21.8%)  reached CO  76 ( 4.0%)
   2019  n= 2160  still entitlement 1438 (66.6%)  reached permit  523 (24.2%)  reached CO 199 ( 9.2%)
   2020  n= 2658  still entitlement 1483 (55.8%)  reached permit  738 (27.8%)  reached CO 437 (16.4%)
   2021  n= 3452  still entitlement 1617 (46.8%)  reached permit 1467 (42.5%)  reached CO 368 (10.7%)
   2022  n= 3451  still entitlement 2075 (60.1%)  reached permit 1158 (33.6%)  reached CO 218 ( 6.3%)
   2023  n= 3038  still entitlement 1417 (46.6%)  reached permit 1311 (43.2%)  reached CO 310 (10.2%)
   2024  n= 2634  still entitlement 1677 (63.7%)  reached permit  817 (31.0%)  reached CO 140 ( 5.3%)
   2025  n= 2567  still entitlement 1494 (58.2%)  reached permit  961 (37.4%)  reached CO 112 ( 4.4%)

permits by unit_cat (rows, units)
   SFD    rows=30402 units= 31612        5+     rows= 3501 units=116018
   ADU    rows=28681 units= 30014        2 to 4 rows= 1937 units=  3650
   SFA    rows= 4536 units=  7659        MH     rows=  376 units=  2254
```

> **The per-year cohorts do not read as an improving pipeline; they read as censoring.** The 2018 cohort
> shows 21.8 % reaching permit and the 2025 cohort 37.4 %, which is the opposite of what elapsed time would
> produce — because the recent cohorts are dominated by projects filed and permitted inside one report
> (DP-13), while the older cohorts include everything that stalled. **The gauges therefore carry a
> right-censoring caption in every state, and the application never presents this as an attrition rate.**
>
> The current frame reproduces DP-8 independently: **59,083 of 69,433 permit rows (85.1 %) are one-unit
> single-family or accessory dwellings**, while 3,501 rows in the 5-or-more category carry **116,018 of
> 191,207 units**.

### 4.12 The cohort rule changes the published number — DP-21

Three defensible rules for *entitlement to certificate of occupancy*, on the same 20,157 rows that carry
all three dates, at row grain:

```
rows carrying all three dates                                 : 20157
  (a) CO on or after entitlement                              : n=19826  p50=283 d  p90=1874 d
  (b) monotonic, entitlement <= permit <= certificate         : n=17997  p50=309 d  p90=2118 d
  rows with a certificate dated BEFORE the entitlement        :   331
```

> **DP-21 — the ninetieth percentile moves by 244 days depending on which internally-consistent cohort rule
> you choose, and neither rule is wrong.** Rule (a) keeps projects whose permit is mis-dated but whose
> certificate is not; rule (b) discards them. **The application publishes rule (b), states the rule beside
> the figure, and prints the rows each rule excludes** — because a percentile whose cohort rule is not on
> screen is not a measurement anyone can check.

### 4.13 Paging, statistics capacity and CORS — DP-15 · DP-16 · DP-22

```bash
.../query?where=ENT_APPROVE_DT <> ''&outFields=OBJECTID&resultRecordCount=2000
.../query?where=ENT_APPROVE_DT <> ''&outFields=OBJECTID&resultRecordCount=5000
.../query?where=ENT_APPROVE_DT <> ''&returnIdsOnly=true
```

```
resultRecordCount=2000  -> features returned  2000  exceededTransferLimit=True
resultRecordCount=5000  -> features returned  2000  exceededTransferLimit=True
returnIdsOnly (unbounded) -> ids returned 78381 | objectIdFieldName in response: 'OBJECTID'

paging the 45,745-row lag population at 2,000 with resultOffset + orderByFields=OBJECTID ASC:
   23 pages, last page size 1745, exceededTransferLimit absent -> pulled 45745   (matches the count exactly)
```

```bash
.../query?where=<lag population>&outStatistics=[count OBJECTID]&groupByFieldsForStatistics=JURS_NAME
```

```
group-by JURS_NAME on the lag population -> groups returned: 366 | exceededTransferLimit: absent
  sum of group counts: 45745   (equals the population exactly — no group was truncated)
```

> **DP-15 — a `resultRecordCount` above `maxRecordCount` is silently capped at 2,000** and says so only via
> `exceededTransferLimit`. Ask at the real page size and page with `resultOffset` and a stable
> `orderByFields`; assert the total against the count before using it. The **ids endpoint is unbounded** and
> returns all 78,381 in one call, which is also where the object-id field name can be read (DP-3).
> **The group-by endpoint returns all 366 groups in one response**, so the per-jurisdiction counts need no
> paging — but the sum is asserted against the population on every build.

```bash
curl -s -D - -o /dev/null -H "Origin: https://app.example.org" "<each bound service>/query?where=1%3D1&returnCountOnly=true&f=json"
```

```
services6.arcgis.com  TableA2                                  | HTTP 200 | Access-Control-Allow-Origin: *
services3.arcgis.com  mtc_apr_entitlements_2026                | HTTP 200 | Access-Control-Allow-Origin: *
services3.arcgis.com  mtc_apr_permits_2026                     | HTTP 200 | Access-Control-Allow-Origin: *
services3.arcgis.com  mtc_apr_certificates_2026                | HTTP 200 | Access-Control-Allow-Origin: *
services6.arcgis.com  CA_Permit_Data_by_Year                   | HTTP 200 | Access-Control-Allow-Origin: *
services1.arcgis.com  California_Incorporated_City_Boundaries  | HTTP 200 | Access-Control-Allow-Origin: *
services.gis.ca.gov   Boundaries/CA_Counties                   | HTTP 200 | Access-Control-Allow-Origin: https://app.example.org
```

> **DP-16 — every bound service answers a cross-origin request keylessly.** The hosted AGOL orgs return
> `*`; the on-prem state geoportal **reflects the Origin**, which is a different header and an equally
> valid pass. No API key, no token and no `Authorization` header appears anywhere in this application.

```bash
curl -s "$HCD/CA_Permit_Data_by_Year/FeatureServer?f=json"
```

```
layers: []
tables: [(0, 'Sheet1')]
name= Sheet1 | type= Table | oidFieldName= None | OID column = FID
fields: Year(Integer) Total_Units(Integer) Single_Family(Integer) Two_Unit(Integer)
        Three_Four_Unit(Integer) Five_Plus_Unit(Integer) Multi_Family_Sum(Integer) FID(OID)
count: 41            <-- reporting years 1980-2020
   {'Year': 2015, 'Total_Units': 98188,  'Single_Family': 45644, 'Five_Plus_Unit': 49736, …}
   {'Year': 2016, 'Total_Units': 102350, 'Single_Family': 50311, 'Five_Plus_Unit': 48850, …}
   {'Year': 2017, 'Total_Units': 114780, 'Single_Family': 57132, 'Five_Plus_Unit': 53342, …}
   {'Year': 2018, 'Total_Units': 113502, 'Single_Family': 58831, 'Five_Plus_Unit': 50031, …}
   {'Year': 2019, 'Total_Units': 110197, 'Single_Family': 58575, 'Five_Plus_Unit': 47452, …}
   {'Year': 2020, 'Total_Units': 106075, 'Single_Family': 59043, 'Five_Plus_Unit': 43215, …}
```

> **DP-22 — the published aggregate is served as a TABLE, not a layer.** `layers[]` is empty and `tables[0]`
> is `Sheet1`; a bind against `FeatureServer/0` expecting geometry gets none. It is properly typed
> throughout — every column is an Integer, unlike the return it summarises — which is exactly why it is the
> **seeding aggregate for the generated programme lane** (§3.5). It **stops at 2020**, so it is the
> reporting series' own coverage statement.

### 4.14 The demonstration read — the numbers §6 checks against

Per-jurisdiction, **project grain**, statewide frame:

```
jurisdiction                  n  same-day     p50     p75     p90    >2yr  inconsistency
FRESNO                     4262      1.2%      15      31      59    0.0%           4.9%
EL DORADO COUNTY           2272     80.6%       0       0      34    0.0%           0.0%
SAN JOAQUIN COUNTY         1486     83.7%       0       0     350    0.0%          15.8%
MORENO VALLEY              1120      0.0%    2214    4488    5401   87.6%           0.0%
LOS ANGELES                1031      1.2%      62     128     193    0.0%           2.6%
CHINO                       823      0.1%     567    1063    1234   42.0%           0.1%
WHITTIER                    793      1.5%    1431    1473    1556   83.7%           0.4%
VACAVILLE                   703      2.7%       9      16      35    0.0%           0.0%
LINCOLN                     659      3.6%      17     208     245    0.0%           8.3%
CHICO                       621     31.7%       5      19      55    0.0%           3.1%
FAIRFIELD                   583     99.5%       0       0       0    0.0%           0.0%
HEMET                       573     74.3%       0      34     419    0.3%           0.3%

and the jurisdictions that offer no reading at all:
SAN JOSE            -> FILED, NO MEASURABLE INTERVAL   (3,248 rows;  88 carry an entitlement date; 0 carry both)
SACRAMENTO          -> FILED, NO MEASURABLE INTERVAL  (11,358 rows; 1,421 carry an entitlement date; 0 carry both)
SANTA CLARA COUNTY  -> n=89, same-day 100.0%  -> rendered, with the same-day share beside it
```

> **The demonstration programme is eight generated projects across these jurisdictions**, and the spread is
> the point: **Fresno's ninetieth percentile is 59 days and Moreno Valley's is 5,401**, on denominators of
> 4,262 and 1,120. **Fairfield's 99.5 % same-day share and El Dorado County's 80.6 % are reporting practice,
> not speed**, and the application prints the share beside every figure so neither can be misread. Two of
> the eight sit in jurisdictions with no measurable interval, and their rows say *no reading is offered*
> rather than borrowing a neighbouring number.

### 4.15 The basemap is keyless as a behaviour — DP-18

```bash
curl -s https://tiles.openfreemap.org/styles/positron | jq '.sources, .glyphs, .sprite'
curl -s https://tiles.openfreemap.org/planet          | jq '.tiles'
```

```
OpenFreeMap Positron   style HTTP 200  25153 bytes  version=8  layers=55
   delegates to hosts: ['tiles.openfreemap.org']        query string on any URL? False
OpenFreeMap Dark       style HTTP 200  20959 bytes  version=8  layers=47
   delegates to hosts: ['tiles.openfreemap.org']        query string on any URL? False
sources: {"ne2_shaded": {"tiles": ["https://tiles.openfreemap.org/natural_earth/ne2sr/{z}/{x}/{y}.png"], …},
          "openmaptiles": {"type":"vector","url":"https://tiles.openfreemap.org/planet"}}
glyphs : https://tiles.openfreemap.org/fonts/{fontstack}/{range}.pbf
sprite : https://tiles.openfreemap.org/sprites/ofm_f384/ofm

planet TileJSON: HTTP 200 | tiles= ['https://tiles.openfreemap.org/planet/20260830_080001_pt/{z}/{x}/{y}.pbf']
  VECTOR tile z10/163/395 -> HTTP 200  114051 bytes  sha1 5e56bb5e5e3117d0  ctype=application/vnd.mapbox-vector-tile
  VECTOR tile z10/164/396 -> HTTP 200  136647 bytes  sha1 659ec9fbd1daeae0  ctype=application/vnd.mapbox-vector-tile
  glyphs  -> HTTP 200   76580 bytes ctype=application/x-protobuf
  sprite  -> HTTP 200   27737 bytes ctype=application/json
```

> **DP-18 — clean end to end on this date, and verified as a behaviour rather than a URL.** Both styles
> parse as styles; every host either delegates to for tiles, glyphs and sprite is `tiles.openfreemap.org`;
> no URL carries a query string; and two different vector tiles differ in bytes and in hash. **The tile path
> also carries a vintage** — planet build `20260830_080001_pt` — which is printed in the map attribution.
> The guard remains necessary and not sufficient: a human still looks at one tile before shipping.
>
> *2026-10-13: the probe above is the 2026-09-07 record. OpenFreeMap has since been removed from the
> basemap catalog (deny-listed); the shipped board follows the catalog's faint-shading pair
> `vt-gray` / `vt-gray-dark` (VersaTiles), which its live suite probes the same way.*

### 4.16 Theme contrast, measured — DP-19

```bash
python contrast.py    # WCAG 2.x relative luminance, every informational token against both surfaces
```

```
token                             DARK bg  DARK pnl | LIGHT bg LIGHT pnl
body text                           16.06    14.40 |    16.45    17.81
muted / secondary                    8.57     7.68 |     5.91     6.40
primary accent (measured lag)        7.93     7.11 |     6.62     7.17
entitlement stage                    7.81     7.00 |     6.38     6.91
building permit stage                7.93     7.11 |     6.62     7.17
certificate / delivered              8.25     7.39 |     6.03     6.53
never permitted / stalled            7.45     6.68 |     6.44     6.98
reported inconsistency               6.65     5.96 |     6.75     7.31
same-day cohort (artefact)           9.77     8.76 |     6.39     6.92
ministerial pathway                  7.56     6.77 |     7.47     8.09
GENERATED programme lane             8.58     7.69 |     6.82     7.39
EMPTY lane (no source)               9.24     8.28 |     6.98     7.55
NOT FILED                            8.29     7.43 |     7.63     8.26
NOT COVERED                          7.54     6.76 |     7.01     7.59

measurements: 56   lowest: 5.91:1   all >= 4.5: True
```

> **DP-19 — fifty-six measurements, all clearing 4.5:1 in both modes, lowest 5.91:1.** Surfaces are
> `#0E1116` / `#171D25` in dark and `#F4F6F9` / `#FFFFFF` in light. Re-run against the shipped tokens in
> §6.4.

### 4.17 The trap index

| # | Trap | Where |
|---|---|---|
| DP-1 | The state open-data portal answers a server-side request **403 with a 17-byte body**, on both the CKAN API and the dataset page | §4.1 |
| DP-2 | The statewide layer's extent reaches **−65.93 / 18.35 (Puerto Rico)** — never fit the map to it | §4.2 · §4.6 |
| DP-3 | The layer document reports **`objectIdFieldName: null`** while carrying an OID field; a `returnIdsOnly` response names it | §4.2 |
| DP-4 | All three stage dates are **Strings holding 1900-epoch spreadsheet serials** — no server-side date filter or sort exists | §4.3 |
| DP-5 | A **lexicographic** comparison on those columns returns **32,874** where a `CAST(… AS INTEGER)` returns **32,875** | §4.3 |
| DP-6 | A missing date is an **empty string, not a null**: `IS NOT NULL` returns all **464,059** rows | §4.3 |
| DP-7 | The permit-count column is misspelled **`NO_BILDING_PERMITS`** | §4.4 |
| DP-8 | **87.0 % of rows are one-unit** single-family or accessory dwellings; **4.1 % of rows carry 45.3 % of the units** | §4.4 · §4.11 |
| DP-9 | **464,059 rows are 313,397 projects.** `UniqueID`+`YEAR` is the row key; de-duplication moves p90 by **191 days** and drops the ≥100 jurisdiction count from **83 to 62** | §4.5 |
| DP-10 | The jurisdiction name join is **460 of 465** — five aliases, one differing only by a **diacritic** | §4.9 |
| DP-11 | **165 of 521** filing jurisdictions support no timing read; **San Jose and Sacramento reach zero** | §4.9 |
| DP-12 | The regional republish carries a **Regrid `ll_uuid`** on 65,383 rows and **fire / sea-level flags** on every row | §4.10 |
| DP-13 | **`apr_uuid` is a project-YEAR filing id**: all 9,046 joins have a year delta of **0**, so the current frame's maximum measurable lag is **355 days** and its over-two-years share is **0.0 % by construction** | §4.10 |
| DP-14 | `issue_date` on the entitlements service is the **furthest-stage date**, equal to the entitlement date on 12,627 of 21,880 rows | §4.10 |
| DP-15 | A `resultRecordCount` **above `maxRecordCount` is silently capped**; the ids endpoint is unbounded; the group-by endpoint returns all 366 groups | §4.13 |
| DP-16 | CORS verified under an `Origin` header on all seven services — AGOL returns `*`, the state geoportal **reflects** the Origin | §4.13 |
| DP-17 | The ministerial flag is a **String with three values** (`'Y'`, `'N'`, `'0'`), and the ministerial cohort is **slower**, not faster | §4.7 |
| DP-18 | The basemap is keyless **as a behaviour**: both styles parse, one host, no query strings, two tiles differ, and the tile path carries a **vintage** | §4.15 |
| DP-19 | **56 contrast measurements**, all ≥ 4.5:1 in both modes, lowest 5.91:1 | §4.16 |
| DP-20 | **4.9 %** of project-grain rows report a permit before its entitlement; **Hesperia reports it on 472 of 472**; ten jurisdictions carry both dates and no usable interval | §4.8 |
| DP-21 | The **cohort rule moves the published p90 by 244 days** on the same 20,157 rows — the rule must be on screen | §4.12 |
| DP-22 | The published aggregate is served as a **table**, not a layer, and **stops at 2020** | §4.13 |

---

## 5. Build steps

**This recipe targets the React `<StrataApp config={AppLayout}>` path, not a pure-JSON `AppLayout`.** The
reason is specific and load-bearing, and it is stated first because it changes how everything else is
authored.

> **Two reasons, and the first is the headline figure.** A percentile is not a shipped `stat` operation,
> and separately three of the twelve `connections` depend on a `buttonClick` emitter core has not wired
> (§2.6). Both push the same way.
>
> **The headline figure is a percentile, and no shipped widget computes one.** `kpi` and `gauge` take a
> live `stat: { field, op }` whose shipped operations are `count | sum | avg | min | max`. This board leads
> with a **ninetieth percentile over a dynamically selected subset**, with the same-day cohort counted
> separately and the denominator printed beside it. Separately, `chart.props.onQueryData` and the exposure
> list's `renderItem` are **functions**, and a function cannot live in a JSON file. So the `AppLayout` is
> authored as a **TypeScript object** — the same pattern the shipped registry already uses for `near-me`'s
> required `onSearch` and `card`'s `onClick` — and the computation lives in one bespoke widget declared
> under the freestyle charter (§2.10). **The gap is recorded in §7.**

### 5.0 Scaffold

```bash
/new-app development-pipeline-tracker      # or: pnpm create, then copy recipes/mapviewer/ as the shape
cd apps/development-pipeline-tracker
pnpm install
```

### 5.1 The build script — `build-jurisdictions.mjs`

Run once, before the app builds. **It is the only place the statutory return is read in bulk**, and it
produces two artifacts that ship with the app. It writes its own thresholds into the output so the app can
print them.

1. **Read the object-id field from a response, never from the layer document.** Call
   `returnIdsOnly=true` on the statewide layer and take `objectIdFieldName` from the reply — the layer
   document reports `null` (DP-3).
2. **Page the lag population.** `where=ENT_APPROVE_DT <> '' AND BP_ISSUE_DT <> ''` — **`<> ''`, never
   `IS NOT NULL`** (DP-6) — `resultOffset` at **2,000** with `orderByFields=OBJECTID ASC`,
   `returnGeometry=false`, and `outFields` restricted to the twelve-field allow-list of §3.3. **Never
   `outFields=*`.** Asking above `maxRecordCount` is silently capped (DP-15). Assert the pulled total
   against the count: **45,745**.
3. **Parse the dates client-side from the 1900 serial epoch** — day 0 = `1899-12-30`, carrying the 1900
   leap-year bug (DP-4). Reject any serial outside `1 … 80000` and **report it rather than dropping it**:
   exactly one row fails, `OBJECTID 379758`, San Fernando, `ENT='335719'`.
4. **De-duplicate to the project's first reporting year.** Group on `UniqueID`, keep the row with the
   lowest `YEAR`: **45,745 rows → 34,894 projects** (DP-9). This is the single largest correction in the
   build, and skipping it moves the headline percentile by 191 days.
5. **Split the population three ways and count all three.** Usable (permit on or after entitlement):
   **33,179**. Inconsistent (permit before entitlement): **1,714**. Unparseable: **1**. The inconsistent
   rows are a **per-jurisdiction quality signal**, not waste — they are counted into `inconsistency_rate`
   and never silently discarded (DP-20).
6. **Compute the per-jurisdiction distribution** — `n_projects`, `p25`, `p50`, `p75`, `p90`,
   `same_day_share`, `over_2y_share`, `inconsistency_rate` — and assign `read_state` from the thresholds in
   `lag-run`'s props: `>=100` · `30-99` · `1-29` · `filed, no measurable interval` · `did not file`.
7. **Build the jurisdiction geometry.** Fetch the 483 city polygons and the 58 county polygons; cut
   unincorporated territory as `county − union(its cities)` with `@strata/processing`'s dissolve and
   difference, in **EPSG:3310** and unprojected only to write. Never difference in degrees.
8. **Resolve the names, and assert the resolution.** Apply the five-entry alias table —
   `ANGELS CAMP→ANGELS`, `CARMEL→CARMEL-BY-THE-SEA`, `CATHEDRAL→CATHEDRAL CITY`,
   `SAINT HELENA→ST. HELENA`, `LA CANADA FLINTRIDGE→LA CAÑADA FLINTRIDGE` (**a diacritic**, DP-10) — then
   **stop the build unless exactly 465 city filings and 56 county filings resolve.** Mark the 18 cities
   that filed nothing and Lassen County as `did not file`; **San Francisco gets no separate unincorporated
   polygon**, because it is a consolidated city-county and that is correct rather than missing.
9. **Write `jurisdictions.geojson`** — 539 features carrying `juris_key`, `juris_name`, `county`, the eight
   distribution fields, `read_state`, and a `params` block with the thresholds, the epoch, the grain and the
   cohort rule (DP-21).
10. **Generate `programme.geojson`** — eight projects, from a fixed seed printed in the footer. Unit mix
    drawn from `CA_Permit_Data_by_Year`'s published statewide totals by structure type (DP-22); assumed
    durations drawn from the per-jurisdiction stage counts of the return itself. **Each project attaches to
    a filing jurisdiction and to nothing else**, and its point is its jurisdiction's label point, computed
    after the project exists. Every feature carries `generated: true`.
11. **Never write the identity fields into any artifact.** `UniqueID`, `STREET_ADDRESS`, `APN`,
    `PRIOR_APN`, `JURS_TRACKING_ID` and `PROJECT_NAME` exist inside this script and nowhere else (§3.3).
12. **Assert every field type against the live layer document** rather than inheriting it from this recipe.
    A type that moves under a recipe is a documented failure mode in this library, and a parse written for
    a String against an Integer returns a silent `NaN` into a duration.

### 5.2 `layers.json` — the map spec

Everything EPSG:4326; every URL from §3.1; every field name from §4. Basemap keyless and vector-first.

1. `spatialReference: { wkid: 4326 }`; `initialState.viewpoint.targetGeometry` framed on **California**,
   authored as a literal extent. **Never fit to a layer's own extent** — the statutory layer's reaches
   Puerto Rico (DP-2).
2. `baseMap` → **OSM Gray Dark (`vt-gray-dark`)** as an ESRI `VectorTileLayer` with the catalog's
   `styleUrl`, matching `theme.mode`; the light pair (`vt-gray`) is named on `theme.basemap` and the swap is
   left to the theme (§2.4). *(The shipped vanilla build authors the light member, `vt-gray`, in its
   `layers.json` and opens on `vt-gray-dark` through Follow the theme — the same ground on screen.)*
   Attribution carries the OpenStreetMap / VersaTiles credit (DP-18).
3. **`jurisdictions`** — `layerType: "GeoJSON"`, `source.kind: "geojson"`, `data` from
   `jurisdictions.geojson`. `drawingInfo` is a **`uniqueValue` renderer on `read_state`** with the eight
   classes and fills of §2.4 — **`DID NOT FILE` unfilled and dotted**, **`FILED, NO MEASURABLE INTERVAL`
   dashed**, **`NOT COVERED` faint but drawn.** A single renderer on one computed field is what lets the
   interactive legend filter these classes with a real `definitionExpression`.
4. **`programme`** — `layerType: "GeoJSON"`, `source.kind: "geojson"`, `data` from `programme.geojson`.
   `esriSMSCircle` size 12, **dashed outline**, in the generated token. Its `popupInfo` **opens with the
   literal words "GENERATED — not a real project"**.
5. **`ca-permits-by-year`** — `layerType: "ArcGISFeatureLayer"`, `source.kind: "arcgis-feature"`, bound to
   the **table** id (DP-22). No geometry; it feeds the reporting series only.
6. **`mtc-entitlements` · `mtc-permits` · `mtc-certificates`** — `layerType: "ArcGISFeatureLayer"`,
   `source.kind: "arcgis-feature"`, **`visibility: false` and never made visible.** They exist so the
   current frame's aggregates can be queried live with `groupByFieldsForStatistics` and
   `returnGeometry=false`. **No project point from any source is ever drawn** (§2.7 rule 2).
7. `layerDefinition.fields` on every bound layer lists **only** the allow-listed fields of §3.3. This is
   what keeps the street address, both parcel numbers, the tracking id, the project name, the Regrid
   `ll_uuid` and the fire and sea-level flags out of every request.
8. `popupInfo` per layer, genuine ESRI `popupInfo`. The `jurisdictions` popup opens with **the read state
   in words** — *"filed 3,248 rows; 0 carry both an entitlement and a permit date; no timing read is
   offered"* for San Jose — then, where there is one, the distribution with its denominator, its same-day
   share and its inconsistency rate. It **never opens with a median**.

### 5.3 The `lag-run` widget

One bespoke component, registered under the freestyle charter
([`recipes/COMPONENT-MANIFEST.md`](../../../../recipes/COMPONENT-MANIFEST.md) §10) with an app-local
`registry` override that honours the widget contract. **Its named fallback is `placeholder`**, so the
layout validates and renders a labelled slot if the component is absent.

It is headless — it renders one status line — and it does four things:

```ts
// 1 · THE FRAME, AND WHAT IT IS ALLOWED TO ANSWER
const frame = FRAME_DEFS[frameId];
// STATEWIDE : 58 counties, 2018-2021, canMeasureLag = TRUE
// CURRENT   : 9 counties,  2018-2025, canMeasureLag = FALSE   <-- DP-13
if (!frame.canMeasureLag) {
  publish({ lag: null, reason: frame.whyNoLag, conversion: cohortConversion(frame) });
  return;                     // the five lag indicators and the distribution chart UNMOUNT.
}                             // they are never rendered stale and never rendered as zero.

// 2 · THE POPULATION — the selection defines it, the viewport never does
const sel = jurisdictions.filter(j =>
  frame.counties.includes(j.county) && matchesAttributeFilter(j) &&
  (programmeScope ? programmeJurisdictions.has(j.juris_key) : true));

// 3 · THE DISTRIBUTION, AT PROJECT GRAIN, WITH THE ARTEFACT SEPARATED
const d = pooled(sel);        // baked per-jurisdiction arrays, recombined for the selection
publish({
  n: d.n, p25: d.p25, p50: d.p50, p75: d.p75, p90: d.p90,
  sameDayShare: d.sameDay / d.n,          // 29.8% statewide — printed BESIDE every figure, never netted out
  overTwoYearShare: d.overTwoYears / d.n,
  inconsistencyRate: d.inconsistent / (d.n + d.inconsistent),
  grain: "project", cohortRule: "monotonic", epoch: "1900-serial",
});
// the strip leads with p90 and the over-two-years share. It NEVER leads with p50 (DP-9).

// 4 · WHERE THE PLAN SITS INSIDE ITS OWN JURISDICTION'S DISTRIBUTION
const rows = programme.map(p => {
  const j = byKey[p.juris_key];
  if (j.read_state === "filed, no measurable interval" || j.read_state === "did not file")
    return { ...p, plan_percentile: null, read_state: j.read_state };   // "no reading is offered"
  return { ...p, plan_percentile: percentileOf(p.assumed_days, j.lags), read_state: j.read_state,
           n: j.n_projects, p50: j.p50, p90: j.p90, same_day_share: j.same_day_share, generated: true };
});
publish(rows);                // -> recordsChange -> every consumer via fromWidget
// NOTHING here turns a percentile into a date, a probability or a schedule.
```

**Three rules the component enforces that are not optional.** **A frame that cannot measure a lag publishes
`null` and unmounts the indicators**, rather than publishing a number from the other frame. **The same-day
share travels with every percentile it could distort** — the two are one payload, so a consumer cannot
render the figure without the caveat. And **a jurisdiction with no measurable interval publishes its read
state, never a borrowed neighbour's number.**

### 5.4 The programme lane

The demo ships **generated**, and says so in six places (§2.7 rule 13). A real deployment replaces it: a
`button` opens a file input wired to a **`FileDataSource`** (`parseCsv`) registered on the app's
`DataSourceManager`, taking three columns — `juris_name`, `project`, `assumed_days`. `lag-run` reads the
source in place of `programme.geojson`, the **GENERATED** badges disappear from the rows that came from the
upload, and the measured benchmark is untouched. **Nothing here posts anywhere**: the programme is session
state and clears on reload.

### 5.5 Wiring, in the order that makes the app alive on the first run

1. Author the twelve `connections` of §2.6 on the `AppLayout`. `<StrataApp>` builds the bus and wires them
   at mount. **Wires 1, 2 and 3 need a `buttonClick` emitter that core does not yet ship**, so give the two
   header `menu`s an `onSelect` that dispatches the same `filter` action onto the injected bus. Leave the
   three `connections` entries in place — they are the declaration, and they take over unchanged when the
   emitter lands.
2. Bind `jurisdictions` and `programme` by **`layerId`** so the map, the legend and the two bottom tables
   link with no wiring at all; bind the five indicators, the two gauges, the distribution chart and the
   exposure list with **`dataSource.fromWidget: "lag-run"`**.
3. **Do not wire map `extentChange` to anything, and do not give the distribution chart an emitter.**
   §2.6 says why for both, and a reviewer who adds either back has changed what the app claims.
4. Give the `theme-switch` `initial: "dark"` so it agrees with `theme.mode` at load and the authored
   basemap survives first paint.
5. Set the exposure list's default sort to `plan_percentile` ascending, and confirm **no rank numeral is
   rendered in any column** (§2.8).
6. Confirm the interactive legend's classes are the eight `read_state` values and that hiding one writes a
   real `definitionExpression` rather than fading it.

### 5.6 The exports

Two, and neither is a composed document (§2.5).

- **The tables' own CSV**, through `data-actions` → `export`. The header block carries the programme name
  and its **GENERATED** state, the frame with its counties and reporting years, the coverage counts (`62 /
  98 / 196 / 165 of 521`, `18 cities did not file`), the grain (`project, de-duplicated to first reporting
  year`), the cohort rule, the epoch, the thresholds, the empty-lane statement and the scope line.
- **The map, through `print`**, PNG or PDF, with the same block stamped on it.

**Every export carries the same seven permanent statements as the screen** (§2.3). An export that says less
than the screen is the defect this rule exists to prevent — and in this application the specific risk is a
CSV of percentiles reaching an investment committee without its denominators, its same-day shares or the
sentence saying it is not a delivery date.

---

## 6. Verify the app

Beyond the standard build gate. **Each row states what a reader would see if it failed**, because a board
that fails silently is worse than one that does not run.

### 6.1 The signature loop

| # | Check | Pass condition | Failure signature |
|---|---|---|---|
| 1 | Load the board on the statewide frame | The five indicators paint within one run, each with its own denominator: **p90 1,234 days · 15.0 % over two years · 29.8 % same-day · 4.9 % inconsistent · 33,179 of 313,397 measurable** | A board that looks populated before a population exists |
| 2 | Read the headline | **The first indicator is a ninetieth percentile, not a median.** A median appears only as a column, never as a headline | A 29-day median presented as *how long it takes*, which is the artefact this product exists to kill |
| 3 | Pick the demonstration programme | Eight exposure rows, every one badged **GENERATED**, ordered by where the plan sits inside its jurisdiction's distribution, **with no rank numeral anywhere** | A ranked slate |
| 4 | Click the Moreno Valley row | The map frames and flashes Moreno Valley, and the distribution chart repaints to it alone: **n=1,120 · p50 2,214 · p90 5,401 · same-day 0.0 % · 87.6 % over two years** | A count the reader has to take on trust |
| 5 | Click it again | The selection **releases** — highlight cleared, popup closed, the chart returns to the pooled distribution | A map left highlighted with nothing selected in the list |
| 6 | Click Fresno in the same list | **n=4,262 · p50 15 · p90 59 · 0.0 % over two years.** The contrast with Moreno Valley is the product | Two jurisdictions that read the same |
| 7 | Click a jurisdiction on the map | The distribution chart and the exposure list adopt it — the same read reached from the other direction. Master–detail works **both ways** | A one-way link |
| 8 | Pan and zoom the map | **Nothing recomputes.** Every denominator, percentile and share is unchanged | A denominator that is a function of the scroll wheel |
| 9 | Apply an affordability or pathway filter | The map, the indicators, the gauges, the chart, the list and both tables move together, and a removable chip appears in the footer with a **Clear all** | Two surfaces disagreeing about the same selection |

### 6.2 Honesty — the checks this product exists for

| # | Check | Pass condition |
|---|---|---|
| 10 | **No delivery date, anywhere** | Search the DOM, both exports and the printed map for a completion date, a probability of completion, a schedule, a milestone or a critical path. **Zero hits.** This is the most important test in the suite |
| 11 | **Every lag figure carries its denominator and its same-day share** | No percentile renders without both, in the same visual unit. Deliberately publish a distribution payload with `sameDayShare` stripped in a scratch build and confirm the consumer **renders nothing rather than the bare figure** |
| 12 | **Switch to the current frame** | The five lag indicators and the distribution chart **unmount**, the conversion gauges take the space, and the coverage line rewrites to *108 jurisdictions, 9 counties, 2018–2025 — this frame cannot measure a stage lag* (DP-13) |
| 13 | **A stale figure never survives a frame switch** | Switch statewide → current → statewide and confirm no lag number is on screen at any point during the middle state. A frame switch that leaves the old p90 painted is the failure this test exists for |
| 14 | **The four coverage states are all visible** | San Jose and Sacramento render **FILED, NO MEASURABLE INTERVAL** with their row counts in the popup; the 18 non-filing cities and Lassen County render **DID NOT FILE**, unfilled and dotted; the thin jurisdictions render dashed; on the current frame the other 49 counties render **NOT COVERED**, faintly, **never as blank ground** (DP-11) |
| 15 | **The generated lane is generated everywhere** | The **GENERATED** badge appears on every exposure row, every programme map point, the programme tab, the splash, the footer, the CSV header and the printed map. **Eight places.** Remove one and the test fails |
| 16 | **The benchmark is never badged** | No measured figure anywhere carries a generated marker. The badge means one thing |
| 17 | **The empty lanes say they are empty** | Search the app for a project cost, a budget, a financing status, a contractor and a construction schedule. **Zero hits.** The card renders its citation, not a blank and not a zero |
| 18 | **The grain is on screen** | The footer states *464,059 reported rows are 313,397 distinct projects; 32.5 % of rows are a re-filing counted once* (DP-9) |
| 19 | **The cohort rule is on screen** | The entitlement-to-certificate figure names its rule and the rows it excludes (DP-21). A percentile whose cohort rule is not on screen is not checkable |
| 20 | **The censoring caption survives every state** | *"Right-censored: a project entitled recently has not yet had time to fail"* renders beside both gauges in every frame and every filter state, and is never abbreviated away |
| 21 | **No identity field anywhere** | Search the DOM, both CSVs and the printed map for `STREET_ADDRESS`, `APN`, `PRIOR_APN`, `PROJECT_NAME`, `JURS_TRACKING_ID`, `UniqueID`, `address_standardized` and `ll_uuid`. **Zero hits.** Confirm the network tab shows no `outFields=*` on any request |
| 22 | **No project point is drawn** | The map renders jurisdiction polygons and eight generated programme points, and **nothing else**. Toggle every layer: no project geometry appears in any state (§2.7 rule 2) |
| 23 | **The hazard fields are never requested** | The network tab shows no request containing `in_high_risk_fire`, `fire_haz_class` or `in_slr` (DP-12) |
| 24 | **A dead source fails loudly** | Point one bound service at an unreachable host. It renders *"the source did not answer"* as its own visible state — **not as an empty chart and not as a zero count** |

### 6.3 Data correctness

| # | Check | Pass condition |
|---|---|---|
| 25 | The object id is read, not assumed | The build reads `objectIdFieldName` from a `returnIdsOnly` response. Deliberately read it from the layer document in a scratch build and confirm the build **stops** rather than defaulting (DP-3) |
| 26 | The date parse is asserted | Change the epoch to `1900-01-01` in a scratch build and confirm every figure moves by two days and the build's own self-check **fails** (DP-4) |
| 27 | Missing dates use `<> ''` | Grep the build for `IS NOT NULL` against any date column. **Zero hits.** The lag population is **45,745**, not 464,059 (DP-6) |
| 28 | Numeric comparisons are cast | Every `WHERE` on a date column uses `CAST(… AS INTEGER)`. Run the lexicographic form in a scratch build and confirm it returns **32,874** against the correct **32,875** (DP-5) |
| 29 | De-duplication runs | Skip step 4 of §5.1 in a scratch build and confirm the headline moves to **p90 1,425 · 17.1 % over two years · 43,091 measurable · 83 jurisdictions at ≥100** — and that the shipped build shows **1,234 · 15.0 % · 33,179 · 62** (DP-9) |
| 30 | The inconsistent rows are counted, not dropped | **1,714** rows reach `inconsistency_rate` and none reaches a percentile. Hesperia renders **100.0 % (472 of 472)** and offers no distribution (DP-20) |
| 31 | The unparseable row is reported | `OBJECTID 379758`, San Fernando, serial `335719`, appears in the build log and in the coverage table. It is never silently dropped |
| 32 | The bad geocodes are reported | Six rows are named as bad geocodes, and **the map is never fitted to the layer extent** (DP-2) |
| 33 | The name join is asserted | Rename one alias in a scratch build and confirm the build **stops with the literal counts** rather than shipping five cities as blank ground (DP-10) |
| 34 | The unincorporated cut is equal-area | The difference runs in **EPSG:3310**. Re-run in degrees and confirm the polygons differ — that is the trap this test protects |
| 35 | Rows and units are never summed | Every count in the app declares which it is. Search both exports for a figure that adds a row count to a unit count. **Zero hits** (DP-8) |
| 36 | The current frame's aggregates reproduce | **21,880 / 12,627 / 7,393 / 1,860**, and the per-year cohorts of §4.11 |
| 37 | Paging is asserted | The lag pull returns exactly **45,745**; the group-by returns **366 groups summing to 45,745**. A short pull stops the build (DP-15) |
| 38 | The ministerial flag has three values | `'0'` renders as its own *not stated* class, never coerced to `false` (DP-17) |

### 6.4 Design, theme and accessibility

| # | Check | Pass condition |
|---|---|---|
| 39 | The app opens on a view where its signature is visible | **Confirmed by screenshot, not by reasoning.** The initial extent frames California, the indicator strip is populated, and at least one exposure row shows a short assumption marker against a long measured tail |
| 40 | The signature accent reads at a glance | The gap between the assumption marker and the measured tail is distinguishable **in grayscale print and at `prefers-reduced-motion`** — it is a length, not a hue |
| 41 | The silhouette is a dashboard, not a viewer | The indicator strip is **full width** and the map is **boxed centre**. A screenshot beside the sector's other apps must not read as map-plus-side-column |
| 42 | Contrast, measured | The §4.16 script re-run against the shipped tokens: **56 measurements, all ≥ 4.5:1, in both modes** |
| 43 | Both panels resize | From the pointer **and** the keyboard (`←`/`→`, `Shift` for a bigger step), down to their floor and no further. No `resizable:false` anywhere |
| 44 | `responsive.small` | At phone width the middle row collapses to a column in the order **indicator strip → stage read → exposure list → map → series**, and nothing is lost |
| 45 | One map control cluster | The standard cluster — zoom in · zoom out · home (fit) | layers · basemap · legend · full screen — one drawer at a time, **resizable** by its grip (drag and arrow keys, clamped 260–520 px), MapLibre's own zoom suppressed. `L`/`B`/`G`/`F` work (`G` toggles the legend); `Esc` unwinds one level at a time — **popup → drawer → the app's own steps** |
| 46 | The legend filters rather than fades | Click hides, shift-click isolates, `Esc` clears, counts keep their denominators, and it writes a real `definitionExpression` on `read_state` |
| 47 | The basemap follows the theme | Toggling dark↔light swaps OSM Gray Dark ↔ OSM Gray (`vt-gray-dark` ↔ `vt-gray`); the authored dark basemap survives first paint; an explicit pick outranks the theme thereafter |
| 48 | **No time slider** | No `date-filter` or TimeSlider exists in the tree. The reporting frame is a `menu` and the year is a column (§2.5) |
| 49 | **No matrix, no rail, no Gantt** | No from-stage × to-stage grid, no weight rail, no rank numeral, no project bar against a time axis, no committee-packet modal (§2.8) |
| 50 | **English only** | No `lang-switch` in the tree, no `I18nProvider` locale, no RTL mirroring, no bilingual alias, label, caption, chip or export string anywhere. **Check the basemap too** — a style rendering exonyms breaks the language boundary as surely as a widget would |
| 51 | Twelve connections fire | Verified by interaction, not by counting entries in the config. **Wires 1–3 are driven by the `menu`'s `onSelect` until core ships a `buttonClick` emitter** — confirm the behaviour, then confirm the `connections` entries are still authored |

### 6.5 Sovereignty

| # | Check | Pass condition |
|---|---|---|
| 52 | Keyless throughout | The network tab shows **no API key, no token, no `Authorization` header** on any request |
| 53 | The basemap is keyless as a behaviour | Both styles (`vt-gray`, `vt-gray-dark`) parse; every delegated host (tiles, glyphs, sprite) answers without a key; two different tiles differ in bytes. Run it in the **live** suite over every basemap the app offers, **and look at one tile** — a watermark composited over real map data defeats every automated check (DP-18) |
| 54 | No external service beyond the named sources | No geocoder, no routing engine, no tile provider outside the keyless OSM set. Every host is one named in §3.1 |
| 55 | The bake is a bake | `jurisdictions.geojson` and `programme.geojson` are files in the bundle. The network tab shows **no bulk read of the statutory return at runtime** |
| 56 | Read-only | No `applyEdits`, no POST to any feature service. A loaded programme CSV is parsed in the browser and never leaves it. The app runs identically on Strata Serve and on ArcGIS **because it writes to neither** |
| 57 | CORS holds from a browser | Every runtime-bound service answers from the app's own Origin with no proxy (DP-16) |
| 58 | The vendor identifier never leaves the agency | No request, response, artifact or export contains `ll_uuid`, and no field is derived from it (DP-12) |

---

## 7. Harvest gaps into `strata/docs/troubleshooting.md`

Nine entries. Each names its section, and each is a rule a future recipe can apply without re-deriving it.

| # | Entry | Section |
|---|---|---|
| 1 | **A row is not a record of the thing you are counting, and a longitudinal register will not tell you so.** California's statutory housing return publishes **464,059 rows** that are **313,397 distinct projects**: a project entitled in 2019 is reported again in the 2020 and 2021 filings, so **32.5 % of rows are a re-filing of something already counted.** The composite key `UniqueID + YEAR` is unique on every row and `UniqueID` alone is not — the only way to see it is to ask for both distinct counts and compare them to the row count. **Deduplicating moved the headline ninetieth percentile by 191 days (1,425 → 1,234) and cut the number of jurisdictions carrying a hundred or more measurable projects from 83 to 62.** **Before reporting any count from a periodic return, ask for the distinct count of its natural key and of that key plus the period, and print the grain beside every figure.** | **§2 · Counting and paging** |
| 2 | **A join key can identify a filing rather than a thing, and the symptom is a distribution with a suspiciously tidy ceiling.** A regional republish of the same return splits it into three services joined on a GUID. All **9,046** entitlement-to-permit joins came back with a reporting-year difference of **exactly zero** — because the GUID identifies a *project-year filing*, not a project. The consequence is that the frame **cannot express a lag longer than one reporting cycle**: its maximum measurable interval is **355 days** and its over-two-years share is **0.0 % by construction**, which reads as a fast, well-run region and is an artefact. **When a join yields a suspiciously bounded distribution, group the joined pairs by the difference in their period column. A single-valued result means the key is period-scoped, and the whole population is survivors.** | **§3 · Field semantics** |
| 3 | **A date field named for one stage can hold the date of a different one.** The same republish carries `issue_date` on its *entitlements* service, and it is **not** the entitlement date — it is the date of the **furthest stage the project reached**, equal to the entitlement date on the 12,627 of 21,880 rows still at entitlement and equal to the permit date on the rest. A naive `issue_date − ent_approve_dt1` therefore returns zero on 58 % of the table. **Where a service carries both a stage column and a generic date column, prove which stage the generic one belongs to by comparing it against the stage column on rows in each stage** — the metadata will not say. | **§3 · Field semantics** |
| 4 | **A missing value can be an empty string in a column that also accepts nulls, and `IS NOT NULL` will then return the whole table.** `ENT_APPROVE_DT IS NOT NULL` returned **464,059** — every row — while `ENT_APPROVE_DT <> ''` returned **78,381**, an overstatement of **5.9×**. Both predicates are valid SQL and only one is a measurement. **Test both forms of the emptiness predicate on every String column before building a population on it, and report the pair.** | **§3 · Field semantics** |
| 5 | **A String column holding numbers can differ by exactly one row between a lexicographic and a numeric comparison, which is the size of error that passes review.** `ENT_APPROVE_DT > '44000'` returned **32,874**; `CAST(ENT_APPROVE_DT AS INTEGER) > 44000` returned **32,875**. The single differing row held a six-digit value where every other row held five, and lexicographic order put it below the threshold. `orderBy DESC` on the same column likewise did not surface it. This library already records a case where the same trap understated a maximum by 117×; **the small-delta version is more dangerous, because a 1-row difference looks like a rounding artefact rather than a bug.** Cast, always, and check the value-length distribution of any String column you compare. | **§3 · Field semantics** |
| 6 | **A layer document can report `objectIdFieldName: null` while carrying an OID-typed field, and the ids endpoint will name it for you.** A `returnIdsOnly=true` query returned `objectIdFieldName: 'OBJECTID'` alongside its 78,381 ids on the same layer whose document reported null. **That response is the authoritative read** — better than assuming from the field list, and better than binding read-only when a stable id is actually available. The same call also confirms the true unbounded population, because `maxRecordCount` governs feature paging and not the ids endpoint. | **§1 · Identity** |
| 7 | **A percentile's cohort rule can move the published figure more than the data does.** On the same 20,157 rows carrying three stage dates, requiring only that the certificate follow the entitlement gave **n=19,826, p90 = 1,874 days**, while requiring the full monotonic order gave **n=17,997, p90 = 2,118 days** — a **244-day** difference from a choice, not from a measurement. Neither rule is wrong. **Any published percentile must carry its cohort rule and the count each rule excludes, on screen, or the reader cannot check it.** | **§4 · Geometry and measurement** |
| 8 | **A name join between two public agency layers can be 460 of 465, and the five failures can each be a real, active entity.** Filing jurisdictions named `ANGELS CAMP`, `CARMEL`, `CATHEDRAL`, `SAINT HELENA` and `LA CANADA FLINTRIDGE` do not match the boundary layer's `ANGELS`, `CARMEL-BY-THE-SEA`, `CATHEDRAL CITY`, `ST. HELENA` and `LA CAÑADA FLINTRIDGE` — **one of them differs only by a diacritic.** A naive join renders five cities that filed as blank ground, indistinguishable from cities that filed nothing. **Assert the resolved count against the expected count and stop the build on a mismatch**; a fuzzy fallback that silently succeeds is worse than a hard failure, because nothing on screen would show it fired. | **§3 · Field semantics** |
| 9 | **"Has data" and "no data" are not enough states, and the biggest publishers are often the ones that need the third.** Of 521 filing jurisdictions, **165 filed and support no timing read at all** — San Jose filed 3,248 rows with 88 carrying an entitlement date and **not one carrying both**, and Sacramento filed 11,358 rows and reached zero the same way. *Filed and cannot be measured*, *did not file*, and *outside the frame* are three different facts with three different remedies, and collapsing them into one blank makes the largest cities look like small ones. **Where an app reports a derived measure across a published register, count the entities that filed and cannot support the measure, render that as its own class, and refuse to print a figure for them.** | **§2 · Counting and paging** |

**Three core gaps recorded against the component surface, not the data.** None is a defect in this design;
all three are why §5 targets the React path.

| Gap | State in core | This recipe's workaround |
|---|---|---|
| **`stat` has no percentile operation** | `kpi` and `gauge` take `stat: { field, op }` and the shipped operations are `count \| sum \| avg \| min \| max`. A **median or a ninetieth percentile over a bound source's current filtered view is not expressible**, which is a real limit for any app whose headline is a distribution rather than a total. Averaging is available and is precisely the wrong answer here — a 29.8 % same-day cohort with a tail running past 5,000 days puts the mean nowhere near either end of the distribution it is supposed to summarise | The bespoke `lag-run` widget computes the percentiles over baked per-jurisdiction arrays and publishes them as an output source. **A candidate for core:** add `p25 \| p50 \| p75 \| p90 \| pN` to the `stat` operation set, sourced from the same filtered view `count` and `avg` already read. It would remove most of this widget, and a median KPI is a thing many recipes will want |
| **No shipped widget publishes a computed summary as an output source** | `query` publishes the rows a where-clause returns and `analysis` publishes result features; `carto` counts features of one layer by one field. **None publishes a derived summary record** — a distribution, a set of percentiles, a share — that other widgets consume with `fromWidget`. The leasing sibling in this product family hit the same wall from the other direction and needed a cross-tab | `lag-run` publishes two record sets and every indicator, gauge, chart and table binds to them with `dataSource.fromWidget`. **A candidate for core:** a `summary` output source taking a bound source, a value expression and a list of statistics. A distribution strip, a cross-tab and a coverage table are the same object seen three ways, and **two recipes in this sector have now built the same headless widget** |

| **`buttonClick` is declared and nothing emits it** | The trigger is in `StrataTriggerType` and the bus routes it, and the manifest records the `button`/`menu` emitters as pending. **A `{ trigger: "buttonClick" }` connection therefore compiles and silently never fires** — the same failure mode this library already recorded for `brush` and `rangeSelect`, now confirmed on a second trigger | The two header selectors are `menu`s whose `onSelect` dispatches the same `filter` action onto the injected bus; the three `connections` entries stay authored so they take over unchanged when the emitter ships. **Worth harvesting as a class of bug rather than three separate ones:** a declared-but-unemitted trigger produces an app that passes every non-visual test and does nothing when clicked. A registry-level assertion — *this connection's `from` widget does not emit this trigger* — would catch all of them at build time |

**One design finding recorded as a rule rather than a gap.** A frame selector that changes *what is
measurable*, not just *what is shown*, must be able to **unmount** the widgets its new frame cannot feed.
`showHide` can hide a widget, but a hidden indicator retains its last value and a reader who toggles back
sees a figure from the wrong frame for one paint. This recipe solves it by publishing `lag: null` and having
the consumers render their empty state — but a **declarative "this connection invalidates that widget"**
would be the general form, and it is worth considering before the next recipe hits it.

**One data lane recorded as absent, with its citation, and deliberately not worked around.** No open
California source publishes **project cost, financing status, contractor or an internal construction
schedule** at any grain. The commercial products that hold them are development-management systems holding
one owner's own books, and they are not redistributable at any price. **Those lanes render empty with their
citation and are never generated** — a generated project cost is the one number an investment committee
would act on, and generating it would fail the second condition of the synthetic-lane test outright, since
it could only be derived from the geometry and unit mix of a project that does not exist.

---

## 8. Sources

### 8.1 Instruments — the rules the answer is argued against

| Instrument | Where it was read | What it decides here |
|---|---|---|
| **California Government Code § 65400** — the annual progress report | `leginfo.legislature.ca.gov`, read 2026-09-07 | **The stage model itself.** Every California planning agency must report, by 1 April each year, housing production data — **entitlements, permits and certificates of occupancy** — categorised by income level. The three stages this application is built on are not a vendor taxonomy and not a convenient simplification: they are the three categories the statute compels, under those names |
| **Government Code § 65950**, the Permit Streamlining Act | `leginfo.legislature.ca.gov`, read 2026-09-07 | The **published clock** the measured lag is read against, and the boundary that keeps them apart. It times the **approval decision** (180 / 90 / 60 / 30 days by trigger); what the annual return measures is the interval **after** approval. Two different intervals. The clock appears **once**, in the scope note, as the published context that makes stage timing a governed thing — **never as a per-stage compliance verdict** |
| **Government Code § 65913.4 (SB 35, as extended and expanded by SB 423)** | `leginfo.legislature.ca.gov`, read 2026-09-07 | Why the approval pathway is a first-class filter rather than a footnote: a ministerially approved project has **no discretionary entitlement stage to lag**, so a lag computed across both processes is a mixture. The return carries the flag on **1,935 statewide rows** — and §4 DP-17 shows the ministerial cohort is **slower** on this record, not faster, which is why the filter separates rather than explains |
| **AB 2011 (2022) · SB 6 (2022) · SB 9 (2021) · SB 4 (2023)** | Named in the regional republish's own `approve_sb35` vocabulary, read 2026-09-07 | Further ministerial pathways, each of which removes or shortens a discretionary stage. The regional service records them as distinct values on the same column, which is why that column is treated as a **classification with an open vocabulary** rather than a boolean |
| **California Building Standards Code (Title 24)** | Named as the frame | Supplies the downstream sequence the permit and certificate stages sit in — plan check, permit issue, inspection, certificate of occupancy. Named; not bound as data |
| **CEQA (Public Resources Code § 21000 et seq.)** | Named as the frame | The review step § 65950's clock starts from. Named; not bound, and **this application makes no CEQA determination** |
| **RICS Red Book / IVS** | Named and applied by exclusion | This application states no opinion of value — no rent, no yield, no capital value — and therefore triggers no valuation-conformance obligation. The category rule transfers to a different quantity here: **we assemble the evidence; the programme director signs the date** |

### 8.2 Bound, baked and generated sources — all keyless, all verified in §4

| Layer | URL |
|---|---|
| Statutory annual return, statewide (464,059 rows · 521 jurisdictions · 58 counties · 2018–2021) — **read at build time** | `https://services6.arcgis.com/r537NjmK7zG2SbB9/arcgis/rest/services/TableA2/FeatureServer/0` |
| Regional republish — entitlements (21,880 · 9 counties · 2018–2025) | `https://services3.arcgis.com/i2dkYWmb4wHvYPda/arcgis/rest/services/mtc_apr_entitlements_2026/FeatureServer/0` |
| Regional republish — permits (69,433) | `https://services3.arcgis.com/i2dkYWmb4wHvYPda/arcgis/rest/services/mtc_apr_permits_2026/FeatureServer/0` |
| Regional republish — certificates (53,051) | `https://services3.arcgis.com/i2dkYWmb4wHvYPda/arcgis/rest/services/mtc_apr_certificates_2026/FeatureServer/0` |
| Published statewide permit aggregate, 1980–2020 (41 annual rows, served as a **table**) | `https://services6.arcgis.com/r537NjmK7zG2SbB9/arcgis/rest/services/CA_Permit_Data_by_Year/FeatureServer/0` |
| Incorporated city boundaries (483) — **read at build time** | `https://services1.arcgis.com/jUJYIo9tSA7EHvfZ/arcgis/rest/services/California_Incorporated_City_Boundaries/FeatureServer/0` |
| County boundaries (58) — **read at build time** | `https://services.gis.ca.gov/arcgis/rest/services/Boundaries/CA_Counties/FeatureServer/0` |
| Basemap — OSM Gray / OSM Gray Dark (VersaTiles; catalog ids `vt-gray` / `vt-gray-dark`) | `https://tiles.versatiles.org/assets/styles/gray/style.json` · `https://tiles.versatiles.org/assets/styles/gray-dark/style.json` |
| `jurisdictions.geojson` (539 polygons) · `programme.geojson` (8 generated points) | **Derived and generated here** by `build-jurisdictions.mjs` (§5.1). Not published as datasets |

### 8.3 Named and excluded

**CoStar · LightBox · Regrid · ATTOM · Reonomy · Placer.ai · SafeGraph/Advan · Foursquare · Shovels · Dodge
Construction Network · ConstructConnect · Northspyre · Rabbet · Procore.** Each may be named as the
incumbent of its lane and as an **optional customer-supplied input**. None is shipped, mirrored, or used to
derive a shipped figure. **Answering an anonymous HTTP request is not a licence** — which is why the Regrid
identifier that the regional agency's own service exposes on 65,383 rows is never requested, never rendered,
never exported and never re-derived, and why that dependency is named on the face of the application rather
than absorbed into it.

### 8.4 Blocked, and recorded as blocked

| Host | State on 2026-09-07 |
|---|---|
| `data.ca.gov` — the CKAN API and the dataset page for this return | **HTTP 403, 17-byte body**, to a server-side request. Portal-wide rather than dataset-specific. A browser reaches it; an application cannot (DP-1) |
| `www.hcd.ca.gov` — the department's own published APR dashboard page | **HTTP 403, 1,039-byte body**, to a server-side fetch on this date. Recorded as unread rather than described. What **is** verified is the data behind it, in §4 |
