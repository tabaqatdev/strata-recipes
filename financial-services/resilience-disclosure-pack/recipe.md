# Recipe — Resilience Disclosure Pack (Financial Services)

**State: Researched — buildable.** §§1–8 complete. Every endpoint is curl-verified and §4 carries its
literal output. First probed and written **2026-08-18**; **fully re-verified 2026-08-30** — §1/§1.1
re-studied against live pages, **§4 re-run end to end** (every figure reproduced to the cent; four new traps,
**T22–T25**), and §§2, 3, 5, 6, 7 and 8 revised to carry what that re-run found. The largest of the new
findings is **T22**: FEMA serves **four live releases** of the exposure layer whose California totals are
**4.34× apart**, so a figure descriptor must pin the **release**, not the dataset.

**Template:** `select-export` — silhouette **"the tray"**. The output document *is* the product; the layout
skeleton is written out in full in §2.2, so nothing has to be looked up elsewhere.

**Published brief** — verbatim from [tabaqat.net/solutions/financial-services](https://tabaqat.net/solutions/financial-services),
read 2026-08-13:

> **Resilience Disclosure Pack** — Status: **Soon**
> "Board and regulator output: exposure, scenarios, concentrations, narrative"
> Standard: **IFRS S2 · TCFD**

**The buyer of record is a chief risk officer at a listed company** — not necessarily a bank, and not the
head of ESG and disclosure who buys a regulator-facing filing tool. Two different buyers at two different
kinds of organisation is a real product boundary, and it decides §3: **if this app sells outside banking,
its exposure inputs are a corporate asset register, not a loan book.**

---

## 0. The boundaries this app is built inside

*Restated here in the recipe's own words so the build never has to look them up. These are hard
constraints, not preferences — each one has already killed a design decision below.*

| Boundary | What it forbids here |
|---|---|
| **Analytics layer, never a system of record** | The pack is an assembled argument, not an authoritative record. It coexists with whatever the customer already runs, and no output of this app is ever presented as the entity's books. |
| **On-prem behind the perimeter and SSO** | **No keyed provider, no cloud round-trip, and no external call the app cannot make from inside a bank's network.** This is the entry ticket, not a deployment footnote: every source in §3 either has a bulk path that lets it live inside the perimeter, or it is disqualified and its lane renders empty. |
| **Distance, not true drive-time** | Any proximity ring carried into a figure is a **labelled straight-line buffer**, on screen and in every export, unless a self-hosted routing engine inside the perimeter is named in this recipe. **None is named.** |
| **Near-real-time by refresh, not streaming** | Freshness is `refreshIntervalSeconds` / a `timer → refresh` connection. Nothing here claims a stream. |
| **No per-feature write path, no per-user row entitlements** | Read-only until the auth/editing release. Design for **team-level** views; a pack is shared by a team, not entitled row-by-row. |
| **Templates ship synthetic data, seeded and labelled** | Only the **claim text and narrative** are synthetic here (§3). Every figure is a real published output. The synthetic lane is labelled on screen with a persistent notice — never in a status line — and a synthetic number is **never** mixed into a measured figure. |
| **Public data is never synthesized** | A lane with no obtainable source **renders empty with its citation**, and the caption says so. §3 and §4 name one such lane and ship it empty on purpose. |

**Language — English only.** This app ships **one** language. There is no `lang-switch`, no Arabic locale,
no RTL mirroring, no bilingual field alias and no bilingual popup, legend or KPI caption. Text direction is
**LTR throughout**, and every label, alias, caption, chip, export header and PDF string is English. The
published Arabic solution name is deliberately not carried into the product.

> **Scope (honest).** Exposures, narrative and governance record are proprietary; deployed **on-prem behind
> the perimeter/SSO**. The app **assembles** a pack — it does not review, approve, or file one, and an
> assembled pack must never be styled to look signed off. Template data is **synthetic and labelled**.
> **Read-only** unless a writable authenticated ESRI backend is named. None is.

---

## 1. Study — the resilience narrative, and whether a figure stands behind each claim

*Re-studied and page-verified **2026-08-30**, replacing the previous study. Every product, standard and
regulator finding below was read on its own live page on that date, and each citation says what was actually
read. Where a page refused automated reading, that is stated in the line rather than papered over. This pass
re-verified the ten specialist products this category is normally measured against, found **four products none
of them names** that contest this app's ground more directly than most of the ten, and found **two academic
results and one named market category** that did not exist at the last reading and that force the
differentiator to be stated more narrowly than before. §3 and §4 are already paid — every service this app embeds is probed and carries its literal
output later in this file — so nothing here is asserted from memory.*

### The one business question

> **What goes into the board pack, in what order — and does the argument still stand once it is composed?**

**The decision it drives.** What to put in, how to sequence it, and what to cut before the board reads it.
That is a **composition** decision — taken by one person, against a meeting date, on a document already being
drafted. It is why the whole navigation of this app exists to fill a container that stays on screen the entire
time and counts itself. The **unsupported-claim count is the gate on that decision, not the decision itself**:
it names the sentence that cannot survive the ordering while the cheap moves are still available — *cut it,
soften it, or go and get the figure*. Asked four weeks later at review, the only moves left are to publish the
sentence anyway or to slip the meeting.

**Why this is worded as composition and not as a gap hunt — and why that is commercial, not editorial.** A
neighbouring product audits an **externally fixed** spine: a framework's published line items, asked one at a
time whether the evidence reaches them. That is an audit against *someone else's list*. This app has no list.
Its spine is **assembled by the author** — it *is* the argument being made — so the primary act is **selection
and sequencing**, and completeness is a property of the argument the author built rather than of a form they
were handed. Described as *"which claim has no figure"* the two products read as one thing built twice.
Described as composition they are plainly two apps, bought by two people for two meetings.

**The buyer of record.** The **chief risk officer of a listed company** — an organisation that is *not*
necessarily a bank, and whose exposure inputs are therefore a **corporate asset register**, not a loan book.
Two further personas share the surface without splitting it. The **pack owner** drafts, and must answer *is
every sentence in this narrative backed by a figure?* The **reviewer** — internal audit, the audit-committee
secretary, or an external assurance practitioner — asks the mirror question, *where did this number come from,
and when?* Those are the same question read from opposite ends, and one surface serves both.

### The obligations that decide it

**IFRS S2 — *Climate-related Disclosures*.** Effective for annual reporting periods beginning on or after
**1 January 2024**, earlier application permitted provided IFRS S1 is applied with it. Its stated objective is
"to require an entity to disclose information about its climate-related risks and opportunities that is useful
to users of general purpose financial reports in making decisions relating to providing resources to the
entity." The requirement that matters here is specific, and it is the reason this app exists: IFRS S2 "requires
an entity to disclose information about its assessment of its climate resilience **and that the entity uses
climate-related scenario analysis to inform that assessment**," so that investors can "understand the
resilience of an entity's strategy and business model to climate-related changes, developments and
uncertainties." The standard carries "proportionality mechanisms that enable entities to select an approach to
scenario analysis that is commensurate with their circumstances" — an entity may scale the *method*, but it may
not skip the assessment or leave it unevidenced. **Stability check, and it passed:** in **December 2025** the
ISSB issued targeted amendments, and they address **greenhouse gas emissions disclosures only**, reducing
duplication and transition cost. **The resilience and scenario-analysis legs this app serves were not touched.**
*Read: [ifrs.org — IFRS S2 standard page](https://www.ifrs.org/issued-standards/ifrs-sustainability-standards-navigator/ifrs-s2-climate-related-disclosures/)
and [ifrs.org — webcast: climate resilience and climate-related scenario analysis requirements in IFRS S2](https://www.ifrs.org/supporting-implementation/supporting-materials-for-ifrs-sustainability-disclosure-standards/ifrs-s2/webcast-climate-resilience-scenario-analysis/).*

**California SB 261 — the Climate-Related Financial Risk Act. The status moved since the last study, and it
moved in the direction that matters.** Companies with over **$500 million** in annual revenue doing business in
California must publish a **biennial climate-related financial risk report**. The statutory first deadline was
**1 January 2026**; the **Ninth Circuit enjoined enforcement on 18 November 2025** — while **declining** to
enjoin the companion SB 253 — and CARB confirmed it would not enforce the January deadline, opening the docket
for voluntary submission and saying it would set an alternate date once the appeal resolves. The court **heard
oral argument on 9 January 2026**, returning repeatedly to whether the statutes compel speech and whether that
speech is commercial. **As read on 2026-08-30, no merits decision was found.**

**What is new, and it is the point.** On **26 February 2026 CARB adopted its initial regulations implementing
SB 253 and SB 261** — while SB 261 enforcement remains stayed. Those regulations specify that an SB 261 risk
assessment "must align with one of several disclosure frameworks, including 'the Final Report of
Recommendations of the Task Force on Climate-related Financial Disclosures (TCFD)' (June 2017), 'the
International Financial Reporting Standards Sustainability Disclosure Standards (IFRS S2),' or comparable
governmental reporting standards." Separately, CARB **extended the SB 253 first-year deadline from 10 August to
10 November 2026** (announced 24 June 2026, with proposed regulatory modifications released 27 July 2026). So:
the regulator is actively building the machinery and has **named this app's two standards in adopted
regulation**, even though the clock on this particular statute is stopped.
*Read: [gtlaw.com — CARB adopts initial climate disclosure reporting regulations (16 March 2026)](https://www.gtlaw.com/en/insights/2026/3/carb-adopts-initial-climate-disclosure-reporting-regulations-to-implement-sb-253-and-sb-261) ·
[sullcrom.com — CARB approves initial regulations for SB 253 and SB 261 (March 2026)](https://www.sullcrom.com/insights/memo/2026/March/California-Air-Resources-Board-Approves-Initial-Regulations-SB-253-SB-261) ·
[whitecase.com — Ninth Circuit hears oral argument; no ruling yet](https://www.whitecase.com/insight-alert/california-climate-disclosure-laws-ninth-circuit-hears-oral-argument-no-ruling-yet) ·
[whitecase.com — Ninth Circuit temporarily halts SB 261 and CARB provides new guidance](https://www.whitecase.com/insight-alert/california-climate-disclosure-laws-ninth-circuit-temporarily-halts-sb-261-and-carb) ·
[corpgov.law.harvard.edu — SB 261 implementation halted: injunction pending appeal (3 December 2025)](https://corpgov.law.harvard.edu/2025/12/03/california-climate-disclosure-law-sb-261-implementation-halted-ninth-circuit-grants-injunction-pending-appeal/) ·
[pillsburylaw.com — Ninth Circuit oral argument highlights](https://www.pillsburylaw.com/en/news-and-insights/ninth-circuit-challenge-california-climate-disclosures.html).*

> **Design consequence, unchanged and now better evidenced.** The mandate is **live but paused, and being
> written anyway**. The app must therefore **not** present itself as a compliance or filing tool, must not track
> a statutory deadline, and must not style its output as a submission. It assembles the **argument a CRO owes a
> board** — an obligation that does not switch off when a court stays a statute, and does not switch on when the
> stay lifts. Note also that an SB 261 report is **public** by design, whereas the board pack this app assembles
> is **internal**. The app must never blur the two, and nothing in it may imply the pack is the filing.

**ISSA 5000 — *General Requirements for Sustainability Assurance Engagements* (IAASB). This is the clock, and
it is now close.** Effective for assurance engagements on sustainability information reported for periods
beginning on or after **15 December 2026** — **roughly fifteen weeks from this reading** — with early
application permitted and encouraged. The practitioner must obtain sufficient appropriate evidence; estimates
and **forward-looking information** must "be supported by evidence and based on proper methods, assumptions and
management intentions." Critically for a narrative product, the standard reaches **qualitative** disclosure:
the practitioner determines materiality for quantitative disclosures and **considers materiality for
qualitative disclosures**, and in assessing whether sustainability information is materially misstated must
consider qualitative factors including **inaccurate narrative disclosure** — an area understood to demand
significant practitioner judgement. That converts *"which claim has no figure"* from good drafting practice
into a question an outsider will ask, on a date already in the calendar.
*Read: [iaasb.org — ISSA 5000 adoption and implementation](https://www.iaasb.org/consultations-projects/issa-5000-adoption-and-implementation) ·
[IAASB final pronouncement — ISSA 5000 (PDF)](https://ifacweb.blob.core.windows.net/publicfiles/2025-01/IAASB-International-Standard-on-Sustainability-Assurance-ISSA-5000.pdf) ·
[kpmg — are you ready for ISSA 5000?](https://assets.kpmg.com/content/dam/kpmgsites/cn/pdf/en/2025/05/enhanced-sustainability-assurance.pdf.coredownload.inline.pdf) ·
[protiviti.com — ISSA 5000: global standard, what this means for you](https://www.protiviti.com/us-en/blogs/issa-5000-sustainability-reporting).*

### The failure is documented, dated and sized — not hypothesised

**FRC — thematic review of climate-related financial disclosures by AIM and large private companies,
21 January 2025, twenty companies across a variety of industries.** The FRC "were critical of the generic
disclosures provided by some companies and noted that **several companies didn't provide an analysis at all**"
— that is, no scenario analysis of the resilience of the business model and strategy, despite it being a
requirement. Others gave disclosures "not sufficiently company specific," and governance disclosures were found
"unstructured and spread throughout the annual reports." Its earlier review of metrics and targets found
boilerplate language about climate having been "considered" giving "little insight on impacts," and that
"explanations of how climate targets affect financial statements still need improvement" — the missing link
between a climate claim and any quantified impact. **This is a dated, sized, regulator-published measurement of
exactly the defect this app counts.**
*Read: [FRC — Thematic Review: Climate-related Financial Disclosures by AIM and Large Private Companies (PDF)](https://media.frc.org.uk/documents/Climate-related_Financial_Disclosures_by_AIM_and_Large_Private_Companies.pdf),
with date and sample size confirmed at [burges-salmon.com](https://www.burges-salmon.com/articles/102jzda/frc-thematic-review-on-climate-related-financial-disclosures-by-aim-and-large-pri/) ·
[frc.org.uk — thematic review of climate-related metrics and targets disclosures](https://www.frc.org.uk/news-and-events/news/2023/07/frc-thematic-review-examines-quality-of-climate-related-metrics-and-targets-disclosures/).*

**ESMA — greenwashing carried forward into the 2026–2028 supervisory priorities.** It was a stated priority for
2025–2026 and remains one for **2026–2028**, with a report on greenwashing risk in the sustainable investment
fund market planned for **Q2 2026**. ESMA holds that market participants "should avoid vague sustainability
language, exaggerated claims, or aspirational language unsupported by documented processes," and the European
Supervisory Authorities define greenwashing as a practice whereby "sustainability-related statements,
declarations, actions, or communications **do not clearly and fairly reflect the underlying sustainability
profile** of an entity, a financial product, or financial services." Read literally, the supervisory definition
of greenwashing **is** the gap between a statement and the thing underneath it — which is the gap this app
makes countable.
*Read: [ropesgray.com — ESMA 2026-2028: tackling greenwashing remains key priority](https://www.ropesgray.com/en/insights/viewpoints/102k049/esma-2026-2028-tackling-greenwashing-remains-key-priority)
(⚠ this page returned **HTTP 403** to direct fetch; read via its indexed page text and corroborated against
ESMA's own materials) ·
[esma.europa.eu — sustainable finance activities](https://www.esma.europa.eu/esmas-activities/sustainable-finance) ·
[esma.europa.eu — ESAs final report on greenwashing, June 2024 (PDF)](https://www.esma.europa.eu/sites/default/files/2024-06/ESMA36-287652198-2699_Final_Report_on_Greenwashing.pdf).*

**PwC Global Investor Survey — the demand-side number, and it is still the most recent one published.** **94%**
of investors believe corporate reporting on sustainability performance contains **unsupported claims** (up from
87% the prior year), of whom 15% say so "to a very large extent" and 79% at moderate or greater extent; **345**
investors and analysts surveyed. A search for a 2025 or 2026 successor found none, so this remains the standing
figure and must always be cited with its year.
*Read: [pwc.com — 2023 Global Investor Survey press release](https://www.pwc.com/gx/en/news-room/press-releases/2023/pwc-2023-global-investor-survey.html) ·
[esgtoday.com](https://www.esgtoday.com/94-of-investors-say-corporate-sustainability-reporting-contains-unsupported-claims-pwc/).*

### What the market actually ships — page-verified 2026-08-30

**The ten usual specialists, re-read.** Each was read on its own page this pass. Two corrections to the standing
record carry forward and are now confirmed a second time.

| Product | What it ships, as read on its own page | Where it bites here |
|---|---|---|
| **Climate X** | *Spectra*: asset-level physical risk over "2bn+ assets", "11 hazards including flood, wildfire, heat and drought at address-level precision"; "IPCC CMIP6 SSPs, CMIP5 RCPs and NGFS pathways across 2030, 2040 and 2050 horizons"; "ISSA 5000 assurance-ready methodology"; and the positioning line "one asset-level data spine serves SB 261, IFRS S2, ESRS E1 and TCFD-aligned filings", the platform "trusted by institutions managing over $13 trillion in assets". | **The closest thing to a competitor, and it stops short of the product — confirmed again on its own SB 261 page.** It is explicitly a *data spine feeding* filings: it "flags the assets driving the risk, supports adaptation prioritisation, and tracks progress year-over-year." Neither its IFRS S2 page nor its SB 261 page names a report-authoring surface, a narrative, a board pack, or any binding between a sentence and a figure. It hands you evidence; it never tells you which of your sentences lacks any. |
| **XDI** | The *XDI Climate Risk Hub* — "on-demand, physical climate risk analysis for financial institutions, companies, and governments worldwide", "at the touch of a button, from screening a single asset or portfolios of tens of thousands of assets": three risk rating bands, financial risk metrics across eleven hazards, four scenarios, five-year steps to 2100, 5 m × 5 m resolution, used to "meet compliance and disclosure obligations". | **Confirms the failure mode this app exists to fix, and has moved further into self-service since the last reading.** Its corporate reporting deliverables remain a slide deck, a presentation-ready PDF and a CSV "easily embedded into wider company reporting" — the figure leaves the analytical system as a picture and is pasted into someone else's deck, severed from its query, scenario and vintage. The Hub page describes metrics and ratings and **does not** describe report generation, narrative or documentation assembly. ⚠ **Verification limitation:** `xdi.systems/corporates` now **302-redirects to `archive.xdi.systems/corporates`**, which returned **HTTP 503** on this pass, so the corporate-deliverables wording is carried from the prior reading, not re-read today. |
| **Jupiter Intelligence** | *ClimateScore Global*: "multi-hazard, asset-level metrics with global coverage — 22.3 billion locations, 22k+ metrics per location"; "multiple IPCC-aligned scenarios and flexible time steps — from now to the year 2100"; a "financial translation layer" giving "direct linkage from hazard metrics to expected loss, avoided loss, and adaptation ROI"; "full documentation, methodological clarity, and observed-data validation". Plus a **Compliance Hub** with "structured workflows" and "structured outputs for ESRS-E1 reporting", and a **CSRD Module** offering "CSRD-ready reports". | **The roster's nearest approach to document generation, and it must be reported honestly.** Compliance Hub does produce framework-shaped output and "documentation that aligns with regulatory definitions and assurance requirements" — but it is generated *from the analytics outward against a fixed framework's requirements*, in the shape of a completeness workflow. Its auditability claim is auditability of the **model** — "trace every assumption" — not of the **document**. Neither page authors a narrative or checks whether a sentence has a figure behind it. |
| **Moody's (incl. RMS)** | *PortfolioStudio™*, providing "a full view of physical and transition risk"; outputs spanning stress testing, "risk disclosure and regulatory reporting", investment decisioning, and financial quantification of chronic and acute physical risk. Frameworks named: **TCFD, ISSB, CSRD, PCAF, ORSA, SFDR**. | Portfolio views and model output. The page names "risk disclosure and regulatory reporting" as a **workflow context** and explicitly does **not** name a disclosure-document assembly tool, a narrative authoring surface, or any claim-to-figure binding. No pack assembly. |
| **Cape Analytics** (Moody's) | Property intelligence via "computer vision, machine learning, and geospatial imagery", giving "immediate, detailed risk assessments for properties on an individual address basis throughout the United States". **Roster update:** Moody's announced the acquisition on 13 January 2025 and it closed in Q1 2025; Cape now sits inside Moody's **Intelligent Risk Platform**, and `capeanalytics.com` no longer resolves independently. | **Out of contest.** Property-level underwriting attributes; no disclosure surface at all. Worth recording only that both of the roster's property vendors now sit inside larger platforms. |
| **HazardHub** (Guidewire) | "Property risk data & peril risk scores for underwriting" — a national catalogue of perils across air, water, earth and fire, with "risk scores and the supporting underlying information for any property in the United States" returned in "less than 2 seconds" via API. | **Out of contest.** An underwriting API. Instructive only in that even here the vendor ships the score *with* its supporting information: the industry norm is to hand over evidence, never to check its use. |
| **ZestyAI** | Peril models (Z-FIRE and siblings) scoring "property-level risk with proven accuracy and regulatory approval", delivered by batch and API "across underwriting, renewal, and reinsurance workflows". | **Out of contest, and instructively so:** its "regulatory" surface is **insurance rate filings** before a state insurance department — a different regulator and a different document — and that approval "does not automatically transfer to other states." Nothing about climate disclosure. |
| **FFIEC / CRA tooling** (GeoDataVision) | "CRA Assessment Area Maps", "Loan Distribution Maps", "CRA Performance Evaluation Reports", "Key Performance Benchmark Reports", Community Needs Assessment Reports, data scrubs and geocoding, sold as "comprehensive and in-depth CRA packages". *(New this pass: the site now also lists a "Climate risk map demo" among its mapping products, with no IFRS S2 or disclosure detail attached to it.)* | **Out of contest on mandate** (CRA 12 CFR 25, not IFRS S2) — but it is the one benchmark that genuinely assembles an evidence package for an examiner, and its shape is a **completeness package against a fixed external list**. That is precisely the shape this app must not take (§1.1). |
| **Kalibrate** | "Location intelligence & Retail Analytics" — "the gold standard platform for centralized location decisions and powerful analytics", site selection and analysis, network planning for fuel and convenience retail, pricing and volume forecasting. | **Out of contest.** The page carries **no** ESG, sustainability, disclosure, board-reporting or governance content of any kind. |
| **Buxton** | **Roster correction, now confirmed twice.** `buxtonco.com` **301-redirects to `audiense.com/products/audiense-in-person/`**, which states: "The Buxton location intelligence platform is now part of Audiense. Since 1994, leaders in healthcare, restaurants, hospitality, and retail have relied on Buxton to support market planning, site selection, and location performance optimization." The product is trade areas, site scoring, foot traffic ("44 billion foot traffic data points") and market prioritisation. | **Out of contest**, and the roster entry is stale: Buxton is no longer an independent product and should be recorded as *Buxton (now part of Audiense)*. |

**The four the roster misses — and these are the real incumbents.**

- **Workiva** — the disclosure-management platform whose territory this app actually overlaps, and the single
  most important entry here. Its published positioning: a platform that "integrates financial reporting, ESG
  and sustainability reporting, and audit and risk"; that "automatically links data across reports from various
  sources, including general ledger and carbon accounting systems"; that "captures change history with a
  complete audit trail for assurance" and "sets controls for authorship with accountability"; version control,
  approval workflow, permissions and iXBRL/SEC-ready tagging — such that external auditors can "trace any
  disclosed figure from the report back through the approval workflow to the source data entry." ⚠ **Honest
  limitation, and it is now the second consecutive pass:** `workiva.com` returned **HTTP 403** to every direct
  fetch attempted here (`/solutions/esg-reporting` and the support-centre sustainability-reporting article), so
  this entry rests on Workiva's own **indexed page text** surfaced through search rather than on a browser
  read. **Direct page-verification of Workiva remains owed before §8 is finalised.** **Where it bites, and
  where it does not:** linking binds *a number that exists* to *the places it appears*. A sentence with **no**
  number has nothing to link, produces no tag, breaks no reconciliation and trips no anomaly — it is
  **structurally invisible** to a linking engine. That seam is where this app works.
- **The disclosure-management category as a whole** — and it has moved closer since the last reading, which
  must be said plainly rather than minimised. The category is now described in its own literature as bringing
  "reporting data, narrative, evidence and responsibilities into a centralised and governed environment" and
  "connecting numbers, explanations, and approval evidence", with buyer-side evaluation criteria that
  explicitly include **"Source Data Linking and Refresh Control"** and **"Collaborative Narrative Authoring"**,
  and controls spanning "reviewer sign-offs, source-data validation... disclosure checklist completion,
  evidence retention, and reconciliation to approved financial statements." **This is camp 2 reaching toward
  narrative.** It does not close the seam: every mechanism listed is anchored on an approved figure and traces
  *forward* from it, and none of the category descriptions read here counts, flags or even names a narrative
  statement that has **no** number behind it. *Read:
  [wolterskluwer.com — the new era of disclosure management: integrated narrative reporting](https://www.wolterskluwer.com/en/expert-insights/integrated-narrative-reporting)
  (⚠ **HTTP 403** to direct fetch; read via indexed page text) ·
  [insightsoftware.com — Certent disclosure management](https://insightsoftware.com/certent/disclosure-management-software/) ·
  [expertinsights.com — disclosure management software, 2026](https://expertinsights.com/compliance/the-top-disclosure-management-software).*
- **CtrlPrint** — annual and sustainability report **production**, and it has grown an AI leg since the last
  reading. *TrackChanges* "records every single keystroke, acting as a neutral record of truth", giving "a
  comprehensive audit trail for the narrative"; chapters check out with changes recorded automatically;
  role-based section locking lets "Sustainability teams write the 'Non-Financial Statement' while Finance teams
  work on the 'Financial Statements' within the same master layout"; Excel/Word/InDesign integration; ESRS
  taxonomy tagging and ISSB support; and new this pass, an **AI-powered Change Summary** that "allows reviewers
  to instantly generate a narrative summary of material changes between two versions of a report." Same blind
  spot, one layer richer: it governs **what changed**, never **what is unsupported**. *Read:
  [ctrlprint.com](https://ctrlprint.com/) · [ctrlprint.com — TrackChanges](https://ctrlprint.com/trackchanges/).*
- **The board-writing and board-management field** — and here the finding is sharper than last time, because
  the AI layer is now shipping. **Board Intelligence's *Lucia*** gives "live feedback and real-time prompts that
  encourage your team to think more critically as they compile their reports", "auto-summarization to build
  powerful executive summaries that prioritize the key points", and "Tableau and PowerBI integrations that link
  real-time data dashboards directly into your papers". Read directly, the page makes **no claim to verify
  statements against underlying data, to check whether a claim is evidence-backed, or to count anything.**
  **Diligent** now ships *Smart Book Summary*, which "condenses complex materials into concise, cross-referenced
  takeaways", and *Smart Legal Scanner*, which "analyzes board pack content in real time, identifying potential
  risks, inconsistencies, and missing regulatory references"; commentary in the field notes AI that flags
  "positivity bias" where reports "underrepresent bad news or downplay risk". **None of it asks whether a
  sentence has a figure behind it.** *Read:
  [boardintelligence.com — Lucia](https://www.boardintelligence.com/en-us/lucia) ·
  [diligent.com — harnessing AI for board pack preparation (21 March 2025)](https://www.diligent.com/resources/blog/ai-board-pack-preparation).*
  **This remains the single most telling competitive finding: the board-writing world now ships live critics for
  *style*, for *legal completeness*, and for *tone*. Nobody ships a live critic for *evidence*.**

**And the closest thing on our own side of the fence — an Esri partner, not in the roster.** **Geoneon's
Climate Risk Reporting Solution**, listed in Esri's partner directory, is "an innovative geospatial approach
that enables **finance teams, auditors, asset managers, and regulatory bodies** to comprehend and incorporate
climate risk insights into their financial reporting processes", providing "actionable climate risk insights
for comprehensive financial disclosures", simplifying "complex geospatial data for easier incorporation into
financial reports", and improving understanding of "potential impacts on asset carrying values". What Geoneon
itself ships is data products — vegetation mapping at 0.3 m and 10 m, a wildfire severity index, heat
intelligence, monitoring dashboards. **It is a supply-side product aimed squarely at the reporting audience,
and it is the nearest neighbour this app has: it stops at "easier incorporation".** Nothing there authors a
narrative, assembles a board document, or binds a sentence to a figure. Esri's own finance and insurance page
is the same shape one level up — "give regulators, stakeholders, and clients the evidence-based reports they
need to feel confident in your organization's financial resilience", "generate and share intuitive map-based
visuals" — with **no disclosure-document assembly, no narrative surface and no claim-to-figure binding named
anywhere**; and ArcGIS's business hub offers "spatially enabled workflows for climate-driven risks based on
frameworks such as TCFD, GRI Standards, UN SDGs, and SASB" for "scoring and communicating" climate impact.
*Read: [esri.com — Climate Risk Reporting Solution by Geoneon](https://www.esri.com/partners/geoneon-a2T5x000007dlXsEAI/climate-risk-reporti-a2d5x000005VsisAAC)
(⚠ the partner detail page returned **HTTP 404** to direct fetch; read via its indexed page text) ·
[geoneon.com](https://www.geoneon.com/) ·
[esri.com — climate-related financial risk for insurance & finance](https://www.esri.com/en-us/about/climate-action/overview/climate-risk-finance-insurance).*

**The adjacent field that did not exist at the last reading — and it narrows the claim.** Two results and one
market category have appeared around the idea of checking claims against evidence. Honesty requires they be
stated before the differentiator is:

- **Greenwashing-detection NLP is a surveyed field, and it cannot do this.** *Detecting Greenwashing: A Natural
  Language Processing Literature Survey* (arXiv:2502.07541v2) finds that "several tasks, such as climate topic
  identification, climate risk classification, and the characterization of environmental claim types, now
  achieve near perfect performance" — but that **"no dataset of verified greenwashing cases currently exists"**
  and "most studies evaluate proxy tasks rather than greenwashing, leaving the field without empirical
  foundations for end-to-end detection." These systems read **text** and identify **linguistic patterns** —
  over-positivity, vagueness, selective omission. They cannot verify a claim against underlying performance
  data, and they operate on the **published** report.
- **The claim–evidence matrix now has an academic name — in a different domain, and post-hoc.** *EvidenceLens:
  A Claim-Evidence Matrix for Auditing Financial Question Answering* (arXiv:2606.23724, **24 June 2026**) maps
  claims to their supporting evidence sources, motivated by the finding that models "frequently generate
  responses containing unsupported claims and misleading statements". It audits **already-written** outputs, in
  the financial-QA domain, over **text**.
- **A market category is being named.** Forecasters now publish an "Anti Greenwashing Compliance Tools" market,
  with software and platforms leading and corporate sustainability reporting the leading application, described
  as "the massive transition from spreadsheets to AI-driven verification engines".

  *Read: [arxiv.org — greenwashing NLP literature survey](https://arxiv.org/html/2502.07541v2) ·
  [arxiv.org — EvidenceLens (PDF)](https://arxiv.org/pdf/2606.23724) ·
  [futuremarketinsights.com — anti-greenwashing compliance tools market](https://www.futuremarketinsights.com/reports/anti-greenwashing-compliance-tools-market).*

**What that changes.** It is no longer honest to say the idea is unthought-of. It **is** honest — and better
evidenced than before — to say that every shipped and published approach is **textual, model-based, post-hoc
and applied to a finished document**, and that the research field itself reports it has no ground truth. This
app's mechanism is the opposite on all four axes: **structural** (a claim either holds a reference to a figure
descriptor or it does not — no model, no inference, nothing to be wrong about), **at composition time**, over
**live geospatial figures**, **inside the perimeter**. That is a narrower claim than the last study made, and a
stronger one, because it does not depend on beating anybody's model.

### The seam — and the number that would be new

The market divides into four camps now, and the failure still lives in the joints between them:

1. **Hazard and risk-data vendors** — Climate X, XDI, Jupiter, Moody's/RMS, and on the mapping side Esri and
   partners such as Geoneon — produce figures and hand them over: an API, a CSV, a slide, a PDF page, a
   dashboard.
2. **Disclosure-management and report-production platforms** — Workiva, CtrlPrint and the wider
   disclosure-management category — govern the document: version control, approvals, audit trail, tagging, and
   linking of **numbers that already exist**.
3. **Board-writing and board-management tools** — Lucia, Diligent's AI layer — critique the **prose**: clarity,
   insight density, structure, legal completeness, tone.
4. **Greenwashing-detection research and the anti-greenwashing tooling market** — read the **finished text** and
   score its language for deception, with no ground truth and no access to the underlying figure.

A figure crosses from camp 1 into camp 2 as a **picture**, severed from the query, scenario, extent and vintage
that produced it. Camp 2 can prove where a number came from — but only once the number is *in* the document.
Camp 3 never looks at whether a number is there at all. Camp 4 arrives after the document is finished and
guesses from the wording. **The bond between a claim and its figure, checked while the claim is being written,
is nobody's product.** That is the gap — and it is the same gap the FRC keeps writing up, the one ESMA's
definition of greenwashing describes, the one ISSA 5000 will make an outsider ask about from 15 December 2026,
and the one 94% of investors already assume is there.

> **The number that would be new:**
>
> ### `6 figures · 4 claims · 2 unsupported`
>
> — counted **live, while the pack is being assembled**, and printed on the assembled draft itself.

Four properties make it new rather than a re-skin of a completeness score:

1. **It counts in the direction nobody counts.** Linking platforms count *numbers that have a source*. This
   counts *sentences that have none*. A claim with no figure generates no link, no tag, no reconciliation break
   and no anomaly, so it cannot be surfaced by a linking engine at all — and the regulators' own review
   findings are about exactly that class of sentence.
2. **It counts structurally, not textually.** The count falls out of the data model: a claim record either holds
   a reference to a figure descriptor or it does not. It needs no language model, no classifier and no
   ground-truth corpus — precisely what the greenwashing-detection literature reports the field lacks. It cannot
   be wrong about the wording, because it never reads the wording.
3. **It counts live figures, not pictures.** Each item in the tray is a **figure descriptor** — the layer, the
   filter, the scenario, the extent — re-rendered on demand and carrying a **provenance strip** (source ·
   vintage · scenario · method). A tray holding PNGs would make the count a lie the moment the data moved
   underneath it.
4. **It is timed to the moment the decision is still cheap.** Camp 2's audit trail answers the reviewer *after*
   the document exists; camp 4 answers a critic after it is published. This answers the author *while it is
   being built*, when cutting a sentence costs nothing.

A subordinate readout falls out of the same state and is worth carrying: **`1 figure whose source carries no
retrievable vintage`** — undated evidence, flagged **per tray item**. It is a property of an item, not a
checklist of requirements; §1.1 explains why that distinction is binding rather than cosmetic.

**What the number is not.** Not a compliance score, not an assurance opinion, not a greenwashing score, not a
grade. Two unsupported claims may be entirely correct editorial choices. The app makes the gap **visible**; the
judgement stays with the author.

### Honest scope

- **The app assembles a draft.** It does not review, approve, sign or file anything, and an assembled pack is
  **never styled to look reviewed, approved or filed**. A persistent *"assembled draft — not reviewed, not
  filed"* notice appears on screen **and in every export**.
- **It sources nothing of its own.** Its evidence surfaces are exposure, scenario and concentration figures
  produced elsewhere, plus the published standard's own text; its §3 is a dependency list and its §4 is a
  **composition check** — every figure descriptor re-renders from a cold start, every provenance strip resolves
  to a real source and a real date.
- **It judges nothing about language.** It never scores prose, never classifies a claim as greenwashing and
  never infers intent. It reports one structural fact: this claim has a figure bound to it, or it has none.
- **Corporate asset register, not a loan book.** The buyer is a CRO at a listed company, so the exposure inputs
  must be re-derived for an asset register. Any inherited loan-portfolio data model is wrong here.
- **Analytics layer, never a system of record.** It coexists with whatever the customer already runs.
- **On-prem, behind the customer's perimeter and SSO.** No keyed third-party provider, no cloud round-trip, no
  external call the app could not make from inside a corporate network. This is the entry ticket, not a
  deployment footnote — and it is why none of the four camps above can simply be bought instead.
- **Read-only.** No per-feature write path and no per-user row-level entitlements until the auth/editing
  release — design for team-level views.
- **Distance, not drive-time.** If any figure carried into the pack shows a proximity ring, it is a **labelled
  straight-line buffer** unless a self-hosted routing engine inside the perimeter is named. **None is named.**
- **Near-real-time by refresh, not streaming.**
- **Synthetic, seeded and labelled.** In the template only the **claim text and narrative are proprietary and
  synthetic**; the figures are real published outputs and the standard's text is transcribed, never invented.
  The synthetic lane is labelled on screen with a persistent notice, never in a status line, and a synthetic
  number is never mixed into a measured figure. A lane with no obtainable source **renders empty with its
  citation**.

### Market: where the data is verifiable is not where the buyer is

**Stated plainly, because it changes what this build proves and what it does not.** The verified market for this
build is **US–California**. That is where the hazard, boundary and reporting-geography substrate is public,
probeable and citable, and — as this study establishes — where a TCFD/IFRS S2 disclosure mandate (SB 261)
attaches by statute to companies of exactly this buyer's revenue profile, and where the regulator adopted
implementing regulations naming both standards on 26 February 2026. **That is not where the buyer is.** The
named US prospects for this category are **Maryland-based**, and internal targeting is **Saudi-first**. So the
California build demonstrates the *product* against data anyone can check; it does **not** demonstrate the
*market*. Three consequences to carry forward rather than paper over:

1. **A California-verified §3/§4 has verified one market, not two.** Nothing in this study is evidence about
   Saudi or GCC data availability, and no source read here speaks to a GCC disclosure mandate.
2. **The demo geography must not leak into the pitch.** The pack this app assembles is jurisdiction-agnostic by
   design — it binds claims to figures, whichever regulator's frame those figures were built for. The California
   layers are the *demonstration substrate*, not the value proposition.
3. **Even in California the statute is not the reason to buy.** SB 261 enforcement is stayed. The obligation
   this app serves is the CRO's duty to the board and the assurance practitioner's question under ISSA 5000 —
   neither of which is stayed. A pitch that leans on the California deadline is leaning on the one thing a court
   has paused.

### Language: English only

**This app has no Arabic or RTL surface.** No bilingual audience is promised, no language switcher is designed,
and the published Arabic solution name is deliberately not carried into this study or into the product.
Authored in English, shipped in English. Every label, alias, caption, chip, export header and PDF string is
English, and text direction is LTR throughout.

### Out-of-scope findings, recorded rather than designed for

- **A GCC/Arabic audience may exist, and this study did not verify one.** Internal targeting is Saudi-first, but
  nothing read here establishes a GCC disclosure mandate, an Arabic-language board-pack convention, or a
  bilingual requirement. Recorded as a finding. **The decision to add a second, bilingual app is not one a §1
  gets to take** — it belongs to whoever owns the category.
- **The SB 261 litigation is still unresolved.** Argued 9 January 2026; no merits decision found as of
  2026-08-30. If the Ninth Circuit rules and enforcement resumes, the mandate hardens and buying urgency rises;
  if the statute is struck on First Amendment grounds, this app's justification is **unaffected**, because its
  obligation is the CRO's duty to the board and the assurance question under ISSA 5000, not the statute.
  Re-check before any customer-facing claim about California — but it is not a gate on the build.
- **The narrative leg is the contested leg.** The compelled-speech argument bites harder on SB 261's
  **narrative-style** requirements than on SB 253's data-driven ones, which is why SB 253 was not enjoined and
  SB 261 was. One more reason for the app to stay firmly on *"does this sentence have a figure"* and well away
  from *"is this disclosure compliant"*.
- **The anti-greenwashing tooling market is forming, and it will eventually claim this ground in words.**
  Nothing in it today works structurally or at composition time, but the language will collide. The product
  should describe itself by its **mechanism** (a claim is bound to a figure descriptor, or it is not) rather
  than by its **outcome** (fewer unsupported claims), because the mechanism is defensible and the outcome will
  be claimed by everyone.
- **Three verifications remain owed to the record.** **Workiva** blocked direct fetching for a second
  consecutive pass (HTTP 403) and still needs a browser read before §8 is finalised. **XDI's**
  corporate-deliverables page now redirects to an archive host that returned HTTP 503, so those quotes are
  carried rather than re-read. **Esri's Geoneon partner page** returned HTTP 404 to direct fetch and was read
  through indexed page text.
- **Two corrections to the standing competitive record, both now confirmed.** **Buxton** is no longer an
  independent product — its platform is part of **Audiense**. **Cape Analytics** is no longer an independent
  product — the Moody's acquisition closed in Q1 2025 and it sits inside Moody's Intelligent Risk Platform.
  Both should be recorded that way, and **Workiva / the disclosure-management category** and **Board
  Intelligence / Diligent** should be added as this solution's true incumbents, since none of the ten usual
  specialists contests its ground.

**Verdict on §1.** Nothing found reshapes the design or invalidates the solution. The research **hardens** the
regulatory case — CARB has now named TCFD and IFRS S2 in adopted regulation, and the ISSA 5000 clock is about
fifteen weeks out — and the incumbents are page-confirmed a second time to stop exactly where this app starts.
The one finding that changes anything is a **framing** change: because a claim–evidence matrix now exists as an
academic object and an anti-greenwashing tooling market is being named, the differentiator must be stated as
*structural, at composition time, over live geospatial figure descriptors, inside the perimeter* rather than as
*nobody has thought of this*. That is a §1 wording change, not a §2 design change.

### 1.1 What this app must not become — the devices that belong to other apps

*Written to stand alone. No file, path or sibling recipe is referenced anywhere below; each neighbouring product
is described by what it does, so this section stays true when the recipe is read on its own or handed to
someone who has never seen the rest of the family.*

**What this app owns, exclusively.** The **accumulating tray** — a panel that gathers figure descriptors across
surfaces and survives navigation between them; the **claim written against a figure**; and the
**unsupported-claim count** derived from the relationship between the two. No other app in this family may grow
a tray, and this app may not surrender it.

**The regulator-facing disclosure app owns the completeness rack — and that forbids the most tempting thing
here.** A separate product in the same family serves a bank's head of ESG and disclosure and is built for a
**regulator**, not a board. Its organising device is a **completeness rack**: a fixed spine of a framework's
published line items, scrolled one at a time, with a sticky counter reading *"14 of 21 evidenced · 3 missing ·
4 not coverable"*, where a **requirement** with no evidence is the alarm. **This app must contain no
completeness rack, no requirement counter, and no externally-dictated spine.** Its spine is **assembled by the
author** — the argument being made — and its counter counts **claims**, never **requirements**. This is not a
stylistic preference. Both products were once described in nearly identical one-line terms, and they were ruled
two products on four independent grounds: different buyers at different kinds of organisation (a bank's
disclosure head versus a listed company's chief risk officer, whose inputs are an asset register rather than a
loan book); different failure modes (*a requirement is unevidenced* versus *a claim is unsupported*); different
organising spines (**fixed externally** versus **assembled by the author**); and different destinations (a
public filing versus an internal board pack). **If this app grows a completeness rack, or that one grows a
tray, the two have collapsed into a single product and the separation reopens.** Treat that as a build-blocking
condition, not a note. It is also the boundary the market pushes hardest against: the one benchmark in this
space that genuinely assembles an evidence package does it as a completeness package against a fixed external
list, and every framework module shipped by the risk-data vendors is shaped the same way. Drifting that way is
drifting into a competitor's shape *and* into a sibling's, at once.

**The collateral and portfolio-exposure app owns the brushable chart rail with a stacked chip row.** That
product's entire navigation is cross-filtering: brush a peril band or a value range and the map, every sibling
chart and the exposure KPI re-scope together, with active filters stacking into a visible chip row carrying
per-chip removal and a Clear-all. **This app's evidence surfaces must not become a cross-filtering analytics
rail.** Here a surface exists to *produce one figure worth putting in the tray* and then to be left; the moment
the author is brushing rather than choosing, this app has become that one. That product's **persistent
hazard-vintage notice bar** is likewise its device — here vintage travels on the **per-figure provenance
strip**, attached to the thing it describes rather than to the window.

**The concentration and exposure app owns rank order as navigation** — buckets ranked by limit utilisation with
rank numerals and utilisation bars, breaches pinned to the top, the ordering *being* the product. **This app
never ranks or scores the contents of the pack.** Tray order is the author's argument, dragged by hand; nothing
is auto-sorted, nothing is pinned by rule, and no item carries a score.

**The asset-scoring app owns the return-period ladder** — a stepper sized as a primary control that re-scores an
entire portfolio as severity changes, with a band-change counter naming the assets whose classification moved.
**This app ships no return-period control of any kind.** A return period, like a scenario, is a **property
printed on a figure's provenance strip**, never a control this app operates. If a pack must argue from two
return periods, it holds two figures.

**The scenario-comparison app owns the swipe divider** — two synced panes under two pathways, one legend and one
class-break set, with a divergence readout naming the first horizon at which they stop agreeing. **This app has
no comparison divider and no A|B pane pair.** If a pack must argue from two pathways, it holds **two figures in
the tray**, each with its own provenance strip, and the author writes the claim that spans them.

**The single-property app owns the per-peril insets grid** — a locator map beside synced small panes, one per
peril, sharing a single draggable pin and one address, each pane reporting its own class, its own distance to
the nearest differing boundary, and its own vintage. **This app has no address search, no per-peril grid and no
per-address verdict.** It works at the level of the argument, not the parcel.

**The financial-inclusion app owns the contested definition** — a stat strip whose chips switch the standard in
force (assessment area · income threshold · distance standard) and which shows two readings side by side, naming
the definition that produced each number. **This app offers no alternative definitions and no switchable
standards.** A figure states the definition it was computed under, on its provenance strip, and that is the end
of it.

**The branch and ATM operations app owns the operations command board** — a wall-capable KPI strip in big
numerals, an SLA countdown clock, and a dispatch window keyed to an outage and refreshed against the hour.
**Nothing in this app is operational and nothing here runs against a clock.** A board pack is composed over days
and read once: no countdown, no refresh badge, no "live" chrome.

**The fraud and AML app owns the table-protagonist case queue** — a queue with status and type quick filters, a
rate card stated against a denominator, and a sketch gesture that scopes the queue to an investigation
footprint. **The tray here is an authoring surface, not a work queue:** it has no status, no disposition, no
assignment, no triage order and no saved views.

**The cash and service-cost app owns the dominant time bar** — a bottom transport stepping a replenishment
calendar, with a linked series chart and a cost card comparing proposed against committed. **This app has no
time player as its spine.** Time appears here only as a **vintage on a provenance strip** and as the reporting
period named in the header.

**And from outside this category, the site-selection app owns the ranked decision slate** — a scored slate that
ranks candidates and issues a recommendation, alongside a weight-sensitivity device showing which candidate
flips when the weights move. **This app never scores the pack, never ranks its contents and never issues a
verdict.** It makes a gap visible and hands the judgement back to the author — which is also why its headline
number is deliberately a **count**, not a **score**.

**One boundary that belongs to no sibling, added from this pass's market reading.** A market is forming around
language-model scoring of finished sustainability text for greenwashing. **This app must not grow a prose
critic, a language score, or any inferred judgement about a claim's honesty.** Its count is structural — a claim
record holds a reference to a figure descriptor, or it holds none — and that is the whole of it. The moment the
app opines on wording, it inherits an argument it cannot win, since the research field itself reports it has no
ground truth to be measured against.

## 2. UI design spec

**Template:** `select-export` — silhouette **"the tray"**.

### 2.1 The silhouette, written out (nothing to look up)

`select-export` is the shape in which **the output document is the product**. Its rule is that the app's
whole navigation exists to *fill a container*, and the container is on screen the entire time, counting
itself. Written out as its own contract, so this recipe stands alone:

1. **One evidence surface at a time, as hero.** Whatever the current section needs — a map, a chart, a
   ledger. It occupies the main stage and is the only thing competing for attention.
2. **An accumulating tray beside it, ~360 px, that survives navigation between surfaces.** This is the
   defining member. A tray that empties when you change surface is not a tray, and the app is not this
   template.
3. **An add gesture on the surface** that puts the current figure — *not a picture of it* — into the tray.
4. **A per-item authoring affordance in the tray**: the claim the figure supports, written by hand.
5. **Hand ordering.** The tray is dragged into the author's order. Nothing is auto-sorted, nothing scored.
6. **A derived counter at the foot of the tray**, recomputed from tray state on every change.
7. **A compose action** that turns the tray into the document, and a preview of that document before it
   leaves.

**The signature loop:** *work a surface → add the figure → write the claim it supports → reorder → compose.*

### 2.2 Layout skeleton — ASCII

```
+- HEADER --------------------------------------------------------------------------------------+
|  Resilience pack v   ·   Reporting period v   ·   [ Preview pack ]   [ Compose PDF ]           |
+------------------------------------------------------+----------------------------------------+
|  EVIDENCE SURFACES  (views · tabs)                    |  THE PACK TRAY        (panel, 360px)   |
|  +- Exposure | Concentration | Scenario | Ledger -+   |  +----------------------------------+  |
|  |                                                |   |  | (::) 1  [F] Expected annual loss |  |
|  |            HERO — map / chart / table          |   |  |          by tract · CA           |  |
|  |            (whichever this surface is)         |   |  |          claim: "Physical risk   |  |
|  |                                                |   |  |          is concentrated in ..." |  |
|  |                                                |   |  |          FEMA NRI · 2025-12-18   |  |
|  +------------------------------------------------+   |  +----------------------------------+  |
|  +- PROVENANCE STRIP -----------------------------+   |  | (::) 2  [F] Wildfire class, LRA  |  |
|  | source · vintage · scenario · method · extent  |   |  |          /!\ NO CLAIM WRITTEN    |  |
|  +------------------------------------------------+   |  |          CAL FIRE · 2025-03-24   |  |
|  +------------------------------------------------+   |  +----------------------------------+  |
|  |        [ + Add this figure to the pack ]       |   |  | (::) 3  [T] Annualized quake     |  |
|  +------------------------------------------------+   |  |          loss, by county         |  |
|                                                       |  |          claim: "Loss is ..."    |  |
|                                                       |  |          (/) NO RETRIEVABLE      |  |
|                                                       |  |              VINTAGE             |  |
|                                                       |  +----------------------------------+  |
|                                                       |  | (::) 4  [ ] NGFS pathway         |  |
|                                                       |  |          EMPTY — source          |  |
|                                                       |  |          unobtainable            |  |
|                                                       |  |          /!\ CLAIM CANNOT BE     |  |
|                                                       |  |              EVIDENCED           |  |
|                                                       |  +----------------------------------+  |
|                                                       |  |  4 figures · 2 claims            |  |
|                                                       |  |  ===  2 UNSUPPORTED  ===         |  |
|                                                       |  |  1 undated                       |  |
|                                                       |  |  drag (::) to order the argument |  |
|                                                       |  +----------------------------------+  |
+------------------------------------------------------+----------------------------------------+
|  NOTICE (persistent, on screen AND on every page of the PDF):                                  |
|  "Assembled draft — not reviewed, not approved, not filed.  Narrative text is generated         |
|   sample content (seed 20260818). Figures are published outputs and are not generated."        |
+------------------------------------------------------------------------------------------------+

        +- PREVIEW  (window node, modal, opens on [ Preview pack ]) -----------+
        |  the composed pack, page by page, each figure under its claim and    |
        |  above its provenance strip, with the draft notice on every page     |
        +----------------------------------------------------------------------+
```

**One page, `type:"fixed"`.** This is structural, not stylistic: the tray lives *outside* the `views` node,
so switching evidence surface swaps only the hero and never unmounts the tray. A multi-page realisation
would remount it on every navigation, and requirement 2 of the silhouette would be false.

### 2.3 `AppLayout` sketch

```jsonc
{
  "version": "1",
  "theme": { /* the ThemeSpec in §2.4 */ },
  "splash": {
    "title": "Assembling a resilience pack",
    "body": "Work an evidence surface, add the figure, then write the claim it supports. The tray counts the claims that have no figure behind them.",
    "dismissible": true, "once": true
  },
  "pages": [{
    "id": "pack", "title": "Resilience pack", "type": "fixed",

    "header": { "kind": "row", "gap": 12, "children": [
      { "kind": "widget", "widget": { "id": "sel-pack",    "type": "menu",   "props": { "items": [ { "label": "FY2026 board pack" }, { "label": "FY2025 board pack" } ] } } },
      { "kind": "widget", "widget": { "id": "sel-period",  "type": "menu",   "props": { "items": [ { "label": "Year ended 31 Dec 2026" } ] } } },
      { "kind": "widget", "widget": { "id": "btn-preview", "type": "button", "props": { "label": "Preview pack", "variant": "ghost"   } } },
      { "kind": "widget", "widget": { "id": "btn-compose", "type": "button", "props": { "label": "Compose PDF",  "variant": "primary" } } }
    ]},

    "root": { "kind": "row", "gap": 0, "children": [

      { "kind": "column", "gap": 8, "children": [
        { "kind": "views", "id": "views-evidence", "nav": "tabs", "views": [

          { "id": "v-exposure", "title": "Exposure",
            "mapState": { "viewpoint": { "center": [-119.4, 37.2], "zoom": 5.4 }, "activeLayers": ["nri-tracts"] },
            "content": { "kind": "column", "gap": 8, "children": [
              { "kind": "widget", "widget": { "id": "map-evidence", "type": "map",
                  "props": { "config": "layers.json",
                             "mapControls": { "scale": true } } } },
              { "kind": "widget", "widget": { "id": "flt-exposure", "type": "filter",
                  "props": { "layerId": "nri-tracts",
                             "fields": [ { "name": "COUNTY", "label": "County" },
                                         { "name": "EAL_VALT", "label": "Expected annual loss (USD/yr)", "type": "number" } ] } } },
              { "kind": "widget", "widget": { "id": "prov-exposure", "type": "text",
                  "props": { "as": "p", "content": "FEMA National Risk Index, census tracts · RELEASE: current (National_Risk_Index_Census_Tracts), AGOL item modified 2025-12-18 — one of four live releases · population 2020 Census · annualized expected loss in USD, not a return period · extent: statewide California · 9,106 tracts" } } },
              { "kind": "widget", "widget": { "id": "btn-add-exposure", "type": "button",
                  "props": { "label": "+ Add this figure to the pack", "variant": "primary" } } }
            ]}},

          { "id": "v-concentration", "title": "Concentration",
            "mapState": { "viewpoint": { "center": [-119.4, 37.2], "zoom": 5.4 }, "activeLayers": ["cgs-ael-county"] },
            "content": { "kind": "column", "gap": 8, "children": [
              { "kind": "widget", "widget": { "id": "chart-ael", "type": "chart",
                  "props": { "charts": [ { "id": "ael-by-county",
                                           "title": "Annualized earthquake loss by county (USD/yr)",
                                           "kind": "bar",
                                           "source": { "layer_id": "cgs-ael-county", "field": "CountyName", "value_field": "AEL", "stat": "sum" } } ] } } },
              { "kind": "widget", "widget": { "id": "tbl-ael", "type": "table",
                  "props": { "oidField": "OBJECTID", "columns": ["CountyName", "AEL"],
                             "fieldAliases": { "AEL": "Annualized loss (USD/yr)" } },
                  "dataSource": { "layerId": "cgs-ael-county", "where": "StateName='California'" } } },
              { "kind": "widget", "widget": { "id": "prov-concentration", "type": "text",
                  "props": { "as": "p", "content": "California Geological Survey, Map Sheet 48 — Annualized Earthquake Loss by County · NO RETRIEVABLE VINTAGE: the service publishes an empty copyrightText and carries no date field · 58 counties · method: annualized loss in USD/yr, not a return period" } } },
              { "kind": "widget", "widget": { "id": "btn-add-concentration", "type": "button",
                  "props": { "label": "+ Add this figure to the pack", "variant": "primary" } } }
            ]}},

          { "id": "v-scenario", "title": "Scenario",
            "content": { "kind": "column", "gap": 8, "children": [
              { "kind": "widget", "widget": { "id": "txt-scenario-empty", "type": "text",
                  "props": { "as": "p", "content": "NGFS long-term pathways — LANE EMPTY. No figure can be produced here. The NGFS-IIASA Scenario Explorer serves no anonymous API (§4 T18), and the NGFS Scenarios Portal records that the paper underpinning the Phase V physical-risk estimates has been retracted, with the next long-term release stated as end of 2026 (§4 T18). Cited, not drawn. A claim written against this lane is unsupported and cannot be made supported." } } },
              { "kind": "widget", "widget": { "id": "ph-scenario", "type": "placeholder",
                  "props": { "label": "NGFS pathway figure — no obtainable source", "minHeight": 220 } } },
              { "kind": "widget", "widget": { "id": "chart-loca", "type": "chart",
                  "props": { "charts": [ { "id": "loca-2050",
                                           "title": "Annual maximum temperature, 32-model ensemble mean, RCP 8.5, 2050 (K)",
                                           "kind": "histogram",
                                           "source": { "layer_id": "loca-cells-2050", "field": "tasmax_k" } } ] } } },
              { "kind": "widget", "widget": { "id": "prov-scenario", "type": "text",
                  "props": { "as": "p", "content": "Cal-Adapt classic LOCA rasters · CMIP5 / LOCA / RCP 8.5 — NOT a CMIP6 SSP and NOT an NGFS pathway · production vintage 2016-04-02, read from the raster filename, the only place it appears · 0.0625 degrees, about 6 km · units K · ensemble mean of 32 models" } } },
              { "kind": "widget", "widget": { "id": "btn-add-scenario", "type": "button",
                  "props": { "label": "+ Add this figure to the pack", "variant": "primary" } } }
            ]}},

          { "id": "v-ledger", "title": "Ledger",
            "content": { "kind": "column", "gap": 8, "children": [
              { "kind": "widget", "widget": { "id": "kpi-eal-total", "type": "kpi",
                  "props": { "label": "Expected annual loss, all perils (FEMA NRI)", "unit": "USD/yr",
                             "stat": { "field": "EAL_VALT", "op": "sum" } },
                  "dataSource": { "layerId": "nri-tracts" } } },
              { "kind": "widget", "widget": { "id": "kpi-eal-quake", "type": "kpi",
                  "props": { "label": "Earthquake expected annual loss (FEMA NRI)", "unit": "USD/yr", "status": "warn",
                             "stat": { "field": "ERQK_EALT", "op": "sum" } },
                  "dataSource": { "layerId": "nri-tracts" } } },
              { "kind": "widget", "widget": { "id": "kpi-ael-quake", "type": "kpi",
                  "props": { "label": "Annualized earthquake loss (CGS Map Sheet 48)", "unit": "USD/yr", "status": "warn",
                             "stat": { "field": "AEL", "op": "sum" } },
                  "dataSource": { "layerId": "cgs-ael-county", "where": "StateName='California'" } } },
              { "kind": "widget", "widget": { "id": "txt-two-authorities", "type": "text",
                  "props": { "as": "p", "content": "Two published authorities, same peril, same state: 14.85 bn USD/yr (FEMA NRI) against 9.61 bn USD/yr (California Geological Survey) — 54.5 percent apart. A claim about annual earthquake loss must name which figure it rests on. Neither is corrected against the other, and they are never added together." } } },
              { "kind": "widget", "widget": { "id": "btn-add-ledger", "type": "button",
                  "props": { "label": "+ Add this figure to the pack", "variant": "primary" } } }
            ]}}
        ]}
      ]},

      { "kind": "panel", "id": "tray-dock", "dock": "right", "title": "The pack",
        "width": 360, "minWidth": 300, "maxWidth": 560, "resizable": true, "collapsible": false,
        "children": [
          { "kind": "widget", "widget": { "id": "pack-tray", "type": "pack-tray",
              "props": { "title": "The pack",
                         "emptyText": "No figures yet. Work a surface and add one.",
                         "reorder": "drag", "claimField": "claim", "seed": 20260818 } } },
          { "kind": "widget", "widget": { "id": "kpi-figures", "type": "kpi",
              "props": { "label": "figures",     "stat": { "field": "one",         "op": "sum" } },
              "dataSource": { "fromWidget": "pack-tray" } } },
          { "kind": "widget", "widget": { "id": "kpi-claims", "type": "kpi",
              "props": { "label": "claims",      "stat": { "field": "has_claim",   "op": "sum" } },
              "dataSource": { "fromWidget": "pack-tray" } } },
          { "kind": "widget", "widget": { "id": "kpi-unsupported", "type": "kpi",
              "props": { "label": "UNSUPPORTED", "status": "warn",
                         "stat": { "field": "unsupported", "op": "sum" } },
              "dataSource": { "fromWidget": "pack-tray" } } },
          { "kind": "widget", "widget": { "id": "kpi-undated", "type": "kpi",
              "props": { "label": "undated evidence", "stat": { "field": "undated", "op": "sum" } },
              "dataSource": { "fromWidget": "pack-tray" } } }
        ]},

      { "kind": "window", "id": "win-preview", "title": "Pack preview — assembled draft",
        "modal": true, "open": false,
        "children": [
          { "kind": "widget", "widget": { "id": "preview-body", "type": "text", "props": { "as": "div", "content": "" } } }
        ]}
    ]},

    "footer": { "kind": "row", "children": [
      { "kind": "widget", "widget": { "id": "notice-draft", "type": "text",
          "props": { "as": "p", "content": "Assembled draft — not reviewed, not approved, not filed. Narrative text is generated sample content (seed 20260818). Figures are published outputs and are not generated." } } }
    ]}
  }],

  "connections": [ /* the table in §2.6 */ ]
}
```

> **Why the counters work with shipped config and no custom code.** `kpi.stat` takes `{field, op}` against a
> bound `dataSource`, and `dataSource.fromWidget` binds to a widget's published output records. Each tray
> record therefore carries four small numeric fields the tray computes as it goes — `one` (always 1),
> `has_claim`, `unsupported`, `undated` — and `sum` over them *is* the headline. The number is **derived from
> tray state**, never asserted, which is the property §1 says makes it new.

### 2.4 `ThemeSpec` — and its measured contrast

**Visual character in two sentences.** A board pack is a *document*, so the app reads like one being
assembled: warm paper ground, a single restrained navy accent, tabular numerals, and generous rule-lines
rather than cards-on-cards. The tray is the only place colour raises its voice — and only to mark a state
the author has to decide about.

```jsonc
"theme": {
  "mode": "light",
  "colors": {
    "primary":   "#1F4E79",   // navy — the document accent; the only saturated colour in the chrome
    "secondary": "#5B4A82",   // muted violet — scenario/modelled provenance
    "success":   "#1E6B45",   // a claim that has a figure
    "info":      "#1F5F73",   // an empty lane, cited not drawn
    "warning":   "#8A5000",   // UNSUPPORTED — the alarm
    "danger":    "#A32020",   // a figure whose provenance disqualifies the claim
    "light":     "#FBFAF7",   // paper
    "dark":      "#16181D"
  },
  "fonts": { "scale": "default", "family": "Charter, Georgia, 'Iowan Old Style', serif",
             "mono": "'IBM Plex Mono', ui-monospace, monospace" },
  "variables": {
    "--strata-space-3": "12px", "--strata-radius-md": "3px",
    "--strata-elevation-1": "0 1px 2px rgba(20,22,26,.10)",
    "--strata-motion-base": "140ms"
  },
  "basemap": { "follow": true, "light": "osm", "dark": "osm-dark" }
}
```

**Measured contrast.** Computed with the WCAG 2.x relative-luminance formula against the app ground and
against panel white, in **both** modes. Light ground `#FBFAF7`, light panel `#FFFFFF`; dark ground
`#14161A`, dark panel `#1C1F25`.

| Role | Light hex | on ground | on panel | Dark hex | on ground | on panel |
|---|---|---|---|---|---|---|
| body text | `#16181D` | **17.01:1** | **17.76:1** | `#E8E9EC` | **14.92:1** | **13.60:1** |
| muted | `#575D68` | **6.34:1** | **6.62:1** | `#A2AAB8` | **7.74:1** | **7.06:1** |
| primary | `#1F4E79` | **8.30:1** | **8.66:1** | `#7FB4E3` | **8.23:1** | **7.50:1** |
| secondary | `#5B4A82` | **7.32:1** | **7.65:1** | `#B7A5E0` | **8.17:1** | **7.45:1** |
| success | `#1E6B45` | **6.20:1** | **6.47:1** | `#5FCE9B` | **9.30:1** | **8.48:1** |
| info | `#1F5F73` | **6.84:1** | **7.14:1** | `#6FC6DE` | **9.32:1** | **8.50:1** |
| warning | `#8A5000` | **6.23:1** | **6.51:1** | `#F0B24A` | **9.64:1** | **8.78:1** |
| danger | `#A32020` | **7.22:1** | **7.54:1** | `#F08C84` | **7.58:1** | **6.91:1** |

**Every informational state clears 4.5:1 in both modes, on both surfaces** — lowest measured value 6.20:1.
The dark palette is not decoration: an author works a pack late, and `mode:"auto"` follows the OS, so the
dark roles have to hold the same states legibly. The basemap follows the theme via the shipped pairing, and
the `theme-switch`'s `initial` is set to `"light"` so the two agree on first paint.

**Greyscale, because the pack is printed.** Colour never carries a tray state alone. Each state also carries
a **glyph and a word**: supported (no mark), `⚠ UNSUPPORTED`, `⊘ NO RETRIEVABLE VINTAGE`, `▢ EMPTY LANE`.
Photocopy the pack and the count still reads.

### 2.5 The number that is new

> ### `5 figures · 3 claims · 2 unsupported`
> …counted **live, while the pack is being assembled**, and printed on the assembled draft itself.

*(That is the shipped template's actual first-build state, measured in §4.8. The skeleton in §2.2 draws four
items because four fit on the page — the count is whatever the tray holds.)*

Plus the subordinate readout that falls out of the same state: **`1 figure whose source carries no
retrievable vintage`** — a property of an item, flagged per tray item, never a checklist of requirements.

**And it is not decorative here.** §4 produces both states from real published services on the first build:
the CGS Map Sheet 48 service returns an **empty `copyrightText` and carries no date field**, so any figure
taken from it is *undated evidence*; and the NGFS pathway lane has **no obtainable source at all**, so a
claim written against it is unsupported and can never become supported. The demonstration is not staged.

**What the number is not.** Not a compliance score, not an assurance opinion, **not a greenwashing score**,
not a grade. Two unsupported claims may be entirely correct editorial choices. The app makes the gap
visible; the judgement stays with the author.

**And it is deliberately structural rather than textual.** A market is forming around language-model scoring
of finished sustainability prose for greenwashing, and the research field behind it reports it has no corpus
of verified cases to be measured against. This count needs none: a claim record either holds a reference to
a figure descriptor or it does not. It never reads the wording, so it cannot be wrong about the wording —
and it is computed **while the claim is being written**, not after the document is published. Those are the
two axes on which it differs from everything else that counts anything in this space, and §2.8 makes the
matching refusal binding on the build.

### 2.6 Connections (the floor is 3; this ships 12)

| # | from | trigger | to | action | options | User-visible behavior |
|---|---|---|---|---|---|---|
| 1 | `pack-tray` | `recordsChange` | `kpi-figures` | `showStatistics` | — | Add or remove a figure and the figure count moves in the same frame. |
| 2 | `pack-tray` | `recordsChange` | `kpi-claims` | `showStatistics` | — | Type a claim into a tray item and the claim count rises. |
| 3 | `pack-tray` | `recordsChange` | `kpi-unsupported` | `showStatistics` | — | **The alarm.** Write the claim and UNSUPPORTED falls by one; add a figure with no claim and it rises. |
| 4 | `pack-tray` | `recordsChange` | `kpi-undated` | `showStatistics` | — | The undated-evidence readout tracks the tray, item by item. |
| 5 | `pack-tray` | `recordsChange` | — | `setUrlParam` | `{"param":"pack"}` | The pack is a link. Reload and the same tray comes back — figures re-render, they are not restored from a cache. |
| 6 | `pack-tray` | `rowSelect` | `map-evidence` | `filter` | `{"layerId":"nri-tracts"}` | Click a tray item and the map returns to exactly the filter that produced the figure — the descriptor's `where`, not a remembered picture. |
| 7 | `pack-tray` | `rowSelect` | `views-evidence` | `navigate` | `{"viewId":"v-exposure"}` | Click a tray item and the app jumps back to the surface it came from. **Degrades today** — see §7 G2 and the paired connection 8. |
| 8 | `pack-tray` | `rowSelect` | — | `message` | `{"text":"Figure taken on the Exposure surface","level":"info"}` | The named stopgap for 7: the click is never dead — it says where to go while `viewId` navigation lands. |
| 9 | `flt-exposure` | `filterChange` | `map-evidence` | `filter` | — | Filter the exposure surface and the map re-queries server-side (`setDefinition`), no remount. |
| 10 | `flt-exposure` | `filterChange` | — | `setUrlParam` | `{"param":"where"}` | **Every figure is reproducible from a link** — the reviewer's question *"where did this number come from"* is answered by a URL. |
| 11 | `map-evidence` | `extentChange` | `kpi-eal-total` | `showStatistics` | — | The ledger totals restate for the visible extent, so a figure always knows the extent it was taken at. |
| 12 | `btn-preview` | `buttonClick` | `win-preview` | `showHide` | `{"hidden":false}` | Opens the composed pack in the preview window before anything is exported. |

*Wiring note.* The **add** gesture is deliberately not a `connections` row. `updateRecord` is the shipped
write-back action, but `<StrataApp>` does not yet supply its host callback, so wiring the add through it
would look declarative and do nothing. Instead the `+ Add this figure to the pack` `button` calls the tray
store through its `onClick` (the house React pattern — §5 targets the `<StrataApp>` path, where the
`AppLayout` is authored in TSX), and the tray then publishes `recordsChange` on the bus. **Everything
downstream of the add is declarative**, which is where it matters.

### 2.7 Capability sweep — every major capability, used or refused with a reason

| Capability | Where this design uses it — or why not |
|---|---|
| **`map` widget + `layers.json`** | The hero of the Exposure surface; NRI tracts, CGS county AEL, CAL FIRE FHSZ as operational layers. |
| **`chart`** | The Concentration bar (AEL by county) and the Scenario histogram. Both are `SavedChart` **descriptors** — `{layer_id, field, value_field, stat}` — which is precisely the "expression, not snapshot" object the tray needs. |
| **`table`** | The county ledger. Its `rowSelect` adopt/release is the natural read of a ledger row. |
| **`kpi` (+`stat`)** | Four tray counters and three ledger totals. **The most load-bearing widget in the app** — `stat` + `fromWidget` is how the headline number derives itself. |
| **`filter`** | The exposure surface's own filter; its `where` is what a tray item stores and restores. |
| **`text`** | The provenance strips and the persistent draft notice. |
| **`button` / `menu`** | Add, preview, compose; pack and period selectors. |
| **`placeholder`** | The NGFS scenario figure — an empty lane, labelled, with its citation beside it. Exactly the sanctioned use. |
| **`panel` node** | The tray dock. Resizable (grip + arrow keys), `collapsible:false` — collapsing the tray would hide the count, which is the product. |
| **`views` node (+`mapState`)** | The four evidence surfaces. `mapState` restores each surface's viewpoint and active layers; it is also how per-surface extent is honoured (§7 G3). |
| **`window` node** | The pack preview, modal, opened by connection 12. |
| **`splash`** | Three lines telling a first-time author what the tray is for. |
| **`header` / `footer` (app-shell)** | Header carries the compose actions; footer carries the draft notice so it cannot scroll away. |
| **Structured `ThemeSpec` (roles, type scale, motion, states)** | §2.4, both modes measured. |
| **Theme-follows-basemap** | On, paired `osm` / `osm-dark` — the one keyless catalog's default theme pair (the same OpenStreetMap tiles, the dark one inverted), keyless, which the on-prem boundary requires. Retired ids (`carto-positron`, `carto-dark-gl`) resolve through the catalog's aliases; OpenFreeMap is no longer offered. The choropleth is opaque enough (fill 0.75) to read on the OSM ground, so the faint-shading pair (`vt-gray` / `vt-gray-dark`) is not used. |
| **DataSource linking (`layerId` / `fromWidget`)** | Two ledger KPIs share `nri-tracts` and link with no connections; all four tray counters bind `fromWidget:"pack-tray"`. |
| **Output data sources (`OutputRegistry`)** | The tray *is* an output publisher. Without this the counters would have to be hand-wired. |
| **`materializeChart` / `materializeTable`** | The mechanism behind "store descriptors, not pictures": a tray item re-runs against the live service on open and on compose. |
| **`@strata/export` — composed print** | `exportImage` + `legendHtml` + `scalebarSvg` + `northArrowSvg` + `printLayoutCss` compose the pack document (§5). |
| **Atlas / map-series** | **Used, in shape.** `composeAtlasHtml`'s page-per-item structure is the pack's structure; the pack composer extends it with a claim and a provenance strip per page (§7 G1). |
| **`share` widget** | **Not used.** A board pack is internal, and a share panel that mints a link invites exactly the confusion between an internal pack and a public SB 261 report that §1 forbids. Reproducibility is served by `setUrlParam` instead (connections 5, 10). |
| **`legend` (interactive)** | On, as a map control. Its `categorySelect` filtering is a legitimate way to reach a figure. |
| **`layer-panel` / `basemap` widgets** | Reached through the map's standard chrome cluster (zoom in · zoom out · home · layers · basemap · legend · full screen; `mapControls`, no tools) rather than as separate docked panels — a second dock beside the tray would compete with it, and the tray must be the only panel. The Layers / Basemap drawer is resizable (an edge grip, drag or arrow keys, 260–520 px; the dragged width is session state). `Esc` closes a popup first (a map popup, or the pack preview window), then the open drawer, then the app's own steps (legend isolate, hidden classes, selection). |
| **`carto` panel** | **Deliberately not used.** Cross-filtering charts are another app's device (§2.8) and would turn an evidence surface into an analytics rail. |
| **`swipe` widget** | **Deliberately not used.** A comparison divider belongs to the scenario-comparison product (§2.8). Two pathways here means **two figures in the tray**, each with its own strip. |
| **`bookmarks`** | **Not used.** A bookmark saves a viewpoint; a tray item saves a viewpoint *plus* a filter, a source, a vintage and a claim. Bookmarks would be a weaker parallel tray. |
| **`query` widget** | **Not used.** `filter` already produces the `where` a descriptor needs; a second where-builder is duplicate surface. |
| **`date-filter` / time slider plugin** | **Not used.** Time here is a **vintage on a provenance strip** and the reporting period in the header — never a player. A time transport is another app's spine (§2.8). |
| **`feature-info`** | **Not used.** The unit of work is a figure, not a feature; a pinned feature card would invite per-parcel reading the app does not support. |
| **`data-actions`** | **Not used.** Its quick actions act on a *selection*; this app acts on a *figure*, and the add button is the only action that matters. |
| **`analysis` / processing (buffer, hexbin, hotspot, overlay)** | **Not used.** This app derives no new geometry. Every figure is a published output re-rendered; deriving one here would make the app the source of a number it then asks itself to evidence. |
| **`weighted-overlay`** | **Not used.** Weighting is scoring, and this app never scores the pack (§2.8). |
| **Search plugin (Nominatim)** | **Not used, and it is a hard refusal.** An external geocoding call from inside a bank's network fails the on-prem boundary in §0, and address-level lookup is another app's product (§2.8). |
| **Routing plugin / isochrones** | **Not used.** No self-hosted routing engine is named, so no drive-time claim exists anywhere in this app. Any ring carried into a figure would be a labelled straight-line buffer. |
| **`status-bar` plugin** | **Not used.** Coordinates and scale belong to a map tool, not to a document; and the boundary in §0 forbids putting the synthetic-data label in a status line, which is where a status bar tempts you to put it. |
| **Arcade** | **Not used.** Popup expressions would compute a value inside the popup — a number with no descriptor, which is the one thing the tray cannot hold. |
| **`edit` / `applyEdits` write-back** | **Not used.** No writable authenticated ESRI backend is named; the app is read-only by §0. |
| **`timer → refresh`** | **Declared, not shipped in v1.** Sources are re-read on compose and on cold start, which is the honest freshness model for a document composed over days. If a customer wants a live refresh it is a `timer` connection, not a streaming claim. |
| **Multi-page** | **Deliberately not used.** One page is structural: see §2.2. |
| **`scroll` page type** | **Not used.** A scrolling narrative with a pinned stage is the regulator-facing product's silhouette (§2.8); adopting it here would collapse the two. |
| **`accordion` / `splitter` nodes** | Not used — `row` + `panel` + `views` express the silhouette exactly, and a splitter between hero and tray would let an author drag the tray to zero width, hiding the count. |
| **Animation (`animate`, `stagger`, `autoPlay`)** | Only `fade` on the `views` swap. A board-pack tool that animates is a board-pack tool nobody trusts. |
| **Any LLM, classifier or text-scoring layer** | **Deliberately not used, and it is a product refusal, not a capacity one.** The count is structural — a claim record holds a reference to a figure descriptor or it holds none. No model reads the prose, scores its honesty, or infers intent. See §2.8. |
| **Arcade-style computed values in the tray** | **Not used.** Any number the app computes itself would be a number with no descriptor and no publisher, which is the one thing the tray cannot hold. Every figure is a published output re-rendered. |
| **`i18n` / bilingual** | **Deliberately not used: English-only product decision.** One language ships. No `lang-switch`, no Arabic locale, no RTL mirroring, no bilingual aliases or captions. LTR throughout. |

### 2.8 The devices this app must not grow

*Stated as standalone prose, describing each neighbouring product by what it does. No sibling is named.*

- **The completeness rack belongs to the regulator-facing disclosure product**, which serves a bank's head of
  ESG and disclosure and is built for a regulator rather than a board. Its organising device is a fixed spine
  of a framework's line items with a sticky counter reading *"14 of 21 evidenced · 3 missing · 4 not
  coverable"*, where a **requirement** with no evidence is the alarm. **This app contains no completeness
  rack, no requirement counter and no externally-dictated spine.** Its spine is assembled by the author — the
  argument being made — and its counter counts **claims**, never requirements. This is a build-blocking
  condition, not a preference: it is the boundary on which the two products were separated, on four
  independent grounds (different buyers at different kinds of organisation; *requirement unevidenced* versus
  *claim unsupported*; a fixed external spine versus an assembled one; a filing versus a board pack). If this
  app grows a rack, the two have collapsed into one product.
- **The brushable chart rail with a stacked chip row belongs to the collateral and portfolio-exposure
  product**, whose whole navigation is cross-filtering. **This app's evidence surfaces are not a
  cross-filtering analytics rail.** A surface here exists to produce *one figure worth putting in the tray*
  and then to be left; the moment the author is brushing rather than choosing, this app has become that one.
  Its hazard-vintage notice bar is likewise its device — here vintage travels on the **per-figure provenance
  strip**, attached to the thing it describes.
- **Rank order as navigation belongs to the concentration and exposure product** — buckets ranked by limit
  utilisation, breaches pinned to the top, the ordering *being* the product. **This app never ranks or scores
  the contents of the pack.** Tray order is the author's argument, dragged by hand; nothing is auto-sorted and
  no item carries a score.
- **The return-period ladder belongs to the asset-scoring product** — a stepper as a primary control that
  re-scores a portfolio as severity changes. **This app ships no return-period control of any kind.** A return
  period or scenario is a property *printed on a provenance strip*, never a control this app operates.
- **The swipe divider belongs to the scenario-comparison product** — two synced panes under two pathways with
  a divergence readout. **This app has no comparison divider and no A|B pane pair.** A pack arguing from two
  pathways holds **two figures in the tray**, each with its own strip, and the author writes the claim that
  spans them.
- **The per-peril insets grid belongs to the single-property product** — a locator map beside synced small
  panes sharing one draggable pin and one address. **This app has no address search, no per-peril grid and no
  per-address verdict.** It works at the level of the argument, not the parcel.
- **The contested-definition stat strip belongs to the coverage-standard product** — the one that measures how
  many people fall outside a standard, and how much of that number is the standard's own definition. Its chips switch the
  standard in force and show two readings side by side. **This app offers no alternative definitions and no
  switchable standards.** A figure states the definition it was computed under, on its strip, and that is the
  end of it.
- **The operations command board belongs to the branch and ATM product** — a wall-capable KPI strip, an SLA
  countdown, a dispatch window refreshed against the hour. **Nothing here is operational and nothing runs
  against a clock.** A board pack is composed over days and read once.
- **The table-protagonist case queue belongs to the fraud and AML product.** **The tray is an authoring
  surface, not a work queue:** no status, no disposition, no assignment, no triage order.
- **The dominant bottom time bar belongs to the cash and service-cost product.** **This app has no time player
  as its spine.** Time appears only as a vintage on a strip and as the reporting period in the header.
- **And from outside this sector, the ranked decision slate belongs to the site-selection product** — a scored
  slate that ranks candidates and issues a recommendation. **This app never scores the pack, never ranks its
  contents and never issues a verdict**, which is also why its headline number is a **count**, not a score.

**One boundary that belongs to no sibling at all, and it is the newest one.** A market is forming around
**language-model scoring of finished sustainability text for greenwashing** — systems that read a published
report and score its prose for over-positivity, vagueness or selective omission. Separately, the claim-to-
evidence matrix now exists as a published academic object, applied post-hoc to already-written outputs.
**This app must not grow a prose critic, a language score, a tone check, or any inferred judgement about a
claim's honesty.** Three reasons, and each is sufficient on its own:

1. **It would be a different mechanism with a worse warrant.** This count is structural — a claim record
   holds a reference to a figure descriptor, or it holds none — so it needs no model, no classifier and no
   ground-truth corpus. The research field itself reports that no corpus of verified greenwashing cases
   exists. A structural count cannot be wrong about wording because it never reads the wording; a scorer
   inherits an argument it has no way to win.
2. **It would be timed wrong.** Every shipped and published approach in that space reads a **finished**
   document. This app answers the author **while the claim is being written**, when cutting a sentence still
   costs nothing. Adding a post-hoc scorer would put the app on both sides of its own timing argument.
3. **It would break the honest-scope promise in §1.** The app judges nothing about language and never infers
   intent. It reports one fact: this claim has a figure bound to it, or it has none.

**Adjacent to that, and equally binding: nothing in this app may present its output as an assurance
conclusion.** An external practitioner will ask *where did this number come from, and when* — the app answers
that with a provenance strip. It never answers *and is it right*, because that is the practitioner's
judgement, not a property of the tray.

### 2.9 New widget — `pack-tray` (freestyle charter §10.2 / §10.3)

The one capability the registry does not carry. `SavedItemsPanel` ships in the library and is the right
skeleton — a config-driven list of saved items with add/open/rename/remove, built for exactly the
"expression, not snapshot" model — but it is **not a registry key**, it is callback-driven with no bus, no
`dataSource`, no per-item claim field and no drag ordering. So it is proposed here as an app-local widget
inside the same contract as every other widget.

| | |
|---|---|
| **Registry key** | `pack-tray` |
| **Purpose** | Accumulate figure **descriptors** across evidence surfaces, hold the claim each one supports, order them by hand, and publish the tray as an output data source so the counters derive themselves. A descriptor **pins the release**, not just the service (§4 T22), and a descriptor that cannot name its release is refused entry the same way a snapshot is. |
| **Delivery path** | App-local. Ship the component with the app and register it via `mergeRegistry` / `<StrataApp registry={{ "pack-tray": PackTray }}>`. **No core change.** Promote into `@strata/core-map` only after it proves out. |
| **Props** | `title` · `emptyText?` · `reorder?: "drag"` · `claimField?` (default `"claim"`) · `seed` (the synthetic-narrative RNG seed, printed on screen) · plus the shared `PanelShell` chrome (`mode`, `defaultWidth`, `resizable`, `minWidth`, `maxWidth`). |
| **Record shape** (what it publishes) | `{ id, order, kind: "map"\|"chart"\|"table"\|"empty", title, claim, descriptor: { layerId?, where?, field?, valueField?, stat?, viewpoint?, viewId }, provenance: { source, release, vintage\|null, scenario\|null, method, extent, citedText?, citedUrl? }, one: 1, has_claim: 0\|1, unsupported: 0\|1, undated: 0\|1 }` |
| **Emitted triggers** | `recordsChange` (the whole tray, on every add/edit/reorder/remove) · `rowSelect` (`{layerId, oids: []}` plus the item's descriptor — an **empty `oids` is a release**, per the bus contract). |
| **Honored actions** | `filter` (restore an item's `where`) · `showHide` · `message`. It drives the map **through the store**, never by ad-hoc map calls. |
| **`dataSource` shape** | Consumes nothing; **publishes** an output consumed by `dataSource:{fromWidget:"pack-tray"}`. |
| **Visual contract** | `--strata-*` tokens only; states from the theme stylesheet; each state carries a glyph and a word as well as a colour (§2.4). |
| **Fallback, so the design ships either way** | A `list` widget rendering the tray records read-only (`items` + `renderItem`), with a `placeholder` labelled *"claim editor — pending `pack-tray`"* beneath it. The counters still work, because they bind to the same published records. The pack still composes; only hand-ordering and inline claim editing are lost, and both are recorded in §7. |

## 3. Data sources

**This app sources nothing of its own — and that is a design property, not a shortfall.** Its evidence
surfaces re-render **published** outputs and the published text of a standard. What is proprietary here is
only the prose: the claim written against each figure. Every service below is keyless, answers without
credentials, and has a bulk path that lets it live inside a customer's perimeter — or it is **disqualified
and its lane ships empty**, which happens once and on purpose.

**Market verified: US–California.** That is where the hazard, boundary and reporting-geography substrate is
public, probeable and citable, and where a live TCFD/IFRS S2 disclosure obligation attaches to companies of
exactly this buyer's profile. **It is not necessarily where the buyer is.** A California-verified §3/§4 has
verified one market; nothing here is evidence about GCC data availability, and the pack this app assembles
is jurisdiction-agnostic by design.

| # | Role | Authority | URL | Fields used | Vintage | The trap |
|---|---|---|---|---|---|---|
| L1 | **Exposure figure** + the ledger totals — annualized expected loss and building value per tract | FEMA, National Risk Index (FEMA's own AGOL account `FEMA_NationalRiskIndex`) | `https://services.arcgis.com/XG15cJAlne2vxtgt/arcgis/rest/services/National_Risk_Index_Census_Tracts/FeatureServer/0` — **this is one of four live releases; the recipe binds this one and prints it as *FEMA NRI, current release, AGOL item modified 2025-12-18*.** The dated siblings are `.../National_Risk_Index_Census_Tracts_(March_2023)/…`, `.../NRI_CensusTracts_Prod_v1181_view/…` (Nov 2021) and `.../NRI_CensusTracts_v117/…` (Oct 2020) | `TRACTFIPS` · `COUNTY` · `STATEABBRV` · `POPULATION` · `BUILDVALUE` · `EAL_VALT` · `ERQK_EALT` · `WFIR_EALT` · `IFLD_EALT` · `WFIR_RISKR` | AGOL item modified **2025-12-18**; `POPULATION` is the **2020 Census**. **The release must be pinned and printed** — see T22 | **T1** — the riverine-flood peril prefix is **`IFLD`**, not the documented `RFLD`; `RFLD_*` returns HTTP 400 *Invalid field*. **T2** — `returnDistinctValues` is silently capped at `maxRecordCount` (2,000), and a `resultRecordCount=20000` fetch truncates to 2,000 **with no `exceededTransferLimit`**. **T3** — `WFIR_RISKR='No Rating'` on 3,984 of 9,106 CA tracts (2.63 tn USD of building value) conflates *"the hazard cannot occur here"* with *"we have no data"*; California publishes **zero** `Not Applicable` rows for wildfire although the vocabulary exists in the same dataset. **T22 — FEMA serves FOUR live census-tract releases side by side** (undated title · March 2023 · November 2021 · October 2020, all modified 2025-12-16/18), whose CA `SUM(EAL_VALT)` totals are **30.45 bn · 16.34 bn · 7.02 bn USD/yr — 4.34× apart** on 8,036 vs 9,106 tracts. **The one an app binds to by default is the one whose title carries no date**, and no field in any of the four says which release it is. **Pin the release in the descriptor and print it on the strip.** **T23** — `RFLD_*` exists on the other three releases and on none of the current one: T1's 400 is a **version boundary**, not a doc error. **T24** — this layer reported `objectIdField: null` on 2026-08-18 and `"OBJECTID"` on 2026-08-30, and the October 2020 release uses **`FID` with no `OBJECTID` column at all**; read the OID from `returnIdsOnly`, per release |
| L2 | **Concentration figure** — annualized earthquake loss in USD/yr, per county | California Geological Survey, *Map Sheet 48* (2023) | `https://gis.conservation.ca.gov/server/rest/services/CGS/MS48_AEL_2023/FeatureServer/0` | `CountyName` · `StateName` · `AEL` · `OBJECTID` | **NONE RETRIEVABLE** — see the trap | **T4 — this is the app's own demonstration case.** The service publishes an **empty `copyrightText`** and carries **no date field of any kind**. A figure taken from it is *undated evidence*, and the tray must say so per item. **T5** — the service advertises `capabilities: Query,Create,Update,Delete,Uploads,Editing` on a public read endpoint; bind **read-only** and never let a write path near it. **T6** — its statewide total, **9,614,543,798 USD/yr**, contradicts FEMA NRI's earthquake EAL for the same state, **14,853,244,103 USD/yr**, by **54.5 %**. Two published authorities, one peril. Never reconciled, never summed, never averaged |
| L3 | **Wildfire-class figure** — Fire Hazard Severity Zone, Local Responsibility Area | CAL FIRE | `https://services1.arcgis.com/jUJYIo9tSA7EHvfZ/arcgis/rest/services/FHSALRA25_v1_All/FeatureServer/0` | `FHSZ` · `FHSZ_Description` · `SRA` | **map dated 2025-03-24**, stated in the layer's own `description` | **T7** — the service URL is misspelled **`FHSALRA25`** (FHS-**A**) while the layer inside is `FHSZLRA25` (FHS-**Z**); the intuitive URL, and the one the item *title* gives you, returns *Invalid URL*. **T8** — this layer has a fourth class the State-Responsibility-Area layer does not: **`NonWildland` (1,954 polygons)** — a mapped determination of *no wildland hazard*, which is **not** the same as *outside the layer*. **T9** — `sr` is **3310** (California Albers), the only layer here that is not 102100; request `outSR=4326`. **T10** — there is **no single current statewide FHSZ layer**: the picture is the union of two services with two vintages (2023-09-29 SRA + 2025-03-24 LRA) and two class schemes. **T11** — the **vintage choice alone reclassifies 6.08 % of California published building value** (494 tracts, 470.7 bn USD) between two live CAL FIRE surfaces, and the movement is not one-directional: 105.6 bn USD moves *out* of High/Very High on ground both surfaces classify |
| L4 | **Reporting-geography register** — the county/tract spine the pack states its figures on | US Census Bureau, TIGERweb | `https://tigerweb.geo.census.gov/arcgis/rest/services/TIGERweb/tigerWMS_ACS2022/MapServer/78` (counties) · `.../MapServer/6` (tracts) | `GEOID` · `BASENAME` · `STATE` · `COUNTY` | **"January 1, 2022 vintage"**, stated in the layer `description` | **T12** — four "California census tract" layers give four different counts (TIGERweb **9,129**, FEMA NRI **9,106**), and the difference is structural: NRI is a strict subset, missing 23 rows of which **22 are water tracts**. Joining *from* NRI is safe; joining *from* TIGERweb yields 23 rows with no risk record, which must render as *"no NRI record"* and never as zero risk. **Pick one register per pack and print which.** **T13** — the OPTIONS preflight returns 200 **with no `Access-Control-Allow-Origin` header**, so a preflighted request fails while a simple GET succeeds; keep requests header-free |
| L5 | **Scenario figure** — annual maximum temperature, 32-model ensemble mean, RCP 8.5, 2050 | Cal-Adapt classic API (California Energy Commission), LOCA downscaled CMIP5 | `https://api.cal-adapt.org/api/rstores/tasmax_year_ens32avg_rcp85_2050/` | raster `image` · `xpixsize` · `nodata` · `minval`/`maxval` · `units` | **2016-04-02** — and the **only** place it appears anywhere in the API is inside the raster filename, `...LOCA_2016-04-02.16th.CA_NV.tif` | **T14** — this is **CMIP5 / LOCA / RCP**, not a CMIP6 SSP and not an NGFS pathway. Across all 935 series the API serves `rcp45` 305, `rcp85` 359, `historical` 231 and **`ssp126`/`ssp245`/`ssp370`/`ssp585` = 0**. Any caption promising "SSP pathways" is a label the substrate cannot support; the honest strip says CMIP5/LOCA/RCP. **T15** — `rstores.event` reports **`2006-01-01` on every raster in the series**, including the 2050 one; the horizon lives only in the slug and the filename. Never bind a time axis to it. **T16** — `units` is **K**; an unconverted legend reads 279–308. **T17** — there is **no retrievable licence or terms page**: `cal-adapt.org/terms-of-use` is a **soft 404** — HTTP 200, redirected to `/404.html`, 16,563 bytes. Redistribution rights must be cleared before derived cells ship inside a customer deployment |
| L6 | **Scenario pathway lane — SHIPS EMPTY** | NGFS (Network for Greening the Financial System) long-term scenarios, Phase V | `https://www.ngfs.net/ngfs-scenarios-portal/data-resources/` (the notice) · `https://data.ene.iiasa.ac.at/ngfs` (the explorer) | **none — no field is bound** | Phase V released **Nov 2024**; the portal states the next long-term release is **end of 2026** | **T18 — the designated scenario source disqualifies itself twice.** (a) The explorer serves **no anonymous API**: `api/`, `api/applications`, `api/runs/` all return **404**, and the root returns the same **1,847-byte** JavaScript shell. It cannot be fetched by a build job or called from inside a bank's network. (b) The portal records that the paper underpinning the **Phase V physical-risk estimates has been retracted from the journal**, naming the affected outputs. **T19** — the notice is only reachable through a **301**: without `-L` the un-slashed URL returns HTTP 301 / 266 bytes, and a health check that accepts any 2xx/3xx files this source as healthy and never sees the retraction. **Consequence, and it is the product working:** the lane renders **empty with its citation**, the caption says so, and a claim written against it is unsupported and can never become supported |
| L7 | **The standard's own text** — the obligation the pack is written against | IFRS Foundation, **IFRS S2 *Climate-related Disclosures*** | `https://www.ifrs.org/issued-standards/ifrs-sustainability-standards-navigator/ifrs-s2-climate-related-disclosures/` (title, objective, effective date) **plus** `https://www.ifrs.org/supporting-implementation/supporting-materials-for-ifrs-sustainability-disclosure-standards/ifrs-s2/webcast-climate-resilience-scenario-analysis/` (**the page that actually carries the resilience/scenario-analysis requirement** — T25) | transcribed section headings and the resilience/scenario-analysis requirement | effective for annual periods beginning **on or after 1 January 2024** | **T20** — this is a **document, not a service**: it is transcribed, with its URL and read date, and **never synthesized**. It is also the one place the pack quotes an external authority verbatim, so the transcription is checked against the page on every build, not cached silently. **T25 — the standard's own page does NOT carry the requirement this pack is written against**: `resilience` and `scenario` appear **zero times** on the IFRS S2 landing page, which holds only the title, objective and effective date. The requirement lives on the ISSB's **supporting-materials webcast page**, one level away. Cite the page that carries the **sentence**, store the quoted string with the citation, and assert the string is present at the cited URL — a 200 on the right domain verifies nothing |
| L8 | **Claim text and narrative** — the proprietary lane | *The customer's own, in production. Synthetic in this template.* | — | `claim` · `author` · `written_at` · the descriptor it binds to | generated at build | **Seeded, `seed = 20260818`, recorded here so the numbers reproduce.** Derived from the **published figures** above, never from geometry, and never mixed into a measured number. Labelled on screen with the **persistent** footer notice — never in a status line. **Only the prose is synthetic.** Every figure in the pack is a real published output |

**What is *not* in this table, and why.** No loan book. The buyer is a chief risk officer at a listed
company, whose exposure inputs are a **corporate asset register**, not a mortgage portfolio — so an
inherited loan-portfolio data model would be the wrong shape here. In this template the register is not
modelled at all: the exposure figure is stated on the **published** tract-level building value FEMA already
publishes, which is measured, citable, and needs no synthetic positions to demonstrate the product.

**On-prem viability, per lane** — the §0 entry ticket, checked rather than assumed:

| Lane | Bulk path inside the perimeter | Verdict |
|---|---|---|
| L1 FEMA NRI | AGOL **`Extract`** (`createReplica`) — `capabilities: Query,Extract,ChangeTracking`. The official FEMA ZIP is behind a host block, so **this is the only path** | ✅ |
| L2 CGS AEL | 58 rows — page once | ✅ |
| L3 CAL FIRE FHSZ LRA | AGOL **`Extract`** | ✅ |
| L4 TIGERweb | `https://www2.census.gov/geo/tiger/TIGER2022/COUNTY/tl_2022_us_county.zip` (83 MB) and `.../TRACT/tl_2022_06_tract.zip` (32 MB), open and unauthenticated | ✅ |
| L5 Cal-Adapt LOCA | GeoTIFF per raster, ~83 KB each; the whole scenario substrate is a **build-time** pull | ✅ *(licence not retrievable — T17)* |
| L6 NGFS | **none** — no API, and the data set's own record restricts redistribution | ⛔ **disqualified; lane ships empty** |
| L7 IFRS S2 | a document, transcribed at build time | ✅ |

**Attribution carried into every export.** FEMA National Risk Index (public domain, FEMA) · California
Geological Survey Map Sheet 48 · CAL FIRE Fire Hazard Severity Zones · U.S. Census Bureau TIGER/Line ·
Cal-Adapt / California Energy Commission (LOCA, CMIP5) · IFRS Foundation, IFRS S2.

## 4. Verify

*First run **2026-08-18**; **every block below re-run on 2026-08-30** on Windows / Git-Bash, `curl` +
`python`. Every block is **literal terminal output**, not a summary. Traps are numbered **T1 … T25** and
referenced from §3, §5 and §6. Where the 2026-08-30 read differs from the 2026-08-18 read, **both are
printed** — a service whose metadata moves between two reads twelve days apart is itself the finding.*

**This app's §4 is a composition check, and that is a stronger test than a schema probe.** The tray stores
**descriptors, not pictures**, so the question is not *"does this service exist"* but *"does every figure in
the pack re-render from a cold start, and does every provenance strip resolve to a real source and a real
date?"* Each block below is therefore run in two halves: the **seven-step probe** that establishes the
binding, and the **cold re-render** — the exact query a tray item issues when the pack is opened or
composed, with the number it returns. A figure that will not re-render is not evidence.

**What the second pass changed, stated up front.** Every figure re-rendered to the cent, and the two
demonstration states (one undated source, one unobtainable lane) both held. But the re-run found **four new
traps**, and three of them are the same failure this product exists to catch, one level up — a citation that
resolves to a page, or a service, that does not carry the thing it was cited for:

- **T22** — FEMA publishes **four live NRI census-tract releases side by side**, all modified within two days
  of each other, whose California expected-annual-loss totals are **4.34× apart**. The one an app naturally
  binds to is the one whose title carries **no date**.
- **T23** — the flood field prefix is a property of the **release**, not of the dataset. `RFLD_*` exists on
  every release *except* the current one; T1's HTTP 400 is a **version boundary**, not a documentation error.
- **T24** — the current service's `objectIdField` read `null` on 2026-08-18 and `"OBJECTID"` on 2026-08-30,
  and a sibling release uses `FID` with **no `OBJECTID` column at all**.
- **T25** — the IFRS S2 standard page **does not contain the requirement this pack is written against**. The
  words *resilience* and *scenario* appear **zero times** on it.

---

### 4.1 L1 · FEMA National Risk Index — census tracts

```
### PROBE  https://services.arcgis.com/XG15cJAlne2vxtgt/arcgis/rest/services/National_Risk_Index_Census_Tracts/FeatureServer/0
### where = STATEABBRV='CA'
-- 1. IDENTITY -------------------------------------------------
  2026-08-18: {"name": "NRI_CensusTracts_Prod", "type": "Feature Layer", "objectIdField": null, "geometryType": "esriGeometryPolygon", "maxRecordCount": 2000, "capabilities": "Query,Extract,ChangeTracking", "sr": 102100, "supportsPagination": true}
  2026-08-30: {'name': 'NRI_CensusTracts_Prod', 'objectIdField': 'OBJECTID', 'globalIdField': '', 'type': 'Feature Layer', 'geometryType': 'esriGeometryPolygon', 'maxRecordCount': 2000, 'capabilities': 'Query,Extract,ChangeTracking', 'supportsPagination': None}
  extent sr: {'wkid': 102100, 'latestWkid': 3857}
  fields (469):
    OBJECTID  NRI_ID  STATE  STATEABBRV  STATEFIPS  COUNTY  COUNTYTYPE  COUNTYFIPS  STCOFIPS
    TRACT  TRACTFIPS  POPULATION  BUILDVALUE  AGRIVALUE  AREA
    RISK_VALUE  RISK_SCORE  RISK_RATNG  RISK_SPCTL
    EAL_SCORE  EAL_RATNG  EAL_SPCTL  EAL_VALT  EAL_VALB  EAL_VALP  EAL_VALPE  EAL_VALA
    ALR_VALB  ALR_VALP  ALR_VALA  ALR_NPCTL  ALR_VRA_NPCTL
    SOVI_SCORE  SOVI_RATNG  SOVI_SPCTL  RESL_SCORE  RESL_RATNG  RESL_SPCTL  RESL_VALUE  CRF_VALUE
    ... 18 peril blocks, 22-26 fields each ...

-- 2. COUNT vs IDS ---------------------------------------------
  count : {"count": 9106, "serverGens": {"minServerGen": 187760764, "serverGen": 187760764}}   [both reads]
  ids   : objectIdFieldName='OBJECTID' len=9106                                                [both reads]

-- 3. REAL PAGE SIZE -------------------------------------------
  2026-08-18  asked 50000 : returned=9106  exceededTransferLimit=None
  2026-08-30  asked 20000 : returned=2000  exceededTransferLimit=True
  2026-08-30  no resultRecordCount : returned=2000  exceededTransferLimit=True
  2026-08-30  returnIdsOnly=true   : objectIdFieldName='OBJECTID'  len=9106

-- 4. FIELD POPULATION -----------------------------------------
  RFLD_RISKS               non-null: {"error": {"code": 400, "message": "", "details": ["'Invalid field: RFLD_RISKS' parameter is invalid"]}}   [both reads]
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
=== AGOL search: title:"National Risk Index Census Tracts" owner:FEMA_NationalRiskIndex   (2026-08-30) ===
National Risk Index Census Tracts                  | FEMA_NationalRiskIndex | created 2021-10-26 | modified 2025-12-18
National Risk Index Census Tracts (October 2020)   | FEMA_NationalRiskIndex | created 2025-03-03 | modified 2025-12-18
National Risk Index Census Tracts (November 2021)  | FEMA_NationalRiskIndex | created 2023-02-27 | modified 2025-12-18
National Risk Index Census Tracts (March 2023)     | FEMA_NationalRiskIndex | created 2025-03-13 | modified 2025-12-16
```

> **T1 — the riverine-flood peril prefix is `IFLD` ("Inland Flooding"), not `RFLD`.** `RFLD_RISKS` returns
> `{"code": 400, ... "'Invalid field: RFLD_RISKS' parameter is invalid"}` on both reads. FEMA's own NRI
> technical documentation and CSV distributions use `RFLD` (Riverine Flooding); this published feature layer
> uses `IFLD`. **Any code written from the data dictionary will 400 on this service.** Read the prefix from
> the service, not the documentation — and see **T23**, which is the sharper form of this trap.
>
> **T2 — `returnDistinctValues` and `resultRecordCount` are capped at `maxRecordCount` (2,000), and whether
> the service SAYS so is not stable between reads.** On 2026-08-18 a `resultRecordCount=20000` fetch
> truncated to 2,000 rows with **no `exceededTransferLimit` flag**. On 2026-08-30 the same query, the same
> query with no `resultRecordCount`, and three distinct-value queries **all** returned 2,000 rows with
> `exceededTransferLimit=True`:
>
> ```
> ### T2 (2026-08-30) — distinct values, resultRecordCount=20000
>   TRACTFIPS    returned=2000  exceededTransferLimit=True
>   BUILDVALUE   returned=2000  exceededTransferLimit=True
>   POPULATION   returned=2000  exceededTransferLimit=True
> ### T2a NON-distinct, resultRecordCount=20000 : returned=2000  exceededTransferLimit=True
> ### T2b NON-distinct, no resultRecordCount    : returned=2000  exceededTransferLimit=True
> ### T2c returnIdsOnly=true                    : objectIdFieldName='OBJECTID'  len=9106
> ```
>
> **The cap did not move; only the honesty about it did.** A build that hardened against the flag being
> present would have shipped truncated numbers on 2026-08-18, and a build that hardened against the flag
> being absent is carrying dead code today. **Neither is the guard.** The guard is the rule: treat any count
> that lands exactly on `maxRecordCount` as *"at least N"* and page — `returnIdsOnly` returns all 9,106 ids
> in one response and is the paging escape here. This is also the second, quieter half of T24: **two
> different pieces of this service's own metadata changed between two reads twelve days apart.**
>
> Also load-bearing for a disclosure: **`CFLD_*` is null on 2,531 of 9,106 CA tracts** (non-null 6,575) —
> coastal flooding is *null*, not zero, on inland tracts, and a per-tract average over 9,106 is wrong.

**The cold re-render — this is what a tray item issues.** The exposure figure's descriptor is
`{layerId:"nri-tracts", where:"STATEABBRV='CA'", stat:"sum"}`:

```
### F1 — NRI EAL statistics (cold re-render, 2026-08-30)
$ curl -s -G ".../National_Risk_Index_Census_Tracts/FeatureServer/0/query" \
    --data-urlencode "where=STATEABBRV='CA'" \
    --data-urlencode 'outStatistics=[{"statisticType":"sum","onStatisticField":"EAL_VALT","outStatisticFieldName":"EAL_TOTAL"},{"statisticType":"sum","onStatisticField":"BUILDVALUE","outStatisticFieldName":"BV"},{"statisticType":"count","onStatisticField":"OBJECTID","outStatisticFieldName":"N"}]' \
    --data-urlencode "f=json"

{"objectIdFieldName":"OBJECTID","uniqueIdField":{"name":"OBJECTID","isSystemMaintained":true},"globalIdFieldName":"","geometryProperties":{"shapeAreaFieldName":"Shape__Area","shapeLengthFieldName":"Shape__Length","units":"esriMeters"},"serverGens":{"minServerGen":187760764,"serverGen":187760764},"geometryType":"esriGeometryPolygon","spatialReference":{"wkid":102100,"latestWkid":3857},"fields":[{"name":"EAL_TOTAL","type":"esriFieldTypeDouble","alias":"EAL_TOTAL","sqlType":"sqlTypeFloat","domain":null,"defaultValue":null},{"name":"BV","type":"esriFieldTypeDouble","alias":"BV","sqlType":"sqlTypeFloat","domain":null,"defaultValue":null},{"name":"N","type":"esriFieldTypeInteger","alias":"N","sqlType":"sqlTypeInteger","domain":null,"defaultValue":null}],"features":[{"attributes":{"EAL_TOTAL":30446966827.9523,"BV":7743807739479,"N":9106}}]}

HTTP 200  0.873584s        (2026-08-18: identical payload, HTTP 200  0.582650s)
```

```
### F10 — per-peril EAL, the ledger figures (2026-08-30)
{"features":[{"attributes":{"ERQK":14853244103.025658,"WFIR":1787365372.4761953,"IFLD":11662338119.362249}}]}
HTTP 200        (2026-08-18: identical to the cent)
```

**Re-render verdict: PASS, twice, twelve days apart.** 0.87 s from cold, and the figure reproduces to the
cent: `EAL_VALT` = **30,446,966,827.95 USD/yr** over **9,106** tracts on **7,743,807,739,479 USD** of
building value. `serverGen` is **187760764 on both reads**, so the number is stable, not coincidentally
equal — which is exactly the assertion a provenance strip makes when it prints a vintage.

---

#### T22 — the same publisher serves four live releases, and the CA figure moves 4.34×

**The AGOL search above returns four feature services, not one.** All four are owned by
`FEMA_NationalRiskIndex`, all four were modified on 2025-12-16 or 2025-12-18, all four answer
`STATEABBRV='CA'` — and **the one whose title carries no date is the one an app binds to by default.**

```
### T22 — SUM over STATEABBRV='CA', each live NRI census-tract release   (2026-08-30)
release                       N         EAL_VALT sum        ERQK_EALT sum         BUILDVALUE sum
current (undated title)    9106       30446966827.95       14853244103.03          7743807739479
October 2020             ERROR ["'Invalid field: OBJECTID' parameter is invalid"]
November 2021              8036        7022567832.48        4570837474.12          3848851508000
March 2023                 9106       16344919094.90       13246704324.34          6898357304405
```

```
### T22b — the service documents behind those four titles                (2026-08-30)
=== current (undated title)   https://.../National_Risk_Index_Census_Tracts/FeatureServer/0
   name='NRI_CensusTracts_Prod'          objectIdField='OBJECTID'  nFields=469
   copyrightText: ''    description: ''
   RFLD_*: []                            IFLD_*: ['IFLD_EVNTS', 'IFLD_AFREQ']
   CA count: {'count': 9106}
=== October 2020              https://.../NRI_CensusTracts_v117/FeatureServer/0
   name='NRI_CensusTracts_v117'          objectIdField='FID'       nFields=363
   copyrightText: ''    description: ''
   RFLD_*: ['RFLD_EVNTS', 'RFLD_AFREQ']  IFLD_*: []
   has FID: True | has OBJECTID: False   capabilities: Query
   CA count: {'count': 8036}
=== November 2021             https://.../NRI_CensusTracts_Prod_v1181_view/FeatureServer/0
   name='NRI_CensusTracts_Prod_v1181'    objectIdField='OBJECTID'  nFields=369
   copyrightText: ''    description: ''
   RFLD_*: ['RFLD_EVNTS', 'RFLD_AFREQ']  IFLD_*: []
   CA count: {'count': 8036}
=== March 2023                https://.../National_Risk_Index_Census_Tracts_(March_2023)/FeatureServer/0
   name='NRI_CensusTracts_Prod_v119'     objectIdField='OBJECTID'  nFields=469
   copyrightText: ''    description: ''
   RFLD_*: ['RFLD_EVNTS', 'RFLD_AFREQ']  IFLD_*: []
   CA count: {'count': 9106}
```

> **T22 — four live releases of one federal index, published side by side, whose California total expected
> annual loss differs by a factor of 4.34.** Same publisher, same account, same field name, same state, all
> four answering today:
>
> | Release | CA tracts | `SUM(EAL_VALT)` USD/yr | vs current | `SUM(ERQK_EALT)` USD/yr |
> |---|---|---|---|---|
> | **current — title carries NO date** | 9,106 | **30,446,966,827.95** | 1.00× | 14,853,244,103.03 |
> | March 2023 | 9,106 | 16,344,919,094.90 | **0.54×** | 13,246,704,324.34 |
> | November 2021 | 8,036 | 7,022,567,832.48 | **0.23×** | 4,570,837,474.12 |
> | October 2020 | 8,036 | *(query fails — OID is `FID`, T24)* | — | — |
>
> Two things move at once, and they must not be conflated. The **tract register changes** (8,036 → 9,106 —
> the 2010 census-tract vintage giving way to the 2020 one), and **the model changes**. Neither is visible in
> a number. A board sentence of the form *"our California expected annual loss exposure is $30.4 bn"* is
> arithmetically true against the default binding and **arithmetically true at $7.0 bn** against a release
> the same publisher serves from the same account today.
>
> **Why this is the single most important trap in this recipe.** §4.3's T11 established that a *vintage*
> choice reclassifies **6.08 %** of California's building value for wildfire. This is the same failure on the
> headline exposure lane, at **334 %**. It is not a modelling disagreement, and it is not two authorities
> (that is T6) — it is **one authority, four current-looking answers, and no field anywhere in any of the
> four services that tells you which release you are reading**: `copyrightText` is empty on all four,
> `description` is empty on all four, and only the AGOL **item title** carries the release, on three of them.
>
> **Consequence for this app, and it is the product's whole thesis in one measurement.** A figure descriptor
> that names `National_Risk_Index_Census_Tracts` is **not** a reproducible descriptor. **The tray must pin
> the release, print it on the strip, and treat the undated title as a defect rather than a default.**
> §5 step 1 therefore binds the release explicitly and prints it; §6 step 18 checks it. A claim whose figure
> cannot say which of four published releases produced it is a claim whose figure could be any of four
> numbers 4.34× apart — which is *unsupported* in the exact sense this app counts, even though the query
> returns 200 and the number is real.
>
> **T23 — the field prefix is a property of the RELEASE, not of the dataset.** `RFLD_EVNTS` / `RFLD_AFREQ`
> exist on **October 2020, November 2021 and March 2023**, and exist on **none** of the current release's 469
> fields, which carry `IFLD_*` instead. So T1's HTTP 400 is not a documentation error at all — it is a
> **version boundary**. FEMA's data dictionary was right for three releases and is wrong for the fourth, and
> code that queries `RFLD_*` works perfectly until someone repoints it at the undated title. **Guard:** never
> carry a field list across a release boundary; read the field names from the service you are actually bound
> to, on every build, and fail loudly when a name disappears rather than falling back to a sibling service.
>
> **T24 — the OID is unstable across reads and absent across releases.** The current service's layer document
> reported `"objectIdField": null` on **2026-08-18** and `'objectIdField': 'OBJECTID'` on **2026-08-30** —
> the same URL, no reissue, twelve days apart. And the October 2020 release reports `objectIdField: 'FID'`
> and carries **no `OBJECTID` column at all** (`has FID: True | has OBJECTID: False`), which is why the T22
> sweep's `count(OBJECTID)` returns `'Invalid field: OBJECTID' parameter is invalid` on that one release and
> succeeds on the other three. **The house rule holds and is strengthened: when consuming a service you did
> not publish, never assume the OID — read `objectIdFieldName` from the layer's own `returnIdsOnly`
> response** (which returned `'OBJECTID'` on both reads while the layer document disagreed with itself), and
> re-read it **per release**, not once per dataset.

**Wildfire silence, measured — the reason `WFIR_RISKR` never carries a claim on its own:**

```
### T3 — WFIR_RISKR distribution with building value (cold re-render, 2026-08-30)
  No Rating              n=3984   BV=$2,628,314,376,863
  Very Low               n=2008   BV=$1,793,613,497,038
  Relatively Low         n=1143   BV=$1,109,364,598,663
  Relatively Moderate    n=888    BV=$949,752,246,171
  Relatively High        n=675    BV=$758,980,134,086
  Very High              n=408    BV=$503,782,886,658
                                                        (2026-08-18: identical counts and value)
```

```
=== NRI CA: rating distribution per peril (9,106 tracts) ===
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

> **T3 — `No Rating` and `Not Applicable` are different labels, and California's wildfire lane uses only the
> ambiguous one.** `WFIR_RISKR='No Rating'` on **3,984 of 9,106 tracts — 2.628 tn USD, 33.9 % of the state's
> building value, 16.56 M people** — every one with `WFIR_EXPB = 0` and `WFIR_AFREQ = 0`. California returns
> **zero** `Not Applicable` and **zero** `Insufficient Data` rows for wildfire, although the vocabulary
> plainly exists in the same dataset (`CFLD_RISKR` uses `Not Applicable` 2,531 times). So *"the hazard cannot
> occur here"* and *"we have no data"* wear one label across a third of the state's value — and on **85 of
> those tracts (43.6 bn USD)** CAL FIRE publishes **High** or **Very High**.
> **Consequence for this app, and it is exactly the product:** a claim of the form *"a third of our
> California exposure carries no wildfire risk"* is **not evidenced** by this field. Never blend the federal
> index into a class a state regulator publishes; carry it as a separate, labelled lane, and let the tray
> mark the claim unsupported.

---

### 4.2 L2 · California Geological Survey — Annualized Earthquake Loss by county

```
### PROBE  https://gis.conservation.ca.gov/server/rest/services/CGS/MS48_AEL_2023/FeatureServer/0
### where = StateName='California'
-- 1. IDENTITY -------------------------------------------------  (2026-08-30; identical 2026-08-18)
  {'name': 'Annualized Earthquake Loss (AEL) by County', 'objectIdField': 'OBJECTID', 'geometryType': 'esriGeometryPolygon', 'maxRecordCount': 2000, 'capabilities': 'Query,Create,Update,Delete,Uploads,Editing'}
  copyrightText: ''
  description:   ''
  fields:      ['OBJECTID', 'CountyName', 'StateName', 'AEL', 'Shape__Area', 'Shape__Length']
  date fields: []
  editingInfo: None

-- 2. COUNT ----------------------------------------------------
  {"count":58}  HTTP 200
```

**The cold re-render — the concentration figure's descriptor is `{layerId:"cgs-ael-county",
where:"StateName='California'", field:"CountyName", valueField:"AEL", stat:"sum"}`:**

```
### F9 — top counties by annualized earthquake loss (USD/yr)   (2026-08-30)
  Los Angeles      2658011063.8
  Santa Clara      874006633.2
  Alameda          810147599.5
  San Bernardino   723727442.5999999
  Orange           672909934.1
  Riverside        618121873.4

--- AEL statewide sum + count ---
{"displayFieldName":"","fieldAliases":{"AEL_SUM":"AEL_SUM","N":"N"},"fields":[{"name":"AEL_SUM","type":"esriFieldTypeDouble","alias":"AEL_SUM"},{"name":"N","type":"esriFieldTypeInteger","alias":"N"}],"features":[{"attributes":{"AEL_SUM":9614543798.0,"N":58}}]}
  HTTP 200                                            (2026-08-18: AEL_SUM identical, 9614543798.0)
```

**Re-render verdict: PASS with a flag, on both reads.** The figure re-renders; the **provenance strip cannot
be completed**.

> **T4 — the source carries no retrievable vintage, and this is the app's own demonstration case.**
> `copyrightText` is the **empty string**, `description` is the **empty string**, `editingInfo` is **null**,
> and the schema query for date-typed fields returns **`[]`** — there is no date anywhere in this layer
> (`OBJECTID`, `CountyName`, `StateName`, `AEL`, and two shape fields is the whole of it). The *2023* in the
> service name is a name, not metadata. Every figure taken from this service therefore enters the tray as
> **undated evidence**, the strip prints `vintage: none retrievable`, and the subordinate readout
> **`1 figure whose source carries no retrievable vintage`** is produced by real data on the first build.
> This is the app working, not a defect to hide. *(Re-checked 2026-08-30: unchanged in every particular.)*
>
> **T5 — a public read endpoint advertising `Create,Update,Delete,Uploads,Editing`.** Bind read-only and
> keep every write path away from it. The §0 boundary already forbids a write path; this is the concrete
> reason the rule is not theoretical.
>
> **T6 — two published authorities, one peril, one state, 54.5 % apart.**
>
> | Authority | California annual earthquake loss | Read 2026-08-18 | Re-read 2026-08-30 |
> |---|---|---|---|
> | FEMA National Risk Index, `SUM(ERQK_EALT)` | **14,853,244,103.03 USD/yr** | ✓ | ✓ identical |
> | California Geological Survey, Map Sheet 48, `SUM(AEL)` | **9,614,543,798.00 USD/yr** | ✓ | ✓ identical |
>
> Ratio **1.545 : 1**. Both are published, both are current, neither is wrong, and **nothing in either
> service tells you the other exists.** A board claim of the form *"our annual earthquake loss exposure is
> X"* is unsupported until it names which of the two it rests on. **They are never summed, never averaged
> and never corrected against each other** — they appear as two figures in the tray, each with its own
> strip, and the author writes the claim that spans them. If one number had to be quoted alone in this
> template, it would be a fabrication of consensus.
>
> **T6 now has a sharper sibling.** T22 shows the *same* authority publishing four answers to the *same*
> question, 4.34× apart. **Disagreement between publishers is the visible case; disagreement between a
> publisher and its own back catalogue is the invisible one**, because nothing on screen looks like a
> disagreement at all — there is only one service name, and it happens to be undated.

---

### 4.3 L3 · CAL FIRE Fire Hazard Severity Zones — Local Responsibility Area

```
### service name resolution   (re-run 2026-08-30, unchanged)
FHSALRA25_v1_All (FHS-A)  -> HTTP 200, layer name 'FHSZLRA25_v1_All'
FHSZLRA25_v1_All (FHS-Z)  -> {"error":{"code":400,"message":"Invalid URL","details":["Invalid URL"]}}
```

```
### PROBE  https://services1.arcgis.com/jUJYIo9tSA7EHvfZ/arcgis/rest/services/FHSALRA25_v1_All/FeatureServer/0
-- 1. IDENTITY -------------------------------------------------  (2026-08-30)
  {'name': 'FHSZLRA25_v1_All', 'objectIdField': 'OBJECTID', 'geometryType': 'esriGeometryPolygon', 'maxRecordCount': 2000, 'capabilities': 'Query,Extract'}
  description:   'Fire Hazard Severity Zone classes from the map dated March 24, 2025'
  copyrightText: 'Datasets from numerous sources were used in the modeling process.'
  fields (6):    ['OBJECTID', 'SRA', 'FHSZ', 'FHSZ_Description', 'Shape__Area', 'Shape__Length']
  extent sr:     {'wkid': 3310, 'latestWkid': 3310}

-- 2. COUNT vs IDS ---------------------------------------------
  count : {"count": 9752}      ids : objectIdFieldName='OBJECTID' len=9752
-- 3. REAL PAGE SIZE (asked 50000) -----------------------------
  returned=9752  exceededTransferLimit=None
-- 5. VALUE SHAPE (distinct) -----------------------------------
  FHSZ_Description   distinct=4  ["High", "Moderate", "NonWildland", "Very High"]
  SRA                distinct=1  ["LRA"]
-- 6. EXTENT (outSR=4326) --------------------------------------
  {"xmin": -124.4347373506045, "ymin": 32.42402365900433, "xmax": -113.50799595007382, "ymax": 41.94025069408721}
-- 7. CORS (Origin: http://localhost:8041) ----------------------
  GET  HTTP/1.1 200 OK      Access-Control-Allow-Origin: *
  OPTIONS preflight HTTP/1.1 200 OK   Access-Control-Allow-Origin: *
```

**The cold re-render — the wildfire-class figure:**

```
### F2 — CAL FIRE FHSZ LRA class counts (cold re-render, 2026-08-30)
{"objectIdFieldName":"OBJECTID","geometryType":"esriGeometryPolygon","spatialReference":{"wkid":3310,"latestWkid":3310},
 "features":[{"attributes":{"N":2049,"FHSZ_Description":"High"}},
             {"attributes":{"N":4741,"FHSZ_Description":"Moderate"}},
             {"attributes":{"N":1954,"FHSZ_Description":"NonWildland"}},
             {"attributes":{"N":1008,"FHSZ_Description":"Very High"}}]}
HTTP 200                                          (2026-08-18: identical, all four counts)

### F2b — the layer's own stated vintage
 "description": "Fire Hazard Severity Zone classes from the map dated March 24, 2025"
```

**Re-render verdict: PASS.** 9,752 polygons in four classes, and — unlike L2 — **the vintage is retrievable
from the layer itself**, so the strip completes: `CAL FIRE FHSZ (LRA) · map dated 2025-03-24`. **This is the
only lane in the build whose publisher states its own vintage in a field an app can read**, which is worth
saying plainly: of seven lanes, one.

> **T7 — the service URL is misspelled `FHSALRA25` (FHS-A) while the layer inside is `FHSZLRA25` (FHS-Z).**
> The intuitive URL — and the one the AGOL item *title* hands you — **400s with `Invalid URL`**. Anyone
> deriving the endpoint from the title concludes the layer does not exist. *(Both spellings re-tested
> 2026-08-30; unchanged.)*
>
> **T8 — the LRA layer has a fourth class the State-Responsibility-Area layer does not: `NonWildland`
> (1,954 polygons).** A renderer or filter built on the three-value SRA scheme drops or mis-colours them.
> `NonWildland` is a **mapped determination of no wildland hazard** — not the same as *outside the layer*,
> which is unmapped. Collapsing the two loses precisely the distinction a disclosure depends on.
>
> **T9 — `sr` is 3310 (California Albers), the only layer in this build that is not 102100.** `Shape__Area`
> is therefore in Albers m² (usable for area); request `outSR=4326` for the map.
>
> **T10 — there is no single current statewide FHSZ layer.** The current picture is the union of the SRA
> service (18,423 polygons, dated 2023-09-29) and this LRA service (9,752, dated 2025-03-24) = **28,175
> polygons across two vintages and two class schemes**. A figure that says "statewide FHSZ" without naming
> both is a figure that cannot be reproduced.
>
> **T11 — the vintage choice alone moves 6.08 % of California's published building value.** Measured at
> tract interior points, current surfaces against the still-live superseded `fhsz24_5`:
>
> ```
> === VINTAGE SHIFT (tract interior points; rows=superseded, cols=current) ===
>                     Very High         High     Moderate  NonWildland      OUTSIDE
>   Very High               738           62           28           74            2
>   High                      5          205            3            1            0
>   Moderate                  2            1          103            5            0
>   NonWildland               0            0            0            0            0
>   OUTSIDE                 194          189          297         6955          265
>
>   INTO High/VH from ground the superseded surface never classified :  383 tracts $361.0 bn (4.66%)
>   INTO High/VH from a lower class on BOTH surfaces                 :    3 tracts $  4.1 bn (0.05%)
>   OUT OF High/VH (both surfaces classify the ground)               :  108 tracts $105.6 bn (1.36%)
>   TOTAL value whose wildfire classification changes                :  494 tracts $470.7 bn (6.08%)
> ```
>
> Read honestly, most of the movement *into* High/Very High is ground the superseded surface never
> classified — but **105.6 bn USD moves *out* of High/Very High on ground both surfaces classify**, so the
> change is not one-directional. **The vintage choice reclassifies more value than any modelling choice in
> an app of this kind** — and T22 shows the same effect on the exposure lane at **fifty times the
> magnitude**. Bind by endpoint, never by title, and put the vintage on the strip.

---

### 4.4 L4 · Census TIGERweb — the reporting geography

```
### PROBE  https://tigerweb.geo.census.gov/arcgis/rest/services/TIGERweb/tigerWMS_ACS2022/MapServer/78
### where = STATE='06'                                                                (2026-08-30)
{'name': 'Counties', 'description': 'Counties (or statistically equivalent entities); January 1, 2022 vintage', 'copyrightText': 'Source: U.S. Census Bureau', 'maxRecordCount': 100000}
  count : {"count":58}   HTTP 200
```

```
### PROBE  .../tigerWMS_ACS2022/MapServer/6      (Census Tracts)                       (2026-08-30)
  {'name': 'Census Tracts', 'description': 'Census Tracts; January 1, 2022 vintage', 'copyrightText': 'Source: U.S. Census Bureau', 'objectIdField': None, 'maxRecordCount': 100000, 'capabilities': 'Map,Query,Data'}
  count : {"count":9129}   HTTP 200
-- 7. CORS (Origin: http://localhost:8041) ----------------------
  GET  HTTP/1.1 200      Access-Control-Allow-Origin: http://localhost:8041
  OPTIONS preflight HTTP/1.1 200 OK
  NO Access-Control-Allow-Origin HEADER                       (re-confirmed 2026-08-30)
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
NRI-only GEOIDs            : []
of which water tracts (tract code starts '99'): 22
```

**Re-render verdict: PASS.** 58 counties, 9,129 tracts, vintage stated in the layer's own `description` —
*"January 1, 2022 vintage"* — which is exactly the string a strip needs.

> **T12 — four "California census tract" layers give four different counts, and the difference is
> structural, not noise.** TIGERweb ACS2022 **9,129** · FEMA NRI **9,106** (and other published tract layers
> report 9,107). Measured: **NRI is a strict subset of TIGERweb** — zero orphans, 23 missing, of which
> **22 are water tracts** (`99xxxx`) and one is a San Francisco special-use tract. Joining **from NRI** is
> safe; joining **from TIGERweb** produces 23 rows with no risk record, which must render as *"no NRI
> record (water/special tract)"* and **never as zero risk**, or the pack paints the Farallones and every
> bay as hazard-free. **Pick one tract register per pack and print which** — a total on 9,129 and a total on
> 9,106 will not agree, and the difference is invisible unless declared. **T22 adds the second half of this
> rule:** the NRI register is itself release-dependent (8,036 tracts on the 2021 release against 9,106 on
> the current one), so *"print which register"* means printing the **release**, not just the publisher.
>
> **T13 — the OPTIONS preflight returns 200 with no `Access-Control-Allow-Origin` header**, so a
> preflighted request fails while a simple GET succeeds. Keep requests header-free.

---

### 4.5 L5 · Cal-Adapt LOCA — the scenario figure that *is* obtainable

```
### F3 — the raster store document (cold re-render of the scenario figure)   (2026-08-30)
$ curl -s "https://api.cal-adapt.org/api/rstores/tasmax_year_ens32avg_rcp85_2050/"

{"id":93407,"tileurl":"https://api.cal-adapt.org/tiles/tasmax_year_ens32avg_rcp85_2050/{z}/{x}/{y}.png",
 "url":"https://api.cal-adapt.org/api/rstores/tasmax_year_ens32avg_rcp85_2050/",
 "width":179,"height":195,
 "geom":{"type":"Polygon","coordinates":[[[-124.5625,31.5625],[-113.375,31.5625],[-113.375,43.75],[-124.5625,43.75],[-124.5625,31.5625]]]},
 "event":"2006-01-01",
 "srs":"GEOGCS[\"WGS 84\",DATUM[\"WGS_1984\",...,AUTHORITY[\"EPSG\",\"4326\"]]",
 "minval":279.4644775390625,"maxval":308.5096130371094,
 "nodata":1.0000000150474662e+30,
 "xpixsize":0.0625,"ypixsize":-0.0625,
 "image":"https://api.cal-adapt.org/media/img/30641/tasmax_year_ens32avg_rcp85_2050.LOCA_2016-04-02.16th.CA_NV.tif",
 "name":"LOCA annual maximum temperature 32 model ensemble average RCP 8.5 2050",
 "slug":"tasmax_year_ens32avg_rcp85_2050","units":"K"}
HTTP 200  1.201568s                        (2026-08-18: byte-identical payload)
```

**Re-render verdict: PASS with three flags, on both reads.**

> **T14 — this substrate serves no SSP at all.** Counted over all **935** series the API publishes:
> **`rcp45` 305 · `rcp85` 359 · `historical` 231 · `ssp126`/`ssp245`/`ssp370`/`ssp585` = 0.** The CMIP6 SSPs
> named in every brief and every vendor comparison are **not on the served substrate**. The strip therefore
> reads **CMIP5 / LOCA / RCP 8.5**, and any caption promising SSP pathways would be a label the data cannot
> support.
>
> **T15 — the vintage exists in exactly one place: the raster filename.** `event` reports **`2006-01-01` on
> every raster in the series**, the 2050 one included — the horizon lives only in the slug and the filename.
> The production date **`LOCA_2016-04-02`** is likewise only in the `image` string. **Never bind a time axis
> to `event`**; parse the filename, and print what you parsed.
>
> **T16 — `units` is `K`.** An unconverted legend reads 279–308 and looks like nonsense on a board page.
>
> **T17 — there is no retrievable licence or terms page, and the soft-404 is not even byte-stable.** Every
> unknown path on the publisher's website returns HTTP 200 and silently serves `/404.html`:
>
> ```
> ### F7 — Cal-Adapt licence/terms: the soft-404
>   2026-08-18   /terms-of-use -> HTTP 200  final=https://cal-adapt.org/404.html  16563 bytes
>                /about        -> HTTP 200  final=https://cal-adapt.org/404.html  16563 bytes
>                /data         -> HTTP 200  final=https://cal-adapt.org/404.html  16563 bytes
>   2026-08-30   /terms-of-use -> HTTP 200  final=https://cal-adapt.org/404.html  14927 bytes
>                /about        -> HTTP 200  final=https://cal-adapt.org/404.html  14927 bytes
>                /data         -> HTTP 200  final=https://cal-adapt.org/404.html  14927 bytes
> ```
>
> A link checker passes all three on both dates. **A status code is not an availability verdict** — and note
> the second half: the 404 body itself was edited between the two reads (16,563 → 14,927 bytes), so a
> *content-length* heuristic would have reported the licence page as "changed, therefore real" on 2026-08-30.
> The only reliable signal is the **final URL**. Redistribution rights must be cleared with the publisher
> before derived cells ship inside a customer deployment — and the strip says the licence could not be
> retrieved rather than pretending it was checked.

---

### 4.6 L6 · NGFS — the lane that ships empty, and why

**This is the block that proves the design.** The scenario source every brief names cannot be obtained, and
the app's response is to render the lane **empty with its citation** rather than to substitute something and
call it the same thing.

```
### F4 — NGFS Data & Resources, WITHOUT -L then WITH -L                       (2026-08-30)
no -L : HTTP 301  266 bytes
with -L: HTTP 200  91885 bytes  final=https://www.ngfs.net/ngfs-scenarios-portal/data-resources/

$ grep -o "has now been retracted[^<]*" ngfs.html
has now been retracted from the journal. The authors of the Kotz

$ grep -o "to be published end of [0-9]*" ngfs.html
to be published end of 2026
```

```
### F4b — the retraction notice in full, as published (text extracted from the followed page, 2026-08-30)
"The academic paper underpinning the physical risk estimates in Phase V of NGFS long-term scenarios
 (released in November 2024), Kotz et al. (2024), has received academic critiques (see first and second
 Matters Arising) as part of the post-publication review process at Nature. The paper has now been
 retracted from the journal. The authors of the Kotz et al. (2024) study are planning to resubmit a new
 version of the paper for peer review. Users should be aware of the retraction of the Kotz et al. (2024)
 paper when interpreting and applying Phase V results, alongside the broader limitations of physical risk
 estimates already detailed in NGFS documentation. The affected variables are those reflecting physical
 loss estimates from Kotz et al. (2024) in Phase V of NGFS long-term scen[arios]…"
```

```
### F8 — the IIASA NGFS Scenario Explorer                                     (2026-08-30)
  GET  (no -L) -> HTTP 301  242 bytes   <title>301 Moved Permanently
  GET  -L      -> HTTP 200  1847 bytes  final=https://data.ene.iiasa.ac.at/ngfs/
                  <title>IXMP Scenario Explorer developed by IIASA
  api/             -> HTTP 404
  api/applications -> HTTP 404
  api/runs/        -> HTTP 404
                                        (2026-08-18: root answered 200 directly; the 301 is new)
```

> **T18 — the designated scenario source disqualifies itself twice over.**
> **(a) It cannot be obtained.** The explorer returns the same **1,847-byte** JavaScript shell on every
> route, and `api/`, `api/applications` and `api/runs/` each return **404**. There is no anonymous machine
> route. A source that cannot be fetched by a build job, and cannot be called from inside a bank's network,
> **is not a data lane** under §0.
> **(b) The current phase's physical-risk basis has been retracted.** The publisher's own page states, in
> its own words, that the academic paper underpinning the Phase V physical-risk estimates — **Kotz et al.
> (2024)** — *"has now been retracted from the journal"* by **Nature**, that the authors plan to resubmit,
> that *"the affected variables are those reflecting physical loss estimates"*, and that the next long-term
> release is *"to be published end of 2026"*. **Re-read 2026-08-30: the notice still stands and the release
> date has not moved.**
>
> **T19 — the retraction notice is only reachable through a 301, and on the second read the explorer grew
> one too.** Without `-L` the un-slashed portal URL returns **HTTP 301, 266 bytes**. A pipeline that checks
> only *"did I get a 2xx/3xx and some bytes?"* files this source as **healthy** and never sees the notice.
> Followed, it is HTTP 200 and 91,885 bytes carrying the retraction. And on 2026-08-30 the IIASA explorer
> root — which answered **200 directly** on 2026-08-18 — now answers **301, 242 bytes**, so the same blind
> health check would today file *both* halves of this lane as healthy while reading neither. **A figure built
> on a withdrawn basis is the exact failure a provenance strip exists to catch**, and a health check that
> never follows a redirect is how it would have got into the pack.
>
> **What ships, therefore:** the NGFS lane renders **empty**, labelled *"no obtainable source"*, with both
> citations and the retraction quoted beside it. A claim written against that lane is counted
> **unsupported**, permanently, and the strip says why. **Nothing is synthesized to fill it.**

---

### 4.7 L7 · IFRS S2 — the standard's own text, and the page that does not carry it

```
### F6 — IFRS S2 standard page                                                (2026-08-30)
$ curl -sL "https://www.ifrs.org/issued-standards/ifrs-sustainability-standards-navigator/ifrs-s2-climate-related-disclosures/"
HTTP 200  112965 bytes  final=https://www.ifrs.org/issued-standards/ifrs-sustainability-standards-navigator/ifrs-s2-climate-related-disclosures/
<title>IFRS - IFRS S2 Climate-related Disclosures
                                                    (2026-08-18: HTTP 200, 112,965 bytes — identical)

### F6b — what that page actually contains                                    (2026-08-30)
  "1 January 2024"          found at offset 9132
  "resilience"              found: -1        (NOT PRESENT)
  "scenario analysis"       found: -1        (NOT PRESENT)
  counts on the landing page: "climate-related risks"=10   "scenario"=0   "resilien"=0

  text around the effective date:
  "… IFRS S2 is effective for annual reporting periods beginning on or after 1 January 2024 with earlier
   application permitted as long as IFRS S1 General Requirements for Disclosure of Sustainability-related
   Financial Information is also applied. The objective of IFRS S2 is to require an entity to disclose
   information about its climate-related risks and opportunities that is …"

### F6c — where the requirement actually lives                                (2026-08-30)
$ curl -sL ".../supporting-materials-for-ifrs-sustainability-disclosure-standards/ifrs-s2/webcast-climate-resilience-scenario-analysis/"
HTTP 200  106069 bytes
  counts on this page: scenario=11   resilien=12

  "IFRS S2 Climate-related Disclosures requires an entity to disclose information about its assessment of
   its climate resilience and that the entity uses climate-related scenario analysis to inform that
   assessment. IFRS S2 requires these disclosures because climate-related risks and opportunities that
   affect an entity are often complex and their likelihood, magnitude and timing are uncertain. Investors
   need useful information that enables them to understand the resilience of an entity's strategy and
   business model to climate-related changes, developments and uncertainties — that is, to understand the
   entity's climate resilience. … including the proportionality mechanisms that enable entities to select
   an approach to scenario analysis that is commensurate with their circumstances."
```

> **T20 — this is a document, not a service, and it is treated as one.** It is transcribed with its URL and
> read date and **never synthesized**; the page returns HTML, not data, so there is no field to bind and no
> count to reconcile. The standard is the only external authority this app quotes verbatim, so the
> transcription is re-checked against the page on every build rather than cached silently.
>
> **T25 — the standard's own page does not contain the requirement the pack is written against, and a
> naive re-check would find nothing rather than find a mismatch.** The IFRS S2 landing page carries the
> title, the objective, and the effective date — and the words **`resilience` and `scenario` appear zero
> times on it**. The requirement this entire product exists to serve (*disclose the assessment of climate
> resilience, informed by climate-related scenario analysis*) lives on a **supporting-materials** page, one
> level away. So a build step that says *"re-verify the standard's text against the standard's page"* passes
> — HTTP 200, 112,965 bytes, correct title, effective date present — while **verifying none of the sentence
> it cited**. The citation resolves; the claim it supports is not on the page it resolves to.
>
> **This is the app's own thesis, one level up, and it is why T25 is not a footnote.** The failure mode this
> product counts is *a claim whose figure is not there*. Here the app itself was one careless build step
> away from *a claim whose citation is not there* — and the check that would have missed it is the check a
> reasonable engineer writes. **Guard, and it is now §5 step 2b and §6 step 19:** cite the page that carries
> the **sentence**, not the page that carries the **title**; store the quoted string alongside the citation;
> and make the build assert **that string is present at the cited URL**, failing when it is absent rather
> than only when it differs. A 200 on the right domain is not a verification.

---

### 4.8 The composition check itself

The whole point. Every figure descriptor in the shipped template, re-rendered from a cold start on
**2026-08-30**, with the strip it produces:

| Tray item | Descriptor | Cold re-render | Strip: source · vintage · scenario · method | Claim state |
|---|---|---|---|---|
| 1 Expected annual loss by tract | `nri-tracts` · `STATEABBRV='CA'` · `sum(EAL_VALT)` | **PASS** 0.87 s → `30,446,966,827.95` USD/yr over 9,106 tracts | FEMA NRI · **release pinned (T22)**, item modified 2025-12-18 · n/a · annualized expected loss, USD | supported |
| 2 Wildfire class, LRA | `fhsz-lra` · `groupBy FHSZ_Description` | **PASS** → High 2,049 · Moderate 4,741 · NonWildland 1,954 · Very High 1,008 | CAL FIRE FHSZ (LRA) · **2025-03-24** · n/a · ordinal hazard class, **no return period** | *no claim written* → **UNSUPPORTED** |
| 3 Annualized quake loss by county | `cgs-ael-county` · `StateName='California'` · `sum(AEL)` | **PASS** → `9,614,543,798` USD/yr over 58 counties | CGS Map Sheet 48 · **none retrievable (T4)** · n/a · annualized loss, USD | supported, **UNDATED** |
| 4 NGFS pathway | *(no descriptor — no source)* | **EMPTY BY DESIGN** (T18) | NGFS Phase V · Nov 2024, **physical-risk basis retracted (Kotz et al. 2024, Nature)** · — · **unobtainable** | **UNSUPPORTED, and cannot become supported** |
| 5 Scenario, LOCA RCP 8.5 2050 | `loca-cells-2050` · ensemble mean | **PASS** → 279.46–308.51 K over a 179×195 grid at 0.0625° | Cal-Adapt LOCA · **2016-04-02** (filename only, T15) · **CMIP5 / RCP 8.5, not SSP** (T14) · 32-model ensemble mean | supported |

```
=== TRAY STATE, first build (unchanged between the 2026-08-18 and 2026-08-30 reads) ===
  5 figures · 3 claims · 2 unsupported · 1 undated
```

> **T21 — a figure that re-renders is not the same as a figure whose provenance resolves.** Four of five
> descriptors re-render; only **three of five** produce a complete strip. Item 3 renders perfectly and is
> still undated (T4); item 4 has a citation and no figure at all (T18). **Re-rendering and provenance are
> two independent checks, and the tray must fail them independently** — an app that treated "the query
> returned 200" as "the evidence is sound" would report this pack as fully supported, which is exactly the
> failure this product exists to prevent.
>
> **The second pass adds a third independent check, and it is the one nothing on screen would have shown.**
> Item 1 re-renders *and* has a resolvable vintage — and would still not be reproducible, because the service
> it names has **four live releases 4.34× apart** and an unpinned descriptor does not say which (T22).
> Likewise the standard's citation resolves to a live page that does not carry the sentence (T25). So the
> strip has to answer three questions, not two: **does the figure re-render · does its provenance resolve ·
> does the thing it resolves to actually contain what was cited?** The third is the one a 200 will never
> answer, and it is now checked at build time (§5 steps 1 and 2b) and at verification time (§6 steps 18–19).

**Verdict on §4.** Re-run in full on 2026-08-30, twelve days after the first pass. **Every figure reproduced
to the cent** — `EAL_VALT` 30,446,966,827.95, `ERQK_EALT` 14,853,244,103.03, `AEL` 9,614,543,798.00, the
four FHSZ class counts, and the LOCA raster document byte-identical — and both demonstration states held:
one lane undated, one lane unobtainable. The template's headline number
(`5 figures · 3 claims · 2 unsupported`) and its subordinate readout (`1 undated`) are produced by **real
published services on the first build**, not staged. **Four new traps came out of the re-run** (T22–T25),
and they change the build rather than decorate it: **§5 step 1 pins the NRI release and prints it**,
**§5 step 2b stores the cited sentence with the citation and asserts it on the page**, and **§6 gains steps
18 and 19** to check both. The figures did not move; what moved is how much a figure has to say about itself
before it can carry a claim.

## 5. Build steps

**Path: the React `<StrataApp config={AppLayout}>` engine**, not the house vanilla pattern. Three reasons,
each decisive on its own: the tray is an **app-local registry widget** (§2.9) and `mergeRegistry` /
`<StrataApp registry={...}>` is the sanctioned delivery path for one; the counters bind
`dataSource:{fromWidget:"pack-tray"}`, which is the `OutputRegistry` wiring `<StrataApp>` performs at mount;
and the `views` + `panel` + `window` composition that makes the tray survive navigation is a layout-engine
behaviour, not something to re-implement by hand.

**Step 0 — scaffold.** `/new-app`, taking the §2.1 silhouette and the §2.4 theme. One page, `type:"fixed"`.

**Step 1 — the map spec.** Write `layers.json` with the four operational layers from §3, **EPSG:4326**,
OpenStreetMap basemap from the one keyless catalog (`osm`, paired to `osm-dark` by the theme):

- `nri-tracts` → L1, **bound to a named release, not to a dataset**. FEMA serves four live census-tract
  releases whose California expected-annual-loss totals are **4.34× apart** (§4 T22), and the one this app
  binds is the one whose title carries **no date**. So: put the release in the layer id and in the layer
  `title` (`FEMA NRI — census tracts, current release, item modified 2025-12-18`), record it in the figure
  descriptor's `provenance.release`, and **print it on the strip**. A build that binds
  `National_Risk_Index_Census_Tracts` and prints only *"FEMA NRI"* has authored an irreproducible figure
  that returns HTTP 200.
  **Read the field names from the release you bound** (§4 T23 — `RFLD_*` on three releases, `IFLD_*` on
  this one) and **read the OID from `returnIdsOnly`, per release** (§4 T24 — the layer document reported
  `objectIdField: null` on 2026-08-18 and `"OBJECTID"` on 2026-08-30, and one sibling release uses `FID`
  with no `OBJECTID` column at all). Never carry a field list or an OID across a release boundary.
- `cgs-ael-county` → L2, `definitionExpression: "StateName='California'"`, **read-only** (T5).
- `fhsz-lra` → L3, request `outSR=4326` (T9), and give `NonWildland` its **own class** in `drawingInfo`
  (T8) — four classes, never three.
- `ca-counties` → L4, the register the pack states its figures on. Print which register was used.
- Polygon fills at **alpha ≈ 40/255** so the hazard layers stay readable where they overlap; no
  `esriSMSPath` markers anywhere.

**Step 2 — symbology and popups.** `/symbology` for the four layers (genuine ESRI `drawingInfo`; a
sequential ramp for EAL, an ordinal 4-class set for FHSZ). `/popup` for `nri-tracts` and `cgs-ael-county`.
**No Arcade** — a popup expression computes a number with no descriptor, and a number with no descriptor
cannot enter the tray.

**Step 2b — transcribe the standard, and assert the sentence rather than the page.** The pack quotes IFRS S2
verbatim, and §4 T25 found that the standard's own landing page **does not contain the requirement** —
`resilience` and `scenario` appear zero times on it; the requirement lives on the ISSB's supporting-materials
webcast page. So store **three** things together and treat them as one object: the **quoted string**, the
**URL that carries it**, and the **read date**. The build step asserts *the string is present at that URL*
and fails when it is absent. **A 200 on the right domain is not a verification** — that check would have
passed on the landing page while verifying nothing. This is the app's own thesis applied to the app: a
citation that resolves is not a citation that supports.

**Step 3 — the evidence surfaces.** Build the `views` node with the four views from §2.3. Each view sets its
own `mapState` (viewpoint + active layers), and each carries **one `text` provenance strip** and **one add
button**. The strip is authored from the §4 verdicts, verbatim — a strip is not a caption to be written
loosely.

**Step 4 — the tray (`pack-tray`).** Implement the §2.9 widget app-locally and register it:

```tsx
import { mergeRegistry } from "@strata/core-map";
import { PackTray } from "./widgets/PackTray";

<StrataApp
  config={appLayout}
  registry={{ "pack-tray": PackTray }}
  context={{ maplibregl, store, dataClient }}
/>
```

It must, in this order of importance: (1) publish its records on every change, so the counters derive
themselves; (2) store **descriptors, never images** — a tray holding PNGs makes the count a lie the moment
the data moves underneath it; (3) compute `one` / `has_claim` / `unsupported` / `undated` per record;
(4) emit `rowSelect` carrying the descriptor; (5) honor `filter` and `showHide` by bus subscription and
drive the map **through the store**. **If it is not ready, ship the §2.9 fallback** — a `list` of the same
published records plus a labelled `placeholder` — and record it in §7. The counters work either way.

**Step 5 — the counters.** Four `kpi` widgets bound `fromWidget:"pack-tray"` with `stat:{field,op:"sum"}`.
Nothing is asserted; the headline is a sum over tray state.

**Step 6 — the connections.** Paste the twelve rows of §2.6 into `AppLayout.connections`. Wire the add
gesture as the `button`'s `onClick` into the tray store (§2.6 wiring note), not as an `updateRecord`
connection that would look declarative and do nothing.

**Step 7 — re-render, not restore.** Wire the tray's open/compose path through `materializeChart` /
`materializeTable`, so opening a saved item re-runs its descriptor against the live service. `isLiveChart` /
`isLiveTable` is the guard: **a tray item that is not descriptor-backed must be refused entry**, not
silently accepted as a snapshot.

**Step 8 — the pack composer.** Compose from the shipped `@strata/export` primitives — `exportImage` for the
map figure, `legendHtml`, `scalebarSvg`, `northArrowSvg`, `printLayoutCss` — in the page-per-item structure
`composeAtlasHtml` establishes, extended so **each page carries the claim above the figure and the
provenance strip below it**, and **the draft notice on every page**. Then `exportPDF`. (`composePrintHtml`
composes a single map page and `composeAtlasHtml` a title-plus-image page each; neither carries a claim or a
strip, which is the §7 G1 gap — the composer is app-local until it lands in the package.)

**Step 9 — the preview.** The `window` node, opened by connection 12, renders the same composed HTML the
PDF will carry. **Same composer, one path** — a preview built by a second renderer will disagree with the
export exactly when it matters.

**Step 10 — the notices, and they are not decoration.** Two persistent strings, on screen **and on every
page of the PDF**:

1. *"Assembled draft — not reviewed, not approved, not filed."*
2. *"Narrative text is generated sample content (seed 20260818). Figures are published outputs and are not
   generated."*

Neither goes in a status line. Nothing in the app's styling may make an assembled pack look signed off — no
signature block, no approval stamp, no "final" badge, no filing reference field.

**Step 11 — the boundary check before you call it done.** Read §2.8 and confirm the build grew none of the
devices listed there. In particular: **no completeness rack, no requirement counter, no externally-dictated
spine.** The counter counts **claims**. If it ever counts requirements, stop — the product has become a
different one. And the newest boundary: **no prose critic, no language score, no tone check and no inferred
judgement about a claim's honesty** — the count is structural, it never reads the wording, and the moment it
opines on wording it has become a different product with a worse warrant.

---

## 6. Verify the app

**Build gate first.** `cd strata && pnpm install && pnpm -r build && pnpm test` — workspace packages resolve
from `dist/`, so the build must precede the tests. Then the app's own suites.

**The tray — the template's defining member.**

1. **It survives navigation.** Add a figure on *Exposure*, switch to *Concentration*, *Scenario*, *Ledger*
   and back. The tray still holds it, in the same order, with the same claim text. **This is a pass/fail on
   the silhouette itself**: a tray that empties on view change means the app is not `select-export`.
2. **Descriptors, not pictures.** Add a figure, change the underlying filter, reopen the tray item. It
   re-renders to the **new** value. Then confirm a sourceless snapshot is **refused entry** (`isLiveChart`
   false → rejected, not silently stored).
3. **Cold start.** Reload the page with the pack URL param (connection 5). Every figure re-renders from the
   service — no cached image anywhere in the path. Time it; §4 measured 0.58 s for the exposure figure.
4. **Hand order only.** Drag items into a new order and confirm nothing re-sorts itself. Confirm no item
   carries a score or a rank numeral (§2.8).

**The number.**

5. **It is derived, and it moves.** Start empty → `0 figures · 0 claims · 0 unsupported`. Add a figure →
   `1 · 0 · 1`. Write its claim → `1 · 1 · 0`. Delete the claim → `1 · 0 · 1`. **If any counter is asserted
   rather than summed from tray state, it will drift on the fourth step.**
6. **The undated readout is per item, not a checklist.** Add the CGS county figure (L2) and confirm exactly
   one item shows `⊘ NO RETRIEVABLE VINTAGE` and the readout reads `1 undated` (T4). Add the FEMA figure and
   confirm it does **not** raise the count — its vintage resolves (2025-12-18).
7. **The empty lane behaves.** Open *Scenario*. The NGFS figure is **empty with its citation**, the
   retraction is quoted, and nothing was substituted for it (T18, T19). Write a claim against it: the item
   stays **unsupported** and the app says why. **A claim that becomes supported here is a bug.**

**Provenance.**

8. **Every figure in the export carries its strip.** Compose the pack and read every page: source · vintage
   · scenario · method · extent, under the claim. A page with a figure and no strip fails.
9. **Re-render and provenance fail independently** (T21). Confirm item 3 shows as *rendered* **and**
   *undated* simultaneously — one green, one flagged. An app that collapses these into one status is wrong.
10. **The strips say what §4 measured**, verbatim: the **NRI release** (T22); `IFLD` not `RFLD`, and that the
    prefix belongs to that release (T1, T23); FHSZ as an **ordinal class with no return period** (T10); LOCA
    as **CMIP5 / RCP, not SSP** (T14); the Cal-Adapt licence as **not retrievable** (T17); and the CGS
    vintage as **none retrievable** (T4).

**The notices.**

11. *"Assembled draft — not reviewed, not approved, not filed"* appears **on screen and on every page of the
    PDF**. Print to paper and check the last page.
12. The synthetic-narrative notice names the **seed (20260818)**, is persistent, and is **not** in a status
    line. Confirm no synthetic number appears anywhere near a measured one.

**Boundaries and accessibility.**

13. **On-prem.** Load the app with an outbound proxy that blocks everything except the four §3 services and
    the basemap host. It must work. **Any other outbound call is a defect**, not a convenience.
14. **No drive-time claim** anywhere on screen or in the export; no ring that is not labelled a straight-line
    buffer (none is drawn in v1).
15. **English only.** Grep the built bundle for a locale switcher, an `ar` locale, an RTL stylesheet or a
    bilingual alias. There must be none, and `dir` must be `ltr` on every surface.
16. **Contrast.** Re-measure the §2.4 table against the built app in **both** modes; every informational
    state ≥ 4.5:1. Then set the display to greyscale and confirm every tray state is still readable — each
    carries a glyph and a word, not only a colour.
17. **Two authorities, side by side.** Open *Ledger* and confirm the FEMA and CGS earthquake figures appear
    as **two figures**, 54.5 % apart, never summed and never averaged (T6). A single reconciled number on
    that surface is a fabrication of consensus and fails the gate.

**Reproducibility — the three checks the second verification pass added.**

18. **Every figure names its release, not just its service** (T22). Open each tray item and confirm the strip
    prints the **release**: *FEMA NRI — current release, item modified 2025-12-18*, never bare *FEMA NRI*.
    Then run the falsification: point a second build at
    `.../National_Risk_Index_Census_Tracts_(March_2023)/FeatureServer/0`, re-render the same descriptor, and
    confirm the exposure figure reads **16,344,919,094.90** against the shipped **30,446,966,827.95** — both
    HTTP 200, both FEMA, **1.86× apart**, and the strips differ. **If the two strips read the same, the
    release is not pinned and every exposure figure in the pack is irreproducible.**
19. **The cited sentence is present at the cited URL** (T25). For every quoted authority, assert the stored
    string against the stored URL and confirm the build **fails** when it is absent. Falsify it deliberately:
    point the IFRS S2 citation at the standard's landing page and confirm the assertion **fails** —
    `resilience` and `scenario` appear zero times there, on a page that returns HTTP 200 with the right title.
    A check that passes on that page is checking the domain, not the claim.
20. **The field list came from the bound release** (T23). Grep the build for `RFLD_` — there must be no
    occurrence, because the bound release does not serve it. Then confirm a missing field **fails loudly**
    rather than falling back to a sibling service.

**Boundary — the newest refusal.**

21. **No prose critic anywhere.** Grep the built bundle and the app source for a language model call, a
    sentiment or tone score, a readability grade, a greenwashing score, or any per-claim judgement other than
    *has a figure descriptor / has none*. There must be none. The count is structural; if anything in the app
    reads the wording of a claim in order to judge it, that is a build-blocking defect (§2.8).

**Cross-check against the design.** Re-read §2.8 with the running app open. No completeness rack, no
requirement counter, no brushable chart rail, no chip row, no rank numerals, no return-period stepper, no
swipe divider, no address search, no switchable definitions, no SLA clock, no case queue, no time player, no
decision slate, **and no prose critic**.

---

## 7. Harvest — gaps found while designing and verifying

*Candidates for `strata/docs/troubleshooting.md`, each with the section it belongs in. The first three are
**core gaps**, found by building this design against the shipped surface; the rest are field traps from §4
that generalise beyond this app.*

**G1 — `@strata/export` composes a map page or a title-plus-image atlas page; it cannot compose a
document page carrying a caption and a provenance line.** `composePrintHtml` takes one `image` plus legend /
scalebar / north-arrow / attribution; `composeAtlasHtml` takes `{title, image}` per page. Neither has a slot
for the two strings a disclosure page needs — the **claim above** the figure and the **provenance strip
below** it. **Consequence:** the pack composer is app-local (§5 step 8), assembled from the exported
primitives. **Proposal:** a `PackPage` shape — `{title, claim?, image, provenance?, notice?}` — and a
`composePackHtml(pages, layout)` beside the atlas composer. → §7 *Rendering and the map* / export.

**G2 — the `navigate` action drops `viewId`.** `defaultDispatchers` declares
`onNavigate({pageId?, viewId?, url?})` and `<StrataApp>` handles **`pageId` and `url` only**; a connection
targeting a `views` node by `viewId` is accepted, wired, and silently does nothing. **Consequence here:**
connection 7 (tray row → the surface that produced the figure) degrades, and connection 8 is the named
stopgap so the click is never dead. **Proposal:** either handle `viewId` in `<StrataApp>`'s `onNavigate`, or
reject the connection at wire time with a warning — **the silent acceptance is the real defect**, because
the app looks wired and is not. → §9 *Suites and verification* (a connection that cannot fire should fail a
suite, not a demo). **Status: already recorded** in `strata/docs/troubleshooting.md` §7, inside the
*`export` is a declared action with no dispatcher* entry, which names the `navigate`/`viewId` neighbour.
Nothing to add; kept here so the recipe's gap list is complete rather than deduplicated into silence.

**G3 — a `views` node's `mapState` restores a viewpoint, but there is no shipped way to restore a
per-figure extent.** `zoomTo` / `panTo` operate on payload `oids`, so a saved figure's *extent* — as opposed
to its filter — has no action to carry it. **Consequence:** extent is restored at **surface** granularity
via `mapState`, and each figure records its extent on the strip rather than replaying it. **Proposal:** let
`zoomTo` accept an `options.extent` (a bbox) as an alternative to oids. → §7 *Rendering and the map*.

**G4 — `SavedItemsPanel` ships in the library but is not a registry key.** It is exported, tested, and named
in the manifest's shared-panel-chrome list, yet `defaultWidgetRegistry` has no entry for it, so a declarative
`AppLayout` cannot mount it without a registry override. It is also callback-driven — no `bus`, no
`dataSource`, no per-item free-text field, no reorder. **Consequence:** §2.9. **Proposal:** either register
it (and give it a `dataSource`/bus contract) or record in the reference docs that it is a component, not a
widget — right now the manifest implies otherwise. → the reference-docs update matrix.

**G5 — a published federal index and a published state index can disagree by 54 % on the same peril, and
neither says the other exists** (T6). **Rule to record:** when two authorities publish the same measure for
the same extent, an app must carry **both**, name both, and never reconcile them silently. Summing,
averaging or preferring one without saying so manufactures a consensus that neither publisher asserts. →
§3 *Field semantics*.

**G6 — a service can publish a perfectly queryable figure with no retrievable vintage at all** (T4): empty
`copyrightText`, no date field, a year in the service *name* only. **Rule:** *undated evidence* is a
first-class state, distinct from *missing* and from *current*. An app that prints a date it inferred from a
service name has invented provenance. → §3 *Field semantics*.

**G7 — a 301 can hide a retraction** (T19). A health check that accepts any 2xx/3xx files the source as
healthy; only following the redirect reveals that the data set's methodological basis has been withdrawn.
**Rule:** availability checks must follow redirects and read the body — joins the existing
soft-404 / 403-with-a-body / 302-to-a-key-page family. **A status code is not an availability verdict.** →
§5 *Services and hosts*.

**G8 — a soft 404 can erase a licence** (T17). Every unknown path on the publisher's site returns HTTP 200
and serves `/404.html`, so there is no retrievable terms page for a dataset that is otherwise fully open.
**Rule:** record the licence text and the read date in the build's own source registry at ingest time; a
licence you can only find by listing a bucket, or cannot find at all, is a licence that will be lost. →
§5 *Services and hosts*.

**G9 — a documented field prefix can differ from the served one** (T1): FEMA's own NRI documentation says
`RFLD`, the published feature layer serves `IFLD`, and the mismatch surfaces as an HTTP 400 rather than an
empty result. **Rule:** read field names from the service, never from the vendor's data dictionary. →
§3 *Field semantics*.

**G10 — `returnDistinctValues` and `resultRecordCount` can be silently capped at `maxRecordCount` with no
`exceededTransferLimit`** (T2). **Rule:** treat any distinct-value count that lands exactly on
`maxRecordCount` as *"at least N"*, and page. → §2 *Counting and paging*.

**G11 — the choice of published vintage can move more value than the choice of model** (T11): 6.08 % of
California's published building value changes wildfire classification between two live, current-looking
CAL FIRE surfaces, and the movement is **not** one-directional. **Rule:** bind by endpoint, never by title;
put the vintage on screen; and when two vintages are both live, say which one the figure used. →
§5 *Services and hosts*.

**G12 — an ordinal hazard class has no return period, and no chart may give it one** (T10, T14). Wildfire
FHSZ is an ordinal class; flood publishes 1 % / 0.2 %; seismic publishes 10 %-in-50 and 2 %-in-50; and the
scenario substrate serves RCP, not SSP. **Rule:** a single "severity" or "scenario" control spanning perils
that publish on different axes is fabricating the series that has none. → §3 *Field semantics*.

**G13 — one publisher can serve several live releases of the same dataset side by side, and the one an app
binds to by default is the undated one** (T22). FEMA publishes four National Risk Index census-tract feature
services from one AGOL account, all modified within two days of each other. California `SUM(EAL_VALT)`:
**30.45 bn** (current, undated title) · **16.34 bn** (March 2023) · **7.02 bn** (November 2021) USD/yr —
**4.34× apart** — on 8,036 vs 9,106 tracts, because both the model **and** the tract register moved. Every
one of the four has an **empty `copyrightText` and an empty `description`**; the release appears only in the
AGOL item *title*, and on the current one not at all. **Rule:** a figure is reproducible only if its
descriptor pins the **release**, not the dataset — print the release on screen and in every export, and
treat an undated service title as a defect rather than a default. **This is the largest measured
reproducibility gap in the catalogue: a vintage choice that moves a headline financial figure by 334 %,
against the 6.08 % that G11 records for a hazard classification.** → §5 *Services and hosts*.

**G14 — a field name can be a property of the release rather than of the dataset, and the mismatch surfaces
as HTTP 400** (T23). `RFLD_*` (riverine flood) exists on three FEMA NRI releases and on **none** of the
fourth, which serves `IFLD_*` instead. G9 recorded this as *documentation disagrees with the service*; the
sharper truth is that **the documentation was right for three releases and is wrong for the fourth**, so
working code breaks the moment it is repointed at a sibling service by the same publisher. **Rule:** never
carry a field list across a release boundary; read field names from the service you are bound to on every
build, and fail loudly when a name disappears rather than falling back to a sibling. → §3 *Field semantics*.

**G15 — a service's `objectIdField` can differ between two reads of the same URL, and between releases of
the same dataset** (T24). The FEMA NRI current layer document reported `"objectIdField": null` on 2026-08-18
and `"OBJECTID"` on 2026-08-30 — same URL, twelve days, no reissue — while `returnIdsOnly` reported
`OBJECTID` on both. A sibling release reports `FID` and carries **no `OBJECTID` column at all**, so
`count(OBJECTID)` returns *"Invalid field"* there and succeeds on the other three. The same read also found
`exceededTransferLimit` **absent** on 2026-08-18 and **present** on 2026-08-30 for identical truncating
queries. **Rule:** the OID and the truncation flag are **per-read, per-release** facts, not dataset facts —
read the OID from `returnIdsOnly` on every build, and never let a guard depend on the presence *or* the
absence of `exceededTransferLimit`; depend on the count landing exactly on `maxRecordCount`.
→ §1 *Identity* and §2 *Counting and paging*.

**G16 — a citation can resolve, return 200, carry the right title, and not contain the sentence it was cited
for** (T25). The IFRS S2 standard's own landing page carries the title, the objective and the effective date;
the words `resilience` and `scenario` appear **zero times** on it. The requirement — that an entity disclose
its assessment of climate resilience, informed by climate-related scenario analysis — lives on a
supporting-materials page one level away. A build step that re-verifies *"the standard's text against the
standard's page"* passes while verifying none of the quoted sentence. **Rule:** store the **quoted string,
the URL that carries it, and the read date** as one object, and assert the string is present at that URL —
failing when it is **absent**, not only when it differs. A status code plus a domain is not a verification.
This is the document-side twin of the soft-404 family in G8. → §5 *Services and hosts*.

---

## 8. Sources

*Every entry carries what was actually read and when. Where a page refused automated reading, that is stated
in the line rather than papered over. Data endpoints were probed **2026-08-18** and **re-probed in full on
2026-08-30**; the standards, regulator and market reads below are from the **2026-08-30** pass unless dated
otherwise.*

**The obligations the pack is written against**

- **IFRS S2 *Climate-related Disclosures*** — IFRS Foundation. Effective for annual reporting periods
  beginning on or after **1 January 2024**, earlier application permitted provided IFRS S1 is applied with
  it. Stated objective: to require an entity to disclose information about its climate-related risks and
  opportunities that is useful to users of general purpose financial reports.
  https://www.ifrs.org/issued-standards/ifrs-sustainability-standards-navigator/ifrs-s2-climate-related-disclosures/
  — read 2026-08-18 and 2026-08-30 (HTTP 200, 112,965 bytes, byte-identical).
  ⚠ **This page does not carry the requirement this pack is written against** — `resilience` and `scenario`
  appear zero times on it (§4 T25). Cite it for the objective and the effective date only.
- **IFRS S2 supporting material — *Webcast: Climate resilience and climate-related scenario analysis
  requirements in IFRS S2*** (Veronika Pountcheva, ISSB member; Tim Kasim, ISSB technical staff). **This is
  the page that carries the requirement**, and the one the pack quotes: IFRS S2 "requires an entity to
  disclose information about its assessment of its climate resilience and that the entity uses
  climate-related scenario analysis to inform that assessment," so that investors can "understand the
  resilience of an entity's strategy and business model to climate-related changes, developments and
  uncertainties," with "proportionality mechanisms that enable entities to select an approach to scenario
  analysis that is commensurate with their circumstances."
  https://www.ifrs.org/supporting-implementation/supporting-materials-for-ifrs-sustainability-disclosure-standards/ifrs-s2/webcast-climate-resilience-scenario-analysis/
  — read 2026-08-30 (HTTP 200, 106,069 bytes).
- **ISSB targeted amendments, December 2025** — address **greenhouse-gas-emissions disclosures only**,
  reducing duplication and transition cost. **The resilience and scenario-analysis legs this app serves were
  not touched.** Recorded because a stability check on the standard is part of the product's warrant.
- **California SB 261, the Climate-Related Financial Risk Act** — biennial climate-related financial risk
  report for companies with over **$500 million** annual revenue doing business in California. Status as read
  **2026-08-30**: statutory first deadline was **1 January 2026**; the **Ninth Circuit enjoined enforcement on
  18 November 2025** while **declining** to enjoin the companion SB 253; CARB opened the docket for voluntary
  submission; **oral argument was heard 9 January 2026** and **no merits decision was found**. **New since the
  previous pass, and it is the material development:** on **26 February 2026 CARB adopted its initial
  regulations implementing SB 253 and SB 261**, and those regulations specify that an SB 261 risk assessment
  must align with one of several frameworks **including the TCFD final report (June 2017) and IFRS S2** —
  so the regulator has named this app's two standards in adopted regulation while the clock on the statute is
  stopped. Separately CARB **extended the SB 253 first-year deadline from 10 August to 10 November 2026**
  (announced 24 June 2026; proposed regulatory modifications released 27 July 2026).
  https://www.gtlaw.com/en/insights/2026/3/carb-adopts-initial-climate-disclosure-reporting-regulations-to-implement-sb-253-and-sb-261 ·
  https://www.sullcrom.com/insights/memo/2026/March/California-Air-Resources-Board-Approves-Initial-Regulations-SB-253-SB-261 ·
  https://www.whitecase.com/insight-alert/california-climate-disclosure-laws-ninth-circuit-hears-oral-argument-no-ruling-yet ·
  https://www.whitecase.com/insight-alert/california-climate-disclosure-laws-ninth-circuit-temporarily-halts-sb-261-and-carb ·
  https://corpgov.law.harvard.edu/2025/12/03/california-climate-disclosure-law-sb-261-implementation-halted-ninth-circuit-grants-injunction-pending-appeal/ ·
  https://www.pillsburylaw.com/en/news-and-insights/ninth-circuit-challenge-california-climate-disclosures.html ·
  CARB docket: https://ww2.arb.ca.gov/public-comments/climate-related-financial-risk-reports-sb-261-docket
  — all read 2026-08-30.
  **Design consequence, restated:** the mandate is **live but paused, and being written anyway**. This app is
  not a compliance or filing tool, tracks no statutory deadline, and never styles its output as a submission.
  An SB 261 report is **public**; the board pack this app assembles is **internal**. The two are never blurred.
- **ISSA 5000 *General Requirements for Sustainability Assurance Engagements*** — IAASB. Effective for
  assurance engagements on sustainability information reported for periods beginning on or after
  **15 December 2026** — roughly fifteen weeks from this reading — early application permitted and
  encouraged. Estimates and **forward-looking information** must "be supported by evidence and based on
  proper methods, assumptions and management intentions"; the practitioner **considers materiality for
  qualitative disclosures** and must consider **inaccurate narrative disclosure** in assessing material
  misstatement. **This is the clock behind the number.**
  https://www.iaasb.org/consultations-projects/issa-5000-adoption-and-implementation ·
  final pronouncement (PDF): https://ifacweb.blob.core.windows.net/publicfiles/2025-01/IAASB-International-Standard-on-Sustainability-Assurance-ISSA-5000.pdf ·
  https://assets.kpmg.com/content/dam/kpmgsites/cn/pdf/en/2025/05/enhanced-sustainability-assurance.pdf.coredownload.inline.pdf ·
  https://www.protiviti.com/us-en/blogs/issa-5000-sustainability-reporting
  — read 2026-08-30.

**Evidence that the failure is real, dated and sized**

- **FRC — *Thematic Review: Climate-related Financial Disclosures by AIM and Large Private Companies*,
  21 January 2025**, twenty companies across a variety of industries. The FRC "were critical of the generic
  disclosures provided by some companies and noted that **several companies didn't provide an analysis at
  all**" — no scenario analysis of the resilience of the business model and strategy, despite the
  requirement; others gave disclosures "not sufficiently company specific"; governance disclosures were
  "unstructured and spread throughout the annual reports."
  https://media.frc.org.uk/documents/Climate-related_Financial_Disclosures_by_AIM_and_Large_Private_Companies.pdf
  (date and sample size confirmed at https://www.burges-salmon.com/articles/102jzda/frc-thematic-review-on-climate-related-financial-disclosures-by-aim-and-large-pri/)
  — read 2026-08-30. **This is a dated, sized, regulator-published measurement of exactly the defect this app
  counts.**
- **FRC — thematic review of climate-related metrics and targets disclosures** — boilerplate "considered"
  language giving "little insight on impacts," and "explanations of how climate targets affect financial
  statements still need improvement": the missing link between a climate claim and any quantified impact.
  https://www.frc.org.uk/news-and-events/news/2023/07/frc-thematic-review-examines-quality-of-climate-related-metrics-and-targets-disclosures/
- **ESMA — greenwashing carried into the 2026–2028 supervisory priorities**, with a report on greenwashing
  risk in the sustainable investment fund market planned for **Q2 2026**; market participants "should avoid
  vague sustainability language, exaggerated claims, or aspirational language unsupported by documented
  processes."
  https://www.ropesgray.com/en/insights/viewpoints/102k049/esma-2026-2028-tackling-greenwashing-remains-key-priority
  (⚠ **HTTP 403** to direct fetch; read via indexed page text and corroborated against ESMA's own materials) ·
  https://www.esma.europa.eu/esmas-activities/sustainable-finance
- **European Supervisory Authorities — final report on greenwashing, June 2024.** Greenwashing is a practice
  whereby "sustainability-related statements, declarations, actions, or communications **do not clearly and
  fairly reflect the underlying sustainability profile** of an entity, a financial product, or financial
  services." **Read literally, the supervisory definition of greenwashing is the gap this app makes
  countable.**
  https://www.esma.europa.eu/sites/default/files/2024-06/ESMA36-287652198-2699_Final_Report_on_Greenwashing.pdf
- **ESMA — final report on the 2023-2024 Common Supervisory Action on sustainability**, 30 June 2025 —
  claims must be free of "omission, cherry-picking and vagueness."
  https://www.esma.europa.eu/sites/default/files/2025-06/ESMA34-1592494965-764_Final_Report_on_2023-2024_CSA_on_sustainability.pdf
- **PwC 2023 Global Investor Survey** (345 investors and analysts) — **94 % believe corporate reporting on
  sustainability performance contains unsupported claims**, up from 87 % the prior year; 15 % "to a very
  large extent," 79 % at moderate or greater extent. A search on 2026-08-30 for a 2025 or 2026 successor
  found none, **so this remains the standing figure and must always be cited with its year.**
  https://www.pwc.com/gx/en/news-room/press-releases/2023/pwc-2023-global-investor-survey.html ·
  https://www.esgtoday.com/94-of-investors-say-corporate-sustainability-reporting-contains-unsupported-claims-pwc/

**The market — what actually ships, and where it stops (all page-read 2026-08-30 unless flagged)**

*Hazard and risk-data vendors — they produce figures and hand them over.*

- **Climate X** — *Spectra*: asset-level physical risk over "2bn+ assets," "11 hazards … at address-level
  precision," "IPCC CMIP6 SSPs, CMIP5 RCPs and NGFS pathways across 2030, 2040 and 2050 horizons,"
  "ISSA 5000 assurance-ready methodology," and "one asset-level data spine serves SB 261, IFRS S2, ESRS E1
  and TCFD-aligned filings." **The closest thing to a competitor, and it stops short of the product:** it is
  explicitly a *data spine feeding* filings; neither its IFRS S2 page nor its SB 261 page names a
  report-authoring surface, a narrative, a board pack, or any binding between a sentence and a figure.
- **XDI** — the *Climate Risk Hub*: on-demand physical climate risk analysis, three risk-rating bands,
  eleven hazards, four scenarios, five-year steps to 2100, 5 m × 5 m resolution. Corporate deliverables are a
  slide deck, a presentation-ready PDF and a CSV "easily embedded into wider company reporting" — **the
  figure leaves the analytical system as a picture, severed from its query, scenario and vintage.**
  ⚠ **Verification limitation:** `xdi.systems/corporates` now **302-redirects to
  `archive.xdi.systems/corporates`**, which returned **HTTP 503**; the corporate-deliverables wording is
  carried from the prior reading, not re-read.
- **Jupiter Intelligence** — *ClimateScore Global* (22.3 billion locations, 22k+ metrics per location, a
  "financial translation layer"), plus a **Compliance Hub** with "structured outputs for ESRS-E1 reporting"
  and a **CSRD Module** offering "CSRD-ready reports." **The roster's nearest approach to document
  generation** — but generated from the analytics outward against a fixed framework's requirements, and its
  auditability claim is auditability of the **model** ("trace every assumption"), not of the **document**.
- **Moody's (incl. RMS)** — *PortfolioStudio™*; frameworks named TCFD, ISSB, CSRD, PCAF, ORSA, SFDR.
  "Risk disclosure and regulatory reporting" appears as a **workflow context**, with no disclosure-document
  assembly, narrative surface or claim-to-figure binding named.
- **Cape Analytics** (Moody's) — property intelligence from computer vision and geospatial imagery.
  **Roster correction:** Moody's announced the acquisition 13 January 2025, closed Q1 2025; Cape now sits
  inside Moody's Intelligent Risk Platform and `capeanalytics.com` no longer resolves independently.
  **Out of contest** — no disclosure surface.
- **HazardHub** (Guidewire) — property peril scores for underwriting via API. **Out of contest**, and
  instructive only in that even here the vendor ships the score *with* its supporting information.
- **ZestyAI** — peril models with "regulatory approval" that means **insurance rate filings** before a state
  insurance department, which "does not automatically transfer to other states." **Out of contest.**
- **Geoneon — Climate Risk Reporting Solution**, listed in Esri's partner directory: "an innovative
  geospatial approach that enables finance teams, auditors, asset managers, and regulatory bodies to
  comprehend and incorporate climate risk insights into their financial reporting processes." **The nearest
  neighbour this app has on our own side of the fence — and it stops at "easier incorporation."** Nothing
  authors a narrative, assembles a document, or binds a sentence to a figure.
  https://www.esri.com/partners/geoneon-a2T5x000007dlXsEAI/climate-risk-reporti-a2d5x000005VsisAAC
  (⚠ **HTTP 404** to direct fetch; read via indexed page text) · https://www.geoneon.com/ ·
  https://www.esri.com/en-us/about/climate-action/overview/climate-risk-finance-insurance
- **FFIEC / CRA tooling (GeoDataVision)** — CRA assessment-area maps, performance-evaluation reports,
  "comprehensive and in-depth CRA packages." **Out of contest on mandate** (CRA 12 CFR 25, not IFRS S2) — but
  it is the one benchmark that genuinely assembles an evidence package for an examiner, and its shape is a
  **completeness package against a fixed external list**, which is precisely the shape §2.8 forbids here.
- **Kalibrate** — location intelligence and retail analytics; the page carries **no** ESG, sustainability,
  disclosure or governance content. **Out of contest.**
- **Buxton** — **roster correction:** `buxtonco.com` **301-redirects to
  `audiense.com/products/audiense-in-person/`**; the platform "is now part of Audiense." Trade areas, site
  scoring, foot traffic. **Out of contest**, and to be recorded as *Buxton (now part of Audiense)*.

*Disclosure-management and report-production — they govern the document, and they link numbers that exist.*

- **Workiva** — the disclosure-management platform whose territory this app actually overlaps, and **the
  single most important competitive entry**. Published positioning: integrates financial, ESG and audit/risk
  reporting; "automatically links data across reports from various sources"; "captures change history with a
  complete audit trail for assurance"; version control, approval workflow, permissions, iXBRL tagging, such
  that auditors can "trace any disclosed figure from the report back through the approval workflow to the
  source data entry." **Where it bites, and where it does not:** linking binds *a number that exists* to *the
  places it appears*. **A sentence with no number has nothing to link, produces no tag, breaks no
  reconciliation and trips no anomaly — it is structurally invisible to a linking engine.** That seam is
  where this app works.
  ⚠ **Honest limitation, second consecutive pass:** `workiva.com` returned **HTTP 403** to every direct fetch
  (`/solutions/esg-reporting` and the support-centre sustainability-reporting article), so this entry rests
  on Workiva's own **indexed page text** rather than a browser read. **Direct page-verification of Workiva
  remains owed to the record.**
- **The disclosure-management category** — now describes itself as bringing "reporting data, narrative,
  evidence and responsibilities into a centralised and governed environment" and "connecting numbers,
  explanations, and approval evidence," with buyer-side criteria explicitly including **"Source Data Linking
  and Refresh Control"** and **"Collaborative Narrative Authoring."** **This is the category reaching toward
  narrative** — and it does not close the seam: every mechanism listed is anchored on an approved figure and
  traces *forward* from it; none counts, flags or names a narrative statement with **no** number behind it.
  https://www.wolterskluwer.com/en/expert-insights/integrated-narrative-reporting
  (⚠ **HTTP 403** to direct fetch; read via indexed page text) ·
  https://insightsoftware.com/certent/disclosure-management-software/ ·
  https://expertinsights.com/compliance/the-top-disclosure-management-software
- **CtrlPrint** — annual and sustainability report **production**. *TrackChanges* "records every single
  keystroke, acting as a neutral record of truth," giving "a comprehensive audit trail for the narrative";
  role-based section locking; ESRS taxonomy tagging; and new this pass an **AI-powered Change Summary**
  generating "a narrative summary of material changes between two versions of a report." **Same blind spot,
  one layer richer: it governs *what changed*, never *what is unsupported*.**
  https://ctrlprint.com/ · https://ctrlprint.com/trackchanges/

*Board-writing and board management — they critique the prose.*

- **Board Intelligence — *Lucia*** — "live feedback and real-time prompts that encourage your team to think
  more critically as they compile their reports," auto-summarization, Tableau/PowerBI integrations linking
  dashboards into papers. Read directly, the page makes **no claim to verify statements against underlying
  data, to check whether a claim is evidence-backed, or to count anything.**
  https://www.boardintelligence.com/en-us/lucia
- **Diligent** — *Smart Book Summary* ("concise, cross-referenced takeaways") and *Smart Legal Scanner*
  (analyses board-pack content in real time, "identifying potential risks, inconsistencies, and missing
  regulatory references"); field commentary notes AI flagging "positivity bias."
  https://www.diligent.com/resources/blog/ai-board-pack-preparation (21 March 2025)
- **The finding that matters:** the board-writing world now ships live critics for **style**, for **legal
  completeness**, and for **tone**. **Nobody ships a live critic for *evidence*.**

*Greenwashing detection and anti-greenwashing tooling — they read finished text, after the fact.*

- **Detecting Greenwashing: A Natural Language Processing Literature Survey** — finds that several proxy
  tasks "now achieve near perfect performance," but that **"no dataset of verified greenwashing cases
  currently exists"** and "most studies evaluate proxy tasks rather than greenwashing, leaving the field
  without empirical foundations for end-to-end detection." These systems read **text**, identify **linguistic
  patterns**, cannot verify a claim against underlying performance data, and operate on the **published**
  report. https://arxiv.org/html/2502.07541v2
- **EvidenceLens: A Claim-Evidence Matrix for Auditing Financial Question Answering** (24 June 2026) — maps
  claims to supporting evidence sources, motivated by models that "frequently generate responses containing
  unsupported claims and misleading statements." **Audits already-written outputs, in the financial-QA
  domain, over text.** https://arxiv.org/pdf/2606.23724
- **"Anti Greenwashing Compliance Tools" market** — now published as a forecast category, described as "the
  massive transition from spreadsheets to AI-driven verification engines."
  https://www.futuremarketinsights.com/reports/anti-greenwashing-compliance-tools-market
- **What this changes, and it is a wording change rather than a design change (§1, §2.8).** It is no longer
  honest to say the idea is unthought-of. It **is** honest, and better evidenced than before, to say that
  every shipped and published approach is **textual, model-based, post-hoc and applied to a finished
  document**, and that the research field reports it has no ground truth. This app's mechanism is the
  opposite on all four axes: **structural, at composition time, over live geospatial figure descriptors,
  inside the perimeter.** That is a narrower claim and a stronger one, because it does not depend on beating
  anybody's model — and §2.8 makes the matching refusal binding on the build.

**Data sources bound or cited by the build (probed 2026-08-18, re-probed in full 2026-08-30 — §4)**

- **FEMA National Risk Index, census tracts — current release** —
  https://services.arcgis.com/XG15cJAlne2vxtgt/arcgis/rest/services/National_Risk_Index_Census_Tracts/FeatureServer/0
  · AGOL item modified 2025-12-18 · public domain, Federal Emergency Management Agency ·
  `SUM(EAL_VALT)` for `STATEABBRV='CA'` = **30,446,966,827.95 USD/yr** over 9,106 tracts, identical on both
  reads (`serverGen` 187760764 unchanged).
  ⚠ **Three dated sibling releases are live from the same account and give different answers** (§4 T22):
  `.../National_Risk_Index_Census_Tracts_(March_2023)/FeatureServer/0` (**16,344,919,094.90**),
  `.../NRI_CensusTracts_Prod_v1181_view/FeatureServer/0` (November 2021, **7,022,567,832.48**, 8,036 tracts),
  `.../NRI_CensusTracts_v117/FeatureServer/0` (October 2020, 8,036 tracts, OID is `FID`). **Cite the release,
  never the dataset.**
- **California Geological Survey, Map Sheet 48 — Annualized Earthquake Loss by County** —
  https://gis.conservation.ca.gov/server/rest/services/CGS/MS48_AEL_2023/FeatureServer/0 ·
  `SUM(AEL)` for California = **9,614,543,798.00 USD/yr** over 58 counties, identical on both reads ·
  **no retrievable vintage** (§4 T4: empty `copyrightText`, empty `description`, no date field).
- **CAL FIRE Fire Hazard Severity Zones, Local Responsibility Area** —
  https://services1.arcgis.com/jUJYIo9tSA7EHvfZ/arcgis/rest/services/FHSALRA25_v1_All/FeatureServer/0 ·
  **map dated 2025-03-24**, stated in the layer's own `description` — **the only lane of the seven whose
  publisher states its vintage in a field an app can read** · 9,752 polygons in four classes, identical on
  both reads · note the FHS-**A** / FHS-**Z** URL misspelling (§4 T7) and `sr` 3310 (§4 T9).
- **US Census Bureau TIGERweb ACS2022** — counties
  https://tigerweb.geo.census.gov/arcgis/rest/services/TIGERweb/tigerWMS_ACS2022/MapServer/78 (58 rows) ·
  tracts `.../MapServer/6` (9,129 rows) · **"January 1, 2022 vintage"**, stated in each layer's
  `description` · public domain. Bulk: https://www2.census.gov/geo/tiger/TIGER2022/
- **Cal-Adapt classic LOCA rasters (California Energy Commission)** —
  https://api.cal-adapt.org/api/rstores/tasmax_year_ens32avg_rcp85_2050/ · production **2016-04-02**
  (filename only, §4 T15) · **CMIP5 / LOCA / RCP 8.5 — not an SSP** (§4 T14) · payload byte-identical on both
  reads · **licence page not retrievable** — every unknown path soft-404s to `/404.html` under HTTP 200, and
  the 404 body itself changed size between reads (§4 T17).
- **NGFS Scenarios Portal, Data & Resources** — https://www.ngfs.net/ngfs-scenarios-portal/data-resources/ ·
  carries the Phase V physical-risk **retraction notice** naming **Kotz et al. (2024)**, retracted from
  **Nature**, with the next long-term release "to be published end of 2026" · reachable **only through a 301**
  (§4 T18, T19). **Cited, not bound.**
- **NGFS-IIASA Scenario Explorer** — https://data.ene.iiasa.ac.at/ngfs · **no anonymous API** — `api/`,
  `api/applications`, `api/runs/` all 404, and the root itself now answers **301** where it answered 200 on
  the first pass. **Disqualified; the lane ships empty with its citation.** **Cited, not bound.**

**Where the shared data record lives.** Feed rows for every source above are recorded in
`.private/data_sources/data_sources_ca.md` (California-operated) and
`.private/data_sources/data_sources_national.md` (national scope).

**Published brief** — https://tabaqat.net/solutions/financial-services, category page, read 2026-08-13.
(No per-solution page yet; the solution slug returns 404.)

**Library documentation used to build this** — `recipes/README.md` (the recipe contract),
`recipes/COMPONENT-MANIFEST.md` (component config; §10 the freestyle charter),
`strata/docs/guide/app-design.md`, `strata/docs/guide/building-apps.md` §7 (the build gate),
`strata/docs/how-to/find-and-verify-data.md` §2 (the seven-step probe),
`strata/docs/troubleshooting.md` (the trap catalogue §7 feeds).

**Verifications still owed to the record.** **Workiva** blocked direct fetching for a second consecutive pass
(HTTP 403) and needs a browser read. **XDI's** corporate-deliverables page redirects to an archive host that
returned HTTP 503, so those quotes are carried rather than re-read. **Esri's Geoneon partner page** returned
HTTP 404 to direct fetch and was read through indexed page text. **Wolters Kluwer** and **Ropes & Gray**
returned HTTP 403 and were read the same way. None of the five is load-bearing for the design; all five are
load-bearing for a customer-facing competitive claim, and should be settled before one is made.
