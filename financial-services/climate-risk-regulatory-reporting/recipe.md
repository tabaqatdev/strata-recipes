# Recipe — Climate-Risk Regulatory Reporting (Financial Services)

> **State: RESEARCHED — buildable.** §1 and §1.1 are page-verified (2026-08-17); §2 is designed; §3 and §4
> are curl-verified against live services and carry their **literal output** in this file. Traps are
> numbered `T1…T21` inline. Read §4 before writing a line of code — two of this app's designated evidence
> lanes **disqualified themselves on probe**, and that finding is the product.

**Template:** `scroll-story` — an editorial vertical scroll with a **pinned map stage**. The completeness
rack survives as the **pinned spine and a sticky coverage counter**, not as a page of its own. The full
skeleton is inlined in §2.2; a builder never needs to look the template up.

**Published brief** — verbatim from [tabaqat.net/solutions/financial-services](https://tabaqat.net/solutions/financial-services)
and its generator `strata-website/src/pages/categories.rs`, read 2026-08-13:

> **Climate-Risk Regulatory Reporting** — التقارير التنظيمية لمخاطر المناخ · Status: **Soon**
> EN: "The disclosure pack: scenarios, exposures, narrative, maps"
> AR: "حزمة الإفصاح: السيناريوهات والتعرّضات والسرد والخرائط."
> Standard: **IFRS S2 · NGFS · TCFD**

**Internal record** — `Strategy/Solution-Library.md` v6.0 §Financial Services. **Not published; never quote
into a public artefact.**

| Status | Build on — the source | Sell to | Modelled on | Wave |
|---|---|---|---|---|
| `SPEC` — named on the site, not built | **NGFS Scenario Explorer (IIASA)** data + **IFRS S2 disclosure template** | **Head of ESG / disclosure · bank** | **Climate X · XDI** | **A — the risk cluster's closer** |

**This app closes the opening sequence.** The internal way-in is *collateral exposure → concentration →
**IFRS S2 pack***. It consumes what the first two produce, so it is the last of the three to build and the
one that makes the other two saleable as a cluster rather than as tools.

Category positioning, standards and the benchmark roster are restated where they bear on the design —
the boundaries as binding rules in §2.0, the benchmarks in the incumbent table below. **This recipe is
self-contained: it cites no sibling recipe and no file outside the public template.**

> **Scope (honest) — the category boundaries apply**, restated in full as rules in §2.0. The portfolio, the
> narrative and the governance record are proprietary. This is an **analytics layer over the bank's own data
> — not a core banking system and not a system of record**, deployed **on-prem behind the perimeter/SSO**.
> The app **assembles and evidences** a disclosure; it does not assert compliance, and an assembled pack must
> never be styled as reviewed, approved or filed. Template data is **synthetic, seeded and labelled**.
> **Analytics only** — no per-feature write path until the auth/editing release.

---

## 1. Study — RESEARCHED (page-verified 2026-08-17)

### The question, the decision, the buyer

**The one business question.** *Which framework line items are evidenced by a real source with a printable
vintage, four weeks before the report goes out — and which are not?*

**The decision it drives.** What the disclosure team must chase in the weeks remaining, and which
recommendations to formally declare **not compiled**, with the reason and the remediation plan the regulator
asks for.

**The buyer of record** is the **ESG / disclosure lead** — the person who assembles the climate-related
financial risk report and whose name sits under it. This is not the credit-risk or portfolio-analytics buyer:
the artefact is a published document with a filing date, not a book of business, and the failure that keeps
this person awake is *a recommendation nobody can show evidence for*, not *an exposure nobody priced*. Three
readers sit behind them, and the app serves all three from the same state: the **preparer** (*what is still
unevidenced?*), the **reviewer** (*where did this figure come from?*), and the **signatory** (*can each
number be traced to a source and a date?*).

### The obligation that decides it — verified, and it is Californian

The spine of this app is not a voluntary framework. It is a **statute with a public docket**.

- **California SB 261** (Stern, 2023), codified at **Health & Safety Code § 38533**, requires U.S. companies
  doing business in California with **annual revenue over $500 million** to biennially prepare and publicly
  post a **climate-related financial risk report**, and to post the link on a **CARB public docket**. CARB's
  own guidance sets the frame: *"Beginning with the initial SB 261 report due on January 1, 2026, these
  reporting entities must biennially prepare and publicly disclose a report on their climate-related
  financial risk and the measures adopted to reduce and adapt to climate-related financial risk."*
  ([CARB, *Climate Related Financial Risk Disclosures: Draft Checklist*, posted 2 September 2025](https://ww2.arb.ca.gov/sites/default/files/2025-09/Climate%20Related%20Financial%20Risk%20Report%20Checklist.pdf),
  read 2026-08-17.)
- **The reporting framework is the entity's choice among three**: the TCFD Final Report (June 2017) *"or any
  successor"*, **IFRS S2**, or a report made under another government's law or regulation. Both permitted
  named frameworks are the ones this app is built against.
- **The docket is real, public and open.** CARB opened it 1 December 2025 and keeps it open to **1 July
  2026**; filers post a link to a report hosted on their **own** website, and CARB states *"All submissions
  to the docket will be made publicly accessible after CARB review and may be viewed by anyone."*
  ([CARB SB 261 docket](https://ww2.arb.ca.gov/public-comments/climate-related-financial-risk-reports-sb-261-docket),
  read 2026-08-17.) Roughly **100 entities had filed voluntarily as of 24 January 2026**
  ([Davis Polk](https://www.davispolk.com/insights/client-update/sb-261-update-carb-issues-enforcement-advisory-and-opens-public-docket), read 2026-08-17).
- **Enforcement is currently stayed, and the design must not pretend otherwise.** The Ninth Circuit stayed
  enforcement pending a First Amendment appeal; CARB issued an advisory that it *"will not enforce"* against
  entities failing to post by the 1 January 2026 deadline, and has said it will set an alternate date once
  the appeal resolves. Penalties, when enforcement resumes, run to **$50,000 per reporting year**. This is a
  **budgeted, dated, publicly-scored obligation whose clock is paused, not cancelled** — which is exactly the
  window in which a preparer audits their own coverage rather than files.

**The decisive finding is in section 1 of CARB's checklist, and it is the app.** Every report must contain a
statement of *"which reporting framework is being applied; and — using that reporting framework as a
reference point — **which recommendations and disclosures have been compiled and which have not.** This
should be accompanied by a short summary of the reasons why recommendations/disclosures have not been
included as well as discussion of any plans for future disclosures."*

That is a **completeness rack, required by the regulator**. The app's headline artefact is not a design
conceit; it is a named deliverable the statute's own guidance asks for and which, as shown below, the market
is currently producing as unstructured prose.

**Two things the checklist does *not* do, and the design must respect both.** It carries *"Minimum CARB
requirement for disclosure"* bullets under only five headings (Pick a framework · Governance · Strategy ·
Risk Management · Metrics & Targets) — it is a **baseline, not a line-item index**, and CARB says so:
*"Unlike the statute, this guidance document does not have the force of law. It is not intended to and
cannot establish new mandatory requirements beyond those that are already in statute."* And it explicitly
**permits qualitative scenario analysis**: *"the discussion regarding climate scenarios may be qualitative
in nature."* An app that implies a quantitative scenario figure is mandatory has misread the rule it is
built on. The line-item spine therefore comes from the **framework the filer picked**, not from CARB.

**The line-item spines themselves, verified.**
- **TCFD (2017)** — four pillars and **eleven recommended disclosures**: Governance (a) board oversight,
  (b) management's role · Strategy (a) risks and opportunities over short/medium/long term, (b) impact on
  business, strategy and financial planning, (c) resilience of strategy under different scenarios including
  2°C or lower · Risk Management (a) processes for identifying and assessing, (b) processes for managing,
  (c) integration into overall risk management · Metrics & Targets (a) metrics used, (b) Scope 1, 2 and if
  appropriate Scope 3 emissions and related risks, (c) targets and performance against them. **The TCFD
  disbanded in October 2023**; the IFRS Foundation took over monitoring
  ([ifrs.org/sustainability/tcfd](https://www.ifrs.org/sustainability/tcfd/), read 2026-08-17). The eleven
  are a **fixed, published, citable denominator** — the app must never invent one.
- **IFRS S2** — paragraphs 5–37. Four are load-bearing here, read verbatim from the issued standard
  ([ifrs.org, IFRS S2, June 2023](https://www.ifrs.org/content/dam/ifrs/publications/html-standards-issb/english/2023/issued/issbs2.html),
  read 2026-08-17): **¶13** requires disclosing where climate risks and opportunities are **concentrated —
  by geographical area, facility and asset type**; **¶22** requires climate resilience assessed **using
  scenario analysis**, and requires disclosing *how and when* it was done, the inputs, the scenarios, the
  horizons and the assumptions; **¶29(c)** requires *"the **amount and percentage of assets or business
  activities vulnerable to climate-related physical risks**"*; **¶29(b)** the same for transition risks.
  ¶29(c) is the single most spatial sentence in the standard — it is a point-in-polygon computation with a
  currency total attached, and it is the app's anchor.

### What the market actually files — the finding that reshapes this study

A recipe should read the artefact, not the vendor deck. A filed SB 261 report was pulled from the docket
population and read end to end: **Acuren, *Climate-Related Financial Risk Disclosure Report*, 16 pages, filed
January 2026** ([acuren.com](https://www.acuren.com/wp-content/uploads/2026/01/Acuren-SB-261-Report.pdf),
read 2026-08-17). What it contains:

1. **It is a real spatial analysis, computed offline and reported as prose.** *"Acuren has assessed its total
   portfolio of 132 locations… only 6 were identified with a high critical score. These 6 locations, which
   represent 1,910 employees out of the company's total workforce of over 6,500, are primarily offices, and 4
   are owned with a total book value of approximately $8 million USD."* That is IFRS S2 ¶29(c) — amount and
   percentage of assets vulnerable to physical risk — answered as **6 of 132 and ~$8M**, with named exposure
   geographies (Gulf Coast TX/LA; Fort McMurray AB; Kentucky/Ohio).
2. **It carries a provenance table, and the physical-risk row is one word.** The report ends with a
   *"References and Supporting Documentation"* table — the filer clearly knows it owes provenance. The row
   that matters reads: **Physical Risk Data | FEMA (Federal Emergency Management Agency) Data | "External
   data source used to identify and map the material physical risks (Wildfire, Flooding) across key client
   geographies (Pillar B.1)."** **No dataset name. No version. No publication date. No return period. No
   scenario. No method.** A footnote adds only: *"The physical risk data used for this assessment, including
   flood and wildfire vulnerability, was sourced from FEMA."*
3. **It says the data was used to "map" the risks, and the report contains no map.** Sixteen pages, one
   image per page (letterhead), tables and prose throughout. The geography exists only as place names in a
   table cell.
4. **It self-indexes against the TCFD letters and drops one silently.** Sections run A.1, A.2 · B.1, B.2, B.3
   · C.1, C.2, C.3 · D.1, D.2 — **ten labels for eleven recommended disclosures**. The GHG disclosure is
   folded inside D.1's metrics table rather than given its own letter, and nothing in the document reconciles
   the index. **The coverage claim is asserted by the author, not derived from state.** This is the failure
   mode the app exists to remove, observed in the wild on the first report read.
5. **Its gap statement is buried in a conclusion.** *"As a first-year reporter, Acuren acknowledges the need
   for continuous improvement in data granularity… plans to conduct a quantitative scenario analysis…"* —
   this is CARB's mandated "which have not, and why, and what next", written as a paragraph rather than as a
   structured, per-item record.

**This one report validates the app's whole thesis and sharpens it.** The market is not failing to *do* the
spatial work. It is failing to make the spatial work **evidential**: unmapped, unsourced, undated, and
indexed by hand. Guidance from the reporting-platform side confirms the pattern rather than fixing it —
Persefoni's SB 261 guide names *"vague disclosures"*, *"boilerplate language"* and *"incomplete reporting
without explanation of gaps"* as the three pitfalls, tells preparers the physical-risk section *"should draw
on authoritative climate data"*, and then **specifies no data source and never mentions maps or asset-level
geographic analysis at all**
([persefoni.com](https://www.persefoni.com/blog/sb-261-climate-risk-disclosure-guide), read 2026-08-17).

### The incumbent landscape — page-verified, one by one

Each of the following was read on 2026-08-17. The verdict column is what the page actually supports, not what
the category assumed.

| Product | What the page says it does | Does it bite here? |
|---|---|---|
| **Climate X — Spectra** ([climate-x.com/regulation/ifrs-s2](https://www.climate-x.com/regulation/ifrs-s2)) | The closest published analogue: it markets **against IFRS S2 paragraph numbers** — *"climate resilience analysis (paragraphs 13-14)"*, *"anticipated financial effects (paragraphs 15-21)"* and *"Appendix B industry-based physical risk metrics"*. **2bn+ assets, 11 hazards, address/parcel precision**, CMIP6 SSPs, CMIP5 RCPs and NGFS pathways. Claims *"ISO 27001 and ISO 14001 certified, full methodology documentation and uncertainty disclosure"* and **"ISSA 5000 assurance-ready"**. | **Yes — the sharpest competitor, and the gap is precise.** It is a **data product mapped to paragraphs**, not a **report state mapped to line items**. It tells you your assets' scores; it cannot tell you *which of the eleven recommended disclosures your draft still has no figure for*. The page carries **no vintage or source-date on any output**. |
| **Climate X — Carta** ([climate-x.com/carta](https://www.climate-x.com/carta)) | Locates and classifies the footprint of **18.7M public and private companies**, connecting subsidiaries across borders; integrates with Spectra to *"generate disclosure-ready outputs"*. | Partly. It solves *finding the assets* — a problem this app does not have, because the portfolio is the customer's own and arrives from inside the perimeter. |
| **Climate X — SB 261 page** ([climate-x.com/regulation/sb-261](https://www.climate-x.com/regulation/sb-261)) | Confirms the statute independently: $500M revenue, insurance entities excluded, ~10,000+ entities, $50,000/year penalties, Ninth Circuit stay, CARB docket. | Confirms the obligation is a marketed, budgeted line — this is a live category with vendors already selling into it. |
| **XDI (Cross Dependency Initiative)** ([xdi.systems](https://xdi.systems/)) | **Climate Risk Hub**: engineering-based failure modelling, *"traceable to the point of failure… within individual assets, even across a portfolio of tens of thousands"*, aligned to TCFD/ISSB/EU Taxonomy/CSRD/SEC, assets in 175+ countries, results *"specific, traceable and assurable"*. | **Yes, and it owns the word "traceable" — but downward, not backward.** Traceable *into the asset's failure mechanism*; not traceable *back to a published source with a date*. No data vintage, no map format and no disclosure line items appear anywhere on the page. |
| **XDI / Climate Arc — ResilienceArc** ([xdi.systems news](https://xdi.systems/news/going-to-cop30-come-see-a-preview-of-resiliencearc---a-world-first-breakthrough-in-corporate-transparency-for-climate-risk-and-adaptation), [climatearc.org](https://climatearc.org/news/introducing-resiliencearc-building-business-resilience-in-a-changing-climate)) | Launched **22 June 2026**. Open-access, joins asset-level physical risk to **corporate adaptation disclosures** using an LLM, **160+ indicator framework**, sector benchmarks, **250+ companies** assessed at launch. | **The nearest thing to a rival, and it is pointed the other way.** It scores **other people's published disclosures from the outside**, for comparison across companies. This app works **inside one institution, on a draft, before publication**. Note it in §8 as a live development — if it starts scoring *completeness against line items*, the novelty claim below narrows. |
| **Jupiter Intelligence** ([mitigasolutions comparison](https://www.mitigasolutions.com/compare/best-climate-risk-platforms-compared), [socialsuitehq](https://www.socialsuitehq.com/articles/top-5-climate-risk-assessment-software-platforms-in-2026)) | **ClimateScore** — asset-level flood, wind, heat, wildfire, precipitation; **Jupiter Entity Modeling** maps physical risk to corporate counterparties *"with precision that matters for TCFD and IFRS S2 disclosure"*; portfolio Climate VaR. | Yes as a data source; no as a product shape. The most useful line found is a third party's: for portfolios, these vendors deliver the physical-risk depth, *"although additional tools may be needed for transition risk and **disclosure workflows**."* **That sentence is the seam.** |
| **Moody's / RMS — Climate on Demand** ([developer.rms.com](https://developer.rms.com/climate-on-demand/docs/introduction-to-climate-on-demand), [moodys.com](https://www.moodys.com/web/en/us/capabilities/physical-transition-risk.html)) | Seven perils (flood, heat stress, hurricane/typhoon, sea-level rise, water stress, wildfire); Standard / Pro for Real Assets / Corporates tiers; **Return Period Damage Ratios** for portfolio stress testing. | As a hazard-and-loss engine, yes. As a disclosure product, no — nothing on the pages read organises output by a framework's disclosure list. |
| **Disclosure-management platforms — Workiva, Persefoni, Tracera** ([tracera.com/ifrs-software](https://tracera.com/ifrs-software/), [persefoni.com](https://www.persefoni.com/blog/best-sec-climate-disclosure-software)) | This is where the *completeness* idea already exists. Tracera markets *"a fully structured IFRS framework through an easy-to-use completion tracker, ensuring seamless progress monitoring, auditability, and compliance verification."* Workiva carries ISSB S2/TCFD coverage, XBRL tagging and collaboration; Persefoni + Workiva is described as the pairing for regulated climate reporting. | **Yes — and this is the honest half of the novelty test.** A framework completion tracker **already exists and is sold**. What was verified as *absent*: the page describes **no map, no spatial component, and no handling of items that are not applicable or not coverable**. Completion is tracked at the level of *has someone written something*, not *does a figure resolve to a dated source*. |
| **Cape Analytics · HazardHub · ZestyAI** ([capeanalytics.com](https://capeanalytics.com/resources/cape-analytics-and-hazardhub-form-partnership-to-provide-comprehensive-instant-property-intelligence/), [insuranceaitools.com](https://insuranceaitools.com/tools/hazardhub/)) | Property-level peril data and roof/condition insights delivered **via API at point of quote** for P&C underwriting; Cape and HazardHub partnered to cover air, water, earth and fire perils nationally. | **No — record this honestly.** These are underwriting-enrichment products for a single address at bind time. They have no framework, no reporting period and no document. They are the right benchmark for a property-report product and the wrong one for this app. |
| **Kalibrate · Buxton · FFIEC/CRA tooling (GeoDataVision, Kadince, Maptitude)** ([geodatavision.com](https://geodatavision.com/cra-maps/), [caliper.com case study](https://www.caliper.com/map-software/case-studies/how-geodatavision-streamlines-banking-compliance-mapping-with-maptitude.htm)) | GeoDataVision delineates **CRA assessment areas** and produces regulator-ready maps for a bank's CRA Public File from FFIEC HMDA/CRA/Census data. Kalibrate and Buxton are network/catchment planning products. | **No — and one of them is instructive.** CRA mapping tooling is the only benchmark on the roster that ships a **regulator-ready map inside a compliance file** — but it serves a different statute, a different mandate and a different buyer, and it makes no completeness claim. Network-planning products are not a benchmark for this app at all. |

**Roster additions the internal list missed**, both verified above and both more relevant here than half the
original roster: **ResilienceArc** (the only product found that couples physical risk to disclosure *text*)
and the **disclosure-management tier** (Workiva / Persefoni / Tracera), which owns the completeness idea this
app must not claim to have invented.

### The seam nobody owns

The market has cleanly split in two, and the split is the opportunity:

- **Physical-risk data vendors** (Climate X, XDI, Jupiter, Moody's/RMS) know *where the assets are and how
  hard the hazard hits*. They are organised by **asset and peril**. They market against paragraph numbers but
  deliver a dataset, and none of the pages read carries a **publication date on an output figure**.
- **Disclosure-management platforms** (Workiva, Persefoni, Tracera) know *which sections of the report are
  written*. They are organised by **framework line item** and already ship completion trackers. None has a
  map, a coordinate, or any notion of a spatially-derived figure.

Nobody owns the join. The join is a **figure that knows which line item it evidences and which dated source
produced it**. That is the product, and the Acuren report is the proof that its absence is expensive: a real
spatial computation, a real provenance table, and a physical-risk row that says "FEMA".

### Which of the eleven a spatial product can legitimately evidence

The app must declare its own boundary rather than imply framework-wide coverage. Against the TCFD eleven:

| # | Recommended disclosure | This app |
|---|---|---|
| Gov (a) | Board oversight of climate risks/opportunities | **⊘ not coverable by a spatial product** |
| Gov (b) | Management's role in assessing and managing | **⊘ not coverable** |
| Strat (a) | Risks and opportunities over short/medium/long term | **◐ partial** — physical risks, their geography and their horizons; transition and opportunity remain narrative |
| Strat (b) | Impact on business, strategy and financial planning | **◐ partial** — exposure by geography, facility and asset type (the IFRS S2 ¶13 concentration sentence); the strategic consequence is narrative |
| Strat (c) | Resilience of strategy under different scenarios | **◐ partial** — exposure under named pathways and horizons; the resilience judgement is narrative, and CARB explicitly permits it to be qualitative |
| RM (a) | Processes for identifying and assessing | **⊘ not coverable** as an output — though the app's own method export is admissible evidence *of* a process |
| RM (b) | Processes for managing | **⊘ not coverable** |
| RM (c) | Integration into overall risk management | **⊘ not coverable** |
| M&T (a) | Metrics used to assess climate risks/opportunities | **● evidenced** — this is where IFRS S2 ¶29(c) *"amount and percentage of assets… vulnerable to climate-related physical risks"* lands, and ¶29(b) for transition |
| M&T (b) | Scope 1, 2 and if appropriate Scope 3 GHG emissions | **⊘ not coverable** — carbon accounting is a different product, and the platforms above already own it |
| M&T (c) | Targets and performance against targets | **⊘ not coverable**, except where an adaptation target is tied to named locations |

**Four of eleven are within reach; seven are declared out of it.** An app that concedes most of the framework
is unusual — and it is precisely what makes the four it does serve defensible. `⊘ not coverable by this
product` is a **first-class state**, not an omission, and it is the state CARB's checklist explicitly asks a
filer to explain.

### The number that would be new

**Coverage, gated on provenance rather than on authorship.**

> *"4 of the 11 recommended disclosures are within this product's reach. Of the figures they require, N
> resolve to a named source with a retrievable publication date; M do not and are shown unevidenced. The
> other 7 are declared not coverable by a spatial product, with the reason the regulator asks for."*

Three properties make this new, and each is falsifiable against what was read above:

1. **The denominator is published and fixed** (the TCFD eleven), so the app cannot flatter itself by choosing
   which items to count — which is exactly what the Acuren report did by shipping ten letters for eleven
   disclosures.
2. **"Evidenced" is earned by the data, not asserted by the author.** A figure counts only when its source,
   vintage, scenario and method all resolve. Completion trackers in the disclosure tier count *written*; the
   physical-risk vendors count *scored*. Neither counts *dated*.
3. **The third category is stated out loud.** Incumbents report a completion percentage over items they chose
   to track. Publishing the excluded set — with reasons — is the move that makes the other two numbers
   trustworthy, and it happens to be the artefact CARB's section 1 requires.

**A second number falls out of the same state and no benchmark can produce it: the pack's evidence age.**
*"The oldest source behind any figure in this pack was published December 2025."* One line, computed from the
vintage fields, that tells a signatory whether the document in front of them rests on current mapping.

**One number is deliberately not claimed.** *How much of the portfolio sits where no hazard map speaks at
all* is a genuine and valuable figure — and it belongs to the collateral-exposure product, whose entire
headline it is. This app may **cite** such a figure as one evidence item, with its provenance strip. It must
never compute or headline it.

### The trap that decides this app — and it fired in this reporting cycle

**A disclosure figure is only defensible with its provenance: source, vintage, scenario, method.** Any design
that produces a number without carrying those four alongside it has built a prettier spreadsheet. That was
the scaffold's suspicion; the research turned it into a dated fact.

**FEMA's National Risk Index changed under reporters mid-cycle.** During 2025 FEMA **discontinued the
standalone National Risk Index website, reduced access to current Expected Annual Loss ratings, and removed
public access to the Future National Risk Index EAL site**, moving what remained into the Resilience Analysis
and Planning Tool ([Harvard EELP tracker](https://eelp.law.harvard.edu/tracker/rollback-fema-removed-future-risk-index/),
[NACCHO](https://www.naccho.org/blog/articles/fema-updates-national-risk-index-other-agency-tools), read
2026-08-17). Third parties moved to restore the removed loss metrics commercially
([RiskFootprint v18](https://natlawreview.com/press-releases/riskfootprinttm-releases-version-18-restoring-femas-discontinued-national), read
2026-08-17). The current data carries technical documentation dated **December 2025, v1.20**, against a prior
**v1.19.0 of March 2023** — and the public sources read disagree on whether v1.20 landed in June or December
2025, which is itself an instance of the trap.

So: **a report filed in January 2026 cites its physical-risk evidence as "FEMA Data" — in the same twelve
months in which "FEMA Data" stopped being a stable object.** That report cannot be re-checked by its own
reviewer, let alone by an assurer. This is not a hypothetical argument for provenance; it is the verified
state of the market in the cycle this app targets.

**And assurance is arriving on a date.** ISSA 5000, the IAASB's sustainability assurance standard, applies to
engagements on information reported for **periods beginning on or after 15 December 2026**, and requires that
estimates and forward-looking information *"be supported by evidence and based on proper methods,
assumptions"*, with auditors *"checking data sources"*
([IAASB](https://www.iaasb.org/focus-areas/understanding-international-standard-sustainability-assurance-5000),
[PwC Viewpoint](https://viewpoint.pwc.com/dt/gx/en/pwc/auditing_in_briefs/ext/external-users/iaasb-approved-standard.html),
read 2026-08-17). Climate X already markets **"ISSA 5000 assurance-ready"**. The provenance strip is not a
nicety with a deadline behind it — it is the thing an assurer will ask for, from the period after next.

**Design consequence, stated once:** every layer must carry a **retrievable vintage**. A figure whose source
date cannot be printed under it does not go in the pack, and the line item it was meant to evidence stays
**unevidenced on the rack**. That rule is load-bearing enough to gate §3 and §4: a source that publishes no
retrievable publication date is disqualified as evidence, whatever else it offers.

### The honest scope, and the market mismatch — stated plainly

**What this app is.** An **analytics layer over the customer's own data**, deployed **on-prem behind the
customer's perimeter and SSO** — no keyed provider and no external call the app cannot make from inside a
bank's network. It **assembles and evidences** a disclosure. It does **not assert compliance**, and an
assembled pack must never be styled as reviewed, approved or filed. Near-real-time is by refresh, not
streaming. **Analytics only** — no per-feature write path and no per-user row-level entitlements until the
auth/editing release, so design for team-level views. The portfolio and the governance narrative are
proprietary and the template ships **synthetic, seeded, labelled** stand-ins; the **framework line items are
transcribed from the published standard**, not synthesized — they are the one real thing on the page. Public
data is never synthesized: a lane with no source renders empty, with its citation.

**Where the data is, and where the buyer is — these are not the same place.** The verified market for this
build is **US-California**: the obligation (SB 261 / HSC § 38533), its checklist, its public docket, its
filed reports and the hazard substrate behind them are all Californian, public, and page-verifiable today.
The buyers are elsewhere. **Internal targeting is Saudi-first, and the named US prospects are Maryland-based
— neither is California.** (Those names stay in the category file and never reach this recipe's text.) So:
**California is where the evidence can be verified, not where the buyer sits.** The recipe should say so
rather than imply a California pipeline.

Two things make that mismatch survivable, and one makes it worse:

- **The spine travels; the substrate does not.** IFRS S2 is being adopted worldwide — **28 jurisdictions had
  adopted on a voluntary or mandatory basis and requirements were already in effect in 19** as of April 2026
  ([S&P Global](https://www.spglobal.com/sustainable1/en/insights/research-reports/issb-q2-2026),
  [IFRS Foundation](https://www.ifrs.org/news-and-events/news/2025/06/ifrs-foundation-publishes-jurisdictional-profiles-issb-standards/), read
  2026-08-17). In Saudi Arabia, SOCPA, the CMA and Tadawul have **signalled IFRS S1/S2 and TCFD as the
  expected basis for future mandatory reporting, with no binding kingdom-wide date announced as of 2026**
  ([Spectreco](https://www.spectreco.com/blog/saudi-arabia-issb-sustainability-reporting-tadawul-cma), read
  2026-08-17). The line-item rack is therefore **portable**; the hazard layers, the boundaries and the
  statute behind them are **not**. A Saudi deployment re-sources §3 entirely and re-labels the statute; the
  spine and the provenance discipline survive unchanged.
- **The demo is honest as a California demo.** Built on Californian public mapping against a Californian
  statute, the template is demonstrable to anyone; it just must not be captioned as a Saudi product.
- **And the California obligation excludes insurers.** SB 261 exempts *"a business entity that is subject to
  regulation by the Department of Insurance in this state, or that is in the business of insurance in any
  other state."* Insurers are a named segment for this category, and **within California they are not covered
  by this statute** — for them the driver is IFRS S2 adoption elsewhere, not SB 261. Do not sell the CA
  deadline into an insurance conversation.

### Findings recorded, deliberately out of scope

- **This app has no Arabic or RTL surface.** The research did surface a genuine Arabic-reading audience:
  Saudi regulators have signalled IFRS S1/S2 as the expected future basis, and a filing in that market would
  plausibly be bilingual. **Recorded as a finding, not designed for.** No Arabic solution name is carried
  into this study, no bilingual audience is promised, and no language switcher appears anywhere in this app.
  Whether the category gets a second bilingual product is not a decision this study makes.
- **Inclusion coverage is not folded in here.** An internal framing describes a wider app combining coverage
  and inclusion with climate-risk reporting. It is **not** this app: different mandate (CRA 12 CFR 25 /
  FFIEC, not IFRS S2), different buyer, different failure mode. This app may **cite** an inclusion figure as
  one evidence item, with its provenance strip; it never rebuilds the coverage analysis.
- **NGFS scenario data needs a §3/§4 access ruling, and the sovereignty question is live.** The
  NGFS–IIASA Scenario Explorer publishes in IAMC-format CSV/XLSX; the Phase 3 release is DOI-citable at
  **13.1 GB** with a licence that *"permits use of the scenario ensemble for scientific research and
  commercial use, but restricts redistribution of substantial parts of the data"*
  ([Zenodo 7085758](https://zenodo.org/records/7085758), read 2026-08-17). Bulk download appears to route
  through the IIASA portal rather than Zenodo, and both the NGFS portal and the Phase V access guide returned
  **HTTP 403** to automated fetching on 2026-08-17. **§4 must settle whether the current phase can be held
  inside the perimeter** — a source that must be queried live from a bank's network fails the sovereignty
  constraint that sells this whole category, and if it cannot be held, the scenario line items go on the rack
  as unevidenced rather than being faked.

## 1.1 Sibling boundaries — what this app must not become

*Written as standalone prose, because a finished recipe cannot reference another recipe. Each boundary names
a **device** and states what it forbids here. These are binding, not advisory: if this app grows any of the
devices below, it has stopped being a distinct product.*

**Against the board-facing resilience pack — the near-twin, and the ruling that keeps them apart.** There is
a sibling product that assembles a **board pack**: the author works an evidence surface, adds figures to an
**accumulating tray** that survives navigation, writes the claim each figure supports, and the tray counts
*figures against claims* and flags the unsupported ones before export. That product fails when a **claim has
no figure behind it**. This app fails when a **requirement has no evidence behind it**. The separation
survived a merge test on four independent grounds: different buyers at different kinds of organisation (a
disclosure lead at a bank versus a chief risk officer at a listed company, whose exposure inputs are a
corporate asset register rather than a loan book, so the two do not share a data model); different failure
modes; different organising spines — **one dictated externally and fixed** (the framework's published line
items) versus **one assembled by the author** (the argument being made); and different destinations (a
regulator reading for completeness versus a board reading for argument).

> **Binding: this app contains NO accumulating tray of any kind.** No add-to-pack basket, no figure
> collection that persists across pages, no figures-versus-claims counter. Its spine is the framework's
> fixed line-item list, and evidence attaches **to a line item**, never to a collection the user is
> building. If a tray appears here, the two products have collapsed into one. Conversely, that sibling ships
> **no completeness rack** — nothing there counts *requirements*.

**Against the scenario comparison product.** A sibling app owns scenario comparison outright: two synced
panes or a **draggable swipe divider** between pathway A and pathway B, a horizon stepper advancing both
sides together, one shared legend and class-break set, and a **divergence readout** naming the first horizon
at which the two pathways stop agreeing. **Scenario comparison is that app's product; here it is a single
input.** This app **embeds or links** a scenario figure with its provenance and never rebuilds the
comparison.

> **Binding: no swipe divider, no A|B pane pair, no pathway-divergence readout.** A scenario figure appears
> here as *one dated, sourced figure evidencing one line item* — never as an exploration surface.

**Against the collateral exposure map.** A sibling explores a loan book against published hazard zones with a
**rail of brushable charts** cross-filtering a hero map, filters stacking into a removable **chip row**. Its
headline number is *value inside a published hazard zone* — and, critically, *value sitting where no hazard
map speaks at all*.

> **Binding: no brushable chip-row cross-filter here**, and **this app never headlines the unmapped-value
> figure**. It may cite such a number as one evidence item carrying its provenance strip; computing or
> leading with it is that sibling's product, not this one's.

**Against the asset-level scoring ladder.** A sibling makes **severity the protagonist**: a return-period
control sized as a primary header control, stepped with the arrow keys, re-scoring a whole portfolio in place
and naming the assets whose hazard band moved.

> **Binding: no return-period stepper or severity ladder of any kind.** Where a return period matters here it
> is **stated as part of a figure's provenance** — one of the four provenance facts printed under the figure
> — never as a control the reader operates.

**Against the concentration analyzer.** A sibling ranks exposure buckets by **utilisation of an appetite
limit**, with rank numerals, utilisation bars and breaches pinned to the top.

> **Binding: no rank numerals and no utilisation bars.** Concentration appears here only as an evidence
> figure for the geographic-concentration line item, not as a ranked navigation surface.

**Against the inclusion and coverage app.** A sibling makes the **standard itself contested and switchable** —
definition chips for assessment area, income threshold and distance standard, with two readings shown side by
side and the percentage the choice moves the answer.

> **Binding: no switchable-definition device.** This app reports against **the framework the filer picked**,
> which is fixed for the reporting period and named once. A framework selector between two published
> standards is a *reporting-period setting*, not an argument surface, and nothing here offers alternative
> definitions of a requirement.

**Against the operations and property-report siblings, briefly.** No ops KPI command board and no SLA
countdown chip (an estate-operations sibling owns those). No per-peril inset grid and no drag-the-pin
single-address verdict (a property-report sibling owns those). No case queue or table-protagonist triage
console (a fraud sibling owns that, and reserved the shape).

**The one device this app does own, stated positively so it is not diluted:** the **completeness rack** — the
framework's published line items as the fixed spine, each carrying a derived state of *evidenced · partial ·
unevidenced · not coverable by this product* — and the **provenance strip** under every figure, printing
**source · vintage · scenario · method**. No sibling may take either.

## 2. UI design spec

**Template:** `scroll-story`.

### 2.0 The rules this design is bound by — restated here, in this recipe's own words

*These are hard constraints, not preferences. Every one of them is visible somewhere in §2.2–§2.7.*

| Rule | What it forbids here, concretely |
|---|---|
| **Analytics layer, never a system of record** | The app **assembles and evidences** a disclosure. It never asserts compliance, never scores a filing, and an assembled pack is **never styled as reviewed, approved or filed** — a persistent notice bar says so on screen and the string is reprinted on every exported sheet. |
| **Distance, not true drive-time** | Nothing in this app draws a travel ring. Where a distance appears at all it is **geodesic straight-line**, labelled as such on screen and in every export. No routing engine is named, so no drive-time claim may be made. |
| **Near-real-time by refresh, not streaming** | There is no live feed here at all, and there must not be: a disclosure figure is **as of a stated date**. Layer freshness is `refreshIntervalSeconds` at most; the app never implies a moving number. |
| **No per-feature write path** | Read-only throughout. No `updateRecord`, no edit panel, no attachment write. The pack is composed client-side and handed to the browser's print dialog; nothing is written back to any service. |
| **Team-level views, not per-user row entitlements** | One view of one reporting period for the whole disclosure team. No per-user filtering, no "my portfolio" scoping — that waits on the auth release. |
| **On-prem behind the perimeter** | **No keyed provider and no external call the app cannot make from inside a bank's network.** Basemaps are the keyless open set. Every public layer named in §3 has a bulk path that lets it live inside the perimeter, and §4 records that path per layer. A source that can only be answered by a live call out of the network is **disqualified** — and in §4, two were. |
| **Templates ship synthetic data, seeded and labelled** | The collateral register is generated, **seed `20260817`**, derived from published *aggregates* and never from published *geometry*, and labelled on screen in a persistent notice — never in the status line. **Public data is never synthesized:** a lane with no source renders empty with its citation, and every cap says so on screen. |
| **English only** | The app ships **one language**. No `lang-switch`, no Arabic locale, no RTL mirroring, no bilingual aliases or labels. Text direction is LTR throughout; every label, alias, KPI caption, chip, export header and PDF string is English. |

**And the two boundaries that keep this app distinct from its neighbours, stated as prohibitions:**

> **No accumulating tray of any kind.** No add-to-pack basket, no figure collection that persists across
> navigation, no figures-versus-claims counter. Evidence attaches **to a framework line item**, never to a
> collection the reader is assembling. The pack in §2.6 is **derived from the rack**, not gathered by hand:
> every in-reach line item is in it by construction, and its state decides whether it appears as a figure
> or as a declared gap. If a reader can ever *add* something to the pack, this app has collapsed into a
> board-pack product and must be redesigned.

> **No scenario comparison surface.** No swipe divider, no A|B pane pair, no pathway-divergence readout, no
> horizon stepper. A scenario figure may appear here only as *one dated, sourced figure evidencing one line
> item* — and §4 shows that today it cannot appear at all.

> **No return-period stepper or severity ladder**; a return period is one of the four facts printed in a
> provenance strip, never a control the reader operates. **No rank numerals and no utilisation bars.** **No
> brushable chip-row cross-filter.** **No switchable-definition device** — the framework is fixed for the
> reporting period, named once in the header, and is a build-time setting rather than a control. **No
> address search and no single-address verdict. No case queue, no ops KPI command board, no SLA chip, no
> per-peril inset grid.**

> **And the one figure this app must never headline:** *how much of the portfolio sits where no hazard map
> speaks at all.* It may be **cited as one evidence item with its provenance strip** — §4 measures it — but
> computing or leading with it belongs to a different product.

### 2.1 Silhouette and the signature loop

**An editorial scroll with a pinned map stage.** Nothing about it reads as a console: one column of prose
scrolls under a stage that stays put, the way a long-form article carries a fixed figure. Beside a
dashboard, a split-screen comparison or a table-first triage console it is unmistakable before any colour
is seen.

**The signature loop — the thing that *is* the app:**

> Read down the **rack** — the framework's eleven published recommended disclosures as a fixed spine, each
> row carrying a **derived** state. Open the section for one of them. Press **Show this figure**: the
> pinned stage applies that item's map state, and the **provenance strip** under the figure prints
> **source · vintage · scenario · method**. If any one of those four does not resolve, there is no button —
> the section renders an **unevidenced block** naming *which* fact is missing, why, and the remediation.
> The counter at the foot of the rack is computed from exactly those four resolutions, so it cannot be
> flattered: it moves only when the evidence moves.

**The two numbers this produces, and they are new.** Neither is asserted; both fall out of §4.

1. **Coverage, gated on provenance rather than on authorship.**
   *"11 recommended disclosures · 4 within this product's reach · **1 evidenced · 1 partial · 2
   unevidenced** · 7 declared not coverable by a spatial product, with the reason."*
   The denominator is published and fixed, so the app cannot choose what to count. "Evidenced" is earned by
   the data — a figure counts only when its source, vintage, scenario and method all resolve — not asserted
   by an author. And the third category is stated out loud, which is what makes the first two trustworthy.
2. **The pack's evidence age.** *"The oldest source behind any figure in this pack was published
   **1 January 2022**."* One line, computed from the vintage fields, that tells a signatory whether the
   document rests on current mapping.

**A third number falls out of §4 and belongs on the method sheet, not the headline:** *"Of the seven
published layers this app can reach from inside a perimeter, **three** print a publication date in the
service itself, **one** prints it only two hops away in prose on another host, and **three** print none at
all."* That is the market failure, measured.

### 2.2 Layout skeleton — inlined

```
┌ HEADER (persistent) ────────────────────────────────────────────────────────────────────────┐
│ Climate-related financial risk report — evidence pack                                       │
│ Framework: TCFD (June 2017), 11 recommended disclosures · Reporting period: FY2025          │
│                                   [ Rack · Pack ]                              [ theme ⬤ ]  │
└─────────────────────────────────────────────────────────────────────────────────────────────┘
┌ NOTICE BAR (persistent — never the status line) ────────────────────────────────────────────┐
│ Assembled draft — not reviewed, not filed.  Collateral register is SYNTHETIC (seed 20260817)│
│ and is never mixed into a measured figure.  Public layers are shown exactly as published.   │
└─────────────────────────────────────────────────────────────────────────────────────────────┘

PAGE 1 · "Rack"  (type: scroll)
  ←──────── narrative column, scrolls ────────→   ←──── STAGE: sticky, 100vh ─────→
┌──────────────────────────────────────────────┐ ┌─────────────────────────────────┐
│ HERO                                         │ │ ‹ Figure 2 of 4 ›   (slides)    │
│  "Which recommended disclosures are          │ │ ┌─────────────────────────────┐ │
│   evidenced by a dated source — and which    │ │ │                             │ │
│   are not?"                                  │ │ │      THE FIGURE (map)       │ │
│  the statute · the framework · the deadline  │ │ │                             │ │
│                                              │ │ └─────────────────────────────┘ │
│ ┌ THE RACK (the fixed spine) ──────────────┐ │ │ FIGURE 2 — amount and % of      │
│ │ #  disclosure              state         │ │ │ assets vulnerable to physical   │
│ │ ●  Strat(b) concentration  evidenced     │ │ │ risk (IFRS S2 ¶29(c))           │
│ │ ◐  M&T(a)  physical metric partial       │ │ │ ┌ PROVENANCE STRIP ───────────┐ │
│ │ ○  Strat(a) horizons       unevidenced   │ │ │ │ source   CAL FIRE FHSZ      │ │
│ │ ○  Strat(c) resilience     unevidenced   │ │ │ │          SRA + LRA          │ │
│ │ ⊘  Gov(a)  board oversight not coverable │ │ │ │ vintage  2023-09-29 (SRA) · │ │
│ │ ⊘  Gov(b) … 7 rows in all, each with     │ │ │ │          2025-03-24 (LRA)   │ │
│ │    the reason the regulator asks for     │ │ │ │ scenario none — FHSZ is an  │ │
│ ├──────────────────────────────────────────┤ │ │ │          ordinal class,     │ │
│ │ 11 recommended disclosures               │ │ │ │          not a probability  │ │
│ │ 4 in reach:  1 ●   1 ◐   2 ○             │ │ │ │ method   point-in-polygon,  │ │
│ │ 7 ⊘ not coverable by a spatial product   │ │ │ │          EPSG:4326, exact   │ │
│ │ oldest source behind any figure:         │ │ │ └─────────────────────────────┘ │
│ │              1 January 2022              │ │ │ [legend — filters, keeps every  │
│ └──────────────────────────────────────────┘ │ │  denominator: "1,396 of 9,129"] │
│                                              │ └─────────────────────────────────┘
│ § Strat(b) — concentration by geography      │
│   narrative · the figure's number            │  the stage stays put while the
│   [ Show this figure ]                       │  column scrolls; the strip under
│                                              │  the figure changes with it
│ § M&T(a) — amount and % vulnerable  ◐        │
│   wildfire ●  ·  multi-peril ●               │
│   flood ○  ·  earthquake ○                   │
│   [ Show the mapped wildfire classes ]       │
│   [ Show all classes, incl. NonWildland ]    │
│   [ Show where the state has NOT evaluated ] │
│                                              │
│ § Strat(a) — horizons          ○ UNEVIDENCED │
│   which of the four facts is missing, why,   │
│   and the remediation plan                   │
│                                              │
│ § Strat(c) — resilience        ○ UNEVIDENCED │
│                                              │
│ § THE SEVEN NOT COVERABLE — ⊘, each with     │
│   the short reason CARB's checklist asks for │
└──────────────────────────────────────────────┘

PAGE 2 · "Pack"  (type: fixed)
┌ COVER SHEET ────────────────┬ ORDERED SHEETS ─────────────────────────────────────────────┐
│ framework · period · the    │ 1. Strat(b) figure + strip                                  │
│ three counts · evidence age │ 2. M&T(a) figure + strip (+ the two unevidenced sub-lanes)   │
│ · the "not reviewed, not    │ 3. Strat(a) — DECLARED NOT COMPILED, reason + remediation    │
│ filed" statement            │ 4. Strat(c) — DECLARED NOT COMPILED, reason + remediation    │
│                             │ 5. The seven ⊘, with reasons                                │
│                             │ 6. METHOD SHEET — every source, every vintage, every step    │
├─────────────────────────────┴─────────────────────────────────────────────────────────────┤
│ [ Build the pack ]   → one print document; every sheet carries its own provenance strip    │
└───────────────────────────────────────────────────────────────────────────────────────────┘
```

**Phone (`responsive.small`).** The row's `style.flexDirection` flips to `column`: the stage moves above
the narrative and stays sticky at `46vh`, so the figure is still on screen while its section is read. The
rack table scrolls horizontally inside its own container. Nothing is hidden; nothing is averaged away.

### 2.3 `AppLayout` sketch

*Registry widget types and manifest config keys only. `props.value` on a `button` is the string carried on
its `buttonClick` payload — that is what `setUrlParam` writes, and it is why the deep link works.*

```jsonc
{
  "version": "1",
  "theme": { /* §2.4 */ },
  "splash": {
    "title": "Climate-related financial risk report — evidence pack",
    "body": "This app assembles and evidences a disclosure. It does not assert compliance, and nothing here is reviewed or filed. The collateral register is synthetic (seed 20260817). Public layers are shown exactly as published.",
    "dismissible": true, "once": true
  },
  "pages": [
    {
      "id": "rack", "title": "Rack", "type": "scroll",
      "header": { "kind": "row", "gap": 16, "style": { "alignItems": "center", "padding": "10px 18px" }, "children": [
        { "kind": "widget", "widget": { "id": "h-title", "type": "text",
            "props": { "as": "h3", "content": "Climate-related financial risk report — evidence pack" } } },
        { "kind": "widget", "widget": { "id": "h-frame", "type": "text",
            "props": { "as": "p", "content": "Framework: TCFD (June 2017), 11 recommended disclosures · Reporting period: FY2025" } } },
        { "kind": "widget", "widget": { "id": "h-nav", "type": "page-nav", "props": { "variant": "tabs" } } },
        { "kind": "widget", "widget": { "id": "h-theme", "type": "theme-switch", "props": { "initial": "light" } } }
      ]},
      "root": { "kind": "column", "gap": 0, "children": [

        { "kind": "section", "style": { "background": "var(--strata-panel-bg)", "borderBottom": "1px solid var(--strata-border)" },
          "children": [ { "kind": "widget", "widget": { "id": "notice", "type": "text", "props": { "as": "p",
            "content": "Assembled draft — not reviewed, not filed. Collateral register is SYNTHETIC (seed 20260817) and is never mixed into a measured figure. Public layers are shown exactly as published." } } } ] },

        { "kind": "row", "gap": 24, "style": { "alignItems": "flex-start", "padding": "0 18px 64px" },
          "responsive": { "small": { "style": { "flexDirection": "column", "padding": "0 12px 48px" } } },
          "children": [

          /* ── the narrative column ───────────────────────────────────────────── */
          { "kind": "column", "gap": 28, "style": { "flex": "1 1 560px", "minWidth": 0 }, "children": [

            { "kind": "section", "animate": "fade", "children": [
              { "kind": "widget", "widget": { "id": "hero-q", "type": "text", "props": { "as": "h1",
                  "content": "Which recommended disclosures are evidenced by a real source with a printable vintage — and which are not?" } } },
              { "kind": "widget", "widget": { "id": "hero-body", "type": "text", "props": { "as": "p",
                  "content": "California Health & Safety Code § 38533 requires a climate-related financial risk report, prepared against the filer's chosen framework, and requires it to state which recommendations and disclosures have been compiled and which have not — with the reasons, and the plan. This page is that statement, derived from state rather than asserted." } } }
            ]},

            /* ── THE RACK: the fixed spine ─────────────────────────────────────── */
            { "kind": "card", "children": [
              { "kind": "widget", "widget": { "id": "rack", "type": "table",
                  "props": {
                    "oidField": "OBJECTID",
                    "columns": ["state", "ref", "disclosure", "evidence"],
                    "fieldAliases": { "state": " ", "ref": "TCFD", "disclosure": "Recommended disclosure", "evidence": "Evidence" },
                    "viewportHeight": 460, "resizable": true, "minHeight": 260,
                    "rows": [ /* 11 rows, generated by buildRack() — see §5 step 3 */ ]
                  } } },
              { "kind": "row", "gap": 12, "style": { "flexWrap": "wrap" }, "children": [
                { "kind": "widget", "widget": { "id": "kpi-reach", "type": "kpi",
                    "props": { "label": "Within this product's reach", "value": "4 of 11" } } },
                { "kind": "widget", "widget": { "id": "kpi-evidenced", "type": "kpi",
                    "props": { "label": "● Evidenced", "value": 1, "status": "ok" } } },
                { "kind": "widget", "widget": { "id": "kpi-partial", "type": "kpi",
                    "props": { "label": "◐ Partial", "value": 1, "status": "warn" } } },
                { "kind": "widget", "widget": { "id": "kpi-unevidenced", "type": "kpi",
                    "props": { "label": "○ Unevidenced", "value": 2, "status": "critical" } } },
                { "kind": "widget", "widget": { "id": "kpi-notcoverable", "type": "kpi",
                    "props": { "label": "⊘ Not coverable by a spatial product", "value": 7 } } },
                { "kind": "widget", "widget": { "id": "kpi-age", "type": "kpi",
                    "props": { "label": "Oldest source behind any figure", "value": "1 Jan 2022" } } }
              ]}
            ]},

            /* ── one section per in-reach line item ────────────────────────────── */
            { "kind": "section", "animate": "scroll-reveal", "children": [
              { "kind": "widget", "widget": { "id": "s-stratb-h", "type": "text", "props": { "as": "h2",
                  "content": "Figure 1 · Strategy (b) — where climate risks are concentrated" } } },
              { "kind": "widget", "widget": { "id": "s-stratb-p", "type": "text", "props": { "as": "p",
                  "content": "IFRS S2 ¶13(b) asks for a description of where in the business model and value chain climate-related risks and opportunities are concentrated — for example geographical areas, facilities and types of assets. The reporting geography is the Census tract set published for 1 January 2022; the register placed on it is synthetic." } } },
              { "kind": "widget", "widget": { "id": "btn-stratb", "type": "button",
                  "props": { "label": "Show this figure", "value": "strat-b-concentration", "variant": "primary" } } },
              { "kind": "widget", "widget": { "id": "prov-stratb", "type": "table",
                  "props": { "oidField": "OBJECTID", "columns": ["fact", "value"],
                    "fieldAliases": { "fact": "Provenance", "value": "" }, "viewportHeight": 150,
                    "rows": [
                      { "OBJECTID": 1, "fact": "source",   "value": "FEMA National Risk Index, census tracts (FEMA_NationalRiskIndex) + Census TIGERweb ACS2022 tracts" },
                      { "OBJECTID": 2, "fact": "vintage",  "value": "NRI data version December 2025 (1.20.0) · tract boundaries 1 January 2022" },
                      { "OBJECTID": 3, "fact": "scenario", "value": "none — annualized expected loss, not a return period" },
                      { "OBJECTID": 4, "fact": "method",   "value": "register points joined to tract by TRACTFIPS; value summed per tract; EPSG:4326" }
                    ] } } }
            ]},

            { "kind": "section", "animate": "scroll-reveal", "children": [
              { "kind": "widget", "widget": { "id": "s-mta-h", "type": "text", "props": { "as": "h2",
                  "content": "Figure 2 · Metrics & Targets (a) — amount and percentage of assets vulnerable to physical risk  ◐ partial" } } },
              { "kind": "widget", "widget": { "id": "s-mta-p", "type": "text", "props": { "as": "p",
                  "content": "IFRS S2 ¶29(c) asks for the amount and percentage of assets or business activities vulnerable to climate-related physical risks. Two of the four perils resolve all four provenance facts and two do not — so this line item is PARTIAL, and the pack says which half is which." } } },
              { "kind": "widget", "widget": { "id": "btn-wf-mapped", "type": "button",
                  "props": { "label": "Show the mapped wildfire classes", "value": "mt-a-wildfire-high-vhigh", "variant": "primary" } } },
              { "kind": "widget", "widget": { "id": "btn-wf-all", "type": "button",
                  "props": { "label": "Show all classes, including NonWildland", "value": "mt-a-wildfire-all", "variant": "ghost" } } },
              { "kind": "widget", "widget": { "id": "btn-quake", "type": "button",
                  "props": { "label": "Show where the state has NOT evaluated", "value": "mt-a-quake-unevaluated", "variant": "ghost" } } },
              { "kind": "widget", "widget": { "id": "btn-flood", "type": "button",
                  "props": { "label": "Why the flood lane is unevidenced", "value": "mt-a-flood-unevidenced", "variant": "ghost" } } },
              { "kind": "widget", "widget": { "id": "prov-mta", "type": "table",
                  "props": { "oidField": "OBJECTID", "columns": ["fact", "value"],
                    "fieldAliases": { "fact": "Provenance", "value": "" }, "viewportHeight": 190,
                    "rows": [ /* 4 rows per peril lane — see §3 */ ] } } }
            ]},

            { "kind": "section", "animate": "scroll-reveal", "children": [
              { "kind": "widget", "widget": { "id": "s-strata-h", "type": "text", "props": { "as": "h2",
                  "content": "Strategy (a) · risks over the short, medium and long term  ○ UNEVIDENCED" } } },
              { "kind": "widget", "widget": { "id": "s-strata-p", "type": "text", "props": { "as": "p",
                  "content": "MISSING FACT: vintage and source. The horizon dimension requires a scenario pathway, and the designated pathway source cannot be reached or held inside a bank's perimeter (§4, T13–T15). Nothing is drawn here and nothing is estimated. REMEDIATION: obtain the pathway ensemble under the customer's own licence and re-run this section; until then this recommended disclosure is declared not compiled, with this reason." } } }
            ]},

            { "kind": "section", "animate": "scroll-reveal", "children": [
              { "kind": "widget", "widget": { "id": "s-stratc-h", "type": "text", "props": { "as": "h2",
                  "content": "Strategy (c) · resilience of the strategy under different scenarios  ○ UNEVIDENCED" } } },
              { "kind": "widget", "widget": { "id": "s-stratc-p", "type": "text", "props": { "as": "p",
                  "content": "MISSING FACT: source, vintage and scenario. Same cause as Strategy (a). Note that the regulator's own guidance permits this discussion to be qualitative — so an unevidenced quantitative figure here is a choice not to fabricate, not a failure to comply. REMEDIATION as above." } } }
            ]},

            { "kind": "section", "animate": "scroll-reveal", "children": [
              { "kind": "widget", "widget": { "id": "s-seven-h", "type": "text", "props": { "as": "h2",
                  "content": "The seven this product declares it cannot cover  ⊘" } } },
              { "kind": "widget", "widget": { "id": "s-seven", "type": "table",
                  "props": { "oidField": "OBJECTID", "columns": ["ref", "disclosure", "reason"],
                    "fieldAliases": { "ref": "TCFD", "disclosure": "Recommended disclosure", "reason": "Why a spatial product cannot evidence it" },
                    "viewportHeight": 300, "rows": [ /* 7 rows — see §5 step 3 */ ] } } }
            ]}
          ]},

          /* ── the pinned stage ────────────────────────────────────────────────── */
          { "kind": "column", "gap": 10,
            "style": { "flex": "0 0 46%", "position": "sticky", "top": "0", "height": "100vh", "alignSelf": "flex-start", "paddingTop": "18px" },
            "responsive": { "small": { "style": { "flex": "0 0 auto", "position": "sticky", "top": "0", "height": "46vh", "alignSelf": "auto" } } },
            "children": [
            /* NOTE: a `views` node takes no `id`, and its emitter hardcodes the trigger source to the
               literal string "views" (§4.10, T16b). A connection listening for `viewChange` must use
               `from: "views"` — an id here would be silently ignored and the wire would never fire. */
            { "kind": "views", "nav": "slides", "views": [
              { "id": "fig-1-concentration", "title": "Figure 1 — concentration",
                "content": { "kind": "widget", "widget": { "id": "cap-1", "type": "text", "props": { "as": "p",
                    "content": "FIGURE 1 — where exposure concentrates, by census tract. Source: FEMA NRI (v1.20.0, Dec 2025) on Census tracts (1 Jan 2022). Scenario: none — annualized expected loss. Method: point-in-tract join, EPSG:4326." } } },
                "mapState": { "viewpoint": { "center": [-119.4, 36.8], "zoom": 5.4 },
                  "activeLayers": ["nri-tracts"],
                  "definitionExpression": { "nri-tracts": "STATEABBRV='CA'" } } },
              { "id": "fig-2-physical", "title": "Figure 2 — physical risk",
                "content": { "kind": "widget", "widget": { "id": "cap-2", "type": "text", "props": { "as": "p",
                    "content": "FIGURE 2 — assets in a published wildfire hazard class. Source: CAL FIRE FHSZ, SRA + LRA. Vintage: map dated 2023-09-29 (SRA) and 2025-03-24 (LRA) — two surfaces, two vintages, both printed. Scenario: none; FHSZ is an ordinal hazard class carrying no annual probability. Method: exact point-in-polygon, EPSG:4326." } } },
                "mapState": { "viewpoint": { "center": [-121.6, 38.3], "zoom": 7.2 },
                  "activeLayers": ["fhsz-sra"],
                  "definitionExpression": { "fhsz-sra": "FHSZ_Description IN ('High','Very High')",
                                            "fhsz-lra": "FHSZ_Description IN ('High','Very High')" } } },
              { "id": "fig-3-unevaluated", "title": "Figure 3 — not evaluated",
                "content": { "kind": "widget", "widget": { "id": "cap-3", "type": "text", "props": { "as": "p",
                    "content": "FIGURE 3 — ground the state publishes as NOT EVALUATED for seismic hazard. Shown as context, not as evidence: the source publishes no retrievable date (§4, T8). 'Not evaluated' is a third state and is never drawn as 'no hazard'." } } },
                "mapState": { "viewpoint": { "center": [-119.4, 36.8], "zoom": 5.4 },
                  "activeLayers": ["cgs-unevaluated"],
                  "definitionExpression": { "cgs-unevaluated": "1=1" } } },
              { "id": "fig-4-geography", "title": "Figure 4 — reporting geography",
                "content": { "kind": "widget", "widget": { "id": "cap-4", "type": "text", "props": { "as": "p",
                    "content": "FIGURE 4 — the reporting geography itself, stated once so every figure above can be reconciled to it. Source: Census TIGERweb. Vintage: 'January 1, 2022 vintage', printed by the service. 9,129 CA tracts; the hazard index carries 9,106 (§4, T10)." } } },
                "mapState": { "viewpoint": { "center": [-119.4, 36.8], "zoom": 5.2 },
                  "activeLayers": ["ca-tracts"],
                  "definitionExpression": { "ca-tracts": "STATE='06'" } } }
            ]},
            /* the map is wrapped in a `section`, because <StrataApp> spreads only `widget.props`
               onto a widget and its wrapper is display:contents — a sibling `style` key on a
               WidgetSpec is silently ignored, so the flex box has to be a container. */
            { "kind": "section", "mode": "fixed",
              "style": { "flex": "1 1 auto", "minHeight": 0, "borderRadius": 10, "overflow": "hidden", "padding": 0 },
              "children": [
              { "kind": "widget", "widget": { "id": "stage", "type": "map",
                  "props": { "config": { "$ref": "layers.json" },
                    "mapControls": { "scale": true } } } }
            ]}
          ]}
        ]}
      ]}
    },

    {
      "id": "pack", "title": "Pack", "type": "fixed",
      "root": { "kind": "row", "gap": 18, "style": { "padding": 18, "height": "100%" }, "children": [
        { "kind": "card", "style": { "flex": "0 0 340px" }, "children": [
          { "kind": "widget", "widget": { "id": "cover", "type": "text", "props": { "as": "p",
              "content": "COVER — Framework: TCFD (June 2017). Period: FY2025. 11 recommended disclosures · 4 in reach · 1 evidenced · 1 partial · 2 unevidenced · 7 not coverable. Oldest source behind any figure: 1 January 2022. Assembled draft — not reviewed, not filed." } } }
        ]},
        { "kind": "column", "gap": 12, "style": { "flex": "1 1 auto", "minWidth": 0 }, "children": [
          { "kind": "widget", "widget": { "id": "sheets", "type": "table",
              "props": { "oidField": "OBJECTID", "columns": ["n", "sheet", "state", "strip"],
                "fieldAliases": { "n": "#", "sheet": "Sheet", "state": "State", "strip": "Provenance strip" },
                "rows": [ /* derived from the same resolver as the rack */ ] } } },
          { "kind": "widget", "widget": { "id": "pack-export", "type": "pack-export",
              "props": { "title": "Climate-related financial risk report — evidence pack",
                         "framework": "TCFD (June 2017)", "period": "FY2025", "mapId": "stage" } } },
          { "kind": "widget", "widget": { "id": "pack-fallback", "type": "print",
              "props": { "mapId": "stage", "title": "Evidence figure" } } }
        ]}
      ]}
    }
  ],
  "connections": [ /* §2.5 */ ]
}
```

### 2.4 `ThemeSpec`, with measured contrast

`mode: "light"`. Print is the destination and the reader is a preparer, a reviewer or a signatory reading a
document — not an operator watching a wall. The accent is a restrained ink-blue that never competes with
the four status colours, and **each status is paired with a glyph** (`● ◐ ○ ⊘`) so the rack survives
greyscale printing, colour-blind readers, and a photocopied appendix.

```jsonc
"theme": {
  "mode": "light",
  "colors": {
    "primary":   "#12508F",   // accent — links, the "Show this figure" button
    "success":   "#186A3B",   // ● evidenced
    "warning":   "#7A5200",   // ◐ partial
    "danger":    "#A0201C",   // ○ unevidenced
    "secondary": "#4A4A57",   // ⊘ not coverable — deliberately not alarming
    "info":      "#12508F",
    "light":     "#FFFFFF",
    "dark":      "#101418"
  },
  "fonts": { "scale": "default" },
  "variables": {
    "--strata-app-bg":   "#FFFFFF",
    "--strata-panel-bg": "#F4F6F9",
    "--strata-fg":       "#101418",
    "--strata-muted":    "#4A5361",
    "--strata-border":   "#7E8795",
    "--strata-mono":     "ui-monospace, SFMono-Regular, Menlo, monospace"
  },
  "basemap": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" }
}
```

The dark counterpart (applied by `theme-switch`, whose `initial` is set to `"light"` to match `theme.mode`):
`--strata-app-bg #0F1319` · `--strata-panel-bg #171C25` · `fg #E9EDF3` · `muted #A3ACBB` · `border #616E7E`
· primary `#79B4F5` · success `#5CCE86` · warning `#E5B24B` · danger `#F28B86` · secondary `#AAB1BF`.

**Contrast — measured with the WCAG 2.x relative-luminance formula, not eyeballed.** Every informational
token is checked against **both** surfaces it can sit on (the app background and the panel background):

| Token | LIGHT on `#FFFFFF` | LIGHT on `#F4F6F9` | DARK on `#0F1319` | DARK on `#171C25` |
|---|---|---|---|---|
| `fg` | **18.50:1** | **17.09:1** | **15.85:1** | **14.54:1** |
| `muted` | **7.77:1** | **7.18:1** | **8.14:1** | **7.46:1** |
| `primary` | **8.17:1** | **7.55:1** | **8.57:1** | **7.86:1** |
| `success` ● evidenced | **6.64:1** | **6.13:1** | **9.43:1** | **8.65:1** |
| `warning` ◐ partial | **6.92:1** | **6.39:1** | **9.58:1** | **8.79:1** |
| `danger` ○ unevidenced | **7.73:1** | **7.14:1** | **7.82:1** | **7.17:1** |
| `secondary` ⊘ not coverable | **8.72:1** | **8.05:1** | **8.65:1** | **7.93:1** |
| `border` (non-text, 3:1 floor) | 3.63:1 | 3.35:1 | 3.58:1 | 3.29:1 |

**Every informational state clears 4.5:1 in both modes**, worst case 6.13:1; the border clears the 3:1
non-text floor in both. The measurement script is `app/scripts/contrast.ts` and runs in the Vitest suite
(§6, check 8) so a token change cannot regress it silently.

**Map colours are identical in both themes** — the class meaning is carried by the legend *label* (drawn in
`fg`, measured above), never by hue alone. Polygon fills use alpha 40/255 per the house rule so overlapping
published surfaces stay readable:

| Class | Fill (both modes) |
|---|---|
| FHSZ Very High | `#D55E00` @ 40/255 |
| FHSZ High | `#E69F00` @ 40/255 |
| FHSZ Moderate | `#0072B2` @ 40/255 |
| FHSZ NonWildland — *mapped and found low, not unmapped* | `#009E73` @ 40/255, hatched |
| CGS Unevaluated Area — *the state has not looked* | `#4A4A57` @ 32/255, diagonal hatch |

### 2.5 Connections — the wiring table

Floor is 3; this ships **ten**, and every one fires against a trigger the source widget actually emits
(`button` → `buttonClick`, `views` → `viewChange`, `table` → `rowSelect` — all verified in the shipped
code, §4.10 and T16).

| # | from | trigger | to | action | options | User-visible behaviour |
|---|---|---|---|---|---|---|
| 1 | `views` ⚠ | `viewChange` | — | `message` | `{text:"Figure changed. The provenance strip under the figure names its source, vintage, scenario and method.", level:"info"}` | Stepping the stage announces that the strip moved with it, so a reader never reads a figure against the previous figure's provenance. **`from` must be the literal `"views"`** — the `views` node hardcodes that as its trigger source and takes no `id`, so a node-id `from` never matches and the wire silently never fires (§4.10, T16b). |
| 2 | `btn-stratb` | `buttonClick` | `stage` | `filter` | `{layerId:"nri-tracts", where:"STATEABBRV='CA' AND BUILDVALUE > 0"}` | *Show this figure* scopes the concentration figure to tracts with published building value; tracts with none stay visible and unshaded rather than vanishing. |
| 3 | `btn-stratb` | `buttonClick` | — | `setUrlParam` | `{param:"figure"}` | The URL gains `?figure=strat-b-concentration`. A reviewer opening that link lands on the same figure. |
| 4 | `btn-wf-mapped` | `buttonClick` | `stage` | `filter` | `{layerId:"fhsz-sra", where:"FHSZ_Description IN ('High','Very High')"}` | The State Responsibility Area half scopes to the mapped hazard classes. |
| 5 | `btn-wf-mapped` | `buttonClick` | `stage` | `filter` | `{layerId:"fhsz-lra", where:"FHSZ_Description IN ('High','Very High')"}` | The Local Responsibility Area half scopes with it — **one figure, two services, two vintages**, both printed in the strip. |
| 6 | `btn-wf-mapped` | `buttonClick` | — | `setUrlParam` | `{param:"figure"}` | `?figure=mt-a-wildfire-high-vhigh`. |
| 7 | `btn-wf-all` | `buttonClick` | `stage` | `filter` | `{layerId:"fhsz-lra", where:"1=1"}` | Release. `NonWildland` returns to the map, so *mapped and found low* is visibly a different state from *never mapped* — the distinction a disclosure depends on. |
| 8 | `btn-quake` | `buttonClick` | `stage` | `filter` | `{layerId:"cgs-unevaluated", where:"1=1"}` | Draws the polygons the state publishes to say it has **not evaluated** that ground. |
| 9 | `btn-quake` | `buttonClick` | — | `message` | `{text:"Seismic lane is UNEVIDENCED: the CGS zone layers publish no retrievable date. Shown as context, not as evidence.", level:"warn"}` | A warning note accompanies the figure so it can never be mistaken for evidence. |
| 10 | `rack` | `rowSelect` | — | `setUrlParam` | `{param:"item"}` | Selecting a rack row deep-links that requirement (`?item=4`). Clicking it again releases it and clears the param — adopt and release, both visible. |

**Deliberately NOT wired, with the reason** — `stage` `extentChange` → `showStatistics` on a KPI. It is the
cheapest way to make an app feel live, and it is **wrong here**: a disclosure figure must not change when
the reader pans. Every number in this app is portfolio-total at a stated date, and the moment a headline
recomputes on viewport the pack stops being reproducible. This omission is a design decision and is stated
on the method sheet.

### 2.6 The pack, and the one widget that does not exist yet

Composing the pack needs one thing the registry cannot do: **a multi-page print document in which every
page carries its own provenance strip.** The shipped `print` widget calls `exportPDF` with `legend:false`
and no `attribution`, so its PDF has neither a legend nor a strip; and `composeAtlasHtml`'s page type is
`{title, image}` with no footer slot (§4, T18). So the pack is declared under the freestyle charter as an
**app-local widget**, registered with `mergeRegistry` — no core change.

**New widget — `pack-export`**

| | |
|---|---|
| **Registry key** | `pack-export` |
| **Purpose** | Compose the ordered evidence pack — a cover sheet plus one sheet per framework line item, each carrying its figure, its evidence rows and its **provenance strip** — and hand it to the browser print dialog. |
| **Props** | `title` · `framework` · `period` · `mapId?` (defaults to the first map) · `items?` (the resolved line items; defaults to the module's own `resolveEvidence()` output) |
| **Emitted triggers** | `buttonClick` (payload `{value:"pack"}`), so a connection can deep-link or log the build. |
| **Honored actions** | none — it is a source, not a sink. |
| **`dataSource` shape** | none. It reads the resolved line items, which come from the same function that fills the rack, so the pack and the rack cannot disagree. |
| **Implementation** | `@strata/export`'s **pure, shipped builders** — `legendHtml`, `scalebarSvg`, `northArrowSvg`, `printLayoutCss`, `esc` — plus `exportImage({map})` per figure, assembled into one HTML document. Nothing unshipped is assumed; only the *composition* is app-local. |
| **Visual contract** | `--strata-*` tokens only; states from the theme stylesheet; LTR. |
| **Fallback, named** | The shipped **`print`** widget stays in the layout beside it (PNG + a composed single-figure PDF of the current stage). Until `pack-export` is registered the pack page shows `print` plus a `placeholder` labelled *"Composed pack — app-local widget, see §2.6"*. The app ships either way. |

**This is not a tray.** The reader adds nothing. The sheet list is derived from the rack by the same
resolver, in framework order, and a line item's state decides whether its sheet is a figure or a declared
gap. Remove the resolver and there is no pack at all.

### 2.7 Capability sweep

Every major capability, and where this design uses it — or the reason it is deliberately not used.

| Capability | Used here / why not |
|---|---|
| **Widgets — layout & structure** (`card`, `divider`, `swipe`, `controller`, `placeholder`) | `card` for the rack and the pack cover. `placeholder` labels the `pack-export` gap until it is registered. **`swipe` deliberately not used** — a swipe divider is a scenario-comparison device and is prohibited by §2.0. `controller` not used: this app has no summonable tool belt, and a floating toolbar would read as an operator console. |
| **Widgets — map** (`map`, `legend`, `layer-panel`, `basemap`, `measure`, `draw`, `status-bar`, `bookmarks`, `near-me`, `add-data`, `elevation`) | `map` is the stage; `legend` and the layers/basemap drawers come from the standard map-controls cluster — always on, fixed top-right (zoom in · zoom out · home | layers · basemap · legend · full screen), configured by `map.props.mapControls` (`{ "scale": true }`, no optional tools). The drawers are **resizable** (the library grip, 260–520 px by drag or arrow key, clamped to the stage; the dragged width is session state). `Esc` closes a popup first (the feature popup and the splash), then an open drawer, then the app's own steps (isolation → class filters → selection). The basemap is the catalog's faint-shading pair `vt-gray` / `vt-gray-dark` (keyless, commercial-ok): the figure is a 150/255-alpha choropleth, and OpenStreetMap's coloured ground showed through it. **`measure`/`draw` not used** — a disclosure figure is a published computation, not something a reader re-measures on screen; an ad-hoc measurement in a regulatory artefact is a liability. **`near-me` not used**: proximity is not a question this app asks, and a ring would be a straight-line buffer nobody needs. **`add-data` not used**: the evidence base is fixed for a reporting period; letting a reader add a layer breaks reproducibility. `bookmarks` not used — the `views` slides already carry the saved states, with captions. `elevation` not relevant. |
| **Widgets — data** (`table`, `chart`, `carto`, `filter`, `query`, `date-filter`, `feature-info`, `data-actions`) | `table` three times: the rack, each provenance strip, and the pack sheet list — a strip is *data*, so it exports with the rest. **`chart` not used**: four line items do not make a chart, and a bar of "how evidenced are we" would assert exactly the thing this app derives. **`carto`/`filter`/`query` not used** — an interactive cross-filter is the collateral-exploration device prohibited by §2.0, and a reader-driven filter would make the pack irreproducible. **`date-filter` not used**: there is no time-aware layer here; the "date" that matters is a *publication* date, which is provenance, not a filter. **`feature-info` not used** — the rack table's payload carries no `layerId`, so a `feature-info` bound to it would resolve nothing; popups on the stage do this job. **`data-actions` not used**: its menu offers export/zoom on an arbitrary selection, which is exactly the ad-hoc extraction a disclosure must not contain. |
| **Widgets — basic/media/KPI** (`text`, `image`, `embed`, `video`, `button`, `menu`, `list`/`gallery`, `kpi`, `gauge`, `sparkline`, `stacked-bar`, `share`, `theme-switch`, `lang-switch`, `page-nav`) | `text` throughout (editorial silhouette); `button` drives every figure; `kpi` ×6 for the derived counters and the evidence age; `page-nav` and `theme-switch` in the header. **`gauge` not used** — a dial implies a target and a continuum; coverage here is a count of discrete published items. **`sparkline`/`stacked-bar` not used**: both imply a trend or a composition over time, and this app reports one period. **`image`/`video`/`embed` not used** — no external asset may be fetched from inside a bank's perimeter, and an embedded iframe is precisely the external call §2.0 forbids. **`menu` not used**: the only candidate control was a framework selector, and §2.0 rules that the framework is a reporting-period setting, not a control. `share` not used — `setUrlParam` already produces the reviewer link, and a share panel implies publishing a draft. **`list`/`gallery` not used**: the rack is tabular by nature and must sort and export. |
| **Widgets — analysis** (`analysis`, `weighted-overlay`) | **Not used.** A reader-run Turf operation would produce a number with no provenance strip — the one thing this app exists to prevent. All spatial computation happens at build time, is recorded on the method sheet, and is reproducible from §4. |
| **Layout nodes** (`row`, `column`, `grid`, `section`, `card`, `accordion`, `flow-row`, `splitter`, `panel`, `window`, `views`) | `row`/`column`/`section`/`card` build the scroll page; `views` (`nav:"slides"` + `mapState`) is the figure stepper. **`splitter` not used** — the stage is not a resizable pane of a two-content split; it is a pinned figure, and a draggable divider would invite a reader to hide the evidence. **`panel` not used**: nothing here is a dismissible tool drawer. **`window` not used** — a modal over a disclosure figure hides the thing being evidenced. **`accordion` not used**: collapsing a line item is exactly how the market currently hides its gaps. **`grid` not used** — a per-peril inset grid is a prohibited sibling device (§2.0). |
| **`views` + `mapState`** | **The stage's engine.** Four views, each with `viewpoint`, `definitionExpression` and `activeLayers`. This is the only shipped primitive that can set a viewpoint declaratively, which is why the figure stepper — not the scroll position — is the authoritative driver (§7, gap 4). |
| **Scroll pages / multi-page** | `type:"scroll"` for the story page and `type:"fixed"` for the pack page, with a `page-nav` header — the shipped combination. |
| **Trigger → action matrix** | Ten connections across `buttonClick`, `viewChange`, `rowSelect` → `filter`, `setUrlParam`, `message`. **`extentChange → showStatistics` deliberately refused** (§2.5). **`export` action not used** — it has no dispatcher in `defaultDispatchers`, so the connection would be a silent no-op (§7, gap 1); the pack is built by the widget instead. **`navigate{viewId}` not used** — `<StrataApp>` ignores `viewId` (§7, gap 2). **`sketchComplete`/`selectByGeometry`, `timer`/`refresh`, `updateRecord` not used**: no sketching, no live refresh, no write path — all three are forbidden by §2.0. |
| **DataSource linking** (`sourceId`, `layerId`, `fromWidget`) | The stage's layers auto-wrap from `layers.json`. **`sourceId` not used** — `<StrataApp>` exposes no way to pre-register a source, so `FileDataSource`/`RestDataSource` are unreachable from an `AppLayout` (§7, gap 6). **`fromWidget` not used** — `table` does not publish an output; only `query` and `analysis` do (§7, gap 6). The rack and its counters are therefore derived at layout-build time by one shared resolver (§5 step 3), which is what makes the counter honest: change `framework-items.json` and the denominator moves. |
| **`@strata/processing`** (buffer, hexbin, hotspot, overlay, weighted-overlay) | **Not used at runtime.** The only spatial operation this app needs is exact point-in-polygon, computed at build time and recorded on the method sheet. Hexbin and hotspot would invent a surface the published sources do not have; a weighted overlay would blend a regulator's published class with a modelled index, which §3's guard forbids outright. |
| **Plugins — search** | **Not used.** No address search: a single-address verdict is a prohibited sibling device, and a geocoder is an external call the app cannot make from inside the perimeter. |
| **Plugins — routing / isochrones** | **Not used, and could not be.** No drive-time claim is made anywhere, and no self-hosted routing engine is named. |
| **Plugins — time slider** | **Not used.** No layer here is time-aware. The dates that matter are *publication* dates carried in provenance strips, not a temporal filter — and a slider would imply the disclosure figure moves. |
| **Plugins — status bar** | Used via `map.props.controls.scale`; the coordinate/zoom readout sits bottom-right. Deliberately **never** used for a caveat — the notice bar carries anything true for as long as the data is on screen. |
| **Export / atlas / report** | `@strata/export`'s pure builders back the `pack-export` widget (§2.6); `print` is the shipped fallback. **`exportAtlas` not used directly** — its page type has no per-page attribution slot, so it cannot carry a provenance strip (§7, gap 5). `exportSpec` is used once, on the method sheet, to publish the exact `layers.json` behind the pack. |
| **Arcade** | **Not used.** Every displayed value is a published field or a build-time computation recorded on the method sheet. An expression evaluated at draw time is a computation with no provenance, which is the failure this app exists to remove. |
| **Structured theme** (roles, type scale, motion, states) | Full `ThemeSpec` with eight roles, `fonts.scale`, and `theme.basemap` pinning the light/dark pair. Motion limited to `fade` on the hero and `scroll-reveal` on sections; the map container is never animated. |
| **i18n / bilingual** | **Deliberately not used: English-only product decision.** The app ships one language. No `lang-switch` widget, no `I18nProvider` Arabic locale, no RTL mirroring, no bilingual field aliases and no bilingual popup or legend labels. Text direction is LTR throughout, and every label, alias, KPI caption, chip, export header and PDF string is English. The research did surface a genuine Arabic-reading audience for this standard; it is recorded in §1 as a finding and is **not** designed for here. |
| **App shell** (`header`, `footer`, `splash`) | `header` on both pages (title, framework + period, `page-nav`, theme). `splash` carries the scope statement once, `once:true`. **`footer` not used** — the persistent notice bar sits at the top of the body where it is read before the figures, not after them. |
| **Responsive** | `responsive.small` on the one side-by-side row flips it to a column and re-pins the stage at `46vh`; the rack table scrolls inside its own container. |
| **Panels resizable** | The rack and the provenance strips are `PanelShell`-based `table` widgets and keep their default grips (`resizable:true`), bounded by `minHeight`. Nothing is locked, so no `resizable:false` needs a reason. |

---

## 3. Data sources

**The rule that gates this section, and it is this app's own:** *every layer must carry a **retrievable
publication date**. A figure whose source date cannot be printed under it does not go in the pack, and the
line item it was meant to evidence stays **unevidenced** on the rack, with the reason.* §4 applies that rule
and **two lanes fail it** — that is a finding, not a defect in the design.

**Public data is never synthesized.** A lane with no source renders empty with its citation. Only the
collateral register is generated, and it is seeded, derived from published aggregates rather than from
geometry, filtered so it cannot attach to the wrong features, and labelled on screen.

### 3.1 The framework line items — the spine, and the one real thing on the page

| | |
|---|---|
| **Role** | The fixed denominator. Eleven rows, transcribed verbatim; **never invented, never abridged.** |
| **Authority** | *Recommendations of the Task Force on Climate-related Financial Disclosures*, June 2017, Figure 4 ("Recommendations and Supporting Recommended Disclosures"), report page 14. |
| **URL** | `https://assets.bbhub.io/company/sites/60/2021/10/FINAL-2017-TCFD-Report.pdf` — **74 pages, 2,515,704 bytes, HTTP 200** (2026-08-17). |
| **Companion authority** | IFRS S2 *Climate-related Disclosures*, issued June 2023 — `https://www.ifrs.org/content/dam/ifrs/publications/html-standards-issb/english/2023/issued/issbs2.html`, **HTTP 200, 473,763 bytes** (2026-08-17). Supplies the paragraph-level requirements each in-reach item is answered against: **¶13(b)** concentration, **¶22** climate resilience via scenario analysis, **¶29(b)/(c)** amount and percentage of assets vulnerable to transition / physical risk. |
| **Statutory framing** | CARB, *Climate Related Financial Risk Disclosures: Draft Checklist* — `https://ww2.arb.ca.gov/sites/default/files/2025-09/Climate%20Related%20Financial%20Risk%20Report%20Checklist.pdf`, **6 pages, 170,988 bytes, HTTP 200** (2026-08-17). Section 1 is the reason the rack exists. |
| **Fields used** | `ref` (e.g. `Strategy (b)`) · `disclosure` (the verbatim sentence) · `pillar` · `reach` (`full`\|`partial`\|`none`) · `reason` (for `none`) · `figures[]` (each with `source`, `vintage`, `scenario`, `method`). |
| **Vintage** | **June 2017** for the eleven; **June 2023** for IFRS S2; **2 September 2025** for the CARB checklist. All three are stated on the method sheet. |
| **Trap** | **T1** — the TCFD's own canonical URL is dead. `https://www.fsb-tcfd.org/wp-content/uploads/2017/06/FINAL-2017-TCFD-Report.pdf` returns **HTTP 404**; the TCFD disbanded in October 2023 and the report survives on the secretariat's asset host. **The denominator's own address has already rotted** — pin the working URL, record the read date, and ship the transcription with the app rather than fetching it. |

### 3.2 Public layers

Each row is a layer in `layers.json`. **Nothing here is fetched at runtime from outside the perimeter for
the first time** — every one has a bulk path recorded in §4 so it can live inside the bank's network.

| # | Role | Authority | URL | Fields used | Vintage — is it retrievable? | Trap |
|---|---|---|---|---|---|---|
| 1 | **Multi-peril exposure in dollars** — the only surface on which flood, quake and wildfire are commensurable. Evidences IFRS S2 ¶13(b) concentration. | FEMA, National Risk Index (AGOL org `FEMA_NationalRiskIndex`) | `https://services.arcgis.com/XG15cJAlne2vxtgt/arcgis/rest/services/National_Risk_Index_Census_Tracts/FeatureServer/0` | `TRACTFIPS` `POPULATION` `BUILDVALUE` `EAL_VALT` `IFLD_*` `ERQK_*` `WFIR_*` `CFLD_*` | ⚠ **two hops away, in prose.** Not in the layer, not in `copyrightText` (empty). Only the AGOL item description carries *"National Risk Index Data Version: December 2025 (1.20.0)"*. | **T2 T3 T4 T11** |
| 2 | **Wildfire hazard class — State Responsibility Area.** Half of the ¶29(c) physical-risk figure. | CAL FIRE (PRC §4201-4204) | `https://services1.arcgis.com/jUJYIo9tSA7EHvfZ/arcgis/rest/services/FHSZSRA_23_3/FeatureServer/0` | `FHSZ` `FHSZ_Description` `SRA` | ✅ **in the service**: *"map dated September 29, 2023, as adopted on January 31, 2024 and implemented on April 1, 2024."* | **T7** |
| 3 | **Wildfire hazard class — Local Responsibility Area.** The other half. | CAL FIRE | `https://services1.arcgis.com/jUJYIo9tSA7EHvfZ/arcgis/rest/services/FHSALRA25_v1_All/FeatureServer/0` | `FHSZ_Description` `SRA` | ✅ **in the service**: *"map dated March 24, 2025."* | **T5 T6 T7** |
| 4 | **Seismic — Zone of Required Investigation.** Intended for the quake lane of ¶29(c). | California Geological Survey (PRC §2690 et seq.) | `https://services.gis.ca.gov/arcgis/rest/services/GeoscientificInformation/Liquefaction/MapServer/0` | *(no attributes — inside/outside only)* | ❌ **none, anywhere.** Dateless description, empty `copyrightText`, no `editingInfo`. **⇒ this lane is UNEVIDENCED.** | **T8 T9 T20** |
| 5 | **Seismic — Unevaluated Areas.** The third state: ground the state publishes to say it has *not* looked. Drawn as context, never as evidence. | California Geological Survey | `https://services.gis.ca.gov/arcgis/rest/services/GeoscientificInformation/Liquefaction/MapServer/4` | *(geometry only)* | ❌ **none.** | **T8 T9** |
| 6 | **Flood hazard areas.** Intended for the flood lane of ¶29(c). The only reachable CA flood surface that can give a three-state answer, because it carries `X`. | Cal OES, republishing FEMA DFIRM content | `https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/FEMA_Flood_Hazard_Areas/FeatureServer/3` | `FLD_ZONE` `ZONE_SUBTY` `SFHA_TF` `DFIRM_ID` `VERSION_ID` `SOURCE_CIT` | ❌ **none at any level** — not the layer, not the AGOL item (description empty, `accessInformation` empty), not the feature. **⇒ this lane is UNEVIDENCED.** | **T12** |
| 7 | **Reporting geography.** The tract set every figure is reconciled to, stated once. | U.S. Census Bureau, TIGERweb | `https://tigerweb.geo.census.gov/arcgis/rest/services/TIGERweb/tigerWMS_ACS2022/MapServer/6` | `GEOID` `STATE` `COUNTY` `TRACT` `BASENAME` `INTPTLAT` `INTPTLON` | ✅ **in the service**: *"Census Tracts; January 1, 2022 vintage."* This is the **oldest** printable date in the pack and therefore the evidence-age headline. | **T10 T11** |

### 3.3 The lane that disqualified itself

| | |
|---|---|
| **Role it was designated for** | Scenario pathways — the horizon dimension behind TCFD **Strategy (a)** and the resilience assessment behind **Strategy (c)** / IFRS S2 ¶22. |
| **Authority** | NGFS long-term climate scenarios, **Phase V / version 5, published November 2024**, distributed through the IIASA Scenario Explorer. |
| **URLs probed** | `https://www.ngfs.net/ngfs-scenarios-portal/` · `https://www.ngfs.net/ngfs-scenarios-portal/data-resources` · `https://data.ece.iiasa.ac.at/ngfs/` · `https://data.ene.iiasa.ac.at/ngfs` · `https://zenodo.org/api/records/7085758` |
| **Verdict** | **DISQUALIFIED — three times over.** (i) The DOI-citable Zenodo record carries **zero files** and says *"Please do not request a data download here."* (ii) The Explorer is a JavaScript single-page app behind a Cloudflare challenge, and the NGFS portal's own data link is **`.../ngfs/#/login?redirect=%2Fworkspaces`** — a login route. It cannot be reached by an automated build job, still less by a browser inside a bank's network. (iii) NGFS's own data-resources page states that **Kotz et al. (2024), the paper underpinning the Phase V physical-risk estimates, has been retracted from *Nature***, and names the affected variables. |
| **Design consequence** | **Strategy (a)** and **Strategy (c)** render **unevidenced**, with the reason and the remediation printed on screen and in the pack. Nothing is drawn, nothing is estimated, and no pathway name appears anywhere in the app. This is the app working: a source that cannot be held, cannot be dated, and has had its physical-risk basis withdrawn is not evidence, and the regulator's own checklist asks a filer to say so. |
| **Trap** | **T13 T14 T15** |

### 3.4 The proprietary lane — synthetic, seeded, labelled

| | |
|---|---|
| **What** | A collateral register: point location, exposure amount, product, valuation date. |
| **Seed** | **`20260817`**, recorded here so the numbers reproduce exactly on any machine. |
| **Derivation** | Count and value distribution derived from **published aggregates**, never from published geometry: FFIEC HMDA, California, 2023, action taken = originated — **433,460 originations, $231.68 bn**, per-purpose means home purchase $659,213 · refinancing $888,696 · cash-out refinancing $386,229 · other $248,158 · home improvement $167,655. Positions are seeded **within tracts, in proportion to published NRI `BUILDVALUE`**, and are **never snapped to real parcels**. |
| **Label** | *"Collateral register is SYNTHETIC (seed 20260817)"* in the persistent notice bar, on every provenance strip that touches it, and on every exported sheet. **Never in the status line.** |
| **The hard rule** | A synthetic number is **never mixed into a figure that is measured.** The tract-level hazard classes, the NRI dollar losses and the tract counts are measured and are reported as measured; the register's amounts are reported separately and always carry the label. Where the two must appear in one sentence, the sentence names both. |
| **Not available** | **T21** — the FFIEC endpoint publishes **no LTV distribution**: an unsupported `variables` parameter is silently ignored and the ungrouped aggregation is returned with HTTP 200. Any LTV in the register is therefore an **assumption**, labelled as one on the method sheet, and is not used in any figure. |

### 3.5 The guard that overrides everything else in this section

> **Never blend a modelled index into a class a regulator publishes.** FEMA NRI's wildfire rating and CAL
> FIRE's Fire Hazard Severity Zone are two different statements about the same ground, and §4 measures them
> disagreeing on 85 tracts carrying $43.6 bn. They travel as **separate, labelled lanes** with separate
> provenance strips. Nothing in this app averages them, scores them together, or resolves the disagreement.

---

## 4. Verify

*Every block below is **literal terminal output**. Probes run 2026-08-16 and 2026-08-17 on Windows/Git-Bash,
`curl 8.18.0` (schannel TLS). Traps are numbered **T1…T21** and are cited from §3, §5 and §6.*

### 4.0 The probe this recipe owns — does each source publish a retrievable publication date?

*This is the gating probe. It runs the seven-step check's identity step against every layer and then asks
the one question a disclosure needs: can a date be printed under a figure drawn from this layer?*

```
### VINTAGE PROBE  FEMA NRI census tracts
### https://services.arcgis.com/XG15cJAlne2vxtgt/arcgis/rest/services/National_Risk_Index_Census_Tracts/FeatureServer/0
  description carries a date : no
  copyrightText              : (EMPTY)
  editingInfo                : {"lastEditDate": 1765872640702, "schemaLastEditDate": 1765872640702, "dataLastEditDate": 1765870818438}

### VINTAGE PROBE  CAL FIRE FHSZ SRA 2023
### https://services1.arcgis.com/jUJYIo9tSA7EHvfZ/arcgis/rest/services/FHSZSRA_23_3/FeatureServer/0
  description carries a date : YES
    Fire Hazard Severity Zone classes from the map dated September 29, 2023, as adopted on January 31, 2024 and implemented on April 1, 2024
  copyrightText              : Datasets from numerous sources were used in the modeling process.
  editingInfo                : {"lastEditDate": 1751056245660, "schemaLastEditDate": 1751056245660, "dataLastEditDate": 1751056245660}

### VINTAGE PROBE  CAL FIRE FHSZ LRA 2025
### https://services1.arcgis.com/jUJYIo9tSA7EHvfZ/arcgis/rest/services/FHSALRA25_v1_All/FeatureServer/0
  description carries a date : YES
    Fire Hazard Severity Zone classes from the map dated March 24, 2025
  copyrightText              : Datasets from numerous sources were used in the modeling process.
  editingInfo                : {"lastEditDate": 1770053647455, "schemaLastEditDate": 1757523815712, "dataLastEditDate": 1757523815712}

### VINTAGE PROBE  Cal OES FEMA Flood Haz Areas
### https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/FEMA_Flood_Hazard_Areas/FeatureServer/3
  description carries a date : no
  copyrightText              : (EMPTY)
  editingInfo                : {"lastEditDate": 1736283352138, "schemaLastEditDate": 1736283352138, "dataLastEditDate": 1736283352138}

### VINTAGE PROBE  CGS Liquefaction ZoRI
### https://services.gis.ca.gov/arcgis/rest/services/GeoscientificInformation/Liquefaction/MapServer/0
  name         : Liquefaction Zone of Required Investigation
  description carries a date : no
  copyrightText: 'California Geological Survey'
  editingInfo  : None

### VINTAGE PROBE  CGS Unevaluated Areas
### https://services.gis.ca.gov/arcgis/rest/services/GeoscientificInformation/Liquefaction/MapServer/4
  description carries a date : no
  copyrightText              : (EMPTY)
  editingInfo                : (absent)

### VINTAGE PROBE  Census TIGERweb tracts ACS2022
### https://tigerweb.geo.census.gov/arcgis/rest/services/TIGERweb/tigerWMS_ACS2022/MapServer/6
  description carries a date : YES
    Census Tracts; January 1, 2022 vintage
  copyrightText              : Source: U.S. Census Bureau
  editingInfo                : (absent)
```

```
=== the epoch timestamps, converted ===
NRI lastEditDate           2025-12-16 08:10:40 UTC
NRI dataLastEditDate       2025-12-16 07:40:18 UTC
SRA lastEditDate           2025-06-27 20:30:45 UTC     <-- map is dated 2023-09-29
LRA lastEditDate           2026-02-02 17:34:07 UTC     <-- map is dated 2025-03-24
LRA dataLastEditDate       2025-09-10 17:03:35 UTC
CalOES flood lastEditDate  2025-01-07 20:55:52 UTC
```

```
=== FEMA NRI — the AGOL item, one hop from the service ===
$ curl -A "Mozilla/5.0" "https://www.arcgis.com/sharing/rest/content/items/9da4eeb936544335a6db0cd7a8448a51?f=json"
HTTP 200  bytes=38347
title             : National Risk Index Census Tracts
owner             : FEMA_NationalRiskIndex
created           : 2021-10-26
modified          : 2025-12-18
accessInformation : Federal Emergency Management Agency

  ... and buried in the item's HTML description:
      "National Risk Index Data Version: December 2025 (1.20.0)"
      "The source of the boundaries for counties and Census tracts are based on the
       U.S. Census Bureau's 2021 TIGER/Line ..."
```

```
=== Cal OES FEMA Flood Hazard Areas — the AGOL item ===
serviceItemId : 8ce81773c5e64029ae8292f7c229dca4
title            : FEMA Flood Hazard Areas
owner            : Eric.Howard@CalOES.ca.gov_CalEMA
created/modified : 2025-01-07 / 2025-01-07
accessInformation: ''
description[:500]:                       <-- EMPTY

=== and the service has exactly one layer, so there is no FIRM-panel layer to read EFF_DATE from ===
  /3  Flood Hazard Areas
```

```
=== is the flood vintage on the FEATURE instead? ===
$ .../FeatureServer/3/query?where=1=1&groupByFieldsForStatistics=VERSION_ID&outStatistics=[count]
HTTP 200
  distinct=19
    '1.1.1.0' 38663 · '2.6.3.3' 8905 · '2.3.3.2' 5635 · '2.3.2.0' 5438 · '2.3.3.3' 5105
    '2.3.3.0' 2046 · '2.1.3.0' 1422 · '2.4.3.0' 1108 · '2.1.1.0' 671 · '2.6.4.6' 555 ...

$ ...&groupByFieldsForStatistics=SOURCE_CIT
HTTP 200
  distinct=1214
    '06027C_STUDY2' 8874 · '06073C_FIRM1' 2524 · '06051C_STUDY1' 1839 · '06025C_STUDY1' 1803
    '06067C_STUDY2' 1739 · '06037C_STUDY10' 1281 · '06061C_STUDY3' 1279 · '06037C_STUDY6' 1137
    'NP' 1119 · '06111C_STUDY9' 1068 · '06009C_LOMC4' 1016 · '06071C_FIS1' 1012 ...

  VERSION_ID is a DFIRM database-spec version.  SOURCE_CIT is a study key ('NP' = not populated,
  1,119 rows).  NEITHER IS A DATE.
```

```
=== the two other reachable California flood surfaces, same question ===
### CA GIO Flood_Risk_State /0
  name          : 100-Year Floodplains
  desc has date : no        desc: (empty)       copyrightText: ''
  date fields   : (none)
  all fields    : Shape FloodZone FLD_ZONE County OBJECTID Shape_Length Shape_Area Group_

### Cal OES 100_Year_Floodplain /4
  name          : 100 Year Floodplain
  desc has date : no        desc: (empty)       copyrightText: ''
  date fields   : (none)
  all fields    : OBJECTID DFIRM_ID VERSION_ID FLD_AR_ID STUDY_TYP FLD_ZONE ZONE_SUBTY SFHA_TF
                  STATIC_BFE V_DATUM DEPTH LEN_UNIT VELOCITY VEL_UNIT AR_REVERT AR_SUBTRV
                  BFE_REVERT DEP_REVERT DUAL_ZONE SOURCE_CIT GFID Shape__Area Shape__Length
```

**The measured result — this is the number in §2.1:**

| Layer | A publication date a figure can print? |
|---|---|
| CAL FIRE FHSZ SRA | ✅ in the service description |
| CAL FIRE FHSZ LRA | ✅ in the service description |
| Census TIGERweb tracts | ✅ in the service description |
| FEMA NRI census tracts | ⚠ **two hops away, in prose on another host** |
| Cal OES FEMA Flood Hazard Areas | ❌ none — layer, item, or feature |
| CGS Liquefaction ZoRI | ❌ none |
| CGS Unevaluated Areas | ❌ none |

> **T3 — the layer that carries the dollars publishes no date, and the date it does publish is the wrong
> one.** FEMA NRI's service description carries no date and its `copyrightText` is **empty**. The version
> exists — *"National Risk Index Data Version: December 2025 (1.20.0)"* — but only inside the AGOL **item's
> HTML description**, on a different host, reachable by a second call and a string search. A figure that
> needs a printable vintage therefore needs a scraper, and any change to that prose breaks it silently.
> **Pin the version string in the app's own source registry with the read date, and re-verify it on every
> build** — do not resolve it at runtime.
>
> **T4 — `editingInfo.lastEditDate` is an edit timestamp, not a publication date, and it disagrees with the
> real one by years.** The SRA layer's map is dated **2023-09-29** and its `lastEditDate` is **2025-06-27**;
> the LRA layer's map is dated **2025-03-24**, its `dataLastEditDate` is **2025-09-10** and its
> `lastEditDate` is **2026-02-02**. Three machine-readable dates, none of them the one a disclosure needs.
> An app that prints `lastEditDate` as "vintage" produces a provenance strip that is confidently wrong —
> the exact failure this product exists to remove.
>
> **T12 — no California flood surface reachable from inside a bank's perimeter publishes an effective
> date.** Not on the layer (dateless description, empty `copyrightText`, no date field), not on the AGOL
> item (empty description, empty `accessInformation`, created = modified = 2025-01-07), and not on the
> feature (`VERSION_ID` is a spec version, `SOURCE_CIT` is a study key, 1,119 of them literally `NP`). The
> service that would settle it — FEMA's own NFHL with its `S_FIRM_PAN` effective dates — is on
> `hazards.fema.gov`, which is blocked network-wide (T19 below). **The flood lane is therefore UNEVIDENCED
> under this app's own rule, and the app says so on screen and in the pack.** Remediation, printed with it:
> obtain the DFIRM panel effective dates through the customer's own FEMA channel or a licensed feed.

### 4.1 FEMA National Risk Index — census tracts

```
### PROBE  https://services.arcgis.com/XG15cJAlne2vxtgt/arcgis/rest/services/National_Risk_Index_Census_Tracts/FeatureServer/0
### where = STATEABBRV='CA'
-- 1. IDENTITY -------------------------------------------------
  {"name": "NRI_CensusTracts_Prod", "type": "Feature Layer", "objectIdField": null, "geometryType": "esriGeometryPolygon", "maxRecordCount": 2000, "capabilities": "Query,Extract,ChangeTracking", "sr": 102100, "supportsPagination": true}
  fields (469):
    OBJECTID  NRI_ID  STATE  STATEABBRV  STATEFIPS  COUNTY  COUNTYTYPE  COUNTYFIPS  STCOFIPS
    TRACT  TRACTFIPS  POPULATION  BUILDVALUE  AGRIVALUE  AREA
    RISK_VALUE  RISK_SCORE  RISK_RATNG  RISK_SPCTL
    EAL_SCORE  EAL_RATNG  EAL_SPCTL  EAL_VALT  EAL_VALB  EAL_VALP  EAL_VALPE  EAL_VALA
    ALR_VALB  ALR_VALP  ALR_VALA  ALR_NPCTL  ALR_VRA_NPCTL
    SOVI_SCORE  SOVI_RATNG  SOVI_SPCTL  RESL_SCORE  RESL_RATNG  RESL_SPCTL  RESL_VALUE  CRF_VALUE
    ... 18 peril blocks, 22-26 fields each ...

-- 2. COUNT vs IDS ---------------------------------------------
  count : {"count": 9106, "serverGens": {"minServerGen": 187760764, "serverGen": 187760764}}
  ids   : objectIdFieldName='OBJECTID' len=9106

-- 3. REAL PAGE SIZE (asked 50000) -----------------------------
  returned=9106  exceededTransferLimit=None

-- 4. FIELD POPULATION -----------------------------------------
  RFLD_RISKS               non-null: {"error": {"code": 400, "message": "", "details": ["'Invalid field: RFLD_RISKS' parameter is invalid"]}}
  ERQK_RISKS               non-null: {"count": 9106}
  WFIR_RISKS               non-null: {"count": 9106}
  CFLD_RISKS               non-null: {"count": 6575}
  POPULATION               non-null: {"count": 9106}
  BUILDVALUE               non-null: {"count": 9106}
  TRACTFIPS                non-null: {"count": 9106}

-- 6. EXTENT (outSR=4326) --------------------------------------
  {"xmin": -124.40960006831823, "ymin": 32.534335481866314, "xmax": -114.13123394980258, "ymax": 42.009513539002405}

-- 7. CORS (Origin: http://localhost:8041) ----------------------
  GET  HTTP/1.1 200 OK
  Access-Control-Allow-Origin: *
  Access-Control-Allow-Headers: Content-Type, Authorization, X-Esri-Authorization
  OPTIONS preflight HTTP/1.1 200 OK
  Access-Control-Allow-Origin: *
```

```
=== peril prefixes present (18 perils + 3 index blocks) ===
['AVLN','CFLD','CWAV','DRGT','ERQK','HAIL','HRCN','HWAV','IFLD','ISTM','LNDS','LTNG','SWND','TRND','TSUN','VLCN','WFIR','WNTW']  (+ RESL, RISK, SOVI)
RFLD -> []
IFLD_RISKS | Inland Flooding - Hazard Type Risk Index Score
ERQK_RISKS | Earthquake - Hazard Type Risk Index Score
WFIR_RISKS | Wildfire  - Hazard Type Risk Index Score
```

```
=== NRI CA statewide totals ===
  CA population (NRI, 2020 Census) : 39,501,350
  CA building value                : $7,743,807,739,479
  CA expected annual loss (all 18) : $30,446,966,827

=== per-peril CA expected annual loss ===
  IFLD  EAL total $11,662,338,119
  CFLD  EAL total $67,271,833
  ERQK  EAL total $14,853,244,103
  WFIR  EAL total $1,787,365,372
```

> **T2 — the riverine flood peril code is `IFLD` ("Inland Flooding"), not `RFLD`.** `RFLD_RISKS` returns
> `{"code": 400, ... "'Invalid field: RFLD_RISKS' parameter is invalid"}`. FEMA's NRI technical
> documentation and CSV distributions use `RFLD`; this published feature layer uses `IFLD`. Code written
> from the data dictionary 400s on this service. Read the prefix from the service, not the documentation.
> Two companions in the same output: **`CFLD_*` is null on 2,531 of 9,106 CA tracts** — coastal flooding is
> null, not zero, inland, and `SUM` treats it as absent; and **`returnDistinctValues` is silently capped at
> `maxRecordCount` (2,000)**, so "2,000 distinct values" from this service means "at least 2,000", and a
> `resultRecordCount=20000` fetch truncated to 2,000 rows during this probe and had to be re-run with
> paging.
>
> **On-prem:** `capabilities: Query,Extract` → `createReplica` gives the whole layer for the perimeter, and
> it is the **only** path, because the official bulk ZIP at `hazards.fema.gov` is behind the T19 block.

```
=== NRI CA: rating distribution per peril (9,106 tracts) ===
 WFIR_RISKR : No Rating 3984 · Very Low 2008 · Relatively Low 1143 · Relatively Moderate 888
              · Relatively High 675 · Very High 408
 IFLD_RISKR : Relatively Moderate 2761 · Relatively High 2715 · Relatively Low 1785 · Very High 1304
              · Very Low 540 · No Rating 1
 ERQK_RISKR : Relatively High 4676 · Relatively Moderate 2478 · Very High 1540 · Relatively Low 398
              · Very Low 13 · No Rating 1
 CFLD_RISKR : No Rating 5888 · Not Applicable 2531 · Relatively Low 319 · Very Low 172
              · Relatively Moderate 118 · Relatively High 55 · Very High 23

=== what WFIR_RISKR='No Rating' actually carries ===
  n=3984   buildvalue=$2,628,314,376,863   pop=16,557,600
  {'TRACTFIPS':'06001400300','WFIR_EALT':0,'WFIR_EALB':0,'WFIR_AFREQ':0,'WFIR_EXPB':0,'BUILDVALUE':1013762989}
  {'TRACTFIPS':'06001400400','WFIR_EALT':0,'WFIR_EALB':0,'WFIR_AFREQ':0,'WFIR_EXPB':0,'BUILDVALUE': 744891488}

=== FEMA NRI wildfire rating x CAL FIRE FHSZ class, at tract interior points ===
  NRI WFIR_RISKR             Very High          High      Moderate   NonWildland  OUTSIDE FHSZ
  No Rating                         61            24            26          3857            16
  Very Low                          60            29            51          1845            23
  Relatively Low                    92            65           118           843            25
  Relatively Moderate              188           144           145           362            49
  Relatively High                  310           130            85            99            51
  Very High                        228            65             6            24            85

  NRI "No Rating" AND CAL FIRE High/Very High : 85 tracts, $43.6 bn (0.6% of sampled building value)
```

> **T11 — a modelled index and a regulator's published class disagree, and the vocabulary hides it.**
> `WFIR_RISKR='No Rating'` on **3,984 of 9,106 tracts — $2.628 tn, 33.9 % of California's building value,
> 16.56 M people** — every one with `WFIR_EXPB = 0` and `WFIR_AFREQ = 0`. California has **zero** `Not
> Applicable` and **zero** `Insufficient Data` rows for wildfire, although the vocabulary plainly exists in
> the same dataset (`CFLD_RISKR` uses `Not Applicable` 2,531 times). So *"the hazard cannot occur here"* and
> *"we have no data"* wear one label across a third of the state's value — and on **85 of those tracts
> ($43.6 bn)** CAL FIRE publishes **High** or **Very High**. **Guard (§3.5): never blend NRI into a class a
> regulator publishes; carry it as a separate, labelled lane.**
>
> **And a second vintage mismatch inside one figure:** the NRI item states its tract boundaries come from
> the **2021 TIGER/Line** release, while this app's reporting geography is TIGERweb **ACS2022 ("January 1,
> 2022 vintage")**. The provenance strip for the concentration figure must print **both**, because they are
> not the same boundary set.

### 4.2 CAL FIRE Fire Hazard Severity Zones — the two current surfaces

```
### PROBE  https://services1.arcgis.com/jUJYIo9tSA7EHvfZ/arcgis/rest/services/FHSZSRA_23_3/FeatureServer/0
-- 1. IDENTITY -------------------------------------------------
  {"name": "FHSZSRA_23_3", "type": "Feature Layer", "objectIdField": null, "geometryType": "esriGeometryPolygon", "maxRecordCount": 2000, "capabilities": "Query", "sr": 102100, "supportsPagination": true}
  description: Fire Hazard Severity Zone classes from the map dated September 29, 2023, as adopted on January 31, 2024 and implemented on April 1, 2024
  copyrightText: Datasets from numerous sources were used in the modeling process.
  fields (6):
    OBJECTID  SRA  FHSZ  FHSZ_Description  Shape__Area  Shape__Length

-- 2. COUNT vs IDS ---------------------------------------------
  count : {"count": 18423}
  ids   : objectIdFieldName='OBJECTID' len=18423

-- 3. REAL PAGE SIZE (asked 50000) -----------------------------
  returned=18423  exceededTransferLimit=None

-- 4. FIELD POPULATION -----------------------------------------
  FHSZ                     non-null: {"count": 18423}
  FHSZ_Description         non-null: {"count": 18423}
  SRA                      non-null: {"count": 18423}

-- 5. VALUE SHAPE (distinct) -----------------------------------
  FHSZ                     distinct=3  [3, 1, 2]
  FHSZ_Description         distinct=3  ["High", "Moderate", "Very High"]
  SRA                      distinct=1  ["SRA"]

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
  fields (6):
    OBJECTID  SRA  FHSZ  FHSZ_Description  Shape__Area  Shape__Length

-- 2. COUNT vs IDS ---------------------------------------------
  count : {"count": 9752}
  ids   : objectIdFieldName='OBJECTID' len=9752

-- 5. VALUE SHAPE (distinct) -----------------------------------
  FHSZ_Description         distinct=4  ["High", "Moderate", "NonWildland", "Very High"]
  SRA                      distinct=1  ["LRA"]

-- 6. EXTENT (outSR=4326) --------------------------------------
  {"xmin": -124.4347373506045, "ymin": 32.42402365900433, "xmax": -113.50799595007382, "ymax": 41.94025069408721}

-- 7. CORS (Origin: http://localhost:8041) ----------------------
  GET  HTTP/1.1 200 OK   Access-Control-Allow-Origin: *
  OPTIONS preflight HTTP/1.1 200 OK   Access-Control-Allow-Origin: *

LRA-2025   {'High': 2049, 'Moderate': 4741, 'NonWildland': 1954, 'Very High': 1008}
```

> **T5 — the service URL is misspelled `FHSALRA25` (FHS-**A**) while the layer inside is `FHSZLRA25`
> (FHS-**Z**).** The intuitive URL — the one the AGOL item *title* gives you — **404s with `Invalid URL`**.
> Only `FHSALRA25_v1_All` resolves. Anyone deriving the endpoint from the title concludes the layer does
> not exist.
>
> **T6 — the LRA layer has a fourth class the SRA layer does not: `NonWildland` (1,954 polygons).** A
> renderer or filter built on the SRA's three-value scheme drops or mis-colours all 1,954. `NonWildland` is
> a **mapped determination of no wildland hazard** — it is *not* "outside the zone layer" (unmapped), and
> collapsing the two loses exactly the distinction a disclosure depends on. This app therefore ships a
> dedicated legend class and a button (**"Show all classes, including NonWildland"**) whose only job is to
> make the difference visible.
>
> **There is no single current statewide FHSZ layer.** The current picture is the union of the two:
> 18,423 SRA + 9,752 LRA = **28,175 polygons, from two services, with two vintages (2023-09-29 /
> 2025-03-24) and two class schemes.** Both dates print in the same provenance strip; the app never
> collapses them into one.
>
> **Spatial reference:** the LRA layer is **3310 (California Albers)**, the only layer in this substrate
> that is — request `outSR=4326` for the map. **On-prem:** SRA is `Query` only (page 18,423 at 2,000 = 10
> pages); LRA is `Query,Extract` and can be replicated.

```
### three superseded FHSZ surfaces, all still live, all still public
### PROBE  .../fhsz24_5/FeatureServer/0      ("FHSZ FOR REAL ESTATE INSPECTIONS")
  {"name": "FHSZ FOR REAL ESTATE INSPECTIONS", "maxRecordCount": 2000, "sr": 102100}
  count : {"count": 21157}     ids : objectIdFieldName='OBJECTID' len=21157
  FHSZ_7Class      distinct=7  ["Reclassified LRA High", "Reclassified LRA Moderate", "Reclassified LRA Very High", "Recommended LRA Very High", "SRA High", "SRA Moderate", "SRA Very High"]
  SRA_Previous     distinct=3  ["LRA", "SRA", null]    non-null: 2734 of 21157

### PROBE  .../fhsz24_1/FeatureServer/0      (item title: fhsz24_1_DEP)
  {"name": "fhsz24_1", "maxRecordCount": 2000, "sr": 3310}
  count : {"count": 21169}
  FHSZ_6Class      distinct=6  ["LRA High", "LRA Moderate", "LRA Very High", "SRA High", "SRA Moderate", "SRA Very High"]

### PROBE  https://services.gis.ca.gov/arcgis/rest/services/Environment/Fire_Severity_Zones/MapServer/0
  {"name": "State Responsibility Areas (2007), Severity", "maxRecordCount": 1000, "sr": 102100}
  count : {"count": 17267}     ids : objectIdFieldName='OBJECTID' len=17267
  HAZ_CLASS  distinct=3  ["Very High", "Moderate", "High"]
  page size: asked 50000 -> returned 1000, exceededTransferLimit=None      <-- silent truncation
```

```
=== VINTAGE SHIFT (tract interior points; rows=superseded fhsz24_5, cols=current SRA+LRA) ===
                    Very High         High     Moderate  NonWildland      OUTSIDE
  Very High               738           62           28           74            2
  High                      5          205            3            1            0
  Moderate                  2            1          103            5            0
  NonWildland               0            0            0            0            0
  OUTSIDE                 194          189          297         6955          265

  INTO High/VH from ground the superseded surface never classified :  383 tracts $361.0 bn (4.66%)
  INTO High/VH from a lower class on BOTH surfaces                 :    3 tracts $  4.1 bn (0.05%)
  OUT OF High/VH (both surfaces classify the ground)               :  108 tracts $105.6 bn (1.36%)
  TOTAL value whose wildfire classification changes                :  494 tracts $470.7 bn (6.08%)

  superseded surface silent at 7900 of 9129 tract points (86.5%)
```

> **T7 — three live FHSZ surfaces are superseded, and the most plausibly-named one is the worst trap.**
>
> | Surface | Rows | SRA vintage | LRA vintage | Verdict |
> |---|---|---|---|---|
> | `fhsz24_5` "**FOR REAL ESTATE INSPECTIONS**" | 21,157 | 2024-04-01 ✅ | **recommended 2007-2011** ❌ | superseded |
> | `fhsz24_1` (item title `fhsz24_1_**DEP**`) | 21,169 | 2024-04-01 ✅ | **recommended 2007-2011** ❌ | **deprecated by its own title**, "temporary, interim" by its own snippet — but it serves happily and anonymously under the undecorated URL, and nothing in the service response says so |
> | `services.gis.ca.gov/.../Fire_Severity_Zones/MapServer` | 17,267 | **2007** ❌ | **2011** ❌ | stale by ~18 years |
>
> The name `FHSZ FOR REAL ESTATE INSPECTIONS` makes `fhsz24_5` look purpose-built for a lending product.
> **The vintage choice alone reclassifies 6.08 % of California's published building value — $470.7 bn —
> more than any modelling choice in an app of this kind**, and it is not one-directional: $105.6 bn moves
> *out* of High/Very High on ground both surfaces classify. **Bind by endpoint, never by title, and print
> the vintage on screen.** This measurement is the reason the provenance strip exists.

### 4.3 CGS seismic — the lane that publishes no date

```
=== Liquefaction MapServer sublayers ===
desc: SEISMIC HAZARD ZONES OF REQUIRED INVESTIGATION These zones are delineated to assist cities and counties in fulfilling their responsibilities for protecting the public safety from the effects of earthquake-triggered ground failure as required by the Seismic Hazards Mapping Act (Public Resources Code Sections 2690-2699.6).
  0  Liquefaction Zone of Required Investigation
  1  < 1:24000
  2  Liquefaction Zone of Required Investigation
  3  Liquefaction And Landslide Overlap Areas
  4  Unevaluated Areas

=== per-sublayer counts ===
  /0 {"count":738}
  /1 {"error":{"code":400,"message":"Invalid or missing input parameters.","details":[]}}
  /2 {"count":738}
  /3 {"count":38}
  /4 {"count":2806}
  /5 {"error":{"code":400,"message":"Invalid or missing input parameters.","details":[]}}
```

```
### PROBE  .../Liquefaction/MapServer/0
  {"name": "Liquefaction Zone of Required Investigation ", "type": "Feature Layer", "objectIdField": null, "geometryType": "esriGeometryPolygon", "maxRecordCount": 1000, "capabilities": "Map,Query,Data", "sr": 102100, "supportsPagination": true}
  copyrightText: California Geological Survey
  fields (5): Shape  Id(Integer)  OBJECTID(OID)  Shape_Length  Shape_Area
  count : {"count": 738}    ids : objectIdFieldName='OBJECTID' len=738
  extent (outSR=4326): {"xmin": -122.51298366991878, "ymin": 33.386762099702544, "xmax": -117.12587580743622, "ymax": 37.89828456726748}
  CORS: GET 200, ACAO echoes Origin;  OPTIONS preflight HTTP/1.1 403 Forbidden

### PROBE  .../Liquefaction/MapServer/4
  {"name": "Unevaluated Areas", "maxRecordCount": 1000, "sr": 102100}
  fields (14): Shape  OBJECTID(Double)  FID_baq_po  FID_SHMP_Q  AREA_12_13  PERIMETER_  MAPNAME_1
               LONGITUDE1  LATITUDE_S  Shape_Leng  Shape_Area  ID1  OBJECTID_1(OID)  Shape_Length
  count : {"count": 2806}   ids : objectIdFieldName='OBJECTID_1' len=2806
  extent (outSR=4326): {"xmin": -124.40960480064318, "ymin": 32.53416176939605, "xmax": -114.13122341076767, "ymax": 42.00952431944735}
```

> **T8 — the OID is `OBJECTID_1`, and the column literally named `OBJECTID` is a Double that is not the
> OID.** The directional-OID rule firing on a real layer: `objectIdFieldName` in the layer JSON is `null`,
> the `/query` response reports **`OBJECTID_1`**, and a decoy `OBJECTID` of type Double sits next to it.
> Selecting or joining on `OBJECTID` highlights the wrong polygon, silently. **Read `objectIdFieldName`
> from the `/query` response, per layer, every time.** And `/1` and `/5` are scale-break group layers that
> 400 on `/query`; `/0` and `/2` are the *same* 738 zones at two scale bands — bind `/0`.
>
> **T9 — the regulatory zone covers only the mapped quadrangles, and the extent proves it.** The zone
> extent is **−122.51 … −117.13, 33.39 … 37.90** — Bay Area and Southern California only. **Sacramento
> (−121.49, 38.58) is outside it.** The companion Unevaluated Areas layer is statewide and **3.8× larger
> (2,806 vs 738)**. "Not in a liquefaction zone" therefore means *either* "the state evaluated it and
> cleared it" *or* "the state has never looked", and the layer alone cannot tell you which. This app draws
> `/4` as its own labelled class and **never** as "no hazard".
>
> **And `/0` carries no attributes at all** — `Id` is a placeholder integer. Inside/outside is the only
> answer available: no zone name, no quadrangle, **no adoption date**. Combined with the §4.0 result, this
> lane cannot produce a compliant provenance strip and is therefore **unevidenced**.

```
=== the same host, seven requests, one anomaly ===
default UA  try1 : HTTP 200 bytes=0        <-- zero-byte body, parsed as JSON -> throws
default UA  try2 : HTTP 200 bytes=3034
default UA  try3 : HTTP 200 bytes=3034
Mozilla UA  try1 : HTTP 200 bytes=3034
Mozilla UA  try2 : HTTP 200 bytes=3034
default UA  /4    : HTTP 200 bytes=3293
```

> **T20 — `services.gis.ca.gov` returned a zero-byte HTTP 200 once in seven requests, then answered
> normally on every retry.** It is not a User-Agent behaviour (re-tested both ways). It matters here
> because a client that treats a JSON parse failure as "no polygon at this point" reports a seismic figure
> as **clear** rather than as **failed**. Ingest with an explicit empty-body check and fail loudly; never
> let a transport failure become a hazard verdict.

### 4.4 The reporting geography, and the count that does not reconcile

> **Upstream change, 2026-10-13 (data refresh).** The layer probed below now answers **8,057** for
> `STATE='06'`: it serves the **2010** tract geography (for example `06075010100`, which the 2020 census split), while its
> `description` still reads *January 1, 2022 vintage*. The app is **not** rebuilt: `build/emit-layers.mjs` needs hazard
> files that are no longer kept. It keeps its 2026-08-17 snapshot of 9,129 tracts. The live suite proves that
> snapshot against the same publisher's `tigerWMS_Census2020/MapServer/6` (2020 Census, 9,129 CA tracts): all 9,129
> shipped GEOIDs are in that set. A rebuild must bind that layer (`build/fetch-geography.mjs` now refuses ACS2022/6
> while it answers anything other than 9,129).


```
### PROBE  https://tigerweb.geo.census.gov/arcgis/rest/services/TIGERweb/tigerWMS_ACS2022/MapServer/6
### where = STATE='06'
-- 1. IDENTITY -------------------------------------------------
  {"name": "Census Tracts", "type": "Feature Layer", "objectIdField": null, "geometryType": "esriGeometryPolygon", "maxRecordCount": 100000, "capabilities": "Map,Query,Data", "sr": 102100, "supportsPagination": true}
  description: Census Tracts; January 1, 2022 vintage
  copyrightText: Source: U.S. Census Bureau
  fields (18):
    MTFCC  OID  GEOID  STATE  COUNTY  TRACT  BASENAME  NAME  LSADC  FUNCSTAT
    AREALAND  AREAWATER  STGEOMETRY  CENTLAT  CENTLON  INTPTLAT  INTPTLON  OBJECTID

-- 2. COUNT vs IDS ---------------------------------------------
  count : {"count": 9129}
  ids   : objectIdFieldName='OBJECTID' len=9129

-- 3. REAL PAGE SIZE (asked 50000) -----------------------------
  returned=9129  exceededTransferLimit=None

-- 6. EXTENT (outSR=4326) --------------------------------------
  {"xmin": -124.482003000119, "ymin": 32.52950800017594, "xmax": -114.1312109996437, "ymax": 42.00950300018286}

-- 7. CORS (Origin: http://localhost:8041) ----------------------
  GET  HTTP/1.1 200   Access-Control-Allow-Origin: http://localhost:8041
  OPTIONS preflight HTTP/1.1 200 OK   NO Access-Control-Allow-Origin HEADER
```

```
FEMA NRI CA tracts (paged) : 9106
TIGERweb ACS2022 CA tracts : 9129
in TIGERweb NOT in NRI     : 23
in NRI NOT in TIGERweb     : 0
TIGERweb-only GEOIDs       : ['06001990000', '06013990000', '06015990000', '06017990000', '06023990100',
                              '06037990100', '06037990200', '06037990300', '06041990100', '06045990100',
                              '06053990000', '06059990100', '06061990000', '06073990100', '06075980401',
                              '06075990100', '06075990200', '06079990000', '06081990100', '06083990000',
                              '06087990100', '06097990100', '06111990100']
of which water tracts (tract code starts '99'): 22
```

> **T10 — four "California census tract" layers give four different counts, and the difference is
> structural.** TIGERweb ACS2022 **9,129** · Cal OES `CA_CensusTracts_2023` 9,107 · FEMA NRI **9,106** ·
> HCAI `MSSA2024_Tract` 9,106. Measured, not guessed: **NRI is a strict subset of TIGERweb** — zero
> orphans, 23 missing, of which **22 are water tracts** (`99xxxx`) and one is `06075980401`, a San
> Francisco special-use tract. Joining **from NRI** is safe; joining **from TIGERweb** produces 23 rows
> with no risk record, and those must render as **"no NRI record (water/special tract)"**, never as zero
> risk, or the pack paints the Farallones and every bay as hazard-free. **Pick one tract register per
> report and state which** — this app picks NRI for figures and TIGERweb for the geography statement, and
> the provenance strip prints both counts.
>
> **CORS:** GET echoes the Origin but the **OPTIONS preflight returns 200 with no ACAO header** — a
> preflighted request fails while a simple GET succeeds. Keep requests simple (no custom headers).
> **On-prem:** `https://www2.census.gov/geo/tiger/TIGER2022/TRACT/tl_2022_06_tract.zip` → HTTP 200,
> 32,437,845 bytes. Fully on-prem-able.

### 4.5 The coverage measurement, cited as one evidence item

*This app **cites** this figure with its provenance strip; it never headlines it and never recomputes it as
its own product. Method: every California census-tract interior point (`INTPTLAT`/`INTPTLON`, guaranteed
inside its own tract), 9,129 of them; flood classified by server-side point query, one per point, 9,129 × 2
services, zero errors; seismic and wildfire by exact local point-in-polygon against the full polygon sets;
no geometry generalised; each tract weighted by FEMA NRI `BUILDVALUE`.*

```
sample = every California census-tract interior point, TIGERweb ACS2022 : 9129
weighting = FEMA NRI published building value, CA total                 : $7,743,807,739,479

=== FLOOD ===
  IN A MAPPED HAZARD ZONE (SFHA)                         410 tracts  $   381.6 bn    4.9%
  ANALYSED, FOUND LOW (Zone X)                          1392 tracts  $  1119.5 bn   14.5%
  NOT SPOKEN TO - Zone D, no analysis conducted          644 tracts  $   625.2 bn    8.1%
  NOT SPOKEN TO - county has no DFIRM in the extract     255 tracts  $   184.3 bn    2.4%
  NO PUBLISHED FLOOD POLYGON AT THIS POINT              6428 tracts  $  5433.2 bn   70.2%

=== EARTHQUAKE - liquefaction Zone of Required Investigation ===
  IN A MAPPED HAZARD ZONE (liquefaction ZoRI)           1586 tracts  $  1234.8 bn   15.9%
  ANALYSED, OUTSIDE THE ZONE                            2799 tracts  $  2255.1 bn   29.1%
  NOT SPOKEN TO - CGS Unevaluated Area                  4744 tracts  $  4253.9 bn   54.9%

=== WILDFIRE - CAL FIRE FHSZ, SRA 2023-09-29 union LRA 2025-03-24 ===
  IN A MAPPED HAZARD ZONE (High / Very High)            1396 tracts  $  1431.0 bn   18.5%
  ANALYSED, FOUND MODERATE                               431 tracts  $   431.1 bn    5.6%
  ANALYSED, FOUND NON-WILDLAND                          7035 tracts  $  5650.4 bn   73.0%
  NOT SPOKEN TO - outside both FHSZ surfaces             267 tracts  $   231.2 bn    3.0%

=== AT LEAST ONE PERIL NOT SPOKEN TO ===
   5393 tracts  $4791.3 bn  61.9% of published building value
=== ALL THREE PERILS NOT SPOKEN TO ===
    120 tracts  $111.2 bn   1.4% of published building value
```

> **The complement of a hazard zone is three things, and California publishes the third.** **54.9 % of
> California's published building value — $4.254 tn — sits at a point inside a CGS *Unevaluated Area***, a
> polygon the state published to say it has not evaluated that ground. **61.9 % of value has at least one
> of the three perils unanswered by a published map; only 1.4 % has all three.** And the counter-example
> matters as much: **wildfire coverage is near-complete by value — only 3.0 % falls outside both FHSZ
> surfaces.** "Unmapped" is not automatically the big number.
>
> **Two honesty caveats that travel with this figure into the pack.** The **70.2 % flood row is an upper
> bound on silence, not a measurement of "unmapped"** — the extract polygonises the flood hazard areas plus
> the shaded and minimal `X` areas; it does not tile every DFIRM panel. From inside a perimeter,
> California's open flood surfaces can answer *"is there a flood polygon here?"* and cannot answer *"is
> there a map here?"*. The parts that **are** exact are Zone D (8.1 %) and the two counties with no DFIRM
> (2.4 %). And **a tract interior point is a coverage statistic, not a property verdict** — recompute per
> feature at build time and check the two agree in sign and order of magnitude, never in equality.

### 4.6 The framework line items — the documents behind the spine

```
$ curl -o issbs2.html -w "HTTP %{http_code}  bytes=%{size_download}  type=%{content_type}\n" \
  "https://www.ifrs.org/content/dam/ifrs/publications/html-standards-issb/english/2023/issued/issbs2.html"
HTTP 200  bytes=473763  type=text/html; charset=UTF-8

--- IFRS S2 ¶13(b), read from the issued standard ---
"(b) a description of where in the entity's business model and value chain climate-related risks and
 opportunities are concentrated (for example, geographical areas, facilities and types of assets)."

--- IFRS S2 ¶22 ---
"22  An entity shall disclose information that enables users of general purpose financial reports to
 understand the resilience of the entity's strategy and business model to climate-related changes,
 developments and uncertainties ... The entity shall use climate-related scenario analysis to assess its
 climate resilience using an approach that is commensurate with the entity's circumstances (see
 paragraphs B1-B18)."

--- IFRS S2 ¶29(b) and ¶29(c) ---
"(b) climate-related transition risks - the amount and percentage of assets or business activities
 vulnerable to climate-related transition risks;"
"(c) climate-related physical risks - the amount and percentage of assets or business activities
 vulnerable to climate-related physical risks;"
```

```
$ curl -sSL -o /dev/null -w "HTTP %{http_code}  bytes=%{size_download}  type=%{content_type}\n" <url>

  https://www.fsb-tcfd.org/wp-content/uploads/2017/06/FINAL-2017-TCFD-Report.pdf
    HTTP 404  bytes=175666  type=text/html; charset=UTF-8          <-- the canonical URL is DEAD
  https://assets.bbhub.io/company/sites/60/2021/10/FINAL-2017-TCFD-Report.pdf
    HTTP 200  bytes=2515704  type=application/pdf                  <-- the report survives here
  https://www.ifrs.org/sustainability/tcfd/
    HTTP 200  bytes=103334  type=text/html;charset=utf-8
  https://ww2.arb.ca.gov/sites/default/files/2025-09/Climate%20Related%20Financial%20Risk%20Report%20Checklist.pdf
    HTTP 200  bytes=170988  type=application/pdf
```

```
=== the eleven, transcribed from the PDF (74 pages; report page 14 = PDF page 22, Figure 4) ===
Governance      a) Describe the board's oversight of climate-related risks and opportunities.
                b) Describe management's role in assessing and managing climate-related risks and
                   opportunities.
Strategy        a) Describe the climate-related risks and opportunities the organization has identified
                   over the short, medium, and long term.
                b) Describe the impact of climate-related risks and opportunities on the organization's
                   businesses, strategy, and financial planning.
                c) Describe the resilience of the organization's strategy, taking into consideration
                   different climate-related scenarios, including a 2°C or lower scenario.
Risk Management a) Describe the organization's processes for identifying and assessing climate-related
                   risks.
                b) Describe the organization's processes for managing climate-related risks.
                c) Describe how processes for identifying, assessing, and managing climate-related risks
                   are integrated into the organization's overall risk management.
Metrics/Targets a) Disclose the metrics used by the organization to assess climate-related risks and
                   opportunities in line with its strategy and risk management process.
                b) Disclose Scope 1, Scope 2, and, if appropriate, Scope 3 greenhouse gas (GHG) emissions,
                   and the related risks.
                c) Describe the targets used by the organization to manage climate-related risks and
                   opportunities and performance against targets.
```

```
=== CARB checklist, section 1 — the reason the rack exists (6 pages) ===
"As noted above, under HSC § 38533 companies may prepare their reports in conformance with any of the
 following:
  - The Final Report of Recommendations of the TCFD (June 2017) published by the TCFD (or any successor),
  - The IFRS S2, or
  - A report developed in accordance with any regulated exchange, national government, or other
    governmental entity ...
 Each report should contain a statement on:
  - Which reporting framework is being applied; and
  - Using that reporting framework as a reference point, which recommendations and disclosures have been
    compiled and which have not. This should be accompanied by a short summary of the reasons why
    recommendations/disclosures have not been included as well as discussion of any plans for future
    disclosures."
```

> **T1 — the denominator's canonical URL is dead.** `fsb-tcfd.org` returns **HTTP 404** for the report path
> it published; the TCFD disbanded in October 2023 and monitoring moved to the IFRS Foundation. The
> surviving copy is on the secretariat's asset host. **Transcribe the eleven into the app and ship them**;
> do not fetch the denominator at runtime, and record both the working URL and the read date on the method
> sheet. An app whose fixed spine depends on a live third-party PDF has the same fragility it exists to
> criticise.

### 4.7 The scenario lane — probed, and disqualified

```
$ curl -sSL -o /dev/null -w "HTTP %{http_code}  bytes=%{size_download}  final=%{url_effective}\n" <url>
  https://www.ngfs.net/ngfs-scenarios-portal/   HTTP 200  bytes=133371
  https://data.ece.iiasa.ac.at/ngfs/            HTTP 200  bytes=1847
  https://data.ene.iiasa.ac.at/ngfs             HTTP 200  bytes=1847   final=.../ngfs/
  https://zenodo.org/records/7085758            HTTP 200  bytes=265988

=== what the 1,847 bytes actually are ===
<!DOCTYPE html><html><head>...<title>IXMP Scenario Explorer developed by IIASA</title>...
<noscript><strong>We're sorry, but the IIASA Scenario Explorer requires JavaScript.</strong>...
<div id=app></div><script src=js/chunk-vendors...></script>
  ...window.__CF$cv$params={r:'a2c92e735cb90e49',...};a.src='/cdn-cgi/challenge-platform/scripts/jsd/main.js'

=== the IIASA API surface, probed ===
api/                     HTTP 404
api/applications         HTTP 404
api/runs/                HTTP 404
api/auth/token           HTTP 404

=== .../ngfs-phase-3/  (the download route the DOI record points at) ===
HTTP 200 bytes=1847      the same SPA shell;  contains "download": False

=== the NGFS portal's OWN data link ===
  https://data.ene.iiasa.ac.at/ngfs/#/login?redirect=%2Fworkspaces
```

```
=== Zenodo 10.5281/zenodo.7085758, via the API ===
HTTP 200
title      : NGFS Climate Scenarios Data Set
pubdate    : 2022-09-07
version    : 3.1
doi        : 10.5281/zenodo.7085758
license    : None
files      : (none)
desc       : "Download information ... Please do not request a data download here. Rather, the data is
              available for download at the NGFS Scenario Explorer under this download link:
              https://data.ece.iiasa.ac.at/ngfs-phase-3/#/downloads ... The license permits use of the
              scenario ensemble for scientific research and commercial use, but restricts redistribution
              of substantial parts of the data."
```

```
=== https://www.ngfs.net/ngfs-scenarios-portal/data-resources  (HTTP 200, 91,885 bytes) ===
"The data and technical resources available here correspond to version 5 of the NGFS scenarios published
 in November 2024."

"Notice to users of NGFS long-term climate scenarios
 ... The academic paper underpinning the physical risk estimates in Phase V of NGFS long-term scenarios
 (released in November 2024), Kotz et al. (2024), has received academic critiques (see first and second
 Matters Arising) as part of the post-publication review process at Nature. THE PAPER HAS NOW BEEN
 RETRACTED FROM THE JOURNAL. The authors of the Kotz et al. (2024) study are planning to resubmit a new
 version of the paper for peer review.
 Users should be aware of the retraction of the Kotz et al. (2024) paper when interpreting and applying
 Phase V results ...
 The affected variables are those reflecting physical loss estimates from Kotz et al. (2024) in Phase V
 of NGFS long-term scenarios. This includes: all outputs of 'Integrated Physical Damages' scenarios by
 REMIND-MAgPIE, all 'physical' and 'combined' (i.e. combined physical and transition damages) outputs
 from NiGEM, as well as post-processed or downscaled outputs for GDP damages from the damage function
 (i.e. GDP change and Net GDP variables referring to 'Kotz-Wenz'). ...
 The NGFS is constantly working to further improve the scenarios ... an updated methodology will be used
 for the next release of long-term scenarios, to be published end of 2026.
 ... see section 5 in https://data.ene.iiasa.ac.at/ngfs/#/license"

=== downloadable files linked from that page ===
  ngfs_climate_scenarios_sensitivity_analysis.pdf
  ngfs_physical_climate_risk_assessment.pdf
  ngfs_guide_scenario_analysis_final.pdf
  running_the_ngfs_scenarios_in_g-cubed_a_tale_of_two_modelling_frameworks.pdf
      -- documentation only.  NO scenario data file is openly downloadable.
```

> **T13 — the DOI-citable record carries zero files.** Zenodo 10.5281/zenodo.7085758 is a metadata stub
> whose own description says *"Please do not request a data download here."* A DOI that cites a landing
> page rather than a dataset cannot anchor a provenance strip: there is nothing to hash, nothing to date,
> nothing to hold.
>
> **T14 — the data is behind a JavaScript SPA, a Cloudflare challenge and a login, and the licence
> restricts redistribution.** Every IIASA route returns the same 1,847-byte shell; there is no anonymous
> API (`api/*` → 404); the portal's own data link is **`/#/login?redirect=%2Fworkspaces`**; and the licence
> — readable only *inside* the JS app, at a hash route — *"restricts redistribution of substantial parts of
> the data."* **This fails the sovereignty constraint outright:** it cannot be fetched by a build job, it
> cannot be called from inside a bank's network, and it cannot be shipped with the template.
>
> **T15 — and the current phase's physical-risk basis has been retracted.** NGFS's own page states that
> **Kotz et al. (2024), underpinning the Phase V physical risk estimates, has been retracted from
> *Nature***, and names the affected variables. The next release is due **end of 2026**.
>
> **Design consequence, and it is the product.** TCFD **Strategy (a)** and **Strategy (c)** render
> **unevidenced**: no pathway is named, no horizon is drawn, no figure is estimated. The app prints the
> reason and the remediation, which is precisely the statement CARB's section 1 requires. **A source that
> can be neither held, nor dated, nor re-checked after publication is not evidence** — and this one
> demonstrates all three failures at once, in the reporting cycle this app targets.

### 4.8 The published anchor for the synthetic register

```
### PROBE  FFIEC HMDA aggregations — re-verified 2026-08-17 (identical to 2026-08-16)
$ curl "https://ffiec.cfpb.gov/v2/data-browser-api/view/aggregations?years=2023&states=CA&actions_taken=1"
{"parameters":{"state":"CA","actions_taken":"1"},
 "aggregations":[{"count":433460,"sum":2.3167607E11,"actions_taken":"1"}],"servedFrom":"cache"}
HTTP 200

$ curl "...&loan_purposes=1,2,31,32,4,5"
{"aggregations":[
  {"count":245316,"sum":1.6174252E11,"loan_purposes":"1"},    # home purchase
  {"count": 61472,"sum":2.374226E10, "loan_purposes":"32"},   # cash-out refinancing
  {"count": 53448,"sum":8.96101E9,   "loan_purposes":"2"},    # home improvement
  {"count": 44024,"sum":1.092494E10, "loan_purposes":"4"},    # other purpose
  {"count": 29110,"sum":2.586995E10, "loan_purposes":"31"},   # refinancing
  {"count":    90,"sum":4.3539E8,    "loan_purposes":"5"}]}   # not applicable
HTTP 200

$ curl "...&loan_purposes=1&variables=loan_to_value_ratio"
{"parameters":{"state":"CA","actions_taken":"1","loan_purposes":"1"},
 "aggregations":[{"count":245316,"sum":1.6174252E11,...}],"servedFrom":"cache"}
HTTP 200        <-- the SAME ungrouped aggregation; `variables` was silently ignored
```

Derived: overall mean **$533,545** across **433,370** originations / **$231.241 bn** (excluding the 90
"not applicable"); per-product means home purchase $659,213 · refinancing $888,696 · cash-out refinancing
$386,229 · other $248,158 · home improvement $167,655.

> **T21 — an unsupported `variables` parameter is ignored and the ungrouped total is returned with HTTP 200
> and `"servedFrom":"cache"`.** Grouping works only by listing multiple values of a supported filter
> (`&loan_purposes=1,2,31,32,4,5`). **There is therefore no published LTV distribution behind this
> endpoint** — any LTV in the synthetic register is an assumption and must be labelled one. A silent 200
> returning the wrong aggregation is exactly how an unanchored number gets into a disclosure looking
> anchored. **On-prem:** a build-time call only — the aggregates are constants once the register is
> generated, and the register ships with the app.

### 4.9 CORS and on-prem posture — the sovereignty check, per layer

```
Host                                            GET ACAO         OPTIONS preflight   Delivery
services.arcgis.com    (NRI, Cal OES)           *                200                 browser-direct, any headers
services1.arcgis.com   (CAL FIRE)               *                200                 browser-direct, any headers
services.gis.ca.gov    (CGS zones)              echoes Origin    403                 simple GETs only
tigerweb.geo.census.gov                         echoes Origin    200, NO ACAO        simple GETs only
hazards.fema.gov       (FEMA NFHL)              -                -                   TLS reset, 8/8
```

| Layer | Bulk path into the perimeter | Verdict |
|---|---|---|
| FEMA NRI tracts | AGOL **`Extract`** (`createReplica`) | ✅ — and the *only* path, since the official ZIP is behind T19 |
| CAL FIRE FHSZ LRA 2025 | AGOL **`Extract`** | ✅ |
| CAL FIRE FHSZ SRA 2023 | `Query` only — page 18,423 rows at 2,000 | ✅ via ingest |
| Cal OES FEMA Flood Hazard Areas | `Query` only — page 70,856 at 2,000 (36 pages) | ✅ via ingest |
| CGS liquefaction `/0` + Unevaluated `/4` | tiny (738 / 2,806) — page once | ✅ |
| Census TIGER tracts | `www2.census.gov/geo/tiger/TIGER2022/TRACT/tl_2022_06_tract.zip` → HTTP 200, 32,437,845 bytes | ✅ |
| FFIEC HMDA aggregates | one build-time call; constants thereafter | ✅ |
| **FEMA NFHL (`hazards.fema.gov`)** | **none — service and ZIP both blocked** | ⛔ **T19** |
| **NGFS / IIASA Scenario Explorer** | **none — SPA + Cloudflare + login + redistribution restriction** | ⛔ **T13 T14 T15** |

> **T19 — `hazards.fema.gov` is unreachable network-wide, so the federal flood authority is not available
> from inside the perimeter at all** — neither the service nor the bulk ZIP. Every flood statement this app
> makes therefore rests on the Cal OES republication, which is why T12 (no effective date anywhere) is
> decisive rather than merely inconvenient.

### 4.10 The runtime surface — verified against the shipped code, not the docs

*The design in §2 depends on four framework behaviours. Each was read in the source, not assumed.*

```
=== emitters (shipped) ===
core-map/src/react/widgets/Button.tsx:35     props.bus?.emit({ type: "buttonClick", source: props.id ?? props.widgetId,
                                                               payload: { value: props.value ?? label } })
core-map/src/react/app/StrataApp.tsx:948     applyMapState(store, views[clamped]?.mapState)
core-map/src/react/app/StrataApp.tsx:950     env.bus.emit({ type: "viewChange", source: "views",
                                                            payload: { viewId: views[clamped]?.id } })
core-map/src/react/app/StrataApp.tsx:921-928 applyMapState -> setView(viewpoint) · setDefinition(per layer) · setActiveLayer

=== dispatchers actually returned by defaultDispatchers() (actions/src/index.ts:433-516) ===
  filter  zoomTo  panTo  flash  viewInTable  showStatistics  setUrlParam  showHide  message
  navigate  refresh  selectByGeometry  updateRecord
  ---> "export" is a declared StrataActionType (line 39) with NO dispatcher.

=== StrataApp's onNavigate (StrataApp.tsx:188-191) ===
  onNavigate: (t) => {
    if (t.pageId != null && props.page == null) setSelected(t.pageId);
    if (t.url && typeof window !== "undefined") window.open(t.url, "_blank", "noopener");
  }
  ---> options.viewId is passed through by the dispatcher and then IGNORED.

=== valueFromTrigger (actions/src/index.ts:410-417), used by setUrlParam ===
  if (typeof p.value === "string") return p.value;
  if (typeof p.where === "string") return p.where;
  if (Array.isArray(p.oids))       return p.oids.join(",");
  return "";
  ---> a viewChange payload is {viewId}, so setUrlParam writes an EMPTY string.

=== export composition (export/src/compose.ts) ===
  PrintComposition = { title?, image, legend?, scalebar?, northArrow?, attribution?, layout? }   <-- has a footer
  AtlasPage        = { title, image }                                                            <-- has NONE
  PrintWidget (core-map/src/react/widgets/MapTools.tsx:302):
      exportPDF({ map, title: props.title, legend: false, scalebar: true, northArrow: true })
  ---> no attribution, and legend hard-coded off.

=== outputs publishers ===
  panels/QueryPanel.tsx:76      props.outputs?.publish({ widgetId, records: rows, layerId })
  panels/AnalysisPanel.tsx:72   props.outputs?.publish({ widgetId, records })
  ---> AttributeTablePanel publishes NOTHING. `dataSource.fromWidget` cannot consume a table.

=== DataSourceManager.resolve (data-source/src/manager.ts:64-65) ===
  if (binding.sourceId) return this.get(binding.sourceId);      // undefined if never registered
  StrataAppProps = { config, registry, context, page, bus, outputs, onMessage }
  ---> no prop pre-registers a DataSource, so FileDataSource / RestDataSource / StreamDataSource
       cannot be reached from an AppLayout.
```

> **T16 — the shipped emitters this design needs are real, and the manifest says otherwise.**
> `recipes/COMPONENT-MANIFEST.md` §4.1 lists the Phase-2 widget emitters (button → `buttonClick`, `views` →
> `viewChange`) as *pending*. The code ships them and the suites cover them
> (`core-map/tests/react/Button.test.tsx`, `StrataAppWif.test.tsx`, `window.test.tsx`,
> `actions/tests/phase2.test.ts`). **Verify emitters in the registry source before designing around a
> "pending" note** — and see §7.
>
> **T16b — but a `views` node's trigger source is the literal string `"views"`, not the node's id.**
> `ViewsRenderer.go()` emits `{type:"viewChange", source:"views", payload:{viewId}}`
> (`StrataApp.tsx:950`), and `ViewsNode` carries no `id` key in the schema at all. `wireConnections` drops
> any trigger whose `source` does not equal the connection's `from`, so a connection written as
> `{from:"fig-steps", trigger:"viewChange"}` **never fires — silently, with no warning.** The only working
> form is `from:"views"`, which also means **two `views` nodes on one page are indistinguishable to the
> bus**. This app has one, and §2.5 connection 1 uses the literal.
>
> **T17 — the `export` action is a declared type with no dispatcher, so `{action:"export"}` is a silent
> no-op.** `wireConnections` looks the action up in the dispatch map and does nothing when it is absent —
> no warning, no error. A recipe that wires a "Build pack" button to `export` ships an app whose primary
> button does nothing. **This app builds the pack in a widget instead (§2.6).**
>
> **T17b — `setUrlParam` writes an empty string for `viewChange` and `pageChange`.** `valueFromTrigger`
> reads `payload.value`, `payload.where` and `payload.oids` only; a `ViewChangePayload` is `{viewId}` and a
> `PageChangePayload` is `{pageId}`, so neither matches. The parameter **is** written — as `""` — which is
> worse than not writing it, because the deep link looks present and reproduces nothing. **This app
> deep-links from a `button` with an explicit `props.value` instead** (§2.5, connections 3 and 6).
>
> **T18 — the export composers cannot carry a per-page provenance strip.** `composePrintHtml` has an
> `attribution` footer, so a *single* figure can carry its strip; `composeAtlasHtml`'s page type is
> `{title, image}` with no footer, so a multi-figure pack cannot. And the shipped `print` widget passes
> `legend:false` and no `attribution` at all. **This is why `pack-export` exists** — it composes from the
> same pure builders and adds the footer the atlas composer lacks.

---

## 5. Build steps

**Path: the React `<StrataApp>` path**, not the vanilla house pattern. Three things decide it: the layout
must be **generated by a TypeScript module** so the rack, the counters and the pack cannot disagree (step
3); the pack needs an **app-local widget registered with `mergeRegistry`** (§2.6), which is a React-only
affordance; and the contrast measurement has to run in the same Vitest workspace as the app (§6, check 8).

```
app/
  layers.json                 the map spec (step 2)
  src/
    framework-items.json      the eleven, transcribed verbatim (step 1)
    sources.json              the source registry: url, vintage, vintageOrigin, scenario, method
    resolveEvidence.ts        the ONE resolver (step 3) — rack, counters and pack all read it
    layout.ts                 buildAppLayout() -> AppLayout (step 4)
    PackExport.tsx            the app-local `pack-export` widget (step 6)
    main.tsx                  <StrataApp config={buildAppLayout()} registry={{ "pack-export": PackExport }} />
  scripts/
    contrast.ts               the WCAG measurement (§2.4), run by the suite
    build-register.ts         the seeded synthetic register (step 5)
  tests/                      the six checks in §6
```

**1 · Transcribe the spine.** Write `framework-items.json` from the literal block in §4.6 — eleven rows,
verbatim, each with `ref`, `pillar`, `disclosure`, `reach` (`full` | `partial` | `none`) and, for every
`none`, the one-line `reason` a regulator asks for. **Never abridge and never renumber**; the market's
observed failure is shipping ten labels for eleven disclosures. Record the read date and the working URL —
the canonical one is dead (T1).

**2 · `/create-map`** — build `layers.json` with the seven layers in §3.2, in this order (draw order bottom
to top): `ca-tracts` · `nri-tracts` · `cgs-unevaluated` · `cgs-liquefaction` · `flood-hazard` · `fhsz-sra` ·
`fhsz-lra` · `portfolio`. Rules that bite here:
- `spatialReference: {wkid: 4326}`; request `outSR=4326` from the LRA layer, whose native `sr` is **3310**
  (T5/T6), and from the Cal OES flood layer, whose native `sr` is **3310** as well.
- **Bind by endpoint, never by title** (T7). Put the endpoint *and* the vintage string in each layer's
  `attribution`.
- Basemap: keyless, the catalog's faint-shading pair `vt-gray` with `theme.basemap.dark = vt-gray-dark` (§2.4),
  authored in `layers.json` as a `VectorTileLayer` + `styleUrl`. Never a keyed provider.
- Symbology is genuine ESRI `drawingInfo`: `uniqueValue` on `FHSZ_Description` for both FHSZ layers **with
  all four values** including `NonWildland` (T6), polygon fills at alpha 40/255, `esriSMSCircle` for the
  register points — never `esriSMSPath`.
- `popupInfo` on every hazard layer names its **vintage** in the popup title, so a screenshot of a popup is
  self-evidencing.
- **`refreshIntervalSeconds` is not set on any layer.** A disclosure figure is as-of a stated date.

**3 · Write the one resolver — this is the step that makes the number honest.**

```ts
// resolveEvidence.ts — the single source of the rack, the counters and the pack.
type Provenance = { source: string; vintage: string | null; scenario: string; method: string };
type State = "evidenced" | "partial" | "unevidenced" | "not-coverable";

const complete = (p: Provenance) =>
  !!p.source && !!p.vintage && !!p.scenario && !!p.method;   // vintage null => NOT evidenced

export function resolveEvidence(item: Item): { state: State; missing: string[] } {
  if (item.reach === "none") return { state: "not-coverable", missing: [] };
  const ok = item.figures.filter(complete).length;
  if (ok === 0)                    return { state: "unevidenced", missing: gaps(item) };
  if (ok < item.figures.length)    return { state: "partial",     missing: gaps(item) };
  return { state: "evidenced", missing: [] };
}
```

`buildRack()`, `buildCounters()` and `buildPackSheets()` all call it. **Add a twelfth requirement to
`framework-items.json` and the denominator moves without touching the layout** — that is §6 check 1, and it
is the difference between a derived number and an asserted one. A `vintage` of `null` is what makes the
flood and seismic lanes unevidenced (T8, T12) and the scenario lanes unevidenced (T13–T15); nothing else in
the code needs to know why.

**4 · `/app`** — emit the `AppLayout` from §2.3 with `buildAppLayout()`: two pages (`rack` scroll, `pack`
fixed), the `ThemeSpec` from §2.4, the `splash`, and the ten `connections` from §2.5. The stage column
carries `style.position: "sticky"` with `responsive.small` flipping the row to a column — both are plain
`ContainerNode.style`, merged over the base flex styles.

**5 · Generate the register** — `build-register.ts`, **seed `20260817`**, anchored on the FFIEC aggregates
in §4.8. Positions seeded **within tracts in proportion to NRI `BUILDVALUE`**, never snapped to parcels;
join key `TRACTFIPS`; **join from NRI, not from TIGERweb** (T10). Emit `portfolio.geojson` with a
`synthetic: true` field carried into every popup. **No LTV is emitted** — the published distribution does
not exist (T21) — and if one is added later it is labelled an assumption on the method sheet.

**6 · Register `pack-export`** (§2.6) and leave the shipped `print` widget beside it as the named fallback.
Its sheets are built from `buildPackSheets()`, so a line item's state decides whether its sheet is a figure
or a declared gap. Every sheet's footer is the provenance strip; the cover repeats *"Assembled draft — not
reviewed, not filed"* and the synthetic-register label.

**7 · `/symbology` and `/popup`** for the two FHSZ layers and the two CGS layers, then verify by §6.

**8 · Do not build:** any tray, any swipe or A|B pane, any return-period or horizon stepper, any rank
numerals or utilisation bars, any chip-row cross-filter, any address search, any framework selector widget,
any language switcher. All are ruled out in §2.0, and each has a named reason there.

---

## 6. Verify the app

*Run after the build gate in `strata/docs/guide/building-apps.md` §7, not instead of it. These eight are the
checks this app's own argument depends on — each one fails a specific way this product could be dishonest.*

1. **The coverage counter is derived, not asserted.** Add a twelfth row to `framework-items.json` with
   `reach:"none"`. **Expected:** the rack shows 12 rows, the header reads *"12 recommended disclosures"*,
   and `⊘ not coverable` goes 7 → 8, with no edit to `layout.ts`. Then set an existing item's figure
   `vintage` to `null`. **Expected:** that item moves to `○ unevidenced`, the `● evidenced` count drops, and
   its section replaces the button with the missing-fact block. *Fails if any count is a literal in the
   layout.*
2. **Every figure prints its provenance strip, and the strip travels.** Step all four stage views and open
   the pack. **Expected:** four facts under every figure on screen (`source · vintage · scenario · method`),
   and the same four in the footer of the corresponding exported sheet. **The wildfire strip must print
   BOTH vintages** — `2023-09-29` (SRA) and `2025-03-24` (LRA) — never one, never a range (T7). The
   concentration strip must print **both** boundary vintages, NRI's 2021 TIGER/Line and the app's ACS2022
   (T11). *Fails if a figure can be exported with an empty or partial strip.*
3. **`⊘ not coverable by this product` appears on screen and in the pack, with reasons.** **Expected:** all
   seven rows visible in the rack without scrolling past a collapse, a dedicated section listing them with
   their reasons, and a pack sheet carrying the same seven. *Fails if any of the seven can be hidden,
   collapsed, or omitted from the export.*
4. **A disqualified source produces an empty lane with its citation — never an estimate.** Search the built
   bundle and the running app for any pathway name, horizon label, or scenario figure. **Expected: zero
   hits.** Strategy (a) and Strategy (c) render the unevidenced block with the reason and the remediation
   (T13–T15). *Fails if any scenario number appears anywhere, including a placeholder.*
5. **The pack is never styled as reviewed, approved or filed.** **Expected:** *"Assembled draft — not
   reviewed, not filed"* in the persistent notice bar on both pages, in the `splash`, on the pack cover and
   in the footer of every exported sheet. Grep the export HTML for it. And **no** word in the app is
   "compliant", "approved", "certified" or "filed". *Fails on a single missing instance — this is the
   liability line.*
6. **The synthetic register is labelled everywhere it appears and never mixes with a measured figure.**
   **Expected:** the seed string `20260817` in the notice bar, in every popup on the register layer, in
   every strip that touches it, and on every exported sheet that shows it. Then read every headline number:
   each is either wholly measured (tract counts, hazard classes, NRI dollars) or wholly synthetic
   (register amounts), and any sentence containing both names both. *Fails if one figure blends them.*
7. **A reviewer link reproduces the exact figure.** Press each *Show this figure* button, copy the URL,
   open it in a clean profile. **Expected:** `?figure=<value>` present and the same figure on screen. Then
   click a rack row, copy, reopen — `?item=<oid>` present. Click the same row again. **Expected:** the
   selection releases, the popup closes and the param clears. *Fails if adopt has no release (the house
   rule), or if the param is empty — which is what `viewChange` would have written (T17b).*
8. **Contrast is measured, not eyeballed, in both modes.** `pnpm test` runs `scripts/contrast.ts` over the
   theme tokens. **Expected:** every informational token ≥ 4.5:1 against both `--strata-app-bg` and
   `--strata-panel-bg` in light *and* dark, and `--strata-border` ≥ 3:1; the table in §2.4 reproduced
   exactly. Then print the rack to greyscale. **Expected:** the four states are still distinguishable,
   because each carries its glyph (`● ◐ ○ ⊘`). *Fails if any state is legible only by hue.*

**Plus the house checks that this app is most likely to fail:** the app opens on a view where its own
signature is visible — **confirmed by screenshot, not by reasoning** (the rack and its counter must be above
the fold on a 1280×800 laptop, or the argument is invisible on first paint); `responsive.small` at phone
width keeps the stage sticky at 46vh with the rack readable; the legend filters rather than fades and keeps
every denominator (`1,396 of 9,129`); one control cluster on the map with one (resizable) drawer at a time; and every
cap says so on screen.

---

## 7. Harvest — gaps found during design and verification

*Nine findings. Items 1–6 are library gaps verified against the shipped source in §4.10 and are true today,
independent of this app; items 7–9 are field traps for the reading catalogue. File 1–6 and 7–9 into
`strata/docs/troubleshooting.md` with the build, each carrying the §4 block that demonstrates it.*

| # | Gap | Evidence | What to file |
|---|---|---|---|
| 1 | **The `export` action has no dispatcher.** `export` is a declared `StrataActionType` but `defaultDispatchers()` never returns a handler for it, and `wireConnections` silently does nothing for an unknown action. A `{action:"export"}` connection is a no-op with no warning. | §4.10, T17 | A trap entry, **plus** the fix: either implement an `export` dispatcher routing to a host `onExport` callback (matching `onNavigate`/`onRefresh`), or drop `export` from the type until it has one. A declared action with no dispatcher is worse than an undeclared one. |
| 2 | **`navigate` cannot switch a view.** The dispatcher passes `options.viewId` through, and `<StrataApp>`'s `onNavigate` handles only `pageId` and `url`. Declarative view navigation is unreachable, which is why this app's stage is stepped rather than navigated. | §4.10 | Wire `viewId` in `<StrataApp>` (the `views` node already owns an index and already emits `viewChange`), or document the limitation in §4.2 of the manifest. |
| 3 | **`setUrlParam` writes an empty string for `viewChange` and `pageChange`.** `valueFromTrigger` reads `payload.value`, `payload.where` and `payload.oids` only; a `ViewChangePayload` is `{viewId}` and a `PageChangePayload` is `{pageId}`. The param is set, and it is blank. | §4.10, T17b | Extend `valueFromTrigger` to read `viewId`/`pageId`, and add a test. Until then, deep-link from a `button` with an explicit `props.value`, as §2.5 does. |
| 3b | **A `views` node's trigger source is hardcoded to `"views"`, and the node has no `id`.** So a connection can only address *all* views nodes at once, and a connection written against a node id fails silently. This is the single easiest wiring mistake to make in this codebase: nothing warns, the app just does nothing. | §4.10, T16b | Give `ViewsNode` an optional `id` and emit it as the trigger `source` (falling back to `"views"` for compatibility); add a `from:"<id>"` test. **And add a debug warning to `wireConnections` when a connection's `from` never matches any emitted trigger source over the app's lifetime** — that one warning would have caught this, and gaps 1 and 2 as well. |
| 4 | **A scroll page emits nothing on scroll.** `type:"scroll"` gives a scrolling body and `animate:"scroll-reveal"` uses an `IntersectionObserver` — but it publishes no trigger, so the scroll-story archetype's own signature loop (*section scrolls into view → apply a map state diff*) **cannot be wired declaratively**. Only a `views` node can apply `mapState`. | §4.10; `StrataApp.tsx` `Animated` | The highest-value gap here. Have `Animated` emit a `viewChange` (or a new `sectionEnter`) carrying the section's id when it becomes visible, so a `section` can carry a `mapState` the way a `ViewDef` does. Until then, the honest construction is the one in §2.2: a pinned stage stepped by a `views` node, with the narrative numbered to match. |
| 5 | **The export composers cannot carry a per-page provenance strip.** `PrintComposition` has an `attribution` footer; `AtlasPage` is `{title, image}` and has none. So a single figure can be evidenced and a multi-page pack cannot. | §4.10, T18 | Add `attribution?` (and optionally `legend?`) to `AtlasPage` and render it in `composeAtlasHtml` — a four-line change that makes `exportAtlas` usable for any evidenced document, and would let this app drop its app-local composer. |
| 6 | **The shipped `print` widget produces an unattributable PDF**, and `dataSource.sourceId` / `fromWidget` have reachability holes. `PrintWidget` calls `exportPDF` with `legend:false` and no `attribution`. `DataSourceManager.resolve` returns `undefined` for an unregistered `sourceId`, and `StrataAppProps` has no way to register one — so `FileDataSource`/`RestDataSource`/`StreamDataSource` cannot be reached from an `AppLayout`. `AttributeTablePanel` publishes no output, so `fromWidget` cannot consume a table. | §4.10 | Three entries: expose `legend`/`attribution` props on `print`; add a `dataSources?: DataSource[]` prop (or a `context.dataSources`) to `<StrataApp>`; and either have `table` publish its rows or say plainly in the manifest that only `query` and `analysis` do. **Also correct the manifest**: §4.1 marks the button/views emitters *pending*, and they ship (T16). |
| 7 | **A publication date is not where a service says its dates are.** Three of seven layers print a real vintage in `description`; one hides it two hops away in an AGOL item's HTML prose; three publish none. And `editingInfo.lastEditDate` disagrees with the real map date by up to two years. | §4.0, T3, T4 | A reading trap: *"never print `editingInfo.lastEditDate` as a vintage"*, with the SRA/LRA counter-example. This belongs in the reading half of the catalogue, beside the OID rule. |
| 8 | **No reachable California flood surface publishes an effective date** — not the layer, not the AGOL item, not the feature (`VERSION_ID` is a spec version; `SOURCE_CIT` is a study key, 1,119 of them `NP`). The authority that would settle it is on a host that is blocked network-wide. | §4.0, T12, T19 | A trap plus a rule: *a flood figure sourced from the Cal OES republication cannot be dated; say so rather than dating it from the item's creation timestamp.* |
| 9 | **A zero-byte HTTP 200.** `services.gis.ca.gov` returned an empty body once in seven requests and answered normally on retry. A client that treats a JSON parse failure as "no polygon here" converts a transport failure into a hazard verdict. | §4.3, T20 | A trap: *check for an empty body explicitly; never let a parse failure become an answer.* Pairs with the existing silent-truncation entries. |

**One finding worth harvesting as a template rather than a trap.** The construction in §2.2 — a
`type:"scroll"` page whose stage column is a plain `ContainerNode` with `style.position:"sticky"`, holding a
`views`/`slides` node that drives the map through `mapState` — is the only way to build the scroll-story
silhouette on the shipped surface today, and it is reusable. If gap 4 is closed it becomes unnecessary; if
it is not, serialize it into `strata/templates/` so the next scroll-story does not rediscover it.

---

## 8. Sources

**The framework and the obligation** — the spine, all read 2026-08-17.
- **TCFD, *Recommendations of the Task Force on Climate-related Financial Disclosures*, June 2017** —
  the eleven recommended disclosures, Figure 4, report page 14.
  `https://assets.bbhub.io/company/sites/60/2021/10/FINAL-2017-TCFD-Report.pdf` (HTTP 200, 74 pp,
  2,515,704 bytes). **The canonical `fsb-tcfd.org` path is HTTP 404** (T1). Monitoring transferred to the
  IFRS Foundation on the TCFD's disbandment, October 2023 — `https://www.ifrs.org/sustainability/tcfd/`.
- **IFRS S2 *Climate-related Disclosures*, issued June 2023** — ¶13(b), ¶22, ¶29(b), ¶29(c).
  `https://www.ifrs.org/content/dam/ifrs/publications/html-standards-issb/english/2023/issued/issbs2.html`
  (HTTP 200, 473,763 bytes).
- **California Air Resources Board, *Climate Related Financial Risk Disclosures: Draft Checklist*, posted
  2 September 2025** — section 1 is the requirement the rack answers.
  `https://ww2.arb.ca.gov/sites/default/files/2025-09/Climate%20Related%20Financial%20Risk%20Report%20Checklist.pdf`
  (HTTP 200, 6 pp, 170,988 bytes).
- **CARB SB 261 public docket** —
  `https://ww2.arb.ca.gov/public-comments/climate-related-financial-risk-reports-sb-261-docket`.
- **Statute:** SB 261 (Stern, 2023), California Health & Safety Code § 38533.

**The published hazard and geography layers** — endpoints, counts, fields and vintages in §3.2 and §4;
literal probe output in §4.0–§4.5.
- FEMA National Risk Index, census tracts, **data version December 2025 (1.20.0)** —
  `https://services.arcgis.com/XG15cJAlne2vxtgt/arcgis/rest/services/National_Risk_Index_Census_Tracts/FeatureServer/0`
  · item `9da4eeb936544335a6db0cd7a8448a51` (modified 2025-12-18). Attribution: Federal Emergency
  Management Agency.
- CAL FIRE Fire Hazard Severity Zones, **State Responsibility Area, map dated 29 September 2023** —
  `https://services1.arcgis.com/jUJYIo9tSA7EHvfZ/arcgis/rest/services/FHSZSRA_23_3/FeatureServer/0`.
- CAL FIRE Fire Hazard Severity Zones, **Local Responsibility Area, map dated 24 March 2025** —
  `https://services1.arcgis.com/jUJYIo9tSA7EHvfZ/arcgis/rest/services/FHSALRA25_v1_All/FeatureServer/0`
  (note the `FHSA`/`FHSZ` spelling split, T5). Statutory basis PRC §4201-4204.
- California Geological Survey, Seismic Hazard Zones of Required Investigation and Unevaluated Areas —
  `https://services.gis.ca.gov/arcgis/rest/services/GeoscientificInformation/Liquefaction/MapServer/0`
  and `/4`. Statutory basis PRC §2690 et seq. **No publication date is published** (T8).
- Cal OES, FEMA Flood Hazard Areas —
  `https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/FEMA_Flood_Hazard_Areas/FeatureServer/3`
  · item `8ce81773c5e64029ae8292f7c229dca4`. **No effective date is published at any level** (T12).
- U.S. Census Bureau TIGERweb, **Census Tracts, January 1 2022 vintage** —
  `https://tigerweb.geo.census.gov/arcgis/rest/services/TIGERweb/tigerWMS_ACS2022/MapServer/6`; bulk
  `https://www2.census.gov/geo/tiger/TIGER2022/TRACT/tl_2022_06_tract.zip`.
- FFIEC / CFPB HMDA data-browser aggregations, California 2023 —
  `https://ffiec.cfpb.gov/v2/data-browser-api/view/aggregations` (build-time only; T21).

**The scenario source, and why it is not used** — §3.3 and §4.7.
- NGFS Scenarios Portal and Data & Resources — `https://www.ngfs.net/ngfs-scenarios-portal/` and
  `.../data-resources`, read 2026-08-17. Current release **Phase V / version 5, November 2024**; the
  **retraction notice for Kotz et al. (2024)** is quoted verbatim in §4.7; next long-term release stated as
  **end of 2026**.
- IIASA Scenario Explorer — `https://data.ece.iiasa.ac.at/ngfs/` and `https://data.ene.iiasa.ac.at/ngfs`
  (SPA behind a Cloudflare challenge; the portal's own link is a login route).
- Zenodo `10.5281/zenodo.7085758`, *NGFS Climate Scenarios Data Set* v3.1 — a metadata record with **no
  files**; licence restricts redistribution of substantial parts.

**Assurance, and why the provenance strip has a deadline** — ISSA 5000 applies to engagements on
information reported for periods beginning on or after **15 December 2026**
(`https://www.iaasb.org/focus-areas/understanding-international-standard-sustainability-assurance-5000`,
read 2026-08-17).

**The benchmarks page-verified for §1**, each read 2026-08-17: Climate X (`climate-x.com/regulation/ifrs-s2`,
`/carta`, `/regulation/sb-261`) · XDI (`xdi.systems`) and ResilienceArc (`climatearc.org`) · Jupiter
Intelligence · Moody's/RMS Climate on Demand (`developer.rms.com/climate-on-demand/docs/introduction-to-climate-on-demand`)
· Workiva, Persefoni (`persefoni.com/blog/sb-261-climate-risk-disclosure-guide`) and Tracera
(`tracera.com/ifrs-software`) · Cape Analytics · HazardHub · GeoDataVision (`geodatavision.com/cra-maps/`).
The filed report read end to end: **Acuren, *Climate-Related Financial Risk Disclosure Report*, January
2026** — `https://www.acuren.com/wp-content/uploads/2026/01/Acuren-SB-261-Report.pdf`.

**FEMA National Risk Index instability, cited in §1** — Harvard EELP regulatory tracker
(`eelp.law.harvard.edu/tracker/rollback-fema-removed-future-risk-index/`) and NACCHO, both read
2026-08-17.

**Shared data record.** The California hazard-substrate probes reproduced literally in §4.1–§4.5 and §4.9,
and the feeds this recipe verified for the first time in §4.0, §4.6 and §4.7, are recorded in
`.private/data_sources/data_sources_ca.md` and `.private/data_sources/data_sources_national.md`.

**Template documentation used to build against** — `recipes/README.md` (the recipe contract),
`recipes/COMPONENT-MANIFEST.md` (widget and connection config; note the correction in §7 item 6),
`strata/docs/guide/app-design.md` (house defaults, silhouette families, the ship checklist),
`strata/docs/guide/building-apps.md` §7 (the build gate), `strata/docs/how-to/find-and-verify-data.md` §2
(the seven-step probe), and `strata/docs/troubleshooting.md` (where §7 is filed).
