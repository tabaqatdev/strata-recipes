# Recipe — Health Equity Overlay (Health & Community)

> **State: RESEARCHED — buildable.** §§1–5 are complete, every endpoint is probed, and §4 carries its
> literal output with the traps numbered **HE-1 … HE-16** (`recipes/README.md`, "Three states, and only one
> is buildable"). Studied 2026-08-24; designed, probed and verified 2026-08-24.

**Template:** **`chart-board` — Chart Board.** **Confirmed and BINDING.** Charts are the protagonist: a
right rail of 2–4 **brushable** charts cross-filtering the map and each other, filters stacking into a chip
row. **It should feel like analytics software, not a map viewer.** This allocation outranks any sketch in
this file.

**Published brief** — verbatim from the public solution catalogue, read 2026-08-23:

> **Health Equity Overlay** · Status: **Soon**
> "Outcomes and access against vulnerability and demographics"
> Standard: **CDC/ATSDR SVI**

*The application ships **English only** — one language, LTR throughout, no language switcher and no
bilingual labels.*

---

## 1. Study — **Step 3a, completed 2026-08-24**

### 1.a The finding that reshapes the design, stated first

The scaffold's outcome variable was **CDC PLACES** model-based tract prevalence, to be regressed against a
published vulnerability index and rendered as a per-tract residual. **That specific pairing does not
survive the study, and it fails for a structural reason rather than a tuning one.** Four independent
grounds, each page-verified:

**1. A PLACES estimate is already an expectation, so the residual is expected-minus-expected.** CDC's own
FAQ states it plainly: *"The estimates for local areas are the statistically expected prevalence of the
risk factor, health outcome, or preventive service use, based on the associations observed through the
overall model."* Subtracting a second expectation from the first does not produce a local excess; it
produces the difference between two functional forms.

**2. The two sides share their inputs.** PLACES is a multilevel regression with poststratification whose
covariates are individual-level age, sex, race/ethnicity and education from BRFSS plus county-level
poverty, poststratified onto block-level demographic composition. CDC's FAQ: *"The SAE for each local area
is dependent mainly upon the demographic characteristics of that local area."* CDC/ATSDR SVI 2022 is a
percentile rank built by summing ranks over 16 ACS variables across four themes — Socioeconomic Status,
Household Characteristics, **Racial & Ethnic Minority Status**, Housing Type & Transportation. The
predictor is therefore a re-ranking of the same demographic material the outcome was manufactured from.
CDC names this trap directly: *"If you choose to include adjustments for area-level demographic
characteristics (e.g., age, sex, race or ethnicity) in an analysis using model-based PLACES estimates …
you should take caution when interpreting results. The PLACES approach incorporates age, race or
ethnicity, sex, education, and poverty to generate the model-based estimates."*

**3. A published national framework already designed around this exact problem, and its answer was to
refuse the continuous residual.** CDC/ATSDR's **Environmental Justice Index** carries a Health
Vulnerability Module built on PLACES — asthma, cancer, coronary heart disease, diabetes, poor mental
health — and it deliberately degrades each measure to a **top-tertile flag** rather than using it as a
continuous quantity. The stated reason is that flagging *avoids double-counting demographic factors that
were used to calculate PLACES estimates themselves*. A federal publisher, holding both datasets, chose a
binary flag over a continuous comparison for precisely the reason this app would need a continuous one.

**4. In California the circularity is now literal.** **CalEnviroScreen 5.0**, released **1 July 2026**,
adds a **Diabetes Prevalence** indicator, and its data source is **CDC PLACES**. The state's own
designating index now contains a PLACES estimate inside it. A PLACES outcome scored against a
CalEnviroScreen predictor is the same number on both axes.

Two further CDC statements close the door on the fallback readings. PLACES *"should not be used to rank
the overall health of a local area"*, and *"Without reliable local information about public health
programs, model-based local estimates should not be used to evaluate the effect of local public health
programs, policies, or interventions."* That last sentence is the app's own thesis inverted: the local
programme effect a "worse than expected" map exists to surface is exactly the thing PLACES is documented
to be blind to, because PLACES *is* the expectation the programme would have to beat.

**The repair is available and is stronger than the original.** Swap the outcome side from a modelled
prevalence to a **measured** one. California publishes two families of measured tract-level outcomes:

- **Life expectancy at birth**, from the NCHS/NAPHSIS/RWJF **USALEEP** project — abridged period life
  tables built from **death certificates and population counts**, not from a demographic covariate model.
- **Condition rates from administrative records** — the emergency-department and birth-record indicators
  (asthma ED visits, cardiovascular ED visits, low birth weight) that the state publishes as
  CalEnviroScreen's Sensitive Populations component.

The purpose sentence survives almost word for word. Only the outcome variable changes, and it changes in
the direction the honesty condition on this solution always pointed.

### 1.b The one business question

> **Which California census tracts have a measured health outcome worse than the state's own index of
> community conditions predicts — and at which of them is that gap larger than the uncertainty in the
> measurement?**

The distinguishing word is still **residual**. The published indices already answer *where are conditions
bad*. This asks *where is the outcome worse than the conditions explain* — a different map, a shorter
list, and one nobody publishes.

### 1.c The decision it drives

Where a county public-health department **targets** an intervention, and what it writes into the
justification section of the grant or the designation comment that funds it. The index tells the
department that a tract is poor, crowded and polluted; the department already knew. The residual tells it
that a tract is doing **worse than other tracts in the same condition** — which points at something local
and modifiable (a service, an exposure, a facility, a programme that lapsed) rather than at the structural
conditions no single grant will move. The inverse reading is the same tool run the other way: a tract doing
**better** than its conditions predict is the one worth going to look at before writing the plan.

### 1.d The rules and obligations that decide it — named

A health app whose §1 cannot name the rule is a topic, not a product. Four apply here, and the first is
live as this is written.

| Rule | What it decides | Why it binds this app |
|---|---|---|
| **SB 535 (2012)** and **AB 1550 (2016)**, implemented by CalEPA through the **CalEnviroScreen** designation of **Disadvantaged Communities** | **25 %** of California cap-and-trade proceeds must be invested in projects benefiting DACs, with **10 %** located inside them | The designation is a **census-tract top-quartile cut on a conditions index**. The 2022 designation was 1,984 tracts at the highest 25 % of CalEnviroScreen 4.0 scores, plus 19 tracts at the highest 5 % of pollution burden, plus 307 legacy 2017 tracts, plus tribal lands. This app's whole argument is about what a top-quartile conditions cut cannot see |
| **The 2026 designation cycle, open now** | CalEnviroScreen 5.0 published **1 July 2026** with a **preliminary** 2026 DAC designation; written comments closed **14 August 2026 at 5:00 p.m.**; the **Final 2026 DAC Designation** is pending as of 2026-08-24 | A tract's designation status — and the money attached to it — is being decided in this cycle. A department arguing for or against a tract needs an argument the index itself does not supply |
| **AB 617 (2017)**, the Community Air Protection Program | Which communities are selected for monitoring and emissions-reduction plans, with CalEnviroScreen among the selection inputs | Same top-of-the-index selection logic, same blind spot |
| **PHAB Standards & Measures, Version 2022** — Domain 1 Standard 1.1 (Community Health Assessment) and Domain 5 (Community Health Improvement Plan) | An accredited or reaccrediting local health department must complete a CHA and a CHIP **at least every five years**, and must show how priorities were selected | This is the recurring, calendared obligation that makes the app a tool rather than a one-off. The residual is a **prioritisation argument** with a documented method, which is what the standard asks the department to produce |

There is a fifth, precedent rather than obligation: California has already operationalised a tract-level
conditions index as an allocation rule — the CDPH Blueprint-era health-equity metric keyed to the lowest
Healthy Places Index quartile. The state's willingness to hang money on a tract index is established; what
is missing is the check on what the index leaves unexplained.

**The published evidence that the rule has a gap, and it is not our claim.** *California Mortality and the
Healthy Places Index* (American Journal of Epidemiology, 14 November 2024) geocoded roughly **1.98 million
California deaths**, aggregated them to census tracts and stratified by HPI decile. All-cause mortality
2015–2019 ran at a rate ratio of **1.63** between the 1st and 10th HPI deciles, population attributable
fraction **24 %**; for COVID-19 in 2020–2021 the ratio was **7.61** and the PAF **72 %**. The authors'
conclusion is the sentence this app is built on: *"interventions that only focus on the poor (eg, first 2
HPI deciles) will not address the roughly 65% of HPI-attributable deaths that occur between the 20th and
80th decile."* Every rule named above targets the top of the index. Most of the burden is not there.

### 1.e The buyer of record — **PUBLIC**, picked, not split

A **county public-health department's epidemiology or health-equity lead**, and the grant writer or
designation-comment author working from their output. Not a hospital strategy team, not a payer, not a
retail siting team. The consequence is concrete and constrains §2: this buyer needs the app to **show its
arithmetic** — the predictor, the fit, the residual, the interval, the tracts it refuses to call — because
the artefact leaves the building attached to a public funding argument. An app that produces a confident
red map without the interval is worse than useless to this buyer; it is a liability.

### 1.f The unit of answer

A **per-tract residual in years of life expectancy** (or, on the secondary lane, in the published units of
the condition rate), **carried with its uncertainty band**, over **every California census tract** — with
"no estimate" and "not separable" as first-class rendered states rather than blanks.

### 1.g The number that is new — and its honest size

**The residual, with a separability test.** No publisher issues it.

- **CDC PLACES** and **CDC/ATSDR SVI** publish the two sides and no comparison.
- **CalEnviroScreen** and the **Healthy Places Index** publish composite conditions scores; HPI fits a
  regression against life expectancy **and reports only the fitted score**, never the per-tract residual.
- **PolicyMap** renders USALEEP life expectancy at tract level on its free Public Edition and performs no
  derivation on it.
- **City Health Dashboard** publishes tract metrics **with confidence intervals** and an explicit overlap
  rule, but only inside city boundaries, clipped to the city portion of each tract.
- **County Health Rankings** works at county level.
- **Esri** ships PLACES and SVI as ready-made Living Atlas layers and packages index-and-overlay
  workflows; its Social Equity Analysis solution builds composite indices and equitable site selection,
  and its community-health packages add survey capture. **None computes an expected-versus-observed
  quantity.**

**How big is the new number, and is it separable?** This is the gate the design turns on, and it has an
arithmetic answer rather than an opinion. Read from the published NCHS USALEEP file for California
(8,058 tracts carry an estimate; the file also carries a statewide row):

| Quantity | Value | Source |
|---|---|---|
| Tract life expectancy at birth, mean | **80.23 years** | USALEEP 2010–2015, California tracts |
| Between-tract standard deviation | **3.42 years** (range 64.4 – 93.4) | same |
| Per-tract standard error of the estimate, mean | **1.97 years** (min 0.60, max 4.00) | same, `se_le` field |
| Tracts whose standard error exceeds 2.0 years | **3,003 of 8,058 (37 %)** | same |
| Variance the state's best conditions index explains | **R² = 0.36** (Pearson r = 0.60) | HPI 3.0 Technical Report, weighted-quantile-sums regression of eight weighted domain scores on USALEEP life expectancy |

Work it through. Measurement-noise variance is 1.97² ≈ 3.9; total between-tract variance is 3.42² ≈ 11.7,
so roughly **a third of the apparent spread between California tracts is estimation noise, not health**.
The index leaves 64 % of the total unexplained — residual variance ≈ 7.5 — of which ≈ 3.9 is that same
noise, leaving **true unexplained signal of variance ≈ 3.6, standard deviation ≈ 1.9 years**. Signal and
noise are the same size. A 95 % band on a per-tract residual is therefore on the order of **± 3.9 years**,
and only tracts whose residual clears roughly that magnitude are separable — an order of **one tract in
six or seven**, meaning something like **1,000–1,300 of 8,058**, with the great majority of the map
honestly reading *not separable*.

*(This arithmetic is an order-of-magnitude derivation from two published aggregates — the California
`se_le` distribution above and HPI 3.0's published R². It is not a computed residual. §4 owes the literal
computation and must replace these figures with measured ones; if the measured separable share is far from
this, §2's layout assumptions change with it.)*

**That result does not kill the app; it defines it.** An app in which ~85 % of California says *not
separable* and ~15 % says *here, by this much, with this band* is a defensible and genuinely new product —
but only if **"not separable" is a rendered state with equal visual standing**, not a footnote, and only if
the separable set is the protagonist while the non-separable mass stays visible as the ground it stands
on. This is the single hardest design consequence handed to §2, and it is a consequence, not a caveat.

### 1.h Which index the residual is computed against — ruled here

**Primary predictor: the Healthy Places Index 3.0** (Public Health Institute), because it is the
California index built specifically to predict this outcome and it is clean of the circularity that killed
the original pairing. Its published indicator table carries **no health-outcome indicator and no
PLACES-derived indicator** — its indicators across eight policy action areas are drawn from ACS 2015–2019,
CHAS, CalEPA air and water layers, land cover, park access, 2020 voting and 2020 census self-response, and
its single healthcare-access indicator is the ACS insured share. Domain weights were fitted by weighted
quantile sums against USALEEP life expectancy (Economic 0.35, Education 0.18, Social 0.13 leading).

**Two honest consequences of that choice, both of which the app must state on screen:**

1. **The residual is in-sample.** HPI's weights were fitted to maximise association with the very outcome
   the app then measures the residual against. That makes the residual **conservative by construction** —
   which is the strongest possible framing for the buyer (*even the index built to predict this cannot
   explain this tract*) and the honest one to disclose.
2. **HPI does not cover every tract.** Eligibility requires population ≥ 1,500 and group-quarters share
   < 50 %, giving a ranking universe of **7,790 California tracts**, and a handful of eligible tracts had
   life expectancy imputed by geographic nearest-neighbour. Tracts outside that universe get **no
   prediction**, therefore **no residual**, and they render *no estimate* — never zero, never green.

**Secondary comparators, and their strict role.** **SVI 2022** (`RPL_THEMES`, 2018–2022 ACS) and
**CalEnviroScreen 5.0** may be shown as **alternative predictors for sensitivity** and as **designation
comparators** — *of the tracts whose gap is separable, how many are inside the current designation and how
many are outside* — and never as the headline predictor. CalEnviroScreen in particular **may not be the
predictor**, because it now embeds a PLACES health estimate on the predictor side. SVI carries its own
trap: it is a rank, not a scale, and **its ordering differs between the national and state databases**
because the percentile sums are relative to the set being ranked. The app names which SVI database it
used, every time it uses it.

### 1.i PHI — settled here, in §1, not deferred to the design

**Every measured outcome this app renders originates in person-level records.** Life expectancy comes from
death certificates. The condition rates come from emergency-department and inpatient administrative records
and from birth certificates. The most honest possible answer to *why is this place worse than expected*
would require linking those records to services, exposures and individuals.

**The app must never hold, request, or receive any of it — so the question is reshaped in §1 to what an
aggregate can answer.** Three consequences, and they are limits on the product, not on the implementation:

1. **The app asks "which tracts", never "which people".** It consumes only the publishers' own tract-level
   aggregates, which arrive already suppressed, smoothed and flagged by NCHS, CDPH and OEHHA. There is no
   record-level path, no roster, no cohort of individuals, and no re-identifiable row anywhere in it.
   PLACES is instructive on the standard: *"There are no individual-level data."*
2. **It can say that a gap exists; it can never say why.** Attribution requires the linkage the app is
   forbidden. Every screen and every export says the residual is a **screen**, not a finding about a cause,
   and certainly not an evaluation of any programme.
3. **It cannot break out within a tract.** No subgroup, no age band, no race-stratified residual — the
   publishers do not release those at tract level and manufacturing them would be exactly the disclosure
   defect the boundary exists to prevent. A user who needs a stratified answer needs a different instrument
   inside their own perimeter.

**The publishers' own suppression must be rendered, not absorbed.** USALEEP's life expectancy file carries
a flag stating whether a tract's estimate came from **observed data**, from **observed and predicted values
combined**, or from **predicted values only**. A tract whose life expectancy is *exclusively predicted* is
not a measured outcome, and it **may not enter the headline residual** — it renders as its own state. This
is the app's honesty device, and it is a cheaper and more truthful one than any confidence badge.

### 1.j The honest scope — what this is, and what it is not

**It is** a geographic **screen** over published tract aggregates, for prioritisation and for the written
justification that accompanies prioritisation.

**It is not**, and every screen and every export says so:

- **not a determination of any kind** — not a designation, not an eligibility finding, not a legal or
  regulatory conclusion, and not a certification that any place is or is not disadvantaged;
- **not an evaluation** of a programme, a policy or an intervention;
- **not a causal claim** — a residual names a discrepancy, never its reason;
- **not a current-state picture** — see the vintage limits immediately below;
- **not a clinical, individual or household-level statement** about anyone.

**The vintage limit, stated plainly because it is the app's largest honest weakness.** USALEEP is a
**one-time** product covering **2010–2015**, published in 2018 and never updated. The headline outcome is
therefore **more than a decade old**, it predates COVID-19 entirely, and no refresh is scheduled. HPI 3.0's
conditions are ACS 2015–2019. **Every number carries its vintage on screen and in every export**, and the
app never implies currency it does not have. Two consequences follow: the app is honest about being a
**structural** read rather than a current one; and the secondary condition-rate lane matters precisely
because it *is* refreshed at each CalEnviroScreen release, giving a second, newer view at the cost of a
narrower outcome.

### 1.k The market mismatch, stated plainly

**The verified market is US-California** — because that is where the health data is *verifiable*, not
because that is necessarily where the buyer is. The tract-level life expectancy file, the conditions index,
the designating rule and the money attached to it are all Californian and all readable. Nothing in this §1
claims that the strongest commercial buyer is in California, and the design must not be read as making
that claim. A deployment elsewhere would need its own outcome file, its own index and its own rule, and the
app's whole argument depends on those three existing together.

### 1.l Language

**English only.** One language, LTR throughout, no language switcher, no bilingual field aliases or popup
labels. The §2 capability sweep records *i18n — deliberately not used: English-only product decision*, and
a sweep that omits the row reads as a gap.

**Recorded as an out-of-scope finding, not acted on here.** The research did surface a genuine
second-language audience for this buyer: SVI's own Theme 2 carries *persons who speak English "less than
well"* as a vulnerability variable, and California's **Dymally–Alatorre Bilingual Services Act**
(Government Code § 7290 et seq., 1973) obliges state and local agencies to provide materials in any
non-English language spoken by a substantial share — 5 % of a unit's contacts — of the public they serve,
reviewed biennially. That is a real obligation on the buyer's own outputs. **It is not a §1 decision to act
on it**, and it is not this recipe's to reopen; it is recorded so that whoever runs the next allocation
pass has it.

### 1.m The boundaries this design is built inside — this recipe's own words

**Never patient-level data**, under any framing — not de-identified, not sampled, not "just for the demo."
**A suppressed cell says "suppressed"** on screen and in every export, and never renders as zero. **A
model-based estimate carries its interval**, and a geography the model does not cover reads **"no
estimate"**, never `0`. **A residual whose band crosses zero reads "not separable", never as a finding.**
**A generated lane is labelled generated**, wherever the number appears, and is never mixed into a measured
figure — though this app has **no synthetic lane at all**, and that is one of its strengths. **Read-only**
— no write path, no per-feature edit, no case-management surface; the app runs identically on Strata Serve
and on ArcGIS because it never writes to either. **A geographic screen, never a certification** — and every
screen and every export says so. **No keyed provider, no cloud round-trip**; the app runs on-prem behind
the customer's perimeter. **Never truncate silently** — a cap says what it measured and offers to measure
the rest. **English only**, LTR.

Two boundaries specific to this app, added by this study:

- **Reconcile the tract universes by GEOID and report the reconciliation — never join silently.** There are
  now more than three in play: the outcome file covers **8,058** California tracts; the conditions index
  ranks **7,790**; CalEnviroScreen 4.0 scored **8,035** on 2010-vintage geography while CalEnviroScreen 5.0
  is on updated geography; SVI 2022 and PLACES carry their own. **The join is the app's largest silent
  failure mode**, and a join that returns nothing looks exactly like a data gap — so the reconciliation is
  asserted in a test suite as well as rendered.
- **No travel axis anywhere.** This app's axis is **outcome**. A travel or distance measure may not appear
  as an axis, a filter primitive, or a headline number.

### 1.n What Step 2 owes this study

Recorded here so §§2–4 inherit it, not to pre-empt them. **The vintage and reachability of every lane is
owed a re-check**, and §4 owes its own literal output.

1. **The conditions index as a service.** HPI 3.0 is a third-party republication in the shared record; its
   authority, licence and hosting need settling before it becomes the headline predictor.
2. **CalEnviroScreen 5.0 final.** The draft results feature layer is published (OEHHA,
   `services1.arcgis.com/PCHfdHz4GlDNAhBb/…/CES5_Draft/FeatureServer/0`, catalogued January 2026); the
   **final** 5.0 layer and the **Final 2026 DAC Designation** post-date it and must be found, not assumed.
3. **The condition-rate lane's uncertainty.** CalEnviroScreen publishes percentiles for asthma,
   cardiovascular and low-birth-weight indicators; **whether any interval ships with them is unverified.**
   If none does, that lane cannot carry the separability test and must either render its absence explicitly
   or stay off the headline.
4. **Machine access.** `oehha.ca.gov` sits behind a bot filter and refused every machine fetch during this
   study (Incapsula challenge); `cdc.gov` returned **403** to direct fetches, and its documentation was
   read through a mirror. Neither blocks the product — the data is on other hosts — but §4 must record how
   it actually reached each file.
5. **SVI 2022 backend flakiness** is on the record. Cache it.
6. **The PLACES schema split** is on the record and stands: layer 0 names the settlement `PlaceName` while
   layer 1 names it `NAME`/`NAMELSAD`, and binding layer 0's field to layer 1 returns *'outFields'
   parameter is invalid*. **`objectIdFieldName` is absent** on these layers — read it, never assume it.
   PLACES survives in this app only as **context**, never as the outcome axis.

---

## 1.1 Sibling collisions — what other applications in this product family own, and what that forbids here

*Standalone by design. This section names devices, never products, and it is complete in itself: nothing
below may be resolved by looking somewhere else.*

**A sibling application in this family has already shipped, and it owns five devices. None may be reused
here, in any skin, at any scale.**

1. **The coverage curve** — a cumulative distribution of population against a travel measure, with a
   governing rule drawn onto it as a **draggable rule**, where moving the rule re-reads a deficit.
2. **The "who's outside" cohort list** — the named list of places and populations on the far side of that
   rule, adopted row by row into the map and back.
3. **The closure page** — remove a facility from supply and read the same measure **before / after / who
   moves**.
4. **The hearing packet** — a printable, dark-on-white evidence document generated from live application
   state, carrying the finding, the threshold and its authority, the bands, the cohort with its intervals,
   the provenance and the limits.
5. **Population-anchored origins** — measuring from population-weighted settlement anchors rather than
   tract internal points, with the alternative policy **badging every number it emits**.

**Concretely, this application must not:** lead with a draggable threshold on a distribution · render a
"how many people are beyond X" curve · make a named cohort-of-the-excluded its signature list · re-answer
what closing a facility does to anyone's journey · or generate a hearing-style evidence packet as its
centrepiece. **An export is fine; an export shaped as that packet is not.** And the hardest line of all:
**no travel axis anywhere** — not as an axis, not as a filter primitive, not as a headline. That sibling's
denominator is *people who failed a distance test*; **this app's denominator is every tract**, and its most
valuable cell is one that sibling structurally cannot see — a place that is **well served on travel and
still worse than its conditions predict**. Rendering this app's residual over that sibling's cohort was
considered and rejected: a residual computed only over travel-excluded tracts is not a residual, and an app
built that way would confidently report that well-served places have no equity problem.

**The remaining siblings, each with the device it owns and the line it draws here:**

| The sibling's device | What it owns | What that forbids here |
|---|---|---|
| **The designation register** | A published administrative **designation record** — which criterion carried it, its score decomposition, its expiry or withdrawal date, and the programme money it unlocks; scoped into an accumulating tray and exported as a register | **Do not render designation polygons as a primary layer**, do not decompose a designation into component scores, and do not render an expiry or a withdrawal date at all. The designation appears here **only** as a chart-side test result — how many separable tracts fall inside the current designation and how many fall outside — never as symbology, never as the subject |
| **The facility ledger** | A **per-facility record** opened as a two-sided ledger: licensed capability and utilisation against it on one side, observed inbound origins and outbound share on the other | This app never profiles a facility, never opens a per-site record, and never derives a catchment. Facilities are not its unit; tracts are |
| **The ranked investment case** | Candidates ranked **#1..N**, where the **rank order is the app**: rank numerals on the map, cards decomposing into won-versus-transferred, and a **pin-to-compare tray** | **The list here is a brushed selection, released as easily as it is made.** No rank numerals, no rank as navigation, no pin-to-compare tray, and no scoring of a candidate. Ordering a chart's rows is not ranking; presenting an ordinal position as the finding is |
| **The scenario screen** | A header **scenario** selector — surge multiplier, hazard, affected area — driving a full-width KPI strip, gauges and a break-first list | **No scenario control of any kind**, and no full-width KPI strip over a boxed centre map. This app has no hypothetical: it reads what was measured |
| **The two-count divergence** | **Two synced panes** over one geography showing two published counts that should agree and do not, with one legend, one class-break set, a shared stepper and a divergence readout naming both vintages | This is the closest neighbour to this app's own shape and the line must be sharp. **No twin synced panes, no shared stepper, no swipe.** This app's divergence is **one measured outcome against a modelled expectation of it**, on a single map with a chart rail — not one publication's count against another's |
| **The coverage scoreboard** | A bold stat strip over a full-bleed map where **every pan and zoom recomputes** the numbers | **Do not build an extent-driven stat strip as the signature loop.** Charts here recompute on **brush** and on filter; if an extent recompute is wired at all it is subordinate, never the protagonist, and never rendered as huge numerals over a full-bleed map |
| **The funder narrative** | A vertical **scrolling story** over a pinned map stage — the retrospective, funder-facing account of what changed where an organisation worked | **No scrolling story, no narrative sections, no editorial silhouette, and no year-over-year change panel.** That sibling is explicitly barred from using a brushable residual, so the device is this app's — but only in its cross-sectional form. This app reads one moment against its expectation; it does not tell the story of a period |

**One further line, drawn against the shape of this app rather than against a sibling.** Because a
table-first console whose protagonist is a worked queue reads — in ten seconds, without instructions — as
case management on people, **this app ships no queue, no status column, no per-row disposition and no
worked list**. It is a planning and prioritisation surface over aggregates, and its silhouette must say so
before anything is read.

---

## 2. UI design spec — **Step 3b, completed 2026-08-24**

**Template:** **`chart-board` — Chart Board.** Charts are the protagonist. A map holds the left two-thirds;
a right rail carries **three brushable charts**; brushing any of them cross-filters the map and the other
two; every active filter stacks into a **removable chip row** above the map. It must read as analytics
software, not as a map viewer. The template fixes the shape; §1 supplies the loop, the theme and the number.

### 2.0 What §4 changed before this section could be written

Two probe results arrived before the layout, and both are structural. They are stated here because §2 is
unreadable without them, and because a design that quietly worked around either would be dishonest.

**(1) §1.h's primary predictor does not exist as a statewide service.** The "California Healthy Places
Index 3.0" published on a keyless feature service is **2,344 Los Angeles County tracts on 2010 geography in
wkid 2229** — one county, not 9,106 tracts (§4 · **HE-12**). The statewide index is distributed from
`healthyplacesindex.org` behind a registration form, which fails §1.m's on-prem rule twice over. **The
predictor is therefore re-ruled here, on the evidence, to CalEnviroScreen 4.0's conditions material** — and
the re-ruling is *stronger* than the original, for the reasons in §2.1.

**(2) The outcome and the 2022-vintage vulnerability index sit on different census-tract geographies, and
the join between them succeeds.** USALEEP is published on **2010** census tracts. CDC/ATSDR SVI 2022 is on
**2020** census tracts. A GEOID join returns **6,434 of 7,516** rows — 73.9 % of California's population —
with no error, no warning, and a plausible statewide map (§4 · **HE-6**). This is the most dangerous thing
in the whole data model: **§1.m's rule was written against a join that returns nothing; this one returns
most of it.** A builder would ship a map missing a quarter of the state and read the hole as a data gap.

**The consequence is the design's spine: this application runs entirely on 2010 census-tract geography, and
it says so on every screen and in every export.** Measured, the 2010 chain nests perfectly:

```
8,057 tract polygons (TIGER 2019 file = 2010 census tracts)
  |-- 8,035 CalEnviroScreen 4.0 scored tracts      (1 CES4 tract outside the polygon set — HE-9)
       |-- 7,516 tracts carrying a measured life expectancy    (0 orphans — HE-5, HE-8)
            |-- 7,105 that also carry all six predictor percentiles   (HE-10)
                 |-- 1,090 separable  ->  762 worse · 328 better
```

**The alternative was considered and rejected.** Crosswalking USALEEP forward to 2020 tracts means
allocating a *measured* life expectancy across a boundary split. Allocation is a modelling act, an
allocated value is not a measurement, and an app that did it silently would be inventing the number it
exists to publish. **SVI 2022 therefore appears nowhere in this application** — not as a predictor, not as
a comparator, not as a layer — and §2.6's capability sweep records that omission with this reason.

### 2.1 The predictor, re-ruled on the evidence

**The predictor is a least-squares fit of measured life expectancy on CalEnviroScreen 4.0's six conditions
percentiles, with all three of its health-outcome indicators held out.**

| In the predictor | Held out, and why |
|---|---|
| `PollutionP` — Pollution Burden percentile | `asthmaP` — emergency-department asthma visits: **a health outcome** |
| `povP` — poverty percentile | `cvdP` — emergency-department cardiovascular visits: **a health outcome** |
| `eduP` — educational attainment percentile | `lbwP` — low birth weight: **a health outcome** |
| `unempP` — unemployment percentile | |
| `lingP` — linguistic isolation percentile | |
| `housingBP` — housing-cost burden percentile | |

Three things follow, and all three are stated on screen.

1. **The circularity that killed §1.a's original pairing is gone.** §1.a's objection was that a modelled
   prevalence regressed against a demographic index is expectation-minus-expectation. Here the outcome is
   **measured from death certificates** and the predictor contains **no health measure at all**. §1.h ruled
   that CalEnviroScreen "may not be the predictor, because it now embeds a PLACES health estimate" — that
   objection is against **5.0**, whose `DiabetesPrev` field is confirmed on the wire in §4 (**HE-13**).
   **4.0 carries no PLACES-derived indicator**, and its three health indicators are excluded above regardless.
2. **This predictor was not fitted to this outcome by its publisher.** §1.h had to disclose that HPI's
   weights were tuned against USALEEP, making the residual conservative by construction. CalEnviroScreen's
   percentiles were built for a pollution-and-conditions designation, not to predict life expectancy. **The
   in-sample caveat is gone**, the fit is genuinely out-of-sample, and R² is therefore a real number.
3. **The three excluded indicators become the app's second lane.** §1.a proposed exactly this — "condition
   rates from administrative records: asthma ED visits, cardiovascular ED visits, low birth weight". They
   are published on the same layer, on the same geography, and they appear **as context beside the residual,
   never inside it**. They **cannot carry the separability test**, because CalEnviroScreen publishes **no
   interval on any indicator** (§4 · **HE-15**), and the app says so wherever they appear — which settles
   §1.n's open question 3 in the negative.

**The fit, measured in §4 and printed inside the app** (`n = 7,105`, R² = **0.3916**, residual SD **2.66
years**, mean published standard error **1.96 years**):

```
e(0) = 83.2968
     + 0.002682 x PollutionP   - 0.024211 x eduP      + 0.038354 x lingP
     - 0.066743 x povP         - 0.008074 x unempP    - 0.001482 x housingBP
```

**The coefficients are shown and are explicitly not causal.** `lingP` carries a *positive* sign —
tracts with more linguistic isolation live longer, conditional on the rest — which is a well-known
population-composition signal and emphatically not a policy instruction. The method panel says so in one
line, next to the numbers, because a buyer who exports this will be asked about that sign.

### 2.2 The signature loop, end to end

> **Brush a band of the residual distribution. The map repaints to that band alone, the observed-versus-
> expected scatter re-scopes, the designation split recomputes, and a removable chip appears above the map
> naming the band. Release the brush and everything returns.**

One gesture, four surfaces, no modal, no submit. Two subordinate loops sit around it: clicking a
conditions-decile bar stacks a second chip; clicking a tract pins its record — residual, band, both inputs,
its designation status, its vintages — into the detail pane, and clicking it again releases it.

**The number the loop exists to deliver**, measured in §4 and rendered as the one headline KPI:

> **Of the 762 California tracts whose life expectancy is measurably worse than the state's own conditions
> index predicts, 512 — holding 2,566,562 people — lie OUTSIDE the SB 535 Disadvantaged Communities
> designation.** Inside it: 250.

That sentence is the product. It is computed from three published layers, it is reproducible from §4, and
no publisher issues it.

### 2.3 The five rendered states — the hardest thing this layout carries

§1.g's consequence, now measured: **84.7 % of California reads *not separable*.** That is not a caveat for a
footnote; it is most of the map, and the layout is built around it rather than in spite of it. Every one of
the 8,057 tracts renders in exactly one of five states, each with **equal standing in the legend, the chart
rail, the table and every export**:

| State | n | What it means | How it renders |
|---|---|---|---|
| **Worse than expected** | **762** | the residual is below zero by more than its own 95 % band | diverging ramp, warm limb, **plus a 1 px outline in `fg`** |
| **Better than expected** | **328** | the residual is above zero by more than its own 95 % band | diverging ramp, cool limb, **plus the same outline** |
| **Not separable** | **6,015** | the tract has a residual and it is not distinguishable from noise | flat neutral ground, no ramp, **no outline** |
| **No prediction** | **411** | a measured life expectancy exists, but at least one conditions percentile is unpublished | diagonal hatch, neutral |
| **No outcome** | **541** | no life expectancy is published for this tract at all | dotted hatch, neutral — **never zero, never green** |

**The outline, not the fill, carries separability.** The smallest separable residuals sit close to the
neutral ground by design (measured in §2.5: a −1.5-year fill is 1.68:1 against the ground). If fill alone
carried the distinction, a ±2-year finding would be invisible and the reader would infer there was nothing
there. An outline is categorical, reads at every zoom, and survives greyscale printing.

**"Not separable" is a selectable state, not a residue.** It has a legend row, a chip, a chart class and a
table filter, exactly like the other four. A user can brush it, count it and export it.

### 2.4 The layout — inlined skeleton

*Desktop, 1440 × 900. The `chart-board` silhouette: map left, three brushable charts right, chips on top.*

```
+==============================================================================================+
| HEADER  Health Equity Overlay - California                       [ light | dark ]            |
|         A geographic SCREEN, not a determination.  2010 census tracts.                       |
|         Life expectancy 2010-2015 (NCHS) | conditions CalEnviroScreen 4.0 (2021) | English    |
+==============================================================================================+
| CHIPS  [ residual -6.0 to -2.0 yr  x ] [ conditions decile 8  x ] [ outside SB 535 DAC  x ]  |
|        [ clear all ]                                            showing 218 of 8,057 tracts  |
+=================================================+============================================+
|                                                 | 1  RESIDUAL DISTRIBUTION      (brushable)  |
|                                                 |    years of life expectancy vs expected    |
|    M A P                                        |         .:||||:.                           |
|    8,057 tracts, five states                    |    ---[####]--------|0|---------           |
|    diverging ramp on the separable set          |    n=7,105  separable 1,090  (15.3%)       |
|    flat ground for "not separable"              +--------------------------------------------+
|    hatch for "no prediction" / "no outcome"     | 2  OBSERVED vs EXPECTED      (brushable)   |
|    1px outline = separable                      |    e(0) measured  ^                        |
|                                                 |                   |    . :.               |
|    [legend, interactive, 5 rows + ramp]         |                   |  .:#:.                |
|                                                 |                   +----------> expected   |
|                                                 |    R2 = 0.3916   resid SD 2.66 yr          |
|                                                 +--------------------------------------------+
|                                                 | 3  CONDITIONS DECILE         (brushable)   |
|                                                 |    CES 4.0 decile 1..10 x count            |
|                                                 |    [] [] [] [] [] [] [] [] [] []           |
|                                                 |    stacked: worse / better / not separable |
|                                                 +--------------------------------------------+
|                                                 | 4  DESIGNATION SPLIT                       |
|                                                 |    inside SB 535 DAC   250 |||             |
|                                                 |    outside             512 ||||||||        |
+=================================================+============================================+
| FOOTER  [KPI] worse & outside designation: 512 tracts / 2,566,562 people                      |
|         [ method ]  [ table ]  [ export CSV ]        every export carries the limits block    |
+==============================================================================================+
```

**Detail pane.** Clicking a tract opens a `feature-info` record in place of chart 3 (a `views` tab pair
`Charts | Tract`), carrying: GEOID and name · **life expectancy 80.4 yr, published SE 1.97 yr** · expected
78.1 yr · **residual −2.3 yr, 95 % band ±3.86 yr → NOT SEPARABLE** · the six predictor percentiles · the
three condition-rate indicators marked *no interval published* · designation status · **both vintages**.

**Phone (< 720 px).** The `splitter` collapses to a `column`: chips, then map at 55 vh, then the three
charts stacked full-width in the same order, then the KPI. Brushing still cross-filters; the map is never
hidden behind a tab, because the chip row is meaningless without the thing it is scoping.

### 2.5 `ThemeSpec` — with its measured contrast

Two modes, both authored; the basemap follows the theme (§6c of the component manifest — no wiring), and
the `theme-switch` `initial` matches `theme.mode` so the two agree at load.

```jsonc
"theme": {
  "mode": "light",
  "colors": {
    "primary":  "#175E9E",   "secondary": "#54606F",
    "success":  "#17557F",   "info":      "#175E9E",
    "warning":  "#6B5A1E",   "danger":    "#A02C1E",
    "light":    "#F4F6F8",   "dark":      "#15181D"
  },
  "fonts": { "scale": "compact" },
  "variables": {
    "--strata-app-bg":   "#FFFFFF", "--strata-panel-bg": "#F4F6F8",
    "--strata-fg":       "#15181D", "--strata-muted":    "#54606F",
    "--strata-border":   "#D7DCE3", "--strata-border-strong": "#7C8796",
    "--strata-radius-md": "4px",    "--strata-motion-base": "120ms"
  },
  "basemap": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" }
}
```

The pair is the catalog's **faint-shading pair** — VersaTiles OSM Gray / OSM Gray Dark, keyless and
`commercial-ok`, paired with each other. This map is a calm grey field, three hatch textures and thin
outlines; the busy OpenStreetMap standard ground (`osm` / `osm-dark`) shows its terrain tints through
all of them, and the quiet grey ground does not.

**Dark mode** swaps `app-bg` `#0F1216` · `panel-bg` `#181D24` · `fg` `#E9EDF2` · `muted` `#9BA7B6` ·
`border` `#2B333E` · `border-strong` `#646F7E` · `primary` `#7CBCF0` · `danger` `#F09A87` ·
`success` `#8CC6EE` · `warning` `#D8C066`.

**Measured contrast** — computed with the WCAG 2.x relative-luminance formula, not asserted. **Every
informational state clears 4.5:1 in both modes against both surfaces:**

| Token / state | light on `app-bg` | light on `panel-bg` | dark on `app-bg` | dark on `panel-bg` |
|---|---|---|---|---|
| `fg` | **17.79:1** | 16.42:1 | **15.97:1** | 14.40:1 |
| `muted` | **6.40:1** | 5.91:1 | **7.69:1** | 6.93:1 |
| `primary` | **6.71:1** | 6.19:1 | **9.22:1** | 8.31:1 |
| *worse (separable)* | **7.31:1** | 6.75:1 | **8.65:1** | 7.80:1 |
| *better (separable)* | **7.95:1** | 7.34:1 | **10.22:1** | 9.22:1 |
| *not separable* | **5.95:1** | 5.49:1 | **8.84:1** | 7.97:1 |
| *no prediction* | **6.76:1** | 6.24:1 | **10.42:1** | 9.40:1 |
| *no outcome* | **8.24:1** | 7.61:1 | **6.28:1** | 5.67:1 |
| `border-strong` (control boundary, non-text 3:1) | 3.64:1 | **3.36:1** | 3.68:1 | **3.32:1** |

`border` (**1.38:1** light / 1.47:1 dark) is **decorative only** — it separates panels and never bounds an
interactive control. Every control boundary uses `border-strong`, which clears the 3:1 non-text threshold.

**The residual ramp**, measured against the not-separable ground (`#E3E6EA` light / `#242B34` dark):

| class | light fill | vs ground | dark fill | vs ground |
|---|---|---|---|---|
| −6 yr | `#8C2314` | 7.09:1 | `#F5B3A2` | 8.06:1 |
| −3 yr | `#C05B45` | 3.48:1 | `#E0836B` | 5.19:1 |
| −1.5 yr | `#E2A493` | **1.68:1** | `#B25340` | 2.86:1 |
| +1.5 yr | `#93BEDD` | **1.57:1** | `#3E739B` | 2.81:1 |
| +3 yr | `#4A8FBF` | 2.81:1 | `#6BA9D6` | 5.63:1 |
| +6 yr | `#12507C` | 6.81:1 | `#A9D2F0` | 8.95:1 |

The two innermost classes are deliberately close to the ground — a barely-separable tract *should* look
barely separable — which is exactly why separability is carried by the outline (§2.3) and never by fill
alone. The ramp is a diverging red–blue pair from `@strata/theme/palettes` `DIVERGING.RdBu`; the five state
chips use `CATEGORICAL` (Okabe-Ito, colourblind-safe).

**The visual character, in two sentences.** A quiet analytical instrument in the register of a statistical
agency's own output: near-white or near-black ground, one accent, compact type, 4 px radii, 120 ms motion,
and no decoration anywhere. Almost all of the colour budget is spent on the 1,090 tracts that earned it,
and the 6,015 that did not are a calm grey field you can still see through.

### 2.6 Capability sweep — every major capability, used or refused with a reason

*"Didn't think of it" is not a reason. A row left out reads as an oversight, so nothing is left out.*

| Capability | Used here / deliberately not used |
|---|---|
| **i18n / bilingual** | **Deliberately not used: English-only product decision.** One language, LTR throughout, no `lang-switch`, no locale table, no bilingual field aliases or popup labels. Every label, alias, KPI caption, chip, export header and PDF string is English |
| `map` (StrataMap) | **Used** — the left two-thirds, store-driven, with the standard map controls (zoom in · zoom out · fit \| layers · basemap · legend · full screen; resizable Layers / Basemap drawer). `mapControls: { scale: true }` — no tools |
| `chart` (histogram) | **Used** — chart 1, the residual distribution, brushable. The signature loop starts here |
| `chart` (scatter) | **Used** — chart 2, observed versus expected, brushable |
| `carto` (category widget) | **Used** — chart 3, conditions decile 1..10 with the five states stacked; emits `categorySelect` |
| `stacked-bar` | **Used** — chart 4, the designation split (inside / outside SB 535 DAC) |
| `kpi` (+ `stat` + dataSource) | **Used** — the headline count and population, live off the bound source with no `connections` needed |
| `legend` (interactive) | **Used** — five state rows plus the ramp; click hides, shift-click isolates, `Esc` clears |
| `filter` (FilterPanel) | **Used** — inside the method drawer, for county and state predicates; emits `filterChange` |
| `table` (AttributeTablePanel) | **Used** — the tract table in a `window`, source-bound to the live filtered view; row click adopts, click again releases; CSV export |
| `feature-info` | **Used** — the pinned tract record in the `Tract` tab |
| `data-actions` | **Used** — quick actions on a brushed selection: zoom, view in table, export |
| `text` | **Used** — the method panel (coefficients, R², n), the limits block, every vintage caption |
| `theme-switch` | **Used** — header, `initial: "light"` matching `theme.mode` |
| `views` (tabs) | **Used** — `Charts | Tract` in the rail's third slot |
| `splitter` | **Used** — the map/rail divide, `orientation: "h"`, `sizes: [66, 34]`, resizable |
| `panel` / `window` | **Used** — the table opens in a `window`; the method drawer is a right-docked `panel` |
| `flow-row` | **Used** — the chip row wraps |
| **NEW WIDGET `filter-chips`** | **Used** — §2.9, with a named fallback. The template's chip row has no registry widget |
| `layer-panel` | **Not used** as a docked panel — the app has one operational layer plus two comparators, and the legend already toggles state classes. The standard cluster's Layers drawer (eye, inline legend, Layer information, transparency, order) is the layer list |
| `basemap` widget | **Not used** as a docked widget — the basemap follows the theme (§6c). The standard cluster's Basemap drawer is always present (Recommended + More, Follow the theme); an explicit pick outranks the theme until Follow is chosen again |
| `search` / `geocode` | **Not used** — the unit of answer is a tract, not an address; an address box invites "is *my* house affected", which is a per-person reading this app must refuse |
| `near-me` | **Not used** — same reason, plus it implies a proximity question and **§1.m bars any travel axis** |
| `directions` / routing / isochrones | **Not used** — **§1.m: no travel axis anywhere**, not as an axis, a filter primitive or a headline. No routing engine is named because none is needed |
| `measure` | **Not used** — no distance question exists in this app |
| `draw` / `sketch` | **Not used** — a sketch-scope selection is a sibling application's device (the scoped tray); the selection here is a brush, released as easily as made |
| `time-slider` / `date-filter` | **Not used** — the outcome is a **single 2010–2015 period** and the conditions index a single 2021 release. There is no time axis to slide, and manufacturing one would imply currency the data does not have |
| `bookmarks` | **Not used** — saved viewpoints imply a tour; the chip row already carries reproducible scope, and a bookmark that restores a viewpoint but not a brush would be misleading |
| `swipe` | **Not used** — **a two-pane synced comparison is a sibling application's signature device** and may not be reproduced here in any skin |
| `gauge` | **Not used** — a 0–100 arc implies a target or a score. This app has neither; its number is a signed quantity with a band |
| `sparkline` | **Not used** — a sparkline implies a series over time; see the time-slider row |
| `analysis` (Turf registry) | **Not used** — buffer/hexbin/hotspot/overlay all *create* geometry. Every number here is attached to a published tract, and a hotspot surface over a residual would smooth exactly the uncertainty the app exists to preserve |
| `weighted-overlay` | **Not used** — user-tunable weights would let a reader dial the finding. The fit is published, printed and fixed |
| `elevation`, `status-bar`, `coordinates` | **Not used** — no terrain question; a coordinate readout is instrument chrome for a screening tool with a tract-level unit |
| `image` / `video` / `embed` | **Not used** — no media lane; nothing here is illustrated |
| `edit` / `applyEdits` / attachments | **Not used** — **read-only by boundary.** No write path, no per-feature edit, no case-management surface. The app runs identically on Strata Serve and on ArcGIS because it never writes to either |
| `add-data` | **Not used** — an arbitrary user layer would land on 2020 geography and silently mis-join (**HE-6**). The data model is fixed and stated |
| `print` widget | **Not used — Planned.** The `print` map-tool wrapper is not shipped; export runs through `table`'s CSV/GeoJSON and the `export` data action instead, so nothing is stubbed. Recorded in §7 |
| `export` / atlas / report | **Used in part** — CSV and GeoJSON of the live filtered view, each row carrying its state, its band and both vintages. **Atlas and composed-PDF report are deliberately not used**: a printed evidence document laid out as a narrative packet is a sibling application's device (§1.1) and is barred here |
| `share` / deep link | **Used** — `setUrlParam` on `filterChange`, so a scope is reproducible in a grant footnote. No `share` widget: the URL bar is enough and a share panel invites publishing a screening result as a finding |
| `splash` | **Used** — a dismissible first-load overlay carrying the limits block: screen not determination, both vintages, 2010 geography, `once: true` |
| `header` / `footer` app-shell | **Used** — header carries the scope sentence and the theme switch; footer carries the KPI and the export row |
| `page-nav` / multi-page | **Not used** — one question, one screen. A second page would either duplicate the rail or become a narrative, and **a scrolling narrative is a sibling application's device** |
| animation (`animate`, `stagger`, `autoPlay`) | **Not used** except the theme layer's own 120 ms state transitions. Entrance motion on a statistical instrument reads as persuasion; `autoPlay` would rotate a finding unattended |
| DataSource linking (`sourceId` / `fromWidget`) | **Used** — the derived tract layer is one source; `kpi`, `table` and `feature-info` bind to it and link with no `connections` |
| `dataSource.fromWidget` (output registry) | **Used** — `filter` publishes its result rows; `table` and the KPI consume them |
| arcade | **Not used** — every derived value is computed once at build time and published as a real field, so it can be asserted in a test. An expression evaluated at draw time cannot be |
| theme roles / type scale / motion / states | **Used** — full structured `ThemeSpec` (§2.5), both modes, measured |
| basemap-follows-theme | **Used** — `{follow: true, light: "vt-gray", dark: "vt-gray-dark"}`, the catalog's keyless faint-shading pair (§2.5) |
| cluster / heatmap symbology | **Not used** — the features are polygons; clustering is a point device |
| `askEnabled` / conversational AI | **Not used** — off in this release by house rule, and a natural-language layer over a screening residual is exactly where a causal claim would get manufactured |

### 2.7 The `AppLayout` sketch

```jsonc
{
  "version": "1",
  "theme": { /* §2.5 */ },
  "splash": {
    "title": "A geographic screen, not a determination",
    "body": "This application compares a measured life expectancy (NCHS USALEEP, 2010-2015) with what California's own conditions index (CalEnviroScreen 4.0, 2021) predicts for the same tract. It runs on 2010 census tracts. It is a screening and prioritisation tool: it is not a designation, not an eligibility finding, not an evaluation of any programme, and not a causal claim. A tract whose residual band crosses zero reads 'not separable' and is not a finding.",
    "dismissible": true, "once": true
  },
  "pages": [{
    "id": "overlay", "type": "fixed",
    "header": { "kind": "row", "gap": 12, "children": [
      { "kind": "widget", "widget": { "id": "title", "type": "text",
          "props": { "as": "h2", "content": "Health Equity Overlay — California" } } },
      { "kind": "widget", "widget": { "id": "scope-note", "type": "text",
          "props": { "as": "p", "content": "A geographic SCREEN, not a determination · 2010 census tracts · life expectancy 2010–2015 (NCHS USALEEP) · conditions CalEnviroScreen 4.0 (2021)" } } },
      { "kind": "widget", "widget": { "id": "theme", "type": "theme-switch",
          "props": { "initial": "light" } } }
    ]},
    "root": { "kind": "column", "gap": 0, "children": [

      { "kind": "flow-row", "gap": 6, "children": [
        { "kind": "widget", "widget": { "id": "chips", "type": "filter-chips",
            "props": { "watch": ["resid-hist","scatter","decile-bars","dac-split","flt"],
                       "emptyLabel": "showing all 8,057 tracts",
                       "countTemplate": "showing {n} of 8,057 tracts",
                       "clearAllLabel": "clear all" },
            "dataSource": { "layerId": "tracts-2010-residual" } } }
      ]},

      { "kind": "splitter", "orientation": "h", "sizes": [66, 34], "minSizes": [40, 24],
        "resizable": true, "children": [

        { "kind": "column", "gap": 0, "children": [
          { "kind": "widget", "widget": { "id": "the-map", "type": "map",
              "props": { "config": { "$ref": "layers.json" },
                         "mapControls": { "scale": true } } } },
          { "kind": "widget", "widget": { "id": "state-legend", "type": "legend",
              "props": { "title": "Tract state", "interactive": true, "visibleOnly": true } } }
        ]},

        { "kind": "column", "gap": 8, "children": [

          { "kind": "card", "children": [
            { "kind": "widget", "widget": { "id": "resid-hist", "type": "chart",
                "props": { "charts": [{
                   "id": "residual", "kind": "histogram", "title": "Residual — years of life expectancy vs expected",
                   "layerId": "tracts-2010-residual", "field": "resid_yr" }] },
                "dataSource": { "layerId": "tracts-2010-residual" } } } ]},

          { "kind": "card", "children": [
            { "kind": "widget", "widget": { "id": "scatter", "type": "chart",
                "props": { "charts": [{
                   "id": "obs-exp", "kind": "scatter", "title": "Observed vs expected life expectancy",
                   "layerId": "tracts-2010-residual", "field": "expected_yr", "valueField": "le_yr" }] },
                "dataSource": { "layerId": "tracts-2010-residual" } } } ]},

          { "kind": "views", "nav": "tabs", "views": [
            { "id": "charts", "title": "Charts", "content": { "kind": "column", "gap": 8, "children": [
              { "kind": "widget", "widget": { "id": "decile-bars", "type": "carto",
                  "props": { "title": "Conditions decile (CalEnviroScreen 4.0)",
                             "widgets": [{ "id": "decile", "kind": "category",
                               "layerId": "tracts-2010-residual", "field": "ces4_decile",
                               "operation": "count", "limit": 10 }] } } },
              { "kind": "widget", "widget": { "id": "dac-split", "type": "carto",
                  "props": { "title": "SB 535 Disadvantaged Communities designation",
                             "widgets": [{ "id": "dac", "kind": "category",
                               "layerId": "tracts-2010-residual", "field": "dac_status",
                               "operation": "count", "limit": 2 }] } } }
            ]}},
            { "id": "tract", "title": "Tract", "content": {
              "kind": "widget", "widget": { "id": "tract-info", "type": "feature-info",
                "props": { "title": "Tract record",
                           "emptyText": "Click a tract on the map, or a row in the table." },
                "dataSource": { "layerId": "tracts-2010-residual" } } } }
          ]}
        ]}
      ]},

      { "kind": "row", "gap": 12, "children": [
        { "kind": "widget", "widget": { "id": "kpi-worse-outside", "type": "kpi",
            "props": { "label": "Worse than expected AND outside the SB 535 designation",
                       "unit": "tracts", "stat": { "field": "OBJECTID", "op": "count" } },
            "dataSource": { "layerId": "tracts-2010-residual",
                            "where": "state='worse' AND dac_status='outside'" } } },
        { "kind": "widget", "widget": { "id": "kpi-pop", "type": "kpi",
            "props": { "label": "People in those tracts", "unit": "people",
                       "stat": { "field": "pop_acs2019", "op": "sum" } },
            "dataSource": { "layerId": "tracts-2010-residual",
                            "where": "state='worse' AND dac_status='outside'" } } },
        { "kind": "widget", "widget": { "id": "acts", "type": "data-actions",
            "props": { "hideWhenEmpty": false } } },
        { "kind": "widget", "widget": { "id": "open-method", "type": "button",
            "props": { "label": "Method", "variant": "ghost" } } },
        { "kind": "widget", "widget": { "id": "open-table", "type": "button",
            "props": { "label": "Table", "variant": "ghost" } } }
      ]}
    ]},

    "footer": { "kind": "widget", "widget": { "id": "limits", "type": "text",
      "props": { "as": "p", "content": "SCREEN, NOT A DETERMINATION — not a designation, not an eligibility finding, not an evaluation, not a causal claim, not a statement about any individual. Life expectancy: NCHS/NAPHSIS/RWJF USALEEP 2010–2015, published 2018, never updated. Conditions: OEHHA CalEnviroScreen 4.0, October 2021. Geography: 2010 census tracts (TIGER 2019). A band crossing zero reads 'not separable'. A tract with no published estimate reads 'no estimate', never zero. English only." } } }
  }],

  "connections": [ /* §2.8 */ ]
}
```

Two containers hold the modal surfaces, declared as siblings of `root` children and opened by `showHide`:

```jsonc
{ "kind": "window", "id": "table-win", "title": "Tracts", "modal": false, "open": false,
  "children": [ { "kind": "widget", "widget": { "id": "tbl", "type": "table",
      "props": { "oidField": "OBJECTID",
                 "fieldAliases": { "geoid": "Tract GEOID", "le_yr": "Life expectancy (yr)",
                   "se_yr": "Published SE (yr)", "expected_yr": "Expected (yr)",
                   "resid_yr": "Residual (yr)", "band_yr": "95% band (± yr)",
                   "state": "State", "dac_status": "SB 535 designation",
                   "le_flag": "NCHS life-table flag", "pop_acs2019": "Population (ACS 2019)" } },
      "dataSource": { "layerId": "tracts-2010-residual" } } } ] },

{ "kind": "panel", "id": "method-panel", "dock": "right", "title": "Method", "open": false,
  "width": 360, "minWidth": 280, "maxWidth": 560, "collapsible": true, "children": [
  { "kind": "widget", "widget": { "id": "method-text", "type": "text",
      "props": { "as": "p", "content": "EXPECTED LIFE EXPECTANCY is an ordinary least-squares fit of measured life expectancy on six CalEnviroScreen 4.0 conditions percentiles, over the 7,105 California tracts that carry all seven values.\n\ne(0) = 83.2968 + 0.002682·PollutionP − 0.024211·eduP + 0.038354·lingP − 0.066743·povP − 0.008074·unempP − 0.001482·housingBP\n\nn = 7,105 · R² = 0.3916 · residual SD = 2.66 yr · mean published SE of the outcome = 1.96 yr.\n\nTHE COEFFICIENTS ARE NOT CAUSAL. Linguistic isolation carries a positive sign; that is a population-composition signal, not a policy instruction.\n\nCalEnviroScreen's three health indicators (asthma ED visits, cardiovascular ED visits, low birth weight) are DELIBERATELY EXCLUDED from the predictor because they are health outcomes. They are shown as context only, and CalEnviroScreen publishes NO INTERVAL on any of them.\n\nSEPARABLE means |residual| > 1.96 × the outcome's own published standard error. 1,090 of 7,105 tracts are separable (15.3%); 6,015 are not, and 'not separable' is a rendered state, not a blank." } } },
  { "kind": "widget", "widget": { "id": "flt", "type": "filter",
      "props": { "layerId": "tracts-2010-residual", "fields": [
        { "name": "county_name", "label": "County", "type": "string" },
        { "name": "state", "label": "Tract state", "type": "string" },
        { "name": "dac_status", "label": "SB 535 designation", "type": "string" },
        { "name": "ces4_decile", "label": "Conditions decile", "type": "number" } ] } } }
]}
```

**The map chrome is the standard map controls** (`@strata/map-controls`): the fixed cluster top-right —
zoom in · zoom out · fit California | layers · basemap · legend · full screen — never reordered or
removed. The Layers / Basemap drawer opens beside it and is **resizable** (an edge grip, drag or arrow
keys, 260–520 px; the dragged width is session state). Keys: `L` layers · `B` basemap · `G` legend ·
`F` fit. **`Esc` closes one thing per press, in this order: an open popup first (the adopted tract's
popup — closing it releases the tract), then an open drawer, then the app's own chain** (splash →
method drawer → table window → selection → isolate → hidden classes → residual brush → expected brush →
the rest of the scope). Stacking follows `@strata/map-controls` 1.0.3: drawer 40 < map popup 42 < cluster 43,
and the app's table window, method drawer and status line at 50 (the splash at 60) — no `--smc-z` override.

### 2.8 Connections — the interactivity table

*Floor is 3; this is 16, and **every widget with an id participates**. All are shipped triggers and shipped
actions (`@strata/actions`). `rangeSelect` carries `{layerId, field, min, max}` — the histogram and scatter
brush; `categorySelect` carries `{layerId, field, value}` — a bar, a legend class, a decile.*

| # | from | trigger | to | action | options | User-visible behaviour |
|---|---|---|---|---|---|---|
| 1 | `resid-hist` | `rangeSelect` | `the-map` | `filter` | — | **The signature loop.** Brushing a band of the residual distribution repaints the map to that band alone |
| 2 | `resid-hist` | `rangeSelect` | `scatter` | `filter` | — | The observed-versus-expected cloud re-scopes to the brushed band |
| 3 | `resid-hist` | `rangeSelect` | `decile-bars` | `filter` | — | The conditions-decile bars recount inside the band — the "which conditions do these tracts have" read |
| 4 | `resid-hist` | `rangeSelect` | `dac-split` | `filter` | — | The designation split recomputes: how many of the brushed tracts are outside SB 535 |
| 5 | `resid-hist` | `rangeSelect` | `tbl` | `filter` | — | The table shows exactly the brushed tracts |
| 6 | `resid-hist` | `rangeSelect` | — | `setUrlParam` | `{param:"resid"}` | The scope becomes a deep link — reproducible in a grant footnote |
| 7 | `scatter` | `rangeSelect` | `the-map` | `filter` | — | Brushing the scatter (an expected-value band) filters the map — the reverse read |
| 8 | `scatter` | `rangeSelect` | `resid-hist` | `filter` | — | The histogram re-bins inside the scatter brush; the two charts cross-filter each other |
| 9 | `decile-bars` | `categorySelect` | `the-map` | `filter` | — | Clicking decile 8 stacks a second chip and narrows the map without clearing the first |
| 10 | `decile-bars` | `categorySelect` | `resid-hist` | `filter` | — | The distribution re-draws inside that decile — "is this decile unusual?" |
| 11 | `dac-split` | `categorySelect` | `the-map` | `filter` | — | Clicking *outside the designation* isolates the 512 tracts that are the product's headline |
| 12 | `state-legend` | `categorySelect` | `the-map` | `filter` | — | Clicking a state row hides it; shift-click isolates it. **"Not separable" is clickable like any other state** |
| 13 | `flt` | `filterChange` | `the-map` | `filter` | — | County / state / designation / decile predicates from the method drawer drive the map |
| 14 | `tbl` | `rowSelect` | `the-map` | `zoomTo` | `{layerId:"tracts-2010-residual"}` | A row click adopts the tract and flies to it; clicking it again **releases** — empty `oids` clears the highlight |
| 15 | `tbl` | `rowSelect` | `the-map` | `flash` | `{layerId:"tracts-2010-residual"}` | The adopted tract flashes on arrival so it is findable in a grey field |
| 16 | `the-map` | `featureSelect` | `tract-info` | `viewInTable` | — | Clicking a tract pins its full record — value, SE, expected, residual, band, state, designation, vintages |
| 17 | `open-table` | `buttonClick` | `table-win` | `showHide` | `{hidden:false}` | Opens the tract table window |
| 18 | `open-method` | `buttonClick` | `method-panel` | `showHide` | `{hidden:false}` | Opens the method drawer — the coefficients, R², n and the exclusions |
| 19 | `chips` | `filterChange` | `the-map` | `filter` | — | Removing a chip lifts exactly that predicate and leaves the rest standing |
| 20 | `chips` | `filterChange` | `resid-hist` | `filter` | — | …and every chart follows the reduced predicate |

`kpi-worse-outside`, `kpi-pop`, `tract-info` and `tbl` are additionally **source-linked** — they share
`dataSource.layerId` with the map, so they recompute on any filter with **no `connections` at all**
(`DataSourceManager` auto-wrap). `acts` (`data-actions`) auto-tracks the bus selection. `title`,
`scope-note`, `limits` and `method-text` are static text and emit nothing by design.

> **Connections 17 and 18 depend on `buttonClick`, which is a Phase-2 trigger whose bus layer is shipped
> and whose `button` emitter is not yet wired.** The fallback ships in the same layout and needs no code:
> the table is also reachable from `data-actions`' *view in table*, and the method drawer is a `panel` with
> `collapsible: true` and its own header toggle, so it opens with a click on its own chrome whether or not
> the button emits. Recorded in §7.

### 2.9 New widget — `filter-chips` (§10.2 escape hatch, with its fallback)

The `chart-board` template requires that "filters stack into a chip row". **No registry widget renders one**
— `list`/`gallery` needs a `renderItem` function, which an `AppLayout` JSON cannot carry, and a static
`flow-row` of `button`s cannot follow a dynamic predicate set. The gap is real, so the widget is proposed
inside the widget contract rather than the silhouette being abandoned.

| | |
|---|---|
| **Registry key** | `filter-chips` |
| **Purpose** | Render one removable chip per active predicate on the app's live filter state; removing a chip lifts exactly that predicate and republishes the reduced `where` |
| **Delivery path** | **App-local** — shipped with the app and registered via `<StrataApp registry={{ "filter-chips": FilterChips }}>`. No core change. Promote to `@strata/core-map` only after it proves out |
| **Props** | `watch: string[]` (widget ids whose predicates it displays) · `emptyLabel?: string` · `countTemplate?: string` (`"{n}"` interpolated) · `clearAllLabel?: string` · `maxChips?: number` (default 8; **beyond it a `+N more` chip, never a silent truncation**) |
| **Emitted triggers** | `filterChange` `{layerId, where}` on removal or clear-all — and **only** that |
| **Honored actions** | `filter` (adopt an external predicate as a chip), `showHide` |
| **dataSource** | `{ layerId }` — the layer whose `definitionExpression` it mirrors; it reads the resolved `source`, never fetches around it |
| **Visual contract** | `--strata-*` tokens only: `panel-bg` chip ground, `border-strong` boundary, `fg` label, `muted` the remove glyph; states from the theme stylesheet; LTR (English-only app) |
| **THE FALLBACK, and it ships in the same file** | A `text` widget bound to the same source, rendering the active scope as one English sentence (*"showing 218 of 8,057 tracts — residual −6.0 to −2.0 yr, conditions decile 8, outside SB 535"*), beside the `filter` panel's own **Clear** control. Removing one predicate then costs a second click instead of one, and **nothing else about the app changes.** The silhouette survives either way |

It drives the map **through the store** (`store.setDefinition`), emits only known trigger types with its
own `id` as the source, and has no hard-wired coupling to any sibling — the whole of its cross-widget
behaviour is declared in `connections` 19 and 20.

### 2.10 Data bindings — widget → layer → fields → where verified

| Widget | Layer | Fields | Verified |
|---|---|---|---|
| `the-map` | `tracts-2010-residual` (derived, §5) | `geoid`, `state`, `resid_yr`, `band_yr`, `dac_status` | §4 cmd 3, 6, 7, 8, 9, 11 |
| `resid-hist` | `tracts-2010-residual` | `resid_yr` | §4 cmd 10 (computed), 11 |
| `scatter` | `tracts-2010-residual` | `expected_yr`, `le_yr` | §4 cmd 2, 10 |
| `decile-bars` | `tracts-2010-residual` | `ces4_decile` | §4 cmd 5 (`CIdecile`) |
| `dac-split` | `tracts-2010-residual` | `dac_status` | §4 cmd 9, 11 |
| `state-legend` | `tracts-2010-residual` | `state` | §4 cmd 10, 11 |
| `kpi-worse-outside` / `kpi-pop` | `tracts-2010-residual` | `state`, `dac_status`, `pop_acs2019` | §4 cmd 5 (`ACS2019TotalPop`), 11 |
| `tbl` | `tracts-2010-residual` | `geoid`, `le_yr`, `se_yr`, `expected_yr`, `resid_yr`, `band_yr`, `state`, `dac_status`, `le_flag`, `pop_acs2019`, `county_name` | §4 cmd 2, 3, 5, 10 |
| `tract-info` | `tracts-2010-residual` | all of the above plus `asthma_p`, `cvd_p`, `lbw_p` *(marked "no interval published")* | §4 cmd 5, 15 |
| `flt` | `tracts-2010-residual` | `county_name`, `state`, `dac_status`, `ces4_decile` | §4 cmd 3, 5, 9 |
| context layer *CES 4.0 live* | `ces4-live` | `CIscoreP`, `CIdecile` | §4 cmd 5 |
| context layer *SB 535 DAC* | `dac-ces4` | `DAC`, `Centract` | §4 cmd 9 |

**No field name in this recipe entered the design before a response showed it.** Every one above appears in
a literal §4 response. The derived fields (`le_yr`, `se_yr`, `expected_yr`, `resid_yr`, `band_yr`, `state`,
`dac_status`, `ces4_decile`, `pop_acs2019`, `county_name`, `le_flag`, `geoid`) are **written by the build
step in §5** from those verified inputs — none is invented, and each carries its source in §5's table.

### 2.11 What §1.1 forbids, and what this layout does instead

*Restated as design decisions so the constraint is checkable against the skeleton above, not just asserted.*

| Forbidden device | What this app does in its place |
|---|---|
| A **draggable rule on a cumulative distribution** | The histogram brush is a **scope**, not a threshold. It has no governing rule drawn on it, moving it changes what is shown and never re-reads a deficit, and it is released as easily as made |
| A **"who's outside" cohort list** | There is no cohort. The nearest thing is a brushed selection with an explicit denominator (`showing n of 8,057`), and it dissolves when the brush releases. No list is the app's protagonist |
| A **closure page** (remove a facility, read before/after/who moves) | **No facility appears anywhere in this application.** There is no supply layer, no site, no counterfactual, and no hypothetical of any kind |
| A **hearing packet** — a printable narrative evidence document | The export is a **CSV/GeoJSON of the live filtered view**, one row per tract, unordered, carrying the limits block. Atlas and composed-PDF report are deliberately unused (§2.6). It is a data extract, not a document |
| **Population-anchored origins** | No origin, no anchor, no measurement from a point. The unit is a published tract polygon |
| **A travel axis anywhere** | None — not an axis, not a filter primitive, not a headline. Confirmed by the capability sweep: no routing, no isochrone, no `near-me`, no `measure`, no `directions` |
| **Designation polygons as a primary layer, or a decomposed designation** | The SB 535 designation appears **only as a two-value chart-side test result** (`dac_status` inside/outside) and as an unfilled reference outline. Its component scores are never decomposed, and **no expiry or withdrawal date is rendered at all** |
| **A per-facility record / a catchment** | Neither exists here |
| **Rank numerals, rank-as-navigation, a pin-to-compare tray** | The table sorts, which is ordering, not ranking. No numeral is drawn on the map, no card carries a position, and there is no compare tray |
| **A scenario selector, a full-width KPI strip over a boxed centre map** | No scenario control of any kind. The KPI sits in a **footer row beside the export controls**, not as a full-width strip, and the map is the left pane of a splitter, not a boxed centre |
| **Twin synced panes, a shared stepper, a swipe** | One map. The divergence here is one measured outcome against a modelled expectation of it, on a single surface with a chart rail |
| **An extent-driven stat strip as the signature loop** | Charts recompute on **brush and filter only**. `extentChange` is **not wired to anything** — deliberately, so the protagonist stays the brush |
| **A scrolling story, narrative sections, a year-over-year panel** | One fixed page. No `page-nav`, no scroll page, no time axis |
| **A queue, a status column, a per-row disposition, a worked list** | The table has no status column, no disposition, no assignment and no ordering by urgency. It is a filtered extract of an analytical layer, and it opens in a **window** rather than being the app's ground, so the silhouette never reads as case management |

---

## 3. Data sources

**Everything here is keyless, public, and reachable without a credential.** No source in this application
requires an API key, and — with the single, deliberate exception noted for the outcome file — none is
called live from the browser, so the whole app runs behind a health organisation's perimeter. There is **no
synthetic lane anywhere in this application**, and that is one of its strengths.

| Role | Authority | URL | Fields used | Vintage | The trap |
|---|---|---|---|---|---|
| **Outcome — the measurement the app exists to publish** | NCHS / NAPHSIS / RWJF — **USALEEP**, the U.S. Small-area Life Expectancy Estimates Project | `https://ftp.cdc.gov/pub/Health_Statistics/NCHS/Datasets/NVSS/USALEEP/CSV/CA_A.CSV` | `Tract ID` (11-digit GEOID) · `e(0)` · `se(e(0))` · `Abridged life table flag` | **2010–2015 deaths**, file `Last-Modified` **2018-09-10**, never updated | ⚠⚠⚠ **HE-1 the host sends NO `Access-Control-Allow-Origin` header at all** — HTTP 200 to a machine fetch, blocked in a browser. The file must be fetched at **build time**, never at run time. ⚠ **HE-3** `www.cdc.gov` and `stacks.cdc.gov` both return **403** to machine fetches, so the record layout that decodes `Abridged life table flag` **cannot be retrieved** — the flag is carried as a raw code, never used as a gate. ⚠ **HE-4** 7,516 rows, all with a GEOID; **this is the file to bind, not the Socrata copy** |
| **Outcome — the copy a search finds first, and it is the wrong one** | CDC Open Data (Socrata), dataset `5h56-n989` | `https://data.cdc.gov/resource/5h56-n989.json` | *(none — recorded so the next build does not bind it)* | same | ⚠⚠⚠ **HE-2 six columns and NO GEOID.** The key is `(county_name, full_ct_num)`, `county_name` appears in **two forms** in the same column (`Alameda County` and `Alameda County, CA`), and `full_ct_num` is **not unique** — 6,523 distinct values over 8,058 California rows. ⚠⚠ **`le_range` is NOT a confidence interval** — it is a five-value national band (`56.9-75.1`, `75.2-77.5`, `77.6-79.5`, `79.6-81.6`, `81.7-97.5`); rendering it as an interval would fabricate one. ⚠ its own description says Maine and Wisconsin are excluded and **both are present** |
| **Predictor — the conditions index** | California EPA / **OEHHA**, CalEnviroScreen 4.0 | `https://services1.arcgis.com/PCHfdHz4GlDNAhBb/arcgis/rest/services/CalEnviroScreen_4_0_Results_/FeatureServer/0` | `tract` · `CIscoreP` · `CIdecile` · `PollutionP` · `eduP` · `lingP` · `povP` · `unempP` · `housingBP` · `asthmaP` · `cvdP` · `lbwP` · `ACS2019TotalPop` | **October 2021**, on **2010** census tracts | ⚠⚠ **HE-7 `tract` is a Double** (`6001400100`, not `"06001400100"`) — cast and zero-pad to 11 or every GEOID join loses the leading zero. ⚠⚠ **HE-9 served in wkid 3310** (California Albers) — request `outSR=4326` or the geometry lands near null island. ⚠ **HE-11 a decoy `OBJECTID_1` Integer column sits beside the real `OBJECTID` OID, and it is NULL** on the sampled rows. ⚠ **HE-10** 411 of the 7,516 outcome tracts carry at least one **null** predictor percentile → *no prediction*, never zero. ⚠ **HE-15 no interval is published on any indicator** |
| **Tract geometry — the 2010 spine** | HCAI (California Department of Health Care Access and Information), republishing TIGER | `https://services5.arcgis.com/fMBfBrOnc6OOzh7V/arcgis/rest/services/2010_Census_Tracts/FeatureServer/18` | `GEOID` · `COUNTYFP` · `NAMELSAD` · `ALAND` · geometry | TIGER **2019** file = **2010** census tracts | ⚠⚠ **HE-16 the service has NO LAYER 0** — the only layer is **18**, and it is named `tl_2019_06_tract`, not "2010 Census Tracts". Hard-coding `/0` returns *The requested layer (layerId: 0) was not found*. ⚠ `objectIdFieldName` is **null**; the real OID is **`FID`**. ⚠ served in **wkid 4269** (NAD83) — request `outSR=4326`. ⚠ 8,057 rows, of which **70** are water/special (`99xxxx`/`98xxxx`) tracts |
| **Designation comparator — the rule §1.d names** | CalEPA SB 535 / AB 1550 Disadvantaged Communities (CES 4.0 designation), republished by CAL FIRE | `https://services1.arcgis.com/jUJYIo9tSA7EHvfZ/arcgis/rest/services/Disadvantaged_Communities_CES4/FeatureServer/0` | `Centract` · `DAC` | the **2022** designation on CES 4.0 | ⚠ **HE-11** the OID is **`FID`** and a *different* Integer column literally named `OBJECTID` sits beside it. ⚠ `Centract` is a **Double** — same cast as HE-7. ⚠ `DAC` is `'Yes'` on **all 2,310** rows: it is a *set of designated tracts*, not a yes/no field over California — a tract's absence is its "no" |
| **Vintage check — CalEnviroScreen 5.0, and why it is not used** | OEHHA | `https://services1.arcgis.com/PCHfdHz4GlDNAhBb/arcgis/rest/services/CES5_Draft/FeatureServer/0` | *(none bound)* | **DRAFT, January 2026** | ⚠⚠ **HE-13 only the DRAFT is published as a service**; no final 5.0 layer and **no Final 2026 DAC designation layer exists on OEHHA's own ArcGIS organisation** as of this probe — settling §1.n's open question 2 in the negative. ⚠⚠ it is on **9,106 (2020) tracts**, so it cannot join this app's spine, and it carries **`DiabetesPrev`**, a CDC PLACES-derived indicator — confirming on the wire the circularity §1.a named |
| **Probed and REFUSED — the §1.h primary predictor** | Los Angeles County DPH, republishing Public Health Institute / Public Health Alliance | `https://services.arcgis.com/RmCCgQtiZLDCtblq/arcgis/rest/services/Healthy_Places_Index_3_0/FeatureServer/20` | *(none bound)* | file acquired **2022-04-25**, 2010 tracts | ⚠⚠⚠ **HE-12 the service is named "California" and contains Los Angeles County** — **2,344** rows, extent −118.95,32.79 → −117.64,34.82. Served in **wkid 2229**. **NO LAYER 0** — it is layer **20**. OID **`OBJECTID_1`**. **The statewide HPI is not available on any keyless service**; it is distributed from `healthyplacesindex.org` behind a registration form. Recorded as an absence with its citation |
| **Probed and REFUSED — vintage mismatch** | CDC/ATSDR SVI 2022, Cal OES republication | `https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/CA_SVI_2022_tract/FeatureServer/0` | *(none bound)* | ACS **2018–2022**, on **2020** tracts | ⚠⚠⚠ **HE-6 it is on the wrong geography for this app and the join still succeeds** — 6,434 of 7,516 outcome tracts, 73.9 % of the state's population, no error. Also carries **HE-14**: suppression encoded as a populated **`-999`**, never null, which on a 0–1 percentile ramp renders as *the least vulnerable tract in California* |

**Attribution, authored from the publishing agency** — because `copyrightText` is empty on most of these
service roots and cannot be read from the wire:

> U.S. Centers for Disease Control and Prevention, National Center for Health Statistics · the National
> Association for Public Health Statistics and Information Systems · the Robert Wood Johnson Foundation
> (USALEEP) · California Office of Environmental Health Hazard Assessment and California Environmental
> Protection Agency (CalEnviroScreen 4.0; SB 535 Disadvantaged Communities) · CAL FIRE · California
> Department of Health Care Access and Information (HCAI) · U.S. Census Bureau (TIGER) · OpenStreetMap
> contributors and VersaTiles (basemaps) — **no warranty; screening use only.**

Two of the sources above publish an attribution string on the wire and it is used verbatim where they
appear: CDC PLACES-family services carry the CDC/NCHS line, and `CES5_Draft` carries `"OEHHA"`.

---

## 4. Verify each URL first (terminal) — **run 2026-08-24, literal output, complete in this file**

> Probed on Windows / Git-Bash with Python 3.12.10 `urllib` (schannel TLS). **Every block below is literal
> terminal output, not a summary.** Traps are numbered **HE-1 … HE-16** and are cited from §2, §3, §5 and
> §6. Where a finding was already on the record in `.private/data_sources/data_sources_ca.md` or
> `.private/data_sources/data_sources_national.md`, the literal output is **reproduced here in full** rather
> than referenced, because a recipe must be readable on its own.
>
> **NEVER ASSUME THE OID.** `objectIdFieldName` is **null in the layer document of every ArcGIS layer this
> app touches**, two of them carry a decoy column literally named `OBJECTID` beside the real OID, and four
> distinct OID names appear across six layers. Derive it from `esriFieldTypeOID`, per layer, always.

### cmd 1 — Can the outcome file be reached at all? (§1.n open question 4)

```
URL https://data.cdc.gov/api/views/5h56-n989/rows.csv?accessType=DOWNLOAD
  -> 200 bytes(head) 4310982 final https://data.cdc.gov/api/views/5h56-n989/rows.csv?accessType=DOWNLOAD
  ct text/csv; charset=utf-8 cl None
  head b'State,County,Census Tract Number,Life Expectancy,Life Expectancy Range,Life Expectancy Standard Error\nAlabama,(blank),,75.5,75.2-77.5,0.0328\nAlabama,"Autauga County, AL",0201.00,73.1,56.9-75.1,2.2348\nAlabama,"Autauga County, AL",0202.00,76.9,75.2-77.5,3.3453\nAlabama,"Autauga County, AL",0203.00,,,\nA'

URL https://ftp.cdc.gov/pub/Health_Statistics/NCHS/Datasets/NVSS/USALEEP/CensusTract_Life_Expectancy/US_A.CSV
  -> 404 bytes(head) 1245 final ...
  head b'<!DOCTYPE html ...<title>404 - File or directory not found.</title>'

URL https://www.cdc.gov/nchs/nvss/usaleep/usaleep.html
  -> 403 bytes(head) 409 final ...
  head b'<HTML><HEAD>\n<TITLE>Access Denied</TITLE>\n</HEAD><BODY>\n<H1>Access Denied</H1>\n \nYou don\'t have permission to access "http&#58;&#47;&#47;www&#46;cdc&#46;gov&#47;nchs&#47;nvss&#47;usaleep&#47;usaleep&#46;html" on this server.'
```

**HE-3.** `www.cdc.gov` returns **403 Access Denied** to a machine fetch, and so does `stacks.cdc.gov`
(`https://stacks.cdc.gov/view/cdc/58853` → **403**). **The data is reachable on two other CDC hosts;
the documentation is not.** This is a real design constraint, not an inconvenience — see cmd 4.

### cmd 2 — The Socrata copy: six columns, and none of them is a GEOID

```
== VIEW METADATA / COLUMNS ==
http 200
  name: U.S. Life Expectancy at Birth by State and Census Tract - 2010-2015
  attribution: NCHS/DVS
  category: National Center for Health Statistics
  rowsUpdatedAt: 1583761969
  columns: [('state_name', 'text'), ('county_name', 'text'), ('full_ct_num', 'text'),
            ('le', 'number'), ('le_range', 'text'), ('se_le', 'number')]
  description[:900]: This dataset includes estimates of U.S. life expectancy at birth by state and census
  tract for the period 2010-2015 (1). Estimates were produced for 65,662 census tracts, covering the
  District of Columbia (D.C.) and all states, excluding Maine and Wisconsin, representing 88.7% of all
  U.S. census tracts (see notes). These estimates are the result of the collaborative project, "U.S.
  Small-area Life Expectancy Estimates Project (USALEEP)," between the National Center for Health
  Statistics (NCHS), the National Association for Public Health Statistics and Information Systems
  (NAPHSIS), and the Robert Wood Johnson Foundation (RWJF) (2).

  -- column descriptions --
   state_name  | State                            | (empty)
   county_name | County                           | (empty)
   full_ct_num | Census Tract Number              | (empty)
   le          | Life Expectancy                  | (empty)
   le_range    | Life Expectancy Range            | (empty)
   se_le       | Life Expectancy Standard Error   | (empty)

total rows             [{'count': '73121'}]
CA rows (all)          [{'count': '8059'}]
CA tract rows          [{'count': '8058'}]
CA tract rows with le  [{'count': '7516'}]
CA tract rows le NULL  [{'count': '542'}]
CA statewide row       [{'state_name': 'California', 'county_name': '(blank)', 'le': '81.3',
                         'le_range': '79.6-81.6', 'se_le': '0.0125'}]
CA le stats            [{'n': '7516', 'mean_le': '80.2310138371474188', 'min_le': '64.4',
                         'max_le': '93.4', 'mean_se': '1.9702358834486429', 'min_se': '0.6023',
                         'max_se': '3.9998'}]
CA se_le > 2.0         [{'count': '3003'}]
CA distinct counties   [{'count_distinct_county_name': '78'}]
Maine/Wisconsin rows   [{'count': '1771'}]

-- distinct le_range values in CA --
    '81.7-97.5' 2519
    '79.6-81.6' 1967
    '77.6-79.5' 1400
    '75.2-77.5' 1151
    None         542
    '56.9-75.1'  480

-- the BARE-form county rows in CA (no ', CA' suffix) --
   {'county_name': 'Alameda County',      'full_ct_num': '9900.00'}
   {'county_name': 'Contra Costa County', 'full_ct_num': '9900.00'}
   {'county_name': 'Los Angeles County',  'full_ct_num': '9901.00'}
   {'county_name': 'Los Angeles County',  'full_ct_num': '9902.00'}
   {'county_name': 'Los Angeles County',  'full_ct_num': '9903.00'}
   ... 21 rows, every one a 99xx water tract, every one with le = null

-- full_ct_num shape, CA --
  len histogram: {7: 8058}
  any without '.': 0
  distinct count: 6523 of 8058 rows

-- Maine / Wisconsin, which the description says are excluded --
 ME rows [{'count': '359'}]   with le [{'count_le': '292'}]
 WI rows [{'count': '1412'}]  with le [{'count_le': '1196'}]
```

**HE-2 — three reasons this copy must not be bound, and a fourth that would be a fabricated statistic.**

1. **There is no GEOID.** The key is `(county_name, full_ct_num)`; `full_ct_num` alone is **not unique**
   (6,523 distinct over 8,058 rows).
2. **`county_name` carries two forms in one column** — 19 California counties have both a
   `"Alameda County, CA"` form and a bare `"Alameda County"` form, and the bare form is the county's
   **99xx water tracts**. A `GROUP BY county` reports **78** counties in a 58-county state.
3. **The published description is wrong about its own coverage** — it says Maine and Wisconsin are
   excluded; the file carries 359 and 1,412 rows for them, 292 and 1,196 of them with a value.
4. ⚠⚠⚠ **`le_range` is not a confidence interval.** It takes **five values statewide**, which are national
   quintile bands. A reader taking the column name at face value would render an interval that does not
   exist — and this app's whole honesty device is the interval. **The uncertainty is `se_le`, and only
   `se_le`.**

### cmd 3 — The file to bind: `CA_A.CSV` on `ftp.cdc.gov`

```
$ curl -sI https://ftp.cdc.gov/pub/Health_Statistics/NCHS/Datasets/NVSS/USALEEP/CSV/CA_A.CSV
HTTP 200   bytes 305984   ct application/octet-stream
Last-Modified: Mon, 10 Sep 2018 12:38:51 GMT

first 3 lines:
    "Tract ID","STATE2KX","CNTY2KX","TRACT2KX","e(0)","se(e(0))","Abridged life table flag"
    06001400100,06,001,400100,87.2,2.5534,3
    06001400200,06,001,400200,81.5,1.0952,2

rows: 7516
header: ['Tract ID', 'STATE2KX', 'CNTY2KX', 'TRACT2KX', 'e(0)', 'se(e(0))', 'Abridged life table flag']

  'Tract ID'                    blank=0  distinct=7516  sample=['06001400100','06001400200','06001400300']
  'STATE2KX'                    blank=0  distinct=   1  sample=['06','06','06']
  'CNTY2KX'                     blank=0  distinct=  58  sample=['001','001','001']
  'TRACT2KX'                    blank=0  distinct=6123  sample=['400100','400200','400300']
  'e(0)'                        blank=0  distinct= 222  sample=['87.2','81.5','87.2']
  'se(e(0))'                    blank=0  distinct=6364  sample=['2.5534','1.0952','3.5274']
  'Abridged life table flag'    blank=0  distinct=   3  sample=['3','2','3']

  directory listing: /pub/Health_Statistics/NCHS/Datasets/NVSS/USALEEP/CSV/  -> 108 entries,
    AK_A.CSV AK_B.CSV AL_A.CSV ... CA_A.CSV CA_B_1.CSV CA_B_2.CSV ... ME_A.CSV ... WI_A.CSV ...
```

**HE-4 — this is the authoritative file and it is nothing like the Socrata copy.** 7,516 rows, an
**11-digit `Tract ID` GEOID on every one**, zero blanks in any column, and a provenance flag the Socrata
copy does not carry. `Last-Modified` **2018-09-10** confirms §1.j's vintage limit on the wire: **the
headline outcome is a one-time 2018 publication of 2010–2015 deaths and has never been refreshed.**
(`ME_A.CSV` and `WI_A.CSV` also exist, further contradicting cmd 2's description.)

**Statistics, computed from the file:**

```
CA_A.CSV rows: 7516  distinct GEOID: 7516
Abridged life table flag distribution: {1: 416, 2: 1049, 3: 6051}
e(0):  n=7516 mean=80.2310 sd=3.4172 min=64.4 max=93.4
se:    mean=1.9702 min=0.6023 max=3.9998  se>2.0 -> 3003   median se=1.8274
  flag 1: n=  416 mean e0=78.331  mean se=1.9739  max se=3.8862
  flag 2: n= 1049 mean e0=79.000  mean se=1.6488  max se=3.9896
  flag 3: n= 6051 mean e0=80.575  mean se=2.0257  max se=3.9998
```

**Two corrections to §1.g, which §1.g itself demanded.** Its mean (80.23), SD (3.42), mean SE (1.97),
min/max SE (0.60 / 4.00) and `se > 2.0` count (3,003) are all confirmed exactly. But §1.g wrote *"8,058
tracts carry an estimate"* and *"3,003 of 8,058 (37 %)"*: **8,058 is the row count, 7,516 is the estimate
count**, so the correct share of tracts whose standard error exceeds two years is **3,003 of 7,516 =
40.0 %**, not 37 %. The 542 rows with no value are a rendered state, not a denominator.

### cmd 4 — Can the provenance flag be decoded? **No.**

```
https://stacks.cdc.gov/view/cdc/58853                                -> 403 Access Denied
https://www.cdc.gov/nchs/data/nvsr/nvsr66/USALEEP-Record-Layout.pdf  -> 403 Access Denied
https://data.cdc.gov/api/views/5h56-n989.json  column descriptions   -> all six EMPTY
ftp .../USALEEP/  directory listing                                  -> only CSV/ and XLSX/, no doc file
CA_B_1.CSV header -> "Tract ID","STATE2KX","CNTY2KX","TRACT2KX","Age Group","nq(x)","l(x)","nd(x)",
                     "nL(x)","T(x)","e(x)","se(nq(x))","se(e(x))"     -> no flag column at all

-- empirical read: does the flag order by tract size? --
  flag 1: n=  416  median pop=6284  mean pop=6963  min=1580 max=31118
  flag 2: n= 1049  median pop=4251  mean pop=4653  min=507  max=25348
  flag 3: n= 6051  median pop=4631  mean pop=4873  min=778  max=26742
```

**HE-5 — the code book for `Abridged life table flag` is not machine-retrievable from any of four sources,
and the flag does not order by tract population either, so it cannot be inferred.** Design consequence,
and it changes §1.i:

- **§1.i's rule cannot be applied as written.** It said a tract whose life expectancy is *exclusively
  predicted* "may not enter the headline residual". The code that would identify those tracts cannot be
  decoded from a retrievable source — and the modal class is **6,051 of 7,516 (80.5 %)**, so a rule that
  removed it would remove four fifths of California. **A gate that deletes 80 % of the state is not an
  honesty device; it is the app.**
- **The separability gate therefore runs on `se(e(0))`, which is self-describing and needs no code book**,
  and the flag is carried through to the tract record and every export as a **raw NCHS code with its
  three-way distribution printed beside it**, labelled *"NCHS provenance flag — code book published only in
  the NCHS record layout, which is not machine-retrievable"*. Nothing is hidden and nothing is guessed.

### cmd 5 — CalEnviroScreen 4.0, the predictor

```
$ .../CalEnviroScreen_4_0_Results_/FeatureServer?f=json
  layers: [(0, 'CalEnviroScreen 4.0 Results')]
  serviceDescription: CalEnviroScreen 4.0 Results, to be released October 2021.
  copyrightText: ''
$ .../FeatureServer/0?f=json
  name: CalEnviroScreen 4.0 Results | objectIdFieldName: None | geom: esriGeometryPolygon
  maxRecordCount: 2000 | sr: {'wkid': 3310, 'latestWkid': 3310}
  OID typed: ['OBJECTID'] | col named OBJECTID*: ['OBJECTID', 'OBJECTID_1']
  fieldCount: 77
  fields: OBJECTID(OID), OBJECTID_1(Integer), tract(Double), ACS2019TotalPop(Integer),
    CIscore(Double), CIscoreP(Double), CIdecile(Integer), CIvigintile(Integer),
    ozone/ozoneP, pm/pmP, diesel/dieselP, pest/pestP, RSEIhaz/RSEIhazP, traffic/trafficP,
    drink/drinkP, lead/leadP, cleanups/cleanupsP, gwthreats/gwthreatsP, haz/hazP, iwb/iwbP,
    swis/swisP, Pollution, PollutionScore, PollutionP,
    asthma/asthmaP, lbw/lbwP, cvd/cvdP,
    edu/eduP, ling/lingP, pov/povP, unemp/unempP, housingB/housingBP,
    PopChar, PopCharScore, PopCharP,
    Children_under10(+_pct), Pop_10_64_years(+_pct), Elderly_65over(+_pct),
    Hispanic/White/African_American/Native_American/Asian_American/Other_Multiple (+_pct),
    Shape__Area, Shape__Length, TractTXT(String)
  count 1=1: {'count': 8035}
  ids (asked 20000): 8035   oidField: OBJECTID   exceeded: None
  sample: {"OBJECTID": 1, "OBJECTID_1": null, "tract": 6083002103, "ACS2019TotalPop": 4495,
    "CIscore": 36.0196526821889, "CIscoreP": 69.1628845184065, "CIdecile": 7, "CIvigintile": 14,
    "PollutionP": 45.0031113876789, "asthma": 82.18, "asthmaP": 86.6525423728814,
    "lbw": 6.01, "lbwP": 75.3271747498075, "cvd": 12.69, "cvdP": 52.006480558325,
    "edu": 30.4, "eduP": 80.6631232599342, "ling": 18.2, "lingP": 83.840844498579,
    "pov": 57.5, "povP": 89.6608040201005, "unemp": 3.1, "unempP": 18.3107756376887,
    "housingB": 21.6, "housingBP": 69.1508238276299, "PopCharP": 79.8285426122037,
    "TractTXT": "6083002103"}
  TractTXT sample: ['6083002103', '6083002402', '6083002102']

-- projection --
  outSR=4326 -> first vertex [-120.435951620176, 34.9385548201397]  sr {'wkid': 4326}
  native      -> first vertex [-39795.0701225474, -341919.190904719]  sr {'wkid': 3310}
```

**HE-7.** `tract` is an `esriFieldTypeDouble` — `6083002103`, not `"06083002103"`. `TractTXT` is a String
but it is **also unpadded** (`'6083002103'`, ten characters). Cast to `int`, `str`, `zfill(11)` on both
sides of every join, or the leading zero is gone.
**HE-9.** Native `sr` is **wkid 3310** (California Albers, metres). Without `outSR=4326` the first vertex
of a Santa Barbara tract is `[-39795, -341919]`, which MapLibre draws in the Gulf of Guinea. Requesting
`outSR=4326` returns correct lon/lat.
**HE-11.** Two columns match `OBJECTID*`: the real OID `OBJECTID`, and a decoy `OBJECTID_1` **Integer**
which is **`null`** on the sampled row. `objectIdFieldName` is `None` in the layer document.

### cmd 6 — ⚠⚠⚠ The join that succeeds and is wrong (HE-6)

```
USALEEP CA_A GEOIDs (2010 vintage): 7516
SVI 2022 CA FIPS   (2020 vintage): 9109
  intersection: 6434
  USALEEP-only : 1082
  SVI-only     : 2675
  sample USALEEP-only: ['06001402800','06001403300','06001403400','06001420300','06001422900', ...]
  sample SVI-only    : ['06001401700','06001402500','06001402801','06001402802','06001403301', ...]
CA population on SVI: 39,356,104   on the matched set: 29,095,274  (73.93%)

CES4 (8,035, 2010) vs SVI 2022 (9,109, 2020):  shared 6858   CES4-only 1177
```

**HE-6 — the most dangerous result in this recipe.** `06001402800` (2010) becomes `06001402801` and
`06001402802` (2020): a boundary split. A GEOID join between the 2010 outcome and the 2022 vulnerability
index **returns 6,434 rows, throws nothing, and produces a plausible statewide map covering 74 % of
California's population.** The missing quarter is a geography-vintage artefact and looks exactly like a
data gap. §1.m's reconciliation rule was written against a join that returns *nothing*; **this is the
harder case, and the app is designed so it cannot arise: nothing on 2020 geography is bound at all.**

### cmd 7 — The 2010 geometry spine

```
$ .../2010_Census_Tracts/FeatureServer?f=json
  layers: [(18, 'tl_2019_06_tract')]                       <<< NO LAYER 0 — HE-16
$ .../FeatureServer/18?f=json
  name: tl_2019_06_tract | objectIdFieldName: None | geom: esriGeometryPolygon
  maxRecordCount: 2000 | sr: {'wkid': 4269, 'latestWkid': 4269}
  OID typed: ['FID'] | col named OBJECTID: []
  copyrightText: ''   description: ''
  fields: FID(OID), STATEFP, COUNTYFP, TRACTCE, GEOID, NAME, NAMELSAD, MTFCC, FUNCSTAT,
          ALAND(Double), AWATER(Double), INTPTLAT, INTPTLON, Shape__Area, Shape__Length
  count 1=1 -> {'count': 8057}
  ids (asked 20000) -> len 8057, oidField 'FID', exceeded None
  sample -> {"FID": 1, "STATEFP": "06", "COUNTYFP": "037", "TRACTCE": "139301",
             "GEOID": "06037139301", "NAME": "1393.01", "NAMELSAD": "Census Tract 1393.01",
             "ALAND": 2865657, "AWATER": 0, "INTPTLAT": "+34.1781538", "INTPTLON": "-118.5581265"}
  outSR=4326 -> first vertex [-118.571508252002, 34.1775838514628]  sr 4326
  native      -> first vertex [-118.571495999741, 34.1775790003706]  sr 4269
```

**HE-16.** The service is called `2010_Census_Tracts` and exposes **only layer 18**, named
`tl_2019_06_tract`. Hard-coding `/0` returns *"The requested layer (layerId: 0) was not found."* Read
`{service}/FeatureServer?f=json` and take `layers[].id`. Note also that a **2019** TIGER file sits behind a
"2010" service name — which is correct (TIGER 2019 carries 2010 census tract boundaries) and must be
stated, not assumed. `GEOID` here is a **String, already zero-padded** — the only clean key in the set.

### cmd 8 — The 2010 chain nests perfectly (this is the reconciliation §1.m demands)

```
tl_2019_06_tract paged: 8057 distinct GEOID
USALEEP GEOIDs: 7516   2010 tract layer: 8057
  intersection: 7516
  USALEEP not in layer: 0   []
  layer not in USALEEP: 541 ['06001401700','06001402500','06001403702','06001420400','06001422600',
                             '06001422700','06001422800','06001423601','06001423602','06001426100', ...]
  water/special GEOIDs in the layer (TRACTCE 99xxxx/98xxxx): 70

CES4 (8,035) vs 2010 tract layer (8,057): shared 8034  CES4-only 1   layer-only 23
CES4 (8,035) vs USALEEP  (7,516):         shared 7516  CES4-only 519  USALEEP-only 0
  CES4-only vs 2010 layer: ['06037930401']
  2010-layer-only vs CES4: ['06001990000','06013990000','06015990000','06017990000','06023990100',
                            '06037137000','06037990100','06037990200','06037990300','06041990100', ...]
```

**HE-8 — zero orphans on the outcome side, in both directions that matter.** Every one of the 7,516
tracts with a measured life expectancy exists in the geometry layer **and** in CalEnviroScreen 4.0. The
541 geometry-only tracts are the *no outcome* state; the 23 CES-missing tracts are water (`99xxxx`).
**One tract, `06037930401`, is scored by CES 4.0 and absent from the 2019 TIGER file** — a 2010-vintage
tract retired before the 2019 release. It renders *no outcome* and is reported, not dropped silently.

**The assertion the build must run, and §6 does run it:** `USALEEP ⊆ CES4 ⊆ (geometry ∪ {06037930401})`,
with the three counts **7,516 / 8,035 / 8,057** printed. A join that quietly returns 6,434 fails it.

### cmd 9 — The SB 535 Disadvantaged Communities designation

```
$ .../Disadvantaged_Communities_CES4/FeatureServer/0?f=json
  name: Disadvantaged_Communities_CES4 | objectIdFieldName: None | geom: esriGeometryPolygon
  maxRecordCount: 2000 | sr: {'wkid': 102100, 'latestWkid': 3857}
  OID typed: ['FID'] | col named OBJECTID: ['OBJECTID']       <<< HE-11: a NON-OID column named OBJECTID
  fieldCount: 8
  fields: FID(OID), OBJECTID(Integer), Centract(Double), DAC(String), Shape_Leng, Shape_Area,
          Shape__Area, Shape__Length
  count 1=1 -> {'count': 2310}
  ids (asked 20000) -> 2310, oidField 'FID', exceeded None
  sample -> {"FID": 1, "OBJECTID": 1, "Centract": 6059052404, "DAC": "Yes"}
  outSR=4326 -> first vertex [-117.717672069084, 33.6843548444617]

DAC rows paged: 2310
DAC values: Counter({'Yes': 2310})
distinct DAC GEOIDs: 2310
  DAC subset of 2010 tract layer? True  outside: 0  []
  DAC subset of CES4 8,035?       True  outside: 0
```

**2,310 designated tracts**, which is exactly §1.d's published composition (1,984 top-quartile + 19
highest-5 %-pollution-burden + 307 legacy 2017 = 2,310). The set is a **strict subset of both the geometry
layer and CES 4.0**, so the designation test in cmd 11 is exact.
⚠ `DAC` is `'Yes'` on **every** row — the layer is a *set*, not a flag over California. A tract's absence
from it is its "no", and the build writes `dac_status` explicitly rather than reading a null as `'No'`.

### cmd 10 — The fit, and the number that is new

```
USALEEP tracts: 7516   joined to CES4 with all 6 predictors: 7105   dropped: 411

== OLS: e(0) ~ CES4 conditions percentiles ==
  intercept 83.2968
  PollutionP   +0.002682
  eduP         -0.024211
  lingP        +0.038354
  povP         -0.066743
  unempP       -0.008074
  housingBP    -0.001482
  n=7105  R2=0.3916  r=0.6258
  residual SD = 2.6617 years   RMSE = 2.6615
  outcome SD  = 3.4126 years
  mean se(e0) = 1.9642   mean se^2 = 4.2983
  residual variance = 7.0847  minus mean noise variance = 2.7864

== SEPARABILITY at 95% (|residual| > 1.96 x se) ==
  separable       1090 of 7105  (15.3%)
    worse than expected   762   better than expected   328
  not separable   6015  (84.7%)
  worst residual -19.19 yr   best 13.72 yr
  8 worst separable tracts (geoid, residual, se, flag):
     06075030500  -19.19  se 1.16  flag 3
     06073000400  -11.89  se 1.77  flag 3
     06073015802  -11.10  se 1.36  flag 3
     06075017601  -10.94  se 2.52  flag 3
     06077003312  -10.80  se 1.74  flag 1
     06029003303   -9.73  se 2.46  flag 3
     06037241002   -9.64  se 1.52  flag 3
     06073010015   -9.06  se 2.41  flag 3

== which CES4 predictor is null, over the 7,516 USALEEP tracts ==
  no CES4 row at all: 0   has a row but >=1 null predictor: 411
  nulls per field: {'unempP': 202, 'lingP': 193, 'housingBP': 27, 'eduP': 26, 'povP': 2}
  CES4 rows statewide with CIscoreP null: 103 of 8035
  CES4 rows with ACS2019TotalPop == 0: 23

== residual histogram, 1-year bins ==
  [-20,-19)      1        [ -3, -2)    753        [ +4, +5)    257
  [-12,-11)      2        [ -2, -1)   1056        [ +5, +6)    144
  [-11,-10)      2        [ -1, +0)   1203        [ +6, +7)     73
  [-10, -9)      4        [ +0, +1)   1032        [ +7, +8)     32
  [ -9, -8)      8        [ +1, +2)    811        [ +8, +9)     11
  [ -8, -7)     18        [ +2, +3)    575        [ +9,+10)      9
  [ -7, -6)     49        [ +3, +4)    388        [+10,+11)      2
  [ -6, -5)     94                                [+12,+13)      1
  [ -5, -4)    191                                [+13,+14)      1
  [ -4, -3)    388
```

**§1.g's arithmetic is confirmed by the measurement, which is the strongest thing this section can say.**
It predicted, from two published aggregates alone, an R² near 0.36 and *"one tract in six or seven,
something like 1,000–1,300 of 8,058, with the great majority of the map honestly reading not separable."*
Measured: **R² = 0.3916**, **1,090 separable (15.3 %)**, **84.7 % not separable**. The design consequence
§1.g handed to §2 — that "not separable" must be a rendered state with equal standing — stands exactly as
written, and §2.3 implements it.

**HE-10.** 411 tracts have a measured outcome and an incomplete predictor (`unempP` 202, `lingP` 193,
`housingBP` 27, `eduP` 26, `povP` 2). They get **no prediction and therefore no residual**, and render as
their own state — never zero, never green.

### cmd 11 — The designation test: the sentence the app exists to produce

```
== separable tracts inside vs outside the SB 535 DAC designation ==
  modelled tracts        7105   of which inside DAC 2122   outside 4983
  separable              1090   inside DAC  330   outside  760
  WORSE than expected     762   inside DAC  250   outside  512
  BETTER than expected    328   inside DAC   80   outside  248

  mean residual inside DAC  -0.1901 yr  (n=2122)
  mean residual outside DAC +0.0809 yr  (n=4983)

== population on each state ==
  modelled tracts      7105  pop 35,683,809
  separable            1090  pop  5,554,621
  worse                 762  pop  3,822,942
  worse & OUTSIDE DAC   512  pop  2,566,562

== top counties by count of WORSE-and-outside-DAC tracts ==
  06037 Los Angeles      79 tracts  pop 369,233        06071 San Bernardino 27  pop 153,052
  06001 Alameda          48 tracts  pop 225,088        06013 Contra Costa   21  pop 111,397
  06067 Sacramento       38 tracts  pop 178,515        06081 San Mateo      18  pop  83,828
  06073 San Diego        37 tracts  pop 192,124        06075 San Francisco  16  pop  65,960
  06059 Orange           33 tracts  pop 205,146        06089 Shasta         13  pop  55,658
  06085 Santa Clara      31 tracts  pop 152,572
```

**512 of 762 — two thirds of the tracts measurably worse than California's own conditions index predicts
lie outside the designation that carries 25 % of the state's cap-and-trade investment.** They hold
**2,566,562 people**. This is the number §1.g promised and no publisher issues. It is also, precisely, the
published finding §1.d cites: *interventions that only focus on the top of the index will not address the
burden that is not there.*

### cmd 12 — The §1.h primary predictor, and why it cannot be used

```
$ .../Healthy_Places_Index_3_0/FeatureServer?f=json
  serviceDescription: "Los Angeles County 2010 census tracts with associated California Healthy Places
                       Index (HPI) 3.0 data."
  copyrightText: "Los Angeles County Department of Public Health; Source Data: Public Health Alliance of
                  Southern California; Public Health Institute; US Census Bureau; ..."
  layers: [{"id": 20, "name": "HPI Score (3.0)"}]        <<< layer 20, NO layer 0
$ .../FeatureServer/20?f=json
  {"name":"HPI Score (3.0)","objectIdFieldName":null,"maxRecordCount":2000,
   "sr":102645,"latestWkid":2229,"fieldCount":89}        <<< wkid 2229 = CA State Plane V, US survey feet
  OID: esriFieldTypeOID=['OBJECTID_1']
  description: "The California Healthy Places Index 3.0 data file was acquired on 04/25/22 from the
                Public Health Institute on behalf of the Public Health Alliance of Southern California."
  where 1=1 -> {"count": 2344}                            <<< not 9,106, and not 7,790
  EXTENT {"xmin":-118.9535,"ymin":32.7923,"xmax":-117.6441,"ymax":34.8230}   <<< LA County only
  fields: GEOID10, CT10, county, pop, UrbanType, LEB, LEB_pctile, hpi, hpi_pctile, hpi_quartile,
          economic, education, insurance, clean_enviro, housing, neighborhood, social, transportation, ...
  {"GEOID10":"06037911001","county":"Los Angeles","pop":3926,"UrbanType":"rural","LEB":83.8,
   "hpi":-0.704300998,"hpi_pctile":0.122849807,"hpi_quartile":1}
```

**HE-12 — three disqualifications for the statewide claim §1.h makes.** (1) **2,344 rows, Los Angeles
County only** — the service *name* says California and the content is one county. (2) **2010 census
tracts**, file acquired 2022-04-25. (3) **wkid 2229**. And the layer is **20**, not 0. **The statewide HPI
is not published on any keyless service found in this pass**; the Public Health Alliance distributes it
from `healthyplacesindex.org` behind a registration form, which fails §1.m's on-prem rule. Recorded as an
absence with its citation, and §2.1 re-rules the predictor because of it.

*(Note for the record: this layer carries `LEB` — USALEEP life expectancy — and `hpi` side by side on 2010
geography. A Los Angeles-only sensitivity check against the §2.1 fit is therefore possible, and §7 records
it as an available follow-up rather than shipping it as a second, county-shaped product.)*

### cmd 13 — CalEnviroScreen 5.0: draft only, wrong geography, and it embeds PLACES

```
$ .../CES5_Draft/FeatureServer?f=json
  layers: [(0, 'CES5_Draft')]
  serviceDescription: Draft CalEnviroScreen 5.0 results (January 2026)
  copyrightText: 'OEHHA'
$ .../FeatureServer/0?f=json
  name: CES5_Draft | objectIdFieldName: None | maxRecordCount: 2000 | sr: {'wkid': 3310}
  OID typed: ['OBJECTID']  fieldCount: 72
  description: "The Office of Environmental Health Hazard Assessment (OEHHA) announces the release of the
                draft CalEnviroScreen 5.0 update. ... This update uses the most recent census geography ..."
  count 1=1 -> {'count': 9106}                    <<< 2020 geography, not this app's spine
  fields include: CIscore, CIscore_Pctl, asthma/Asthma_Pctl, Cardiovascular/Cardiovascular_Pctl,
                  DiabetesPrev/DiabetesPrev_Pctl,  LowBirthWeight/LowBirthWeight_Pctl, ...
  sample: {"tract": 6001400100, "county": "Alameda", "CIscore": 9.78684592648306,
           "DiabetesPrev": 9.1, "DiabetesPrev_Pctl": 17.5964718853363, ...}

$ services1.arcgis.com/PCHfdHz4GlDNAhBb/arcgis/rest/services?f=json   (OEHHA's own org)
  CalEnviroScreen_4_0_High_Pollution_Low_Population, CalEnviroScreen_4_0_Results_,
  CalEnviroScreen_4_Indicator_Facility_Data, CalEnviroScreen_4_Indicator_Tract_Data,
  CalEnviroScreen_4_Results, CES5_Draft, DACs_Groups, DACTop5PctPollutionBurden, ...
  -- no service whose name contains a FINAL CES 5.0 or a 2026 DAC designation --
```

**HE-13 — three findings, and they settle §1.n's open question 2.** (1) **Only the January 2026 DRAFT is
published as a feature service.** No final CalEnviroScreen 5.0 layer and no Final 2026 DAC designation
layer exists on OEHHA's own ArcGIS organisation as of 2026-08-24. (2) The draft is on **9,106 (2020)
tracts** and cannot join this app's 2010 spine. (3) It carries **`DiabetesPrev`** — the CDC PLACES-derived
indicator §1.a named — **confirming the circularity on the wire**. CalEnviroScreen 5.0 is therefore not
bound in any role, and the app states that its designation comparator is the **2022 SB 535 designation on
CES 4.0**, which is the designation that is actually in force.

### cmd 14 — CDC/ATSDR SVI 2022, probed and refused

```
$ .../CA_SVI_2022_tract/FeatureServer/0?f=json
  name: CA_SVI_2022_tract | objectIdFieldName: None | maxRecordCount: 2000
  capabilities: "Create,Delete,Query,Update,Editing"       <<< public, unauthenticated — bind read-only
  sr: {'wkid': 102100} | fieldCount: 163
  OID typed: ['FID']   no column named OBJECTID
  where 1=1                  -> {"count": 9109}
  where RPL_THEMES IS NULL   -> {"count": 0}
  where RPL_THEMES = -999    -> {"count": 68}
  where EP_UNINSUR = -999    -> {"count": 54}
  sample: {"FIPS":"06037125102","COUNTY":"Los Angeles County","E_TOTPOP":1948,
           "RPL_THEMES":0.2009,"EP_UNINSUR":4.9,"EP_NOVEH":0}
  CORS: GET ACAO '*' | OPTIONS 200 ACAO '*'
  paged: 9109 rows, 9109 distinct FIPS
```

**HE-14 — suppression is a populated `-999`, never a null.** `IS NULL` returns **zero on every field**;
68 California tracts carry `-999` on the overall index and 54 on the uninsured rate. On a 0–1 percentile
ramp a `-999` renders as *the least vulnerable tract in California*. Any consumer must filter `>= 0` and
render the remainder as "no estimate".
**This layer is not bound by this application** — not because of HE-14, which is handleable, but because
of **HE-6**: it is on 2020 geography. It is probed and recorded here so the next reader does not spend the
search again, and so the refusal is evidenced rather than asserted.

### cmd 15 — Does CalEnviroScreen publish an interval on anything? **No.**

```
fields fetched: ['tract','ACS2019TotalPop','CIscore','CIscoreP','CIdecile','PollutionP','PopCharP',
                 'asthmaP','lbwP','cvdP','eduP','lingP','povP','unempP','housingBP','TractTXT']
any field name containing CI/95/low/up/margin/se:  ['CIscore','CIscoreP','CIdecile','eduP']
   -- and all four are false positives: 'CI' here is CalEnviroScreen INDEX, not confidence interval;
      'eduP' matched on 'up'. There is no interval, margin or standard error on any indicator.
```

**HE-15 — settles §1.n's open question 3 in the negative.** CalEnviroScreen 4.0 publishes point values and
percentiles and **no uncertainty of any kind**. The asthma / cardiovascular / low-birth-weight lane
therefore **cannot carry the separability test**, and the app renders those three as context with *"no
interval published"* printed beside them, on screen and in every export. They stay off the headline. The
outcome side, by contrast, publishes a per-tract standard error on all 7,516 rows (cmd 3) — which is why
the residual can be tested at all.

### cmd 16 — Paging, and CORS probed **with** an `Origin` header

```
== PAGING: ids channel vs feature channel ==
  CES4               asked   2000 -> ids   2000 (exceeded=None)   features   2000 (exceeded=True)
  CES4               asked   5000 -> ids   5000 (exceeded=True)   features   2000 (exceeded=True)
  CES4               asked  20000 -> ids   8035 (exceeded=None)   features   2000 (exceeded=True)
  tl_2019_06_tract   asked   2000 -> ids   2000 (exceeded=True)   features   2000 (exceeded=True)
  tl_2019_06_tract   asked   5000 -> ids   5000 (exceeded=True)   features   2000 (exceeded=True)
  tl_2019_06_tract   asked  20000 -> ids   8057 (exceeded=None)   features   2000 (exceeded=True)
  DAC_CES4           asked   2000 -> ids   2000 (exceeded=True)   features   2000 (exceeded=True)
  DAC_CES4           asked   5000 -> ids   2310 (exceeded=None)   features   2000 (exceeded=True)

== CORS, Origin: http://localhost:8060 ==
  HOST                                          GET              OPTIONS
  ftp.cdc.gov (USALEEP CA_A.CSV)                200  ACAO None   200  ACAO None     <<< HE-1
  data.cdc.gov (Socrata USALEEP)                200  ACAO '*'    200  ACAO None
  services1.arcgis.com (OEHHA CES4)             200  ACAO '*'    200  ACAO '*'
  services1.arcgis.com (CAL FIRE DAC)           200  ACAO '*'    200  ACAO '*'
  services5.arcgis.com (HCAI 2010 tracts)       200  ACAO '*'    200  ACAO '*'
```

**HE-1 — `ftp.cdc.gov` sends no `Access-Control-Allow-Origin` header at all.** It answers **200** to a
machine fetch and a browser `fetch()` from the app origin is blocked. **The outcome file cannot be read at
run time from the browser** — it must be retrieved at **build time** and shipped as a local asset. That is
not a workaround; it is the correct architecture for this category anyway, because §1.m requires the app to
run behind a health organisation's perimeter with no external call. §5 builds it that way.
**Every ArcGIS host in this app's data model answers `*` on both GET and preflight.**
**The paging rule for all three:** the **ids channel returns what you ask for and the feature channel
returns `maxRecordCount` (2,000)**, and `exceededTransferLimit` is `True` on both — so it cannot tell them
apart. **Page with `resultOffset` until a short page comes back, and assert the total against
`returnCountOnly`.** Never page against the number you asked for.

### The trap index — HE-1 … HE-16

| # | Trap |
|---|---|
| **HE-1** | `ftp.cdc.gov` sends **no `Access-Control-Allow-Origin`** — 200 to a machine, blocked in a browser. Fetch the outcome file at build time |
| **HE-2** | The Socrata USALEEP copy has **no GEOID**, a non-unique tract number, **two forms of `county_name`** in one column (78 "counties" in a 58-county state), and a description that is wrong about its own coverage |
| **HE-3** | `www.cdc.gov` and `stacks.cdc.gov` return **403** to machine fetches. The data is on other CDC hosts; the documentation is not |
| **HE-4** | `le_range` is **NOT a confidence interval** — five national quintile bands. The uncertainty is `se_le` / `se(e(0))` and nothing else |
| **HE-5** | The `Abridged life table flag` code book is **not machine-retrievable** from four sources, and the flag does not order by tract size. Carry it as a raw code; **never gate on it** — its modal class is 80.5 % of the state |
| **HE-6** | ⚠⚠⚠ **A GEOID join from 2010 USALEEP to 2020-geography SVI 2022 returns 6,434 of 7,516 rows and no error** — 74 % of the population, looking exactly like a data gap. Run the whole app on one tract vintage |
| **HE-7** | CalEnviroScreen `tract` is a **Double** and `TractTXT` is an **unpadded String** — cast and `zfill(11)` on both sides |
| **HE-8** | The 2010 chain nests with **zero orphans** — 7,516 ⊆ 8,035 ⊆ 8,057 — **assert it in a suite**, because a silently partial join is indistinguishable from absence |
| **HE-9** | CalEnviroScreen is served in **wkid 3310** (California Albers). Without `outSR=4326` a tract's first vertex is `[-39795, -341919]` |
| **HE-10** | **411** tracts have a measured outcome and a null conditions percentile → *no prediction*, never zero (`unempP` 202 · `lingP` 193 · `housingBP` 27 · `eduP` 26 · `povP` 2) |
| **HE-11** | `objectIdFieldName` is **null on every layer here**; CES 4.0 carries a decoy `OBJECTID_1` and the DAC layer carries a non-OID column literally named `OBJECTID` beside its real `FID` |
| **HE-12** | "California Healthy Places Index 3.0" is **2,344 Los Angeles County tracts**, 2010 geography, **wkid 2229**, **layer 20**. The statewide index is behind a registration form |
| **HE-13** | Only the **DRAFT** CalEnviroScreen 5.0 is published as a service; no final 5.0 and **no Final 2026 DAC layer** exists on OEHHA's own org. The draft is on 2020 tracts and carries **`DiabetesPrev`**, a PLACES-derived indicator |
| **HE-14** | SVI encodes suppression as a **populated `-999`**, never null — it renders as *least vulnerable* on a 0–1 ramp |
| **HE-15** | CalEnviroScreen publishes **no interval on any indicator**, so its three health measures cannot carry a separability test |
| **HE-16** | `2010_Census_Tracts` has **no layer 0** — the only layer is **18**, named `tl_2019_06_tract`. Read `layers[].id`, never hard-code `/0` |

---

## 5. Build steps

**Target path: the React `<StrataApp config={AppLayout}>` engine.** The app is a single fixed page with a
`splitter`, a `views` node, a `window` and a docked `panel`, four bus-driven chart widgets and one
app-local registry override — all of which are layout-engine features. The vanilla house pattern would have
to reimplement the bus, and this app's whole value is in the cross-filter.

**There is a build step before the app, and it is not optional.** Three things force it: the outcome file
is **CORS-blocked** (HE-1), it is a CSV rather than a service, and the residual is a fit that must be
computed once and asserted rather than recomputed per draw. The build produces **one derived operational
layer**; everything else the app reads is live.

### 5.0 What the build writes, and where each field comes from

| Field | Type | Source | Rule |
|---|---|---|---|
| `geoid` | String(11) | `tl_2019_06_tract.GEOID` | the spine — already zero-padded (HE-16) |
| `county_name` | String | `tl_2019_06_tract.COUNTYFP` → county name | from the FIPS code, not from a name string |
| `pop_acs2019` | Integer | `CalEnviroScreen_4_0.ACS2019TotalPop` | null → rendered blank, never 0 |
| `le_yr` | Double | `CA_A.CSV` `e(0)` | absent → `state = 'no-outcome'` |
| `se_yr` | Double | `CA_A.CSV` `se(e(0))` | published per tract, all 7,516 |
| `le_flag` | Integer | `CA_A.CSV` `Abridged life table flag` | **raw NCHS code, never a gate** (HE-5) |
| `ces4_score_p` / `ces4_decile` | Double / Integer | `CIscoreP` / `CIdecile` | context only — the predictor does not use the composite |
| `pollution_p`,`edu_p`,`ling_p`,`pov_p`,`unemp_p`,`housing_p` | Double | the six CES 4.0 percentiles | any null → `state = 'no-prediction'` (HE-10) |
| `asthma_p`,`cvd_p`,`lbw_p` | Double | `asthmaP`,`cvdP`,`lbwP` | **context lane; no interval published** (HE-15) |
| `expected_yr` | Double | computed | the §2.1 OLS, coefficients frozen and printed |
| `resid_yr` | Double | computed | `le_yr - expected_yr` |
| `band_yr` | Double | computed | `1.96 * se_yr` |
| `state` | String | computed | `worse` / `better` / `not-separable` / `no-prediction` / `no-outcome` |
| `dac_status` | String | `Disadvantaged_Communities_CES4` | `'inside'` if the GEOID is in the 2,310, else **`'outside'`** — written explicitly, never inferred from a null (cmd 9) |

### 5.1 Prepare the workspace

```
/new-app  →  name: health-equity-overlay   ·  path: recipes/health-equity-overlay
cd recipes/health-equity-overlay && pnpm install
```

### 5.2 Fetch the outcome file at build time (HE-1)

```bash
mkdir -p data
curl -fsSL -o data/CA_A.CSV \
  https://ftp.cdc.gov/pub/Health_Statistics/NCHS/Datasets/NVSS/USALEEP/CSV/CA_A.CSV
curl -sI https://ftp.cdc.gov/pub/Health_Statistics/NCHS/Datasets/NVSS/USALEEP/CSV/CA_A.CSV \
  | grep -i last-modified | tee data/CA_A.LASTMODIFIED
# expect: 305984 bytes, 7,516 data rows, Last-Modified: Mon, 10 Sep 2018 12:38:51 GMT
```

`data/CA_A.LASTMODIFIED` is written into the app's footer and into every export header. **The build fails
if the file is not exactly 7,516 data rows** — a silent shrink is the failure mode this asserts against.

### 5.3 Page the three live layers (HE-16, HE-9, HE-11, cmd 16)

```
scripts/fetch-layers.mjs
  1. GET {service}/FeatureServer?f=json  for EACH of the three services, and take layers[].id.
     NEVER hard-code /0. Expect: 2010_Census_Tracts -> 18 · CalEnviroScreen_4_0_Results_ -> 0 ·
     Disadvantaged_Communities_CES4 -> 0.
  2. Derive the OID per layer from esriFieldTypeOID; refuse the build if a layer reports more than one.
     Expect FID · OBJECTID · FID.  Ignore any column merely NAMED OBJECTID (HE-11).
  3. Page each with resultOffset in 2000-row pages until a SHORT page comes back; assert the total
     against returnCountOnly. Expect 8057 · 8035 · 2310.  Never page on the ids count (cmd 16).
  4. Geometry: request outSR=4326 on the tract layer. CES 4.0 and DAC are attribute-only here —
     request returnGeometry=false, which sidesteps HE-9 entirely for those two.
  5. Keys: tract layer GEOID is already a padded String. CES4 `tract` and DAC `Centract` are Doubles:
     String(Math.trunc(v)).padStart(11,'0')  (HE-7).
```

### 5.4 Join, fit, classify — `scripts/build-residual-layer.mjs`

```
  a. Assert the geography chain BEFORE anything else (HE-8):
       usaleep 7516  ⊆  ces4 8035  ⊆  tracts 8057 ∪ {06037930401}
       print the three counts and the one known exception; ABORT on any other orphan.
  b. Fit the §2.1 OLS on the 7,105 tracts that carry an outcome and all six percentiles.
     Print n, the six coefficients, the intercept, R², residual SD.
     ASSERT they match §4 cmd 10 to 4 decimal places — the coefficients are a build artefact, and a
     drift means an input changed underneath the app.
  c. resid = le - expected ; band = 1.96 * se
     state = no-outcome      if le is absent
           | no-prediction   if any of the six percentiles is null
           | worse           if resid < -band
           | better          if resid > +band
           | not-separable   otherwise
  d. dac_status = 'inside' | 'outside', written on EVERY tract (cmd 9).
  e. Emit data/tracts-2010-residual.geojson (EPSG:4326) and a build report:
       8057 tracts · 762 worse · 328 better · 6015 not-separable · 411 no-prediction · 541 no-outcome
       -> the five states MUST sum to 8,057. ABORT if they do not.
       512 worse & outside designation, 2,566,562 people
```

*(The five states are a partition, and the build asserts it. Of the 541 no-outcome tracts, **23 are also
absent from CalEnviroScreen 4.0** — water tracts with neither an outcome nor a conditions score; they are
**not** a sixth state, because *no outcome* already answers the question the map asks, and the build
prints the 23 separately so the overlap is visible rather than inferred.)*

### 5.5 Publish or bundle

Two supported deployments, and the recipe ships the second by default:

- **Bundled** — `data/tracts-2010-residual.geojson` sits beside the app and is loaded as a GeoJSON
  operational layer. **No external call at run time from the tract layer.** This is the on-prem default and
  the one §1.m requires.
- **Published** — `/publish` the GeoJSON to Strata Serve as a FeatureServer layer (convert to EPSG:4326
  GeoParquet, add the `[[duckdb.datasources]]` block, write the metadata bundle, restart). Read-only,
  which is all this app ever needs. Use this when the customer wants the layer reused by other tools.

### 5.6 Author the map spec — `layers.json`

```
/create-map  →  name: Health Equity Overlay
  operationalLayers:
    1. tracts-2010-residual  (the derived layer; the only one carrying drawingInfo and popupInfo)
    2. dac-ces4              (SB 535 designation, live, UNFILLED reference outline only)
    3. ces4-live             (CalEnviroScreen 4.0, live, OFF by default — the context lane)
  baseMap: VectorTileLayer + styleUrl, keyless; the theme swaps it (vt-gray / vt-gray-dark)
  spatialReference: 4326
  initialState.viewpoint: California
```

### 5.7 Symbology — five states, and the outline carries separability (§2.3)

```
/symbology  →  layer tracts-2010-residual

  A uniqueValue renderer on `state` with five classes, NOT a classBreaks renderer on resid_yr —
  because three of the five states are not numeric and must not be forced onto a ramp:

    worse          → classBreaks on resid_yr, warm limb of DIVERGING.RdBu, 1px `fg` outline
    better         → classBreaks on resid_yr, cool limb of DIVERGING.RdBu, 1px `fg` outline
    not-separable  → flat #E3E6EA (light) / #242B34 (dark), NO outline
    no-prediction  → diagonal hatch, neutral
    no-outcome     → dotted hatch, neutral

  Polygon fills at alpha ~40/255 so the designation outline stays readable underneath.
  esriSMSCircle/Square only if any point symbol is ever needed — never esriSMSPath.
  The legend lists all five, "not separable" included, with its count.
```

### 5.8 Popup — the tract record, with its band and its vintages

```
/popup  →  layer tracts-2010-residual

  title: "{NAMELSAD} — {county_name}"
  fields, in this order:
    Life expectancy (2010–2015)      {le_yr} yr   ± published SE {se_yr} yr
    Expected from conditions         {expected_yr} yr
    RESIDUAL                         {resid_yr} yr   95% band ± {band_yr} yr
    Separability                     {state}
    SB 535 designation               {dac_status}
    Conditions decile (CES 4.0)      {ces4_decile}
    Context, NO INTERVAL PUBLISHED   asthma {asthma_p} · cardiovascular {cvd_p} · low birth weight {lbw_p}
    NCHS provenance flag             {le_flag}  (code book not machine-retrievable)
  A fixed footer line on EVERY popup:
    "Screen, not a determination. Life expectancy 2010–2015; conditions 2021; 2010 census tracts."
```

A `not-separable` tract's popup says **"not separable — this residual is not distinguishable from
measurement noise"** in place of a finding. A `no-outcome` tract says **"no estimate published"** and shows
no residual row at all — not a zero, not a blank.

### 5.9 Wire the app — `app.json` (the `AppLayout` of §2.7) and the registry override

```
/app  →  paste §2.7, then:
  - register the app-local widget:  <StrataApp registry={{ "filter-chips": FilterChips }} …>
  - if `filter-chips` is not built, swap the node for §2.9's named fallback (a `text` widget on the
    same source) — the layout is otherwise unchanged and the silhouette survives.
  - set theme-switch `initial` to "light", matching theme.mode (§6c).
  - add the 20 connections of §2.8.
```

### 5.10 Run

```
pnpm dev   →  http://localhost:5173
```

---

## 6. Verify the app — in its own terms

Three suites plus a driven pass. **The build gate is not enough for this app**, because its two worst
failure modes — a partially successful join and an absence rendered as a zero — both produce a screen that
looks finished.

### 6.1 Data suite — the assertions that catch a silent failure

| # | Assertion | Expected | Catches |
|---|---|---|---|
| D1 | The geography chain: `usaleep ⊆ ces4 ⊆ tracts ∪ {06037930401}` | 7,516 / 8,035 / 8,057, exactly one exception | **HE-6, HE-8** — the join that returns most of it |
| D2 | The outcome file has exactly **7,516** data rows and a non-empty `Tract ID` on every one | 7,516 / 0 blanks | a silent shrink or a re-publication |
| D3 | Every GEOID in the derived layer is **11 characters** and starts `06` | 8,057 / 8,057 | **HE-7** — a Double cast that lost the leading zero |
| D4 | No tract has `resid_yr` while `le_yr` is null, and none has `le_yr = 0` | 0 / 0 | an absence rendered as a measurement |
| D5 | State counts, **and that they sum to 8,057** | 762 / 328 / 6,015 / 411 / 541 → **8,057** | a reclassification going unnoticed, and any state double-counting a tract |
| D6 | `dac_status` is populated on **all 8,057** and takes only `inside`/`outside`; `inside` = 2,310 | 8,057 / 2,310 | a null read as "not designated" |
| D7 | The refit's six coefficients, intercept and R² match §4 cmd 10 to 4 dp | exact | an input changing under the app |
| D8 | Every tract with `state IN ('worse','better')` satisfies `abs(resid_yr) > band_yr`, and no `not-separable` tract does | 1,090 / 6,015 | the separability gate inverted |
| D9 | The derived layer contains **no field sourced from a 2020-geography layer** | 0 | **HE-6** re-entering by the back door |
| D10 | `le_flag` is present, is one of `{1,2,3}`, and **is referenced by no filter, no symbology class and no gate** | 3 values, 0 uses as a gate | **HE-5** — a code nobody can decode quietly becoming a rule |

### 6.2 Layout suite

| # | Assertion |
|---|---|
| L1 | The `AppLayout` parses against `@strata/schema` and every `WidgetSpec.type` is a registry key — **or is `filter-chips`, which is registered in the app-local override** |
| L2 | All 20 `connections` resolve: every `from`/`to` names a widget that exists and every `trigger`/`action` is a shipped `StrataTriggerType` / `StrataActionType` |
| L3 | The legend renders **five** rows and one of them is *not separable* |
| L4 | `theme-switch` `initial` equals `theme.mode` (§6c — otherwise the basemap disagrees with the UI at load) |
| L5 | At 375 px the `splitter` collapses to a column, the map is still visible, and no row scrolls horizontally |
| L6 | Measured contrast: every informational token ≥ **4.5:1** in both modes on both surfaces; `border-strong` ≥ **3:1** (re-run §2.5's table as a test, do not trust the numbers) |
| L7 | No widget in the tree is `search`, `near-me`, `directions`, `measure`, `date-filter`, `swipe`, `gauge` or `page-nav` — **the capability sweep is asserted, not just written** |

### 6.3 Behaviour suite — the signature loop

| # | Assertion |
|---|---|
| B1 | Brushing `resid-hist` to `[-6, -2]` filters the map, the scatter, the decile bars, the designation split and the table **in one gesture**, and the chip row shows the band with a live `showing n of 8,057` |
| B2 | Releasing the brush restores all 8,057 — no residual scope survives |
| B3 | Clicking decile 8 **stacks** a second chip without clearing the first, and removing the first leaves the second standing |
| B4 | Clicking *outside the designation* on `dac-split` yields **512** tracts and the KPI reads **512 / 2,566,562** |
| B5 | Clicking a `not-separable` tract opens a popup saying **"not separable"** and showing **no finding** |
| B6 | Clicking a `no-outcome` tract shows **"no estimate published"** and **no residual row** — no zero anywhere |
| B7 | A table row click adopts the tract (fly + flash + popup); **clicking the same row again releases it** — highlight cleared, popup closed |
| B8 | Toggling light↔dark swaps the basemap and **keeps the five state colours above 4.5:1** |
| B9 | The exported CSV of a brushed selection carries, per row, its `state` string, its `band_yr`, its `dac_status`, both vintages and the limits block — and a `no-outcome` row is exported with the words **"no estimate"**, never an empty cell |
| B10 | The export never truncates silently: past `maxChips` the chip row says **"+N more"**, and an export capped for size says **"capped, not complete — exported X of Y"** |

### 6.4 Drive it in a browser — the ten-second test

Open it cold and time how long it takes to see the product. **Pass** is: within ten seconds a reader can
say *"most of California is grey because most of it cannot be separated from noise, and the coloured
tracts are the ones that can — and two thirds of the bad ones are outside the line that carries the
money."* If the first read is "a vulnerability map", the ramp is doing too much work and the grey too
little; **make the grey calmer, not the ramp louder.**

Then check the three things a buyer will check, because §1.e's buyer signs their name to this:

1. **Open the method drawer.** Coefficients, intercept, R², n and the exclusions are all on screen. If a
   grant writer cannot reconstruct the arithmetic from this panel, the app has failed its buyer.
2. **Find a tract with a −2-year residual.** Confirm it reads *not separable* and offers no finding.
3. **Export, and read the header.** Screen not determination · both vintages · 2010 census tracts ·
   the count exported against the count available.

---

## 7. Harvest gaps into `../../../../strata/docs/troubleshooting.md`

Six candidates, ordered by how much damage each does when it is missed. The first is the one this recipe
would put in front of every other trap in the file.

1. **A join can succeed and still be wrong, and the partial case is worse than the empty one.**
   `troubleshooting.md` already carries "a join that silently returns nothing looks exactly like a data
   gap." **Sharpen it:** a GEOID join across census-tract vintages returned **6,434 of 7,516** rows — 74 %
   of California's population — with no error, no warning and a plausible statewide map (HE-6). The empty
   join announces itself; **the 74 % join does not.** The rule to add: *when two tract layers disagree on
   vintage, they must not be joined at all; pin the whole app to one vintage and assert the chain (subset,
   count, and the named exceptions) in a suite.* Generalises to every US tract, block-group and ZCTA
   binding, not just health.

2. **A column named "Range" is not an interval.** USALEEP's `le_range` takes **five values statewide** —
   national quintile bands — while the actual uncertainty is a separate per-row `se_le` (HE-4). A recipe
   that binds by column name renders a fabricated interval on an app whose entire honesty device is the
   interval. **Rule:** *before rendering any field as an interval, count its distinct values; a handful
   over thousands of rows means it is a class, not a bound.*

3. **A code book that cannot be fetched is a rendering constraint, not a documentation gap.** The NCHS
   provenance flag's meaning is retrievable from no machine-reachable source — `www.cdc.gov` and
   `stacks.cdc.gov` both 403, the Socrata column descriptions are empty, and the companion file has no such
   column (HE-3, HE-5). **Rule:** *a coded field whose code book cannot be retrieved may be displayed as a
   raw code with its distribution, and may never become a filter, a symbology class or a gate.* Pairs with
   the existing DHCS "403 site-wide, transcribe in a browser" entry.

4. **`Access-Control-Allow-Origin: (absent)` on a host that answers 200.** `ftp.cdc.gov` serves the
   authoritative outcome file to `curl` and blocks the browser (HE-1). This joins the file's existing
   family of *a status code is not an availability verdict* findings — the 403-with-a-body, the
   302-to-a-key-page, the soft 404, the HTTP-200 "Missing Key" HTML. **Rule:** *probe CORS with an `Origin`
   header on every host a browser will call, and treat an absent ACAO as a build-time-fetch requirement.*

5. **A designation layer is a set, not a flag.** `Disadvantaged_Communities_CES4` carries `DAC='Yes'` on
   **all 2,310** rows; a tract's "no" is its absence (cmd 9). Reading a null as `'No'` works by accident
   until the layer is filtered. **Rule:** *when a categorical field has one value across every row, it is
   a membership set — write the negative case explicitly on every feature.*

6. **A "Planned" widget must not become a silent stub.** The `print` map-tool wrapper is declared and not
   yet wired, and `buttonClick` is a shipped trigger whose `button` emitter is not (component manifest §3b,
   §4.1). This recipe **routed around both rather than stubbing** — export goes through `table` and the
   `export` data action, and the two `showHide` buttons have a chrome-based fallback (§2.8). **Rule worth
   recording:** *check the Planned list before wiring a trigger, and prefer a route that ships to a
   placeholder that does not.*

**Also recorded, and not a trap:** the Los Angeles County HPI 3.0 layer carries `LEB` (USALEEP life
expectancy) and `hpi` side by side on the same 2010 geography (cmd 12). That makes a **Los Angeles-only
sensitivity check** against §2.1's fit possible with no new source — a genuine follow-up, deliberately not
shipped, because a county-shaped second answer inside a statewide product is a different product.

**Nothing here belongs in `.claude/CLAUDE.md`.** The OID rule, the polygon-alpha rule and the EPSG:4326
rule it already carries were all exercised and all held.

---

## 8. Sources

**Bound by the application**

- **NCHS / NAPHSIS / RWJF — U.S. Small-area Life Expectancy Estimates Project (USALEEP)**, California
  tract file `CA_A.CSV`, `ftp.cdc.gov/pub/Health_Statistics/NCHS/Datasets/NVSS/USALEEP/CSV/CA_A.CSV` —
  7,516 tracts, `Last-Modified` 2018-09-10, covering deaths 2010–2015. Methodology: *U.S. Small-area Life
  Expectancy Estimates Project: Methodology and Results Summary*, Vital and Health Statistics 2(181), 2018.
- **CDC Open Data (Socrata) `5h56-n989`**, *U.S. Life Expectancy at Birth by State and Census Tract —
  2010-2015* — **probed and refused** (HE-2); recorded so the next reader does not bind it.
- **CalEPA / OEHHA — CalEnviroScreen 4.0 Results** (October 2021),
  `services1.arcgis.com/PCHfdHz4GlDNAhBb/…/CalEnviroScreen_4_0_Results_/FeatureServer/0` — 8,035 tracts.
- **CalEPA — SB 535 Disadvantaged Communities, 2022 designation on CalEnviroScreen 4.0**, republished by
  CAL FIRE, `services1.arcgis.com/jUJYIo9tSA7EHvfZ/…/Disadvantaged_Communities_CES4/FeatureServer/0` —
  2,310 tracts.
- **HCAI — `2010_Census_Tracts` / `tl_2019_06_tract`**,
  `services5.arcgis.com/fMBfBrOnc6OOzh7V/…/2010_Census_Tracts/FeatureServer/18` — 8,057 tract polygons,
  US Census Bureau TIGER 2019 (2010 census tract boundaries).
- **Basemaps** — VersaTiles OSM Gray / OSM Gray Dark (`tiles.versatiles.org`), OpenStreetMap contributors · ESA WorldCover 2021 · style © VersaTiles. Keyless, `commercial-ok`, from the shared basemap catalog (OpenFreeMap is on its deny-list).

**Probed and refused, each with its reason**

- **California Healthy Places Index 3.0**, LA County DPH republication of the Public Health Institute /
  Public Health Alliance of Southern California file (acquired 2022-04-25) — **Los Angeles County only**,
  2,344 tracts, wkid 2229, layer 20 (HE-12). The statewide index is distributed from
  `healthyplacesindex.org` behind a registration form.
- **CalEnviroScreen 5.0 (draft, January 2026)** — draft-only as a service, 2020 geography, embeds a CDC
  PLACES-derived `DiabetesPrev` indicator (HE-13).
- **CDC/ATSDR Social Vulnerability Index 2022** (Cal OES republication `CA_SVI_2022_tract`) — 2020
  geography (HE-6); suppression encoded as `-999` (HE-14).

**Read by the §1 study and carried here**

CDC PLACES FAQ and methodology (read via mirror; `cdc.gov` returns 403 to machine fetch) · *PLACES: Local
Data for Better Health*, Preventing Chronic Disease, 2022 · CDC/ATSDR SVI 2022 Documentation (17 May 2024) ·
CDC/ATSDR Environmental Justice Index FAQ · California Healthy Places Index 3.0 Technical Report (Public
Health Institute, 20 September 2022) · *California Mortality and the Healthy Places Index*, American
Journal of Epidemiology, 14 November 2024 · CalEPA/OEHHA CalEnviroScreen 5.0 release and preliminary 2026
DAC designation, 1 July 2026 · CalEPA SB 535 Disadvantaged Communities 2022 designation · SB 535 (2012),
AB 1550 (2016), AB 617 (2017) · PHAB Standards & Measures Version 2022 · Esri ArcGIS Solutions (Social
Equity Analysis; community-health packages) and Living Atlas PLACES/SVI items · City Health Dashboard ·
County Health Rankings & Roadmaps · PolicyMap USALEEP source page · California Government Code § 7290
et seq. (Dymally–Alatorre Bilingual Services Act) — recorded in §1.l as out of scope, not acted on.

**Method**

`strata/docs/how-to/find-and-verify-data.md` §2 (the seven-step probe) · `recipes/README.md` (recipe
anatomy) · `recipes/COMPONENT-MANIFEST.md` (component configuration; §10 the freestyle charter for §2.9) ·
`strata/docs/guide/app-design.md` · `strata/docs/troubleshooting.md`. Findings from this pass are recorded
in `.private/data_sources/data_sources_ca.md` and `.private/data_sources/data_sources_national.md`.

**Attribution line, printed in the app footer and in every export**

> U.S. Centers for Disease Control and Prevention, National Center for Health Statistics · National
> Association for Public Health Statistics and Information Systems · Robert Wood Johnson Foundation
> (USALEEP) · California Office of Environmental Health Hazard Assessment and California Environmental
> Protection Agency (CalEnviroScreen 4.0; SB 535 Disadvantaged Communities) · CAL FIRE · California
> Department of Health Care Access and Information · U.S. Census Bureau (TIGER) · OpenStreetMap
> contributors and VersaTiles — **no warranty; screening use only. A geographic screen, not a determination.**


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

> **Basemap set — superseded again 2026-10-13.** The OpenFreeMap pair above is retired (OpenFreeMap is on
> the shared catalog's deny-list; `ofm-positron` / `ofm-dark` resolve by alias). The basemaps come from
> the one keyless catalog vendored with `@strata/map-controls`, and this app follows its faint-shading
> pair `vt-gray` / `vt-gray-dark`, chosen by side-by-side screenshots against `osm` / `osm-dark`.
> The legacy `controls` block became `mapControls`.
