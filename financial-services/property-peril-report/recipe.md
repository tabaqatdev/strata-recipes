# Recipe — Property Peril Report (Financial Services)

> **State: Researched — buildable.** §§1–5 are complete, every endpoint is curl-verified against a live
> service, and §4 carries the literal output with its traps numbered. `/recipe` may run this.
>
> §1 was researched and page-verified on **2026-08-18**. §§2–8 were written against it, and against a
> probe run the same day, on **2026-08-18**. Three things in §2 changed because of what §4 measured, and
> each says so where it bites: the entry point is the **assessor parcel frame**, not a geocoder; **wind is
> dropped** and dam-failure inundation replaces it; and the margin is **three states**, not one number.

**Template:** `insets-grid` — one locator map plus a grid of synchronised inset panes, one per statutory
hazard row, sharing one pin and one address. The skeleton is written out in full in §2.2, so a builder
holding only this file never needs to look the id up.

**Published brief** — verbatim from [tabaqat.net/solutions/financial-services](https://tabaqat.net/solutions/financial-services),
read 2026-08-13:

> **Property Peril Report** · Status: **Soon**
> "One-page hazard sheet per address: flood, fire, wind, quake, distance to risk"
> Standard: **Peril scoring conventions**

Two corrections to that brief, both established below and both carried into the design. **Wind is not on
the sheet** — California publishes no wind hazard zone, the only reachable wind surface is a tract-level
rating with no boundary to be near, and the keyed alternative is barred by the on-prem boundary (§4.8). And
**"peril scoring conventions" is the wrong frame**: the convention this app follows is a *statutory
disclosure row set*, not a score, and the app produces no score, no grade and no composite of any kind
(§2.4).

**"Distance to risk" is in the published brief**, and it is the one app in this programme where the distance
measure is the headline rather than a compromise. It is a **straight-line separation** — never a drive-time
— and it is labelled as such on screen and in every export.

**The buyer of record** is the **underwriting lead at an insurer or a mortgage lender**. The person who
*reads* the sheet is often not the buyer: a producer, an agent, a homeowner appealing a wildfire score, or a
disclosure preparer. That split is why the app is outward-facing and why its tone is a public register
rather than an ops console.

> **Scope (honest).** This is the **outward-facing** member of the climate family — one address at a time,
> no portfolio. It reports **published hazard mapping at a location**; it is **not** an insurance
> determination, a flood-zone determination for lending purposes, a valuation, a survey, a catastrophe
> model, or advice, and every screen and every exported sheet says so. **Read-only.** No address is
> retained beyond the session unless the requester explicitly asks for logging, which then needs its own
> privacy notice. **English only** — one language, LTR throughout (§2.4, rule 15).

---

## 1. Study — researched 2026-08-18

Everything below was read on the open web on 2026-08-18 and is cited in *What was read*, at the end of this
section; §8 reconciles that list with the services §4 went on to probe the same day. What this section
settles is the *business*: the question, the obligations, the incumbents, the honest scope, and the one
number that would be new. **§3 and §4 have since been paid** — every source named as owed below is probed,
with literal output, and two of this section's recommendations (drop wind, add dam inundation; treat the
pane set as a statutory row set) are carried into §2.

### The question, the decision, the buyer

> **The one business question.** *What does published hazard mapping say about **this one address** — and
> how close is it to a different answer?*

**The decision it drives.** Underwrite, price, or require a survey on this single property — and, on the
consumer side of the same transaction, whether to challenge a determination that was made on a boundary the
property is only just inside.

**The buyer of record** is the **underwriting lead at an insurer or a mortgage lender**. The person who
*reads* the sheet is often not the buyer: a producer, an agent, a homeowner appealing a score, or a
disclosure preparer. That split is the reason the app is outward-facing and the reason its tone is a public
register rather than an ops console.

**Honest scope.** The app reports **published hazard mapping at a location**. It is **not** an insurance
determination, a flood-zone determination for lending purposes, a valuation, a survey, a catastrophe model,
or advice. It is read-only. It holds no portfolio. It retains no address beyond the session. Every screen and
every exported sheet says so.

### The market mismatch, stated plainly

**The build is California. The buyer is not.** The verified market for this recipe is **US-California**,
because California is where the substrate is public, current, and page-verifiable: FEMA's National Flood
Hazard Layer, CAL FIRE / Office of the State Fire Marshal Fire Hazard Severity Zones, California Geological
Survey Alquist-Priolo earthquake fault zones and seismic hazard zones, and a statutory disclosure instrument
that fixes exactly how these are reported. Meanwhile the named US prospects for this category are
**Maryland-based**, and internal targeting is **Saudi-first**.

So: **California is where the data is verifiable, not where the buyer is.** Three consequences the build must
carry rather than discover:

1. **The California build is a reference implementation and a demo, not a shipped market.** Its value is that
   every number on screen can be traced to a public map with an effective date.
2. **Maryland re-points cleanly; Saudi does not.** The federal layer (NFHL) and the federal obligation
   (lender flood determination) are national. The *California* half — the statutory disclosure form, the
   FHSZ class set, the CGS zone types — is state law and state mapping and has no Maryland equivalent in the
   same shape. Re-pointing to Maryland changes the peril set and deletes the statutory spine.
3. **Saudi/GCC is a different product, not a different config.** None of the four verified peril substrates
   exists there in published form, and the address-matching problem is materially different. Nothing in this
   §1 should be read as evidence that a Saudi build is close.

**Language — recorded as an out-of-scope finding.** Nothing in the verified California work surfaced an
audience that needs Arabic: the governing instrument, the maps, the agencies and the transaction are English.
**This app ships no Arabic surface, no RTL layout and no language switcher.** If a Saudi build is ever
commissioned, its language requirement is a decision for that build's own §1, not a hedge carried in this one.

### What the incumbents actually do — page-verified

Each of the following was read on 2026-08-18. This is what the pages say, not what was assumed before the
research.

| Product | What I read it to be | What it returns | Where it stops |
|---|---|---|---|
| **HazardHub** (Guidewire) | Property-risk data-as-a-service, sold to carriers. Its product page claims **"50+ Peril Risk Scores, 1 API Call"** and **"1,200+ individual risk factors"** across fire, weather, water, earth, man-made, property characteristics, replacement cost and permits. Its NAIC deck lists **"1000+ Geospatial Risk factors"** and — notably — a **shipped 2023 feature called "Match Provider & Match Type"**. | Scores and attributes per address, via API, with a sample report as a secondary artefact. | It **never states its scoring scale on the public page**, never states data vintage per attribute, and match type exists as a payload field rather than as a qualifier on the answer. Distances it publishes are **to things** (coast, hydrant, fault line, Superfund site) — never to the **edge of the zone that produced the verdict**. |
| **ZestyAI** | Property-level AI peril models: **Z-FIRE** (wildfire), **Z-FLOOD**, **Z-WIND**, **Z-SPARK** (non-weather fire). Z-FIRE is delivered through **Z-VIEW**, "a web-based application", plus batch/API, and is **"Regulatory-approved for use in rating and underwriting in every wildfire-prone state in the western U.S."** | A modelled property-level score, plus **"the top contributing risk factors for each score to support underwriting and appeals"** and "DOI-ready summaries, variable lists, and risk driver explanations". | It is explicitly a **model output**, not a reading of a published map. Two houses on a block score differently — which is the point — but the score's relationship to the *statutory* zone the property sits in is not stated. Not public; sold to carriers. |
| **Cape Analytics** (now **Moody's**) | Property intelligence from geospatial imagery and computer vision — roof condition and geometry, vegetation/tree overhang, exterior condition, pool, living area — at individual-property granularity. | Structure attributes, and wildfire/wind/hail risk derived from them. | It describes the **structure**, not the **zone**. Emphasis on bulk/portfolio delivery; no per-address published-map report. |
| **Moody's / RMS Location Intelligence** | Catastrophe-model hazard delivered per location via API, "real-time hazard insights … with no manual intervention", plus a **US Property Insights Map** where you "Submit a residential or small commercial address … and one of our specialists will send you a custom report". | **Average annual loss** and modelled metrics per location. | A **human-mediated custom report**, not a self-serve sheet, and its unit is modelled loss — a different kind of statement from a published zone class. The site's own disclaimer: content "is for informational purposes only and does not constitute legal, financial, compliance or other professional advice". |
| **Verisk FireLine** | The incumbent wildfire hazard score in underwriting: **0 (negligible) to 30 (extreme)**, across 13 western states, driven by fuel, slope and access. Verisk describes it as predicting **"the propensity of a structure in that location to burn in a wildfire"** — explicitly *not* when or where a fire will happen. | A number an insurer uses; increasingly the number a Californian is entitled to be told (see *The rules and obligations that decide this app*, below). | The homeowner cannot see it without asking the carrier, and the score does not tell them **which published boundary** put them where they are, or how far from it they sit. |
| **Climate X** | Institutional physical-risk analytics — "asset-level visibility", a "Global, Asset-level Wildfire Model, Resolved to 30m", "financial loss metrics at the portfolio and asset levels", horizons to 2050/2100. | Modelled financial loss under climate scenarios. | **No single-address consumer or underwriting report.** Different tense (futures) and different unit (loss). Not a competitor here. |
| **XDI** | Asset-level extreme-weather risk in 175+ countries, "traceable to the point of failure within individual assets", scenarios across RCP/SSP/NGFS, outputs aimed at TCFD/ISSB reporting. | Portfolio and asset failure/loss projections. | Same: forward-looking, institutional, no single-address report product. Not a competitor here. |
| **Jupiter Intelligence** | Asset-level multi-peril projections, "22k+ data values per location", "Now to 2100 (50+ year horizon)", "Scenarios in 5-year increments", financial translation to credit and loss. | Modelled projections per asset. | Same. Not a competitor here. |
| **Kalibrate**, **Buxton**, **FFIEC/CRA tooling** | Checked for completeness. Kalibrate is retail/network location intelligence — foot traffic, site selection, sales forecasting — with **no natural-hazard content at all**. Buxton's own domain now redirects to a marketing-audience product. FFIEC/CRA tooling is inclusion and coverage reporting. | — | **None of the three touches peril at an address.** They are the network- and inclusion-cluster benchmarks and are correctly irrelevant to this app. Recorded so the roster is not silently skipped. |

**Products the roster missed — and one of them is the real incumbent.**

| Product | What it is | Why it matters here |
|---|---|---|
| **The California Natural Hazard Disclosure (NHD) industry** — JCP-LGS / First American, Disclosure Source, and a long tail of regional preparers | A **statutory** per-address hazard report sold into essentially every California residential resale, typically **$47–$150**. I read a real 2024 JCP-LGS report end to end: **34 pages**, invoice, a locator map, the statutory disclosure statement, then a per-hazard chapter with a *Discussion*, a *Public Record* citation and a *Reporting Standard*. | **This is the artefact.** The internal record's "HazardHub/Cape-style report layout" is the wrong model for a published-mapping sheet: HazardHub is a score API and Cape is imagery. The NHD report is the studied convention for *"published mapping, at this address, per hazard, with its source"* — and it is the sheet an underwriter, an agent and a homeowner in California have all seen. §2 should be measured against it. |
| **Cal OES MyHazards** | The state's own free public address lookup: earthquake, flood, fire, tsunami. | It is the free floor this app must clear. And it **ducks the question**: "This web site is for general purpose use only", "Hazard Data is approximate", it "does not always allow accurate determination" of a property against a zone boundary, and it tells the user "Real estate disclosure information can be obtained from your local city or county government." |
| **CGS EQ Zapp**, the **CAL FIRE / OSFM FHSZ viewer**, **FEMA's NFHL viewer**, **ABAG Hazard Viewer**, a **UCLA per-building FHSZ map** | Free, public, per-address, **single-peril** viewers. | Assembling four public perils into one page is **table stakes, not novelty**. Anyone can already look up each one. The novelty has to be something none of them will say. |
| **First Street** (`riskfactor.com`) | The best-known free public multi-peril address score. **`riskfactor.com` now 302-redirects to `firststreet.org`**, whose landing page is gated behind a terms-of-use consent screen. | Worth stating as a market observation, carefully: the free consumer-facing address-level peril lookup appears to be **moving behind a gate**, not proliferating. I could not read the destination page, so this is an observation about the redirect, not a verified claim about their product line. |
| **PerilPulse** | Surfaces in search self-describing as a **"HazardHub Alternative"** property-hazard API. | Evidence the score-API layer is commoditising. Another reason not to compete there. |

**The recurring gap, stated once.** Every product above returns **a verdict or a score**. Not one of them
tells you **how close the property is to a different answer**. The commercial scores don't, because they are
models and the published boundary is not their unit. The free viewers don't, because they disclaim
determination entirely. And the statutory report doesn't — because, as the rules section below shows, the rule it follows
*deliberately throws that information away*.

### The rules and obligations that decide this app

This is the section that changes the design. Four instruments govern what a peril answer at a California
address means, and each one is specific about a thing the scaffold treated as a free choice.

**(a) California Civil Code §1103 — the Natural Hazard Disclosure Statement.** On transfer of California
residential real property the seller must deliver a statutory form. I read the statute and a real executed
report. The form's hazards, verbatim in substance, are:

1. **A SPECIAL FLOOD HAZARD AREA** (any type Zone "A" or "V") designated by FEMA
2. **AN AREA OF POTENTIAL FLOODING** shown on a dam-failure inundation map (Gov. Code §8589.5)
3. **A HIGH or VERY HIGH FIRE HAZARD SEVERITY ZONE** (Gov. Code §51178 / PRC §4201 et seq.) — sub-answered as
   *High FHSZ in a state responsibility area* · *Very High FHSZ in a state responsibility area* · *Very High
   FHSZ in a local responsibility area*
4. **A WILDLAND AREA THAT MAY CONTAIN SUBSTANTIAL FOREST FIRE RISKS AND HAZARDS** (PRC §4125)
5. **AN EARTHQUAKE FAULT ZONE** (PRC §2622)
6. **A SEISMIC HAZARD ZONE** (PRC §2696) — answered as *Yes (Landslide Zone)* · *Yes (Liquefaction Zone)* ·
   *No* · ***Map not yet released by state***

Four findings follow, and all four are binding on §2:

- **"Not mapped" is a first-class statutory answer, in two distinct flavours** — *"Do not know and
  information not available from local jurisdiction"* and *"Map not yet released by state"*. The scaffold's
  `NOT COVERED` row is not a nicety; it is the statutory shape, and it has **two** wordings that mean
  different things. The real 2024 report I read carried exactly this: it answered *IN* a mapped High/Very
  High FHSZ under AB38 **and simultaneously** flagged that Moderate/High/Very High zones in the **Local
  Responsibility Area** were **"not yet released by State Fire Marshal (SB63)"**.
- **The class is jurisdiction-qualified, not just severity-qualified.** "Very High" means something different
  in a state responsibility area and a local responsibility area, and the form makes you say which.
- **Ambiguity resolves *against* the property — by rule.** §1103.2 requires that where a fire, wildland,
  fault or seismic map "is not of sufficient accuracy or scale that a reasonable person can determine if the
  subject real property is included", the seller marks **"Yes"**. The commercial reporting standard I read
  says the same thing in operational terms: *"If the width of a hazard zone boundary is in question, 'IN'
  will be reported if that boundary impacts any portion of a property"*, and hazards whose boundaries are not
  delineated are *"deemed not suitable for parcel-specific hazard determinations."*
- **The unit is the parcel, not a point.** The report is *"based solely on the real Property referenced by
  the Property's Assessor's Parcel Number"*, and a boundary that touches **any portion** of the parcel
  produces an IN. The locator map is captioned *"provided for convenience only … not based on a field
  survey."*

And the statute's own caps disclaimer, which this app should carry almost verbatim: **"THE MAPS ON WHICH
THESE DISCLOSURES ARE BASED ESTIMATE WHERE NATURAL HAZARDS EXIST. THEY ARE NOT DEFINITIVE INDICATORS OF
WHETHER OR NOT A PROPERTY WILL BE AFFECTED BY A NATURAL DISASTER."** Civil Code §1103.8 adds that these
representations "do not constitute all of the seller's or agent's disclosure obligations", and §1103.4/§1103.7
place the liability on a third-party preparer selected in good faith — which is precisely why a
non-determinative app must never let itself be mistaken for one.

**(b) 42 U.S.C. §4104b — the Standard Flood Hazard Determination Form.** For a loan secured by improved real
estate, the lender's determination runs on a federal standard form that must record the flood-risk zone,
**the complete map and panel numbers**, the community identifier and participation status, and **the date of
the map used for the determination**. A previous determination may be relied on for **up to seven years**.
Two consequences: **vintage is a regulated field, not a footnote** — the sheet must print the panel and its
effective date because the regulated artefact does; and a determination in force today may lawfully rest on
a map up to seven years old, so "what does the map say *now*" is a genuinely different question from "what
does my file say".

**(c) FEMA Letters of Map Amendment.** A LOMA is the free federal process by which a property inadvertently
mapped inside a Special Flood Hazard Area is officially established as outside it, after which **the mandatory
purchase requirement does not apply** and the premium changes. It normally requires a surveyor or engineer to
produce an Elevation Certificate. **This is the downstream action that makes a margin number worth
printing**: "you are 38 m inside the boundary, on a street-interpolated match" is the difference between
paying flood insurance for the life of the loan and spending a few hundred dollars on a survey. Nothing in
the benchmark set points at it.

**(d) 10 CCR §2644.9 — California's wildfire risk score, mitigation and appeal rule.** Insurers writing in
California must account for named mitigation at community level (Fire Risk Reduction Community, Firewise USA
Site in Good Standing) and at property level (clearance in the 0–5 ft and 5–30 ft zones, Class-A fire-rated
roof, enclosed eaves, fire-resistant vents, and the rest of the hardening list). And critically, subsection
(h) requires the insurer to **give the applicant or policyholder their wildfire risk score in writing** on a
clock — within 15 days of a completed application, at least 45 days before renewal, at least 75 days before
non-renewal, within 30 days of a mitigation-completion request — while (i) requires written notice of the
**right to appeal** that score whenever it is provided, acknowledgement within **10 calendar days** and a
response within **30**; (j) makes a broker or agent forward an appeal within **5**.

That is the second decision this app serves, and it is a real, dated, statutory one: **an appeal needs
evidence, and the only evidence a homeowner or their agent can assemble is published mapping plus property
characteristics.** A one-page sheet that says which published zone the parcel is in, on which map of which
vintage, and how far the parcel sits from the boundary that decided it, is exactly the attachment an appeal
under §2644.9(i) wants. The category's regulatory context reinforces this: the Department of Insurance
completed its review of the first forward-looking wildfire catastrophe model on **24 July 2025** and is
reviewing others, so scores are becoming more model-driven and less inspectable at the same moment the law
gives consumers a right to contest them.

**(e) The map underneath moved, recently.** CAL FIRE / OSFM released the **2025 Local Responsibility Area
FHSZ maps in four phases between 10 February and 24 March 2025**, classifying LRA land as **moderate, high or
very high** — where previously LRA mapping designated only Very High. Local governments must **adopt them by
ordinance within 120 days** and **may not decrease** a severity level set by the State Fire Marshal. So in
California the fire answer for a given address changed *within the last 18 months*, the class set itself
widened, and adoption is staggered by jurisdiction. Any sheet that prints a fire class without printing which
map release and which jurisdiction's adoption it reflects is asserting something it cannot support.

### The peril set California actually publishes — this corrects the scaffold

The scaffold assumed **flood · wildfire · wind · quake**. Against the verified California substrate that is
one peril too many and two perils too few.

| Peril as scaffolded | What California actually publishes | Verdict |
|---|---|---|
| Flood | FEMA NFHL — Special Flood Hazard Area (Zone A/V), plus **Zone X shaded** (between the 1 %-annual-chance and 0.2 %-annual-chance flood) and Zone X unshaded. Panel-based, with an effective date. | **Keep.** The class set is richer than "in/out" and the 0.2 % band is itself a "close to a different answer" statement. |
| Wildfire | CAL FIRE / OSFM FHSZ, split **SRA** and **LRA**, classes moderate/high/very high, 2025 LRA release, adopted locally by ordinance. | **Keep**, but it is **two** questions (SRA and LRA) with different class sets and different adoption states — plus the separate statutory **wildland area (PRC §4125)** answer. |
| Quake | **Two distinct instruments**, not one band: CGS **Alquist-Priolo Earthquake Fault Zones** (PRC §2622 — bands averaging about a quarter-mile wide, roughly 660 ft either side of a mapped trace) and CGS **Seismic Hazard Zones** (PRC §2696 — *landslide* and *liquefaction*, and in much of the state **not yet mapped at all**). | **Split into two rows.** "A ground-motion band with a return period" is not what California publishes, and pretending otherwise would invent a number. |
| **Wind** | **Nothing zonal.** There is no California statutory wind hazard and no published wind *zone* to be inside or outside. The nearest thing is **ASCE 7 design wind speed** (3-second gust at 33 ft, Exposure C, by risk category) from the **ASCE Hazard Tool — which requires an API key**. | **Drop it, or demote it explicitly.** A keyed third-party call also fails this category's on-prem/no-keyed-call posture. Wind cannot carry this app's signature number because **it has no boundary to be near**. §4 decides; §1's recommendation is to replace it with **dam-failure inundation (Gov. Code §8589.5)**, which *is* statutory, *is* a polygon, and *is* one of the six. |
| — (missing) | **Dam inundation** and the **wildland area / PRC §4125** answer are both on the statutory form and both absent from the scaffold. | **Add.** |

**Consequence for §2:** the grid is not four panes of equal kind. It is a **statutory row set** — flood · dam
inundation · FHSZ (SRA) · FHSZ (LRA) · wildland area · fault zone · seismic hazard zone — of which several
are polygons with a computable margin and at least one (wildland area) is a jurisdictional status. The insets
grid still holds; the count and the labelling change, and **§2 is drawn against this real row set** — eight
panes, not the assumed four — rather than against the scaffold's peril quartet.

### The number that would be NEW

> **The margin: how much separation there is between this parcel and the boundary that decided its class —
> per peril, on a stated map of a stated vintage, with the match quality that produced the geometry printed
> beside it.**

Why it is genuinely new, on the evidence above rather than on assertion:

- **The statutory instrument suppresses it by design.** The governing convention is a parcel-intersect that
  resolves ambiguity to **IN**. A parcel one metre inside and a parcel four kilometres inside produce the
  identical statutory answer, and the reporting standard explicitly says so. The margin is not merely absent
  from the NHD report — it is the exact quantity the rule discards in order to be safe.
- **The commercial scores cannot express it**, because their unit is a modelled propensity or a modelled
  loss, not a published boundary. FireLine's 0–30 and Z-FIRE's property-level score have no "distance to the
  edge of the zone", because the zone is not what they are computing.
- **The free public viewers refuse it.** Cal OES MyHazards says in terms that it "does not always allow
  accurate determination" against a boundary and refers the user elsewhere.
- **There is a real action on the other end of it** — a LOMA for flood, an appeal under §2644.9(i) for fire —
  which is what separates a novel number from a decorative one.

**What makes the margin honest, and these are conditions, not decoration:**

1. **It is computed on the parcel where a parcel is available, and on the point only when one is not** — and
   the sheet says which. The professional convention is parcel-based; a point-based margin that contradicts a
   parcel-based verdict would be worse than useless.
2. **It is a geodesic or projected distance, never a degree-space one.**
3. **It is stated with the match quality that produced the geometry.** *"Zone A, boundary 38 m away,
   street-interpolated match"* and *"Zone A, boundary 1.4 km away, parcel polygon"* are different statements
   and must not look alike.
4. **It never contradicts the published answer.** The margin qualifies the verdict's *confidence*; it never
   overturns the verdict. If the parcel is IN, the sheet says IN — and then says by how much.
5. **Where the map is absent, there is no margin at all** — an unmapped peril has no boundary, and the row
   says *not mapped*, in the statutory wording, with no number.
6. **Perils are never averaged into a grade.** Fire severity, a flood zone, a fault band and a liquefaction
   zone are four different kinds of statement; the four-pane grid enforces structurally what the rule states.

**A second candidate, recorded but not promoted.** *Would this address have answered differently on the
previous map?* — the 2025 LRA FHSZ release makes this concrete and dated. It is a strong idea and it belongs
to the vintage row, but it is a second protagonist and §2 should carry at most one. Keep it as an optional
line on the fire rows, not as the headline.

### The trap that decides this app

**Where the pin lands decides the answer, and the free geocoder lands it in the wrong place for this job.**
The US Census Bureau geocoder — the obvious keyless, no-terms, inside-the-perimeter choice — returns a match
type of **Exact / Non_Exact** together with a **TIGER line id** and a **side** indicator, because its
coordinates are **interpolated along address ranges on a street centreline**. That is a *street* position, not
a rooftop and not a parcel. Near a boundary, a street-interpolated point can sit on the opposite side of the
line from the building it names, and it will do so silently.

So the design has a hard dependency chain, and §4 must resolve it before §2 is finalised:

- **A geocoder that returns no precision or match-type field cannot back this app.** Either find one that
  does, or drop the confidence claim entirely.
- **Precision alone is not enough — the app needs the parcel** to follow the governing convention. California
  has no single authoritative free statewide parcel layer; there is a statewide compilation from county
  assessor data (the Information Center for the Environment / Strategic Growth Council collection, and a DWR
  assessor-parcel service), and the state's own guidance is that the county assessor is the authority. **§4
  must establish parcel availability and currency for the target counties**, and the app must degrade
  visibly — and say so — where a parcel is not available.
- **Absence of a polygon means *not mapped*, never *no risk*** — and in California that is not an edge case:
  CGS seismic hazard zone mapping is genuinely incomplete, and the statutory form has a dedicated answer for
  it.
- **Adoption state matters for fire.** A 2025 LRA map exists statewide; whether a given jurisdiction has
  adopted it by ordinance does not. §4 must decide what the sheet prints when the map is published but not
  yet locally adopted.

### Personas and their questions

- **Underwriter / originator** — *what does the published mapping say about this address, on which map, and
  how confident should I be in the match?* Buys the sheet; needs the vintage and the panel because a
  regulated form will demand them.
- **Producer / agent, and the homeowner behind them** — *I have been given a score and a right to appeal it.
  What published mapping actually applies to my parcel, and how close am I to a different answer?* This is
  the §2644.9(i) persona and it is the one the free viewers abandon.
- **Disclosure preparer / reviewer** — *which map, which vintage, which point, and on what basis was the
  ambiguity resolved?* Reads the provenance strip before anything else.

None of the three wants a grade. All three want a row set with sources.

### What the app owns, and what it must never become

**It owns:** one address; a **statutory row set**, not a scored composite; a **margin** per mapped peril; a
**match-quality qualifier** carried into every number and every export; **vintage and panel** printed as
regulated fields; a **not-mapped** state with the statute's own two wordings; and a one-page export that
carries all of it plus attribution and the disclaimer.

**It must never become:** a determination, a score, a grade, a portfolio, or a model. The moment it averages
its rows, it has produced a score — and it would then be a worse version of four products that are better
funded, regulator-reviewed and, in Z-FIRE's case, approved for rating. The app's whole defensibility is that
it says only what a published map says, and then says one true thing about that map that nobody else prints.

**It has no proprietary data lane at all** — no synthetic register, no invented portfolio, no seeded
telemetry. One address the user types, over real published mapping. That makes it the most demonstrable app
in this category and the only one whose every number is checkable by the person reading it.

### What was read — 2026-08-18

*Sources for this section only. §8 has not yet been reconciled with this list.*

**The governing instruments**
- California Civil Code §1103.2 — the statutory Natural Hazard Disclosure Statement, its six hazards, its
  answer set and the map-accuracy rule: `leginfo.legislature.ca.gov` (Civ. Code §1103.2), cross-read against
  `law.justia.com` and `codes.findlaw.com`.
- **A real executed NHD report** — JCP-LGS / First American Real Estate Disclosures Corporation, report
  #3267616, 26 January 2024, 3320 Springs St, Nice, Lake County CA, APN 032-052-480-000, 34 pages, $47.00.
  Read in full. Source of the verbatim statutory statement, the *"IN will be reported if that boundary
  impacts any portion of a property"* reporting standard, the APN-basis clause, the *"not based on a field
  survey"* map caption, and the live *"Moderate, High or Very High fire zones in Local Responsibility Area
  not yet released by State Fire Marshal (SB63)"* row.
- 42 U.S.C. §4104b — Standard Flood Hazard Determination Form; required contents including map and panel
  numbers and *"the date of the map used for the determination"*; the seven-year reliance rule:
  `uscode.house.gov`, `govinfo.gov`, `law.justia.com`.
- 10 CCR §2644.9 — mitigation factors, wildfire risk-score disclosure clocks (subsection (h)), right-to-appeal
  notice and the 10/30-day appeal timeline (subsection (i)), broker forwarding in 5 days (subsection (j)):
  Cornell LII, `law.cornell.edu/regulations/california/10-CCR-2644.9`.
- FEMA — Letter of Map Amendment: `fema.gov/about/glossary/letter-map-amendment-loma` and
  `fema.gov/flood-maps/change-your-flood-zone`.
- CAL FIRE / OSFM — the 2025 Local Responsibility Area FHSZ release (phases 10 Feb, 24 Feb, 10 Mar, 24 Mar
  2025), the moderate/high/very-high class set, the 120-day adoption-by-ordinance duty and the no-decrease
  rule. The OSFM page itself returned **HTTP 403** to automated fetch; read instead via the California
  Wildfire & Forest Resilience Task Force and multiple local-jurisdiction adoption notices. **§4 should
  re-read the OSFM page directly before any class list is asserted.**
- California Department of Insurance — completion of the review of the first forward-looking wildfire
  catastrophe model, 24 July 2025, and the Sustainable Insurance Strategy: `insurance.ca.gov` press release
  052-2025.

**The incumbents**
- Guidewire / HazardHub product page (`guidewire.com/products/analytics/hazardhub-risk-data`) and the
  HazardHub introduction deck filed with the NAIC (`content.naic.org`), read in full.
- ZestyAI — Z-FIRE product page (`zesty.ai/products/wildfire`).
- Cape Analytics (`capeanalytics.com`), now carrying Moody's branding.
- Moody's / RMS Location Intelligence and the US Property Insights Map (`moodys.com`).
- Verisk FireLine — the 0–30 scale, 13 western states and the *"propensity … to burn"* framing. The Verisk
  product page returned only its title to automated fetch; the substance is from Verisk's own 2025 Wildfire
  Risk Report and secondary sources. **Treat the scale as high-confidence and the detail as second-hand
  until §4 re-reads it.**
- Climate X (`climate-x.com`), XDI (`xdi.systems`), Jupiter Intelligence (`jupiterintel.com`) — checked and
  found to be institutional, forward-looking and portfolio/asset-level, with no single-address report.
- Kalibrate (`kalibrate.com`) — retail/network location intelligence, no hazard content. Buxton
  (`buxtonco.com`) — the domain now 301-redirects to `audiense.com`. Both out of scope for this app.

**The free public floor**
- Cal OES MyHazards (`myhazards.caloes.ca.gov`) — four hazards by address, and its own disclaimers.
- CGS EQ Zapp (`conservation.ca.gov/cgs/geohazards/eq-zapp`), the OSFM FHSZ viewer, FEMA's NFHL viewer and
  public map service (`hazards.fema.gov/arcgis/rest/services/public/NFHL/MapServer`), ABAG's Hazard Viewer,
  and a UCLA per-building FHSZ map — all single- or few-peril, all free.
- First Street — `riskfactor.com` now 302-redirects to `firststreet.org`, whose landing page is gated behind
  a consent screen that automated fetch could not pass. **Recorded as an observation about the redirect
  only.**
- PerilPulse (`perilpulse.com`) — self-described "HazardHub Alternative" property-hazard API.

**The dependency chain**
- US Census Bureau Geocoding Services API — `Exact`/`Non_Exact` match type, TIGER line id and side, and
  coordinates *interpolated* along TIGER address ranges: `geocoding.geo.census.gov` and the Census Geocoder
  user guide.
- California parcel availability — the statewide compilation assembled by the Information Center for the
  Environment under Strategic Growth Council funding (published via several California ArcGIS hubs) and a
  DWR assessor-parcel map service; against the state's own advice that the county assessor is the authority.
- ASCE Hazard Tool (`ascehazardtool.org` and its API documentation) — ASCE 7-22 design wind speed as
  3-second gust at 33 ft, Exposure C, by risk category; **API key required**.

**Read with a caveat.** Four sources resisted automated reading and are flagged above: the OSFM FHSZ page
(403), the Verisk FireLine page (title only), the First Street landing page (consent gate) and a consumer
advocacy article on wildfire scores (403). Nothing load-bearing in this section rests on any of them alone.

### 1.1 Sibling boundaries — standalone prose, no cross-references

*Written so that a builder holding only this file can obey it. Each entry names a device another app in the
programme owns, describes it fully enough to be recognised, and states what it forbids here. Nothing below
requires opening another recipe.*

**This app's own device, stated first so it is not taken elsewhere.** A **single searched address**, a
**shared pin across per-peril panes**, and a **margin readout — the distance from the parcel or point to the
nearest boundary of a different class — printed beside each published class and its map vintage.** No other
app in the programme performs an address search, and no other app prints a margin.

**1 · The operations dashboard for a branch and ATM estate** owns a **full-width operational KPI command
board**, an **SLA countdown clock**, a **dispatch window**, header selectors that filter every page at once,
and a day-replay of device status. *Forbidden here:* no operational console framing, no urgency or countdown
clock, no dispatch or work-assignment surface, no "as at HH:MM, refreshed" live-status posture. This app is a
calm public register; nothing on it is time-critical.

**2 · The collateral and portfolio risk map** owns a **rail of brushable charts beside a hero map**, with
filters that **stack into a visible chip row** carrying a per-chip `×` and a Clear-all, and a portfolio
headline of **value inside a published hazard zone versus value where no map speaks**. *Forbidden here:* no
chip-row cross-filter, no brushable chart rail, no portfolio or aggregate value of any kind. That app has no
address search; this app has no portfolio. The boundary is population versus individual, and it is absolute
in both directions.

**3 · The concentration and exposure analyzer** owns **rank numerals and limit-utilisation bars**, with
breaches pinned to the top of a ranked list. *Forbidden here:* no ranking, no utilisation bar, no league
table, no ordering of anything by severity. Perils on this sheet are listed in a **statutory order**, never a
scored one — ordering them by severity is the first step towards the grade this app must not produce.

**4 · The climate-risk regulatory reporting app** owns a **scrolling narrative with a pinned map stage** and a
**sticky completeness counter** that tallies which framework line items are evidenced. *Forbidden here:* no
scroll-driven narrative, no completeness or coverage counter, no framework line-item spine. This app's spine
is the statutory hazard row set, and it is complete or not per row — there is no percentage.

**5 · The financial inclusion and coverage app** owns the **definition-in-force card**: a control that
switches between competing definitions of a standard and shows both readings side by side, naming the
definition that produced each number. *Forbidden here, and this is the sharpest boundary in the set.* **This
app offers no alternative definitions.** It reports what is published, under the convention the law
prescribes, and where that convention resolves ambiguity against the property it says so as a stated rule —
never as a switch the user can flip. Offering the reader a choice of hazard definition would convert a
disclosure into an argument, which is the one thing this app cannot survive being.

**6 · The fraud and AML geo-dashboard** owns a **table-protagonist alert queue** with bidirectional
row-to-map selection, a **sketch-to-scope** gesture, and a **rate card that replaces a count**. *Forbidden
here:* no queue, no work list, no table of addresses as items to be processed, no rate-versus-count device.
This app handles exactly one address at a time and holds nothing between sessions.

**7 · The asset-level exposure scoring app** owns the **return-period stepper as a primary header control**,
a **band-change counter** naming assets whose classification moved, and a **score decomposition card**
attributing a composite to its contributing perils and layers. *Forbidden here:* no return-period control, no
severity stepper, no composite score, and no decomposition of a grade — because there is no grade to
decompose. California's fire and seismic zone products do not publish return periods at all, so a stepper
here would be inventing an axis the data does not have.

**8 · The climate scenario explorer** owns the **swipe divider between two pathways**, a **horizon stepper**,
and a **divergence readout** naming the first horizon at which two pathways stop agreeing. *Forbidden here:*
no swipe divider, no horizon or time axis, no scenario or projection of any kind. This app reports the map
**published today**. It has no future tense. The only date it prints is a map's effective date.

**9 · The resilience disclosure pack** owns the **accumulating tray**: an evidence basket into which figures
are added, counted against the claims they support, with unsupported claims flagged before export.
*Forbidden here:* no tray, no basket, no add-to-report accumulation, no multi-item collection. The export is
**one sheet for one address, assembled and gone.**

**10 · The ATM cash and service routing app** owns a **dominant bottom time bar stepping a replenishment
calendar**, a **cost-per-delivered-unit card**, and **numbered stops joined by straight connectors**.
*Forbidden here:* no time bar, no cost or economics card, no connector-and-stop drawing. The only line this
app ever draws is the **single dashed measure from the parcel to the nearest differing boundary**, and it is
a measurement, not a path.

**Two devices owned outside this programme's financial-services set, named so they are not reinvented.** A
**cross-tab gap matrix used as the app's primary navigation** — a grid of categories against areas, clicked
to drive the map — belongs to a telecommunications app and is forbidden here: the inset grid is a *set of
synchronised views of one location*, never a navigable matrix. And a **weight-sensitivity device — a slate of
adjustable weights with a meter showing which candidate flips first** — belongs to a real-estate site-selection
app and is forbidden here: this app has no weights, because it computes no composite.

**The one shared discipline, owned by nobody.** Every app in this programme reports **straight-line distance,
never driven distance**, and labels it as such on screen and in every export. That is a programme-wide rule
rather than a device, and this app obeys it: the margin is a **geodesic straight-line separation**, labelled
*"straight-line distance to the nearest mapped boundary of a different class — not a survey."*

## 2. UI design spec

**Template: `insets-grid`.** The silhouette is a main locator map plus a grid of small synchronised inset
panes, **one per statutory hazard row**, sharing one pin, one address and one filter. A builder holding only
this file never needs to look that id up: the skeleton is written out in full in §2.2, and every constraint
the template carries is restated here in this recipe's own words.

Everything below is written against the measured §4. Three things changed because of it, and each is named
where it bites: the **entry point is the assessor parcel frame, not a geocoder** (§2.3) · **wind is gone and
dam-failure inundation replaces it** (§2.1) · and **the margin is three states, not one number** (§2.5).

### 2.1 The row set — statutory, not thematic

The panes are not four perils chosen for balance. They are the **hazard rows of the California Natural
Hazard Disclosure Statement (Civil Code §1103.2)**, mapped onto what California actually publishes and what
§4 could actually reach. Eight rows, in the statute's own order — never re-ordered by severity, because
ordering by severity is the first step towards the composite grade this app must not produce.

| # | Statutory row | What answers it | Pane |
|---|---|---|---|
| 1 | A **special flood hazard area** (any Zone A or V) designated by FEMA | Cal OES `FEMA_Flood_Hazard_Areas` `/3` — `FLD_ZONE` + `SFHA_TF` + `ZONE_SUBTY` | map |
| 2 | An **area of potential flooding** shown on a dam-failure inundation map (Gov. Code §8589.5) | DSOD approved inundation boundaries — `DamName` + `Scenario` + `LoadingScn` | map |
| 3a | A **high or very high fire hazard severity zone** — **state responsibility area** | CAL FIRE `FHSZSRA_23_3`, map dated 2023-09-29 | map |
| 3b | A **high or very high fire hazard severity zone** — **local responsibility area** | CAL FIRE `FHSALRA25_v1_All`, map dated 2025-03-24 | map |
| 4 | A **wildland area that may contain substantial forest fire risks and hazards** (PRC §4125) | CAL FIRE `State_Responsibility_Area` (`SRA26_1`, as of 2026-04-01) — SRA · LRA · FRA | map |
| 5 | An **earthquake fault zone** (PRC §2622) | CGS Alquist-Priolo `Fault_Lines` `/4` | map |
| 6a | A **seismic hazard zone** — **liquefaction** (PRC §2696) | CGS `Liquefaction` `/0`, with `/4` *Unevaluated Areas* as the third state | map |
| 6b | A **seismic hazard zone** — **earthquake-induced landslide** (PRC §2696) | **Nothing. Not published as a standalone layer** (T29) | **empty card with its citation** |

**Wind is not on this sheet, and that is a finding rather than an omission.** The scaffold assumed
flood · wildfire · wind · quake. §4 (T15) establishes that California publishes **no wind hazard zone at
all**: the ASCE Hazard Tool's API answers a keyless request with its own single-page-app shell rather than
data, the ATC alternative is unreachable, and the only wind lane that exists — a national multi-peril
index's *strong wind* rating — is **`Very Low` on 8,391 of 9,106 California tracts, with nothing above
`Relatively Moderate`, on tract geometry with no hazard boundary of any kind**. A peril with no boundary
cannot carry this app's signature number, and a keyed third-party call is barred by the on-prem boundary
anyway. Its slot goes to **dam-failure inundation**, which is statutory, is a polygon, and is one of the six
rows the form actually asks about.

**Row 6b renders empty.** The Seismic Hazards Mapping Act creates *two* Zones of Required Investigation —
liquefaction **and** earthquake-induced landslide — and California's open catalogue publishes the first and
the 38-polygon *intersection* of the two, but **not the landslide zone on its own** (T29). The pane is
present, empty, and carries the citation and the words *no published layer — this row cannot be answered
from open California data*. It is never filled with a susceptibility model or a landslide inventory, which
are different objects, and it is never quietly dropped: an absent pane in a grid of eight reads as a peril
that does not exist.

### 2.2 The `insets-grid` skeleton, inlined

**The silhouette, in one line.** A hero locator map, a rail of small synchronised inset panes — one per row,
never fewer — a sheet panel that assembles the rows into the document, and one shared pin. Inset panes are
*synchronised views of one location*, never a navigable matrix of categories; the grid is read, not clicked
through. What makes this template right for a disclosure is structural rather than decorative: **eight panes
cannot be averaged into one grade.** The integrity guarantee is the layout.

```
+ HEADER  Property Peril Report - published mapping at one address   [theme] [share] [sheet PDF] +
+------------------------------+--------------------------------------------------------------+
| THE SHEET (panel, dock left, | HERO LOCATOR                                                 |
|  420px opening, 320-640)     |  +---------------------------------------------------------+ |
| +--------------------------+ |  | the parcel, outlined heavy - every hazard polygon that   | |
| | ADDRESS                  | |  | touches it - the dashed margin line to the nearest       | |
| | [ 3320 Springs St, Nice ]| |  | differing boundary - everything else dimmed.             | |
| |             [ Look up ]  | |  | DRAG THE PIN to move the answer.                        | |
| +--------------------------+ |  |                        +--- legend (this parcel's -----+ | |
| +--------------------------+ |  |                        |    classes only)             | | |
| | BASIS                    | |  |                        +------------------------------+ | |
| | (o) PARCEL               | |  +----------------------------------------- status bar ---+ |
| |     APN 032-052-480-000  | +--------------------------------------------------------------+
| |     assessor polygon     | | THE EIGHT PANES (grid, 4 columns x 2 rows - one per row)     |
| |     1,291 m2 / 155 m     | | +-----------+-----------+-----------+-----------+            |
| +--------------------------+ | | 1 FLOOD   | 2 DAM     | 3a FIRE   | 3b FIRE   | each pane: |
| +--------------------------+ | |           |           |    SRA    |    LRA    |  - heading |
| | THE STATUTORY ROWS       | | |  [ map ]  |  [ map ]  |  [ map ]  |  [ map ]  |  - map     |
| | 1 FLOOD (SFHA)           | | |  legend   |  legend   |  legend   |  legend   |  - legend  |
| |   no published polygon   | | | [ show >] | [ show >] | [ show >] | [ show >] |  - [show >]|
| |   nearest 0.2% band      | | +-----------+-----------+-----------+-----------+            |
| |   267 m - parcel basis   | | | 4 WILD-   | 5 FAULT   | 6a LIQUE- | 6b LAND-  | the CLASS, |
| |   map: no date published | | |   LAND    |           |   FACTION |   SLIDE   | the MARGIN |
| | 2 DAM INUNDATION  ...    | | |  [ map ]  |  [ map ]  |  [ map ]  |  (X) NO   | and the    |
| | 3a FIRE - SRA            | | |  legend   |  legend   |  legend   |  PUBLISHED| VINTAGE    |
| |   Very High - 2,077 m    | | | [ show >] | [ show >] | [ show >] |   LAYER   | live in    |
| | 3b FIRE - LRA     ...    | | +-----------+-----------+-----------+-----------+ the sheet  |
| | 4 WILDLAND AREA   ...    | |                                                  rows (G7)  |
| | 5 FAULT ZONE      ...    | +--------------------------------------------------------------+
| | 6a LIQUEFACTION   ...    | | NOTICE BAR (persistent, never the status line)               |
| | 6b LANDSLIDE (X) no layer| | Published mapping only. Not an insurance determination, a     |
| +--------------------------+ | flood-zone determination for lending, a valuation, a survey,  |
| +--------------------------+ | or advice. Straight-line distances - not a survey.            |
| | VINTAGES, per row        | | No address is retained.                                      |
| +--------------------------+ |                                                              |
+------------------------------+--------------------------------------------------------------+
```

**Phone.** The body `row` collapses to a `column`: the sheet panel docks `top` and becomes the first screen,
the hero follows, and the eight panes fall to a **2-column** grid. The sheet is the product, so on a narrow
screen it is what a reader lands on. Nothing is hidden behind a tab — a hidden statutory row is a row a
reader will assume was answered *no*.

**Six template rules this app obeys, restated as rules rather than as a reference:**

1. **One pin, one address, one filter.** Every pane draws the same parcel and the same viewpoint offset;
   there is no per-pane search and no per-pane extent.
2. **Panes are synchronised views, never navigation.** Clicking a pane does not change the population; it
   only brings that row to the locator.
3. **One legend per pane, scoped to that pane's own classes.** There is no shared legend across perils,
   because the perils are not commensurable.
4. **A pane never disappears.** A row with no data renders empty and says why.
5. **Nothing on the grid is summed, averaged, ranked or scored.** The grid holds eight independent
   statements.
6. **The sheet panel is the document.** What the panel shows and what the PDF prints are the same rows in
   the same order, assembled from the same records.

### 2.3 The signature loop — and why the entry point changed

**The loop.** Type an address → the app resolves it **against California's assessor parcel frame** → the
parcel polygon becomes the unit of analysis → all eight panes and all eight rows recompute at once → the
sheet assembles → one page exports. Second gesture: **drag the pin**, because a geocode is a guess and the
person reading the sheet often knows better; every number recomputes from the pin's actual position and the
basis line changes to say so.

**Why the parcel frame and not a geocoder — this is the design's load-bearing finding.** The scaffold made
a geocoder the entry point and match quality the confidence signal. §4 kills both:

- The obvious keyless geocoder's **JSON endpoint returns no match-type field at all** (T1). The qualifier
  exists, but only on the batch endpoint, for the identical address and the identical coordinates.
- **94.9 % of matched addresses land outside their own parcel** — 1,067 of 1,124 measured, median 7.3 m,
  p99 170.2 m, max 232.4 m (T6). These are street-centreline interpolations, not rooftops.
- **Match quality is not a proxy for verdict confidence.** On the same 1,124 addresses the flood verdict
  differed between the street point and the parcel **75 times (6.7 %)** — and **all 21 of the dangerous
  cases, where the point said *not in a special flood hazard area* and the parcel said it was, carried the
  geocoder's best qualifier, `Exact`** (T7).

So the confidence claim cannot rest on the geocoder, and the statutory convention does not want it to: the
governing rule is a **parcel intersect** — a boundary touching *any portion* of the property produces an
IN — and the report is *"based solely on the real Property referenced by the Property's Assessor's Parcel
Number"*. California publishes a statewide assessor parcel compilation with **13,132,910 polygons** carrying
`TAXAPN`, `SITE_ADDR`, `SITE_CITY` and `SITE_ZIP` (T9–T14). That layer is **both the address frame and the
geometry**, and it answers the question in the unit the law uses.

**The geocoder is therefore demoted to a fallback**, and the fallback is visible. Three bases, and the sheet
always says which one produced every number on it:

| Basis | When | What the sheet says | What it costs |
|---|---|---|---|
| **Parcel** | the address matches the assessor frame | *"parcel basis · APN 032-052-480-000 · 1,291 m²"* | nothing — this is the statutory unit |
| **Point (street-interpolated)** | no parcel match; the batch geocoder returned `Match` | *"point basis · street-interpolated · this is not a parcel reading"* and **every margin is greyed and captioned** | the verdict may differ from the parcel's, 6.7 % of the time, in both directions |
| **Unresolved** | `No_Match` — measured at **76 of 1,200 (6.3 %)** on addresses drawn from the assessor's own frame (T5) | *"this address could not be resolved. No row below is answered."* — and **no row is answered** | the honest state; the app refuses rather than guessing |

**A point-basis reading never quietly becomes a parcel reading.** The two are different documents and the
sheet, the panes and the PDF all carry the basis in the same words.

### 2.4 The boundaries — this app's own rules, in its own words

These are hard constraints on every screen below, not aspirations.

**The category's boundaries, worded for this app.**

1. **An analytics layer, never a system of record.** This app reports what published maps say. It is not a
   determination, and nothing it prints is authoritative over the agency that published the map.
2. **Distance, never drive-time.** Every distance on this sheet is a **geodesic straight-line separation**,
   labelled *"straight-line distance to the nearest mapped boundary of a different class — not a survey"*
   on screen and in every export. No routing engine is named, so no drive-time claim may appear anywhere.
   The only line this app ever draws is the dashed margin, and it is a measurement, not a path.
3. **Near-real-time by refresh, never streaming.** These maps change on a publication cycle measured in
   years. `refreshIntervalSeconds` is declared at 86 400 s on every hazard layer, and no screen claims a
   live feed.
4. **No per-feature write path.** The app is read-only end to end. No editing backend is named, so nothing
   is editable and no propose-and-approve surface exists.
5. **Team-level views, not per-user row entitlements.** Access comes from the perimeter and SSO. There is
   no per-user filtering, and none is implied on screen.
6. **On-prem behind the customer's perimeter — no keyed provider, no external call the app cannot make
   from inside a bank's network.** This rules the ASCE wind API out twice over (§2.1), and it is why §4
   records a bulk path, or its absence, for every layer bound here.
7. **Synthetic data is seeded and labelled on screen.** This app has **none** — see below.

**This app's own boundaries.**

8. **It is the outward-facing member of the family.** Light, calm, a public register — not an operations
   console. Nothing on it is time-critical; there is no countdown, no SLA chip, no refresh clock, no
   dispatch, no queue and no work list.
9. **Perils are never averaged into a grade.** No composite, no score, no rank, no utilisation bar, no
   ordering by severity. The eight-pane grid enforces this structurally, and the sheet lists the rows in
   the statute's order.
10. **Not mapped is never *no risk*.** Three states, always distinct in the data, on the map, in the legend,
    in the sheet and in the PDF: *in a mapped zone* · *analysed and outside it* · *no published map here*.
    The third state is never coloured as danger and never coloured as safety.
11. **No portfolio, no aggregate, no second address.** One address at a time. Nothing accumulates between
    lookups and nothing is stored between sessions.
12. **No alternative definitions.** The app reports what is published, under the convention the law
    prescribes, and where that convention resolves ambiguity *against* the property it says so as a stated
    rule — never as a switch the reader can flip. Offering a choice of hazard definition would convert a
    disclosure into an argument.
13. **No future tense.** No scenario, no pathway, no horizon, no projection, no return-period control. The
    only date on the sheet is a map's own effective date. California's fire and seismic zone products
    publish no return period at all, so a severity stepper would be inventing an axis the data lacks.
14. **No address is retained.** Not in local storage, not in a log, not in the URL beyond the session's own
    deep link, and not in any telemetry. If a deployment wants logging, that is a separate decision with
    its own privacy notice.
15. **English only.** The app ships one language. The governing instrument, the maps, the agencies and the
    transaction are English; nothing in the verified work surfaced an audience that needs a second
    language. Text direction is LTR throughout, and every label, alias, KPI caption, chip, export header
    and PDF string is English. There is no language switcher and no bilingual field alias.

**Nine devices owned by sibling products in this programme, and forbidden here.** Each is described fully
enough to be recognised without opening anything else.

- A **full-width operational KPI command board** with an **SLA countdown clock**, a **dispatch window** and
  a day-replay of device status — the branch-and-ATM operations product. Nothing here is operational.
- A **rail of brushable charts beside a hero map**, with filters stacking into a **chip row** carrying a
  per-chip `×` and a Clear-all, over a portfolio headline. That app has no address search; this one has no
  portfolio, and the boundary is absolute in both directions.
- **Rank numerals and limit-utilisation bars**, with breaches pinned to the top of a ranked list — the
  concentration product. This app ranks nothing.
- A **scroll-driven narrative with a pinned map stage** and a **sticky completeness counter** tallying
  framework line items — the regulatory-reporting product. This app's spine is the statutory row set, and a
  row is answered or it is not; there is no percentage.
- The **definition-in-force card**, a control switching between competing definitions of a standard and
  showing both readings side by side. **This is the sharpest boundary in the set** — see rule 12.
- A **table-protagonist alert queue** with bidirectional row-to-map selection, a **sketch-to-scope**
  gesture and a **rate card replacing a count** — the fraud product. One address, no queue.
- A **return-period stepper as a primary header control**, a **band-change counter** and a **score
  decomposition card** — the asset-scoring product. No grade here to decompose.
- The **swipe divider between two pathways**, a **horizon stepper** and a **divergence readout** — the
  scenario product. This app has no future tense.
- The **accumulating evidence tray** counting figures against claims before export — the board-pack
  product. The export here is **one sheet for one address, assembled and gone**.

**Two devices owned outside this sector.** A **cross-tab gap matrix used as the app's primary navigation**
belongs to a telecommunications product and is forbidden: the inset grid is a set of synchronised views of
one location, never a navigable matrix. A **weight-sensitivity slate with a meter showing which candidate
flips first** belongs to a real-estate site-selection product and is forbidden: this app has no weights,
because it computes no composite.

**This app's own device, so it is not taken elsewhere.** A **single searched address resolved to an assessor
parcel**, a **shared pin across per-row panes**, and a **margin readout** — the separation between the
parcel and the nearest boundary of a different class — printed beside each published class, its basis and
its map vintage. No other app in the programme performs an address search, and no other app prints a margin.

**No proprietary data lane at all.** No synthetic register, no invented portfolio, no seeded telemetry, no
generated anything. One address the reader types, over real published mapping, with every number traceable
to a public service and an effective date. That makes this the most demonstrable app in the category and
the only one whose figures the person reading them can check.
### 2.5 The number that is new — the margin, and it is three states

> **The margin: how much separation there is between this parcel and the boundary that decided its class —
> per statutory row, on a stated map of a stated vintage, with the basis that produced the geometry printed
> beside it.**

**Why it is new, on the evidence rather than on assertion.** The statutory instrument *suppresses* it by
design: the governing convention is a parcel intersect that resolves ambiguity to **IN**, so a parcel one
metre inside and a parcel four kilometres inside produce the identical statutory answer, and the commercial
reporting standard says so in terms. The commercial property scores cannot express it, because their unit
is a modelled propensity or a modelled loss, not a published boundary. The free public viewers refuse it —
the state's own address lookup says it "does not always allow accurate determination" against a boundary
and refers the reader elsewhere. And there is a real action on the other end of it: a federal Letter of Map
Amendment for flood, and a written appeal of a wildfire risk score under the California insurance
regulation, both of which want exactly this evidence.

**§4 changed its shape.** The scaffold treated the margin as one number — *distance to the edge*. Measured
against 400 real parcels and the real flood surface, that is wrong in the most common case. Of the parcels
that touch a special flood hazard area, **29 of 35 are straddled by the boundary** — the line runs through
the property. So the margin has **three states**, and each says something different:

| State | Measured on the sample | What the row prints | Why |
|---|---|---|---|
| **The boundary runs through this parcel** | **29 of 35** parcels touching an SFHA | *"the boundary crosses this parcel — the statutory answer is IN"* · **no distance** | A distance here would be zero and would read as a margin of zero rather than as what it is: the ambiguity the rule resolves against the property |
| **Wholly inside the zone** | 6 of 35 · median **24.5 m** to the zone edge (min 4.0 · max 37.4) | *"inside, 24 m from the edge"* | The verdict is unambiguous; the number says how firmly |
| **Wholly outside every zone of this peril** | 365 parcels · median **355.7 m** to the nearest zone · **6.0 % within 50 m** | *"outside — nearest mapped zone 356 m"* | The verdict is unambiguous; the number says how close a different answer is |
| **No published map here** | flood: two California counties have no panel at all (T26) | *"no published map — no margin"* | An unmapped peril has no boundary. There is no number and none is invented |

**Six conditions, and they are conditions rather than decoration.**

1. **It is computed on the parcel where a parcel is available, and on the point only when one is not** —
   and the sheet says which, in words, every time. A point-based margin that contradicts a parcel-based
   verdict is worse than no margin (T7).
2. **It is a geodesic or projected distance, never a degree-space one.** Measured on this sample, the naive
   `degrees × 111,320` conversion is wrong by a **median 2.6 % and a maximum 26.7 %**; one degree of
   longitude at 37.98 °N is **87,745 m, not 111,320 m** — a 26.9 % overstatement (T32).
3. **It never contradicts the published answer.** The margin qualifies the verdict's *confidence*; it never
   overturns the verdict. If the parcel is IN, the row says IN — and then says by how much.
4. **Where the map is absent there is no margin at all**, and the row says *not mapped* in the statute's own
   wording rather than in the app's.
5. **Perils are never averaged.** Eight rows, eight margins, no composite. Structurally enforced by §2.2.
6. **The search radius is stated.** The app looks for a differing boundary within **5 km** of the parcel and
   prints *"no differing boundary within 5 km"* when it finds none — which is a real state: at the worked
   parcel in §4.9 there is no Alquist-Priolo zone and no liquefaction zone within that radius.

**A second candidate, recorded and not promoted.** *Would this address have answered differently on the
previous map?* is a strong idea, and the 2025 local-responsibility fire release makes it concrete and dated.
It is a second protagonist, and a sheet carries at most one. It survives as an optional line on the two fire
rows, never as the headline.

### 2.6 The `AppLayout` sketch

One page, `type: "fixed"`, with the app-shell `header` on the page (there is no app-level shell object —
`header`/`footer` are page properties). Every `type` is a registry key and every prop key appears in the
component manifest, except the one app-local widget declared in §2.10. Note three schema details the sketch
obeys deliberately: a `panel` container sizes with **`width` / `minWidth` / `maxWidth`**, a `window`
container is identified by **`id`** and lives **inside `root`**, and a **`WidgetNode` carries no `style`** —
sizing goes on a wrapping container or into the widget's own `props.style`.

```jsonc
{
  "version": "1",
  "theme": { /* §2.8 */ },
  "pages": [{
    "id": "sheet",
    "type": "fixed",

    "header": { "kind": "row", "gap": 12, "style": { "alignItems": "center", "padding": "10px 16px" },
      "children": [
        { "kind": "widget", "widget": { "id": "brand", "type": "text",
            "props": { "as": "h3", "content": "Property Peril Report" } } },
        { "kind": "widget", "widget": { "id": "brand-sub", "type": "text",
            "props": { "as": "p", "content": "Published mapping at one address - California" } } },
        { "kind": "widget", "widget": { "id": "theme", "type": "theme-switch",
            "props": { "initial": "light" } } },
        { "kind": "widget", "widget": { "id": "share", "type": "share",
            "props": { "title": "Share this sheet" } } },
        { "kind": "widget", "widget": { "id": "sheet-pdf", "type": "print",
            "props": { "mapId": "hero" } } },
        { "kind": "widget", "widget": { "id": "btn-method", "type": "button",
            "props": { "label": "How the margin is measured", "variant": "ghost" } } }
      ] },

    "root": { "kind": "row", "gap": 0,
      "responsive": { "sm": { "kind": "column" } },
      "children": [

        /* ---------------- THE SHEET (the document) ---------------- */
        { "kind": "panel", "dock": "left", "width": 420, "minWidth": 320, "maxWidth": 640,
          "resizable": true, "collapsible": true, "open": true, "gap": 10,
          "responsive": { "sm": { "dock": "top", "width": 460 } },
          "children": [

            { "kind": "widget", "widget": { "id": "locate", "type": "parcel-locate",
                "props": {
                  "parcelLayerId": "parcel",
                  "placeholder": "Street address, city, CA",
                  "benchmark": "Public_AR_Current",
                  "marginMaxKm": 5,
                  "retries": 6,
                  "rows": [
                    { "id": "flood",    "statutory": "1",  "label": "Special flood hazard area",
                      "layerId": "flood",    "classField": "FLD_ZONE",
                      "vintage": "no effective date is published on this service" },
                    { "id": "dam",      "statutory": "2",  "label": "Area of potential flooding (dam failure)",
                      "layerId": "dam",      "classField": "DamName",
                      "vintage": "approved boundaries published 2019-04-30 to 2022-07-25" },
                    { "id": "fire-sra", "statutory": "3a", "label": "Fire hazard severity zone - state responsibility area",
                      "layerId": "fhsz-sra", "classField": "FHSZ_Description",
                      "vintage": "map dated 2023-09-29, adopted 2024-01-31, implemented 2024-04-01" },
                    { "id": "fire-lra", "statutory": "3b", "label": "Fire hazard severity zone - local responsibility area",
                      "layerId": "fhsz-lra", "classField": "FHSZ_Description",
                      "vintage": "map dated 2025-03-24" },
                    { "id": "wildland", "statutory": "4",  "label": "Wildland area (responsibility area)",
                      "layerId": "sra",      "classField": "SRA",
                      "vintage": "SRA26_1, status as of 2026-04-01" },
                    { "id": "fault",    "statutory": "5",  "label": "Earthquake fault zone",
                      "layerId": "ap-zone",  "classField": "Zone_Name",
                      "vintage": "no adoption date is published on this service" },
                    { "id": "liq",      "statutory": "6a", "label": "Seismic hazard zone - liquefaction",
                      "layerId": "liq-zone", "classField": null,
                      "unevaluatedLayerId": "liq-unevaluated",
                      "vintage": "no adoption date is published on this service" },
                    { "id": "landslide","statutory": "6b", "label": "Seismic hazard zone - earthquake-induced landslide",
                      "layerId": null, "absent": true,
                      "absentNote": "Not published as a standalone layer in the open California catalogue. Only its 38-polygon intersection with the liquefaction zone is served. This row cannot be answered." }
                  ]
                } } },

            { "kind": "widget", "widget": { "id": "sheet-rows", "type": "table",
                "props": {
                  "oidField": "row_id",
                  "columns": ["statutory", "row", "answer", "margin", "basis", "map_dated"],
                  "fieldAliases": {
                    "statutory": "#", "row": "Statutory hazard", "answer": "Published answer",
                    "margin": "Margin", "basis": "Basis", "map_dated": "Map dated"
                  },
                  "virtualize": false, "viewportHeight": 340, "resizable": true
                },
                "dataSource": { "fromWidget": "locate" } } },

            { "kind": "card", "children": [
              { "kind": "widget", "widget": { "id": "vintages-h", "type": "text",
                  "props": { "as": "h3", "content": "Vintages" } } },
              { "kind": "widget", "widget": { "id": "vintages", "type": "text",
                  "props": { "as": "p", "content":
                    "Each row carries its own map date, in the table above and in the exported sheet. Three rows carry no published effective date at all - the special flood hazard surface and the two seismic zone surfaces - and say so in those words rather than borrowing a republication timestamp." } } }
            ] },

            { "kind": "card", "children": [
              { "kind": "widget", "widget": { "id": "disclaimer", "type": "text",
                  "props": { "as": "p", "content":
                    "THE MAPS ON WHICH THESE DISCLOSURES ARE BASED ESTIMATE WHERE NATURAL HAZARDS EXIST. THEY ARE NOT DEFINITIVE INDICATORS OF WHETHER OR NOT A PROPERTY WILL BE AFFECTED BY A NATURAL DISASTER. This sheet reports published mapping at a location. It is not an insurance determination, a flood-zone determination for lending purposes, a valuation, a survey, a catastrophe model, or advice. Distances are straight-line separations, not survey measurements. No address is retained beyond this session." } } }
            ] },

            { "kind": "widget", "widget": { "id": "actions", "type": "data-actions",
                "props": { "hideWhenEmpty": true } } }
          ] },

        /* ---------------- THE MAPS ---------------- */
        { "kind": "column", "gap": 0, "style": { "flex": "1 1 auto", "minWidth": 0 },
          "children": [

            { "kind": "section", "style": { "flex": "1 1 60%", "minHeight": "320px" },
              "children": [
                { "kind": "widget", "widget": { "id": "hero", "type": "map",
                    "props": {
                      "config": { "$ref": "layers.json" },
                      /* the standard cluster (zoom · home | layers · basemap · legend · full screen,
                         fixed top-right) is always on; Layers / Basemap open a resizable drawer.
                         No tools. The seven panes below are its secondary maps. */
                      "mapControls": {
                        "scale": true,
                        "basemap": { "theme": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" } }
                      }
                    } } }
              ] },

            { "kind": "widget", "widget": { "id": "hero-status", "type": "status-bar",
                "props": { "crs": "EPSG:4326", "precision": 5,
                           "showCoords": true, "showZoom": true, "showScale": true } } },

            { "kind": "grid", "columns": 4, "gap": 8,
              "animate": "fade", "animateOptions": { "duration": 160 },
              "responsive": { "sm": { "columns": 2 } },
              "style": { "flex": "1 1 40%", "padding": "8px" },
              "children": [

                /* one card per statutory row: a heading, a small map, a locator button.
                   The class, the margin and the vintage are drawn inside the pane by the
                   pane map's own legend and by the sheet row beside it. */
                { "kind": "card", "children": [
                  { "kind": "widget", "widget": { "id": "h-flood", "type": "text",
                      "props": { "as": "h3", "content": "1 - Special flood hazard area" } } },
                  { "kind": "widget", "widget": { "id": "pane-flood", "type": "map",
                      /* an inset: a SECONDARY map of the hero's controls — no cluster of its own; it
                         takes the hero's basemap (and its theme swap) and keeps its own layers */
                      "props": { "config": { "$ref": "layers.json" },
                                 "style": { "height": "180px" } } } },
                  { "kind": "widget", "widget": { "id": "btn-flood", "type": "button",
                      "props": { "label": "Show on the locator", "variant": "ghost", "value": "flood" } } }
                ] },

                { "kind": "card", "children": [
                  { "kind": "widget", "widget": { "id": "h-dam", "type": "text",
                      "props": { "as": "h3", "content": "2 - Area of potential flooding (dam failure)" } } },
                  { "kind": "widget", "widget": { "id": "pane-dam", "type": "map",
                      "props": { "config": { "$ref": "layers.json" },
                                 "style": { "height": "180px" } } } },
                  { "kind": "widget", "widget": { "id": "btn-dam", "type": "button",
                      "props": { "label": "Show on the locator", "variant": "ghost", "value": "dam" } } }
                ] },

                { "kind": "card", "children": [
                  { "kind": "widget", "widget": { "id": "h-fire-sra", "type": "text",
                      "props": { "as": "h3", "content": "3a - Fire hazard severity zone (SRA)" } } },
                  { "kind": "widget", "widget": { "id": "pane-fire-sra", "type": "map",
                      "props": { "config": { "$ref": "layers.json" },
                                 "style": { "height": "180px" } } } },
                  { "kind": "widget", "widget": { "id": "btn-fire-sra", "type": "button",
                      "props": { "label": "Show on the locator", "variant": "ghost", "value": "fire-sra" } } }
                ] },

                { "kind": "card", "children": [
                  { "kind": "widget", "widget": { "id": "h-fire-lra", "type": "text",
                      "props": { "as": "h3", "content": "3b - Fire hazard severity zone (LRA)" } } },
                  { "kind": "widget", "widget": { "id": "pane-fire-lra", "type": "map",
                      "props": { "config": { "$ref": "layers.json" },
                                 "style": { "height": "180px" } } } },
                  { "kind": "widget", "widget": { "id": "btn-fire-lra", "type": "button",
                      "props": { "label": "Show on the locator", "variant": "ghost", "value": "fire-lra" } } }
                ] },

                { "kind": "card", "children": [
                  { "kind": "widget", "widget": { "id": "h-wildland", "type": "text",
                      "props": { "as": "h3", "content": "4 - Wildland area (responsibility area)" } } },
                  { "kind": "widget", "widget": { "id": "pane-wildland", "type": "map",
                      "props": { "config": { "$ref": "layers.json" },
                                 "style": { "height": "180px" } } } },
                  { "kind": "widget", "widget": { "id": "btn-wildland", "type": "button",
                      "props": { "label": "Show on the locator", "variant": "ghost", "value": "wildland" } } }
                ] },

                { "kind": "card", "children": [
                  { "kind": "widget", "widget": { "id": "h-fault", "type": "text",
                      "props": { "as": "h3", "content": "5 - Earthquake fault zone" } } },
                  { "kind": "widget", "widget": { "id": "pane-fault", "type": "map",
                      "props": { "config": { "$ref": "layers.json" },
                                 "style": { "height": "180px" } } } },
                  { "kind": "widget", "widget": { "id": "btn-fault", "type": "button",
                      "props": { "label": "Show on the locator", "variant": "ghost", "value": "fault" } } }
                ] },

                { "kind": "card", "children": [
                  { "kind": "widget", "widget": { "id": "h-liq", "type": "text",
                      "props": { "as": "h3", "content": "6a - Seismic hazard zone (liquefaction)" } } },
                  { "kind": "widget", "widget": { "id": "pane-liq", "type": "map",
                      "props": { "config": { "$ref": "layers.json" },
                                 "style": { "height": "180px" } } } },
                  { "kind": "widget", "widget": { "id": "btn-liq", "type": "button",
                      "props": { "label": "Show on the locator", "variant": "ghost", "value": "liq" } } }
                ] },

                /* the absent row - a pane that is present, empty and cited */
                { "kind": "card", "children": [
                  { "kind": "widget", "widget": { "id": "h-landslide", "type": "text",
                      "props": { "as": "h3", "content": "6b - Seismic hazard zone (earthquake-induced landslide)" } } },
                  { "kind": "widget", "widget": { "id": "pane-landslide", "type": "text",
                      "props": { "as": "p",
                        "style": { "height": "180px" },
                        "content": "NO PUBLISHED LAYER. The Seismic Hazards Mapping Act (PRC 2690 et seq.) creates two Zones of Required Investigation - liquefaction and earthquake-induced landslide. California's open catalogue publishes the liquefaction zone and the 38-polygon overlap of the two, but not the landslide zone on its own. Source: California Geological Survey, Seismic Hazard Zones of Required Investigation, probed 2026-08-18. This row cannot be answered from open California data, and is not answered." } } }
                ] }
              ] },

            { "kind": "widget", "widget": { "id": "notice", "type": "text",
                "props": { "as": "p", "content":
                  "Published mapping only. Not an insurance determination, a flood-zone determination for lending purposes, a valuation, a survey, or advice. Straight-line distances - not a survey. No address is retained." } } }
          ] },

        /* opened by the header button, closed by its own - a `window` node lives inside `root` */
        { "kind": "window", "id": "method", "title": "How the margin is measured",
          "open": false, "modal": true,
          "children": [
            { "kind": "widget", "widget": { "id": "method-text", "type": "text",
                "props": { "as": "p", "content":
                  "The margin is the geodesic straight-line separation between the parcel (or, where no parcel is available, the geocoded point) and the nearest boundary of a class different from the one the property is in, searched to 5 km. It is computed in a local azimuthal-equidistant projection centred on the parcel, never in degree space: at 37.98 degrees north one degree of longitude is 87,745 m rather than 111,320 m, and the naive conversion overstates distance by up to 26.7 percent. Where the boundary crosses the parcel there is no margin, and the row says so - the statutory rule resolves that case to IN. Where no map is published there is no boundary, no margin, and no number." } } },
            { "kind": "widget", "widget": { "id": "btn-method-close", "type": "button",
                "props": { "label": "Close", "variant": "primary" } } }
          ] }
      ] }
  }],
  "connections": [ /* §2.7 */ ]
}
```

### 2.7 Connections

**Twenty-one live connections**, every one on a **shipped emitter** and a **shipped dispatcher**. Three
wires the template and the house patterns would ordinarily use are **not** here, and §2.10 says which and
why rather than shipping them dead.

| # | from | trigger | to | action | options | User-visible behaviour |
|---|---|---|---|---|---|---|
| 1 | `locate` | `filterChange` | `hero` | `filter` | `{ "layerId": "parcel" }` | Resolving an address writes `OBJECTID = <n>` on the parcel layer through the store, so **the parcel is isolated on the hero and on all seven inset panes at once** — one store, one filter, eight maps. This is the template's *"one shared filter"* line, delivered by the store rather than by eight wires |
| 2 | `locate` | `featureSelect` | `hero` | `zoomTo` | `{ "layerId": "parcel" }` | The locator flies to the parcel and opens its popup |
| 3 | `locate` | `featureSelect` | `hero` | `flash` | `{ "layerId": "parcel" }` | The parcel pulses once so the reader's eye lands on it |
| 4 | `locate` | `featureSelect` | — | `setUrlParam` | `{ "param": "parcel" }` | The parcel's object id enters the URL, so **a sheet is a shareable link**. The address itself never does (boundary 14) |
| 5–11 | `locate` | `featureSelect` | `pane-flood` · `pane-dam` · `pane-fire-sra` · `pane-fire-lra` · `pane-wildland` · `pane-fault` · `pane-liq` | `zoomTo` | `{ "layerId": "parcel" }` | **The signature loop.** All seven panes recentre on the same parcel in the same frame. Seven wires, one gesture |
| 12 | `sheet-rows` | `rowSelect` | `hero` | `flash` | `{ "layerId": "parcel" }` | Clicking a row in the sheet pulses the parcel on the locator; clicking it again releases (an empty `oids` is a release) |
| 13–19 | `btn-flood` … `btn-liq` | `buttonClick` | `hero` | `filter` | `{ "layerId": "<that row's layer>", "where": null }` | **The template's *inset click → locator* behaviour, built on a shipped emitter.** Each pane's button clears that peril layer's filter on the hero, bringing that row's polygons to the locator at full size. `where: null` is explicit, because the dispatcher's derived clause would otherwise come from a `buttonClick` payload that has no field |
| 20 | `btn-method` | `buttonClick` | `method` | `showHide` | `{ "hidden": false }` | Opens the method window — the reader can always see how the margin was measured |
| 21 | `btn-method-close` | `buttonClick` | `method` | `showHide` | `{ "hidden": true }` | Closes it |

**One hand-off is deliberately *not* a connection.** `locate` publishes the eight statutory rows as an
**output data source** and `sheet-rows` binds `dataSource: { fromWidget: "locate" }`, so the table re-renders
on every publish with no wiring at all. Authoring `recordsChange → viewInTable` on top of that would be worse
than redundant: the `viewInTable` dispatcher re-emits the trigger's payload as a `featureSelect`, a
`recordsChange` payload carries no `oids`, and **an empty `oids` is a release** — so the wire would clear the
selection every time the sheet refreshed. Same family as G5 (§2.10).

**Every widget participates.** `locate` emits three trigger types; the seven pane maps and the hero are
sinks; `sheet-rows` both consumes an output and emits `rowSelect`; the nine buttons emit `buttonClick`;
`data-actions` auto-tracks the bus with no wiring; `share`, `print`, `theme-switch` and `status-bar` are
app-shell surfaces that need none. The only widgets with no bus role are the four `text` blocks and the
`legend` controls inside each map, which are chrome.

### 2.8 `ThemeSpec`, with measured contrast

Structured theme (`@strata/theme`), **`mode: "light"`** — this is a public register, it prints, and the
exported sheet is the product. A `theme-switch` is offered because a reader on a dark desk should not be
punished; **both modes are measured**, because a reader who flips must not lose a state.

```jsonc
"theme": {
  "mode": "light",
  "colors": {
    "primary":   "#12507F",   "secondary": "#4B5563",
    "success":   "#1F5A4C",   "info":      "#12507F",
    "warning":   "#7A5100",   "danger":    "#9B1C1C",
    "light":     "#F5F7F9",   "dark":      "#10151B"
  },
  "fonts": { "scale": "default", "family": "Inter, system-ui, sans-serif" },
  "basemap": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" },
  "variables": {
    "--strata-radius-md": "8px",
    "--strata-elevation-2": "0 6px 18px rgba(16,21,27,.12)",
    "--strata-motion-base": "160ms",
    /* the four answer states - IDENTICAL hex in both modes for fills, paired for text */
    "--ppr-state-in":        "#8C1D13",
    "--ppr-state-straddle":  "#7A2E6B",
    "--ppr-state-outside":   "#1F5A4C",
    "--ppr-state-nomap":     "#7A5100",
    /* the eight row hues - fills */
    "--ppr-row-flood":     "#2A6CB5",
    "--ppr-row-dam":       "#1B7F8E",
    "--ppr-row-fire":      "#BF5A1E",
    "--ppr-row-wildland":  "#7C6A18",
    "--ppr-row-fault":     "#8258AD",
    "--ppr-row-liq":       "#B04A6A",
    "--ppr-row-nomap":     "#AE7207"
  }
}
```

**Character, in two sentences.** A near-white civic ground, one navy accent, generous tabular figures and a
heavy black parcel outline, so that the loudest object on the screen is the reader's own property rather
than any hazard. It should read as a county register or a statutory form — the document a reader already
recognises — not as a risk console.

**Measured contrast (WCAG 2.x, computed rather than eyeballed).** Informational **text** states against the
page ground (`#FFFFFF` light / `#10151B` dark) and the panel surface (`#F5F7F9` / `#1C242D`):

| Token | Light hex | vs bg | vs surface | Dark hex | vs bg | vs surface |
|---|---|---:|---:|---|---:|---:|
| body text | `#131A21` | 17.54:1 | 16.33:1 | `#E8EDF2` | 15.57:1 | 13.31:1 |
| secondary text | `#4B5563` | 7.56:1 | 7.04:1 | `#A8B3C0` | 8.62:1 | 7.37:1 |
| primary / links | `#12507F` | 8.47:1 | 7.89:1 | `#7FC0F0` | 9.34:1 | 7.99:1 |
| state — *in a mapped zone* | `#8C1D13` | 9.13:1 | 8.50:1 | `#FF9B8F` | 9.03:1 | 7.72:1 |
| state — *the boundary crosses the parcel* | `#7A2E6B` | 8.64:1 | 8.05:1 | `#E7A6DC` | 9.51:1 | 8.13:1 |
| state — *analysed, outside the zone* | `#1F5A4C` | 8.00:1 | 7.45:1 | `#6FD3B8` | 10.20:1 | 8.72:1 |
| state — *no published map* | `#7A5100` | 6.99:1 | 6.51:1 | `#F2C14E` | 10.93:1 | 9.34:1 |
| danger | `#9B1C1C` | 8.15:1 | 7.59:1 | `#FF8B8B` | 8.14:1 | 6.96:1 |

**Worst informational text state: 6.51:1** — every one clears 4.5:1 in both modes, with margin to spare.

Data **fills** (polygon fills, legend swatches, the margin line) carry the same hex in both modes, so each
was chosen to clear the 3:1 non-text floor against *both* grounds:

| Fill | Hex | vs light bg | vs dark bg | white text on it |
|---|---|---:|---:|---:|
| flood — special flood hazard area | `#2A6CB5` | 5.37:1 | 3.42:1 | 5.37:1 |
| dam-failure inundation | `#1B7F8E` | 4.69:1 | 3.91:1 | 4.69:1 |
| fire — high / very high | `#BF5A1E` | 4.47:1 | 4.10:1 | 4.47:1 |
| wildland / responsibility area | `#7C6A18` | 5.34:1 | 3.43:1 | 5.34:1 |
| earthquake fault zone | `#8258AD` | 5.32:1 | 3.45:1 | 5.32:1 |
| seismic — liquefaction | `#B04A6A` | 5.21:1 | 3.52:1 | 5.21:1 |
| **no published map** | `#AE7207` | 4.03:1 | 4.55:1 | 4.03:1 |
| the margin line (dashed) | `#7A2E6B` light / `#E7A6DC` dark | 8.64:1 | 9.51:1 | — |

**Worst fill against a ground: 3.42:1** — every one clears the 3:1 non-text floor in both modes.

**One deliberate mode-aware exception, and only one.** The **parcel outline** is `#111827` in light
(**17.74:1**) and `#F2F6FA` in dark (**16.89:1**). It is the single mark that must never be ambiguous — it
is the reader's own property — so it is the ground's opposite in both modes rather than a fixed hue. Every
other mark is fixed, so that a screenshot taken in either mode is the same map.

**Five rules the palette enforces:**

- **Polygon fills carry alpha 40/255** so overlapping hazard layers stay readable, and every fill takes a
  0.75 pt casing in the surface colour so it survives on a busy basemap.
- **The *no published map* class is never red and never green.** It is not a bad answer or a good one; it is
  an absent one. It is the one class rendered as a **flat ochre with a legend label written as a
  sentence** — because the conventional cartographic mark for "no data" is a hatch, and non-solid ESRI fill
  styles compile to solid on this stack, so the hatch is unavailable (recorded as a build rule in §5.3).
- **Every class carries a text label as well as a colour**, because the sheet is printed and photocopied.
- **Published class codes are printed verbatim and never translated or prettified** — `AE`, `Zone D`,
  `Very High`, `NonWildland`, `SRA`. A zone code is an identifier, and re-wording it breaks the one thing a
  reader can check against the source.
- **Tabular numerals throughout**, so eight margins in a column line up.

**The basemap follows the theme, and three rules keep that honest.** The authored basemap wins on mount —
the swap fires on a *change* of mode, never on first paint — so `theme.mode: "light"` and the
`theme-switch`'s `initial: "light"` agree at load and the first toggle is a real change rather than a
correction. An explicit pick in the basemap drawer outranks the theme until the map spec is reloaded. And
the swap is transient: it never enters the undo history, the saved spec or the export. The pair is pinned
by catalog id — `light → vt-gray`, `dark → vt-gray-dark` (OSM Gray / OSM Gray Dark, VersaTiles) — the
catalog's **faint-shading pair**: keyless, `commercial-ok`, paired with each other. The hazard fills carry
alpha 40/255, and on the OpenStreetMap default the orange trunk roads, green parks and blue points of
interest share hues with the data palette; on the gray ground the data is the only colour. Both are GL
styles, handed to MapLibre as their style URL; the printed Sheet PDF carries no map, so a GL basemap
cannot fail it. The authored `layers.json` basemap is `vt-gray` as an ESRI `VectorTileLayer` +
`styleUrl`.

### 2.9 Capability sweep

Every major capability of the platform: where this design uses it, or the reason it deliberately does not.

| Capability | Used here? |
|---|---|
| `map` | ✅ **eight instances** — one hero locator plus seven inset panes. All are bus **sinks**; none emits (§2.10, G3) |
| `legend` (interactive) | ✅ one per pane, scoped to that pane's own classes. `interactive` left at its default so a reader can isolate a class; there is **no shared legend across perils**, because the perils are not commensurable |
| `layer-panel` | ✅ via the hero's own layer drawer only. No second docked copy — the left panel is the document, not a layer list |
| `basemap` | ✅ via the hero's basemap drawer (the keyless catalog; Follow the theme on `vt-gray` / `vt-gray-dark`). The inset panes take no basemap control — eight basemap pickers would be eight ways to make the panes disagree — they are **secondary maps** of the hero's controls, so a pick or a theme swap restyles all eight maps at once and each pane puts its own row back |
| `measure` | ❌ **deliberately not.** The app already prints the one distance that matters, computed correctly and labelled; a free-hand ruler on the same screen invites a second, wrong number beside it |
| `draw` / `sketchComplete` → `selectByGeometry` | ❌ **deliberately not.** A sketched footprint is the triage product's gesture, and this app's unit is a published parcel, not a drawn one. `sketchComplete` also has no shipped emitter (G2) |
| `status-bar` | ✅ under the hero — coordinate · zoom · scale · CRS, so a reader can read off the pin's position |
| `bookmarks` | ❌ not used. The reading is defined by an address, not a viewpoint, and it already deep-links (#4) |
| `near-me` | ❌ **barred.** A proximity search implies a ring, and this app draws no rings — only the single dashed margin |
| `add-data` | ❌ not exposed. The layer set **is** the statutory row set; a reader-added layer would put an unstatutory row on a statutory sheet |
| `elevation` | ❌ irrelevant. No row asks about terrain |
| `table` | ✅ **the sheet itself** — the eight statutory rows, bound `fromWidget: "locate"`, with `virtualize: false` because eight rows must never scroll out of the printed page. CSV/GeoJSON export carries the same rows |
| `chart` | ❌ **deliberately not.** Eight incommensurable statements have no chart. Any chart of them would imply an axis they share, and §1 establishes that they do not |
| `carto` | ❌ same reason. A cross-filtering category rail is a population device; this app has a population of one |
| `filter` | ❌ not exposed as a widget. The only filter is the one `locate` writes to isolate the parcel; a reader-authored `WHERE` on a hazard layer would let them change the answer |
| `query` | ❌ not used. It publishes a second output and would fork the sheet into two populations |
| `date-filter` | ❌ **no time dimension** (boundary 13). The only dates are map effective dates, which are provenance rather than a filterable axis |
| `feature-info` | ❌ not docked. Identify opens the layer's own `popupInfo` on the map, keeping the verdict-free wording in one place. The docked detail surface **is** the sheet |
| `data-actions` | ✅ quick actions on the selection (zoom · table · export · clear), auto-tracking the bus with no wiring |
| `kpi` | ❌ **barred.** A big number at the top of a hazard sheet reads as a grade, and this app produces none |
| `gauge` | ❌ same, doubly: a dial implies a scale from good to bad across eight rows that share no scale |
| `sparkline` | ❌ no series. One published vintage per row, no trend |
| `stacked-bar` | ❌ a stacked bar of eight perils is a composite by another name |
| `share` | ✅ header — the deep link and embed snippet, carrying the parcel id and **never the address** |
| `print` | ✅ header — **this app's output *is* the document**, so the composed PDF is a primary control rather than a convenience |
| `theme-switch` | ✅ offered, `initial` matched to `theme.mode`; both modes measured (§2.8) |
| `lang-switch` | ❌ **i18n / bilingual — deliberately not used: English-only product decision.** The governing statute, the maps, the agencies and the transaction are English, and nothing in the verified work surfaced an audience that needs a second language. LTR throughout |
| `page-nav` | ❌ single page. A second page would be a second product, and a statutory row on page two is a row nobody reads |
| `text` / `card` / `divider` / `list` | ✅ header, the eight pane cards, the disclaimer, the notice bar, the vintage block |
| `image` / `video` / `embed` | ❌ no media in a disclosure. An aerial photograph in particular would read as evidence of condition, which this app does not assess |
| `button` | ✅ **nine** — seven pane locator buttons plus the method window's open/close. `buttonClick` **is** a shipped emitter (verified in the component source), and it is the only route to the template's inset→locator behaviour given G3 |
| `menu` | ❌ nothing to choose. Every row is always shown |
| `controller` / `window` | ✅ **`window`** for the margin-method note, opened and closed by `buttonClick → showHide`. ❌ `controller` — a floating tool palette is a workbench device |
| `swipe` | ❌ **barred** — the swipe divider is the scenario product's device |
| `search` | ⚠ **present as the declared fallback only** (§2.10). The shipped widget emits nothing on the bus and its provider contract carries no match-quality field (G1), so it cannot drive this app's loop or its basis line |
| `directions` | ❌ **barred** — routing would breach the on-prem boundary and imply a drive-time this app may not claim |
| `weighted-overlay` | ❌ **barred.** Weights produce a composite, and a composite is the grade this app exists not to produce |
| `analysis` (`@strata/processing`) | ⚠ **cannot do this app's arithmetic.** The registry offers `pointsWithin` (point-in-polygon) and `nearest` (**point-to-point**, over a point collection). There is **no polygon-to-polygon or point-to-boundary distance operation** (G4), which is exactly the margin. The margin is therefore computed inside `parcel-locate` with the same projected method §4.9 uses, and the widget is not exposed |
| `coordinates` | ❌ the status bar already carries the pin's position, once |
| Layout: `row` / `column` / `card` / `grid` / `panel` / `window` | ✅ all used — `grid` **is** the inset rail (`columns: 4`, `2` on small) |
| Layout: `splitter` | ❌ the sheet is not co-equal with the maps; it is the document and the maps illustrate it, so `panel` (dockable, collapsible, resizable) is the right node |
| Layout: `views` (tabs / slides / `mapState`) | ❌ **barred by boundary 9.** Tabs would hide statutory rows, and a hidden row reads as a row answered *no* |
| Layout: `accordion` / `flow-row` | ❌ same reason for `accordion`; `flow-row` is unnecessary at this widget count |
| `responsive` overrides | ✅ the body row collapses to a column, the panel docks `top`, the grid drops to 2 columns |
| Panel resize | ✅ the sheet panel opens at 420 px, clamps 320–640, drags by pointer and by arrow key. The hero's Layers / Basemap drawer has the standard edge grip — 260–520 px, drag or arrow keys (Shift = bigger step, Home / End = min / max); the dragged width is session state, never saved. **No `resizable: false` anywhere** |
| Map controls & Esc | ✅ the standard cluster on the hero only (no tools; the legend toggle is `G`, as standard). **Esc closes one layer at a time: a popup window first** (`@strata/map-controls` 1.0.3: one per press — the "How the margin is measured" window, then the adopted row's popup), **then the open drawer, then the app's own steps** (the legend filter, then the selection) |
| App-shell `header` / `footer` / `splash` | ✅ header. ❌ footer — the notice bar already carries what a footer would, and it must sit *in* the reading rather than under it. ❌ splash — a public register should answer on the first frame |
| Animation (`animate`, `stagger`, `autoPlay`) | ⚠ one 160 ms fade on the pane grid when a new address resolves, so the reader sees that all eight changed together. **No `autoPlay`** — a self-advancing disclosure is indefensible |
| DataSource linking (`layerId` / `sourceId`) | ✅ all eight maps share one `store`, which is why one `filter` connection isolates the parcel on all of them |
| DataSource `fromWidget` outputs | ✅ **the spine of the sheet** — `locate` publishes the eight statutory rows and `sheet-rows` binds `fromWidget: "locate"` |
| `RestDataSource` / `FileDataSource` / `StreamDataSource` | ❌ `Stream` **barred by boundary 3** (refresh, not streaming). `File`/`Rest` unnecessary — every layer is an operational layer, and the geocoder fallback is a call inside `parcel-locate`, not a bound source |
| `refreshIntervalSeconds` / `timer → refresh` | ⚠ declared at 86 400 s on every hazard layer — honest for a publication cycle measured in years. `timer` has no shipped mount in the app shell, so the layer-level interval is the mechanism |
| Arcade (`valueExpression`) | ✅ the parcel layer's renderer and the sheet's row tint both read the same expression, so the map and the sheet cannot disagree about a class |
| `@strata/export` (PDF · CSV · GeoJSON) | ✅ `print` composes the one-page PDF; the sheet table exports CSV and GeoJSON. **Every export carries the basis, every margin's state, every vintage, every attribution and the disclaimer** |
| Atlas / feature report | ❌ an atlas is a many-feature product. This app has exactly one feature, and its "report" is the single composed page |
| Plugins: search · routing / isochrones · time slider | ❌ search — see the `search` row · routing — barred by boundary 2 · time slider — barred by boundary 13 |
| Editing (`@strata/feature-arcgis` `applyEdits`) | ❌ **barred by boundary 4.** No writable authenticated backend is named; the app is read-only end to end, and every service it reads is somebody else's source of record |
| i18n / bilingual | ❌ **deliberately not used: English-only product decision.** See the `lang-switch` row |
| Structured theme (roles · type scale · motion · states) | ✅ §2.8, with both modes measured |

### 2.10 What the platform cannot do today — kept, stubbed, recorded

The `insets-grid` silhouette is built in full: eight panes, one shared pin, one shared filter, a sheet panel
and a one-page export. **Seven behaviours the template or the house patterns assume are not shippable
against the current core.** Every one was found by reading the code rather than by assuming, and three are cases
where a *documented* pattern does not match the shipped implementation — the expensive kind, because it
produces an app that looks wired and is not. Nothing below is faked, and each is carried into §7.

| # | The gap | Where it bit | The guard used here |
|---|---|---|---|
| **G1** | The `search` widget **emits nothing on the bus** — it takes no `bus` prop, flies the map directly through the map registry and clears its result list. And its provider contract, `SearchResult`, is `{ label, lng, lat, bbox? }`: **there is no precision, match-type or score field**, so even a custom provider cannot carry the qualifier through | this app's entire entry point and its basis line | the app-local `parcel-locate` widget below, which resolves against the parcel frame first and emits real triggers. The registry `search` widget is the declared fallback and is **not** in the shipped layout |
| **G2** | `mapClick` and `sketchComplete` exist as trigger types with dispatchers, but **no shipped widget emits either** | *drag the pin* — the signature second gesture | the pin lives inside `parcel-locate`, which owns its own map interaction and emits `featureSelect`/`filterChange` when it moves. The gesture ships; it just cannot be authored as a `connections` row |
| **G3** | The `map` widget is a bus **sink only** — nothing in the map surface calls `bus.emit`; the viewport is reported through an `onViewChange` prop rather than the bus. So **`map → featureSelect`, `map → extentChange` and the template's own canonical wiring, *inset click → main `zoomTo`*, are all dead wires** | the inset→locator behaviour, which is a named part of this template | each pane carries an explicit **button** — `buttonClick → filter` on the hero (#14–20). It is one extra click and it is honest, and `buttonClick` is verifiably emitted by the shipped `Button` |
| **G4** | `@strata/processing` has **no polygon-to-polygon or point-to-boundary distance operation**. `nearest` takes a point and a *point* collection and returns a great-circle distance between points; `pointsWithin` is point-in-polygon | the margin — the app's whole novelty | computed inside `parcel-locate` in a local azimuthal-equidistant projection centred on the parcel (§4.9), the same method §4 measured with. Recorded in §7 as a processing gap worth closing, because "distance to the nearest boundary of a different class" is a general question |
| **G5** | The `zoomTo` dispatcher reads `payload.oids`; a `buttonClick` payload is `{ value }`, so `oids` resolves to `[]` — **and an empty `oids` is a *release*.** `buttonClick → zoomTo` therefore actively clears the selection and closes the popup | would have been the obvious wiring for the eight pane buttons | the pane buttons use **`filter`** with an explicit `where: null`, never `zoomTo` |
| **G6** | The `setUrlParam` dispatcher's value extractor reads `payload.value`, `payload.where` or `payload.oids`. A `recordsChange` payload has **none of the three**, so `recordsChange → setUrlParam` silently writes an **empty** parameter | would have been the natural wire for the deep link | the deep link is driven from **`featureSelect`** (#4), whose payload carries `oids` — the parcel's object id, which is exactly what the URL should hold |
| **G7** | **No registry widget renders one field of one record as a live caption.** `kpi` and `gauge` do it via `stat` + a bound source, and both are barred here — a headline number on a hazard sheet reads as a grade (boundary 9). `text` takes a static `content` string and accepts no `dataSource` | the per-pane caption: each inset pane wanted its own class, margin and vintage under its map | the class, the margin and the vintage live in the **sheet rows** beside the grid, which is where the document wants them anyway. Each pane carries a heading, its map, its own legend and its locator button |

**§10.3 New widget — `parcel-locate`**

*Invoked under the freestyle escape hatch because G1 and G2 together mean no registry widget can express the
app's entry point. It works inside the same contract as every other widget: app-local delivery, registry
props, bus triggers, `dataSource` output, `--strata-*` tokens only.*

- **Registry key** — `parcel-locate`
- **Purpose** — resolve a typed California address to an **assessor parcel** (the statutory unit), fall back
  visibly to a street-interpolated point, hold the draggable pin, compute each statutory row's class and
  margin, and publish the eight rows as an output data source.
- **Delivery** — app-local: shipped with the app and registered by merging it over the default registry at
  mount. No core change. Promotion into the core only after it proves out.
- **Props** — `parcelLayerId` (string, required) · `rows` (the array in §2.6: `id`, `statutory`, `label`,
  `layerId`, `classField`, `unevaluatedLayerId?`, `vintage`, `absent?`, `absentNote?`) · `benchmark?`
  (string, default `"Public_AR_Current"` — **never omitted**, because the benchmark catalogue advertises two
  defaults and one of them errors, T2) · `marginMaxKm?` (number, default 5) · `retries?` (number, default 6
  — the parcel service returns a 500 on roughly one request in ten, T9) · `placeholder?` (string).
- **Framework props it receives** — `id`/`widgetId`, `bus`, `outputs`, `dataSource`, and from the app
  context `store`, `maplibregl`, `config`.
- **Triggers it emits** — `featureSelect` `{ layerId, oids, zoom, popup }` on resolve and on every pin
  move · `filterChange` `{ layerId, where }` to isolate the parcel across every map · `recordsChange`
  `{ widgetId, records }` publishing the eight rows · `clear` on reset.
- **Actions it honours** — `message` (to surface a degradation notice) and `clear`.
- **dataSource shape** — publishes an **output**; consumers bind `dataSource: { fromWidget: "locate" }`.
  One record per statutory row: `row_id`, `statutory`, `row`, `answer`, `margin`, `margin_state`,
  `margin_m`, `basis`, `map_dated`, `source`, `citation`.
- **It drives the map through the store**, never by ad-hoc map calls, and it fetches through the app's own
  client rather than around a bound source.
- **Fallback, so the design ships either way** — the registry `search` widget with a keyless provider, plus
  a `placeholder` labelled *"basis and margin — pending `parcel-locate`"*, and the sheet `table` bound to a
  static empty `rows` array. In that configuration the app reports the **class only**, with **no basis line
  and no margin**, and the notice bar says so in those words. It is a materially weaker product and the
  recipe says so rather than pretending the fallback is the design.

## 3. Data sources

Ten services, one absent lane, and two sources that disqualified themselves. **Nothing here is synthesized
and there is no proprietary lane at all** — every figure the app prints comes from a public California or
federal service that §4 probed, and every one of them is checkable by the person reading the sheet.

**Market: US-California.** California is where this substrate is public, current and page-verifiable, and
where a statutory instrument fixes exactly how these hazards are reported. It is a reference implementation,
not a shipped market — the federal flood layer and the federal lender obligation are national, but the
California half (the disclosure form, the fire class set, the seismic zone types, the assessor frame) is
state law and state mapping. Re-pointing to another state changes the row set and deletes the statutory
spine.

### 3.1 The address frame and the geometry

| Role | Authority | URL | Fields used | Vintage | The trap |
|---|---|---|---|---|---|
| **Assessor parcels — the address frame AND the unit of analysis** | California Department of Water Resources, compiled from all 58 county assessors; originator **LightBox** | `https://gis.water.ca.gov/arcgis/rest/services/Planning/i15_Parcels_Assessor_Lightbox/MapServer/0` | `TAXAPN` · `SITE_ADDR` · `SITE_CITY` · `SITE_STATE` · `SITE_ZIP` · `SITE_HOUSE_NUMBER` · `SITE_STREET_NAME` · `LATITUDE` · `LONGITUDE` · `OBJECTID` · geometry | AGOL item created 2023-02-08, **modified 2025-12-09**; DWR states quarterly updates from LightBox | **T9 · T10 · T11 · T12 · T13 · T14.** 13,132,910 polygons. The layer document lists 27 fields of which **`outFields=*` returns 20** — five are phantoms that **500 on query**, and the alias table is **offset**, so `FIPS_CODE` is aliased `COUNTYNAME` and `LOCATION_ID` is aliased `SITE_ADDR`. `objectIdFieldName` is **null in both the layer document and the query response**. The service returns HTTP 500 **intermittently — 2 of 20 identical requests**. `minScale: 80000`. `capabilities: Map,Query,Data` — **no `Extract`** |
| **Geocoder — the declared fallback only** | US Census Bureau | `https://geocoding.geo.census.gov/geocoder/locations/addressbatch` (**the batch endpoint, even for one address**) | `Match`/`No_Match` · `Exact`/`Non_Exact` · matched address · `x,y` · TIGER line id · side | benchmark `Public_AR_Current` (id 4), pinned explicitly | **T1 · T2 · T3 · T4 · T5 · T6 · T7 · T8.** The **JSON endpoint carries no match-type field at all**; only the batch CSV form does, for the identical address and identical coordinates. **No `Access-Control-Allow-Origin` header on any endpoint** — not browser-direct. `No_Match` on **6.3 %** of addresses drawn from California's own assessor frame |

**Why the parcel layer is the entry point and the geocoder is the fallback** is argued in §2.3 and measured
in §4.4–§4.7. In one line: the geocoder returns a **street** position, the statute asks about a **parcel**,
and the two disagree on the flood answer 6.7 % of the time — with the geocoder's best qualifier attached to
every dangerous disagreement.

### 3.2 The statutory hazard rows

| # | Role | Authority | URL | Fields used | Vintage | The trap |
|---|---|---|---|---|---|---|
| 1 | **Special flood hazard area** | Cal OES, republishing FEMA DFIRM content | `https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/FEMA_Flood_Hazard_Areas/FeatureServer/3` | `FLD_ZONE` · `SFHA_TF` · `ZONE_SUBTY` · `DFIRM_ID` | **none published at any level** | **T23 · T24 · T25 · T26.** 70,856 polygons. `FLD_ZONE='X'` is **two answers** separated only by `ZONE_SUBTY`. `sr` is **3310**, not 102100. `DFIRM_ID` covers **56 of 58 counties — San Francisco (06075) and Sutter (06101) have no panel at all**, so every address in those two counties gets *no published map*, never *no risk*. The layer id is **`/3`**, and this service has exactly one layer |
| 2 | **Area of potential flooding — dam failure** (Gov. Code §8589.5) | California Division of Safety of Dams, via Cal OES | `https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/DSOD_Approved_Inundation_Boundaries_View/FeatureServer/0` | `DamName` · `Scenario` · `LoadingScn` · `HazardCl` · `PubDate` · `NID` | `PubDate` **2019-04-30 → 2022-07-25** | **T16 · T17 · T18.** 1,155 polygons over **767 distinct dams** — a point can sit inside several, across six scenarios and two loadings (`Sunny Day` 1,105 · `Storm Induced` 50). A sibling service with the **same schema** carries 1,039 polygons in `sr` 4269 at layer id **`/7`**. **DSOD covers state-jurisdiction dams only** — federal dams are absent, so "no polygon" is not "no dam upstream" |
| 3a | **Fire hazard severity zone — state responsibility area** | CAL FIRE / Office of the State Fire Marshal | `https://services1.arcgis.com/jUJYIo9tSA7EHvfZ/arcgis/rest/services/FHSZSRA_23_3/FeatureServer/0` | `FHSZ` · `FHSZ_Description` · `SRA` | **stated in the layer** — *"map dated September 29, 2023, as adopted on January 31, 2024 and implemented on April 1, 2024"* | **T21 · T22.** 18,423 polygons, three classes (Moderate 4,188 · High 5,824 · Very High 8,411). Three **superseded** FHSZ surfaces are still live and public, and the one named *"FHSZ FOR REAL ESTATE INSPECTIONS"* is the worst of them |
| 3b | **Fire hazard severity zone — local responsibility area** | CAL FIRE / OSFM | `https://services1.arcgis.com/jUJYIo9tSA7EHvfZ/arcgis/rest/services/FHSALRA25_v1_All/FeatureServer/0` | `FHSZ` · `FHSZ_Description` · `SRA` | **stated in the layer** — *"map dated March 24, 2025"* | **T19 · T20 · T25.** 9,752 polygons and a **fourth class the SRA layer lacks — `NonWildland` (1,954)**, a mapped determination of *no* wildland hazard, which is not the same as unmapped. The service URL is misspelled **`FHSALRA25`** while the layer inside is `FHSZLRA25`; the title-derived URL **404s**. `sr` **3310** |
| 4 | **Wildland area / responsibility area** (PRC §4125) | CAL FIRE | `https://services1.arcgis.com/jUJYIo9tSA7EHvfZ/arcgis/rest/services/State_Responsibility_Area/FeatureServer/0` | `SRA` | **stated in the layer** — *"SRA26_1 … SRA status as of April 1st, 2026"* | **T22.** 20,499 polygons tessellating California into **SRA 6,505 · LRA 3,451 · FRA 10,543**. Its vintage (2026-04-01) is **three years newer than the SRA fire-zone layer's (2023-09-29)** — print both dates and never infer one from the other |
| 5 | **Earthquake fault zone** (PRC §2622) | California Geological Survey | `https://services.gis.ca.gov/arcgis/rest/services/GeoscientificInformation/Fault_Lines/MapServer/4` | `FAULT_ZONE` · `Zone_Name` | **none published** | **T30.** 547 regulatory zones. The fields are `FAULT_ZONE` and `Zone_Name` — **not** `ZONE`/`NAME` — and a wrong field name returns a **generic HTTP 400 with an empty `details` array**, indistinguishable from a server fault. Sublayers `/0`–`/3` are fault **traces** by age, not zones; `/5` is a scale group; `/6` duplicates `/4` |
| 6a | **Seismic hazard zone — liquefaction** (PRC §2696) | California Geological Survey | `https://services.gis.ca.gov/arcgis/rest/services/GeoscientificInformation/Liquefaction/MapServer/0` **and** `.../MapServer/4` (*Unevaluated Areas*) | `/0` carries **no attributes at all** — inside/outside is the only answer. `/4`: `MAPNAME_1` | **none published** | **T27 · T28.** The zone layer is **738 polygons covering the Bay Area and Southern California only** — Sacramento is outside its extent. The companion **Unevaluated Areas** layer is **statewide and 3.8× larger (2,806)**. Outside the zone means *either* cleared *or* never looked at, and only the second layer tells you which. On `/4` the OID is **`OBJECTID_1`** with a decoy `OBJECTID` of type Double beside it |
| 6b | **Seismic hazard zone — earthquake-induced landslide** (PRC §2696) | — | **none** | — | — | **T29. Absent.** Not published as a standalone layer. Only the 38-polygon **overlap** with the liquefaction zone is served. The pane renders **empty with this citation** |

### 3.3 Sources considered and rejected — the finding is part of the product

| Source | Why it was considered | Why it is not bound |
|---|---|---|
| **ASCE Hazard Tool** (`ascehazardtool.org`) — ASCE 7-22 design wind speed | The scaffold's fourth peril was wind, and this is the nearest thing California has to a wind hazard statement | **T15.** A keyless request to the documented API host returns **the tool's own single-page-app HTML shell under HTTP 200**, not data; the tool's API requires a key. A keyed third-party call is barred outright by the on-prem boundary. **Wind is dropped** |
| **ATC Hazards by Location API** | The obvious keyless alternative to ASCE | **T15.** `api.hazards.atcouncil.org` — **HTTP 000, connection could not be established.** The public site answers; the API host does not |
| **FEMA National Risk Index — `SWND` strong wind** | A national multi-peril index that does carry a wind lane | **T15.** Tract geometry, not a hazard zone — **no boundary, therefore no margin**. And it does not discriminate: across 9,106 California tracts it is `Very Low` **8,391** times, `Relatively Low` 688, `Relatively Moderate` 24, `No Rating` 3. Nothing above *Relatively Moderate* anywhere in the state |
| **FEMA National Flood Hazard Layer** at `hazards.fema.gov` | The federal source of record for row 1 | **T33.** The host **resets the TLS handshake before it completes**, on every path including static ZIP downloads. And it disqualifies itself on sovereignty regardless: it is a live external call from inside a bank's perimeter with no bulk path. The Cal OES republication (row 1) is California-operated and carries the same DFIRM schema |
| **CAL FIRE `fhsz24_5` — "FHSZ FOR REAL ESTATE INSPECTIONS"** | Its name makes it look purpose-built for exactly this app | **T21.** Its **LRA half is the 2007–2011 recommendation**, superseded across every local jurisdiction by the March 2025 adopted maps. The most plausibly-named surface is the most wrong one |
| **CGS `MS58_LandslideSusceptibility_Classes`** and the CGS landslide inventories | Candidates to fill row 6b | **T29.** A raster **susceptibility model** and **inventories of past failures** are different objects from a regulatory Zone of Required Investigation. Neither is a substitute. Row 6b renders empty |
| **Cal OES `CA_CensusTracts_2023`** | The richest demographic surface in open California | Not needed — this app has no denominator and no population. Recorded so the omission reads as a decision |

### 3.4 On-prem viability — the sovereignty question, per layer

The category runs behind a bank's perimeter. A source that needs a key, or that can only be answered by a
live call out of the customer's network, disqualifies itself. This app is the hardest case in the category
because its entry point is an *address*, which is inherently a lookup.

| Layer | Bulk path | Verdict |
|---|---|---|
| CAL FIRE FHSZ LRA 2025 · responsibility areas SRA26_1 | `capabilities: Query,**Extract**` → `createReplica` | ✅ |
| CAL FIRE FHSZ SRA 2023 | `Query` only — 18,423 rows, 10 pages at 2,000 | ✅ via ingest |
| Cal OES flood `/3` · DSOD inundation | `Query` only — 70,856 and 1,155 rows | ✅ via ingest |
| CGS Alquist-Priolo `/4` · liquefaction `/0` and `/4` | 547 · 738 · 2,806 polygons — trivially small | ✅ page once and store |
| **Assessor parcels** | **`Map,Query,Data` — no `Extract`.** 13,132,910 rows at 1,500/page is **8,755 pages against a measured 10 % HTTP-500 rate**, and the content is **LightBox-originated with no redistribution licence stated** | ⚠ **the open question.** For a demo the app queries the live service by address and by geometry (CORS-open, preflight 200). For an on-prem deployment the parcel layer must come from the customer's own county assessor feed or a licensed LightBox extract — **named in the deployment, not assumed** |
| **Census geocoder** | Not an on-prem service at all, and **no CORS header** so a browser cannot call it directly either | ⚠ **the second open question.** Its substrate *is* downloadable — the TIGER address-range files are open and unauthenticated (`tl_2024_06033_addrfeat.zip`, HTTP 200, 1,266,502 bytes) — so a **self-hosted geocoder over TIGER address ranges inside the perimeter** is the on-prem answer. It is named here rather than discovered during a deployment, and it inherits every interpolation limitation measured in §4.6 |
| ASCE wind · FEMA NFHL host | none | ⛔ **disqualified** (§3.3) |

## 4. Verify

Everything below is **literal terminal output**, not a summary. Probed **2026-08-18** on a Windows/Git-Bash
terminal (`curl 8.18.0`, schannel TLS) except where a block is marked `[2026-08-16]`, which is the date the
shared California hazard substrate was probed with the same method and the same seven steps; those blocks
are reproduced here in full so that this file stands alone.

Traps are numbered **T1 … T34** and cited from §2, §3, §5 and §6.

Method: identity (`objectIdFieldName`, geometry type, wkid) · count **and** ids · the real page size (ask
above `maxRecordCount` and use what comes back) · whether each field is populated · value shape · extent in
EPSG:4326 · CORS **probed with an `Origin` header**; plus two questions this app owns — **does the geocoder
carry a match qualifier**, and **does the answer change when the basis changes**.

---

### 4.1 The geocoder — the field the design depended on is not on the endpoint an app would call

```
$ curl -s -G "https://geocoding.geo.census.gov/geocoder/locations/onelineaddress" \
    --data-urlencode "address=3320 Springs St, Nice, CA 95464" \
    --data-urlencode "benchmark=Public_AR_Current" --data-urlencode "format=json"

{"result":{"input":{"address":{"address":"3320 Springs St, Nice, CA 95464"},"benchmark":{"isDefault":true,"benchmarkDescription":"Public Address Ranges - Current Benchmark","id":"4","benchmarkName":"Public_AR_Current"}},"addressMatches":[{"tigerLine":{"side":"L","tigerLineId":"635490702"},"coordinates":{"x":-122.849212941947,"y":39.124471959611},"addressComponents":{"zip":"95464","streetName":"SPRINGE","preType":"","city":"NICE","preDirection":"","suffixDirection":"","fromAddress":"3320","state":"CA","suffixType":"ST","toAddress":"3398","suffixQualifier":"","preQualifier":""},"matchedAddress":"3320 SPRINGE ST, NICE, CA, 95464"}]}}
HTTP 200
```

The same address, the same benchmark, through the **batch** endpoint:

```
$ cat addr.csv
1,3320 Springs St,Nice,CA,95464
2,1315 10th Street,Sacramento,CA,95814
3,2001 Diamond Blvd,Concord,CA,94520
4,9999 Nowhere Rd,Nice,CA,95464

$ curl -s --form addressFile=@addr.csv --form benchmark=Public_AR_Current \
    "https://geocoding.geo.census.gov/geocoder/locations/addressbatch"

"1","3320 Springs St, Nice, CA, 95464","Match","Non_Exact","3320 SPRINGE ST, NICE, CA, 95464","-122.849212941947,39.124471959611","635490702","L"
"2","1315 10th Street, Sacramento, CA, 95814","Match","Exact","1315 10TH ST, SACRAMENTO, CA, 95814","-121.494922223965,38.576774215284","133323757","L"
"3","2001 Diamond Blvd, Concord, CA, 94520","Match","Exact","2001 DIAMOND BLVD, CONCORD, CA, 94520","-122.057379560589,37.973260518335","192053544","R"
"4","9999 Nowhere Rd, Nice, CA, 95464","No_Match"
HTTP 200
```

> **T1 — the endpoint a live app would call is exactly the one that withholds the qualifier.** Identical
> address, identical coordinates (`-122.849212941947, 39.124471959611`), identical TIGER line id
> (`635490702`), identical side (`L`) — and the JSON `onelineaddress` response contains **no match-type
> field of any kind**, while the batch CSV response reports **`Match` / `Non_Exact`**. The address the
> reader typed (*Springs St*) is not the address that was matched (*SPRINGE ST*), and the JSON form gives
> no hint of it. **A design whose confidence claim rests on match quality must call the batch endpoint,
> even for a single address.** A one-row CSV works:

```
$ cat one.csv
1,3320 Springs St,Nice,CA,95464

$ curl -s --form addressFile=@one.csv --form benchmark=Public_AR_Current \
    "https://geocoding.geo.census.gov/geocoder/locations/addressbatch"
"1","3320 Springs St, Nice, CA, 95464","Match","Non_Exact","3320 SPRINGE ST, NICE, CA, 95464","-122.849212941947,39.124471959611","635490702","L"

$ curl -s --form addressFile=@one.csv --form benchmark=Public_AR_Current --form vintage=Current_Current \
    "https://geocoding.geo.census.gov/geocoder/geographies/addressbatch"
"1","3320 Springs St, Nice, CA, 95464","Match","Non_Exact","3320 SPRINGE ST, NICE, CA, 95464","-122.849212941947,39.124471959611","635490702","L","06","033","000502","1031"
```

### 4.2 The benchmark catalogue advertises two defaults, and one of them errors

```
$ curl -s "https://geocoding.geo.census.gov/geocoder/benchmarks"
{"benchmarks":[{"isDefault":true,"benchmarkDescription":"Public Address Ranges - Current Benchmark","id":"4","benchmarkName":"Public_AR_Current"},{"isDefault":false,"benchmarkDescription":"Public Address Ranges - ACS2025 Benchmark","id":"8","benchmarkName":"Public_AR_ACS2025"},{"isDefault":true,"benchmarkDescription":"Public Address Ranges - LUCA Benchmark","id":"11","benchmarkName":"Public_AR_LUCA"},{"isDefault":false,"benchmarkDescription":"Public Address Ranges - Census 2020 Benchmark","id":"2020","benchmarkName":"Public_AR_Census2020"}]}
HTTP 200
```

```
--- Public_AR_LUCA ---
<p>While attempting to geocode your batch input, an error occurred validating and processing the parameters that were provided. </p> <p>Please validate the benchmark, vintage (if this is a geographies batch geocode request), and addressFile parameter values that are being used and retry your batch geocode request. </p> <p>More information and documentation (available in HTML and PDF formats) about the Census Geocoder and how to use it can be found here: <a href='https://geocoding.geo.census.gov/geocoder/'>https://geocoding.geo.census.gov/geocoder/</a>
```

> **T2 — two benchmarks both report `isDefault: true`, and one of them returns an HTML error page under
> HTTP 200.** `Public_AR_Current` (id 4) and `Public_AR_LUCA` (id 11) both claim to be the default;
> `Public_AR_LUCA` fails on the batch endpoint with a **200-status HTML page**, so a client that checks the
> status code and parses the first CSV field gets a silent nothing. **Always pass the benchmark
> explicitly** — `parcel-locate` pins `Public_AR_Current` in its props and never relies on the default.

### 4.3 The benchmark moves the pin — up to 200 m on one address

```
--- Public_AR_Current ---
"1","3320 Springs St, Nice, CA, 95464","Match","Non_Exact","3320 SPRINGE ST, NICE, CA, 95464","-122.849212941947,39.124471959611","635490702","L"
"3","2001 Diamond Blvd, Concord, CA, 94520","Match","Exact","2001 DIAMOND BLVD, CONCORD, CA, 94520","-122.057379560589,37.973260518335","192053544","R"
--- Public_AR_ACS2025 ---
"1","3320 Springs St, Nice, CA, 95464","Match","Non_Exact","3320 SPRINGE ST, NICE, CA, 95464","-122.849212941947,39.124471959611","635490702","L"
"3","2001 Diamond Blvd, Concord, CA, 94520","Match","Exact","2001 DIAMOND BLVD, CONCORD, CA, 94520","-122.057379560589,37.973260518335","192053544","R"
--- Public_AR_Census2020 ---
"1","3320 Springs St, Nice, CA, 95464","Match","Non_Exact","3320 SPRINGE ST, NICE, CA, 95464","-122.849263121434,39.12436628349","636415151","L"
"3","2001 Diamond Blvd, Concord, CA, 94520","Match","Exact","2001 DIAMOND BLVD, CONCORD, CA, 94520","-122.058645519302,37.974755261304","192053540","R"
```

```
Nice    Current vs Census2020: 12.5 m
Concord Current vs Census2020: 199.8 m
```

Across the full 1,200-address sample of §4.6, with both benchmarks run over the same file:

```
matched by both benchmarks: 1123
  same verdict                                  1123
  flood verdict CHANGES with the benchmark         0
  not matched by both                             77
  coordinate drift Current vs Census2020 (m): median 0.0  p90 6.1  p99 51.1  max 169.7  >50m: 12
```

> **T3 — the benchmark is part of the answer's provenance, and it moves the pin.** One address moved
> **199.8 m** and picked up a different TIGER line id. Across 1,123 addresses the drift is median 0.0 m but
> **p99 51.1 m and max 169.7 m, with 12 addresses moving more than 50 m**. Honest negative result: in this
> sample the drift changed **no** flood verdict — record that, and do not generalise it. The rule that
> follows is not "the benchmark does not matter"; it is **print the benchmark, pin it, and never let it
> vary between the screen and the export**.

### 4.4 CORS — the geocoder is not browser-direct at all

```
$ curl -s -o /dev/null -D - -H "Origin: http://localhost:8041" -G \
    "https://geocoding.geo.census.gov/geocoder/locations/onelineaddress" --data-urlencode "address=..." ...
HTTP/1.1 200

$ curl -s -o /dev/null -D - -H "Origin: http://localhost:8041" \
    --form addressFile=@one.csv --form benchmark=Public_AR_Current \
    "https://geocoding.geo.census.gov/geocoder/locations/addressbatch"
HTTP/1.1 200

$ curl -s -o /dev/null -D - -X OPTIONS -H "Origin: http://localhost:8041" \
    -H "Access-Control-Request-Method: POST" -H "Access-Control-Request-Headers: content-type" \
    "https://geocoding.geo.census.gov/geocoder/locations/addressbatch"
HTTP/1.0 200 OK
```

> **T4 — every geocoder response is a 200 with no `Access-Control-Allow-Origin` header whatsoever.** GET,
> POST and the OPTIONS preflight all succeed at the transport layer and all omit the header, so a browser
> blocks the response. The geocoder cannot be called from the page. Combined with the sovereignty boundary
> — a live external call from inside a bank's perimeter — this is the second reason the geocoder is a
> fallback rather than the entry point, and the reason §3.4 names a self-hosted geocoder over the open
> TIGER address-range files as the on-prem path:

```
https://www2.census.gov/geo/tiger/TIGER2024/ADDRFEAT/tl_2024_06033_addrfeat.zip  HTTP 200  len=1266502
https://www2.census.gov/geo/tiger/TIGER2024/ADDRFEAT/tl_2024_06067_addrfeat.zip  HTTP 200  len=5581524
https://www2.census.gov/geo/tiger/TIGER2024/ADDR/tl_2024_06033_addr.zip          HTTP 200  len=188616
```

### 4.5 The statewide assessor parcel layer

```
### PROBE  https://gis.water.ca.gov/arcgis/rest/services/Planning/i15_Parcels_Assessor_Lightbox/MapServer/0
-- 1. IDENTITY -------------------------------------------------
{
 "name": "i15_Parcels_Assessor_Lightbox",
 "type": "Feature Layer",
 "objectIdField": null,
 "geometryType": "esriGeometryPolygon",
 "maxRecordCount": 1500,
 "capabilities": "Map,Query,Data",
 "copyrightText": "Originator of these data is LightBox",
 "minScale": 80000,
 "maxScale": 0
}
sr: {'wkid': 102100, 'latestWkid': 3857, ...}
fields:
    OBJECTID                     OID          OBJECTID
    PARCEL_APN                   String       PARCEL_APN
    FIPS_CODE                    String       COUNTYNAME
    PARCEL_DMP_ID                String       TAXAPN
    LOCATION_ID                  String       SITE_ADDR
    STATENAME                    String       SITE_CITY
    COUNTYNAME                   String       COUNTYNAME
    TAXAPN                       String       TAXAPN
    SITE_ADDR                    String       SITE_ADDR
    SITE_CITY                    String       SITE_CITY
    SITE_STATE                   String       SITE_STATE
    SITE_ZIP                     String       SITE_ZIP
    SITE_PLUS_4                  String       SITE_PLUS_4
    SITE_UNIT_PREFIX             String       SITE_UNIT_PREFIX
    SITE_UNIT_NUMBER             String       SITE_UNIT_NUMBER
    SITE_HOUSE_NUMBER            String       SITE_HOUSE_NUMBER
    SITE_DIRECTION               String       SITE_DIRECTION
    SITE_STREET_NAME             String       SITE_STREET_NAME
    SITE_MODE                    String       SITE_MODE
    SITE_QUADRANT                String       SITE_QUADRANT
    SITE_CARRIER_CODE            Double       SHAPE.STLength()
    LATITUDE                     Double       LATITUDE
    LONGITUDE                    Double       LONGITUDE
    SHAPE                        Geometry     SHAPE
    SHAPE.STArea()               Double       SHAPE.STArea()
    SHAPE.STLength()             Double       SHAPE.STLength()

-- 2. COUNT ----------------------------------------------------
{"count":13132910}

-- 4/5. WHAT outFields=* ACTUALLY RETURNS ----------------------
{"attributes":{"OBJECTID":2207326,"PARCEL_APN":"00301617","COUNTYNAME":"LAKE","TAXAPN":"003-016-170-000",
 "SITE_ADDR":"2222 E STATE HWY 20","SITE_CITY":"NICE","SITE_STATE":"CA","SITE_ZIP":"95464",
 "SITE_PLUS_4":"","SITE_UNIT_PREFIX":"","SITE_UNIT_NUMBER":"","SITE_HOUSE_NUMBER":"2222",
 "SITE_DIRECTION":"E","SITE_STREET_NAME":"STATE HWY 20","SITE_MODE":"","SITE_QUADRANT":"",
 "LATITUDE":39.174685,"LONGITUDE":-122.954713,
 "SHAPE.STArea()":27922.1876092,"SHAPE.STLength()":681.1555760909654}}
objectIdFieldName = None

-- the five fields the layer document lists and the service refuses ------
$ ...&outFields=FIPS_CODE,STATENAME,LOCATION_ID,PARCEL_DMP_ID
{"error":{"code":500,"message":"Error performing query operation","details":[]}}

-- 7. CORS (Origin: http://localhost:8041) ---------------------
  GET      HTTP/1.1 200 OK
           Access-Control-Allow-Origin: http://localhost:8041
           Access-Control-Allow-Credentials: true
  OPTIONS  HTTP/1.1 200 OK
           Access-Control-Allow-Methods: GET,HEAD,POST,OPTIONS
           Access-Control-Allow-Origin: http://localhost:8041
           Access-Control-Allow-Private-Network: true
```

> **T10 — the layer document lists 27 fields; `outFields=*` returns 20, and the alias table is offset by
> two.** `FIPS_CODE` is aliased **`COUNTYNAME`**, `PARCEL_DMP_ID` is aliased **`TAXAPN`**, `LOCATION_ID` is
> aliased **`SITE_ADDR`**, `STATENAME` is aliased **`SITE_CITY`** and `SITE_CARRIER_CODE` — a `Double` — is
> aliased **`SHAPE.STLength()`**. Five of the six phantoms carry another real field's *name* as their
> alias, so **any code that resolves fields by alias binds the wrong column**, and any code that requests a
> phantom by name gets **HTTP 500 with an empty `details`**. Bind by name, from the list `outFields=*`
> actually returns.
>
> **T12 — `objectIdFieldName` is `null` in the layer document *and* in the query response**, while a field
> named `OBJECTID` of type `OID` exists. The directional rule applies: on a service you did not publish,
> never assume the OID; here it must be read from the field list rather than from `objectIdFieldName`, and
> the layer is bound **read-only**.
>
> **T13 — `minScale: 80000`.** The parcel layer does not draw above 1:80,000. Every pane and the hero must
> open inside that scale on resolve, or the reader sees an empty parcel layer and concludes there is no
> parcel.
>
> **T14 — licence.** `copyrightText: "Originator of these data is LightBox"`; the AGOL item
> (`338578a8200142c69e3af3eef86a2918`, owner `gis_data_admin@DWR`, created 2023-02-08, **modified
> 2025-12-09**, public) carries `accessInformation: "Originator of these data is LightBox."` and a
> `licenseInfo` that speaks only about projection. DWR *"makes no warranties or guarantees — either
> expressed or implied — as to the completeness, accuracy, or correctness of the data."* **No
> redistribution right is stated**, and `capabilities` has no `Extract`. §3.4 names this as an open
> deployment question rather than assuming it away.

**The service fails intermittently, and the failure looks like an answer.**

```
$ for i in 1 2 3; do curl -s -G ".../MapServer/0/query" \
      --data-urlencode "where=SITE_CITY='NICE' AND SITE_ADDR LIKE '3320%'" \
      --data-urlencode "returnCountOnly=true" --data-urlencode "f=json"; echo; done
{"count":5}
{"error":{"code":500,"message":"Error performing query operation","details":[]}}
{"count":5}

$ # the same query, twenty times
identical query x20 -> ok=18  error500=2
```

> **T9 — the parcel service returns HTTP 500 on roughly one request in ten, non-deterministically.**
> Measured: **2 of 20 identical requests** on a 13.1-million-row layer. A client that maps a 500 to *"no
> parcel found"* silently downgrades the reading from **parcel basis** to **point basis** — the exact
> degradation §4.6 shows is worth 6.7 % of flood verdicts. `parcel-locate` retries six times with backoff
> and, if it still fails, says **"the parcel service did not answer"** rather than "no parcel".
>
> **T11 — clause order changed the outcome in the same session.** `SITE_ADDR LIKE '3320%' AND
> SITE_CITY='NICE'` returned a 500 where `SITE_CITY='NICE' AND SITE_ADDR LIKE '3320%'` returned
> `{"count":5}`; on re-test both forms succeed. It is the same intermittent failure as T9 seen through a
> different query, and it is recorded because it is exactly the observation that tempts a builder into a
> superstitious "fix" — reordering clauses — instead of a retry.

### 4.6 The measurement that changed the design — street point versus parcel

**Sample.** Every parcel in a 0.09° × 0.08° box over Concord and Walnut Creek, Contra Costa County
(−122.07, 37.94 → −121.98, 38.02) that carries a site address — 4,000 fetched, **1,200 drawn at random with
a fixed seed (20260818)** and geocoded through the batch endpoint. Hazard polygons pulled in full for the
same box (flood 170, fire LRA 12, fire SRA 4). Point-in-polygon and polygon-intersect computed exactly,
locally, against ungeneralised geometry; distances in a **local azimuthal-equidistant projection centred on
each parcel**.

```
sample parcels geocoded      : 1200
match type distribution      : {'Exact': 985, 'Non_Exact': 139, 'No_Match': 76}

geocoded point vs its own parcel:
   point OUTSIDE its own parcel       1067
   point inside its own parcel          57
   distance from point to parcel (m): median 7.3  p90 73.4  p99 170.2  max 232.4

flood   agree 1049   DISAGREE  75   (6.7% of matched addresses)
fire    agree 1124   DISAGREE   0   (0.0% of matched addresses)

first 12 disagreements  (peril, address, city, matchtype, POINT verdict, PARCEL verdict, pt-to-parcel m):
   ('flood', '2007 OLIVERA RD APT C', 'CONCORD', 'Non_Exact', 'SFHA AO', [], 81.5)
   ('flood', '3100 JUSTIN WAY',       'CONCORD', 'Exact',     None,      ['SFHA AE'], 4.6)
   ('flood', '1224 DAVIS AVE',        'CONCORD', 'Exact',     None,      ['SFHA AO'], 0.0)
   ('flood', '2015 OLIVERA RD APT C', 'CONCORD', 'Non_Exact', 'SFHA AO', [], 40.7)
   ('flood', '1218 CRAIG DR',         'CONCORD', 'Exact',     None,      ['SFHA AO'], 39.0)
   ('flood', '1255 HALE DR',          'CONCORD', 'Exact',     'SFHA AO', [], 114.6)
   ('flood', '3791 SAINT PETER CT',   'CONCORD', 'Exact',     'SFHA AE', ['SFHA AO'], 37.3)
   ('flood', '2219 GEHRINGER DR',     'CONCORD', 'Exact',     None,      ['SFHA AE'], 3.4)
   ('flood', '1207 DAVIS AVE',        'CONCORD', 'Exact',     None,      ['SFHA AO'], 2.4)
   ('flood', '2213 GEHRINGER DR',     'CONCORD', 'Exact',     None,      ['SFHA AE'], 3.7)
   ('flood', '2071 OLIVERA RD APT A', 'CONCORD', 'Non_Exact', 'SFHA AO', [], 76.1)
   ('flood', '3407 REITZ DR',         'CONCORD', 'Exact',     None,      ['SFHA AO'], 59.3)

disagreements by match type: Counter({'Non_Exact': 44, 'Exact': 31})

  point says IN, parcel says NOT IN (OVER-warns)   50
  point says NOT IN, parcel says IN  (UNDER-warns) 21
  both IN, different zone class                     4

  of the 31 Exact-match disagreements: {'under': 21, 'over': 6, 'class': 4}
```

> **T5 — the geocoder cannot find 1 address in 16 that California's own assessor publishes.** `No_Match` on
> **76 of 1,200 (6.3 %)** — and these are not typed by a member of the public; they are the `SITE_ADDR`
> values from the assessor frame itself. The app's *unresolved* state is not an edge case.
>
> **T6 — 94.9 % of matched addresses geocode outside their own parcel.** 1,067 of 1,124; median **7.3 m**,
> p90 **73.4 m**, p99 **170.2 m**, max **232.4 m**. These are interpolations along a street centreline's
> address ranges, and a parcel in this sample is typically 15–40 m across.
>
> **T7 — `Exact` is not a proxy for a correct verdict, and the direction of the error where the qualifier
> looks best is the dangerous one.** The flood answer differs between the street point and the parcel on
> **75 of 1,124 (6.7 %)** addresses. **31 of those 75 carry `Exact`** — and **all 21 under-warning cases
> (point: not in a special flood hazard area; parcel: in one) are `Exact`.** Not one under-warning case is
> flagged `Non_Exact`. A design that greys the sheet on `Non_Exact` and trusts it on `Exact` would have
> presented every one of the 21 dangerous readings at full confidence. **The basis must be the parcel;
> match quality qualifies the basis, never the verdict.** Note also `1224 DAVIS AVE`: the point is *inside*
> its parcel (0.0 m) and still disagrees, because the parcel intersects the zone where the point does not —
> which is precisely the statutory *"any portion of a property"* rule producing a different answer from a
> point.
>
> **T8 — the disagreement is peril-specific, so a single confidence rule across the sheet would be wrong
> in both directions.** Flood **6.7 %**, wildfire **0.0 %** on the same 1,124 addresses — because the
> fire-hazard polygons here are far coarser than a suburban parcel while the flood polygons follow a creek
> corridor at parcel scale. The margin, not a global confidence flag, is what tells a reader which rows are
> sensitive to the basis.

### 4.7 The margin — measured, and it has three states

Same box, the first 400 sampled parcels, against the full special-flood-hazard union (103 SFHA polygons ·
67 non-SFHA polygons in the box).

```
SFHA polygons 103  non-SFHA 67
parcels intersecting an SFHA  -> margin to the SFHA edge    n=  35  median     0.0 m  p10   0.0  p90    21.6  min   0.0
parcels outside every SFHA    -> margin to the nearest SFHA n= 365  median   355.7 m  p10  71.5  p90   892.9  min   0.5
parcels IN an SFHA whose margin to the edge is < 50 m : 35 of 35 (100.0%)
parcels OUT of every SFHA within 50 m of one          : 22 of 365 (6.0%)

parcels touching an SFHA          : 35
  boundary CROSSES the parcel     : 29
  parcel wholly inside the SFHA   : 6    median margin to the zone edge 24.5 m  (min 4.0  max 37.4)
```

> **T34 — the margin is three states, not one number, and the most common state has no number in it.**
> **29 of the 35 parcels that touch a special flood hazard area are straddled by the boundary** — the line
> runs through the property, the statutory rule resolves that to **IN**, and a "distance to the edge" of
> 0 m would read as a margin rather than as the ambiguity it is. Six are wholly inside, at a median
> **24.5 m** from the edge. Of the 365 wholly outside, **6.0 % are within 50 m of a special flood hazard
> area**, median separation **355.7 m**. §2.5 is written against these four states, not against the
> scaffold's single one.

**Degree space is not an acceptable shortcut, measured on the same sample.**

```
DEGREE-SPACE vs GEODESIC (naive deg*111320 at lat 37.98): n=370  median error 2.6%  max 26.7%
  worked example: 1 degree of longitude at lat 37.98 = 87745.3 m, not 111320 m (a 26.9% overstatement)
```

> **T32 — a degree-space distance overstates by a median 2.6 % and a maximum 26.7 % on this sample.** One
> degree of longitude at 37.98 °N is **87,745 m**, not 111,320 m. Every margin is computed in a local
> azimuthal-equidistant projection centred on the parcel.

### 4.8 Wind — the peril California does not publish

```
$ curl -s "https://api-hazard.asce.org/api/asce7-22/windspeed?lat=38.5816&lng=-121.4944&riskCategory=II&siteClass=C"
<!DOCTYPE html><html lang="en"><head><meta charSet="utf-8"/><meta name="viewport" content="width=device-width, initial-scale=1"/><link rel="stylesheet" href="/_next/static/css/59fe0e3fbb8b6005.css" data-precedence="next"/>...
HTTP 200

$ curl -s "https://api.hazards.atcouncil.org/public/v1/wind?lat=38.5816&lng=-121.4944&riskCategory=II&siteClass=C&edition=asce7-22"
HTTP 000

https://api-hazard.asce.org/                                    HTTP 307  ct=text/html; charset=utf-8
https://asce7hazardtool.online/api/                             HTTP 301  ct=text/html; charset=UTF-8
https://ascehazardtool.org/api/hazard?lat=38.5816&lng=-121.4944 HTTP 404  ct=text/html
https://hazards.atcouncil.org/                                  HTTP 200  ct=text/html
```

```
$ ...National_Risk_Index_Census_Tracts/FeatureServer/0/query?where=STATEABBRV='CA'
    &groupByFieldsForStatistics=SWND_RISKR&outStatistics=[{"statisticType":"count",...}]
[(8391, 'Very Low'), (688, 'Relatively Low'), (24, 'Relatively Moderate'), (3, 'No Rating')]

$ ...&where=TRACTFIPS='06067000400'&outFields=SWND_RISKR,SWND_EALT,HRCN_RISKR,TRND_RISKR
{"SWND_RISKR":"Very Low","SWND_EALT":105.45792761469882,"HRCN_RISKR":"Not Applicable","TRND_RISKR":"Very Low", ...}
```

> **T15 — California publishes no wind hazard zone, and the wind lane disqualifies itself three ways.**
> The ASCE Hazard Tool's API host answers a keyless data request with **the tool's own single-page-app HTML
> shell under HTTP 200** — the API needs a key, which the on-prem boundary bars outright. The ATC
> alternative's API host is **unreachable (HTTP 000)**. And the only wind surface that *is* reachable is a
> national index's tract-level rating, which has **no hazard boundary at all** — so there is nothing to be
> near, and this app's whole novelty is a distance to a boundary. It also fails to discriminate: **8,391 of
> 9,106 California tracts are `Very Low`, and nothing anywhere in the state exceeds `Relatively
> Moderate`**. Wind is dropped from the row set. Its slot goes to dam-failure inundation, which is
> statutory, is a polygon, and is one of the six rows the disclosure form actually asks about.

### 4.9 The worked sheet — one real parcel, end to end

The address is the one carried in a real executed 2024 California Natural Hazard Disclosure report:
**3320 Springs St, Nice, Lake County, APN 032-052-480-000**.

```
$ ...i15_Parcels_Assessor_Lightbox/MapServer/0/query?where=TAXAPN='032-052-480-000'&outFields=...
{"features":[{"attributes":{"OBJECTID":2212022,"TAXAPN":"032-052-480-000","SITE_ADDR":"3320 SPRINGE ST",
  "SITE_CITY":"NICE","LATITUDE":39.124647,"LONGITUDE":-122.84937}}]}

parcel area 1291 m2 / perimeter 155 m / centroid -122.849383, 39.124652
census street point vs parcel centroid: 23.7 m
census street point inside the parcel? False   distance to the parcel edge: 4.7 m
```

```
PARCEL  032-052-480-000  3320 SPRINGE ST, NICE

FLOOD  Cal OES FEMA_Flood_Hazard_Areas /3
   verdict on parcel : NO POLYGON AT THIS PARCEL
   nearest different : 267.0 m  {'FLD_ZONE': 'X', 'ZONE_SUBTY': '0.2 Percent Annual Chance Flood Hazard', 'SFHA_TF': 'F', 'DFIRM_ID': '06033C'}

DAM    DSOD approved inundation /0
   verdict on parcel : NO POLYGON AT THIS PARCEL
   nearest different : 4349.1 m  {'DamName': 'Lake County Sanitation District 2', 'Scenario': 'Scenario1', 'LoadingScn': 'Sunny Day', 'HazardCl': 'High', 'PubDate': 1596672000000}

FIRE   CAL FIRE FHSZ SRA 2023-09-29
   verdict on parcel : [{'FHSZ': 3, 'FHSZ_Description': 'Very High', 'SRA': 'SRA'}]
   nearest different : 2076.6 m  {'FHSZ': 2, 'FHSZ_Description': 'High', 'SRA': 'SRA'}

FIRE   CAL FIRE FHSZ LRA 2025-03-24
   verdict on parcel : NO POLYGON AT THIS PARCEL
   nearest different : 159.9 m  {'FHSZ': 3, 'FHSZ_Description': 'Very High', 'SRA': 'LRA'}

WILD   CAL FIRE Responsibility Area SRA26_1 (2026-04-01)
   verdict on parcel : [{'SRA': 'SRA'}]
   nearest different : 159.9 m  {'SRA': 'LRA'}

FAULT  CGS Alquist-Priolo EFZ
   verdict on parcel : NO POLYGON AT THIS PARCEL
   nearest different : (none within 0.05 deg of the parcel)

LIQ    CGS Liquefaction ZoRI
   verdict on parcel : NO POLYGON AT THIS PARCEL
   nearest different : (none within 0.05 deg of the parcel)

LIQ?   CGS Unevaluated Areas
   verdict on parcel : [{'MAPNAME_1': ' '}, {'MAPNAME_1': ' '}]
   nearest different : (none within 0.05 deg of the parcel)
```

**Three things this one run establishes, and they are the app's whole case.**

1. **The pipeline reproduces a real statutory document.** The executed 2024 report for this APN answers
   *IN* a mapped High/Very High fire hazard severity zone. The probe returns **SRA · Very High** on the
   parcel, from the current adopted map. The app is not inventing a verdict; it is re-deriving a statutory
   one from the published source, and it can print the map date the report could not.
2. **The street point is outside the parcel by 4.7 m**, on a 1,291 m² lot. At this address that does not
   change the answer. At 21 addresses in §4.6 it did, in the dangerous direction, with `Exact` attached.
3. **Two rows say *not mapped* rather than *no risk*, and the liquefaction row says it with a published
   polygon.** The parcel falls inside a CGS **Unevaluated Area** — the state has published geometry to say
   it has not evaluated that ground. And two rows are separated by only **159.9 m**: the parcel is in the
   state responsibility area, and the local responsibility area — with its own separate fire map, its own
   separate class set and a vintage 18 months newer — begins 160 m away. That is exactly the margin this
   app exists to print, and no product in the benchmark set prints it.

### 4.10 The statutory hazard layers, probed

*Blocks marked `[2026-08-16]` are the shared California hazard-substrate probe, reproduced literally so
this file stands alone. Blocks with no marker were probed 2026-08-18 for this recipe.*

#### Row 1 — special flood hazard area `[2026-08-16]`

```
### PROBE  https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/FEMA_Flood_Hazard_Areas/FeatureServer/3
-- 1. IDENTITY -------------------------------------------------
  {"name": "Flood Hazard Areas", "type": "Feature Layer", "objectIdField": "OBJECTID", "geometryType": "esriGeometryPolygon", "maxRecordCount": 2000, "capabilities": "Query", "sr": 3310, "supportsPagination": true}
  fields (20):
    OBJECTID  DFIRM_ID  VERSION_ID  FLD_AR_ID  STUDY_TYP  FLD_ZONE  ZONE_SUBTY  SFHA_TF
    STATIC_BFE  V_DATUM  DEPTH  LEN_UNIT  VELOCITY  VEL_UNIT  DUAL_ZONE  SOURCE_CIT
    GFID  esri_symbology  Shape__Area  Shape__Length
-- 2. COUNT vs IDS ---------------------------------------------
  count : {"count": 70856}
  ids   : objectIdFieldName="OBJECTID" len=70856
-- 3. REAL PAGE SIZE (asked 50000) -----------------------------
  returned=2000  exceededTransferLimit=True
-- 4. FIELD POPULATION -----------------------------------------
  FLD_ZONE / SFHA_TF / ZONE_SUBTY / DFIRM_ID   non-null: {"count": 70856} each
-- 5. VALUE SHAPE (grouped counts) -----------------------------
  FLD_ZONE    distinct=8   [('X',37738),('AE',21155),('A',7277),('AO',2498),('VE',1383),('AH',778),('A99',24),('V',3)]
  SFHA_TF     distinct=2   [('F',37737),('T',33119)]
  ZONE_SUBTY  distinct=28  [('0.2 Percent Annual Chance Flood Hazard',59110),('Area of Minimal Flood Hazard',6257),
                            ('Floodway',2474),('Area With Reduced Flood Risk Due To Levee',856),
                            ('1 Percent Depth Less Than 1 Foot',809),('1 Percent Future Conditions',660), ...]
  DFIRM_ID    distinct=66  [('06027C',9062),('06067C',4097),('06073C',4012),('06037C',3925),('06111C',3193), ...]
-- 6. EXTENT (outSR=4326) --------------------------------------
  {"xmin": -124.50980645527285, "ymin": 32.42255479898717, "xmax": -113.49785968534945, "ymax": 41.98828506137611, "spatialReference": {"wkid": 4326, "latestWkid": 4326}}
-- 7. CORS (Origin: http://localhost:8041, FULL preflight) ------
  GET     HTTP 200  Access-Control-Allow-Origin: *
  OPTIONS HTTP 200  Access-Control-Allow-Origin: *   Allow-Headers: Content-Type, Authorization, X-Esri-Authorization

=== the 66 DFIRM_IDs, county FIPS extracted ===
CA counties present : 56 of 58
CA counties ABSENT  : 06075 (San Francisco) - 06101 (Sutter)
non-CA panels crossing the line: 04012 04015 04027 (AZ) - 32003 32005 32023 32031 (NV) - 41015 (OR)
```

> **T23 — `FLD_ZONE='X'` is two different answers.** `ZONE_SUBTY` separates *0.2 Percent Annual Chance
> Flood Hazard* (the shaded 500-year fringe, 59,110 rows across all classes) from *Area of Minimal Flood
> Hazard* (6,257). Both are "analysed and found low"; they are not the same statement, and merging them in
> a legend loses the 0.2 % band — which is itself a *"close to a different answer"* reading, and the state
> the worked parcel in §4.9 sits 267 m from.
>
> **T24 — `SFHA_TF` is not a boolean.** On this surface it is `'T'`/`'F'`; on the national Esri
> republication of the same schema it takes four values — `'T'`, `'F'`, `'U'` and the literal **string
> `'None'`** — so `SFHA_TF <> 'F'` selects undetermined and unknown areas as if they were special flood
> hazard areas. Test `SFHA_TF = 'T'` explicitly, on every surface.
>
> **T25 — the layer's own `sr` is 3310 (California Albers), not 102100.** `Shape__Area` is therefore real
> m², and **every request for map geometry must pass `outSR=4326`**. The fire LRA layer (row 3b) is the
> same. Two of the eight bound layers are natively 3310; the rest are 102100.
>
> **T26 — `DFIRM_ID` is the coverage key, and two California counties have no panel at all.** 66 distinct
> panels cover **56 of 58 counties**; **San Francisco (06075) and Sutter (06101) are absent entirely.** For
> every address in those two counties row 1 is *no published map*, permanently — not *no risk*, and not an
> error. A county-level check off `DFIRM_ID` is cheap, exact, and catches what a point-in-polygon test
> cannot.

#### Row 2 — dam-failure inundation

```
### PROBE  https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/DSOD_Approved_Inundation_Boundaries_View/FeatureServer/0
-- 1. IDENTITY -------------------------------------------------
  {"name": "Approved_InnundationBoundaries", "type": "Feature Layer", "objectIdField": "OBJECTID", "geometryType": "esriGeometryPolygon", "maxRecordCount": 2000, "capabilities": "Query"}
  sr: 3857     description: (empty)     copyrightText: (empty)
  fields:
    OBJECTID  OID       NID        String   StateID  String   DamName  String
    FailedStr String    Scenario   String   LoadingScn String  PubDate  Date
    HazardCl  String    Shape_Leng Double   Shape__Area Double  Shape__Length Double
-- 2. COUNT ----------------------------------------------------
  {"count":1155}
-- 5. VALUE SHAPE ----------------------------------------------
  Scenario    [{'n':1076,'Scenario':'Scenario1'},{'n':53,'Scenario':'Scenario2'},{'n':20,'Scenario':'Scenario3'},
               {'n':4,'Scenario':'Scenario4'},{'n':1,'Scenario':'Scenario5'},{'n':1,'Scenario':'Scenario6'}]
  LoadingScn  [{'n':1105,'LoadingScn':'Sunny Day'},{'n':50,'LoadingScn':'Storm Induced'}]
  HazardCl    [{'n':581,'HazardCl':'High'},{'n':458,'HazardCl':'Extremely High'},
               {'n':110,'HazardCl':'Significant'},{'n':6,'HazardCl':'Low'}]
  FailedStr   [SaddleDam1 87, Outlet1 11, Spillway2 7, SaddleDam3 9, ... 'SaddleDamB','SaddleDamO', ...]
  distinct DamName : {"count":767}
-- PubDate range -----------------------------------------------
  {"mn":1556582400000,"mx":1658707200000,"n":1155}      # 2019-04-30 .. 2022-07-25
-- 7. CORS (Origin: http://localhost:8041) ---------------------
  HTTP/1.1 200 OK
  Access-Control-Allow-Origin: *
  Access-Control-Allow-Headers: Content-Type, Authorization, X-Esri-Authorization

### the sibling surface - same schema, different everything else
### PROBE  .../Dam_Failure_Inundation_Boundaries_State_Jurisdiction/FeatureServer/7
  {"name": "Dam Failure Inundation Boundaries (State Jurisdiction)", "objectIdField": "OBJECTID",
   "geometryType": "esriGeometryPolygon", "maxRecordCount": 2000, "capabilities": "Query"}
  sr: 4269
  fields: OBJECTID NID StateID DamName FailedStr Scenario LoadingScn PubDate HazardCl ...
  {"count":1039}
```

> **T16 — two live inundation surfaces share a schema and agree about nothing else.** 1,155 polygons in
> `sr` 3857 at layer id `/0`, and 1,039 polygons in `sr` **4269** at layer id **`/7`**. The layer id is
> never `/0` on the second one. Bind one, by endpoint and layer id together, and print which.
>
> **T17 — one point can be inside several inundation polygons, and the statutory answer is still binary.**
> 1,155 polygons over **767 distinct dams**, across six scenarios and two loading conditions (*Sunny Day*
> 1,105 · *Storm Induced* 50). The statutory row asks whether the property is in *an area of potential
> flooding shown on an inundation map* — so the answer is IN if any approved polygon covers the parcel, and
> the sheet **names the dam, the scenario and the loading** rather than counting polygons. A count would
> read as a severity.
>
> **T18 — the layer covers state-jurisdiction dams only, and it carries no `copyrightText` and no
> description to say so.** `PubDate` spans **2019-04-30 to 2022-07-25**, which is the vintage the sheet
> prints. Federal dams (Corps of Engineers, Bureau of Reclamation) are **not** in this dataset, so "no
> polygon here" means *no state-jurisdiction dam inundation map covers this parcel* — which the row says in
> those words, and never as "no dam upstream".

#### Rows 3a / 3b — fire hazard severity zones `[2026-08-16]`

```
### PROBE  https://services1.arcgis.com/jUJYIo9tSA7EHvfZ/arcgis/rest/services/FHSZSRA_23_3/FeatureServer/0
-- 1. IDENTITY -------------------------------------------------
  {"name": "FHSZSRA_23_3", "type": "Feature Layer", "objectIdField": null, "geometryType": "esriGeometryPolygon", "maxRecordCount": 2000, "capabilities": "Query", "sr": 102100, "supportsPagination": true}
  description: Fire Hazard Severity Zone classes from the map dated September 29, 2023, as adopted on January 31, 2024 and implemented on April 1, 2024
  copyrightText: Datasets from numerous sources were used in the modeling process.
  fields (6):
    OBJECTID  OID          OBJECTID
    SRA       String       SRA
    FHSZ      SmallInteger FHSZ
    FHSZ_Description String  FHSZ_Description
    Shape__Area Double     Shape__Area
    Shape__Length Double   Shape__Length
-- 2. COUNT vs IDS ---------------------------------------------
  count : {"count": 18423}       ids : objectIdFieldName='OBJECTID' len=18423
-- 3. REAL PAGE SIZE (asked 50000) -----------------------------
  returned=18423  exceededTransferLimit=None
-- 5. VALUE SHAPE (distinct) -----------------------------------
  FHSZ             distinct=3  [3, 1, 2]
  FHSZ_Description distinct=3  ["High", "Moderate", "Very High"]
  SRA              distinct=1  ["SRA"]
-- 6. EXTENT (outSR=4326) --------------------------------------
  {"xmin": -124.40695555254788, "ymin": 32.55115359848307, "xmax": -116.0027027124435, "ymax": 42.00928506106803}

SRA-2023   {'High': 5824, 'Moderate': 4188, 'Very High': 8411}
```

```
=== service name resolution ===
FHSALRA25_v1_All     -> [(0, 'FHSZLRA25_v1_All')]
FHSZLRA25_v1_All     -> ERR Invalid URL

### PROBE  https://services1.arcgis.com/jUJYIo9tSA7EHvfZ/arcgis/rest/services/FHSALRA25_v1_All/FeatureServer/0
-- 1. IDENTITY -------------------------------------------------
  {"name": "FHSZLRA25_v1_All", "type": "Feature Layer", "objectIdField": null, "geometryType": "esriGeometryPolygon", "maxRecordCount": 2000, "capabilities": "Query,Extract", "sr": 3310, "supportsPagination": true}
  description: Fire Hazard Severity Zone classes from the map dated March 24, 2025
-- 2. COUNT vs IDS ---------------------------------------------
  count : {"count": 9752}        ids : objectIdFieldName='OBJECTID' len=9752
-- 5. VALUE SHAPE (distinct) -----------------------------------
  FHSZ_Description distinct=4  ["High", "Moderate", "NonWildland", "Very High"]
  SRA              distinct=1  ["LRA"]
-- 7. CORS (Origin: http://localhost:8041) ----------------------
  GET  HTTP/1.1 200 OK   Access-Control-Allow-Origin: *
  OPTIONS preflight HTTP/1.1 200 OK   Access-Control-Allow-Origin: *

LRA-2025   {'High': 2049, 'Moderate': 4741, 'NonWildland': 1954, 'Very High': 1008}
```

```
=== AGOL item metadata for the surfaces that are STILL LIVE and SUPERSEDED ===
  title   : fhsz24_1_DEP | owner: prefire.calfire | created 2024-04-02 | modified 2024-04-05
  snippet : ... SRA as effective April 1, 2024 and FHSZ in Local Responsibility Area (LRA) as recommended
            from 2007-2011. It is intended as a temporary, interim dataset pending th
  title   : Fire Hazard Severity Zones for Real Estate Inspections | owner: prefire.calfire
  snippet : ... SRA, effective April 1st 2024. It also displays recommended Fire Hazard Severity Zones in
            the Local Responsibility Area (LRA) from 2007-2011.  For Real Estate

### PROBE  .../fhsz24_5/FeatureServer/0      ("FHSZ FOR REAL ESTATE INSPECTIONS")
  count : {"count": 21157}
  FHSZ_7Class distinct=7 ["Reclassified LRA High","Reclassified LRA Moderate","Reclassified LRA Very High",
                          "Recommended LRA Very High","SRA High","SRA Moderate","SRA Very High"]
### PROBE  https://services.gis.ca.gov/arcgis/rest/services/Environment/Fire_Severity_Zones/MapServer
  SUBLAYERS: [{"id": 0, "name": "State Responsibility Areas (2007), Severity"},
              {"id": 1, "name": "Local Responsibility Areas (2011)"}, ...]
```

> **T19 — the service URL is misspelled `FHSALRA25` (FHS-A) while the layer inside is `FHSZLRA25` (FHS-Z).**
> The intuitive URL — the one the AGOL item *title* gives you — **404s with `Invalid URL`**. Anyone deriving
> the endpoint from the title concludes the layer does not exist.
>
> **T20 — the LRA layer has a fourth class the SRA layer does not: `NonWildland` (1,954 polygons).**
> `NonWildland` is a **mapped determination of no wildland hazard** — it is not the same as "outside the
> zone layer" (unmapped), and collapsing the two loses exactly the distinction a disclosure depends on. A
> renderer or filter built on the SRA's three-value scheme drops or mis-colours 1,954 LRA polygons. This app
> renders `NonWildland` as **analysed, found non-wildland**, in the *outside* colour with its own label.
>
> **T21 — three live FHSZ surfaces are superseded, and the most plausibly-named one is the worst trap.**
> `fhsz24_5` is titled **"FHSZ FOR REAL ESTATE INSPECTIONS"** — it could not look more purpose-built for
> this app — and its **LRA half is the 2007–2011 recommendation**, superseded by the March 2025 adopted
> maps across every local jurisdiction. `fhsz24_1` is marked `_DEP` in its item title and calls itself
> *"temporary, interim"*, yet serves happily and anonymously under the undecorated URL with nothing in the
> service response saying so. And `services.gis.ca.gov/.../Fire_Severity_Zones` is the **2007 SRA / 2011
> LRA** map. **Bind by endpoint, never by title, and print the vintage.** The one useful thing on
> `fhsz24_5` is `FHSZ_7Class`, which separates *"Recommended LRA"* (proposed by the state) from
> *"Reclassified LRA"* (locally adopted) — the distinction that decides whether a zone has legal effect;
> it is recorded here as an unmet need rather than bound, because its underlying LRA map is stale.
>
> **The current statewide fire picture is the union of two services** — 18,423 SRA + 9,752 LRA =
> **28,175 polygons**, two vintages, two class schemes. **There is no single current statewide FHSZ layer**,
> which is precisely why rows 3a and 3b are two rows on this sheet rather than one.

#### Row 4 — the wildland / responsibility area

```
### PROBE  https://services1.arcgis.com/jUJYIo9tSA7EHvfZ/arcgis/rest/services/State_Responsibility_Area/FeatureServer/0
-- 1. IDENTITY -------------------------------------------------
  {"name": "Responsibility Areas", "type": "Feature Layer", "objectIdField": "OBJECTID", "geometryType": "esriGeometryPolygon", "maxRecordCount": 2000, "capabilities": "Query,Extract"}
  sr: 3857
  description: This dataset (SRA26_1) represents SRA status as of April 1st, 2026. Changes from SRA25_2
    include those approved by the Board of Forestry during the SRA 5-Year Review, from acquisitions and
    disposals of federal lands transmitted through the yearly California Wildfire Coordinating Group (CWCG)
    Direct Protection Area (DPA) agreement process, from city annexations and de-annexations, from changes in c
  copyrightText: Numerous federal agencies have provided data that help us to identify FRA lands
    (BLM, U.S. Forest Service, National Park Service, U.S. Fish and Wildlife Service, Bureau of Indian Affairs).
  fields: OBJECTID (OID) - SRA (String) - Shape__Area - Shape__Length
-- 2. COUNT ----------------------------------------------------
  {"count":20499}
-- 5. VALUE SHAPE ----------------------------------------------
  [{"n":6505,"SRA":"SRA"},{"n":3451,"SRA":"LRA"},{"n":10543,"SRA":"FRA"}]
-- 7. CORS -----------------------------------------------------
  HTTP/1.1 200 OK   Access-Control-Allow-Origin: *
```

> **T22 — the responsibility-area map and the fire-severity map are different vintages of overlapping
> questions, and neither may be inferred from the other.** This layer is **`SRA26_1`, status as of
> 2026-04-01**; the SRA fire-severity layer that classifies the same ground is *"the map dated September
> 29, 2023"*. Three years apart. A parcel can be in the state responsibility area today and sit outside the
> 2023 fire-severity surface, or the reverse. The sheet therefore prints **two dates on two rows** and
> never derives row 4 from row 3a. This layer is a complete statewide tessellation — SRA 6,505 · LRA 3,451
> · FRA 10,543 — so *"outside every polygon"* is not a state it can produce, which makes it the one row on
> the sheet that always has an answer.

#### Row 5 — the earthquake fault zone `[2026-08-16]`

```
### PROBE  https://services.gis.ca.gov/arcgis/rest/services/GeoscientificInformation/Fault_Lines/MapServer/4
-- 1. IDENTITY -------------------------------------------------
  {"name": "Earthquake Fault Zone of Required Investigation  ", "type": "Feature Layer", "objectIdField": null, "geometryType": "esriGeometryPolygon", "maxRecordCount": 1000, "capabilities": "Map,Query,Data", "sr": 102100, "supportsPagination": true}
  description: The Alquist-Priolo Earthquake Fault Zoning Act was passed in 1972 to mitigate the hazard of surface faulting to structures for human occupancy. This state law was a direct result of the 1971 San Fernando Earthquake...
  copyrightText: California Department of Conservation (http://www.conservation.ca.gov/cgs/rghm/ap/Pages/Index.aspx)
  fields (6):
    OBJECTID     OID     OBJECTID
    Shape        Geometry
    FAULT_ZONE   String  FAULT_ZONE
    Zone_Name    String  Zone_Name
    Shape_Length Double  Shape_Length
    Shape_Area   Double  Shape_Area
-- 2. COUNT vs IDS ---------------------------------------------
  count : {"count": 547}        ids : objectIdFieldName='OBJECTID' len=547
-- 4. FIELD POPULATION (guessing the field names) --------------
  ZONE   non-null: {"error": {"code": 400, "message": "Failed to execute query.", "details": []}}
  NAME   non-null: {"error": {"code": 400, "message": "Failed to execute query.", "details": []}}
-- 6. EXTENT (outSR=4326) --------------------------------------
  {"xmin": -124.21960128509276, "ymin": 32.66158588866355, "xmax": -115.35615179687774, "ymax": 42.00376668502807}
-- 7. CORS (Origin: http://localhost:8041) ----------------------
  GET  HTTP/1.1 200 OK   Access-Control-Allow-Origin: http://localhost:8041
  OPTIONS preflight HTTP/1.1 403 Forbidden

=== Fault_Lines MapServer sublayers ===
  0  Historic Fault      1  Holocene Fault     2  Late Quaternary Fault
  3  Quaternary Fault    4  Earthquake Fault Zone of Required Investigation
  5  < 1:24000           6  Earthquake Fault Zone of Required Investigation
```

> **T30 — the fields are `FAULT_ZONE` and `Zone_Name`, not `ZONE`/`NAME`, and a wrong field name is
> indistinguishable from a server fault.** A guessed field returns **`{"code": 400, "message": "Failed to
> execute query.", "details": []}`** — a generic 400 with an *empty* details array, not an "Invalid field"
> message. `Zone_Name` is mixed case; `FAULT_ZONE` is upper. Sublayers `/0`–`/3` are fault **traces** by
> age, which are **not** the regulatory zone; `/5` is a scale-break group; `/6` duplicates `/4`. Bind `/4`.
> The layer *name* also carries trailing whitespace.

#### Row 6a — the seismic hazard zone, and the polygon around what was never looked at `[2026-08-16]`

```
### PROBE  https://services.gis.ca.gov/arcgis/rest/services/GeoscientificInformation/Liquefaction/MapServer/0
-- 1. IDENTITY -------------------------------------------------
  {"name": "Liquefaction Zone of Required Investigation ", "type": "Feature Layer", "objectIdField": null, "geometryType": "esriGeometryPolygon", "maxRecordCount": 1000, "capabilities": "Map,Query,Data", "sr": 102100, "supportsPagination": true}
  description: This zone is an official regulatory zone delineating areas within which permits to construct buildings for human occupancy must be conditioned onsite-specific evaluations & mitigation for liquefaction hazard of foundation materials according to state law (Public Resources Code Section 2690 et seq.).
  copyrightText: California Geological Survey
  fields (5):  Shape - Id (Integer) - OBJECTID (OID) - Shape_Length - Shape_Area
-- 2. COUNT vs IDS ---------------------------------------------
  count : {"count": 738}        ids : objectIdFieldName='OBJECTID' len=738
-- 6. EXTENT (outSR=4326) --------------------------------------
  {"xmin": -122.51298366991878, "ymin": 33.386762099702544, "xmax": -117.12587580743622, "ymax": 37.89828456726748}
-- 7. CORS -----------------------------------------------------
  GET HTTP/1.1 200 OK  Access-Control-Allow-Origin: http://localhost:8041
  OPTIONS preflight HTTP/1.1 403 Forbidden

### PROBE  .../GeoscientificInformation/Liquefaction/MapServer/4
  {"name": "Unevaluated Areas", "maxRecordCount": 1000, "sr": 102100}
  fields (14):
    Shape  OBJECTID(Double)  FID_baq_po  FID_SHMP_Q  AREA_12_13  PERIMETER_  MAPNAME_1
    LONGITUDE1  LATITUDE_S  Shape_Leng  Shape_Area  ID1  OBJECTID_1(OID)  Shape_Length
  count : {"count": 2806}      ids : objectIdFieldName='OBJECTID_1' len=2806
  extent: {"xmin": -124.40960480064318, "ymin": 32.53416176939605, "xmax": -114.13122341076767, "ymax": 42.00952431944735}

=== per-sublayer counts ===
  /0 Liquefaction Zone of Required Investigation   -> 738
  /1 (scale group)                                 -> {"error":{"code":400,"message":"Invalid or missing input parameters."}}
  /2 Liquefaction Zone of Required Investigation   -> 738
  /3 Liquefaction And Landslide Overlap Areas      -> 38
  /4 Unevaluated Areas                             -> 2806
  /5 (scale group)                                 -> {"error":{"code":400,"message":"Invalid or missing input parameters."}}
```

> **T27 — the OID on `/4` is `OBJECTID_1`, and the column literally named `OBJECTID` is a `Double` that is
> not the OID.** `objectIdFieldName` is `null` in the layer document and **`OBJECTID_1`** in the query
> response, with a decoy beside it. Selecting or joining on `OBJECTID` highlights the wrong polygon,
> silently. Read `objectIdFieldName` from the `/query` response, per layer, every time.
>
> **T28 — the regulatory zone covers only the mapped quadrangles, and the extent proves it.** The
> liquefaction zone's extent is **−122.51 … −117.13, 33.39 … 37.90** — the Bay Area and Southern California
> only; **Sacramento (−121.49, 38.58) is outside it**. The companion *Unevaluated Areas* layer is
> **statewide and 3.8× larger (2,806 vs 738)**. So *"not in a liquefaction zone"* means **either** the state
> evaluated the ground and cleared it **or** the state has never looked — and the zone layer alone cannot
> tell you which. Row 6a therefore queries **both** layers and reports three states. `/0` carries **no
> attributes at all** (`Id` is a placeholder integer): no zone name, no quadrangle, no adoption date. `/1`
> and `/5` are scale-break groups that 400 on `/query`; `/0` and `/2` are the same 738 zones at two scale
> bands.

#### Row 6b — absent, and the pane says so `[2026-08-16]`

```
=== CGS_Earthquake_Hazard_Zones folder (gis.conservation.ca.gov) ===
   CGS_Earthquake_Hazard_Zones/SHP_Fault_Traces MapServer     <- the only service in the folder

=== the only landslide-zone geometry published ===
  Liquefaction/MapServer/3  "Liquefaction And Landslide Overlap Areas"  -> 38 polygons
```

> **T29 — the earthquake-induced landslide Zone of Required Investigation is not published as a standalone
> layer in the open California catalogue.** The Seismic Hazards Mapping Act creates two zones; only the
> liquefaction zone and the **38-polygon intersection of the two** are served. The
> `CGS_Earthquake_Hazard_Zones` folder contains exactly one service and it is fault traces. The nearby
> `MS58_LandslideSusceptibility_Classes` is a **raster susceptibility model, not a regulatory zone**, and
> the `LandslideInventory_DC1..DC3` services are **inventories of past failures**, not zones. **None is a
> substitute.** Row 6b renders empty with this citation, and is never filled.

### 4.11 CORS and the deployment posture

Probed **with** an `Origin` header, per host.

| Host | GET | OPTIONS preflight | Delivery |
|---|---|---|---|
| `services.arcgis.com` (Cal OES flood, DSOD dam) | `Access-Control-Allow-Origin: *` | **200**, `*` | browser-direct, any headers |
| `services1.arcgis.com` (CAL FIRE fire zones, responsibility areas) | `*` | **200**, `*` | browser-direct, any headers |
| `services.gis.ca.gov` (CGS fault zones, liquefaction) | echoes the Origin | **403 Forbidden** | browser-direct **for simple GETs only** — a custom header triggers a preflight that fails |
| `gis.water.ca.gov` (assessor parcels) | echoes the Origin | **200**, with `Allow-Private-Network` | browser-direct |
| `geocoding.geo.census.gov` | **no `Access-Control-Allow-Origin` header at all** | 200, no header | **not browser-callable** (T4) |
| `hazards.fema.gov` | — | — | **TLS reset before handshake completes** — disqualified (T33) |

> **T33 — the federal flood host resets the TLS handshake, on every path, including static downloads.**
> `curl` exits 35 in ~0.3 s after the TCP connection is made: *"Recv failure: Connection was reset …
> schannel: failed to receive handshake, SSL/TLS connection failed."* It takes down the REST root, the map
> service centre **and every static `.zip`**, so "download it instead" is not an escape. It is a WAF posture
> against non-browser clients rather than a dead service. Under the sovereignty boundary it is disqualified
> regardless: a live external call from a bank's perimeter with no bulk path. The Cal OES republication of
> the same DFIRM schema is California-operated and is what row 1 binds.
>
> **T31 — two of the eight bound hosts fail their OPTIONS preflight while answering a simple GET.**
> `services.gis.ca.gov` returns **403** on preflight. Rows 5 and 6a therefore must be fetched with **no
> custom headers of any kind** — no `Authorization`, no `X-Requested-With`, no custom content type — or the
> browser blocks a request the server would have answered.

## 5. Build steps

**Path: the React `<StrataApp>` path** — an `AppLayout` (§2.6) over a `layers.json` (§3), rendered by
`<StrataApp config={AppLayout} registry={…} context={{ store, maplibregl, config }}>` with one shared
`store`. Not the house vanilla pattern: this app needs the shared store that makes **one** `filter`
connection isolate the parcel on **eight** maps, the `connections` bus that carries the signature loop, and
the app-local widget registry that delivers `parcel-locate`. Every widget is a registry key and every config
key appears in the component manifest, except `parcel-locate`, which is declared under the freestyle escape
hatch in §2.10.

**5.1 — Scaffold.** `/new-app` with the §2.2 silhouette and the §2.8 `ThemeSpec`. One page, `type: "fixed"`,
app-shell `header`, no footer, no splash. Install and confirm a clean build before any data is bound.

**5.2 — Bind the layers.** `/add-data` each §3 service as an `ArcGISFeatureLayer`
(`layerType: "ArcGISFeatureLayer"`, `source.kind: "arcgis-feature"`), in this draw order, bottom to top:

```
sra  ->  fhsz-lra  ->  fhsz-sra  ->  liq-unevaluated  ->  liq-zone  ->  ap-zone
     ->  dam  ->  flood  ->  parcel
```

The parcel is on top and always drawn — it is the reader's own property and must never be under a hazard
fill. Set `refreshIntervalSeconds: 86400` on the eight hazard layers and **not** on the parcel layer (a
parcel refresh mid-reading would move the answer under the reader). Request **`outSR=4326` everywhere** —
`flood` and `fhsz-lra` are natively **3310** (T25). Bind `dam` at `/0` on the 1,155-polygon surface and
record which of the two you chose (T16). Bind `fhsz-lra` at the **misspelled** service path
`FHSALRA25_v1_All` (T19). Bind `ap-zone` at `/4`, not `/0`–`/3` (T30). Bind `liq-zone` at `/0` **and**
`liq-unevaluated` at `/4` — row 6a needs both (T28).

**5.3 — Author the symbology as genuine ESRI `drawingInfo`.** `uniqueValue` renderers on the class field of
each layer, using the §2.8 hexes at **alpha 40/255** with a 0.75 pt casing. Four rules:

- `fhsz-lra` needs **four** classes, not three — `NonWildland` is a mapped determination, not an absence
  (T20). It renders in the *analysed, outside* colour with its own label, never in the *no map* ochre.
- `flood` classes on `FLD_ZONE` **and** `SFHA_TF` together, with `ZONE_SUBTY` splitting `X` into the shaded
  0.2 % band and minimal-hazard (T23). Never on `STUDY_TYP` or on `ZONE_SUBTY` string equality alone.
- `liq-unevaluated` renders in the *no published map* ochre. It is the one layer whose meaning **is** the
  absence of a determination.
- **No hatched fill.** Non-solid ESRI fill styles compile to solid on this stack, so the conventional
  cartographic mark for "no data" is unavailable; the ochre carries a legend label written as a sentence
  instead (§2.8).

**5.4 — Author the popups as genuine ESRI `popupInfo`.** One per layer, each naming its own class field, its
own vintage string verbatim from §3.2, and its own attribution. The flood and seismic popups must say
**"no effective date is published on this service"** rather than borrowing the republication timestamp — the
item's `created`/`modified` are the republication, not the map (§3.2). The parcel popup carries `TAXAPN`,
`SITE_ADDR`, area in m² and the basis line.

**5.5 — Ship `parcel-locate`** (§2.10) and register it app-locally over the default registry. Its resolve
sequence, in order, is the app:

1. **Parcel by address.** Query the parcel layer on `SITE_CITY` and `SITE_ADDR`, **retrying up to six times
   with backoff** — the service 500s on about one request in ten (T9) and a 500 must never be read as "no
   parcel". Read the OID from the field list, not from `objectIdFieldName`, which is null (T12). Request
   only fields that `outFields=*` actually returns — five listed fields 500 on query (T10).
2. **Parcel by point**, if the address is ambiguous or the reader dragged the pin: the same layer, queried
   by geometry with `spatialRel=esriSpatialRelIntersects`.
3. **Geocoder fallback**, only if 1 and 2 find nothing: **the batch endpoint with a one-row CSV** (T1),
   `benchmark=Public_AR_Current` passed explicitly (T2). This is a **server-side** call — the endpoint sends
   no CORS header, so a browser cannot make it (T4); in an on-prem deployment it is the self-hosted
   geocoder named in §3.4.
4. **Unresolved.** `No_Match`, or a parcel service that never answered: the sheet says which of the two, and
   **no row is answered**.
5. **Classify.** For each row, query its layer with the **parcel polygon** (or the point) and
   `spatialRel=esriSpatialRelIntersects`. Row 6a queries two layers. Row 6b is skipped and rendered from its
   `absentNote`.
6. **Measure the margin.** Fetch every polygon of that row's layer within `marginMaxKm` of the parcel,
   project both into a **local azimuthal-equidistant CRS centred on the parcel**, and take the shortest
   distance to a polygon of a *different* class. Emit one of the four states of §2.5 — *the boundary crosses
   this parcel* · *inside, N m from the edge* · *outside, nearest N m* · *no published map*. **Never in
   degree space** (T32).
7. **Publish.** Emit `filterChange` (isolate the parcel), `featureSelect` (fly, flash, deep-link) and
   `recordsChange` (the eight rows). One gesture, twenty-one connections, eight maps.

**5.6 — Set the resolve viewpoint inside the parcel layer's scale window.** `minScale` on the parcel layer
is **80000** (T13): the hero and every pane must land at a scale finer than 1:80,000 on resolve, or the
reader sees hazard polygons with no parcel and concludes the parcel was not found.

**5.7 — Wire the twenty-one connections of §2.7 exactly.** Three specific things, each of which is a shipped-code
constraint rather than a preference:

- the pane buttons use **`filter` with an explicit `where: null`**, never `zoomTo` — a `buttonClick` payload
  has no `oids`, and an empty `oids` is a *release* that would clear the selection (G5);
- the deep link is driven from **`featureSelect`**, never from `recordsChange` — the URL-param dispatcher
  reads `value`/`where`/`oids` and a `recordsChange` payload has none of them, so it would write an empty
  parameter (G6);
- **do not author** `map → featureSelect`, `map → extentChange`, or an inset-click wire. The map widget
  emits nothing (G3); those connections would look wired and do nothing.

**5.8 — Compose the export.** `print` produces the one-page PDF. It must carry, in this order: the address as
typed, the **basis** in the words of §2.3, the eight statutory rows in statutory order with class, margin
state, margin and map date, the two *no published map* rows in the statute's own wording, the landslide
row's absent note with its citation, every layer's attribution, the benchmark if the geocoder was used, and
the §2.6 disclaimer verbatim. **The PDF and the sheet panel render from the same records** — never from two
code paths.

**5.9 — Delete nothing on unload, and log nothing.** No address in local storage, no address in the URL (the
deep link carries the parcel object id only), no analytics event carrying an address. This is boundary 14 and
it is a build step, not a policy note.

---

## 6. Verify the app

Beyond the generic build gate, this app is verified against the things it specifically claims. Every
threshold below comes from §4, so a failure is a real regression rather than a taste dispute.

**The basis, which is the app's whole integrity**

- [ ] The basis line is visible **before** any row is read, in the sheet, and it says one of exactly three
      things: *parcel*, *point (street-interpolated)*, *unresolved*.
- [ ] A **point-basis** reading greys and captions **every** margin on the sheet and in the PDF. No margin
      is ever printed at full weight on a point basis.
- [ ] An **unresolved** address answers **no row**. The eight rows read *not answered*, not *no*.
- [ ] A parcel-service **HTTP 500** produces *"the parcel service did not answer"*, never *"no parcel
      found"* and never a silent downgrade to point basis (T9). Force it: hammer the query until a 500
      lands — measured at ~10 %.
- [ ] The three §4.1 fixtures resolve as recorded: `3320 Springs St, Nice` → parcel `032-052-480-000`;
      `1315 10th Street, Sacramento` → `Exact`; `9999 Nowhere Rd, Nice` → **unresolved**.

**The numbers**

- [ ] The worked sheet of §4.9 reproduces **exactly**: fire SRA `Very High` with a 2,076.6 m margin to
      `High`; fire LRA *no polygon* with a 159.9 m margin; flood *no polygon* with 267.0 m to the 0.2 %
      band; dam *no polygon* with 4,349.1 m to `Lake County Sanitation District 2`; responsibility area
      `SRA` with 159.9 m to `LRA`; fault and liquefaction *nothing within 5 km*; liquefaction
      **unevaluated**.
- [ ] Every margin is computed in a projected or geodesic frame. Regression test: assert that a
      degree-space computation of the §4.9 flood margin (which would read ~2.6 % to 26.7 % high) is **not**
      what the app prints (T32).
- [ ] A **straddled** parcel prints *"the boundary crosses this parcel"* and **no distance** — this is the
      most common in-zone case (29 of 35 measured, T34).
- [ ] Dragging the pin changes **every** row, the basis line, and the URL parameter, in one frame.

**Data honesty**

- [ ] *No published map*, *analysed and outside*, and *in a mapped zone* are **visibly different states** in
      the data, on every pane, in every legend, in the sheet, in every popup and in the PDF — never one
      grey "other".
- [ ] Row **6b renders empty with its citation**. No susceptibility raster and no landslide inventory has
      crept in (T29).
- [ ] The **liquefaction** row distinguishes *unevaluated* from *outside the zone* (T28). Test with a
      Sacramento address, which lies outside the zone layer's extent entirely.
- [ ] Every address in **San Francisco or Sutter county** returns *no published map* on row 1, with the
      reason — not an error and not *no risk* (T26).
- [ ] `NonWildland` renders as **analysed, found non-wildland**, in the *outside* colour with its own
      label — never in the *no map* ochre and never dropped (T20).
- [ ] Each row prints **its own** map date. Rows 3a and 4 print **different** dates (2023-09-29 and
      2026-04-01) and neither is derived from the other (T22). Rows 1, 5 and 6a print *"no effective date
      is published on this service"*.
- [ ] The fire rows are bound to `FHSZSRA_23_3` and `FHSALRA25_v1_All` — **not** to `fhsz24_5`, `fhsz24_1`
      or `Fire_Severity_Zones`. Assert the layer's own `description` string on every build (T21).
- [ ] Published class codes appear verbatim — `AE`, `AO`, `Very High`, `NonWildland`, `SRA`, `FRA` — never
      re-worded, never translated.

**The eight-pane guarantee**

- [ ] All eight panes are present on first paint, including the empty one. None is behind a tab, an
      accordion or a scroll.
- [ ] All eight recentre on the same parcel in the same frame from one gesture.
- [ ] **No screen, popup or export shows a composite, a score, a grade, a rank, a total, a percentage, a
      return period, a future date, an averaged value, or the rows in any order but the statutory one.**
- [ ] Eight map instances render within the app's first-paint budget on the target hardware. If they do
      not, the fix is smaller panes — **never fewer rows**.

**The boundaries**

- [ ] No address box other than `parcel-locate`'s; no second address; nothing persists between lookups.
- [ ] No language switcher, no RTL, no bilingual alias anywhere. Every string is English (boundary 15).
- [ ] Nothing is editable; no write path exists; no editing backend is configured.
- [ ] Every distance is labelled *straight-line* on screen and in the PDF. No isochrone, no drive-time, no
      routing call.
- [ ] The deep-link URL carries the parcel object id and **never the address**. Local storage, session
      storage and any analytics payload contain no address (boundary 14).
- [ ] The theme toggle changes no number, no class and no basemap in the export; both modes clear their
      measured contrast floors (§2.8).

**The export**

- [ ] The PDF carries the address as typed, the basis, all eight rows in statutory order with class, margin
      state, margin and map date, the landslide row's citation, every attribution, the benchmark when the
      geocoder was used, and the disclaimer verbatim.
- [ ] The PDF and the sheet panel agree row for row — they render from the same records.
- [ ] The PDF is legible in greyscale: every class carries a text label, not only a colour.

---

## 7. Harvest

Seven core gaps and nine data traps were found by reading the shipped code and probing the live services
rather than by assuming. They belong in `strata/docs/troubleshooting.md` rather than only here. **Three of
the seven core gaps are cases where a documented pattern does not match the shipped implementation**, which is
the expensive kind: it produces an app that looks wired and is not.

**Core gaps (`[core: open]`), each one shaping a design decision above**

| # | Gap | Where it bit | The guard used here |
|---|---|---|---|
| **G1** | The `search` widget **emits nothing on the bus** — no `bus` prop, no `onSelect`; it flies the map directly through the map registry and clears its results. And its provider contract, `SearchResult`, is `{ label, lng, lat, bbox? }`: **no precision, match-type, score or source field**, so even a custom provider cannot carry a qualifier through | this app's entry point *and* its confidence line — the two things §1 said it lived or died on | an app-local widget (`parcel-locate`) that resolves against a parcel frame and emits real triggers. **Worth fixing at source twice over:** the widget should take a `bus` and emit `search`, and `SearchResult` should carry an optional `precision`/`matchType`, because *"how good is this match"* is a general question and a geocoder that answers it is useless if the type discards the answer |
| **G2** | `mapClick` and `sketchComplete` are declared trigger types with dispatchers, and **no shipped widget emits either** | *drag the pin* — the signature second gesture, and the one that makes a wrong geocode recoverable | the pin lives inside the app-local widget, which owns its own map interaction. The gesture ships; it cannot be **authored** in `connections`, which is the actual gap |
| **G3** | The `map` widget is a bus **sink only**. Nothing in the map surface calls `bus.emit`; the viewport is reported through an `onViewChange` prop. So `map → featureSelect`, `map → extentChange` **and the `insets-grid` template's own canonical wiring, *inset click → main `zoomTo`*, are dead wires** | the template's named inset→locator behaviour | an explicit **button** per pane, on `buttonClick → filter`. One extra click, honestly wired. **The template's documented wiring line should be corrected or the emitter shipped** |
| **G4** | `@strata/processing` has **no polygon-to-polygon and no point-to-boundary distance operation**. `nearest` takes a point and a *point* collection; `pointsWithin` is point-in-polygon. There is no way to ask *"how far is this polygon from the nearest polygon of a different class"* | the margin — this app's entire novelty | computed inside `parcel-locate` in a local azimuthal-equidistant projection. **Worth adding to the processing registry**: *distance to nearest feature* over mixed geometry types, in a projected frame, is a general spatial question and every app that needs it will otherwise re-implement it — usually in degree space, wrongly (see D8) |
| **G5** | The `zoomTo` dispatcher reads `payload.oids`. A `buttonClick` payload is `{ value }`, so `oids` is `[]` — **and an empty `oids` is a documented *release*.** `buttonClick → zoomTo` therefore clears the selection and closes the popup rather than zooming | the obvious wiring for the eight pane buttons | the buttons use `filter` with an explicit `where: null`. **The dispatcher should ignore a trigger that carries no `oids` key at all, rather than treating its absence as an empty selection** |
| **G6** | The `setUrlParam` dispatcher's value extractor reads `payload.value`, `payload.where` or `payload.oids`. A `recordsChange` payload carries **none** of the three, so the connection succeeds and writes an **empty** parameter | the deep link, which would have looked wired and produced `?parcel=` | driven from `featureSelect` instead. **The dispatcher should not write a parameter it could not derive a value for** |
| **G7** | **Nothing in the registry renders one field of one record as a live caption.** `kpi`/`gauge` bind a `stat` to a source, but they render a *headline number*, which is the wrong object for a disclosure and is barred here. `text` takes a static `content` and accepts no `dataSource` | eight inset panes that each wanted their own class, margin and vintage under the map | the values live in the sheet rows instead. **Worth closing generally:** a `text` (or a `caption`) accepting a `dataSource` and a field template would serve every app that needs a live *label* rather than a live KPI |

**Data traps worth generalising well beyond California**

- **D1 — the endpoint an app calls and the endpoint that carries the qualifier can be different endpoints
  of the same service.** A national geocoder's interactive JSON form returns coordinates with **no
  match-type field**; its batch CSV form returns `Exact`/`Non_Exact` for the identical address, identical
  coordinates and identical line id. If a design depends on a quality flag, **probe the exact endpoint the
  app will call**, not the service.
- **D2 — a geocoded address is a street position, and the question is usually about a parcel.** Measured on
  1,124 real addresses: **94.9 % landed outside their own parcel**, median 7.3 m, max 232.4 m. Where a
  polygon boundary runs at parcel scale, that displacement changes the answer — **6.7 % of the time** on a
  flood classification.
- **D3 — a match-quality flag is not a verdict-confidence flag, and the correlation can run the wrong
  way.** Of 75 point-versus-parcel disagreements, 31 carried the geocoder's best qualifier — and **all 21
  cases where the point under-warned (said *outside* where the parcel was *inside*) were flagged `Exact`.**
  Greying the uncertain matches would have presented every dangerous reading at full confidence.
- **D4 — a service catalogue can advertise two defaults, and one of them can be broken.** A geocoder's
  benchmark list returned `isDefault: true` on two entries; one of them answers the batch endpoint with an
  **HTML error page under HTTP 200**. Always pass the variant explicitly, and never trust a "default".
- **D5 — a big public layer can fail intermittently, and the failure looks like an answer.** A 13-million-row
  parcel service returned **HTTP 500 on 2 of 20 identical requests**. A client that maps a 500 to "not
  found" silently degrades its own reading. Retry with backoff, and distinguish *the service did not
  answer* from *there is nothing there* — in the UI, not only in the log.
- **D6 — a layer document can list fields the service refuses, with another field's name as their alias.**
  Five of 27 listed fields returned HTTP 500 on query, and the alias table was offset so that `FIPS_CODE`
  was aliased `COUNTYNAME` and `LOCATION_ID` was aliased `SITE_ADDR`. **Bind by name, from what
  `outFields=*` actually returns** — never by alias, and never from the field list alone.
- **D7 — the complement of a hazard zone is three things, and agencies increasingly publish the third.**
  *Inside*, *analysed and cleared*, and *never analysed* are three different answers; here the state
  publishes the third as its own statewide polygon layer, 3.8× larger than the zone itself. Check for it
  before treating "outside the polygon" as "not at risk".
- **D8 — a degree-space distance is wrong by a latitude-dependent factor, and the error is large enough to
  change a decision.** Measured: **median 2.6 %, maximum 26.7 %** across one sample; one degree of
  longitude at 37.98 °N is **87,745 m, not 111,320 m**. Project into a local equidistant frame, or compute
  geodesically. This is the same trap G4 will push every future app into if the processing registry does
  not close it.
- **D9 — a peril can have no boundary, and then it cannot carry a proximity claim at all.** A whole peril
  was dropped from this app's row set because the jurisdiction publishes **no wind zone**: the only
  reachable surface was a tract-level rating that is `Very Low` on 92 % of the state and has no geometry to
  be near. *"Which perils does this jurisdiction publish as polygons?"* is a design question, not a data
  question, and it should be asked before the layout is drawn.

---

## 8. Sources

**Published brief.** `https://tabaqat.net/solutions/financial-services` — category page, read 2026-08-13.
(No per-solution page yet; the solution slug returns 404.)

**The governing instruments cited in §1 and printed on the sheet.**
California Civil Code **§1103.2** (the statutory Natural Hazard Disclosure Statement, its six hazards, its
answer set and the map-accuracy rule), **§1103.4**, **§1103.7**, **§1103.8** —
`leginfo.legislature.ca.gov`, cross-read against `law.justia.com` and `codes.findlaw.com` ·
**42 U.S.C. §4104b** (the Standard Flood Hazard Determination Form; map and panel numbers, the date of the
map used, the seven-year reliance rule) — `uscode.house.gov`, `govinfo.gov`, `law.justia.com` ·
**10 CCR §2644.9** (mitigation factors; the wildfire risk-score disclosure clocks in (h); the right-to-appeal
notice and 10/30-day timeline in (i); broker forwarding in (j)) — `law.cornell.edu` ·
**Gov. Code §8589.5** (dam-failure inundation maps) · **PRC §4125**, **§4201–4204** (state responsibility
areas and fire hazard severity zoning) · **PRC §2621–2622** (Alquist-Priolo) · **PRC §2690–2699.6**
(Seismic Hazards Mapping Act) · FEMA **Letter of Map Amendment** —
`fema.gov/about/glossary/letter-map-amendment-loma` and `fema.gov/flood-maps/change-your-flood-zone` ·
a real executed **JCP-LGS / First American Natural Hazard Disclosure report**, #3267616, 26 January 2024,
3320 Springs St, Nice, Lake County CA, APN 032-052-480-000, 34 pages — the source of the verbatim statutory
statement, the *"IN will be reported if that boundary impacts any portion of a property"* reporting
standard, the APN-basis clause and the *"not based on a field survey"* map caption.

**Incumbent products, page-verified 2026-08-18.** `guidewire.com/products/analytics/hazardhub-risk-data`
and the HazardHub introduction deck filed with the NAIC (`content.naic.org`) · `zesty.ai/products/wildfire` ·
`capeanalytics.com` · `moodys.com` (RMS Location Intelligence, US Property Insights Map) · Verisk FireLine
via Verisk's own 2025 Wildfire Risk Report · `climate-x.com` · `xdi.systems` · `jupiterintel.com` ·
`kalibrate.com` · `buxtonco.com` (301 → `audiense.com`) · `perilpulse.com` · First Street
(`riskfactor.com` 302 → `firststreet.org`, landing page behind a consent gate) · Cal OES **MyHazards**
(`myhazards.caloes.ca.gov`) · CGS **EQ Zapp** (`conservation.ca.gov/cgs/geohazards/eq-zapp`) · the OSFM
FHSZ viewer · FEMA's NFHL viewer · ABAG's Hazard Viewer. California Department of Insurance press release
052-2025 (completion of the review of the first forward-looking wildfire catastrophe model, 24 July 2025).

**Services bound — all probed 2026-08-18 for this recipe, or 2026-08-16 for the shared California hazard
substrate; literal output in §4.**
`gis.water.ca.gov/.../i15_Parcels_Assessor_Lightbox/MapServer/0` (assessor parcels) ·
`geocoding.geo.census.gov/geocoder/locations/addressbatch` and `/geographies/addressbatch` (the fallback
geocoder) · `services.arcgis.com/BLN4oKB0N1YSgvY8/.../FEMA_Flood_Hazard_Areas/FeatureServer/3` ·
`services.arcgis.com/BLN4oKB0N1YSgvY8/.../DSOD_Approved_Inundation_Boundaries_View/FeatureServer/0` ·
`services1.arcgis.com/jUJYIo9tSA7EHvfZ/.../FHSZSRA_23_3/FeatureServer/0` ·
`services1.arcgis.com/jUJYIo9tSA7EHvfZ/.../FHSALRA25_v1_All/FeatureServer/0` ·
`services1.arcgis.com/jUJYIo9tSA7EHvfZ/.../State_Responsibility_Area/FeatureServer/0` ·
`services.gis.ca.gov/.../GeoscientificInformation/Fault_Lines/MapServer/4` ·
`services.gis.ca.gov/.../GeoscientificInformation/Liquefaction/MapServer/0` and `/4` ·
`www2.census.gov/geo/tiger/TIGER2024/ADDRFEAT/` (the on-prem geocoding substrate).

**Services rejected, with the finding.** `api-hazard.asce.org` / `ascehazardtool.org` (returns the tool's
own SPA shell without a key; the API is keyed — wind dropped) · `api.hazards.atcouncil.org` (HTTP 000) ·
FEMA National Risk Index `SWND` (tract-level rating, no boundary, `Very Low` on 8,391 of 9,106 CA tracts) ·
`hazards.fema.gov` NFHL (TLS reset on every path, and disqualified on sovereignty regardless) ·
CAL FIRE `fhsz24_5` "FHSZ FOR REAL ESTATE INSPECTIONS", `fhsz24_1` and CA GIO `Fire_Severity_Zones` (all
superseded) · CGS `MS58_LandslideSusceptibility_Classes` and `LandslideInventory_DC1..DC3` (a susceptibility
model and inventories of past failures — neither is a regulatory zone; row 6b stays empty) ·
`Dam_Failure_Inundation_Boundaries_State_Jurisdiction/FeatureServer/7` (the sibling inundation surface, not
bound; recorded so the choice between the two is explicit).

**Attribution the app prints.** California Department of Water Resources / **LightBox** (parcels) ·
**Cal OES** and **FEMA** (flood hazard areas) · **California Division of Safety of Dams** (inundation
boundaries) · **CAL FIRE / Office of the State Fire Marshal** (fire hazard severity zones, responsibility
areas) · **California Geological Survey / California Department of Conservation** (earthquake fault zones,
seismic hazard zones) · **US Census Bureau** (the fallback geocoder and the TIGER address ranges).

**Shared data record (build-time reference; not required to build this app).**
`.private/data_sources/data_sources_ca.md` · `.private/data_sources/data_sources_national.md`.

**Platform docs.** `recipes/README.md` (recipe anatomy — the contract) ·
`recipes/COMPONENT-MANIFEST.md` (component and connection config, including §10 the freestyle charter) ·
`strata/docs/guide/app-design.md` (silhouettes, house defaults, the ship checklist) ·
`strata/docs/guide/building-apps.md` §7 (the build gate) ·
`strata/docs/how-to/find-and-verify-data.md` §2 (the seven-step probe) ·
`strata/docs/troubleshooting.md` (the trap catalogue this recipe adds to in §7).
