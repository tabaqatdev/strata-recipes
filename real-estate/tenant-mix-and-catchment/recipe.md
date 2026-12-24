# Recipe — Tenant Mix & Catchment (Real Estate)

> **State: RESEARCHED — buildable.** §§1–8 complete; every endpoint in §3 is curl-verified and §4 carries
> the **literal terminal output**, probed 2026-09-03, with twenty-two traps numbered `TM-1 … TM-22`. See
> [`recipes/README.md`](../../../../recipes/README.md), *"Three states, and only one is buildable"*.
>
> **The four things a builder must not undo.** The centre band is built from **counted establishments
> against the published tenant-count bands (5–20 · 15–40 · 40–80 stores)**, never from gross leasable area,
> which is licensed and renders empty. A centre is a **derived cluster**, labelled derived on every screen,
> and the landlord's own centre and covenant list arrive as an **upload, never as a lookup**. The demand
> block shows a **published multiplier at the geography it is published at** and never a tract-level demand
> figure. And the peer-presence figure is printed as a **count over a named, inspectable peer set — the
> worked run in §4.7 gives "24 of 64" — never as a percentage.**
>
> **The protagonist is the missing tenant category, not the trade area.** The catchment is one stated,
> labelled input, drawn once and never compared against an alternative.
>
> **The finding this probe pass added, and it changed the design.** The bound register carries **8 of the
> 12 retail subsectors** and omits general merchandise, sporting goods, miscellaneous and nonstore
> retailers entirely (§4.4, TM-10). A category the register cannot see **cannot be a gap**, so the app
> prints its own 51-category vocabulary, the counted band is labelled a **proxy** built on non-anchor
> tenants, and the specialised-purpose exclusion is a **composition test** rather than an anchor test.

**Template: `chart-board`.** The search → geocode → buffer → what-is-inside silhouette is **barred in this
sector**: that loop *is* the catchment argument, and it belongs to the market-share product next door — a
demoted ring here beside a promoted ring there is the adjacent-card failure the template discipline exists
to prevent. **Signature loop:** brush a **category-presence band** → the map filters to
the peer centres carrying that category, the sibling charts cross-filter, and the **gap list** rescopes →
filters stack into a removable chip row. Widgets `map carto chart filter list data-actions`. Silhouette
family: **dashboard**, light, a right rail of brushable charts with a chip row and **no KPI strip at all**.
**The signature accent is a tall peer bar with no marker of our own on it — that bar is the gap.**

**Published brief** — verbatim from `strata-website/src/pages/categories.rs`,
`Category { slug: "real-estate" }`, read 2026-09-02:

> **Tenant Mix & Catchment** · مزيج المستأجرين والنطاق · Status: **Soon**
> EN: "Who the trade area is, what it lacks, and which tenant fills it"
> AR: "من هم سكان المنطقة التجارية، وما ينقصها، وأي مستأجر يسدّه."
> Standard: **Trade-area convention**

*The brief is quoted as published, in both languages. **The application ships English only** — ruled
by the allocation pass 2026-09-02 and binding: one language, LTR throughout, no language switcher, no
`I18nProvider` Arabic locale, no RTL mirroring and no bilingual field aliases, popup labels, legend labels,
KPI captions, chips, export headers or PDF strings. The §2 capability sweep carries the row *"i18n —
deliberately not used: English-only product decision"*; a sweep that omits the row reads as a gap, not as a
default. The Arabic name above is positioning quoted as published — it does not travel into design text, an app,
a field alias, a popup label or a presentation.*

---

## 1. Study — the business, the standards, and what the public record can and cannot answer

*Written 2026-09-03. The purpose sentence, the buyer, the unit of answer, the act and §1.1 are **ruled and
are not re-opened here**. What follows is the business research behind them: what this product is called in
the industry, the published standards and statutes the leasing decision is actually argued in, the
benchmarks as page-read on the date given, the data question settled here rather than deferred, and the
**four places where the evidence reshapes the ruled design**. Every claim carries the page it was read on.*

### 1.0 The question, the decision, the buyer, the act

**The one business question — RULED, unchanged.**

> Which retail category is **present in most centres like this one and absent from this one** — and what in
> the trade area supports it?

**The decision it drives.** Which category to lease the next vacant unit to. Not which brand — a brand is a
negotiation, and the brand shortlist is what every incumbent sells. The category is the decision that comes
before it, it is the one the asset plan is written in, and it is the one that survives the tenant walking
away.

**The buyer of record — INVESTOR / DEVELOPER, picked and not split.** A landlord or a centre asset manager:
an open-air neighbourhood or community centre owner, a regional REIT's leasing team, a family office holding
two or three strips. Not the occupier — there is no estate here to hold, cost or hand back, and no lease
event clock. Not the public buyer — no register is maintained and nothing is published as a duty. **An app
built for two of the three is built for neither.**

**The act it takes.** **Owner / landlord — lease.** It fills the next vacant unit.

**The acts it is forbidden to take.** It is **not the brand measuring itself against rivals**: it states no
market share, no share of wallet and no denominator of competitors, and it never compares one catchment
definition against another. It is **not the retailer choosing a site**: it ranks no sites, scores no
candidate locations and draws no scored suitability band. It is **not the lender or insurer**: it prices no
peril, scores no asset and issues no per-address determination. It is **not the publisher of record**: it
maintains no parcel, tenure or zoning register and orders nothing by the reader's available recourse. And it
is **not a forecast**: no sales, no footfall, no leakage, no surplus.

**The unit of answer.** A **named missing category, with its peer-presence count** — the categories carried
by most comparable centres and absent from this one, each printed as a **count over a named, inspectable
peer set** rather than as a percentage, with the peer set itself on screen.

**The verb nobody sells, and why it is free here.** Every incumbent answers *which brand*. The brand answer
needs a brand database, a visitation panel and a proprietary fit model, and all three are licensed. **The
category answer needs only a classified register and a defensible peer set**, both of which are open. That
is not a smaller product; it is the part of the decision the landlord actually owns, and it is the part that
can be defended to an investment committee without a vendor in the room.

### 1.0a What the industry calls this, and where the argument is in 2026

**The product has a settled industry name, and it is not "tenant mix".** It is **void analysis** — in the
UK, **gap analysis**. Placer.ai's own guide defines it as *"the strategic process of analyzing geographical
spaces to uncover gaps – or voids – in available goods and services"*, used to *"evaluate a property and its
surrounding trade area to identify the most suitable businesses to fill a vacancy"* (guide read 2026-09-03).
That is this app's question, word for word, and it means the market is not empty and the vocabulary is not
ours to invent. **Everything below is measured against that shelf.**

**The shape of every shipped void tool is the same, and it is a ranked brand list.** Placer.ai launched its
void tool in November 2021 and ranks prospective tenants by a **"Relative Fit Score"**, layering
*"demographic and psychographic data onto real-time foot traffic analytics"*, reporting demographic fit,
cannibalisation risk and average monthly visits. SiteSeer assigns every site a **Match Score** —
*"quantify how similar a site is to a retail chain's other sites"* — and a **Cotenant Score** measuring
*"how frequently an anchor tenant co-locates with specific types of businesses"*. MapZot.AI's **Void.AI**
*"uses AI to filter and match brands that are missing from a market based on brand demographic criteria,
patterns, co-tenancy, and impact on the nearest same brand store"*, over *"6500 retailers in 35+
categories"* and *"over one million store locations"*. Sites USA's REGIS Online **Void Analysis Report**
*"details which retailers do not exist in your target area"* across *"thirty five categories of retailers"*,
and ships broker contact details with it. (All four pages read 2026-09-03.)

**Three of the four are priced where a mid-market landlord can reach them, and one publishes the number.**
SiteSeer publishes **$199 per report**, **$355 per month** on an annual subscription for unlimited void
analysis. MapZot, Placer and Sites USA quote on request. **So the competitive claim cannot be price**, and
it cannot be "landlords have no tool" — they have four, and one of them publishes a price a
single-centre landlord can sign for without a procurement process.

**What the landlord actually runs, from the trade body's own account.** ICSC's own February 2026 account of
retail owners' technology stacks records what they run: **MRI** and **Yardi** for property management and
accounting, **Salesforce** to *"compile and visualise tenant sales and lease data"*, Oracle **JD Edwards**
for back office, **Datex Property Solutions** to visualise *"tenant health, rent collections, occupancy"*,
Mall Maverick for content, and camera and sentiment products at the edges. One operator runs *"around 100
products"* across a 63-million-square-foot portfolio; another manages 30-million-plus square feet on MRI and
Yardi. A leasing executive's stated advantage is that *"our leasing people can get information about current
or prospective tenants faster than [the tenants] can"* (ICSC article read 2026-09-03). **The pattern is
decisive: the landlord's own systems are lease and accounting systems.** Their mix intelligence comes from
**tenant sales reporting**, which exists only inside those systems, under those leases. It is not a market
data product and it is not obtainable.

**Outside the United States the argument is older and better instrumented, which is worth knowing before
claiming novelty.** CACI's **Retail Footprint** is a spatial-interaction model defining catchments for over
**70,000 retail locations** across the UK and Europe, sold as raw data, inside its own mapping software, or
as consultancy, and explicitly pitched at *"optimising tenant mix in line with consumer demand"*. Geolytix
ships **Retail Places** boundaries and the **MAPP** platform for catchment work (pages read 2026-09-03).
**The European market therefore already sells the exact thing this app names — as a licensed model.**

**And the academic spine is published, open and directly usable — which is the finding that changes this
product.** Ballantyne, Singleton, Dolega and Credit, *"A framework for delineating the scale, extent and
characteristics of American retail centre agglomerations"*, **Environment and Planning B: Urban Analytics
and City Science 49(3), 1112–1128, 2022** (doi:10.1177/23998083211040519), delineates **10,956 American
retail centres** from retail point data by superimposing a hexagonal **H3** grid over density-based
(HDBSCAN) clusters of retail points and pruning them with a network algorithm into *"self-contained,
mutually exclusive zones"*. The derived boundary set is published by the Geographic Data Service under a
**CC-BY 2.0** licence. **The method is citable, the parameters are published, and it is the answer to the
question this app cannot otherwise answer: what is a centre.** **Read this citation for exactly what it is:**
on 2026-09-03 the publisher's article page refused a server-side fetch with **HTTP 403** and the dataset
page **refused connection outright**, so the volume, issue, page range, centre count, licence and the quoted
method wording are taken from the bibliographic record and the indexed dataset description, **not from the
article or the dataset read in full**. What *was* read in full is the authors' public code repository, and
it names the inputs plainly: **SafeGraph Retail Places points, SafeGraph building-geometry polygons, OSM
retail land-use polygons**, SafeGraph weekly patterns and a routing API. **That input list is the reason the
boundary file is not bound here** — an open licence on a vendor-derived product does not make the product
un-derived — and it is why the method travels and the data does not.

**So the 2026 argument, stated plainly.** The incumbents rank brands from a licensed panel behind a
proprietary fit score. **Not one of the four void products read in this pass publishes the peer set its
recommendation was drawn against.** Placer's Relative Fit, SiteSeer's Match and Cotenant, Void.AI's
co-tenancy match are all scores whose denominators are inside the vendor. That is the gap, and it is the
same structural gap the built sibling in this product family exploits for a different question: **a vendor
whose asset is a closed model cannot publish the comparison set that produced its answer. We can, because
we sell nothing inside the model.**

### 1.0b The standards, statutes and obligations that decide the answer

*A real-estate application whose §1 cannot name the standard is a topic, not a product. Six apply here.
Five were page-read in this pass; the sixth is named and excluded.*

**1 · The classification standard — ICSC, read in full, and it carries the two columns this design turns
on.** The **ICSC U.S. Shopping Center Definition Standard** (icsc.com, read 2026-09-03) classifies every
American centre by concept, gross leasable area, acreage, anchor count, **anchor share of GLA**, **typical
number of tenants**, anchor type and **trade-area size**:

| Type | Typical GLA (sq ft) | Acres | Anchors | Anchor GLA | **Typical tenants** | Trade area |
|---|---|---|---|---|---|---|
| Super-Regional Mall | 800,000+ | 60–120 | 3+ | 50–70 % | N/A | 5–25 miles |
| Regional Mall | 400,000–800,000 | 40–100 | 2+ | 50–70 % | **40–80 stores** | 5–15 miles |
| Community Center *("Large Neighborhood Center")* | 125,000–400,000 | 10–40 | 2+ | 40–60 % | **15–40 stores** | 3–6 miles |
| Neighborhood Center | 30,000–125,000 | 3–5 | 1+ (supermarket) | 30–50 % | **5–20 stores** | 3 miles |
| Strip / Convenience | < 30,000 | < 3 | anchor-less or a small convenience-store anchor | N/A | N/A | < 1 mile |
| Power Center | 250,000–600,000 | 25–80 | 3+ | 70–90 % | N/A | 5–10 miles |
| Lifestyle | 150,000–500,000 | 10–40 | 0–2 | 0–50 % | N/A | 8–12 miles |
| Factory Outlet | 50,000–400,000 | 10–50 | N/A | N/A | N/A | 25–75 miles |
| Theme / Festival | 80,000–250,000 | 5–20 | unspecified | N/A | N/A | 25–75 miles |
| Airport Retail | 75,000–300,000 | N/A | no anchors | N/A | N/A | N/A |

**Two things in that table are load-bearing, and one of them rescues the whole design.**

- **The trade area is published, per centre type, as a range.** The catchment this app draws is therefore
  not a number a user picks blind: it is **defaulted from a published standard**, stated as a range, and
  named on screen. That is exactly what makes a single stated definition defensible without ever comparing
  definitions.
- **ICSC publishes a typical tenant COUNT for three of the ten types — and a count is countable from open
  data, where gross leasable area is not.** GLA per unit is a licensed product. **Establishment counts by
  industry code are not.** The peer band can therefore be built from what is open. This is the single most
  consequential finding in this study and §1.0g turns it into a design change.

ICSC prints its own caveat, and it goes on screen with the band: *"Criteria used in the definitions above
are intended to be only typical of general features, rather than covering all situations."* ICSC's research
staff have said the same in the trade press — *"the definitions are not set in stone. They are guidelines"*
— and that the classifications are revisited *"every decade or so"* (ICSC article, 31 March 2017, read
2026-09-03). **A band drawn from this standard is a published convention, not a measurement, and it is
labelled as one.**

**2 · The classification key — NAICS, and it carries a comparability trap with this app's name on it.**
Every open retail register in the United States keys on the **North American Industry Classification
System**, and it is the key this app groups categories by. The **2022 revision restructured the Retail Trade
sector (44–45) and eliminated the store / non-store retailer distinction**, reorganising the sector around
what is sold rather than how; the next revision lands in **2027**, with the comment period opened December
2024 and decisions due by March 2026 (Census and BLS references read 2026-09-03). **The design consequence
is exact:** the open California points-of-interest register is a snapshot dated **2020-05-06** and therefore
carries **2017-vintage NAICS**, while every published aggregate a reader might set beside it — the Economic
Census, BLS establishment counts, the vendor demand products — is now on **2022 NAICS**. Comparing a
category count across that boundary is comparing across a reorganised classification. **This app compares
rosters to rosters inside one register and one vintage**, which is the only comparison that is sound, and it
says so where the category name appears.

**3 · The delineation method — published, and cited as method rather than bound as data.** There is no
open register of shopping-centre footprints in California, so the unit of analysis has to be constructed.
The construction is not improvised: it follows the published American retail-centre framework named in
§1.0a — density-based clustering of retail points onto an **H3** hexagonal grid, network-pruned into
mutually exclusive zones. **The method is cited; the derived national boundary file is not bound**, for two
reasons stated in §1.0d. A "centre" in this application is therefore **a derived cluster of establishments
in a dated register — not a property, not a parcel, not a title and not an asset** — and every screen says
so.

**4 · The published demand multiplier — BLS Consumer Expenditure Surveys, and its geography is the
constraint.** The Consumer Expenditure Surveys are the only federal source covering the full range of
household expenditure alongside income and demographics, and they are the multiplier every commercial
demand product is built on. **They are published at national, region and division, state, and metropolitan
statistical area level. There are no county or tract estimates** — the MSA tables are the finest geography
below the state, and they carry roughly 50 items against about 200 in the full tables. The programme's own
guidance warns that relative standard errors rise as the cell shrinks, and that *"a small number of CUs
reporting an expenditure can cause the mean dollar estimate to be imprecise"* (BLS tables guide read
2026-09-03). **So the honest use of this source is as a published, labelled multiplier at the geography it
is published at, displayed as context beside a category — never allocated down to a tract and multiplied
into a local demand figure.**

**5 · The rule that decides whether the recommended category may be leased at all — California Business
and Professions Code § 16600, and the real-property exception.** Section 16600 provides that *"[e]very
contract by which anyone is restrained from engaging in a lawful profession, trade, or business of any kind
is to that extent void"* (leginfo.legislature.ca.gov, read 2026-09-03; amended by Stats. 2023, Ch. 828,
§ 1). **The statute's force here is its exception**: outside the employment context, restraints attached to
real-property leases — **exclusive-use** and **radius** clauses — are treated as a recognised exception and
are commonly enforced. *(The statutory text was read on the legislature's own site; the real-property
exception is stated on practitioner commentary read the same day, not on a case read in full, and nothing in
this application turns on a legal conclusion — see the boundary below.)* That is the legal architecture the
whole tenant-mix decision sits in. A landlord may not lease into a category an existing tenant
holds an exclusive over, and the neighbouring instrument, the **co-tenancy clause**, runs the other way:
it ties a tenant's rent and its right to stay to named anchors or a minimum occupancy, with occupancy
triggers *"often in the range of 60 to 80 percent"* of gross leasable area and remedies running from rent
abatement through go-dark rights to termination (retail-leasing analyses and ICSC conference papers read
2026-09-03). **Neither instrument is published anywhere.** Exclusives and co-tenancy triggers live in
executed leases. §1.0f turns that into the second number this app can produce and no benchmark can.

**6 · The statute that puts a clock and a price on the empty unit — San Francisco's Commercial Vacancy
Tax.** Approved as **Proposition D on 3 March 2020**, it taxes ground-floor, street-facing commercial space
in the city's named neighbourhood commercial and transit districts that is *"unoccupied, uninhabited, or
unused for more than 182 days"* in a calendar year, at **$250 per linear foot of frontage** in the first
year, **$500** in the second consecutive year and **$1,000** in the third and after. Every owner, lessee and
sublessee of taxable commercial space must file annually **even when exempt or occupied**; the tax year 2025
filing was due **2 March 2026** (San Francisco Treasurer & Tax Collector, read 2026-09-03). **This is the
only California instrument found in this pass that gives the vacant unit an escalating, dated cost** — and
it applies in San Francisco's listed districts and nowhere else in the state. It is carried as **named
statutory context, never as a computed liability**, because frontage in linear feet is not published and
inventing it would be the exact sin this study accuses the incumbents of. §1.0e states where it does and
does not apply.

**Named and excluded.** **RICS Red Book / IVS** applies by exclusion: this application states no opinion of
value — no rent, no yield, no capital value, no residual land value, no "achievable rent" a reader could
quote — and therefore triggers no valuation-conformance obligation. **We assemble the evidence; the valuer
signs it**, and where a leasing decision needs a number, this output is an input to that number and never a
substitute for it. **IFRS 16 / ASC 842** are named because lease accounting is where a signed lease lands,
and excluded because this application carries no lease term, no breakpoint and no percentage-rent
provision. **ICSC's *Dictionary of Shopping Center Terms*** is the vocabulary source and is not freely
readable in full; only the classification standard above is cited as read.

### 1.0c The benchmarks — page-verified 2026-09-03, and what each one cannot do

| Benchmark | What was actually read | What it cannot do |
|---|---|---|
| **Placer.ai — Void Analysis** | Launched November 2021. Defines void analysis as uncovering *"gaps – or voids – in available goods and services"*; ranks prospective tenants by a **Relative Fit Score**; inputs are demographics, psychographics, supply/demand, category performance, **co-tenancy patterns**, chain track records, cannibalisation risk; *"mobile location data to assess true trade areas"*; filterable by category, chain size and customer profile | The trade area, the fit score and the ranking all rest on a **licensed visitation panel**. Pricing is unpublished. **The peer or comparison set behind the score is not shown**, so the recommendation cannot be audited by the person defending it |
| **SiteSeer — Void Analysis** | *"The premier solution for tenant selection—helping brokers and developers fill shopping centers"*; goes beyond gap analysis to *"analyze the types of markets and neighborhoods prospective tenants prefer and the typical cotenants with which they co-locate"*; **Match Score** and **Cotenant Score**; search configured by radius, drive time or custom shape, category, square footage, store count, **shopping centre type** and region. **Published pricing: $199 per report; $355/month annual for unlimited** | Requires **square footage and centre type as inputs**, which is the licensed data a landlord has for its own asset and not for its peers. The two scores are proprietary and their comparison sets are not published |
| **MapZot.AI — Void.AI** | *"AI-Powered Retail Void Analysis to find Matching Tenants for your commercial space"*; matches *"brands that are missing from a market based on brand demographic criteria, patterns, co-tenancy, and impact on the nearest same brand store"*; **6,500 retailers in 35+ categories**, *"over one million store locations in real time"*, 450K+ brands for co-location patterns | A **licensed real-time store-location database** is the entire product. No pricing published. Output is a brand list, not a defensible category argument |
| **Sites USA — REGIS Online Void Analysis** | *"Void Analysis studies the retail landscape of a target area and identifies which retailers are missing in that area"*; over **900 retailers** in the merchant database against *"a database of over one million merchants"*; **35 categories**; ships **broker contact information** with the report | A brokerage-oriented merchant list. Coverage is the vendor's merchant database, and the report answers *which retailer*, never *how many comparable centres were checked* |
| **CoStar** | Positioned on **8.5 M+ commercial properties, 8 M+ tenant locations, 2 M+ true owners**; vacancy rates, achieved rents, anchor tenants, demographics for site selection, renewals and remodels; separate Lease Analysis (up to eight lease scenarios) and Rent Benchmark products | **The commercial spine of the industry and the licence boundary this whole category is built inside.** It is the source of centre rosters, GLA and rents — and it may never be shipped, mirrored, or derived from here |
| **The landlord's own stack — MRI · Yardi · Salesforce · Datex · JD Edwards** (ICSC, 18 February 2026) | The systems retail owners actually run: property management and accounting, tenant sales and lease data in CRM, **Datex** for *"tenant health, rent collections, occupancy"*. One owner runs *"around 100 products"* over 63 M sq ft | These hold the answer and cannot export it. **Tenant sales, percentage-rent breakpoints, exclusives and co-tenancy triggers exist only inside executed leases.** No market product contains them, and neither does this one |
| **CACI — Retail Footprint · Geolytix — Retail Places / MAPP** | CACI: a spatial-interaction model over **70,000+ UK and European retail locations**, giving each destination *"market size, catchment, retail mix, consumer profile and channel mix"*, explicitly sold for **optimising tenant mix**; licensable as raw data, in InSite, or as consultancy. Geolytix: published UK retail place boundaries and the MAPP catchment platform | **The European incumbents already sell this exact argument — as a licensed model.** Neither covers California; both prove the question is real and that the licensed answer exists where someone has paid for it |
| **Esri — Consumer Spending and Retail Demand by Industry** (June 2026) | Retail Demand by Industry *"updated in June 2026; the vintage is 2026"*, built on **BLS CEX and Diary Surveys**, keyed on **all 12 three-digit NAICS retail subsectors, Food Services & Drinking Places (722) and 30 four-digit industry groups**, reporting total expenditure, average per household and a **Spending Potential Index** where 100 is the national average. Its methodology paper states plainly: *"Caution must therefore be exercised when using Esri's Consumer Spending estimates as a measure of market size. As a guide, it is recommended that you treat the database as a budget allocation tool"* | **Demand only. No supply side, therefore no leakage or surplus.** And by the vendor's own instruction it is **not a measure of market size** — which is a far stronger reason not to compute a demand-against-supply number than "we do not have the data" |
| **The academic spine — Ballantyne, Singleton, Dolega & Credit (2022)**, *Environment and Planning B* 49(3), 1112–1128 | **10,956 American retail centres** delineated from retail point data: H3 hexagonal grid over density-based clusters, network-pruned into *"self-contained, mutually exclusive zones"*; boundary set published CC-BY 2.0 by the Geographic Data Service | **The method is the gift; the file is not bindable here** — it is derived from the same licensed vendor's places data, and its host **refused connection outright on probe** (§1.0d). Cite the method, build the clusters |
| **The tenant-mix literature — not a vendor** | The landlord's problem is an externality problem: anchors are subsidised to *"internalise the externalities"* they create, clustering of similar non-anchor stores raises centre-wide sales, and the landlord's optimum is the mix that maximises **centre-wide** turnover under percentage rent, not the highest rent per unit (Carter & Vandell and the tenant-mix optimisation literature, read 2026-09-03) | **Every formulation requires tenant sales.** That is why the optimisation is not attempted here, and why the honest product is a **roster comparison** rather than an optimisation |

**What the benchmark set proves, in one line.** Four shipped void products, two European licensed models and
one closed academic-grade boundary file all answer *which brand* from a licensed panel, and **not one of
them publishes the comparison set that produced the answer.**

### 1.0d THE DATA QUESTION — settled here, in §1, and not deferred

**Seven things this question appears to need are licensed, private or unpublished. Each is named and each is
excluded here, before any design depends on it.**

| What the question seems to need | Status | What that forbids |
|---|---|---|
| **The centre's own tenant roster, unit by unit** | **Licensed** (CoStar, LightBox, Reonomy) or private. There is no open register of who occupies which unit in a Californian centre | The demo roster is **synthetic**: seeded from the open register's own industry-code composition for that footprint, filtered to the footprint, **labelled generated on screen and in every export**, and never mixed into a measured figure. **A landlord's real roster arrives as an upload, never as a lookup** |
| **Gross leasable area, by centre and by unit** | **Licensed.** It is the input SiteSeer asks the user to supply and the field CoStar sells | **GLA renders empty with its citation.** The centre band is built from counted establishments instead — see §1.0g R1 |
| **Rents, lease comps, percentage-rent breakpoints** | **Licensed** or inside the landlord's own accounting system | No deal economics, no occupancy cost, no achievable-rent figure, no opinion of value |
| **Tenant sales, the number the mix literature actually optimises on** | **Only inside executed leases and the landlord's CRM**, per ICSC's own account of the stack | **No optimisation, no NOI claim, no sales uplift.** The product is a roster comparison and says so |
| **Exclusive-use clauses and co-tenancy triggers** | **Not published anywhere.** Executed lease documents | Cannot be read from the market. **Supplied by the landlord as an upload** — and that upload is where the second new number comes from (§1.0f) |
| **Footfall / observed visits** | **Licensed** (Placer.ai, Audiense, Unacast, SafeGraph/Advan, Foursquare). The only open California visit columns are the **19 April – 9 May 2020** lockdown window | **Never observed.** Quarantined behind an explicit badge and used for nothing — not for banding, not for weighting, not for a peer set |
| **Retail receipts by store location** | **Not obtainable.** California's only public retail-supply source reports by **permit holder's registered address, not store location**, consolidates multi-site sellers onto one permit, suppresses small cities, does not use NAICS, and its portal answered **HTTP 403 to a server-side fetch on four separate probe dates** | **No leakage, no surplus, no retail gap, no sales forecast.** And per §1.0c the incumbent's own replacement product is demand-only, so there is no incumbent number to be behind |
| **Small-area spending by category** | **Licensed as a model** — and the vendor's own June 2026 methodology paper instructs that it is a *budget allocation tool*, not a measure of market size. The open source behind it, BLS CE, **stops at MSA** | **No tract-level demand figure and no demand-against-supply arithmetic.** The multiplier is shown at the geography it is published at, labelled, as context beside a category |
| **Shopping-centre footprints** | **Not published for California.** The one open American set is derived from the licensed places vendor, and its host **refused connection outright** (`ECONNREFUSED 138.253.13.99:443`) when probed on 2026-09-03 | The centre is **constructed here** by the published clustering method, cited as method, and **labelled derived** on every screen |
| **Category presence per centre, by industry code** | **OPEN** — and this is the lane the whole product stands on | Nothing. The roster comparison is fully answerable from keyless open data |

**The register set is not a set, and that is a §1 finding rather than a probe detail.** The recorded
ownership of "the POI register set as a set" was answered by the data pass and answered in the negative:
`Retail` (82,905), `Restaurants` (85,109) and `Hospitality` (6,922) are **three disjoint industry cuts of a
single vendor extract dated 2020-05-06**, not three independent registers — the geometry, the brands, the
industry codes and the street addresses all carry that one date. `CA_GasStations` (9,617) is a **2018**
energy-commission layer from a different source and a different vintage, and `Big_Box_Grocery_Stores`
(1,014) carries four attributes with no industry code, no GLA, no banner and no opening date, pages at 1,000
rows, and names its city column inconsistently. **Three consequences, all of them §1's:**

1. **A roster read must bind all three cuts of the extract**, because a centre's roster contains
   restaurants and lodging as well as shops, and a tenant-mix read that binds only the retail cut is
   under-counting by construction.
2. **They are one observation, not three**, so nothing in this app may treat agreement between them as
   corroboration.
3. **The gas-station and big-box layers are a different vintage and a different source** and may enter only
   as a **labelled cross-check**, never merged into the roster. A roster assembled from mixed vintages is
   not one observation of one centre.

**The register is six years and four months old, and that is stated on the face of the app, not in a
footnote.** Every category presence in this application is *"present in a register observed on
2020-05-08"* — never a claim about who is trading today. A landlord will know their own centre's roster is
stale and will upload the truth; the peer set is what they cannot replace, and it is the peer set the
register is being used for.

**Does the solution survive the data question? Yes — and it survives precisely because the ruled re-scope
already moved it off the licensed lane.** The question *"which category is carried by most comparable
centres and not by this one"* needs three things: a **classified register of establishments**, a
**defensible peer band**, and a **stated catchment**. The register is open and keyless. The band comes from
a published standard and a countable quantity. The catchment default comes from the same standard. **None of
the three requires spend, footfall, sales, rents or GLA** — which is exactly why the question was re-scoped
onto the missing category rather than the trade area, and why it stands where a demand-arithmetic product
would not.

**Valuation is a §1 concern here too, and the answer is that this is not a valuation and not a rent.** The
honest answer to "which category should fill this unit" is **a named category with the evidence behind it**,
not a value and not an achievable rent. No capital value, no yield, no residual land value, no rent per
square foot, no NOI uplift. What leaves the app is evidence for the person who prices the deal and for the
valuer who signs the number, and the boundary is printed where the reader can see it, on screen and in every
export.

### 1.0e The honest scope, and the coverage that has to be stated

**The verified market is US-California, because that is where the property data is verifiable — not
necessarily where the buyer is.** Every lane this app reads has a keyless California source that has been
probed: the points-of-interest register and its industry codes, the census tract frame and the bulk
household estimates behind it, the incorporated-city frame. The buyer may sit anywhere; **the evidence sits
in California, and the app says so on its face.**

**"California" is not a coverage claim in this category — and this application's coverage question is a
per-layer one, because it binds no parcel frame.** Its geometry is points of interest, derived centre
clusters, census tracts and city boundaries, all published statewide. The coverage statement is therefore a
count printed beside the map, not a county list:

- **Points of interest: 82,905 retail + 85,109 restaurant + 6,922 hospitality**, one extract, dated
  **2020-05-06**, three disjoint industry cuts.
- **Cross-checks at a different vintage: 9,617 gas stations (2018) and 1,014 big-box grocery (four
  attributes, paged at 1,000).** Labelled, never merged.
- **Tracts: 9,107 statewide.** Any tract with no value renders **not covered**, never zero.
- **Derived centres: recomputed at build time from the register, never hard-coded**, with the count and the
  clustering parameters printed beside the map.
- **Jurisdictions: 483 incorporated cities.** Unincorporated county territory appears in no city layer.

**Why it binds no parcels, stated rather than skipped.** A five-county probe of the California parcel
patchwork returned **4,535,825 bindable parcels** — Los Angeles 2,432,860 (the only one publishing assessed
value and a Proposition 13 base year, and it publishes no owner name), San Diego 1,089,753 and Santa Clara
504,648 as geometric frames only, Sacramento 508,564 active behind an allow-list that drops all twelve
owner-identity fields, and **Orange County returning no attributes at all and not bindable**. **There is no
queryable statewide California parcel service**: the statewide layer carries one attribute, caps at 100 rows
and does not support query at all. **A centre in this application is a derived cluster, not a parcel**, so
none of that frame is required — and the price of that is stated: **this app cannot measure a centre's site
acreage or its footprint, and therefore cannot separate the ICSC types that are defined by acreage.**

**The demonstration geography is Los Angeles County**, chosen because it carries every centre band the
published standard names within one register and one jurisdiction frame. **The San Francisco vacancy statute
does not apply there**, and the app says so: the vacancy tax is carried as **named statutory context with
its districts and its rates**, and it is never applied to a demo centre, never rendered as a liability, and
never used to weight a recommendation.

**The peer band's own honest limit, stated here because it decides who this app is for.** The published
standard gives a typical tenant count for **three types only — neighbourhood, community and regional mall**.
The specialised-purpose types are defined by anchor character and acreage, not by tenant count, and a **power
centre is the trap**: three or more category-dominant anchors *"with only a few small tenants"* over
250,000–600,000 square feet reads, on a counted-tenant band alone, as a neighbourhood centre. So the peer
set is restricted to the three counted types, a below-band residual is labelled *"strip / convenience —
below the published bands"*, and **specialised-purpose centres are detected by an anchor industry-code test
and excluded from the peer set, with the exclusion named and counted on screen.** The residual risk — a
mis-banded centre inside the peer set — is stated, not hidden.

**What this is not.** Not a void analysis of the licensed kind: no brand recommendation, no fit score, no
cannibalisation estimate. Not a footfall product. Not a leakage, surplus or retail-gap calculator. Not a
sales forecast or an NOI model. Not a rent, a yield or an opinion of value. Not a tenant-mix optimisation,
because the quantity every published optimisation runs on is tenant sales and tenant sales are not
obtainable. Not a lease, title or tenure system of record. Not a legal determination on exclusives,
co-tenancy or vacancy liability — **§ 16600's real-property exception is named so the reader knows an
exclusive can block a recommendation, not so the app can rule on one.** Not a substitute for walking the
centre. **Every screen and every export says so, and every number carries its source and its vintage.**

**Identity and licence, as rules.** No owner name and no natural person's address enters any layer, popup,
table or export; bound fields pass an explicit allow-list and the recipe names what it dropped. The licensed
vendors are named as the incumbent and as an optional customer-supplied upload, never shipped, mirrored or
derived from — **answering an anonymous HTTP request is not a licence**, and a vendor-derived layer
republished inside a public agency's stack, or under an open licence by a research service, is still
vendor-derived. A landlord who already licenses a commercial extract pushes it **in** as their own roster
and their own peer set; **we never ship their data and they never lose it.**

**Language.** This application ships **English only**, left-to-right throughout: no language switcher, no
Arabic locale, no right-to-left mirroring, and no bilingual field aliases, popup labels, legend labels,
captions, chips, export headers or PDF strings. **Nothing in the business research above surfaced an
audience that needs a second language** — the standard, the classification system, the statute, the survey
and every benchmark page read in this pass are English, and the buyer is a landlord or asset manager
transacting in English. **Recorded as an out-of-scope finding, not a decision taken here:** if a deployment
market genuinely needs a second language, that is an allocation decision made elsewhere, not a §1 one.

### 1.0f The number that would be NEW

Two, and both come from the same structural advantage: **we have nothing inside the model to protect, so we
can publish the comparison set.**

**1 · The peer-presence count, printed as a count over a named and inspectable peer set.** For every
category absent from this centre, the app reports **how many comparable centres carry it, out of how many
were compared** — *"drinking places (NAICS 7224): carried by 71 of 88 comparable centres in this band and
this catchment; not carried here"* — with **the 88 on the map, clickable, and the band's edges and the
catchment definition printed beside them**. Every incumbent void product read in this pass returns a ranked
brand list behind a proprietary fit score, and **not one of them shows the set the score was computed
against**. That is not an oversight; it is structural, because the comparison set is built from the panel
they sell. **It is printed as a count, never as a percentage**, and it is a count of *centres carrying a
category*, which is a different object from a brand's share of a market and cannot be converted into one.
The value to the buyer is precise: it turns *"the model suggests a coffee shop"* into *"seventy-one of the
eighty-eight centres we are comparable to carry this and we do not — here they are."* That sentence
survives an investment committee. A fit score does not.

**2 · The count of recommended categories that this centre's own covenants make unleasable.** The
recommendation is only useful if the landlord may act on it, and under § 16600's real-property exception an
existing tenant's **exclusive-use clause** can void a category outright while a **co-tenancy clause** can
make it urgent. Those clauses exist only in executed leases, which is exactly why **no benchmark can read
them and every benchmark ignores them**. This app takes them as a landlord-supplied list, marks each
affected category **blocked by exclusive**, strikes it from the gap list, and reports **how many of the
otherwise-supported categories were removed and by which covenant**. No licensed data is required, nothing
leaves the perimeter, and the resulting list is the first one a leasing agent can actually work. **The
number nobody publishes is how much of the market's advice is already unavailable to you.**

**A third reading was available and is deliberately declined.** The catchment band and the tenant-count band
are both assumptions, and it would be technically straightforward to report how far either must move before
the gap list changes. **That is a sensitivity-of-ranking device and it is owned by a built sibling in this
product family**, described in §1.1. It is not taken here in any skin. The bands are instead **defaulted
from the published standard, printed with the standard's own range and its own caveat, and stated once** —
which is the honest handling and stays clear of the two devices this application is barred from.

### 1.0g Four reshapes this study makes to the ruled design

*The purpose sentence, the buyer, the unit of answer, the act and the collision rulings stand. These four
change what the build must do or say, and each replaces something the provisional design assumed.*

**R1 · The centre band is built from COUNTED TENANTS, not from gross leasable area — and the size histogram
changes with it.** The provisional design called for a centre-size histogram on the published GLA bands.
**GLA is licensed and renders empty**, so that histogram cannot be built and must not be faked. The
published standard, read in full in this pass, supplies the replacement in its own table: **5–20 stores for
a neighbourhood centre, 15–40 for a community centre, 40–80 for a regional mall.** Establishment counts by
industry code are open. So the histogram is **counted establishments per derived centre against the
published tenant-count band edges**, labelled a **proxy band**, carrying the standard's own caveat that its
criteria are *"only typical of general features"*, with the specialised-purpose types excluded by an anchor
test and the exclusion counted on screen. **This is the change that makes the peer set buildable without
licensed data**, and it is a §1 decision because it determines what the app can claim, not merely how it
draws.

**R2 · The centre is a DERIVED CLUSTER, and the app must say so everywhere.** No open California source
publishes shopping-centre footprints, and the one open American set is vendor-derived and its host refused
connection on probe. The footprint is therefore constructed by the published clustering framework, **cited
as method**, with its parameters printed beside the map and recomputed at build time. Two consequences the
build must carry: **a centre is not a property** — no parcel, no title, no asset, no owner — and **the
landlord's own centre is an upload, not a lookup**, because the derived cluster will not match their site
plan and pretending otherwise is the defect.

**R3 · The demand context is a PUBLISHED MULTIPLIER AT ITS OWN GEOGRAPHY, never a local demand number.**
The provisional design left the demographic device open. It is now closed by two page-read facts: the
federal expenditure survey publishes **no county or tract estimates**, and the licensed product built on it
tells its own users it is a **budget allocation tool and not a measure of market size**. So the trade-area
demographic panel shows **household counts and income distribution for the stated catchment, areally
apportioned**, beside a **labelled expenditure share at the geography the survey publishes it at**. It never
multiplies one by the other, never produces a category demand figure, and never lands a national or
metropolitan average on a tract. **Quoting the vendor's own caution is a stronger scope note than
apologising for a missing feature.**

**R4 · The register's age and its shape are first-class content, not a footnote.** The whole extract — not
merely its quarantined visit columns — is dated **2020-05-06**, and the three industry cuts are one
observation, not three. So: **the date is printed wherever a category count appears**, all three cuts are
bound because a roster is not only shops, the two differently-vintaged layers enter only as labelled
cross-checks, and the quarantined lockdown-window visit columns are shown as **quarantined and used for
nothing** rather than silently dropped. A reader who cannot see the quarantine has to take it on trust; a
reader who can see it has been told something true about the state of open retail data in California.

### 1.1 Sibling collisions — RULED 2026-09-02, confirmed 2026-09-03, and written out in full

*Standalone. This section names every neighbouring product this application could be confused with, the
device each one owns, and what that ownership forbids here. **Nothing below refers the reader to another
file**, because a finished recipe cannot: everything a builder must respect is stated here, in words.*

**The ruling this application lives under: SURVIVES, RE-SCOPED.** Three applications in this library were
arguing about the trade area, which is two too many, and this one had the weakest prior claim to it. **It
survives by ceasing to be a catchment application.** The protagonist is the **missing category**; the
catchment is a **labelled input**, drawn once, stated once, and never compared against an alternative. The
business research in §1 confirms the re-scope rather than merely inheriting it: the industry's own name for
this product is **void analysis**, four shipped void products were page-read, and every one of them answers
*which brand fills the unit* rather than *where the trade area is* — so the trade area was never the
argument in this market. It is an input there too.

**The two options that lost, named so they are not re-argued.** *Confirm the ring as the protagonist and
keep the search-geocode-buffer template* — rejected, because a demoted ring in one application and a
promoted ring in the adjacent one is precisely the look-alike failure the template discipline exists to
prevent, and because the same ground has been measured to return **113, 323 or 433 competitors** depending
only on which register is counted, a 3.8-fold swing before any analysis runs. *Drop this application and
let the catchment product carry the whole cluster* — rejected, because that product's apparatus is a
**fraction**, a fraction cannot emit a category name, and a real landlord question would then go unanswered
by the suite.

---

#### The built application in this product family, and the nine devices reserved to it

**A sibling application in this category is built, live and shipping.** It answers a different question for
a different buyer — *of these candidate sites, which leads, and how far would our own assumptions have to
move before a different one won* — and it owns **nine devices. None may be reused here, in any skin, at any
scale, on any page:**

1. **The five-weight assumption rail that renormalises to 100** — a left-hand column of criterion weights
   where moving one silently rebalances the others so the set always sums to 100, and the whole application
   re-reads from it.
2. **The decomposed slate** — a ranked column of candidates where each row's score bar is broken into its
   weighted criterion contributions, read left to right inside the bar.
3. **The flip margin and its `ROBUST` / `FRAGILE` verdict** — between each adjacent pair of ranks, the
   smallest single change in one assumption that would reverse that pair, printed as a chip with a
   two-state verdict against a stated fragility threshold.
4. **The site dossier with its nine-bucket household-income distribution** — a per-candidate page carrying
   an income histogram in nine published buckets, a competitor table by industry code, an evidence list with
   per-source vintages and a statute context note.
5. **The open · expand · close estate page** — the same scoring run over the customer's existing sites, with
   the three verbs as tabs, each carrying its own saved map state.
6. **The printable committee packet** — a modal, dark-on-white document generated from live application
   state, carrying the ranked table, each pair's flip margin, the fragility rule in words, the selected
   candidate's evidence and the scope disclaimer.
7. **Deep-linkable weights** — the weight set, the category and the trade-area band travelling in the URL so
   a generated packet is reproducible from its link.
8. **The incorporated-city versus unincorporated-county jurisdiction read** — resolving a point to a named
   city or, failing that, to *"unincorporated — county jurisdiction"*, never to a blank.
9. **The presentation of areal apportionment as a dossier finding** — the tract split shown as a decision
   input with the whole-tract alternative named beside it as the error it is.

**Concretely, this application must not:** lead with a rail of weights · rank centres, sites or categories
by a weighted composite score · print a sensitivity or flip margin between two ranked things · generate a
committee-style decision packet as its centrepiece · run a three-verb estate page · make a nine-bucket
income histogram its demographic device · or resolve a point to a named jurisdiction as a device. An export
is fine; **an export shaped as that packet is not.**

**One clarification the builder will need, because two rules appear to conflict.** **Areal apportionment of
tract figures across a catchment is mandatory here** — it is a correctness rule in this category, and
counting whole tracts has been measured to overstate demand by **+35.1 %** at one site, where 34 tracts
contribute and 17 of them only partially. What is reserved to the built sibling is the **dossier
presentation** of that split as a per-candidate finding. **Do the arithmetic; do not borrow the page.** The
apportionment note in this application is one line beside the demographic panel, not a device.

#### The catchment and market-share application next door

**It owns the denominator, and the denominator is barred here.** That application's navigation is a **live
share fraction**, with **six competing catchment definitions as chips above it** and **the spread of every
other defensible reading as a band beneath**, where clicking a tick on that band makes the whole application
adopt that definition. Its unit of answer is a **percentage**; its buyer is a **brand measuring itself
against rivals**.

**Barred here, explicitly:** the denominator bench · the six catchment tabs · the spread band · the live
share fraction as navigation · the ring as protagonist · any comparison of one catchment definition against
another, anywhere, on any page.

**This application states ONE catchment definition, draws it once, labels it on screen and in every export,
and never compares definitions.** If it is a straight-line buffer it says **"straight-line buffer"** in
those words; the default comes from the published centre-type trade area, printed with the standard's own
range; any drive-time claim names its routing engine and where that engine runs, and every travel number
says **"car assumed"**.

**And the boundary that keeps the two apart under pressure.** This application does print a fraction-shaped
quantity — *carried by 71 of 88 comparable centres* — so the difference has to be stated precisely rather
than assumed. **It is a count of centres over a named, inspectable peer set, not a share of a market.** Its
numerator is *centres carrying a category*, not *our stores*; its denominator is *comparable centres*, not
*all competitors*; its subject is a **category**, not a **brand**. **It is printed as "71 of 88", never as a
percentage**, it is a label on a bar rather than the navigation, and there is no bench of alternative
denominators anywhere near it. **A fraction cannot name a missing tenant; a roster comparison cannot state a
market share.** Neither application can produce the other's number, and neither may borrow the other's
furniture.

#### The act that separates this application from that built sibling

**A retailer choosing a site; a landlord choosing a tenant.** The built application scores **places**; this
one names a **category**. They read the same points-of-interest register and the same tract frame, and the
data being identical is exactly why the **act** has to do the separating — *buy and build* against *lease*.

**So, beyond the nine devices above, this application also may not:** rank sites or centres · compute any
weighted composite score over candidates · draw a **scored trade-area band** of any kind · make the
**nine-bucket income distribution** its demographic device · or print a flip margin **in any skin**,
including as a catchment-band or peer-band sensitivity reading — which is precisely the reading §1.0f
declines.

**What it does instead:** it never ranks the centre against other centres, it never scores the vacant unit,
and its output is an **unordered list of absent categories each carrying its own peer count**, not an
ordered argument for a winner.

#### The financial-services applications, eleven of them built, driven and live

**They read the same ground as an exposure against a book someone else occupies.** Their act is *price,
provision and disclose*; this application's act is *lease*. Four devices are theirs:

- **The per-address peril sheet** — one pin, one address, a grid of synchronised single-peril panes each
  carrying its own class, its own vintage and its own dashed line to the nearest differing boundary,
  assembled into a statutory-style disclosure sheet, with the panes deliberately never averaged into one
  grade.
- **The per-asset exposure score** — every asset scored across perils on each peril's own published
  severity rungs, with a stepper that re-scores the portfolio in place, a band-change counter naming the
  movers, and a per-asset decomposition saying which peril, which layer and which vintage produced the band.
- **The scenario-pathway comparison** — two synchronised panes stepping a horizon with a divergence readout.
- **The limit ledger** — buckets ranked by utilisation of a board-approved line, breaches pinned to the top,
  with the denominator on screen at all times.

**This application computes no peril score, prints no return-period stepper, assembles no per-address
hazard sheet, ranks nothing by limit utilisation, and issues no determination about any address.** It does
not carry a hazard lane at all: a centre's flood or fire exposure is not an input to which category should
fill its vacant unit, and importing one would be borrowing a shipped application's whole subject to decorate
this one.

#### The local-government applications

**Their act is to inform and let the reader act on the record.** Two things of theirs are near this
application and both are barred.

- **The recourse ladder** — rungs ordered by the reader's own available action, each with a live count, a
  clock, a reachability bar and the governing statute printed beside the rule that assigned each item,
  including an empty rung that renders its own cause as content. **This application orders nothing by the
  reader's available action and prints no statute beside an item as a device.**
- **The published registers** — the normalised parcel and tenure register, the land-use classification
  atlas, the permit record as published, and the public estate inventory. **This application maintains no
  register, publishes nothing as a duty, and binds no parcel frame at all.**

**The distinction the builder must hold, because §1 names two statutes.** Naming a rule in a scope note is
not the recourse ladder. This application names the restraint-of-trade section and its real-property
exception so a reader understands that an existing tenant's exclusive can void a recommendation, and it
names the commercial vacancy tax so a reader understands that in certain named districts an empty unit
accrues an escalating, dated cost. **Both are stated once, as context, in prose.** Neither is a rung,
neither carries a clock or a reachability bar, and neither orders anything.

#### The environment application

**It owns the from-class × to-class land-use transition matrix** — a grid of origin classes against
destination classes over successive official survey vintages, where clicking a cell narrows the map, the
table and the balance to exactly those acres, with a comparability ribbon greying the cycles where the
classification scheme changed. **This application draws no transition matrix and uses no matrix grid as
navigation** — including the tempting form of it, a from-category × to-category grid of how centre rosters
changed between register vintages. There is only one register vintage here, and even if there were two, the
device is not available.

#### The siblings still to be built in this category

Named so that the first one built does not find its ground already taken.

| Sibling | The device that is theirs | What that forbids here |
|---|---|---|
| **The land screening application** | A drawn site footprint, every constraint layer queried against it, and findings accumulating in a **tray that survives navigation**, each with a **clearability state** — present, clearable, fatal, or unknowable from the public record — assembled into a screening memo | **No sketch-driven constraint tray, no clearability verdict states, and no screening memo.** This application's list is categories absent from a peer comparison, not constraints against a drawn shape |
| **The assessment application** | A **draggable divider** over the same parcels with assessed value on one side and base year on the other, one shared legend and class-break set, and a **divergence readout** naming the share of parcels whose two ranks disagree | **No swipe or compare divider, no divergence readout, and no assessed value anywhere.** This application prints no value of any kind |
| **The estate register application** | A dominant **horizon bar** that re-scopes an estate to what reaches a lease or tenure event by a chosen date, with the map repainting by tenure and an event series in a linked chart | **No horizon bar, no tenure dimension, no lease-event clock and no time player.** This application has one register vintage and no forward horizon |
| **The development pipeline application** | Header selectors driving a **full-width KPI strip in big numerals**, stage gauges, and a slippage list ordered by median lag, on a dark wall-mode surface | **No KPI strip at all** — this application's silhouette is a light board of brushable charts with a chip row and deliberately no headline numerals — **no stage gauges, no lag ordering, and no dark wall surface** |
| **The dropped parcel-and-demographics application** | Dropped, and its ground handed back to local government | **Do not absorb its parcel-level record read.** This is a centre-level leasing read, and it binds no parcels |

---

#### The barred list, in one place

**Do not reuse, in any skin, at any grain:** the five-weight assumption rail that renormalises to 100 · the
decomposed slate · the flip margin and its robust/fragile verdict · the site dossier and its nine-bucket
income distribution · the scored trade-area band · the open·expand·close estate page · the printable
committee packet · deep-linkable weights · the incorporated-versus-unincorporated jurisdiction read · the
denominator bench, the six catchment tabs and the spread band · the live share fraction as navigation · the
ring as protagonist and the search → geocode → buffer → what-is-inside loop · the per-address peril sheet ·
the per-asset exposure score · the scenario-pathway comparison · the limit ledger · the recourse ladder with
its per-rung clock and its statute beside the item · the from-class × to-class land-use transition matrix ·
the sketch-driven constraint tray with clearability states · the compare-swipe divider and its divergence
readout · the horizon bar and its tenure event clock · the full-width KPI strip.

**And the four quantities this application never computes:** **no market-share fraction of any kind** · **no
leakage or surplus** · **no observed footfall** · **no sales, rent, yield or opinion of value.**

## 2. UI design spec

**Template: `chart-board`** — reallocated to this solution and **binding**. There is no serialized file for
this silhouette in `strata/templates/`, so **the skeleton is written out in full below and a builder never
needs to look the id up.** Silhouette family: **dashboard**. Complexity tier: **interactive** — one
signature loop is the app.

> **The archetype, inlined so nothing has to be fetched.** Charts are the protagonist: a **right rail of
> two to four brushable charts**, with the map demoted to a stage rather than a subject. Brushing a class
> in any chart cross-filters the map and every sibling chart; the stacked filters appear as a **removable
> chip row**; the feel is analytics software rather than a map viewer. The archetype's canonical wiring is
> chart `categorySelect` → `filter` on the map and the sibling charts, map `extentChange` → charts
> recompute, and `filterChange` → the chip row. Widgets: `map carto chart filter list data-actions`.
> **This design takes the whole shape and departs from exactly one canonical wire** — the
> `extentChange` → recompute leg — for the reason given in §2.6, and there is **no KPI strip anywhere**,
> which is what separates this light board from the two other dashboards in this product family.

### 2.0 The one sentence, and the loop that is the app

> Which retail category is present in most centres like this one and absent from this one — and what in
> the trade area supports it?

**The signature loop, in five steps.** Click a centre on the map to make it the subject · the app draws
**one labelled catchment** and resolves the **peer set** — comparable centres in the same published
tenant-count band inside that catchment · the right rail's **category-presence bars** paint, each bar as
long as the number of peers carrying that category, with a marker where the subject carries it too ·
**brush a presence band** and the map filters to the peer centres carrying those categories, the sibling
charts cross-filter and the **gap list** rescopes · every filter stacks into a **removable chip row**.

**The signature accent, and it is one shape:** a **tall peer bar with no marker of our own on it**. That
bar is the gap, and it is the only thing on screen allowed to look like an answer.

**The unit of answer.** A **named missing category with its peer-presence count**, printed as a **count
over a named, inspectable peer set** — *"Cosmetics, Beauty Supplies and Perfume Stores (NAICS 446120):
carried by 24 of 64 comparable centres; not carried here"* — with the 64 on the map, clickable, and the
band edges and the catchment definition printed beside them. **Never as a percentage.**

**What the loop never does.** It never ranks the subject against the peers, never scores the vacant unit,
never states a share of any market, and never offers a second catchment definition to compare the first
against.

### 2.1 The layout skeleton, written out

```
┌──────────────────────────────────────────────────────────────────────────────────────────────┐
│ HEADER  Tenant Mix & Catchment    [subject: Paramount 90723 ▾]  [band: community 15–40]       │
│                                   [catchment: 6.0 mi straight-line buffer]  [theme] [Print]  │
├──────────────────────────────────────────────────────────────────────────────────────────────┤
│ NOTICE BAR  A roster comparison against a named peer set. Not a valuation, not a rent, not a  │
│             forecast, not a determination. Establishment register observed 2020-05-06.        │
│             A centre here is a DERIVED CLUSTER of establishments, not a property.             │
├───────────────────────────┬───────────────────────────────┬──────────────────────────────────┤
│ THE GAP LIST              │                               │  THE CHART RAIL                  │
│ panel/left  400px         │      THE MAP (the stage)      │  panel/right  420px              │
│                           │      section mode:"fixed"     │                                  │
│ ABSENT FROM THIS CENTRE   │                               │  A · CATEGORY PRESENCE           │
│ ┌───────────────────────┐ │ ┌ map chrome cluster, top-r ┐ │    across the peer set           │
│ │ 446120 Cosmetics,     │ │ │ zoom+ zoom− fit layers    │ │  ┌────────────────────────────┐  │
│ │  Beauty & Perfume     │ │ │ basemap legend            │ │  │Gas w/ conv  ████████ 41    │  │
│ │  carried by 24 of 64  │ │ └───────────────────────────┘ │  │Cosmetics    █████ 24       │  │
│ ├───────────────────────┤ │                               │  │Women's cloth████ 22        │  │
│ │ 443142 Electronics    │ │    ╭ ─ ─ ─ ─ ─ ─ ─ ─ ─ ╮      │  │Electronics  ████ 22        │  │
│ │  carried by 22 of 64  │ │   ╱  catchment  6.0 mi   ╲    │  │Full-svc rest███████ 63  ◆  │  │
│ ├───────────────────────┤ │  │ dashed = a stated       │   │  │Supermarkets █████ 38    ◆  │  │
│ │ 448120 Women's cloth. │ │  │ convention, not a       │   │  │Hardware     ███ 19      ◆  │  │
│ │  carried by 22 of 64  │ │  │ measured boundary       │   │  └────────────────────────────┘  │
│ ├───────────────────────┤ │  │     ○ ○   ◎  ○          │   │   ◆ = carried here.              │
│ │ 447110 Gasoline w/    │ │   ╲  ○   ○  ○   ○      ╱     │   │   A TALL BAR WITH NO ◆           │
│ │  convenience  41 / 64 │ │    ╰ ─ ○ ─ ─ ─ ─ ─ ─ ╯       │   │   IS THE GAP.                    │
│ │  ⓘ not an inline unit │ │     ◎ subject (unfilled ring, │  │                                  │
│ └───────────────────────┘ │       the thing being         │  │  B · CENTRES BY COUNTED          │
│  15 absent · 10 present   │       measured)               │  │    TENANTS   (carto)             │
│                           │     ○ peer centre             │  │  ┌────────────────────────────┐  │
│ ALREADY HERE              │     · other centre (context)  │  │  │ ▁▃█▆▄▃▂▁▁                  │  │
│ ┌───────────────────────┐ │                               │  │  │ ├5–20┤                     │  │
│ │ 722511 Full-service   │ │                               │  │  │    ├15–40┤                 │  │
│ │  restaurants 13 units │ ├───────────────────────────────┤  │  │          ├40–80┤           │  │
│ │  peers carrying 63/64 │ │ CHIP ROW  [presence ≥20 ×]    │  │  │ published bands overlap    │  │
│ ├───────────────────────┤ │  [subsector: Food services ×] │  │  └────────────────────────────┘  │
│ │ 445110 Supermarkets   │ │  [Clear all]                  │  │                                  │
│ │  1 unit · peers 38/64 │ │                               │  │  C · PEER ROSTER MIX             │
│ └───────────────────────┘ │                               │  │    by NAICS subsector            │
│                           │                               │  │  ┌────────────────────────────┐  │
│ ┌ COVENANTS ───────────┐  │                               │  │  │722 ██████████ 56.8%        │  │
│ │ No covenant list      │  │                               │  │  │445 ██  8.5%                │  │
│ │ loaded. 0 of 15       │  │                               │  │  │441 ██  7.0%                │  │
│ │ categories removed.   │  │                               │  │  └────────────────────────────┘  │
│ │ [Load a covenant CSV] │  │                               │  │                                  │
│ └───────────────────────┘  │                               │  │ ┌ DEMAND CONTEXT ─────────────┐ │
│                           │                               │  │ │ 300,541 households in the    │ │
│ ┌ WHAT THE REGISTER     │  │                               │  │ │ catchment, areally           │ │
│ │   CANNOT SEE ────────┐│  │                               │  │ │ apportioned across 269       │ │
│ │ 8 of 12 retail sub-  ││  │                               │  │ │ tracts (68 partial).         │ │
│ │ sectors. NAICS 451,  ││  │                               │  │ │ Whole-tract counting gives   │ │
│ │ 452, 453, 454 are    ││  │                               │  │ │ 346,905, +15.4 %.            │ │
│ │ NOT in the register  ││  │                               │  │ │ ── published multiplier ──   │ │
│ │ — no department      ││  │                               │  │ │ US West region, 2024, per    │ │
│ │ stores, no warehouse ││  │                               │  │ │ consumer unit:               │ │
│ │ clubs, no sporting   ││  │                               │  │ │ food at home       $7,112    │ │
│ │ goods, no pet or     ││  │                               │  │ │ food away from home $4,634   │ │
│ │ office supply. They  ││  │                               │  │ │ apparel & services  $2,137   │ │
│ │ cannot be gaps.      ││  │                               │  │ │ personal care       $1,184   │ │
│ └──────────────────────┘│  │                               │  │ │ NOT multiplied by the        │ │
│                           │                               │  │ │ household count.             │ │
│                           │                               │  │ └──────────────────────────────┘ │
├───────────────────────────┴───────────────────────────────┴──────────────────────────────────┤
│ FOOTER  Peer set 64 comparable centres · band 15–40 counted establishments (ICSC community    │
│         centre) · clustering DBSCAN eps 150 m, min_samples 5, EPSG:3310 · GLA and rents: no    │
│         open source, rendered empty · 21 visit columns quarantined, never requested            │
└──────────────────────────────────────────────────────────────────────────────────────────────┘
```

**Responsive.** `responsive.small` collapses the outer `row` to a `column` in the order **chart rail →
gap list → map**. The chart rail carries the signature accent, so it is the region that must never fall
off a phone; the map is a stage and degrades gracefully.

**Panel sizing.** Both rails are `panel` nodes and therefore resizable by default. The gap list opens at
400 px (`minWidth` 320 — the width at which a category name, its NAICS code and its `n of N` still fit on
two lines — `maxWidth` 620); the chart rail opens at 420 px (`minWidth` 340 — below this a presence bar is
too short to read a marker on — `maxWidth` 640). **Nothing is `resizable:false`**, so no lock needs a
reason.

### 2.2 The AppLayout sketch

Authored as a **TypeScript object**, not a JSON file: `chart.props.onQueryData` and the covenant upload's
handler are functions, and §5 explains why the loop cannot be expressed in pure JSON today. Widget types
are registry keys only, with **one** bespoke widget declared under the freestyle charter
(`recipes/COMPONENT-MANIFEST.md` §10.2; the block is §2.10).

```ts
const app: AppLayout = {
  version: "1",
  theme: THEME,                                   // §2.4
  splash: {
    title: "Tenant Mix & Catchment",
    body:
      "Pick a centre on the map. The app draws one labelled catchment, resolves the comparable centres " +
      "inside it, and reports which retail categories those peers carry and this centre does not. " +
      "A centre here is a derived cluster of establishments in a register observed on 2020-05-06 — not " +
      "a property, not a parcel and not an asset. This is a roster comparison: it states no rent, no " +
      "yield and no opinion of value, observes no footfall, and forecasts no sales.",
    dismissible: true, once: true,
  },
  pages: [{
    id: "board", type: "fixed",
    header: { kind: "row", gap: 12, children: [
      { kind: "widget", widget: { id: "ttl",   type: "text",
          props: { content: "Tenant Mix & Catchment", as: "h3" } } },
      { kind: "widget", widget: { id: "subj",  type: "menu",
          props: { items: EXAMPLE_CENTRES } } },       // demo picker; the map click is the real gesture
      { kind: "widget", widget: { id: "band",  type: "text",
          props: { content: "band —", as: "p" } } },
      { kind: "widget", widget: { id: "catch", type: "text",
          props: { content: "catchment —", as: "p" } } },
      { kind: "widget", widget: { id: "thm",   type: "theme-switch",
          props: { initial: "light" } } },             // matches THEME.mode
      { kind: "widget", widget: { id: "prt",   type: "print",
          props: { mapId: "map", stamp: SCOPE_STAMP } } },
    ]},
    root: { kind: "row", gap: 0, responsive: { small: { kind: "column" } }, children: [

      // ── THE GAP LIST ────────────────────────────────────────────────────────────────
      { kind: "panel", dock: "left", title: "Categories", width: 400, minWidth: 320, maxWidth: 620,
        children: [
          { kind: "widget", widget: { id: "gaps", type: "table",
              props: { columns: GAP_COLUMNS, oidField: "naics_code",
                       fieldAliases: GAP_ALIASES, viewportHeight: 360 },
              dataSource: { fromWidget: "mix-run", where: "present_here = 0" } } },
          { kind: "widget", widget: { id: "roster", type: "list",
              props: { items: [], renderItem: renderRosterRow, columns: 1 },
              dataSource: { fromWidget: "mix-run", where: "present_here = 1" } } },
          { kind: "card", title: "Covenants", children: [
            { kind: "widget", widget: { id: "cov-note", type: "text",
                props: { content: "No covenant list loaded. 0 of 15 categories removed.", as: "p" } } },
            { kind: "widget", widget: { id: "cov-load", type: "button",
                props: { label: "Load a covenant CSV", variant: "ghost", onClick: loadCovenantCsv } } },
          ]},
          { kind: "card", title: "What the register cannot see", children: [
            { kind: "widget", widget: { id: "vocab", type: "text",
                props: { content: VOCABULARY_STATEMENT, as: "p" } } },
          ]},
        ]},

      // ── THE MAP ─────────────────────────────────────────────────────────────────────
      { kind: "section", mode: "fixed", style: { flex: "1 1 auto", minWidth: 0 }, children: [
        { kind: "widget", widget: { id: "map", type: "map",
            props: { config: { $ref: "layers.json" },
                     // the standard map controls: the fixed cluster top-right (zoom · home | layers ·
                     // basemap · legend · full screen), one resizable drawer, no tools
                     mapControls: { basemap: { theme: { follow: true, light: "vt-gray", dark: "vt-gray-dark" } },
                                    scale: true } } } },
        { kind: "widget", widget: { id: "acts", type: "data-actions", props: {} } },
      ]},

      // ── THE CHART RAIL ──────────────────────────────────────────────────────────────
      { kind: "panel", dock: "right", title: "Charts", width: 420, minWidth: 340, maxWidth: 640,
        children: [
          { kind: "widget", widget: { id: "presence", type: "chart",
              props: { charts: [PRESENCE_BARS], onQueryData: queryPresence },
              dataSource: { fromWidget: "mix-run" } } },
          { kind: "widget", widget: { id: "bands", type: "carto",
              props: { widgets: [
                { id: "band-cat",  kind: "category",  layerId: "centres", field: "band",
                  operation: "count", title: "Centres by published band" },
                { id: "band-hist", kind: "histogram", layerId: "centres", field: "n_establishments",
                  operation: "count", title: "Counted establishments per centre" },
              ], title: "Centre size" } } },
          { kind: "widget", widget: { id: "mix", type: "chart",
              props: { charts: [SUBSECTOR_BARS], onQueryData: querySubsector },
              dataSource: { fromWidget: "mix-run" } } },
          { kind: "widget", widget: { id: "flt", type: "filter",
              props: { layerId: "centres",
                       fields: [{ name: "band", label: "Published band", type: "string" },
                                { name: "city", label: "City",           type: "string" }] } } },
          { kind: "card", title: "Demand context", children: [
            { kind: "widget", widget: { id: "demand", type: "text",
                props: { content: DEMAND_BLOCK, as: "p" } } },
          ]},
          // the run itself — headless, publishes the peer-category table as an output source
          { kind: "widget", widget: { id: "mix-run", type: "mix-run",
              props: { centresLayerId: "centres", equalAreaWkid: 3310,
                       bandRules: ICSC_BANDS, autoFuelExclusionShare: 0.5,
                       clustering: { algorithm: "DBSCAN", epsMetres: 150, minSamples: 5 } } } },
        ]},
    ]},
    footer: { kind: "flow-row", gap: 8, children: [
      { kind: "widget", widget: { id: "chips", type: "text", props: { content: "", as: "p" } } },
      { kind: "widget", widget: { id: "denom", type: "text", props: { content: "", as: "p" } } },
    ]},
  }],
  // one page. The export is the gap table's own CSV and the map's print — never a composed document.
  connections: CONNECTIONS,                        // §2.6
};
```

`mix-run` is the one bespoke widget: it resolves the peer set, computes the presence counts and the
apportioned household figure, and publishes a **peer-category table** that every other data widget consumes
with `dataSource.fromWidget`. Its declaration and its fallback are §2.10; §5 registers it and §7 records
why the shipped registry cannot yet do this declaratively.

### 2.3 What is on screen at all times

Five things, none dismissible, and none in the status line where load progress would overwrite them:

1. **The scope line**, in the notice bar — *a roster comparison against a named peer set; not a valuation,
   not a rent, not a forecast, not a determination.*
2. **The register date** — *establishment register observed 2020-05-06* — beside the notice, because every
   category presence in this application is a statement about that date and not about who trades today.
3. **The catchment definition, in the words that describe it** — *6.0 mi straight-line buffer* — with the
   published band it was defaulted from. One definition, drawn once, never compared.
4. **The peer denominator** — *peer set: 64 comparable centres* — in the footer, so no `n of N` can be read
   without its N.
5. **The derived-cluster statement** — *a centre here is a derived cluster of establishments, not a
   property* — with the clustering parameters printed in the footer beside it.

### 2.4 ThemeSpec, with its measured contrast

**Light-first, and deliberately so.** The buyer is a leasing team reading bars at a desk; the neighbouring
delivery-pipeline dashboard in this product family is dark and full of numerals, and the built
site-scoring sibling leads with a left rail of weights. A **light board whose left edge is a result rather
than a control** is the shape that reads differently on an adjacent catalogue card. A `theme-switch` ships
a full dark pair and its `initial` matches `theme.mode`.

```ts
const THEME: ThemeSpec = {
  mode: "light",
  colors: {
    primary:   "#1A5B79",   // the peer-presence bar
    secondary: "#4A5560",
    success:   "#1B6647",   // carried here — the marker on a bar
    info:      "#5A3E8C",   // derived (the cluster, its parameters, the catchment ring)
    warning:   "#8A5000",   // THE GAP
    danger:    "#A32723",   // blocked by a covenant
    light:     "#F6F7F9",
    dark:      "#12161A",
  },
  fonts: { scale: "default" },
  variables: { "--strata-radius-md": "6px", "--strata-elevation-1": "0 1px 3px rgba(0,0,0,.10)" },
  basemap: { follow: true, light: "vt-gray", dark: "vt-gray-dark" },   // the faint-shading pair
};
// three states that are statements about data rather than semantic roles, so they are extra tokens:
//   --strata-example      #7A4B12 (light) / #E0B070 (dark)   the loaded covenant list is an EXAMPLE
//   --strata-quarantine   #5C5346 (light) / #C0B49E (dark)   the 21 visit columns, named, never fetched
//   --strata-empty        #5C5346 (light) / #C0B49E (dark)   a lane with no open source (GLA, rents)
```

**Measured, not eyeballed.** WCAG 2.x relative-luminance contrast of every informational token against
both surfaces, in both modes. The script and its literal output are **§4, TM-19**.

| Token | LIGHT vs app-bg `#F6F7F9` | vs panel `#FFFFFF` | DARK vs app-bg `#12161A` | vs panel `#191F25` |
|---|---|---|---|---|
| body text | 16.32 | 17.49 | 15.43 | 14.10 |
| muted / secondary text | 7.10 | 7.61 | 7.41 | 6.77 |
| **primary accent (peer bar)** | 6.96 | 7.46 | 7.97 | 7.29 |
| **carried here** (success) | 6.45 | 6.91 | 8.85 | 8.09 |
| **THE GAP** (warning) | 6.07 | 6.51 | 8.43 | 7.70 |
| **blocked by covenant** (danger) | 6.82 | 7.31 | 7.19 | 6.57 |
| **derived cluster** (info) | 7.83 | 8.39 | 8.25 | 7.54 |
| **example covenant list** | 6.89 | 7.39 | 9.19 | 8.40 |
| **quarantined** | 7.05 | 7.55 | 8.88 | 8.12 |
| **empty lane / licensed** | 7.05 | 7.55 | 8.88 | 8.12 |

**Forty measurements. Every informational state clears 4.5:1 in both modes; the lowest measurement in the
set is 6.07:1.**

**The map fills are a separate set — identical in both themes, because data colour is not theme colour** —
authored as genuine ESRI `drawingInfo` at low alpha so overlapping layers stay readable. Point symbols are
`esriSMSCircle` throughout, **never `esriSMSPath`**.

| Layer role | symbol | fill `[r,g,b,a]` | outline |
|---|---|---|---|
| peer centre (in the set) | `esriSMSCircle`, size by `n_establishments` | `[26, 91, 121, 140]` | `[26,91,121,255]`, width 1.0 |
| the subject centre | `esriSMSCircle`, size 18 | `[0,0,0,0]` — **unfilled** | `[22,26,30,255]`, width 2.6 |
| other centre (context) | `esriSMSCircle`, size 4 | `[92, 83, 70, 60]` | none |
| centre excluded as an auto/fuel row | `esriSMSCircle`, size 4 | `[92, 83, 70, 40]` | `[92,83,70,140]`, width 0.8, **dashed** |
| the catchment ring | `esriSFS` | `[90, 62, 140, 28]` | `[90,62,140,200]`, width 1.6, **dashed** |
| establishments (on demand) | `esriSMSCircle`, size 5 | `[74, 85, 96, 160]` | none |
| tracts (on demand) | `esriSFS` | `[92, 83, 70, 28]` | `[92,83,70,160]`, width 0.8, **dashed** |

**Three things in that table are load-bearing.** The **subject is unfilled** — it is the thing being
measured, not a measurement, and giving it a fill would make it read as one more data point. The
**catchment ring is dashed** — a solid boundary reads as a measured edge, and this one is a stated
convention drawn from a published range. And the **auto/fuel exclusions are drawn, dashed, rather than
hidden** — a centre removed from the peer set for a stated reason is evidence about the peer set, and
deleting it from the map would make the denominator unauditable.

### 2.5 Capability sweep

Every capability the component surface offers, against what this app does with it. **A reason is given for
every one left out**, so an omitted row reads as a decision rather than an oversight.

| Capability | Used? | Why |
|---|---|---|
| `map` + the house chrome cluster | **Yes** | The stage. One cluster, one drawer at a time, MapLibre's own zoom suppressed |
| `chart` (bar) × 2 | **Yes — the protagonist** | Category presence across the peer set, and the peer roster mix by subsector. The presence chart carries the signature accent |
| `carto` (category + histogram) | **Yes** | Centres by published band, and counted establishments per centre. Bound by `layerId`, so it cross-filters with no wiring |
| `table` (the gap list) | **Yes** | One row per absent category with its `n of N`. It is the widget that emits `rowSelect`, which the loop needs — a `list` cannot |
| `list` (the roster) | **Yes** | What the subject already carries, each row with the peer count for the same category. Read-only, so `list` is right |
| `filter` (FilterPanel) | **Yes** | Band and city on the centres layer, writing a real `definitionExpression`; emits `filterChange` into the chip row |
| `data-actions` | **Yes** | Zoom, flash, view-in-table and **export** on the current selection. The export path, and there is no other |
| `print` | **Yes** | The map as PNG/PDF with the scope line and the catchment definition stamped into it |
| `legend` (interactive) | **Yes** | Classes are the four map roles; click hides, shift-click isolates, `Esc` clears, and it writes a real `definitionExpression` |
| `theme-switch` | **Yes** | `initial:"light"` matching `theme.mode`; the basemap follows |
| `panel` (dockable, resizable) | **Yes** | Both rails. The authored width is where they open |
| `card` | **Yes** | Covenants, the register-vocabulary statement, and the demand-context block |
| `flow-row` | **Yes** | The chip row wraps |
| `menu` | **Yes** | The demo's example-centre picker in the header. The real gesture is a map click |
| `button` | **Yes** | One: load a covenant CSV |
| `splash` | **Yes** | Carries the scope statement on first load, `once:true` |
| `header` / `footer` app-shell | **Yes** | Header holds the subject, the band and the catchment definition; footer holds the chip row and the denominator |
| `FileDataSource` (CSV upload) | **Yes** | The covenant list arrives as an upload and never as a lookup, because exclusive-use clauses exist only in executed leases |
| `text` | **Yes** | Every caption, every statement of scope, and the demand block |
| `placeholder` | **Yes**, as a declared fallback only | The named fallback for `mix-run` (§2.10). It does not appear in the shipped build |
| **`kpi` / `gauge` / `sparkline` / `stacked-bar`** | **No** | **No KPI strip at all** — that is the delivery-pipeline sibling's silhouette, and a row of big numerals here would put two dashboards from one family on adjacent cards. Every count in this app is printed **as `n of N` on the thing it describes**, which is also what stops a denominator going missing |
| **`swipe` / `splitter`** | No | A swipe divider is the assessment sibling's device, and the two rails are tool surfaces rather than co-equal panes, so `panel` is the right node |
| **`views` (tabs / slides)** | No | One question, one screen. Tabs would let the reader compare two peer sets side by side, which is one step from the barred definition bench |
| **`date-filter` / TimeSlider** | No | **There is exactly one register vintage.** A time control over a single snapshot would imply a currency the source does not have, and the horizon bar is the estate-register sibling's device |
| **`search` / geocode** | No | The search → geocode → buffer → what-is-inside loop **is** the catchment argument that lives in the adjacent marketing product. Barred here, and the subject is picked from the map because the landlord already knows where their centre is |
| **`near-me` / a proximity ring as a control** | No | Same bar. There is exactly one ring, it is drawn from a published trade-area range, it is labelled *straight-line buffer*, and it is never the navigation |
| **`directions` / routing / drive time** | No | Every routing engine available is external; one community endpoint was down on six attempts on the shared record and the other publishes no data vintage. This app runs behind an owner's perimeter and makes no travel claim. If one is ever added it names a self-hosted OSRM or Valhalla and every travel number says *"car assumed"* |
| **`draw` / sketch** | No | The unit is a derived cluster and a published trade-area range, not a drawn shape. A drawn footprint with an accumulating tray is the land-screening sibling's whole product |
| **`measure`** | No | The one distance in the app is the catchment radius and it is printed in the header. A second, differently computed number on screen is a defect |
| **`weighted-overlay`** | No | It **is** a barred device: a weighted composite score over candidates, owned by the built site-scoring sibling |
| **`analysis` (Turf shell)** | No, as a widget | `@strata/processing`'s buffer and intersect are called **inside** `mix-run`. A leasing team resolves a peer set; it does not pick a geoprocessing operator |
| **`add-data`** | No | The bound sources in §3 are the product's claim. A reader who adds a layer produces a peer set this recipe has not verified. The one permitted user input is the covenant CSV, which changes no measured figure |
| **`edit` / `updateRecord` / attachments** | No | Analytics only, no write path. The app runs identically on Strata Serve and on ArcGIS because it writes to neither |
| **`share` / deep-linkable state** | No | Deep-linkable weights are a barred sibling device, and a link that reproduces someone else's subject invites a peer count being read against the wrong centre. The gap table's CSV is the shareable artifact |
| **A composed export document (a modal report)** | **No — deliberately** | A modal, dark-on-white document generated from live state is the built sibling's **committee packet**, and a gap sheet in that shape would be the same furniture with different contents. The export here is the **gap table's own CSV** plus the **map print**, both stamped with the scope line, the catchment definition, the peer denominator and the register date |
| **`embed` / `video` / `image`** | No | Nothing here is media |
| **`page-nav` / multi-page** | No | One page. See `views` |
| **`status-bar` / `coordinates`** | No | A lasting caveat must never live where load progress overwrites it, and this app's five permanent statements are in the notice bar and the footer |
| **`bookmarks`** | No | The header `menu` of example centres does the same job with a category name attached; a saved viewpoint without a subject would restore a view and no peer set |
| **`elevation`** | No | Not a terrain product |
| **`refreshIntervalSeconds` / `timer`** | No | The register is a single 2020-05-06 snapshot. A ticking board would imply currency the source does not have |
| **`animate` / `autoPlay`** | Minimal | `fade` on chart bars and gap rows as they arrive, nothing else. Never on the map container, and no self-running slideshow |
| **i18n / bilingual — deliberately not used: English-only product decision.** | **No** | One language, LTR throughout. No `lang-switch`, no `I18nProvider` locale, no RTL mirroring, and no bilingual field aliases, popup labels, legend labels, captions, chips, export headers or PDF strings. Every instrument this product is argued in — the classification standard, the industry code system, the expenditure survey, the statutes — is published in English, and the buyer transacts in English |
| **3D / Scene, Survey/form** | No | On hold in core, and neither is needed |

### 2.6 Connections table

The interactivity floor is three. **This app ships eleven**, and the first four are the signature loop.

| # | from | trigger | to | action | options | User-visible behaviour |
|---|---|---|---|---|---|---|
| 1 | `map` | `featureSelect` | `mix-run` | `filter` | `{ layerId: "centres" }` | Click a centre and it becomes the subject. The catchment is drawn, the peer set resolves, and the header's band and catchment badges fill in |
| 2 | `mix-run` | `recordsChange` | `presence` | `filter` | — | The category-presence bars paint: one bar per category any peer carries, length = peers carrying it, a marker where the subject carries it too |
| 3 | `mix-run` | `recordsChange` | `gaps` | `filter` | `{ where: "present_here = 0" }` | The gap list fills with the absent categories, each carrying its own `n of N` |
| 4 | `presence` | `categorySelect` | `map` | `filter` | `{ layerId: "centres" }` | **The signature brush.** Pick a presence band and the map filters to the peer centres carrying those categories, through a real `definitionExpression` |
| 5 | `presence` | `categorySelect` | `gaps` | `filter` | — | The gap list rescopes to the same band, so the list and the bars can never disagree |
| 6 | `mix` | `categorySelect` | `presence` | `filter` | — | Pick a NAICS subsector in the roster-mix chart and the presence bars narrow to that subsector |
| 7 | `bands` | `categorySelect` | `mix-run` | `filter` | `{ field: "band" }` | Pick a published band in the `carto` panel and the **peer set itself** rescopes to that band. The denominator in the footer changes with it, visibly |
| 8 | `flt` | `filterChange` | `map` | `filter` | `{ layerId: "centres" }` | Band and city filters drive the live map through `store.setDefinition` |
| 9 | `flt` | `filterChange` | `chips` | `message` | `{ level: "info" }` | Every active filter appears in the footer chip row with an `×` and a **Clear all** |
| 10 | `gaps` | `rowSelect` | `map` | `flash` | `{ layerId: "centres" }` | Click an absent category and every peer centre carrying it flashes, so the count is inspectable rather than asserted. Click again and the selection **releases** — highlight cleared, popup closed |
| 11 | `gaps` | `rowSelect` | `map` | `zoomTo` | `{ layerId: "centres" }` | The map frames those peers. With `oids` empty the map stops flying, per the release gesture |

**The one canonical wire this design deliberately omits, and why.** The archetype wires map
`extentChange` → charts `showStatistics`, so panning recomputes the rail. **Here it would silently change
the denominator.** The peer set is defined by a stated catchment and a published band; if panning
re-derived it, the `64` in *"24 of 64"* would move while the reader was looking at something else, and the
one number this product exists to defend would become a function of the scroll wheel. **The catchment
defines the peer set; the viewport never does**, and the app says so in the footer.

**Keyboard.** `L` layers · `B` basemap · `G` legend · `F` fit to the peer set · `←`/`→` step through the
gap list · `Esc` unwinds one thing at a time — an open **popup** first, then the open Layers / Basemap
**drawer**, then the app's own chain: clear the chart brush, then the legend filter, then release the
selected category, then deselect the subject. Both panel grips take `←`/`→` (`Shift` for a bigger step),
and so does the drawer's edge grip (resizable, clamped 260–520 px, the dragged width is session state).
One layer per press (map-controls 1.0.3). The popup stacks **above** an open drawer (popup 42 > drawer 40;
cluster + grip 43) in the library's themed card, and the splash, a modal, sits at 60.

### 2.7 The boundaries, restated as rules this design obeys

Not a summary of §1 — the operative list a builder checks the screen against.

1. **We assemble the evidence; the valuer signs it.** No opinion of value on any property, no automated
   valuation model presented as a value, no *estimated market value* field a reader could quote, and no
   rent, yield or achievable-rent figure anywhere. Conformance to RICS Red Book / IVS is the valuer's, not
   the software's. Said in the notice bar, in the splash, and stamped into both exports.
2. **Never owner identity.** No owner name and no natural person's address in any layer, popup, table,
   tooltip or export. The bound establishment register carries a **`phone_number`** column, which on a
   sole trader is a personal line; it is dropped by an explicit allow-list, **named in §3.3**, alongside
   the two vendor place-id columns, which are used as a build-time join key and are never rendered or
   exported.
3. **Licensed data is named and excluded.** CoStar, LightBox, Regrid, ATTOM, Reonomy, Placer.ai,
   SafeGraph/Advan and Foursquare are named as the incumbent and as an optional customer-supplied input.
   Never shipped, mirrored, or used to derive a shipped figure. **Answering an anonymous HTTP request is
   not a licence** — which is why the bound register, a vendor extract republished by a state agency with
   an empty `copyrightText`, is treated as **licence-unread**: bound as a dated overlay, printed with its
   date, and never the source of a figure that is presented as current.
4. **No footfall, no leakage or surplus, no sales forecast.** The register's only visit columns are the
   **19 April – 9 May 2020** lockdown window. They are **named on screen as quarantined and never
   requested in any query** — not for banding, not for weighting, not for the peer set. There is no
   supply-against-demand arithmetic anywhere: the state's only public retail-receipts source reports by
   permit holder's city rather than store location and its portal answers HTTP 403 to a server-side fetch.
5. **The parcel frame is named, not assumed — and this app binds none.** There is no queryable statewide
   California parcel service. A centre here is a **derived cluster of establishments**, so no parcel frame
   is required, and the price of that is stated on screen: this app cannot measure a centre's site
   acreage or footprint and therefore cannot separate the published centre types that are defined by
   acreage. Where a tract read substitutes for a finer geography, the demand block says what it costs.
6. **A ring is a labelled straight-line buffer.** The catchment is drawn once, labelled **"straight-line
   buffer"** in those words on screen and in both exports, defaulted from the published trade-area range
   for the subject's own band and printed with that range. **No drive-time claim is made**; if one is ever
   added it names a self-hosted routing engine and where it runs, and every travel number carries *"car
   assumed"*. **Catchment figures are areally apportioned** — the household figure is computed by
   intersection in EPSG:3310, and the whole-tract alternative is printed beside it as the error it is
   (**+15.4 %** at the demo centre, §4 TM-18).
7. **One catchment definition, never compared.** No bench of alternative denominators, no tabs of
   competing definitions, no spread band, and no share fraction of any kind.
8. **A screen, never a determination.** Not a title search, not an entitlement, zoning or tax
   determination, not a tax assessment of record, and not legal advice. The restraint-of-trade section and
   its real-property exception are named once, in prose, so a reader understands that an existing tenant's
   exclusive can void a recommendation — **not so the app can rule on one**. The commercial vacancy tax is
   named once, with its districts and rates, and is never applied to a centre, never rendered as a
   liability and never used to weight anything.
9. **Analytics only — no per-feature write path.** The covenant list is **propose-only and local**: it
   lives in session state, never posts, and clears on reload.
10. **On-prem behind the perimeter.** No keyed provider and no external call the app cannot make from
    inside an owner's or developer's network. Every bound source in §3 is keyless and browser-reachable
    with CORS verified under an `Origin` header; the two build-time sources that send no CORS header are
    **baked at build time and named as baked**.
11. **Never silently truncate.** `+N more` · `capped, not complete` · `8 of 12 retail subsectors covered` ·
    `64 of 431 community-band centres are inside this catchment`.
12. **English only.** One language, LTR throughout, and the capability sweep carries the row.
13. **Never assume the object-id field, and never assume a number is numeric.** The bound register's OID is
    `OBJECTID_1` and the column literally named `OBJECTID` is a decoy holding unrelated values; its
    industry code is **String**-typed. Both are §4 traps and both are enforced in the allow-list.

### 2.8 The devices this design must avoid — the build checklist

§1.1 states these in full, as prose, in this same file. What follows is the operative form a builder
checks a screen against. **None may be reused in any skin, at any scale, on any page.**

**From the built site-scoring sibling in this product family:** the five-weight assumption rail that
renormalises to 100 · the decomposed slate whose score bars break into weighted contributions · the flip
margin and its `ROBUST`/`FRAGILE` verdict · the site dossier with its nine-bucket household-income
distribution · the open · expand · close estate page · the printable committee packet · deep-linkable
weights · the incorporated-city versus unincorporated-county jurisdiction read · areal apportionment
presented as a per-candidate dossier finding.

**From the catchment and market-share product next door:** the denominator bench · the six catchment tabs ·
the spread band · the live share fraction as navigation · the ring as protagonist · the search → geocode →
buffer → what-is-inside loop · any comparison of one catchment definition against another.

**From the lender-and-insurer family:** the per-address peril sheet · the per-asset exposure score and its
return-period stepper · the scenario-pathway comparison · the limit ledger.

**From the public-sector family:** the recourse ladder with its per-rung clock and its statute beside the
item · the maintained registers published as a duty.

**From the environmental family:** the from-class × to-class transition matrix, at any grain — including
the tempting form of it, a from-category × to-category grid of how rosters changed between register
vintages. There is one vintage, and even if there were two the device is not available.

**From the siblings still to be built:** the sketch-driven constraint tray with clearability states · the
compare-swipe divider and its divergence readout · the horizon bar and its tenure event clock · the
full-width KPI strip.

**And the four quantities this application never computes:** no market-share fraction of any kind · no
leakage or surplus · no observed footfall · no sales, rent, yield or opinion of value.

> **Three boundaries a builder will feel pressure on, resolved here so they are not re-argued.**
>
> **The presence bars are not the decomposed slate.** A slate row is a *candidate* whose bar decomposes
> into weighted criterion contributions. A presence bar is a *category* whose length is one observed
> count over one named denominator. There is no weight, no composite, no decomposition and no candidate.
>
> **Sorting the bars by their count is not ranking.** The gap **table** opens sorted **alphabetically by
> category name**, and column sort is a convenience that never changes what the app says. The **chart**
> draws its bars longest-first because that is what a distribution looks like. Neither surface prints a
> rank numeral, a recommended row, or a single winning category — the output is *"here are the fifteen
> categories your peers carry and you do not, each with its count"*, and choosing between them is the
> landlord's job.
>
> **The `n of 64` is not a market share.** Its numerator is *centres carrying a category*, not *our
> stores*; its denominator is *comparable centres*, not *all competitors*; its subject is a **category**,
> not a **brand**. It is printed as `24 of 64`, never as a percentage, it is a label on a bar rather than
> the navigation, and there is no bench of alternative denominators anywhere near it.

### 2.9 The two numbers that are new, and where they appear

**1 · The peer-presence count, printed over a peer set the reader can open.** *"Cosmetics, Beauty Supplies
and Perfume Stores: carried by 24 of 64 comparable centres in this band and this catchment; not carried
here"* — with the 64 on the map, clickable, and the band edges, the clustering parameters, the exclusions
and the catchment definition printed beside them. **Every incumbent void product surveyed in §1 returns a
ranked brand list behind a proprietary fit score, and not one publishes the comparison set the score was
computed against** — structurally, because that set is built from the panel they sell. The value is
precise: it turns *"the model suggests a coffee shop"* into *"twenty-four of the sixty-four centres we are
comparable to carry this and we do not — here they are."* The peer set is also **auditable in both
directions**: the footer states how many centres were excluded and why (out of band, outside the
catchment, or an auto-and-fuel row), and the excluded centres stay drawn on the map, dashed.

**2 · The count of otherwise-supported categories that this centre's own covenants make unleasable.** A
recommendation is only useful if the landlord may act on it. Under the restraint-of-trade statute's
real-property exception an existing tenant's **exclusive-use clause** can void a category outright, while a
**co-tenancy clause** can make one urgent. Those clauses exist only in executed leases, which is exactly
why **no benchmark can read them and every benchmark ignores them.** The app takes them as a
landlord-supplied CSV, marks each affected category **blocked by covenant**, strikes it from the gap list,
and reports **how many of the otherwise-supported categories were removed and by which covenant**. Nothing
leaves the perimeter and no licensed data is required. **In the shipped demo the lane is EMPTY and says
so** — *"No covenant list loaded. 0 of 15 categories removed."* — with a worked example CSV that the reader
can load, badged on screen as an **example input, not data about this centre**.

**A third reading was available and is deliberately declined.** The catchment radius and the band edges are
both conventions, and it would be straightforward to report how far either must move before the gap list
changes. **That is a sensitivity-of-ranking device and it belongs to the built sibling in this product
family.** It is not taken here in any skin. The band and the ring are instead **defaulted from the
published standard, printed with that standard's own range and its own caveat, and stated once.**

### 2.10 New widget — `mix-run` (freestyle charter §10.2/§10.3)

| | |
|---|---|
| **Registry key** | `mix-run` |
| **Purpose** | Headless. Resolves the peer set for a subject centre, computes the peer-category presence table and the areally apportioned household figure, and publishes them as an output data source |
| **Props** | `centresLayerId` · `equalAreaWkid` (3310) · `bandRules` (the published tenant-count ranges and their trade-area ranges) · `autoFuelExclusionShare` (0.5) · `clustering` `{algorithm, epsMetres, minSamples}` — carried as props so the parameters that produced the clusters can be printed on screen rather than buried in a build script |
| **Emitted triggers** | `recordsChange` only, with its own `id` as the source |
| **Honoured actions** | `filter` — from the map's `featureSelect` (a new subject) and from the `carto` band panel (a new peer band) |
| **`dataSource` shape** | Consumes the `centres` layer through the injected `store`; publishes one row per category: `{ naics_code, sub_category, subsector, peers_carrying, peer_total, present_here, subject_count, blocked_by_covenant }` |
| **Drives the map** | Only through `store.setDefinition` on the `centres` layer and `store` GeoJSON replacement for the catchment ring. Never by ad-hoc map calls |
| **Visual contract** | Renders one `--strata-*`-styled status line and nothing else |
| **Fallback** | **`placeholder`**, labelled `resolvePeerSet(subject, catchment, band)`. The layout validates and the app renders with an empty rail if the component is absent — a visible gap, never a silent one |

**Why an existing widget cannot do it.** The presence table is a **cross-tab** — one row per category, one
count per category over a *dynamically resolved subset of features* — and no shipped widget publishes a
cross-tab as an output source. `carto` counts features of one layer by one field; `query` publishes the
rows a where-clause returns; neither can express *"count the distinct centres, among those inside a
computed geometry and a computed band, that carry each category"*. §7 records the generic form as a
candidate for core.

---

## 3. Data sources

Every row below was reached **anonymously, keyless, from a browser Origin**, and each carries the trap that
would break it. **Six sources are bound and two are baked at build time**, because they are keyless and
reachable but send no CORS header — that is stated here rather than discovered at runtime. Nothing in this
section is a catalogue claim: every field name and every count appears in a literal response in §4.

### 3.1 The bound and baked sources

| # | Layer | Role in the app | Authority | Fields used | Vintage | Licence posture | The trap |
|---|---|---|---|---|---|---|---|
| 1 | **`Retail`** — 82,905 CA points | The retail half of the establishment register; the roster and the presence counts | California Governor's Office of Emergency Services, ArcGIS Online org `BLN4oKB0N1YSgvY8` | `OBJECTID_1` · `location_name` · `brands` · `top_category` · `sub_category` · `naics_code` · `street_address` · `city` · `postal_code` · `data_version` | **`data_version` = `20200506` on every row** — one snapshot, six years and four months old at probe | `copyrightText` is an **empty string**; the payload is a SafeGraph extract republished by a public agency with no terms. **Licence-unread, not open.** Bound as a **dated overlay**, printed with its date, never the source of a claim about who trades now | **Its OID is `OBJECTID_1` and the column literally named `OBJECTID` is a decoy holding unrelated values** (TM-3). `naics_code` is **String**-typed (TM-4). The 21 `Visits*` columns are the 19 Apr – 9 May 2020 lockdown window and are never requested (TM-6) |
| 2 | **`Restaurants`** — 85,109 CA points | The food-service half of the roster. **A tenant-mix read that binds only the retail cut under-counts by construction** | as above | as above | as above | as above | **Not an independent register.** Same layer name, same 46-field schema, same `data_version`, disjoint `top_category` set — one extract sliced three ways (TM-2) |
| 3 | **`Hospitality`** — 6,922 CA points | The accommodation half of the roster | as above | as above | as above | as above | as above |
| 4 | **`Big_Box_Grocery_Stores`** — 1,014 CA points | **A labelled cross-check only.** Never merged into the roster | as above | `OBJECTID` · `Name` · `Address` · `City_1` · `Zip` | Undated on the service | as above | Four attributes, **no industry code, no floor area, no banner, no opening date**. The city column is **`City_1`**. `maxRecordCount` is **1000**, not 2000 — page it or lose 14 rows (TM-7) |
| 5 | **`CA_GasStations`** — 9,617 CA points | **A labelled cross-check only**, at a different vintage and from a different source | California Energy Commission, republished by Cal OES | `OBJECTID` · `Facility_Name` · `Full_Address` · `City` | **2018**, and it says so only inside the layer name `Critical_Infrastructure__CA_GasStations_CEC_2018` | Agency layer | A **different vintage and a different source**, so merging it into a roster produces a centre observed at two dates at once (TM-7) |
| 6 | **TIGERweb `State_County/MapServer/1`** — 58 CA counties | The demonstration frame, and the statement of what is covered | US Census Bureau | `GEOID` · `NAME` · `BASENAME` · `AREALAND` | Current TIGER | Public domain | `objectIdFieldName` is **null** → bind read-only. `AREALAND` reads **BigInteger** today where the shared record has it as **String** — the declared type moved, so it is asserted on every build, never inherited (TM-16) |
| 7 | **TIGERweb `Tracts_Blocks/MapServer/0`** — 9,129 CA tracts, 2,498 in the demo county | Tract geometry for the areal apportionment | US Census Bureau | `GEOID` · `NAME` · `AREALAND` · `AREAWATER` | **Census 2020 tract geometry** — stated, because the response cannot tell you | Public domain | **Four layers on this one service are all named `Census Tracts` and all return 9,129 for California** (ids 0, 4, 7, 10). Nothing in the response says which vintage you bound. **Bind by id and state the vintage** (TM-15) |
| 8 | **Bulk ACS 5-year summary file, table `B19001`** — `acsdt5y2023-b19001.dat`, 68,859,942 bytes | The household count for the catchment. **Only `B19001_E001`, the total, is used** | US Census Bureau, `www2.census.gov` | `GEO_ID` · `B19001_E001` · `B19001_M001` | **ACS 2023 5-year** | Public domain | **Sends no `Access-Control-Allow-Origin` header at all** — keyless, reachable, and unfetchable from a browser. **Baked at build time, never a live bind** (TM-14). 29 demo-county tracts report **0 households**, a zero denominator that is rendered, never divided by (TM-17) |
| 9 | **BLS Consumer Expenditure Surveys, public API v2** — West-region annual series | The published demand multiplier, shown **at the geography it is published at** | US Bureau of Labor Statistics | `CXUTOTALEXPLB1105M` · `CXUFOODHOMELB1105M` · `CXUFOODAWAYLB1105M` · `CXUAPPARELLB1105M` · `CXUPERSCARELB1105M` · `CXUALCBEVGLB1105M` | **2024 annual** | Public domain, keyless | **The finest geography the public API publishes is the census region.** There is no county, MSA or tract series in it, which is why this figure is displayed as context and **never multiplied by the household count** (TM-19). A named series can return `Series does not exist` or `No Data Available` **inside a `REQUEST_SUCCEEDED` envelope** — assert per series, not per request (TM-19) |
| 10 | **`centres.geojson`** — 1,919 derived centres in the demo county | The unit of analysis. Baked by the build script from sources 1–3 | **Derived here**, by the published clustering method | `centre_id` · `n_establishments` · `band` · `naics_present` · `subsector_mix` · `auto_fuel_share` · `city` | Inherits `20200506` from its inputs | Derived from a licence-unread source, so it is **never redistributed as a dataset** — it is an app artifact, rebuilt from the live service by anyone who runs the build | **A derived cluster is not a property.** It has no parcel, no title, no owner and no site acreage, and the app says so on every screen. Its parameters are props, not constants, and are printed in the footer (TM-10) |
| 11 | **Basemap — OSM Gray / OSM Gray Dark** (`vt-gray` / `vt-gray-dark`, the standard catalog's faint-shading pair; originally OpenFreeMap, now removed and deny-listed) | The ground | VersaTiles, OpenStreetMap contributors | — | Live | Keyless, ODbL data, commercial-ok | **"Keyless" is a behaviour.** Verified as one: the style parses, every host it delegates to is `tiles.versatiles.org`, and two different tiles differ in bytes. Two hosts in the wider open set fail this and pass a URL check (TM-20) |

**Coverage, stated as counts rather than as a claim.** The establishment register is **statewide**:
82,905 + 85,109 + 6,922 = **174,936 rows on one 2020-05-06 vintage**, plus 9,617 gas stations (2018) and
1,014 big-box grocery rows as labelled cross-checks. The demonstration county is **Los Angeles**, chosen
because it carries every counted band the published standard names inside one jurisdiction frame:
**47,394 establishments** inside the county polygon, clustering to **1,919 derived centres** with
**10,210 establishments unclustered** and rendered as context. The tract frame is **2,498 Los Angeles
County tracts of 9,129 statewide**, and the frame is named wherever a household figure appears because
three published California tract frames disagree with each other. **This app binds no parcels at all.**

### 3.2 The vocabulary the register actually has — a coverage statement, not a footnote

**The register is a partial cut of its own sector, and the app prints which part.** Under the 2017 industry
classification the retail sector has **twelve** three-digit subsectors. The bound register carries
**eight**: motor vehicle and parts (441), furniture and home furnishings (442), electronics and appliance
(443), building material and garden (444), food and beverage stores (445), health and personal care (446),
gasoline stations (447) and clothing and accessories (448) — plus food services and drinking places (722),
accommodation (721) and retail bakeries (311811).

**Absent entirely: 451 sporting goods, hobby, book and music · 452 general merchandise · 453 miscellaneous
store retailers · 454 nonstore retailers.** In leasing terms that means **no department stores, no
warehouse clubs, no supercentres, no discount general merchandise, no sporting goods, no book stores, no
office supply, no pet supply and no florists.**

**Three consequences the design carries rather than hides.**

1. **A category the register cannot see cannot be a gap.** The gap list is drawn from a **51-category
   vocabulary** and the app names it, so a reader never mistakes an invisible category for an absent one.
2. **The counted-tenant band is a proxy and the standard's anchors are the missing part.** The published
   tenant counts include anchors; general merchandise — the anchor category the published definitions turn
   on — is exactly what the register omits. So the band is built on **non-anchor tenants**, is labelled a
   proxy band, and carries the standard's own caveat that its criteria are *"only typical of general
   features"*.
3. **The specialised-purpose exclusion cannot be an anchor test, so it is a composition test.** With no
   general-merchandise codes there is no way to detect a power centre by its anchors. What the register
   *can* detect is a **motor-vehicle-and-fuel row**: a cluster where half or more of the establishments
   are NAICS 441 or 447. **110 of 1,919 derived centres** fail that test and are excluded from every peer
   set, drawn dashed on the map, and counted in the footer. The residual risk — a mis-banded centre inside
   a peer set — is stated, not hidden.

### 3.3 The allow-list — the fields that are dropped, by name

The register publishes 46 fields and the app requests **ten**. `outFields=*` never appears in any request,
and `layerDefinition.fields` in `layers.json` is the allow-list that enforces it.

| Dropped | Why |
|---|---|
| **`phone_number`** | An identity field by the category's own rule: on a sole trader a business line is a personal line. Never requested, never rendered, never exported |
| **`safegraph_place_id`** · **`parent_safegraph_place_id`** | Vendor keys. Used **once, at build time**, to confirm there are no duplicate rows; never rendered, never exported, never written into `centres.geojson` |
| **`OBJECTID`** | **A decoy.** The layer's real object id is `OBJECTID_1`; the column named `OBJECTID` holds unrelated values, and a join or a selection on it hits the wrong feature silently |
| **The 21 `Visits*` columns**, plus `total_visits`, `daily_average`, `raw_visit_counts` | The 19 April – 9 May 2020 lockdown window. **Named on screen as quarantined and never requested in any query** — not for banding, not for weighting, not for the peer set |
| `primary_number` · `street_predirection` · `street_name` · `street_suffix` · `street_postdirection` | Components of `street_address`, which is already bound. Five ways to say the same thing is five ways to disagree |
| `region` · `iso_country_code` | Constant across a California register |
| `category_tags` | A free-text vendor tag list with no published vocabulary. The classification key is `naics_code` |

**No county assessment roll, no parcel layer and no recorder feed is bound at all**, so the twelve
owner-identity fields one California county publishes on its parcels and the four staff-name fields on the
state contamination register never come near this app. That is a property of the design, not a filter
applied to it.

### 3.4 The lanes with no source, rendered empty with their citation

**Four, and each is a design input rather than a missing feature.**

| Lane | Status | What the app shows |
|---|---|---|
| **Gross leasable area, by centre and by unit** | **Licensed.** It is the input the priced incumbent asks its own user to supply, and the field the commercial spine sells | **EMPTY, with its citation.** The centre-size chart is built from **counted establishments against the published tenant-count bands** instead, labelled a proxy band. There is no square-foot figure anywhere in the app |
| **Rents, lease comps, percentage-rent breakpoints, tenant sales** | **Licensed, or inside the landlord's own accounting system.** The published tenant-mix optimisation literature runs on tenant sales, and tenant sales exist only inside executed leases | **EMPTY, with its citation.** No deal economics, no occupancy cost, no achievable rent, no optimisation, and no opinion of value. The product is a roster comparison and says so |
| **Footfall / observed visits** | **Licensed.** The only open California visit columns are the 2020 lockdown window | **QUARANTINED, and named.** The 21 columns are listed with their date span in the footer and are never requested |
| **Exclusive-use and co-tenancy covenants** | **Not published anywhere.** Executed lease documents | **EMPTY, with an upload affordance and a live count** — *"No covenant list loaded. 0 of 15 categories removed."* A worked example CSV ships in the recipe and is badged **example input, not data about this centre** |

### 3.5 The synthetic lane the category permits, and why it is not exercised

The category boundaries permit a proprietary lane to ship **synthetic** under four conditions — seeded ·
derived from published aggregate figures rather than from geometry · filtered so it cannot attach to the
wrong feature · labelled on screen as generated. **This app exercises none of them, and that is the
stronger position.**

The lane in question is *the centre's own tenant roster*. **At category grain the register answers it
directly**: the establishments inside a derived cluster, with their industry codes, are a measured
observation of a dated register, not a generated one. What the register cannot answer is the **unit-level**
roster — which unit, what size, what rent — and that lane is **empty with its citation** rather than
generated, because a generated unit is a floor plan and a floor plan derived from geometry fails the second
condition outright.

**So every figure this app puts on screen is measured**, and the only generated artifact anywhere in the
build is the **example covenant CSV**, which is an *input a reader may load* rather than a figure the app
computes, and which is badged as an example wherever it appears. A landlord's real roster and real covenant
list arrive the same way: **as an upload, never as a lookup.** We never ship their data and they never lose
it.

---

## 4. Verify each URL first (terminal)

**Probed 2026-09-03. Every block below is literal terminal output from this pass** — nothing is quoted from
a catalogue, nothing is cited to another file, and nothing is paraphrased. Twenty-two traps are numbered
`TM-1 … TM-22` and §5, §6 and §7 cite them by number.

```bash
OES=https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services
TIG=https://tigerweb.geo.census.gov/arcgis/rest/services/TIGERweb
```

### 4.1 Identity — the establishment register, read and never assumed

```bash
curl -s "$OES/Retail/FeatureServer/0?f=json"
```

```
name= CA_051220_WeeklyPatterns
objectIdField= OBJECTID_1 | objectIdFieldName= None
geometryType= esriGeometryPoint | maxRecordCount= 2000
capabilities= Query
sr= {'wkid': 4326, 'latestWkid': 4326}
copyrightText= ''
nFields= 46
   OBJECTID_1 esriFieldTypeOID
   total_visits esriFieldTypeDouble
   daily_average esriFieldTypeDouble
   Visits04_19_2020 esriFieldTypeDouble
   ... 15 more Visits* Double ...
   Visits5_3_2020 esriFieldTypeInteger
   Visits5_4_2020 esriFieldTypeInteger
   Visits5_5_2020 esriFieldTypeInteger
   Visits5_6_2020 esriFieldTypeInteger
   Visits5_7_2020 esriFieldTypeInteger
   Visits5_8_2020 esriFieldTypeInteger
   Visits5_9_2020 esriFieldTypeInteger
   OBJECTID esriFieldTypeInteger
   safegraph_place_id esriFieldTypeString
   parent_safegraph_place_id esriFieldTypeString
   location_name esriFieldTypeString
   brands esriFieldTypeString
   top_category esriFieldTypeString
   sub_category esriFieldTypeString
   naics_code esriFieldTypeString
   street_address esriFieldTypeString
   primary_number esriFieldTypeString
   street_predirection esriFieldTypeString
   street_name esriFieldTypeString
   street_suffix esriFieldTypeString
   street_postdirection esriFieldTypeString
   city esriFieldTypeString
   region esriFieldTypeString
   postal_code esriFieldTypeString
   iso_country_code esriFieldTypeString
   phone_number esriFieldTypeString
   category_tags esriFieldTypeString
   data_version esriFieldTypeString
   raw_visit_counts esriFieldTypeInteger
```

**TM-1 — the service is named `Retail` and the layer is `CA_051220_WeeklyPatterns`.** The name promises a
register and the payload is a weekly-patterns extract. Bind by reading the layer, never by reading the
service title.

**TM-2 — `objectIdField` is `OBJECTID_1` and `objectIdFieldName` is `None`.** Two consequences, both
enforced in §3.3: the layer is **read-only** (no declared OID field name), and **the column literally
named `OBJECTID` is a decoy** — an Integer field holding unrelated values.

```bash
curl -s "$OES/Retail/FeatureServer/0/query?where=1=1&outFields=OBJECTID_1,OBJECTID,location_name,data_version&resultRecordCount=5&returnGeometry=false&f=json"
```

```
{'OBJECTID_1': 1,  'OBJECTID': 390,   'location_name': 'Le Monde du Fer Drapery & Interior Design', 'data_version': '20200506'}
{'OBJECTID_1': 7,  'OBJECTID': 37741, 'location_name': 'GCR Tires & Service',                       'data_version': '20200506'}
{'OBJECTID_1': 16, 'OBJECTID': 23717, 'location_name': 'Kemet Construction',                        'data_version': '20200506'}
{'OBJECTID_1': 17, 'OBJECTID': 648,   'location_name': 'Comet Liquor Store',                        'data_version': '20200506'}
{'OBJECTID_1': 20, 'OBJECTID': 16702, 'location_name': '7-Eleven',                                  'data_version': '20200506'}
```

**Selecting or joining on `OBJECTID` hits the wrong feature, silently, on the busiest layer in this
category.** This is the house object-id rule failing exactly as it warns.

**TM-3 — `naics_code` is `esriFieldTypeString`, and it is this application's single most-used field.**

```bash
curl -s "$OES/Retail/FeatureServer/0/query?where=naics_code%20IS%20NOT%20NULL%20AND%20naics_code%20%3C%3E%20''&returnCountOnly=true&f=json"
curl -s "$OES/Retail/FeatureServer/0/query?where=naics_code%20LIKE%20'4451%25'&returnCountOnly=true&f=json"
curl -s "$OES/Retail/FeatureServer/0/query?where=naics_code%20%3E%20445000&returnCountOnly=true&f=json"
curl -s "$OES/Retail/FeatureServer/0/query?where=CAST(naics_code%20AS%20INTEGER)%20%3E%20445000&returnCountOnly=true&f=json"
```

```
populated               {"count":82905}     <-- 100 %, no nulls, no empty strings
LIKE '4451%'            {"count":13363}
naics_code > 445000     {"count":48843}
CAST(... AS INTEGER)    {"count":48843}
```

**The bare comparison and the cast agree here — and that is a coincidence this app must not rely on.**
Every code in the register is exactly six characters (confirmed in §4.3), so lexicographic order happens
to equal numeric order. **A single five-character or leading-zero code would break it silently**, which is
why the app matches on `LIKE '<prefix>%'` and on equality, and never on a numeric comparison or an
`orderBy` against this field.

### 4.2 Count, ids, and the page size the server actually gives

```bash
for S in Retail Restaurants Hospitality; do curl -s "$OES/$S/FeatureServer/0/query?where=1=1&returnCountOnly=true&f=json"; done
curl -s "$OES/Retail/FeatureServer/0/query?where=1=1&returnIdsOnly=true&f=json"
curl -s "$OES/Retail/FeatureServer/0/query?where=1=1&returnIdsOnly=true&resultRecordCount=5000&f=json"
```

```
Retail       {"count":82905}
Restaurants  {"count":85109}
Hospitality  {"count":6922}

returnIdsOnly (unbounded):
  objectIdFieldName in the ids payload = OBJECTID_1
  len(objectIds) = 82905 | unique = 82905 | min 1 | max 374118

returnIdsOnly with resultRecordCount=5000:
  returned = 5000 | exceededTransferLimit = True
```

**Count and ids agree exactly: 82,905 = 82,905, all unique.** The layer is honest about its own size.

**TM-4 — asking for a page size on an ids call *creates* the truncation it looks like it is reporting.**
The unbounded ids call returns **all 82,905**; the same call with `resultRecordCount=5000` returns
**5,000 with `exceededTransferLimit:true`**. A build script that "pages defensively" over ids therefore
does more work and risks losing rows, where the plain call is complete. **The page size is what the server
returns, and on this service the ids endpoint has no cap of its own.** Feature paging is a different
matter: `maxRecordCount` is 2,000 and the build script pages with `resultOffset` at exactly 2,000.

**TM-5 — the whole register is one snapshot, not merely its visit columns.**

```bash
curl -s "$OES/Retail/FeatureServer/0/query?where=1=1&outFields=data_version&returnDistinctValues=true&returnGeometry=false&f=json"
```

```
['20200506']          <-- ONE distinct value across all 82,905 rows
```

The geometry, the brands, the industry codes and the street addresses are all that vintage. **Every
category presence in this app is a statement about 2020-05-06**, and the date is printed wherever a
category count appears.

**TM-6 — `Retail`, `Restaurants` and `Hospitality` are one layer sliced three ways, not three registers.**

```
===== Restaurants =====  name= CA_051220_WeeklyPatterns | oidField= OBJECTID_1 | oidFieldName= None | nFields= 46 | max= 2000
===== Hospitality =====  name= CA_051220_WeeklyPatterns | oidField= OBJECTID_1 | oidFieldName= None | nFields= 46 | max= 2000
```

Identical layer name, identical 46-field schema, identical `data_version`, and disjoint `top_category`
sets. **They are one extract totalling 174,936 rows on one vintage.** Two consequences the design carries:
a roster read must bind **all three**, because a centre's roster contains restaurants and lodging as well
as shops; and **agreement between them is never corroboration**, because they are one observation.

**TM-7 — the two cross-check layers are a different vintage and a different shape.**

```bash
curl -s "$OES/Big_Box_Grocery_Stores/FeatureServer/0?f=json"
curl -s "$OES/CA_GasStations/FeatureServer/0?f=json"
```

```
name= Big_Box_Grocery_Stores | oid= OBJECTID | oidFieldName= None | max= 1000
fields= ['OBJECTID', 'Address', 'City_1', 'Zip', 'Name']
{"count":1014}

name= Critical_Infrastructure__CA_GasStations_CEC_2018 | oid= OBJECTID | max= 2000
fields= ['OBJECTID', 'PIC', 'Facility_Name', 'Facility_Address', 'City', 'STATE', 'ZIP_Code',
         'Operational_Designation', 'Source', 'Full_Address', 'Confidence', 'Low_Income']
{"count":9617}
```

The big-box layer has **four real attributes** — no industry code, no floor area, no banner, no opening
date — its city column is **`City_1`**, and its `maxRecordCount` is **1000**, so an unpaged read loses 14
of 1,014 rows. The gas-station layer declares its **2018** vintage only inside its layer name. **Both are
labelled cross-checks and neither is merged into a roster**, because a roster assembled from mixed
vintages is not one observation of one centre.

### 4.3 Field reality, value shape, and the duplicate-row check

Run against the 47,394 establishments inside the demonstration county (the clip is §4.5):

```
  brands           populated  12662 of 47394  ( 26.7%)  distinct   921
  city             populated  47394 of 47394  (100.0%)  distinct   211
  street_address   populated  47394 of 47394  (100.0%)  distinct 43875
  location_name    populated  47394 of 47394  (100.0%)  distinct 32985
  postal_code      populated  47394 of 47394  (100.0%)  distinct   319
  top_category     populated  47394 of 47394  (100.0%)  distinct    22
  sub_category     populated  47394 of 47394  (100.0%)  distinct    50
  naics_code -> sub_category is 1:1 : True | offenders: {}
  sub_category -> naics_code is 1:1 : True
  distinct naics_code lengths: [6]
  data_version: {'20200506': 47394}
```

**TM-8 — `brands` is populated on 26.7 % of rows.** A chain-presence or co-tenancy read built on this
column would report **absence as fact** on three rows in four. The app uses `naics_code` as its only
classification key and never claims a brand is missing.

**The classification key is clean**: `naics_code` ↔ `sub_category` is 1:1 in both directions, and every
code is exactly six characters — which is the fact TM-3's coincidence rests on.

**TM-9 — probed for duplicate rows before any count was reported, and there are none.**

```bash
curl -s -G "$OES/Retail/FeatureServer/0/query" --data-urlencode "where=1=1" \
  --data-urlencode 'outStatistics=[{"statisticType":"count","onStatisticField":"safegraph_place_id","outStatisticFieldName":"n"},
                                   {"statisticType":"count","onStatisticField":"OBJECTID_1","outStatisticFieldName":"noid"}]'
curl -s -G "$OES/Retail/FeatureServer/0/query" --data-urlencode "where=1=1" \
  --data-urlencode "groupByFieldsForStatistics=safegraph_place_id" \
  --data-urlencode "having=COUNT(OBJECTID_1) > 1" --data-urlencode "returnCountOnly=true"
```

```
{"features":[{"attributes":{"n":82905,"noid":82905}}]}      <-- place ids = rows, exactly
{"count":0}                                                  <-- no place id appears twice
```

And in the clipped demonstration set:

```
distinct safegraph_place_id: 47394 | ids appearing >1x: 0
distinct coordinate pairs:   47389 | coords with >1 POI: 5 | max POIs on one coordinate: 2
```

**Five coordinate collisions in 47,394 rows**, each holding exactly two establishments — real co-location,
not duplication. The count is safe to report.

### 4.4 The vocabulary — the finding that reshaped the design

```bash
curl -s -G "$OES/<cut>/FeatureServer/0/query" --data-urlencode "where=1=1" \
  --data-urlencode 'outStatistics=[{"statisticType":"count","onStatisticField":"OBJECTID_1","outStatisticFieldName":"n"}]' \
  --data-urlencode "groupByFieldsForStatistics=naics_code,sub_category" --data-urlencode "orderByFields=n DESC"
```

```
===== Retail : 41 groups =====
    445110    10292  Supermarkets and Other Grocery (except Convenience) Stores
    447110     8939  Gasoline Stations with Convenience Stores
    441310     7726  Automotive Parts and Accessories Stores
    444130     6599  Hardware Stores
    441120     4515  Used Car Dealers
    443142     3987  Electronics Stores
    446120     3601  Cosmetics, Beauty Supplies, and Perfume Stores
    446110     3426  Pharmacies and Drug Stores
    445310     3373  Beer, Wine, and Liquor Stores
    442110     3219  Furniture Stores
    448120     3114  Women's Clothing Stores
    445120     3071  Convenience Stores
    446130     2475  Optical Goods Stores
    444120     2000  Paint and Wallpaper Stores
    442299     1878  All Other Home Furnishings Stores
    447190     1805  Other Gasoline Stations
    448310     1734  Jewelry Stores
    448140     1499  Family Clothing Stores
    441110     1368  New Car Dealers
    441228     1179  Motorcycle, ATV, and All Other Motor Vehicle Dealers
    446191     1100  Food (Health) Supplement Stores
    445230     1069  Fruit and Vegetable Markets
    441222     1026  Boat Dealers
    448210      993  Shoe Stores
    445292      676  Confectionery and Nut Stores
    448130      483  Children's and Infants' Clothing Stores
    445299      368  All Other Specialty Food Stores
    445220      269  Fish and Seafood Markets
    446199      263  All Other Health and Personal Care Stores
    441320      254  Tire Dealers
    442210      158  Floor Covering Stores
    448190      106  Other Clothing Stores
    448110       84  Men's Clothing Stores
    444110       78  Home Centers
    443141       53  Household Appliance Stores
    448150       42  Clothing Accessories Stores
    445210       36  Meat Markets
    448320       18  Luggage and Leather Goods Stores
    444190       15  Other Building Material Dealers
    444220        7  Nursery, Garden Center, and Farm Supply Stores
    445291        7  Baked Goods Stores
  total = 82905

===== Restaurants : 7 groups =====
    722511    50957  Full-Service Restaurants
    722513    16638  Limited-Service Restaurants
    722515    15718  Snack and Nonalcoholic Beverage Bars
    311811     1093  Retail Bakeries
    722410      695  Drinking Places (Alcoholic Beverages)
    722514        5  Cafeterias, Grill Buffets, and Buffets
    722320        3  Caterers
  total = 85109

===== Hospitality : 3 groups =====
    721110     6676  Hotels (except Casino Hotels) and Motels
    721211      244  RV (Recreational Vehicle) Parks and Campgrounds
    721120        2  Casino Hotels
  total = 6922
```

**Fifty-one categories in total, and every group total sums exactly to its layer's count** — 82,905 /
85,109 / 6,922 — so no row is unclassified.

**TM-10 — THE REGISTER IS A PARTIAL CUT OF ITS OWN SECTOR, AND FOUR MISSING SUBSECTORS INCLUDE THE
ANCHORS.** Rolled up to three digits over the demonstration county:

```
  311     373   Retail bakeries (manufacturing-coded)
  441    3992   Motor vehicle & parts dealers
  442    1608   Furniture & home furnishings
  443    1083   Electronics & appliance
  444    1967   Building material & garden
  445    4745   Food & beverage stores
  446    3006   Health & personal care
  447    2505   Gasoline stations
  448    2998   Clothing & accessories
  721    1295   Accommodation
  722   23822   Food services & drinking places
```

Under the 2017 classification the retail sector has **twelve** three-digit subsectors. **Eight are present.
Absent entirely: 451 (sporting goods, hobby, book, music) · 452 (general merchandise — department stores,
warehouse clubs, supercentres) · 453 (miscellaneous — florists, office supplies, used merchandise, pet
supplies) · 454 (nonstore).**

**This is the single most consequential finding of this probe pass, and it reshapes three things.** A
category the register cannot see **cannot be a gap**, so the app prints its 51-category vocabulary and
names what is outside it. The published tenant-count band includes anchors, and **general merchandise is
exactly what is missing**, so the band is built on non-anchor tenants and is labelled a **proxy band**. And
the specialised-purpose exclusion cannot be an anchor test — it becomes a **composition test** (§4.6).

### 4.5 The demonstration frame, and the clip

```bash
curl -s -G "$TIG/State_County/MapServer/1/query" --data-urlencode "where=GEOID='06037'" \
  --data-urlencode "outFields=GEOID,NAME,BASENAME,AREALAND" --data-urlencode "returnGeometry=false"
```

```
{"features":[{"attributes":{"GEOID":"06037","NAME":"Los Angeles County","BASENAME":"Los Angeles",
                            "AREALAND":10516107376}}]}
fields: AREALAND esriFieldTypeBigInteger ; objectIdFieldName = None
polygon (outSR=4326): MultiPolygon, 3 parts, bounds [-118.9517, 32.75, -117.6464, 34.8233]
```

**TM-11 — `objectIdFieldName` is null on this layer too**, so the county frame is bound read-only.

Envelope query against the three cuts, then a point-in-polygon clip against the county multipolygon:

```
Retail       envelope  30546  inside county  21904
Restaurants  envelope  33159  inside county  24195
Hospitality  envelope   1798  inside county   1295
no geometry: 0
TOTAL inside LA County: 47394
```

The envelope reaches Santa Catalina and San Clemente islands, which is why the clip is against the polygon
and not the box: **18,109 of 65,503 rows in the envelope are outside the county** and would have inflated
every count in the app by 38 %.

### 4.6 The derived centres — the unit of analysis, and its parameters

Projected to **EPSG:3310 (California Albers, equal-area)** before any distance or area is taken.

```
projected to EPSG:3310, n = 47394
eps=  75m min_samples=5: clusters= 2083 noise= 27352 max= 558 median=  7 | 5-20: 1936 15-40: 207 40-80:  27 >80:  6
eps= 100m min_samples=5: clusters= 2347 noise= 18294 max= 926 median=  8 | 5-20: 2026 15-40: 420 40-80:  58 >80: 14
eps= 150m min_samples=5: clusters= 1919 noise= 10210 max=1440 median= 10 | 5-20: 1498 15-40: 431 40-80: 131 >80: 53
eps= 200m min_samples=5: clusters= 1563 noise=  6337 max=3581 median= 11 | 5-20: 1122 15-40: 402 40-80: 122 >80: 72
```

**TM-12 — a derived analytical unit must print the parameters that produced it, and the parameters are a
choice, not a fact.** The sweep is shown here because a builder needs to see what moves; **the app shows
one setting and states it.** The shipped parameters are **DBSCAN, eps 150 m, min_samples 5, EPSG:3310** —
150 m being roughly a strip-centre frontage plus its parking, and the setting that yields enough peers in
the counted bands to compare against. **The sweep is not a feature.** Exposing it in the app would be a
sensitivity reading, which is a device this application is barred from; the parameters are printed in the
footer and stated once.

```
derived centres: 1919 | unclustered POIs: 10210
tenant count: min 3 median 10 mean 19.4 max 1440
  neighbourhood 5-20                 1290
  community 15-40                     426
  regional mall 40-80                 131
  above the published bands (>80)      53
  below the published bands (<5)       19
derived centres, auto/fuel-dominated (>=50% NAICS 441/447): 110
```

**The published bands overlap by design** (5–20, 15–40, 40–80), and the app draws them as **overlapping
brackets** rather than inventing disjoint cut points. A peer set is *"centres whose counted tenants fall in
the same published range as the subject"*, which needs no partition at all.

**TM-13 — the specialised-purpose exclusion, as a composition test.** With no general-merchandise codes in
the register, a power centre cannot be detected by its anchors. What can be detected is a
**motor-vehicle-and-fuel row**: **110 of 1,919** derived centres have half or more of their establishments
in NAICS 441 or 447. They are excluded from every peer set, **drawn dashed on the map rather than deleted**,
and counted in the footer.

The full histogram, which is chart B:

```
     3-4        19
     5-9       919
    10-14      371
    15-19      186
    20-24       90
    25-29       64
    30-39       86
    40-49       63
    50-59       39
    60-79       28
    80-99       14
   100-199      29
   200-1499     11
```

### 4.7 The signature loop, run end to end on real data

Subject: derived centre `921`, **Paramount, CA 90723**, 27 establishments, 7 % of them motor-vehicle or
fuel. Band: **community, 15–40 counted tenants**. Catchment: **6.0 mi straight-line buffer** — the upper
bound of the published 3–6 mile community-centre trade area, drawn and labelled as such.

```
SUBJECT id 921  n=27  (-118.15201,33.88916)  auto/fuel 7%
  tenants: Rite Aid, 7-Eleven, O'Reilly Auto Parts, Maximum Roofing Services
  catchment 6.0 mi straight-line buffer | band [15,40)
  centres in county 1919 | outside catchment 1707 | out of band 147 | auto/fuel excluded 0 | PEERS 64

  GAP LIST (29 absent categories; subject carries 10; peers carry 39)
     41 of 64   447110  Gasoline Stations with Convenience Stores
     24 of 64   446120  Cosmetics, Beauty Supplies, and Perfume Stores
     22 of 64   448120  Women's Clothing Stores
     22 of 64   443142  Electronics Stores
     21 of 64   447190  Other Gasoline Stations
     17 of 64   446130  Optical Goods Stores
     16 of 64   721110  Hotels (except Casino Hotels) and Motels
     15 of 64   441120  Used Car Dealers
     14 of 64   448210  Shoe Stores
     14 of 64   445310  Beer, Wine, and Liquor Stores
     13 of 64   446191  Food (Health) Supplement Stores
     12 of 64   448140  Family Clothing Stores

  SUBJECT ROSTER (present):
     13x 722511  Full-Service Restaurants                    (peers carrying: 63 of 64)
      3x 722515  Snack and Nonalcoholic Beverage Bars        (peers carrying: 58 of 64)
      2x 441310  Automotive Parts and Accessories Stores     (peers carrying: 39 of 64)
      2x 444130  Hardware Stores                             (peers carrying: 19 of 64)
      2x 722513  Limited-Service Restaurants                 (peers carrying: 60 of 64)
      1x 446110  Pharmacies and Drug Stores                  (peers carrying: 21 of 64)
      1x 445120  Convenience Stores                          (peers carrying: 25 of 64)
      1x 445110  Supermarkets and Other Grocery Stores       (peers carrying: 38 of 64)
      1x 442110  Furniture Stores                            (peers carrying: 14 of 64)
      1x 311811  Retail Bakeries                             (peers carrying:  9 of 64)
```

**The whole denominator is auditable in one line**: 1,919 derived centres, of which 1,707 fall outside the
catchment, 147 fall outside the band, none of the remainder is an auto-and-fuel row, leaving **64 peers**.
Every one of the 64 is on the map and clickable.

**TM-14 — the headline row is a category that is not a leasable unit, and the app must not hide it.** The
tallest bar is *Gasoline Stations with Convenience Stores*, **41 of 64** — a category a landlord cannot
lease into a vacant inline unit. This is a real property of a derived cluster: it is a **commercial
district**, not a site plan, so its roster contains freestanding uses. **Filtering the category out would
be editing the evidence.** The app instead marks such rows *"not an inline unit"* in the gap list and
leaves them in the count, and the subsector chart gives the reader the one gesture that removes them
honestly — a filter they applied, visible in the chip row.

Chart C for the same run:

```
== peer-set roster composition by NAICS 3-digit subsector ==
  722    812  56.8%  Food services & drinking places
  445    121   8.5%  Food & beverage stores
  441    100   7.0%  Motor vehicle & parts
  447     97   6.8%  Gasoline stations
  446     94   6.6%  Health & personal care
  448     82   5.7%  Clothing & accessories
  444     37   2.6%  Building material & garden
  443     27   1.9%  Electronics & appliance
  442     25   1.7%  Furniture & home furnishings
  721     23   1.6%  Accommodation
  311     11   0.8%  Bakeries (mfg-coded retail)
  peer establishments total: 1429 across 64 peer centres
```

### 4.8 The demand context — the tract frame, and the apportionment

**TM-15 — four layers on one service are all named `Census Tracts` and all return the same count.**

```bash
for L in 0 4 7 10; do curl -s "$TIG/Tracts_Blocks/MapServer/$L?f=json"; \
  curl -s -G "$TIG/Tracts_Blocks/MapServer/$L/query" --data-urlencode "where=STATE='06'" \
    --data-urlencode "returnCountOnly=true"; done
```

```
layer 0   Census Tracts | max 100000 | oidFieldName None | CA count {"count":9129}
layer 4   Census Tracts | max 100000 | oidFieldName None | CA count {"count":9129}
layer 7   Census Tracts | max 100000 | oidFieldName None | CA count {"count":9129}
layer 10  Census Tracts | max 100000 | oidFieldName None | CA count {"count":9129}
```

**Nothing in the response says which vintage you bound.** The service's own layer list groups them under
`ACS 2025`, `ACS 2024` and `Census 2020` headings, but the layer documents are identical. **Bind by layer
id and state the vintage in the app**, or ship a tract frame whose year you cannot name. This app binds
**layer 0** and states *"Census 2020 tract geometry"*.

**TM-16 — a field's declared type is not stable across probe dates, and the older record is the trap.**
The shared California record carries `AREALAND` and `AREAWATER` on these two services as
`esriFieldTypeString`, with the string-typed-number workaround written against them. **Probed today, both
read `esriFieldTypeBigInteger`:**

```bash
curl -s "$TIG/Tracts_Blocks/MapServer/0?f=json"      # name= Census Tracts | AREALAND= esriFieldTypeBigInteger | AREAWATER= esriFieldTypeBigInteger | oidFieldName= None
curl -s "$TIG/State_County/MapServer/1?f=json"       # name= Counties      | AREALAND= esriFieldTypeBigInteger | AREAWATER= esriFieldTypeBigInteger | oidFieldName= None
```

**The type changed under the recipes that recorded it.** A cast written for a String column against a
BigInteger one is at best redundant and at worst an error; a parse written for BigInteger against a String
column returns `NaN` into an area denominator. **Read the type on every build rather than inheriting it**,
and assert it — which is why the build script in §5.1 asserts field types before it uses a column, and why
this recipe re-probed a row it could have copied.

```bash
curl -s -G "$TIG/Tracts_Blocks/MapServer/0/query" --data-urlencode "where=STATE='06' AND COUNTY='037'" \
  --data-urlencode "outFields=GEOID,NAME,AREALAND,AREAWATER" --data-urlencode "outSR=4326" --data-urlencode "f=geojson"
```

```
HTTP 200 12729811B
features: 2498
sample props: {'GEOID': '06037432300', 'NAME': 'Census Tract 4323', 'AREALAND': 1962983, 'AREAWATER': 24156}
```

**TM-17 — the household table is keyless, bulk, and unfetchable from a browser.**

```bash
curl -s -D - -o /dev/null -H "Origin: http://localhost:8044" -r 0-100 \
  "https://www2.census.gov/programs-surveys/acs/summary_file/2023/table-based-SF/data/5YRData/acsdt5y2023-b19001.dat"
```

```
HTTP/1.1 206 Partial Content
Content-Length: 101
                       <-- NO Access-Control-Allow-Origin header of any kind
```

```
full download: HTTP 200  68,859,942 bytes
GEO_ID|B19001_E001|B19001_M001|B19001_E002|...|B19001_E017|B19001_M017
0100000US|127482865|208633|6214601|26414|...
CA tract rows        = 9129
LA County tract rows = 2498
LA tracts in bulk ACS B19001: 2498 | negative sentinels: 0 | tracts with 0 households: 29
```

**Keyless, reachable, and unfetchable from a browser** — so it is **baked at build time and named as
baked**, never a live bind. Two further facts the app carries: this table carries **no negative sentinels**
in the demonstration county, and **29 tracts report zero households** — a real zero denominator that is
rendered rather than divided by.

**Only `B19001_E001`, the household total, is used.** The sixteen income buckets are read and discarded:
a bucketed household-income histogram is a device owned by the built site-scoring sibling in this product
family, and this app's demographic read is a **count**, not a distribution.

**TM-18 — areal apportionment, measured again on this catchment.**

```
catchment: 6.0 mi straight-line buffer, EPSG:3310, area 292.45 km2
tracts touching the catchment      : 269
  wholly inside                    : 201
  partially inside                 : 68
whole-tract households (the error) : 346,905
areally apportioned households     : 300,541
overstatement of whole-tract count : +15.4%
```

**Sixty-eight of 269 tracts contribute partially**, and counting them whole overstates the catchment's
households by **46,364**. The app computes by intersection in EPSG:3310 and **prints the whole-tract figure
beside it as the error it is** — one line beside the demand block, never a device.

**TM-19 — the published demand multiplier stops at the census region, and a named series can fail inside a
successful response.**

```bash
curl -s -X POST "https://api.bls.gov/publicAPI/v2/timeseries/data/" -H "Content-Type: application/json" \
  -d '{"seriesid":[...],"startyear":"2024","endyear":"2024"}'
```

```
status: REQUEST_SUCCEEDED | message: ['Series does not exist for Series CXUHOUSFURNLB1105M',
                                      'No Data Available for Series CXUGASOILLB1105M Year: 2024']
  CXUTOTALEXPLB1105M     2024 92625     Average annual expenditures, US West region
  CXUFOODHOMELB1105M     2024  7112     Food at home
  CXUFOODAWAYLB1105M     2024  4634     Food away from home
  CXUAPPARELLB1105M      2024  2137     Apparel and services
  CXUPERSCARELB1105M     2024  1184     Personal care products and services
  CXUALCBEVGLB1105M      2024   731     Alcoholic beverages
  CXUHOUSFURNLB1105M     -    NO DATA
  CXUGASOILLB1105M       -    NO DATA
```

The series catalogue confirms the geography ceiling:

```bash
curl -s -A "..." "https://download.bls.gov/pub/time.series/cx/cx.demographics"   # HTTP 200, 861 B
```

```
LB11    Region of residence
  CXUAPPARELLB1101M  Apparel and services by Census Region: All Consumer Units
  CXUAPPARELLB1102M  ... northeast
  CXUAPPARELLB1103M  ... midwest
  CXUAPPARELLB1104M  ... south
  CXUAPPARELLB1105M  ... west            <-- the finest geography in the public API
```

**There is no county, metropolitan or tract series in the public API — the region is the floor.** That is
why this figure is displayed as a labelled published multiplier at its own geography and is **never
multiplied by the household count**. And a `REQUEST_SUCCEEDED` envelope carries per-series failures in a
`message` array: **assert per series, not per request**, or an empty lane renders as a zero.

### 4.9 The lanes that are closed, re-confirmed on this date

```bash
curl -s -D - "https://api.census.gov/data/2023/acs/acs5?get=NAME,B19001_001E&for=tract:*&in=state:06&in=county:037"
curl -s -o /dev/null -w "%{http_code} %{size_download}B %{content_type}\n" "https://data.ca.gov/api/3/action/package_search?q=taxable+sales"
curl -s -o /dev/null -w "%{http_code} | %{errormsg}\n" "https://data.geods.ac.uk/dataset/retailcentres"
```

```
ACS 5-year API           HTTP/1.1 302
                         Location: https://api.census.gov/data/missing_key.html
                         Content-Length: 0

data.ca.gov CKAN         403 17B text/plain          <-- CDTFA taxable sales sits behind this
retail-centre boundaries HTTP 000 | Failed to connect to data.geods.ac.uk port 443 after 21024 ms
```

**TM-20 — three closed doors, three different design consequences.** The demand API is **key-gated**, so
the household figure comes from the bulk file. The state open-data portal answers **403 with a 17-byte
body** to a server-side fetch — this is policy, not an outage — and the only public California retail-
receipts source sits behind it, which is why this app computes **no leakage, no surplus and no sales
forecast**. And the one published American retail-centre boundary set **refuses the connection outright**,
which is why the centre is constructed here by the published method rather than bound as a file. That
boundary set is in any case derived from the same licensed places vendor as the bound register, and **an
open licence on a vendor-derived product does not make the product un-derived**.

### 4.10 CORS, probed with an `Origin` header

```bash
curl -s -D - -o /dev/null -H "Origin: http://localhost:8044" "<url>"
```

```
Cal OES establishment register  HTTP/1.1 200 OK   Access-Control-Allow-Origin: *
TIGERweb (tracts, counties)     HTTP/1.1 200      Access-Control-Allow-Origin: http://localhost:8044
BLS public API v2               HTTP/1.1 200 OK   Access-Control-Allow-Origin: *
www2.census.gov (bulk ACS)      HTTP/1.1 206      (no Access-Control-Allow-Origin header at all)
```

**TM-21 — three of the four bound hosts are browser-direct and the fourth is not, and the difference is
architectural.** The hosted ArcGIS Online org and the BLS API return `*`; the on-premises census server
**reflects** the request Origin; and the bulk file server sends nothing, so the app stays a static bundle
with **one build-time bake** rather than a proxy. That is also the better answer against this category's
sovereignty constraint: the household table is downloaded once and deployed inside the customer's
perimeter.

### 4.11 The basemap, asserted as a behaviour rather than as a URL

```bash
curl -s "https://tiles.openfreemap.org/styles/positron"
```

```
HTTP 200 25153B application/json
style version 8 | 55 layers
  source ne2_shaded  -> https://tiles.openfreemap.org/natural_earth/ne2sr/{z}/{x}/{y}.png
  source openmaptiles-> https://tiles.openfreemap.org/planet
  glyphs             -> https://tiles.openfreemap.org/fonts/{fontstack}/{range}.pbf
  sprite             -> https://tiles.openfreemap.org/sprites/ofm_f384/ofm
delegated hosts: ['tiles.openfreemap.org']
any '?key=' or 'apikey=' in the style document: False

https://tiles.openfreemap.org/styles/dark   HTTP 200 20959B | 47 layers
delegated hosts: ['tiles.openfreemap.org'] | background paint: {'background-color': 'rgb(12,12,12)'}
```

The two-tile differ test, run as the app calls it:

```
openfreemap planet vector z12   A[200|120853|application/vnd.mapbox-vector-tile] md5 7269304d74fa
                                B[200|112305|application/vnd.mapbox-vector-tile] md5 665c5877b9ef  => differ -> real
openfreemap ne2 raster          A[200|121038|image/png] md5 739b253f15d2
                                B[200|257875|image/png] md5 73c963e45796         => differ -> real
carto rastertiles light_all     A[200| 26754|image/png] md5 2879af79c432
                                B[200| 25995|image/png] md5 e5c45caabb77         => differ -> real
tile.openstreetmap.org bare UA  A[200|  6987|image/png] md5 c069a15b2cc2
                                B[200|  6987|image/png] md5 c069a15b2cc2         => IDENTICAL -> PLACEHOLDER
```

**TM-22 — the guard catches one gated host and not the other, exactly as the house rule says.** The
volunteer OSM raster host returns a **byte-identical 6,987-byte placeholder for every tile** to a bare
client and is caught. **The CARTO raster CDN passes the differ test while every tile carries an
"API KEY REQUIRED" watermark composited over real map data** — no automated check in the set can see it,
and only a human looking at one tile can. Both are on the deny-list; **the bound basemap is the
OpenFreeMap vector pair, keyless end to end**, with the style parsed and every host it delegates to
verified keyless.

### 4.12 Theme contrast, measured

```bash
python contrast.py     # WCAG 2.x relative luminance, every token against both surfaces, both modes
```

```
token                              L/app  L/panel   D/app  D/panel
body text                          16.32    17.49   15.43    14.10
muted / secondary text              7.10     7.61    7.41     6.77
primary accent (peer bar)           6.96     7.46    7.97     7.29
carried here (success)              6.45     6.91    8.85     8.09
THE GAP (warning)                   6.07     6.51    8.43     7.70
blocked by covenant (danger)        6.82     7.31    7.19     6.57
derived cluster (info)              7.83     8.39    8.25     7.54
example covenant list               6.89     7.39    9.19     8.40
quarantined (unused columns)        7.05     7.55    8.88     8.12
empty lane / licensed               7.05     7.55    8.88     8.12

lowest measurement in the set: 6.07:1
```

**Forty measurements, all above 4.5:1, in both modes.**

### 4.13 The trap index

| # | Trap | Where |
|---|---|---|
| TM-1 | The service is named `Retail`; the layer is `CA_051220_WeeklyPatterns`. Bind by reading the layer | §4.1 |
| TM-2 | OID is **`OBJECTID_1`**; the column literally named `OBJECTID` is a **decoy** holding unrelated values. `objectIdFieldName` is null → read-only | §4.1 |
| TM-3 | `naics_code` is **String**-typed; the bare comparison and the cast agree **only because every code is six characters** | §4.1 |
| TM-4 | `returnIdsOnly` + `resultRecordCount` **creates** the truncation — the unbounded ids call returns all 82,905 | §4.2 |
| TM-5 | The **whole** register is `data_version` `20200506`, not merely its visit columns | §4.2 |
| TM-6 | `Retail` + `Restaurants` + `Hospitality` are **one layer sliced three ways**; agreement between them is never corroboration | §4.2 |
| TM-7 | `Big_Box_Grocery_Stores`: city column is **`City_1`**, `maxRecordCount` **1000**. `CA_GasStations` declares its **2018** vintage only inside its layer name | §4.2 |
| TM-8 | **`brands` is populated on 26.7 % of rows** — a chain-presence read reports absence as fact three times in four | §4.3 |
| TM-9 | Probed for duplicate rows before reporting a count: **zero duplicate place ids**, five real coordinate collisions | §4.3 |
| TM-10 | **The register covers 8 of the 12 retail subsectors.** NAICS 451, 452, 453 and 454 are absent — no department stores, warehouse clubs, supercentres, sporting goods, pet or office supply. **A category the register cannot see cannot be a gap** | §4.4 |
| TM-11 | `objectIdFieldName` is null on the TIGERweb county layer as well — bind read-only | §4.5 |
| TM-12 | A derived analytical unit must **print the parameters that produced it**; the parameter sweep is a build artifact, never a feature | §4.6 |
| TM-13 | With no general-merchandise codes, the specialised-purpose exclusion cannot be an anchor test — it is a **composition test**, and it removes **110 of 1,919** centres | §4.6 |
| TM-14 | The tallest gap bar can be a category that is **not a leasable inline unit**. Mark it; never filter it out silently | §4.7 |
| TM-15 | **Four layers on one service are all named `Census Tracts` and all return 9,129 for California.** Nothing in the response says which vintage you bound | §4.8 |
| TM-16 | **A field's declared type is not stable across probe dates.** `AREALAND` is recorded as String in this library and reads **BigInteger** on both TIGERweb layers today. Assert types on every build; never inherit them | §4.8 |
| TM-17 | `www2.census.gov` sends **no `Access-Control-Allow-Origin` header at all** — keyless, reachable, unfetchable from a browser. **Bake at build time.** 29 demo-county tracts report **0 households** | §4.8 |
| TM-18 | Areal apportionment measured again: **269 tracts, 68 partial, +15.4 %** (346,905 whole-tract against 300,541 apportioned) | §4.8 |
| TM-19 | The published expenditure API's **finest geography is the census region**; and a named series fails **inside a `REQUEST_SUCCEEDED` envelope** — assert per series | §4.8 |
| TM-20 | Three closed doors: the demand API **302s to `missing_key.html`** with an empty body; the state portal answers **403 / 17 bytes**; the published retail-centre boundary host **refuses the connection** | §4.9 |
| TM-21 | CORS: hosted ArcGIS Online and the BLS API return `*`; the on-premises census server **reflects** the Origin; the bulk file server sends nothing | §4.10 |
| TM-22 | The two-tile differ test catches the volunteer OSM host's **byte-identical 6,987-byte placeholder** and **does not catch** the watermarked CARTO raster CDN, which serves differing tiles. Only a human eye catches that one | §4.11 |

---

## 5. Build steps

**This recipe targets the React `<StrataApp config={AppLayout}>` path, not a pure-JSON `AppLayout`.**
The reason is specific and load-bearing, and it is stated first because it changes how everything else is
authored.

> **The signature brush cannot be authored in JSON today, and neither can the chart data.** The
> `brush` and `rangeSelect` triggers are declared in the trigger type and routed by the bus, but **no
> shipped widget emits them** — the underlying chart component exposes a range brush as an `onRange`
> callback and neither `ChartPanel` nor `CartoPanel` wires it to the bus, so a
> `{ trigger: "brush", action: "filter" }` connection compiles and then never fires. Separately,
> `chart.props.onQueryData` is a **function**, and the presence chart's data is a cross-tab that no
> shipped widget publishes. A function cannot live in a JSON file, so the `AppLayout` is authored as a
> **TypeScript object**. This is the same pattern the shipped registry already uses for `near-me`'s
> required `onSearch` and `card`'s `onClick`. **Both gaps are recorded in §7.**
>
> **And the loop is expressed in the gesture that does work.** Every brushable class in this app is a
> **published band or a published subsector**, not a free numeric range, so the gesture is a
> **`categorySelect` on a named class** — which the shipped `chart` and `carto` widgets emit today. That
> is not a workaround dressed up as a virtue: a free range brush would invite the reader to draw a band
> the standard does not publish, and the whole defence of this product is that its bands are published.

### 5.0 Scaffold

```bash
/new-app tenant-mix-catchment        # or: pnpm create, then copy recipes/mapviewer/ as the shape
cd apps/tenant-mix-catchment
pnpm install
```

### 5.1 The build script — `build-centres.mjs`

Run once, before the app builds. **It is the only place the register is read in bulk**, and it produces
two artifacts that ship with the app. It writes its own parameters into the output so the app can print
them (TM-12).

1. **Fetch the county frame.** `TIGERweb/State_County/MapServer/1`, `where=GEOID='06037'`,
   `returnGeometry=true`, `outSR=4326`. Bind read-only — `objectIdFieldName` is null (TM-11).
2. **Fetch the three register cuts** inside the county **envelope**, paging with `resultOffset` at
   **2,000** (`maxRecordCount`), `outFields` restricted to the ten-field allow-list of §3.3.
   **Never `outFields=*`**, and never `returnIdsOnly` with a `resultRecordCount` (TM-4).
3. **Clip to the county polygon, not the envelope.** 65,503 rows in the envelope, **47,394 inside the
   polygon** — the islands are why (§4.5).
4. **Assert the register and the frame before using them.** `data_version` must be a single distinct
   value (TM-5); the place-id count must equal the row count (TM-9); every `naics_code` must be six
   characters (TM-3); and **every field type the build reads is asserted against the live layer document**,
   never inherited from this recipe — `AREALAND` changed type under the records that carried it (TM-16).
   Any assertion failing stops the build with the literal counts, rather than shipping a quiet change.
5. **Project to EPSG:3310** and cluster: **DBSCAN, eps 150 m, min_samples 5**. Never cluster in degrees —
   an epsilon in degrees is a function of latitude.
6. **Write `centres.geojson`** — 1,919 features carrying `centre_id`, `n_establishments`, `band` (the
   published range label, or *"above the published bands"* / *"below the published bands"*),
   `naics_present` (a delimited list of the six-digit codes), the eleven `subsector_*` counts,
   `auto_fuel_share`, `is_auto_row`, `city`, and a `params` block with the algorithm, epsilon, minimum
   samples and the projection.
7. **Bake the household table.** Download `acsdt5y2023-b19001.dat` and write out **only `GEO_ID` and
   `B19001_E001`** for the 2,498 demonstration-county tracts. This is a build-time bake because the host
   sends no CORS header (TM-17); the sixteen income buckets are read and discarded, deliberately (§4.8).
8. **Do not write the vendor place ids into any artifact** (§3.3). They exist inside this script, for the
   duplicate check, and nowhere else.

### 5.2 `layers.json` — the map spec

Everything EPSG:4326; every URL from §3.1; every field name from §4. Basemap keyless and vector-first.

1. `spatialReference: { wkid: 4326 }`; `initialState.viewpoint.targetGeometry` framed on the
   demonstration county — an app that opens on the whole state opens on a view where its own unit of
   analysis is a smear.
2. `baseMap` → **OSM Gray** (`vt-gray`, `https://tiles.versatiles.org/assets/styles/gray/style.json`) as an
   ESRI `VectorTileLayer` with `styleUrl`; the dark pair (`vt-gray-dark`) is named on `theme.basemap` /
   `mapControls.basemap.theme` and the swap is left to the theme (§2.4). The faint catchment fill and the
   peer dots read on this quiet ground; on OpenStreetMap they drown.
3. **`centres`** — `layerType: "GeoJSON"`, `source.kind: "geojson"`, `data` from `centres.geojson`.
   `drawingInfo` is a `uniqueValue` renderer on a computed `role` field (`subject` · `peer` · `context` ·
   `excluded-auto-row`) per the §2.4 symbol table, with `esriSMSCircle` throughout and the subject
   **unfilled**. `mix-run` drives `role` through `store.setDefinition`.
4. **`catchment`** — `layerType: "GeoJSON"` with an empty `FeatureCollection` as its authored `data`; the
   ring is written into the store by `mix-run` when a subject is picked. `esriSFS` at alpha 28, **dashed**.
5. **`establishments-retail` · `-restaurants` · `-hospitality`** — `layerType: "ArcGISFeatureLayer"`,
   `source.kind: "arcgis-feature"`, **`visibility:false`**. They light up when the reader opens a category,
   so an unbrushed map is a basemap and a set of centres, not 47,394 dots.
6. **`tracts`** — `layerType: "ArcGISFeatureLayer"` on `Tracts_Blocks/MapServer/**0**`,
   **`visibility:false`**, drawn only when the demand block is expanded. Bind by **layer id** and put
   *"Census 2020 tract geometry"* in the title, because four layers on that service are indistinguishable
   in their own metadata (TM-15).
7. `layerDefinition.fields` on every establishment layer lists **only** the ten fields in §3.3. This is
   the allow-list and it is what keeps `phone_number`, the vendor place ids, the decoy `OBJECTID` and the
   21 quarantined visit columns out of every request.
8. `popupInfo` per layer, genuine ESRI `popupInfo`. The `centres` popup opens with the literal words
   **"Derived cluster — not a property"**, then the counted tenants, the published band, the city and the
   clustering parameters. The establishment popup carries `location_name`, `sub_category`, `naics_code`,
   `street_address`, `city` and **`data_version` rendered as "register observed 2020-05-06"** — never a
   timestamp derived from `editingInfo`.

### 5.3 The `mix-run` widget

One bespoke component, registered under the freestyle charter
([`recipes/COMPONENT-MANIFEST.md`](../../../../recipes/COMPONENT-MANIFEST.md) §10) with an app-local
`registry` override that honours the widget contract. **Its named fallback is `placeholder`**, so the
layout validates and renders a labelled slot if the component is absent.

It is headless — it renders one status line — and it does five things:

```ts
// 1 · THE SUBJECT, AND THE BAND IT FALLS IN
const subject = centres.find(c => c.centre_id === subjectId);
const band    = ICSC_BANDS.find(b => subject.n >= b.lo && subject.n <= b.hi);
// bands OVERLAP by publication (5-20, 15-40, 40-80). Where two contain the count, the app
// names both and the peer rule uses the range the reader selected — it never invents a cut point.

// 2 · THE CATCHMENT — ONE definition, drawn once, labelled
const radiusM = band.tradeAreaMilesUpper * 1609.344;      // 3.0 / 6.0 / 15.0 mi, published ranges
const ring    = buffer(project(subject.point, 3310), radiusM);   // @strata/processing, EQUAL-AREA
store.setGeoJson("catchment", unproject(ring, 4326));
// the label "6.0 mi straight-line buffer" is written into the header, the footer and both exports.

// 3 · THE PEER SET, WITH ITS EXCLUSIONS COUNTED
const peers = centres.filter(c =>
  c.centre_id !== subjectId &&
  within(c, ring) &&                       // outside the catchment  -> counted, drawn as context
  c.n >= band.lo && c.n <= band.hi &&      // outside the band       -> counted, drawn as context
  c.auto_fuel_share < 0.5);                // an auto-and-fuel row   -> counted, drawn DASHED (TM-13)
store.setDefinition("centres", `centre_id IN (${peers.map(p => p.centre_id).join(",")})`);
// every exclusion count reaches the footer. A denominator nobody can audit is not a denominator.

// 4 · THE CROSS-TAB — one row per category, published as this widget's output
const rows = allCategories.map(k => ({
  naics_code: k, sub_category: LABEL[k], subsector: k.slice(0, 3),
  peers_carrying: peers.filter(p => p.naics_present.includes(k)).length,
  peer_total:     peers.length,
  present_here:   subject.naics_present.includes(k) ? 1 : 0,
  subject_count:  subject.roster[k] ?? 0,
  inline_unit:    INLINE_UNIT[k],            // false for gasoline stations etc. (TM-14)
  blocked_by_covenant: covenants.has(k) ? covenants.get(k) : null,
}));
publish(rows);                               // -> recordsChange -> every consumer via fromWidget

// 5 · THE DEMAND CONTEXT — AREALLY APPORTIONED, AND THE ERROR PRINTED BESIDE IT
let apportioned = 0, whole = 0, partial = 0;
for (const t of tractsIntersecting(ring)) {
  const frac = area(intersect(t.geom3310, ring)) / area(t.geom3310);   // EPSG:3310, never degrees
  apportioned += t.households * frac;  whole += t.households;
  if (frac <= 0.999) partial++;
}
// renders: "300,541 households, areally apportioned across 269 tracts (68 partial).
//           Whole-tract counting gives 346,905, +15.4 %."
// and NEVER multiplies that figure by the published regional expenditure beside it.
```

**Three rules the component enforces that are not optional.** Every geometry operation happens in
**EPSG:3310** and is unprojected only to draw. **The exclusion counts are published with the peer set**, so
the footer can state *"1,919 centres · 1,707 outside the catchment · 147 outside the band · 0 auto-and-fuel
rows · 64 peers"*. And **a category the register does not carry never appears in `rows`** — the vocabulary
statement in the left rail is what tells the reader it exists at all (TM-10).

### 5.4 The covenant lane

A `button` opens a file input wired to a **`FileDataSource`** (`parseCsv`) registered on the app's
`DataSourceManager`. The CSV is two columns — `naics_code` and `covenant` (a free-text instrument name).
`mix-run` reads the source, sets `blocked_by_covenant` on the matching rows, strikes them from the gap
table, and updates the count line.

**The lane ships empty.** With nothing loaded it reads *"No covenant list loaded. 0 of 15 categories
removed."* A worked example CSV ships in the recipe folder; when it is loaded, every affected row and the
count line carry the `--strata-example` token and the words **"example input — not data about this
centre"**. **Nothing here posts anywhere**: the covenant list is session state and clears on reload.

### 5.5 Wiring, in the order that makes the app alive on the first run

1. Author the eleven `connections` of §2.6 on the `AppLayout`. `<StrataApp>` builds the bus and wires them
   at mount.
2. Bind `bands` (`carto`) by **`layerId: "centres"`** so it cross-filters with no wiring at all, and bind
   `gaps`, `roster`, `presence` and `mix` with **`dataSource.fromWidget: "mix-run"`**.
3. **Do not wire map `extentChange` to anything.** §2.6 says why, and a reviewer who adds it back has
   changed what the app claims.
4. Give the `theme-switch` `initial: "light"` so it agrees with `theme.mode` at load and the authored
   basemap survives first paint.
5. Set the gap table's default sort to `sub_category` ascending. The bars are longest-first; the list is
   alphabetical; neither prints a rank numeral (§2.8).

### 5.6 The exports

Two, and neither is a composed document (§2.5).

- **The gap table's own CSV**, through `data-actions` → `export`. Its header block carries the subject, the
  band with its published range, **the catchment definition in words**, the peer denominator with its
  exclusion counts, the register date, the clustering parameters, the 51-category vocabulary statement,
  and the scope line.
- **The map, through `print`**, PNG or PDF, with the same block stamped on it.

**Every export carries the same five permanent statements as the screen.** An export that says less than
the screen is the defect this rule exists to prevent.

---

## 6. Verify the app

Beyond the standard build gate. **Each row states what a reader would see if it failed**, because a
comparison app that fails silently is worse than one that does not run.

### 6.1 The signature loop

| # | Check | Pass condition | Failure signature |
|---|---|---|---|
| 1 | Click derived centre `921` (Paramount, 90723) on the map | The catchment ring draws, the header fills in *community 15–40* and *6.0 mi straight-line buffer*, and the presence bars paint within one run | A board that looks populated before a subject exists |
| 2 | Read the peer denominator | The footer states **64 peers**, with **1,919 · 1,707 outside the catchment · 147 outside the band · 0 auto-and-fuel rows** | An `n of N` whose N cannot be reconstructed |
| 3 | Read the top gap | *Gasoline Stations with Convenience Stores — 41 of 64*, marked **not an inline unit**; then *Cosmetics, Beauty Supplies and Perfume Stores — 24 of 64* | A gap list quietly filtered to the flattering rows |
| 4 | Brush a presence band on chart A | The map filters to the peer centres carrying those categories through a real `definitionExpression`, chart C narrows, and the gap list rescopes | A chart that highlights but does not filter |
| 5 | Stack a second filter from chart C | Both filters appear as removable chips in the footer with a **Clear all** | Filters that replace each other rather than stacking |
| 6 | Click a gap row | Every peer centre carrying that category flashes and the map frames them. Click again and the selection **releases** — highlight cleared, popup closed | A count the reader has to take on trust |
| 7 | Pick a published band in the `carto` panel | The **peer set itself** rescopes and the footer denominator changes visibly in the same frame | A denominator that changes without saying so |
| 8 | Pan and zoom the map | **Nothing recomputes.** The peer set, the denominator and every bar are unchanged | A denominator that is a function of the scroll wheel |

### 6.2 Honesty — the checks this product exists for

| # | Check | Pass condition |
|---|---|---|
| 9 | **The vocabulary statement is always visible** | *"8 of 12 retail subsectors; NAICS 451, 452, 453 and 454 are not in the register"* renders in the left rail on every screen, including before a subject is picked. **This is the most important test in the suite** — without it an invisible category reads as an absent one (TM-10) |
| 10 | **The register date is on the face of the app** | *"Establishment register observed 2020-05-06"* appears in the notice bar, in every popup, in the CSV header and on the printed map. No screen states or implies who trades today |
| 11 | **The catchment says what it is** | The literal words **"straight-line buffer"** appear in the header, the footer and both exports, with the published trade-area range beside them. **No second definition is offered anywhere** — no tabs, no bench, no spread band |
| 12 | **A count is never a percentage** | Search the DOM and both exports for `%` beside a peer count. The only permitted percentages are the subsector mix in chart C and the whole-tract overstatement figure, and neither is a peer-presence reading |
| 13 | **The excluded centres are drawn** | The 147 out-of-band and the auto-and-fuel exclusions render as context and dashed respectively — **never deleted from the map**, because a denominator nobody can see is not auditable |
| 14 | **The proxy band is labelled** | The band chart carries *"counted establishments — a proxy for the published tenant-count bands"* and the standard's own caveat that its criteria are *"only typical of general features"* |
| 15 | **The derived-cluster statement survives everything** | *"A centre here is a derived cluster of establishments, not a property"* is in the notice bar and opens every centre popup. It is never dismissible and never abbreviated |
| 16 | **The clustering parameters are on screen** | *DBSCAN, eps 150 m, min_samples 5, EPSG:3310* in the footer and in both exports. **No parameter sweep, no sensitivity reading and no alternative setting is offered** (TM-12) |
| 17 | **The empty lanes say they are empty** | Search the app for a square-foot figure, a rent, a yield, a value, a footfall count and a sales forecast. **Zero hits.** The GLA and rent lanes render their citation, not a blank |
| 18 | **The quarantine is visible** | The 21 visit columns are named with their date span in the footer, and the network tab shows **none of them ever requested** |
| 19 | **The covenant lane is honest in both states** | Unloaded it reads *"0 of 15 categories removed"*; loaded with the example it badges every affected row **example input — not data about this centre** |
| 20 | **No identity field anywhere** | Search the DOM, the CSV and the printed map for `phone_number`, `safegraph_place_id`, `parent_safegraph_place_id` and `OBJECTID`. **Zero hits.** Confirm the network tab shows no `outFields=*` |
| 21 | **A dead source fails loudly** | Point one bound layer at an unreachable host. It renders *"the source did not answer"* as its own visible state — **not as an empty chart and not as a zero count** |

### 6.3 Data correctness

| # | Check | Pass condition |
|---|---|---|
| 22 | The object id is read, not assumed | Selections and joins use `OBJECTID_1`. Deliberately select on `OBJECTID` in a scratch build and confirm it lands on the wrong feature — that is the trap this test protects (TM-2) |
| 23 | The industry code is matched, never compared | Every query on `naics_code` uses `=` or `LIKE '<prefix>%'`. **No numeric comparison and no `orderBy` on that field anywhere** (TM-3) |
| 24 | The clip is against the polygon | The demonstration county holds **47,394** establishments, not the 65,503 in its envelope (§4.5) |
| 25 | The register assertions run in the build | Change `data_version` expectations in a scratch build and confirm the build **stops with literal counts** rather than shipping (TM-5, TM-9) |
| 26 | The band reproduces | 1,919 derived centres · 1,498 in 5–20 · 431 in 15–40 · 131 in 40–80 · 53 above · 19 below · **110 auto-and-fuel rows excluded** (§4.6) |
| 27 | The demonstration run reproduces exactly | Subject `921`: 27 establishments, 64 peers, **41 of 64** gasoline with convenience, **24 of 64** cosmetics, 15 absent categories, 10 present (§4.7) |
| 28 | Apportionment is equal-area | Re-run in the app: **269 tracts, 201 whole, 68 partial, 300,541 apportioned against 346,905 whole-tract, +15.4 %**. A degree-space computation gives a different answer and fails (TM-18) |
| 29 | Zero households is rendered, never divided by | The 29 demonstration-county tracts reporting **0 households** appear as zero, and no per-household figure is computed anywhere (TM-17) |
| 30 | The tract frame is named | The demand block states **"2,498 Los Angeles County tracts of 9,129 statewide, Census 2020 tract geometry, ACS 2023 5-year"** (TM-15) |
| 31 | The multiplier is never multiplied | The published West-region figures render as a labelled list. **No product of a household count and an expenditure figure exists anywhere in the app or the export** (TM-19) |
| 32 | Per-series failure is surfaced | Request a series known to return `No Data Available`. Its row renders **empty with its citation**, never as `0` or `$0` (TM-19) |
| 33 | The cross-checks are never merged | The big-box and gas-station layers appear only as a labelled overlay, and no roster, band or peer count changes when they are toggled (TM-7) |

### 6.4 Design, theme and accessibility

| # | Check | Pass condition |
|---|---|---|
| 34 | The app opens on a view where its signature is visible | **Confirmed by screenshot, not by reasoning.** The initial extent frames the demonstration county and the chart rail is populated the moment a subject exists |
| 35 | The signature accent reads at a glance | A tall bar with no *carried here* marker is distinguishable from a tall bar with one, **in grayscale print and at the `prefers-reduced-motion` setting** — the marker is a shape, not a hue |
| 36 | Contrast, measured | The §4.12 script re-run against the shipped tokens: **40 measurements, all ≥ 4.5:1, in both modes** |
| 37 | Both panels resize | From the pointer **and** the keyboard (`←`/`→`, `Shift` for a bigger step), down to their floor and no further. No `resizable:false` anywhere |
| 38 | `responsive.small` | At phone width the row collapses to a column in the order **chart rail → gap list → map**, and nothing is lost |
| 39 | One map control cluster | The standard map controls: zoom in · zoom out · home \| layers · basemap · legend · full screen, top-right; one drawer at a time, **resizable** by its edge grip (260–520 px); MapLibre's own zoom suppressed. `L`/`B`/`G`/`F` work; `Esc` unwinds one level at a time — popup → drawer → the app's chain |
| 40 | The legend filters rather than fades | Click hides, shift-click isolates, `Esc` clears, counts keep their denominators, and it writes a real `definitionExpression` |
| 41 | The basemap follows the theme | Toggling light↔dark swaps OSM Gray ↔ OSM Gray Dark; the authored basemap survives first paint; an explicit pick outranks the theme thereafter |
| 42 | **No KPI strip** | No `kpi`, `gauge`, `sparkline` or `stacked-bar` widget exists in the tree. Every count is printed on the thing it describes |
| 43 | **English only** | No `lang-switch` in the tree, no `I18nProvider` locale, no RTL mirroring, no bilingual alias, label, caption, chip or export string anywhere. **Check the basemap too** — a style that renders German or French exonyms breaks the language boundary as surely as a widget would |
| 44 | Eleven connections fire | Verified by interaction, not by counting entries in the config |

### 6.5 Sovereignty

| # | Check | Pass condition |
|---|---|---|
| 45 | Keyless throughout | The network tab shows **no API key, no token, no `Authorization` header** on any request |
| 46 | The basemap is keyless as a behaviour | Two different tiles differ in bytes; the style parses; every host it delegates to is keyless. Run it in the **live** suite over every basemap the app offers, **and look at one tile** — a watermark composited over real map data defeats every automated check (TM-22) |
| 47 | No external service beyond the named sources | No geocoder, no routing engine, no tile provider outside the keyless catalog (the app's pair is VersaTiles). Every host is one named in §3.1 |
| 48 | The bake is a bake | The household table is a file in the bundle. The network tab shows **no request to `www2.census.gov` at runtime** (TM-17) |
| 49 | Read-only | No `applyEdits`, no POST to any feature service. The covenant CSV is parsed in the browser and never leaves it. The app runs identically on Strata Serve and on ArcGIS **because it writes to neither** |
| 50 | CORS holds from a browser | Every runtime-bound service answers from the app's own Origin with no proxy (TM-21) |

---

## 7. Harvest gaps into `strata/docs/troubleshooting.md`

Eleven entries. Each names its section, and each is a rule a future recipe can apply without re-deriving
it.

| # | Entry | Section |
|---|---|---|
| 1 | **A public register can be a partial cut of its own sector, and the missing part can be the part that matters.** California's open points-of-interest register carries **8 of the 12** three-digit retail subsectors — 441 through 448 — and omits **451, 452, 453 and 454** entirely: no department stores, warehouse clubs, supercentres, sporting goods, book stores, office supply, pet supply or florists. Nothing in the service metadata says so; it is visible only in a `groupByFieldsForStatistics` over the classification field. **Any app that reports an absence must first publish the vocabulary it can see**, or an invisible category reads as an absent one — and in a tenant-mix read the missing subsector is precisely the anchor category the published centre definitions turn on. | **§3 · Field semantics** |
| 2 | **Four layers on one MapServer can share a name, a field list and a row count, and differ only in vintage.** Census TIGERweb's `Tracts_Blocks/MapServer` serves `Census Tracts` at ids **0, 4, 7 and 10**, each returning **9,129** for California, each with `objectIdFieldName: null`. The service's layer list groups them under `ACS 2025` / `ACS 2024` / `Census 2020` headings; the **layer documents are indistinguishable**. **Bind by layer id, state the vintage in the app, and never let a response you cannot date reach a figure you publish.** | **§1 · Identity** |
| 3 | **A field's declared type is not stable across probe dates, and an inherited type is a trap.** TIGERweb's `AREALAND` and `AREAWATER` are recorded in this library as `esriFieldTypeString`, with a string-typed-number workaround written against them; probed on 2026-09-03 both read `esriFieldTypeBigInteger` on the tracts layer and the counties layer alike. **The type changed under the recipes that recorded it.** A cast written for a String column against a BigInteger one is redundant at best; a parse written the other way returns a silent `NaN` into an area denominator. **Read and assert field types on every build rather than copying them from a catalogue** — including from this one. | **§3 · Field semantics** |
| 4 | **`returnIdsOnly` with a `resultRecordCount` *creates* the truncation it appears to report.** On a layer of 82,905 features the unbounded ids call returns **all 82,905**; the same call with `resultRecordCount=5000` returns **5,000 with `exceededTransferLimit: true`**. A build script that "pages defensively" over ids therefore does more work and risks losing rows where the plain call is complete. **Ask once, unbounded, and check the length against the count** — `maxRecordCount` governs *feature* paging, not the ids endpoint. | **§2 · Counting and paging** |
| 5 | **A String-typed code column can pass a numeric comparison for a reason that will not survive the next row.** A six-character industry code answered `naics_code > 445000` and `CAST(naics_code AS INTEGER) > 445000` with the **identical count**, because every value in the register happens to be six characters, so lexicographic order equals numeric order. **One five-character or leading-zero value breaks it with no error.** Match on `=` or `LIKE '<prefix>%'`; never compare or `orderBy` a String code as if it were a number, even when a probe says it works. | **§3 · Field semantics** |
| 6 | **A partially populated column reports absence as fact.** A brand column populated on **26.7 %** of rows will answer *"this chain is not present"* three times in four, and nothing in the response distinguishes a missing brand from an unbranded independent. **Report the populated share beside any claim built on a column, and never build an absence claim on a column below full population.** | **§3 · Field semantics** |
| 7 | **A `REQUEST_SUCCEEDED` envelope can carry per-item failures in a message array.** The BLS public API returned HTTP 200 and `"status":"REQUEST_SUCCEEDED"` while its `message` array carried `Series does not exist for Series …` and `No Data Available for Series … Year: 2024`, and the corresponding series objects came back with empty data. **Assert per item, not per request** — a client that reads the envelope renders a missing figure as `0`. | **§5 · Services and hosts** |
| 8 | **A derived analytical unit is a parameter choice, and the parameters must reach the screen.** Clustering the same 47,394 points with DBSCAN at eps 75 / 100 / 150 / 200 m gives **2,083 / 2,347 / 1,919 / 1,563** clusters and moves the count in every published size band. Where an app's unit of analysis is derived rather than published, **print the algorithm, the parameters and the projection beside the map**, recompute them at build time rather than hard-coding the output, and **do not ship the sweep** — exposing it turns a stated convention into a sensitivity reading, which is a different product. | **§4 · Geometry and measurement** |
| 9 | **Areal apportionment, measured a second time, on a different shape.** A 6-mile ring intersects **269** tracts of which **68 contribute partially**; counting them whole gives **346,905** households against **300,541** apportioned, an overstatement of **+15.4 %** (46,364 households). The first measurement in this library found +35.1 % on a different shape. **The error is not a constant, so it cannot be corrected for — it has to be computed**, in an equal-area projection, every time. | **§4 · Geometry and measurement** |
| 10 | **A keyless bulk host can send no CORS header at all, on a range request as well as a full one.** `www2.census.gov` answered a `Range` request with **206 and no `Access-Control-Allow-Origin`**, so a bulk table that is keyless, reachable and public is still **unfetchable from a browser**. This is a build-time bake, not a runtime bind, and it is strictly better against a sovereignty constraint than the live service it replaces. | **§5 · Services and hosts** |
| 11 | **Re-confirmation, with fresh bytes: the two-tile guard catches one gated host and not the other.** On 2026-09-03 `tile.openstreetmap.org` served a **byte-identical 6,987-byte** PNG for two different z/x/y to a bare client, and was caught. `a.basemaps.cartocdn.com/light_all` served **26,754 and 25,995 bytes** for two tiles — it **passes the differ test** while every tile carries an *"API KEY REQUIRED"* watermark composited over real map data. **The guard is necessary and not sufficient; keep the deny-list and keep the human looking at one tile.** OpenFreeMap Positron and Dark are clean end to end on this date: the style parses, and every host it delegates to for tiles, glyphs and sprite is `tiles.openfreemap.org`. | **§5 · Services and hosts** |

**Two core gaps recorded against the component surface, not the data.** Neither is a defect in this design;
both are why §5 targets the React path.

| Gap | State in core | This recipe's workaround |
|---|---|---|
| **`brush` / `rangeSelect` are declared and nothing emits them** | Both are in `StrataTriggerType` and `@strata/schema`'s trigger union, both are routed by `wireConnections`, and one shipped template already authors `{ trigger: "rangeSelect", action: "filter" }`. The underlying chart component exposes a range brush as an **`onRange` callback**, and neither `ChartPanel` nor `CartoPanel` wires it to the bus. **A connection using either compiles and silently never fires** | Every brushable class here is a **published band or subsector**, so the gesture is a `categorySelect` on a named class, which the shipped widgets do emit. **A recipe that authored a range brush declaratively would ship a dead rail with every non-visual test green** — which is the point worth harvesting |
| **No shipped widget publishes a cross-tab as an output source** | `carto` counts features of one layer by one field; `query` publishes the rows a where-clause returns; `kpi`/`gauge` compute one statistic. None can express *"count the distinct features, among a dynamically resolved subset, that carry each value of a multi-valued field"* | The bespoke `mix-run` widget computes it and publishes it, and every data widget consumes it with `dataSource.fromWidget`. **A candidate for core:** a `crosstab` output source taking a subset predicate, a grouping field and a presence field — a gap list, a co-occurrence table and a category-coverage matrix are the same object |

**One data gap recorded as absent, with its citation, and deliberately not worked around.** The one
published American retail-centre boundary set — the delineation this recipe cites as *method* — **refused
the connection outright** (`data.geods.ac.uk` port 443, no response in 21 s) on this date. It is in any
case derived from the same licensed places vendor as the bound register, and an open licence on a
vendor-derived product does not make the product un-derived. **The centre is therefore constructed here by
the published method and labelled derived on every screen.** Re-probe before any future recipe claims to
bind the file.

---

## 8. Sources

### 8.1 Instruments — the rules the answer is argued against

| Instrument | Where it was read | What it decides here |
|---|---|---|
| **ICSC U.S. Shopping Center Definition Standard** | `icsc.com`, read 2026-09-03 | The whole spine of the design: the **typical tenant counts** (5–20 · 15–40 · 40–80) that the counted band is drawn from, and the **published trade-area ranges** (3 mi · 3–6 mi · 5–15 mi) the single catchment is defaulted from. Its own caveat — the criteria are *"only typical of general features"* — goes on screen with the band |
| **North American Industry Classification System** | US Census and BLS references, read 2026-09-03 | The classification key. The **2022 revision restructured the retail sector and removed the store / non-store distinction**, and the bound register carries **2017-vintage** codes — so this app compares **rosters to rosters inside one register and one vintage**, which is the only sound comparison, and says so where a category name appears |
| **BLS Consumer Expenditure Surveys** | `bls.gov` tables guide and the public API, read 2026-09-03 | The published demand multiplier, and its geography ceiling. **No county or tract estimates exist**; the public API stops at the census region. Displayed at its own geography, labelled, never allocated down and never multiplied |
| **California Business and Professions Code § 16600**, and the real-property exception | `leginfo.legislature.ca.gov`, read 2026-09-03 (as amended by Stats. 2023, Ch. 828, § 1) | Why the covenant lane exists at all: outside employment, **exclusive-use and radius clauses attached to real-property leases are a recognised exception** and are commonly enforced, so an existing tenant's exclusive can void a recommended category. **Named as context, never ruled on** |
| **San Francisco Commercial Vacancy Tax (Proposition D, 3 March 2020)** | San Francisco Treasurer & Tax Collector, read 2026-09-03 | The only California instrument found that gives a vacant unit an escalating, dated cost — **$250 / $500 / $1,000 per linear foot of frontage** in successive years, in named districts, with an annual filing due even when exempt. **Named as statutory context in prose, never computed**, and it does not apply in the demonstration county |
| **The published American retail-centre delineation framework** (H3 grid over density-based clusters, network-pruned into mutually exclusive zones) | Bibliographic record and indexed dataset description; **the article page refused a server-side fetch (HTTP 403) and the dataset host refused connection (§4.9)** | **Cited as method, not bound as data.** The centre is constructed here by density-based clustering in an equal-area projection, with its parameters printed on screen |
| **RICS Red Book / IVS** | Named and applied by exclusion | This application states no opinion of value — no rent, no yield, no capital value, no achievable rent — and therefore triggers no valuation-conformance obligation. **We assemble the evidence; the valuer signs it** |
| **IFRS 16 / ASC 842** | Named and excluded | Lease accounting is where a signed lease lands; this application carries no lease term, no breakpoint and no percentage-rent provision |

### 8.2 Bound and baked sources — all keyless, all verified in §4

| Layer | URL |
|---|---|
| Establishment register — retail (82,905) | `https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/Retail/FeatureServer/0` |
| Establishment register — restaurants (85,109) | `https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/Restaurants/FeatureServer/0` |
| Establishment register — hospitality (6,922) | `https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/Hospitality/FeatureServer/0` |
| Big-box grocery cross-check (1,014) | `https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/Big_Box_Grocery_Stores/FeatureServer/0` |
| Gas-station cross-check, 2018 (9,617) | `https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/CA_GasStations/FeatureServer/0` |
| Census TIGERweb counties (58 CA) — the demonstration frame | `https://tigerweb.geo.census.gov/arcgis/rest/services/TIGERweb/State_County/MapServer/1` |
| Census TIGERweb tracts, Census 2020 geometry (9,129 CA) | `https://tigerweb.geo.census.gov/arcgis/rest/services/TIGERweb/Tracts_Blocks/MapServer/0` |
| Bulk ACS 5-year summary file, table B19001 — **baked at build time** | `https://www2.census.gov/programs-surveys/acs/summary_file/2023/table-based-SF/data/5YRData/acsdt5y2023-b19001.dat` |
| BLS Consumer Expenditure Surveys, public API v2 | `https://api.bls.gov/publicAPI/v2/timeseries/data/` — series `CXU{item}LB1105M` (US West region) |
| BLS CE series catalogue (item and demographic codes) | `https://download.bls.gov/pub/time.series/cx/cx.series` · `cx.item` · `cx.demographics` |
| Basemap — OSM Gray / OSM Gray Dark (VersaTiles; OpenFreeMap removed) | `https://tiles.versatiles.org/assets/styles/gray/style.json` · `.../gray-dark/style.json` |
| `centres.geojson` (1,919) — **derived here** | built by `build-centres.mjs` from the three register cuts; never redistributed as a dataset |

### 8.3 Named and excluded

| Source | Why |
|---|---|
| **CoStar · LightBox · Regrid · ATTOM · Reonomy · Placer.ai · SafeGraph/Advan · Foursquare** | The commercial spine of this industry. Named as the incumbent and as an optional customer-supplied input; **never shipped, mirrored, or used to derive a shipped figure** |
| **The bound register's own provenance** | It is a vendor extract republished by a state agency with an **empty `copyrightText`** and no terms. **Answering an anonymous request is not a licence** — so it is bound as a **dated overlay**, printed with its 2020-05-06 date, and is never the source of a claim about who trades today |
| **The published American retail-centre boundary file** | Derived from the same licensed places vendor, and its host **refused the connection** on probe. **The method is cited; the file is not bound** |
| **`data.ca.gov` CKAN / CDTFA taxable sales** | **HTTP 403 with a 17-byte body** to a server-side fetch — policy, not an outage — and the data is reported by **permit holder's city, not store location**, consolidates multi-site sellers onto one permit and does not use the industry classification. **This is why no leakage, surplus or sales forecast exists in this app** |
| **ACS 5-year API** | Key-gated: **302 to `missing_key.html` with an empty body**. The keyless path is the bulk summary file, baked |
| **The Esri-enriched California tract layer** | Every field alias ends `(Esri)`, `copyrightText` is empty, `objectIdFieldName` is null, and its values are Business Analyst **model outputs** — 2023 estimates and 2028 projections, modelled rather than measured. **Not bound here at all**: the household count comes from the bulk ACS table, which publishes its margin of error |
| **The 21 visit columns of the bound register** | The **19 April – 9 May 2020** lockdown window. **Quarantined behind an explicit statement and used for nothing** — not for banding, not for weighting, not for the peer set, and never requested in a query |
| **OSRM / Valhalla community endpoints** | External to a customer's perimeter, and a routing request for a leasing programme is a disclosure of intent rather than a rate-limit inconvenience. **This app makes no travel claim**; if one is added it names a self-hosted engine and every travel number says *"car assumed"* |
| **CARTO raster CDN · `tile.openstreetmap.org`** | Both answer HTTP 200 with a placeholder — one watermarked over real map data, one a byte-identical block card (§4.11). On the deny-list |

### 8.4 Benchmarks — page-verified 2026-09-03

| Product | Read at |
|---|---|
| Placer.ai — Void Analysis (launched November 2021; *Relative Fit Score*) | `placer.ai` void-analysis guide |
| SiteSeer — Void Analysis (*Match Score*, *Cotenant Score*; **$199 per report, $355/month annual**) | `siteseer.com` |
| MapZot.AI — Void.AI (6,500 retailers, 35+ categories, 1 M+ store locations) | `mapzot.ai` |
| Sites USA — REGIS Online Void Analysis (900+ retailers, 35 categories, broker contacts) | `sitesusa.com` |
| CoStar (8.5 M+ properties, 8 M+ tenant locations; Lease Analysis, Rent Benchmark) | `costar.com` |
| CACI Retail Footprint (70,000+ UK and European retail locations) · Geolytix Retail Places / MAPP | `caci.co.uk` · `geolytix.com` |
| Esri Consumer Spending / Retail Demand by Industry (June 2026 update; *"treat the database as a budget allocation tool"*) | Esri methodology statement |
| ICSC — retail owners' technology stacks (MRI · Yardi · Salesforce · JD Edwards · Datex), 18 February 2026 | `icsc.com` |

### 8.5 House references

[`recipes/README.md`](../../../../recipes/README.md) *"Recipe anatomy — the contract"* ·
[`recipes/COMPONENT-MANIFEST.md`](../../../../recipes/COMPONENT-MANIFEST.md) (config truth; §10 the
freestyle charter) · [`strata/docs/guide/app-design.md`](../../../../strata/docs/guide/app-design.md) ·
[`strata/docs/guide/building-apps.md`](../../../../strata/docs/guide/building-apps.md) ·
[`strata/docs/how-to/find-and-verify-data.md`](../../../../strata/docs/how-to/find-and-verify-data.md) §2
(the seven-step probe) ·
[`strata/docs/troubleshooting.md`](../../../../strata/docs/troubleshooting.md) (§7 writes here) ·
`.private/data_sources/data_sources_ca.md` and `.private/data_sources/data_sources_national.md` (the
shared data record).

---

*Probed and written 2026-09-03. 11 bound or baked sources · 22 traps numbered `TM-1 … TM-22` · 174,936
register rows on one 2020-05-06 vintage · 47,394 establishments clipped to the
demonstration county · 1,919 derived centres · 64 peers in the worked run · 40 contrast measurements, all
passing · 11 connections. Every block in §4 is literal terminal output. **Nothing is synthesized:** the
one generated artifact in the build is an example covenant CSV, which is an input a reader may load rather
than a figure the app computes, and every lane with no usable source is recorded as absent with its
citation — a finding that is part of the product.*
