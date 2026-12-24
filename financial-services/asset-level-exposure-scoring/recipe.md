# Recipe — Asset-Level Exposure Scoring (Financial Services)

> **State: RESEARCHED — buildable.** §1 is page-verified, §3 and §4 are curl-verified against live services
> with literal output, and §2 is designed against what §4 actually found. `/recipe` may build this.

**Template:** `open-design` — the silhouette is **"the return-period ladder"** (a scoring workbench; §2).

**Published brief** — verbatim from [tabaqat.net/solutions/financial-services](https://tabaqat.net/solutions/financial-services),
read 2026-08-13:

> **Asset-Level Exposure Scoring** — تقييم التعرّض على مستوى الأصل · Status: **Soon**
> EN: "Score every asset in a portfolio across perils and return periods"
> AR: "درجة لكل أصل في المحفظة عبر المخاطر وفترات التكرار."
> Standard: **IFRS S2 physical risk**

*The brief is quoted as published, in both languages. **The application itself ships English only** — one
language, LTR throughout, no language switcher and no bilingual labels (§2.7, §2.11).*

**The buyer, and why the choice matters.** The named buyer for this solution is a head of climate risk at a
**bank or an insurer**. An insurer reads a portfolio score differently from a lender — underwriting appetite
rather than credit exposure — so §1 must pick one of the two and design for it rather than splitting the
difference. **§1.0b picks the lender**, and records the insurer reading as deliberately out of scope.

> **Scope (honest) — the category boundaries apply, and they are restated as rules in §2.11.** The asset
> register is proprietary. This is an **analytics layer over the customer's own data — not a system of
> record**, deployed **on-prem behind the perimeter and SSO**, with **no keyed provider and no external call
> the app cannot make from inside a bank's network**. Public data supplies the hazard layers. Proximity is
> **distance, never true drive-time** — a ring is a labelled straight-line buffer unless this recipe names a
> self-hosted routing engine, and it names none. Freshness is **near-real-time by refresh, not streaming**.
> Access is **team-level**, because per-user row-level entitlements wait on the auth release. A score
> produced here is a **screening indicator, not a catastrophe-model output**, and every screen and every
> export must say so — the benchmarks in §1.0d sell modelled output, and blurring that line is the one claim
> this app cannot defend. Template assets are **synthetic, seeded and labelled on screen**; public hazard
> data is **never** synthesized. **Analytics only** — no per-feature write path until the auth/editing
> release.

---

## 1. Study — RESEARCHED (page-verified 2026-08-18; sources in §8)

**The gate first.** This app was held pending proof that the hazard products of the market in scope publish
**more than one return period, for more than one peril**. They do — and the proof changes the app.

### 1.0 The severity ladders California actually publishes

Page-verified against the publishers' own documentation. **Nothing here has been probed** — every service
identity, field name and value shape is still owed to §4.

| Peril | Levels actually published | Publisher & product | Form | Vintage read |
|---|---|---|---|---|
| **Flood — advisory, statewide** | **100-year · 200-year · 500-year** | California DWR **Best Available Maps (BAM)**, ArcGIS map service `BAM2023` on `gis.water.ca.gov`; viewer at `gis.bam.water.ca.gov/bam/` | polygon | updated **December 2023**; originally SAC-SJ Valley (2008), since **expanded to all counties in the State** |
| **Flood — regulatory** | **1% annual chance (100-year)** and **0.2% annual chance (500-year)** | FEMA **National Flood Hazard Layer**, public REST map service on `hazards.fema.gov`, plus county/state GIS downloads from the Map Service Center | polygon | continuously amended per panel |
| **Earthquake — ground shaking** | **~475-year (10% in 50 yr) · ~975-year (5% in 50 yr) · ~2,475-year (2% in 50 yr)**; the model is stated as valid for return periods **from ~475 to ~10,000 years** | USGS **2023 50-State National Seismic Hazard Model**; hazard curves and uniform-hazard ground-motion grids in the ScienceBase data release; `nshmp-haz` services accept a `returnperiod` in `[1..4000]` | **grid / hazard curve**, not a zone | 50-state update completed **2 January 2024** |
| **Extreme precipitation** | **1-year through 1,000-year**, 5-minute to 60-day durations, 30 arc-second resolution | NOAA **Atlas 14 Volume 6 (California), v2.3** via the Precipitation Frequency Data Server | grid | v2.3 |
| **Wildfire** | **NONE. No return period is published at all.** | CAL FIRE / OSFM **Fire Hazard Severity Zones** — Moderate / High / Very High, described as hazard "over a 30 to 50-year period", and explicitly *hazard, not risk* | polygon | **2025 rollout**; Local Responsibility Area maps completed **24 March 2025** |
| **Earthquake — regulatory zones** | **NONE stepped.** Zones of Required Investigation for liquefaction and earthquake-induced landslide: a single mapped condition | California Geological Survey, under the Seismic Hazards Mapping Act 1990 | polygon | by quadrangle |
| **Multi-peril composite** | **NONE — annualized.** Expected Annual Loss built from an *annualized frequency*; severity is integrated away | FEMA **National Risk Index** | tract / county | — |

**GATE VERDICT: PASSED, and re-specified.** Two perils clear the bar comfortably — flood carries **three**
published levels statewide on one December-2023 service, and earthquake carries **three** standard
probability levels on a national model published as grids that can be staged inside a perimeter.
Precipitation adds a third peril with ten levels if the design wants it. The app has a protagonist.

**But the ladders do not line up, and that is the finding.** Flood steps **100 / 200 / 500**; earthquake
steps **475 / 975 / 2,475**; wildfire does not step at all. There is no year at which all three perils have
something to say. **A combined score "at 1-in-100" is therefore a fiction in California** — the trap this
recipe's own §3 anticipated, now confirmed as fact rather than caution. The consequence is binding on §2:
**the app steps each peril on that peril's own published rungs and refuses to emit a combined score**,
saying so on screen. What it emits is a per-peril band and a per-peril movement count.

**A second asymmetry, equally binding.** Flood is a **polygon** — an asset is inside the 200-year outline or
it is not, and a band change between levels is a *published fact* the state drew. Earthquake is a
**continuous grid** — a band change between 475 and 2,475 years depends on **class breaks this app chose**.
The two cannot be presented as the same kind of statement. Every quake band must carry its break set;
every flood band must carry the map and panel date that drew it.

**And one rung is a law, not a modelling choice.** The 200-year level is not decorative. The Central Valley
Flood Protection Act of 2008 (SB 5) sets a **200-year urban level of flood protection** for the
Sacramento–San Joaquin Valley, and cities and counties there were required to amend general plans, zoning
and building regulations to it. So an asset can sit **outside** the FEMA 1% floodplain — which is the line
almost every portfolio screen is drawn at — and **inside** the state's 200-year outline, where a legal
threshold applies to it. That single crossing is the most defensible thing this app can show, and it exists
only because California publishes a rung between the two FEMA levels. Note the precision: the **200-year
map is statewide**; the **200-year obligation is Central Valley only**. The app must not imply otherwise.

### 1.0a The one business question

> **At which published severity level does this asset change hazard band — and for which perils does no
> published level exist at all?**

**The decision it drives.** Which assets get a survey, a repricing, or an exclusion — that is, **what a
policy threshold written at "1-in-100" is silent about**. A credit or climate-risk policy stated at a single
severity is a statement about one line on one map; this app names the assets that sit close enough to that
line for the choice of line to be the whole answer.

**The rules and obligations that decide it.**
- **IFRS S2 ¶29(c)** — the cross-industry metric: *the amount and percentage of assets or business
  activities vulnerable to climate-related physical risks*. The standard does not prescribe how "vulnerable"
  is determined, which is precisely why the threshold has to be shown rather than assumed.
- **IFRS S2 ¶22 and ¶25** — the entity must disclose the **inputs, assumptions and methodologies**, the
  scenarios and their sources, the time horizons, and the **significant areas of uncertainty**. A screening
  output that cannot name the map, the panel date and the severity level behind each classification cannot
  be used as evidence for these paragraphs. This is the app's actual product requirement.
- **The jurisdiction's own mapping conventions**, which are the source of the rungs: the NFIP 1% / 0.2%
  convention embedded in the NFHL; SB 5's 200-year urban level of flood protection; the Seismic Hazards
  Mapping Act zones; the 2025 Fire Hazard Severity Zone rollout.

### 1.0b The buyer of record — the lender, not the insurer

The internal record names this buyer as "head of climate risk, **bank or insurer**." **This §1 picks the
lender and designs for it.** Three reasons, in order:

1. **The insurer's reading is already served elsewhere in the family.** Underwriting appetite is decided one
   address at a time, with a verdict, and that surface — one pin, one address, per-peril panes, never
   averaged into a grade — is a different product in this suite. Building it twice is the failure this
   study exists to prevent.
2. **IFRS S2 ¶29(c) is an entity-level disclosure obligation**, and inside a bank it lands on the
   climate-risk function, not on an underwriter. The buyer of record is the person who signs the
   physical-risk methodology note.
3. **The data model is the lender's.** An asset register with a location, a value and a valuation date, read
   in bulk and re-read every reporting cycle, is a book — not a submission.

The insurer reading is recorded as **deliberately out of scope**, not as an omission.

### 1.0c Honest scope — and where the honesty has to be visible

- **A screening indicator, not a catastrophe-model output.** It reports where an asset falls against
  **published mapping**; it does not model damage, loss or a premium. This must be persistent on screen and
  in every export — it is the one claim the app cannot defend if blurred.
- **No combined multi-peril score.** Per the ladder mismatch above: per-peril bands only.
- **Not a system of record.** An analytics layer over the customer's own data; it coexists with whatever
  risk and GIS stack the institution runs and never presents itself as authoritative.
- **On-prem, behind the customer's perimeter and SSO.** No keyed provider, no external call the app cannot
  make from inside a bank's network. This has a sharp consequence for earthquake: the USGS hazard **web
  service** would require sending each asset's coordinates out of the perimeter one request at a time —
  where the assets are, and what they are worth. That is a **security finding, not a rate-limit
  inconvenience**. The seismic layer must be the **staged grid**, held inside the perimeter; the point
  service survives only as an out-of-perimeter convenience for a demo, labelled as such.
- **Unscorable is a first-class state, not a zero.** Wildfire publishes no return period; DWR states plainly
  that its maps "may not identify all areas subject to flooding"; NFHL panels do not cover everywhere.
  *No published level here* must never render as *low*.
- **Analytics only.** No per-feature write path and no per-user row-level entitlements until the
  auth/editing release — design for **team-level** views.
- **Near-real-time by refresh, not streaming.** Hazard mapping changes on a publication cycle measured in
  months; the app states its vintage rather than implying freshness.
- **Distance is straight-line.** Any proximity measure is a labelled geodesic buffer, never a drive time.
- **Template data is synthetic.** The asset register is synthetic, seeded from a fixed recorded RNG seed,
  derived from published *figures* and never from published *geometry*, and labelled on screen with a
  persistent notice. Public hazard data is never synthesized: a lane with no source renders empty with its
  citation.

### 1.0d The incumbent landscape — page-verified, and the scaffold's premise was wrong

Each of these was read on 2026-08-18; what was read is cited in §8.

| Product | What it actually does | Does it expose a return period? |
|---|---|---|
| **Climate X** — Spectra, Adapt, Carta | Spectra translates physical risk into **financial loss metrics at portfolio and asset level** across ~11–12 EU-Taxonomy-aligned hazards (river / surface / coastal flood, wildfire, landslide, subsidence, North Atlantic storm, tropical cyclone, storm surge, drought, extreme heat); damage curves calibrated by building use and region; a 1.5-billion-asset building database; a 30 m global asset-level wildfire model; RCP and SSP pathways to 2100 at up to 5-year intervals; reporting "in a few clicks" for IFRS S2/TCFD, CSRD, EU Taxonomy, ECB and SEC. Markets itself on a **"glass-box methodology"**. | **Not on the public methodology page.** Outputs are risk ratings and loss estimates. |
| **XDI** (Cross Dependency Initiative) | Climate Risk Engines resolve an asset into **engineering and construction elements** and analyse it "to the point of failure". Headline metrics are **VAR%** — the technical insurance premium as a percentage of replacement cost — and **MVAR%**, the maximum VAR% reached up to a stated year; both are described as derivatives of **Annual Average Loss**. Failure Probability is an **annual** probability. Scenarios RCP, SSP, NGFS. | **No — the opposite.** It integrates severity away into an annualized number; which return period drove it is not recoverable from the output. |
| **Jupiter Intelligence** — ClimateScore Global | Multi-hazard asset-level metrics: flood, wind, heat, wildfire, drought, hail, earthquake. 22.3 billion locations, 22,000+ metrics per location; three IPCC-aligned scenarios in 5-year increments to 2100. Delivery is a **SaaS application and enterprise API**. | **Yes, explicitly** — customizable return periods of **2, 5, 10, 20, 50 and 100 years for all hazards**, extended to **200, 500 and 1,000** for flooding and extreme wind. |
| **Moody's / RMS** — Climate on Demand & CoD Pro | API-delivered hazard and financial-impact scores across flood, heat stress, hurricane/typhoon, sea level rise, water stress and wildfire; RCP and NGFS scenarios with projections to 2100; Mean and Tail Risk financial-impact metrics. | **Yes** — CoD Pro uses **Return Period Damage Ratios** for portfolio stress testing "at exceedance probabilities". |
| **First Street** (roster miss — added) | Building-specific 30-year risk for flood, fire, wind and heat across every US property. The consumer product is an opaque integer: **Flood Factor 1–10**. | **Split.** The score is opaque; the **API returns flood depth broken down by return period**. |
| **Cape Analytics** | Building characteristics from imagery — roof type, condition, footprint. **Acquired by Moody's, January 2025**; partnered with HazardHub. | Not a hazard-severity product. |
| **HazardHub** (Guidewire) | 1,400+ P&C risk factors for any US address via API; hazard scores as **letter grades A–F** (wildfire, earthquake, wind, hail, fire suppression). | **No.** |
| **ZestyAI** | Property-level Z-FIRE, Z-FLOOD, Z-WIND. Z-FIRE emits **L1** (probability the property falls inside a wildfire perimeter) and **L2** (probability of structural damage given that); filed and approved across the western US. | **No** — annual probabilities, not a stepped ladder. |
| **FFIEC/CRA tooling, Kalibrate, Buxton, Placer.ai** | Assessment-area compliance reporting and network catchment/footfall planning. | **Not benchmarks for this app** — they carry no hazard-severity surface. Recorded and set aside. |

**The scaffold's premise does not survive.** It assumed "most scores arrive as an opaque 1–100 with no
decomposition and no return period attached." That is true of **First Street's public score, HazardHub's
letter grades and ZestyAI's probabilities**, and true of **XDI by construction**. It is **false of Jupiter
and false of Moody's RMS**, both of which step return periods deliberately and say so. Any §2 built on
"nobody else has a return period" would be building on a claim that fails the first competitive question.

**So the gap has to be stated honestly, and it is two things.**

1. **Procurement, not capability.** Every product above is delivered as **SaaS or an API**; none publicly
   documents an in-perimeter deployment. Using any of them means transmitting the asset register — where
   the assets are and what they are worth — outside the institution. In this category that is the
   procurement gate, and it is the reason an in-perimeter screening app is buyable at all. This is a
   deployment fact, not a number.
2. **Harmonisation, which is the number.** Every vendor that does expose return periods exposes **its own
   harmonised grid** — Jupiter's 2/5/10/20/50/100 across all hazards, Moody's damage ratios across perils,
   XDI's single annualized VAR%. That harmonisation is a **model output**, and under IFRS S2 ¶22/¶25 it is
   exactly the kind of input and assumption the preparer must disclose and defend. **No vendor tells a bank
   what the officially published maps of its own jurisdiction say, or that those maps disagree with each
   other about severity, or where they say nothing at all.** A supervisor asks about the NFHL panel and the
   state's 200-year outline. A model grid is not an answer to that question.

### 1.0e The number that would be NEW

Two counts, both computed against **what the jurisdiction published**, neither obtainable from any product
above:

> **"Of 1,975 assets, 41 change flood band between the two levels California publishes as regulatory — the
> 1% and the 0.2% annual chance — and 12 of those 41 sit outside the FEMA 1% line but inside the state's
> 200-year outline, where an urban level of flood protection applies. A further 318 assets have no published
> recurrence for wildfire at all, so no severity-indexed statement about them exists at any return period."**

- The **band movers** are new because the benchmarks answer on a harmonised modelled grid, not on the
  published regulatory map; and the 200-year rung — the crossing that carries a legal threshold — exists in
  no vendor's standard ladder as a *mapped state outline*.
- The **assets with no published ladder** are new because every benchmark fills that gap by modelling it.
  Reporting the gap as a count, rather than filling it, is the honest move and the one a disclosure
  preparer can actually cite.

Both counts are derived from state, never asserted; both travel into the export with the map name, panel
date and severity level that produced them. **The figures in the block quote above are illustrative** — the
measured counts are in §4 (T13–T16) and the claim as it actually ships is §2.10: **165 of 2,000 flood band
movers, 28 crossing the 200-year outline outside the 1 % SFHA, 1,566 unscorable for flood, and 2,000 with no
published wildfire recurrence.**

⚠ **The novelty claim is narrower than it first looked, and §2.10 states the corrected version.** It is *not*
that "a single-score product cannot express band instability" — Jupiter and Moody's/RMS both can. The novelty
is the **published-map basis**, the **200-year crossing as a mapped state outline**, and the
**no-published-level count reported rather than modelled away**. §4 added a fourth, which no product that
harmonises first can show: the two ladders are **not equally informative** (8.3 % of the register moves band
on the flood ladder, 92.4 % on the earthquake ladder), which is the measured reason this app refuses a
combined score.

### 1.0f Honest mismatch — the build market is not the buyer market

**Say this plainly, because it decides how the build is read.** The market this app is verified against is
**US-California**, and that is where the data is: three mapped flood levels on one December-2023 state
service, three seismic probability levels on a national model, a 2025 wildfire zone rollout, and ten
precipitation levels — all public, all citable, all reachable without a key.

**That is not where the buyer is.** The named US prospects for this category are **Maryland-based**, and the
primary internal targeting is **Saudi-first**. Neither market has this substrate. Maryland has the NFHL and
the USGS model but no state analogue to DWR's 200-year outline and no CAL FIRE zoning, so the ladder is
shorter and the SB 5 argument does not exist there at all. Saudi Arabia and the wider GCC have **none of
it** — no NRI, no NFHL, no FHSZ — and hazard mapping, its publication conventions and its return periods
must be sourced locally against a SAMA-type mandate rather than IFRS S2 alone. **The California build is
where the data is verifiable, not where the buyer is**, and the recipe should be read as a proof of the
method, not as a shippable deployment for either named market. Porting it is a **re-sourcing exercise, not a
re-configuration** — the rungs themselves change, and with them the app's headline number.

**Out-of-scope finding, recorded not designed.** A Saudi/GCC deployment would eventually need an Arabic
surface. **This app has none** — no Arabic, no RTL, no language switcher — and adding one is not a decision
this study makes. Recorded here so it is not rediscovered as a surprise.

### 1.1 Sibling collisions — stated as devices, so the finished recipe stands alone

The finished recipe cannot point at another file, so every boundary below is written as a **device
description and a prohibition**, not as a cross-reference. Each names a surface that already exists
elsewhere in the library and must not be rebuilt here.

**1 · The weight-sensitivity argument — the swing slate / flip meter. Forbidden as this app's argument.**
There is a shipped site-selection product whose entire purpose is *what the score is made of, and how far
the assumptions must move before a different option wins*: sliders that change the weighting, a slate that
re-ranks live, and a meter that names the exact weight at which the leader flips. **That argument is spent.**
This app may expose weights as a **configuration surface** — a settings affordance that records what went
into a band — but the moment weight movement becomes the thing the user plays with, this app has become the
other one with a different dataset. **The protagonist here is the published severity level, and nothing
else may occupy that role.**

**2 · The brushable chip-row cross-filter over a chart rail. Forbidden outright.**
There is a portfolio-exposure product built on a rail of brushable charts beside a hero map, where brushing
a band or a value range re-scopes the map and every sibling chart, filters **stack into a visible chip row**
with a per-chip `×` and a Clear-all, and the headline is a **portfolio total** — value inside a published
hazard zone, and value where no hazard map speaks. **This app ships no chip-row cross-filter of any kind.**
The reciprocal boundary holds in the other direction and is what keeps the two apart: **that product ships
no return-period control**, because its number is defined by the single published zone it reports and
cannot be stepped. The separation is not the verb — "explore" versus "score" is not a product boundary —
it is the **unit of analysis**: that app answers at the **portfolio total**; this one answers at the
**individual asset's band**. Neither headline survives on the other's terms.

**3 · The pathway/horizon comparison — two synced panes, a divider, a divergence readout. Forbidden.**
There is a scenario product whose signature is stepping a **time horizon** while two panes advance together
under two different emissions pathways, sharing one legend and one class-break set, with a readout naming
the first horizon at which the two stop agreeing. **This app varies severity at a single point in time and
never varies time or pathway.** No horizon control, no pathway selector, no A|B divider, no divergence
readout. Two axes, two apps: that one owns *time and pathway*, this one owns *severity*. Neither may carry
the other's stepper.

**4 · The single-address report sheet. Forbidden.**
There is an outward-facing product that takes **one address**, drops a pin, and answers with a rail of
per-peril inset panes — each with its own published class, its own dashed line and label to the nearest
differing boundary, and its own vintage — assembled into a printable sheet, and which is structurally
prevented from averaging the perils into a single grade. **This app has no address search, no pin drop and
no single-property verdict.** It is the portfolio-side workbench: many assets, ranked and banded, with no
verdict issued about any one of them.

**5 · The switchable-definition card. Forbidden in the form the inclusion product uses — and the distinction
is fine enough to state explicitly.**
There is a coverage product whose argument is that a **standard is contested**, and which therefore offers
the user competing definitions of the same measure and shows how much the choice moves the answer. This app
looks adjacent, because it also offers the user more than one threshold. **It is not the same move.** That
app offers **alternative definitions somebody could argue for**; this app steps **the levels one publisher
actually published**, and offers no alternative to them. There is no "choose your standard" card here, no
side-by-side pair of competing readings, and nothing on screen invites the user to prefer one definition
over another. The rungs are given; the app reports which one you are standing on.

**6 · The completeness rack and the accumulating tray. Neither belongs here.**
One sibling product counts **framework requirements** against evidence and shows a sticky
`n of m evidenced` counter; another accumulates **figures into a tray**, pairs each with the claim it
supports, and flags claims with no figure behind them. **This app produces neither.** Its output is a
**scored asset register** — an export carrying, per asset, the peril, the published severity level, the
band, the map and panel date behind it, and the screening-indicator notice. It may be *cited* by a
disclosure or a board pack; it does not assemble one.

**The distinguishing axis, restated for the build.** Every sibling above is separated from this app by the
same thing: **this app varies the published severity level and answers at the individual asset.** Nothing
else in the family does both. Build on that and the family stays legible; drift from it and this app has no
reason to exist.

## 2. UI design spec

**Template:** `open-design` — the silhouette is **"the return-period ladder."** No library shape carries a
*stepped severity axis with a per-asset decomposition*, which is why this app is designed freely rather than
scaffolded. Everything a builder needs is written out below; nothing here requires looking an id up
elsewhere.

### 2.0 The assigned skeleton, written out in full

This is the shape the app must have. It is stated here as the contract, before any of §4's findings are
applied to it:

> The **return-period control sits in the header, sized as a primary control**, steppable from the keyboard,
> because it governs every number below it. A **score rail** stands beside a hero map and carries the
> distribution at the current rung, a **band-change counter** naming the assets whose classification moved,
> and the **scored / unscorable counts**. Selecting an asset opens a **decomposition card** — which peril
> contributed what, on which layer, of which vintage. A **ranked table** runs beneath. At least three live
> connections fire on first render. Registry widgets and manifest config keys only.
>
> **Boundaries that come with the skeleton:** a score is a **screening indicator, not a catastrophe-model
> output**, said persistently on screen and in every export · **no score is displayed without its return
> period** · *unscorable* (no hazard coverage) is a visible state **distinct from *low*** · if return periods
> do not line up across perils, the app **scores per peril and refuses to combine**, saying so on screen.

### 2.1 What §4 forced the design to change — read this before drawing anything

Four probe findings reshape the skeleton. None of them is cosmetic.

**(a) There is no single return-period axis, so there is no single ladder.** §4 T3/T9/T12 measured what each
peril actually publishes in California: flood steps **1 % → 200-year → 0.2 %**; earthquake steps
**475-year → 2,475-year**; wildfire **does not step at all**. No year exists at which all three have
something to say.
**Consequence:** the ladder is **per peril**, and this is expressed *structurally*, not in a caption. The
body is a **peril tab strip whose every tab contains that peril's own rung stepper.** You cannot reach a
flood rung while reading an earthquake number, because they are in different subtrees. Wildfire's stepper
has exactly **one rung and both chevrons disabled** — the app shows the absence of a ladder by giving
wildfire a ladder that cannot move.

**(b) The two ladders are not equally informative, and the app must say which is which.** §4 T14 measured
band movement on the register: **165 of 2,000 assets (8.3 %)** change flood band between the two published
regulatory rungs, but **1,848 of 2,000 (92.4 %)** change earthquake band between 475 and 2,475 years.
**Consequence:** a band-change count is a *discriminator* for flood and *noise* for earthquake. Each rung
view therefore prints its counter with the **share of the register it represents**, and the earthquake rungs
carry a permanent line stating that near-total movement is expected when a continuous field is read five
times further out — so the number is not mistaken for a finding. This is also the second, independent reason
the app refuses a combined score.

**(c) The 200-year rung exists, but it is not what the study expected.** §4 T5/T6/T7: DWR's own Best
Available Maps service publishes the 200-year floodplain as a **group layer whose only child is
`USACE Comprehensive Study` — two polygons**, described by the publisher as *"USACE provided Floodplains
developed from **2002** Sacramento and San Joaquin River Basins Comprehensive Study."* Statewide it is
**2 rows out of 48,951**.
**Consequence:** the 200-year rung ships, because it is a real published outline and the crossing it marks is
legally meaningful — but it ships **labelled for what it is**: one outline, USACE-sourced, **2002 vintage**,
**SAC–SJ Valley only**, carrying no zone code and no county. Outside the Valley the rung reads
**`no 200-year map here`**, never *low*. On the register, **54 assets** fall inside it and **28 of those sit
outside the 1 % SFHA** — the crossing this app exists to name.

**(d) The earthquake band does not need class breaks this app invented.** §4 T10: CGS publishes the same two
return periods as **Modified Mercalli Intensity** (`MS48_MMI_PGA_10pc50` / `_2pc50`), and MMI is a published
ordinal scale, not a ramp this app chose to cut.
**Consequence:** earthquake bands are **MMI degrees (V … X)**, sourced not selected. The one choice that
remains — taking the integer floor of a continuous MMI surface — is printed on the decomposition card as
*"MMI 8.42 → degree VIII (floored)"*, so the reader sees the raw value and the rounding that made the band. A
PGA-in-g band set would have required this app to publish its own breaks; it does not.

### 2.2 Silhouette & signature loop

**A scoring workbench.** The **signature loop**: **step the rung** and the portfolio re-scores in place — the
map reclasses, the distribution shifts, the ranked list reorders, and the band-change counter names the
assets whose classification moved. **Second loop**: select an asset → its **decomposition card** — per peril,
the published class, the layer that drew it, that layer's vintage, and the *unscorable* perils named rather
than scored. Never a bare number.

**The integrity property the shape buys.** Every rung is a complete, self-consistent reading held in its own
subtree: the rung's KPIs, its counter, its distribution chart, its ranked table and its map renderer are
authored together and rendered together. **No number from one rung can appear beside a band from another**,
and no widget on screen can be showing a stale rung. That guarantee is structural — the same kind of
structural honesty a per-peril inset grid buys elsewhere — not a rule someone has to remember.

### 2.3 Layout skeleton — one `fixed` page

```
┌ HEADER ─────────────────────────────────────────────────────────────────────────────────────────┐
│ Asset-Level Exposure Scoring                                          [theme ☾]  [share ⧉]      │
│ NOTICE (persistent — never the status line):                                                    │
│  "SCREENING INDICATOR — not a catastrophe model. No loss, damage ratio or premium is estimated.  │
│   Every band is read from a published map at a published severity level, named beside it.        │
│   Asset register: GENERATED, seed 20260816 — not any institution's book."                        │
├─ PERIL TABS ────────────────────────────────────────────────────────────────────────────────────┤
│ [ Flood ]  [ Earthquake ]  [ Wildfire ]        ← each tab owns its own ladder, and only its own  │
├─ RUNG STEPPER (this peril's published rungs) ───────────────────────────────────────────────────┤
│  ‹      1 % annual chance · 100-year · FEMA / Cal OES panels      ›        (rung 1 of 3)         │
├──────────────────────────────┬──────────────────────────────────────────────────────────────────┤
│ SCORE RAIL  (panel, 380 px)  │                        MAP (hero)                                │
│                              │  assets classed by band AT THIS RUNG                             │
│  ▮ 142  IN at this rung      │  hazard underlay for THIS rung only, fill alpha 40/255           │
│    7.1 % · $2.561 bn         │                                                                  │
│  ▮ 127  analysed, low        │   ┌ DECOMPOSITION CARD (on select) ─────────────────┐            │
│    6.3 % · $2.214 bn         │   │ A-0642   $4.71 M   Sacramento Co · tract 0670053│            │
│  ▨ 1566 UNSCORABLE  78.3 %   │   │  FLOOD   at 1 %      LOW                        │            │
│    ├ 158  Zone D — no        │   │    Cal OES FEMA Flood Hazard Areas · panel 06067C│           │
│    │      analysis conducted │   │  FLOOD   at 200-yr   IN ⚠ USACE 2002 · SAC–SJ   │            │
│    ├ 1368 no polygon on      │   │  FLOOD   at 0.2 %    LOW                        │            │
│    │      EITHER surface     │   │  QUAKE   at 475-yr   MMI VIII  (8.42 floored)   │            │
│    └ 40   state polygon,     │   │    CGS MS48 MMI · 2025 · 100 m grid             │            │
│           not classifiable   │   │  WILDFIRE ⊘ NO PUBLISHED RECURRENCE AT ANY RUNG │            │
│                              │   │    FHSZ class Very High · LRA map 2025-03-24    │            │
│  ┌ BAND CHANGE vs 0.2 % ───┐ │   │      (a hazard class, not a probability)        │            │
│  │ 165 assets move IN      │ │   └─────────────────────────────────────────────────┘            │
│  │ 8.3 % of the register   │ │                                                                  │
│  │ $3.731 bn               │ │   ┌ legend (clickable · n of N) ┐        ┌ status bar ┐           │
│  └─────────────────────────┘ │                                                                  │
│  ▮ distribution chart        │                                                                  │
│  ▮ [data actions ▾] → export │                                                                  │
├──────────────────────────────┴──────────────────────────────────────────────────────────────────┤
│ RANKED TABLE — assets at THIS rung, ordered band ▾ then value ▾    "showing 2,000 of 2,000"      │
│  row → adopt (map flies + popup) · click the row again → release                                 │
└─────────────────────────────────────────────────────────────────────────────────────────────────┘
```

**Phone (`responsive.small`).** The rail/map `row` collapses to a `column`: peril tabs, then the rung stepper,
then the rail, then the map at a fixed 55 vh, then the table. The stepper and the notice stay above the fold
— they are the two things that must never be scrolled past.

### 2.4 The `AppLayout` sketch

Registry widget types and manifest config keys only. Written out for the flood ladder; the earthquake and
wildfire tabs are generated by the rule given after the JSON.

```jsonc
{
  "version": "1",
  "theme": { /* §2.6 */ },
  "splash": {
    "title": "Asset-Level Exposure Scoring",
    "body": "A screening layer over published hazard mapping. It reports where an asset falls against maps a public authority published, at a severity level that authority published. It does not model damage, loss or a premium, and it issues no verdict about any property. The asset register on this demo is GENERATED (seed 20260816) and is not any institution's book. Hazard layers are real and are never synthesized.",
    "dismissible": true, "once": true
  },
  "pages": [{
    "id": "score", "type": "fixed",

    "header": { "kind": "column", "gap": 6, "children": [
      { "kind": "row", "gap": 12, "children": [
        { "kind": "widget", "widget": { "id": "ttl", "type": "text",
            "props": { "content": "Asset-Level Exposure Scoring", "as": "h2" } } },
        { "kind": "widget", "widget": { "id": "thm", "type": "theme-switch", "props": { "initial": "light" } } },
        { "kind": "widget", "widget": { "id": "shr", "type": "share", "props": { "title": "Share this reading" } } }
      ]},
      { "kind": "widget", "widget": { "id": "notice", "type": "text", "props": { "as": "p",
          "content": "SCREENING INDICATOR — not a catastrophe model. No loss, damage ratio or premium is estimated. Every band is read from a published map at a published severity level, and the map and its vintage are named beside it. Asset register: GENERATED, seed 20260816 — not any institution's book. Hazard layers are real and are never synthesized; a lane with no source renders empty with its citation." } } },
      { "kind": "widget", "widget": { "id": "rung-ctl-slot", "type": "placeholder",
          "props": { "minHeight": 0,
            "label": "PLACEHOLDER — the primary-sized rung control with ←/→ keyboard stepping. NOT SHIPPED: the views `slides` nav renders a 30 px chevron pair and binds no arrow keys (§7 G1, G2). The shipped stepper below is the working fallback; see the New-widget block in §2.9." } } }
    ]},

    "root": {
      "kind": "views", "nav": "tabs",
      "views": [

        { "id": "peril-flood", "title": "Flood",
          "content": {
            "kind": "views", "nav": "slides",
            "views": [

              { "id": "fl-1pct",
                "title": "1 % annual chance · 100-year · FEMA / Cal OES panels",
                "mapState": {
                  "definitionExpression": {
                    "assets-fl-1pct": "1=1",  "assets-fl-200yr": "1=0", "assets-fl-02pct": "1=0",
                    "assets-mmi-475": "1=0",  "assets-mmi-2475": "1=0", "assets-fire": "1=0",
                    "flood-sfha": "1=1",      "flood-02pct": "1=0",     "flood-200yr": "1=0",
                    "flood-noanalysis": "1=1","fire-sra": "1=0",        "fire-lra": "1=0"
                  },
                  "activeLayers": ["assets-fl-1pct"]
                },
                "content": { "kind": "column", "gap": 0, "children": [

                  { "kind": "row", "gap": 0,
                    "responsive": { "small": { "kind": "column" } },
                    "children": [

                      { "kind": "panel", "dock": "left", "title": "Score at this rung",
                        "width": 380, "minWidth": 300, "maxWidth": 560, "collapsible": true,
                        "children": [
                          { "kind": "widget", "widget": { "id": "k-fl1-in", "type": "kpi",
                              "props": { "label": "IN at 1 % (SFHA)", "unit": "assets", "status": "critical",
                                         "stat": { "field": "asset_id", "op": "count" } },
                              "dataSource": { "layerId": "assets-fl-1pct", "where": "fl_1pct_band='IN'" } } },
                          { "kind": "widget", "widget": { "id": "k-fl1-low", "type": "kpi",
                              "props": { "label": "Analysed, found low", "unit": "assets",
                                         "stat": { "field": "asset_id", "op": "count" } },
                              "dataSource": { "layerId": "assets-fl-1pct", "where": "fl_1pct_band='LOW'" } } },
                          { "kind": "widget", "widget": { "id": "k-fl1-uns", "type": "kpi",
                              "props": { "label": "UNSCORABLE — no published flood map speaks here",
                                         "unit": "assets", "status": "warn",
                                         "stat": { "field": "asset_id", "op": "count" } },
                              "dataSource": { "layerId": "assets-fl-1pct", "where": "fl_1pct_band LIKE 'UNSCORABLE%'" } } },

                          { "kind": "widget", "widget": { "id": "sb-fl1", "type": "stacked-bar",
                              "props": { "title": "The three ways the unscorable count is unscorable",
                                         "horizontal": true, "series": [
                                { "label": "Zone D — no analysis conducted (published)", "value": 158,  "color": "#8A5200" },
                                { "label": "no polygon on either published surface",     "value": 1368, "color": "#5B6570" },
                                { "label": "state polygon present, not classifiable",    "value": 40,   "color": "#0F5F6B" }
                              ] } } },

                          { "kind": "card", "children": [
                            { "kind": "widget", "widget": { "id": "t-fl1-move", "type": "text", "props": { "as": "p",
                                "content": "BAND CHANGE — 165 of 2,000 assets (8.3 %, $3.731 bn) are LOW at the 1 % rung and IN at the 0.2 % rung. These are the assets a policy threshold written at \"1-in-100\" is silent about." } } },
                            { "kind": "widget", "widget": { "id": "t-fl1-200", "type": "text", "props": { "as": "p",
                                "content": "54 assets fall inside the 200-year outline; 28 of those are outside the 1 % SFHA. The 200-year map is SAC–SJ Valley only and the 200-year obligation is Central Valley only — outside the Valley this rung reads \"no 200-year map here\", never \"low\"." } } }
                          ]},

                          { "kind": "widget", "widget": { "id": "ch-fl1", "type": "chart",
                              "props": { "charts": [ { "id": "fl1-dist", "kind": "bar",
                                          "title": "Assets by band at the 1 % rung",
                                          "layerId": "assets-fl-1pct", "field": "fl_1pct_band",
                                          "operation": "count" } ] } } },

                          { "kind": "widget", "widget": { "id": "lg-fl1", "type": "legend",
                              "props": { "title": "Band at this rung", "interactive": true } } },

                          { "kind": "widget", "widget": { "id": "da-fl1", "type": "data-actions",
                              "props": { "hideWhenEmpty": true } } }
                        ]},

                      { "kind": "section", "mode": "fixed",
                        "style": { "flex": "1 1 auto", "minWidth": "0", "height": "100%" },
                        "children": [
                          { "kind": "widget", "widget": { "id": "the-map", "type": "map",
                              "props": { "config": { "$ref": "layers.json" },
                                         "mapControls": { "scale": true } } } },
                          { "kind": "widget", "widget": { "id": "fi-fl1", "type": "feature-info",
                              "props": { "title": "Decomposition — this asset, every peril, every rung",
                                         "mode": "floating", "initialX": 16, "initialY": 16,
                                         "defaultWidth": 380,
                                         "emptyText": "Select an asset to see its decomposition. Every line names the published layer and that layer's vintage; a peril with no published rung is named, not scored." },
                              "dataSource": { "layerId": "assets-fl-1pct" } } }
                        ]}
                    ]},

                  { "kind": "widget", "widget": { "id": "tb-fl1", "type": "table",
                      "props": { "oidField": "OBJECTID", "layerId": "assets-fl-1pct", "viewportHeight": 260,
                                 "fieldAliases": {
                                   "asset_id": "Asset", "fl_1pct_band": "Band at 1 %",
                                   "fl_1pct_source": "Map behind the band", "fl_1pct_vintage": "Vintage",
                                   "value_usd": "Value (USD — assumed distribution)",
                                   "county": "County", "generated": "Provenance" } },
                      "dataSource": { "layerId": "assets-fl-1pct" } } }
                ]}
              },

              { "id": "fl-200yr",
                "title": "200-year · USACE Comprehensive Study 2002 · SAC–SJ Valley only",
                "mapState": {
                  "definitionExpression": {
                    "assets-fl-1pct": "1=0", "assets-fl-200yr": "1=1", "assets-fl-02pct": "1=0",
                    "assets-mmi-475": "1=0", "assets-mmi-2475": "1=0", "assets-fire": "1=0",
                    "flood-sfha": "1=0", "flood-02pct": "1=0", "flood-200yr": "1=1",
                    "flood-noanalysis": "1=0", "fire-sra": "1=0", "fire-lra": "1=0"
                  },
                  "viewpoint": { "center": [-121.43, 38.28], "zoom": 7 },
                  "activeLayers": ["assets-fl-200yr"]
                },
                "content": { /* the same subtree, ids …-fl2-…, fields fl_200yr_* — see the rule below */ }
              },

              { "id": "fl-02pct",
                "title": "0.2 % annual chance · 500-year · FEMA / Cal OES panels",
                "mapState": {
                  "definitionExpression": { "assets-fl-02pct": "1=1", "flood-02pct": "1=1"
                                            /* …and "1=0" on the other ten */ },
                  "activeLayers": ["assets-fl-02pct"]
                },
                "content": { /* ids …-fl3-…, fields fl_02pct_* */ }
              }
            ]
          }
        },

        { "id": "peril-quake", "title": "Earthquake",
          "content": { "kind": "views", "nav": "slides", "views": [
            { "id": "eq-475",  "title": "475-year · 10 % in 50 years · CGS MS48 MMI · 2025",
              "mapState": { "definitionExpression": { "assets-mmi-475": "1=1", "mmi-475": "1=1"
                                                      /* …"1=0" on the other ten */ },
                            "activeLayers": ["assets-mmi-475"] },
              "content": { /* ids …-eq1-…, fields mmi_475_* */ } },
            { "id": "eq-2475", "title": "2,475-year · 2 % in 50 years · CGS MS48 MMI · 2025",
              "mapState": { "definitionExpression": { "assets-mmi-2475": "1=1", "mmi-2475": "1=1"
                                                      /* …"1=0" on the other ten */ },
                            "activeLayers": ["assets-mmi-2475"] },
              "content": { /* ids …-eq2-…, fields mmi_2475_* */ } }
          ]}
        },

        { "id": "peril-fire", "title": "Wildfire",
          "content": { "kind": "views", "nav": "slides", "views": [
            { "id": "fire-none",
              "title": "NO PUBLISHED RECURRENCE — this ladder has one rung and cannot be stepped",
              "mapState": { "definitionExpression": { "assets-fire": "1=1", "fire-sra": "1=1", "fire-lra": "1=1"
                                                      /* …"1=0" on the other nine */ },
                            "activeLayers": ["assets-fire"] },
              "content": { /* ids …-fw-…; the rail leads with the absence, not with the class */ } }
          ]}
        }
      ]
    }
  }],

  "connections": [ /* §2.5 */ ]
}
```

**The generation rule for the rungs not written out.** Every rung view is the identical subtree with three
substitutions:

1. **`mapState.definitionExpression` sets `1=1` on that rung's asset layer and its underlay, and `1=0` on all
   ten others.** *Every rung writes all twelve expressions* — that is what makes a legend or chart filter safe
   to leave behind, because the next rung step restores the full set.
2. **Every `dataSource.layerId`, `stat.field` and `chart.field` names that rung's band field** —
   `fl_1pct_band` · `fl_200yr_band` · `fl_02pct_band` · `mmi_475_band` · `mmi_2475_band` · `fire_class`.
3. **Widget ids take that rung's suffix** (`-fl1-`, `-fl2-`, `-fl3-`, `-eq1-`, `-eq2-`, `-fw-`).

Nothing else varies. The map widget (`the-map`) is authored **once, in the flood rung-1 subtree**, and every
other rung re-renders the same `layers.json` under a different `definitionExpression` set — a rung step
re-filters the live map through the store; it does not remount it.

**Wildfire's rail leads with the absence.** Its first KPI is *"2,000 assets — no published return period for
wildfire at any severity level"*, and the FHSZ class is shown **beneath** it, captioned *"a hazard class
derived from fuel, terrain and weather under PRC §4201-4204 — not a probability, and not comparable with the
flood or earthquake rungs."* Its second KPI is the **51 assets outside both FHSZ surfaces**, which is
*unmapped* — distinct again from `NonWildland`, which is a mapped determination of no wildland hazard.

### 2.5 Connections — the wiring (floor is 3; this ships 14)

Only triggers the source widget actually emits are wired. Emitters verified against the registry:
`table`→`rowSelect` · `chart`/`legend`→`categorySelect` · `filter`→`filterChange` · the map→`featureSelect`
and `extentChange` · `data-actions`→zoom/flash/table/export/clear · `views`→`viewChange`.

| # | from | trigger | to | action | options | What the user sees |
|---|---|---|---|---|---|---|
| 1 | `tb-fl1` | `rowSelect` | `the-map` | `zoomTo` | `{layerId:"assets-fl-1pct"}` | Click a ranked row → the map flies to that asset and opens its popup. Click the row again → **release**: highlight cleared, popup closed. |
| 2 | `tb-fl1` | `rowSelect` | `the-map` | `flash` | `{layerId:"assets-fl-1pct"}` | The adopted asset flashes on arrival, so one point in a dense county is findable. |
| 3 | `the-map` | `featureSelect` | `tb-fl1` | `viewInTable` | — | Click an asset on the map → its row scrolls into view and highlights. Master–detail is **bidirectional or not at all**. |
| 4 | `ch-fl1` | `categorySelect` | `the-map` | `filter` | `{layerId:"assets-fl-1pct"}` | Click a band in the distribution chart → the map keeps only that band. The next rung step restores the full set. |
| 5 | `ch-fl1` | `categorySelect` | `tb-fl1` | `filter` | — | The ranked table narrows to the same band and keeps its denominator — `showing 165 of 2,000`. |
| 6 | `lg-fl1` | `categorySelect` | `the-map` | `filter` | `{layerId:"assets-fl-1pct"}` | Click a legend class to hide it, shift-click to isolate it, `Esc` to clear. The legend writes a real `definitionExpression`, so it **filters rather than fades** and the counts move with it. |
| 7 | `lg-fl1` | `categorySelect` | — | `setUrlParam` | `{param:"band"}` | The band in force enters the URL, so the reading round-trips a deep link. |
| 8 | `the-map` | `extentChange` | `k-fl1-in` | `showStatistics` | — | Pan or zoom → the *IN at this rung* count recomputes for what is on screen, `n of N` intact. |
| 9 | `the-map` | `extentChange` | `k-fl1-uns` | `showStatistics` | — | The unscorable count recomputes with it. The two must move together, or the reader is shown a share of a shifting denominator. |
| 10 | `da-fl1` | `rowSelect` | `the-map` | `flash` | `{layerId:"assets-fl-1pct"}` | The data-action menu's *Flash* on the current selection; the same menu carries **Export**. |
| 11 | `tb-fl2` | `rowSelect` | `the-map` | `zoomTo` | `{layerId:"assets-fl-200yr"}` | The same master–detail loop on the 200-year rung, against that rung's own layer. |
| 12 | `the-map` | `featureSelect` | `tb-fl2` | `viewInTable` | — | …and back. |
| 13 | `tb-eq1` | `rowSelect` | `the-map` | `zoomTo` | `{layerId:"assets-mmi-475"}` | The same loop on the 475-year rung. |
| 14 | `ch-eq1` | `categorySelect` | `the-map` | `filter` | `{layerId:"assets-mmi-475"}` | Click an MMI degree → the map keeps only assets at that degree. |

Rows 1–10 repeat per rung with that rung's ids and `layerId`; rows 11–14 give the pattern in full so the
substitution for the remaining rungs is mechanical.

**Wiring deliberately NOT used, with the reason.**

- **`viewChange → filter` is not wired**, even though `views` does emit `viewChange`. `mapState` already
  applies the rung's `definitionExpression` through the store; wiring both would write the same filter twice
  per step, and which writer landed last would not be deterministic.
- **`buttonClick → export` is not wired.** The `button` widget's `buttonClick` emitter is not shipped, and a
  connection that never fires is worse than none. Export is reached through `data-actions`, which dispatches
  it on the bus today.
- **`timer → refresh` is not wired.** See the capability sweep — a refresh timer would imply a freshness
  these layers do not have.

### 2.6 `ThemeSpec` — with the contrast measured, not eyeballed

`mode: "light"`. The output supports a disclosure: it is read on paper and in a board pack at least as often
as on a screen, and light is the register this category reads in. A `theme-switch` ships with
`initial: "light"` so the app and the switch agree at load, and the map's basemap follows the theme with no
extra wiring.

```jsonc
"theme": {
  "mode": "light",
  "colors": {
    "primary":   "#0B5FA5",
    "secondary": "#4A5560",
    "success":   "#1F6B3B",
    "info":      "#0F5F6B",
    "warning":   "#8A5200",
    "danger":    "#A32218",
    "light":     "#F4F6F8",
    "dark":      "#12161B"
  },
  "fonts": { "scale": "compact" },
  "variables": { "--strata-radius-md": "10px", "--strata-motion-base": "160ms" },
  "basemap": { "follow": true, "light": "osm", "dark": "osm-dark" }
}
```

**Measured contrast (WCAG 2.1 relative luminance) — computed; the script and its literal output are §4 T18.**
Light: panel `#F4F6F8` on app background `#FFFFFF`. Dark: panel `#1A2027` on `#12161B`.

| Token | Light hex | vs bg | vs panel | Dark hex | vs bg | vs panel |
|---|---|---|---|---|---|---|
| `fg` | `#101418` | **18.50:1** | 17.07:1 | `#E8EDF2` | **15.42:1** | 13.93:1 |
| `secondary` / muted | `#4A5560` | **7.61:1** | 7.02:1 | `#9AA7B4` | **7.40:1** | 6.69:1 |
| `primary` | `#0B5FA5` | **6.57:1** | 6.07:1 | `#6FB4F2` | **8.20:1** | 7.41:1 |
| `danger` | `#A32218` | **7.50:1** | 6.92:1 | `#FF8A7A` | **7.93:1** | 7.16:1 |
| `warning` | `#8A5200` | **6.39:1** | 5.90:1 | `#F2B457` | **9.89:1** | 8.94:1 |
| `success` | `#1F6B3B` | **6.51:1** | 6.01:1 | `#6FD394` | **9.88:1** | 8.92:1 |
| `info` | `#0F5F6B` | **7.32:1** | 6.76:1 | `#5FD0DE` | **10.00:1** | 9.04:1 |

**Every informational state clears 4.5:1 in both modes.** `border` (`#C7CED6` light, `#39424C` dark) measures
1.59:1 / 1.78:1 and is **non-informational by construction** — no state in this app is ever carried by a
border alone.

**Data colours are identical in both themes** (house rule), and each band is a **pair**: a map fill, and a
paired text token that clears 4.5:1 on that mode's background.

| Band | Map fill | Light text | ratio | Dark text | ratio |
|---|---|---|---|---|---|
| **IN at this rung** | `#B3261E` @ 40/255 | `#B3261E` | **6.54:1** | `#F2B8B5` | **10.64:1** |
| **MOVES IN at this rung** (the movers) | `#8A5200` @ 40/255 | `#8A5200` | **6.39:1** | `#F5C77E` | **11.55:1** |
| **analysed, found low** | `#0F5F6B` @ 40/255 | `#0F5F6B` | **7.32:1** | `#7FD3DE` | **10.62:1** |
| **UNSCORABLE / no published rung** | `#5B6570` @ 40/255, **hatched** | `#5B6570` | **5.93:1** | `#AFBAC6` | **9.22:1** |

**Unscorable is hatched, not merely grey**, and it is drawn *above* the low band in every legend and every
stacked bar. Grey beside a colour ramp reads as *the bottom of the ramp*; a hatch reads as *not on the ramp*.
Polygon underlay fills are **40/255 alpha (0.157)** so overlapping hazard layers stay readable. Numbers are
tabular; there are **3 KPIs per rung, not 9**.

**Visual character, in two sentences.** A pale, high-contrast instrument that looks like a document being
prepared rather than a console being watched — flush docked panels, one blue accent, generous type, and the
severity carried entirely by the four band colours. The one loud thing on the page is the rung title, because
the rung is the argument.

### 2.7 Capability sweep — every major capability, used or refused with its reason

| Capability | Where this design uses it — or why it is deliberately not used |
|---|---|
| **Layout: `views` + `mapState`** | **The spine.** Outer `nav:"tabs"` is the peril selector; the inner `nav:"slides"` is that peril's rung ladder. `mapState.definitionExpression` is what reclasses the map on every step. |
| **Layout: `panel` (dockable, resizable)** | The score rail — `dock:"left"`, `width:380`, `minWidth:300`, `maxWidth:560`, resizable by drag and by arrow key. The authored width is where it opens, not where it stays. |
| **Layout: `section` `mode:"fixed"`** | The map's box, so the floating decomposition card can be absolutely placed inside it. |
| **Layout: `splitter`** | **Not used.** The rail is a tool drawer the user may dismiss, which is `panel`'s job; a splitter implies both sides are content of equal weight, and here the map is the hero. |
| **Layout: `window`** | **Not used.** Nothing here is summoned on demand — the decomposition card is a floating `feature-info` that tracks selection automatically and needs no opening. |
| **Layout: `accordion` / `flow-row` / `grid`** | **Not used.** One rail, three KPIs, no card gallery. An accordion would hide a count that must always be visible, and a wrapping chip row is forbidden here (§2.12 device 2). |
| **Layout: `header` / `footer` / `splash`** | `header` carries the title, theme switch, share and the **persistent notice bar**; `splash` states the screening-indicator scope and the generated register once, `once:true`. **No `footer`** — nothing belongs there that is not already persistent. |
| **Multi-page** | **Not used.** One question, one page. A second page would invite a summary that averaged the perils, which this app must never produce. |
| **`map`** | The hero, with the standard map-controls cluster, always on and fixed (zoom in · zoom out · home | layers · basemap · legend · full screen); configured by `mapControls` (`{ "scale": true }` — no optional tools). The Layers / Basemap drawers are **resizable** (the library grip, 260–520 px by drag or arrow key; the dragged width is session state). `Esc` closes a popup first (the asset popup and its decomposition card), then an open drawer, then the app's own steps. **No point clustering** — a cluster bubble would hide the bands of the assets inside it, which is the whole reading. |
| **`kpi` (`stat` + `dataSource`)** | Three per rung, computed live from the bound source and recomputed on extent change. No `delta` — there is no prior period here. |
| **`table`** | The ranked table, source-bound so it shows the live filtered view; row click adopts, second click releases. |
| **`chart`** | One `bar` per rung — assets by band. Emits `categorySelect` for the cross-filter. |
| **`legend`** | In the rail, `interactive:true`; **`props.layers` deliberately omitted** so it reads the store live and follows layer visibility in the same frame. |
| **`feature-info`** | The decomposition card. Tracks the bound source's selection with **no connection needed**. |
| **`stacked-bar`** | The three ways the unscorable count is unscorable — the one place a single number would lie. |
| **`data-actions`** | Zoom / flash / view-in-table / **export** / clear on the current selection, and the shipped route to export since `buttonClick` is not an emitter yet. |
| **`share`** | Deep link + embed snippet, so a reading (peril, rung, band filter) round-trips. |
| **`theme-switch`** | `initial:"light"`, matched to `theme.mode`; the basemap follows. |
| **`status-bar`** | Coordinates / zoom / scale / CRS, bottom-right. Transient only — **no caveat ever goes here**. |
| **`placeholder`** | One, in the header: the primary-sized rung control the shipped `views` nav cannot yet be (§7 G1/G2), labelled as a placeholder per the freestyle charter. |
| **`gauge`** | **Not used.** A gauge implies a target or a threshold to reach; there is no target here, and a dial over a band count would invent one. |
| **`sparkline`** | **Not used.** A sparkline implies a time series; this app varies severity at a **single point in time** and never varies time (§2.12 device 3). |
| **`filter` / `query` / `date-filter`** | **Not used.** A query builder writing `definitionExpression` would collide with the ladder, which owns that channel and rewrites all twelve expressions on every step. Scoping is done by the legend, the chart, the table's own column filters and the map extent — all of which the ladder safely overwrites. `date-filter` has nothing to filter: the register's `valuation_date` is not a hazard dimension. |
| **`carto`** | **Not used.** It is a brushable cross-filter rail, which is a sibling product's device and forbidden here (§2.12 device 2). |
| **`weighted-overlay`** | **Not used — the sharpest refusal in this sweep.** Suitability sliders would make *weight movement* the thing the user plays with, which is a sibling's entire argument (§2.12 device 1), and would manufacture a combined score the data cannot support (§2.1a/b). The protagonist is the published rung; nothing else may occupy that role. |
| **`analysis` (the Turf shell)** | **Not used at runtime.** Every spatial classification is baked at build time (§5), because the seismic ladder cannot be read interactively — §4 T11 measured the `getSamples` ceiling at ~500 points before a **504**, so 2,000 assets × 2 rungs is a four-minute bake, not a click. |
| **`near-me` / `add-data` / `elevation` / `measure` / `draw` / `bookmarks`** | **Not used.** This app answers about a fixed register: no proximity question (and no drive-time is permitted anyway), no runtime layer add inside a bank's perimeter, no terrain profile, no sketch scope, and no saved viewpoints beyond the rungs' own. |
| **`swipe`** | **Not used.** A divider between two panes is a sibling scenario product's signature (§2.12 device 3), and a rung is a **step**, not a **pair**. |
| **`controller` / `page-nav` / `menu` / `list`/`gallery` / `image` / `video` / `embed`** | **Not used.** One page, no tool dock, no media. |
| **`button`** | **Not used as an endpoint.** Its `buttonClick` emitter is not shipped; a button wired to nothing is worse than no button. |
| **`lang-switch`** | See the i18n row below. |
| **Connections / the WIF** | 14 live connections (§2.5). The signature loop (rung → reclass) and the master–detail loop (row ⇄ feature) both work end-to-end, and the second is bidirectional. |
| **DataSource linking (`layerId` / `sourceId` / `fromWidget`)** | Every KPI, chart, table and the decomposition card bind by `layerId` to the rung's asset layer, so they link with **no connections** and move together on any filter. `fromWidget` is **not used** — no widget here produces records another consumes. |
| **`@strata/processing`** | Used **at build time only**: `pointsWithin` for every point-in-polygon classification, plus the ring-orientation handling of §4 T8. Not mounted at runtime — see `analysis` above. |
| **`@strata/arcade`** | **Not used.** Every band is a baked string field. An Arcade `valueExpression` would recompute at draw time what the build already measured, and would put the classification logic somewhere a reviewer cannot see it. **The band a regulator asks about must be a column, not an expression.** |
| **`@strata/export` (PDF / report / CSV / atlas)** | Composed PDF and scored-register CSV, reached through `data-actions`. Every export carries the peril, the **rung**, the map and vintage behind each band, the screening-indicator notice and the `GENERATED — seed 20260816` provenance string. **Atlas (map series) is not used** — a per-asset page set would read as a per-property verdict, which this app must never issue. |
| **`@strata/plugin-timeslider`** | **Not used.** Nothing here is time-aware: hazard mapping republishes on a cycle measured in months, and the app states its vintage rather than animating it. |
| **`@strata/plugin-search`** | **Not used.** An address box would turn this into the single-address report product (§2.12 device 4). No address search, no geocoder, no pin drop. |
| **`@strata/plugin-routing` (directions / isochrones)** | **Not used, and could not be.** The category permits **distance, not drive-time**, and no self-hosted routing engine is named in this recipe — so no ring, no isochrone, no route. There is no proximity question in this app at all. |
| **`@strata/plugin-statusbar`** | Used — the status bar, transient readouts only. |
| **`refreshIntervalSeconds` / `timer → refresh`** | **Not used.** Near-real-time by refresh is the category's honest mechanism, but these layers republish monthly at best; a refresh timer would imply a freshness the data does not have. The app prints each layer's vintage instead. |
| **Editing / `applyEdits` / `updateRecord`** | **Not used, and structurally impossible here.** Analytics only until the auth/editing release: no per-feature write path, and no writable authenticated ESRI backend is named. Nothing in this app writes. |
| **Row-level entitlements** | **Not used.** Perimeter/SSO gives team-level access today; per-user row entitlements wait on the auth release, so this is a **team-level** view and says so on screen. |
| **Structured theme (roles / type scale / motion / states)** | Full `ThemeSpec`: 8 semantic roles, `scale:"compact"`, measured contrast in both modes, and the theme stylesheet's hover/focus/active states. `overrides` not needed — no single widget type needs a different token set. |
| **Animation (`animate` / `animateOptions` / `autoPlay`)** | **Not used** beyond the theme's own state motion. Motion is a sibling's signature (a time bar that plays); here a rung step must feel like turning a page, and an animated reclass would suggest a transition between severities that the data does not describe. `autoPlay` on the rung ladder is specifically refused — a ladder that steps itself would look like a forecast. |
| **Basemap follows the theme** | Default behaviour, no wiring; `theme.basemap` pins the catalog pair (`osm` / `osm-dark` — OpenStreetMap, keyless, commercial-ok). The asset markers carry their own theme-following ring, so they stay legible on the OSM ground. |
| **`i18n` / bilingual** | **Deliberately not used — English-only product decision.** The app ships one language: no `lang-switch` widget, no `I18nProvider` Arabic locale, no RTL mirroring, no bilingual field aliases, and no bilingual popup or legend labels. Text direction is **LTR throughout**, and every label, alias, KPI caption, chip, export header and PDF string is English. |
| **`@strata/studio`** | Not part of the shipped app; available to the builder for visual tweaking of the `AppLayout` after the first render. |
| **`pmtiles` / `vector-tile` / `cog` / `imageserver`** | **`imageserver`** is used for the two MMI grids. `pmtiles` and `vector-tile` are not used — the layer volumes here are small enough to page. In an on-prem deployment the MS48 rasters are served as **COG** (§3); that is a deployment substitution, not a design change. |

### 2.8 Data bindings — widget → layer → field(s) → where verified

| Widget | Layer | Field(s) | Verified in |
|---|---|---|---|
| `k-fl1-in` · `k-fl1-low` · `k-fl1-uns` | `assets-fl-1pct` | `fl_1pct_band`, `asset_id` | §4 T13 (baked at build) |
| `ch-fl1` | `assets-fl-1pct` | `fl_1pct_band` | §4 T13 |
| `tb-fl1` | `assets-fl-1pct` | `asset_id`, `fl_1pct_band`, `fl_1pct_source`, `fl_1pct_vintage`, `value_usd`, `county`, `generated` | §4 T13 · T17 |
| `fi-fl1` (decomposition) | `assets-fl-1pct` | all six band fields + their `*_source` / `*_vintage` pairs | §4 T13–T16 |
| `k-fl2-*` · `tb-fl2` | `assets-fl-200yr` | `fl_200yr_band` (`IN` / `OUT` / `NO_200YR_MAP_HERE`) | §4 T7 · T15 |
| `k-fl3-*` · `tb-fl3` | `assets-fl-02pct` | `fl_02pct_band` | §4 T13 |
| `k-eq1-*` · `ch-eq1` · `tb-eq1` | `assets-mmi-475` | `mmi_475`, `mmi_475_deg`, `mmi_475_band` | §4 T10 · T16 |
| `k-eq2-*` · `ch-eq2` · `tb-eq2` | `assets-mmi-2475` | `mmi_2475`, `mmi_2475_deg`, `mmi_2475_band` | §4 T10 · T16 |
| `k-fw-*` · `tb-fw` | `assets-fire` | `fire_class`, `fire_authority` (`SRA`/`LRA`), `fire_rung` (constant `NONE_PUBLISHED`) | §4 T12 |
| underlay `flood-sfha` · `flood-02pct` | Cal OES `FEMA_Flood_Hazard_Areas/3` | `FLD_ZONE`, `SFHA_TF`, `ZONE_SUBTY`, `DFIRM_ID` | §4 T13 |
| underlay `flood-200yr` | CA GIO `Flood_Risk_State/0` | `FloodZone`, `Group_` | §4 T4 · T5 |
| underlay `flood-noanalysis` | CA GIO `Flood_Risk_State/0` | `FLD_ZONE='D' AND Group_='FEMA Effective'` | §4 T4 · T15 |
| underlay `mmi-475` · `mmi-2475` | CGS `MS48_MMI_PGA_10pc50` / `_2pc50` ImageServer | pixel value (MMI) | §4 T10 |
| underlay `fire-sra` · `fire-lra` | CAL FIRE `FHSZSRA_23_3` / `FHSALRA25_v1_All` | `FHSZ_Description`, `SRA` | §4 T12 |
| `tracts` (denominator only; not drawn by default) | FEMA NRI census tracts | `TRACTFIPS`, `BUILDVALUE`, `POPULATION` | §4 T17 |

### 2.9 New-widget block (freestyle charter §10.3) — `rung-ladder`

**Registry key:** `rung-ladder`.
**Purpose:** a primary-sized, keyboard-steppable control over an ordered list of published severity rungs,
showing the rung's label, its publishing authority and its vintage in one control.
**Props:** `rungs: {id, label, authority, vintage, enabled?}[]`, `activeId?`, `orientation?`.
**Emits:** `viewChange` (`{viewId}`) — the same trigger `views` emits, so it is a drop-in.
**Honors:** `showHide`, `navigate`.
**`dataSource`:** none — it is a control, not a consumer.
**Visual contract:** `--strata-*` tokens only; the disabled state (a one-rung ladder) is expressed by disabled
chevrons **plus a label**, never by hiding the control.
**Fallback — and the path this recipe actually builds:** the shipped **`views` node with `nav:"slides"`**,
which renders a `‹ title ›` stepper, applies each rung's `mapState` and emits `viewChange`. It does the job;
it is simply 30 px tall and binds no arrow keys (§7 G1, G2). **The app ships on the fallback.** The header
carries a labelled `placeholder` marking where the promoted control will sit.

### 2.10 The number that is new

> **"Of 2,000 assets, 165 change flood band between the two severity levels California publishes as
> regulatory — the 1 % and the 0.2 % annual chance — and 28 sit outside the 1 % floodplain but inside the
> state's 200-year outline, where an urban level of flood protection applies. Meanwhile 1,566 assets — 78 %
> of the register, $30.2 bn — have no published flood polygon at their location at all, and every one of the
> 2,000 has no published recurrence for wildfire at any severity level."**

Why each part is new, stated against what the benchmarks actually publish (§1.0d):

- **The band movers are computed on the published regulatory map, not on a harmonised modelled grid.** The
  vendors that do expose return periods expose *their own* ladder — 2/5/10/20/50/100 across all hazards, or
  damage ratios at chosen exceedance probabilities, or a single annualized figure. None of them tells a bank
  what the officially published maps of its own jurisdiction say, that those maps disagree with each other
  about severity, or where they say nothing at all. A supervisor asks about the panel and the state outline;
  a model grid is not an answer to that question.
- **The 200-year crossing exists in no vendor's standard ladder as a mapped state outline**, because it is a
  statutory artefact of one jurisdiction rather than a rung on a global scale.
- **The silence is reported as a count rather than filled.** Every benchmark closes that gap by modelling it.
  Reporting *"no published level exists here"* as a first-class number, with its citation, is the honest move
  and the one a disclosure preparer can cite under IFRS S2 ¶22/¶25 — which require the inputs, assumptions
  and **significant areas of uncertainty** to be disclosed, not resolved.
- **The asymmetry between the two ladders is itself a finding** (§2.1b): 8.3 % of the register moves band on
  the flood ladder and 92.4 % on the earthquake ladder. That is the measured reason a single cross-peril
  severity control would be a fabrication — and no product that harmonises first can show it.

All four counts are **derived from state**, never asserted, and every one travels into the export with the
map, the vintage and the severity level that produced it.

### 2.11 The boundaries, restated as rules this design obeys

- **Analytics layer, never a system of record.** Nothing here is authoritative; it coexists with whatever risk
  and GIS stack the institution runs, and no output is styled as reviewed, approved or filed.
- **A screening indicator, not a catastrophe-model output.** No loss, damage ratio, premium or probability of
  default is estimated. Persistent on screen — in the notice bar, never the status line — and in every export.
- **No score is displayed without its rung**, and **no combined multi-peril score is produced at all**: the
  ladders do not line up (§2.1a) and they are not equally informative (§2.1b).
- **Unscorable is a first-class state, visibly distinct from low** — hatched, drawn above the low band, and
  decomposed into its three causes rather than shown as one number.
- **Distance, not drive-time.** No proximity measure is used at all. If one were ever added it would be a
  **labelled straight-line geodesic buffer** on screen and in every export, because **no self-hosted routing
  engine is named in this recipe**.
- **Near-real-time by refresh, not streaming** — and here, not even by refresh: these layers republish on a
  monthly cycle, so the app prints the vintage rather than implying freshness.
- **No per-feature write path**, and **no per-user row-level entitlements** until the auth/editing release —
  this is a **team-level** view and says so.
- **On-prem behind the perimeter and SSO. No keyed provider, and no external call the app cannot make from
  inside a bank's network.** Basemaps are keyless OSM-derived. Every hazard layer is staged inside the
  perimeter (§3), and the seismic and precipitation values are **baked at build time** rather than queried
  live — sending each asset's coordinates out of the network, one request at a time, is a **security finding,
  not a rate-limit inconvenience**.
- **English only.** One language: no language switcher, no Arabic locale, no RTL mirroring, no bilingual
  aliases or labels. **LTR throughout.**
- **Template data is synthetic where it is proprietary, and nowhere else.** The asset register is generated,
  seeded (`20260816`), derived from published *figures* and never from published *geometry*, filtered so it
  cannot attach to a real feature, and labelled on screen with a persistent notice. **Public hazard data is
  never synthesized**: a lane with no source renders empty with its citation, and every cap says so on screen.

### 2.12 The sibling devices this design must avoid

Each of these is a surface that already exists elsewhere in the product family. They are described here as
devices, so this recipe stands alone.

**1 · The weight-sensitivity argument — the swing slate and the flip meter. Forbidden as this app's
argument.** A site-selection product already owns *what the score is made of, and how far the assumptions
must move before a different option wins*: sliders that change the weighting, a slate that re-ranks live, and
a meter naming the exact weight at which the leader flips. That argument is spent. This app ships **no
`weighted-overlay`, no weight sliders and no sensitivity meter**. The protagonist is the published severity
level, and nothing else may occupy that role.

**2 · The brushable chip-row cross-filter over a chart rail. Forbidden outright.** A portfolio-exposure
product is built on a rail of brushable charts beside a hero map, where filters stack into a **visible chip
row** with a per-chip `×` and a Clear-all, and the headline is a **portfolio total**. **This app ships no
chip-row cross-filter of any kind.** The reciprocal boundary holds and is what keeps the two apart: that
product ships **no return-period control**, because its number is defined by the single published zone it
reports and cannot be stepped. The separation is not the verb — "explore" versus "score" is not a product
boundary — it is the **unit of analysis**: that app answers at the portfolio total; this one answers at the
individual asset's band. Neither headline survives on the other's terms.

**3 · The pathway/horizon comparison — two synced panes, a divider, a divergence readout. Forbidden.** A
scenario product's signature is stepping a **time horizon** while two panes advance together under two
emissions pathways, sharing one legend and one class-break set, with a readout naming the first horizon at
which they stop agreeing. **This app varies severity at a single point in time and never varies time or
pathway.** No horizon control, no pathway selector, no `swipe` divider, no divergence readout — and no
animation of a transition between rungs, which would smuggle the same idea in as motion.

**4 · The single-address report sheet. Forbidden.** An outward-facing product takes **one address**, drops a
pin, and answers with a rail of per-peril inset panes — each with its own published class, its own dashed
line to the nearest differing boundary and its own vintage — assembled into a printable sheet. **This app has
no address search, no geocoder, no pin drop and no single-property verdict.** It is the portfolio-side
workbench: many assets, banded and ranked, with no verdict issued about any one of them — which is also why
its export is a scored register and never a per-asset page set.

**5 · The switchable-definition card. Forbidden in the form the inclusion product uses — and the distinction
is fine enough to state explicitly.** A coverage product argues that a **standard is contested**, and
therefore offers the user competing definitions of the same measure and shows how much the choice moves the
answer. This app looks adjacent, because it also offers more than one threshold. **It is not the same move.**
That app offers **alternative definitions somebody could argue for**; this app steps **the levels one
publisher actually published**, and offers no alternative to them. There is no "choose your standard" card,
no side-by-side pair of competing readings, and nothing on screen invites the user to prefer one definition
over another. The rungs are given; the app reports which one you are standing on.

**6 · The completeness rack and the accumulating tray. Neither belongs here.** One sibling counts **framework
requirements** against evidence behind a sticky `n of m evidenced` counter; another accumulates **figures
into a tray**, pairs each with the claim it supports, and flags claims with no figure behind them. **This app
produces neither.** Its output is a **scored asset register** — per asset, the peril, the published severity
level, the band, the map and panel date behind it, and the screening-indicator notice. It may be *cited* by a
disclosure or a board pack; it does not assemble one.

**The distinguishing axis, restated for the build.** Every sibling above is separated from this app by the
same thing: **this app varies the published severity level and answers at the individual asset.** Nothing
else in the family does both. Build on that and the family stays legible; drift from it and this app has no
reason to exist.

---
## 3. Data sources

Market: **US-California** — chosen because it is the jurisdiction where the severity ladders are verifiable,
not because it is where the buyer is (§1.0f). Every layer below is **keyless, unauthenticated, and has a bulk
path that lets it live inside a bank's perimeter** — or it is disqualified and the reason is recorded.

### 3.1 The published lane — real, never synthesized

| Role | What it carries | Authority · URL | Fields used | Vintage | The trap |
|---|---|---|---|---|---|
| **Flood rung 1 — 1 % annual chance (100-year)** and **rung 3 — 0.2 % (500-year)**, plus the *analysed, found low* class | The NFHL `S_FLD_HAZ_AR` schema for California, and **the only reachable CA flood surface that carries plain `X`** — so it can distinguish *analysed and found low* from *never mapped* | **Cal OES** (California Governor's Office of Emergency Services) `FEMA_Flood_Hazard_Areas` — `https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/FEMA_Flood_Hazard_Areas/FeatureServer/3` | `FLD_ZONE`, `SFHA_TF`, `ZONE_SUBTY`, `DFIRM_ID` | DFIRM panels, continuously amended per panel; no single layer date | **T13.** `SFHA_TF` is not a boolean and `FLD_ZONE='X'` is two different answers — see §4 |
| **Flood rung 2 — the 200-year outline** | The SB 5 statutory severity level, as an outline | **CA GIO** `Flood_Risk_State` — `https://services.gis.ca.gov/arcgis/rest/services/InlandWaters/Flood_Risk_State/MapServer/0`, filtered `FloodZone='200'`. Corroborated against **DWR's own BAM service** (§4 T6) | `FloodZone`, `Group_` | **2002** — USACE Sacramento & San Joaquin River Basins Comprehensive Study | **T4 · T5 · T7.** Two polygons out of 48,951; USACE-sourced, not DWR-drawn; SAC–SJ Valley only; no county, no zone code |
| **Flood — the *no analysis conducted* class** | Zone D: the state publishing that it has **not** analysed that ground. Not available on the Cal OES surface | Same `Flood_Risk_State/0`, filtered `FLD_ZONE='D' AND Group_='FEMA Effective'` | `FLD_ZONE`, `Group_` | FEMA Effective | **T15.** Without `Group_='FEMA Effective'` you also select *preliminary* (non-adopted, non-regulatory) polygons |
| **Earthquake rungs 1 & 2 — 475-year and 2,475-year**, banded on a **published ordinal scale** | Modified Mercalli Intensity at 10 % and 2 % probability of exceedance in 50 years, 100 m grid | **California Geological Survey**, Map Sheet 48 — `https://gis.conservation.ca.gov/server/rest/services/CGS/MS48_MMI_PGA_10pc50/ImageServer` and `…/MS48_MMI_PGA_2pc50/ImageServer` | pixel value (MMI) | **2025** — *"Rui Chen, 2025, Map Sheet 48"*, computed on the **USGS 2023 National Seismic Hazard Model** | **T10 · T11.** `identify` and `getSamples` give different answers for the same pixel; `getSamples` 504s past ~500 points |
| **Earthquake — the raw ground motion behind the band** | PGA in g at the same two rungs, shown on the decomposition card beside the MMI degree | CGS `MS48_GroundMotion_PGA_10pc50` / `_2pc50` ImageServer | pixel value (g) | 2025 | **T10.** Same two traps |
| **Wildfire — the class, and the absence of any rung** | Fire Hazard Severity Zone: Moderate / High / Very High (+ `NonWildland` on LRA only). **No return period of any kind** | **CAL FIRE / OSFM** — SRA `https://services1.arcgis.com/jUJYIo9tSA7EHvfZ/arcgis/rest/services/FHSZSRA_23_3/FeatureServer/0` · LRA `…/FHSALRA25_v1_All/FeatureServer/0` | `FHSZ_Description`, `SRA` | SRA map dated **2023-09-29**, adopted 2024-01-31, implemented 2024-04-01 · LRA map dated **2025-03-24** | **T12.** The LRA service URL is misspelled `FHSALRA25`; the LRA layer has a fourth class the SRA layer lacks; there is **no single statewide FHSZ layer** |
| **Reporting geography + the value denominator** | Census tract polygons carrying published building exposure and 2020 Census population, on one geometry | **FEMA National Risk Index** — `https://services.arcgis.com/XG15cJAlne2vxtgt/arcgis/rest/services/National_Risk_Index_Census_Tracts/FeatureServer/0` (owner `FEMA_NationalRiskIndex`) | `TRACTFIPS`, `BUILDVALUE`, `POPULATION`, `COUNTY` | item modified **2025-12-18**; `POPULATION` is 2020 Census | **T17.** `returnDistinctValues` is silently capped at `maxRecordCount`; the CA tract set is 9,106, not the 9,129 TIGERweb publishes |

### 3.2 Sources considered and rejected — the finding is part of the product

| Source | Why it is not bound |
|---|---|
| **FEMA NFHL on `hazards.fema.gov`** — the canonical flood layer, and the one the brief points at | **Disqualified twice over.** The host resets the TLS handshake before it completes, on every attempt, and the block covers the REST root, the Map Service Center **and** every static `.zip` — so "download it instead" is not an escape from this host. And even if it answered, it is a **live external call from inside a bank's perimeter with no bulk path**. Cal OES republishes the same `S_FLD_HAZ_AR` schema from a California-operated host; the substitution is stated on screen. |
| **DWR's Best Available Maps service** — the authority for the 200-year rung | **Read for corroboration, not bound.** It exists only behind an Esri-hosted proxy (`utility.arcgis.com/usrsvcs/servers/…`); DWR's own public server 404s it, and `capabilities` is `Map,Query,Data` with **no `Extract`** (§4 T6). Binding it would put a live call to `utility.arcgis.com` inside the perimeter for a layer the CA GIO already republishes with the same two polygons (§4 T5). It is cited as the **authority for the 200-year rung's provenance and 2002 vintage**, and the GIO copy is what the app loads. |
| **USGS `nshmp-haz-ws` point service** — the obvious way to read seismic hazard per asset | **Disqualified on perimeter grounds first, and then refuted on capability.** It would require sending each asset's coordinates out of the bank's network, one request at a time — *where the assets are and what they are worth*. That is a security finding, not a rate-limit inconvenience. Separately, §4 T20 shows the `/hazard` endpoint advertises **no `returnperiod` parameter at all** (`imt, vs30, edition, region, longitude, latitude`); it returns hazard *curves*, from which a return period must be derived. The **staged CGS MS48 grid** is the path. |
| **NOAA Atlas 14 precipitation frequency** — the one California peril with a **ten-rung** ladder (1 · 2 · 5 · 10 · 25 · 50 · 100 · 200 · 500 · 1,000 years), including a real 200-year rung | **Verified live and on-prem-able, and deliberately NOT shipped as a fourth peril.** §4 T19 has the literal output. It is excluded for a design reason, not a data reason: **precipitation frequency is a depth in inches, not a hazard band at a location.** An asset does not fall inside or outside a rainfall depth, so it cannot carry a *band* — and inventing class breaks over inches would be exactly the invented-break-set problem MMI let this app avoid (§2.1d). It is recorded here, with its bulk path, because it is the strongest candidate if this app ever grows a fourth peril, and because its ladder is the proof that a jurisdiction *can* publish 100/200/500 on one axis when it chooses to. |
| **CGS earthquake-induced landslide Zone of Required Investigation** | **Absent from the open catalogue** — only its 38-polygon intersection with the liquefaction zone is published. Recorded as absent with its citation; **not** substituted from the susceptibility raster that sits beside it in the same catalogue, which is a model, not a regulatory zone. This lane renders empty if it is ever added. |
| **FEMA National Risk Index as a severity source** | Bound for **geometry, building value and population only**. Its Expected Annual Loss is built from an **annualized frequency** — severity is integrated away and no return period is exposed, so it cannot serve a rung. It is also never blended into a class a regulator publishes: it stays a separate, labelled lane. |
| **Esri `USA_Flood_Hazard_Reduced_Set`** | Reachable and carries the NFHL schema, but it is a **generalised national subset**, its California extract carries **no Zone D at all** — the one class the unscorable lane is built around — and Living Atlas redistribution terms would have to be cleared before it entered a bank's on-prem stack. An open licence question is not something to hand a bank's InfoSec. |
| **Census ACS API** | **Key-gated** (HTTP 302 with an empty body without a key) **and** a live external call. Disqualified twice. FEMA NRI's `POPULATION` — 2020 Census, on the same geometry as the hazard, keyless, `Extract`-enabled — is used instead. |
| **Any drive-time or isochrone service** | Struck by the category boundary. No self-hosted routing engine is named in this recipe, so no ring, no isochrone and no route may appear. This app has no proximity question at all. |

### 3.3 The proprietary lane — generated, seeded, labelled

An asset register is proprietary and confidential and is never public data. The template therefore ships a
**generated** register. It is not a guess dressed as data; it is constructed from published figures, and every
screen and every export says so.

**`assets` — 2,000 positions, GeoJSON, EPSG:4326, RNG seed `20260816`.** The seed is shared with the rest of
this product family, so a reader moving between apps sees a consistent portfolio.

| Attribute | How it is derived | Published anchor |
|---|---|---|
| position | uniform-random **inside a census tract polygon**, the tract drawn with probability ∝ its published building-exposure value; **never snapped to a parcel, an address or a building footprint** | FEMA NRI `BUILDVALUE` — **$7,743,807,739,479** across 9,106 CA tracts (§4 T17) |
| `tract`, `county` | inherited from the tract the position landed in | FEMA NRI / Census |
| `value_usd` | lognormal (σ = 1.1), scaled so the register total is exactly **0.5 % of California's published building exposure = $38,719,038,697**. **The 0.5 % share is the single declared assumption in this lane** and is aliased **"Value (USD — assumed distribution)"** in the table, the popup and every export | the total is anchored; the *share* and the *shape* are declared assumptions |
| `valuation_date` | uniform over calendar 2025 | — |
| `fl_1pct_band` · `fl_200yr_band` · `fl_02pct_band` · `mmi_475_*` · `mmi_2475_*` · `fire_class` | **computed at build time by point-in-polygon / point-sample against the §3.1 layers** — the same operations §4 runs, on the same services | the published hazard layers themselves |
| `*_source`, `*_vintage` | the layer name and that layer's own published date, carried per band so the decomposition card and the export never show a band without its map | the layers' own metadata |
| `generated` | the literal string `"GENERATED — seed 20260816"`, on every row and in every popup and export | — |

**Rules the generator obeys, and the app enforces on screen.** A generated number is **never** mixed into a
figure that is measured: the register's *value* is generated, its *bands* are real published classifications,
and the notice bar states exactly that split. Positions are filtered so they cannot attach to a real feature —
no parcel id, no address, no APN, no building footprint — and no popup carries a per-property verdict. **Public
hazard data is never synthesized**: the wildfire ladder renders as one disabled rung with its citation rather
than being filled with a modelled recurrence, and the landslide zone lane would render empty for the same
reason.

---

## 4. Verify

**Probed 2026-08-18** on a Windows / Git-Bash terminal (`curl 8.18.0`, schannel TLS; Python 3.12.10 for the
batched work). Every block below is **literal terminal output**, not a summary. Traps are numbered **T1 … T20**
and referenced from §2, §3, §5 and §6.

This recipe owns the **return-period dimension** of the California hazard substrate — *which severity levels
each peril actually publishes* — and the band measurements that follow from it. The layer identities, page
sizes and CORS postures for the flood, wildfire, NRI and tract layers were established on the same services
and are re-stated here as literal output rather than cited, because a recipe must stand alone.

**§C.3 gate — checked first, before any of §2 was designed.** The app survives only if ≥2 usable return
periods exist for ≥2 perils. **PASSED:** flood publishes **three** mapped levels (1 %, 200-year, 0.2 %) and
earthquake publishes **two** (475-year, 2,475-year), both keyless and both stage-able inside a perimeter.
Wildfire publishes none, which is a finding rather than a failure.

### T1 · The seismic ladder — the publisher states the return periods in its own words

```
### PROBE  https://gis.conservation.ca.gov/server/rest/services/CGS/MS48_GroundMotion_PGA_10pc50/ImageServer?f=json
HTTP 200
  name               "CGS/MS48_GroundMotion_PGA_10pc50"
  serviceDataType    "esriImageServiceDataTypeGeneric"
  pixelType          "F32"
  bandCount          1
  minValues          [0.041251201182603836]
  maxValues          [1.1325418949127197]
  meanValues         [0.31550762051121456]
  extent             {"xmin": -13849452.89159562, "ymin": 3833338.637614228, "xmax": -12704752.89159562, "ymax": 5162538.637614228, "spatialReference": {"wkid": 102100, "latestWkid": 3857}}
  spatialReference   {"wkid": 102100, "latestWkid": 3857}
  pixelSizeX         100
  pixelSizeY         100
  capabilities       "Image,Metadata,Mensuration"
  copyrightText      "Rui Chen, 2025, Map Sheet 48: Earthquake Shaking Potential for California, California Geological Survey, California Department of Conservation."
```

```
=== serviceDescription (tags stripped) ===
This image service is part of a collection of maps for PGA, PGV and spectral accelerations at 0.2 s (SA02),
1.0 s (SA10), and 2.0 s (SA20) to illustrate seismic hazards in California. For each ground motion parameter,
maps at two different hazard levels were presented: one with a 2% probability of being exceeded in 50 years
(equivalent to 2,475-year recurrence interval) and the other with 10% probability of being exceeded in 50
years (equivalent to 475-year recurrence interval). Ground motion parameters were calculated using the 2023
update of the U.S. Geological Survey National Seismic Hazard Model.
```

```
=== 2pc50 counterpart ===
HTTP 200
  name           "CGS/MS48_GroundMotion_PGA_2pc50"
  pixelType      "F32"
  bandCount      1
  minValues      [0.07136578857898712]
  maxValues      [1.7809070348739624]
  meanValues     [0.5936059360959303]
  pixelSizeX     100
  capabilities   "Image,Metadata,Mensuration"
  copyrightText  "Rui Chen, 2025, Map Sheet 48: Earthquake Shaking Potential for California, California Geological Survey, California Department of Conservation."
```

> **T1 — the seismic ladder is exactly two rungs, and the publisher names them itself.** *"2 % probability of
> being exceeded in 50 years (equivalent to 2,475-year recurrence interval)"* and *"10 % … (equivalent to
> 475-year recurrence interval)."* There is **no 100-year, 200-year or 500-year seismic product** anywhere in
> the CGS folder. The flood and seismic ladders share no rung, and no arithmetic reconciles them — which is
> what forces §2.1a's per-peril ladder. Vintage is **2025**, on the **USGS 2023 NSHM**. `capabilities` is
> `Image,Metadata,Mensuration` — **no `Download`, no `Catalog`**, so the on-prem path is the CGS raster
> release, not this service.

### T2 · The full CGS ground-motion folder — what the ladder is made of

```
=== CGS ground-motion services (folder /CGS) ===
   CGS/MS48_GroundMotion_PGA_10pc50      CGS/MS48_GroundMotion_PGA_2pc50
   CGS/MS48_GroundMotion_PGV_10pc50      CGS/MS48_GroundMotion_PGV_2pc50
   CGS/MS48_GroundMotion_SA02_10pc50     CGS/MS48_GroundMotion_SA02_2pc50
   CGS/MS48_GroundMotion_SA10_10pc50     CGS/MS48_GroundMotion_SA10_2pc50
   CGS/MS48_GroundMotion_SA20_10pc50     CGS/MS48_GroundMotion_SA20_2pc50
   CGS/MS48_MMI_PGA_10pc50               CGS/MS48_MMI_PGA_2pc50
   CGS/MS48_MMI_PGV_10pc50               CGS/MS48_MMI_PGV_2pc50
   CGS/MS48_AEL_2023                     CGS/MS48_NSHM2023_Faults
```

| Suffix | Probability | Return period | Published as |
|---|---|---|---|
| `_10pc50` | 10 % in 50 years | **475 years** | PGA · PGV · SA0.2 · SA1.0 · SA2.0 · **MMI** |
| `_2pc50` | 2 % in 50 years | **2,475 years** | PGA · PGV · SA0.2 · SA1.0 · SA2.0 · **MMI** |

> **T2 — every ground-motion parameter is published at exactly the same two rungs, and one of them is
> already an ordinal scale.** The ladder is a property of the *model*, not of the parameter, so choosing MMI
> over PGA costs nothing in severity coverage and buys a published band set (T10).

### T3 · The flood ladder — what the state's own statewide table actually contains

```
### PROBE  Flood_Risk_State/0  groupBy FloodZone
HTTP 200
{"features":[{"attributes":{"FloodZone":"100","n":32508}},{"attributes":{"FloodZone":"200","n":2}},
             {"attributes":{"FloodZone":"500","n":15265}},{"attributes":{"FloodZone":" ","n":1176}}]}
```

```
### PROBE  Flood_Risk_State/0  groupBy Group_, FloodZone   (the full cross-tab)
HTTP 200
  Group_                       FloodZone  n
  DWR Awareness                '100'      5565
  FEMA Effective               ' '        1041
  FEMA Effective               '100'      21669
  FEMA Effective               '500'      11484
  FEMA Preliminary             ' '        135
  FEMA Preliminary             '100'      5200
  FEMA Preliminary             '500'      3778
  Regional Studies             '100'      3
  Regional Studies             '500'      1
  USACE Comprehensive Study    '100'      71
  USACE Comprehensive Study    '200'      2
  USACE Comprehensive Study    '500'      2
```

> **T3 — the flood ladder is three rungs, but they are not three equal rungs.** The 100-year and 500-year
> levels are drawn by four different programmes and carry tens of thousands of polygons each; the
> **200-year level lives entirely inside `USACE Comprehensive Study` and is 2 polygons.** `DWR Awareness`
> carries **only** the 100-year level — no 200, no 500 — so the "DWR publishes three levels" reading does not
> survive the cross-tab. **Always filter `FloodZone`; never trust a sublayer id.**

### T4 · The 200-year rung — every attribute of every row

```
### PROBE  Flood_Risk_State/0  where FloodZone='200'  -- all attributes, all rows
HTTP 200
[
 {"attributes": {"FloodZone": "200", "FLD_ZONE": " ", "County": " ", "OBJECTID": 5640,
                 "Shape_Length": 5093534.557865907, "Shape_Area": 5634027135.183181,
                 "Group_": "USACE Comprehensive Study"}},
 {"attributes": {"FloodZone": "200", "FLD_ZONE": " ", "County": " ", "OBJECTID": 5641,
                 "Shape_Length": 2490493.5555279716, "Shape_Area": 3404301075.766304,
                 "Group_": "USACE Comprehensive Study"}}
]

### PROBE  Flood_Risk_State/0  where FloodZone='200'  -- extent
{"extent":{"xmin":-122.14585163812646,"ymin":36.64770487179819,
           "xmax":-119.70780067806299,"ymax":39.917887894244075,
           "spatialReference":{"wkid":4326,"latestWkid":4326}}}
```

> **T4 — California's statutory 200-year rung is two attribute-less mega-polygons over the Central Valley.**
> `FLD_ZONE` and `County` are both a **single space, not null** — so `IS NOT NULL` finds them and a legend
> driven off distinct values gets a blank category. The extent (−122.15…−119.71, 36.65…39.92) is the
> Sacramento–San Joaquin Valley and nothing else. **Guard:** the 200-year rung answers *inside / outside* and
> nothing more; it can carry no county roll-up, no zone code, and no statewide reading. Outside that extent
> the app must print **`no 200-year map here`**, never *low*.

### T5 · Is that really the DWR Best Available Map? — the service the study named does not exist

```
### PROBE  https://gis.water.ca.gov/arcgis/rest/services?f=json
  HTTP 200
{"currentVersion":11.3,"folders":["Biota","Boundaries","Climatology","Disaster","Elevation","Environment",
"Geoscientific","Imagery","InlandWaters","Location","Planning","Society","Structure","Transportation",
"Utilities","UtilitiesCommunication"],"services":[]}

### PROBE  https://gis.water.ca.gov/arcgis/rest/services/BAM2023/MapServer?f=json
  HTTP 200
{"error":{"code":404,"message":"Service BAM2023/MapServer not found ","details":[]}}

### PROBE  https://gis.water.ca.gov/arcgis/rest/services/Flood/BAM2023/MapServer?f=json
  HTTP 200
{"error":{"code":404,"message":"Service Flood/BAM2023/MapServer not found ","details":[]}}
```

```
### PROBE  every DWR folder, searching for BAM / flood / floodplain / levee / inundation
  Biota                      0 services      InlandWaters               0 services
  Boundaries                37 services      Location                   5 services
  Climatology                0 services      Planning                   3 services
  Disaster                   0 services      Society                    0 services
  Elevation                 24 services      Structure                  0 services
  Environment                8 services      Transportation             0 services
  Geoscientific             61 services      Utilities                  5 services
  Imagery                    2 services      UtilitiesCommunication     0 services
  TOTAL services on gis.water.ca.gov : 145
  matches for bam|flood|fema|inundat|levee :
    [('Boundaries/i03_Local_Maintenance_Areas_Flood_Protection', 'FeatureServer'),
     ('Boundaries/i03_Local_Maintenance_Areas_Flood_Protection', 'MapServer')]
```

> **T5 — `BAM2023` on `gis.water.ca.gov` does not exist, and neither does any floodplain service.** All 145
> services on DWR's public server were enumerated; the only flood-named one is a **levee maintenance-area
> boundary layer**. The study's §1.0 table entry for a `BAM2023` map service on this host is **refuted**.
> **Guard:** a service named in a brief, a catalogue or a study is a hypothesis until a folder listing shows
> it.

### T6 · Where the real BAM lives — and why it is cited but not bound

```
### PROBE  https://utility.arcgis.com/usrsvcs/servers/69889c3b9c13475eb3fdb3c78363a369/rest/services/Boundaries/BAM/MapServer?f=json
HTTP 200
  serviceDescription (tags stripped):
    Senate Bill 5 (SB 5), which was enacted in 2007, authorized the California Department of Water Resources
    (DWR) to develop the Best Available Maps (BAM) displaying 100- and 200-year floodplains for areas located
    within the Sacramento-San Joaquin (SAC-SJ) Valley watershed. SB 5 requires that these maps contain the
    best available information on flood hazards and be provided to cities and counties in the SAC-SJ Valley
    watershed. This effort was completed by DWR in 2008. DWR has expanded the BAM to cover all counties in
    the State and to include 500-year floodplains. The 100-, 200-, and 500-year floodplains are displayed on
    this web viewer.
  copyrightText: ''
  capabilities : Map,Query,Data
  maxRecordCount: 2000
  SUBLAYERS: [{"id":0,"name":"County Boundary"}, {"id":1,"name":"Federal Levee Centerline"},
    {"id":2,"name":"Non-Federal Levee Centerline"}, {"id":3,"name":"River/Stream Centerline"},
    {"id":4,"name":"100-Year Floodplains"}, {"id":5,"name":"FEMA Effective"},
    {"id":6,"name":"FEMA Preliminary"}, {"id":7,"name":"Regional/Special Studies"},
    {"id":8,"name":"DWR Awareness"}, {"id":9,"name":"USACE Comprehensive Study"},
    {"id":10,"name":"200-Year Floodplains"}, {"id":11,"name":"USACE Comprehensive Study"},
    {"id":12,"name":"500-Year Floodplains"}, {"id":13,"name":"FEMA Effective"},
    {"id":14,"name":"FEMA Preliminary"}, {"id":15,"name":"Regional/Special Studies"},
    {"id":16,"name":"USACE Comprehensive Study"}, {"id":17,"name":"Floodways"},
    {"id":18,"name":"Regulated Streams"}, {"id":19,"name":"Designated Floodways"},
    {"id":20,"name":"2013_FEMAEffective_Assembled_100"}, {"id":21,"name":"2013_FEMAEffective_Assembled_500"}]
```

```
=== per-sublayer identity and count ===
  /4  ERR  {"id":4,"name":"100-Year Floodplains","type":"Group Layer","geometryType":null, ...}
  /5  FEMA Effective              polygon    count: {"count":36671}
  /6  FEMA Preliminary            polygon    count: {"count":3928}
  /7  Regional/Special Studies    polygon    count: {"count":3}
  /8  DWR Awareness               polygon    count: {"count":5820}
  /9  USACE Comprehensive Study   polygon    count: {"count":71}
  /10 ERR  {"id":10,"name":"200-Year Floodplains","type":"Group Layer","geometryType":null, ...}
  /11 USACE Comprehensive Study   polygon    count: {"count":2}
  /12 ERR  {"id":12,"name":"500-Year Floodplains","type":"Group Layer","geometryType":null, ...}
  /13 FEMA Effective              polygon    count: {"count":48166}
  /14 FEMA Preliminary            polygon    count: {"count":1889}
  /15 Regional/Special Studies    polygon    count: {"count":1}
  /16 USACE Comprehensive Study   polygon    count: {"count":2}
  /19 Designated Floodways        polygon    count: {"count":73}
```

```
=== is the underlying DWR server reachable directly? ===
  https://gis.water.ca.gov/arcgis/rest/services/Boundaries/BAM/MapServer?f=json
    {"error":{"code":404,"message":"Service Boundaries/BAM/MapServer not found ","details":[]}}

=== CORS on the proxy (Origin: http://localhost:8041) ===
  GET      HTTP/1.1 200 OK   Access-Control-Allow-Origin: http://localhost:8041
  OPTIONS  HTTP/1.1 200 OK   Access-Control-Allow-Origin: http://localhost:8041
                             Access-Control-Allow-Methods: GET, HEAD, POST, OPTIONS
```

> **T6 — the authoritative 200-year map is reachable only through an Esri-hosted proxy, and it confirms the
> two-polygon finding at the source.** `Boundaries/BAM` **404s on DWR's own public server** and answers only
> at `utility.arcgis.com/usrsvcs/servers/<registered-server-id>/…`. Inside it, **`/10` "200-Year Floodplains"
> is a group layer whose only child is `/11 USACE Comprehensive Study`, with 2 features** — DWR's own service
> agrees with T3/T4. `capabilities` is `Map,Query,Data`: **no `Extract`**, so there is no bulk path off the
> proxy. **Guard, and the binding decision:** cite DWR as the *authority* for the rung's provenance and
> vintage; **bind the CA GIO copy** (T3/T4), which is California-operated, pageable and stage-able. Never put
> a runtime dependency on `utility.arcgis.com` inside a bank's perimeter.

### T7 · The 200-year rung's real vintage, and its OID

```
### PROBE  .../Boundaries/BAM/MapServer/11?f=json
  {"name": "USACE Comprehensive Study", "type": "Feature Layer", "objectIdField": null,
   "geometryType": "esriGeometryPolygon", "maxRecordCount": 2000, "capabilities": "Map,Query,Data",
   "sr": 3310, "supportsPagination": null}
  description: 'USACE provided Floodplains developed from 2002 Sacramento and San Joaquin River Basins
                Comprehensive Study'
  copyrightText: ''
  count : {"count":2}
  ids   : {"objectIdFieldName":"OBJECTID_1","objectIds":[1,2]}
  all rows: [{"attributes": {"OBJECTID_1": 1, "OBJECTID": 3, "LEVEL_": 20, "COUNT_": 554741,
              "SUM_ACRES": 1102007.257, "ACRES": 840911.241, "Shape_Area": 3403409959.7613316}},
             {"attributes": {"OBJECTID_1": 2, "OBJECTID": 4, "LEVEL_": 20, "COUNT_": 422024,
              "SUM_ACRES": 537205.245, "ACRES": 532810.082, "Shape_Area": 2154253259.861381}}]
  extent(4326): {"extent":{"xmin":-122.16559376053259,"ymin":36.629870411878898,
                           "xmax":-119.69601971024383,"ymax":39.935078418481389}}
```

> **T7 — the 200-year rung is 2002 data wearing a 2023 service, and its OID field is not `OBJECTID`.**
> The publisher's own description dates the floodplains to the **2002** USACE Comprehensive Study, while the
> parent service description talks about a programme "expanded to all counties in the State" — a reader who
> takes the service's freshness for the layer's freshness is off by more than two decades. And the directional
> OID rule fires: `objectIdField` is `null` in the layer JSON, `/query` reports **`OBJECTID_1`**, and there is
> a **decoy column literally named `OBJECTID`** carrying different values (3 and 4). Selecting on `OBJECTID`
> highlights the wrong polygon, silently. **Guard:** read `objectIdFieldName` from the `/query` response, per
> layer, every time; and print **`USACE Comprehensive Study · 2002`** on every screen and export that shows
> this rung. Note also `sr: 3310` (California Albers), so `Shape_Area` is real m² and every map request must
> pass `outSR=4326`.

### T8 · The two published copies of the 200-year outline, and the ring trap that reconciles them

```
### PROBE  Flood_Risk_State/0 where FloodZone='200'  f=geojson
  features returned: 2
  feature[0]: type=MultiPolygon  parts=110  vertices=63931  NULL vertices=0
    first 6 vertices: [[-122.04053929140326, 39.308642883497335, 0, null],
                       [-122.04053992224978, 39.30974113749993, 0, null],
                       [-122.0391259584587,  39.30930231754569, 0, null], ...]
  feature[1]: type=MultiPolygon  parts=230  vertices=35109  NULL vertices=0

Traceback (most recent call last):
  ...
  File "shapely/geometry/polygon.py", line 91, in _coords
    return [float(c) for c in o]
TypeError: float() argument must be a string or a real number, not 'NoneType'
```

```
### PROBE  the same query, f=json (Esri rings)
  feature[0]: rings=946  vertices=63931  NULL vertices=0
  feature[1]: rings=301  vertices=35109  NULL vertices=0
```

```
=== 200-yr membership: naive ring union vs server-side esriSpatialRelIntersects ===
  local PIP (every ring treated as an outer ring) : 56 assets
  server-side intersects                          : 54 assets
  local only : ['A-0642', 'A-1968']
  server only: []
    A-0642  lon=-121.499131 lat=38.584552  tract=06067005301
    A-1968  lon=-121.796969 lat=39.536306  tract=06007003600

=== the same outline, rings resolved by ORIENTATION ===
  exterior rings: 183   hole rings: 1064   polygons: 183
  union bounds: [-122.14585, 36.6477, -119.7078, 39.91789]   area(deg^2)=0.576462
  assets inside (orientation-aware)      : 54
  assets inside per SERVER-SIDE intersects: 54
  RECONCILED
```

> **T8 — two separate traps, both silent, and the second one changes the answer.**
>
> **(a) The service's own GeoJSON is not valid GeoJSON.** `f=geojson` emits **four-ordinate coordinates
> `[x, y, z, m]` with `m` as `null`**, because the layer carries Z and M. Shapely and Turf both reject it;
> the error surfaces deep inside the geometry constructor with no mention of the extra ordinate. **Guard:**
> take only the first two ordinates of every coordinate, or request `f=json` and read `rings`.
>
> **(b) Esri `rings` encode holes by orientation, not by position, and this outline is 85 % holes.** Treating
> every ring as an outer ring and unioning them fills all 1,064 holes and puts **2 of 2,000 assets inside the
> 200-year floodplain that are not in it** — a 3.7 % over-count, in the flattering direction, with nothing
> thrown and nothing to see on a map at portfolio zoom. Resolving orientation (clockwise = exterior,
> counter-clockwise = hole) reconciles the local answer to the server's **exactly: 54 = 54**. **Guard:**
> assert the reconciliation, not the code — classify a sample **both** ways, locally and by
> `esriSpatialRelIntersects`, and fail the build if they disagree by a single feature. That check is a §6 gate.

### T9 · The flood surface the app binds — and what its zone codes actually mean

```
### PROBE  https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/FEMA_Flood_Hazard_Areas/FeatureServer/3
-- IDENTITY ----------------------------------------------------
  {"name": "Flood Hazard Areas", "type": "Feature Layer", "objectIdField": "OBJECTID",
   "geometryType": "esriGeometryPolygon", "maxRecordCount": 2000, "capabilities": "Query",
   "sr": 3310, "supportsPagination": true}
  fields (20): OBJECTID  DFIRM_ID  VERSION_ID  FLD_AR_ID  STUDY_TYP  FLD_ZONE  ZONE_SUBTY  SFHA_TF
               STATIC_BFE  V_DATUM  DEPTH  LEN_UNIT  VELOCITY  VEL_UNIT  DUAL_ZONE  SOURCE_CIT
               GFID  esri_symbology  Shape__Area  Shape__Length
-- COUNT vs IDS ------------------------------------------------
  count : {"count": 70856}
  ids   : objectIdFieldName="OBJECTID" len=70856
-- REAL PAGE SIZE (asked 50000) --------------------------------
  returned=2000  exceededTransferLimit=True
-- VALUE SHAPE (grouped counts) --------------------------------
  FLD_ZONE    distinct=8   [('X',37738),('AE',21155),('A',7277),('AO',2498),('VE',1383),
                            ('AH',778),('A99',24),('V',3)]
  SFHA_TF     distinct=2   [('F',37737),('T',33119)]
  ZONE_SUBTY  distinct=28  [('0.2 Percent Annual Chance Flood Hazard',59110),
                            ('Area of Minimal Flood Hazard',6257),('Floodway',2474), ...]
  DFIRM_ID    distinct=66
-- EXTENT (outSR=4326) -----------------------------------------
  {"xmin": -124.50980645527285, "ymin": 32.42255479898717,
   "xmax": -113.49785968534945, "ymax": 41.98828506137611}
-- CORS (Origin: http://localhost:8041, FULL preflight) --------
  GET     HTTP 200  Access-Control-Allow-Origin: *
  OPTIONS HTTP 200  Access-Control-Allow-Origin: *
```

> **T9 — `FLD_ZONE='X'` is two different answers, and only `ZONE_SUBTY` separates them.**
> `0.2 Percent Annual Chance Flood Hazard` (the shaded 500-year fringe) and `Area of Minimal Flood Hazard`
> are both "analysed and found outside the 1 %", but they are **not the same statement** — and it is precisely
> the first of them that becomes *IN* when the app steps from the 1 % rung to the 0.2 % rung. A legend that
> merges the two erases this app's headline number. **Guard:** classify on `FLD_ZONE` + `SFHA_TF` for the 1 %
> rung and on `ZONE_SUBTY` for the 0.2 % rung; never on `STUDY_TYP`, which is inconsistent free text. Note
> `sr: 3310`, so pass `outSR=4326` for map geometry; and the page size is **2,000 with
> `exceededTransferLimit: True`**, so 70,856 polygons is 36 pages at ingest.

### T10 · MMI — the published ordinal band set, and the two endpoints that disagree

```
### PROBE  https://gis.conservation.ca.gov/server/rest/services/CGS/MS48_MMI_PGA_10pc50/ImageServer?f=json
 {"name": "CGS/MS48_MMI_PGA_10pc50", "pixelType": "F32", "bandCount": 1,
  "minValues": [4.326104164123535], "maxValues": [9.679162979125977],
  "meanValues": [7.341129724023458], "pixelSizeX": 100.000020354063,
  "capabilities": "Image,Metadata,Mensuration",
  "copyrightText": "Rui Chen, 2025, Map Sheet 48: Earthquake Shaking Potential for California, ..."}

### PROBE  .../MS48_MMI_PGA_10pc50/ImageServer/legend?f=json
 {"layers":[{"layerId":0,"layerName":"CGS/MS48_MMI_PGA_10pc50","layerType":"Raster Layer",
   "legendType":"Stretched","legend":[{"label":"High : 9.67916", ...},{"label":"", ...},
   {"label":"Low : 4.3261", ...}]}]}

### PROBE  .../MS48_MMI_PGA_2pc50/ImageServer/legend?f=json
 {"layers":[{... "legendType":"Stretched","legend":[{"label":"High : 10.3934", ...},
   {"label":""...},{"label":"Low : 5.21581", ...}]}]}
```

```
=== identify, one point at a time (PGA 10pc50) ===
  Sacramento     HTTP 200  {"objectId":0,"name":"Pixel","value":"0.205429","location":{"x":-13524694.742234295,"y":4661915.3403233131,"spatialReference":{"wkid":102100,"latestWkid":3857}}, ...}
  San Francisco  HTTP 200  {"objectId":0,"name":"Pixel","value":"0.528822","location":{"x":-13627665.271218073,"y":4547675.3543405589, ...}}
  Los Angeles    HTTP 200  {"objectId":0,"name":"Pixel","value":"0.529744","location":{"x":-13162828.473512601,"y":4035813.3662658855, ...}}
  Fresno         HTTP 200  {"objectId":0,"name":"Pixel","value":"0.220888","location":{"x":-13334638.97560294,"y":4402622.2329451507, ...}}

=== getSamples with a MULTIPOINT (the same 4 points, one request) ===
HTTP 200
{"samples":[
 {"location":{"x":-121.4944,"y":38.581600000000002,"spatialReference":{"wkid":4326,"latestWkid":4326}},"locationId":0,"value":"0.205428749","resolution":100},
 {"location":{"x":-122.4194,"y":37.774900000000002,...},"locationId":1,"value":"0.528821766","resolution":100},
 {"location":{"x":-118.2437,"y":34.052199999999999,...},"locationId":2,"value":"0.529743671","resolution":100},
 {"location":{"x":-119.7871,"y":36.7378,...},"locationId":3,"value":"0.220887884","resolution":100}]}
```

> **T10 — MMI removes the invented-break-set problem, and the two read endpoints are not interchangeable.**
>
> **(a) The band set is published, not chosen.** CGS serves the *same two return periods* as **Modified
> Mercalli Intensity**, and MMI is an ordinal scale with published degree definitions. Banding on MMI degree
> means the app reports a class somebody else defined; banding on PGA in g would have required this app to
> publish its own breaks and defend them. The observed range is **4.33–9.68 at 475 years** and
> **5.22–10.39 at 2,475 years** — degrees IV to X. The **one** choice that remains is taking the integer
> floor of a continuous surface, and the app prints the raw value beside the degree so the reader sees it.
> Note `legendType: "Stretched"` — CGS renders MMI continuously, so the *rounding* is the app's, even though
> the *scale* is not.
>
> **(b) `identify` and `getSamples` answer differently.** `identify` returns **6 significant figures**
> (`"0.205429"`) and a `location` that is the **snapped pixel centre in EPSG:3857** — not the point you asked
> about. `getSamples` returns **9 significant figures** (`"0.205428749"`), echoes **your** coordinate in 4326,
> and adds `locationId` and `resolution`. **Guard:** pick one endpoint and record which; the app uses
> `getSamples`, because a decomposition card that prints a location must print the asset's location, not a
> pixel centre 70 m away.

### T11 · The batch ceiling — and why it is a design constraint, not a tuning knob

```
=== getSamples, multipoint batches (POST, seeded random CA points) ===
  asked   100 -> HTTP 200   samples=100
  asked   250 -> HTTP 200   samples=250    10.6s
  asked   500 -> HTTP 200   samples=500    25.3s
  asked   600 -> HTTP None  ERR <HTTPError 504: 'Gateway Time-out'>   30.9s
  asked   750 -> HTTP None  ERR <HTTPError 504: 'Gateway Time-out'>   31.1s
  asked  1000 -> HTTP None  ERR <HTTPError 504: 'Gateway Time-out'>
  asked  2000 -> HTTP None  ERR <HTTPError 504: 'Gateway Time-out'>
```

> **T11 — the limit is a 30-second gateway timeout, not a documented point count, and it fails as an HTTP
> error rather than an ArcGIS error object.** Throughput is ~50 ms per point, so the wall is wherever 30
> seconds lands: **500 points succeed at 25.3 s; 600 fail at 30.9 s.** Nothing in the service metadata
> advertises this. Two consequences, and the second one is architectural:
>
> - **Guard:** batch at **≤400 points**, retry with backoff, and treat a 504 as *"too many points"* rather
>   than *"service down"* — the same request with fewer points succeeds immediately.
> - **The seismic ladder cannot be read interactively.** 2,000 assets × 2 rungs is 10 batches and about
>   4 minutes. That is a build-time bake, not a click — which is why §2.7 mounts no `analysis` widget and why
>   every band in this app is a **column, not a computation**. The perimeter rule reaches the same conclusion
>   independently (§3.2), and it is worth noting that the two arguments are independent: even a bank that
>   permitted the external call could not afford the latency.

### T12 · Wildfire — the class, the two surfaces, and the absence of a rung

```
### PROBE  https://services1.arcgis.com/jUJYIo9tSA7EHvfZ/arcgis/rest/services/FHSZSRA_23_3/FeatureServer/0
  {"name": "FHSZSRA_23_3", "type": "Feature Layer", "geometryType": "esriGeometryPolygon",
   "maxRecordCount": 2000, "capabilities": "Query", "sr": 102100, "supportsPagination": true}
  description: Fire Hazard Severity Zone classes from the map dated September 29, 2023, as adopted on
               January 31, 2024 and implemented on April 1, 2024
  count : {"count": 18423}   ids : objectIdFieldName='OBJECTID' len=18423
  FHSZ_Description   distinct=3  ["High", "Moderate", "Very High"]
  SRA                distinct=1  ["SRA"]
  SRA-2023   {'High': 5824, 'Moderate': 4188, 'Very High': 8411}

=== service name resolution ===
  FHSALRA25_v1_All     -> [(0, 'FHSZLRA25_v1_All')]
  FHSZLRA25_v1_All     -> ERR Invalid URL

### PROBE  https://services1.arcgis.com/jUJYIo9tSA7EHvfZ/arcgis/rest/services/FHSALRA25_v1_All/FeatureServer/0
  {"name": "FHSZLRA25_v1_All", "type": "Feature Layer", "maxRecordCount": 2000,
   "capabilities": "Query,Extract", "sr": 3310, "supportsPagination": true}
  description: Fire Hazard Severity Zone classes from the map dated March 24, 2025
  count : {"count": 9752}
  FHSZ_Description   distinct=4  ["High", "Moderate", "NonWildland", "Very High"]
  SRA                distinct=1  ["LRA"]
  LRA-2025   {'High': 2049, 'Moderate': 4741, 'NonWildland': 1954, 'Very High': 1008}
  CORS: GET 200 Access-Control-Allow-Origin: *   OPTIONS preflight 200
```

> **T12 — wildfire publishes a hazard class and no probability whatsoever, and getting to it is three traps
> deep.**
>
> **(a) There is no return period.** FHSZ is an ordinal class derived from fuel, terrain and weather under
> PRC §4201-4204; "Very High" carries no annual probability and no recurrence interval. This is the finding
> that gives wildfire a one-rung ladder in §2, not a design compromise.
> **(b) The service URL is misspelled.** The item *title* gives `FHSZLRA25` (FHS-**Z**); only
> `FHSALRA25` (FHS-**A**) resolves. Deriving the endpoint from the title concludes the layer does not exist.
> **(c) The two surfaces have different class schemes and different vintages.** LRA carries a fourth class,
> **`NonWildland` (1,954 polygons)**, which is a *mapped determination of no wildland hazard* — **not** the
> same as being outside the zone layer. A renderer built on the SRA's three values drops or mis-colours it,
> and collapsing the two loses exactly the distinction a disclosure depends on. There is **no single current
> statewide FHSZ layer**: the picture is the union of 18,423 SRA polygons (map dated 2023-09-29) and 9,752
> LRA polygons (map dated 2025-03-24), and both dates must be printed.

### T13 · The register, and its band at every published flood rung

The generated register (§3.3) classified against the live services. **2,000 point queries per service, zero
errors.**

```
tracts pulled from FEMA NRI (paged 2,000/page)          : 9106
SUM(BUILDVALUE)                                         : $7,743,807,739,479
register: 2000 assets, seed 20260816
  total value  $38,719,038,697   (0.5% of published CA building exposure — the declared assumption)
  median $11,102,230   min $196,910   max $413,656,231
  distinct tracts occupied: 1714   distinct counties: 53

flood point queries (Cal OES FEMA_Flood_Hazard_Areas/3) : 2000 assets, 0 errors, 137.3s
fhsz_sra  point queries                                 : 2000 assets, 0 errors, 120.4s
fhsz_lra  point queries                                 : 2000 assets, 0 errors, 114.2s
Flood_Risk_State point queries                          : 2000 assets, 0 errors, 232.8s
```

```
=== FLOOD: band at each published rung (n=2000 assets) ===
  at the 1%   annual chance : {'UNSCORABLE_nopolygon': 1566, 'IN': 142, 'LOW': 292}
  at the 0.2% annual chance : {'UNSCORABLE_nopolygon': 1566, 'IN': 307, 'LOW': 127}
  BAND MOVERS 1% -> 0.2% (LOW -> IN) : 165 assets   $3,730,617,729
  UNSCORABLE for flood               : 1566 assets   $30,213,460,266

=== FLOOD band x value ===
  at the 1% annual chance:
     IN                         142 assets  $2,561,062,698
     LOW                        292 assets  $5,944,515,734
     UNSCORABLE_nopolygon      1566 assets  $30,213,460,266
  at the 0.2% annual chance:
     IN                         307 assets  $6,291,680,427
     LOW                        127 assets  $2,213,898,005
     UNSCORABLE_nopolygon      1566 assets  $30,213,460,266

=== flood band movers by county (top 10) ===
  Santa Clara         38 movers  $619,351,118
  Orange              35 movers  $834,347,260
  Los Angeles         14 movers  $501,507,756
  Alameda             13 movers  $228,167,811
  San Bernardino      10 movers  $306,638,843
  Monterey             8 movers  $104,787,152
  Sacramento           7 movers  $270,251,531
  Fresno               7 movers  $172,039,737
  San Joaquin          6 movers  $50,393,907
  Ventura              4 movers  $92,852,086
```

> **T13 — the flood ladder is informative, and the movers are concentrated.** **165 of 2,000 assets (8.3 %,
> $3.731 bn)** are *analysed and found low* at the 1 % rung and *IN* at the 0.2 % rung. They are not evenly
> spread: **73 of the 165 are in Santa Clara and Orange counties alone**, which is what makes the count
> actionable rather than decorative — a policy threshold written at "1-in-100" is silent about a specific,
> nameable set of assets in a specific, nameable set of counties. **Guard:** the count is derived from state
> on every render, never stored as a constant; the figures above are the reproduction target for §6.

### T14 · The seismic ladder — and the measured reason the app refuses to combine

```
=== MMI degree at each published rung (floored) ===
  475-yr  (10% in 50 yr): {'V': 24, 'VI': 225, 'VII': 467, 'VIII': 1207, 'IX': 77}
  2475-yr (2%  in 50 yr): {'VI': 17, 'VII': 238, 'VIII': 508, 'IX': 1212, 'X': 25}

=== MMI cross-tab: 475-yr (rows) x 2,475-yr (cols), asset counts ===
            VI     VII    VIII      IX       X
  V         15       9       0       0       0
  VI         2     214       9       0       0
  VII        0      15     421      31       0
  VIII       0       0      78    1124       5
  IX         0       0       0      57      20

  BAND MOVERS 475 -> 2475 (MMI degree changes): 1848 of 2000 assets   $36,001,513,969
  step size distribution: {1: 1794, 0: 152, 2: 54}
```

> **T14 — 92.4 % of the register changes earthquake band, against 8.3 % on the flood ladder, and that
> asymmetry is the app's most defensible structural finding.** Reading a continuous ground-motion field five
> times further out moves almost everything by exactly one degree (**1,794 of 2,000 step by 1**), so a
> band-change count is a **discriminator for flood and noise for earthquake**. A single cross-peril "band
> movers" figure would therefore be meaningless even if the ladders shared a rung — which they do not (T1,
> T3). This is the second, independent reason the app **scores per peril and refuses to combine**, and it is
> measured rather than argued. **Guard:** the earthquake rungs must print the near-total movement as an
> expected property of a continuous surface, or a reader will mistake it for a finding.

### T15 · The unscorable lane, decomposed — the biggest number on the screen

```
=== decomposing the flood UNSCORABLE lane (assets with no Cal OES polygon) ===
  Zone D on the state feed - NO ANALYSIS CONDUCTED (published)   158 assets  $2,826,292,648
  a state polygon exists but is not Zone D                        40 assets  $1,042,736,205
  no polygon on EITHER published flood surface                  1368 assets  $26,344,431,412

=== the two published CA flood surfaces disagree (cross-check) ===
  Cal OES says IN at 1%, state feed has no polygon      : 7
  state feed has a 100-yr polygon, Cal OES says LOW/none : 33
  FloodZone values seen at asset points: {'500': 378, '': 168, '100': 219, '200': 54}

=== the four states of a flood answer, as the app must show them ===
  IN at the 1% (SFHA)                              142    7.1%  $2,561,062,698
  moves IN at the 0.2% only                        165    8.2%  $3,730,617,729
  analysed, stays LOW at both                      127    6.3%  $2,213,898,005
  UNSCORABLE - Zone D, no analysis conducted       158    7.9%  $2,826,292,648
  UNSCORABLE - no polygon on either surface       1368   68.4%  $26,344,431,412
  UNSCORABLE - state polygon, not classifiable      40    2.0%  $1,042,736,205
  TOTAL                                           2000 (must equal 2000)
```

> **T15 — 78.3 % of the register, $30.2 bn, has no published flood polygon at its location, and *unscorable*
> is three different things.** Only **158 assets** sit on ground the state has explicitly published as
> **Zone D — no analysis conducted**; **1,368** have no polygon on *either* published surface; **40** have a
> state polygon that carries no classifiable zone. Collapsing these into one grey bucket would hide the only
> one of the three that is an authoritative statement. And the two published surfaces **disagree at 40 asset
> points** (7 one way, 33 the other), which is why the app names the surface behind every band.
>
> **The honest limit on the big number.** The Cal OES extract polygonises the flood hazard areas plus the
> shaded and minimal `X` areas; it does **not** tile the whole of every DFIRM panel. So **68.4 % is an upper
> bound on silence, not a measurement of "unmapped"**, and the app labels it exactly as measured. The parts
> that *are* exact are the Zone D lane (7.9 %) and the surface disagreement. From inside a bank's perimeter,
> California's open flood surfaces can answer *"is there a flood polygon here?"* and cannot answer *"is there
> a map here?"* — the layer that would settle it is behind the blocked FEMA host (§3.2).

### T16 · Wildfire on the register, and the seismic sampling that produced T14

```
=== WILDFIRE: no published return period ===
  FHSZ class: {'NonWildland': 1450, 'Very High': 244, 'High': 138, 'Moderate': 117, None: 51}
  outside BOTH FHSZ surfaces (unmapped): 51   $986,869,980
  assets with NO published recurrence for wildfire at any rung: 2000 (ALL of them)

=== the seismic bake ===
  mmi_475  : 5 batches of 400 -> 400 samples each, 123.7s,  NoData/absent: 0
  mmi_2475 : 5 batches of 400 -> 400 samples each, 129.3s,  NoData/absent: 0
  pga_475  : 5 batches of 400 -> 400 samples each, 127.6s,  NoData/absent: 0
  pga_2475 : 5 batches of 400 -> 400 samples each, 128.7s,  NoData/absent: 0

=== THE HEADLINE ===
  register: 2000 assets, $38,719,038,697, seed 20260816
  flood band movers between the two published regulatory rungs : 165
  of those, inside the 200-yr outline but outside the 1% SFHA  : 28
  seismic band movers between the two published rungs          : 1848
  assets with no published return period for wildfire          : 2000
  assets inside the 200-yr outline                             : 54   $1,046,888,352
```

> **T16 — wildfire's *unmapped* count is small, and that matters as much as the flood result.** Only **51 of
> 2,000 assets ($987 M, 2.5 %)** fall outside both FHSZ surfaces, against 78.3 % for flood — so *"the maps are
> silent"* is **not** automatically the big number, and a design that assumed it would have been wrong about
> one of its own three perils. Note also that `NonWildland` (1,450 assets) is a **mapped determination**, and
> the app must never merge it with the 51 unmapped ones. The seismic grid, by contrast, has **no NoData at
> all** across the register — the MS48 surface covers every asset, which is why earthquake has no unscorable
> lane and flood does.

### T17 · The denominator — FEMA NRI tracts

```
### PROBE  https://services.arcgis.com/XG15cJAlne2vxtgt/arcgis/rest/services/National_Risk_Index_Census_Tracts/FeatureServer/0
### where = STATEABBRV='CA'
  {"name": "NRI_CensusTracts_Prod", "type": "Feature Layer", "geometryType": "esriGeometryPolygon",
   "maxRecordCount": 2000, "capabilities": "Query,Extract,ChangeTracking", "sr": 102100,
   "supportsPagination": true}
  fields (469)
  count : {"count": 9106}
  ids   : objectIdFieldName='OBJECTID' len=9106
  CORS  : GET 200 Access-Control-Allow-Origin: *   OPTIONS preflight 200
  item  : title "National Risk Index Census Tracts", owner FEMA_NationalRiskIndex,
          modified 2025-12-18, accessInformation "Federal Emergency Management Agency"

=== paged pull, this build ===
  offset     0 -> 2000 features (total 2000)
  offset  2000 -> 2000 features (total 4000)
  offset  4000 -> 2000 features (total 6000)
  offset  6000 -> 2000 features (total 8000)
  offset  8000 -> 1106 features (total 9106)
  TOTAL CA NRI tracts pulled: 9106  in 37.7s
  SUM(BUILDVALUE) = $7,743,807,739,479
```

> **T17 — bind the denominator to one tract register and say which.** NRI publishes **9,106** California
> tracts; the Census TIGERweb ACS2022 layer publishes **9,129**, and the 23-row difference is structural (22
> water tracts plus one special-use tract), not noise. A total computed on 9,129 and a total computed on
> 9,106 will not agree, and the difference is invisible unless declared. This app uses **NRI throughout** —
> hazard, building value and population on one geometry, so no join is required — and prints the register's
> name. Separately, `returnDistinctValues` on this service is **silently capped at `maxRecordCount` (2,000)`**,
> so "2,000 distinct values" means "at least 2,000"; every count here comes from a paged pull, never from a
> distinct query. `capabilities: Query,Extract` gives the on-prem path via `createReplica`.

### T18 · The theme, measured

```
=== MEASURED CONTRAST (WCAG 2.1 relative luminance) ===
--- LIGHT mode, bg #FFFFFF / panel #F4F6F8 ---
  fg        #101418   vs bg 18.50:1   vs panel 17.07:1  PASS
  muted     #4A5560   vs bg  7.61:1   vs panel  7.02:1  PASS
  primary   #0B5FA5   vs bg  6.57:1   vs panel  6.07:1  PASS
  danger    #A32218   vs bg  7.50:1   vs panel  6.92:1  PASS
  warning   #8A5200   vs bg  6.39:1   vs panel  5.90:1  PASS
  success   #1F6B3B   vs bg  6.51:1   vs panel  6.01:1  PASS
  info      #0F5F6B   vs bg  7.32:1   vs panel  6.76:1  PASS
  border    #C7CED6   vs bg  1.59:1   vs panel  1.47:1  border-only
--- DARK mode, bg #12161B / panel #1A2027 ---
  fg        #E8EDF2   vs bg 15.42:1   vs panel 13.93:1  PASS
  muted     #9AA7B4   vs bg  7.40:1   vs panel  6.69:1  PASS
  primary   #6FB4F2   vs bg  8.20:1   vs panel  7.41:1  PASS
  danger    #FF8A7A   vs bg  7.93:1   vs panel  7.16:1  PASS
  warning   #F2B457   vs bg  9.89:1   vs panel  8.94:1  PASS
  success   #6FD394   vs bg  9.88:1   vs panel  8.92:1  PASS
  info      #5FD0DE   vs bg 10.00:1   vs panel  9.04:1  PASS
  border    #39424C   vs bg  1.78:1   vs panel  1.61:1  border-only

=== DATA COLOURS — identical in both themes, used as MAP FILLS + as TEXT via a paired token ===
  IN at this rung                  light-text #B3261E  6.54:1 on white | dark-text #F2B8B5 10.64:1 on #12161B
  MOVES IN at this rung            light-text #8A5200  6.39:1 on white | dark-text #F5C77E 11.55:1 on #12161B
  analysed, low                    light-text #0F5F6B  7.32:1 on white | dark-text #7FD3DE 10.62:1 on #12161B
  UNSCORABLE / no published rung   light-text #5B6570  5.93:1 on white | dark-text #AFBAC6  9.22:1 on #12161B

=== fill alpha for polygon underlays ===
  hazard underlay fill alpha = 40/255 = 0.157
```

> **T18 — every informational state clears 4.5:1 in both modes, measured.** `border` is the only token below
> the threshold and is non-informational by construction: no state in this app is ever carried by a border
> alone. Where a hue serves as both a fill and as text it is **two tokens**, listed above as a pair.

### T19 · NOAA Atlas 14 — the ten-rung ladder that exists, verified and deliberately not shipped

```
### PROBE  https://hdsc.nws.noaa.gov/cgi-bin/new/fe_text_mean.csv?lat=38.5816&lon=-121.4944&type=pf&data=depth&units=english&series=pds
HTTP 200
Point precipitation frequency estimates (inches)
NOAA Atlas 14 Volume 6 Version 2
Data type: Precipitation depth
Time series type: Partial duration
Project area: Southwest
Latitude: 38.5816 Degree
Longitude: -121.4944 Degree

PRECIPITATION FREQUENCY ESTIMATES
by duration for ARI (years):, 1,2,5,10,25,50,100,200,500,1000
5-min:,   0.114,0.141,0.180,0.214,0.265,0.308,0.355,0.408,0.487,0.584
60-min:,  0.381,0.471,0.600,0.715,0.885,1.03,1.19,1.36,1.63,1.95
24-hr:,   1.62,2.16,2.85,3.42,4.18,4.78,5.38,6.00,6.85,7.52
3-day:,   2.46,3.17,4.08,4.81,5.77,6.50,7.22,7.95,8.92,9.65
10-day:,  3.75,4.87,6.24,7.30,8.64,9.60,10.5,11.4,12.6,13.4

### CORS (Origin: http://localhost:8041)
HTTP/1.1 200 OK
Content-Type: text/html; charset=UTF-8
   (no Access-Control-Allow-Origin header)

### bulk grids — the on-prem path, ranged GET
  sw100yr24ha.zip -> HTTP 206  bytes=1024   magic: 504b0304
  sw200yr24ha.zip -> HTTP 206  bytes=1024   magic: 504b0304
  sw500yr24ha.zip -> HTTP 206  bytes=1024   magic: 504b0304
```

> **T19 — the only California peril that publishes 100, 200 AND 500 on one axis is precipitation, and it
> cannot carry a band.** Ten average recurrence intervals (**1 · 2 · 5 · 10 · 25 · 50 · 100 · 200 · 500 ·
> 1,000 years**) × durations from 5 minutes to 60 days, keyless, with real ZIP grids per return period for
> on-prem staging (PK magic confirmed by ranged GET). Two reasons it is recorded here rather than shipped:
> a **precipitation depth in inches is not a hazard band at a location** — an asset does not fall inside or
> outside a rainfall depth, so turning it into a band would mean inventing class breaks, which is exactly what
> MMI let this app avoid (§2.1d). And two smaller facts worth carrying: the version string is **"Volume 6
> Version 2"**, not v2.3 as the study recorded; and the endpoint returns **`Content-Type: text/html` for a
> `.csv` URL with no `Access-Control-Allow-Origin` header**, so it is a build-time source only — which suits
> the perimeter rule anyway.

### T20 · USGS NSHM web services — the study's parameter claim, refuted

```
### PROBE  https://earthquake.usgs.gov/nshmp-haz-ws/hazard
HTTP 200
{
  "status": "usage",
  "description": "Compute hazard curve data at a location",
  "syntax": "https://earthquake.usgs.gov/nshmp-haz-ws/hazard/{edition}/{region}/{longitude}/{latitude}/{imt}/{vs30}",
  ...
}
 parameter keys: ['imt', 'vs30', 'edition', 'region', 'longitude', 'latitude']
```

```
### PROBE  the newer service, four different paths
  https://earthquake.usgs.gov/ws/nshmp/swagger/nshmp-ws.yml   HTTP 200  bytes=49192
  https://earthquake.usgs.gov/ws/nshmp/openapi.json           HTTP 200  bytes=49192
  https://earthquake.usgs.gov/ws/nshmp/swagger.json           HTTP 200  bytes=49192
  https://earthquake.usgs.gov/ws/nshmp/hazard                 HTTP 200  bytes=49192
  (identical 49,192-byte HTML document for all four; no 'returnperiod' string in any of them)
```

> **T20 — two corrections, and one of them is a general trap.**
>
> **(a) `nshmp-haz-ws/hazard` advertises no `returnperiod` parameter.** Its parameters are
> `imt, vs30, edition, region, longitude, latitude`; it returns hazard **curves**, and a return period must be
> derived from a curve. The study's claim that the service accepts a `returnperiod` in `[1..4000]` does not
> hold against the endpoint's own usage document. This is a correction, not a blocker — the service was
> already disqualified on perimeter grounds (§3.2).
>
> **(b) The newer `/ws/nshmp/` service is a single-page app that returns HTTP 200 and the same 49,192-byte
> HTML for *every* path**, including paths that do not exist. **Guard:** a 200 is not evidence an endpoint
> exists. Check the `Content-Type`, or check that two different paths return two different bodies — otherwise
> an existence probe passes for every URL you can imagine.

### Summary — what each peril publishes, measured

| Peril | Rungs actually published | Source | Band set | On the register |
|---|---|---|---|---|
| **Flood** | **1 % (100-yr)** · **200-yr** · **0.2 % (500-yr)** | Cal OES `FEMA_Flood_Hazard_Areas/3` · CA GIO `Flood_Risk_State/0` `FloodZone='200'` | published zone codes | **165 of 2,000 move band** between 1 % and 0.2 %; **54 inside the 200-yr outline**, **28 of them outside the 1 % SFHA**; **1,566 unscorable** |
| **Earthquake** | **475-yr (10 % / 50 yr)** · **2,475-yr (2 % / 50 yr)** | CGS `MS48_MMI_PGA_10pc50` / `_2pc50` | **published ordinal scale — MMI degree** | **1,848 of 2,000 move band**; 0 unscorable (full grid coverage) |
| **Wildfire** | **NONE — no return period at any level** | CAL FIRE FHSZ SRA 2023-09-29 ∪ LRA 2025-03-24 | ordinal hazard class, **not a probability** | **2,000 with no published recurrence**; 51 outside both surfaces; 1,450 `NonWildland` (mapped, not unmapped) |
| **Precipitation** *(verified, not shipped — T19)* | **1 · 2 · 5 · 10 · 25 · 50 · 100 · 200 · 500 · 1,000 yr** | NOAA Atlas 14 Vol. 6 v2 | a **depth**, not a band | — |

**The ladders share no rung, and only one of them discriminates.** Flood steps on 100/200/500; earthquake on
475/2,475; wildfire not at all. Any UI offering a single return-period control across the three, or a chart
plotting them on one probability axis, is fabricating the wildfire series and mis-stating the other two.

### CORS posture — probed with an `Origin` header

| Host | GET `ACAO` | OPTIONS preflight | Delivery |
|---|---|---|---|
| `services.arcgis.com` (Cal OES, FEMA NRI) | `*` | **200** | browser-direct, any headers |
| `services1.arcgis.com` (CAL FIRE) | `*` | **200** | browser-direct, any headers |
| `services.gis.ca.gov` (CA GIO — `Flood_Risk_State`) | echoes Origin | **403** | browser-direct **for simple GETs only** — a custom header triggers a preflight that fails |
| `gis.conservation.ca.gov` (CGS MS48) | echoes Origin | **200** (+`Allow-Private-Network`) | browser-direct |
| `utility.arcgis.com` (DWR BAM proxy) | echoes Origin | **200** | reachable, **not bound** (§3.2) |
| `hdsc.nws.noaa.gov` (NOAA Atlas 14) | **none** | — | **build-time only** |
| `hazards.fema.gov` (NFHL) | — | — | **TLS reset — disqualified** |

### On-prem viability — the sovereignty constraint

| Layer | Bulk path | Verdict |
|---|---|---|
| Cal OES `FEMA_Flood_Hazard_Areas/3` | `Query` only — page 70,856 at 2,000 (36 pages) | ✅ via ingest |
| CA GIO `Flood_Risk_State/0` | MapServer — page 48,951 at 1,000/page; or the CNRA open-data hub | ✅ via ingest |
| CGS MS48 MMI / PGA grids | CGS raster release (`filerequest.conservation.ca.gov`) → serve as **COG** | ✅ |
| CAL FIRE FHSZ LRA 2025 | AGOL **`Extract`** | ✅ |
| CAL FIRE FHSZ SRA 2023 | `Query` only — page 18,423 at 2,000 | ✅ via ingest |
| FEMA NRI tracts | AGOL **`Extract`** (`createReplica`), from FEMA's own account | ✅ |
| NOAA Atlas 14 grids | keyless ZIPs per return period, HTTP 206 confirmed | ✅ *(not shipped — T19)* |
| **DWR BAM (`utility.arcgis.com` proxy)** | **none — `Map,Query,Data`, no `Extract`** | ⛔ **cited, not bound** |
| **USGS `nshmp-haz-ws`** | n/a — a live per-point external call | ⛔ **disqualified** |
| **FEMA NFHL (`hazards.fema.gov`)** | none — service and ZIP both blocked | ⛔ **disqualified** |

---
## 5. Build steps

**This app targets the React `<StrataApp config={AppLayout}>` path** — the J.5 layout engine — not the house
vanilla pattern. The reason is structural rather than stylistic: the signature loop is a `views` node applying
a `mapState` to the store on every step, and the six rung subtrees are the same subtree with three
substitutions (§2.4). That is a component tree, and the vanilla pattern would have to hand-roll the state
machine that `<StrataApp>` already ships. `layers.json` stays a plain ESRI Web Map JSON document that
`<StrataMap>` reads; the app *references* it and never replaces it.

Nothing in this build queries a hazard service at runtime. **Every band is baked at build time into the
register**, for the two independent reasons §4 established: the perimeter rule forbids sending asset
coordinates out of the network (§3.2), and the seismic sampler cannot answer interactively anyway (T11).

### 5.1 Scaffold

```
/new-app          # silhouette from §2.2, theme from §2.6, one fixed page
```

Answer the wizard with: one page, `type:"fixed"`; light theme; a map hero with a left panel; export enabled.
Then replace the generated `AppLayout` with §2.4's tree.

### 5.2 Stage the published lane

`/add-data` each layer in §3.1, then set `layerDefinition.definitionExpression` and `drawingInfo` per layer.

| Layer id | Source | `definitionExpression` at author time |
|---|---|---|
| `flood-sfha` | `arcgis-feature` — Cal OES `…/FEMA_Flood_Hazard_Areas/FeatureServer/3` | `SFHA_TF='T'` |
| `flood-02pct` | same service | `ZONE_SUBTY='0.2 Percent Annual Chance Flood Hazard'` |
| `flood-200yr` | `arcgis-map` — CA GIO `…/Flood_Risk_State/MapServer/0` | `FloodZone='200'` |
| `flood-noanalysis` | same service | `FLD_ZONE='D' AND Group_='FEMA Effective'` |
| `mmi-475` / `mmi-2475` | `imageserver` — CGS `MS48_MMI_PGA_10pc50` / `_2pc50` | — |
| `fire-sra` | `arcgis-feature` — `FHSZSRA_23_3/FeatureServer/0` | — |
| `fire-lra` | `arcgis-feature` — `FHSALRA25_v1_All/FeatureServer/0` | — |
| `tracts` | `arcgis-feature` — FEMA NRI census tracts | `STATEABBRV='CA'`, `visibility:false` |

Four things to get right, each from a numbered trap:

- **Read `objectIdFieldName` from each layer's own `/query` response** and write it into the layer's binding.
  Do not assume `OBJECTID`: the 200-year layer reports **`OBJECTID_1`** and carries a decoy column named
  `OBJECTID` (**T7**).
- **Bind the LRA service at its misspelled URL** `FHSALRA25_v1_All`. The URL the item title implies 404s
  (**T12**).
- **Polygon fills at 40/255 alpha**, and `esriSMSCircle` for the asset markers — never `esriSMSPath`.
- **Never send a custom header to `services.gis.ca.gov`** — its OPTIONS preflight is 403, so a simple GET
  works and a preflighted request does not (§4 CORS table).

### 5.3 Generate the register — seeded, and committed alongside the app

A build-time script, committed with the app so the numbers reproduce from the seed.

1. **Page the tract frame.** FEMA NRI tracts, `where STATEABBRV='CA'`, `outFields TRACTFIPS,BUILDVALUE,COUNTY,POPULATION`,
   `outSR=4326`, `geometryPrecision=5`, paged at 2,000 → **9,106 features, `SUM(BUILDVALUE)` = $7,743,807,739,479**
   (T17). Assert both numbers; a mismatch means the vintage moved and every figure downstream must be re-derived.
2. **Seed `20260816`.** Draw 2,000 tracts with probability ∝ `BUILDVALUE`; place one uniform-random point
   inside each drawn tract by rejection sampling in its bounding box. **Never snap to a parcel, address or
   footprint.**
3. **Value.** Lognormal σ = 1.1, scaled so the register total is **0.5 % of published CA building exposure =
   $38,719,038,697**. The 0.5 % share and the lognormal shape are **the only declared assumptions in the
   register** and are aliased `"Value (USD — assumed distribution)"` everywhere they appear.
4. **Classify flood.** One point query per asset against `FEMA_Flood_Hazard_Areas/3` returning
   `FLD_ZONE,ZONE_SUBTY,SFHA_TF,DFIRM_ID`; and one against `Flood_Risk_State/0` returning
   `FLD_ZONE,FloodZone,Group_`. Eight threads, four retries with backoff. Derive `fl_1pct_band` from
   `SFHA_TF='T'`, `fl_02pct_band` from that **or** `ZONE_SUBTY='0.2 Percent Annual Chance Flood Hazard'`, and
   split the unscorable lane three ways per T15.
5. **Classify the 200-year rung.** Pull the two polygons as `f=json` and assemble them **by ring orientation**
   — clockwise is an exterior ring, counter-clockwise is a hole. Do **not** use `f=geojson` (its coordinates
   carry a null M ordinate) and do **not** union every ring as a polygon (**T8**). Then **assert the
   reconciliation**: classify the same 2,000 points server-side with `esriSpatialRelIntersects` and fail the
   build if the two answers differ by one feature. Expected: **54 = 54**.
   Assets outside the outline's extent get `fl_200yr_band = 'NO_200YR_MAP_HERE'`, never `'OUT'`.
6. **Bake the seismic rungs.** `getSamples` against `MS48_MMI_PGA_10pc50` and `_2pc50`, **batched at 400
   points** (T11 — 500 works at 25 s, 600 returns a 504 at 31 s). Store the raw MMI **and** its integer floor
   **and** the Roman-numeral band. Repeat for the two PGA services so the decomposition card can print the
   ground motion beside the intensity. Expect **zero NoData** across the register (T16); any NoData is a
   signal the point left the grid and must render *unscorable*, not zero.
7. **Classify wildfire.** Point queries against both FHSZ surfaces. `fire_class` takes SRA first, then LRA;
   `fire_authority` records which surface answered; `fire_rung` is the constant `'NONE_PUBLISHED'`. An asset
   answered by neither is **unmapped** and must never be merged with `NonWildland`.
8. **Carry provenance per band.** Every `*_band` field gets a `*_source` (the layer name) and a `*_vintage`
   (that layer's own published date — `2002` for the 200-year rung, `2023-09-29` / `2025-03-24` for the two
   FHSZ surfaces, `2025` for MS48). A band without its map never reaches the screen.
9. **Stamp `generated`** with the literal `"GENERATED — seed 20260816"` on every row.
10. Write `assets.geojson`, EPSG:4326, and add it six times to `layers.json` as
    `assets-fl-1pct` · `assets-fl-200yr` · `assets-fl-02pct` · `assets-mmi-475` · `assets-mmi-2475` ·
    `assets-fire` — same source, six `uniqueValue` renderers, one per rung's band field, with the four band
    colours of §2.6 and **`UNSCORABLE` hatched**.

### 5.4 Symbology

`/symbology` per asset layer — a genuine ESRI `uniqueValue` renderer on that rung's band field. Four classes,
in this legend order (unscorable **above** low, never below it):

```
IN at this rung                #B3261E   esriSMSCircle
MOVES IN at this rung          #8A5200   esriSMSCircle      (0.2 % and 2,475-yr rungs only)
analysed, found low            #0F5F6B   esriSMSCircle
UNSCORABLE / no published rung #5B6570   esriSMSCircle, hatched outline
```

Hazard underlays get a `simple` renderer, fill alpha **40/255**, in the same hue as the rung's *IN* class so
the underlay and the assets read as one statement.

### 5.5 Popups

`/popup` on each asset layer — a genuine ESRI `popupInfo`. Field order is fixed and is the same order the
export uses: the asset id, **`GENERATED — seed 20260816`**, the peril, **the rung**, the band, the map behind
the band, that map's vintage, then the value marked `(assumed distribution)`. No per-property verdict, no
address, no parcel id, and no combined score.

### 5.6 Layout and wiring

Author the `AppLayout` from §2.4 and the fourteen connections from §2.5. Build the flood rung-1 subtree first
and get it right, then generate the other five by the three substitutions — the map widget is authored **once**
and every other rung re-filters the same live map through the store.

### 5.7 Export

`/export` — composed PDF and scored-register CSV, reached from the `data-actions` menu (**not** a `button`;
its `buttonClick` emitter is not shipped). Every export carries the peril, the rung, the per-band map and
vintage, the screening-indicator notice and the `GENERATED — seed 20260816` string. **No atlas.**

---

## 6. Verify the app

Run the standard build gate — [`building-apps.md`](strata/docs/guide/building-apps.md) §7 — and then these,
which are this app's own terms. Each cites the trap or measurement it defends.

**Reproduction — the numbers must come back from the seed**

- [ ] The tract frame pulls **9,106** CA tracts with `SUM(BUILDVALUE)` = **$7,743,807,739,479** (T17). A
      different number means the NRI vintage moved; **re-derive every figure below before shipping**, do not
      patch the constant.
- [ ] The register regenerates from seed `20260816` to **2,000 assets, $38,719,038,697, 1,714 tracts,
      53 counties** (T13).
- [ ] Flood bands reproduce: **142 IN / 292 LOW / 1,566 UNSCORABLE at 1 %**, and **307 / 127 / 1,566 at
      0.2 %** (T13).
- [ ] The unscorable lane splits **158 / 1,368 / 40** and the three sum to 1,566 (T15).
- [ ] MMI degrees reproduce at both rungs, and the cross-tab's diagonal-plus-one shape holds:
      **1,794 assets step exactly one degree, 152 step none, 54 step two** (T14).
- [ ] Wildfire reproduces **1,450 NonWildland / 244 Very High / 138 High / 117 Moderate / 51 unmapped** (T16).

**The ring reconciliation — a hard gate, not a warning**

- [ ] The 200-year classification computed **locally by ring orientation** equals the one computed
      **server-side by `esriSpatialRelIntersects`**, exactly: **54 = 54**. A one-feature disagreement fails
      the build (T8). Naively unioning every ring gives 56 and throws nothing — this check is the only thing
      that catches it.
- [ ] No code path reads `f=geojson` from `Flood_Risk_State` (its coordinates carry a null M ordinate, T8).

**Honesty on screen — the claims this app cannot defend if blurred**

- [ ] **No score, band or count is displayed anywhere without its rung** beside it. Walk every KPI, chart
      axis, table header, legend title, popup and PDF page.
- [ ] **No combined multi-peril score exists** in the UI, the export or the register's fields.
- [ ] ***Unscorable* is visibly distinct from *low*** — hatched, drawn **above** low in every legend and
      stacked bar, and never coloured as the bottom of a ramp.
- [ ] The **three causes of unscorable** are separately visible; the Zone D lane is labelled *"no analysis
      conducted (published)"*, not *"no data"* (T15).
- [ ] `NonWildland` (**mapped**, 1,450) and *outside both FHSZ surfaces* (**unmapped**, 51) are two states,
      never merged (T12, T16).
- [ ] The 200-year rung prints **`USACE Comprehensive Study · 2002 · SAC–SJ Valley only`** on screen and in
      every export, and reads **`no 200-year map here`** outside the outline's extent — never *low* (T4, T7).
- [ ] The **68.4 % flood-silence figure is labelled an upper bound**, exactly as measured, and the app never
      claims to know whether a *map* exists where a *polygon* does not (T15).
- [ ] The earthquake rungs carry the line explaining that near-total band movement is an expected property of
      reading a continuous surface five times further out (T14).
- [ ] The **screening-indicator notice is persistent** — in the header notice bar, **never** the status line,
      which load progress overwrites.
- [ ] Every decomposition line names **the layer and that layer's vintage**; the MMI line prints the raw value
      and the floor (*"8.42 → VIII (floored)"*).
- [ ] The **`GENERATED — seed 20260816`** string appears in the notice bar, in every popup and in every export
      row. No generated number is mixed into a measured figure.
- [ ] The value column is aliased **"(assumed distribution)"** wherever it appears (§3.3).

**The loops**

- [ ] Stepping a rung reclasses the map, moves every KPI, redraws the chart and reorders the table — and the
      old rung's numbers are gone from the screen entirely, not merely recoloured.
- [ ] Stepping a rung after a legend or chart filter **restores the full set**, because every rung rewrites
      all twelve `definitionExpression`s (§2.4).
- [ ] Row → adopt (fly + popup) and row again → **release** (highlight cleared, popup closed).
- [ ] Map `featureSelect` → the row highlights back. Bidirectional or not at all.
- [ ] Every filtered count keeps its denominator (`165 of 2,000`).
- [ ] `Esc` unwinds **one thing at a time** — a popup first (the asset popup + decomposition card: one selection, so one
      press closes both — `@strata/map-controls` 1.0.3 closes one popup layer per press), then an open
      Layers / Basemap drawer, then the app's own steps: clear the band filter first, then climb.
- [ ] A deep link round-trips the reading (peril, rung, band).
- [ ] **≥3 connections fire within ten seconds of load, unprompted**; all fourteen of §2.5 are live.

**Shape, theme and language**

- [ ] The app **opens on a view where its own signature is visible** — the flood ladder at rung 1, with the
      band-change counter and the unscorable split both on screen. **Confirm by screenshot, not by reasoning.**
- [ ] `responsive.small` collapses the rail/map row at phone width, with the stepper and the notice above the
      fold.
- [ ] Contrast re-measured, not eyeballed: every informational state ≥ 4.5:1 **in both modes** (T18).
- [ ] Basemap is keyless and follows the theme; the `theme-switch` `initial` matches `theme.mode`.
- [ ] **English only**: no `lang-switch` in the tree, no Arabic locale registered, LTR throughout, and every
      label, alias, KPI caption, chip, export header and PDF string in English.
- [ ] No `weighted-overlay`, no weight slider, no chip row, no swipe divider, no address box, no tray, no
      requirements rack anywhere in the tree (§2.12).

**Suites**

- [ ] The `AppLayout` validates against `@strata/schema`: registry widget types only, plus the one labelled
      `placeholder`.
- [ ] `layers.json` round-trips as ESRI Web Map JSON; everything is EPSG:4326.
- [ ] `cd strata && pnpm -r build && pnpm test` green before any of the above is asserted.

---

## 7. Harvest — gaps and traps to carry into `strata/docs/troubleshooting.md`

**Core gaps found while building against the shipped surface.** Each is a limitation of the current core, not
a data trap; each was worked around in §2 and the workaround is named.

| # | Gap | Evidence | What this app did |
|---|---|---|---|
| **G1** | **The `views` `nav:"slides"` stepper cannot be a primary control.** It renders a fixed `‹ title ›` bar with **30 × 26 px** chevron buttons and no size or prominence option. The assigned skeleton calls for the rung control to be "sized as a primary control, because it governs every number below it" — that is not expressible today. | `StrataApp.tsx` `ViewsRenderer`, `stepBtnStyle` | Shipped on the stepper; put a labelled `placeholder` in the header where the promoted control will sit; filed the `rung-ladder` New-widget block (§2.9). `[core: open]` |
| **G2** | **`views` binds no keyboard.** `←`/`→` do not step a slides node; only Tab-and-Enter on the chevrons works. The house keyboard default (`←`/`→` step the signature dimension) is unimplemented for the one node that most needs it. | same — no `keydown` handler in `ViewsRenderer` | Documented in the placeholder label; §6 does not assert arrow-key stepping. `[core: open]` |
| **G3** | **`mapState.activeLayers` sets the active layer only — it cannot show or hide layers.** `applyMapState` calls `setActiveLayer(mapState.activeLayers[0])` and ignores the rest of the array. A `views` node therefore cannot swap *which layers are drawn*, which is the obvious way to build a reclassing stepper. | `StrataApp.tsx` `applyMapState` | Used `definitionExpression` `1=1`/`1=0` across all twelve layers on every rung instead — which turned out better, because it also makes a left-behind legend filter self-healing (§2.4). Worth recording as the pattern, and worth fixing so `activeLayers` means what its name says. `[core: open]` |
| **G4** | **Doc drift: the manifest lists the `views` → `viewChange` emitter as pending; it is shipped.** `ViewsRenderer.go()` emits `{type:"viewChange", source:"views", payload:{viewId}}` on every step. A designer reading the manifest would design around a trigger that already works. | `StrataApp.tsx` `ViewsRenderer.go` vs `COMPONENT-MANIFEST.md` §4.1 | Not relied on (the same filter would be written twice — §2.5), but the manifest row should move from *pending* to *shipped*. **Code is the source of truth**; the doc needs the update. |

**New data traps for `troubleshooting.md`.** Symptom → cause → guard, in the file's own form.

- **§3 Field semantics —** *A field that looks like a return-period ladder can be prose.* `[data]`
  DWR's Designated Floodways layer carries `Avg_Freq` with 11 distinct values including
  `"20 year"`, `"50 year"`, `"100 year"`, `"150 year"`, **`"60 year, 65 year, 80 year"`** and **`"SPF"`**
  (Standard Project Flood). A compound value and a non-numeric sentinel in the same column that a parser would
  read as a recurrence interval. **Guard:** never parse a severity out of a free-text column; read the
  publisher's structured rung (a layer, a service suffix, a coded field) or record the peril as unstepped.
  The same layer's `Date_Adopted` is epoch-ms with **negative values** (`-48297600000` = 1968), so a parser
  that treats epoch as unsigned drops the oldest adoptions.

- **§4 Geometry —** *A service's own `f=geojson` output can be invalid GeoJSON.* `[data]`
  A Z- and M-enabled layer emits four-ordinate coordinates `[x, y, z, null]`. Shapely and Turf both fail deep
  inside the geometry constructor with a message that never mentions the extra ordinate
  (`TypeError: float() argument must be … not 'NoneType'`). **Guard:** slice every coordinate to its first two
  ordinates, or request `f=json` and read `rings`.

- **§4 Geometry —** *Ring orientation changes the answer by a measurable amount, silently, in the flattering
  direction.* `[app]`
  Confirms the existing Esri-ring entry with a measurement: an outline of **183 exterior rings and 1,064 hole
  rings** unioned without orientation put **2 of 2,000 sample points inside a regulatory floodplain that are
  not in it** — 3.7 % over-count, nothing thrown, invisible at portfolio zoom. **Guard:** assert by
  consequence, not by reading the code — classify the same sample **both** locally and server-side with
  `esriSpatialRelIntersects`, and fail the build on a one-feature disagreement.

- **§5 Services —** *An ImageServer's `identify` and `getSamples` do not answer the same question.* `[data]`
  On the same raster and the same point: `identify` returns **6 significant figures** and a `location` that is
  the **snapped pixel centre in the service's own SR**; `getSamples` returns **9 significant figures**, echoes
  **your** coordinate in the SR you asked in, and adds `locationId` and `resolution`. **Guard:** pick one and
  record which. If a UI prints a location beside a value, use `getSamples` — otherwise it prints a pixel
  centre tens of metres from the feature.

- **§5 Services —** *An ImageServer batch limit can be a gateway timeout, and it fails as an HTTP error.*
  `[data]`
  `getSamples` with a multipoint: **500 points → HTTP 200 in 25.3 s; 600 → HTTP 504 in 30.9 s.** The wall is a
  30-second gateway timeout at ~50 ms per point, not a documented count, and nothing in the service metadata
  advertises it. The failure is an `HTTPError`, not an ArcGIS `{"error":{...}}` object, so error-shape checks
  miss it. **Guard:** batch at ≤400, treat a 504 as *"too many points"* and retry smaller, and never design an
  interactive control over a raster sampler — budget it as a build-time bake.

- **§5 Services —** *A single-page app returns HTTP 200 and an identical body for every path, including paths
  that do not exist.* `[data]`
  Four different URLs on one service — `swagger/nshmp-ws.yml`, `openapi.json`, `swagger.json` and `hazard` —
  all returned **HTTP 200 with the same 49,192-byte HTML document**. An existence probe that checks only the
  status code passes for any URL you can imagine. **Guard:** check the `Content-Type`, or check that two
  different paths return two different bodies, before concluding an endpoint exists.

- **§5 Services —** *An agency's authoritative service can exist only behind an Esri-hosted proxy.* `[data]`
  A statutory floodplain map 404s on the publishing agency's own public ArcGIS server and answers only at
  `utility.arcgis.com/usrsvcs/servers/<registered-server-id>/…`, with `capabilities: Map,Query,Data` and **no
  `Extract`**. **Guard:** for an on-prem deployment, treat a `usrsvcs` URL as an external runtime dependency
  and find a republished copy; cite the proxy as the *authority*, bind the copy.

- **§5 Services —** *A service named in a brief, a catalogue or a study is a hypothesis.* `[app]`
  A named map service was absent from its stated host; enumerating **all 145 services across all 16 folders**
  showed the only flood-named service was a levee-maintenance boundary layer. **Guard:** list the folder
  before believing the service, and record the enumeration — a negative is only citable if it is exhaustive.

- **§3 Field semantics —** *A "vintage" can belong to the service and not to the layer.* `[data]`
  A parent service described a programme "expanded to all counties in the State" while the child layer's own
  description dated its content to a **2002** study — a 20-year gap between what the service implies and what
  the layer contains. **Guard:** read the *layer's* description, not the service's, and print the layer's date.

**Design findings worth carrying into the guide rather than the traps file.**

- **A ladder with one rung is a statement.** Giving wildfire a rung stepper whose chevrons are both disabled
  says *"this peril publishes no severity levels"* more clearly than any caption, and it cannot be missed or
  scrolled past. Reach for a disabled control over a footnote when the absence *is* the finding.
- **Structure beats discipline for cross-contamination.** Holding each rung's KPIs, chart, table and renderer
  in its own `views` subtree makes it *impossible* to show a number from one severity level beside a band from
  another. That is a stronger guarantee than a rule someone has to remember, and it costs only repetition in
  the JSON.
- **Prefer a published ordinal scale to a class-break set you chose.** Switching the seismic band from PGA in
  g to MMI degree moved the classification from *"breaks this app picked"* to *"a scale a publisher defined"*,
  and reduced the app's own contribution to a single, printable rounding step. When two products of the same
  model are available, take the one that is already banded.

---

## 8. Sources

### The app's bound and rejected services (all probed 2026-08-18 — §4)

- **Cal OES `FEMA_Flood_Hazard_Areas`** — `https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/FEMA_Flood_Hazard_Areas/FeatureServer/3`
  (California Governor's Office of Emergency Services; NFHL `S_FLD_HAZ_AR` schema; 70,856 CA polygons; the
  only reachable CA flood surface carrying plain `X`). **T9, T13.**
- **CA GIO `Flood_Risk_State`** — `https://services.gis.ca.gov/arcgis/rest/services/InlandWaters/Flood_Risk_State/MapServer/0`
  (California Department of Technology / Geographic Information Officer; 48,951 polygons; carries the
  **200-year** rung as `FloodZone='200'` and the **Zone D** *no analysis conducted* class).
  `copyrightText`: *FEMA (http://www.fema.gov/index.shtm), DWR (http://www.dwr.ca.gov)*. **T3, T4, T8, T15.**
- **DWR Best Available Maps (BAM)** — `https://utility.arcgis.com/usrsvcs/servers/69889c3b9c13475eb3fdb3c78363a369/rest/services/Boundaries/BAM/MapServer`
  (California Department of Water Resources, reachable only through the Esri-hosted proxy; the **authority**
  for the 200-year rung's provenance and its **2002 USACE Comprehensive Study** vintage). Viewer:
  `https://gis.bam.water.ca.gov/bam/`. Programme page: `https://water.ca.gov/Programs/Flood-Management`.
  **Cited, not bound — T6, T7.**
- **California Geological Survey, Map Sheet 48** — `https://gis.conservation.ca.gov/server/rest/services/CGS/MS48_MMI_PGA_10pc50/ImageServer`
  and `…/MS48_MMI_PGA_2pc50/ImageServer` (plus the PGA pair `MS48_GroundMotion_PGA_10pc50` / `_2pc50`).
  `copyrightText`: *"Rui Chen, 2025, Map Sheet 48: Earthquake Shaking Potential for California, California
  Geological Survey, California Department of Conservation."* Ground motions computed on the **USGS 2023
  update of the National Seismic Hazard Model**. **T1, T2, T10, T11, T14, T16.**
- **CAL FIRE / OSFM Fire Hazard Severity Zones** — SRA
  `https://services1.arcgis.com/jUJYIo9tSA7EHvfZ/arcgis/rest/services/FHSZSRA_23_3/FeatureServer/0`
  (*"map dated September 29, 2023, as adopted on January 31, 2024 and implemented on April 1, 2024"*) · LRA
  `https://services1.arcgis.com/jUJYIo9tSA7EHvfZ/arcgis/rest/services/FHSALRA25_v1_All/FeatureServer/0`
  (*"map dated March 24, 2025"*). Programme page:
  `https://osfm.fire.ca.gov/what-we-do/community-wildfire-preparedness-and-mitigation/fire-hazard-severity-zones`.
  Statutory basis PRC §4201-4204. **T12, T16.**
- **FEMA National Risk Index — census tracts** — `https://services.arcgis.com/XG15cJAlne2vxtgt/arcgis/rest/services/National_Risk_Index_Census_Tracts/FeatureServer/0`
  (owner `FEMA_NationalRiskIndex`; item modified 2025-12-18; `accessInformation: Federal Emergency Management
  Agency`; used for tract geometry, `BUILDVALUE` and 2020-Census `POPULATION` only — **never** for severity,
  because its Expected Annual Loss integrates severity away). **T17.**
- **NOAA Atlas 14 Volume 6 Version 2 (California)** — Precipitation Frequency Data Server
  `https://hdsc.nws.noaa.gov/pfds/`, point CSV endpoint `https://hdsc.nws.noaa.gov/cgi-bin/new/fe_text_mean.csv`,
  bulk grids `https://hdsc.nws.noaa.gov/pub/hdsc/data/sw/`. Ten average recurrence intervals, 1–1,000 years.
  **Verified live and on-prem-able; deliberately not shipped — T19.**
- **USGS National Seismic Hazard Model web services** — `https://earthquake.usgs.gov/nshmp-haz-ws/hazard` and
  `https://earthquake.usgs.gov/ws/nshmp/`. **Disqualified on perimeter grounds and refuted on the
  `returnperiod` claim — T20.**
- **FEMA National Flood Hazard Layer** — `https://www.fema.gov/flood-maps/national-flood-hazard-layer` ·
  service host `hazards.fema.gov`. **Disqualified: the host resets the TLS handshake for non-browser clients,
  across the REST root, the Map Service Center and every static `.zip`; and it is a live external call from
  inside a bank's perimeter with no bulk path.** §3.2.

### The standard and the statute

- **IFRS S2 Climate-related Disclosures (June 2023)** —
  `https://www.ifrs.org/content/dam/ifrs/publications/html-standards-issb/english/2023/issued/issbs2.html` ·
  accompanying guidance
  `https://www.ifrs.org/content/dam/ifrs/publications/pdf-standards-issb/english/2023/issued/part-b/issb-2023-b-ifrs-s2-climate-related-disclosures-accompanying-guidance-part-b.pdf`.
  **¶29(c)** — the cross-industry metric *"the amount and percentage of assets or business activities
  vulnerable to climate-related physical risks."* **¶22** — the scenarios used and their sources, the time
  horizons, the key assumptions and *"significant areas of uncertainty considered."* **¶25** — the process for
  identifying climate-related risks and *"the inputs and parameters the entity uses."* The standard is **not
  prescriptive about physical-risk methodology**, which is exactly why the severity level and the map behind
  every classification must be shown rather than assumed.
- **Senate Bill 5 / Central Valley Flood Protection Act of 2008** —
  `https://www.leginfo.ca.gov/pub/07-08/bill/sen/sb_0001-0050/sb_5_bill_20071010_chaptered.html`. Sets the
  **200-year urban level of flood protection** for the Sacramento–San Joaquin Valley and required cities and
  counties there to amend general plans, zoning and building regulations to it. **The 200-year map is
  Valley-only and the 200-year obligation is Valley-only** — §4 T4/T7 confirmed the map's extent matches the
  statute's geography, and the app must not imply either is statewide.
- **Seismic Hazards Mapping Act 1990 (PRC §2690 et seq.)** and the **Alquist-Priolo Earthquake Fault Zoning
  Act 1972 (PRC §2621)** — `https://conservation.ca.gov/cgs/sh/program`. The regulatory Zones of Required
  Investigation. Not bound here (they carry a single mapped condition, not a stepped severity), and recorded
  so that a later reader does not mistake them for a ladder.
- **PRC §4201-4204** — the statutory basis for CAL FIRE's Fire Hazard Severity Zones, which is why they are a
  **hazard class** rather than a probability (T12).

### The benchmarks — page-verified 2026-08-18 during §1, carried forward for §2.10's novelty claim

- **Climate X** — `https://www.climate-x.com/spectra` · `https://www.climate-x.com/spectra/methodology` ·
  `https://www.climate-x.com/regulation/ifrs-s2`. Asset- and portfolio-level financial loss metrics across
  ~11–12 EU-Taxonomy-aligned hazards; RCP and SSP pathways to 2100; *"glass-box methodology"*. **Return periods
  are not disclosed on the public methodology page.**
- **XDI (Cross Dependency Initiative)** — `https://xdi.systems/` · `https://archive.xdi.systems/xdi-products/`.
  **VAR%** and **MVAR%**, both *"a derivative of Annual Average Loss"*; Failure Probability is an **annual**
  probability. **Integrates severity away — the driving return period is not recoverable from the output.**
- **Jupiter Intelligence — ClimateScore Global** — `https://www.jupiterintel.com/climatescore-global`.
  **Customizable return periods of 2, 5, 10, 20, 50 and 100 years for all hazards, extended to 200, 500 and
  1,000 for flooding and extreme wind.** Delivered as SaaS and enterprise API.
- **Moody's / RMS — Climate on Demand & CoD Pro** —
  `https://developer.rms.com/climate-on-demand/docs/introduction-to-climate-on-demand`. **Return Period Damage
  Ratios** for portfolio stress testing at exceedance probabilities. API-delivered.
- **First Street** — `https://firststreet.org/methodology/flood`. Flood Factor 1–10 per US building over 30
  years; **the API returns flood depth broken down by return period** behind an opaque score.
- **HazardHub (Guidewire)** — hazard scores as **letter grades A–F**; no return period.
  **ZestyAI** — `https://zesty.ai/products/wildfire`; **annual** probabilities (L1, L2), not a stepped ladder.
  **Cape Analytics** — building characteristics from imagery; acquired by Moody's, January 2025; not a
  hazard-severity product.
- **Deployment posture, stated as a verified absence.** Climate X, XDI, Jupiter and Moody's/RMS all document
  delivery as **SaaS and/or API**; **none publicly documents an in-perimeter or on-premises deployment**, and
  none of the pages read states a data-residency guarantee for an uploaded asset register. That is an absence
  of published evidence rather than proof no such option is negotiable — but it is what a security review
  would find, and it is the procurement gate that makes an in-perimeter screening app buyable at all.

### The published brief

- `https://tabaqat.net/solutions/financial-services` — category page, read 2026-08-13. (No per-solution page
  yet; the solution slug returns 404.)

### Build references

- [`recipes/README.md`](recipes/README.md) — recipe anatomy, the three states, and the `Template:` protocol.
- [`recipes/COMPONENT-MANIFEST.md`](recipes/COMPONENT-MANIFEST.md) — the config truth for every widget, node,
  trigger, action and theme key used above, and the **§10 freestyle charter** this `open-design` recipe is
  written under.
- [`strata/docs/guide/app-design.md`](strata/docs/guide/app-design.md) — silhouettes, layout, interactivity,
  theme and the ship checklist.
- [`strata/docs/guide/building-apps.md`](strata/docs/guide/building-apps.md) — §7, the build gate §6 starts
  from.
- [`strata/docs/how-to/find-and-verify-data.md`](strata/docs/how-to/find-and-verify-data.md) — §2, the
  seven-step probe every block in §4 follows.
- [`strata/docs/troubleshooting.md`](strata/docs/troubleshooting.md) — the field-tested trap catalogue; §7
  above is this build's contribution to it.
- **The shared California data record**, where the feeds probed here are registered for reuse:
  `.private/data_sources/data_sources_ca.md` (California-operated) and
  `.private/data_sources/data_sources_national.md` (national scope).
