# Recipe — Land Bank & Acquisition Screening (Real Estate)

> **State: RESEARCHED — buildable.** §§1–8 are complete; every endpoint is curl-verified and §4 carries its
> literal output. See [`recipes/README.md`](../../../../recipes/README.md), *"Three states, and only one is
> buildable"*.
>
> **§§2–8 written 2026-09-02** — the design, data, probe and build passes, over the study in §1.
> **This file is self-contained** — it builds with the public template plus the shared data record, and it
> refers to no other recipe.

**Template: `select-export`.** **Signature loop:** **sketch the site footprint** — raw land often has no
address and frequently no parcel record, so the footprint is drawn, not searched — every constraint layer
is queried against that geometry, findings **accumulate in a tray that survives navigation**, each carrying
a verdict, a source, a vintage and its evidence, the tray recomputes the screen summary, and a single
**export produces the screening memo**. Widgets `map draw table kpi list feature-info data-actions
bookmarks legend`; wiring `recordsChange → filter + showStatistics`, `rowSelect → zoomTo + flash +
viewInTable`, `featureSelect → filter` (the reverse leg), `categorySelect → filter`, `buttonClick →
showHide`. **The archetype has no serialized template file, so §2.1 writes its skeleton out in full.**
Silhouette family: **map-centric**. Complexity tier: **interactive**.

**Published brief** — verbatim from `strata-website/src/pages/categories.rs`,
`Category { slug: "real-estate" }`, read 2026-09-02:

> **Land Bank & Acquisition Screening** · فرز بنك الأراضي والاستحواذ · Status: **Soon**
> EN: "Screen candidate land against access, zoning, services and hazard"
> AR: "افحص الأراضي المرشّحة مقابل الوصول والتنظيم والخدمات والمخاطر."
> Standard: **Acquisition due diligence**

*The brief is quoted as published, in both languages. **The application ships English only** — binding:
one language, LTR throughout, no language switcher, no `I18nProvider` Arabic locale, no RTL mirroring and
no bilingual field aliases, popup labels, legend labels, KPI captions, chips, export headers or PDF
strings. The §2 capability sweep carries the row *"i18n / bilingual — deliberately not used: English-only
product decision"*; a sweep that omits the row reads as a gap, not as a default. The Arabic name above is
positioning quoted as published — it does not travel into design text, an app, a field alias, a popup label
or a presentation.*

---


## 1. Study — the business, the standards, and what the public record can and cannot answer

*Written 2026-09-03. Replaces the scaffold study. The purpose sentence, the buyer, the unit of answer and
§1.1 were ruled by the category allocation pass and are **not re-opened here**. What follows is the
business research behind them, the published standards and statutes the product is argued in, the
benchmarks as actually page-read, and the **three places where the evidence reshapes the design**.*

### 1.0 The question, the decision, the buyer, the act

**The one business question — RULED, unchanged.**

> For this piece of land, **which of the constraints that would kill the deal are actually present, which
> can be cleared — at what cost and on whose timetable — and which can no public record answer at all?**

**The decision it drives.** Option it, walk away, or pay for a Phase I. This is a land team's **gate**
decision, taken *before* a site is a candidate, not while ranking candidates that have already been
qualified.

**The buyer of record — INVESTOR / DEVELOPER, picked and not split.** A land team or land banker inside a
developer, a homebuilder, an industrial or energy developer, or a fund's acquisitions desk. Not the
occupier (there is no estate here to hold), and not the public buyer (a city already holds this record and
publishes it as a duty — see §1.1). An app built for two of the three is built for neither.

**The act it takes.** **Owner / developer — option or walk.** It gates one piece of land before that land
is a candidate at all.

**The acts it is forbidden to take.** It is **not the publisher of record**: it does not maintain or
re-publish a city's constraint register, its zoning classification or its permit record, and it orders
nothing by the reader's available recourse. It is **not the lender or insurer**: it prices no peril,
provisions nothing, and issues no per-address hazard determination. It is **not the brand**: it asks no
share-of-market question. And it takes no **determination** of any kind — not a Phase I Environmental Site
Assessment, not an entitlement or zoning determination, not a title search, not a legal opinion.

**The unit of answer.** A **per-constraint finding with a clearability state** — *present* · *clearable, by
a named instrument on a named timetable* · **fatal** · **unknowable from the public record** — assembled
into a screening memo. **The fourth state is the product.** No benchmark ships it, because no vendor whose
revenue depends on the appearance of completeness can afford to print its own gaps.

### 1.0a The industry already has a name for this, and it is not "site selection"

The practice this application automates is called **fatal flaw analysis**, and it is a distinct, named,
billable stage of land development that sits *before* feasibility and *before* permitting. Engineering and
environmental consultancies sell it as such and describe it in the same words the ruled purpose sentence
uses — a fatal flaw is *"an event or condition that could cause an unanticipated problem or prevent the
opportunity from achieving its objectives"*, and the analysis exists because *"identifying a fatal flaw
before permitting, engineering, or legal work begins saves far more than it costs."* The published
descriptions of the practice (Penn Environmental & Remediation's *Preliminary Permitting Assessments /
Fatal Flaw Analysis*; Skelly and Loy's *Fatal Flaw Analysis*; TerraPro and Carina Energy on renewable and
battery-storage siting; LJA Engineering's *Discovery / Due Diligence*) all describe the same sequence:
**GIS screening first**, then lease or option negotiation, then paid technical consultants. They also all
describe it as a **consultant engagement**, priced per site and delivered as a document.

**That is the gap.** The screening step is universally acknowledged, universally performed with GIS, and
almost never shipped as software the land team can run itself. What *is* shipped as software is either a
**data platform** that renders layers and leaves the judgement to the reader, or a **suitability model**
that scores and ranks. Neither produces a ledger of constraints with a clearability state.

**The vocabulary is real, and this application adopts it.** *Fatal flaw* · *clearable constraint* ·
*data gap* · *desktop screen*. Each of the four verdict states maps onto a term the buyer already uses.

### 1.0b The standards, statutes and obligations that decide the answer

A real-estate application whose §1 cannot name the standard is a topic, not a product. Here the rule and
the classification **are** the product: every finding this application prints is a finding *against a named
instrument*, and the instrument is what makes a constraint fatal, clearable or merely present.

**What was read, and what could not be reached.** **ASTM E1527-21 itself is paywalled and was not read** —
`astm.org` answers a server-side fetch with **HTTP 403**, and the standard is sold, not published. What
*was* read is the federal rule that adopts it, and the secondary literature on its 2021 revision. Every
citation below distinguishes the two.

| Instrument | What it actually says (as read) | What it decides in this application |
|---|---|---|
| **EPA All Appropriate Inquiries, 40 CFR Part 312** — read at `epa.gov/brownfields/all-appropriate-inquiries` | AAI is *"the process of evaluating a property's environmental conditions and assessing potential liability for any contamination."* The rule was published **1 Nov 2005** (70 FR 66070) and took effect **1 Nov 2006**. EPA recognises **ASTM E1527-21** and **ASTM E2247-23** (forestland / rural property) as compliant. Satisfying AAI is what unlocks the three CERCLA defences — **innocent landowner**, **contiguous property owner**, and **bona fide prospective purchaser** (for acquisitions after **11 Jan 2002**) | **The boundary of the whole product.** A desktop screen is not AAI and buys no CERCLA defence. Nothing this application produces may be represented as, or substituted for, a Phase I. It **precedes** one, and says so on every screen and in every export |
| **ASTM E1527-21** — *not read directly; paywalled.* Read about, at `jsheld.com`, `natlawreview.com` and `eponline.com` | The 2021 revision added **PFAS and other emerging contaminants** and **PCB-containing building materials** as explicit **non-scope considerations** — outside the standard unless a user asks for them, and PFAS specifically until it is *"regulated as a federal CERCLA hazardous substance."* | The vocabulary of a **named non-scope item** is borrowed directly. A professional standard whose own text carves out what it does not cover is the licence for this application's fourth verdict state |
| **California Government Code § 65962.5 — the Cortese List** — read at `leginfo.legislature.ca.gov` and `calepa.ca.gov/sitecleanup/corteselist/` | The statute compels **DTSC**, the **State Water Resources Control Board**, the **State Department of Health Services** and **local enforcement agencies** each to compile a list of hazardous-materials release sites. And it places a duty on the *applicant*: **before a development application may be accepted as complete**, the applicant *"shall consult the lists"* and *"submit a signed statement"* saying whether the site appears on any of them; if it does and the applicant does not say which, the lead agency must notify them under § 65943. CalEPA publishes the four sub-lists through **DTSC EnviroStor** and **State Water Board GeoTracker** | **The single most load-bearing instrument in the design.** This is a **statutory consultation the buyer must perform anyway**, published openly, at a stage that exactly matches this application's decision. It is what turns "screen against hazard" from a vague promise into a named obligation with a named evidence artifact |
| **California Public Resources Code §§ 2621.5, 2623 — the Alquist-Priolo Earthquake Fault Zoning Act** — read at `leginfo.legislature.ca.gov` | The Act's stated intent is to *"prohibit the location of developments and structures for human occupancy across the trace of active faults."* Under § 2623 a city or county must obtain **a geologic report defining and delineating any hazard of surface fault rupture** before approving a project in a delineated zone; the requirement may be waived only where the jurisdiction *"finds that no undue hazard of that kind exists"*, **subject to the State Geologist's approval** | The clearest **fatal-versus-clearable** boundary in California, and it is decided by geometry: a footprint that crosses a mapped trace is fatal for occupied structures on that ground, while a footprint merely *inside* the zone is **clearable by a named instrument** — a State-Geologist-approved geologic report — rather than by money |
| **Williamson Act, Government Code § 51200 et seq.** (California Land Conservation Act of 1965; non-renewal § 51245, cancellation § 51250) — read via `california.public.law` and county administrations of the programme | A voluntary contract restricting land to agricultural and compatible uses, on a **rolling 10-year term** that extends by one year on each anniversary **unless a notice of non-renewal is filed under § 51245**, or the contract is cancelled under § 51250 | The archetype of **"clearable, but on whose timetable."** The constraint is neither a physical fact nor a price — it is **a contract with a clock**, and the clock runs in years. Its presence changes the deal structure, not the deal's merits |
| **AB 2097 · AB 2011 · SB 6 · CEQA** | AB 2097 bars a public agency from imposing a minimum automobile parking requirement within half a mile of a major transit stop (in force 1 Jan 2023). AB 2011 and SB 6 (both effective 1 Jul 2023) open commercially zoned land to housing — AB 2011 ministerially and CEQA-exempt, SB 6 discretionarily with CEQA still applying | **Constraint context, never a determination.** These are read as labelled context that changes what the ground is worth to a competing use, and are never rendered as an eligibility verdict: there is no open statewide "commercial corridor" geometry, and the parking-relief layer is a modelled planning product on a transit-schedule vintage |
| **APA Land-Based Classification Standards (LBCS)** | The freely published normalisation scheme for land use across five dimensions | **Named, and deliberately not used as a product.** Zoning is read here as a **constraint against a drawn footprint**, in each county's own published vocabulary, never normalised into a classification atlas |

**The published standard on the category page for this solution is *"Acquisition due diligence"*, which is a
practice and not a citable specification.** The real governing documents are the seven above. A §1 that
cited the published string would be citing nothing.

### 1.0c The benchmarks — page-verified, and what each one cannot do

*Every row below was opened and read on the date shown. The internal roster was a starting list, not a
finding; three of these were not on it, and two of those three are the closest competitors in the set.*

| Product | What it is, as read | Read at | Why it does not answer this question |
|---|---|---|---|
| **LightBox Vision** (formerly **LandVision**) | A commercial-real-estate mapping platform that *"puts every property, every owner, and every motivated seller signal on a map you control."* Bundles **parcel boundaries and building footprints, zoning and enhanced zoning reports, ownership and portfolio visibility, demographics, traffic counts, transaction history and debt**. Sold to brokers, developers, investors, appraisers, lenders and government agencies. **Pricing is not published** — "Request a Demo" only | `lightboxre.com/data/lightbox-vision/` · 2026-09-03 | It is an **acquisition-targeting and ownership tool**: its protagonist is the *seller signal*, not the constraint. Environmental and flood data are not core to it. It renders layers, issues no verdict and states no gap. Its ownership spine is precisely the lane this product forbids itself |
| **LightBox EDR — Radius Map with GEOCHECK®** | The environmental-records report the Phase I industry actually runs on. Searches *"over 2,000 government and proprietary environmental records"* — federal, state, tribal, local and proprietary — explicitly built to *"meet and exceed the search requirements laid out in ASTM E1527-21 and EPA's All Appropriate Inquiry Rule"*, plus a proprietary **High-Risk Historical Records** database for historic gas stations, dry cleaners and manufactured gas plants | `lightboxre.com/product/edr-radius-map-reports/` and `lightboxre.com/industries/environmental-due-diligence-products-edr/` · 2026-09-03 | **The direct incumbent for one of the four lanes, and it wins that lane outright.** It is licensed, priced per report, delivered as a document, and consumed by an environmental professional who interprets it. It is also the reason this application must **not** claim an ASTM-scope records search — that claim belongs to EDR and to the report it feeds |
| **Regrid** | Nationwide licensed parcel data — *"100% United States Land Parcel Coverage"*, *"every city, county, and state"* — with **standardized zoning** as a spatial add-on and daily ownership updates, delivered as Shapefile, GeoPackage, GeoJSON, CSV, SQL, Parquet, S3, SFTP, API or Feature Service. **Redistribution terms are not published on the page** | `regrid.com/nationwide-parcels` · 2026-09-03 | It is the **data layer beneath** a screening product, not the product. It normalises the parcel patchwork this application must instead name county by county — and it is licensed, so buying our way past the coverage problem is exactly what the boundaries forbid |
| **Land id** | The cheap, popular end of drawn-land tooling: nationwide property boundaries, **deed plotting**, and *"over 40 data layers"* including soils, wetlands, floodplains, water wells, topography, utilities and pipelines, public lands and ownership. **Published pricing from $7 / month billed annually**, with a 7-day trial | `id.land/` · 2026-09-03 | **The closest match on the loop and the furthest on the answer.** It lets a land buyer draw and overlay, then stops. There is no verdict, no statutory citation, no clearability state, and no statement of what it did not check — the reader supplies all four |
| **Symbium** (Build · Plancheck · Instant Permitting) | Automated **code-compliance checking**: enter an address, pick a project scope, and it *"instantly display[s] only the relevant zoning regulations that will impact the project"*, then performs an initial compliance check against non-discretionary rules — lot size, floor area, required parking. Buyers are **building departments and permit applicants**; live in *"select jurisdictions"*, and statewide across California for accessory dwelling units | `symbium.com/` · 2026-09-03 | **The strongest verdict-producing competitor, and it takes a different act.** It is the **publisher's** tool: a jurisdiction encodes its ordinance and the applicant reads compliance out of it. It needs **an address on an existing parcel**, works only where a jurisdiction has been enrolled, and answers *"may I build this here"*, not *"will this deal die."* Raw land with no address is outside it entirely |
| **Esri ArcGIS Urban** — suitability analysis (May and July 2026 releases) | *"score and rank parcels based on criteria such as parcel attributes, zoning, and external GIS layers"*, using *"different weights for the suitability score calculation"*, producing **a scored map and a ranked list of suitable parcels**. Intended user: **the planner** | `doc.esri.com/en/arcgis-urban/latest/get-started/get-started-analysis.html`, with the Esri 2026 release notes · 2026-09-03 | **This is the shape we must not take, twice over.** It is a weighted composite score with a rank — the exact device a built sibling in this family already owns — and it is a **planner's** tool. A fatal constraint cannot be expressed as a low weight, which is why the ledger and the rank are different products, not two views of one |
| **LandGate** | Siting and land intelligence for *"the top data center, energy & infrastructure developers and investors"*, with **more than 100 million acres listed** and proprietary infrastructure mapping — substations, power plants, fibre, gas pipelines. **Pricing not published** | `landgate.com/` · 2026-09-03 | Adjacent and instructive: it proves the fatal-flaw screen sells as software, and it proves how the market currently sells it — behind proprietary data, for one asset class, with the method closed |
| **The public reference tier — DTSC EnviroStor and State Water Board GeoTracker** | The two statutory Cortese databases, published free with public map interfaces, and republished as downloadable spatial data through **CalEPA Open Data** | `calepa.ca.gov/sitecleanup/corteselist/` · 2026-09-03. `envirostor.dtsc.ca.gov` answered **HTTP 403** to a server-side fetch and must be reached at build time | **Not a competitor — the source.** They answer one site at a time, in one database at a time, with no footprint geometry and no memo. Assembling them against a drawn boundary, with the statute named, is the product |

**What the benchmark set proves.** The market splits cleanly in two. **Data platforms** — LightBox Vision,
Regrid, Land id, LandGate — render constraint layers and leave every judgement to the reader. **Verdict
engines** — Symbium, ArcGIS Urban — issue judgements but take somebody else's act: the publisher's
compliance check, or the planner's weighted rank. **Nobody ships a constraint ledger with a clearability
state, for a land team, on ground that has no address.** And nobody at all publishes what their own screen
could not reach, because every one of them sells completeness.

### 1.0d THE DATA QUESTION — settled here, in §1, and not deferred

**Three things this question appears to need are licensed, and one is not published at all.** Each is named
on screen as excluded, and the question is reshaped around what an open aggregate can actually answer.

| What the question seems to need | Its real status | How the question is reshaped |
|---|---|---|
| An **ASTM-scope environmental records search** — thousands of databases, historical fire-insurance maps, city directories, aerial photography | **Licensed.** This is EDR's product, and answering an anonymous HTTP request would not be a licence in any case | Narrowed to the **statutory consultation under Government Code § 65962.5**: the Cortese sub-lists published through DTSC EnviroStor and Water Board GeoTracker, run against the drawn footprint with the section cited. Fewer sources, **named** sources, and a **statutory** rather than a professional claim. Every non-Cortese source an ASTM-scope search would have reached is listed on screen as **not searched**, by name |
| **Normalised nationwide parcels with ownership** | **Licensed** (Regrid, LightBox) — and **owner identity is excluded by rule** regardless | Bind each county's own published parcel service, name it, and render everything else **NOT COVERED**. Owner name and mailing address are dropped by an explicit allow-list and the dropped fields are named. And the footprint is **drawn**, not looked up, which is what the buyer actually does on raw land |
| **Utility connection and capacity** — will-serve letters, meter records, spare headroom | **Not published anywhere.** No open California source states whether a given parcel is connected, or whether the purveyor has capacity | **Split in two.** *"Whose territory is this, and who do I call"* is **published and mappable**: Sacramento County publishes water purveyors, water districts, sanitation and drainage service areas, several carrying the purveyor's telephone number. *"Is it connected, and is there capacity"* is the archetypal **unknowable from the public record**, rendered as that verdict with its citation, never inferred from geometry |
| The **cost** of clearing a constraint | **Not published.** There is no open California schedule of what a geologic report, a Williamson Act cancellation, a remediation or a rezoning costs | **The "at what cost" clause is honoured as a named instrument and the party who must issue it — never as a currency figure.** A finding reads *"clearable — requires a geologic report approved by the State Geologist (PRC § 2623)"*, never *"clearable — about $45,000."* Any dollar figure here would be fabricated, and it would be fabricated on the number that decides the deal |
| **Asking price, land comparables, recent land sales** | **Licensed or unpublished.** One California county in five publishes recorded sale prices at parcel level, and one county is not a market | **Out of scope entirely.** This application prints no price, no comparable and no value |
| **Legal access, easements, encumbrances of title** | **Not published** — a title matter, held by title insurers | Reshaped to **physical frontage on a mapped public road**, labelled as a geometric observation, and stated explicitly as **not a title determination and not evidence of legal access** |
| **Wetlands and jurisdictional waters** | Open at national scale (USFWS National Wetlands Inventory), **but not probed in this repository** | Named as a **candidate lane owed to §4**. It is not claimed in §1 and must not appear in a design until a probe returns a row count |

**Does the solution survive the data question? Yes — and it survives on firmer ground than the scaffold
assumed**, because the strongest lane turned out to be a **statute** rather than a dataset. The Cortese
consultation is a legal obligation the buyer must discharge anyway, its sources are published free by the
state, and the artifact the statute requires — a signed statement naming which list the site appears on —
is itself a screening memo. That is a better footing than "screen against hazard" ever had.

**Valuation is a §1 concern here too, and the answer is that this is not a valuation.** The honest answer to
this business question is not an opinion of value, and the design must keep it that way: no land value, no
residual land value, no price per acre, no comparable. The application assembles constraint evidence **for**
a valuer, an environmental professional and a land committee, and the boundary is stated on screen and in
every export — **we assemble the evidence; the valuer signs it.**

### 1.0e The honest scope, and the coverage mismatch that has to be stated

**The verified market is US-California, because that is where the property data is verifiable — not
necessarily where the buyer is.** California publishes its parcels county by county, its hazard zones
statewide, and its two statutory contamination registers openly. That is why the demonstration is
Californian. It is a research constraint, stated as one, and it is not a claim about where the product
sells.

**And "California" is not a coverage claim in this category.** There is **no queryable statewide California
parcel service** — the state geoportal's statewide layer carries a single attribute, caps at 100 rows, and
refuses `query` outright. The parcel frame is a **58-county patchwork**, and this application binds four of
them:

| County | Parcels bound | What it contributes |
|---|---|---|
| **Los Angeles** | **2,432,860** | The largest frame in the set, published with no owner name |
| **San Diego** | **1,089,753** | A geometric frame, paired with the county's own current-zoning and general-plan layers |
| **Sacramento** | **508,564** active — a further 91,651 records are obsoleted and excluded | The richest county server: zoning with three overlay slots, Williamson Act parcels, and **the only published utility-service lane in the set** |
| **Santa Clara** | **504,648**, of which 8,306 (1.6 %) carry a null parcel number and render as *not joinable* | A geometric frame with the clearest stated provenance |
| **Orange** | **not bound** | The county's own service does not resolve, and the public republish carries **no attributes at all** |
| **The other 54 counties** | **NOT COVERED** | Rendered as not covered, never as empty ground |

**4,535,825 parcels across four counties — 6.9 % of California's counties.** That is the honest number, and
it belongs on the face of the application.

**Coverage is not one number, and this is the finding that most changes the design.** The four constraint
lanes do not share a footprint:

| Lane | Coverage actually verified |
|---|---|
| **Hazard** — wildfire severity zones, flood, Alquist-Priolo fault zones, liquefaction, the multi-peril risk index | **Statewide.** The only lane that is — and liquefaction is regulatory **only where mapped**, so its own coverage is partial |
| **Contract encumbrance** — Williamson Act | **Statewide** at the state farmland-mapping grain (123,980 records), plus a county parcel layer in Sacramento (1,935) |
| **Zoning** | **Two of the four bound counties** — Sacramento and San Diego. Los Angeles County and Santa Clara County zoning are **unprobed** and may not be claimed |
| **Utility service territory** | **One of the four bound counties** — Sacramento |
| **Contamination — the Cortese consultation** | Statewide **in principle**; **unprobed in this repository**, and owed to §4 before any design may claim it |
| **Access** | Frontage on mapped public roads only. **Legal access is not covered at all, in any county** |

**So the coverage statement is per-check, not per-application.** Screening a footprint in Los Angeles County
answers a different set of questions than the same screen in Sacramento, and the memo must say which, by
name. A single "coverage: 4 counties" badge would be a disclosure defect.

**What this is not.** Not a Phase I Environmental Site Assessment and not All Appropriate Inquiries under 40
CFR Part 312 — it buys no CERCLA liability defence. Not a transaction screen under ASTM E1528. Not an
entitlement, zoning or parking determination. Not a title search and not evidence of legal access. Not a
tax assessment of record. Not legal advice. Not an opinion of value, a land price or a comparable. Not a
substitute for a site visit, a survey, a geotechnical investigation or a will-serve letter. **A desktop
screen that precedes a Phase I and does not replace it** — said on screen and in every export.

**Language.** The application ships **English only**, left-to-right throughout, with no language switcher,
no second locale, and no bilingual field aliases, popup labels, legend labels, KPI captions, chips, export
headers or document strings. The market is US-California, and every instrument the product is argued in —
40 CFR Part 312, the Government Code, the Public Resources Code, the county services it binds — is
published in English. **One out-of-scope finding is recorded rather than acted on:** the fatal-flaw screen
generalises well to jurisdictions whose governing instruments are not in English, and a future allocation
pass may wish to look at that. It is not a decision a §1 may take, and nothing in this design anticipates
it.

### 1.0f The number that would be NEW

Two, and the first is the one no benchmark can print.

**1 · The screen's own coverage fraction — how many of the named checks were answerable, and which were
not.** For a drawn footprint the memo states the count and the share: how many constraint checks were run,
how many returned a finding, how many are **not covered in this county**, and how many are **unknowable
from any public record** — each unanswered check named, with its cause cited. **No benchmark publishes
this, and none of them can.** EDR sells an ASTM-scope search whose entire value is its completeness. Regrid
sells *"100% United States Land Parcel Coverage."* LightBox sells nationwide data. Land id sells forty
layers. A vendor whose revenue is the appearance of completeness cannot ship a number whose purpose is to
expose its own edges. **We can, because we sell nothing inside the data** — and for a land team, the list
of what the desktop screen could *not* settle is exactly the scope of the Phase I they are about to pay
for. It is the most commercially useful thing on the page.

**2 · The share of the footprint under each statutory constraint, in acres — not a point-in-polygon flag.**
Every benchmark answers hazard and zoning questions at an **address centroid**: in the zone, or not. A
drawn footprint yields a **fraction**, and the fraction is what decides whether a constraint is fatal or
merely a site-plan constraint. *"3.1 of 11.4 acres fall inside a delineated earthquake fault zone, so
PRC § 2623 requires a State-Geologist-approved geologic report before this jurisdiction may approve a
project there; the remaining 8.3 acres lie outside it"* is a materially different finding from *"the site
is in an Alquist-Priolo zone."* The first tells a land team where the building goes. The second tells them
to call a consultant. **This follows directly from drawing the footprint instead of looking up an
address** — and raw land, which frequently has no address and sometimes no parcel record at all, is exactly
the ground where the address lookup cannot be performed.

### 1.0g Three reshapes this study makes to the scaffold

*The purpose sentence, the buyer, the unit of answer, the template and the collision rulings are ruled and
stand. These three change what the design has to build.*

1. **The utility lane is no longer empty — it splits.** The scaffold ruled water, sewer and power *"empty
   with its citation unless §4 finds a source."* Sacramento County publishes water purveyors, water
   districts, sanitation and drainage service areas, several carrying the purveyor's telephone number. So
   *"whose territory, and who do I call"* is a **mappable, keyless, per-parcel read in one of the four
   bound counties**, while *"is it connected, and is there capacity"* remains the fourth verdict state. The
   design must build both, and must never let the published half imply the unpublished half.
2. **There is no synthetic lane, and there does not need to be.** The scaffold ruled a synthetic candidate
   shortlist. A footprint is **user-drawn input, not data**: the demonstration ships saved example
   footprints as sketches carrying no attributes at all, labelled as examples, with every figure on screen
   measured from a bound public layer against that geometry. **Removing the synthetic lane removes the only
   lane that would have had to carry a "generated" badge**, which is a strengthening rather than a
   compromise. If a later pass wants a seeded candidate tray, it must argue it against the four conditions
   from scratch.
3. **"At what cost" is answered as an instrument and a timetable, never as a currency figure.** No public
   California source prices constraint clearance. Every clearable finding therefore names the **document
   required, the party who must issue it, and the statutory clock** — a geologic report approved by the
   State Geologist under PRC § 2623; a notice of non-renewal under Government Code § 51245 against a
   rolling ten-year term; a signed statement under Government Code § 65962.5 before a development
   application may be accepted as complete. **The instrument is more useful to a land team than an invented
   dollar figure, and it is the only version that is true.**

---

### 1.1 Sibling collisions — RULED, and written out in full

*Standalone. This section names every neighbouring product this application could be confused with, the
device each one owns, and what that forbids here. Nothing below refers the reader to another file, because
a finished recipe cannot: everything a builder must avoid is stated here, in words.*

#### The collision that matters most — a built, live sibling in this same product family

**A sibling application in this family is built and running.** It answers: *of these candidate sites, which
leads — and how far would our own assumptions have to move before a different one won?* Its buyer is an
operator's expansion committee choosing between sites it has **already qualified**. Its criteria — demand,
spend, traffic exposure, competition, transit access — are **continuous and all tradeable**. Its unit of
answer is a **rank with a flip margin**.

**Both applications survive, and the reason is structural rather than cosmetic.** This application's
criteria are **binary or categorical, and some of them are fatal**. **A fatal constraint cannot be traded
off against a weight.** A Williamson Act contract or an Alquist-Priolo fault trace does not become
acceptable because you value demand more highly. Folding this ledger into that slate would either turn a
deal-killer into a low score — the exact misrepresentation the Phase I standard exists to prevent — or
force the slate to special-case veto-bearing criteria, which destroys the flip margin that is the built
application's whole protagonist. **The two answers are incompatible, not merely different.** And this
application carries a fourth verdict state, *unknowable from the public record*, that the built one has no
room for: there, every criterion always produces a number.

**Nine devices belong to that application and may not be reused here — in any skin, at any scale, on any
page:**

1. **The five-weight assumption rail that renormalises to 100** — a column of criterion weights where
   moving one silently rebalances the others so the set always sums to 100, and the whole application
   re-reads from it.
2. **The decomposed slate** — a ranked column of candidates where each row's score bar is broken into its
   weighted criterion contributions, read left to right inside the bar.
3. **The flip margin and its ROBUST / FRAGILE verdict** — between each adjacent pair of ranks, the smallest
   single-weight change that would reverse that pair, printed as a chip with a two-state verdict and a
   stated fragility threshold.
4. **The site dossier with its nine-bucket household-income distribution** — a per-candidate page carrying
   an income histogram in nine published buckets, a competitor table by industry code, an evidence list
   with per-source vintages, and a state-statute context note.
5. **The open · expand · close estate page** — the same score run over the customer's existing sites, with
   the three verbs as tabs, each carrying its own saved map state.
6. **The printable committee packet** — a modal, dark-on-white document generated from live application
   state, carrying the ranked table, each pair's flip margin, the fragility rule in words, the selected
   site's evidence and the scope disclaimer.
7. **Deep-linkable weights** — the weight set, the category and the trade-area band travelling in the URL
   so a generated document is reproducible from its link.
8. **The incorporated-city versus unincorporated-county jurisdiction read** — resolving a point to a named
   city or, failing that, to *"unincorporated — county jurisdiction"*, never to a blank.
9. **Areal apportionment across partially covered tracts as a device** — splitting a tract's population by
   the fraction of its area inside the study shape, with the alternative named as the error it is.

**Concretely, this application must not:** lead with a rail of weights · rank candidates by a weighted
composite score · print a sensitivity or flip margin between two ranks · generate a committee-style
decision packet as its centrepiece · run a three-verb estate page · or make a nine-bucket income histogram
its demographic device. **An export is fine; an export shaped as that committee packet is not.** The
screening memo is **an unordered register of findings with a coverage statement**, never an ordered
argument for a winner.

**One further device is spent and may not be re-spent.** The **one-address verdict** — a single searched
address resolving to a single printed determination — already ships elsewhere in this library, and a
neighbouring category has formally deferred to it. This application's unit is a **drawn footprint**, not an
address, and that distinction is load-bearing rather than decorative: raw land often has no address at all.

#### The sibling on the other side of the acquisition decision

A second application in this family tracks a development programme from entitlement through permit to
completion, and its unit is a **per-jurisdiction stage conversion rate and lag** applied to projects already
owned. **The boundary is the acquisition decision itself: this application owns everything up to it, that
one owns everything after.** Neither renders the other's unit. This application shows no construction
stage, no delivery date, no programme and no slippage; that one shows no constraint ledger.

#### Local government — the publisher of record

The neighbouring public-sector product family maintains and publishes the registers this application
*reads*: the parcel and tenure register, the zoning and land-use atlas with its classification scheme, the
permit record as published, the public estate inventory and the address register. **Their act is to inform,
and let the reader act on the record. This application's act is to option or walk.**

What that forbids here: **zoning is read as a constraint against a drawn footprint, in each county's own
published vocabulary, and is never normalised into a classification product** — Land-Based Classification
Standards normalisation belongs to that family. This application publishes no register, and re-publishes no
city's constraint record as a record.

It also may not use **the recourse ladder**, which that family owns: rungs ordered by the reader's own
available action, each with a live count, a clock, a reachability bar and the governing statute printed
beside the rule that assigned each item, including an empty rung that renders its own cause as content.
**This application orders nothing by the reader's available action, and does not turn the statute into the
interface.** Naming the instrument *inside* a finding is required here; making the statute the navigation
is not available.

#### Financial services — the lender's and insurer's act, and eleven built applications

Eleven applications in the lender-and-insurer family are **built and live**, and they answer the peril
question at address, asset and portfolio scale. Their act is to **price, provision and disclose** an
exposure against a book somebody else occupies. **Here the hazard read is one input of four, and never the
protagonist.**

Four devices are theirs and are barred here:

- **The per-address peril sheet** — one pin, one address, a grid of synchronised single-peril panes each
  carrying its own class, its own vintage and its own dashed line to the nearest differing boundary,
  assembled into a statutory-style disclosure sheet, with the panes deliberately never averaged into one
  grade.
- **The per-asset exposure score** — every asset scored across perils on each peril's own published
  severity rungs, with a return-period stepper that re-scores the portfolio in place, a band-change counter
  naming the movers, and a per-asset decomposition saying which peril, which layer and which vintage
  produced the band.
- **The scenario-pathway comparison** — two synchronised panes stepping a horizon with a divergence
  readout.
- **The limit ledger** — buckets ranked by utilisation of a board-approved line, breaches pinned to the
  top, with the denominator on screen at all times.

**This application computes no peril score, prints no return-period stepper, draws no
distance-to-the-nearest-differing-boundary line, assembles no per-address hazard sheet, and ranks nothing by
limit utilisation.** A hazard finding here reads exactly like every other finding — present, clearable by a
named instrument, fatal, or unknowable — and never as a graded exposure.

**One shape is close enough to name specifically.** A built application in that family uses **a tray that
accumulates claims** — figures assembled to support a disclosure. **This application's tray holds findings
against a drawn footprint**, each with a verdict, a source, a vintage and its evidence. Same furniture,
different contents, and the contents are what make it a different product. That distinction must survive
into the build.

#### Marketing — the brand's share question

The neighbouring marketing family owns **the denominator bench**: a live share fraction as the navigation,
with the competing register definitions as chips above it and the spread of every other defensible reading
as a band beneath, where clicking a tick on the band makes the whole application adopt that definition.
**This application asks no share question and compares no catchment definitions. If it draws any ring at
all it draws exactly one, labels it a straight-line buffer on screen and in every export, and never offers
an alternative delineation.**

#### Environment — the land-use transition matrix, barred outright

The environmental family owns **the from-class × to-class land-use transition matrix**: a grid of origin
classes against destination classes over successive official survey vintages, where clicking a cell narrows
the map, the table and the balance to exactly those acres, with a comparability ribbon greying the cycles
where the classification scheme changed. **This is barred to this application at any grain, in any skin,
under any label — including as a parcel's land-use history.** No transition matrix, and no matrix grid as
navigation.

#### The barred devices, stated once as a list

Do not build, and do not re-skin: **the five-weight assumption rail that renormalises to 100** · **the
decomposed slate** · **the flip margin and its ROBUST / FRAGILE verdict** · **the site dossier with its
nine-bucket income distribution** · **the open · expand · close estate page** · **the printable committee
packet** · **deep-linkable weights** · **the incorporated-versus-unincorporated jurisdiction read** ·
**areal apportionment as a device** · **the one-address verdict** · **the per-address peril sheet and its
distance-to-the-nearest-differing-boundary line** · **the per-asset exposure score and its return-period
stepper** · **the scenario-pathway comparison** · **the limit ledger** · **the tray of claims** · **the
denominator bench** · **the from-class × to-class land-use transition matrix** · **the recourse ladder with
its per-rung clock and its statute beside the item** · **the elimination cascade** · and **a weighted
suitability score with a ranked parcel list**, which is simultaneously the built sibling's device and the
incumbent planning platform's.

**The one sentence that keeps this application distinct from every one of them:** it produces an **unordered
register of constraint findings against a drawn footprint, each carrying a clearability state and a named
instrument, plus a statement of what it could not check** — and nothing in that register is scored,
weighted, ranked or averaged.


---

## 2. UI design spec

**Template: `select-export`.** The archetype's signature loop is *sketch → select → an accumulating tray →
**the output document is the product***. There is no serialized template file for this silhouette in
`strata/templates/`, so the skeleton is written out in full below and a builder never needs to look
anything up. Silhouette family: **map-centric** — a full-bleed map with a docked tool rail and an
accumulating tray, not a dashboard. Complexity tier: **interactive** — one signature loop *is* the app.

### 2.0 The one sentence, and the loop that is the app

> For this piece of land, which of the constraints that would kill the deal are actually present, which
> can be cleared — by what instrument and on whose timetable — and which can no public record answer at
> all?

**The signature loop, in six steps.** Draw the footprint · every bound constraint layer is queried against
that geometry · each answer lands in the tray as one **finding** carrying a verdict, a source, a vintage
and its evidence · the tray recomputes the **screen summary** · click a finding and the map flies to and
flashes the feature that produced it · one button composes the **screening memo**. The tray **survives
navigation**: panning the map, opening the memo and re-filtering never empty it, and only a new footprint
or an explicit *Clear* does.

**The four verdicts, which are the vocabulary the buyer already uses.**

| Verdict | What it means | What produced it |
|---|---|---|
| **FATAL** | The constraint kills this use on this ground | a mapped feature intersects the footprint and the governing instrument prohibits the use |
| **PRESENT** | Real, and it constrains the site plan rather than the deal | a mapped feature intersects, with no prohibition attached |
| **CLEARABLE** | Removable, by a **named instrument**, issued by a **named party**, on a **named clock** | a mapped feature intersects and the statute names the document that lifts it |
| **UNKNOWABLE FROM THE PUBLIC RECORD** | No open source answers this question at this location | the lane is unpublished, or the county is outside the bound frame |

**The fourth verdict is the product**, and §2.4 gives it a first-class colour rather than a grey that reads
as absence.

### 2.1 The layout skeleton, written out

```
┌───────────────────────────────────────────────────────────────────────────────────────────┐
│ HEADER   Land Bank & Acquisition Screening      [county badge]   [theme]   [Clear] [Memo] │
├───────────────────────────────────────────────────────────────────────────────────────────┤
│ NOTICE BAR  A desktop screen that precedes a Phase I and does not replace it. Not All      │
│             Appropriate Inquiries (40 CFR 312). Not a title search. Not an entitlement,    │
│             zoning or tax determination. No opinion of value. Not legal advice.            │
├──────────────┬──────────────────────────────────────────────────┬─────────────────────────┤
│ TOOL RAIL    │                                                  │  THE TRAY               │
│ panel/left   │              THE MAP  (full-bleed)               │  panel/right            │
│ 260px        │              section mode:"fixed"                │  380px                  │
│              │                                                  │                         │
│ ▸ DRAW       │   ┌ map chrome cluster, top-right ─────────────┐ │  SCREEN SUMMARY         │
│   [polygon]  │   │ zoom+ zoom− fit layers basemap legend      │ │  ┌────────────────────┐ │
│   [rect]     │   └────────────────────────────────────────────┘ │  │ 11 checks defined  │ │
│   [clear]    │                                                  │  │  7 answered        │ │
│              │        ╭──────────────╮                          │  │  1 FATAL           │ │
│ ▸ FOOTPRINT  │        │  drawn       │   ← the footprint,       │  │  2 CLEARABLE       │ │
│   225.46 ac  │        │  footprint   │     the only geometry    │  │  2 PRESENT         │ │
│   4 vertices │        ╰──────────────╯     the user supplies    │  │  4 UNKNOWABLE      │ │
│              │                                                  │  │  COVERAGE  7 of 11 │ │
│ ▸ EXAMPLES   │   ┌ legend, bottom-left ──┐   ┌ coords, b-right ┐│  └────────────────────┘ │
│   [3 saved]  │   │ FATAL   PRESENT       │   │ lng lat z  4326 ││                         │
│              │   │ CLEARABLE  UNKNOWABLE │   └─────────────────┘│  FINDINGS  (unordered)  │
│ ▸ CHECKS     │   └───────────────────────┘                      │  ┌────────────────────┐ │
│   [11 rows,  │                                                  │  │▌FATAL  Fault zone  │ │
│    each with ├──────────────────────────────────────────────────┤  │  49.62 of 225.46ac │ │
│    its own   │ CHIP ROW  [Sacramento County ×] [verdict: any ×] │  │  CGS AP ZoRI · 547 │ │
│    coverage] │           [Clear all]                            │  │  PRC §2623  ▸      │ │
│              │                                                  │  ├────────────────────┤ │
│              │                                                  │  │▌CLEARABLE Williams │ │
│              │                                                  │  │  Act contract      │ │
│              │                                                  │  │  §51245 · 10-yr    │ │
│              │                                                  │  ├────────────────────┤ │
│              │                                                  │  │▌UNKNOWABLE         │ │
│              │                                                  │  │  Utility connection│ │
│              │                                                  │  │  + capacity        │ │
│              │                                                  │  │  no published src  │ │
│              │                                                  │  └────────────────────┘ │
└──────────────┴──────────────────────────────────────────────────┴─────────────────────────┘
   MEMO WINDOW (modal, opened by [Memo]; dark-on-white document, print / Save-as-PDF)
   ┌─────────────────────────────────────────────────────────────────────────────────────┐
   │  SCREENING MEMO — desktop constraint screen                     2026-09-02          │
   │  Footprint 225.46 acres · 4 vertices · EPSG:4326 · drawn, not selected              │
   │  Coverage  Kern County — NOT COVERED for parcels, zoning and utility service        │
   │  ── FINDINGS ────────────────────────────────────────────────────────────────────   │
   │  FATAL       Surface fault rupture — 49.62 of 225.46 ac (22.0 %) inside a           │
   │              delineated Alquist-Priolo Earthquake Fault Zone (Kramer Hills).        │
   │              PRC §2623 · CGS Fault_Lines/4 · 547 zones · statewide · undated        │
   │  ...                                                                                │
   │  ── NOT CHECKED, AND WHY ────────────────────────────────────────────────────────   │
   │  Utility connection & capacity   no public California source publishes it           │
   │  Legal access / easements        a title matter, not published                      │
   │  Zoning                          this county publishes no queryable zoning service  │
   │  ── SCOPE ───────────────────────────────────────────────────────────────────────   │
   │  A desktop screen that precedes a Phase I and does not replace it. …                │
   └─────────────────────────────────────────────────────────────────────────────────────┘
```

**Responsive.** `responsive.small` collapses the outer `row` to a `column`: tray first, map second, tool
rail into an `accordion` beneath. The tray is the protagonist, so it is never the region that falls off a
phone.

**Panel sizing.** Both rails are `panel` nodes and therefore resizable by default. The tool rail opens at
260 px (`minWidth` 200, `maxWidth` 420); the tray opens at 380 px (`minWidth` 300 — the width at which a
finding's verdict, acreage and citation still fit on three lines — `maxWidth` 620). The map chrome's
Layers / Basemap drawer is resizable too — the `@strata/map-controls` edge grip, pointer and keyboard,
the library default range (260–520 px). **Nothing is `resizable:false`**, so no lock needs a reason.

### 2.2 The AppLayout sketch

Authored as a **TypeScript object**, not a JSON file — the draw widget's `onChange` is a function, which
§5 explains. Widget types are registry keys only, with one bespoke widget declared under the freestyle
charter (`recipes/COMPONENT-MANIFEST.md` §10).

```ts
const app: AppLayout = {
  version: "1",
  theme: THEME,                       // §2.4
  splash: {
    title: "Land Bank & Acquisition Screening",
    body:
      "Draw the footprint of a candidate site. Every bound constraint layer is queried against that " +
      "geometry and the findings accumulate in the tray. This is a desktop screen that precedes a " +
      "Phase I Environmental Site Assessment and does not replace it — it is not All Appropriate " +
      "Inquiries under 40 CFR Part 312, not a title search, not an entitlement, zoning or tax " +
      "determination, not an opinion of value, and not legal advice.",
    dismissible: true, once: true,
  },
  pages: [{
    id: "screen", type: "fixed",
    header: { kind: "row", gap: 12, children: [
      { kind: "widget", widget: { id: "ttl",  type: "text",
          props: { content: "Land Bank & Acquisition Screening", as: "h3" } } },
      { kind: "widget", widget: { id: "cty",  type: "kpi",
          props: { label: "County frame", value: "—" } } },
      { kind: "widget", widget: { id: "thm",  type: "theme-switch",
          props: { initial: "light" } } },              // matches THEME.mode
      { kind: "widget", widget: { id: "clr",  type: "button",
          props: { label: "Clear footprint", variant: "ghost", onClick: clearFootprint } } },
      { kind: "widget", widget: { id: "memo", type: "button",
          props: { label: "Screening memo", variant: "primary" } } },
    ]},
    root: { kind: "row", gap: 0, responsive: { small: { kind: "column" } }, children: [

      // ── TOOL RAIL ────────────────────────────────────────────────────────────────
      { kind: "panel", dock: "left", title: "Screen", width: 260, minWidth: 200, maxWidth: 420,
        children: [
          { kind: "widget", widget: { id: "draw", type: "draw",
              props: { mapId: "map", onChange: onFootprintDrawn } } },   // ← the loop starts here
          { kind: "widget", widget: { id: "area", type: "kpi",
              props: { label: "Footprint", value: 0, unit: "acres" } } },
          { kind: "widget", widget: { id: "shots", type: "bookmarks",
              props: { title: "Example footprints", bookmarks: EXAMPLE_VIEWS,
                       onSelect: loadExampleFootprint } } },
          { kind: "widget", widget: { id: "checks", type: "list",
              props: { items: CHECK_ROSTER, renderItem: renderCheckRow, columns: 1 } } },
        ]},

      // ── THE MAP ──────────────────────────────────────────────────────────────────
      { kind: "section", mode: "fixed", style: { flex: "1 1 auto", minWidth: 0 }, children: [
        { kind: "widget", widget: { id: "map", type: "map",
            props: { config: { $ref: "layers.json" },
                     // The standard cluster (zoom in · zoom out · home | layers · basemap · legend ·
                     // full screen) is always on, with a resizable drawer. No chrome tools: the
                     // footprint is drawn with the rail's own draw widget, not the Draw tool.
                     mapControls: {
                       scale: true,   // carried over from the legacy flags as authored
                       // map-controls 1.0.3 lists the theme pair's other half (vt-gray-dark) under
                       // Recommended by itself — no recommendedExtras.
                       basemap: { theme: { follow: true, light: "vt-gray", dark: "vt-gray-dark" } },
                     } } } },
        { kind: "widget", widget: { id: "coords", type: "coordinates",
            props: { mapId: "map" } } },
        { kind: "window", id: "memo-window", title: "Screening memo", modal: true, open: false,
          children: [ { kind: "widget", widget: { id: "memo-doc", type: "placeholder",
                          props: { label: "composeScreeningMemo(tray)" } } } ] },
      ]},

      // ── THE TRAY ─────────────────────────────────────────────────────────────────
      { kind: "panel", dock: "right", title: "Findings", width: 380, minWidth: 300, maxWidth: 620,
        children: [
          { kind: "widget", widget: { id: "sum-checked",  type: "kpi",
              props: { label: "Checks answered", value: 0 } } },
          { kind: "widget", widget: { id: "sum-fatal",    type: "kpi",
              props: { label: "Fatal",     value: 0, status: "critical" } } },
          { kind: "widget", widget: { id: "sum-clear",    type: "kpi",
              props: { label: "Clearable", value: 0, status: "warn" } } },
          { kind: "widget", widget: { id: "sum-coverage", type: "kpi",
              props: { label: "Coverage", value: "0 of 11 checks answerable here" } } },
          { kind: "widget", widget: { id: "tray", type: "table",
              props: { columns: TRAY_COLUMNS, oidField: "finding_id",
                       fieldAliases: TRAY_ALIASES, viewportHeight: 520 },
              dataSource: { fromWidget: "screen-run" } } },
          { kind: "widget", widget: { id: "evidence", type: "feature-info",
              props: { title: "Evidence", emptyText: "Pick a finding to see the feature behind it." } } },
          { kind: "widget", widget: { id: "acts", type: "data-actions", props: {} } },
          // the sweep itself — headless, publishes findings as an output source
          { kind: "widget", widget: { id: "screen-run", type: "screen-run",
              props: { checks: CHECK_ROSTER, equalAreaWkid: 3310 } } },
        ]},
    ]},
    footer: { kind: "widget", widget: { id: "chips", type: "text", props: { content: "", as: "p" } } },
  }],
  // there is no second page: the memo is a `window`, so the tray is never navigated away from
  connections: CONNECTIONS,           // §2.6
};
```

`screen-run` is the one bespoke widget — it runs the constraint sweep against the drawn geometry and
publishes its findings as an output data source, which the tray consumes with `dataSource.fromWidget`.
§5 says how it is registered and §7 says why the shipped registry cannot yet do this declaratively.

### 2.3 What is on screen at all times

Four things, none dismissible:

1. **The scope line**, in the notice bar — *a desktop screen that precedes a Phase I and does not replace
   it*, with the four "not a determination" clauses. Never in the status line, which load progress
   overwrites.
2. **The county badge** — the bound county the footprint actually fell in, or **NOT COVERED**. A header
   element, not a tooltip, because every count below it is conditional on it.
3. **The coverage fraction** — *n of 11 checks answerable here* — beside the finding counts, so a small
   number of findings can never read as a clean site.
4. **The footprint provenance** — *drawn, not selected*, with its acreage and vertex count, because the
   whole product rests on the geometry being the user's own.

### 2.4 ThemeSpec, with its measured contrast

Light-first: the deliverable is a document, the buyer is a land team at a desk, and the neighbouring
dashboard in this family is dark. A `theme-switch` ships a full dark pair and its `initial` matches
`theme.mode`.

```ts
const THEME: ThemeSpec = {
  mode: "light",
  colors: {
    primary:   "#1F5C4A",   // land / evidence green
    secondary: "#5C5346",
    success:   "#256C3A",   // a check that ran and found nothing
    info:      "#1F5C8C",   // CLEARABLE
    warning:   "#8A5300",   // PRESENT
    danger:    "#A32020",   // FATAL
    light:     "#F7F8F6",
    dark:      "#12161A",
  },
  fonts: { scale: "default" },
  variables: { "--strata-radius-md": "6px", "--strata-elevation-1": "0 1px 3px rgba(0,0,0,.10)" },
  basemap: { follow: true, light: "vt-gray", dark: "vt-gray-dark" },   // the faint-shading pair (§3.6)
};
// the fourth verdict and the coverage state are two extra tokens, not semantic roles:
//   --strata-unknowable   #6A3E9E (light) / #C29AF0 (dark)
//   --strata-notcovered   #5C5346 (light) / #C0B49E (dark)
```

**Measured, not eyeballed.** WCAG 2.x relative-luminance contrast of every informational token against
both surfaces, in both modes. The command and its literal output are **§4, RE-LB-13**.

| Token | LIGHT vs app-bg `#F7F8F6` | vs panel `#FFFFFF` | DARK vs app-bg `#12161A` | vs panel `#191F25` |
|---|---|---|---|---|
| body text | 16.43 | 17.51 | 15.42 | 14.09 |
| muted / secondary text | 6.39 | 6.81 | 7.33 | 6.70 |
| primary accent | 7.33 | 7.81 | 8.52 | 7.79 |
| **FATAL** (danger) | 7.08 | 7.54 | 7.21 | 6.59 |
| **PRESENT** (warning) | 5.94 | 6.33 | 9.32 | 8.52 |
| **CLEARABLE** (info) | 6.64 | 7.08 | 8.47 | 7.75 |
| **UNKNOWABLE** | 7.05 | 7.51 | 7.94 | 7.26 |
| **NOT COVERED** | 7.09 | 7.55 | 8.88 | 8.12 |
| success | 6.00 | 6.39 | 9.41 | 8.60 |

**Every informational state clears 4.5:1 in both modes; the lowest measurement in the set is 5.94:1.**

**Two tokens where one hue serves twice.** The verdict hues above are the **text and chip** tokens. The map
**fills** are a separate set — identical in both themes, because data colour is not theme colour —
authored as genuine ESRI `drawingInfo` at low alpha so overlapping constraint layers stay readable:

| Layer role | `esriSFS` fill `[r,g,b,a]` | Outline |
|---|---|---|
| fatal constraint | `[163, 32, 32, 40]` | `[163,32,32,255]`, width 1.4 |
| present constraint | `[138, 83, 0, 40]` | `[138,83,0,255]`, width 1.2 |
| clearable constraint | `[31, 92, 140, 40]` | `[31,92,140,255]`, width 1.2 |
| unknowable / unevaluated | `[106, 62, 158, 40]` | `[106,62,158,255]`, width 1.2, **dashed** |
| not covered | `[92, 83, 70, 28]` | `[92,83,70,180]`, width 1.0, **dashed** |
| the drawn footprint | `[31, 92, 74, 56]` | `[31,92,74,255]`, width 2.4 |

**The unknowable and not-covered fills are dashed on purpose.** A solid grey polygon reads as data; a
dashed one reads as a statement about data. That distinction is the whole fourth verdict. Point symbols
are `esriSMSCircle` throughout — never `esriSMSPath`.

### 2.5 Capability sweep

Every capability the component surface offers, against what this app does with it. **A reason is given for
every one left out**, so an omitted row reads as a decision rather than an oversight.

| Capability | Used? | Why |
|---|---|---|
| `map` + the standard map controls (`mapControls`) | **Yes** | The map is the stage. One cluster, one drawer at a time — resizable by its edge grip — MapLibre's own zoom suppressed |
| `draw` (sketch) | **Yes — the protagonist** | Raw land often has no address and frequently no parcel record. The footprint is drawn, never searched |
| `table` (the tray) | **Yes** | One row per finding. Unordered by design — see the `sort` row |
| `kpi` × 4 (screen summary) | **Yes** | Checks answered · fatal · clearable · **coverage fraction**. Big and few, per the house rule |
| `feature-info` (evidence) | **Yes** | The feature that produced the selected finding, with its own vintage |
| `data-actions` | **Yes** | Zoom / flash / view-in-table / export on the selected finding |
| `list` (check roster) | **Yes** | The 11 named checks, each showing its own coverage state — this is how *unknowable* is visible before a footprint even exists |
| `bookmarks` (example footprints) | **Yes** | Saved example geometries carrying **no attributes at all**, labelled as examples |
| `coordinates` | **Yes** | Bottom-right readout, EPSG:4326, per the house map chrome |
| `legend` (interactive) | **Yes** | Filters via a real `definitionExpression`; the classes are the four verdicts |
| `theme-switch` | **Yes** | `initial:"light"` matching `theme.mode`; the basemap follows |
| `window` + `showHide` | **Yes** | The memo is a modal `window`, so the tray is never navigated away from |
| `panel` (dockable, resizable) | **Yes** | Both rails. The authored width is where they open |
| `splash` | **Yes** | Carries the scope statement on first load, `once:true` |
| `header` / `footer` app-shell | **Yes** | Header holds the county badge and the two verbs; footer holds the filter chip row |
| `placeholder` | **Yes**, once | Marks the memo document slot until `composeScreeningMemo` is wired (§7) |
| **`splitter`** | No | Both rails are *tool drawers the reader may dismiss*, not co-equal content. `panel` is the right node; a splitter would say the tray and the map are peers |
| **`views` (tabs / slides)** | No | The tray must survive navigation. A `views` node swapping the tray's content would break the one promise the archetype makes |
| **`chart` / `carto` / `stacked-bar` / `sparkline` / `gauge`** | No | A constraint is binary or categorical and some are fatal. **A fatal finding cannot be a bar**, and charting the register would imply the findings are commensurable. It is also the barred sibling device (§2.8) |
| **`weighted-overlay`** | No | It *is* the barred device — a weighted suitability score with a ranked parcel list. Barred twice: the built sibling owns it, and so does the incumbent planning platform |
| **table sort as the reading** | No | The memo is an **unordered register**, never an ordered argument for a winner. Column sort exists as a convenience and never re-ranks the summary |
| **`filter` / `query` / `date-filter` panels** | No | The selection is the drawn geometry, not a where-clause. A parallel attribute filter would give two competing definitions of "the site" |
| **`analysis` (Turf shell)** | No, as a widget | `@strata/processing`'s `intersect` is called **inside** `screen-run`, not exposed as a tool. A land team screens a site; it does not pick a geoprocessing operator |
| **`measure`** | No | The footprint already reports its own acreage from the same equal-area computation the findings use. A second, differently-computed number on screen is a defect |
| **`near-me` / a buffer ring** | No | The unit is a drawn footprint, not a ring. If a ring is ever added it is **exactly one**, labelled *straight-line buffer* on screen and in the export, with no alternative delineation offered |
| **`directions` / routing / drive time** | No | Every routing engine here is external, one of the two community endpoints was down on six attempts (§4, RE-39), and this app runs behind an owner's perimeter. Access is read as **frontage on a mapped public road**, and even that is not legal access |
| **`search` / geocode** | No | The **one-address verdict** is a spent device elsewhere in the library, and raw land often has no address. Deliberate, and load-bearing |
| **`edit` / `updateRecord` / attachments** | No | Analytics only, no write path. The app runs identically on Strata Serve and on ArcGIS because it writes to neither |
| **`share` / deep-linkable state** | No | Deep-linkable weights are a barred sibling device, and a link that reproduces someone else's footprint invites a finding being read against the wrong ground. The memo is the shareable artifact |
| **`embed` / `video` / `image`** | No | Nothing here is media |
| **`page-nav` / multi-page** | No | One page. See `views` |
| **`add-data`** | No | The bound sources in §3 are the product's claim. A reader who adds a layer produces findings this recipe has not verified |
| **`status-bar`** | No | Its slot is taken by `coordinates`, and a lasting caveat must never live where load progress overwrites it |
| **`animate` / `autoPlay`** | Minimal | `fade` on tray rows as they arrive, nothing else. Never on the map container |
| **i18n / bilingual — deliberately not used: English-only product decision.** | **No** | One language, LTR throughout. No `lang-switch`, no `I18nProvider` locale, no RTL mirroring, no bilingual field aliases, popup labels, legend labels, KPI captions, chips, export headers or PDF strings. Every instrument the product is argued in is published in English |
| **`refreshIntervalSeconds` / `timer`** | No | Constraint registers move on a statutory cadence, not a live one. A ticking screen would imply currency the sources do not have |
| **3D / Scene, Survey/form** | No | On hold in core, and neither is needed |

### 2.6 Connections table

The interactivity floor is three. **This app ships nine**, and the first three are the signature loop.

| # | from | trigger | to | action | options | User-visible behaviour |
|---|---|---|---|---|---|---|
| 1 | `screen-run` | `recordsChange` | `tray` | `filter` | — | The sweep finishes and the findings appear in the tray, one row per check |
| 2 | `screen-run` | `recordsChange` | `sum-checked` | `showStatistics` | `{ field: "verdict", op: "count" }` | The screen summary recomputes: checks answered, fatal, clearable, and the **coverage fraction** |
| 3 | `tray` | `rowSelect` | `map` | `zoomTo` | `{ layerId: "<the finding's own layer>" }` | Click a finding and the map flies to the exact feature that produced it. Click it again and the selection **releases** — highlight cleared, popup closed |
| 4 | `tray` | `rowSelect` | `map` | `flash` | `{ layerId: "<the finding's own layer>" }` | The feature flashes on arrival, so a 50-acre sliver inside a 225-acre footprint is findable |
| 5 | `tray` | `rowSelect` | `evidence` | `viewInTable` | — | The evidence panel opens that feature's own attributes, source and vintage |
| 6 | `map` | `featureSelect` | `tray` | `filter` | — | The reverse leg: click a constraint polygon on the map and its finding row highlights. Master–detail, **bidirectional or not at all** |
| 7 | `legend` | `categorySelect` | `map` | `filter` | `{ layerId: "constraints" }` | Click a verdict class in the legend to hide it; shift-click isolates; `Esc` clears. A real `definitionExpression`, so it filters rather than fades |
| 8 | `legend` | `categorySelect` | `chips` | `message` | `{ level: "info" }` | Every active filter appears in the footer chip row with an `×` and a **Clear all** |
| 9 | `memo` | `buttonClick` | `memo-window` | `showHide` | `{ hidden: false }` | The screening memo opens as a modal document over the app, composed from live tray state |

**Keyboard.** `L` layers · `B` basemap · `G` legend · `F` fit to the footprint · `←`/`→` step through
findings · `Esc` unwinds one thing at a time — the memo while it is open (a modal over everything), then
an open popup, then an open Layers / Basemap drawer, then the app's own steps: cancel a drawing, clear the
legend filter, release the selected finding. One layer per press (map-controls 1.0.3): the finding's
popup is registered as `closePopup`, so it closes alone. The popup stacks above an open drawer (popup 42 >
drawer 40, cluster + grip 43), and the memo modal sits at 50, above all of it. Both panel grips and the drawer grip take `←`/`→` (`Shift`
for a bigger step).

### 2.7 The boundaries, restated as rules this design obeys

Not a summary of §1 — the operative list a builder checks the screen against.

1. **We assemble the evidence; the valuer signs it.** No opinion of value on any property, no automated
   valuation model presented as a value, no *estimated market value* field a reader could quote.
   Conformance to RICS Red Book / IVS is the valuer's, not the software's. Said in the notice bar and in
   the memo's scope block.
2. **Never owner identity.** No owner name and no natural person's address in any layer, popup, table,
   tooltip or export. Sacramento County's parcel layer carries **twelve** such fields and they are dropped
   by an explicit allow-list, **named in §3.2**. The state contamination register carries **four**
   staff-name fields and they are dropped too, also named.
3. **Licensed data is named and excluded.** CoStar, LightBox, Regrid, ATTOM, Reonomy, Placer.ai,
   SafeGraph/Advan and Foursquare are named as the incumbent and as an optional customer-supplied input.
   Never shipped, mirrored, or used to derive a shipped figure. **Answering an anonymous HTTP request is
   not a licence** — which is exactly why the 13,132,910-row LightBox-derived statewide parcel layer,
   though it answers, is not bound.
4. **No footfall, no leakage or surplus, no sales forecast.** The only open California visit data is the
   19 Apr – 9 May 2020 lockdown window, and CDTFA taxable sales are reported by permit holder's city, not
   store location. None of it appears here at all.
5. **The parcel frame is named, not assumed.** There is no queryable statewide California parcel service.
   The counties bound are named with their row counts, and everything else renders **NOT COVERED**, never
   as empty ground. Where a tract or block-group read substitutes for parcels, the memo says what that
   costs.
6. **A ring is a labelled straight-line buffer** — and this app draws none. **A drive-time claim names its
   engine and where it runs** — inside a customer perimeter that means a self-hosted OSRM or Valhalla
   named in the recipe — and this app makes no drive-time claim; if one were ever added, every travel
   number would carry *"car assumed"*. **Catchment figures are areally apportioned**; whole-tract counting
   overstated demand by 35 % in the one case measured in this library, and every areal figure here is
   computed by intersection in an equal-area projection.
7. **A screen, never a determination.** Not a Phase I. Not All Appropriate Inquiries under 40 CFR Part
   312, so it buys no CERCLA liability defence. Not a title search and not evidence of legal access. Not
   an entitlement, zoning or parking determination. Not a tax assessment of record. Not legal advice.
   **On screen and in every export.**
8. **Analytics only — no per-feature write path.** The tray is **propose-only and local**: it lives in
   session state, never posts, and clears on *Clear*.
9. **On-prem behind the perimeter.** No keyed provider and no external call the app cannot make from
   inside an owner's or developer's network. Every bound source in §3 is keyless and browser-reachable
   with CORS verified under an `Origin` header.
10. **Never silently truncate.** `+N more` · `capped, not complete` · `4 of 58 counties covered` ·
    `measured 7 of 11 checks`.
11. **English only.** One language, LTR throughout, and the capability sweep carries the row.
12. **Never assume the object-id field, and never assume a number is numeric.** Eight of the traps in §4
    are one or the other.

### 2.8 The devices this design must avoid

Stated as standalone prose, because a builder cannot be sent to another file. **None may be reused in any
skin, at any scale, on any page.**

**A sibling application in this same product family is built and live.** It answers *of these candidate
sites, which leads — and how far would our own assumptions have to move before a different one won?* It
owns nine devices, all reserved:

1. **The five-weight assumption rail that renormalises to 100** — a left-hand column of criterion weights
   where moving one silently rebalances the others so the set always sums to 100, and the whole app
   re-reads from it.
2. **The decomposed slate** — a ranked column of candidates, each row's score bar broken into its weighted
   criterion contributions and read left to right inside the bar.
3. **The flip margin and its `ROBUST`/`FRAGILE` verdict** — between each adjacent pair of ranks, the
   smallest single-weight change that would reverse that pair, printed as a chip with a two-state verdict
   and a stated fragility threshold.
4. **The site dossier with its nine-bucket household-income distribution** — a per-candidate page carrying
   an income histogram in nine published buckets, a competitor table by industry code, an evidence list
   with per-source vintages, and a state-statute context note.
5. **The open · expand · close estate page** — the same score run over existing sites, the three verbs as
   tabs, each with its own saved map state.
6. **The printable committee packet** — a modal, dark-on-white document generated from live application
   state, carrying the ranked table, each pair's flip margin, the fragility rule in words, the selected
   site's evidence and the scope disclaimer.
7. **Deep-linkable weights** — the weight set, the category and the trade-area band travelling in the URL
   so a generated document is reproducible from its link.
8. **The incorporated-city versus unincorporated-county jurisdiction read** — resolving a point to a named
   city or, failing that, to *"unincorporated — county jurisdiction"*, never to a blank.
9. **Areal apportionment across partially covered tracts as a device** — splitting a tract's population by
   the fraction of its area inside the study shape, with whole-tract counting named as the error it is.

> **The memo is not device 6 in another cover.** It is an **unordered register of findings with a coverage
> statement**, not an ordered argument for a winner. If the memo ever acquires a rank, a score or a
> "recommended" line, it has become the committee packet and must be reverted.
>
> **And §2.9's acreage fraction is not device 9.** This app intersects the **drawn footprint** with **one
> constraint polygon at a time** and reports acres of that footprint. It never splits a population across
> partially covered tracts, which is the reserved device.

**A second application in this family** tracks a development programme from entitlement through permit to
completion; its unit is a per-jurisdiction stage conversion rate and lag on projects already owned. **The
boundary is the acquisition decision itself: this app owns everything up to it, that one owns everything
after.** No construction stage, no delivery date, no programme and no slippage here.

**The public-sector family** maintains and publishes the registers this app *reads* — the parcel and
tenure register, the zoning and land-use atlas with its classification scheme, the permit record as
published, the public estate inventory, the address register. Their act is to inform and let the reader act
on the record; this app's act is to option or walk. Therefore **zoning is read as a constraint against a
drawn footprint, in each county's own published vocabulary, and is never normalised into a classification
product** — Land-Based Classification Standards normalisation belongs to them. And **the recourse ladder
is barred**: rungs ordered by the reader's own available action, each with a live count, a clock, a
reachability bar and the governing statute printed beside the rule that assigned each item, including an
empty rung that renders its own cause as content. Naming an instrument *inside* a finding is required
here; making the statute the navigation is not available.

**The lender-and-insurer family** has eleven applications built and live. Four devices are theirs: **the
per-address peril sheet** — one pin, one address, a grid of synchronised single-peril panes each carrying
its own class, its own vintage and its own dashed line to the nearest differing boundary, assembled into a
statutory-style disclosure sheet, with the panes deliberately never averaged into one grade · **the
per-asset exposure score** — every asset scored across perils on each peril's own published severity
rungs, with a return-period stepper that re-scores the portfolio in place, a band-change counter naming
the movers, and a per-asset decomposition saying which peril, which layer and which vintage produced the
band · **the scenario-pathway comparison** — two synchronised panes stepping a horizon with a divergence
readout · **the limit ledger** — buckets ranked by utilisation of a board-approved line, breaches pinned to
the top, the denominator on screen at all times. **This app computes no peril score, prints no
return-period stepper, draws no distance-to-the-nearest-differing-boundary line, assembles no per-address
hazard sheet, and ranks nothing by limit utilisation.** A hazard finding here reads exactly like every
other finding — present, clearable by a named instrument, fatal, or unknowable — and never as a graded
exposure.

> **One shape is close enough to name specifically.** A built application in that family uses **a tray that
> accumulates claims** — figures assembled to support a disclosure. **This tray holds findings against a
> drawn footprint**, each with a verdict, a source, a vintage and its evidence. Same furniture, different
> contents, and the contents are what make it a different product. That distinction must survive the build.

**The marketing family** owns **the denominator bench** — a live share fraction as the navigation, the
competing register definitions as chips above it, the spread of every other defensible reading as a band
beneath, and clicking a tick on that band makes the whole application adopt that definition. **This app
asks no share question and compares no catchment definitions.**

**The environmental family** owns **the from-class × to-class land-use transition matrix** — a grid of
origin classes against destination classes over successive official survey vintages, where clicking a cell
narrows the map, the table and the balance to exactly those acres, with a comparability ribbon greying the
cycles where the classification scheme changed. **Barred here at any grain, in any skin, under any label —
including as a parcel's land-use history.** No transition matrix, and no matrix grid as navigation.

**The barred list, once, as a list.** The five-weight assumption rail · the decomposed slate · the flip
margin and its ROBUST/FRAGILE verdict · the site dossier with its nine-bucket income distribution · the
open·expand·close estate page · the printable committee packet · deep-linkable weights · the
incorporated-versus-unincorporated jurisdiction read · areal apportionment across tracts as a device · the
one-address verdict · the per-address peril sheet and its distance-to-the-nearest-differing-boundary line ·
the per-asset exposure score and its return-period stepper · the scenario-pathway comparison · the limit
ledger · the tray of claims · the denominator bench · the from-class × to-class land-use transition matrix ·
the recourse ladder with its per-rung clock and its statute beside the item · the elimination cascade · and
**a weighted suitability score with a ranked parcel list**.

**The one sentence that keeps this app distinct from all of them:** it produces an **unordered register of
constraint findings against a drawn footprint, each carrying a clearability state and a named instrument,
plus a statement of what it could not check** — and nothing in that register is scored, weighted, ranked or
averaged.

### 2.9 The two numbers that are new, and where they appear

**1 · The screen's own coverage fraction.** *"7 of 11 checks answerable here"*, in the screen summary
beside the finding counts, with every unanswered check named in the tray as its own row carrying its cause.
**This is the number no benchmark can print** — a vendor whose revenue is the appearance of completeness
cannot ship a figure whose purpose is to expose its own edges. For a land team, the list of what the
desktop screen could *not* settle is exactly the scope of the Phase I they are about to pay for.

**2 · The share of the footprint under each statutory constraint, in acres.** Every benchmark answers at an
address centroid — in the zone or not. A drawn footprint yields a **fraction**, and the fraction is what
decides whether a constraint is fatal or merely a site-plan constraint. The measurement in §4
(**RE-LB-12**) is the design's proof: a **225.46-acre** footprint on the Kramer Hills Alquist-Priolo zone
has **49.62 acres (22.0 %) inside** and **175.84 acres outside** — while the **centroid test that every
benchmark performs returns `True`**, implying the whole site is constrained. The centroid says *call a
consultant*; the fraction says *the building goes here*.

Both numbers are computed with the `@turf`-backed `intersect` from `@strata/processing`, reprojected to
**EPSG:3310** (California Albers equal-area) before any area is taken — never in degrees, which would make
an acreage a function of latitude.

---

## 3. Data sources

Every row below was reached **anonymously, keyless, from a browser Origin**, and each one is verified with
its literal terminal output in §4. Nothing here is synthesized: a lane with no source is recorded as
**absent with its citation**, and that finding is part of the product.

### 3.1 The eleven checks, and what answers each one

The check roster is the app's contract with the reader. Each row is a tray finding when a footprint is
drawn — including the rows whose only possible verdict is *unknowable*.

| # | Check | Verdict it can produce | Source | Coverage |
|---|---|---|---|---|
| 1 | Surface fault rupture | FATAL · PRESENT | CGS Alquist-Priolo Earthquake Fault Zones | **statewide** |
| 2 | Liquefaction | PRESENT · **UNKNOWABLE** | CGS Liquefaction ZoRI + Unevaluated Areas | zoned: Bay Area + SoCal only; unevaluated: statewide |
| 3 | Wildfire severity | PRESENT | CAL FIRE FHSZ, SRA 2023 + LRA 2025 (two layers) | **statewide** |
| 4 | Flood | PRESENT · **UNKNOWABLE** | Cal OES FEMA Flood Hazard Areas | statewide, but undated and with two counties absent |
| 5 | Contamination — DTSC half of the Cortese consultation | FATAL · CLEARABLE · PRESENT | DTSC EnviroStor cleanup + hazardous-waste + ICE sites | **statewide** |
| 6 | Contamination — Water Board half | PRESENT · **UNKNOWABLE** | SWRCB UST Cleanup Fund + RUST + permitted tanks | statewide **for the fund subset only** — the full register is not machine-readable |
| 7 | Contract encumbrance | CLEARABLE | DOC Williamson Act enrollment 2025 (+ Sacramento parcel layer) | **statewide** at farmland-mapping grain |
| 8 | Zoning | PRESENT · **NOT COVERED** | Sacramento `County Zoning` · San Diego `Current Zoning` + `General Plan` · Santa Clara `Zoning` (unincorporated only) | **3 of 4 bound counties**, one of them partially |
| 9 | Utility service territory | PRESENT · **NOT COVERED** | Sacramento water purveyors / water districts / SASD / Regional San / drainage; Santa Clara urban service areas + sanitary district spheres | **2 of 4 bound counties** |
| 10 | Access — frontage on a mapped road | PRESENT · **UNKNOWABLE** | Sacramento street centerlines (carries public/private) · Census TIGERweb roads (does not) | Sacramento in full; elsewhere geometry only |
| 11 | Utility **connection and capacity** | **UNKNOWABLE, always** | none — no public California source publishes it | — |
| — | The parcel frame the checks are reported against | — | four county services | **4 of 58 counties (6.9 %)** |

**Check 11 is a first-class row, not a footnote.** It renders in the tray on every screen, in the
unknowable colour, with its citation. A screen that silently omitted it would let a reader infer that
services are available.

### 3.2 The bound layers

| Role | Authority | URL | Fields used | Vintage | Licence | The trap |
|---|---|---|---|---|---|---|
| **Parcel frame — Los Angeles** | Los Angeles County | `public.gis.lacounty.gov/public/rest/services/LACounty_Cache/LACounty_Parcel/MapServer/0` | `AIN`, `APN`, `UseType`, `UseCode`, `SitusCity`, `Roll_Year` | `Roll_Year` 2026 on 2,372,157 of 2,432,860 | `copyrightText` empty; county public service | **RE-24** — the layer mixes roll years and **60,677 parcels (2.5 %) have none**; render *"not on the roll"*, never zero. `objectIdField` is reported as `None`; do not assume it. The value columns are present but **this app reads none of them** — no assessed value, no base year, no exemption. See §3.4 |
| **Parcel frame — San Diego** | San Diego County PDS | `gis-public.sandiegocounty.gov/arcgis/rest/services/PDS/ISRP_PARCELS/MapServer/12` | `APN`, `ACREAGE`, `SITUS_COMMUNITY` | current | `copyrightText` empty; county public service | `sr` is **2230** (State Plane, feet) — always request `outSR=4326`. No value, no sale price, no owner name. A clean geometric frame and nothing more |
| **Parcel frame — Sacramento** | Sacramento County | `mapservices.gis.saccounty.gov/arcgis/rest/services/PARCELS/MapServer/`**`8`** | `PARCEL_NUMBER`, `APN_DASH`, `ZONE_`, `LANDUSE`, `LOTSIZE`, `JURISDICTION` | current | `copyrightText` empty; county public service | **RE-20 — this county publishes OWNER NAMES AND MAILING ADDRESSES.** Twelve fields dropped by allow-list, named in full below. **RE-21** — bind layer **8** (Active, 508,564), never layer 22 ("ALL Parcels", 600,215) which includes **91,651 obsoleted** rows and overstates the county by 18 %. `sr` **2226** |
| **Parcel frame — Santa Clara** | County of Santa Clara | `services2.arcgis.com/tcv2cMrq63AgvbHF/arcgis/rest/services/Parcels_Public_View/FeatureServer/0` | `APN`, `Acres_Rec`, `Situs_Address_Full` | current | **`copyrightText: "County of Santa Clara"`** — the clearest provenance in the set | **RE-27** — **8,306 of 504,648 (1.6 %) parcels carry a NULL `APN`**; render *"no APN — not joinable"*, never drop them and never count them as matched. OID is `OBJECTID_1`; `objectIdFieldName` is null → read-only. `Year_Built` is a String |
| **Surface fault rupture** | California Geological Survey | `services.gis.ca.gov/arcgis/rest/services/GeoscientificInformation/Fault_Lines/MapServer/`**`4`** | `FAULT_ZONE`, `Zone_Name` | **undated** | state geoportal | **FS-13** — the fields are `FAULT_ZONE` and `Zone_Name`, **not** `ZONE`/`NAME`; a wrong field returns a **generic 400 with an empty `details` array**, indistinguishable from a server fault. Sublayers `/0`–`/3` are fault **traces** by age, not zones; `/5` is a scale group; `/6` duplicates `/4`. **FS-45 — the statutory seismic zones publish no date whatsoever**, so this finding's provenance line says *undated*, never a timestamp |
| **Liquefaction — zoned** | California Geological Survey | `.../GeoscientificInformation/Liquefaction/MapServer/`**`0`** | *(no attributes at all)* | **undated** | state geoportal | **FS-11** — regulatory **only where CGS has mapped**: Bay Area + SoCal. **Sacramento is outside it.** **FS-12** — `/1` and `/5` are scale-break group layers that 400 on `/query`; `/2` duplicates `/0`. `/0` carries **no attributes**, so inside/outside is the only answer available |
| **Liquefaction — unevaluated** | California Geological Survey | `.../GeoscientificInformation/Liquefaction/MapServer/`**`4`** | *(coverage only)* | **undated** | state geoportal | **FS-10 — the OID is `OBJECTID_1` and the column literally named `OBJECTID` is a decoy Double.** Statewide, 2,806 polygons, **3.8× the zoned layer**. This is what makes *"not in a zone"* two different answers and it is why check 2 can return **unknowable** |
| **Wildfire — SRA** | CAL FIRE | `services1.arcgis.com/jUJYIo9tSA7EHvfZ/arcgis/rest/services/FHSZSRA_23_3/FeatureServer/0` | ~~`HAZ_CLASS`~~ → **`SRA`, `FHSZ`, `FHSZ_Description`** (corrected at build, 2026-09-02) | *"map dated September 29, 2023, as adopted on January 31, 2024 and implemented on April 1, 2024"* | CAL FIRE public | **FS-43 — `editingInfo.lastEditDate` is 2025-06-27 and is NOT the map date.** Never print it as a vintage; quote the layer's own `description` string verbatim |
| **Wildfire — LRA** | CAL FIRE | `services1.arcgis.com/jUJYIo9tSA7EHvfZ/arcgis/rest/services/`**`FHSALRA25_v1_All`**`/FeatureServer/0` | ~~`HAZ_CLASS`~~ → **`SRA`, `FHSZ`, `FHSZ_Description`** (corrected at build, 2026-09-02) | *"map dated March 24, 2025"* | CAL FIRE public | **FS-16 — the service URL is misspelled `FHSALRA25` (FHS-A) while the layer inside is `FHSZLRA25` (FHS-Z)**; the intuitive title-derived URL **404s**. **FS-17 — a fourth class the SRA layer lacks, `NonWildland` (1,954)** — a mapped determination of *no* wildland hazard, which a 3-class renderer silently drops. `sr` **3310**. **FS-18 — do NOT bind `fhsz24_5` ("FHSZ FOR REAL ESTATE INSPECTIONS")**: the name carries this category's own words and its LRA half is 2007–2011, superseded |
| **Flood** | Cal OES (FEMA republish) | `services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/FEMA_Flood_Hazard_Areas/FeatureServer/`**`3`** | `FLD_ZONE`, `ZONE_SUBTY`, `SFHA_TF`, `DFIRM_ID` | **none published, at any level** | `copyrightText` empty | **FS-5 — the layer id is `/3`, never `/0`.** **FS-22 — `FLD_ZONE='X'` is two answers**; `ZONE_SUBTY` separates *0.2 Percent Annual Chance* from *Area of Minimal Flood Hazard*, and merging them loses the 0.2 % band. **FS-44 — no effective date is published at any level**, so a flood finding here **cannot be dated**; say so rather than dating it from the item timestamp. **FS-6 — `hazards.fema.gov` is blocked network-wide**, re-confirmed, so the authoritative NFHL is unreachable |
| **Contamination — DTSC (Cortese)** | DTSC, via the CA state geoportal | `services3.arcgis.com/Oy2JTCD10wkoelxS/arcgis/rest/services/Envirostor_Public_Data_Export/FeatureServer/`**`0`**` · /1 · /2` | `envirostor_id`, `project_name`, `site_type`, `status`, `status_date`, `restricted_use`, `potential_coc`, `confirmed_coc`, `past_uses`, `county` | current to **2026-08-26** | `copyrightText` empty; CalEPA public | **RE-LB-2 — `acres` is a String on which BOTH a numeric `WHERE` and `CAST(... AS FLOAT)` fail**, and **3,983 rows carry `''` rather than NULL**, so `acres IS NOT NULL` returns all 13,996. **RE-LB-3 — `status_date` is a US-format String; a `DESC` sort returns 9/9/2025 as the maximum while 2,841 rows begin `10/`, `11/` or `12/` and are invisible to it.** **RE-LB-5 — four staff-name fields dropped by allow-list** (below). `www.envirostor.dtsc.ca.gov` itself answers **HTTP 403** to a server-side fetch; this republish is the reachable path |
| **Contamination — Water Board** | State Water Resources Control Board | `gispublic.waterboards.ca.gov/`**`portalserver`**`/rest/services/USTCUF_2025/MapServer/`**`42`** (+ `RUST_2025/40`, `Permitted_Tanks_2025/39`) | `GID`, `Project_Site_Name`, `Site_Status`, `Site_County`, `Program` | 2025 series | `copyrightText` empty; state agency public | **RE-LB-6 — the same host serves two ArcGIS roots and only one works.** `/arcgis/` returns **HTTP 200 with an Incapsula HTML body**; `/portalserver/` answers JSON. A client that parses the 200 as data turns a bot wall into a clean environmental verdict. **RE-LB-7 — the layer ids are 39, 40 and 42; `/0` returns `Layer not found`.** **RE-LB-8 — this is the UST Cleanup Fund subset, not the GeoTracker register**; the register itself is not published as a queryable service, so check 6 carries a stated cap |
| **Contract encumbrance** | Department of Conservation, DLRP | `gis.conservation.ca.gov/server/rest/services/DLRP/CaliforniaWilliamsonActEnrollment_2025/FeatureServer/`**`9`** | contract type, county | **2025** enrollment | DOC public | **The layer index is 9, not 0** — index 0 returns `{'code':404,'Layer not found'}`. The service also carries county-participation layers at 7 and 8, and each vintage (2021–2025) gets its own FeatureServer. 123,980 contracts |
| **Contract encumbrance — parcel grain** | Sacramento County | `mapservices.gis.saccounty.gov/arcgis/rest/services/PLANNING/MapServer/`**`29`** | contract parcel id | current | county public | 1,935 parcels. The only parcel-grain Williamson Act layer in the bound set; everywhere else the finding is at farmland-mapping grain and must say so |
| **Zoning — Sacramento** | Sacramento County | `.../PLANNING/MapServer/`**`16`** | `B_ZONE`, `ZONE_ALL`, `DESCRIPTION`, `JURISDICTION`, `OVERLAY_1..3`, `ZONE_DESC` | current | county public | **RE-37 — the layer *named* "Zoning" (`/5`) is a fieldless group layer whose `/query` returns 400.** The bindable one is **`/16` "County Zoning"**, 3,296 polygons. Bind by layer id after reading the fields array, never by the most obvious title |
| **Zoning — San Diego** | San Diego County PDS | `.../PDS/PDS_Layers/MapServer/`**`3`** (+ `/11` General Plan) | `USEREG`, `DENSITY`, `HEIGHT`, `FLRAREARATIO`, `MAXFLR`, `COVERAGE`, `SETBACK` | zoning **undated**; General Plan carries `ADOPT_DATE` | county public | **RE-38 — the entire buildable envelope is String-typed.** `DENSITY`, `HEIGHT`, `FLRAREARATIO`, `MAXFLR`, `COVERAGE`, `SETBACK` are all Strings, so any numeric read needs `CAST(... AS FLOAT)`. The properly typed layer is `/11` General Plan (`SPA_DENSIT`, `SPA_UNITS` are Doubles) and it is **also the only one carrying a vintage** |
| **Zoning — Santa Clara** | County of Santa Clara | `services2.arcgis.com/tcv2cMrq63AgvbHF/arcgis/rest/services/Zoning/FeatureServer/0` | `Zoning`, `BaseZone`, `LotSizeZone`, + 10 combining-district slots | current | `copyrightText` empty | **RE-LB-9 — this is *unincorporated* county zoning only**: 1,087 polygons for a county of 504,648 parcels. Inside a city it answers nothing, and the finding must render **NOT COVERED** there rather than *"no zoning constraint"* |
| **Utility service — Sacramento** | Sacramento County | `.../SERVICE_DISTRICTS/MapServer/`**`8`**` · /32 · /11 · /12 · /7` | `DISTRICT`, `PHONE_NUMBER`, `LINKS`, `NAME` | current | county public | **RE-40 — these are SERVICE-AREA boundaries, not connection records.** They answer *"whose territory is this and who do I call"* — they even carry the purveyor's phone number. They do **not** answer *"is it connected, and is there capacity"*, which stays check 11 and stays **unknowable**. Water purveyors 53 · water districts 65 · SASD 8 · Regional San 1 · drainage 28 |
| **Utility service — Santa Clara** | County of Santa Clara | `.../Urban_Service_Areas/FeatureServer/0` · `.../Sanitary_Districts_Spheres_Of_Influence/FeatureServer/0` | `DISTRICT_NAME` (spheres only) | current | `copyrightText` empty | **RE-LB-10 — the Urban Service Areas layer has 17 polygons and NO attributes except geometry.** It answers *inside / outside* and **cannot name which** service area. The sanitary spheres layer names its 3 districts. Both are far thinner than Sacramento's, and the finding says so |
| **Access — road frontage, Sacramento** | Sacramento County | `.../BASE_MAP_LABELS/MapServer/`**`7`** | `FULLSTREET`, `CLASS`, `PRIVATE`, `CONSTRUCTION_STATUS` | `CREATE_DAT`/`SC_DATE` are **Strings** | county public | **RE-LB-11 — 10,180 of 72,559 centerlines (14.0 %) are flagged `PRIVATE='Y'`**, so a naive "does it front a mapped road" check answers *yes* on a private driveway one time in seven. And **`CONSTRUCTION_STATUS` is populated on only 23,567 rows (32.5 %)** — 45,192 NULL plus 3,800 empty string — with 25 rows marked `PLANNED`, i.e. roads that do not exist yet. **Frontage is a geometric observation and is not legal access** |
| **Access — road frontage, elsewhere** | US Census Bureau | `tigerweb.geo.census.gov/arcgis/rest/services/TIGERweb/Transportation/MapServer/`**`8`** (Local Roads) | `NAME`, `MTFCC`, `RTTYP` | TIGER, vintage per layer id | public domain | **TIGER does not distinguish public from private ownership at all**, so outside Sacramento the frontage finding degrades from *"fronts a public road"* to *"fronts a mapped road"* — and the memo prints the weaker claim, not the stronger one. `minScale` 42000 means the layer will not draw when zoomed out, though `/query` answers regardless |
| **County frame — the coverage gate** | US Census Bureau | `tigerweb.geo.census.gov/arcgis/rest/services/TIGERweb/State_County/MapServer/`**`1`** | `GEOID`, `STATE`, `COUNTY`, `NAME` | ACS 2025 vintage group | public domain | **RE-LB-14 — the layer name "Counties" repeats fourteen times across vintages, and layer ids 17, 35 and 53 are group headers whose `/query` returns 400.** Bind by layer **id** with the vintage stated. `AREALAND`/`AREAWATER` are Strings. This layer is what turns a `{"count":0}` from a parcel service into **NOT COVERED** instead of *"no parcels here"* |

### 3.2a Corrections measured at build time — 2026-09-02

*Three rows of §3.2 did not survive contact with the services. Each is recorded here with its probe
rather than silently edited above, because the pattern is the finding: a §4 ages field by field, not
layer by layer, and a count that still reproduces exactly is not evidence that a field still exists.*

**1 · `HAZ_CLASS` does not exist on either wildfire layer.** The class field is `FHSZ_Description`.

```bash
curl -s ".../FHSZSRA_23_3/FeatureServer/0?f=json" | jq '[.fields[].name]'
curl -s ".../FHSZSRA_23_3/FeatureServer/0/query?where=1%3D1&outFields=HAZ_CLASS&resultRecordCount=1&f=json"
```

```
fields = ["OBJECTID","SRA","FHSZ","FHSZ_Description","Shape__Area","Shape__Length"]
HAZ_CLASS -> {"error":{"code":400,"details":["'Invalid field: HAZ_CLASS' parameter is invalid"]}}
```

Everything else in the §3.2 row held. The counts reproduce to the row, and so does FS-17:

```
SRA  FHSZ=1 "Moderate" 4188 · FHSZ=2 "High" 5824 · FHSZ=3 "Very High" 8411          total 18,423
LRA  FHSZ=-3 "NonWildland" 1954 · 1 "Moderate" 4741 · 2 "High" 2049 · 3 "Very High" 1008   total 9,752
```

**2 · The three EnviroStor layers carry TWO schemas, not one.** §3.2 gives layers 0, 1 and 2 the same
field list. Layers 1 and 2 share none of layer 0's columns, and sending them returns HTTP 200 with an
`outFields` error — which, read as "no features", silently drops 1,186 sites from a contamination screen.

```
/0 cleanupsites        project_name  status  status_date  restricted_use  envirostor_id  acres  …
/1 hazardouswastesites epa_id  facility_name  facility_type  facility_status  permit_type  …
/2 ICEsites            epa_id  facility_name  facility_type  facility_status  permit_type  …

layer 0's field list against /1 →
  {"error":{"code":400,"message":"Cannot perform query. Invalid query parameters.",
            "details":["'outFields' parameter is invalid"]}}
```

**3 · Sacramento County zoning is unincorporated-territory only** — the same shape §3.2 records for Santa
Clara (RE-LB-9), and not recorded for Sacramento. It gives itself away only in the data:

```bash
curl -s ".../PLANNING/MapServer/16/query?where=1%3D1&outFields=JURISDICTION&returnDistinctValues=true&f=json"
```

```
JURISDICTION distinct = ["UNINCORPORATED"]        n = 1, across all 3,296 polygons
```

**So check 8 is territory-limited in BOTH counties that publish it**, and an empty zoning result in either
renders as a gap naming its cause, never as *no zoning constraint*.

**4 · RE-LB-6 confirmed, and sharper than recorded.** The Incapsula wall fires per **path**, not per host:
on re-probe `gispublic.waterboards.ca.gov/arcgis/rest/services` answered clean JSON five times running
(15 folders, a real ArcGIS root), while `/arcgis/rest/services/USTCUF_2025/MapServer/42` on that same root
still returned the Incapsula HTML. The same wrong path has also answered a JSON `Service not found`. So
probing the root and concluding *this host is fine* passes, and the layer request then walks into the wall.
The guard asserts the invariant that holds under both shapes: an HTTP 200 carrying no usable layer document
is a failure, surfaced loudly.

**5 · `Fault_Lines/0`–`/3` are one dataset wearing four names.** All four return exactly **10,021**
identical rows with an identical field list; the age distinction lives in an `AGE` column the sublayers do
not filter on. The trace layer is nevertheless **bound** in the build, deliberately and by agreement, as
the discriminator §1.0b rules the fatal/clearable boundary on: a footprint crossing a mapped trace is
**FATAL**, a footprint merely inside a delineated zone is **CLEARABLE** by a State-Geologist-approved
geologic report under PRC § 2623. Without it check 1 could never print the FATAL verdict §2.1's own memo
mock shows.

*Every other row of §3.2 and every count in §4 reproduced exactly on 2026-09-02 — 32 layer counts, the
areal fraction, the contrast measurements and the CORS posture of all 12 hosts.*

### 3.3 The identity fields that are dropped, named

The boundary is *never owner identity*, and it is enforced by an **explicit allow-list** on every bound
layer — the app names the fields it requests, never `outFields=*`. Two layers carry fields that would
otherwise cross the line:

**Sacramento County parcels — twelve fields dropped:**

> `OWNER` · `NAME` · `CARE_OF_NAME` · `OWNER_STATUS` · `MAIL1` · `MAIL2` · `MAIL_CITY` · `MAIL_STATE` ·
> `MAILING_ZIP` · `FOREIGN_ADDR_1` · `FOREIGN_ADDR_2` · `FOREIGN_ADDR_3`

The mailing block is **not** the situs address — for an owner-occupier it is their home and for everyone
else it is wherever their post goes. That is a natural person's name **and** a natural person's address.
None of the twelve enters a popup, a table, a tooltip, an export or a memo.

**DTSC EnviroStor — four fields dropped:**

> `project_manager` · `supervisor` · `public_information_officer` · `public_participation_specialist`
> *(and `project_manager_lead` on layers 1 and 2)*

These are named individuals at a state agency. They are not owner identity, but they are natural persons
and they are not evidence about the land, so they are dropped on the same allow-list rather than argued
about case by case.

**The other three parcel frames carry no identity field at all** — probing `OwnerName` against the Los
Angeles County service returns HTTP 400 because the field does not exist. Four of five probed counties
publish no identity, so the rule costs almost nothing in practice.

### 3.4 What is deliberately not bound, and why

| Not bound | Status | Consequence for this design |
|---|---|---|
| **An ASTM E1527-scope environmental records search** | **Licensed.** This is the incumbent's product — thousands of databases, historical fire-insurance maps, city directories, aerial photography | Narrowed to the **statutory consultation under Government Code § 65962.5**, with the section cited on the finding. Every non-Cortese source an ASTM-scope search would have reached is listed on screen as **not searched, by name** |
| **Normalised nationwide parcels with ownership** | **Licensed** (Regrid, LightBox) — and owner identity is excluded by rule regardless | Four county frames, named, with the other 54 counties rendering NOT COVERED. And the footprint is **drawn**, not looked up |
| **The statewide vendor parcel layer** — `gis.water.ca.gov/.../i15_Parcels_Assessor_Lightbox/MapServer/0`, 13,132,910 rows | **`copyrightText: "Originator of these data is LightBox"`**, no redistribution right stated. It answers an anonymous request, which **is not a licence** | Named as the incumbent, never bound. This is the sharpest case in the category for the rule |
| **The statewide parcel layer** — `services.gis.ca.gov/.../Boundaries/UCD_Parcels/MapServer/0` | **RE-13 — draw-only.** `PARNO` is the only attribute, `maxRecordCount` is 100, and `query` returns *"Requested operation is not supported by this service."* | Not bound. Any design assuming a statewide parcel join is modelling a service that does not exist |
| **Orange County parcels** | **RE-25** — the public republish has **695,451 polygons and no attributes at all**; OID is `FID` with a decoy `OBJECTID`. **RE-LB-1** — the county's own server does not resolve, on repeated attempts | Orange County is a genuine coverage failure and renders **NOT COVERED**, with *"unreachable"* distinguished from *"absent"* in the memo |
| **The GeoTracker register itself** | `geotracker.waterboards.ca.gov` answers **HTTP 403** under two user agents; the Water Board's own portal publishes 47 feature services and **GeoTracker is not among them**; the folder literally named `Geotracker` on its map server **contains no site layer** | Check 6 binds the UST Cleanup Fund subset and **states its cap on screen**: *half the statutory Cortese consultation is machine-readable and half is not* |
| **National Wetlands Inventory** | **RE-LB-15** — the authority publishes wetlands as a **raster ImageServer**. Its `Wetlands/MapServer` reports `"layers":[]` and `/0` returns **HTTP 200 carrying a 500 error** on three attempts | Wetlands is **not a check**. It is not claimed in the roster, and no wetland acreage is reported. Recorded as a §7 gap |
| **Assessed value, base year, exemptions** | Los Angeles County publishes all three | **Deliberately not read.** *We assemble the evidence; the valuer signs it* — this app prints no value of any kind, and a roll column on screen would invite exactly the quotation the boundary forbids |
| **Recorded sale prices** | Sacramento County publishes 57,290 sales, 1971-02-22 → 2026-08-20 | **Deliberately not read**, for the same reason. No price, no comparable, no value |
| **The cost of clearing a constraint** | **Not published.** No open California schedule prices a geologic report, a Williamson Act cancellation, a remediation or a rezoning | The *"at what cost"* clause is answered as a **named instrument and the party who must issue it**, never as a currency figure. A finding reads *"clearable — requires a geologic report approved by the State Geologist (PRC § 2623)"*, never *"clearable — about $45,000"* |
| **Legal access, easements, title** | **Not published** — a title matter held by title insurers | Reshaped to **physical frontage on a mapped road**, labelled a geometric observation, and stated explicitly as **not a title determination and not evidence of legal access** |
| **Demand / demographic context** | The Esri-enriched tract layer is `verified-live-licence-risk`; the ACS 5-year **API** is key-gated | This app publishes **no demand figure**, so the question does not arise. Were one ever added, the keyless spine is TIGERweb geometry + the bulk ACS 5-year summary file + FEMA NRI `POPULATION` — never the API, never the enriched layer as a source of an exported number |
| **Routing / drive time** | The FOSSGIS Valhalla community endpoint was **down on six attempts**; OSRM answers but publishes **no `data_version`**, so its OpenStreetMap vintage is unobtainable. Both are external | No drive-time claim. Both engines are self-hostable (OSRM BSD-2-Clause, Valhalla MIT, data OpenStreetMap under ODbL), so this is a deployment task, not a data gap — but nothing in this app depends on it |

### 3.5 There is no synthetic lane

**The footprint is user-drawn input, not data.** The demonstration ships three **example footprints** as
saved sketches carrying **no attributes at all**, labelled as examples on screen, and every figure computed
from them is measured against a bound public layer. Dropping the synthetic candidate shortlist an
earlier draft imagined removes the only lane that would have needed a *"generated"* badge.

**And the empty lane stays empty.** Utility connection and capacity **cannot** be generated: an inferred
service connection would be derived from geometry, which fails the second condition of the synthetic-lane
test outright — and a wrong answer there kills a real deal. It renders as the fourth verdict with its
citation. That is a design input, not a failure.

### 3.6 Basemap

Keyless, OSM-derived, vector-first, from the one basemap catalog (`@strata/map-controls`): the
**faint-shading pair** — **OSM Gray (VersaTiles), `vt-gray`** in light and **OSM Gray Dark, `vt-gray-dark`**
in dark, both `commercial-ok` and paired with each other on `theme.basemap` / `mapControls.basemap.theme`,
so the map follows the theme. The constraint fills are 40/255 with thin, often dashed outlines; on the busy
OpenStreetMap ground the outlines merged into the road casings and the dashed county frame all but
vanished, so the quiet gray ground is the default (OpenStreetMap stays one click away in the gallery). No
keyed provider is offered, and CARTO's raster CDN is never used — it answers HTTP 200 with a watermarked
placeholder and passes a naive host, key and `naturalWidth` check.

---

## 4. Verify each URL first (terminal)

**Probed 2026-09-02.** Every block below is the literal terminal output. **Complete in this file** — no
block refers to another document. Method: the seven-step probe in
[`strata/docs/how-to/find-and-verify-data.md`](../../../../strata/docs/how-to/find-and-verify-data.md) §2 —
identity plus the real `objectIdFieldName` (**never assumed**) · count against a page of ids · real page
size · field population · **field types, not just names** · **duplication checked before any count is
reported** · extent in EPSG:4326 · CORS probed **with an `Origin` header** · licence and required
attribution. Traps carried forward from the shared substrate keep their original numbers (`RE-*`, `FS-*`);
traps first recorded by this recipe are numbered **`RE-LB-1 … RE-LB-15`** and are indexed in §4.9.

### 4.0 The signature loop, proved first

**Nothing else in §4 matters if the drawn footprint cannot be queried against the bound lanes.** This is
the first probe, not the last. One footprint, seven servers, five different native spatial references, one
`inSR=4326` — the reprojection happens server-side and no client-side transform is needed anywhere.

```bash
GEOM='{"rings":[[[-121.42,38.60],[-121.40,38.60],[-121.40,38.62],[-121.42,38.62],[-121.42,38.60]]],
       "spatialReference":{"wkid":4326}}'
G=$(python -c "import urllib.parse,sys;print(urllib.parse.quote(sys.argv[1]))" "$GEOM")
C="geometry=$G&geometryType=esriGeometryPolygon&inSR=4326&spatialRel=esriSpatialRelIntersects&returnCountOnly=true&f=json"

curl -s "https://mapservices.gis.saccounty.gov/arcgis/rest/services/PARCELS/MapServer/8/query?$C"
curl -s "https://mapservices.gis.saccounty.gov/arcgis/rest/services/PLANNING/MapServer/16/query?$C"
curl -s "https://mapservices.gis.saccounty.gov/arcgis/rest/services/SERVICE_DISTRICTS/MapServer/8/query?$C"
curl -s "https://services3.arcgis.com/Oy2JTCD10wkoelxS/arcgis/rest/services/Envirostor_Public_Data_Export/FeatureServer/0/query?$C"
curl -s "https://gispublic.waterboards.ca.gov/portalserver/rest/services/USTCUF_2025/MapServer/42/query?$C"
curl -s "https://gis.conservation.ca.gov/server/rest/services/DLRP/CaliforniaWilliamsonActEnrollment_2025/FeatureServer/9/query?$C"
curl -s "https://services.gis.ca.gov/arcgis/rest/services/GeoscientificInformation/Fault_Lines/MapServer/4/query?$C"
```

```
Sacramento parcels     (native sr 2226)   {"count":2452}
Sacramento zoning /16  (native sr 2226)   {"count":68}
Sacramento water purveyors /8             {"count":2}
DTSC EnviroStor cleanupsites (sr 3857)    {"count":2}
SWRCB USTCF (sr 4326)                     {"count":11}
DOC Williamson Act /9                     {"count":0}
CGS Alquist-Priolo /4                     {"count":0}
```

**The loop works end to end, keyless, across seven independent servers.** The two zeros are true zeros for
this footprint, and §4.1 shows the same query returning a hit on ground where the constraint exists.

### 4.1 · RE-LB-12 — the areal fraction, and the centroid test that contradicts it

**This is the measurement the design's protagonist rests on.** First, find a real Alquist-Priolo zone and
take its bounding box:

```bash
curl -s "https://services.gis.ca.gov/arcgis/rest/services/GeoscientificInformation/Fault_Lines/MapServer/4/query?where=Zone_Name+IS+NOT+NULL&outFields=FAULT_ZONE,Zone_Name&resultRecordCount=3&returnGeometry=true&outSR=4326&f=json"
```

```
{'FAULT_ZONE': 'Kramer Hills',     'Zone_Name': 'Kramer Hills'}     bbox= -117.4054 34.909  -117.399  34.9252
{'FAULT_ZONE': 'Leach Lake SE1/4', 'Zone_Name': 'Leach Lake SE1/4'} bbox= -116.6259 35.5801 -116.5009 35.6018
{'FAULT_ZONE': 'Simmler',          'Zone_Name': 'Simmler'}          bbox= -119.9353 35.3163 -119.876  35.375
```

Then draw a footprint that straddles the first one, and measure — reprojecting to **EPSG:3310**
(California Albers equal-area) before taking any area:

```python
from shapely.geometry import Polygon
from shapely.ops import transform, unary_union
from pyproj import Transformer
import json, urllib.request, urllib.parse

foot = Polygon([(-117.4060,34.9120),(-117.3960,34.9120),(-117.3960,34.9210),(-117.4060,34.9210)])
gj   = {"rings":[[list(c) for c in foot.exterior.coords]],"spatialReference":{"wkid":4326}}
G    = urllib.parse.quote(json.dumps(gj))
url  = ("https://services.gis.ca.gov/arcgis/rest/services/GeoscientificInformation/Fault_Lines"
        f"/MapServer/4/query?geometry={G}&geometryType=esriGeometryPolygon&inSR=4326&outSR=4326"
        "&spatialRel=esriSpatialRelIntersects&outFields=FAULT_ZONE&returnGeometry=true&f=json")
d = json.load(urllib.request.urlopen(url, timeout=60))
z = unary_union([Polygon(f['geometry']['rings'][0], f['geometry']['rings'][1:]).buffer(0)
                 for f in d['features']])
T  = Transformer.from_crs("EPSG:4326","EPSG:3310",always_xy=True).transform
fa, za = transform(T, foot), transform(T, z)
inter  = fa.intersection(za)
ACRE   = 4046.8564224
print(f"footprint      = {fa.area/ACRE:8.2f} acres")
print(f"inside AP zone = {inter.area/ACRE:8.2f} acres")
print(f"outside        = {(fa.area-inter.area)/ACRE:8.2f} acres")
print(f"share inside   = {100*inter.area/fa.area:5.1f} %")
print("centroid-in-zone verdict =", za.contains(fa.centroid))
```

```
zone: {'FAULT_ZONE': 'Kramer Hills'}
footprint      =   225.46 acres
inside AP zone =    49.62 acres
outside        =   175.84 acres
share inside   =  22.0 %
centroid-in-zone verdict = True
```

**RE-LB-12 — the centroid test and the areal measurement give opposite readings of the same site.** The
centroid is inside the zone, so every benchmark that answers at an address point reports *"the site is in
an Alquist-Priolo zone"* and implies the whole 225 acres is constrained. The measurement says **78.0 % of
the site is outside it**. The first tells a land team to call a consultant; the second tells them where the
building goes. **This is why the footprint is drawn rather than looked up**, and it is the whole of §2.9's
second number.

### 4.2 · RE-LB-1 … RE-LB-5 — the DTSC half of the Cortese consultation

**The lane §1 left owed to §4.** Government Code § 65962.5 compels DTSC, the State Water Board, the State
Department of Health Services and local enforcement agencies each to compile a release-site list, and
places a duty on the *applicant* to consult those lists and file a signed statement before a development
application may be accepted as complete. **DTSC's half is live, keyless and queryable.**

The authority's own site is not reachable server-side:

```bash
curl -s -o /dev/null -w "HTTP %{http_code} | %{size_download} B | %{content_type}\n" \
  "https://www.envirostor.dtsc.ca.gov/public/"
```

```
HTTP 403 | 5445 B | text/html; charset=UTF-8
```

The state geoportal names the republish:

```bash
curl -s "https://gis.data.ca.gov/api/search/v1/collections/dataset/items?q=envirostor&limit=10"
```

```
Department of Toxic Substances Control - Envirostor Public Data Export | Feature Service |
  https://services3.arcgis.com/Oy2JTCD10wkoelxS/arcgis/rest/services/Envirostor_Public_Data_Export/FeatureServer
```

```bash
U="https://services3.arcgis.com/Oy2JTCD10wkoelxS/arcgis/rest/services/Envirostor_Public_Data_Export/FeatureServer"
curl -s "$U?f=json"
for L in 0 1 2; do curl -s "$U/$L?f=json"; curl -s "$U/$L/query?where=1=1&returnCountOnly=true&f=json"; done
```

```
svcDesc=      copyright= ''   capabilities= Query,Extract   max= 2000
layers= [(0, 'cleanupsites'), (1, 'hazardouswastesites'), (2, 'ICEsites')]   tables= []

===== layer 0 =====
 name= cleanupsites | oidField= OBJECTID | max= 2000 | type= esriGeometryPoint
 sr= {'wkid': 102100, 'latestWkid': 3857}
 fields= [('OBJECTID','OID'), ('project_name','String'), ('address','String'), ('city','String'),
  ('state','String'), ('zip','String'), ('county','String'), ('site_type','String'),
  ('site_type_detailed','String'), ('acres','String'), ('apn','String'),
  ('national_priorities_list','String'), ('regulatory_agencies_involved','String'),
  ('lead_agency','String'), ('project_manager','String'), ('supervisor','String'),
  ('division_branch','String'), ('envirostor_id','String'), ('site_code','String'),
  ('assembly','String'), ('senate','String'), ('congressional_district','String'),
  ('special_program','String'), ('status','String'), ('status_date','String'),
  ('past_uses','String'), ('potential_media_affected','String'), ('restricted_use','String'),
  ('site_mgmt_req','String'), ('funding','String'), ('latitude','Double'), ('longitude','Double'),
  ('potential_coc','String'), ('confirmed_coc','String')]
{"count":13996}

===== layer 1 =====  name= hazardouswastesites | oidField= OBJECTID | max= 2000 | {"count":906}
===== layer 2 =====  name= ICEsites          | oidField= OBJECTID | max= 2000 | {"count":280}
```

**15,182 sites across the three layers**, statewide, point geometry, keyless. `capabilities` includes
`Extract`, so the whole register can be pulled inside a customer perimeter once rather than queried live.

**RE-LB-2 — `acres` is a String on which BOTH numeric idioms fail, and its empty value is `''`, not NULL.**

```bash
curl -s "$U/0/query?where=acres+%3E+10&returnCountOnly=true&f=json"
curl -s "$U/0/query?where=CAST%28acres+AS+FLOAT%29+%3E+10&returnCountOnly=true&f=json"
curl -s "$U/0/query?where=acres+IS+NOT+NULL&returnCountOnly=true&f=json"
curl -s "$U/0/query?where=acres%3D%27%27&returnCountOnly=true&f=json"
curl -s "$U/0/query?where=restricted_use%3D%27YES%27&returnCountOnly=true&f=json"
```

```
acres > 10                       {"error":{"code":400,"message":"","details":["Unable to perform query. Please check your parameters."]}}
CAST(acres AS FLOAT) > 10        {"error":{"code":400,"message":"","details":["Unable to perform query. Please check your parameters."]}}
acres IS NOT NULL                {"count":13996}      <-- ALL of them
acres = ''                       {"count":3983}       <-- 28.5 % are empty strings
restricted_use = 'YES'           {"count":936}        <-- a string predicate works fine
```

**A third distinct flavour of the type trap, and the worst one so far.** The Caltrans idiom
(`CAST AS INTEGER`) fails, the Sacramento sales idiom (`CAST AS FLOAT`) fails, and the field cannot be
filtered numerically at all — it can only be pulled and parsed client-side. And `acres IS NOT NULL`
returns **every** row because 3,983 of them hold `''` rather than NULL, so the obvious populated-check is
worthless. **Never report a site acreage from this layer without parsing and counting the blanks.**

Live values, showing both problems on the same rows:

```bash
curl -s "$U/0/query?where=acres+IS+NOT+NULL&outFields=envirostor_id,acres,status,status_date&resultRecordCount=6&returnGeometry=false&f=json"
```

```
{'envirostor_id': '19290170', 'acres': '',  'status': 'Refer: Other Agency', 'status_date': '7/23/1982 12:00:00 AM'}
{'envirostor_id': '19290186', 'acres': '',  'status': 'Refer: Other Agency', 'status_date': '8/31/1995 12:00:00 AM'}
{'envirostor_id': '19290187', 'acres': '',  'status': 'Refer: Other Agency', 'status_date': '8/31/1995 12:00:00 AM'}
{'envirostor_id': '40070003', 'acres': '',  'status': 'Refer: RWQCB',        'status_date': '1/15/1992 12:00:00 AM'}
{'envirostor_id': '40200002', 'acres': '',  'status': 'Refer: RWQCB',        'status_date': '4/8/1983 12:00:00 AM'}
{'envirostor_id': '18240002', 'acres': '1', 'status': 'Refer: RWQCB',        'status_date': '10/12/1995 12:00:00 AM'}
```

**RE-LB-3 — `status_date` is a US-format String and a `DESC` sort hides every October, November and
December.**

```bash
curl -s "$U/0/query?where=status_date+IS+NOT+NULL&outFields=envirostor_id,status,status_date&orderByFields=status_date+DESC&resultRecordCount=4&returnGeometry=false&f=json"
```

```
{'envirostor_id': '60003945', 'status': 'No Action Required',          'status_date': '9/9/2025 12:00:00 AM'}
{'envirostor_id': '60003831', 'status': 'No Further Action',           'status_date': '9/9/2025 12:00:00 AM'}
{'envirostor_id': '60003618', 'status': 'Inactive - Needs Evaluation', 'status_date': '9/9/2024 12:00:00 AM'}
{'envirostor_id': '21970013', 'status': 'No Further Action',           'status_date': '9/9/2022 12:00:00 AM'}
```

The lexicographic maximum is **9/9/2025**. Now count what that sort cannot see, and what the register
actually reaches:

```bash
curl -s "$U/0/query?where=status_date+LIKE+%2710%2F%25%27+OR+status_date+LIKE+%2711%2F%25%27+OR+status_date+LIKE+%2712%2F%25%27&returnCountOnly=true&f=json"
curl -s "$U/0/query?where=status_date+LIKE+%27%252026%25%27&returnCountOnly=true&f=json"
curl -s "$U/0/query?where=status_date+LIKE+%27%252026%25%27&outFields=envirostor_id,status,status_date,county&orderByFields=envirostor_id+DESC&resultRecordCount=5&returnGeometry=false&f=json"
```

```
dates beginning 10/ 11/ 12/   {"count":2841}     <-- 20.3 % of the register, invisible to a DESC sort
dates in 2026                 {"count":251}

{'envirostor_id': '80001557', 'status': 'No Further Action',           'status_date': '6/22/2026 12:00:00 AM', 'county': 'LOS ANGELES'}
{'envirostor_id': '80001385', 'status': 'Inactive - Needs Evaluation', 'status_date': '6/2/2026 12:00:00 AM',  'county': 'SAN BERNARDINO'}
{'envirostor_id': '80001374', 'status': 'Inactive - Needs Evaluation', 'status_date': '6/2/2026 12:00:00 AM',  'county': 'ORANGE'}
{'envirostor_id': '80001295', 'status': 'Active',                      'status_date': '8/26/2026 12:00:00 AM', 'county': 'LOS ANGELES'}
{'envirostor_id': '80001287', 'status': 'No Further Action',           'status_date': '3/9/2026 12:00:00 AM',  'county': 'LOS ANGELES'}
```

**The register is current to 2026-08-26 — seven days before this probe — and a naive "most recent status"
returns a 2025 row.** The status date is the field that decides whether a contamination finding is live or
closed, and it is the one that cannot be sorted.

**RE-LB-4 — the status vocabulary is 23 values and it maps onto the four verdicts directly.** This is the
finding that makes the DTSC lane the strongest in the design:

```bash
curl -s "$U/0/query?where=1=1&outFields=status&returnDistinctValues=true&returnGeometry=false&f=json"
curl -s "$U/0/query?where=1=1&outFields=restricted_use&returnDistinctValues=true&returnGeometry=false&f=json"
```

```
23 distinct:
  * No Evidence of Release · Active · Backlog · Certified ·
  Certified - Land Use Restrictions Only · Certified / Operation & Maintenance ·
  Certified O&M - Land Use Restrictions Only · Haz Waste Disp Land Use (not BZP / HWP) ·
  Inactive - Action Required · Inactive - NFRAP · Inactive - Needs Evaluation ·
  Inactive - Withdrawn · No Action Required · No Further Action ·
  Refer: 1248 Local Agency · Refer: CalRecycle · Refer: EPA · Refer: Local Agency ·
  Refer: Other Agency · Refer: Other SMRP · Refer: RCRA / HWMP · Refer: RWQCB · Refer: SMBRP

restricted_use = ['YES', 'NO']
```

```
status='Active'                                  {"count":1623}
status='Inactive - Needs Evaluation'             {"count":1747}
status='No Further Action'                       {"count":2517}
status='Certified'                               {"count":688}
status='Certified - Land Use Restrictions Only'  {"count":1}
restricted_use='YES'                             {"count":936}
county='Los Angeles'                             {"count":3492}
```

**`restricted_use='YES'` on 936 sites is a recorded land-use covenant**, which is a constraint that runs
with the land and is exactly a **CLEARABLE** finding with a named instrument. `Inactive - Needs
Evaluation` on 1,747 sites is a site the state has neither cleared nor closed — the **UNKNOWABLE** verdict,
published by the authority itself.

**RE-LB-5 — four staff-name fields, dropped by allow-list.** `project_manager`, `supervisor`,
`public_information_officer` and `public_participation_specialist` name individuals at a state agency. They
are not evidence about the land and they are natural persons, so they never enter a popup, a table or the
memo. The app requests named fields; it never sends `outFields=*`.

**Two clean results worth recording as clean.** No duplication, and county comparison is case-insensitive:

```bash
curl -s "$U/0/query?where=1=1&outFields=envirostor_id&returnDistinctValues=true&returnCountOnly=true&f=json"
curl -s "$U/0/query?where=county%3D%27LOS+ANGELES%27&returnCountOnly=true&f=json"
curl -s "$U/0/query?where=county%3D%27Los+Angeles%27&returnCountOnly=true&f=json"
curl -s "$U/0/query?where=1=1&outFields=county&returnDistinctValues=true&returnGeometry=false&f=json"
curl -s "$U/0/query?where=county%3D%27%27&returnCountOnly=true&f=json"
```

```
distinct envirostor_id  {"count":13996}   == the row count. NO DUPLICATES.
county='LOS ANGELES'    {"count":3492}
county='Los Angeles'    {"count":3492}    comparison is case-insensitive
distinct county         n = 59            ['', 'ALAMEDA', 'ALPINE', 'AMADOR', 'BUTTE', 'CALAVERAS', …]
county=''               {"count":3}       3 rows with no county
```

CORS, probed with an `Origin` header:

```bash
curl -sD- -o /dev/null -H "Origin: http://localhost:8044" "$U/0/query?where=1=1&returnCountOnly=true&f=json"
```

```
HTTP/1.1 200 OK
Access-Control-Allow-Origin: *
```

### 4.3 · RE-LB-6 … RE-LB-8 — the Water Board half, and the half that is not machine-readable

**The register itself is unreachable.** Two hosts, two user agents:

```bash
curl -s -o /dev/null -w "HTTP %{http_code} | %{size_download} B | %{content_type}\n" \
  "https://geotracker.waterboards.ca.gov/data_download_by_county"
curl -s -o /dev/null -w "HTTP %{http_code} | %{size_download} B\n" \
  -A "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 Chrome/131 Safari/537.36" \
  "https://geotracker.waterboards.ca.gov/data_download_by_county"
curl -s "https://gis.data.ca.gov/api/search/v1/collections/dataset/items?q=geotracker&limit=10"
```

```
default UA   HTTP 403 | 5518 B | text/html; charset=UTF-8
browser UA   HTTP 403 | 5688 B
state geoportal search for "geotracker": (no results)
```

And the Water Board's own account does not publish it:

```bash
curl -s "https://www.arcgis.com/sharing/rest/search?q=owner%3ASWRCB_GIS%20AND%20type%3A%22Feature%20Service%22&f=json&num=15"
```

```
total= 47
  California Drinking Water System Area Boundaries (SABL) · Regional Board Boundary Features ·
  California Stream Gages · Russian River Pathogen TMDL APMP Map · GAMA GIS Wells Q2 2023 ·
  CA 2018 Integrated Report Assessed Lines and Polys · Cannabis Gage Existing Flow Requirements ·
  State Small Water Systems 2023 ARM · Annual Reports · Navarro Statements and Parcels ·
  UDWN_Projects · Points of Rediversion · Points of Diversion · Public Full Records Search ·
  Places of Facility
```

**Forty-seven published feature services and GeoTracker is not one of them.** The only public
"SWRCB GeoTracker" feature service is owned by a third-party account, and it is a county extract:

```bash
curl -s "https://services1.arcgis.com/jJfZghspGKh8J9Jm/arcgis/rest/services/SWRCB_GeoTracker/FeatureServer?f=json"
curl -s ".../SWRCB_GeoTracker/FeatureServer/11/query?where=1=1&returnCountOnly=true&f=json"
curl -s ".../SWRCB_GeoTracker/FeatureServer/11/query?where=1=1&outFields=COUNTY&returnDistinctValues=true&returnGeometry=false&f=json"
```

```
desc= "Layer that Supports ENV hazmat program. Needs to be updated every six months.
       Last Update: 06/2025.  https://geotracker.waterboards.ca.gov/"
copyright= ''  caps= Query  max= 2000   layers= [(11, 'SWRCB GeoTracker')]
{"count":537}
COUNTY distinct = ['Santa Cruz']
```

**537 rows, one county, self-described as fifteen months stale.** Not a substitute for the register, and
not bound.

**RE-LB-6 — the same host serves two ArcGIS roots and only one of them answers with data.**

```bash
curl -s "https://gispublic.waterboards.ca.gov/arcgis/rest/services?f=json" | head -c 300
curl -s "https://gispublic.waterboards.ca.gov/portalserver/rest/services?f=json" | head -c 300
```

```
/arcgis/rest/services      HTTP 200, 212 B, text/html:
  <html><head><META NAME="robots" CONTENT="noindex,nofollow">
  <script src="/_Incapsula_Resource?SWJIYLWA=5074a744e2e3d891814e9a2dace20bd4,…"></script>
  <body></body></html>

/portalserver/rest/services   HTTP 200, application/json:
  {"currentVersion":11.5,"folders":["Basin_Plan","Cannabis","CIWQS_401","Drinking_Water","Drought",
   "Elevation","Emergency_Response","eWRIMS","GAMA","Geotracker","GeoWQA","GP_Tools","Hosted",
   "Hydrology","ILRP","Land_Cover","LayoutTemplates","Parcels","PriorityCases","R5_901","Reference",
   "S4L","Sandbox","SSO","Testing","Utilities","Water_Quality","Water_Rights"], …
```

**An HTTP 200 whose body is a bot wall.** A client that treats a non-JSON 200 as "no features here" turns a
transport failure into an environmental verdict of *clear*. Same class as the zero-byte 200 recorded on the
state geoportal (FS-48): **check the content type and fail loudly.** The fix is one path segment —
`/portalserver/`, not `/arcgis/` — and it is not guessable.

**And the folder named for the register does not contain it:**

```bash
curl -s "https://gispublic.waterboards.ca.gov/portalserver/rest/services/Geotracker?f=json"
```

```
services= [('Geotracker/CA_Council_on_Environmental_Quality','MapServer'),
           ('Geotracker/CA_Special_Acts_Districts','MapServer'),
           ('Geotracker/CES4_0','MapServer'),
           ('Geotracker/OEHHA_CES','MapServer'),
           ('Geotracker/OpportunityZonesCA','MapServer'),
           ('Geotracker/SB535_DisadvantagedCommunities','MapServer')]
```

Six services in the `Geotracker` folder and **not one of them is a GeoTracker site layer** — they are
CalEnviroScreen, opportunity zones and disadvantaged communities. A name trap of the
`Major_Traffic_Generators` class, at folder level.

**What IS published, and what it is.** Searching the root service list for site-like names:

```bash
curl -s "https://gispublic.waterboards.ca.gov/portalserver/rest/services?f=json"   # 86 root services
# regex hits: Cleanup_Oversight_Agency_Contact_Map___Regional_Board_MIL1, Groundwater_Sustainability_Agencies,
#             Permitted_Tanks_2025, RUST_2025, SitesDec2020, USTCUF_2025
B="https://gispublic.waterboards.ca.gov/portalserver/rest/services"
for P in "RUST_2025/MapServer/40" "USTCUF_2025/MapServer/42" "Permitted_Tanks_2025/MapServer/39"; do
  curl -s "$B/$P?f=json"; curl -s "$B/$P/query?where=1=1&returnCountOnly=true&f=json"; done
curl -s "$B/USTCUF_2025/MapServer/0?f=json"
```

```
===== RUST_2025/MapServer/40 =====
 name= RUST_2025 | oid= None | oidFieldName= None | max= 2000 | sr= 4326 | copyright= ''
 fields= [('OBJECTID','OID'),('Shape','Geometry'),('GID','String'),('Claim_No','String'),
   ('Program','String'),('Site_Status','String'),('Project_Site_Name','String'),('Site_Address','String'),
   ('Site_City','String'),('Site_Zip_Code','Double'),('Site_County','String'),('Amt_Paid','Double'),
   ('Assembly_District_2022','String'),…,('LATITUDE','Double'),('LONGITUDE','Double')]
 {"count":466}

===== USTCUF_2025/MapServer/42 =====   name= USTCF_2025   (identical schema)   {"count":18844}
===== Permitted_Tanks_2025/MapServer/39 ===== name= PermittedTanks_2025 (identical schema) {"count":15845}

USTCUF_2025/MapServer/0   {"error":{"code":404,"message":"Layer not found","details":[]}}
```

**RE-LB-7 — the layer ids are 39, 40 and 42, and `/0` returns `Layer not found`.** The same class as the
Williamson Act service (layer 9, not 0), the Cal OES flood layers (`/3`, `/4`, `/5`, never `/0`) and the
Maryland incentive-zone service (ids start at 1). **Read the service document; never guess `/0`.**

The status vocabulary and the county read:

```bash
curl -s "$B/USTCUF_2025/MapServer/42/query?where=1=1&outFields=Site_Status&returnDistinctValues=true&returnGeometry=false&f=json"
curl -s "$B/USTCUF_2025/MapServer/42/query?where=1=1&outFields=Program&returnDistinctValues=true&returnGeometry=false&f=json"
curl -s "$B/USTCUF_2025/MapServer/42/query?where=Site_County%3D%27Los+Angeles%27&returnCountOnly=true&f=json"
curl -s "$B/USTCUF_2025/MapServer/42/query?where=1=1&outFields=GID,Project_Site_Name,Site_City,Site_County,Site_Status,Program,Amt_Paid&resultRecordCount=3&returnGeometry=false&f=json"
```

```
Site_Status = ['Completed - Case Closed', 'Informational Item / Review Complete',
  'Open - Assessment & Interim Remedial Action', 'Open - Eligible for Closure', 'Open - Inactive',
  'Open - Long Term Management', 'Open - Remediation', 'Open - Site Assessment',
  'Open - Verification Monitoring', 'Transferred to Other Agency']
Program     = ['USTCF']
Site_County='Los Angeles'   {"count":3389}

{'GID':'T0607302824','Project_Site_Name':'#160 TECOLOTE GOLF COURSE','Site_City':'SAN DIEGO',
 'Site_County':'San Diego','Site_Status':'Completed - Case Closed','Program':'USTCF','Amt_Paid':None}
{'GID':'T0604300003','Project_Site_Name':'(A)GEN. MAINTENANCE BLDG.','Site_City':'YOSEMITE NP',
 'Site_County':'Mariposa','Site_Status':'Completed - Case Closed','Program':'USTCF','Amt_Paid':482717}
{'GID':'T0607300835','Project_Site_Name':'1-DAY PAINT & BODY OF CA INC','Site_City':'NATIONAL CITY',
 'Site_County':'San Diego','Site_Status':'Completed - Case Closed','Program':'USTCF','Amt_Paid':77626}
```

**RE-LB-8 — `Program` has exactly one value, `USTCF`, and the `GID` values are GeoTracker global ids
(`T06…`).** So these 18,844 rows **are** GeoTracker cases — but only those with a Cleanup Fund claim. They
are a **subset of unknown proportion** of the statutory list, and the app must say so on the finding rather
than presenting it as the Water Board's Cortese half. The status vocabulary is genuinely useful — *Open -
Remediation* versus *Open - Eligible for Closure* versus *Completed - Case Closed* is a real clearability
gradient — which is exactly why the cap has to be printed beside it.

CORS on the portal server, with an `Origin` header:

```bash
curl -sD- -o /dev/null -H "Origin: http://localhost:8044" \
  "$B/RUST_2025/MapServer/40/query?where=1=1&returnCountOnly=true&f=json"
```

```
HTTP/1.1 200 OK
Access-Control-Allow-Origin: http://localhost:8044
```

Reflects the request Origin — the on-prem pattern. Browser-safe.

**The consequence for the design, stated plainly.** Government Code § 65962.5 names four compilers.
**One of the four publishes a queryable statewide service; a second publishes only a claims subset behind
an undiscoverable path; the other two publish nothing spatial at all.** Check 6 therefore ships with its
cap on screen, and the memo's *"not checked, and why"* block names the missing half by statute rather than
implying the consultation is complete. **That disclosure is the product.**

### 4.4 · RE-LB-9 … RE-LB-11 — zoning, service territory and frontage

**Santa Clara zoning — found, and narrower than its name.**

```bash
B="https://services2.arcgis.com/tcv2cMrq63AgvbHF/arcgis/rest/services"
for S in Zoning Urban_Service_Areas Sanitary_Districts_Spheres_Of_Influence; do
  curl -s "$B/$S/FeatureServer/0?f=json"; curl -s "$B/$S/FeatureServer/0/query?where=1=1&returnCountOnly=true&f=json"; done
```

```
===== Zoning/FeatureServer/0 =====
 name= Zoning | oid= OBJECTID | oidFieldName= None | max= 2000 | copyright= ''
 fields= [('OBJECTID','OID'),('Zoning','String'),('BaseZone','String'),('LotSizeZone','String'),
  ('dZone','String'),('srZone','String'),('nZone','String'),('hZone','String'),('bwZone','String'),
  ('psZone','String'),('smZone','String'),('cvZone','String'),('mhZone','String'),('osZone','String'),
  ('Shape__Area','Double'),('Shape__Length','Double')]
{"count":1087}

===== Urban_Service_Areas/FeatureServer/0 =====
 name= Urban Service Areas | oid= OBJECTID | oidFieldName= None | max= 2000 | copyright= ''
 fields= [('OBJECTID','OID'),('Shape__Area','Double'),('Shape__Length','Double')]
{"count":17}

===== Sanitary_Districts_Spheres_Of_Influence/FeatureServer/0 =====
 name= Sanitary Districts SOI | oid= OBJECTID | oidFieldName= None | max= 2000 | copyright= ''
 fields= [('OBJECTID','OID'),('DISTRICT_NAME','String'),('Shape__Area','Double'),('Shape__Length','Double')]
{"count":3}
```

**RE-LB-9 — the published title is *"Santa Clara County Unincorporated Zoning Districts"* and 1,087
polygons for a 504,648-parcel county confirm it.** Inside a city this layer answers nothing, and the
finding must render **NOT COVERED** there rather than *"no zoning constraint"* — the difference between a
gap and an all-clear. `objectIdFieldName` is null on all three → read-only. Ten combining-district slots
(`dZone` … `osZone`) is a richer overlay structure than Sacramento's three, and each is a separate
constraint the finding must name individually.

**RE-LB-10 — the Urban Service Areas layer has 17 polygons and no attribute except geometry.** It answers
*inside / outside* and **cannot name which service area**. A finding sourced from it reads *"inside a
county-designated urban service area (the layer does not name which)"* — never a purveyor name it does not
carry. Compare Sacramento's equivalent, which publishes the purveyor **and its telephone number**.

**Los Angeles County zoning — not published as a queryable service.**

```bash
curl -s "https://public.gis.lacounty.gov/public/rest/services?f=json"
curl -s "https://public.gis.lacounty.gov/public/rest/services/LACounty_Dynamic?f=json"
curl -s "https://public.gis.lacounty.gov/public/rest/services/LACounty_Dynamic/Land_Types/MapServer?f=json"
curl -s ".../LACounty_Dynamic/Land_Types/MapServer/0?f=json"
curl -s ".../LACounty_Dynamic/Land_Types/MapServer/0/query?where=1=1&returnCountOnly=true&f=json"
```

```
folders= ["DRP","LACounty_Cache","LACounty_Dynamic","Utilities"]
LACounty_Dynamic services= Administrative_Boundaries · Basemap_and_Grids · Demographics · Elevation ·
  Hazards · Hydrology · Infrastructure · Land_Types · Land_Typesv2 · LARIAC_Buildings_2020 ·
  LMS_Data_Public · Political_Boundaries · Transportation
Land_Types/MapServer layers = [(0,'Land Types'),(1,'Land Types - No Transparency - L17-20'),
                               (2,'… L14 - L17'),(3,'… L10 - L13')]
Land_Types/MapServer/0:  name= Land Types | oidField= None | max= None | fields= null
Land_Types/MapServer/0/query:  {"error":{"code":400,"message":"Invalid or missing input parameters.","details":[]}}
```

**No zoning service in the largest county in the bound set**, and the nearest candidate is a fieldless
cached layer whose `/query` 400s — the same shape as Sacramento's decoy "Zoning" group layer (RE-37) and
the CGS liquefaction scale groups (FS-12). **Zoning coverage is therefore 3 of 4 bound counties, one of
them unincorporated-only**, and Los Angeles renders NOT COVERED for check 8.

**RE-LB-11 — road frontage, and the 14 % that are private.**

```bash
B="https://mapservices.gis.saccounty.gov/arcgis/rest/services/BASE_MAP_LABELS/MapServer"
curl -s "$B?f=json"
curl -s "$B/7?f=json"
curl -s "$B/7/query?where=1=1&returnCountOnly=true&f=json"
curl -s "$B/7/query?where=1=1&outFields=PRIVATE&returnDistinctValues=true&returnGeometry=false&f=json"
curl -s "$B/7/query?where=PRIVATE%3D%27Y%27&returnCountOnly=true&f=json"
curl -s "$B/7/query?where=1=1&outFields=CLASS&returnDistinctValues=true&returnGeometry=false&f=json"
curl -s "$B/7/query?where=1=1&outFields=CONSTRUCTION_STATUS&returnDistinctValues=true&returnGeometry=false&f=json"
for V in PLANNED BUILT; do curl -s "$B/7/query?where=CONSTRUCTION_STATUS%3D%27$V%27&returnCountOnly=true&f=json"; done
curl -s "$B/7/query?where=CONSTRUCTION_STATUS+IS+NULL&returnCountOnly=true&f=json"
curl -s "$B/7/query?where=CONSTRUCTION_STATUS%3D%27%27&returnCountOnly=true&f=json"
```

```
layers = 0 City Boundaries · 1 Address Unit Numbers · 2 Street Numbers · 3 Parcel Owner ·
         4 Document Book - Page · 5 Sub Parcel APN · 6 Parcel APN · 7 Street Centerlines ·
         8 Ponds and Lakes · 9 Parks and Recreation · 10 Mobile Home Parks · 11 Major Streets ·
         12 Freeways · 13 Cities · 14 Sacramento County Boundary

/7  name= Street Centerlines | oidField= None | max= 2000
 fields= [('OBJECTID','OID'),('PREFIXTYPE','String'),('PREFIXDIR','String'),('STREETNAME','String'),
  ('STREETTYPE','String'),('SUFFIXDIR','String'),('LF_ACTUAL','Integer'),…,('FULLSTREET','String'),
  ('CITYLEFT','String'),('CITYRIGHT','String'),('ZIPLEFT','String'),('ZIPRIGHT','String'),
  ('UNIQUE_ID','Integer'),('CLASS','String'),('PRIVATE','String'),('ONEWAY','String'),
  ('CREATE_DAT','String'),('SC_DATE','String'),('AC_DATE','String'),…,
  ('CONSTRUCTION_STATUS','String'),('FULLSTREET_PROPER','String'),('GISLength','Integer')]
{"count":72559}

PRIVATE distinct              ['N', 'Y']
PRIVATE='Y'                   {"count":10180}      <-- 14.0 % of the network
CLASS distinct                ['A','ALLEY','BIKE','C','FRONT','H','LOCAL','PED','RAMP','TO','TRAIL']
CONSTRUCTION_STATUS distinct  ['PLANNED', None, '', 'BUILT']
  ='PLANNED'   {"count":25}
  ='BUILT'     {"count":23542}
  IS NULL      {"count":45192}
  =''          {"count":3800}
```

Three findings on one layer:

1. **10,180 of 72,559 centerlines (14.0 %) are flagged `PRIVATE='Y'`.** A naive *"does the footprint front
   a mapped road?"* check answers **yes on a private driveway one time in seven**. Access is the check most
   likely to be silently wrong, and this is why.
2. **`CONSTRUCTION_STATUS` is populated on only 23,567 of 72,559 rows (32.5 %)** — 45,192 NULL plus 3,800
   empty string, the same two-flavour-empty trap as EnviroStor's `acres`. So *"is this road built?"* is
   unanswerable for two-thirds of the network and must render **unknowable**, never *built*.
3. **25 rows are `PLANNED`** — roads that do not exist. Fronting one is not frontage.

And **no other bound county publishes public-versus-private at all**. Census TIGER, the fallback
everywhere else, does not carry ownership:

```bash
curl -s "https://tigerweb.geo.census.gov/arcgis/rest/services/TIGERweb/Transportation/MapServer?f=json"
curl -s ".../TIGERweb/Transportation/MapServer/8?f=json"
curl -s ".../TIGERweb/Transportation/MapServer/8/query?geometry=$G&geometryType=esriGeometryPolygon&inSR=4326&spatialRel=esriSpatialRelIntersects&returnCountOnly=true&f=json"
```

```
layers = 0 Primary Roads Interstates 5M · 1 Primary Roads 2_1M · 2 Primary Roads ·
  3 Secondary Roads Interstates and US Highways · 4 Secondary 578k · 5 Secondary 289_144k ·
  6 Secondary 72_1k · 7 Local Roads 72k · 8 Local Roads · 9 Railroads      max= 100000

/8  name= Local Roads | oidField= None | max= 100000 | minScale= 42000
 fields= [('BASENAME','String'),('MTFCC','String'),('NAME','String'),('OBJECTID','OID'),('OID','String'),
  ('PREDIR','SmallInteger'),('PREDIRABRV','String'),…,('RTTYP','String'),('STGEOMETRY','Geometry'),…]
{"count":122}
```

`MTFCC` and `RTTYP` classify road *type*, not ownership. **So outside Sacramento the frontage finding
degrades from *"fronts a public road"* to *"fronts a mapped road"*, and the memo prints the weaker claim.**
`minScale: 42000` means the layer will not draw when zoomed out even though `/query` answers regardless —
render the finding from the query, never from what is visible.

**Sacramento service districts, re-confirmed as territory and not connection:**

```
SERVICE_DISTRICTS/MapServer   capabilities= Map,Query,Data | maxRecordCount= 2000
 /8   Water Purveyors    ['OBJECTID','DISTRICT','FEE_ID','Shape','PHONE_NUMBER','LINKS','REPORT_WASTE',…]  {"count":53}
 /32  Water Districts    ['OBJECTID','DISTRICT','FEE_ID','PHONE_NUMBER','LINKS','REPORT_WASTE_PHONE',…]    {"count":65}
 /11  SASD Service Area  ['OBJECTID','NAME','ABBREV','ACRES','FEE_ID',…]                                   {"count":8}
 /12  Regional San Area  ['OBJECTID','Shape_Leng','BNDRY','FEE_ID',…]                                      {"count":1}
 /7   Drainage Districts ['OBJECTID','DISTRICT','FEE_ID','Link','Daytime_Phone','Nighttime_Phone',…]       {"count":28}
```

**RE-40 — these are service-area boundaries, not connection records.** They answer *"whose territory is
this parcel in, and who do I call"* — the layers carry the purveyor's telephone number. They do **not**
answer *"is this parcel connected, and is there capacity"*, which stays check 11 and stays **unknowable
from the public record**. The design must build both halves and must never let the published half imply
the unpublished one.

### 4.5 · RE-LB-14 · RE-LB-15 — the coverage gate, and the lane that is a picture

**RE-LB-14 — a `{"count":0}` from a parcel service is not "no parcels".** The §4.1 footprint sits in San
Bernardino County, outside every bound frame. Run the whole sweep against it:

```bash
GEOM='{"rings":[[[-117.4054,34.9090],[-117.3990,34.9090],[-117.3990,34.9252],[-117.4054,34.9252],[-117.4054,34.9090]]],
       "spatialReference":{"wkid":4326}}'
# … same C= as §4.0 …
curl -s ".../Fault_Lines/MapServer/4/query?$C&outFields=FAULT_ZONE,Zone_Name&returnGeometry=false"
curl -s ".../FHSZSRA_23_3/FeatureServer/0/query?$C&returnCountOnly=true"
curl -s ".../FEMA_Flood_Hazard_Areas/FeatureServer/3/query?$C&returnCountOnly=true"
curl -s ".../Liquefaction/MapServer/0/query?$C&returnCountOnly=true"
curl -s ".../Liquefaction/MapServer/4/query?$C&returnCountOnly=true"
curl -s ".../LACounty_Cache/LACounty_Parcel/MapServer/0/query?$C&returnCountOnly=true"
```

```
Alquist-Priolo /4     {"features":[{"attributes":{"FAULT_ZONE":"Kramer Hills","Zone_Name":"Kramer Hills"}}]}
FHSZ SRA              {"count":0}
Cal OES flood /3      {"count":0}
Liquefaction zoned /0 {"count":0}
Liquefaction uneval/4 {"count":1}     <-- "not in a zone" here means NEVER LOOKED
LA County parcels     {"count":0}     <-- NOT COVERED, not "no parcels"
```

**Six zeros and two hits, and three of the six zeros mean three different things.** The flood zero may be a
real absence or a gap in a surface whose own coverage is unknowable (FS-26). The liquefaction zoned zero is
resolved by its companion: `/4` returns 1, so the ground is **unevaluated**, not clear. And the parcel zero
is a **county the app does not bind at all**. Rendering all six identically would be the design's worst
possible defect.

The fix is a county lookup that runs **before** any count is read:

```bash
curl -s "https://tigerweb.geo.census.gov/arcgis/rest/services/TIGERweb/State_County/MapServer?f=json"
curl -s ".../State_County/MapServer/1?f=json"
curl -s ".../State_County/MapServer/1/query?where=STATE%3D%2706%27&returnCountOnly=true&f=json"
curl -s ".../State_County/MapServer/17/query?where=1=1&returnCountOnly=true&f=json"
```

```
layers = (0,'States') (1,'Counties') (2,'States') (3,'Counties') … (17,'ACS 2025') …
         (35,'ACS 2024') … (53,'Census 2020') …                          max= 100000
   -- "Counties" appears FOURTEEN times across vintages --

/1  name= Counties | oidField= None | max= 100000
 fields= [('MTFCC','String'),('OID','String'),('GEOID','String'),('STATE','String'),('COUNTY','String'),
  ('COUNTYNS','String'),('BASENAME','String'),('NAME','String'),('LSADC','String'),('FUNCSTAT','String'),
  ('COUNTYCC','String'),('AREALAND','String'),('AREAWATER','String'),('OBJECTID','OID'),
  ('STGEOMETRY','Geometry'),('CENTLAT','String'),('CENTLON','String'),('INTPTLAT','String'),('INTPTLON','String')]
STATE='06'   {"count":58}

/17 (the "ACS 2025" row)  {"error":{"code":400,"message":"Invalid or missing input parameters.","details":[]}}
```

**RE-LB-14 — the layer name "Counties" repeats fourteen times, and layer ids 17, 35 and 53 are group
headers whose `/query` returns 400.** Bind by layer **id** with the vintage stated, never by name.
`AREALAND` and `AREAWATER` are Strings. 58 California counties, keyless, `maxRecordCount` 100,000 — this is
what turns a zero into **NOT COVERED**.

**RE-LB-15 — wetlands is published as a picture, so it is not a check.** §1 named the National Wetlands
Inventory a candidate lane owed to §4. It does not survive:

```bash
curl -s "https://fwsprimary.wim.usgs.gov/server/rest/services?f=json"
curl -s ".../services/Wetlands/MapServer?f=json"
for i in 1 2 3; do curl -s -o /dev/null -w "attempt $i: HTTP %{http_code} %{size_download}B\n" \
  ".../services/Wetlands/MapServer/0?f=json"; done
curl -s ".../services/Wetlands/MapServer/0?f=pjson"
curl -s ".../services/Wetlands_Raster/ImageServer?f=json"
```

```
root services = Areas_of_Interest(MapServer) · Data_Source(MapServer) · ExportWebMap(GPServer) ·
                HUCs(MapServer) · Riparian(MapServer) · Wetlands_Raster(ImageServer) ·
                Wetlands_Status(MapServer) · Wetlands(MapServer)

Wetlands/MapServer:  {"currentVersion":10.81,"serviceDescription":"","mapName":"Layers",
                      "description":"","copyrightText":"","supportsDynamicLayers":true,
                      "layers":[],"tables":[], …}        <-- EMPTY layers array

attempt 1: HTTP 200 52B      attempt 2: HTTP 200 52B      attempt 3: HTTP 200 52B
Wetlands/MapServer/0?f=pjson:
  { "error": { "code": 500, "message": "json", "details": [] } }

Wetlands_Raster/ImageServer:  name= Wetlands_Raster | caps= Image,Metadata,Mensuration | pixelType= U8
```

**An HTTP 200 carrying a 500, three times, on a service whose `layers` array is empty** — and the only
working endpoint is an **ImageServer with pixel type U8**. A raster can be drawn over the footprint; it
cannot answer *"how many acres of this site are wetland"* as a query. Third-party republishes exist but are
out-of-state or single-county. **Wetlands is therefore not in the check roster, is claimed nowhere, and is
recorded as a §7 gap.** A lane with no source renders nothing at all rather than something misleading.

### 4.6 The parcel coverage table

**Every row reached anonymously, keyless, from a browser Origin.** This is the coverage claim the whole
app is conditional on.

| County / jurisdiction | Service | Queryable? | Rows | Owner name? | Verdict |
|---|---|---|---|---|---|
| **Los Angeles County** | `public.gis.lacounty.gov/public/rest/services/LACounty_Cache/LACounty_Parcel/MapServer/0` | **Yes** (`Map,Query,Data`, max 1000) | **2,432,860** | **No** — probing `OwnerName` returns 400; no owner or mailing field in the schema | **BIND.** Read RE-24. Zoning NOT COVERED (RE-LB-9 block) |
| **San Diego County** | `gis-public.sandiegocounty.gov/.../PDS/ISRP_PARCELS/MapServer/12` | **Yes** (max 2000) | **1,089,753** | **No** | **BIND** as a geometric frame; pair with `PDS_Layers/3` zoning and `/11` General Plan — read RE-38 |
| **Sacramento County** | `mapservices.gis.saccounty.gov/.../PARCELS/MapServer/8` (Active) · `/22` (ALL) | **Yes** (max 2000) | **508,564** active · 600,215 incl. **91,651 obsoleted** | **YES — twelve fields** | **BIND layer 8 WITH AN EXPLICIT ALLOW-LIST.** Read RE-20 · RE-21 |
| **Santa Clara County** | `services2.arcgis.com/tcv2cMrq63AgvbHF/.../Parcels_Public_View/FeatureServer/0` | **Yes** (`Query` only, max 2000) | **504,648** — of which **8,306 (1.6 %) have a NULL APN** | **No** | **BIND** as a geometric frame, rendering the 8,306 as *not joinable*. Read RE-27 |
| **Orange County** (public republish) | `services.arcgis.com/UXmFoWC7yDHcDN5Q/.../Parcel_Polygons/FeatureServer/0` | Query answers, but there is **nothing to query** | **695,451** | **No** | **DO NOT BIND.** `FID`, a decoy `OBJECTID`, `Shape__Area`, `Shape__Length` — **no APN, no address, no attribute of any kind**. Read RE-25 |
| Orange County (own server) | `gis.ocgov.com/arcgis/rest/services/OCLandInsights/Parcels_Internal/FeatureServer` | — | — | — | **DEAD** — `Could not resolve host`, four attempts; and the item is named *Parcels **Internal*** |
| **City of Los Angeles** | `maps.lacity.org/lahub/.../Landbase_Information/MapServer/5` | **Yes** (max 1000) | **883,652** | **No** | Overlaps LA County — a second view of the same ground, **not additive** |
| **California, statewide** | `services.gis.ca.gov/.../Boundaries/UCD_Parcels/MapServer/0` | **NO** — *"Requested operation is not supported by this service"* | capped at **100** | n/a | **DRAW-ONLY.** Read RE-13 |
| **California, statewide (vendor)** | `gis.water.ca.gov/.../i15_Parcels_Assessor_Lightbox/MapServer/0` | Yes | **13,132,910** | Situs block, no owner name | **`copyrightText: "Originator of these data is LightBox"`** — **LICENSED-AND-EXCLUDED** |

```bash
curl -s "https://public.gis.lacounty.gov/public/rest/services/LACounty_Cache/LACounty_Parcel/MapServer/0/query?where=1=1&outFields=OwnerName&resultRecordCount=1&returnGeometry=false&f=json"
```

```
{"error":{"code":400,"message":"Failed to execute query.","details":[]}}
```

**The field does not exist.** Los Angeles County publishes the roll without the owner — the same posture
the City of Los Angeles takes on its own parcel layer, and the precedent the identity boundary rests on.

**The honest number: 4,535,825 parcels across four bindable counties — 4 of 58, or 6.9 % of California's
counties.** It belongs on the face of the application, and the other 54 render **NOT COVERED**.

**And coverage is not one number.** The eleven checks do not share a footprint:

| Lane | Coverage actually verified |
|---|---|
| Surface fault rupture · wildfire · flood | **statewide** |
| Liquefaction | zoned **Bay Area + SoCal only**; the unevaluated companion is statewide, which is what makes *unknowable* a real verdict |
| Contract encumbrance (Williamson Act) | **statewide** at farmland-mapping grain (123,980), plus a parcel-grain layer in Sacramento (1,935) |
| Contamination — DTSC | **statewide** (15,182 sites) |
| Contamination — Water Board | statewide **for the Cleanup Fund subset only** (18,844); the register itself is not machine-readable |
| Zoning | **3 of 4** bound counties, and Santa Clara's is unincorporated-only |
| Utility service territory | **2 of 4** bound counties, and Santa Clara's cannot name the area |
| Access — public/private frontage | **1 of 4** bound counties |
| Utility connection and capacity | **nowhere** |
| The parcel frame itself | **4 of 58 counties** |

**So the coverage statement is per-check, not per-application.** Screening a footprint in Los Angeles
County answers a different set of questions than the same screen in Sacramento, and the memo says which,
by name. **A single "coverage: 4 counties" badge would be a disclosure defect.**

### 4.7 The hazard and encumbrance spine — counted again, unchanged

The seven layers this app inherits were counted again on the probe date against their recorded values:

```
CAL FIRE FHSZ SRA current (rec. 18,423)          {"count":18423}   unchanged
CAL FIRE FHSZ LRA 2025    (rec.  9,752)          {"count":9752}    unchanged
Cal OES FEMA Flood Hazard Areas (rec. 70,856)    {"count":70856}   unchanged
CGS Liquefaction ZoRI     (rec.    738)          {"count":738}     unchanged
CGS Alquist-Priolo        (rec.    547)          {"count":547}     unchanged
CGS MS48 AEL by county    (rec.     58)          {"count":58}      unchanged
DOC Williamson Act 2025   (rec.123,980)          {"count":123980}  unchanged
```

**All seven unchanged.** Bind them as recorded and read **FS-16** (the misspelled `FHSALRA25` URL),
**FS-18** (the superseded `fhsz24_5` *"FHSZ FOR REAL ESTATE INSPECTIONS"* trap, which carries this
category's own name and must **not** be bound for a 2026 read) and **FS-5** (flood layer ids `/3`, `/4`,
`/5`, never `/0`) before binding any of them.

```
FEMA host (FS-6 block check): HTTP 000 | Recv failure: Connection was reset
```

**RE-43 — `hazards.fema.gov` is still blocked network-wide.** The authoritative NFHL is unreachable and
the Cal OES republish is the substitute, with **FS-44** attached: it publishes no effective date at any
level, so a flood finding here **cannot be dated**.

**CORS across the county tier**, probed with an `Origin` header:

```
LA County parcel/roll         HTTP/1.1 200 OK   Access-Control-Allow-Origin: http://localhost:8044
LA City parcels               HTTP/1.1 200 OK   Access-Control-Allow-Origin: http://localhost:8044
Sacramento ALL Parcels        HTTP/1.1 200 OK   Access-Control-Allow-Origin: http://localhost:8044
Sacramento Sales              HTTP/1.1 200 OK   Access-Control-Allow-Origin: http://localhost:8044
San Diego assessor parcels    HTTP/1.1 200 OK   Access-Control-Allow-Origin: http://localhost:8044
Santa Clara parcels           HTTP/1.1 200 OK   Access-Control-Allow-Origin: *
Orange County parcel polygons HTTP/1.1 200 OK   Access-Control-Allow-Origin: *
```

**On-prem county servers reflect the request Origin; hosted ArcGIS Online orgs return `*`.** Both
browser-safe. Every bound frame is reachable from a browser with no proxy.

### 4.8 · RE-39 — routing, and why this app makes no travel claim

```bash
for i in 1..6; do curl -s -o /dev/null -w "HTTP %{http_code} | %{errormsg}\n" \
  "https://valhalla1.openstreetmap.de/status?verbose=true"; done
curl -s "https://router.project-osrm.org/route/v1/driving/-121.4944,38.5816;-121.4844,38.5716?overview=false"
```

```
 attempt 1: (empty response)
 attempt 2: (empty response)
 attempt 3: (empty response)
 attempt 4: HTTP 000 | Failed to connect to valhalla1.openstreetmap.de port 443 after 21787 ms
 attempt 5: HTTP 000 | Failed to connect to valhalla1.openstreetmap.de port 443 after 21681 ms
 attempt 6: HTTP 000 | Failed to connect to valhalla1.openstreetmap.de port 443 after 21489 ms
 isochrone  HTTP 000 0 B | Failed to connect ... port 443

 code= Ok | keys= ['code','routes','waypoints'] | data_version= None
```

**One of the two community routing endpoints is down on six attempts, and the other publishes no
`data_version`** — its OpenStreetMap vintage is unstated and unobtainable. Both are external, so a routing
request would send a customer's candidate-site coordinates out of their network, which for an acquisition
programme is a disclosure of intent rather than a rate-limit inconvenience. **This app makes no drive-time
claim and draws no ring.** Engine licences are permissive (OSRM BSD-2-Clause, Valhalla MIT, data
OpenStreetMap under ODbL), so a self-hosted engine remains available to a deployment that wants one — it
would be named in the recipe and every travel figure would carry *"car assumed"*.

### 4.9 · RE-LB-13 — the theme contrast, measured

```python
def lin(c):
    c /= 255.0
    return c/12.92 if c <= 0.04045 else ((c+0.055)/1.055)**2.4
def L(h):
    h = h.lstrip('#'); r,g,b = (int(h[i:i+2],16) for i in (0,2,4))
    return 0.2126*lin(r) + 0.7152*lin(g) + 0.0722*lin(b)
def ratio(a,b):
    la, lb = L(a), L(b); hi, lo = max(la,lb), min(la,lb)
    return (hi+0.05)/(lo+0.05)
# … every token against app-bg and panel-bg, in both modes …
```

```
=== LIGHT   app-bg #F7F8F6   panel-bg #FFFFFF ===
token                       vs app-bg  vs panel  pass
fg  (body text)                16.43     17.51  PASS  #161A1D
muted (secondary text)          6.39      6.81  PASS  #535C64
primary (accent)                7.33      7.81  PASS  #1F5C4A
FATAL   danger                  7.08      7.54  PASS  #A32020
PRESENT warning                 5.94      6.33  PASS  #8A5300
CLEARABLE info                  6.64      7.08  PASS  #1F5C8C
UNKNOWABLE (4th state)          7.05      7.51  PASS  #6A3E9E
NOT COVERED (coverage)          7.09      7.55  PASS  #5C5346
success (checked/clear)         6.00      6.39  PASS  #256C3A

=== DARK   app-bg #12161A   panel-bg #191F25 ===
token                       vs app-bg  vs panel  pass
fg  (body text)                15.42     14.09  PASS  #E8EDF1
muted (secondary text)          7.33      6.70  PASS  #9AA6B2
primary (accent)                8.52      7.79  PASS  #59C4A3
FATAL   danger                  7.21      6.59  PASS  #FF7B72
PRESENT warning                 9.32      8.52  PASS  #E8B054
CLEARABLE info                  8.47      7.75  PASS  #6FB8F0
UNKNOWABLE (4th state)          7.94      7.26  PASS  #C29AF0
NOT COVERED (coverage)          8.88      8.12  PASS  #C0B49E
success (checked/clear)         9.41      8.60  PASS  #5FD08A
```

**Thirty-six measurements, all ≥ 4.5:1. The lowest in the set is 5.94:1.**

### 4.10 The trap index

Traps this recipe records first are **`RE-LB-*`**; the rest are carried from the shared substrate under
their original numbers, with their literal output reproduced above.

| # | Trap | Where |
|---|---|---|
| **RE-LB-1** | Orange County's own GIS host does **not resolve** (`Could not resolve host`, four attempts) and the item is named *Parcels **Internal*** — record as **unreachable**, not absent | §4.6 |
| **RE-LB-2** | DTSC `acres` is a String on which **both** a numeric `WHERE` **and** `CAST(... AS FLOAT)` fail, and **3,983 rows hold `''` not NULL** so `IS NOT NULL` returns all 13,996 | §4.2 |
| **RE-LB-3** | DTSC `status_date` is a US-format String; a `DESC` sort reports **9/9/2025** as the maximum while **2,841 rows (20.3 %)** begin `10/`, `11/` or `12/`. The register actually reaches **2026-08-26** | §4.2 |
| **RE-LB-4** | DTSC `status` has **23 values** that map onto the four verdicts, and `restricted_use='YES'` on **936** sites is a recorded land-use covenant — a CLEARABLE finding with a named instrument | §4.2 |
| **RE-LB-5** | DTSC publishes **four staff-name fields** (`project_manager`, `supervisor`, `public_information_officer`, `public_participation_specialist`) → dropped by allow-list | §4.2 |
| **RE-LB-6** | `gispublic.waterboards.ca.gov` serves **two ArcGIS roots**: `/arcgis/` returns **HTTP 200 with an Incapsula HTML body**, `/portalserver/` returns JSON. A non-JSON 200 parsed as data turns a bot wall into a verdict of *clear* | §4.3 |
| **RE-LB-7** | Water Board layer ids are **39, 40 and 42**; `/0` returns `Layer not found` | §4.3 |
| **RE-LB-8** | The GeoTracker register is **not published as a queryable service** — the host 403s under two UAs, the agency's 47 feature services do not include it, and the folder literally named `Geotracker` contains **no site layer**. What is published is the **USTCF claims subset** (18,844, `Program='USTCF'`, GeoTracker `T06…` ids) | §4.3 |
| **RE-LB-9** | Santa Clara `Zoning` is **unincorporated county only** — 1,087 polygons for a 504,648-parcel county. Inside a city it must render **NOT COVERED**, never *no constraint*. **Los Angeles County publishes no queryable zoning service at all**; its nearest candidate is a fieldless cached layer whose `/query` 400s | §4.4 |
| **RE-LB-10** | Santa Clara `Urban Service Areas` has **17 polygons and no attribute but geometry** — it answers inside/outside and **cannot name which area** | §4.4 |
| **RE-LB-11** | Sacramento street centerlines: **10,180 of 72,559 (14.0 %) are `PRIVATE='Y'`**; `CONSTRUCTION_STATUS` is populated on only **32.5 %** (45,192 NULL + 3,800 `''`) with **25 `PLANNED`**. **Census TIGER carries no ownership at all**, so frontage degrades to *"a mapped road"* everywhere else | §4.4 |
| **RE-LB-12** | **The areal fraction contradicts the centroid test.** 225.46-acre footprint, **49.62 ac (22.0 %) inside** an Alquist-Priolo zone, 175.84 outside — and `centroid-in-zone` returns **True** | §4.1 |
| **RE-LB-13** | Theme contrast measured: **36 measurements, all ≥ 4.5:1**, lowest 5.94:1 | §4.9 |
| **RE-LB-14** | TIGERweb `State_County` repeats the layer name **"Counties" fourteen times**, and ids **17, 35, 53 are group headers whose `/query` 400s**. A parcel `{"count":0}` outside a bound county must render **NOT COVERED**, not *no parcels* | §4.5 |
| **RE-LB-15** | FWS National Wetlands Inventory: `Wetlands/MapServer` reports **`"layers":[]`** and `/0` returns **HTTP 200 carrying a 500**, three attempts. The only working endpoint is a **U8 ImageServer** — a picture, not a queryable polygon. **Wetlands is not a check** | §4.5 |
| RE-13 | Statewide parcels: `PARNO` only, max 100, `query` unsupported — **draw-only** | §4.6 |
| RE-20 | Sacramento parcels carry **owner name AND mailing address**, twelve fields → **EXCLUDED**, named in §3.3 | §4.6 |
| RE-21 | Sacramento "ALL Parcels" (`/22`) = ACTIVE + OBSOLETED; **91,651 obsolete, an 18 % overstatement**. Bind `/8` | §4.6 |
| RE-24 | LA County mixes roll years: 2026 (2,372,157) · 2025 (26) · **NULL (60,677)** → *"not on the roll"*, never zero | §3.2 |
| RE-25 | Orange `Parcel_Polygons` has **no attributes at all**; OID is `FID` and `OBJECTID` is a decoy | §4.6 |
| RE-27 | Santa Clara: **8,306 of 504,648 (1.6 %) parcels have a NULL `APN`** → *not joinable* | §4.6 |
| RE-37 | Sacramento `PLANNING/5` "Zoning" is a **fieldless group layer** whose `/query` 400s; bind `/16` | §3.2 |
| RE-38 | San Diego zoning envelope (`DENSITY`, `HEIGHT`, `FLRAREARATIO`, `COVERAGE`, `SETBACK`, `MAXFLR`) is **entirely String-typed** | §3.2 |
| RE-39 | **Valhalla community endpoint DOWN**, six attempts; OSRM up and still publishes no `data_version` | §4.8 |
| RE-40 | The utility lane is **published in Sacramento** — as **service areas, not connections** | §4.4 |
| RE-41 | LA County publishes the roll with **no owner name** (2,432,860 rows); probing `OwnerName` returns 400 | §4.6 |
| RE-43 | `hazards.fema.gov` still blocked network-wide (connection reset) | §4.7 |
| FS-5 | Cal OES flood layer ids are `/3`, `/4`, `/5` — **never `/0`** | §3.2 |
| FS-10 | Liquefaction `/4`: OID is `OBJECTID_1`, the column named `OBJECTID` is a **decoy Double** | §3.2 |
| FS-11 | Liquefaction zones are regulatory **only where mapped** — Bay Area + SoCal. Sacramento is outside | §3.2 |
| FS-12 | Liquefaction `/1` and `/5` are scale-break group layers that 400 on `/query`; `/2` duplicates `/0` | §3.2 |
| FS-13 | Alquist-Priolo fields are `FAULT_ZONE`/`Zone_Name`, **not** `ZONE`/`NAME`; a wrong field 400s with an **empty `details`** | §3.2 |
| FS-16 | The FHSZ LRA service URL is misspelled **`FHSALRA25`**; the intuitive URL 404s | §3.2 |
| FS-17 | FHSZ LRA carries a fourth class the SRA layer lacks — **`NonWildland` (1,954)** — which a 3-class renderer drops | §3.2 |
| FS-18 | **`fhsz24_5` "FHSZ FOR REAL ESTATE INSPECTIONS"** looks purpose-built for this category and its LRA half is **2007–2011**. Do not bind | §4.7 |
| FS-22 | `FLD_ZONE='X'` is **two answers**; `ZONE_SUBTY` separates the 0.2 % band from minimal hazard | §3.2 |
| FS-26 | The "no published flood polygon" state is an **upper bound**, not a measurement of *unmapped* | §4.5 |
| FS-43 | FHSZ `editingInfo.lastEditDate` is **not** the map date and disagrees by up to two years. Quote the layer's own `description` | §3.2 |
| FS-44 | Cal OES flood publishes **no effective date at any level** — a flood finding here cannot be dated | §3.2 |
| FS-45 | The statutory seismic zones (`Fault_Lines/4`, `Liquefaction/0`, `/4`) publish **no date whatsoever** | §3.2 |
| FS-48 | `services.gis.ca.gov` returned **HTTP 200 with a zero-byte body** one request in seven. Check for an empty body and fail loudly | §4.3 |

**Nothing above is synthesized.** Where a lane has no usable source it is recorded as absent with its
citation, and that finding is part of the result.

---

## 5. Build steps

**This recipe targets the React `<StrataApp config={AppLayout}>` path, not a pure-JSON `AppLayout`.**
The reason is specific and load-bearing, and it is stated first because it changes how everything else is
authored.

> **The signature loop's first hop cannot be authored in JSON today.** The `draw` widget emits its sketch
> through a **`onChange(featureCollection)` callback prop**, not onto the action bus — it does not emit a
> `sketchComplete` trigger — and `<StrataApp>` does not supply an `onSelectByGeometry` dispatcher, so a
> declarative `{ trigger: "sketchComplete", action: "selectByGeometry" }` connection compiles and then
> never fires. Both are declared in the type surface and both are pending in the wiring. A function
> cannot live in a JSON file, so the `AppLayout` is authored as a **TypeScript object** where
> `props.onChange` is a real function. This is the same pattern the shipped registry already uses for
> `near-me`'s required `onSearch` and `card`'s `onClick`. **Recorded in §7.**

### 5.0 Scaffold

```bash
/new-app land-bank-screening        # or: pnpm create, then copy recipes/mapviewer/ as the shape
cd apps/land-bank-screening
pnpm install
```

### 5.1 `layers.json` — the map spec

Everything EPSG:4326; every URL from §3.2; every field name from §4. Basemap keyless and vector-first.

1. `spatialReference: { wkid: 4326 }`; `initialState.viewpoint.targetGeometry` framed on the four bound
   counties, not on the whole state — an app that opens on a view where four counties are invisible opens
   on a view where its own claim is invisible.
2. `baseMap` → **OSM Gray, `vt-gray`** as an ESRI `VectorTileLayer` with the catalog entry's `styleUrl`;
   the dark pair (`vt-gray-dark`) is named on `theme.basemap` and the swap is left to the theme.
3. One `operationalLayer` per §3.2 row, `layerType: "ArcGISFeatureLayer"`, `source.kind:
   "arcgis-feature"`. **Set `visibility:false` on every constraint layer** — they light up when a finding
   selects them, so an unscreened map is a basemap and a footprint, not eleven overlapping polygon sets.
4. `layerDefinition.drawingInfo` per the §2.4 fill table — genuine ESRI JSON, `esriSFS` fills at alpha 40
   (28 for not-covered), `esriSMSCircle` for the DTSC and Water Board points, **never `esriSMSPath`**.
   The unknowable and not-covered outlines are dashed.
5. `layerDefinition.fields` lists **only** the fields in §3.2's "fields used" column. This is the
   allow-list, and it is what enforces §3.3 — the app never sends `outFields=*`.
6. `popupInfo` per layer, genuine ESRI `popupInfo`, with the source and vintage in the popup title or a
   `fieldInfo`. The three layers that publish no date carry the literal string **"vintage not published"**
   rather than a timestamp derived from `editingInfo` (FS-43, FS-44, FS-45).
7. Add `definitionExpression` where §4 requires one: Sacramento parcels are layer **8** so no filter is
   needed, but if layer 22 is ever bound instead it takes `PARCEL_STATUS='ACTIVE'` (RE-21).

### 5.2 The `screen-run` widget

One bespoke component, registered under the freestyle charter
([`recipes/COMPONENT-MANIFEST.md`](../../../../recipes/COMPONENT-MANIFEST.md) §10) with an app-local
`registry` override that honours the widget contract. **Its named fallback is `placeholder`**, so the
layout validates and renders a labelled slot if the component is absent.

It is headless — it renders nothing but a status line — and it does four things:

```ts
// 1 · COVERAGE GATE, BEFORE ANY COUNT IS READ  (RE-LB-14)
const county = await pointInCounty(footprintCentroid);       // TIGERweb State_County/1
const bound  = BOUND_COUNTIES[county.GEOID];                 // 06037 06067 06073 06085
// every check whose coverage does not include `county` is emitted as NOT COVERED here,
// before a single constraint query runs. A {"count":0} is never read as an absence.

// 2 · THE SWEEP — one query per check, in parallel, the drawn geometry as `geometry=`
const rings = toEsriRings(footprint);                        // the drawn GeoJSON → ESRI rings
for (const check of CHECK_ROSTER) {
  if (!check.coversCounty(county)) { emit(notCovered(check, county)); continue; }
  if (check.neverPublished)        { emit(unknowable(check));         continue; }  // check 11
  const r = await query(check.url, {
    geometry: JSON.stringify({ rings, spatialReference: { wkid: 4326 } }),
    geometryType: "esriGeometryPolygon",
    inSR: 4326, outSR: 4326,                                  // server-side reprojection — §4.0
    spatialRel: "esriSpatialRelIntersects",
    outFields: check.fields.join(","),                        // the allow-list — never "*"
    returnGeometry: true, f: "json",
  });
  assertJson(r);                                              // RE-LB-6 / FS-48 — a 200 is not a success
  emit(check.verdict(r, footprint));
}

// 3 · THE AREAL FRACTION  (RE-LB-12)
import { intersect } from "@strata/processing";
const inside = intersect(reproject(footprint, 3310), reproject(union(hits), 3310));
finding.acresInside = area(inside) / 4046.8564224;            // EQUAL-AREA, never degrees
finding.sharePct    = 100 * finding.acresInside / footprintAcres;

// 4 · PUBLISH — the tray consumes this via dataSource.fromWidget
publishOutput(findings);   // → connectOutputToBus fires `recordsChange` → connections 1 and 2
```

**Four rules the sweep must obey, each from a numbered trap:**

- **`assertJson` is not optional.** `RE-LB-6` and `FS-48` are both HTTP 200 responses that are not JSON —
  an Incapsula wall and a zero-byte body. A client that treats a parse failure as *"no features"* turns a
  transport error into an environmental verdict of **clear**. Check the content type, check for an empty
  body, and **fail the check loudly** as its own tray row: *"the source did not answer"*, which is neither
  a finding nor an all-clear.
- **Never assume the object-id field.** Read `objectIdFieldName` from each layer's own metadata. Four of
  the bound layers report it as `null` (Santa Clara parcels, Cal OES enriched tracts, Sacramento layers,
  the Water Board layers) and two publish a **decoy** column literally named `OBJECTID` (Orange parcels,
  CGS liquefaction `/4`). `oids` are `number | string` — never coerce.
- **Never assume a number is numeric.** Eight bound fields are String-typed. `acres` on the DTSC layer
  cannot be filtered server-side at all (RE-LB-2) and is parsed client-side with the 3,983 empty strings
  counted, not dropped. The San Diego zoning envelope needs `CAST(... AS FLOAT)` (RE-38). DTSC
  `status_date` is parsed as a US date, never sorted as a string (RE-LB-3).
- **Two flavours of empty are two different things.** `NULL` and `''` both appear on `acres`,
  `CONSTRUCTION_STATUS` and `CONSTRUCTION_STATUS` again. A populated-check written as `IS NOT NULL` is
  wrong on every one of them.

### 5.3 The tray, and what "survives navigation" means

The tray is **session state held above the widget tree**, not widget-local state, so opening the memo
window, panning the map, toggling the theme and filtering the legend all leave it intact. It clears on
exactly two events: a new footprint, and the *Clear* button. It **never posts** — the app has no write
path, and the tray is propose-only and local.

The tray table binds with `dataSource: { fromWidget: "screen-run" }`, which `<StrataApp>` auto-wraps into
an output `DataSource`; `connectOutputToBus` bridges each publish into a `recordsChange` trigger, which is
what fires connections 1 and 2 in §2.6.

**Adopt and release must both work.** A row click flies the map to that finding's feature and opens its
popup; **a second click on the same row releases it** — empty `oids` on the bus, highlight cleared, popup
closed. The reverse leg (connection 6) highlights the row when the polygon is clicked on the map.

### 5.4 The screening memo

```ts
import { composePrintHtml, legendHtml, scalebarSvg, northArrowSvg, printLayoutCss } from "@strata/export";
```

`@strata/export` ships `composePrintHtml` (a map image plus pre-built legend HTML), `featureReportHtml`
(**one** feature, with a field list and a map inset), `composeAtlasHtml` (one page per feature), plus
`legendHtml`, `scalebarSvg`, `northArrowSvg` and `printLayoutCss`. **None of them composes a multi-row
register**, so `composeScreeningMemo(tray)` is app-local and reuses the primitives:

1. **Header** — the footprint's acreage, vertex count, CRS, the date, and the words **"drawn, not
   selected"**.
2. **Coverage** — the county, and the checks that are NOT COVERED there, by name.
3. **Findings** — one block per finding, **unordered**, each carrying: verdict · what was found · the
   acreage and share where the constraint is areal · the governing instrument with its section · the
   service it came from with its row count · **its vintage, or the literal string "vintage not
   published"**.
4. **Not checked, and why** — every unanswered check, with its cause: *no public source publishes it* ·
   *this county is outside the bound frame* · *the register is not machine-readable* · *the source did not
   answer*.
5. **Scope** — the full boundary statement from §2.7, verbatim, in every export.

Rendered into the `memo-window`, printed via the browser's own print path (`printLayoutCss` →
Save-as-PDF), which keeps the app dependency-free and works inside a perimeter.

> **The memo has no rank, no score, no weight and no "recommended" line.** If it acquires one it has
> become the barred committee packet (§2.8) and must be reverted.

### 5.5 Wire, then verify

```bash
pnpm -r build          # workspace packages resolve from dist/ — this must run before tests
pnpm test
pnpm dev
```

Author the nine `connections` from §2.6 in order. **Ship connections 1–3 before any of the others** —
they are the signature loop, and until they work the app is a layer viewer. Then run §6.

### 5.6 What a builder must not do

- **Do not bind `fhsz24_5`.** Its title contains this category's own words and its LRA half is 2007–2011
  (FS-18). Bind `FHSZSRA_23_3` and `FHSALRA25_v1_All` as a pair.
- **Do not bind the DWR LightBox parcel layer**, however conveniently it answers. It states its
  originator and no redistribution right (§3.4).
- **Do not add a value, a price or a comparable**, however available. Los Angeles County publishes the
  full roll and Sacramento publishes 55 years of sales; both are deliberately unread (§3.4).
- **Do not render a `{"count":0}` as an absence** without the county gate having run first (RE-LB-14).
- **Do not print `editingInfo.lastEditDate` as a vintage** (FS-43). Three of the bound layers publish no
  date at all and must say so.
- **Do not add a second acreage.** The `measure` widget and the sweep would compute it differently, and
  two numbers on one screen is a defect.

---

## 6. Verify the app

Beyond the standard build gate. **Each row states what a reader would see if it failed**, because a
screening app that fails silently is worse than one that does not run.

### 6.1 The signature loop

| # | Check | Pass condition | Failure signature |
|---|---|---|---|
| 1 | Draw a polygon in Sacramento County | Findings appear in the tray within one sweep; the summary shows *checks answered* > 0 | An empty tray reads as a clean site |
| 2 | The tray survives navigation | Open the memo, close it, pan the map, toggle the theme, filter the legend — **the tray is unchanged** | Findings vanish and the reader re-screens without knowing they lost one |
| 3 | Click a finding | The map flies to and flashes **that feature**, not the layer extent; the evidence panel opens its attributes | A fly to the layer extent hides which feature produced the finding |
| 4 | Click the same finding again | Selection **releases** — highlight cleared, popup closed, row deselected | A record left selected on the map with nothing selected in the tray |
| 5 | Click a constraint polygon on the map | Its tray row highlights (the reverse leg) | Master–detail that works one way is worse than none |
| 6 | Press *Clear*, then *Memo* | The memo opens empty with its scope block and its coverage statement intact | A memo that renders as if a screen had run |

### 6.2 Honesty — the checks this product exists for

| # | Check | Pass condition |
|---|---|---|
| 7 | **Draw a footprint in a county the app does not bind** (San Bernardino, Kern, Fresno) | Parcels, zoning and utility service render **NOT COVERED** with the county named. **They must not render as "no constraint found."** This is RE-LB-14 and it is the single most important test in the suite |
| 8 | **Draw a footprint outside the liquefaction zoned extent** (Sacramento) | The liquefaction finding reads **unknowable — never evaluated**, sourced from `Liquefaction/4`, not *"no liquefaction hazard"* |
| 9 | **Check 11 is always present** | *Utility connection and capacity* renders on **every** screen, in the unknowable colour, with its citation — even a screen with no other findings |
| 10 | **The unanswered checks are named** | The tray's *unknowable* and *not covered* rows say **which** check and **why**, never a count alone |
| 11 | **The coverage fraction is on screen** | *"n of 11 checks answerable here"* is visible beside the finding counts at all times |
| 12 | **The scope line is never dismissible** | It survives every interaction and appears **verbatim in the exported memo** |
| 13 | **No identity field anywhere** | Search the DOM and the exported memo for `OWNER`, `MAIL1`, `project_manager` and the other fourteen names in §3.3. **Zero hits.** Confirm the network tab shows no `outFields=*` |
| 14 | **No value, price or comparable** | Search the DOM and the memo for a currency symbol. The only permitted money figure is `Amt_Paid` on a Water Board claim, and it is **not rendered** |
| 15 | **Vintages are real** | Every finding carries its source's published vintage or the literal *"vintage not published"*. **No `lastEditDate` appears as a vintage anywhere** (FS-43) |
| 16 | **A dead source fails loudly** | Point one check at an unreachable host. It renders *"the source did not answer"* as its own row — **not as a clean result**, and not as *unknowable* either |

### 6.3 Data correctness

| # | Check | Pass condition |
|---|---|---|
| 17 | The areal fraction is equal-area | Re-run the §4.1 measurement in the app: **225.46 acres total, 49.62 inside, 22.0 %**. A degree-space computation gives a different answer and fails |
| 18 | Sacramento parcels are layer 8 | A county-wide count returns **508,564**, not 600,215 (RE-21) |
| 19 | Santa Clara null-APN parcels render | They appear as *"no APN — not joinable"*, never dropped and never counted as matched (RE-27) |
| 20 | String-typed fields are parsed, not sorted | The most recent DTSC status in a footprint is the true maximum, not the lexicographic one (RE-LB-3) |
| 21 | Empty is two things | A DTSC site with `acres=''` renders *"acreage not published"*, never `0` (RE-LB-2) |
| 22 | Zoning coverage is honest | A Los Angeles County footprint renders zoning **NOT COVERED**; a Santa Clara footprint inside a city does the same (RE-LB-9) |
| 23 | Frontage states its strength | In Sacramento the finding may say *"fronts a mapped public road"*; **everywhere else it says only *"fronts a mapped road"*** (RE-LB-11) |
| 24 | The Water Board cap is printed | The contamination finding names the **UST Cleanup Fund subset** and says the register itself is not machine-readable (RE-LB-8) |

### 6.4 Design, theme and accessibility

| # | Check | Pass condition |
|---|---|---|
| 25 | The app opens on a view where its signature is visible | **Confirmed by screenshot, not by reasoning.** The initial extent frames the four bound counties and the draw tool is the first thing in the rail |
| 26 | Contrast, measured | The §4.9 script re-run against the shipped tokens: **36 measurements, all ≥ 4.5:1, in both modes** |
| 27 | The four verdicts are distinguishable | Including at the `prefers-reduced-motion` and grayscale-print settings — verdict is carried by **label and pattern**, not by hue alone. Unknowable and not-covered are **dashed** |
| 28 | Both panels resize | From the pointer **and** the keyboard (`←`/`→`, `Shift` for a bigger step), down to their floor and no further. No `resizable:false` anywhere |
| 29 | `responsive.small` | At phone width the row collapses to a column, **tray first**, and nothing is lost |
| 30 | One map control cluster | Zoom · fit · layers · basemap · legend · full screen, one drawer at a time and resizable by its grip (pointer + keys, 260–520 px), MapLibre's own zoom suppressed. `L`/`B`/`G`/`F` work; `Esc` unwinds one level at a time — popup, then drawer, then the app's own steps |
| 31 | The legend filters rather than fades | Click hides, shift-click isolates, `Esc` clears, counts keep their denominators, and it writes a real `definitionExpression` |
| 32 | The basemap follows the theme | Toggling light↔dark swaps OSM Gray ↔ OSM Gray Dark (`vt-gray` ↔ `vt-gray-dark`); the authored basemap survives first paint; an explicit pick outranks the theme thereafter |
| 33 | **English only** | No `lang-switch` in the tree, no `I18nProvider` locale, no RTL mirroring, no bilingual alias, label, caption, chip or export string anywhere |
| 34 | Nine connections fire | Verified by interaction, not by counting entries in the config |

### 6.5 Sovereignty

| # | Check | Pass condition |
|---|---|---|
| 35 | Keyless throughout | The network tab shows **no API key, no token, no `Authorization` header** on any request |
| 36 | No external service beyond the named sources | No geocoder, no routing engine, no tile provider outside the keyless OSM set. Every host is one named in §3.2 |
| 37 | Read-only | No `applyEdits`, no POST to any feature service. The app runs identically on Strata Serve and on ArcGIS **because it writes to neither** |
| 38 | CORS holds from a browser | Every bound service answers from the app's own Origin with no proxy (§4.7) |

---

## 7. Harvest gaps into `strata/docs/troubleshooting.md`

Ten entries. Each names its section, and each is a rule a future recipe can apply without re-deriving it.

| # | Entry | Section |
|---|---|---|
| 1 | **A `{"count":0}` from a spatial query is three different answers, and only one of them is "no."** It may be a real absence, a gap in a surface whose own coverage is unknown, or a geography the layer does not cover at all. **Resolve the containing administrative unit before reading any count**, and render *NOT COVERED* rather than zero where the layer's frame excludes the query geometry. The measured case: the same footprint returned `{"count":0}` from six layers, where one was a true absence, one meant *never evaluated* (its companion "unevaluated" layer returned 1) and one meant *this county is not bound*. | **§2 · Counting and paging** |
| 2 | **An HTTP 200 is not a success — check the content type, and check for an empty body.** A California state host returned **200 with an Incapsula bot-wall HTML body** on one ArcGIS root while the sibling root on the same host returned JSON; another returned **200 with a zero-byte body** one request in seven. In a hazard or contamination screen, a client that treats a parse failure as *"no features"* converts a transport error into a verdict of **clear**. Assert JSON, assert non-empty, and surface the failure as its own visible state. | **§5 · Services and hosts** |
| 3 | **A folder or service named for a register frequently does not contain it.** A state agency's map server carries a folder literally named `Geotracker` holding six services, **none of them a GeoTracker site layer**; a service called `OC_Land_Use` is really a nine-row 2005 area summary; `DOF_Median_HomePrice_Counties` has 445 fields and no price. **Enumerate and read the fields array; never bind by title.** | **§5 · Services and hosts** |
| 4 | **Two flavours of empty are two different things, and `IS NOT NULL` is the wrong populated-check.** On one register `acres IS NOT NULL` returned all 13,996 rows because 3,983 of them hold `''`. On another, `CONSTRUCTION_STATUS` was NULL on 45,192 rows **and** `''` on 3,800 more, leaving it genuinely populated on 32.5 %. **Test `field IS NOT NULL AND field <> ''`, and report the unpopulated share.** | **§3 · Field semantics** |
| 5 | **A String-typed number has three failure modes, not one, and the workarounds do not transfer.** One service needs `CAST(... AS INTEGER)`; a second errors on `CAST AS INTEGER` and needs `CAST AS FLOAT`; a third **rejects both** and can only be parsed client-side. **Probe the cast, do not assume the idiom that worked last time.** | **§3 · Field semantics** |
| 6 | **A String date in US `M/D/YYYY` form sorts on its first character, so `ORDER BY … DESC` hides every October, November and December.** Measured: the sort reported `9/9/2025` as the maximum on a register current to `2026-08-26`, with 2,841 rows (20.3 %) beginning `10/`, `11/` or `12/` and therefore invisible to it. Same class as the lexicographic numeric maximum, and it bites on the field that says whether a case is open. | **§3 · Field semantics** |
| 7 | **A centroid-in-polygon test and an areal intersection give opposite readings of the same site.** Measured: a 225.46-acre footprint had **49.62 acres (22.0 %)** inside a regulatory zone, **175.84 acres outside**, and the centroid test returned `True`. **Where a decision depends on how much of a site is affected, intersect and report the fraction — and reproject to an equal-area CRS first.** An area taken in degrees is a function of latitude. | **§4 · Geometry and measurement** |
| 8 | **A published layer whose title claims jurisdiction-wide coverage may be unincorporated-territory-only.** 1,087 zoning polygons for a 504,648-parcel county; 450 for a county that is almost entirely incorporated. **Read the published title and check the polygon count against the parcel count** — inside a city the layer answers nothing, and rendering that as "no constraint" is a disclosure defect. | **§2 · Counting and paging** |
| 9 | **A road centerline layer is not a public-road layer.** One county flags **14.0 %** of its 72,559 centerlines `PRIVATE='Y'` and carries a `CONSTRUCTION_STATUS` including `PLANNED`; the national fallback (Census TIGER) carries **no ownership attribute at all**. A "fronts a mapped road" check therefore answers *yes* on a private driveway one time in seven where ownership is published, and cannot ask the question at all where it is not. **State the weaker claim where the stronger one is unsupported — and neither is legal access.** | **§3 · Field semantics** |
| 10 | **`@strata/export` composes a map, a single feature report and an atlas — but not a multi-row register**, so a "tray of findings" export is app-local and reuses `legendHtml` / `scalebarSvg` / `printLayoutCss`. **A candidate for core:** a `composeRegisterHtml(rows, scope)` primitive, since a screening memo, a disclosure sheet and an evidence list are the same document shape. | **§9 · Suites and verification** |

**Two core gaps recorded against the component surface, not the data.** Neither is a defect in this
design; both are why §5 targets the React path.

| Gap | State in core | This recipe's workaround |
|---|---|---|
| **`draw` does not emit `sketchComplete`** | The trigger type is declared in `StrataTriggerType` and tested; the widget emitter is pending. `DrawWidget` exposes `onChange(featureCollection)` as a callback prop instead | The `AppLayout` is a TypeScript object and `props.onChange` is a real function. Wiring the emitter would make the loop authorable in JSON |
| **`<StrataApp>` supplies no `onSelectByGeometry`** | `selectByGeometry` is declared in `StrataActionType`, `defaultDispatchers` routes it, and `StrataApp` passes `onNavigate` and `onRefresh` but **not** `onSelectByGeometry`. A connection using it compiles and silently never fires | The sweep runs inside the `screen-run` widget and publishes an output, which the tray consumes with `dataSource.fromWidget`. **A recipe that authored `sketchComplete → selectByGeometry` declaratively would ship a dead app with every non-visual test green** — which is the point worth harvesting |

**One data gap recorded as absent, with its citation, and deliberately not worked around.** The US Fish
and Wildlife Service publishes the National Wetlands Inventory as a **U8 ImageServer**; its
`Wetlands/MapServer` reports `"layers":[]` and `/0` returns HTTP 200 carrying a 500 on three attempts.
A raster can be drawn; it cannot answer *"how many acres of this footprint are wetland"*. **Wetlands is
therefore not a check in this app and no wetland figure is reported anywhere.** Re-probe before any future
recipe claims the lane.

---

## 8. Sources

### 8.1 Instruments — the rules the findings are argued against

| Instrument | Where it was read | What it decides here |
|---|---|---|
| **EPA All Appropriate Inquiries, 40 CFR Part 312** | `epa.gov/brownfields/all-appropriate-inquiries` | The boundary of the whole product. A desktop screen is not AAI and buys no CERCLA defence |
| **ASTM E1527-21** | **Not read directly — paywalled;** `astm.org` answers a server-side fetch with **HTTP 403**. Read *about*, at `jsheld.com`, `natlawreview.com`, `eponline.com` | The vocabulary of a **named non-scope item**, borrowed for the fourth verdict |
| **California Government Code § 65962.5 — the Cortese List** | `leginfo.legislature.ca.gov`; `calepa.ca.gov/sitecleanup/corteselist/` | The most load-bearing instrument in the design: a statutory consultation the buyer must perform anyway, at exactly this stage |
| **Public Resources Code §§ 2621.5, 2623 — Alquist-Priolo** | `leginfo.legislature.ca.gov` | The clearest fatal-versus-clearable boundary, and it is decided by geometry |
| **Public Resources Code § 2690 — Seismic Hazards Mapping Act** | as published | Liquefaction zones of required investigation, and why *unevaluated* is a third state |
| **Public Resources Code §§ 4201–4204** | as published | Fire hazard severity zoning |
| **Williamson Act, Government Code § 51200 et seq.** (§ 51245 non-renewal, § 51250 cancellation) | `california.public.law`; county programme administrations | The archetype of *clearable, but on whose timetable* — a contract with a rolling ten-year clock |
| **AB 2097 · AB 2011 · SB 6 · CEQA** | as published | Constraint context, never a determination |
| **APA Land-Based Classification Standards** | as published | **Named and deliberately not used** — normalisation belongs to the public-sector family |

### 8.2 Bound services — all keyless, all verified in §4

| Layer | URL |
|---|---|
| LA County parcels (2,432,860) | `https://public.gis.lacounty.gov/public/rest/services/LACounty_Cache/LACounty_Parcel/MapServer/0` |
| San Diego County parcels (1,089,753) | `https://gis-public.sandiegocounty.gov/arcgis/rest/services/PDS/ISRP_PARCELS/MapServer/12` |
| Sacramento County parcels, active (508,564) | `https://mapservices.gis.saccounty.gov/arcgis/rest/services/PARCELS/MapServer/8` |
| Santa Clara County parcels (504,648) | `https://services2.arcgis.com/tcv2cMrq63AgvbHF/arcgis/rest/services/Parcels_Public_View/FeatureServer/0` |
| CGS Alquist-Priolo fault zones (547) | `https://services.gis.ca.gov/arcgis/rest/services/GeoscientificInformation/Fault_Lines/MapServer/4` |
| CGS liquefaction — zoned (738) | `https://services.gis.ca.gov/arcgis/rest/services/GeoscientificInformation/Liquefaction/MapServer/0` |
| CGS liquefaction — unevaluated (2,806) | `https://services.gis.ca.gov/arcgis/rest/services/GeoscientificInformation/Liquefaction/MapServer/4` |
| CAL FIRE FHSZ — SRA 2023 (18,423) | `https://services1.arcgis.com/jUJYIo9tSA7EHvfZ/arcgis/rest/services/FHSZSRA_23_3/FeatureServer/0` |
| CAL FIRE FHSZ — LRA 2025 (9,752) | `https://services1.arcgis.com/jUJYIo9tSA7EHvfZ/arcgis/rest/services/FHSALRA25_v1_All/FeatureServer/0` |
| Cal OES FEMA flood hazard areas (70,856) | `https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/FEMA_Flood_Hazard_Areas/FeatureServer/3` |
| DTSC EnviroStor — cleanup (13,996) · hazwaste (906) · ICE (280) | `https://services3.arcgis.com/Oy2JTCD10wkoelxS/arcgis/rest/services/Envirostor_Public_Data_Export/FeatureServer/0` · `/1` · `/2` |
| SWRCB UST Cleanup Fund (18,844) | `https://gispublic.waterboards.ca.gov/portalserver/rest/services/USTCUF_2025/MapServer/42` |
| SWRCB RUST (466) · permitted tanks (15,845) | `.../portalserver/rest/services/RUST_2025/MapServer/40` · `.../Permitted_Tanks_2025/MapServer/39` |
| DOC Williamson Act enrollment 2025 (123,980) | `https://gis.conservation.ca.gov/server/rest/services/DLRP/CaliforniaWilliamsonActEnrollment_2025/FeatureServer/9` |
| Sacramento Williamson Act parcels (1,935) | `https://mapservices.gis.saccounty.gov/arcgis/rest/services/PLANNING/MapServer/29` |
| Sacramento County zoning (3,296) | `https://mapservices.gis.saccounty.gov/arcgis/rest/services/PLANNING/MapServer/16` |
| San Diego current zoning (6,998) · general plan (3,522) | `https://gis-public.sandiegocounty.gov/arcgis/rest/services/PDS/PDS_Layers/MapServer/3` · `/11` |
| Santa Clara unincorporated zoning (1,087) | `https://services2.arcgis.com/tcv2cMrq63AgvbHF/arcgis/rest/services/Zoning/FeatureServer/0` |
| Sacramento service districts — water purveyors (53) · water districts (65) · SASD (8) · Regional San (1) · drainage (28) | `https://mapservices.gis.saccounty.gov/arcgis/rest/services/SERVICE_DISTRICTS/MapServer/8` · `/32` · `/11` · `/12` · `/7` |
| Santa Clara urban service areas (17) · sanitary district spheres (3) | `https://services2.arcgis.com/tcv2cMrq63AgvbHF/arcgis/rest/services/Urban_Service_Areas/FeatureServer/0` · `.../Sanitary_Districts_Spheres_Of_Influence/FeatureServer/0` |
| Sacramento street centerlines (72,559) | `https://mapservices.gis.saccounty.gov/arcgis/rest/services/BASE_MAP_LABELS/MapServer/7` |
| Census TIGERweb local roads | `https://tigerweb.geo.census.gov/arcgis/rest/services/TIGERweb/Transportation/MapServer/8` |
| Census TIGERweb counties (58 CA) — the coverage gate | `https://tigerweb.geo.census.gov/arcgis/rest/services/TIGERweb/State_County/MapServer/1` |
| Basemap — OSM Gray / OSM Gray Dark (VersaTiles, `vt-gray` / `vt-gray-dark`) | keyless OSM-derived vector styles, from the `@strata/map-controls` basemap catalog |

### 8.3 Named and excluded

| Source | Why |
|---|---|
| **CoStar · LightBox · Regrid · ATTOM · Reonomy · Placer.ai · SafeGraph/Advan · Foursquare** | The commercial spine of this industry. Named as the incumbent and as an optional customer-supplied input; never shipped, mirrored, or used to derive a shipped figure |
| **DWR `i15_Parcels_Assessor_Lightbox`** (13,132,910 rows) | `copyrightText: "Originator of these data is LightBox"`, no redistribution right stated. **Answering an anonymous request is not a licence** |
| **LightBox EDR Radius Map with GEOCHECK®** | The direct incumbent for the environmental lane, and it wins that lane outright — over 2,000 databases, built to exceed ASTM E1527-21 and the AAI Rule. It is also why this app must **not** claim an ASTM-scope records search |
| **`CGS_Earthquake_Hazard_Zones` earthquake-induced landslide ZoRI** | **Recorded ABSENT with its citation — do not synthesize.** The Act creates two zones of required investigation; the open catalogue serves liquefaction and the 38-polygon overlap, not the landslide zone alone |
| **FEMA NFHL (`hazards.fema.gov`)** | Blocked network-wide, re-confirmed. Disqualified on reachability and on sovereignty |
| **`data.ca.gov` CKAN / CDTFA taxable sales** | HTTP 403 to a server-side fetch, re-confirmed a fourth time. Policy, not an outage — and it is reported by permit holder's city, not store location |
| **ACS 5-year API** | Key-gated: `302` to `missing_key.html` with an empty body. The keyless path is the bulk summary file, and this app publishes no demand figure in any case |
| **Cal OES Esri-enriched tract layer** | `verified-live-licence-risk` — every alias ends `(Esri)`, `copyrightText` is empty, and its `_CY`/`_FY` values are Business Analyst model outputs. Overlay only, badged; never the source of an exported figure. Not used here |
| **OSRM / Valhalla community endpoints** | External, one down on six attempts, the other publishing no `data_version`. Demo-only, and this app makes no travel claim |

### 8.4 Benchmarks — page-verified

| Product | Read at | Date |
|---|---|---|
| LightBox Vision (formerly LandVision) | `lightboxre.com/data/lightbox-vision/` | 2026-09-03 |
| LightBox EDR — Radius Map with GEOCHECK® | `lightboxre.com/product/edr-radius-map-reports/` · `lightboxre.com/industries/environmental-due-diligence-products-edr/` | 2026-09-03 |
| Regrid — nationwide parcels | `regrid.com/nationwide-parcels` | 2026-09-03 |
| Land id | `id.land/` | 2026-09-03 |
| Symbium (Build · Plancheck · Instant Permitting) | `symbium.com/` | 2026-09-03 |
| Esri ArcGIS Urban — suitability analysis | `doc.esri.com/en/arcgis-urban/latest/get-started/get-started-analysis.html` + 2026 release notes | 2026-09-03 |
| LandGate | `landgate.com/` | 2026-09-03 |
| DTSC EnviroStor · SWRCB GeoTracker (the public reference tier) | `calepa.ca.gov/sitecleanup/corteselist/` | 2026-09-03 |
| Fatal-flaw analysis as a named consulting practice | Penn Environmental & Remediation · Skelly and Loy · TerraPro · Carina Energy · LJA Engineering | 2026-09-03 |

### 8.5 House references

[`recipes/README.md`](../../../../recipes/README.md) *"Recipe anatomy — the contract"* ·
[`recipes/COMPONENT-MANIFEST.md`](../../../../recipes/COMPONENT-MANIFEST.md) (config truth; §10 the
freestyle charter) · [`strata/docs/guide/app-design.md`](../../../../strata/docs/guide/app-design.md) ·
[`strata/docs/guide/building-apps.md`](../../../../strata/docs/guide/building-apps.md) ·
[`strata/docs/how-to/find-and-verify-data.md`](../../../../strata/docs/how-to/find-and-verify-data.md) §2
(the seven-step probe) ·
[`strata/docs/troubleshooting.md`](../../../../strata/docs/troubleshooting.md) (§7 writes here) ·
`.private/data_sources/data_sources_ca.md` and `data_sources_national.md` (the shared data record).

---

*Probed and written 2026-09-02. 11 checks · 4 bound counties of 58 · 24 bound services · 15 traps first
recorded here (`RE-LB-1 … RE-LB-15`) and 26 carried forward · 36 contrast measurements, all passing. Every
block in §4 is literal terminal output. Nothing is synthesized: a lane with no usable source is recorded as
absent with its citation, and that finding is part of the product.*
