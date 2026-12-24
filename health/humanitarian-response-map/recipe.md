# Recipe — Humanitarian Response Map (Health & Community)

> **State: RESEARCHED — buildable.** §§1–5 complete; every endpoint in §4 was probed and carries its
> **literal response**; traps are numbered `T1…T24`. Probed 2026-08-25.

**Template:** **`scoreboard` — Extent Scoreboard.** **BINDING.** Full-bleed map under a bold **stat strip**
of huge numerals; **every pan and zoom recomputes**; sector chips filter. Headerless and light. **The strip
recomputes on a change of map extent and on nothing else** — it must not drift into an unattended,
self-refreshing wall. The template fixes the *shape*; §2 supplies the signature loop, the theme, and the
number that is new. §2 writes the skeleton out in full, so no reader of this file needs to look the
template id up anywhere.

**Published brief** — verbatim from the public solution catalogue, read 2026-08-23:

> **Humanitarian Response Map** · خريطة الاستجابة الإنسانية · Status: **Soon**
> EN: "Aid distribution, needs and coverage in a crisis"
> AR: "توزيع المساعدات والاحتياجات والتغطية أثناء الأزمة."
> Standard: **IASC / HDX conventions**

*The brief is quoted as published, in both languages. **The application ships English only** — one
language, LTR throughout, no language switcher and no bilingual labels (§0.3).*

---

## 0. Purpose — **RULED 2026-08-23**

> **In this response, which sector × place cells has nobody covered — measured against counted need rather
> than against delivery totals?**

**The decision it drives.** Where the next distribution goes, and which cluster to fund. The distinguishing
frame is **3W — who does what where** — an inter-agency convention no sibling uses.

**The buyer of record — RULED: PUBLIC / NGO.** A response coordinator or a cluster lead.

**The unit of answer — RULED.** An **uncovered sector × place cell**. The protagonist is an **absence**,
not an event and not a delivery total.

**The number that is new.** **Coverage by sector against counted need**, recomputed for whatever extent is
on screen, with **the gap named rather than the delivery total celebrated**.

**Why it survives the cross-category collision.** An adjacent product family owns two live,
incident-clocked products: one anchored on **incident geometry** (the self-assembling incident picture) and
one on **feed freshness** (the unattended watch wall). This app is anchored on **coverage by sector**, and
its finding is that *nobody is covering this cell* — an assistance-and-actors frame neither of them
carries. **It is not a common operating picture with a health skin.**

**Why it survives against the funder narrative.** The axis is **operational-now** versus
**retrospective-for-funders**, and each is held to it. Concretely: **this app ships no year-over-year
comparison panel and no narrative sections.** *The losing option, named: one non-profit app covering both* —
rejected because the two are read at opposite ends of a funding cycle, by people who never meet.

**The condition this solution carried, and how it came out.** It survived **conditionally**: its entire
headline lane was unprobed, and its real theatre is not the category's verified market. Both obligations
were discharged in §1 — the market mismatch is stated plainly (§1.i) and the substrate check is recorded as
a **finding** rather than acted on as a market switch. §4 then probed the lane against live endpoints and
found it real, standardised and openly licensed. **The condition is met and the solution stands.**

**The data ruling that shaped the design.** Had no published 3W registry proved probeable, the activity lane
could **not** have been generated: an activity has to be *placed*, and placing it is derivation from
geometry, which the synthetic-lane conditions forbid — it would have rendered **EMPTY with its citation**.
The lane probed clean, so **nothing in this application is generated**. And a source that needs a key, or
that can only be queried live from outside the customer's network, **disqualifies itself for the deployed
product**: §4 finds exactly one such source and says so rather than working around it (T23).

---

## 0.1 Sibling devices this app may not reuse — **RULED 2026-08-23**

*Every boundary below is stated in full, as standalone prose, in §1.1 — a reader of this file can never open
the document that would explain a cross-reference, so nothing here is cited rather than said. This table is
only the index into it.*

| Sibling | The device it owns | What that forbids here |
|---|---|---|
| **A shipped sibling in this category** | the draggable **coverage curve** (a cumulative population distribution with the governing rule drawn on it and moved by hand), the **"who's outside" cohort list**, the **closure page** (remove a facility, read before / after / who moves), the **hearing packet** (a printable evidence document generated from live state), **population-anchored origins** | none of these may be reused, in any skin, at any scale. No draggable threshold on a distribution · no "how many people are beyond X" curve · no named cohort-of-the-excluded as the signature list · no re-answering "what does closing this unit do to the drive" · no hearing-style evidence packet as the centrepiece |
| **an adjacent product family — the incident common operating picture** | an **incident rail**, a **self-assembling incident picture**, **live freshness badges**, a **verified update feed**, a **generated situation report**, an **operational-period replay** | **none of these, in any skin.** This app is anchored on coverage by sector, never on an incident |
| **an adjacent product family — the unattended watch wall** | **per-feed freshness dots**, an **unattended self-rotating** view cycle, an **anomaly interrupt** | **none of these.** The stat strip recomputes on a change of map extent and on nothing else. No rotation, no freshness dot, no escalation break-in |
| the **surge screen** | health-sector capability under a chosen scenario, on a planning clock | do not build an indicator board of health-sector capacity |
| the **funder narrative** | the retrospective, funder-facing story of what changed | **this app is operational now.** It never tells a year-in-review story, and it ships no narrative sections |

---

## 0.2 Data — the lanes, and what became of each

Every lane is **probed, with its literal response, in §4**; role, authority, URL, fields, vintage and trap
per layer are in §3. **Nothing here is generated.**

| Lane | Source | Outcome |
|---|---|---|
| Reported operational presence (3W) | OCHA, standardised per sector × admin unit over p-codes | **BOUND** — §4 T1–T12 |
| People in need, by sector (PiN) | OCHA Humanitarian Programme Cycle, standardised over the same p-codes | **BOUND** — §4 T13–T18 |
| Administrative geography + p-codes (COD-AB) | OCHA Field Information Services Section | **BOUND** — §4 T19–T22 |
| Health-facility register | healthsites.io | **DISQUALIFIED** — API key required, §4 T23 |
| The classic COD ArcGIS service host | `codgis.itos.uga.edu` | **DEAD** — does not resolve, §4 T24 |

---

## 0.3 The language question — **RULED 2026-08-23: ENGLISH ONLY. The exception is REFUSED.**

**Binding for this application and for every sibling in its set: English only.** No `lang-switch` widget, no
`I18nProvider` Arabic locale, no RTL mirroring, no bilingual field aliases and no bilingual popup or legend
labels; **LTR throughout**, and every label, alias, KPI caption, chip, export header and PDF string is
English. §2's capability sweep carries the row **i18n / bilingual — deliberately not used: English-only
product decision**, because a design method that requires a stated reason for every capability left out
turns an omitted row into an apparent oversight.

**Why the exception was refused here, given this is the one solution with a real argument.** The exception
costs an RTL layout pass, a locale table and a doubled §6, and it buys nothing checkable: it demonstrates a
capability against content whose audience this recipe cannot verify, in the one solution whose market claim
is already the weakest in the set, with eight siblings then reading as inconsistent beside it for a feature
no reviewer of the build can exercise. The published Arabic solution name is **positioning**; it does not
enter this recipe, the app, a field alias, a popup label, or a presentation.

**One consequence that bites in this build, and it is not theoretical.** The administrative-boundary source
ships Dari and Pashto name columns beside the English ones (§4 T21). The app binds **`adm2_name`** — the
column whose sibling `lang` field reads `en` — and never `adm2_name1`. A build that binds the localised
column produces an application that is neither English nor properly bilingual, which is worse than either.

---

## 0.4 The boundaries this design is built inside — **stated in full, as rules**

*Written out here rather than cited, because a reader of this recipe cannot open anything else. §6 asserts
each of these against the running application.*

**PHI and person-level data**

- **Never patient-level or person-level data**, under any framing — not de-identified, not sampled, not
  "just for the demo", not "only for the template". PHI stays inside the customer's perimeter, always, and
  there is no framing under which this relaxes. This application carries no beneficiary row, no
  unique-person count and no case-management surface, and the 5W *"for Whom"* lane is out of scope
  **permanently**, not pending a data source.
- **Small-number suppression is designed, not footnoted.** A suppressed cell says **"suppressed"** on screen
  **and in every export**. A blank cell that a reader will read as zero is a disclosure defect.
- **No disaggregation by population category.** The needs lane carries a free-text category field mixing
  gender, age, disability and population group; slicing thin cells by it is demographically-identifiable-
  information slicing, and the app does not offer it. §4 T16 shows what that field actually contains.
- **No organisation league table.** The app counts **distinct reporting organisations in a cell**. It never
  ranks, scores, profiles or trends a named organisation — an organisation's presence in a contested area is
  a security fact about its staff.

**Estimates, absence, truncation**

- **A model-based estimate carries its interval**, and a geography the model does not cover renders **"no
  estimate"**, never `0`. Zero is a measurement; absence is not.
- **"Not reported" is its own state**, visually and textually distinct from a counted zero — the actor-lane
  analogue of the same rule. **"No reporting actor" is not "no actor."** It is the absence of a report, and
  the app says that, in those words, on screen and in every export.
- **A withheld lane reads "withheld"**, never zero. The single failure this product cannot survive is
  painting a withheld cell as an uncovered one.
- **Never truncate silently.** A cap says what it measured and offers to measure the rest — *"+N more"*,
  *"capped, not complete"*, *"measured 200 of 364"*.
- **Nothing is generated.** A lane with no source renders **EMPTY with its citation**, and every cap says so
  on screen. The proprietary-lane exemption is not exercised anywhere in this application.

**What the app is, and is not**

- **A geographic screen, never a certification.** Not a network-adequacy determination, not a provider
  directory, not an appointment-availability or wait-time measure, not a legal determination, and not a
  measure of adequacy, quality, sufficiency, effectiveness or assistance received. **Every screen and every
  export says so.**
- **Analytics only — read-only throughout.** No write path, no per-feature edit, no propose-only queue, no
  triage surface. The app runs identically on Strata Serve and on ArcGIS **because it never writes to
  either**.
- **On-prem behind the perimeter.** No keyed provider, and no external call the app cannot make from inside
  a health or humanitarian organisation's network. **Near-real-time is by refresh, never by streaming** —
  and this build does not even refresh: it reads a **dated snapshot** and prints the retrieval date beside
  every number.
- **No travel axis anywhere** — no ring, no isochrone, no drive-time coverage figure. There is therefore no
  routing engine to name and no *"car assumed"* caveat to carry. The rule still stands and is stated so it
  cannot be quietly dropped by a later change: **a travel-time claim names its routing engine and where it
  runs**, and inside a customer perimeter that engine is a **self-hosted OSRM or Valhalla named in this
  recipe**; with no engine named the ring is a **labelled straight-line buffer**, on screen and in every
  export, and the recipe says what the simplification costs; and every travel number carries *"car assumed"*
  until a vehicle-availability variable is wired and probed. **This application makes no travel claim at
  all**, for the two independent reasons set out in §1.1.
- **English only**, LTR (§0.3).


---

## 1. Study — **WRITTEN 2026-08-25 (Step 3a).**

### 1.a What was read, and what was only looked at

**Page-verified benchmarks and frameworks** (read 2026-08-25; a row that could not be read says so):

| Read | What it is | What it settled |
|---|---|---|
| [OCHA IM Toolbox — *Who does What Where (3W)*](https://humanitarian.atlassian.net/wiki/spaces/imtoolbox/pages/214499412) | The convention's own operational guidance | The publisher's own claim for the device: a 3W "can help identify potential partners, give a very rough understanding of an on-going response, and **superficially** identify potential overlaps or gaps in response" |
| [Global Health Cluster — *Health Cluster 3/4W Tool*](https://healthcluster.who.int/docs/librariesprovider16/meeting-reports/3w-4w-tool4747fa5e-256a-4ae5-89eb-37960d278ae4.pdf) (17 pp., read in full) | The **health sector's own published framework** for this exact matrix, part of WHO's Public Health Information Services | The field list, the admin-level rule, and the counting rules — including the sentence that decides this app's denominator: *"Without the use of case management systems, it remains challenging to identify the actual number of unique people reached with Health services."* |
| [*Decoding JIAF 2.0: The Essentials for the Health Cluster*](https://healthcluster.who.int/docs/librariesprovider16/meeting-reports/20250820-decoding-jiaf---en.pdf) (Aug 2025) + the [JIAF 2 Technical Manual (July 2024)](https://www.unocha.org/publications/report/world/joint-and-intersectoral-analysis-framework-jiaf-2-technical-manual-july-2024) | The global standard that produces the *counted need* this app measures against | PiN is produced per sector at the lowest admin area, aligned for interoperability; the intersectoral figure takes the **highest** sector figure, not the sum. And the warning that shapes the honesty rule: EWARS/HMIS data "may be incomplete (e.g. in hard-to-reach areas)… if not done there will be **over representation of easy to access areas**" |
| [IASC — *Guidance Note on Using the Cluster Approach* (2006)](https://interagencystandingcommittee.org/working-group/iasc-guidance-note-using-cluster-approach-strengthen-humanitarian-response-2006) and the [*Operational Guidance on the Concept of 'Provider of Last Resort'*](https://reliefweb.int/report/world/operational-guidance-concept-provider-last-resort) | The obligation attached to a gap | A cluster lead agency commits to do the utmost to ensure an adequate and appropriate response, **calling on all relevant partners to address critical gaps**, and where that fails may have to commit to filling the gap itself |
| [IASC — *Operational Guidance on Responsibilities of Cluster/Sector Leads and OCHA in Information Management* (2008)](https://interagencystandingcommittee.org/iasc-task-force-information-management/iasc-operational-guidance-responsibilities-clustersector-leads-and-ocha-information-management-2008) | Who owns which matrix | Clusters own their own detailed 3Ws; OCHA collects the common material and produces the **inter-cluster** 3W. There is no single authoritative 3W — there is a family of them |
| [OCHA Centre for Humanitarian Data — *The State of Open Humanitarian Data 2026*](https://data.humdata.org/dataset/2048a947-5714-4220-905b-e662cbcd14c8/resource/9f83159c-5cda-47ab-b5fe-597034c37bd8/download/the-state-of-open-humanitarian-data-2026.pdf) (22 pp., March 2026, read in full) | The publisher's own audit of whether these lanes exist | **68 %** of crisis data available and up-to-date across **22 humanitarian operations**, down from 74 %. Humanitarian needs: **89 %** of locations available and up-to-date. Four operations — Ethiopia, Palestine, Myanmar, Venezuela — are **excluded from that calculation "because the data is not produced or too sensitive to share."** Operational presence is **not** among the six sub-categories the report names as complete |
| [OCHA — *Data Responsibility Guidelines* (2025)](https://data.humdata.org/dataset/2048a947-5714-4220-905b-e662cbcd14c8/resource/8bc5b848-8ece-4f1f-a78b-18dd972bb21a/download/data-responsibility-guidelines-2025.pdf) (46 pp., read the definitions and the sensitivity chapter) | The rule that decides what may be rendered | 3W is **non-personal data** — "data about humanitarian organization and their activities". PiN is non-personal data "later rendered anonymous", and **includes DII**: "data that enables the identification of groups of individuals by demographically defining factors, such as ethnicity, gender, age, occupation, religion, **or location**." Both can be "non-personal data in a sensitive context" |
| [HDX HAPI — *Coordination & Context*](https://hdx-hapi.readthedocs.io/en/latest/data_usage_guides/coordination_and_context/) and [*Affected People*](https://hdx-hapi.readthedocs.io/en/latest/data_usage_guides/affected_people/) | The two lanes, standardised and joinable | Operational presence returns org acronym / name / type × sector × admin 0/1/2 with p-codes and a reference period; humanitarian needs returns PiN / targeted / affected / reached by sector × admin, from the OCHA Humanitarian Programme Cycle. Both carry the publisher's own caveats — "we cannot guarantee org consistency over time" and "the PIN should **not** be summed across sectors" |
| [HDX HAPI — expanded coverage](https://centre.humdata.org/hdx-hapi-expanded-coverage-and-new-features/) and [the Humanitarian API page](https://docs.humdata.org/build/hdx-apis/hapi) | Whether it can be consumed inside a perimeter | Bulk **CSV by indicator, by country, or both**, published on HDX; access needs an *app identifier* generated from an application name and an email, not a secret key; about half the data reaches admin 2, non-HRP locations only admin 0 |
| [Centre for Humanitarian Data — *The rough guide to aid-activity data on HDX*](https://centre.humdata.org/the-rough-guide-to-aid-activity-data-on-hdx/) | What consolidated 3Ws are actually like | They "often lack project start/end dates; usually lack persistent identifiers for comparing activities across time", rarely carry funding or beneficiary detail, and may be weeks old on release. And: "Three different organisations might report the same activity at three different levels of detail, so simply adding the total number of reported activities… can be misleading" |
| [OCHA oPt — *Humanitarian presence, activities and service points in Gaza Strip*](https://www.ochaopt.org/page/humanitarian-presence-activities-and-service-points-gaza-strip) | The best-resourced instance of this exact product | 3W at **admin 4** (neighbourhood), monthly, Power BI plus PDF map sets plus cluster dashboards, compiled by the Cluster IM Working Group — **and it does not compare presence against population need** |
| [ActivityInfo](https://www.activityinfo.org/blog/posts/2018-04-17-unocha-dashboard.html) | The platform clusters actually report 3W/4W/5W into | It already ships PIN / target / response / **gap** by governorate, district and site across seven sectors, via its API into Power BI, refreshed daily — for the partners who report into that one instance, under that instance's configuration |
| [WHO HeRAMS](https://www.who.int/initiatives/herams) + [the HeRAMS overview deck](https://www.integratedoutbreakanalytics.net/files/resources/HeRAMS_Overview_IOA_20230208.pdf) (13 pp., read) | The nearest health-sector incumbent, running in 19 countries | It is **facility-anchored** — functionality, staffing, supplies, service availability at the point of service delivery — and its "underserved areas" analysis is a **travel-time accessibility model** (zonal coverage, catchment, travel time, referral time, optimum siting). [herams.org](https://herams.org/) is a login wall with an access-request feature |
| [Humanitarian Outcomes — CORE](https://humanitarianoutcomes.org/projects/core) | The honest alternative measure of reach | Coverage, operational reach and effectiveness measured by **surveying crisis-affected people** about who is present and effective, plus a global database of humanitarian organisations — which exists because reported presence is not the same as assistance received |
| [OCHA HPC Tools / RPM](https://knowledge.base.unocha.org/wiki/spaces/hpc/pages/3993436162/HPC+Tools) | OCHA's own planning-and-monitoring product | RPM manages the plan framework and reached-figures **at inter-cluster and cluster level, not at the level of individual partners**, and access is scoped to cluster coordinators and country offices |
| [UNHCR Operational Data Portal](https://data.unhcr.org/en/situations) | The refugee-response equivalent | 32 active situations across 189 countries; situation-level figures, documents and geoservices. Its published surface is not a p-coded presence-against-need cross-tab |
| [Roberto Saltori — *The strange case of the 4W and gap analysis*](https://robertosaltori.com/the-strange-case-of-the-4w-and-gap-analysis) | A practitioner critique of exactly this product idea | 4W matrices capture outputs and are read as outcomes; cumulative figures inflate as populations move; and comparing "reached" against "PiN (which PiN?)" produces a meaningless percentage. Read as a design constraint, not as a refutation — it is an argument against a *delivery-total* denominator, which this app does not use |

**Looked at and could not read, recorded as such:** `hum-insight.info` (Humanitarian InSight) returned HTTP 444 and `humanitarianaction.info` returned HTTP 403 to a machine fetch, so both are described here only from OCHA's own secondary descriptions and are **not** page-verified. Individual `data.humdata.org` dataset pages returned **HTTP 403** to a machine fetch while the documentation and Centre blog hosts read normally — consistent with the firewall, bot-control, request-throttling and geolocation filtering the 2026 report says HDX put in place after AI-crawler traffic reached 20–30× baseline. That is a §1 observation about the web front end. **It is not a data probe** — endpoint behaviour, field lists and record counts belong to Step 3b's §4.

### 1.b The one business question

> **In this response, which sector × place cells carry counted people in need and no reporting operational presence — and how many people are in those cells?**

That is the ruled purpose sentence, sharpened by the one thing the research settled: the clause *"measured against counted need rather than against delivery totals"* is not a preference. **A delivery total is not honestly computable**, and the health sector says so in its own framework — without case management there is no reliable count of unique people reached, one person can be counted zero to many times, consultations are not people, and a vaccinated count is not a beneficiary count. The Global Health Cluster's standing advice where doubt exists is to **print a double-counting disclaimer on the product**. An app whose headline number were "people reached" would be printing a disclaimer beside its own headline. So the protagonist is an **absence**, measured against a **published estimate of need**, and it never claims to be a measure of assistance delivered.

**The unit of answer.** One **sector × place cell**, at the administrative level the response itself publishes at — nothing finer, nothing invented.

### 1.c The decision it drives

**Where the next distribution goes, and which cluster to fund.** Concretely: an inter-cluster coordination group looking at the next allocation, and a cluster lead deciding whether to call on partners to cover a cell or to cover it themselves.

### 1.d The rules that decide it — named

A health app whose §1 cannot name the rule is a topic, not a product. These are the rules, and each does specific work in the design:

1. **The IASC cluster approach and "provider of last resort"** (IASC Guidance Note, 2006, and the IASC Operational Guidance on the concept). A cluster lead agency commits to do the utmost to ensure an adequate and appropriate response, **calling on all relevant humanitarian partners to address critical gaps**, and — subject to access, security and funding — may have to commit to filling the gap itself. **This is the obligation that makes an uncovered cell actionable rather than merely interesting.** Without it the app is trivia; with it, its finding lands on a named person's desk with a named duty attached.
2. **The IASC Humanitarian Programme Cycle Reference Module — response monitoring.** Its stated aim is to establish whether aid is delivered to affected people as intended and **to analyse how and why gaps occurred, in order to inform corrective actions.** The app is a response-monitoring instrument, and that is the frame it is read in.
3. **JIAF 2.0** (Joint and Intersectoral Analysis Framework, Technical Manual, July 2024). The global standard that produces the counted need. Two of its rules bind the design directly: PiN is estimated **per sector at the lowest agreed admin area**, and the intersectoral figure is the **highest** sector figure, never a sum. So the app renders per-sector cells and **has no grand total** — a rule the data publisher restates independently ("the PIN should not be summed across sectors").
4. **The Global Health Cluster 3/4W Tool** (WHO, Public Health Information Services). The health sector's own template and counting rules, plus the admin-level rule that keeps a response comparable: *"Once agreed, normally the chosen administrative level to collect data is not supposed to change and should be maintained for all future data collection."* The app therefore reads at a fixed published admin level and offers no "change the geography" control.
5. **Common Operational Datasets and p-codes (COD-AB).** The join key, and the reason a join is possible at all — p-codes exist precisely to "resolve the basic issue of what we all call a place". No name-matching, ever.
6. **The IASC Operational Guidance on IM responsibilities (2008).** Clusters own their detailed 3Ws; OCHA compiles the inter-cluster one. The app reads the **published operational-presence layer** and never pretends to be a cluster's own internal matrix.
7. **The OCHA Data Responsibility Guidelines (2025).** What may be rendered, and at what grain — see §1.f.

### 1.e The honest scope

**A coordination screen. Never a certification, never an allocation instrument, never a measure of assistance received.**

- It measures **reported operational presence** against **published people in need**, both at the publisher's own administrative level, for **one response at a time**.
- **"No reporting actor" is not "no actor."** It is the absence of a report. The app says that, in those words, on screen and in every export.
- It is **not** a measure of adequacy, quality or sufficiency; **not** a beneficiary count; **not** an effectiveness measure; **not** a funding decision; **not** a ranking of organisations; **not** an assessment of access or security.
- Every number carries **the reference period of its own lane**, because the two lanes do not share a vintage.
- **Read-only.** No write path, no per-feature edit, no case-management surface — it runs identically on either backend because it never writes to either.
- **No travel axis anywhere.** No ring, no isochrone, no drive-time coverage figure. Two independent reasons converge, and they are set out in §1.1.
- **Nothing is generated.** If a response's operational-presence lane is not published, that lane renders **EMPTY with its citation**, naming which response and which sector is missing. An activity has to be *placed*, and placing it is derivation from geometry — outside every condition under which a generated lane could be permitted here.

### 1.f PHI — settled here, not deferred to the design

**Neither lane is patient-level, and the app never touches a person-level record.** In the framework's own terms a 3W is **non-personal data** — "data about humanitarian organization and their activities" — and PiN is non-personal data "later rendered anonymous". There is no PHI in the spine.

**But the honest answer is not "no PHI, therefore no concern."** PiN is explicitly **demographically identifiable information**: data that enables identification of groups of individuals by demographically defining factors "such as ethnicity, gender, age, occupation, religion, **or location**" — and either lane can be "non-personal data in a sensitive context", meaning it may put groups at risk without relating to any identified person. In a live response, *where need is unmet and who is not present* is operationally sensitive on both sides: it can steer assistance, and it can steer other things. The publisher demonstrates this rather than asserting it — four of the twenty-two tracked operations are excluded from the 2026 needs-availability figure because that data "is not produced or too sensitive to share".

**So the question is reshaped, here in §1, to what an aggregate can honestly answer:**

- The app **never asks who received what.** The 5W "for Whom" lane — beneficiary records, unique-person counts — is out of scope permanently, not pending a data source. Answering it honestly requires case management, and a case-management surface over affected people is precisely the shape this category forbids.
- The app renders **published aggregates at the publisher's own administrative level and never finer.** No downscaling, no dasymetric re-allocation, no interpolation onto a finer grid, no join to anything that would sharpen a cell.
- **No disaggregation by population category.** The needs lane carries a free-text category field mixing gender, age, disability and population group; slicing thin cells by it is DII slicing, and the app does not offer it.
- **No organisation league table.** The app counts **distinct reporting organisations in a cell**; it does not rank, score or profile a named organisation, and it does not publish an organisation's footprint as a trend. An organisation's presence in a contested area is a security fact about its staff.
- **Withheld reads "withheld", never zero.** A response whose needs data is not produced or not shareable renders empty with its citation and its reason. The single failure this product cannot survive is painting a withheld cell as an uncovered one.

**The solution survives this test.** The question as ruled was already an aggregate question; the research confirms the aggregate is the *only* honest form of it, and hardens the rule set around it.

### 1.g The buyer of record — PUBLIC / NGO, picked not split

A **response coordinator or cluster lead**, and the inter-cluster coordination group behind them. Not a donor, not a board, not a private buyer of any kind. This matters because the two adjacent readers want opposite artefacts: the coordinator wants the cell that is open *now* and can be acted on this week; a funder wants to see what a year of money bought. Serving both would mean leading with one of them, at which point the app is that one. It leads with the coordinator, and everything that reads as retrospective is refused.

### 1.h The number that would be NEW

> **Unattended need** — the number of people in need sitting in a sector × place cell with **zero reporting organisations for that sector**, reported per sector, recomputed for whatever extent is on screen, and never summed into a total.

Held against what was actually read, that number is not currently produced by anything:

- **The publisher of both lanes does not join them.** Operational presence and humanitarian needs ship as separate standardised indicators over the same p-codes. The join is available, and nobody publishes it as a product.
- **The best-resourced 3W instance in the world does not compare against need.** OCHA's Gaza presence product runs at admin 4, monthly, across every cluster — and answers *who is there*, not *who is there against how many need it*.
- **The plan-level products are not partner-level.** RPM manages plan and monitoring data at cluster and inter-cluster level and is access-scoped; it cannot see an empty cell because it never holds the actor layer at the cell.
- **The cluster reporting platforms already compute gaps — inside one instance.** ActivityInfo's PIN / target / response / gap read is real, and it is bounded by one deployment's configuration, one country, one set of reporting partners and a login. It is not a read across the published commons, and a coordinator cannot open it for a response they do not administer.
- **The nearest health incumbent answers a different question.** HeRAMS asks whether a facility is functioning and how far people are from one. It is health-only, facility-anchored, travel-time based and behind an access request. It cannot see a protection or shelter cell at all.
- **The one product measuring reach honestly measures it by asking people.** CORE surveys crisis-affected populations about who is present and effective — the strongest available evidence that a presence report is a proxy, and the reason this app labels its own number as a proxy rather than as coverage.

**What is genuinely new is therefore small, specific and defensible:** the published commons, joined at the p-code, across sectors, with the **absence** named and priced in people, recomputed for the extent on screen. It is not a new measurement. It is a number nobody currently renders.

### 1.i The market mismatch, said plainly

**This category's verified market is US-California, and this solution is the one place that does not fit.** California is the category's market because that is where the health data can be *proved* — not because the buyer is there. For every sibling that mismatch is a nuance. Here it is total: **there is no California response coordinator and there is no California 3W.**

**The substrate check, recorded as a finding rather than acted on.**

*Does the international humanitarian data commons supply a verifiable substrate?* **Yes — and a stronger one than the scaffold assumed.** The two lanes this app needs are published as standardised indicators over the same COD p-codes, by the same publisher, with bulk CSV downloads by indicator and by country and open licences (operational presence CC BY, humanitarian needs CC BY-IGO): organisation × sector × admin unit on one side, people in need × sector × admin unit on the other. COD-AB supplies the geography. Roughly half the data reaches admin 2; non-HRP locations sit at admin 0. That is a defensible substrate for the app exactly as ruled.

*Can California carry it instead?* **No.** There is no published, geocoded, sector-tagged registry of which organisation delivers which service in which California administrative unit, and no published sub-county people-in-need-by-sector figure to measure it against. Coordination there is institutional — state emergency-services private-sector/NGO coordination, the state VOAD network, the 211 system, the state disaster-recovery framework — not a dataset. A California build would have to **generate** the activity lane, and generating it is forbidden here for a reason that is not negotiable: an activity has to be *placed*, and placing it is derivation from geometry.

**The finding, stated so it cannot be mistaken for a decision:** the honest theatre for this application is **a published crisis location inside the humanitarian response cycle, not California.** That is a change of market, and a change of market is an allocation decision, not a §1 decision. **This §1 records it and escalates it; it does not switch markets.** Two consequences follow, and both are held:

- **The language question does not reopen here.** This study is **English only**, LTR, with no language switcher, no bilingual labels and no promise of a bilingual audience anywhere. The business research did surface theatres whose audience would plausibly need a second language — **that is recorded as an out-of-scope finding for the allocation pass, and is acted on nowhere in this recipe.**
- **The sovereignty rule bites, and the answer is a snapshot rather than a live call.** The API form of this substrate is an external cloud service reached with an app identifier generated from an application name and an email. It is not key-gated in the secret-key sense, but it is an outbound call to a third party carrying the customer's query, so **as a live dependency inside a customer perimeter it disqualifies itself.** The deployable form is the **bulk CSV snapshot, retrieved once and carried inside the perimeter, with its retrieval date on screen beside every number.** The live API is acceptable for a public demo and is labelled as such. Whether those snapshot files behave as documented is Step 3b's §4 to prove.

### 1.j The ceiling — what no app in this family may claim, applied here

The honest-limits ceiling that governs this whole product family applies, with two additions specific to this solution.

**Inherited, unchanged:** a geographic screen and never a certification or legal determination · a model-based estimate carries its interval, and a geography the model does not cover reads *"no estimate"*, never `0` · a suppressed cell says **suppressed** on screen and in every export · read-only throughout · never truncate silently — a cap says what it measured and offers to measure the rest.

**Specific to this app, and both load-bearing:**

1. **Both lanes go blind in the same places.** Under-reporting of activities is worst exactly where access is worst, and the needs estimate carries the same bias — the health sector's own JIAF guidance warns that routine health data is incomplete in hard-to-reach areas and that failing to correct for it produces "over representation of easy to access areas". So an apparently uncovered cell and an apparently unneedy cell can both be artefacts of the same blindness. **"Not reported" is therefore rendered as its own state**, visually distinct from a counted zero — the exact analogue of the rule that an unmodelled geography reads *no estimate* rather than `0`.
2. **The 3W is not a time series.** Consolidated 3Ws lack activity start and end dates and persistent identifiers, organisation names are not stable across releases by the publisher's own admission, and different organisations report the same activity at different levels of detail — so activity counts cannot be added and footprints cannot be trended. The app counts **distinct reporting organisations present in a cell** at one reference period, and refuses every other arithmetic.

Two further limits, stated once:

- **Admin levels do not always meet.** Presence is published at admin 0, 1 or 2 depending on the country, and so is need. Where the two lanes do not meet at the same level for a response, **the cell is not computable and the app says so**, rather than aggregating one lane upward to force a join.
- **The substrate is shrinking.** Availability across the 22 tracked operations fell from 74 % to 68 % in a year; operational presence is not among the sub-categories the publisher reports as complete; and the publisher expects fewer surveys, smaller samples and entire geographies going unmonitored in the year ahead. An app built on this substrate must degrade legibly, because it will be asked to.

### 1.k Verdict on the condition this solution carried

The solution was ruled to survive **conditionally**, returning for a drop if §1 found neither a probeable activity lane nor a defensible substrate. **It finds a defensible substrate** — two standardised, openly licensed, p-coded lanes from one publisher, downloadable in bulk, with a named obligation attached to the finding. **The condition is met and the solution stands.** What it also finds is that the substrate is not in California, and that finding is escalated, not acted on.

---

## 1.1 Sibling collisions — what this app may not do, and why

*Standalone prose, and deliberately so: a reader of this recipe cannot open the files that would explain a cross-reference, so every boundary below is stated rather than cited. This is the finished form of the ruling recorded earlier in this file.*

**A shipped application in this product family owns coverage-against-a-standard, and five devices with it.** That application asks how many people are outside a service standard and where they are. Its protagonist is a **cumulative distribution of population against a travel measure, with the governing rule drawn onto it as a draggable rule** that a user moves by hand to re-read a deficit. Beside it sits a **"who's outside" cohort list** — the named list of places and populations on the far side of that rule, adopted row by row into the map and back. It answers a **closure** question on its own page: remove a facility from supply, and read the same measure before, after, and who moves. It produces a **hearing packet**: a printable, dark-on-white evidence document generated from the app's live state, carrying the finding, the threshold and its authority, the bands, the cohort with its intervals, the provenance and the limits. And it measures from **population-anchored origins** — population-weighted settlement anchors rather than area centroids — badging every number that choice touches.

**None of those five may be reused here, in any skin, at any scale.** Concretely, this application must not lead with a draggable threshold on a distribution; must not render a "how many people are beyond X" curve; must not make a named cohort-of-the-excluded its signature list; must not re-answer what removing a facility does to a travel measure; and must not generate a hearing-style evidence document as its centrepiece. An export is fine. An export shaped as that packet is not. **This app has no travel axis at all**, which settles the collision at the root rather than at the surface: there is no distance measure here on which to hang a threshold, no population-to-facility measurement, and therefore no curve to drag. Its axis is presence against counted need, and its exports are coordination lists, not evidence documents.

**An adjacent product family owns the live incident picture.** That product is anchored on **incident geometry**: a left-hand incident rail, a full-bleed map where a selected incident's picture assembles itself from perimeter, damage, shelters, evacuation zones, closures and cameras, a dossier fed by a human-verified update feed, a generated situation report, and an operational-period scrubber for replay. **None of that appears here, in any skin.** This app is anchored on coverage by sector across a response, never on an incident. It has no incident rail, nothing that assembles itself around a selected event, no verified update feed, no generated situation report and no operational-period replay. It is not a common operating picture with a health skin, and the test is simple: nothing in it selects an incident.

**A second adjacent product family owns the unattended watch wall.** That product runs unattended for a shift: self-rotating panes, **per-feed freshness dots with cadence labels**, and a high-severity anomaly interrupt that breaks the rotation and snaps to an escalation pane. **None of that appears here.** The stat strip in this app recomputes on a change of map extent **and on nothing else** — no rotation, no auto-advance, no freshness dot, no escalation break-in, no self-refreshing wall. It is driven by a person panning and zooming, and it stops when they stop.

**A sibling owns health-sector capability under a scenario.** That application asks where a health system breaks first under a chosen surge, on a planning clock, reading licensed capability — bed and isolation capability, emergency-service level, dispensing points, air transport — as an indicator board. **This app builds no indicator board of health-sector capacity.** It carries no scenario control, no surge multiplier and no break-point list, and never renders licensed capability as a headline. Its sectors are humanitarian coordination sectors, and its number is people, not capacity.

**A sibling owns the retrospective story told to funders.** That application asks whether published measures moved differently where an organisation worked than where it did not — annually, after the fact, for a funder or a board reading through a programme officer. **This app is operational now.** It ships **no year-over-year comparison panel, no trend-since-last-year read, and no narrative sections** of any kind. It never tells a year-in-review story and never renders a change-versus-comparison figure. The axis between the two is operational-now against retrospective-for-funders, and either violation collapses the pair — so the refusal is absolute rather than a matter of emphasis.

**One boundary that is not a sibling but behaves like one.** The nearest external product in this space answers "underserved" as a **travel-time accessibility model over health facilities**, health sector only, behind a login. That is a second and independent reason this app carries no travel axis and no facility-functionality surface: a facility-anchored accessibility read is already occupied outside this product family as well as inside it, and duplicating it would produce the weakest possible version of both.

---

## 2. UI design spec

**Template: `scoreboard`** ("Extent Scoreboard"). Binding, and written out below so that a builder never
needs to look the id up.

### 2.0 What the build binds, and what stays escalated

§1.i found that the honest theatre for this application is **a published crisis location inside the
humanitarian response cycle**, and that the verifiable substrate for it is the published humanitarian data
commons rather than the category's usual market. That finding is a **market** finding — who the buyer is —
and it is **escalated, not taken here**. What §2 through §6 do is narrower and follows directly from §1's
own ruling: **they bind the substrate §1 verified**, because the alternative lane cannot be probed and
generating it is forbidden. **This recipe makes no market claim.** It builds one response, from published
data, and prints where every number came from.

**The response the build reads: Afghanistan (`AFG`).** Picked on evidence, not on preference. Of the
**20** responses with a Humanitarian Response Plan, **12** publish *both* lanes at the second
administrative level (§4 T4). Afghanistan is the one that publishes presence **quarterly at district
level across seven sectors with 309 distinct reporting organisations**, joins to its boundary set at
**401 of 401** units with no name-matching, and is corroborated by two independent routes that agree row
for row (§4 T11). Every number in §2 below is measured from that response, and every one of them is
reproducible from §4.

### 2.1 The signature loop — the thing that *is* the app

> **Pan or zoom the map. Every numeral in the strip recomputes for the districts on screen — and the
> headline numeral is not a delivery total but an absence: the people who are in need in a sector × district
> cell that no organisation reports covering.**

Then: **click a sector chip** and the whole board — map paint, numerals, list — narrows to that sector. That
is the entire interaction model. There is no scenario control, no threshold to drag, no incident to select,
no time to scrub, and nothing that advances on its own.

**The number that is new — `UNATTENDED NEED`.** People in need sitting in a sector × place cell with **zero
reporting organisations for that sector**, reported per sector, recomputed for whatever extent is on screen,
and **never summed into a grand total across sectors** (the publisher's own rule, §4 T18).

For the whole of the response, measured in §4:

| | measured |
|---|---|
| Cells on the board (401 districts × 12 sectors) | **4,812** |
| Cells **covered** (≥ 1 reporting organisation) | **2,414** |
| Cells **uncovered** — the protagonist | **267** |
| **Unattended need** in those cells | **5,703,633 people** |
| Cells **not reported** (sector has no published presence lane at all) | **2,005** |
| Cells with **no estimate** (no published PiN for that sector × district) | **126** |

Per sector, for the seven sectors that publish both lanes:

| Sector | uncovered cells | unattended need | covered cells | no estimate |
|---|---:|---:|---:|---:|
| Water, Sanitation & Hygiene (`WSH`) | 80 | **2,708,223** | 275 | 46 |
| Education (`EDU`) | 76 | **1,261,305** | 324 | 1 |
| Emergency Shelter & NFI (`SHL`) | 74 | **726,743** | 326 | 1 |
| Health (`HEA`) | 25 | **652,028** | 301 | 75 |
| Food Security (`FSC`) | 12 | **355,334** | 388 | 1 |
| Nutrition (`NUT`) | 0 | 0 | 400 | 1 |
| Protection (`PRO`) | 0 | 0 | 400 | 1 |

And **five sectors carry counted need with no published presence lane at all** — Intersectoral, Child
Protection, Gender-Based Violence, Housing/Land/Property, Mine Action. Their 2,005 cells render
**`not reported`**, which is a finding about the response's reporting, not about its coverage. Painting them
as uncovered would be the exact defect §0.4 forbids.

### 2.2 The inlined layout skeleton — desktop

Full-bleed map, headerless, light. The stat strip is a **bottom overlay** on the map, the chips sit directly
above it, the key floats top-right, and the uncovered-cell list is a right-docked collapsible panel.

```
┌──────────────────────────────────────────────────────────────────────────────────────────┐
│                                                                    ┌───────────────────┐ │
│                                                                    │ KEY               │ │
│                                                                    │ ■ uncovered       │ │
│   FULL-BLEED MAP — one polygon per sector × district,              │ ■ covered         │ │
│   painted by coverage_state. No basemap clutter; OSM Gray (VT).    │ ▨ not reported    │ │
│                                                                    │ ▧ no estimate     │ │
│                                                                    └───────────────────┘ │
│                                                                 ┌────────────────────────┤
│                                                                 │ UNCOVERED CELLS  ▸ 267 │
│                                                                 │ (right dock, resizable)│
│                                                                 │ district · sector · PiN│
│                                                                 │ Chora  · WSH · 118,904 │
│                                                                 │ Nawa   · EDU ·  96,551 │
│                                                                 │ …  sorted by people    │
│                                                                 │ "267 of 267 shown"     │
│ ┌── SECTOR CHIPS (wrapping row of buttons) ─────────────────────┤                        │
│ │ [All sectors] [Health] [Nutrition] [Protection] [Food Sec.]   │                        │
│ │ [Education] [Shelter/NFI] [WASH] · [Child Prot.] [GBV] [HLP]  │                        │
│ │ [Mine Action] [Intersectoral]  ← these five: not reported     │                        │
│ └───────────────────────────────────────────────────────────────┤                        │
│ ┌── STAT STRIP (bottom overlay, huge numerals) ─────────────────────────────────────────┐ │
│ │  5,703,633        267            2,005           126            4,812                 │ │
│ │  UNATTENDED NEED  UNCOVERED      NOT REPORTED    NO ESTIMATE    CELLS IN VIEW          │ │
│ │  people in view   cells in view  cells in view   cells in view                        │ │
│ │  ────────────────────────────────────────────────────────────────────────────────────  │ │
│ │  unattended need by sector — WHOLE RESPONSE, does not follow the view                 │ │
│ │  ▇▇▇▇▇▇▇▇▇▇▇▇ WSH  ▇▇▇▇▇▇ EDU  ▇▇▇ SHL  ▇▇▇ HEA  ▇ FSC                                │ │
│ │  ────────────────────────────────────────────────────────────────────────────────────  │ │
│ │  Reported presence Jan–Mar 2026 · counted need HNO 2025 · snapshot retrieved           │ │
│ │  2026-08-25 · a geographic screen, not a certification · no reporting actor ≠ no actor │ │
│ └──────────────────────────────────────────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────────────────────────────────────┘
```

**Phone (`small`).** The right dock re-docks to `bottom` and starts collapsed. The strip becomes a 2-column
grid and keeps the same five numerals — none is dropped, because dropping the honesty counters and keeping
the headline is the failure mode this app is most exposed to. The chip row scrolls horizontally. The key
collapses into the map-controls drawer.

**Why this silhouette and not another.** Three were considered. *A left-rail explorer with the cells in a
list* was rejected: it makes the list the protagonist and the absence a row, and it is the shape a reader
would mistake for a directory. *A two-pane compare — need beside presence* was rejected: it invites the eye
to difference two choropleths, which is exactly the arithmetic the publisher forbids across sectors, and a
sibling owns the synced-pane device. **The extent scoreboard wins** because the question is *"for what I am
looking at, what is uncovered"* — a question whose answer must change when the view changes, and whose
protagonist is a **number**, not a shape. It is also the only one of the three that reads as an absence
rather than as a delivery report.

### 2.3 The `AppLayout` sketch

Widget ids are the connection endpoints. `config: { "$ref": "layers.json" }` is the map spec of §3.

```jsonc
{
  "version": "1",
  "theme": { /* §2.5 */ },
  "splash": {
    "title": "Coverage against counted need",
    "body": "A geographic screen, not a certification. It measures REPORTED operational presence against PUBLISHED people in need, at the administrative level the response itself publishes. \"No reporting actor\" is not \"no actor\" — it is the absence of a report. Nothing here is a measure of assistance delivered, adequacy, quality or effectiveness. Reported presence Jan-Mar 2026; counted need HNO 2025; the two lanes do not share a vintage.",
    "dismissible": true,
    "once": false
  },
  "pages": [{
    "id": "board",
    "type": "fixed",
    "root": {
      "kind": "row", "gap": 0,
      "children": [

        /* ---- the map stage, with everything else absolutely placed over it ---- */
        { "kind": "column", "mode": "fixed", "style": { "flex": "1 1 auto", "position": "relative" },
          "children": [

          { "kind": "widget", "widget": { "id": "the-map", "type": "map", "props": {
              "config": { "$ref": "layers.json" },
              /* the standard map controls: the fixed cluster top-right (zoom in · zoom out · home | layers ·
                 basemap · legend · full screen), resizable drawers, Esc = popup → panels → app. No tools. */
              "mapControls": { "scale": true,
                               "basemap": { "theme": { "light": "vt-gray", "dark": "vt-gray-dark" } } }
            } } },

          /* the extent reader — see the New-widget block, §2.7. Zero-height. */
          { "kind": "widget", "widget": { "id": "extent-cells", "type": "extent-cells",
              "props": { "layerId": "cells", "mapId": "the-map",
                         "fields": ["adm2_pcode","adm2_name","adm1_name","sector_code","sector_name",
                                    "orgs_reporting","pin_total","pin_unattended","coverage_state",
                                    "is_uncovered","is_not_reported","is_no_estimate",
                                    "presence_period","needs_period","basis"] },
              "dataSource": { "layerId": "cells" } } },

          /* the KEY — a legend, deliberately NOT interactive (§2.4 note) */
          { "kind": "card", "style": { "position": "absolute", "top": "12px", "right": "12px",
                                       "width": "208px", "zIndex": "5" },
            "children": [ { "kind": "widget", "widget": { "id": "key", "type": "legend",
              "props": { "title": "Coverage state", "interactive": false, "visibleOnly": true,
                         "includeUnstyled": true } } } ] },

          /* sector chips */
          { "kind": "flow-row", "gap": 6,
            "style": { "position": "absolute", "left": "12px", "right": "12px", "bottom": "196px",
                       "zIndex": "5" },
            "responsive": { "small": { "style": { "bottom": "252px", "flexWrap": "nowrap",
                                                  "overflowX": "auto" } } },
            "children": [
              { "kind": "widget", "widget": { "id": "chip-all", "type": "button",
                  "props": { "label": "All sectors", "value": "ALL", "variant": "primary" } } },
              { "kind": "widget", "widget": { "id": "chip-hea", "type": "button",
                  "props": { "label": "Health", "value": "HEA", "variant": "ghost" } } },
              { "kind": "widget", "widget": { "id": "chip-nut", "type": "button",
                  "props": { "label": "Nutrition", "value": "NUT", "variant": "ghost" } } },
              { "kind": "widget", "widget": { "id": "chip-pro", "type": "button",
                  "props": { "label": "Protection", "value": "PRO", "variant": "ghost" } } },
              { "kind": "widget", "widget": { "id": "chip-fsc", "type": "button",
                  "props": { "label": "Food Security", "value": "FSC", "variant": "ghost" } } },
              { "kind": "widget", "widget": { "id": "chip-edu", "type": "button",
                  "props": { "label": "Education", "value": "EDU", "variant": "ghost" } } },
              { "kind": "widget", "widget": { "id": "chip-shl", "type": "button",
                  "props": { "label": "Shelter & NFI", "value": "SHL", "variant": "ghost" } } },
              { "kind": "widget", "widget": { "id": "chip-wsh", "type": "button",
                  "props": { "label": "WASH", "value": "WSH", "variant": "ghost" } } },
              { "kind": "widget", "widget": { "id": "chip-cpn", "type": "button",
                  "props": { "label": "Child Protection — not reported", "value": "PRO-CPN",
                             "variant": "ghost" } } },
              { "kind": "widget", "widget": { "id": "chip-gbv", "type": "button",
                  "props": { "label": "GBV — not reported", "value": "PRO-GBV", "variant": "ghost" } } },
              { "kind": "widget", "widget": { "id": "chip-hlp", "type": "button",
                  "props": { "label": "Housing, Land & Property — not reported", "value": "PRO-HLP",
                             "variant": "ghost" } } },
              { "kind": "widget", "widget": { "id": "chip-min", "type": "button",
                  "props": { "label": "Mine Action — not reported", "value": "PRO-MIN",
                             "variant": "ghost" } } },
              { "kind": "widget", "widget": { "id": "chip-int", "type": "button",
                  "props": { "label": "Intersectoral — not reported", "value": "Intersectoral",
                             "variant": "ghost" } } }
            ] },

          /* ---- THE STAT STRIP ---- */
          { "kind": "column", "gap": 8,
            "style": { "position": "absolute", "left": "0", "right": "0", "bottom": "0", "zIndex": "6",
                       "padding": "14px 16px 12px",
                       "background": "var(--strata-panel-bg)",
                       "borderTop": "1px solid var(--strata-border)" },
            "children": [
              { "kind": "grid", "columns": 5, "gap": 12,
                "responsive": { "small": { "columns": 2 }, "medium": { "columns": 3 } },
                "children": [
                  { "kind": "widget", "widget": { "id": "kpi-unattended", "type": "kpi",
                      "props": { "label": "Unattended need — people in view", "unit": "people",
                                 "status": "critical",
                                 "stat": { "field": "pin_unattended", "op": "sum" } },
                      "dataSource": { "fromWidget": "extent-cells" } } },
                  { "kind": "widget", "widget": { "id": "kpi-uncovered", "type": "kpi",
                      "props": { "label": "Uncovered cells in view", "status": "critical",
                                 "stat": { "field": "is_uncovered", "op": "sum" } },
                      "dataSource": { "fromWidget": "extent-cells" } } },
                  { "kind": "widget", "widget": { "id": "kpi-notreported", "type": "kpi",
                      "props": { "label": "Not reported — cells in view", "status": "warn",
                                 "stat": { "field": "is_not_reported", "op": "sum" } },
                      "dataSource": { "fromWidget": "extent-cells" } } },
                  { "kind": "widget", "widget": { "id": "kpi-noestimate", "type": "kpi",
                      "props": { "label": "No estimate — cells in view", "status": "warn",
                                 "stat": { "field": "is_no_estimate", "op": "sum" } },
                      "dataSource": { "fromWidget": "extent-cells" } } },
                  { "kind": "widget", "widget": { "id": "kpi-cells", "type": "kpi",
                      "props": { "label": "Cells in view",
                                 "stat": { "field": "OBJECTID", "op": "count" } },
                      "dataSource": { "fromWidget": "extent-cells" } } }
                ] },
              { "kind": "widget", "widget": { "id": "sector-split", "type": "stacked-bar",
                  "props": { "title": "Unattended need by sector — WHOLE RESPONSE, does not follow the view",
                             "horizontal": true, "thickness": 18,
                             "series": [
                               { "label": "WSH 2,708,223", "value": 2708223, "color": "#b3125a" },
                               { "label": "EDU 1,261,305", "value": 1261305, "color": "#c4437a" },
                               { "label": "SHL 726,743",   "value": 726743,  "color": "#d0709b" },
                               { "label": "HEA 652,028",   "value": 652028,  "color": "#dc9cbb" },
                               { "label": "FSC 355,334",   "value": 355334,  "color": "#e8c7d8" }
                             ] } } },
              { "kind": "widget", "widget": { "id": "basis", "type": "text", "props": { "as": "p",
                  "content": "Reported operational presence 2026-01-01 to 2026-03-31 (OCHA Afghanistan) · counted people in need HNO 2025, 2025-01-01 to 2025-12-08 (OCHA HPC Tools) · boundaries COD-AB v03, valid 2025-06-01 (OCHA FISS) · snapshot retrieved 2026-08-25. The two lanes do not share a vintage. A geographic screen, not a certification. \"No reporting actor\" is not \"no actor\" — it is the absence of a report. Per-sector figures are never summed across sectors." } } },
              { "kind": "row", "gap": 8, "children": [
                { "kind": "widget", "widget": { "id": "print", "type": "print",
                    "props": { "mapId": "the-map" } } },
                { "kind": "widget", "widget": { "id": "share", "type": "share",
                    "props": { "title": "Link to this view" } } }
              ] }
            ] }
        ] },

        /* ---- the uncovered-cell list ---- */
        { "kind": "panel", "id": "cells-panel", "dock": "right", "title": "Uncovered cells",
          "width": 380, "minWidth": 300, "maxWidth": 620, "collapsible": true, "open": true,
          "responsive": { "small": { "dock": "bottom", "open": false, "width": 260 } },
          "children": [
            { "kind": "widget", "widget": { "id": "cells-table", "type": "table",
                "props": { "oidField": "OBJECTID", "viewportHeight": 520, "virtualize": true,
                           "columns": ["adm2_name","adm1_name","sector_name","pin_total",
                                       "orgs_reporting","coverage_state","needs_period",
                                       "presence_period","basis"],
                           "fieldAliases": { "adm2_name": "District", "adm1_name": "Province",
                                             "sector_name": "Sector", "pin_total": "People in need",
                                             "orgs_reporting": "Reporting orgs",
                                             "coverage_state": "State",
                                             "needs_period": "Need counted",
                                             "presence_period": "Presence reported",
                                             "basis": "Basis" } },
                "dataSource": { "fromWidget": "extent-cells", "where": "is_uncovered = 1" } } },
            { "kind": "widget", "widget": { "id": "cells-actions", "type": "data-actions",
                "props": { "hideWhenEmpty": true } } },
            { "kind": "widget", "widget": { "id": "list-note", "type": "text", "props": { "as": "p",
                "content": "Sorted by people in need. The count above the list states how many of how many are shown; the list is never capped silently." } } }
          ] }
      ] }
  }],
  "connections": [ /* §2.4 */ ]
}
```

### 2.4 Connections

Floor is three; this ships **thirty-one**, of five kinds. Every widget with an id participates.

| # | from | trigger | to | action | options | User-visible behaviour |
|---|---|---|---|---|---|---|
| 1 | `extent-cells` | `extentChange` | `kpi-unattended` | `showStatistics` | — | The strip's caption re-reads *"in view"*, and the whole strip is marked as belonging to the new extent. This is the template's single named wire; the numerals themselves recompute through the output source (row 3). |
| 2 | `extent-cells` | `recordsChange` | — | `setUrlParam` | `{ "param": "cells" }` | The count of cells in view is written to the URL, so a coordinator can send *this view* to a cluster lead. |
| — | *(no connection needed)* | — | five `kpi`s | — | `dataSource.fromWidget: "extent-cells"` | **The signature loop.** Pan or zoom and every numeral recomputes from the cells actually on screen — source linking, so it needs no wiring and cannot fall out of step with the map. |
| 4–16 | each `chip-*` | `buttonClick` | `the-map` | `filter` + `{ "layerId": "cells", "where": "<clause>" }` | see below | Click a sector chip and the map repaints to that sector alone; the strip and the list follow in the same frame. `chip-all` passes `"where": null`. |
| 17–29 | each `chip-*` | `buttonClick` | — | `setUrlParam` `{ "param": "sector" }` | — | The chosen sector is deep-linkable. |
| 30 | `cells-table` | `rowSelect` | `the-map` | `zoomTo` `{ "layerId": "cells" }` | — | Click a district in the list and the map flies to that cell and opens its popup. **Click it again and the map releases it** — the highlight clears and the popup closes (an empty `oids` is a release, not a no-op). |
| 31 | `cells-table` | `rowSelect` | `the-map` | `flash` `{ "layerId": "cells" }` | — | The adopted cell flashes on arrival, so the eye finds it in a field of districts. |
| 32 | `cells-table` | `recordsChange` | `kpi-uncovered` | `showStatistics` | — | The list and the headline uncovered-count cannot disagree: the same record set drives both. |

The chip `where` clauses, written out so they can be copied:

```
chip-all  → null
chip-hea  → sector_code = 'HEA'      chip-cpn → sector_code = 'PRO-CPN'
chip-nut  → sector_code = 'NUT'      chip-gbv → sector_code = 'PRO-GBV'
chip-pro  → sector_code = 'PRO'      chip-hlp → sector_code = 'PRO-HLP'
chip-fsc  → sector_code = 'FSC'      chip-min → sector_code = 'PRO-MIN'
chip-edu  → sector_code = 'EDU'      chip-int → sector_code = 'Intersectoral'
chip-shl  → sector_code = 'SHL'
chip-wsh  → sector_code = 'WSH'
```

> **Why the key is `interactive: false`, and it is a decision rather than an oversight.** An interactive
> legend filters by writing a `definitionExpression` on the renderer's field through the store — and the
> store's `setDefinition` **replaces** a layer's filter rather than composing with it. A legend filtering on
> `coverage_state` and a chip filtering on `sector_code` therefore clobber each other, last writer wins, and
> the board would silently show a sector filter the chips no longer reflect. The chips own the filter; the
> key is a key. Harvested as a general trap in §7.

### 2.5 `ThemeSpec`, and its measured contrast

**Visual character in two sentences.** A near-white board with one loud colour used for exactly one thing —
the absence — so that the eye lands on the gap before it lands on the map. Everything that is *not* the
finding is drawn in greys of decreasing weight, and the two honesty states get their own hues so that
"nobody reported this" can never be mistaken for "nobody is here".

```jsonc
"theme": {
  "mode": "light",
  "colors": {
    "primary":   "#1c5fb8",
    "secondary": "#5b6572",
    "success":   "#1f6f4a",
    "info":      "#1c5fb8",
    "warning":   "#6a5a2f",
    "danger":    "#b3125a",
    "light":     "#f7f8fa",
    "dark":      "#16191f"
  },
  "fonts": { "scale": "compact" },
  "variables": {
    "--strata-radius-md": "10px",
    "--strata-elevation-2": "0 6px 24px rgba(16,19,25,0.14)",
    "--strata-motion-base": "140ms"
  },
  "basemap": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" }
}
```

**Measured contrast.** Computed with the WCAG 2.x relative-luminance formula. The rule applied is that
**every informational state clears 4.5:1 in both modes** — a state that carries meaning is never allowed to
be a decorative tint. Light panel `#ffffff`, light app background `#f7f8fa`; dark panel `#171b21`, dark app
background `#0f1216`.

| Role / state | Light | ratio | Dark | ratio |
|---|---|---:|---|---:|
| Body text on app background | `#16191f` | **16.57:1** | `#e8ecf1` | **15.83:1** |
| Muted caption on panel | `#5b6572` | **5.92:1** | `#9aa4b2` | **6.85:1** |
| **`uncovered`** — the protagonist | `#b3125a` | **6.66:1** | `#ff6ea6` | **6.61:1** |
| `uncovered` on the app background | `#b3125a` | **6.27:1** | — | — |
| **`covered`** | `#1f6f4a` | **6.12:1** | `#5fd6a0` | **9.56:1** |
| **`not_reported`** | `#6a5a2f` | **6.74:1** | `#e0c46a` | **10.10:1** |
| **`no_estimate`** | `#5b6572` | **5.92:1** | `#9aa4b2` | **6.85:1** |
| Accent / links | `#1c5fb8` | **6.22:1** | `#6fb2ff` | **7.81:1** |

The only token below 4.5:1 is the hairline border (`#d3d8e0` on white, 1.43:1), which carries no
information — it separates, it does not state. **Colour is never the only channel**: `not_reported` and
`no_estimate` also carry a hatch pattern in the map fill and a spelled-out word in the table, the popup and
every export, because four states distinguished only by hue fail for a reader who cannot separate them.

**Basemap.** Keyless OSM-derived throughout, from the one basemap catalog — the faint-shading pair, VersaTiles
**OSM Gray** (`vt-gray`) in light and **OSM Gray Dark** (`vt-gray-dark`) in dark, both `commercial-ok` — and the
map follows the theme by default. Being GL styles, their place labels are shaped by MapLibre, so the Latin-label
rewrite applies to the default basemap. The authored `layers.json` basemap wins on mount. No proprietary or
API-keyed provider appears anywhere.

### 2.6 Capability sweep

Every major capability, with where this design uses it **or a stated reason it does not**. "Didn't think of
it" is not a reason.

| Capability | Where used, or why not |
|---|---|
| `map` widget | The stage. Full-bleed, one operational layer plus a boundary reference layer. |
| `kpi` (+ `stat` + source) | The five strip numerals. The whole signature loop rests on this. |
| `stacked-bar` | The whole-response sector split, explicitly captioned as **not** following the view — because it cannot (see §7). |
| `sparkline` | **Deliberately not used.** A sparkline implies a time series, and the 3W **is not one**: consolidated presence registers lack activity start and end dates and persistent identifiers, and organisation names are not stable across releases by the publisher's own admission. A trend line here would be fabricated. The template names it; this design refuses it, and says so. |
| `table` | The uncovered-cell list, bound to the extent output, never truncated silently. |
| `legend` | The coverage-state key. `interactive: false` on purpose (§2.4). |
| `button` | The thirteen sector chips, each emitting `buttonClick` with an explicit `where`. |
| `text` | The basis line and the list note — the two places the limits are spelled out on screen. |
| `data-actions` | Quick actions on a selected cell (zoom / flash / view in table / export). |
| `print` | The PDF composition of the current board. |
| `share` | Deep link + embed snippet for the current view. |
| `layer-panel` / `basemap` controls | Present through the standard map-controls cluster (`mapControls`): one fixed cluster top-right, one drawer at a time beside it — **resizable** by its edge grip (drag or arrow keys, 260–520 px) — stopping above the chip row. `Esc` closes one layer per press: an open popup first, then the drawer, then the app's own steps (splash → record → sector). Stacking (map-controls 1.0.3): drawer 40 < popup 42 < cluster 43 < splash 60. |
| `filter` / `query` / `date-filter` panels | **Not used.** A query builder invites arbitrary SQL over a cell grid whose only honest slice is *sector*; and a second filter surface on one layer collides with the chips (§2.4). `date-filter` additionally has nothing to bind to — there is no time field. |
| `chart` / `carto` panels | **Not used.** Both read well as analytics chrome and both are owned as signature devices by siblings (a brushable-chart rail and a CARTO-style cross-filter list). This app's analytic surface is the strip. |
| `feature-info` | **Not used.** The cell popup carries the same content with less chrome, and a pinned detail pane pulls the design towards a record browser. |
| `swipe` | **Not used.** A two-pane compare of need beside presence is a sibling's device, and differencing two choropleths invites the cross-sector arithmetic the publisher forbids. |
| `bookmarks` | **Not used.** Saved viewpoints are a presentation device; the extent here is the user's question, not a curated tour. |
| `near-me` / `search` / `directions` / routing plugin / isochrones | **Not used — no travel axis** (§0.4, §1.1). There is nothing to route between and no distance claim to make. |
| `measure` / `draw` / `analysis` / `weighted-overlay` / processing (buffer, hexbin, hotspot, overlay) | **Not used.** Every one of them would *derive a new geography*, and this app renders published aggregates at the publisher's own administrative level **and never finer** — no downscaling, no dasymetric re-allocation, no interpolation. |
| `elevation` / `attachments` / `edit` | **Not used.** No terrain question, no media, and no write path exists in this category. |
| `status-bar` | **Not used.** Coordinates and scale are chrome the strip would compete with; the map's own scale control covers it. |
| `time-slider` plugin / `date-filter` / temporal `definitionExpression` | **Not used.** There is no time field to filter on and the lane is not a series (see `sparkline`). The two vintages are printed, not scrubbed. |
| Layout: `panel` | The right-docked uncovered-cell list, resizable, `dock: bottom` on phones. |
| Layout: `flow-row`, `grid`, `card`, `column` (`mode: fixed`) | The chip row, the numeral grid, the key, and the absolutely-positioned overlays on a full-bleed map. |
| Layout: `splitter` | **Not used.** A draggable split would demote the map from full-bleed, which is the template's whole silhouette. |
| Layout: `views` (tabs/slides) + `mapState` | **Not used.** A second view is a second question; this app answers one and the chips are the only axis. |
| Layout: `window` (modal) | **Not used.** The one thing worth interrupting for is the disclaimer, and `splash` does that better. |
| Layout: scroll pages / multi-page / `page-nav` | **Not used.** A narrative page is a sibling's device and this app is operational-now, not retrospective. |
| App shell: `header` / `footer` | **Not used — headerless by ruling.** The basis line does the work a footer would. |
| App shell: `splash` | Used. The screen-not-a-certification statement, shown **every session** (`once: false`) rather than once. |
| Animation (`animate`, `animateOptions`, `autoPlay`) | **Not used, and `autoPlay` is barred.** A self-advancing view is the unattended-watch-wall device this app must not reuse. Entrance motion on a board that recomputes on every pan would read as a refresh that did not happen. |
| DataSource linking (`sourceId` / `layerId` / `fromWidget`) | The spine. Five KPIs and the table all bind `fromWidget: "extent-cells"`, so they cannot disagree with each other or with the map. |
| DataSource kinds `File` / `Rest` / `Stream` | **Not used.** `Stream` in particular is barred — near-real-time is by refresh, never by streaming, and this build reads a dated snapshot. |
| `refreshIntervalSeconds` on a layer | **Deliberately zero.** A self-refreshing wall is the adjacent product's device; the strip recomputes on a change of extent **and on nothing else**. |
| Triggers used | `extentChange`, `buttonClick`, `rowSelect`, `recordsChange`. |
| Triggers not used | `categorySelect` / `rangeSelect` / `brush` (their emitters are the chart panels this design refuses), `filterChange` (the chips carry an explicit `where` instead), `sketchComplete` / `mapClick` / `timer` / `viewChange` / `pageChange` (no sketch, no timer, one page). |
| Actions used | `filter`, `zoomTo`, `flash`, `showStatistics`, `setUrlParam`. |
| Actions not used | `viewInTable` (the table is always on screen), `showHide` (nothing hides), `message` (a toast is an interrupt, and interrupts belong to the watch wall), `navigate` / `refresh` / `selectByGeometry` / `updateRecord` (one page; no refresh; no sketch; **no write path, ever**). |
| Arcade `valueExpression` | **Not used.** The four coverage states are materialised as a real field at build time so that the map, the table, the popup and every export read the *same* column. A renderer-only expression would let the map and the CSV disagree. |
| Export: `print` PDF, `table` CSV/GeoJSON, `share` link | All three used. Every exported row carries `coverage_state`, `presence_period`, `needs_period` and `basis` as **columns**, because the CSV writer has no provenance-preamble hook (§7) and a caveat that does not ride in the data is a caveat that does not ride at all. |
| Export: atlas / feature report | **Not used.** An atlas of 401 districts is a document nobody reads, and a per-feature report is the hearing-packet shape a sibling owns. |
| Theme: structured `ThemeSpec` (roles, type scale, motion, states) | Used, §2.5, with measured contrast in both modes. |
| **i18n / bilingual** | **Deliberately not used: English-only product decision** (§0.3). No `lang-switch`, no Arabic locale, no RTL mirroring, no bilingual aliases or labels; LTR throughout. |
| Backend portability | Runs identically on Strata Serve and on ArcGIS **because it never writes**. The build ships GeoJSON/GeoParquet, so it also runs with no server at all. |

### 2.7 New widget — `extent-cells`

The template's named wire is `extentChange → showStatistics`. **In the shipped core the map does not emit
`extentChange`** (§7, harvested), and `showStatistics` re-emits the trigger on the bus rather than narrowing
a data source — so neither half of *"pan the map and the numerals recompute"* exists end to end today. Rather
than fall back to a static dashboard, the silhouette is kept and the gap is closed by **one** app-local
widget, delivered inside the same contract as every other widget.

**New widget block.**

- **Registry key** — `extent-cells`.
- **Purpose** — read the cells currently rendered on a named map layer and publish them as an output data
  source, so any widget can bind to *"what is on screen"*.
- **Delivery path** — app-local. Shipped with the app and registered via
  `<StrataApp registry={{ "extent-cells": ExtentCells }}>`. No core change. Promote later only if a second
  recipe needs it.
- **Props** — `mapId?` (defaults to the first map), `layerId` (the operational layer to read), `fields`
  (the attribute columns to publish), `debounceMs?` (default 150).
- **How it reads** — reaches the map through the app's MapRegistry (`useMapInstance(mapId)`), subscribes to
  `moveend`, and on each settle calls `queryRenderedFeatures` for that layer, de-duplicating by
  `adm2_pcode|sector_code`.
- **Emitted triggers** — `extentChange` with `{ bbox }`, and `recordsChange` with the de-duplicated rows.
  Both are existing `StrataTriggerType` values, emitted with this widget's `id` as the source.
- **Honored actions** — subscribes to the bus for `filterChange` and re-reads, so a chip's filter and the
  strip cannot fall out of step. It drives nothing directly; all cross-widget behaviour stays in
  `connections`.
- **`dataSource` shape** — binds `{ layerId: "cells" }` for its field schema, and publishes an output others
  consume as `{ fromWidget: "extent-cells" }`.
- **Visual contract** — renders a zero-height live region announcing *"N cells in view"* to a screen reader
  and nothing else; styled with `--strata-*` tokens only.
- **The fallback, so the design ships either way** — replace it with a `placeholder` labelled
  *"extent recompute not wired"*, bind the five KPIs to `{ layerId: "cells" }` instead of the output, and
  **change every strip caption from "in view" to "whole response"**. The board then tells the truth about
  itself: it is a response-level scoreboard with a map, and the template's live half is missing. That
  degradation is recorded in §7 and must never ship silently.

**Why no other registry widget can do this.** `kpi`/`gauge` recompute from a source's own filter and
selection events, never from map extent; `filter`/`query` produce SQL, and an extent is not expressible as
SQL over a layer with no bbox columns; `table` shows a source's filtered view but does not narrow it
spatially. The existing surface was exhausted before the escape hatch was used.

---

## 3. Data sources

Three published lanes, one join key, nothing generated. All three are **CC BY-IGO**, all three are read as a
**dated snapshot carried inside the perimeter**, and the retrieval date sits on screen beside every number.

| Layer / lane | Role in the app | Authority | URL | Fields used | Vintage | The trap |
|---|---|---|---|---|---|---|
| **Operational presence (3W)** | The actor lane. Distinct reporting organisations per **sector × district**. Its *absence* in a cell is the protagonist. | OCHA Afghanistan, standardised by OCHA's Centre for Humanitarian Data | `https://hapi.humdata.org/api/v2/coordination-context/operational-presence?location_code=AFG&admin_level=2&output_format=csv` | `admin1_code`, `admin1_name`, `admin2_code`, `admin2_name`, `org_acronym`, `org_name`, `org_type_description`, `sector_code`, `sector_name`, `reference_period_start`, `reference_period_end`, `resource_hdx_id` | 2026-01-01 → 2026-03-31 (quarterly) | **T3** the endpoint refuses every request without an `app_identifier`, and **T2** accepts any base64 `name:email` pair unverified — so it is a usage label, not a credential, and must never be treated as authentication. **T7** the CSV carries **two columns the JSON does not**. **T9** organisation names are not stable across releases by the publisher's own statement, so nothing may be trended. |
| **People in need (PiN)** | The denominator. Counted need per **sector × district**. | OCHA Humanitarian Programme Cycle Tools — *Global Humanitarian Programme Cycle, Humanitarian Needs* | `https://hapi.humdata.org/api/v2/affected-people/humanitarian-needs?location_code=AFG&admin_level=2&population_status=INN&output_format=csv` | `admin2_code`, `sector_code`, `sector_name`, `category`, `population_status`, `population`, `reference_period_start`, `reference_period_end`, `resource_hdx_id` | HNO 2025: 2025-01-01 → 2025-12-08 (the 2024 release is served **alongside** it) | **T14** two releases coexist in one response and summing across them double-counts — the build pins one `resource_hdx_id`. **T15** the `category=total` filter is a **substring match** and returns `Total - Iran (District of Return)` and four others; the exact `total` row must be selected client-side. **T16** the category vocabulary is free text mixing gender, age, disability and population group — never sliced (§0.4). **T18** the publisher states the PiN must **not** be summed across sectors. |
| **Administrative boundaries (COD-AB), admin 2** | The geometry, and the join key. 401 districts. | OCHA Field Information Services Section — *Afghanistan – Subnational Administrative Boundaries* | `https://data.humdata.org/dataset/4c303d7b-8eae-4a5a-a3aa-b2331fa39d74/resource/330aad34-2254-4622-afac-e98ace1524ae/download/afg_admin_boundaries.geojson.zip` → member `afg_admin2.geojson` | `adm2_pcode`, `adm2_name`, `adm1_pcode`, `adm1_name`, `adm0_pcode`, `valid_on`, `version`, `unittype`, `lang` | v03, `valid_on` 2025-06-01 | **T19** the property names are **lower-case** (`adm2_pcode`), not the upper-case form the convention's documentation uses. **T21** `adm2_name1` is a Dari/Pashto column — bind `adm2_name` (§0.3). **T22** `center_lat`/`center_lon` are **null on all 401 features**, so there is no published centroid and none may be fabricated. |
| *Health-facility register* | *Considered for a facility reference layer* | healthsites.io | `https://healthsites.io/api/v3/facilities/?country=Afghanistan` | — | — | **T23 — DISQUALIFIED.** Returns `{"detail":"API key is needed"}` / HTTP 403. A keyed provider cannot be called from inside a customer perimeter, so it is out for the deployed product. **The lane is not replaced and not generated: the app simply has no facility layer**, and this is stated rather than worked around. |
| *COD ArcGIS service host* | *Considered as a live geometry service* | ITOS / University of Georgia | `https://codgis.itos.uga.edu/arcgis/rest/services` | — | — | **T24 — DEAD.** `Could not resolve host`. The boundary lane is therefore a file, not a service — which is what the perimeter rule wanted anyway. |

**The derived layer the app actually renders — `cells`.** Built in §5 from the three lanes above, published by
this project, and therefore the one place `OBJECTID` may be assumed (§4 T20 is the reason it may not be
assumed anywhere else).

| Field | Type | Meaning |
|---|---|---|
| `OBJECTID` | int | 1…4812. Synthesised by this build. |
| `adm2_pcode`, `adm2_name`, `adm1_pcode`, `adm1_name` | string | From COD-AB. English names only. |
| `sector_code`, `sector_name` | string | The standardised sector, from the two lanes' shared vocabulary. |
| `orgs_reporting` | int | Distinct `org_acronym` in this cell. `0` where the sector publishes presence and none reports here. |
| `pin_total` | int \| null | Counted people in need. **`null` renders "no estimate", never 0.** |
| `pin_unattended` | int | `pin_total` where `coverage_state = 'uncovered'`, else `0`. Never populated for a `null` PiN. |
| `coverage_state` | string | `uncovered` · `covered` · `not_reported` · `no_estimate`. Materialised, not computed in a renderer. |
| `is_uncovered`, `is_not_reported`, `is_no_estimate` | int (0/1) | So the strip's honesty counters are a `sum`, not a client-side scan. |
| `presence_period`, `needs_period` | string | The two vintages, per row, because they differ. |
| `presence_resource_id`, `needs_resource_id` | string | The exact published resource each figure came from. |
| `basis` | string | `"Geographic screen — not a certification. Reported presence; no reporting actor is not no actor."` Rides in every export. |

**Delivery route.** All three lanes are retrieved **once**, converted to a single EPSG:4326 GeoJSON (and a
GeoParquet twin for a Strata Serve deployment), and served from inside the perimeter. **No runtime call
leaves the network.** The live API is acceptable for a public demo only and is labelled as such; the
deployed product uses the snapshot, because the API is an outbound call to a third party carrying the
customer's query (§4 T1–T3).

---

## 4. Verify each URL first (terminal)

*Probed 2026-08-25. Every response below is literal — copied from the terminal, not summarised. Traps are
numbered `T1…T24` and are cited by §2, §3, §5 and §6.*

Throughout, `$ID` is the base64 `application:email` pair the API requires. It is **not** a secret and **not**
a credential — T2 proves it is unvalidated.

```
ID=$(printf 'strata-humanitarian-response-map:hapi-probe@example.org' | base64 -w0)
B=https://hapi.humdata.org/api/v2
```

### 4.1 Reachability and the access model

```
$ curl -s -o /dev/null -w "%{http_code} %{time_total}s\n" --max-time 25 \
    "https://hapi.humdata.org/api/v2/util/version"
200 5.285314s
```

```
$ curl -s "https://hapi.humdata.org/openapi.json" | head -c 380
{"openapi":"3.1.0","info":{"title":"HDX HAPI","description":"\nThe Humanitarian API (HDX HAPI) is a
service of the \n<a href=\"https://data.humdata.org\">Humanitarian Data Exchange (HDX)</a>, part of
OCHA's \n<a href=\"https://centre.humdata.org\">Centre for Humanitarian Data</a>.\n\n... All queries
require an `app_identifier` which can be supplied as a query parameter or as a header
(`X-HDX-HAPI-APP-IDENTIFIER`). The `app_identifier` is simply a base6
```

> **T1 — every query is an outbound call to a third-party cloud service, and it is not anonymous.** The
> `app_identifier` is required on every endpoint. **Consequence for the deployed product: the live API
> disqualifies itself inside a customer perimeter** — not because it is key-gated in the secret-key sense,
> but because it is an outbound call carrying the customer's query. §3's delivery route is a snapshot.

```
$ curl -s -w "\nHTTP %{http_code}\n" \
    "$B/coordination-context/operational-presence?location_code=AFG&limit=1"
{"error":"Invalid app identifier"}
HTTP 403
```

```
$ echo $ID
c3RyYXRhLWh1bWFuaXRhcmlhbi1yZXNwb25zZS1tYXA6aGFwaS1wcm9iZUBleGFtcGxlLm9yZw==
$ curl -s -w "\nHTTP %{http_code}\n" \
    "$B/coordination-context/operational-presence?location_code=AFG&limit=2&app_identifier=$ID"
{"data":[{"location_code":"AFG","location_name":"Afghanistan","admin1_code":"AF01","admin1_name":"Kabul",
"admin2_code":"AF0101","admin2_name":"Kabul","admin_level":2,
"resource_hdx_id":"b88f11d7-05bb-4c2a-8dcd-9c9d22767634","org_acronym":"ADWSO",
"org_name":"Afghanistan Development & Welfare Services Organization","sector_code":"PRO",
"sector_name":"Protection","reference_period_start":"2026-01-01T00:00:00",
"reference_period_end":"2026-03-31T23:59:59","org_type_code":"441","org_type_description":"National NGO"},
{"location_code":"AFG",...,"org_acronym":"AKHS","org_name":"Aga Khan Health Service","sector_code":"NUT",
"sector_name":"Nutrition",...,"org_type_code":"437","org_type_description":"International NGO"}]}
HTTP 200
```

> **T2 — the `app_identifier` is a usage label, not authentication.** The address above was invented for the
> probe and was never registered; the service accepted it and returned data. **Never treat it as a
> credential, never store it as one, and never present it to a customer as access control.**

> **T3 — no identifier, no data.** The bare request returns `403 {"error":"Invalid app identifier"}`. Any
> build that "just fetches the endpoint" fails closed, which is at least honest — but it fails.

**CORS posture, probed with an `Origin` header.**

```
$ curl -sI -H "Origin: http://localhost:8041" "$B/util/version?app_identifier=$ID" \
    | grep -i "access-control\|HTTP/"
HTTP/1.1 200 OK
Access-Control-Allow-Origin: *

$ curl -sI -X OPTIONS -H "Origin: http://localhost:8041" \
    -H "Access-Control-Request-Method: GET" "$B/coordination-context/operational-presence" | head -3
HTTP/1.1 403 Forbidden
Date: Tue, 25 Aug 2026 08:09:24 GMT
Content-Type: application/json
```

> **T4 — the CORS posture is a trap with a sharp edge.** A simple `GET` with the identifier **as a query
> parameter** is allowed (`Access-Control-Allow-Origin: *`, no preflight). Passing it as the documented
> `X-HDX-HAPI-APP-IDENTIFIER` **header** makes the request non-simple, which triggers a preflight — and the
> preflight is rejected **403** because it carries no identifier. The header form works from `curl` and
> fails from a browser. Use the query-parameter form, or the snapshot.

```
$ curl -sI -H "Origin: http://localhost:8041" -A "Mozilla/5.0" \
    "https://data.humdata.org/dataset/4c303d7b-.../download/afg_admin_boundaries.geojson.zip" \
    | grep -i "access-control\|HTTP/\|content-type"
HTTP/1.1 302 Found
Content-Type: text/html; charset=utf-8
Access-Control-Allow-Origin: https://data.humdata.org
```

> **T5 — the boundary download is not browser-fetchable cross-origin.** It 302-redirects and its `ACAO` is
> the publisher's own origin only. `curl` works; a browser will not. This is a second, independent reason the
> geometry lane ships as a file in the build rather than as a runtime fetch.

### 4.2 Which responses can carry this application at all

```
$ curl -s "$B/metadata/location?app_identifier=$ID&limit=10000&has_hrp=true"
HRP locations: 20
AFG BFA CMR CAF TCD COL COD HTI MLI MOZ MMR NER NGA SOM SSD SDN SYR UKR VEN YEM
```

For each, a `limit=1` probe of both lanes at each admin level:

```
ISO   OP@2  OP@1                 OPperiod  ND@2                 NDperiod
AFG    yes     -   2026-01-01..2026-03-31   yes   2024-01-01..2024-12-31
BFA    yes     -   2025-01-01..2025-02-28     -
CMR    yes     -   2025-01-01..2025-12-31   yes   2025-01-01..2025-12-08
CAF    yes     -   2026-01-01..2026-03-31   yes   2025-01-01..2025-12-08
TCD      -   yes                            yes   2025-01-01..2025-12-08
COL    yes     -   2026-01-01..2026-06-30     -
COD    yes     -   2026-02-01..2026-02-28     -
HTI    yes     -   2026-06-01..2026-06-30   yes   2025-01-01..2025-12-08
MLI    yes     -   2025-04-01..2025-06-30   yes   2024-01-01..2024-12-31
MOZ    yes   yes   2026-01-01..2026-05-31   yes   2024-01-01..2024-12-31
MMR      -     -                              -
NER    yes     -   2025-10-01..2025-10-31   yes   2024-01-01..2024-12-31
NGA    yes     -   2025-07-01..2025-09-30   yes   2025-01-01..2025-12-08
SOM    yes     -   2025-01-01..2025-12-31   yes   2024-01-01..2024-12-31
SSD      -     -                            yes   2025-01-01..2025-12-08
SDN    yes     -   2026-01-01..2026-06-30   yes   2025-01-01..2025-12-08
SYR    yes     -   2026-01-01..2026-05-31     -
UKR      -     -                            yes   2025-01-01..2025-12-08
VEN    yes     -   2025-01-01..2025-12-02   yes   2024-01-01..2024-12-31
YEM    yes     -   2026-01-01..2026-05-31   yes   2024-01-01..2024-12-31
```

> **T6 — the application's own cell is not computable in 8 of the 20 planned responses.** Only **12** carry
> both lanes at admin 2 (AFG, CMR, CAF, HTI, MLI, MOZ, NER, NGA, SOM, SDN, VEN, YEM). Four carry presence but
> no admin-2 needs (BFA, COL, COD, SYR); three carry needs but no admin-2 presence (TCD, SSD, UKR); and
> **Myanmar carries neither lane at any level** — the live confirmation of the publisher's own statement that
> some operations are excluded because the data "is not produced or too sensitive to share". **A response
> whose two lanes do not meet at the same level is not aggregated upward to force a join — the app says the
> cell is not computable.** This is a design input, not a failure.

> **T7 — the two lanes never share a vintage, and the gap is not small.** For the response this build reads,
> presence is a 2026 Q1 quarter and the needs release is the HNO of the previous year. **Every number carries
> the reference period of its own lane**, on screen and in every exported row.

### 4.3 The presence lane — identity, count, paging, field reality

```
$ python sweep — full paged pull, location_code=AFG
OP rows: 10097
OP admin_levels: Counter({2: 10097})
OP ref periods: Counter({('2026-01-01', '2026-03-31'): 10097})
OP sectors: Counter({'PRO': 2365, 'NUT': 1833, 'HEA': 1712, 'FSC': 1596,
                     'EDU': 890, 'SHL': 881, 'WSH': 820})
OP distinct admin2: 401
OP distinct orgs (acronym): 309 | by name: 309
OP null admin2: 0
OP resource ids: Counter({'b88f11d7-05bb-4c2a-8dcd-9c9d22767634': 10097})
```

**The real page size — ask above the cap and read what comes back.**

```
$ curl -s -w "\nHTTP %{http_code}\n" "$B/coordination-context/operational-presence?location_code=AFG&limit=20000&app_identifier=$ID"
{"detail":[{"type":"less_than_equal","loc":["query","limit"],"msg":"Input should be less than or equal
to 10000","input":"20000","ctx":{"le":10000}}]}
HTTP 422
```

```
$ curl ... "&limit=10000&offset=0&output_format=csv"   → HTTP 200 bytes=2206791  lines=10001
$ curl ... "&limit=10000&offset=10000&output_format=csv" → HTTP 200 bytes=21084   lines=98
```

> **T8 — the page size is exactly 10,000 and the API refuses to be asked for more.** 10,000 + 97 = 10,097,
> which matches the paged pull. A build that requests one page and stops loses 97 rows silently — and those
> 97 are one whole province (Nimroz). **Page, and assert the total.**

**The CSV and the JSON are not the same schema.**

```
$ curl -s "$B/coordination-context/operational-presence?location_code=AFG&limit=3&output_format=csv&app_identifier=$ID"
location_code,location_name,admin1_code,admin1_name,admin2_code,admin2_name,provider_admin1_name,
provider_admin2_name,admin_level,resource_hdx_id,org_acronym,org_name,sector_code,sector_name,
reference_period_start,reference_period_end,org_type_code,org_type_description
AFG,Afghanistan,AF01,Kabul,AF0101,Kabul,Kabul,Kabul,2,b88f11d7-05bb-4c2a-8dcd-9c9d22767634,ADWSO,
Afghanistan Development & Welfare Services Organization,PRO,Protection,2026-01-01 00:00:00,
2026-03-31 23:59:59,441,National NGO
```

> **T9 — the CSV carries 18 columns; the JSON carries 16.** `provider_admin1_name` and
> `provider_admin2_name` exist **only** in the CSV. They are the *reporting partner's own spelling* of the
> place, and they are not clean: one row in the second page reads
> `admin2_name = Chakhansur` but `provider_admin2_name = ChAKAHnsur`. **Never name-match. Join on the
> p-code.** A recipe that develops against the JSON and deploys from the CSV also gets two unexpected
> columns.

**Organisation identity.**

```
OP distinct orgs (acronym): 309 | by name: 309
```

> **T10 — acronym and name agree one-to-one in this release, and that is a property of this release, not of
> the lane.** The publisher states it cannot guarantee organisation consistency over time. The app counts
> **distinct reporting organisations in a cell** at one reference period and refuses every other arithmetic:
> no trend, no footprint, no league table (§0.4).

**Corroboration — the publisher's raw file, read independently.**

```
$ curl -sL ".../afghanistan-3w-operational-presence-january-march-2026.csv" -o op_direct.csv
HTTP 200 bytes=1548973     rows: 10099

$ head -3 op_direct.csv
REGION,PROVINCE,PROV_CODE,DISTRICT,DIST_CODE,ORG_ACRONYM,ORG_NAME,ORG_TYPE,CLUSTER_SECTOR_CODE,
CLUSTER_SECTOR_NAME,Question
#region+name,#adm1+name,#adm1+code,#adm2+name,#adm2+code,#org +acronym,#org +name,#org +type +name,
#sector +cluster +code,#sector +cluster +name,
Capital,Kabul,AF01,Kabul,AF0101,APBHO,Afghan Peace Builders Humanitarian Organization,EDUCATION_OP,
Operational Presence: Education in Emergencies,OP

$ python — parsed
parsed rows (incl HXL row): 10098   data rows: 10097
raw CLUSTER_SECTOR_CODE vocabulary:
   EDUCATION_OP 890      ESNFI_OP 881      FSAC_OP 1596     HEALTH_OP 1712
   NUTRITION_OP 1833     PROTECTION_OP 2365                 WASH_OP 820
raw ORG_TYPE vocabulary: Counter({'National NGO': 4787, 'International NGO': 3238,
                                  'United Nations': 2069, '': 3})
distinct DIST_CODE: 401     distinct ORG_ACRONYM: 309
```

> **T11 — two independent routes agree row for row.** 10,097 data rows both ways, 401 districts both ways,
> 309 organisations both ways, and every per-sector count identical (`EDUCATION_OP 890` = `EDU 890`,
> `WASH_OP 820` = `WSH 820`, and so on through all seven). *One probe is not evidence* — this is the second
> route, and it agrees. **The counts in §2 rest on both.**

> **T12 — but the raw publisher file is NOT interchangeable with the standardised lane, and swapping them
> silently breaks the join.** Three reasons, all visible above: **(a)** its second line is a **HXL hashtag
> row**, not data — a naive CSV reader gains a phantom record whose every value begins with `#`; **(b)** its
> sector vocabulary is the country's own (`EDUCATION_OP`, `ESNFI_OP`, `FSAC_OP`, `WASH_OP`), which will not
> join to the needs lane's standardised `EDU`/`SHL`/`FSC`/`WSH`; **(c)** its p-code columns are `DIST_CODE`
> and `PROV_CODE`. **This is precisely why the standardised lane exists**, and the build reads that one.
> `ORG_TYPE` is additionally blank on 3 rows — a published field can be empty.

### 4.4 The needs lane — the denominator, and three ways to get it wrong

```
$ curl -s "$B/affected-people/humanitarian-needs?location_code=AFG&admin_level=2&limit=2&app_identifier=$ID"
{"data":[{"location_code":"AFG",...,"admin2_code":"AF0101","admin2_name":"Kabul","admin_level":2,
"resource_hdx_id":"8e3931a5-452b-4583-9d02-2247a34e397b","sector_code":"FSC","category":"Adult",
"population_status":"INN","population":702019,"reference_period_start":"2024-01-01T00:00:00",
"reference_period_end":"2024-12-31T23:59:59","sector_name":"Food Security"},
{... "population_status":"TGT","population":702019 ...}]}
```

```
$ full paged pull, per sector, population_status=INN, admin_level=2
HEA 10136 · NUT 14291 · PRO 94517 · FSC 22487 · EDU 5267 · SHL 20933 · WSH 18047 · Intersectoral 22884
TOTAL INN rows admin2: 208562
resources: Counter({'8e3931a5-452b-4583-9d02-2247a34e397b': 107971,
                    '22093993-e23b-45c8-b84f-61e4a414ebbb': 100591})
periods:   Counter({('2024-01-01','2024-12-31'): 107971, ('2025-01-01','2025-12-08'): 100591})
exact category=='total' rows: 9409
  by resource: Counter({'8e3931a5-...': 4716, '22093993-...': 4693})
```

> **T13 — 208,562 rows describe 4,693 cells.** The lane is exploded by a free-text `category` column. A build
> that sums `population` over the response inflates the denominator by roughly **forty-fold**.

> **T14 — two releases are served in the same response and they overlap completely.** The 2024 HNO and the
> 2025 HNO both answer for the same districts and sectors. The build **pins one `resource_hdx_id`**
> (`22093993-e23b-45c8-b84f-61e4a414ebbb`, HNO 2025) and prints it. With the release pinned, cells are
> unique: `cells: 4693 | cells with >1 row: 0`.

**The `category` filter does not mean what it says.**

```
$ curl -s "$B/affected-people/humanitarian-needs?location_code=AFG&admin_level=2&population_status=INN\
&category=all&sector_code=HEA&limit=3&app_identifier=$ID"
{"data":[]}

$ curl -s "...&category=total&sector_code=HEA&limit=20&output_format=csv..." | cut -d, -f12,13,14 | sort -u
Total - Border / EC,INN,14500
Total - Iran (District of Return),INN,1548
Total - Iran (District of Return),INN,70493
Total - Pakistan (District of Return),INN,26864
Total - Temporary Sites,INN,510
```

> **T15 — `category=total` is a case-insensitive SUBSTRING match, not an exact one.** It returns
> `Total - Iran (District of Return)`, `Total - Pakistan (District of Return)`, `Total - Border / EC` and
> `Total - Temporary Sites` alongside the row actually wanted. Summing what the filter returns
> double-counts every returnee and displacement sub-total into the denominator. **The exact `total` row must
> be selected client-side**, and this build does.

```
$ distinct categories in one 500-row sample (AFG · HEA · INN)
Counter({'Children': 32, 'Elderly': 32, 'People with Disabilities': 32, 'total': 32, 'Adult': 21,
'Adult - Female': 21, 'Adult - Female - Iran (District of Return)': 20, ...,
'Adults': 12, 'Boys': 12, 'Girls': 12, 'Men': 12, 'Women': 12,
'Adult - Female - Border / EC': 1, 'Total - Temporary Sites': 1})
```

> **T16 — the category vocabulary is free text and it mixes at least four axes** — age band, gender,
> disability status and population group — with two competing spellings of the same idea in one column
> (`Adult`/`Adults`, `Children`/`Boys`+`Girls`). **This is why §0.4 forbids slicing by it**: the field is not
> a controlled dimension, and thin cells sliced by it are demographically identifiable.

> **T17 — `population_status` is a vocabulary, and `INN` is the only one this app reads.** `INN` (in need)
> and `TGT` (targeted) coexist and are frequently **identical** for the same cell — Kabul FSC Adult returns
> `702019` for both. A build that reads `TGT` thinking it is need, or that mixes the two, produces a number
> that is neither.

> **T18 — the publisher's own rule, and the app obeys it: the PiN must not be summed across sectors.** The
> intersectoral figure is the **highest** sector figure, never the sum. **The app renders per-sector cells and
> has no grand total across sectors**, and no arrangement of the UI offers one.

### 4.5 The geometry lane and the join

```
$ curl -s "https://data.humdata.org/api/3/action/package_show?id=cod-ab-afg"
title: Afghanistan - Subnational Administrative Boundaries
org: OCHA Field Information Services Section (FISS)
license: Creative Commons Attribution for Intergovernmental Organisations (CC BY-IGO)
dataset_date: [2025-06-01T00:00:00 TO 2025-06-01T23:59:59] | last_modified: 2026-04-25T09:02:03
  - afg_admin_boundaries.gdb.zip      [Geodatabase]  5091504
  - afg_admin_boundaries.shp.zip      [SHP]         12360257
  - afg_admin_boundaries.geojson.zip  [GeoJSON]     14418882
  - afg_admin_boundaries.xlsx         [XLSX]          156335
```

```
$ unzip -l afg_ab.geojson.zip
afg_admin0.geojson        1536294      afg_admin1.geojson       8730974
afg_admin2.geojson       18160451      afg_admincapitals.geojson 359573
afg_adminlines.geojson   10028495      afg_adminpoints.geojson   381673
afg_regionlines.geojson   1474574      afg_regionpoints.geojson    8375
afg_regions.geojson       4480185
```

```
$ python — afg_admin2.geojson
type: FeatureCollection | features: 401
crs: {'type': 'name', 'properties': {'name': 'urn:ogc:def:crs:OGC:1.3:CRS84'}}
geometry types: Counter({'Polygon': 401})
property keys: ['adm2_name','adm2_name1','adm2_name2','adm2_name3','adm2_pcode','adm1_name','adm1_name1',
 'adm1_name2','adm1_name3','adm1_pcode','adm0_name','adm0_name1','adm0_name2','adm0_name3','adm0_pcode',
 'valid_on','valid_to','area_sqkm','version','lang','lang1','lang2','lang3','adm2_ref_name',
 'regionname_en','regioncode','unittype','center_lat','center_lon','region_name1']
   adm2_name = 'Khash'      adm2_pcode = 'AF1705'    adm1_name = 'Badakhshan'   adm1_pcode = 'AF17'
   valid_on  = '2025-06-01' version    = 'v03'       lang = 'en'   lang1 = 'prs'
   center_lat = None        center_lon = None
distinct adm2_pcode: 401
valid_on:  Counter({'2025-06-01': 401})
version:   Counter({'v03': 401})
unittype:  Counter({'District': 367, 'Provincial Centre': 33, 'Capital': 1})
center_lat populated: 0
```

> **T19 — the property names are lower-case.** `adm2_pcode`, not `ADM2_PCODE`. The convention's own
> documentation and most published examples use the upper-case form, and a build that writes the documented
> name binds nothing and renders an empty map.

> **T20 — THERE IS NO OBJECT-ID FIELD, AND NONE MAY BE ASSUMED.** These are files, not a feature service:
> there is no `objectIdFieldName` to read and **no column named `OBJECTID`** anywhere in the schema. The
> nearest thing to a stable key is `adm2_pcode`, which is a **string**. The build therefore **synthesises**
> the OID for the derived layer it publishes (§3), and every selection is made on that synthesised OID, never
> on an assumed one. Selecting on a guessed OID field highlights the wrong feature, silently.

> **T21 — four name columns per level, and only one is English.** `adm2_name` is English (`lang = en`);
> `adm2_name1` is Dari (`lang1 = prs`). Under the English-only ruling (§0.3) the app binds `adm2_name` and
> nothing else. `adm2_ref_name` is null throughout.

> **T22 — `center_lat` and `center_lon` are null on all 401 features.** There is no published centroid.
> None is computed and none is fabricated — this application never needs a point, which is one more reason
> it carries no travel axis.

**The join, asserted rather than assumed.**

```
$ python — join presence -> geometry on p-code
geometry admin2 features: 401 | distinct adm2_pcode: 401
presence distinct admin2_code: 401
in geometry: 401     missing from geometry: []
geometry units with NO presence row: 0
admin1 features: 34
```

> **The join is total in both directions — 401 of 401, with nothing dropped on either side.** This assertion
> is a suite case in §6, because a join that silently returns nothing looks exactly like a data gap, and an
> app that renders "no estimate" honestly must also *prove* its join or a binding bug ships dressed as
> candour.

### 4.6 The cell grid — the app's own numbers, computed from the above

```
$ python cells.py
presence rows: 10097 | needs INN rows pulled: 208562
chosen needs release: ('2025-01-01', '2025-12-08', '22093993-e23b-45c8-b84f-61e4a414ebbb')
exact category=='total' rows in chosen release: 4693
  cells: 4693 | cells with >1 row: 0
  needs sectors: ['EDU','FSC','HEA','Intersectoral','NUT','PRO','PRO-CPN','PRO-GBV','PRO-HLP',
                  'PRO-MIN','SHL','WSH']
  needs distinct admin2: 401
presence sectors: ['EDU','FSC','HEA','NUT','PRO','SHL','WSH']
geometry units: 401
cell grid sectors: 12

TOTAL CELLS: 4812
by state: Counter({'covered': 2414, 'not_reported': 2005, 'uncovered': 267, 'no_estimate': 126})

UNCOVERED cells: 267
 unattended need (sum pin): 5,703,633

sector uncovered cells  unattended need  covered cells  no_estimate
EDU                 76        1,261,305            324            1
FSC                 12          355,334            388            1
HEA                 25          652,028            301           75
NUT                  0                0            400            1
PRO                  0                0            400            1
SHL                 74          726,743            326            1
WSH                 80        2,708,223            275           46

not_reported sectors (in needs, absent from presence):
  ['Intersectoral', 'PRO-CPN', 'PRO-GBV', 'PRO-HLP', 'PRO-MIN']
```

> **The two sector vocabularies do not match, and the mismatch is a finding rather than a nuisance.** The
> needs lane publishes **12** sectors; the presence lane publishes **7**. Five sectors carry counted need with
> **no published presence lane at all** — Intersectoral, Child Protection, Gender-Based Violence,
> Housing/Land/Property and Mine Action. Their 2,005 cells render **`not_reported`**, visually and textually
> distinct from a counted zero. **Painting them as uncovered would be the single defect this product cannot
> survive.**

> **`HEA` has 75 districts with no published health PiN and `WSH` has 46.** Those render **"no estimate"**,
> never `0` — and they are the largest such holes on the board, which means the health reader is the one most
> exposed to the mistake the rule prevents.

### 4.7 The two sources that disqualified themselves

```
$ curl -s -o /dev/null -w "HTTP %{http_code} ct=%{content_type}\n" \
    "https://healthsites.io/api/v3/facilities/?country=Afghanistan&page=1"
HTTP 403 ct=application/json
$ curl -s "https://healthsites.io/api/v3/facilities/?country=Afghanistan&page=1"
{"detail":"API key is needed"}
```

> **T23 — the health-facility register requires an API key and is therefore out for the deployed product.**
> A keyed provider cannot be called from inside a customer perimeter. **The lane is not replaced, not
> substituted and not generated: this application ships with no facility layer**, and says so. A facility-
> anchored accessibility read is in any case a device this app is barred from (§1.1).

```
$ curl -sS --max-time 25 "https://codgis.itos.uga.edu/arcgis/rest/services?f=json"
curl: (6) Could not resolve host: codgis.itos.uga.edu
HTTP 000
```

> **T24 — the ArcGIS host most published guidance names for these boundaries does not resolve.** Probed
> three times over the session with the same result. The boundary lane is a **file**, which the perimeter
> rule wanted anyway.

**One observation that is not a data probe.** Individual dataset *web pages* on the publisher's portal
returned HTTP 403 to a machine fetch during the study phase; on 2026-08-25 the same host answered `200` to
`package_show` and served every download above. That is front-end bot control varying over time, not an
endpoint property. **It is recorded so a future probe that meets a 403 does not conclude the lane is dead —
retry, and probe more than once before declaring anything dead.**

### 4.8 Trap index

| | Trap | Bites |
|---|---|---|
| T1 | Every query is an outbound third-party call; the API disqualifies itself inside a perimeter | §3 delivery route, §5 |
| T2 | `app_identifier` is unvalidated — a usage label, never a credential | §5 |
| T3 | No identifier ⇒ `403 Invalid app identifier` | §5 |
| T4 | Query-param identifier is CORS-simple; the **header** form triggers a preflight that is rejected 403 | §5, §6 |
| T5 | Boundary download 302s and its `ACAO` is the publisher's origin only — not browser-fetchable | §5 |
| T6 | 8 of 20 planned responses cannot compute the cell; Myanmar carries neither lane | §2.0, §6 |
| T7 | The two lanes never share a vintage | §2.3 basis line, §6 |
| T8 | Page size is exactly 10,000 and `limit>10000` is a 422 | §5, §6 |
| T9 | CSV has 18 columns, JSON has 16; `provider_*` names are misspelled — never name-match | §5 |
| T10 | Organisation identity is not stable across releases — no trend, ever | §0.4, §6 |
| T11 | Two independent routes agree row for row (the corroboration, not a defect) | §2.1, §6 |
| T12 | The raw publisher CSV has a HXL row, a different sector vocabulary and different p-code columns | §5 |
| T13 | 208,562 rows describe 4,693 cells — naive summing inflates ~40× | §5 |
| T14 | Two HNO releases coexist and overlap; pin one `resource_hdx_id` | §5, §6 |
| T15 | `category=total` is a **substring** match and pulls in four sub-totals | §5, §6 |
| T16 | The category column is free text mixing four axes — never slice by it | §0.4 |
| T17 | `INN` and `TGT` coexist and are often identical — read `INN` only | §5, §6 |
| T18 | PiN must never be summed across sectors | §2.1, §6 |
| T19 | COD-AB property names are lower-case | §5 |
| T20 | **No OID field exists and none may be assumed**; the p-code is a string | §3, §5, §6 |
| T21 | Four name columns per level; only `adm2_name` is English | §0.3, §5 |
| T22 | `center_lat`/`center_lon` null on all 401 — no published centroid | §5 |
| T23 | healthsites.io requires an API key — lane dropped, not replaced | §3 |
| T24 | `codgis.itos.uga.edu` does not resolve | §3 |

---

## 5. Build steps

> ### Which path actually shipped — recorded 2026-08-26, after the build
>
> **The build in `app/` ships the HOUSE PATTERN**, not the React path this section specifies:
> `index.html` + a DOM-free `coverage.mjs` domain + `layers.mjs` + `server.mjs` + three suites, per
> `strata/docs/guide/building-apps.md` §1. It needs no `strata/packages/*` install, and it makes the
> extent read a first-class part of the domain module (unit-testable, DOM-free) rather than an app-local
> widget. **§2.7's `extent-cells` widget is therefore not built, and neither is §2.3's `AppLayout`** —
> the silhouette, the signature loop, the connections table's behaviour and every honesty rule are
> delivered, but through the house shell. **The two must eventually be reconciled**: rendering §2.3
> through the layout engine is outstanding work, and §2.7's fallback (a `placeholder` and captions
> reading "whole response") was NOT taken — the loop is live and §6.3's B3 passes.
>
> **What the build changed in this spec's own numbers.** §2.1's board reproduces exactly (4,812 cells;
> 2,414 covered / 267 uncovered / 2,005 not reported / 126 no estimate; 5,703,633 unattended; every
> per-sector row). One number does not: this build's snapshot yields **4,681** exact-`total` needs cells
> where §4.6 records **4,693**. The 12 fall inside the five `not_reported` sectors, where no
> people-in-need figure is ever displayed, so nothing on the board moves — but the cause is unchased.
> The likely mechanism is a **second substring-match trap the probes found and §4 does not record:
> `sector_code=PRO` also returns `PRO-CPN`, `PRO-GBV`, `PRO-HLP` and `PRO-MIN`**, exactly as
> `category=total` does (T15). Call it **T25**; the live suite asserts it.
>
> Four defects the build found are recorded with their mechanism in `app/README.md` §6 and harvested
> into `strata/docs/troubleshooting.md` (§2, §3, §5, §7, §8), dated 2026-08-26. The one that matters most
> to this spec: **§2.2's stat strip is an opaque overlay on a full-bleed map, and
> `queryRenderedFeatures()` reports the whole canvas** — so the board read 401 cells in view when 290
> were visible. Any future build of §2.3 through the layout engine inherits that defect unless
> `extent-cells` reads the visible region rather than the container.

**Path: the React `<StrataApp config={AppLayout}>` engine.** It is chosen rather than defaulted to: the
design needs an **app-local widget registry override** (`registry={{ "extent-cells": ExtentCells }}`, §2.7),
which only the React path provides. Everything else in the app is a shipped registry widget configured from
the manifest.

```
recipes/humanitarian-response-map/
  app/
    src/
      main.tsx              ← <StrataApp config={layout} registry={{ "extent-cells": ExtentCells }} />
      layout.ts             ← the AppLayout of §2.3
      ExtentCells.tsx       ← the one app-local widget (§2.7), with its placeholder fallback
      theme.ts              ← the ThemeSpec of §2.5
    public/
      layers.json           ← the map spec
      data/
        cells.geojson       ← the derived cell layer, built by the script below
        admin1.geojson       ← province outlines, reference only
        SNAPSHOT.json       ← retrieval date, resource ids, row counts — read by the basis line
    scripts/
      build-cells.mjs       ← the one-time snapshot builder
    tests/
      data.test.ts  render.test.ts  drive.mjs
```

### 5.1 Retrieve the snapshot — once, deliberately, and never at runtime

```bash
ID=$(printf 'strata-humanitarian-response-map:<your-app-name>@<your-domain>' | base64 -w0)
B=https://hapi.humdata.org/api/v2
mkdir -p app/public/data/_snapshot && cd app/public/data/_snapshot

# 1. presence — PAGE IT. The cap is exactly 10,000 (T8) and AFG returns 10,097.
for off in 0 10000; do
  curl -s "$B/coordination-context/operational-presence?location_code=AFG&admin_level=2\
&output_format=csv&limit=10000&offset=$off&app_identifier=$ID" -o "presence_$off.csv"
done

# 2. needs — per sector, INN only (T17), paged the same way.
for s in HEA NUT PRO FSC EDU SHL WSH PRO-CPN PRO-GBV PRO-HLP PRO-MIN Intersectoral; do
  curl -s "$B/affected-people/humanitarian-needs?location_code=AFG&admin_level=2\
&population_status=INN&sector_code=$s&output_format=csv&limit=10000&app_identifier=$ID" -o "needs_$s.csv"
done

# 3. boundaries — a file, because the host redirects and its ACAO is its own origin (T5).
curl -sL -A "Mozilla/5.0" \
  "https://data.humdata.org/dataset/4c303d7b-8eae-4a5a-a3aa-b2331fa39d74/resource/\
330aad34-2254-4622-afac-e98ace1524ae/download/afg_admin_boundaries.geojson.zip" -o cod_ab.zip
unzip -o cod_ab.zip afg_admin2.geojson afg_admin1.geojson
```

**Rules the retrieval obeys, each traceable to a numbered trap.** Pass the identifier as a **query
parameter**, never as the `X-HDX-HAPI-APP-IDENTIFIER` header (T4). Never request `limit` above 10,000 — it
is a 422, not a clamp (T8). Read the **standardised** lane, never the publisher's raw per-country CSV, whose
sector vocabulary will not join (T12). And record, in `SNAPSHOT.json`, the retrieval date, both
`resource_hdx_id`s, the boundary `version` and `valid_on`, and every row count — the basis line reads that
file, so the app can never print a provenance it did not actually retrieve.

### 5.2 Build the cell layer — `scripts/build-cells.mjs`

1. **Read the boundaries.** Parse `afg_admin2.geojson`. Key on **`adm2_pcode`** — lower-case (T19). Bind
   **`adm2_name`**, never `adm2_name1` (T21). Assert **401 features and 401 distinct p-codes**.
2. **Simplify the geometry for rendering.** Douglas–Peucker at **0.01°** (≈1.1 km). Measured:
   15.7 MB → **548 KB** for 401 districts, so the 12-sector cell layer lands at **≈6.6 MB** (at 0.005° it
   would be 10.8 MB, at full resolution 188 MB). **State the cost in the app's own README: district
   outlines are generalised for rendering.** Nothing numeric depends on it — the app measures no area, no
   length and no distance, which is exactly why the simplification is safe here and would not be elsewhere.
3. **Read the presence lane.** Concatenate the paged CSVs, dropping the repeated header. Assert **10,097
   data rows**. Group to `(adm2_code, sector_code) → distinct org_acronym`. Do **not** touch
   `provider_admin2_name` (T9).
4. **Read the needs lane.** Concatenate; keep rows where `population_status = 'INN'` **and**
   `category === 'total'` **exactly** — a case-sensitive equality, because the server-side filter is a
   substring match (T15). Keep only `resource_hdx_id = '22093993-e23b-45c8-b84f-61e4a414ebbb'` (HNO 2025)
   and **fail the build** if more than one release survives (T14). Assert **4,693 cells, none duplicated**.
5. **Cross the grid.** 401 districts × the **union** of both sector vocabularies = **4,812 cells**. For each:

   ```
   if sector not in presence_sectors        → coverage_state = 'not_reported'   (2,005 cells)
   else if pin_total is null                → coverage_state = 'no_estimate'    (  126 cells)
   else if orgs_reporting === 0             → coverage_state = 'uncovered'      (  267 cells)
   else                                     → coverage_state = 'covered'        (2,414 cells)
   ```

   `pin_unattended = (coverage_state === 'uncovered') ? pin_total : 0`. **Never** default a null
   `pin_total` to `0` — carry the null and let the renderer and the table say *"no estimate"*.
6. **Synthesise the OID.** `OBJECTID = 1…4812`, integer, written into every feature. This layer is
   published by this project, so `OBJECTID` is the OID here — and only here (T20).
7. **Stamp every row** with `presence_period`, `needs_period`, both resource ids, and the `basis` string.
   They ride in the CSV export because the CSV writer has no preamble hook (§7).
8. **Write** `cells.geojson` (EPSG:4326, `crs` omitted per RFC 7946) and, for a Strata Serve deployment,
   the GeoParquet twin. Re-assert every count above and **exit non-zero on any mismatch** — a build that
   quietly produces 4,700 cells instead of 4,812 is the failure mode this whole section exists to prevent.

### 5.3 Write `layers.json`

Two operational layers, keyless OSM basemap, everything EPSG:4326.

```jsonc
{
  "version": "1",
  "spatialReference": { "wkid": 4326 },
  "initialState": { "viewpoint": { "targetGeometry": {
    "xmin": 60.5, "ymin": 29.4, "xmax": 74.9, "ymax": 38.5,
    "spatialReference": { "wkid": 4326 } } } },
  "baseMap": { "title": "OSM Gray (VersaTiles)", "baseMapLayers": [ {
    "id": "vt-gray", "layerType": "VectorTileLayer",
    "styleUrl": "https://tiles.versatiles.org/assets/styles/gray/style.json",
    "copyright": "© OpenStreetMap contributors · ESA WorldCover 2021 · style © VersaTiles" } ] },
  "operationalLayers": [
    {
      "id": "cells", "title": "Coverage against counted need",
      "layerType": "GeoJSON",
      "source": { "kind": "geojson", "url": "data/cells.geojson" },
      "visibility": true, "opacity": 1,
      "attribution": "Operational presence: OCHA Afghanistan (CC BY-IGO) · People in need: OCHA HPC Tools (CC BY-IGO) · Boundaries: OCHA FISS COD-AB v03 (CC BY-IGO)",
      "layerDefinition": {
        "definitionExpression": "sector_code = 'HEA'",
        "drawingInfo": {
          "renderer": {
            "type": "uniqueValue", "field1": "coverage_state",
            "defaultSymbol": null,
            "uniqueValueInfos": [
              { "value": "uncovered", "label": "Uncovered — counted need, no reporting actor",
                "symbol": { "type": "esriSFS", "style": "esriSFSSolid",
                            "color": [179, 18, 90, 40],
                            "outline": { "type": "esriSLS", "style": "esriSLSSolid",
                                         "color": [179, 18, 90, 255], "width": 1.2 } } },
              { "value": "covered", "label": "Covered — one or more reporting actors",
                "symbol": { "type": "esriSFS", "style": "esriSFSSolid",
                            "color": [31, 111, 74, 34],
                            "outline": { "type": "esriSLS", "style": "esriSLSSolid",
                                         "color": [31, 111, 74, 140], "width": 0.6 } } },
              { "value": "not_reported", "label": "Not reported — this sector publishes no presence lane",
                "symbol": { "type": "esriSFS", "style": "esriSFSDiagonalCross",
                            "color": [106, 90, 47, 90],
                            "outline": { "type": "esriSLS", "style": "esriSLSSolid",
                                         "color": [106, 90, 47, 160], "width": 0.6 } } },
              { "value": "no_estimate", "label": "No estimate — no published people-in-need figure",
                "symbol": { "type": "esriSFS", "style": "esriSFSBackwardDiagonal",
                            "color": [91, 101, 114, 80],
                            "outline": { "type": "esriSLS", "style": "esriSLSSolid",
                                         "color": [91, 101, 114, 150], "width": 0.6 } } }
            ]
          }
        },
        "fields": [
          { "name": "OBJECTID", "type": "esriFieldTypeOID", "alias": "ID" },
          { "name": "adm2_name", "type": "esriFieldTypeString", "alias": "District" },
          { "name": "adm1_name", "type": "esriFieldTypeString", "alias": "Province" },
          { "name": "sector_name", "type": "esriFieldTypeString", "alias": "Sector" },
          { "name": "orgs_reporting", "type": "esriFieldTypeInteger", "alias": "Reporting organisations" },
          { "name": "pin_total", "type": "esriFieldTypeInteger", "alias": "People in need" },
          { "name": "pin_unattended", "type": "esriFieldTypeInteger", "alias": "Unattended need" },
          { "name": "coverage_state", "type": "esriFieldTypeString", "alias": "Coverage state" },
          { "name": "presence_period", "type": "esriFieldTypeString", "alias": "Presence reported" },
          { "name": "needs_period", "type": "esriFieldTypeString", "alias": "Need counted" },
          { "name": "basis", "type": "esriFieldTypeString", "alias": "Basis" }
        ]
      },
      "popupInfo": {
        "title": "{adm2_name} · {sector_name}",
        "description": null,
        "fieldInfos": [
          { "fieldName": "coverage_state", "label": "Coverage state", "visible": true },
          { "fieldName": "pin_total", "label": "People in need (HNO 2025)", "visible": true,
            "format": { "digitSeparator": true, "places": 0 } },
          { "fieldName": "orgs_reporting", "label": "Distinct reporting organisations (Jan–Mar 2026)",
            "visible": true },
          { "fieldName": "adm1_name", "label": "Province", "visible": true },
          { "fieldName": "needs_period", "label": "Need counted", "visible": true },
          { "fieldName": "presence_period", "label": "Presence reported", "visible": true },
          { "fieldName": "basis", "label": "Basis", "visible": true }
        ]
      }
    },
    {
      "id": "provinces", "title": "Provinces",
      "layerType": "GeoJSON",
      "source": { "kind": "geojson", "url": "data/admin1.geojson" },
      "visibility": true, "opacity": 1,
      "layerDefinition": { "drawingInfo": { "renderer": {
        "type": "simple", "symbol": { "type": "esriSFS", "style": "esriSFSNull",
          "outline": { "type": "esriSLS", "style": "esriSLSSolid",
                       "color": [22, 25, 31, 90], "width": 0.8 } } } } }
    }
  ]
}
```

**Choices that are rules, not taste.** Polygon fills at **α ≈ 34–40 / 255** so overlapping paint stays
readable. `esriSFSDiagonalCross` and `esriSFSBackwardDiagonal` carry the two honesty states, so colour is
never the only channel. **No `esriSMSPath`** anywhere (there are no markers at all). **No
`refreshIntervalSeconds`** — the strip recomputes on a change of extent and on nothing else.
`defaultSymbol: null` so a value the build did not anticipate renders **nothing** rather than a
default-coloured polygon that would read as a fifth, unexplained state.

### 5.4 Prompt-script — the successive `.claude` prompts

Run in a fresh project, in order.

1. **`/new-app`** — *"A full-bleed, headerless, light map board for one humanitarian response. One
   operational layer of sector × district cells painted by coverage state, a bottom stat strip of five huge
   numerals, a wrapping row of sector chips, and a right-docked list of uncovered cells. React
   `<StrataApp>`. English only, LTR."*
2. **`/create-map`** — *"Create `layers.json` from `data/cells.geojson` and `data/admin1.geojson`,
   EPSG:4326, OSM Gray (`vt-gray`) basemap, initial viewpoint 60.5,29.4 → 74.9,38.5, opening filtered to
   `sector_code = 'HEA'`."*
3. **`/symbology`** — *"Give `cells` a uniqueValue renderer on `coverage_state` with four classes:
   `uncovered` deep magenta solid at alpha 40, `covered` green solid at alpha 34, `not_reported` a diagonal
   cross hatch in olive, `no_estimate` a backward-diagonal hatch in slate. No default symbol. Provinces: a
   hollow outline only."*
4. **`/popup`** — *"On `cells`, show district and sector as the title, then coverage state, people in need
   with thousands separators, distinct reporting organisations, province, both reference periods, and the
   basis line."*
5. **`/app`** — *"Author the `AppLayout` of §2.3: the map at full bleed, the key card top-right, the chip
   row and the stat strip absolutely positioned over it, and the uncovered-cell table in a right-docked
   resizable panel that re-docks to the bottom on small screens. Wire the connections table of §2.4."*
6. **Register the app-local widget** — add `ExtentCells.tsx` and pass
   `registry={{ "extent-cells": ExtentCells }}` to `<StrataApp>`. **If it is not built, substitute a
   `placeholder` labelled *"extent recompute not wired"*, rebind the five KPIs to `{ layerId: "cells" }`,
   and change every strip caption from "in view" to "whole response"** (§2.7).
7. **`/panel`** — *"Add the attribute table bound to the `extent-cells` output, filtered to
   `is_uncovered = 1`, sorted by people in need descending, with the aliases of §2.3."*
8. **`/export`** — *"Add a print (PDF) button and a share link to the strip. Every exported row must carry
   `coverage_state`, `presence_period`, `needs_period` and `basis` as columns."*

### 5.5 What the builder must refuse

If any of these is asked for during the build, it is out of scope by ruling and the answer is no, with the
reason: a grand total across sectors (T18) · a slice by population category (T16) · a trend, sparkline or
year-over-year panel (T10, §1.j) · a ranked list of organisations (§0.4) · a travel ring, isochrone or
drive-time figure (§0.4, §1.1) · a live refresh, rotation or freshness dot (§0.1) · any write path (§0.4) ·
a second language (§0.3) · a substituted facility layer (T23) · and defaulting a null `pin_total` to zero
anywhere, in any surface, for any reason.

---

## 6. Verify the app — in its own terms

Three suites plus a driven pass. The test of this application is not "does it render" but **"can it be made
to lie"** — every case below is an attempt to produce a number the data does not support.

### 6.1 `data.test.ts` — the snapshot and the join (offline, against the built `cells.geojson`)

| # | Assertion | Guards |
|---|---|---|
| D1 | 401 features in `afg_admin2.geojson`; 401 distinct `adm2_pcode` | T19 |
| D2 | Presence p-codes ∩ geometry p-codes = **401**; set difference **empty in both directions** | the silent-join bug — a join that returns nothing looks exactly like a data gap |
| D3 | Presence rows = **10,097**; a single-page fetch would be 10,000 — the fixture proves the second page exists | T8 |
| D4 | Exactly **one** `needs_resource_id` survives the release pin; the build throws on two | T14 |
| D5 | No needs row whose `category` is not **exactly** `total` reaches the cell grid — assert the four `Total - …` variants are absent by name | T15 |
| D6 | Every needs row read has `population_status = 'INN'`; no `TGT` row is present | T17 |
| D7 | Cell count = **4,812**; states = covered **2,414**, not_reported **2,005**, uncovered **267**, no_estimate **126** | the whole §2.1 board |
| D8 | Unattended need = **5,703,633**, and the per-sector table of §2.1 reproduces exactly | reproducibility of every on-screen number |
| D9 | **No `pin_total` is `0` where the source had no row** — `null` count = 126 and every one has `coverage_state = 'no_estimate'` | the zero-for-absence defect |
| D10 | The five presence-less sectors are `not_reported`, **never** `uncovered`; `is_uncovered` is 0 on all 2,005 | the single defect this product cannot survive |
| D11 | `pin_unattended` is non-zero **only** where `coverage_state = 'uncovered'`; sum over all other states = 0 | the headline cannot borrow from covered cells |
| D12 | Every feature carries `presence_period`, `needs_period`, both resource ids and `basis`, all non-empty | provenance rides in the data, not in chrome |
| D13 | `OBJECTID` is 1…4812, unique, integer; **no feature carries a field named `objectIdFieldName` or an inherited OID** | T20 |
| D14 | Every `adm2_name` is ASCII-representable English; **no feature exposes `adm2_name1`** | T21, §0.3 |
| D15 | Summing `pin_total` across sectors is not performed anywhere in the codebase — a lint case asserting no `sum(pin_total)` without a `sector_code` group | T18 |

### 6.2 `render.test.ts` — the board, offline (jsdom + the compiled style)

| # | Assertion | Guards |
|---|---|---|
| R1 | The renderer compiles four `uniqueValue` classes and `defaultSymbol` is `null` — a fifth value paints nothing | an unexplained state |
| R2 | `not_reported` and `no_estimate` compile to **hatch** fill patterns, not solid — colour is not the only channel | §2.5 |
| R3 | Measured contrast: every one of the four state colours and both text roles clears **4.5:1** against its panel, **in both light and dark** | §2.5 — measured, not asserted in prose |
| R4 | The strip renders **five** numerals at every breakpoint, `small` included — none is dropped | dropping the honesty counters |
| R5 | A cell with `pin_total = null` renders the literal string **"no estimate"** in the popup and in the table, and **never** `0` or a blank | §0.4 |
| R6 | A `not_reported` cell renders the literal string **"not reported"**, and its popup says *"this sector publishes no presence lane"* | §0.4 |
| R7 | Every visible surface carries the words *"no reporting actor is not no actor"* and *"a geographic screen, not a certification"* — screen, popup, PDF and **CSV header row** | §0.4 |
| R8 | The basis line's periods are read from `SNAPSHOT.json`, not hard-coded — mutate the fixture, assert the line changes | printing a provenance never retrieved |
| R9 | The `stacked-bar` title contains **"WHOLE RESPONSE, does not follow the view"** | the one static element on a live board |
| R10 | No `sparkline`, no `autoPlay`, no `refreshIntervalSeconds`, no `timer` connection anywhere in the layout | the watch-wall devices |
| R11 | The layout contains no `lang-switch`, no locale table, and `dir` is `ltr` on the root | §0.3 |
| R12 | The layout declares no `updateRecord` action and no editable widget | §0.4 read-only |
| R13 | The uncovered list renders **"267 of 267 shown"** — the count is of the filtered set, and a truncated list says so | never truncate silently |

### 6.3 `drive.mjs` — the real browser (headless Chrome over CDP)

| # | Step | Assertion |
|---|---|---|
| B1 | Load, dismiss the splash | The splash appears **on every load** (`once: false`), and its body carries the screen-not-a-certification sentence |
| B2 | Read the strip at the opening extent | Five numerals, all populated, captions read *"in view"* |
| B3 | **Zoom into one province, wait for settle** | **Every one of the five numerals changes**, and each is ≤ its previous value. *This is the signature loop; if it fails, the app is the fallback of §2.7 and must say so on screen* |
| B4 | Zoom back out | The numerals return to the opening values exactly — the extent read is a pure function of the view |
| B5 | Click the **WASH** chip | Map repaints to one sector; `kpi-unattended` reads a value consistent with §2.1 for the extent; the URL gains `sector=WSH` |
| B6 | Click the **GBV — not reported** chip | The map is entirely hatched; `kpi-uncovered` reads **0** and `kpi-notreported` reads the district count in view. **No cell is painted as uncovered** |
| B7 | Click a row in the uncovered list | The map flies to that cell, flashes it, opens its popup |
| B8 | Click the **same row again** | The selection **releases** — highlight cleared, popup closed, map not flying |
| B9 | Export the CSV | Open it: `coverage_state`, `presence_period`, `needs_period` and `basis` are present as **columns**, and a `no_estimate` row's `pin_total` cell is **empty with `coverage_state = no_estimate`**, never `0` |
| B10 | Export the PDF | The composed page carries the basis line and both vintages |
| B11 | Toggle to dark | Every state colour still clears 4.5:1 (R3 re-run against computed styles); the basemap swaps to OSM Gray Dark (`vt-gray-dark`); the numerals do not change |
| B12 | Resize the right panel to its minimum, then to `small` breakpoint | The panel re-docks to the bottom, the chip row scrolls, the strip keeps five numerals |
| B13 | Watch the board for 120 s with no input | **Nothing changes.** No rotation, no auto-advance, no refresh, no freshness indicator, no interrupt |
| B14 | Search the DOM for a grand total | No element sums `pin_total` across sectors |

### 6.4 The gate

The recipe ships when: all three suites are green; **B3 passes or the app is visibly in the §2.7 fallback and
says so**; every number in §2.1 is reproducible by re-running `build-cells.mjs` from the snapshot; and a
reader who has seen the sibling applications in this family would name this one on sight as a different
product — a board whose protagonist is a numeral and whose subject is an absence, not a curve with a rule on
it, not an incident picture, not a watch wall, and not a year-in-review.

---

## 7. Harvest into `strata/docs/troubleshooting.md`

Nine entries. Each cost something in this build, and each is written **symptom → cause → guard**.

**§5 · Services and hosts**

1. **`[data]` The identifier that gates the API is not a credential.** *Symptom:* an endpoint refuses every
   request without an `app_identifier`, so it looks authenticated; a build stores it like a secret.
   *Cause:* it is a base64 `application:email` pair used for usage analytics, and the server **does not
   validate it** — an address invented for a probe returned data. *Guard:* treat it as a usage label. Never
   store it as a credential, never present it as access control — and note separately that it is still an
   **outbound call carrying the customer's query**, which is the reason it fails a perimeter review even
   though it is not key-gated.

2. **`[data]` The query-parameter form is CORS-simple; the documented header form is not.** *Symptom:*
   `curl` works, the browser gets a 403 on a request that never reaches the endpoint. *Cause:* passing the
   identifier as a custom header makes the request non-simple, so the browser preflights — and the preflight
   carries no identifier and is rejected. *Guard:* pass it as a query parameter, or take the snapshot.
   Generalises: **any API whose auth lives in a custom header and whose 403 fires before CORS will preflight
   into a wall.**

3. **`[data]` `Access-Control-Allow-Origin` set to the publisher's own origin, behind a 302.** *Symptom:* a
   download URL that works in a terminal and in a browser address bar, and fails from application code.
   *Cause:* the response 302s and the `ACAO` names only the publisher's host. *Guard:* treat the lane as a
   file to be fetched at build time. **A 200 in `curl` is not evidence of a browser-reachable source; probe
   with an `Origin` header.**

4. **`[data]` A well-known service host that no longer resolves.** *Symptom:* the ArcGIS host named in most
   published guidance for a standard boundary set returns `Could not resolve host`. *Cause:* the service
   moved to file distribution. *Guard:* probe the host before designing a live-service delivery route, and
   probe more than once — but a DNS failure repeated across a session is a dead host, not an intermittent
   one.

**§2 · Counting and paging**

5. **`[data]` A hard page cap that 422s instead of clamping.** *Symptom:* `limit=20000` returns
   `HTTP 422 {"detail":[{"type":"less_than_equal", ... "le":10000}]}` — a validation error, not a truncated
   page. *Cause:* the cap is a schema constraint. *Guard:* good news dressed as an error. **Prefer this to a
   silent clamp** — and still page, because the honest cap and the real row count differ by 97 rows, which
   is one entire province.

6. **`[data]` A server-side equality filter that is really a substring match.** *Symptom:* `category=total`
   returns rows whose category is `Total - Iran (District of Return)`, `Total - Pakistan (District of
   Return)`, `Total - Border / EC` and `Total - Temporary Sites`. Summing the response double-counts every
   sub-population into the denominator. *Cause:* the filter is implemented as a case-insensitive `LIKE`.
   *Guard:* **never trust a filter parameter to mean equality — assert the returned distinct values against
   what you asked for**, and re-filter client-side. This is the most dangerous entry in this build: it is
   silent, it inflates rather than empties, and the result still looks plausible.

7. **`[data]` Two releases of the same annual figure served in one response.** *Symptom:* a lane returns
   both last year's and this year's figures for the same geography and sector, distinguished only by
   `resource_hdx_id` and a reference period. Summing produces roughly double. *Cause:* the API is a
   union over published resources, not a current view. *Guard:* **pin the release id and fail the build if
   more than one survives.** Print the pinned id.

**§3 · Field semantics**

8. **`[data]` The standardised lane and the publisher's own file are not interchangeable.** *Symptom:* a
   build developed against a standardised API is "optimised" to read the publisher's raw CSV directly, and
   the join to a second lane silently returns nothing. *Cause:* three differences at once — the raw file's
   second line is a **HXL hashtag row** that a naive reader ingests as a record; its category vocabulary is
   the publisher's own (`EDUCATION_OP` where the standard says `EDU`); and its key columns are named
   differently. *Guard:* read the standardised lane. If the raw file must be read, **skip the HXL row, map
   the vocabulary explicitly, and assert the mapped values against the standard's own list** — and note the
   corollary that the two agreeing row-for-row (10,097 / 401 / 309 here) is exactly the corroboration a
   single probe cannot give.

**§7 · Rendering and the map** *(both `[core: open]` — the workarounds are live)*

9. **`[core: open]` The map does not emit `extentChange`, and `showStatistics` does not narrow a source.**
   *Symptom:* the canonical wiring pattern `{"from":"map","trigger":"extentChange","to":"kpi",
   "action":"showStatistics"}` is documented and tested at the bus layer, yet a KPI never recomputes when
   the map is panned. *Cause:* two independent gaps. `StrataMap`'s `moveend` calls `props.onViewChange` and
   nothing else — `<StrataApp>` does not pass that callback, so **no widget emits `extentChange`**; and the
   `showStatistics` dispatcher only re-emits the trigger on the bus, while `KpiCard`'s live `stat` recomputes
   from its `DataSource`'s own `filterChange`/`selectionChange`/`countChange`. `whereFromTrigger` also
   returns `undefined` for `extentChange`, so `extentChange → filter` clears the filter rather than narrowing
   it. *Guard:* an **app-local widget** that reaches the map through the MapRegistry, subscribes to
   `moveend`, and publishes `queryRenderedFeatures` as an **output data source** — then bind the KPIs with
   `dataSource.fromWidget`. Until the core closes this, **any recipe whose template promises an
   extent-driven statistic must either ship that widget or say on screen that its numbers are whole-dataset,
   not in-view.**

10. **`[core: open]` `store.setDefinition` replaces a layer's filter; it does not compose.** *Symptom:* an
    interactive legend and a chip row both filter the same layer, and the second one silently discards the
    first — the board shows a filter the chips no longer reflect. *Cause:* the store holds one
    `definitionExpression` per layer, and the last writer wins. *Guard:* **one filter surface per layer.**
    Where two are wanted, compose the clause in the app before calling, or give the second surface its own
    layer. This build makes the key non-interactive for exactly this reason.

11. **`[app]` A caveat that does not ride in the data does not ride at all.** *Symptom:* an app states its
    limits on screen and in its PDF, and its CSV export arrives with none of them — the spreadsheet outlives
    the screenshot and is read by someone who never saw the app. *Cause:* `exportLayerData`'s CSV writer
    flattens feature properties with a header row and **no preamble hook**, so there is nowhere to put a
    provenance block. *Guard:* **materialise the caveat as columns** — vintage per lane, coverage state as a
    spelled-out word, and a `basis` string on every row. Also the reason `coverage_state` is a real field
    rather than an Arcade `valueExpression`: a renderer-only expression lets the map and the export
    disagree.

**§8 · Colour, theme and contrast**

12. **`[app]` Four states told apart only by hue.** *Symptom:* a board with *covered*, *uncovered*, *not
    reported* and *no estimate* reads as two states for a reader who cannot separate the hues — and the two
    it loses are the honesty states. *Cause:* colour used as the sole channel for a categorical meaning.
    *Guard:* give every non-obvious state a **second channel** — a hatch in the fill and a spelled-out word
    in the popup, the table and every export. Measure all four against the panel in **both** modes, and
    treat the number as the gate rather than the intention.

---

## 8. Sources

**Data, all CC BY-IGO, all probed 2026-08-25 (§4)**

| # | Source | Publisher | Used for |
|---|---|---|---|
| 1 | *Coordination & Context — Operational Presence*, `https://hapi.humdata.org/api/v2/coordination-context/operational-presence` | OCHA Centre for Humanitarian Data (standardising OCHA Afghanistan's 3W) | the actor lane |
| 2 | *Afghanistan — Operational Presence*, dataset `4aef067d-0761-4977-9020-e83d8f6908a4`, resource `afghanistan-3w-operational-presence-january-march-2026.csv` | OCHA Afghanistan | the corroborating route (T11) |
| 3 | *Affected People — Humanitarian Needs*, `https://hapi.humdata.org/api/v2/affected-people/humanitarian-needs` | OCHA Centre for Humanitarian Data | the denominator |
| 4 | *Global Humanitarian Programme Cycle, Humanitarian Needs* — dataset `8326ed53-8f3a-47f9-a2aa-83ab4ecee476`, resource `hpc_hno_2025.csv` (HNO 2025) | OCHA Humanitarian Programme Cycle Tools | the pinned needs release |
| 5 | *Afghanistan — Subnational Administrative Boundaries* (COD-AB v03, `valid_on` 2025-06-01), dataset `4c303d7b-8eae-4a5a-a3aa-b2331fa39d74` | OCHA Field Information Services Section | geometry and the p-code join |
| 6 | `https://hapi.humdata.org/api/v2/metadata/{location,sector,resource,data-availability}` | OCHA Centre for Humanitarian Data | vocabularies, provenance, the 20-response sweep |
| 7 | `https://healthsites.io/api/v3/facilities/` | Healthsites Mapping Project | **probed and disqualified** — API key required (T23) |
| 8 | `https://codgis.itos.uga.edu/arcgis/rest/services` | ITOS / University of Georgia | **probed and dead** — does not resolve (T24) |

**Frameworks and standards that decide the design** — each page-verified during the study and named in §1.d:
the IASC *Guidance Note on Using the Cluster Approach* (2006) and the *Operational Guidance on the Concept of
"Provider of Last Resort"*, which supply the duty that makes an uncovered cell actionable · the IASC
*Humanitarian Programme Cycle Reference Module* (response monitoring), which supplies the frame · the
*Joint and Intersectoral Analysis Framework (JIAF 2) Technical Manual* (July 2024) and *Decoding JIAF 2.0 for
the Health Cluster* (Aug 2025), which supply the counted need and the rule that sector figures are never
summed · the *Global Health Cluster 3/4W Tool* (WHO Public Health Information Services), which supplies the
field list, the fixed-admin-level rule and the reason a delivery total is not honestly computable · the
IASC *Operational Guidance on Responsibilities of Cluster/Sector Leads and OCHA in Information Management*
(2008), which settles that there is no single authoritative 3W · **Common Operational Datasets and p-codes**,
which are why the join exists at all · and the OCHA *Data Responsibility Guidelines* (2025), which classify
both lanes as non-personal data while marking people-in-need figures as demographically identifiable — the
rule behind §0.4's refusal to slice by population category.

**Benchmarks read, and what each settled** — OCHA's *State of Open Humanitarian Data 2026* (the substrate is
shrinking, and four operations are excluded because their data is not produced or too sensitive to share —
confirmed live at T6) · OCHA oPt's Gaza humanitarian-presence product (the best-resourced 3W in the world,
and it does not compare presence against need) · ActivityInfo (computes a gap, inside one deployment's
configuration and behind a login) · WHO HeRAMS (facility-anchored, travel-time based, behind an access
request) · Humanitarian Outcomes' CORE (measures reach by surveying affected people — the evidence that a
presence report is a proxy) · OCHA HPC Tools / RPM (plan-level, not partner-level, and access-scoped) ·
UNHCR's Operational Data Portal · and a practitioner critique of 4W gap analysis, read as a design
constraint against a *delivery-total* denominator — which is the denominator this application refuses.

**Software** — `@strata/schema`, `@strata/core-map`, `@strata/actions`, `@strata/data-source`,
`@strata/theme`, `@strata/export`; the component manifest for every config key used; and the app-design
guide for the silhouette rules. **Basemaps** — OpenStreetMap contributors · VersaTiles (OSM Gray / OSM Gray Dark), keyless, from the
`@strata/map-controls` catalog.


> **Basemap set — superseded 2026-09-01.** Every reference above to a CARTO raster basemap has been
> rewritten to the keyless **OpenFreeMap** vector pair. CARTO's raster CDN is no longer keyless: it
> answers HTTP 200 with real map content and composites *"API KEY REQUIRED · carto.com/basemaps/apikey"*
> across every tile, so a guard checking status code, host or the absence of a `key=` parameter passes
> while the map is visibly branded. `tile.openstreetmap.org` fails the same way with a fixed
> *"418 · Access blocked"* image. Only a screenshot caught either. The pair is now
> `tiles.openfreemap.org/styles/{positron,dark}` — keyless end to end, style JSON, vector tiles,
> glyphs and sprite alike — with Versatiles Eclipse, OpenFreeMap Liberty and OpenTopoMap offered
> alongside. A vector basemap is authored as a genuine ESRI `VectorTileLayer` with a `styleUrl`;
> only the raster entry keeps `templateUrl` and its `{level}/{col}/{row}` tokens. The suites assert
> **behaviour**, not the URL: two different tiles must differ in bytes, and a style must parse with
> every host it delegates to keyless too. See `strata/docs/troubleshooting.md` §5.

> **Basemap set and map controls — superseded 2026-10-13.** OpenFreeMap is removed from the catalog (and
> deny-listed); the pair above is now the catalog's faint-shading pair `vt-gray` / `vt-gray-dark`
> (VersaTiles GL — style, tiles, glyphs and sprite on `tiles.versatiles.org`). The map widget's legacy
> `controls` flags are now `mapControls` (the standard cluster, resizable drawers, Esc = popup → panels →
> app). The recipe keeps `scale: true`; the shipped app has never rendered a scale bar.
