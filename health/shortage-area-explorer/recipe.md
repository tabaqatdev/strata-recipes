# Recipe — Shortage-Area Explorer (Health & Community)

> **State: RESEARCHED — buildable.** §§1–8 are complete and §4 carries its own literal terminal output,
> so `/recipe` will run this file.
>
> **§§2–8 were rewritten 2026-08-25** to carry what the §1 rewrite of the same day added: the **three-state
> withdrawal rule** (§1.2), the **named programme marks** 14 / 18 / 21 (§1.5), and the rule that **every
> status is dated and names the view it came from** (§1.4). That pass ran four new probes (§4 cmds 15–17)
> and **the third of them changed the design again**:
>
> - The publisher's register carries **two** of the three statuses and no coded-value domain — nationally,
>   across **3,850** primary-care perimeter rows, the only values are `Designated` and `Proposed For
>   Withdrawal`. **`Withdrawn` returns 0 rows everywhere** (**T21**).
> - Because a withdrawn designation is *removed* rather than flagged, **withdrawal is observable only as a
>   disappearance** — and the only way to see one is to diff the live register against a dated earlier
>   publication. Diffed here: **4 named California primary-care designations are still published as
>   `Designated` by the 2024 copy and are absent from the live national register**, one of them scoring
>   **18** (**T22**). That promotes the comparison layer from a curiosity to a **load-bearing lane**.
> - The score marks that ration money **cannot be verified from any machine-fetchable source** — the whole
>   `nhsc.hrsa.gov` / `bhw.hrsa.gov` host family answers **403 Forbidden** behind Akamai (**T23**). So the
>   marks ship as **configurable, provenance-stamped and visibly unverified**, never as constants.
>
> Read §1.2, §1.4 and §1.5 before designing anything, §2.1's three-state block before drawing a record,
> and §4 before changing a single field name.

**Template:** **`select-export` — Select & Export. BINDING**, ruled 2026-08-23 and not re-openable by this
file. *The output document is the product:* scope by discipline / score band / withdrawal-risk window,
selections **accumulate in a tray**, the tray recomputes a summary, and one export produces the
designation-evidence **register**. The silhouette is written out in full in §2.1 — a builder never needs to
look the identifier up anywhere.

**Published brief** — verbatim from `strata-website/src/pages/categories.rs`, `Category { slug: "health" }`,
read 2026-08-23:

> **Shortage-Area Explorer** · مستكشف مناطق النقص · Status: **Soon**
> EN: "Designated shortage areas, scores and the evidence behind them"
> AR: "مناطق النقص المعتمدة ودرجاتها والأدلة وراءها."
> Standard: **HRSA HPSA / MUA criteria**

*The brief is quoted as published, in both languages. **The application itself ships English only** — one
language, LTR throughout, no language switcher and no bilingual labels.*

---

## 0. Purpose — **RULED 2026-08-23**

> **For the designations covering this ground: which criterion carried each one, when does it lapse, and
> what does it unlock?**

**The decision it drives.** Whether to *apply for*, *defend* or *challenge* a designation — and to assemble
the evidence **register** that accompanies the filing: an NHSC placement, FQHC eligibility, a Medicare
bonus, a state loan-repayment programme. The read is at **grant-writing and re-designation time**, on the
designation calendar, not continuously at planning time.

**The buyer of record — RULED: PUBLIC.** A health-centre board, a state primary-care office, or the grant
writer who has to evidence the claim. Not the hospital-group strategist.

**The unit of answer — RULED.** A **designation record**: which criterion carried it, by how much, expiring
when. **Not** a population count against a threshold — that unit is taken (§0.1).

**The number that is new.** The **score decomposition** — not *that* a place is designated, but *which
criterion carried it*, by how much, and what a one-point move in each component would do. The designation
authority publishes the score; nobody publishes what it is made of, on a map, per place. Its second number
is the **expiry**.

**Why it survives.** A shipped sibling already *reads* the shortage-designation
layers, but as **context**, one input among several, and its answer is a **population count against a
movable threshold**. This app's answer is a **designation record** read on a different clock for a
different act, and the designation lifecycle — component scores, a one-point sensitivity, a withdrawal
date, and the programme each designation unlocks — has **no home on a coverage curve**. *The losing option,
named: fold it in as a "designations" page of the built app.*

**It is the category PILOT** — the nearest neighbour of the one app that already exists, and now also the
survivor with the **cleanest data position**: no synthetic lane, no unprobed headline source. A failure
here is unambiguously a **design** failure.

---

## 0.1 Sibling devices this app may not reuse — **RULED 2026-08-23**

| Sibling | The device it owns | What that forbids here |
|---|---|---|
| **A shipped sibling in this category** | the draggable **coverage curve** (a cumulative population distribution with the governing rule drawn on it and moved by hand), the **"who's outside" cohort list**, the **closure page** (remove a facility, read before / after / who moves), the **hearing packet** (a printable evidence document generated from live state), **population-anchored origins** | none of these may be reused, in any skin, at any scale. No draggable threshold on a distribution · no "how many people are beyond X" curve · no named cohort-of-the-excluded as the signature list · no re-answering "what does closing this unit do to the drive" · no hearing-style evidence packet as the centrepiece |
| the **equity overlay** | brushing outcome × vulnerability to *find* a residual | do not build a scatter-brush as the signature loop; this app renders a **published administrative determination**, not a computed residual |
| the **facility ledger** | one facility's licensed capability, utilisation and observed catchment | do not profile a facility. Designation covers an **area**; capability covers a **site** |
| the **network ranking** | a ranked slate of capacity additions, *the rank ORDER is the app* | **the tray is unordered by design.** Do not use rank order as the navigation |

**Two boundaries this app must hold, restated as rules.** It **may not** render a cumulative distribution,
**may not** drag a threshold, and **may not** headline a population-beyond-X figure. Its export is a
**selection-driven register of records** — never a narrative evidence document generated from one place's
live state, and never laid out as one.

---

## 0.2 Data — the candidate lanes as they stood before §4, and what §4 did to them

*The lanes below were the working assumption when §1 was written. **§4 superseded them on 2026-08-24** and
§3 is now the binding list. The table is kept because the difference between the two is a finding, not an
edit.* Newly verified feeds are recorded in `.private/data_sources/data_sources_national.md`.

| Lane | Candidate source as assumed | What §4 found |
|---|---|---|
| Primary-care designation | HRSA HPSA primary-care **designation boundaries**, Federal AGOL copy, 180 CA rows | **Rebound.** The service was **renamed** (the old path now answers `Token Required`), and the copy carries **180 rows, every one `Designated`**. The publisher's own server carries **215**, of which **123 are `Proposed For Withdrawal`** |
| Dental designation | HRSA HPSA dental **component boundaries**, 1,131 CA rows | **Rebound.** 1,131 rows are **93 designations sliced into components** — up to 36 rows for one designation. The publisher's perimeter layer carries **138**, of which **45 are `Proposed For Withdrawal`** |
| Mental-health designation | HRSA HPSA mental-health **component boundaries**, 2,363 CA rows | **Rebound.** 2,363 rows are **135 designations** — up to **110 rows for one**. The publisher's perimeter layer carries **141**, of which **99 are `Proposed For Withdrawal`** |
| Facility-based designation | HRSA HPSA primary-care **points**, "4,850 national" | **Kept, re-sourced.** 4,916 national / **477 California**, and the state mirror has drifted to 456. Bind the publisher |
| MUA / MUP | HRSA Medically Underserved Areas / Populations — not probed | **Probed and kept as a second family.** 214 CA rows, **all `Designated`**, **none updated since 2020**, and the layer publishes **no IMU score** — so this family enters the register *without* a decomposition, and says so |
| Safety-net context | HRSA health-centre register | **Dropped.** It is a site register, not a designation register; the facility-designation points already carry FQHC / Look-Alike / RHC / tribal status **as a designation type**, which is the only form this app is allowed to render |
| Vulnerability context | CDC/ATSDR SVI 2022 | **Probed, deliberately not bound** (§3, §4 cmd 12). Vulnerability is a different product's subject; this app renders a published administrative determination and the arithmetic behind it |

---

## 0.3 The boundaries this design is built inside — **inlined, in this recipe's own words**

*Nothing below is a cross-reference. These are the rules, stated here in full, because a finished recipe
must be readable by itself.*

**1 · Never patient-level data, under any framing.** Not de-identified, not sampled, not "just for the
demo". No row in this app is, or could be re-identified as, a person. Protected health information stays
inside the customer's own perimeter, always. §1.9 settles this for this solution and finds the question
was already an aggregate question.

**2 · A suppressed cell says "suppressed".** Any count aggregated from person-level data carries a
suppression floor and **says on screen and in every export when a cell is suppressed**. A blank that a
reader will read as zero is a disclosure defect, not a formatting choice.

**3 · A model-based estimate carries its interval**, and a geography the model does not cover reads
**"no estimate"**, never `0`. Zero is a measurement; absence is not. In this app the equivalent rule is
sharper still: a value the publisher does not carry reads **"not published"**, and the part of a score
that cannot be recovered reads as a **labelled remainder**, never as a distributed estimate.

**4 · A generated lane is labelled generated**, wherever the number appears, and is never mixed into a
measured figure. **This app has no generated lane at all** — every record in it is a published
determination — and that is stated on screen rather than left to be inferred.

**5 · A geographic screen, never a certification.** Not a network-adequacy determination, not a provider
directory, not an appointment-availability or wait-time measure, not a legal determination. This app does
**not designate, re-designate, score an application, or establish eligibility for anything**. It renders
records the designation authority has already published and shows how the published rule adds up over the
published inputs. **Every screen and every export says so.**

**6 · A travel-time claim names its routing engine and where it runs**, and inside a customer deployment
that engine is **self-hosted** — a public router receiving the customer's geography is a security finding,
not a rate-limit inconvenience. With no engine named, a ring is a **labelled straight-line buffer**, on
screen and in every export, and the recipe states what the simplification costs. Every travel number says
**"car assumed"** until a vehicle-availability variable is wired and probed. **This app makes no
travel-time claim anywhere** (§1.8) — the one travel criterion in the rule is the designation authority's
own, computed inside its system and unpublished, and it sits in the labelled remainder where it belongs.
**No routing engine is required by this design**, which is a real advantage and is stated as one.

**7 · Read-only, analytics only.** No write path, no per-feature edit, no case-management surface. The app
runs identically on Strata Serve and on ArcGIS **because it never writes to either**. The tray is local and
propose-only: it assembles a document, it does not update a record anywhere.

**8 · On-premises behind the perimeter.** No keyed provider, no cloud round-trip, no external call the app
cannot make from inside a health organisation's network. Every basemap is keyless and OpenStreetMap-derived.

**9 · Never truncate silently.** A capped query says **what it measured** and offers to measure the rest —
"+N more", "capped, not complete", "paged 494 of 494". §4 cmd 10 shows why this is not a style rule here:
one of this app's own servers truncates at 1,000 rows **with no signal in the response at all**.

**10 · English only.** One language, LTR throughout, no language switcher, no bilingual field aliases and
no bilingual popup, legend or export labels. §1.10 records the finding and §2.6 records the decision in the
capability sweep, so that an absent language switcher reads as a ruling rather than an oversight.

---

## 1. Study — **rewritten 2026-08-25.**

*Every source below was opened and read on 2026-08-25. Where a source is a PDF it was fetched and
text-extracted locally, and figures are quoted from the extraction rather than from a search summary. Where
a page refused a machine fetch, that is stated at the point of use and the claim is carried as an
obligation rather than asserted. Where a number here can be computed from the bound services instead of
cited, §4 owns it and this section says so.*

### 1.0 The market this is verified in, stated plainly

**The verified market is US-California.** That is where the health data is *verifiable* — not necessarily
where the buyer is. This is an honest mismatch and it is declared rather than papered over.

For **this** solution the mismatch is unusually mild, and the difference is a design input rather than a
disclaimer. The designation spine is **federal and national**: one statute, one scoring manual, one
regulation, one annual Federal Register calendar, and one schema published for all fifty states. Nothing
about the *method* is Californian, so nothing in the decomposition this app performs is Californian either.

What is Californian is two things, and both are real:

1. **The reader.** The party that carries the designation book in California is the state Primary Care
   Office, which sits inside the state's health-care access and information department. *That department's
   own site returns **403** to a machine fetch, so its description of the office's role was not read
   first-hand this pass; the claim that the state PCO is the party the federal authority deals with is
   taken instead from the federal notice, which is quoted in §1.3 and was read in full.*
2. **The live jeopardy.** California's designation book is, right now, materially exposed — with a public
   figure attached to it (§1.5).

So the claim is: **built and verified against California rows, portable to any state without a change of
rule.** It is not overstated to "national coverage," and the app should not imply one.

### 1.2 The ONE business question

> **For the designations covering this ground: which criterion carried each one, when does it lapse, and
> what does it unlock?**

That is the ruled purpose sentence and it stands unchanged. One word in it is factually loaded, and the
study is obliged to correct it here before §2 builds a control on top of it.

**There is no expiry date. A designation does not expire — it is *withdrawn*, and the withdrawal is an
event on a published calendar.** The record carries a designation date, a last-update date, a status and a
withdrawn date. It carries **no expiry, no renewal date and no review-due date**. "When does it lapse" is
therefore answered by a **state on a statutory calendar**, never by a date field. §2 must build a
**withdrawal-risk** facet, not a date-range picker over a field that does not exist. Inventing an expiry
field would be the exact defect this product cannot survive.

**And the calendar is asymmetric — this is the single most consequential thing the study found, and it
changes how the app is allowed to draw a record.** The federal notice states it in one sentence:

> *"Designations (or revisions of designations) are effective as of the date on the notification from HRSA
> and are updated frequently on the HRSA Data Warehouse website. The effective date of a withdrawal will be
> the next publication of a notice regarding the list of designated HPSAs in the Federal Register."*
> — 91 FR 40004

Read that carefully. **A designation switches on the moment it is granted; a withdrawal only switches off
at the next annual notice.** Therefore a record in *Proposed for Withdrawal* status is **not dead and not
safe** — it is **live, and scheduled to lapse at the next notice unless someone acts**. It still confers
its benefits today. An app that greys such a record out is wrong; an app that draws it identically to a
settled designation is also wrong. **Three states, not two**, and §2 must carry all three.

**The decision it drives.** Whether to *apply for*, *defend* or *challenge* a designation, and to assemble
the evidence **register** that accompanies the filing. The read happens on the designation and grant
calendar — at re-designation, ahead of a funding deadline, and in the weeks after a national update lands —
not continuously at planning time.

**The unit of answer.** A **designation record**: which criterion carried it, by how much, and what state
it is in on the withdrawal calendar. Never a population count against a threshold.

### 1.3 The rules that decide it — named

A health app whose §1 cannot name the rule is a topic, not a product. Here the rule is unusually complete,
unusually public and unusually current, and it was read rather than summarised.

| The rule | What it fixes | How it was verified |
|---|---|---|
| **PHS Act §332, 42 U.S.C. 254e** | The Secretary **"shall designate"** shortage areas "based on criteria established by regulation," covering (1) geographic areas, (2) population groups and (3) facilities, and **shall annually publish** the lists | Quoted from the notice below, read in full |
| **42 CFR part 5** | The designation criteria themselves. The notice records that criteria were published for several professional types but that **"Currently funded PHS Act programs use only the primary medical care, mental health, or dental HPSA designations"** | 91 FR 40004 |
| **The annual Federal Register notice** | What is designated, what is proposed for withdrawal, and **when a withdrawal takes effect** | **91 FR 40003**, Vol. 91 No. 125, **Wednesday 1 July 2026** — PDF fetched from `govinfo.gov` and text-extracted locally 2026-08-25 |
| **HRSA SDMS *Manual for Policies and Procedures*** | The operative scoring tables — every criterion, every band, every point value, per discipline. **This is the arithmetic.** | `programportal.hrsa.gov/docs/pco/Manual-for-Policies-and-Procedures.pdf`, fetched and text-extracted locally 2026-08-25; every page footer reads **"Shortage Designation Management System (SDMS): MPP — August 2026"** |
| **Health Care Safety Net Amendments of 2002** | **Automatic facility designation** for federally qualified health centres and for rural health clinics **"that offer services regardless of ability to pay"** | 91 FR 40004 |
| **Indian Health Care Improvement Act of 1976, 25 U.S.C. 1603** | Tribes meeting the statutory definition are **"automatically designated as population groups with primary medical care and dental health professional shortages"** | ibid. |
| **42 CFR §414.67** | The Medicare incentive payment: **"entitled to a 10 percent incentive payment above the amount paid for their professional services under the physician fee schedule"**, in **geographic** primary medical care HPSAs — and in geographic mental health HPSAs for psychiatrists. **The designation must be current as of December 31 of the prior year**, and providers outside the automated payment ZIP list must claim with the **AQ modifier** | `law.cornell.edu/cfr/text/42/414.67`, read 2026-08-25 |
| **The MUA/MUP rule — the Index of Medical Underservice** | **"IMU scale is between 0 and 100 … 0 represents completely underserved … 100 represents least underserved or best served. To qualify as an MUA designation the service area must have an IMU of 62.0 or less."** Four weighted variables | SDMS MPP, Index of Medical Underservice section, read verbatim |

**The scoring arithmetic, read from the manual itself.** Each discipline's total and its criteria, quoted
from the manual's own scoring section:

| Discipline | Total | Criteria and maxima |
|---|---|---|
| **Primary care** | **"a score between 0-25"** | population-to-provider ratio 0–5, ***double weighted* → 0–10** · % of population at or below 100 % FPL 0–5 · **Infant Health Index** (higher of infant mortality rate or low-birthweight rate) 0–5 · travel time/distance to nearest source of non-designated accessible care 0–5 |
| **Dental** | **"a score between 0-26"** | ratio 0–5 ***double weighted* → 0–10** · % FPL 0–5 ***double weighted* → 0–10** · **water fluoridation status 0–1** · NSC travel 0–5 |
| **Mental health** | **"a score between 0-25"** | ratio **0–7**, scored off a matrix that depends on whether psychiatrists, core mental-health providers, or both are counted · % FPL 0–5 · **elderly ratio 0–3** · **youth ratio 0–3** · **alcohol abuse prevalence 0–1** · **substance abuse prevalence 0–1** · NSC travel 0–5 |

**Dental's 0–26 is explained, not merely recorded as a trap.** It is 10 + 10 + 1 + 5: poverty is doubled a
second time, and one extra point exists for water fluoridation. A colour ramp shared across the three
disciplines and keyed to 25 is wrong because **the rule is different**, not because the data is dirty.

**The poverty band table is identical across all three disciplines**, read verbatim from the manual:
`P ≥ 50 % → 5` · `50 % > P ≥ 40 % → 4` · `40 % > P ≥ 30 % → 3` · `30 % > P ≥ 20 % → 2` ·
`20 % > P ≥ 15 % → 1` · `P < 15 % → 0`. **That single table is the proof of concept for §1.5**, because the
percent of population below poverty **is a published field on the bound layers** (§1.4).

**The IMU's four variables and their maxima, also read verbatim**, because they settle what the second
designation family can and cannot say: providers per 1,000 population **max 28.7** · infant mortality rate
**max 26.0** · % below 100 % FPL **max 25.1** · % aged 65 and over **max 20.2**. They sum to **100.0** —
so the MUA rule is *fully* published as arithmetic, even though (§1.4) the published MUA layer carries
neither the resulting index nor its inputs.

**And the manual names, in its own words, which points can never be recovered from any national dataset.**
Water fluoridation status is **"provided by the user on the Supplemental Information Form of the
application."** Alcohol and substance abuse prevalence are **"optional data … provided by the user on the
Supplemental Information Form of the application by indicating that the proposed designation's substance or
alcohol abuse rate is in the worst quartile of the nation, state, or regional level."** Those points exist
**only inside the application file**. No public dataset can recover them, for anybody, ever — and that is a
fact about the rule, not a limitation of this app.

**One further criterion is unrecoverable for a different reason.** The travel criterion is computed by the
designation authority itself, inside its own system, by **"the shortest path analysis"** against a provider
travel polygon — 30 minutes for primary care, 40 minutes for dental and mental health. The result is scored
and then discarded: the points appear in the total, the travel figure is never published. **The app does
not re-derive it and does not approximate it** (§1.8).

### 1.4 What the published record actually contains — and what it does not

The product is decided here, so the fields were taken from **this recipe's own live probe of the bound
service** (§4, cmd 2 — 43 fields, read off the layer's own metadata) rather than from a codebook.

**Published, and load-bearing:**

- `HpsScore` — the total score, typed Integer. `MctaScore` — a maternity-care supplementary score, primary care only.
- `HpsFormlRt` — the formal population-to-provider ratio, a **String** in `3500:1` form. `HpsFte` — total clinician FTE. `HpsDgnPp` — designation population. `HpsPpPdRtG` — the provider ratio goal. `HpsShtg` — the shortage.
- **`HpsPvt` — percent of population below the federal poverty level, typed Double.**
- `HpsEsUsvPp` / `HpsEsSvPp` — estimated underserved and served population.
- `HpsStatCD` / `HpsStatDes` — **designation status**. `HpsTypCD` / `HpsTypDes` — geographic / population group / facility.
- `HpsDgnDT` — designation date. `HpsDgnLUDT` — **last update date**. `HpsWdrDT` / `HpsWdrDtT` — withdrawn date. `BrkDgnIND` — break in designation.
- `RurStatDes`, `PrvdTypDes`, and `PriStNM` — the primary state name, and the working California filter.

**Absent, and the absence is the design:**

> There is **no component sub-score field of any kind**. There is **no infant health index, no infant
> mortality rate, no low-birthweight rate, no travel time or distance to the nearest source of care, no
> water fluoridation status, no elderly or youth ratio, and no alcohol or substance-abuse prevalence.**
> There is **no expiry, renewal or review-due date.** The two fields the entire product depends on —
> **`HpsPvt` and `HpsFormlRt`** — do exist and are typed correctly.

**The second family is thinner still.** The medically-underserved layer publishes the designation and its
status but **not the IMU value and not its four inputs** — so that family enters the register **with no
decomposition at all**, and must say so on its face rather than borrow the HPSA treatment.

**A vintage finding that explains a contradiction rather than merely recording it.** The annual notice
states that it carries **"a snapshot of all geographic areas, population groups, and facilities that were
designated HPSAs as of April 30, 2026"** — published on 1 July 2026. The same notice says designations are
**"updated frequently on the HRSA Data Warehouse website,"** and the authority's own dashboard is
documented as updated **daily**. So **two authoritative views of one register disagree by construction**:
a legally-operative annual snapshot two months stale at publication, and a continuously-updated warehouse.
This is the mechanism behind the discrepancy §4 measures between two copies of the same layer. The app must
**date every status it renders** and name which view it read. It may never present a status as timeless.

### 1.5 The number that would be NEW

**The score decomposition, with its unrecoverable remainder stated on the face of every record.**

The authority publishes *that* a place scores 18. Nothing found in §1.6 publishes **which criterion carried
it**. But the score is a deterministic sum of step functions over published thresholds, and **two of those
inputs are published fields on the bound layer**. So for every designated record the app can compute, from
the published rule and the published data, with no model and no assumption:

- **the ratio contribution** — from `HpsFormlRt` (or `HpsDgnPp` ÷ `HpsFte`) against the manual's ratio bands, doubled for primary care and dental;
- **the poverty contribution** — from `HpsPvt` against the six-band FPL table quoted in §1.3;
- **the remainder** — `HpsScore` minus the two, which **is** the sum of the criteria that cannot be recovered, reported as a labelled band and never split.

The honesty of that read is **discipline-specific, and the asymmetry is counter-intuitive**:

| Discipline | Computable from published data | Irreducible remainder | What the remainder is |
|---|---|---|---|
| **Dental** | up to **20 of 26** | **0–6** | fluoridation (0–1, applicant-supplied) + NSC travel (0–5) |
| **Primary care** | up to **15 of 25** | **0–10** | Infant Health Index (0–5) + NSC travel (0–5) |
| **Mental health** | up to **12 of 25**, and the ratio band is determinable only when the counted provider set is known | **up to 13** | elderly (0–3) + youth (0–3) + alcohol (0–1, applicant-supplied) + substance (0–1, applicant-supplied) + NSC travel (0–5) |

**Dental decomposes best and mental health decomposes worst.** The app is more useful about teeth than
about psychiatry. That must be visible on the record rather than smoothed away by rendering three
disciplines in one confident ramp.

**Why a decomposed point is worth money, in the rule's own numbers.** This is the part the study can now
state as a fact rather than as a benefit claim: **the score is a hard cutoff attached to named programmes,
and awards are made in descending score order.** Loan-repayment participants must serve at a site with a
score of **14 or higher**; for class year 2027 the scholarship thresholds are **21 and above** for primary
care physicians and nurse practitioners, **18 and above** for primary care physician assistants, **21 and
above** for certified nurse midwives, and **21 and above** for psychiatrists in mental-health shortage
areas (`nhsc.hrsa.gov`; the page itself returns **403** to a machine fetch and these figures come from its
indexed summary — **§4 owes a browser re-read**, and until then §2 must treat 14 / 18 / 21 as *configurable
marks*, not hard-coded constants). Separately, the authority's own guidance on automatic scores states
plainly that only a small set of programmes ration by score, and that loan-repayment **"contracts are
approved in descending order of the HPSA score of the site involved"** (`ohiochc.org` mirror of the HRSA
automatic-scoring guidance, PDF fetched and text-extracted 2026-08-25 — an **older document**, cited for
the mechanism, not for current thresholds).

**So a one-point move is not an abstraction. It is a place in a queue and, at 14, 18 and 21, an
eligibility switch.** A decomposition that shows a record sitting one poverty band below a cutoff is
telling its reader exactly where to spend the effort. **That is the app's lead number**, and §2 must render
the sensitivity against those named marks rather than as a generic ±1.

**The second number: the withdrawal-risk read.** Not a date — there is none — but a **state on the
statutory calendar**, assembled from `HpsStatDes`, the staleness of `HpsDgnLUDT`, `BrkDgnIND`, and the
fixed annual clock. That clock is currently loaded, and the loading is documented:

- **The National Shortage Designation Update re-applies standardised national data to every existing
  designation and re-checks it against the regulatory criteria.** The notice records the September 2025
  update in those terms and records the sequence around it: a status review on 15 October 2024 informing
  the 2024 notice posted 5 November 2024, then the September 2025 update.
- **What an update does to a state's book is large.** A specialist firm's own analysis of the previous
  cycle reports that **"over 1/3 of all US non-facility HPSAs went into Proposed for Withdrawal Status"**,
  and that **"27% of all of the Primary Care HPSAs were still in Proposed for Withdrawal status as of
  6/30/2022"** — roughly one designation in three thrown into jeopardy, with a third of those still
  unresolved nine months later (HPSA Acumen Inc., *A Year in Transition — How to Navigate Proposed for
  Withdrawal Status*, slide deck published by the California rural-health-clinic association; PDF fetched
  and text-extracted 2026-08-25).
- **The current cohort is unresolved and the deadline is published.** The 1 July 2026 notice states that
  HPSAs **"that did not pass the National Shortage Designation Update conducted in September 2025 will be
  maintained in a proposed for withdrawal status after the publication of this FRN, and the state PCOs will
  be allowed additional time to review and update designations. HRSA intends to address those HPSAs with
  the publication of the FRN on or before July 1, 2027."**
- **California is exposed, with a public figure and a named cause.** A regional hospital association
  reports that **"approximately 100 of California's roughly 374 Primary Care Health Professional Shortage
  Area (HPSA) designations are currently 'Proposed for Withdrawal'"**, attributing it to a federal policy
  requiring simultaneous recertifications **combined with resource limitations at the state agency that
  carries the book** (Hospital Council of Northern & Central California, 11 March 2026, read 2026-08-25).

> **This figure and §4's do not agree, and the disagreement is kept rather than resolved by choosing.**
> The association counts **~100 of ~374 designations** in March; §4 counts California **perimeter polygons**
> off the authority's own server in August and finds a different split. The denominators are different
> objects (designations versus published polygons), read five months apart, from two views that §1.4 shows
> disagree by construction. **§4's computed figure is the defensible one for the app to render**, the
> association's is the one the buyer will have read, and the register must be able to survive being
> compared to both. Neither is quoted as *the* number on screen without its date and its source.

**A third number falls out for free, and it is a rule rather than an opinion: what each record unlocks is
computable per record.** The 10 % Medicare incentive attaches to **geographic** HPSAs — so `HpsTypDes`
alone decides it — and it requires the designation to be **current as of 31 December of the prior year**,
which is a *second and different* calendar date from the July notice. Automatic facility designation flows
by statute from health-centre and rural-health-clinic status; tribal population-group designation flows by
statute too. So the app can print, per record, **which doors that record opens and on which clock** — as
the published rule states them, never as an eligibility determination (§1.8).

### 1.6 The benchmarks, page-verified — and what none of them does

Each entry below was opened this pass. Nothing is carried over on trust.

**The designation authority's own free tool set is the real incumbent.** Read from `data.hrsa.gov` on
2026-08-25: an **Explore HPSAs Dashboard** ("explore geographic, population, and facility HPSA designations
data for Primary Care, Dental Health, and Mental Health throughout the United States", filterable by
**discipline, location, score and status**, and documented as **updated daily**); **HPSA Find** (state,
county, discipline, type, **score, status, rural status and update date**); **MUA Find**; **Find Shortage
Area by Address**; **Shortage Area Batch Processing** (**up to 200 addresses**); a **Medicare Physician
Bonus Payment Eligibility Analyzer**; a **Map Tool** and exported map gallery. Downloads in **XLSX, CSV and
SHP**, plus a quarterly PDF summary.

> **The blunt consequence, and it is the most important sentence in this study.** *Selecting designations
> by discipline, score and status and exporting the selection is a solved and free problem.* The authority
> ships it, with a filter set that already includes status and update date, and refreshes it daily. **A
> select-and-export app whose pitch is "scope and export shortage areas" has no product.** The product is
> what happens **between** the selection and the export: the decomposition, the named remainder, the
> three-state withdrawal read against the statutory calendar, and the fact that all of it travels into the
> exported register as evidence. None of that exists in any of those tools — **because the data the
> authority publishes does not contain it.** It has to be reconstructed against the rule.

The rest, verified and dismissed with a reason:

- **Esri / ArcGIS Living Atlas** — the three shortage layers are published in Living Atlas as separate primary care, dental and mental health feature layers, positioned as a ready starting layer that saves analysts processing time, with "simple symbology and text-based legends that communicate the different priority tiers." *(Esri's own article returns **403** to a machine fetch; read via its indexed summary — a §4 obligation.)* A basemap layer and a capability stack, not a designation product. No decomposition, no lifecycle. **Coexist; never "replace."**
- **The health-centre service-area tool** (funded by the same authority, run by a primary-care research centre on a hosted mapping platform, free with an account) — its subject is health-centre penetration by service area, patient-to-target-population ratios and estimated unserved population; it **carries the shortage and underserved boundaries as optional context layers**. Designations are wallpaper there, which is exactly the treatment this app is not allowed to repeat. Read 2026-08-25 via the research centre's and the platform's own product pages.
- **PolicyMap** — carries medically-underserved designations refreshed **quarterly** and, notably, **"The IMU score is now also available to view on PolicyMap. Note that it's only provided in areas that are MUAs or MUPs."** It renders **the value**. It does **not** decompose it into the four variables, and the page says nothing about withdrawal status or designation history. Read 2026-08-25.
- **SparkMap** (a university community-health assessment platform) — publishes a single derived indicator, *"[HPSA Population] / [Report Area Population] × 100"*, across tract, county, city, ZIP and district geographies, from the shortage-area database with 2024 ACS population. It explicitly does **not** carry scores, criteria breakdowns or per-designation status. Read 2026-08-25. **Note what it is:** the shortage designation reduced to a population share — which is precisely the unit this app is forbidden (§1.1) and further evidence that the market treats designations as a context indicator.
- **The network-adequacy incumbent** — the large vendor stack serving health plans on network-adequacy filing is a genuine incumbent in the wider category and **is not a competitor here**: its rule is plan network adequacy, its filer is a payer, its clock is a filing cycle. Federal shortage designation is a different rule, a different filer and a different buyer. Naming it and **staying out of its lane** is the correct move; the certification layer is theirs.
- **State primary-care-office lists and portals** — several were opened (California, Texas, Washington, Pennsylvania, Oregon, Utah, North Carolina). Each publishes a designation list, usually a PDF or spreadsheet, with explanatory pages. **This is the actual daily alternative: a spreadsheet and a PDF.** None decomposes a score; none renders the withdrawal calendar as a state.
- **Recruitment marketplaces** — job platforms carry HPSA explainers and point users at the authority's own find tool. They consume the score as a lead attribute. Not a competitor, and **not the buyer** (§1.7).

**Two benchmarks an incumbent sweep would miss by looking only for map products, and both matter.**

- **The real competitor is a consultancy, not a product.** A specialist firm sells exactly this work as a service: *"Orchestrating Health Shortage Designations"* across HPSA, MUA/MUP and rural health clinic, promising that **"during a 60-day period, we can create a true picture of your medical service area, quantify the dynamics, and prove to the state and federal governments your degree of shortage, if one exists"** (`hpsa.us`, read 2026-08-25). Its published conference deck is **pivot tables of the authority's own quarterly extract, cut by status and by date-of-last-status-update** — the withdrawal-risk read, done by hand, in slides, per engagement. **It never decomposes a score anywhere in the deck.** That is the most useful competitive fact in this study: the market's answer to this question today is **a 60-day paid engagement**, and even that engagement stops short of the arithmetic.
- **The instrument itself is publicly contested, and the buyer's book is the thing at risk.** A 2024 policy analysis argues the designation methodology reflects the mid-1970s workforce, excludes nurse practitioners and physician assistants from the provider ratio, and that many designations have gone decades without re-evaluation; it cites an authority analysis finding that **only 1,312 of 3,458 (38 %)** medically-underserved areas would retain designation if re-run under existing criteria, cutting the population living in underserved areas **from 95 million to 32 million** (Paragon Health Institute, April 2024, read 2026-08-25). A 2026 peer-reviewed paper on including nurse practitioners in the primary-care shortage calculation is in the same argument. **The design consequence is a hard one:** the app renders a **published administrative determination**, and it must never imply that determination is a measurement of need. It reports what the rule produced. It does not defend the rule.

**Nothing found decomposes a score.** The claim was pushed at deliberately, searching for a tool that
explains which criteria produced a given score. What comes back is explanatory fact sheets, state PCO
one-pagers and encyclopaedia entries — **no product**. The reason is now understood rather than assumed:
**the components are not in the published data**, so no tool built by reading the published data can show
them. They have to be reconstructed against the published rule, and the part that cannot be reconstructed
has to be **named**. That is the whole product, and it is one honest step nobody has taken.

### 1.7 The buyer of record — **PUBLIC**, picked, not split

**The state primary-care office analyst who carries the designation book, and the health-centre grant
writer downstream of them who has to evidence a claim.** One buyer, one reading, one act.

They sign because they own the consequence. The state office validates provider data, runs the surveys,
submits into the authority's system, and is the party the federal notice explicitly gives **"additional
time to review and update designations."** The grant writer reads the same record to defend a filing. Both
are reading on the same calendar and both are answering the same question. What kills the sale for this
buyer is an app that cannot show its arithmetic, or that overstates a screen as a determination — which is
exactly why the remainder in §1.5 is **rendered rather than hidden**.

**Explicitly not the buyer, and each exclusion is a design constraint:** the physician-recruitment market,
which wants a score as a lead attribute and would pull the app toward site listings; the hospital-group
strategist, who reads a coverage map for return and would pull it toward ranked investment; and the payer
network team, whose rule is network adequacy, whose incumbent is established, and whose lane this app
stays out of.

### 1.8 The honest scope

**A geographic screen over published administrative determinations, and an arithmetic explanation of them.
Never a determination.** The app does not designate, re-designate, score an application, or establish
eligibility for anything. It renders records the authority has already published and shows how the
published rule adds up over the published inputs. **Every screen and every export says so.**

Each limit below is a finding from the research above, not a disclaimer bolted on:

- **The decomposition is partial by construction and always says by how much.** A record shows its computed
  ratio and poverty contributions and an explicitly labelled remainder band. It never distributes the
  remainder, never estimates the infant health index, and never guesses a travel point.
- **A recomputed contribution that does not reconcile with the published total is reported, not corrected.**
  If the computed floor exceeds `HpsScore`, that record is flagged as a reconciliation failure and shown as
  one. §4 owns the reconciliation rate across California rows, and it is a headline acceptance number.
- **Status is three-valued, dated, and never timeless.** *Designated* · *Proposed for Withdrawal* ·
  *Withdrawn*. Per §1.2, a proposed-for-withdrawal record is **still live and still confers its benefits**
  until the next annual notice — so it may not be greyed out as though dead, and may not be drawn as
  settled. **Rendering a withdrawn record as live, or a proposed-for-withdrawal record as either dead or
  safe, is the one defect this product cannot survive.**
- **Every status carries the date and the view it came from.** Per §1.4 the annual notice is an **April 30
  snapshot published on 1 July** while the warehouse updates continuously, so two authoritative views
  legitimately disagree. The app names which it read.
- **"What it unlocks" is quoted from the rule, per record, and is never an eligibility finding.** The
  Medicare incentive attaches to geographic designations and depends on currency at **31 December of the
  prior year**; score-rationed programmes have their own thresholds and their own descending-order queue. A
  site's actual eligibility is decided by the programme, not by a polygon.
- **Score thresholds are rendered as configurable marks with their authority printed beside them**, never
  as constants baked into the code — the class-year figures in §1.5 come from a page that refused a machine
  fetch and are owed a browser re-read.
- **The score ranges are not commensurable.** Primary care and mental health run **0–25**; dental runs
  **0–26**, and for a different reason (a second doubling plus a fluoridation point). Meanwhile the
  underserved index runs the **opposite direction** — 0 is completely underserved, 100 is best served, and
  **62.0 or less qualifies**. **There is no single correct colour ramp in this app**, and §2 must not reach
  for one.
- **The three shortage layers do not share a schema or a granularity** — primary care is published as
  *designation* boundaries, dental and mental health as *component* boundaries — so a record in one is not
  the same kind of object as a record in another, and the register must say which kind it is holding.
- **The medically-underserved family enters without a decomposition and says so.** Its rule is fully
  published (§1.3) but its layer publishes neither the index nor its inputs (§1.4). It is not given the
  HPSA treatment by analogy.
- **No travel-time claim is made anywhere in this app.** The travel criterion belongs to the authority,
  is computed by its own shortest-path analysis inside its own system, and is unpublished. The app never
  re-derives it, never approximates it with a buffer, and never presents a distance as a proxy for it. It
  sits in the labelled remainder where it belongs. **No routing engine is required by this design** — a
  real advantage, and stated as one.
- **The app reports what the rule produced; it does not defend the rule.** The methodology is publicly
  contested (§1.6). A designation is rendered as an administrative fact, never as a measurement of need.
- **Read-only, analytics only.** No write path, no per-feature edit, no case-management surface; it runs
  identically on Strata Serve and on ArcGIS **because it never writes to either**. The tray is local and
  propose-only: it assembles a document, it does not update a record anywhere.
- **No keyed provider, no cloud round-trip**, and it runs on-premises behind the customer's perimeter.
  Every basemap is keyless and OpenStreetMap-derived.
- **Never truncate silently.** A capped query says **what it measured** and offers to measure the rest.
- **A suppressed cell says "suppressed"** and never renders as zero; a value the publisher does not carry
  reads **"not published"**, never `0`.
- **English only**, LTR throughout, no language switcher and no bilingual labels.

### 1.9 PHI — settled here, in §1, and it does not reshape the question

**The business question is answerable in full from aggregates, and the app needs no patient-level data at
any point.** This was tested against the rule rather than assumed, and the finding is clean.

Every input to a designation is already an aggregate before the authority sees it: census and survey
estimates for population, age and poverty; vital-statistics files for the infant health index; counted
clinician FTE; and applicant-supplied prevalence expressed as **a worst-quartile flag against a national,
regional or state comparison** — a single bit, by the manual's own definition. The app's subject is one
step further removed still: it reads the **published determination** and the **published rule**, both of
which are public administrative records **about places**, not about people. There is no framing under which
a row here is, or could be re-identified as, a person.

**The one place PHI pressure genuinely appears, named rather than deferred.** The infant health index is
derived from vital statistics — infant mortality and low birthweight at the scale of a rational service
area, which is exactly the small-numerator situation vital-statistics publishers suppress. The authority
publishes neither the index nor its inputs per designation. So an app wanting a *complete* decomposition
would be pulled toward reconstructing a small-area infant mortality rate from natality and mortality
microdata. **The same pull exists on the second family**, whose index also takes infant mortality as one of
its four variables.

**It does not do that, and the design forbids it here in §1 rather than in a caveat.** The infant health
index stays inside the labelled remainder. Reconstructing it would mean handling vital records at a
geography where suppression exists for a reason, and then presenting the reconstruction as if it were the
criterion the authority actually scored — a disclosure risk and a falsehood in one move. **The remainder is
not a gap in the product; it is the product behaving correctly**, and §1.5 shows the product is worth
buying with the remainder in place, because the recoverable part is the part attached to the thresholds
that ration money.

**Nothing about the question needed reshaping to survive this.** It was already an aggregate question. The
solution survives §1's PHI test outright.

### 1.10 The out-of-scope language finding

The app ships **English only**, and the research found no reason to reopen it. The rule is a federal
English-language rule; the manual, the notice, the application system and the filing are all in English;
and the reader is an analyst working against those criteria. California has a genuine multilingual
*patient* population, but this app's reader is not a patient and its unit of answer is an administrative
record, not a public service counter. **Recorded as an out-of-scope finding and not acted on** — no second
language is promised, offered or designed for anywhere in this study, and the absent language switcher is
a ruling rather than an oversight.

---

## 1.1 Sibling devices this app may not reuse — confirmed 2026-08-25, in this recipe's own words

*This is the study's confirmation of the boundaries, written to stand alone. It names no other file and
depends on no other file: everything forbidden below is stated here in full, because a finished recipe must
be readable by itself.*

**A. Devices already shipped in this product family, and reserved.** Another application in this family has
shipped and owns five devices. **None of them may be reused here, in any skin, at any scale.**

1. **The coverage curve** — a cumulative distribution of population plotted against a travel measure, with
   the governing rule drawn onto it as a **draggable rule** that re-reads a deficit when it is moved.
2. **The "who's outside" cohort list** — the named list of places and populations on the far side of that
   rule, adopted row by row into the map and back.
3. **The closure page** — remove a facility from supply and read the same measure before / after / who moves.
4. **The hearing packet** — a printable, dark-on-white evidence *document* generated from the app's live
   state, carrying a finding, a threshold and its authority, bands, a cohort with intervals, provenance and
   limits, laid out as a narrative argument.
5. **Population-anchored origins** — measuring from population-weighted settlement anchors rather than
   tract internal points, with the alternative policy badging every number it emits.

**Concretely, this application must not:** lead with a draggable threshold on a distribution · render a
"how many people are beyond X" curve · make a named cohort-of-the-excluded its signature list · re-answer
"what does closing this unit do to the drive" · or generate a hearing-style evidence packet as its
centrepiece. **An export is fine; an export shaped as that packet is not.**

**And it must not produce a population count against a movable threshold as its headline.** That unit of
answer belongs to that sibling. This app's unit is a **designation record**. The study makes the boundary
easy to hold rather than hard, because the research removed the temptation twice over: **this app makes no
travel-time claim at all** (§1.8), so there is no axis for a coverage curve to be drawn against — and
§1.6 found that reducing a designation to a population share is *already* a commodity indicator sold by
other platforms, so adopting that unit would be simultaneously a boundary violation and a competitive
mistake.

> **A caution the study is obliged to add, because §1.5 creates a new way to violate this boundary.** The
> score thresholds that ration money (a site score of 14 for one programme, 18 and 21 for others) are
> **thresholds**, and the app renders records against them. That must never become a **draggable** rule on
> a **distribution**. The marks are **fixed by the programme and printed with their authority**; a reader
> may filter to a band, but may not drag a cutoff across a curve and watch a population figure move. Fixed
> marks on discrete records: permitted, and the point of the product. A movable rule on a cumulative
> distribution: forbidden, and it belongs to the sibling.

**B. The equity-residual device.** Another sibling owns the reading of *outcome against what vulnerability
alone would predict* — a brushable scatter of observed versus expected with a residual and its uncertainty
band, brushed to find places worse than circumstances explain. **Do not build a scatter-brush as the
signature loop here, and do not compute a residual of any kind.** This app renders a **published
administrative determination** and the published arithmetic behind it. It never computes a statistic no
publisher issues, and it never presents a modelled expectation. Where it cannot compute something it says
so and stops — it does not model the gap. **This is now a live temptation rather than a theoretical one:**
§1.6 found published research comparing shortage designations against a vulnerability index and reporting
which counties the designation misses. That comparison is a legitimate piece of scholarship, and **it is
not this app.** Do not bind a vulnerability index, do not render designation-versus-vulnerability
concordance, and do not surface "places the rule missed" — that residual belongs to a sibling and that
argument belongs to a journal.

**C. The facility-record device.** Another sibling owns **one facility's** record: its licensed capability
schedule, its utilisation against that schedule, the origins that depend on it, and the share of its own
catchment that goes elsewhere. **Do not profile a facility here.** The distinction is the rule's own:
designation covers an **area**, or a population group, or — as an automatic statutory consequence of a
facility's status — a **facility, which is a designation *type*, not a facility profile**. Facility-type
records appear in this app **only as designation records with a type code**, never as a site dossier, never
with capability or utilisation attached. The statutory basis makes this easy to hold: an automatic facility
designation is conferred by *what the facility legally is*, not by what it does or how busy it is.

**D. The ranking device.** Another sibling owns the **ranked slate** — candidates ordered by return, where
the rank order *is* the application's navigation. **The tray here is unordered by design, and rank order
may not be used as navigation.** Records accumulate in the order the user selects them; sorting is a table
convenience and never the app's structure; and no record is ever presented as a better investment than
another. The register is a **register**: an unordered set of records, each carrying its own evidence.

> **And a second caution, for the same reason as A.** §1.5 establishes that programmes award **in
> descending score order**. That is a fact about the world and the app may state it on a record. It may
> **not** become the app's navigation. Printing "this programme queues by score" on a record: permitted.
> Ordering the tray by score and calling the top of it the answer: forbidden — that is the ranked slate,
> and it belongs elsewhere.

**E. Two boundaries restated as hard rules, because they are the ones most likely to be violated by
accident.** This app **may not render a cumulative distribution**, **may not drag a threshold**, and **may
not headline a population-beyond-X figure**. Its lead number is a **score decomposition with a named
remainder**; its second is a **three-state withdrawal read on the statutory calendar**. Its export is a
**selection-driven register of records** — never a narrative evidence document generated from one place's
live state, and never laid out as one.

**F. A collision the study surfaced that is not with a sibling at all, and the ruling it needs.** The free
incumbent's own tool set (§1.6) is closer to this app's *skeleton* than any sibling is: the designation
authority already filters designations by discipline, type, score, status, rural class and update date,
already exports XLSX, CSV and SHP, and already refreshes daily. **Treat that as a boundary of the same
kind and the same severity.** This app may not present filtering and exporting as its value; those are
table stakes it inherits, not features it claims. **Every screen must be carrying the decomposition, the
named remainder, or the three-state calendar — or it is a re-render of something the buyer already has for
free.** The commercial test the study leaves behind is blunt: the buyer's current alternatives are a free
daily-updated filter tool, a spreadsheet from a state office, and a 60-day consulting engagement. This app
has to beat the third on speed and the first two on arithmetic, and it does neither by being a nicer
filter.

## 2. UI design spec (front-loaded)

### 2.1 Layout — `Template: select-export`

**`Template: select-export`.** The identifier is recorded for the register; **the silhouette is written out
below in full, so nothing here depends on looking it up.**

**The template's silhouette, inlined.** *A map carrying the records, with a **scope** control beside it
(a spatial scope and an attribute scope) and an accumulating **tray** on the other side. Selections do not
replace one another — they **land in the tray and stay there while the scope changes underneath them**.
The tray keeps its own running summary. One **export** turns the tray into the output document, and **the
output document is the product.** Canonical widget set: `map` · `draw` · `query` · `table` · `kpi` ·
`data-actions` · `print`. Canonical wiring: sketch a scope → select the records inside it → view them in a
table → the tray's `recordsChange` recomputes the summary → export.*

**The one leg of that silhouette that cannot be built today, and what stands in its place.** The canonical
`sketchComplete → selectByGeometry` wire needs two things that are declared but not yet wired end-to-end:
the **`sketchComplete` emitter** on the sketch widget, and `<StrataApp>` supplying the
`onSelectByGeometry` callback the `selectByGeometry` dispatcher routes to. **The silhouette is kept and the
gap is stubbed, not papered over:** a `placeholder` sits in the scope rail where sketch-to-select belongs,
labelled *"Sketch-to-select — pending"*, and the spatial scope that **does** ship carries the loop —
`map` `featureSelect` (click a designation, it lands in the tray) and `map` `extentChange` (pan/zoom
recomputes the on-screen count). `draw` still ships as a live annotation tool on the map. Recorded in §7.

**Why this silhouette is right for this business, in one line.** The buyer's deliverable *is a document* —
the evidence pack that accompanies a designation filing or a grant claim — so the app's spine is the
assembly of that document, and the tray is the draft.

**The signature loop.** *Scope by discipline / score band / withdrawal-risk window → matching designations
accumulate in a **tray that survives the next scope change** → each record carries its **score
decomposition with a named remainder** and its **position on the Federal Register calendar** → the tray
recomputes its summary → one export produces the **designation-evidence register**.*

**Two rules the loop must hold, restated here because they are the two most likely to be broken by
accident.** The tray is **unordered by design** — records sit in the order the user picked them, sorting is
a table convenience and never the app's navigation, and **no record is ever presented as a better
investment than another**. And the export is a **register of records**, never a narrative evidence document
built from one place's live state, and never laid out as one.

#### The three designation states, and the rule for drawing each

*This is the block to read before drawing a single record. §1.2 rules that the calendar is **asymmetric**,
and that asymmetry decides the paint.*

**The rule, restated in this recipe's own words.** A designation switches **on** the moment it is granted.
It switches **off** only at the next annual publication of the shortage-area notice. Therefore a record in
*Proposed For Withdrawal* is **neither dead nor safe**: it is **live today, still conferring every benefit
it confers, and scheduled to lapse at the next notice unless somebody acts.** An app that greys such a
record out is wrong. An app that draws it identically to a settled designation is also wrong. **Three
states, three treatments, and the middle one is the product.**

| State | What it means on the statutory calendar | How this app draws it | Why not otherwise |
|---|---|---|---|
| **Designated** | Settled. Confers its benefits and is not on the withdrawal list | `success` fill at ~40/255, a hairline outline, the word *Designated* in every list, table cell and export row | — |
| **Proposed For Withdrawal** | **Live, and scheduled to lapse at the next annual notice.** Confers every benefit today | `warning` fill at the **same** alpha as Designated — never lighter — plus a **heavier outline** and the words *Proposed For Withdrawal — live until the next annual notice*. It is the loudest thing on the map | Lightening the fill would read as *fading out*, which is the false claim. A heavier outline reads as *flagged*, which is the true one |
| **Withdrawn / departed the register** | Gone. The designation no longer exists and confers nothing | `muted` — **grey is reserved for this state and used nowhere else in the app** — hatched, no fill, and the words *departed the register between \<date A\> and \<date B\>* | Grey means dead. Spending grey on the middle state is the defect §1.8 says this product cannot survive, so grey is spent on exactly one thing |

**And the hard part, measured in §4 cmd 16: the publisher never shows you a withdrawn record. It shows you
one fewer record.** The status field carries **two** values and no coded-value domain; nationally, across
3,850 primary-care perimeter rows, `HPSA_STATUS_DESC='Withdrawn'` returns **zero** (**T21**). A withdrawn
designation is *deleted from the published set*, so the third state is **structurally invisible** in any
single read of the register.

**So the app computes it, from two dated publications, and never from a model.** The third class is the
**set difference by designation id** between the bound live register and the **labelled 2024 comparison
publication** that ships as lane 6 of §3 — *"in the earlier publication, absent from the current one."*
§4 cmd 17 measures it: **4 California primary-care designations**, still rendered `Designated` with a null
withdrawal date by the copy, are **absent from the live national register** — including
`LI-MSSA 151k Highland/San Bernardino East`, **score 18**, which is above two of the three programme marks
in §2.3. Every departed record renders **both publication dates on its face** and is labelled *computed by
comparison, not published as a status*. Nothing here is inferred, modelled or estimated: it is one
published set minus another, with both sources named.

**That is what the comparison layer is for.** §3 lane 6 is not a curiosity and not a footnote — **it is the
only mechanism by which this app can render the third state at all**, which is why it ships in every build
even though it is off by default on the map.

**Three consequences that bind the rest of §2.**

1. **A count of "designations in this area" is meaningless without its state split.** Every count in this
   app renders as `N (D designated · P proposed for withdrawal · W departed)`, never as a bare `N`.
2. **The register export carries the state and both its dates per record**, because a filing that quotes a
   status without its date and its publication is quoting nothing.
3. **The suite asserts all three classes exist even though today's California data fires only two.** A
   class that only appears when the data changes is a class that is never tested — so §6 asserts the
   symbology, the legend row, the table value and the export string for `Withdrawn` against a fixture.

#### The devices this design may not reuse — inlined, standalone

*Stated in full here. Nothing below points anywhere else.*

**A. Five devices are already shipped in this product family and are reserved. None may be reused here, in
any skin, at any scale.**

1. **The coverage curve** — a cumulative distribution of population against a travel measure, with the
   governing rule drawn onto it as a **draggable rule** that re-reads a deficit when it is moved.
2. **The "who's outside" cohort list** — the named list of places and populations on the far side of that
   rule, adopted row by row into the map and back.
3. **The closure page** — remove a facility from supply and read the same measure **before / after /
   who moves**.
4. **The hearing packet** — a printable, dark-on-white evidence *document* generated from the app's live
   state, carrying a finding, a threshold and its authority, bands, a cohort with intervals, provenance and
   limits, laid out as a narrative argument.
5. **Population-anchored origins** — measuring from population-weighted settlement anchors rather than
   tract internal points, with the alternative policy badging every number it emits.

**Concretely, this application must not:** lead with a draggable threshold on a distribution · render a
"how many people are beyond X" curve · make a named cohort-of-the-excluded its signature list · re-answer
"what does closing this unit do to the drive" · or generate a hearing-style evidence packet as its
centrepiece. **An export is fine; an export shaped as that packet is not.** It must also not headline a
**population count against a movable threshold** — that unit of answer belongs to that application. This
app's unit is a **designation record**.

*The study makes this boundary easy rather than hard: **this app makes no travel-time claim at all**
(§1.8), and with no travel measure there is no axis for a coverage curve to be drawn against.*

**B. The equity-residual device is reserved.** Another application owns the reading of *outcome against
what vulnerability alone would predict* — a brushable scatter of observed versus expected, with a residual
and its uncertainty band. **Do not build a scatter-brush as the signature loop, and do not compute a
residual of any kind.** This app renders a published administrative determination and the published
arithmetic behind it; where it cannot compute something it says so and stops, and it never models the gap.

**C. The facility-record device is reserved.** Another application owns **one facility's** record — its
licensed capability schedule, its utilisation against that schedule, and the origins that depend on it.
**Do not profile a facility here.** Designation covers an *area* or a *population group*, or — as an
automatic consequence of a facility's statutory status — a *facility*, which is a **designation type**, not
a site dossier. Facility-type designations appear in this app **only as designation records with a type
code**, never with capability, beds or utilisation attached.

**D. The ranking device is reserved.** Another application owns the **ranked slate**, where the rank order
*is* the navigation. **Rank order may not be used as navigation here**, and the tray is unordered.

**E. And one collision that is not a sibling at all.** The designation authority's own free tool set is
closer to this app's *skeleton* than any sibling is: it already filters designations by discipline, type,
score, status, rural class and update date, and already exports XLSX, CSV and SHP. **Treat that as a
boundary of the same kind.** This app may not present filtering and exporting as its value; those are table
stakes it inherits, not features it claims. **Every screen must be carrying the decomposition, the
remainder, or the calendar — or it is a re-render of something the buyer already has for free.**

#### ASCII skeleton — desktop

```
┌ HEADER (app-shell) ─────────────────────────────────────────────────────────────────────┐
│ ▣ Shortage-Area Explorer                                                                │
│   Which criterion carried this designation, when does it lapse, and what does it unlock? │
│   ┌ publication ──────────────────────────────────────────┐   [ Scope ][ Register ]     │
│   │ HRSA SDMS · warehouse record 2026-08-24 · 494 CA rows │   [ ☀ theme ]               │
│   └───────────────────────────────────────────────────────┘                             │
└─────────────────────────────────────────────────────────────────────────────────────────┘
┌ SCOPE  panel dock:left 320 ┐┌ MAP  (flex) ──────────────────┐┌ TRAY  panel dock:right 340 ┐
│ SCOPE                      ││                               ││ TRAY — 12 records          │
│ ┌ discipline/status/score ┐││   designation polygons        ││ ┌────────────────────────┐ │
│ │ filter  (query builder) │││   painted by STATUS,          ││ │ MSSA 222/Corning     × │ │
│ └─────────────────────────┘││   never by score              ││ │ ME-MSSA 180.1/Orcutt × │ │
│ ┌ where-builder + run ────┐││   ▨ Proposed For Withdrawal   ││ │ LI-MSSA 78.2ll/San F × │ │
│ │ query   → publishes     │││     live until the next       ││ │        … 9 more        │ │
│ │           result rows   │││     annual notice             ││ └────────────────────────┘ │
│ └─────────────────────────┘││   ▧ Designated                ││ TRAY SUMMARY               │
│ ┌ mark proximity ─────────┐││   ▒ departed the register     ││ ▆▆▆▆▆▆ ratio               │
│ │ filter on the derived   │││     (computed by comparison)  ││ ▆▆ poverty                 │
│ │ mark columns:           │││   ⊹ facility (auto-HPSA)      ││ ░░░░░░ remainder           │
│ │  ○ at or above a mark   │││   ░ MUA/P (no decomposition)  ││ 8 of 12 proposed for       │
│ │  ● within 1 pt below    │││   ✗ does not reconcile        ││ withdrawal · 0 departed    │
│ │  ○ one band would cross │││                               ││ 3 within 1 pt of a mark    │
│ └─────────────────────────┘││   ┌─ map chrome ──────────┐   ││ [ data-actions ▾ ]         │
│ ┌ placeholder ────────────┐││   │ + − ⌂ layers basemap  │   ││ [ Open the register ▸ ]    │
│ │ Sketch-to-select        │││   │ measure  sketch       │   ││                            │
│ │ — pending (§7)          │││   └───────────────────────┘   ││                            │
│ └─────────────────────────┘││                               ││                            │
│ ┌ legend (interactive) ───┐││   scale bar · status bar      ││                            │
│ │ click a class → filter  │││                               ││                            │
│ └─────────────────────────┘││                               ││                            │
└────────────────────────────┘└───────────────────────────────┘└────────────────────────────┘
┌ THE SELECTED RECORD  panel dock:bottom 250, collapsible ─────────────────────────────────┐
│ MSSA 222/Corning, Los Molinos, Tehama County          Primary care · score 15 of 25      │
│ ┌ kpi ─────────┐┌ kpi ─────────┐┌ kpi ─────────┐┌ gauge ────────┐┌ feature-info ───────┐ │
│ │ ratio 5561:1 ││ poverty 23.7%││ REMAINDER    ││ recoverable   ││ Proposed For        │ │
│ │ 3 pts × 2 =6 ││ 2 pts        ││ 7 of 25      ││    53 %       ││ Withdrawal —        │ │
│ │              ││              ││ infant health││   ◜◝◜◝        ││ LIVE until the next │ │
│ │              ││              ││ + NSC travel ││               ││ annual notice       │ │
│ └──────────────┘└──────────────┘└──────────────┘└───────────────┘│ designated 1993-04-02│ │
│                                                                  │ updated  2025-09-22 │ │
│ ┌ THE MARKS — fixed by the programme, printed with their author. │ read from HRSA SDMS │ │
│ │            Never draggable, never on a distribution.  ─────────│ warehouse 2026-08-24│ │
│ │  score 15  ├──14──┼───────18───────┼──────21──────┤            └─────────────────────┘ │
│ │            ▲ at/above the 14 mark · 3 pts below the 18 mark                            │
│ │  one poverty band (23.7% → 30%) would add 1 pt → 16. Still below 18.                   │
│ │  ⚠ marks unverified from a machine-readable source — see the provenance note           │
│ └────────────────────────────────────────────────────────────────────────────────────────┘
│ UNLOCKS (quoted from the rule, never an eligibility finding): Medicare HPSA incentive    │
│ payment — GEOGRAPHIC HPSAs only, and the designation must be current at 31 DECEMBER of   │
│ the prior year, which is a different clock from the July notice · NHSC placement ·       │
│ RHC / FQHC programme keys. A site's eligibility is decided by the programme, not here.   │
└──────────────────────────────────────────────────────────────────────────────────────────┘
┌ FOOTER ──────────────────────────────────────────────────────────────────────────────────┐
│ A geographic screen over published determinations. Not a designation, not a certification,│
│ not an eligibility finding. It reports what the rule produced; it does not defend the     │
│ rule. HRSA SDMS · warehouse record 2026-08-24 · California rows, federal method ·         │
│ English only.                                                                             │
└──────────────────────────────────────────────────────────────────────────────────────────┘

   ┌ window "dossier"  (modal, opened by a table row) ────────────────────────┐
   │ ONE DESIGNATION RECORD                                              [×] │
   │ feature-info — every published field, with the ones the rule uses       │
   │ marked, the ones the rule needs and the publisher does not carry marked │
   │ "not published", and the reconciliation verdict stated on its face.     │
   └─────────────────────────────────────────────────────────────────────────┘
```

#### ASCII skeleton — the register page

```
┌ HEADER (same app-shell) ─────────────────────────────────────────────────────────────────┐
┌ THE DESIGNATION-EVIDENCE REGISTER — 12 records, unordered ───────────────────────────────┐
│ ┌ grid columns:4 ──────────────────────────────────────────────────────────────────────┐ │
│ │ ┌ kpi ──────────┐┌ kpi ─────────────┐┌ kpi ─────────────┐┌ gauge ─────────────────┐  │ │
│ │ │ 12 records    ││ 8 proposed for   ││ 341,220 people   ││ 58 % of the score      │  │ │
│ │ │ 4 designated ·││ withdrawal —     ││ (one discipline —││ recovered from         │  │ │
│ │ │ 8 PFW ·       ││ LIVE until the   ││ NOT additive)    ││ published data         │  │ │
│ │ │ 0 departed    ││ next notice      ││                  ││                        │  │ │
│ │ └───────────────┘└──────────────────┘└──────────────────┘└────────────────────────┘  │ │
│ └──────────────────────────────────────────────────────────────────────────────────────┘ │
│ ┌ card: THE CALENDAR THIS REGISTER SITS ON ────────────────────────────────────────────┐ │
│ │ A designation switches ON the day it is granted. It switches OFF only at the next    │ │
│ │ annual notice. A "Proposed For Withdrawal" record is LIVE TODAY and confers every     │ │
│ │ benefit it confers — and is scheduled to lapse unless somebody acts.                  │ │
│ │ Read from HRSA SDMS, warehouse record 2026-08-24. On that read: 267 of 494 California │ │
│ │ AREA designations (perimeter polygons) are Proposed For Withdrawal — 54.0 %.          │ │
│ │ Nationally, 1,009 of 3,850 primary-care perimeter rows — 26.2 %.                      │ │
│ │ ⓘ A published figure you may also have read counts DESIGNATIONS, not polygons, on an  │ │
│ │   earlier date, and reports a different split. Both are quoted with their date, their │ │
│ │   denominator and their source. Neither is "the" number.                              │ │
│ │ ⚠ The publisher never shows a WITHDRAWN record — it shows one fewer record. The       │ │
│ │   "departed" class is computed as a set difference against a dated earlier            │ │
│ │   publication, and every departed record prints both dates.                           │ │
│ └──────────────────────────────────────────────────────────────────────────────────────┘ │
│ ┌ card: WHAT A SCORE IS MADE OF (the rule, drawn — static, per discipline) ─────────────┐ │
│ │ Primary care /25  ▆▆▆▆▆▆▆▆▆▆ ratio ×2 (10) ▆▆▆▆▆ poverty (5) ░░░░░ infant (5)        │ │
│ │                                                             ░░░░░ NSC travel (5)     │ │
│ │ Dental /26        ▆▆▆▆▆▆▆▆▆▆ ratio ×2 (10) ▆▆▆▆▆▆▆▆▆▆ poverty ×2 (10) ░ fluoride (1) │ │
│ │                                                             ░░░░░ NSC travel (5)     │ │
│ │ Mental health /25 ▆▆▆▆▆▆▆ ratio (7) ▆▆▆▆▆ poverty (5) ░░░ elderly ░░░ youth          │ │
│ │                                                       ░ alcohol ░ substance          │ │
│ │                                                       ░░░░░ NSC travel (5)           │ │
│ │ ▆ recoverable from published data   ░ irreducible remainder — named, never split     │ │
│ │ ─────────────────────────────────────────────────────────────────────────────────    │ │
│ │ MUA/P index /100  ░░░░░░░ providers (28.7) ░░░░░░ infant mortality (26.0)            │ │
│ │                   ░░░░░░ poverty (25.1) ░░░░ aged 65+ (20.2)   qualifies at ≤ 62.0   │ │
│ │ ⚠ ALL FOUR ARE MUTED: the rule is fully published, and the layer carries NEITHER the │ │
│ │   index NOR any of its four inputs. This family has NO decomposition and says so.     │ │
│ │   And it runs the OTHER WAY — 0 is completely underserved, 100 is best served.        │ │
│ └──────────────────────────────────────────────────────────────────────────────────────┘ │
│ ┌ card: THE MARKS — fixed by the programme, printed with their authority ──────────────┐ │
│ │ 14  loan repayment: a site must score at or above 14                                 │ │
│ │ 18  scholarship, primary care physician assistants (class year 2027)                 │ │
│ │ 21  scholarship, primary care physicians / NPs / nurse midwives / psychiatrists       │ │
│ │ Awards in these programmes are made in DESCENDING score order. Stated on the record;  │ │
│ │ never used to order this tray — the register is unordered.                            │ │
│ │ ⚠ UNVERIFIED FROM A MACHINE-READABLE SOURCE. The programme's own pages answer 403 to  │ │
│ │   a machine fetch. These are configurable marks, not constants. Confirm against the   │ │
│ │   programme before filing anything against them.                                      │ │
│ └──────────────────────────────────────────────────────────────────────────────────────┘ │
│ ┌ table "register" — every record, every column, CSV / GeoJSON ────────────────────────┐ │
│ │ designation │ discipline │ type │ score │ ratio pts │ poverty pts │ remainder │      │ │
│ │ status │ status read on │ nearest mark │ pts to next mark │ reconciles │ …           │ │
│ └──────────────────────────────────────────────────────────────────────────────────────┘ │
│ ┌ card: PROVENANCE AND LIMITS (prints inside the export) ──────────────────────────────┐ │
│ │ publication · warehouse date · designation vintage · what the remainder contains ·   │ │
│ │ the marks and their unverified state · the two publications behind any "departed"    │ │
│ │ record · "not a certification" · "reports what the rule produced, does not defend     │ │
│ │ the rule" · "populations are per discipline and are not additive"                    │ │
│ └──────────────────────────────────────────────────────────────────────────────────────┘ │
│ [ Export the register (PDF) ]  [ CSV ]  [ share deep-link ]                              │
└──────────────────────────────────────────────────────────────────────────────────────────┘
```

**Phone (`responsive.small`).** Every side-by-side row collapses to a column. The scope rail becomes a top
disclosure, the tray becomes a bottom sheet with its count in the handle, and the selected-record strip
stacks under the map. **The tray count is never hidden** — the whole point of the silhouette is that the
user can watch the document grow.

#### The `AppLayout` sketch

```jsonc
{
  "version": "1",
  "theme": { /* §2.2 */ },
  "splash": { "once": true, "dismissible": true,
              "title": "Which criterion carried this designation?",
              "body": "This app renders published shortage designations and shows how the published rule adds up over the published data. Some criteria cannot be recovered from any public dataset — those are shown as a named remainder, never estimated. A designation marked 'Proposed For Withdrawal' is LIVE TODAY and confers every benefit it confers; it lapses only at the next annual notice. It is a geographic screen, not a designation and not an eligibility finding — it reports what the rule produced and does not defend the rule." },
  "pages": [
    {
      "id": "scope", "type": "fixed",
      "header": { "kind": "row", "gap": 16, "children": [
        { "kind": "column", "children": [
          { "kind": "widget", "widget": { "id": "title", "type": "text",
              "props": { "as": "h1", "content": "Shortage-Area Explorer" } } },
          { "kind": "widget", "widget": { "id": "purpose", "type": "text",
              "props": { "as": "p", "content": "Which criterion carried this designation, when does it lapse, and what does it unlock?" } } } ] },
        { "kind": "widget", "widget": { "id": "prov", "type": "kpi",
            "props": { "label": "Publication", "value": "HRSA SDMS", "unit": "warehouse record 2026-08-24",
                       "status": "ok",
                       "deltaLabel": "494 California area designations — 227 designated · 267 proposed for withdrawal · 0 departed. California rows, federal method." } } },
        { "kind": "widget", "widget": { "id": "nav", "type": "page-nav", "props": { "variant": "tabs" } } },
        { "kind": "widget", "widget": { "id": "themesw", "type": "theme-switch", "props": { "initial": "light" } } }
      ]},
      "footer": { "kind": "widget", "widget": { "id": "scopeline", "type": "text",
        "props": { "as": "p", "content": "A geographic screen over published determinations. Not a designation, not a certification, not an eligibility finding. English only." } } },
      "root": { "kind": "column", "gap": 0, "children": [
        { "kind": "row", "gap": 0, "responsive": { "small": { "kind": "column" } }, "children": [

          { "kind": "panel", "dock": "left", "title": "Scope", "width": 320, "minWidth": 260, "maxWidth": 460,
            "children": [
              { "kind": "widget", "widget": { "id": "disc", "type": "filter",
                  "props": { "layerId": "hpsa", "fields": [
                    { "name": "DISCIPLINE_CLASS_DESC",      "label": "Discipline",        "type": "string" },
                    { "name": "HPSA_STATUS_DESC",           "label": "Status",            "type": "string" },
                    { "name": "HPSA_TYP_DESC",              "label": "Designation type",  "type": "string" },
                    { "name": "HPSA_SCORE",                 "label": "Score",             "type": "number" },
                    { "name": "RURAL_STATUS_DESC",          "label": "Rural status",      "type": "string" } ] } } },
              { "kind": "widget", "widget": { "id": "scope", "type": "query",
                  "props": { "title": "Withdrawal-risk window", "layerId": "hpsa", "fields": [
                    { "name": "HPSA_STATUS_DESC",           "label": "Status",                        "type": "string" },
                    { "name": "HPSA_DESIG_LAST_UPD_DT_TXT", "label": "Last updated",                  "type": "string" },
                    { "name": "HPSA_POVERTY",               "label": "% below 100% FPL",              "type": "number" },
                    { "name": "HPSA_FORMAL_RATIO",          "label": "Population-to-provider ratio",  "type": "string" } ] },
                  "dataSource": { "layerId": "hpsa" } } },
              { "kind": "widget", "widget": { "id": "engine", "type": "designation-engine",
                  "props": { "disciplineField": "DISCIPLINE_CLASS_DESC", "scoreField": "HPSA_SCORE",
                             "povertyField": "HPSA_POVERTY", "ratioField": "HPSA_FORMAL_RATIO",
                             "populationField": "HPSA_DESIGNATION_POP", "fteField": "HPSA_FTE",
                             "providerTypeField": "PROVIDER_TYP_CD_DESC",
                             "statusField": "HPSA_STATUS_DESC", "idField": "HPSA_SOURCE_ID",
                             "onMismatch": "flag",
                             "statusPolicy": {
                               "Designated":               { "class": "designated", "live": true  },
                               "Proposed For Withdrawal":  { "class": "proposed",   "live": true,
                                                             "note": "live until the next annual notice" },
                               "Withdrawn":                { "class": "withdrawn",  "live": false }
                             },
                             "departedFrom": { "sourceId": "hpsa-agol", "idField": "HpsSrcID",
                                               "asOf": "2024-09-07", "class": "withdrawn",
                                               "label": "departed the register — computed by comparison, not published as a status" },
                             "readOn": { "publication": "HRSA SDMS", "warehouseDateField": "DW_RECORD_CREATE_DT_TXT" },
                             "marks": [
                               { "value": 14, "label": "Loan repayment — site must score at or above 14",
                                 "authority": "National Health Service Corps programme guidance", "verified": false },
                               { "value": 18, "label": "Scholarship — primary care physician assistants (class year 2027)",
                                 "authority": "National Health Service Corps programme guidance", "verified": false },
                               { "value": 21, "label": "Scholarship — primary care physicians, NPs, nurse midwives, psychiatrists (class year 2027)",
                                 "authority": "National Health Service Corps programme guidance", "verified": false }
                             ],
                             "marksNotice": "Unverified from a machine-readable source — the programme's own pages answer 403 to a machine fetch. Configurable marks, not constants. Confirm against the programme before filing." },
                  "dataSource": { "fromWidget": "scope" } } },
              { "kind": "widget", "widget": { "id": "marks", "type": "filter",
                  "props": { "layerId": "hpsa", "fields": [
                    { "name": "nearest_mark",              "label": "Nearest programme mark",        "type": "number" },
                    { "name": "points_to_next_mark",       "label": "Points to the next mark",       "type": "number" },
                    { "name": "one_band_move_crosses_mark","label": "One band would cross a mark",   "type": "string" },
                    { "name": "meets_mark_14",             "label": "At or above 14",                "type": "string" } ] } } },
              { "kind": "widget", "widget": { "id": "sketchgap", "type": "placeholder",
                  "props": { "label": "Sketch-to-select — pending the sketchComplete emitter (see §7)", "minHeight": 64 } } },
              { "kind": "widget", "widget": { "id": "leg", "type": "legend",
                  "props": { "title": "Designation status — three states", "interactive": true } } }
            ]},

          { "kind": "widget", "widget": { "id": "map", "type": "map",
              "props": { "config": { "$ref": "layers.json" },
                         /* the standard map controls: the fixed cluster, resizable drawers, Esc = popup →
                            panels → app. No tools — the shipped app enables none. */
                         "mapControls": { "scale": true,
                                          "basemap": { "theme": { "light": "vt-gray", "dark": "vt-gray-dark" } } } } } },

          { "kind": "panel", "dock": "right", "title": "Tray", "width": 340, "minWidth": 280, "maxWidth": 520,
            "children": [
              { "kind": "widget", "widget": { "id": "tray", "type": "selection-tray",
                  "props": { "keyField": "HPSA_SOURCE_ID", "labelField": "HPSA_NM", "ordered": false,
                             "summary": ["ratio_points_weighted", "poverty_points_weighted", "remainder"],
                             "stateField": "status_class",
                             "stateOrder": ["designated", "proposed", "withdrawn"],
                             "stateLabels": { "designated": "Designated",
                                              "proposed":   "Proposed for withdrawal — live until the next notice",
                                              "withdrawn":  "Departed the register" },
                             "flagField": "HPSA_STATUS_DESC", "flagValue": "Proposed For Withdrawal",
                             "capNotice": "showing {n} of {m} — capped, not complete",
                             "emptyText": "Nothing selected yet — click a designation on the map, or run a scope and add the result." },
                  "dataSource": { "fromWidget": "engine" } } },
              { "kind": "widget", "widget": { "id": "kpi-jeopardy", "type": "kpi",
                  "props": { "label": "Proposed for withdrawal, in this tray", "status": "warn",
                             "deltaLabel": "live today — lapses at the next annual notice unless someone acts",
                             "stat": { "field": "is_proposed_for_withdrawal", "op": "sum" } },
                  "dataSource": { "fromWidget": "tray" } } },
              { "kind": "widget", "widget": { "id": "kpi-nearmark", "type": "kpi",
                  "props": { "label": "Within one point of a programme mark",
                             "deltaLabel": "marks are fixed by the programme and unverified from a machine-readable source",
                             "stat": { "field": "within_one_point_of_mark", "op": "sum" } },
                  "dataSource": { "fromWidget": "tray" } } },
              { "kind": "widget", "widget": { "id": "actions", "type": "data-actions", "props": { "hideWhenEmpty": true } } }
            ]}
        ]},

        { "kind": "panel", "dock": "bottom", "title": "The selected record", "width": 250,
          "collapsible": true, "open": true, "children": [
          { "kind": "grid", "columns": 5, "gap": 12, "animate": "fade",
            "animateOptions": { "stagger": 40 }, "responsive": { "small": { "columns": 1 } }, "children": [
            { "kind": "widget", "widget": { "id": "kpi-ratio", "type": "kpi",
                "props": { "label": "Ratio contribution", "unit": "pts",
                           "deltaLabel": "population-to-provider band, doubled for primary care and dental",
                           "stat": { "field": "ratio_points_weighted", "op": "max" } },
                "dataSource": { "fromWidget": "tray" } } },
            { "kind": "widget", "widget": { "id": "kpi-pov", "type": "kpi",
                "props": { "label": "Poverty contribution", "unit": "pts",
                           "deltaLabel": "% of population at or below 100% FPL, doubled for dental",
                           "stat": { "field": "poverty_points_weighted", "op": "max" } },
                "dataSource": { "fromWidget": "tray" } } },
            { "kind": "widget", "widget": { "id": "kpi-rem", "type": "kpi",
                "props": { "label": "Remainder — not recoverable", "unit": "pts", "status": "warn",
                           "deltaLabel": "the criteria the publisher does not carry. Never split, never estimated.",
                           "stat": { "field": "remainder", "op": "max" } },
                "dataSource": { "fromWidget": "tray" } } },
            { "kind": "widget", "widget": { "id": "gauge-recov", "type": "gauge",
                "props": { "label": "Recoverable share of this score", "thresholds": [40, 70], "size": 120,
                           "stat": { "field": "recoverable_share_pct", "op": "avg" } },
                "dataSource": { "fromWidget": "tray" } } },
            { "kind": "widget", "widget": { "id": "detail", "type": "feature-info",
                "props": { "title": "Status, calendar, and the view it was read from",
                           "emptyText": "Select a record." } } }
          ]},
          { "kind": "card", "title": "The marks — fixed by the programme, printed with their authority", "children": [
            { "kind": "widget", "widget": { "id": "markband", "type": "mark-band",
                "props": { "scoreField": "HPSA_SCORE", "scaleField": "score_scale_max",
                           "marksFrom": "engine", "draggable": false,
                           "sensitivity": [
                             { "field": "poverty_points", "label": "one poverty band",
                               "nextValueField": "poverty_next_band_pct", "deltaField": "poverty_next_band_gain" },
                             { "field": "ratio_points",   "label": "one ratio band",
                               "nextValueField": "ratio_next_band_ratio", "deltaField": "ratio_next_band_gain" } ],
                           "notice": "Marks are unverified from a machine-readable source. They are configuration, not constants." },
                "dataSource": { "fromWidget": "tray" } } },
            { "kind": "widget", "widget": { "id": "markfallback", "type": "stacked-bar",
                "props": { "title": "Day-1 fallback if mark-band is not registered — the marks, drawn statically",
                  "horizontal": true, "thickness": 18, "series": [
                    { "label": "0 → 14 — below every mark",            "value": 14, "color": "var(--strata-muted)" },
                    { "label": "14 → 18 — loan repayment",             "value": 4,  "color": "var(--strata-info)" },
                    { "label": "18 → 21 — PA scholarship",             "value": 3,  "color": "var(--strata-primary)" },
                    { "label": "21 → 25 — physician/NP/CNM/psych",     "value": 4,  "color": "var(--strata-success)" } ] } } }
          ]},
          { "kind": "widget", "widget": { "id": "unlocks", "type": "text",
              "props": { "as": "p", "content": "Unlocks, quoted from the rule and never an eligibility finding: the Medicare incentive payment attaches to GEOGRAPHIC HPSAs only, and requires the designation to be current as of 31 December of the PRIOR YEAR — a different clock from the annual July notice; a provider outside the automated payment ZIP list claims it with the AQ modifier. National Health Service Corps placement, Rural Health Clinic certification and health-centre programme keys attach to designation, and the score-rationed programmes award in descending score order. A site's actual eligibility is decided by the programme, not by a polygon." } } }
        ]},

        { "kind": "window", "id": "dossier", "title": "One designation record", "modal": true, "open": false,
          "children": [
            { "kind": "widget", "widget": { "id": "dossier-info", "type": "feature-info",
                "props": { "title": "Every published field", "emptyText": "No record open." } } } ] }
      ]}
    },

    {
      "id": "register", "type": "fixed",
      "root": { "kind": "column", "gap": 16, "children": [
        { "kind": "widget", "widget": { "id": "reg-title", "type": "text",
            "props": { "as": "h2", "content": "The designation-evidence register — unordered" } } },
        { "kind": "grid", "columns": 5, "gap": 12,
          "responsive": { "small": { "columns": 1 }, "medium": { "columns": 2 } }, "children": [
            { "kind": "widget", "widget": { "id": "kpi-records", "type": "kpi",
                "props": { "label": "Records in the register",
                           "deltaLabel": "split by state below — a bare count of designations is not an answer",
                           "stat": { "field": "HPSA_SOURCE_ID", "op": "count" } },
                "dataSource": { "fromWidget": "tray" } } },
            { "kind": "widget", "widget": { "id": "kpi-pfw", "type": "kpi",
                "props": { "label": "Proposed for withdrawal", "status": "warn",
                           "deltaLabel": "LIVE today — confers every benefit it confers, and lapses at the next annual notice unless someone acts",
                           "stat": { "field": "is_proposed_for_withdrawal", "op": "sum" } },
                "dataSource": { "fromWidget": "tray" } } },
            { "kind": "widget", "widget": { "id": "kpi-departed", "type": "kpi",
                "props": { "label": "Departed the register",
                           "deltaLabel": "computed as a set difference against the 2024 comparison publication — not published as a status",
                           "stat": { "field": "is_departed", "op": "sum" } },
                "dataSource": { "fromWidget": "tray" } } },
            { "kind": "widget", "widget": { "id": "kpi-people", "type": "kpi",
                "props": { "label": "Designated population",
                           "deltaLabel": "one discipline at a time — populations from different disciplines are NOT additive",
                           "stat": { "field": "HPSA_DESIGNATION_POP", "op": "sum" } },
                "dataSource": { "fromWidget": "tray" } } },
            { "kind": "widget", "widget": { "id": "gauge-computed", "type": "gauge",
                "props": { "label": "Share of the score recovered", "thresholds": [40, 70],
                           "stat": { "field": "recoverable_share_pct", "op": "avg" } },
                "dataSource": { "fromWidget": "tray" } } }
        ]},
        { "kind": "card", "title": "The calendar this register sits on", "children": [
          { "kind": "widget", "widget": { "id": "cal", "type": "text", "props": { "as": "p", "content":
            "A designation switches ON the day it is granted and switches OFF only at the next annual publication of the shortage-area notice. A record marked Proposed For Withdrawal is therefore LIVE TODAY — it confers every benefit it confers — and is scheduled to lapse at the next notice unless somebody acts. Read from HRSA SDMS, warehouse record 2026-08-24: 267 of 494 California AREA designations (perimeter polygons) are Proposed For Withdrawal, 54.0 %; nationally, 1,009 of 3,850 primary-care perimeter rows, 26.2 %. A published figure you may also have read counts DESIGNATIONS rather than polygons, on an earlier date, and reports a different split — both are quoted here with their date, their denominator and their source, and neither is presented as THE number. And the publisher never shows a withdrawn record: it shows one fewer record. The 'departed' class is computed as a set difference against a dated earlier publication, and every departed record prints both publication dates." } } }
        ]},
        { "kind": "card", "title": "What a score is made of — the published rule, drawn", "children": [
          { "kind": "widget", "widget": { "id": "rule-pc", "type": "stacked-bar",
              "props": { "title": "Primary care — 25 points", "horizontal": true, "thickness": 22, "series": [
                { "label": "Ratio, doubled",                "value": 10, "color": "var(--strata-primary)" },
                { "label": "Poverty",                       "value": 5,  "color": "var(--strata-info)" },
                { "label": "Infant health — not published", "value": 5,  "color": "var(--strata-secondary)" },
                { "label": "NSC travel — not published",    "value": 5,  "color": "var(--strata-secondary)" } ] } } },
          { "kind": "widget", "widget": { "id": "rule-dh", "type": "stacked-bar",
              "props": { "title": "Dental — 26 points", "horizontal": true, "thickness": 22, "series": [
                { "label": "Ratio, doubled",                       "value": 10, "color": "var(--strata-primary)" },
                { "label": "Poverty, doubled",                     "value": 10, "color": "var(--strata-info)" },
                { "label": "Fluoridation — applicant-supplied",    "value": 1,  "color": "var(--strata-secondary)" },
                { "label": "NSC travel — not published",           "value": 5,  "color": "var(--strata-secondary)" } ] } } },
          { "kind": "widget", "widget": { "id": "rule-mh", "type": "stacked-bar",
              "props": { "title": "Mental health — 25 points", "horizontal": true, "thickness": 22, "series": [
                { "label": "Ratio",                             "value": 7, "color": "var(--strata-primary)" },
                { "label": "Poverty",                           "value": 5, "color": "var(--strata-info)" },
                { "label": "Elderly ratio — not published",     "value": 3, "color": "var(--strata-secondary)" },
                { "label": "Youth ratio — not published",       "value": 3, "color": "var(--strata-secondary)" },
                { "label": "Alcohol — applicant-supplied",      "value": 1, "color": "var(--strata-secondary)" },
                { "label": "Substance — applicant-supplied",    "value": 1, "color": "var(--strata-secondary)" },
                { "label": "NSC travel — not published",        "value": 5, "color": "var(--strata-secondary)" } ] } } },
          { "kind": "widget", "widget": { "id": "rule-imu", "type": "stacked-bar",
              "props": { "title": "Medically Underserved Area / Population — index of 100, qualifies at 62.0 or LESS", "horizontal": true, "thickness": 22, "series": [
                { "label": "Providers per 1,000 — not published",   "value": 28.7, "color": "var(--strata-secondary)" },
                { "label": "Infant mortality rate — not published", "value": 26.0, "color": "var(--strata-secondary)" },
                { "label": "% below 100% FPL — not published",      "value": 25.1, "color": "var(--strata-secondary)" },
                { "label": "% aged 65 and over — not published",    "value": 20.2, "color": "var(--strata-secondary)" } ] } } },
          { "kind": "widget", "widget": { "id": "rule-key", "type": "text",
              "props": { "as": "p", "content": "Solid = recoverable from the published record. Muted = the irreducible remainder: criteria the publisher does not carry, three of which (water fluoridation, alcohol prevalence, substance prevalence) live only inside the applicant's own filing and can never be recovered by anyone, and one of which (travel time to the nearest source of care) is computed by the designation authority inside its own system and never published. The Medically Underserved bar is muted END TO END: that rule is fully published as arithmetic, and the layer carries NEITHER the resulting index NOR any of its four inputs — so that family enters this register with NO decomposition and says so on its face. It also runs the other way: 0 is completely underserved, 100 is best served. There is no single correct colour ramp in this app and none is used." } } }
        ]},
        { "kind": "card", "title": "The marks — fixed by the programme, printed with their authority", "children": [
          { "kind": "widget", "widget": { "id": "marks-text", "type": "text", "props": { "as": "p", "content":
            "14 — loan repayment: a site must score at or above 14. 18 — scholarship, primary care physician assistants (class year 2027). 21 — scholarship, primary care physicians, nurse practitioners, certified nurse midwives, and psychiatrists in mental-health shortage areas (class year 2027). Awards in these programmes are made in DESCENDING score order; that fact is printed on a record and is never used to order this tray, which is unordered by design. WARNING — these marks are UNVERIFIED FROM A MACHINE-READABLE SOURCE: the programme's own pages answer 403 Forbidden to a machine fetch, so the figures come from an indexed summary. They ship as configurable marks, not as constants, and they carry this warning on screen and in every export. Confirm them against the programme before filing anything against them." } } }
        ]},
        { "kind": "widget", "widget": { "id": "register", "type": "table",
            "props": { "oidField": "OBJECTID", "layerId": "hpsa", "virtualize": true, "viewportHeight": 420,
                       "columns": ["HPSA_NM","DISCIPLINE_CLASS_DESC","HPSA_TYP_DESC","HPSA_SCORE","score_scale_max",
                                   "ratio_points_weighted","poverty_points_weighted","remainder","remainder_contains",
                                   "status_label","status_read_on","status_publication",
                                   "HPSA_DESIGNATION_DT_TXT","HPSA_DESIG_LAST_UPD_DT_TXT",
                                   "nearest_mark","points_to_next_mark","one_band_move_crosses_mark",
                                   "HPSA_DESIGNATION_POP","medicare_incentive","reconciles"],
                       "fieldAliases": { "HPSA_NM": "Designation", "DISCIPLINE_CLASS_DESC": "Discipline",
                                         "HPSA_SCORE": "Published score", "score_scale_max": "out of",
                                         "ratio_points_weighted": "Ratio pts", "poverty_points_weighted": "Poverty pts",
                                         "remainder": "Remainder", "remainder_contains": "Remainder contains",
                                         "status_label": "Status", "status_read_on": "Status read on",
                                         "status_publication": "Read from",
                                         "nearest_mark": "Nearest mark", "points_to_next_mark": "Pts to next mark",
                                         "one_band_move_crosses_mark": "One band would cross",
                                         "medicare_incentive": "Medicare incentive",
                                         "reconciles": "Reconciles" } },
            "dataSource": { "fromWidget": "tray" } } },
        { "kind": "card", "title": "Provenance and limits — printed inside every export", "children": [
          { "kind": "widget", "widget": { "id": "provtext", "type": "text", "props": { "as": "p", "content":
            "Source: HRSA Shortage Designation Management System, perimeter-polygon and facility-point publications, warehouse record 2026-08-24, native EPSG:4326. Scores and their inputs are as published; the ratio and poverty contributions are computed from the published fields against the published band tables (SDMS Manual for Policies and Procedures, August 2026). The remainder is not distributed and not estimated. STATUS: every status in this register carries the date it was read and the publication it was read from. A status of Proposed For Withdrawal means the designation is LIVE and scheduled to lapse at the next annual notice — it is not expired and it is not safe. A status of 'departed the register' is NOT a published status: it is computed as a set difference between this publication and the dated comparison publication named beside it, and both dates print on the record. MARKS: the programme score marks (14 / 18 / 21) are configuration, not constants, and are UNVERIFIED from a machine-readable source because the programme's own pages refuse a machine fetch — confirm them against the programme before filing. Populations are per discipline and are NOT additive across disciplines — the same person can sit inside a primary-care, a dental and a mental-health designation. Medically Underserved Area / Population records carry no published index score and therefore carry NO decomposition; that is stated on the record rather than left blank. This app was built and verified against California rows; the method is federal and portable to any state with no change of rule, and no claim of national coverage is made. This is a geographic screen, not a designation, not a certification and not an eligibility finding. It reports what the rule produced; it does not defend the rule." } } }
        ]},
        { "kind": "flow-row", "gap": 12, "children": [
          { "kind": "widget", "widget": { "id": "print", "type": "print", "props": { "title": "Export the register" } } },
          { "kind": "widget", "widget": { "id": "share", "type": "share", "props": { "title": "Share this register" } } }
        ]}
      ]}
    }
  ],
  "connections": [ /* the 21 wires in §2.7 */ ]
}
```

**One field name in this sketch is a correction, and it is worth naming.** An earlier draft of this layout
bound `HPSA_DISCIPLINE_CLASS_DESC`. **That field does not exist** — the publisher's own field list calls it
**`DISCIPLINE_CLASS_DESC`** (§4 cmd 16). On this host a mistyped `outFields` returns `features: []` **with
no error object** (**T5**), so the wrong name would have rendered as *"California has no designations"* and
looked like a data problem rather than a typo. Every field name in this layout is now taken from an
`outFields=*` response, and §5 B makes that assertion a build step.

### 2.2 Theme — `ThemeSpec`, with its contrast measured

**Light, header present.** This is a document-assembly console read at a desk, beside a filing deadline and
next to a spreadsheet, and its output is printed — so light is the *working* mode here, not the export
mode. Dark ships as a genuine second mode for long sessions, and every informational colour is measured in
both.

```jsonc
"theme": {
  "mode": "light",
  "colors": {
    "primary":   "#1d4ed8",   // the recoverable part of a score, and the designation ink
    "secondary": "#6b21a8",   // THE REMAINDER — a colour of its own, never a tint of the primary
    "success":   "#15803d",   // Designated
    "warning":   "#a04a00",   // Proposed For Withdrawal
    "danger":    "#b42318",   // a record whose arithmetic does not reconcile
    "info":      "#0e6b8a",   // the poverty contribution, and facility (auto-HPSA) designations
    "light":     "#f4f6f8",
    "dark":      "#0e1116"
  },
  "fonts": { "scale": "default" },
  "variables": {
    "--strata-radius-md": "6px",
    "--strata-elevation-1": "0 1px 3px rgb(0 0 0 / .08)",
    "--strata-muted": "#475467"   // WITHDRAWN / departed the register — and nothing else in this app
  },
  "overrides": { "kpi": { "--strata-mono": "ui-monospace, 'SF Mono', monospace" } },
  "basemap": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" }
}
```

**Measured contrast — every informational state, both modes.** WCAG 2.x relative luminance, computed
against the app background **and** the panel background, which is the surface most of these colours
actually sit on.

| Role | Light hex | on `#ffffff` | on panel `#f4f6f8` | Dark hex | on `#0e1116` | on panel `#161b22` |
|---|---|---|---|---|---|---|
| foreground | `#101828` | **17.75:1** | **16.38:1** | `#e6edf3` | **16.00:1** | **14.64:1** |
| primary — recoverable | `#1d4ed8` | **6.70:1** | **6.19:1** | `#7cb0ff` | **8.57:1** | **7.83:1** |
| secondary — the remainder | `#6b21a8` | **8.72:1** | **8.05:1** | `#c8a2f5` | **8.95:1** | **8.19:1** |
| success — **state 1: Designated** | `#15803d` | **5.02:1** | **4.63:1** | `#5ed88a` | **10.51:1** | **9.61:1** |
| warning — **state 2: Proposed For Withdrawal (live)** | `#a04a00` | **6.04:1** | **5.58:1** | `#f2b25c` | **10.17:1** | **9.31:1** |
| muted — **state 3: Withdrawn / departed the register** | `#475467` | **7.69:1** | **7.10:1** | `#a4b0bd` | **8.58:1** | **7.84:1** |
| danger — does not reconcile | `#b42318` | **6.57:1** | **6.07:1** | `#ff8b7d` | **8.32:1** | **7.61:1** |
| info — poverty / facility | `#0e6b8a` | **6.02:1** | **5.56:1** | `#6fd3f0` | **11.03:1** | **10.09:1** |

**Worst measured value across both modes and both surfaces: 4.63:1** (success on the light panel).
**Every informational state clears 4.5:1 in both modes — including all three designation states.**

**Three rules the palette exists to enforce — all three findings from §1, not taste.**

- **Grey is spent on exactly one thing, and that is the whole point of the palette.** `muted` is the ink of
  the **third** state — *withdrawn, departed the register, confers nothing* — and it appears nowhere else as
  a status. That is what makes it safe to draw **Proposed For Withdrawal at the same fill alpha as
  Designated**, differing only by hue and by a heavier outline. §1.2's asymmetric calendar says a
  proposed-for-withdrawal designation is **live today**; a lighter or greyer fill would say *fading*, which
  is false, and §1.8 names that as the one defect this product cannot survive. **The palette encodes the
  rule: fade means dead, and only dead things fade.**

- **There is no single correct colour ramp in this app, so the map does not use one.** Dental scores run
  0–26 where the others run 0–25, and the Index of Medical Underservice runs *the other way* (0 is
  completely underserved, 100 is best served). A shared ramp keyed to 25 is a bug, and a ramp shared across
  the two designation families inverts for one of them. **The map therefore paints by STATUS, not by
  score** — `success` Designated, `warning` Proposed For Withdrawal, `info` facility designation, a neutral
  hatch for Medically Underserved Areas — and the score appears as a **number in a label and a bar in the
  decomposition**, where its scale can be printed beside it. Polygon fills sit at ~40/255 alpha so
  overlapping designations from three disciplines stay readable.
- **The remainder gets a colour of its own.** It is `secondary` — purple — not a lighter tint of the
  primary. A tint reads as *"less of the same thing"*; the remainder is **a different thing**: the part of
  a published score that no public dataset can recover. Making it visually distinct is the honesty of the
  product rendered in paint.

**No colour carries meaning alone.** Every status also carries a word in the table and the tray, a glyph in
the legend, and a distinct outline weight on the map — and the middle state's word is never bare *"Proposed
For Withdrawal"* but **"Proposed For Withdrawal — live until the next annual notice"**, because the bare
phrase is the thing a reader misreads as *expired*. An `@media print` block forces the light tokens
whichever mode is on screen, so the exported register is always dark-on-white. MapLibre paint cannot read
CSS custom properties, so the map's ink is a second palette re-applied on every light↔dark basemap flip.

**And the palette is deliberately short of a ramp for the marks.** The programme marks in §2.3 are drawn as
**tick marks on a discrete axis**, in `foreground` with the score's own dot, never as a gradient and never
as bands of colour along a distribution. Colour would make them look like a scale that can be slid; they
are fixed numbers set by a programme, and §1.1 bars this app from ever making a threshold draggable.

### 2.3 The decomposition — the thing on screen that exists nowhere else

For each record the app shows four numbers and one sentence, and every one is either published or computed
from published inputs against the published rule:

| What | Where it comes from | Rendered as |
|---|---|---|
| **Published score** | `HPSA_SCORE`, as published | the headline, **with its scale beside it** (`15 of 25`) |
| **Ratio contribution** | `HPSA_FORMAL_RATIO`, or the no-provider branch on `HPSA_DESIGNATION_POP` when `HPSA_FTE` is 0, banded per discipline, **doubled** for primary care and dental | a `kpi` and the solid head of the bar |
| **Poverty contribution** | `HPSA_POVERTY` against the six-band FPL table, **doubled for dental** | a `kpi` and the second solid segment |
| **Remainder** | `HPSA_SCORE` minus the two, **reported as a band and never split** | a `kpi` in `secondary`, with `remainder_contains` naming exactly which criteria are inside it |
| **"What it unlocks"** | `HPSA_TYP_DESC` — the Medicare incentive attaches to **geographic** designations only, **and requires the designation to be current as of 31 December of the prior year**, a different clock from the July notice; a provider outside the automated payment ZIP list claims it with the **AQ modifier** | a sentence quoted from the rule, carrying **both** clocks, explicitly not an eligibility finding |
| **Where the score sits against the programme marks** | `HPSA_SCORE` against the configured marks, and the **next band** in each recoverable criterion | the mark band below — never a slider |

**The asymmetry is shown, not smoothed.** Measured across all 494 California designations (§4 cmd 6): the
app recovers **66.3 % of a dental score**, **64.2 % of a primary-care score**, and only **45.3 % of a
mental-health score**. **This app is more useful about teeth than about psychiatry**, and it says so on the
face of every record rather than rendering three disciplines in one confident ramp.

**A record whose arithmetic does not reconcile is reported, not corrected.** If the computed floor exceeds
the published total, the record is flagged `danger` and shown as a reconciliation failure, in the tray and
in the export. **§4 cmd 6 measured the rate: 494 of 494 reconcile, zero failures** — which is exactly why
the flag must exist and be asserted in a suite rather than assumed away.

#### The sensitivity read — against the named programme marks, never a generic ±1

**A one-point move is not an abstraction: it is a place in a queue and, at three specific numbers, an
eligibility switch.** §1.5 establishes the mechanism from the rule itself — a small set of programmes
ration by score, and their contracts are approved **in descending order of the site's score**. So the app
does not render a generic "±1 point" sensitivity. It renders the record against the marks that actually
decide something, and states what a **one-band move in a recoverable criterion** would do to it.

| Mark | What it decides |
|---|---|
| **14** | Loan repayment — a site must score at or above 14 |
| **18** | Scholarship, primary care physician assistants (class year 2027) |
| **21** | Scholarship, primary care physicians, nurse practitioners, certified nurse midwives, and psychiatrists in mental-health shortage areas (class year 2027) |

**The three constraints on how this is drawn, and none of them is optional.**

1. **The marks are configuration, not constants, and they carry their authority on screen.** They live in
   `designation-engine.props.marks` as `{value, label, authority, verified}` and are printed with the
   programme named beside them. §1.8 rules this and §4 cmd 15 explains why it is not pedantry: **the
   programme's own pages answer `403 Forbidden` to a machine fetch** — the entire `nhsc.hrsa.gov` /
   `bhw.hrsa.gov` host family sits behind an edge deny — so every mark ships `verified: false` and the app
   says so, on the record, in the marks card and in every export (**T23**). A number that decides money and
   cannot be verified from the wire is allowed to ship **only** while it is visibly flagged as unverified.
2. **Fixed ticks on a discrete record. Never a draggable rule on a distribution.** §1.1 makes this a hard
   boundary: a reader may *filter* to a mark band, and may read where one record sits against a fixed tick.
   A reader may **not** drag a cutoff across a curve and watch a population figure move — that is a
   sibling's device, and §1.5 created the temptation by putting real thresholds into this app. The
   `mark-band` widget takes **`draggable: false` as a constraint, not a default.**
3. **The sensitivity is computed only over the criteria the app can actually recover, and it says so.**
   The record shows: *"one poverty band (23.7 % → 30 %) would add 1 point → 16. Still below 18."* It shows
   the same for the next ratio band. **It never says what would happen if the remainder moved**, because the
   remainder's criteria are unrecoverable (**T19**) and a sensitivity over an unknown is a guess wearing a
   number. Where the whole gap to the next mark sits inside the remainder, the record says exactly that:
   *"the gap to the next mark cannot be closed by anything this app can see."*

**Rank order is a fact on a record, never the app's navigation.** The record may print *"this programme
awards in descending score order"* — that is the rule. The tray is still **unordered**, sorting is still a
table convenience, and no record is ever presented as a better investment than another (§1.1 D).

### 2.4 KPI strip, the register table, and what is deliberately *not* a chart

**KPI cards and gauges are live via `stat` + a bound source — no `connections` needed.** `kpi-ratio`,
`kpi-pov`, `kpi-rem`, `gauge-recov`, `kpi-jeopardy` and `kpi-nearmark` bind `fromWidget:"tray"` and
recompute as the tray changes; `kpi-records`, `kpi-pfw`, `kpi-departed`, `kpi-people` and `gauge-computed`
do the same on the register page. The provenance chip `prov` is a `kpi` with `status`, naming the
publication, its warehouse date **and the state split** — because §2.1 rules that a bare count of
designations is not an answer in this app.

**Every count in this app is a stated figure, not a floating one.** §1.5 leaves this recipe with two
published jeopardy figures that do not agree — one counting **designations** on an earlier date, one
counting **published perimeter polygons** on this one — and rules that the register must survive being
compared to both. So a jeopardy number here is **never rendered bare**. It always carries three things:

- **its date** — the warehouse record date the rows were read on (`DW_RECORD_CREATE_DT_TXT`, 2026-08-24);
- **its denominator, named as the object it counts** — *"of 494 California **area designations**
  (perimeter polygons)"*, never just *"of 494"*;
- **its publication** — HRSA SDMS, the publisher's own server, not a republication.

The calendar card on the register page states both figures side by side with their dates and denominators
and **declines to name either as *the* number**. That is not hedging; §1.4 shows the two views of this
register **disagree by construction** — a legally-operative annual snapshot two months stale at
publication, beside a continuously-updated warehouse — so an app that resolved the disagreement by picking
would be asserting something neither publisher asserts.

**The register table** is the virtualized `AttributeTablePanel` bound to `fromWidget:"tray"`, carrying both
the published columns and the derived ones (`ratio_points_weighted`, `poverty_points_weighted`,
`remainder`, `remainder_contains`, `medicare_incentive`, `reconciles`). A row click adopts the record — the
map flies, the popup opens, the dossier window opens, the decomposition strip follows — and **clicking the
same row again releases it**, the shipped adopt/release gesture whose empty `oids` payload clears every
sink.

**`chart` and `carto` are deliberately not used, and the reason was read in the source rather than
assumed.** `ChartPanel` resolves a chart's data through an `onQueryData(source)` callback and `CartoPanel`
through `onQuery`; **`<StrataApp>` injects neither** — `grep -rn "onQueryData\|onQuery\b"` over
`strata/packages/core-map/src/react/app/` returns nothing. A declaratively-authored chart therefore renders
its shell and can only show data pasted inline as a snapshot, and **a snapshot of a register that moved 267
records into jeopardy this quarter is precisely the defect this app cannot ship.** Everything chart-shaped
here is a `stacked-bar`, a `kpi` or a `gauge`, all of which read live values.

### 2.5 The three new widgets and their day-1 fallbacks

All three obey the freestyle-charter widget contract: delivered **app-local** via `mergeRegistry` /
`<StrataApp registry={…}>` with no core change; a plain React component receiving its `WidgetSpec.props`
plus the threaded `id`/`bus`/`outputs`/`dataSource`/resolved `source` and the app `context`; driving the
map **through the store**, never by ad-hoc map calls; emitting **only shipped `StrataTriggerType` values**;
consuming data only through `dataSource` resolution; styled with `--strata-*` tokens only.

| Registry key | Purpose | Props | Emits | Honors | `dataSource` | **Day-1 fallback (ships with no core change)** |
|---|---|---|---|---|---|---|
| **`designation-engine`** | Owns the arithmetic **and the calendar**. Reads designation rows, applies the published band tables per discipline — ratio (doubled for primary care and dental), poverty (doubled for dental) — computes the remainder as `score − floor`, names what the remainder contains, derives `medicare_incentive` from the designation type, sets `reconciles`, resolves the **three-state** status class, computes the **departed** class as a set difference against the comparison publication, stamps every status with the date and publication it was read from, and places the score against the **marks**. Publishes the decomposed set as an output. | `disciplineField`, `scoreField`, `povertyField`, `ratioField`, `populationField`, `fteField`, `providerTypeField`, `statusField`, `idField`, **`onMismatch`** `"flag"`\|`"drop"` (default **`flag`**), **`statusPolicy`** (the three states + `live` + a note), **`departedFrom`** `{sourceId,idField,asOf,class,label}`, **`readOn`** `{publication,warehouseDateField}`, **`marks`** `{value,label,authority,verified}[]`, `marksNotice` | `recordsChange`, `countChange` | `filter`, `refresh` | `{ layerId }` or `{ fromWidget }` | **Derive the columns at ingest.** `/analyze` writes `ratio_points_weighted`, `poverty_points_weighted`, `remainder`, `remainder_contains`, `recoverable_share_pct`, `medicare_incentive`, `reconciles`, `is_proposed_for_withdrawal`, `is_departed`, `status_class`, `status_label`, `status_read_on`, `status_publication`, `score_scale_max`, `nearest_mark`, `points_to_next_mark`, `one_band_move_crosses_mark`, `within_one_point_of_mark`, `poverty_next_band_pct`, `poverty_next_band_gain`, `ratio_next_band_ratio` and `ratio_next_band_gain` onto the layer as real fields, and every downstream widget (`table`, `kpi`/`gauge` `stat`, the `marks` filter, `popupInfo` Arcade) reads them directly. **Keeps the whole product**; loses only live recomputation if a band table or a mark is edited in-session |
| **`selection-tray`** | The accumulating tray. Records **land and stay** while the scope changes underneath them; it is **unordered by construction** (`ordered:false` is a constraint, not a default); it renders its own running summary as a stacked decomposition, a **three-state** split and a near-mark count; it publishes the tray as an output so the register table, the KPI strip and the export all read one thing. | `keyField`, `labelField`, **`ordered:false`**, `summary` (field list), **`stateField`** + **`stateOrder`** + **`stateLabels`** (the three states), `flagField` + `flagValue`, `emptyText`, `capNotice` | `recordsChange`, `rowSelect`, `categorySelect` | `filter`, `viewInTable`, `showHide`, `export` | `{ fromWidget }` | **`table` + `data-actions` + the `kpi`/`gauge` `stat` cards already in the layout**, bound to `fromWidget:"engine"`. Keeps the list, the summary, the state split, the selection gestures and the export; **loses accumulation across a scope change** — the list becomes the current scope result. The recipe ships both, so the app is complete either way |
| **`mark-band`** | The sensitivity read. Draws one record's score on a **discrete axis with fixed ticks** at the configured marks, states the distance to the next mark, and states what one band-move in each **recoverable** criterion would do — never what a move in the remainder would do. Prints each mark's authority and its `verified` state. | `scoreField`, `scaleField`, `marksFrom` (the engine's id), **`draggable:false`** (a constraint, not a default), `sensitivity` `{field,label,nextValueField,deltaField}[]`, `notice` | *(none — it is a read-out, not an emitter)* | `filter` | `{ fromWidget }` | **A static `stacked-bar` drawing the mark segments** (0→14, 14→18, 18→21, 21→max) beside the record's `kpi` score and the derived `points_to_next_mark` / `one_band_move_crosses_mark` columns in the table. Keeps the marks, their authority, the unverified warning and the per-record distance; **loses only the drawn tick axis** |

**`onMismatch` is not cosmetic.** `"drop"` would silently remove any record whose arithmetic disagrees with
the published score — the one behaviour that would turn a candour feature into a lie. The default is
`"flag"`, and §6 asserts it.

**`statusPolicy` is not cosmetic either, and it is why the engine — not the symbology — owns the calendar.**
The three states are declared in one place, with `live: true` on **both** `Designated` and `Proposed For
Withdrawal`, so a downstream widget can never accidentally treat the middle state as dead by reading a
string. The symbology, the legend, the tray, the table and the export all read `status_class` and
`status_label` from the engine; **none of them re-derives the state from `HPSA_STATUS_DESC` itself.** One
source of truth for a rule §1.8 calls the one defect this product cannot survive.

**`departedFrom` is what makes the third state renderable at all.** The publisher's status field carries
only two values and no domain (**T21**); a withdrawn designation is deleted, not flagged. So the engine
takes a **second, dated publication** and marks any id present there and absent here as `withdrawn`, with
both dates. It is a set difference over two published registers — no model, no estimate, nothing inferred —
and every such record is labelled *"computed by comparison, not published as a status"*. **Without a
configured `departedFrom` the app renders two states and says on the calendar card that the third is not
observable from a single publication.** It never silently pretends the third state is empty.

**`marks[].verified` is load-bearing, not metadata.** Every mark ships `verified:false` today because
§4 cmd 15 could not reach the programme's pages from the wire (**T23**), and the `false` **renders** — in
the mark band, in the marks card and in the export's provenance block. A mark may not be drawn without its
verification state beside it.

**`capNotice` is not cosmetic either.** Whenever the tray holds fewer records than the scope matched it
must say **"showing N of M — capped, not complete"** on screen and in the export. §4 cmd 10 is why: one of
this app's own servers truncates at 1,000 rows with **no signal in the response at all**.

### 2.6 Capability sweep — every major capability, used or refused with a reason

| Capability | Used here / refused with a reason |
|---|---|
| **`map`** | The spine of the scope page — designation polygons, facility points, MUA/P hatch |
| **`legend`** (interactive, store-read) | In the scope rail, `layers` **omitted** so it reads the store live; a class click filters by **status**, and it carries **all three** designation states as rows even when one has no features in the current read — an absent row would read as an absent state (§2.1) |
| **Threshold / cutoff rendering** | **Used as fixed ticks, and the alternative is barred.** The programme marks 14 / 18 / 21 are drawn on a **discrete record axis** with their authority and their `verified:false` printed beside them. **No draggable rule, no cumulative distribution, no population-beyond-X figure** — §1.1 reserves that device, and §1.5 created the temptation by putting real money-rationing thresholds into this app |
| **Comparison publication as a device** | **Used, and load-bearing rather than decorative.** A second, dated publication of the same register is bound off-by-default purely so the engine can compute the third designation state as a set difference. This is the only mechanism by which a withdrawn designation is observable at all (**T21**, **T22**) |
| **`layer-panel`**, **`basemap`** | As the standard map-controls cluster (`mapControls`) — one fixed cluster, one drawer at a time, **resizable** by its edge grip (drag or arrow keys, 260–520 px); `Esc` closes an open popup first, then the drawer, then the app's own steps; keyless OSM-derived only, the faint-shading pair `vt-gray` / `vt-gray-dark` so the status hatches read on a quiet ground |
| **`measure`**, **`draw`** | On the map. `draw` is the template's sketch tool; both revert to `identify` when closed |
| **`status-bar`** | Coordinates / zoom / scale under the map |
| **`bookmarks`** | Not used — the scope is an *attribute* scope, and a saved viewpoint would suggest the geography is the unit of answer. The record is |
| **`near-me`**, **`add-data`** | Not used — a fixed, curated federal register with a stated vintage is the product's guarantee; a user-added layer would put unattributed geometry into an evidence document |
| **`elevation`** | Not used — there is no terrain question inside a designation record |
| **`table`** | The register itself, virtualized, with adopt/release row selection |
| **`chart`**, **`carto`** | **Deliberately not used — verified in source, not assumed.** `<StrataApp>` injects neither `onQueryData` nor `onQuery`, so a declarative chart can only render an inline snapshot, and a snapshot of a moving register is the defect this app cannot ship (§2.4) |
| **`filter`**, **`query`** | **Two `filter`s and one `query`.** `disc` is the discipline / status / score / type scope; **`marks` is the mark-proximity scope** over the derived columns (`nearest_mark`, `points_to_next_mark`, `one_band_move_crosses_mark`, `meets_mark_14`) — the facet that answers *"which of my designations are one band below money?"*; `query` is the withdrawal-risk where-builder and **publishes its result rows as an output** |
| **`date-filter`** | **Not used, and this is a finding rather than an omission.** The lapse date does not exist: `HPSA_WITHDRAWAL_DT` is published and **NULL on 100 % of California rows** (§4 cmd 8), because withdrawn designations are *removed* from the set rather than flagged in it. A date-range picker over a permanently empty field is a control over nothing. The withdrawal-risk facet is built on **status + last-update staleness** instead |
| **`feature-info`** | The record dossier inside the `window`, and the status/calendar cell in the strip |
| **`data-actions`** | Quick actions on the tray selection — zoom, flash, view in table, export, clear |
| **`kpi`**, **`gauge`**, **`stacked-bar`**, **`sparkline`** | `kpi`/`gauge` carry every live number via `stat` + a bound source. `stacked-bar` draws **the rule's anatomy** statically, and the tray's running decomposition inside `selection-tray`. **`sparkline` not used** — there is no time series here; a designation carries one date, not a trend |
| **`text`**, **`card`**, **`divider`**, **`button`**, **`menu`**, **`list`/`gallery`** | `text` and `card` carry the scope line, the rule key and the provenance block. **`button`/`menu` not used**: their `buttonClick` emitter is Phase-2 pending, so nothing load-bearing may depend on one — navigation uses `page-nav`, and the dossier window opens from a `rowSelect`-driven `showHide` |
| **`image`**, **`video`**, **`embed`** | Not used — no media belongs in an evidence register, and an embedded external page would be an outbound call from inside a customer perimeter |
| **`swipe`**, **`controller`** | Not used — `swipe` compares two surfaces (a sibling's device) and `controller` duplicates the house map chrome |
| **`placeholder`** | **Used, once and deliberately:** the sketch-to-select slot in the scope rail, labelled as pending (§2.1, §7) |
| **`share`** | On the register page — a deep link that reproduces the register |
| **`print`** | The register export (PNG/PDF via `@strata/export`) |
| **`theme-switch`** | In the header, `initial:"light"` **matching `theme.mode`** so the two agree at load and the basemap does not swap on first paint |
| **`page-nav`** | Header tabs across the two pages |
| **`weighted-overlay`**, **`analysis`** | **`weighted-overlay` refused on principle:** this app deliberately scores nothing and weights nothing — it renders a published score and decomposes it against a published rule, and a suitability slider would re-introduce exactly the opacity the product exists to remove. **`analysis` is used at build time**, not at runtime, to derive the decomposition columns (the `designation-engine` fallback) |
| **Layout `row` / `column` / `grid` / `card` / `flow-row`** | Throughout — the KPI grid, the rule card, the export row |
| **Layout `panel`** | Three — scope (left), tray (right), selected record (bottom, collapsible). All resizable by default; `width` is where each **opens**, not where it stays |
| **Layout `window`** | The record dossier, modal, opened by `rowSelect` → `showHide` |
| **Layout `splitter`** | **Not used** — three docked panels around a map already give the drag handles a splitter would, and nesting both makes the resize model ambiguous |
| **Layout `accordion`** | Not used — the scope rail is short enough to read whole, and collapsing it would hide the thing the user is about to export |
| **Layout `views` + `mapState`** | **Not used, and refused on a boundary rather than on taste.** Tabs that fly the map and swap filters is storytelling, and a stepped narrative over a pinned map is a sibling's device. This app's navigation is a scope and a tray |
| **Scroll pages / multi-page** | Two `fixed` pages. **No scroll page** — an evidence register is a working surface, not an article |
| **App-shell `header` / `footer` / `splash`** | All three. Header carries identity, publication provenance, nav and theme; footer carries the scope line on every screen; `splash` (`once:true`) teaches the remainder idea in one sentence before the user can misread a score |
| **Connections (trigger→action matrix)** | 21 wires, §2.7, **every one on a shipped emitter** |
| **DataSource linking (`sourceId` / `fromWidget`)** | The chain `scope → engine → tray → {register + the mark band + 11 KPI/gauge cards}`. **Thirteen widgets are alive with no `connections` at all** |
| **`FileDataSource` / `RestDataSource` / `StreamDataSource`** | **`FileDataSource` used** — a primary-care office's own list of designation IDs under review, uploaded as CSV, scopes the tray to that book. **`RestDataSource` not needed** (every source is an ArcGIS service). **`StreamDataSource` refused**: nothing here is real-time, and a polling badge on a register that changes quarterly would manufacture a false sense of currency |
| **Processing: `buffer` / `hexbin` / `hotspot` / `overlay` / `aggregate`** | **All refused at runtime, for one reason.** This app measures no distance and computes no surface. A buffer would be the straight-line ring the boundaries forbid; a hexbin or a Getis-Ord surface would imply a statistical significance an administrative determination does not have. `overlay`/`aggregate` run **only at build time**, to attach a county name to each designation for the register's columns |
| **Plugin: routing (OSRM / Valhalla, isochrones)** | **Refused — and it is an advantage.** The travel criterion in the rule is the authority's own shortest-path analysis, computed inside its system and unpublished. This app never re-derives it, never approximates it with a buffer, and never presents a distance as a proxy; it sits in the labelled remainder. **No routing engine is required by this design**, so there is nothing to self-host and nothing that could leak a customer's geography |
| **Plugin: search (Nominatim)** | **Refused on the perimeter rule** — a geocoder is an outbound call the app would make from inside a health organisation's network. The scope is by attribute and by map click |
| **Plugin: time slider** | Not used — a designation carries one date, not a time series; animating it would animate nothing real |
| **Plugin: status bar** | Used, under the map |
| **Export / atlas / report** | The **register export** is the product (`print` + the `export` action), carrying the records, their decompositions, the remainder key, the status and calendar per record, and the provenance block. **No atlas** — one page per record would turn the register into the narrative packet a sibling owns |
| **Arcade** | Used in `popupInfo` and `drawingInfo`: the status classification, the decomposition sentence, the `remainder_contains` string, and a **"not published"** label wherever the publisher carries no value — never `0` |
| **Structured theme (roles, type scale, motion, states)** | Full `ThemeSpec` — eight roles, `fonts.scale`, `variables` for radius and elevation, a `kpi` override for tabular numerals, and `basemap.follow` pinning the light/dark pair |
| **Animation (`animate` / `animateOptions` / `autoPlay`)** | `fade` with a small `stagger` on the KPI grid, so a tray change *reads* as a recomputation. **Never on the map container**, and `prefers-reduced-motion` honoured. **No `autoPlay`** — an unattended rotation is a wall-display device belonging to a different product |
| **Writes (`updateRecord`, `EditPanel`, attachments)** | **Refused outright.** No write path, no per-feature edit, no case-management surface. The app runs identically on Strata Serve and on ArcGIS because it never writes to either. The tray is local and propose-only |
| **i18n / bilingual** | **Deliberately not used: English-only product decision.** One language, LTR throughout; no `lang-switch`, no `I18nProvider` locale, no RTL mirroring, no bilingual field aliases, and no bilingual popup, legend, KPI, chip, export-header or PDF strings. The rule is a federal English-language rule, the filing is in English, the authority's own system is in English, and the reader is an analyst working against those criteria — §1.10 records the finding and does not act on it |

### 2.7 `connections` — 21 wires, every one on a shipped emitter

`buttonClick`, `timer`, `mapClick` and `sketchComplete` emitters are Phase-2 pending, so **nothing
load-bearing depends on one**, and the three new widgets emit only shipped trigger types — `mark-band`
emits nothing at all, because it is a read-out.

| from | trigger | to | action | options | user-visible behavior |
|---|---|---|---|---|---|
| `disc` | `filterChange` | `map` | `filter` | `{ "layerId": "hpsa" }` | Choosing a discipline / status / score band repaints the map in place — a real `definitionExpression`, re-queried, not a fade |
| `disc` | `filterChange` | `register` | `filter` | — | The register table narrows with the map, so the two never disagree |
| `disc` | `filterChange` | — | `setUrlParam` | `{ "param": "scope" }` | The scope lands in the URL, so a colleague opens the same book |
| `marks` | `filterChange` | `map` | `filter` | `{ "layerId": "hpsa" }` | **The mark facet:** "within one point below a mark" isolates, on the map, exactly the designations where one band-move is worth chasing |
| `marks` | `filterChange` | `register` | `filter` | — | …and the register table narrows to the same set, so the export is the shortlist |
| `marks` | `filterChange` | — | `setUrlParam` | `{ "param": "marks" }` | The mark facet is in the URL, so "the ones a point below 18" is a link you can send |
| `marks` | `filterChange` | `markband` | `filter` | — | The mark band redraws its ticks against the narrowed set, so the axis matches what is on screen |
| `scope` | `recordsChange` | `map` | `filter` | `{ "layerId": "hpsa" }` | Running the withdrawal-risk query narrows the map to what matched |
| `scope` | `recordsChange` | `kpi-records` | `showStatistics` | — | "N matched" updates before anything is added to the tray |
| `engine` | `recordsChange` | `map` | `filter` | `{ "layerId": "hpsa" }` | Any record the arithmetic flags as non-reconciling repaints `danger` on the map immediately |
| `map` | `featureSelect` | `tray` | `viewInTable` | — | **The spatial scope that ships:** clicking a designation on the map puts that record in the tray, and it stays there |
| `map` | `featureSelect` | `detail` | `viewInTable` | — | …and its status and calendar fill the bottom strip |
| `map` | `extentChange` | `kpi-pfw` | `showStatistics` | — | Pan or zoom and the on-screen "proposed for withdrawal" count recomputes for what is in view |
| `leg` | `categorySelect` | `map` | `filter` | — | Clicking **Proposed For Withdrawal — live until the next annual notice** in the legend isolates the jeopardy set on the map. Clicking **Departed the register** isolates the records that left it |
| `leg` | `categorySelect` | `register` | `filter` | — | …and in the register table, in the same frame |
| `tray` | `recordsChange` | `gauge-computed` | `showStatistics` | — | The "share of the score recovered" gauge follows the tray's discipline mix — it visibly drops as mental-health records are added |
| `tray` | `recordsChange` | `kpi-people` | `showStatistics` | — | The designated-population total recomputes, with its not-additive caveat attached |
| `tray` | `recordsChange` | — | `setUrlParam` | `{ "param": "tray" }` | **The register is reproducible from its URL** — the export and the link say the same thing |
| `register` | `rowSelect` | `map` | `zoomTo` | `{ "layerId": "hpsa" }` | A row click flies the map to that designation; clicking the row again releases it and the map lets go |
| `register` | `rowSelect` | `map` | `flash` | `{ "layerId": "hpsa" }` | …and flashes it, so a record buried under three disciplines is findable |
| `register` | `rowSelect` | `dossier` | `showHide` | `{ "hidden": false }` | …and opens the record dossier with every published field, including the ones marked "not published" |

**Zero-connection links (`dataSource.fromWidget`).** `engine` ← `scope`; `tray` ← `engine`; and `register`,
`markband`, `kpi-jeopardy`, `kpi-nearmark`, `kpi-ratio`, `kpi-pov`, `kpi-rem`, `gauge-recov`,
`kpi-records`, `kpi-pfw`, `kpi-departed`, `kpi-people` and `gauge-computed` ← `tray`. **Thirteen widgets
are alive with no wiring at all**, which is why the 21 wires above are all doing real work rather than
plumbing.

**And one wire that is deliberately absent.** Nothing filters the map or the register **by score band** on
its own. The `disc` facet exposes `HPSA_SCORE` as a field a user may query, but no connection turns a score
into a paint, an order or a headline — because the scales are not commensurable (dental 0–26, the others
0–25, the underserved index inverted) and because ordering by score is the ranked-slate device §1.1 bars.
Score reaches the screen as **a number with its scale printed beside it** and as **a position against fixed
marks**, and by no other route.

---

## 3. Data sources

> **2026-10-13 re-read (data refresh).** The publisher's register moved: HRSA SDMS, warehouse record
> **2026/10/13**, `PRIMARY_STATE_NM='California'` — primary care `/10` **237** (113 designated · 124 proposed for
> withdrawal), dental `/2` **145** (100 · 45), mental health `/6` **156** (57 · 99) = **538 California area
> designations, 268 proposed for withdrawal, 49.8 %** (the 2026-08-24 reading below: 215 · 138 · 141 = 494,
> 267, 54.0 %). All 538 reconcile, zero failures. MUA/P national `returnCountOnly` **4,201** (was 4,191).
> Designated population per discipline (not additive): 8,485,899 · 3,868,830 · 12,095,268. Read twice — the
> live suite and an independent probe through the app's own pager agree. The figures dated 2026-08-24
> elsewhere in this recipe are kept as the build's record; the app reads the register live, so it shows the
> current figures, and its suites now pin the 2026-10-13 reading.

**Everything EPSG:4326, keyless, browser-direct, read-only.** The lanes below are what §4 verified on
**2026-08-24**; where §4 disagreed with the assumption in §0.2, §4 won and the lane was rebound.

**The binding decision this section exists to record.** The primary designation lane is bound to
**`gisportal.hrsa.gov` — the designation authority's own ArcGIS Server — and not to the Federal AGOL
copy of the same register.** Three reasons, each measured in §4:

1. **The copy renders a lapsing designation as live.** The copy carries 180 California primary-care rows,
   **every one `Designated`**. The publisher's own server carries 215, of which **123 are `Proposed For
   Withdrawal`**. §1.8 named that as the one defect this product cannot survive, and the copy commits it.
2. **The copy is 23 months stale and the staleness is total.** Every one of the copy's 408 distinct
   California designations was last updated **before** the September-2025 national update; the publisher's
   own rows carry a warehouse record date of **2026-08-24**.
3. **The copy's component layers are not a register.** Its 1,131 dental rows are **93 designations** sliced
   into component geographies (up to 36 rows for one designation) and its 2,363 mental-health rows are
   **135** (up to **110** rows for one). Counting rows there counts geometry, not designations. The
   publisher's perimeter layers carry **exactly one row per designation**.

**And the copy still ships — but its job changed on 2026-08-25, and it is now load-bearing.** §4 cmd 16
found that the publisher's status field carries **two** values and no coded-value domain: nationally, over
3,850 primary-care perimeter rows, `HPSA_STATUS_DESC='Withdrawn'` returns **zero**. A withdrawn
designation is *deleted from the published set*, not flagged in it, so **the third designation state §1.2
requires is invisible in any single read of the register.** The only way to see one is to diff the live
register against a **dated earlier publication of the same register** — which is exactly what lane 6 is.
§4 cmd 17 measures it: **4 California primary-care designations** present in the 2024 copy are absent from
the live national register, one of them scoring **18**. So lane 6 is bound in **every** build, off on the
map by default, as the **comparison publication the `designation-engine` diffs against** (`departedFrom`,
§2.5). Without it the app renders two states and says the third is not observable; with it, the app can
name a designation that has left the register, with both publication dates on its face.

**One naming crosswalk, stated once so nothing downstream guesses.** The two publications name the same
fields differently, and **this app's field names are the publisher's**:

| Meaning | **Bound (publisher, lanes 1–5)** | Comparison copy (lane 6) |
|---|---|---|
| designation id | `HPSA_SOURCE_ID` | `HpsSrcID` |
| name | `HPSA_NM` | `HpsNM` |
| score | `HPSA_SCORE` | `HpsScore` |
| % below 100 % FPL | `HPSA_POVERTY` | `HpsPvt` |
| formal ratio | `HPSA_FORMAL_RATIO` | `HpsFormlRt` |
| status | `HPSA_STATUS_DESC` | `HpsStatDes` |
| discipline | **`DISCIPLINE_CLASS_DESC`** *(not `HPSA_DISCIPLINE_CLASS_DESC` — that name does not exist)* | *(one layer per discipline)* |
| state filter | `PRIMARY_STATE_NM='California'` | `PriStNM='California'` (perimeter) / `StAbbr='CA'` (components) |
| OID | `OBJECTID` — **except `/6`, which is lower-case `objectid`** | `FID`, beside a non-OID Integer column named `objectid_1` |

**The derived columns are the app's own and are written at ingest** (§5 D), on the publisher's rows only:
`ratio_points`, `ratio_points_weighted`, `poverty_points`, `poverty_points_weighted`, `computed_floor`,
`remainder`, `remainder_max`, `remainder_contains`, `recoverable_share_pct`, `score_scale_max`,
`medicare_incentive`, `reconciles`, `status_class`, `status_label`, `status_read_on`,
`status_publication`, `is_proposed_for_withdrawal`, `is_departed`, `nearest_mark`,
`points_to_next_mark`, `one_band_move_crosses_mark`, `within_one_point_of_mark`,
`poverty_next_band_pct`, `poverty_next_band_gain`, `ratio_next_band_ratio`, `ratio_next_band_gain`.

| # | Layer id | Role | Authority | URL | Fields used | Vintage | **The trap** |
|---|---|---|---|---|---|---|---|
| 1 | `hpsa-pc` | **The spine** — primary-care area designations | HRSA, Bureau of Health Workforce, Division of Policy and Shortage Designation | `https://gisportal.hrsa.gov/server/rest/services/Shortage/HealthProfessionalShortageAreas_FS/MapServer/10` | `HPSA_SOURCE_ID` `HPSA_NM` `HPSA_SCORE` `HPSA_POVERTY` `HPSA_FORMAL_RATIO` `HPSA_FTE` `HPSA_DESIGNATION_POP` `HPSA_TYP_DESC` `HPSA_STATUS_DESC` `HPSA_DESIGNATION_DT_TXT` `HPSA_DESIG_LAST_UPD_DT_TXT` `HPSA_POP_PROVIDER_RATIO_GOAL` `PROVIDER_TYP_CD_DESC` `RURAL_STATUS_DESC` `DISCIPLINE_CLASS_DESC` `BREAK_DESIGNATION_IND` `HPSA_ESTIMATED_UNDERSERVED_POP` `HPSA_SHORTAGE` `DW_RECORD_CREATE_DT_TXT` | warehouse record **2026-08-24**; last-update dates run 2020 → 2026, **188 of 215 in 2025 or 2026** | **T1** `objectIdFieldName` is `null`; the real OID is **`OBJECTID`**. **T5** an invalid `outFields` returns `features: []` with **no error at all** — and `HPSA_DISCIPLINE_CLASS_DESC` is one such name; the real one is **`DISCIPLINE_CLASS_DESC`**. **T7** the state column is `PRIMARY_STATE_NM`, not `StAbbr`. **T21** the status field carries only `Designated` and `Proposed For Withdrawal`, has **no coded-value domain**, and returns **0** for `Withdrawn` nationally — the third state is not in this lane and must be computed against lane 6 |
| 2 | `hpsa-dh` | Dental area designations | ibid. | `.../MapServer/2` | as above | ibid.; **96 of 138** last updated 2025 or 2026 | **T1** OID `OBJECTID`. **T3** the score runs **0–26**, not 0–25 — a ramp keyed to 25 is a bug |
| 3 | `hpsa-mh` | Mental-health area designations | ibid. | `.../MapServer/6` | as above | ibid.; **140 of 141** last updated 2025 or 2026 | **T2** the OID is **lower-case `objectid`** on this layer and upper-case on its two siblings, in one service. **T8** the ratio band depends on the provider set; `PROVIDER_TYP_CD_DESC` is `Psychiatrist` on all 141 California rows, so the *Psychiatrists Only* column of the matrix applies |
| 4 | `hpsa-fac` | **Facility (auto-HPSA) designations** — the fourth designation type | ibid. | `.../MapServer/9` (primary care), `/1` (dental), `/5` (mental health) | `HPSA_SOURCE_ID` `HPSA_NM` `HPSA_TYP_DESC` `HPSA_SCORE` `HPSA_STATUS_DESC` `PRIMARY_STATE_NM` | current — these are the layers that move; California types include FQHC, FQHC Look-A-Like, Rural Health Clinic, tribal/urban Indian, correctional | **T9** these are **designation records with a type code, never facility profiles** — no beds, no capability, no utilisation is bound, by design (§2.1 C). **T10** the state mirror of the same layer has drifted: it reports **456** where the publisher reports **477** |
| 5 | `muap` | Medically Underserved Areas / Populations — the **second designation family** | HRSA | `https://gisportal.hrsa.gov/server/rest/services/Shortage/MedicallyUnderservedAreas_FS/MapServer/0` | `SOURCE_ID` `SERVICE_AREA_NAME` `DESIGNATION_TYPE_DESCRIPTION` `STATUS_DESCRIPTION` `DESIGNATION_DT` `UPDATE_DT` `STATE_FIPS_CODE` | **frozen** — newest California designation **2018-04-13**, **zero** rows updated since 2020, **149 of 214 predate 2000** | **T11 the register is frozen**, so it renders with its designation date beside it and is never presented as a statement about today's supply. **T12** the layer publishes **no index score**, so this family enters the register **with no decomposition**, and says so. **T13** there is no state name column — `STATE_FIPS_CODE='06'` is the only California filter, and `SERVICE_AREA_TYPE_DESCRIPTION` is `"Unknown"` on every California row |
| 6 | `hpsa-agol` | **The comparison publication — bound in every build, off on the map. The engine's `departedFrom` source, and the only mechanism by which this app can render the third designation state (T21, T22)** | Esri Federal User Community republication of HRSA | `https://services2.arcgis.com/FiaPA4ga0iQKduv3/arcgis/rest/services/Health_Professional_Shortage_Areas_in_Primary_Care_Designation_Boundaries/FeatureServer/0` | `HpsSrcID` `HpsNM` `HpsScore` `HpsPvt` `HpsFormlRt` `HpsFte` `HpsDgnPp` `HpsStatDes` `HpsTypDes` `HpsDgnLUDT` `PriStNM` | **2024-09-07 / 2024-10-08** — 23 months behind lane 1 | **T14 the service was renamed**: the previously-published path (`…/HPSA_PLYPC_SHP/…`) now answers **`Token Required`**, which reads as an authentication failure and is actually a rename. **T15** it is served in **wkid 102100** — request `outSR=4326`. **T16** its OID is **`FID`**, and it carries a separate Integer column named `objectid_1` that is *not* the OID. **T17 every California row is `Designated`** — bind it only as a labelled comparison |
| 7 | `counties` | Frame | California Department of Finance, via the state geoportal | `https://services.gis.ca.gov/arcgis/rest/services/Boundaries/CA_Counties/MapServer/0` | `County` `FIPS` `Population` | 58 rows | **T18** served in wkid 102100 — request `outSR=4326`. The host answers a preflight for a simple GET but is not a `*` origin; keep county queries on plain GETs |
| — | *(not bound)* | Social vulnerability | CDC/ATSDR | probed, §4 cmd 12 | — | — | **Deliberately not bound.** Vulnerability is a different product's subject; this app renders a published administrative determination and the arithmetic behind it, and it computes no residual and no modelled expectation of any kind |

**The rule the app is decomposed against** — read from the publisher's own manual, not from a summary:
**HRSA, *Shortage Designation Management System (SDMS): Manual for Policies and Procedures*, August 2026**,
`https://programportal.hrsa.gov/docs/pco/Manual-for-Policies-and-Procedures.pdf` (3,944,555 bytes, 98
pages, fetched and text-extracted 2026-08-24; the footer of every page reads *"Shortage Designation
Management System (SDMS): MPP  August 2026"*). Every band table quoted in §4 cmd 5 is verbatim from it.

**Licence and attribution — authored from the agency, because it cannot be read from the wire.**
`copyrightText` is **empty on every service root and every layer this app binds** (§4 cmd 11). The
attribution block ships as authored text:

> US Health Resources and Services Administration (HRSA), Bureau of Health Workforce, Division of Policy
> and Shortage Designation · California Department of Finance · OpenStreetMap contributors · ESA WorldCover 2021 · VersaTiles —
> each with "no warranty; screening use only."

**Sovereignty — the whole app runs behind a customer perimeter.** Every lane is keyless, CORS-open and
pageable, and the publisher names its own bulk path for a perimeter-internal copy: the layer description on
lane 5 points at `https://datawarehouse.hrsa.gov/data/datadownload.aspx`, and the primary-care detail file
is directly reachable at `https://data.hrsa.gov/DataDownload/DD_Files/BCD_HPSA_FCT_DET_PC.xlsx`
(19,690,390 bytes, HTTP 200, §4 cmd 13). **No routing engine, no geocoder, no keyed provider and no
external call of any kind is required by this design.**

---

## 4. Verify each URL first (terminal) — literal output, complete in this file

*Every block below is real terminal output, in this repository, and is independently copy-pastable.
**cmds 1–14 ran 2026-08-24; cmds 15–17 ran 2026-08-25** to discharge the obligations the §1 rewrite left
behind, and cmd 16 re-verified the headline on the later date. Traps are numbered **T1 … T23** and are
cited by number from §2, §3, §5 and §6. Nothing here is quoted from anywhere else.*

### cmd 1 — the assumed endpoint is gone, and the failure mode lies about why (**T14**)

```
$ curl -s "https://services2.arcgis.com/FiaPA4ga0iQKduv3/arcgis/rest/services/HPSA_PLYPC_SHP/FeatureServer/0/query?where=1%3D1&returnCountOnly=true&f=json"
{"error":{"code":499,"message":"Token Required","messageCode":"GWM_0003","details":["Token Required"]}}

$ curl -s ".../HPSA_PLYPC_SHP/FeatureServer/0?f=json"
{"error":{"code":499,"message":"Token Required","messageCode":"GWM_0003","details":["Token Required"]}}

$ curl -s ".../HPSA_PLYPC_SHP/FeatureServer?f=json"
{"error":{"code":499,"message":"Token Required","messageCode":"GWM_0003","details":["Token Required"]}}
```

The host itself is fine, so this is **not** an authentication change:

```
$ curl -s "https://services2.arcgis.com/FiaPA4ga0iQKduv3/arcgis/rest/services?f=json" | python -c "…"
total services: 224
Health_Professional_Shortage_Areas_in_Dental_Health_Component_Boundaries
Health_Professional_Shortage_Areas_in_Mental_Health_Component_Boundaries
Health_Professional_Shortage_Areas_in_Primary_Care_Designation_Boundaries
```

**T14 — a renamed ArcGIS Online service answers `Token Required`, not `404`.** The *layer* inside the
renamed service is still called `HPSA_PLYPC_SHP`; only the service was renamed. An app that reads `499` as
"we lost our credentials" will chase an authentication bug that does not exist. **Always crawl the service
root before concluding a layer is secured.**

### cmd 2 — the renamed copy: identity, OID and the full field list (**T15**, **T16**)

```
$ curl -s ".../Health_Professional_Shortage_Areas_in_Primary_Care_Designation_Boundaries/FeatureServer/0?f=json"
name: HPSA_PLYPC_SHP
objectIdFieldName: None
typedOID: ['FID']
col named OBJECTID: []
geometryType: esriGeometryPolygon   maxRecordCount: 2000
sr: {'wkid': 102100, 'latestWkid': 3857}
fieldCount: 43
capabilities: Query

  FID          | OID     | Feature ID
  objectid_1   | Integer | Object ID            <<< T16: named like an OID, typed Integer, NOT the OID
  HpsSrcID     | String  | HPSA Source Identification Number
  HpsNM        | String  | HPSA Name
  HpsStatCD    | String  | HPSA Status Code
  HpsStatDes   | String  | HPSA Status Description
  HpsTypCD     | String  | HPSA Type Code
  HpsTypDes    | String  | HPSA Type Description
  HpsScore     | Integer | HPSA Score
  MctaScore    | String  | MctaScore
  HpsShtg      | Double  | HPSA Shortage
  HpsFormlRt   | String  | HPSA Formal Ratio
  HpsFte       | Double  | HPSA Total Full-Time Equivalent Clinicians
  HpsPvt       | Double  | HPSA Percent of Population Below Poverty Level
  HpsDgnDT     | Date    | HPSA Designation Date
  HpsDgnPp     | Double  | HPSA Designation Population
  HpsDgnLUDT   | Date    | HPSA Designation Last Update Date
  HpsEsSvPp    | Integer | HPSA Estimated Served Population
  HpsEsUsvPp   | Integer | HPSA Estimated Underserved Population
  HpsPpPdRtG   | String  | HPSA Provider Ratio Goal
  PriStNM      | String  | Primary State Name
  … (43 fields total; HpsWdrDT, HpsWdrDtT, BrkDgnIND, RurStatDes, PrvdTypDes, Shape__Area, Shape__Length)
```

**T15** — `sr: 102100`. Request `outSR=4326`; never measure `Shape__Length` here.
**T16** — the OID is **`FID`**. `objectid_1` is an Integer column with the alias *"Object ID"* and is **not**
`esriFieldTypeOID`. Selecting on it highlights the wrong feature, silently.

**And the two fields the whole product depends on exist and are typed correctly:** `HpsPvt` is a Double
and `HpsFormlRt` is a String.

### cmd 3 — the copy's California counts, and the field-population check (**T17**, **T7**)

```
$ for W in …; do curl -s ".../FeatureServer/0/query?where=$W&returnCountOnly=true&f=json"; done
1=1                                                              {"count":3087}
PriStNM='California'                                             {"count":180}
PriStNM='California' AND HpsStatDes='Designated'                 {"count":180}
PriStNM='California' AND HpsStatDes<>'Designated'                {"count":0}     <<< T17
PriStNM='California' AND HpsPvt IS NOT NULL                      {"count":180}
PriStNM='California' AND HpsFormlRt IS NOT NULL AND HpsFormlRt<>''  {"count":150}
PriStNM='California' AND HpsFte IS NOT NULL                      {"count":180}
PriStNM='California' AND HpsScore IS NOT NULL                    {"count":180}
```

**T17 — the copy shows nothing in jeopardy.** Zero California rows carry any status other than
`Designated`. Compare cmd 4.
**T7 — the state column.** This layer has **no `StAbbr`**; `PriStNM='California'` is the working filter and
anything else returns *"Invalid field"*.
**And 30 of 180 rows carry a blank `HpsFormlRt`** — every one of them with `HpsFte = 0`. That is not a data
gap; it is the rule's *no-provider* branch, and cmd 6 scores them with it.

### cmd 4 — the publisher's own server, and the finding that reshaped the design (**T1**, **T2**)

```
$ curl -s "https://gisportal.hrsa.gov/server/rest/services/Shortage/HealthProfessionalShortageAreas_FS/MapServer/10?f=json"
Primary Care HPSA - perimeter polygons | objectIdFieldName: None | typedOID: ['OBJECTID'] | maxRec: 1000
  sr=4326   capabilities=Map,Query,Data   69 fields
$ … /2?f=json   Dental Health HPSA - perimeter polygons | objectIdFieldName: None | typedOID: ['OBJECTID']  | sr=4326
$ … /6?f=json   Mental Health HPSA - perimeter polygons| objectIdFieldName: None | typedOID: ['objectid']  | sr=4326   <<< T2
$ … /9?f=json   Primary Care HPSA - points            | objectIdFieldName: None | typedOID: ['OBJECTID']  | sr=4326
```

```
### /10  Primary Care HPSA - perimeter polygons
   PRIMARY_STATE_NM='California'                                     -> 215
   PRIMARY_STATE_NM='California' AND HPSA_STATUS_DESC='Designated'   -> 92
   PRIMARY_STATE_NM='California' AND HPSA_STATUS_DESC='Proposed For Withdrawal' -> 123
### /2   Dental Health HPSA - perimeter polygons
   1=1                                                               -> 3101
   PRIMARY_STATE_NM='California'                                     -> 138
   PRIMARY_STATE_NM='California' AND HPSA_STATUS_DESC='Designated'   -> 93
   PRIMARY_STATE_NM='California' AND HPSA_STATUS_DESC='Proposed For Withdrawal' -> 45
### /6   Mental Health HPSA - perimeter polygons
   PRIMARY_STATE_NM='California'                                     -> 141
   PRIMARY_STATE_NM='California' AND HPSA_STATUS_DESC='Designated'   -> 42
   PRIMARY_STATE_NM='California' AND HPSA_STATUS_DESC='Proposed For Withdrawal' -> 99
distinct HPSA_STATUS_DESC (CA, /10) -> ['Designated', 'Proposed For Withdrawal']
```

> ### **The headline number of this recipe**
>
> | Discipline | California area designations | Designated | **Proposed For Withdrawal** | in jeopardy |
> |---|---|---|---|---|
> | Primary care | 215 | 92 | **123** | **57.2 %** |
> | Dental | 138 | 93 | **45** | **32.6 %** |
> | Mental health | 141 | 42 | **99** | **70.2 %** |
> | **Total** | **494** | **227** | **267** | **54.0 %** |
>
> **267 of California's 494 shortage-area designations are Proposed For Withdrawal, and the publication
> most apps bind shows none of them.** That is the product's moment, measured, on a reproducible query.

**T1 — never assume the OID.** `objectIdFieldName` is `null` on **every** layer probed for this recipe,
across two hosts. Derive it from `esriFieldTypeOID`, per layer, always.
**T2 — and it varies inside one service.** `/10` and `/2` report `OBJECTID`; **`/6` reports lower-case
`objectid`.** A guard that string-matches `"OBJECTID"` fails on one of three sibling layers.

### cmd 5 — the rule, read verbatim from the publisher's own manual

Fetched `https://programportal.hrsa.gov/docs/pco/Manual-for-Policies-and-Procedures.pdf` (3,944,555 bytes,
98 pages) and text-extracted. Page footers read *"Shortage Designation Management System (SDMS): MPP
August 2026"*.

```
Population-to-Provider Ratio for Primary Care
  Ratio > 10,000:1  or no PCP and a population over 2,500                 5 points
  10,000:1 > Ratio >= 5,000:1  or no PCP and a population >=2,000 <2,500  4 points
   5,000:1 > Ratio >= 4,000:1  or no PCP and a population >=1,500 <2,000  3 points
   4,000:1 > Ratio >= 3,500:1  or no PCP and a population >=1,000 <1,500  2 points
   3,500:1 > Ratio >= 3,000:1  or no PCP and a population >=500  <1,000   1 point
   Ratio < 3,000:1                                                        0 points

Score for % Population with Income at or Below 100% FPL      (identical in all three disciplines)
  P >= 50%            5 points
  50% > P >= 40%      4 points
  40% > P >= 30%      3 points
  30% > P >= 20%      2 points
  20% > P >= 15%      1 point
  P < 15%             0 points

Dental Health Population-to-Provider Ratio
  Ratio >= 10,000:1              or no dentists and population >= 3,000            5 points
  Ratio < 10,000:1 but >= 8,000:1 or no dentists and population >=2,500 <3,000     4 points
  Ratio <  8,000:1 but >= 6,000:1 or no dentists and population >=2,000 <2,500     3 points
  Ratio <  6,000:1 but >= 5,000:1 or no dentists and population >=1,500 <2,000     2 points
  Ratio <  5,000:1 but >= 4,000:1 or no dentists and population >=1,000 <1,500     1 point
  Ratio <  4,000:1                                                                 0 points

Mental Health — Psychiatrists Only          Mental Health — No Psychiatrists Available
  <20,000:1                       0           <1,500:0                       0
  >=20,000:1 and <25,000:1        1           >=1,500:0 and <3,000:0         1
  >=25,000:1 and <30,000:1        2           >=3,000:0 and <4,500:0         2
  >=30,000:1 and <35,000:1        3           >=4,500:0 and <6,000:0         3
  >=35,000:1 and <40,000:1        4           >=6,000:0 and <7,500:0         4
  >=40,000:1 and <45,000:1        5           >=7,500:0 and <9,000:0         5
  >=45,000:1 and <50,000:1        6           >=9,000:0 and <12,000:0        6
  >=50,000:1                      7           >=12,000:0 and <15,000:0       7

Infant Health Index (primary care)                Primary Care Travel Time / Distance to NSC
  IMR >= 20 or LBW >= 13            5 points       Time >= 60 min or Distance >= 50 mi   5 points
  20 > IMR >= 18 or 13 > LBW >= 11  4 points       60 > Time >= 50 or 50 > Dist >= 40    4 points
  18 > IMR >= 15 or 11 > LBW >= 10  3 points       50 > Time >= 40 or 40 > Dist >= 30    3 points
  15 > IMR >= 12 or 10 > LBW >=  9  2 points       40 > Time >= 30 or 30 > Dist >= 20    2 points
  12 > IMR >= 10 or  9 > LBW >=  7  1 point
  IMR < 10 or LBW < 7               0 points

Index of Medical Underservice (MUA/P)
  "IMU scale is between 0 and 100 … 0 represents completely underserved … 100 represents least
   underserved or best served … To qualify as an MUA designation the service area must have an
   IMU of 62.0 or less."
```

**Independently corroborated** against an unrelated state primary-care office fact sheet six years older —
North Dakota PCO, *HPSA Scoring & Data Sources*, September 2020,
`https://ruralhealth.und.edu/assets/3829-16150/2020-hpsa-scoring-and-data-sources.pdf` (581,292 bytes,
2 pages, fetched and text-extracted). It reproduces the identical maxima from the May 2020 edition of the
same manual, and states the disqualifying fact plainly:

```
"The state or organization must provide data for special populations, age-sex adjusted population,
 water fluoridation status, alcohol misuse prevalence, and substance misuse prevalence."
"Substance abuse prevalence (this is a supplemental point, it is not automatically calculated into
 the score): 1 point"
"*Auto-HPSAs are safety net facilities that are automatically designated even if they do not meet the
 minimum benchmark for the population-to-provider ratio, hence the ability for those designations to
 have 0 points for the provider-to-population ratio."
```

**T19 — three criteria live only inside the applicant's own filing** (fluoridation, alcohol prevalence,
substance prevalence) **and no national dataset can ever recover them, for anybody.** They sit inside the
labelled remainder permanently. This is why the remainder is a product feature and not a gap.

### cmd 6 — THE RECONCILIATION. The headline acceptance number

Paged every California row from the publisher's own three perimeter layers, applied the cmd-5 band tables,
and compared the computed floor against the published `HPSA_SCORE`.

```
  /10 offset=0 asked=1000 -> returned=215 exceededTransferLimit=None      /10 TOTAL: 215
  /2  offset=0 asked=1000 -> returned=138 exceededTransferLimit=None      /2  TOTAL: 138
  /6  offset=0 asked=1000 -> returned=141 exceededTransferLimit=None      /6  TOTAL: 141
```

```
################ PRIMARY CARE  /10   CA rows = 215
  distinct HPSA_SOURCE_ID : 215                      <<< one row per designation
  HPSA_STATUS_DESC        : {'Proposed For Withdrawal': 123, 'Designated': 92}
  HPSA_TYP_DESC           : {'HPSA Population': 94, 'Geographic HPSA': 76, 'High Needs Geographic HPSA': 45}
  PROVIDER_TYP_CD_DESC    : {'Not Applicable': 215}
  HPSA_POP_PROVIDER_RATIO_GOAL: {'3000:1': 139, '3500:1': 76}
  HPSA_POVERTY populated  : 215 of 215
  HPSA_FORMAL_RATIO blank : 33          HPSA_FTE == 0 : 33      <<< the same 33 rows
  HPSA_WITHDRAWAL_DT_TXT populated: 0
  last-update year        : {'2020': 16, '2021': 5, '2022': 3, '2023': 2, '2024': 1, '2025': 153, '2026': 35}
  DW_RECORD_CREATE_DT_TXT : {'2026/08/24': 215}
  ratio branch used       : {'HPSA_FORMAL_RATIO': 182, 'no-PCP population branch': 33}
  RECONCILES 0..10        : 215 of 215  (100.0%)   not-decomposable=0  FAIL=0
  computed floor / published score:  mean floor=8.60  mean score=13.40  mean share=64.2%
  remainder distribution  : {0: 4, 1: 5, 2: 10, 3: 15, 4: 21, 5: 84, 6: 74, 7: 2}

################ DENTAL  /2   CA rows = 138
  distinct HPSA_SOURCE_ID : 138
  HPSA_STATUS_DESC        : {'Proposed For Withdrawal': 45, 'Designated': 93}
  HPSA_TYP_DESC           : {'HPSA Population': 120, 'High Needs Geographic HPSA': 15, 'Geographic HPSA': 3}
  HPSA_POP_PROVIDER_RATIO_GOAL: {'4000:1': 135, '5000:1': 3}
  HPSA_POVERTY populated  : 138 of 138
  HPSA_FORMAL_RATIO blank : 44          HPSA_FTE == 0 : 44
  HPSA_WITHDRAWAL_DT_TXT populated: 0
  last-update year        : {'2020': 13, '2021': 6, '2022': 9, '2023': 9, '2024': 5, '2025': 64, '2026': 32}
  DW_RECORD_CREATE_DT_TXT : {'2026/08/24': 138}
  ratio branch used       : {'HPSA_FORMAL_RATIO': 94, 'no-dentist population branch': 44}
  RECONCILES 0..6         : 138 of 138  (100.0%)   not-decomposable=0  FAIL=0
  computed floor / published score:  mean floor=10.10  mean score=15.25  mean share=66.3%
  remainder distribution  : {0: 2, 1: 9, 2: 3, 3: 6, 4: 3, 5: 25, 6: 90}

################ MENTAL HEALTH  /6   CA rows = 141
  distinct HPSA_SOURCE_ID : 141
  HPSA_STATUS_DESC        : {'Proposed For Withdrawal': 99, 'Designated': 42}
  HPSA_TYP_DESC           : {'High Needs Geographic HPSA': 64, 'HPSA Population': 56, 'Geographic HPSA': 21}
  PROVIDER_TYP_CD_DESC    : {'Psychiatrist': 141}                     <<< T8: which matrix column applies
  HPSA_POP_PROVIDER_RATIO_GOAL: {'20000:1': 120, '30000:1': 21}
  HPSA_POVERTY populated  : 141 of 141
  HPSA_FORMAL_RATIO blank : 53          HPSA_FTE == 0 : 53
  HPSA_WITHDRAWAL_DT_TXT populated: 0
  last-update year        : {'2024': 1, '2025': 130, '2026': 10}
  DW_RECORD_CREATE_DT_TXT : {'2026/08/24': 141}
  ratio branch used       : {'Psychiatrists-Only band': 88, 'No-Psychiatrist band': 53}
  RECONCILES 0..13        : 141 of 141  (100.0%)   not-decomposable=0  FAIL=0
  computed floor / published score:  mean floor=6.96  mean score=15.37  mean share=45.3%
  remainder distribution  : {2: 2, 3: 5, 4: 7, 5: 4, 6: 10, 7: 5, 8: 18, 9: 48, 10: 19, 11: 18, 12: 5}
```

> ### **The acceptance number**
>
> **494 of 494 California designations reconcile. Zero failures. Zero non-decomposable rows.** Every
> remainder falls inside its theoretical band — primary care 0–7 against a ceiling of 10, dental 0–6
> against 6, mental health 2–12 against 13 — which is the strongest available evidence that the
> reconstruction is the publisher's own arithmetic and not a coincidence.
>
> **And the asymmetry §1.5 predicted is confirmed with real numbers:** the app recovers **66.3 %** of a
> dental score, **64.2 %** of a primary-care score, and **45.3 %** of a mental-health score. It is more
> useful about teeth than about psychiatry, and §2.3 makes it say so.

**T20 — populations are not additive across disciplines.** The proposed-for-withdrawal populations are
4,616,311 (primary care), 1,043,455 (dental) and 8,212,066 (mental health). **They may not be summed** — the
same person sits inside a primary-care, a dental and a mental-health designation at once. Every population
figure in the app and in the export is per discipline and says so.

### cmd 7 — the copy's component layers are geometry, not designations (**T4**)

```
$ python page.py Health_Professional_Shortage_Areas_in_Dental_Health_Component_Boundaries … StAbbr='CA'
  page offset=0 asked=2000 -> returned=1131  exceededTransferLimit=None      TOTAL PAGED: 1131
    rows paged            : 1131
    DISTINCT HpsSrcID     : 93
    rows per designation  : max=36
    HpsStatDes distinct   : {'Designated': 1131}

$ python page.py Health_Professional_Shortage_Areas_in_Mental_Health_Component_Boundaries … StAbbr='CA'
  page offset=0 asked=1000 -> returned=1000  exceededTransferLimit=True
  page offset=1000 asked=1000 -> returned=1000  exceededTransferLimit=True
  page offset=2000 asked=1000 -> returned=363  exceededTransferLimit=None    TOTAL PAGED: 2363
    rows paged            : 2363
    DISTINCT HpsSrcID     : 135
    rows per designation  : max=110
    HpsStatDes distinct   : {'Designated': 2363}
```

**T4 — "1,131 dental designations" and "2,363 mental-health designations" are both wrong by an order of
magnitude.** They are **93** and **135** designations sliced into component geographies, one row per
census tract. `COUNT(DISTINCT HpsSrcID)` is the designation count; the row count is a geometry count. And
the two agree with the publisher's own perimeter layers **exactly** for dental: 93 `Designated` there,
93 distinct here.

### cmd 8 — the withdrawal date is published, and is empty on every row (**T6**)

```
### HPSA primary care DESIGNATION polygons (Federal AGOL)   where PriStNM='California'
   HpsDgnDT    min=1978-03-05   max=2024-09-07    rows with NULL=0
   HpsDgnLUDT  min=2020-05-07   max=2024-09-07    rows with NULL=0
   HpsWdrDT    min=none         max=none          rows with NULL=180     <<< T6
### HPSA dental COMPONENT polygons        where StAbbr='CA'
   HpsDgnDT    min=2005-10-19   max=2024-10-08    rows with NULL=0
   HpsWdrDT    min=none         max=none          rows with NULL=1131
### HPSA mental COMPONENT polygons        where StAbbr='CA'
   HpsDgnDT    min=1981-10-14   max=2024-10-08    rows with NULL=0
   HpsWdrDT    min=none         max=none          rows with NULL=2363
### HPSA primary care POINTS (state republication)   where StAbbr='CA'
   HpsDgnDT    min=2001-12-17   max=2026-08-20    rows with NULL=0
   HpsWdrDT    min=none         max=none          rows with NULL=456
```

And on the publisher's own server, from cmd 6: `HPSA_WITHDRAWAL_DT_TXT populated: 0` on all 494 rows.

**T6 — there is no expiry field, and the one that looks like it is a trap.** A withdrawal date is published
on every HPSA layer on both hosts and is **NULL on 100 % of California rows**, because a withdrawn
designation is *removed* from the published set rather than flagged in it. Asking "what share of rows are
current?" from that field returns 100 % **by construction** — a tautology, not a fact. **This is why §2.6
refuses the `date-filter` widget** and why the withdrawal-risk facet is built on `HPSA_STATUS_DESC` plus
last-update staleness instead. Designation **age** is real and reportable: California primary-care
designations run back to **1978-03-05**.

### cmd 9 — the vintage gap between two views of one register (**T10**)

```
### the copy — staleness against the September-2025 national update
primary care  — 180 distinct CA designations
   last-update BEFORE the Sept-2025 national update : 180 of 180 (100.0%)
   last-update year histogram: {2020: 16, 2021: 45, 2022: 74, 2023: 25, 2024: 20}
   years since last update: min=2.0  max=6.3  median=4.4
dental — 93 distinct CA designations
   last-update BEFORE the Sept-2025 national update : 93 of 93 (100.0%)
   years since last update: min=1.9  max=6.2  median=4.1
mental health — 135 distinct CA designations
   last-update BEFORE the Sept-2025 national update : 135 of 135 (100.0%)
   years since last update: min=1.9  max=5.3  median=5.0
```

```
### the publisher's own points, and the state's mirror of the same layer
publisher /9  PRIMARY_STATE_NM='California'  -> 477   (474 Designated, 3 Proposed For Withdrawal)
publisher /1  dental                         -> 459   (459 Designated, 0 Proposed For Withdrawal)
publisher /5  mental health                  -> 487   (482 Designated, 5 Proposed For Withdrawal)
state mirror  StAbbr='CA' (primary care)     -> 456   (454 Designated, 2 Proposed For Withdrawal)
distinct HPSA_TYP_DESC (CA, /9):
  ['Correctional Facility', 'Federally Qualified Health Center',
   'Federally Qualified Health Center Look A Like',
   'Indian Health Service, Tribal Health, and Urban Indian Health Organizations',
   'Other Facility', 'Rural Health Clinic']
```

**T10 — every one of the copy's 408 California designations predates the national update that put this
cohort in jeopardy**, median 4.1–5.0 years since last touch, while the publisher's own rows carry a
warehouse record date of **2026-08-24** and put 188 of 215 primary-care designations in 2025 or 2026.
**A mirror is a mirror, and it drifts**: the state republication of the facility points reports **456**
where the publisher reports **477** — 21 records apart on the same day.

### cmd 10 — silent truncation, on this app's own server (**T5**, and why `capNotice` exists)

```
$ … /MedicallyUnderservedAreas_FS/MapServer/0/query?where=1=1&returnIdsOnly=true&resultRecordCount=N
      ids asked 1000   -> returned 1000   exceededTransferLimit=None
      ids asked 5000   -> returned 1000   exceededTransferLimit=None
      ids asked 20000  -> returned 1000   exceededTransferLimit=None
   -- resultOffset loop --
      paged with resultOffset -> 4191 ids total          (returnCountOnly said 4191)
```

**Both channels cap at 1,000 and `exceededTransferLimit` is ABSENT from the response.** There is no signal
at all that the answer was cut. **The only safe loop on this host is `resultOffset` until a short page comes
back, asserted against `returnCountOnly`.**

And a second silent failure on the same host, found while writing this recipe:

```
$ … /MapServer/10/query?where=PRIMARY_STATE_NM='California'&outFields=HPSA_ID,HPSA_TYPE_DESC,…
  /10 offset=0 asked=1000 -> returned=0 exceededTransferLimit=None      /10 TOTAL PAGED: 0
```

**T5 — an invalid `outFields` on this MapServer returns an empty feature array with no `error` object.**
`HPSA_ID` and `HPSA_TYPE_DESC` do not exist; the real names are `HPSA_SOURCE_ID` and `HPSA_TYP_DESC`. A
mistyped field therefore looks exactly like *"California has no designations"*. **Read the field list from
one `outFields=*` response before paging anything.** The correct name set, read that way:

```
OBJECTID · HPSA_SOURCE_ID · HPSA_SCORE · HPSA_DESIGNATION_DT_TXT · HPSA_DESIGNATION_POP · HPSA_SHORTAGE
HPSA_FORMAL_RATIO · HPSA_FTE · HPSA_POVERTY · HPSA_DESIG_LAST_UPD_DT_TXT · HPSA_ESTIMATED_SERVED_POP
HPSA_ESTIMATED_UNDERSERVED_POP · HPSA_POP_PROVIDER_RATIO_GOAL · HPSA_TYP_CD · HPSA_TYP_DESC
HPSA_STATUS_CD · HPSA_STATUS_DESC · PRIMARY_STATE_NM · PRIMARY_STATE_FIPS_CD · DISCIPLINE_CLASS_DESC
HPSA_NM · BREAK_DESIGNATION_IND · HPSA_WITHDRAWAL_DT · HPSA_WITHDRAWAL_DT_TXT · PROVIDER_TYP_CD_DESC
SURROUNDING_HPSA_SCORE · RURAL_STATUS_DESC · DW_RECORD_CREATE_DT_TXT · …  (69 fields)
```

One row, verbatim, so the value shape is on the record:

```
{"OBJECTID": 324, "HPSA_SOURCE_ID": "1061164785", "HPSA_SCORE": 15,
 "HPSA_NM": "MSSA 222/Corning, Los Molinos, Tehama County",
 "HPSA_TYP_DESC": "High Needs Geographic HPSA", "HPSA_STATUS_CD": "P",
 "HPSA_STATUS_DESC": "Proposed For Withdrawal",
 "HPSA_FORMAL_RATIO": "5561:1", "HPSA_FTE": 3.2, "HPSA_POVERTY": 23.7,
 "HPSA_DESIGNATION_POP": 17795.0, "HPSA_POP_PROVIDER_RATIO_GOAL": "3000:1",
 "HPSA_DESIGNATION_DT_TXT": "1993/04/02", "HPSA_DESIG_LAST_UPD_DT_TXT": "2025/09/22",
 "HPSA_WITHDRAWAL_DT": null, "PROVIDER_TYP_CD_DESC": "Not Applicable",
 "DISCIPLINE_CLASS_DESC": "Primary Care", "DW_RECORD_CREATE_DT_TXT": "2026/08/24"}
```

*Decomposed by hand, this row is: ratio 5561:1 → band 4 → **but** `HPSA_POP_PROVIDER_RATIO_GOAL` is
3000:1, and 5,000:1 > 5,561:1 is false so the band is `10,000:1 > R ≥ 5,000:1` → 4 points, doubled = 8;
poverty 23.7 % → band `30 % > P ≥ 20 %` → 2 points; floor 10; **remainder 5 of a possible 10**, containing
the Infant Health Index and the travel-time criterion. Score 15 of 25, **53 % recoverable**. That is the
number on the bottom strip in §2.1's skeleton.*

### cmd 11 — extent, spatial reference, CORS and licence

```
### CA extent of HPSA primary-care perimeter polygons (publisher /10)
{"xmin": -124.44070699999997, "ymin": 32.56552400000004,
 "xmax": -114.13121099999995, "ymax": 42.00950300000005,
 "spatialReference": {"wkid": 4326, "latestWkid": 4326}}

### native spatial reference — every bound layer
/10 Primary Care HPSA - perimeter polygons   sr=4326
/2  Dental Health HPSA - perimeter polygons  sr=4326
/6  Mental Health HPSA - perimeter polygons  sr=4326
/9  Primary Care HPSA - points               sr=4326
MUA/P perimeter polygons                     sr=4326
query outSR=4326 -> spatialReference: {'wkid': 4326, 'latestWkid': 4326} | geometryType: esriGeometryPolygon

### CORS, probed WITH an Origin header (Origin: http://localhost:8060)
  gisportal.hrsa.gov    GET  HTTP/1.1 200 OK   Access-Control-Allow-Origin: http://localhost:8060
  gisportal.hrsa.gov    OPT  HTTP/1.1 200 OK   Access-Control-Allow-Origin: http://localhost:8060
  services2.arcgis.com  GET  HTTP/1.1 200 OK   Access-Control-Allow-Origin: *
  services2.arcgis.com  OPT  HTTP/1.1 200 OK   Access-Control-Allow-Origin: *
  services.gis.ca.gov   GET  HTTP/1.1 200 OK   Access-Control-Allow-Origin: http://localhost:8060
  services.gis.ca.gov   OPT  HTTP/1.1 200 OK   Access-Control-Allow-Origin: http://localhost:8060

### licence, read from the wire
MapServer root copyrightText: ''
/10 copyrightText: ''   /2 copyrightText: ''   /6 copyrightText: ''   /9 copyrightText: ''
MUA/P copyrightText: ''
CA_Counties copyrightText: ''
```

**Every bound layer is natively EPSG:4326 — no reprojection anywhere in this app**, which is unusual and
worth stating, and it is one more reason the publisher's server beats the copy (the copy is 102100).
**Every host is browser-reachable with a real `Origin`.**
**And `copyrightText` is empty on every single one** — attribution must be authored from the agency (§3),
never read from the wire.

### cmd 12 — the two lanes that were probed and deliberately not bound

```
### MUA/P — probed, and it is a frozen register
name: Medically Underserved Areas /Populations - perimeter polygons
objectIdFieldName=None  typedOID=['OBJECTID']  maxRec=1000  sr=4326  fieldCount=14
fields: SOURCE_ID, DESIGNATION_DT, DESIGNATION_TYPE_DESCRIPTION, UPDATE_DT, STATUS_CODE,
        STATUS_DESCRIPTION, SERVICE_AREA_NAME, SERVICE_AREA_TYPE_DESCRIPTION,
        US_MEXICO_BORDER_100KM_INDICATOR, STATE_FIPS_CODE, SDMS_UNIQUE_PARENT_ID,
        OBJECTID, SHAPE, DW_RECORD_LAST_UPD_DT
  1=1                                                       -> 4191
  STATE_FIPS_CODE='06'                                      -> 214
  STATE_FIPS_CODE='06' AND STATUS_DESCRIPTION='Designated'  -> 214
  STATE_FIPS_CODE='06' AND STATUS_DESCRIPTION<>'Designated' ->   0
  distinct DESIGNATION_TYPE_DESCRIPTION  (CA) -> ['Medically Underserved Area', 'Medically Underserved Population']
  distinct SERVICE_AREA_TYPE_DESCRIPTION (CA) -> ['Unknown']        <<< populated, with "Unknown", on every row
  updated 2020+            -> 0
  updated 2025+            -> 0
  designated pre-2000      -> 149      (of 214 = 69.6%)
  sample: {"SOURCE_ID":"00231","SERVICE_AREA_NAME":"Oroville/Palermo (MSSA 10)",
           "DESIGNATION_TYPE_DESCRIPTION":"Medically Underserved Area",
           "STATUS_DESCRIPTION":"Designated","STATE_FIPS_CODE":"06"}
  CA extent: {"xmin":-124.482003,"ymin":32.528832,"xmax":-114.131211,"ymax":42.009517}
```

**T11/T12/T13 — MUA/P is bound, with three limits printed on every record.** Not one California
designation has been updated since 2020, the newest is 2018-04-13, and 149 of 214 predate 2000. **There is
no index-score field in the 14 published columns**, so this family enters the register carrying **no
decomposition at all** — and the record says *"the index behind this designation is not published"*
rather than showing a blank. `STATE_FIPS_CODE='06'` is the only California filter; there is no state name
column.

```
### CDC/ATSDR Social Vulnerability Index — probed, NOT bound
FeatureServer?f=json → layer /2 is "SVI2022 US tract" (the overall index)
                        layer /8 is "SVI2022 US tract - Theme 2", NOT the overall index
  where ST_ABBR='CA'                  -> {"count": 9109}
  ST_ABBR='CA' AND RPL_THEMES = -999  -> {"count": 68}      <<< suppression is a POPULATED -999
  ST_ABBR='CA' AND RPL_THEMES IS NULL -> {"count": 0}
  OID: esriFieldTypeOID=['GRASP_ID']
```

**Deliberately not bound**, and the probe is recorded so the decision is visible rather than silent. This
app renders a published administrative determination and the arithmetic behind it; it computes no residual
and no modelled expectation. The trap is recorded for whoever does bind it: **suppression here is a
populated `-999`, not a null**, and `-999` on a 0–1 percentile ramp renders as *the least vulnerable tract
in California*. 68 California tracts on the overall index.

### cmd 13 — the perimeter-internal path, and the incumbent's own published figures

```
$ curl -sIL "https://data.hrsa.gov/DataDownload/DD_Files/BCD_HPSA_FCT_DET_PC.xlsx"
HTTP/1.1 200 OK
Content-Type: application/vnd.openxmlformats-officedocument.spreadsheetml.sheet
Content-Length: 19690390
```

```
$ curl -sL "https://data.hrsa.gov/Default/GenerateHPSAQuarterlyReport" -o qr.pdf   # 923,200 bytes, 15 pages
page 1: "data.HRSA.gov 1 of 15  August 24, 2026 / Data as of: 07/01/2026 /
         Third Quarter of Fiscal Year 2026 / Designated HPSA Quarterly Summary / As of June 30, 2026 /
         Bureau of Health Workforce, Health Resources and Services Administration (HRSA)"

Table 3 — Primary Care HPSAs by State, as of June 30, 2026
  columns: Total Designations | Geographic Area | Population Group | Facility |
           Population of Designated HPSAs | Percent of Need Met | Practitioners Needed
  California   689   122    96   471    7,820,854   53.23 %   1,184
Table 4 — Dental Health HPSAs by State
  California   591    18   120   453    3,634,892   36.35 %     577
Table 5 — Mental Health Care HPSAs by State
  California   632    94    57   481   12,199,853   22.29 %     658
```

> **This is the corroboration that closes the argument, and it is exact.**
>
> The quarterly summary is **"as of June 30, 2026"** — the day before the statutory annual notice. Its
> California *area* designations (Geographic Area + Population Group) are **218 primary care · 138 dental ·
> 151 mental health**. The publisher's live server on **2026-08-24** carries **215 · 138 · 141**, of which
> **123 · 45 · 99 are now `Proposed For Withdrawal`**.
>
> **Dental matches cell for cell:** the summary says 18 Geographic + 120 Population; cmd 6 counts
> 3 `Geographic HPSA` + 15 `High Needs Geographic HPSA` = **18**, and `HPSA Population` = **120**.
>
> So the movement is not inferred from a trade article — it is the difference between two of the
> publisher's own artefacts, seven weeks apart, and it is reproducible from the two commands above.
> **The register moved after 1 July 2026, and the copy most apps bind has not noticed.**

### cmd 14 — the frame layer

```
### CA_Counties (services.gis.ca.gov)
name: CA_Counties | objectIdFieldName: None | typedOID: ['OBJECTID'] | maxRec: 1000 | sr: 102100
fields: OBJECTID, AREA_ID, NM_AREA_ID, POLYGON_NM, NM_LANGCD, POLY_NM_TR, TRANS_TYPE, FEAT_TYPE,
        DETAIL_CTY, FEAT_COD, COVERIND, CLAIMED_BY, CONTROL_BY, STATE_NM, Shape, County, FIPS,
        Population, Shape_Length, Shape_Area
copyrightText: ''
count 1=1 -> 58
sample: {"OBJECTID":1,"POLYGON_NM":"Mono","STATE_NM":"California","County":"Mono",
         "FIPS":"051","Population":14143}
```

**T18** — wkid 102100; request `outSR=4326`. Bound read-only, as the register's county column only.

### cmd 15 — the numbers that decide money cannot be fetched (**T23**)

*§1.5 records that the programme score marks — 14 for loan repayment, 18 and 21 for scholarships — come
from a page that refused a machine fetch, and leaves §4 owing a re-read. Attempted 2026-08-25.*

```
$ curl -s -o /dev/null -w "HTTP %{http_code}  %{content_type}  %{size_download}B\n" -A "Mozilla/5.0" <url>
https://nhsc.hrsa.gov/loan-repayment/nhsc-loan-repayment-program        HTTP 403  text/html  429B
https://nhsc.hrsa.gov/scholarships                                      HTTP 403  text/html  379B
https://www.esri.com/arcgis-blog/.../health-professional-shortage-areas HTTP 403  text/html  486B
https://hcai.ca.gov/workforce-capacity/shortage-designation/            HTTP 403             179B
```

The deny is at the edge, not the application — headers and body, verbatim:

```
$ curl -s -D - -A "Mozilla/5.0" "https://nhsc.hrsa.gov/loan-repayment/nhsc-loan-repayment-program"
HTTP/1.1 403 Forbidden
Server: AkamaiGHost
Mime-Version: 1.0
Content-Type: text/html
Content-Length: 429
Cache-Control: max-age=0
Expires: Tue, 25 Aug 2026 09:35:41 GMT
Date: Tue, 25 Aug 2026 09:35:41 GMT
Connection: close
Server-Timing: cdn-cache; desc=HIT
Server-Timing: edge; dur=1
Strict-Transport-Security: max-age=31536000 ; includeSubDomains ; preload

<HTML><HEAD>
<TITLE>Access Denied</TITLE>
</HEAD><BODY>
<H1>Access Denied</H1>
You don't have permission to access "http://nhsc.hrsa.gov/loan-repayment/nhsc-loan-repayment-program"
on this server.<P>
Reference #18.59b62417.1787650541.322362bc
```

The programme's own PDFs are behind the same deny, and the neighbouring host is too:

```
$ curl -sIL -A "Mozilla/5.0" ...
nhsc.hrsa.gov/sites/default/files/nhsc/loan-repayment/nhsc-lrp-application-program-guidance.pdf  HTTP 403
bhw.hrsa.gov/sites/default/files/bureau-health-workforce/funding/nhsc-lrp-application-program-guidance.pdf  HTTP 403
```

**But the data host answers, so this is a per-host edge policy and not an outage:**

```
data.hrsa.gov/tools/shortage-area/hpsa-find              HTTP 200  text/html; charset=utf-8
data.hrsa.gov/topics/health-workforce/shortage-areas     HTTP 200  text/html; charset=utf-8
```

> **T23 — a number that rations money is unreachable from the wire, and the design has to survive that.**
> The whole `nhsc.hrsa.gov` / `bhw.hrsa.gov` family answers `403 Forbidden` from Akamai to any machine
> fetch, including the programme guidance PDFs, while the sibling `data.hrsa.gov` answers `200`. So the
> marks **14 / 18 / 21 cannot be verified from a machine-readable source at all**. §2.3 ships them as
> **configuration carrying `verified: false`**, printed with their authority and their unverified state on
> the record, in the marks card and in every export. **This is the honest resolution and it is better than
> the alternatives:** omitting them would hide the only thing that makes a one-point move matter, and
> hard-coding them silently would put an unverifiable constant inside an evidence document.
> **The obligation stays open** and is carried in §7 as a browser re-read, not closed by assertion.

### cmd 16 — the status field carries TWO states, not three (**T21**) — and the headline re-verified

*§1.2 rules that this app must carry three designation states. This probe asks the publisher what states it
actually publishes. Run 2026-08-25.*

```
$ B=https://gisportal.hrsa.gov/server/rest/services/Shortage/HealthProfessionalShortageAreas_FS/MapServer
$ for L in 10 2 6; do for W in ...; do curl -s -G "$B/$L/query" \
      --data-urlencode "where=$W" --data-urlencode returnCountOnly=true --data-urlencode f=json; done; done

/10  PRIMARY_STATE_NM='California'                                             -> {"count":215}
/10  PRIMARY_STATE_NM='California' AND HPSA_STATUS_DESC='Designated'           -> {"count":92}
/10  PRIMARY_STATE_NM='California' AND HPSA_STATUS_DESC='Proposed For Withdrawal' -> {"count":123}
/10  PRIMARY_STATE_NM='California' AND HPSA_STATUS_DESC='Withdrawn'            -> {"count":0}
/2   PRIMARY_STATE_NM='California'                                             -> {"count":138}
/2   PRIMARY_STATE_NM='California' AND HPSA_STATUS_DESC='Designated'           -> {"count":93}
/2   PRIMARY_STATE_NM='California' AND HPSA_STATUS_DESC='Proposed For Withdrawal' -> {"count":45}
/2   PRIMARY_STATE_NM='California' AND HPSA_STATUS_DESC='Withdrawn'            -> {"count":0}
/6   PRIMARY_STATE_NM='California'                                             -> {"count":141}
/6   PRIMARY_STATE_NM='California' AND HPSA_STATUS_DESC='Designated'           -> {"count":42}
/6   PRIMARY_STATE_NM='California' AND HPSA_STATUS_DESC='Proposed For Withdrawal' -> {"count":99}
/6   PRIMARY_STATE_NM='California' AND HPSA_STATUS_DESC='Withdrawn'            -> {"count":0}
```

**The 2026-08-24 headline is unchanged on 2026-08-25: 215 · 138 · 141 = 494, of which 267 are Proposed For
Withdrawal.** And nationally:

```
### national status split, /10 (no state filter)
1=1                                             -> {"count":3850}
HPSA_STATUS_DESC='Designated'                   -> {"count":2841}
HPSA_STATUS_DESC='Proposed For Withdrawal'      -> {"count":1009}      <<< 26.2 % nationally
HPSA_STATUS_DESC='Withdrawn'                    -> {"count":0}         <<< T21

### returnDistinctValues over the whole national set
$ curl -s -G "$B/10/query" --data-urlencode "where=1=1" \
      --data-urlencode "outFields=HPSA_STATUS_CD,HPSA_STATUS_DESC" \
      --data-urlencode returnDistinctValues=true --data-urlencode returnGeometry=false --data-urlencode f=json
{"features":[{"attributes":{"HPSA_STATUS_CD":"D","HPSA_STATUS_DESC":"Designated"}},
             {"attributes":{"HPSA_STATUS_CD":"P","HPSA_STATUS_DESC":"Proposed For Withdrawal"}}]}

### is there a coded-value domain to enumerate the third state?
HPSA_STATUS_ID   | esriFieldTypeInteger | domain: null
HPSA_STATUS_CD   | esriFieldTypeString  | domain: null
HPSA_STATUS_DESC | esriFieldTypeString  | domain: null

### and the discipline field name, read from the layer's own field list
'DISCIPLINE_CLASS_DESC' in fields -> True
'HPSA_DISCIPLINE_CLASS_DESC' in fields -> False        <<< the T5 shape again
['DISCIPLINE_CLASS_ID','HPSA_TYP_ID','HPSA_TYP_CD','HPSA_TYP_DESC','DISCIPLINE_CLASS_NUM',
 'DISCIPLINE_CLASS_DESC','RURAL_IND','HPSA_POPULATION_TYP_ID','HPSA_POPULATION_TYP_CD',
 'HPSA_POPULATION_TYP_DESC','HPSA_GEOMETRY_TYP_CD','PROVIDER_TYP_CD_ID','PROVIDER_TYP_CD_DESC',
 'RURAL_STATUS_ID','RURAL_STATUS_CD','RURAL_STATUS_DESC']
```

> **T21 — the register publishes two of the three states, and there is no domain to tell you the third
> exists.** Across **3,850** national primary-care perimeter rows the status vocabulary is exactly
> `D`/*Designated* and `P`/*Proposed For Withdrawal*. `Withdrawn` returns **0 rows everywhere**, and all
> three status fields report `domain: null`, so a client cannot enumerate the vocabulary either. **A
> withdrawn designation is deleted from the published set, not flagged in it** — which makes §1.2's third
> state **structurally invisible in any single read**, and forces §2.1's set-difference construction. It
> also closes **T6** from the other end: the withdrawal-date field is NULL on every row *because the rows
> it would describe are not there.*
>
> *And the same command re-caught a field-name error in this recipe's own §2 draft:*
> `HPSA_DISCIPLINE_CLASS_DESC` **does not exist** — it is `DISCIPLINE_CLASS_DESC`. Under **T5** that
> mistake renders as *"California has no designations."*

### cmd 17 — what "withdrawn" actually looks like: a designation that vanishes (**T22**)

*The set difference §2.1 builds the third state from — the live register against the dated 2024 copy, by
designation id. Run 2026-08-25.*

```
$ python diff.py     # pages both layers with resultOffset, then diffs the id sets
### publisher /10  PRIMARY_STATE_NM='California'
   offset=0 returned=215 exceededTransferLimit=None
### AGOL copy      PriStNM='California'
   offset=0 returned=180 exceededTransferLimit=None

publisher distinct HPSA_SOURCE_ID : 215
copy      distinct HpsSrcID       : 180
in the 2024 copy AND NOT in the live publisher set : 4     <<< departed the register
in the live publisher set AND NOT in the 2024 copy : 39    <<< added since the copy
in both                                            : 176
sample departed ids: ['1063399039', '1064734033', '1067157353', '1068655132']
```

The four, as the 2024 copy **still publishes them today** — every one `Designated`, every one with a null
withdrawal date:

```
{"HpsSrcID":"1068655132","HpsNM":"LI-MSSA 78.2p/Long Beach Port",
 "HpsScore":16,"HpsStatDes":"Designated","HpsTypDes":"HPSA Population","HpsWdrDT":null,
 "HpsDgnDT":1514332800000,"HpsDgnLUDT":1631232000000}          # designated 2017-12-27, updated 2021-09-10
{"HpsSrcID":"1067157353","HpsNM":"MSSA 60 - Delano/McFarland",
 "HpsScore":16,"HpsStatDes":"Designated","HpsTypDes":"High Needs Geographic HPSA","HpsWdrDT":null,
 "HpsDgnDT":1643587200000,"HpsDgnLUDT":1643587200000}          # designated 2022-01-31, updated 2022-01-31
{"HpsSrcID":"1064734033","HpsNM":"MSSA 62/Tehachapi",
 "HpsScore":11,"HpsStatDes":"Designated","HpsTypDes":"High Needs Geographic HPSA","HpsWdrDT":null,
 "HpsDgnDT":1323907200000,"HpsDgnLUDT":1631232000000}          # designated 2011-12-15, updated 2021-09-10
{"HpsSrcID":"1063399039","HpsNM":"LI-MSSA 151k Highland/San Bernardino East",
 "HpsScore":18,"HpsStatDes":"Designated","HpsTypDes":"HPSA Population","HpsWdrDT":null,
 "HpsDgnDT":1666569600000,"HpsDgnLUDT":1666569600000}          # designated 2022-10-24, updated 2022-10-24
```

They have not moved state or changed layer — they are gone from the register **nationally**:

```
$ curl -s -G "$B/10/query" --data-urlencode \
    "where=HPSA_SOURCE_ID IN ('1063399039','1064734033','1067157353','1068655132')" \
    --data-urlencode returnCountOnly=true --data-urlencode f=json
{"count":0}
```

> **T22 — withdrawal is observable only as a disappearance, and a stale copy will keep drawing the corpse.**
> Four named California primary-care designations are published as **`Designated`, withdrawal date `null`**
> by a copy many apps bind, and **do not exist in the live national register**. One of them —
> `LI-MSSA 151k Highland/San Bernardino East` — carries a **score of 18**, which is at or above two of the
> three programme marks in §2.3. An app bound to the copy alone would put that record into a filing.
>
> **This is what promotes §3 lane 6 from a curiosity to a load-bearing lane.** The set difference is
> arithmetic over two published registers — no model, no estimate, both dates named — and it is the only
> way this app can honour §1.2's third state. Every departed record renders *"departed the register between
> 2024-09-07 and 2026-08-24 — computed by comparison, not published as a status."*
>
> *The reverse direction is a finding too:* **39** designations exist live and are absent from the copy.
> A register does not only shrink, and a diff must be reported in both directions or it will be read as
> attrition.

### Trap index — T1 … T23

| # | Trap | Where it bites |
|---|---|---|
| **T1** | `objectIdFieldName` is `null` on **every** layer probed, across both hosts — derive from `esriFieldTypeOID`, per layer | §3 lanes 1–7; §5 B; §6 |
| **T2** | The OID name **varies inside one service**: `/10` and `/2` say `OBJECTID`, **`/6` says lower-case `objectid`** | §3 lane 3; §6 |
| **T3** | **Dental scores run 0–26**, the other two 0–25 — a colour ramp keyed to 25 is a bug | §2.2; §5 C |
| **T4** | Component-boundary **row counts are geometry counts**: 1,131 rows = **93** designations, 2,363 rows = **135**, up to **110 rows for one** | §3; cmd 7 |
| **T5** | An invalid `outFields` on the publisher's MapServer returns `features: []` **with no error** — a mistyped field reads as "no data" | §5 B; §6 |
| **T6** | The withdrawal date is published and **NULL on 100 % of California rows** — there is no expiry field, only a status and a calendar | §2.6 (`date-filter` refused); cmd 8 |
| **T7** | Three different state columns with three meanings: `PriStNM` on the copy's primary care, `StAbbr` on its components, **`PRIMARY_STATE_NM`** on the publisher's own | §3; §5 B |
| **T8** | The mental-health ratio band depends on the provider set; `PROVIDER_TYP_CD_DESC` is `Psychiatrist` on all 141 California rows, so the *Psychiatrists Only* matrix column applies | §2.5; §5 D |
| **T9** | Facility designations are **designation records with a type code**, never facility profiles — no beds, no capability, no utilisation | §2.1 C; §6 |
| **T10** | A **23-month vintage gap** between two views of one register, and mirrors drift (456 vs 477 on the same day) | §3; cmd 9 |
| **T11** | **The MUA/P register is frozen** — 0 California rows updated since 2020, newest designation 2018-04-13, 149 of 214 predate 2000 | §3 lane 5; §5 B |
| **T12** | MUA/P publishes **no index score**, so that family carries **no decomposition** and must say so rather than render a blank | §2.1; §5 E |
| **T13** | MUA/P has **no state name column** (`STATE_FIPS_CODE='06'` only) and `SERVICE_AREA_TYPE_DESCRIPTION` is `"Unknown"` on every California row | §5 B |
| **T14** | A **renamed** ArcGIS Online service answers **`Token Required`**, not `404` — crawl the root before concluding a layer is secured | §3 lane 6; cmd 1 |
| **T15** | The copy is served in **wkid 102100**; the publisher's layers are natively **4326** | §3; §5 B |
| **T16** | The copy's OID is **`FID`**, beside an Integer column named **`objectid_1`** aliased *"Object ID"* that is **not** the OID | §3 lane 6 |
| **T17** | **The copy shows every California designation as `Designated`** — binding it renders a lapsing designation as live, the one defect this product cannot survive | §3; cmd 3 vs cmd 4 |
| **T18** | `CA_Counties` is wkid 102100 and its host is not a `*` origin — plain GETs only | §3 lane 7 |
| **T19** | **Three criteria live only in the applicant's own filing** (fluoridation, alcohol prevalence, substance prevalence) and can never be recovered by any national dataset | §2.3; §6 |
| **T20** | **Populations are not additive across disciplines** — the same person sits inside a primary-care, a dental and a mental-health designation | §2.4; §5 E; §6 |
| **T21** | **The status field publishes two of the three states and has no coded-value domain** — `Withdrawn` returns 0 rows across all 3,850 national primary-care perimeter rows, because a withdrawn designation is *deleted* rather than flagged. The third state is structurally invisible in any single read | §2.1; §3 lanes 1, 6; §5 C; cmd 16 |
| **T22** | **Withdrawal is observable only as a disappearance.** 4 California designations still published as `Designated` with a null withdrawal date by the 2024 copy are absent from the live national register — one scoring **18**. The reverse holds too: **39** live designations are absent from the copy | §2.1; §3 lane 6; §5 B/D; cmd 17 |
| **T23** | **The numbers that ration money cannot be fetched.** The whole `nhsc.hrsa.gov` / `bhw.hrsa.gov` family answers `403 Forbidden` from Akamai, including the programme guidance PDFs, while `data.hrsa.gov` answers `200`. The score marks ship as configuration carrying `verified:false`, printed with their authority | §2.3; §2.5; §5 D; §7; cmd 15 |

---

## Guided wizard — the prompts that assign the app's defaults

Run this like an Instant-App wizard: ask each group, **apply the default so "accept all" builds a complete
app**, echo a one-line summary, then run §5. Every answer *sets an application default* baked into
`layers.json` / the `AppLayout`.

| # | Wizard question | Options → **default** | The default it assigns |
|---|---|---|---|
| 1 · App | Title and as-of date? | free text → **"Shortage-Area Explorer"**, today | header title, `strata:notes.asOf`, and the footer vintage line |
| 2 · Publication | **Which publication is authoritative for this register?** | **the designation authority's own server (HRSA SDMS — current, carries `Proposed For Withdrawal`)** · the Federal AGOL copy (23 months behind, shows everything as `Designated`) | the `hpsa-*` bindings, the provenance chip, and **whether the app can tell the truth about jeopardy at all**. ⚠ The wizard states the difference in numbers — **267 of 494 California designations are in jeopardy on one publication and none on the other** — and defaults to the publisher. The copy still ships as a labelled comparison layer, **off** |
| 3 · Area | Which state or region? | **California** (the verified build) · any other state — the method is federal and portable with no rule change | the `PRIMARY_STATE_NM` filter and the initial extent |
| 4 · Disciplines | Which designation families? | **all four — primary care · dental · mental health · facility (auto-HPSA)** · a subset | the operational layers and the discipline facet |
| 5 · Second family | Include Medically Underserved Areas / Populations? | **yes, with its three limits printed on every record** · no | the `muap` layer, and the **"no decomposition — the index behind this designation is not published"** badge |
| 6 · Decomposition | Which band tables? | **the published SDMS manual, August 2026 edition (bundled and dated)** · point at a newer edition | the `designation-engine` band tables and the manual citation printed in every export |
| 7 · Mismatch | What if the arithmetic disagrees with the published score? | **flag the record and show it as a reconciliation failure** · drop it | `designation-engine.onMismatch`. **The default refuses to hide a disagreement** — see §2.5 |
| 8 · Withdrawal risk | How is "when does it lapse" answered? | **status + last-update staleness against the statutory annual notice** · not at all | the withdrawal-risk scope facet. ⚠ The wizard states that **there is no expiry field** — the published withdrawal date is NULL on 100 % of rows (§4 cmd 8) — and that a date picker over it would be a control over nothing |
| 8b · The third state | **Bind the dated comparison publication so a *departed* designation can be seen at all?** | **yes — the 2024 copy, off on the map, as the engine's `departedFrom` source** · no, render two states and say the third is not observable | `designation-engine.departedFrom`, the third legend row and the `is_departed` column. ⚠ The wizard states the finding: **the publisher publishes two of the three states and no domain** (T21), so a withdrawn designation *disappears* rather than turning grey — and shows the measured example, **4 California designations still drawn as `Designated` by the copy and absent from the live register, one scoring 18** (T22) |
| 8c · The marks | Which programme score marks, and are they verified? | **14 / 18 / 21, shipped as configuration with `verified:false` and their authority printed** · your own marks · none | `designation-engine.marks`, the mark facet, the mark band and the marks card. ⚠ The wizard states plainly that **these marks could not be verified from any machine-readable source** — the programme's pages answer 403 (T23) — and that the app will say so on every record and in every export |
| 9 · Tray | Does the tray accumulate across a scope change? | **yes — the `selection-tray` widget** · no, the tray is the current scope result (the shipped fallback) | which of the two §2.5 paths renders. **Both ship**, so the app is complete either way |
| 10 · Own book | Scope to a list of designation IDs you are already reviewing? | **offer a CSV upload (`FileDataSource`)** · skip | the primary-care-office book lane |
| 11 · Output | Register format, theme, language | **register PDF + CSV + a share deep-link**; **light (default)** · dark; **English only** | wires `print` + the `export` action + `share`; `ThemeSpec.mode`; **no language switcher — §1.10, §2.6** |

**Then echo:** *"Shortage-Area Explorer · HRSA SDMS (the publisher, current) · California · all four HPSA
families + MUA/P · SDMS manual August 2026 · mismatches flagged · withdrawal risk from status + staleness ·
three states with the 2024 comparison publication bound for the departed class · marks 14/18/21 shipped
unverified with their authority printed · accumulating tray · CSV book upload on · register PDF + CSV +
share link · light · English only"* and, on confirmation, run §5 — so the app opens fully configured.

## 5. Build steps

**The path this targets: the React `<StrataApp config={AppLayout}>` engine**, with the three §2.5 widgets
registered **app-locally** via
`<StrataApp registry={{ "designation-engine": …, "selection-tray": …, "mark-band": … }}>` — no change to
any core package. Every fallback in §2.5 is built in the same pass, so the app is complete whether or not
the three widgets land.

```
A. /new-app — a "Shortage-Area Explorer" app on the select-export silhouette (§2.1): two fixed pages
   (scope / register), structured LIGHT theme per §2.2 (primary #1d4ed8, secondary #6b21a8 for THE
   REMAINDER, success #15803d, warning #a04a00, danger #b42318, info #0e6b8a; kpi override for tabular
   numerals; basemap.follow with vt-gray / vt-gray-dark), app-shell header (title + the purpose
   sentence + the publication provenance chip + page-nav + theme-switch with initial:"light" matching
   theme.mode), footer carrying the "geographic screen — not a designation, not a certification, not an
   eligibility finding" line on every screen, and a splash (once:true) that teaches the remainder idea in
   one sentence BEFORE the user can misread a score. ENGLISH ONLY — no lang-switch, no I18nProvider
   locale, no RTL, no bilingual aliases or labels; LTR throughout. Install deps + run command.

B. /add-data the §3 layers, from the PUBLISHER's own server, not the AGOL copy (§4 cmd 4 is the reason):
   - hpsa-pc  gisportal.hrsa.gov …/HealthProfessionalShortageAreas_FS/MapServer/10, where
              PRIMARY_STATE_NM='California'   (215 rows)
   - hpsa-dh  …/MapServer/2,  same filter     (138 rows)
   - hpsa-mh  …/MapServer/6,  same filter     (141 rows)
   - hpsa-fac …/MapServer/9 + /1 + /5, same filter  (477 / 459 / 487 facility designations)
   - muap     …/MedicallyUnderservedAreas_FS/MapServer/0, where STATE_FIPS_CODE='06'  (214 rows)
   - counties services.gis.ca.gov …/Boundaries/CA_Counties/MapServer/0, outSR=4326  (58)
   - hpsa-agol services2 …/Health_Professional_Shortage_Areas_in_Primary_Care_Designation_Boundaries
              /FeatureServer/0, where PriStNM='California', outSR=4326 — ADD IT OFF ON THE MAP but BIND IT
              IN EVERY BUILD, labelled "comparison publication, 2024 vintage, shows every row as
              Designated" (T17). IT IS LOAD-BEARING: it is the engine's departedFrom source and the only
              way the third designation state can be rendered at all (T21, T22). Do not drop it as
              decoration.
   READ THE OID PER LAYER from esriFieldTypeOID — objectIdFieldName is null on every one (T1), /6 reports
   lower-case 'objectid' where its two siblings report 'OBJECTID' (T2), and the AGOL copy's OID is FID
   beside a NON-OID Integer column named objectid_1 (T16).
   PAGE WITH resultOffset UNTIL A SHORT PAGE COMES BACK and assert against returnCountOnly — this host
   truncates at 1,000 with exceededTransferLimit ABSENT (T5/cmd 10).
   READ THE FIELD LIST FROM ONE outFields=* RESPONSE FIRST and assert every requested name against it — a
   mistyped outFields returns features:[] with no error, which reads exactly like "California has no
   designations" (T5). THIS RECIPE'S OWN §2 DRAFT FAILED THIS: it bound HPSA_DISCIPLINE_CLASS_DESC, which
   does not exist. The real name is DISCIPLINE_CLASS_DESC (cmd 16). Assert, do not assume.
   DO NOT ENUMERATE THE STATUS VOCABULARY FROM A DOMAIN — all three status fields report domain:null
   (T21). Read it with returnDistinctValues, and know that the result is TWO values, not three.
   The publisher's layers are natively EPSG:4326; the AGOL copy and CA_Counties are 102100 — request
   outSR=4326 on those two only (T15, T18).

C. /symbology + /popup — genuine ESRI drawingInfo/popupInfo on verified fields only.
   PAINT BY STATUS, NEVER BY SCORE (§2.2, T3): uniqueValue on HPSA_STATUS_DESC —
   'Designated' success, 'Proposed For Withdrawal' warning with a heavier outline, and a THIRD class in
   danger for reconciles='no'. Polygon fills ~40/255 so three disciplines stack readably. Facility points
   uniqueValue on HPSA_TYP_DESC in info. MUA/P a neutral hatch with its designation year in the label.
   DO NOT build a graduated ramp on HPSA_SCORE: dental runs 0-26 where the others run 0-25, and the MUA
   index runs the OTHER WAY (0 = completely underserved). There is no single correct ramp in this app.
   Popups carry, per record: the published score WITH ITS SCALE ("15 of 25", never bare), the ratio and
   poverty contributions with the band that produced each, the REMAINDER with remainder_contains naming
   exactly which criteria are inside it, the status, the designation date, the last-update date, and the
   "unlocks" sentence quoted from the rule. Where the publisher carries no value, Arcade renders
   "not published" — NEVER 0. MUA/P popups say "the index behind this designation is not published"
   (T12), and carry the designation date because that register is frozen (T11).

D. /analyze — derive the decomposition columns at ingest. THIS IS THE designation-engine FALLBACK AND IT
   SHIPS WHETHER OR NOT THE WIDGET DOES (§2.5). Write onto every HPSA row:
     ratio_points, ratio_points_weighted (x2 for primary care and dental, x1 for mental health),
     poverty_points, poverty_points_weighted (x2 for dental), computed_floor,
     remainder = HPSA_SCORE - computed_floor, remainder_max (10 / 6 / 13 by discipline),
     remainder_contains (the criteria names), recoverable_share_pct,
     medicare_incentive ('yes' where HPSA_TYP_DESC contains 'Geographic', else 'no'),
     is_proposed_for_withdrawal, reconciles ('yes' when 0 <= remainder <= remainder_max).
   Use the §4 cmd 5 band tables VERBATIM. Three branches are load-bearing and each is measured in cmd 6:
     - HPSA_FORMAL_RATIO is BLANK on 33 primary-care / 44 dental / 53 mental-health California rows, and
       on exactly those rows HPSA_FTE = 0. That is the rule's no-provider branch, scored on
       HPSA_DESIGNATION_POP — NOT a missing value and NOT a zero score.
     - Mental health uses the Psychiatrists-Only matrix column because PROVIDER_TYP_CD_DESC is
       'Psychiatrist' on all 141 California rows (T8). Do not assume the Core Mental Health column.
     - Dental doubles POVERTY as well as ratio, and carries a 1-point fluoridation criterion, which is why
       its total is 26 (T3).
   ASSERT THE RECONCILIATION IN A SUITE: 494 of 494 must reconcile, remainder within band, zero failures.
   NO buffer, NO hexbin, NO hotspot, NO weighted-overlay at runtime — this app measures no distance and
   scores nothing (§2.6). overlay/aggregate run once, to attach a county name for the register column.

E. Register the two §2.5 widgets app-locally and ship both fallbacks in the same layout:
   <StrataApp registry={{ "designation-engine": …, "selection-tray": … }}>.
   designation-engine defaults onMismatch:"flag" — "drop" would silently hide a disagreement with the
   published score, which is the one behaviour that turns candour into a lie.
   selection-tray is ordered:false BY CONSTRAINT, not by default — records sit in pick order, sorting is a
   table convenience, and rank order is never the navigation. It must render "showing N of M — capped,
   not complete" whenever it holds fewer records than the scope matched (T5 is why).
   Populations shown in the tray and the register are PER DISCIPLINE and carry that caveat in the card's
   deltaLabel — they may not be summed across disciplines (T20).

F. /panel + KPI: the bottom decomposition strip (kpi ratio_points_weighted / poverty_points_weighted /
   remainder + gauge recoverable_share_pct + feature-info for status and calendar), the tray's jeopardy
   count, and the register page's four cards. Bind every one with dataSource stat + fromWidget so they
   update with NO connections — ten widgets link this way (§2.7).
   The register table is the virtualized AttributeTablePanel on the columns in §2.1, bound
   fromWidget:"tray", with CSV/GeoJSON export and adopt/release row selection.
   ⚠ Do NOT use the declarative `chart` or `carto` widgets anywhere — <StrataApp> injects neither
   onQueryData nor onQuery, so they can only render an inline snapshot (§2.4). Everything chart-shaped
   here is stacked-bar, kpi or gauge.
   The three static stacked-bars on the register page draw THE RULE ITSELF — solid = recoverable,
   muted secondary = the irreducible remainder — so the reader learns what a remainder is before
   reading one.

G. WIF: author AppLayout.connections — the 17 wires in §2.7. Verify each emitter is shipped
   (filter->filterChange, query/engine/tray->recordsChange, map->featureSelect/extentChange,
   legend->categorySelect, table->rowSelect). Do NOT wire buttonClick / timer / mapClick /
   sketchComplete — those emitters are Phase-2 pending. Drop the labelled `placeholder` in the scope rail
   where sketch-to-select belongs, and record the gap in §7 rather than pretending the leg exists.

H. Accessibility to WCAG 2.2 AA, which is not optional for a deliverable that accompanies a federal
   filing: every scope control carries a VISIBLE label (not just aria-label, which trips 2.5.3); the tray
   is a list with an accessible name and a live count announced in an aria-live="polite" region; NO status
   is carried by colour alone — each also has a word in the tray and the table and a distinct outline
   weight on the map; the dossier window traps focus and restores it on close; page nav is a real <nav>
   with aria-current="page"; :focus-visible rings everywhere; prefers-reduced-motion honoured, including
   the map's flyTo and the KPI stagger.

I. Controls + export: navigation, layerList, basemapSwitcher, scale, measure, sketch (measure and sketch
   both revert to identify when closed), the legend as a rail widget with `layers` OMITTED so it reads the
   store live, and a status bar. Wire /export report as THE REGISTER — the records, each with its
   decomposition and named remainder, its status and its two dates, the rule's anatomy key, and the
   provenance block naming the publication, the warehouse record date, the manual edition, the
   not-additive caveat and the "not a certification" line. NO atlas: one page per record would turn the
   register into a narrative packet, which is a sibling's device and is barred (§2.1 A).
   Wire share + setUrlParam on the scope and the tray so a register is reproducible from its URL.
   Re-paint the ink-coloured layers on every light<->dark basemap flip — MapLibre paint cannot read CSS
   custom properties — and ship an @media print block that forces the light tokens from either theme so
   the exported register is always dark-on-white.
```

## 6. Verify the app

*Benchmark: the designation authority's own eight free tools (an HPSA dashboard, HPSA Find, MUA Find,
find-by-address, batch processing of up to 200 addresses, a Medicare bonus eligibility analyzer, quick maps
and a map gallery), the state primary-care office spreadsheets and PDFs that are the actual daily
alternative, and the commercial indicator platforms that render the score without decomposing it.*

| Check | Pass | Evidence |
|---|---|---|
| **The app is bound to the publication that can tell the truth about jeopardy** | ✅ | §4 cmd 4 — the publisher carries **267 of 494 California designations as `Proposed For Withdrawal`**; the copy carries **zero**. The copy ships **off**, as a labelled comparison |
| **A lapsing designation is never drawn as live** — the one defect this product cannot survive | ✅ | §2.2 paints by `HPSA_STATUS_DESC`, never by score; `Proposed For Withdrawal` carries a colour, a heavier outline **and** a word in every list and export |
| **The decomposition reconciles against the published score** | ✅ | §4 cmd 6 — **494 of 494, zero failures**, every remainder inside its theoretical band (0–7/10, 0–6/6, 2–12/13). Asserted in a suite, bound to the live service so a changed register goes red |
| **A record that does not reconcile is flagged, never dropped** | ✅ | `designation-engine.onMismatch` defaults to `"flag"`; §5 E; the `danger` class exists in the symbology and in the table's `reconciles` column even though today's data never fires it |
| **The remainder is named, never split and never estimated** | ✅ | `remainder_contains` per discipline; §4 cmd 5 shows three of its criteria live only inside the applicant's filing (**T19**) and can never be recovered by anybody |
| **The discipline asymmetry is visible rather than smoothed** | ✅ | §4 cmd 6 — dental **66.3 %**, primary care **64.2 %**, mental health **45.3 %** recoverable; the `gauge` on both pages moves as the tray's discipline mix changes |
| **No single colour ramp is used across incompatible scales** | ✅ | **T3** — dental 0–26 vs 0–25, and the MUA index runs the other way. The map paints by status; scores appear as numbers with their scale printed beside them |
| **Row counts are never presented as designation counts** | ✅ | **T4** / §4 cmd 7 — 1,131 rows = **93** designations, 2,363 = **135**, up to 110 rows for one. The bound perimeter layers carry exactly one row per designation (215/138/141 distinct `HPSA_SOURCE_ID`) |
| **The OID is read per layer, never assumed** | ✅ | **T1**/**T2** — `objectIdFieldName` null on every layer probed, and `/6` reports lower-case `objectid` where its two siblings report `OBJECTID` |
| **Nothing is silently truncated** | ✅ | **T5** / §4 cmd 10 — paged with `resultOffset` to a short page and asserted against `returnCountOnly` (4,191 of 4,191); `selection-tray.capNotice` says "showing N of M — capped, not complete" |
| **A mistyped field cannot masquerade as "no data"** | ✅ | **T5** — the field list is read from one `outFields=*` response and asserted before any paging; the empty-array-no-error case is a named test |
| **No expiry field is invented** | ✅ | **T6** / §4 cmd 8 — the published withdrawal date is NULL on 100 % of rows; the app answers "when does it lapse" with **status + staleness against the statutory calendar**, and refuses the `date-filter` widget for a stated reason (§2.6) |
| **Populations are never summed across disciplines** | ✅ | **T20** — the KPI's `deltaLabel` carries the caveat, the export's provenance block repeats it, and the register's population column is per discipline |
| **A value the publisher does not carry reads "not published", never `0`** | ✅ | §5 C — Arcade renders the label; MUA/P records say "the index behind this designation is not published" (**T12**) rather than showing a blank |
| **The frozen register is never presented as a statement about today** | ✅ | **T11** / §4 cmd 12 — 0 California MUA/P rows updated since 2020, newest 2018-04-13, 149 of 214 pre-2000; the designation date renders beside every one |
| **Every field name came from a response** | ✅ | §4 cmds 2, 6, 10 — the 43-field copy list and the publisher's 69-field list, both read from the wire; the field names this recipe first guessed at (`HPSA_ID`, `HPSA_TYPE_DESC`) are recorded as the failure that produced **T5** |
| **Everything EPSG:4326; keyless; browser-direct; CORS probed with a real `Origin`** | ✅ | §4 cmd 11 — every bound publisher layer is **natively 4326**, no reprojection anywhere; all three hosts answer GET *and* preflight with an `Access-Control-Allow-Origin` |
| **Runs behind a customer perimeter with no outbound call** | ✅ | No routing engine, no geocoder, no keyed provider, no external tile key. §4 cmd 13 — the publisher's own bulk download path answers HTTP 200 for a perimeter-internal copy |
| **Read-only on both backends** | ✅ | No write path anywhere; the tray is local and propose-only; the app never calls `applyEdits`, so it runs identically on Strata Serve and on ArcGIS |
| **The app never claims to designate, certify or establish eligibility** | ✅ | The line is in the splash, the footer of every screen, the "unlocks" sentence, and the export's provenance block |
| **Silhouette is the select-export tray, distinct at a glance from every sibling** | ✅ | §2.1 — no cumulative distribution, no draggable threshold, no cohort list, no closure page, no narrative packet, no scatter-brush, no facility profile, no rank order |
| **≥3 live `connections` on first render** | ✅ | §2.7 ships **17**, every one on a shipped emitter, plus **ten** widgets linked through `dataSource.fromWidget` with none |
| **The signature loop works end-to-end** | ⛏ | Belongs to the §5 build: scope → tray accumulates across a scope change → summary recomputes → export. Assert the accumulation explicitly — a tray that resets on a scope change is the fallback, not the widget |
| **`responsive.small` collapses every side-by-side row and the tray count stays visible** | ⛏ | Authored in §2.1; not browser-verified — no browser automation in this environment |
| **WCAG 2.2 AA** | ⛏ | §5 H; assert the live-region count, the visible labels, the focus trap on the dossier window and the no-colour-alone rule |
| **The `sketchComplete → selectByGeometry` leg of the template** | ❌ | **Not built.** The `sketchComplete` emitter and `<StrataApp>`'s `onSelectByGeometry` callback are both Phase-2 pending. The silhouette is kept, the gap is a labelled `placeholder`, and the spatial scope ships on `featureSelect` + `extentChange` (§2.1, §7) |
| **The index behind a Medically Underserved Area designation** | ❌ | **Not published on the authoritative layer** (**T12**). A third-party republication carries it on 2010 tract geometry from an unnamed publisher with empty attribution; **not bound** — an evidence register may not cite an unattributed mirror. The record says the index is not published |
| **The three applicant-supplied criteria** | ❌ | **Unrecoverable by anyone, permanently** (**T19**). They stay in the labelled remainder, which is the product behaving correctly rather than a gap |

**On-par-or-better.** It matches the free incumbent on the table stakes — scope by discipline, type, score,
status and rural class, and export — on open, keyless data that runs behind a customer perimeter, while
adding the three things none of the eight incumbent tools, none of the state spreadsheets and none of the
commercial indicator platforms ships: **the score decomposed into the criteria that produced it**, **the
part that cannot be recovered named rather than hidden**, and **the withdrawal calendar rendered as state**
— with the whole selection travelling into an export as evidence. And it does the one thing the widely-bound
publication actively prevents: **it shows the 267 California designations currently in jeopardy.**
**Honest gap:** no designation, no certification, no eligibility finding, no travel-time criterion, no
index for the MUA family, and three criteria nobody can ever recover.

## 7. Harvest (gaps → `strata/docs/troubleshooting.md`)

**Traps to add to the troubleshooting catalogue**, each with its guard:

- **A renamed ArcGIS Online service answers `499 Token Required`, not `404`** (**T14**). The guard is to
  crawl `…/rest/services?f=json` before concluding a layer is secured — the layer name usually survives the
  rename, so the old name is the search key. This one costs an hour of chasing an authentication bug that
  does not exist.
- **An invalid `outFields` on an ArcGIS **MapServer** returns `features: []` with no `error` object**
  (**T5**). Indistinguishable from an empty result set. The guard is to read the field list from one
  `outFields=*` response and assert every requested name against it before paging.
- **The OID name can vary between sibling layers inside one service** (**T2**) — `OBJECTID` on two layers
  and lower-case `objectid` on the third. A guard that string-matches the name fails; only
  `esriFieldTypeOID` is safe. This sharpens the existing OID rule rather than replacing it.
- **A published date field that is NULL on 100 % of rows is a *tautology*, not a data gap** (**T6**).
  Where a register removes withdrawn records rather than flagging them, "what share is current?" answers
  100 % by construction. The guard is to test a date field's null rate before designing a control over it.
- **Component-boundary layers publish one row per geometry, not one per record** (**T4**) — up to 110 rows
  for a single designation. `COUNT(DISTINCT <sourceId>)` is the record count; the row count is a geometry
  count, and quoting it overstates by an order of magnitude.
- **Two publications of one federal register can be 23 months apart, and the mirror drifts inside a day**
  (**T10**). Name which publication a figure came from, or the number is not reproducible.
- **A "not published" value is not a zero** (**T12**, **T19**), and **counts over overlapping universes are
  not additive** (**T20**).

**Widget and platform asks to log as strata-core issues:**

- **The `sketchComplete` emitter and `<StrataApp>`'s `onSelectByGeometry` callback.** These are the one leg
  of the `select-export` silhouette that cannot be built today (§2.1, §6). The trigger type, the
  `selectByGeometry` dispatcher and the `draw` widget all exist; what is missing is the emitter on the
  widget and the host callback. **This is the highest-value Phase-2 completion for any select-and-export
  app in any sector.**
- **A `selection-tray` widget** — an accumulating, unordered, deduplicating selection set that survives a
  scope change, renders its own running summary, publishes itself as an output, and states its own cap.
  **This design's primary harvest candidate.** It generalises immediately to every "assemble a document
  from a selection" product: a notification list, a parcel schedule, a claims bundle, an evidence pack.
- **A `designation-engine`-shaped "rule-arithmetic" widget** — the general form is *published total +
  published inputs + a published band table → per-record contributions and a named remainder*. Every
  regulated sector has one (an emissions score, a credit band, a risk grade), and the honest version is
  always the same: compute what you can, name what you cannot, and flag rather than drop a disagreement.
- **A `stacked-bar` that can bind a `dataSource`** (`stat`-style, like `kpi`/`gauge`). Today it takes only
  a static `series`, which is why the tray's running decomposition has to live inside a custom widget.
- **`chart` and `carto` cannot resolve data declaratively** — `<StrataApp>` injects neither `onQueryData`
  nor `onQuery`, so two registry widgets are effectively unusable from an `AppLayout` (§2.4). Either inject
  the callbacks from the resolved `DataSource`, or mark both as requiring an imperative host in the
  manifest.
- **A vintage/provenance popup element** — value + source + as-of + "not published" state, rendered
  consistently, so every recipe stops re-authoring it in Arcade.
- **A field-name assertion helper** for the ArcGIS client — assert requested `outFields` against the
  layer's own field list and throw, rather than letting the server return an empty array (**T5**).

## 8. Sources

**The rule** (fetched and text-extracted 2026-08-24)
- HRSA, *Shortage Designation Management System (SDMS): Manual for Policies and Procedures*, **August 2026**
  — [`programportal.hrsa.gov/docs/pco/Manual-for-Policies-and-Procedures.pdf`](https://programportal.hrsa.gov/docs/pco/Manual-for-Policies-and-Procedures.pdf)
  (3,944,555 bytes, 98 pages). Every band table in §4 cmd 5 is verbatim from it.
- North Dakota Primary Care Office, *Health Professional Shortage Area Scoring & Data Sources*,
  September 2020 —
  [`ruralhealth.und.edu/assets/3829-16150/2020-hpsa-scoring-and-data-sources.pdf`](https://ruralhealth.und.edu/assets/3829-16150/2020-hpsa-scoring-and-data-sources.pdf)
  (581,292 bytes). The independent six-year corroboration of the maxima, and the source of the
  applicant-supplied finding (**T19**).
- *Designated HPSA Quarterly Summary*, Third Quarter FY2026, data as of 2026-07-01, generated 2026-08-24 —
  [`data.hrsa.gov/Default/GenerateHPSAQuarterlyReport`](https://data.hrsa.gov/Default/GenerateHPSAQuarterlyReport)
  (923,200 bytes, 15 pages). The California rows in §4 cmd 13.
- 42 U.S.C. §254e (PHS Act §332) · 42 CFR part 5 (45 FR 75996, 17 Nov 1980) · 42 CFR §414.67 (the Medicare
  HPSA incentive payment, geographic HPSAs only) · the statutory annual Federal Register notice, required
  not later than 1 July each year.

**The data** (probed 2026-08-24; literal output in §4)
- HRSA Shortage Designation Management System, the publisher's own ArcGIS Server —
  `https://gisportal.hrsa.gov/server/rest/services/Shortage/HealthProfessionalShortageAreas_FS/MapServer`
  (layers `/10` `/2` `/6` perimeter polygons, `/9` `/1` `/5` facility points) and
  `.../Shortage/MedicallyUnderservedAreas_FS/MapServer/0`.
- HRSA Data Warehouse bulk download, for a perimeter-internal copy —
  [`data.hrsa.gov/DataDownload/DD_Files/BCD_HPSA_FCT_DET_PC.xlsx`](https://data.hrsa.gov/DataDownload/DD_Files/BCD_HPSA_FCT_DET_PC.xlsx)
  (19,690,390 bytes) and [`datawarehouse.hrsa.gov/data/datadownload.aspx`](https://datawarehouse.hrsa.gov/data/datadownload.aspx).
- Esri Federal User Community republication of the same register, **bound off as a comparison layer** —
  `https://services2.arcgis.com/FiaPA4ga0iQKduv3/arcgis/rest/services/Health_Professional_Shortage_Areas_in_Primary_Care_Designation_Boundaries/FeatureServer/0`
  (renamed; the previously-published path answers `Token Required` — **T14**).
- California Department of Finance county boundaries, via the state geoportal —
  `https://services.gis.ca.gov/arcgis/rest/services/Boundaries/CA_Counties/MapServer/0`.
- CDC/ATSDR Social Vulnerability Index 2022 — probed (§4 cmd 12) and **deliberately not bound**.
- Basemaps: keyless OpenStreetMap-derived vector styles from the `@strata/map-controls` catalog (VersaTiles OSM Gray light / OSM Gray Dark dark).

**Attribution, authored from the agency because `copyrightText` is empty on every bound layer (§4 cmd 11)**

> US Health Resources and Services Administration (HRSA), Bureau of Health Workforce, Division of Policy
> and Shortage Designation · California Department of Finance · OpenStreetMap contributors · ESA WorldCover 2021 · VersaTiles —
> each with "no warranty; screening use only."

**Reference used while building** — `recipes/COMPONENT-MANIFEST.md` (§2 layout nodes, §3 the widget
registry, §4 the connections matrix, §6 the structured theme, §10 the freestyle charter) ·
`recipes/README.md` ("Recipe anatomy — the contract") · `strata/docs/guide/app-design.md` ·
`strata/docs/how-to/find-and-verify-data.md` §2 (the seven-step probe) ·
`strata/docs/troubleshooting.md` · `.private/data_sources/data_sources_national.md`.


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
> (VersaTiles GL — style, tiles, glyphs and sprite on `tiles.versatiles.org`, `commercial-ok`). The map
> widget's legacy `controls` flags are now `mapControls`: the standard cluster, one resizable drawer at a
> time (edge grip, drag or arrow keys, 260–520 px), and Esc closes one layer per press — an open popup first,
> then the drawer, then the app's own steps (map-controls 1.0.3 stacking: drawer 40 < popup 42 < cluster 43;
> the status line at 50). The legacy block asked for `measure` and `sketch`; the shipped app has never
> enabled a tool, so `mapControls` names none. It keeps `scale: true`; the shipped app has never rendered a
> scale bar.
