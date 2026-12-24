# Recipe — Branch & ATM Network Operations Center (Banking, network-cluster lead)

A reproducible path to a **branch & ATM network operations suite** on strata-core: one app, three pages,
one map spine — **PULSE** (is the estate serving customers right now), **DISPATCH** (a device is down:
who is stranded, what does the service clock say, remote-fix or roll an engineer), **CASH & PLAN** (who
runs out of cash when, is today's run right, and which devices are the estate's single points of
failure). Built on the **`ops-command`** silhouette (§2.1): a full-width KPI board over a boxed centre
map with flanking columns, dark and wall-capable. The thesis from the §1 study is that **monitor,
decide and evidence belong on one map, and the number that decides is the number of people an outage
puts out of reach.**

> **Scope, and the boundaries that hold it (all six restated as rules in §2.0).** Performance, fault and
> cash telemetry (transactions, uptime, module faults, cash levels) lives in the bank's own switch and
> fleet systems (ISO 8583; NCR/DN/Auriga tooling) — **not public data**. This app is the **serving and
> operations layer over that synced feed**; public data supplies the branch estate (FDIC BankFind) and
> the population arithmetic (Census tracts, population-weighted centres, the FFIEC urban/rural flag).
> Engineer positions, CIT stops and the whole ATM estate are the bank's own asset register — **synthetic
> in this template, seeded, and labelled on screen** (§3, §5.B). Deploy **on-prem behind the bank's
> perimeter and SSO**: no keyed provider, and no external call the app cannot make from inside a bank's
> network. **The impact ring is a labelled straight-line band** — not a drive-time — unless a
> self-hosted isochrone endpoint is named in the deployment. **No route line is drawn on a road network
> anywhere in this app**, on either the engineer leg or the cash leg. Freshness is **near-real-time by
> refresh with a visible as-of stamp**, never a streaming claim. Dispatch write-back needs a writable,
> authenticated ESRI backend; the read-only path still demonstrates the whole loop. **The app ships one
> language: English.** Text direction is LTR throughout; there is no language switcher, no Arabic
> locale, no RTL mirroring and no bilingual alias, caption, chip, export header or PDF string.

Run the §5 prompt-script on a fresh strata-core project (or via `/new-app`). ESRI Web Map JSON is the map
contract; the telemetry feed ingests via the Data Store upload flow. Every figure printed on screen is
reproducible from §4.

---

## 1. Study — the business, the obligation, and the number nobody computes

*Researched 2026-08-18 against live vendor and regulator pages; every claim below is page-verified and cited.
This section replaces the 2026-07-19 study, which was written against a Washington DC / Maryland estate and
against a market picture that has since moved (see the corrections in §1.E).*

### §1.0 The one business question

> **Is the estate serving customers right now — and how many people does this outage put out of reach?**

**The decision it drives.** Remote-fix or roll an engineer, in the next hour, against the service clock.
That is a one-hour decision made many times a day by one desk, and it is made today on a device list that
knows the machine is down but does not know who is stranded by it.

**The buyer of record.** The person accountable for the self-service estate's availability — the head of the
retail/self-service network — with the operations desk as the daily user. Their number is availability, their
cost is engineer visits, their exposure is the customer who arrives at a dead machine. Nothing here is aimed
at a risk, credit, ESG or compliance function. **This is not a compliance product.**

### §1.A The market — what actually ships

Two industries answer half of this question each, and neither crosses over. That is the whole opening.

**(1) The ATM/self-service consoles — telemetry without geography.**

| Product | What the page actually says | Geography? |
|---|---|---|
| **NCR Atleos — APTRA Vision** (solution guide, `hts-hightechsystems.com/wp-content/uploads/2018/04/Brochure-APTRA-Vision.pdf`, read 2026-08-18) | KPIs across "availability, transaction counts" plus business data "(unserved customers, missed transactions)". "APTRA Vision's **availability map** provides you with a geographic display of your network's assets. It allows you to quickly identify the state-of-health of individual assets at the **street level**." Plus cash monitoring on an overhead display and benchmark-period transaction trending. | **Status pins.** The map renders device health; it never asks who lives around the device. "Unserved customers" is derived from **failed transactions at the machine** — people who already walked to it — not from population that can no longer reach one. |
| **NCR Atleos — Device Management / Vision SaaS** (`ncratleos.com/banking/atm-itm/software/management/device-management`, read 2026-08-18) | "Real-time detection and diagnosis of faults enable rapid resolution through remote intervention or automated technician dispatch"; "detailed data dashboards"; real-time electronic journal; remote software distribution. | **None named.** No map, no coverage, no customer-impact metric on the page. |
| **Diebold Nixdorf — Vynamic View** (`dieboldnixdorf.com/en-us/banking/portfolio/software/availability-management/`, read 2026-08-18) | Availability monitoring, incident reporting/ticketing, software deployment, log & journal handling, inventory, security monitoring, BIOS management. The separate Availability Manager product card claims it "visualizes in map form, on demand, the current availability status of the entire managed network." | **Status pins, on demand.** Same shape: state-of-health on a map, no population, no distance. |
| **Auriga — WWS Proactive Monitoring OMNIA** (`aurigaspa.com/en/banking/products-and-solutions/network-monitoring-and-fraud-management/wws-proactive-monitoring-manager/`, read 2026-08-18) | Fleet-wide status, per-machine peripheral diagnostics, node and connection health, workload balancing, threshold alerts with automatic actions (email/SMS, remote reboot). | **No map at all** on the product page. |
| **INETCO Insight** (`inetco.com/products/inetco-insight/`, read 2026-08-18) | Passive capture of in-flight on-us/off-us transactions "at every network hop"; ISO 8583 / ISO 20022 decoding; failure and slowdown diagnosis in milliseconds; independent audit trail for compliance. | **None.** Transaction-path observability. Geography appears only in customer-scale claims. |
| **NCR Atleos — ATM as a Service** (`ncratleos.com/banking/atm-as-a-service`, read 2026-08-18) | The vendor takes "ATM hardware", "ATM software" and "ATM IT operations", optionally cash management, cash ownership and performance management; 7,000+ customer engineers across 60 countries. | Not applicable — but see the buyer risk in §1.D. |

The pattern is consistent, and it is the opening: **these are excellent fault systems with a pin map bolted
on.** The map is a rendering of the device list. Not one of them converts an outage into a statement about
people — and the closest thing to one, APTRA Vision's *unserved customers*, counts transactions that failed at
the machine, which by construction can only count people who were already standing in front of it.

**(2) The location-intelligence tools — geography without today.**

| Product | What the page actually says | Cadence |
|---|---|---|
| **Kalibrate** (`kalibrate.com/industries/financial-services/`, read 2026-08-18) | "Data-driven branch network optimization, expansion strategy, and performance forecasting"; site selection, consolidation and relocation modelling, whitespace, demographic analysis. | **Strategic.** No device status, no outage, no SLA anywhere on the page. |
| **Buxton → Audiense In-Person** (`audiense.com/products/audiense-in-person`, read 2026-08-18; rebrand confirmed at `buxtonco.com/blog/buxton-acquires-audiense-to-accelerate-innovation-in-consumer-intelligence-and-engagement`) | Site scoring, trade areas, foot traffic, market capacity and whitespace, the SCOUT GIS platform. **Banking is no longer a named vertical** — the verticals shown are healthcare, restaurants, hospitality, retail. | **Strategic**, and drifting out of this sector: Buxton acquired Audiense in March 2025 and the combined company rebranded as Audiense in July 2025. |
| **CARTO — banking** (`carto.com/industries/banking`, read 2026-08-18) | "Site selection — optimizing ATM & branch locations", geomarketing, branch consolidation. | **Strategic.** The page names no real-time device status, outage monitoring or SLA capability. |
| **Esri — branch network optimization** (`esri.com/en-us/industries/financial/business-areas/network-optimization`, read 2026-08-18) | Spatial analytics to optimise physical locations and "reduce ATM operating costs without sacrificing market share"; consumer-insight overlays per facility; what-if scenarios before siting an ATM. | **Strategic.** Planning the network, not running it. |
| **GeoDataVision** (`geodatavision.com`, read 2026-08-18) | CRA performance evaluation reports, assessment-area review with live mapping, loan-distribution and market maps, HMDA and fair-lending analysis. | **Compliance / periodic.** Explicitly no operational monitoring. |
| **Fed Communities — Banking Deserts Dashboard** (`fedcommunities.org/data/banking-deserts-dashboard/`, read 2026-08-18) | A banking desert is a census tract with no physical branch within **2 miles (urban) / 5 miles (suburban) / 10 miles (rural)** of its population centre; a *potential* desert becomes one if a single branch closes. Source: S&P Global SNL branch data; metro type from Census 2023 delineation files. **"Physical bank branches only — ATMs are not included." "The dashboard data will be updated annually."** | **Annual, branches only.** The exact arithmetic this app needs — computed once a year, on the wrong device class, and only for permanent presence. |

**(3) The one place in the world where this is already a legal duty — and it is not the US.** The UK made
reachable-population-after-a-closure a regulated calculation. LINK's *Cash Access Assessment Policy* v1.0
(6 September 2024, `link.co.uk/media/gccag2ph/cash-access-assessment-policy.pdf`, read 2026-08-18) states the
method verbatim: LINK pinpoints a Local Area by "**measuring the percentage of people who live within the
relevant distance (1 mile in urban areas or 3 miles in rural areas) of the remaining cash access services**".
An assessment is triggered by the closure of a branch, a free-to-use ATM, a post office or a banking hub —
and explicitly "**may include a closure arising from an unexpected event such as damage caused by a flood**"
— and must complete "within twelve weeks". The FCA's consumer page (`fca.org.uk/consumers/access-cash`, read
2026-08-18) supplies the teeth: firms must "keep them open until the necessary cash services are available",
publish review outcomes within 12 weeks, and deliver remedies "within 3 months of the review".

Two things follow. First, **the calculation this app performs is a recognised, regulated method** — not an
invention, and that is worth saying in a room. Second, and this is the honest half: even the UK regime runs on
a **12-week** clock and only for announced or sustained changes. **Nobody, anywhere, computes it for a machine
that failed at 06:40 this morning.** In the US there is no equivalent obligation at all; the bill that carries
the words *access to cash* through the current Congress (the Safe Access to Cash Act, S. 3798 / H.R. 1631) is
an **ATM-crime** statute about robbery and cash in transit, not a coverage duty.

**(4) The cross-industry proof that this is the right shape.** Electric distribution utilities solved exactly
this problem decades ago. An outage management system integrates SCADA, GIS and the customer system to provide
"information on extent of outages and **number of customers impacted** to management, media and regulators",
and supports "prioritizing restoration efforts and managing resources based upon criteria such as locations of
emergency facilities, size of outages, and duration of outages" (`en.wikipedia.org/wiki/Outage_management_system`,
read 2026-08-18). A power utility can tell you how many customers are dark and which crew goes first. **A bank
cannot tell you how many people are cut off from cash.** This app is the banking outage-management system, and
that is the sentence to open a demo with.

### §1.B The rules and obligations that decide it

There is no availability regulator. Five things actually bind — and they shape the app more than they shape
the estate.

1. **There is no standard definition of ATM availability, so the app must print the one it uses.** The
   industry survey of the conventions (`mmglobalsolutionsconsulting.com/atm-availability-rate/`, read
   2026-08-18) sets out three incompatible definitions with three different expectations: *network
   availability* (99 %+, guaranteed by providers); *any function/feature* — available if the machine can
   perform at least one transaction (98–99 % counts as good); and *essential functions* — dispenser,
   depository, printer and the core services all working (96–98 % typical). ATMIA's published position is the
   same: no standard industry definition exists, every institution sets its own. **Design consequence: a bare
   "97.4 %" on a wallboard is not defensible. Every availability figure in this app carries the convention
   that produced it, on screen and in every export.**
2. **The service clock is a contract, not a rule.** Vendors sell to a number — NCR Atleos markets managed
   service "up to 98.5 %" availability (`ncratleos.com/services/atm-management`, read 2026-08-18) and reported
   delivering 5.8 million additional hours of availability across its base in 2025. First- and second-line
   maintenance is bought from device-agnostic field networks (Cennox, `cennox.com/us/atm/`, read 2026-08-18:
   scheduled maintenance plus emergency response, cloud-enabled FLM and SLM help desks). **The clock this app
   counts down against is the customer's own contract — a configured input, never a constant the template
   asserts.**
3. **The 36-hour incident-notification rule is the one hard federal deadline an estate outage can trip.**
   12 CFR Part 53 (OCC), with the Federal Reserve and FDIC counterparts, in force since April 2022, requires
   notice to the primary federal regulator no later than **36 hours** after determining a *notification
   incident* — a computer-security incident that has materially disrupted, or is reasonably likely to
   materially disrupt, operations or revenue-critical business lines. A switch or vendor failure taking a
   region of machines out is squarely in scope (`ecfr.gov/current/title-12/chapter-I/part-53`, read
   2026-08-18). **Design consequence: the outage record must be evidence-grade — what went down, when, for how
   long, over how much of the estate, and whom it reached — not a wallboard that repaints and forgets. That is
   a second output worth more than the dispatch itself, and it costs one export.**
4. **Permanent removals are governed; failures are not.** 12 U.S.C. 1831r-1 requires a branch-closing notice
   to the appropriate federal agency **at least 90 days** before closing, a mailed customer notice at least
   90 days ahead, an on-premises posted notice at least 30 days ahead, and — for an interstate bank closing a
   branch in a **low- or moderate-income area** — the agency's mailing address and an invitation to comment
   (`uscode.house.gov/view.xhtml?req=granuleid:USC-prelim-title12-section1831r-1`, read 2026-08-18).
   **Design consequence: `planned-closure` and `relocated` are first-class device states carrying a statutory
   date, and they must never be counted as an outage.**
5. **Emergency closure has its own doctrine, and California holds the live precedent.** On **8 January 2025**
   the OCC issued a proclamation allowing national banks and federal savings associations to close offices
   affected by the California wildfires, expecting that "only those bank offices directly affected by
   potentially unsafe conditions will close" and that offices "should make every effort to reopen as quickly
   as possible" to address "the banking needs of their customers"
   (`occ.treas.gov/news-issuances/news-releases/2025/nr-occ-2025-2.html`, read 2026-08-18). **That is this
   app's scenario, in this app's market, in a regulator's own words: an unplanned multi-site estate outage
   where the live questions are who is now out of reach and how fast presence is restored.**

Two further items are context, not obligations this app serves:

- **Operational resilience.** The interagency *Sound Practices to Strengthen Operational Resilience* (2020,
  carried in Federal Reserve SR 20-24, revised June 2026; FDIC FIL-103-2020) frames tolerance for disruption
  to *critical operations* against severe-but-plausible scenarios — but applies only to the largest firms
  (≥ $250 bn, or ≥ $100 bn with large cross-jurisdictional activity). It supplies vocabulary — *critical
  operation*, *tolerance for disruption*, *severe but plausible* — and the argument for scenario replay. It is
  not a filing this app produces.
- **CRA is deliberately not load-bearing here.** The 2023 CRA final rule is being unwound: the agencies
  announced their intent to rescind on 28 March 2025 and issued a joint proposal on 16 July 2025 replacing it
  with regulations substantively identical to the 1995/2021 framework (OCC Bulletins 2025-5 and 2025-18), with
  further targeted revisions proposed by the OCC and FDIC in August 2026. **Design consequence: nothing in
  this app may depend on CRA machinery or assert a CRA outcome. LMI tracts may appear as context for the
  statutory branch-closing rule in item 4, and for nothing else.**

### §1.C The number that would be NEW

> **Population out of reach right now.** For every device offline at this moment, the population of the tracts
> whose only cash-access point inside the published distance band is that device — **net of any working device
> of the same class inside the same band**. Recomputed on the refresh cycle, attributed per incident, and
> summable across an area outage.

It is new because the two halves have never sat in the same product, and the page verification above is what
shows it:

- The consoles hold **device state in real time** and compute nothing about the people who never arrived
  (§1.A(1)). APTRA Vision's *unserved customers* is the closest, and it is transaction-derived by definition.
- The location tools hold **the population arithmetic** but run on a planning or annual cadence over a
  *planned* network (§1.A(2)). The Fed Communities dashboard performs the identical tract-and-radius
  calculation — annually, on branches only, with ATMs explicitly excluded.
- The one regulated version of the calculation runs on a **12-week** clock, in another jurisdiction, for
  announced changes (§1.A(3)).
- The industry that already made this a live operational number is **electricity**, not banking (§1.A(4)).

**How it is computed honestly, inside this category's boundaries.**

- **Distance, not drive-time.** The band is a **labelled straight-line radius** and says so on screen and in
  every export. A drive-time claim requires a self-hosted isochrone endpoint inside the customer's perimeter,
  named in the deployment; without one the app does not make the claim. *(This overturns the previous study's
  ten-minute-drive default — §1.E(2).)*
- **The radius is a published convention, printed, and fixed.** Adopt the Fed Communities bands —
  **2 mi urban / 5 mi suburban / 10 mi rural**, keyed to the tract's metro type — because they are published,
  US-specific and defensible in a room. **And state what they are not:** the published desert definition counts
  **branches only and excludes ATMs**, so this figure is *not* a banking-desert count and must never be
  labelled one. This app counts cash-access devices, which is a different and deliberately stated thing.
- **Population is a modelled estimate with a vintage.** Annual ACS tract totals, release year printed beside
  the number. It estimates people, not customers, and the app says so rather than implying a headcount.
- **The subtraction is the integrity of the number.** Without netting off a working alternative inside the
  same band, the figure is a population map with an outage painted over it. The subtraction is what makes it
  an impact figure — so the count of devices subtracted is shown beside it, always.

Everything else is table stakes, carried because the incumbents proved them: availability by group and by
fleet, faults per machine per month with the module mix, remote-fix rate, mean time to repair, SLA attainment,
cash-out counts and days of cash, a benchmark-period transaction comparison, and a wallboard reading.

### §1.D The honest scope

- **The telemetry is not public and never will be.** Device status, uptime, module faults, cash levels,
  engineer positions and cash-in-transit stops live in the bank's switch and fleet systems. In this template
  they are **synthetic, generated from a fixed RNG seed recorded in the recipe, and labelled on screen with a
  persistent notice** — joined onto a **real, publicly-sourced California estate**. The join must never blur
  the two: the location is measured, the telemetry is not, and the app states which is which.
- **Analytics layer, not a system of record.** The incident of record stays in the bank's fleet and ticketing
  systems. This app decides and evidences; it does not own the ticket.
- **Near-real-time by refresh, not streaming.** A timer-driven refresh with a visible as-of stamp. No
  transaction stream and no claim of one.
- **No per-feature write path yet.** Dispatch is propose-and-acknowledge locally unless a writable,
  authenticated ESRI backend is named in the deployment, and the read-only path must still demonstrate the
  entire loop. No per-user row-level entitlement either: perimeter and SSO give team-level views today, so
  design for a desk, not for a named engineer's private queue.
- **On-prem behind the customer's perimeter and SSO.** No keyed provider, and no external call the app could
  not make from inside a bank's network. That constraint is why this product exists in this category at all,
  and it has a sharp consequence for routing (§1.E(3)).
- **The buyer risk is real and should be said out loud.** Under **ATM-as-a-Service** the vendor takes hardware,
  software and IT operations, including monitoring and dispatch. Where an estate is outsourced this app is not
  the dispatch console — it is the bank's **oversight** of the vendor's availability and reach, which is a
  legitimate and arguably easier sale but a different conversation. The recipe must not assume the bank still
  holds the console.
- **English only. This app has no Arabic or RTL surface and no language switcher.** *Out-of-scope finding,
  recorded rather than designed:* part of the commercial pipeline for this category sits in Gulf institutions
  where an Arabic surface would be required, and none of the US data substrate below serves that market.
  Whether to build a second, bilingual application is a separate decision and is not taken here.

### §1.E The mismatch to state plainly, and the corrections this study forces

**Market versus buyer — said once, clearly.** This app is built and verified against **California** because
California is where the estate and the population can be checked line by line in public: a federally
maintained branch register, published census tracts, annual population estimates, and a documented,
regulator-acknowledged multi-site outage event in January 2025. **California is where the data is verifiable.
It is not where the buyer is.** The institutions this category is actually sold into sit elsewhere — a US
mid-Atlantic beachhead and a Gulf-first commercial pipeline — and neither is served by Californian data. The
build proves the mechanism; a deployment reseeds the estate from the customer's own register. Anyone reading a
California figure in this app as a statement about their own estate has misread it, and the app should be hard
to misread that way.

California also happens to be where the pressure is. It recorded the most net branch closings of any state in
Q1 2025 — 34, per S&P Global Market Intelligence — and the most branch closures of any state in the decade to
2022, at 1,114. Fewer permanent locations makes each remaining device's downtime matter more, which is this
app's premise, evidenced rather than asserted.

**Corrections this study forces on the rest of the recipe** (recorded here, applied in §2–§8):

1. **The Washington DC / Maryland estate is retired.** The standing §3/§4 were verified against DC GIS and
   Maryland iMap. The market is California, and that is a fresh probe, not a re-use.
2. **The ten-minute-drive impact ring is struck**, replaced by the labelled straight-line band of §1.C. The
   category boundary is *distance, not drive-time*, and the previous default breached it by naming a public
   isochrone provider.
3. **The public OSRM default is struck as a security finding, not a rate-limit inconvenience.** Sending
   engineer-to-site pairs to a third-party router publishes *where a cash machine has failed and who is
   travelling to it* outside the perimeter. In this category that fails the review that decides the sale. A
   self-hosted router inside the perimeter survives only as a named optional upgrade that changes the on-screen
   label from straight-line to driven distance.
4. **Every availability figure gains its convention**, per §1.B(1).
5. **The bilingual surface is struck** — English only, no language switcher.
6. **A second output is added** — the evidence-grade outage record of §1.B(3).

Items 2, 3 and 5 contradict claims still standing in the scope block above §1 and in §2; those are rewritten
in the next step.

## 1.1 Sibling collisions — the devices this app may not build

*Written as standing prohibitions, in full, because this recipe must be readable on its own. No other
document is referenced and none needs to be.*

**A · The reachable-population ring belongs to two applications, and only one of them may argue about the
standard.** A separate financial-inclusion and coverage application in this portfolio computes a
reachable-population ring as *its entire argument*: it offers the user **alternative definitions** —
assessment area, income threshold, distance standard — and its headline is how much of the number is produced
by the definition rather than by the world. **That device is forbidden here.** This app ships **no
definition-in-force card, no switchable distance standard, no side-by-side reading of the same population
under two conventions, and no compliance total for an assessment area.** Its convention is chosen once,
printed, and fixed. What separates the two is not the arithmetic but the protagonist: **there, the number
moves because the definition moves; here, the number moves because a machine changed state.** The ring in this
app exists only as the consequence of an outage, recomputes on the operational refresh, and is attributed to
an incident with a service clock attached. If this app ever lets the user change the distance standard, the
two applications have collapsed into one.

**B · The case queue belongs to the fraud and financial-crime application.** A separate fraud/AML application
in this portfolio is built as a **table-protagonist console**: a large alert queue *is* the page, the map is
demoted to serving it, rows are worked and dispositioned, and every cluster it draws must state a **rate
against a stated exposure denominator** rather than a raw count. **That shape and those devices are forbidden
here.** This app carries an incident list on its dispatch surface, but **the list is never the protagonist —
the map carries the decisive information on every page** and the list is an index into it. Specifically
barred: a full-page queue as the primary silhouette; saved-view and disposition workflow over a case backlog;
and any rate-against-denominator card. Conversely — and this is the other half of the bargain that keeps both
applications alive — **the operations KPI command board and the service-clock countdown are this app's
devices, and the fraud application does not get them.**

**C · The money belongs to the cash-economics application.** A separate cash and service-economics application
in this portfolio owns the **cost question**: cost per delivered unit, the cost of the emergency run avoided,
a **tariff model** (per-stop, per-hour, minimum charge, emergency premium), a **proposed-versus-committed cost
card**, and a dominant time bar stepping a **replenishment calendar** across weeks. **All of that is forbidden
here.** This app's cash surface answers *is today's run right, and who runs out when* — an operational question
on today's clock — and it carries **no cost card, no tariff, no per-run or per-unit money figure, and no policy
or renegotiation framing.** The split is operations versus economics: this app decides the morning, that one
decides the contract. Conversely, **the day-replay of device status, the service-clock countdown and the
dispatch window are this app's devices**, and the cash-economics application does not get them — its time bar
drives cash and cost, never status.

**D · Devices owned elsewhere in the wider portfolio, barred here for the same reason.** None of these belongs
in a network-operations app, and each is another application's signature: a **return-period severity stepper**;
a **brushable chart rail with a removable filter-chip row** as the cross-filtering navigation; **rank numerals
and limit-utilisation bars** as the organising order of a list; an **accumulating evidence tray** that survives
navigation; a **completeness rack** counting requirements evidenced against a fixed external spine; a **swipe
divider** between two scenario pathways; a **grid of per-peril inset panes** around a single address. If one of
these appears here, it is because the design drifted into another product's argument.

**E · The silhouette rule that follows from all of the above.** This app must be recognisable **before any
colour is seen**: a full-width operations KPI board over a boxed centre map with flanking columns, dark and
wall-capable. It is specifically **not** a map with a single side column — that silhouette reads as three
other applications in this portfolio — and it is **not** a table over a demoted map, which is the fraud
console's silhouette by allocation.

**F · No route line on a road network, anywhere in this app.** Straight-line distance, labelled as such, on
screen and in every export. Nothing is described as optimal and no visit order is computed. This is both the
category boundary and the security finding of §1.E(3), and it applies to the engineer-to-site leg and the
cash-run leg alike.

## 2. UI design spec (front-loaded)

### 2.0 The boundaries, restated as rules this design obeys

These are hard constraints, not preferences. Each is checked in §6.

| # | Rule | How this design obeys it |
|---|---|---|
| B1 | **Analytics layer, never a system of record.** | The incident of record stays in the bank's fleet and ticketing systems. This app decides and evidences; it never owns the ticket. A persistent footer reads *"Operations analytics over the bank's own feed — not the system of record."* |
| B2 | **Distance, not true drive-time.** | The impact ring is a **geodesic straight-line band**, produced by `@strata/processing`'s `buffer`, labelled **"straight-line band — not driven distance"** on screen, in the legend, in the popup and in every export. A drive-time claim requires a **self-hosted Valhalla or OpenRouteService `/isochrone` endpoint inside the customer's perimeter, named in the deployment**; only then does `fetchIsochrone` replace the buffer, and only then does the label change. No public routing host is ever contacted — that is a security finding, not a rate-limit inconvenience (§1.E(3)). |
| B3 | **No route line on a road network, anywhere.** | Engineer-to-site and CIT legs are drawn as **straight connectors carrying a printed straight-line distance**. Nothing is called optimal, no visit order is computed, no stop is reordered. |
| B4 | **Near-real-time by refresh, not streaming.** | `refreshIntervalSeconds` on the telemetry layer plus a **visible as-of stamp** in the header. No transaction stream and no claim of one. When the stamp is older than two refresh cycles the header turns amber and says so. |
| B5 | **No per-feature write path; team-level views only.** | Dispatch is **propose-and-acknowledge locally** unless a writable, authenticated ESRI backend is named (`@strata/auth-arcgis`; `assertEsriBackend` throws for a `strata` backend). No per-user row entitlement: the app is designed for a **desk**, not for a named engineer's private queue. |
| B6 | **On-prem behind the perimeter.** | Every public source in §3 is a **build-time download**; the shipped app makes no runtime call to a public host except its own tile cache. Basemaps are keyless (the catalog pair OpenStreetMap `osm` / `osm-dark` in the template; a local tile cache in deployment). |
| B7 | **Templates ship synthetic data — seeded and labelled.** | One RNG seed, `20260818`, recorded in §5.B. Synthetic columns and the whole ATM estate carry a **persistent on-screen notice**, never a status-line whisper, and **never enter a measured figure** (§2.3). |
| B8 | **English only.** | One language. LTR throughout. No `lang-switch`, no `I18nProvider` locale beyond `en`, no RTL mirroring, and no bilingual field alias, popup label, legend label, KPI caption, chip, export header or PDF string. |
| B9 | **Every availability figure carries its convention.** | The app prints **essential functions** — a device counts as in service only when dispenser, card reader and network are all up — beside every availability number, on screen and in every export (§1.B(1)). |
| B10 | **The distance standard is chosen once, printed, and fixed.** | 2 mi urban / 5 mi mixed / 10 mi rural on the FFIEC tract flag, printed in the header and in every export. **No control anywhere in this app changes it**, and the app never shows one population under two conventions — that device belongs to another product (§1.1 A). |

**The devices this app does not build**, restated from §1.1 so a builder never has to look elsewhere: no
full-page case queue as the primary silhouette, no saved-view or disposition workflow over a backlog, and
no rate-against-a-denominator card (a fraud/AML console's devices) · no cost card, no tariff, no per-run or
per-unit money figure, and no replenishment-calendar time bar (a cash-economics product's devices) · no
definition-in-force card, no switchable distance standard, and no side-by-side reading of one population
under two standards (a coverage and inclusion product's device) · no return-period stepper, no brushable
chart rail with a removable chip row, no rank numerals or utilisation bars as a list's organising order, no
accumulating evidence tray, no completeness rack, no swipe divider, and no per-peril inset grid.

### 2.1 Layout

**Template: `ops-command`** (multi-page — the dashboard-series mapping). The skeleton is inlined below; a
builder never needs to look the id up.

**The template's own silhouette, verbatim:**

```
┌ HEADER: selectors (category ▾ · date ▾ · number ○—○) ────────────┐
│ KPI │ KPI │ KPI │ KPI │ KPI  (full-width strip, big numerals)     │
├───────────┬──────────────────────────────┬───────────────────────┤
│ GAUGE     │                              │ LIST (latest/priority)│
│ CHART bar │           MAP                │  • item → zoom/flash  │
│ CHART line│      (center, boxed)         │  • item               │
├───────────┴──────────────────────────────┴───────────────────────┤
│ SERIAL CHART (trend, full width)          │ TABLE (tab-stacked)  │
└──────────────────────────────────────────────────────────────────┘
```

Widgets: `map kpi gauge chart sparkline list table filter date-filter`. Wiring: header selectors →
`filter` on everything; map `extentChange` → `showStatistics` recompute on the KPIs and charts; chart
`categorySelect` → `filter` + `flash`; list `rowSelect` → `zoomTo` + `flash`. Dark theme, wall mode.
Instantly reads *dashboard*, not *viewer*. **The KPI strip is full-width and the map is boxed centre — the
silhouette must NOT be a map + side column.**

**Three pages share that skeleton, one `layers.json`, and one app-shell header.** The template fixes the
shape; the business supplies which five numbers stand in the strip, what the centre map carries, and what
the priority list is ordered by.

**Shared header (app-shell `header`, identical on all three pages)**

```
┌──────────────────────────────────────────────────────────────────────────────────────────────────┐
│ BRANCH & ATM NETWORK OPERATIONS      ● LIVE as of 09:41:07      availability: essential functions │
│ reach standard: 2 mi urban / 5 mi mixed / 10 mi rural  (fixed)                                    │
│ class ▾ Branch│ATM│All   ·   county ▾   ·   window ▾ Today│24 h│7 d   ‖ Pulse Dispatch Cash&Plan ‖ ☾│
└──────────────────────────────────────────────────────────────────────────────────────────────────┘
```

No language switcher (B8). The two printed strings — the availability convention and the reach standard —
are **captions, not controls**, and they travel into every export (B9, B10).

**Page 1 · PULSE — is the estate serving customers right now?**

```
├ KPI availability │ KPI devices out │ KPI people out of reach │ KPI clock breaches │ KPI cash-out ┤
├───────────────┬──────────────────────────────────────┬────────────────────────────────┤
│ GAUGE         │                                      │ LIST — incident ticker         │
│  availability │        MAP (centre, boxed)           │  ordered by clock remaining    │
│  essential    │  device state by class:              │  • row → zoom + flash + adopt  │
│  functions    │  in-service · degraded · out ·       │  • row → open it on DISPATCH   │
│ CHART bar     │  planned-closure · generated (ATM)   │                                │
│  faults by    │                                      │ FEATURE-INFO — device detail   │
│  module       │                                      │                                │
├───────────────┴──────────────────────────────────────┴────────────────────────────────┤
│ SERIAL CHART — availability across the window (full width)      │ TABLE — devices (tabs)│
└───────────────────────────────────────────────────────────────────────────────────────┘
```

**Page 2 · DISPATCH — this device is down: who is stranded, and does the clock allow a visit?**
*The signature page. Its KPI strip is scoped to the adopted incident, not to the estate.*

```
├ KPI people out of reach │ KPI devices netted off │ KPI clock remaining │ KPI remote-fix rate │ KPI nearest engineer ┤
├───────────────┬──────────────────────────────────────┬────────────────────────────────┤
│ GAUGE         │        MAP (centre, boxed)           │ LIST — open incidents          │
│  clock burn   │  the offline device · its LABELLED   │  • row → adopt the incident    │
│ STACKED-BAR   │  STRAIGHT-LINE BAND · the tracts it  │                                │
│  impact       │  strands · the working same-class    │ FEATURE-INFO — fault detail    │
│  decomposition│  devices netted off · engineers as   │  module · first fault · last   │
│  people ×     │  points joined by a straight         │  remote reset · statutory      │
│  tracts       │  connector with a printed            │  state (planned-closure)       │
│               │  straight-line distance              │ BUTTON [Export outage record]  │
├───────────────┴──────────────────────────────────────┴────────────────────────────────┤
│ SERIAL CHART — clock burn-down, open incidents (full width) │ TABLE — stranded tracts (tabs) │
└───────────────────────────────────────────────────────────────────────────────────────┘
```

**Page 3 · CASH & PLAN — who runs out when, is today's run right, and where is the estate brittle?**

```
├ KPI below threshold │ KPI crossing runout today │ KPI stops on today's pack │ KPI no cash reading │ KPI sole-device count ┤
├───────────────┬──────────────────────────────────────┬────────────────────────────────┤
│ GAUGE         │        MAP (centre, boxed)           │ LIST — runout order            │
│  days of cash │  cash state per device, drawn over   │  • row → zoom + flash          │
│ CHART         │  the MEASURED sole-device estate —   │                                │
│  histogram    │  the 170 offices that are the only   │ FEATURE-INFO — site detail     │
│  days of cash │  cash access inside their own band   │                                │
├───────────────┴──────────────────────────────────────┴────────────────────────────────┤
│ SERIAL CHART — cash curves across the window (full width) │ TABLE — today's stop list (tabs) │
└───────────────────────────────────────────────────────────────────────────────────────┘
```

**Phone.** Every side-by-side row collapses to one column through `responsive.small` on the three body
containers: the KPI strip becomes a two-column `grid`, the gauge/chart column and the priority list stack
beneath the map, and the map keeps a fixed 320 px height so it never collapses to nothing. The header
wraps to three lines, and both printed captions stay visible — they are the honesty of every number above
them.

### 2.1b The `AppLayout` sketch

Registry widgets and manifest config keys only. Two substitutions are deliberate and are recorded rather
than hidden: the template's **LIST** is a narrow source-bound **`table`**, because the registry `list`
requires a `renderItem` function that a JSON `AppLayout` cannot carry, and because `table` already emits
the `rowSelect` adopt/release gesture this app needs; and the impact decomposition is a **`chart`**
(`kind:"bar"`, source-bound) rather than `stacked-bar`, whose `series` prop is static and cannot follow a
filter. Neither substitution changes the silhouette — the centre map is still boxed and the KPI strip is
still full width, so the ticker is an index into the map and never the protagonist (§1.1 B).

```jsonc
{
  "version": "1",
  "theme": { /* §2.2 */ },
  "splash": {
    "title": "Branch & ATM Network Operations",
    "body": "Branch locations are the published FDIC register (index 2026-08-14). Telemetry, engineers, cash and the whole ATM estate are GENERATED demonstration data, seed 20260818 — they are labelled wherever they appear and never enter a measured figure. Availability is reported on the essential-functions convention. The reach band is a straight-line distance, not a drive time.",
    "dismissible": true, "once": true
  },
  "pages": [
    {
      "id": "pulse", "title": "Pulse", "type": "fixed",
      "header": { "$ref": "#/shared/header" },
      "footer": { "kind": "widget", "widget": { "id": "foot", "type": "text",
        "props": { "content": "Operations analytics over the bank's own feed — not the system of record. Availability: essential functions. Reach: 2 mi urban / 5 mi mixed / 10 mi rural, straight-line. Generated data is labelled.", "as": "body2" } } },
      "root": { "kind": "column", "gap": 8, "children": [

        { "kind": "grid", "columns": 5, "gap": 8, "responsive": { "small": { "columns": 2 } }, "children": [
          { "kind": "widget", "widget": { "id": "k-avail", "type": "kpi",
            "props": { "label": "Availability · essential functions", "unit": "%", "status": "ok",
                       "stat": { "field": "IN_SERVICE", "op": "avg" } },
            "dataSource": { "sourceId": "devices" } } },
          { "kind": "widget", "widget": { "id": "k-out", "type": "kpi",
            "props": { "label": "Devices out of service", "status": "critical",
                       "stat": { "field": "DEVICE_ID", "op": "count" } },
            "dataSource": { "layerId": "devices", "where": "STATUS = 'out'" } } },
          { "kind": "widget", "widget": { "id": "k-reach", "type": "kpi",
            "props": { "label": "People out of reach now · branch class · measured",
                       "stat": { "field": "POP2020", "op": "sum" } },
            "dataSource": { "layerId": "tracts", "where": "REACH_STATE = 'out_now'" } } },
          { "kind": "widget", "widget": { "id": "k-clock", "type": "kpi",
            "props": { "label": "Past the service clock", "status": "warn",
                       "stat": { "field": "INCIDENT_ID", "op": "count" } },
            "dataSource": { "layerId": "incidents", "where": "CLOCK_REMAIN_MIN < 0" } } },
          { "kind": "widget", "widget": { "id": "k-cash", "type": "kpi",
            "props": { "label": "Cash-out · GENERATED",
                       "stat": { "field": "DEVICE_ID", "op": "count" } },
            "dataSource": { "layerId": "devices", "where": "CASH_STATE = 'out'" } } }
        ]},

        { "kind": "row", "gap": 8, "responsive": { "small": { "kind": "column" } }, "children": [
          { "kind": "column", "style": { "width": "260px" }, "gap": 8, "children": [
            { "kind": "widget", "widget": { "id": "g-avail", "type": "gauge",
              "props": { "label": "Availability · essential functions", "thresholds": [96, 98],
                         "stat": { "field": "IN_SERVICE", "op": "avg" } },
              "dataSource": { "sourceId": "devices" } } },
            { "kind": "widget", "widget": { "id": "c-faults", "type": "chart",
              "props": { "charts": [ { "id": "faults", "title": "Faults by module · GENERATED",
                          "kind": "bar", "source": { "layer_id": "devices", "field": "FAULT_MODULE", "stat": "count" } } ] } } }
          ]},
          { "kind": "column", "style": { "flex": "1 1 auto", "minHeight": "320px" }, "children": [
            { "kind": "widget", "widget": { "id": "map-pulse", "type": "map",
              "props": { "config": { "$ref": "layers.json" },
                         "mapControls": { "scale": true } } } }
          ]},
          { "kind": "column", "style": { "width": "320px" }, "gap": 8, "children": [
            { "kind": "widget", "widget": { "id": "ticker", "type": "table",
              "props": { "columns": ["CLOCK_REMAIN_MIN", "DEVICE_LABEL", "STATUS", "PEOPLE_OUT"],
                         "fieldAliases": { "CLOCK_REMAIN_MIN": "Clock", "DEVICE_LABEL": "Device",
                                           "STATUS": "State", "PEOPLE_OUT": "People out" },
                         "oidField": "INCIDENT_ID", "viewportHeight": 300, "minWidth": 280 },
              "dataSource": { "layerId": "incidents" } } },
            { "kind": "widget", "widget": { "id": "detail", "type": "feature-info",
              "props": { "title": "Device", "emptyText": "Pick a device on the map or a row in the ticker." },
              "dataSource": { "sourceId": "devices" } } }
          ]}
        ]},

        { "kind": "row", "gap": 8, "responsive": { "small": { "kind": "column" } }, "children": [
          { "kind": "widget", "widget": { "id": "trend", "type": "chart",
            "props": { "charts": [ { "id": "avail-trend", "title": "Availability across the window · essential functions",
                        "kind": "line", "source": { "layer_id": "telemetry", "field": "BUCKET_TS",
                                                     "value_field": "IN_SERVICE", "stat": "avg" } } ] } } },
          { "kind": "widget", "widget": { "id": "devices-table", "type": "table",
            "props": { "oidField": "DEVICE_ID", "viewportHeight": 220 },
            "dataSource": { "sourceId": "devices" } } }
        ]}
      ]}
    },

    { "id": "dispatch", "title": "Dispatch", "type": "fixed", "header": { "$ref": "#/shared/header" },
      "root": "… the same three bands. KPI strip: d-reach (POP2020 sum over tracts where REACH_STATE='out_now' AND INCIDENT_ID = the adopted incident) · d-netted (count of devices where SAME_BAND_WORKING = 1) · d-clock (min CLOCK_REMAIN_MIN) · d-remote (avg REMOTE_FIX flag, GENERATED) · d-eng (min ENG_STRAIGHT_MI, labelled straight-line). Left column: g-clock gauge + c-impact chart (bar over tracts by REACH_STATE). Centre: map-dispatch, same layers.json with reach-band, tracts-stranded, engineers visible. Right column: incidents table (adopt) + fault feature-info + btn-evidence button. Bottom: clock burn-down line chart + stranded-tracts table."
    },

    { "id": "cash", "title": "Cash & Plan", "type": "fixed", "header": { "$ref": "#/shared/header" },
      "root": "… the same three bands. KPI strip: c-below (devices where CASH_DAYS < 2, GENERATED) · c-runout (devices where RUNOUT_DATE = today, GENERATED) · c-stops (count of cit_stops today, GENERATED) · c-noread (devices where CASH_DAYS IS NULL, GENERATED) · c-sole (count of devices where SOLE_DEVICE = 1 — MEASURED, branch class). Left column: g-cash gauge + c-hist histogram of CASH_DAYS. Centre: map-cash. Right column: runout-order table + site feature-info. Bottom: cash-curve line chart + today's stop-list table."
    }
  ],
  "connections": [ /* §2.5 */ ]
}
```

**The shared header node** (`$ref` above is shorthand for the same literal node pasted into all three
pages — `AppPage.header` takes a `LayoutNode`, not a reference):

```jsonc
{ "kind": "row", "gap": 12, "responsive": { "small": { "kind": "column" } }, "children": [
  { "kind": "widget", "widget": { "id": "hdr-title", "type": "text",
      "props": { "content": "Branch & ATM Network Operations", "as": "h3" } } },
  { "kind": "widget", "widget": { "id": "hdr-asof", "type": "kpi",
      "props": { "label": "as of (epoch s) · refresh 120 s", "stat": { "field": "AS_OF_EPOCH", "op": "max" } },
      "dataSource": { "sourceId": "devices" } } },
  { "kind": "widget", "widget": { "id": "hdr-conv", "type": "text",
      "props": { "content": "availability: essential functions · reach standard: 2 mi urban / 5 mi mixed / 10 mi rural (fixed, straight-line)", "as": "body2" } } },
  { "kind": "widget", "widget": { "id": "sel-scope", "type": "filter",
      "props": { "layerId": "devices", "fields": [
        { "name": "DEVICE_CLASS", "label": "Class", "type": "string" },
        { "name": "COUNTY_FIPS",  "label": "County", "type": "string" },
        { "name": "STATUS",       "label": "State",  "type": "string" } ] } } },
  { "kind": "widget", "widget": { "id": "sel-window", "type": "date-filter",
      "props": { "layerId": "telemetry", "field": "BUCKET_TS", "dateMode": "range" } } },
  { "kind": "widget", "widget": { "id": "nav", "type": "page-nav", "props": { "variant": "tabs" } } },
  { "kind": "widget", "widget": { "id": "mode", "type": "theme-switch", "props": { "initial": "dark" } } }
]}
```

`hdr-asof` is the day-1 fallback for the `as-of-stamp` widget of §2.6 — it prints a live maximum epoch
rather than a formatted clock, which is honest but ugly, and it is the one place the design admits a gap.

### 2.2 Theme — trading-desk dark, print light, both measured

```jsonc
"theme": {
  "mode": "dark",
  "colors": {
    "primary":   "#6cb2ff",
    "secondary": "#9fb0c4",
    "success":   "#4ad991",
    "info":      "#6cb2ff",
    "warning":   "#f0b64a",
    "danger":    "#ff7a7e",
    "light":     "#e6edf5",
    "dark":      "#0b1017"
  },
  "fonts": { "scale": "compact" },
  "variables": {
    "--strata-app-bg":    "#0b1017",
    "--strata-panel-bg":  "#131a24",
    "--strata-border":    "#2b3a4d",
    "--strata-fg":        "#e6edf5",
    "--strata-muted":     "#9fb0c4",
    "--strata-mono":      "ui-monospace, SFMono-Regular, Menlo, monospace",
    "--strata-radius-md": "6px",
    "--strata-motion-fast": "90ms"
  },
  "basemap": { "follow": true, "light": "osm", "dark": "osm-dark" }
}
```

The light variant swaps `mode` to `light` and the six informational hexes to their light-panel pairs. The
`theme-switch` `initial` is `"dark"`, matching `theme.mode`, so the basemap pair and the UI agree at load
(manifest §6c).

**The visual character, in two sentences.** A wall-capable operations board: near-black ground, panels one
step above it, monospaced numerals large enough to read across a room, and colour reserved almost entirely
for device state so that a glance answers *what is broken* before any label is read. The light variant
exists to be printed and read at a desk, not to be a second personality — the same layout, the same
numerals, the same state vocabulary, and the same two printed captions.

**Measured contrast** (WCAG 2.1 relative luminance; dark tokens on `#131a24`, light tokens on `#ffffff`).
Every informational state clears 4.5:1 in **both** modes:

| Token | Dark hex | on dark panel | Light hex | on light panel |
|---|---|---|---|---|
| body text | `#e6edf5` | **14.82:1** | `#10161f` | **18.16:1** |
| muted / captions | `#9fb0c4` | **7.90:1** | `#4a5768` | **7.36:1** |
| primary (accent) | `#6cb2ff` | **7.87:1** | `#0b57a4` | **7.21:1** |
| IN SERVICE | `#4ad991` | **9.68:1** | `#0f6b41` | **6.56:1** |
| DEGRADED | `#f0b64a` | **9.57:1** | `#8a5700` | **6.10:1** |
| OUT OF SERVICE | `#ff7a7e` | **6.94:1** | `#b3261e` | **6.54:1** |
| PAST THE CLOCK | `#ff9d5c` | **8.52:1** | `#9a4a00` | **6.26:1** |
| GENERATED notice | `#c3a6ff` | **8.51:1** | `#5b3fbf` | **7.22:1** |

**Map symbol fills are identical in both themes; only the halo changes** — the rule from
`strata/docs/troubleshooting.md` §8, because a dark-mode override that repaints a data colour is how a
navigation band became unreadable in an earlier build. Measured against each ground, with the mode's halo:

| Device state | Fill (both modes) | vs CARTO Dark `#14181c` | fill/halo `#04070a` (dark) | vs CARTO Positron `#f2f2f0` | fill/halo `#10161f` (light) |
|---|---|---|---|---|---|
| in service | `#2fbf71` | 7.49:1 | **8.47:1** | 2.13:1 | **7.62:1** |
| degraded | `#e8a33d` | 8.27:1 | **9.36:1** | 1.92:1 | **8.42:1** |
| out of service | `#e5484d` | 4.56:1 | **5.16:1** | 3.49:1 | **4.64:1** |
| planned closure | `#8b93a1` | 5.76:1 | **6.53:1** | 2.76:1 | **5.87:1** |
| generated (ATM class) | `#8b6cf0` | 4.67:1 | **5.29:1** | 3.41:1 | **4.76:1** |

Halo vs ground: dark `#04070a` on `#14181c` is 1.13:1 — the halo is a *separator against the symbol*, not
against the map, which is why the fill/halo column is the one that matters and why the light mode inverts
to a dark halo (`#10161f` on `#f2f2f0` = **16.20:1**).

**Colour is never the only channel.** The style compiler renders every `esriSMS` marker as a circle —
`esriSMSSquare`, `esriSMSDiamond` and `esriSMSTriangle` are accepted and then *approximated as a circle*
with a warning (verified in `styleCompiler.ts`; harvested in §7). So shape cannot carry meaning here.
State is therefore carried by **colour + marker size + an always-visible legend row naming the state in
words**, and every popup prints the state as text. Device class is carried by size and by the two separate
operational layers, never by shape.

### 2.3 The number that is new, and how it stays honest

> **People out of reach right now** — for every device offline at this moment, the population of the
> tracts whose only cash-access point of that class inside the published band is that device, **net of any
> working device of the same class inside the same band**.

Four properties make it defensible, and all four are visible on screen:

1. **The measured backbone is real.** The per-device criticality table — *if this one office went dark,
   how many people would be beyond the band* — is computed from the published FDIC estate and published
   census population, not from telemetry. §4.7 measures it: **170 of California's 5,384 full-service
   physical offices (3.2 %) are the sole cash access inside their own band for at least one tract, holding
   1,486,347 people across 351 tracts**, the largest single one being **47,881 people**. Only *which*
   device is offline at this second is synthetic.
2. **The subtraction is shown, always.** The KPI beside the headline is the count of working same-class
   devices netted off. Without it the figure is a population map with an outage painted over it. §4 (T14)
   shows how much work the subtraction does: **754 Wells Fargo offices offline statewide put 211,767
   people out of reach, because 33,156,461 people in 7,586 touched tracts keep a working alternative
   inside their band** — while **one** office in Spring Valley puts **47,881** out of reach.
3. **The classes are never summed.** The branch class is measured; the ATM class is generated (§3). The
   app prints two figures with two labels and no total, because a measured number and a generated number
   added together is neither.
4. **The convention is printed and fixed** (B9, B10). Population is a modelled estimate with a vintage —
   the 2020 Census count on 2020 tract geography — and the app says *people*, never *customers*. The band
   counts **cash-access devices**, so the figure is **not** a banking-desert count and is never labelled
   one: the published desert definition counts branches only and excludes ATMs (§1.A(2)).

### 2.4 Capability sweep — every capability, used or refused with a reason

| Capability | Where this design uses it — or why not |
|---|---|
| **Registry widgets** | |
| `map` | The boxed centre of all three pages; the only place the estate is spatial. |
| `kpi` | The full-width strip, five per page, all `stat`-bound to a source (no wiring). |
| `gauge` | Availability (Pulse), clock burn (Dispatch), days of cash (Cash) — left column, `stat`-bound. |
| `chart` | Fault mix, impact decomposition, days-of-cash histogram, and all three full-width serial charts. |
| `table` | The priority list (narrow, source-bound, `rowSelect` adopt/release) and the tab-stacked bottom table on every page. |
| `feature-info` | Device / fault / site detail in the right column, tracking the shared source's selection. |
| `filter` | The header class/county/state selector — the template's own "header selectors → filter everything". |
| `date-filter` | The header window selector over `telemetry.BUCKET_TS`. |
| `page-nav` | The three-page tab strip in the shared header. |
| `theme-switch` | Dark ops ↔ light print, `initial` matched to `theme.mode`. |
| `text` | Title, the two printed captions, the persistent footer notice. |
| `button` | `[Export outage record]` on Dispatch. |
| `legend` | The standard cluster's Legend button (`G`), always on; interactive, and it is where the state vocabulary is named in words. |
| `basemap` | The Basemap drawer of the standard map-controls cluster — always on, fixed top-right (zoom in · zoom out · home | layers · basemap · legend · full screen), configured by `mapControls` (no optional tools). Keyless catalog only; the theme pair is `osm` / `osm-dark`. The Layers / Basemap drawers are **resizable** (the library grip, 260–520 px by drag or arrow key, clamped to the boxed map; the dragged width is session state). `Esc` closes a popup first (the device popup and the outage-record window), then an open drawer, then the app's own steps. |
| `layer-panel` | The Layers drawer of the standard map-controls cluster — not a docked panel, because a docked side panel would push the silhouette toward map+side-column, which §1.1 E forbids. |
| `status-bar` | **Not used** — coordinates, zoom and scale are desk-analyst furniture; a wall board has no room for them and the header's as-of stamp is the only status this audience reads. |
| `list` / `gallery` | **Not used** — its `renderItem` prop is a function a JSON `AppLayout` cannot carry; the priority list is a source-bound `table` instead (§2.1b). |
| `sparkline` | **Not used standalone** — the `kpi` widget's own `sparkline` prop carries the same 24-hour shape inside the strip, where it belongs. |
| `stacked-bar` | **Not used** — its `series` prop is static and cannot follow the header filter; the impact decomposition is a source-bound `chart` instead. |
| `carto` | **Not used** — the CARTO-style category/formula chip rail is a cross-filtering chip row, which §1.1 D bars here (it is a sibling product's navigation). |
| `query` | **Not used** — the header `filter` already publishes the scope every widget reads; a second where-builder would be two sources of truth for one filter. |
| `analysis` | **Not used as a widget** — the buffer runs at build time (§5.E), not as a user-facing tool: an operations desk must not be able to change the band (B10). The `@strata/processing` `buffer` op is used; its panel is not. |
| `weighted-overlay` | **Not used** — suitability weighting is a planning device; nothing here is scored by weights. |
| `swipe` | **Not used** — the swipe divider is a sibling product's comparison device (§1.1 D). |
| `data-actions` | **Not used** — its default actions include export-on-selection, which would produce an outage record outside the evidence path of §1.B(3); evidence leaves this app through one deliberate button. |
| `measure` / `draw` / `coordinates` / `search` / `directions` / `print` / `near-me` / `add-data` / `bookmarks` / `controller` / `share` / `embed` / `video` / `image` / `menu` / `divider` / `card` / `elevation` | **Not used** — each is either desk furniture on a wall board (`measure`, `coordinates`, `bookmarks`, `status-bar`), an authoring affordance that has no place in a locked operations view (`add-data`, `draw`, `share`), a duplicate of an existing path (`print` — export goes through `@strata/export` on one button; `search` — the header filter is the scope control), or an editorial element this silhouette has no band for (`image`, `video`, `embed`, `card`, `menu`, `divider`, `elevation`). `directions` is refused on principle: it needs a routing provider, and B3 forbids a route line anywhere in this app. |
| `placeholder` | Used twice, labelled — one per §2.6 new-widget block, so the design ships either way. |
| **Layout nodes** | |
| `row` / `column` / `grid` | The three bands of every page; `grid columns:5` is the KPI strip, dropping to 2 on `small`. |
| `section` | **Not used** — no scroll page in this app. |
| `card` | **Not used** — the theme's panel background and border already box each region; a second border is noise on a wall. |
| `accordion` | **Not used** — an operations board must not hide a number behind a disclosure triangle. |
| `flow-row` | **Not used** — its use is a wrapping chip row, which §1.1 D bars. |
| `splitter` | **Not used** — a draggable divider would let an operator resize the boxed centre map into a side column and destroy the silhouette (§1.1 E). Fixed widths with `responsive` overrides instead. |
| `panel` | **Not used** as a layout node, for the same silhouette reason; panel *widgets* keep their default resize grips. |
| `window` | **Not used** — nothing in a one-hour decision belongs behind a modal. |
| `views` (+ `mapState`) | **Not used** — the three surfaces are `AppPage`s, not views, because each needs its own header state and its own URL; `views` would nest a second navigation inside the page tabs. |
| `responsive` | Used on all three body containers and on the header (§2.1, Phone). |
| `animate` / `animateOptions` / `autoPlay` | **Not used** — entrance motion on a board that repaints every 120 s reads as flicker, and `autoPlay` is a kiosk device, not an operations one. State motion from the theme stylesheet is kept. |
| App-shell `header` / `footer` / `splash` | All three used: the shared header, the persistent boundary footer, and a splash that states the measured/generated split before anything is read. |
| **Interactivity** | |
| Triggers used | `filterChange` (header selectors), `rowSelect` (ticker/table adopt-release), `featureSelect` (map click), `extentChange` (KPI/chart recompute), `categorySelect` (chart bar → filter), `buttonClick` (export). |
| Triggers not used | `brush` / `rangeSelect` — brushing a chart rail is a sibling product's navigation (§1.1 D). `sketchComplete` — an area outage is selected by the county selector, not drawn, because the desk works from a named region; drawing would also need `draw`, refused above. `hover` — a wall board has no pointer. `timer` — the trigger exists but `<StrataApp>` does not yet mount a `TimerSource` from a `timer` connection (manifest §4.1); refresh is done honestly by `refreshIntervalSeconds` instead (§7). `pageChange` / `viewChange` / `mapClick` / `countChange` / `recordsChange` / `search` / `clear` / `chartClick` — no behaviour in this design depends on them. |
| Actions used | `filter`, `zoomTo`, `flash` and `showStatistics` work today. `message` carries the read-only dispatch acknowledgement. `navigate` and `export` are **authored and degrading** — both are declared action types whose host wiring is not in place, so the ticker-to-Dispatch hop uses the page tab and the export button is an app-local component calling `@strata/export` directly (§7). |
| Actions not used | `panTo` (the map should zoom to a device, not drift), `viewInTable` (the table is always on screen), `setUrlParam` (deep-linking an operations scope would outlive the incident it describes), `showHide` (nothing is hidden), `selectByGeometry` (no sketch), `updateRecord` (write-back is behind B5 and stays a `message` toast until an ESRI backend is named). |
| `dataSource` linking (`sourceId` / `layerId` / `fromWidget`) | The spine of the app: one `devices` source drives the KPI strip, the gauge, the feature-info and the bottom table with **no `connections` at all**; `where` scopes each KPI. `fromWidget` is not used — no widget here publishes records another consumes. |
| **Packages** | |
| `@strata/processing` | `buffer` produces the labelled straight-line band; `pointsWithin` assigns tracts to bands; `nearest` gives the straight-line engineer distance. `hexbinDensity`, `hotspot`, `voronoi`, `weightedOverlay`, `aggregate`, `dotDensity` **not used** — every one of them is a planning or pattern device, and this app answers a one-hour operational question. |
| `@strata/export` | `exportPDF` for the outage record, `exportLayerData` (CSV) for the stranded-tract list. `exportAtlas` **not used** — an atlas is a per-feature page set, and one incident is one page. `exportImage` **not used** — the PDF already carries the map. |
| `@strata/plugin-routing` | `haversineMeters` only, for the straight-line engineer leg. `osrmProvider` and `esriRouteProvider` **deliberately not used** — B3. `fetchIsochrone` **deliberately not used in the template** — it is the named upgrade path of B2 and fires only against a self-hosted endpoint inside the perimeter. |
| `@strata/plugin-search` | **Not used** — `nominatimProvider` is an external call the app cannot make from inside a bank's network (B6), and the header filter is the scope control. |
| `@strata/plugin-timeslider` | **Not used** — a day-replay time bar is a sibling product's signature (§1.1 C); the header `date-filter` gives the window without the motion. |
| `@strata/plugin-statusbar` | **Not used** — same reason as the `status-bar` widget. |
| `@strata/arcade` | Used for one thing: the `valueExpression` that classes a device into `in_service` / `degraded` / `out` / `planned_closure` from the three essential-function flags, so the renderer, the legend and the popup all read the same definition (B9). |
| `@strata/i18n` | **i18n / bilingual — deliberately not used: English-only product decision.** No `lang-switch`, no second locale, no RTL. |
| `@strata/auth-arcgis` / `@strata/feature-arcgis` | Referenced, not exercised in the template: `assertEsriBackend` guards the dispatch write-back, which degrades to a `message` toast (B5). |
| `@strata/theme` | The structured `ThemeSpec` of §2.2 plus `hexToEsri` to emit the state palette into `drawingInfo`. |
| `@strata/data-source` | `StreamDataSource` (poll) is the deployment path for the telemetry feed; the template binds `layerId` sources and relies on `refreshIntervalSeconds`. |

### 2.5 Connections

Fourteen, so the app is alive on first render and every widget participates. The floor is three.

| # | from | trigger | to | action | options | What the user sees |
|---|---|---|---|---|---|---|
| 1 | `sel-scope` | `filterChange` | `map-pulse` | `filter` | `{ "layerId": "devices" }` | Choosing Branch, or a county, re-scopes the map in place — the estate redraws to that class and region without remounting. |
| 2 | `sel-scope` | `filterChange` | `ticker` | `filter` | — | The incident ticker drops to the same scope, so the clock at the top is the clock for what is on the map. |
| 3 | `sel-scope` | `filterChange` | `c-faults` | `filter` | — | The fault-mix bars recompute for the chosen class and region. |
| 4 | `sel-window` | `filterChange` | `trend` | `filter` | `{ "layerId": "telemetry" }` | Switching Today → 7 d redraws the availability line over the longer window; the KPI strip does not move, because the strip is *now*. |
| 5 | `ticker` | `rowSelect` | `map-pulse` | `zoomTo` | `{ "layerId": "devices" }` | Clicking an incident row flies the map to that device and opens its popup; clicking the same row again releases it and the map clears. |
| 6 | `ticker` | `rowSelect` | `map-pulse` | `flash` | `{ "layerId": "devices" }` | The device pulses once on arrival, so the eye finds it on a wall from across the room. |
| 7 | `sel-scope` | `filterChange` | `devices-table` | `filter` | — | The bottom device table follows the header scope, so the table under the map is always the estate the map is showing. |
| 8 | `ticker` | `rowSelect` | — | `navigate` | `{ "pageId": "dispatch" }` | Adopting an incident carries the desk to the Dispatch page with that incident in force. **Degrades today** — see §7; until `<StrataApp>` supplies `onNavigate`, the operator uses the page tab and the adopted incident is already selected there. |
| 9 | `sel-window` | `filterChange` | `map-pulse` | `filter` | `{ "layerId": "telemetry" }` | Switching the window re-scopes the telemetry the map is drawing state from, so the map and the trend chart never disagree about which hours they are describing. |
| 10 | `map-pulse` | `extentChange` | `k-avail` | `showStatistics` | — | Panning to one county recomputes availability for what is in view, and the KPI caption still says *essential functions*. |
| 11 | `map-pulse` | `extentChange` | `k-reach` | `showStatistics` | — | The people-out-of-reach figure recomputes for the visible extent, with the netted-off count beside it. |
| 12 | `c-faults` | `categorySelect` | `map-pulse` | `filter` | `{ "layerId": "devices" }` | Clicking the *card reader* bar filters the map to devices with that fault, and the ticker follows through connection 13. |
| 13 | `c-faults` | `categorySelect` | `ticker` | `filter` | — | The ticker narrows to the same fault class, so the clock ordering is for that fault only. |
| 14 | `btn-evidence` | `buttonClick` | — | `export` | — | One button writes the evidence-grade outage record of §1.B(3): what went down, when, for how long, over how much of the estate, whom it reached, and both printed captions. **Degrades today, on both ends** — the `button` widget has no `buttonClick` emitter and `defaultDispatchers` has no `export` dispatcher, so the connection is authored and inert; the shipped button is an app-local component calling `@strata/export`'s `exportPDF` directly. See §7. |

**`detail` (`feature-info`) needs no connection at all** and deliberately has none: it tracks `rowSelect`
and `featureSelect` on the bus and the bound source's selection, so clicking a ticker row *or* a device on
the map fills the same panel with no wiring. That is the DataSource-linking story the manifest describes,
and it is why the fourteen above are behaviours rather than plumbing.

Dispatch and Cash & Plan repeat 1–13 against their own widget ids (`sel-scope → map-dispatch`,
`incidents → map-dispatch`, `runout → map-cash`, and so on); they are not relisted, and the count above is
the Pulse page plus the one export.

### 2.6 New-widget blocks (manifest §10.3), each with a day-1 fallback

The design ships without either of these. Both are recorded because the fallback is visibly worse, and
because §1.1 B and C assign both devices to this app and to no sibling.

**`service-clock`** — the countdown chip that makes the one-hour decision legible.
*Purpose:* render time remaining against a configured service contract as a burning-down chip, amber at
25 % remaining and red past zero, and state the contract it is counting against.
*Props:* `dueField` (string), `contractLabel` (string), `warnPct` (number, default 25), `size`.
*Emits:* `countChange` when a device crosses a threshold.
*Honors:* `filter` (scope), `refresh`.
*`dataSource`:* `sourceId` / `layerId`; reads `dueField` and the source's current filter.
*Fallback (shipped):* a `gauge` bound to `CLOCK_PCT` plus a `kpi` printing `CLOCK_REMAIN_MIN`, with the
contract in the KPI label. It reads, but it does not burn, and a wall board loses the glance.

**`as-of-stamp`** — the freshness line that makes B4 honest.
*Purpose:* print the feed's newest timestamp as a formatted local clock, with the refresh interval, and
turn amber when the stamp is older than two intervals.
*Props:* `field` (epoch seconds), `intervalSeconds`, `staleMultiplier` (default 2), `format`.
*Emits:* `countChange` on going stale.
*Honors:* `refresh`.
*`dataSource`:* `sourceId` / `layerId`.
*Fallback (shipped):* `hdr-asof`, a `kpi` with `stat: { field: "AS_OF_EPOCH", op: "max" }`. It is live and
correct and it prints a raw epoch integer, which is the ugliest thing on the board.

A third gap is **not** proposed as a widget: the `stacked-bar` widget cannot follow a filter because its
`series` prop is static. That is a defect in an existing widget, not a missing widget, and it is harvested
in §7.

---

## 3. Data sources

Market and build target: **California** (§1.E). Every public source below is a **build-time download**
that ends up inside the perimeter; the shipped app makes no runtime call to a public host (B6). All
geometry is EPSG:4326.

| Layer (`layers.json` id) | Role | Authority | URL | Fields used | Vintage | The trap |
|---|---|---|---|---|---|---|
| `devices` — branch class | **MEASURED.** The real estate: 5,384 full-service physical offices, the map's spine and the denominator of the reach arithmetic | FDIC (federal, public domain) | `https://api.fdic.gov/banks/locations?filters=STALP:CA&limit=10000&format=json` | `CERT NAME OFFNAME UNINUM OFFNUM MAINOFF SERVTYPE ADDRESS CITY COUNTY STCNTY ZIP LATITUDE LONGITUDE ESTYMD BKCLASS RUNDATE` | Index `locations_20260814090007`, created **2026-08-14** — the only vintage the endpoint publishes; `RUNDATE` is `08/14/2026` on every row | **T1** the documented host 301s · **T2** `SERVTYPE_DESC` carries 13 strings for 11 codes — group on numeric `SERVTYPE` · **T3** "branch" is a definition: only 5,384 of 5,550 offices are full-service physical, and 107 share a coordinate with another office · **T7** this register has **no geocode-precision field at all** |
| `devices` — precision flag | Quality flag joined onto the estate, because a device at a ZIP centroid falsifies a distance band | FDIC Summary of Deposits | `https://api.fdic.gov/banks/sod?filters=STALPBR:CA%20AND%20YEAR:2025&limit=10000&format=json` | `UNINUMBR SIMS_PROJECTION SIMS_DESCRIPTION SIMS_LATITUDE SIMS_LONGITUDE BRSERTYP DEPSUMBR` | As of **30 June 2025** | **T6** `SIMS_PROJECTION` is the vocabulary and `SIMS_DESCRIPTION` is a numeric confidence score — they are different fields and are routinely confused · **T7** the vocabulary splits by *case within the same year* · **T8** the two FDIC registers disagree (5,550 vs 5,491) and must never be mixed in one figure |
| `devices` — statutory state | Seeds `planned-closure` / `removed` honestly instead of inventing it (§1.B(4)) | FDIC SoD, two years diffed on `UNINUMBR` | same endpoint, `YEAR:2024` and `YEAR:2025` | `UNINUMBR CERT BRNUM NAMEFULL NAMEBR CITYBR BRSERTYP` | 2024 and 2025 | **T9** `BRNUM` is **not stable** — the same diff keyed on `(CERT, BRNUM)` reports 199 removals where `UNINUMBR` reports 152, a 31 % over-count that looks perfectly plausible |
| `devices` — ATM class | **GENERATED.** The bank's own asset register, which no public source holds | — (synthetic, seed `20260818`) | — | `DEVICE_ID DEVICE_CLASS GEOID COUNTY_FIPS LAT LON` | Generated at build time; stamped `GENERATED 2026-08-18` | **T4** there is **no public register of US bank ATMs** at all · **T5** OpenStreetMap is not a substitute and disqualifies itself on measurement, not on opinion |
| `telemetry` | **GENERATED.** Status, essential-function flags, module faults, uptime, cash level, `AS_OF_EPOCH` | — (synthetic, seed `20260818`, derived from published availability *conventions*, never from geometry) | — | `DEVICE_ID BUCKET_TS IN_SERVICE STATUS FAULT_MODULE CASH_DAYS CASH_STATE REMOTE_FIX AS_OF_EPOCH` | Generated; persistent on-screen notice | Never joined into a measured figure (B7). The join key is `DEVICE_ID`, and it is **filtered to the generated key space** so it cannot attach to a real FDIC office by accident |
| `incidents`, `engineers`, `cit_stops` | **GENERATED.** Open incidents with a service clock; engineer positions; today's stop list | — (synthetic, seed `20260818`) | — | `INCIDENT_ID DEVICE_ID OPENED_AT CLOCK_REMAIN_MIN CLOCK_PCT PEOPLE_OUT` · `ENG_ID LAT LON` · `STOP_ID DEVICE_ID SEQ` | Generated | The service clock is a **configured contract input**, never a constant the template asserts (§1.B(2)). Stop lists are security-sensitive and never reach an unauthenticated surface |
| `tracts` | **MEASURED.** The reporting geography and the population the reach arithmetic is computed over | US Census TIGERweb | `https://tigerweb.geo.census.gov/arcgis/rest/services/TIGERweb/tigerWMS_ACS2022/MapServer/6` (`where=STATE='06'`) | `GEOID STATE COUNTY TRACT BASENAME` | Layer description states **"January 1, 2022 vintage"** | **T11** `objectIdField` is reported `null` in the layer JSON while `returnIdsOnly` reports `objectIdFieldName='OBJECTID'` — bind read-only and read the ids · **T12** the OPTIONS preflight returns 200 with **no** `Access-Control-Allow-Origin`, so a preflighted request fails while a simple GET succeeds |
| `tracts` — population + centre | **MEASURED.** Population, and the **population-weighted centre** the published convention measures from | US Census 2020 Centers of Population | `https://www2.census.gov/geo/docs/reference/cenpop2020/tract/CenPop2020_Mean_TR06.txt` | `STATEFP COUNTYFP TRACTCE POPULATION LATITUDE LONGITUDE` | 2020 Decennial Census | **T13** the file is **UTF-8 with a BOM** — a naive reader names the first column `﻿STATEFP`; and a *geometric* centroid silently changes who counts as outside, so the weighted centre is not optional |
| `tracts` — band classifier | **MEASURED.** Which of 2 / 5 / 10 miles applies to each tract | FFIEC (the CRA census flat file) | `https://www.ffiec.gov/hmda/census/2026/CensusFlatFile2026.zip` → `CensusFlatFile2026.csv`, fields 3, 4, 5, **10**, 15, 23 | state · county · tract · **urban/rural flag** · income level · population | Release dated **07/09/2026**; demography from 2020 Census DHC + 2016–2020 ACS 5-year; tracts from the 2020 Decennial | **T14** the download sits behind an **intermittent** Cloudflare challenge that fails as a silent HTTP 403 · **T15** the file is **not** one row per tract — 11 California counties carry a `999999` aggregate row and a naive sum over-counts by 176,883 people · **T16** the flag is `U`/`M`/`R` and **`M` means *mixed*, not *suburban*** — mapping it to the 5-mile band is an app-level assumption and is printed as one |
| `counties` | Context and the header's region selector | US Census TIGERweb | `…/tigerWMS_ACS2022/MapServer/78` (`where=STATE='06'`) | `GEOID BASENAME` | "January 1, 2022 vintage" | Same CORS posture as the tract layer (T12) |
| `reach-band` | **DERIVED.** The labelled straight-line band around each offline device | `@strata/processing` `buffer` | — | `DEVICE_ID BAND_MI BAND_BASIS` | Recomputed on the refresh cycle | `BAND_BASIS` is the literal string `"straight-line — not driven distance"`, and it is a *field*, so it reaches the popup, the legend and every export (B2) |
| basemap | Ground | OpenStreetMap — catalog `osm` / `osm-dark` (`@strata/map-controls` basemaps, keyless, commercial-ok) | `https://tile.openstreetmap.org/{level}/{col}/{row}.png` (`osm-dark` = the same tiles, inverted) | — | Live | Keyless, so it satisfies B6 in the template — but in a deployment it is served from the customer's own tile cache, because a bank's perimeter does not reach a CDN |

**The ATM ruling, stated rather than dodged.** §4 (T4) reconfirms that no public register of US bank ATMs
exists: FDIC returns `{"total":0}` for every location record nationally whose service type mentions ATM,
and `/banks/atms` is a 404. That finding is load-bearing for *coverage and CRA* work, where it means the
lane renders empty with its citation. **This app is not coverage work.** An operations console consumes
the bank's own asset register, which is proprietary by nature — so the ATM class here is a **declared
synthetic estate**, permitted on exactly the terms every synthetic lane in this category is permitted:
seeded (`20260818`), derived from a **published figure** (the FDIC office count per county) rather than
from published geometry, positioned within tracts in proportion to published 2020 tract population, never
snapped to a real address, never merged with the branch class into a single "service point", and carrying
a persistent on-screen notice. **It never enters a measured figure**: the branch-class reach number is
measured, the ATM-class reach number is generated, the app prints both with their labels and prints no
total (§2.3).

**Nothing public is synthesized.** The branch estate, the tract geography, the population, the
population-weighted centres and the band classifier are all measured, all dated, and all reproducible from
§4.

---

> **Data refresh, 2026-10-13.** The probes below are the 2026-08-20 research. The shipped app was rebuilt
> today by re-running `app/build/build.mjs`. FDIC index **`locations_20261009090008`**: **5,539** offices,
> **5,371** in the estate. Tracts now come from **`tigerWMS_Census2020/MapServer/6`** and counties from **`/82`**,
> because `tigerWMS_ACS2022/MapServer/6` now serves the 2010 tract set (8,057 CA tracts) under its "January 1,
> 2022 vintage" label. Census2020/6 carries exactly the 9,129 GEOIDs. The FFIEC flat file moved to
> `https://www.ffiec.gov/sites/default/files/data/cra/flat-files/CensusFlatFile2026.zip` (the old path 301s there).
> Beyond-band reach is unchanged (317 tracts / 1,149,470 people). Sole-access is **171 offices / 1,491,403
> people**. Full before → after table: `app/README.md`, the 2026-10-13 data-refresh note.

## 4. Verify — the commands and their literal responses

Probed **2026-08-18** from a clean shell. Every output below is literal terminal output from this build,
not a paraphrase and not a citation of another document. Traps are numbered `T1…T18` and are cited by §5
and §6.

### 4.1 The estate — FDIC BankFind locations, California

```
$ curl -sL "https://api.fdic.gov/banks/locations?filters=STALP:CA&limit=1&format=json"
{"meta":{"total":5550,"parameters":{"filters":"STALP:CA","limit":"1"},
 "index":{"name":"locations_20260814090007","createTimestamp":"2026-08-14T11:41:58Z"}},
 "data":[{"data":{"ZIP":"95202","CBSA_NO":"44700","ACQDATE":null,"CBSA_METRO_NAME":"Stockton, CA",
 "BKCLASS":"NM","FI_UNINUM":1012,"LONGITUDE":-121.287809964869,"STNAME":"California",
 "COUNTY":"San Joaquin","MAINOFF":1,"OFFNAME":"Bank of Stockton","RUNDATE":"08/14/2026",
 "NAME":"Bank of Stockton","UNINUM":1012,"SERVTYPE":11,"STCNTY":"06077",
 "SERVTYPE_DESC":"Full Service - Brick and Mortar","CITY":"Stockton","ADDRESS":"301 E Miner Ave",
 "CERT":"1536","STALP":"CA","LATITUDE":37.9567550113223,"OFFNUM":0,"ESTYMD":"08/12/1867","ID":"1012"}}],
 "totals":{"count":5550}}
```

Full pull, then counted (steps 2, 3, 4, 5, 6 of the probe):

```
$ curl -sL ".../locations?filters=STALP:CA&limit=10000&format=json&fields=CERT,NAME,...,RUNDATE"
HTTP 200  2682875B  3.38s

meta.total = 5550 | index {'name': 'locations_20260814090007', 'createTimestamp': '2026-08-14T11:41:58Z'}
rows returned = 5550
fields(21): ADDRESS BKCLASS CBSA_METRO_FLG CERT CITY COUNTY ESTYMD ID LATITUDE LONGITUDE MAINOFF
            NAME OFFNAME OFFNUM RUNDATE SERVTYPE SERVTYPE_DESC STALP STCNTY UNINUM ZIP
SERVTYPE: {11: 5217, 12: 167, 13: 5, 21: 17, 23: 23, 24: 77, 27: 19, 28: 1, 29: 8, 30: 15, 99: 1}
MAINOFF=1: 116
distinct CERT: 176
null coords: 0
extent lon -124.197438..-114.593329  lat 32.545117..41.809351
RUNDATE distinct: ['08/14/2026']
full-service physical (11/12): 5384
SERVTYPE_DESC distinct strings: 13
    5107  'FULL SERVICE - BRICK AND MORTAR'
     167  'FULL SERVICE - RETAIL'
     110  'Full Service - Brick and Mortar'
      77  'LIMITED SERVICE - LOAN PRODUCTION'
      23  'LIMITED SERVICE - DRIVE THRU/DETACHED FACILITY'
      19  'LIMITED SERVICE - MESSENGER'
      15  'LIMITED SERVICE - TRUST'
      11  'LIMITED SERVICE - ADMINISTRATIVE'
       8  'LIMITED SERVICE - MOBILE/SEASONAL'
       6  'Limited Service - Administrative'
       5  'FULL SERVICE - HOME BANKING'
       1  'LIMITED SERVICE - OTHER OFFICE/BRANCH'
       1  'LIMITED SERVICE - RETAIL'
```

CORS, probed with an `Origin` header (step 7):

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

> **T1 — the documented BankFind host has moved.** `banks.data.fdic.gov/api/locations` answers **HTTP
> 301** to `api.fdic.gov/banks/…`. A client that does not follow redirects gets the bare body *"Moved
> Permanently. Redirecting to …"* and no data. Bind `api.fdic.gov` directly. `limit` is hard-capped at
> 10,000 — California's 5,550 fits in one page; a national build needs offset paging.
>
> **T2 — `SERVTYPE_DESC` carries 13 distinct strings for 11 numeric codes.** `'FULL SERVICE - BRICK AND
> MORTAR'` (5,107) and `'Full Service - Brick and Mortar'` (110) are the same service type, as are the
> two administrative spellings. A `uniqueValue` renderer or a `GROUP BY` on the description produces
> **13 classes**, splits the main branch class in two, and makes a device count silently disagree with
> itself. **Render, filter and group on numeric `SERVTYPE`; put the label in the field alias.**
>
> **T3 — "branch" is a definition, not a fact.** Only **5,384 of 5,550** offices are full-service
> physical (`SERVTYPE` 11 or 12); the remainder is 77 loan-production, 17 administrative, 15 trust and 5
> *home banking* offices, none of which a person can walk into. This app's estate is the 5,384, stated on
> screen. 107 offices additionally share an identical coordinate with another office (up to 4 at one
> point), so a naive point count over-states distinct locations.

### 4.2 The ATM class — is there a public register? No.

```
$ curl -sL "https://api.fdic.gov/banks/locations?filters=SERVTYPE_DESC:*ATM*&limit=1&format=json"
{"meta":{"total":0,"parameters":{"filters":"SERVTYPE_DESC:*ATM*","limit":"1"},
 "index":{"name":"locations_20260814090007","createTimestamp":"2026-08-14T11:41:58Z"}},
 "data":[],"totals":{"count":0}}
HTTP 200

$ curl -sL "https://api.fdic.gov/banks/atms?limit=1"
HTTP 404
```

Because an ATM operations app cannot simply accept that, OpenStreetMap was probed as a candidate estate:

```
$ curl -s -X POST https://overpass-api.de/api/interpreter --data-urlencode \
  'data=[out:json][timeout:240];node["amenity"="atm"](32.5,-124.5,42.1,-114.1);out tags;'
HTTP 200 430228B

nodes with amenity=atm in CA bbox = 1896   osm base = 2026-08-18T08:41:16Z
  operator       1287  (67.9%)
  brand          1010  (53.3%)
  name            667  (35.2%)
  network          55  ( 2.9%)
  opening_hours   220  (11.6%)
  cash_in         334  (17.6%)
  ref               4  ( 0.2%)
  check_date      307  (16.2%)
top 12 operators/brands:
     522  (untagged operator)
     316  Bank of America
     288  Wells Fargo
     152  Chase
      52  U.S. Bank
      25  Citibank
      19  San Diego County Credit Union
      18  BMO
      14  Navy Federal Credit Union
      13  Golden 1 Credit Union
      12  California Coast Credit Union
      11  Union Bank
```

The completeness test needs no external total — the FDIC estate supplies its own denominator, since every
full-service branch has at least one ATM before a single off-premise machine is counted:

```
institution                                    FDIC branches   OSM ATMs
Bank of America, National Association                    677        314
Wells Fargo Bank, National Association                   754        288
JPMorgan Chase Bank, National Association                855        152
U.S. Bank National Association                           562         52
Citibank, National Association                           271         25
```

> **T4 — there is no public register of US bank ATMs.** Zero FDIC location records **nationally** carry a
> service type mentioning ATM, and there is no ATM endpoint. For coverage or CRA work that means the lane
> renders empty with this citation. For an operations console it means something different and is ruled
> in §3: the ATM class is the bank's own asset register, and it ships **generated and labelled**.
>
> **T5 — OpenStreetMap disqualifies itself as an estate register, measured twice.** *Identity:* the field
> an operations desk keys telemetry to — the machine reference — is present on **4 nodes of 1,896
> (0.2 %)**, so there is nothing to join a fault to. *Completeness:* OSM lists **152 Chase ATMs** in
> California against **855 Chase branches**, i.e. under a fifth of what the branch estate alone implies
> before any off-premise machine. It is usable as a public *context* layer and it is not usable as an
> estate. **Branch and ATM are never merged into one "service point" class** on either reading.

### 4.3 Geocode precision — and where the register is silent

```
$ curl -sL ".../sod?filters=STALPBR:CA AND YEAR:2025&limit=10000&format=json&fields=...,SIMS_PROJECTION,..."
2025 SIMS_PROJECTION: {'EXACT': 4934, 'StreetAddress': 428, 'M': 57, 'Subaddress': 43,
   'STREETADDRESS': 6, 'PointAddress': 5, 'StreetName': 4, 'POINTADDRESS': 4, 'POSTAL': 3,
   'StreetAddressExt': 2, 'T': 2, 'SUBADDRESS': 1, 'STREETINT': 1, 'StreetInt': 1}
   ZIP/postal-or-unstated precision rows: 62

2024 SIMS_PROJECTION: {'EXACT': 5024, 'StreetAddress': 435, 'M': 62, 'Subaddress': 41,
   'STREETADDRESS': 8, 'PointAddress': 6, 'POINTADDRESS': 5, 'StreetName': 4, 'POSTAL': 4,
   'T': 2, 'StreetAddressExt': 2, 'STREETNAME': 1, 'SUBADDRESS': 1, 'STREETINT': 1, 'StreetInt': 1}
   ZIP/postal-or-unstated precision rows: 68

$ (one full SOD record, 81 fields)
SIMS fields: ['SIMS_ACQUIRED_DATE', 'SIMS_DESCRIPTION', 'SIMS_ESTABLISHED_DATE',
              'SIMS_LATITUDE', 'SIMS_LONGITUDE', 'SIMS_PROJECTION']
   SIMS_DESCRIPTION = '100'          <- a numeric confidence SCORE
   SIMS_PROJECTION  = 'EXACT'        <- the precision VOCABULARY

--- does the CURRENT locations register carry a precision field? ---
fields: ADDRESS BKCLASS CBSA_METRO_FLG CERT CITY COUNTY ESTYMD ID LATITUDE LONGITUDE MAINOFF
        NAME OFFNAME OFFNUM RUNDATE SERVTYPE SERVTYPE_DESC STALP STCNTY UNINUM ZIP
```

Joining the two registers on `UNINUM` ↔ `UNINUMBR` to inherit the flag, and measuring whether they even
agree on where a branch is:

```
SOD 2025 rows=5491 distinct UNINUMBR=5491
locations full-service physical=5384
matched to SOD by UNINUM: 5321  (98.8%)  unmatched: 63
coord disagreement locations vs SOD, miles: n=5321 median=0.0000 p90=0.0000 p99=0.000 max=2.43
  > 0.10 mi: 25   > 0.50 mi: 11   > 2 mi: 1
```

> **T6 — `SIMS_DESCRIPTION` and `SIMS_PROJECTION` are different fields and are routinely confused.** The
> precision *vocabulary* is `SIMS_PROJECTION`; `SIMS_DESCRIPTION` is a free-form numeric confidence score
> (`'100'`, `'99.900000000000006'`, `'89.640000000000001'`, and `None` on 53 rows). A quality filter
> written against the wrong one silently passes everything.
>
> **T7 — the precision vocabulary splits by case *within a single year*, and the register a live app
> binds has no precision field at all.** `StreetAddress` (428) and `STREETADDRESS` (6) are the same
> value; so are `PointAddress` (5) and `POINTADDRESS` (4). Normalise case before filtering. Worse: the
> **`locations` endpoint — the current register, the one this app's estate comes from — carries no
> geocode-quality field whatsoever**. Inherit it from SOD by `UNINUM` ↔ `UNINUMBR` (98.8 % match), and
> render the remaining **63 offices as *precision unstated***, never as good. **62 CA branches sit at
> ZIP/postal or unstated precision**, which can be miles from the real address and therefore falsifies
> any distance band drawn around them.
>
> **T8 — FDIC publishes two registers of the same estate and they disagree.** `locations` reports 5,550
> offices (index 2026-08-14); SOD 2025 reports 5,491 branch records (as of 30 June 2025). Different
> collection, different as-of date, different inclusion rule. **Never mix them in one figure** — the
> current reading comes from `locations`, any series comes from SOD, and each is captioned. The join
> above is a *flag inheritance*, not a merge, and it is safe because the coordinates agree: median
> disagreement 0.0000 mi, with 25 offices over 0.10 mi and one at 2.43 mi, which are flagged.

### 4.4 The statutory device states — measured, not invented

```
$ two SOD years, diffed on the STABLE key UNINUMBR
UNINUMBR 2024=5597 2025=5491 | gone=152 | new=46 | net=-106
of the gone, full-service physical (BRSERTYP 11/12): 144

$ the SAME diff, keyed on (CERT, BRNUM) instead
keys 2024=5597 2025=5491 | gone(2024 not 2025)=199 | new(2025 not 2024)=93
```

And the finding that is this app's premise in one line — the current register, read today, still lists
eight full-service brick-and-mortar offices in two communities that burned in January 2025:

```
$ current locations register rows in Pacific Palisades / Altadena: 8
    Bank of America, National Association | Altadena          | SERVTYPE 11
    Bank of America, National Association | Pacific Palisades | SERVTYPE 11
    U.S. Bank National Association        | Pacific Palisades | SERVTYPE 11
    Citibank, National Association        | Pacific Palisades | SERVTYPE 11
    JPMorgan Chase Bank, N.A.             | Altadena          | SERVTYPE 11
    JPMorgan Chase Bank, N.A.             | Pacific Palisades | SERVTYPE 11
    Wells Fargo Bank, N.A.                | Pacific Palisades | SERVTYPE 11
    City National Bank                    | Pacific Palisades | SERVTYPE 11
```

> **T9 — `BRNUM` is not a stable key, and the error is a plausible-looking 31 %.** The same year-over-year
> diff reports **199** removals on `(CERT, BRNUM)` and **152** on `UNINUMBR` — 47 offices appear to have
> vanished and been replaced when they were only renumbered. Key the estate diff on **`UNINUMBR`**. The
> 152 removals (144 of them full-service physical) are what seeds the `removed` / `planned-closure` device
> states honestly (§1.B(4)); the app builds **no closure-history device** from them — a closure record is
> another product's argument (§1.1 A) — it only refuses to invent a state it can measure.
>
> **T10 — a public register records a charter, not whether a building is open.** Eight offices in
> Pacific Palisades and Altadena are listed as full-service brick-and-mortar in the **2026-08-14** index,
> in communities the OCC issued a closure proclamation for in **January 2025** (§1.B(5)). This is not a
> defect in the FDIC data — it is the exact gap this app exists to fill, and it is why device state comes
> from the bank's own feed and never from the register.

### 4.5 The reporting geography and the population

```
$ curl -s ".../TIGERweb/tigerWMS_ACS2022/MapServer/6?f=json"
{"name": "Census Tracts", "type": "Feature Layer", "objectIdFieldName": null,
 "geometryType": "esriGeometryPolygon", "maxRecordCount": 100000, "capabilities": "Map,Query,Data",
 "description": "Census Tracts; January 1, 2022 vintage", "copyrightText": "Source: U.S. Census Bureau"}
fields: MTFCC OID GEOID STATE COUNTY TRACT BASENAME NAME LSADC FUNCSTAT AREALAND AREAWATER
        STGEOMETRY CENTLAT CENTLON INTPTLAT INTPTLON OBJECTID
extent sr: {'wkid': 102100, 'latestWkid': 3857, ...}

$ .../6/query?where=STATE='06'&returnCountOnly=true   ->  {"count":9129}
$ .../6/query?where=STATE='06'&returnIdsOnly=true     ->  objectIdFieldName= OBJECTID   len= 9129
$ .../78/query?where=STATE='06'&returnCountOnly=true  ->  {"count":58}

$ curl -sI -H "Origin: http://localhost:5173" ".../MapServer/6?f=json"
HTTP/1.1 200
Access-Control-Allow-Origin: http://localhost:5173
Access-Control-Allow-Credentials: true
```

```
$ curl -s "https://www2.census.gov/geo/docs/reference/cenpop2020/tract/CenPop2020_Mean_TR06.txt"
HTTP 200  383295B  ct=text/plain
raw first line bytes: b'\xef\xbb\xbfSTATEFP,COUNTYFP,'
STATEFP,COUNTYFP,TRACTCE,POPULATION,LATITUDE,LONGITUDE
06,001,400100,3038,+37.859207,-122.230347
06,001,400200,2001,+37.848290,-122.249551
rows=9129
SUM(POPULATION)=39538223  vs CA 2020 Census 39,538,223  diff=0
zero-population tracts=32
distinct GEOIDs=9129
```

> **T11 — the tract layer reports `objectIdFieldName: null` in its own JSON and `OBJECTID` from a
> query.** Read the ids; bind read-only. The extent is `wkid 102100` (Web Mercator), so **never measure
> `Shape__Length` or any distance on this layer** — all distance in this app is computed geodesically from
> the 4326 population-weighted centres below.
>
> **T12 — the OPTIONS preflight returns 200 with no `Access-Control-Allow-Origin`** while the simple GET
> echoes the origin. A preflighted request (any custom header) fails; a plain GET succeeds. This app
> downloads the layer at build time anyway (B6), which sidesteps it entirely.
>
> **T13 — the centres file is UTF-8 with a BOM, and the *weighted* centre is not optional.** The first
> bytes are `EF BB BF`, so a naive CSV reader names the first column `﻿STATEFP` and every join on state
> FIPS fails. Read it as `utf-8-sig`. And the file is the **population-weighted** centre, which is what
> the published convention measures from — swapping in a geometric centroid silently changes who counts
> as outside. The sum reconciles to California's published 2020 total **exactly** (39,538,223, diff 0),
> which is the assertion every build should run.

### 4.6 The band classifier

```
$ curl -sI "https://www.ffiec.gov/hmda/census/2026/CensusFlatFile2026.zip"          # default UA
  HTTP 403  ct=text/html; charset=UTF-8

$ curl -sIL -A "<browser UA>" "…/CensusFlatFile2026.zip"                            # browser UA, HEAD
  HTTP 200  ct=application/zip  final=https://www.ffiec.gov/sites/default/files/data/cra/flat-files/CensusFlatFile2026.zip

$ curl -sL -A "<browser UA>" "…/CensusFlatFile2026.zip" -o ffiec2026.zip            # 11:45, GET
  HTTP 403  244647B                       <- a Cloudflare CAPTCHA page, served as the ZIP

$ curl -sL -A "<browser UA>" -H "Referer: …" -H "Accept: text/html,…" \
       -H "Sec-Fetch-Mode: navigate" "…/CensusFlatFile2026.zip" -o ffiec2026.zip    # 11:45, GET
  HTTP 200  95033841B

$ curl -sL -A "<browser UA>" -r 0-99 "…/CensusFlatFile2026.zip"                     # 11:46, UA only
  HTTP 206  100B  ct=application/zip

$ unzip -l ffiec2026.zip
   CensusFlatFile2026.csv 301371095
```

```
$ parse the California rows (fields 3,4,5,10,15,23)
total rows in file: 87276
CA rows (incl county-aggregate): 9140
rows with tract '999999': 11 counties: ['003','011','015','021','027','043','049','051','063','091','105']
CA tract rows after filter: 9129
urban/rural flag (field 10): {'M': 2016, 'U': 6731, 'R': 382}
income level (field 15): {'0': 209, '1': 554, '2': 2318, '3': 3148, '4': 2900}
SUM pop naive (incl aggregates): 39715106
SUM pop filtered              : 39538223
fields in a full record: 1212
```

```
$ join check against the centres file
FFIEC join: in cenpop not in ffiec = 0 | in ffiec not in cenpop = 0
population mismatch cenpop vs FFIEC on 0 of 9129 tracts
```

> **T14 — the FFIEC download sits behind an *intermittent* Cloudflare challenge that fails as a silent
> HTTP 403.** A default `curl` gets a 244,633-byte HTML *CAPTCHA Error* page under HTTP 403. A browser
> `User-Agent` is **not reliably enough**: the same URL and UA returned **403 at 11:45** and **206 at
> 11:46**; the 200 came only with a `Referer` and the browser `Accept`/`Sec-Fetch` set. **An unattended
> ingest that maps 403 → "file missing" ships an app with no band classifier and no error.** Fetch once by
> hand, checksum it, store it inside the perimeter, and fail loudly on a non-ZIP body.
>
> **T15 — the flat file is not one row per tract.** Eleven small California counties carry a
> `tract='999999'` county-aggregate row **in addition to** their tracts. Summing population naively gives
> **39,715,106** against the true **39,538,223** — an over-count of **176,883 people (0.45 %)**, with no
> error and a perfectly plausible total. Filter `tract != '999999'` before any aggregation, then assert
> the state total. After filtering: **9,129 rows**, joining to the centres file with **zero orphans in
> either direction** and **zero population mismatches**.
>
> **T16 — the flag is `U`/`M`/`R` and `M` means *mixed*, not *suburban*.** Per the FFIEC release doc, `M`
> is a tract containing both urban and rural blocks, classified by Census at the **block** level. The
> published 2 / 5 / 10-mile convention names *urban / suburban / rural*, and there is no reproducible
> suburban classifier here. **Mapping `M → the 5-mile band` is an app-level assumption, and this app
> prints it as one** in the header caption and in every export. It is fixed; nothing on screen changes it
> (B10).

### 4.7 The reach arithmetic — measured end to end

Geodesic (haversine) miles from each tract's 2020 population-weighted centre to each of the 5,384
full-service physical offices; band from the FFIEC flag, `U`→2 mi, `M`→5 mi, `R`→10 mi.

```
offices (SERVTYPE 11/12) = 5384
tracts = 9129  pop = 39538223
band mix: 2mi 6731 tracts / 5mi 2016 / 10mi 382

=== BASELINE, before any outage ===
  beyond band (0 offices in band): 317 tracts / 1149470 people
  sole-office tracts (exactly 1)  : 351 tracts / 1486347 people
  nearest-office distance mi: median 0.71  p90 2.12  p99 11.56  max 84.36

=== THE NEW NUMBER — per-office single-point-of-failure population ===
  offices that are the sole cash access for >=1 tract: 170 of 5384 (3.2%)
  population held by a sole office                   : 1486347
  largest single office                              : 47881 people
  top 10:
      47881  JPMorgan Chase Bank, N.A.     Spring Valley    San Diego
      39685  Wells Fargo Bank, N.A.        Calexico         Imperial
      34804  U.S. Bank National Assoc.     Ridgecrest       Kern
      32352  U.S. Bank National Assoc.     Riverside        Riverside
      29622  Mechanics Bank                Brawley          Imperial
      29092  Wells Fargo Bank, N.A.        Lemoore          Kings
      27175  U.S. Bank National Assoc.     Wasco            Kern
      25668  U.S. Bank National Assoc.     Lake Elsinore    Riverside
      23686  U.S. Bank National Assoc.     San Bernardino   San Bernardino
      22939  BMO Bank National Assoc.      Corcoran         Kings
```

Cross-check against an independently computed reading of the same published convention: the baseline
**317 tracts / 1,149,470 people** reproduces exactly. The pipeline is therefore verified, not merely run.

The scenario table — the same arithmetic with a set of devices marked offline:

```
=== SCENARIO TABLE (same fixed convention) ===
label                                     devices  tracts newly out  POP OUT OF REACH  touched-but-covered
Palisades + Altadena, 8 offices                 8                 0                 0   38 tracts /   157019
Spring Valley Chase, 1 office                   1                10             47881   10 tracts /    42271
Imperial County, all offices                    9                34            157230    0 tracts /        0
Kern County, all offices                       70               200            781244    0 tracts /        0
Los Angeles County, all offices              1382              2403           9630164  111 tracts /   490034
Wells Fargo statewide (single institution)    754                49            211767 7586 tracts / 33156461
```

> **T17 — without the subtraction the number is a population map with an outage painted over it, and the
> subtraction does most of the work.** Eight offices dark in Pacific Palisades and Altadena put **zero**
> people out of reach — 38 tracts are touched and every one of them keeps a working same-class office
> inside its band (mean 42.9 alternatives). One office in Spring Valley puts **47,881** out of reach.
> **754** Wells Fargo offices dark statewide put **211,767** out of reach, because 33,156,461 people
> across 7,586 touched tracts keep an alternative. A design that reported *people inside the band of an
> offline device* would have reported 157,019 for the first row and roughly 33 million for the last, and
> both would be wrong. **The netted-off count is displayed beside the headline, always** (§2.3).
>
> **T18 — the classifier moves the baseline by 3×, which is exactly why this app fixes one and prints
> it.** The same arithmetic under a county-level metro classifier (Census July-2023 CBSA delineation:
> Metropolitan→2 mi, Micropolitan→5 mi, outside any CBSA→10 mi; 47 of 58 CA counties are in a CBSA, 37
> metro and 10 micro) gives **926 tracts / 3,568,904 people** beyond the band and **258 sole-access
> offices**, against **317 / 1,149,470** and **170** on the tract-level FFIEC flag. Both are defensible
> readings of the same published convention. **This app takes the tract-level flag, prints it, and offers
> no control that changes it** — arguing about the standard is another product's entire argument (§1.1 A),
> and an operations desk that could move the standard could move its own impact number.

---

## 5. Build steps

**Path: the React `<StrataApp config={AppLayout}>` engine.** Three `AppPage`s, an app-shell `header` and
`footer`, `page-nav` tabs, a structured `ThemeSpec` and declarative `connections` are all engine features;
the house vanilla pattern has no multi-page layout and would mean hand-rolling the page router, the theme
compiler and the bus. The map spec stays a plain `layers.json` and is never merged into the `AppLayout`.

### Guided wizard — the prompts that assign the app's defaults

| # | Question | Options → **default** | What the default assigns |
|---|---|---|---|
| 1 · App | Title? | free → **"Branch & ATM Network Operations"** | header title, splash, PDF header |
| 2 · Market | Estate region? | **California (statewide)** · one county · a county set | the FDIC filter, `initialState.viewpoint`, the county selector's domain |
| 3 · Pages | Which pages? `[multi]` | **Pulse + Dispatch + Cash & Plan** · any subset | the `AppPage` set and the `page-nav` tabs |
| 4 · Estate | Branch source? | **FDIC BankFind, built in** · my FeatureServer · a Data-Store upload | the `devices` branch class and its vintage caption |
| 5 · ATM class | ATM source? | **generated, seeded, labelled** · my FeatureServer · omit the class entirely | the `devices` ATM class + the persistent GENERATED notice (T4, T5) |
| 6 · Availability | Which convention? | **essential functions** · any function · network | the string printed beside every availability figure (B9) |
| 7 · Service clock | Contract minutes for a first-line visit? | **120** · 60 · 240 · other | `CLOCK_REMAIN_MIN` thresholds, the gauge bands, the printed contract label |
| 8 · Reach | Band standard? | **2 mi urban / 5 mi mixed / 10 mi rural, FFIEC tract flag** *(fixed — not a runtime control)* | `BAND_MI`, the header caption, the export caption (B10, T16) |
| 9 · Drive-time | Self-hosted isochrone endpoint? | **none → labelled straight-line band** · a Valhalla/ORS URL inside the perimeter | whether `buffer` or `fetchIsochrone` produces `reach-band`, and the `BAND_BASIS` label (B2) |
| 10 · Refresh | Feed cadence? | **120 s** · 60 s · 300 s | `refreshIntervalSeconds` and the as-of stale threshold (B4) |
| 11 · Write-back | Writable ESRI backend? | **none → propose-and-acknowledge locally** · a named backend URL | whether `[Dispatch]` calls `updateRecord` or raises a `message` toast (B5) |
| 12 · Theme | Mode? | **dark, wall-capable** · light print | the `ThemeSpec` and the `theme-switch` `initial` |

Echo the choices — *"California · 3 pages · FDIC estate + generated ATM class · essential functions · 120 min
clock · 2/5/10 fixed · straight-line band · 120 s refresh · read-only · dark"* — confirm, then run A–J.

### The prompt-script (run in order)

```
A. /new-app — "Branch & ATM Network Operations". Template: ops-command, three fixed pages
   (pulse · dispatch · cash) sharing one app-shell header (page-nav tabs, as-of KPI, class ▾, county ▾,
   window ▾, theme-switch) and one footer notice. Structured dark ThemeSpec per §2.2, light variant
   registered. NO lang-switch and no second locale — the app ships English only (B8). Install deps.

B. DATA — build-time only, nothing at runtime (B6). Seed 20260818 for every generated column.
   1. Pull FDIC locations STALP:CA (§4.1). Keep SERVTYPE in (11,12) -> 5,384 offices. Group and render
      on numeric SERVTYPE, never SERVTYPE_DESC (T2). Assert 5,550 total and 5,384 physical, and fail the
      build if either moves without the index name moving (T3).
   2. Pull SOD 2025, join on UNINUM <-> UNINUMBR, inherit SIMS_PROJECTION as PRECISION after
      upper-casing it (T7). The 63 unmatched offices get PRECISION='unstated' — never 'good' (T7).
      Flag the 25 offices whose two registers disagree by more than 0.10 mi (T8). Do NOT merge the
      registers into one count (T8).
   3. Pull SOD 2024, diff on UNINUMBR (never on CERT+BRNUM, T9) -> 152 removals; use them to seed the
      'removed' and 'planned-closure' device states. Build no closure-history chart, series or ranking
      from them (§1.1 A).
   4. Download CenPop2020_Mean_TR06.txt as utf-8-sig (T13). Assert SUM(POPULATION) == 39538223.
   5. Download the FFIEC 2026 flat file by hand with a browser UA + Referer, checksum it, and store it
      inside the perimeter; fail loudly on a non-ZIP body (T14). Filter tract != '999999' (T15), take
      fields 3,4,5,10 -> GEOID + UR flag, assert 9,129 rows and zero join orphans against (4).
   6. Download TIGERweb tracts /6 and counties /78 for STATE='06' as GeoJSON; bind read-only (T11).
   7. GENERATE, seeded: the ATM class (count per county derived from the FDIC office count per county;
      positions drawn within tracts in proportion to 2020 tract population; never snapped to an address;
      DEVICE_ID in a key space disjoint from any FDIC identifier), telemetry, incidents, engineers and
      cit_stops. Stamp every generated row GENERATED 2026-08-18.

C. REACH — the measured backbone, computed once at build time and refreshed with the feed.
   Band per tract from the UR flag: U->2, M->5, R->10 miles (T16). Geodesic haversine from each tract's
   population-weighted centre to every branch-class office. Write per tract: IN_BAND_COUNT,
   SOLE_DEVICE_ID, REACH_STATE in {covered, sole, beyond}; per office: SOLE_POP.
   Assert the baseline reproduces §4.7 exactly: 317 tracts / 1,149,470 beyond; 170 sole-access offices;
   1,486,347 people held by a sole office; max 47,881. A build that does not reproduce these has changed
   something and must say what.
   Compute the ATM-class version separately, into ATM_* columns. NEVER add the two (B7, §2.3).

D. LAYERS.JSON — genuine ESRI JSON only.
   drawingInfo: uniqueValue on DEVICE_STATE via an arcade valueExpression that derives the state from the
   three essential-function flags, so renderer, legend and popup share one definition (B9). Fills from
   §2.2 (identical in both themes); outline = the mode's halo. Marker style stays esriSMSCircle — square,
   diamond and triangle are silently approximated as circles by the compiler, so shape cannot carry
   meaning (§2.2, §7). Size carries class; colour carries state; the legend names both in words.
   Polygon fills (tracts, reach-band) at alpha ~40/255.
   popupInfo per layer: device -> label, class, state, fault module, availability convention, precision,
   statutory state; tract -> GEOID, POP2020, band miles, band basis string, in-band device count.
   refreshIntervalSeconds: 120 on the telemetry-bearing layer (B4).
   baseMap: CARTO Dark Matter with the ESRI {level}/{col}/{row} tokens; Positron as the light pair.

E. THE BAND — @strata/processing buffer around each offline device at its tract's BAND_MI, written as
   the reach-band layer with BAND_BASIS = "straight-line - not driven distance" as a real FIELD, so it
   reaches the popup, the legend and every export (B2). If and only if the wizard named a self-hosted
   isochrone endpoint, swap buffer for fetchIsochrone and change the label with it. Never call a public
   routing host (B3, §1.E(3)).

F. PULSE — build §2.1b verbatim: the five-KPI grid, the gauge + fault chart column, the boxed map, the
   ticker + feature-info column, the availability trend + device table. Wire connections 1-13 (§2.5).

G. DISPATCH — the same three bands against the adopted incident. The map carries the offline device, its
   labelled band, the stranded tracts, the netted-off working devices, and engineers as points joined by
   a STRAIGHT connector carrying a printed straight-line distance (B3). [Dispatch] calls updateRecord
   only behind a named writable ESRI backend and otherwise raises a message toast (B5).

H. CASH & PLAN — the same three bands over cash state, drawn on top of the MEASURED sole-device estate.
   No cost card, no tariff, no per-run or per-unit money figure, no replenishment calendar and no time
   bar anywhere on this page (§1.1 C).

I. EXPORT — one button, one document: exportPDF("outage-record") carrying what went down, when, how long,
   how much of the estate, whom it reached, the netted-off count, the availability convention, the reach
   standard, the band basis, and a GENERATED notice for every synthetic input (§1.B(3), B9, B10).
   exportLayerData(csv) for the stranded-tract list, carrying the same captions.

J. Run §6. Log every gap to §7.
```

---

## 6. Verify the app

Benchmarked against the §1 market, not against a generic dashboard checklist. Every row is a pass/fail a
second person can run.

### 6.1 The silhouette and the boundaries

| Check | Pass |
|---|---|
| Before any colour is seen the app reads as a **full-width KPI board over a boxed centre map with flanking columns** — not a map with a side column, and not a table over a demoted map | ☐ |
| Three pages, one `layers.json`, one shared header, one footer notice; `page-nav` moves between them | ☐ |
| Readable on a wall at 3 m: KPI numerals, gauge and state colours resolve; nothing load-bearing is under 14 px | ☐ |
| **B1** the footer names the app as analytics, not a system of record, on every page | ☐ |
| **B2** every band on screen, in every popup and in every export carries *"straight-line — not driven distance"*; no isochrone is drawn unless a self-hosted endpoint was named | ☐ |
| **B3** no route line exists anywhere; the engineer leg and the CIT leg are straight connectors with a printed straight-line distance; nothing is labelled optimal and no stop order is computed | ☐ |
| **B4** the as-of stamp is visible on all three pages and advances on the refresh cadence; blocking the feed turns it amber within two intervals | ☐ |
| **B5** with no ESRI backend named, `[Dispatch]` raises a toast and changes nothing server-side — and the whole loop still demonstrates | ☐ |
| **B6** with the network cut after load, the app still renders every layer (build-time data) and only the basemap degrades | ☐ |
| **B7** every generated column and the whole ATM class carry a persistent notice — not a status-line whisper — and no figure mixes a measured and a generated input | ☐ |
| **B8** grep the built bundle and every export for `lang-switch`, `dir="rtl"`, an `ar` locale and any Arabic string: **zero hits**; every label, alias, caption, chip, header and PDF string is English; direction is LTR everywhere | ☐ |
| **B9** every availability figure on screen and in the PDF is followed by *essential functions* | ☐ |
| **B10** the reach standard is printed in the header and in every export, and **no control anywhere changes it**; the app never shows one population under two standards | ☐ |

### 6.2 The signature loop, end to end, in under ten seconds

| Check | Pass |
|---|---|
| A row in the ticker → the map flies to that device, flashes it, opens its popup, and the right-column detail fills — with no instruction on screen | ☐ |
| Clicking the same row again **releases**: highlight cleared, popup closed, detail back to its empty text | ☐ |
| Adopting the incident carries the desk to Dispatch with that incident in force (or, until `onNavigate` lands, the Dispatch tab opens already scoped — §7) | ☐ |
| On Dispatch the headline **people out of reach** and the **devices netted off** count appear together; neither is ever shown alone | ☐ |
| The clock gauge burns down against the **configured** contract, and the contract is named on screen | ☐ |
| `[Export outage record]` produces a PDF carrying all of: what, when, duration, estate share, people reached, netted-off count, availability convention, reach standard, band basis, generated notices | ☐ |

### 6.3 The numbers are the ones §4 measured

| Check | Pass |
|---|---|
| The estate loads **5,384** full-service physical offices from **5,550** rows, index `locations_20260814090007` | ☐ |
| The device class counts group on numeric `SERVTYPE` — a `GROUP BY SERVTYPE_DESC` anywhere in the build is a fail (T2) | ☐ |
| The tract set is **9,129**, population sums to **39,538,223**, and the FFIEC join reports zero orphans (T13, T15) | ☐ |
| The baseline reproduces §4.7: **317** tracts / **1,149,470** people beyond the band; **170** sole-access offices; **1,486,347** people held by a sole office; largest **47,881** | ☐ |
| Marking the eight Pacific Palisades / Altadena offices offline yields **0** people out of reach and **38** touched-but-covered tracts — the subtraction visibly doing its work (T17) | ☐ |
| Marking the Spring Valley office offline yields **47,881** (T17) | ☐ |
| The **63** offices with no SOD match render as *precision unstated*, and the **62** ZIP/postal-precision offices are flagged in the popup (T7) | ☐ |
| The removal seed uses `UNINUMBR` — a build that reports 199 removals has keyed on `BRNUM` and is wrong (T9) | ☐ |
| Branch-class and ATM-class reach figures are shown separately, labelled, and **never summed** | ☐ |

### 6.4 Accessibility and theme

| Check | Pass |
|---|---|
| Every informational token measures ≥ 4.5:1 on its own panel in **both** modes (§2.2 table re-measured against the built CSS) | ☐ |
| Device state is never conveyed by colour alone — the legend names each state in words, the popup prints it, and marker size is a second channel | ☐ |
| Data colours are **identical** in both themes; only the halo changes (§2.2) | ☐ |
| Switching the theme swaps the basemap to its pair, does not enter the undo history, and does not alter the saved map spec | ☐ |
| At `small` every side-by-side row is a single column, the KPI grid is two-wide, the map keeps 320 px, and both printed captions are still visible | ☐ |

### 6.5 The market bar (judge, not tick)

| Check | Pass |
|---|---|
| Does the app convert an outage into a statement about **people**, live — which no console in §1.A(1) does, and which no location tool in §1.A(2) does on this clock? | ☐ (judge) |
| Would an operations desk reach a remote-fix-or-roll decision from this screen faster than from a device list? | ☐ (judge) |
| Is the outage record evidence-grade enough to sit beside a 36-hour incident notification (§1.B(3))? | ☐ (judge) |
| Read next to this sector's other applications, is it instantly a different product — not a re-skin of a coverage scoreboard, a fraud queue or a cash-cost planner? | ☐ (judge) |

---

## 7. Harvest — gaps to record in `strata/docs/troubleshooting.md`

Each is written as symptom → cause → guard, with its marker, ready to paste under the named section.

1. **§7 Rendering — `[core: open]` · Marker *shape* cannot carry meaning; every `esriSMS` renders as a
   circle.** *Symptom:* a `uniqueValue` renderer authored with `esriSMSSquare` for branches and
   `esriSMSCircle` for ATMs draws two identical circle sets, and the legend implies a difference the map
   does not show. *Cause:* `styleCompiler.ts` maps every marker symbol to a MapLibre `circle` layer and
   emits the warning *"marker style '…' approximated as circle"*; `style` is read only to produce that
   warning. *Guard:* encode categorical difference in **colour, radius and the legend text**, never in
   marker style; treat the compiler warning as an error in a build that depends on shape. **This also
   corrects the existing §6 entry** *"Use `esriSMSCircle` / `Square` / `Diamond` / `Triangle`"*, which
   reads today as though the four are distinguishable — they are accepted, not rendered.

2. **§7 Rendering — `[core: open]` · `stacked-bar` cannot follow a filter.** *Symptom:* an impact
   decomposition authored as `stacked-bar` freezes while every other widget re-scopes. *Cause:* its
   `series` prop is a static `{label,value,color}[]` with no `dataSource` path. *Guard:* use a
   source-bound `chart` (`kind:"bar"`) for anything that must follow a filter, and reserve `stacked-bar`
   for a genuinely fixed composition. Candidate fix: accept `stat` + `dataSource` the way `kpi` and
   `gauge` already do.

3. **§9 Suites — `[core: open]` · `timer → refresh` is declared but not mounted.** *Symptom:* a
   `{"trigger":"timer","action":"refresh"}` connection is accepted by the schema and never fires.
   *Cause:* the trigger type, `TimerSource` and the `refresh` dispatcher all ship, but `<StrataApp>` does
   not mount a `TimerSource` from a `timer` connection and does not supply the `onRefresh` callback
   (manifest §4.1, §4.2). *Guard:* express near-real-time as `refreshIntervalSeconds` on the layer, which
   is honoured for `arcgis-feature` and `strata` sources — **and note that it is not honoured for
   `geojson`**, so a template whose data is a build-time GeoJSON has no auto-refresh at all and must say
   so rather than implying a live feed.

4. **§9 Suites — `[core: open]` · `navigate` is declared but has no host callback.** *Symptom:* a
   `rowSelect → navigate {pageId}` connection is accepted and nothing happens. *Cause:* the dispatcher
   ships; `<StrataApp>` does not yet supply `onNavigate`. *Guard:* author the connection anyway — it is
   correct and will light up — and give the user a `page-nav` tab as the day-1 path, with the target page
   already scoped by the shared source so the arrival is not empty.

5. **§9 Suites — `[core: open]` · `buttonClick → export` is inert on both ends.** *Symptom:* an
   `[Export …]` button wired declaratively produces nothing. *Cause:* two independent gaps in the same
   chain — the `button` widget has no `buttonClick` emitter (manifest §4.1 lists the widget emitters as
   pending), and `defaultDispatchers` implements no `export` dispatcher at all, although `export` is a
   declared `StrataActionType` and `defaultDataActions` emits an `export` *trigger*. *Guard:* ship the
   export as an app-local component calling `@strata/export` directly, author the connection anyway so it
   lights up when both ends land, and **never assume a declared action has a dispatcher** — grep
   `defaultDispatchers` before wiring one. `export` is currently the only action type in the enum with no
   default dispatcher.

6. **§3 Field semantics — `[data]` · Two fields on the same record carry the precision and the
   confidence, and they are confused constantly.** *Symptom:* a geocode-quality filter passes every row.
   *Cause:* FDIC SoD publishes `SIMS_PROJECTION` (the vocabulary: `EXACT`, `StreetAddress`, `POSTAL`, …)
   **and** `SIMS_DESCRIPTION` (a free-form numeric confidence score, `'100'`, `'89.640000000000001'`,
   `None`). *Guard:* filter on `SIMS_PROJECTION`, upper-cased — the vocabulary **splits by case inside a
   single year** (`StreetAddress` 428 vs `STREETADDRESS` 6). See also T6, T7.

7. **§1 Identity — `[data]` · A year-over-year estate diff keyed on a branch number over-states churn by
   a third.** *Symptom:* 199 branches appear to have closed between two annual files; 47 of them reopen
   under a new number. *Cause:* `BRNUM` is reassigned; `UNINUMBR` is the stable office identifier.
   *Guard:* diff on `UNINUMBR`, and assert the net change against the two published totals.

8. **§5 Services — `[data]` · A Cloudflare challenge that fails as an intermittent HTTP 403.** *Symptom:*
   the same URL, the same user agent, returns a 244 KB HTML CAPTCHA page under HTTP 403 at one minute and
   the file at the next. *Cause:* an adaptive bot challenge in front of a public statistical file.
   *Guard:* never map 403 → *file missing*; assert the content type and the magic bytes, retry, and prefer
   a checksummed copy held inside the perimeter. Generalises the known silent-403 trap by adding
   **intermittency**, which defeats a one-shot smoke test.

9. **§3 Field semantics — `[data]` · A national register can be authoritative and still be silent about
   the thing the app is named after.** *Symptom:* an ATM operations app has no ATM source. *Cause:* there
   is no public register of US bank ATMs; the crowd-sourced alternative carries a machine reference on
   0.2 % of nodes and lists under a fifth of one operator's implied estate. *Guard:* say so, render the
   lane from the customer's own register, and — where the template must show something — generate it
   seeded, label it, and keep it out of every measured figure. **Never merge two device classes into one
   "service point" class to hide the gap.**

10. **§4 Geometry — `[app]` · A population-weighted centre is not a centroid, and a BOM is not nothing.**
   *Symptom:* a coverage figure that is plausible and wrong; or every state-FIPS join failing on the first
   row. *Cause:* substituting a geometric centroid for the published population-weighted centre changes
   who counts as outside; and the published centres file is UTF-8 **with a BOM**, so a naive reader names
   the first column `﻿STATEFP`. *Guard:* read `utf-8-sig`, use the weighted centre, and assert the state
   population total (39,538,223 for California) before computing anything.

11. **§3 Field semantics — `[app]` · A three-way band standard has no reproducible three-way classifier.**
    *Symptom:* two honest builds of the same published convention disagree by 3× — 1,149,470 people beyond
    the band against 3,568,904. *Cause:* the convention names *urban / suburban / rural*; the available
    tract-level flag is `U`/`M`/`R` where `M` is **mixed**, and the alternative is a county-level metro
    classification. *Guard:* pick one, print it on screen and in every export, and never let a user change
    it inside an app whose own number depends on it.

---

## 8. Sources

**Market and obligations (all page-verified in §1, dates as read).** NCR Atleos APTRA Vision solution
guide · NCR Atleos Device Management · NCR Atleos ATM management services · NCR Atleos ATM as a Service ·
Diebold Nixdorf Vynamic View · Auriga WWS Proactive Monitoring OMNIA · INETCO Insight · Cennox ATM field
services · the ATM-availability-definition survey (`mmglobalsolutionsconsulting.com`) · Kalibrate financial
services · Audiense In-Person (formerly Buxton) · CARTO banking · Esri branch network optimization ·
GeoDataVision · Fed Communities Banking Deserts Dashboard · LINK *Cash Access Assessment Policy* v1.0
(6 September 2024) · FCA *Access to cash* · 12 CFR Part 53 (36-hour incident notification) ·
12 U.S.C. 1831r-1 (branch-closing notice) · OCC news release 2025-2 (California wildfire closures,
8 January 2025) · Federal Reserve SR 20-24 / FDIC FIL-103-2020 (operational resilience) · OCC Bulletins
2025-5 and 2025-18 (the CRA unwind) · the outage-management-system literature.

**Data, each verified in §4 with literal output on 2026-08-18.** FDIC BankFind *locations*
(`api.fdic.gov/banks/locations`) · FDIC *Summary of Deposits* (`api.fdic.gov/banks/sod`, 2024 and 2025) ·
US Census TIGERweb ACS2022 tracts `/6` and counties `/78` · US Census 2020 Centers of Population,
California tracts (`CenPop2020_Mean_TR06.txt`) · FFIEC CRA census flat file, 2026 processing year ·
US Census / OMB July 2023 CBSA delineation file (`list1_2023.xlsx`, used only for the §4.7 T18 sensitivity)
· OpenStreetMap via Overpass (`amenity=atm`, California — probed and **disqualified as an estate**) ·
OpenStreetMap basemap tiles (catalog `osm` / `osm-dark`, keyless).

**Library references.** `recipes/COMPONENT-MANIFEST.md` (§2 layout nodes, §3 widgets, §4 connections, §5
`layers.json`, §6 theme, §10 charter) · `strata/docs/guide/app-design.md` (silhouette families,
complexity tiers, ship checklist) · `strata/docs/how-to/find-and-verify-data.md` §2 (the seven-step probe
this §4 follows) · `strata/docs/troubleshooting.md` (§1 identity, §3 field semantics, §4 geometry,
§5 services, §7 rendering, §8 colour and contrast) · `strata/docs/guide/building-apps.md` ·
`recipes/README.md` (the recipe contract).

**Shared data record.** `.private/data_sources/data_sources_ca.md` and
`.private/data_sources/data_sources_national.md` — where the California and national feeds probed by this
build are recorded for reuse. Nothing in this recipe depends on reading them: every figure above is
carried here as literal output.
