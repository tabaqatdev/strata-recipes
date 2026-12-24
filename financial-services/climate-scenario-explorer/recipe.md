# Recipe — Climate Scenario Explorer (Financial Services)

> **State: RESEARCHED — buildable.** §1 is page-verified, §3 names only endpoints that answered, and §4
> carries the literal responses with the traps numbered. Nothing below is asserted without a probe.

**Template:** `compare-swipe` — one geography shown twice, under pathway A and pathway B, with a draggable
divider between the two layer sets, a shared horizon stepper driving both, extents synced both ways, **one
legend and one class-break set**, and a divergence readout in the rail. The full skeleton is written out in
§2.2, so nothing outside this file is needed to build it.

**Published brief** — verbatim from [tabaqat.net/solutions/financial-services](https://tabaqat.net/solutions/financial-services)
and its generator `strata-website/src/pages/categories.rs`, read 2026-08-13:

> **Climate Scenario Explorer** — مستكشف سيناريوهات المناخ · Status: **Soon**
> EN: "Compare NGFS / SSP pathways over the same assets across time horizons"
> AR: "قارن مسارات NGFS وSSP على الأصول نفسها عبر آفاق زمنية مختلفة."
> Standard: **NGFS scenarios · CMIP6 SSPs**

*(The published brief is bilingual because the marketing site is. **The application is not** — see the
English-only rule in §2.0. The Arabic line is quoted here only because it is what the site says.)*

**The buyer is the chief risk officer**, with the sustainability lead beside them. This app answers a
**policy** question — *is our scenario choice load-bearing?* — and its output is an **input** to a
disclosure someone else writes, not a filing of its own.

> **⚠ The build-on line did not survive the probe.** The solution was specified as *"NGFS Phase 5 scenario
> data + IPCC CMIP6 SSP layers."* Probed on 2026-08-18: the NGFS scenario data **cannot be obtained or
> redistributed at all** (T1), its Phase V physical-risk basis has been **retracted** (T2), and the CMIP6
> SSPs for California are published only as cloud object stores whose per-pathway ensembles are **not
> comparable as shipped** (T18). The one substrate that is served as cells, keyless, CORS-open and
> bulk-downloadable is **LOCA (CMIP5) at 6 km with RCP 4.5 and RCP 8.5**. §3 re-specifies the app onto it
> and the app prints, persistently, which family it is running. That finding is part of the product.

> **Scope (honest) — the category boundaries, restated here in full so this file stands alone.**
> **Analytics layer, never a system of record** — the app never presents its output as authoritative,
> reviewed, approved or filed, and it coexists with whatever risk and GIS stack the institution runs.
> **On-prem behind the customer's perimeter and SSO** — no keyed provider, and no external call the app
> cannot make from inside a bank's network. **Distance, not true drive-time** — any proximity measure is a
> **labelled straight-line geodesic buffer** unless this recipe names a self-hosted routing engine, and it
> names none, so no drive-time claim appears anywhere. **Near-real-time by refresh, not streaming** —
> `refreshIntervalSeconds` / `timer → refresh` is the honest mechanism; scenario vintages move on a
> multi-year cycle and the app states its vintage rather than implying freshness. **Analytics only** — no
> per-feature write path, and **no per-user row-level entitlements** until the auth/editing release, so
> this is designed for **team-level** views. **Templates ship synthetic data** — the asset register is
> synthetic, seeded from a recorded RNG seed, derived from published *figures* and never from published
> *geometry*, and labelled on screen with a persistent notice. **Public data is never synthesized:** a lane
> with no source renders empty with its citation.
>
> **The precision constraint, quantified rather than cautioned.** The shipped substrate's cell is
> **0.0625° ≈ 6 km** — roughly 3,600 hectares, a district, not a building. The design draws the **cell**,
> prints the cell size in the persistent notice, and phrases every per-asset result as *"this asset falls
> in a cell where…"*. If a requester needs property-level numbers, that is a downscaling project with its
> own provenance — say so rather than draw it.

---
## 1. Study — RESEARCHED (page-verified 2026-08-18; sources in §8)

**Read this first.** The research changed the app. The scaffold's competitive premise — *"scenarios are
usually shown one at a time, so the reader compares by memory"* — is **false**, and the tool that falsifies
it is the NGFS's own. Separately, the designated substrate does not carry a map. Both findings are below,
and both are binding on §2 and §3.

### 1.0 What the pathway substrate actually is — and the first thing that breaks

The internal build-on line is *"NGFS Phase 5 scenario data + IPCC CMIP6 SSP layers."* Page-verified, those
are two different kinds of object and only one of them is spatial.

**NGFS Phase V**, published **5 November 2024**, carries **seven scenarios** — Net Zero 2050 · Low Demand ·
Below 2°C · Delayed Transition · Nationally Determined Contributions · Current Policies · Fragmented World —
running to 2100, built on updated REMIND-MAgPIE and MESSAGEix-GLOBIOM, with a new damage function that
raised modelled GDP losses by 2050 to **two-to-four times** the previous vintage's (Current Policies moving
from roughly 5% to 15%). Its own portal describes two access routes and neither is a map:

- **NGFS-IIASA Scenario Explorer** — transition pathways and macro-economic impacts, "available for download
  as xlsx or csv files", plus a REST API and the `pyam` package. Granularity is **global and national**.
- **NGFS Climate Impact Explorer** (Climate Analytics, with PIK, *in collaboration with the NGFS*) — the
  physical-risk half. Its portal text: *"The Climate Impact Explorer provides first-hand access to
  projections of physical climate risks at the **national and subnational level**."*

The Climate Impact Explorer's methodology page (last edited **13 November 2025**) is explicit about how that
subnational number is made: the primary source is **ISIMIP3b at 0.5° spatial resolution — "equivalent to
~50 km at the equator and decreasing further as one moves poleward"** — and the tool then computes
**"national or subnational level averages"**, weighting each grid cell by the fraction of the territorial
unit's area, population or GDP it covers. It carries its own warning that it *"may serve as a useful entry
point or screening tool for climate risk, it is not a substitute for detailed national or subnational risk
assessments."*

**The consequence is decisive and must be stated in the recipe.** *Subnational* in that tool means
**province**. For a Californian loan book, the NGFS's own physical-risk layer resolves the entire market to
**one polygon**. An app that sourced its map from NGFS data would be a two-pane comparison of a single
shape. **NGFS supplies the pathway names, the narratives and the temperature trajectory. CMIP6 supplies the
map.** That is a §3 re-specification, not a footnote.

**The gridded substrate, page-verified.** Nothing here has been probed — every path, band, unit and nodata
convention is still owed to §4.

| Candidate substrate | Native resolution | Pathways available | Horizons | Access & licence | Holdable inside the perimeter? |
|---|---|---|---|---|---|
| **LOCA2-Hybrid, California domain** (Scripps/UCSD; informs the **Fifth California Climate Assessment**) | **3 km** | **SSP2-4.5 · SSP3-7.0 · SSP5-8.5** (per GCM, where the original model ran them) | **1950–2100**, daily | bulk download; 15 GCMs chosen for performance over California, up to 10 ensemble members; daily Tmin/Tmax/precipitation/humidity/wind/solar | **Yes** — staged files |
| **NASA NEX-GDDP-CMIP6** | **0.25°** (~25 km) | ssp245 · ssp585 in the COG subset; ssp370 in the full archive | daily, to 2100 | AWS Open Data, `s3://nex-gddp-cmip6` and `s3://nex-gddp-cmip6-cog`; NetCDF CF-1.7 plus a **Cloud-Optimized GeoTIFF** archive; **CC0** | **Yes** — no key, no account gate |
| **ISIMIP3b** (what the NGFS's own physical layer is built from) | **0.5°** (~50 km) | the NGFS scenario set, indexed by warming level | 5-year steps to 2100 | `data.isimip.org`; also downloadable through the Climate Impact Explorer interface | **Yes** |
| **NGFS-IIASA Scenario Explorer** | **country** — no geometry | all seven Phase V scenarios | to 2100 | xlsx / csv / REST / `pyam` | **Yes** — but it is a table, not a layer |

**The precision constraint, now quantified rather than cautioned.** The finest thing available for this
market is a **3 km** cell — about 900 hectares, which is a neighbourhood, not a building. The global
fallbacks are **25 km** and **50 km**. The scaffold's rule stands and gets a number attached to it: draw the
**cell**, print the cell size in the persistent notice, and report per-asset results as *"this asset falls
in a cell where…"*. Probable Futures — an independent, free tool built on the same class of data — makes the
same point in its own science text, noting that even after regional downscaling, "forecasting weather at the
level of a specific structure or small area under a substantially different global climate" is not what
these models do.

**A second, sharper consequence for the on-prem argument.** Every substrate above is bulk-downloadable and
keyless, which makes this **one of the few apps in the category whose public data clears the security review
by construction** — nothing has to be queried live from outside the bank. But note what that costs: the
California CMIP6 holdings are distributed as **files and object storage**, not as a tile service or a REST
endpoint. The app therefore consumes **pre-derived cell polygons or staged COGs**, and §3 must say which.
There is no live service to point at, and pretending otherwise would put an external call in the middle of
the one app that did not need one.

### 1.0a The one business question

> **At which horizon do two pathways stop agreeing for this portfolio?**

**The decision it drives.** Whether the scenario choice materially changes strategy, or is presentational —
that is, whether the pathway a bank discloses against, sets limits against and stress-tests against is doing
any work at the horizons its strategy actually runs to, or is a label on a document.

### 1.0b The rules and obligations that decide it

**IFRS S2 ¶22 — the requirement the app exists to serve.** The entity must disclose its assessment of
**climate resilience**, including *how and when* it carried out **climate-related scenario analysis**, using
an approach commensurate with its circumstances. ¶22(b) sets out what must be said about the analysis
itself: **which scenarios were used and their sources**, whether a Paris-aligned scenario was among them,
**the time horizons considered**, the scope of operations covered, and the key assumptions — climate policy,
macroeconomic trends, national or regional variables, energy use and technology. The standard deliberately
**does not prescribe horizons**; it requires that the timeframes chosen *reflect when climate-related risks
are expected to emerge or become financially material*. **That sentence is this app's product requirement.**
Choosing a horizon is a disclosure obligation, and nothing in the toolchain currently helps a preparer
choose one on evidence.

**The Federal Reserve's Pilot Climate Scenario Analysis Exercise (report published 9 May 2024) — the
decisive citation.** Six banks participated: Bank of America, Citigroup, Goldman Sachs, JPMorgan Chase,
Morgan Stanley and Wells Fargo. Three facts from the report matter here, and the third is the app's
justification:

1. **The transition module used exactly two NGFS scenarios — Current Policies and Net Zero 2050.** A/B over
   two pathways is not a design flourish; it is what a supervisor asked for.
2. **The physical module fixed every participant at a single horizon.** *"As prescribed by the pilot CSA
   exercise, all participants considered future climate conditions in the year 2050 when modeling their
   physical risk shocks."* Severity was varied instead — participants moved *"from SSP2-4.5 (or RCP 4.5)
   pathways with a 100-year return period loss to SSP5-8.5 (or RCP 8.5) pathways with a 200-year return
   period loss"*. The exercise stepped **severity at a fixed year**; it never stepped the year.
3. **The banks noticed the divergence problem and nobody measured it.** Verbatim: *"most participants viewed
   the two scenarios used in the transition risk module (i.e., Current Policies and Net Zero 2050) as
   orderly, rather than stress, scenarios, and they noted the **limited differentiation between the
   scenarios over the 10-year horizon**."*

That is the app's question, observed by the six largest banks in the United States, recorded by their
supervisor, and **left unquantified**. The report notes the banks' own remedy plans in general terms —
*"acquiring more granular climate and exposure data"* — but no participant reports the year at which the two
pathways begin to separate, and the exercise's design could not have produced it.

**The market's own convention is already two pathways.** A vendor's published SB 261 readiness checklist
instructs the preparer to *"Adopt a 2°C-or-lower scenario and a high-warming pathway with documented
selection rationale."* Two pathways, and a **rationale** for the pair. The rationale is the part nobody
computes.

**California SB 261 — the local obligation, and its honest status.** The California Climate-Related
Financial Risk Act, signed October 2023, requires US business entities with **over $500 million** total
annual revenue doing business in California to publish a **biennial** climate-related financial risk report
aligned to **TCFD or IFRS S2**, on their own website, with a fee to CARB; insurers are excluded. The first
report was due **1 January 2026**. **It is currently enjoined:** on **18 November 2025** the Ninth Circuit
granted an injunction halting enforcement pending a First Amendment challenge, and CARB has confirmed it
will not enforce the 1 January 2026 date and will set an alternate date once the appeal resolves. **The
statute stands; enforcement is paused.** Any recipe or demo that describes SB 261 as a live deadline is
wrong today, and any that writes it off is wrong tomorrow — state both halves.

**The jurisdiction's own scenario conventions**, which are the source of the pathway set: the CMIP6 SSP
family (SSP2-4.5, SSP3-7.0, SSP5-8.5 for the California downscaling); the NGFS Phase V seven; and the
IPCC-standard global warming levels (1.5 / 2 / 2.5 / 3 / 3.5°C) that the NGFS's own tooling uses as the
bridge between the two.

### 1.0c The buyer of record

**The chief risk officer, with the sustainability lead beside them.** This is not the app that writes the
disclosure and it is not the app that scores an asset. It answers a **policy** question — *is our scenario
choice load-bearing?* — and the person who owns that answer is the person who signs the resilience
statement and defends the horizon selection to a supervisor.

Three consequences follow from picking that buyer:

1. **The output is an input.** What leaves this app is a defended horizon and a movement count, cited
   elsewhere. It is not a filing, not a board pack, not a scored register. Design the export so a disclosure
   author can quote one sentence and one figure with their provenance intact.
2. **The unit that matters is the portfolio, not the asset.** The CRO does not act on asset #1,412 changing
   band; they act on *214 assets change band at 2040 and 12 before it*. Per-asset detail exists to make the
   count auditable, never to issue a per-property verdict.
3. **The reading is comparative or it is nothing.** A single-pathway view answers a different question and
   belongs to a different product. If a user can get a useful answer from this app with one pathway
   selected, the app has drifted.

### 1.0d Honest scope — and where the honesty has to be visible

- **Modelled scenarios, not forecasts.** A set of internally consistent futures. Persistent on screen and in
  every export — not a status-line note.
- **The cell is the unit.** Draw the model grid **as cells**, never smoothed into a surface; print the cell
  size (3 km / 25 km / 50 km, whichever §3 selects) in the persistent notice; phrase every per-asset result
  as *"falls in a cell where…"*. If someone needs property-level numbers, that is a downscaling project with
  its own provenance — say so rather than draw it.
- **The NGFS-to-map bridge is an assumption, and it must be printed.** See §1.0g. The app cannot silently
  label a CMIP6 SSP layer with an NGFS scenario name.
- **Pathway labels are not stable across vintages — now confirmed as fact, not caution.** Phase IV carried
  *Divergent Net Zero*; Phase V does not, and carries *Low Demand* instead. More seriously, the **same**
  label moved: Phase V's new damage function put Current Policies GDP losses at 2050 at two-to-four times
  Phase IV's under the identical name. **Capture the release/vintage as a field and print it beside every
  pathway name, everywhere, including the export.**
- **Not a system of record.** An analytics layer over the customer's own data; it coexists with whatever
  risk and GIS stack the institution runs and never presents itself as authoritative, reviewed or filed.
- **On-prem, behind the customer's perimeter and SSO.** No keyed provider and no external call. Uniquely in
  this category, the public substrate satisfies that by construction — see §1.0. Do not spend the advantage
  by wiring a live third-party query for convenience.
- **Only futures.** This app never renders a present-day published hazard zone. If a user wants to know what
  the flood map says today, that is a different product.
- **No combined multi-pathway score, and no per-asset verdict.** The app reports band membership and band
  movement; it does not price, rate, underwrite or grade.
- **Ensemble spread is not decoration.** Where the substrate offers multiple GCMs and members (LOCA2 ships
  15 models and up to 10 members), a band change smaller than the spread is noise. The design must either
  show the spread or refuse the claim; it may not quietly average it away.
- **Analytics only.** No per-feature write path and no per-user row-level entitlements until the
  auth/editing release — design for **team-level** views.
- **Near-real-time by refresh, not streaming.** Scenario vintages change on a multi-year cycle; the app
  states its vintage rather than implying freshness.
- **Distance is straight-line.** Any proximity measure is a labelled geodesic buffer, never a drive time.
- **Template data is synthetic where it is proprietary.** The **scenario data is real**. The **asset
  register is synthetic**, seeded from a fixed recorded RNG seed, derived from published *figures* and never
  from published *geometry*, and labelled on screen with a persistent notice. Public scenario data is never
  synthesized: a lane with no source renders empty with its citation.
- **English only.** No Arabic surface, no RTL, no language switcher — see §1.0h.

### 1.0e The incumbent landscape — page-verified, and the scaffold's premise does not survive

Each of these was read on **2026-08-18**; what was read is cited in §8. The scaffold's assumption was that
scenario comparison is a gap in the market. **It is not.** The single most important finding in this study
is that the comparison device already ships, free, from the NGFS's own partner.

**The free and public tools — where the premise dies:**

| Tool | What it actually does | Does it compare two pathways side by side? |
|---|---|---|
| **NGFS Climate Impact Explorer** (Climate Analytics + PIK, *in collaboration with the NGFS*) | Physical-risk projections at national and subnational level, from ISIMIP3b 0.5°, with uncertainty ranges and model-agreement maps; free; underlying data downloadable through the interface | **Yes, and it is a headline feature.** Its own landing copy: *"**Compare geographical patterns side by side** — You can compare how the projected changes for a given climate impact indicator in a selected country or province vary at different global warming levels **or different emission reduction scenarios**."* Its methodology adds: *"The tool enables users to visual a comparison at different levels of global warming (1.5°C, 2°C, 2.5°C, 3°C and 3.5°C) as well as **between climate scenarios and years**"*, in **5-year intervals up to 2100**. |
| **IPCC WGI AR6 Interactive Atlas** | CMIP5, CMIP6 and CORDEX; global maps plus regionally aggregated time series, scatter plots and climate stripes, for time periods, **emissions scenarios or global warming levels**; downloadable; the underlying Atlas dataset is 863 NetCDF files, ~500 GB | **Yes** — scenario and warming-level selection over maps and regional products, explicitly designed so that *"information at 2°C GWL is calculated from SSP1-2.6, SSP2-4.5, SSP3-7.0 and SSP5-8.5 projections."* |
| **Probable Futures** | CORDEX-CORE regional downscaling (RCM grid cells stated as 10–50 km against ~250 km for a raw GCM); warming levels capped at **3°C** by design because uncertainty grows with warming; free | **Yes, and with this app's exact device** — its own science pages ship a **before/after comparison-map swipe** between two model outputs. |
| **Cal-Adapt** (California Energy Commission) | California's own public platform: interactive visualisations, a Data Download Tool, a Climate Metrics Map, the **Analytics Engine** and a REST API. Holds the **LOCA2-Hybrid 3 km** CMIP6 downscaling and its SSPs | **Yes** at the scenario level — SSPs are selectable across its tools; there is no portfolio in it. |
| **WRI Aqueduct Water Risk Atlas** | Free, open-source, peer-reviewed; *"maps and analyzes current and future water risks across locations"*, national and subnational | **Yes**, for water only. |

**The commercial physical-risk specialists — the roster, verified on the pathway axis:**

| Product | What it actually does | Pathways / horizons | Delivery |
|---|---|---|---|
| **Climate X** — Spectra | Asset-level physical risk to financial impact; markets **2 billion+ assets** and **11 hazards**; *"Search assets by postcode or upload your portfolio, select climate scenario parameters, then download your financial impact report."* Sells directly into SB 261 with its own regulation microsite | Scenario parameters selectable; RCP/SSP family | *"Access our SaaS platform, or integrate seamlessly with your data management via API"* |
| **XDI** (Cross Dependency Initiative) | Element-level engineering failure analysis aggregated to portfolio; headline metric is an **annualised** VAR%, so which pathway-year drove it is not recoverable from the output | *"across a range of asset classes and scenarios including **RCPs, SSPs and NGFS**"* | *"Input XDI data directly into your own systems via API"* |
| **Jupiter Intelligence** — ClimateScore Global | Multi-hazard asset-level metrics; *"Prioritize portfolios with scenario-based insight into how exposure evolves over time"* | *"Multiple IPCC-aligned scenarios and flexible time steps — from now to the year 2100"*; *"**3 scenarios in 5-year increments** for greater flexibility"* | *"a SaaS application, enterprise API, and tailored analytics support"* |
| **Moody's / RMS** — Climate on Demand | Probabilistic catastrophe-model-based hazard and financial impact for flood, heat stress, hurricane/typhoon, sea level rise, water stress, wildfire, earthquake | **Four RCPs at any time between 2020 and 2100**; separately, Moody's Analytics offers **seven NGFS-based scenarios plus a reference**, for **70+ countries and U.S. states and metro areas** to 2100 | API + platform |
| **Munich Re — Location Risk Intelligence, Climate Change Edition** ⚠ **roster miss — added** | **13 climate hazards**, acute and chronic, over maps, with **portfolio filtering, visualisation and sharing**, and a REST API. Munich Re publishes its own explainer titled *"IPCC vs NGFS climate scenarios: what risk managers need to know"* | **RCP2.6 / 4.5 / 8.5 or SSP1-2.6 / 2-4.5 / 3-7.0 / 5-8.5**, at projection years **current, 2030, 2040, 2050, 2100** | SaaS platform + REST API |
| **Cape Analytics** (Moody's) | Property characteristics and peril metrics from imagery for insurance, lending and real-estate valuation | **None** — a present-day property intelligence product | API |
| **HazardHub** (Guidewire) | *"50+ Peril Risk Scores, 1 API Call"* — 1,250–1,400 P&C geospatial risk factors per US address | **None** — present-day letter-grade peril scores | API |
| **ZestyAI** | Property-level peril models (Z-FIRE / Z-FLOOD / Z-WIND), filed with US regulators | **None** — annual probabilities at a point in time | API |
| **FFIEC / CRA tooling · Kalibrate · Buxton** | Assessment-area compliance reporting; and network/site-selection and trade-area analytics (Kalibrate: fuel, retail and branch network planning; Buxton: trade areas, site scoring, consumer analytics) | **None.** Verified and **set aside** — no hazard or scenario surface exists in either. | — |

**⚠ The scaffold's premise does not survive, and neither does its novelty claim.** The scaffold's §2.4
asserted that *"a single-scenario view cannot state"* the divergence horizon and treated the swipe divider
as the differentiator. Both need correcting:

- **The comparison device is not novel.** The NGFS's own free tool ships side-by-side scenario comparison
  as a headline feature; the IPCC Atlas ships scenario and warming-level maps; Probable Futures ships a
  literal swipe divider between two model outputs. **The divider must not be sold as the innovation.** It is
  table stakes, and a §2 that leads on it is leading on something a supervisor can already get for free.
- **Stepping horizons is not novel either.** Jupiter steps 5-year increments to 2100; Munich Re publishes
  2030/2040/2050/2100; the Climate Impact Explorer steps 5-year intervals to 2100; Moody's answers at any
  year between 2020 and 2100.

**So the gap has to be stated honestly, and it is three things.**

1. **Nobody puts the portfolio inside the comparison.** Every free comparison tool compares **geography**,
   never **your assets**. The Climate Impact Explorer's finest unit is a province — California is one
   polygon. The IPCC Atlas works on reference regions. Probable Futures and Cal-Adapt draw cells but hold no
   register. There is no count of a bank's own assets on either side of any free divider, anywhere.
2. **Nobody names the horizon; they all offer every horizon.** Presenting 2030, 2040, 2050 and 2100 is not
   the same as answering *which year matters for this book*. Offering the user every step and letting them
   page through is precisely the failure the Fed report documents — six banks paged through and concluded,
   qualitatively, that the scenarios were "limited[ly] differentiat[ed] over the 10-year horizon", and there
   the record stops.
3. **Procurement, not capability.** Every commercial product above is delivered as **SaaS or an API**; none
   publicly documents an in-perimeter deployment. Using one means transmitting the asset register — where
   the assets are and what they are worth — outside the institution. In this category that is the
   procurement gate, and it is why an in-perimeter comparison app is buyable at all. This is a deployment
   fact, not a number.

### 1.0f The number that would be NEW

Not the divider. **The horizon, named, with a count attached, computed over the customer's own register
inside the customer's own network.**

> **"Across 1,975 assets, Current Policies and Net Zero 2050 place every asset in the same band at 2030 and
> at 2035. They separate at 2040, where 214 assets move at least one class, rising to 693 by 2055. Below
> 2040 the pathway you disclose does not change this portfolio's physical-risk profile. Above it, it changes
> the profile of a third of it. A further 318 assets sit in cells where the two pathways never separate
> within the published horizon, and no pathway-dependent statement about them exists at all."**

Three derived quantities, none of them obtainable from any product read above:

- **The divergence horizon** — the first horizon at which any asset changes class between the two pathways.
  Free tools cannot state it because they hold no register; commercial tools do not state it because their
  product is a per-asset metric at a horizon you choose, and choosing is the customer's problem.
- **The agreement floor** — the span over which the pathway choice is immaterial for this book. This is the
  more defensible half and the half no vendor has any incentive to report, because a vendor's business is
  the difference. It is also directly usable as IFRS S2 ¶22(b) evidence for a horizon selection.
- **The never-separates count** — assets in cells where the pathways do not diverge within the published
  horizon. Reporting the gap rather than filling it is the honest move and the one a preparer can cite.

All three are **derived from state, never asserted**, and all three travel into the export carrying the
pathway names, the release vintage, the substrate and its cell size, and the pathway-to-layer bridge of
§1.0g. Illustrative figures above — the real counts come from §4.

⚠ **This supersedes the scaffold's §2.4.** §2 must be re-derived against it before any layout is drawn: the
protagonist is the **readout**, and the divider is the supporting surface that makes the readout legible.

### 1.0g The trap that decides the design — confirmed, and sharper than the scaffold expected

The scaffold anticipated a labelling trap (pathway names drifting between vintages). That is real and is
handled in §1.0d. But research surfaced a deeper one, and it decides what the word *divergence* is allowed
to mean.

**The NGFS's own physical-risk tooling does not run each pathway through a climate model. It converts each
pathway to a global temperature trajectory and then indexes local impacts by warming level.** The Climate
Impact Explorer methodology uses **MAGICC7** to translate the scenarios' emissions into global mean
temperature, states that this is done *"to allow for the comparison of scenarios based on warming levels"*,
and generates local indicator distributions *"given a specific global warming level, **assuming that local
indicators mainly depend on**"* that global temperature.

**Two substrates, two different meanings of divergence — and the app must print which one it is running.**

- **Warming-level-indexed (ISIMIP3b / Climate Impact Explorer lineage).** Two pathways share **the same
  spatial pattern** and differ only in the **year** at which they reach a given warming level. Divergence is
  therefore **purely temporal**, which makes the horizon stepper genuinely the whole app — but it also means
  the app must never imply that two pathways produce different geographies at the same warming level. In
  this data they do not.
- **Run-indexed (LOCA2 / NEX-GDDP SSP output).** Each SSP is a separate model run, so the patterns *do*
  differ — but they differ partly by GCM realisation and internal variability, not only by forcing. Here a
  class change smaller than the ensemble spread is **noise**, and the app owes the user the spread. LOCA2's
  15 models and up to 10 members per model make that measurable rather than rhetorical.

**Binding on §2 and §3:** the substrate choice is not an implementation detail — it changes the app's
central claim. §3 picks one, §4 proves it, and the persistent notice names it in words a risk officer can
repeat to a supervisor.

**A third trap, smaller but fatal to a comparison.** Confirm in §4 that the same variable exists for
**both** pathways at **every** horizon the stepper offers. LOCA2's own documentation is explicit that a
given SSP is present *"only if the original GCM ran those scenarios"* — so pathway coverage is per-model,
not universal. A stepper that silently drops a pathway at one horizon, or silently swaps the model ensemble
behind one side, is a broken comparison wearing a working one's clothes.

### 1.0h Honest mismatch — the build market is not the buyer market

**Say this plainly, because it decides how the build should be read.** The market this app is verified
against is **US-California**, and California is where the data is: **LOCA2-Hybrid at 3 km**, three SSPs,
1950–2100, 15 models, produced to inform the **Fifth California Climate Assessment** and published free
through **Cal-Adapt**, alongside a state statute — **SB 261** — that names TCFD and IFRS S2 by name.
Nowhere else in this category's target list has that combination.

**That is not where the buyer is.**

- **The named US prospects are Maryland-based.** Maryland has the same national and global substrates —
  NEX-GDDP-CMIP6 at 25 km, ISIMIP3b at 50 km — but **no state 3 km downscaling programme, no Cal-Adapt, and
  no SB 261**. The cell gets eight times coarser, the state assessment behind it disappears, and the
  statutory driver reverts to federal supervisory expectation and voluntary framework adoption. The app
  still works; its resolution claim does not survive the move unchanged.
- **Internal targeting is Saudi-first.** Saudi Arabia and the wider GCC have **no NGFS-partner national
  tool, no state downscaling programme and no CRA/SB-261 analogue**; the governing mandate is **SAMA-type**,
  not IFRS S2 alone. The substrate falls back to the **global 25–50 km grids**, which means the honest
  per-asset sentence gets *coarser*, not finer, and the cell notice has to say so.
- **And the California obligation is itself paused.** SB 261 is enjoined as of 18 November 2025 and CARB is
  not enforcing the 1 January 2026 date. The build market therefore has the best data and, at this moment,
  a suspended mandate; the buyer markets have a live mandate and worse data. **State both.**

**The California build is where the data is verifiable, not where the buyer is.** Read this recipe as a
proof of the method, not as a shippable deployment for either named market. Porting it is a **re-sourcing
exercise, not a re-configuration** — the cell size changes, the pathway set may change, and with them the
credibility of every per-asset sentence the app prints.

**Out-of-scope finding, recorded and not designed.** A Saudi/GCC deployment would eventually need an Arabic
surface. **This app has none** — no Arabic, no RTL, no language switcher, and no bilingual audience is
promised anywhere in this recipe. Adding one is not a decision this study makes. It is recorded here so it
is not rediscovered later as a surprise.

### 1.1 Sibling collisions — stated as devices, so the finished recipe stands alone

The finished recipe cannot point at another file, so every boundary below is written as a **device
description and a prohibition**, not as a cross-reference. Each names a surface that already exists
elsewhere in the library and must not be rebuilt here.

**1 · The return-period ladder — a stepped severity control with a per-asset decomposition. Forbidden.**
There is a scoring workbench in this family whose protagonist is the **return period**: a primary,
keyboard-driven stepper in the header moves the whole portfolio through the severity rungs a publisher
actually published (100 / 200 / 500-year flood outlines, 475 / 975 / 2,475-year seismic levels), a
**band-change counter** names the assets whose classification moved, and selecting one asset opens a
**decomposition card** — which peril contributed what, on which layer, of which vintage. **This app ships no
return-period control of any kind, and no per-asset score decomposition.** The reciprocal boundary holds and
is what keeps the two apart: that app **varies severity at a single point in time and never varies time or
pathway**. Two axes, two apps. Neither may carry the other's stepper. If a horizon stepper here ever gains a
severity dimension, the two products have collapsed.

**2 · The brushable chip-row cross-filter over a chart rail, reporting a present-day portfolio total.
Forbidden, and so is the present tense.**
There is a portfolio-exposure product built on a rail of brushable charts beside a hero map, where brushing
a peril band or a value range re-scopes the map and every sibling chart, filters **stack into a visible chip
row** with a per-chip `×` and a Clear-all, and the headline is a **portfolio total** — value inside a
published hazard zone, and value where no hazard map speaks at all. **This app ships no chip-row
cross-filter.** More importantly the separation here is **tense, not device**: that product is the hazard
map published **today**, and **this app renders no present-day hazard zone at any point, on any surface, in
any export.** It is entirely about futures. A "current conditions" pane added to one side of the divider
would be that product wearing this one's chrome.

**3 · The completeness rack — a fixed external spine with a sticky `n of m evidenced` counter. Forbidden.**
There is a regulator-facing product organised as a scrolling narrative whose spine is a framework's line
items, with a pinned map stage that changes state as each section scrolls into view and a sticky counter
deriving *"14 of 21 evidenced · 3 missing · 4 not coverable"* from state. **This app builds no such rack and
counts no requirements.** The relationship runs one way and must be designed for: **scenario comparison is
that product's single input and this product's whole output.** That app should be able to **embed or link
one figure from here** — a divergence horizon with its provenance — and must never rebuild the comparison.
Correspondingly, this app must not grow a coverage counter, a requirement list, or any surface that implies
it evidences a framework.

**4 · The accumulating evidence tray. Forbidden.**
There is a board-facing product whose signature is an **accumulating tray** ~360 px wide that survives
navigation between evidence surfaces: add a figure, write the claim it supports, drag to reorder, and a
running readout flags *"6 figures · 2 claims unsupported"* before export. **This app has no tray, no claim
authoring and no pack composition.** Its export is a **single comparative reading** — two pathway names with
their release vintage, the substrate and cell size, the horizon set, the divergence horizon and the movement
counts — not a document a person assembles.

**5 · The mitigated-versus-unmitigated label set. Forbidden, and the distinction is fine enough to state
explicitly.**
There is an emergency-management product that puts two versions of the same geography beside each other and
labels them **mitigated** and **unmitigated** — the world with the intervention and the world without it.
This app looks adjacent, because it also shows one geography twice. **It is not the same move.** That app
compares **an intervention against its absence**, and the second panel is a counterfactual someone chose to
build. This app compares **two published emissions pathways**, neither of which is anybody's intervention
and neither of which is a baseline. Nothing here is labelled *mitigated*, *unmitigated*, *with measures* or
*avoided*; nothing frames one side as the good outcome and the other as the bad one; and the app never
attributes the difference between the panes to any action the customer could take. The panes are two
futures, symmetrically labelled, each with its pathway name and vintage.

**6 · The single-address report sheet, and the switchable-definition card. Neither belongs here.**
One product takes **one address**, drops a pin, and answers with a rail of per-peril inset panes — each with
its own published class, its own dashed line to the nearest differing boundary and its own vintage —
assembled into a printable sheet that is structurally prevented from averaging the perils into a grade.
Another product's whole argument is that a **standard is contested**, so it offers competing definitions of
the same measure and shows how much the choice moves the answer. **This app has no address search, no pin
drop, no single-property verdict — and it offers no alternative definitions of anything.** The pathways are
given, published and named by the people who published them; the app reports which one you are standing on
and when that stops mattering. It does not invite the user to prefer a definition.

**The distinguishing axis, restated for the build.** Every sibling above is separated from this app by
**what varies**. One varies severity at a fixed time. One varies nothing and reports today. Two vary
neither and assemble documents. One varies an intervention. **This app varies time and pathway, and nothing
else.** Any control that varies a third thing is evidence the app has drifted into a sibling's territory,
and it should be removed rather than justified.

---

## 2. UI design spec

**Template: `compare-swipe`.** The template fixes the **shape**; §1's research supplies the signature loop,
the theme and the number that is new. The skeleton is inlined below in full — a builder never needs to look
the template id up anywhere.

### 2.0 The rules this design is built under — restated, not referenced

**The category boundaries** are in the scope note above, and every one of them lands somewhere concrete in
this design: the persistent notice bar (analytics-not-record, synthetic register, vintage), the absence of
any write control (analytics only), the absence of any drive-time claim or proximity ring anywhere on
screen (distance only — and this app draws no proximity measure at all), a vintage line instead of a
freshness claim (refresh, not streaming), and team-level views with no per-user row scoping.

**English only.** The app ships **one language**. There is **no `lang-switch` widget**, no `I18nProvider`
Arabic locale, no RTL mirroring, no bilingual field aliases and no bilingual popup or legend labels. Text
direction is **LTR throughout**, and every label, alias, KPI caption, chip, export header and PDF string is
English. This is a product decision, not an oversight — it is carried as an explicit row in the capability
sweep (§2.7) so no later reader mistakes it for one.

**The distinguishing axis.** This app varies **time and pathway, and nothing else**. Any control that
varies a third thing is evidence the app has drifted, and it is removed rather than justified.

### 2.1 Silhouette & signature loop

**Family: Grid** (comparison is the point) — the one silhouette in this suite that shows a single geography
twice. It is recognisable before any colour is seen: a full-bleed map carrying a vertical divider, a slim
horizon rail across the header, and a readout column on the right.

**The signature loop, in one sentence:** *step the horizon and drag the divider — the cells change under a
fixed set of assets, and the readout names how many of them changed class and whether that change is bigger
than the models disagree with each other.*

Three gestures, and the third is the one no free tool has:

1. **Step the horizon** (`←` / `→`, or the rail). Both layer sets advance together to the same 30-year
   climatological window. Nothing else moves.
2. **Drag the divider.** Left of it, pathway A's cells; right of it, pathway B's. The **assets are one
   layer drawn on both sides**, so nothing about the portfolio is hidden by the divider — only the cells
   beneath it change. Assets whose class differs between the two pathways at the current horizon carry a
   **movement ring**, visible on both sides.
3. **Read the rail.** The divergence card names the count and the exposure; the **noise-floor card** puts
   that count next to the 32-model spread inside a single pathway and delivers a verdict in words.

**What the divider is not sold as.** Side-by-side scenario comparison is **not novel** — the NGFS's own
partner tool ships it as a headline feature, the IPCC Atlas ships scenario and warming-level maps, and one
free tool ships a literal swipe divider between two model outputs. The divider here is table stakes and is
presented as such. The product is the **rail**.

### 2.2 The inlined skeleton

**`compare-swipe`, written out.** Two synced map panes **or** one map with a draggable `swipe` divider
between two layer sets; a slim strip holds the per-side legends and a diff KPI; `extentChange` →
`zoomTo`/`panTo` on the sibling, **bidirectional**; the pathway/layer-set control drives `showHide`.
Nothing else in the library has this silhouette.

**This app's realisation of it** (desktop, one `fixed` page):

```
+- HEADER (page.header) ---------------------------------------------------------------------------+
| Climate Scenario Explorer        A |RCP 4.5  .  B |RCP 8.5     variable: annual mean daily max    |
| HORIZON  <  2030 2035 2040 2045 [2050] 2055 2060 2065 2070 2075 2080 2085  >    [theme][share][^] |
|                                  30-year window 2036-2065                                        |
+- NOTICE BAR -- persistent, never the status line ------------------------------------------------+
| Modelled scenarios, not forecasts . LOCA statistical downscaling of CMIP5, production 2016-04-02  |
| . cell 0.0625 deg ~ 6 km, drawn AS CELLS . 32-model ensemble mean . asset register SYNTHETIC,     |
| seed 20260818 . no NGFS pathway is rendered here -- why, in Provenance                            |
+--------------------------------------------------------------+-----------------------------------+
|                                                              |  DIVERGENCE                       |
|   < A . RCP 4.5           ||           B . RCP 8.5 >         |  +-----------------------------+   |
|                           ||                                 |  | 179 of 1,996 assets change  |   |
|   scenario cells, drawn   ||   the SAME cells, the SAME      |  | class at 2050 -- 8.97%      |   |
|   AS CELLS, never smoothed||   breaks, the SAME legend       |  | $0.097 bn of $1.059 bn      |   |
|                           ||                                 |  | first horizon offered where |   |
|   (o) assets -- ONE layer, drawn on both sides, not clipped  |  | any asset differs: 2030     |   |
|   (O) movement ring where the class differs at this horizon  |  | never separate 2030-2085:   |   |
|                           ||                                 |  | 976 assets (48.9%)          |   |
|                  drag the divider <->                        |  +-----------------------------+   |
|                           ||                                 |  NOISE FLOOR                      |
|                           ||                                 |  +-----------------------------+   |
|                           ||                                 |  |         ( 14.7% )           |   |
|                           ||                                 |  | pathway gap 0.503 C against |   |
|                           ||                                 |  | 32-model spread 3.42 C      |   |
|                           ||                                 |  | BELOW THE NOISE FLOOR       |   |
+- SHARED LEGEND -- one swatch set, one break set, both sides -+  +-----------------------------+   |
| [<15 C][15-20][20-25][25-30][>=30]   .   n of N per class    |  PROVENANCE                       |
+--------------------------------------------------------------+  +-----------------------------+   |
| TRAJECTORY -- A and B over every horizon, with the ensemble  |  | source . vintage . pathway .|   |
| spread as a band behind them. Click a horizon -> step to it. |  | ensemble . cell . window .  |   |
|                                                              |  | break set . seed            |   |
|                                                              |  +-----------------------------+   |
|                                                              |  MOVERS AT THIS HORIZON (table)   |
+--------------------------------------------------------------+-----------------------------------+
```

**Phone / small.** The `splitter` collapses to a `column`: the divider map first at 60 vh, then the shared
legend, then the rail's cards stacked (divergence → noise floor → provenance → movers), then the
trajectory. The horizon rail becomes a full-width stepper pinned under the header. Nothing is dropped —
the rail is the product, so it must survive the collapse.

**Why the divider rather than two panes.** Both are inside the template. The divider wins here because the
**assets are identical on both sides**: a divider over one shared asset layer hides nothing about the
portfolio and changes only the cells beneath it, which is exactly the comparison being made. Two panes
would draw the same 1,996 assets twice and halve the map area for no gain. (Two panes remain the named
fallback in §5 if the swipe surface cannot be composed on the target path.)

### 2.3 The `AppLayout` sketch

Registry widgets and manifest config keys only. Widget ids are the connection endpoints in §2.6.

```jsonc
{
  "version": "1",
  "theme": { /* §2.4 */ },
  "splash": {
    "title": "Climate Scenario Explorer",
    "body": "Two published emissions pathways over one portfolio. Modelled futures, not forecasts. The register on this map is synthetic and labelled.",
    "dismissible": true, "once": true
  },
  "pages": [{
    "id": "compare", "type": "fixed",
    "header": { "kind": "column", "gap": 4, "children": [
      { "kind": "row", "gap": 12, "children": [
        { "kind": "widget", "widget": { "id": "title", "type": "text",
            "props": { "content": "Climate Scenario Explorer", "as": "h3" } } },
        { "kind": "widget", "widget": { "id": "pathway-a", "type": "text",
            "props": { "content": "A - RCP 4.5 - LOCA, production 2016-04-02" } } },
        { "kind": "widget", "widget": { "id": "pathway-b", "type": "text",
            "props": { "content": "B - RCP 8.5 - LOCA, production 2016-04-02" } } },
        { "kind": "widget", "widget": { "id": "variable", "type": "menu",
            "props": { "items": [
              { "label": "Annual mean daily maximum temperature (C)" },
              { "label": "Extreme heat days - withheld, threshold not retrievable (T13)" } ] } } },
        { "kind": "widget", "widget": { "id": "theme-toggle", "type": "theme-switch",
            "props": { "initial": "light" } } },
        { "kind": "widget", "widget": { "id": "share", "type": "share",
            "props": { "title": "Share this reading" } } },
        { "kind": "widget", "widget": { "id": "export-btn", "type": "button",
            "props": { "label": "Export this comparison", "variant": "primary" } } }
      ]},
      { "kind": "views", "nav": "slides", "views": [
        { "id": "h2030", "title": "2030",
          "content": { "kind": "widget", "widget": { "type": "text",
            "props": { "content": "2030 - 30-year window 2016-2045" } } },
          "mapState": { "definitionExpression": {
            "cells-a": "horizon = 2030", "cells-b": "horizon = 2030", "assets": "horizon = 2030" } } },
        /* ... 2035 2040 2045 2050 2055 2060 2065 2070 2075 2080 ... */
        { "id": "h2085", "title": "2085",
          "content": { "kind": "widget", "widget": { "type": "text",
            "props": { "content": "2085 - 29-year window 2071-2099 - TRUNCATED, the series ends 2099" } } },
          "mapState": { "definitionExpression": {
            "cells-a": "horizon = 2085", "cells-b": "horizon = 2085", "assets": "horizon = 2085" } } }
      ]}
    ]},
    "root": { "kind": "column", "gap": 0, "children": [
      { "kind": "widget", "widget": { "id": "notice", "type": "text", "props": {
          "content": "Modelled scenarios, not forecasts . LOCA statistical downscaling of CMIP5, production 2016-04-02 . cell 0.0625 deg ~ 6 km, drawn as cells . 32-model ensemble mean . asset register SYNTHETIC, seed 20260818 . no NGFS pathway is rendered here" } } },
      { "kind": "splitter", "orientation": "h", "sizes": [72, 28], "minSizes": [45, 18],
        "responsive": { "small": { "kind": "column" } },
        "children": [
          { "kind": "column", "gap": 0, "children": [
            { "kind": "widget", "widget": { "id": "compare-surface", "type": "swipe",
                "props": { "initial": 50 } } },
            { "kind": "widget", "widget": { "id": "shared-legend", "type": "legend",
                "props": { "title": "Annual mean daily maximum temperature (C)",
                           "interactive": true, "visibleOnly": true } } },
            { "kind": "widget", "widget": { "id": "trajectory", "type": "chart",
                "props": { "charts": [ { "kind": "line",
                  "title": "Both pathways at every horizon, with the 32-model spread behind them" } ] },
                "dataSource": { "layerId": "trajectory-series" } } }
          ]},
          { "kind": "panel", "dock": "right", "title": "Reading", "width": 380,
            "minWidth": 300, "maxWidth": 560, "children": [
            { "kind": "card", "children": [
              { "kind": "widget", "widget": { "id": "kpi-moved", "type": "kpi",
                  "props": { "label": "Assets changing class at this horizon", "unit": "of 1,996",
                             "stat": { "field": "asset_id", "op": "count" } },
                  "dataSource": { "layerId": "assets", "where": "class_a <> class_b" } } },
              { "kind": "widget", "widget": { "id": "kpi-exposure", "type": "kpi",
                  "props": { "label": "Exposure on the move", "unit": "USD",
                             "stat": { "field": "exposure_usd", "op": "sum" } },
                  "dataSource": { "layerId": "assets", "where": "class_a <> class_b" } } },
              { "kind": "widget", "widget": { "id": "kpi-never", "type": "kpi",
                  "props": { "label": "Never separate, 2030-2085", "unit": "of 1,996",
                             "stat": { "field": "asset_id", "op": "count" } },
                  "dataSource": { "layerId": "assets", "where": "ever_moves = 0" } } }
            ]},
            { "kind": "card", "children": [
              { "kind": "widget", "widget": { "id": "noise-floor", "type": "gauge",
                  "props": { "label": "Pathway gap as % of the 32-model spread", "size": 140,
                             "thresholds": [50, 100],
                             "stat": { "field": "gap_pct_of_spread", "op": "max" } },
                  "dataSource": { "layerId": "trajectory-series" } } },
              { "kind": "widget", "widget": { "id": "noise-verdict", "type": "text", "props": {
                  "content": "At 100% the two pathways would differ by as much as the models inside one pathway disagree with each other. Below it, the difference between the pathways is not distinguishable from model spread." } } }
            ]},
            { "kind": "card", "title": "Provenance", "children": [
              { "kind": "widget", "widget": { "id": "provenance", "type": "text", "props": {
                  "content": "Source . vintage . pathway pair . ensemble . cell size . climatological window . class breaks . register seed. Every line travels into the export." } } }
            ]},
            { "kind": "widget", "widget": { "id": "movers", "type": "table",
                "props": { "oidField": "asset_id",
                           "columns": ["asset_id","county","exposure_usd","class_a","class_b","cell_id"] },
                "dataSource": { "layerId": "assets", "where": "class_a <> class_b" } } },
            { "kind": "widget", "widget": { "id": "cell-detail", "type": "feature-info",
                "props": { "title": "This cell", "emptyText": "Click a cell or an asset." } } }
          ]}
        ]}
    ]}
  }],
  "connections": [ /* §2.6 */ ]
}
```

> **`swipe` takes React nodes, not layout nodes.** `swipe.props.left` / `.right` are `ReactNode`, so the
> compare surface is composed on the **React `<StrataApp>` path** (§5): `left` and `right` are two
> `<StrataMap>` instances, each with its own store — one holding `cells-a` + `assets`, the other
> `cells-b` + `assets`. This is a real limit of the JSON-authored path and is harvested in §7, with the
> two-`map`-widgets-inside-a-`splitter` fallback named there.
### 2.4 `ThemeSpec` and its measured contrast

**Visual character, in two sentences.** A quiet instrument for someone who has to defend a number: white
paper, one navy accent, generous type, no colour that argues. The only saturated colour on screen belongs
to the **data** — a single perceptually-uniform ramp shared by both sides of the divider — because the one
thing this app must never do is code one pathway as good and the other as bad.

```jsonc
"theme": {
  "mode": "light",
  "colors": {
    "primary":   "#1f5fa8",
    "secondary": "#4f5b70",
    "success":   "#1f6b45",
    "info":      "#0f6f8c",
    "warning":   "#8a5a00",
    "danger":    "#a3231f",
    "light":     "#f7f8fa",
    "dark":      "#16202c"
  },
  "fonts": { "scale": "spacious" },
  "variables": {
    "--strata-radius-md": "6px",
    "--strata-motion-base": "160ms",
    "--strata-elevation-1": "0 1px 2px rgba(22,32,44,.08)"
  },
  "basemap": { "follow": true, "light": "osm", "dark": "osm-dark" }
}
```

- **`mode: "light"`, deliberately.** This app's output is screenshotted into disclosure drafts and read
  beside printed standards; a light instrument survives that trip. Dark stays first-class through
  `theme-switch`, whose `initial` is set to `"light"` so the two agree at load, and the basemap follows
  (OpenStreetMap `osm` ↔ `osm-dark`, the catalog pair) so a light UI never sits on a dark basemap.
- **Data colours are identical in both modes.** The cell ramp is the shipped 5-class
  `SEQUENTIAL.viridis` — `#440154 · #3b528b · #21918c · #5ec962 · #fde725` — chosen because it is
  perceptually uniform, colour-blind safe, and carries no good/bad reading. **Both sides of the divider use
  the same ramp, the same five breaks and the same legend.** A comparison whose sides are classified
  independently is not a comparison.
- **Pathway identity is carried by the label and the divider, never by colour.** No pathway gets a hue.
- **The movement ring** on a moved asset is a `1.5 px` outline in `--strata-dark` (light mode) /
  `--strata-fg` (dark mode) — a shape difference, not a colour difference, so it survives both modes and
  greyscale printing.

**Measured contrast** (WCAG 2.1 relative luminance, computed 2026-08-18; every informational state must
clear **4.5:1** in both modes):

| Role | Light hex | on app `#f7f8fa` | on panel `#ffffff` | Dark hex | on app `#0f141b` | on panel `#161d26` |
|---|---|---|---|---|---|---|
| `fg` / text | `#16202c` | **15.47** | **16.44** | `#e6ecf5` | **15.56** | **14.28** |
| `secondary` / muted | `#4f5b70` | **6.45** | **6.86** | `#9aa8bd` | **7.67** | **7.04** |
| `primary` | `#1f5fa8` | **6.06** | **6.44** | `#6fa8e8` | **7.43** | **6.82** |
| `info` | `#0f6f8c` | **5.38** | **5.72** | `#57bcd8` | **8.44** | **7.75** |
| `warning` | `#8a5a00` | **5.58** | **5.93** | `#e0a94a` | **8.75** | **8.03** |
| `danger` | `#a3231f` | **7.01** | **7.45** | `#ef8a86` | **7.61** | **6.99** |
| `success` | `#1f6b45` | **6.09** | **6.47** | `#63c295` | **8.52** | **7.82** |

**Worst informational state: 5.38:1** (light `info` on the app background). Every row clears 4.5:1 in both
modes. `border` (`#d8dee8` light, `#27313f` dark) is a non-text separator at 1.35 / 1.29 and is not an
informational state; it never carries meaning on its own.

### 2.5 The number that is NEW — and it is not the divider

The divider is table stakes. What no product read in §1.0e can state is **the horizon, named, with a count
attached, computed over the customer's own register inside the customer's own network — and set against
the model spread so the count means something.**

The figures below are **not illustrative**. They are the measured output of §4 over the seeded register
(seed `20260818`, 1,996 assets, `tasmax`, 30-year climatological windows, five shared breaks):

> **"Across 1,996 assets, RCP 4.5 and RCP 8.5 already place 87 of them (4.36 %) in different temperature
> classes at 2030 — the first horizon this app offers — rising to 530 (26.55 %) by 2085. But at no horizon
> does the difference between the two pathways exceed the disagreement between the 32 models inside either
> pathway. It reaches 5.4 % of that spread at 2030 and 47.9 % at 2085, and never crosses it in a single one
> of the 10,667 California cells. There is no horizon at which this pathway pair is distinguishable from
> model noise for this portfolio, and 976 assets (48.9 %) never change class at all."**

Four derived quantities, none obtainable from any product in §1.0e:

- **The divergence horizon** — the first horizon at which any asset changes class between the pathways.
  Free tools cannot state it because they hold no register; commercial tools do not state it because their
  product is a per-asset metric at a horizon *you* choose, and choosing is the customer's problem.
  **Measured here: 2030 — the earliest horizon offered, which is itself the finding** (see the next row for
  why that is not the alarming reading it looks like).
- **The noise floor** — the pathway gap expressed as a percentage of the same-pathway 32-model spread.
  This is the quantity that turns a class-movement count from a number into evidence, and **nothing read in
  §1.0e publishes it**. Measured here it never reaches 50 %.
- **The agreement floor** — the span over which the pathway choice is immaterial for this book. On this
  substrate the honest answer is *the whole published horizon, once the spread is accounted for*, and that
  is directly usable as IFRS S2 ¶22(b) evidence for a horizon selection. It is also the half no vendor has
  any incentive to report, because a vendor's business is the difference.
- **The never-separates count** — assets in cells where the pathways do not diverge within the published
  horizon at all. Reporting the gap rather than filling it is the honest move and the one a preparer can
  cite. Measured here: **976 of 1,996**, carrying **$0.502 bn of $1.059 bn**.

All four are **derived from state, never asserted**, and all four travel into the export carrying the
pathway names, the release vintage, the substrate and its cell size, the climatological window, the
ensemble, the break set and the register seed.

> **The class-movement count is break-sensitive and is not monotonic — say so on screen.** Measured: with
> fixed breaks the moved-cell share runs 3.45 % → 4.67 % → 6.14 % → 8.20 % … 30.93 % over 2030→2085 for
> `tasmax`, but for `exheat` it runs 30.55 % (2040) → **24.97 %** (2045) → 24.63 % (2050) → 31.44 % (2055)
> — because both pathways can cross a break together. The rail therefore always shows the **continuous gap
> in °C beside the count**, and the legend always prints the break set. A count without its breaks is not a
> reproducible number.

### 2.6 The connections table

Floor is 3; this ships **twelve**, all on **shipped** emitters (`extentChange`, `categorySelect`,
`rowSelect`, `filterChange`, `featureSelect`, `buttonClick`). Every widget with an id participates.

| # | from | trigger | to | action | options | The user-visible behaviour |
|---|---|---|---|---|---|---|
| 1 | `map-a` | `extentChange` | `map-b` | `panTo` | — | Pan or zoom the left side and the right side follows. Nobody compares two maps looking at different places. |
| 2 | `map-b` | `extentChange` | `map-a` | `panTo` | — | And the same in reverse — **the sync is bidirectional or it is a bug**. |
| 3 | `shared-legend` | `categorySelect` | `map-a` | `filter` | `{layerId:"cells-a"}` | Click a temperature class in the shared legend and pathway A's cells outside it are filtered out with a real `definitionExpression` — hidden, not faded. |
| 4 | `shared-legend` | `categorySelect` | `map-b` | `filter` | `{layerId:"cells-b"}` | The identical filter lands on pathway B in the same frame. One legend, one break set, one action — the panes can never drift apart. |
| 5 | `shared-legend` | `categorySelect` | `movers` | `filter` | — | The movers table narrows to that class, so "who moved *into* 25–30 °C" is one click. |
| 6 | `movers` | `rowSelect` | `map-a` | `zoomTo` | `{layerId:"assets"}` | Click an asset row: both maps fly to **that record**. Click it again and the selection releases — the highlight clears and the popup closes. |
| 7 | `movers` | `rowSelect` | `map-b` | `zoomTo` | `{layerId:"assets"}` | The right side flies with it, so the asset is under the divider and the class change is visible by dragging. |
| 8 | `movers` | `rowSelect` | `map-a` | `flash` | `{layerId:"assets"}` | A brief flash so the eye finds the point among 1,996. |
| 9 | `map-a` | `featureSelect` | `cell-detail` | — (source-tracked) | — | Clicking a cell fills the detail card: cell id, both pathway values, both classes, the spread, the window and the vintage. **Never a per-asset projection — always "this asset falls in a cell where…".** |
| 10 | `trajectory` | `categorySelect` | `map-a` | `filter` | `{layerId:"cells-a"}` | Click a horizon on the trajectory chart and the whole app steps to it — the chart is a second route into the same axis, not a second axis. |
| 11 | `trajectory` | `categorySelect` | `map-b` | `filter` | `{layerId:"cells-b"}` | Both sides step together. |
| 12 | `export-btn` | `buttonClick` | `map-a` | `export` | — | Exports the current reading: both pathway names with the LOCA production date, the substrate and cell size, the climatological window, the ensemble, the break set, the counts, the noise-floor percentage and the register seed. **The provenance strip is part of the export, not a screen decoration.** |

**Deep link.** `share` reads store state, so a pathway/horizon/class reading round-trips as a URL with no
connection needed. `filterChange → setUrlParam` is the named fallback if `share` cannot see the horizon
that the `views` `mapState` applied.

**Keyboard.** `←`/`→` step the horizon (the signature dimension) · `L` layers · `B` basemap · `G` legend ·
`F` fit · `Esc` unwinds one thing at a time — one popup layer per press (`@strata/map-controls` 1.0.3: the export
sheet or the splash first, then the map popup on the next press), then an open Layers / Basemap drawer, then the app's own steps: clear the legend class first, only then
release the selected asset. The map chrome is the standard map-controls cluster, always on and fixed
top-right (zoom in · zoom out · home | layers · basemap · legend · full screen), mounted once with pane B as
its secondary map — one `setStyle` per pane on a basemap change, and the layer list's order and
transparency written to both panes; its drawers are **resizable** (the library grip, 260–520 px by drag or
arrow key; the dragged width is session state). The divider is draggable **and** arrow-key operable, and the rail panel's grip takes `←`/`→` with
`Shift` for a bigger step.

### 2.7 Capability sweep — every major capability, used or refused with a reason

| Capability | Where this design uses it — or why it does not |
|---|---|
| **`map`** | Two instances, one per pathway layer set, inside the `swipe` surface. |
| **`swipe`** | **The compare surface itself** — the template's signature. `initial: 50`. |
| **`legend`** | **One** shared legend, `interactive: true`, driving both panes (connections 3–4). `props.layers` deliberately **omitted** so it reads the store live. |
| **`kpi`** | Three, all `stat`-bound to the `assets` source: moved, exposure on the move, never-separates. Recompute on filter with no wiring. |
| **`gauge`** | The **noise-floor** dial — pathway gap as % of the 32-model spread, `thresholds: [50,100]`. The single most important widget on the page. |
| **`table`** | The movers list, source-bound with `where: "class_a <> class_b"`, adopt/release on row click. |
| **`chart`** | The trajectory line — both pathways at every horizon with the spread as a band, and a second route into the horizon axis. |
| **`feature-info`** | The cell detail card, tracking the bound source's selection. |
| **`text`** | Title, pathway labels, the persistent notice bar, the noise-floor verdict, the provenance strip. |
| **`menu`** | The variable selector — one enabled entry and one **visibly withheld** entry naming its reason (T13). A withheld option that says why is an honesty surface. |
| **`button`** | Export. |
| **`share`** | Deep link + embed snippet for a pathway/horizon reading. |
| **`theme-switch`** | `initial: "light"`, matching `theme.mode`, so the basemap pairing is correct at load. |
| **`views` + `mapState`** | **The horizon stepper** — `nav: "slides"`, one view per horizon, each applying `definitionExpression` to all three layers. This is how the axis is authored declaratively. |
| **`splitter`** | Map column vs reading rail, `sizes [72,28]`, resizable, collapsing to a `column` at `small`. |
| **`panel`** | The reading rail, `dock: "right"`, `width 380`, `minWidth 300`, `maxWidth 560` — a starting width, not a fixed one. |
| **`card`** | Groups the rail into divergence / noise floor / provenance. |
| **`window`** | **Not used** — nothing here is a modal decision. A dialog would interrupt a reading that is meant to be continuous. |
| **`accordion`** | **Not used** — the rail has four cards and they must all be visible at once; hiding one hides half the argument. |
| **Scroll pages / multi-page** | **Not used** — one question, one screen. A second page would be a second product (§2.8). |
| **App-shell `header` / `footer` / `splash`** | `header` carries the title, the pathway labels, the variable selector and the horizon rail. `splash` carries the modelled-not-forecast and synthetic-register statement `once`. **No `footer`** — the persistent notice bar already owns that job and two permanent bands would compete. |
| **Animation (`animate`, `animateOptions`, `autoPlay`)** | `animate: "fade"` with a short duration on the rail cards only. **`autoPlay` is refused**: a self-running walk through horizons would make an argument for the reader instead of letting them step it, and this app's entire value is that a human chose the horizon. |
| **Connections matrix (`trigger` → `action`)** | Twelve live connections (§2.6) across `extentChange`, `categorySelect`, `rowSelect`, `featureSelect`, `buttonClick` → `panTo`, `filter`, `zoomTo`, `flash`, `export`. |
| **DataSource linking (`sourceId` / `layerId` / `fromWidget`)** | The whole rail is source-linked to `assets` and `trajectory-series`, so the KPIs, the gauge and the table recompute on every horizon step and every legend click with **no per-widget wiring**. |
| **`@strata/processing` — buffer / hexbin / hotspot / overlay** | **Not used.** Buffer would be a proximity claim this app makes none of; hexbin/hotspot would re-bin a published model grid into a shape the publisher never produced, which is the smoothing this design exists to refuse. Point-in-cell assignment is a build-time join, not a runtime analysis. |
| **`weighted-overlay`** | **Not used** — combining perils into one score is another product's job, and this app is explicit that it publishes no combined score and no per-asset verdict. |
| **`analysis` widget** | **Not used** — every derived quantity is precomputed at build time and travels with its provenance; a runtime Turf run would produce a number with no vintage attached. |
| **`plugin-search`** | **Not used** — there is no address search and no pin drop here. A single-address answer is a different product, and adding a search box would invite one. |
| **`plugin-routing` / isochrones** | **Not used, and structurally excluded.** No routing engine is named, so no drive-time claim exists anywhere on screen or in any export. |
| **`plugin-timeslider`** | **Not used.** The time axis here is **12 discrete climatological windows**, not a continuous date field; a slider would imply the app can be scrubbed to 2043, and it cannot. The `views` stepper says the truth about the axis. |
| **`status-bar`** | Used, bottom-right, for coordinates / zoom / CRS. It carries **no caveat** — every lasting statement is in the notice bar, because load progress overwrites a status line and the caveat never reaches anyone. |
| **`export` / `print`** | Connection 12. The export carries the full provenance strip. |
| **Atlas / report** | **Not used** — an atlas is one page per feature and this app's unit is the portfolio; a feature report would be a per-asset verdict, which this app refuses to issue. |
| **Arcade (`valueExpression`)** | **Not used in the renderer.** The class of a cell is a precomputed field with a recorded break set; deriving it in Arcade at draw time would put the classification somewhere the export cannot cite. |
| **Structured theme (roles, type scale, motion, states)** | Fully used — §2.4, one `primary` hex, `fonts.scale: "spacious"`, motion tokens, and the injected state stylesheet for hover/active/focus. |
| **`theme.basemap` follow** | `follow: true`, `osm` ↔ `osm-dark` (the catalog's keyless pair; the cells are drawn at 0.92 opacity, so a quieter ground would change nothing), so flipping the theme never leaves a light UI on a dark basemap. |
| **`refreshIntervalSeconds` / `timer → refresh`** | **Not used, deliberately.** Scenario vintages move on a multi-year cycle; a refresh timer on this data would imply a freshness that does not exist. The app states its vintage instead. |
| **Editing / `applyEdits` / write-back** | **Not used and out of scope** — analytics only until the auth/editing release. There is no writable authenticated ESRI backend named in this recipe, so there is no write path to degrade from. |
| **i18n / bilingual** | **Deliberately not used: English-only product decision.** No `lang-switch`, no Arabic locale, no RTL mirroring, no bilingual aliases or labels. LTR throughout. |
| **`data-actions`** | **Not used** — the only action on a selection here is "look at it under the other pathway", which is the divider, not a menu. |
| **`bookmarks`** | **Not used** — a saved viewpoint without a saved horizon and pathway is a misleading bookmark; `share` saves the whole reading instead. |
| **`add-data`** | **Not used** — this app's substrate is fixed and its provenance is the product; a user-added layer would appear in an export with no vintage. |
| **`measure` / `draw`** | **Not used** — nothing here is measured on screen, and a sketch would suggest a spatial selection this app does not offer. |

### 2.8 Sibling devices this design must not rebuild — stated as devices, so this file stands alone

Each names a surface that exists elsewhere in the library. None may be rebuilt here.

**1 · The return-period ladder. Forbidden.** A stepped **severity** control sized as a primary header
control, `←`/`→` from the keyboard, moving a whole portfolio through the severity rungs a publisher
actually published, with a band-change counter and a per-asset **decomposition card** naming which peril
contributed what, on which layer, of which vintage. **This app ships no return-period control of any kind
and no per-asset score decomposition.** That product varies severity at a single point in time and never
varies time or pathway; this one varies time and pathway and never varies severity. Two axes, two apps.
If the horizon stepper here ever gains a severity dimension, the two products have collapsed.

**2 · The brushable chip-row cross-filter over a chart rail, reporting a present-day portfolio total.
Forbidden — and so is the present tense.** A rail of brushable charts beside a hero map where brushing
re-scopes the map and every sibling chart, filters stack into a visible chip row with a per-chip `×` and a
Clear-all, and the headline is a portfolio total of value inside a published hazard zone. **This app ships
no chip-row cross-filter**, and more importantly **renders no present-day hazard zone at any point, on any
surface, in any export.** It is entirely about futures. A "current conditions" pane on one side of the
divider would be that product wearing this one's chrome.

**3 · The completeness rack. Forbidden.** A regulator-facing scrolling narrative whose spine is a
framework's line items, with a pinned map stage changing state as each section scrolls into view and a
sticky counter deriving *"14 of 21 evidenced · 3 missing · 4 not coverable"* from state. **This app builds
no such rack and counts no requirements.** The relationship runs one way and is designed for: scenario
comparison is that product's single **input** and this product's whole **output** — that app should be
able to embed or link one figure from here, with its provenance, and must never rebuild the comparison.
Correspondingly this app grows no coverage counter, no requirement list, and no surface implying it
evidences a framework.

**4 · The accumulating evidence tray. Forbidden.** A board-facing product whose signature is a tray
~360 px wide that survives navigation between evidence surfaces: add a figure, write the claim it supports,
drag to reorder, and a running readout flags *"6 figures · 2 claims unsupported"* before export. **This app
has no tray, no claim authoring and no pack composition.** Its export is a **single comparative reading**,
not a document a person assembles. (The reading rail is 380 px and looks adjacent — it is not a tray: it
accumulates nothing, survives no navigation, and holds no user-authored text.)

**5 · The mitigated-versus-unmitigated label set. Forbidden, and the distinction is fine enough to state
explicitly.** An emergency-management product puts two versions of the same geography beside each other and
labels them **mitigated** and **unmitigated** — the world with the intervention and the world without it.
This app looks adjacent because it also shows one geography twice. **It is not the same move.** That app
compares an intervention against its absence, and the second panel is a counterfactual someone chose to
build. This app compares **two published emissions pathways**, neither of which is anybody's intervention
and neither of which is a baseline. Nothing here is labelled *mitigated*, *unmitigated*, *with measures* or
*avoided*; nothing frames one side as the good outcome; and the app never attributes the difference between
the panes to any action the customer could take. The panes are two futures, symmetrically labelled, each
with its pathway name and its release vintage. **This is why the cell ramp is a single shared
perceptually-uniform scale and neither pathway is given a hue of its own.**

**6 · The single-address report sheet, and the switchable-definition card. Neither belongs here.** One
product takes one address, drops a pin, and answers with a rail of per-peril inset panes — each with its
own published class, its own dashed line to the nearest differing boundary and its own vintage — assembled
into a printable sheet structurally prevented from averaging the perils into a grade. Another product's
whole argument is that a **standard is contested**, so it offers competing definitions of the same measure
and shows how much the choice moves the answer. **This app has no address search, no pin drop, no
single-property verdict — and it offers no alternative definitions of anything.** The pathways are given,
published and named by the people who published them; the app reports which one you are standing on and
whether that stops mattering. It does not invite the user to prefer a definition.

---

## 3. Data sources

**What changed, and why.** The specified build-on line was *"NGFS Phase 5 scenario data + IPCC CMIP6 SSP
layers."* Probed on 2026-08-18, **neither half survives as specified**:

- **NGFS cannot be obtained or redistributed** (T1), and the **physical-risk basis of the phase it names
  has been retracted** (T2). It is not in this app's data model at all — the app **prints that it renders
  no NGFS pathway, and why**. That statement is a feature: a preparer who has been told to disclose against
  NGFS needs to know that the physical half of the current phase is withdrawn.
- **CMIP6 SSPs for California exist** — LOCA2-Hybrid at **3 km**, CC BY 4.0, anonymous — but only as **Zarr
  object stores** with **blosc/lz4** chunks (T19) whose **per-pathway ensembles are not comparable as
  published** (T18: 33 model-members for SSP2-4.5 against 62 for SSP3-7.0 and 34 for SSP5-8.5, with a
  different model missing from each). Comparing them without first fixing a common model set compares
  *who is in the ensemble*, not the forcing.
- **The one substrate that is served as cells, keyless, CORS-open and bulk-downloadable** is the classic
  Cal-Adapt LOCA raster API: **CMIP5, LOCA statistical downscaling, production 2016-04-02, 0.0625° ≈ 6 km,
  RCP 4.5 and RCP 8.5, 32-model ensemble with min/mean/max published as separate series.** The app ships on
  it, prints the family in the persistent notice, and §5 names the CMIP6 upgrade with its measured cost.

**Sovereignty.** Every source below is a **build-time** download. The shipped app makes **no runtime call to
any public host** — the entire scenario substrate for two pathways × 12 horizons × three ensemble
statistics is **564 GeoTIFFs at ~83 KB each ≈ 47 MB**, measured. That is the whole sovereignty argument,
with a number attached: the app is holdable inside a bank's network by construction, and nothing about it
needs an exception from a security review.

| # | Role | Authority | Endpoint | Fields used | Vintage | The trap |
|---|---|---|---|---|---|---|
| 1 | **Pathway A cells** — `cells-a` | California Energy Commission, Cal-Adapt (LOCA downscaling by Scripps/UCSD) | `https://api.cal-adapt.org/api/rstores/tasmax_year_{ens}_rcp45_{year}/` → the `image` GeoTIFF | raster band (K) → derived `cell_id`, `lon`, `lat`, `horizon`, `value_c`, `class`, `ens_min_c`, `ens_max_c`, `spread_c` | LOCA production **2016-04-02**; series 2006–2099 | **T5** — the API's `event` field reads `2006-01-01` on **every** raster in the series. The horizon exists only in the slug. Parse the year from the slug; never sort or label by `event`. |
| 2 | **Pathway B cells** — `cells-b` | as above | `…/rstores/tasmax_year_{ens}_rcp85_{year}/` | as above | as above | **T10** — pathway coverage is asymmetric at the top of the range. `HadGEM2-CC` publishes a **2100** raster under RCP 8.5 and **404s** under RCP 4.5. The app's horizon set stops at **2085** and its last window is **truncated to 2071–2099**, stated on screen. |
| 3 | **Ensemble spread** — feeds `spread_c` on both cell layers and `trajectory-series` | as above | `…/rstores/tasmax_year_ens32min_{scen}_{year}/` and `…_ens32max_…` | raster band (K) | as above | **T16** — the spread is **larger than the pathway gap at every horizon**. A design that showed the gap without the spread would report model noise as a scenario finding. The spread is not optional decoration; it is the denominator of the app's headline. |
| 4 | **Cell footprint** | derived from the raster affine, **not** from the published grid layer | origin `(-124.5625, 43.75)`, `xpixsize 0.0625`, `ypixsize -0.0625`, 179 × 195, EPSG:4326 | `cell_id` = `"{lat:.5f},{lon:.5f}"` | with #1 | **T12** — the published `…/api/locagrid/` layer is **not a faithful footprint of the raster**: 26,517 polygons against 26,518 non-nodata cells, and at 41.46875 °N two raster cells (−116.28125, −116.21875) have no polygon while one polygon (−116.25) has no cell. Derive the boxes from the affine; do not join to `locagrid`. |
| 5 | **Trajectory series** — `trajectory-series` | derived at build time from #1–#3 | build artefact, one GeoJSON feature per horizon (12), `visibility: false` | `horizon`, `window`, `n_years`, `gap_c`, `spread_c`, `gap_pct_of_spread`, `cells_moved`, `cells_pct`, `assets_moved`, `assets_pct`, `exposure_moved_usd` | derived 2026-08-18 | **T15** — `cells_moved` is **break-sensitive and not monotonic**: both pathways can cross a shared break together, so the count can fall while the gap rises. Always render `gap_c` beside it and always print the break set. |
| 6 | **Asset register** — `assets` | **PROPRIETARY LANE — SYNTHETIC, seeded, labelled on screen** | generated; anchored to CFPB/FFIEC HMDA 2023 originations per county, `https://ffiec.cfpb.gov/v2/data-browser-api/view/aggregations?years=2023&counties={fips}&actions_taken=1` | `asset_id`, `county`, `county_fips`, `exposure_usd`, `cell_id`, `horizon`, `value_a_c`, `value_b_c`, `class_a`, `class_b`, `ever_moves` | HMDA **2023**; generated 2026-08-18, **seed `20260818`** | **T21** — the aggregation endpoint **silently ignores an unsupported `variables` parameter and returns the ungrouped total at HTTP 200**, so **there is no published LTV distribution behind it**. The register therefore carries **no LTV and no valuation** — only an exposure amount equal to the county's published mean origination. Any LTV would be an assumption dressed as an anchor. |
| 7 | **Reporting geography** | U.S. Census Bureau, TIGERweb | `https://tigerweb.geo.census.gov/arcgis/rest/services/TIGERweb/tigerWMS_ACS2022/MapServer/78` (counties) · `/6` (tracts) | `GEOID`, `STATE`, `BASENAME`, `NAME` | *"January 1, 2022 vintage"*, stated in the layer description | **T23** — `objectIdField` is **`null`** in the layer document (bind read-only, read `objectIdFieldName` from the query response), and the **OPTIONS preflight returns 200 with no `Access-Control-Allow-Origin`** — a simple GET succeeds, a preflighted one fails. Keep requests simple, or use the bulk ZIPs. |
| 8 | **Reporting geography — the on-prem alternative** | Cal-Adapt Analytics Engine, `cadcat` (CC BY 4.0) | `https://cadcat.s3.amazonaws.com/parquet/ca_counties.parquet` (4,244,321 bytes) · `ca-census-tracts.parquet` (49,488,754 bytes) | `NAME`, `geometry` (WKB, EPSG:4326) | catalog last modified **2026-08-13** | **T20** — the counties GeoParquet carries **only `NAME` and `geometry`** — **no FIPS code**. Joining a FIPS-keyed book to it is a **string match on names carrying the `" County"` suffix** (`"Yuba County"`, `"Alameda County"`). Prefer #7 when a code join is needed. |
| — | **NGFS pathways** | Network for Greening the Financial System / IIASA | **NOT USED — the lane renders empty with its citation** | — | Phase V, 5 Nov 2024 | **T1 + T2** — unreachable and redistribution-restricted, and the Phase V physical-risk basis is retracted. The app **says so on screen**; it does not silently substitute another pathway under an NGFS name. |
| — | **CMIP6 / SSP at 3 km** | Scripps/UCSD LOCA2-Hybrid via `cadcat` (CC BY 4.0) | `s3://cadcat/loca2/ucsd/{model}/{ssp}/{member}/day/{var}/d03/` — anonymous, HTTP 200 | — | Fifth California Climate Assessment | **T18 + T19** — named as the **upgrade path in §5, not shipped**. Ensembles are not comparable as published (33 / 62 / 34 model-members) and the stores are blosc/lz4 Zarr requiring a Python ingest. Neither is a blocker; both are work, and work with a number on it belongs in a plan, not in a footnote. |

**Licence and required citation.**

- **`cadcat` (LOCA2, WRF, the GeoParquet boundaries): CC BY 4.0**, stated in the bucket's own README —
  *"All p\[r\]oducts provided on cadcat are CMIP6 products, or are derived from CMIP6 products. As such they
  are made available under the CC BY 4.0 License."* Attribution is therefore **mandatory** and appears in
  the provenance strip and in every export.
- **The classic Cal-Adapt LOCA raster API has no retrievable licence or terms page** (T13):
  `cal-adapt.org/terms-of-use`, `/about`, `/data` and `/guidance` all resolve to `/404.html` and are served
  with **HTTP 200**. **Redistribution rights for the CMIP5 LOCA rasters must be cleared with the California
  Energy Commission before the derived cells ship inside a customer's deployment.** This is recorded as an
  open item in §7, not waved through — an on-prem product that redistributes a dataset needs the right to.
- **TIGERweb**: `Source: U.S. Census Bureau` — US federal, public domain.
- **CFPB/FFIEC HMDA**: US federal, public domain; used at build time only.

**What is synthetic and what is measured — the line, stated so it cannot blur.** The **scenario data is
real**: every cell value, every class and every spread figure traces to a published raster with a
production date. The **asset register is synthetic**: 1,996 positions allocated across the 58 California
counties **in proportion to published HMDA 2023 origination counts**, each given an exposure equal to its
county's **published mean origination amount**, then placed in a uniformly-drawn LOCA cell whose centre
falls inside that county, under seed `20260818`. The counts come from published *figures*; the geometry is
only the container. **No synthetic number is ever mixed into a measured one** — the rail shows *"179 of
1,996 (synthetic register)"* and *"875 of 10,667 cells (measured)"* as two separate readings, never summed.

---

## 4. Verify — the commands and their literal responses

All probes run **2026-08-18**. Every response below is literal output, not a summary. Traps are numbered
`T1 … T23` and are cited by §2, §3, §5, §6 and §7.

### 4.1 The designated pathway source — it disqualifies itself twice

```
$ curl -sL -w "\nFINAL=%{url_effective} HTTP=%{http_code} bytes=%{size_download}\n" \
       "https://data.ene.iiasa.ac.at/ngfs" -o iiasa.html
FINAL=https://data.ene.iiasa.ac.at/ngfs/ HTTP=200 bytes=1847

$ head -c 400 iiasa.html
<!DOCTYPE html><html><head><meta charset=utf-8><meta http-equiv=X-UA-Compatible content="IE=edge">
<meta name=viewport content="width=device-width,initial-scale=1"><link rel=icon href=favicon.ico>
<title>IXMP Scenario Explorer developed by IIASA</title><link href=css/app.365e8805.css rel=preload
as=style><link href=css/chunk-vendors.4585dc64.css rel=preload as=style><link href=js/app.a641e898.js rel

$ for p in "api/" "api/applications" "api/runs/" "api/auth/token"; do
    curl -s -o /dev/null -w "HTTP %{http_code}\n" "https://data.ene.iiasa.ac.at/$p"; done
api/                 HTTP 404
api/applications     HTTP 404
api/runs/            HTTP 404
api/auth/token       HTTP 404
```

> **T1 — the designated scenario source has no anonymous machine route at all.** Every path returns the
> **same 1,847-byte single-page-application shell**; there is no anonymous API. It cannot be fetched by a
> build job, called from inside a bank's network, or shipped with a template. **A source that cannot be
> obtained cannot be a data lane.** The lane renders empty with its citation, and the app says so.

```
$ curl -s -w "\nHTTP %{http_code} bytes=%{size_download}\n" \
       "https://www.ngfs.net/ngfs-scenarios-portal/data-resources" -o ngfs.html
HTTP 301 bytes=266

$ curl -sL -w "\nFINAL=%{url_effective} HTTP=%{http_code} bytes=%{size_download}\n" \
       "https://www.ngfs.net/ngfs-scenarios-portal/data-resources" -o ngfs.html
FINAL=https://www.ngfs.net/ngfs-scenarios-portal/data-resources/ HTTP=200 bytes=91885
```

Text extracted from `ngfs.html`, verbatim:

```
Notice to users of NGFS long-term climate scenarios [...] The academic paper underpinning the physical
risk estimates in Phase V of NGFS long-term scenarios (released in November 2024), Kotz et al. (2024),
has received academic critiques (see first and second Matters Arising) as part of the post-publication
review process at Nature. The paper has now been retracted from the journal. The authors of the
Kotz et al. (2024) study are planning to resubmit a new version of the paper for peer review. Users
should be aware of the retraction of the Kotz et al. (2024) paper when interpreting and applying Phase V
results [...] The affected variables are those reflecting physical loss estimates from Kotz et al. (2024)
in Phase V of NGFS long-term scenarios. This includes: all outputs of 'Integrated Physical Damages'
scenarios by REMIND-MAgPIE, all 'physical' and 'combined' (i.e. combined physical and transition damages)
outputs from NiGEM, as well as post-processed or downscaled outputs for GDP damages from the damage
function (i.e. GDP change and Net GDP variables referring to "Kotz-Wenz"). All other variables, as well
as the other physical risk estimates presented in the Climate Impact Explorer, remain unaffected. The
outputs of NGFS short-term scenarios and previous phases of NGFS long-term scenarios are not impacted
[...] an updated methodology will be used for the next release of long-term scenarios, to be published
end of 2026.
```

> **T2 — the physical-risk basis of the named phase is RETRACTED, and the notice is only reachable through
> a redirect.** Without `-L` the probe records **266 bytes at HTTP 301** and never sees the notice: a
> pipeline that checks only "did I get a 2xx or 3xx and some bytes?" would file this source as healthy. A
> figure built on a withdrawn basis is exactly the failure a provenance strip exists to catch. The next
> long-term release is stated as **end of 2026**.

```
$ curl -sL -o /dev/null -w "HTTP=%{http_code} bytes=%{size_download}\n" \
       "https://climate-impact-explorer.climateanalytics.org/"
HTTP=200 bytes=9853
$ curl -sL -o /dev/null -w "HTTP=%{http_code}\n" ".../api/regions/"      → HTTP=404
$ curl -sL -o /dev/null -w "HTTP=%{http_code}\n" ".../api/v1/regions/USA/" → HTTP=404
```

The NGFS's partner physical-risk tool is likewise a JavaScript application with **no anonymous API at the
routes tried**. Its published methodology puts its substrate at ISIMIP3b **0.5° (~50 km)** aggregated to
**national and subnational averages** — for a Californian loan book, one polygon. Neither route is usable.

### 4.2 The substrate that does answer — Cal-Adapt, and what it actually serves

```
$ curl -s "https://api.cal-adapt.org/api/"
{"ccc4aregions":"…","cdistricts":"…","censustracts":"…","climregions":"…","counties":"…",
 "datasets":"…","electricutilities":"…","evtlocations":"…","hadisdstations":"…","hydrounits":"…",
 "irwm":"…","locagrid":"https://api.cal-adapt.org/api/locagrid/","place":"…","rstores":"…",
 "series":"https://api.cal-adapt.org/api/series/","states":"…","tseries":"…","wecc-load-area":"…"}
HTTP 200
```

```
$ for n in 100 200 500 1000; do curl -s -o /dev/null \
    -w "pagesize=$n HTTP %{http_code} %{size_download}b\n" "…/api/series/?pagesize=$n"; done
pagesize=100  HTTP 200   4855741b
pagesize=200  HTTP 200   6478160b
pagesize=500  HTTP 200  11868663b
pagesize=1000 HTTP 502       150b      <-- <html><head><title>502 Bad Gateway</title>…nginx
```

> **T4 — the real page size is 500.** `pagesize=1000` returns **HTTP 502 with an nginx error page**, not a
> truncated result. Page at 500.

**The scenario vocabulary, counted over all 935 series:**

```
$ python  # over pages 1-2 at pagesize=500
total slugs 935
{'rcp85': 359, 'historical': 231, 'rcp45': 305}
ssp126 0 · ssp245 0 · ssp370 0 · ssp585 0
```

> **T3 — the only public API that serves California climate *cells* serves no SSP at all.** 935 series;
> **305 RCP 4.5, 359 RCP 8.5, 231 historical, zero SSP.** The CMIP6 SSPs the brief names are **not on the
> served substrate**. This is the finding that re-specifies §3: the app ships on **RCP 4.5 vs RCP 8.5,
> CMIP5, LOCA**, and prints that family in the persistent notice rather than borrowing an SSP label it
> cannot support.

**Variables that publish an ensemble mean *and* min/max under both pathways** (the pairs a comparison can
be built on):

```
('tasmax','ens32avg'|'ens32min'|'ens32max')  ['historical','rcp45','rcp85']
('tasmin','ens32avg'|'ens32min'|'ens32max')  ['historical','rcp45','rcp85']
('pr',    'ens32avg'|'ens32min'|'ens32max')  ['historical','rcp45','rcp85']
('exheat','ens32avg'|'ens32min'|'ens32max')  ['historical','rcp45','rcp85']
('exheatn','…') ('rx1day','…') ('cddm','…') ('kbdigt600','…') ('speiltm1','…')
```

**A series document, and a raster document:**

```
$ curl -s "https://api.cal-adapt.org/api/series/tasmax_year_ens32avg_rcp45/"
{'name': 'LOCA annual maximum temperature 32 model ensemble average RCP 4.5 2006-2099',
 'slug': 'tasmax_year_ens32avg_rcp45', 'begin': '2006-01-01T00:00:00Z', 'end': '2099-12-31T00:00:00Z',
 'rasters': 94 items, first = '…/api/rstores/tasmax_year_ens32avg_rcp45_2006/', 'tres': 'annual'}

$ curl -s "https://api.cal-adapt.org/api/rstores/tasmax_year_ens32avg_rcp45_2050/"
id: 93125
tileurl: https://api.cal-adapt.org/tiles/tasmax_year_ens32avg_rcp45_2050/{z}/{x}/{y}.png
width: 179            height: 195
geom: Polygon [[-124.5625,31.5625],[-113.375,31.5625],[-113.375,43.75],[-124.5625,43.75],
                [-124.5625,31.5625]]
event: 2006-01-01
srs: GEOGCS["WGS 84",DATUM["WGS_1984",…AUTHORITY["EPSG","4326"]]
minval: 279.0104064941406      maxval: 307.9831848144531
nodata: 1.0000000150474662e+30
xpixsize: 0.0625               ypixsize: -0.0625
image: https://api.cal-adapt.org/media/img/30638/tasmax_year_ens32avg_rcp45_2050.LOCA_2016-04-02.16th.CA_NV.tif
units: K
```

> **The cell size, measured, not quoted: `xpixsize 0.0625` → ~6 km.** The grid is 179 × 195 over CA + NV
> in **EPSG:4326**. The **vintage is in the filename** — `LOCA_2016-04-02` — which is the only place a
> production date appears anywhere in this API; it is what the provenance strip prints.

```
$ for y in 2030 2040 2050 2085; do curl -s "…/rstores/tasmax_year_ens32avg_rcp45_$y/" ; done
2030 -> event= 2006-01-01 | minval= 278.21  maxval= 307.20 | image=…_rcp45_2030.LOCA_2016-04-02….tif
2040 -> event= 2006-01-01 | minval= 278.474 maxval= 307.442| image=…_rcp45_2040.LOCA_2016-04-02….tif
2050 -> event= 2006-01-01 | minval= 279.010 maxval= 307.983| image=…_rcp45_2050.LOCA_2016-04-02….tif
2085 -> event= 2006-01-01 | minval= 279.748 maxval= 308.754| image=…_rcp45_2085.LOCA_2016-04-02….tif
```

> **T5 — `event` is the SERIES begin date on every raster in the series.** The 2085 raster reports
> `2006-01-01`. In a horizon-stepping app this is fatal if trusted: sorting or labelling by `event` puts
> every horizon at 2006. **The year exists only in the slug and the filename.** (For the float64 variables
> the true timestamp *is* embedded — see T7 — but not for `tasmax`.)

```
$ curl -sG "…/api/series/tasmax_year_ens32avg_rcp45/rasters/" \
     --data-urlencode 'g={"type":"Point","coordinates":[-118.2437,34.0522]}' --data-urlencode 'pagesize=3'
{"count":94, …, "results":[
  {"id":93081, …, "event":"2006-01-01", "minval":277.7113952636719, "maxval":306.58404541015625,
   "nodata":1.0000000150474662e+30, "xpixsize":0.0625, "ypixsize":-0.0625,
   "image":298.03826904296875,          <-- a NUMBER, not a URL
   "name":"LOCA annual maximum temperature 32 model ensemble average RCP 4.5 2006", "units":"K"}, …]}
```

> **T6 — the `image` field changes type with the query.** Without `g=` it is a **GeoTIFF URL**; with `g=` it
> is a **float, the sampled value at that geometry** (298.0383 K = 24.888 °C at Los Angeles, 2006). Code
> that assumes one shape breaks silently on the other — and a value of `298.038` used as a URL, or a URL
> used as a value, both fail without an exception.

**Delivery, measured:**

```
$ curl -o /dev/null -w "HTTP %{http_code} bytes=%{size_download} type=%{content_type}\n" \
    "https://api.cal-adapt.org/media/img/30638/tasmax_year_ens32avg_rcp45_2050.LOCA_2016-04-02.16th.CA_NV.tif"
HTTP 200  bytes=82892  type=image/tiff

$ curl -o /dev/null -w "HTTP %{http_code} bytes=%{size_download} type=%{content_type}\n" \
    "https://api.cal-adapt.org/tiles/tasmax_year_ens32avg_rcp45_2050/6/10/24.png"
HTTP 200  bytes=15532  type=image/png

$ curl -D - -H "Origin: http://localhost:8041" "…/api/rstores/tasmax_year_ens32avg_rcp45_2050/"
HTTP/1.1 200 OK
Access-Control-Allow-Origin: *
Access-Control-Allow-Methods: GET, POST, OPTIONS
$ curl -X OPTIONS -D - -H "Origin: http://localhost:8041" -H "Access-Control-Request-Method: GET" \
       -H "Access-Control-Request-Headers: content-type" "…/api/rstores/…_2050/"
HTTP/1.1 200 OK
Allow: GET, POST, HEAD, OPTIONS
Access-Control-Allow-Origin: *
```

> **CORS `*` on both the GET and the preflight, and the GeoTIFF is 82,892 bytes.** Browser-reachable with
> any headers **and** fully on-prem-able. **564 rasters (2 pathways × 3 ensemble statistics × 94 years)
> downloaded with 0 errors, ≈ 47 MB total.** This is the one app in the category whose public substrate
> clears a security review by construction.

### 4.3 The raster encodings — two conventions in one API

```
$ python tiffhdr.py tif/tasmax_year_ens32avg_rcp45_2050.tif tif/exheat_year_ens32avg_rcp45_2016.tif
tasmax_year_ens32avg_rcp45_2050.tif
    256 ImageWidth 179 · 257 ImageLength 195 · 258 BitsPerSample 32 · 259 Compression 8 (deflate)
    273 StripOffsets (18 strips) · 278 RowsPerStrip 11 · 339 SampleFormat 3 (float)
    42113 GDAL_NODATA = b'1.00000001504746622e+30\x00'
    (no 42112 GDAL_METADATA)
exheat_year_ens32avg_rcp45_2016.tif
    256 ImageWidth 179 · 257 ImageLength 195 · 258 BitsPerSample 64 · 259 Compression 8 (deflate)
    322 TileWidth 256 · 323 TileLength 256 · 324 TileOffsets · 325 TileByteCounts
    339 SampleFormat 3 (float) · 42112 GDAL_METADATA (1526 bytes)
    42113 GDAL_NODATA = b'nan\x00'

$ PIL: Image.open('tif/tasmax_…_2050.tif')  -> mode F, size (179,195)          OK
$ PIL: Image.open('tif/exheat_…_2016.tif')  -> PIL.UnidentifiedImageError      FAIL
```

> **T7 — the same API serves two raster encodings with two nodata conventions.** `tasmax` is **float32,
> striped, nodata `1.00000001504746622e+30`**; `exheat` is **float64, tiled 256×256, nodata `nan`**. Pillow
> opens one and refuses the other. Any ingest must handle tiled float64 **and** both nodata conventions —
> a `> 1e29` test alone silently keeps every `nan` cell, and an `isnan` test alone silently keeps every
> `1e30` cell as a value of one thousand billion billion billion degrees.

The float64 files carry a GDAL metadata block the float32 files do not:

```
<GDALMetadata>
  <Item name="exheat#_FillValue">nan</Item>
  <Item name="lat#units">degrees_north</Item>   <Item name="lon#units">degrees_east</Item>
  <Item name="NETCDF_DIM_EXTRA">{time}</Item>
  <Item name="NETCDF_DIM_time_DEF">{95,10}</Item>
  <Item name="time#calendar">proleptic_gregorian</Item>
  <Item name="time#units">days since 2006-12-31</Item>
  <Item name="NETCDF_DIM_time" sample="0">3653</Item>     <-- 2016-12-31, i.e. the TRUE year
  <Item name="NETCDF_VARNAME" sample="0">exheat</Item>
</GDALMetadata>
```

```
$ curl -s "…/api/rstores/exheat_year_ens32avg_rcp45_2016/"
API nodata field = None   units = None   minval 1.21875  maxval 28.78125  w/h 179 195  px 0.0625 -0.0625
```

> **T8 — the API reports `nodata: null` for a file whose own `GDAL_NODATA` tag is `nan`.** The service
> document and the file disagree; the file is right. Read nodata from the raster, never from the API.

### 4.4 Units — heterogeneous, and absent exactly where it matters most

```
exheat_year_ens32avg_rcp45_2050    name= Average number of extreme heat days per year from 32 models
                                          RCP 4.5 2050   | units= None | min 2.0     max 45.625
kbdigt600_year_ens32avg_rcp45_2050 name= Annual number of days when KBDI exceeds >=600 from 32 model
                                          average rcp45 2050 | units= None | min 0.0 max 362.594
pr_year_ens32avg_rcp45_2050        name= LOCA annual precipitation 32 model ensemble average RCP 4.5 2050
                                   | units= kg/m2/s | min 1.1602260201470926e-06 max 0.00012479412544053048
tasmax_year_ens32avg_rcp45_2050    | units= K | min 279.0104064941406 max 307.9831848144531

$ # pr, over the 10,667 California cells, read from the raster:
ACTUAL raster over CA: min 1.16022602e-06  max 0.000124794125  mean 1.95320422e-05  (kg/m2/s)
as mm/yr:              min 36.6            max 3938.2          mean 616.4
```

> **T9 — three unit regimes in one variable list, and `units: null` on the two that need a definition
> most.** `tasmax` is **Kelvin** (an unconverted legend reads 279–308); `pr` is **kg m⁻² s⁻¹**, whose
> California range is 1.16 × 10⁻⁶ to 1.25 × 10⁻⁴ and which must be multiplied by 86400 × 365.25 to become
> the 36.6–3,938.2 mm/yr a risk officer can read; `exheat` and `kbdigt600` are **day counts with
> `units: null`**. The app converts on ingest and prints the unit in the legend title.

```
$ for u in /terms-of-use /about /data /guidance /help/faqs /tools/extreme-heat; do
    curl -sL -o /dev/null -w "$u HTTP=%{http_code} final=%{url_effective} bytes=%{size_download}\n" \
      "https://cal-adapt.org$u"; done
/terms-of-use        HTTP=200 final=https://cal-adapt.org/404.html bytes=16563
/about               HTTP=200 final=https://cal-adapt.org/404.html bytes=16563
/data                HTTP=200 final=https://cal-adapt.org/404.html bytes=16563
/guidance            HTTP=200 final=https://cal-adapt.org/404.html bytes=16563
/help/faqs           HTTP=200 final=https://cal-adapt.org/404.html bytes=16563
/tools/extreme-heat  HTTP=200 final=https://cal-adapt.org/404.html bytes=16563
$ # body contains: "404  Sorry, we couldn't find the page you're looking for."
$ # grep '98th' over every retrieved body -> not found
```

> **T13 — a soft 404: every unknown path resolves to `/404.html` and is served with HTTP 200.** A link
> checker passes it; the content says "Page Not Found". Two consequences, both binding:
> **(a) there is no retrievable licence or terms page for the classic LOCA rasters** — redistribution
> rights must be cleared with the publisher before the derived cells ship inside a customer deployment
> (§7); **(b) the threshold that defines an "extreme heat day" is not retrievable from any live Cal-Adapt
> URL probed.** `exheat` is therefore **withheld from the shipped variable list** and appears in the
> selector as a visibly disabled entry naming this reason. *A variable whose definition cannot be cited
> cannot carry a disclosure figure.* That finding is part of the product.

### 4.5 Pathway coverage is not symmetric

```
$ for s in HadGEM2-CC_rcp45_2100 HadGEM2-CC_rcp85_2100 ens32avg_rcp45_2100 ens32avg_rcp85_2100 \
           ACCESS1-0_rcp45_2100 MIROC5_rcp85_2100; do
    curl -s -o /dev/null -w "tasmax_year_$s  HTTP %{http_code}\n" "…/api/rstores/tasmax_year_$s/"; done
tasmax_year_HadGEM2-CC_rcp45_2100    HTTP 404
tasmax_year_HadGEM2-CC_rcp85_2100    HTTP 200
tasmax_year_ens32avg_rcp45_2100      HTTP 404
tasmax_year_ens32avg_rcp85_2100      HTTP 404
tasmax_year_ACCESS1-0_rcp45_2100     HTTP 200
tasmax_year_MIROC5_rcp85_2100        HTTP 404
```

> **T10 — one model publishes 2100 under RCP 8.5 and 404s under RCP 4.5.** A stepper offering 2100 shows
> pathway B and a hole in pathway A — or, worse, silently falls back to 2099 on one side and compares two
> different years while looking like it compared the same one. **The app's horizon set therefore stops at
> 2085 and its last climatological window is truncated to 2071–2099, printed on screen.**

### 4.6 Coordinate systems differ between endpoints of the same API

```
$ curl -s ".../api/locagrid/?pagesize=1"
crs member: {'type':'name','properties':{'name':'urn:ogc:def:crs:EPSG::4326'}}
first coord: [-124.1875, 43.75]

$ curl -s ".../api/states/?pagesize=2"      $ curl -s ".../api/states/1/"
crs member: …EPSG::3857                     crs member: …EPSG::3857
first coord: [-13202983.083634, 3958997.373646]

$ curl -s ".../api/counties/?pagesize=1"
crs member: …EPSG::3857
first coord: [-13573493.205079, 4540676.361888]
```

> **T11 — `/locagrid/` returns EPSG:4326 and `/states/`, `/counties/` return EPSG:3857, inside one API.**
> Each declares it in a GeoJSON `crs` member — the member RFC 7946 **removed**, and which most readers
> therefore ignore. A pipeline that loads both and assumes one CRS silently treats metres as degrees. The
> boundaries were reprojected on ingest; the failure was caught only because the first California mask
> returned **zero** cells.

```
$ # reconcile the published cell layer against the raster grid
raster cells with data : 26518
locagrid features      : 26517
in raster NOT in locagrid: 2  [(41.46875, -116.28125), (41.46875, -116.21875)]
in locagrid NOT in raster: 1  [(41.46875, -116.25)]

$ curl -s ".../api/locagrid/?pagesize=1&page=26517"
count 26517 · last feature id 50209 · properties {'name': '31.59375, -113.40625'}
ring [[-113.4375,31.625],[-113.375,31.625],[-113.375,31.5625],[-113.4375,31.5625],[-113.4375,31.625]]
```

> **T12 — the published cell layer is not a faithful footprint of the raster.** One row is offset by half a
> cell: two raster cells have no polygon and one polygon has no cell. The polygons also key on a
> **centre-coordinate string** (`"31.59375, -113.40625"`) with no row/column index, and the numeric ids are
> sparse (feature 26,517 has id 50209). **Derive the cell boxes from the raster affine; do not join to
> `locagrid`.** (The affected row is in north-east Nevada, outside California — which is precisely why it
> would never have been noticed by looking.)

### 4.7 The California mask and the divergence measurement

```
$ python analyse.py
CA cells in the LOCA grid: 10667
CA cells with data at every horizon under both pathways: 10667
CA 2050 RCP4.5 degC  min 5.86  p10 16.58  median 24.05  p90 29.91  max 34.83
```

**Single model-years — the naive reading, and why it is wrong:**

```
year    meanDelta   maxDelta cells_moved        pct
2030        0.343      0.498        747       7.00%
2035        0.376      0.535        668       6.26%
2040        0.533      0.892        956       8.96%
2045        0.294      0.536        496       4.65%     <-- FEWER than 2030
2050        0.421      0.642        727       6.82%
2055        0.667      1.006       1174      11.01%
2060        1.033      1.286       1804      16.91%
2070        1.409      1.739       2400      22.50%
2085        1.736      2.131       3004      28.16%
```

> **T14 — on single model-years the divergence curve is not monotonic.** At 2045 fewer cells differ
> (4.65 %) than at 2030 (7.00 %), because a single annual raster carries interannual variability, not a
> climate. A horizon stepper built on single years reports that the pathways **re-converge** in the 2040s,
> which is false. **The app steps 30-year centred climatological windows**, and the same measurement then
> rises monotonically.

**30-year centred climatological windows (`Y−14 … Y+15`, capped at 2099) — what the app ships:**

```
$ python final.py
horizon | window      | gap C | spread C | gap/spread | cells moved | %
   2030 | 2016-2045   | 0.170 |    3.175 |       5.4% |         368 |  3.45%
   2035 | 2021-2050   | 0.220 |    3.213 |       6.9% |         388 |  3.64%
   2040 | 2026-2055   | 0.291 |    3.211 |       9.1% |         498 |  4.67%
   2045 | 2031-2060   | 0.390 |    3.305 |      11.8% |         655 |  6.14%
   2050 | 2036-2065   | 0.522 |    3.447 |      15.1% |         875 |  8.20%
   2055 | 2041-2070   | 0.674 |    3.618 |      18.6% |        1191 | 11.17%
   2060 | 2046-2075   | 0.847 |    3.709 |      22.8% |        1479 | 13.87%
   2065 | 2051-2080   | 1.034 |    3.767 |      27.5% |        1789 | 16.77%
   2070 | 2056-2085   | 1.244 |    3.894 |      31.9% |        2150 | 20.16%
   2075 | 2061-2090   | 1.476 |    3.885 |      38.0% |        2550 | 23.91%
   2080 | 2066-2095   | 1.688 |    3.872 |      43.6% |        2929 | 27.46%
   2085 | 2071-2099   | 1.884 |    3.893 |      48.4% |        3299 | 30.93%
   (2085 uses 29 years, not 30 — the series ends 2099)
Class breaks (degC): <15 | 15-20 | 20-25 | 25-30 | >=30   -- one break set, both panes
cells where the pathway gap exceeds the RCP4.5 32-model spread: 0.00% at EVERY horizon
```

**The same measurement on extreme heat days** (the variable that ought to separate hardest):

```
$ python diverge4.py    # exheat, breaks 5/10/20/40 days per year
horizon  nyrs    mean_d     max_d cells_moved      pct   spread45  gap>spread
2030      30     1.567     3.316        1496   14.02%     33.759       0.00%
2035      30     2.152     3.952        2728   25.57%     36.719       0.00%
2040      30     3.449     6.045        3259   30.55%     39.379       0.00%
2045      30     4.495     7.627        2664   24.97%     42.133       0.00%   <-- count FALLS
2050      30     6.108    10.255        2627   24.63%     44.478       0.00%
2055      30     8.200    13.171        3354   31.44%     47.138       0.00%
2060      30    10.494    16.346        5151   48.29%     49.264       0.00%
2070      30    15.797    24.701        8459   79.30%     52.501       0.00%
2085      29    25.134    38.343        9772   91.61%     55.174       0.00%
```

> **T15 — the class-movement count is break-sensitive and can fall while the gap rises.** For `exheat` the
> gap rises monotonically (1.57 → 25.13 days/yr) while the moved-cell count runs 30.55 % → **24.97 %** →
> 24.63 % → 31.44 %, because both pathways cross a shared break together. **The rail therefore always
> prints the continuous gap beside the count, and the legend always prints the break set.** A movement
> count without its breaks is not a reproducible number.

> **T16 — THE FINDING. The pathway signal never clears the ensemble noise floor.** Across **10,667
> California cells**, at **every one of twelve horizons from 2030 to 2085**, for **both** `tasmax` and
> `exheat`, the difference between RCP 4.5 and RCP 8.5 is **smaller than the spread between the 32 models
> inside a single pathway — in 0.00 % of cells does it exceed it.** At its widest (2085, `tasmax`) the gap
> is **1.884 °C against a spread of 3.893 °C — 48.4 %**. This is the number the app is built to state, and
> the reason the noise-floor gauge is the most important widget on the page. A design that showed class
> movements without the spread would be reporting model disagreement as a scenario result.

### 4.8 The proprietary lane — the published anchor, and what it refuses to give

```
$ curl -s "https://ffiec.cfpb.gov/v2/data-browser-api/view/aggregations?years=2023&states=CA&actions_taken=1"
{"parameters":{"state":"CA","actions_taken":"1"},
 "aggregations":[{"count":433460,"sum":2.3167607E11,"actions_taken":"1"}],"servedFrom":"cache"}
HTTP 200

$ curl -s "…?years=2023&counties=06037&actions_taken=1"
{"parameters":{"county":"06037","actions_taken":"1"},
 "aggregations":[{"count":82635,"sum":5.4880175E10,"actions_taken":"1"}],"servedFrom":"cache"}
HTTP 200

$ curl -s "…?years=2023&counties=06037&actions_taken=1&variables=loan_to_value_ratio"
{"parameters":{"county":"06037","actions_taken":"1"},
 "aggregations":[{"count":82635,"sum":5.4880175E10,"actions_taken":"1"}],"servedFrom":"cache"}
HTTP 200        <-- byte-identical: `variables` was silently ignored

$ python hmda.py        # all 58 CA counties, one request each
counties returned: 58 of 58
sum count 431473   sum amount 228.8749 bn
06037 82635 54.880 bn · 06065 39544 15.887 bn · 06073 39330 22.024 bn
06059 33069 21.064 bn · 06071 29617 10.432 bn · 06067 21330  7.668 bn
```

> **T21 — an unsupported `variables` parameter is ignored and the ungrouped total comes back at HTTP 200
> with `"servedFrom":"cache"`.** There is therefore **no published LTV distribution behind this endpoint**,
> and the synthetic register carries **no LTV and no valuation** — only the county's published mean
> origination amount. A silent 200 returning the wrong aggregation is exactly how an unanchored number gets
> into a disclosure looking anchored.

> **T22 — the 58 counties do not sum to the state.** Statewide **433,460 / $231.67607 bn**; the counties
> sum to **431,473 / $228.8749 bn**. **1,987 originations worth $2.80117 bn belong to no county** — 0.46 %
> by count but 1.21 % by amount, i.e. the unmatched rows are systematically larger. The register is seeded
> from the **county** figures and the recipe records that it therefore represents 99.54 % of the published
> origination count.

**The register, generated:**

```
$ python register.py
CA counties from Cal-Adapt: 58
assets placed: 1996        counties with >=1 LOCA cell centre inside them: 58
CA counties with NO LOCA cell centre inside them: []
seed = 20260818
```

> Proportional allocation of 2,000 assets across 58 counties rounds to **1,996**, not 2,000. The app prints
> **1,996** everywhere; a headline that says "2,000 assets" when the file holds 1,996 is the first crack in
> a provenance strip.

**The portfolio measurement — what the rail actually shows:**

```
$ python portfolio.py
n assets = 1996 · distinct LOCA cells occupied = 1370

horizon       moved       pct  exposure$bn          gap C   gap/spread
2030             87     4.36%        0.039          0.166         5.4%
2035             90     4.51%        0.043          0.221         7.1%
2040            105     5.26%        0.054          0.288         9.2%
2045            131     6.56%        0.071          0.379        11.7%
2050            179     8.97%        0.097          0.503        14.7%
2055            229    11.47%        0.127          0.643        18.1%
2060            276    13.83%        0.158          0.809        22.1%
2065            302    15.13%        0.176          0.982        26.6%
2070            367    18.39%        0.213          1.177        31.1%
2075            426    21.34%        0.246          1.404        37.4%
2080            480    24.05%        0.279          1.604        43.0%
2085            530    26.55%        0.303          1.794        47.9%

first horizon with any asset moving class : 2030
agreement floor (last horizon with none)  : none - separates at the first horizon offered
assets that NEVER change class 2030-2085  : 976 of 1996 (48.9%)
exposure never separating                 : $0.502 bn of $1.059 bn
```

> **The scaffold expected an agreement floor and did not get one.** The pathways place some assets in
> different classes at **the earliest horizon offered** — and that movement is **5.4 % of the model
> spread**, i.e. a break-crossing artefact, not a signal. **Both readings ship together**: the count,
> because it is what a CRO is asked for; the noise-floor percentage, because without it the count is
> misleading. This is the app.

### 4.9 The CMIP6 upgrade path — probed, priced, not shipped

```
$ curl -s "https://cadcat.s3.amazonaws.com/?list-type=2&delimiter=/&max-keys=40"
<ListBucketResult><Name>cadcat</Name> … <Key>cadcat_s3bucket_readme.txt</Key> 9552 bytes
   <Key>cae-collection.json</Key> · <Key>cae-zarr.csv</Key> 949141 bytes, LastModified 2026-08-13 …
HTTP 200 — anonymous, no key, no account

$ python  # over cae-zarr.csv, 8,416 rows
activity_id   : {'WRF': 5047, 'LOCA2': 3369}
experiment_id : {'historical': 3386, 'ssp370': 3240, 'ssp585': 762, 'ssp245': 749, 'reanalysis': 279}
LOCA2 only, grid_label d03 (=3 km per the bucket README):
  ssp245      stores=583   models=14  model-members=33   variables=10
  ssp370      stores=1022  models=14  model-members=62   variables=10
  ssp585      stores=596   models=13  model-members=34   variables=10
  historical  stores=1168  models=15  model-members=70   variables=10
in ssp370 not ssp245: ['CESM2-LENS']
in ssp245 not ssp370: ['HadGEM3-GC31-LL']
in ssp370 not ssp585: ['CESM2-LENS', 'TaiESM1']
daily tasmax members per model, ssp370: CESM2-LENS 10 · IPSL-CM6A-LR 10 · MPI-ESM1-2-HR 10 · MRI-ESM2-0 5 …
daily tasmax members per model, ssp245: CESM2-LENS  0 · IPSL-CM6A-LR  5 · MPI-ESM1-2-HR  2 · MRI-ESM2-0 1 …
```

> **T18 — the CMIP6 SSP ensembles are not comparable as published.** An unqualified "SSP2-4.5 vs SSP3-7.0"
> ensemble mean over LOCA2 compares **33 model-members against 62**, with **`HadGEM3-GC31-LL` absent from
> SSP3-7.0** and **`CESM2-LENS` absent from SSP2-4.5**, and with one model contributing ten members to one
> side and none to the other. The difference between the panes would then be partly a difference in *who is
> in the ensemble*. **Any CMIP6 build must fix a common model-and-member set across both pathways and print
> it** — the intersection is 13 models. This is a design requirement, not a caveat.

```
$ curl -s -o /dev/null -w "HTTP %{http_code} bytes=%{size_download}\n" \
    "https://cadcat.s3.amazonaws.com/loca2/ucsd/access-cm2/ssp245/r1i1p1f1/day/tasmax/d03/.zmetadata"
HTTP 200 bytes=10608
tasmax/.zarray  shape [31411, 495, 559]  chunks [1952, 123, 139]  dtype <f4  fill NaN
tasmax/.zattrs  {'long_name': 'tasmax', 'units': 'K'}
lat/.zarray shape [495]   lon/.zarray shape [559]
lat compressor: {'blocksize':0,'clevel':5,'cname':'lz4','id':'blosc','shuffle':1}
$ zlib.decompress(lat/0) -> zlib.error: Error -3 while decompressing data: incorrect header check
```

> **T19 — the CMIP6 stores are blosc/lz4 Zarr.** A plain HTTP fetch plus `zlib` cannot read them; the
> ingest needs `zarr`/`numcodecs`, i.e. a Python build step. The domain is **495 × 559 at grid label
> `d03`**, which the bucket's own README defines as **3 km** (`grid_label (spatial resolution; 45km = d01,
> 9km = d02, 3km = d03)`), against the shipped substrate's 6 km — a **4× gain in cell area resolution** and
> the reason this is a named upgrade rather than a rejected option.

**Licence, from the publisher's own README** (`cadcat_s3bucket_readme.txt`, 9,552 bytes, verbatim
including its typo):

```
All procuts provided on cadcat are CMIP6 products, or are derived from CMIP6 products. As such they are
made available under the CC BY 4.0 License (https://creativecommons.org/licenses/by/4.0/). For more
details on the terms of use for CMIP6 products please see
https://pcmdi.llnl.gov/CMIP6/TermsOfUse/TermsOfUse6-2.html
```

**The global fallback, for a market with no state downscaling programme:**

```
$ curl -s "https://nex-gddp-cmip6.s3.us-west-2.amazonaws.com/?list-type=2&delimiter=/&prefix=NEX-GDDP-CMIP6/ACCESS-CM2/"
<CommonPrefixes>…/historical/ · …/ssp126/ · …/ssp245/ · …/ssp370/ · …/ssp585/</CommonPrefixes>
HTTP 200 — anonymous
35 models: ACCESS-CM2 ACCESS-ESM1-5 BCC-CSM2-MR CESM2 CESM2-WACCM CMCC-CM2-SR5 CMCC-ESM2 CNRM-CM6-1
CNRM-ESM2-1 CanESM5 EC-Earth3 EC-Earth3-Veg-LR FGOALS-g3 GFDL-CM4 GFDL-CM4_gr2 GFDL-ESM4 GISS-E2-1-G
HadGEM3-GC31-LL HadGEM3-GC31-MM IITM-ESM INM-CM4-8 INM-CM5-0 IPSL-CM6A-LR KACE-1-0-G KIOST-ESM
MIROC-ES2L MIROC6 MPI-ESM1-2-HR MPI-ESM1-2-LR MRI-ESM2-0 NESM3 NorESM2-LM NorESM2-MM TaiESM1 UKESM1-0-LL

$ # the unit of download:
NEX-GDDP-CMIP6/ACCESS-CM2/ssp245/r1i1p1f1/tasmax/tasmax_day_ACCESS-CM2_ssp245_r1i1p1f1_gn_2015.nc
   244371963 bytes
   …_gn_2015_v2.0.nc  247692873 bytes      …_gn_2016.nc  245021328 bytes
```

> **T17 — the global fallback is keyless but the unit of download is 244 MB per model × scenario ×
> variable × year.** One pathway pair, one variable, one model, 2015–2100 is ≈ 21 GB before any
> subsetting; the ensemble is 35 models. This is why a market without a state downscaling programme gets a
> **coarser cell and a heavier ingest**, and why porting this app is a re-sourcing exercise rather than a
> re-configuration. ISIMIP3b (`https://data.isimip.org/api/v1/datasets/…` → HTTP 200, `"count":1001` for a
> single forcing) is the 0.5° alternative and is coarser again.

### 4.10 The reporting geography

```
$ curl -s ".../TIGERweb/tigerWMS_ACS2022/MapServer/78?f=json"
{"name":"Counties","type":"Feature Layer","objectIdField":null,"geometryType":"esriGeometryPolygon",
 "maxRecordCount":100000,"capabilities":"Map,Query,Data","supportsPagination":null}
description  : Counties (or statistically equivalent entities); January 1, 2022 vintage
copyrightText: Source: U.S. Census Bureau
fields: MTFCC OID GEOID STATE COUNTY COUNTYNS BASENAME NAME LSADC FUNCSTAT COUNTYCC AREALAND
        AREAWATER OBJECTID STGEOMETRY CENTLAT CENTLON INTPTLAT INTPTLON

$ .../MapServer/78/query?where=STATE%3D%2706%27&returnCountOnly=true   {"count":58}
$ .../MapServer/6/query?where=STATE%3D%2706%27&returnCountOnly=true    {"count":9129}
```

```
$ curl -s -o /dev/null -w "HTTP %{http_code} bytes=%{size_download}\n" \
    "https://cadcat.s3.amazonaws.com/parquet/ca_counties.parquet"        HTTP 200 bytes=4244321
    "https://cadcat.s3.amazonaws.com/parquet/ca-census-tracts.parquet"   HTTP 200 bytes=49488754
$ python  # parquet footer metadata
magic head b'PAR1' tail b'PAR1'
pandas : "index_columns":[{"kind":"range","start":0,"stop":58,"step":1}],
         "columns":[{"name":"NAME",…},{"name":"geometry","pandas_type":"bytes",…}]
geo    : {"primary_column":"geometry","columns":{"geometry":{"encoding":"WKB",
           "crs":{…"type":"GeographicCRS","name":"WGS 84"…}}}}
sample values: "Yuba County", "Alameda County"
```

> **T23 — `objectIdField` is `null` in the TIGERweb layer document** (the query response does return
> `OBJECTID`; bind read-only and read `objectIdFieldName` from the response, never assume it), and the
> **OPTIONS preflight returns 200 with no `Access-Control-Allow-Origin`** — a simple GET succeeds, a
> preflighted one fails. Keep browser requests simple, or use the bulk ZIPs.
>
> **T20 — the `cadcat` counties GeoParquet is real GeoParquet (WKB, WGS 84) with only `NAME` and
> `geometry` — no FIPS.** 58 rows. Joining a FIPS-keyed book requires a **name string match including the
> `" County"` suffix**. Use TIGERweb when a code join is needed and this file when a keyless on-prem
> boundary is needed.

### 4.11 Trap index

| # | Trap | Where it binds |
|---|---|---|
| **T1** | NGFS-IIASA has no anonymous machine route — a 1,847-byte SPA shell, every API path 404 | §3 (lane empty), §2.7 (the app says so) |
| **T2** | NGFS Phase V physical-risk basis **retracted**; the notice is behind a 301 | §3, §2.5, §6 |
| **T3** | The only served California cell substrate carries **zero SSP** — 305 RCP 4.5 / 359 RCP 8.5 / 0 SSP of 935 series | §3 (re-specification), §2.2 (notice bar) |
| **T4** | `pagesize=1000` → HTTP 502; real page size 500 | §5 ingest |
| **T5** | `rstores.event` is the series begin date on every raster | §5 ingest, §6 |
| **T6** | `image` is a URL without `g=` and a float with it | §5 ingest |
| **T7** | Two raster encodings, two nodata conventions (float32 striped / `1e30`; float64 tiled / `nan`) | §5 ingest, §6 |
| **T8** | API `nodata: null` where the file's `GDAL_NODATA` is `nan` | §5 ingest |
| **T9** | Units K / kg m⁻² s⁻¹ / `null`; conversion required before display | §2.4 legend, §5 |
| **T10** | 2100 exists for one model under RCP 8.5 and 404s under RCP 4.5 | §2.3 (horizons stop at 2085), §6 |
| **T11** | CRS differs between endpoints of one API (4326 vs 3857) | §5 ingest, §6 |
| **T12** | `locagrid` is not a faithful footprint of the raster (26,517 vs 26,518) | §3 #4, §5 |
| **T13** | `cal-adapt.org` soft-404 at HTTP 200 → no licence page, no `exheat` threshold definition | §3 licence, §2.3 (variable withheld), §7 |
| **T14** | Single model-years make the divergence curve non-monotonic | §2.3 (30-year windows), §6 |
| **T15** | The class-movement count is break-sensitive and can fall while the gap rises | §2.5, §2.6, §6 |
| **T16** | **The pathway signal never clears the 32-model noise floor — 0.00 % of cells, every horizon** | §2.5 (the product), §2.7 (the gauge) |
| **T17** | The global CMIP6 fallback ships 244 MB per model × scenario × variable × year | §5 upgrade path |
| **T18** | CMIP6 SSP ensembles not comparable as published — 33 / 62 / 34 model-members | §3, §5 upgrade path |
| **T19** | CMIP6 stores are blosc/lz4 Zarr — a Python ingest, not an HTTP fetch | §5 upgrade path |
| **T20** | `cadcat` counties GeoParquet carries no FIPS — name-string joins only | §3 #8 |
| **T21** | HMDA `variables` silently ignored at HTTP 200 → no published LTV distribution | §3 #6 (no LTV in the register) |
| **T22** | HMDA counties sum to 431,473 / $228.8749 bn against a statewide 433,460 / $231.67607 bn | §3 #6, §6 |
| **T23** | TIGERweb `objectIdField: null`; preflight 200 with no ACAO | §3 #7, §5 |

---

## 5. Build steps

**Path: the React `<StrataApp>` path.** Not the house vanilla pattern, and the reason is specific: the
compare surface is the shipped `swipe` widget, whose `left` / `right` props are **`ReactNode`**, so the two
`<StrataMap>` instances (one store each) can only be supplied as React children. Everything else in §2.3 —
the `AppLayout`, the `views` horizon stepper, the `panel` rail, the `connections` — is ordinary JSON and is
authored exactly as written. **Named fallback:** if the swipe surface cannot be composed on the target
build, replace `compare-surface` with a `splitter` (`orientation:"h"`, `sizes:[50,50]`,
`resizable:false`) holding two `map` widgets and keep every connection unchanged; the silhouette survives
and connections 1–2 already sync the extents. Do not silently fall back to a single map with a layer
toggle — that is a different product.

### 5.1 Ingest (build time, once — nothing here runs in the browser)

1. **Enumerate the series.** `GET https://api.cal-adapt.org/api/series/?pagesize=500` over two pages
   (**T4** — 1000 returns HTTP 502). Confirm the pathway vocabulary is `rcp45` / `rcp85` / `historical` and
   that **no SSP is present** (**T3**); if that ever changes, this recipe's §3 is reopened, not patched.
2. **Fetch the rasters.** For `{ens32avg, ens32min, ens32max} × {rcp45, rcp85} × 2006…2099` read
   `…/api/rstores/tasmax_year_{ens}_{scen}_{year}/` and download its `image` GeoTIFF — **564 files,
   ≈ 47 MB**. Take the **year from the slug**, never from `event` (**T5**), and take `image` from a request
   **without** `g=` (**T6**).
3. **Decode defensively.** Accept **float32 striped** and **float64 tiled 256×256**, and mask **both**
   nodata conventions — `> 1e29` **and** `isnan` (**T7**, **T8**). Read nodata from the raster's
   `GDAL_NODATA` tag, not from the API document.
4. **Convert units on ingest** — Kelvin → °C for `tasmax` (**T9**). Do not ship a Kelvin legend.
5. **Build the cell footprint from the affine** — origin `(-124.5625, 43.75)`, `0.0625°`, 179 × 195,
   EPSG:4326, `cell_id = "{lat:.5f},{lon:.5f}"`. **Do not join to `/api/locagrid/`** (**T12**).
6. **Mask to California.** Reproject the boundary first — `/api/states/` and `/api/counties/` are
   **EPSG:3857** while `/api/locagrid/` is 4326 (**T11**). Expected result: **10,667 cells**. If the mask
   returns zero, the reprojection was skipped.
7. **Compute 30-year centred climatological windows** at 2030, 2035, … 2085 (`Y−14 … Y+15`, capped at
   2099). **Never step single model-years** (**T14**). Record `n_years` per horizon and print the
   truncation for 2085 (29 years).
8. **Classify with one break set for both pathways** — `<15 · 15–20 · 20–25 · 25–30 · ≥30 °C`, rendered
   with the shipped 5-class `SEQUENTIAL.viridis`. Write the breaks into the layer's genuine ESRI
   `classBreaks` `drawingInfo` and into the export header (**T15**).
9. **Compute the spread** from `ens32max − ens32min` on the same windows, and `gap_pct_of_spread` per
   horizon. This is the app's headline denominator (**T16**).
10. **Emit** `cells-a.geojson`, `cells-b.geojson` (12 horizons × 10,667 cells, `visibility` driven by the
    horizon filter), `trajectory-series.geojson` (12 features), and the ESRI `drawingInfo` for each.

### 5.2 The synthetic register (build time, seeded and labelled)

11. **Pull the anchor.** One request per county:
    `https://ffiec.cfpb.gov/v2/data-browser-api/view/aggregations?years=2023&counties={fips}&actions_taken=1`
    — 58 requests, **not** a comma list (a comma list unions into one row). Record the county sum and the
    statewide total and print the residual (**T22**). **Do not pass `variables`** — it is silently ignored
    (**T21**), so the register carries **no LTV and no valuation**.
12. **Allocate and place.** `numpy.random.default_rng(20260818)`. 2,000 assets in proportion to county
    origination counts → **1,996 after rounding; print 1,996, not 2,000**. Each asset gets a uniformly
    drawn LOCA cell whose centre falls inside its county, and an `exposure_usd` equal to that county's
    published mean origination amount.
13. **Join and precompute.** For each asset × horizon: `value_a_c`, `value_b_c`, `class_a`, `class_b`,
    `ever_moves`. The join is point-in-cell, computed once, with its vintage attached — **not** a runtime
    Turf run.
14. **Label it.** The persistent notice bar carries `asset register SYNTHETIC, seed 20260818`, and so does
    every export. Never the status line.

### 5.3 Assemble the app

15. `/new-app` with the §2.1 silhouette and the §2.4 `ThemeSpec`; `theme-switch` `initial: "light"`.
16. `/create-map` writing `layers.json` with `cells-a`, `cells-b`, `assets`, `trajectory-series`
    (`visibility: false`), EPSG:4326, keyless catalog basemap `osm` (pair `osm-dark`), `theme.basemap.follow: true`.
17. `/symbology` on `cells-a` and `cells-b` — **the same `classBreaks` renderer object on both**, authored
    once and referenced twice so they cannot drift. `/symbology` on `assets` — `esriSMSCircle` (never
    `esriSMSPath`), with the **movement ring** as a second class driven by `class_a <> class_b`.
18. `/popup` on the cell layers — the popup text reads *"this asset falls in a cell where…"*, prints both
    pathway values, both classes, the spread, the window, the cell size and the vintage, and **never**
    states a property-level projection.
19. Compose the swipe surface (two `<StrataMap>`, two stores) and author `connections` 1–12 from §2.6.
20. `/export` — wire connection 12 and confirm the provenance strip renders **in the PDF**, not only on
    screen.

### 5.4 The CMIP6 upgrade — specified, costed, not in this build

Named so it is a plan rather than a footnote. Replace §5.1 steps 1–3 with a Zarr ingest from
`s3://cadcat/loca2/ucsd/{model}/{ssp}/{member}/day/tasmax/d03/` (CC BY 4.0, anonymous). Three
requirements, all measured in §4.9 and all binding:

- **Fix a common model-and-member set across both pathways and print it** — as published the ensembles are
  33 / 62 / 34 model-members with a different model missing from each (**T18**). Without this the panes
  differ partly by *who is in the ensemble*.
- **A Python ingest** — the stores are blosc/lz4 Zarr (**T19**); `zarr` + `numcodecs`, not an HTTP fetch.
- **The gain:** cell `d03` = **3 km** against the shipped 6 km, per the publisher's own README. Everything
  else in §2 is unchanged — the same skeleton, the same rail, the same noise-floor test, which is the point
  of separating the substrate from the design.

**Porting to a market with no state downscaling programme** is a **re-sourcing exercise, not a
re-configuration**: the cell goes to 25 km (NEX-GDDP-CMIP6, keyless, but 244 MB per model × scenario ×
variable × year — **T17**) or 50 km (ISIMIP3b), the pathway set changes, and with them the credibility of
every per-asset sentence the app prints. The cell-size line in the notice bar changes with it.

---

## 6. Verify the app

Run in this order; the first four are gates, not checks.

**Gate A — the comparison is a comparison.**
1. Both panes render from **one** `classBreaks` renderer object and **one** legend. Change a break in
   `layers.json`, rebuild, and confirm **both** sides move. Two independently classified panes is not a
   comparison and is a build failure, not a styling issue.
2. Pan and zoom the left pane — the right follows. Then pan the **right** — the left follows.
   **Bidirectional or it is a bug** (connections 1–2).
3. Drag the divider across an asset carrying a movement ring; its cell changes class and nothing about the
   asset layer changes. The assets are one layer, not two.

**Gate B — the horizon axis is honest.**
4. Step every horizon 2030 → 2085 with `←`/`→`. The KPIs, the gauge, the movers table and the trajectory
   marker all move. Confirm the app offers **no horizon beyond 2085** (**T10**) and that 2085 is labelled
   as a **29-year** window (**T14** window discipline).
5. Confirm no horizon label is drawn from `rstores.event` — spot-check that the 2085 layer is not tagged
   2006 anywhere on screen or in the export (**T5**).
6. Confirm the divergence curve is **monotonic in `gap_c`** across the twelve horizons, and that the
   `cells_moved` count is displayed **beside** `gap_c` and never alone (**T15**).

**Gate C — the honesty surfaces are present and persistent.**
7. The notice bar carries, at all times: *modelled scenarios not forecasts · LOCA/CMIP5 with the
   2016-04-02 production date · cell 0.0625° ≈ 6 km drawn as cells · 32-model ensemble mean · asset
   register synthetic with the seed · no NGFS pathway rendered*. It is a **notice bar, not the status
   line** — reload the app under a throttled network and confirm load progress never overwrites it.
8. The `exheat` entry in the variable selector is visibly **withheld with its reason** (**T13**), not
   silently absent.
9. Zoom to the maximum and confirm cells are drawn as **cells** — no interpolation, no smoothing, no
   contouring anywhere.
10. Open a cell popup and an asset popup: both read *"falls in a cell where…"*. **No per-property
    projection appears anywhere**, and no combined multi-pathway score exists.
11. Counts keep their denominators (`179 of 1,996`, `875 of 10,667`) and the synthetic and measured
    readings are **never summed into one figure**.

**Gate D — the number survives the export.**
12. Export the current reading. The PDF carries both pathway names **with the LOCA production date**, the
    substrate and cell size, the climatological window and its `n_years`, the ensemble, the **break set**,
    the counts, the noise-floor percentage and the register seed. A figure that leaves the app without its
    provenance is the failure this app exists to prevent.
13. The deep link round-trips pathway, horizon and any isolated legend class.

**Reproducibility.**
14. Delete the generated register, rerun with seed `20260818`, and confirm **1,996** assets and the §4.8
    table reproduce exactly. A seeded register that does not reproduce is not a seeded register.
15. Re-run the §4.7 measurement and confirm `gap > spread` is **0.00 %** at every horizon (**T16**). If a
    future vintage changes that, the app's headline sentence changes with it — and that is the app working.

**Suites.** Unit tests over the ingest for **T7** (both encodings, both nodata conventions), **T11**
(reprojection — a mask returning 0 cells must fail loudly), **T5** (year parsed from the slug), **T15**
(the non-monotonic case is rendered, not smoothed) and the class-break identity between panes. Full build
gate: `building-apps.md` §7.

---

## 7. Harvest — gaps to carry into `strata/docs/troubleshooting.md`

Each of these is a finding this build produced that is not specific to this recipe.

1. **`swipe` cannot be authored from JSON.** `swipe.props.left` / `.right` are `ReactNode`, so the one
   widget that carries the compare silhouette is unreachable from a pure-JSON `AppLayout` — the only
   registry widget with that property. **Proposal:** accept `LayoutNode` (or `{node: LayoutNode}`) for
   `left`/`right` and resolve it through the same renderer as `ContainerNode.children`, so a compare app
   can be authored declaratively. **Until then:** the fallback is a `splitter` with two `map` widgets and
   `extentChange → panTo` both ways, which is the same silhouette with a hard divider. Add a manifest note
   to the `swipe` row.
2. **Two `map` widgets need two stores, and the app context provides one.** `<StrataApp>` shares a single
   store, so two maps with different layer sets cannot both be store-driven declaratively. This is the
   real blocker behind (1) and is worth a manifest paragraph of its own — every compare/inset app in the
   library will meet it.
3. **`views` does not yet emit `viewChange` on the bus.** `mapState` is applied, so a `views` stepper drives
   the map, but a `views` node cannot be a `from` endpoint in `connections`. Any design using `views` as its
   primary control must derive everything downstream from the **source**, not from a connection. Worth
   stating in the manifest §4.1 note, which currently records the emitter as pending without saying what a
   design should do in the meantime.
4. **A "soft 404" trap class.** `cal-adapt.org` serves `/404.html` at **HTTP 200** for every unknown path
   (**T13**), joining the already-recorded 403-with-a-244-KB-body and 302-to-a-key-page patterns. The
   general rule belongs in troubleshooting: **a status code is not an availability verdict — check the body
   and the final URL.** Here it cost the licence page and a variable definition.
5. **The `crs` member is back, and it lies by omission.** RFC 7946 removed the GeoJSON `crs` member, so
   most readers ignore it — and `api.cal-adapt.org` returns **EPSG:4326 from one endpoint and EPSG:3857
   from another**, declaring each only there (**T11**). Rule: **when a GeoJSON response carries a `crs`
   member, read it; when it does not, verify the first coordinate is plausibly degrees.** A metre value
   read as a degree fails silently — the mask returns zero features and looks like a filter bug.
6. **Mixed raster encodings inside one product family** (**T7**, **T8**): float32 striped with a `1e30`
   nodata sentinel beside float64 tiled with `nan`, plus an API document that reports `nodata: null` for
   the file that has one. Rule: **read nodata from the raster, handle both sentinel and NaN, and never
   trust a service document's nodata field.**
7. **A timestamp field that is constant across a series** (**T5**). `rstores.event` returns the series
   begin date on every raster. Rule for any time-stepped raster source: **verify that the time field varies
   before binding a time axis to it** — a constant timestamp is indistinguishable from a working one until
   the labels are read.
8. **Climatological windows versus model years** (**T14**) — a general rule for any climate-projection app,
   not just this one: stepping single model-years produces a non-monotonic signal that reads as
   re-convergence. Belongs in `find-and-verify-data.md` as a step in the climate-source probe.
9. **A comparison whose ensembles differ** (**T18**). Rule: **before comparing two model scenarios, count
   the members on each side.** LOCA2 publishes 33 / 62 / 34 model-members across three SSPs with a
   different model missing from each; an ensemble mean over them compares membership as much as forcing.
10. **Class-break sensitivity in change counts** (**T15**). A count of features that changed class is a
    function of the breaks as much as of the data, and it can fall while the underlying difference rises.
    Rule: **publish the break set beside every change count, and show the continuous difference too.**
11. **Open item, not a trap: the classic Cal-Adapt LOCA rasters have no retrievable licence.** Redistribution
    rights must be cleared with the California Energy Commission before the derived cells ship inside a
    customer deployment (**T13**). Recorded here so it is chased, not assumed.

---

## 8. Sources

**Scenario substrate — probed 2026-08-18, literal output in §4**
- Cal-Adapt API root and series index — `https://api.cal-adapt.org/api/` · `…/api/series/?pagesize=500`
- LOCA raster documents and GeoTIFFs — `…/api/rstores/tasmax_year_{ens}_{scen}_{year}/`, `image` at
  `…/media/img/{id}/…LOCA_2016-04-02.16th.CA_NV.tif`; XYZ tiles at `…/tiles/{slug}/{z}/{x}/{y}.png`
- Published cell layer (probed, **not used** — T12) — `…/api/locagrid/`
- Boundaries from the same API (EPSG:3857 — T11) — `…/api/states/` · `…/api/counties/`
- Cal-Adapt Analytics Engine catalog — `https://cadcat.s3.amazonaws.com/cae-zarr.csv` (949,141 bytes,
  last modified 2026-08-13) · bucket README `…/cadcat_s3bucket_readme.txt` (9,552 bytes, **CC BY 4.0**,
  `grid_label d03 = 3 km`) · LOCA2 stores `s3://cadcat/loca2/ucsd/…/d03/` · GeoParquet boundaries
  `…/parquet/ca_counties.parquet`, `…/parquet/ca-census-tracts.parquet`
- NASA NEX-GDDP-CMIP6 — `https://nex-gddp-cmip6.s3.us-west-2.amazonaws.com/` (anonymous, 35 models,
  ssp126/245/370/585)
- ISIMIP3b — `https://data.isimip.org/api/v1/datasets/?simulation_round=ISIMIP3b&…` (HTTP 200)
- CMIP6 terms of use — `https://pcmdi.llnl.gov/CMIP6/TermsOfUse/TermsOfUse6-2.html` (named by the cadcat
  README)

**Pathways that disqualified themselves — probed 2026-08-18**
- NGFS Scenarios Portal, Data & Resources — `https://www.ngfs.net/ngfs-scenarios-portal/data-resources/`
  (301 → 200, 91,885 bytes; the Kotz et al. 2024 **retraction notice**; next long-term release stated as
  end of 2026)
- NGFS-IIASA Scenario Explorer — `https://data.ene.iiasa.ac.at/ngfs` (1,847-byte SPA shell; every API
  path 404)
- NGFS Climate Impact Explorer — `https://climate-impact-explorer.climateanalytics.org/` (9,853-byte
  JS application; no anonymous API at the routes probed)

**Reporting geography and the published anchor for the synthetic register**
- Census TIGERweb ACS2022 — `https://tigerweb.geo.census.gov/arcgis/rest/services/TIGERweb/tigerWMS_ACS2022/MapServer/78`
  (Counties, *"January 1, 2022 vintage"*, 58 in CA) and `…/MapServer/6` (Census Tracts, 9,129 in CA).
  `Source: U.S. Census Bureau` — public domain.
- CFPB / FFIEC HMDA Data Browser aggregations —
  `https://ffiec.cfpb.gov/v2/data-browser-api/view/aggregations?years=2023&counties={fips}&actions_taken=1`
  (CA 2023: statewide 433,460 / $231.67607 bn; 58 counties 431,473 / $228.8749 bn). Public domain,
  build-time only.

**Obligations and supervisory record — page-verified 2026-08-18 (§1)**
- IFRS S2 *Climate-related Disclosures*, June 2023 — ¶22 and ¶22(b) on climate resilience and scenario
  analysis, including the requirement to disclose the scenarios used, their sources and the time horizons
  considered, and the rule that horizons must reflect when risks become financially material.
- Federal Reserve, *Pilot Climate Scenario Analysis Exercise: Summary of Participants' Risk-Management
  Practices and Estimates*, published 9 May 2024 — six participants; the transition module used **Current
  Policies and Net Zero 2050**; the physical module fixed **2050** for every participant and varied
  severity instead; participants reported *"limited differentiation between the scenarios over the 10-year
  horizon"*, and no participant reports the year at which the pathways separate.
- California SB 261 (Climate-Related Financial Risk Act, HSC § 38533) — biennial reports for entities over
  $500 m revenue doing business in California, aligned to TCFD or IFRS S2, first due 1 January 2026;
  **enjoined 18 November 2025** pending a First Amendment appeal, with CARB confirming it will not enforce
  the 1 January 2026 date. **The statute stands; enforcement is paused — state both halves.**

**Published brief**
- `https://tabaqat.net/solutions/financial-services` — category page, read 2026-08-13. No per-solution page
  yet; the solution slug returns 404. Generator: `strata-website/src/pages/categories.rs`,
  `Category { slug: "financial-services" }`.

**Library references used while building**
- `recipes/COMPONENT-MANIFEST.md` — widget props, layout nodes, the trigger→action matrix, `ThemeSpec`,
  and §10 the freestyle charter.
- `strata/docs/guide/app-design.md` — silhouette families, the house defaults, the honesty surfaces and
  the 4.5:1 contrast rule measured in §2.4.
- `strata/docs/how-to/find-and-verify-data.md` §2 — the seven-step probe used throughout §4.
- `strata/docs/troubleshooting.md` — read before binding; §7 above lists what this build adds to it.
