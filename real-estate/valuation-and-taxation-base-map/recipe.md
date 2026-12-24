# Recipe — Valuation & Taxation Base Map (Real Estate)

> **State: RESEARCHED — buildable.** **§§1–8 are complete (§1 and §1.1 written 2026-09-03; §§2–8 written and
> probed 2026-09-03).** §4 carries the literal output of twenty-six probes against the live services, so
> `/recipe` may build this file — see [`recipes/README.md`](../../../../recipes/README.md), *"Three states,
> and only one is buildable"*.
>
> **§1's purpose sentence, §1.1 and the template are RULED and no longer provisional** — the category allocation
> pass ran 2026-09-02 and its rulings outrank anything a §1 might prefer. Start from the decision, not from a
> guess.
>
> **The §1 pass reshaped the design in four places and did not invalidate the solution.** The roll gate is
> **PASSED by one county**. The four bindings on §2: the divergence is a **diagnosis of cause, never a claim
> of unfairness** (a neighbour's lower assessment is lawful and is not appealable) · the comparables panel
> shows **assessments, not sales**, and prints the statutory comparable rule beside itself · **appeals render
> empty with their citation** because no probed source publishes appeal status as data · and the
> application's most common honest output is **"no case here"**, because the decline-in-value door is shut
> for roughly 99.3 % of the bound county in the current roll year.
>
> **The §4 probe pass then reshaped it in eleven more places, and one of them corrects a §1 figure.** §1
> reported 53,286 parcels carrying a `'0000'` base-year sentinel. **On the current roll the sentinel is 124
> parcels**: 53,162 of the rest sit in the roll-year-null population, every row of which carries zero value.
> §1's second new number is therefore a **129-row list a person can work through**, not a fifty-thousand-row
> claim — a smaller headline and a better product. The other ten reshapes are set out in **§2.1**, and the
> two the design could not build around are answered by the two app-local widgets of **§2.9**, each with a
> working fallback.

**Template: `compare-swipe` — RULED 2026-09-02** (previously unassigned; written back into the internal
template-library assignment table). **Signature loop:** drag the divider between **assessed value per unit
area** and **base year / year of last reassessment** over the same parcels, sharing **one legend and one
class-break set**, extents synced **bidirectionally** → a **divergence readout** names the share of parcels
whose value rank and base-year rank disagree by more than a stated number of bands → pick a parcel and its
row opens against its **immediate comparables**. Widgets `map swipe legend kpi feature-info table`; wiring
bidirectional `extentChange → panTo/zoomTo`, `featureSelect → feature-info + filter (comparables)`, band
picker `buttonClick → showHide`. Silhouette family: **grid**. `zone-lookup` was the natural fit and is the
**deliberate loss** — a one-parcel result card cannot show a parcel **against its comparables**, which is
the whole product.

**Published brief** — verbatim from `strata-website/src/pages/categories.rs`,
`Category { slug: "real-estate" }`, read 2026-09-02:

> **Valuation & Taxation Base Map** · خريطة أساس التقييم والضريبة · Status: **Soon**
> EN: "Assessment roll on the map: values, bands, exemptions, appeals"
> AR: "سجل التقييم على الخريطة: القيم والشرائح والإعفاءات والاعتراضات."
> Standard: **LADM Part 4 valuation**

*The brief is quoted as published, in both languages. **The application ships English only** — ruled
by the allocation pass 2026-09-02 and binding: one language, LTR throughout, no language switcher, no
`I18nProvider` Arabic locale, no RTL mirroring and no bilingual field aliases, popup labels, legend labels,
KPI captions, chips, export headers or PDF strings. The §2 capability sweep carries the row *"i18n —
deliberately not used: English-only product decision"*; a sweep that omits the row reads as a gap, not as a
default. The Arabic name above is positioning quoted as published — it does not travel into design text, an app,
a field alias, a popup label or a presentation.*

---

## 1. Study — the business, the standards, and what the public record can and cannot answer

*Written 2026-09-03. The purpose sentence, the buyer and the unit of answer are **ruled** and are not
re-opened here. What follows is the business research behind them, the published standards, statutes and
case law this product is argued in, the benchmarks as actually page-read on the dates given, the data
question settled here rather than deferred, and the **four places where the evidence reshapes what the
application may claim**. Where the scaffold asserted something this pass could not verify, it is corrected
and said so.*

### 1.0 The question, the decision, the buyer, the act

**The one business question — RULED, unchanged.**

> Across this assessment roll, **how much of what a parcel is assessed at is explained by what it is — and
> how much by when it last changed hands?**

**The decision it drives — and the research sharpens it.** The scaffold said *"contest an assessment, or
accept it."* That is the right verb at the wrong grain. An owner cannot decide to *contest* until they
know **which door they would be knocking on**, and California has exactly two, with different evidence,
different deadlines and different odds. So the decision this application drives is the one that comes
first and costs money to get wrong:

> **Is this parcel's assessment worth spending money on — and if so, which of the two statutory doors is
> the one that is actually open?**

Behind that decision sit a filing fee, a filing window that closes on a fixed date, and — for anything
commercial — an appraiser's fee that dwarfs both. The application's honest job is to tell most readers
**no**, using the roll's own numbers, and to tell the small remainder **which question is worth paying to
answer**. For the reader on the other side of the counter, a budget or economic-development officer, the
same surface reads as *where the base sits, and what is exempt from it*.

**The buyer of record — INVESTOR / DEVELOPER, picked and not split.** The owner of record and the agent
who acts for them: a fund or trust asset-management team carrying a California portfolio, a commercial
owner's tax agent, a property-tax consultancy working on contingency, an owner-occupier of commercial
premises. **Not the OCCUPIER buyer** — there is no estate to hold, cost or give back here, and no lease
event. **And explicitly not the PUBLIC buyer.** The roll's owner of record is the county assessor, and the
assessor is not who this is sold to.

**Say it plainly, in the shipped text: if the customer is an assessor's office that wants its production
register on a map, that is a parcel and tenure viewer maintained as a publishing duty, and this
application is not sold into it.** The assessor already owns a mass-appraisal system of record, and there
is a mature market supplying it. This application is the read from the other side of the counter.

**The act it takes.** **Owner / agent — contest or accept an assessment.** It is one of the acts the owner
side is entitled to: the asset, its use, and the cost of holding it.

**The acts it is forbidden to take.**

- **Not the publisher of record.** It maintains no roll, corrects no roll, and is not the assessment of
  record. It does not present itself as the register, and it does not order anything by the reader's
  available action with the governing statute printed beside each item — that ladder belongs to the
  category that has a duty to publish.
- **Not an opinion of value.** No market value, no capital value, no rent, no yield, no residual land
  value, no automated valuation output, and no "estimated market value" field a reader could quote.
  **We assemble the evidence; the valuer signs it.**
- **Not the lender's or insurer's act.** It prices no peril, scores no asset, and issues no per-address
  determination.
- **Not a determination of any kind.** Not a tax assessment, not a legal opinion, and not advice on
  whether to file.

**The unit of answer.** A **per-parcel divergence between assessed value and base year**, read against
that parcel's **immediate comparables** — and the research forces one word of that sentence to be defined
on screen. **In this application a "comparable" is a comparable *assessment*, not a comparable *sale*.**
California law defines the comparable an appeals board will accept, and it is a sale. This application has
no sale prices in the county whose roll it binds, so it can show a parcel against its neighbours'
*assessments*, and it must say, beside that panel, that this is **orientation, not admissible evidence of
value**. That sentence is not a disclaimer bolted on late. It is the boundary that keeps the product
honest, and it is the reason the design cannot drift into a valuation.

### 1.0a What this business actually is, and why the middle of it is empty

The industry has two well-populated ends and almost nothing between them.

**The assessor's end is a mature enterprise-software market.** Computer-assisted mass appraisal and
assessment administration is sold as a system of record: **Tyler Technologies' Enterprise Assessment & Tax
(iasWorld)**, described on the vendor's own product pages as handling *"everything assessment and property
tax-related — from valuation and property tax calculation, to the collection of property taxes"* and
helping jurisdictions *"ensure uniform and equitable market values for property taxation"*, and
**Aumentum Valuation**, *"a fully integrated CAMA and Assessment solution for accurate and efficient
appraisal"* (both read 2026-09-03). Around them sit mapping products built for the same buyer:
**Esri's Parcel Value Analysis**, whose documentation says it lets assessment professionals *"visualize
key property characteristics on a map, discover neighborhood patterns, analyze sales ratios, and identify
outliers and inequities"*, and **Esri's Equitable Property Value**, which *"help[s] local governments share
authoritative property information in a map-based application, modernize customer service, and promote
fair and equitable property values"* (documentation read 2026-09-03). Every one of these is bought by the
office that produces the roll.

**The owner's end is a contingency-fee services market, not a software market.** **Ownwell** offers
full-service appeals in nine states including California and takes a percentage of the tax it saves; its
published 2026 homeowner survey reports that **74 % of US homeowners have never appealed** and **57 % did
not know they had the right to**, against a claimed **88 %** customer success rate and **$774** average
annual saving for customers who won something (pages read 2026-09-03). California commercial specialists
such as **Paramount Property Tax Appeal** work the same way and are blunt about the economics: *"A formal
appraisal is not required to file a Prop 8 appeal, but it is usually required to win one"* (page read
2026-09-03). What is being sold is representation. The analysis is internal and is never shown.

**Between the two ends there is a gap, and it is the whole opportunity.** The owner who wants to decide
for themselves whether a case is worth paying for has, in California, no instrument. The assessor's public
portal answers one parcel at a time and does not compare. The appeal firms will look for free, but they
are paid on the upside and will not hand over a checkable reason the case is weak.

**The one serious precedent is a consultancy visualisation, not a product.** In 2018 **Urban3**, published
through **Strong Towns**, rendered per-parcel **tax value per acre** in three dimensions for **Santa Rosa,
Redlands and Davis**, *"with height representing tax burden and color indicating the base tax year"* — the
exact pairing this application's design is built on. Its finding, read on the page 2026-09-03, is that in
Davis *"properties directly adjoining one another can vary wildly in assessed taxable value. These houses
are similar in form and size, and their market values are all roughly comparable,"* and that Urban3 had
seen *"no place but California where these startling inequities are codified more clearly."* **It was a
bespoke study for a public-finance argument, delivered to cities, and it never became a tool anyone could
open on their own parcel.** It also stopped where the argument was about to become useful: it showed the
pattern, and never told a single owner what the pattern meant for them.

**A second precedent, and its method is the one this application cannot use.** The **University of Chicago
Center for Municipal Finance's Property Tax Fairness project** has *"reviewed millions of sales records
for properties throughout the country"* and publishes an interactive comparison of assessment
regressivity, finding that within a jurisdiction *"homes in the bottom decile of sale price face an
assessment level, as a proportion of price, that is twice as high as that faced by homes in the top
decile"*, with the Chicago work putting **$2.2 bn** of tax shifted from under-taxed onto over-taxed
property between 2011 and 2015 (project and university pages read 2026-09-03). It is rigorous and it is
national. **It runs on sale prices and it is a sales-ratio study** — precisely what an acquisition-value
state and a roll without sale prices both forbid.

### 1.0b The standards, statutes and case law that decide the answer

*A real-estate application whose §1 cannot name the standard is a topic, not a product. Seven instruments
apply here. Two are paywalled and are cited only for what was actually read; one is case law, and it is
decisive.*

**1 · The data model — ISO 19152-4:2025, the Land Administration Domain Model, Part 4: Valuation
Information.** Published **8 July 2025**, first edition, catalogue entry read 2026-09-03. Its stated scope
covers **assessed values, transaction prices, sales statistics, and valuation units** including parcels and
buildings, providing terminology so that valuation information *"from different sources"* can be combined
*"in a coherent manner"*, and it builds on the generic and land-registration parts of the same model.
**The full text is paywalled at CHF 204 and was not read**; nothing below rests on a clause of it. What
matters is the shape the catalogue entry states, and one honest consequence: **the standard has four
content areas, and the county whose roll this application binds publishes exactly one of them.** Assessed
values are there. Transaction prices are not. Sales statistics are not. So this application implements
**the assessed-value area of Part 4 and says so on the page**, rather than claiming conformance to a
standard whose other three areas it has no source for. That statement is more useful to a
land-administration reader than a conformance badge, and it is true.

**2 · The rule that creates the phenomenon — California Constitution Article XIII A (Proposition 13,
1978), implemented through the Revenue & Taxation Code.** Property is assessed at its **1975-76 full cash
value**, or at full cash value on the date of a later **purchase, change of ownership or new
construction**; the assessment then rises by an inflation factor of **not more than 2 % a year**, and the
tax rate is capped at **1 %** of assessed value plus voter-approved additions. The consequence is stated
without embarrassment by the assessors themselves: *"It is normal for people who have owned their
properties for many years to have lower assessments than neighbors who acquired the property more
recently"* (a California county assessor's Proposition 13 explainer, read 2026-09-03). **That sentence is
the product.** The tax base of a California county is a map of when people bought, and the roll is the
only place that fact is written down.

**3 · The two doors, and their statutes.** There are exactly two ways an assessment moves on appeal, and
they are not interchangeable.

| Door | The statute | What it requires | Deadline |
|---|---|---|---|
| **Decline in value ("Proposition 8")** | **Revenue & Taxation Code § 51(a)(2)** — the assessor enrols the **lower** of the factored base-year value or **market value as of the 1 January lien date**, and the reduction is **temporary, reviewed annually** until the factored base-year value is again the lower figure | An opinion that **today's market value is below today's assessed value**. For anything commercial, in practice a licensed appraiser's income-approach report | The regular window, **2 July – 30 November** |
| **Base-year value** | **Revenue & Taxation Code § 80** — the base-year value is **conclusively presumed** unless an application is filed in the year the assessment is enrolled **or in any of the three succeeding years** | Proof the original base-year value was wrong. **But an error in setting a base year that does *not* involve a judgment of value may be raised in any year it is discovered**, on credible evidence of an error rather than an opinion | **Four years** for a value challenge; **no limit** for a non-judgment error |

**4 · What counts as a comparable, and it is not a comparable assessment — Revenue & Taxation Code
§ 402.5.** Sales offered in comparison must be *"sufficiently near in time to the valuation date"*, the
properties *"sufficiently near"* in location, and *"sufficiently alike in respect to character, size,
situation, usability, zoning, or other legal restriction as to use"*; and **"near in time" excludes any
sale more than 90 days after the valuation date.** County appeal guidance restates it operationally: bring
**three to five comparable sales that closed near 1 January, within 90 days after the lien date** (a
county clerk-of-the-board hearing-preparation page and an independent Los Angeles County appeal guide,
both read 2026-09-03). **This section is the design's hard ceiling.** The evidence that wins is a *sale*.
This application has no sales in the county it binds. It can therefore **prepare** the reader and cannot
**arm** them, and that boundary is printed where the comparables are shown.

**5 · The case law that decides what the divergence *means* — Nordlinger v. Hahn, 505 U.S. 1 (1992).**
Stephanie Nordlinger bought a Los Angeles house in 1988 and found herself taxed roughly **five times**
what neighbours in similar houses paid. She argued the acquisition-value scheme denied equal protection.
The Supreme Court, **8–1, decided 18 June 1992**, held that it does not. **Divergence between neighbours'
assessments is the lawful, intended output of the statute, not evidence of error.** The consequence for
this application is severe and clarifying, and it is the single most important sentence in this study:

> **"My neighbour is assessed less than I am" is not a ground of appeal in California, and an application
> that implied otherwise would be selling a losing filing.** The divergence this application measures is
> a **diagnosis of cause**, never a **claim of unfairness**.

**6 · The professional standard we are measured against, and cannot meet — the IAAO Standard on Ratio
Studies.** Assessment quality is judged by a **coefficient of dispersion** of **5–15** for improved
residential and **5–20** for income property, and a **price-related differential** of **0.98–1.03**, where
a value above 1.03 indicates regressivity and one below 0.98 progressivity (IAAO standard and secondary
summaries read 2026-09-03). **Every one of those statistics is a ratio of assessed value to sale price.**
Without sale prices they cannot be computed, and under an acquisition-value system they would not carry
their usual meaning even if they could. **So this application computes no coefficient of dispersion, no
price-related differential and no sales ratio, and it states why** — which is a better answer than
computing a ratio-shaped number off something that is not a sale.

**7 · The valuation boundary — RICS Valuation Global Standards (the Red Book) and the International
Valuation Standards.** The current Red Book took effect **31 January 2025** and incorporates IVS effective
the same date. It applies here **by exclusion**: this application produces no value, so it triggers no
conformance obligation, and the boundary is printed where the reader can see it rather than left implied.
**Both texts are paywalled and were not read in full**; the edition dates and the incorporation are cited
from the standard-setter's own public pages, read 2026-09-03.

### 1.0c The benchmarks — page-verified, and what each one cannot do

| Benchmark | What was actually read | What it cannot do |
|---|---|---|
| **Tyler Technologies — Enterprise Assessment & Tax (iasWorld)** | The assessor's system of record: mass appraisal plus tax billing and collection, *"from valuation and property tax calculation, to the collection of property taxes"*, sold to jurisdictions to *"ensure uniform and equitable market values for property taxation"* | Bought by the office that produces the roll. There is no owner-side view, and no owner will ever hold a licence |
| **Aumentum Valuation** | *"A fully integrated CAMA and Assessment solution for accurate and efficient appraisal"* | Same buyer, same exclusion |
| **Esri — Parcel Value Analysis** | An Experience Builder application for assessment professionals in local government: *"visualize key property characteristics on a map, discover neighborhood patterns, analyze sales ratios, and identify outliers and inequities"*, shipping a Sales Analysis feature layer | **It runs on the assessor's own sales file.** In an acquisition-value state with no published sales the sales-ratio half is unavailable — and it is deployed by the assessor, never by the owner |
| **Esri — Equitable Property Value** | *"Help[s] local governments share authoritative property information in a map-based application, modernize customer service, and promote fair and equitable property values."* Version 2.1, June 2024 | A **publishing** application for the register, deployed by the agency. Its documentation discusses no ratio, dispersion or regressivity statistic at all |
| **Urban3 / Strong Towns — "Mapping the Effects of California's Prop 13" (2018)** | Per-parcel **tax value per acre** in three dimensions for **Santa Rosa, Redlands and Davis**, height as tax burden and **colour as base tax year**; adjoining, near-identical Davis houses *"vary wildly in assessed taxable value"*; *"no place but California where these startling inequities are codified more clearly"* | **A bespoke study, not a tool.** Three cities, one vintage, a public-finance audience. It renders the pattern and never tells an individual owner what their own parcel's position means, or what to do about it |
| **UChicago Center for Municipal Finance — Property Tax Fairness** | A national interactive comparison built on *"millions of sales records"*; within a jurisdiction, bottom-decile homes face an assessment level *"twice as high"* as top-decile homes; **$2.2 bn** of tax shifted in Chicago, 2011–2015 | **A sales-ratio study.** It needs sale prices, it reports at jurisdiction grain rather than at the parcel a reader is deciding about, and its method does not transfer to an acquisition-value roll |
| **Ownwell** | Full-service appeals in **nine states including California**, priced as a share of tax actually saved; **74 %** of homeowners never appealed, **57 %** did not know they could, **88 %** customer success rate, **$774** average annual saving. Its own evidence guide ranks **comparable sales first** — *"the gold standard of property tax appeal evidence"* — and puts uniformity-and-equity evidence **fifth**, noting it is *"particularly effective in Texas"* | A **service**, not an instrument the owner can run; the analysis stays internal. And it confirms the ceiling from the other side: **equity-against-neighbours is the weakest evidence class, and it is a Texas argument rather than a California one** |
| **Paramount Property Tax Appeal** (California commercial) | Decline-in-value practice for commercial owners: appraisal, comparable sales below assessed value, income and expense documents, leases showing below-market rent or vacancy. *"A formal appraisal is not required to file a Prop 8 appeal, but it is usually required to win one."* Window 2 July – 30 November. **No discussion of neighbour comparison anywhere on the page** | The cost of the winning evidence sits **outside** any software. That spend is exactly what the reader is trying to decide about |
| **An independent Los Angeles County appeal guide** | **$46** non-refundable filing fee since 1 October 2021, a free informal review with the assessor first, **$1,845** average annual saving on a successful appeal, and the evidence ask: **"3–5 comparable sales from your neighborhood that closed near January 1st (within 90 days after the lien date)"** | Restates § 402.5 as an operational requirement. It publishes no filing volume and no county-wide success rate |
| **LightBox · ATTOM · Regrid** | The licensed parcel-and-assessment spine. LightBox advertises *"100 % nationwide assessment coverage"* including *"assessed value, market value, and improvement value"*; ATTOM sells assessor tax data, legal descriptions, zoning and characteristics as one warehouse; Regrid licenses standardised national parcels as files, an API and an Esri-compatible feature service | **Licensed.** Named as the incumbent and as an optional customer-supplied upload; never shipped, mirrored, or used to source a figure. The one statewide California parcel product within reach is a LightBox derivative republished inside a public agency's stack, and republication is not a licence |
| **PolicyMap** | The public reference tier, harmonised across census tracts and postal geographies from more than 80 sources | **Tract and ZIP grain.** Not a parcel instrument, and it cannot answer a question about one parcel |
| **The county assessor's public portal and the assessment appeals board** | A parcel-at-a-time lookup, a free informal review path, a **$46** filing fee, a **2 July – 30 November** window, and an appeals-board **case-status search** that answers on a case number | **One parcel at a time, and no comparison.** The appeals board's case status is a lookup, not a dataset — which is why appeal status is an empty lane in this application |

**What the benchmark set proves, in one line.** **The assessor's side of this counter is a mature software
market and the owner's side is a commission market, and nobody sells the owner an instrument.** The one
serious attempt to render the Proposition 13 pattern was a consultancy study of three cities that never
became a tool, and the one rigorous national fairness study runs on a method an acquisition-value roll
cannot support. **Not one page read in this pass lets a named parcel be read against its neighbours on
the roll's own two axes.**

### 1.0d THE DATA QUESTION — settled here, in §1, and not deferred

**The gate this solution was held against is passed, and it is passed by exactly one county.** The gate
required a California county publishing **assessed value and base year**, keyless, with no owner name.
One does.

| What the question appears to need | Status | What that forbids or forces |
|---|---|---|
| **Assessed value at parcel grain** | **OPEN — Los Angeles County only.** A keyless, CORS-reachable, queryable county service returning **2,432,860 parcels**, with four value columns as properly typed integers | Nothing. This is the surface |
| **The Proposition 13 base year** | **OPEN — Los Angeles County only.** Two columns, land and improvement, on the same service. **57 distinct values, stored as text**, so a numeric predicate errors outright and must be cast | The protagonist has a source. It also carries three traps that decide whether the application is honest |
| **Exemption status** | **OPEN — four columns**, as dollar amounts | Bindable, **with an identity rule attached** (below) |
| **Appeal status** | **NOT PUBLISHED AS DATA.** The appeals board offers a per-case status lookup, not a dataset. No probed county publishes appeal filings, outcomes or volumes as a queryable layer | **The published brief's fourth noun renders EMPTY with its citation.** Appeals appear here as the **statutes, deadlines and evidence requirements** set out above, printed as reference context — never as a per-parcel status, never as a count, and never as a ladder of recourse rungs |
| **Recorded sale prices** | **ABSENT in the county that has the roll.** Of five California counties probed, exactly one publishes assessed value and a **different** one publishes sale prices. **No probed county publishes both.** Commercially, sales are LightBox, ATTOM and CoStar territory | **No sales-ratio study, no coefficient of dispersion, no price-related differential, no regressivity statistic, no valuation.** And the comparable that § 402.5 makes admissible cannot be shipped. A product wanting value *and* transaction on one map is binding two counties and comparing nothing |
| **Market value** | **NOT SHIPPED AT ALL** | Not modelled, not implied, not inferred from the roll. The application compares assessments to each other and to the roll's own base year |
| **Rents, income, occupancy, floor area by unit** | **Licensed** (CoStar, LightBox, Reonomy) | No income approach and no deal economics — which is the evidence a commercial decline-in-value case actually turns on. The application says so instead of faking it |
| **Owner identity** | **EXCLUDED BY RULE — and in this county excluded by absence as well** | See the identity rule below |

**The three traps that decide whether this application is honest, all of them in the base-year field.**

1. **The base year is string-typed.** A numeric predicate against it fails with a bare HTTP 400 and an
   empty details array. Every base-year filter, sort and class break must cast explicitly, server-side and
   client-side. A lexicographic sort of a year field is the same class of failure that elsewhere in this
   library understated a maximum by a factor of 117.
2. **There is a sentinel that is not a year.** **`'0000'` appears on 53,286 parcels.** A naive
   *"years since last reassessment"* renders that as **2,026 years** and parks fifty-three thousand
   parcels at the extreme of the very axis the product is built on. It is excluded explicitly and rendered
   as **"no base year on the roll"** — never as old, and never as zero.
3. **There is a statutory floor, and values sit below it.** **`'1975'` on 163,455 parcels, 6.7 % of the
   county, is the Proposition 13 1975-76 lien-date floor**, and that is a genuine publishable finding: one
   parcel in fifteen in this county has not been reassessed since the statute took effect. But `'1915'`,
   `'1970'` and `'1974'` also appear, and **Article XIII A does not, on its face, explain a base year
   before 1975.** They are never plotted on a base-year axis without a stated caveat, and they are one of
   the two things this application can legitimately flag.

**Two more roll facts that must be stated in §1, not discovered later.** The service mixes roll years:
about **2.37 million** parcels carry the current roll year and **60,677 (2.5 %) carry none at all**, so any
total that does not filter on roll year silently mixes two rolls and counts parcels that are not on a roll.
Those render **"not on the roll"**, never zero. And the parcel row count does not equal the assessor's own
published count of taxable real-property parcels; the difference is exempt and non-taxable parcels plus
that roll-year gap. **Both numbers are printed, and neither is used to imply the other.**

**The identity rule, and the one field pairing this application constrains.** Los Angeles County publishes
the roll **without the owner**: there is no owner-name field and no mailing-address field anywhere in the
schema, and a direct probe for one returns HTTP 400 because the field does not exist. That is the cleanest
possible starting point and it costs nothing. **But there is one live disclosure step, and it belongs in
§1 rather than being found in §2.** The service publishes a **situs address** and a **homeowners'
exemption amount** on the same row, and a homeowners' exemption is claimed only on a principal residence.
Rendered together at parcel grain they assert that *a natural person lives at this specific address* — an
inference the county has not published and this application will not manufacture. **The rule: exemption
status is reported as an aggregate share and as a map band; it is never joined to a situs address in a
popup, a table row or an export.** The other exemption columns are treated no differently. And where a
neighbouring county's parcel layer does carry owner names and mailing addresses, that county is not bound
for this application at all — its roll carries no value and no base year, so the question never arises.

**Does the solution survive the data question? YES — and it survives because the ruled question was
already the one that needs no market value.** *"How much of the assessment is explained by what it is, and
how much by when it last changed hands"* is answerable entirely from columns one county publishes for
free: value, base year, use type, the building schedule, year built and geometry. It needs no sale price,
no rent and no appraisal. **The lanes that are licensed or absent are exactly the lanes that would have
made it a valuation, and it does not need them.** That is why this survives where a market-value product
would not.

**But the data question reshapes what the answer may claim, in four places. These are the study's findings
and they bind the design.**

1. **The divergence is a diagnosis, not a grievance.** *Nordlinger* settles that a neighbour's lower
   assessment is lawful and is not appealable. So the readout separates **"assessed high because of what
   the property is"** from **"assessed high because of when it last changed hands"**, and states that only
   the first has a door.
2. **The comparables panel shows assessments, and says so.** The comparable § 402.5 makes admissible is a
   sale within 90 days of the lien date. This application has none, and prints that sentence beside the
   panel.
3. **Appeals are context, not data.** No probed source publishes appeal status. The lane is empty with its
   citation, and the statutes and deadlines stand in for it as reference text.
4. **The application's most useful output is usually "no".** The county's own 2026 roll announcement puts
   **just under 16,000 parcels — 0.66 % of real-property parcels — assessed below their Proposition 13
   trended base-year value**. The decline-in-value door is therefore shut for roughly **99.3 %** of the
   county in the current roll year. An honest instrument says so per parcel, and a product that cannot say
   "no" is a lead generator rather than an analysis.

**Valuation is a §1 concern here too, and the answer is that this is not a valuation.** The honest output
is a **structural read of a published register**, plus a **triage** of which statutory question is live.
Where a case turns out to be worth pursuing, the next step is an appraiser's report — and the application
says that in words, in the export, and beside the comparables. **We assemble the evidence; the valuer
signs it.**

### 1.0e The honest scope, and the coverage that has to be stated

**The verified market is US-California, because that is where the property data is verifiable — not
necessarily where the buyer is.** The buyer may sit anywhere; the evidence sits in California, and the
application says so on its face. Every instrument this product is argued in — the constitutional
amendment, the Revenue & Taxation Code, the appeals-board rules, the assessor's own portal — is
Californian, and none of the reasoning transfers unchanged to a market-value jurisdiction.

**And "California" is not a coverage claim in this category.** There is **no queryable statewide
California parcel service**: the statewide layer carries a single attribute, caps at 100 rows and does not
support query at all. The frame is a 58-county patchwork, and the honest count for this application is
**one**.

| County | What it contributes to **this** application | Coverage claim |
|---|---|---|
| **Los Angeles** | **Everything.** 2,432,860 parcel rows; assessed value, the Proposition 13 base year, four exemption columns, use type and the building schedule; **no owner name** | **BOUND IN FULL** — and the only county in the probe that makes this application possible |
| **San Diego** · **Santa Clara** | Queryable parcel geometry, roughly 1.09 M and 0.50 M rows, **no value and no base year** | **NOT COVERED** here. A frame with no roll answers none of this application's questions |
| **Sacramento** | Recorded sale prices, roughly 57,000 sales — **but no assessed value and no base year**, and its parcel layer carries twelve owner-identity fields | **NOT COVERED.** Not bound, and its sales cannot be joined to a roll that lives in a different county |
| **Orange** | No attributes at all | **NOT COVERED** |
| **The other 53 counties** | Unprobed | **NOT COVERED**, rendered as such, never as empty ground |

**So the coverage sentence, in the form it will appear on screen: one California county, 2,432,860 parcel
rows, of which roughly 2.37 million carry the current roll year and 60,677 carry none.** Los Angeles
County is the largest assessment roll in the state — its 2026 roll was announced at **$2.272 trillion** of
net taxable value across **2,399,978 taxable real-property parcels**, a sixteenth consecutive year of
growth — so one county is a small share of California's counties and a very large share of California's
tax base. **Both facts are printed. Neither is used to imply the other.**

**What this is not.** Not the assessment of record, and not a correction to it. Not an opinion of value, a
market value, an automated valuation, a rent, a yield or a residual land value. Not a sales-ratio study,
and no coefficient of dispersion, price-related differential or regressivity statistic. Not legal advice
and not a recommendation to file. Not a title search, a zoning determination or a Phase I. Not an appeal
queue, a case-management system or a filing service — there is **no write path**, so nothing is submitted
anywhere. Not a claim about who owns or lives at any parcel. **Every screen and every export says so, and
every number carries its source and its vintage.**

**Identity and licence, as rules.** No owner name and no natural person's address enters any layer, popup,
table or export; bound fields pass an explicit allow-list, and the one constrained pairing is named above.
Licensed vendors — CoStar, LightBox, Regrid, ATTOM, Reonomy — are named as the incumbent and as an
optional customer-supplied upload, never shipped, mirrored or derived from. **Answering an anonymous HTTP
request is not a licence**, and a vendor-derived parcel layer republished inside a public agency's stack is
still licensed. A firm that already licenses a sales extract pushes it **in** as an additional layer, at
which point the § 402.5 comparable becomes available **to them** and still not to us — and the
application's boundary text changes to say so rather than being quietly dropped.

**Language.** This application ships **English only**, left-to-right throughout, with no language switcher,
no bilingual field aliases, popup labels, legend labels, indicator captions, chips, export headers or PDF
strings. Every instrument it is argued in is English, and nothing in this pass's business research
surfaced an audience that needs a second language. **Recorded as an out-of-scope finding, not a decision
taken here:** if a deployment market genuinely needs a second language, that belongs to an allocation
pass.

### 1.0f The number that would be NEW

Three, and the first is what the whole application exists for.

**1 · The share of assessed value explained by *when*, rather than by *what*.** For parcels of the same
use class in the same locality, the application separates the spread in **assessed value per unit area**
into the part that tracks property characteristics and the part that tracks **base-year cohort**, and
prints the divergence as the share of parcels whose two ranks disagree by more than a stated number of
bands. **No page read in this pass reports it.** The assessor's tools do not, because the assessor's
fairness question is assessment-against-sale, and under Proposition 13 that answer is uninteresting by
construction. The national fairness research does not, because its method is a sales ratio. The appeal
firms do not, because they are paid on the upside of individual cases. The one visualisation that mapped
the same two axes did it for three cities as a static argument, and never reduced it to a number a reader
could act on. **And the number is worth money to exactly the person holding a filing decision**, because
it converts *"my assessment looks high"* into *"my assessment is high for the reason that has a door"* or
*"for the reason that does not."*

**2 · The count of parcels whose base year is not explicable by the statute.** Two populations, both read
straight off the roll, both facts rather than opinions: the **53,286 parcels carrying a `'0000'` base-year
sentinel**, and the small set carrying a base year **before the 1975-76 statutory floor**. Under Revenue &
Taxation Code § 80, an error in setting a base year that does **not** involve a judgment of value may be
raised in **any year it is discovered**, outside the four-year window that binds a value challenge.
**This is the one place where the roll alone produces something an owner can take to a counter**, and it
is produced by reading a published register carefully rather than by valuing anything. It is offered as
*"this row does not explain itself — ask"*, never as a determination that the roll is wrong.

**3 · The count and share of parcels still sitting at the 1975-76 floor.** **163,455 parcels, 6.7 % of the
county**, have not been reassessed since Proposition 13 took effect. It is clean, checkable and
publishable, it says something structural about the largest tax base in California, it needs no market
value, and it is the readout the secondary reader across the counter opens the application for.

**And the honest fourth number, which is the one that earns trust.** For roughly **99.3 %** of the county
in the current roll year the decline-in-value door is shut, because only about **16,000 parcels** are
assessed below their trended base-year value. **An instrument that tells most readers not to file, using
the county's own numbers, is the thing neither end of this market is willing to sell them.**

## 1.1 Sibling collisions — RULED, and stated here in full

*Every device named below is owned by another application in this library. This section is written to
stand alone: nothing here points at another file, and every prohibition is stated rather than cited.*

**Ruling: this solution SURVIVES, and it is the strongest survivor in its category on distinctness.** The
valuation register is a genuinely different register from the parcel and tenure register, no sibling in any
category owns the assessment roll, and this application states no opinion of value at any point.

**THE BUYER RULING, and it decides everything else.** The roll's owner of record is the county assessor,
who is local government. **The buyer of this solution is not the assessor.** It is the **owner or their
agent**, testing whether one parcel's assessment is out of line with its immediate comparables before
deciding whether to spend money on an assessment appeal — with a secondary reader on the other side of the
counter, a budget or economic-development officer reading where the base sits and what is exempt from it.
The act is therefore **contest or accept**, which is an owner's act, and not **publish the record**, which
is local government's. **Say it plainly in the shipped text: if the customer is an assessor's office
wanting its production register on a map, that is local government's parcel and tenure viewer, and this
solution is not sold into it.** *The losing option, named: write it back to local government as an
assessor's register — rejected, because the register-as-published is already that category's ground, and
the thing this application adds is the owner's act. The second losing option: make the appeal queue the
product — rejected on two grounds, that an appeal queue needs a write path this category forbids, and that
the recourse framing belongs next door.*

**The collision with the local-government parcel and tenure viewer.** That application owns the
**normalised parcel register** and the **land-based use classification**. This application takes the
**assessment-appeal read** and the **assessed-value surface**, and takes nothing else: it does not
normalise a parcel schema across counties, it does not publish a use classification as a product, and it
does not present itself as the register. It binds one county's roll and says so.

**The collision with the local-government public information map.** That application owns the **recourse
ladder**: rungs ordered by the reader's own available action, each carrying a live count, a clock, a
reachability bar and the governing statute printed beside the rule that assigned each item, including an
empty rung that renders its own cause as content. **That device is barred here, and the bar is specific:
appeals are not shaped as recourse rungs.** This application prints statutes and deadlines as reference
context. It does not order anything by the reader's available action, attaches no clock or reachability bar
to an item, and does not print a statute beside an item as a navigation device.

**The collision with the built site-selection application in this same category, which is live.** That
application owns nine devices, and **none may be reused here, in any skin, at any scale, on any page:**
the **five-weight assumption rail that renormalises to 100**; the **decomposed slate**, a ranked column
where each row's score bar is broken into its weighted criterion contributions; the **flip margin** and its
**ROBUST / FRAGILE** verdict between adjacent ranks; the **site dossier** with its nine-bucket household
income distribution; the **open · expand · close estate page**; the **printable committee packet**
generated from live application state; **deep-linkable weights**; the **incorporated-city versus
unincorporated-county jurisdiction read**; and **areal apportionment across partially covered tracts**.
Concretely, this application must not lead with a rail of weights, must not rank parcels by a weighted
composite score, must not print a sensitivity or flip margin between two ranks, must not generate a
committee-style decision packet as its centrepiece, must not run a three-verb estate page, and must not
make a nine-bucket income histogram its demographic device. **An export is fine; an export shaped as that
committee packet is not.**

**The collision with the built financial-services applications, all of which are live.** Those
applications own: the **per-address peril sheet** — one pin, one address, a grid of synchronised
single-peril panes each carrying its own class, its own vintage and its own dashed line to the nearest
differing boundary, assembled into a statutory-style disclosure sheet whose panes are deliberately never
averaged into one grade; the **per-asset exposure score**, every asset scored on each peril's own
published severity rungs, with a stepper that re-scores the portfolio in place, a band-change counter
naming the movers, and a per-asset decomposition; the **scenario-pathway comparison**, two synced panes
stepping a horizon with a divergence readout; and the **limit ledger**, buckets ranked by utilisation of a
board-approved line with the denominator on screen at all times. **This application computes no peril
score, prints no return-period stepper, assembles no per-address hazard sheet, and ranks nothing by limit
utilisation.** One point needs care, because two shapes rhyme: this application does carry a **divergence
readout** across two synced surfaces, and it must not become the scenario-pathway device. The two panes
here are **one roll's two columns at one moment**, not one asset's two futures stepped along a horizon.
There is no horizon, no stepper and no scenario.

**The collision with the marketing catchment application.** That application owns the **denominator
bench**: a live share fraction as the navigation, with the competing register definitions as chips above it
and the spread of every other defensible reading as a band beneath, where clicking a tick on the band makes
the whole application adopt that definition. **This application states no share fraction, runs no
definition bench, and offers no alternative-definition band.** Its comparable set has one stated
definition, drawn once and labelled.

**The collision with the environment land-use application.** That application owns the **from-class ×
to-class land-use transition matrix**: a grid of origin classes against destination classes over
successive official survey vintages, where clicking a cell narrows the map, the table and the balance to
exactly those acres, with a comparability ribbon greying the cycles where the classification scheme
changed. **This application draws no transition matrix and uses no matrix grid as navigation — including,
and especially, as a use-class-change-against-assessment read**, which is the exact form the temptation
takes here.

**Two sibling solutions were dropped onto this application's ground, and their content is barred, not
inherited.** A transaction-and-market-activity solution was dropped; its only genuinely spatial signal —
roll growth above the Proposition 13 inflation factor as a turnover proxy — is read off the roll this
application already binds, and **it must not be absorbed as a time page**. A county-grain annual series
would add a second unit of answer to a design whose entire strength is having exactly one. A
property-and-demographics-explorer solution was dropped for the same structural reason, and **must not be
absorbed as a parcel-attributes page**. This application has one unit of answer and keeps it.

**The template's own deliberate loss, recorded so it is not re-argued.** A one-parcel result card was the
natural shape for a roll lookup, and it is the loss taken on purpose: **a single-parcel result card cannot
show a parcel against its comparables, which is the whole product.**

## 2. UI design spec

**Template: `compare-swipe`.** The silhouette family is **grid**. The template is **binding**: it fixes the
shape, and the business supplies the signature loop, the theme and the number that is new. Everything a
builder needs is written out below — **nothing here requires looking an id up in another file**, and no
other document has to be opened to build this application.

### 2.0 The assigned skeleton, written out in full

This is the shape the application must have. It is stated here as the contract, **before** any of §4's
findings are applied to it. §2.1 then names the eleven places where the probe pass changed it.

> **The skeleton.** One map stage carrying a **draggable vertical divider** over the *same* parcels —
> **assessed value per unit area** on one side, **base year / year of last reassessment** on the other —
> the two surfaces sharing **one legend and one class-break set** so they are directly comparable, with the
> two extents synced **bidirectionally**. A **slim bottom strip** carries that shared legend and a
> **divergence readout** naming the share of parcels whose value rank and base-year rank disagree by more
> than a stated number of bands. **Select a parcel and its row opens against its immediate comparables** —
> same use class, same block or same tract — with exemption status and appeal status where the roll carries
> them. Widgets: `map` `swipe` `legend` `kpi` `feature-info` `table`. Wiring: bidirectional
> `extentChange → panTo/zoomTo`, `featureSelect → feature-info + filter (comparables)`, and a band picker
> `buttonClick → showHide`.
>
> **The finding the shape exists to carry.** Under Proposition 13 an assessed value is a base-year value
> trended at not more than 2 % a year and reset on change of ownership, so **the tax base is a map of when
> people bought, not of what things are worth.**
>
> **Persistent on screen, from the skeleton itself:** *an assessed value is not a market value*, and *this
> is not the assessment of record*.
>
> **The deliberate loss, recorded so it is not re-argued.** A one-parcel result card was the natural shape
> for a roll lookup and it is given up on purpose: **a single-parcel result card cannot show a parcel
> against its comparables, which is the whole product.**

### 2.1 What §4 forced the design to change — read this before drawing anything

Eleven probe findings reshape the skeleton. None is cosmetic. Four of them change what the application may
say, and three change what it can be built out of at all.

**(a) The county's own parcels do not draw at county scale, so the swipe needs two tiers.** §4 **V6** shows
the parcel layer declares **`minScale = 18057`** — roughly 1:18,000, about zoom 15 — and above that scale
the publisher does not draw parcels at all. A design that promised a county-wide parcel choropleth would be
promising a picture the source refuses to make, and 2.37 million polygons is not a browser payload in any
case. **Consequence:** the stage carries **two tiers, and the divider works identically on both.** Above
1:18,057 the surfaces are **assessor-map-page points** — 87,640 of them, baked once (§5 step B), each
carrying its own median value per lot square foot, its median land base year and its own divergence share.
At and below 1:18,057 the surfaces are **the parcels themselves**, queried live for the visible extent.
This is not a compromise: at city scale the honest object *is* the block, because the comparison this
application makes is a within-block comparison.

**(b) The class-break set is cut once, at bake time, and never moves.** Because the two tiers share one
legend, the band edges cannot be quantiles of whatever happens to be on screen — a reader who pans from
Santa Monica to Lancaster and sees the same colour mean two different things has been misled. **The five
band edges are cut once over all 87,640 pages at bake time, printed in the legend as numbers, and used
unchanged by both tiers and by both sides of the divider.** That is the template's *"one legend and one
class-break set"* honoured literally rather than decoratively.

**(c) "Per unit area" needed defining, and the denominator carries two traps.** §4 **V7** shows the layer
publishes no lot-area field: the only area is `Shape.STArea()`, and although the service declares its
extent in Web Mercator (`latestWkid 3857`) that column is **square feet on a State Plane foot projection** —
measured constant at **10.809x** the true ground area in square metres from latitude 33.82 to 34.74, where
a Web Mercator reading would have varied with latitude. A builder who trusted the declared extent spatial
reference would be wrong by a factor of about ten and would then apply a latitude correction that does not
belong. **Consequence:** the unit is **one lot square foot**, `Shape.STArea()` is used as published, the
label says *"per lot square foot"* everywhere, and the recipe states the projection finding rather than the
extent spatial reference. §4 **V8** adds the second trap: **1,181 parcels have a lot area under 100 square
feet and 13 under one square foot**, so the divisor is gated at 100 and anything below renders **NO LOT
AREA ON THE ROLL**, never a spectacular dollar figure.

**(d) A quarter of the roll is a unit interest, and its lot is not its own.** §4 **V9**: **584,727 parcels —
24.7 % of the current roll — carry a `UseCode` with a non-digit character** (`010C`, `010E`, `010V`,
`01DC`, …), the county's unit-interest family; and in one dense city **46.7 % of residential parcels share
an identical `Shape.STArea()` with another parcel on the same assessor map page**. Their value per lot
square foot is arithmetic over a denominator they share with their neighbours. `UseType` does not separate
them — a condominium reads `Residential`, and `UseDescription` reads `Single`, exactly like a detached
house. **Consequence:** every such parcel is drawn and tabled with a **cross-hatch** and the label
**SHARED LOT — the lot area is not this parcel's alone**, a comparable set never mixes a hatched parcel with
an unhatched one, and the divergence share is reported twice: over all parcels, and over sole-lot parcels
only. This is a qualifier on the denominator, so it is carried by a **pattern, not a hue** — the palette
stays five bands plus its states.

**(e) The `'0000'` sentinel is 124 rows, not 53,286 — §1's second new number shrinks, and improves.** §1
recorded 53,286 parcels carrying a `'0000'` base year and treated that as a mass finding. §4 **V4** shows
where they actually live: **53,162 of them carry no roll year at all**, and `Roll_Year IS NULL AND
Roll_LandValue > 0` returns **zero** — every one of the 60,677 off-roll rows is valueless. Inside the
current roll the sentinel is **124 parcels**; four more carry a base year below the 1975-76 statutory floor,
and **one carries `'2027'`, a base year a year beyond the roll year itself**. **Consequence, and it is a
better product:** *"this row does not explain itself — ask"* becomes a **129-row list a person can actually
work through**, not a fifty-thousand-row claim nobody would check. And the 60,677 off-roll rows become their
own honest state — **NOT ON THE ROLL**, rendered, never zero, never mixed into a total.

**(f) A money total silently returns nothing.** §4 **V10**: `sum` on any of the Integer money columns
returns **HTTP 200 with `"features": []`** once the total passes 2,147,483,647 — no error, no warning, an
empty array that a careless indicator renders as a blank or a zero. `sum(CAST(... AS FLOAT))` returns the
real figure. **Consequence:** every money statistic in this application casts, and the build asserts that a
statistics response actually carries a feature.

**(g) Two base-year columns, and they disagree on 51,673 parcels.** §4 **V5**: `Roll_LandBaseYear` and
`Roll_ImpBaseYear` differ on **51,673 parcels of the current roll (2.2 %)** — new construction resets the
improvement base year without resetting the land base year. **Consequence:** the axis is **the land base
year**, named as such in the legend, on the axis label and in every export; the improvement base year is
shown in the parcel card beside it, and where the two differ the card says **the improvement was reassessed
and the land was not**, which is a fact about the parcel rather than a discrepancy.

**(h) Two of the skeleton's three authored wires cannot be built, and a third emitter does not exist.**
§4 **V19** reads the shipped action dispatchers: `extentChange` carries a `bbox` and no `oids`, and `panTo`
re-emits it as a `featureSelect` — so **`extentChange -> panTo` between two maps does not sync extents, it
clears the other map's selection** (an empty `oids` is a release). `featureSelect -> filter` falls through
to the default branch, which yields `undefined`, and the dispatcher then calls
`setDefinition(layer, undefined)` — so **`featureSelect -> filter` clears the comparables filter instead of
scoping it.** And `buttonClick` is a declared trigger with **no shipped widget emitter**, so the band
picker's `buttonClick -> showHide` would never fire. **Consequence:** the silhouette is kept whole and the
gaps are filled the way the component charter asks — **two app-local widgets, each with a named day-1
fallback** (§2.9) — and the band picker becomes the shipped **interactive legend**, which already isolates a
class on click and writes a real `definitionExpression` through the store. All three are recorded in §7.

**(i) Paging the roll is quadratic by offset and flat by key.** §4 **V11**: a 1,000-row page at
`resultOffset=0` takes **2.08 s**; the same page at `resultOffset=1200000` takes **46.61 s**. The naive
full-table walk the bake needs would take about **15.6 hours**. Keyset paging — `where AIN > '<last AIN>'`
with `orderByFields=AIN` and no offset — is **flat at 1.10 to 1.89 s wherever it starts**, so the bake is
about **51 minutes**. **Consequence:** §5 step B pages by key, and says so.

**(j) Appeal status is not published as data anywhere in California.** §4 **V14** searched the public item
catalogue three ways and walked the county's own service root. What exists is an **Esri local-government
solution template** called `TaxParcelAppeals`, deployed by assessors in other states; there is no California
appeals dataset, and the county's own GIS root publishes nothing matching *appeal*, *assess* or *tax*.
**Consequence, unchanged from §1 and now verified:** the published brief's fourth noun renders **EMPTY with
its citation**. The statutes, the deadlines and the evidence requirement stand in for it as reference text —
printed as context, never as a per-parcel status, never as a count, and **never ordered by the reader's
available action**.

**(k) The layer's own total is not the roll's announced total, and both get printed.** §4 **V12**: the
current roll on this layer sums to **$2,212,782,936,833 gross** and **$2,134,496,042,596 net of the four
exemption columns**. The county announced its 2026 roll at **$2.272 trillion** net taxable. The difference
is real and it is not an error in either number — the published layer is the extract that carries geometry.
**Consequence:** the application prints its own computed total, prints the announced total beside it, labels
which is which, and **never uses one to imply the other**. That is the discipline §1 set for the parcel
count, applied to the money.

### 2.2 Silhouette and signature loop

**The silhouette in one sentence.** A single map stage split by a divider the reader drags across the same
parcels, one legend beneath it that reads on both sides, and a comparables table that fills in when a parcel
is picked.

**The signature loop, in the order a reader performs it.**

1. **Drag the divider.** Left of it, the parcels are coloured by **assessed value per lot square foot**.
   Right of it, the *same* parcels are coloured by **land base year**, from the same five band edges.
2. **Read the colour change, or its absence.** Where a parcel does not change colour as the divider passes
   over it, its assessment sits where its acquisition date says it should. **Where it changes, it does not**
   — and the direction of the change says which way.
3. **Read the divergence readout** beneath: for everything in view, the share of parcels whose value band
   and base-year band differ by two bands or more, the median within-page rank agreement, and the scope
   those two numbers were computed over.
4. **Pick a parcel.** Its card opens with both bands, its reading in words, and the two statutory doors with
   the one that is open — usually neither — named.
5. **Its comparables load** — every parcel on the same assessor map page in the same use family, ranked by
   lot-area similarity, with the statutory comparable rule printed above the table.

**The reading the loop produces, in three states and no more.**

| The two bands | What the application says | What follows from it |
|---|---|---|
| within one band of each other | **EXPLAINED BY THE BASE YEAR** | The assessment is what an acquisition-value statute produces. A neighbour assessed less is lawful and is not a ground of appeal. **No door here.** |
| value band **2 or more above** the base-year band | **HIGH FOR ITS COHORT** | The assessment is not explained by when the parcel last changed hands. This is the only population in which a decline-in-value question is even coherent — and it is a question, not an answer. |
| value band **2 or more below** the base-year band | **LOW FOR ITS COHORT** | A recent acquisition assessed below its cohort. Nothing for the owner to act on; it is the reading the officer across the counter opens the application for. |

**And the reading it refuses to produce.** No market value. No estimate. No opinion of whether to file. No
ranking of parcels by anything. No claim that a divergence is unfair — *Nordlinger v. Hahn* settled that a
neighbour's lower assessment is the lawful, intended output of the statute, and the application prints that
sentence where the divergence is reported. **The divergence is a diagnosis of cause, never a claim of
unfairness.**

### 2.3 Pages

**Two, and the first answers the purpose sentence on its own.**

| Page | id | What it is for | Why it is not a second unit of answer |
|---|---|---|---|
| **Compare** | `compare` | The swipe, the divergence readout, the parcel card, the comparables | — |
| **The roll** | `roll` | The same two columns at county grain: the base-year cohort histogram, the share still at the 1975-76 floor by place, the 129 rows that do not explain themselves, and the coverage statement | It reads **the same two columns over the same roll** and reports the same divergence. Only the scope changes, from a block to a county. It adds no field, no second subject and no time axis. |

**What page 2 is explicitly not.** Not a time series — a county-grain annual series would add a second unit
of answer to a design whose whole strength is having exactly one, and roll growth above the inflation factor
is a turnover proxy this application does not carry. Not a parcel-attributes explorer. Not a recourse
ladder: nothing on it is ordered by the reader's available action, no item carries a clock or a reachability
bar, and no statute is printed beside an item as a navigation device.

### 2.4 The layout skeleton, as an ASCII drawing

Page 1, `compare`. Every number in it is reproduced from §4.

```
+- HEADER (app-shell) -------------------------------------------------------------------------+
| VALUATION & TAXATION BASE MAP  -  one roll, two columns                                       |
| Use class [ Residential v ]  Find a parcel [AIN/address]  [(-)theme] [share] [compare | roll] |
| NOTICE  (persistent, never a transient readout):                                              |
|  "ASSESSED VALUES READ FROM A PUBLISHED ROLL. Not a market value, not an opinion of value,     |
|   not the assessment of record, not a determination, not advice on whether to file.           |
|   WE ASSEMBLE THE EVIDENCE; THE VALUER SIGNS IT.  Los Angeles County, roll year 2026,          |
|   2,372,157 parcels on the roll and 60,677 carrying no roll year.  1 of 58 California          |
|   counties is bound; the other 57 are NOT COVERED.  No owner name is published by this         |
|   source and none is shown.  Land base year unless stated.  English only."                    |
+---------------+-------------------------------------------------+-----------------------------+
| CONTROLS      |  THE SWIPE - one divider, two surfaces,          | THE SELECTED PARCEL         |
| panel, left   |  the SAME parcels, ONE class-break set           | (feature-info)              |
| width 300     |                                                  |                             |
| min 240       |  <- assessed value per lot sq ft || land base yr ->| AIN 2004002005              |
| max 420       |                                                  | Residential . UseCode 0100  |
|               |  ####################||.......................   | assessor map page 2004-002  |
| Use class     |  ####################||.......................   | lot 11,135 sq ft            |
|  Residential  |  ####################||.......................   | land        $31,973         |
|  Commercial   |  ####################||.......................   | improvement $63,982         |
|  Industrial   |                      ||                          | total       $95,955         |
|  ...          |   where the colour does NOT change, the          | $8.62 per lot sq ft         |
|               |   assessment is explained by the base year        | land base year   1975       |
| Comparable    |                                                  | imp  base year   1975       |
| set           |                                  +- chrome --+  | homeowners' exemption: yes  |
|  assessor map |                                  | + - [] o = | |   (aggregate only - never   |
|  page         |                                  +------------+  |    joined to the address)   |
|  2004-002     |                                                  |---------------------------- |
|  27 parcels   |  tier A above 1:18,057 = 87,640 assessor-map-    | value band     1 of 5       |
|               |  page points . tier B at/below = the parcels     | base-year band 1 of 5       |
| Coverage      |                                                  | EXPLAINED BY THE BASE YEAR  |
|  1 of 58 CA   |                                                  | AT THE 1975-76 FLOOR        |
|  counties     |                                                  |                             |
|  bound        |                                                  | Decline in value (R&T 51):  |
|  57 NOT       |                                                  |   no case visible here      |
|  COVERED      |                                                  | Base-year error (R&T 80):   |
|               |                                                  |   nothing anomalous         |
+---------------+-------------------------------------------------+-----------------------------+
| THE SHARED LEGEND - one class-break set, read on BOTH sides    || DIVERGENCE READOUT           |
|  band 1 [#440154]  under $18 / lot sq ft   . base year to 1977 || in view   6,731 parcels      |
|  band 2 [#3b528b]  $18 - $39               . 1978 - 1996       ||           188 map pages      |
|  band 3 [#21918c]  $39 - $67               . 1997 - 2009       || disagree by >= 2 of 5 bands  |
|  band 4 [#5ec962]  $67 - $109              . 2010 - 2019       ||           11.5 %             |
|  band 5 [#fde725]  over $109               . 2020 - 2026       || sole-lot parcels only 9.8 %  |
|  //// SHARED LOT - the lot area is not this parcel's alone     || median within-page rank      |
|  [] AT THE 1975-76 FLOOR   [] NO BASE YEAR ON THE ROLL         ||   agreement       0.826      |
|  [] NOT ON THE ROLL        [] NOT COVERED (dashed)             || scope: the current view      |
+---------------------------------------------------------------++------------------------------+
| THE COMPARABLES - assessor map page 2004-002 . 27 parcels . 27 shown, not capped               |
|  "California law makes a comparable SALE the evidence an assessment appeals board accepts -    |
|   Revenue & Taxation Code section 402.5, sufficiently near in time, and never more than 90     |
|   days after the 1 January lien date. This roll publishes no sale prices. What follows is      |
|   comparable ASSESSMENTS: orientation, not admissible evidence of value."                      |
|  AIN        use   lot sq ft    total     $/sq ft  band  land base yr  band   reading           |
|  2004002010 0101     11,433  1,764,600    154.3    5       2025        5     explained         |
|  2004002008 0101     11,010  1,349,460    122.6    5       2025        5     explained         |
|  2004002001 0101     11,019  1,250,206    113.5    5       2022        4     explained         |
|  2004002027 0100     10,983    424,465     38.6    3       1993        1     HIGH FOR COHORT   |
|  2004002005 0100     11,135     95,955      8.6    1       1975        1     explained         |
|  ... 27 rows, no truncation                                                                    |
+------------------------------------------------------------------------------------------------+
```

**Map controls (updated 2026-10-13, `@strata/map-controls` 1.0.2).** Every map carries the standard cluster
(zoom in · zoom out · home | layers · basemap · legend · full screen, fixed top-right, never reordered),
with one drawer beside it holding the layer list or the basemap gallery — **resizable by default** (an edge
grip, draggable and arrow-key operable, 260–520 px; the dragged width is session state). **One chrome drives
both maps:** it is mounted on `map-value`, and `map-base` is handed to it as a secondary map
(`maps: [map-base]`), so a basemap pick or a theme swap restyles **both** panes (each re-adds its own
surface), and the layer list's order, visibility and transparency land on **both**. The right pane draws no
second cluster — a second control set behind a clipped divider cannot be reliably hit. **`Esc` closes a
popup first** (on either map), **then** the open drawer, **then** this application's own steps (the legend
filter, then the selection) — one layer per press (map-controls 1.0.3; the MapLibre popups on both panes are
one layer). The popups stack above an open drawer (popup 42 > drawer 40; cluster + grip 43) in the
library's themed card on both panes; the splash, a modal, sits at 60. The two `mapControls` blocks above are the faithful conversion of the earlier
legacy `controls` flags; **the shipped vanilla app renders no scale bar**, so `scale: true` on `map-value`
is the recipe's intent and does not match the build (recorded, not changed). No tools are enabled.

`|` between the three top panes is a **`splitter`** divider; `||` inside the stage is the **swipe divider**.
The swipe divider is arrow-key operable and reports its position; the splitter dividers are draggable and
arrow-key operable; the left panel carries an edge grip. **Dark is the same drawing with the palette of
§2.6 swapped and the basemap swapped with it.**

**Phone (`responsive.small`).** The three-pane `splitter` collapses to a `column`: the notice, then the
stage at a fixed 58 vh with the divider still draggable, then the divergence readout, then the parcel card,
then the comparables. The controls panel moves to `dock:"bottom"`, closed. **The notice and the divergence
readout must never be scrolled past** — they are the two things that make the picture honest.

Page 2, `roll`, is a scroll page: the coverage statement, then the base-year cohort histogram over the whole
current roll, then the 1975-76 floor by place, then the 129 rows that do not explain themselves, then the
provenance table. No map.

### 2.5 The `AppLayout` sketch

Registry widget types and manifest config keys only, plus the two app-local widgets of §2.9.

```jsonc
{
  "version": "1",
  "theme": { /* the full ThemeSpec of section 2.6 */ },
  "splash": {
    "title": "One roll, two columns",
    "body": "Drag the divider. Left is what a parcel is assessed at per lot square foot; right is the year its land was last reassessed. Where the colour does not change, the assessment is explained by when the property last changed hands - which is lawful and is not a ground of appeal. Where it changes, it is not. This is evidence, not a valuation.",
    "dismissible": true, "once": true
  },
  "pages": [
    {
      "id": "compare", "title": "Compare", "type": "fixed",
      "header": { "kind": "row", "gap": 12, "children": [
        { "kind": "widget", "widget": { "id": "title", "type": "text",
            "props": { "content": "Valuation & Taxation Base Map - one roll, two columns", "as": "h2" } } },
        { "kind": "widget", "widget": { "id": "useclass", "type": "filter",
            "props": { "layerId": "parcels-value", "title": "Use class",
                       "fields": [ { "name": "UseType", "label": "Use class", "type": "string" },
                                   { "name": "UseCode", "label": "Use code", "type": "string" } ] } } },
        { "kind": "widget", "widget": { "id": "find", "type": "query",
            "props": { "title": "Find a parcel", "layerId": "parcels-value",
                       "fields": [ { "name": "AIN", "label": "AIN", "type": "string" },
                                   { "name": "SitusFullAddress", "label": "Situs address", "type": "string" } ] },
            "dataSource": { "layerId": "parcels-value" } } },
        { "kind": "widget", "widget": { "id": "theme", "type": "theme-switch", "props": { "initial": "light" } } },
        { "kind": "widget", "widget": { "id": "share", "type": "share", "props": { "title": "Share this reading" } } },
        { "kind": "widget", "widget": { "id": "pagenav", "type": "page-nav", "props": { "variant": "tabs" } } },
        { "kind": "widget", "widget": { "id": "notice", "type": "text",
            "props": { "as": "p", "content": "ASSESSED VALUES READ FROM A PUBLISHED ROLL. Not a market value, not an opinion of value, not the assessment of record, not a determination, not advice on whether to file. We assemble the evidence; the valuer signs it. Los Angeles County, roll year 2026: 2,372,157 parcels on the roll, 60,677 carrying no roll year. 1 of 58 California counties bound; the other 57 are NOT COVERED. No owner name is published by this source and none is shown. Land base year unless stated." } } }
      ]},
      "root": { "kind": "splitter", "orientation": "h", "sizes": [22, 56, 22], "minSizes": [16, 40, 16],
        "children": [
          { "kind": "panel", "dock": "left", "title": "Controls", "width": 300, "minWidth": 240, "maxWidth": 420,
            "children": [
              { "kind": "widget", "widget": { "id": "legend-shared", "type": "legend",
                  "props": { "title": "One class-break set, read on both sides", "interactive": true,
                             "visibleOnly": true, "includeUnstyled": true } } },
              { "kind": "widget", "widget": { "id": "coverage", "type": "table",
                  "props": { "title": "Coverage", "resizable": true,
                             "columns": ["county", "what it contributes", "verdict"] } } },
              { "kind": "widget", "widget": { "id": "provenance", "type": "table",
                  "props": { "title": "Every number's source and vintage",
                             "columns": ["figure", "source", "vintage"] } } }
            ]},
          { "kind": "section", "mode": "fixed", "children": [
            { "kind": "widget", "widget": { "id": "stage", "type": "swipe", "props": { "initial": 50,
                "left":  { "kind": "widget", "widget": { "id": "map-value", "type": "map",
                    "props": { "mapId": "map-value", "config": { "$ref": "layers.json" },
                               "mapControls": { "scale": true } } } },
                "right": { "kind": "widget", "widget": { "id": "map-base", "type": "map",
                    "props": { "mapId": "map-base", "config": { "$ref": "layers-baseyear.json" },
                               "mapControls": {} } } } } } },
            { "kind": "widget", "widget": { "id": "sync", "type": "swipe-sync",
                "props": { "maps": ["map-value", "map-base"], "primary": "map-value" } } }
          ]},
          { "kind": "column", "gap": 8, "children": [
            { "kind": "widget", "widget": { "id": "parcel", "type": "feature-info",
                "props": { "title": "The selected parcel",
                           "emptyText": "Pick a parcel. Most parcels have no case, and the application says so." } } },
            { "kind": "widget", "widget": { "id": "doors", "type": "text",
                "props": { "as": "p", "content": "Two statutory doors, and they are not interchangeable. DECLINE IN VALUE (Revenue & Taxation Code section 51(a)(2)): the assessor enrols the lower of the factored base-year value or market value at the 1 January lien date; the reduction is temporary and reviewed annually; the regular filing window is 2 July to 30 November. It needs an opinion that today's market value is below today's assessed value - for anything commercial, in practice a licensed appraiser's report. BASE-YEAR VALUE (section 80): the base-year value is conclusively presumed unless an application is filed in the year it is enrolled or in any of the three succeeding years - but an error that does NOT involve a judgment of value may be raised in any year it is discovered. This application tells you which question is coherent. It does not tell you whether to file, and it is not legal advice." } } }
          ]}
        ]},
      "footer": { "kind": "row", "gap": 0, "children": [
        { "kind": "widget", "widget": { "id": "legend-strip", "type": "stacked-bar",
            "props": { "title": "band edges, cut once over 87,640 assessor map pages", "horizontal": true } } },
        { "kind": "widget", "widget": { "id": "readout", "type": "divergence-readout",
            "props": { "layerId": "parcels-value", "bands": 5, "threshold": 2,
                       "scopeLabel": "the current view",
                       "edgesRef": "band-edges.json" },
            "dataSource": { "layerId": "parcels-value" } } },
        { "kind": "widget", "widget": { "id": "k-scope", "type": "kpi",
            "props": { "label": "Parcels in scope" }, "dataSource": { "fromWidget": "readout" } } },
        { "kind": "widget", "widget": { "id": "k-diverge", "type": "kpi",
            "props": { "label": "Disagree by 2 bands or more", "unit": "%",
                       "stat": { "field": "diverges", "op": "avg" } },
            "dataSource": { "fromWidget": "readout" } } },
        { "kind": "widget", "widget": { "id": "k-agree", "type": "kpi",
            "props": { "label": "Median within-page rank agreement",
                       "stat": { "field": "page_rho", "op": "avg" } },
            "dataSource": { "fromWidget": "readout" } } },
        { "kind": "widget", "widget": { "id": "k-floor", "type": "kpi",
            "props": { "label": "At the 1975-76 floor", "unit": "%",
                       "stat": { "field": "at_floor", "op": "avg" } },
            "dataSource": { "fromWidget": "readout" } } },
        { "kind": "widget", "widget": { "id": "comparables", "type": "table",
            "props": { "title": "The comparables - comparable ASSESSMENTS, not comparable sales",
                       "oidField": "OBJECTID", "virtualize": true, "viewportHeight": 260,
                       "fieldAliases": { "vps": "$ per lot sq ft", "Roll_LandBaseYear": "land base year",
                                         "v_band": "value band", "b_band": "base-year band",
                                         "reading": "reading" } },
            "dataSource": { "fromWidget": "readout" } } },
        { "kind": "widget", "widget": { "id": "actions", "type": "data-actions",
            "props": { "hideWhenEmpty": true } } },
        { "kind": "widget", "widget": { "id": "comp-rule", "type": "text",
            "props": { "as": "p", "content": "California law makes a comparable SALE the evidence an assessment appeals board accepts - Revenue & Taxation Code section 402.5: sufficiently near in time to the valuation date, sufficiently near in location, and sufficiently alike in character, size, situation, usability and zoning; and never more than 90 days after the lien date. This roll publishes no sale prices, so this table shows comparable ASSESSMENTS. It is orientation, not admissible evidence of value." } } }
      ]}
    },
    {
      "id": "roll", "title": "The roll", "type": "scroll",
      "root": { "kind": "column", "gap": 16, "children": [
        { "kind": "section", "children": [
          { "kind": "widget", "widget": { "id": "k-parcels", "type": "kpi",
              "props": { "label": "Parcels on the current roll", "value": 2372157 } } },
          { "kind": "widget", "widget": { "id": "k-offroll", "type": "kpi",
              "props": { "label": "Carrying no roll year", "value": 60677,
                         "deltaLabel": "rendered NOT ON THE ROLL, never zero", "status": "warn" } } },
          { "kind": "widget", "widget": { "id": "k-net", "type": "kpi",
              "props": { "label": "Net assessed value on this layer", "unit": "USD",
                         "deltaLabel": "the county announced $2.272 trillion net taxable - a different figure, printed beside this one and never used to imply it" } } },
          { "kind": "widget", "widget": { "id": "k-1975", "type": "kpi",
              "props": { "label": "Still at the 1975-76 base-year floor", "value": 163455,
                         "deltaLabel": "6.89 % of the current roll" } } }
        ]},
        { "kind": "widget", "widget": { "id": "cohort", "type": "chart",
            "props": { "charts": [ { "id": "cohort-bars", "kind": "bar",
                        "title": "The current roll by land base year, 1975 to 2026" } ] } } },
        { "kind": "widget", "widget": { "id": "places", "type": "table",
            "props": { "title": "Share still at the 1975-76 floor, by situs place (5,000 parcels or more)",
                       "columns": ["place", "at 1975", "on roll", "share"] } } },
        { "kind": "widget", "widget": { "id": "unexplained", "type": "table",
            "props": { "title": "129 rows on the current roll that do not explain themselves",
                       "columns": ["AIN", "situs place", "use", "land base year", "why"] } } },
        { "kind": "widget", "widget": { "id": "coverage2", "type": "table",
            "props": { "title": "Coverage - 1 of 58 California counties",
                       "columns": ["county", "queryable parcels", "assessed value", "base year",
                                   "owner name", "verdict"] } } }
      ]}
    }
  ],
  "connections": [ /* section 2.5a */ ]
}
```

### 2.5a Connections — the wiring (the floor is 3; this ships 16)

Every `from` is a **shipped emitter** and every `action` a **shipped dispatcher**. Nothing here is wired to
`buttonClick`, `timer`, `mapClick`, `sketchComplete`, `viewChange` or `pageChange` — those triggers exist on
the bus and have no widget emitter, and **a connection that never fires is worse than no connection**.

| # | from | trigger | to | action | options | What the reader sees |
|---|---|---|---|---|---|---|
| 1 | `useclass` | `filterChange` | `map-value` | `filter` | — | Picking *Commercial* repaints the value surface to commercial parcels only |
| 2 | `useclass` | `filterChange` | `map-base` | `filter` | — | …and the base-year surface with it, so the divider never compares two different populations |
| 3 | `useclass` | `filterChange` | `readout` | `filter` | — | The divergence share and the rank agreement re-compute for that use class |
| 4 | `useclass` | `filterChange` | — | `setUrlParam` | `{"param":"use"}` | The reading is in the URL, so a colleague opens the same one |
| 5 | `map-value` | `extentChange` | `readout` | `showStatistics` | — | Pan or zoom and the three scope numbers follow the view, with the scope named beneath them |
| 6 | `map-value` | `featureSelect` | `comparables` | `viewInTable` | — | Clicking a parcel adopts its row in the comparables table |
| 7 | `map-value` | `featureSelect` | `map-base` | `flash` | `{"layerId":"parcels-base"}` | The same parcel lights up on the far side of the divider |
| 8 | `readout` | `filterChange` | `comparables` | `filter` | — | Selecting a parcel loads **its assessor map page** into the table — the signature loop's last step |
| 9 | `readout` | `filterChange` | — | `setUrlParam` | `{"param":"page"}` | The comparable set travels in the URL |
| 10 | `comparables` | `rowSelect` | `map-value` | `zoomTo` | `{"layerId":"parcels-value"}` | A row flies the value surface to that parcel and opens its popup; clicking again releases it |
| 11 | `comparables` | `rowSelect` | `map-value` | `flash` | `{"layerId":"parcels-value"}` | …and flashes it, so a 27-row page does not lose the reader |
| 12 | `comparables` | `rowSelect` | `map-base` | `zoomTo` | `{"layerId":"parcels-base"}` | The far side follows, so the divider still compares the same ground |
| 13 | `legend-shared` | `categorySelect` | `comparables` | `filter` | — | Clicking a band in the legend narrows the table to that band; shift-click isolates; `Esc` clears |
| 14 | `legend-shared` | `categorySelect` | — | `setUrlParam` | `{"param":"band"}` | The band choice is deep-linkable |
| 15 | `cohort` | `categorySelect` | `places` | `filter` | — | Page 2: clicking a base-year cohort narrows the by-place table to places with parcels in it |
| 16 | `cohort` | `categorySelect` | `unexplained` | `filter` | — | …and narrows the does-not-explain-itself list the same way |

**Linked with no connection at all, by `dataSource`.** `parcel` (`feature-info`) tracks the bus's
`featureSelect` natively. `k-scope`, `k-diverge`, `k-agree`, `k-floor` and `comparables` all bind
`dataSource.fromWidget: "readout"`, so they recompute whenever the readout republishes — five widgets and
no wires. `useclass` drives any bound source for free, because `<StrataApp>` turns its `filterChange` into
`store.setDefinition`.

**Why there is no `extentChange -> panTo` pair.** Because it does not work: §4 **V19**. Camera lockstep is
`swipe-sync`'s only job (§2.9).

### 2.6 `ThemeSpec` — with the contrast measured, not eyeballed

**`mode: "light"`, and the reason is the artefact rather than a preference.** This application's output is
read beside a paper roll notice and pasted into a letter to a county office; its two surfaces are large flat
choropleths rather than dense saturated bars, and a choropleth pair is easiest to compare against a paper-
white ground. **Dark is shipped and is a first-class mode**, reached through `theme-switch`, for the analyst
reading a wall of parcels at night. `theme-switch` ships `initial: "light"` so the switch and
`theme.mode` agree at load, and **the basemap follows the mode with no extra wiring**.

```jsonc
"theme": {
  "mode": "light",
  "colors": {
    "primary":   "#17564E",
    "secondary": "#5B3E9B",
    "success":   "#1F6B39",
    "info":      "#10566B",
    "warning":   "#8A5000",
    "danger":    "#A82018",
    "light":     "#FBFBF9",
    "dark":      "#101418"
  },
  "fonts": { "scale": "default" },
  "variables": {
    "--strata-radius-md": "5px",
    "--strata-elevation-1": "0 1px 3px rgb(0 0 0 / .10)",
    "--strata-motion-base": "150ms"
  },
  "overrides": { "kpi": { "--strata-mono": "ui-monospace, 'SF Mono', monospace" } },
  "basemap": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" }
}
```

**Measured contrast (WCAG 2.x relative luminance) — computed, not judged; the script and its literal output
are trap V25 in §4.** Light: panel `#FFFFFF` on app background `#FBFBF9`. Dark: panel `#181E25` on
`#101418`.

| Token | Light hex | vs bg | vs panel | Dark hex | vs bg | vs panel |
|---|---|---|---|---|---|---|
| `fg` | `#14181C` | **17.22** | 17.84 | `#E7EDF3` | **15.68** | 14.23 |
| `muted` — also **EXPLAINED BY THE BASE YEAR** | `#4F5862` | **6.98** | 7.23 | `#9BA7B4` | **7.56** | 6.86 |
| `primary` | `#17564E` | **8.18** | 8.48 | `#58C6B4` | **8.94** | 8.11 |
| `secondary` | `#5B3E9B` | **7.77** | 8.05 | `#B79BF5` | **7.95** | 7.21 |
| `success` | `#1F6B39` | **6.29** | 6.52 | `#62CE88` | **9.43** | 8.55 |
| `info` | `#10566B` | **7.90** | 8.19 | `#5CC9DC` | **9.55** | 8.67 |
| `warning` | `#8A5000` | **6.28** | 6.51 | `#E7AF52` | **9.38** | 8.51 |
| `danger` | `#A82018` | **7.03** | 7.28 | `#FF7C73` | **7.38** | 6.70 |
| **HIGH FOR ITS COHORT** | `#A3401A` | **6.13** | 6.35 | `#FF9A6B` | **8.88** | 8.06 |
| **LOW FOR ITS COHORT** | `#1B5E8C` | **6.70** | 6.94 | `#74BCF2` | **9.00** | 8.17 |
| **AT THE 1975-76 FLOOR** | `#6B3E9E` | **7.22** | 7.48 | `#C6A2F2` | **8.68** | 7.87 |
| **DOES NOT EXPLAIN ITSELF** | `#8A5000` | **6.28** | 6.51 | `#E7AF52` | **9.38** | 8.51 |
| **NOT ON THE ROLL** | `#5E564A` | **6.97** | 7.23 | `#C2B6A0` | **9.24** | 8.39 |
| **NOT COVERED** | `#5E564A` | **6.97** | 7.23 | `#C2B6A0` | **9.24** | 8.39 |

**The one shared class-break set — the same five fills on both sides of the divider, in both modes.** The
ramp is **viridis**, and the choice is load-bearing rather than decorative: it is perceptually uniform, it
is safe for every common colour-vision deficiency, and — because this output gets printed and photocopied
into an appeal packet — **it stays monotonic in greyscale**, so band 5 never reads lighter than band 4 on
paper. Each fill is paired with a text token per mode that clears 4.5:1 for the legend row, the table cell
and the parcel card.

| Class | Fill (both modes) | Light text | vs bg | vs panel | Dark text | vs bg | vs panel |
|---|---|---|---|---|---|---|---|
| band 1 — lowest | `#440154` | `#4B1A5C` | **12.66** | 13.11 | `#C79BE0` | **8.10** | 7.35 |
| band 2 | `#3b528b` | `#33497D` | **8.48** | 8.79 | `#8FA9DE` | **7.84** | 7.11 |
| band 3 | `#21918c` | `#1A6F6B` | **5.74** | 5.95 | `#5FD3CC` | **10.28** | 9.33 |
| band 4 | `#5ec962` | `#2E6B22` | **6.25** | 6.48 | `#8EE38F` | **11.92** | 10.82 |
| band 5 — highest | `#fde725` | `#6B5A00` | **6.56** | 6.80 | `#F0DE6A` | **13.53** | 12.28 |

**76 measurements, every one at or above 4.5:1, the lowest 5.74:1.** `border` (`#DCE0DC` light, `#29323B`
dark) measures **1.29:1** and **1.42:1** and is **non-informational by construction** — no state in this
application is ever carried by a border alone.

**Four rules the palette obeys, each with its reason.**

- **The two sides share one ramp, and that is the whole device.** Because the same five fills mean *value
  band* on the left and *base-year band* on the right, **a parcel that does not change colour as the divider
  crosses it is a parcel whose assessment is explained by its base year.** Give the two sides different
  ramps and the signature loop stops working.
- **The four data states get their own hues, never a grey.** A grey reads as *absence*; **NOT ON THE ROLL**,
  **NO BASE YEAR ON THE ROLL**, **AT THE 1975-76 FLOOR** and **NOT COVERED** are *statements about the
  record*, and each is a statement worth making. **NOT COVERED** is additionally **dashed**, so the
  distinction between *we did not bind this county* and *this parcel is off the roll* survives a photocopy.
- **SHARED LOT is a cross-hatch, not a colour.** It qualifies the denominator, not the value; it must be
  legible on top of any of the five bands; and it must not consume a hue the reader is already using to read
  magnitude.
- **Polygon fills are 40/255 alpha (0.157)**, so the parcel surface, the shared-lot hatch and the county
  frame stack readably over the basemap. Numerals are tabular.

**Basemap gallery — the shared keyless catalog (updated 2026-10-13).** The gallery is the `@strata/map-controls`
catalog (Recommended + More, licence-tagged, every entry keyless). The theme pair is the catalog's
**faint-shading pair — `vt-gray` (OSM Gray, VersaTiles) for light and `vt-gray-dark` (OSM Gray Dark) for
dark**, both keyless VersaTiles GL styles tagged `commercial-ok` and paired with each other. Not the
catalog's default OpenStreetMap pair, and the reason is the device: the parcel fills are translucent and the
whole argument is *whether a parcel's colour changes across the divider*, so a busy ground (OpenStreetMap's
pinks, greens and blues) tints the same band differently from block to block; a grey ground does not. The
live suite probes both styles **as styles** — HTTP 200 with CORS, GL version 8, no key anywhere, every host
they delegate to (tiles, glyphs, sprite) the style's own keyless host, and **two different tiles that
differ**. **OpenFreeMap is removed** (the catalog deny-lists it); a legacy `openfreemap-*` / `carto-*-gl` id
resolves through the catalog's aliases. **The CARTO raster CDN is not offered**, and bare raster
OpenStreetMap answers a client outside its usage policy with a placeholder — both pass every textual check. Ink-coloured map layers are **re-painted on every light-to-dark flip**,
because MapLibre paint expressions cannot read CSS custom properties.

**Visual character, in two sentences.** A quiet paper-white instrument whose only saturated objects are the
five band fills, so the eye goes straight to the one thing that matters — whether a parcel's colour changes
as the divider crosses it. The loudest thing on the page is the divider itself, because dragging it *is* the
argument.

### 2.7 Capability sweep — every major capability, used or refused with its reason

| Capability | Where this design uses it — or why it is deliberately not used |
|---|---|
| **Layout: `swipe`** | **The protagonist.** Two co-located `map` widgets, `initial: 50`, the right pane clipped by the divider. The one place in this library where a swipe is not a garnish: the two panes are the same features on the same ground, so the divider is a comparison rather than a transition. |
| **Layout: `splitter`** | The spine of page 1 — controls, stage, parcel card at 22/56/22 with per-pane minimums, dragged by divider and by arrow key. Right here because all three *are* content: the frame, the picture and the answer. |
| **Layout: `panel`** | The controls rail, `dock:"left"`, `width:300`, `minWidth:240`, `maxWidth:420`, collapsible. On a phone it becomes `dock:"bottom"` and closed. The authored width is where it opens, not where it stays. |
| **Layout: `section` `mode:"fixed"`** | The stage box, so the swipe holds exactly its share of the width and the two maps stay the same size — which the divider's `clipPath` depends on. |
| **Layout: `header` / `footer` / `splash`** | `header` carries the title, the use-class filter, the parcel finder, share, theme switch, page navigation and the **persistent notice**. `footer` carries the shared legend, the divergence readout and the comparables. `splash` teaches the divider in one sentence, `once:true`. |
| **Layout: `views` + `mapState`** | **Not used.** Tabs that swap map state would put a second navigation beside the divider, and the divider is the navigation. |
| **Layout: `window`** | **Not used.** It would have held the parcel dossier, but a `window` opens on a `showHide`/`navigate` action and the only natural opener is `buttonClick`, which has no shipped emitter (§4 **V19**). The card lives in the right pane instead, always visible. |
| **Layout: `accordion` / `grid` / `flow-row` / `card`** | **Not used.** One rail, one stage, one card, one table. An accordion would hide the divergence readout, which must never be hidden. There is no card gallery here, and **a removable chip row is a neighbouring product's navigation** (§2.12). |
| **Multi-page** | Two pages (§2.3), navigated by `page-nav`. **Page 1 alone answers the purpose sentence.** |
| **`map`** | Two instances, `mapId` `map-value` and `map-base`, co-located inside the swipe. The house chrome cluster on the left map only — a second set of controls behind a clipped divider is a control the reader cannot reliably hit. `cluster:false` everywhere: a cluster bubble over a parcel choropleth would invent a symbol that means nothing here. |
| **`legend`** | **One legend for both surfaces**, in the controls rail, `interactive:true`, and **`props.layers` deliberately omitted** so it reads the store live and follows layer visibility in the same frame. Its click-to-hide and shift-click-to-isolate **replace the skeleton's band picker**, which was authored on the unshipped `buttonClick` (§4 **V19**). |
| **`kpi` (`stat` + `dataSource`)** | Five: parcels in scope, the divergence share, the median within-page rank agreement, the share at the 1975-76 floor, and on page 2 the net roll total. All bound `fromWidget:"readout"` or by value, so they recompute with no wire. |
| **`gauge`** | **Not used.** A dial is honest only where there is a target, and there is no correct level of divergence. A gauge would imply one. |
| **`table`** | Five: the comparables (source-bound, virtualised, `oidField:"OBJECTID"`), the coverage table, the provenance table, and on page 2 the by-place floor table and the 129-row does-not-explain-itself list. |
| **`chart`** | One, on page 2: the base-year cohort histogram over the whole current roll. Emits `categorySelect`, which cross-filters the two page-2 tables. |
| **`stacked-bar`** | The legend strip in the footer — the five band edges drawn to width so the class widths are visible, which a swatch list cannot show. |
| **`carto`** | **Not used.** A brushable cross-filter rail with a removable chip row is a neighbouring landlord product's navigation and is barred here (§2.12). |
| **`filter`** | One: the use class, in the header. It is the only place a `definitionExpression` is authored by the reader, and it drives both maps and the readout. |
| **`query`** | One: the parcel finder (AIN or situs address). It **runs** against the bound source and publishes rows as an output, so it does not collide with the `filter` — a `filter` writes a definition expression, a `query` returns records. |
| **`date-filter`** | **Not used.** The roll is one vintage. A date control would imply a series that does not exist, and a time page is barred here (§2.12). |
| **`feature-info`** | The parcel card. Tracks the bound source's selection with **no connection needed**. |
| **`data-actions`** | Zoom / flash / view-in-table / **export** / clear on the current selection, and the shipped route to the parcel evidence sheet until `buttonClick` lands. |
| **`share`** | Deep link and embed snippet, so a reading — use class, comparable set, band — round-trips to a colleague. |
| **`theme-switch`** | `initial:"light"`, matched to `theme.mode`; the basemap follows the mode. |
| **`placeholder`** | **None.** Both gaps this design met are filled by the two §2.9 widgets, each of which ships a working fallback built from registry widgets — so there is no design-time slot anywhere in the layout. |
| **`weighted-overlay`** | **Not used, and specifically refused.** A rail of weights driving a composite score is a live sibling's flagship device in this same category (§2.12), and it would be wrong here anyway: an assessment is not a score and nothing in this application is ranked. |
| **`analysis` (the Turf shell)** | **Not mounted at runtime.** Used at **build time** for the assessor-map-page centroids and the band-edge cut (§5 step B). Nothing here is a geometric operation the reader performs. |
| **`draw` / `measure`** | **Not used.** A drawn footprint is the land-screening sibling's device (§2.12); this application's unit is a parcel the county has already drawn, and a hand-measured distance beside a statutory comparable rule would invite exactly the wrong reading. |
| **`near-me`** | **Not used.** A ring is not the comparable set — the statute asks for *sufficiently near in location and alike in character*, and the assessor map page is the county's own answer to that. A radius would substitute our judgement for theirs. |
| **`add-data`** | **Not used at runtime.** A firm that licenses a sales extract pushes it in **at build time** as an additional layer, at which point the section 402.5 comparable becomes available *to them* and still not to us — and the boundary text changes to say so rather than being quietly dropped. |
| **`bookmarks` / `status-bar` / `controller` / `elevation`** | **Not used.** The two pages are the only viewpoints worth saving; the map's `scale` control covers what a status bar would say, and **no caveat may ever live in a transient readout**; one rail is not a tool dock; there is no terrain question. |
| **`button` / `menu` / `list` / `gallery` / `image` / `video` / `embed`** | **Not used as endpoints.** `buttonClick` is not a shipped emitter, so a button wired to nothing is worse than no button; there is no media here. |
| **`sparkline`** | **Not used.** A sparkline implies a series; every figure here is one reading of one roll. |
| **`divider`** | **Not used** — the splitter edges and the swipe divider already carry the structure, and a third kind of line would read as a fourth pane. |
| **The county's own cached tiles** | **Available and deliberately not used.** §4 **V6** shows the service is a `singleFusedMapCache` with 21 levels of detail, and §4 **V23** fetches two real PNGs from it. They carry the county's own `simple` renderer — grey outlines — so they cannot express our class breaks, and a raster parcel picture under our own vector parcels would double every line. Recorded because a builder will find the endpoint and should know why it is not bound. |
| **Connections / the WIF** | 16 live connections (§2.5a) plus six widgets linked by `dataSource` with none. All five steps of the signature loop work end to end. |
| **DataSource linking (`layerId` / `sourceId` / `fromWidget`)** | **The architecture, not a garnish.** One `readout` output feeds five widgets by `fromWidget`; `layerId` binding links the use-class filter to both maps for free. |
| **`FileDataSource`** | The baked page surface and the band-edge file (§5 step B) are loaded as local resources inside the perimeter. |
| **`RestDataSource`** | **Not used.** The one live source is an ArcGIS feature layer, which the map spec binds directly. |
| **`StreamDataSource`** | **Not used.** A roll changes once a year. A polling source would imply a currency this data does not have. |
| **`@strata/processing`** | Build time only: `centroid` and `aggregate` for the 87,640 page points, and the quantile cut for the band edges. **No buffer, no hexbin, no hotspot** — a ring is not a comparable set and a hotspot of 2.37 million parcels reproduces the population map. |
| **`@strata/arcade`** | Band symbology on both surfaces from the baked edges; the **SHARED LOT** hatch predicate on `UseCode`; the **AT THE 1975-76 FLOOR**, **NO BASE YEAR** and **NOT ON THE ROLL** state expressions. **Not** used for the value-per-lot-square-foot arithmetic — that is a column a reviewer must be able to read, so it is computed once and written down. |
| **`@strata/export` (PDF / report / CSV / atlas)** | The **parcel evidence sheet**: the parcel, its two bands, its reading in words, its comparable assessments with the section 402.5 rule printed above them, the two statutory doors with the one that is open, every number's source and vintage, and the full scope notice verbatim. Plus a CSV of the comparable set and an image export. **Every export repeats the notice, and every export says "assessments, not sales."** |
| **`@strata/plugin-search`** | **Not used.** Address geocoding would resolve a street address to a printed verdict, which is a neighbouring product's shape (§2.12) and is the wrong act here. The parcel finder searches the roll's own `AIN` and `SitusFullAddress` columns instead — it finds a row in a register rather than geocoding a person's home. |
| **`@strata/plugin-routing`** | **Not used.** No travel time enters this application, so no routing engine is named and no "car assumed" caveat is needed. |
| **`@strata/plugin-timeslider`** | **Not used.** The roll is a single vintage and the base year is an attribute, not a time dimension. Sliding it would animate a cohort as though it were a history. |
| **`@strata/plugin-statusbar`** | **Not used** — see `status-bar`. |
| **Structured theme (roles / type scale / motion / states)** | Full `ThemeSpec`: eight semantic roles, measured contrast in both modes (§2.6), the theme stylesheet's hover/focus/active states, and a `kpi` `overrides` block for tabular numerals. |
| **Basemap follows the theme** | Default behaviour, no wiring, on **both** maps (one chrome, `maps: [map-base]`); `theme.basemap` pins the pair to `vt-gray` / `vt-gray-dark` (the catalog's faint-shading pair), both probed keyless as styles by the live suite. |
| **Animation (`animate` / `animateOptions` / `autoPlay`)** | `fade` on the parcel card and on the comparables rows, at `--strata-motion-base`. **Nothing on the map containers and nothing on the divider** — a divider that animates is a divider that lags the hand. **`autoPlay` is specifically refused**: a swipe that swept itself would look like an argument arriving on its own. |
| **Editing / `applyEdits` / `updateRecord`** | **Not used, and structurally barred.** Analytics only: no per-feature write path anywhere, so the application runs identically on a read-only server and on a writable one because it never writes to either. There is no appeal queue and nothing is submitted anywhere. |
| **Row-level entitlements** | **Not used.** Every field bound here is already published to the public without a key; there is nothing to entitle. |
| **`i18n` / bilingual** | **Deliberately not used — English-only product decision.** The application ships one language: no `lang-switch` widget, no `I18nProvider` Arabic locale, no RTL mirroring, no bilingual field aliases, and no bilingual popup, legend or indicator labels. Text direction is **LTR throughout**, and every label, alias, caption, chip, export header and PDF string is English. Every instrument this application is argued in is English. |
| **`pmtiles` / `vector-tile` / `cog` / `imageserver`** | **`vector-tile`** for the basemap styles only. No raster surface is read here, so no image service and no cloud-optimised raster; and the two-tier design (§2.1(a)) means no parcel tile pyramid is needed. |
| **`@strata/studio`** | Not part of the shipped application; available to the builder for visual adjustment of the `AppLayout` after the first render. |

### 2.8 Data bindings — widget → layer → field(s) → where verified

| Widget | Layer | Field(s) | Verified in |
|---|---|---|---|
| `map-value` surface | `parcels-value` | `OBJECTID`, `AIN`, `Assr_Map`, `UseType`, `UseCode`, `Roll_Year`, `Roll_LandValue`, `Roll_ImpValue`, `Shape.STArea()` → computed `vps`, `v_band`, `shared_lot` | §4 **V1 V2 V6 V7 V8 V9** |
| `map-base` surface | `parcels-base` (the same service, second renderer) | `OBJECTID`, `AIN`, `Roll_LandBaseYear`, `Roll_ImpBaseYear`, `Roll_Year` → computed `b_band`, `at_floor`, `no_base_year` | §4 **V3 V4 V5** |
| tier A on both surfaces | `pages` (baked) | `page`, `n`, `median_vps`, `median_baseyear`, `div_share`, `p1975_share`, `page_rho`, `lat`, `lon` | §4 **V13 V15**; baked in §5 step B |
| `useclass` | `parcels-value` | `UseType` (9 values incl. null), `UseCode` (1,075 values) | §4 **V9** |
| `find` | `parcels-value` | `AIN`, `SitusFullAddress` | §4 **V1** |
| `readout` · `k-scope` · `k-diverge` · `k-agree` · `k-floor` · `comparables` | *(output of `readout`)* | `AIN`, `vps`, `v_band`, `b_band`, `diverges`, `reading`, `at_floor`, `shared_lot`, `page_rho` | derived; every input traced above |
| `parcel` | `parcels-value` | all of the above plus `Roll_HomeOwnersExemp`, `Roll_RealEstateExemp`, `YearBuilt1`, `SQFTmain1`, `UseDescription` | §4 **V16** |
| `legend-shared` · `legend-strip` | *(the baked band edges)* | five value edges, five base-year edges | §5 step B |
| `coverage` · `coverage2` | `counties` (baked from the state frame) | `POLYGON_NM`, `bound` | §4 **V17 V18** |
| `cohort` | `parcels-base` | `Roll_LandBaseYear` grouped, 57 classes | §4 **V3** |
| `places` | `parcels-base` | `SitusCity`, `Roll_LandBaseYear` | §4 **V13** |
| `unexplained` | `parcels-base` | `AIN`, `SitusCity`, `UseType`, `Roll_LandBaseYear`, `Roll_ImpBaseYear`, `YearBuilt1` | §4 **V4** |
| `provenance` | *(static)* | figure, source, vintage | §3 |

**The fields deliberately NOT bound, and the rule that drops them.** The bound set is an **explicit
allow-list**. Everything outside it is dropped, and two exclusions are named because they are decisions
rather than omissions:

- **`SitusFullAddress`, `SitusHouseNo`, `SitusStreet`, `SitusUnit`, `SitusAddress` are never rendered on the
  same row, popup, table line or export line as `Roll_HomeOwnersExemp`.** A homeowners' exemption is claimed
  only on a principal residence, so the pair asserts that *a natural person lives at this specific address* —
  an inference the county has not published and this application will not manufacture. The exemption is
  reported as **an aggregate share and a map band**; the parcel card says *"homeowners' exemption: yes"*
  **with the address suppressed on that line**. §4 **V16** measures the exposure: **891,373 parcels of the
  current roll, 37.6 %, carry a homeowners' exemption**, and the amount is `$7,000` on 890,505 of them, so
  the field is a near-binary residence flag rather than a money column. The other three exemption columns
  are treated no differently.
- **The six `LegalDescLine*` columns and `LegalDescription` are dropped entirely.** A legal description is a
  conveyancing instrument; rendering it in an analytics surface invites a reader to treat the application as
  a title search, which it is explicitly not.

**And the field that is not there at all.** §4 **V2** probes `OwnerName` directly and the service answers
HTTP 400 because the column does not exist. **Los Angeles County publishes the roll without the owner**, so
the identity rule costs this application nothing — but the allow-list is written as though it did, because
the next county bound may not be so clean.

### 2.9 New-widget blocks

Two, and only two. Both exist because a shipped **dispatcher** cannot express the behaviour, not because a
shipped **widget** is missing — the design exhausted the registry first, and the assumption rail, the score
panel and the ranked list were never reached for because this application ranks nothing.

**Registry key: `swipe-sync`.**
**Purpose:** hold two `map` widgets in camera lockstep so the swipe divider compares the same ground on both
sides.
**Props:** `maps` (array of `mapId` strings, exactly two), `primary` (which one owns the camera when both
move in the same frame), `disabled?`.
**Emitted triggers:** none. It is a mechanism, not a source.
**Honored actions:** none.
**`dataSource`:** none — it reads no data.
**How it reaches the maps:** through the app's **MapRegistry** (`useMapInstance(mapId)`), which is the
shipped, sanctioned route for a map-tool widget to reach a sibling map. The component charter asks a new
widget to drive the map *through the store*; there is no store camera API, and this widget mirrors a camera
rather than changing map state, so it takes the map-tool route and this recipe records the tension rather
than hiding it. It writes nothing to the store, emits nothing on the bus, and enters no undo history.
**Day-1 fallback, and it is a working application rather than a stub:** the two maps already share one bus,
and the shipped store binding flies **every** bound map on a `featureSelect` or `zoomTo`. So without
`swipe-sync` the panes **re-align on every parcel selection and every comparables row click** — connections
7, 10 and 12 — and drift only while the reader free-pans. The fallback ships with the divider's label
reading *"panes re-align when you pick a parcel"* so the behaviour is stated rather than discovered.

**Registry key: `divergence-readout`.**
**Purpose:** turn a scope into scored rows and three numbers — assign each parcel its value band and its
base-year band from the fixed edges, compute the scope's divergence share and median within-page rank
agreement, publish the scored rows as an output, and emit the comparable set as a filter.
**Props:** `layerId`, `bands` (default 5), `threshold` (bands of disagreement that count as divergence,
default 2), `edgesRef` (the baked band-edge file), `scopeLabel`, `maxComparables?`.
**Emitted triggers:** `recordsChange` (the scored rows, consumed by five widgets via
`dataSource.fromWidget`) and **`filterChange`** carrying `Assr_Map='<page>' AND Roll_Year='2026'` when a
parcel is selected — a shipped trigger, so connections 8 and 9 are ordinary declarative wiring.
**Honored actions:** `filter` (re-scope by use class) and `showStatistics` (re-scope by extent), both by bus
subscription.
**`dataSource`:** `{ layerId: "parcels-value" }`; it queries **through the resolved source**, never around
it.
**Why it is not three widgets:** it has one job — *scope in, scored rows out* — and splitting it would make
two widgets that cannot be used apart.
**Day-1 fallback:** a `filter` widget on `Assr_Map` feeding a `table` bound to `parcels-value`, plus `kpi`
cards with plain `stat` counts. The reader picks the assessor map page instead of clicking a parcel, and
gets the comparable set and the counts without the rank arithmetic. **The county tier is unaffected**,
because the baked page surface already carries `div_share` and `page_rho` per page — so the divergence
readout still has real numbers at city scale even with this widget missing.

### 2.10 The number that is new

**The share of assessed value explained by *when*, rather than by *what*, reported at the grain a reader can
act on.** It is the reason the application exists, it is measured in §4, and nothing read in the study
pass reports it.

Measured over two whole cities of the current roll, residential parcels only, grouped by the county's own
assessor map page (§4 **V13**):

| Scope | Pages with 8+ scored parcels | Parcels | Median within-page rank agreement | Parcels disagreeing by 2 bands or more |
|---|---|---|---|---|
| Agoura Hills | 188 of 249 | 6,731 | **0.826** | **11.5 %** |
| Santa Monica | 582 of 655 | 20,555 | **0.781** | **18.9 %** |

**Read it plainly.** On a typical Los Angeles County block, **about four fifths of the rank order of what
neighbours are assessed at, per lot square foot, is the rank order of when they bought.** In one worked
block of 27 near-identical houses — all built 1958-59, all on lots between 10,983 and 12,181 square feet,
all the same use code — assessed totals run from **$95,955 to $1,764,600, an 18.4-fold spread**, and the rank
correlation between what they pay and when they bought is **0.926** (§4 **V13**). **One of those 27 parcels
diverges by two bands or more.** That parcel is the only one on the block for which the phrase *"my
assessment looks high"* has a cause other than the statute.

**And the number varies by place, which is what makes it a measurement rather than a slogan.** Santa Monica
diverges more than Agoura Hills, and §4 **V9** says why: nearly half its residential parcels are unit
interests sharing a lot, so a per-lot denominator is doing less work there. **The application reports the
figure twice — over all parcels and over sole-lot parcels only — and names the difference.** A single
national constant would have been easier to sell and would have been false.

**The two supporting numbers, both read straight off the roll.**

**One — the parcels still at the statutory floor.** **163,455 parcels, 6.89 % of the current roll**, carry a
land base year of **1975**: not reassessed since Proposition 13 took effect. And the share is a **25-fold
spread across the county** — from **16.08 %** in one place to **0.63 %** in another, over the 74 situs
places with 5,000 parcels or more (§4 **V13**). That is the structural readout the officer across the
counter opens the application for, it needs no market value, and no page read in the study pass publishes it.

**Two — the 129 rows that do not explain themselves.** On the current roll: **124 parcels carrying the
`'0000'` base-year sentinel**, **4 carrying a base year below the 1975-76 statutory floor** (`1974`, `1974`,
`1970`, `1915`), and **1 carrying `'2027'` — a base year a year beyond the roll year itself**. Under Revenue
& Taxation Code section 80 an error in setting a base year that does **not** involve a judgment of value may
be raised in **any year it is discovered**, outside the four-year window that binds a value challenge.
**This is the one place where the roll alone produces something an owner can take to a counter**, and it is
produced by reading a published register carefully rather than by valuing anything. It is offered as
*"this row does not explain itself — ask"*, never as a determination that the roll is wrong.

**The honest fourth number, and it is the one that earns trust.** The county's own 2026 roll announcement
puts just under **16,000 parcels — 0.66 % of real-property parcels** — assessed below their Proposition 13
trended base-year value. **The decline-in-value door is therefore shut for roughly 99.3 % of the county in
the current roll year, and the application says so, per parcel, before the reader spends anything.** An
instrument that tells most readers not to file, using the county's own numbers, is the thing neither end of
this market is willing to sell them.

### 2.11 The boundaries, restated as rules this design obeys

*These are stated here in the recipe's own words, as rules, so that a builder never has to look them up.
They are not negotiable by a later pass, and each one names what it forbids in this design.*

1. **WE ASSEMBLE THE EVIDENCE; THE VALUER SIGNS IT.** No opinion of value on any individual property. No
   market value, no capital value, no rent, no yield, no residual land value, no automated valuation output,
   and **no "estimated market value" field a reader could quote**. It is on screen in the persistent notice
   and repeated verbatim in every export. Conformance to the professional valuation standards is the
   valuer's obligation, never the software's — this application produces no value, so it triggers none, and
   it says so where the reader can see it.
2. **NEVER OWNER IDENTITY.** No owner name and no natural person's address in any layer, popup, table or
   export. Bound fields pass an **explicit allow-list** (§2.8). **The field this design dropped by name:
   `OwnerName` — probed directly and confirmed absent from this service (§4 V2)** — and, because the next
   county bound may not be so clean, the allow-list also names `OWNER`, `NAME`, `CARE_OF_NAME`,
   `OWNER_STATUS`, `MAIL1`, `MAIL2`, `MAIL_CITY`, `MAIL_STATE`, `MAILING_ZIP` and `FOREIGN_ADDR_1..3` as
   permanently excluded, because a neighbouring California county publishes all twelve. **And the one live
   pairing this design constrains:** a situs address and a homeowners' exemption are never rendered on the
   same row, popup line or export line (§2.8).
3. **LICENSED DATA IS NAMED AND EXCLUDED.** CoStar, LightBox, Regrid, ATTOM, Reonomy, Placer.ai,
   SafeGraph and Foursquare may be named as the incumbent source and as an **optional customer-supplied
   input**. None is shipped, mirrored, or used to derive a shipped figure. **Answering an anonymous HTTP
   request is not a licence**, and a vendor-derived parcel layer republished inside a public agency's stack
   is still licensed — §4 **V18** records the statewide vendor layer that answers 13.1 million rows to an
   anonymous request and states its originator in its own `copyrightText`. It is named and never bound.
4. **NO FOOTFALL, NO LEAKAGE OR SURPLUS, NO SALES FORECAST.** This application observes no visits, models no
   retail flow and forecasts nothing. The only open California visit data is the 19 April – 9 May 2020
   lockdown window, and it is not bound here at any grain; the only public California retail-receipts source
   reports by permit holder's city rather than store location. None of it appears in this design.
5. **THE PARCEL FRAME IS NAMED, NOT ASSUMED.** There is **no queryable statewide California parcel service**
   — §4 **V17** re-confirms the statewide layer answers `query` with *"Requested operation is not supported
   by this service"*. **One county of 58 is bound: Los Angeles.** The row count actually returned is printed
   (2,432,860 rows; 2,372,157 on the current roll; 60,677 carrying no roll year). **The other 57 counties
   render NOT COVERED, dashed, never as empty ground and never as zero.** Where the tier-A surface reads an
   assessor map page instead of a parcel, the legend says so and says what it costs: a page-level median
   hides the spread inside the block, which is the very thing tier B exists to show.
6. **A SCREEN, NEVER A DETERMINATION.** Not a title search, not an entitlement or zoning determination, not
   a Phase I, not a tax assessment of record, not legal advice, and not a recommendation to file. On screen
   in the persistent notice and in every export.
7. **ANALYTICS ONLY — NO PER-FEATURE WRITE PATH.** There is no queue, no triage surface, no case record and
   nothing propose-only, because there is nothing to propose to. The application runs identically on a
   read-only server and on a writable one **because it never writes to either**.
8. **ON-PREM BEHIND THE PERIMETER.** No keyed provider anywhere: the one data service and both basemaps are
   keyless and were probed as the application calls them (§4 **V1**, **V24**). No cloud round-trip, no
   geocoder, no routing engine, no analytics beacon. The one build-time download (§5 step B) is a bulk pull
   the operator runs inside their own network.
9. **NEVER SILENTLY TRUNCATE.** Every count on screen carries its denominator: *"1 of 58 counties"*,
   *"27 of 27 comparables shown"*, *"188 of 249 assessor map pages had 8 or more scored parcels"*,
   *"60,677 parcels carry no roll year"*. §4 **V15** is the reason this is a rule rather than a nicety: a
   group-by statistics query on this service **caps at 1,000 groups with `exceededTransferLimit: true` and
   ignores `resultOffset`**, so a distinct-value list is silently short by construction unless the build
   asserts otherwise.
10. **NEVER ASSUME THE OBJECT ID, AND NEVER ASSUME A NUMBER IS NUMERIC.** §4 **V1** shows this layer reports
    **`objectIdField: null`** while publishing a working `OBJECTID` column — so the id is bound explicitly
    and read-only, never inferred. §4 **V3** shows the single most important field in the product, the base
    year, is **String-typed**, and a numeric predicate against it returns HTTP 400 with an empty `details`
    array. Every base-year filter, sort, class break and histogram casts explicitly, server-side and
    client-side.
11. **EVERY NUMBER CARRIES ITS SOURCE AND ITS VINTAGE, ON THE FACE OF THE APPLICATION.** The provenance
    table is a permanent element of the controls rail, not an about page.
12. **ENGLISH ONLY.** One language, LTR throughout. No `lang-switch` widget, no `I18nProvider` locale, no
    RTL mirroring, no bilingual field aliases, and no bilingual popup, legend, indicator, chip, export
    header or PDF string. The capability sweep (§2.7) carries the row explicitly, because an omitted row
    would read as an oversight rather than as a decision.

### 2.12 The sibling devices this design must avoid

*Every device below is owned by another application in this product family. This section is written to stand
alone: nothing here points at another file, and every prohibition is stated rather than cited.*

**Devices already shipped by a live sibling in this same category, and reserved. None may be reused, in any
skin, at any scale, on any page.**

1. **The five-weight assumption rail that renormalises to 100** — a left-hand column of criterion weights
   where moving one silently rebalances the others so the set always sums to 100, and the whole application
   re-reads from it.
2. **The decomposed slate** — a ranked column of candidates where each row's score bar is broken into its
   weighted criterion contributions, read left to right inside the bar.
3. **The flip margin and its ROBUST / FRAGILE verdict** — between each adjacent pair of ranks, the smallest
   single-weight change that would reverse that pair, printed as a chip with a two-state verdict against a
   stated fragility threshold.
4. **The site dossier with its nine-bucket household-income distribution** — a per-candidate page carrying an
   income histogram in nine published buckets, a competitor table by industry code, an evidence list with
   per-source vintages and a state-statute context note.
5. **The open · expand · close estate page** — the same score run over the customer's existing sites, with
   the three verbs as tabs, each carrying its own saved map state.
6. **The printable committee packet** — a modal, dark-on-white document generated from live application
   state, carrying the ranked table, each pair's flip margin, the fragility rule in words, the selected
   site's evidence and the scope disclaimer.
7. **Deep-linkable weights** — a weight set travelling in the URL so a generated packet is reproducible from
   its link.
8. **The incorporated-city versus unincorporated-county jurisdiction read** — resolving a point to a named
   city or, failing that, to *"unincorporated — county jurisdiction"*, never to a blank.
9. **Areal apportionment across partially covered tracts** — splitting a tract's population by the fraction
   of its area inside a study shape, with whole-tract counting named as the error it is.

**Concretely, this application must not:** lead with a rail of weights · rank parcels by a weighted composite
score · print a sensitivity or flip margin between two ranks · generate a committee-style decision packet as
its centrepiece · run a three-verb estate page · make a nine-bucket income histogram its demographic device ·
or resolve a parcel to a jurisdiction as a product. **An export is fine; an export shaped as that committee
packet is not** — which is why §2.7's export is a *parcel evidence sheet* about one parcel and its
comparables, and carries no ranking, no score and no decision. **The tripwire:** if a reviewer can point at
any surface in this application and say *"which one is best?"*, the design has drifted, because nothing here
is better or worse than anything else — it is only explained or unexplained.

**Devices owned by applications in neighbouring categories. Reserved, and not reusable here.**

- **The per-address peril sheet** — one pin, one address, a grid of synchronised single-peril panes each
  carrying its own class, its own vintage and its own dashed line to the nearest differing boundary,
  assembled into a statutory-style disclosure sheet whose panes are deliberately never averaged into one
  grade. **This application assembles no per-address sheet and computes no peril score.**
- **The per-asset exposure score** — every asset scored on each peril's own published severity rungs, with a
  stepper that re-scores the portfolio in place, a band-change counter naming the movers, and a per-asset
  decomposition. **This application scores nothing and prints no stepper.**
- **The scenario-pathway comparison** — two synced panes stepping a horizon with a divergence readout.
  **This is the shape this design most nearly rhymes with, and the distinction is exact: the two panes here
  are one roll's two columns at one moment, not one asset's two futures stepped along a horizon.** There is
  no horizon, no stepper, no scenario and no projection anywhere in this application. **The tripwire:** if
  anything on the stage acquires a play button or a time handle, the design has drifted.
- **The limit ledger** — buckets ranked by utilisation of a board-approved line, breaches pinned to the top,
  with the denominator on screen at all times. **This application ranks nothing by utilisation of anything.**
- **The denominator bench** — a live share fraction as the navigation, with competing register definitions as
  chips above it and the spread of every other defensible reading as a band beneath, where clicking a tick on
  the band makes the whole application adopt that definition. **This application states no share fraction as
  navigation, runs no definition bench and offers no alternative-definition band. Its comparable set has one
  stated definition — the county's own assessor map page — drawn once and labelled.**
- **The from-class × to-class land-use transition matrix** — a grid of origin classes against destination
  classes over successive official survey vintages, where clicking a cell narrows the map, the table and the
  balance to exactly those acres, with a comparability ribbon greying the cycles where the classification
  scheme changed. **This application draws no transition matrix and uses no matrix grid as navigation —
  including, and especially, as a use-class-change-against-assessment read**, which is the exact form the
  temptation takes here, because this layer publishes both a use code and a base year on the same row.
- **The recourse ladder** — rungs ordered by the reader's own available action, each carrying a live count, a
  clock, a reachability bar and the governing statute printed beside the rule that assigned each item,
  including an empty rung that renders its own cause as content. **Barred here, and the bar is specific:
  appeals are not shaped as recourse rungs.** This application prints statutes and deadlines as reference
  context. It orders nothing by the reader's available action, attaches no clock or reachability bar to any
  item, and does not print a statute beside an item as a navigation device. **The tripwire:** if the two
  statutory doors ever acquire counts, clocks or an ordering, the design has drifted next door.

**Two dropped sibling solutions whose ground is barred here, not inherited.** A transaction and market-activity
product was dropped from this family; its only genuinely spatial signal — roll growth above the
Proposition 13 inflation factor as a turnover proxy — is readable off the roll this application already
binds, and **it must not be absorbed as a time page**. A property and demographics explorer was dropped for
the same structural reason, and **must not be absorbed as a parcel-attributes page**. This application has
one unit of answer and keeps it.

**And the one shape this application is not allowed to become, stated last because it is the easiest drift of
all.** If the customer is an assessor's office that wants its production register on a map, **that is a
parcel and tenure viewer maintained as a publishing duty, and this application is not sold into it.** The
assessor already owns a mass-appraisal system of record and there is a mature market supplying it. This is
the read from the other side of the counter, and the shipped text says so.

---

## 3. Data sources

**One live service, two baked files derived from it, one static frame, and two basemap styles. Nothing else.
Every row was reached anonymously, keyless, from a browser origin, on 2026-09-03.**

### 3.1 The bound layers

| Layer id | Role | Authority | URL | Fields used | Vintage | Licence | The trap |
|---|---|---|---|---|---|---|---|
| `parcels-value` | The value surface, and the only live source in the application | Los Angeles County (the county assessor's roll extract, published by the county's public GIS) | `https://public.gis.lacounty.gov/public/rest/services/LACounty_Cache/LACounty_Parcel/MapServer/0` | `OBJECTID`, `AIN`, `Assr_Map`, `UseType`, `UseCode`, `UseDescription`, `Roll_Year`, `Roll_LandValue`, `Roll_ImpValue`, `Roll_PersPropValue`, `Roll_FixtureValue`, `Shape.STArea()`, `CENTER_LAT`, `CENTER_LON`, `SitusCity`, `YearBuilt1`, `SQFTmain1` | Roll year **2026**; 2,432,860 rows, 2,372,157 on the current roll | `copyrightText` is empty; a county public service with no terms asserted | **`objectIdField` is `null` while an `OBJECTID` column exists and works** (V1) · **`Shape.STArea()` is square feet on a State Plane foot projection although the extent declares Web Mercator** (V7) · **1,181 parcels have a lot area under 100 sq ft** (V8) · **`sum` on an Integer money column returns HTTP 200 with an empty feature array above 2^31** (V10) · **`minScale` 18,057 — the layer does not draw at county scale** (V6) · **`resultOffset` paging degrades from 2.08 s to 46.61 s** (V11) |
| `parcels-base` | The base-year surface — **the same service and the same features**, bound a second time with a second renderer so the divider compares one population | as above | as above | `OBJECTID`, `AIN`, `Roll_LandBaseYear`, `Roll_ImpBaseYear`, `Roll_Year` | as above | as above | **`Roll_LandBaseYear` and `Roll_ImpBaseYear` are String-typed and a numeric predicate errors 400 with an empty `details` array; `CAST(... AS INTEGER)` and `AS FLOAT` work, `AS DECIMAL` does not** (V3) · **the `'0000'` sentinel is 124 rows in the current roll and 53,162 rows off it** (V4) · **the two columns disagree on 51,673 parcels** (V5) · **one parcel carries a base year of `'2027'`** (V4) |
| `pages` | The tier-A surface above 1:18,057 — 87,640 assessor-map-page points | derived at build time from `parcels-value` | local file, `pages.geojson` (§5 step B) | `page`, `n`, `median_vps`, `median_baseyear`, `div_share`, `p1975_share`, `page_rho`, `lat`, `lon` | derived from roll year 2026, stamped with the bake date | derived from an unrestricted county service | **26 parcels publish `CENTER_LAT`/`CENTER_LON` of exactly `(0, 0)`** and would place a page centroid in the Gulf of Guinea; they are excluded by an explicit bounds gate (V13) · a page median hides the within-block spread, which is why tier B exists |
| `band-edges` | The five value edges and five base-year edges — **cut once, used by both tiers and both sides** | derived at build time | local file, `band-edges.json` (§5 step B) | ten numbers and their labels | as `pages` | as `pages` | Not a runtime quantile. If a build recomputes them the legend stops being comparable across sessions, so the file is versioned and the application prints the edge values as numbers |
| `counties` | The **NOT COVERED** frame — 58 California counties, dashed, so the 57 unbound ones are drawn rather than left as empty ground | California state geoportal | `https://services.gis.ca.gov/arcgis/rest/services/Boundaries/CA_Counties/MapServer/0` | `POLYGON_NM`, `STATE_NM`, `FEAT_TYPE` | state boundary frame | state geoportal, no terms asserted | **`objectIdField` is `null`** — bound read-only, and the layer is baked at build time because it is 58 static polygons (V17). The obvious alternative frame carries **61 rows for 58 counties** and suffixes every name with *" County"* — see §3.2 |
| basemap | The ground | VersaTiles (OpenStreetMap-derived), from the `@strata/map-controls` catalog | `https://tiles.versatiles.org/assets/styles/gray/style.json` (light, `vt-gray`) · `.../styles/gray-dark/style.json` (dark, `vt-gray-dark`) | — | the catalog's current VersaTiles build | © OpenStreetMap contributors · ESA WorldCover 2021 · style © VersaTiles | **"Keyless" is a behaviour, not a URL.** Probed as the application calls it: the style parses, every delegate host is the style's own, no key token, and **two different tiles that differ**. *(Replaced OpenFreeMap on 2026-10-13; V24 below is the original 2026-09-03 probe of OpenFreeMap, kept as history.)* |

**One service answers the whole product.** That is unusual and it is worth stating plainly: the value
surface, the base-year surface, the comparable set, the divergence arithmetic, the cohort histogram, the
1975-floor readout and the does-not-explain-itself list all come out of **one keyless county feature layer**.
Everything else is either derived from it at build time or is a static frame.

**CORS, probed with an `Origin` header, because that is the only probe that means anything.** The county
service returns `Access-Control-Allow-Origin: http://localhost:8044` — it **reflects** the request origin —
and answers an `OPTIONS` preflight with `Access-Control-Allow-Origin`, `Access-Control-Allow-Credentials`
and `Access-Control-Allow-Private-Network`. The basemap host returns `*`. Both are browser-safe (V22).

### 3.2 Sources considered and rejected — the finding is part of the product

| Source | Why it was considered | Why it is not bound |
|---|---|---|
| **Sacramento County parcels + sales** | The **only** California county in the probe set that publishes a recorded sale price — 57,290 sales — which is the evidence Revenue & Taxation Code section 402.5 makes admissible | **It publishes no assessed value and no base year.** Its sales cannot be joined to a roll that lives in a different county, and a product that binds two counties to get a value and a transaction is comparing nothing. It also publishes **owner name and full mailing address in twelve fields**, which this application excludes by rule (V17) |
| **San Diego · Santa Clara · Orange county parcels** | Three more large county frames, all queryable and all keyless | **No assessed value, no base year, no sale price.** San Diego returns 1,089,758 rows of geometry, Santa Clara 504,648, Orange 695,451 with **four fields and no attribute of any kind**. A frame with no roll answers none of this application's questions (V17) |
| **The statewide California parcel layer** | It would have made "California" a coverage claim | **`query` is not supported at all** — the service answers *"Requested operation is not supported by this service"* and caps at 100 rows. It is draw-only (V17) |
| **The statewide vendor parcel layer** | 13,132,910 rows, richer than anything public, and it answers an anonymous request | **Licensed.** Its own `copyrightText` names a commercial originator and states no redistribution right. Answering an anonymous HTTP request is not a licence. **Named as the incumbent, never bound** (V18) |
| **The county's own cached map tiles** | A ready-made parcel picture, 21 levels of detail, two real PNGs fetched | They carry the county's own `simple` renderer, so they cannot express this application's class breaks — and a raster parcel picture under our own vector parcels would double every line (V23) |
| **The CAL FIRE county boundary frame** | The obvious county frame, and it carries clean FIPS codes | **61 rows for 58 counties** — Los Angeles, Santa Barbara and Ventura each appear twice, because their offshore islands are separate polygons — and every name is suffixed *" County"*, so `COUNTY_NAME='Los Angeles'` returns nothing. The coverage denominator *"1 of 58"* is the application's own honesty claim, so the frame that returns exactly 58 is bound instead (V17) |
| **A statewide median-home-price service** | Its name promises the one number this category most wants | **445 fields and not one of them is a price.** The payload is a standard county demographic bundle. Recorded so the next builder does not spend a day on it |
| **Any California assessment-appeals dataset** | The published brief's fourth noun | **It does not exist.** Three public-catalogue searches and a walk of the county's own service root return no California appeals data; what exists is a local-government solution **template** deployed by assessors in other states (V14) |
| **Recorded sale prices, rents, income, occupancy, floor area by unit** | The evidence a commercial decline-in-value case actually turns on | **Licensed** — the named commercial vendors — or absent from the public record entirely. Named as the incumbent and as an optional customer-supplied upload; never shipped, mirrored, or used to derive a shipped figure |

### 3.3 The synthetic lane — and this application has none

**Nothing in this application is generated. Not one figure, not one row, not one geometry.** Every number on
every screen is read from a published register or computed from published columns by arithmetic the recipe
states. That is unusual in this product family and it is the direct consequence of the question §1 ruled:
*how much of the assessment is explained by what it is, and how much by when it last changed hands* is
answerable entirely from columns one county publishes for free.

**The three lanes that would have needed generating are the three the design does not have.** Market value is
**not shipped at all**. Rents, income and occupancy are **licensed and absent**. Appeal status is
**published nowhere as data, so it renders empty with its citation** — the statutes and deadlines standing in
for it as reference text.

**So the rule that governs a synthetic lane is stated here and then not used:** a proprietary lane may be
synthetic only if it is seeded, derived from **published aggregate figures rather than from geometry**,
filtered so it cannot attach to the wrong feature, and **labelled on screen as generated wherever it
appears, in the interface and in every export** — and it is never mixed into a figure that is measured.
**This application invokes none of that, and a later pass that adds a generated lane must add the label with
it.**

---

## 4. Verify

**Probed 2026-09-03. Twenty-six traps, V1 to V26, every one with its literal output.** Every block below is
independently copy-pastable and complete in this file — **nothing here is cited from anywhere else**. Where
a probe returned a negative, the negative is recorded, because a source that disqualifies itself is a finding
rather than a failure.

Throughout, the one live service is:

```bash
U="https://public.gis.lacounty.gov/public/rest/services/LACounty_Cache/LACounty_Parcel/MapServer/0"
```

### V1 · The layer declares no object-id field, and publishes a working one

```bash
curl -s "$U?f=json"
```

```
id = 0
name = 'Parcels'
type = 'Feature Layer'
geometryType = 'esriGeometryPolygon'
objectIdField = None
globalIdField = None
displayField = 'AIN'
maxRecordCount = 1000
copyrightText = ''
capabilities = 'Map,Query,Data'
supportedQueryFormats = 'JSON, geoJSON, PBF'
extent sr = {'wkid': 102100, 'latestWkid': 3857, ...}
advancedQueryCapabilities = {"useStandardizedQueries": true, "supportsStatistics": true,
 "supportsPercentileStatistics": true, "supportsHavingClause": true, "supportsOrderBy": true,
 "supportsDistinct": true, "supportsCountDistinct": true, "supportsPagination": true,
 "supportsLod": false, "supportsQueryWithLodSR": false, "supportsTrueCurve": true,
 "supportsQueryWithDatumTransformation": true, "supportsReturningQueryExtent": true,
 "supportsQueryWithDistance": true, "supportsSqlExpression": true, "supportsTimeRelation": true,
 "supportsSqlFormat": false, "supportsQueryAnalytic": true}
nFields = 92
```

```bash
curl -s "$U/query?where=1%3D1&returnCountOnly=true&f=json"
curl -s "$U/query?where=OBJECTID%3D1&returnCountOnly=true&f=json"
```

```
{"count":2432860}
{"count":1}
```

**`objectIdField` is `null`, and a column literally named `OBJECTID` exists, is typed `esriFieldTypeOID`, and
selects correctly.** A client that reads `objectIdField` gets nothing; a client that assumes `OBJECTID`
happens to be right here and would be wrong on the neighbouring county service, whose object id is `FID`
while it also carries a decoy column named `OBJECTID`. **Bind the id explicitly and read-only.**

**The 92 fields, in the groups this application uses.** The full list was read from the same response:

```
OBJECTID OID | AIN String | APN String
SitusHouseNo SitusFraction SitusDirection SitusUnit SitusStreet SitusAddress SitusCity SitusZIP
SitusFullAddress   (all String)
TaxRateArea TaxRateCity String | AgencyClassNo Integer | AgencyName AgencyType String
UseCode UseCode_2 UseType UseDescription   (all String)
DesignType1..5 YearBuilt1..5 EffectiveYear1..5 QualityClass1..5   (all String)
Units1..5 Bedrooms1..5 Bathrooms1..5 SmallInteger | SQFTmain1..5 Integer
Roll_Year String
Roll_LandValue Roll_ImpValue Roll_PersPropValue Roll_FixtureValue   (all Integer)
Roll_HomeOwnersExemp Roll_RealEstateExemp Roll_PersPropExemp Roll_FixtureExemp   (all Integer)
Roll_LandBaseYear Roll_ImpBaseYear   (BOTH String)
SpatialChangeDate Date | ParcelCreateDate Integer | ParcelTypeCode Integer
Assr_Map Assr_Index_Map String
LegalDescLine1..5 LegalDescLineLast LegalDescription String
CENTER_LAT CENTER_LON CENTER_X CENTER_Y Double | LAT_LON String
Shape Geometry | Shape.STArea() Double | Shape.STLength() Double
```

**There is no lot-area field and no owner field.** Both facts drive the design (§2.1(c), §2.11 rule 2).

### V2 · There is no owner name and no mailing address — probed directly

```bash
curl -s "$U/query?where=1%3D1&outFields=OwnerName&resultRecordCount=1&returnGeometry=false&f=json"
```

```
{"error":{"code":400,"message":"Failed to execute query.","details":[]}}
```

**The field does not exist.** Los Angeles County publishes the **roll** without the **owner**. That is the
cleanest possible starting point for this category's identity rule and it costs the design nothing — but the
allow-list of §2.8 is written as though it did, because a neighbouring California county publishes owner
name *and* full mailing address in twelve fields (V17).

### V3 · The base year is String-typed, and a numeric predicate errors with an empty `details`

This is the single most important field in a Proposition 13 product, and it is the one stored as text.

```bash
curl -s "$U/query?where=Roll_LandBaseYear+%3C+1978&returnCountOnly=true&f=json"
```

```
{"error":{"code":400,"extendedCode":-2147220985,"message":"Unable to complete operation.","details":[]}}
```

Note the **empty `details` array** — there is nothing in the response naming the field or the cause. Three
casts, three different answers:

```bash
curl -s "$U/query?where=CAST(Roll_LandBaseYear+AS+INTEGER)+%3C+1978&returnCountOnly=true&f=json"
curl -s "$U/query?where=CAST(Roll_LandBaseYear+AS+FLOAT)+%3C+1978&returnCountOnly=true&f=json"
curl -s "$U/query?where=CAST(Roll_LandBaseYear+AS+DECIMAL)+%3C+1978&returnCountOnly=true&f=json"
```

```
{"count":248139}
{"count":248139}
{"error":{"code":400,"extendedCode":-2147220985,"message":"Unable to complete operation.","details":[]}}
```

**`INTEGER` and `FLOAT` both work and agree; `DECIMAL` does not.** The money columns are properly typed
Integers and behave normally, which is what makes the base-year trap easy to miss:

```bash
curl -s "$U/query?where=Roll_LandValue+%3E+10000000&returnCountOnly=true&f=json"
```

```
{"count":6736}
```

### V4 · The `'0000'` sentinel is 124 rows on the current roll, not 53,286 — and the off-roll population is entirely valueless

The unfiltered layer mixes two roll years and a population carrying none:

```bash
curl -s "$U/query?where=Roll_Year%3D%272026%27&returnCountOnly=true&f=json"
curl -s "$U/query?where=Roll_Year%3D%272025%27&returnCountOnly=true&f=json"
curl -s "$U/query?where=Roll_Year+IS+NULL&returnCountOnly=true&f=json"
```

```
{"count":2372157}
{"count":26}
{"count":60677}
```

Distinct roll years, confirming there are only three states:

```
[{"Roll_Year": null}, {"Roll_Year": "2025"}, {"Roll_Year": "2026"}]
```

**Now the sentinel, sliced by roll year — this is the correction.**

```bash
curl -s "$U/query?where=Roll_LandBaseYear%3D%270000%27&returnCountOnly=true&f=json"
curl -s "$U/query?where=Roll_Year%3D%272026%27+AND+Roll_LandBaseYear%3D%270000%27&returnCountOnly=true&f=json"
curl -s "$U/query?where=Roll_Year+IS+NULL+AND+Roll_LandBaseYear%3D%270000%27&returnCountOnly=true&f=json"
curl -s "$U/query?where=Roll_Year+IS+NULL+AND+Roll_LandBaseYear+IS+NULL&returnCountOnly=true&f=json"
curl -s "$U/query?where=Roll_Year+IS+NULL+AND+Roll_LandValue%3E0&returnCountOnly=true&f=json"
```

```
{"count":53286}      <- the whole layer
{"count":124}        <- the CURRENT ROLL
{"count":53162}      <- off the roll
{"count":7515}       <- off the roll, base year NULL rather than '0000'
{"count":0}          <- and NOT ONE of the off-roll rows carries any value at all
```

**53,162 + 7,515 = 60,677**, exactly the roll-year-null population. **Every one of them has
`Roll_LandValue = 0`.** So the sentinel is not a defect inside the roll — it is the marker of a parcel that
is not on the roll. Those 60,677 render **NOT ON THE ROLL**, never zero, and never inside a total.

**The full base-year histogram of the current roll — 57 classes, and every one of them printed.**

```bash
curl -s -G "$U/query" --data-urlencode "where=Roll_Year='2026'" \
  --data-urlencode "groupByFieldsForStatistics=Roll_LandBaseYear" \
  --data-urlencode 'outStatistics=[{"statisticType":"count","onStatisticField":"AIN","outStatisticFieldName":"n"}]' \
  --data-urlencode "orderByFields=Roll_LandBaseYear" --data-urlencode "returnGeometry=false" --data-urlencode "f=json"
```

```
distinct base years in current roll: 57       total: 2372157
 0000      124   0.01%      1996    31963   1.35%      2012    54354   2.29%
 1915        1   0.00%      1997    34929   1.47%      2013    61392   2.59%
 1970        1   0.00%      1998    41132   1.73%      2014    56775   2.39%
 1974        2   0.00%      1999    46980   1.98%      2015    58985   2.49%
 1975   163455   6.89%      2000    46428   1.96%      2016    64055   2.70%
 1976    14095   0.59%      2001    47226   1.99%      2017    70242   2.96%
 1977    17299   0.73%      2002    56885   2.40%      2018    69658   2.94%
 1978    20386   0.86%      2003    59490   2.51%      2019    68136   2.87%
 1979    19598   0.83%      2004    59600   2.51%      2020    69604   2.93%
 1980    18703   0.79%      2005    49085   2.07%      2021    98106   4.14%
 1981    13500   0.57%      2006    39783   1.68%      2022   106087   4.47%
 1982    11272   0.48%      2007    34262   1.44%      2023    74378   3.14%
 1983    10946   0.46%      2008    30152   1.27%      2024    75455   3.18%
 1984    22690   0.96%      2009    43935   1.85%      2025    82039   3.46%
 1985    19618   0.83%      2010    54576   2.30%      2026    42045   1.77%
 1986    23320   0.98%      2011    51335   2.16%      2027        1   0.00%
 1987    30916   1.30%      1988    28389   1.20%      1989    28321   1.19%
 1990    23572   0.99%      1991    21263   0.90%      1992    22719   0.96%
 1993    24413   1.03%      1994    29927   1.26%      1995    28554   1.20%
```

**Three findings in one histogram.** `'1975'` on **163,455 parcels, 6.89 % of the current roll** — the
Proposition 13 1975-76 lien-date floor, and a genuinely publishable fact: one parcel in fifteen in the
largest assessment roll in California has not been reassessed since the statute took effect. Four parcels sit
**below** the floor. And **one parcel carries `'2027'` — a base year a year beyond the roll year itself.**

**The 129 rows that do not explain themselves, listed.**

```bash
curl -s -G "$U/query" \
  --data-urlencode "where=Roll_Year='2026' AND CAST(Roll_LandBaseYear AS INTEGER) < 1975 AND Roll_LandBaseYear <> '0000'" \
  --data-urlencode "outFields=AIN,SitusCity,UseType,UseDescription,Roll_LandValue,Roll_ImpValue,Roll_LandBaseYear,Roll_ImpBaseYear,YearBuilt1" \
  --data-urlencode "returnGeometry=false" --data-urlencode "f=json"
```

```
{"AIN":"5742014004","SitusCity":"PASADENA CA","UseType":"Residential","UseDescription":"Single",
 "Roll_LandValue":33632,"Roll_ImpValue":194019,"Roll_LandBaseYear":"1974","Roll_ImpBaseYear":"1993","YearBuilt1":"1924"}
{"AIN":"4212005191","SitusCity":"LOS ANGELES CA","UseType":"Residential","UseDescription":"Single",
 "Roll_LandValue":164250,"Roll_ImpValue":312919,"Roll_LandBaseYear":"1915","Roll_ImpBaseYear":"1986","YearBuilt1":"1974"}
{"AIN":"2050002023","SitusCity":"AGOURA HILLS CA","UseType":"Residential","UseDescription":"Single",
 "Roll_LandValue":39999,"Roll_ImpValue":272607,"Roll_LandBaseYear":"1974","Roll_ImpBaseYear":"1974","YearBuilt1":"1973"}
{"AIN":"7572013016","SitusCity":"RNCHO PALOS VRDS CA","UseType":"Residential","UseDescription":"Single",
 "Roll_LandValue":175226,"Roll_ImpValue":33829,"Roll_LandBaseYear":"1970","Roll_ImpBaseYear":"1970","YearBuilt1":"1970"}
```

And the one with a base year in the future:

```
{"AIN":"8295009029","SitusCity":"HACIENDA HEIGHTS CA","UseType":"Residential","Roll_Year":"2026",
 "Roll_LandValue":796000,"Roll_ImpValue":496000,"Roll_LandBaseYear":"2027","Roll_ImpBaseYear":"2027",
 "YearBuilt1":"1977"}
```

**124 + 4 + 1 = 129 rows.** A person can work through 129 rows. That is what makes this the one place where
the roll alone produces something an owner can take to a counter.

### V5 · There are two base-year columns and they disagree on 51,673 parcels

```bash
curl -s -G "$U/query" --data-urlencode "where=Roll_Year='2026' AND Roll_LandBaseYear <> Roll_ImpBaseYear" \
  --data-urlencode "returnCountOnly=true" --data-urlencode "f=json"
curl -s -G "$U/query" --data-urlencode "where=Roll_Year='2026' AND Roll_ImpBaseYear='0000'" \
  --data-urlencode "returnCountOnly=true" --data-urlencode "f=json"
```

```
{"count":51673}
{"count":607}
```

**2.2 % of the current roll carries a land base year and an improvement base year that are not the same** —
new construction resets the improvement without resetting the land — and the `'0000'` sentinel lands on the
two columns very differently (124 land, 607 improvement). **The columns are not interchangeable.** The axis
is the **land** base year, named as such everywhere; the improvement base year is shown beside it in the
parcel card.

### V6 · The parcels do not draw at county scale, and the service is a fused tile cache

```bash
curl -s ".../LACounty_Cache/LACounty_Parcel/MapServer?f=json"
```

```
mapName                    "Layers"
singleFusedMapCache        true
capabilities               "Map,Query,Data"
maxRecordCount             1000
tileInfo                   {"rows": 256, "cols": 256, "dpi": 96, "format": "PNG32",
                            "origin": {"x": -20037508.342787, "y": 20037508.342787}, "lods": 21}
exportTilesAllowed         false
layers: [(0, 'Parcels', minScale 18057, maxScale 0)]
layer0 minScale=18057 maxScale=0 defaultVisibility=True
layer0 drawingInfo renderer type: simple
```

**`minScale = 18057`.** Above roughly 1:18,000 — about zoom 15 — the publisher does not draw parcels at all,
and 2.37 million polygons is not a browser payload in any case. **This is the finding that gives the design
its two tiers** (§2.1(a)). The cache's own renderer is `simple`, so its tiles cannot express this
application's class breaks (V23).

### V7 · `Shape.STArea()` is square feet on a State Plane projection, although the extent declares Web Mercator

The layer's extent reports `latestWkid: 3857`. If `Shape.STArea()` were Web Mercator square metres it would
be inflated by `1/cos²(latitude)` and the inflation would **vary across the county**. It does not. One parcel,
geometry requested in EPSG:4326, area computed on the ground and compared:

```bash
curl -s "$U/query?where=AIN%3D%272004002008%27&outFields=AIN,Shape.STArea()&returnGeometry=true&outSR=4326&f=json"
```

```
AIN 2004002008   vertices 6   centroid lat 34.2218
TRUE ground area  = 1018.3 m2  = 10961.2 sq ft
Shape.STArea()    = 11010.3
ratio STArea/true = 10.8121          (sq ft per m2 = 10.7639)
1/cos^2(lat)      = 1.4626           (what a Web Mercator reading would have shown)
```

Repeated across the county's full latitude range, to break the tie by construction:

```
LONG BEACH CA  lat 33.821  true    2026.6 m2  STArea     21906.6  ratio 10.810
LONG BEACH CA  lat 33.822  true    8905.1 m2  STArea     96262.0  ratio 10.810
LONG BEACH CA  lat 33.819  true    7386.0 m2  STArea     79839.7  ratio 10.810
LANCASTER CA   lat 34.645  true    2765.7 m2  STArea     29894.1  ratio 10.809
LANCASTER CA   lat 34.736  true   79577.0 m2  STArea    860140.7  ratio 10.809
LANCASTER CA   lat 34.735  true  150845.4 m2  STArea   1630514.0  ratio 10.809
```

**The ratio is constant at 10.809–10.810 from latitude 33.82 to 34.74** — the 0.4 % offset from 10.7639 is
the equirectangular approximation used for the ground area, and it is the same at every latitude. **A Web
Mercator reading would have varied by 2.7 % across that range and been wrong by a factor of ten in
magnitude.** The geometry is stored on a State Plane **foot** projection and `Shape.STArea()` is square feet,
whatever the declared extent says. **The unit of this application is therefore one lot square foot**, and the
label says so everywhere.

### V8 · Degenerate lot areas, and the divisor gate they force

```bash
curl -s -G "$U/query" --data-urlencode "where=Shape.STArea() < 1"   --data-urlencode "returnCountOnly=true" --data-urlencode "f=json"
curl -s -G "$U/query" --data-urlencode "where=Shape.STArea() < 100" --data-urlencode "returnCountOnly=true" --data-urlencode "f=json"
curl -s -G "$U/query" --data-urlencode "where=Shape.STArea() = 0"   --data-urlencode "returnCountOnly=true" --data-urlencode "f=json"
```

```
{"count":13}
{"count":1181}
{"count":0}
```

And the county-wide extremes on the residential population:

```
a_min = 0.2314453125     a_max = 30524239.09     a_avg = 30214.97   (square feet)
```

**A quarter of a square foot is a divisor.** `Roll_LandValue / 0.23` produces a value per square foot in the
millions and would occupy the top band on its own. The gate is `Shape.STArea() > 100`; the 1,181 parcels
below it render **NO LOT AREA ON THE ROLL**, never a number.

### V9 · A quarter of the roll is a unit interest, and `UseType` will not tell you

The nine use classes, counted over the current roll:

```bash
curl -s -G "$U/query" --data-urlencode "where=Roll_Year='2026'" \
  --data-urlencode "groupByFieldsForStatistics=UseType" \
  --data-urlencode 'outStatistics=[{"statisticType":"count","onStatisticField":"AIN","outStatisticFieldName":"n"}]' \
  --data-urlencode "orderByFields=n DESC" --data-urlencode "returnGeometry=false" --data-urlencode "f=json"
```

```
Residential     2161474      Institutional      9267      Government        2065
Commercial        96614      Recreational       2333      Miscellaneous     1749
Industrial        49223      Irrigated Farm    49014      (null)             418
                                                          --------------------------
                                                          total          2372157
```

The use **code** tells a different story:

```
distinct UseCode values (returnDistinctValues + returnCountOnly): 1075
parcels whose UseCode is not all digits: 584727 of 2372082 = 24.7%
  0100 1117282   0101 249879   010C 234455   0200 103962   010V  82998   010D  64841
  0500   59946   010E  51075   580V  46129   0300  35655   0400  33010   1100  18979
  3100   18843   01D6  16513   012C  15658   0104  13895
```

A sample of the largest non-digit class:

```
{"AIN":"2012012017","UseCode":"010C","UseCode_2":"01","UseType":"Residential",
 "UseDescription":"Single","DesignType1":"0133","SitusCity":"LOS ANGELES CA"}
```

**A unit interest reads `UseType: Residential` and `UseDescription: Single`, exactly like a detached house.**
Only `UseCode` separates them. And the geometric consequence, measured over one dense city's 20,750
residential parcels:

```
parcels sharing an identical Shape.STArea() with another parcel on the same assessor map page:
  9685 of 20750 = 46.7%
```

**Nearly half of them share their lot.** Value per lot square foot is arithmetic over a denominator they do
not own alone, so every such parcel is hatched and labelled **SHARED LOT**, comparable sets never mix hatched
with unhatched, and the divergence share is reported twice (§2.1(d)).

### V10 · A money total silently returns an empty feature array

```bash
curl -s -G "$U/query" --data-urlencode "where=Roll_Year='2026'" \
  --data-urlencode 'outStatistics=[{"statisticType":"sum","onStatisticField":"Roll_LandValue","outStatisticFieldName":"land"}]' \
  --data-urlencode "returnGeometry=false" --data-urlencode "f=json"
```

```
{"displayFieldName":"","fieldAliases":{"land":"land"},
 "fields":[{"name":"land","type":"esriFieldTypeInteger","alias":"land"}],
 "features":[]}
```

**HTTP 200. No error. An empty `features` array.** The same statistic over progressively larger populations
finds the edge exactly:

```
sum(Roll_LandValue) where Roll_LandValue <  1000   -> {"land": 1945805}
sum(Roll_LandValue) where Roll_LandValue <  3000   -> {"land": 14370158}
sum(Roll_LandValue) where Roll_LandValue <  5000   -> {"land": 38865783}
sum(Roll_LandValue) where Roll_LandValue < 20000   -> {"land": 1075804869}    <- under 2^31
sum(Roll_LandValue) over the whole current roll    -> HTTP 200, "features": []  <- over 2^31
```

The declared output type is `esriFieldTypeInteger`, and **2,147,483,647 is the ceiling**. The cast fixes it,
and cross-checks against the mean:

```bash
curl -s -G "$U/query" --data-urlencode "where=Roll_Year='2026'" \
  --data-urlencode 'outStatistics=[{"statisticType":"sum","onStatisticField":"CAST(Roll_LandValue AS FLOAT)","outStatisticFieldName":"land"}]' \
  --data-urlencode "returnGeometry=false" --data-urlencode "f=json"
```

```
sum(CAST(Roll_LandValue AS FLOAT))  -> {"land": 1252683218693}
avg + count cross-check             -> {"mean": 528077.702569, "n": 2372157}
                                       528077.702569 x 2372157 = 1.2526832e12   ✓
```

**Every money statistic in this application casts, and the build fails if a statistics response comes back
with no feature.** An empty array rendered into an indicator is a blank or a zero, and a zero here is a lie
about a trillion dollars.

### V11 · Paging by offset is quadratic; paging by key is flat

Same 1,000-row page shape, twelve fields, no geometry, at three offsets:

```
offset 0        1000 rows   311192 B    2.08s
offset 500000   1000 rows   307253 B   22.35s
offset 1200000  1000 rows   310265 B   46.61s
mean 23.68s/page  ->  2,373 pages = 937 min (15.6 hours), 735 MB raw
```

Keyset paging — `where AIN > '<last AIN seen>'`, `orderByFields=AIN`, **no `resultOffset`** — at four
positions across the whole key range:

```
cursor (none)      1000 rows  234158 B  1.89s   first=2004001003 last=2005010007
cursor 4000000000  1000 rows  233591 B  1.13s   first=4001001007 last=4002010041
cursor 6000000000  1000 rows  233023 B  1.28s   first=6001001001 last=6002018025
cursor 8000000000  1000 rows  233585 B  1.10s   first=8001002034 last=8005008028
```

**Flat at 1.10–1.89 s wherever it starts, and 25 % smaller on the wire.** The bake is about **51 minutes**
instead of **15.6 hours**. `AIN` is unique — `where AIN='2004002008'` returns `{"count":1}` — so the cursor
never skips or repeats a row.

### V12 · The layer's own roll total, and the county's announced total, are two different numbers

```bash
curl -s -G "$U/query" --data-urlencode "where=Roll_Year='2026'" \
  --data-urlencode 'outStatistics=[{"statisticType":"sum","onStatisticField":"CAST(Roll_LandValue AS FLOAT)","outStatisticFieldName":"land"},{"statisticType":"sum","onStatisticField":"CAST(Roll_ImpValue AS FLOAT)","outStatisticFieldName":"imp"},{"statisticType":"sum","onStatisticField":"CAST(Roll_HomeOwnersExemp AS FLOAT)","outStatisticFieldName":"hox"},{"statisticType":"sum","onStatisticField":"CAST(Roll_RealEstateExemp AS FLOAT)","outStatisticFieldName":"rex"},{"statisticType":"count","onStatisticField":"AIN","outStatisticFieldName":"n"}]' \
  --data-urlencode "returnGeometry=false" --data-urlencode "f=json"
```

```
{"land": 1252683218693, "imp": 947314648769, "hox": 6246058422, "rex": 65370290160, "n": 2372157}
{"pp": 7428984965, "fx": 5356084406}          (personal property, fixtures)
{"ppe": 4213288480, "fxe": 2457257175}        (their exemptions)

gross assessed on the current roll = $2,212,782,936,833
less exemptions                    = $   78,286,894,237
net                                = $2,134,496,042,596      (2.134 trillion)
```

The county announced its 2026 roll at **$2.272 trillion net taxable across 2,399,978 taxable real-property
parcels**. **The two numbers differ by about 6 % and neither is wrong** — the published layer is the extract
that carries geometry. **Both are printed, labelled, and neither is used to imply the other.** The same rule
§1 set for the parcel count, applied to the money.

### V13 · The divergence arithmetic — the number this application exists to report

**One worked block first, because it is the product in 27 rows.** Assessor map page `2004-002`, current roll,
residential — all built 1958-59, all on lots between 10,983 and 12,181 square feet, all the same use family:

```bash
curl -s -G "$U/query" --data-urlencode "where=Assr_Map='2004-002' AND Roll_Year='2026' AND UseType='Residential'" \
  --data-urlencode "outFields=AIN,UseCode,Roll_LandValue,Roll_ImpValue,Roll_LandBaseYear,Roll_ImpBaseYear,SQFTmain1,YearBuilt1,Roll_HomeOwnersExemp,Shape.STArea()" \
  --data-urlencode "returnGeometry=false" --data-urlencode "orderByFields=AIN" --data-urlencode "f=json"
```

```
rows: 27
AIN        use        land       imp      total  sqft_lot  $/sqft byLand byImp built   HOX
2004002001 0101     873304    376902    1250206     11019   113.5   2022  2022  1959     0
2004002002 0101     578242    159065     737307     11087    66.5   2019  2019  1959     0
2004002003 0100     842455    229150    1071605     11087    96.7   2022  2022  1959     0
2004002004 0101     132124    172617     304741     11018    27.7   1982  1982  1959     0
2004002005 0100      31973     63982      95955     11135     8.6   1975  1975  1959  7000
2004002006 0100     469141    125431     594572     11021    53.9   2004  2004  1959     0
2004002007 0101     540756    321041     861797     11010    78.3   2017  2017  1959  7000
2004002008 0101    1091400    258060    1349460     11010   122.6   2025  2025  1959     0
2004002009 0101     109779    179935     289714     11010    26.3   1985  1985  1958  7000
2004002010 0101    1142400    622200    1764600     11433   154.3   2025  2025  1958     0
2004002011 0100     186697     81986     268683     11434    23.5   1994  1994  1958  7000
2004002012 0100     136302    140540     276842     11091    25.0   1998  1998  1958  7000
2004002013 0100     138675    199361     338036     10990    30.8   1994  1994  1959  7000
2004002014 0101     776803    194200     971003     11004    88.2   2023  2023  1959     0
2004002015 0101     170789    204359     375148     11003    34.1   1996  1996  1959  7000
2004002016 0101     872063    220356    1092419     11003    99.3   2024  2024  1959     0
2004002017 0100     241604    131749     373353     11003    33.9   1999  1999  1959  7000
2004002018 0101     380104    172866     552970     11260    49.1   2010  2010  1959  7000
2004002019 0101     231533    218964     450497     12181    37.0   1999  1999  1959  7000
2004002020 0101     164482    214974     379456     11016    34.4   1998  1998  1959  7000
2004002021 0100     299266    139668     438934     12006    36.6   2000  2000  1959  7000
2004002022 0100     865945    216485    1082430     11420    94.8   2022  2022  1959     0
2004002023 0101     394587    511973     906560     11003    82.4   2010  2010  1959  7000
2004002024 0101     117665    153900     271565     11002    24.7   1981  1981  1959  7000
2004002025 0100     112103    167963     280066     11002    25.5   1986  1986  1959  7000
2004002026 0100     685212    209663     894875     11002    81.3   2024  2024  1959     0
2004002027 0100     293611    130854     424465     10983    38.6   1993  1993  1959  7000
```

```
n=27  $/sqft min 8.6 max 154.3  ratio 17.9x
total min 95955 max 1764600     ratio 18.4x
lot sqft min 10983 max 12181
base year min 1975 max 2025
Spearman rho($/sqft, base year) = 0.9255
parcels whose value band and base-year band differ by >=2 of 5: 1 of 27  ['2004002027']
differ by >=1 band: 11 of 27
imp base year == land base year on all rows: True
```

**Twenty-seven near-identical houses, an 18.4-fold spread in what they are assessed at, and a rank
correlation of 0.926 with the year they last changed hands.** One parcel of the 27 diverges by two bands or
more. That parcel is the only one on the block for which *"my assessment looks high"* has a cause other than
the statute — and even for it, the application says *question*, not *answer*.

**Then two whole cities, so the headline number is a measurement rather than an anecdote.** All residential
parcels on the current roll, keyset-paged, grouped by the county's own assessor map page, five quantile bands
on each axis, divergence at two bands or more, pages with 8 or more scored parcels:

```
=== AGOURA HILLS ===
rows in  = 6893 ; excluded by the four gates = 1 ; scored = 6892
assessor map pages: 249 total, 188 with >=8 scored parcels (6731 parcels)
parcels whose value band and base-year band disagree by >= 2 of 5 : 774 of 6731 = 11.5%
within-page Spearman rho: n=188  median 0.826  p10 0.614  p90 0.922  min 0.136  max 0.967
pages with rho > 0.50: 178 of 188 = 94.7%

=== SANTA MONICA ===
rows in  = 20750 ; excluded by the four gates = 0 ; scored = 20750
assessor map pages: 655 total, 582 with >=8 scored parcels (20555 parcels)
parcels whose value band and base-year band disagree by >= 2 of 5 : 3884 of 20555 = 18.9%
within-page Spearman rho: n=582  median 0.781  p10 0.403  p90 0.934  min -0.279  max 0.977
pages with rho > 0.50: 478 of 582 = 82.1%
```

**The four gates**, applied before a parcel is scored, each of them a trap from this section: base year not
`'0000'` and not null (V4) · base year within 1975–2026 (V4) · lot area over 100 square feet (V8) · a total
assessed value above zero (V10). One parcel of 27,643 failed them.

**And the supporting readout — the 1975-76 floor by place.** Situs places with 5,000 parcels or more on the
current roll, 74 of them:

```
situs city                  at 1975   on roll   share
BLACK BUTTE CA                 1127      7010  16.08%
PICO RIVERA CA                 1859     14123  13.16%
ANTELOPE ACRES CA               849      6453  13.16%
ROOSEVELT CA                   1038      7981  13.01%
MONTEBELLO CA                  1476     12882  11.46%
MONTEREY PARK CA               1851     16212  11.42%
RNCHO PALOS VRDS CA            1457     13563  10.74%
GARDENA CA                     1683     16310  10.32%
SANTA FE SPRINGS CA             553      5486  10.08%
CARSON CA                      2293     23152   9.90%
ALTADENA CA                    1153     11664   9.89%
COMPTON CA                     2485     25653   9.69%
  ...
WALNUT CA                       206     10612   1.94%
PALMDALE CA                     623     49778   1.25%
CASTAIC CA                       46      5783   0.80%
VALENCIA CA                      44      6987   0.63%
```

**A 25-fold spread across one county.** ⚠ **`SitusCity` is a mailing-city string, not a jurisdiction** — 959
distinct values on the current roll, including abbreviated forms such as `RNCHO PALOS VRDS CA` and
unincorporated community names, every one suffixed ` CA`. It labels; it never resolves a parcel to a
jurisdiction, and this application makes no jurisdiction claim.

**The comparable set is bounded and never needs truncating.** 87,640 distinct assessor map pages on the
current roll, and the largest is 268 parcels:

```
distinct Assr_Map on the current roll (returnDistinctValues + returnCountOnly): 87640
largest pages: 2146-033 268 | 7369-002 267 | 4209-031 263 | 4025-019 262 | 4025-004 262
```

2,372,157 / 87,640 = about **27 parcels per page** — the block, which is exactly the grain the statutory
comparable rule reaches for.

### V14 · No California assessment-appeals dataset exists

Three public-catalogue searches and a walk of the county's own service root:

```
AGOL search "assessment appeals california"            -> total=7
    Coastal Bluff Overlay          owner=agoladmin@coe
    2024 Parcel Map_WFL1           owner=PDerouenPGAGOL
    Land Use                       owner=HBGIS
    Batiquitos Lagoon Ecological Reserve   owner=REC0N_Env
    SF Basemap Layer               owner=LotusWater
AGOL search "property tax appeal parcel California"    -> total=7
    2024 Parcel Map_WFL1 . Coastal Bluff Overlay . Housing_LocaL_Land_Development_Opportunities
    Short Term Rental Program_WFL1 . Land Use
AGOL search ""assessment appeals" board"               -> total=19
    TaxParcelAppeals               owner=jenkins101
    TaxParcelAppeals               owner=LocalGovNickP
    TaxParcelAppeals               owner=mrunion@mgt.us_DDP
    TaxParcelAppeals               owner=agebhart_johnsoncounty
    TaxParcelAppeals_dashboard     owner=Doug_Guess

LA County public GIS root: 4 folders, 1 service
  folders: ['DRP', 'LACounty_Cache', 'LACounty_Dynamic', 'Utilities']
  root services matching appeal/assess/tax: NONE
```

**Not one of the nineteen is Californian.** `TaxParcelAppeals` is a local-government **solution template** —
a schema an assessor's office deploys — and the copies that exist belong to out-of-state counties and
consultancies. **The appeals lane renders EMPTY with this citation.** The statutes and deadlines stand in for
it as reference text, never as a per-parcel status and never as a count.

### V15 · A group-by statistics query caps at 1,000 groups and ignores `resultOffset`

```bash
curl -s -G "$U/query" --data-urlencode "where=Roll_Year='2026'" \
  --data-urlencode "groupByFieldsForStatistics=UseCode" \
  --data-urlencode 'outStatistics=[{"statisticType":"count","onStatisticField":"AIN","outStatisticFieldName":"n"}]' \
  --data-urlencode "orderByFields=n DESC" --data-urlencode "returnGeometry=false" --data-urlencode "f=json"
```

```
groups returned = 1000        exceededTransferLimit = True
sum of the returned group counts = 2372082      (the true total is 2372157 — 75 rows missing)
```

The true number of groups, by a different route:

```bash
curl -s -G "$U/query" --data-urlencode "where=Roll_Year='2026'" --data-urlencode "outFields=UseCode" \
  --data-urlencode "returnDistinctValues=true" --data-urlencode "returnCountOnly=true" --data-urlencode "f=json"
```

```
{"count":1075}          <- 75 groups were silently dropped
{"count":87640}         <- the same query for Assr_Map
```

**And `resultOffset` does not page a group-by:**

```
groupBy UseCode with resultOffset=1000 -> returns the SAME first page, starting again at 0100
```

**So the tail is unreachable by paging.** A distinct-value list from this service is short by construction
unless the build slices it by an explicit predicate or asserts the count against
`returnDistinctValues + returnCountOnly`. **This is why "never truncate silently" is a build rule here and
not a nicety** (§2.11 rule 9).

### V16 · The exemption columns, and the disclosure they would create if joined to an address

```bash
curl -s -G "$U/query" --data-urlencode "where=Roll_Year='2026' AND Roll_HomeOwnersExemp>0" \
  --data-urlencode "returnCountOnly=true" --data-urlencode "f=json"
curl -s -G "$U/query" --data-urlencode "where=Roll_Year='2026' AND Roll_RealEstateExemp>0" \
  --data-urlencode "returnCountOnly=true" --data-urlencode "f=json"
```

```
{"count":891373}      <- 37.6 % of the current roll
{"count":24258}
```

The distinct amounts, which show what the column really is:

```
groups: 15 (exceededTransferLimit: None)
  $7000       890505
  $14000         725
  $5600          104
  $21000          27
  $28000           2
  $84000           1
```

**`Roll_HomeOwnersExemp` is a near-binary residence flag wearing a dollar sign** — $7,000 on 890,505 of the
891,373 parcels that carry one. A homeowners' exemption is claimed only on a principal residence, so
**rendering it on the same row as `SitusFullAddress` asserts that a natural person lives at that specific
address** — an inference the county has not published. The worked block in V13 shows the pattern with
uncomfortable clarity: every parcel there with an old base year carries `HOX 7000` and every recently
reassessed one carries `0`. **The rule (§2.8): exemption status is an aggregate share and a map band; it is
never joined to a situs address in a popup, a table row or an export.**

### V17 · The other four counties, the statewide layer, and the two county frames

Every service re-probed 2026-09-03, anonymously:

```
Sacramento  PARCELS/8              cap=Map,Query,Data   oid=None       nFields= 70 rows={"count": 508564}
      value/base-year-ish fields : ['LAST_ROLL_YEAR', 'TAX_ROLL_STATUS']
      owner/mailing-ish fields   : ['CARE_OF_NAME','NAME','OWNER_STATUS','STREET_NAME','SUB_NAME',
                                    'MAIL1','MAIL2','MAIL_CITY','MAIL_STATE','MAILING_ZIP','OWNER']
San Diego   ISRP_PARCELS/12        cap=Map,Query,Data   oid=None       nFields= 10 rows={"count": 1089758}
      value/base-year-ish fields : NONE          owner/mailing-ish fields : ['SUBNAME']
Santa Clara Parcels_Public_View/0  cap=Query            oid=OBJECTID_1 nFields= 11 rows={"count": 504648}
      value/base-year-ish fields : NONE          owner/mailing-ish fields : NONE
Orange      Parcel_Polygons/0      cap=Query            oid=FID        nFields=  4 rows={"count": 695451}
      value/base-year-ish fields : NONE          owner/mailing-ish fields : NONE
California  UCD_Parcels/0          cap=Map              oid=None       nFields=  5
      rows={"error":{"code":400,"message":"Requested operation is not supported by this service.",
                     "details":["The requested capability is not supported."]}}
```

**Exactly one of five publishes an assessed value and a base year, and it is the one this application binds.**
Exactly one of five publishes an owner name — Sacramento — and it publishes a full mailing address with it,
which is why §2.11 rule 2 names those twelve fields as permanently excluded even though this service carries
none of them. Sacramento carries `LAST_ROLL_YEAR` but **no value column**, which is the trap the field name
invites. The statewide layer **cannot be queried at all**.

**The two county frames, and why the 58-row one is bound.**

```
services.gis.ca.gov .../Boundaries/CA_Counties/MapServer/0
    rows=58  distinct POLYGON_NM=58   objectIdField=None
    sample: [{"POLYGON_NM":"Mono","STATE_NM":"California","FEAT_TYPE":"County"}, ...]

services1.arcgis.com .../California_County_Boundaries/FeatureServer/0
    rows=61  distinct COUNTY_NAME=58   objectIdField=OBJECTID
    duplicated names: {'Los Angeles County': 2, 'Santa Barbara County': 2, 'Ventura County': 2}
    query COUNTY_NAME='Los Angeles'  ->  []      (every name is suffixed " County")
```

**61 rows for 58 counties** — the three coastal counties with offshore islands each appear twice — and every
name carries a `" County"` suffix, so the obvious equality test returns nothing. The coverage denominator
*"1 of 58"* is this application's own honesty claim, so **the frame that returns exactly 58 is bound** and the
other is recorded here as the trap it is.

### V18 · The statewide vendor parcel layer answers anonymously, and is still licensed

```
gis.water.ca.gov .../Planning/i15_Parcels_Assessor_Lightbox/MapServer/0
  rows = 13,132,910
  copyrightText: "Originator of these data is LightBox" — no redistribution right stated
  carries a situs address block; no owner name
```

**Answering an anonymous HTTP request is not a licence.** It is richer than anything public in this category
and it is **named as the incumbent and never bound** (§2.11 rule 3).

### V19 · Two of the template's authored wires do not do what they say, and a third emitter does not exist

Read out of the shipped action dispatchers rather than guessed:

```
panTo:  (ctx) => bus.emit({ type: "featureSelect", source: "wif",
                            payload: { ...(ctx.trigger.payload as any), zoom: false } })

whereFromTrigger(trigger):
   categorySelect -> categoryWhere(field, value)
   rangeSelect / brush -> rangeWhere(field, min, max)
   filterChange -> payload.where
   clear -> null
   default -> undefined                       <-- featureSelect lands here

filter: (ctx) => { const where = options.where ?? whereFromTrigger(ctx.trigger);
                   if (layerId != null && store) store.getState().setDefinition?.(layerId, where ?? undefined); ... }
```

Three consequences, each verified against the shipped trigger payload shapes
(`extentChange {bbox}` · `featureSelect {layerId, oids, zoom?, popup?}`):

1. **`extentChange -> panTo` does not sync two maps.** `extentChange` carries a `bbox` and no `oids`, and
   `panTo` re-emits it as a `featureSelect`. The receiving map sees an **empty `oids`**, which the shipped
   contract defines as a **release**: it clears the selection, closes the popup and stops flying. The
   authored wire actively breaks the far pane.
2. **`featureSelect -> filter` clears the comparables rather than scoping them.** `whereFromTrigger` returns
   `undefined` for `featureSelect`, so the dispatcher calls `setDefinition(layerId, undefined)` — which
   removes the definition expression.
3. **`buttonClick` has no shipped widget emitter.** It is a declared trigger type on the bus with the
   emitters listed as pending, so the skeleton's band-picker wire would never fire.

**All three are answered in §2.1(h) and §2.9, and all three are harvested in §7.** No connection in §2.5a is
wired to a pending emitter.

### V20 · Three `outStatisticFieldName` values are reserved and return HTTP 400

Same statistic, same field, same `where`, only the output name changing:

```
land     -> {"land": 11879015}          avg      -> ERROR "Unable to complete operation."
imp      -> {"imp": 11879015}           count    -> ERROR "Unable to complete operation."
hox      -> {"hox": 11879015}           sum      -> ERROR "Unable to complete operation."
rex      -> {"rex": 11879015}
n        -> {"n": 11879015}             mx       -> {"mx": 11879015}
total    -> {"total": 11879015}         value    -> {"value": 11879015}
```

**`avg`, `count` and `sum` as output names return HTTP 400 with an empty `details` array** — the same
signature as the base-year type error (V3) and the same signature as an unrelated failure, so a builder who
hits it will look in the wrong place. Seven statistics in one request work fine when the names are not
reserved:

```
7 statistics -> {"o0":11879015,"o1":5818244,"o2":27,"o3":439963.518518,"o4":1142400,"o5":31973,"o6":112000}
```

### V21 · `returnCountOnly` and a statistics `count` disagree on the same spatial query

One envelope over downtown Los Angeles, EPSG:4326, `esriSpatialRelIntersects`, `where Roll_Year='2026'`, run
twice:

```
run 1: returnCountOnly=39590   count(AIN)=39587  count(OBJECTID)=39587
run 2: returnCountOnly=39590   count(AIN)=39587  count(OBJECTID)=39587
```

**Reproducible, and it is not a null-field artefact** — `count(OBJECTID)` on a non-null object id gives the
same 39,587, and `AIN IS NULL` on the current roll returns `{"count": 0}`. The two code paths apply the
spatial predicate differently. **A readout saying "39,590 parcels in view" beside a table listing 39,587 is a
visible inconsistency**, so the application uses **one counting path everywhere** — the statistics path, the
same one that produces the divergence share.

### V22 · CORS, probed with an `Origin` header, because that is the only probe that means anything

```bash
curl -s -D- -o /dev/null -H "Origin: http://localhost:8044" "$U/query?where=1%3D1&returnCountOnly=true&f=json"
curl -s -D- -o /dev/null -X OPTIONS -H "Origin: http://localhost:8044" \
     -H "Access-Control-Request-Method: GET" "$U/query"
```

```
HTTP/1.1 200 OK
Content-Type: application/json;charset=UTF-8
Server: Microsoft-IIS/10.0
X-Content-Type-Options: nosniff
Access-Control-Allow-Origin: http://localhost:8044
Access-Control-Allow-Credentials: true

--- OPTIONS preflight
HTTP/1.1 200 OK
Access-Control-Allow-Origin: http://localhost:8044
Access-Control-Allow-Credentials: true
Access-Control-Allow-Private-Network: true
```

**The county server reflects the request origin** and answers the preflight. A bare `curl` with no `Origin`
header proves nothing about whether a browser can reach a service, which is why this probe carries one.

### V23 · The county's cached tiles are real, and are still not bound

```bash
curl -s -H "Origin: http://localhost:8044" \
  ".../LACounty_Cache/LACounty_Parcel/MapServer/tile/16/26186/11224"
```

```
tile 16/26186/11224  HTTP 200  3086 B  image/png   sha256=a44d5791eddf2dec  (real PNG header)
tile 16/26187/11225  HTTP 200  4294 B  image/png   sha256=b5e1447720e89665  (real PNG header)
```

Two different tiles, two different payloads, both real PNGs. ⚠ **The path order is
`/tile/{level}/{row}/{col}` — row before column** — the reverse of the `{z}/{x}/{y}` order a raster template
is rewritten to. **Not bound**, because the cache carries the county's own `simple` renderer (V6) and cannot
express this application's class breaks.

### V24 · "Keyless" is a behaviour — probed as the application calls it

Browser user-agent, referer and origin, exactly as the map would send them:

```
==========================================================================
openfreemap-positron (light)
  style  HTTP 200   25153 B  application/json  ACAO=*
  parses as GL style: version=8 layers=55 sources=['ne2_shaded','openmaptiles']
                      glyphs-host=tiles.openfreemap.org  sprite-host=tiles.openfreemap.org
  contains 'key=' / 'apikey' / 'access_token': False
  tilejson HTTP 200 host=tiles.openfreemap.org ACAO=*
           tiles[0]=https://tiles.openfreemap.org/planet/20260830_080001_pt/{z}/{x}/{y}.pbf
  tile A downtown LA      12/703/1635  HTTP 200  120853 B  application/vnd.mapbox-vector-tile  sha256=d973eb27ae3bdbf0
  tile B a different tile 12/706/1638  HTTP 200  119169 B  application/vnd.mapbox-vector-tile  sha256=6b86e1a9c1917309
==========================================================================
openfreemap-dark  (dark)
  style  HTTP 200   20959 B  application/json  ACAO=*
  parses as GL style: version=8 layers=47 sources=['ne2_shaded','openmaptiles']
                      glyphs-host=tiles.openfreemap.org  sprite-host=tiles.openfreemap.org
  contains 'key=' / 'apikey' / 'access_token': False
  tilejson HTTP 200 host=tiles.openfreemap.org ACAO=*
           tiles[0]=https://tiles.openfreemap.org/planet/20260830_080001_pt/{z}/{x}/{y}.pbf
  tile A downtown LA      12/703/1635  HTTP 200  120853 B  sha256=d973eb27ae3bdbf0
  tile B a different tile 12/706/1638  HTTP 200  119169 B  sha256=6b86e1a9c1917309
```

**Five conditions, all met, for both styles:** the style parses as a GL style rather than merely returning
200 · every host it delegates to for tiles, glyphs and sprite is the same keyless host · no key, token or
apikey token appears anywhere in the style JSON · `Access-Control-Allow-Origin: *` · and **two different
tiles differ**. A host check, a `!key=` check and a `naturalWidth > 1` check would each pass on a gated CDN
that composites an *"API KEY REQUIRED"* watermark over the real map, which is why none of those is the test
used here.

**A by-product worth having:** both styles read **the same vector tile build,
`planet/20260830_080001_pt`** — a stated vintage, and it means the light-to-dark swap re-styles without
re-downloading a tile. **The raster CARTO CDN and bare raster OpenStreetMap are not offered.**

### V25 · Theme contrast, computed rather than eyeballed

WCAG 2.x relative luminance, every informational token against both surfaces in both modes:

```
=== LIGHT  app-bg #FBFBF9  panel-bg #FFFFFF ===   === DARK  app-bg #101418  panel-bg #181E25 ===
token                            light      vs bg vs pnl   dark       vs bg vs pnl
fg                               #14181C    17.22  17.84   #E7EDF3    15.68  14.23
muted / EXPLAINED BY BASE YEAR   #4F5862     6.98   7.23   #9BA7B4     7.56   6.86
primary                          #17564E     8.18   8.48   #58C6B4     8.94   8.11
secondary                        #5B3E9B     7.77   8.05   #B79BF5     7.95   7.21
success                          #1F6B39     6.29   6.52   #62CE88     9.43   8.55
info                             #10566B     7.90   8.19   #5CC9DC     9.55   8.67
warning                          #8A5000     6.28   6.51   #E7AF52     9.38   8.51
danger                           #A82018     7.03   7.28   #FF7C73     7.38   6.70
HIGH FOR ITS COHORT              #A3401A     6.13   6.35   #FF9A6B     8.88   8.06
LOW FOR ITS COHORT               #1B5E8C     6.70   6.94   #74BCF2     9.00   8.17
AT THE 1975 FLOOR                #6B3E9E     7.22   7.48   #C6A2F2     8.68   7.87
DOES NOT EXPLAIN ITSELF          #8A5000     6.28   6.51   #E7AF52     9.38   8.51
NOT ON THE ROLL                  #5E564A     6.97   7.23   #C2B6A0     9.24   8.39
NOT COVERED                      #5E564A     6.97   7.23   #C2B6A0     9.24   8.39

=== the ONE shared class-break ramp (viridis 5) — fill + its paired legend text ===
class            fill      light txt  vs bg vs pnl   dark txt  vs bg vs pnl
band 1  lowest   #440154   #4B1A5C   12.66  13.11   #C79BE0    8.10   7.35
band 2           #3b528b   #33497D    8.48   8.79   #8FA9DE    7.84   7.11
band 3           #21918c   #1A6F6B    5.74   5.95   #5FD3CC   10.28   9.33
band 4           #5ec962   #2E6B22    6.25   6.48   #8EE38F   11.92  10.82
band 5  highest  #fde725   #6B5A00    6.56   6.80   #F0DE6A   13.53  12.28

76 measurements. LOWEST = 5.74:1. All >= 4.5:1 : True
border (non-informational) light #DCE0DC vs bg 1.29 ; dark #29323B vs bg 1.42
```

The script is the standard relative-luminance formula — linearise each channel, weight `0.2126 / 0.7152 /
0.0722`, and take `(lighter + 0.05) / (darker + 0.05)`.

### V26 · What is fast enough to be live, and what has to be baked

```
whole current roll, five CAST sums + count                    0.9s
map-extent envelope (downtown LA, 39,587 parcels), same       1.5s
map-extent envelope, returnCountOnly                          1.7s
percentile_disc p50 of Roll_LandValue, one use class          1.3s
min/max/avg of Shape.STArea() over 2.16M residential parcels  60.2s     <-- too slow to be live
one assessor map page, 27 rows, 10 fields                     1.2s
a 1,000-row keyset page, 12 fields, no geometry               1.1-1.9s
```

**Extent-scoped statistics are live-fast at 1.5 s**, which is what makes the divergence readout follow the
map on `extentChange`. **A whole-county statistic on a geometry column takes a minute**, which is why the
band edges and the page surface are baked once (§5 step B) rather than computed on the fly. The application's
one runtime rule follows from this line: **nothing on the screen waits on a county-wide scan.**

### The arithmetic, from these fields only

Stated in full so a reviewer can reproduce every number without reading any code.

```
GATE  (a parcel is scored only if all four hold)
   Roll_Year        = '2026'
   Roll_LandBaseYear NOT IN ('0000') AND IS NOT NULL AND CAST(... AS INTEGER) BETWEEN 1975 AND 2026
   Shape.STArea()   > 100                                     -- square feet (V7, V8)
   Roll_LandValue + Roll_ImpValue > 0

VALUE PER UNIT AREA
   vps = (Roll_LandValue + Roll_ImpValue) / Shape.STArea()     -- dollars per lot square foot

SHARED-LOT QUALIFIER
   shared_lot = UseCode contains a non-digit character
                OR another parcel on the same Assr_Map has an identical Shape.STArea()

BANDS  (edges cut ONCE at bake time over all 87,640 assessor map pages; never re-cut at runtime)
   v_band = the band of vps          against the five baked value edges        -> 1..5
   b_band = the band of the land base year against the five baked year edges   -> 1..5

THE READING
   d = v_band - b_band
   d >= +2  ->  HIGH FOR ITS COHORT   (the only population where a decline-in-value question is coherent)
   |d| <= 1 ->  EXPLAINED BY THE BASE YEAR
   d <= -2  ->  LOW FOR ITS COHORT

SCOPE FIGURES  (recomputed on every extent change, filter change and selection)
   divergence share      = count(|d| >= 2) / count(scored)          -- reported twice: all, and sole-lot only
   within-page agreement = median over pages with >= 8 scored parcels of
                           Spearman rho(vps, land base year)
   at-the-floor share    = count(Roll_LandBaseYear = '1975') / count(scored)

STATES, WHICH ARE NEVER NUMBERS
   Roll_Year IS NULL                    -> NOT ON THE ROLL          (60,677 parcels)
   Roll_LandBaseYear = '0000'           -> NO BASE YEAR ON THE ROLL (124 on the current roll)
   base year < 1975 or > roll year      -> DOES NOT EXPLAIN ITSELF  (5 on the current roll)
   Shape.STArea() <= 100                -> NO LOT AREA ON THE ROLL  (1,181 parcels)
   any of the other 57 CA counties      -> NOT COVERED              (dashed)
```

**Every money statistic casts to FLOAT (V10). Every base-year predicate casts to INTEGER (V3). Every count on
screen carries its denominator (V15). No figure is ever produced by a group-by whose
`exceededTransferLimit` was not checked.**

---

## 5. Build steps

**This targets the React path: `<StrataApp config={AppLayout}>` over a `layers.json` map spec** — not the
house vanilla pattern. The whole design rests on `dataSource` linking and the `connections` bus, which is
what `<StrataApp>` provides, and on an app-local registry override for the two §2.9 widgets, whose fallbacks
ship in the same layout so the application is complete either way.

**Step B runs at build time and produces two files.** That is not an optimisation. A county-wide statistic on
the geometry column takes a minute (V26), a group-by caps at 1,000 groups and cannot be paged (V15), and the
band edges must not move between sessions (§2.1(b)). The bake is the only way to get a legend that means the
same thing in Santa Monica and in Lancaster.

```
A. /new-app - a "Valuation & Taxation Base Map" application on the compare-swipe template.
   Two fixed/scroll pages (compare / roll); the structured LIGHT theme of section 2.6 verbatim,
   including theme.basemap { follow:true, light:"vt-gray", dark:"vt-gray-dark" };
   an app-shell header carrying the title, the use-class filter, the parcel finder, share,
   theme-switch (initial:"light"), page-nav and the PERSISTENT NOTICE; a footer carrying the shared
   legend, the divergence readout and the comparables; a splash (once:true) that teaches the divider
   in one sentence.
   ENGLISH ONLY - do NOT add @strata/i18n, a lang-switch widget, an Arabic locale, RTL mirroring or
   any bilingual alias, popup label, legend label, KPI caption, chip, export header or PDF string.
   Install deps + run command.

B. BAKE THE PAGE SURFACE AND THE BAND EDGES (build time, one pass, about 51 minutes).
   1. KEYSET-page the whole current roll: where Roll_Year='2026' AND AIN > '<last AIN>',
      orderByFields=AIN, resultRecordCount=1000, returnGeometry=false, and NO resultOffset (V11).
      outFields: AIN, Assr_Map, UseCode, UseType, Roll_LandValue, Roll_ImpValue,
                 Roll_LandBaseYear, Roll_ImpBaseYear, Roll_HomeOwnersExemp,
                 CENTER_LAT, CENTER_LON, Shape.STArea()
      ASSERT the walk ends on exactly 2,372,157 rows. A short walk is a silent truncation, and this
      service silently truncates in three different ways (V4, V15, V10).
   2. Apply the four gates of section 4's arithmetic block. RECORD how many rows each gate dropped,
      per gate, and print those four numbers on the coverage card. A dropped row is a statement.
   3. Compute vps = (Roll_LandValue + Roll_ImpValue) / Shape.STArea().  The area is SQUARE FEET on a
      State Plane projection (V7) - do NOT reproject it, do NOT apply a Web Mercator correction, and
      do NOT trust the layer's declared extent SR.
   4. Mark shared_lot: UseCode contains a non-digit character, OR another parcel on the same Assr_Map
      has an identical Shape.STArea() (V9).
   5. Aggregate to the assessor map page: n, median_vps, median_baseyear, p1975_share, page_rho
      (Spearman on pages with >= 8 scored parcels), and lat/lon as the mean of CENTER_LAT/CENTER_LON.
      EXCLUDE the 26 parcels whose CENTER_LAT/CENTER_LON are exactly (0,0) by an explicit bounds gate
      (32.5 < lat < 35.0, -119.0 < lon < -117.0) - they would place a page centroid in the Gulf of
      Guinea (V13). ASSERT the result is 87,640 pages, cross-checked against
      returnDistinctValues + returnCountOnly on Assr_Map. Publish as pages.geojson.
   6. CUT THE BAND EDGES ONCE, over all 87,640 pages: five quantile edges on median_vps and five on
      median_baseyear. Write band-edges.json with the numeric edges AND their printed labels.
      This file is versioned. A build that recomputes it makes the legend incomparable across
      sessions, so a changed edge set is a release note, not a silent refresh.
   7. Compute div_share per page from the fixed edges and write it onto pages.geojson, so the county
      tier carries real divergence numbers even if the divergence-readout widget is missing (its
      section 2.9 fallback).
   8. Bake the 58-county frame from the state geoportal layer (58 rows, POLYGON_NM unsuffixed - NOT
      the 61-row alternative, V17) as counties.geojson, with a `bound` flag true only for
      Los Angeles.

C. /create-map - two map specs over ONE service, EPSG:4326 throughout, so the divider compares one
   population:
   - layers.json          -> parcels-value (the county service) + pages + counties
   - layers-baseyear.json -> parcels-base  (the SAME service, second renderer) + pages + counties
   Bind the object id EXPLICITLY as OBJECTID and READ-ONLY: the layer reports objectIdField: null
   (V1). Set minScale on the parcel layers to 18,057 and mount the pages surface above it (V6).
   Set the initial viewpoint to the LA County extent. Basemap: vt-gray (VectorTileLayer + styleUrl).

D. /symbology - genuine ESRI drawingInfo on verified fields only, and the SAME five fills on both
   sides of the divider:
   - parcels-value: classBreaks on vps against the BAKED edges, viridis 5, fill alpha 40/255.
   - parcels-base:  classBreaks on CAST(Roll_LandBaseYear AS INTEGER) against the BAKED year edges,
                    THE SAME FIVE FILLS. This is the device - do not vary the ramp.
   - shared_lot parcels: a CROSS-HATCH over their band fill, never a different colour (section 2.6).
   - state overrides, each with its own hue and none of them grey: AT THE 1975-76 FLOOR,
     NO BASE YEAR ON THE ROLL, NOT ON THE ROLL, NO LOT AREA ON THE ROLL.
   - counties: hollow with a DASHED stroke; every county but Los Angeles labelled NOT COVERED.
   - pages: graduated circles on n, filled by the same five bands.
   Use @strata/arcade for the shared-lot predicate and the state expressions. Do NOT compute vps in
   an Arcade expression - it is a number a reviewer must be able to read, so it is a baked column.

E. /popup - genuine ESRI popupInfo, and the identity rule is enforced HERE, in the popup definition:
   - the parcel popup shows AIN, Assr_Map, UseType, UseCode, lot square feet, land value,
     improvement value, total, vps, land base year, improvement base year, both bands and the
     reading in words, plus the roll year and the source line.
   - IT NEVER SHOWS SitusFullAddress ON THE SAME POPUP AS Roll_HomeOwnersExemp (V16, section 2.8).
     The exemption appears as "homeowners' exemption: yes / no" with the address line suppressed.
   - the six LegalDescLine* fields and LegalDescription are NOT in the popup and NOT in the layer's
     bound field list at all.
   - the page popup shows n, median vps, median base year, div_share and "a page median hides the
     spread inside the block - zoom in to see the parcels".

F. /panel statistics as the divergence readout: parcels in scope, the divergence share (reported
   twice - all parcels, and sole-lot parcels only), the median within-page rank agreement, and the
   share at the 1975-76 floor. Bind by dataSource stat + fromWidget:"readout" so they update with NO
   connections. EVERY money statistic uses sum(CAST(... AS FLOAT)) and the build FAILS if a
   statistics response returns an empty features array (V10). Use ONE counting path everywhere - the
   statistics path, never returnCountOnly, because the two disagree on a spatial query (V21).

G. /panel table - the comparables (source-bound, virtualised, oidField "OBJECTID", row -> zoom +
   flash on BOTH maps, CSV/GeoJSON export), the coverage table, the provenance table, and on page 2
   the by-place floor table and the 129-row does-not-explain-itself list. Print the section 402.5
   rule ABOVE the comparables table, not under it.

H. WIF: author AppLayout.connections - the 16 wires in section 2.5a, and no others. Verify each
   emitter is shipped (table->rowSelect, chart/legend->categorySelect, filter->filterChange,
   map->featureSelect and extentChange, an output->recordsChange). Do NOT wire buttonClick, timer,
   mapClick, sketchComplete, viewChange or pageChange - those emitters are pending, and a connection
   that never fires is worse than none. Do NOT wire extentChange->panTo between the two maps: it
   clears the far pane's selection rather than syncing it (V19).
   Register the two section 2.9 widgets app-locally via <StrataApp registry={{ "swipe-sync": ...,
   "divergence-readout": ... }}> and ship each one's named fallback in the same layout.

I. Controls + export: the standard map controls (@strata/map-controls) - ONE cluster, mounted on
   the LEFT map, top-right, with the right map passed as maps:[map-base] so a basemap change or a
   theme swap restyles BOTH panes (onRestyle(map) re-adds each pane's own surface) and the layer
   list's order / visibility / transparency land on both. No second cluster on the right pane - a
   second control set behind a clipped divider cannot be reliably hit. mapControls: { scale: true }
   on map-value, {} on map-base (the shipped vanilla build renders no scale bar). The drawer is
   resizable (library grip, 260-520 px); never resizable:false. Esc: a popup first (either map), then
   the drawer, then the app's own steps (legend filter, then selection) — one layer per press (1.0.3).
   Popups: the library's themed card, above the drawer; no app popup CSS. Theme pair vt-gray /
   vt-gray-dark. Re-paint ink-coloured map layers on every light<->dark flip, because MapLibre paint
   cannot read CSS custom properties.
   Wire /export report as the PARCEL EVIDENCE SHEET: the parcel, its two bands, its reading in
   words, its comparable ASSESSMENTS with the section 402.5 rule printed above them, the two
   statutory doors with the one that is open named, every number's source and vintage, and the full
   scope notice VERBATIM. Plus a CSV of the comparable set and an image export. Every export repeats
   the notice and says "assessments, not sales".
   Share deep-link with setUrlParam on use class (use), comparable set (page) and band (band).
   NO WRITE PATH ANYWHERE - this application is analytics only and never writes to any backend.
```

## 6. Verify the application

Benchmarked against the assessor-side systems of record, the owner-side contingency services and the two
research precedents named in §1. **Key:** ✅ verified in this pass · ⏳ belongs to the `<StrataApp>` build of
§5 and is specified here rather than demonstrated · ⛔ deliberately absent, and the absence is the check.

**An untouched view must go quiet (added 2026-10-14).** Any element whose height changes with its content
(a status line that clears itself, a scope sentence that appears only on drift) can resize the map stage, and a
resize re-queries the parcels in view — an endless re-query loop on an idle page that also moves the parcel count
under the reader. Give such lines a fixed box (`#scopeline`) or keep an empty one at full height
(`#status:empty::before{content:"\00a0"}`), and keep the browser check *"untouched view goes quiet"* (0 re-query
bursts over the idle window). See the app README's 2026-10-14 note.

### 6.1 The product — does it do the thing it claims

| Check | State | Evidence |
|---|---|---|
| The silhouette is **one divider dragged across two columns of one roll**, and it is distinct at a glance from every neighbouring product | ⏳ | §2.12 names the six shapes this one could drift into and gives three of them an explicit tripwire. No sibling in this family compares two attributes of the same features across a divider |
| The **signature loop** works end to end: drag → read the colour change → read the divergence → pick a parcel → its comparables load | ⏳ | Steps 1–3 are shipped config; steps 4–5 are connections 6, 8, 10–12 plus `divergence-readout` (§2.9), whose fallback delivers the same loop with the reader picking the page |
| The two panes always show **the same features on the same ground** | ⏳ | One service bound twice; the use-class filter drives **both** maps (connections 1 and 2); `swipe-sync` holds the cameras, and its fallback re-aligns them on every selection |
| **One legend and one class-break set** genuinely serve both sides and both tiers | ✅ | The edges are cut once at bake time over all 87,640 pages (§5 step B6) and are never re-cut at runtime — so a colour means the same thing in every city and at every zoom |
| The application's most common output is **"no case here"** | ✅ | The county's own roll announcement puts just under 16,000 parcels — 0.66 % — below their trended base-year value, so the decline-in-value door is shut for roughly 99.3 % of the county. The reading table (§2.2) makes *explained* the default, not an exception |
| A divergence is presented as a **diagnosis of cause, never a claim of unfairness** | ⏳ | The *Nordlinger* sentence is printed where the divergence is reported, and the three readings (§2.2) name a cause and never a grievance |
| The comparables panel says **assessments, not sales**, and prints the statutory rule beside itself | ⏳ | §5 step G puts the § 402.5 text **above** the table, and every export repeats it |
| Appeals appear as **statutes and deadlines**, never as a per-parcel status, a count, or a ladder of recourse rungs | ✅ | V14 proves no California appeals dataset exists; §2.12's tripwire bars the ladder shape explicitly |
| The application renders **no verdict, no score, no rank, no value, no forecast and no share fraction** | ⛔ | §2.7 refuses `gauge`, `weighted-overlay` and `carto` by name and gives each its reason; §2.12 bars the nine reserved devices |

### 6.2 The data — is every number defensible

| Check | State | Evidence |
|---|---|---|
| Every `layerId` and every field is verified against the live service — **no invented field names** | ✅ | V1 lists all 92 fields as returned; §2.8 maps every widget to the trap that verified its fields |
| **The object id is bound explicitly**, because the layer declares none | ✅ | V1 — `objectIdField: null` with a working `OBJECTID` column |
| **Every base-year predicate casts**; nothing sorts or classes the raw string | ✅ | V3 — the raw predicate returns HTTP 400 with an empty `details`; `INTEGER` and `FLOAT` agree at 248,139, `DECIMAL` fails |
| **Every money statistic casts, and an empty statistics response fails the build** | ✅ | V10 — the whole-roll sum returns HTTP 200 with `"features": []`, and the cast returns $1,252,683,218,693, cross-checked against `avg × count` |
| The **`'0000'` sentinel is excluded, and its true size is stated** | ✅ | V4 — 124 on the current roll, 53,162 off it, and every off-roll row carries zero value |
| **60,677 parcels render NOT ON THE ROLL**, never zero and never inside a total | ✅ | V4 |
| The **1,181 sub-100-square-foot parcels** render NO LOT AREA, never a dollar figure | ✅ | V8 — the smallest lot is 0.23 square feet, and it is a divisor |
| The **584,727 unit interests are hatched and never mixed into a comparable set** | ✅ | V9 — 24.7 % of the roll, and 46.7 % of one city's residential parcels share a lot area |
| **`Shape.STArea()` is treated as square feet on a State Plane projection**, not as Web Mercator metres | ✅ | V7 — the ratio is constant at 10.809 across the county's full latitude range |
| The **band edges never move between sessions** | ⏳ | §5 step B6 writes a versioned `band-edges.json`; a changed edge set is a release note |
| The bake **asserts its own row count** and reports what each gate dropped | ⏳ | §5 steps B1 and B2 — this service truncates silently in three different ways |
| Every count on screen carries its denominator | ⏳ | §2.11 rule 9; V15 is the reason it is a build rule |
| **One counting path is used everywhere** | ⏳ | V21 — `returnCountOnly` and a statistics `count` differ by 3 rows on the same spatial query |
| The layer's own roll total and the county's announced total are **both printed and neither implies the other** | ✅ | V12 — $2.134 trillion against $2.272 trillion |
| Nothing on screen waits on a county-wide scan | ✅ | V26 — extent statistics 1.5 s, a whole-county geometry statistic 60.2 s |
| **Nothing in the application is synthetic** | ✅ | §3.3 — there is no generated lane, and the three that would have needed one are the three the design does not have |

### 6.3 The boundaries — is it inside them

| Check | State | Evidence |
|---|---|---|
| **No owner name and no natural person's address, anywhere** | ✅ | V2 — the field does not exist on this service; §2.11 rule 2 names twelve fields from a neighbouring county as permanently excluded anyway |
| **Situs address and homeowners' exemption never share a row, popup line or export line** | ⏳ | §5 step E enforces it in the popup definition, which is where it has to live; V16 measures the exposure at 891,373 parcels |
| **No opinion of value anywhere** — no market value, no automated valuation, no quotable estimate | ⛔ | The application computes no value. Its only money figures are the roll's own published columns and their sum |
| **Licensed data named and excluded** | ✅ | V18 — the statewide vendor layer answers 13.1 M rows anonymously and states its originator; named, never bound |
| **Coverage is named, and the rest is drawn as NOT COVERED** | ✅ | V17 — 1 of 58 counties, the 58-row frame bound rather than the 61-row one |
| **No write path anywhere** | ⛔ | No `edit`, no `applyEdits`, no `updateRecord`, no queue. The application runs identically on a read-only and a writable backend |
| **No keyed provider and no external call the app cannot make from inside an owner's network** | ✅ | One keyless county service (V22) and one keyless basemap host (V24). No geocoder, no routing engine, no beacon |
| **Every informational token clears 4.5:1 in both modes** | ✅ | V25 — 76 measurements, lowest 5.74:1 |
| **English only, LTR, and the decision is recorded rather than defaulted** | ✅ | §2.7 carries the row explicitly |

### 6.4 The three suites

| Suite | What it must show |
|---|---|
| **Build gate** | `pnpm -r build` then `pnpm test` green; the bake asserts 2,372,157 rows, 87,640 pages and ten band edges; no statistics response with an empty `features` array; no group-by consumed without checking `exceededTransferLimit` |
| **Spec validation** | Both map specs validate against `@strata/schema`; every bound field appears in V1's field list; the object id is `OBJECTID` and read-only; the bound field list contains no `LegalDesc*`, no `Owner*` and no `Mail*` |
| **Driven in a browser** | The divider drags and both panes stay on the same ground; the use-class filter repaints both; a parcel click opens the card and loads its page's comparables; a comparables row flies and flashes both maps; the divergence readout follows the extent; the light↔dark switch swaps the basemap and re-paints the ink layers; the 1,181 no-lot-area parcels and the 60,677 off-roll parcels render as states rather than as numbers; and **the notice is visible on first paint without scrolling, on a phone as well as a desktop** |

---

## 7. Harvest gaps into `strata/docs/troubleshooting.md`

**Traps to add to `strata/docs/troubleshooting.md`.** Eleven entries. Each names the section it belongs in, and each is written so a reader who never sees this
recipe can act on it.

| # | Section | Entry |
|---|---|---|
| 1 | **§1 · Identity** | **A layer can declare `objectIdField: null` and still publish a working `OBJECTID`.** A 2.4-million-row county parcel service reports no object-id field in its metadata while carrying an `esriFieldTypeOID` column named `OBJECTID` that selects correctly. Bind the id explicitly and read-only; never infer it, and never assume the column called `OBJECTID` is the id — a neighbouring county's layer keys on `FID` and carries a decoy `OBJECTID` beside it |
| 2 | **§2 · Counting and paging** | **`resultOffset` paging is quadratic on a large ArcGIS layer; keyset paging is flat.** Measured on 2.37 M rows: offset 0 → 2.08 s, offset 500,000 → 22.35 s, offset 1,200,000 → 46.61 s, so a full walk takes 15.6 hours. `where <key> > '<last>'` with `orderByFields=<key>` and no offset is flat at 1.10–1.89 s and 25 % smaller on the wire — 51 minutes for the same walk. **Page by key, always** |
| 3 | **§2 · Counting and paging** | **A group-by statistics query caps at `maxRecordCount` groups and `resultOffset` does not page it.** 1,075 distinct values, 1,000 groups returned, `exceededTransferLimit: true`, 75 rows silently missing from the total — and `resultOffset=1000` returns the same first page again. The tail is unreachable by paging. Cross-check every group-by against `returnDistinctValues=true&returnCountOnly=true`, and slice by an explicit predicate when it is short |
| 4 | **§2 · Counting and paging** | **`returnCountOnly` and an `outStatistics` count can disagree on the same spatial query.** Reproducibly, on one envelope: 39,590 against 39,587, with `count(OBJECTID)` on a non-null id agreeing with the statistics path. The two apply the spatial predicate differently. **Pick one counting path and use it for every number on the screen**, or an indicator will contradict the table beside it |
| 5 | **§3 · Field semantics** | **`sum` on an `esriFieldTypeInteger` column silently returns `"features": []` above 2^31−1.** HTTP 200, no error, an empty array — which a KPI renders as blank or zero. Verified against the same field over a smaller population (1,075,804,869, fine) and the same query with `sum(CAST(field AS FLOAT))` (1,252,683,218,693). **Cast every money sum, and fail the build on an empty statistics response** |
| 6 | **§3 · Field semantics** | **Three `outStatisticFieldName` values are reserved: `avg`, `count`, `sum`.** Each returns HTTP 400 *"Unable to complete operation."* with an empty `details` array — the same signature as a type error and as several unrelated failures, so it sends a builder to the wrong place. `n`, `total`, `value`, `mx` and any non-keyword name work. Seven statistics in one request are fine when the names are not reserved |
| 7 | **§3 · Field semantics** | **A base-year / year column stored as a String errors on a numeric predicate, and only two of three casts work.** `where year_col < 1978` returns HTTP 400 with an empty `details`; `CAST(... AS INTEGER)` and `CAST(... AS FLOAT)` both return 248,139; `CAST(... AS DECIMAL)` returns the same 400. Note the contrast with a neighbouring county's sale-price column, where `CAST AS INTEGER` fails and `AS FLOAT` works — **try both casts, and record which one the service accepts** |
| 8 | **§3 · Field semantics** | **A sentinel's size depends on the filter you have not applied yet.** A `'0000'` base-year sentinel appears on 53,286 rows of a parcel layer — and on only 124 rows of the current roll year, because 53,162 of them sit in a roll-year-null population that also carries zero value throughout. **Slice a sentinel by the filter the product actually applies before reporting its size**, or a 129-row finding is reported as a 53,286-row one |
| 9 | **§4 · Geometry and measurement** | **`Shape.STArea()` is in the storage projection's units, which need not be the units the declared extent implies.** A county parcel layer declares `latestWkid: 3857` in its extent and returns `Shape.STArea()` in **square feet** on a State Plane foot projection. The test that settles it is latitude invariance: the ratio to true ground area was constant at 10.809–10.810 from latitude 33.82 to 34.74, where a Web Mercator reading would have varied by 2.7 % and been ten times larger. **Measure two parcels far apart in latitude before trusting an area column** |
| 10 | **§4 · Geometry and measurement** | **A published centroid column can contain Null Island.** 26 of 2.37 M parcels publish `CENTER_LAT`/`CENTER_LON` of exactly `(0, 0)`; every other row is populated and in range. An aggregate that averages centroids without a bounds gate drags a group centroid into the Gulf of Guinea. **Gate published coordinates to the layer's own extent, and count what the gate dropped** |
| 11 | **§7 · Rendering and the map** | **Three declarative wires that read as obvious and do not work.** `extentChange → panTo` between two maps does **not** sync extents: `extentChange` carries a `bbox` and no `oids`, `panTo` re-emits it as a `featureSelect`, and an empty `oids` is a **release** — so the far map clears its selection and closes its popup. `featureSelect → filter` **clears** a filter rather than scoping it, because `whereFromTrigger` has no `featureSelect` branch and the dispatcher then calls `setDefinition(layer, undefined)`. And `buttonClick` is a declared trigger with no shipped widget emitter, so any connection wired to it never fires. **Camera lockstep between two maps needs a small map-tool widget reaching both through the MapRegistry; a selection-derived filter needs a widget that re-emits a real `filterChange`.** Both are recorded here so the next recipe does not rediscover them |

**Also worth a line in §5 · Services and hosts:** an ArcGIS **cached** `MapServer` serves its tiles at
`/tile/{level}/{row}/{col}` — **row before column** — the reverse of the `{z}/{x}/{y}` order a raster template
is rewritten into. And `singleFusedMapCache: true` with a layer-level `minScale` means the publisher will not
draw that layer above the scale it names, however you ask for it.

**Core requests — the two widgets this design had to introduce, and one operation.**

| # | Request and why |
|---|---|
| C1 | A **`swipe-sync`** widget — camera lockstep between two named maps, reached through the app's MapRegistry. **This design's harvest candidate**, because a `swipe` over two maps is unusable without it and the shipped dispatchers cannot express it (entry 11 above). It generalises to every before/after comparison in the library: two vintages, two scenarios, two symbologies |
| C2 | A **`divergence-readout`** widget, or more usefully the primitive underneath it — *turn a scope into scored rows plus a summary, and re-emit the scope as a real `filterChange`*. The general gap is that **no shipped dispatcher turns a `featureSelect` into a filter**, so every selection-driven master-detail loop needs a widget to bridge it |
| C3 | A **`bands` analysis operation** — cut fixed quantile edges over a feature set once and assign a band from them thereafter. Every choropleth in this library re-implements it, and the difference between a fixed edge set and a per-view quantile is the difference between a legend that means something and one that does not |

---

## 8. Sources

**The one live data service.**

- **Los Angeles County parcels and assessment roll** — `public.gis.lacounty.gov`,
  `/public/rest/services/LACounty_Cache/LACounty_Parcel/MapServer/0`. 2,432,860 rows; 2,372,157 on roll year
  2026. Keyless, CORS-reachable with a reflected origin, `copyrightText` empty, no terms asserted. Probed
  2026-09-03 (V1–V16, V21–V23, V26).

**Derived at build time from that service, and shipped as local files.**

- `pages.geojson` — 87,640 assessor-map-page points with their medians, their divergence share and their
  within-page rank agreement (§5 step B).
- `band-edges.json` — the ten class-break edges, cut once, versioned (§5 step B6).
- `counties.geojson` — the 58-county NOT COVERED frame, baked from
  `services.gis.ca.gov/.../Boundaries/CA_Counties/MapServer/0` (V17).

**The basemap.**

- **OSM Gray** and **OSM Gray Dark (VersaTiles)** — `tiles.versatiles.org/assets/styles/{gray,gray-dark}`,
  from the vendored `@strata/map-controls` catalog (`vt-gray` / `vt-gray-dark`, `commercial-ok`).
  © OpenStreetMap contributors · ESA WorldCover 2021 · style © VersaTiles. Probed keyless as styles by the
  live suite. *(Until 2026-10-13 this was OpenFreeMap Positron / Dark, probed 2026-09-03 (V24); OpenFreeMap
  is now deny-listed by the catalog.)*

**Sources probed and not bound, each with the reason recorded in §3.2.** Sacramento County parcels and its
57,290-row sales layer · San Diego County parcels · Santa Clara County parcels · Orange County parcel
polygons · the statewide California parcel layer · the statewide vendor-derived parcel layer · the CAL FIRE
county boundary frame · a statewide median-home-price service that carries no price field · the county's own
cached parcel tiles · and any California assessment-appeals dataset, which does not exist (V14, V17, V18).

**The instruments this application is argued in.** California Constitution Article XIII A (Proposition 13,
1978) and the Revenue & Taxation Code implementing it — **§ 51(a)(2)** (decline in value; the lower of the
factored base-year value or market value at the 1 January lien date; temporary and annually reviewed; the
regular window 2 July – 30 November), **§ 80** (the base-year value is conclusively presumed unless applied
against in the year of enrolment or the three succeeding years; an error not involving a judgment of value
may be raised in any year it is discovered), and **§ 402.5** (a comparable sale must be sufficiently near in
time, location and character, and never more than 90 days after the valuation date). **Nordlinger v. Hahn,
505 U.S. 1 (1992)**, decided 8–1 on 18 June 1992 — divergence between neighbours' assessments is the lawful,
intended output of an acquisition-value scheme and is not a ground of appeal. **ISO 19152-4:2025**, the Land
Administration Domain Model Part 4 (Valuation Information), published 8 July 2025 — this application
implements the **assessed-value** area of Part 4 and says so, rather than claiming conformance to a standard
whose transaction-price and sales-statistics areas it has no source for. The **IAAO Standard on Ratio
Studies** — cited here **by exclusion**: every one of its statistics is a ratio of assessed value to sale
price, this roll publishes no sale prices, and so this application computes **no coefficient of dispersion,
no price-related differential and no sales ratio**, and states why. The **RICS Valuation Global Standards**
and the **International Valuation Standards**, effective 31 January 2025 — also by exclusion: this
application produces no value, so it triggers no conformance obligation, and the boundary is printed where
the reader can see it rather than left implied. *(The three standards texts are paywalled; each is cited from
its standard-setter's public catalogue entry, read 2026-09-03, and no clause of any of them is relied on.)*

**The county's own published figures, quoted as published and never mixed with a computed one.** The 2026
roll announced at **$2.272 trillion** net taxable across **2,399,978** taxable real-property parcels, a
sixteenth consecutive year of growth; and just under **16,000 parcels — 0.66 %** assessed below their
Proposition 13 trended base-year value. This application's own computed totals from the published layer are
**$2,212,782,936,833 gross** and **$2,134,496,042,596 net** (V12). **Both sets are printed; neither is used
to imply the other.**
