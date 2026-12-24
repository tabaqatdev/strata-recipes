# Recipe — Collateral & Portfolio Risk Map (Financial Services)

**Template:** `chart-board` — the silhouette **"the coverage board"** (§2).

**State: Researched — buildable.** §1 is page-verified (2026-08-16, every claim carrying its URL); §3 and
§4 are probed against live services with literal output in this file.

**Published brief** — verbatim from [tabaqat.net/solutions/financial-services](https://tabaqat.net/solutions/financial-services),
read 2026-08-13:

> **Collateral & Portfolio Risk Map** — خريطة مخاطر الضمانات والمحفظة · Status: **Soon**
> EN: "Map loan and mortgage collateral against flood, quake and wildfire exposure"
> AR: "ارسم ضمانات القروض والرهون مقابل تعرّض الفيضان والزلازل والحرائق."
> Standard: **IFRS S2 · Basel concentration**

> **Scope (honest).** The loan book and collateral register are proprietary and confidential; they are
> never public data. This is an **analytics layer over the bank's own data — not a core banking system and
> not a system of record**, deployed **on-prem behind the perimeter/SSO**, which is what clears InfoSec and
> is the reason this product exists. Public data supplies the **hazard layers** and the reporting geography
> only. The template's collateral register is **generated, seeded and labelled on screen**. **Analytics
> only** — no per-feature write path until the auth/editing release. Freshness is **refresh, not
> streaming**. Distance is **distance**: no drive-time claim without a self-hosted routing engine named
> here, and none is. The full boundary set, restated as rules on this design, is §2.3.

> **The computation is not new, and that is the point.** This app's core operation is *what is inside this
> footprint* — a point-in-polygon join already built and verified for emergency response, where the payload
> was people and lifelines. Here the payload is **exposure value**. Re-deriving that join from scratch would
> be the single largest avoidable cost in the build; §5 runs it once, at build time, so every reader sees
> the same figures.

---

## 1. Study — RESEARCHED (page-verified 2026-08-16)

*Every source in this section was opened and read on 2026-08-16; each claim carries the URL it came from.
Nothing in this section is a probe result — no endpoint is called here. The endpoints are probed in §4,
whose literal output settles the design questions this section raises.*

### The one business question

> **How much collateral value sits inside a published hazard zone — and how much sits where no published
> hazard map speaks at all?**

**The decision it drives.** Which portfolio segments to **reprice, limit, or disclose as physically
exposed** — and, in the same breath, which segments the bank must tell its supervisor it *cannot yet
answer for*. The second half is the point. A credit committee can act on "12 % of the book is in a
mapped flood zone." It cannot act on "88 % is not," because that 88 % is three different things wearing
one label.

**The unit of analysis is the portfolio total.** This app answers on **one published hazard convention,
taken as published**, and reports a portfolio number. It does not vary severity, does not step a return
period, and does not issue a verdict on an individual property. Those are three different products.

### The obligations that decide it

| Obligation | What it actually requires | Why it lands on this app |
|---|---|---|
| **IFRS S2 ¶29(c)** | the "**amount and percentage of assets or business activities vulnerable to climate-related physical risks**" | This is the app's headline, near-verbatim. "Percentage" forces a **denominator**, and a denominator is only honest if the assets no map covers are counted somewhere. |
| **IFRS S2 ¶29(a)(iii) pattern / ¶30** | disclose the **measurement approach, inputs and assumptions** and the rationale; prepare using "**all reasonable and supportable information that is available to the entity at the reporting date without undue cost or effort**" | The hazard layer's identity, class definition and **publication date** are the inputs. They are disclosable, so they must be on screen and in the export — not buried in a method note. |
| **NFIP mandatory purchase** | flood insurance is **required for federally backed mortgages** in Zones A/AE/AH/AO/V/VE; not required in X or D | The SFHA boundary is not merely analytical for a lender — it is a **contractual line on the loan file**. That is what makes the zone class a credit attribute rather than an ESG one. |
| **Basel geographic concentration** | exposure concentration measured by geography | Supplies the reporting geography and the framing, but **not** the appetite line — limits are a different product's protagonist. |
| **California SB 261** | a **climate-related financial risk report** from entities doing business in CA with >\$500 M revenue, deemed compliant if it follows **TCFD** or the **IFRS Sustainability Disclosure Standards** | ⚠ **State this honestly:** the Ninth Circuit enjoined enforcement on **2025-11-18** and CARB has said it will not enforce the 1 Jan 2026 statutory deadline pending appeal. SB 261 is therefore a **live reason to build the capability, not a deadline to sell against.** Do not put a countdown in this app. |

**The supervisory evidence that the gap is real, not rhetorical.** The ECB's 2022 thematic review of banks'
climate risk management found that **blind spots in the identification of climate & environmental risks
across key sectors, geographies and risk drivers were present in 96 % of institutions, and in 60 % of those
the gaps were judged major**; most banks "rely to a large extent on the use of proxies," and only ~15 %
were systematically collecting data granular enough to support risk identification, stress testing and
reporting. A supervisor's second question is never *what is your exposure* — it is *what is your coverage*.
(`bankingsupervision.europa.eu/ecb/pub/pdf/ssm.thematicreviewcerreport112022~2eb322a79c.en.pdf`)

### The incumbent landscape — page-verified, and where each one stops

Read 2026-08-16. This is a finding, not a list handed down; three products below were not in the brief at
all and two of the listed ones turned out to be a different market.

| Product | What its own pages claim | Where it stops for this question |
|---|---|---|
| **Climate X** — `climate-x.com`, and its IFRS S2 page `climate-x.com/regulation/ifrs-s2` | *Spectra*, "physical climate risk management software" translating risk into "financial loss metrics at the portfolio and asset levels"; "asset-level exposure, 2bn+ assets", "11 hazards, building-level vulnerability, geolocation precision down to address and parcel"; wildfire model "resolved at 30m"; clients managing "over \$13 trillion in assets"; alignment claimed with TCFD, IFRS S2, ECB, CSRD, **SB 261**, PRA SS5/25 | The IFRS S2 page walks ¶13–21 and the financial-effect requirement and makes **no statement anywhere about coverage gaps, excluded assets, or data-quality thresholds**. Coverage is asserted as a headline (2bn assets); the complement is never named. |
| **XDI** — `xdi.systems` | *XDI Climate Risk Hub*, "on-demand physical climate risk analysis"; "over 175 countries"; results "specific, traceable and assurable… traceable to the point of failure" within asset components | Traceability is to the **model's internals**, not to the **source map's silence**. Component-level failure analysis presumes hazard input exists at the asset. |
| **Jupiter Intelligence** — `jupiterintel.com` | *ClimateScore Global*, *MetricEngine*, *Compliance Hub*, *Site Intelligence*; "22k+ data values per location"; "credit, loss, and cashflow metrics"; scenarios in 5-year increments to 2100; 3 of the 5 largest US banks named as customers | Density per location is the selling proposition — the more values per point, the less visible the possibility that none of them is grounded in a published map at that point. |
| **Moody's — RMS Climate on Demand / Climate on Demand Pro** — `developer.rms.com/climate-on-demand/docs`, `moodys.com/…/physical-transition-risk` | hazard + financial impact modelling for "facilities and portfolios of facilities" across flood, heat stress, hurricane/typhoon, sea level rise, water stress, wildfire; **Return Period Damage Ratios** for short-term portfolio stress testing; explicitly discusses "reductions in collateral values" and "deterioration in the long-term credit quality of loan portfolios" | Closest to this app's buyer, and the one that most clearly owns **severity stepping** — which is precisely why this app must not. Output is a modelled damage ratio, not a statement about a published regulatory map. |
| **Cape Analytics (owned by Moody's)** — `capeanalytics.com` | "Property Intelligence" from imagery + computer vision: roof condition, vegetation overhang, exterior condition, *CAPE Roof Age*, *Peril Metrics* (wildfire, wind, hail); sold to "personal lines underwriters and actuaries," "commercial insurers," and "home equity lenders, loan traders, and real estate investors" | **Per-property attribution**, not portfolio-vs-published-map arithmetic. Answers *what is this building like*, never *what did the official map decline to say about it*. |
| **HazardHub (Guidewire)** — `guidewire.com/products/hazardhub` | "50+ Peril Risk Scores, 1 API Call"; "Wildfire. Wind. Hail. Flood. Crime. If it can affect a property, it's here."; address-level, P&C underwriting workflow | A score is always returned. An always-returnable score is structurally incapable of expressing *no map here*. |
| **ZestyAI** — `zesty.ai` | *Z-FIRE™*, *Z-HAIL™*, *Z-WIND™*, *Z-STORM™*, *Z-WATER™*, *Z-SPARK™*, *Z-PROPERTY™*; "200+ regulatory approvals," Z-FIRE "approved across the western U.S." incl. California DOI; 40+ carriers | Insurance rating, not credit. Its regulatory approvals are for **pricing filings**, a different obligation entirely. |
| **Cotality (formerly CoreLogic, rebranded March 2025)** — `cotality.com/products/climate-risk-analytics`, `/products/loan-level-market-analytics-llma` | *Climate Risk Analytics*, "13 industry-leading peril and sub-peril models," property-level physical **and financial** risk, IPCC scenarios at 2030/2040/2050, risk scores 1–100; integrates as a module into **Loan-Level Market Analytics**; claims property data on "99.9 percent of properties" | **Not in the assigned roster and the closest competitor of all** — it is already inside the mortgage loan file. Its coverage claim (99.9 % of *properties*) is a property-record claim, not a *hazard-map* claim; the two are routinely conflated. |
| **Fathom (acquired by Swiss Re)** — `fathom.global` | *Global Flood Cat*, "the first truly global catastrophe model to cover all major flood perils"; 30 m flood hazard maps; US/UK/Japan products; "flood risk information available for any climate scenario or regulatory framework up to 2100" | **Not in the roster.** The purest example of the pattern: where the regulator's map is silent, the market's product is a **global model that fills the silence**. That is a legitimate and useful answer to a different question. |
| **First Street** — reporting at `scientificamerican.com`, `cbsnews.com` | its national model finds **~14.6 M properties** at substantial flood risk against **~8.7 M** flagged by FEMA's maps — roughly **68 % more**, rising to 16.2 M by 2050; the stated reasons are current climate data, precipitation as a standalone risk, and **including areas FEMA has not mapped** | **Not in the roster, and the most important omission.** It has already proven the gap is large. It then does what everyone does: **replaces** the official map rather than **reporting** the difference. |
| **Kalibrate** — `kalibrate.com` · **Buxton** (now part of Audiense) — `audiense.com/products/audiense-in-person` | location intelligence, whitespace analysis, site evaluation, trade areas, footfall, lookalike audiences | Page-verified and **out of scope for this app**: network/site planning products, **no climate or hazard capability on either page**. They belong to the branch-network question, not the collateral one. |
| **FFIEC/CRA tooling — GeoDataVision** `geodatavision.com` | CRA performance evaluation reports, assessment-area review, HMDA market reports, loan distribution maps; it does carry a "Climate risk map demo" | Compliance-geography tooling. The climate demo is a **map view**, not a portfolio exposure computation — adjacent, not competitive. |

**The pattern across all of them, stated plainly.** Every product answers *how bad is it here* and answers
it **everywhere**, by substituting a proprietary model wherever the published map is silent. None of the
pages read reports the silence itself as a number. That is a rational product decision — an underwriter
wants an answer at every address — and it is exactly the wrong answer for a disclosure denominator, which
is graded on whether it is **honest about its own coverage**.

**And the substitution is not free.** GARP's 2026 benchmarking (`garp.org`, published 2026-06-30) put
**thirteen vendors** against the same assets, with a follow-up study of **seven vendors** on one dummy
portfolio: vendors "largely disagreed on which hazard ranked as the primary hazard," and on infrastructure
sites they disagreed on **whether flood risk existed at all**. Eight distinct methodological areas drive
the dispersion — spatial resolution, hazard indicators, vulnerability indicators, scenarios and
probabilities among them. A number that comes from a published map with a published date can be argued
about; a number that comes from a proprietary model can only be *believed*.

### The definitional trap — three states, never two

*"In the flood zone"* is not one thing, and *"not in the flood zone"* is three things. This is the finding
that decides the whole design.

| State | California source that says it | What it means |
|---|---|---|
| **In a mapped hazard zone** | NFHL `FLD_ZONE` ∈ {A, AE, AH, AO, V, VE} · CGS liquefaction / earthquake-induced landslide zones · CAL FIRE FHSZ High / Very High | Analysed, and found hazardous. Carries the NFIP purchase obligation for flood. |
| **Analysed, and found low** | NFHL Zone X (0.2 %-chance or minimal) · FHSZ Moderate | Analysed, and found *not* hazardous. A real, defensible answer. |
| **Not spoken to** | NFHL **Zone D** — "possible risk, but **no analysis conducted**" · outside NFHL availability altogether · **CGS "Unevaluated Areas"** — an explicitly published polygon set of quadrangles never evaluated for liquefaction or landslide · FHSZ jurisdictions that have not adopted the current maps | **The map declined to answer.** Silently folded into "not in the zone" by every naive portfolio count. |

Four hard facts behind that table, each page-verified:

1. **FEMA publishes its own coverage boundary.** The NFHL ArcGIS service carries an **`NFHL Availability`
   layer (ID 0)** alongside the flood-hazard polygons (`hazards.fema.gov/arcgis/rest/services/public/NFHL/
   MapServer`). Coverage is commonly cited at **~90 % of the US population**, leaving rural, tribal and
   newly developed areas outside detailed mapping. The complement is a *queryable geometry*, not an
   estimate.
2. **Zone D is a documented confession.** "Areas where there are possible but undetermined flood hazards,
   as no analysis of flood hazards has been conducted" — mapped, but not studied. It is a zone code that
   means *we do not know*, and it sorts into "not A/AE/V" in every simple `WHERE` clause ever written
   against this data.
3. **California publishes an unmapped layer outright.** CGS serves
   `CGS_Earthquake_Hazard_Zones/SHP_Unevaluated_Areas/FeatureServer` — "areas not evaluated for
   liquefaction or earthquake-induced landslides." The State of California has drawn a polygon around
   what it has not looked at, and published it as a feature service. **Nobody is using it as a portfolio
   denominator.**
4. **FEMA's own composite index drops perils silently.** The National Risk Index encodes two distinct
   silences — **"Not Applicable"** (no historical record and the hazard is not geographically possible)
   and **"Insufficient Data"** (a null component; FEMA names Drought, Wildfire and Landslide as hazards
   lacking source data in some areas). And, verbatim from FEMA's FAQ documentation: when a hazard is not
   applicable or has insufficient data, **"Expected Annual Loss for that hazard is simply not included in
   the community's final summation and scoring."** A tract's composite score is therefore computed over a
   **varying number of perils**, and the count is not shown.
   (`fema.gov/sites/default/files/documents/fema_national-risk-index_faq-page-documentation.pdf`)

**Vintage is the second half of the trap, and in California it moved this year.** CAL FIRE released the
**2025 Local Responsibility Area FHSZ maps in four phases (10 & 24 Feb, 10 & 24 Mar 2025)**, adding roughly
**1.2 million acres** of High or Very High designation, with some Very High zones *removed*; local
jurisdictions must adopt by ordinance **within 120 days of publication**. Two banks running the same
portfolio three months apart get different answers, legitimately. And CGS zones are a **single design
event** — 10 % exceedance in 50 years, an annual probability of 1 in 475 — not a family of return periods.

**Why this is a credit question in California specifically, not an ESG one.** Wildfire hazard reaches the
loan file through **insurance availability**, not through fire. Insurers non-renewed over 2.8 M
homeowners policies in fire-prone ZIP codes between 2020 and 2025; the FAIR Plan grew from ~154 k policies
in 2019 to ~668 k entering 2026, with residential exposure rising from **\$160 bn to \$558 bn between 2021
and 2025** (Stanford CEPP, Bick & Nguyen, 2025-05-15); every lender requires bound hazard insurance before
funding. Decisively for this app's thesis: **FAIR Plan dependence now appears in moderate- and low-wildfire-
risk ZIP codes at about twice its overall market share** (Stanford Report, 2026-06). The published hazard
zone does not explain where the collateral problem is. That is the strongest possible argument that the
zone boundary is a **convention to be reported against**, not a truth to be believed.

### The number that would be new

Every benchmark above reports **value inside the zone**. This app reports a **triple with a denominator**,
and every term traces to a named published layer with a printed date:

```
EXPOSURE, AS AT <hazard vintage>          of  $1.00 bn  total collateral
  ██ IN A MAPPED HAZARD ZONE     $  xxx M     NFHL A/AE/V · CGS zones · FHSZ High+VH
  ██ ANALYSED, FOUND LOW         $  xxx M     NFHL X · FHSZ Moderate
  ██ NOT SPOKEN TO               $  xxx M  ⚠  NFHL Zone D · outside NFHL availability
                                              · CGS Unevaluated Areas · FHSZ not adopted
```

**The headline is the third bar.** Supporting it, the decomposition no product read here offers: **which
peril was silent, on which layer, at which vintage** — and, where NRI is used, **how many hazards actually
entered a tract's composite score** out of those defined.

The claim of novelty is now checked rather than asserted, and it survives in this precise form: **none of
the eleven products read on 2026-08-16 publishes an uncovered-exposure figure as an output.** Several
publish the opposite — a coverage claim (2 bn assets, 175 countries, 99.9 % of properties, 30 m globally).
The market's answer to a silent map is to **fill it**; this app's answer is to **count it**. Both are
defensible; only one of them produces a number a supervisor can audit against a published map. This app
does not compete with a catastrophe model and must never imply that it does.

### The honest scope

- **An analytics layer over the customer's own data — never a system of record.** It coexists with the
  bank's stack and any Esri estate it runs. Nothing it outputs is authoritative for a credit decision on
  its own.
- **On-prem, behind the customer's perimeter and SSO.** No keyed provider, no cloud round-trip, no external
  call the app cannot make from inside a bank's network. The loan book and collateral register are
  proprietary and confidential and are never public data. This constraint is the reason the category
  exists, and it is visible in the design, not a deployment footnote.
- **Analytics only.** No per-feature write path and no per-user row-level entitlements until the
  auth/editing release — design for **team-level** views. Freshness is **refresh, not streaming**;
  hazard layers change on a publication cycle measured in months, so this costs nothing here.
- **Distance is distance.** Any proximity ring is a **labelled straight-line buffer** unless a self-hosted
  routing engine is named. No drive-time claim.
- **The collateral register is synthetic, seeded and labelled on screen** with a persistent notice — count
  and value distribution derived from published California mortgage aggregates, positions seeded within
  tracts in proportion to published housing counts, **never snapped to real parcels**, with the RNG seed
  recorded in this recipe so the numbers reproduce. The **hazard layers are real and are never
  synthesized**: a hazard lane with no source renders empty, with its citation.
- **This app takes one published hazard convention as published.** It ships **no return-period control of
  any kind**, no scenario, no future date, no address search, and issues no verdict on any individual
  property.
- **Screening, not modelling.** It says where the published maps put the money. It does not estimate loss,
  damage ratio, or probability of default, and it must say so persistently on screen and in every export.

### The buyer of record, and the market mismatch — stated honestly

**Buyer of record: the head of credit risk**, with the risk officer behind them — the person who signs for
exposure, concentration and disclosure, and for whom sovereignty is the entry ticket rather than a
preference. Two secondary readers share the same screen: the **IFRS S2 preparer**, who needs the
measurement approach and the vintage printed next to the number, and the **originator**, who wants to know
whether an application in a given tract should be priced differently.

**The mismatch, said out loud because it changes what this build proves.** This recipe is verified against
**US-California** — that is where FEMA NFHL, FEMA NRI, CGS seismic zones and CAL FIRE FHSZ are all public,
queryable, versioned and CORS-reachable, and it is therefore where every claim in this file can be checked
by a reader. **It is not necessarily where the buyer is.** None of FEMA NRI, NFHL, CGS or CAL FIRE exists
outside the United States; in a Gulf or other non-US market the hazard layers must be sourced locally and
the governing mandate is a domestic supervisory one rather than IFRS S2 / Basel alone. Even within the US,
a different state publishes a different substrate. So:

> **The California build is where the data is verifiable, not where the buyer is.** It is a *reference
> implementation and a proof of the method*, and it must be presented as one. What transfers to another
> market is the **three-state model, the vintage discipline and the uncovered-exposure denominator** —
> none of which depend on FEMA. What does **not** transfer is a single layer, field name or zone code.
> A demo run for a buyer in another market that silently implies their own regulator publishes these
> layers is a lie the first technical question will find.

### What §3 and §4 therefore owed — and paid

§4's pivotal probe is **not** the hazard layers — it is the **coverage probe**. Sample points across the
study area and record, per layer, how many fall **outside** it, how many land in an explicit *unknown*
class (Zone D, Unevaluated Area, Insufficient Data), and how many land in an *analysed-low* class. That
single number decides whether the headline above is a finding or a rounding error, and it must be run
**before any of §2's KPI design is fixed**. Alongside it, per layer: identity and the real
`objectIdFieldName` (never assumed on a service we did not publish), count vs a page of ids,
`maxRecordCount`, the literal value domain of every zone/class field, how the **publication date** is
carried (as a field, never as prose), extent in EPSG:4326, whether the service is polygon-queryable or
raster-backed, and CORS posture.

### 1.1 Sibling collisions — what this app may not do, and why

*Stated as prose and as devices, so this section stands alone. No other recipe is referenced, and none
needs to be read to apply what follows.*

Five products in this category put points on hazard polygons. They are told apart by **shape and by the
number each one headlines**, not by their data — two apps side by side must differ at a glance. This one is
the **portfolio-wide cross-filter board**: many perils, many assets, brushable, and the only one of the five
where the user *explores* rather than *looks something up*. Four boundaries are binding on it.

**1 · Severity belongs to the asset-scoring product. This app ships no return-period control.**
A separate product owns the **stepped severity axis** — a return-period control sized as a primary header
element, `←`/`→` from the keyboard, with a **band-change counter** naming the assets whose classification
moved between one severity level and the next, and a per-asset **score-decomposition card** on select.
That product's unit of analysis is the **individual asset's band**; this one's is the **portfolio total**.
The two headlines cannot be swapped: *value in zone* is **defined by** the published zone and cannot be
stepped, and *band instability* is meaningless at portfolio total. **Forbidden here:** a return-period
stepper, slider, or picker in any form; any severity axis; any per-asset band that changes as a control
moves; a score-decomposition card as the app's protagonist. This app takes **one published convention, as
published**, and its only "as at" control is the hazard **vintage**, which is a fact about the source rather
than a parameter the user chooses. *(A conditional, recorded here so it is not lost: if California's hazard
products turn out to publish only one usable severity level per peril, the severity product has no
protagonist and its decomposition may fold in here as a card. Even then, this app ships no return-period
control — a decomposition of a single published classing is not a severity axis. See the verdict below,
which bears directly on this.)*

**2 · Futures belong to the scenario product. This app is present tense, exclusively.**
A separate product owns **pathway comparison**: two synced panes or a draggable **swipe divider**, a horizon
stepper advancing both sides together, one shared legend and one shared class-break set, and a **divergence
readout** naming the first horizon at which two pathways stop agreeing. **Forbidden here:** any swipe
divider; any A|B pane pair; any horizon or year control; any projected, modelled or future-dated hazard
surface; any scenario name. This app renders **the hazard map published today** and nothing else. The
distinction is tense, and it is absolute — the moment a future date appears on this screen, the two products
have collapsed.

**3 · The single-address verdict belongs to the property-report product. This app has no address search.**
A separate product owns the **one-address answer**: a grid of synced per-peril inset panes around one shared
pin, a **drag-the-pin** gesture that recomputes every pane, a distance-to-the-nearest-different-boundary
line per peril, and an assembled report sheet. **Forbidden here:** an address search box; a geocoder; a
single-property report sheet; a per-peril inset grid; any per-feature verdict. Selecting a point in this app
scopes and explains the **population**; it never renders a judgement on the property. Population versus
individual is the boundary, and an address bar crosses it in one keystroke.

**4 · Limits and rank belong to the concentration product. This app ranks nothing.**
A separate product owns the **appetite line**: buckets ordered by **limit utilisation** with breaches pinned
to the top, large **rank numerals**, **utilisation bars**, and a headline about headroom before a breach.
Its argument is against a **limit somebody else wrote**; this app's other side of the exposure is a **hazard
polygon**, and it touches no appetite limit at all. **Forbidden here:** rank numerals; utilisation bars; a
ranked list as the primary navigation; any limit, appetite or headroom figure. The chart rail here sorts and
filters — it does not *rank as the product*.

**One further scope edge, not a ruled collision but worth stating.** This app **produces figures for** a
disclosure; it does not **assemble** one. It carries no accumulating evidence tray, no claims-versus-figures
counter, and no framework-line-item completeness rack counting requirements evidenced against requirements
outstanding. Its export is a scoped reading — the numbers, the filters that produced them, the layers and
their vintages — handed to whoever is writing the pack.

**And the reuse that makes this app cheap.** Its core computation is *what is inside this footprint* —
already built and verified for emergency response, where the payload was people and lifelines. Here the
payload is **exposure value**. Re-deriving that join from scratch would be the single largest avoidable cost
in this build.

---

> **§1 verdict.** The solution is **not invalidated — it is strengthened**: California publishes its own
> silence (NFHL Zone D and the `NFHL Availability` layer, CGS `Unevaluated Areas`, NRI *Insufficient Data* /
> *Not Applicable*), so the uncovered-exposure headline is **arithmetic over published layers rather than a
> model**, and none of the eleven products page-verified on 2026-08-16 reports it. **Two things reshape the
> design.** *(a)* The KPI becomes a **three-state triple with a denominator** — *in a mapped zone · analysed
> and found low · not spoken to* — not the two-state *in zone / unmapped* pair a naive portfolio count
> assumes; "not in the zone" is two different answers and collapsing them is the failure this app exists
> to fix.
> *(b)* Wildfire reaches the loan file through **insurance availability**, and FAIR Plan dependence now runs
> at ~2× market share in *moderate- and low-*hazard ZIP codes — so the published zone is a **convention to
> report against, not a truth to believe**, and the app must never style a zone boundary as a verdict.
> **One caution to carry forward:** the evidence read here indicates California publishes **two** usable
> return periods for flood (1 % and 0.2 % annual chance), **one** for seismic (10 % in 50 years ≈ 1-in-475),
> and **none** for wildfire — page-level, not probed, but it points against a sibling severity product
> surviving, which would enlarge this app's scope by a decomposition card. §4's coverage probe settles it.

> **§4 settled it, and corrected §1 in three places.** *(a)* The coverage headline holds and is larger than
> §1 could know: **54.9 % of California's published building value sits in a CGS *Unevaluated Area*, and
> 61.9 % has at least one of the three perils unanswered by a published map** (§4.6). *(b)* §1's reliance on
> FEMA's `NFHL Availability` layer does **not** survive — that host blocks every request, service and static
> download alike, so from inside a bank's network California's open flood surfaces can answer *"is there a
> flood polygon here?"* and cannot answer *"is there a map here?"*; the flood third state is reported as
> exactly that, with its bound stated (§4.6 T17). *(c)* The return-period reading is confirmed and is
> sharper than expected: flood publishes **1 % and 0.2 %**, seismic ground motion publishes **475-yr and
> 2,475-yr** while the seismic *zones* publish a single design event, and wildfire publishes **no
> probability at all** — three ladders that no arithmetic reconciles (§4.11). A single return-period control
> across the three perils would fabricate the wildfire series, which is a data reason, on top of the product
> reason, for this app to ship none.

## 2. UI design spec

**Template: `chart-board`.** The silhouette is **"the coverage board"**: a rail of brushable charts is the
protagonist, a hero map is the evidence, and the one chart nobody else ships — *exposure by coverage
state* — sits at the top of the rail and at the top of the map.

Everything a builder needs is written out below. **Nothing in this recipe requires looking a template up.**

### 2.1 The `chart-board` skeleton, inlined

The template, stated in full so it can be built from this file alone:

> **`chart-board`** — charts are the protagonist, not the map. A rail of **2–4 brushable charts** sits
> beside a **hero map**. Selecting a category or a band on any chart applies a `filter` to the map **and**
> to the sibling charts; the map's `extentChange` recomputes the charts; active scope is shown as a
> removable chip row with a **Clear all**. Widgets: `map` · `carto` · `chart` · `filter` · `table` ·
> `data-actions`. The result must feel like **analytics software, not a map viewer** — which means the
> rail leads and the map serves it, never the reverse.
>
> *(Two clauses of that definition are not buildable against the current core and are handled in §2.9: the
> chip row cannot stack filters (G1), and the map emits no `extentChange`, so the charts cannot recompute
> on pan (G6). The silhouette is built in full; the gaps are labelled on screen, not faked.)*

Applied here, at desktop width:

```
┌ HEADER  Collateral & Portfolio Risk Map — California reference implementation      [print] [share] ┐
├ NOTICE BAR (persistent, never the status line) ────────────────────────────────────────────────────┤
│ Hazard as published:  flood NFHL-schema panels · liquefaction CGS ZoRI (quadrangle programme)      │
│ · wildfire FHSZ SRA map dated 2023-09-29 + LRA map dated 2025-03-24.   Screening, not a            │
│ catastrophe model — no loss, damage ratio or PD is estimated.   Collateral register: GENERATED,    │
│ seeded (seed 20260816), from published CA aggregates — not any institution's book.                 │
├ SCOPE ROW   [ scope: quake = Not spoken to ]  ×      [ Clear ]        250 of 20,000 positions      │
├──────────────────────────────┬─────────────────────────────────────────────────────────────────────┤
│ CHART RAIL (panel, dock left │                        MAP (hero)                                    │
│  360 px · 280–560 · resizable│  collateral points, graduated by exposure, coloured by disclosure    │
│                              │  state; hazard zones as low-alpha underlays (alpha 40/255)          │
│ ▮ EXPOSURE BY COVERAGE STATE │  ┌ EXPOSURE, AS PUBLISHED ────────────────────────── floating ────┐ │
│   ── the signature chart ──  │  │ of $10.67 bn total collateral in scope                          │ │
│   flood   ███▏░░░░░▏▨▨       │  │ ██ IN A MAPPED HAZARD ZONE   $ x,xxx M    xx.x %               │ │
│   quake   ██▏░░▏▨▨▨▨▨▨       │  │ ░░ ANALYSED, FOUND LOW       $ x,xxx M    xx.x %               │ │
│   fire    ███▏░░░░░░░░▏▨     │  │ ▨▨ NOT SPOKEN TO             $ x,xxx M    xx.x %  ⚠            │ │
│   ██ in a mapped zone        │  └────────────────────────────────────────────────────────────────┘ │
│   ░░ analysed, found low     │                                                                     │
│   ▨▨ not spoken to           │  ┌ LEGEND (bottom-left, filters — click hides, shift-click isolates)│
│ ▮ EXPOSURE BY PUBLISHED CLASS│  └──────────────────────────  coordinate · zoom · CRS (bottom-right)│
│ ▮ EXPOSURE BY LTV BAND       │                                                                     │
│ ▮ EXPOSURE BY COUNTY         │                                                                     │
│ ─────────────────────────    │                                                                     │
│ SCOPE BUILDER (filter)       │                                                                     │
│   product · LTV · exposure   │                                                                     │
│ ─────────────────────────    │                                                                     │
│ LAYER PROVENANCE (list)      │                                                                     │
│   layer · authority · what   │                                                                     │
│   its classes mean · vintage │                                                                     │
├──────────────────────────────┴─────────────────────────────────────────────────────────────────────┤
│ TABLE  positions in scope — "250 of 20,000 rows"  · row adopts (fly + popup) · second click releases│
└ STATUS LINE  transient progress only ───────────────────────────────────────────────────────────────┘
```

**Phone / `responsive.small`.** The body row collapses to a column: notice bar → the coverage-state chart
and the exposure card (as a normal block, not floating) → map at 55 vh → the remaining rail charts →
table. The rail's dock becomes `top`. Nothing is hidden; the order changes.

**Why the rail is on the left and not the right.** The template does not care which side; this app does.
The first thing to read is the coverage-state chart, and in an LTR reading order the first thing read is
top-left. In RTL (`lang-switch` → `ar`) the panel dock mirrors to `right` with the same rule.

### 2.2 The signature loop

> **Click a coverage state → the whole board becomes that population.**

`carto` (exposure by coverage state) `categorySelect` → `filter` on the collateral layer via
`store.setDefinition` → the map re-queries in place (no remount), the table re-scopes and prints
`n of 20,000`, the three exposure figures recompute from the source, and the scope row names the
classification in force with a control that clears it.

It is the third segment that makes it this app: **clicking *NOT SPOKEN TO* leaves on screen only the
collateral that no published hazard map has an opinion about.** No benchmarked product ships that gesture,
because no benchmarked product carries that class.

Secondary loops, all live on first render: the legend isolates a published hazard class on the *hazard*
layer (a different layer from the register, so the two scopes genuinely coexist); a table row adopts a
position and releases it on a second click; the Scope builder produces a compound `WHERE` that every widget
follows; and a scope change writes a URL parameter so a reading deep-links.

**The figures follow the scope, not the viewport** — deliberately, and also necessarily (§2.9 G6). A
disclosure number that changes as the reader pans is a poor disclosure number: it cannot be quoted without
also quoting a camera position. Here the denominator is whatever the chip row says it is, and nothing
else.

### 2.3 What this app may not do — the boundaries, in this recipe's own words

**The category boundaries.** These are hard constraints on the design, not preferences.

| Boundary | What it forbids here |
|---|---|
| **Analytics layer, never a system of record** | nothing this app prints is authoritative for a credit decision on its own; it coexists with the bank's stack and any Esri estate it runs, and says so on screen and in every export |
| **Distance is distance** | any proximity ring is a **labelled straight-line buffer**, on screen and in every export. A drive-time claim would need a self-hosted routing engine named in this recipe. **None is named, so this app draws no ring at all** and offers no travel-time anything |
| **Near-real-time by refresh, not streaming** | freshness is `refreshIntervalSeconds` / a `timer → refresh`. No transaction stream, no live feed, no "real-time" claim. Hazard layers move on a publication cycle measured in months, so this costs nothing |
| **No per-feature write path** | read-only. No editing, no attachment writes, no propose-and-approve. Feature edits would need a writable, authenticated ESRI backend; none is named |
| **Team-level views, not per-user row entitlements** | the perimeter and SSO are the access control. There is no "this RM sees only their customers" filter, and the design must not imply one |
| **On-prem, behind the perimeter** | **no keyed provider and no external call the app cannot make from inside a bank's network.** Basemaps are keyless (the shared catalog; the theme pair is OSM Gray / OSM Gray Dark). Every hazard layer named in §3 has a bulk path recorded in §4 so it can be held inside the perimeter; anything that could only be answered by a live call out of the network is disqualified, and one such source is (§3, flood) |
| **Templates ship synthetic data** | the collateral register is generated, seeded and labelled on screen with a persistent notice. Public hazard data is **never** synthesized: a lane with no source renders empty with its citation |

**Four sibling devices this design must not reuse.** Five products in this family put points on hazard
polygons; they are told apart by shape and by the number each one headlines. Stated as devices, so no other
document is needed:

1. **No severity axis.** A separate product owns the **stepped return period** — a return-period control
   sized as a primary header element, `←`/`→` from the keyboard, a **band-change counter** naming the
   assets whose classification moved between one level and the next, and a per-asset **score-decomposition
   card** on select. Forbidden here in any form: a return-period stepper, slider or picker; any severity
   axis; any per-asset band that moves as a control moves; a score-decomposition card as protagonist. This
   app takes **one published convention as published**. Its only "as at" is the hazard **vintage**, which
   is a fact about the source, not a parameter the user chooses. §4 shows why this is also a data
   constraint: the three perils publish return periods on ladders that do not align, and wildfire publishes
   none at all.
2. **No futures.** A separate product owns **pathway comparison**: synced A|B panes or a draggable swipe
   divider, a horizon stepper advancing both sides, one shared legend and class-break set, and a
   **divergence readout**. Forbidden here: any swipe divider; any A|B pane pair; any horizon or year
   control; any projected, modelled or future-dated hazard surface; any scenario name. This app is present
   tense, exclusively — it renders the hazard map published today.
3. **No single-address verdict.** A separate product owns the **one-address answer**: a grid of synced
   per-peril inset panes around one shared pin, a drag-the-pin gesture that recomputes every pane, a
   distance-to-the-nearest-different-boundary line per peril, and an assembled report sheet. Forbidden
   here: an address search box; a geocoder; a single-property report sheet; a per-peril inset grid; any
   per-feature verdict. Selecting a position here **scopes and explains the population**; it never renders
   a judgement on the property, and the popup says so.
4. **No ranking.** A separate product owns the **appetite line**: buckets ordered by limit utilisation with
   breaches pinned to the top, large rank numerals, utilisation bars, and a headline about headroom before
   a breach. Forbidden here: rank numerals; utilisation bars; a ranked list as the primary navigation; any
   limit, appetite or headroom figure. This rail sorts and filters — it does not rank as the product.

**One further edge, not a ruled collision.** This app **produces figures for** a disclosure; it does not
**assemble** one. No accumulating evidence tray, no claims-versus-figures counter, no framework-line-item
completeness rack. Its export is a scoped reading — the numbers, the scope that produced them, and every
layer with its vintage — handed to whoever writes the pack.

### 2.4 The number that is new — and it is measured, not asserted

Every product surveyed in §1 reports **value inside the zone**. This app reports a **triple with a
denominator**, and every term traces to a named published layer with a printed vintage:

```
EXPOSURE, AS PUBLISHED                    of  $10.67 bn total collateral in scope
  ██ IN A MAPPED HAZARD ZONE     $  xxx M     flood A/AE/AH/AO/V/VE · liquefaction ZoRI · FHSZ High+VH
  ░░ ANALYSED, FOUND LOW         $  xxx M     flood X / X500 · FHSZ Moderate / NonWildland
  ▨▨ NOT SPOKEN TO               $  xxx M  ⚠  flood Zone D or outside every published panel
                                              · CGS "Unevaluated Areas" · outside both FHSZ surfaces
```

§4 settles whether that third bar is a finding or a rounding error, **on published data, before any
synthetic collateral exists**. Measured across all 9,129 California census-tract interior points, weighted
by FEMA's own published building-exposure value ($7.744 tn):

| Peril | In a mapped zone | Analysed, found low | **Not spoken to** |
|---|---:|---:|---:|
| **Earthquake — liquefaction** (CGS Zones of Required Investigation) | 15.9 % | 29.1 % | **54.9 %** — $4.254 tn in CGS *Unevaluated Areas* |
| **Wildfire** (CAL FIRE FHSZ, SRA 2023 ∪ LRA 2025) | 18.5 % | 78.6 % | **3.0 %** — $231 bn outside both surfaces |
| **Flood** (Cal OES NFHL-schema panels + `Zone D`) | 4.9 % | 14.5 % | **10.5 %** exactly — $625 bn in `Zone D`, $184 bn in two counties with no DFIRM at all — **plus a further 70.2 % with no published flood polygon at the point** (an upper bound; see §4.6 T17) |

The headline is the third column, and it is not small: **more than half of California's published building
value sits where the state's own seismic-hazard programme has published a polygon saying it has not
looked.** That polygon set is a live feature service. Nobody is using it as a portfolio denominator.

Two further measured findings that the design has to carry, both from §4:

- **A federal composite index is silent on wildfire across a third of the value.** FEMA's National Risk
  Index returns `WFIR_RISKR = 'No Rating'` on **3,984 of 9,106 California tracts — $2.628 tn, 33.9 % of
  building value** — with `WFIR_EXPB = 0`. On **85 of those tracts ($43.6 bn)** CAL FIRE's published map
  says *High* or *Very High*. Two published authorities, one peril, opposite answers. The app therefore
  never blends NRI with the zone layers into a single score; NRI is a **separate, labelled lane**.
- **Vintage moves the answer by more than the peril does.** Swapping the still-live superseded FHSZ
  surface for the current one reclassifies **$470.7 bn — 6.1 % of California's building value** ($365.1 bn
  into High/Very High, $105.6 bn out) — more than any modelling choice this app could make. That is why the
  vintage lives in a persistent notice bar and in every export, not in a method note.

**Screening, not modelling**, said persistently: this app states where the published maps put the money. It
estimates no loss, no damage ratio and no probability of default, and it must never imply that it competes
with a catastrophe model.

### 2.5 The `AppLayout` sketch

Registry widgets and manifest config keys only. `layers.json` is §3's map spec; this file never contains
map styling.

```jsonc
{
  "version": "1",
  "theme": { /* §2.7 */ },
  "splash": {
    "title": "Collateral & Portfolio Risk Map",
    "body": "A screening layer over published hazard maps. The collateral register on this demo is GENERATED and seeded — it is not any institution's book. Hazard layers are real and are never synthesized. Nothing here estimates loss.",
    "dismissible": true, "once": true
  },
  "pages": [{
    "id": "board", "title": "Coverage board", "type": "fixed",
    "header": { "kind": "row", "gap": 12, "children": [
      { "kind": "widget", "widget": { "id": "ttl", "type": "text",
          "props": { "content": "Collateral & Portfolio Risk Map — California reference implementation", "as": "h3" } } },
      { "kind": "widget", "widget": { "id": "prt", "type": "print", "props": { "mapId": "map" } } },
      { "kind": "widget", "widget": { "id": "shr", "type": "share", "props": { "title": "Share this reading" } } },
      { "kind": "widget", "widget": { "id": "lang", "type": "lang-switch",
          "props": { "locales": [{ "code": "en", "label": "EN" }, { "code": "ar", "label": "العربية" }] } } }
    ]},
    "root": { "kind": "column", "gap": 0, "children": [

      /* NOTICE BAR — persistent, everything true for as long as the data is on screen */
      { "kind": "card", "style": { "borderLeft": "4px solid var(--strata-warning)" }, "children": [
        { "kind": "widget", "widget": { "id": "notice", "type": "text", "props": { "as": "p",
            "content": "Hazard as published — flood: NFHL-schema panels · liquefaction: CGS Zones of Required Investigation (quadrangle programme, partial coverage) · wildfire: FHSZ SRA map dated 2023-09-29 and LRA map dated 2025-03-24. Screening, not a catastrophe model: no loss, damage ratio or probability of default is estimated. Collateral register: GENERATED, seed 20260816, distribution derived from published California mortgage aggregates — not any institution's book, and never snapped to a real parcel." } } }
      ]},

      /* SCOPE ROW — see §2.9 for what ships and what is stubbed */
      { "kind": "flow-row", "gap": 8, "children": [
        { "kind": "widget", "widget": { "id": "scope-chips", "type": "placeholder",
            "props": { "label": "Scope chips — one published classification at a time in this release (§7 gap G1); the compound scope lives in the Scope builder below", "minHeight": 34 } } },
        { "kind": "widget", "widget": { "id": "acts", "type": "data-actions", "props": { "hideWhenEmpty": true } } }
      ]},

      /* BODY */
      { "kind": "row", "gap": 0, "style": { "flex": "1 1 0%", "minHeight": 0 },
        "responsive": { "small": { "kind": "column" } },
        "children": [

        { "kind": "panel", "dock": "left", "title": "Portfolio", "width": 360, "minWidth": 280, "maxWidth": 560,
          "responsive": { "small": { "dock": "top", "width": 260 } },
          "children": [

          /* ▮ THE SIGNATURE CHART — exposure by coverage state, per peril */
          { "kind": "widget", "widget": { "id": "rail-state", "type": "carto",
              "props": { "title": "Exposure by coverage state",
                "widgets": [
                  { "id": "cs-flood", "kind": "category", "layerId": "collateral", "field": "flood_state",
                    "operation": "sum", "valueField": "exposure_usd", "title": "Flood — as published" },
                  { "id": "cs-quake", "kind": "category", "layerId": "collateral", "field": "quake_state",
                    "operation": "sum", "valueField": "exposure_usd", "title": "Earthquake — liquefaction ZoRI" },
                  { "id": "cs-fire",  "kind": "category", "layerId": "collateral", "field": "fire_state",
                    "operation": "sum", "valueField": "exposure_usd", "title": "Wildfire — FHSZ" }
                ] },
              "dataSource": { "layerId": "collateral" } } },

          /* ▮ the published class behind the state */
          { "kind": "widget", "widget": { "id": "rail-class", "type": "chart",
              "props": { "charts": [
                { "id": "c-class", "title": "Exposure by published class", "kind": "bar",
                  "source": { "layer_id": "collateral", "field": "worst_class",
                              "value_field": "exposure_usd", "stat": "sum" } } ] },
              "dataSource": { "layerId": "collateral" } } },

          /* ▮ LTV — a BAND field, never a histogram (see §2.9 / §7 gap G2) */
          { "kind": "widget", "widget": { "id": "rail-ltv", "type": "chart",
              "props": { "charts": [
                { "id": "c-ltv", "title": "Exposure by LTV band (assumed)", "kind": "bar",
                  "source": { "layer_id": "collateral", "field": "ltv_band",
                              "value_field": "exposure_usd", "stat": "sum" } } ] },
              "dataSource": { "layerId": "collateral" } } },

          /* ▮ the reporting geography */
          { "kind": "widget", "widget": { "id": "rail-county", "type": "chart",
              "props": { "charts": [
                { "id": "c-cty", "title": "Exposure by county", "kind": "bar",
                  "source": { "layer_id": "collateral", "field": "county",
                              "value_field": "exposure_usd", "stat": "sum" } } ] },
              "dataSource": { "layerId": "collateral" } } },

          /* SCOPE BUILDER — the only surface that produces a genuine compound WHERE */
          { "kind": "widget", "widget": { "id": "flt", "type": "filter",
              "props": { "layerId": "collateral", "title": "Scope builder",
                "fields": [
                  { "name": "product",      "label": "Product",        "type": "string" },
                  { "name": "ltv",          "label": "LTV %",          "type": "number" },
                  { "name": "exposure_usd", "label": "Exposure (USD)", "type": "number" },
                  { "name": "county",       "label": "County",         "type": "string" },
                  { "name": "flood_state",  "label": "Flood — state",  "type": "string" },
                  { "name": "quake_state",  "label": "Quake — state",  "type": "string" },
                  { "name": "fire_state",   "label": "Wildfire — state","type": "string" }
                ] } } },

          /* LAYER PROVENANCE — what each class means and when it was published */
          { "kind": "widget", "widget": { "id": "prov", "type": "list",
              "props": { "columns": 1, "items": [
                { "layer": "Flood — NFHL-schema panels", "authority": "see §3", "classes": "A/AE/AH/AO/V/VE = mapped SFHA · X/X500 = analysed, low · D = no analysis conducted · no polygon = outside every published panel", "vintage": "per DFIRM panel" },
                { "layer": "Liquefaction ZoRI", "authority": "California Geological Survey (PRC §2690 et seq.)", "classes": "inside = regulatory zone of required investigation · Unevaluated Area = never evaluated · neither = evaluated, not zoned", "vintage": "quadrangle programme" },
                { "layer": "FHSZ SRA", "authority": "CAL FIRE (PRC §4201-4204)", "classes": "Moderate · High · Very High", "vintage": "map dated 2023-09-29, adopted 2024-01-31, implemented 2024-04-01" },
                { "layer": "FHSZ LRA", "authority": "CAL FIRE", "classes": "Moderate · High · Very High · NonWildland", "vintage": "map dated 2025-03-24" },
                { "layer": "FEMA National Risk Index", "authority": "FEMA", "classes": "separate lane — never blended into the state above", "vintage": "item modified 2025-12-18" }
              ] } } }
        ]},

        /* MAP — the hero, with the exposure card floating over it */
        { "kind": "section", "mode": "fixed",
          "style": { "flex": "1 1 0%", "minWidth": 0, "height": "100%", "position": "relative" },
          "children": [
            { "kind": "widget", "widget": { "id": "map", "type": "map",
                "props": { "config": { "$ref": "layers.json" },
                  /* The standard map controls — zoom in · zoom out · home | layers · basemap · legend ·
                     full screen, fixed top-right (top-left in RTL), Layers / Basemap drawers resizable
                     (260–520 px) — are always on and never configured. `mapControls` only opts in:
                     no tools; `scale` carried over from the legacy `controls` block. */
                  "mapControls": { "scale": true } } } },

            { "kind": "panel", "dock": "float", "title": "Exposure, as published",
              "width": 340, "minWidth": 260, "maxWidth": 460,
              "style": { "position": "absolute", "top": "16px", "left": "16px", "zIndex": 5 },
              "children": [
                { "kind": "widget", "widget": { "id": "kpi-total", "type": "kpi",
                    "props": { "label": "Collateral in scope", "unit": "USD",
                               "stat": { "field": "exposure_usd", "op": "sum" } },
                    "dataSource": { "layerId": "collateral" } } },
                { "kind": "widget", "widget": { "id": "kpi-n", "type": "kpi",
                    "props": { "label": "Positions in scope",
                               "stat": { "field": "OBJECTID", "op": "count" } },
                    "dataSource": { "layerId": "collateral" } } },
                { "kind": "widget", "widget": { "id": "triple", "type": "carto",
                    "props": { "title": "of which, on the worst published state",
                      "widgets": [
                        { "id": "cs-worst", "kind": "category", "layerId": "collateral",
                          "field": "state_worst", "operation": "sum", "valueField": "exposure_usd",
                          "title": "In a mapped zone · Analysed, found low · Not spoken to" } ] },
                    "dataSource": { "layerId": "collateral" } } },
                { "kind": "widget", "widget": { "id": "caveat", "type": "text",
                    "props": { "as": "p", "content": "Screening against published maps. Not a loss estimate, not an insurance determination, not advice on any individual property." } } }
              ]},

            { "kind": "widget", "widget": { "id": "sbar", "type": "status-bar",
                "props": { "showCoords": true, "showZoom": true, "showScale": true, "crs": "EPSG:4326" } } }
        ]}
      ]},

      /* TABLE */
      { "kind": "widget", "widget": { "id": "tbl", "type": "table",
          "props": { "oidField": "OBJECTID", "layerId": "collateral", "viewportHeight": 260,
            "fieldAliases": {
              "loan_id": "Position", "product": "Product", "exposure_usd": "Exposure (USD)",
              "ltv": "LTV %", "county": "County", "tract": "Tract (GEOID)",
              "flood_state": "Flood — coverage state", "flood_class": "Flood — published class",
              "quake_state": "Quake — coverage state", "quake_class": "Quake — published class",
              "fire_state": "Wildfire — coverage state", "fire_class": "Wildfire — published class",
              "generated": "Record origin" } },
          "dataSource": { "layerId": "collateral" } } }
    ]}
  }],
  "connections": [ /* §2.6 */ ]
}
```

**Two props this layout cannot carry.** `carto` and `chart` need an `onQuery` / `onQueryData` function, and
static JSON cannot hold a function. They are passed through `StrataApp.context`, which is spread onto every
widget — see §5.7. Without them the rail renders a *"no data source"* note, which is a silent, plausible
failure: the board looks built and says nothing.

### 2.6 Connections

Floor is three. **Nine ship**, every one of them verified against a widget that actually emits its
trigger, and they reach every widget on the board.

**One `filter` connection per emitter, not one per consumer.** The `filter` action writes a
`definitionExpression` on the **layer** through the store — its `to` is not what it acts on. So a single
`{to:"map", action:"filter", options:{layerId:"collateral"}}` re-scopes the map, the table, both `carto`
panels, all three `chart` bars and both `kpi` cards at once, because they all resolve to the same
`DataSource`. Adding a second connection targeting the table would write the identical clause twice and
emit a duplicate `filterChange` (§2.9 G7).

| # | from | trigger | to | action | options | User-visible behaviour |
|---|---|---|---|---|---|---|
| 1 | `rail-state` | `categorySelect` | `map` | `filter` | `{layerId:"collateral"}` | **The signature loop.** Click *NOT SPOKEN TO* on the quake row and the map keeps only the collateral no seismic map speaks to — re-queried in place via `setDefinition`, no remount. Click it again to clear. |
| 2 | `rail-state` | `categorySelect` | — | `setUrlParam` | `{param:"scope"}` | The reading deep-links; reload restores it. |
| 3 | `rail-class` | `categorySelect` | `map` | `filter` | `{layerId:"collateral"}` | Click a published class (`AE`, `Zone D`, `Very High`, `Unevaluated`) → the whole board shows only collateral carrying it. |
| 4 | `rail-ltv` | `categorySelect` | `map` | `filter` | `{layerId:"collateral"}` | Click an LTV band → the board scopes to it. |
| 5 | `rail-county` | `categorySelect` | `map` | `filter` | `{layerId:"collateral"}` | Click a county → the reporting geography becomes the scope. |
| 6 | `flt` | `filterChange` | `map` | `filter` | `{layerId:"collateral"}` | The **compound** scope (`ltv > 80 AND product = 'Home purchase'`) — the only surface that stacks clauses today (§2.9 G1). |
| 7 | `flt` | `filterChange` | — | `setUrlParam` | `{param:"where"}` | Compound scope deep-links too. |
| 8 | `tbl` | `rowSelect` | `map` | `zoomTo` | `{layerId:"collateral"}` | A row **adopts** its position: the map flies to that record and opens its popup. A second click **releases** it — empty `oids`, selection cleared, popup closed. |
| 9 | `tbl` | `rowSelect` | `map` | `flash` | `{layerId:"collateral"}` | …and it flashes on arrival. |

**Why there is no `map → …` row.** The `map` widget is a bus **sink**, not a source: it subscribes to
`featureSelect`/`rowSelect`/`flash` and emits nothing (§2.9 G6). Every wire in the table above therefore
starts at a widget that genuinely emits — `table → rowSelect`, `chart`/`carto` → `categorySelect`,
`filter` → `filterChange`. That is the whole shipped emitter roster, and this design uses all of it.

Plus two behaviours that need **no** connection and must not be re-wired by hand: `kpi-total`, `kpi-n`,
both `carto` panels, the three `chart` bars and the `table` all share
`dataSource.layerId: "collateral"`, so they resolve to one `DataSource` and recompute on every filter; and
the map's **interactive legend** writes a real `definitionExpression` on the *hazard* layer through the
store — a different layer from the register, which is why a hazard-class isolation and a collateral scope
genuinely coexist.

### 2.7 `ThemeSpec`, with measured contrast

Structured theme (`@strata/theme`), `mode: "light"` — the output goes into disclosure packs and board
decks, which are read on paper and on projectors. A `theme-switch` is offered; **both modes are
measured**, because a reader who flips to dark must not lose a state.

```jsonc
"theme": {
  "mode": "light",
  "colors": {
    "primary":   "#0B5FA5",   "secondary": "#4A5462",
    "success":   "#1F5A4C",   "info":      "#0B5FA5",
    "warning":   "#7A5100",   "danger":    "#9B1C1C",
    "light":     "#F4F6F8",   "dark":      "#10151B"
  },
  "fonts": { "scale": "default", "family": "Inter, system-ui, sans-serif" },
  /* The basemap pair, PINNED — the catalog's faint-shading pair, declared here
     rather than left to the default (osm / osm-dark). See "The basemap follows the
     theme" below for why. Both are keyless, commercial-ok and OSM-derived. */
  "basemap": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" },
  "variables": {
    "--strata-radius-md": "8px",
    "--strata-elevation-2": "0 6px 18px rgba(16,21,27,.14)",
    "--strata-motion-base": "180ms",
    /* data colours — IDENTICAL in both modes, never derived from a role */
    "--fs-state-inzone":  "#C0392B",
    "--fs-state-low":     "#2C8C77",
    "--fs-state-silent":  "#AE7207",
    "--fs-state-norecord":"#767E8C",
    "--fs-peril-flood":   "#2A6CB5",
    "--fs-peril-quake":   "#8258AD",
    "--fs-peril-fire":    "#BF5A1E"
  }
}
```

**Character, in two sentences.** Quiet institutional light — near-white ground, one navy accent, generous
tabular figures — so the only loud thing on the screen is the ochre bar that says nobody has looked. It
should read as a supervisor's working paper, not as an alarm console.

**Measured contrast (WCAG 2.x, computed — not eyeballed).** Informational **text** states, against the page
ground (`#FFFFFF` light / `#10151B` dark) and against the panel surface (`#F4F6F8` / `#182029`):

| Token | Light hex | vs bg | vs surface | Dark hex | vs bg | vs surface |
|---|---|---:|---:|---|---:|---:|
| body text | `#111827` | 17.74:1 | 16.37:1 | `#E8EDF2` | 15.57:1 | 13.96:1 |
| secondary text | `#4A5462` | 7.68:1 | 7.09:1 | `#A8B3C0` | 8.62:1 | 7.73:1 |
| primary / links | `#0B5FA5` | 6.57:1 | 6.07:1 | `#67B0EE` | 7.88:1 | 7.06:1 |
| state — *in a mapped zone* | `#8C1D13` | 9.13:1 | 8.43:1 | `#FF9B8F` | 9.03:1 | 8.09:1 |
| state — *analysed, found low* | `#1F5A4C` | 8.00:1 | 7.38:1 | `#6FD3B8` | 10.20:1 | 9.15:1 |
| state — *not spoken to* | `#7A5100` | 6.99:1 | 6.45:1 | `#F2C14E` | 10.93:1 | 9.80:1 |
| danger | `#9B1C1C` | 8.15:1 | 7.52:1 | `#FF8B8B` | 8.14:1 | 7.29:1 |
| peril — flood | `#12507F` | 8.47:1 | 7.82:1 | `#7FC0F0` | 9.34:1 | 8.38:1 |
| peril — quake | `#5B3A80` | 8.89:1 | 8.21:1 | `#C4A6E8` | 8.70:1 | 7.80:1 |
| peril — wildfire | `#8A3A0B` | 7.80:1 | 7.20:1 | `#F0A472` | 8.96:1 | 8.03:1 |

**Worst informational text state: 6.07:1** — every one clears 4.5:1 in both modes.

Data **fills** (map marks, chart bars, legend swatches) are the same hex in both modes, so each was chosen
to clear the 3:1 non-text floor against *both* grounds — the constraint that rules out the obvious deep red:

| Fill | Hex | vs light bg | vs dark bg | white text on the fill |
|---|---|---:|---:|---:|
| in a mapped hazard zone | `#C0392B` | 5.44:1 | 3.37:1 | 5.44:1 |
| analysed, found low | `#2C8C77` | 4.10:1 | 4.48:1 | 4.10:1 |
| **not spoken to** | `#AE7207` | 4.03:1 | 4.55:1 | 4.03:1 |
| no record | `#767E8C` | 4.09:1 | 4.48:1 | 4.09:1 |
| flood underlay | `#2A6CB5` | 5.37:1 | 3.42:1 | — |
| quake underlay | `#8258AD` | 5.32:1 | 3.45:1 | — |
| wildfire underlay | `#BF5A1E` | 4.47:1 | 4.10:1 | — |

**One hue, two tokens** wherever a colour must serve as both a fill and as text — `#AE7207` fills the bar,
`#7A5100`/`#F2C14E` writes the word. Polygon fills carry alpha 40/255 so overlapping hazard layers stay
readable, and every point mark takes a 0.75 pt casing in the surface colour so it survives on a busy
basemap. **The *not spoken to* class is never red.** It is not a bad answer; it is an absent one, and
colouring absence as danger is the same mistake the app exists to fix.

**The basemap follows the theme.** A theme is not only CSS when there is a map on the page: a light UI
sitting on a dark basemap is the one mismatch every reader notices. So switching light↔dark swaps the
basemap to its pair. Three rules keep that honest, and this app obeys all three:

1. **The authored basemap wins on mount.** The swap fires on a *change* of mode, never on first paint.
   The authored mode is `theme.mode` — `light` here, chosen for paper and projectors — and the operating
   system's `prefers-color-scheme` is consulted **only** if `mode` is `"auto"`, which this app's is not.
   The precedence at load is: an explicitly passed mode (the harnesses) → the authored `theme.mode` →
   `prefers-color-scheme`. A dark-mode desk therefore does not overrule the app's own declared design,
   and the first paint always draws the authored basemap.
2. **An explicit pick outranks the theme.** Once the reader chooses a basemap in the drawer, the theme
   stops choosing: the pick survives every subsequent toggle, and the drawer ticks exactly that one row.
   Choosing *Follow the theme* again hands the choice back.
3. **The swap is transient.** It is a way of *looking* at the map, not a property of it, so it reaches
   neither the undo history nor any saved or exported spec.

**The pinned pair, by id.** `light → vt-gray` · `dark → vt-gray-dark` (OSM Gray / OSM Gray Dark, the
keyless VersaTiles GL styles the shared catalog pairs with each other, tagged `commercial-ok`). This is the
catalog's **faint-shading pair**, chosen over the default OpenStreetMap / OpenStreetMap Dark because the
map's content is faint: alpha-40 hazard washes under red / ochre / teal position circles. On the busy OSM
ground the red and orange road casings read as *in a mapped hazard zone* positions and the landuse colours
swallow the washes; on the gray ground both read. A GL style document that never arrives trips the map
controls' GL fallback (`@strata/map-controls` 1.0.3: onto the raster `osm` / `osm-dark` pair, the app's measured 20 s
deadline, the swap reported in the notice bar), so a locked-down desk still gets every operational layer and figure. The retired
ids (`carto-positron`, `carto-dark`, the OpenFreeMap ids) still resolve through the catalog's aliases;
OpenFreeMap itself is no longer offered. The `theme-switch`'s `initial` is set to
`"light"`, matching `theme.mode`, so the switch and the app agree at load and the first toggle is a
genuine change of mode rather than a correction.

**What an export carries.** The exported map spec's `baseMap` is the **authored** basemap
(`vt-gray`, an ESRI `VectorTileLayer` + `styleUrl`), or the reader's **explicit pick** if they made one. Never the theme pairing. A
reading exported in dark mode is byte-identical to the same reading exported in light — a spec that
serialised the pairing would hand two readers of the same map two different maps.

**Arabic / RTL.** `lang-switch` ships `en` + `ar`. In RTL the rail's `dock` mirrors to `right`, the map
control cluster mirrors with it (to the top-left — the standard controls mirror themselves; the app adds
no RTL rules of its own for them), and the three state labels are translated but the **published class codes
are not** (`AE`, `Zone D`, `Very High`) — a zone code is an identifier, and translating it would break the
one thing a reader can check against the source.

### 2.8 Capability sweep

Every major capability of the platform: where this design uses it, or the reason it deliberately does not.

| Capability | Used here? |
|---|---|
| `map` | ✅ the hero, with the standard map controls (zoom in · zoom out · home | layers · basemap · legend · full screen) top-right; the Layers / Basemap drawers are resizable (260–520 px, pointer and arrow keys). `Esc` closes one thing at a time: an open popup first, then the open drawer, then the app's own steps (legend filter → selection → scope). Bus **sink** only — it receives selection and flash, and emits nothing (§2.9 G6) |
| `legend` (interactive) | ✅ filters the hazard underlay — click hides, shift-click isolates, `Esc` clears, counts keep `n of N` |
| `layer-panel` | ✅ via the map's own layer drawer; no second docked copy — the rail is for the portfolio, not the layer list |
| `basemap` | ✅ via the map's basemap drawer — the shared keyless catalog (OpenStreetMap first; Esri and CARTO entries are tagged non-commercial); the theme pair is OSM Gray / OSM Gray Dark |
| `measure` | ❌ **deliberately not.** Measuring a distance to a hazard edge is the single-address product's device (§2.3.3) and would invite a per-property reading |
| `draw` / `sketchComplete` → `selectByGeometry` | ❌ **deliberately not.** A sketched footprint is the triage/investigation gesture; here the population is defined by a *published classification*, which is the whole argument |
| `status-bar` | ✅ bottom-right coordinate · zoom · scale · CRS |
| `bookmarks` | ❌ not used — the reading is defined by scope, not viewpoint, and scope already deep-links (#3, #11) |
| `near-me` | ❌ barred: proximity search is the nearby-finder device and implies a ring this app may not draw |
| `add-data` | ❌ not exposed — the layer set is the disclosure's evidence base and must not be user-mutable mid-reading |
| `elevation` | ❌ irrelevant to the question |
| `table` | ✅ the positions in scope, adopt/release on row click, CSV + GeoJSON export |
| `chart` | ✅ three bar charts (published class · LTV band · county) |
| `carto` | ✅ **the signature widget** — coverage state per peril, and the worst-state triple over the map |
| `filter` | ✅ the Scope builder — the only compound-`WHERE` surface (§2.9) |
| `query` | ❌ not used: it publishes an output others consume, which would fork the app into two populations. Exactly one population is selected at a time |
| `date-filter` | ❌ no time dimension. The register carries a `valuation_date` but the app is present-tense by design (§2.3.2) |
| `feature-info` | ❌ not docked — identify opens the layer's `popupInfo` on the map, which keeps the verdict-free wording in one place |
| `data-actions` | ✅ quick actions on a selection (zoom · table · export · clear) |
| `kpi` | ✅ ×2 — exposure in scope and positions in scope, both live via `stat` + a shared source |
| `gauge` | ❌ a dial implies a target; this app has no appetite line (§2.3.4) |
| `sparkline` | ❌ no trend: one published vintage, no series |
| `stacked-bar` | ❌ **considered and rejected** — its `series` is a static prop and cannot recompute on filter, so it would show a stale triple. The live triple is a `carto` category widget instead |
| `share` | ✅ header — deep link + embed snippet |
| `print` | ✅ header — the PDF/PNG of the current reading |
| `theme-switch` | ✅ offered; both modes measured (§2.7) |
| `lang-switch` | ✅ EN + AR/RTL |
| `page-nav` | ❌ single page. A second page would be a second product |
| `text` / `card` / `divider` / `list` | ✅ header, notice bar, layer-provenance list |
| `image` / `video` / `embed` | ❌ no media in the argument |
| `button` / `menu` | ❌ **cannot be wired today** — `buttonClick` has no shipped emitter (§7 gap G3), so no control is built on one |
| `controller` / `window` | ❌ floating tool cards are the launchpad silhouette; this app is a board |
| `swipe` | ❌ **barred** — the swipe divider is the scenario product's device (§2.3.2) |
| `search` / `directions` | ❌ **barred** — an address box crosses into the single-address product in one keystroke (§2.3.3); routing would also breach the on-prem boundary |
| `weighted-overlay` | ❌ barred: a weighted composite is a score, and scoring is the severity product's job |
| `analysis` (`@strata/processing`) | ⚠ **build-time only.** `pointsWithin` computes each position's three published classes when the register is generated (§5); the app itself runs no Turf at runtime, so the figures are reproducible and identical for every reader. No `buffer` — this app draws no ring |
| Layout: `row`/`column`/`card`/`flow-row`/`section`/`panel` | ✅ all used |
| Layout: `splitter` | ❌ the rail is subordinate to the map, so `panel` (dockable, collapsible) is the right node |
| Layout: `views` (tabs/slides, `mapState`) | ❌ tabs would hide half the board; the board's argument is that the perils are read together |
| Layout: `grid` / `accordion` | ❌ not needed at this widget count |
| `responsive` overrides | ✅ the body row collapses to a column; the rail docks `top` |
| Panel resize | ✅ rail 360 px opening, 280–560 clamp, pointer **and** arrow keys. No `resizable:false` anywhere |
| App-shell `header` / `footer` / `splash` | ✅ header + splash. No footer — the notice bar already carries what a footer would |
| Animation (`animate`, `stagger`, `autoPlay`) | ⚠ one `fade` on the rail, 180 ms. No `autoPlay`: a self-advancing disclosure figure is indefensible |
| DataSource linking (`layerId` / `sourceId`) | ✅ six widgets share one source and link with no wiring |
| DataSource `fromWidget` outputs | ❌ see `query` |
| `RestDataSource` / `FileDataSource` / `StreamDataSource` | ❌ **`Stream` barred by the boundary** (refresh, not streaming). `File`/`Rest` unnecessary: everything is an operational layer |
| `refreshIntervalSeconds` / `timer → refresh` | ⚠ declared at 86 400 s on the hazard layers — honest for a publication cycle measured in months. `timer` has no shipped mount in `<StrataApp>` (§7 gap G4), so the layer-level interval is the mechanism |
| Arcade (`valueExpression`) | ✅ the map's `uniqueValue` renderer classes on `state_worst`; the same expression is used for row tinting so the map and the table cannot disagree |
| `@strata/export` (PDF · CSV · GeoJSON) | ✅ `print` for the composed PDF; the `table` exports CSV/GeoJSON. Every export carries the vintage line and the *generated register* label |
| Atlas / feature report | ❌ an atlas is a per-feature product; this app has no per-feature verdict |
| Plugins: search · routing/isochrones · time slider | ❌ all three barred — address search (§2.3.3), drive-time (boundary), time/futures (§2.3.2) |
| Editing (`@strata/feature-arcgis` `applyEdits`) | ❌ **barred by the boundary.** No writable authenticated ESRI backend is named; the app is read-only end to end |
| i18n EN + AR/RTL | ✅ §2.7 |
| Structured theme (roles · type scale · motion · states) | ✅ §2.7 |

### 2.9 What the template cannot do today — kept, stubbed, recorded

The `chart-board` silhouette is built in full. **Eight behaviours it or the house defaults assume are not
shippable against the current core**, and every one was found by reading the code rather than by assuming
— three of them are cases where a *documented* pattern does not match the shipped implementation, which is
the expensive kind, because it produces an app that looks wired and is not. Nothing below is faked: the
silhouette keeps its shape, the gaps are labelled on screen, and §7 hands them up to the trap catalogue.

**G1 — filters do not stack across widgets.** The `filter` action derives a single clause from its trigger
and writes it with `store.setDefinition`, replacing whatever was there; `CartoPanel` holds exactly one
active filter and toggles it off on a second click. So the template's *"filters stack into a chip row"* is
today *"one published classification at a time"*. What ships instead:
- one-click scoping from any rail chart, the triple, or the legend — the signature loop, unaffected;
- **two scopes genuinely coexist** because the legend filters the *hazard* layer while the rail filters the
  *collateral* layer;
- the **Scope builder** (`filter` widget) produces a real compound `WHERE` with nested AND/OR and is the
  surface for `ltv > 80 AND product = 'Home purchase'`;
- the chip row region is a labelled **`placeholder`** that says so on screen. It is not decorated to look
  finished.

**G2 — a `histogram` chart cannot cross-filter a numeric field.** Bin labels are range strings
(`"60–80"`), and `categorySelect` derives `ltv = '60–80'`, which no service will match. So the LTV chart is
a **`bar` chart over a pre-computed `ltv_band` string field** on the register (`≤60` · `60–80` · `80–90` ·
`>90`), which produces valid SQL and reads identically. The same applies to `exposure_band`.

**G3 — no shipped widget emits `buttonClick`, `viewChange` or `sketchComplete`**, so no control in this app
is built on one. **G4 — `<StrataApp>` does not mount a `TimerSource` from a `timer` connection**, so
freshness is expressed as `refreshIntervalSeconds` on the layer.

**G5 — non-solid ESRI fill styles degrade to solid.** The style compiler warns and renders
`esriSFSBackwardDiagonal` as a solid fill. The *not spoken to* underlay therefore cannot be a hatch, which
is the conventional cartographic mark for "no data". It is carried by colour and by an explicit legend
label instead — and the legend label is written as a sentence (*"no analysis conducted"*), not as a
swatch caption, precisely because the pattern is unavailable.

**G6 — the `map` widget is a bus sink, not a source.** `storeBinding` subscribes to `featureSelect`,
`rowSelect` and `flash`; `StrataMap` reports viewport changes through an `onViewChange` **prop**, not onto
the bus, and nothing anywhere subscribes to `extentChange` outside the action package itself. So
`map → extentChange → showStatistics` and `map → featureSelect → viewInTable` **do not fire**, even though
the first is a documented canonical pattern. Consequences, both taken honestly:
- **The exposure figures follow the scope, not the viewport.** For this product that is the better
  behaviour anyway (§2.2) — but it is a constraint, not a preference, and the recipe says so.
- **The master–detail loop is table-mastered, not bidirectional.** A table row drives the map; a map click
  opens that position's `popupInfo` (identify, which runs through the store, not the bus) but does not
  scroll the table. The house rule is *bidirectional or not at all*; this is the "not at all" side, and the
  map-side affordance is the popup rather than a false pointer into the table.

**G7 — the `filter` action is layer-scoped, so `to` is decorative and per-consumer duplicates double-write.**
`targetLayer` reads `options.layerId` (falling back to the trigger payload) and calls
`store.setDefinition(layerId, where)`; the connection's `to` is never consulted. The documented canonical
pattern authors one `filter` connection per consumer widget — which writes the same clause twice and emits
two `filterChange` events. This app authors **one per emitter** (§2.6).


---

## 3. Data sources

**Market: US-California.** Every source below is California-operated or US-federal, keyless, CORS-reachable
and — the binding test for this category — **holdable inside a bank's perimeter**, with the bulk path
recorded in §4. A source that can only be answered by a live call out of the network disqualifies itself
here regardless of its quality, and one did (§3.3).

*Traps are numbered `T1`…`T25` and are proved by literal output in §4.*

### 3.1 The hazard substrate — real, and never synthesized

| Role | Authority | URL | Fields used | Vintage | The trap |
|---|---|---|---|---|---|
| **Flood — the mapped panel and its class**. Supplies *in a mapped hazard zone* (`SFHA_TF='T'`), *analysed, found low* (`FLD_ZONE='X'`), and — by a point falling in no polygon — *outside every published panel* | Cal OES, republishing the FEMA NFHL `S_FLD_HAZ_AR` schema | `services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/FEMA_Flood_Hazard_Areas/FeatureServer/3` | `FLD_ZONE` · `SFHA_TF` · `ZONE_SUBTY` · `DFIRM_ID` · `STUDY_TYP` | per DFIRM panel; **66 distinct `DFIRM_ID`** and no publication-date column | **T1** the layer id is `/3`, never `/0`. **T2** `FLD_ZONE='X'` is two different answers — `ZONE_SUBTY` separates *0.2 % annual chance* (59,110) from *Area of Minimal Flood Hazard* (6,257); do not merge them. **T3** the layer's own SR is **3310**, not 102100 |
| **Flood — the published confession.** `Zone D` is the only class in open California data that means *"possible but undetermined flood hazards, as no analysis of flood hazards has been conducted"* | CA GIO (CA Dept. of Technology), carrying DWR + FEMA + USACE content | `services.gis.ca.gov/arcgis/rest/services/InlandWaters/Flood_Risk_State/MapServer/0` with `definitionExpression: FLD_ZONE='D' AND Group_='FEMA Effective'` | `FLD_ZONE` · `Group_` · `County` | **none published on the layer** | **T4** `/0`, `/1`, `/2` are three renderer views of one 48,951-row table — `definitionExpression` is `null` on all three, so the "200-Year Floodplains" sublayer returns all 48,951 rows. **T5** `Group_` mixes *FEMA Effective* (34,194) with *FEMA Preliminary* (9,113), which is **not adopted and not regulatory** — filter it or quote 9,113 non-regulatory polygons as regulatory. **T6** `FLD_ZONE` carries a blank-string category `' '` that `IS NOT NULL` does not catch, plus the non-NFHL codes `100-IC`, `500-IC`, `X PROTECTED BY LEVEE` |
| **Earthquake — the regulatory zone.** The Seismic Hazards Mapping Act zone in which a site-specific investigation is required before a permit issues | California Geological Survey (PRC §2690 et seq.) | `services.gis.ca.gov/arcgis/rest/services/GeoscientificInformation/Liquefaction/MapServer/0` | *(geometry only)* | the CGS quadrangle programme; **no adoption date on the layer** | **T7** the layer carries **no attributes at all** — `Id` is a placeholder integer. Inside/outside is the only question it can answer. **T8** its extent is **Bay Area + Southern California only**; Sacramento is outside it, so "not in the zone" is not a statewide answer |
| **Earthquake — the published silence.** California has drawn a polygon around what it has *not* looked at and served it as a feature layer | California Geological Survey | `…/GeoscientificInformation/Liquefaction/MapServer/4` (*Unevaluated Areas*) | `MAPNAME_1` (quadrangle name) | the same programme, complement side | **T9** the OID is **`OBJECTID_1`**, and a decoy `OBJECTID` of type **Double** sits beside it. Joining on `OBJECTID` highlights the wrong polygon, silently. **T10** `/1` and `/5` are scale-break group layers that return HTTP 400 on `/query`; `/2` duplicates `/0` |
| **Earthquake — surface fault rupture** (context lane, not part of the triple) | California Geological Survey (Alquist-Priolo Act, PRC §2621) | `…/GeoscientificInformation/Fault_Lines/MapServer/4` | `FAULT_ZONE` · `Zone_Name` | 1972 Act, zones issued per quadrangle | **T11** the fields are `FAULT_ZONE` and `Zone_Name`, not `ZONE`/`NAME`; a wrong field name returns a **generic 400 with an empty `details` array**, indistinguishable from a server fault. The layer *name* has trailing whitespace |
| **Wildfire — State Responsibility Area** | CAL FIRE (PRC §4201-4204) | `services1.arcgis.com/jUJYIo9tSA7EHvfZ/arcgis/rest/services/FHSZSRA_23_3/FeatureServer/0` | `FHSZ` · `FHSZ_Description` · `SRA` | **stated in the layer**: *"map dated September 29, 2023, as adopted on January 31, 2024 and implemented on April 1, 2024"* | no trap of its own — but it is only half the statewide picture, and the other half has a class it does not (**T13**) |
| **Wildfire — Local Responsibility Area** | CAL FIRE | `services1.arcgis.com/jUJYIo9tSA7EHvfZ/arcgis/rest/services/FHSALRA25_v1_All/FeatureServer/0` | `FHSZ_Description` · `SRA` | **stated in the layer**: *"map dated March 24, 2025"* | **T13** a **fourth class, `NonWildland`** (1,954 polygons) that the SRA layer does not have — a renderer built on the SRA scheme drops or miscolours it, and `NonWildland` is a *mapped determination of no wildland hazard*, not "outside the layer". **T14** the service URL is misspelled `FHSALRA25` while the layer inside is `FHSZLRA25`; the intuitive URL 404s. **T15** its SR is **3310** |
| **Multi-peril — a separate, labelled lane.** 18 perils on one geometry with one methodology and dollar-denominated annualized loss. **Never blended into the three-state triple** | FEMA (`FEMA_NationalRiskIndex` AGOL account) | `services.arcgis.com/XG15cJAlne2vxtgt/arcgis/rest/services/National_Risk_Index_Census_Tracts/FeatureServer/0` | `TRACTFIPS` · `BUILDVALUE` · `POPULATION` · `IFLD_*` · `ERQK_*` · `WFIR_*` · `RISK_RATNG` | item modified **2025-12-18**; `POPULATION` is 2020 Census | **T20** the riverine-flood prefix is **`IFLD`**, not the documented `RFLD` — `RFLD_RISKS` returns *Invalid field*. **T21** `WFIR_RISKR='No Rating'` on **3,984 of 9,106 CA tracts (33.9 % of building value)** with `WFIR_EXPB=0`; California gets **zero** `'Not Applicable'` and **zero** `'Insufficient Data'` for wildfire, so "the hazard cannot occur here" and "we have no data" wear one label. **T22** `CFLD_*` is null on 2,531 tracts — null, not zero — and `returnDistinctValues` is silently capped at `maxRecordCount` (2,000) |
| **Reporting geography — counties** | US Census Bureau, TIGERweb | `tigerweb.geo.census.gov/arcgis/rest/services/TIGERweb/tigerWMS_ACS2022/MapServer/78` | `GEOID` · `BASENAME` | **stated in the layer**: *"January 1, 2022 vintage"* | **T24** the OPTIONS preflight returns 200 **with no `Access-Control-Allow-Origin` header**, so a preflighted request fails while a simple GET succeeds — send no custom headers |
| **Reporting geography — tracts** (the join key and the register's placement frame) | US Census Bureau, TIGERweb | `…/tigerWMS_ACS2022/MapServer/6` | `GEOID` · `INTPTLAT` · `INTPTLON` · `BASENAME` | *"January 1, 2022 vintage"* | **T23** four published "California census tract" registers give four different counts (TIGERweb 9,129 · Cal OES 9,107 · FEMA NRI 9,106). NRI is a strict subset of TIGERweb: 23 missing, of which **22 are water tracts** — joining *from* TIGERweb yields 23 rows with no risk record, and painting them as zero risk paints the Farallones hazard-free |
| **Earthquake-induced landslide — the statutory twin of liquefaction** | California Geological Survey | **none — absent from the open catalogue** | — | — | **T12** the Seismic Hazards Mapping Act creates **two** Zones of Required Investigation; only liquefaction and the 38-polygon *overlap* of the two are served. **This lane renders empty with its citation and is never filled from a susceptibility model** (a susceptibility raster and a landslide inventory both exist and neither is a regulatory zone) |

> **Upstream change, 2026-10-13.** `tigerWMS_ACS2022/MapServer/6` now answers **8,057** CA tracts, the 2010 geography,
> under its "January 1, 2022 vintage" label. The shipped register keys on NRI's tract GEOIDs and is unaffected. The live suite's T23
> reads the 2020 tract register from `tigerWMS_Census2020/MapServer/6` (9,129) and asserts the ACS2022 regression separately (T23a).

### 3.2 The proprietary lane — generated, seeded, labelled

The loan book and collateral register are proprietary and confidential and are never public data. The
template therefore ships a **generated** register. It is not a guess dressed as data; it is constructed
from published figures, and every screen and every export says so.

**`collateral` — 20,000 positions, GeoJSON, EPSG:4326, RNG seed `20260816`.**

| Attribute | How it is derived | Published anchor |
|---|---|---|
| product mix | drawn from the published 2023 California origination mix | Home purchase 245,316 · Cash-out refinancing 61,472 · Home improvement 53,448 · Other purpose 44,024 · Refinancing 29,110 (§4.9) |
| `exposure_usd` | lognormal per product, calibrated so each product's mean equals its published mean | overall **$533,545** mean across 433,370 originations totalling **$231.24 bn** (§4.9) |
| position | uniform-random **inside the tract polygon**, tract chosen with probability ∝ the tract's published building-exposure value; **never snapped to a parcel, an address or a building** | FEMA NRI `BUILDVALUE`, $7.744 tn across 9,106 CA tracts (§4.7) |
| `county`, `tract` | inherited from the tract it was placed in | TIGERweb ACS2022 |
| `*_state`, `*_class` | computed at build time by point-in-polygon against the §3.1 layers — **the same operation §4 runs on published tract points** | the hazard layers themselves |
| `valuation_date` | uniform over calendar 2023, the HMDA reporting year | — |
| **`ltv`, `ltv_band`** | **the one attribute with no published anchor** — drawn from a declared distribution centred on the 80 % conforming convention. It is aliased **"LTV % (assumed)"** in the table, the popup and every export | *none — declared as an assumption* |
| `generated` | the literal string `"GENERATED — seed 20260816"`, carried on every row and printed in every popup | — |

**Rules the generator obeys, and the app enforces on screen.**
A generated number is **never** mixed into a figure that is measured: the exposure triple is generated
value classified by **real** published polygons, and the notice bar states exactly that split. Positions
are filtered so they cannot attach to a real feature — no parcel id, no address, no APN, no building
footprint, and the popup carries no per-property verdict. Public hazard data is never synthesized: the
landslide lane (T22) renders **empty with its citation**, and it is not quietly filled from the
susceptibility raster that sits next to it in the same catalogue.

### 3.3 Sources considered and rejected — the finding is part of the product

| Source | Why it is not bound |
|---|---|
| **FEMA NFHL on `hazards.fema.gov`** — the canonical flood layer, and the one the brief points at | **Disqualified twice.** The host resets the TLS handshake before it completes on **8 of 8 attempts** across the session, and the block covers the REST root, the Map Service Center *and* every static `.zip` — so "download it instead" is not an escape. And even if it answered, it is a live external call from inside a bank's perimeter with no bulk path. Cal OES republishes the same `S_FLD_HAZ_AR` schema from a California-operated host (§3.1), and the substitution is stated on screen |
| **FEMA NRI bulk download** (`hazards.fema.gov/nri/.../NRI_Table_CensusTracts.zip`) | Behind the same host block. The **AGOL `Extract` capability on FEMA's own account** is therefore the on-prem path for NRI — and it comes from FEMA rather than a mirror |
| **Esri `USA_Flood_Hazard_Reduced_Set`** — reachable, carries the NFHL schema, `Access-Control-Allow-Origin: *` | Rejected on two grounds. It is a **generalised** national subset, and Living Atlas redistribution terms would have to be cleared before it entered a bank's on-prem stack — an open licence question is not something to hand a bank's InfoSec. Its California extract also carries **no `Zone D` at all**, so it cannot express the one class this app is built around |
| **Census ACS API** (`api.census.gov`) | **Key-gated** — HTTP 302 with an empty body without a key — and a live external call. Disqualified twice over. FEMA NRI's `POPULATION` (2020 Census, on the same geometry as the hazard, keyless, `Extract`-enabled) is used instead |
| **Cal OES `CA_CensusTracts_2023`** — the richest demographic surface in open California | **Licence risk.** All 164 population aliases end in `(Esri)` — Business Analyst enrichment, modelled rather than measured, republished with an **empty `copyrightText`**. Embedding licensed vendor estimates in a bank's on-prem stack and in an external regulatory disclosure is a question to clear, not to assume; and a disclosure figure sourced to a vendor model is harder to defend than one sourced to the decennial census |
| **CGS `MS48` ground-motion ImageServers** (PGA/PGV/SA/MMI at 10 %/50 yr and 2 %/50 yr) | Not bound: they are the **severity axis**, which belongs to a sibling product (§2.3.1). They also cannot answer an area question — `identify` returns a pixel value, there is no `/query` and no polygon |
| **CGS `MS48_AEL_2023`** — annualized earthquake loss in USD per county | Not bound in this release: it is a **county-resolution** figure that cannot be disaggregated to a position, and putting a dollar loss on this screen next to a generated exposure would blur the measured/generated line the whole design rests on. Recorded here because it is the most directly financial layer in the California catalogue and a candidate for a later, clearly separated lane |
| **The superseded CAL FIRE surfaces** — `fhsz24_5` (*"FHSZ FOR REAL ESTATE INSPECTIONS"*), `fhsz24_1`, and the 2007/2011 `Fire_Severity_Zones` service | All three are **still live, still public, and wrong for a 2026 reading** — their LRA halves are the 2007-2011 *recommendation*, superseded across every local jurisdiction by the March 2025 adopted maps. The most plausibly-named one is the worst trap. **T16**: measured against the current surfaces, the choice between them moves **$470.7 bn of published building value** across the High/Very High line (§4.5). They are bound nowhere and named here so nobody re-finds them |
| **A drive-time or isochrone service** | **Barred by the category boundary.** No self-hosted routing engine is named in this recipe, so no travel-time claim may appear — and rather than draw a labelled straight-line buffer nobody asked for, this app draws **no proximity ring at all** |

---

## 4. Verify

**Probed 2026-08-16** on a Windows/Git-Bash terminal (`curl 8.18.0`, schannel TLS; Python 3.12 for the
paged and spatial work). Every block below is **literal output**, not a summary. The method is the
seven-step probe — identity · count vs ids · the real page size (ask above `maxRecordCount` and use what
comes back) · field population · value shape · extent in EPSG:4326 · CORS with an `Origin` header — plus
two steps this app needs and a generic probe does not: **vintage and coverage**, and **which return
periods the peril actually publishes**.

`objectIdFieldName` is read from each layer's own `/query` response, never assumed — this recipe binds
services it did not publish, and §4.3 shows exactly why that rule exists.

Traps are numbered **T1 … T24** and are referenced from §3 and §5.

---

### 4.1 Flood — the mapped panel and its class

```
### PROBE  https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/FEMA_Flood_Hazard_Areas/FeatureServer/3
-- 1. IDENTITY -------------------------------------------------
  {"name": "Flood Hazard Areas", "type": "Feature Layer", "objectIdField": "OBJECTID", "geometryType": "esriGeometryPolygon", "maxRecordCount": 2000, "capabilities": "Query", "sr": 3310, "supportsPagination": true}
  fields (20):
    OBJECTID                     OID          OBJECTID
    DFIRM_ID                     String       DFRIM ID
    VERSION_ID                   String       Version ID
    FLD_AR_ID                    String       Flood Area ID
    STUDY_TYP                    String       Study Type
    FLD_ZONE                     String       Flood Zone
    ZONE_SUBTY                   String       Flood Zone Subtype
    SFHA_TF                      String       Special Flood Hazard Area
    STATIC_BFE                   Integer      Static Base Flood Elevation
    V_DATUM                      String       Vertical Datum
    DEPTH                        Integer      Depth
    LEN_UNIT                     String       Length Unit
    VELOCITY                     Double       Velocity
    VEL_UNIT                     String       Velocity Unit
    DUAL_ZONE                    String       Dual Zone
    SOURCE_CIT                   String       Source Citation
    GFID                         String       GFID
    esri_symbology               String       Esri Symbology
    Shape__Area                  Double       Shape__Area
    Shape__Length                Double       Shape__Length
-- 2. COUNT vs IDS ---------------------------------------------
  count : {"count": 70856}
  ids   : objectIdFieldName="OBJECTID" len=70856
-- 3. REAL PAGE SIZE (asked 50000) -----------------------------
  returned=2000  exceededTransferLimit=True
-- 4. FIELD POPULATION -----------------------------------------
  FLD_ZONE                 non-null: {"count": 70856}
  SFHA_TF                  non-null: {"count": 70856}
  ZONE_SUBTY               non-null: {"count": 70856}
  DFIRM_ID                 non-null: {"count": 70856}
-- 5. VALUE SHAPE (grouped counts) -----------------------------
  FLD_ZONE           distinct=8  [('X', 37738), ('AE', 21155), ('A', 7277), ('AO', 2498), ('VE', 1383), ('AH', 778), ('A99', 24), ('V', 3)]
  SFHA_TF            distinct=2  [('F', 37737), ('T', 33119)]
  ZONE_SUBTY         distinct=28 [('0.2 Percent Annual Chance Flood Hazard', 59110), ('Area of Minimal Flood Hazard', 6257), ('Floodway', 2474), ('Area With Reduced Flood Risk Due To Levee', 856), ('1 Percent Depth Less Than 1 Foot', 809), ('1 Percent Future Conditions', 660), ('0.2 Percent Annual Chance Flood Hazard in Coastal Zone', 240), ('Coastal Floodplain', 132), ...]
  DFIRM_ID           distinct=66 [('06027C', 9062), ('06067C', 4097), ('06073C', 4012), ('06037C', 3925), ('06111C', 3193), ('06061C', 2728), ('06013C', 2668), ('06065C', 2639), ...]
-- 6. EXTENT (outSR=4326) --------------------------------------
  {"xmin": -124.50980645527285, "ymin": 32.42255479898717, "xmax": -113.49785968534945, "ymax": 41.98828506137611, "spatialReference": {"wkid": 4326, "latestWkid": 4326}}
-- 7. CORS (Origin: http://localhost:8041) ----------------------
  GET     HTTP 200  Access-Control-Allow-Origin: *
  OPTIONS HTTP 200  Access-Control-Allow-Origin: *
```

> **T1 — the layer id is `/3`, never `/0`.** Cal OES publishes each flood product as a one-layer
> FeatureServer whose single layer keeps the id it had in the source map document: `FEMA_Flood_Hazard_Areas`
> is `/3`, the 100-year floodplain is `/4`, the 500-year is `/5`. `/0` errors on all three, and a builder
> who derives the endpoint from the pattern concludes the layer does not exist.
>
> **T2 — `FLD_ZONE='X'` is two different answers.** 37,738 `X` polygons carry two meanings that
> `ZONE_SUBTY` separates: **`0.2 Percent Annual Chance Flood Hazard`** (59,110 rows across all classes —
> the shaded 500-year fringe) and **`Area of Minimal Flood Hazard`** (6,257). Both are "analysed and found
> low", but they are not the same statement and a legend that merges them loses the 0.2 % band.
>
> **T3 — the layer's own spatial reference is `3310` (California Albers), not `102100`.** `Shape__Area` is
> therefore in Albers m² (usable for area, unlike a Mercator layer's), and every request for map geometry
> must pass `outSR=4326`.

- **This is the surface that makes a three-state flood answer possible**, because it carries `X`. A
  floodplain-only extract (which is what most published "flood zone" services are) has no `X`, so a point
  outside every polygon is indistinguishable between *analysed and found low* and *never mapped*.
- **`DFIRM_ID` has 66 distinct values** and is the coverage key: a point outside every polygon of this layer
  is outside every published DFIRM panel in the extract, which is the honest definition of *not spoken to*
  for flood — and it is why the coverage probe in §4.6 is run against this layer and not a floodplain one.
- **Return periods published:** 1 % (`A`-family, `V`-family) and 0.2 % (`X` with the shaded subtype). No
  200-year (see §4.2), and no other rung.
- **Licence:** Cal OES republication of the FEMA NFHL `S_FLD_HAZ_AR` schema; carry FEMA + Cal OES
  attribution and a no-warranty statement.
- **On-prem:** `capabilities: Query` only — no `Extract`. Page `/query` at 2,000 (36 pages) at ingest.

### 4.2 Flood — the published confession (`Zone D`)

```
### PROBE  https://services.gis.ca.gov/arcgis/rest/services/InlandWaters/Flood_Risk_State/MapServer/0
### where = FLD_ZONE='D'
-- 1. IDENTITY -------------------------------------------------
  {"name": "100-Year Floodplains", "type": "Feature Layer", "objectIdField": null, "geometryType": "esriGeometryPolygon", "maxRecordCount": 1000, "capabilities": "Map,Query,Data", "sr": 102100, "supportsPagination": true}
  fields (8):
    Shape                        Geometry     Shape
    FloodZone                    String       FloodZone
    FLD_ZONE                     String       FLD_ZONE
    County                       String       County
    OBJECTID                     OID          OBJECTID
    Shape_Length                 Double       Shape_Length
    Shape_Area                   Double       Shape_Area
    Group_                       String       Group_
-- 2. COUNT vs IDS ---------------------------------------------
  count : {"count": 1176}
  ids   : objectIdFieldName="OBJECTID" len=1176
-- 3. REAL PAGE SIZE (asked 50000) -----------------------------
  returned=1000  exceededTransferLimit=True
-- 5. VALUE SHAPE (grouped counts) -----------------------------
  Group_             distinct=2  [('FEMA Effective', 1041), ('FEMA Preliminary', 135)]
-- 6. EXTENT (outSR=4326) --------------------------------------
  {"xmin": -124.40970475825499, "ymin": 32.55556962057395, "xmax": -114.13234865266959, "ymax": 42.0087663498697, "spatialReference": {"wkid": 4326, "latestWkid": 4326}}
-- 7. CORS (Origin: http://localhost:8041) ----------------------
  GET     HTTP 200  Access-Control-Allow-Origin: http://localhost:8041
  OPTIONS HTTP 200  Access-Control-Allow-Origin: http://localhost:8041
```

The whole-layer value shape, which is what the traps below are read off:

```
=== Flood_Risk_State/0  groupBy FLD_ZONE (all 48,951 rows) ===
  'AE'                         15158
  'X500'                       15009
  'A'                          8225
  ' '                          5644
  'AO'                         2137
  'D'                          1176
  'AH'                          699
  'VE'                          504
  'X PROTECTED BY LEVEE'        244
  '100-IC'                       82
  'V'                            32
  'A99'                          32
  '500-IC'                        9

=== groupBy FLD_ZONE  WHERE Group_='FEMA Effective' ===
  'X500' 11288 · 'AE' 11264 · 'A' 7274 · 'AO' 1942 · 'D' 1041 · 'AH' 616 · 'VE' 451
  · 'X PROTECTED BY LEVEE' 187 · '100-IC' 82 · 'V' 22 · 'A99' 18 · '500-IC' 9

=== the three sublayers are one table ===
layer 0: {"name": "100-Year Floodplains", "definitionExpression": null}
layer 1: {"name": "200-Year Floodplains", "definitionExpression": null}
layer 2: {"name": "500-Year Floodplains", "definitionExpression": null}
groupBy FloodZone on /0, /1 and /2 — identical on all three:
  {"FloodZone":"100","n":32508} {"FloodZone":"200","n":2} {"FloodZone":"500","n":15265} {"FloodZone":" ","n":1176}

=== Group_ breakdown, all rows ===
  FEMA Effective 34194 · FEMA Preliminary 9113 · DWR Awareness 5565 · USACE Comprehensive Study 75 · Regional Studies 4
```

> **T4 — the return-period sublayers are renderer labels, not filters.** `/0`, `/1` and `/2` are three views
> of **one 48,951-row table**; `definitionExpression` is `null` on all three, so querying `/1` for
> "200-Year Floodplains" returns all 48,951 rows, of which **2** are actually 200-year. The discriminator is
> the `FloodZone` column. **Always filter the column; never trust the sublayer id.** *(And record
> California's own statutory 200-year period — the reason SB 5 exists — as* **absent**: *2 polygons of
> 48,951.)*
>
> **T5 — one table, five provenances, no vintage column.** `Group_` mixes **FEMA Effective (34,194)** with
> **FEMA Preliminary (9,113)**, which is *not adopted and not regulatory*, plus DWR Awareness, USACE and
> Regional Studies. A bank quoting an SFHA determination without `Group_='FEMA Effective'` is quoting 9,113
> non-regulatory polygons as regulatory. There is no effective-date column anywhere in the layer, which is
> why the notice bar names the *programme* rather than a date for this lane.
>
> **T6 — `FLD_ZONE` carries a blank-string category and three non-NFHL codes.** `' '` is a single space,
> not null, so `IS NOT NULL` returns all 48,951 and hides it; `100-IC`, `500-IC` and
> `X PROTECTED BY LEVEE` are not NFHL zone codes. The blank category is not rare — it is hit at **466 of
> 9,129 tract interior points** in §4.6, all of them from `USACE Comprehensive Study`. Trim and whitelist;
> never drive a legend off distinct values.

- **`Zone D` is 1,176 polygons, 1,041 of them `FEMA Effective`.** Its published definition is *"areas where
  there are possible but undetermined flood hazards, as no analysis of flood hazards has been conducted"* —
  a zone code that means *we do not know*, and which sorts into "not A/AE/V" in every simple `WHERE` clause
  ever written against this data. It is bound here as its own layer, with its own colour and its own legend
  sentence.
- **On-prem:** MapServer, no `Extract`; page `/query` at 1,000 (49 pages), or take the DWR/FEMA source data
  from the CNRA open-data hub (HTTP 200, keyless).

### 4.3 Earthquake — the regulatory zone, and the polygon around what was never looked at

```
### PROBE  https://services.gis.ca.gov/arcgis/rest/services/GeoscientificInformation/Liquefaction/MapServer/0
-- 1. IDENTITY -------------------------------------------------
  {"name": "Liquefaction Zone of Required Investigation ", "type": "Feature Layer", "objectIdField": null, "geometryType": "esriGeometryPolygon", "maxRecordCount": 1000, "capabilities": "Map,Query,Data", "sr": 102100, "supportsPagination": true}
  description: This zone is an official regulatory zone delineating areas within which permits to construct buildings for human occupancy must be conditioned onsite-specific evaluations & mitigation for liquefaction hazard of foundation materials according to state law (Public Resources Code Section 2690 et seq.).
  copyrightText: California Geological Survey
  fields (5):
    Shape                        Geometry     Shape
    Id                           Integer      Id
    OBJECTID                     OID          OBJECTID
    Shape_Length                 Double       Shape_Length
    Shape_Area                   Double       Shape_Area
-- 2. COUNT vs IDS ---------------------------------------------
  count : {"count": 738}
  ids   : objectIdFieldName="OBJECTID" len=738
-- 3. REAL PAGE SIZE (asked 50000) -----------------------------
  returned=738  exceededTransferLimit=None
-- 6. EXTENT (outSR=4326) --------------------------------------
  {"xmin": -122.51298366991878, "ymin": 33.386762099702544, "xmax": -117.12587580743622, "ymax": 37.89828456726748, "spatialReference": {"wkid": 4326, "latestWkid": 4326}}
-- 7. CORS (Origin: http://localhost:8041) ----------------------
  GET     HTTP 200  Access-Control-Allow-Origin: http://localhost:8041
  OPTIONS HTTP 200  Access-Control-Allow-Origin: http://localhost:8041
```

```
### PROBE  https://services.gis.ca.gov/arcgis/rest/services/GeoscientificInformation/Liquefaction/MapServer/4
-- 1. IDENTITY -------------------------------------------------
  {"name": "Unevaluated Areas", "type": "Feature Layer", "objectIdField": null, "geometryType": "esriGeometryPolygon", "maxRecordCount": 1000, "capabilities": "Map,Query,Data", "sr": 102100, "supportsPagination": true}
  fields (14):
    Shape                        Geometry     Shape
    OBJECTID                     Double       OBJECTID
    FID_baq_po                   Double       FID_baq_po
    FID_SHMP_Q                   Double       FID_SHMP_Q
    AREA_12_13                   Double       AREA_12_13
    PERIMETER_                   Double       PERIMETER_
    MAPNAME_1                    String       MAPNAME_1
    LONGITUDE1                   String       LONGITUDE1
    LATITUDE_S                   String       LATITUDE_S
    Shape_Leng                   Double       Shape_Leng
    Shape_Area                   Double       Shape_Area
    ID1                          Double       ID1
    OBJECTID_1                   OID          OBJECTID_1
    Shape_Length                 Double       Shape_Length
-- 2. COUNT vs IDS ---------------------------------------------
  count : {"count": 2806}
  ids   : objectIdFieldName="OBJECTID_1" len=2806
-- 3. REAL PAGE SIZE (asked 50000) -----------------------------
  returned=1000  exceededTransferLimit=True
-- 6. EXTENT (outSR=4326) --------------------------------------
  {"xmin": -124.40960480064318, "ymin": 32.53416176939605, "xmax": -114.13122341076767, "ymax": 42.00952431944735, "spatialReference": {"wkid": 4326, "latestWkid": 4326}}
```

```
=== Liquefaction MapServer sublayers and their counts ===
  /0  Liquefaction Zone of Required Investigation   -> 738
  /1  < 1:24000                                     -> {"error":{"code":400,"message":"Invalid or missing input parameters."}}
  /2  Liquefaction Zone of Required Investigation   -> 738
  /3  Liquefaction And Landslide Overlap Areas      -> 38
  /4  Unevaluated Areas                             -> 2806
  /5                                                -> {"error":{"code":400,"message":"Invalid or missing input parameters."}}
```

> **T7 — the regulatory zone layer carries no attributes at all.** `Id` is a placeholder integer. Inside /
> outside is the only question it can answer: no zone name, no quadrangle, no adoption date. Any per-zone
> label in a design that assumed a name field is unbuildable.
>
> **T8 — the zone is only partly mapped, and its extent proves it.** The zone extent is
> **−122.51 … −117.13, 33.39 … 37.90** — Bay Area and Southern California only. **Sacramento
> (−121.49, 38.58) is outside it.** The companion *Unevaluated Areas* layer is statewide and **3.8× larger
> (2,806 against 738)**. So "not in a liquefaction zone" means *either* "the state evaluated it and cleared
> it" *or* "the state has never looked", and the zone layer alone cannot say which. **A portfolio screen
> must join against `/4` and report unevaluated as its own third state.**
>
> **T9 — the OID is `OBJECTID_1`, and a decoy `OBJECTID` of type Double sits beside it.** `objectIdField` in
> the layer JSON is `null`; the `/query` response reports `OBJECTID_1`. Selecting or joining on `OBJECTID`
> highlights the wrong polygon, **silently** — nothing on screen says the id was wrong. This is the reason
> the directional-OID rule exists, firing on a real layer this recipe binds.
>
> **T10 — `/1` and `/5` are scale-break group layers that return HTTP 400 on `/query`**, and `/2` duplicates
> `/0` at a second scale band. Bind `/0`; do not iterate sublayers blindly.

### 4.4 Earthquake — surface fault rupture, and the lane that is absent

```
### PROBE  https://services.gis.ca.gov/arcgis/rest/services/GeoscientificInformation/Fault_Lines/MapServer/4
-- 1. IDENTITY -------------------------------------------------
  {"name": "Earthquake Fault Zone of Required Investigation  ", "type": "Feature Layer", "objectIdField": null, "geometryType": "esriGeometryPolygon", "maxRecordCount": 1000, "capabilities": "Map,Query,Data", "sr": 102100, "supportsPagination": true}
  description: The Alquist-Priolo Earthquake Fault Zoning Act  was passed in 1972 to mitigate the hazard of surface faulting to structures for human occupancy. This state law was a direct result of the 1971 San Fernando Earthquake...
  copyrightText: California Department of Conservation (http://www.conservation.ca.gov/cgs/rghm/ap/Pages/Index.aspx)
  fields (6):
    OBJECTID                     OID          OBJECTID
    Shape                        Geometry     Shape
    FAULT_ZONE                   String       FAULT_ZONE
    Zone_Name                    String       Zone_Name
    Shape_Length                 Double       Shape_Length
    Shape_Area                   Double       Shape_Area
-- 2. COUNT vs IDS ---------------------------------------------
  count : {"count": 547}
  ids   : objectIdFieldName="OBJECTID" len=547
-- 3. REAL PAGE SIZE (asked 50000) -----------------------------
  returned=547  exceededTransferLimit=None
-- 4. FIELD POPULATION -----------------------------------------
  FAULT_ZONE               non-null: {"count": 547}
  Zone_Name                non-null: {"count": 547}
  ZONE                     non-null: {"error": {"code": 400, "message": "Failed to execute query.", "details": []}}
  NAME                     non-null: {"error": {"code": 400, "message": "Failed to execute query.", "details": []}}
-- 6. EXTENT (outSR=4326) --------------------------------------
  {"xmin": -124.21960128509276, "ymin": 32.66158588866355, "xmax": -115.35615179687774, "ymax": 42.00376668502807, "spatialReference": {"wkid": 4326, "latestWkid": 4326}}
-- 7. CORS (Origin: http://localhost:8041) ----------------------
  GET     HTTP 200  Access-Control-Allow-Origin: http://localhost:8041
  OPTIONS HTTP 200  Access-Control-Allow-Origin: http://localhost:8041
```

> **T11 — the fields are `FAULT_ZONE` and `Zone_Name`, not `ZONE`/`NAME`, and a wrong field name is
> indistinguishable from a server fault.** A guessed field returns a **generic 400 with an empty `details`
> array** — no "invalid field" message. `Zone_Name` is mixed case; `FAULT_ZONE` is upper; the layer *name*
> has trailing whitespace. Read the schema before writing a `WHERE`.

**The earthquake-induced landslide Zone of Required Investigation is absent, and the app renders it empty.**

```
=== CGS_Earthquake_Hazard_Zones folder (gis.conservation.ca.gov) ===
   CGS_Earthquake_Hazard_Zones/SHP_Fault_Traces MapServer     <- the only service in the folder
=== the only landslide geometry served alongside liquefaction ===
   /3  Liquefaction And Landslide Overlap Areas   -> 38 polygons
```

> **T12 — the Seismic Hazards Mapping Act creates *two* Zones of Required Investigation** — liquefaction
> **and earthquake-induced landslide** — and the open catalogue publishes the first and the 38-polygon
> **intersection** of the two, but **not the landslide zone on its own**. The `CGS_Earthquake_Hazard_Zones`
> folder holds exactly one service, and it is fault traces. A landslide *susceptibility* raster and a
> landslide *inventory* both exist nearby; neither is a regulatory zone and neither is a substitute.
> **This lane renders empty with this citation and is never filled from a model.**

### 4.5 Wildfire — two surfaces, two vintages, two class schemes

```
### PROBE  https://services1.arcgis.com/jUJYIo9tSA7EHvfZ/arcgis/rest/services/FHSZSRA_23_3/FeatureServer/0
-- 1. IDENTITY -------------------------------------------------
  {"name": "FHSZSRA_23_3", "type": "Feature Layer", "objectIdField": "OBJECTID", "geometryType": "esriGeometryPolygon", "maxRecordCount": 2000, "capabilities": "Query", "sr": 102100, "supportsPagination": true}
  description: Fire Hazard Severity Zone classes from the map dated September 29, 2023, as adopted on January 31, 2024 and implemented on April 1, 2024
  copyrightText: Datasets from numerous sources were used in the modeling process.
  fields (6):
    OBJECTID  OID · SRA  String · FHSZ  SmallInteger · FHSZ_Description  String · Shape__Area · Shape__Length
-- 2. COUNT vs IDS ---------------------------------------------
  count : {"count": 18423}
  ids   : objectIdFieldName="OBJECTID" len=18423
-- 3. REAL PAGE SIZE (asked 50000) -----------------------------
  returned=2000  exceededTransferLimit=True
-- 4. FIELD POPULATION -----------------------------------------
  FHSZ_Description         non-null: {"count": 18423}
-- 5. VALUE SHAPE (grouped counts) -----------------------------
  FHSZ_Description   distinct=3  [('Very High', 8411), ('High', 5824), ('Moderate', 4188)]
-- 6. EXTENT (outSR=4326) --------------------------------------
  {"xmin": -124.40695555254788, "ymin": 32.55115359848307, "xmax": -116.0027027124435, "ymax": 42.00928506106803, "spatialReference": {"wkid": 4326, "latestWkid": 4326}}
-- 7. CORS (Origin: http://localhost:8041) ----------------------
  GET     HTTP 200  Access-Control-Allow-Origin: *
  OPTIONS HTTP 200  Access-Control-Allow-Origin: *
```

```
### PROBE  https://services1.arcgis.com/jUJYIo9tSA7EHvfZ/arcgis/rest/services/FHSALRA25_v1_All/FeatureServer/0
-- 1. IDENTITY -------------------------------------------------
  {"name": "FHSZLRA25_v1_All", "type": "Feature Layer", "objectIdField": "OBJECTID", "geometryType": "esriGeometryPolygon", "maxRecordCount": 2000, "capabilities": "Query,Extract", "sr": 3310, "supportsPagination": true}
  description: Fire Hazard Severity Zone classes from the map dated March 24, 2025
  copyrightText: Datasets from numerous sources were used in the modeling process.
  fields (6):
    OBJECTID  OID · SRA  String · FHSZ  SmallInteger · FHSZ_Description  String · Shape__Area · Shape__Length
-- 2. COUNT vs IDS ---------------------------------------------
  count : {"count": 9752}
  ids   : objectIdFieldName="OBJECTID" len=9752
-- 3. REAL PAGE SIZE (asked 50000) -----------------------------
  returned=2000  exceededTransferLimit=True
-- 5. VALUE SHAPE (grouped counts) -----------------------------
  FHSZ_Description   distinct=4  [('Moderate', 4741), ('High', 2049), ('NonWildland', 1954), ('Very High', 1008)]
-- 6. EXTENT (outSR=4326) --------------------------------------
  {"xmin": -124.4347373506045, "ymin": 32.42402365900433, "xmax": -113.50799595007382, "ymax": 41.94025069408721, "spatialReference": {"wkid": 4326, "latestWkid": 4326}}
-- 7. CORS (Origin: http://localhost:8041) ----------------------
  GET     HTTP 200  Access-Control-Allow-Origin: *
  OPTIONS HTTP 200  Access-Control-Allow-Origin: *

=== service name resolution ===
FHSALRA25_v1_All     -> [(0, 'FHSZLRA25_v1_All')]
FHSZLRA25_v1_All     -> ERR Invalid URL
```

> **T13 — the LRA layer has a fourth class the SRA layer does not: `NonWildland` (1,954 polygons).** A
> renderer or filter built on the SRA's three-value scheme drops or mis-colours them. `NonWildland` is a
> **mapped determination of no wildland hazard** — not the same as "outside the layer", and collapsing the
> two loses exactly the distinction this app exists to preserve.
>
> **T14 — the service URL is misspelled `FHSALRA25` (FHS-A) while the layer inside is `FHSZLRA25` (FHS-Z).**
> The intuitive URL — and the one the item *title* gives you — returns `Invalid URL`. Only `FHSALRA25_v1_All`
> resolves.
>
> **T15 — the LRA layer's SR is `3310`, the SRA layer's is `102100`.** Two halves of one statewide picture,
> in two projections.

- **The current statewide FHSZ picture is the union of two services** — 18,423 SRA + 9,752 LRA = **28,175
  polygons, two vintages (2023-09-29 and 2025-03-24) and two class schemes.** There is **no single current
  statewide FHSZ layer**, and any app implying there is one is wrong about its own evidence.
- **Vintage is stated in the layer itself**, in exactly the form a supervisor wants — which is why this
  recipe puts it in the notice bar verbatim rather than paraphrasing it.
- **On-prem:** the LRA layer carries `Query,Extract` and can be replicated; the SRA layer is `Query` only
  and is paged at 2,000 (10 pages).

**T16 — three superseded FHSZ surfaces are still live and public, and the choice between vintages moves
more value than any modelling choice in this app.** Measured on the same 9,129 tract interior points,
weighted by published building value, current surfaces against the still-served
`fhsz24_5` ("FHSZ FOR REAL ESTATE INSPECTIONS", whose LRA half is the 2007-2011 *recommendation*):

```
=== VINTAGE SHIFT: superseded fhsz24_5 vs current SRA-2023 ∪ LRA-2025 (tract interior points) ===
  rows=superseded, cols=current
                    Very High         High     Moderate  NonWildland      OUTSIDE
  Very High               738           62           28           74            2
  High                      5          205            3            1            0
  Moderate                  2            1          103            5            0
  NonWildland               0            0            0            0            0
  OUTSIDE                 194          189          297         6955          265

  INTO High/VH from ground the superseded surface never classified :  383 tracts $361.0 bn (4.66%)
  INTO High/VH from a lower class on BOTH surfaces                 :    3 tracts $  4.1 bn (0.05%)
  OUT OF High/VH (both surfaces classify the ground)               :  108 tracts $105.6 bn (1.36%)
  TOTAL value whose wildfire classification changes                :  494 tracts $470.7 bn (6.08%)

  superseded surface silent at 7900 of 9129 tract points (86.5%)
```

> Read honestly: most of the movement *into* High/Very High is ground the superseded surface never
> classified at all (its LRA half is a 15-year-old recommendation), and **$105.6 bn moves *out* of
> High/Very High on ground both surfaces classify** — the change is not one-directional. Either way the
> vintage choice reclassifies **6.1 % of California's published building value**. The named traps: the
> service titled *"FOR REAL ESTATE INSPECTIONS"* looks purpose-built for this exact category and is wrong;
> a second surface is marked deprecated **in its item title only** and serves happily under an undecorated
> URL; and a third, on the state's own GIS host, is the **2007 SRA / 2011 LRA** map. None is bound.

- **Return periods published for wildfire: none.** FHSZ is an ordinal hazard class derived from fuel,
  terrain and weather under PRC §4201-4204. *Very High* carries no annual probability. This is the data
  reason — on top of the product reason in §2.3.1 — that this app ships no return-period control.

### 4.6 **The coverage probe** — the pivotal measurement, run before any KPI design was fixed

This is the probe the whole design turns on, and it is run on **published data only**, before any generated
collateral exists.

**Method.** The sample is **every California census-tract interior point** — the Census-published
`INTPTLAT`/`INTPTLON`, guaranteed to fall inside its own tract, 9,129 of them (§4.8). Each point is
classified against each hazard layer: the flood layers by a **server-side point query**
(`geometryType=esriGeometryPoint&spatialRel=esriSpatialRelIntersects`, one query per point, 9,129 × 2, zero
errors); the seismic and wildfire layers by exact local point-in-polygon against the full polygon sets
pulled by paging (738 · 2,806 · 547 · 18,423 · 9,752 polygons). No geometry was generalised. Each tract is
then weighted by **FEMA's published building-exposure value** for that tract, so the result is a *value*
share, not a *land-area* share.

```
sample = every California census-tract interior point, TIGERweb ACS2022 : 9129
answered by the FEMA_Flood_Hazard_Areas point query                     : 9129
answered by the Flood_Risk_State point query                            : 9129
weighting = FEMA NRI published building value, CA total                 : $7,743,807,739,479

=== FLOOD ===
  IN A MAPPED HAZARD ZONE (SFHA)                         410 tracts  $   381.6 bn    4.9%
  ANALYSED, FOUND LOW (Zone X)                          1392 tracts  $  1119.5 bn   14.5%
  NOT SPOKEN TO - Zone D, no analysis conducted          644 tracts  $   625.2 bn    8.1%
  NOT SPOKEN TO - county has no DFIRM in the extract     255 tracts  $   184.3 bn    2.4%
  NO PUBLISHED FLOOD POLYGON AT THIS POINT              6428 tracts  $  5433.2 bn   70.2%

=== EARTHQUAKE - liquefaction Zone of Required Investigation ===
  IN A MAPPED HAZARD ZONE (liquefaction ZoRI)           1586 tracts  $  1234.8 bn   15.9%
  ANALYSED, OUTSIDE THE ZONE                            2799 tracts  $  2255.1 bn   29.1%
  NOT SPOKEN TO - CGS Unevaluated Area                  4744 tracts  $  4253.9 bn   54.9%

=== WILDFIRE - CAL FIRE FHSZ, SRA 2023-09-29 union LRA 2025-03-24 ===
  IN A MAPPED HAZARD ZONE (High / Very High)            1396 tracts  $  1431.0 bn   18.5%
  ANALYSED, FOUND MODERATE                               431 tracts  $   431.1 bn    5.6%
  ANALYSED, FOUND NON-WILDLAND                          7035 tracts  $  5650.4 bn   73.0%
  NOT SPOKEN TO - outside both FHSZ surfaces             267 tracts  $   231.2 bn    3.0%

=== AT LEAST ONE PERIL NOT SPOKEN TO ===
   5393 tracts  $4791.3 bn  61.9% of published building value
=== ALL THREE PERILS NOT SPOKEN TO ===
    120 tracts  $111.2 bn   1.4% of published building value
```

**The finding, and it is a finding rather than a rounding error.**

- **Earthquake is the headline. 54.9 % of California's published building value — $4.254 tn — sits at a
  point inside a CGS *Unevaluated Area*:** a polygon the State of California has published to say it has
  not evaluated that ground for liquefaction. A two-state model reports every dollar of it as "not in a
  hazard zone."
- **Wildfire is the counter-example, and the design must carry it.** Only 3.0 % of value falls outside both
  FHSZ surfaces. California's wildfire mapping is nearly complete by value — so a design that assumed
  "unmapped" is always the big number would have been wrong about one of its own three perils. The wildfire
  silence is in the **vintage** (§4.5, 6.1 % reclassified) and in the **federal index** (§4.7, 33.9 % of
  value unrated), not in the state's zone coverage.
- **61.9 % of value — $4.79 tn — has at least one of the three perils unanswered by a published map;
  only 1.4 % has all three unanswered.** The exposure is not a rural fringe; it is most of the state,
  peril by peril.

> **T17 — the flood third state is bounded, not exact, and the layer that would make it exact is
> unreachable.** The 70.2 % row says precisely *"no published flood polygon at this point"* — it is **not**
> a claim that no flood map exists there. This extract polygonises the flood hazard areas plus the shaded
> and minimal Zone X areas (37,738 `X` polygons, of which 6,257 are *Area of Minimal Flood Hazard*); it does
> not tile the whole of every DFIRM panel. So 70.2 % is an **upper bound** on flood silence and 14.5 % is a
> **lower bound** on "analysed and found low". The layer that resolves it — FEMA's own `NFHL Availability`
> coverage boundary — is on the host that blocks every request (§4.10), which is itself the finding:
> **from inside a bank's network, California's open flood surfaces can answer "is there a flood polygon
> here?" and cannot answer "is there a map here?"** The app therefore labels this state exactly as measured
> — *"no published flood polygon at this point"* — and never as "unmapped". Zone D (8.1 %) and the two
> counties with no DFIRM at all (2.4 %) are the parts of flood silence that **are** exact, and they are
> reported as their own rows.
>
> **T18 — two California counties have no DFIRM in the published extract, and one of them is the densest
> urban county in the state.** The 66 `DFIRM_ID` values cover 56 of California's 58 counties (plus 8
> panels from Arizona, Nevada and Oregon that cross the state line). **San Francisco (06075)** and
> **Sutter (06101)** are absent — 265 tract points carrying **$193.0 bn, 2.49 % of California's published
> building value**. A county-level coverage check is cheap, exact, and catches what a polygon-level check
> cannot.
>
> **T19 — a tract interior point is a coverage statistic, not a property verdict.** One point represents
> its whole tract, and a tract can straddle a zone boundary; these shares measure **how much published
> mapping speaks to the state's building value**, not what any address is. This is why §5 recomputes the
> classification per position at build time and why §6 checks the two for *agreement in sign and order of
> magnitude* rather than equality.

### 4.7 The multi-peril lane — and where a federal index goes quiet

```
### PROBE  https://services.arcgis.com/XG15cJAlne2vxtgt/arcgis/rest/services/National_Risk_Index_Census_Tracts/FeatureServer/0
### where = STATEABBRV='CA'
-- 1. IDENTITY -------------------------------------------------
  {"name": "NRI_CensusTracts_Prod", "type": "Feature Layer", "objectIdField": "OBJECTID", "geometryType": "esriGeometryPolygon", "maxRecordCount": 2000, "capabilities": "Query,Extract,ChangeTracking", "sr": 102100, "supportsPagination": true}
  fields (469):
    OBJECTID  NRI_ID  STATE  STATEABBRV  STATEFIPS  COUNTY  COUNTYTYPE  COUNTYFIPS  STCOFIPS
    TRACT  TRACTFIPS  POPULATION(2020)  BUILDVALUE  AGRIVALUE  AREA
    RISK_VALUE  RISK_SCORE  RISK_RATNG  RISK_SPCTL  EAL_SCORE  EAL_RATNG  EAL_SPCTL
    EAL_VALT  EAL_VALB  EAL_VALP  EAL_VALPE  ... 443 more (18 peril blocks + SOVI + RESL)
-- 2. COUNT vs IDS ---------------------------------------------
  count : {"count": 9106, "serverGens": {"minServerGen": 187760764, "serverGen": 187760764}}
  ids   : objectIdFieldName="OBJECTID" len=9106
-- 3. REAL PAGE SIZE (asked 50000) -----------------------------
  returned=2000  exceededTransferLimit=True
-- 4. FIELD POPULATION -----------------------------------------
  BUILDVALUE               non-null: {"count": 9106}
  POPULATION               non-null: {"count": 9106}
  WFIR_RISKR               non-null: {"count": 9106}
  IFLD_RISKR               non-null: {"count": 9106}
  ERQK_RISKR               non-null: {"count": 9106}
  RFLD_RISKS               non-null: {"error": {"code": 400, "message": "", "details": ["'Invalid field: RFLD_RISKS' parameter is invalid"]}}
  CFLD_RISKS               non-null: {"count": 6575}
-- 5. VALUE SHAPE (grouped counts) -----------------------------
  WFIR_RISKR   distinct=6  [('No Rating', 3984), ('Very Low', 2008), ('Relatively Low', 1143), ('Relatively Moderate', 888), ('Relatively High', 675), ('Very High', 408)]
  IFLD_RISKR   distinct=6  [('Relatively Moderate', 2761), ('Relatively High', 2715), ('Relatively Low', 1785), ('Very High', 1304), ('Very Low', 540), ('No Rating', 1)]
  ERQK_RISKR   distinct=6  [('Relatively High', 4676), ('Relatively Moderate', 2478), ('Very High', 1540), ('Relatively Low', 398), ('Very Low', 13), ('No Rating', 1)]
  CFLD_RISKR   distinct=7  [('No Rating', 5888), ('Not Applicable', 2531), ('Relatively Low', 319), ('Very Low', 172), ('Relatively Moderate', 118), ('Relatively High', 55), ('Very High', 23)]
-- 6. EXTENT (outSR=4326) --------------------------------------
  {"xmin": -124.40960006831823, "ymin": 32.534335481866314, "xmax": -114.13123394980258, "ymax": 42.009513539002405, "spatialReference": {"wkid": 4326, "latestWkid": 4326}}
-- 7. CORS (Origin: http://localhost:8041) ----------------------
  GET     HTTP 200  Access-Control-Allow-Origin: *
  OPTIONS HTTP 200  Access-Control-Allow-Origin: *
```

```
=== NRI CA statewide totals ===
  CA population (2020 Census)      : 39,501,350
  CA building value                : $7,743,807,739,479
  CA expected annual loss (all 18) : $30,446,966,827
=== per-peril CA expected annual loss ===
  ERQK  $14,853,244,103   IFLD  $11,662,338,119   WFIR  $1,787,365,372   CFLD  $67,271,833

=== what WFIR_RISKR='No Rating' actually carries ===
  No Rating          n=3984   buildvalue=$2,628,314,376,863  pop=16,557,600
  {'TRACTFIPS':'06001400300','WFIR_EALT':0,'WFIR_EALB':0,'WFIR_AFREQ':0,'WFIR_EXPB':0,'BUILDVALUE':1013762989,'POPULATION':5504}
  {'TRACTFIPS':'06001400400','WFIR_EALT':0,'WFIR_EALB':0,'WFIR_AFREQ':0,'WFIR_EXPB':0,'BUILDVALUE': 744891488,'POPULATION':4112}
  {'TRACTFIPS':'06001400500','WFIR_EALT':0,'WFIR_EALB':0,'WFIR_AFREQ':0,'WFIR_EXPB':0,'BUILDVALUE': 558826825,'POPULATION':3644}

=== FEMA NRI wildfire rating  x  CAL FIRE FHSZ class, at tract interior points ===
  NRI WFIR_RISKR             Very High          High      Moderate   NonWildland  OUTSIDE FHSZ
  No Rating                         61            24            26          3857            16
  Very Low                          60            29            51          1845            23
  Relatively Low                    92            65           118           843            25
  Relatively Moderate              188           144           145           362            49
  Relatively High                  310           130            85            99            51
  Very High                        228            65             6            24            85

  NRI "No Rating" AND CAL FIRE High/Very High : 85 tracts, $43.6 bn (0.6% of sampled building value)
```

> **T20 — the riverine-flood peril prefix is `IFLD` ("Inland Flooding"), not the documented `RFLD`.**
> `RFLD_RISKS` returns `{"code": 400, … "'Invalid field: RFLD_RISKS' parameter is invalid"}`. FEMA's own
> technical documentation and CSV distributions use `RFLD`; this published feature layer uses `IFLD`. Any
> code written from the data dictionary 400s on this service. **Read the prefix from the service.**
>
> **T21 — `No Rating` and `Not Applicable` are different labels, and California's wildfire lane uses only
> the ambiguous one.** `WFIR_RISKR='No Rating'` on **3,984 of 9,106 tracts — $2.628 tn, 33.9 % of
> California's building value, 16.56 M people** — every one of them with `WFIR_EXPB = 0` and
> `WFIR_AFREQ = 0`. California has **zero** `Not Applicable` and **zero** `Insufficient Data` rows for
> wildfire, although the vocabulary plainly exists in the same dataset (`CFLD_RISKR` uses
> `Not Applicable` 2,531 times). So *"the hazard cannot occur here"* and *"we have no data"* wear one
> label across a third of the state's value — and on **85 of those tracts ($43.6 bn)** California's own
> fire agency publishes **High** or **Very High**. Two published authorities, one peril, opposite answers.
> **Guard: NRI is a separate, labelled lane in this app and is never blended into the three-state class.**
>
> **T22 — `CFLD_*` is null on 2,531 of 9,106 tracts** — null, not zero, so a `SUM` silently treats them as
> absent and a per-tract average over 9,106 is wrong. And **`returnDistinctValues` is capped at
> `maxRecordCount` (2,000) without saying so**: "2,000 distinct values" from this service means "at least
> 2,000", and the same cap silently truncated a `resultRecordCount=20000` fetch to 2,000 rows during this
> probe — it had to be re-run with paging.

- **This is the only layer that puts all three target perils on one geometry with one methodology and
  dollar-denominated losses** — $28.30 bn of California's $30.45 bn annualized expected loss across 18
  perils is earthquake + inland flooding + wildfire. That makes it the honest **cross-peril comparator**,
  and it is the reason this app needs no return-period axis: the three perils are commensurable in
  annualized dollars and are commensurable in nothing else (§4.11).
- **On-prem:** `capabilities: Query,Extract` — `createReplica` gives the whole layer to the perimeter, from
  FEMA's own account. This matters because the official bulk ZIP is behind the host block (§4.10), so the
  AGOL replica is the **only** viable bulk path for NRI.
- **Licence:** `accessInformation: Federal Emergency Management Agency` — US federal work, public domain,
  with FEMA's terms; attribute the NRI version and the access date.

### 4.8 The reporting geography, and four different "California census tract" counts

```
### PROBE  https://tigerweb.geo.census.gov/arcgis/rest/services/TIGERweb/tigerWMS_ACS2022/MapServer/6
### where = STATE='06'
-- 1. IDENTITY -------------------------------------------------
  {"name": "Census Tracts", "type": "Feature Layer", "objectIdField": null, "geometryType": "esriGeometryPolygon", "maxRecordCount": 100000, "capabilities": "Map,Query,Data", "sr": 102100, "supportsPagination": true}
  description: Census Tracts; January 1, 2022 vintage
  copyrightText: Source: U.S. Census Bureau
  fields (18):
    MTFCC  OID  GEOID  STATE  COUNTY  TRACT  BASENAME  NAME  LSADC  FUNCSTAT
    AREALAND  AREAWATER  STGEOMETRY  CENTLAT  CENTLON  INTPTLAT  INTPTLON  OBJECTID
-- 2. COUNT vs IDS ---------------------------------------------
  count : {"count": 9129}
  ids   : objectIdFieldName="OBJECTID" len=9129
-- 3. REAL PAGE SIZE (asked 50000) -----------------------------
  returned=9129  exceededTransferLimit=None
-- 4. FIELD POPULATION -----------------------------------------
  GEOID / INTPTLAT / INTPTLON     non-null: {"count": 9129} each
-- 6. EXTENT (outSR=4326) --------------------------------------
  {"xmin": -124.482003000119, "ymin": 32.52950800017594, "xmax": -114.1312109996437, "ymax": 42.00950300018286, "spatialReference": {"wkid": 4326, "latestWkid": 4326}}
-- 7. CORS (Origin: http://localhost:8041) ----------------------
  GET     HTTP 200  Access-Control-Allow-Origin: http://localhost:8041
  OPTIONS HTTP 200  Access-Control-Allow-Origin: <none>

### PROBE  .../tigerWMS_ACS2022/MapServer/78   (Counties, where STATE='06')
  {"name": "Counties", "maxRecordCount": 100000, "sr": 102100}
  description: Counties (or statistically equivalent entities); January 1, 2022 vintage
  count : {"count": 58}     ids : objectIdFieldName="OBJECTID" len=58
  GEOID / BASENAME  non-null: {"count": 58} each
```

```
=== tract-register reconciliation, measured ===
FEMA NRI CA tracts   : 9106
TIGERweb CA tracts   : 9129
in TIGERweb NOT in NRI : 23        in NRI NOT in TIGERweb : 0
of the 23, water tracts (tract code 99xxxx) : 22
the 23: 06001990000 06013990000 06015990000 06017990000 06023990100 06037990100 06037990200
        06037990300 06041990100 06045990100 06053990000 06059990100 06061990000 06073990100
        06075980401 06075990100 06075990200 06079990000 06081990100 06083990000 06087990100
        06097990100 06111990100
```

> **T23 — four published "California census tract" registers give four different counts, and the
> difference is structural.** TIGERweb ACS2022 **9,129** · Cal OES `CA_CensusTracts_2023` 9,107 ·
> FEMA NRI **9,106**. Measured: **NRI is a strict subset of TIGERweb** — zero orphans, 23 missing, of which
> **22 are water tracts** and one is a San Francisco special-use tract. Joining **from NRI** is safe;
> joining **from TIGERweb** produces 23 rows with no risk record, and painting those as zero risk paints
> the Farallones and every bay hazard-free. **Pick one tract register per report and say which** — a total
> over 9,129 and a total over 9,106 will not agree, and the difference is invisible unless declared.
>
> **T24 — TIGERweb's OPTIONS preflight returns 200 with no `Access-Control-Allow-Origin` header.** A
> preflighted request therefore fails while a simple GET succeeds. Send no custom headers to this host.
> *(Measured with a full preflight — `Origin` + `Access-Control-Request-Method` + `Access-Control-Request-
> Headers`. The two California GIS hosts, which have been recorded elsewhere as 403 on preflight, answered
> **200 with the Origin echoed** under the same full-preflight test today; a bare `OPTIONS` is not a
> preflight and should not be used to decide this.)*

- **Vintage is explicit in the layer description** — *"January 1, 2022 vintage"* — which is what a
  disclosure needs. TIGERweb serves several vintages as separate services; **bind by layer id with the
  vintage recorded, never by name.**
- **On-prem:** the bulk shapefiles are open and unauthenticated —
  `www2.census.gov/geo/tiger/TIGER2022/TRACT/tl_2022_06_tract.zip` → **HTTP 200, 32,437,845 bytes**;
  `…/COUNTY/tl_2022_us_county.zip` → **HTTP 200, 83,324,165 bytes**.

### 4.9 The published aggregates behind the generated register

```
$ curl "https://ffiec.cfpb.gov/v2/data-browser-api/view/aggregations?years=2023&states=CA&actions_taken=1"
{"parameters":{"state":"CA","actions_taken":"1"},
 "aggregations":[{"count":433460,"sum":2.3167607E11,"actions_taken":"1"}],"servedFrom":"cache"}
HTTP 200

$ curl "…&loan_purposes=1,2,31,32,4,5"
{"aggregations":[
  {"count":245316,"sum":1.6174252E11,"loan_purposes":"1"},    # home purchase
  {"count": 61472,"sum":2.374226E10, "loan_purposes":"32"},   # cash-out refinancing
  {"count": 53448,"sum":8.96101E9,   "loan_purposes":"2"},    # home improvement
  {"count": 44024,"sum":1.092494E10, "loan_purposes":"4"},    # other purpose
  {"count": 29110,"sum":2.586995E10, "loan_purposes":"31"},   # refinancing
  {"count":    90,"sum":4.3539E8,    "loan_purposes":"5"}]}   # not applicable
HTTP 200
```

Derived, and used verbatim by the generator (§3.2, §5.3):

| Product | Originations | Amount | Mean |
|---|---:|---:|---:|
| Home purchase | 245,316 | $161.743 bn | $659,213 |
| Cash-out refinancing | 61,472 | $23.742 bn | $386,229 |
| Home improvement | 53,448 | $8.961 bn | $167,655 |
| Other purpose | 44,024 | $10.925 bn | $248,158 |
| Refinancing | 29,110 | $25.870 bn | $888,696 |
| **Total (excl. the 90 "not applicable")** | **433,370** | **$231.241 bn** | **$533,545** |

A 20,000-position demo book at the published statewide mean is therefore **≈ $10.67 bn**, which is the
denominator the app opens on.

> **T25 — the HMDA aggregations endpoint ignores an unsupported `variables` parameter and returns the
> ungrouped total instead of an error.** Asking for `&variables=loan_to_value_ratio` returned the same
> single 433,460-row aggregation as the unparameterised call, `"servedFrom":"cache"`, HTTP 200. Grouping
> works only by listing multiple values of a supported filter (`&loan_purposes=1,2,31,32,4,5`). **There is
> therefore no published LTV distribution behind this register**, which is why `ltv` is declared an
> assumption and aliased *"LTV % (assumed)"* everywhere it appears (§3.2) — a silent 200 that returns the
> wrong aggregation is exactly how an unanchored number gets into a disclosure looking anchored.

### 4.10 The two sources that disqualified themselves — re-probed today

```
=== FEMA host re-probe (2026-08-16) ===
  attempt 1: http=000 exit=35
  attempt 2: http=000 exit=35
  attempt 3: http=000 exit=35
  static ZIP (NRI_Table_CensusTracts.zip): http=000  (exit 35)

  error detail:  * Trying 18.253.155.176:443...
                 * schannel: disabled automatic use of client certificate
                 * Recv failure: Connection was reset
                 * schannel: failed to receive handshake, SSL/TLS connection failed

  which FEMA hosts answer?
    https://www.fema.gov/api/open/v2/DisasterDeclarationsSummaries?$top=1  -> http=200
    https://gis.fema.gov/arcgis/rest/services?f=json                       -> http=200
    https://hazards.fema.gov/                                              -> http=000 exit=35
    https://msc.fema.gov/                                                  -> http=000 exit=35

=== Census ACS API key gate re-probe (2026-08-16) ===
  https://api.census.gov/data/2023/acs/acs5?get=NAME,B01003_001E&for=tract:*&in=state:06&in=county:075
  HTTP 302   (empty body)
```

The FEMA block was probed **eight times across the session** before being called, per the rule that one
probe does not declare an endpoint dead, and three more times at the end. It is **host-level, not
endpoint-level** — the same reset takes down the REST root, the FIRMette service, the Map Service Center
**and every static `.zip`**, while sibling hosts on the same domain answer normally. It is a WAF posture
against non-browser clients, not a dead service. Either way, for this category the verdict does not depend
on it: an external live call from inside a bank's perimeter, with no bulk path that survives, disqualifies
itself. The substitutions are §3.1's Cal OES flood layers and FEMA's own AGOL account for NRI, and the
substitution is stated on screen.

### 4.11 Return periods — what each peril actually publishes

| Peril | Return periods actually published | Source | Note |
|---|---|---|---|
| **Flood** | **1 %** (100-yr) · **0.2 %** (500-yr) | `FLD_ZONE` A/V family; `X` + the 0.2 % subtype | `D` = undetermined, a third state |
| **Flood — 200-yr** | **effectively absent** | `Flood_Risk_State` `FloodZone='200'` | **2 polygons of 48,951** — and it is California's own statutory period |
| **Seismic — zones** | **none** — a single design event | CGS Zones of Required Investigation | 10 % in 50 years ≈ 1-in-475, not a family |
| **Seismic — ground motion** | **10 % in 50 yr (475-yr)** · **2 % in 50 yr (2,475-yr)** | CGS `MS48_GroundMotion_*_10pc50` / `_2pc50` | ImageServers; a pixel value, not an area |
| **Wildfire** | **none — no return period at all** | CAL FIRE FHSZ | an ordinal hazard class under PRC §4201-4204 |
| **Multi-peril** | **none — annualized expected loss in USD** | FEMA NRI `*_EALT`, `*_AFREQ` | per peril, per tract |

> **There is no common return-period axis across the three perils.** Flood publishes exceedance
> probabilities on a 100/500-year ladder, seismic on a 475/2,475-year ladder, and wildfire publishes **no
> probability whatsoever**. Any UI offering one "return period" control across the three, or a chart
> plotting them on one probability axis, is **fabricating the wildfire series**. The only surface on which
> the three are genuinely commensurable is annualized expected loss in dollars — which is why the app's
> cross-peril comparator is a labelled NRI lane and not a selector.

### 4.12 CORS and on-prem — the two deployment questions, answered

**CORS, probed with a full preflight (`Origin` + `Access-Control-Request-Method` + `Access-Control-Request-Headers`):**

| Host | GET `Access-Control-Allow-Origin` | Preflight | Delivery |
|---|---|---|---|
| `services.arcgis.com` (Cal OES flood, FEMA NRI) | `*` | **200**, `Allow-Headers: Content-Type, Authorization, X-Esri-Authorization` | browser-direct, any headers |
| `services1.arcgis.com` (CAL FIRE) | `*` | **200** | browser-direct, any headers |
| `services.gis.ca.gov` (CA GIO flood, CGS zones) | echoes the Origin, `Allow-Credentials: true` | **200** | browser-direct |
| `tigerweb.geo.census.gov` | echoes the Origin | **200 but no `Access-Control-Allow-Origin`** | simple GETs only (T24) |
| `hazards.fema.gov` | — | — | **TLS reset, 11/11** |

**On-prem viability — the binding test for this category:**

| Layer | Bulk path | Verdict |
|---|---|---|
| FEMA NRI tracts | AGOL **`Extract`** (`createReplica`) | ✅ — and the *only* path, since the official ZIP is behind the block |
| CAL FIRE FHSZ LRA 2025 | AGOL **`Extract`** | ✅ |
| CAL FIRE FHSZ SRA 2023 | `Query` only — page 18,423 rows at 2,000 | ✅ via ingest |
| Cal OES `FEMA_Flood_Hazard_Areas` | `Query` only — page 70,856 rows at 2,000 (36 pages) | ✅ via ingest |
| CA GIO `Flood_Risk_State` (Zone D) | MapServer — page 48,951 at 1,000; or the CNRA open-data hub | ✅ via ingest |
| CGS liquefaction zone / unevaluated / AP zones | tiny (738 / 2,806 / 547) — page once | ✅ |
| Census TIGER tracts / counties | `www2.census.gov` ZIPs, HTTP 200, 32–83 MB | ✅ |
| **FEMA NFHL (`hazards.fema.gov`)** | **none — service and ZIP both blocked** | ⛔ disqualified |
| **Census ACS API** | n/a — needs a key, live external call | ⛔ disqualified |
| Esri `USA_Flood_Hazard_Reduced_Set` | `Sync` → replica; **Living Atlas terms** | ⚠ not bound — clear redistribution first (§3.3) |
| Cal OES `CA_CensusTracts_2023` | `Query`; **Esri-licensed content** | ⚠ not bound — licence risk (§3.3) |

Every layer this app binds has a ✅. That is the deployment the category exists for, and §5.9 rehearses it.

---

## 5. Build steps

**Path: the React `<StrataApp>` path** — an `AppLayout` (§2.5) over a `layers.json` (§3), rendered by
`<StrataApp config={AppLayout}>` with a shared `store` in context. Not the house vanilla pattern: this app
needs the DataSource linking that makes six widgets recompute from one source with no wiring, and the
`connections` bus that carries the signature loop. Every widget is a registry key and every config key
appears in the component manifest.

**5.1 — Scaffold.** `/new-app` with the §2.1 silhouette and the §2.7 `ThemeSpec`. One page, `type:"fixed"`.
Install and confirm a clean build before any data is bound.

**5.2 — Bind the hazard substrate.** `/add-data` each §3.1 layer as an `ArcGISFeatureLayer`
(`layerType: "ArcGISFeatureLayer"`, `source.kind: "arcgis-feature"`), in this draw order, bottom to top:
`fhsz_lra` → `fhsz_sra` → `liq_unevaluated` → `liq_zone` → `flood_hazard` → `flood_zone_d` → `ap_zone` →
`collateral`. Set `refreshIntervalSeconds: 86400` on the hazard layers. Set the `flood_zone_d` layer's
`layerDefinition.definitionExpression` to `FLD_ZONE = 'D' AND Group_ = 'FEMA Effective'` (T5). Request
`outSR=4326` everywhere — two of these layers are natively **3310** (T3, T15).

**Do not assume the object id.** Read `objectIdFieldName` from each layer's own `/query` response and write
it into the layer's config. On the *Unevaluated Areas* layer it is **`OBJECTID_1`** and a decoy `OBJECTID`
of type Double sits beside it (T9); binding the decoy highlights the wrong polygon and nothing on screen
says so.

**5.3 — Generate the register.** A build-time script, seeded and committed alongside the app so the numbers
reproduce exactly:

1. Fetch the TIGERweb ACS2022 CA tract polygons and the FEMA NRI CA tract rows (`TRACTFIPS`,
   `BUILDVALUE`). Join **from NRI** — 9,106 rows, a strict subset — never from TIGERweb (T23).
2. `random.Random(20260816)`. Draw 20,000 positions: tract ∝ `BUILDVALUE`; product from the published
   2023 California origination mix; `exposure_usd` lognormal per product, calibrated to that product's
   published mean (§4.9); a uniform-random point **inside the tract polygon** by rejection sampling.
   Never snap to a parcel, address or building footprint.
3. Classify each position by point-in-polygon against the §3.1 layers — `@strata/processing`'s
   `pointsWithin`, run **here, at build time**, not at runtime, so every reader sees the same figures:
   - `flood_state` — *In a mapped hazard zone* if inside a polygon with `SFHA_TF='T'`; *Analysed, found
     low* if inside `FLD_ZONE='X'`; *Not spoken to* if inside `Zone D` **or** inside no polygon of either
     flood layer. `flood_class` carries the literal published code, or `— no published panel`.
   - `quake_state` — *In a mapped hazard zone* inside the liquefaction ZoRI; *Not spoken to* inside an
     *Unevaluated Area*; *Analysed, outside the zone* otherwise. `quake_class` carries the quadrangle name
     where there is one.
   - `fire_state` — *In a mapped hazard zone* for `High`/`Very High`; *Analysed, found low* for
     `Moderate`/`NonWildland`; *Not spoken to* outside **both** FHSZ surfaces. `fire_class` carries the
     class **and which surface it came from** (`SRA 2023-09-29` / `LRA 2025-03-24`), because the two
     vintages are not interchangeable.
   - `state_worst` — *In a mapped hazard zone* if any peril is; else *Not spoken to* if any peril is; else
     *Analysed, found low*. **Write this precedence into the popup**: in-zone dominates because the NFIP
     purchase obligation attaches to it, and a reader must not have to infer the rule.
   - `worst_class`, `ltv_band`, `exposure_band` — pre-computed **string** fields, because a `histogram`
     bin label cannot cross-filter a numeric field (§2.9 G2).
   - `generated` — `"GENERATED — seed 20260816"` on every row.
4. Write `collateral.geojson`, EPSG:4326. Assert the totals against §4.9 before committing.

**5.4 — Symbology.** `/symbology`, genuine ESRI `drawingInfo`:
- `collateral` — a `uniqueValue` renderer on `state_worst` with the three §2.7 fills, plus a `size` visual
  variable on `exposure_usd`. `esriSMSCircle` markers with a 0.75 pt casing in the surface colour. **Never
  `esriSMSPath`.**
- hazard polygons — `uniqueValue` on the class field, fills at **alpha 40/255** so overlaps stay readable.
  `flood_zone_d`, `liq_unevaluated` and the FHSZ *outside* condition take the *not spoken to* ochre.
  **Do not author a hatch**: non-solid ESRI fill styles compile to solid with a warning (§2.9 G5), so the
  distinction is carried by colour and by a legend label written as a sentence.
- **The *not spoken to* class is never red** (§2.7).

**5.5 — Popups.** `/popup`, genuine ESRI `popupInfo`, per layer. The `collateral` popup states, in this
order: the position id, `GENERATED — seed 20260816`, exposure, product, **LTV % (assumed)**, and then one
row per peril giving *state · published class · which layer and which vintage said so*. It carries **no
verdict on the property** and says so in its last line. Hazard-layer popups print the class, what the class
means in the issuing authority's own words, and the vintage.

**5.6 — Assemble the board.** Build §2.5 exactly: header (title · `print` · `share` · `lang-switch`),
persistent notice `card`, the scope row with its labelled `placeholder`, the `panel` rail
(`carto` coverage-state → three `chart` bars → `filter` scope builder → provenance `list`), the map
`section` with the floating exposure `panel` and the `status-bar`, and the `table` beneath. Rail opens at
360 px, clamps 280–560, resizes from pointer and keyboard. No `resizable:false` anywhere.

**5.7 — Feed the rail.** `CartoPanel` and `ChartPanel` are **data-source-agnostic**: without an
`onQuery(spec)` / `onQueryData(source)` they render a *"no data source"* note, and `<StrataApp>` does not
supply one. `props` is static JSON and cannot carry a function, so pass both through
**`StrataApp.context`** — which `<StrataApp>` spreads onto every widget after its `props`. Back them with a
client-side group-by over the register's `DataSource` **filtered view**, so the rail recomputes on every
scope change:

```tsx
<StrataApp
  config={appLayout}
  context={{
    maplibregl, store,
    // carto: category / formula / histogram / timeseries
    onQuery: (spec) => groupBy(sourceRowsFor(spec.layerId), spec.field, spec.operation, spec.valueField),
    // chart: SavedChart.source { layer_id, field, value_field, stat }
    onQueryData: (src) => groupBy(sourceRowsFor(src.layer_id), src.field, src.stat, src.value_field),
  }}
/>
```

20,000 local rows make the group-by exact and instant, and reading the **filtered view** (not the raw rows)
is what makes "the chart shows the current scope" true rather than merely intended.

**5.8 — Wire.** Author the nine `connections` in §2.6 verbatim — and no others: every trigger used there is one a shipped widget actually emits, and adding a `map`-sourced wire would look correct and never fire (§2.9 G6). Confirm the signature loop first and on
its own: click *NOT SPOKEN TO* on the quake row → map, table and all three figures re-scope in place →
click again → cleared.

**5.9 — Export.** `print` for the composed PDF of the current reading. The `table`'s CSV/GeoJSON export for
the data. **Every export carries the notice-bar text**: the layers with their vintages, *screening not
modelling*, and the generated-register label. An export that drops the vintage is a defect, not a
formatting choice.

**5.10 — On-prem rehearsal.** Re-point every layer at a local copy pulled by the §4.12 bulk paths and confirm
the app runs with **no external host reachable except the basemap tiles**. This is the deployment the
category exists for; an app that has only ever been run against live public services has not been tested
in the environment it is sold into.

## 6. Verify the app

Beyond the generic build gate, this app is verified against the things it specifically claims.

**Data honesty**
- [ ] *Not spoken to* and *Analysed, found low* are **visibly different states** on the map, in the legend,
      in the chart, in the table and in the popup — not one grey "other".
- [ ] The landslide lane renders **empty with its citation**, and no susceptibility raster has crept in.
- [ ] Every hazard vintage is on screen in the **notice bar**, not the status line, and survives every
      filter, every pan and the PDF.
- [ ] Every capped or filtered count keeps its denominator (`250 of 20,000`).
- [ ] Every row, popup and export says the register is **generated**; no screen mixes a generated figure
      into a measured one without saying which is which.
- [ ] `LTV % (assumed)` carries the word *assumed* everywhere it appears — it is the one attribute with no
      published anchor.
- [ ] No screen shows a per-property verdict, an address box, a return period, a future date, a rank
      numeral, a utilisation bar, or a proximity ring.

**Numbers**
- [ ] The three exposure figures sum to the denominator, exactly, at every scope.
- [ ] The register's statewide totals reproduce §4.9 from the seed: 20,000 positions, product mix and
      per-product means within 1 % of the published figures.
- [ ] The register's coverage shares are **plausible against §4.6's tract-point measurement** — the register
      is value-weighted and tract-point sampling is not, so they will differ; a *large* divergence means
      the build-time join is wrong, and the check is that the sign and order of magnitude agree.
- [ ] `objectIdFieldName` was read per layer, not assumed, and the *Unevaluated Areas* layer binds
      `OBJECTID_1` (T9).

**Interaction**
- [ ] **The rail shows numbers, not a *"no data source"* note.** `carto` and `chart` fail silently and
      plausibly without an `onQuery`/`onQueryData` from context (§5.7) — assert on a rendered category
      value, never on the widget being present.
- [ ] The signature loop works end to end: click *NOT SPOKEN TO* → map, table and figures re-scope in
      place, no remount; click again → cleared.
- [ ] The table→map loop works and a second row click **releases** — nothing is left selected on the map
      with nothing selected in the table. *(The map→table direction is not available today, §2.9 G6;
      confirm the map-side affordance is the position's popup and that no control implies otherwise.)*
- [ ] The legend filters rather than fades, isolates on shift-click, clears on `Esc`, keeps its counts —
      and a legend isolation and a rail scope **coexist**, because they target different layers.
- [ ] The deep link round-trips both the single scope (`?scope=`) and the compound scope (`?where=`).
- [ ] The scope-chip `placeholder` is on screen with its honest label; it has not been styled to look like
      a finished chip row.
- [ ] The rail resizes from the pointer **and** the arrow keys, and is still readable at its 280 px floor.
- [ ] At phone width the row collapses to a column, the rail docks `top`, and nothing is hidden.

**Presentation**
- [ ] Contrast re-measured after any colour change — every informational text state ≥ 4.5:1 and every data
      fill ≥ 3:1, **in both modes** (§2.7).
- [ ] The app **opens on a view where its own argument is visible** — the coverage-state chart and the
      third bar both in the first screen, confirmed by screenshot, not by reasoning.
- [ ] Basemap keyless; nothing blocks first paint on a slow tile.
- [ ] RTL: the rail mirrors, the map cluster mirrors (top-left), and the published class codes are **not** translated.
- [ ] `Esc` with a popup and a drawer open closes the popup first, then the drawer, then the app's own steps.
- [ ] The Layers / Basemap drawer resizes by pointer **and** arrow keys, clamped 260–520 px.

**The basemap follows the theme** — *asserted in a real browser, because a theme swap calls `setStyle()`,
which drops every source and every layer. If re-hydration is late or partial the reader gets a bare
basemap with the positions gone, while every non-visual assertion stays green: the register is still in
memory and the DOM still says 20,000.*
- [ ] **First paint is in the authored mode** (`light`) and draws the **authored basemap**
      (`vt-gray`) — confirmed with the browser emulating a **dark-mode** desk, not merely on the
      machine that happens to be running the suite.
- [ ] A light→dark toggle **changes the basemap** (`vt-gray` → `vt-gray-dark`, read off the live
      MapLibre style, never off the id the app believes it is showing) — and back again.
- [ ] After each toggle the **operational layers are still drawn**: a non-zero
      `queryRenderedFeatures` count on the collateral layer, the hazard layers re-added, and the canvas
      non-zero and still matching its container.
- [ ] An **explicit basemap pick survives** a toggle, and the drawer ticks **exactly one** row while a
      pick is in force (the *Follow the theme* row and the basemap it chose are both ticked only while
      the choice is still the theme's).
- [ ] The pairing works in **AR/RTL** exactly as in EN.
- [ ] The **console is clean through both toggles** — checked as a delta across the section, not only at
      the end of the run.
- [ ] The **exported spec carries the authored basemap or the explicit pick, never the pairing** — an
      export taken in dark mode is byte-identical to one taken in light.

## 7. Harvest

Eight core gaps and three data traps were found by reading the code and probing the services rather than
by assuming, and they belong in `strata/docs/troubleshooting.md` rather than only here. Three of the seven
(G3, G6, G7) are cases where a **documented pattern does not match the shipped code**, which is the most
expensive kind: it produces an app that looks wired and is not.

**Core gaps (`[core: open]`), each one shaping a design decision above**

| # | Gap | Where it bit | The guard used here |
|---|---|---|---|
| **G1** | The `filter` action derives **one** clause and **replaces** the layer's `definitionExpression`; `CartoPanel` holds exactly one active filter. **Cross-widget filters do not stack.** | the `chart-board` template's own signature line is *"filters stack into a chip row"* | one classification at a time, stated on screen; the compound `WHERE` lives in the `filter` widget; the chip row is a labelled `placeholder` (§2.9) |
| **G2** | A `histogram` chart's bin labels are **range strings** (`"60–80"`); `categorySelect` derives `field = '60–80'`, which no service matches. A histogram cannot cross-filter a numeric field. | the LTV chart | pre-computed **string band fields** (`ltv_band`, `exposure_band`) rendered as `bar` charts |
| **G3** | `buttonClick`, `viewChange`, `sketchComplete` and `mapClick` exist as trigger types with dispatchers, but **no shipped widget emits them**. A connection authored on one is a dead wire — and the shipped `dashboard` template authors exactly such a wire (`chart → rangeSelect`, which `ChartPanel` never emits). | ruled out a button-driven peril lens and an export button | no control in this app is built on an unemitted trigger; the shipped template's dead wire is worth fixing at source |
| **G4** | `<StrataApp>` does not mount a `TimerSource` from a `timer` connection. | freshness | `refreshIntervalSeconds` on the layer instead |
| **G5** | Non-solid ESRI fill styles compile to **solid** with a warning — `esriSFSBackwardDiagonal` and friends are unavailable. | the *not spoken to* underlay, where hatching is the conventional cartographic mark for "no data" | colour plus a legend label written as a sentence |
| **G6** | The `map` widget is a bus **sink only** — `storeBinding` subscribes to `featureSelect`/`rowSelect`/`flash`, `StrataMap` reports the viewport through an `onViewChange` prop rather than the bus, and nothing subscribes to `extentChange`. `map → extentChange → showStatistics` and `map → featureSelect → viewInTable` are dead wires — and the first is a **documented canonical pattern**. | killed "the KPI follows the view" and the map→table half of the master–detail loop | figures follow the **scope**, which is the better disclosure behaviour anyway; the loop is table-mastered and the recipe says so rather than claiming bidirectionality it does not have |
| **G8** | `CartoPanel` and `ChartPanel` are data-source-agnostic and render a *"no data source"* note without an `onQuery`/`onQueryData`, which `<StrataApp>` does not supply — and `props` is static JSON, so it cannot carry a function. | would have shipped an empty rail that looks built | pass both through **`StrataApp.context`** (spread onto every widget after its `props`), backed by a group-by over the source's **filtered** view (§5.7); assert on a rendered value, never on the widget being present |
| **G7** | The `filter` action is **layer-scoped**: `targetLayer` reads `options.layerId`, calls `store.setDefinition`, and never consults the connection's `to`. The documented canonical pattern authors one `filter` connection per consumer widget, which writes the same clause twice and emits a duplicate `filterChange`. | halved the connection count | **one `filter` connection per emitter**, and a note that every source-linked widget follows for free |

**Data traps worth generalising beyond California**

- **A "no rating" is not a low rating, and a composite index will not tell you which it is.** A national
  multi-peril index returned `No Rating` for wildfire on 44 % of a state's tracts — a third of its building
  value — with zero `Not Applicable` and zero `Insufficient Data` rows, while the state's own fire agency
  mapped 85 of those tracts *High* or *Very High*. Read the *reason* field, not the rating, and never merge
  a composite index into a class the regulator publishes.
- **A hazard layer's complement is three things, and one of them is often published.** *Inside the zone*,
  *analysed and cleared*, and *never analysed* are three different answers; agencies increasingly publish
  the third as its own geometry. Check for it before treating "outside the polygon" as "not at risk".
- **A superseded surface can outrank the current one in search.** Three live public services carried an
  older vintage of the same map; the one whose title matched the use case exactly was the most wrong.
  Measured, the vintage choice moved 6.1 % of a state's building value across the hazard line — more than
  any modelling choice in the app. Bind by endpoint and record the vintage; never bind by title.

## 8. Sources

**Published brief.** `https://tabaqat.net/solutions/financial-services` — category page, read 2026-08-13.
(No per-solution page yet; the solution slug returns 404.)

**Obligations and evidence cited in §1.** IFRS S2 ¶29(c), ¶29(a)(iii)/¶30 · NFIP mandatory purchase ·
Basel geographic concentration · California SB 261 and the 2025-11-18 Ninth Circuit injunction · the ECB
2022 thematic review on climate & environmental risk
(`bankingsupervision.europa.eu/ecb/pub/pdf/ssm.thematicreviewcerreport112022~2eb322a79c.en.pdf`) · GARP's
2026 vendor benchmarking (`garp.org`, 2026-06-30) · Stanford CEPP on FAIR Plan exposure (Bick & Nguyen,
2025-05-15; Stanford Report, 2026-06) · FEMA's National Risk Index FAQ documentation
(`fema.gov/sites/default/files/documents/fema_national-risk-index_faq-page-documentation.pdf`).

**Incumbent products, page-verified 2026-08-16.** `climate-x.com` (incl. `/regulation/ifrs-s2`) ·
`xdi.systems` · `jupiterintel.com` · `developer.rms.com/climate-on-demand/docs` and `moodys.com` ·
`capeanalytics.com` · `guidewire.com/products/hazardhub` · `zesty.ai` · `cotality.com` ·
`fathom.global` · First Street via `scientificamerican.com` and `cbsnews.com` · `kalibrate.com` ·
`audiense.com/products/audiense-in-person` · `geodatavision.com`.

**Services bound or rejected — all probed 2026-08-16, literal output in §4.**
Cal OES `FEMA_Flood_Hazard_Areas` `/3` · CA GIO `Flood_Risk_State` `/0` · CGS `Liquefaction` `/0` and `/4` ·
CGS `Fault_Lines` `/4` · CAL FIRE `FHSZSRA_23_3` and `FHSALRA25_v1_All` · FEMA
`National_Risk_Index_Census_Tracts` `/0` · Census TIGERweb `tigerWMS_ACS2022` `/6` and `/78` ·
rejected: `hazards.fema.gov` (blocked, 8/8), `api.census.gov` (key-gated), Esri
`USA_Flood_Hazard_Reduced_Set` (licence + no Zone D in CA), Cal OES `CA_CensusTracts_2023` (licensed
content), CAL FIRE `fhsz24_5` / `fhsz24_1` / CA GIO `Fire_Severity_Zones` (superseded).

**Published aggregates behind the generated register.** FFIEC HMDA Data Browser aggregations API,
`ffiec.cfpb.gov/v2/data-browser-api/view/aggregations`, California 2023 originations — literal responses in
§4.7.

**Shared data record (build-time reference, not required to build this app).**
`.private/data_sources/data_sources_ca.md` · `.private/data_sources/data_sources_national.md`.

**Platform docs.** `recipes/README.md` (recipe anatomy) · `recipes/COMPONENT-MANIFEST.md` (component and
connection config, incl. §10 the freestyle charter) · `strata/docs/guide/app-design.md` (silhouettes,
house defaults, the ship checklist) · `strata/docs/guide/building-apps.md` §7 (the build gate) ·
`strata/docs/how-to/find-and-verify-data.md` §2 (the seven-step probe) ·
`strata/docs/troubleshooting.md` (the trap catalogue this recipe adds to in §7).
