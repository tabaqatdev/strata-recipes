# Recipe — Portfolio & Asset Register (Real Estate)

> # ▲ v2 SHIPPED 2026-09-08 — THE CUSTOMER PATH IS WIRED, AND THE BUYER IS RESTATED
>
> **v1 is frozen at [`app/`](app/). v2 is [`app-v2/`](app-v2/). Versions are recorded in
> [`VERSIONS.md`](VERSIONS.md), which is the house rule for every category: a new version is a new
> folder beside the old one, never an edit of it.**
>
> **What changed in the product, in one line.** §2 named `FileDataSource` as *"the customer path, not
> shipped wired"*. It is now wired: a reader loads their own estate from a CSV or GeoJSON, personal
> columns are dropped and named, their headers are mapped onto this application's schema, and the whole
> reading recomputes over their assets. The generated estate stays as the demonstration.
>
> **THIS SOLUTION IS THE OCCUPIER PRODUCT, AND THE POSITIONING NOW SAYS SO.** The category names three
> buyers of record (§6). Ruling §C.8 dropped `facilities-and-space-utilisation` and placed the
> property-level *what we occupy, what it costs, what we can give back* read **here** — it is already in
> this file's purpose sentence, and the positioning had not caught up. It has now:
>
> - **The act is the occupier's and the owner's: hold, dispose, re-let, renew, give back.** Not the
>   lender's provision-price-disclose act, not the public estate inventory as a publishing duty, and
>   **not floor-level facilities operations** — the floor level is handed to local government and to
>   ArcGIS Indoors, which owns that geometry, and this application must never claim it.
> - **The occupier slide names one product, and it is this one.** There is no second occupier app to
>   build and none is planned.
> - **What makes it the occupier's rather than the lender's** is unchanged and load-bearing: the
>   **lease denominator** (§C.2), the tenure-and-lease-event clock, and now the fact that the estate on
>   screen can be **theirs**.
>
> **The hazard column stays a column.** §C.1's separation runs both ways: the hazard band here is one
> attribute of the estate and **may not grow a cost of compliance, a measure list or a code section**,
> because those are `property-hazard-exposure`'s whole subject.

> **State: RESEARCHED — buildable.** §§1–8 are complete (§1/§1.1 written 2026-09-07; §§2–8 written
> 2026-09-07). Endpoints are curl-verified and §4 carries the literal output. Build from this file.
>
> **§1's purpose sentence, §1.1 and the template are RULED and were not re-opened** — the category
> allocation pass ran 2026-09-02 and its rulings outrank anything a §1 might prefer. Start from the
> decision, not from a guess.
>
> **THE GATE §1 LEFT FOR §4 IS RESOLVED, AND IT CHANGED THE DESIGN.** §1 ruled that the aggregate
> lease-liability figure would render **empty with its citation** until the GSA *Lease Inventory*
> spreadsheet — the annual-rent half of the published lease aggregate — was resolved to an actual file and
> cited. **§4 resolved it.** `https://www.gsa.gov/system/files/August-2026-External.xlsx`, 1,626,961 bytes,
> **7,368 real leases**, carries `Current Annual Rent`, `Lease Effective`, `Lease Expiration`,
> **`Termination Right Date`** and **`Renewal Options Left`**. So the app now carries a **measured**
> aggregate lease-liability benchmark — **$5,838,396,051** in force, **$2,555,651,648** rolling off inside
> five years — **and a measured optional-versus-contractual split**, which §1 could only propose as an idea.
> The generated estate's **own** money column stays empty by rule, because it is the customer's; the
> benchmark is somebody else's estate, published, which is exactly why it may be shown. See §4 T7–T12.

> **BUILT 2026-09-07 → `app/`.** Every §4 endpoint re-probed on the build date and all seventeen traps
> reproduced. **Two published figures did not survive the build**: §4 T11's optional/contractual split
> (corrected in place below, with its mechanism) and, in the same file, a new eighteenth trap — the
> break right that is not a break right. **§2.8's fallback did not cost the motion**: the house
> self-contained pattern has no registry for `horizon-bar` to be missing from, so the bar ships with
> play, step and the clock selector. Suites: **243 live · 206 offline · 80 contrast measurements ·
> the browser suite over real headless Chrome.** Read `app/README.md` §6 before re-deriving anything
> from §4.

**Template: `time-player` — RULED 2026-09-02, CHANGED from `chart-board`** (released to
`tenant-mix-and-catchment`, because a brushable distribution rail is the adjacent category's collateral map
and carries no time). **Signature loop:** step the **horizon bar** → the estate re-scopes to what reaches a
lease or tenure event by that date via a time `definitionExpression` on the event-date field, the map
repaints by **tenure** (owned · leased · licensed) and by event proximity, and the KPI row recomputes the
area and count rolling off → select an asset and its own event series loads in the linked chart; attribute
filters (use class, region, tenure) **stack** with the time filter. Widgets `map date-filter chart kpi table
filter`. Silhouette family: **web page & narrative** (the house guideline files the time player there).
Motion is the signature, and it is the one thing no neighbouring register has.

**Published brief** — verbatim from `strata-website/src/pages/categories.rs`,
`Category { slug: "real-estate" }`, read 2026-09-02:

> **Portfolio & Asset Register** · سجل المحفظة والأصول · Status: **Soon**
> EN: "Every property owned or leased, with status, value and use"
> AR: "كل عقار مملوك أو مستأجر، مع الحالة والقيمة والاستخدام."
> Standard: **Portfolio reporting**

*The brief is quoted as published, in both languages. **The application ships English only** — ruled
by the allocation pass 2026-09-02 and binding: one language, LTR throughout, no language switcher, no
`I18nProvider` Arabic locale, no RTL mirroring and no bilingual field aliases, popup labels, legend labels,
KPI captions, chips, export headers or PDF strings. The §2 capability sweep carries the row *"i18n —
deliberately not used: English-only product decision"*; a sweep that omits the row reads as a gap, not as a
default. The Arabic name above is positioning quoted as published — it does not travel into design text, an app,
a field alias, a popup label or a presentation.*

---

## 1. Study — the business, the standards, and what the public record can and cannot answer

*Written 2026-09-07. The purpose sentence, the buyer, the unit of answer, the template and §1.1 were ruled by
the category allocation pass and are **not re-opened here**. What follows is the business research behind
them, the published standards and statutes this product is argued in, the benchmarks as actually page-read
on the date given, the data question settled in §1 rather than deferred, and the **six places where the
evidence reshapes what the build must say or do**. Where a page could not be read, that is said, and nothing
is asserted from it.*

### 1.0 The question, the decision, the buyer, the act

**The one business question — RULED, unchanged.**

> Across everything this organisation owns **and leases**, **what reaches a lease or tenure event inside the
> planning horizon — and what is it worth to hold, give back or re-let?**

**The decision it drives.** Hold, dispose, re-let or renew — taken on the estate's own composition and its
event clock, never on an external exposure. The first clause is a register, and every incumbent ships one.
**The second clause is the product**: the event clock, and what rolls off it.

**The buyer of record — OCCUPIER, picked and not split.** A group estates director, a head of corporate real
estate, a workplace or portfolio lead — the person who signs a lease-event or consolidation decision, and
whose own definition of a gap is *space paid for and not used*. Owner asset management sits inside the same
buyer where the organisation holds freeholds alongside its leases, because the act is identical: hold,
dispose, re-let, renew. It is **not** the investor/developer buyer, who is choosing where the next pound of
capital goes and has no estate to give back. It is **not** the public buyer, who maintains a register as a
duty and publishes it. An app built for two of the three is built for neither.

**The act it takes.** **Owner / occupier — hold, dispose, re-let, renew.**

**The acts it is forbidden to take.** It is **not the lender or insurer**: it prices nothing, provisions
nothing and discloses nothing against a book of property somebody else occupies, and it issues no
per-address determination. It is **not the publisher of record**: it maintains no public estate inventory,
no parcel register and no zoning classification, it discharges no publishing duty, and it orders nothing by
the reader's available recourse. It is **not the brand**: it states no market share, no denominator and no
catchment. It is **not the developer**: it renders no construction stage and no delivery programme. And it
does **not read the floor level** — no floor plan, no desk, no occupancy sensor, no cost per square metre of
workspace.

**The unit of answer.** An **estate re-scoped to a horizon**, carried by tenure and event date: the same
estate, redrawn as at a chosen date, with the assets that reach a lease or tenure event by that date
separated out, and the floor area and asset count rolling off recomputed against it.

### 1.0a What the industry calls this, and where the argument sits in 2026

The category has two settled names and they belong to two different software markets, which is the single
most useful thing this research produced.

**Lease administration and lease accounting** is a finance market. Its products abstract a lease into a
record, run the accounting subledger against it, alert on critical dates, and produce the disclosure. Its
vocabulary is the accounting standard. **Integrated workplace management** is a facilities market. Its
products carry the same lease record plus space, maintenance, capital planning and workplace services in one
data model. Its vocabulary is the building. **Location analytics** is a third market, and it carries the
building on a map and does not carry the lease at all.

**The market moved in three ways the internal roster does not record, and all three were verified on the
vendor's own pages on 2026-09-07.**

- **IBM TRIRIGA is being retired.** IBM's own support notice states that **"IBM Maximo Real Estate and
  Facilities 9.x, part of IBM Maximo Application Suite (MAS) 9.x, is the designated upgrade path for IBM
  TRIRIGA"**, that **"Software ordering for these programs will conclude on January 28, 2026"**, that
  TRIRIGA SaaS is no longer available for new orders from that date, that sustained and extended support
  begins **September 30, 2027**, and that customers **"must complete their transition to MAS Real Estate and
  Facilities (REF) by April 2029 to remain eligible for dual support."** The TRIRIGA product page itself now
  carries the line **"IBM Maximo Real Estate and Facilities — the evolution of IBM TRIRIGA."**
- **Archibus is now Archibus by Eptura**, following the merger that formed Eptura, and is sold and
  implemented under that brand.
- **Cherre was acquired by RealPage.** Cherre's own site carries a press release **"RealPage Acquires
  Cherre"** dated **2026-07-14**. The internal roster files Cherre alongside Altus; that ownership is stale.

**Where the argument actually sits.** Across every lease platform read in this pass the pitch is the same
three claims — one record for the portfolio, compliance with the named accounting standard, and an alert
before a critical date passes. Not one of them argues about **where** the estate is. And on the other side,
the location-analytics incumbent argues about where the assets are and does not mention a lease at all.
**The two halves of this app's purpose sentence are sold by two different industries that do not read each
other's output**, and that gap is the whole product.

### 1.0b The standards, statutes and obligations that decide the answer

A real-estate app whose §1 cannot name the standard is a topic, not a product. Eight decide this one, and
two of them decide it in ways that change the interface.

**1 · IFRS 16 *Leases* (IASB) — what a lease event is, and when it happens.** A lessee **"is required to
recognise a right-of-use asset representing its right to use the underlying leased asset and a lease
liability representing its obligation to make lease payments"**, for **"all leases with a term of more than
12 months, unless the underlying asset is of low value"** (IFRS Foundation standard page, read 2026-09-07).
The decisive clause is the definition of the term itself: paragraph 18 requires the lease term to be the
**non-cancellable period**, together with **periods covered by an option to extend if the lessee is
reasonably certain to exercise it**, and **periods covered by an option to terminate if the lessee is
reasonably certain not to exercise it**, with paragraph B37 requiring all facts and circumstances that
create an economic incentive to be considered. **So the date this app filters on is a judgement, not a
fact**, and the app must say whose judgement it is.

**2 · ASC 842 *Leases* (FASB) — the disclosure whose shape this app already has.** A lessee must present a
**maturity analysis of lease liabilities**: undiscounted cash flows for **each of the first five years
individually and a single total for all periods thereafter**, **operating and finance leases shown
separately**, reconciled to the liabilities carried on the balance sheet. **That is a horizon table.** Every
organisation in scope already produces one, every year, for its auditor. **What no version of it carries is
the asset or the geography** — it aggregates money by year and discards which buildings, where, and how much
floor area. This app is the same horizon read on the estate instead of on the ledger, and that is why the
signature loop is an obligation the buyer already has rather than an interface idea.

**3 · GASB 87 *Leases* — the same obligation for a public occupier.** Effective for fiscal years beginning
after **15 June 2021**, a government lessee recognises a **lease liability and an intangible right-to-use
lease asset** at the beginning of the lease term, and discloses **a schedule of future lease payments**. It
is named because a public university, transit agency or county that occupies leased space is an occupier
buyer, and it reaches this app through its own estate — **not** through anybody's published register.

**4 · California Revenue & Taxation Code § 61(c) — the second clock, and it disagrees with the first.**
Read on the Legislature's own site 2026-09-07: **the creation of a leasehold interest in taxable real
property for a term of 35 years or more, *including renewal options*, is a change in ownership**; so is
**the termination of a leasehold interest which had an original term of 35 years or more**; and so is **any
transfer of a leasehold interest having a remaining term of 35 years or more.** A change in ownership resets
the assessment. **The statute counts renewal options mechanically; IFRS 16 counts them only when exercise is
reasonably certain.** The same lease therefore has two ends, they can fall in different horizon buckets, and
an app that renders one date silently answers the wrong question for the other purpose. This is the sharpest
finding in the study, and §1.0g turns it into a design requirement.

**5 · ISO 55000:2024 and ISO 55001:2024 *Asset management*.** ISO 55000 gives the vocabulary, overview and
principles; ISO 55001 **"specifies requirements for an asset management system"** and **"is applicable to
all types of assets and all types and sizes of organizations."** An asset is an item, thing or entity with
potential or actual value to the organisation, and the series is explicit that **intangible assets including
leases are in scope**. It is the frame that makes an owned freehold and a leased floor two rows of one
register rather than two systems.

**6 · APA Land-Based Classification Standards — tenure is a published classification, not a house label.**
LBCS is published by the American Planning Association **"to allow jurisdictions, agencies, and institutions
at the local, regional, state, and national levels to share land-based data"**, across **five dimensions**:
activities, functions, building types, site development character and **ownership**. The ownership dimension
codes read **1000 — no constraints, private ownership**, **2000 — some constraints, easements or other use
restrictions**, **3000 — limited restrictions, lease/tenancy arrangements**, **4000 — public restrictions,
government ownership**, and on through nonprofit and joint ownership to **9000 — not applicable**. **The
tenure axis this app repaints by is dimension five of a published standard**, and the app should say so
rather than invent three words.

**7 · ANSI/BOMA Z65.1-2024 *Office Buildings*, and IPMS.** The standard's stated purpose is to calculate
**rentable area**, and BOMA is a founding member of the IPMS Coalition, with the office standard published
as compatible with IPMS for Office Buildings. It matters because this app's headline number is an **area**
rolling off a horizon, and **two area figures measured to different standards cannot be compared at all**.
Any area shown here names its measurement standard or is not shown.

**8 · RICS *Valuation — Global Standards* (the Red Book), with IVS.** RICS publishes it **"as part of our
commitment to promote and support high standards in valuation delivery worldwide"**; it **"details mandatory
practices for RICS members undertaking valuation services"**, with International Valuation Standards as the
key global guidance, and the current global edition took effect **31 January 2025**. It is named here as a
**boundary**: this app states no opinion of value on any asset. **We assemble the evidence; the valuer signs
it.**

### 1.0c The benchmarks — page-verified 2026-09-07, and what each one cannot do

*The internal roster is a starting list, not a finding. Each row below was opened on the date given. Two
vendors could not be read at all and are recorded as unread rather than described.*

| Benchmark | What was actually read | What it cannot do |
|---|---|---|
| **CoStar Real Estate Manager** | **"Audit-Ready Lease Accounting"** for **ASC 842 and IFRS 16** with enterprise-level controls; **"Automated critical date notifications"**, **"Automated renewal transactions"**, **"Automated lease remeasurements"**, **"Continuous lease change alerts"**, **"Integrated CoStar market data"** and **"Portfolio planning analysis"** | **No mapping, GIS or geographic visualisation is mentioned anywhere on the page.** The critical date is a notification in a queue, not a place on a map |
| **Accruent (Lucernex) lease administration** | **"manage dates, analyze rent costs, and seamlessly integrate into your existing solutions"**; **"Stay on top of key dates with alerts"**; **"clickable lease abstracts, configurable dashboards, mobile access workflow builder"**; **"adheres to lease accounting standards such as IFRS 16 and ASC 842"**; automated tracking of **"expiration dates, renewal deadlines, rent escalations"** | **No maps or geographic visualisation mentioned anywhere.** The portfolio is a dashboard of rows |
| **Planon Real Estate Management** | **"Understand your obligations, meet your commitments and leverage your opportunities in all of the locations you have under contract"**; **"Easily track and compare the performance, costs, and value of all your organization's locations to make data-driven portfolio decisions"**; **"Comply with accounting guidelines set by FASB, GASB and IFRS"** | **No maps, GIS or geographic visualisation anywhere on the page**, and the page read carried **no lease-expiration or critical-date feature at all** — that sits on a separate lease-accounting product |
| **IBM TRIRIGA → IBM Maximo Real Estate and Facilities** | **"Streamline lease administration and lease accounting"**, **"AI-powered lease abstraction accelerates contract onboarding"**, **"a single source of truth for all real estate and facilities data"**, **"optimize space utilization within and between buildings"**; and the product line is **"the evolution of IBM TRIRIGA"** | **No maps or GIS mentioned.** And the incumbent is **mid-retirement** — ordering closed 2026-01-28, sustained and extended support from 2027-09-30, migration to Maximo REF required by April 2029. A buyer in this window is choosing a platform, not defending one |
| **Archibus by Eptura** | Lease abstracting, critical dates, rent schedules and ASC 842 / IFRS 16 support integrated with portfolio decisions, plus bulk renewal generation; capabilities span real estate and lease management, capital planning, space, assets, building operations and sustainability | Read through the vendor's own release and marketplace listings rather than a single product page. **Nothing read describes a map of the estate.** Reported mindshare in the workplace-management category is falling sharply year on year |
| **MRI ManhattanONE** | **"helps real estate occupiers make strategic decisions with speed and confidence"**; **"Centralize all disparate real estate data into one single source of the truth"**; a Leasing module to **"track and manage all aspects of your real estate and capital asset leasing"**; **"Conform to the new FASB ASC 842 and IASB IFRS 16 lease accounting standards"**; a Space module to **"visualize, understand, measure, and act on the space needs"** | **The closest incumbent by buyer — it names the occupier explicitly — and it mentions no maps or GIS.** Its space module reads the floor level, which is deliberately out of scope here |
| **Visual Lease** | **"enterprise solution designed to unify your lease portfolio"**; **"Manage the entire lease lifecycle efficiently, from acquisition to termination"**; **"Generate disclosures, journal entries, reports and footnotes to meet lease accounting standards"**; **ASC 842, IFRS 16, GASB 87 and GASB 96**, each with a dedicated compliance section | **No maps, GIS or geographic visualisation anywhere.** The page read named no specific expiration, renewal-deadline or termination-option feature — the product is the disclosure, not the decision |
| **Nakisa** | **"consolidates your lease administration and lease accounting into one comprehensive solution, powered by AI-driven automation"** for **"large commercial lessees"**; **"Critical dates management"**; **"Manage obligations, handle renewals, amendments, and terminations"**; **"permission-based dashboards"** letting a user **"visualize your entire portfolio and drill down to critical information"**; IFRS 16, ASC 842 and local GAAP, with GASB 87 in the navigation | **No maps, GIS or geographic visualisation anywhere.** "Visualize your entire portfolio" means a chart, and the drill-down ends at a record |
| **Esri — real estate portfolio and investment management** | **"Access insights about all your assets, anywhere, on any device"**, **"Quickly access precise local data about all your real estate assets"**, **"Access information on occupancy, building maintenance, property valuation, and more"**, **"see—in real-time—relevant data that can affect properties"**; products named are ArcGIS Pro, Business Analyst, Online and Insights | **The page mentions no lease, no lease expiration, no tenure, no owned-versus-leased distinction and no time or horizon control.** This is the mirror image of every row above: the map without the lease |
| **Esri — real estate corporate services** | **"Access authoritative geographic data, analytics, and maps"**, **"Support your teams with centralized maps and data"**, with a digital portfolio, property data collection and a mapping centre | **No lease administration, no lease expiration, no owned-versus-leased distinction and no dispositions.** The same gap, confirmed on a second Esri page |
| **MSCI Real Estate / Real Capital Analytics** | **"One of the industry's leading global databases for all global commercial properties, transactions, investors and loans"**, **"$50 trillion+ Transactions"**, **"$2 trillion+ Private real estate assets covered"**, **"80+ Performance indexes"**, **"Proactively measure and manage tenant and income risk across your portfolio"** | **Investor-side and transaction-grain.** The page mentions no lease expiry, no owned-versus-leased tenure, no occupier estate and no maps. "Tenant and income risk" is a landlord's read of somebody else's lease |
| **Cherre (RealPage)** | **"Real estate data management made beautifully simple"**; data that is **"connected, clean, reliable, and accessible"**; for investment managers, **"Evaluate risk, benchmark performance, and optimize your portfolio"**; and **"RealPage Acquires Cherre"**, 2026-07-14 | A data-integration layer, not an application. **No lease-expiration analysis, no maps and no geographic visualisation on the page read** |
| **VTS** · **Yardi Corom** | ⚠ **NOT READ.** Both answered **HTTP 403 to a server-side fetch** on 2026-09-07 — vts.com twice, including its own agent-facing page, and the Yardi Corom page once. Vendor-search summaries describe VTS as landlord-side, monitoring **lease roll, vacancy exposure and renewal risk**, and Yardi Corom as a corporate lease-portfolio product | **Nothing is asserted from either.** The one thing that matters here is a boundary that holds regardless: a landlord's **lease roll** is the expiry schedule of income from tenants it does not occupy. This app's roll-off is the **occupier's own obligation** — cost and floor area it can hand back. Opposite sides of the same document |
| **The standards, not a vendor** | IFRS 16, ASC 842 and GASB 87 each require a forward schedule of lease payments; ASC 842's is explicitly **each of the first five years individually plus a thereafter total, operating and finance separately** | **The disclosure is money by year with no asset and no geography.** It cannot tell an estates director which buildings, in which region, carrying how much floor area |

**What the benchmark set proves, in one line.** **Every lease platform read carries the event and refuses
the map; the mapping platform read carries the estate and never mentions the lease.** Not one page read in
this pass — vendor, comparison or standard — puts an occupier's owned-and-leased estate on a map under a
lease-event horizon. Searching for the combination directly returns generic time-slider documentation and
lease-extraction tools, which is what an unoccupied position looks like.

### 1.0d THE DATA QUESTION — settled here, in §1, and not deferred

**Everything the headline lane needs is either licensed or unpublished, and that was true before the study
started.** An organisation's own owned-and-leased estate, its lease terms, its break and renewal options,
its floor area, its book or insured value and its occupancy cost are **the customer's data**. Where a vendor
sells a version of it — **CoStar, LightBox, Regrid, ATTOM, Reonomy, Placer.ai, SafeGraph/Advan, Foursquare**
— it is licensed, and it is named and excluded here as the incumbent and as an optional customer-supplied
upload. It is never shipped, mirrored or derived from. **Answering an anonymous HTTP request is not a
licence.**

**So the estate lane is SYNTHETIC and structural, and that is a ruling, not a workaround.** The application
cannot be shown without an estate, and no open source lists one. The generated estate must therefore meet
all four conditions: **seeded**, derived from **published aggregate figures and never from geometry**,
**filtered** so it cannot attach to the wrong feature, and **labelled generated on every screen and in every
export** — never mixed into a figure that is measured.

**The seeding aggregate, verified.** The **BLS Quarterly Census of Employment and Wages** publishes **"a
quarterly count of employment and wages reported by employers covering more than 95 percent of U.S. jobs,
available at the county, MSA, state and national levels by industry."** County-level data is available
through the downloadable files (from 1975) and Open Data Access (from 2021), and the annual CSV layout
carries **`annual_avg_estabs_count`** — *"annual average of quarterly establishment counts for a given
year"* — alongside `annual_avg_emplvl`. **It also carries `disclosure_code`, a one-character field that is
blank or `N` for not disclosed.** That flag is load-bearing: a county-by-industry seed that ignores it
silently under-counts exactly the cells where an industry has few enough employers to be suppressed, which
at county grain is a large share of the interesting ones. **Read the flag and render the suppression; never
impute across it.**

**A published lease-term aggregate EXISTS, and this is the study's most consequential data finding.** The
GSA **Inventory of Owned and Leased Properties** is published on data.gov by the General Services
Administration, updated **weekly**, released **Creative Commons Zero 1.0** public domain, with current
resources dated **2026-08-28** (`2026-8-28-IOLP Leases.xlsx` and `2026-8-28-IOLP Buildings.xlsx`). Its
documented fields include an **Owned/Leased flag**, **"Lease Effective/Expiration Dates (Leased Only)"**, a
**Lease Number**, **"Rentable Square Feet — Total rentable square feet in building"**, **"Available Square
Feet — Vacant space in building"**, street address, city, state, and **"Longitude and Latitude — Map
coordinates of the building (only through .csv export)"**. **That is a real, open, measured owned-and-leased
estate carrying expiry dates and floor area** — the thing this category was recorded as not having.

**What it may be used for, and what it may not.** It is the **published aggregate** the synthetic rule
requires, and nothing more. Its **distributions** — lease term lengths, how expiries cluster by year, the
owned-versus-leased split, rentable square feet by asset type — calibrate the generated estate and give the
roll-off a **measured benchmark line with its citation on the face of the app**. **It may not be the
estate.** Binding it as the protagonist would make this a publishing duty over public holdings, whose act is
*inform*, and that is a different product with a different buyer. And condition two forbids deriving a
synthetic lane from geometry, so **the inventory's points, addresses and building identities are barred from
travelling into the app at all** — only its published figures do.

**The money half is still not settled, and the ruling therefore stands.** The inventory's documented field
list **does not include annual rent**. GSA publishes a separate *Lease Inventory* spreadsheet, whose
data.gov record (publisher: Public Buildings Service; last updated 2026-05-20) resolves its **only resource
to a GSA landing page rather than a file** and itemises no fields, so nothing about its contents is asserted
here. **Until §4 resolves that file in a browser and cites it, the aggregate lease-liability figure renders
EMPTY with its citation.** Individual generated event dates may drive the horizon. **No aggregate money
figure is reported off generated dates**, in the app or in any export.

**"Value" in the published promise, resolved.** The value column **is** book value, insured value or a
customer-supplied figure, it **says which on every screen and in every export**, and it is **never an
opinion of value**. No automated valuation, no estimated market value, no yield, no residual, no rent. Where
the honest answer to a question about an asset is an opinion of value, this app's answer is the evidence
underneath it and the boundary printed beside it: **we assemble the evidence, the valuer signs it**, and
conformance to the Red Book and to IVS is the valuer's, not the software's.

**Area, and why it is a data question rather than a display one.** The headline number is floor area rolling
off a horizon. Two area figures measured to different standards are not comparable, so **every area figure
in this app names its measurement standard — ANSI/BOMA Z65.1-2024 or IPMS** — and a figure whose standard is
unknown renders as unknown rather than as a number.

**What is not read at all.** Floor plans, net internal area, desks, occupancy sensors, badge data, room
bookings and cost per square metre. None of it is published, none of it can be generated honestly from a
published aggregate, and person-level occupancy data does not enter a template under any framing. **This app
does not read the floor level.**

**Does the solution survive the data question? Yes — and the survival is conditional in a way that must be
said plainly.** The business question needs an estate's **composition and its event clock**, both of which
are the customer's and both of which can be generated honestly from two published aggregates and labelled as
generated. It does **not** need a market value, a rent or an occupancy rate — the lanes that are licensed or
absent. **The lease half is load-bearing and it survives**: lease events are generatable under all four
conditions and calibrated against a real published inventory of leases with real expiry dates. Had that not
been true, the solution would return to the allocation pass, because without leases this is a weaker copy of
a register that already ships next door.

### 1.0e The honest scope, and the coverage that has to be stated

**The verified market is US-California, because that is where the property data is verifiable — not
necessarily where the buyer is.** The buyer of record is an estates director who may sit anywhere; the
evidence this app is demonstrated on sits in California, and the app says so on its face. The one measured
lease inventory named above is **federal and national**, and it is used as a benchmark distribution, never
as a coverage claim.

**"California" is not a coverage claim in this category, so here is the frame, county by county.**

- **The parcel frame is Los Angeles County only** — the one county-scale parcel frame verified in this
  repository, at **2,432,860 parcels**, published **without owner names**, and additionally carrying assessed
  value and the Proposition 13 base year. **Everything outside it renders NOT COVERED, never empty ground.**
  Of the four other counties probed for this category, San Diego (1,089,753) and Santa Clara (504,648)
  return geometric frames only, Sacramento (508,564 active) carries twelve owner-identity fields that would
  have to be dropped by name, and Orange County returns no attributes at all and is not bindable.
- **The parcel frame is context, never a join.** Generated assets are **filtered so that no generated asset
  attaches to a real parcel record or a real address**. The frame exists so the map has a real city under
  it, not so a fictional lease can be read as belonging to somebody's building.
- **The jurisdiction frame is statewide** — **483 incorporated cities**, with unincorporated territory
  rendered **"unincorporated — county jurisdiction"** and never as a gap, because unincorporated county
  territory appears in neither published city layer.
- **Every number carries its source and its vintage on the face of the app.** A modelled figure is labelled
  modelled. A geography with no data renders **"not covered"**, never zero. Nothing truncates silently.

**The hazard read is a column and a filter, never a page.** An asset's hazard band is one attribute of the
estate, on exactly the same footing as its use class and its tenure. There is no peril sheet, no
return-period stepper, no per-asset exposure score, no scenario comparison and no hazard page. If the hazard
read grows past a column, the app has become somebody else's product.

**What this is not.** Not a valuation and not an opinion of value. Not a lease accounting system and not the
ASC 842, IFRS 16 or GASB 87 disclosure — it renders no journal entry, no subledger and no footnote, and it
is not audit evidence. Not a system of record for leases: the record of a lease is the lease. Not a
determination of any kind — not a change-in-ownership determination under the Revenue & Taxation Code, not a
tax assessment, not legal advice. Not a facilities or space-utilisation product. Not a public estate
inventory. Not a forecast. **Analytics only, with no write path**, so the application runs identically on
Strata Serve and on ArcGIS because it never writes to either. **Every screen and every export says so.**

**Identity and licence, as rules.** No owner name and no natural person's address enters any layer, popup,
table or export; bound fields pass an explicit allow-list, and this recipe names the fields it dropped.
Licensed vendors are named as the incumbent and as an optional customer-supplied upload, and are never
shipped, mirrored or derived from. The coexistence story is the one the category tells everywhere: a firm
that already licenses a commercial extract, or that runs its own lease system of record, pushes **its own
data in** and keeps it. **We ship the frame, not their asset.**

**Language.** This application ships **English only**, left-to-right throughout, with no language switcher,
no bilingual field aliases, popup labels, legend labels, indicator captions, chips, export headers or PDF
strings. Nothing in the verified business research surfaced an audience that needs a second language: the
accounting standards, the asset-management standard, the classification standard, the measurement standard,
the California statute and every vendor page read are all English. **Recorded as an out-of-scope finding,
not a decision taken here** — if a deployment market genuinely needs a second language, that is an
allocation decision.

### 1.0f The number that would be NEW

Three, and the first is what the whole product is for.

**1 · The horizon roll-off, in floor area and asset count, on a map, by tenure.** Step the horizon to a date
and the application answers: **how much of the estate reaches a lease or tenure event by then, how much
floor area rolls off with it, how many assets, and where they are.** Every organisation in scope already
produces the money half of this annually, because ASC 842 and IFRS 16 require a maturity analysis of lease
liabilities by year and GASB 87 requires a schedule of future payments. **None of those disclosures carries
an asset or a location** — they aggregate cash and discard the building. And no lease platform read in this
pass draws a map, while the mapping platform read never mentions a lease. The number is not new because it
is clever. **It is new because the two industries that could produce it do not read each other's output.**
The moment the horizon bar moves, this application and any lender's portfolio map are visibly not the same
product, because a lender holds no lease term, no break option, no expiry date and no renewal at all.

**2 · The split of the roll-off into what is optional and what is contractual.** IFRS 16's own definition of
the lease term is built out of options — extension options reasonably certain to be exercised, termination
options reasonably certain not to be. **So the roll-off separates cleanly into events the occupier controls
(a break, a renewal) and events that simply arrive (a hard expiry)**, and those two numbers drive completely
different decisions. The first is a negotiating position. The second is a deadline. No benchmark page read
in this pass reports the split, and the estates director's actual question — *how much of this is ours to
decide* — is answered by it directly.

**3 · The two-clock divergence, named as a finding.** IFRS 16 counts renewal options into the lease term
only when exercise is **reasonably certain**; California Revenue & Taxation Code § 61(c) counts them
**mechanically**, and a leasehold of 35 years or more **including renewal options** is a change in ownership
that resets the assessment. The two clocks can put the same lease in different horizon buckets. The
application can therefore report **how many assets in the estate have an accounting end date and a statutory
term that disagree**, and let the horizon bar be told which clock to read. **The honest limit is stated with
it:** the statutory reading is a screen, not a determination — a change in ownership is determined by the
assessor — and long leaseholds are a minority of any corporate estate, so this is a labelled column and a
filter, never a headline count. Inventing certainty here would be the exact sin this study accuses the
closed-model incumbents of.

### 1.0g What this study reshapes

*The purpose sentence, the buyer, the unit of answer, the template and the collision rulings are ruled and
stand. These six change what the build must say or do.*

1. **The horizon bar must name its clock.** Because IFRS 16 paragraph 18 and Revenue & Taxation Code § 61(c)
   define a lease term differently, a single unlabelled event date is wrong for one of the two purposes. The
   bar reads a named clock, the label is on screen and in every export, and the divergence between the two
   is available as a column.
2. **The roll-off splits into optional and contractual.** One number is a decision the occupier owns; the
   other is a date arriving. Reporting them as one figure destroys the distinction the buyer is paid to
   manage.
3. **The tenure repaint takes published codes, not invented words.** Owned, leased and licensed map onto the
   LBCS ownership dimension — **1000** private ownership with no constraints, **3000** limited restrictions
   covering lease and tenancy arrangements, **4000** public restrictions — and the app cites the
   classification instead of asserting three labels of its own.
4. **Every area figure names its measurement standard.** ANSI/BOMA Z65.1-2024 or IPMS, on screen and in
   every export. An area whose standard is unknown renders unknown. The headline number is an area, so this
   is not a footnote.
5. **The generated estate is calibrated against a real published inventory of leases, not against
   establishment counts alone.** BLS QCEW gives *how many* and *where*, by county and industry, with its
   `disclosure_code` suppression flag read rather than ignored; the GSA owned-and-leased inventory gives
   *how long leases actually run and how expiries cluster*. Two published aggregates, neither of them
   geometry, and a measured benchmark line the roll-off can be shown against. **The aggregate money figure
   stays empty with its citation** until §4 resolves the separate GSA lease-inventory file in a browser.
6. **The benchmark roster is stale in three places, and the pitch must not cite it as read.** IBM TRIRIGA is
   mid-retirement, with ordering already closed and a 2029 migration deadline; Archibus is now Archibus by
   Eptura; Cherre was acquired by RealPage on 2026-07-14. **And the positioning line that survives all three
   is not "better than an IWMS" — it is that the lease industry ships the event without the map, and the map
   industry ships the estate without the lease.**

---

### 1.1 Sibling collisions — RULED, and written out in full

*Standalone. This section names every neighbouring product this application could be confused with, the
device each one owns, and what that forbids here. Nothing below refers the reader to another file, because a
finished recipe cannot: everything a builder must respect is stated here, in words.*

#### The ruling

**SURVIVES, on the denominator, against two built neighbours and one published register.**

**The different denominator, and it is structural.** A lender's denominator is a **loan book**: properties
the bank does **not** occupy, carried at exposure at default, entering and leaving as loans are written and
repaid. This application's denominator is an **occupier's or owner's own estate**, carried by **tenure** —
and roughly half of a corporate estate is **leased**, a dimension no lender application has at all. A
collateral map cannot represent a lease, because a lease is not collateral. A concentration analyser cannot
represent one, because a lease is not an exposure against a limit. And a public estate inventory is a
publishing duty whose act is *inform*; it never asks whether to give a floor back.

**The number that proves the difference is on screen.** How much of the estate reaches a lease or tenure
event inside the planning horizon, and what floor area and how many assets roll off with it. No lender
application can produce it — they hold no lease term, no break option, no expiry date and no renewal — so
the moment the horizon bar moves, the two products are visibly not the same.

**The losing options, named.** *Drop this solution and let the collateral map carry the portfolio read* —
rejected, because that application's denominator is exposure at default on property somebody else occupies,
it carries no tenure dimension of any kind, and it therefore cannot answer the question this solution exists
for. *Keep it but cut the leases and ship an ownership register* — rejected explicitly: without leases this
**is** a weaker copy of a register that already ships, and **the lease half is load-bearing, not optional.**

#### The neighbours, and what each one's ownership forbids here

**A built collateral portfolio map, in financial services.** It renders a portfolio of properties brushed
against hazard, for a lender. It owns **a rail of brushable distribution charts as the primary navigation**
and **an exposure indicator as its headline figure**. **Barred here:** this application does not lead with a
brushable chart rail, and its headline figure is never an exposure. Its charts are linked to a selected
asset and to the horizon; they are not the navigation.

**A built concentration and exposure analyser, in financial services.** It ranks buckets by how far they
have consumed a board-approved limit, pins breaches to the top, and keeps the denominator on screen at all
times. It owns **rank numerals against a limit** and **the limit-utilisation ledger**. **Barred here:**
nothing in this application is ranked by utilisation of a limit, no numeral column ranks assets against a
threshold, and there is no ledger of breaches. An estate has no limit to breach.

**A built cash-service routing application, in financial services.** It owns **a replenishment calendar**, a
**cash curve over time**, and a **proposed-versus-committed cost card**. **Barred here, and this is the
sharpest visual risk in the whole design**, because a time-driven application carrying a calendar and a cost
card reads as a service schedule. This application's time control drives a **tenure and event-date re-scope
of an estate**, not a route or a service window. There is no calendar grid, no proposed-versus-committed
comparison and no cost card.

**Built peril and exposure applications, in financial services.** Between them they own **the per-address
peril sheet** — one pin, one address, a grid of synchronised single-peril panes each carrying its own class,
its own vintage and its own dashed line to the nearest differing boundary, deliberately never averaged into
one grade — and **the per-asset exposure score**, every asset scored on each peril's own published severity
rungs, with a stepper that re-scores the portfolio in place, a band-change counter naming the movers and a
per-asset decomposition — and **the scenario-pathway comparison**, two synced panes stepping a horizon with
a divergence readout. **Barred here in full:** this application computes no peril score, prints no
return-period stepper, assembles no per-address hazard sheet, and runs no scenario panes. Its hazard read is
**one column and one filter on the estate table**, and if it ever grows a page it has become one of those
products.

**A published state land and asset inventory, in local government.** It is a **publishing duty over public
holdings**; its act is *inform*, and it never asks whether to give a floor back. **The public estate
inventory stays there.** This application **generates its demonstration estate specifically so that it does
not bind a public register and become that solution.** It publishes nothing as a duty, maintains no register
of record, and takes no view on what a public body should disclose.

**A published parcel and tenure viewer, and a zoning and land-use atlas, in local government.** They own the
**normalised parcel register** and the **land-use classification product**. **Barred here:** this
application binds a parcel frame as **context under the map**, never as a register it maintains or
normalises, and it renders no zoning classification. Its use of the published ownership classification is a
**tenure attribute on its own generated estate**, not a classification product over anybody's parcels.

**A published information map, in local government.** It owns **the recourse ladder** — rungs ordered by the
reader's own available action, each with a live count, a clock, a reachability bar and the governing statute
printed beside the rule that assigned each item, including an empty rung that renders its own cause as
content. **Barred here:** this application orders nothing by the reader's available action, and **never
prints a statute beside an item as a device.** It names the standards and the statute in its scope note and
its boundary text, which is a different thing.

**A catchment and market-share analyser, in marketing.** It owns **the denominator bench** — a live share
fraction as the navigation, with the competing register definitions as chips above it and the spread of
every other defensible reading as a band beneath, where clicking a tick on the band makes the whole
application adopt that definition. **Barred here:** this application states no share fraction, compares no
definitions, draws no catchment, and its benchmark line against a published lease inventory is a **single
labelled reference line with its citation** — never a bench of rival denominators, and never the navigation.

**An agriculture and land-use application, in environment.** It owns **the from-class × to-class land-use
transition matrix** — a grid of origin classes against destination classes over successive official survey
vintages, where clicking a cell narrows the map, the table and the balance to exactly those acres, with a
comparability ribbon greying the cycles where the classification scheme changed. **Barred here in any skin,
at any grain:** this application draws no transition matrix and uses no matrix grid as navigation. A tenure
change over time is a repaint of the estate, not a from-class-to-class grid.

**The built site-selection application, in this same category.** It is live, and **nine devices are reserved
to it. None may be reused here, in any skin, at any scale, on any page:** the **five-weight assumption rail
that renormalises to 100**, where moving one weight silently rebalances the others so the set always sums to
100 and the whole application re-reads from it; the **decomposed slate**, a ranked column of candidates
where each row's score bar is broken into its weighted criterion contributions read left to right inside the
bar; the **flip margin and its ROBUST / FRAGILE verdict**, the smallest single-weight change that would
reverse each adjacent pair, printed as a chip with a two-state verdict against a stated fragility threshold;
the **site dossier with its nine-bucket household-income distribution**; the **open · expand · close estate
page**, the same score run over the customer's existing sites with the three verbs as tabs, each carrying
its own saved map state; the **printable committee packet**, a modal document generated from live
application state; the **deep-linkable weight set**; the **incorporated-city versus unincorporated-county
jurisdiction read**; and **areal apportionment across partially covered tracts**.

**Concretely, this application must not:** lead with a rail of weights · rank assets by a weighted composite
score · print a sensitivity or flip margin between two ranks · generate a committee-style decision packet as
its centrepiece · **run a three-verb estate page** · or make a nine-bucket income histogram its demographic
device. An export is fine; **an export shaped as that packet is not.** The overlap is closest on the estate
page, and the boundary is exact: that page runs a **site score** over existing sites to decide *open, expand
or close*; this application runs a **tenure and event clock** over an estate to decide *hold, dispose,
re-let or renew*. **There is no score here at all**, and there are no verb tabs.

**Two siblings in this category were dropped, and their residue lands here under strict limits.** A
property-hazard solution was dropped, and **its hazard read survives here as a column and a filter, never a
page.** A facilities and space-utilisation solution was dropped on data, and its property-level residue —
*what we occupy, what it costs, what we can give back* — is already inside this application's purpose
sentence; **this application does not read the floor level.** Neither drop is an invitation to rebuild the
dropped product inside this one.

#### Two boundaries this study adds

**A landlord's lease roll is not this application's roll-off.** Leasing and asset-management platforms on
the landlord side monitor lease roll, vacancy exposure and renewal risk: the expiry schedule of **income
from tenants who occupy property the landlord does not**. This application reads the **occupier's own
obligation** — the cost and the floor area it can hand back. Same document, opposite sides. **This
application renders no vacancy exposure, no leasing pipeline, no deal, no tenant and no income.**

**The lease-accounting disclosure is not this application's output.** ASC 842 and IFRS 16 require a maturity
analysis of lease liabilities, and GASB 87 a schedule of future payments. This application's horizon has the
same shape and **must never be presented as, or exported as, that disclosure** — no journal entry, no
subledger, no footnote, no reconciliation to a balance sheet, and no claim of audit evidence. It is a
management read of the estate that the disclosure is silent about, and the boundary is printed on screen.


---

## 2. UI design spec

**Template: `time-player`.** The id is recorded for the register; **nothing below requires you to look it
up.** The skeleton, the boundaries and the sibling devices this design must avoid are written out here in
full, because a finished recipe must build from itself.

### 2.0 The one sentence, and the loop that answers it

> Across everything this organisation owns **and leases**, what reaches a lease or tenure event inside the
> planning horizon — and what is it worth to hold, give back or re-let?

**The signature loop, end to end.** Step the **horizon bar** → a time `definitionExpression` on the estate's
event-date field re-scopes the map to what reaches a lease or tenure event by that date → the estate
repaints by **tenure** (owned · leased · licensed) → the indicator row recomputes the **floor area and asset
count rolling off**, and the **optional-versus-contractual** split with them → pick an asset and its own
event series loads in the linked chart. Attribute filters — use class, region, tenure — **stack** with the
time filter rather than replacing it.

**The one device that makes the loop legible, and it is cheap.** The estate is drawn **twice from the same
data**: a muted, always-on layer carrying the **whole** estate, and a bright layer carrying only what the
horizon has selected. **The denominator never leaves the screen while the numerator repaints.** Every count
in the app therefore reads `N of 180` without any special pleading, and the motion the template exists for
is visible as a *proportion filling in*, not as points appearing out of nothing.

### 2.1 The inlined layout skeleton

The silhouette family is **web page and narrative** — the horizon bar is the protagonist and the reader is
being walked through a reading, not operating a console. Desktop, 1440 x 900:

```
+- HEADER --------------------------------------------------------------------------------+
| Portfolio & Asset Register     [clock: IFRS 16 v | RTC 61(c)]      [theme]     [share]   |
+- NOTICE (persistent; never in the status line) ------------------------------------------+
| ! The estate on this map is GENERATED. Coverage: Los Angeles County only - 57 of 58      |
|   California counties are NOT COVERED. Areas are ANSI/BOMA Z65.1-2024 rentable sq ft.    |
|   We assemble the evidence; the valuer signs it. A screen, never a determination.        |
+------------------------------------------+----------------------------------------------+
|                                          |  ROLLING OFF BY 2031-09-07          [cards]  |
|                                          |  +--------++---------++---------+            |
|                MAP                       |  | assets || rentable|| tenure  |            |
|          (full-bleed stage)              |  |   84   ||  1.94 M ||  3 of 3 |            |
|                                          |  | of 180 || sq ft   || classes |            |
|  > estate-all      muted, always on      |  +--------++---------++---------+            |
|    - THE DENOMINATOR                     |                                              |
|  > estate-horizon  bright, tenure hues   |  OURS TO DECIDE, OR A DATE ARRIVING          |
|    - what the horizon selected           |  ##########..........  43% optional          |
|  > la-parcels      context outline only  |                              [stacked-bar]   |
|  > fhsz-sra / fhsz-lra   bands, alpha 40 |                                              |
|  > ca-cities       jurisdiction outline  |  BENCHMARK - MEASURED, AND NOT OURS  [card]  |
|                                          |  A published federal estate rolls 48.8% of   |
|  [=] chrome cluster top-right            |  its leases and $2,555,651,648 of annual     |
|  legend bottom-left                      |  rent inside five years.  GSA, 2026-08.      |
|  lon/lat/zoom bottom-right               |                                              |
|                                          |  THIS ASSET'S EVENT SERIES        [chart]    |
|                                          |  (loads when an asset is selected)           |
+------------------------------------------+----------------------------------------------+
|  |<<   > play    |-------------o--------------------------|      2031-09-07             |
|  THE HORIZON BAR - dominant, full width, 96 px.  Clock: IFRS 16 lease term.              |
+------------------------------------------------------------------------------------------+
|  FILTERS  [use class v][region v][tenure v][hazard v]   chips: (x) Office  (x) Leased     |
+------------------------------------------------------------------------------------------+
|  TABLE - 84 of 180 assets reaching an event by 2031-09-07   (adopt / release on click)    |
|  asset - tenure - use class - region - rentable sq ft (BOMA) - event date - event type    |
+- STATUS (transient progress only) --------------------------------------------------------+
```

**Phone (`responsive.small`).** The right rail collapses **under** the map as a stack; the horizon bar keeps
full width and stays above the table because it is the protagonist; the filter row wraps as a `flow-row` of
chips. Every side-by-side row in the tree carries a `responsive.small` collapsing it to a column. The map
keeps a fixed 55 vh so the bar and the first indicator are both on the first screen.

**Where the signature is visible on open.** The app opens **at the five-year horizon, not at year zero**,
because at year zero the bright layer is empty and the argument is invisible. The map opens on the
Los Angeles basin extent where the generated estate is densest. This is the ship-checklist item that has
been failed before by an app whose every non-visual test was green.

### 2.2 The AppLayout sketch

```jsonc
{
  "version": "1",
  "theme": { /* the ThemeSpec of 2.4 */ },
  "splash": {
    "title": "Portfolio & Asset Register",
    "body": "The estate on this map is generated and labelled generated. The benchmark beside it is measured and cited. We assemble the evidence; the valuer signs it.",
    "dismissible": true, "once": true
  },
  "pages": [{
    "id": "estate", "type": "fixed",
    "header": { "kind": "row", "gap": 12, "children": [
      { "kind": "widget", "widget": { "id": "ttl", "type": "text",
          "props": { "content": "Portfolio & Asset Register", "as": "h3" } } },
      { "kind": "widget", "widget": { "id": "clock-note", "type": "text",
          "props": { "content": "Clock: IFRS 16 lease term (para. 18). The statutory reading is a column, not this bar.", "as": "p" } } },
      { "kind": "widget", "widget": { "id": "thm", "type": "theme-switch", "props": { "initial": "light" } } },
      { "kind": "widget", "widget": { "id": "shr", "type": "share", "props": { "title": "Share this reading" } } }
    ]},
    "root": { "kind": "column", "gap": 0, "children": [

      { "kind": "widget", "widget": { "id": "notice", "type": "text", "props": {
          "content": "GENERATED ESTATE - every asset, tenure, area and event date on this map is generated and is not a real property. Coverage: Los Angeles County; 57 of 58 California counties NOT COVERED. Areas are ANSI/BOMA Z65.1-2024 rentable square feet. No owner name and no natural person's address appears anywhere in this app. A screen, never a determination. We assemble the evidence; the valuer signs it.",
          "as": "p" } } },

      { "kind": "splitter", "orientation": "h", "sizes": [66, 34], "minSizes": [40, 22],
        "responsive": { "small": { "orientation": "v", "sizes": [55, 45] } },
        "children": [

          { "kind": "section", "mode": "fixed", "style": { "height": "100%" }, "children": [
            { "kind": "widget", "widget": { "id": "map", "type": "map", "props": {
                "config": { "$ref": "layers.json" },
                "mapControls": { "scale": true } } } }
          ]},

          { "kind": "panel", "dock": "right", "title": "The reading",
            "width": 420, "minWidth": 300, "maxWidth": 640, "children": [

            { "kind": "row", "gap": 8, "responsive": { "small": { "kind": "column" } }, "children": [
              { "kind": "widget", "widget": { "id": "kpi-assets", "type": "kpi",
                  "props": { "label": "Assets reaching an event", "unit": "of 180",
                             "stat": { "field": "asset_id", "op": "count" } },
                  "dataSource": { "layerId": "estate-horizon" } } },
              { "kind": "widget", "widget": { "id": "kpi-area", "type": "kpi",
                  "props": { "label": "Rentable area rolling off", "unit": "sq ft (BOMA Z65.1-2024)",
                             "stat": { "field": "rentable_sf", "op": "sum" } },
                  "dataSource": { "layerId": "estate-horizon" } } },
              { "kind": "widget", "widget": { "id": "kpi-tenure", "type": "kpi",
                  "props": { "label": "Tenure classes present", "unit": "of 3",
                             "stat": { "field": "tenure", "op": "count" } },
                  "dataSource": { "layerId": "estate-horizon" } } }
            ]},

            { "kind": "widget", "widget": { "id": "split-bar", "type": "stacked-bar",
                "props": { "title": "Ours to decide, or a date arriving",
                           "horizontal": true, "thickness": 26,
                           "series": [
                             { "label": "Optional - a break or a renewal we hold", "value": 0, "color": "var(--strata-warning)" },
                             { "label": "Contractual - a hard expiry",             "value": 0, "color": "var(--strata-danger)" } ] },
                "dataSource": { "layerId": "estate-horizon" } } },

            { "kind": "card", "children": [
              { "kind": "widget", "widget": { "id": "bench", "type": "text", "props": {
                  "content": "BENCHMARK - MEASURED, AND NOT OURS. A published federal owned-and-leased estate of 7,368 leases carries $5,838,396,051 of annual rent over 171,500,762 rentable sq ft. 3,593 of those leases (48.8%), 75,240,351 sq ft and $2,555,651,648 of annual rent reach expiry within five years, split 43.4% optional / 56.6% contractual. Source: GSA Current Lease Inventory, August 2026. This is a benchmark line. It is not our estate, and our estate's own rent is not published here.",
                  "as": "p" } } }
            ]},

            { "kind": "widget", "widget": { "id": "series", "type": "chart",
                "props": { "charts": [ { "id": "asset-events", "kind": "bar",
                             "title": "This asset's event series",
                             "layerId": "estate-all", "field": "event_year", "operation": "count" } ] },
                "dataSource": { "layerId": "estate-all" } } },

            { "kind": "widget", "widget": { "id": "info", "type": "feature-info",
                "props": { "title": "Asset", "emptyText": "Select an asset on the map or in the table." } } }
          ]}
      ]},

      { "kind": "section", "mode": "flow", "style": { "height": "96px" }, "children": [
        { "kind": "widget", "widget": { "id": "horizon", "type": "horizon-bar", "props": {
            "layers": [ { "id": "estate-horizon", "timeField": "event_epoch_ms" } ],
            "min": 1757203200000, "max": 2072736000000,
            "mode": "instant", "step": 2629800000, "playIntervalMs": 700,
            "initial": 1946736000000,
            "clocks": [ { "id": "ifrs16", "label": "IFRS 16 lease term",        "field": "event_epoch_ms" },
                        { "id": "rtc61c", "label": "RTC 61(c) statutory term",  "field": "statutory_epoch_ms" } ],
            "label": "Horizon" } } }
      ]},

      { "kind": "flow-row", "gap": 8, "children": [
        { "kind": "widget", "widget": { "id": "flt", "type": "filter", "props": {
            "layerId": "estate-horizon",
            "fields": [ { "name": "use_class",   "label": "Use class", "type": "string" },
                        { "name": "region",      "label": "Region",    "type": "string" },
                        { "name": "tenure",      "label": "Tenure",    "type": "string" },
                        { "name": "hazard_band", "label": "Wildfire hazard band", "type": "string" } ] } } }
      ]},

      { "kind": "widget", "widget": { "id": "tbl", "type": "table",
          "props": { "oidField": "asset_id", "viewportHeight": 260,
            "columns": ["asset_id","tenure","use_class","region","rentable_sf","event_date",
                        "event_type","optionality","hazard_band","generated"],
            "fieldAliases": {
              "rentable_sf": "Rentable sq ft (BOMA Z65.1-2024)",
              "event_date":  "Event date (IFRS 16 clock)",
              "optionality": "Optional or contractual",
              "hazard_band": "Wildfire hazard band (CAL FIRE)",
              "generated":   "Generated" } },
          "dataSource": { "layerId": "estate-horizon" } } },

      { "kind": "widget", "widget": { "id": "acts", "type": "data-actions",
          "props": { "hideWhenEmpty": true } } },
      { "kind": "widget", "widget": { "id": "status", "type": "status-bar",
          "props": { "crs": "EPSG:4326", "precision": 5 } } }
    ]}
  }],
  "connections": [ /* the table of 2.6 */ ]
}
```

### 2.3 The boundaries, restated as rules this design obeys

*These are hard constraints on the build, not aspirations. Each one names what it forbids here.*

1. **We assemble the evidence; the valuer signs it.** No opinion of value on any individual asset. No
   automated valuation model presented as a value. No "estimated market value" field a reader could quote,
   and no yield, residual or rent per square foot inferred for a specific asset. The value column, where it
   exists at all, is **book, insured or customer-supplied** and says which on every screen and in every
   export. Conformance to the RICS Red Book and to International Valuation Standards is the valuer's, not
   the software's. **On screen, permanently, and in every export header.**
2. **Never owner identity.** No owner name and no natural person's address in any layer, popup, table or
   export. Every bound layer passes an **explicit allow-list**. **This recipe names the field it dropped:
   `Lessor name`** on the GSA Current Lease Inventory, which carries natural persons — `ALBERT M PERLSTEIN`,
   `AMES, JEFFERY L`, `ALICE L WILLIAMS GST EXEMPT TR FBO NORA A WILLIAMS` — beside a street address, a city
   and a latitude/longitude on the same row. It is dropped at the point of ingest, and 364 of the 5,738
   distinct lessor strings carry no corporate or governmental token at all (§4 T11).
3. **Licensed data is named and excluded.** CoStar, LightBox, Regrid, ATTOM, Reonomy, Placer.ai,
   SafeGraph/Advan and Foursquare are named as the incumbent and as an **optional customer-supplied upload**.
   None is shipped, mirrored, or used to derive a shipped figure. **Answering an anonymous HTTP request is
   not a licence.** The statewide LightBox-derived parcel product is named here and is not bound.
4. **No footfall, no leakage or surplus, no sales forecast.** The only open California visit data is the
   19 April – 9 May 2020 lockdown window and is quarantined behind a badge and used for nothing. California
   taxable sales are reported by the permit holder's city, not the store's location. **This application
   observes no foot traffic, computes no leakage or surplus, and forecasts no sales.** Nothing in its purpose
   sentence needs any of them.
5. **The parcel frame is named, not assumed.** There is **no queryable statewide California parcel service**
   — the state layer carries one attribute, caps at 100 rows and refuses `query` outright. This app binds
   **Los Angeles County only, 2,432,918 parcels as counted on 2026-09-07**, and renders the other 57 counties
   as **NOT COVERED**, never as empty ground. The parcel frame is **context under the map and is never joined
   to the estate**. Where a jurisdiction read substitutes for a parcel read, the app says what that costs: a
   city polygon tells you which council area an asset sits in and nothing about the lot it occupies.
6. **A ring is a labelled straight-line buffer; a drive-time claim names its engine.** This application draws
   **no ring and makes no travel claim at all** — an estate's event clock has no catchment — so the rule binds
   as a prohibition rather than a label. If a deployment ever adds one, it is a self-hosted OSRM or Valhalla
   named in the recipe, inside the customer's perimeter, and every travel number says "car assumed".
   Catchment figures, if they ever appear, are **areally apportioned**: counting whole tracts overstated
   demand by 35 % in the one case measured in this programme.
7. **A screen, never a determination.** Not a title search. Not an entitlement or zoning determination. Not a
   change-in-ownership determination under the Revenue and Taxation Code. Not a tax assessment of record. Not
   a Phase I. Not legal advice. Not the ASC 842, IFRS 16 or GASB 87 disclosure, and not audit evidence — no
   journal entry, no subledger, no footnote, no reconciliation to a balance sheet. **On screen and in every
   export.**
8. **Analytics only — no per-feature write path.** The app never writes to any backend, so it runs
   identically on Strata Serve and on ArcGIS. There is no queue, no triage surface, no status change and no
   propose-only tray.
9. **On-prem behind the perimeter.** No keyed provider and no external call the app cannot make from inside
   an owner's or developer's network. The two published aggregates are **bulk downloads** baked at build
   time, which is strictly better than a live service for a commercially sensitive estate. The three bound
   services are keyless, anonymous and CORS-reachable.
10. **Never silently truncate.** `+N more`, `capped, not complete`, `1 of 58 counties covered`,
    `showing 1,000 of 2,432,918 parcels in view`. Every filtered count keeps its denominator.
11. **A synthetic lane is seeded, derived from published aggregates and never from geometry, filtered so it
    cannot attach to the wrong feature, and labelled generated on screen and in every export** — and never
    mixed into a figure that is measured. §5.2 states how all four conditions are met and §2.5 states how the
    labelling is enforced.
12. **English only, LTR.** One language. No language switcher, no Arabic locale, no right-to-left mirroring,
    no bilingual field aliases and no bilingual popup, legend, indicator, chip, export or PDF strings. Every
    label in this app is English. The capability sweep carries the row so this reads as a decision.

### 2.4 The sibling devices this design must avoid

*Written out as prose, because a builder cannot be sent to another file to find out what is barred. Each
paragraph names a neighbouring product, the device it owns, and what that forbids here.*

**A built site-selection application in this same category, and nine devices are reserved to it. None may be
reused, in any skin, at any scale, on any page.** (1) A **five-weight assumption rail that renormalises to
100**, where moving one weight silently rebalances the others so the set always sums to 100 and the whole
application re-reads from it. (2) The **decomposed slate** — a ranked column of candidates where each row's
score bar is broken into its weighted criterion contributions, read left to right inside the bar. (3) The
**flip margin and its ROBUST / FRAGILE verdict** — between each adjacent pair of ranks, the smallest
single-weight change that would reverse that pair, printed as a chip with a two-state verdict against a
stated fragility threshold. (4) The **site dossier with its nine-bucket household-income distribution**, its
competitor table by industry code and its per-source vintage list. (5) The **open / expand / close estate
page** — the same score run over the customer's existing sites, with the three verbs as tabs, each carrying
its own saved map state. (6) The **printable committee packet** — a modal, dark-on-white document generated
from live application state. (7) **Deep-linkable weights** — a weight set, a category and a trade-area band
travelling in the URL so a generated packet is reproducible from its link. (8) The **incorporated-city versus
unincorporated-county jurisdiction read**, resolving a point to a named city or, failing that, to
*"unincorporated — county jurisdiction"*. (9) **Areal apportionment across partially covered tracts.**
**Concretely, this application must not:** lead with a rail of weights · rank assets by a weighted composite
score · print a sensitivity or flip margin between two ranks · generate a committee-style decision packet as
its centrepiece · run a three-verb estate page · or make a nine-bucket income histogram its demographic
device. **An export is fine; an export shaped as that packet is not.** The overlap is closest on the estate
page, and the boundary is exact: that page runs a **site score** over existing sites to decide *open, expand
or close*; this application runs a **tenure and event clock** over an estate to decide *hold, dispose, re-let
or renew*. **There is no score here at all, and there are no verb tabs.** Note in particular that device (8)
is why this application's `region` is an **authored attribute of the generated estate**, never a point-in-
polygon resolution against the city layer: the city polygons are drawn as context and are never used to
resolve an asset to a jurisdiction.

**A built collateral portfolio map, in financial services.** It renders a portfolio of properties brushed
against hazard, for a lender. It owns **a rail of brushable distribution charts as the primary navigation**
and **an exposure indicator as its headline figure**. **Barred here:** this application does not lead with a
brushable chart rail, and its headline figure is never an exposure. Its one chart is **linked to a selected
asset**, loads only when an asset is picked, and is not the navigation. The navigation is the horizon bar.

**A built concentration and exposure analyser, in financial services.** It ranks buckets by how far they
have consumed a board-approved limit, pins breaches to the top, and keeps the denominator on screen at all
times. It owns **rank numerals against a limit** and **the limit-utilisation ledger**. **Barred here:**
nothing in this application is ranked by utilisation of a limit, no numeral column ranks assets against a
threshold, and there is no ledger of breaches. **An estate has no limit to breach.** This application does
keep a denominator on screen — but as `N of 180`, an honesty surface every app in the house carries, not as
a utilisation fraction against an approved line.

**A built cash-service routing application, in financial services.** It owns **a replenishment calendar**, a
**cash curve over time**, and a **proposed-versus-committed cost card**. **This is the sharpest visual risk
in the whole design**, because a time-driven application carrying a calendar and a cost card reads as a
service schedule. **Barred here in full:** there is no calendar grid, no proposed-versus-committed
comparison and no cost card. This application's time control drives a **tenure and event-date re-scope of an
estate**, not a route or a service window, and its bottom bar carries a single date, not a week.

**Built peril and exposure applications, in financial services.** Between them they own the **per-address
peril sheet** — one pin, one address, a grid of synchronised single-peril panes each carrying its own class,
its own vintage and its own dashed line to the nearest differing boundary, deliberately never averaged into
one grade — and the **per-asset exposure score**, every asset scored on each peril's own published severity
rungs, with a stepper that re-scores the portfolio in place, a band-change counter naming the movers and a
per-asset decomposition — and the **scenario-pathway comparison**, two synced panes stepping a horizon with a
divergence readout. **Barred here in full:** this application computes no peril score, prints no
return-period stepper, assembles no per-address hazard sheet, and runs no scenario panes. **Its hazard read
is one column and one filter on the estate table.** If it ever grows a page, it has become one of those
products. Note the near-miss and hold the line: this application also steps a horizon, but it steps **one**
bar over **one** map, and what it steps is a lease clock, not a climate pathway.

**A published state land and asset inventory, in local government.** It is a **publishing duty over public
holdings**; its act is *inform*, and it never asks whether to give a floor back. **The public estate
inventory stays there.** This application **generates its demonstration estate specifically so that it does
not bind a public register and become that solution** — and this is why the real, open, measured federal
owned-and-leased inventory that §4 resolved is used as a **benchmark distribution and never as the estate**.
Binding it as the protagonist would make this a publishing duty over public holdings with a different buyer.

**A published parcel and tenure viewer, and a zoning and land-use atlas, in local government.** They own the
**normalised parcel register** and the **land-use classification product**. **Barred here:** this application
binds a parcel frame as **context under the map**, never as a register it maintains or normalises, and it
renders no zoning classification. Its use of the published ownership classification is a **tenure attribute
on its own generated estate**, not a classification product over anybody's parcels.

**A published information map, in local government.** It owns **the recourse ladder** — rungs ordered by the
reader's own available action, each with a live count, a clock, a reachability bar and the governing statute
printed beside the rule that assigned each item, including an empty rung that renders its own cause as
content. **Barred here:** this application orders nothing by the reader's available action, and **never
prints a statute beside an item as a device.** It names the accounting standards, the measurement standard
and the California statute in its scope note, its clock label and its boundary text — which is a different
thing from a per-item statutory citation used as navigation.

**A catchment and market-share analyser, in marketing.** It owns **the denominator bench** — a live share
fraction as the navigation, with the competing register definitions as chips above it and the spread of
every other defensible reading as a band beneath, where clicking a tick on the band makes the whole
application adopt that definition. **Barred here:** this application states no share fraction, compares no
definitions, and draws no catchment. **Its benchmark against a published lease inventory is a single labelled
reference line with its citation** — never a bench of rival denominators, and never the navigation.

**An agriculture and land-use application, in environment.** It owns **the from-class by to-class land-use
transition matrix** — a grid of origin classes against destination classes over successive official survey
vintages, where clicking a cell narrows the map, the table and the balance to exactly those acres, with a
comparability ribbon greying the cycles where the classification scheme changed. **Barred here in any skin,
at any grain:** this application draws no transition matrix and uses no matrix grid as navigation. A tenure
change over time here is a **repaint of the estate**, not a from-class-to-class grid.

**Two boundaries this design adds.** A landlord's **lease roll** is the expiry schedule of income from
tenants who occupy property the landlord does not; this application reads the **occupier's own obligation** —
the cost and the floor area it can hand back. Same document, opposite sides, and this application renders no
vacancy exposure, no leasing pipeline, no deal, no tenant and no income. And the lease-accounting
**disclosure** has the same shape as this horizon and is not this application's output: no journal entry, no
subledger, no footnote, no reconciliation, no claim of audit evidence.

**Two siblings in this category were dropped and their residue lands here under strict limits.** A
property-hazard solution was dropped; **its hazard read survives here as a column and a filter, never a
page.** A facilities and space-utilisation solution was dropped on data; its property-level residue is
already inside this application's purpose sentence, and **this application does not read the floor level** —
no floor plan, no desk, no occupancy sensor, no badge data, no room booking and no cost per square metre of
workspace. Neither drop is an invitation to rebuild the dropped product inside this one.

### 2.5 ThemeSpec, with its measured contrast

**Mode: light, deliberately.** The audience reads this rather than operates it, and the family is web page
and narrative — the house guideline puts light on public, civic and editorial surfaces. It is also the
distinctness lever: the one neighbouring application in this category that ships a dark wall surface also
carries a time dimension, so a second dark surface would put two apps that already share a dimension side by
side on adjacent catalogue cards.
The ground is a **warm off-white**, not the standard cool grey, and the accent is a **deep teal-green** — a
register colour, not the blue every dashboard reaches for.

**The visual character, in two sentences.** A quiet, paper-coloured reading surface with one dominant
horizontal instrument across the bottom, where nearly all the colour on the page belongs to the three tenure
classes and everything else recedes to ink and rule. When the bar moves, the only thing that changes
brightness is the estate — which is exactly what the reader should be watching.

```jsonc
"theme": {
  "mode": "light",
  "colors": {
    "primary":   "#0B5F55",
    "secondary": "#535C58",
    "success":   "#006B4F",
    "info":      "#005F92",
    "warning":   "#7A5A00",
    "danger":    "#96201F",
    "light":     "#FBFAF7",
    "dark":      "#171A19"
  },
  "fonts": { "scale": "default" },
  "variables": {
    "--strata-radius-md": "6px",
    "--strata-elevation-1": "0 1px 2px rgba(23,26,25,.08)",
    "--strata-motion-base": "180ms",
    "--strata-mono": "ui-monospace, SFMono-Regular, Menlo, monospace"
  },
  "basemap": { "follow": true, "light": "osm", "dark": "osm-dark" }
}
```

**Data colours are identical in both themes** and are Okabe-Ito derived, so the three tenure classes stay
distinguishable under every common form of colour vision deficiency. Because one hue must serve as both a
**marker fill on a basemap** and as **legend and chip text on a panel**, each is **two tokens**: the fill
carries alpha over the map, the ink is the measured text value.

| Role | Light ink | Dark ink | Map fill | Where it appears |
|---|---|---|---|---|
| Tenure — **owned** (published ownership code 1000, private, no constraints) | `#005F92` | `#4FA8DC` | ink at 85 % alpha | marker fill, legend, chip, table cell |
| Tenure — **leased** (code 3000, limited restrictions, lease and tenancy arrangements) | `#A34500` | `#E8853F` | ink at 85 % alpha | as above |
| Tenure — **licensed** (code 4000, public restrictions) | `#006B4F` | `#38B98D` | ink at 85 % alpha | as above |
| **Optional** roll-off — a break or a renewal the occupier holds | `#7A5A00` | `#D9AE3C` | — | stacked bar, table cell |
| **Contractual** roll-off — a hard expiry | `#96201F` | `#E8706E` | — | stacked bar, table cell |
| **Generated** badge | `#5B4A86` | `#A992E0` | — | notice bar, badge, every export header |

**Contrast, measured rather than eyeballed.** WCAG 2.1 relative-luminance ratio, computed against the app
background and the panel background in each mode. **Every informational state clears 4.5:1 in both modes.**

| Token | Light: vs `#FBFAF7` bg / `#FFFFFF` panel | Dark: vs `#14171A` bg / `#1C2024` panel |
|---|---|---|
| foreground | **16.79** / **17.53** (`#171A19`) | **15.58** / **14.19** (`#EDEFEE`) |
| muted / secondary | **6.62** / **6.91** (`#535C58`) | **7.08** / **6.45** (`#9AA5A0`) |
| primary accent | **7.23** / **7.55** (`#0B5F55`) | **8.53** / **7.77** (`#4FC5B2`) |
| tenure — owned | **6.59** / **6.88** | **6.83** / **6.22** |
| tenure — leased | **5.90** / **6.16** | **6.73** / **6.13** |
| tenure — licensed | **6.26** / **6.53** | **7.28** / **6.63** |
| optional (warning) | **6.12** / **6.38** | **8.63** / **7.86** |
| contractual (danger) | **7.97** / **8.32** | **5.97** / **5.44** |
| generated badge | **7.27** / **7.59** | **6.75** / **6.15** |

**The lowest informational ratio in the app is 5.44:1**, on the contractual token against the dark panel.
The **border** tokens (`#DCD8CF` light, `#2E3438` dark) sit at 1.36 and 1.43 and are **deliberately
non-informational** — they are structural rules only, and nothing is encoded by a border alone. Anywhere a
border would have to carry meaning, the design uses a filled chip instead.

**The map follows the theme with no wiring.** The authored basemap in `layers.json` wins on mount; the swap
fires on a *change* of mode; the `theme-switch`'s `initial` is set to `"light"` to match `theme.mode` so the
two agree at load; the pair is pinned explicitly — OpenStreetMap (`osm`) in light, OpenStreetMap Dark
(`osm-dark`) in dark, both from the one keyless basemap catalog of `@strata/map-controls` — so the reader
always lands on keyless OpenStreetMap ground. The estate is drawn as saturated tenure markers, not faint
shading, so the standard pair stands; the faint-shading pair (`vt-gray` / `vt-gray-dark`) is not used. Polygon overlays — the two wildfire hazard bands — carry a fill alpha of **40/255** so
that overlapping bands and the estate above them both stay readable.

**How the generated label is enforced, rather than merely intended.** It appears in five places and each is
a test assertion in §6: the splash, the persistent notice bar, a `generated` column on every table row, the
popup of every asset, and the first line of every export header. **A build in which any one of the five is
absent fails the gate.**

### 2.6 Connections

The floor is three. **This design ships eleven**, and every widget on the page participates.

| # | from | trigger | to | action | options | The user-visible behaviour |
|---|---|---|---|---|---|---|
| 1 | `horizon` | `filterChange` | `map` | `filter` | `{ layerId: "estate-horizon" }` | **The signature loop.** Dragging or playing the horizon bar writes a time `definitionExpression` on `estate-horizon`; the bright estate repaints in place while the muted whole estate underneath does not move. |
| 2 | `horizon` | `filterChange` | `tbl` | `filter` | `{ layerId: "estate-horizon" }` | The table re-titles itself and re-scopes to the same population — `84 of 180 assets reaching an event by 2031-09-07`. |
| 3 | `horizon` | `filterChange` | — | `setUrlParam` | `{ param: "horizon" }` | The horizon date travels in the URL, so a reading is reproducible from its link. |
| 4 | `flt` | `filterChange` | `map` | `filter` | `{ layerId: "estate-horizon" }` | Use class, region, tenure and hazard band **stack on top of** the time filter rather than replacing it, and each becomes a removable chip. |
| 5 | `flt` | `filterChange` | `tbl` | `filter` | `{ layerId: "estate-horizon" }` | The table follows the stacked filter and keeps its denominator. |
| 6 | `tbl` | `rowSelect` | `map` | `zoomTo` | `{ layerId: "estate-horizon" }` | Click a row and the map flies **to that asset** and opens its popup. Click it again and the empty `oids` releases: the selection clears and the popup closes. |
| 7 | `tbl` | `rowSelect` | `map` | `flash` | `{ layerId: "estate-horizon" }` | The adopted asset flashes on arrival, so the eye finds it without hunting. |
| 8 | `map` | `featureSelect` | `series` | `filter` | `{ layerId: "estate-all" }` | **The second half of the signature loop.** Picking an asset on the map loads **that asset's own event series** into the linked chart — the lease start, any break date, any renewal option and the expiry. |
| 9 | `map` | `featureSelect` | `info` | `viewInTable` | — | The asset's own record opens in the detail panel with every field labelled and its measurement standard named. |
| 10 | `legend` | `categorySelect` | `map` | `filter` | `{ layerId: "estate-horizon" }` | The legend **filters rather than fades** — clicking a tenure class hides it as a real `definitionExpression`, shift-click isolates one, `Esc` clears — and every row keeps `n of N`. |
| 11 | `map` | `extentChange` | `kpi-assets` | `showStatistics` | — | Panning or zooming recomputes the indicator row against what is actually in view, and the caption says so. |

**Bidirectionality, where the design is master-detail.** Connections 6–7 and 8–9 form the pair: a table row
adopts and releases an asset on the map, and a map click loads that asset into the chart and the detail
panel. Exactly one asset is selected at a time. Nothing is ever left highlighted on the map with nothing
selected in the table.

**Keyboard.** `L` layers · `B` basemap · `G` legend · `F` fit · **left and right arrows step the horizon
bar**, which is the signature dimension · `space` toggles play · `Esc` unwinds one thing at a time: an
open asset popup first, then an open Layers / Basemap drawer, then the app's own steps — clearing the
attribute filter first and only then the horizon. A focused panel grip — the reading rail's, or the
Layers / Basemap drawer's — takes arrows to resize, with `Shift` for a bigger step. One layer per press
(map-controls 1.0.3). The asset popup stacks **above** an open drawer (popup 42 > drawer 40; cluster + grip
43) and is themed by the library in both modes; the splash, a modal, sits at 50.

### 2.7 Capability sweep

*Every major capability of the platform, and either where this design uses it or the one-line reason it is
deliberately not used. "Didn't think of it" is not a reason.*

| Capability | Used here? |
|---|---|
| `map` widget / `<StrataMap>` | **Yes** — the stage, carrying five operational layers. |
| `kpi` with live `stat` + `dataSource` | **Yes** — three indicators recomputing off the filtered source with no wiring. |
| `stacked-bar` | **Yes** — the optional-versus-contractual split, the design's second-newest number. |
| `chart` (`ChartPanel`) | **Yes** — one chart, the selected asset's own event series. Deliberately **not** a rail: a brushable chart rail is the neighbouring collateral map's navigation. |
| `table` (`AttributeTablePanel`) with adopt/release | **Yes** — the estate scoped to the current horizon, adopting and releasing on click. |
| `filter` (`FilterPanel`) | **Yes** — use class, region, tenure, hazard band, stacking with the time filter. |
| `date-filter` (`DateFilter`) | **Named fallback only** (§2.8). It is a calendar picker with no play, no step and no clock selector, so it stands in for the horizon bar rather than being it. |
| `feature-info` | **Yes** — the selected asset's record, every field labelled with its standard. |
| `legend`, interactive by default | **Yes** — filters rather than fades, isolates on shift-click, keeps `n of N`. |
| `layer-panel` / `basemap` panels | **Via the map's own chrome cluster** — the standard `@strata/map-controls` cluster (zoom in · zoom out · home | layers · basemap · legend · full screen); layers and basemap belong on the map, not in a page header. No separate docked panels. The Layers / Basemap drawer is **resizable** — the library's edge grip, opening at its default width and clamped 260–520 px; nothing sets `resizable:false`. |
| `status-bar` | **Yes** — coordinates, zoom and CRS bottom-right. Transient progress only; every lasting caveat is in the notice bar. |
| `data-actions` (`DataActionMenu`) | **Yes** — quick actions on the current selection, hidden when empty. |
| `share` (`SharePanel`) | **Yes** — with connection 3, the horizon date round-trips through a link. |
| `theme-switch` | **Yes** — `initial: "light"` matching `theme.mode`, so the basemap pair follows the theme with no wiring. |
| `lang-switch` / `I18nProvider` / RTL | **i18n / bilingual — deliberately not used: English-only product decision.** One language, LTR throughout, no locale table, no bilingual field aliases, popup labels, legend labels, indicator captions, chips, export headers or PDF strings. Every audience this product was researched against — the accounting standards, the asset-management standard, the classification standard, the measurement standard, the California statute and every vendor page read — is English. |
| `splitter` node | **Yes** — map against the reading rail, both sides content, neither subordinate. |
| `panel` node, resizable | **Yes** — the reading rail opens at 420 px, floors at 300 px where its indicator captions are still readable, ceilings at 640 px. Nothing in this app sets `resizable:false`. |
| `window` node | **Not used** — nothing here is a tool summoned on demand, and a modal document generated from live state is the built sibling's committee packet. |
| `views` node + `mapState` | **Not used** — a tab bar or a slide stepper would compete with the horizon bar for the same "change the reading" gesture, and the app has one reading. |
| `accordion`, `grid`, `card`, `flow-row` | **`card` and `flow-row` yes** (the benchmark card, the filter chip row). `accordion` and `grid` not used: the rail is short enough to read whole, and there is no gallery. |
| `swipe` | **Not used** — a draggable divider between two surfaces is the neighbouring valuation application's device. |
| `bookmarks` | **Not used** — a saved viewpoint answers "where", and this app's reading is "when". The horizon in the URL is the shareable state. |
| `draw` / `measure` / `near-me` | **Not used** — the estate is given, not drawn or searched, and there is no catchment. A sketch-and-accumulating-tray loop belongs to the neighbouring land-screening application in this category. |
| `search` plugin (Nominatim) | **Not used** — an address box invites the reader to type a real address into an app whose estate is generated, which is the worst possible confusion. |
| `directions` / routing plugin / isochrones | **Not used** — no travel claim of any kind, and both community routing endpoints are external, which disqualifies them behind a customer perimeter. |
| Time slider plugin / `TimeSlider` control | **Yes, and it is the protagonist** — wrapped as the `horizon-bar` widget (§2.8), driving a time `definitionExpression` in `instant` mode. |
| `processing` package (buffer / hexbin / hotspot / overlay / weighted-overlay) | **Not used.** Weighted overlay in particular is barred: a weight rail driving a composite score is the built sibling's device, and there is no score here. Buffer and hotspot answer catchment questions this app does not ask. |
| `analysis` / `query` widgets | **Not used** — the reader composes no analysis; the app has one reading and the filter panel already publishes it. |
| DataSource linking (`layerId` / `sourceId` / `fromWidget`) | **Yes** — the three indicators, the split bar, the table and the detail panel all bind `estate-horizon` and link with no per-widget wiring. |
| `FileDataSource` (CSV/GeoJSON upload) | **Named as the customer path, not shipped wired.** This is how a firm pushes **its own** estate in, which is the coexistence story; it is documented in the README and left unwired so no demonstration file can be mistaken for a bound source. |
| `RestDataSource` / `StreamDataSource` | **Not used** — an estate register is not real-time, and a polling source behind a customer perimeter would be an external call. |
| `arcade` / `valueExpression` | **Not used** — every field the renderer and the popup need exists on the layer, and an expression that computes a value on the fly is exactly where an unlabelled derived number sneaks in. |
| `export` / `print` widget | **Yes** — CSV and GeoJSON from the table, PNG/PDF from the print tool, **each carrying the generated label and the boundary text in its header**. Deliberately **not** shaped as a committee packet. |
| Atlas / feature report | **Not used** — a per-asset report page over a generated estate is a document that looks like evidence and is not. |
| Structured theme (roles, type scale, motion, states) | **Yes** — §2.5, one primary hex deriving hover, active and contrast per role, with the scoped state stylesheet. |
| Theme-following basemap | **Yes** — pinned pair, `follow: true`, `theme-switch` `initial` matching `theme.mode`. |
| App shell — `header` / `footer` / `splash` | **`header` and `splash` yes.** No `footer`: the horizon bar and the table already occupy the bottom, and a footer would push the protagonist off the first screen. |
| Animation (`animate`, `animateOptions`, `stagger`) | **Minimal and deliberate** — a short `fade` on the reading rail's cards. **The map's own container is never animated**, and the horizon bar's play is the only motion that matters. |
| `views.autoPlay` | **Not used** — the horizon bar already plays; a second self-running motion would compete with it. |
| Edit / `updateRecord` / reporter forms | **Not used, and barred** — analytics only, no write path, so the app runs identically on either backend. |
| Attachments | **Not used** — a generated asset has no documents, and a real lease's documents are the customer's. |
| `placeholder` | **Not used in the shipped build.** The one shipped gap is covered by a working fallback rather than a stub (§2.8). |

### 2.8 New widget — `horizon-bar` (freestyle charter 10.3), with its fallback

**Why the registry cannot express it.** The signature loop needs a **dominant, full-width, play-and-step
time instrument with a selectable clock**. The registry's `date-filter` is a calendar date or range picker:
it emits `filterChange` and drives a bound source correctly, but it has **no play, no step, no window handles
and no clock selector**, and it is chrome-sized rather than the page's protagonist. Two components that do
exactly what is needed already **ship in `@strata/core-map`** — the `TimeSlider` control (range slider,
play/pause, `instant` and `window` modes, builds the time predicate and calls back per layer) and the
`TimeSeries` inline-SVG chart — but neither is registered as an `AppLayout` widget type. So this is a
**registration and wiring gap, not a missing capability**, and it is closed app-locally.

**New widget block.**

- **Registry key** — `horizon-bar`.
- **Purpose** — one dominant temporal instrument that re-scopes the estate to what reaches a lease or tenure
  event by a chosen date, under a **named clock**.
- **Delivery path** — app-local. A thin wrapper over the shipped `TimeSlider`, registered with
  `mergeRegistry` / `<StrataApp registry={{ "horizon-bar": HorizonBar }}>`. **No core change.** Promote into
  `@strata/core-map` only if a second recipe reuses it.
- **Props** — `layers: { id, timeField }[]` · `min`, `max`, `step`, `initial` (epoch-millis) ·
  `mode: "instant" | "window"` · `playIntervalMs` · `windowSize` · `label` ·
  `clocks: { id, label, field }[]` — the one addition over `TimeSlider`, a selector that swaps **which
  date field the predicate is written against**, because IFRS 16 and the California statute define a lease
  term differently and a single unlabelled date is wrong for one of the two purposes.
- **Emitted triggers** — `filterChange` only, with payload `{ layerId, where }`, exactly as `date-filter`
  emits it. Nothing else, so every cross-widget behaviour stays declarative in `connections`.
- **Honoured actions** — `filter` (set the predicate from outside) and `message`. It drives the map
  **through the store**, never by ad-hoc map calls.
- **`dataSource` shape** — none of its own. It writes predicates onto the layers named in `props.layers`;
  the widgets that read those layers are bound by their own `dataSource`.
- **Visual contract** — `--strata-*` tokens only: `--strata-panel-bg`, `--strata-fg`, `--strata-muted`,
  `--strata-border`, `--strata-accent`. States from the theme stylesheet. LTR only, per §2.3 rule 12.
- **THE FALLBACK, so the design ships either way** — a **`date-filter`** on `estate-horizon` with
  `field: "event_date"` and `dateMode: "instant"`, placed in the same 96 px full-width band and wired
  through the identical connection 1–3 set. **The reading is identical; the motion is lost.** The app is
  still honest and still answers its sentence — the reader picks a horizon date instead of playing to it —
  and the recipe records the loss in §7 rather than degrading silently. The clock selector degrades to two
  `button` widgets wired `buttonClick` → `filter`, each writing the predicate against its own field.

---

## 3. Data sources

**Six lanes: two published aggregates baked at build time, three live keyless services bound as context, and
one generated protagonist.** Every row states its trap. Nothing below is bound on a catalogue's claim about a
field — every field name in this recipe was returned by a real response, printed in §4.

### 3.1 The protagonist — generated, and labelled generated everywhere

| | |
|---|---|
| **Layer ids** | `estate-all` (the whole estate, muted, always on — the denominator) · `estate-horizon` (the same rows, time-filtered, bright, tenure hues — the numerator) |
| **Role** | The occupier's owned-and-leased estate: the assets, their tenure, their floor area and their lease and tenure events. **This is the customer's data in a deployment and is generated for the demonstration.** |
| **Authority** | None — **it is generated.** Its *shape* is calibrated against two published aggregates (§3.2, §3.3); its *content* is fictional. |
| **Source** | A seeded `geojson` layer written at build time by `estate.mjs`. `LayerSourceKind: "geojson"`, EPSG:4326. |
| **Fields used** | `asset_id` (string, `GEN-LA-0001`…) · `tenure` (`Owned` / `Leased` / `Licensed`) · `tenure_code` (published ownership-classification code `1000` / `3000` / `4000`) · `use_class` (`Office` / `Retail` / `Industrial` / `Specialist`) · `region` (an authored region name) · `rentable_sf` (Integer, ANSI/BOMA Z65.1-2024) · `area_standard` (String, constant `"ANSI/BOMA Z65.1-2024"`) · `event_date` (String, ISO) · `event_epoch_ms` (Integer — the IFRS 16 clock) · `statutory_epoch_ms` (Integer — the Revenue and Taxation Code 61(c) clock) · `event_type` (`Expiry` / `Break` / `Renewal option` / `Tenure review`) · `optionality` (`Optional` / `Contractual`) · `event_year` (Integer) · `hazard_band` (String) · `generated` (String, constant `"GENERATED — not a real property"`) |
| **Vintage** | Generated at build time against a fixed seed and a fixed reference date, printed in the notice bar and in every export. |
| **Licence** | None. It is not data. |
| **THE TRAP** | **A generated estate that carries a join key stops being generated the moment somebody joins it.** So it carries **no APN, no address, no parcel id, no lease number and no lessor** — the join keys are absent by construction, the id namespace is `GEN-` and cannot collide with a real key, and the `generated` field rides on every row into every export. The parcel frame beneath it is drawn as an outline and is **never queried against it**. See §5.2 for the four conditions, met one by one. |

### 3.2 Seeding aggregate 1 — the use-class mix

| | |
|---|---|
| **Role** | The **use-class mix** of the generated estate: how much of a corporate estate in this county is office, retail, industrial or specialist. A published aggregate, not geometry. |
| **Authority** | US Bureau of Labor Statistics, Quarterly Census of Employment and Wages — a quarterly count of employment and wages reported by employers covering more than 95 % of US jobs. |
| **URL** | `https://data.bls.gov/cew/data/api/2024/a/area/06037.csv` (Los Angeles County, 2024 annual). **Keyless, bulk CSV, downloaded once and baked at build time** — which is what makes it safe behind a customer perimeter. |
| **Fields used** | `own_code` (5 = private) · `agglvl_code` (74 = NAICS sector) · `industry_code` · `annual_avg_estabs` · `annual_avg_emplvl` · `disclosure_code` |
| **Vintage** | 2024 annual, retrieved 2026-09-07. |
| **Licence** | US federal public domain. |
| **THE TRAP — two of them, and both change the seed.** | **(a) The documented field name is wrong.** The published annual CSV layout names `annual_avg_estabs_count`; the API returns **`annual_avg_estabs`**. Reading the layout instead of the response gives a `KeyError`, or worse, a silent zero. **(b) Establishment counts are dominated by a sector artefact.** NAICS 62 carries **284,456 of 565,948** private establishments in this county — **50.3 %** — at **2.9 employees per establishment**, because it counts individual practitioners and home-health registrations rather than occupied commercial floorspace. An establishment-weighted mix reads **54.8 % specialist**; an employment-weighted mix reads **26.4 %** — a **2.1× swing on the largest class from the same published table**. This design uses the **employment-weighted** basis and **prints which basis it used**. See §4 T4–T6. |
| **The suppression rule** | `disclosure_code` is blank or `N`. **221 of 2,598 rows are `N`, and every one of them reports `annual_avg_emplvl` as `0`.** That zero is a suppression, not a measurement. At six-digit NAICS the suppressed share is **14.4 %**. The build **reads the flag and renders the suppression; it never imputes across it**, and no sector whose employment is suppressed contributes to the mix. |

### 3.3 Seeding aggregate 2 — the lease-event structure, and the benchmark line

| | |
|---|---|
| **Role** | Two jobs, and they must not be confused. **(1)** The **distributions** that calibrate the generated estate: how long leases actually run, how expiries cluster by year, how often a break right or a renewal option exists. **(2)** The **measured benchmark line** on the face of the app — the aggregate lease liability and the optional-versus-contractual split of a real published estate, with its citation. **It is never the estate itself.** |
| **Authority** | US General Services Administration, Public Buildings Service — the **Current Lease Inventory**, published monthly. |
| **URL** | `https://www.gsa.gov/system/files/August-2026-External.xlsx`, reached from the leasing overview page that the data.gov record for *Current Lease Inventory* points at. **1,626,961 bytes, keyless, a plain file download** — bulk, so it is baked at build time and never called live. |
| **Fields used** | `Lease Effective` · `Lease Expiration` · **`Termination Right Date`** · **`Renewal Options Left`** · `Renewal Option Term left` · `Lease Agreement RSF` · `Current Annual Rent` · `State` · `Fully Serviced` |
| **Fields DROPPED by the allow-list, named** | **`Lessor name`** — it carries natural persons beside a street address, a city and a coordinate on the same row. Also dropped: `Address`, `Latitude`, `Longitude`, `Lease Num`, `Location Code`, `City`, `ZipCode`, `Field Office Name` — every identifier that could attach a real building to a generated asset. **Only the distributions and the national and Californian totals cross into the build.** |
| **Vintage** | August 2026 edition, retrieved 2026-09-07. |
| **Licence** | US federal public domain. The companion *Inventory of Owned and Leased Properties* on data.gov is released Creative Commons Zero 1.0. |
| **THE TRAP — three.** | **(a)** The sheet has **7,516 rows and 7,368 leases**: a **contiguous block of 148 completely blank trailing rows**. Counting sheet rows overstates by 2.0 %. **(b)** `Renewal Options Left` is an Integer on 7,367 rows and a **String `'0'` on one** — the category's "never assume a number is numeric" rule, arriving in a spreadsheet instead of a service. **(c) 235 leases are already past their expiration date** at the reference date; a published inventory is not a clean forward book, and a roll-off computed without a lower bound counts the past. See §4 T7–T12. |
| **The boundary this source is under** | It is a **federal** estate. Binding it as the protagonist would make this a publishing duty over public holdings, which is a different product with a different buyer. **It is a benchmark and a calibration, and the app says so on the card that carries it.** Its points, addresses and building identities are **barred from travelling into the app at all**. |

### 3.4 Context frame — the parcel base

| | |
|---|---|
| **Layer id** | `la-parcels` |
| **Role** | **Context under the map, and nothing else.** It puts a real city under a generated estate so the map reads as a place. It is never joined, never queried against the estate, and never presented as a register. |
| **Authority** | County of Los Angeles, public GIS. |
| **URL** | `https://public.gis.lacounty.gov/public/rest/services/LACounty_Cache/LACounty_Parcel/MapServer/0` |
| **Fields used** | `AIN`, `SitusCity`, `UseType`, `UseDescription`, `Roll_Year` — **an explicit allow-list.** |
| **Vintage** | Roll year 2026 on 2,372,157 parcels; 26 on roll year 2025; **60,677 with no roll year at all**. |
| **Licence** | `copyrightText` is empty. A county public service, no terms asserted, anonymous and keyless. |
| **THE TRAP — four.** | **(a) `objectIdFieldName` is `null`** — no declared object id, so the layer is bound **read-only** and nothing is ever selected by an assumed `OBJECTID`. **(b) The count moved**: 2,432,918 on 2026-09-07 against 2,432,860 previously recorded, **+58 in five days**. A hard-coded parcel count is already wrong; the app counts at build time and prints the count and the date beside the map. **(c) `maxRecordCount` is 1,000** and asking for 3,000 returns 1,000 with `exceededTransferLimit: true` — the app renders `showing 1,000 of 2,432,918 in view`, never a silent truncation. **(d) There is no owner name and no mailing address in the schema at all** — five candidate field names each return HTTP 400. The county publishes the roll without the owner, which is why it is bindable in full. |
| **Coverage** | **Los Angeles County only. 57 of 58 California counties render NOT COVERED, never empty ground.** There is no queryable statewide California parcel service: the state layer carries one attribute, caps at 100 rows and refuses `query` outright. |

### 3.5 Context frame — the jurisdiction outline

| | |
|---|---|
| **Layer id** | `ca-cities` |
| **Role** | Draws the incorporated-city boundaries as **context outline only**, so the reader can see where the frame stops and what the county contains. **It is never used to resolve an asset to a jurisdiction** — that read is a neighbouring application's device (§2.4). |
| **Authority** | CAL FIRE hosted service; `copyrightText` reads `Board of Equalization`. |
| **URL** | `https://services1.arcgis.com/jUJYIo9tSA7EHvfZ/arcgis/rest/services/California_Incorporated_City_Boundaries/FeatureServer/0` |
| **Fields used** | `CITY`, `COUNTY` |
| **Vintage** | 483 cities as counted 2026-09-07. |
| **Licence** | A public state service, anonymous and keyless. |
| **THE TRAP** | **Unincorporated county territory is in this layer and in no other published city layer** — so an area with no city polygon is **not a gap**, it is unincorporated county jurisdiction, and the map says so in the legend rather than leaving a hole. Two positive checks: **483 rows, 483 distinct `CITY` + `COUNTY` pairs and 483 distinct `CITY` values — no duplicates**, unlike the enriched-cities layer elsewhere in this catalogue which returns 797 rows for the same 483 cities. And **only 55 of 58 counties appear**: three California counties contain no incorporated city at all, which is a real absence to render, not a missing join. |

### 3.6 Context attribute — the wildfire hazard band

| | |
|---|---|
| **Layer ids** | `fhsz-sra` · `fhsz-lra` |
| **Role** | **One column and one filter on the estate table, and two faint polygon bands under the map. Never a page.** An asset's hazard band sits on exactly the same footing as its use class and its tenure. |
| **Authority** | CAL FIRE, Fire Hazard Severity Zones. |
| **URL** | State Responsibility Area: `.../services1.arcgis.com/jUJYIo9tSA7EHvfZ/.../FHSZSRA_23_3/FeatureServer/0` · Local Responsibility Area: `.../FHSALRA25_v1_All/FeatureServer/0` |
| **Fields used** | `FHSZ` (SmallInteger), `FHSZ_Description` (String), `SRA` (String) |
| **Vintage** | SRA 18,423 polygons · LRA 9,752 polygons, both counted 2026-09-07. |
| **Licence** | Public state services, anonymous and keyless. `copyrightText` on the SRA layer reads *"Datasets from numerous sources were used in the modeling process."* |
| **THE TRAP — three, and the first is the dangerous one.** | **(a) The SRA layer covers only State Responsibility Area**, so most of urban Los Angeles County has **no SRA polygon at all** — and that absence means *"this is Local Responsibility Area, read the other map"*, **not "no hazard"**. Binding SRA alone and reading a blank as safe is the single worst error available in this lane. Both layers are bound, and an asset outside both renders **`not mapped`**, never `None`. **(b) The two layers do not share a class vocabulary**: SRA returns `Moderate` / `High` / `Very High`; LRA returns those three **plus `NonWildland`**. They cannot be unioned into one legend without saying so, and the legend states the responsibility area beside the class. **(c) The service URL is misspelled and the payload is not** — the service is `FHSALRA25_v1_All` (FHSA) while the layer reports its own name as `FHSZLRA25_v1_All` (FHSZ). Constructing the URL from the layer name returns HTTP 400 `Invalid URL`. |
| **Also barred by name** | A CAL FIRE service called **"FHSZ FOR REAL ESTATE INSPECTIONS"** exists, carries this category's name, and its Local Responsibility Area half is a 2007–2011 map superseded across every local jurisdiction by the 2025 adopted maps. **It is not bound.** A name is not a vintage. |

### 3.7 Basemap

| | |
|---|---|
| **Role** | The keyless OpenStreetMap ground. |
| **Source** | OpenStreetMap (`osm`, light) paired with OpenStreetMap Dark (`osm-dark`), from the one basemap catalog of the vendored `@strata/map-controls`; `layers.json` authors `osm` as an ESRI `WebTiledLayer` (`templateUrl` in `{level}/{col}/{row}`), pinned in `theme.basemap`. The gallery offers the rest of the catalog; OpenFreeMap is no longer in it (removed and deny-listed). |
| **Licence** | OpenStreetMap contributors under ODbL; tagged `commercial-ok` in the catalog. |
| **THE TRAP (now)** | `tile.openstreetmap.org` answers **HTTP 200 with an "Access blocked" image** to a client outside the OSMF tile-usage policy — it passes a host check and a size check. Probe it the way the app calls it (browser-like headers), fetch **two different tiles and require them to differ**, and look at one. The library's weekly `verify:basemaps` asserts the catalog keyless. |
| **THE TRAP (as researched — historical, OpenFreeMap)** | **"Keyless" is a behaviour, not a URL, and this style has a new way of failing.** The style's vector source resolves to a TileJSON endpoint whose tile template carries a **build stamp** — `.../planet/20260830_080001_pt/{z}/{x}/{y}.pbf`. The obvious guess, `.../planet/{z}/{x}/{y}.pbf`, answers **HTTP 200 with `Content-Type: application/vnd.mapbox-vector-tile` and a zero-byte body**. A host check passes, a status check passes, a content-type check passes, and the map renders as blank ground with no error anywhere. **Resolve the TileJSON, never hard-code the tile path**, fetch **two different tiles and require them to differ**, and check that every host the style delegates to — tiles, glyphs, sprite — is itself keyless. §4 T15 carries the whole probe. |

### 3.8 The lanes that are EMPTY, by design

**Neither is a probe failure. Each is a design input, rendered empty with its citation on the face of the app.**

- **The estate's own money.** Book value, insured value, rent, occupancy cost and any figure derived from
  them are **the customer's data**. The app carries **no aggregate money figure computed off generated
  dates**, in the interface or in any export. The measured benchmark of §3.3 sits beside the empty lane and
  is explicitly labelled as somebody else's estate. Where a firm brings its own value column, the app
  displays it and **names what it is** — book, insured or customer-supplied — on every screen and in every
  export, and it is **never an opinion of value**.
- **Anything at floor level.** Floor plans, net internal area, desks, occupancy sensors, badge data, room
  bookings and cost per square metre of workspace. None is published, none can be generated honestly from a
  published aggregate, and person-level occupancy data does not enter this template under any framing.
  **This application does not read the floor level.**

---

## 4. Verify each URL first (terminal)

**Probed 2026-09-07, complete in this file.** Every command below was run and every response is the literal
output. The method is the seven-step probe: identity and the **real** `objectIdFieldName`, never assumed ·
count against a page of ids · the real page size, asked above `maxRecordCount` · whether each field is
actually populated · value shape · extent in EPSG:4326 · CORS probed **with an `Origin` header** · licence
and required attribution. Plus, because this category has been burned by all three: **field types not just
names**, **duplicate rows before any count**, and **the object-id field read rather than guessed**.

Traps are numbered **T1 … T16** and are cited by number in §5, §6 and §7.

---

### 4.1 Seeding aggregate 1 — BLS QCEW, Los Angeles County

```bash
curl -s -o qcew_la.csv -w "HTTP %{http_code} | %{size_download} B | %{content_type}\n" \
  "https://data.bls.gov/cew/data/api/2024/a/area/06037.csv"
head -1 qcew_la.csv
```

```
HTTP 200 | 489387 B | text/csv
"area_fips","own_code","industry_code","agglvl_code","size_code","year","qtr","disclosure_code",
"annual_avg_estabs","annual_avg_emplvl","total_annual_wages","taxable_annual_wages",
"annual_contributions","annual_avg_wkly_wage","avg_annual_pay","lq_disclosure_code", ...
```

**T1 — the documented field name is not the field name.** The published annual CSV layout names
`annual_avg_estabs_count`. The API returns **`annual_avg_estabs`**.

```
field name check: 'annual_avg_estabs_count' in header? False
field name actually present: ['annual_avg_estabs', 'lq_annual_avg_estabs', 'oty_annual_avg_estabs_chg']
```

Read the response, not the layout. A build that trusts the documentation gets a `KeyError` at best and a
silent zero at worst.

**The file's shape, and the aggregation levels it carries:**

```
total rows: 2598
own_code: {'0': 1, '1': 156, '2': 110, '3': 306, '5': 2025}
agglvl_code: [('78', 1133), ('77', 808), ('76', 403), ('75', 158), ('74', 52), ('73', 33), ('72', 6), ('71', 4), ('70', 1)]

70 n=   1  sample industry_code='10'      own=0  estabs=572385     <- county total, all ownerships
71 n=   4  sample industry_code='10'      own=1  estabs=432
74 n=  52  sample industry_code='44-45'   own=1  estabs=4          <- NAICS sector
76 n= 403  sample industry_code='4451'    own=1  estabs=1
78 n=1133  sample industry_code='445110'  own=1  estabs=1          <- NAICS 6-digit
```

**T2 — 221 of 2,598 rows are suppressed, and every one of them reports employment as zero.**

```
disclosure_code: {'': 2377, 'N': 221}
suppressed by agglvl: {'73': 1, '74': 1, '75': 3, '76': 19, '77': 57, '78': 140}
suppressed by own_code: {'3': 6, '5': 215}
suppressed rows with annual_avg_emplvl == 0 : 221   <- ALL of them
private 6-digit NAICS rows: 962  suppressed: 139 = 14.4 %
```

A zero on a suppressed row is a **non-disclosure**, not a measurement. At six-digit NAICS in private
ownership, **14.4 % of cells are suppressed**. The build reads the flag, excludes those cells from the mix,
and renders the suppression rather than imputing across it. Absence is not zero.

**T3 — establishment counts are dominated by a sector artefact, and the choice of weighting swings the
largest class by 2.1×.**

```
the NAICS 62 artefact, stated:
  naics 62     estabs 284,456  employment   818,122  employees per establishment    2.9
  naics 54     estabs  48,273  employment   305,604  employees per establishment    6.3
  naics 81     estabs  29,723  employment   152,369  employees per establishment    5.1
  naics 44-45  estabs  29,067  employment   398,015  employees per establishment   13.7
  naics 72     estabs  24,166  employment   436,540  employees per establishment   18.1

ESTABLISHMENT-weighted   total: 565,948          EMPLOYMENT-weighted   total: 3,933,986
   Specialist   54.8 %  -> 99 of 180               Specialist   26.4 %  -> 48 of 180
   Office       19.2 %  -> 35 of 180               Office       26.3 %  -> 47 of 180
   Retail       14.7 %  -> 26 of 180               Retail       25.1 %  -> 45 of 180
   Industrial   11.2 %  -> 20 of 180               Industrial   22.0 %  -> 40 of 180
   Other         0.2 %  ->  0 of 180               Other         0.2 %  ->  0 of 180
```

NAICS 62 is **284,456 of 565,948 private establishments — 50.3 % of the county — at 2.9 employees each**,
because it counts individual practitioners and home-health registrations rather than occupied commercial
floorspace. Seeding an estate's use-class mix from establishment counts produces an estate that is more than
half healthcare. **This design uses the employment-weighted basis, because employment tracks occupied
floorspace far better than a registration count, and it prints which basis it used on the face of the app.**
The establishment-weighted alternative is printed beside it, because the honest statement is *the same
published table supports two readings and here is the one we took*.

**T4 — the sector level is the one level with no suppression, which is why the mix is drawn there.**

```
suppressed sector rows (disclosure_code='N') at agglvl 74, own 5: 0 of 20
```

Twenty private-sector rows, none suppressed. Every deeper level loses cells; the sector level loses none.

---

### 4.2 Seeding aggregate 2 — the GSA lease inventory, and THE GATE §1 LEFT OPEN

**Step 1 — the owned-and-leased inventory on data.gov, resolved to files.**

```bash
curl -sL -o iolp.html "https://catalog.data.gov/dataset/inventory-of-owned-and-leased-properties-iolp"
grep -oiE 'href="[^"]*\.(xlsx|csv|zip)"' iolp.html | sort -u
```

```
HTTP 200 | 129815 B
href=".../resource/bc8df470-4168-4b69-bf70-be4c6c4b0184/download/2026-8-28-iolp-leases.xlsx"
href=".../resource/e6ec59a0-b6f7-44d3-9aec-cea109487579/download/2026-8-28-iolp-buildings.xlsx"
```

```
leases.xlsx     HTTP 200 |  876211 B | application/vnd.openxmlformats-officedocument.spreadsheetml.sheet
buildings.xlsx  HTTP 200 |  846399 B | application/vnd.openxmlformats-officedocument.spreadsheetml.sheet
```

```
LEASES    : 19 columns, 7086 data rows
  Location Code | Real Property Asset Name | Installation Name | Federal Leased Code | GSA Region |
  Street Address | City | State | Zip Code | Latitude | Longitude | Building Rentable Square Feet |
  Available Square Feet | Congressional District | Congressional District Representative |
  Lease Number | Lease Effective Date | Lease Expiration Date | Real Property Asset type

BUILDINGS : 18 columns, 7764 data rows
  ... | Owned or Leased | ... | Building Rentable Square Feet | Construction Date | Building Status | ...
  Owned or Leased:  OWNED 1678  |  LEASED 6086
```

**T5 — a real, measured owned-and-leased split exists and it is roughly one to four.** 1,678 owned against
6,086 leased, **21.6 % / 78.4 %** of 7,764 buildings. This is the calibration for the tenure mix, and it is
the number that proves the category's own premise: **roughly half or more of an estate is leased**, a
dimension no lender application has at all.

**T6 — the owned-and-leased inventory carries no rent, exactly as §1 recorded.** Nineteen columns, and not
one of them is a money field. Had the trail stopped here, the aggregate lease-liability figure would render
empty with its citation, and §1 was right to rule it so.

**Step 2 — THE GATE. The separate lease inventory, resolved to an actual file.**

The data.gov record for *Current Lease Inventory* (publisher: Public Buildings Service; last updated
2026-05-20) itemises no fields and resolves its only resource to a **landing page, not a file**:

```
dataset title : "Current Lease Inventory"
publisher     : Public Buildings Service, General Services Administration
last updated  : May 20, 2026
resource      : "Lease Inventory Excel Spreadsheet (FILE)"
                -> https://www.gsa.gov/real-estate/real-estate-services/leasing-overview
                   ** resolves to a landing page rather than a direct file download **
```

Following that landing page — which is what "resolve it in a browser" means — the monthly files are there,
and they are plain, keyless, direct downloads:

```
August 2026    https://www.gsa.gov/system/files/August-2026-External.xlsx
July 2026      https://www.gsa.gov/system/files/July-2026-External.xlsx
June 2026      https://www.gsa.gov/system/files/June-2026-External.xlsx
... back to October 2025

page text: "View our monthly lease inventory (posted after the 1st of each month) for data such as
region/location, lease number and expiration, occupation percentage, ANNUAL RENT, etc."
```

```bash
curl -sL -o gsa_lease_aug2026.xlsx -w "HTTP %{http_code} | %{size_download} B | %{content_type}\n" \
  "https://www.gsa.gov/system/files/August-2026-External.xlsx"
```

```
HTTP 200 | 1626961 B | application/vnd.openxmlformats-officedocument.spreadsheetml.sheet
sheets: ['August 2026']   n cols: 28   rows in sheet: 7516
   0 Region              7 ZipCode                14 Termination Right Date   21 Current Annual Rent
   1 Lease Num           8 Latitude               15 Latest Action aff. Term  22 Percent Office
   2 Location Code       9 Longitude              16 Fully Serviced           23 Percent Warehouse
   3 City               10 Field Office Name      17 Lease Agreement RSF      24 Percent Special
   4 County             11 Cen Bus Unit Ind       18 Lease Structured Parking 25 Renewal Option Term left
   5 Address            12 Lease Effective        19 Lease Surface parking    26 Renewal Options Left
   6 State              13 Lease Expiration       20 Percent Building         27 Lessor name
```

**THE GATE IS PASSED, and it delivers more than §1 asked for.** The file carries `Current Annual Rent` — the
money half — and it also carries **`Termination Right Date`** and **`Renewal Options Left`**, which are the
break option and the extension option: the two fields that turn §1's *idea* of an optional-versus-contractual
split into a **measured** one.

**T7 — 7,516 rows are 7,368 leases: a contiguous block of 148 completely blank trailing rows.**

```
null-expiration rows: 148 ; first index 7368 ; last index 7515 ; total rows 7516
a null row looks like: (None, None, None, None, None, None, None, None, None, None, None, None)
contiguous trailing block? True
```

Counting the sheet's rows overstates the lease count by **2.0 %**. Every figure below is computed on 7,368.

**T8 — `Renewal Options Left` is an Integer on 7,367 rows and a String on one.**

```
types: rent = [('float', 6848), ('int', 520), ('NoneType', 148)]
       rsf  = [('int', 7189), ('float', 179), ('NoneType', 148)]
       Renewal Options Left = [('int', 7367), ('NoneType', 148), ('str', 1)]

STRING in 'Renewal Options Left' at data row 31: '0'
  whole row: (1, 'LCT00005', 'CT3414', 'NEW LONDON', ..., datetime(2019,7,27), datetime(2034,7,26),
              datetime(2029,7,26), 'Succeeding', 'Y', 7276, 16, 6, 15.48, 298339.55, 1, None, None,
              '0', '0', 'UNION PLAZA ASSOCIATES II, LLP')
```

One string in 7,368 rows is enough to break a numeric comparison in a language that will not coerce, and
enough to silently mis-sort in one that will. **Coerce on read, and assert the coercion.** This is the
category's *never assume a number is numeric* rule arriving in a spreadsheet instead of a service.

**T9 — 235 leases are already past their expiration date.** A published inventory is not a clean forward
book. A roll-off computed as `expiry <= horizon` with no lower bound counts the past into the future; the
predicate is `today <= expiry <= horizon`.

**T10 — the measured aggregates. These are the benchmark line on the face of the app.**

```
REAL lease rows (blank trailing block dropped): 7368
TOTAL annual rent  $5,838,396,051  |  TOTAL RSF 171,500,762  |  mean $34.04 / RSF
term years: n=7368  p25=10.0  median=15.0  p75=15.0  mean=14.09  max=87.5
Fully Serviced: {'Y': 7128, 'N': 240}

| horizon | leases | share  | RSF rolling off | annual rent rolling off |
|  1 yr   |   885  | 12.0 % |     18,114,147  |    $630,916,233 |
|  3 yr   |  2464  | 33.4 % |     51,046,135  |  $1,727,943,160 |
|  5 yr   |  3593  | 48.8 % |     75,240,351  |  $2,555,651,648 |
| 10 yr   |  5642  | 76.6 % |    126,377,838  |  $4,306,371,040 |
```

**T11 — the optional-versus-contractual split, measured for the first time in this programme.**

> **CORRECTED 2026-09-07 BY THE BUILD. The figures immediately below are superseded; the finding is
> not — it is sharper.** `Termination Right Date` is populated on 7,367 of 7,368 rows, and on **1,299
> of them it is set EQUAL to the lease expiration date** — a right to terminate on the last day of the
> term, which is not a right to terminate at all — while **2,726** more have already lapsed. Only
> **3,342 are live.** The predicate below counts the equality rows as break rights, and **767 of the
> 1,559 "options" it finds are that sentinel**. A live break right is one strictly BEFORE the expiry
> and forward of the reference date, and on that reading the five-year split is
> **OPTIONAL 953 (26.5 %) · CONTRACTUAL 2,640 (73.5 %)** — fewer than one in four of a real estate's
> five-year roll-off is a decision the occupier owns, not fewer than half. **The correction cuts the
> design's way.**
>
> It also opens a benchmark §1 did not have. With live break rights identified, the earliest event an
> occupier must act on can be measured: **5,100 of 7,133 forward leases — 71.5 % — reach an actionable
> event inside five years against the 48.8 % the disclosure reports**, carrying **$3,291,142,390** of
> annual rent against $2,555,651,648, split **48.2 % / 51.8 %**. The 22.7-point gap **is** every live
> break right, and no lease-accounting disclosure carries it, because a break right is a judgement
> under IFRS 16 para. 18 rather than a date. The app ships both bases with a toggle and prints the gap.
> See `app/README.md` §6·1–2 and `strata/docs/troubleshooting.md` §3.


```
5-yr split:
  OPTIONAL    1559 (43.4 %)  $1,647,116,369   46,177,736 RSF
              (a termination right inside the horizon, or renewal options remaining)
  CONTRACTUAL 2034 (56.6 %)    $908,535,278   29,062,615 RSF
              (a hard expiry: no break in the horizon, no renewal option left)

renewal options left distribution: [(0, 6224), (1, 721), (2, 288), (3, 61), (4, 42), (5, 11), (6, 8)]
```

**Fewer than half of a real estate's five-year roll-off is a decision the occupier owns.** The rest is a
date arriving. Reporting the two as one figure destroys exactly the distinction an estates director is paid
to manage — and no benchmark page read anywhere in this study reports it.

**T12 — `Lessor name` carries natural persons, and it is the field this recipe drops by name.**

```
Lessor name: 7186 non-null, 5738 distinct
names matching NO corporate or governmental token: 364
   13 N ARLINGTON AVE
   3343 PERIMETER HILL GP
   ALBERT M PERLSTEIN
   ALICE L WILLIAMS GST EXEMPT TR FBO NORA A WILLIAMS
   AMES, JEFFERY L
   AMSDELL & AMSDELL
   ...
```

Individual people, named, on a row that also carries a street address, a city, a state, a zip code and a
latitude and longitude. **Dropped at ingest**, together with `Address`, `Latitude`, `Longitude`, `Lease Num`,
`Location Code`, `City`, `ZipCode` and `Field Office Name` — every identifier that could attach a real
building to a generated asset. Only the distributions and the totals cross into the build.

**The California subset, for the record:**

```
CALIFORNIA: 649 leases, $534,908,903 annual rent, 12,643,997 RSF
  5-yr roll-off: 371 (57.2 %)  $263,655,074  6,372,334 RSF
```

**And the two-clock finding, quantified honestly:**

```
leases with a stated term >= 35 years (the shape the California statute counts): 17 = 0.23 %
```

A leasehold of 35 years or more, **including renewal options**, is a change in ownership under the
California Revenue and Taxation Code — counted mechanically — while the accounting standard counts a renewal
option only when exercise is reasonably certain. **0.23 % of a real published estate is long enough for the
two clocks to diverge**, which is precisely why the divergence is a **labelled column and a filter in this
app and never a headline count.** The design carries the second clock because the standards disagree; the
measurement says how rare the disagreement is, and the app says so too.

---

### 4.3 The parcel context frame — Los Angeles County

```bash
LA="https://public.gis.lacounty.gov/public/rest/services/LACounty_Cache/LACounty_Parcel/MapServer/0"
curl -s "$LA?f=json"
curl -s "$LA/query?where=1%3D1&returnCountOnly=true&f=json"
```

```
name= Parcels | objectIdField= None | max= 1000 | geom= esriGeometryPolygon
capabilities= Map,Query,Data
copyrightText= ''
sr= {'wkid': 102100, 'latestWkid': 3857, ...}
nFields= 92

{"count":2432918}
```

**T13 — three findings in one identity block.** `objectIdFieldName` is **`None`**: the layer declares no
object id, so it is bound **read-only** and nothing is ever selected by an assumed `OBJECTID`. Geometry is
**wkid 3857**, so every request asks `outSR=4326`. And the count is **2,432,918** against **2,432,860**
previously recorded — **+58 parcels in five days**. **A hard-coded parcel count is already wrong.** The app
counts at build time and prints the count with its date beside the map.

**Page size, asked above `maxRecordCount`:**

```bash
curl -s "$LA/query?where=1%3D1&outFields=AIN&returnGeometry=false&resultRecordCount=3000&f=json"
```

```
asked 3000, got 1000 | exceededTransferLimit= True | objectIdFieldName= None
```

The cap is real and the service announces it. The map renders `showing 1,000 of 2,432,918 in view`, never a
silent truncation.

**The allow-listed context fields, populated:**

```bash
curl -s "$LA/query?where=UseType%3D%27Commercial%27&outFields=AIN,SitusCity,UseType,UseDescription,Roll_Year&resultRecordCount=3&returnGeometry=false&f=json"
```

```
{'AIN': '2005002016', 'SitusCity': 'WEST HILLS CA', 'UseType': 'Commercial', 'UseDescription': 'Office Buildings',                            'Roll_Year': '2026'}
{'AIN': '2005002017', 'SitusCity': 'WEST HILLS CA', 'UseType': 'Commercial', 'UseDescription': 'Office Buildings',                            'Roll_Year': '2026'}
{'AIN': '2005002018', 'SitusCity': ' ',             'UseType': 'Commercial', 'UseDescription': 'Parking Lots (Commercial Use Properties)',    'Roll_Year': '2026'}
```

**T14 — a blank that is not null.** `SitusCity` on the third row is a **single space**, not `NULL`. A
`WHERE SitusCity IS NULL` misses it and a label renders as empty rather than as unknown. Trim on read and
render unknown explicitly.

**The owner-identity check, run against five candidate field names:**

```bash
for F in OwnerName OWNER Owner MAIL1 MailingAddress; do
  curl -s "$LA/query?where=1%3D1&outFields=$F&resultRecordCount=1&returnGeometry=false&f=json"; done
```

```
outFields=OwnerName        {"error":{"code":400,"message":"Failed to execute query.","details":[]}}
outFields=OWNER            {"error":{"code":400,"message":"Failed to execute query.","details":[]}}
outFields=Owner            {"error":{"code":400,"message":"Failed to execute query.","details":[]}}
outFields=MAIL1            {"error":{"code":400,"message":"Failed to execute query.","details":[]}}
outFields=MailingAddress   {"error":{"code":400,"message":"Failed to execute query.","details":[]}}
```

**Five for five: the field does not exist under any of its usual names.** The county publishes the roll
without the owner, so this frame is bindable in full and the identity rule costs nothing here. It is not the
case everywhere — one neighbouring county publishes twelve identity fields including a full mailing address,
and would have to be dropped field by field.

**The roll-year mix, because a total that does not filter it mixes two rolls:**

```
Roll_Year='2026'    {"count":2372157}
Roll_Year='2025'    {"count":26}
Roll_Year IS NULL   {"count":60677}      <- 2.5 %, rendered "not on the roll", never zero
```

**CORS, probed with an `Origin` header:**

```bash
curl -sD- -o /dev/null -H "Origin: http://localhost:8044" "$LA/query?where=1%3D1&returnCountOnly=true&f=json"
```

```
HTTP/1.1 200 OK
Access-Control-Allow-Origin: http://localhost:8044
```

The on-premises county server **reflects** the request origin. Browser-safe.

---

### 4.4 The jurisdiction outline

```bash
CF="https://services1.arcgis.com/jUJYIo9tSA7EHvfZ/arcgis/rest/services"
curl -s "$CF/California_Incorporated_City_Boundaries/FeatureServer/0?f=json"
curl -s "$CF/California_Incorporated_City_Boundaries/FeatureServer/0/query?where=1%3D1&returnCountOnly=true&f=json"
```

```
name= City Boundaries | objectIdField= OBJECTID | objectIdFieldName= None | maxRecordCount= 2000
copyrightText= 'Board of Equalization'
fields= [('OBJECTID','OID'), ('COUNTY','String'), ('CITY','String'), ('Shape__Area','Double'), ('Shape__Length','Double')]

{"count":483}
```

**Duplicate check, run before the count is reported anywhere:**

```
rows returned: 483 | distinct CITY+COUNTY: 483 | distinct CITY alone: 483
city names appearing in more than one county: []
Los Angeles County cities: 88
distinct counties represented: 55
```

**T15 — 483 rows, 483 distinct cities, no duplicates — and only 55 of 58 counties appear.** The clean
jurisdiction frame in this catalogue, unlike the enriched-cities layer which returns 797 rows for the same
483 cities and needs de-duplication on name plus county. **Three California counties contain no incorporated
city at all**, so their blank is a real absence to render, not a failed join. And unincorporated county
territory appears in **no** published city layer, so an area with no polygon is *unincorporated county
jurisdiction*, rendered as such in the legend, never left as a hole.

**Page size:**

```
asked 5000, got 483 | exceededTransferLimit= None
```

The whole layer fits in one page. Nothing is truncated.

---

### 4.5 The wildfire hazard bands

```bash
curl -s "$CF/FHSZSRA_23_3/FeatureServer/0?f=json"
curl -s "$CF/FHSZSRA_23_3/FeatureServer/0/query?where=1%3D1&returnCountOnly=true&f=json"
```

```
name= FHSZSRA_23_3 | objectIdField= OBJECTID | objectIdFieldName= None | maxRecordCount= 2000
copyrightText= 'Datasets from numerous sources were used in the modeling process.'
fields= [('OBJECTID','OID'), ('SRA','String'), ('FHSZ','SmallInteger'),
         ('FHSZ_Description','String'), ('Shape__Area','Double'), ('Shape__Length','Double')]

{"count":18423}

distinct classes:
  {'FHSZ': 1, 'FHSZ_Description': 'Moderate',  'SRA': 'SRA'}
  {'FHSZ': 2, 'FHSZ_Description': 'High',      'SRA': 'SRA'}
  {'FHSZ': 3, 'FHSZ_Description': 'Very High', 'SRA': 'SRA'}

LA County bbox (-118.95,33.70,-117.64,34.82) intersects: {"count":336}
```

**The Local Responsibility Area half, and the name trap that guards it:**

```bash
for S in FHSALRA25 FHSZLRA25 FHSZ_LRA_25; do curl -s "$CF/$S/FeatureServer/0?f=json"; done
```

```
FHSALRA25      ERROR Invalid URL
FHSZLRA25      ERROR Invalid URL
FHSZ_LRA_25    ERROR Invalid URL
```

Enumerating the server root finds it:

```
total services: 368
services matching LRA: ['FHSALRA25_v1_All', 'FHSZLRA_FULLJurisPolys_PubContactTablev4_JOIN_VIEW',
                        'FHSZLRA_Submittal_PUBLIC_VIEW', 'FHSZ_in_SRA_for_FHSZ_in_LRA', ...]
```

```bash
curl -s "$CF/FHSALRA25_v1_All/FeatureServer/0?f=json"
```

```
name= FHSZLRA25_v1_All | objectIdField= OBJECTID | objectIdFieldName= None | maxRecordCount= 2000
fields= [('OBJECTID','OID'), ('SRA','String'), ('FHSZ','SmallInteger'),
         ('FHSZ_Description','String'), ('Shape__Area','Double'), ('Shape__Length','Double')]

{"count":9752}
classes: ['High', 'Moderate', 'NonWildland', 'Very High']
```

**T16 — three hazard traps, and the first one is the one that gets a reader hurt.**

1. **The service name is misspelled and the layer name is not.** The service is `FHSALRA25_v1_All` (**FHSA**)
   and the layer inside reports itself as `FHSZLRA25_v1_All` (**FHSZ**). Constructing the URL from the layer
   name — the natural thing to do — returns HTTP 400 `Invalid URL`. **Enumerate the server root; do not
   infer a service name from a layer name.**
2. **The two layers do not share a class vocabulary.** State Responsibility Area returns three classes;
   Local Responsibility Area returns those three **plus `NonWildland`**. They cannot be unioned into a single
   legend without saying so, and the legend names the responsibility area beside the class.
3. **The State Responsibility Area layer covers only State Responsibility Area.** Most of urban Los Angeles
   County has **no SRA polygon at all**, and that absence means *"this is Local Responsibility Area, read the
   other map"* — **not "no hazard"**. Binding SRA alone and reading a blank as safe is the worst available
   error in this lane. **Both layers are bound and an asset outside both renders `not mapped`, never
   `None`.**

**And the name trap with this category's name on it, recorded and NOT bound.** A CAL FIRE service called
*"FHSZ FOR REAL ESTATE INSPECTIONS"* exists on the same server. Its Local Responsibility Area half is a
2007–2011 map, superseded across every local jurisdiction by the 2025 adopted maps. It looks purpose-built
for this recipe and it is stale. **A name is not a vintage.**

---

### 4.6 The basemap — "keyless" asserted as a behaviour, not a URL

> *Historical probe (research pass). The shipped app no longer binds OpenFreeMap: its basemaps are the
> vendored `@strata/map-controls` catalog's, theme pair `osm` / `osm-dark` (see §3.7).*

```bash
curl -s -o ofm.json -w "HTTP %{http_code} | %{size_download} B | %{content_type}\n" \
  "https://tiles.openfreemap.org/styles/positron"
```

```
HTTP 200 | 25153 B | application/json
style version: 8 | layers: 55
glyphs: https://tiles.openfreemap.org/fonts/{fontstack}/{range}.pbf
sprite: https://tiles.openfreemap.org/sprites/ofm_f384/ofm
source ne2_shaded  type=raster  tiles=https://tiles.openfreemap.org/natural_earth/ne2sr/{z}/{x}/{y}.png
source openmaptiles type=vector  url=https://tiles.openfreemap.org/planet
```

**Every host the style delegates to, probed as the app calls it:**

```
TileJSON  /planet                              HTTP 200  19254 B
  tiles: ['https://tiles.openfreemap.org/planet/20260830_080001_pt/{z}/{x}/{y}.pbf']
  minzoom 0  maxzoom 14  attribution: OpenFreeMap / OpenStreetMap contributors
glyph  Noto Sans Regular/0-255                 HTTP 200  76580 B
sprite json                                    HTTP 200  27737 B
keyword scan for api_key / access_token / ?key= / apikey in style + tilejson:  (none)
```

**T17 — a new way for a keyless host to fail, and every cheap check passes it.**

```
the naive (style-source) tile path:
  /planet/14/2811/6542.pbf                     HTTP 200 |      0 B | application/vnd.mapbox-vector-tile

the REAL path, taken from the TileJSON:
  /planet/20260830_080001_pt/14/2811/6542.pbf  HTTP 200 | 188679 B | application/vnd.mapbox-vector-tile
  /planet/20260830_080001_pt/14/2812/6542.pbf  HTTP 200 | 235658 B | application/vnd.mapbox-vector-tile
  md5: cff5a1d207e425046398288e1f3fb205  81c0fc4d77fd8622dfb5f5f3e8a4b44f
  DIFFER  <-- PASS (two real, distinct tiles)
```

The obvious tile path answers **HTTP 200, with the correct vector-tile content type, and a zero-byte body**.
A host check passes. A status check passes. A content-type check passes. A `!key=` check passes. **And the
map renders as blank ground with no error anywhere in the console.** The real tiles live under a
**build-stamped** path that only the TileJSON names, and that stamp changes when OpenFreeMap rebuilds the
planet. **Resolve the TileJSON at load; never hard-code the tile template.** The two-tile differ test then
does its job: 188,679 and 235,658 bytes, different hashes, real map.

**Verdict: PASS.** Keyless, OpenStreetMap-derived, vector, every delegate host keyless, two distinct real
tiles, no key or token anywhere in the style or its TileJSON. And per the house rule the build **looks at one
tile before shipping** — the offline suite renders it and the browser suite screenshots it.

---

### 4.7 Trap index

| # | Trap | Where it bites |
|---|---|---|
| **T1** | QCEW: the documented field `annual_avg_estabs_count` does not exist; the API returns `annual_avg_estabs` | the seed loader |
| **T2** | QCEW: 221 of 2,598 rows are suppressed and **all 221 report employment as 0**; 14.4 % of six-digit private cells | any mean, share or mix |
| **T3** | QCEW: NAICS 62 is 50.3 % of establishments at 2.9 employees each; establishment vs employment weighting swings the largest class 54.8 % → 26.4 % | the use-class mix, and the label that states the basis |
| **T4** | QCEW: the sector level (agglvl 74, own 5) is the one level with **zero** suppressed rows | why the mix is drawn there |
| **T5** | GSA buildings: measured owned/leased split is 1,678 / 6,086 = 21.6 % / 78.4 % | the tenure mix |
| **T6** | GSA owned-and-leased inventory carries **no rent column** — 19 fields, none of them money | why the gate needed a second file |
| **T7** | GSA lease inventory: 7,516 sheet rows are **7,368 leases** — 148 blank trailing rows, contiguous | every count and every total |
| **T8** | GSA lease inventory: `Renewal Options Left` is Integer ×7,367 and **String `'0'` ×1** | the optionality predicate |
| **T9** | GSA lease inventory: **235 leases already past expiry** — a roll-off needs a lower bound as well as a horizon | the benchmark arithmetic |
| **T10** | The measured aggregates: $5,838,396,051 in force; 48.8 % / $2,555,651,648 rolling off in five years | the benchmark card |
| **T11** | The measured optional/contractual split: 43.4 % / 56.6 % by count, $1.65 bn / $0.91 bn by rent | the stacked bar |
| **T12** | GSA lease inventory: `Lessor name` carries natural persons — 364 of 5,738 distinct strings carry no corporate token — beside an address and a coordinate. **DROPPED BY NAME** | the ingest allow-list |
| **T13** | LA parcels: `objectIdFieldName` is `null`; geometry is wkid 3857; the count moved **+58 in five days** | read-only binding, `outSR=4326`, no hard-coded count |
| **T14** | LA parcels: `SitusCity` returns a **single space**, not `NULL` | trim on read; render unknown explicitly |
| **T15** | CA cities: 483 rows, 483 distinct, **no duplicates** — but only **55 of 58 counties** appear, and unincorporated territory is in no city layer | the legend's absence wording |
| **T16** | CAL FIRE: service `FHSALRA25_v1_All` vs layer `FHSZLRA25_v1_All`; SRA and LRA class vocabularies differ (`NonWildland`); **SRA absence means "read the LRA map", not "no hazard"** | the hazard column, and the legend |
| **T17** | OpenFreeMap: the naive tile path returns **HTTP 200, correct content type, zero bytes**. The real path is build-stamped in the TileJSON | basemap load; the two-tile differ test |

**All seventeen are reproduced in this file with their literal output. Nothing above is cited from
elsewhere.**

---

## 5. Build steps

**The path this targets: the React `<StrataApp config={AppLayout}>` engine.** The whole design is a
declarative `AppLayout` plus `connections`, and the one component the registry lacks is closed by an
**app-local registry override** over a component that already ships in `@strata/core-map` — which only
exists on the React path. Prerequisite, and it is not optional: workspace packages resolve from `dist/`, so
`cd strata && pnpm install && pnpm -r build` **runs before anything else**, or `@strata/*` will not resolve.

**The degradation, named rather than discovered.** Where the React packages cannot be built, ship the house
self-contained pattern — MapLibre from a CDN, no bundler, `node server.mjs` — and replace `horizon-bar` with
the shipped `date-filter` fallback of §2.8. **The reading is identical and the motion is lost.** Record which
one was shipped in the app README; the two must eventually be reconciled.

### 5.1 Order of work

1. **Build the library.** `cd strata && pnpm install && pnpm -r build && pnpm test`. Green before anything
   else is written.
2. **Bake the two published aggregates** (§5.2). Both are bulk downloads, so they are fetched **once at
   build time** and committed as small derived JSON — never called at runtime. This is what makes the app
   deployable behind a customer perimeter.
3. **Generate the estate** (§5.2). One seeded module, `estate.mjs`, DOM-free, deterministic.
4. **Author `layers.json`** (§5.3) — genuine ESRI Web Map JSON, five operational layers, EPSG:4326.
5. **Author the `AppLayout`** — the sketch in §2.2, with the eleven connections of §2.6 and the ThemeSpec
   of §2.5.
6. **Register `horizon-bar`** app-locally (§5.4).
7. **Wire and run the three suites** (§6).
8. **Drive it in a real browser and look at it** (§6). The screenshot is the gate, not the reasoning.

### 5.2 The generated estate, against the four conditions

**A synthetic lane is legitimate only if it is seeded, derived from published aggregates and never from
geometry, filtered so it cannot attach to the wrong feature, and labelled generated on screen and in every
export.** Here is how each is met, and each is a test assertion in §6.

**Condition 1 — SEEDED.** One fixed integer seed and one fixed reference date (`2026-09-07`), both printed
in the notice bar. A deterministic pseudo-random generator, so the same seed produces the same estate on
every machine and the offline suite can assert exact values. **No `Math.random()` anywhere in the module.**

**Condition 2 — DERIVED FROM PUBLISHED AGGREGATES, NEVER FROM GEOMETRY.** Three properties, three published
sources, and no geometry is read to produce any of them:

| Property | Drawn from | The figure |
|---|---|---|
| Use-class mix | BLS QCEW, Los Angeles County 2024 annual, private ownership, NAICS sector level, **employment-weighted** | Office 26.3 % · Specialist 26.4 % · Retail 25.1 % · Industrial 22.0 % (T3). Cells with `disclosure_code = 'N'` are excluded, not imputed (T2) |
| Tenure mix | GSA owned-and-leased inventory, measured | Leased 78.4 % · Owned 21.6 % (T5), with a small **Licensed** slice carved from the owned share and labelled as the design's one un-benchmarked class |
| Lease-term and event structure | GSA Current Lease Inventory, August 2026 | term p25 10.0 / median 15.0 / p75 15.0 / mean 14.09 years; expiries clustered so that **48.8 % of leases and 45–48 % of area reach an event within five years**; a termination right or a remaining renewal option on **43.4 %** of the five-year cohort (T10, T11) |

**Asset positions are placed on a seeded jitter inside the Los Angeles basin extent. No parcel geometry, no
address, no building footprint and no real coordinate is read to place any of them.** The parcel frame is
drawn *underneath* and is never queried.

**Condition 3 — FILTERED so it cannot attach to the wrong feature.** Four mechanisms, and all four are
absences rather than promises:

1. **No join key exists on the estate.** No APN, no address, no parcel id, no lease number, no lessor. A
   join is not merely forbidden, it is **unexpressible**.
2. **The id namespace cannot collide.** Every asset is `GEN-LA-####`. No real California parcel or federal
   lease identifier has that shape.
3. **No spatial join runs anywhere in the app.** The parcel and city layers are drawn; they are never
   queried against the estate. The one attribute the estate takes from a real layer — the wildfire hazard
   band — is baked at build time from the CAL FIRE polygons and is labelled on the column as *the band that
   applies at this generated location*, with `not mapped` where neither layer covers it (T16).
4. **Every identifier is dropped at ingest from the benchmark file** — `Lessor name` first and by name, then
   `Address`, `Latitude`, `Longitude`, `Lease Num`, `Location Code`, `City`, `ZipCode`, `Field Office Name`
   (T12). Only distributions and totals cross.

**Condition 4 — LABELLED GENERATED, on screen and in every export.** Five places, each an assertion in §6:
the splash body · the persistent notice bar · a `generated` column on every table row · the popup of every
asset · **the first line of every export header**, CSV, GeoJSON, PNG and PDF alike. **A build missing any one
of the five fails the gate.**

**And the rule that outranks all four: never mixed into a figure that is measured.** The generated estate and
the measured benchmark are **separate cards with separate headings**, and no arithmetic in the app combines
them. The benchmark card's first two words are *"MEASURED, AND NOT OURS"*. **No aggregate money figure is
ever computed off generated dates**, in the interface or in any export.

### 5.3 `layers.json` — the map spec

Genuine ESRI Web Map JSON. `spatialReference` 4326, `initialState.viewpoint` on the Los Angeles basin.
`baseMap` is a `WebTiledLayer` carrying the catalog's OpenStreetMap (`osm`) `templateUrl`. Five operational layers,
bottom to top:

| # | `id` | `layerType` / `source.kind` | Renderer | Notes |
|---|---|---|---|---|
| 1 | `fhsz-sra` | `ArcGISFeatureLayer` / `arcgis-feature` | `uniqueValue` on `FHSZ_Description`, **fill alpha 40/255** | 3 classes; `visibility: false` at open, on from the layer drawer |
| 2 | `fhsz-lra` | `ArcGISFeatureLayer` / `arcgis-feature` | `uniqueValue` on `FHSZ_Description`, alpha 40/255 | 4 classes including `NonWildland`; legend names the responsibility area beside the class (T16) |
| 3 | `ca-cities` | `ArcGISFeatureLayer` / `arcgis-feature` | `simple`, hairline outline, no fill | context outline; never resolves an asset to a jurisdiction |
| 4 | `la-parcels` | `ArcGISFeatureLayer` / `arcgis-feature` | `simple`, hairline outline, no fill | `definitionExpression: "Roll_Year = '2026'"`; allow-listed `fields` only; bound **read-only** because `objectIdFieldName` is null (T13) |
| 5 | `estate-all` | `GeoJSON` / `geojson` | `simple`, small muted circle, `esriSMSCircle` | **the denominator — always on, never filtered** |
| 6 | `estate-horizon` | `GeoJSON` / `geojson` | `uniqueValue` on `tenure`, `esriSMSCircle`, visual variable sizing on `rentable_sf` | **the numerator — carries the time `definitionExpression`** |

Rules that bite and are obeyed here: **`esriSMSCircle`, never `esriSMSPath`** · polygon fills at low alpha so
overlapping bands stay readable · everything reprojected to **EPSG:4326** on the way in (`outSR=4326` on
every county request, T13) · **the object-id field is read from the service, never assumed** — and on three
of the four bound services it is `null`, so they are bound read-only.

**`popupInfo`** is authored on `estate-horizon` and `estate-all` as genuine ESRI popup JSON. Its
`fieldInfos` carry the aliases of §2.2, and its first element is the **generated** notice. `la-parcels`
carries a minimal popup over its five allow-listed fields, and no popup anywhere in this app can reach a
field that does not exist in §3.

### 5.4 Registering `horizon-bar`

```jsx
import { mergeRegistry, defaultWidgetRegistry, StrataApp } from "@strata/core-map";
import { HorizonBar } from "./HorizonBar.jsx";   // ~60 lines wrapping the shipped TimeSlider

const registry = mergeRegistry(defaultWidgetRegistry, { "horizon-bar": HorizonBar });
<StrataApp config={appLayout} registry={registry} context={{ maplibregl, store, dataClient }} />
```

`HorizonBar` renders the shipped `TimeSlider` control, adds the **clock selector** of §2.8, and emits
`filterChange` on the bus with `{ layerId, where }` — the same payload `date-filter` emits, so the eleven
connections of §2.6 are identical under either the widget or its fallback. It drives the map **through the
store** and never calls the map directly.

### 5.5 The prompt script

1. `/new-app` — scaffold on the `<StrataApp>` engine, light theme, single fixed page.
2. `/create-map` — author `layers.json` with the six operational layers of §5.3, EPSG:4326, OpenStreetMap
   (`osm`) basemap pinned as the light half of the theme pair (`osm` / `osm-dark`).
3. `/symbology` — `uniqueValue` on `tenure` for `estate-horizon` with the three measured tenure hues of
   §2.5; `simple` muted for `estate-all`; `uniqueValue` at alpha 40/255 for both hazard bands.
4. `/popup` — the generated notice first, then tenure, use class, region, rentable area **with its
   measurement standard named**, event date **with its clock named**, event type, optionality, hazard band.
5. `/panel` — the table, the filter panel, the chart and the detail panel, all bound to `estate-horizon`
   except the chart, which binds `estate-all` so a selected asset's full series is available even when the
   horizon has excluded it.
6. `/timeslider` — the horizon bar over `estate-horizon` on `event_epoch_ms`, `instant` mode, monthly step,
   opening at the five-year horizon.
7. `/app` — the eleven connections of §2.6, the ThemeSpec of §2.5, the splash and the notice bar.
8. `/export` — CSV and GeoJSON from the table and PNG/PDF from the print tool, **each carrying the generated
   label and the boundary text in its header**. Not shaped as a committee packet.

---

## 6. Verify the app

**Three harnesses, because each is blind to what the next one sees.** The interaction floor is three live
connections; this design ships eleven and every one is asserted.

### 6.1 Live suite — the data contracts and the traps

Every trap in §4 becomes an assertion, so the build fails rather than drifts.

- **T1** — the QCEW header contains `annual_avg_estabs` and does **not** contain `annual_avg_estabs_count`.
- **T2** — every row with `disclosure_code == 'N'` reports `annual_avg_emplvl == 0`; **none of them
  contributes to the use-class mix**; the suppressed count is rendered, not swallowed.
- **T3** — the employment-weighted mix is computed, the establishment-weighted alternative is computed, they
  differ on the largest class by more than 25 points, and **the basis is present in the app's text**.
- **T5** — the owned/leased split reads 1,678 / 6,086 from the file, not from a constant.
- **T7** — the lease inventory yields **7,368** rows after the blank trailing block is dropped, and the
  loader **fails loudly** if the sheet's row count is used anywhere.
- **T8** — `Renewal Options Left` is coerced on read and the coercion is asserted against the one String row.
- **T9** — the roll-off predicate has a lower bound; a lease already past expiry never counts as rolling off.
- **T10 / T11** — the four benchmark horizons and the optional/contractual split reproduce the §4 figures
  exactly from the file.
- **T12** — **`Lessor name` is absent from every downstream artefact.** Assert on the parsed record, on the
  generated estate, on the table's columns and on every export payload.
- **T13** — `objectIdFieldName` is read from each service, never assumed; the parcel count is read at build
  time; every county request carries `outSR=4326`; asking above `maxRecordCount` returns
  `exceededTransferLimit: true` and the app renders the cap.
- **T14** — `SitusCity` is trimmed on read and a whitespace-only value renders as unknown, not as empty.
- **T15** — the city layer returns 483 rows with 483 distinct `CITY` + `COUNTY` pairs and no duplicates.
- **T16** — both hazard services resolve at the URLs in §4; the SRA class set has 3 members and the LRA class
  set has 4; **an asset covered by neither renders `not mapped` and never `None`**.
- **T17** — the basemap is keyless as a behaviour: **two different OpenStreetMap tiles are fetched, the way
  the app calls them, and required to differ** (the OpenFreeMap TileJSON form of this check is history).

### 6.2 Offline suite — the shipped module against a DOM and a MapLibre stub

- The estate generator is **deterministic**: the same seed produces byte-identical output twice.
- **No join key exists on any generated feature** — assert the absence of `APN`, `AIN`, `address`,
  `lease_number`, `lessor` and every case variant.
- Every `asset_id` matches `^GEN-LA-\d{4}$`, and none collides with any identifier in either published file.
- **The generated label is present in all five places** (splash, notice bar, table column, popup, export
  header). Five assertions, and a build missing one fails.
- The time `definitionExpression` **stacks** with an attribute filter rather than replacing it — assert the
  compound `where` contains both predicates.
- `estate-all` is **never** filtered by the horizon: its count is constant at 180 through a full play cycle.
- Every count rendered anywhere carries a denominator.
- The clock selector swaps the predicate's **field**, not merely its value.
- Contrast: every token in §2.5's table is recomputed from the shipped theme and asserted **>= 4.5:1 against
  both backgrounds in both modes**. The measurement is the test, not a comment.
- `responsive.small` collapses every side-by-side row; assert at 390 px.
- No `Math.random()` in the shipped bundle.

### 6.3 Browser suite — real headless Chrome

- **The signature loop, end to end.** Drag the horizon bar; the bright layer's feature count changes, the
  muted layer's does not, the indicator row recomputes, the stacked bar's two segments re-proportion, and
  the table re-titles with a new numerator and the same denominator.
- **Play works.** Press play; the horizon advances monotonically and the estate repaints on each frame.
- **Adopt and release.** Click a table row: the map flies to that asset and its popup opens. Click the same
  row again: **the selection clears and the popup closes.** Nothing is left highlighted on the map with
  nothing selected in the table.
- **Master-detail both ways.** Click an asset on the map: the chart loads *that asset's* series and the
  detail panel fills. The corresponding table row highlights.
- **The legend filters rather than fades.** Click a tenure class: the features leave via a real
  `definitionExpression`, not opacity, and are **not selectable through the gap**. Shift-click isolates;
  `Esc` clears; every row keeps `n of N`.
- **Filters stack and chip.** Apply a use class and a tenure; both chips appear with an `x`; **Clear all**
  removes both and leaves the horizon untouched.
- **Keyboard.** `L` `B` `G` `F` open and fit; arrows step the horizon; `space` plays; `Esc` closes an
  open popup first, then an open drawer, then unwinds the attribute filter and only then the horizon.
- **Panels resize** from the pointer **and** from the keyboard on a focused grip, and the map resizes with
  them.
- **One control cluster, one drawer at a time**, MapLibre's own zoom suppressed, and the basemap drawer ticks
  the basemap actually in force after a theme flip. The drawer resizes by its grip — dragged and
  arrow-keyed, clamped 260–520 px.
- **THE OPENING SCREENSHOT IS THE GATE.** Capture the first paint and confirm by eye that **the bright
  horizon layer is populated** — the app opens at the five-year horizon precisely so its own argument is
  visible on the first screen. An app has shipped in this programme that opened on the one view where its
  argument was invisible, with every non-visual test green.
- **Look at one basemap tile.** Confirm real map content, not a placeholder and not blank ground (T17).

### 6.4 The honesty gate

The build does not hand back until all of these are true on screen:

- [ ] The estate is labelled **generated** in all five places, including every export header.
- [ ] The benchmark card says **"MEASURED, AND NOT OURS"** and carries its source and its date.
- [ ] **No aggregate money figure is computed off generated dates**, anywhere.
- [ ] **No owner name and no natural person's address** appears in any layer, popup, table or export; the
      dropped field is named in the README as well as here.
- [ ] Coverage reads **1 of 58 California counties**; the other 57 render **NOT COVERED**, never empty.
- [ ] Every area figure names **ANSI/BOMA Z65.1-2024**; an area with an unknown standard renders unknown.
- [ ] The horizon bar **names its clock**, on screen and in every export.
- [ ] Both hazard responsibility areas are bound; an uncovered asset reads **`not mapped`**, never `None`.
- [ ] Every cap says so: `+N more`, `showing 1,000 of 2,432,918 in view`.
- [ ] Every filtered count keeps its denominator.
- [ ] The boundary text — **a screen, never a determination; we assemble the evidence, the valuer signs
      it; not the lease-accounting disclosure and not audit evidence** — is on screen and in every export.
- [ ] Every string in the app is **English**, and text direction is LTR throughout.
- [ ] The basemap is keyless OpenStreetMap from the catalog (`osm` / `osm-dark`), and a tile has been looked at.

---

## 7. Harvest gaps into `strata/docs/troubleshooting.md`

Six entries. Each names its target section, and each is a rule a future recipe can apply without
re-deriving it. **Add them there rather than restating them anywhere else.**

| # | Entry | Section |
|---|---|---|
| 1 | **A keyless vector-tile host can answer HTTP 200, with the correct content type, and zero bytes.** Extends the existing entry on *"keyless is a behaviour, not a URL"* with a failure mode none of its checks catch. OpenFreeMap's style names its vector source as a **TileJSON endpoint**, and the real tile template inside carries a **build stamp** — `/planet/20260830_080001_pt/{z}/{x}/{y}.pbf`. The obvious guess, `/planet/{z}/{x}/{y}.pbf`, returns **200 · `application/vnd.mapbox-vector-tile` · 0 B**: a host check passes, a status check passes, a content-type check passes, a `!key=` check passes, and **the map renders as blank ground with no console error**. **Rule: resolve the TileJSON at load, never hard-code a tile template, and run the two-tile differ test against the RESOLVED path.** Measured: 188,679 B against 235,658 B, different hashes. (§4 T17) | **§7 · Rendering and the map** |
| 2 | **A service name can be misspelled while the layer inside it is not, so the natural URL 400s.** CAL FIRE serves **`FHSALRA25_v1_All`** (FHSA) containing a layer that reports its own `name` as **`FHSZLRA25_v1_All`** (FHSZ). Building the URL from the layer name — the obvious move, and the one a catalogue entry invites — returns `{"error":{"code":400,"message":"Invalid URL"}}`, and so does every plausible correction. **Rule: enumerate the server root and read the name it publishes; never infer a service name from a layer name.** (§4 T16) | **§5 · Services and hosts** |
| 3 | **Absence in a partial-coverage layer is a jurisdiction, not a zero.** A State Responsibility Area hazard layer covers **only** State Responsibility Area, so most of an urban county has no polygon — and that means *read the Local Responsibility Area map*, **not** *no hazard*. The two layers also carry **different class vocabularies** (the local one adds `NonWildland`), so they cannot be unioned into one legend silently. **Rule: bind both halves, render `not mapped` for what neither covers, and name the responsibility area beside the class.** Reading a blank as safe is the worst error available in a hazard lane. (§4 T16) | **§2 · Counting and paging** |
| 4 | **A published aggregate's documented field name may not be the field name it serves.** The BLS QCEW annual CSV layout names `annual_avg_estabs_count`; the API returns **`annual_avg_estabs`**. **Rule: a field name may not enter a design until a response has shown it — and that includes a bulk file's own published layout.** A build that trusts the documentation gets a `KeyError` at best and a silent zero at worst. (§4 T1) | **§3 · Field semantics** |
| 5 | **A suppression flag can zero one column and leave another intact, and the zero looks like a measurement.** Every one of QCEW's **221 suppressed rows reports employment as `0`** while still publishing an establishment count; at six-digit industry detail the suppressed share is **14.4 %**, concentrated exactly where an industry has few enough employers to be identifiable. Same class as the `-999` and `-666666666` sentinels already catalogued, but harder to spot because the sentinel *is* a plausible value. **Rule: read the disclosure flag, exclude the cell, render the suppression. Never impute across it, and never let a suppressed zero into a mean, a share or a mix.** (§4 T2) | **§3 · Field semantics** |
| 6 | **A spreadsheet is a service with worse manners — probe it the same way.** One published inventory carried **148 completely blank trailing rows** inside its row count (a 2.0 % overstatement of the population), **one String among 7,367 Integers** in a numeric column, and **235 rows already past the date the column is used to filter on**. **Rule: apply the full seven-step probe to a bulk file exactly as to a service — count the real rows, check the types row by row rather than from the header, look for duplicates and sentinels, and give every date predicate a lower bound as well as an upper one.** (§4 T7, T8, T9) | **§9 · Suites and verification** |

**And one finding that is a design rule rather than a trap, for the same file.** *The same published table can
support two defensible readings that differ by 2.1× on the largest class.* QCEW establishment counts are
dominated by a sector whose registrations are individual practitioners rather than occupied floorspace — 50.3 %
of a county's private establishments at 2.9 employees each — so an establishment-weighted mix and an
employment-weighted mix of the same table disagree 54.8 % against 26.4 %. **Rule: where a published table
supports more than one weighting, pick one, print which you picked, and print the alternative beside it.**
Neither is wrong; a figure that does not say which one it is, is. (§4 T3) — **§3 · Field semantics**

**One gap in the platform, recorded rather than worked around.** `@strata/core-map` ships a `TimeSlider`
control with play, step, and `instant`/`window` modes, and a `TimeSeries` chart — **and neither is registered
as an `AppLayout` widget type**, so a declarative time-player application cannot be authored from the registry
alone. The registry's `date-filter` is a calendar picker with no play, no step and no clock selector. This
recipe closes the gap app-locally under the freestyle charter (§2.8, §5.4), with `date-filter` named as the
shipped fallback so the design ships either way. **If a second recipe registers the same wrapper, promote
`horizon-bar` into the registry** and follow the reference-docs update matrix: code first, then the component
manifest row, then the three reference docs, then a Vitest case, and keep the docs-reconcile suite green.

---

## 8. Sources

**Standards and statutes — the frame the answer is argued in.**

- IFRS 16 *Leases*, IFRS Foundation — the right-of-use asset and lease liability; **paragraph 18** on the
  lease term (the non-cancellable period plus optional periods where exercise is reasonably certain), with
  **B37** on economic incentive. *The reason the horizon bar must name its clock.*
- ASC 842 *Leases*, FASB — the maturity analysis of lease liabilities: each of the first five years
  individually plus a thereafter total, operating and finance shown separately. *The disclosure this app has
  the shape of and is not.*
- GASB 87 *Leases* — the same obligation for a public occupier; effective for fiscal years beginning after
  15 June 2021.
- **California Revenue and Taxation Code section 61(c)** — a leasehold of 35 years or more **including
  renewal options** is a change in ownership; so is the termination of one whose original term was 35 years
  or more. *The second clock, and it disagrees with the first.* Measured at **0.23 %** of a real published
  estate (§4 T12) — which is why it is a labelled column, never a headline.
- ISO 55000:2024 and ISO 55001:2024 *Asset management* — the frame under which an owned freehold and a
  leased floor are two rows of one register.
- **American Planning Association, Land-Based Classification Standards**, ownership dimension — codes
  **1000** (private, no constraints), **3000** (limited restrictions, lease and tenancy arrangements) and
  **4000** (public restrictions). *The tenure axis is a published classification, not three invented words.*
- **ANSI/BOMA Z65.1-2024 *Office Buildings***, and IPMS for Office Buildings. *Every area figure in this app
  names its measurement standard; two areas measured to different standards are not comparable at all.*
- RICS *Valuation — Global Standards* (the Red Book) with International Valuation Standards, current global
  edition effective 31 January 2025. *Named as the boundary: we assemble the evidence, the valuer signs it.*

**Data — every one probed in §4, keyless, anonymous, and bulk wherever it matters.**

- **US Bureau of Labor Statistics, Quarterly Census of Employment and Wages**, Los Angeles County 2024
  annual — `https://data.bls.gov/cew/data/api/2024/a/area/06037.csv`. Retrieved 2026-09-07. US federal
  public domain. Traps T1–T4.
- **US General Services Administration, Current Lease Inventory, August 2026** —
  `https://www.gsa.gov/system/files/August-2026-External.xlsx`, reached from the leasing overview page the
  data.gov *Current Lease Inventory* record points at. Retrieved 2026-09-07. US federal public domain.
  **This is the file §1 left for §4 to resolve, and it is resolved.** Traps T7–T12.
- **US General Services Administration, Inventory of Owned and Leased Properties**, buildings and leases,
  2026-08-28 edition, via data.gov. Creative Commons Zero 1.0. Traps T5, T6.
- **County of Los Angeles, parcels and assessment roll** —
  `https://public.gis.lacounty.gov/public/rest/services/LACounty_Cache/LACounty_Parcel/MapServer/0`.
  2,432,918 parcels on 2026-09-07. `copyrightText` empty; a county public service, no terms asserted.
  Traps T13, T14.
- **California incorporated city boundaries** —
  `https://services1.arcgis.com/jUJYIo9tSA7EHvfZ/arcgis/rest/services/California_Incorporated_City_Boundaries/FeatureServer/0`.
  483 cities on 2026-09-07; `copyrightText` reads *Board of Equalization*. Trap T15.
- **CAL FIRE Fire Hazard Severity Zones** — State Responsibility Area `FHSZSRA_23_3` (18,423) and Local
  Responsibility Area `FHSALRA25_v1_All` (9,752), same server. Trap T16.
- **OpenStreetMap / OpenStreetMap Dark** (`osm` / `osm-dark`, the `@strata/map-controls` catalog),
  OpenStreetMap contributors under ODbL, keyless — `https://tile.openstreetmap.org/{z}/{x}/{y}.png`. Trap T17.
  *(Researched as OpenFreeMap Positron / Dark, which is no longer offered.)*

**Named as the incumbent and as an optional customer-supplied input, and never shipped, mirrored or used to
derive a shipped figure:** CoStar · LightBox · Regrid · ATTOM · Reonomy · Placer.ai · SafeGraph/Advan ·
Foursquare. **Answering an anonymous HTTP request is not a licence.**

**Recorded as unreachable rather than as absent** — a negative result that is stated is a finding:
`https://catalog.data.gov/api/3/action/package_search` returns HTTP 404 to a server-side call, so data.gov
datasets were resolved from their HTML pages instead; the *Current Lease Inventory* record's only resource
resolves to a landing page rather than a file, which is why §4 had to follow it to the monthly files.
