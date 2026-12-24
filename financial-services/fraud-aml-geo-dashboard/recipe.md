# Recipe — Fraud / AML Geo-Dashboard (Financial Services)

**Template:** `triage-console` — the silhouette is **"the rate queue"**: an alert queue that is the
protagonist, a map that serves it, and a **rate card in place of a count KPI** so that no number on screen
ever appears without the denominator it was divided by (§2).

**State: Researched.** §1 is page-verified, §3 and §4 are probed against live services with literal output,
and §5 builds. Everything a builder needs is in this file: the layout skeleton is written out, the
boundaries are restated as rules, and every probe response is pasted here rather than cited.

**Published brief** — verbatim from [tabaqat.net/solutions/financial-services](https://tabaqat.net/solutions/financial-services),
read 2026-08-13:

> **Fraud / AML Geo-Dashboard** · Status: **Soon**
> "Transaction and incident hotspots, anomaly clusters, card-fraud geography"
> Standard: **AML monitoring practice**

> **§1 corrects the word *hotspot* in that brief, and the correction is the whole product.** The published
> areal maps of financial crime — the regulator's own included — are **count** maps, and a count map of
> anything is a population map with a crime label. The supervisors prescribe **no** hotspot convention for
> AML: nothing read for §1, the FFIEC manual included, sets a cell size, a method or a significance
> threshold. So this app draws no raw-count hotspot anywhere, prints its own method on the artefact, and
> reports **a rate against a stated exposure denominator, with the test that decides it**.

**Language: English only.** The app ships one language. There is no language switcher, no second locale,
no RTL mirroring, and no bilingual field alias, popup label, legend label, KPI caption, chip, export header
or PDF string. Text direction is LTR throughout. This is a product decision, recorded as one in the §2.12
capability sweep rather than left as an omission.

> **Scope — honest, and these are hard constraints, not preferences.** Full statement of each boundary and
> what it forbids: **§2.3**. In summary: an **analytics layer over the bank's own data — never a system of
> record and never the case system**, deployed **on-prem behind the customer's perimeter and SSO**, with
> **no keyed provider and no external call the app cannot make from inside a bank's network**. It works on
> **alerts and aggregates**, never on a browsable ledger of customer activity — the extract is aggregated
> inside the perimeter *before* the app sees it, which settles the record-level question by construction.
> Proximity is **distance, not drive-time**: any ring is a labelled straight-line buffer unless this recipe
> names a self-hosted routing engine, and it names none — in fact it draws **no ring at all** (§2.3.6).
> Freshness is **near-real-time by refresh, not streaming**. **Analytics only** — no per-feature write
> path, so case-disposition write-back is out of scope until the auth/editing release, and a per-analyst
> entitled queue needs fine-grained row-level entitlements the auth release has not shipped: design for a
> **desk**, not a named officer. The template's alerts, dispositions and exposure denominator are
> **synthetic, seeded and labelled on screen**; public data is **never** synthesized.
>
> **Note the substrate asymmetry, because it is load-bearing.** There is no public alert data and there
> never will be — the numerator is the customer's, and so is the denominator. What §1 found instead is a
> small set of **published geographic AML rule layers** covering California: the two HIFCA regions, the
> Southwest Border money-services GTO ZIP list, and the residential-real-estate GTO county list. Those are
> not the numerator; they are the **rule geography** the queue is scoped against, and §4 probes every one
> of them. **Two of the three turned out to be suspended by a court, and the third carries no publication
> date at all** (§2.6, §4.4–§4.6) — which is not a setback but the finding that gives the layer its
> design: rule geography carries a **status**, not just a boundary.

---

## 1. Study — the queue, the denominator, and the geography that is already a rule

*Researched 2026-08-18 against live vendor, regulator and trade pages. Every claim below is page-verified
and cited; where a page could not be retrieved it is marked **not page-verified** rather than asserted. This
section is the study the rest of the file is built on; §3 and §4 are now probed with literal output and
this recipe is **Researched**.*

### §1.0 The one business question

> **Which alert do I work next — and is this cluster a rate against exposure, or just a population map?**

**The decision it drives.** Escalate, close, or open a case on this alert. That decision is made dozens of
times a shift by one analyst at a queue, and the same evidence is re-read at period end by the person who
has to stand behind the monitoring programme.

**The buyer of record.** The head of fraud / AML — accountable for the monitoring programme and for what it
produces. The daily users are the alert analyst (*which one next*) and the investigator (*do these belong to
one network*); the person who signs is the one who must show the programme is risk-based and defensible.
Nothing here is aimed at credit, ESG, disclosure or network-planning functions. **This is not a
regulatory-reporting product and it is not a case system of record.**

### §1.A The market — what actually ships

Financial-crime software is a large, mature market. **Almost none of it renders geography as a surface.**
The page verification below is the whole opening, because it is what makes the app's one number possible.

**(1) The detection and case platforms — no map on the page.**

| Product | What the page actually names | Geography? |
|---|---|---|
| **NICE Actimize — AML** (`niceactimize.com/anti-money-laundering`, read 2026-08-18) | Products **X-Sight**, **Xceed** (integrated FRAML), **AML Essentials**; capabilities Suspicious Activity Monitoring, KYC, sanctions screening, STAR, CTR, Data Intelligence, Actimize Insights Network. | **None.** No map is shown. Geography appears only as jurisdiction naming (Canada, FATF grey list, "Worldwide Offices"). |
| **Unit21 — AML Transaction Monitoring** (`unit21.ai/products/aml-transaction-monitoring`, read 2026-08-18) | Fourteen named capabilities including Real-Time Monitoring, **Device Intelligence**, Consortium, Case Management, **Graph-Based Rules**, Customer Risk Rating, an AI agent for FinCEN 314(a). | **None.** No mention of geography, location, maps or hotspots anywhere on the page. |
| **SAS — Anti-Money Laundering** (`sas.com/en_us/software/anti-money-laundering.html`, read 2026-08-18) | Transaction monitoring, CDD/EDD, watchlist screening, case management, regulatory reporting, entity resolution, **network analytics**, AI/ML detection. | **None claimed.** "Network analytics provides a visual metaphor of hidden relationships" — relationships, not places. |
| **Quantexa — AML** (`quantexa.com/solutions/aml/`, read 2026-08-18) | Data Ingestion, **Entity Resolution**, **Graph Analytics**, Quantexa AI (Q Assist, Agent Gateway); Quantexa Cloud AML aimed at "U.S. mid-size and community banks". | **None.** No map is displayed or claimed. |
| **Hummingbird — AML** (`hummingbird.co/use-cases/aml`, read 2026-08-18) | **Investigation Canvas**, focused investigations, data unification across core systems and third-party sources, Research and Review Agents. | **None on the vendor's own page**, despite third-party write-ups crediting it with "automatic location intelligence." Where the vendor and the summariser disagree, the vendor's page is the citation. |
| **Feedzai — AML Transaction Monitoring** (`feedzai.com/solutions/aml-transaction-monitoring/`, read 2026-08-18) | 20+ out-of-the-box scenarios (rapid movement of funds, threshold avoidance, high-risk merchant monitoring, dormant-account activity), **Feedzai Genome** deep link analytics over banks, accounts, corporations and trusts. | **Coverage, not analysis.** Geography appears as payment-channel support across "US, EMEA, and APAC." |

**(2) The one geographic map that does ship — and it is inside a single case, not across a book.**
Nasdaq Verafin is the exception, and reading its own material settles what the exception is. Its *Visual
Storytelling* brochure (`verafin.com/wp-content/uploads/2023/01/visual-storytelling-product-brochure-verafin-20230124.pdf`,
read 2026-08-18) lists "Link Charts, a Check Image Viewer, **Geographic Maps** and Evidence Cards", and
describes the map verbatim: *"Interactive geographic maps offer a visual representation of the **source and
destination of funds transfers** to expedite domestic and international fraud, money laundering and
sanctions investigations."* Its worked examples are a sanctions hop (*"help you identify an OFAC Sanctioned
Country"*) and a funnel account — *"This geographic map shows the institutions where cash was deposited and
withdrawn, and will also display **the customer's home location**. You can hover over these nodes…"* Its
Fraud Management product page (`verafin.com/solution/fraud-management/`, read 2026-08-18) names nine
capabilities and **no map at all**.

So the incumbent geographic surface is a **node map of one subject's transactions**: origins, destinations,
institutions, home address. There is no aggregation across cases, no cell, no denominator, and no test. That
is a different object from an areal rate, and the distinction is the product.

**(3) Where location genuinely is used, it is an input to a single decision, not a surface.** Two
established devices, and this app must not pretend to have invented either.

- **Compliance-grade device geolocation.** GeoComply's *Ground Truth* platform collects GPS, WiFi and cell
  triangulation from the user's device and runs "more than 200 different checks to ensure that it is not
  being spoofed", flagging patterns such as "a user's location jumping a large distance in a short period of
  time" (`geocomply.com/industries/financial-services/` and `geocomply.com/geocomply-fraud-solutions/`, read
  2026-08-18). That is *is this session where it claims to be* — per transaction, in milliseconds.
- **Common Point of Purchase (CPP) analysis.** The standard card-fraud geographic method infers the
  compromised merchant or terminal from the overlap in the transaction histories of cards known to be
  compromised (`flashpoint.io/blog/common-point-of-purchase-analysis-made-easy-prevent-card-fraud-with-high-risk-merchants-data/`,
  read 2026-08-18). It is a **point inference**, decades old and well served. **This app does not rebuild
  CPP and must not imply it does.**

**(4) Who does draw the areal map — and the regulator draws it twice, because once is misleading.**
This is the pivotal finding of the whole study.

FinCEN's *Mail Theft-Related Check Fraud: Threat Pattern & Trend Information, February to August 2023*, a
Financial Trend Analysis issued under §6206 of the AML Act
(`fincen.gov/system/files/shared/FTA-Check-Fraud-FINAL508.pdf`, read 2026-08-18), covers 15,417 BSA reports
and more than $688 million. Its Appendix A carries **two** maps of the same data — *"Map 1: States by Count
of BSA Report Subjects"* and *"Map 2: BSA Report Subjects per 100,000 Residents by State"* — and prints both
top-five lists side by side, verbatim:

| Count of Subjects per State | BSA Report Subjects per 100,000 Residents |
|---|---|
| New York: 1,702 | Alabama: 13.992 |
| **California: 1,458** | Georgia: 10.838 |
| Florida: 1,423 | Washington, D.C.: 9.572 |
| Georgia: 1,161 | New York: 8.425 |
| Texas: 1,007 | New Jersey: 7.579 |

**The two lists share one state.** California is second in the country by count and **absent from the rate
list entirely**. FinCEN says the quiet part in its own prose: *"While every state has been affected,
populous states with large urban areas have reported more incidents."* The count map is a population map.
The regulator knows it, and publishes the correction beside it.

The commercial side does not. Rippleshot's *Data Breach Heat Map by U.S. County*
(`info.rippleshot.com/fraud-analytics-heat-map`, read 2026-08-18) shades counties by "merchant locations in
the United States that saw at least 5 days of compromised transactions in the last 6 months dating back to
September of 2014, summed up by U.S. county" — **counts, no denominator**, and a decade stale. The same
shape appears in the card-fraud league tables: FICO's *State of Card Skimming in the US: 2025 Year in
Review* (`fico.com/blogs/state-card-skimming-us-2025-year-review`, published 26 March 2026, read
2026-08-18) reports **more than 243,000** compromised debit cards across **more than 3,500** institutions,
that **"70% of all compromises occurred in the top 10 states — up from the 66% we reported for 2024"**
(New York, **California**, Massachusetts, Maryland, Virginia, Pennsylvania, New Jersey, Colorado, Texas,
Illinois), that **"New York surpass[ed] California for the first time ever"**, and — the one genuinely
non-population fact in the set — that **"90% of compromises occurred at non-bank ATMs"**, at "free-standing
terminals in convenience stores, gas stations, and other high-traffic locations." A top-ten list of the ten
largest states is a population map with a fraud label. The 90 % figure is not, because its denominator is a
device class rather than a place.

*(The FTC's Consumer Sentinel Network Data Book publishes state and metro fraud reports per 100,000
population on the same convention. `ftc.gov` returned HTTP 403 to this session — **not page-verified**, and
nothing below rests on it.)*

**(5) The benchmark is not a vendor — and it has already written the method down.**
The internal record measures this app against the bank's own fraud analytics team rather than a product.
That team's method is published, in the AML trade press, and it is the method this app implements. The ACAMS
member perspective *Domestic High-Risk Geographies — An Emerging Challenge for AML Compliance*
(`acams.org/en/opinion/domestic-high-risk-geographies-emerging-challenge-aml-compliance`, dated
**29 February 2012**, read 2026-08-18) prescribes it in one sentence:

> *"A good starting point is to examine your institution's overall SAR filings (select a time frame with an
> adequate population size) and separate them by state, county, zip code and branch. This will identify
> branches with a **disproportionate ratio of SARs to customers**."*

It works a five-branch table to the punchline — *"Branch #4 has 8 percent of the customers, but 15 percent
of the SAR filings"* — and proposes a second test for institutions with too few SARs to divide:

> *"comparing the alert disposition (i.e., 'cleared' or 'escalated') for customers residing in a HIDTA/HIFCA
> with those who do not. For example, if 60 percent of your customers reside in a HIDTA and their alerts
> have the same 'escalation' percentage as the 40 percent non-HIDTA customers, then that is supporting
> evidence that, for your customer base, the HIDTA distinction is not an empirical measure of additional
> BSA/AML risk."*

**That prescription is fourteen years old and no product in §1.A(1) ships it.** It has never been a map, it
has never carried a significance test, and it has never been put beside the queue an analyst actually works.
That is the entire opening for this app, and the benchmark being an in-house team rather than a vendor makes
the bar honest: the app must beat a table the customer can already write, by being *live, spatial and
tested* rather than by being *new*.

### §1.B The rules and obligations that decide it

Six things bind, and they shape the app more than they shape the queue.

1. **Domestic geographic risk is an expected risk category — and a single indicator never settles it.**
   The FFIEC BSA/AML Examination Manual's *BSA/AML Risk Assessment* section
   (`bsaaml.ffiec.gov/manual/BSAAMLRiskAssessment/01`, read 2026-08-18) requires the assessment to "address
   the varying degrees of risk associated with its products, services, customers, and **geographic
   locations**", and that the analysis step "may involve evaluating transaction data pertaining to the
   bank's activities relative to products, services, customers, and geographic locations." It then bounds it
   twice, verbatim: *"Any single indicator does not necessarily determine the existence of lower or higher
   risk"*, and *"Examiners should not take any single indicator as determinative of the existence of a
   lower- or higher-risk profile for the bank."* **Design consequence: geography is a lens the app is
   expected to apply, and is forbidden from treating as a verdict. A cell is never "high risk" — it has a
   rate, a denominator and a test.**

2. **The monitoring system must be risk-based to those geographies, and it has a published spine.** The
   manual's *Suspicious Activity Reporting* section
   (`bsaaml.ffiec.gov/manual/AssessingComplianceWithBSARegulatoryRequirements/04`, read 2026-08-18) states:
   *"The sophistication of monitoring systems should be dictated by the bank's risk profile, with particular
   emphasis on the composition of higher-risk products, services, customers, entities, and **geographies**."*
   It names five interdependent components — *identification or alert of unusual activity · managing alerts ·
   SAR decision making · SAR completion and filing · monitoring and SAR filing on continuing activity* — and
   warns that *"Breakdowns in any one or more of these components may adversely affect SAR reporting and BSA
   compliance."* **Design consequence: that five-step chain is the app's state model. An alert's position in
   it is what the queue sorts on, and the conversion between steps is what §1.C's second number measures.**

3. **The published domestic geographies are real — and in California they cover nearly everyone.** FinCEN's
   HIFCA Regional Map (`fincen.gov/hifca-regional-map`, read 2026-08-18) designates seven regions by county
   list, and **two of the seven are California**: *California Northern District* (Monterey, Humboldt,
   Mendocino, Lake, Sonoma, Napa, Marin, Contra Costa, San Francisco, San Mateo, Alameda, Santa Cruz, San
   Benito, Del Norte) and *California Southern District* (Los Angeles, Orange, Riverside, San Bernardino,
   San Luis Obispo, Santa Barbara, Ventura). The ACAMS study in §1.A(5) supplies the arithmetic that makes
   this a trap rather than a feature: *"90 percent of [California] residents are in a HIDTA, 66 percent are
   in a HIFCA"*; nationally *"almost two thirds of the U.S. population… resides in either a HIFCA, HIDTA, or
   both"* (65.15 % on its own table); and *"for the last ten years, 21 percent of all SARs are from
   California, yet only 12 percent of the United States population lives there."* Its verdict is the design
   rule: ***"If everybody is 'high-risk,' then the distinction loses any value."*** **Design consequence: an
   app that shades HIFCA counties red has shaded California. The published designations may be drawn as
   named, dated context boundaries; they may never drive a score.**

4. **Some geographic AML obligations are literally a list of ZIP codes, and two are live in California.**
   These are the geographies the app *can* draw honestly, because they are published, dated and expiring.
   - The **Southwest Border MSB Geographic Targeting Order**. FinCEN's FAQ
     (`fincen.gov/system/files/shared/SWB-MSB-GTO-Order-FINAL508.pdf`, issued 24 March 2025, updated
     16 April 2025, read 2026-08-18) defines a GTO as an order under 31 U.S.C. 5326 / 31 CFR 1010.370 that
     "imposes additional recordkeeping or reporting requirements on domestic financial institutions or other
     businesses **in a specific geographic area**", capped at 180 days and renewable. The 2025 order named
     30 ZIP codes, of which the California ones are **Imperial County: 92231, 92249, 92281, 92283** and
     **San Diego County: 91910, 92101, 92113, 92117, 92126, 92154, 92173**, and lowered the CTR threshold to
     transactions "of more than $200 but not more than $10,000." A renewed and expanded order effective
     **7 March 2026 to 2 September 2026** raises the threshold to $1,000–$10,000 and extends the footprint
     into Arizona and New Mexico (Federal Register 2026-04641, reported at
     `moneylaunderingnews.com/2026/03/fincen-issues-expanded-southwest-border-geographic-targeting-order/`,
     read 2026-08-18 — **the 2026 order text itself was not page-verified; federalregister.gov redirected
     this session and fincen.gov timed out**, so §3/§4 must retrieve the current order before any ZIP list
     is drawn).
   - The **Residential Real Estate GTOs**. FinCEN's FAQ (`fincen.gov/system/files/2025-10/RRE-GTO-FAQs.pdf`,
     issued 9 October 2025, read 2026-08-18) renews them effective **10 October 2025** across a county list
     whose first entry is *"The California counties of Los Angeles, Santa Clara, San Diego, San Francisco,
     and San Mateo."*

   **Design consequence: the app carries a small, honest layer of *rule geography* — the boundaries a
   supervisor drew, each with its citation, its effective window and its expiry — and scopes the queue by
   it. That is a legitimate geographic statement. A cluster the app derives itself is not one of these, and
   the two must never share a symbology.**

5. **The defensibility of the monitoring programme is a model obligation, not a map obligation.** New York's
   3 NYCRR Part 504 — *Banking Division Transaction Monitoring and Filtering Program Requirements and
   Certifications*, effective 1 January 2017 — requires a risk-based transaction monitoring programme and an
   annual board or senior-officer certification by 15 April, with supporting records retained five years
   (`law.cornell.edu/regulations/new-york/title-3/chapter-III/subchapter-C/part-504` — **cited from search
   results; the regulation text was not page-verified this session**). There is **no California
   equivalent**; the federal hook is model risk management (SR 11-7 / OCC 2011-12, with the OCC's 2021 Model
   Risk Management Handbook and the 2021 interagency statement on model risk management for BSA/AML
   systems), under which monitoring scenarios and thresholds are models requiring above-the-line and
   below-the-line threshold testing — **also not page-verified this session; treat as directional until
   §4**. **Design consequence: the app is *evidence for* that argument, never the argument itself. Its
   exports must be reproducible — method, denominator, cell size, test, α, vintage — because the reader is a
   validator.**

6. **The fair-treatment constraint the scaffold demanded — and it hardened in 2025.** Executive Order 14331,
   *Guaranteeing Fair Banking for All Americans*
   (`whitehouse.gov/presidential-actions/2025/08/guaranteeing-fair-banking-for-all-americans/`,
   **7 August 2025**, read 2026-08-18) defines politicized or unlawful debanking as an act "to directly or
   indirectly adversely restrict access to, or adversely modify the conditions of, accounts, loans, or other
   banking products or financial services of any customer or potential customer" on prohibited grounds; it
   directs regulators to eliminate "reputation risk or equivalent concepts" from guidance within 180 days,
   permitting reputation to be considered "solely to the extent necessary to reach a reasonable and
   apolitical risk-based assessment"; and it cites the **Equal Credit Opportunity Act** (15 U.S.C. 1691 et
   seq.), **Section 5 of the FTC Act** (15 U.S.C. 45) and **CFPA §1031** (12 U.S.C. 5531), directing
   regulators to identify institutions violating them and pursue enforcement.

   The precedent sits in this app's own market. In **January 2023** the Department of Justice reached a
   **$31 million** settlement with Los Angeles-based **City National Bank** over lending in majority-Black
   and Hispanic neighbourhoods of **Los Angeles County** — the largest redlining settlement in the
   department's history
   (`justice.gov/usao-cdca/pr/justice-department-secures-over-31-million-city-national-bank-address-lending`,
   read 2026-08-18). Treasury's 2023 De-risking Strategy under AMLA §6215 is the third leg
   (`home.treasury.gov/system/files/136/Treasury_AMLA_23_508.pdf` — **timed out this session, not
   page-verified**).

   **Design consequence, and it is the hardest constraint in the file: a geographic alerting device that
   ends in different treatment for the people inside a polygon is a live enforcement exposure in this exact
   county. The app therefore reports rates against a stated denominator with a stated test, never raw counts
   presented as risk; it orders a work queue and nothing else; it produces no customer risk score, no
   screening list, no decline, and no exportable "high-risk area" artefact that could be pasted into an
   onboarding policy. If the extract contract cannot supply an exposure denominator, the map degrades to a
   locator for the selected case and the app says so on screen.**

### §1.C The number that would be NEW

Two numbers, and it is the pair that is new — neither half alone.

> **The alert rate against exposure for a cell, with its significance stated — set beside that same cell's
> escalation rate.** *"3.4 alerts per 1,000 transactions, significant at this cell (Gi\*); 4 % of them
> escalate, against 11 % book-wide."*

The first half is the honest version of what everyone draws: alerts per 1,000 transactions (or accounts, or
terminal-months — whatever the extract contract actually supplies), tested rather than shaded. The second
half is the one nobody has, and it is what turns a picture into a decision:

| | **escalation rate at or above the book** | **escalation rate well below the book** |
|---|---|---|
| **alert rate high** | a real concentration — work the queue here | a **tuning artefact**: the rules are noisy in this geography, not the geography risky |
| **alert rate low** | **under-monitored**: the rules are quiet where the outcomes are not | quiet, and evidenced as quiet |

Why it is genuinely new, on the evidence above:

- **The platforms compute no areal aggregate at all** (§1.A(1)). The single incumbent map is a per-case node
  map with no cell and no denominator (§1.A(2)).
- **The published areal maps use the wrong denominator, for a good reason.** FinCEN normalises by
  *residents* because it has no exposure figure across the industry (§1.A(4)). A bank has one — its own
  transaction, account and terminal counts — and normalising by it is the only version of this map that
  describes the bank's own book rather than the census.
- **The commercial versions do not normalise at all** — county counts of compromised merchants, top-ten
  state league tables (§1.A(4)).
- **The correct method exists only as prose.** The SAR-to-customer ratio per branch and the escalation-rate
  comparison were prescribed in 2012 as a table and a thought experiment (§1.A(5)). Nobody put them on a
  map, gave them a significance test, or wired them to the queue.
- **The supervisors prescribe no convention for it.** Nothing read for this study — the FFIEC manual
  included — sets a hotspot method, a cell size or a significance threshold for AML. **That is a finding,
  not a gap to fill later:** the app cannot claim conformity to a convention that does not exist, so it must
  print its own method on the artefact — denominator, period, cell, test, α, vintage — and let a validator
  reproduce it.

**And the companion, shown explicitly as *not* a finding:** the cells where the count is high and the rate
is not. On this study's own evidence that set includes California itself. An app whose first screen can say
*"this cluster is the population, not the risk"* is making the argument the regulator makes in Appendix A of
its own trend report, and the incumbents do not make at all.

### §1.D The honest scope

- **Alerts and aggregates, never a browsable ledger.** The substrate is a transaction-and-incident extract
  **aggregated inside the perimeter before the app sees it**. That is a sourcing instruction, not a caveat:
  it settles the record-level question by construction. No screen in this app browses customer activity.
- **No raw-count hotspot is drawable anywhere in the UI.** Every cluster states its denominator, its period
  and its test, or it does not render.
- **The location basis is a field, and it appears in every popup.** A card transaction has at least five
  candidate locations — acquiring terminal, merchant registered address, cardholder address of record,
  device geolocation, and the branch the account is coded to — and they disagree. Verafin's own map treats
  two of them as distinct nodes on the same picture, plotting the institutions where cash moved *and* "the
  customer's home location" separately (§1.A(2)). Which basis a row used changes what the map means; the app
  records it per row and prints it, and never mixes bases inside one cell.
- **A single denominator, from a single generator.** A rate whose numerator and denominator come from
  different sources is not a rate. In the template both are synthetic, seeded from one recorded RNG seed,
  and labelled on screen with a persistent notice.
- **Freshness is refresh, not streaming.** A timer-driven re-query with a visible as-of stamp. No
  transaction-stream design and no claim of one.
- **Analytics only.** Case-disposition write-back is out of scope until the auth/editing release; a
  per-analyst entitled queue needs fine-grained row-level entitlements that the auth release has not
  shipped, so design for a **desk**, not a named officer. Perimeter and SSO give team-level access today.
- **On-prem, behind the customer's perimeter and SSO, with no external call the app could not make from
  inside a bank's network.** This is not deployment trivia — it is the commercial thesis. Every platform in
  §1.A(1) is marketed cloud-first or SaaS; that is precisely what makes an on-prem analytic surface for the
  most sensitive data in the bank winnable. The design introduces **no keyed provider and no external
  dependency**, and a source that must be queried live from the customer's network disqualifies itself.
- **The app orders a queue.** It does not risk-rate a customer, does not screen, does not decline, does not
  emit a reusable "high-risk area" list, and is not a system of record. §1.B(6) is why.
- **It does not reinvent CPP or device geolocation** (§1.A(3)). Those are solved, and saying so is part of
  being credible in the room.
- **No Arabic or RTL surface.** Nothing in this study surfaced an audience for this app that needs one; the
  research covered US federal and California obligations and a US-and-European vendor market. Recorded here
  as an out-of-scope finding, not designed for.

### §1.E What this study overturns in the scaffold

1. **"There is no designated public source for this app" is too strong.** There is no public *alert* data —
   that stands. But there are **four published, dated, drawable geographic AML reference layers covering
   California**: the two HIFCA county sets, the Southwest Border MSB GTO ZIP list, and the Residential Real
   Estate GTO county list (§1.B(3), §1.B(4)). They are not the numerator; they are the **rule geography** the
   queue is scoped against, and they are §3/§4 material with real probes owed. The internal allocation
   record's "nothing public" line for this app should be read as "nothing public *for the alerts*".
2. **"Establish the convention the target market's supervisors accept" has an answer, and it is *there is
   none*.** No supervisor read for this study prescribes a hotspot convention for AML. The design
   consequence is a requirement, not a hole: print the method on the artefact (§1.C).
3. **The extract contract gains a fifth item.** Grain · period · location basis · exposure denominator were
   already named. Add **disposition** — the alert's position in the FFIEC five-component chain, and whether
   it escalated — because without it §1.C's second number is not buildable and the app degrades to a
   prettier version of the count map it exists to refuse. Get all five in writing before §2 is designed.
4. **The scaffold's template line was wrong, and §2 is now drawn on the right one.** The scaffold declared
   `open-design` with a provisional silhouette called "the alert queue"; the template this app actually
   needs is the **`triage-console`** — the table-protagonist console the branch-and-ATM operations suite
   reserved for it (§1.1). §2 is written on that skeleton, inlined in full at §2.1.
5. **The sovereignty thesis is confirmed and sharpened.** It is not "the data is sensitive" in the abstract:
   it is that every product in §1.A(1) is sold as cloud or SaaS, so the on-prem constraint that normally
   costs a vendor the deal is the reason this one can be had at all.

### §1.F The market mismatch, said out loud

**The California build is where the data is verifiable, not where the buyer is.** The named US prospects in
the internal record are Maryland-based and the internal targeting is Saudi-first; neither is California.
California earns the build on evidence rather than on preference:

- it is the only state carrying **two of the seven HIFCA regions** (§1.B(3));
- it carries **live, ZIP-code-level and county-level FinCEN GTO geography right now** (§1.B(4));
- it is where the **largest DOJ redlining settlement** was reached, in the county the app would demo over,
  which makes the fair-treatment constraint concrete rather than theoretical (§1.B(6));
- and it is the state the card-fraud league tables have led or nearly led for a decade (§1.A(4)) — which is
  also, conveniently, the cleanest illustration of the trap the app is built to refuse.

**Maryland is a real variant, not a fallback**, and the same layer roles resolve there: no HIFCA, but
Residential Real Estate GTO counties (Anne Arundel, Howard, Montgomery, Prince George's), a place in FICO's
2025 top-ten skimming states, and a top-five per-100,000 placing in FinCEN's branch-location table. A
variants table naming the equivalent source per layer belongs in §3 — the California demo must never be
presented as a Maryland or a Saudi deployment.

**Saudi/GCC is out of scope for this run.** No verified SAMA-equivalent of HIFCA, of the GTO mechanism, or
of a published national fraud-trend series with a denominator was found, and none was sought. If the value
of this app to the primary target market depends on those, that is a §7 finding for a later pass — not a
parallel source set invented here.

### 1.1 Sibling collisions — what this app may not build

*This app ships alone. The devices named below belong to other applications in the same commercial family,
and a reader of this recipe will never see those files. The prohibitions are therefore stated as rules, not
as cross-references.*

**The reservation this app inherits.** The branch-and-ATM operations suite in this family deliberately gave
up the **table-protagonist single page** so that this app could have it. That gift is conditional and
symmetric: **this app is the triage console, and it must not become an operations suite.** Concretely, it
may not build a **full-width KPI command board** of big-numeral operational metrics, and it may not build an
**SLA countdown chip** or any clock that counts down against a service contract. Alerts age; they do not
breach an SLA on this screen. Availability, uptime, engineer dispatch, device health and a dispatch window
belong to that other product and appear nowhere here.

**The cost card is not this app's.** A separate application in the family owns **cost per delivered unit**
and the **proposed-versus-committed cost comparison** for cash logistics, driven by a dominant bottom time
bar. This app never prices a case, never shows a cost-per-alert card, never compares a proposed workload
against a committed one, and its time strip brushes a monitoring window rather than playing a calendar. Its
economics question, if it has one, is answered by the escalation-rate cross in §1.C — an effectiveness
statement, not a money statement.

**The brushable chart rail and the removable chip row are not this app's.** A portfolio-exposure application
in the family owns the *rail of brushable charts beside a hero map, with filters stacking into a visible
chip row carrying per-chip `×` and Clear all*. This app filters from the **queue, the map, the time strip
and the legend** — never from a chart rail, and never with a chip-row cross-filter as its navigation.

**Rank numerals and utilisation bars are not this app's.** A concentration-and-limits application owns *the
rank order as the product*: `#1 ████`, `#2 ███`, with breaches pinned to the top. This app's queue is
ordered by triage priority and may be re-sorted by the analyst; it must not present itself as a **league
table**, must not number its rows as ranks, and must not draw utilisation bars against a limit. It has no
appetite limit to breach.

**The switchable definition card is not this app's.** A financial-inclusion application owns the device
where *the standard itself is contested and switchable*, with two readings shown side by side and each
number naming the definition that produced it. This app's denominator is **agreed once, in the extract
contract, and printed** — a stated fact on the rate card, not a control the user toggles to change the
answer. A denominator selector would turn a monitoring artefact into an argument about definitions, which is
the other product's job and would be indefensible to a model validator here.

**The reachable-population ring is not this app's.** Two other applications in the family compute a
population inside a distance band — one keyed to an outage, one keyed to a coverage standard. This app draws
**no population ring at all**. Its denominator is exposure — transactions, accounts, terminals — never
residents; that distinction is the whole of §1.C, and a population ring on this screen would restate the
trap the app exists to refuse.

**The return-period stepper and the A|B pathway comparison are not this app's.** A hazard-severity
application owns the *stepped return-period control as a primary header control with a band-change counter*,
and a scenario application owns the *two synced panes with a divergence readout and a swipe divider*.
Neither belongs here: this app's axis is **time elapsed within a monitoring window**, driven by a time strip
that brushes the queue. It carries no severity ladder and no comparison surface.

**The accumulating tray and the completeness rack are not this app's.** A board-pack application owns the
*tray that accumulates figures against claims and survives navigation*; a regulatory-reporting application
owns the *pinned narrative spine and sticky rack counting requirements evidenced against requirements
outstanding*. This app exports a **case pack for one alert or one investigation footprint** — assembled at
the moment of export, not accumulated across a session — and it counts nothing against a framework.

**The one-address sheet and the per-peril inset grid are not this app's.** A property-report application
owns *drop-the-pin, every synced inset pane recomputes, one address, one sheet, a distance to the nearest
differing boundary*. This app has no address search and issues no verdict about a location. It scopes a
queue by a sketched investigation footprint; the footprint is a filter, not a subject.

**And the shape this app does own, stated positively so the boundary is legible from inside:** a
**table-protagonist triage console** — the alert queue is the protagonist and the map serves it — with
`rowSelect ⇄ featureSelect` working in both directions or not at all, `sketchComplete → selectByGeometry` to
scope the queue to an investigation footprint, and a **rate card in place of a count KPI**, stating its
denominator on the same card. No other application in this family may take that shape.

---

## 2. UI design spec

**Template: `triage-console`.** The silhouette is **"the rate queue"**: the alert queue is the protagonist,
the map is its evidence, and the KPI slot that would normally hold a count holds a **rate card** instead —
a numerator, its denominator and the test that decides them, rendered as one indivisible object.

Everything a builder needs is written out below. **Nothing in this recipe requires looking a template up.**

### 2.1 The `triage-console` skeleton, inlined

The template, stated in full so it can be built from this file alone:

> **`triage-console`** — a **map occupying roughly the upper 55 %** beside a **detail pane** (attributes ·
> why this record exists · its near neighbours in time or space), with a **big table below** carrying
> status and type quick filters, saved views and export. Wiring: **`rowSelect` ⇄ `featureSelect`,
> bidirectional**, selection driving the detail pane; `updateRecord` for status write-back **only against
> a writable authenticated ESRI backend**, with read-only triage working everywhere. Widgets: `map` ·
> `table` · `feature-info` · `data-actions` · `filter` · `query`. **The table is the protagonist; the map
> serves it.**

Applied here, at desktop width. `xx` marks a value the generated extract produces at build time (§5.3),
never a number asserted in this recipe; the figures that *are* printed are measured in §4:

```
┌ HEADER  Fraud / AML Geo-Dashboard — California reference implementation                              ┐
│  WINDOW  [ 24 h ] [ 7 d ] [•30 d ]        LOCATION BASIS (one in force, they are NOT comparable):     │
│                                           [•branch of account] [acquiring terminal] [merchant addr.]  │
│  as of 2026-08-18 14:20 · re-reads the extract every 5 min      [Export case pack]  [theme]           │
├ NOTICE BAR (persistent — never the status line) ───────────────────────────────────────────────────────┤
│ Alerts, dispositions and the exposure denominator: GENERATED, seed 20260818 — not any institution's.   │
│ Cells: US Census 2020 ZIP Code Tabulation Areas, January 1 2020 vintage (measured). Analytics only —   │
│ not a system of record, not the case system, and not a customer risk score.                            │
├──────────────────────────────────────────────────────────┬─────────────────────────────────────────────┤
│  MAP  (upper 55 %, hero)                                  │  WHY IT FIRED  (feature-info, 380 px)       │
│                                                           │                                             │
│   1,802 ZCTA cells, choropleth by TEST VERDICT — never    │  A-1043 · card-not-present velocity         │
│   by count, never by rate magnitude alone                 │  rule  CNP-07  "≥ 4 CNP authorisations on   │
│     ■ above the book   ■ at the book   ■ below the book   │        one PAN inside 10 minutes across     │
│     ■ no exposure recorded (fill) / too little to test    │        ≥ 2 acquirers"                       │
│       (outline)                                           │  opened      2026-08-18 14:02               │
│                                                           │  disposition alerted -> in review           │
│   ┌ RATE CARD (floating, the KPI slot) ────────────────┐  │  location basis  branch of account          │
│   │ CELL 92113 · branch of account · 30 d              │  │  cell        92113 (San Diego)              │
│   │   3.4 alerts per 1,000 transactions                │  │  ─────────────────────────────────────────  │
│   │   = 47 alerts ÷ 13,824 transactions                │  │  RULE GEOGRAPHY AT THIS CELL                │
│   │   book-wide 1.9 per 1,000                          │  │   HIFCA California Southern District        │
│   │   ABOVE THE BOOK  · exceedance q = 0.004 (BH)      │  │     designated · no publication date        │
│   │   neighbourhood Gi* z = +2.71                      │  │   SWB MSB GTO ZIP 92113                     │
│   │   ─────────────────────────────────────────────    │  │     91 FR 11456 · 2026-03-07 -> 2026-09-02  │
│   │   escalation 4 %  against 11 % book-wide           │  │     SUSPENDED — enjoined as to this county  │
│   │   -> tuning artefact, not a concentration          │  │  ─────────────────────────────────────────  │
│   │   method: one-sided binomial exceedance vs the     │  │  NEAR IN TIME (same cell, +/- 6 h)   xx      │
│   │   book rate, BH q<0.05 over 1,802 cells            │  │   A-1039  14:11  card  in review            │
│   └────────────────────────────────────────────────────┘  │   A-1031  13:48  card  closed - no SAR      │
│   ┌ standard map controls · drawers resize 260–520 px ──────┐                                           │
│   └──────────────────────────────────────────────────────┘  │  [ Open in case system ] (only if a       │
│   LEGEND bottom-left, counts keep n of 1,802                 │    case-system URL template is           │
│   coordinate · zoom · CRS bottom-right                       │    configured; absent otherwise)         │
├──────────────────────────────────────────────────────────┴─────────────────────────────────────────────┤
│  THE QUEUE  (the protagonist — alert-queue, §2.11)                        showing xx of xx in window   │
│  [ sketch an investigation footprint ]  type ▾  disposition ▾  verdict ▾   |  window 2026-07-19 → 08-18 │
│  sev  alert    type       opened        cell    basis   cell rate    verdict        disposition   age   │
│  ▲    A-1043  card CNP    08-18 14:02   92113   branch  3.4 /1,000   above          in review    18 m   │
│  ▲    A-1042  cash strc   08-18 13:57   90011   branch  0.8 /1,000   at the book    alerted      23 m   │
│  ●    A-1041  wire        08-18 13:40   94104   branch     —         too little     alerted      40 m   │
│  ●    A-1038  card CNP    08-18 12:55   93591   branch     —         no exposure    closed        1 h   │
│  … scrolls · no silent cap · every count keeps its denominator                                          │
└ STATUS LINE  transient progress only ───────────────────────────────────────────────────────────────────┘
```

**Phone / `responsive.small`.** The splitter collapses to a column in this order: header → notice bar →
rate card → map at 45 vh → the queue → the detail pane. The detail panel's `dock` becomes `bottom`.
Nothing is hidden and no column is dropped; the queue scrolls horizontally inside its own container so the
page body never does.

**Why the map is above and the queue below, rather than the map beside a rail.** The template says it, and
this app has a second reason: a rail-beside-a-map reads as a *viewer*, and the one thing an analyst must
see on arrival is **how many alerts are waiting and in what order**. The queue therefore gets the full
width of the screen, and the map gets the width it needs to show a cell and its neighbours — not more.

### 2.2 The signature loop

> **Click a row and the map flies to that alert, holds its cell, and the rate card recomputes for that
> cell; click a cell on the map and the queue filters to it and scrolls the first of its alerts into view.
> Bidirectional, or it does not ship.**

`queue` `rowSelect` → `zoomTo` + `flash` on the `alerts` layer → the map flies to the alert point, opens
its `popupInfo`, draws the selection ring on its **cell**, and the rate card fills with that cell's
reading. The return leg is the half most apps in this shape skip: a click on the map emits `featureSelect`
tagged with the map widget's own id, the connection re-emits it canonically, and the queue **scopes itself
to that cell and scrolls the first matching row into view**. A second click on the same row or the same
cell releases: selection cleared, ring dropped, popup closed, the queue restored to the whole window.

Both halves need work the current core does not give away, and both are built rather than faked — the map
is a bus *sink* only, and the shipped `table` neither honours an inbound selection nor scroll-highlights.
§2.10 G1 and G2 record exactly what is missing and how it is bridged; §2.11 specifies the one app-local
widget this design adds.

**The second gesture — sketch an investigation footprint.** Draw a polygon on the map and the queue scopes
to the alerts inside it, across cells, with the count and its denominator printed (`31 of 1,412`). This is
the investigator's gesture rather than the triager's: a footprint is not a cell, it is *"these premises,
this block, this corridor"*, and the rate card **greys out** while a footprint is in force, because a
free-hand polygon has no published exposure denominator and therefore no rate. **The app refuses to
compute a rate for a shape the user drew.** That refusal is deliberate and is stated on screen.

Both ends of that gesture are missing from the shipped core (§2.10 G3) and are bridged in the app.

Secondary loops, all live on first render:

- **The window** — three buttons (24 h · 7 d · 30 d) plus a custom range. Changing it re-derives every
  rate, every test and every count, and the as-of line in the header moves with it.
- **The location basis** — three buttons, one always in force. Changing it does **not** filter; it swaps
  the population. §2.5 explains why that distinction is the whole integrity of the app.
- **The legend filters the map by verdict** — click hides, shift-click isolates, `Esc` clears, and every
  row keeps `n of 1,802`.
- **The quick filters** (type · disposition · verdict) produce a compound `WHERE` the queue and the map
  both follow, and write a URL parameter so a reading deep-links.
- **Freshness** — a five-minute timer re-reads the extract and moves the as-of stamp. It is a re-read, and
  the header says *"re-reads the extract every 5 min"*, never *"live"*.

**There is no time strip that brushes a histogram, and that is a decision.** The window is a set of
buttons plus a date range, because a rail of brushable charts beside a hero map is another product's
silhouette (§2.3.8) and because the queue — not a chart — is what this app is for.

### 2.3 What this app may not do — the boundaries, in this recipe's own words

Ten rules. The first six are the category's; the last four are this app's own, and they are the ones that
would be easiest to break by accident.

**2.3.1 An analytics layer, never a system of record — and never the case system.** Nothing the app
computes is authoritative. It orders a queue and evidences a cell; the case record, the SAR and the
disposition of record live in the bank's case platform. The app coexists with that platform and with any
Esri the bank runs. **No screen may present an app output as a finding, a determination or a filing.**

**2.3.2 On-prem behind the perimeter and SSO — so no keyed provider and no external call.** Every public
object the app needs is pulled **at build time** into the app folder (§5.2); the running app calls nothing
but its own host and the basemap tiles. A source that can only be answered by a live call out of the
network **disqualifies itself**, and two did (§3.5). This is not deployment trivia: every incumbent
platform in §1.A(1) is sold cloud-first, and the on-prem constraint is the reason this app can be sold at
all.

**2.3.3 Distance, not drive-time — and in fact no ring at all.** The category permits a proximity ring
only as a **labelled straight-line buffer** unless the recipe names a self-hosted routing engine inside
the perimeter. This recipe names none, and goes further: **the app draws no proximity ring anywhere**.
Its geography is the published cell and the published rule boundary, not a radius. Distances that do
appear — the *near in time* list is ordered by time, not distance — are never presented as travel.

**2.3.4 Near-real-time by refresh, not streaming.** A five-minute timer re-reads the extract and stamps
the reading. There is no transaction-stream design, no websocket, no `StreamDataSource`, and no wording
anywhere that implies one.

**2.3.5 Analytics only until the auth/editing release — so no write path, and a desk rather than an
officer.** Case-disposition write-back needs a **writable, authenticated ESRI backend**; none is named, so
the app is read-only end to end and the disposition column is what the extract says it is. A per-analyst
entitled queue needs fine-grained row-level entitlements the auth release has not shipped, so the app is
designed for a **desk**: perimeter and SSO give team-level access today. If a writable backend is later
named, write-back arrives as `updateRecord` behind `assertEsriBackend` and degrades to a local toast when
the backend is a Strata Serve datasource, which is read-only.

**2.3.6 The template ships synthetic data, seeded and labelled on screen.** The alerts, the dispositions
and the exposure denominator are generated from one recorded seed (§3.3) and carry a persistent notice —
**in the notice bar, never in the status line**, because load progress overwrites the status line and the
caveat then reaches nobody. Public data is **never** synthesized: a lane with no source renders **empty
with its citation**, and one lane in this app does exactly that (§2.5).

**2.3.7 No raw-count hotspot is drawable anywhere in the UI.** Not as a heat layer, not as graduated
symbols on a count, not as a "top ten cells" list, not in an export. Every cluster states its denominator,
its period and its test, or it does not render. This is the rule the whole product exists to enforce, and
the platform's own shipped `hotspot` operation **violates it** — it computes a Getis-Ord z-score over raw
point counts in a hex grid — so this app does not call it (§2.10 G5, §5.4).

**2.3.8 The devices that belong to other products in this family, restated as prohibitions.** A reader of
this recipe will never see those files, so these are rules, not cross-references.

- **No ops KPI command board and no SLA countdown chip.** A branch-and-ATM operations suite in this family
  owns the full-width strip of big-numeral operational metrics and the clock that counts down against a
  service contract, and it deliberately gave up the table-protagonist single page so this app could have
  it. That gift is conditional and symmetric. Alerts **age**; they do not breach an SLA on this screen.
  Availability, uptime, device health, engineer dispatch and a dispatch window appear nowhere here.
- **No cost card.** A cash-logistics application owns *cost per delivered unit* and the
  *proposed-versus-committed* comparison. This app never prices a case and never compares a proposed
  workload against a committed one. Its economics question is answered by the escalation cross in §2.4 —
  an effectiveness statement, not a money statement.
- **No brushable chart rail and no removable chip row as navigation.** A portfolio-exposure application
  owns *a rail of brushable charts beside a hero map, with filters stacking into a visible chip row
  carrying per-chip `×` and Clear all*. This app filters from the **queue, the map, the legend and the
  window** — never from a chart rail.
- **No rank numerals and no utilisation bars.** A concentration-and-limits application owns *the rank
  order as the product*. This app's queue is ordered by triage priority and may be re-sorted by the
  analyst; it must not present itself as a league table, must not number its rows as ranks, and must not
  draw a bar against a limit. It has no appetite limit to breach.
- **No switchable-definition card.** A financial-inclusion application owns the device where *the standard
  itself is contested and switchable*, with two readings side by side. This app's denominator is **agreed
  once, in the extract contract, and printed** — a stated fact on the rate card, not a control the reader
  toggles to change the answer. The **location basis** selector is not that device and must not become it:
  it swaps the *population being measured*, not the *definition of the measure*, and §2.5 says so on
  screen. A denominator selector here would be indefensible to a model validator.
- **No reachable-population ring.** Two other applications in this family compute a population inside a
  distance band. This app's denominator is **exposure** — transactions, accounts, terminals — **never
  residents**. A population ring on this screen would restate the exact trap the app exists to refuse.
- **No return-period stepper and no A|B pathway comparison.** A hazard-severity application owns the
  stepped severity control with a band-change counter; a scenario application owns the two synced panes
  with a divergence readout and a swipe divider. This app's axis is **elapsed time inside a monitoring
  window**. It carries no severity ladder and no comparison surface.
- **No accumulating tray and no completeness rack.** A board-pack application owns the tray that
  accumulates figures against claims; a regulatory-reporting application owns the pinned narrative spine
  and the rack counting requirements evidenced. This app exports a **case pack for one alert or one
  footprint**, assembled at the moment of export, and counts nothing against a framework.
- **No one-address sheet and no per-peril inset grid.** A property-report application owns *drop the pin,
  every synced inset recomputes, one address, one sheet*. This app has **no address search** and issues no
  verdict about a location. Its footprint is a filter, not a subject.

**2.3.9 The app orders a queue — it does not rate a customer.** No customer risk score, no screening list,
no decline, no "high-risk area" artefact that could be lifted into an onboarding policy, and no export
whose rows are people. §1.B(6) is why, and the precedent sits in the county this app demos over. The unit
of every export is an **alert** or a **cell**, never a person and never a postcode presented as a verdict.

**2.3.10 It does not reinvent common-point-of-purchase analysis or device geolocation.** Both are solved,
decades-old, and well served by others; saying so is part of being credible in the room. This app infers
no compromised merchant and validates no session's location.

### 2.4 The number that is new — and the method printed on the artefact

Two numbers, and it is the **pair** that is new; neither half alone.

> **The alert rate against exposure for a cell, with its significance stated — set beside that same cell's
> escalation rate.** *"3.4 alerts per 1,000 transactions, above the book at q = 0.004; 4 % of them
> escalate, against 11 % book-wide."*

The cross the pair produces is the reading an analyst actually acts on:

| | **escalation at or above the book** | **escalation well below the book** |
|---|---|---|
| **alert rate above the book** | a real concentration — **work the queue here** | a **tuning artefact**: the rules are noisy in this geography, not the geography risky |
| **alert rate at or below the book** | **under-monitored**: the rules are quiet where the outcomes are not | quiet, and **evidenced** as quiet |

**The method, and it is printed on screen and in every export.** No supervisor prescribes a hotspot
convention for AML (§1.C), so the app cannot claim conformity to one. It therefore states its own, in
full, where a model validator can reproduce it:

1. **The population.** All alerts opened inside the window, on the location basis in force, whose cell is
   resolved. Alerts whose cell cannot be resolved are **carried and counted separately** — never dropped
   and never assigned to a neighbour.
2. **The cell.** A 2020 Census ZIP Code Tabulation Area (§2.5). 1,802 of them in California.
3. **The exposure denominator.** Transactions attributed to that cell on the same basis, in the same
   window, **from the same extract and the same generator as the numerator**. A rate whose numerator and
   denominator come from different sources is not a rate.
4. **The book rate.** `p = Σ alerts ÷ Σ exposure` across all resolved cells, on that basis, in that
   window. Printed beside every cell rate.
5. **The test — one-sided binomial exceedance.** Under the null that cell *i* fires at the book rate,
   `aᵢ ~ Binomial(eᵢ, p)`. Above-the-book: `P(X ≥ aᵢ)`. Below-the-book: `P(X ≤ aᵢ)`. **Two families,
   tested separately.**
6. **The multiplicity correction.** Benjamini–Hochberg at **q < 0.05**, applied **within each family** over
   the cells that were testable. Testing 1,802 cells at α = 0.05 with no correction would return ~90 false
   findings; an uncorrected map here is not a rounding error, it is the whole error.
7. **Testability.** A cell whose exposure is below a stated floor (default **500 transactions in the
   window**) cannot reach `q < 0.05` at any count and is reported as **`too little exposure to test`** —
   never as *at the book*, which would assert an absence of evidence as evidence of absence. The floor is
   a configured number, printed.
8. **The cluster reading, second and clearly labelled as second.** A **rate-based Getis-Ord Gi\*** over the
   cell rate surface, with **queen-contiguity** neighbours (cells sharing an edge or a corner), computed at
   build time. It answers a different question — *is this neighbourhood high, not just this cell* — and it
   is shown as a `z` on the rate card and, optionally, as a **cluster outline** layer. **It is never the
   fill**, because the fill is the per-cell verdict.
9. **Vintages.** Cell vintage, extract as-of, window, basis, book rate, floor, α/q and the seed all travel
   into the export.

**And the companion, shown explicitly as *not* a finding.** The cells where the count is high and the rate
is not. The app can say, on its first screen, *"this cluster is the population, not the risk"* — which is
the argument the regulator makes in its own trend report and the incumbents do not make at all.
Concretely, the queue's `verdict` column can read **`at the book`** on the cell holding the most alerts in
California, and the rate card explains why in one sentence.

### 2.5 The cell, the basis, and the four states a cell can be in

**The cell is the 2020 ZIP Code Tabulation Area** — 1,802 of them in California (§4.1). Three reasons, and
the first is the deciding one:

1. **The published method names it.** The AML trade prescription this app implements says to separate
   filings *"by state, county, zip code and branch"*. ZIP is the finest published grain in that sentence.
2. **The live rule geography is a ZIP list.** The Southwest Border money-services GTO names eleven
   California **ZIP codes**, not tracts and not counties (§4.5). A cell set that cannot express the rule
   cannot scope the queue by it.
3. **It is keyless, public-domain, dated and holdable on-prem** (§4.1, §4.9).

**The app offers no county rate, and that is measured rather than stylistic.** **165 of the 1,802
California ZCTAs — 9.16 % — straddle two or more county lines**, one of them four (§4.7). A ZIP-grain rate
therefore cannot be rolled up to a county without an allocation rule, and an allocation rule invented for
a demo is exactly the kind of undeclared assumption a model validator exists to find. Counties appear in
this app **only** as the carrier of the county-list rule geography, drawn as context outlines and never
shaded, never counted, never tested.

**The location basis is a population, not a filter.** A card transaction has at least five candidate
locations — acquiring terminal, merchant registered address, cardholder address of record, device
geolocation, and the branch the account is coded to — and they disagree. Switching the basis therefore
**re-derives every cell, every denominator, every test and the book rate itself**. Three consequences the
UI must carry:

- The basis is a **field on every row** and appears in **every popup**, in the rate card, in the queue and
  in every export header.
- **Two bases are never mixed inside one cell**, and two readings on different bases are never compared.
  The header buttons are a radio group; there is no "all bases" option, and there never will be.
- **Two of the five candidate locations are out of scope by design**: cardholder address of record and
  device geolocation are personal data at record level, and this app works on aggregates. They are named
  here so their absence reads as a decision.

**What each basis can actually be built from, in the template:**

| Basis | Template lane | Why |
|---|---|---|
| **branch of account** *(default)* | **Generated**, seeded on the published FDIC full-service estate — 5,384 California offices, 1,056 distinct ZIPs, all 1,056 resolving to a ZCTA (§4.8, §4.9) | The one basis with a real, published, keyless spatial anchor |
| **acquiring terminal** | **Generated**, seeded on the same branch estate **as a declared stand-in**, labelled on screen as one | **There is no public register of US ATMs or card terminals** — the FDIC location endpoint returns zero records for any ATM service type and 404s an `/atms` path (§4.10) |
| **merchant registered address** | **EMPTY.** The map renders no cells, the queue renders no rows, and the notice states the reason | No public register of merchant locations exists. Public data is never synthesized, and a lane with no source renders empty with its citation |

That third row is deliberate and must survive into the shipped demo. An app that quietly filled it in
would be doing the exact thing — inventing a geography — that its own §2.3.7 forbids.

**A cell is in exactly one of four states, and they are four *different* things:**

| State | Meaning | Fill | Second channel |
|---|---|---|---|
| **above the book** | tested, exceedance `q < 0.05` | red | `▲` glyph + the word, and the `q` on the card |
| **at the book** | tested, not distinguishable from the book rate in either direction | grey | `●` glyph + the word |
| **below the book** | tested, deficit `q < 0.05` | green | `▼` glyph + the word |
| **no exposure recorded** | the basis records **no exposure at all** for this cell | purple | `○` glyph + the words, and a purple 2 px outline |

…with one **sub-state carried by the outline, not the fill**: a tested-eligible cell whose exposure is
below the floor takes its grey fill **plus a 2 px purple outline** and reads **`too little exposure to
test`**. One purple idea, two forms — *the data cannot answer here*: purple **fill** when there is no
exposure at all, purple **outline** when there is too little of it. The conventional mark would be a
hatch, and hatches are unavailable (§2.10 G6).

**`no exposure recorded` is never green and never absent.** Under the default branch basis, **745 of the
1,802 California ZCTAs — 41.3 % — contain no bank office at all** (§4.9). Four in ten cells are therefore
purple on first paint, and that is the honest picture: a monitoring programme keyed to branch of account
is blind to two-fifths of the state's geography. An app that dropped those cells would show a tidy map of
the half of California it can see and imply the other half is quiet.

### 2.6 Rule geography — three published layers, and two of them are suspended

These are the boundaries **a supervisor drew**. They are the only geography in this app that is not
derived from the bank's own data, and they are drawn in a visual language that cannot be confused with a
verdict: **outline only, no fill, one blue, always labelled with its citation and its status.**

Every rule layer carries five fields, and the app refuses to draw one that is missing any of them:
`authority` · `citation` · `effective_from` · `effective_to` · `status`.

| Layer | Footprint in California | Citation | Window | Status, as at 2026-08-18 |
|---|---|---|---|---|
| **HIFCA** — High Intensity Financial Crime Areas | **21 of 58 counties** (California Northern District 14 · California Southern District 7) | FinCEN HIFCA Regional Map (§4.4) | **none published** | **DESIGNATED — no publication date, no version, no boundary file** |
| **SWB MSB GTO** — Southwest Border money-services GTO | **11 ZIP codes** (Imperial 4 · San Diego 7) | **91 FR 11456**, FR doc 2026-04641 (§4.5) | **2026-03-07 → 2026-09-02** | **IN FORCE nationally, SUSPENDED in California — the government is enjoined from applying it to MSBs in Imperial and San Diego Counties** |
| **RRE GTO** — residential-real-estate GTO county list | **5 counties** (Los Angeles, Santa Clara, San Diego, San Francisco, San Mateo) | FinCEN FAQ issued 2025-10-09, effective 2025-10-10 (§4.6) | 180-day statutory ceiling ⇒ **2026-04-08** | **STATUS NOT ESTABLISHED — no renewal retrievable; and the related nationwide rule was vacated by a federal court on 2026-03-19 and is under appeal** |

**Four design consequences, and the third is the one that makes the layer worth building.**

1. **They may be drawn; they may never drive a score.** The measured reason: **68.5 % of California's
   full-service bank offices sit inside a HIFCA county** and **53.4 % of the cells are wholly inside one**
   (§4.8, §4.7). An app that shades HIFCA counties red has shaded most of California. The published
   designations are named, dated context — never an input to the test, never a term in the rate, never a
   column the queue sorts on.
2. **A cluster the app derives is not one of these, and the two never share a symbology.** Verdict fills
   are the four colours in §2.5; rule geography is a single blue **outline**, never filled, never in the
   verdict legend.
3. **Rule geography expires, and the app must say so.** Of the three layers, one has **no date at all**,
   one is **in force but enjoined in the only state this app maps**, and one is **past its statutory
   ceiling with no retrievable renewal**. A layer whose `effective_to` has passed renders in a **LAPSED**
   treatment (outline dashed to 50 % opacity, the word in the legend row) and **cannot scope the queue**
   without an explicit confirmation that names the date. A layer whose `status` is `SUSPENDED` renders but
   is **off by default**, with the injunction quoted in its popup. **This is the feature.** Every
   incumbent that draws a designated area draws it as though it were permanent; the whole value of a
   supervisor's boundary is that somebody wrote it down on a date, and it can be taken away.
4. **The rule layer scopes; it never scores.** `Scope the queue to HIFCA` is a legitimate filter with a
   citation. `Rank this alert higher because it is in a HIFCA` is not, and the app cannot express it.

### 2.7 The `AppLayout` sketch

One page, `type: "fixed"`. Widget types are registry keys; every config key below appears in the component
manifest. `alert-queue` is the one app-local widget this design adds, under the freestyle charter, and it
is specified in full in §2.11 with a named fallback.

```jsonc
{
  "version": "1",
  "theme": { /* §2.9 */ },
  "splash": {
    "title": "Fraud / AML Geo-Dashboard",
    "body": "A reference implementation over California ZIP Code Tabulation Areas. The alerts, the dispositions and the exposure denominator are GENERATED (seed 20260818) and illustrative — not any institution's. The cells and the three rule-geography layers are real and published, and each rule layer carries its citation, its effective window and its current status. No raw-count hotspot is drawable anywhere in this app.",
    "dismissible": true, "once": true
  },
  "pages": [{
    "id": "triage", "type": "fixed",
    "header": { "kind": "row", "gap": 12, "children": [
      { "kind": "widget", "widget": { "id": "title", "type": "text",
          "props": { "content": "Fraud / AML Geo-Dashboard — California reference implementation", "as": "h3" } } },
      { "kind": "flow-row", "gap": 6, "children": [
        { "kind": "widget", "widget": { "id": "win-24h", "type": "button",
            "props": { "label": "24 h", "variant": "ghost", "value": "24h" } } },
        { "kind": "widget", "widget": { "id": "win-7d", "type": "button",
            "props": { "label": "7 d", "variant": "ghost", "value": "7d" } } },
        { "kind": "widget", "widget": { "id": "win-30d", "type": "button",
            "props": { "label": "30 d", "variant": "primary", "value": "30d" } } }
      ]},
      { "kind": "flow-row", "gap": 6, "children": [
        { "kind": "widget", "widget": { "id": "basis-branch", "type": "button",
            "props": { "label": "branch of account", "variant": "primary", "value": "branch" } } },
        { "kind": "widget", "widget": { "id": "basis-terminal", "type": "button",
            "props": { "label": "acquiring terminal", "variant": "ghost", "value": "terminal" } } },
        { "kind": "widget", "widget": { "id": "basis-merchant", "type": "button",
            "props": { "label": "merchant address", "variant": "ghost", "value": "merchant" } } }
      ]},
      { "kind": "widget", "widget": { "id": "asof", "type": "text",
          "props": { "content": "as of 2026-08-18 14:20 · re-reads the extract every 5 min", "as": "p" } } },
      { "kind": "widget", "widget": { "id": "btn-export", "type": "button",
          "props": { "label": "Export case pack", "variant": "ghost", "value": "export" } } },
      { "kind": "widget", "widget": { "id": "theme", "type": "theme-switch",
          "props": { "initial": "dark" } } }
    ]},
    "root": { "kind": "column", "gap": 0, "children": [

      { "kind": "card", "children": [
        { "kind": "widget", "widget": { "id": "notice-text", "type": "text", "props": { "content":
          "Alerts, dispositions and the exposure denominator: GENERATED, seed 20260818 — illustrative, not any institution's. Cells: US Census 2020 ZIP Code Tabulation Areas, January 1 2020 vintage. Location basis in force: branch of account. Analytics only — not a system of record, not the case system, and not a customer risk score." } } }
      ]},

      { "kind": "splitter", "orientation": "v", "sizes": [55, 45], "minSizes": [30, 25],
        "responsive": { "small": { "sizes": [45, 55] } },
        "children": [

        { "kind": "splitter", "orientation": "h", "sizes": [72, 28], "minSizes": [45, 18],
          "responsive": { "small": { "orientation": "v", "sizes": [60, 40] } },
          "children": [

          { "kind": "section", "mode": "fixed", "style": { "flex": "1 1 auto", "position": "relative" },
            "children": [
              { "kind": "widget", "widget": { "id": "the-map", "type": "map",
                  "props": { "config": { "$ref": "layers.json" },
                    "mapControls": { "scale": true,
                                     "basemap": { "theme": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" } } } } } },
              { "kind": "panel", "dock": "float", "title": "Rate card", "width": 360,
                "minWidth": 300, "maxWidth": 520, "children": [
                { "kind": "widget", "widget": { "id": "rate-headline", "type": "kpi",
                    "props": { "label": "Alerts per 1,000 transactions — cell 92113, branch of account, 30 d",
                               "value": "3.4", "unit": "per 1,000", "status": "critical" } } },
                { "kind": "widget", "widget": { "id": "rate-numbers", "type": "text",
                    "props": { "content": "= 47 alerts ÷ 13,824 transactions · book-wide 1.9 per 1,000 · ABOVE THE BOOK, exceedance q = 0.004 (Benjamini-Hochberg over 1,802 cells) · neighbourhood Gi* z = +2.71" } } },
                { "kind": "widget", "widget": { "id": "rate-divider", "type": "divider" } },
                { "kind": "widget", "widget": { "id": "rate-escalation", "type": "kpi",
                    "props": { "label": "Escalation rate in this cell", "value": "4", "unit": "% · book-wide 11 %",
                               "status": "warn" } } },
                { "kind": "widget", "widget": { "id": "rate-cross", "type": "text",
                    "props": { "content": "High alert rate, low escalation → a TUNING ARTEFACT: the rules are noisy in this geography, not the geography risky." } } },
                { "kind": "widget", "widget": { "id": "rate-method", "type": "text",
                    "props": { "content": "Method: one-sided binomial exceedance against the book rate, Benjamini-Hochberg q < 0.05, cells with fewer than 500 transactions in the window reported as 'too little exposure to test'. Cell vintage 2020 ZCTA. Extract as of 2026-08-18 14:20, seed 20260818." } } }
              ]},
              { "kind": "widget", "widget": { "id": "statusbar", "type": "status-bar",
                  "props": { "crs": "EPSG:4326", "precision": 5,
                             "showCoords": true, "showZoom": true, "showScale": true } } }
            ]},

          { "kind": "panel", "dock": "right", "title": "Why it fired", "width": 380,
            "minWidth": 300, "maxWidth": 560, "collapsible": true,
            "responsive": { "small": { "dock": "bottom" } },
            "children": [
              { "kind": "widget", "widget": { "id": "detail", "type": "feature-info",
                  "props": { "emptyText": "Select an alert in the queue, or a cell on the map." },
                  "dataSource": { "layerId": "alerts" } } },
              { "kind": "widget", "widget": { "id": "detail-divider", "type": "divider" } },
              { "kind": "widget", "widget": { "id": "rulegeo", "type": "text",
                  "props": { "content": "RULE GEOGRAPHY AT THIS CELL — filled by the app from the rule layers, each row carrying authority · citation · effective window · status." } } },
              { "kind": "widget", "widget": { "id": "siblings", "type": "table",
                  "props": { "columns": ["alert_id", "opened_at", "type", "disposition"],
                             "oidField": "OBJECTID", "layerId": "alerts", "viewportHeight": 180 },
                  "dataSource": { "layerId": "alerts" } } },
              { "kind": "widget", "widget": { "id": "actions", "type": "data-actions",
                  "props": { "hideWhenEmpty": true } } }
            ]}
        ]},

        { "kind": "panel", "dock": "bottom", "title": "The queue", "width": 420,
          "minWidth": 220, "maxWidth": 720, "collapsible": true,
          "children": [
            { "kind": "row", "gap": 8, "children": [
              { "kind": "widget", "widget": { "id": "sketch", "type": "draw",
                  "props": { "mapId": "the-map" } } },
              { "kind": "widget", "widget": { "id": "qf", "type": "filter",
                  "props": { "layerId": "alerts", "title": "Quick filters",
                    "fields": [ { "name": "alert_type",  "label": "Type",        "type": "string" },
                                { "name": "disposition", "label": "Disposition", "type": "string" },
                                { "name": "cell_verdict","label": "Verdict",     "type": "string" } ] } } },
              { "kind": "widget", "widget": { "id": "window", "type": "date-filter",
                  "props": { "layerId": "alerts", "field": "opened_at", "dateMode": "range" } } }
            ]},
            { "kind": "widget", "widget": { "id": "queue", "type": "alert-queue",
                "props": { "oidField": "OBJECTID",
                           "columns": ["severity","alert_id","alert_type","opened_at","cell_geoid",
                                       "location_basis","cell_rate_per_1000","cell_verdict",
                                       "disposition","age_minutes"],
                           "severityField": "severity", "verdictField": "cell_verdict",
                           "cellField": "cell_geoid", "sortBy": "severity,opened_at",
                           "emptyText": "No alerts in this window on this basis." },
                "dataSource": { "layerId": "alerts" } } }
          ]}
      ]}
    ]}
  }],
  "connections": [ /* §2.8 */ ]
}
```

**Notes a builder needs, each of them a consequence of something verified in §2.10.**

- **The rate card is composed from registry widgets, not from a new one** — two `kpi`s, three `text`s and
  a `divider` inside one floating `panel`. It is nonetheless treated as **one indivisible object**: the app
  writes all six children in a single render pass from one derivation, and when the selected cell is
  `no exposure recorded` **all six** are replaced by a single sentence. A rate that can lose its
  denominator to a partial re-render is the defect this app exists to prevent, so the build rule is
  written as a rule (§5.6) and asserted in the suite (§6).
- The two `kpi`s take **`value` directly**, not `stat`. A `kpi`'s `stat` aggregates its source's filtered
  view and has no filter of its own, and the number wanted here is a ratio over a *cell*, not an aggregate
  over the current view (§2.10 G8).
- `siblings` is the shipped `table`, capped at a 180 px viewport and labelled with its count. It is **not**
  the queue: it lists the selected alert's near-in-time neighbours in the same cell.
- **The map carries the standard map controls** (`@strata/map-controls`): the fixed cluster top-right —
  zoom in · zoom out · home | layers · basemap · legend · full screen — which the app never reorders or
  removes. The legacy `controls` block (`navigation` / `layerList` / `basemapSwitcher` / `legend` /
  `position`) is now that fixed cluster; `mapControls` carries only what varies: no tools, the
  `scale` flag, and the basemap pair. The Layers / Basemap drawer is **resizable** by its edge grip
  (drag or ←/→, Shift ×3, Home / End), 260–520 px; the dragged width is session state and never saved.
- **No point clustering.** Clustering point features into numbered bubbles is a raw-count hotspot with a
  different name, and §2.3.7 forbids it: no layer carries a `featureReduction` and nothing clusters at
  runtime (the old `controls.cluster: false` flag is gone with the legacy block).
- The cluster's Legend button (and `G`) toggles the interactive legend; **`legend.props.layers` is
  deliberately not authored**, so the legend reads the store's layers live.
- **`status-bar` takes a live maplibre `Map` as a required prop, and JSON cannot carry one.** The app
  supplies it through `StrataApp.context` or by reaching the map through the `MapRegistry`. The
  `coordinates` widget is the registry-based alternative if the instance is not otherwise reachable.
- **`button.props.value`** sets the `buttonClick` payload's `value`, which is what the window and basis
  wires and `setUrlParam` read. It is a shipped prop and is **not listed in the component manifest's
  `button` row** (§2.10 G12, harvested in §7); the code is the source of truth.
- `resizable` is left at its default (`true`) everywhere. **Nothing in this app is `resizable:false`** — no
  size here is load-bearing, and an analyst on a 13-inch laptop needs a different split from one on a
  wall display.
- The outer splitter is `orientation:"v"` (stacked): map row above, queue below. That is the template's
  silhouette and it is the reason the app does not read as a sidebar viewer.

### 2.8 Connections

Floor is three. **Twelve ship**, and every one of them was checked against the widget that actually emits
its trigger — the emitter roster in §2.10 is not what the documentation implies.

**One `filter` connection per emitter, not one per consumer.** The `filter` action writes a
`definitionExpression` on the **layer** through the store and never consults the connection's `to`
(§2.10 G7). A single `{to:"the-map", action:"filter", options:{layerId:"alerts"}}` therefore re-scopes the
map, the queue, the detail pane and the siblings table at once, because they all resolve to the same
source.

| # | from | trigger | to | action | options | User-visible behaviour |
|---|---|---|---|---|---|---|
| 1 | `queue` | `rowSelect` | `the-map` | `zoomTo` | `{layerId:"alerts"}` | **The signature loop, outbound.** Click an alert: the map flies to it, holds the selection ring on its cell and opens its `popupInfo`; the rate card fills for that cell. Click the row again and the empty `oids` **release** it — ring dropped, popup closed, queue restored. |
| 2 | `queue` | `rowSelect` | `the-map` | `flash` | `{layerId:"alerts"}` | …and it flashes on arrival, so a reader who was looking at the queue sees where the map went. |
| 3 | `the-map` | `featureSelect` | `queue` | `viewInTable` | — | **The signature loop, inbound — the half most apps in this shape skip.** Click a cell: the queue scopes to that cell and scrolls its first alert into view. Requires the §2.10 G1 bridge **and** the §2.11 widget; the shipped `table` honours no inbound selection at all, so this wire is dead twice over as documented. |
| 4 | `the-map` | `featureSelect` | `detail` | `viewInTable` | — | the *Why it fired* pane fills from a map click as well as from a row click. (`feature-info` tracks `featureSelect`/`rowSelect` on the bus itself; the wire is authored so the behaviour is declared rather than implicit.) |
| 5 | `win-30d` | `buttonClick` | `the-map` | `filter` | `{layerId:"alerts", where:"opened_at >= '2026-07-19T14:20:00Z'"}` | The window becomes 30 days; every rate, every test, the book rate, the counts and the as-of line move together. (Authored on each of the three window buttons; one row shown.) |
| 6 | `win-30d` | `buttonClick` | — | `setUrlParam` | `{param:"win"}` | The window deep-links. (Authored on each of the three.) |
| 7 | `basis-branch` | `buttonClick` | `the-map` | `filter` | `{layerId:"alerts", where:"location_basis = 'branch'"}` | The basis in force becomes **branch of account**: the population is swapped, not filtered — every cell, denominator, test and the book rate are re-derived, and the notice bar names the basis that produced the numbers. (Authored on each of the three; the merchant button swaps in the **empty** lane and the notice states why.) |
| 8 | `basis-branch` | `buttonClick` | — | `setUrlParam` | `{param:"basis"}` | The basis deep-links, so a reading cannot be reproduced on the wrong population. |
| 9 | `qf` | `filterChange` | `the-map` | `filter` | `{layerId:"alerts"}` | The compound quick filter (`alert_type = 'card' AND disposition = 'in review'`) re-scopes the whole console — the only surface that stacks clauses today (§2.10 G9). |
| 10 | `qf` | `filterChange` | — | `setUrlParam` | `{param:"where"}` | The compound scope deep-links too; a reload restores the reading. |
| 11 | `window` | `filterChange` | `the-map` | `filter` | `{layerId:"alerts"}` | The custom date range on the `date-filter` scopes the queue and the map — the time strip, without borrowing another product's brushable chart rail. |
| 12 | `refresh-tick` | `timer` | — | `refresh` | `{intervalMs:300000, sourceId:"alerts"}` | Every five minutes the extract source re-emits and the as-of stamp moves. `<StrataApp>` mounts a `TimerSource` for a `timer` connection (verified, §2.10 G11) — but the shipped `refresh` only re-emits with the rows it already holds, so **the app supplies the re-read** (§5.7). |

Three behaviours that need **no** connection and must not be re-wired by hand: the queue, the detail pane,
the siblings table and the map all share `dataSource.layerId: "alerts"`, so they resolve to one source and
recompute on every filter; the map's **interactive legend** writes a real `definitionExpression` on the
cells layer through the store, so isolating a verdict is a genuine filter rather than a fade; and
`feature-info` already tracks bus selection.

**Two wires that are deliberately NOT authored, because they would look correct and never fire.**

- **`btn-export` `buttonClick` → `export`.** `export` is a documented action type with **no dispatcher** in
  the shipped `defaultDispatchers` (§2.10 G4). The Export button is wired in the app.
- **`sketch` `sketchComplete` → `the-map` `selectByGeometry`.** Both ends are missing: nothing in the
  shipped core emits `sketchComplete`, and `<StrataApp>` does not supply the `onSelectByGeometry` host
  callback the dispatcher routes to (§2.10 G3). The gesture ships — bridged in the app, on the app's own
  bus — and the recipe records the wire it could not author rather than authoring a dead one.

### 2.9 `ThemeSpec`, with measured contrast

Structured theme (`@strata/theme`), **`mode: "dark"`** — this is a surface worked for hours at a monitoring
desk, and a light field of 1,802 cells at 3 a.m. is a hostile object. A `theme-switch` is offered and
**both modes are measured**, because the case pack leaves the room as a document and is read on paper.

```jsonc
"theme": {
  "mode": "dark",
  "colors": {
    "primary":   "#79B2EA",   "secondary": "#A6B4C2",
    "success":   "#2E8B63",   "info":      "#3D8FBF",
    "warning":   "#F0BE55",   "danger":    "#C0392B",
    "light":     "#F4F6F8",   "dark":      "#0E1116"
  },
  "fonts": { "scale": "default", "family": "Inter, system-ui, sans-serif" },
  /* Keyless, OSM-derived, commercial-ok: the catalog's FAINT-SHADING pair (VersaTiles OSM Gray /
     Gray Dark). The cells are alpha-40 verdict fills, and OpenStreetMap's busy ground (green terrain,
     blue water, coloured roads) competed with them; the gray pair keeps the street network quiet
     underneath. Both are GL styles fetched from tiles.versatiles.org — a locked-down desk must allow
     (or proxy) that one host. */
  "basemap": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" },
  "variables": {
    "--strata-radius-md": "6px",
    "--strata-elevation-2": "0 6px 18px rgba(0,0,0,.42)",
    "--strata-motion-base": "140ms",
    "--strata-mono": "\"SF Mono\", \"Cascadia Mono\", Menlo, Consolas, monospace",
    /* verdict fills — IDENTICAL in both modes, never derived from a role */
    "--fa-verdict-above":   "#C0392B",
    "--fa-verdict-at":      "#7F8A99",
    "--fa-verdict-below":   "#2E8B63",
    "--fa-verdict-nodata":  "#7E5BB0",
    /* rule geography — outline only, never a fill */
    "--fa-rule-outline":    "#3D8FBF"
  }
}
```

**Character, in two sentences.** A near-black ground with one cool blue that recedes, so the only saturated
things on screen are the four verdicts and the amber that marks everything generated. Tabular figures
throughout, because the reader is comparing rates down a column and a proportional digit makes that
harder than it needs to be.

**Measured contrast (WCAG 2.x, computed — not eyeballed).** Informational **text** states, against the page
ground (`#FFFFFF` light / `#0E1116` dark) and against the panel surface (`#F4F6F8` / `#161C24`):

| Token | Light hex | vs bg | vs surface | Dark hex | vs bg | vs surface |
|---|---|---:|---:|---|---:|---:|
| body text | `#111A24` | 17.54:1 | 16.19:1 | `#E7EDF4` | 16.05:1 | 14.54:1 |
| secondary text | `#4A5A6A` | 7.09:1 | 6.54:1 | `#A6B4C2` | 8.94:1 | 8.10:1 |
| primary / links | `#1B4F87` | 8.35:1 | 7.71:1 | `#79B2EA` | 8.44:1 | 7.64:1 |
| verdict — *above the book* | `#9A1B1F` | 8.23:1 | 7.60:1 | `#FF8F8F` | 8.63:1 | 7.81:1 |
| verdict — *at the book* | `#4A5A6A` | 7.09:1 | 6.54:1 | `#A6B4C2` | 8.94:1 | 8.10:1 |
| verdict — *below the book* | `#1D5F46` | 7.56:1 | 6.98:1 | `#5FD1A4` | 10.03:1 | 9.09:1 |
| verdict — *no exposure / too little* | `#6B4A9E` | 6.78:1 | 6.26:1 | `#C6AAF0` | 9.37:1 | 8.49:1 |
| generated / caveat | `#7A4E12` | 7.18:1 | 6.62:1 | `#F0BE55` | 10.99:1 | 9.95:1 |
| rule geography (context) | `#2A5C7A` | 7.22:1 | 6.66:1 | `#7FC4E8` | 9.87:1 | 8.94:1 |

**Worst informational text state: 6.26:1** — every one clears 4.5:1 in both modes, with room to spare.

Verdict **fills** (map polygons, legend swatches, queue row markers) are the same hex in both modes, so each
was chosen to clear the 3:1 non-text floor against *both* grounds:

| Fill | Hex | vs light bg | vs dark bg |
|---|---|---:|---:|
| above the book | `#C0392B` | 5.44:1 | 3.48:1 |
| at the book | `#7F8A99` | 3.50:1 | 5.40:1 |
| below the book | `#2E8B63` | 4.21:1 | 4.49:1 |
| no exposure recorded | `#7E5BB0` | 5.24:1 | 3.61:1 |
| rule-geography outline | `#3D8FBF` | 3.57:1 | 5.29:1 |

**Worst data mark against either ground: 3.48:1.**

**One hue, two tokens** wherever a colour must serve as both a fill and as text — `#C0392B` fills the cell,
`#9A1B1F`/`#FF8F8F` writes the word. **No fill ever carries text**: three of the five clear 3:1 but not
4.5:1 against one ground or the other, so every label sits *beside* its swatch in the text token, never on
top of it. Cell fills carry **alpha 40/255** so the basemap's street network stays readable underneath —
an analyst must be able to see *where* a cell is, not only that it is red.

**The selection ring is chrome, not data, so it is the only mode-dependent mark**: 3 px `#FFFFFF` in dark,
3 px `#0E1116` in light, with a 1 px counter-stroke in the opposite value so it survives on any basemap.
Keeping it out of the data palette is deliberate — every saturated colour on this screen means something,
and a selection means nothing about the data.

**Alert points are one neutral mark.** `esriSMSCircle`, 7 px, no colour ramp, no size ramp, no clustering.
Colouring alerts by severity or sizing them by anything would put a **count-shaped** read on the map, which
§2.3.7 forbids; severity lives in the queue as a glyph and a word. Never `esriSMSPath`.

**The map follows the theme.** Switching light↔dark swaps the basemap to its pair (`vt-gray` ↔
`vt-gray-dark`, set as the map controls' `themeBasemaps`). Three rules keep that
honest and this app obeys all three: the **authored basemap wins on mount** (the swap fires on a *change*
of mode, and `theme-switch`'s `initial` is set to `"dark"` to match `theme.mode`, so the two agree at
load); an **explicit pick outranks the theme**, and the drawer then ticks exactly that row; and the swap is
**transient** — it never reaches the undo history, the saved spec or an export. A case pack exported in
dark mode is byte-identical to the same reading exported in light.

**English only.** Every label, alias, KPI caption, verdict word, legend row, popup field, chip, export
header and PDF string in this app is English, and the text direction is LTR throughout. There is no
`lang-switch`, no second locale and no RTL mirroring anywhere in the layout.

### 2.10 What the current core cannot do — kept, stubbed, recorded

The `triage-console` silhouette is built in full. **Eleven behaviours it or the house defaults assume are
not shippable as documented**, every one found by reading the shipped code rather than by assuming, and
**six of them are cases where a documented pattern does not match the implementation** — the expensive
kind, because it produces an app that looks wired and is not. Nothing below is faked: the silhouette keeps
its shape, the gaps are labelled on screen, and §7 hands them up to the trap catalogue.

**G1 — the `map` widget is a bus sink, not a source.** `StrataMap` accepts a `bus`, subscribes to
`featureSelect`/`rowSelect`/`flash`, and reports the viewport through an `onViewChange` **prop** — but
nothing anywhere emits `featureSelect` or `extentChange` from a map click onto the bus.
`map → featureSelect → viewInTable` and `map → extentChange → showStatistics` are dead wires as authored,
and the second is a **documented canonical pattern**. Since this app's signature loop is *bidirectional or
not at all*, the inbound half is bridged rather than abandoned:

`StrataMap` accepts an `onFeatureSelect(feature)` prop, and the popup surface calls it with
`{layerId, properties, feature}` after a successful identify. `<StrataApp>` spreads its `context` onto
every widget, so the app supplies the bridge there and re-emits on the bus tagged with the map widget's own
id, which is what `wireConnections` matches on:

```tsx
<StrataApp
  config={appLayout}
  bus={bus}
  context={{
    maplibregl, store,
    onFeatureSelect: ({ layerId, properties }) =>
      bus.emit({ type: "featureSelect", source: "the-map",
                 payload: { layerId, oids: [properties[oidFieldFor(layerId)]] } }),
  }}
/>
```

Verified not to loop: the outbound half calls `popups.showFeature()`, which does **not** call
`onFeatureSelect`, so a row click cannot echo back as a map click.

**G2 — the shipped `table` honours no inbound selection, and tags its trigger with a literal.** Two
separate problems in one widget. `AttributeTablePanel` holds its adopted row in **local `useState`
(`selectedOid`)**, exposes no controlled prop for it, and **never subscribes to the bus** — so `viewInTable`
targeting a table does nothing, and there is no scroll-and-highlight anywhere. Separately, it emits
`rowSelect` tagged with the **literal string `"table"`**, not its widget id, so `from: "<my table id>"` is
a dead wire and two tables in one app are indistinguishable. (This app could have wired `from: "table"` and
had it work, because it has exactly one shipped `table` — the siblings list — but the *queue* needs the
inbound half, which no wiring can supply.) Hence §2.11.

**G3 — the sketch gesture has no emitter and no host callback: both ends are missing.** `sketchComplete` is
a shipped trigger type and `selectByGeometry` is a shipped action with a dispatcher — and neither end is
connected. `DrawWidget` takes an `onChange(featureCollection)` **prop** and emits nothing on the bus; and
`<StrataApp>` calls `defaultDispatchers({store, bus, setHidden, onMessage, setUrlParam, onNavigate,
onRefresh})` — **`onSelectByGeometry` and `onUpdateRecord` are not passed**, so the dispatcher's callback
is `undefined` and the action is silent. An authored `sketchComplete → selectByGeometry` connection wires
without error and never fires. The app therefore owns its bus (`<StrataApp bus={bus}>`), passes
`onChange` to the draw widget, emits `sketchComplete` tagged with the widget's id, and subscribes to it
directly to run the point-in-polygon scope. **This is the single most expensive gap for this design** — it
is the app's second signature gesture, and it is documented as though it worked.

**G4 — `export` is a documented action type with no dispatcher.** `defaultDispatchers` ships `filter`,
`zoomTo`, `panTo`, `flash`, `viewInTable`, `showStatistics`, `setUrlParam`, `showHide`, `message`,
`navigate`, `refresh`, `selectByGeometry` and `updateRecord` — and **no `export`**. A
`buttonClick → export` wire is silent. The case-pack button is wired in the app.

**G5 — the shipped `hotspot` operation computes a raw-count Getis-Ord, which this app forbids.**
`@strata/processing`'s `hotspot(points, cellSizeKm)` builds a hex grid, counts points per cell, and
computes a Gi\*-style z from those **counts** against the global mean and standard deviation. It is a
raw-count hotspot with a statistic attached, on hexes rather than on published cells. Using it here would
break §2.3.7 in the first frame. The app computes its own **rate-based** Gi\* over the published cell set
with queen-contiguity neighbours, at build time (§5.4). `hexbinDensity` is unused for the same reason.
This is not a bug in the operation — it is a correct implementation of a different thing — but it is a
trap for exactly the recipe most likely to reach for it.

**G6 — non-solid ESRI fill styles compile to solid, and a polygon outline cannot be dashed at all.** The
style compiler warns and falls back for `esriSFSBackwardDiagonal` and friends, so `no exposure recorded`
cannot be hatched. Worse for this design: for an `esriSFS` symbol the compiler reads only
`outline.color` and `outline.width` and **ignores `outline.style` entirely** — the `line-dasharray` branch
runs only for a standalone `esriSLS` line symbol. So *"tested but too little exposure"* could not be a
dashed outline either. It is carried by **outline colour and width** (2 px purple over the grey fill), by
a glyph, by the word in the queue and the legend, and by the rate card. §2.9 explains the one-purple-idea
resolution.

**G7 — the `filter` action is layer-scoped, so `to` is decorative and per-consumer duplicates
double-write.** `targetLayer` reads `options.layerId`, falls back to the trigger payload, calls
`store.setDefinition`, and **never consults `connection.to`**. The documented canonical pattern authors one
`filter` connection per consumer widget, which writes the same clause twice and emits two `filterChange`
events. This app authors **one per emitter** (§2.8).

**G8 — a `kpi`'s `stat` has no filter of its own.** It aggregates the bound source's current filtered view.
The rate card's numbers are ratios over a *selected cell*, not aggregates over the current view, so both
`kpi`s take `value` directly and the app computes them.

**G9 — filters do not stack across widgets.** The `filter` dispatcher derives a single clause and writes it
with `store.setDefinition`, replacing whatever was there. So the window buttons, the basis buttons, the
date range and the quick filters cannot all be in force *through the bus*: each would drop the last. What
ships: the app composes **one** `definitionExpression` from its own `{window, basis, range, quickFilters,
footprint}` state, so all of them are always in force together and the header always names the window and
the basis actually applied. In the declarative record above they are separate wires and they do not stack
— that limitation belongs to the record, not to the shipped app, and both are stated rather than one being
quietly presented as the other.

**G10 — an auto-wrapped `dataSource.layerId` resolves to a source with no rows.** `<StrataApp>` constructs
its own `DataSourceManager` internally and exposes no prop to pass one in, and `registerAppDataSources`
calls `manager.fromLayer(layer, store)` **without rows and without a `queryFn`**. So
`getFilteredView().rows` is `[]`: a `table` renders *"No matching rows"*, a `kpi` `stat` computes `0`, and
a `dataSource.sourceId` binding resolves to `undefined` because nothing can register under that id. This
is the gap most likely to ship a complete-looking app in which every number is zero, with no error
anywhere. The app therefore owns its own rows and feeds the queue, the detail pane, the siblings table and
the rate card from one derivation.

**G11 — `timer` *does* mount, and the reference documentation says it does not.** The component manifest
lists *"mounting `TimerSource` from a `timer` connection in `<StrataApp>`"* among the pending Phase-2
items. It is shipped: `<StrataApp>` walks `config.connections`, and for each `trigger: "timer"` starts a
`TimerSource(bus, options.intervalMs ?? 30000, connection.from)`. The `refresh` dispatcher then resolves
`options.sourceId` on the `DataSourceManager` and calls `ds.refresh?.()` — which, on a
`FeatureLayerDataSource`, **re-emits with the rows it already holds** unless new rows are passed. So the
wire is live, the tick is real, and **the re-read is the app's job**. A recipe that trusted the manifest
would have stubbed a timer it did not need to stub, and one that trusted the action name would have
believed the extract was being re-queried.

**G12 — two authoring hazards in one row: `context` outranks `props`, and a shipped `button` prop is
undocumented.** `<StrataApp>` spreads `context` **after** a widget's own `props`, so a context key silently
overrides a per-widget prop of the same name on **every** widget in the app. The G1 bridge is named
`onFeatureSelect`, which only `map` reads — but the rule to follow is: context keys are app-wide, so name
them for the app, not for the widget, and never reuse a widget prop name. Separately, and this one is a
**reference-doc gap rather than a code gap**: `Button` ships a **`value`** prop that sets the `buttonClick`
payload's `value` — which is what makes a set of buttons a radio group and what `setUrlParam` reads — and
it is **absent from the component manifest's `button` row**. A recipe author following the manifest alone
would not know the payload can be set, and the window and basis selectors in §2.8 depend on it.

### 2.11 The one new widget — `alert-queue`

Every registry widget was tried first. The queue needs four behaviours no shipped widget has together: a
**severity glyph and verdict word per row** that survive a greyscale print, **scroll-and-highlight on an
inbound `featureSelect`**, a **trigger tagged with its own id**, and a **rate column that renders an em
dash rather than a zero** when the cell has no denominator. The shipped `table` has none of the four and
tags its trigger with a literal (§2.10 G2); `list`/`gallery` renders rows but emits nothing; `chart` is not
a list. So the design adds one app-local widget under the freestyle charter — delivered with the app and
registered with `mergeRegistry`, no core change.

| | |
|---|---|
| **Registry key** | `alert-queue` |
| **Purpose** | Present a bound source's alert rows as a triage queue, and act as the master half of a bidirectional master–detail loop with the map. |
| **Props** | `columns` (ordered field list) · `oidField` (default `"OBJECTID"`) · `severityField` · `verdictField` · `cellField` · `sortBy` (comma-separated, default `"severity,opened_at"`) · `emptyText` · plus the shared `PanelShell` chrome (`mode`, `defaultWidth`, `resizable`, `minWidth`, `maxWidth`). |
| **Emits** | `rowSelect`, tagged with **its own `id`**, payload `{layerId, oids, zoom:true, popup:true}`. A second click on the adopted row emits `oids: []` — the release. |
| **Honors** | subscribes to `featureSelect` and `rowSelect` on the bus: when the payload carries a **cell**, scopes the visible rows to that cell and scrolls the first into view; when it carries an **alert**, scrolls that row into view and highlights it; clears on an empty `oids` or a `clear`. |
| **dataSource** | `{ layerId }` (or `{ sourceId }`) — reads `source.getFilteredView().rows`, re-reading on every source event, and selects into the source on a click so linked widgets follow. |
| **Visual contract** | `--strata-*` tokens only; verdict colours from the four `--fa-verdict-*` variables in §2.9; tabular numerals; states from the theme stylesheet. **Never renders a rate without its unit, and never renders `0` where the cell has no denominator** — that cell's rate cell is an em dash and its verdict word says why. |
| **Keyboard** | `↑`/`↓` move the highlight, `Enter` adopts/releases, `Home` jumps to the top of the current sort, `Esc` clears the cell scope before clearing the selection. |
| **Fallback if it is not built** | the shipped `table` bound to the same source, ordered by severity, wired `from: "table"` (which works only because this app has one other table and it is not a connection endpoint). The fallback is **one-way**: no inbound scope, no scroll-and-highlight, and the rate column will render whatever the row holds. The design ships either way, but this recipe **rejects the fallback for this app** — the loop is bidirectional or the product is a viewer — and if it is shipped it must be labelled on screen as a reduced build rather than presented as the design. |

### 2.12 Capability sweep

Every major capability of the platform: where this design uses it, or the reason it deliberately does not.

| Capability | Used here? |
|---|---|
| `map` | ✅ the hero, upper 55 %, with the standard map controls (zoom in · zoom out · home \| layers · basemap · legend · full screen) top-right; the Layers / Basemap drawer resizes 260–520 px. Bus **sink** by default; made a source for `featureSelect` by the §2.10 G1 bridge |
| `legend` (interactive) | ✅ filters the cells layer by verdict — click hides, shift-click isolates, `Esc` clears, rows keep `n of 1,802`. `props.layers` deliberately not authored |
| `layer-panel` | ✅ via the map's own layer drawer — that is where the three rule-geography layers are turned on and off, each row carrying its status word. No second docked copy |
| `basemap` | ✅ via the map's basemap drawer — the vendored catalog's keyless basemaps; Follow the theme draws the faint-shading pair `vt-gray` / `vt-gray-dark` |
| Point clustering | ❌ **explicitly off** (no `featureReduction`, no runtime clustering). A numbered cluster bubble is a raw-count hotspot with a different name (§2.3.7) |
| `measure` | ❌ **deliberately not.** There is no distance question in this app, and a measuring tool would invite a proximity reading the design refuses (§2.3.3) |
| `draw` | ✅ the investigation footprint — the app's second gesture. Emits nothing on the bus as shipped, so the app bridges it (§2.10 G3) |
| `selectByGeometry` | ⚠ **authored behaviour, unauthored wire.** The dispatcher exists; `<StrataApp>` supplies no host callback, so the app runs the spatial scope on its own bus subscription (§2.10 G3) |
| `status-bar` | ✅ bottom-right coordinate · zoom · scale · CRS |
| `bookmarks` | ❌ the reading is defined by window + basis + scope, not by viewpoint, and all three already deep-link (#6, #8, #10) |
| `near-me` | ❌ **barred.** Proximity search implies a ring; this app draws none (§2.3.3) |
| `add-data` | ❌ not exposed — the cell set and the rule layers are the geography of record and must not be user-mutable mid-reading. An analyst adding a shapefile mid-triage is a provenance hole |
| `elevation` | ❌ irrelevant to the question |
| `table` | ✅ once — the *near in time* siblings list inside the detail pane, capped and labelled. **Not as the queue** (§2.11): it honours no inbound selection and tags its trigger with a literal |
| `chart` | ❌ **deliberately not.** A rail of brushable charts beside a hero map is another product's silhouette (§2.3.8), and every chart this app could draw would be a count distribution — the shape it exists to refuse |
| `carto` | ❌ same reason, and it tags its trigger with the literal `"carto"` (§2.10 G2) |
| `filter` | ✅ the quick filters — type · disposition · verdict, the only compound-`WHERE` surface |
| `date-filter` | ✅ the window's custom range. The time strip, without a brushable histogram |
| `query` | ❌ it publishes an output others consume, which would fork the app into two populations. Exactly one population — one window, one basis — is measured at a time, and that is the integrity rule |
| `feature-info` | ✅ *Why it fired* — bus-aware, so it fills from either half of the signature loop |
| `data-actions` | ✅ in the detail pane, `hideWhenEmpty` — zoom and flash on the current selection. Its `export` default action is inert (§2.10 G4) and the menu is configured without it rather than offering a dead entry |
| `kpi` | ✅ ×2, inside the rate card — the cell rate and the escalation rate, both taking `value` directly (§2.10 G8) |
| `gauge` | ❌ **considered and rejected.** A dial implies a fixed 0–100 scale and a target; a rate against a book rate has neither, and a needle in a "red zone" is precisely the verdict-without-a-test this app forbids |
| `sparkline` | ❌ the window is a single as-of reading, not a series. A sparkline of alert counts over time is a count chart (§2.3.7) |
| `stacked-bar` | ❌ its `series` is a static prop and cannot recompute on filter — and it would be a count chart |
| `share` | ❌ **not used.** The deep link is already written by `setUrlParam` on the window, the basis and the scope, and a share panel offering an embed snippet invites a fraud reading to be pasted somewhere outside the perimeter. That is a security decision, not a feature decision |
| `print` | ⚠ **not in the header.** The case pack is a composed export (§5.9) carrying the method block; a generic "print this page" would produce an artefact with no method and no seed on it. The `print` widget is available and deliberately unused |
| `theme-switch` | ✅ offered, `initial:"dark"` matching `theme.mode`; both modes measured (§2.9) |
| `lang-switch` | ❌ **i18n / bilingual — deliberately not used: English-only product decision.** No `lang-switch`, no `I18nProvider` second locale, no RTL mirroring, no bilingual aliases or labels anywhere. The product ships one language |
| `page-nav` | ❌ single page. A second page would be a second product — and the multi-page ops board is another application's silhouette (§2.3.8) |
| `text` / `card` / `divider` | ✅ header, notice bar, the rate card's three sentences, the rule-geography block |
| `list` / `gallery` | ❌ superseded by the queue widget |
| `image` / `video` / `embed` | ❌ no media in the argument. `embed` is additionally barred: an iframe is an external call (§2.3.2) |
| `button` | ✅ ×7 — three windows, three bases, one export. The only shipped emitter that tags `buttonClick` with the widget id |
| `menu` | ❌ **checked, and it emits nothing on the bus** — a menu selection could not drive a connection |
| `controller` / `window` | ❌ floating tool cards are the launchpad silhouette; this is a console |
| `swipe` | ❌ **barred** — the swipe divider is another product's device (§2.3.8) |
| `search` / `directions` | ❌ **barred** — an address box crosses into the single-address sibling in one keystroke, and any geocoder or router is an external call (§2.3.2). A self-hosted geocoder inside the perimeter would still be barred here by §2.3.9: this app does not look up people |
| `weighted-overlay` | ❌ a weighted composite is a **score**, and a geographic score of financial-crime risk is exactly the artefact §2.3.9 forbids. This is the one capability in the platform that this app must never be seen to use |
| `analysis` (`@strata/processing`) | ⚠ **build-time only, and two of its operations are barred.** `spatialJoin`/`pointsWithin` place alerts in cells and `dissolve` builds the cluster outline, all in the build script (§5.4). **`hotspot` and `hexbinDensity` are barred** — they are raw-count devices (§2.10 G5). **No `buffer`**: this app draws no ring |
| Layout: `row`/`column`/`card`/`flow-row`/`section`/`panel`/`splitter` | ✅ all used. Two nested `splitter`s: `orientation:"v"` for map-over-queue (the template's silhouette) and `orientation:"h"` for map-beside-detail |
| Layout: `views` (tabs/slides, `mapState`) | ❌ tabs would hide half the argument; the queue and its evidence are read together |
| Layout: `grid` / `accordion` | ❌ not needed at this widget count |
| Layout: `window` (modal) | ❌ a modal over a triage queue interrupts the one workflow the app exists to keep moving |
| `responsive` overrides | ✅ the outer splitter re-weights, the inner one collapses to a column, and the detail panel docks `bottom` |
| Panel resize | ✅ queue 420 px opening (220–720), detail 380 px (300–560), rate card 360 px (300–520), pointer **and** arrow keys. No `resizable:false` anywhere |
| App-shell `header` / `footer` / `splash` | ✅ header + splash. No footer — the notice bar carries what a footer would, and carries it *above* the fold |
| Animation (`animate`, `stagger`, `autoPlay`) | ⚠ one `fade` on the queue, 140 ms, so a re-scope reads as a change rather than a flicker. **No `autoPlay`** — a self-advancing alert queue is indefensible, and a self-advancing anything on a monitoring desk trains people to stop reading it |
| DataSource linking (`layerId` / `sourceId`) | ⚠ authored, and **it does not feed rows** (§2.10 G10). The app owns the rows and passes them; the shared binding still links selection |
| DataSource `fromWidget` outputs | ❌ see `query` |
| `RestDataSource` / `FileDataSource` | ⚠ **`FileDataSource` is the honest shape** for the extract drop (a CSV the bank's ETL writes into the app folder) and is the recommended production binding. The template ships the generated extract as a file beside the app, so nothing re-queries at runtime |
| `StreamDataSource` | ❌ **barred by the boundary** — refresh, not streaming (§2.3.4) |
| `refreshIntervalSeconds` / `timer → refresh` | ✅ a five-minute `timer` connection, which **does** mount (§2.10 G11) — with the app supplying the re-read the shipped `refresh` does not do |
| Arcade (`valueExpression`) | ✅ the `uniqueValue` renderer classes on `cell_verdict`; the same field drives the queue's verdict word, so the map and the queue cannot disagree |
| `@strata/export` (PDF · CSV) | ✅ the case pack (PDF) and the queue CSV. Every export carries the window, the basis, the book rate, the method block, the floor, the α/q, the cell vintage, the rule-layer statuses and the `GENERATED — seed 20260818` label |
| Atlas / feature report | ❌ an atlas is a per-feature product across a population; a case pack is one alert or one footprint, assembled on demand |
| Plugins: search · routing/isochrones · time slider | ❌ all three barred — address search (§2.3.9), drive-time (§2.3.3), and a time slider that plays a window would animate a count surface (§2.3.7) |
| Editing (`@strata/feature-arcgis` `applyEdits`) | ❌ **barred by the boundary.** No writable authenticated ESRI backend is named; read-only end to end. If one is later named, disposition write-back arrives as `updateRecord` behind `assertEsriBackend` — and `<StrataApp>` does not supply `onUpdateRecord` today either (§2.10 G3) |
| i18n / bilingual | ❌ **deliberately not used: English-only product decision** (see `lang-switch`) |
| Structured theme (roles · type scale · motion · states) | ✅ §2.9 |
| Freestyle charter §10.2 (app-local widget) | ✅ one — `alert-queue` (§2.11), with a named fallback |

---
## 3. Data sources

**Market: US-California.** Every public source below is US-federal, keyless, public-domain and — the
binding test for this category — **holdable inside a bank's perimeter**, with the bulk path recorded in
§4.9. A source that can only be answered by a live call out of the network disqualifies itself, and two
did (§3.5).

**This app has no public data source for its subject matter at all**, which is unusual even in this
family and worth stating plainly: the alerts, the dispositions and the exposure denominator are all the
customer's, and no public register of any of them exists anywhere. What public data supplies is the
**cell**, the **rule geography** the queue is scoped against, and the **spatial anchor** the generated
extract is seeded on. All three are probed in §4 with literal output.

### 3.1 The public lane — real, and never synthesized

| Role | Layer | Authority | URL | Fields used | Vintage | The trap |
|---|---|---|---|---|---|---|
| **The cell** — the unit every rate is computed on | `cells` — 2020 Census ZIP Code Tabulation Areas, California subset (**1,802**) | US Census Bureau (public domain) | `https://tigerweb.geo.census.gov/arcgis/rest/services/TIGERweb/tigerWMS_ACS2023/MapServer/2` | `GEOID` `ZCTA5` `BASENAME` `AREALAND` `CENTLAT` `CENTLON` | **2020 Census — January 1, 2020 vintage**, read from the layer's own `description` | **T1** `objectIdField` is reported **`null`** in the layer metadata while `returnIdsOnly` answers `objectIdFieldName: "OBJECTID"`. Bind read-only and read the OID from the query response, never from the layer document. **T3** the WAF rejects a large geometry response **with an HTML page at HTTP 200**. **T5** a ZCTA is not a ZIP code |
| **The rule-geography carrier** | `counties` — TIGERweb Counties, California (**58**) | US Census Bureau (public domain) | `…/tigerWMS_ACS2023/MapServer/82` | `GEOID` `BASENAME` `NAME` `STATE` `COUNTY` | **January 1, 2023 vintage**, from the layer's own `description` | **T2** same `objectIdField: null`. **T7** ZCTAs do **not** nest inside counties — 9.16 % straddle — so this layer carries rule geography only and is never a cell |
| **The spatial anchor** for the generated extract | `estate` — FDIC full-service physical offices, California (**5,384** of 5,550) | FDIC (public domain) | `https://api.fdic.gov/banks/locations?filters=STALP:CA&limit=10000` | `NAME` `CERT` `UNINUM` `ADDRESS` `CITY` `COUNTY` `ZIP` `SERVTYPE` `LATITUDE` `LONGITUDE` | index **`locations_20260814090007`**, created **2026-08-14** — the only vintage the endpoint publishes | **T8** `SERVTYPE_DESC` carries 13 distinct strings for 11 numeric codes — group on the **numeric `SERVTYPE`**, never the description. **T9** the documented host `banks.data.fdic.gov` 301s; bind `api.fdic.gov` |
| **The published exposure shape** (build-time only, never on screen) | FDIC Summary of Deposits, California 2025 (**5,417** full-service branch records) | FDIC (public domain) | `https://api.fdic.gov/banks/sod?filters=STALPBR:CA%20AND%20YEAR:2025&limit=10000` | `CERT` `BRNUM` `BRSERTYP` `ZIPBR` `CNTYNAMB` `DEPSUMBR` `SIMS_LATITUDE` `SIMS_LONGITUDE` | as of **30 June 2025** | **T10** deposits are booked to head-office ZIPs: **one ZIP holds 11.96 % of all California branch deposits in 20 branches**. **This disqualifies deposits as the denominator** (§3.3). **T11** SOD and `locations` are two different registers of the same estate and disagree (5,491 vs 5,550) — never mix them in one figure |

### 3.2 The rule-geography lane — three published layers, each with a status

These are transcribed from the published instrument at build time, joined to the boundary layers above by
**FIPS**, and shipped with the app. They are never queried at runtime (§2.3.2).

| Layer | Authority | Source read | Footprint in California | Effective window | Status recorded in the data |
|---|---|---|---|---|---|
| `rule-hifca` | FinCEN | `https://www.fincen.gov/hifca-regional-map` (§4.4) | **21 of 58 counties** — California Northern District (14): Monterey, Humboldt, Mendocino, Lake, Sonoma, Napa, Marin, Contra Costa, San Francisco, San Mateo, Alameda, Santa Cruz, San Benito, Del Norte · California Southern District (7): Los Angeles, Orange, Riverside, San Bernardino, San Luis Obispo, Santa Barbara, Ventura | **none published** | `DESIGNATED — no publication date` |
| `rule-gto-msb` | FinCEN, 31 U.S.C. 5326 / 31 CFR 1010.370 | **91 FR 11456**, FR doc **2026-04641**, via govinfo (§4.5) | **11 ZIP codes** — Imperial County: 92231, 92249, 92281, 92283 · San Diego County: 91910, 92101, 92113, 92117, 92126, 92154, 92173. All 11 resolve to a ZCTA, each **100 %** inside its named county; together **0.313 %** of California's mapped area | **2026-03-07 → 2026-09-02** | `IN FORCE nationally · SUSPENDED in California` — the order's own footnote records that the government is **enjoined** from applying it to MSBs in Imperial and San Diego Counties |
| `rule-gto-rre` | FinCEN | FAQ PDF issued **2025-10-09**, effective **2025-10-10** (§4.6) | **5 counties** — Los Angeles, Santa Clara, San Diego, San Francisco, San Mateo | 180-day statutory ceiling ⇒ **2026-04-08** | `STATUS NOT ESTABLISHED — no renewal retrievable at 2026-08-18` |

**Three things about this lane that are findings, not caveats.**

- **HIFCA has no boundary file anywhere.** A search of ArcGIS Online for a HIFCA feature service returns
  **zero** results, and the same search for HIDTA returns zero (§4.4). The only public statement of the
  footprint is a table of bare county **names** on a web page with **no date of any kind**. The polygons
  in this app are therefore **derived** — county names joined to TIGERweb FIPS at build time — and the
  layer says so in its own popup. It is not a published boundary and must never be presented as one.
- **The county-name join must be state-scoped.** The HIFCA table gives names, not FIPS, and **12 US
  counties are named "Lake"** — one of which appears in the HIFCA table itself, under the *Chicago*
  region, meaning Lake County, Illinois while the California Northern District row means Lake County,
  California (§4.4). A name-only join without `STATE='06'` silently designates the wrong places.
- **Rule geography expires, and two of these three are already suspended or lapsed.** That is what gives
  the layer its design (§2.6): every rule row carries `effective_to` and `status`, a lapsed layer cannot
  scope the queue without an explicit confirmation, and a suspended one is off by default with the
  injunction quoted in its popup.

### 3.3 The proprietary lane — generated, seeded, labelled

Everything in this lane is **synthetic**, produced by a committed build-time script from **one recorded
seed (`20260818`)** so the numbers reproduce exactly, and labelled on screen by a persistent notice that
survives every filter, every pan and the PDF.

| Object | What it carries | How it is derived | Label on screen |
|---|---|---|---|
| **Alerts** | `alert_id` `alert_type` `rule_id` `rule_text` `opened_at` `severity` `disposition` `escalated` `location_basis` `cell_geoid` `lon` `lat` | Volume anchored to published figures, **never to geometry**: the statewide magnitude is set from FinCEN's published California BSA-report-subject count and FICO's published California compromised-card share, then distributed across cells in proportion to the **published branch estate** on the basis in force. Positions are jittered inside the cell and **never snapped to a real office** | *"Alerts: GENERATED, seed 20260818"* |
| **Dispositions** | position in the FFIEC five-component chain: `alerted` → `in review` → `sar decision` → `filed` → `continuing`, plus `closed — no SAR` | Drawn from a per-cell escalation propensity that is **independent of the alert propensity**, so the §2.4 cross has all four quadrants populated and the *tuning artefact* quadrant is genuinely reachable | same notice |
| **The exposure denominator** | `transactions` per cell per basis per window | **Same seed, same generator, same pass as the alerts** — because a rate whose numerator and denominator come from different generators is not a rate (§2.4 step 3). Spatial shape from the published branch estate | same notice |
| **The book rate and every test result** | `book_rate` `cell_rate_per_1000` `exceed_p` `exceed_q` `deficit_q` `cell_verdict` `gi_z` `testable` | **Derived, not drawn** — computed from the two generated series by the method in §2.4, at build time, so every reader sees the same figures | the method block, printed |

**Two rules this lane obeys, and both are visible in the output.**

- **A synthetic number is never mixed into a figure that is measured.** The cell polygons, the cell count,
  the estate, the rule geography and every figure in §4 are measured; the alerts and the denominator are
  not. Nothing on screen adds one to the other. The only place they meet is the *cell* — a measured
  polygon carrying generated attributes — and the popup separates them into two blocks under two headings.
- **Public data is never synthesized.** The **merchant registered address** basis has no public register
  and therefore **renders empty with its citation** (§2.5) rather than being filled in.

**Why published branch deposits are not the denominator, measured rather than argued.** SOD publishes a
real, per-branch dollar figure — `DEPSUMBR` — and it is the obvious candidate for an exposure denominator.
It is disqualified by its own numbers: **ZIP 94104 (the San Francisco financial district) holds $211.103 bn,
11.96 % of all California branch deposits, in 20 branches — 0.369 % of the estate** (§4.9). Deposits are
booked where an institution's head office is, not where transactions happen. A rate normalised on them
would make one downtown ZIP the safest place in California by an order of magnitude and would push every
genuine finding below the fold. **The denominator is a transaction count, and the estate supplies only the
spatial shape it is seeded on.** This is exactly the failure the whole product is about, found in the one
public dataset that looked like the answer.

### 3.4 The extract contract — the real deliverable

Everything above is scaffolding. The thing this app actually needs from a customer is a **five-column
agreement, in writing, before the first build**. It is short enough to put in an email and consequential
enough that getting it wrong produces a confident, wrong map.

| # | Item | What must be agreed | What happens if it is not obtainable |
|---|---|---|---|
| 1 | **Grain** | One row per **alert**, pre-aggregated inside the perimeter. Never one row per transaction, never one row per customer | If only transaction-grain is available the extract is aggregated **by the customer's ETL**, not by this app — the app never sees a ledger |
| 2 | **Period** | The extract's `as of` instant and the window it covers, in one timezone, stated | Without it no rate has a period and no reading is reproducible. **Blocking** |
| 3 | **Location basis** | Which of the five candidate locations each row used, **as a field on the row** — not a global assumption | Rows with no basis are carried in a separate, visible bucket and are never placed in a cell |
| 4 | **Exposure denominator** | Transactions (or accounts, or terminal-months) per cell per period, **on the same basis, from the same system, for the same window** | **This is the one that decides whether the app exists.** With no denominator at alert grain there is no rate, and the app must **not draw any cluster at all**: it degrades to a locator for the selected alert, the rate card is replaced by a single sentence saying so, and §2.4 is cut |
| 5 | **Disposition** | Each alert's position in the FFIEC five-component chain, and whether it escalated | Without it the second half of §2.4's pair is not buildable and the app degrades to a tested version of the count map it exists to refuse. **Get it, or say the app is half of itself** |

Item 5 was added by §1.E(3) and is the one most often missing, because disposition lives in the case
platform while alerts live in the monitoring system, and joining them is somebody's project rather than
somebody's job.

### 3.5 Sources considered and rejected — the finding is part of the product

| Source | Why it was considered | Why it is rejected |
|---|---|---|
| **Census ACS API** (`api.census.gov`) | small-area population | **Key-gated** — and, re-probed 2026-08-18, it now answers **HTTP 200 with an HTML "Missing Key" page** rather than a redirect (§4.11). Disqualified **twice over**: it needs a key *and* it is a live external call (§2.3.2). And population is barred as a denominator here anyway (§2.3.8) |
| **`federalregister.gov` full-text URLs** | the authoritative text of the GTO | The API's own `raw_text_url`, `full_text_xml_url` and `body_html_url` all return a **bot-wall CAPTCHA page at HTTP 200**, byte-identical at 10,596 bytes (§4.5). The metadata API works; its own content links do not. The order text is read from **govinfo.gov** instead |
| **FinCEN SAR Stats** | a published sub-state series that could anchor the generator | It is a client-side dashboard with **no downloadable series**; four plausible data paths return 404 (§4.12). There is **no public sub-state SAR or alert series in the United States**, which is precisely why the numerator here is generated |
| **A published US ATM register** | the terminal-basis anchor | **None exists.** The FDIC location endpoint returns zero records for any ATM service type and 404s an `/atms` path. The terminal basis is therefore a declared stand-in on the branch estate, labelled (§2.5) |
| **A published merchant-location register** | the merchant-basis anchor | None exists in the public domain. That lane renders **empty with its citation** |
| **FDIC `DEPSUMBR` as the exposure denominator** | a real, published, per-branch dollar figure | Disqualified by measurement — head-office booking puts 11.96 % of the state in one ZIP (§3.3, §4.9) |
| **`@strata/processing`'s `hotspot()`** | it is the platform's own hotspot operation | It computes a Getis-Ord z over **raw point counts** in a hex grid. Using it would violate §2.3.7 in the first frame (§2.10 G5) |

---
## 4. Verify

*All probes run **2026-08-18**. Every response below is the literal output, pasted, not summarised. Traps
are numbered `T1…T15` and are cited from §3, §5 and §6.*

The seven-step probe is applied to each bound service: identity (`objectIdFieldName`, geometry type, wkid)
· count **and** ids · the real page size (ask above `maxRecordCount` and use what comes back) · whether
each field is actually populated · value shape · extent in EPSG:4326 · CORS posture probed **with an
`Origin` header**. The published instruments are retrieved and quoted. Every derived figure the recipe
prints is recomputed here from the responses above it.

### 4.1 The cell — 2020 ZIP Code Tabulation Areas, California

```
### PROBE  https://tigerweb.geo.census.gov/arcgis/rest/services/TIGERweb/tigerWMS_ACS2023/MapServer/2
### where = GEOID >= '90001' AND GEOID <= '96162'
-- 1. IDENTITY -------------------------------------------------
  {"name": "2020 Census ZIP Code Tabulation Areas", "type": "Feature Layer", "objectIdField": null,
   "geometryType": "esriGeometryPolygon", "maxRecordCount": 100000, "capabilities": "Map,Query,Data"}
  sr: 102100 | supportsPagination: True
  description: ZIP Code Tabulation Areas; 2020 Census - January 1, 2020 vintage
  copyrightText: Source: U.S. Census Bureau
  fields (17):
    OID  ZCTA5  GEOID  BASENAME  LSADC  NAME  MTFCC  ZCTA5CC  FUNCSTAT  AREALAND
    AREAWATER  STGEOMETRY  CENTLAT  CENTLON  INTPTLAT  INTPTLON  OBJECTID
-- 2. COUNT vs IDS ---------------------------------------------
  count : {"count": 1802}
  ids   : objectIdFieldName='OBJECTID' len=1802
-- 3. REAL PAGE SIZE (asked 50000) -----------------------------
  returned=1802  exceededTransferLimit=None
-- 4. FIELD POPULATION -----------------------------------------
  GEOID        non-null: {"count": 1802}
  ZCTA5        non-null: {"count": 1802}
  BASENAME     non-null: {"count": 1802}
  AREALAND     non-null: {"count": 1802}
  CENTLAT      non-null: {"count": 1802}
  CENTLON      non-null: {"count": 1802}
-- 5. VALUE SHAPE (3 rows) -------------------------------------
   {"GEOID": "91387", "ZCTA5": "91387", "BASENAME": "91387", "AREALAND": 138359139, "CENTLAT": "+34.3970702", "CENTLON": "-118.3706734"}
   {"GEOID": "93591", "ZCTA5": "93591", "BASENAME": "93591", "AREALAND": 192498077, "CENTLAT": "+34.5965930", "CENTLON": "-117.8095488"}
   {"GEOID": "90290", "ZCTA5": "90290", "BASENAME": "90290", "AREALAND": 48498335, "CENTLAT": "+34.0972636", "CENTLON": "-118.6125031"}
-- 6. EXTENT (outSR=4326) --------------------------------------
   {"xmin": -124.40959099982543, "ymin": 32.53418899967783, "xmax": -114.1312109996437,
    "ymax": 42.00950300018286, "spatialReference": {"wkid": 4326, "latestWkid": 4326}}
-- 7. CORS (Origin: http://localhost:8041) ----------------------
  GET  HTTP 200 | Access-Control-Allow-Origin: http://localhost:8041
  OPTIONS preflight HTTP 200 | NO Access-Control-Allow-Origin HEADER
```

> **T1 — the layer document says `objectIdField: null` and the query says `OBJECTID`.** The two disagree,
> and the query is the one that is true. Read `objectIdFieldName` from the **query response** and bind
> **read-only**; never take the OID from the layer document, and never assume `OBJECTID` because the
> column happens to exist. This is the directional half of the OID rule that bites when *consuming* a
> service somebody else published.

> **T4 — the layer has no state field, so the California subset is a string range on `GEOID`.** ZCTAs
> cross state lines and TIGERweb's ZCTA layer carries no `STATE`. `GEOID >= '90001' AND GEOID <= '96162'`
> selects the 900–961 prefix block, which is California, and returns 1,802. A `LIKE '9%'` would pull in
> Oregon, Washington, Hawaii and the military prefixes. **State the range in the build script; do not let
> it become folklore.**

> **T5 — a ZCTA is not a ZIP code, and the app must not say it is.** ZCTAs are areal approximations built
> from census blocks; USPS ZIP codes are delivery routes, some of which are single buildings or PO-box
> ranges with no area at all. The label in this app is *"ZIP Code Tabulation Area"* everywhere, and the
> popup says so. The join from the estate's ZIP field to a ZCTA is measured in §4.9 and it happens to be
> complete for this dataset — that is a **result**, not a rule.

**CORS, and it matters for the build path.** GET echoes the Origin, but the **`OPTIONS` preflight returns
200 with no `Access-Control-Allow-Origin` header** — so a simple GET succeeds from a browser while any
request carrying a custom header fails. The build script uses plain GETs; the running app calls nothing
(§2.3.2), so this constrains only the build.

### 4.2 The rule-geography carrier — TIGERweb Counties, California

```
### PROBE  https://tigerweb.geo.census.gov/arcgis/rest/services/TIGERweb/tigerWMS_ACS2023/MapServer/82
### where = STATE='06'
-- 1. IDENTITY -------------------------------------------------
  {"name": "Counties", "type": "Feature Layer", "objectIdField": null,
   "geometryType": "esriGeometryPolygon", "maxRecordCount": 100000, "capabilities": "Map,Query,Data"}
  sr: 102100 | supportsPagination: True
  description: Counties (or statistically equivalent entities); January 1, 2023 vintage
  copyrightText: Source: U.S. Census Bureau
  fields (19):
    MTFCC  OID  GEOID  STATE  COUNTY  COUNTYNS  BASENAME  NAME  LSADC  FUNCSTAT
    COUNTYCC  AREALAND  AREAWATER  OBJECTID  STGEOMETRY  CENTLAT  CENTLON  INTPTLAT  INTPTLON
-- 2. COUNT vs IDS ---------------------------------------------
  count : {"count": 58}
  ids   : objectIdFieldName='OBJECTID' len=58
-- 3. REAL PAGE SIZE (asked 50000) -----------------------------
  returned=58  exceededTransferLimit=None
-- 4. FIELD POPULATION -----------------------------------------
  GEOID        non-null: {"count": 58}
  BASENAME     non-null: {"count": 58}
  NAME         non-null: {"count": 58}
  STATE        non-null: {"count": 58}
  COUNTY       non-null: {"count": 58}
-- 5. VALUE SHAPE (3 rows) -------------------------------------
   {"GEOID": "06091", "BASENAME": "Sierra", "NAME": "Sierra County", "STATE": "06", "COUNTY": "091"}
   {"GEOID": "06067", "BASENAME": "Sacramento", "NAME": "Sacramento County", "STATE": "06", "COUNTY": "067"}
   {"GEOID": "06083", "BASENAME": "Santa Barbara", "NAME": "Santa Barbara County", "STATE": "06", "COUNTY": "083"}
-- 6. EXTENT (outSR=4326) --------------------------------------
   {"xmin": -124.482003000119, "ymin": 32.52950800017594, "xmax": -114.1312109996437,
    "ymax": 42.00950300018286, "spatialReference": {"wkid": 4326, "latestWkid": 4326}}
-- 7. CORS (Origin: http://localhost:8041) ----------------------
  GET  HTTP 200 | Access-Control-Allow-Origin: http://localhost:8041
  OPTIONS preflight HTTP 200 | NO Access-Control-Allow-Origin HEADER
```

> **T2 — same `objectIdField: null`, same rule as T1.** Also: the two layers are **different vintages** in
> the same service — the ZCTAs are *January 1, 2020* and the counties are *January 1, 2023*. Both are
> printed on screen, separately, because a reader who assumes one vintage for the whole map is wrong about
> half of it. **Bind by service + layer id and assert the layer's own `name` and `description` on every
> build**; TIGERweb serves many vintages simultaneously and the same layer id means different things in
> different ones.

### 4.3 The geometry download, and the WAF that answers 200

Asking for the 1,802 cell polygons at full precision fails — and it fails **as an HTTP 200 with an HTML
body**, which is the shape of failure that survives every check a builder normally runs:

```
### PROBE  .../tigerWMS_ACS2023/MapServer/2/query
### where = GEOID >= '90001' AND GEOID <= '96162'   returnGeometry=true  f=geojson  resultRecordCount=2000
  HTTP 200
  {"_raw": "<html><head><title>Request Rejected</title></head><body>The requested URL was rejected.
   Please consult with your administrator.<br><br>Your support ID is: 13427891559644154654</body></html>"}
```

The same query with **`geometryPrecision=5`** succeeds, and so do smaller pages:

```
### PROBE  same URL, varying format and page size, with geometryPrecision=5
  f=json     resultRecordCount=100   -> OK 100 features
  f=geojson  resultRecordCount=50    -> OK 50 features
  f=json     resultRecordCount=500   -> OK 500 features

### PROBE  full download, f=geojson, resultRecordCount=400, geometryPrecision=5
  offset 400
  offset 800
  offset 1200
  offset 1600
  offset 1802
  total: 1802     -> ca_zctas.geojson, 20,088,898 bytes
```

> **T3 — a WAF can reject a query with HTTP 200 and an HTML page, and a size limit can look like a server
> fault.** Nothing in the status code, the content type check most clients do, or the ArcGIS error
> envelope reveals this: the response is `200`, there is no `error` object, and `json.loads` throws on
> HTML. Two rules follow. **Parse before you trust the status**, and **always send `geometryPrecision`**
> on a bulk polygon pull — five decimal places is roughly a metre, which is far beyond what a ZCTA
> boundary means, and it turns a rejected request into a 20 MB one that works.

### 4.4 HIFCA — a rule geography with no file, no FIPS and no date

```
### PROBE  https://www.fincen.gov/hifca-regional-map
  HTTP 200  |  28,994 bytes  |  Content-Type: text/html; charset=UTF-8
  --- the page's only substantive content, transcribed ---
  Region                        Area Jurisdiction by Counties
  California Northern District  Monterey, Humboldt, Mendocino, Lake, Sonoma, Napa, Marin, Contra Costa,
                                San Francisco, San Mateo, Alameda, Santa Cruz, San Benito, Del Norte
  California Southern District  Los Angeles, Orange, Riverside, San Bernardino, San Luis Obispo,
                                Santa Barbara, Ventura
  Southwest Border              Arizona - All Counties
                                Texas - Counties Bordering, and adjacent to those bordering,
                                        the US and Mexico Boundary
  Chicago                       Cook, McHenry, Dupage, Lake, Will, Kane
  New York                      New York - All Counties / New Jersey - All Counties
  Puerto Rico                   Puerto Rico - All Areas / U.S. Virgin Isles - All Areas
  South Florida                 Broward, Miami-Dade, Indian River, Martin, Monroe, Okeechobee,
                                Palm Beach and St Lucie

### any four-digit year anywhere on the page?
  NONE
```

```
### PROBE  ArcGIS Online item search — is a HIFCA boundary published anywhere?
  q='HIFCA type:"Feature Service"'                                  -> total 0
  q='HIDTA "High Intensity Drug Trafficking" type:"Feature Service"' -> total 0
```

The county names are joined to FIPS, **state-scoped**, against the 58 rows from §4.2:

```
### HIFCA + RRE GTO county-name join against TIGERweb Counties (58 CA rows, STATE='06')
  HIFCA California Northern District: asked 14  matched 14  MISSING []
    Monterey=06053 Humboldt=06023 Mendocino=06045 Lake=06033 Sonoma=06097 Napa=06055 Marin=06041
    Contra Costa=06013 San Francisco=06075 San Mateo=06081 Alameda=06001 Santa Cruz=06087
    San Benito=06069 Del Norte=06015
  HIFCA California Southern District: asked 7  matched 7  MISSING []
    Los Angeles=06037 Orange=06059 Riverside=06065 San Bernardino=06071 San Luis Obispo=06079
    Santa Barbara=06083 Ventura=06111
  RRE GTO California counties: asked 5  matched 5  MISSING []
    Los Angeles=06037 Santa Clara=06085 San Diego=06073 San Francisco=06075 San Mateo=06081
  overlap Northern and Southern: []
  HIFCA CA counties total: 21 of 58
  server-side count for the 21 names: {"count": 21}
  RRE also HIFCA: ['Los Angeles', 'San Francisco', 'San Mateo'] | RRE not HIFCA: ['San Diego', 'Santa Clara']

### national name-collision check on the same layer
  US counties named 'Lake'          : 12
  US counties named 'Orange'        : 8
  US counties named 'Monterey'      : 1
  US counties named 'San Francisco' : 1
```

> **T6 — a published designation can be a table of bare county names with no date, no version, no FIPS
> and no boundary file, and the names collide nationally.** Twelve US counties are named *Lake*, and the
> same FinCEN table uses the word twice — once meaning Lake County, California and once, under *Chicago*,
> meaning Lake County, Illinois. Any join must be **state-scoped**, the derived polygons must be labelled
> as **derived** rather than published, and the layer's popup must carry the sentence *"designated · no
> publication date"* because there is no date to carry instead. A designation with no date cannot be shown
> as current and cannot be shown as stale; it can only be shown as undated, and that is what the app does.

### 4.5 The Southwest Border MSB GTO — retrieved, quoted, and enjoined in California

The Federal Register metadata API answers cleanly:

```
### PROBE  https://www.federalregister.gov/api/v1/documents.json
###        conditions[term]=geographic targeting order
###        conditions[agencies][]=financial-crimes-enforcement-network  order=newest
  HTTP 200  |  count 36
   2026-08-11  2026-16365  Geographic Targeting Order ... Certain Financial Institutions [in Minnesota]
   2026-03-10  2026-04641  Geographic Targeting Order ... Certain Money Services Businesses Along the
                           Southwest Border
   2026-01-13  2026-00449  Geographic Targeting Order ... Certain Financial Institutions in Minnesota
   2025-09-10  2025-17371  Geographic Targeting Order ... Certain Money Services Businesses ...
   2025-03-14  2025-04099  Issuance of a Geographic Targeting Order ...

### PROBE  https://www.federalregister.gov/api/v1/documents/2026-04641.json
  title           : Geographic Targeting Order Imposing Recordkeeping and Reporting Requirements on
                    Certain Money Services Businesses Along the Southwest Border
  publication_date: 2026-03-10
  effective_on    : 2026-03-07
  dates           : Effective date: This action takes effect March 7, 2026.
  action          : Order.
  citation        : 91 FR 11456      start_page 11456   end_page 11457
```

Its own content links do not:

```
### PROBE  the three full-text URLs the API itself returns
  https://www.federalregister.gov/documents/full_text/text/2026/03/10/2026-04641.txt  -> HTTP 200, 10596 bytes
  https://www.federalregister.gov/documents/full_text/xml/2026/03/10/2026-04641.xml   -> HTTP 200, 10596 bytes
  https://www.federalregister.gov/documents/full_text/html/2026/03/10/2026-04641.html -> HTTP 200, 10596 bytes
  all three bodies identical:
    <!DOCTYPE html> ... <title>Federal Register :: Request Access</title> ...
    "Due to aggressive automated scraping of FederalRegister.gov and eCFR.gov, programmatic access to
     these sites is limited to access to our extensive developer APIs."
    "Your request has been flagged as potentially automated ... complete the CAPTCHA (bot test) below"
```

> **T12 — an API can hand you content URLs that its own bot wall then refuses, at HTTP 200.** The
> `raw_text_url` / `full_text_xml_url` / `body_html_url` fields in the Federal Register API response are
> the documented way to fetch a document's text, and all three return a CAPTCHA page — byte-identical at
> 10,596 bytes — while the metadata request that produced them succeeds. Use the API for metadata and
> **govinfo.gov for the text**; and check the *body*, not the status.

The text, from govinfo:

```
### PROBE  https://www.govinfo.gov/content/pkg/FR-2026-03-10/html/2026-04641.htm
  HTTP 200  |  13,398 bytes  |  Content-Type: text/html
  (the PDF at .../pdf/2026-04641.pdf is also HTTP 200, 210,381 bytes)

  --- quoted verbatim ---
  "3. For purposes of this Order, a ``Covered Geographic Area'' means:
   a. The following counties in Arizona: i. Maricopa ... ii. Pima ... iii. Santa Cruz ... iv. Yuma ...
   b. The following counties in Texas: i. Cameron; ii. El Paso; iii. Hidalgo; iv. Maverick; v. Webb; \7\
   b. The following counties in New Mexico: i. Bernalillo; ii. Dona Ana; iii. San Juan;
   c. The following ZIP Codes in California:
      i. 92231, 92249, 92281, and 92283 (Imperial County, California); and
      ii. 91910, 92101, 92113, 92117, 92126, 92154, and 92173 (San Diego County, California).\8\"

  "\8\ As of this date, the government is enjoined from applying the Geographic Targeting Order of
   March 14, 2025, to MSBs in Imperial County and San Diego County. Thus, until that injunction is
   lifted, MSBs in these counties are exempt from the definition of Covered Businesses for purposes
   of the requirements of this Order."

  "C. Order Period
   The terms of this Order are effective beginning March 7, 2026 and ending on September 2, 2026."

  "2. ... a ``Covered Transaction'' means each deposit, withdrawal, exchange of currency or other
   payment or transfer ... which involves a transaction in currency, of $1,000 or more, but not more
   than $10,000."
```

The eleven California ZIP codes resolve, and each sits wholly inside the county the order names:

```
### PROBE  .../tigerWMS_ACS2023/MapServer/2  — the 11 California GTO ZIP codes
### where = GEOID IN ('92231','92249','92281','92283','91910','92101','92113','92117','92126','92154','92173')
  asked : 11 GTO ZIP codes
  found : 11 ZCTAs
  MISSING: []
    {"GEOID": "91910", "BASENAME": "91910", "AREALAND": 32599369,  "CENTLAT": "+32.6365377", "CENTLON": "-117.0629810"}
    {"GEOID": "92101", "BASENAME": "92101", "AREALAND": 13943616,  "CENTLAT": "+32.7161671", "CENTLON": "-117.1858873"}
    {"GEOID": "92113", "BASENAME": "92113", "AREALAND": 11682145,  "CENTLAT": "+32.6959276", "CENTLON": "-117.1201583"}
    {"GEOID": "92117", "BASENAME": "92117", "AREALAND": 22540529,  "CENTLAT": "+32.8248932", "CENTLON": "-117.1997139"}
    {"GEOID": "92126", "BASENAME": "92126", "AREALAND": 30008699,  "CENTLAT": "+32.9119903", "CENTLON": "-117.1434214"}
    {"GEOID": "92154", "BASENAME": "92154", "AREALAND": 133401461, "CENTLAT": "+32.5779484", "CENTLON": "-116.9663022"}
    {"GEOID": "92173", "BASENAME": "92173", "AREALAND": 7450579,   "CENTLAT": "+32.5555802", "CENTLON": "-117.0511954"}
    {"GEOID": "92231", "BASENAME": "92231", "AREALAND": 177549830, "CENTLAT": "+32.6876362", "CENTLON": "-115.5643729"}
    {"GEOID": "92249", "BASENAME": "92249", "AREALAND": 51441957,  "CENTLAT": "+32.7260677", "CENTLON": "-115.4821502"}
    {"GEOID": "92281", "BASENAME": "92281", "AREALAND": 34175871,  "CENTLAT": "+33.0503434", "CENTLON": "-115.6126511"}
    {"GEOID": "92283", "BASENAME": "92283", "AREALAND": 860119551, "CENTLAT": "+32.8373952", "CENTLON": "-114.7944352"}

### MEASURED — the GTO ZIP footprint against its own named counties
  92231  named Imperial    share 100.00%   also: -
  92249  named Imperial    share 100.00%   also: -
  92281  named Imperial    share 100.00%   also: -
  92283  named Imperial    share 100.00%   also: -
  91910  named San Diego   share 100.00%   also: -
  92101  named San Diego   share 100.00%   also: -
  92113  named San Diego   share 100.00%   also: -
  92117  named San Diego   share 100.00%   also: -
  92126  named San Diego   share 100.00%   also: -
  92154  named San Diego   share 100.00%   also: -
  92173  named San Diego   share 100.00%   also: -
  GTO footprint: 11 ZCTAs, 0.313% of California's mapped area
```

> **T13 — a rule geography can be in force and suspended at the same time, and the suspension is in a
> footnote.** The order is effective 2026-03-07 to 2026-09-02 and names eleven California ZIP codes — and
> footnote 8 records that the government is **enjoined** from applying it to money services businesses in
> the only two California counties it covers. A layer that drew the eleven ZIPs as *in force* would be
> wrong about California specifically, and the error would be invisible: the boundary, the citation and
> the window are all correct. **`status` is a first-class field on every rule row, and it is read from the
> instrument's own text, not inferred from its dates.**

### 4.6 The residential-real-estate GTO — lapsed, unrenewable from public sources, and its rule vacated

```
### PROBE  https://www.fincen.gov/system/files/2025-10/RRE-GTO-FAQs.pdf
  HTTP 200  |  311,918 bytes  |  application/pdf  |  4 pages
  --- quoted verbatim ---
  "FREQUENTLY ASKED QUESTIONS   Issued: October 9, 2025
   Subject: Geographic Targeting Orders Involving Certain Real Estate Transactions
   Effective beginning on October 10, 2025, FinCEN renewed Geographic Targeting Orders (GTOs) requiring
   Covered Businesses to collect and report information about certain residential real estate
   transactions in the following jurisdictions: (1) The California counties of Los Angeles, Santa Clara,
   San Diego, San Francisco, and San Mateo; (2) The Colorado counties of ... (14) The District of
   Columbia."
```

```
### PROBE  is there a renewal? — the same URL pattern, month by month
  https://www.fincen.gov/system/files/2026-03/RRE-GTO-FAQs.pdf  -> 404
  https://www.fincen.gov/system/files/2026-04/RRE-GTO-FAQs.pdf  -> 404
  https://www.fincen.gov/system/files/2026-05/RRE-GTO-FAQs.pdf  -> 404
  https://www.fincen.gov/system/files/2026-06/RRE-GTO-FAQs.pdf  -> 404
  https://www.fincen.gov/system/files/2026-07/RRE-GTO-FAQs.pdf  -> 404
  https://www.fincen.gov/system/files/2026-08/RRE-GTO-FAQs.pdf  -> 404

### PROBE  the Federal Register — are RRE GTOs published there at all?
  conditions[term]=residential real estate, agency=fincen, newest first:
   2026-08-14  2026-16576  Beneficial Ownership Information Reporting Requirement Revision
   2024-08-29  2024-19198  Anti-Money Laundering Regulations for Residential Real Estate Transfers
  -> the county-list GTOs do NOT appear; they are issued as orders on fincen.gov, not in the FR.

### PROBE  https://www.fincen.gov/residential-real-estate-reporting
  HTTP 404 with three different User-Agents (Mozilla/5.0, curl/8.4.0, none)

### PROBE  https://www.fincen.gov/rre
  HTTP 200  |  61,964 bytes
  --- quoted verbatim, the page's own alert ---
  "ALERT: On March 19, 2026, the U.S. District Court for the Eastern District of Texas issued an order
   vacating the Residential Real Estate Rule. The Financial Crimes Enforcement Network (FinCEN), in
   conjunction with the Department of Justice, has appealed the decision. While the court's order
   remains in force, reporting persons are not required to file Real Estate Reports with FinCEN and are
   not subject to liability if they fail to do so."
```

> **T14 — rule geography lapses silently, and the only public statement of its footprint can be a PDF
> whose URL encodes the month it was written.** The last retrievable residential-real-estate GTO FAQ is
> dated 9 October 2025, effective 10 October 2025; the statutory ceiling on a GTO is 180 days, which puts
> the outside edge of that order at **8 April 2026**. No renewal is retrievable at the predictable URL, the
> orders are not published in the Federal Register, FinCEN's own landing page for the topic 404s, and the
> page that does load describes the **nationwide Residential Real Estate Rule** — a different instrument —
> and reports that a federal court **vacated it on 19 March 2026**, with an appeal pending. **Do not
> conflate the county-list GTOs with the nationwide rule.** The app's `rule-gto-rre` layer therefore ships
> with `status: "STATUS NOT ESTABLISHED"` and its last known window, is **off by default**, and cannot
> scope the queue without a confirmation that names the date. That is the whole argument for §2.6: a
> boundary a supervisor drew is only meaningful with the date attached.

### 4.7 Do California ZCTAs nest inside counties? — measured, and the answer decides the grain

Computed locally from the 1,802 cell polygons (§4.3) and the 58 county polygons (§4.2), by area of
intersection, with a 0.1 % noise floor to discount slivers:

```
### MEASURED — do California ZCTAs nest inside counties?
  ZCTAs tested                       : 1802
  wholly inside one county           : 1637
  STRADDLING two or more counties    : 165  (9.16%)
  matching no county at all          : 0
   e.g. 93252 -> Ventura 66.1%, Kern 18.0%, Santa Barbara 9.8%, San Luis Obispo 6.1%
   e.g. 95223 -> Alpine 81.0%, Calaveras 17.3%, Tuolumne 1.8%
   e.g. 96076 -> Trinity 38.8%, Tehama 33.6%, Shasta 27.6%
   e.g. 95329 -> Tuolumne 48.3%, Stanislaus 36.0%, Mariposa 15.7%
   e.g. 93620 -> Merced 75.7%, Fresno 24.1%, Madera 0.2%

### MEASURED — the HIFCA share of the cell set
  ZCTAs wholly inside a HIFCA county : 963  (53.4%)
  ZCTAs partly inside                : 29
  ZCTAs wholly outside               : 810
```

> **T7 — ZIP-grain geography does not roll up to counties, and one cell in eleven proves it.** 165 of
> 1,802 California ZCTAs straddle a county line; one straddles four counties, with its largest share only
> 66 %. Three consequences the app obeys: **no county rate is offered** (§2.5); the county-level rule
> designations are applied to a cell as a **share**, not a boolean, and a cell that is 66 % inside a HIFCA
> is labelled as such rather than flagged; and any figure quoted "by county" would need an allocation rule
> that this recipe does not invent.

### 4.8 The estate — FDIC full-service offices, California

```
### PROBE  https://api.fdic.gov/banks/locations?filters=STALP:CA&limit=10000
  HTTP 200  |  1,941,117 bytes  |  Access-Control-Allow-Origin: *
  meta: {"total": 5550,
         "parameters": {"filters": "STALP:CA",
                        "fields": "NAME,UNINUM,CERT,ADDRESS,CITY,COUNTY,STALP,ZIP,SERVTYPE,
                                   SERVTYPE_DESC,LATITUDE,LONGITUDE,ESTYMD", "limit": "10000"},
         "index": {"name": "locations_20260814090007", "createTimestamp": "2026-08-14T11:41:58Z"}}
  rows returned: 5550
  SERVTYPE: {'11': 5217, '12': 167, '24': 77, '23': 23, '27': 19, '21': 17, '30': 15, '29': 8,
             '13': 5, '99': 1, '28': 1}
  full-service physical (11/12): 5384
  rows missing coordinates: 0
  distinct 5-digit ZIPs on the full-service estate: 1056
  sample row: {"ZIP": "95202", "LONGITUDE": -121.287809964869, "NAME": "Bank of Stockton",
               "UNINUM": 1012, "SERVTYPE": 11, "SERVTYPE_DESC": "Full Service - Brick and Mortar",
               "CITY": "Stockton", "ADDRESS": "301 E Miner Ave", "CERT": "1536", "STALP": "CA",
               "LATITUDE": 37.9567550113223, "ESTYMD": "08/12/1867", "COUNTY": "San Joaquin", "ID": "1012"}

### PROBE  CORS with an Origin header
  OPTIONS https://api.fdic.gov/banks/locations  -> HTTP 204 | Access-Control-Allow-Origin: *

### MEASURED — the estate against the HIFCA designation
  distinct FDIC COUNTY strings                   : 56
  HIFCA county names absent from the COUNTY column: []
  branches in the 21 HIFCA California counties   : 3686 of 5384  (68.5%)
  branches in the 11 SWB MSB GTO ZIP codes       : 64
```

> **T8 — group on the numeric `SERVTYPE`, never on `SERVTYPE_DESC`.** The description column carries 13
> distinct strings for 11 numeric codes, differing only in case (`'FULL SERVICE - BRICK AND MORTAR'`
> against `'Full Service - Brick and Mortar'`). A `GROUP BY` on the text splits one class into two and the
> counts silently stop adding up. Only **5,384 of 5,550** offices are full-service physical (codes 11 and
> 12); the rest are loan-production, administrative, trust and *home banking* offices, and including them
> inflates the estate by 3 %.

> **T9 — the documented BankFind host has moved.** `banks.data.fdic.gov/api/locations` answers **HTTP
> 301** to `api.fdic.gov/banks/…`; a client that does not follow redirects gets the bare body *"Moved
> Permanently"* and no data. `limit` is hard-capped at 10,000 with a clean
> `{"status":400,"code":"validate:too_big"}` — California's 5,550 fit in one page, the national 78,090 do
> not.

> **T15 — 68.5 % of the estate is inside a HIFCA county, which is the empirical form of "if everybody is
> high-risk, the distinction loses any value."** Two-thirds of the offices, 53.4 % of the cells and 21 of
> 58 counties. A designation that covers most of the estate cannot order a queue; it can only scope one,
> with its citation attached. This is the measured basis for §2.6's rule that rule geography **scopes but
> never scores**.

### 4.9 Why deposits cannot be the denominator — and how much of the cell set has no branch at all

```
### PROBE  https://api.fdic.gov/banks/sod?filters=STALPBR:CA AND YEAR:2025&limit=10000
  HTTP 200  |  1,275,461 bytes  |  Access-Control-Allow-Origin: *
  meta: {"total": 5491, "index": {"name": "sod_1786710911273", "createTimestamp": "2026-08-14T12:..."}}
  rows: 5491
  BRSERTYP: {'11': 5237, '12': 180, '23': 23, '21': 17, '30': 16, '13': 10, '29': 8}
  full-service physical: 5417
  SUM(DEPSUMBR) full-service physical: 1765441654 $thousands = $1765.442 bn
  distinct branch ZIPs: 1057
  branches with DEPSUMBR <= 0: 14
  sample row: {"STALPBR": "CA", "YEAR": 2025, "ZIPBR": "90212", "DEPSUMBR": 492714, "BRSERTYP": 11,
               "CERT": 11063, "SIMS_LATITUDE": 34.0604719957618, "CNTYNAMB": "Los Angeles",
               "BRNUM": 1031, "SIMS_LONGITUDE": -118.398727028816, "ID": "2025_11063_1031"}

### MEASURED — why published branch deposits cannot be the exposure denominator
  California full-service branch records (SOD, 30 June 2025): 5417
  total branch deposits                                     : $1,765.442 bn
  largest single ZIP 94104 (San Francisco financial district): $211.103 bn = 11.96% of the state
     ...held in 20 branches = 0.369% of the estate
  top 10 ZIPs by deposits : 26.62% of deposits,  2.88% of branches
  top 10 ZIPs by branches :  4.47% of branches, 17.04% of deposits
  ratio of the two concentrations (top 10, deposits vs branches): 9.2x

### MEASURED — ZIP-to-ZCTA join on the California full-service estate
  distinct branch ZIPs   : 1056
  matched to a 2020 ZCTA : 1056
  NO ZCTA exists         : 0
  branches in those ZIPs : 0 of 5384 (0.00%)

### MEASURED — cell coverage of the estate
  distinct ZIPs holding a branch : 1057 of 1,802 California ZCTAs = 58.7%
  ZCTAs with NO branch at all    : 745  (41.3%)
```

> **T10 — a published dollar figure attached to a location need not have been earned there.** Branch
> deposits are booked to the office where the relationship sits, so one San Francisco ZIP holds **11.96 %
> of California's branch deposits in 0.369 % of its branches** — a 32× over-representation, and the top-ten
> concentration by deposits is **9.2×** the top-ten concentration by branches. Any rate normalised on
> deposits would make the financial district the safest place in the state. **Check a candidate
> denominator's own concentration against the thing it is meant to normalise, before adopting it.**

> **T11 — one agency can publish two registers of the same estate that disagree.** `locations` (index
> 2026-08-14) reports 5,550 offices / 5,384 full-service physical; SOD 2025 (as of 30 June 2025) reports
> 5,491 branch records / 5,417 full-service physical. Different collection, different as-of, different
> inclusion rule. **Never mix them in one figure** — the current reading comes from `locations`, any series
> comes from SOD, and each is captioned.

The two measured results at the end of that block are load-bearing for the design rather than for the
build. The ZIP→ZCTA join is **complete** — all 1,056 branch ZIPs on the `locations` register resolve to a
2020 ZCTA, which is a result and not a guarantee (T5) — and **745 of 1,802 cells (41.3 %) hold no bank
office at all**, which is why `no exposure recorded` is a first-class visible state on the default basis
and not an edge case (§2.5).

*(The two registers differ by one ZIP — 1,056 from `locations`, 1,057 from SOD — which is T11 in miniature.
The cell-coverage figure above is taken from SOD because it is the register that carries the branch
series; the join test is run on `locations` because that is the register the app seeds from. Both are
captioned wherever either number appears.)*

### 4.10 There is no public register of US ATMs or card terminals

```
### PROBE  https://api.fdic.gov/banks/locations?filters=SERVTYPE_DESC:*ATM*
  {"total": 0}      -- nationally, not just California
### PROBE  https://api.fdic.gov/banks/atms
  HTTP 404
```

Zero FDIC location records nationally carry a service type mentioning an ATM, and there is no ATM
endpoint. The **acquiring terminal** basis therefore has no published spatial anchor and is seeded on the
branch estate **as a declared stand-in, labelled on screen** (§2.5); it is never presented as a terminal
register.

### 4.11 The Census ACS API — key-gated, and its failure mode has changed

```
### PROBE  https://api.census.gov/data/2023/acs/acs5?get=NAME,B01003_001E&for=zip%20code%20tabulation%20area:*
  HTTP 200  |  8,531 bytes
  <html style="font-size: 14px;">
  <head>
      <title>Missing Key</title>
  ...
```

> **The gate now answers HTTP 200 with an HTML page rather than a 302.** A client that checks the status
> code and parses JSON gets a throw; a client that checks the status code and stores the body gets an HTML
> file named `.json`. Disqualified twice over for this category — it needs a key **and** it is a live
> external call (§2.3.2) — and population is barred as a denominator here in any case (§2.3.8). The
> on-prem substitute, if a population figure were ever wanted for something else, is the ACS summary-file
> bulk data at `www2.census.gov`, which is open.

### 4.12 There is no public sub-state SAR or alert series

```
### PROBE  https://www.fincen.gov/reports/sar-stats
  HTTP 200 | 27,349 bytes — a client-side dashboard. The page's only substantive line:
  "Historical metrics by industry are available via the Filing Trend Data tab."
  No series, no table, no CSV in the HTML.

### PROBE  the plausible data paths
  https://www.fincen.gov/reports/sar-stats/sar-stats-data                        -> 404
  https://www.fincen.gov/sites/default/files/shared/SARStats_Filing_Trend_Data.csv -> 404
  https://api.fincen.gov/sar                                                     -> 404
  https://www.fincen.gov/reports/sar-stats/csv                                   -> 404
```

This is the confirmation behind §3's opening claim: **there is no public alert or SAR series below the
state level in the United States**, which is why the numerator in this app is generated and why the
extract contract (§3.4) is the real deliverable rather than a data-sourcing exercise.

### 4.13 On-prem viability — the bulk paths

```
### PROBE  HEAD on the bulk boundary files
  https://www2.census.gov/geo/tiger/TIGER2023/ZCTA520/tl_2023_us_zcta520.zip
    HTTP 200 | Content-Length: 528,313,293
  https://www2.census.gov/geo/tiger/TIGER2023/COUNTY/tl_2023_us_county.zip
    HTTP 200 | Content-Length: 83,451,409
```

| Object | Path inside the perimeter | Verdict |
|---|---|---|
| ZCTA cells | the TIGERweb query, paged with `geometryPrecision=5` (§4.3), or the 528 MB national ZIP | ✅ — 20 MB for California, on disk |
| Counties | the TIGERweb query, or the 83 MB national ZIP | ✅ |
| FDIC estate + SOD | one JSON request each, CORS `*`, no key | ✅ |
| The three rule layers | transcribed from the published instrument at build time | ✅ — they are text |
| Census ACS API | — | ⛔ key + live call (§4.11) |
| `federalregister.gov` full text | — | ⛔ bot wall (T12); use govinfo |

Everything the app needs is on disk before it runs. **The running app makes no external call except for
basemap tiles**, which is the deployment this whole category exists for (§5.10).

### 4.14 What the app asserts on every build

These are re-checked by the build script and fail it, rather than being trusted from this file:

- `tigerWMS_ACS2023/MapServer/2` has `name == "2020 Census ZIP Code Tabulation Areas"` and a description
  containing `January 1, 2020 vintage`, and the California range returns **1,802** (T2, T4).
- `tigerWMS_ACS2023/MapServer/82` has `name == "Counties"` and a description containing
  `January 1, 2023 vintage`, and `STATE='06'` returns **58**.
- `objectIdFieldName` is read from each **query response**, not from the layer document (T1, T2).
- Every bulk polygon pull carries `geometryPrecision=5`, and every response is **parsed** before its status
  is trusted (T3).
- The FDIC response's `meta.index.name` is recorded into the app's provenance block, and the full-service
  subset is taken on the **numeric** `SERVTYPE` (T8).
- All 21 HIFCA county names and all 5 RRE county names resolve against `STATE='06'` — a miss fails the
  build rather than silently dropping a designation (T6).
- All 11 GTO ZIP codes resolve to a ZCTA — a miss fails the build (T5).
- Every rule row carries a non-empty `authority`, `citation`, `effective_from`, `effective_to` and
  `status`; a row missing any of the five is **not written** (§2.6).

---
## 5. Build steps

**Path: the house vanilla pattern** — `index.html` + a DOM-free domain module + `layers.mjs` + a
zero-dependency `server.mjs`, MapLibre from a CDN vendored locally, no bundler and no API key, per
[`building-apps.md`](strata/docs/guide/building-apps.md) §1. The `AppLayout` in §2.7 ships alongside as
`app-layout.json`, the declarative record of the same design, validated against `@strata/schema`.

**Why this path and not the React `<StrataApp>` path**, stated so the two can be reconciled later: this app
needs four things the React path cannot give it today without more glue than the app itself — **rows** in
its data sources (§2.10 G10), a **map that emits** (G1), a **queue that honours an inbound selection**
(G2), and a **sketch gesture with both ends connected** (G3). Three of the four are app-local code either
way. When `strata/packages/*` is installed and built, render `app-layout.json` with `alert-queue` merged in
via `mergeRegistry`, the G1 bridge passed through `StrataApp.context`, and the app's own `ActionBus` passed
as `<StrataApp bus={bus}>` so the sketch subscription has somewhere to live; the layout is authored so that
path works unchanged.

**5.1 — Scaffold.** `/new-app` with the §2.1 silhouette and the §2.9 `ThemeSpec`. One page,
`type:"fixed"`, two nested splitters. Confirm a clean build before any data is bound.

**5.2 — Pull the public lane, at build time, into the app folder.** A committed script, so the fetch is
reproducible and the running app never calls out:

1. `tigerWMS_ACS2023/MapServer/2`, `where=GEOID >= '90001' AND GEOID <= '96162'`, `outSR=4326`,
   `f=geojson`, **`geometryPrecision=5`**, paged at 400 → `data/ca_zctas.geojson`. **Assert the layer's
   `name` is `2020 Census ZIP Code Tabulation Areas`, its description contains `January 1, 2020 vintage`,
   and the count is 1,802 before writing** (T2, T4). Read `objectIdFieldName` from the query response and
   record it; do not assume it (T1). **Parse every page before trusting its status** — a WAF rejection
   arrives as HTTP 200 with HTML (T3).
2. `tigerWMS_ACS2023/MapServer/82`, `where=STATE='06'`, same treatment → `data/ca_counties.geojson`.
   Assert `name == "Counties"`, `January 1, 2023 vintage`, count 58.
3. `api.fdic.gov/banks/locations?filters=STALP:CA&limit=10000` → `data/fdic_ca.json`. Keep only
   **numeric** `SERVTYPE` 11 and 12 (T8), assert 5,384, assert zero rows missing coordinates, and record
   `meta.index.name` into the app's provenance block.
4. Transcribe the three rule instruments into `data/rule_geography.json`, each row carrying `authority`,
   `citation`, `effective_from`, `effective_to`, `status` and its member FIPS or ZCTA list (§3.2). Join the
   county names **state-scoped** and fail the build on any miss (T6). The instruments are quoted in §4.4–
   §4.6; the transcription is a literal copy, not a paraphrase, and the citation string in the data is the
   one a reader can look up.

**5.3 — Generate the extract.** A build-time script, seeded and committed, so the numbers reproduce
exactly:

1. `random.Random(20260818)`. Record the seed in the app's provenance block and in every export.
2. For each of the three location bases, build the **cell weights**: `branch` and `terminal` from the
   count of full-service offices per ZCTA (T5 join, §4.9); `merchant` is **empty by construction** and the
   generator writes zero rows for it (§2.5).
3. Draw the **exposure denominator** first, not the alerts: `transactions[cell]` lognormal about a per-office
   mean, so a cell with no office gets **zero** and lands in `no exposure recorded` — 745 cells on the
   branch basis (§4.9). Exposure is a property of the cell, and the alerts are drawn *from* it.
4. Draw the **alerts** from the same pass: `alerts[cell] ~ Poisson(book_rate × transactions[cell] × lift[cell])`,
   where `lift` is 1.0 for most cells and departs from it for a stated handful, so the four quadrants of
   the §2.4 cross are all reachable. Statewide magnitude is scaled to the published California
   BSA-report-subject count and card-compromise share (§3.3) — **published figures, never geometry**.
   Positions are jittered inside the cell and **never snapped to a real office**.
5. Draw **dispositions** from a per-cell escalation propensity **independent of `lift`**, so that a cell can
   be high-alert/low-escalation (the tuning artefact) and low-alert/high-escalation (under-monitored).
   Book-wide escalation is set to a stated illustrative 11 %.
6. Write `location_basis` on **every** row. Write `cell_geoid` on every row that resolves, and leave it
   null on the stated fraction that does not — those rows are **carried, counted and never assigned to a
   neighbour** (§2.4 step 1).

**5.4 — Compute the reading, at build time, from the same module the app uses.** No Turf at runtime.

1. Place alerts in cells with `pointsWithin` / `spatialJoin` from `@strata/processing`.
2. `book_rate = Σ alerts ÷ Σ transactions` per (basis, window).
3. Per cell: `cell_rate_per_1000`, the two one-sided binomial tails, `testable` (exposure ≥ the 500-transaction
   floor), then **Benjamini–Hochberg within each tail family** over the testable cells → `exceed_q`,
   `deficit_q`, `cell_verdict` ∈ `above | at | below | nodata`, and the `too_little` boolean that drives the
   purple outline (§2.5).
4. **Rate-based Gi\***, written here rather than taken from the platform: build queen-contiguity neighbours
   from `ca_zctas.geojson`, and compute the z on the **rate** surface. **Do not call
   `@strata/processing`'s `hotspot()`** — it computes a Getis-Ord z over raw point counts in a hex grid and
   would violate §2.3.7 in the first frame (§2.10 G5). `hexbinDensity` is barred for the same reason.
5. Dissolve contiguous cells with `gi_z ≥ 1.96` into the optional **cluster outline** layer.
6. Write `data/reading.json` — one row per (cell × basis × window) — beside the geometry. **Do not
   duplicate the geometry per row**: 1,802 polygons joined in memory by `GEOID` is the whole reason this
   app is small.

**5.5 — The map spec.** `layers.json`, genuine ESRI Web Map JSON, EPSG:4326, keyless basemap: OSM Gray
(VersaTiles, catalog id `vt-gray`) authored as a `VectorTileLayer` + `styleUrl`.
Six operational layers: `cells` (the ZCTA polygons, `layerType: "GeoJSON"`), `alerts` (the generated
points), `estate` (the FDIC offices, off by default), and the three rule layers `rule-hifca`,
`rule-gto-msb`, `rule-gto-rre` — the last **off by default** because its status is not established
(§2.6).

**5.6 — Symbology.** `/symbology`, genuine ESRI `drawingInfo`:

- `cells`: a `uniqueValue` renderer on **`cell_verdict`** with the four §2.9 fills at **alpha 40/255**, and
  a **2 px `#7E5BB0` outline** on the `too_little` sub-state. **Do not author a hatch and do not author a
  dashed polygon outline** — non-solid fill styles compile to solid, and a fill symbol's `outline.style`
  is ignored entirely (§2.10 G6).
- `alerts`: one `esriSMSCircle`, 7 px, one neutral colour. **No colour ramp, no size ramp, no clustering**
  (§2.9, §2.3.7). Never `esriSMSPath`.
- the three rule layers: `esriSFS` with a **fully transparent fill** and a 2 px `#3D8FBF` outline. A
  `LAPSED` or `STATUS NOT ESTABLISHED` layer drops to 50 % outline opacity and its legend row carries the
  word.

**5.7 — Assemble the shell, and feed it.** Build §2.1 exactly: header (title · three window buttons ·
three basis buttons · as-of · Export · theme), persistent notice `card`, the outer `v` splitter, the inner
`h` splitter (map section with the floating rate card and the status bar · the *Why it fired* panel), and
the queue panel below with its sketch button, quick filters and date range. The queue opens at 420 px,
clamps 220–720, and resizes from the pointer **and** the arrow keys. Nothing is `resizable:false`.

The app owns its rows (§2.10 G10): it loads `reading.json` and the generated alerts, filters by the current
`{window, basis, range, quickFilters, footprint}` state — **one composed `definitionExpression`**, because
bus filters do not stack (§2.10 G9) — joins to the 1,802 polygons by `GEOID`, writes `cell_verdict` and the
reading's fields onto the features, and hands the same filtered rows to the queue, the detail pane, the
siblings table and the rate card. **One derivation, one set of numbers** — the map and the queue cannot
disagree because they read the same array.

**The rate card is written as one object.** All six of its children are produced by a single function from
one cell reading, in one render pass. When the selected cell's verdict is `nodata`, that function returns a
**single sentence** and the card renders only that sentence — no rate, no numerator, no escalation figure,
no method line. There is no code path in which a numerator reaches the screen without its denominator; §6
asserts it.

**5.8 — Wire.** Author the twelve connections in §2.8 and no others: every trigger used there is one a
shipped widget genuinely emits (§2.10 G2), and adding a wire on `export` or on `sketchComplete` would look
correct and never fire (§2.10 G3, G4). Then build the three bridges the core does not give away, each in
one place:

- **G1 — the map emits.** Pass `onFeatureSelect` through `StrataApp.context` (or call `bus.emit` directly
  on the vanilla path) tagged `source: "the-map"`.
- **G2/§2.11 — the queue honours.** `alert-queue` subscribes to `featureSelect`/`rowSelect` and scopes,
  scrolls and highlights.
- **G3 — the sketch gesture.** Pass `onChange` to the `draw` widget, emit `sketchComplete` tagged with the
  widget id on the app's own bus, and subscribe to it to run the point-in-polygon scope. **The rate card
  greys out while a footprint is in force** and says why (§2.2).

Confirm the signature loop first and on its own, **both ways**: row → the map flies, rings the cell and
fills the card; cell → the queue scopes and scrolls; second click on either → released.

**5.9 — The case pack.** The composed PDF for one alert or one footprint, and the queue CSV. **Every export
carries**, without exception: the window, the location basis, the book rate, the cell's numerator and
denominator, the verdict and its `q`, the Gi\* z, the **method block** (test, floor, α/q, correction, cell
vintage), the rule-geography rows in force at that cell **with their statuses**, the extract as-of, and the
`GENERATED — seed 20260818` label. An export that drops the denominator or the method is a **defect, not a
formatting choice** — the reader of this artefact is a model validator, and a rate quoted without its
method is not reproducible.

**5.10 — On-prem rehearsal.** Run the app with **no external host reachable except the basemap tiles**, and
confirm it is fully functional: the whole public lane is on disk (§5.2), the extract ships with the app,
and nothing queries out. This is the deployment this category exists for, and an app that has only ever
been run with the internet up has not been tested in the environment it is sold into.

---

## 6. Verify the app

Beyond the generic build gate ([`building-apps.md`](strata/docs/guide/building-apps.md) §7), this app is
verified against the things it specifically claims.

**The rule the whole product rests on**
- [ ] **No raw-count hotspot is reachable anywhere.** Assert it four ways, because it can come back four
      ways: no layer clusters its points (no `featureReduction`); no renderer anywhere classes on a count field; neither
      `hotspot()` nor `hexbinDensity()` is called at build time or at runtime; and no export column is a
      bare count without its denominator beside it.
- [ ] **No number reaches the screen without its denominator.** Drive the app to a `nodata` cell and assert
      the rate card renders **one sentence** — not a zero, not an em dash in a rate slot, not a stale
      previous cell's numbers.
- [ ] Every cluster and every cell states its denominator, its period, its basis and its test.

**Data honesty**
- [ ] The bound cell layer's `name` is `2020 Census ZIP Code Tabulation Areas` and its description says
      **January 1, 2020 vintage**; the county layer says **January 1, 2023 vintage** — both asserted against
      the live service at build time, not against a constant, and **both printed separately** (T2).
- [ ] The word *"ZIP Code Tabulation Area"* appears wherever the cell is named; the app never says *"ZIP
      code"* about its own cells (T5).
- [ ] The cell vintage, the extract as-of, the window, the basis and the generated-extract label are in the
      **notice bar**, not the status line, and survive every filter, every pan and the PDF.
- [ ] Every count keeps its denominator (`31 of 1,412`, `n of 1,802`), and the queue renders every matching
      row with **no silent cap**.
- [ ] **`no exposure recorded` is visibly distinct from `below the book`** on the map, in the legend, in the
      queue and in the popup — never one grey "other", and **never green**. On the default basis it is
      **745 of 1,802 cells**, so this is the first thing a reader sees, not an edge case.
- [ ] **`too little exposure to test` is distinct from `at the book`** — purple outline, glyph and word —
      and the queue's rate cell for such a row is an em dash, never `0.0`.
- [ ] Alerts whose cell did not resolve are **counted and visible**, never dropped and never assigned to a
      neighbouring cell.
- [ ] The **merchant registered address** basis renders **empty with its citation** and the notice explains
      why. A build in which it quietly shows data has synthesized public geography and must be rejected.
- [ ] No screen shows a customer, a customer risk score, a screening list, a decline, a population figure,
      a proximity ring, an address box, a hazard layer, a cost card, an SLA clock, a rank numeral or a
      utilisation bar.

**Numbers**
- [ ] `cell_rate_per_1000`, `book_rate`, both binomial tails, the BH adjustment and `cell_verdict` are
      **recomputed in the suite from the same module the app uses**, never asserted as constants.
- [ ] BH is applied **within each tail family** over the **testable** cells only. A build that corrects
      across both families, or that includes untestable cells in the correction's denominator, is wrong.
- [ ] Changing the **window** changes every rate, every `q`, every verdict, the book rate, the counts and
      the as-of line — all in one frame.
- [ ] Changing the **basis** re-derives the whole population: cells, denominators, book rate, verdicts and
      the queue. Assert that the book rate itself moves — if it does not, the basis is being applied as a
      filter rather than as a population, which is the §2.5 integrity failure.
- [ ] **Two bases are never mixed.** Assert there is no "all bases" control and that no cell aggregate ever
      spans more than one `location_basis` value.
- [ ] The generated extract reproduces from the seed: same alert count, same cell distribution, same
      dispositions, same verdicts, byte-identical `reading.json`.
- [ ] The §2.4 cross has **all four quadrants populated** in the shipped extract — a demo in which the
      *tuning artefact* quadrant is empty cannot make the app's argument.
- [ ] The Gi\* z is computed on the **rate**, over queen-contiguity neighbours on the published cells —
      asserted by feeding a known synthetic surface and checking the sign and magnitude, not by trusting
      the call.

**Rule geography**
- [ ] Every rule row carries `authority`, `citation`, `effective_from`, `effective_to` and `status`; a row
      missing any of the five is **not drawn**.
- [ ] `rule-gto-msb` renders with its **SUSPENDED** status and the injunction quoted in its popup, and is
      **off by default** (T13).
- [ ] `rule-gto-rre` renders with **STATUS NOT ESTABLISHED**, is off by default, and **cannot scope the
      queue** without a confirmation naming 2026-04-08 (T14).
- [ ] `rule-hifca` says *"designated · no publication date"* and *"derived boundary — FinCEN publishes
      county names, not a boundary file"* in its popup (T6).
- [ ] A rule layer **scopes** the queue and never appears as a term in any rate, any test, any score or any
      sort order (§2.6). Assert on the composed `definitionExpression` and on the absence of any rule field
      from the reading module's inputs.
- [ ] Rule geography is drawn **outline-only in one blue** and never shares a colour with a verdict.

**Interaction — the signature loop, both ways**
- [ ] Click a queue row → the map flies to the alert, rings its cell, opens the popup, the detail pane fills
      and the rate card recomputes for that cell.
- [ ] Click a cell on the map → **the queue scopes to that cell and scrolls its first alert into view.**
      Assert on the queue's scroll position and row highlight, not on the widget being present — this is
      the half the core does not give away (§2.10 G1, G2), and it is the half that fails silently.
- [ ] A second click on either side **releases**: ring dropped, popup closed, queue restored to the whole
      window, nothing left selected.
- [ ] Sketch a footprint → the queue scopes to the alerts inside it with its count and denominator, **and
      the rate card greys out** with the sentence explaining that a drawn shape has no published
      denominator. A build that computes a rate for a sketched polygon is wrong (§2.2).
- [ ] Keyboard: `↑`/`↓` move the queue highlight, `Enter` adopts and releases, `Home` jumps to the top,
      `L`/`B`/`G`/`F` drive the map chrome (`G` toggles the legend), `Esc` unwinds **one thing at a
      time** — an open popup first, then an open Layers / Basemap drawer (the map controls'
      `controls.escape()`), then the app's own steps: cell scope, selection, the footprint.
- [ ] The legend filters rather than fades, isolates on shift-click, clears on `Esc`, and keeps `n of 1,802`.
- [ ] The deep link round-trips **all three** of the window (`?win=`), the basis (`?basis=`) and the
      compound scope (`?where=`). A reading restored on the wrong basis is a wrong reading, so assert the
      basis specifically.
- [ ] The five-minute timer fires, the as-of stamp moves, and the extract is genuinely re-read — not merely
      re-emitted (§2.10 G11).
- [ ] Panels resize from the pointer **and** the arrow keys and stay readable at their floors: queue at
      220 px, detail at 300 px, rate card at 300 px — and the map's Layers / Basemap drawer from its grip,
      clamped 260–520 px.
- [ ] At phone width the outer splitter re-weights, the inner one collapses to a column, the detail panel
      docks `bottom`, no column is dropped, and the **page body never scrolls horizontally** — the queue
      scrolls inside its own container.

**Presentation**
- [ ] Contrast re-measured after any colour change — every informational text state ≥ 4.5:1 and every data
      fill ≥ 3:1, **in both modes** (§2.9).
- [ ] Every verdict is legible **without colour**: glyph and word present in the queue, in the legend and in
      the popup; confirmed on a greyscale screenshot.
- [ ] The app **opens on a view where its own argument is visible** — the queue's first rows, a rate card
      with a real denominator, and at least one purple cell in frame — confirmed by screenshot, not by
      reasoning.
- [ ] First paint is in the authored mode (`dark`) with the authored basemap (`vt-gray-dark`), confirmed with
      the browser emulating a **light-mode** desk.
- [ ] A dark↔light toggle changes the basemap tiles and the operational layers are **still drawn** after it
      (a non-zero `queryRenderedFeatures` count on `cells`) — a theme swap calls `setStyle()`, which drops
      every source, and a late re-hydration leaves a bare basemap while every non-visual assertion stays
      green.
- [ ] **No language control anywhere**, no second locale, no RTL: the app ships one language and the
      rendered page shows it.
- [ ] Basemap keyless; nothing blocks first paint on a slow tile.

**Export**
- [ ] The case pack carries the window, the basis, the book rate, the numerator, the denominator, the
      verdict, the `q`, the Gi\* z, the method block, the rule rows **with statuses**, the as-of and the
      seed. Assert on the rendered PDF's text, not on the export call.
- [ ] The queue CSV carries the same header block, and its rate column is an em dash where the cell has no
      denominator.
- [ ] No export contains a person, an account number, a card number or a street address.

**Deployment**
- [ ] With every public host blocked except the basemap CDN, the app loads, ranks, filters, sketches,
      switches window and basis, and exports (§5.10). **Zero runtime calls to a public host** — asserted
      from the browser suite's network log, not from reading the code.

---

## 7. Harvest

Twelve core gaps and fifteen data traps were found by reading the shipped code and probing the services
rather than by assuming. They belong in
[`strata/docs/troubleshooting.md`](strata/docs/troubleshooting.md) rather than only here. **Six of the
twelve (G1, G2, G3, G4, G7, G10) are cases where a documented pattern does not match the shipped code**,
and **two (G5, G11) are cases where the documentation and the code have drifted in opposite directions** —
one operation that does more than a recipe should want, and one feature the manifest says is missing that
is actually shipped.

**Core gaps (`[core: open]`), each one shaping a decision above**

| # | Gap | Where it bit | The guard used here |
|---|---|---|---|
| **G1** | The `map` is a bus **sink only** — nothing emits `featureSelect` or `extentChange` from a map click, though `map → extentChange → showStatistics` is a **documented canonical pattern**. | would have killed the inbound half of a signature loop the design declares *bidirectional or not at all* | bridged through `StrataMap`'s `onFeatureSelect` prop, supplied via `StrataApp.context` and re-emitted on the bus tagged with the map widget's id. Verified not to echo: `popups.showFeature()` does not call `onFeatureSelect` |
| **G2** | **The shipped `table` cannot be the master half of a master–detail loop.** It holds its adopted row in local `useState`, exposes no controlled prop, and **never subscribes to the bus** — so `viewInTable` targeting a table does nothing. Separately it tags `rowSelect` with the **literal `"table"`**, so a table wired by its widget id is a dead wire and two tables are indistinguishable. | ruled out `table` as the queue | the app-local `alert-queue` (§2.11), which subscribes, scrolls, highlights and tags its own id |
| **G3** | **The sketch gesture has no emitter and no host callback.** `DrawWidget` emits nothing on the bus (it has an `onChange` prop), and `<StrataApp>` calls `defaultDispatchers` **without `onSelectByGeometry` or `onUpdateRecord`** — so an authored `sketchComplete → selectByGeometry` wires cleanly and is silent at both ends. The manifest lists both as pending, which is easy to read as "one of them works". | the app's **second signature gesture** | the app owns its `ActionBus`, passes it as `<StrataApp bus={bus}>`, feeds `draw`'s `onChange` into a `sketchComplete` emit tagged with the widget id, and subscribes directly to run the spatial scope |
| **G4** | **`export` is a documented action type with no dispatcher** in `defaultDispatchers`. A `buttonClick → export` wire is silent. | the case-pack button, and `data-actions`' default export entry | wired in the app; `data-actions` is configured without its export action rather than offering a dead menu entry; the absent wire is named rather than authored |
| **G5** | **`@strata/processing`'s `hotspot()` is a raw-count device.** It hex-bins points, counts them, and computes a Getis-Ord z from the **counts** against the global mean/σ. It is a correct implementation of a different statistic, and it is the first thing a recipe in this space will reach for. | would have broken this app's central rule in the first frame | not called. Rate-based Gi\* over the published cells with queen-contiguity neighbours, computed at build time (§5.4). **Recorded loudly**, because the operation's name is the trap |
| **G6** | Non-solid ESRI fill styles compile to **solid** with a warning — and, worse, for an `esriSFS` symbol the compiler reads only `outline.color` and `outline.width` and **ignores `outline.style`**, so a polygon outline **cannot be dashed at all**. The `line-dasharray` branch runs only for a standalone `esriSLS`. | `no exposure recorded` could not be hatched; `too little exposure to test` could not be a dashed outline | one purple idea in two supported forms — purple **fill** for no exposure, purple 2 px **outline** for too little — plus glyph, word and legend sentence |
| **G7** | The `filter` action is **layer-scoped**: it never consults the connection's `to`, so the documented one-connection-per-consumer pattern double-writes and emits a duplicate `filterChange`. | halved the connection count | one `filter` connection per **emitter** |
| **G8** | A `kpi`'s `stat` aggregates the bound source's filtered view and has no filter of its own. | the rate card's two figures are ratios over a *selected cell*, not aggregates over the current view | both `kpi`s take `value` directly, written by the app from one derivation |
| **G9** | The `filter` dispatcher derives **one** clause and **replaces** the layer's `definitionExpression`. Cross-widget filters do not stack. | window + basis + date range + quick filters could not all be in force through the bus | the app composes one `definitionExpression` from its own state; the declarative record states the limitation rather than implying it works |
| **G10** | `<StrataApp>` builds its `DataSourceManager` internally with no way to pass one in, and `registerAppDataSources` auto-wraps a `layerId` binding **with no rows and no `queryFn`**. A `layerId` source is empty and a `sourceId` binding resolves to `undefined`. | would have shipped a complete app in which **every number is zero**, with no error anywhere | the app owns its rows and feeds every consumer from one derivation |
| **G11** | **A documentation gap in the opposite direction.** The component manifest lists *"mounting `TimerSource` from a `timer` connection in `<StrataApp>`"* among the pending items; it is **shipped**. What is *not* shipped is the part the action name implies: `refresh` resolves `options.sourceId` and calls `ds.refresh?.()`, which on a `FeatureLayerDataSource` **re-emits with the rows it already holds**. The tick is real; the re-query is the app's job. | freshness — the one boundary in this category that is easiest to over-claim | a five-minute `timer` connection is authored, and the app performs the re-read. Both halves stated |
| **G12** | `<StrataApp>` spreads `context` **after** a widget's `props`, so a context key silently overrides a per-widget prop of the same name on every widget. **And** `Button` ships a `value` prop that sets the `buttonClick` payload — which is what makes a set of buttons a radio group and what `setUrlParam` reads — that is **absent from the component manifest's `button` row**. | the G1 bridge is delivered through `context`; the window and basis buttons depend on `value` | name context keys for the app, not for the widget; use `value` from the code, and flag the manifest row for the update matrix |

**Data traps worth generalising beyond California**

- **A WAF can reject a query with HTTP 200 and an HTML body, and a size limit looks exactly like a server
  fault.** No status code, no ArcGIS error envelope, no content-type check that most clients run will catch
  it. **Parse before you trust the status**, and send `geometryPrecision` on every bulk polygon pull — five
  decimals is about a metre and turns a rejected request into one that works.
- **An API can hand you content URLs that its own bot wall then refuses, at HTTP 200.** Three documented
  full-text URLs from one federal metadata API all returned a byte-identical CAPTCHA page while the request
  that produced them succeeded. Prefer a second publisher for the text (here, govinfo) and check the
  *body*.
- **A key-gated API's failure mode changes.** The same endpoint that used to answer 302 with an empty body
  now answers **200 with an HTML "Missing Key" page**. A pipeline that checks the status and writes the
  body produces an HTML file with a `.json` name and no error anywhere.
- **A published designation can be a table of bare names with no date, no version, no identifier and no
  boundary file — and the names collide nationally.** Twelve US counties share one name that appears twice
  in the same designation table meaning two different states. Join **state-scoped**, label the result
  **derived**, and if there is no date, say there is no date rather than implying currency.
- **Rule geography expires, and the expiry is the part nobody models.** Of three published financial-crime
  geographies covering one state, one had **no date at all**, one was **in force but enjoined in that very
  state by a footnote in its own text**, and one was **past its 180-day statutory ceiling with no
  retrievable renewal, while a related nationwide rule had been vacated by a federal court**. Any layer
  representing a regulatory boundary needs `authority · citation · effective_from · effective_to · status`
  as first-class fields, and a UI state for each of *in force*, *suspended*, *lapsed* and *undated*.
- **A published dollar figure attached to a location need not have been earned there.** Branch deposits are
  booked to head offices: one ZIP held **11.96 % of a state's deposits in 0.369 % of its branches**, and the
  top-ten concentration by money was **9.2×** the top-ten concentration by site. **Check a candidate
  denominator's own concentration against the thing it is meant to normalise, before adopting it.**
- **One agency can publish two registers of the same estate that disagree**, with different collection
  dates and different inclusion rules (5,550 vs 5,491). Take the current reading from one, the series from
  the other, and caption both — never mix them in a figure.
- **Group on the code, not on the label.** One federal register carried **13 distinct description strings
  for 11 numeric codes**, differing only in case. A `GROUP BY` on the text splits a class in two and the
  totals stop adding up quietly.
- **ZIP-grain geography does not roll up to counties.** 9.16 % of one state's ZCTAs straddle a county line
  and one straddles four. Either report at one grain, or declare the allocation rule — and a demo that
  invents an allocation rule has invented a number.
- **The absence of a register is a finding, not a blocker.** There is no public register of US ATMs, none
  of merchant locations, and no sub-state SAR or alert series. Each absence was probed and each is recorded
  with its literal 404 — which is what lets the app render an empty lane with a citation instead of
  quietly filling it in.

---

## 8. Sources

**Published brief.** `https://tabaqat.net/solutions/financial-services` — category page, read 2026-08-13.
(No per-solution page yet; the solution slug returns 404.)

**Obligations, incumbents and evidence cited in §1** — all page-verified 2026-08-18 and listed there with
their URLs: NICE Actimize, Unit21, SAS, Quantexa, Hummingbird and Feedzai product pages · Nasdaq Verafin's
*Visual Storytelling* brochure and Fraud Management page · GeoComply · Flashpoint on common-point-of-purchase
analysis · **FinCEN, *Mail Theft-Related Check Fraud: Threat Pattern & Trend Information, February to August
2023*** (the two-maps appendix) · Rippleshot's county heat map · FICO's *State of Card Skimming in the US:
2025 Year in Review* · **ACAMS, *Domestic High-Risk Geographies — An Emerging Challenge for AML Compliance***
(29 February 2012) · the **FFIEC BSA/AML Examination Manual**, *BSA/AML Risk Assessment* and *Suspicious
Activity Reporting* sections · **Executive Order 14331**, *Guaranteeing Fair Banking for All Americans*
(7 August 2025) · the DOJ / City National Bank redlining settlement (January 2023). Items §1 could not
retrieve are marked *not page-verified* there and nothing in §2–§7 rests on them.

**Services and instruments bound, anchored or rejected — all probed 2026-08-18, literal output in §4.**
Census TIGERweb `tigerWMS_ACS2023/MapServer/2` (the cell, bound) and `/82` (the rule carrier, bound) ·
`https://www2.census.gov/geo/tiger/TIGER2023/ZCTA520/tl_2023_us_zcta520.zip` and
`…/COUNTY/tl_2023_us_county.zip` (the on-prem bulk paths) · FDIC BankFind locations,
`https://api.fdic.gov/banks/locations?filters=STALP:CA&limit=10000` (the estate, bound) · FDIC Summary of
Deposits, `https://api.fdic.gov/banks/sod?filters=STALPBR:CA%20AND%20YEAR:2025&limit=10000` (the
denominator test, build-time only) · FinCEN HIFCA Regional Map, `https://www.fincen.gov/hifca-regional-map`
(transcribed) · the Southwest Border MSB GTO, **91 FR 11456**, FR doc 2026-04641, metadata from
`https://www.federalregister.gov/api/v1/documents/2026-04641.json` and text from
`https://www.govinfo.gov/content/pkg/FR-2026-03-10/html/2026-04641.htm` (transcribed) · the
residential-real-estate GTO FAQ, `https://www.fincen.gov/system/files/2025-10/RRE-GTO-FAQs.pdf`, and
FinCEN's `https://www.fincen.gov/rre` alert recording the 19 March 2026 vacatur of the Residential Real
Estate Rule · **rejected:** `https://api.census.gov` (key-gated, now 200-with-HTML),
`https://www.federalregister.gov/documents/full_text/**` (bot wall at HTTP 200),
`https://www.fincen.gov/reports/sar-stats` (no downloadable series),
`https://api.fdic.gov/banks/atms` (404 — no public ATM register), and ArcGIS Online (zero published HIFCA
or HIDTA feature services).

**Published figures behind the generated extract.** FinCEN's California BSA-report-subject count and its
per-100,000 companion, and FICO's published California share of US card compromises — both cited in §1 and
used only to set the **magnitude** of the generated alert series, never as a figure on screen. The spatial
shape comes from the FDIC full-service estate (§4.8). Nothing in the generated lane is derived from
geometry.

**Shared data record (build-time reference, not required to build this app).**
`.private/data_sources/data_sources_ca.md` · `.private/data_sources/data_sources_national.md`.

**Platform docs.** `recipes/README.md` (recipe anatomy) · `recipes/COMPONENT-MANIFEST.md` (component and
connection config, incl. §10 the freestyle charter and §10.3 the new-widget block) ·
`strata/docs/guide/app-design.md` (silhouettes, house defaults, the ship checklist) ·
`strata/docs/guide/building-apps.md` §1 and §7 (the deliverable and the build gate) ·
`strata/docs/how-to/find-and-verify-data.md` §2 (the seven-step probe) ·
`strata/docs/troubleshooting.md` (the trap catalogue this recipe adds to in §7).
