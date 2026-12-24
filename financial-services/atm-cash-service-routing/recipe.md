# Recipe — ATM Cash & Service Routing (Financial Services)

> **State: Researched — buildable.** §1 is page-verified, §3 and §4 are curl-verified against live
> services, and every number on screen is reproducible from §4.

**Template:** `time-player`. The template's own silhouette is written out in §2.1 — a builder never needs
to look the id up.

**Published brief** — verbatim from [tabaqat.net/solutions/financial-services](https://tabaqat.net/solutions/financial-services),
read 2026-08-13:

> **ATM Cash & Service Routing** · Status: **Soon**
> "Where cash and service runs go, and what they cost by route"
> Standard: **Operations planning**

§1.0b replaces that placeholder "standard" with three real, citable obligations.

> **Scope (honest).** Cash levels, run schedules, CIT contracts and service costs are proprietary and, for
> cash-in-transit, **security-sensitive** — a public map of when and where cash moves is a hazard, so this
> app is **on-prem behind the perimeter/SSO**, never public, and no run schedule reaches an unauthenticated
> surface. Template data for those lanes is **generated, seeded and labelled**. **Read-only** — committing a
> plan needs a writable authenticated ESRI backend; the app degrades to propose-only elsewhere.
>
> **The routing question, settled before §2 begins.** **This app computes no route and uses no road
> network.** Distance between stops is **geodesic straight-line, labelled *"straight-line distance — not
> driven distance"* on screen and in every export**; the run draws as **numbered stops with straight
> connectors**; nothing anywhere is labelled *optimal* and the app never reorders a stop. §4.5 measures what
> that simplification costs — **×1.255 on a real 24-leg San Diego run** — and the app prints that factor
> rather than hiding behind the disclaimer. A self-hosted routing engine inside the customer's perimeter is
> a **named optional upgrade** that swaps straight-line for driven distance and changes the label with it.
>
> **English only.** The app ships **one language**. No `lang-switch`, no second `I18nProvider` locale, no
> RTL mirroring, no bilingual field alias, popup label, legend label, KPI caption, chip, export header or
> PDF string. Text direction is LTR throughout.

**The category boundaries this design is built inside**, restated in this recipe's own words and checked in
§6: an **analytics layer over the customer's own contract and its own cash data, never a system of record**
· **on-prem behind the customer's perimeter and SSO — no keyed provider, and no external call the app cannot
make from inside a bank's network** · **distance, not true drive-time** — every proximity figure is a
labelled straight-line measurement unless a self-hosted routing engine is named in the deployment ·
**near-real-time by refresh, not streaming** · **no per-feature write path, and team-level views only** — no
per-user row entitlements until the auth/editing release · **templates ship synthetic data, seeded and
labelled on screen**, never mixed into a figure that is measured.

---
## 1. Study

*Researched 2026-08-30, and this pass replaces an earlier one. Every product claim below was read on the
vendor's own page, in the survey or report it comes from, or in the regulator's own text, on that date;
where a page could not be read, that is said so. Figures are quoted, not inferred. **Three findings from the
earlier pass did not survive re-verification and are corrected in place, each marked ⚠ — they narrow this
app's differentiator, and the narrowed version is the one the design must be built on.***

### 1.0 The one business question

> **What does a cash run cost per delivered unit — and is an extra stop cheaper than the emergency run it
> prevents?**

**The decision it drives.** Change the replenishment **policy**, or renegotiate the **carrier tariff**. Not
*is today's run right* — that is a different decision, taken by a different person against a different
clock, and it is deliberately not this app's (see §1.1). This app is read at policy review and at contract
renewal: monthly, quarterly, or the week before the cash-in-transit contract is re-let. Its output is an
argument about money — *this service level costs this much per delivered unit, and here is the cheaper mix*
— not a morning's dispatch pack.

**Why the question is worth an app at all — and why the buyer cannot answer it today.** Cash handling is the
largest controllable line in running an ATM estate, the buyer says so, and the buyer does not measure it
independently. The industry's own survey of the problem — *ATM Total Cost of Ownership Guide*, Networld
Media Group, sponsored by Fiserv, **"over 325 financial institutions, IADs and other ATM providers from
across the US, Europe, Latin America, Africa, and Asia Pacific"** (PDF read in full 2026-08-30) — found that
**"Three quarters (74 percent) of respondents identified 'transportation and cash-handling costs' as the
biggest challenge, followed by 63 percent identifying 'ATM out of cash'"**, and that **"CIT, cash management
and hardware were indicated as the most common ATM network cost components for ATM deployers, accounting for
over 20 percent of their total costs."**

The same survey finds the measurement absent, and says so in its own voice: **"Around a third of ATM
deployers don't create internal KPIs, as they rely on the ones set by vendors' monitoring solutions and are
dependent on vendors to accurately report their own performance against contracted service levels.
Surprisingly, close to 20 percent of ATM owners either don't know, or don't utilize any reporting."** The
split behind that sentence is **48 percent** *"Vendor creates KPIs and/or reports periodically"*, **34
percent** *"Monitoring solution provides independent KPIs, exceptions and performance metrics"*, **19
percent** *"I don't know/I don't have any reporting."* Asked which cash-management KPIs they use at all,
**47 percent** answered *out of cash / cash availability* and only **32 percent** answered *costs*;
**14 percent** of those who had outsourced cash management use **no KPI at all** to manage the vendor's
performance. And **62 percent** have outsourced ATM cash management outright — *"the top response"* to the
outsourcing question.

Read those halves together and the brief writes itself: **the cost the estate owner names as its biggest
problem is the one it has handed to the counterparty to score.** (The guide is dated **2017**. It is quoted
here as the industry's own measurement of its own practice — a statement about how deployers manage, not a
current market share — and where its economics have since moved, that is treated below as a finding rather
than glossed.)

**And the money is real and badly bounded.** A credit-union ATM cost breakdown published **2025-01-24**
itemises **"Cash management – Armored carrier fees for cash replenishment/deposit pickups ($50 – $1,500 per
month)"**, and lists as a separate line **"Ongoing 'Out of Scope' fees from the ATM maintenance provider
and/or emergency cash fees from the armored car provider."** A fleet-level breakdown published
**2026-05-12** puts armored courier and cash management at **$400,000 – $1,300,000 over ten years for a
15-ATM fleet** — **$2,667 – $8,667 per ATM per year, a 3.25× spread on one line item** — and states that
what is not in the budget is precisely what is not measured: **"Everything else is either spread across
other budgets, written off as one-off events, or never measured at all,"** with true ownership cost running
**two to three times** the initial projection. **The spread is the product.** Nobody publishes where inside a
3.25× band a given estate actually sits, because that answer is a function of one bank's contract and one
bank's run programme.

### 1.0a The market — page-verified

Everything in this section was opened 2026-08-30. It is written in two halves because the obvious
comparables and the real ones are different sets of companies.

**Half one: the adjacent categories, and they do not touch this problem.** Bank-network location
intelligence and physical-risk analytics are the two product families a buyer would naturally place beside a
mapped bank-estate app. Neither addresses cash logistics.

- **Kalibrate** (`kalibrate.com/industries/financial-services/`) sells **branch network optimization
  consulting**, predictive models for consolidation and overlap, whitespace analysis and M&A network
  assessment. **No mention of cash, cash-in-transit, ATM replenishment, servicing cost, armoured carriers,
  route cost or tariff anywhere on the page.** Not a comparable.
- **Buxton no longer exists as a brand.** `buxtonco.com` redirects (**HTTP 301**) to Audiense, whose page
  states *"The Buxton location intelligence platform is now part of Audiense"* and sells site selection and
  foot traffic for healthcare, restaurants, hospitality and retail. **Banks are not named; cash is not
  mentioned.** Not a comparable.
- **Placer.ai** offers a *"Finance"* solution described as *"Inform investment strategies with critical
  industry insights"* — foot-traffic and location analytics. **No cash, ATM replenishment, cash-in-transit,
  armoured carriers or cost per run.** Not a comparable.
- **The physical-risk family is a different product category entirely.** Climate X, Jupiter Intelligence,
  XDI, Moody's (which absorbed Cape Analytics, announced 2025-01-13), HazardHub and ZestyAI all sell hazard
  scores, loss-cost analytics and resilience modelling against physical assets. **None mentions cash
  logistics, ATM servicing, cash-in-transit, estate operating cost or run economics.** CRA/FFIEC tooling
  (Kadince; GeoDataVision on Caliper's Maptitude) maps assessment areas and census-tract demographics for a
  different obligation. None is a comparable here.
- **The general-purpose GIS answer is also not it.** Esri's banking overview page (read 2026-08-30) covers
  customer insight, branch network optimization and portfolio management, with **no mention of ATM operating
  cost, cash-in-transit, replenishment, carrier contracts or cost per run.** The obvious adjacent
  instrument — a vehicle-routing solver — plans the truck's day; **the money in this problem is not in the
  road, it is in the rate card.**

**Half two: the real incumbent set, which is large, mature, and built on the other side of the invoice.**

| Product | What it claims, verbatim (read 2026-08-30) | What it does not do |
|---|---|---|
| **Sesami — SES Cash Cycle Optimizer** (the former **Planfocus CCO**; `planfocus.com` now **301**s into `sesami.io`) | **"25% Reduction Of Typical Inventory Holding Costs"** · **"25% Proven Reduction Of CIT Costs"** · **"50% Reduced Cash Holdings And Improved Process"** · *"minimum spending for logistics, cash processing and cash holdings, while always ensuring cash availability"* | **No carrier tariff or rate card, no cost per stop, no cost per delivered unit, no invoice-against-contract reconciliation, no map.** The two cost sides appear as two vendor percentages, never as one priced comparison the buyer can audit |
| **Morphis — MorphisCM** (sold to *"manufacturers, transaction processors and owner operators"* as well as *"Financial Institutions"* and *"Cash-in-Transit"* companies) | **"Morphis® exclusive Reverse Vendor Invoice™ tool reduces or eliminates billing errors and statement reconciliation time, while simultaneously ensuring SLA compliance by constantly monitoring and comparing vendor activity to the underlying contract"** · *"detailed contract terms and scanned contract images for both customers and vendors"* · *"Analytical reporting to ensure optimization of the cost of providing ATM currency against service-level commitments"* | **No cost per stop, no cost per delivered unit, no rate-card model exposed as a scenario surface, no cost of cash at a stated rate, and no map or geographic display.** It checks the bill that arrived; it does not price the plan that has not been ordered yet |
| **NCR Atleos — Cash Management** | *"Cash management can apply over 200 user-adjustable variables to its modeling engine"* · *"substantial financial savings by eliminating unnecessary replenishment operations"* | **No cost per run, no carrier tariff or rate card, no invoice reconciliation, no cost per delivered unit, no cash-holding cost, no map, and no quantified savings figure on the page** |
| **Diebold Nixdorf — Vynamic Cash Management** | **"a minimum savings of 15%"** from current cash costs · **"a tangible savings between 15-20% of external CIT costs can be realized"** | **No map, no cost per run, no carrier tariff or rate-card modelling, no invoice reconciliation against a contract** |
| **Auriga — WWS Cash Management** | **"reduction in the cost of cash management of 10 to 25%"** · reduced holdings at cashpoints, lower insurance cost, *"diminished cash-in-transit expenses"* | **No tariff or rate card, no cost per stop, no cost per delivered unit, no invoice reconciliation, no map** |
| **CMS Analytics** (US banks page) | Cash Forecasting **"reduces cash balances by 30% and cash costs by 25-30%"** · multi-denomination strategy **"saves up to 30% in cash management costs"** · **Libra** *"automated cash & ATM reconciliation tool"* at **"up to 95%"** auto-reconciliation · consulting **Cash Operations Audits** | Reconciles **cash and ATM records**, not **carrier invoices against a tariff**. **No rate card, no cost per stop, no cost per delivered unit, no cash-holding rate, no map.** The audit is an **engagement**, not a standing surface |
| **CashPilot** | *"AI-powered Enterprise Physical Cash Management Software"* across **16 named modules** including *Cash-In-Transit*, *Cash & Account Reconciliation*, *Analytics* and *MIS* | Across all sixteen modules the page carries **no cost or pricing claim at all** — no tariff, no cost per stop, no cost per delivered unit, no invoice-against-contract reconciliation, no map |
| **Cash Management.iQ** | *"Predict ATM cash shortages or overflows and **view cash points on a map with status updates**"* · *"Optimize routes, reducing the time and resources required for collections"* · **"The percentage of unscheduled cash collections decreases by 30%"** · cost *factors* listed: *"Insurance cost for storage and transportation; CIT service cost; Cash rent cost; Banking fees"* | **The one map in this set — and it is a status and tracking map, not a cost map.** Cost appears as named factors, never as a computed per-stop or per-delivered-unit figure; no rate card; no invoice reconciliation |
| **Brink's AMS** | *"The frequency of cash replenishment runs is the primary factor behind CIT costs"*; emergency replenishments incur *"substantial costs"* and *"premium service fees"*; cites **"cash management accounts for up to 10% of banks' operating costs"** and that *"About 30% of survey respondents named cash forecasting technology as a key strategy"* | Does not state that cost per stop or per delivery is reported to the customer. **Brink's is both the carrier and the optimiser** — the platform and *"our centralized CIT scheduling and logistics network"* are the same company |
| **NamSys — Cirreon CIT** | SaaS for *"banks and armored carriers"*: barcode track-and-trace, routing and real-time fleet services; monitor the **GPS location of each truck** and *"add, cancel or reorder stops from the depot"*, on Google Maps | **Carrier-side dispatch.** It plans and tracks the truck; it neither prices the run against a contract nor reconciles an invoice |
| **G+D — CIT management software** | Sold explicitly to **"cash-in-transit companies"** so they *"operate with higher margins and deliver increased customer satisfaction"*; real-time stock *"per site, owner, and denomination"* to *"plan and manage transport routes more effectively"* | The margin being optimised is **the carrier's**, not the bank's. No tariff, no per-run price to the customer |
| **Morphis — MorphisACM** | Contract management capturing *"the deliverables and details of each contract"* with customers and vendors; *"billing by SLA"*; *"automated routing and scheduling of deliveries"* | Sold to **armoured-car / CIT operators** for their own business management. Same family as MorphisCM, opposite side of the invoice |

**The finding, in three parts — and part two is a correction.**

1. **Every cash-management incumbent optimises the *order* — how much cash, and when — and prices its own
   value as a percentage of the customer's total.** 15%; 15–20% of external CIT cost; 10–25%; 25% of holding
   cost and 25% of CIT cost; 25–30% of cash cost with 30% off balances. That is a **vendor's claim about its
   own software**, not the **buyer's arithmetic about its own contract**, and the two are not substitutes:
   **a percentage off an unmeasured base is unfalsifiable**, and §1.0's evidence is that the base is in fact
   unmeasured by roughly a third to a half of the buyers who own it.

2. ⚠ **Correction — buyer-side invoice-against-contract checking DOES exist as a product, and the earlier
   claim that it existed only as a consultant's engagement was wrong.** **Morphis's Reverse Vendor
   Invoice™** *"reduces or eliminates billing errors and statement reconciliation time, while simultaneously
   ensuring SLA compliance by constantly monitoring and comparing vendor activity to the underlying
   contract"* — that is exactly the buyer-side check, shipped, with contract terms and scanned contract
   images held in the product. **CMS Analytics** adds Libra (up to 95% auto-reconciliation) and a Cash
   Operations Audit practice. **Consequence, and it is binding on §2: this app may not claim that checking
   the carrier's bill is novel.** What remains unserved is narrower and must be stated narrowly — see §1.0e.

3. **The per-run cost model in this market is still overwhelmingly on the carrier's side of the invoice.**
   G+D sells margin to CIT companies; MorphisACM manages the carrier's contracts and bills by SLA; NamSys
   plans, reorders and tracks the truck. The unit economics of a cash run are well understood **by the party
   billing for it.** On the paying side the surfaces that exist look **backward at invoices already issued**
   (Morphis, Libra) or **inward at order quantities** (every forecaster). Nothing read here lets the bank
   **price an alternative plan it has not yet ordered, on its own tariff, against the emergency run that plan
   avoids.**

**The one piece of independent evidence that the buyer-side method pays.** McKinsey (*"A new frontier for
transforming nonpersonnel cost management in banking"*, September 2021) records a bank that *"analyzed the
annual number of cash-transfer trips per ATM in relation to the ATM-specific cash stock balance"* and *"ran
simulations to find the optimal cash stock balance for every ATM cluster (rather than a single blanket
balance threshold)"*; the resulting balance *"reduced the amount of money in stock and the total number of
shipments of cash to ATMs, resulting in 14 percent savings on cash-in-transit costs."* **No vendor product is
named in that account — it is the bank's own analysis, on trips-per-site against stock balance, which is
precisely this app's protagonist.**

**And the tariff itself is de-linking from distance.** Cash-logistics market analysis (Mordor Intelligence,
read 2026-08-30) puts the market at **USD 28.57 billion in 2025**, with **North America at 29.97% of global
value**, medium concentration across **Brink's, Loomis, GardaWorld, Prosegur Cash and CMS Info Systems**, and
providers *"transitioning from distance-based pricing structures to transaction-centric billing models,
bundling physical transport with digital analytics and monitoring into long-term integrated contracts."*
(Other firms put the North America share at 32–35%; the figure quoted is the one actually read.) Three
consequences, all binding on §2: **a cost model built on distance prices a contract a growing share of the
market no longer writes**; **bundling makes the per-unit number harder to see exactly when the buyer most
needs it**; and a market moving to *"comprehensive solutions"* over *"per-mile charges"* is a market in which
**the unit price is no longer legible on its own.**

### 1.0b The rules and obligations that decide it

The published catalogue records this solution's *"standard"* as **operations planning** — a category of work
rather than a standard. Three real, citable obligations replace it, and they are what make the arithmetic
non-obvious rather than a spreadsheet.

1. **The Federal Reserve Currency Recirculation Policy — the cross-shipping fee, and it is geographic.** In
   the Federal Reserve's own words: **"Cross-shipping occurs when a DI deposits fit currency and orders the
   same denomination within the same business week (Monday–Friday) and within the same Federal Reserve zone
   or sub-zone."** Fees are assessed **"only in the $10 and $20 denominations"**, above a de minimis of
   **"the first 875 bundles of combined $10s and $20s that an institution cross-ships in a given Federal
   Reserve Bank zone or sub-zone each quarter"** — and **"Any unused exemption expires at the end of the
   quarter and is not transferable."** The **FedCash Services fee schedule effective 1 January 2026** prices
   cross-shipping, the cross-shipping adjustment fee and the circumvention fee each at **$8.00 per bundle**
   (billing codes 63031 / 63032 / 63035, and 63033 / 63034 / 63036 for Phoenix), with the note that **"The
   fees shown below will not be reflected until April 2026 billing statements."** The same schedule prices
   Uniform Cash Access Policy access beyond the free service level at **$35** per order or deposit (codes
   63705 / 63706).

   **The geography is the point.** **"The Federal Reserve monitors order and deposit activity for sub-zones
   separately from order and deposit activity in the rest of the Federal Reserve Bank zone."** The designated
   sub-zones, as published on the Currency Recirculation Policy page read 2026-08-30, are **Albuquerque,
   Anchorage, Central Florida, Charleston, Columbus, Grand Rapids, Honolulu, Indianapolis, Las Vegas,
   Raleigh-Durham-Chapel Hill, San Diego and McAllen-Edinburg-Mission (South Texas)** — **twelve**, and
   ⚠ **a correction: the earlier pass listed eleven and omitted Charleston.** **California is therefore
   split: San Diego carries its own quarterly 875-bundle allowance, assessed separately from the rest of the
   state's activity.** That is a **priced cost boundary drawn on a map, resident in the build market, keyed
   to a calendar week** — and **not one product read in §1.0a surfaces it at all.** The companion **Custodial
   Inventory** programme — currency the institution physically holds *"within their secured facility"* but
   which sits on a Reserve Bank's books, and into which **"only $10s and $20s are allowed"** — is the
   sanctioned way around it, and it changes the economics of *holding* cash rather than of *moving* it.

2. **The carrier contract.** Per-stop, per-bag, per-route and value-based pricing, plus contract-based
   discounts and surcharges, plus separately billed out-of-scope and emergency fees — and, increasingly, a
   per-transaction term as billing moves off distance. This is the only "standard" that actually decides the
   number; it is written per customer; **making it legible is the app's entire job.**

3. **California armoured-car licensing — because self-carry is a real, priceable option.** A privately owned
   armoured car may be operated on California highways only under a licence issued by the **CHP** (Vehicle
   Code §2501 et seq., implemented at **13 CCR §1111**), each application accompanied by a list of vehicles
   identified **"by year model, make, vehicle identification number, and license plate number"** and **"one
   acceptable fingerprint card for each applicant owner, partner, officer, director and controlling
   shareholder"**; the licence **expires one year from the date of issue**, is renewable only **within the
   30-day period before expiration**, and **"Any license expired over 30 days is no longer renewable and
   shall be canceled."** The eligibility list is the commercially interesting part: it runs to **"persons or
   firms regularly hired to transport money or other valuables that require special security"** *and* to
   **"financial institutions."** **Self-carry versus outsourced CIT is a licensable option in this market,
   not a hypothetical** — so the cost model must be able to *price* it rather than assume it away.

### 1.0c The honest scope

**What it is.** An **analytics layer over the bank's own contract and its own cash data** — never a system of
record, never a dispatch system, never authoritative over the carrier's operational schedule.

**Deployment.** On-prem, behind the customer's perimeter and SSO. No keyed third-party provider, and no
external call the app cannot make from inside a bank's network. In this category that is the entry ticket,
not a footnote.

**No routing, and this is settled.** **The app computes no route and uses no road network.** Distance between
stops is **geodesic straight-line, labelled *"straight-line distance — not driven distance"* on screen and in
every export.** The run is drawn as **numbered stops with straight connectors — explicitly not a road path.**
**Nothing anywhere is labelled *optimal*, and the app never reorders a stop.** Three independent reasons, any
one sufficient. The category's published boundary is *distance, not true drive-time*. A public routing
service would transmit the customer's stop sequence — **where cash will be, and when** — to a third party,
which here is a security finding, not a rate-limit inconvenience. And the research above shows the money is
expressed in per-stop, per-bag and per-transaction terms that need no road network at all: with billing
**"transitioning from distance-based pricing structures to transaction-centric billing models"**, a router
would be optimising the term the tariff is retiring. A self-hosted routing engine inside the perimeter
survives **only** as a named optional upgrade that swaps straight-line for driven distance **and changes the
label with it**. §4.5 measures what the simplification costs on a real 24-leg run, and the app prints that
factor rather than hiding behind the disclaimer.

**Data — and the estate is offices, not ATMs.** There is **no federal public register of ATM locations in the
United States**; ATM location data is commercial (a card network's own member-supplied locator claiming
415,000+ machines, and paid record sets in the 150k–420k range). Two public exceptions exist and **neither is
in the build market** — New York State publishes bank-owned ATM locations, and the District of Columbia has
captured most of its banking ATM locations; **California publishes no equivalent.** The public, citable
substrate is therefore the **branch/office estate**: the FDIC BankFind locations API, re-probed
**2026-08-30** (note the endpoint has moved to `api.fdic.gov/banks/locations`; the old host now returns
**301**), returns **5,544 California offices in total, of which 5,382 are full-service physical**
(`SERVTYPE` 11 / 12 / 13 — **5,212** brick-and-mortar, **165** retail, **5** cyber). That is **identical to
the 2026-08-26 probe**, and two fewer than the 5,384 of 5,550 at the 2026-08-14 index: **the estate is
stable, not shrinking**, and no argument in this recipe may lean on it contracting. Note also that
*full-service physical* is a **three-code definition, not `SERVTYPE:11` alone** — the single-code filter
returns 5,212 and understates the estate by 170. **Cash telemetry, run schedules and the tariff are
proprietary — synthetic and seeded**, carrying a persistent on-screen notice: *"Illustrative tariff —
structure only, not any carrier's rates."* Run schedules are additionally **security-sensitive**: a map of
when and where cash moves is a hazard, so no schedule and no run history reaches an unauthenticated surface,
and nothing about the run is exportable outside the perimeter. The estate is measured; everything hung on it
is not; **the join must never blur that on screen.**

**Read-only.** Committing a plan needs a writable, authenticated ESRI backend; without one the app is
**propose-only** and says so. An ETA either includes modelled service time at each stop or **states that it
excludes it** — an ETA silent about dwell is fiction.

**Out of scope, recorded as findings rather than designed for.**

- **(a) Arabic / RTL.** There is a genuine Arabic-speaking cash-operations audience in the Gulf market, and
  this study records it as a finding. **This app ships an English-only surface** — no Arabic text, no RTL
  layout, no language switcher, no bilingual field alias, popup label, legend label, KPI caption, chip,
  export header or PDF string; text direction is LTR throughout. Whether the catalogue gains a second
  bilingual app is a decision recorded here, not taken inside a design study.
- **(b) Multi-stop sequencing** — no optimiser, heuristic or otherwise.
- **(c) Cash recycling.** The industry survey found **42 percent** use cash-recycling technology and **58
  percent** do not — *"Almost 60 percent of cash managers don't utilize cash-recycling technology, which
  means their need for daily monitoring and replenishment is higher."* Where recycling is in use it collapses
  deposits and withdrawals into a single term and changes run economics materially. **The model prices a
  replenish-and-collect estate and says so on screen**; recycling is a named future term, not a silent
  assumption.
- **(d) Custodial Inventory as a modelled lever** — cited in §1.0b as the sanctioned route around
  cross-shipping, but it is a *holding* decision, not a *moving* one. The app does not price the vault.
- **(e) Per-user row-level entitlements** — team-level views only until the auth release.
- **(f) Streaming telemetry** — freshness is by refresh, never a streaming claim.
- **(g) Carrier-side dispatch** — fleet assignment, crew rostering, GPS truck tracking and liability transfer
  are the carrier's product. This app sits on the paying side of the invoice and stays there.

### 1.0d The buyer of record, and the honest market mismatch

**Buyer of record: the head of ATM operations at a bank**, joined at renewal by whoever owns the CIT
relationship and signs the tariff. The person who opens the app is the **cash planner**; the person who acts
on it is whoever can change the service level or reopen the contract. Design against *the person who has to
justify the cash-logistics line in next year's budget*, not the person on shift. The survey evidence in §1.0
sharpens the pitch: this buyer has already told the industry that transportation and cash-handling cost is
its biggest challenge, and has simultaneously outsourced both the work (62 percent) and the scorecard (48
percent take the vendor's KPIs; 19 percent have none at all).

**The mismatch, stated plainly. The verified market for this build is US-California — that is where the data
is verifiable, not where the buyer is.** Every obligation in §1.0b resolves cleanly in California: the
recirculation fee, with the San Diego sub-zone boundary drawn *inside* the state; the 2026 FedCash schedule;
CHP armoured-car licensing under 13 CCR §1111; and a public office estate that can be probed live. **The
named US prospect footprint for this category is Maryland; the primary targeted market is Saudi Arabia and
the wider Gulf.** Neither is what this build's data substrate speaks to. Concretely: **the Fed cross-shipping
rule has no Saudi analogue**, CHP licensing is California-only, and a Maryland estate is a different
footprint from a California one — **and the sub-zone device that carries this app's sharpest number exists in
neither of those markets.** So this is **a demonstrable build in a market we can verify, not a delivery to a
named account**, and nothing in the recipe may let a California data story imply a California pipeline. What
ports across markets is the **shape** — tariff terms, stops, holding cost, emergency premium, and zone-style
geographic surcharges wherever a central bank draws them. What does not port is **every number cited in
§1.0b**.

**Market weather, and it is not neutral.** The Federal Reserve's **2026 Diary of Consumer Payment Choice**
(published 11 May 2026) reports consumers making **an average of 47 payments per month**, of which **cash
accounted for an average of six payments per month, representing 14% of total payments** — *"For about 1 in 7
payments, consumers still pay with cash."* **"Four out of five consumers used cash in the last 30 days"**,
**"90% plan to continue using cash in the future"**, cash remained **"the third-most-used payment instrument
among consumers for the sixth year"**, and **"U.S. consumers' preferences for in-person payment methods have
stabilized."** (⚠ **Correction:** the earlier pass called cash *"the third-most-preferred payment instrument
at 16%"*. The release read this pass says third-most-**used**, and gives in-person preference figures of
**40% debit and 38% credit**; the 16% preference figure is not carried forward.) Flattening-but-lower cash
use does not retire this app's question; it **sharpens** it. The estate still has to be served, the tariff
still has minimum charges, and a shrinking transaction base spread over the same fixed run programme is
precisely how **cost per delivered unit rises while total cost looks flat.** And the denominator is the only
side that moves: the California estate measured **5,382 full-service physical offices on 2026-08-30,
unchanged from 2026-08-26** — flat — so the run programme it has to serve is not shrinking to meet the
falling transaction base. **Fewer transactions over the same number of served sites is the whole
mechanism**, and it is invisible in a total. That is the number this app exists to show.

### 1.0e The number that would be new

⚠ **This section is narrower than the earlier pass, because two of that pass's claims did not survive
re-verification.** Buyer-side invoice-against-contract checking exists (Morphis; CMS Analytics' Libra), and
the holding-cost-against-transport-cost trade already sits inside at least one optimiser (Sesami/Planfocus
CCO advertises **25% off inventory holding costs** and **25% off CIT costs** side by side). **Neither the
existence of the check nor the existence of the trade may be claimed as new.** What survives is the
following, and it survives because it was looked for on every page in §1.0a and found on none.

> **Cost per delivered unit, and the cost of the emergency run it avoids, as one two-sided comparison the
> buyer can audit — priced from the buyer's own tariff, at a carrying rate the buyer states and can change,
> over an estate whose Federal Reserve zone geography is on the map.**

Four things must be true at once for that sentence to be new, and **no product read here makes more than two
of them true**:

1. **It is the buyer's arithmetic, not a vendor percentage.** Every incumbent publishes a saving on an
   unmeasured total — 15%; 15–20%; 10–25%; 25% + 25%; 25–30%. This app publishes a **currency figure per
   delivered unit with the tariff terms visible behind it.** A percentage cannot be checked; a rate card can.
2. **It prices a plan that has not been ordered.** The buyer-side products that exist look at bills already
   issued (*"comparing vendor activity to the underlying contract"*) or at order quantities. **The planner's
   real question is prospective: is this extra stop cheaper than the emergency delivery it prevents?** That
   needs both numbers **on one card, from the same tariff, at the same moment** — the proposed plan and the
   committed one, with the delta named.
3. **The carrying rate is a named, dated, on-screen, editable input.** This is the single most important
   design consequence in §1, and the evidence for it is unusually direct. The 2017 guide records a
   practitioner in Spain saying **"The cost of cash is close to 0 percent, so the fewer replenishments, the
   better"** — ⚠ **a correction to the earlier pass, which quoted this as the industry's own heuristic:** it
   is one interviewee's answer about one market, and it should be cited as evidence of a **zero-rate-era
   habit of mind**, not as a rule. The habit has outlived the rates. The FOMC's statement of **17 June 2026**
   decided to **"maintain the target range for the federal funds rate at 3-1/2 to 3-3/4 percent"**, and the
   same 2017 survey already listed **"Holding costs in high interest-rate climate"** among the biggest
   cash-management challenges its own respondents volunteered. McKinsey's *Attacking the cost of cash* work,
   as reported in the trade press (ATM Marketplace, 9 April 2019), puts the cost of cash at **5–10% of a
   bank's overall operating cost** and records that most banks do not account for idle cash through
   **"unearned interest or any kind of costs"** at all — it is effectively invisible — while ATM managers
   overstock machines **to increase uptime, decrease trips and keep restocking costs low**. **A one-sided
   cost-per-run figure therefore does not merely omit something; it recommends in one direction — always
   fewer, larger runs — which is exactly the error the invisible carrying cost already produces.** So: the
   cost card is **two-sided by construction**, the rate is **stated, dated and editable**, and the app never
   hides the input that flips its own recommendation.
4. **The Federal Reserve zone and sub-zone geography is on the map, priced.** **$8.00 per bundle above 875
   bundles per quarter, per zone or sub-zone, $10s and $20s only, within one Monday–Friday business week,
   the allowance non-transferable and expiring quarterly.** It is public, it is priced, it is
   per-institution, it is **calendrical and geographic at once**, and **no product in §1.0a surfaces it** —
   the only map in that entire set is a status-and-tracking map of cash points, not a cost map. **This is the
   reason this app is a map at all.** Without it, cost per delivered unit is a table.

**The tariff model must therefore express, at minimum:** **per-stop**, **per-bag**, **per-route** and
**value-based** charges, plus **minimum charge**, contract discounts and surcharges *(named contract terms,
not our invention)*; a **per-transaction** term, because billing is moving off distance and a distance-only
model prices the wrong contract; the **emergency / out-of-scope premium** as its own billed line, because
that is how it appears on a real invoice — separately itemised, beside the routine armoured-carrier fee; the
**cost of cash held** at the stated editable rate; and the **cross-shipping exposure** as a bundle count
against 875 with dollars at $8.00 above it.

**The wedge, stated for the sales conversation.** In this market the optimisation vendor for a given estate
is frequently **the carrier itself** — Brink's ships the AI platform *and* *"our centralized CIT scheduling
and logistics network"*, and its own material states that **"The frequency of cash replenishment runs is the
primary factor behind CIT costs"**, which is the number it bills. Where the vendor is not the carrier, the
buyer has told the industry it relies on the vendor to write the KPIs and report against them. An
independent, on-prem, buyer-side cost model that reads the bank's own contract is not a feature of that
arrangement; **it is the check on it.** The one published instance of the method working attributes **14% off
CIT cost** to the bank's own analysis, not to a product. That is the honest reason a bank buys this
**alongside**, not instead of, whatever forecasting engine it already runs — and the honest limit on the
pitch is that **the bill-checking half of the story is already sold by others**, so the demo must lead with
the prospective two-sided comparison and the priced zone map, never with reconciliation.

### 1.1 Sibling collisions — settled, and stated without cross-reference

*The apps named below are neighbours in the same catalogue. Each owns a device; owning it means this app does
not build it. These prohibitions are written out in full because the finished recipe stands alone and cannot
point at another file.*

**Against the branch & ATM network operations dashboard.** That app answers *is the estate serving customers
right now, and how many people does this outage put out of reach* — decided within the hour, against an SLA
clock, choosing between a remote fix and rolling an engineer; one of its pages already proposes and approves
the morning's cash pack. **This app answers a different question on a different clock: what the contract
costs per delivered unit, decided at policy review or renegotiation.** Operations versus economics. The
devices that belong to that operations dashboard and are **forbidden here**: a **day-replay of device
status** — this app's time bar drives **cash and cost**, never device status; an **SLA countdown chip** of
any kind; a **dispatch window** or engineer-rolling lens; and the **outage-keyed reachable-population impact
ring**. It also owns the full-width **operations KPI command board**, so this app must never present its
numbers as an availability wall, and must not lead with an availability or out-of-cash percentage as a
headline — availability is that app's protagonist and this app's constraint. Conversely, **this app owns the
per-run cost card**; the operations dashboard may not grow one, and if it does, the two have collapsed into a
single product.

**Against the fraud and AML geo-dashboard.** That app owns the **table-protagonist case queue** — a demoted
map serving a large alert table with status filters, dispositions and saved views — and the
**rate-against-a-stated-denominator** framing. This app's manifest is a stop list, not a queue: it must not
be styled as a triage console, must carry no case states, dispositions or work-next ordering, and must not
present cost as a rate against a population denominator. Cost per delivered unit is a **unit price**, not a
rate against exposure, and the two must not be made to look alike.

**Against the financial-inclusion coverage app.** That app owns the **switchable definition** — a
definition-in-force card offering alternative standards and showing what each choice does to the headline
number — and the **coverage ring whose definition is the argument**. This app has one contract, not a menu of
standards: it must not offer competing definitions of a run or of a delivered unit as a navigation device,
and **must not draw a coverage ring at all**. The Federal Reserve zone and sub-zone boundaries this app maps
are **published administrative geography with a price attached** — drawn as given, never as a switchable
definition and never as a reachability catchment. The one input this app does let the user change — the
carrying rate — is a **priced assumption on a card**, not a competing standard offered as navigation, and it
must never be presented as a menu of definitions.

**Against the concentration and exposure analyzer.** That app owns **rank order as the product** — buckets
ranked by limit utilisation, rank numerals and utilisation bars, breaches pinned to the top. This app must
not rank its stops or its sites into a league table with rank numerals or utilisation bars: the sequence on
screen is a **manifest order**, not a ranking, it is never re-sorted into a worst-first list, and it is never
presented as an optimisation. The cost card names a **delta between two priced plans**, not a position in a
table.

**Against the collateral and portfolio risk map.** That app owns the **brushable chip-row cross-filter** —
filters stacking into a visible removable chip row across a chart rail. This app's forecast strip brushes a
**time window**, and that is all it brushes; it must not grow a chip row of stacked, individually removable
filters.

**Against the asset-level exposure scoring app.** That app owns the **stepped severity axis** — a
return-period stepper sized as a primary header control that re-scores everything beneath it, with a
band-change counter naming what moved. This app's primary stepper moves **calendar time**, never severity,
and it must never present a per-stop or per-site cost as a **score or a band**. A cost is a currency figure
with a tariff behind it; it is not classified into tiers.

**Against the climate scenario explorer.** That app owns the **swipe divider between two synced panes**, and
the divergence readout that names where they stop agreeing. This app compares **proposed against committed**
inside a **cost card**, never by dividing the map and never by running two synced panes.

**Against the resilience disclosure pack and the climate-risk regulatory reporting app.** Those two own,
respectively, the **accumulating tray** that survives navigation between surfaces, and the **completeness
rack** with its sticky coverage counter. This app assembles neither: its export is a **run sheet**, produced
in one action from the current plan — no tray, no requirement checklist, no coverage counter.

**Against the property peril report.** That app owns the **grid of synced per-peril inset panes around one
shared pin**. This app has one map and one plan; it must not fragment into a grid of small synced panes.

**Two devices this app owns, and no sibling may take:** the **per-run cost card comparing proposed against
committed and naming the delta**, and the **replenishment-calendar time bar that drives cash and cost**.

**A boundary this study adds.** The **Federal Reserve zone / sub-zone cost layer** is new to this app and
must not be mistaken for a sibling's device. It is neither a hazard zone (a polygon that classifies what sits
inside it), nor a coverage ring (a distance standard argued over), nor an appetite bucket (a limit somebody
else wrote). It is an **administrative boundary with a published price and a quarterly allowance attached**,
rendered as a cost term — a bundle count against 875, and dollars at $8.00 above it — never as a risk class,
a score, or a ranking.

**The product question, closed.** The alternatives were to promote the operations suite's cash page into a
standalone app, or to extend that suite with a cost model and drop this one. Both are rejected. Promoting the
page leaves the operations suite with a hole in the middle of its day and answers the operations question a
second time rather than a new one. Folding this into the suite buries an economics argument inside an
availability console, where the person who signs the contract will never look — and the industry's own survey
shows that console's KPIs are frequently written by the vendor being measured, which is precisely the
arrangement this app exists to check. The research closes it on evidence rather than assertion: **the
cost/tariff question is a real buyer-side gap — narrower than the earlier pass claimed, since bill-checking
against a contract is already a shipped product and the holding-versus-transport trade already sits inside an
optimiser, but still unserved where it matters: no product read prices a plan not yet ordered, on the buyer's
own tariff, at a stated and editable carrying rate, over a map of the Federal Reserve zone geography that
attaches a price to a boundary** — **and the two questions are read by different people, at different times,
against different clocks.** Build separately, on cost.

## 2. UI design spec (front-loaded)

### 2.0 The boundaries, restated as rules this design obeys

Hard constraints, not preferences. Each is checked in §6.

| # | Rule | How this design obeys it |
|---|---|---|
| B1 | **Analytics layer, never a system of record.** | The run of record stays with the carrier and the bank's cash system. This app prices and argues; it never owns the schedule. A persistent footer reads *"Cost analytics over the bank's own contract — not the system of record, and not the carrier's schedule."* |
| B2 | **Distance, not true drive-time — and no route at all.** | Every stop-to-stop distance is **geodesic haversine**, carried in a real field `DIST_BASIS = "straight-line — not driven distance"` so it reaches the popup, the legend, the cost card and every export. The run is drawn as **numbered stops joined by straight connectors**. §4.5 measures the error and the app **prints it**: on a real 24-leg San Diego run, driven distance was **×1.255** the straight-line total, per-leg **1.10–1.71**. A self-hosted OSRM/Valhalla inside the perimeter is the named upgrade; it swaps the geometry **and** the label together, or neither. |
| B3 | **Nothing is optimised, and no stop is ever reordered by the app.** | The manifest is the order the planner or the carrier gave. §4.6 shows a public router's `/trip` service reordering six stops for a **42.8 %** distance saving — the app records that number as *forgone*, and still does not reorder, because reordering is the carrier's operational decision and because the request itself would transmit the stop sequence off-premises (B4). The word *optimal* appears nowhere. |
| B4 | **On-prem behind the perimeter; no keyed provider and no external runtime call.** | Every public source in §3 is a **build-time download**, checksummed and stored inside the perimeter. The shipped app makes no runtime call to a public host except its own tile cache. Basemaps are keyless OSM-derived. The public routing host of §4.5/§4.6 is used **once, offline, on published branch coordinates, to calibrate a constant** — never at runtime, and never with a customer stop sequence. |
| B5 | **Near-real-time by refresh, not streaming.** | `refreshIntervalSeconds` on the cash-telemetry layer plus a visible as-of stamp. No stream, and no claim of one. |
| B6 | **No per-feature write path; team-level views only.** | `[Commit plan]` is **propose-and-acknowledge locally** unless a writable authenticated ESRI backend is named (`@strata/auth-arcgis`; `assertEsriBackend` throws for a `strata` backend). The app is designed for a **cash-planning desk**, not for a named planner's private queue. |
| B7 | **Templates ship generated data — seeded, labelled, never mixed into a measured figure.** | One RNG seed, **`20260818`**, recorded in §5.B. Every generated column is prefixed `GEN_` and stamped `GENERATED 2026-08-18`; the tariff carries the persistent notice *"Illustrative tariff — structure only, not any carrier's rates."* The **rate card** (§2.3) keeps published rates and generated rates in two visually distinct blocks that are never summed into one unlabelled number. |
| B8 | **Public data is never synthesized.** | **There is no public register of US bank ATMs** (§4.2, measured twice). This app therefore builds **no ATM estate at all**: its cash points are the **published FDIC full-service physical offices**, whose positions and identities are real. Inventing ATM positions for a map whose subject is *where cash moves* is the one place a generated coordinate would be actively misleading, so the ATM lane renders **empty with its citation**. |
| B9 | **Every cost figure names the term it came from.** | The cost card is four named terms — **serve · carry · emergency · cross-shipping** — never one blended number, because a one-sided cost-per-run figure always favours fewer, larger runs and buys that saving with idle capital (§1.0e). |
| B10 | **The cash-zone geography is drawn only where it is published.** | The **San Diego sub-zone** is a published Census MSA and is drawn as a polygon (§4.4). The **Los Angeles / San Francisco zone split is not published anywhere** — 4,958 of California's 5,384 offices fall on the wrong side of that silence — so the rest of the state renders in a first-class **`zone unstated`** state, in the legend and in every popup, and the app never guesses which Fed office serves an endpoint. |
| B11 | **English only.** | One language, LTR throughout. No `lang-switch`, no second locale, no RTL mirroring, no bilingual alias, label, caption, chip, export header or PDF string. |

**The devices this app does not build**, restated from §1.1 so a builder never has to look elsewhere: no
**day-replay of device status**, no **SLA countdown chip**, no **dispatch window**, no **outage-keyed
reachable-population ring** and no **operations KPI command board** (an estate-operations console's
devices — this app's time bar drives **cash and cost**, never device status) · no **table-protagonist case
queue**, no case states or dispositions, and no **rate-against-a-denominator** framing (a fraud/AML
console's) · no **switchable definition card** and no **coverage ring** of any kind (a coverage-and-inclusion
product's) · no **rank numerals or utilisation bars** — the sequence on screen is a **manifest order**, never
a league table (a concentration analyzer's) · no **brushable chip row of stacked filters** — the forecast
brush moves a **time window** and nothing else (a portfolio risk map's) · no **stepped severity axis** and no
per-stop cost shown as a score or a band — this app's primary stepper moves **calendar time** (an asset
scoring app's) · no **swipe divider between synced panes** — proposed and committed are compared **inside a
cost card**, never by dividing the map (a scenario explorer's) · no **accumulating tray** and no
**completeness rack** — the export is a **run sheet**, produced in one action from the current plan (a
disclosure pack's and a regulatory reporting app's) · no **grid of synced per-peril insets** — one map, one
plan (a property peril report's).

**Two devices this app owns:** the **per-run cost card comparing proposed against committed and naming the
delta**, and the **replenishment-calendar time bar that drives cash and cost**.

### 2.1 Layout

**Template: `time-player`.** The skeleton is inlined below; a builder never needs to look the id up.

**The template's own silhouette, verbatim:**

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                                                                              │
│                       MAP  (full-bleed hero)                                 │
│                                                                              │
│        ┌ linked SERIES CHART ─────────┐   (floating card over the map)       │
│        │  the selected feature's      │                                      │
│        │  values across the domain    │                                      │
│        └──────────────────────────────┘                                      │
├──────────────────────────────────────────────────────────────────────────────┤
│  ◀◀  ▸  ▶▶   ┃━━━━━━━━●━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┃    <tick label>        │
│              DOMINANT BOTTOM TIME BAR — play, window handles                  │
└──────────────────────────────────────────────────────────────────────────────┘
```

Widgets: `map date-filter chart sparkline`. Wiring: the time bar writes a time `definitionExpression`
(instant or window, stacking with every other filter); feature `featureSelect` → the chart loads that
feature's series; chart `brush` → the bar's window. **Motion is the signature** — the bar is the dominant
element on the page and the map is read *through* it.

**Why this silhouette is right here rather than merely assigned.** The cost this app exists to surface is
defined *in time*: cross-shipping is measured over a **business week (Monday–Friday)**, billed over a
**calendar quarter**, against an **875-bundle exemption that expires unused at quarter end** (§4.3). A cash
curve crosses runout on a date. An emergency run is a date that was missed. The bar is not decoration on a
map — it is the mechanism of the money.

**This app's page (one `fixed` page).**

```
┌ HEADER ──────────────────────────────────────────────────────────────────────────────────┐
│ ATM CASH & SERVICE ROUTING            tariff: ILLUSTRATIVE v1 (generated)   ● as of 09:41 │
│ cash zone ▾  San Diego sub-zone │ zone unstated (rest of CA)   · carrier ▾   ·        ☾  │
│ distance basis: STRAIGHT-LINE — NOT DRIVEN DISTANCE   (measured detour ×1.255, §4.5)      │
│ the Los Angeles / San Francisco zone split is not published — 4,958 offices read UNSTATED │
├──────────────────────────────────────────────────────────────────────────────────────────┤
│                                                                                          │
│                              MAP  (full-bleed hero)                                      │
│    cash-zone polygons beneath — San Diego sub-zone drawn, the rest "zone unstated"        │
│    cash points coloured by days-of-cash at the current week                               │
│    the week's run: NUMBERED STOPS joined by STRAIGHT connectors (no road path)            │
│                                                                                          │
│  ┌ MANIFEST — week of 06 Jul ──────────┐          ┌ COST — PROPOSED vs COMMITTED ──────┐ │
│  │  1  US Bank Kearny Mesa   $xx  4.2km│          │  serve      (tariff)    xx   (+x)  │ │
│  │  2  Chase Mira Mesa       $xx  7.9km│          │  carry      (cash held) xx   (−x)  │ │
│  │  3  WF Rancho Peñasquitos ⚠ runs out│          │  emergency  (premium)   xx   (−x)  │ │
│  │  ─────────────────────────────────  │          │  cross-ship (published) xx   (+x)  │ │
│  │  manifest order — NOT a ranking      │          │  ────────────────────────────────  │ │
│  │  ▸ site detail (tracks selection)    │          │  COST / DELIVERED UNIT   xx.x ¢    │ │
│  └──────────────────────────────────────┘          │  Δ vs committed          −xx       │ │
│                                                     └────────────────────────────────────┘ │
│  ┌ CASH CURVE — the selected site ──────┐          ┌ EXEMPTION — this zone, QTD ────────┐ │
│  │  days of cash across the quarter      │          │        ◔  612 / 875 bundles       │ │
│  │  runout is where it crosses zero      │          │   $8.00/bundle beyond · 4.0 bp    │ │
│  └───────────────────────────────────────┘          └────────────────────────────────────┘ │
├──────────────────────────────────────────────────────────────────────────────────────────┤
│ ◀◀  ▸  ▶▶   ┃━━━━━━━●━━━━━━━━━━━┃━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┃   week of 06 Jul 2026     │
│ REPLENISHMENT CALENDAR — business weeks · ▮ quarter boundary, where the exemption resets   │
├──────────────────────────────────────────────────────────────────────────────────────────┤
│ Cost analytics over the bank's own contract — not the system of record, not the carrier's  │
│ schedule.  Positions are the published FDIC register (index 2026-08-14). Cash, runs and    │
│ the tariff are GENERATED, seed 20260818.  [ Export run sheet ]                             │
└──────────────────────────────────────────────────────────────────────────────────────────┘
```

**The signature loop, in one gesture.** Press ▸. The bar walks the replenishment calendar a business week
at a time. Each step: every site's days-of-cash advances, sites crossing runout light up on the map, the
selected site's cash curve advances in its floating card, the week's manifest repopulates, the exemption
gauge accrues toward 875 and **snaps back at the quarter boundary**, and the cost card recomputes
**proposed against committed** and names the delta. Nothing is reordered and nothing is called optimal.

**The second loop.** Click a stop in the manifest, or a cash point on the map — the same site is adopted in
both, its cash curve loads, and its detail fills the manifest panel. Click again to release. Add or drop a
stop from the proposed week and the cost card recomputes both sides; `[Commit plan]` writes back only behind
a named writable ESRI backend and otherwise raises a toast and keeps the plan local (B6).

**Phone.** `responsive.small` collapses the two floating card columns into one stacked column beneath the
map; the map keeps a fixed 320 px height so it never collapses to nothing; the time bar **stays full width
at the bottom**, because it is the app. The header wraps to four lines and both printed captions — the
distance basis and the unpublished-split note — stay visible.

### 2.1b The `AppLayout` sketch

Registry widgets and manifest config keys only. Three substitutions are deliberate and are recorded rather
than hidden. **(a)** The MANIFEST is a source-bound **`table`**, not the registry `list`, because `list`
requires a `renderItem` function a JSON `AppLayout` cannot carry, and because `table` already ships the
`rowSelect` adopt/release gesture this app's second loop needs. **(b)** The time bar is
**`replenishment-bar`**, an app-local registry entry wrapping the **shipped** `TimeSlider` control from
`@strata/core-map` (§2.6) — `TimeSlider` exists and is tested, it is simply **absent from
`defaultWidgetRegistry`**, so the `time-player` template's own signature element cannot be authored in JSON
today; the shipped fallback is a `date-filter`, and it loses the motion. **(c)** The headline delta is
**`delta-pair`** (§2.6), because `kpi.delta` is a **static** prop that the live `stat` path does not
compute; the fallback is two `kpi`s side by side, which is correct and makes the reader do the subtraction.

```jsonc
{
  "version": "1",
  "theme": { /* §2.2 */ },
  "splash": {
    "title": "ATM Cash & Service Routing",
    "body": "Cash-point positions are the published FDIC register (index 2026-08-14) and the San Diego cash sub-zone is the published Census MSA. Cash levels, runs, carriers and the whole tariff are GENERATED demonstration data, seed 20260818 - labelled wherever they appear and never added to a measured figure. Distances are straight-line, not driven. Nothing here is optimised and no stop is reordered.",
    "dismissible": true, "once": true
  },
  "pages": [{
    "id": "plan", "type": "fixed",

    "header": { "kind": "column", "gap": 4, "children": [
      { "kind": "row", "gap": 12, "children": [
        { "kind": "widget", "widget": { "id": "hdr-title", "type": "text",
            "props": { "content": "ATM Cash & Service Routing", "as": "h3" } } },
        { "kind": "widget", "widget": { "id": "hdr-tariff", "type": "text",
            "props": { "content": "tariff: ILLUSTRATIVE v1 (generated) - structure only, not any carrier's rates", "as": "p" } } },
        { "kind": "widget", "widget": { "id": "hdr-asof", "type": "kpi",
            "props": { "label": "as of", "stat": { "field": "GEN_AS_OF_EPOCH", "op": "max" } },
            "dataSource": { "sourceId": "cashpoints" } } },
        { "kind": "widget", "widget": { "id": "theme", "type": "theme-switch",
            "props": { "initial": "dark" } } }
      ]},
      { "kind": "row", "gap": 12, "children": [
        { "kind": "widget", "widget": { "id": "sel-zone", "type": "filter",
            "props": { "layerId": "cashpoints",
              "fields": [ { "name": "CASH_ZONE", "label": "Cash zone", "type": "string" } ] } } },
        { "kind": "widget", "widget": { "id": "sel-carrier", "type": "filter",
            "props": { "layerId": "run_stops",
              "fields": [ { "name": "GEN_CARRIER", "label": "Carrier", "type": "string" } ] } } }
      ]},
      { "kind": "widget", "widget": { "id": "hdr-basis", "type": "text",
          "props": { "content": "distance basis: STRAIGHT-LINE - NOT DRIVEN DISTANCE (measured detour x1.255) - the Los Angeles / San Francisco cash-zone split is not published; 4,958 offices read ZONE UNSTATED", "as": "p" } } }
    ]},

    "root": { "kind": "column", "gap": 0, "children": [

      { "kind": "row", "mode": "fixed", "style": { "flex": "1 1 auto", "position": "relative" },
        "responsive": { "small": { "kind": "column", "mode": "flow" } },
        "children": [

        { "kind": "widget", "widget": { "id": "map", "type": "map",
            "props": { "config": { "$ref": "layers.json" },
              "mapControls": { "scale": true } },
            "style": { "position": "absolute", "inset": 0 } } },

        { "kind": "panel", "id": "pnl-manifest", "dock": "left", "title": "Manifest - the week's stops",
          "width": 360, "minWidth": 300, "maxWidth": 520, "collapsible": true,
          "children": [
            { "kind": "widget", "widget": { "id": "manifest", "type": "table",
                "props": { "oidField": "OBJECTID", "layerId": "run_stops",
                  "columns": ["STOP_SEQ","SITE_NAME","GEN_LOAD_USD","LEG_KM_STRAIGHT","GEN_RUNOUT_FLAG"],
                  "fieldAliases": { "STOP_SEQ": "#", "SITE_NAME": "Cash point",
                    "GEN_LOAD_USD": "Load (generated)", "LEG_KM_STRAIGHT": "Straight-line km",
                    "GEN_RUNOUT_FLAG": "Runs out" },
                  "viewportHeight": 260 },
                "dataSource": { "sourceId": "run_stops", "where": "PLAN_STATE = 'proposed'" } } },
            { "kind": "widget", "widget": { "id": "manifest-note", "type": "text",
                "props": { "content": "Manifest order - not a ranking, not an optimisation. The app never reorders a stop.", "as": "p" } } },
            { "kind": "widget", "widget": { "id": "site-detail", "type": "feature-info",
                "props": { "title": "Cash point", "emptyText": "Pick a stop, or a cash point on the map." },
                "dataSource": { "sourceId": "cashpoints" } } }
          ]},

        { "kind": "column", "gap": 8,
          "style": { "position": "absolute", "right": "16px", "top": "16px", "width": "380px" },
          "responsive": { "small": { "style": { "position": "static", "width": "auto" } } },
          "children": [

          { "kind": "card", "id": "cost-card", "children": [
            { "kind": "widget", "widget": { "id": "cost-title", "type": "text",
                "props": { "content": "COST - proposed vs committed", "as": "h3" } } },
            { "kind": "grid", "columns": 2, "gap": 6, "children": [
              { "kind": "widget", "widget": { "id": "k-serve-p", "type": "kpi",
                  "props": { "label": "serve - proposed", "unit": "$",
                    "stat": { "field": "GEN_COST_SERVE_USD", "op": "sum" } },
                  "dataSource": { "sourceId": "run_stops", "where": "PLAN_STATE = 'proposed'" } } },
              { "kind": "widget", "widget": { "id": "k-serve-c", "type": "kpi",
                  "props": { "label": "serve - committed", "unit": "$",
                    "stat": { "field": "GEN_COST_SERVE_USD", "op": "sum" } },
                  "dataSource": { "sourceId": "run_stops", "where": "PLAN_STATE = 'committed'" } } },
              { "kind": "widget", "widget": { "id": "k-carry-p", "type": "kpi",
                  "props": { "label": "carry - proposed", "unit": "$",
                    "stat": { "field": "GEN_COST_CARRY_USD", "op": "sum" } },
                  "dataSource": { "sourceId": "run_stops", "where": "PLAN_STATE = 'proposed'" } } },
              { "kind": "widget", "widget": { "id": "k-carry-c", "type": "kpi",
                  "props": { "label": "carry - committed", "unit": "$",
                    "stat": { "field": "GEN_COST_CARRY_USD", "op": "sum" } },
                  "dataSource": { "sourceId": "run_stops", "where": "PLAN_STATE = 'committed'" } } },
              { "kind": "widget", "widget": { "id": "k-emerg-p", "type": "kpi",
                  "props": { "label": "emergency - proposed", "unit": "$", "status": "warn",
                    "stat": { "field": "GEN_COST_EMERGENCY_USD", "op": "sum" } },
                  "dataSource": { "sourceId": "run_stops", "where": "PLAN_STATE = 'proposed'" } } },
              { "kind": "widget", "widget": { "id": "k-emerg-c", "type": "kpi",
                  "props": { "label": "emergency - committed", "unit": "$", "status": "warn",
                    "stat": { "field": "GEN_COST_EMERGENCY_USD", "op": "sum" } },
                  "dataSource": { "sourceId": "run_stops", "where": "PLAN_STATE = 'committed'" } } },
              { "kind": "widget", "widget": { "id": "k-xship-p", "type": "kpi",
                  "props": { "label": "cross-ship - proposed", "unit": "$",
                    "stat": { "field": "XSHIP_FEE_USD", "op": "sum" } },
                  "dataSource": { "sourceId": "run_stops", "where": "PLAN_STATE = 'proposed'" } } },
              { "kind": "widget", "widget": { "id": "k-xship-c", "type": "kpi",
                  "props": { "label": "cross-ship - committed", "unit": "$",
                    "stat": { "field": "XSHIP_FEE_USD", "op": "sum" } },
                  "dataSource": { "sourceId": "run_stops", "where": "PLAN_STATE = 'committed'" } } }
            ]},
            { "kind": "widget", "widget": { "id": "k-unit", "type": "delta-pair",
                "props": { "label": "cost / delivered unit", "unit": "cents",
                  "stat": { "field": "GEN_COST_TOTAL_USD", "op": "sum" },
                  "perField": "GEN_DELIVERED_USD",
                  "aWhere": "PLAN_STATE = 'proposed'", "bWhere": "PLAN_STATE = 'committed'",
                  "aLabel": "proposed", "bLabel": "committed" },
                "dataSource": { "sourceId": "run_stops" } } },
            { "kind": "widget", "widget": { "id": "cost-note", "type": "text",
                "props": { "content": "serve, carry and emergency are GENERATED from the illustrative tariff. cross-ship is a GENERATED bundle volume priced at the PUBLISHED rate: $8.00 per bundle above 875 per quarter per Federal Reserve zone or sub-zone, $10s and $20s only.", "as": "p" } } }
          ]},

          { "kind": "card", "id": "rate-card", "children": [
            { "kind": "widget", "widget": { "id": "rate-title", "type": "text",
                "props": { "content": "PUBLISHED RATES - not negotiated, not generated", "as": "h3" } } },
            { "kind": "widget", "widget": { "id": "rate-body", "type": "text",
                "props": { "content": "Cross-shipping $8.00 per bundle (billing codes 63031 / 63032 / 63035) - de minimis 875 bundles per quarter per Federal Reserve zone or sub-zone - $10s and $20s only - a bundle is 1,000 notes and weighs 2.20 lb, so the fee is 4.0 basis points of face on $20s and 8.0 on $10s - UCAP $35 per deposit or order beyond the free service level. Effective 1 January 2026; recirculation fees appear from the April 2026 billing statement.", "as": "p" } } }
          ]},

          { "kind": "widget", "widget": { "id": "exemption", "type": "gauge",
              "props": { "label": "exemption used - this zone, quarter to date (875 bundles)",
                "thresholds": [70, 90], "size": 132,
                "stat": { "field": "XSHIP_EXEMPT_PCT", "op": "max" } },
              "dataSource": { "sourceId": "crossship" } } }
        ]},

        { "kind": "card", "id": "curve-card",
          "style": { "position": "absolute", "left": "392px", "bottom": "16px", "width": "420px" },
          "responsive": { "small": { "style": { "position": "static", "width": "auto" } } },
          "children": [
            { "kind": "widget", "widget": { "id": "cash-curve", "type": "chart",
                "props": { "charts": [ { "id": "curve", "kind": "line",
                    "title": "Days of cash - selected site (GENERATED)",
                    "layerId": "cash_series", "field": "WEEK_START",
                    "valueField": "GEN_DAYS_OF_CASH", "operation": "avg" } ] },
                "dataSource": { "sourceId": "cash_series" } } }
          ]}
      ]},

      { "kind": "row", "gap": 8, "style": { "flex": "0 0 auto" }, "children": [
        { "kind": "widget", "widget": { "id": "timebar", "type": "replenishment-bar",
            "props": { "min": 1751328000000, "max": 1759190400000, "step": 604800000,
              "mode": "window", "windowSize": 604800000, "playIntervalMs": 900,
              "quarterBoundaries": [1751328000000, 1759276800000],
              "layers": [ { "id": "cash_series", "timeField": "WEEK_START" },
                          { "id": "run_stops",   "timeField": "WEEK_START" } ] } } }
      ]}
    ]},

    "footer": { "kind": "row", "gap": 12, "children": [
      { "kind": "widget", "widget": { "id": "foot", "type": "text",
          "props": { "content": "Cost analytics over the bank's own contract - not the system of record, and not the carrier's schedule. Positions: published FDIC register, index 2026-08-14. Cash, runs, carriers and the tariff: GENERATED, seed 20260818. Straight-line distance, not driven distance.", "as": "p" } } },
      { "kind": "widget", "widget": { "id": "btn-sheet", "type": "button",
          "props": { "label": "Export run sheet", "variant": "primary" } } },
      { "kind": "widget", "widget": { "id": "btn-commit", "type": "button",
          "props": { "label": "Commit plan", "variant": "ghost" } } }
    ]}
  }],

  "connections": [ /* §2.5 */ ]
}
```

The epoch values are the demonstration quarter — **2026-07-01 → 2026-09-30**, one business week per step,
with the quarter boundary marked so the exemption reset is visible as motion rather than asserted in a
caption. §5.C recomputes them from the generated calendar rather than hardcoding them a second time.

### 2.2 Theme — ledger dark, print light, both measured

```jsonc
"theme": {
  "mode": "dark",
  "colors": {
    "primary":   "#f2b544",
    "secondary": "#a3b1ba",
    "success":   "#43d6a4",
    "info":      "#5ed4e6",
    "warning":   "#f0b64a",
    "danger":    "#ff7d7f",
    "light":     "#e9eff2",
    "dark":      "#0d1114"
  },
  "fonts": { "scale": "compact" },
  "variables": {
    "--strata-app-bg":      "#0d1114",
    "--strata-panel-bg":    "#161c20",
    "--strata-border":      "#2c3940",
    "--strata-fg":          "#e9eff2",
    "--strata-muted":       "#a3b1ba",
    "--strata-mono":        "ui-monospace, SFMono-Regular, Menlo, monospace",
    "--strata-radius-md":   "6px",
    "--strata-space-3":     "12px",
    "--strata-motion-base": "140ms"
  },
  "basemap": { "follow": true, "light": "osm", "dark": "osm-dark" }
}
```

The light variant swaps `mode` to `light` and the informational hexes to their light-panel pairs (right-hand
column below). The `theme-switch` `initial` is `"dark"`, matching `theme.mode`, so the basemap pair and the
UI agree at load.

**The visual character, in two sentences.** A ledger read in a dim room: a warm near-black ground, panels one
step above it, and a **gold** accent rather than the operations blue its neighbours use — this app argues
about money, not about uptime, and the palette says so before a label is read. The light variant exists to
be **printed into a contract review**, where the run sheet ends up: same layout, same tabular numerals, same
state vocabulary, same two printed captions.

**Measured contrast** (WCAG 2.1 relative luminance; dark tokens on the `#161c20` panel, light tokens on
`#ffffff`). Every informational state clears **4.5:1 in both modes**:

| Token | Dark hex | on dark panel | Light hex | on light panel |
|---|---|---|---|---|
| body text | `#e9eff2` | **14.82:1** | `#0e1418` | **18.55:1** |
| muted / captions | `#a3b1ba` | **7.83:1** | `#4b5a63` | **7.14:1** |
| primary (accent) | `#f2b544` | **9.39:1** | `#8a5300` | **6.33:1** |
| ON PLAN | `#43d6a4` | **9.33:1** | `#0d6b4c` | **6.51:1** |
| RUNS OUT THIS WEEK | `#f0b64a` | **9.41:1** | `#8a5700` | **6.10:1** |
| RUN OUT / BREACH | `#ff7d7f` | **6.95:1** | `#b32720` | **6.51:1** |
| EMERGENCY RUN | `#ff9d5c` | **8.38:1** | `#9a4a00` | **6.26:1** |
| CROSS-SHIP EXPOSED | `#e879d8` | **6.68:1** | `#9c1f8e` | **7.00:1** |
| GENERATED notice | `#5ed4e6` | **9.86:1** | `#00636f` | **6.97:1** |
| ZONE UNSTATED | `#9aa7b1` | **6.99:1** | `#57646d` | **6.09:1** |

**Map symbol fills are identical in both themes; only the halo changes.** A dark-mode override that repaints
a data colour is how a band becomes unreadable, so the fill is fixed and the halo carries the mode. Measured
against each basemap ground, and against the mode's halo:

| State | Fill (both modes) | vs CARTO Dark `#14181c` | fill/halo `#04070a` | vs CARTO Positron `#f2f2f0` | fill/halo `#0e1418` |
|---|---|---|---|---|---|
| on plan | `#2fbf8a` | 7.59:1 | **8.60:1** | 2.10:1 | **7.90:1** |
| runs out this week | `#e8a33d` | 8.27:1 | **9.36:1** | 1.92:1 | **8.60:1** |
| run out | `#e5484d` | 4.56:1 | **5.16:1** | 3.49:1 | **4.74:1** |
| emergency run | `#f2762b` | 6.29:1 | **7.12:1** | 2.53:1 | **6.54:1** |
| cross-ship exposed | `#c455b8` | 4.54:1 | **5.13:1** | 3.51:1 | **4.72:1** |
| generated (any lane) | `#2aa7bd` | 6.25:1 | **7.08:1** | 2.55:1 | **6.50:1** |
| zone unstated | `#8b93a1` | 5.76:1 | **6.53:1** | 2.76:1 | **6.00:1** |

*(2026-10-13: the shipped basemap pair is now `osm` / `osm-dark`; the ground columns above were measured
against the earlier CARTO grounds. The fill/halo columns — the contrast the app relies on — do not depend
on the basemap.)*

The halo is a separator *against the symbol*, not against the map (dark `#04070a` on `#14181c` is only
1.13:1), which is why the fill/halo column is the one that carries the reading and why light mode inverts to
a dark halo (`#0e1418` on `#f2f2f0` = **16.55:1**).

**Colour is never the only channel.** The style compiler renders every `esriSMS` marker as a circle —
`esriSMSSquare`, `esriSMSDiamond` and `esriSMSTriangle` are accepted and then approximated as circles with a
warning — so shape cannot carry meaning. Cash state is therefore carried by **colour + marker size + an
always-visible legend row naming the state in words**, every popup prints the state as text, and the numbered
stop labels carry the sequence independently of any colour.

### 2.3 The number that is new, and how it stays honest

> **Cost per delivered unit, against the cost of the emergency run it avoids — and, beside them, the
> cross-shipping exposure that only geography and the calendar can create.**

No product read in §1.0a publishes any of the three. The incumbents publish a **percentage saving on the
total** — 15 %, 15–20 % of external CIT cost, 10–25 %, 30–40 % of cash demand — which is a vendor's claim
about its own software, not the buyer's arithmetic about its own contract. Five properties keep this
defensible, and all five are visible on screen.

1. **The card is two-sided by construction.** Four named terms, never one blended number: **serve** (the
   tariff cost of the run), **carry** (the cost of the cash the run leaves in the machine), **emergency**
   (the out-of-scope premium as its own billed line, because that is how it appears on a real invoice) and
   **cross-shipping**. A one-sided cost-per-run figure always favours fewer, larger runs and buys the saving
   with idle capital; the second term is what stops the app recommending the wrong policy.
2. **Published rates and negotiated rates are two visually separate blocks.** The **rate card** carries only
   what the Federal Reserve publishes — $8.00 per bundle, 875 bundles per quarter per zone or sub-zone, $10s
   and $20s only, a bundle of 1,000 notes at 2.20 lb, $35 UCAP — each priced in the units a planner works in
   (**4.0 basis points of face on $20s, 8.0 on $10s**; §4.3). The **cost card** carries the illustrative
   tariff. The two are never summed into one unlabelled figure, and the cross-shipping line states plainly
   that it is a *generated volume at a published rate*.
3. **The geographic term is real geography.** Cross-shipping is defined per **Federal Reserve zone or
   sub-zone**, and California contains a published one: the **San Diego sub-zone**, which §4.4 measures as
   **exactly the 426 full-service physical offices in Census CBSA 41740**, with a 1:1 correspondence to San
   Diego County and zero leakage in either direction. **29 institutions operate in all three California cash
   zones** and therefore hold **three separate 875-bundle exemptions — 2,625 bundles, expiring unused each
   quarter** (§4.4). No cash-forecasting product read here puts any of that on a map.
4. **Where the geography is not published, the app says so rather than guessing.** The **Los Angeles /
   San Francisco zone split is not published anywhere**; §4.4 measures the size of that silence — **4,958 of
   5,384 offices**, and a nearest-office proxy would sort them **2,743 / 2,215**, which the app deliberately
   **does not use**. Those offices render `zone unstated` in the legend, in every popup and in every export,
   and the exemption gauge is shown only for the sub-zone, where the denominator is real.
5. **The straight-line simplification is quantified rather than disclaimed.** §4.5 measures a real 24-leg run
   across the San Diego sub-zone: straight-line **626.22 km**, driven **785.75 km**, **×1.255**, per-leg
   **1.10–1.71**. The header prints the factor. A per-km tariff term priced on straight-line distance
   **under-bills the same run by 20.3 %**, which is exactly why the app prices per **stop, bag, hour,
   transaction and value** — the terms the contract actually uses — and treats distance as context, not as
   the money. §4.6 measures what refusing to reorder costs (**42.8 %** on a six-stop sample) and prints that
   as *forgone*, so the refusal is a stated trade rather than a hidden limitation.

### 2.4 Capability sweep — every capability, used or refused with a reason

| Capability | Where this design uses it — or why not |
|---|---|
| **Registry widgets** | |
| `map` | The full-bleed hero. The only place the estate, the cash zones and the run are spatial. |
| `table` | The MANIFEST — source-bound, `rowSelect` adopt/release, ordered by `STOP_SEQ` and never re-sorted into a ranking. |
| `kpi` | The eight cost cells (four terms × proposed/committed), all `stat`-bound, plus the header as-of stamp. |
| `gauge` | The **exemption meter** — bundles used against 875 for the sub-zone, quarter to date. A radial arc, deliberately **not** a horizontal utilisation bar, which is a sibling product's device (§2.0). |
| `chart` | The **cash curve** (`kind:"line"`), the linked series the `time-player` silhouette requires. |
| `feature-info` | Cash-point detail under the manifest, tracking the shared source's selection with **no connection at all**. |
| `filter` | The two header selectors — cash zone, carrier. |
| `text` | Title, tariff notice, the distance-basis caption, the unpublished-split caption, the rate card body, the manifest note, the footer. This app has more printed prose than a dashboard because every number here needs a provenance sentence beside it. |
| `button` | `[Export run sheet]` and `[Commit plan]`. |
| `card` | The cost card, the rate card and the curve card — this silhouette floats cards **over** a full-bleed map, so a bordered container is structural rather than decorative (the opposite of a boxed-map dashboard, where it would be noise). |
| `legend` | The standard cluster's Legend button (`G`); interactive, and the place the cash-state and `zone unstated` vocabulary is named in words. |
| `basemap` / `layer-panel` | The Layers and Basemap drawers of the standard map-controls cluster — always on, fixed top-right (zoom in · zoom out · home | layers · basemap · legend · full screen), configured by `mapControls` (no optional tools). The drawers are **resizable** (the library grip, 260–520 px, by drag or arrow key; the dragged width is session state). `Esc` closes a popup first (the record's popup and the *About the data* card), then an open drawer, then the app's own steps (legend filter → selection → time bar). Keyless catalog only (B4): the theme pair is `osm` / `osm-dark`. |
| `date-filter` | **Held as the named fallback** for `replenishment-bar` (§2.6). It gives the window and loses the motion, and motion is this template's signature — so it ships only if the app-local registry entry is refused. |
| `status-bar` | **Not used** — coordinates and scale are desk-analyst furniture; the only status this reader wants is the as-of stamp and the tariff version, both in the header. |
| `list` / `gallery` | **Not used** — `renderItem` is a function a JSON `AppLayout` cannot carry; the manifest is a source-bound `table` instead (§2.1b). |
| `sparkline` | **Not used standalone** — `kpi.sparkline` would carry the same shape, but a sparkline inside a cost cell invites reading a trend into a generated tariff. The one series in this app is the cash curve, and it is a full chart. |
| `stacked-bar` | **Not used** — its `series` prop is static and cannot follow the time bar, so a cost decomposition drawn with it would freeze at week one while every number above it moved. |
| `carto` | **Not used** — the CARTO category/formula chip rail is a stacking cross-filter chip row, which §2.0 bars here. |
| `query` | **Not used** — the header `filter` pair already publishes the scope every widget reads; a second where-builder is two sources of truth for one filter. |
| `analysis` | **Not used as a widget** — the straight-line legs are computed once at build time (§5.D). A planner must not be able to swap the distance basis from a tool panel, because the label and the basis have to change together (B2). |
| `weighted-overlay` | **Not used** — nothing here is scored by weights; the cost model is arithmetic over a contract, not a suitability surface. |
| `swipe` | **Not used** — the swipe divider is a scenario explorer's comparison device; proposed vs committed is compared **inside the cost card** (§2.0). |
| `data-actions` | **Not used** — its defaults include export-on-selection, which would let a run schedule leave the app outside the one deliberate export path (B1, and the security-sensitivity of a schedule). |
| `theme-switch` | Ledger dark ↔ print light, `initial` matched to `theme.mode`. |
| `page-nav` | **Not used** — one page. This app answers one question and adding a second surface would turn an argument into a suite. |
| `lang-switch` | **i18n / bilingual — deliberately not used: English-only product decision** (B11). No second locale, no RTL, no bilingual alias or label anywhere. |
| `measure` / `draw` / `coordinates` / `search` / `directions` / `print` / `near-me` / `add-data` / `bookmarks` / `controller` / `share` / `embed` / `video` / `image` / `menu` / `divider` / `elevation` | **Not used.** `measure`/`coordinates`/`bookmarks` are desk furniture on a page whose subject is a cost, not a place. `add-data`/`draw`/`share` are authoring affordances that have no business in an app holding a cash schedule — and `share` would mint a link to it (B1). `print` duplicates the one export path. `search` is refused twice: it needs an external geocoder (B4) and the header filter is the scope control. **`directions` is refused on principle** — it needs a routing provider, and B2/B3 forbid a route line and a reorder anywhere in this app. `image`/`video`/`embed`/`menu`/`divider`/`elevation` are editorial elements this silhouette has no band for. |
| `placeholder` | Used twice, labelled — one per §2.6 block, so the design ships either way. |
| **Layout nodes** | |
| `column` / `row` | The page spine: the hero band above, the time bar below; `row` with `mode:"fixed"` makes the hero band a positioning context for the floating cards. |
| `grid` | `columns:2` for the eight cost cells — the proposed/committed pairing **is** the grid. |
| `card` | The three floating cards (see above). |
| `panel` | The MANIFEST, docked left, `width:360` `minWidth:300` `maxWidth:520`, `collapsible` — a planner working the map alone collapses it, and the authored width is where it opens, not where it stays. |
| `responsive` | On the hero band and on both floating columns (§2.1, Phone). |
| `splitter` | **Not used** — a draggable divider between manifest and map would let the reader shrink the hero to a strip and destroy the silhouette; the panel's own grip gives the same freedom inside bounds. |
| `views` (+ `mapState`) | **Not used** — a `views` node swaps content and map state on a **discrete** selection, and this app's state is **continuous time** driven by the bar. Two navigations for one axis is one too many. |
| `window` | **Not used** — nothing in this decision belongs behind a modal, and a modal over a playing time bar is a stall. |
| `accordion` | **Not used** — no cost term may be hidden behind a disclosure triangle; the whole argument is that all four are visible at once. |
| `section` | **Not used** — no scroll page. |
| `flow-row` | **Not used** — its use is a wrapping chip row, barred by §2.0. |
| `animate` / `animateOptions` / `autoPlay` | **Entrance motion not used** — the page already moves, and a fade on a card that repaints every play frame reads as flicker. `views.autoPlay` is not applicable (no `views`). The **play** on the time bar is the motion, and it is content, not chrome. State motion from the theme stylesheet is kept (`--strata-motion-base` 140 ms). |
| App-shell `header` / `footer` / `splash` | All three used: the header carries the two printed captions and the tariff version, the footer carries the boundary notice and the two buttons, and the splash states the measured/generated split before anything is read. |
| **Interactivity** | |
| Triggers used | `filterChange` (both header selectors, and the time bar via its `onApplyFilter`), `rowSelect` (manifest adopt/release), `featureSelect` (map click), `categorySelect` (legend class click), `buttonClick` (export, commit). |
| Triggers not used | `brush` — the template offers chart-brush-back-to-the-bar, but a stacking brush is a sibling's device and, more decisively, brushing the **cash curve** would let a planner select a time window that disagrees with the bar's window; one clock, one control. `rangeSelect` — same reason. `extentChange` — a cost is a property of a **contract and a stop list**, not of a viewport; recomputing cost per delivered unit on pan would produce a number with no denominator anyone could name. `sketchComplete` — no `draw`. `hover` — every hover target here is also a click target and the popup is the answer. `timer` — the trigger exists but `<StrataApp>` does not yet mount a `TimerSource` from a `timer` connection, so freshness is done honestly with `refreshIntervalSeconds` (§7). `chartClick`, `recordsChange`, `countChange`, `pageChange`, `viewChange`, `mapClick`, `search`, `clear` — no behaviour here depends on them. |
| Actions used | `filter`, `zoomTo`, `flash` and `message` work today. `export` and `updateRecord` are **authored and degrading** — both are declared action types whose host wiring is not in place (§7). |
| Actions not used | `panTo` (the map should zoom to a stop, not drift), `viewInTable` (the manifest is always on screen), `showStatistics` (no `extentChange` to drive it — see above), `setUrlParam` (**refused on security grounds**: a deep link would put a cash-run scope in a URL, a browser history and a referer header), `showHide` (nothing is hidden), `selectByGeometry` (no sketch), `navigate` (one page). |
| `dataSource` linking | The spine. One `run_stops` source drives the manifest and all eight cost cells with **no connections at all**, scoped only by `where`; `cashpoints` drives the header as-of KPI and the `feature-info`; `cash_series` drives the curve; `crossship` drives the exemption gauge. `fromWidget` is not used — no widget here publishes records another consumes. |
| **Packages** | |
| `@strata/plugin-routing` | **`haversineMeters` only**, for the straight-line legs. `osrmProvider` and `esriRouteProvider` are **deliberately not used at runtime** (B2, B3, B4); the public OSRM host appears once, offline, in §4.5/§4.6 to calibrate the detour factor and to measure what refusing to reorder costs. `fetchIsochrone` **not used** — no ring, no catchment, no coverage claim anywhere in this app. `nearest` **not used** — it would answer *which depot is closest*, which is the guess B10 forbids. |
| `@strata/processing` | `aggregate` for the per-week cost roll-ups. `buffer`, `withinDistance`, `voronoi`, `hexbinDensity`, `hotspot`, `weightedOverlay`, `dotDensity`, `spatialJoin` **not used** — `voronoi` in particular would draw carrier territories the contract does not define, which is exactly the invented geography B10 exists to prevent. `pointsWithin` is used once at build time, to assign each cash point to the published sub-zone polygon. |
| `@strata/export` | `exportPDF` for the run sheet and `exportLayerData` (CSV) for the stop list, both carrying the distance basis, the tariff version, the published-rate block and a GENERATED stamp. `exportAtlas` **not used** — a run is one page, not a per-feature page set. `exportImage` **not used** — the PDF already carries the map. `share.js` **not used** (see `setUrlParam`). |
| `@strata/plugin-timeslider` | The **plugin** form is not used, because this app is on the React `<StrataApp>` path; the **`TimeSlider` control** from `@strata/core-map` is, wrapped as `replenishment-bar` (§2.6). |
| `@strata/plugin-search` / `@strata/plugin-statusbar` | **Not used** — `nominatimProvider` is an external runtime call the app cannot make from inside a bank's network (B4); the status bar is furniture this page has no room for. |
| `@strata/arcade` | One `valueExpression`, classing a cash point into `on_plan` / `runs_out_this_week` / `run_out` from `GEN_DAYS_OF_CASH` and the current window, so the renderer, the legend and the popup share one definition. |
| `@strata/i18n` | **i18n / bilingual — deliberately not used: English-only product decision.** |
| `@strata/auth-arcgis` / `@strata/feature-arcgis` | Referenced, not exercised in the template: `assertEsriBackend` guards `[Commit plan]`, which degrades to a `message` toast (B6). |
| `@strata/theme` | The structured `ThemeSpec` of §2.2 plus `hexToEsri` to emit the state palette into `drawingInfo`. |
| `@strata/data-source` | Four `layerId`-wrapped sources with `where` scoping. `StreamDataSource` **not used** — freshness here is a refresh, never a stream (B5). `FileDataSource` is the deployment path for a customer's tariff CSV. |

### 2.5 Connections

Twelve, so the app is alive on first render and every widget participates. The floor is three.

| # | from | trigger | to | action | options | What the user sees |
|---|---|---|---|---|---|---|
| 1 | `timebar` | `filterChange` | `map` | `filter` | `{ "layerId": "cash_series" }` | Pressing ▸ walks the calendar; every cash point repaints to its days-of-cash state for that business week, and sites crossing runout light up. **This is the signature.** |
| 2 | `timebar` | `filterChange` | `manifest` | `filter` | `{ "layerId": "run_stops" }` | The manifest repopulates with that week's proposed stops, renumbered from 1 in the order given — never re-sorted. |
| 3 | `timebar` | `filterChange` | `cash-curve` | `filter` | `{ "layerId": "cash_series" }` | The cash curve's window advances with the bar, so the chart and the map can never describe different weeks. |
| 4 | `timebar` | `filterChange` | `exemption` | `filter` | `{ "layerId": "crossship" }` | The exemption gauge accrues week by week toward 875 bundles and **snaps back to zero at the quarter boundary** — the one place in the app where the reset is shown rather than described. |
| 5 | `manifest` | `rowSelect` | `map` | `zoomTo` | `{ "layerId": "cashpoints" }` | Clicking a stop flies the map to that cash point and opens its popup; clicking the same row again releases it and the map clears. |
| 6 | `manifest` | `rowSelect` | `map` | `flash` | `{ "layerId": "cashpoints" }` | The stop pulses once on arrival, so the eye finds it among the week's numbered sequence. |
| 7 | `manifest` | `rowSelect` | `cash-curve` | `filter` | `{ "layerId": "cash_series" }` | The floating card loads **that site's** cash curve — the `featureSelect → series` half of the template's own wiring, reached from the manifest as well as from the map. |
| 8 | `map` | `featureSelect` | `cash-curve` | `filter` | `{ "layerId": "cash_series" }` | Clicking a cash point on the map loads the same curve, so the two entry points agree. |
| 9 | `sel-zone` | `filterChange` | `map` | `filter` | `{ "layerId": "cashpoints" }` | Choosing the San Diego sub-zone re-scopes the estate in place; choosing *zone unstated* shows the 4,958 offices whose cash zone the Federal Reserve does not publish, and the exemption gauge greys out because that denominator does not exist. |
| 10 | `sel-carrier` | `filterChange` | `manifest` | `filter` | — | Switching carrier re-scopes the week's stops, and all eight cost cells follow through the shared `run_stops` source with no further wiring. |
| 11 | `btn-sheet` | `buttonClick` | — | `export` | — | One button writes the run sheet: the week, the stops in manifest order, the four cost terms on both sides, the published-rate block, the distance basis, the detour factor, the tariff version and a GENERATED stamp on every generated input. **Degrades today, on both ends** — `button` has no `buttonClick` emitter and `defaultDispatchers` has no `export` dispatcher, so the shipped button is an app-local component calling `@strata/export` directly (§7). |
| 12 | `btn-commit` | `buttonClick` | — | `message` | `{ "text": "Plan held locally — committing needs a writable, authenticated ESRI backend.", "level": "warn" }` | `[Commit plan]` is honest about the read-only boundary. Behind a named writable ESRI backend the same button calls `updateRecord` on `run_stops` instead; without one it never pretends to have written (B6). |

**`site-detail` (`feature-info`) needs no connection and deliberately has none** — it tracks `rowSelect` and
`featureSelect` on the bus and the bound source's selection, so a manifest row *or* a map click fills the
same panel. The eight cost cells likewise carry **no connections**: they are `stat`-bound to one
`where`-scoped source, which is why the twelve above are behaviours rather than plumbing.

### 2.6 New-widget blocks (manifest §10.3), each with a day-1 fallback

**`replenishment-bar`** — the dominant bottom time bar the `time-player` silhouette is built around.
*Purpose:* register the **already-shipped** `TimeSlider` control from `@strata/core-map` as a widget, step it
in business weeks, and mark the quarter boundaries where the cross-shipping exemption resets.
*Props:* `min`, `max`, `step`, `mode` (`"instant"|"window"`), `windowSize`, `playIntervalMs`, `layers`
(`{id,timeField}[]`), plus one addition — `quarterBoundaries` (epoch-millis array) rendered as a tick.
*Emits:* `filterChange` per configured layer, from the control's own `onApplyFilter`.
*Honors:* `filter` (scope), `refresh`.
*`dataSource`:* none — it writes a time `definitionExpression` through the store, exactly as the control does.
*Delivery:* app-local, `mergeRegistry({ "replenishment-bar": ReplenishmentBar })`, a thin wrapper over
`TimeSlider` — **no new rendering code, and no core change**.
*Fallback (shipped):* a `date-filter` on `WEEK_START` with `dateMode:"range"`. It scopes correctly and it
does not play, which costs this design its signature. Recorded in §7 as the gap it is.

**`delta-pair`** — the headline that names the delta instead of making the reader subtract.
*Purpose:* compute one `stat` twice under two `where` clauses, divide each by a per-unit field, and render
the pair plus the signed difference in one tabular row.
*Props:* `label`, `unit`, `stat` `{field,op}`, `perField`, `aWhere`, `bWhere`, `aLabel`, `bLabel`.
*Emits:* `countChange` when the sign of the difference flips — the moment a planner is reading for.
*Honors:* `filter`, `refresh`.
*`dataSource`:* `sourceId` / `layerId`; it reads the source's filtered view twice.
*Fallback (shipped):* two `kpi`s side by side, `stat`-bound with the two `where` clauses. Correct, live, and
it leaves the subtraction to the reader — which for the one number the app exists to publish is a real loss.

A third gap is **not** proposed as a widget: `kpi.delta` and `stacked-bar.series` are static props on
existing widgets that the live `stat`/source path never updates. Those are defects in shipped widgets, not
missing widgets, and they are harvested in §7.

---

## 3. Data sources

Two lanes, kept apart on screen and in every export. **The measured lane** is published, federal, public
domain, and carries the positions and the geography. **The generated lane** is the bank's side of the
problem — cash, runs, carriers and the tariff — which is proprietary and, for a run schedule,
security-sensitive. A generated number is never added to a measured one (B7).

### 3.1 The measured lane

| Layer | Role | Authority | URL | Fields used | Vintage | The trap |
|---|---|---|---|---|---|---|
| `cashpoints` | **MEASURED.** The estate: 5,384 full-service physical offices — the real cash points a run visits, and the spine of the map | FDIC (federal, public domain) | `https://api.fdic.gov/banks/locations?filters=STALP:CA&limit=10000&format=json` | `CERT NAME OFFNAME UNINUM OFFNUM MAINOFF SERVTYPE ADDRESS CITY COUNTY STCNTY ZIP LATITUDE LONGITUDE ESTYMD BKCLASS CBSA_NO CBSA_METRO_NAME RUNDATE` | Index `locations_20260814090007`, created **2026-08-14** — the only vintage the endpoint publishes; `RUNDATE` is `08/14/2026` on every row | **T1** the documented host 301s · **T2** `SERVTYPE_DESC` carries 13 strings for 11 codes — group on numeric `SERVTYPE` · **T3** "cash point" is a definition: only 5,384 of 5,550 offices are full-service physical |
| — | **ABSENT.** The ATM class | — | `…/locations?filters=SERVTYPE_DESC:*ATM*` → `{"total":0}` · `…/banks/atms` → **404** | — | — | **T4** there is no public register of US bank ATMs, and OpenStreetMap is not a substitute (measured). This lane **renders empty with its citation** and is never synthesized (B8) |
| `cash_zones` | **MEASURED.** The published **San Diego cash sub-zone** — the one cost object in this app that is genuinely geographic | U.S. Census Bureau (TIGERweb) | `https://tigerweb.geo.census.gov/arcgis/rest/services/TIGERweb/tigerWMS_Current/MapServer/93` | `GEOID CBSA BASENAME NAME LSADC AREALAND AREAWATER CENTLAT CENTLON` | *Metropolitan Statistical Areas; January 1, 2025 vintage* | **T5** `objectIdFieldName` is `null` in the layer JSON and `OBJECTID` from a query — read the ids, bind read-only · **T6** the extent is `wkid 102100`, so never measure on this layer; all distance is geodesic on 4326 · **T7** `HU100`/`POP100` are `null` — the layer carries no population · **T8** the policy names the **2000-vintage** MSA definition while the service serves the **2025** one; they coincide for San Diego and **do not** for other sub-zones |
| `cash_zones` (unstated) | **MEASURED ABSENCE.** The rest of California, rendered `zone unstated` | — | — | derived: `CASH_ZONE` | — | **T9** the **Los Angeles / San Francisco zone split is not published**. 4,958 of 5,384 offices fall in that silence. A nearest-office proxy would sort them 2,743 / 2,215 and the app **must not use it** (B10) |
| `fedrates` | **MEASURED, non-spatial.** The published rate card — the only rates in this app that are not generated | Federal Reserve Banks (FRBservices) | `https://www.frbservices.org/resources/fees/cash-2026` · `https://www.frbservices.org/resources/financial-services/cash/currency-recirculation-policy/` · `…/faq/recirculation-policy.html` · `…/faq/coin-currency.html` | cross-shipping **$8.00/bundle** (codes 63031/63032/63035) · de minimis **875 bundles/quarter/zone** · **$10s and $20s only** · UCAP **$35**/access · **bundle = 1,000 notes = 2.20 lb** | **Effective 1 January 2026**; recirculation fees not reflected until **April 2026** billing statements | **T10** the fee schedule is itself **geographically differentiated** — a second billing-code set (63033/63034/63036) exists for **Phoenix** · **T11** the published sub-zone table carries a state error (a sub-zone listed as *Las Vegas, **NM*** with a Los Angeles processing office and a 1.95 m population) — transcribe the table, do not repair it silently |

> **Data refresh, 2026-10-13.** The figures above are the research probe's. The shipped app was refreshed by
> re-running `build/fetch-data.mjs` against the same two URLs: FDIC index **`locations_20261009090008`**
> (created 2026-10-09): **5,539** CA offices, **5,371** cash points (`SERVTYPE` 11/12), **425** in the San Diego
> sub-zone and **4,946** zone unstated. TIGERweb MSA 41740 has the **same geometry** but now describes itself as
> *Metropolitan Statistical Areas; January 1, **2026** vintage* (six reads out of six). The §4.5 detour factor was
> re-measured on the refreshed sample at **×1.273** over 24 legs (763.18 km straight, 971.69 km driven, per
> leg 1.10–1.71, 13.49 h free-flow). §4.6's forgone reorder reproduced exactly (**42.8 %**). Full table:
> `app/README.md`, the 2026-10-13 data-refresh note.

### 3.2 The generated lane

**Rule for all of it:** synthetic · **seeded (`20260818`, recorded in §5.B so the numbers reproduce)** ·
derived from published *figures* rather than from published *geometry* · keyed so it cannot attach to the
wrong feature · **labelled on screen** with a persistent notice, never a status-line whisper.

| Layer / table | What it carries | Derivation and label |
|---|---|---|
| `cashpoints` (generated columns) | `GEN_DAYS_OF_CASH` `GEN_CASH_STATE` `GEN_LOAD_USD` `GEN_DENOM_MIX` `GEN_DWELL_MIN` `GEN_AS_OF_EPOCH` | Joined onto the **real** FDIC office on `UNINUM`. Every generated column is prefixed `GEN_` and stamped `GENERATED 2026-08-18`; the popup separates *published register* from *generated demonstration* with a rule between them. **Positions are never generated** (B8). |
| `run_stops` | `RUN_ID WEEK_START STOP_SEQ UNINUM SITE_NAME PLAN_STATE GEN_CARRIER GEN_LOAD_USD GEN_BAGS GEN_DWELL_MIN LEG_KM_STRAIGHT DIST_BASIS GEN_COST_SERVE_USD GEN_COST_CARRY_USD GEN_COST_EMERGENCY_USD XSHIP_FEE_USD GEN_COST_TOTAL_USD GEN_DELIVERED_USD` | The week's manifest, `PLAN_STATE ∈ {proposed, committed}`. `STOP_SEQ` is the **order given**, never computed. `LEG_KM_STRAIGHT` is geodesic haversine and `DIST_BASIS` is a real field carrying the string, so the basis reaches the popup and the export. **Security-sensitive** — never reaches an unauthenticated surface, and `share`/`setUrlParam` are refused for this reason (§2.4). |
| `run_legs` | `RUN_ID WEEK_START FROM_SEQ TO_SEQ KM_STRAIGHT DIST_BASIS` | LineStrings between consecutive stops — **two vertices each**, so the geometry itself cannot be mistaken for a road path. |
| `cash_series` | `UNINUM WEEK_START GEN_DAYS_OF_CASH GEN_RUNOUT_FLAG` | The cash curve. Weekly grain, matching the bar's step. Runout is where the curve crosses zero, computed, not flagged by hand. |
| `tariff` | `TARIFF_ID EFFECTIVE_DATE PER_STOP PER_BAG PER_KM PER_HOUR PER_TXN VALUE_BP MIN_CHARGE DISCOUNT_PCT SURCHARGE_PCT EMERGENCY_PREMIUM` | **The most invented object in this app, and it is the heart of it.** The *structure* is taken from the published shape of CIT contracts — per-stop, per-bag, per-route and value-based pricing, contract discounts and surcharges, separately billed out-of-scope and emergency fees; the *numbers* are ours. Persistent notice: *"Illustrative tariff — structure only, not any carrier's rates."* A `per-transaction` term is carried because the market is moving to it and a distance-only model would price the wrong contract (§1.0e). |
| `crossship` | `CERT CASH_ZONE QUARTER DENOM GEN_BUNDLES_QTD EXEMPT_BUNDLES FEE_PER_BUNDLE XSHIP_EXEMPT_PCT XSHIP_FEE_USD` | A **generated bundle volume priced at a published rate**. `EXEMPT_BUNDLES` is **875** and `FEE_PER_BUNDLE` is **8.00** — those two are measured, and the cost card says so on the line itself (§2.3(2)). Only `DENOM ∈ {10,20}` rows exist, because the policy covers only those two denominations. |

**Two sources named in the original brief and struck.** The **road network (OSM / national roads)** is
struck: the app computes no route, so it needs no network, and the only public substrate it has is the
estate (§1.0c). A **routing service** is struck for the same reason plus a security one — a public router
would transmit the customer's stop sequence, i.e. **where cash will be and when**, to a third party.

---

## 4. Verify — the commands and their literal responses

Probed **2026-08-18** from a clean shell. Every output below is literal terminal output from this build, not
a paraphrase and not a citation of another document. Traps are numbered `T1…T14` and are cited by §3, §5
and §6.

### 4.1 The estate — FDIC BankFind locations, California

```
$ curl -sL "https://api.fdic.gov/banks/locations?filters=STALP:CA&limit=1&format=json"
{"meta":{"total":5550,"parameters":{"filters":"STALP:CA","limit":"1"},
 "index":{"name":"locations_20260814090007","createTimestamp":"2026-08-14T11:41:58Z"}},
 "data":[{"data":{"ZIP":"95202","CBSA_NO":"44700","CBSA_METRO_NAME":"Stockton, CA",
 "BKCLASS":"NM","FI_UNINUM":1012,"LONGITUDE":-121.287809964869,"STNAME":"California",
 "COUNTY":"San Joaquin","MAINOFF":1,"OFFNAME":"Bank of Stockton","RUNDATE":"08/14/2026",
 "NAME":"Bank of Stockton","UNINUM":1012,"SERVTYPE":11,"STCNTY":"06077",
 "SERVTYPE_DESC":"Full Service - Brick and Mortar","CITY":"Stockton","ADDRESS":"301 E Miner Ave",
 "CERT":"1536","STALP":"CA","LATITUDE":37.9567550113223,"OFFNUM":0,"ESTYMD":"08/12/1867","ID":"1012"}}],
 "totals":{"count":5550}}
```

Full pull with the field set this app binds, then counted (probe steps 2–6):

```
$ curl -sL "…/locations?filters=STALP:CA&limit=10000&format=json&fields=CERT,NAME,OFFNAME,UNINUM,
            OFFNUM,MAINOFF,SERVTYPE,ADDRESS,CITY,COUNTY,STCNTY,ZIP,LATITUDE,LONGITUDE,ESTYMD,
            BKCLASS,CBSA_NO,CBSA_METRO_NAME,CBSA_METRO_FLG,RUNDATE"
HTTP 200  2712153B  5.19s

meta.total = 5550 | index {'name': 'locations_20260814090007', 'createTimestamp': '2026-08-14T11:41:58Z'}
rows returned = 5550
fields(21): ADDRESS BKCLASS CBSA_METRO_FLG CBSA_METRO_NAME CBSA_NO CERT CITY COUNTY ESTYMD ID
            LATITUDE LONGITUDE MAINOFF NAME OFFNAME OFFNUM RUNDATE SERVTYPE STCNTY UNINUM ZIP
full-service physical (11/12): 5384
distinct CBSA on physical offices: 35
   31080 Los Angeles-Long Beach-Anaheim, CA          1912
   41860 San Francisco-Oakland-Berkeley, CA           793
   40140 Riverside-San Bernardino-Ontario, CA         444
   41740 San Diego-Chula Vista-Carlsbad, CA           426
   40900 Sacramento-Roseville-Folsom, CA              300
   41940 San Jose-Sunnyvale-Santa Clara, CA           292
   37100 Oxnard-Thousand Oaks-Ventura, CA             115
   23420 Fresno, CA                                   109
   42220 Santa Rosa-Petaluma, CA                       91
   44700 Stockton, CA                                  87
   42200 Santa Maria-Santa Barbara, CA                 85
   33700 Modesto, CA                                   77
physical offices with NO CBSA_NO: 66
```

CORS, probed with an `Origin` header (probe step 7):

```
$ curl -sI -H "Origin: http://localhost:5173" ".../locations?filters=STALP:CA&limit=1&format=json"
HTTP/1.1 200 OK
Access-Control-Allow-Origin: *

$ curl -s -X OPTIONS -H "Origin: http://localhost:5173" -H "Access-Control-Request-Method: GET" \
       "https://api.fdic.gov/banks/locations"
HTTP/1.1 204 No Content
Access-Control-Allow-Methods: GET,HEAD,PUT,PATCH,POST,DELETE
Access-Control-Allow-Origin: *
```

> **T1 — the documented BankFind host has moved.** `banks.data.fdic.gov/api/locations` answers **HTTP 301**
> to `api.fdic.gov/banks/…`; a client that does not follow redirects gets the bare body *"Moved Permanently.
> Redirecting to …"* and no data. Bind `api.fdic.gov` directly. `limit` is hard-capped at 10,000 —
> California's 5,550 fits in one page; a national build (78,090) needs offset paging.
>
> **T2 — `SERVTYPE_DESC` carries 13 distinct strings for 11 numeric codes** (`'FULL SERVICE - BRICK AND
> MORTAR'` 5,107 against `'Full Service - Brick and Mortar'` 110, and two administrative spellings). A
> `uniqueValue` renderer or a `GROUP BY` on the description produces **13 classes**, splits the main class
> in two, and makes a cash-point count silently disagree with itself. **Render, filter and group on numeric
> `SERVTYPE`; put the label in the field alias.**
>
> **T3 — "cash point" is a definition, not a fact.** Only **5,384 of 5,550** offices are full-service
> physical; the remainder is loan-production, administrative, trust and *home banking* offices, none of
> which a truck stops at. This app's estate is the 5,384, stated on screen.

### 4.2 The ATM class — is there a public register? No, and this decides the map

```
$ curl -sL "https://api.fdic.gov/banks/locations?filters=SERVTYPE_DESC:*ATM*&limit=1&format=json"
{"meta":{"total":0,"parameters":{"filters":"SERVTYPE_DESC:*ATM*","limit":"1"},
 "index":{"name":"locations_20260814090007","createTimestamp":"2026-08-14T11:41:58Z"}},
 "data":[],"totals":{"count":0}}
HTTP 200

$ curl -sL "https://api.fdic.gov/banks/atms?limit=1"
HTTP 404
```

OpenStreetMap, probed as a candidate substitute:

```
$ curl -s -X POST https://overpass-api.de/api/interpreter --data-urlencode \
  'data=[out:json][timeout:240];node["amenity"="atm"](32.5,-124.5,42.1,-114.1);out tags;'
HTTP 200 430228B

nodes with amenity=atm in CA bbox = 1896   osm base = 2026-08-18T08:41:16Z
  operator 1287 (67.9%) · brand 1010 · name 667 · opening_hours 220 · cash_in 334
  ref 4 (0.2%)   <- the machine identifier a cash system would key to
```

Completeness, using the FDIC estate as its own denominator — every full-service branch has at least one ATM
before a single off-premise machine is counted:

```
institution                                    FDIC branches   OSM ATMs
JPMorgan Chase Bank, National Association                855        152
Wells Fargo Bank, National Association                   754        288
Bank of America, National Association                    677        314
U.S. Bank National Association                           562         52
Citibank, National Association                           271         25
```

> **T4 — there is no public register of US bank ATMs, and OpenStreetMap is not a substitute.** Zero FDIC
> location records **nationally** carry a service type mentioning ATM, and there is no ATM endpoint. The
> crowd-sourced alternative carries the machine reference on **4 of 1,896 nodes (0.2 %)** — nothing to key
> a cash level to — and lists **152 Chase ATMs against 855 Chase branches**, under a fifth of what the
> branch estate alone implies.
>
> **The design consequence, and it is the sharpest one in this section.** This app's subject is *where cash
> moves*. A generated ATM position is the one generated value that would be actively misleading here, so
> **this app builds no ATM estate at all**: its cash points are the **5,384 published full-service physical
> offices**, whose positions and identities are real, and the ATM lane renders **empty with this citation**
> (B8). Branch and ATM are never merged into one "service point" class.

### 4.3 The published rate card — read on the Federal Reserve's own pages

```
$ curl -sL "https://www.frbservices.org/resources/fees/cash-2026"        # HTTP 200  103051B
--- Uniform Cash Access Policy (UCAP) ---
Service        Billing Code                Fee (per access)
UCAP Fee       Orders 63705 / Deposits 63706        $35
"Depository institutions are charged a $35 fee per deposit or order access that exceeds the
 basic level of free service."

--- Currency Recirculation Policy ---
"Note: The fees shown below will not be reflected until April 2026 billing statements."
Service                            Billing Code             Fee (per bundle)
Cross-Shipping                     63031   Phoenix 63033           $8.00
Cross-Shipping Adjustment Fee      63032   Phoenix 63034           $8.00
Cross-Shipping Circumvention Fee   63035   Phoenix 63036           $8.00
"Depository institutions are charged a $8.00 fee per bundle on cross-shipped orders or deposits."
Effective January 1, 2026
```

```
$ curl -sL "https://www.frbservices.org/resources/financial-services/cash/currency-recirculation-policy/"
Quick Reference Guide
Covered Denominations:   $10, $20
De Minimis Exemption:    875 bundles per quarter
Subzones:  Albuquerque, Anchorage, Central Florida, Charleston, Columbus, Grand Rapids,
           Honolulu, Indianapolis, Las Vegas, Raleigh-Durham-Chapel Hill, San Diego and
           McAllen-Edinburg-Mission (South Texas).
```

```
$ curl -sL ".../resources/financial-services/cash/faq/recirculation-policy.html"
"Cross-shipping occurs when a DI deposits fit currency and orders the same denomination within the
 same business week (Monday-Friday) and within the same Federal Reserve zone or sub-zone."
"Under the policy, the first 875 bundles of combined $10s and $20s that an institution cross-ships in
 a given Federal Reserve Bank zone or sub-zone each quarter is not subject to the recirculation fee.
 ... Any unused exemption expires at the end of the quarter and is not transferable."
"The Federal Reserve Banks provide cross-shipping reports monthly, but fees and the de minimis
 exemption are applied on a quarterly basis."
"For example, a bank with activity in both the Los Angeles zone and San Diego sub-zone will have its
 San Diego cross-shipping calculated separately from its activity in the Los Angeles zone."
"Endpoints are assigned to a sub-zone if their zip code is in the metropolitan area of the sub-zone,
 as defined by the Census Bureau[3]. Otherwise, they are assigned to the zone of the Federal Reserve
 Office that provides currency services to the endpoint."
 [3] Census Bureau Ranking Tables for Metropolitan Areas: Population in 2000, and Population Change
     from 1990 to 2000, number PHC-T-3.

--- the sub-zone table, transcribed as published ---
MSAs >125 Miles from FRB w/population >1,000,000
   125   San Diego, CA                        Los Angeles     3,095,313
   270   Raleigh--Durham--Chapel Hill, NC     Charlotte       1,634,847
   156   Grand Rapids, MI                     Detroit           988,938
MSAs >250 Miles from FRB w/population >500,000
   275   Las Vegas, NM                        Los Angeles     1,951,269
   270   Albuquerque, NM                      El Paso           887,077
```

```
$ curl -sL ".../resources/financial-services/cash/faq/coin-currency.html"
Strap  =   100 notes = 3.52 ounces
Bundle = 1,000 notes = 2.20 pounds
Brick  = 4,000       = 8.80 pounds
SOURCE: us.currency.gov, The Weight of a Banknote
```

The rate card in the units a cash planner works in (derived from the four responses above; no new source):

```
 $10 bundle: 1000 notes = $10,000 face = 2.20 lb | fee $8.00 = 0.0800% of face =  8.0 bp
 $20 bundle: 1000 notes = $20,000 face = 2.20 lb | fee $8.00 = 0.0400% of face =  4.0 bp
 quarterly de-minimis 875 bundles of $10 =  $8,750,000 face, 1,925 lb
 quarterly de-minimis 875 bundles of $20 = $17,500,000 face, 1,925 lb
   500 bundles beyond the exemption ->  $4,000.00 in fees ($10,000,000 face at $20)
 5,000 bundles beyond the exemption -> $40,000.00 in fees ($100,000,000 face at $20)
```

> **T10 — the national fee schedule is itself geographically differentiated.** Each cross-shipping fee
> carries a **second billing code for Phoenix** (63033 / 63034 / 63036) beside the national one
> (63031 / 63032 / 63035). A cost model that treats the fee as one flat national line will reconcile
> against the wrong billing code for one metropolitan area. This app carries the code as a field.
>
> **T11 — the authoritative sub-zone table contains a state error, and it must be transcribed, not
> repaired.** The row reads *"Las Vegas, **NM**"* with a **Los Angeles** processing office, 275 miles, and a
> population of **1,951,269** — a population and a servicing office that belong to Las Vegas, **NV**, not to
> the New Mexico town. The app transcribes what is published and flags the row; silently "fixing" an
> authority's table is how a build starts asserting things no page says.
>
> **T8 — the sub-zone geography is keyed to a superseded MSA vintage.** The rule assigns endpoints by ZIP
> to *"the metropolitan area of the sub-zone, as defined by the Census Bureau"*, and the footnote names
> **PHC-T-3, population in 2000**. The live TIGERweb service serves the **January 1, 2025** delineation.
> For San Diego the two coincide (§4.4 measures the coincidence rather than assuming it); for
> *"Central Florida (Sarasota-Bradenton, Orlando, Tampa)"* and *"South Texas (McAllen-Mission,
> Brownsville-Harlingen)"* they plainly do not — those are **bundles of MSAs**, not one CBSA. A national
> build must carry the 2000-vintage crosswalk; this California build states the vintage on screen.

### 4.4 The cash-zone geography — what is published, and what is not

```
$ curl -s "https://tigerweb.geo.census.gov/arcgis/rest/services/TIGERweb/tigerWMS_Current/MapServer/93?f=json"
{'name': 'Metropolitan Statistical Areas', 'type': 'Feature Layer', 'objectIdFieldName': None,
 'geometryType': 'esriGeometryPolygon', 'maxRecordCount': 100000, 'capabilities': 'Map,Query,Data',
 'description': 'Metropolitan Statistical Areas; January 1, 2025 vintage',
 'copyrightText': 'Source: U.S. Census Bureau'}
fields: MTFCC OID GEOID CBSA BASENAME NAME LSADC FUNCSTAT AREALAND AREAWATER CSA STGEOMETRY
        CENTLAT CENTLON INTPTLAT INTPTLON HU100 POP100 OBJECTID
extent sr: {'wkid': 102100, 'latestWkid': 3857, ...}

$ .../93/query?where=NAME LIKE 'San Diego%'&returnCountOnly=true   -> {"count":1}
$ .../93/query?where=NAME LIKE 'San Diego%'&returnIdsOnly=true     -> objectIdFieldName "OBJECTID", [139]
$ .../93/query?where=NAME LIKE 'San Diego%'&outFields=*&returnGeometry=false
{"MTFCC":"G3110","OID":"2629034687907783","GEOID":"41740","CBSA":"41740",
 "BASENAME":"San Diego-Chula Vista-Carlsbad, CA","NAME":"San Diego-Chula Vista-Carlsbad, CA Metro Area",
 "LSADC":"M1","FUNCSTAT":"S","AREALAND":"10906073133","AREAWATER":"815942357",
 "CSA":null,"CENTLAT":"+33.0281014","CENTLON":"-116.7698832","HU100":null,"POP100":null,"OBJECTID":139}

$ .../93/query?where=GEOID='41740'&outFields=GEOID,NAME&returnGeometry=true&outSR=4326&f=geojson
HTTP 200 52584B | FeatureCollection, 1 feature, Polygon, 1284 vertices
extent lon -117.611081..-116.080880  lat 32.529508..33.505379

$ curl -sI -H "Origin: http://localhost:5173" ".../MapServer/93?f=json"
HTTP/1.1 200
Access-Control-Allow-Origin: http://localhost:5173
Access-Control-Allow-Credentials: true
$ curl -X OPTIONS -H "Origin: http://localhost:5173" -H "Access-Control-Request-Method: GET" .../93/query
HTTP/1.1 200 OK          <- and no Access-Control-Allow-Origin at all
```

The sub-zone against the estate — is the published MSA the same object the ZIP rule would produce?

```
CBSA 41740 offices (full-service physical): 426
  distinct COUNTY in 41740:               ['San Diego']
  STCNTY 06073 (San Diego County) offices: 426
  in 41740 but not county 06073: 0
  in county 06073 but not 41740: 0
  distinct ZIP in 41740: 77
  distinct institutions (CERT) inside the sub-zone: 42
      81  JPMorgan Chase Bank, National Association
      70  Wells Fargo Bank, National Association
      68  U.S. Bank National Association
      55  Bank of America, National Association
      21  Zions Bancorporation, N.A.
      16  Citibank, National Association
  estate extent inside the sub-zone: lat 32.545117..33.380937  lon -117.376545..-116.751150
```

The published distance threshold, checked against real geometry. The 12th District's two California cash
offices, geocoded against the Census address ranges:

```
$ curl -sL "https://geocoding.geo.census.gov/geocoder/locations/address?street=101 Market St
            &city=San Francisco&state=CA&zip=94105&benchmark=Public_AR_Current&format=json"
benchmark "Public Address Ranges - Current Benchmark" | matches 1
101 MARKET ST, SAN FRANCISCO, CA, 94105 -> {'x': -122.395585155691, 'y': 37.793677025821}

$ ... street=950 S Grand Ave&city=Los Angeles&state=CA&zip=90015 ...
950 S GRAND AVE, LOS ANGELES, CA, 90015 -> {'x': -118.259907876563, 'y': 34.043656753067}
```

```
--- geodesic distance from the LA Fed cash office (950 S Grand Ave) ---
  San Diego sub-zone offices n=426  min 73.9  median 103.4  max 125.3 mi
  the published threshold for this sub-zone is ">125 Miles from FRB"; measured max 125.3 mi

--- the UNPUBLISHED Los Angeles / San Francisco zone split, measured ---
  offices outside the San Diego sub-zone: 4958
  nearer the LA office: 2743   nearer the SF office: 2215
  within 25 mi of equidistant (the band no published rule resolves): 64
  counties touched by that band: ['Fresno','Inyo','Kings','San Luis Obispo','Tulare']
  offices with NO CBSA at all (the ZIP-in-MSA rule cannot assign them): 66 in 11 counties

--- the exemption arithmetic, on the same estate ---
  offices by cash zone (* = the unpublished split, nearest-office proxy, NOT used by the app):
     Los Angeles zone*      2743
     San Francisco zone*    2215
     San Diego sub-zone      426
  institutions with offices in n distinct zones: {1: 101, 2: 34, 3: 29}
  institutions spanning >1 zone: 63 of 164
  institutions with at least one office in the San Diego sub-zone: 42
    of those, ALSO in the Los Angeles zone (two separate 875-bundle exemptions): 36
  institutions in all three CA zones: 29
    -> BMO, Balboa Thrift and Loan, Banc of California, Bank of America, Bank of Hope, Banner Bank,
       California Bank of Commerce, Cathay Bank, Citibank, Citizens Bank, Citizens Business Bank,
       City National Bank, Columbia Bank, East West Bank, Fifth Third Bank, ...
  29 institutions x 3 CA zones x 875 = 76,125 bundles of exemption held inside California
```

> **T5 — the MSA layer reports `objectIdFieldName: null` in its own JSON and `OBJECTID` from a query.**
> Read the ids; bind read-only. Never assume the OID on a service you did not publish.
>
> **T6 — the layer's extent is `wkid 102100` (Web Mercator).** Never measure `Shape__Length` or any
> distance on it. Every distance in this app is geodesic haversine on EPSG:4326 coordinates.
>
> **T7 — the MSA layer carries no population.** `HU100` and `POP100` are `null` on the San Diego record.
> The sub-zone's published population (3,095,313, April 2010) comes from the Federal Reserve's own table
> (§4.3) and is captioned with that date — it is **not** available from the boundary service, and a build
> that assumed it was would ship an empty field.
>
> **T9 — the Los Angeles / San Francisco cash-zone split is not published, and the silence is most of the
> state.** The published rule assigns an endpoint by ZIP only when it falls in a **sub-zone** MSA;
> otherwise the endpoint belongs to *"the zone of the Federal Reserve Office that provides currency
> services"* — an assignment that lives on the institution's own FedLine record and nowhere public. That
> leaves **4,958 of 5,384 California offices unassignable from public data**, plus **66** that carry no
> CBSA at all. A nearest-office proxy is available and looks respectable (2,743 / 2,215, with only 64
> offices inside a 25-mile ambiguity band) — **and the app does not use it**, because a cross-shipping bill
> is a real invoice and a guessed zone would produce a confident wrong number. Those offices render
> `zone unstated`, and the exemption gauge greys out when the scope includes them (B10).
>
> **T12 — the TIGERweb OPTIONS preflight returns 200 with no `Access-Control-Allow-Origin`** while the
> simple GET echoes the origin. A preflighted request (any custom header) fails; a plain GET succeeds. This
> app downloads the layer at build time (B4), which sidesteps it entirely — but a runtime binding would
> fail intermittently and look like a network problem.

### 4.5 The straight-line label, quantified

The app draws no route. That decision is only honest if the size of the simplification is known, so it was
measured **once, offline, on published branch coordinates** — never on a customer stop sequence, and never
at runtime (B4). A fixed, reproducible sample: the 426 sub-zone offices ordered by `UNINUM`, every 17th
taken, giving 25 stops and 24 consecutive legs.

```
$ curl -sL "https://router.project-osrm.org/route/v1/driving/<lon,lat>;<lon,lat>?overview=false"   x24
legs measured: 24  failed: 0
straight-line total    626217 m  (626.22 km)
driven total           785748 m  (785.75 km)
driven / straight  ratio  min 1.10  median 1.24  mean 1.28  max 1.71
AGGREGATE detour factor for this 24-leg run: 1.255  (straight-line understates by 25.5%)
OSRM free-flow driving duration for the same order: 40421 s = 11.23 h (no traffic model, no dwell)
```

> **T13 — straight-line distance understates a real cash run by a quarter, and the error is not uniform.**
> ×1.255 in aggregate, but **1.10 to 1.71 leg by leg**, so a per-leg correction factor would be wrong on
> every leg while looking right on the total. Two consequences, both in the design: the header **prints the
> factor** rather than hiding behind the disclaimer (B2), and the tariff prices per **stop, bag, hour,
> transaction and value** — the terms the contract actually uses — because a per-km term priced on
> straight-line distance **under-bills the same run by 20.3 %**.
>
> And the duration line is the reason for the ETA rule: **11.23 h of free-flow driving with no traffic
> model and no dwell at any stop.** An ETA that does not add modelled service time is not an estimate, it
> is a floor, and the app either includes `GEN_DWELL_MIN` or says on screen that it excludes it.

### 4.6 What refusing to reorder costs — measured, so the refusal is a stated trade

The same public host, the same offline session, six stops from the same fixed sample:

```
=== route  (waypoints in the order given)
  code: Ok | 6 waypoints, order preserved
  distance 173789 m  duration 8587 s

=== trip   (?source=first&roundtrip=false — the TSP service)
  code: Ok
  waypoint_index (the REORDERING): [0, 5, 3, 4, 2, 1]
  distance  99376 m  duration 5635 s
```

> **T14 — a public routing host will reorder a stop list, and the saving is large.** `/trip` re-sequenced
> six stops for **99,376 m against 173,789 m — a 42.8 % distance reduction**. Three things follow, and the
> first is the one that decides the design. **(1)** The reorder request transmits the **entire stop
> sequence** — where cash will be, and in what order — to a third-party host. In this category that is a
> security finding, not a rate-limit inconvenience, and it is why no runtime call is made (B4). **(2)** The
> reorder is an operational decision belonging to the carrier and the crew, taken against constraints
> (crew hours, vault windows, site access, risk routing) that no public router models; a cost-analytics
> layer that re-sequenced someone else's armoured run would be asserting authority it does not have (B1).
> **(3)** `@strata/plugin-routing`'s `RoutingProvider.route(waypoints)` contract takes an **ordered** list
> and returns one `RouteResult` — **the plugin exposes no trip/TSP surface at all**, so the capability is
> not one this app is quietly declining to wire; it is one nobody in this stack has. The app prints
> **42.8 % forgone** in the run sheet, so the trade is on the record rather than hidden (B3).

---

## 5. Build steps

**Path: the React `<StrataApp config={AppLayout}>` engine.** An app-shell `header` and `footer`, a `splash`,
a structured `ThemeSpec`, `panel`/`card` layout nodes, source-linked `stat` KPIs, declarative `connections`
and an **app-local registry override** (`mergeRegistry`, §2.6) are all engine features. The house vanilla
pattern has none of them and would mean hand-rolling the theme compiler, the bus and the widget registry.
The map spec stays a plain `layers.json` and is never merged into the `AppLayout`.

### Guided wizard — the prompts that assign the app's defaults

| # | Question | Options → **default** | What the default assigns |
|---|---|---|---|
| 1 · App | Title? | free → **"ATM Cash & Service Routing"** | header title, splash, PDF header |
| 2 · Market | Estate region? | **California (statewide)** · the San Diego sub-zone only · one county set | the FDIC filter, `initialState.viewpoint`, the zone selector's domain |
| 3 · Cash points | Estate source? | **FDIC BankFind, built in** · my FeatureServer · a Data-Store upload | the `cashpoints` layer and its vintage caption (T1–T3) |
| 4 · ATM class | Include an ATM estate? | **no — the lane renders empty with its citation** · my own asset register | whether an ATM class exists at all (T4, B8). *Generated ATM positions are not offered.* |
| 5 · Cash zones | Draw the Federal Reserve cash geography? | **yes — the published San Diego sub-zone, the rest `zone unstated`** · off | the `cash_zones` layer, the legend's unstated row, the exemption gauge's scope (T8, T9, B10) |
| 6 · Calendar | Demonstration period? | **2026-07-01 → 2026-09-30, one business week per step** · two quarters · a custom range | the time bar's `min`/`max`/`step` and `quarterBoundaries` |
| 7 · Tariff | Tariff source? | **illustrative, generated and labelled** · a CSV of my own contract rates (`FileDataSource`) | the `tariff` table and the persistent tariff notice (B7) |
| 8 · Terms | Which cost terms? `[multi]` | **serve + carry + emergency + cross-shipping** · any subset (serve is mandatory) | the cost card's grid, and which `GEN_COST_*` columns are generated |
| 9 · Cross-shipping | Model it? | **yes — published rate, generated volume** · off | the `crossship` table, the exemption gauge, the rate card (§4.3) |
| 10 · Distance | Basis? | **straight-line (labelled), detour factor ×1.255 printed** · a self-hosted OSRM/Valhalla URL inside the perimeter | whether `LEG_KM_STRAIGHT` or a driven distance fills the field, and **what `DIST_BASIS` says** — the two change together or neither does (B2) |
| 11 · Refresh | Feed cadence? | **300 s** · 120 s · 900 s | `refreshIntervalSeconds` and the as-of stale threshold (B5) |
| 12 · Write-back | Writable ESRI backend? | **none → propose-only, plan held locally** · a named backend URL | whether `[Commit plan]` calls `updateRecord` or raises a `message` toast (B6) |
| 13 · Theme | Mode? | **ledger dark** · print light | the `ThemeSpec` and the `theme-switch` `initial` |

Echo the choices — *"California · FDIC cash points · no ATM class · sub-zone drawn, rest unstated · Q3 2026
weekly · illustrative tariff · four cost terms · cross-shipping on · straight-line ×1.255 · 300 s · read-only
· dark"* — confirm, then run A–H.

### The prompt-script (run in order)

```
A. /new-app — "ATM Cash & Service Routing". Template: time-player, ONE fixed page, app-shell header
   (title, tariff version, as-of KPI, cash-zone filter, carrier filter, theme-switch, and the two printed
   captions) + footer (boundary notice, [Export run sheet], [Commit plan]) + splash. Structured dark
   ThemeSpec per section 2.2, light variant registered. NO lang-switch and no second locale — the app
   ships English only, LTR (B11). Install deps.

B. DATA — build-time only, nothing at runtime (B4). Seed 20260818 for every generated column.
   1. Pull FDIC locations STALP:CA (4.1). Keep SERVTYPE in (11,12) -> 5,384 cash points. Group and render
      on numeric SERVTYPE, never SERVTYPE_DESC (T2). Assert meta.total 5,550 and 5,384 physical; fail the
      build if either moves without the index name moving (T3).
   2. Do NOT build an ATM class. Record the two 4.2 responses in the app's own about panel so the empty
      lane carries its citation (T4, B8).
   3. Pull TIGERweb MSA layer 93, GEOID='41740', outSR=4326, as GeoJSON. Bind read-only; read the ids,
      never assume the OID (T5). Do not measure on this layer (T6). Do not expect population (T7).
   4. Assign CASH_ZONE: pointsWithin(cashpoints, sub-zone polygon) -> 'San Diego sub-zone'; EVERY other
      office -> 'zone unstated'. Assert the 1:1 correspondence 4.4 measured — 426 offices, all in San
      Diego County, zero leakage either way — and fail loudly if it breaks. NEVER assign LA or SF (T9).
   5. Transcribe the 4.3 rate card into a fedrates table as literal constants: 8.00, 875, {10,20}, 35,
      1000 notes, 2.20 lb, billing codes 63031/63032/63035 and the Phoenix pair (T10). Carry the sub-zone
      table verbatim, including the 'Las Vegas, NM' row, flagged and unrepaired (T11).
   6. GENERATE, seeded: cash telemetry joined on UNINUM with every column prefixed GEN_; the weekly
      cash_series; the run_stops manifests for both PLAN_STATE values; the carriers; the tariff; and the
      crossship bundle volumes. Stamp every generated row GENERATED 2026-08-18.

C. THE CALENDAR — build the business-week series for the chosen quarter, derive the time bar's
   min/max/step and quarterBoundaries FROM it (never hardcode them twice), and assert that the exemption
   accrual resets to zero on the boundary week.

D. THE LEGS — @strata/plugin-routing haversineMeters between consecutive stops in the order given.
   Write LEG_KM_STRAIGHT and DIST_BASIS = "straight-line - not driven distance" as a REAL FIELD so it
   reaches the popup, the legend and every export (B2). run_legs geometry is two-vertex LineStrings only.
   Print the measured detour factor 1.255 in the header caption and in the run sheet (T13). If and only
   if the wizard named a self-hosted routing endpoint, swap in driven distance AND change DIST_BASIS with
   it. Never call a public routing host at runtime (B4). Never reorder a stop (B3, T14).

E. THE COST MODEL — derive GEN_COST_SERVE_USD from the tariff (per-stop, per-bag, per-hour, per-txn,
   value bp, minimum charge, discount/surcharge), GEN_COST_CARRY_USD from the load and the holding rate,
   GEN_COST_EMERGENCY_USD from the emergency premium, and XSHIP_FEE_USD as
   max(0, GEN_BUNDLES_QTD - 875) * 8.00 per zone per quarter per DI, $10s and $20s only. Cost is NEVER
   hardcoded and never written into layers.json — it is computed from the tariff table so that changing
   one rate moves every number on screen.

F. LAYERS.JSON — genuine ESRI JSON only, EPSG:4326.
   drawingInfo: uniqueValue on GEN_CASH_STATE via an arcade valueExpression deriving the state from
   GEN_DAYS_OF_CASH and the current window, so renderer, legend and popup share one definition. Fills
   from 2.2, identical in both themes; outline = the mode's halo. Markers stay esriSMSCircle — square,
   diamond and triangle are silently approximated as circles, so shape cannot carry meaning. Stop numbers
   are a labelingInfo on run_stops, so the sequence reads without colour. Polygon fill for cash_zones at
   alpha ~40/255, with the 'zone unstated' class rendered as a distinct hatched-neutral value, never as
   an absent layer. refreshIntervalSeconds on the telemetry-bearing layer (B5).
   popupInfo: cash point -> a PUBLISHED REGISTER block (name, address, SERVTYPE, UNINUM, RUNDATE, cash
   zone) and, below a rule, a GENERATED block (days of cash, load, dwell, as-of). Stop -> sequence, load,
   bags, straight-line km and DIST_BASIS. Zone -> the published name, GEOID, the vintage, and for the
   unstated class the sentence explaining why it is unstated.
   baseMap: OpenStreetMap Dark (catalog id osm-dark, the ESRI {level}/{col}/{row} tokens); osm as the light pair.

G. THE PAGE — build 2.1b verbatim: the full-bleed map, the docked manifest panel, the cost card, the rate
   card, the exemption gauge, the cash curve, and the dominant bottom bar. Register replenishment-bar and
   delta-pair app-locally via mergeRegistry (2.6); if either is refused, drop in the named fallback and
   record it in 7. Wire connections 1-12 (2.5).

H. EXPORT — one button, one document: exportPDF("run-sheet") carrying the week, the stops in manifest
   order, all four cost terms on both sides, the published-rate block kept visually separate from the
   illustrative tariff, the distance basis, the detour factor, the 42.8% forgone-reorder line, the tariff
   version and a GENERATED stamp on every generated input. exportLayerData(csv) for the stop list with the
   same captions. Nothing else leaves the app (B1).

I. Run section 6. Log every gap to section 7.
```

---

## 6. Verify the app

Benchmarked against the §1 market and the §2.0 boundaries, not against a generic dashboard checklist. Every
row is a pass/fail a second person can run.

### 6.1 The silhouette and the boundaries

| # | Check | Pass |
|---|---|---|
| 1 | The page reads as a **time player**, not a dashboard: a full-bleed map, cards floating over it, and a **dominant bottom bar**. Cover the bar and the app stops working — that is the test. | ☐ |
| 2 | **B2.** Every distance on screen, in every popup, in the legend, in the manifest and in the exported PDF and CSV carries `straight-line — not driven distance`. Grep the export for the string; if it is missing from any artefact, fail. | ☐ |
| 3 | **B2.** The header prints the measured detour factor **×1.255**, and the run sheet carries it. | ☐ |
| 4 | **B3.** The word *optimal* (or *optimised*, *optimum*, *best route*) appears **nowhere** in the UI, the popups or the exports. The run sheet prints **42.8 % forgone**. Reordering the manifest by any control is impossible. | ☐ |
| 5 | **B3.** `run_legs` geometries have exactly **two vertices**; nothing in the app resembles a road path. | ☐ |
| 6 | **B4.** With the network blocked after load, the app still runs. Watch the network panel through a full play cycle: **zero** requests to any host but the tile cache. No routing host is contacted, ever. | ☐ |
| 7 | **B6.** With no ESRI backend named, `[Commit plan]` raises the read-only toast and changes nothing. With one named, `assertEsriBackend` passes and `updateRecord` fires. It never silently appears to have written. | ☐ |
| 8 | **B7 / B8.** Every generated value on screen is prefixed or captioned `GENERATED`; the tariff notice is persistent, not a status-line whisper; and **no ATM position exists anywhere in the app**. | ☐ |
| 9 | **B9.** The cost card shows **four named terms**, never one blended total, and the published-rate block is visually separate from the illustrative tariff on screen and in the PDF. | ☐ |
| 10 | **B10.** Selecting *zone unstated* greys the exemption gauge and shows the explanatory sentence. No office anywhere in the app is labelled *Los Angeles zone* or *San Francisco zone*. | ☐ |
| 11 | **B11.** No `lang-switch`, no second locale, no RTL. `dir` is `ltr` on the document. Grep the built bundle and every export for non-Latin script: zero hits. | ☐ |
| 12 | **The forbidden devices.** No SLA chip, no dispatch window, no device-status replay, no case queue, no coverage ring, no rank numerals or utilisation bars, no chip row, no severity stepper, no swipe divider, no accumulating tray, no completeness rack, no inset grid. | ☐ |

### 6.2 The signature loop, end to end, in under ten seconds

| # | Check | Pass |
|---|---|---|
| 13 | Press ▸. The bar walks business weeks; cash-point colours change, sites cross runout, the manifest repopulates, the cash curve advances and the exemption gauge accrues — **all in the same frame**. | ☐ |
| 14 | Play across the **quarter boundary**. The exemption gauge **snaps back to zero** and the `XSHIP_FEE_USD` cells reset. If the reset has to be explained in a caption rather than watched, the app has lost its argument. | ☐ |
| 15 | Click a manifest row → the map flies, flashes and opens the popup; the cash curve loads that site; `site-detail` fills. Click the **same row again** → everything releases: selection cleared, popup closed, curve empty. | ☐ |
| 16 | Click a cash point on the map → the same curve and the same detail panel as the manifest row produced. The two entry points never disagree. | ☐ |
| 17 | Move a stop between `proposed` and `committed` → all eight cost cells and the headline delta recompute, and the sign of the delta is visible without arithmetic. | ☐ |

### 6.3 The numbers are the ones §4 measured

| # | Check | Pass |
|---|---|---|
| 18 | Cash points = **5,384**. The San Diego sub-zone = **426** offices, **42** institutions, **77** ZIPs, extent `lat 32.545117..33.380937 lon -117.376545..-116.751150`. `zone unstated` = **4,958**. A build that does not reproduce these has changed something and must say what. | ☐ |
| 19 | The rate card reads **$8.00 / 875 / $10s and $20s / $35 / 1,000 notes / 2.20 lb**, with **4.0 bp** and **8.0 bp** derived on screen, and states *effective 1 January 2026, reflected from April 2026 billing*. | ☐ |
| 20 | The straight-line total for the §4.5 reference run reproduces **626.22 km**; the printed detour factor is **1.255**. | ☐ |
| 21 | `XSHIP_FEE_USD` is `max(0, bundles − 875) × 8.00`, per DI **per zone** per quarter — not per institution nationally, and not per run. Feed 875 exactly: the fee is **$0.00**. Feed 876: **$8.00**. | ☐ |
| 22 | No figure anywhere adds a generated value to a measured one. Specifically: the cross-shipping line states *generated volume at a published rate*, and the sub-zone office count (426) is never summed with any generated count. | ☐ |

### 6.4 Accessibility and theme

| # | Check | Pass |
|---|---|---|
| 23 | Every informational token clears **4.5:1** in both modes; map fills clear 4.5:1 against their halo in both modes (§2.2 tables re-measured, not re-quoted). | ☐ |
| 24 | Cash state is never carried by colour alone — the legend names each state in words, the popup prints it as text, and stop sequence is a **label**, readable in greyscale. | ☐ |
| 25 | The time bar is keyboard operable: focusable, arrow keys step, space toggles play, and the current week is announced. A time player nobody can drive from the keyboard is a demo, not a product. | ☐ |
| 26 | The manifest panel's resize grip is arrow-key operable and clamped to `minWidth` 300 / `maxWidth` 520; a reload returns to the authored 360. | ☐ |
| 27 | At `small`, the map keeps 320 px, the cards stack, and **the time bar stays full width at the bottom**. Both printed captions remain visible. | ☐ |

### 6.5 The market bar (judge, not tick)

| # | Check | Pass |
|---|---|---|
| 28 | Put this beside the incumbents of §1.0a. Each of them publishes a **percentage saving on the customer's total**. Does this app publish **the buyer's own arithmetic on the buyer's own contract** — a cost per delivered unit, an emergency premium priced against the stop that would avoid it, and a cross-shipping exposure on a map? If a reader could mistake it for a forecasting tool, redesign. | ☐ |
| 29 | Put it beside the sector's other demos. Is it instantly a **different product** — one page, one map, one dominant time bar, a gold ledger palette and four named cost terms — rather than a re-skin of an operations board? | ☐ |
| 30 | Show it to someone who signs a CIT contract. Can they state, unprompted, what the app claims and what it refuses to claim, from the screen alone? The refusals — no route, no reorder, no guessed zone — are as much the product as the numbers. | ☐ |

---

## 7. Harvest — gaps to record in `strata/docs/troubleshooting.md`

Each row is a real gap this design hit, written so a second recipe can cite it instead of rediscovering it.

| # | Gap | Where it bit | What to record |
|---|---|---|---|
| H1 | **`TimeSlider` ships as a control and as a plugin, but is not in `defaultWidgetRegistry`.** | §2.1b, §2.6 | The `time-player` silhouette's own signature element **cannot be authored in a JSON `AppLayout`**. `map.controls` has no time flag either. Every recipe assigned that silhouette must either register the control app-locally via `mergeRegistry` or fall back to `date-filter` and lose the motion. **Proposed fix: add `"time-slider": TimeSlider` to the registry** and a `map.controls.timeSlider` flag; the component and its tests already exist, so this is a registry line, not a build. |
| H2 | **`kpi.delta` is a static prop the live `stat` path never computes.** | §2.1b, §2.6 | `KpiCard` computes `value` from `source` + `stat` and leaves `delta`/`deltaLabel` untouched. Any design whose headline is *a change* — proposed vs committed, this quarter vs last, before vs after — must ship two cards and make the reader subtract, or write a widget. **Proposed fix: an optional `deltaStat: { field, op, where }` that computes the second reading from the same source.** |
| H3 | **`stacked-bar.series` is static and cannot follow a filter.** | §2.4 | Ruled out a cost decomposition here: the bars would freeze at week one while every number above them moved. Same class of defect as H2 — a widget with a data-shaped prop and no source path. |
| H4 | **`button` emits no `buttonClick`, and `defaultDispatchers` has no `export` dispatcher.** | §2.5 (11, 12) | Both connections are authored and inert; the shipped buttons are app-local components calling `@strata/export` directly. Record the pairing so recipes stop authoring a chain that cannot fire, and so the fix lands on both ends at once. |
| H5 | **`timer` exists as a trigger but `<StrataApp>` mounts no `TimerSource` from a `timer` connection.** | §2.4 | Freshness is done honestly with `refreshIntervalSeconds` instead. Worth recording because *near-real-time by refresh* is a boundary in this whole sector and the declarative path for it does not exist yet. |
| H6 | **A public routing host will silently reorder a stop list, and the difference is large.** | §4.6 | `OSRM /trip` re-sequenced six stops for a **42.8 %** distance reduction while `/route` preserved the order. Any recipe reaching for `osrmProvider` should know that the two services differ in *what they are allowed to change*, and that `@strata/plugin-routing` exposes only the order-preserving one. Also record the sovereignty finding: a routing request **transmits the whole sequence** to the host. |
| H7 | **Straight-line distance is not a constant fraction of driven distance.** | §4.5 | Measured on 24 real legs: aggregate **×1.255**, per leg **1.10–1.71**. A recipe that "corrects" a straight-line buffer with a single factor is wrong on every case while right on the average. Record the measured range next to the existing straight-line-buffer guidance. |
| H8 | **TIGERweb's OPTIONS preflight returns 200 with no `Access-Control-Allow-Origin` while the GET echoes the origin.** | §4.4 (T12) | Confirms the same behaviour on `tigerWMS_Current/93` as on the tract layers: a plain GET works, any preflighted request fails, and the failure looks like a network fault. Extend the existing note to name the MSA/CBSA layers. |
| H9 | **A boundary service can serve the geometry and none of the attributes a recipe assumes.** | §4.4 (T7) | `HU100` and `POP100` are `null` on the San Diego MSA record. Generalise: **probe the field's population, not its presence** — a field that exists and is empty passes every schema check and ships a blank card. |
| H10 | **Regulatory geography can be defined against a superseded vintage of a published boundary set.** | §4.3 (T8) | The Federal Reserve's sub-zone rule cites Census **PHC-T-3, population in 2000**, while the live service serves the **2025** delineation, and two sub-zones are *bundles* of MSAs rather than one CBSA. Record as a class of trap: **when a rule names a geography, it names a vintage of it**, and binding today's boundary to yesterday's rule is a silent error. |
| H11 | **An authoritative table can contain an error that must be transcribed rather than repaired.** | §4.3 (T11) | The published sub-zone table lists *Las Vegas, **NM*** with a Los Angeles processing office and a 1.95 m population. Record the rule: transcribe and flag; a build that silently corrects an authority begins asserting things no page says. |
| H12 | **`esriSMSSquare` / `Diamond` / `Triangle` are accepted and approximated as circles.** | §2.2 | Already known; recorded again because this design needed shape to be a second channel for cash state and could not use it. The workaround here — colour + size + a legend row in words + a numeric label — is the pattern worth writing down. |

## 8. Sources

**Published brief**
- https://tabaqat.net/solutions/financial-services — the category page carrying this solution's one-liner
  and its *Soon* status, read 2026-08-13. (No per-solution page yet; the solution slug returns 404.)

**The estate**
- FDIC BankFind — office locations: `https://api.fdic.gov/banks/locations?filters=STALP:CA&limit=10000&format=json`
  · index `locations_20260814090007`, created 2026-08-14 · public domain. Probed §4.1.
- FDIC BankFind — the absent ATM class: `…/locations?filters=SERVTYPE_DESC:*ATM*` → `{"total":0}` ·
  `https://api.fdic.gov/banks/atms` → HTTP 404. Probed §4.2.
- OpenStreetMap via Overpass — `nwr["amenity"="atm"]` over the California bbox, base 2026-08-18T08:41:16Z ·
  ODbL, attribution required. Probed and **disqualified as an estate**, §4.2.

**The cash geography and the published rates**
- FedCash Services 2026 Fee Schedule — https://www.frbservices.org/resources/fees/cash-2026 · effective
  1 January 2026; cross-shipping $8.00/bundle (63031/63032/63035, Phoenix 63033/63034/63036); UCAP $35.
  Read 2026-08-18.
- Currency Recirculation Policy — https://www.frbservices.org/resources/financial-services/cash/currency-recirculation-policy/
  · Quick Reference Guide: covered denominations $10 and $20, de minimis 875 bundles per quarter, the
  sub-zone list. Read 2026-08-18.
- Currency Recirculation Policy FAQs —
  https://www.frbservices.org/resources/financial-services/cash/faq/recirculation-policy.html · the
  cross-shipping definition, the business-week and quarterly mechanics, the zone/sub-zone definitions, the
  ZIP-in-MSA assignment rule and its PHC-T-3 footnote, the sub-zone table, the Custodial Inventory
  eligibility threshold. Read 2026-08-18.
- FedCash coin and currency FAQs —
  https://www.frbservices.org/resources/financial-services/cash/faq/coin-currency.html · *"Strap = 100
  notes = 3.52 ounces · Bundle = 1,000 notes = 2.20 pounds"*, sourced there to us.currency.gov. Read
  2026-08-18.
- Federal Reserve Bank Offices — https://www.frbservices.org/about/frb-bank-offices.html · the Twelfth
  District's California offices: Federal Reserve Bank of San Francisco, 101 Market St, and the Los Angeles
  Branch, 950 S. Grand Ave. Read 2026-08-18.
- U.S. Census Bureau TIGERweb — Metropolitan Statistical Areas, *January 1, 2025 vintage*:
  `https://tigerweb.geo.census.gov/arcgis/rest/services/TIGERweb/tigerWMS_Current/MapServer/93` ·
  GEOID 41740 · public domain. Probed §4.4.
- U.S. Census Bureau geocoder — `https://geocoding.geo.census.gov/geocoder/locations/address`, benchmark
  `Public_AR_Current`, used **once at build time** to position the two Federal Reserve cash offices. §4.4.

**The straight-line calibration (offline, once, on published coordinates)**
- OSRM public demo — `https://router.project-osrm.org/route/v1/driving/…` and `…/trip/v1/driving/…`,
  ODbL/OSM data. Used **only** to measure the detour factor (§4.5) and the forgone reorder (§4.6). **Never
  called at runtime**, and never with a customer stop sequence.

**Obligations cited in §1**
- Federal Reserve Currency Recirculation Policy and the Custodial Inventory programme (above).
- California armoured-car licensing: 13 CCR §1111, implementing Vehicle Code §§2501, 2503, 2510, 2541 and
  21713 — CHP licence and per-vehicle authorisation, with *"financial institutions"* among the eligible
  licensees.
- Federal Reserve *Diary of Consumer Payment Choice*, 2025 and 2026 editions — six cash payments per month
  out of 47, down 57.1 % from 14 in 2016.

**Library references**
- `strata/docs/guide/app-design.md` — silhouette families and the differentiation rules.
- `strata/docs/how-to/find-and-verify-data.md` §2 — the seven-step probe every §4 block above follows.
- `recipes/COMPONENT-MANIFEST.md` — widget, layout-node, connection and theme config; §10 is the freestyle
  charter the two §2.6 blocks are written against.
- `strata/docs/troubleshooting.md` — where §7 lands.
