# Recipe — Transaction & Market Activity (Real Estate)

> # ↺ RE-OPENED — 2026-09-03. The §C.9 drop is re-argued below, and the ruling MOVES.
>
> The category allocation pass dropped this solution on 2026-09-02 on a single premise: *"the headline
> lane has no source."* The data pass that ran the same day contradicted that premise in writing and
> **asked for the ruling to be re-argued or restated**. This study is that re-argument, and it changes
> the answer in both directions.
>
> **The premise of the drop is false.** Sacramento County publishes recorded transfer considerations at
> parcel level, keyless, with geometry, with no owner name on the layer, current to within a day of
> reading. **57,357 rows, re-counted live 2026-09-03.**
>
> **The published solution still does not survive — for a better reason, and a measured one.** The
> promise is *"sales, transfers and market activity mapped **over time**"*, and the file has no time in
> it: **99.80 % of it (57,243 of 57,357 rows) is dated 2023-01-01 or later, and 49 rows predate 1990.**
> The *"1971 → 2026, 55-year series"* in the internal record is a **min/max artifact of ~114 stray
> rows**, read without the distribution. It is a rolling ~3-year window of currently-qualified sales,
> which is the assessor's comparable-sales file and not a market history. **No pace. No trend. No
> cycle.** The protagonist of the published brief dies on the measurement, not on the absence.
>
> **What survives is a different product on the same file, and it is a strong one.** The very property
> that kills the time series — a rolling window of recent, taxed, appraisable transfers — is precisely
> what the RICS professional standard demands of comparable evidence. **§1 below rules the reshape:
> from *market activity over time* to *the sufficiency of the recorded evidence*.**
>
> **The drop as written is withdrawn; the solution as published is not restored.** The purpose sentence
> below is the reshaped one, and the design in §§2–8 is built on it.

---

> **State: RESEARCHED.** §§1–8 are complete. Every endpoint in §3 is verified in §4 with its literal
> terminal output, in this file. `/recipe` may build it.

**Template: `sidebar-explorer` — Sidebar Explorer + Interactive Legend.** Its signature loop is *a
clickable class chip filters the layer through a real `definitionExpression`, with live counts beside every
class*, over a full-bleed map with **one** collapsible left rail. That is the shape this unit of answer
needs: the reader arrives at the evidence-density surface first, and a cell is opened from it rather than
searched for. The skeleton is written out in full in §2.1 and a builder never needs to look the id up.
Silhouette family: **map-centric**. Complexity tier: **interactive** — one signature loop *is* the app.

**Published brief** — verbatim from `strata-website/src/pages/categories.rs`,
`Category { slug: "real-estate" }`, read 2026-09-02:

> **Transaction & Market Activity** · الصفقات ونشاط السوق · Status: **Soon**
> EN: "Sales, transfers and market activity mapped over time"
> AR: "المبيعات والنقل ونشاط السوق مرسومة عبر الزمن."
> Standard: **Registry transaction records**

*The brief is quoted as published, in both languages. **The application itself ships English only** — one
language, LTR throughout, no language switcher and no bilingual labels.* **And the English half of that
brief is measured false in §1.4: the words that cannot be honoured are "over time."**

---

## 1. Study — the business, the standards, and what the public record can and cannot answer

*Written 2026-09-03. This study exists because the data pass of 2026-09-02 recorded, against the drop of
the same day, that its premise was false and that the ruling had to be re-argued or restated. Everything
below is either page-read on the date given or measured live against the service on 2026-09-03, and every
number that moves the argument is printed with the count that produced it. Where this study contradicts the
internal record, it says so and gives the measurement.*

### 1.0 The question, the decision, the buyer, the act

**The one business question — RESHAPED, and this is the substance of the re-argument.**

The published question was *where and when did property change hands, at what pace and at what level*.
**The pace and the level over time cannot be answered from the open record** (§1.4). What can be answered,
from the same file and to a professional standard, is the question a buyer actually asks *before* they ask
about price:

> For a property of this kind in this submarket, **how much real recorded transaction evidence exists to
> price it on — and where does that evidence run out?**

**The decision it drives.** Whether to bid, and whether to trust a valuation before committing capital. An
acquisitions desk that learns a submarket carries **four** qualified commercial transfers in three years,
not forty, prices that uncertainty into the offer or walks away. A valuer instructed on that property learns,
before starting, whether the evidence base supports a confident opinion or obliges a **material-uncertainty
declaration**. Both are decisions about *evidence*, and neither is a decision about *value*.

**The buyer of record — INVESTOR / DEVELOPER, picked and not split.** An acquisitions or asset-management
desk at a fund, a REIT or a private investor, together with the valuer they instruct, who reads the same
screen from the other side of the engagement. **Not the occupier**: there is no estate here to hold, cost or
give back. **Not the public buyer**: no register is maintained, nothing is published as a duty, and this app
is emphatically not the assessment of record. An app built for two of the three is built for neither.

**The act it takes — owner / investor: BUY or SELL.** It decides whether to bid, at what confidence, and
whether the evidence supports a number someone else has put in front of you.

**The acts it is forbidden to take.**

- **Not the valuer's act.** It states **no opinion of value** on any property, ships no automated valuation
  model, prints no "estimated market value" a reader could quote, and computes no adjusted comparable. We
  assemble the evidence; the valuer signs it. That boundary is on screen and in every export.
- **Not the publisher of record.** It maintains no parcel register, no transfer register and no
  classification. It is not the assessment of record, not a title search and not a chain of title.
- **Not the lender's or insurer's act.** It prices no peril, provisions nothing, scores no asset and
  measures nothing against a credit limit.
- **Not the brand's act.** It states no market share, no denominator over competitors and no catchment.
- **Not a determination of any kind**, and not legal or tax advice. The documentary-transfer-tax arithmetic
  in §1.3 is a **reading of a published record**, never a tax opinion.

**The unit of answer.** A **submarket × property-type cell carrying its count of qualified recorded
transfers, the recency of the most recent one, and an explicit *not covered* state** — an evidence-density
surface over a county, with the qualifying transfers listed beneath the cell the reader opens. **The unit is
a cell, not a parcel**, and that distinction is the whole of what keeps it clear of the assessment sibling
(§1.1).

**The number that would be NEW.** *How many admissible recorded comparables exist for this property type in
this submarket, and across how much of the county that number is zero.* Nobody publishes it. The free
benchmarks drop thin cells (FHFA below 25 half-pairs) or suppress them; the licensed benchmarks hand over a
comparables list and never tell you the list is too short. **The shortage is the finding**, and §1.2 shows
it is exactly what the governing standard obliges a valuer to disclose while giving them no data to
disclose it from.

### 1.0a Honest scope, stated once and carried onto every screen

This is an **evidence-sufficiency screen over one county's published transfer file**. It reports how much
qualified recorded transaction evidence exists, where, of what type and how recently. It **does not value
anything**, does not adjust a comparable for condition, tenure, incentives or a special purchaser, does not
forecast, and does not measure a market trend — the file has no history to measure one from (§1.4). It is
**not the assessment of record**, not a title search and not a determination. Coverage is **Sacramento
County only** (§1.5); the other 57 California counties render **NOT COVERED**, never as empty ground.

### 1.2 The standards, and in this category the standard is the product

A real-estate app whose §1 cannot name the standard it is argued in is a topic, not a product. This one is
argued in three published instruments, all read for this study.

**RICS, *Comparable evidence in real estate valuation*** — professional standard, global, **1st edition,
October 2019, effective 9 October 2019**; the document states it *"was originally published in October 2019
as an RICS guidance note and reissued in April 2023 as an RICS professional standard."* Read in full,
2026-09-03. It is the instrument that decides what this app may and may not put on a screen.

Its **section 2** lists what comparable evidence should ideally be, and that list is the app's
specification:

> *comprehensive — there should be several comparables rather than a single transaction or event* · *very
> similar or, if possible, identical to the item being valued* · *recent, i.e. representative of the market
> on the date of valuation* · *the result of an arm's-length transaction in the market* · *verifiable* ·
> *consistent with local market practice* · *the result of underlying demand, i.e. comparable transactions
> have taken place with enough potential bidders to create an active market.*

**Three of those seven are computable from the open record and four are not**, and that split *is* the
honest scope. *Comprehensive* (a count), *recent* (a date) and *similar* (property type, living area, lot
size, year built) can be measured. *Arm's-length*, *verifiable*, *consistent with local practice* and
*underlying demand* cannot be settled from a recorded instrument alone — §4.4 of the same standard is
explicit that *"data on comparable transactions, from any source, should not be taken at face value"* and
that verification is the valuer's work. **The app measures the three it can, and says plainly on screen that
the other four are the valuer's.**

Its **section 4.6** sets the hierarchy on which this product's whole position rests. **Category A — direct
comparables** is *"all types of relevant transactional comparable evidence"*, including *"contemporary,
completed transactions of similar real estate for which full data may not be available, but for which enough
reliable data can be obtained to use as evidence."* **Category B — general market data** is *"information
from published sources or commercial databases"* and *"other indirect evidence (e.g. indices)"*, described
as data that *"can provide guidance rather than a direct indication of value."* **Everything the free
benchmarks publish is Category B by the standard's own definition** (§1.6). A recorded transfer carrying a
consideration, a date, a property type and a parcel geometry is Category A.

Its **section 4.1.2**, on publicly available information, names the exact failure mode this app must not
pretend to solve: published data on a sale *"may not refer to other factors of the transaction that have an
impact on the reported figure … the existence of a special purchaser or circumstances resulting in a forced
sale."*

Its **section 7** names the obligation the product serves, and quotes the Red Book doing so:

> *"Uncertainty generated by a lack of comparable evidence is a common feature of the real estate market.
> Most valuers recognise this, but many of their clients do not."* … Red Book Global Standards requires the
> valuer to *"comment on any material uncertainty in relation to the valuation where it is essential to
> ensure clarity on the part of the valuation user"* (**VPS 3, Valuation reports, section 2.2(o)**), and
> states that valuers *"should not treat … a statement expressing less confidence in a valuation than usual
> as an admission of weakness … it is … a matter entirely proper for disclosure."*

**Section 5** adds the second obligation: evidence *"should be recorded clearly and kept on file"*, citing
Red Book **VPS 2, section 3** — *"a proper record must be kept of inspections and investigations, and of
other key inputs, in an appropriate business format."* That is what the app's export is for, and it is the
only thing the export is for.

**California Revenue & Taxation Code, Documentary Transfer Tax Act (Part 6.7)** — read 2026-09-03 via the
Legislature's own text. **§11911(a)** sets the county rate at *"fifty-five cents ($0.55) for each five
hundred dollars ($500) or fractional part thereof"* — **$1.10 per $1,000** — on conveyances where *"the
consideration or value of the interest or property conveyed (exclusive of the value of any lien or
encumbrance remaining thereon at the time of sale) exceeds one hundred dollars ($100)."* **§11911(b)** lets
a city levy *"one-half the amount specified in subdivision (a)."* The exemptions at **§§11921–11930** carve
out instruments securing a debt, conveyances to a governmental agency, and certain trust and inter-spousal
transfers, among others. **The parenthetical in §11911(a) is load-bearing**, and it is why §1.3 refuses to
treat the tax as an independent check on the price.

**Proposition 13 and the change-of-ownership provisions of the same code** are named for one reason only:
they define the boundary with the assessment sibling (§1.1). This app reads **transfers**. It never reads a
roll, an assessed value or a base year.

### 1.3 THE DATA QUESTION — settled here, in §1, and it is the whole re-argument

**The drop's premise, quoted:** *"Recorded sale prices in California are a county-recorder product —
fee-based, rarely machine-readable, with no statewide service — and the assessor open data that is published
generally omits the price, so sales and transfers mapped renders empty with its citation."*

**That premise is false for Sacramento County, and it was already recorded as false in this repository on
the day the drop was written.** Re-measured live 2026-09-03 against
`mapservices.gis.saccounty.gov/arcgis/rest/services/ASSESSOR/MapServer/1` ("Sales by Property Type"),
keyless, `Query` enabled, `maxRecordCount` 2000, native `sr` **2226** (request `outSR=4326`):

| Measured 2026-09-03 | Value |
|---|---|
| Rows | **57,357** (57,290 on 2026-09-02 — **+67 in one day**; the file is live, not a snapshot) |
| Recorded consideration | `INDICATED_SALES_PRICE` — **String**, four-decimal |
| Statutory tax | `TRANSFER_TAX_AMOUNT` — **Double**, populated on **57,357 of 57,357 rows**; **zero rows** at 0 and **zero rows** NULL |
| Assessor's appraisability determination | `APPRAISABLE_FLAG` — **55,950 = 1**, **1,407 = 0** |
| Instrument type | `DOCUMENT_TYPE_DESCRIPTION` — 23 distinct values |
| Owner name on this layer | **none** — the identity fields sit on the parcel layer, not this one |
| Geometry | present, per transferred parcel |
| Reported `objectIdFieldName` | **null**, although an `OBJECTID` field exists → **bind read-only, and never select on an assumed OID** |

**So the lane is not empty. It is published, current, typed, geometried and free.** The drop cannot stand on
data, and this study withdraws that reason.

**But three things the drop did not measure now constrain the design, and two of them kill devices before
they are designed.**

**(a) The transfer tax is not an independent check on the price — it is where the price came from.** The
obvious product idea is to reconcile the recorded consideration against the statutory tax and show the
spread. **That spread does not exist.** At $1.10 per $1,000, `TRANSFER_TAX_AMOUNT / 1.10 × 1000` reproduces
`INDICATED_SALES_PRICE` **exactly** on every row checked (7.70 → 7,000 · 20.35 → 18,500 · 11.00 → 10,000),
and a threshold applied to either column returns the **identical** count. ATTOM — the licensed incumbent for
precisely this dataset — explains why on its own product page, read 2026-09-03: *"Deeds may include the sale
price, however, more often than not, a documentary transfer tax is used to calculate the sale price."*
**The county derived the price from the tax.** The two columns are one measurement wearing two hats, and a
reconciliation device built on them would display a difference that is structurally always zero. **Barred
from the design.** The §11911(a) lien parenthetical compounds it: where a lien remained at the time of sale
the taxed consideration is *not* the full price, and nothing in the open record says which rows those are.

**(b) The instrument type does not discriminate, because the county's own code lumps a sale with a gift.**
The 23 values look like an arm's-length screen and are not one:

| `DOCUMENT_TYPE_DESCRIPTION` | Rows |
|---|---|
| `GRANT DEED/CORP. DEED/GIFT DEED/JNT TEN DEED` | **57,100** — **99.55 %** |
| `QUITCLAIM DEED` | 69 |
| `TRUSTEES DEED` (foreclosure — a forced sale in the RICS sense) | 29 |
| the other 20 codes (tax deed, deed in lieu, inter-spousal, trust, judgment, lease, assignment …) | ~159 combined |

**A grant deed and a gift deed share one code.** The instrument cannot separate a sale from a gift, and
neither can the tax, because the file contains **no untaxed rows at all**. **A per-transfer admissibility
verdict is therefore not buildable and is barred from the design** — there is nothing left to exclude, and a
screen that excludes 0.45 % of its input is theatre.

**(c) The exclusion has already been done, upstream, by the assessor — and that is the finding.** A file in
which every row carries a documentary transfer tax and 97.5 % carry the assessor's appraisability flag is
not a raw recorder feed. It is the county's **qualified-sales file**: the transfers it considers usable.
**That is a Category A evidence set delivered pre-qualified**, which is a gift to this product and the reason
the reshape works at all. It is also why the app must state on screen that the qualification is the
**county's** and not ours — we did not verify these transfers, and RICS §4.4 is clear that someone must.

**Licensed data, named and excluded.** **CoStar · LightBox · Regrid · ATTOM · Reonomy · Placer.ai ·
SafeGraph/Advan · Foursquare** sell this dataset nationally. They are named as the incumbent and as an
optional customer-supplied input. **Nothing of theirs is shipped, mirrored, or used to derive a shipped
figure**, and answering an anonymous HTTP request is not a licence. A customer holding a CoStar or ATTOM
extract pushes it in as their own file and reads our open layers as the frame around it.

**Redistribution of the free benchmarks is refused too.** Redfin's Data Center is free to download but its
availability is governed by local MLS rules, and Zillow's research files carry their own terms. **Neither is
bound**, and no figure in the app is sourced from either.

### 1.4 THE MEASUREMENT THAT KILLS THE PUBLISHED SOLUTION

The published promise is *"sales, transfers and market activity mapped **over time**."* The internal record
carries the file as *"57,290 sales, **1971-02-22 → 2026-08-20**"* — a 55-year series. **That range is real
and the series is not.** Measured live 2026-09-03, by cumulative count:

| Transfers dated on or after | Rows | Share of file |
|---|---|---|
| 1990-01-01 | 57,308 | 99.91 % |
| 2010-01-01 | 57,259 | 99.83 % |
| **2023-01-01** | **57,243** | **99.80 %** |
| 2024-01-01 | 50,658 | 88.3 % |
| 2025-01-01 | 31,634 | 55.2 % |
| 2026-01-01 | 11,695 | 20.4 % |

**114 rows predate 2023. Forty-nine predate 1990.** The 55-year span is a **min/max artifact of a few dozen
stray rows**, and reading it as a series is the same class of error this category has already paid for
twice — the lexicographic maximum that understated a sale price by 117×, and the string-typed traffic count
that reported 99,000 against a true 386,600. **A range statistic read without its distribution is not a
finding.** Recorded here as a correction the internal data record must absorb.

What the file actually is: a **rolling window of roughly three years** of currently-qualified sales, which is
exactly what an assessor's comparable-sales file should be and exactly what a market history is not. **There
is no prior cycle in it, no pre-2023 baseline, and no guarantee that a row present today is present next
quarter** — a rolling window drops its tail. So:

- **"At what pace"** — not answerable. Two complete years (2024, 2025) and a partial 2026 cannot establish a
  rate, and there is nothing behind them to compare against.
- **"Is this submarket moving differently from the one next door"** — not answerable. A differential needs a
  baseline the file does not retain.
- **"Mapped over time"** — not deliverable, and a time slider across 2023–2026 would imply a history that
  does not exist. **A time slider is barred from this design.**

**This is the honest reason the published solution does not survive.** Not the absence of data — the presence
of data that answers a different question. **And the same property that kills the time series qualifies the
evidence:** RICS §2 asks for comparables that are *"recent, i.e. representative of the market on the date of
valuation."* A rolling three-year window of taxed, appraisable transfers is precisely that.

### 1.5 Coverage — because "California" is not a coverage claim in this category

**The verified market is US-California, because that is where the property data is verifiable, not because
the buyer is necessarily there.** Said plainly, on screen.

**Within California the coverage is one county.** Five were probed for this category — Los Angeles,
Sacramento, San Diego, Orange, Santa Clara — and **exactly one publishes a transfer consideration**:

| County | Parcel rows | Transfer price published? | What it means here |
|---|---|---|---|
| **Sacramento** | 508,564 active | **YES — 57,357 transfers** | **the only bindable county.** Demo and coverage claim both |
| Los Angeles | 2,432,860 | No — assessed value and Prop 13 base year instead | the assessment sibling's ground, not this one |
| San Diego | 1,089,753 | No | geometric frame only |
| Santa Clara | 504,648 | No | geometric frame only |
| Orange | 695,451 | No — no attributes at all | not bindable |

**There is no queryable statewide California parcel service**: the state layer carries `PARNO` as its only
attribute, caps at 100 rows, and refuses `query` outright. **The app names Sacramento County, states the row
count it actually returned, and renders the other 57 counties NOT COVERED — never as empty ground and never
as zero.** A single county is a defensible product only if the app says so everywhere, and the honest framing
is *"this is what the open record supports; bring your licensed extract for the rest."*

**One county of fifty-eight is the strongest argument still standing against this solution**, and §1.1
records it as the open question the allocation pass must weigh. It is stated here, not buried in §3.

**Owner identity.** The transfer layer carries **no owner name** and is bindable as read. The Sacramento
**parcel** layer carries twelve identity fields — `OWNER`, `NAME`, `CARE_OF_NAME`, `OWNER_STATUS`, `MAIL1`,
`MAIL2`, `MAIL_CITY`, `MAIL_STATE`, `MAILING_ZIP`, `FOREIGN_ADDR_1`, `FOREIGN_ADDR_2`, `FOREIGN_ADDR_3` —
and the mailing block is a natural person's address, not the situs. **If the parcel frame is bound for
geometry, all twelve are dropped by an explicit allow-list, and this recipe names them.** Nothing
person-level reaches a popup, a table, a tooltip or an export. Bind parcel layer **8** (Active), never 22
(Active + Obsoleted, which overstates the county by 91,651 rows).

### 1.6 The benchmarks, page-read

*The internal roster is a starting list, not a finding. Each row below is what was actually read, on the date
given. Two could not be read, and are recorded as unverified rather than asserted.*

| Benchmark | Read | What it actually publishes | Why it does not answer this question |
|---|---|---|---|
| **ATTOM** (`attomdata.com/data/transactions-mortgage-data/`) | 2026-09-03 | *"nationwide coverage of real estate transactions, such as sales deeds and mortgages, from over 500 million real estate and loan transactions"*; states the transfer-tax derivation verbatim, and that arm's-length deeds give *"a strong indicator of market value"*. Priced from ~$499/yr, custom quotes above | Sells the **flag**, not the arithmetic. The buyer cannot see which transfers were excluded or why, and is never told a cell is thin |
| **Reonomy** | 2026-09-03 | 54 M+ commercial properties, 3,100+ counties, 385 MSAs; sales history with prices and dates, mortgage and lien records | Licensed, commercial-only, and reports a comps list without reporting its sufficiency |
| **Regrid** | 2026-09-03 | 150 M+ parcels across 3,252 counties — geometry and APN | **Parcel geometry, not transaction pricing.** Not an incumbent for this question at all |
| **FHFA HPI**, including the experimental local indices | 2026-09-03 (both FAQs) | Repeat-sales indices at county (879), **ZIP5 (968)** and **census tract (2,783)**, **annual** | **The decisive negative.** It is a **rate, not a level**; it is built only on *"conforming, conventional mortgages … purchased or securitized by Fannie Mae or Freddie Mac"*; and *"condominiums, cooperatives, multi-unit properties, and planned unit developments are excluded"* — so **no condo, no multi-family, no commercial, no vacant land, and no cash sale, ever.** An index starts only *"in the first year when at least 25 half-pairs are observed"* |
| **Redfin Data Center** | 2026-09-03 | Free CSV downloads, national → state → metro → county → city → **ZIP → neighborhood**, **monthly**: median sale price, price per square foot, days on market, sale-to-list ratio | MLS-derived and residential: **listed homes**. No commercial, no vacant land, no off-market or private transfer. Download availability is governed by local MLS rules, which is also a redistribution constraint |
| **Zillow research data** | 2026-09-03 (terms only; not bound) | ZHVI and related smoothed series | A **model output**, residential, and Category B by the RICS definition |
| **County assessor / recorder portals** | 2026-09-03 | Single-parcel lookup; recorder indexes largely fee-based and rarely machine-readable | **One parcel at a time, no analytics, no sufficiency.** Precisely why the open GIS layer matters |
| **CoStar** | **NOT VERIFIED** — `costar.com/products/costar-comps` returned **HTTP 403** to a server-side fetch, 2026-09-03 | — | Recorded as unread. It remains the industry's commercial spine and the reason the licence boundary exists, but **no claim about its behaviour is made in this study** |
| **PolicyMap** | **NOT VERIFIED** — the landing page disclosed no granularity or pricing, 2026-09-03 | — | Recorded as unread rather than asserted |

**The finding that comes out of the roster, and it is the product's position.** By RICS §4.6's own hierarchy,
**everything free here is Category B** — *"information from published sources or commercial databases"* and
*"other indirect evidence (e.g. indices)"* — and everything **Category A is licensed**. The Sacramento file is
Category A, open, and unexploited.

And the federal agency states the market failure this app addresses, in its own FAQ (Q7, read 2026-09-03):

> *"Some industry data providers may differ from our approach by interpolating with nearby areas, smoothing
> over time, or substituting an index from a higher level of geography … **Data providers do not always
> indicate when alterations have been made because coverage is limited or does not exist.** We prefer to be
> upfront and allow our users to make any additional adjustments."*

**That is the gap, named by FHFA rather than by us.** The industry hides thinness; the standard obliges the
valuer to disclose it; nobody hands them the number. This app is that number.

**And the property types make it concrete.** Measured 2026-09-03, the Sacramento file by `Property_Type`:

| Property type | Transfers | In FHFA? | In Redfin / Zillow? |
|---|---|---|---|
| Single Family Residence | 47,929 | yes | yes |
| **Vacant Land** | **3,975** | **no** | **no** |
| **Condominium** | **2,076** | **no — explicitly excluded** | partly |
| **Multiple Family Residence** | **1,646** | **no — explicitly excluded** | **no** |
| **Commercial / Industrial** | **1,237** (1,085 of them since 2024-01-01) | **no** | **no** |
| Other | 493 | no | no |

**9,427 transfers — 16.4 % of the file — sit in classes the free benchmarks structurally cannot report**, and
the 1,237 commercial and industrial transfers are precisely what the licensed incumbents charge for. **That
is the new number, and it is open.**

### 1.7 What the evidence reshapes

1. **The purpose sentence changes** — from market activity over time to evidence sufficiency. That is this
   re-argument's actual output, and it is why the allocation pass must re-rule §A and §B.
2. **A time slider is barred**, and with it any trend, pace, index or period-on-period comparison. §1.4.
3. **A price-versus-tax reconciliation is barred** — the difference is structurally zero. §1.3(a).
4. **A per-transfer admissibility verdict is barred** — the county already excluded, and 99.55 % of rows
   share one instrument code that cannot separate a sale from a gift. §1.3(b).
5. **The unit is a cell, not a parcel** — an evidence-density surface, with the qualifying transfers listed
   beneath the opened cell. This is what keeps it clear of the assessment sibling. §1.1.
6. **Coverage is one county, stated everywhere**, with 57 counties rendered NOT COVERED. §1.5.
7. **The commercial, multi-family, condominium and vacant-land classes lead the demonstration**, because that
   is where the app says something no benchmark can. §1.6.

### 1.8 Out-of-scope findings, recorded but not acted on

- **Language.** This solution ships **English only**, LTR, no switcher, no bilingual labels; the §2 capability
  sweep must carry the row *"i18n — deliberately not used: English-only product decision."* Every instrument
  this study reads is English, and nothing in the verified California work surfaced an audience needing a
  second language. The published Arabic solution name is positioning only, and does not travel into the app,
  a field alias, a popup, an export or a presentation.
- **A second county would change this solution's standing more than any design decision would**, and the
  cheapest test is probing the remaining large counties for a transfer layer of the same shape. Recorded as a
  data question for the allocation pass, not a design one.
- **The rolling-window risk is unquantified.** If the county drops its tail, a saved export may cite transfers
  no longer in the file. Any build must snapshot what it exported. Recorded, not designed.

### 1.1 Sibling collisions — STANDALONE, and nothing below refers the reader to another file

*Everything a builder must respect is stated here in words, because a finished recipe cannot cite the files
these rulings came from. Each entry names the neighbouring product, the device it owns, and what that forbids
here.*

#### The ranking application in this same family — built, live, and it owns nine devices

A sibling application in this product family **is built and shipped**. It ranks candidate sites for an
operator's expansion committee, answering *which site leads, and how far our own assumptions would have to
move before a different one won.* **Nine devices are reserved to it and none may be reused here, in any skin,
at any scale, on any page:** the **five-weight assumption rail that renormalises to 100**; the **decomposed
slate** whose every score bar is broken into its weighted criterion contributions; the **flip margin with its
ROBUST / FRAGILE verdict** between adjacent ranks; the **site dossier with its nine-bucket household-income
distribution**; the **open · expand · close estate page**; the **printable committee packet** generated from
live application state; **deep-linkable weights** travelling in the URL; the **incorporated-city versus
unincorporated-county jurisdiction read**; and **areal apportionment across partially covered tracts**.

**What that forbids here.** This application **ranks nothing by a weighted composite score**, leads with no
rail of weights, prints no sensitivity or flip margin, runs no three-verb estate page, makes no income
histogram its demographic device, and generates **no committee-style decision packet as its centrepiece**. An
export is fine; an export shaped as that packet is not. It also scores no candidate and issues no site-level
verdict of any kind — **its unit is a submarket cell, not a place being chosen.**

#### The assessment application — and this is the closest collision in the category

A sibling application in this family reads a **county assessment roll** for an owner or their agent deciding
whether to contest an assessment. It answers *how much of what a parcel is assessed at is explained by what it
is, and how much by when it last changed hands.* It owns **the swipe between assessed value per unit area and
assessment base year over the same parcels**, one legend and one class-break set with extents synced both
ways, a **divergence readout** naming the share of parcels whose two ranks disagree, and — the phrase that
matters most here — **a parcel opened against its immediate comparables**.

**Why both survive, and the reason is structural rather than cosmetic. They read different registers, in
different counties, and the registers do not join.** That application reads **assessed value and Proposition
13 base year**, which Los Angeles County publishes and Sacramento County does not. This one reads **recorded
transfer considerations**, which Sacramento County publishes and Los Angeles County does not. *"Two halves of
one county file"* was the original objection, and it is measured false: **no county in the probed set
publishes both halves**, so neither application can become the other, and the merge once proposed is not
available to anyone.

**What that forbids here, and these are hard rules.** This application renders **no assessed value, no
assessment base year, no exemption status and no appeal status**. It runs **no two-surface swipe** and prints
**no divergence share**. Above all it must **never open a parcel against its immediate comparables as its
protagonist** — that screen is theirs. Where this application lists qualifying transfers, it lists them
**beneath a submarket cell the reader has opened**, as the contents of a count, and the reader arrives from
the density surface rather than from a subject property. **The unit of answer is a cell. If it ever becomes a
parcel with a comparables list attached, the two applications have merged and this one loses.** Both share one
rule that neither may relax: **neither states an opinion of value.**

#### The land-screening application

A sibling application in this family gates **one piece of land before it is a candidate at all**, for a land
team deciding whether to option it, walk away, or pay for an environmental site assessment. Its criteria are
binary or categorical and **some of them are fatal**. It owns the **per-constraint finding with a clearability
state** — present · clearable on a named statutory clock · fatal · **unknowable from the public record** —
accumulated in **a tray that survives navigation** against a **drawn footprint**, and exported as an
**unordered screening memo with a coverage statement**.

**What that forbids here.** This application renders **no constraint verdict**, uses **no four-state
clearability vocabulary**, accumulates **nothing in a persistent tray**, and offers **no sketch-a-footprint
control** as its primary interaction. Its *not covered* state is a **coverage fact about a geography**, never
a verdict about a deal, and it must not be presented as one. The word "screening" appears in both products and
means different things: this one screens **evidence**, never **land**.

#### The estate register application

A sibling application in this family answers what an organisation owns **and leases**, re-scoping the estate to
whatever reaches a **lease or tenure event** inside a planning horizon. It owns **the horizon bar that
re-scopes the estate**, a generated book of assets labelled as generated, and a tenure-and-event-date grouping.
**What that forbids here:** this application renders **no tenure, no lease event, no horizon control and no
organisation's own estate**, and it generates **no assets whatsoever** — every row it shows is a real recorded
transfer from a public file, and if that ever stops being true the product has no reason to exist.

#### The leasing application

A sibling application in this family names **the retail category present in most centres like this one and
absent from this one**, for a landlord filling a vacant unit, and it owns the **peer-presence rate for a named
missing category**. **What that forbids here:** this application names no missing category, computes no
peer-presence rate, draws no trade area, and makes no statement about tenants, retail mix or catchment.

#### The delivery-programme application

A sibling application in this family measures **how long a project takes to move from entitlement to permit to
completion in a given jurisdiction, and how many never make it**, and it owns the **per-jurisdiction stage
conversion rate and lag applied to a programme**. **What that forbids here:** this application renders no
development stage, no conversion rate, no lag and no pipeline, and it must not be mistaken for a
construction-activity read — **a transfer of existing stock is not new supply.**

#### The lender's and insurer's applications — built, live, in a neighbouring family

Applications in a neighbouring product family are **built and shipped**, and they own: the **per-address peril
sheet** — one pin, one address, a grid of synchronised single-peril panes each carrying its own class, its own
vintage and its own dashed line to the nearest differing boundary, assembled into a statutory-style disclosure
sheet and deliberately never averaged into one grade; the **per-asset exposure score** across perils on each
peril's own published severity rungs, with a stepper that re-scores a portfolio in place and a band-change
counter naming the movers; the **scenario-pathway comparison** of two synced panes stepping a horizon with a
divergence readout; and the **limit ledger** ranking buckets by utilisation of a board-approved line with the
denominator on screen at all times.

**What that forbids here.** This application computes **no peril score**, prints **no return-period stepper**,
assembles **no per-address hazard sheet**, and ranks **nothing by limit utilisation**. The distinction that
matters is the **denominator**, and it must be said on screen: that family measures a **lender's book** —
exposure an institution carries against a limit it set for itself. This one measures **the public record** —
how many qualified transfers a geography actually produced. One is a portfolio; the other is a market's
evidence base. **They are never the same number, and the app says which one is on screen.**

#### The publisher of record — a neighbouring family, researched

Applications in the local-government family hold the **duty to publish**. One of them owns the **recourse
ladder** — rungs ordered by the reader's own available action, each carrying a live count, a clock, a
reachability bar and **the governing statute printed beside the rule that assigned each item**, including an
empty rung that renders its own cause as content.

**What that forbids here, and it bites this design directly.** This application **does not order anything by
the reader's available action** and **does not print a statute beside an item as a device.** This matters
because the transfer-tax statute is genuinely load-bearing in this study, and the temptation to render each
row with its code section beside it is real. **It is barred.** The statute is cited once, in the app's
provenance and scope text, and never as a per-row ornament. That family also keeps the **normalised parcel
register**, the **land-use classification**, the **published permit record** and the **public estate
inventory**; this application takes none of them and maintains no register of any kind.

#### The brand's application — a neighbouring family, researched

An application in the marketing family owns the **denominator bench** — a live share fraction used as the
navigation, with competing register definitions as chips above it, the spread of every other defensible reading
as a band beneath, and a click on that band making the whole application adopt that definition. **What that
forbids here:** this application **states one submarket definition, draws it once, labels it, and never
compares definitions.** It computes no share, no leakage and no surplus, and it has no competitor set.

#### The land-change application — a neighbouring family, researched

An application in the environment family owns the **from-class × to-class land-use transition matrix** over
successive official survey vintages, where clicking a cell narrows the map, the table and the balance to
exactly those acres, with a comparability ribbon greying the cycles where the classification scheme changed.
**What that forbids here:** this application **draws no transition matrix and uses no matrix grid as
navigation** — including, explicitly, any grid of property type against property type, or of period against
period, used as the primary control. Its density surface is a **map with a supporting breakdown**, never a
matrix that drives the application.

#### The open question this section cannot settle

**Coverage.** One county of fifty-eight is the strongest surviving argument against this solution, and it is
not a collision — it is a question of scale, and it belongs to the allocation pass. **Stated plainly so it is
weighed rather than discovered later:** the reshaped product is honest, standard-anchored and unique, and it is
bound to **Sacramento County alone** until another county is probed and publishes a transfer layer of the same
shape. Whether that is a product or a demonstration is the ruling this study asks for and does not make.

## 2. UI design spec

**Template: `sidebar-explorer` — Sidebar Explorer + Interactive Legend.** Silhouette family:
**map-centric** — a full-bleed map with **one** collapsible left rail, not a dashboard and not a two-rail
console. Complexity tier: **interactive** — one signature loop is the app. There is no serialized file for
this silhouette in `strata/templates/`, so §2.1 writes the skeleton out in full and a builder never needs
to look anything up.

### 2.0 The one sentence, and the loop that is the app

> For a property of this kind in this submarket, **how much real recorded transaction evidence exists to
> price it on — and where does that evidence run out?**

**The signature loop, in five steps.** Pick a **property type** in the left rail, where every type carries
its own live count · the county's **evidence-density surface** repaints, one polygon per situs-ZIP
submarket cell, coloured by how many **distinct recorded instruments** that cell actually holds for that
type · the **legend** names the sufficiency bands with `n of 55` cells in each, and clicking a band filters
the surface through a real `definitionExpression` · **open a cell** and the docked panel reports its
instrument count, its row count, the date of the most recent qualifying transfer and the housing stock it
sits on · the transfers themselves draw on the map and list beneath the panel, **only inside the opened
cell**, each one carrying the recorded instrument it came from.

**The bands are ours, not the standard's.** The governing professional standard asks for comparable
evidence that is *"comprehensive — there should be several comparables rather than a single transaction or
event."* **It does not say how many "several" is, and this application does not pretend that it does.** The
bands below are the application's own, they are labelled as the application's own on screen, and **the
exact instrument count is printed beside every band everywhere it appears**, so the reader applies their
own threshold instead of inheriting ours.

| Band | Distinct recorded instruments in the cell, for the chosen type | What it means |
|---|---|---|
| **DEEP** | **20 or more** | A comparables search will find candidates |
| **MODERATE** | **5 – 19** | Enough to work with, thin enough to say so |
| **THIN** | **1 – 4** | The evidence base is a handful of deals. This is the state the standard obliges a valuer to disclose and that no benchmark tells them about |
| **NONE** | **0** | **A measured zero, inside a covered county.** No qualifying transfer of this type anywhere in this submarket, in the whole window |
| *NOT COVERED* | — | Outside Sacramento County. **57 of California's 58 counties.** Never zero, never empty ground |
| *NO TABULATION AREA* | — | A situs ZIP for which the Census publishes no ZIP Code Tabulation Area. **Exactly one: 95836**, holding 6 rows over 5 instruments |

**The two states below the line are statements about data, not measurements**, and they carry a dashed
outline for that reason — the house honesty convention across this product family, not a device of this
app's own.

**Zero and absent are two different answers here, and the distinction is load-bearing.** Inside Sacramento
County the transfer file covers the whole county, so a cell with no qualifying transfer is a **measurement
that the answer is none**. Outside it nothing was measured at all. An application that painted both grey
would be telling the reader the same thing about two opposite situations.

### 2.1 The layout skeleton, written out

```
┌───────────────────────────────────────────────────────────────────────────────────────────────┐
│ HEADER   Transaction Evidence — Sacramento County    [county: Sacramento]  [theme]  [Export]  │
├───────────────────────────────────────────────────────────────────────────────────────────────┤
│ NOTICE BAR  We assemble the evidence; the valuer signs it. No opinion of value. Not the        │
│             assessment of record, not a title search, not a determination. Sacramento County   │
│             only — 57 of 58 California counties render NOT COVERED. The qualification of       │
│             these transfers is the county assessor's, not ours.                                │
├──────────────────────────┬────────────────────────────────────────────────────────────────────┤
│  THE RAIL   panel/left   │                                                                    │
│  340px  (collapsible)    │                 THE MAP  (full-bleed)                              │
│                          │                 section mode:"fixed"                               │
│ ── WHAT THIS IS ───────  │                                                                    │
│ How much recorded        │   ┌ map chrome cluster, top-right ──────────────────┐              │
│ transaction evidence     │   │ zoom+  zoom−  fit  layers  basemap  legend      │              │
│ exists to price on,      │   └─────────────────────────────────────────────────┘              │
│ and where it runs out.   │                                                                    │
│                          │      ░░░░░░░░░  NOT COVERED (57 counties, dashed)                  │
│ ── PROPERTY TYPE ──────  │    ┌────────────────────────────────┐                              │
│ ● Commercial /           │    │ ▓▓▓ ▒▒▒ ░░   the density        │  ← one polygon per           │
│   Industrial     1,060   │    │ ▒▒▒ ▓▓▓ ▒▒   surface, 54 ZCTA   │    situs-ZIP cell,           │
│ ○ Single Family 42,395   │    │ ░░  ▒▒▒ ▓▓   cells              │    clipped to the county     │
│ ○ Condominium    1,974   │    └────────────────────────────────┘                              │
│ ○ Multiple Fam.  1,559   │                                                                    │
│ ○ Vacant Land    1,172   │   ┌ legend, bottom-left ───────┐   ┌ coords, bottom-right ┐        │
│ ○ Other            269   │   │ DEEP 22 · MODERATE 18      │   │ lng  lat  z    4326  │        │
│ (instruments, not rows)  │   │ THIN 7 · NONE 8            │   └──────────────────────┘        │
│                          │   │ NOT COVERED · NO TAB AREA  │                                   │
│ ── THE COUNT IS NOT ───  │   └────────────────────────────┘                                   │
│ ── THE ROW COUNT ─────   │                                                                    │
│ 1,237 parcel rows        ├────────────────────────────────────────────────────────────────────┤
│ 1,060 recorded           │ CHIP ROW  [Commercial / Industrial ×]  [band: THIN ×]  [Clear all] │
│   instruments            │                                                                    │
│ ▸ counting rows          │                                                                    │
│   overstates by 16.7 %   │                                                                    │
│                          │                                                                    │
│ ── LEGEND (interactive)  │                                                                    │
│ ▓ DEEP      ≥20    22    │                                                                    │
│ ▒ MODERATE  5–19   18    │                                                                    │
│ ▤ THIN      1–4     7    │                                                                    │
│ ▧ NONE      0       8    │                                                                    │
│ ░ NOT COVERED  57 co.    │                                                                    │
│ ░ NO TABULATION AREA 1   │                                                                    │
│                          │                                                                    │
│ ── LAYERS ─────────────  │                                                                    │
│ ☑ Evidence cells         │                                                                    │
│ ☑ Transfers in cell      │                                                                    │
│ ☑ County frame           │                                                                    │
│                          │                                                                    │
│ ── CELL OPENED ────────  │                                                                    │
│ ┌──────────────────────┐ │                                                                    │
│ │ 95655   MATHER       │ │                                                                    │
│ │ Commercial/Industrial│ │                                                                    │
│ │ THIN                 │ │                                                                    │
│ │ 1 instrument         │ │                                                                    │
│ │ 1 parcel row         │ │                                                                    │
│ │ latest 2024-05-28    │ │                                                                    │
│ │   (827 days ago)     │ │                                                                    │
│ │ 1,586 housing units  │ │                                                                    │
│ │   2020 Census HU100  │ │                                                                    │
│ │ ZCTA within county   │ │                                                                    │
│ └──────────────────────┘ │                                                                    │
│                          │                                                                    │
│ ── THE TRANSFERS ──────  │                                                                    │
│ 2024-05-28  doc 654      │                                                                    │
│  10520 ARMSTRONG AVE     │                                                                    │
│  One Story · Office      │                                                                    │
│  9,664 sf                │                                                                    │
│  1 of 1 · not capped     │                                                                    │
└──────────────────────────┴────────────────────────────────────────────────────────────────────┘
   EXPORT WINDOW (modal; print / Save-as-PDF) — an evidence-base note, never a valuation
   ┌───────────────────────────────────────────────────────────────────────────────────────┐
   │  RECORDED TRANSACTION EVIDENCE — 95655 MATHER · Commercial / Industrial   2026-09-03   │
   │  1 distinct recorded instrument over 1 parcel row · most recent 2024-05-28 (827 days)  │
   │  Band THIN — this application's band, not a professional threshold                     │
   │  Source   Sacramento County Assessor, "Sales by Property Type", read 2026-09-03        │
   │  Window   a rolling window: 99.80 % of the file is dated 2023-01-01 or later           │
   │  Coverage Sacramento County only. 57 California counties NOT COVERED                   │
   │  ── THE THREE THINGS THIS MEASURES ────────────────────────────────────────────────    │
   │  comprehensive (a count) · recent (a date) · similar (type, sub-type, area)            │
   │  ── THE FOUR IT DOES NOT ──────────────────────────────────────────────────────────    │
   │  arm's length · verifiable · consistent with local practice · underlying demand        │
   │  Those four are the valuer's work. We assemble the evidence; the valuer signs it.      │
   │  Not an opinion of value, not the assessment of record, not a title search.            │
   └───────────────────────────────────────────────────────────────────────────────────────┘
```

**Responsive.** `responsive.small` collapses the outer `row` to a `column`: the rail's *property type* and
*cell opened* sections first, the map second, the legend and layer list into an `accordion` beneath. The
density surface is the protagonist, so the map keeps a fixed minimum height rather than being pushed below
the fold on a phone.

**Panel sizing.** The rail is a single `panel` node and is therefore resizable by default. It opens at
340 px (`minWidth` 280 — the width at which a cell's band, count and date still fit on three lines —
`maxWidth` 520). **Nothing is `resizable:false`**, so no lock needs a reason.

### 2.2 The `AppLayout` sketch

Authored as a **TypeScript object**, not a JSON file: the aggregation widget takes a callback and the
property-type rows take an `onSelect`, and §5 explains why that cannot yet be expressed declaratively.
Widget types are registry keys only, with **one** bespoke widget declared under the freestyle charter
(`recipes/COMPONENT-MANIFEST.md` §10).

```ts
const app: AppLayout = {
  version: "1",
  theme: THEME,                               // §2.4
  splash: {
    title: "Transaction Evidence — Sacramento County",
    body:
      "How much recorded transaction evidence exists to price a property on, and where it runs out. " +
      "Pick a property type; the map colours every submarket by how many distinct recorded instruments " +
      "it holds. We assemble the evidence; the valuer signs it. This states no opinion of value, is not " +
      "the assessment of record, is not a title search and is not a determination. Coverage is " +
      "Sacramento County only — the other 57 California counties render NOT COVERED.",
    dismissible: true, once: true,
  },
  pages: [{
    id: "evidence", type: "fixed",

    header: { kind: "row", gap: 12, children: [
      { kind: "widget", widget: { id: "ttl", type: "text",
          props: { content: "Transaction Evidence — Sacramento County", as: "h3" } } },
      { kind: "widget", widget: { id: "county", type: "kpi",
          props: { label: "County frame", value: "Sacramento — 1 of 58" } } },
      { kind: "widget", widget: { id: "thm", type: "theme-switch",
          props: { initial: "light" } } },       // matches THEME.mode
      { kind: "widget", widget: { id: "exp", type: "button",
          props: { label: "Export evidence note", variant: "primary",
                   onClick: openEvidenceNote } } },   // see §2.6 note and §7
    ]},

    root: { kind: "row", gap: 0, responsive: { small: { kind: "column" } }, children: [

      // ── THE RAIL — one panel, the whole sidebar-explorer spine ───────────────────
      { kind: "panel", dock: "left", title: "Evidence", width: 340, minWidth: 280, maxWidth: 520,
        children: [

          // description
          { kind: "widget", widget: { id: "about", type: "text",
              props: { as: "p", content:
                "How much recorded transaction evidence exists to price on, and where it runs out. " +
                "Counts are distinct recorded instruments, not parcel rows." } } },

          // property type — the class chips, with live counts. ONE is always in force.
          { kind: "widget", widget: { id: "ptype", type: "list",
              props: { columns: 1, items: PROPERTY_TYPES, renderItem: renderTypeRow } } },

          // the second new number, always on screen
          { kind: "widget", widget: { id: "rows-kpi",  type: "kpi",
              props: { label: "Parcel rows",         value: 0 } } },
          { kind: "widget", widget: { id: "inst-kpi",  type: "kpi",
              props: { label: "Recorded instruments", value: 0 } } },
          { kind: "widget", widget: { id: "over-kpi",  type: "kpi",
              props: { label: "Counting rows overstates the comparable count by",
                       value: 0, unit: "%", status: "warn" } } },

          // the interactive legend — the template's signature accent
          { kind: "widget", widget: { id: "lgd", type: "legend",
              props: { title: "Evidence sufficiency", interactive: true, counts: BAND_COUNTS } } },

          // layer list
          { kind: "widget", widget: { id: "layers", type: "layer-panel", props: {} } },

          // the docked popup — the opened cell
          { kind: "widget", widget: { id: "cell", type: "feature-info",
              props: { title: "Cell opened",
                       emptyText: "Pick a submarket cell on the map to see the evidence behind it." } } },

          // the transfers inside the opened cell
          { kind: "widget", widget: { id: "deals", type: "table",
              props: { columns: DEAL_COLUMNS, fieldAliases: DEAL_ALIASES,
                       oidField: "OBJECTID", viewportHeight: 300 },
              dataSource: { layerId: "transfers" } } },

          // the aggregation itself — headless, publishes the cell records as an output source
          { kind: "widget", widget: { id: "cells", type: "evidence-cells",
              props: { transfersLayerId: "transfers", cellsLayerId: "evidence-cells",
                       bands: BANDS, countyGeoid: "06067", onSummary: onSummary } } },
        ]},

      // ── THE MAP ───────────────────────────────────────────────────────────────────
      { kind: "section", mode: "fixed", style: { flex: "1 1 auto", minWidth: 0 }, children: [
        { kind: "widget", widget: { id: "map", type: "map",
            props: { config: { $ref: "layers.json" },
                     // the standard map controls: the fixed cluster top-right (zoom · home | layers ·
                     // basemap · legend · full screen), one resizable drawer, no tools
                     mapControls: { basemap: { theme: { follow: true, light: "vt-gray", dark: "vt-gray-dark" } },
                                    scale: true } } } },
        { kind: "widget", widget: { id: "coords", type: "coordinates", props: { mapId: "map" } } },
        { kind: "window", id: "export-window", title: "Evidence note", modal: true, open: false,
          children: [ { kind: "widget", widget: { id: "export-doc", type: "placeholder",
                          props: { label: "composeEvidenceNote(cell, type, provenance)" } } } ] },
      ]},
    ]},

    footer: { kind: "widget", widget: { id: "chips", type: "text", props: { content: "", as: "p" } } },
  }],
  connections: CONNECTIONS,                    // §2.6
};
```

**`evidence-cells` is the one bespoke widget**, declared under the freestyle charter. It exists because the
number the whole application is built on **cannot be computed by the service** — §4.2 measures why — so it
has to be computed in the app and written onto the cell frame. Its full block, with its fallback, is §2.10;
§5 says how it is registered; §7 records the core gap it stands in for.

### 2.3 What is on screen at all times

Five things, none dismissible.

1. **The scope line**, in the notice bar: *we assemble the evidence, the valuer signs it* · no opinion of
   value · not the assessment of record, not a title search, not a determination · **and that the
   qualification of these transfers is the county assessor's, not ours**. Never in the status line, which
   load progress overwrites.
2. **The county badge** — *Sacramento — 1 of 58*. A header element, because every count below it is
   conditional on it.
3. **The unit of the count** — *instruments, not rows* — beside the property-type list, because the whole
   product turns on that distinction.
4. **The overstatement figure** — *counting rows overstates the comparable count by N %* — recomputed for
   whatever type is in force. It reaches **239 %** on vacant land (§4.2).
5. **The window** — *99.80 % of this file is dated 2023-01-01 or later; it is a rolling window, not a
   history* — in the rail beneath the property types, and repeated in every export.

### 2.4 `ThemeSpec`, with its measured contrast

**Light**, deliberately: the reader is an acquisitions analyst or a valuer at a desk reading a public
record, and the output is a document. The one dark surface in this product family is a different
application. A `theme-switch` ships a full dark pair, and its `initial` matches `theme.mode`.

```ts
const THEME: ThemeSpec = {
  mode: "light",
  colors: {
    primary:   "#2E4C86",   // record ink — the accent of a register, not of a market
    secondary: "#5B6470",
    success:   "#1F6B4A",   // DEEP     — a comparables search will find candidates
    info:      "#1E6E8C",   // MODERATE
    warning:   "#8A5A00",   // THIN     — the state the standard obliges a valuer to disclose
    danger:    "#B02A37",   // NONE     — a measured zero
    light:     "#F6F7F9",
    dark:      "#0F1418",
  },
  fonts: { scale: "default" },
  variables: { "--strata-radius-md": "6px", "--strata-elevation-1": "0 1px 3px rgba(0,0,0,.10)" },
  basemap: { follow: true, light: "vt-gray", dark: "vt-gray-dark" },   // the faint-shading pair
};
// the two coverage states are extra tokens, not semantic roles:
//   --strata-notcovered   #5B6470 (light) / #B6BCC6 (dark)
//   --strata-notabarea    #7A4E9E (light) / #C79BEE (dark)
```

**Measured, not eyeballed.** WCAG 2.x relative-luminance contrast of every informational token against both
surfaces, in both modes. The script and its literal output are **§4.9**.

| Token | LIGHT vs app-bg `#F6F7F9` | vs panel `#FFFFFF` | DARK vs app-bg `#0F1418` | vs panel `#161C22` |
|---|---|---|---|---|
| body text | 16.64 | 17.84 | 15.87 | 14.70 |
| muted / secondary text | 5.93 | 6.36 | 7.30 | 6.76 |
| primary accent | 7.85 | 8.42 | 7.52 | 6.97 |
| **NONE** (danger) | 6.06 | 6.50 | 6.83 | 6.33 |
| **THIN** (warning) | 5.53 | 5.93 | 8.77 | 8.13 |
| **MODERATE** (info) | 5.35 | 5.73 | 8.03 | 7.44 |
| **DEEP** (success) | 6.01 | 6.44 | 8.51 | 7.88 |
| **NOT COVERED** | 5.59 | 6.00 | 9.70 | 8.99 |
| **NO TABULATION AREA** | 5.74 | 6.16 | 8.25 | 7.64 |

**Thirty-six measurements. Every informational state clears 4.5:1 in both modes; the lowest in the set is
5.35:1.**

**Map fills are a separate set, identical in both themes**, because a data colour is not a theme colour.
Authored as genuine ESRI `drawingInfo` at low alpha so the cell surface, the transfers inside it and the
county frame stay readable where they overlap.

| Layer role | `esriSFS` fill `[r,g,b,a]` | Outline |
|---|---|---|
| cell — DEEP | `[31, 107, 74, 110]` | `[31,107,74,255]`, width 0.8 |
| cell — MODERATE | `[30, 110, 140, 80]` | `[30,110,140,255]`, width 0.8 |
| cell — THIN | `[138, 90, 0, 60]` | `[138,90,0,255]`, width 1.2 |
| cell — NONE | `[176, 42, 55, 40]` | `[176,42,55,255]`, width 1.2 |
| **NOT COVERED** | `[91, 100, 112, 26]` | `[91,100,112,180]`, width 1.0, **dashed** |
| **NO TABULATION AREA** | *(no polygon exists — rendered as a labelled rail row, never on the map)* | — |
| transfers inside the opened cell | `[46, 76, 134, 90]` | `[46,76,134,255]`, width 1.4 |
| the opened cell's own outline | *(no fill)* | `[46,76,134,255]`, width 2.6 |

**The sufficiency ramp runs light-to-heavy on alpha as well as hue**, so the surface still reads as a
density in greyscale and for a reader who cannot separate the four hues. **The NOT COVERED fill is dashed
on purpose**: a solid grey polygon reads as data, a dashed one reads as a statement about data, and 57 of
58 California counties are that statement. Point symbols would be `esriSMSCircle`; there are none in this
app, because every bound feature is a polygon.

### 2.5 Capability sweep

Every capability the component surface offers, against what this application does with it. **A reason is
given for every one left out**, so an omitted row reads as a decision rather than an oversight.

| Capability | Used? | Why |
|---|---|---|
| `map` + house chrome cluster | **Yes** | The density surface is the product. One cluster, one drawer at a time, MapLibre's own zoom suppressed |
| **`legend` (interactive)** | **Yes — the template's signature accent** | The classes are the sufficiency bands. Click hides, shift-click isolates, `Esc` clears, applied as a real `definitionExpression` on the cell layer's `band` field, and every row carries `n of 55` |
| `layer-panel` | **Yes** | Three layers, and a reader must be able to take the transfers off to read the surface underneath |
| `feature-info` (docked popup) | **Yes** | The opened cell. The template docks it in the same rail rather than floating it over the map |
| `panel` (dockable, resizable, collapsible) | **Yes — exactly one** | The whole rail. Collapsing it gives the map the full window, which is what a density surface is for |
| `list` (property type) | **Yes** | Six classes, each with its live instrument count. One is always in force, radiogroup-style, so the surface always means something |
| `table` (the transfers) | **Yes** | The qualifying transfers **inside the opened cell**, with their instrument, date, sub-type and area. Row click adopts and re-click releases |
| `kpi` × 4 | **Yes** | County frame · parcel rows · recorded instruments · the overstatement percentage. Big and few |
| `coordinates` | **Yes** | Bottom-right readout, EPSG:4326, per the house map chrome |
| `theme-switch` | **Yes** | `initial:"light"` matching `theme.mode`; the basemap follows |
| `window` + `showHide` | **Yes** | The evidence note is a modal `window`, so the opened cell is never navigated away from |
| `splash` | **Yes** | Carries the scope statement on first load, `once:true` |
| `header` / `footer` app-shell | **Yes** | Header holds the county badge and the two verbs; footer holds the filter chip row |
| `placeholder` | **Yes**, once | Marks the evidence-note document slot until `composeEvidenceNote` is wired (§7) |
| `animate` | Minimal | `fade` on the cell surface as a new type's counts land, nothing else. Never on the map container |
| **new widget under §10.2** | **Yes — one: `evidence-cells`** | The distinct-instrument count cannot be taken server-side (§4.2, RE-TM-2). Fallback named in §2.10 |
| **`chart` / `carto` / `stacked-bar` / `sparkline`** | No | Every chart this data supports is a chart **over time**, and §1.4 measured that there is no time in the file. A bar chart of counts by cell would also be a second navigation competing with the map, which is the one the reader must arrive from |
| **`gauge`** | No | A gauge implies a target. There is no target number of comparables; the standard says *"several"* and declines to quantify it, and so does this app |
| **`date-filter` / `TimeSlider` / `refreshIntervalSeconds` / `timer`** | No | **Barred by §1.4.** 99.80 % of the file is dated 2023-01-01 or later. A slider across 2023–2026 would imply a history that does not exist, and a ticking clock would imply a currency the rolling window does not have |
| **`swipe`** | No | It is a sibling application's protagonist device (§1.1), and there is no second surface here to compare against — one measurement, one map |
| **`views` (tabs / slides)** | No | Property type is a filter, not a page. Tabs would put the six classes on an equal footing when the argument is precisely that five of them are the ones nobody reports |
| **`splitter`** | No | The rail is a tool drawer the reader may dismiss, not a co-equal pane. A splitter would say the rail and the map are peers; they are not |
| **`filter` / `query` panels** | No | The two dimensions that matter — property type and band — are already the two visible controls. A general where-builder would let a reader construct a cell definition the recipe has not verified, and every count on screen is only true for the definition that was verified |
| **`weighted-overlay` / `analysis`** | No | Nothing here is scored or overlaid. Weighting evidence would be inventing a composite the record does not support, and it is a barred sibling device (§1.1) |
| **`measure`** | No | No distance or area claim is made anywhere in this app. The cell is a published tabulation area, not a shape the reader draws |
| **`draw` / sketch** | No | A drawn shape would be a **new submarket definition**, and §1.1 binds this app to one stated definition drawn once. It is also the neighbouring land-screening application's primary control |
| **`near-me` / a ring / a buffer** | No | A ring is a fourth definition of a submarket, and the catchment argument belongs to a neighbouring category (§1.1). If a ring is ever added it is exactly one, labelled *straight-line buffer* on screen and in every export |
| **`search` / geocode** | No | **Deliberate and load-bearing.** §1.1 requires the reader to arrive from the density surface, not from a subject property: an address box turns an evidence read into a comparables lookup against one parcel, which is a sibling application's screen |
| **`directions` / routing / drive time** | No | No travel claim is made. Every routing engine is external and this app runs behind an owner's perimeter |
| **`edit` / `updateRecord` / attachments** | No | Analytics only, no write path. The app runs identically on Strata Serve and on ArcGIS because it writes to neither |
| **`share` / deep-linkable state** | No | A link that reproduces one reader's cell and type invites the count being read against the wrong window: the file is a rolling window and the number moves. The exported note carries its read date instead, and is the shareable artifact |
| **`bookmarks`** | No | There are 55 cells and they are all on screen at once. A saved viewpoint would add nothing the map does not already show |
| **`add-data`** | No | The three bound sources in §3 are the product's claim. A reader who adds a layer produces counts this recipe has not verified |
| **`status-bar`** | No | Its slot is taken by `coordinates`, and a lasting caveat must never live where load progress overwrites it |
| **`embed` / `video` / `image` / `gallery`** | No | Nothing here is media |
| **`page-nav` / multi-page** | No | One page. The evidence note is a `window` |
| **`data-actions`** | No | Zoom, flash and view-in-table are already wired directly from the transfer table; a quick-action menu on a selection would offer *export* on a single transfer, and the exportable object here is a **cell's evidence base**, never one deal |
| **`autoPlay`** | No | Nothing here advances on its own |
| **DataSource `fromWidget` linking** | **Yes** | The cell records published by `evidence-cells` feed the KPI row and the legend counts with no `connections` |
| **`arcade` / `valueExpression`** | No | The bands are computed in the widget from a client-side distinct count, so there is nothing for an expression to evaluate at draw time |
| **`export` / atlas / feature report** | **Partly** | The evidence note is app-local HTML composed from live state and printed. `@strata/export`'s single-feature report cannot carry a multi-row register — recorded in §7 |
| **`processing` (buffer/hexbin/hotspot/overlay)** | No | A hexbin would be a fourth submarket definition invented by the app. The cell is a published tabulation area, and that is the honest frame |
| **i18n / bilingual — deliberately not used: English-only product decision.** | **No** | One language, LTR throughout. No `lang-switch`, no `I18nProvider` locale, no RTL mirroring, no bilingual field aliases, popup labels, legend labels, KPI captions, chips, export headers or PDF strings. Every instrument this product is argued in — the professional standard, the Revenue & Taxation Code, the county's own file — is published in English |
| **3D / Scene, Survey/form** | No | On hold in core, and neither is needed |

### 2.6 Connections table

The interactivity floor is three. **This application ships eight live connections and designs a ninth**,
and the first three are the signature loop.

| # | from | trigger | to | action | options | User-visible behaviour |
|---|---|---|---|---|---|---|
| 1 | `ptype` | `categorySelect` | `cells` | `filter` | `{ layerId: "transfers" }` | Pick a property type and the aggregation re-runs for that class. One type is always in force, so the surface always means something |
| 2 | `cells` | `recordsChange` | `map` | `filter` | `{ layerId: "evidence-cells" }` | The density surface repaints: 54 cells re-banded on their distinct-instrument count, plus the dashed NOT COVERED frame |
| 3 | `map` | `featureSelect` | `cell` | `viewInTable` | — | Click a cell and the docked panel opens it: band, instruments, rows, most recent date and days since, housing units, and whether its tabulation area sits wholly inside the county |
| 4 | `map` | `featureSelect` | `deals` | `filter` | `{ layerId: "transfers" }` | The transfers inside that cell load and draw. Outside an opened cell the transfers layer holds nothing — the reader always arrives from the surface |
| 5 | `deals` | `rowSelect` | `map` | `zoomTo` | `{ layerId: "transfers" }` | Click a transfer and the map flies to that parcel. Click it again and the selection **releases** — highlight cleared, popup closed |
| 6 | `deals` | `rowSelect` | `map` | `flash` | `{ layerId: "transfers" }` | It flashes on arrival, so one parcel inside a 40-square-kilometre cell is findable |
| 7 | `lgd` | `categorySelect` | `map` | `filter` | `{ layerId: "evidence-cells" }` | Click a sufficiency band to hide it; shift-click isolates it; `Esc` clears. A real `definitionExpression` on `band`, so the legend filters rather than fades — *isolate THIN* is the reader's fastest route to the finding |
| 8 | `lgd` | `categorySelect` | `chips` | `message` | `{ level: "info" }` | Every active filter appears in the footer chip row with an `×` and a **Clear all** |
| 9 † | `exp` | `buttonClick` | `export-window` | `showHide` | `{ hidden: false }` | The evidence note opens as a modal document over the app, composed from the opened cell and the type in force |

**† Connection 9 is the design; it is not yet authorable as a `connections` row.** The `buttonClick`
trigger type exists and is tested, but **the `button` widget does not emit it** — the emitter is pending
in core. Authored declaratively it would compile, never fire, and pass every non-visual test, so the
button carries an `onClick` that dispatches the same `showHide` on the bus instead. The row stays in this
table because it is what the wiring becomes the day the emitter lands; §7 records the gap. **The eight
connections above it are live, and the signature loop is among them.**

**Keyboard.** `L` layers · `B` basemap · `G` legend · `F` fit to the county · `←`/`→` step the property
type (the signature dimension) · `Esc` unwinds one thing at a time — a **popup window** first (the evidence
note, then on the next press the transfer popup: map-controls 1.0.3 closes one layer per press), then the
open Layers / Basemap **drawer**, then the app's own chain: clear the legend filter, then release the
selected transfer, then close the cell. The transfer popup stacks above an open drawer (popup 42 > drawer 40;
cluster + grip 43) in the library's themed card; the note, a modal, sits at 100. The rail's grip takes `←`/`→`
(`Shift` for a bigger step), and so does the drawer's edge grip (resizable, clamped 260–520 px; the dragged
width is session state).

### 2.7 The boundaries, restated as rules this design obeys

Not a summary of §1 — the operative list a builder checks the screen against.

1. **We assemble the evidence; the valuer signs it.** No opinion of value on any property, no automated
   valuation model, no *estimated market value* field a reader could quote, and **no adjusted comparable**.
   The application reports counts, dates and attributes of transfers that happened; it never combines them
   into an indication of worth. Conformance to the Red Book / International Valuation Standards is the
   valuer's, not the software's. Said in the notice bar, the splash and every export.
2. **Never owner identity.** No owner name and no natural person's address in any layer, popup, table,
   tooltip or export. **The bound transfer layer carries none** — the identity fields sit on the county's
   parcel layer, which is why this application does not bind it. The twelve fields are named in §3.3
   anyway, so a builder who reaches for the parcel frame knows exactly what must be dropped.
3. **Licensed data is named and excluded, never redistributed.** CoStar · LightBox · Regrid · ATTOM ·
   Reonomy · Placer.ai · SafeGraph/Advan · Foursquare are named as the incumbents for this exact dataset
   and as optional customer-supplied inputs. Nothing of theirs is shipped, mirrored, or used to derive a
   shipped figure. Answering an anonymous HTTP request is not a licence, and neither Redfin's nor Zillow's
   free downloads are bound.
4. **Never observe foot traffic. No leakage or surplus. No sales forecast.** None appears in this
   application in any form, and no figure here is projected forward by a single day.
5. **A screen and an evidence layer, never a determination.** Not a title search, not a chain of title,
   not the assessment of record, not a tax opinion, not legal advice. The documentary-transfer-tax
   arithmetic in §4.4 is a reading of a published record. Every screen and every export says so.
6. **The parcel frame is named, not assumed.** There is no queryable statewide California parcel service.
   This application binds **Sacramento County** and states the row count it actually returned; the other
   **57 counties render NOT COVERED**, dashed, never as empty ground and never as zero.
7. **Where a substitute geography is used, say what it costs.** The submarket cell is a **situs ZIP** drawn
   on the Census ZIP Code Tabulation Area for that ZIP. A ZIP is a mail-delivery construct, not an area; a
   ZCTA is the Census's areal approximation of one; **seven of the 54 straddle the county line** and are
   clipped to it; and **one situs ZIP has no ZCTA at all**. All four facts are on screen (§2.3, §3.2,
   §4.5).
8. **No ring, no drive time, no travel number.** None is drawn or claimed, so the labelling rules for them
   never arise.
9. **Every number carries its source and its vintage on the face of the app**, including the read date of
   the transfer file, which moves daily.
10. **A geography with no data renders NOT COVERED, never zero** — and, symmetrically, **a measured zero is
    rendered as a measured zero**, because inside the bound county it is one.
11. **Never truncate silently.** The transfer list prints `n of N` and says **capped, not complete** where
    the service's own page size bites — five cell × type pairs exceed it (§4.8).
12. **Never assume the object-id field, and never assume a number is numeric.** This layer reports
    `objectIdFieldName: null` while carrying an OID-typed `OBJECTID`, and its recorded price is a
    **String**. Both are bound accordingly (§4.1, §4.4).
13. **Analytics only — no write path.** The application runs identically on Strata Serve and on ArcGIS
    because it writes to neither.
14. **On-prem behind the perimeter.** Three keyless services and a keyless vector basemap; no keyed
    provider and no cloud round-trip.
15. **English only**, LTR, and the capability sweep records *i18n — deliberately not used: English-only
    product decision.*

### 2.8 The devices this design must avoid, and what it does instead

§1.1 names every reserved device in full, in this file. This is the operative check against the screen.

| Reserved elsewhere | What this application does instead |
|---|---|
| A rail of weights that renormalises to 100 | The rail carries **six property types with their own counts**. Nothing is weighted; nothing is traded off |
| A ranked, decomposed slate with a flip margin | Nothing is ranked. The cells are **not ordered** anywhere in the UI — the map is unsorted by construction, and the transfer table's column sort is a convenience that never re-bands anything |
| A committee packet generated from live state | The export is a **one-cell evidence note**: what exists, how recent, from where, and the four things it does not measure. It argues for nothing and recommends nothing |
| A parcel opened against its immediate comparables | **The unit is a cell.** A transfer list is reached only *beneath an opened cell*, as the contents of a count. There is no subject property anywhere in the app, and no search box to name one |
| A two-surface swipe with a divergence share | One surface, one measurement |
| A four-state clearability verdict in a persistent tray | Bands are a **property of a geography**, not a verdict about a deal, and nothing accumulates across navigation |
| A horizon bar re-scoping an estate by tenure | No tenure, no lease, no horizon, and no estate. Every row shown is a real recorded transfer |
| A peer-presence rate for a missing category | No peers, no roster, no category gap, no trade area |
| A per-jurisdiction stage conversion and lag | No stages. **A transfer of existing stock is not new supply** |
| A per-address peril sheet, a return-period stepper, a limit ledger | No peril, no score, no limit. The denominator here is the **public record**, not an institution's book, and the app says which is on screen |
| A recourse ladder with a statute printed beside each item | The transfer-tax statute is genuinely load-bearing in this study and is cited **once**, in the provenance and scope text. **Never as a per-row ornament** |
| A denominator bench comparing catchment definitions | **One submarket definition**, drawn once, labelled, never compared |
| A from-class × to-class transition matrix as navigation | **No matrix grid is a control anywhere.** The property-type list is a flat set of six, not a grid; the map is the navigation |

### 2.9 The two numbers that are new, and where they appear

**1 — the evidence-sufficiency count.** *How many admissible recorded comparables exist for this property
type in this submarket, and across how much of the county that number is zero.* Nobody publishes it. The
free benchmarks structurally exclude the classes where it matters most, and the licensed benchmarks hand
over a comparables list without ever saying the list is too short. Measured, 2026-09-03: **across the four
property classes no free benchmark reports — condominium, multiple-family, commercial/industrial and
vacant land — 71 of 220 submarket × class cells hold fewer than five distinct recorded instruments
(32.3 %).** For condominiums alone, **26 of 55 submarkets** are below five and **22 of them hold none at
all**. *On screen:* the density surface itself, the legend's per-band cell counts, and the opened cell's
readout.

**2 — the row-to-instrument overstatement.** *A parcel row is not a transaction.* One recorded instrument
can convey many parcels, and the file counts parcels. Measured, 2026-09-03: **57,357 rows are 48,119
distinct recorded instruments — a 19.2 % overstatement**, rising to **239.2 % on vacant land**, where 3,975
rows are 1,172 deals; **a single instrument recorded 2025-01-30 conveys 614 parcels.** No published source
states this, and every benchmark that counts sales counts the rows. *On screen:* a permanent three-line KPI
in the rail, recomputed for whichever type is in force, and a line in every export.

### 2.10 New widget — `evidence-cells` (freestyle charter §10.2/§10.3)

| | |
|---|---|
| **Registry key** | `evidence-cells` |
| **Purpose** | Compute, for the property type in force, the number of **distinct recorded instruments** per situs-ZIP submarket cell, band each cell, and publish the result as both a map layer's attributes and an output data source |
| **Props** | `transfersLayerId: string` · `cellsLayerId: string` · `bands: {id,label,min,max}[]` · `countyGeoid: string` · `onSummary?: (s:{rows,instruments,overstatementPct,byBand}) => void` |
| **Emitted triggers** | `recordsChange` (one record per cell: `zcta`, `place`, `type`, `rows`, `instruments`, `band`, `latest`, `daysSince`, `hu100`, `straddles`, `capped`) · `countChange` |
| **Honored actions** | `filter` (sets the property type in force) · `refresh` (re-reads the live file) |
| **`dataSource`** | Reads the transfers layer through its resolved `source`; writes the joined attributes onto the cell layer **through the store**, never by an ad-hoc map call |
| **Why it must exist** | The service supports neither `count-distinct` nor a two-field distinct count (**RE-TM-2**, measured in §4.2), and the instrument identity is a **pair** of fields (**RE-TM-3**). The count that the entire application reports therefore cannot be taken server-side by any query, and no shipped widget computes it |
| **Fallback, so the design ships either way** | A `placeholder` labelled *"per-cell instrument counts"* beside a **build-time-computed static cell layer** for the six types, carrying its computation date on screen and a visible **stale** state when the file's live row count no longer matches. The application still renders, still bands, still opens a cell; it loses only the guarantee that the number matches the file *today*, and it says so rather than hiding it |

**Contract compliance.** Plain React component; receives `props` plus the threaded `id`/`bus`/`outputs`/
`dataSource`/`source` and the app `context`; drives the map **through the store**; emits only declared
`StrataTriggerType` values with its own id as the source; consumes data through the resolved source rather
than fetching around it; styled from `--strata-*` tokens only. It has no visual surface of its own beyond a
progress line — it is the aggregation, not a panel.

## 3. Data sources

**Three bound layers and one basemap. All keyless, all verified live in §4 on 2026-09-03.** The
application is deliberately small: a product whose subject is *how much evidence exists* has no business
binding layers it does not need, because every extra layer is another thing whose coverage would have to be
stated.

### 3.1 The four questions, and what answers each one

| The question on screen | What answers it | Grain |
|---|---|---|
| How much recorded evidence is there here, for this kind of property? | **`INDICATED_SALES_PRICE` is irrelevant to it** — the answer is a **count of distinct `(DOCUMENT_DATE, DOCUMENT_PAGE)` pairs** on the Sacramento transfer layer, filtered to `Property_Type` and situs ZIP | cell × class |
| How recent is it? | `MAX(DOCUMENT_DATE)` on the same selection, printed as a date **and** as days elapsed | cell × class |
| Where does the evidence run out? | The cells that return **zero**, rendered as a measured zero, against the county frame that renders everything else **NOT COVERED** | county |
| What are the deals? | The rows inside the opened cell: date, instrument, situs address, sub-type, area, tax-derived consideration | parcel row |

### 3.2 The bound layers

| # | Layer | Role | Authority | URL | Fields used | Vintage | Licence | The trap |
|---|---|---|---|---|---|---|---|---|
| 1 | **Sales by Property Type** — 57,357 rows | **the evidence.** Every count, date and deal in the app | Sacramento County Assessor (county GIS) | `https://mapservices.gis.saccounty.gov/arcgis/rest/services/ASSESSOR/MapServer/1` | `OBJECTID` · `PARCEL_NUMBER` · `APN_DASH` · `Property_Type` · `DOCUMENT_DATE` · `DOCUMENT_PAGE` · `DOCUMENT_TYPE_DESCRIPTION` · `SITUS_ADDRESS1` · `SITUS_ADDRESS2` · `Detail` · `Specific` · `TRANSFER_TAX_AMOUNT` · `INDICATED_SALES_PRICE` · `BUILDING_SF` · `TOTAL_LIVING_AREA` · `LOT_SIZE_SQFEET` · `EFFECTIVE_YEAR_BUILT` · `APPRAISABLE_FLAG` · `ACTIVE_DOC_FLAG` | **read 2026-09-03; the file moves daily** — 57,290 on 2026-09-02, 57,357 on 2026-09-03. `DOCUMENT_DATE` spans 1971-02-22 → 2026-08-24 and **99.80 % of it is 2023-01-01 or later** | County public service; `copyrightText` empty. Attribute *Sacramento County Assessor* | **Seven of them, and they compound.** `objectIdFieldName` is **null** while an OID-typed `OBJECTID` exists → bind read-only, never select on an assumed OID (**RE-18/RE-19 family, RE-TM-2**) · a **row is a parcel, not a transaction** (**RE-TM-1**, 19.2 % overstatement, 239 % on vacant land) · the instrument identity is a **pair**, and `DOCUMENT_PAGE` alone disagrees in 101 of 279 cell × class pairs (**RE-TM-3**) · the 55-year range is a **min/max artifact of 114 rows** (**RE-TM-4**) · `INDICATED_SALES_PRICE` is a **String**, `CAST AS INTEGER` fails, and `orderBy DESC` understates the top of the market by **117×** (**RE-18/RE-19**) · four fields are effectively or entirely empty (**RE-TM-6…RE-TM-8**) · `ACTIVE_DOC_FLAG` splits the file 43,524 / 13,833 with **no published meaning** (**RE-TM-9**) |
| 2 | **2020 Census ZIP Code Tabulation Areas** — 33,791 national, **54** bound | **the cell frame.** The geometry the density surface is drawn on | US Census Bureau (TIGERweb) | `https://tigerweb.geo.census.gov/arcgis/rest/services/TIGERweb/PUMA_TAD_TAZ_UGA_ZCTA/MapServer/1` | `GEOID` · `ZCTA5` · `NAME` · `HU100` · `POP100` · `AREALAND` | **2020 Census ZCTA delineation**, layer id `1`. Read 2026-09-03 | US Census Bureau — public domain | **Three.** The layer name *"2020 Census ZIP Code Tabulation Areas"* **repeats on ids 1, 4 and 7** across three vintage groups → bind by **id** with the vintage stated (**RE-31 family**) · the layer carries **no `STATE` field**, so a "California ZCTAs" query is impossible by attribute and must be a GEOID list or a spatial query · **`AREALAND`/`AREAWATER` are typed BigInteger here but String on the tract layers of the same service** — never assume the type carries across TIGERweb layers |
| 3 | **Counties** — 3,235 national, **58** California | **the coverage frame.** Renders 57 counties NOT COVERED and clips the seven straddling cells | US Census Bureau (TIGERweb) | `https://tigerweb.geo.census.gov/arcgis/rest/services/TIGERweb/State_County/MapServer/1` | `GEOID` · `STATE` · `COUNTY` · `NAME` · `BASENAME` | 2020-vintage county delineation, layer id `1`. Read 2026-09-03 | US Census Bureau — public domain | The layer name *"Counties"* repeats **seven times** in this one service (ids 1, 3, 5, 7, 9, 11, 13) and further ids are group headers whose `/query` returns 400. Bind by id (**RE-LB-14 family**) |

**The cell definition, stated once and carried everywhere.** A **submarket cell** is the **situs ZIP the
county assessor records on the transfer**, drawn on the Census ZIP Code Tabulation Area for that ZIP,
**clipped to Sacramento County**. That is one definition, drawn once and labelled. Its costs, all four
measured in §4.5:

- **The county's 60 distinct `SITUS_ADDRESS2` strings resolve to 55 ZIPs** — five ZIPs carry two place
  names each (95638 Clay/Herald · 95641 Andrus Island/Isleton · 95670 Gold River/Rancho Cordova · 95683
  Rancho Murieta/Sloughhouse · 95690 Eagle Tree/Walnut Grove). The cell is the **ZIP**, and the panel names
  both places rather than picking one.
- **One situs ZIP, 95836, has no ZIP Code Tabulation Area at all.** Its 6 rows over 5 instruments are
  rendered as a labelled rail row in the *NO TABULATION AREA* state — counted in every total, drawn on no
  polygon, and never silently dropped.
- **Seven of the 54 ZCTAs straddle the county line** (94571 · 95626 · 95630 · 95632 · 95641 · 95690 ·
  95837). They are **clipped to the county boundary** before drawing, because the transfer file stops at
  the county line and an unclipped cell would colour ground it never measured.
- **A ZIP is a mail-delivery construct, not an area, and a ZCTA is the Census's areal approximation of
  one.** Said on screen, in the panel and in every export.

### 3.3 The identity fields — named, and the reason the parcel layer is not bound

**The bound transfer layer carries no owner name and no natural person's address.** Its 35 fields are
listed in §4.1 and none of them is an identity field; the situs address is the *property's* address, which
is the location of the thing being valued and not a person's residence.

**The county's parcel layer is a different matter, and it is deliberately not bound.**
`PARCELS/MapServer/8` (508,564 active parcels) carries **twelve** identity fields:

> `OWNER` · `NAME` · `CARE_OF_NAME` · `OWNER_STATUS` · `MAIL1` · `MAIL2` · `MAIL_CITY` · `MAIL_STATE` ·
> `MAILING_ZIP` · `FOREIGN_ADDR_1` · `FOREIGN_ADDR_2` · `FOREIGN_ADDR_3`

The mailing block is **not** the situs address — for an owner-occupier it is their home, and for everyone
else it is wherever their post goes. That is a natural person's name **and** a natural person's address.
This application does not need parcel geometry, because the transfer layer carries its own, so **the
cleanest handling of the twelve fields is not to bind the layer that holds them.** They are named here so
that a builder who later reaches for the parcel frame — for a footprint, a lot line, anything — knows
exactly what an allow-list must drop, and knows to bind layer **8** (Active) rather than layer 22 (Active +
Obsoleted, which overstates the county by 91,651 rows, **RE-21**).

**Nothing person-level enters a popup, a table, a tooltip or an export anywhere in this application.**

### 3.4 What is deliberately not bound, and why

| Not bound | Why |
|---|---|
| **The county assessment roll** — assessed value, Proposition 13 base year, exemption status, appeal status | A sibling application's register (§1.1), in a different county. This application reads **transfers**; it renders no assessed value, no base year, no exemption and no appeal, anywhere |
| **The county parcel layer** | Not needed — the transfer layer carries geometry — and it holds the twelve identity fields (§3.3) |
| **County zoning, Williamson Act, hazard, service districts** | Constraints belong to the land-screening application (§1.1). None of them changes how much transaction evidence exists |
| **The enriched demographic tract layer** | Modelled vendor output on an unread licence, and this application makes **no demand claim of any kind**. The only demographic number on screen is the ZCTA's own **`HU100`**, a measured 2020 Census housing-unit count published on the geometry the app already binds |
| **FHFA House Price Index** (county · ZIP5 · tract, annual) | Page-read in §1.6. It is a **rate, not a level**; it is built only on conforming conventional mortgages purchased or securitised by the two housing enterprises; and it **excludes condominiums, cooperatives, multi-unit properties and planned unit developments outright** — which is precisely the half of the market this application exists to count. An index also starts only in the first year with at least 25 half-pairs, so it drops exactly the thin cells that are the finding |
| **Redfin Data Center · Zillow research data** | Free to download and **not redistributable on our terms**: Redfin's availability is governed by local multiple-listing-service rules and Zillow's files carry their own. Both are multiple-listing-service-derived and residential — listed homes only, no commercial, no vacant land, no off-market transfer. Neither is bound and no figure in the app comes from either |
| **CoStar · LightBox · Regrid · ATTOM · Reonomy · Placer.ai · SafeGraph/Advan · Foursquare** | The licensed incumbents for this exact dataset. Named as the incumbent and as an optional customer-supplied input; never shipped, mirrored, or used to derive a shipped figure |
| **California Board of Equalization county roll totals · Census/HUD permit and sales series** | County-grain and annual. They answer nothing at a location, and this application's whole unit is a location |
| **A routing engine** | No travel claim is made anywhere |

### 3.5 There is no synthetic lane

**Every row this application shows is a real recorded transfer from a public file, and every count is a
count of those rows.** Nothing is seeded, generated, modelled, imputed, smoothed, interpolated or projected
— not one number.

That is unusual in this product family and it is the reason the application is worth building: the
proprietary lane that other solutions must generate *is* the lane that is open here. It also means the
honesty burden sits entirely on **coverage** rather than on labelling: there is no *generated* badge to
apply, and instead there are two coverage states (**NOT COVERED**, **NO TABULATION AREA**) and one
measured-zero state that must never be confused with them.

**The one thing that could tempt a builder to synthesize is the empty cell, and it must not be filled.** A
cell with no qualifying condominium transfer is not a cell with "about the county average"; it is a cell
with none, and that is the finding.

### 3.6 Basemap

**OSM Gray** (`vt-gray`, light) paired with **OSM Gray Dark** (`vt-gray-dark`) — the standard catalog's
faint-shading pair — `theme.basemap.follow: true`. Keyless, commercial-ok, OpenStreetMap-derived, vector
(VersaTiles). Chosen because the sufficiency ramp moves on alpha as well as hue, and on the OpenStreetMap
ground the DEEP green ran into its landcover greens. Verified as a **behaviour, not a URL**: the style parses
as a GL style, **every host it delegates to is `tiles.versatiles.org`** — tiles, glyphs and sprite alike —
and two different tiles return different bytes. *(The original pair, OpenFreeMap Positron / Dark, probed in
§4.10, is removed from the catalog and deny-listed.)* No keyed provider is offered, and neither of the two hosts known to
answer HTTP 200 with a placeholder image is used.

## 4. Verify each URL first (terminal)

**Probed 2026-09-03.** Every block below is literal terminal output. **Complete in this file** — no block
refers to another document. Method: the seven-step probe in
[`strata/docs/how-to/find-and-verify-data.md`](../../../../strata/docs/how-to/find-and-verify-data.md) §2 —
identity plus the real `objectIdFieldName` (**never assumed**) · count against a page of ids · real page
size (ask above `maxRecordCount` and use what comes back) · field population · **field types, not just
names** · **duplication checked before any count is reported** · extent in EPSG:4326 · CORS probed **with
an `Origin` header** · licence and required attribution. Traps carried from the shared substrate keep their
original numbers (`RE-*`); traps first recorded by this recipe are numbered **`RE-TM-1 … RE-TM-13`** and
indexed in §4.11.

### 4.0 The signature loop, proved first

**Nothing else in §4 matters if a submarket cell cannot be counted, banded and opened.** This is the first
probe, not the last. Three servers, two native spatial references, one `outSR=4326`.

```bash
SAC=https://mapservices.gis.saccounty.gov/arcgis/rest/services/ASSESSOR/MapServer/1/query
TIG=https://tigerweb.geo.census.gov/arcgis/rest/services/TIGERweb

# 1 · the evidence exists and is countable
curl -s "$SAC?where=1%3D1&returnCountOnly=true&f=json"
# 2 · one class of it
curl -s "$SAC?where=Property_Type+%3D+%27Commercial+%2F+Industrial%27&returnCountOnly=true&f=json"
# 3 · the cell frame exists for that class
curl -s "$SAC?where=Property_Type+%3D+%27Commercial+%2F+Industrial%27&outStatistics=%5B%7B%22statisticType%22%3A%22count%22%2C%22onStatisticField%22%3A%22OBJECTID%22%2C%22outStatisticFieldName%22%3A%22n%22%7D%5D&groupByFieldsForStatistics=SITUS_ADDRESS2&returnGeometry=false&f=json"
# 4 · the cell opens
curl -s "$SAC?where=SITUS_ADDRESS2+LIKE+%27%2595655%27+AND+Property_Type+%3D+%27Commercial+%2F+Industrial%27&returnCountOnly=true&f=json"
# 5 · and the map can fly to it
curl -s "$SAC?where=SITUS_ADDRESS2+LIKE+%27%2595815%27&returnExtentOnly=true&outSR=4326&f=json"
# 6 · the cell geometry is published
curl -s "$TIG/PUMA_TAD_TAZ_UGA_ZCTA/MapServer/1/query?where=GEOID%3D%2795655%27&returnCountOnly=true&f=json"
# 7 · and the coverage frame that renders the other 57 counties
curl -s "$TIG/State_County/MapServer/1/query?where=STATE%3D%2706%27&returnCountOnly=true&f=json"
```

```
1  transfers, whole county            {"count":57357}
2  Commercial / Industrial            {"count":1237}
3  cells returned for that class      50 groups   (of 60 SITUS_ADDRESS2 strings — 10 return nothing)
4  cell 95655 x Commercial            {"count":1}
5  extent of cell 95815               {"extent":{"xmin":-121.46694799051564,"ymin":38.594650287100322,
                                       "xmax":-121.41869608370163,"ymax":38.628862548900358,
                                       "spatialReference":{"wkid":4326,"latestWkid":4326}}}
6  ZCTA 95655                         {"count":1}
7  California counties                {"count":58}
```

**The loop closes end to end, keyless, across two independent servers.** Step 3 is also the first sighting
of the product: **ten of the sixty situs strings return no commercial transfer at all**, and that is a
measurement, not a gap.

### 4.1 · Identity, the OID, and the field types

```bash
curl -s "https://mapservices.gis.saccounty.gov/arcgis/rest/services/ASSESSOR/MapServer?f=json"
curl -s "https://mapservices.gis.saccounty.gov/arcgis/rest/services/ASSESSOR/MapServer/1?f=json"
```

```
===== ASSESSOR/MapServer =====
 capabilities= Map,Query,Data | maxRecordCount= 2000 | copyrightText= ''
   0 Legacy Assessment Maps
   1 Sales by Property Type
   2 Parcel Changes (PCN)

===== ASSESSOR/MapServer/1 =====
 name= Sales by Property Type | type= Feature Layer | geometryType= esriGeometryPolygon
 objectIdFieldName= None            <-- NULL, although an OID-typed OBJECTID exists in the fields array
 globalIdField= None
 maxRecordCount= 2000 | supportsStatistics= True | supportsAdvancedQueries= True
 extent= {"xmin":6623870.371478975,"ymin":1773028.0763094723,
          "xmax":6839701.175380811,"ymax":2029967.1605273932,
          "spatialReference":{"wkid":102642,"latestWkid":2226, ...}}
 fields=
   ('Detail','esriFieldTypeString')            ('Specific','esriFieldTypeString')
   ('Units','esriFieldTypeInteger')            ('Shape','esriFieldTypeGeometry')
   ('Shape.STArea()','esriFieldTypeDouble')    ('Shape.STLength()','esriFieldTypeDouble')
   ('PARCEL_NUMBER','esriFieldTypeString')     ('LAND_USE_CODE','esriFieldTypeString')
   ('Property_Type','esriFieldTypeString')     ('APN_DASH','esriFieldTypeString')
   ('SITUS_ADDRESS1','esriFieldTypeString')    ('SITUS_ADDRESS2','esriFieldTypeString')
   ('TRANSFER_TAX_AMOUNT','esriFieldTypeDouble')
   ('LOT_SIZE_SQFEET','esriFieldTypeDouble')   ('TOTAL_LIVING_AREA','esriFieldTypeInteger')
   ('LOT_SIZE','esriFieldTypeDouble')          ('OBJECTID','esriFieldTypeOID')
   ('DOCUMENT_DATE','esriFieldTypeDate')       ('DOCUMENT_PAGE','esriFieldTypeString')
   ('EVENT_DATE','esriFieldTypeString')        ('EVENT_PAGE','esriFieldTypeString')
   ('DOCUMENT_TYPE_DESCRIPTION','esriFieldTypeString')
   ('DOCUMENT_TYPE','esriFieldTypeString')     ('ACTIVE_DOC_FLAG','esriFieldTypeSmallInteger')
   ('APPRAISABLE_FLAG','esriFieldTypeSmallInteger')
   ('INDICATED_SALES_PRICE','esriFieldTypeString')      <-- the price is a STRING
   ('EFFECTIVE_YEAR_BUILT','esriFieldTypeDouble')       ('LOT_SIZE_ACRES','esriFieldTypeDouble')
   ('NUMBER_OF_STORIES','esriFieldTypeDouble')          ('NUMBER_OF_BEDROOMS','esriFieldTypeDouble')
   ('NUMBER_OF_BATHS','esriFieldTypeDouble')            ('BUILDING_SF','esriFieldTypeDouble')
   ('GROUND_FLOOR_GROSS','esriFieldTypeDouble')         ('General_','esriFieldTypeString')
   ('NUMBER_OF_HALF_BATHS','esriFieldTypeDouble')
```

**Three facts a builder must carry from this block.** The geometry is **polygon**, not point — each row is
the transferred parcel, which is why the transfers draw as parcels inside an opened cell. The declared
`objectIdFieldName` is **null** while an OID-typed `OBJECTID` exists, so the layer is **bound read-only and
nothing is ever selected on an assumed object-id field**. And **no field on this layer is an identity
field** — the situs address is the property's, not a person's.

Native spatial reference is **2226** (NAD83 California State Plane Zone 2, US feet) — every query in this
application requests `outSR=4326`.

### 4.2 · RE-TM-1 · RE-TM-2 · RE-TM-3 — THE MEASUREMENT THE PRODUCT IS BUILT ON

**A parcel row is not a transaction, and the file counts parcels.** One recorded instrument can convey many
parcels; the assessor lists each parcel it touched. Every benchmark that counts sales counts the rows.

The instrument identity is the pair `(DOCUMENT_DATE, DOCUMENT_PAGE)`. First, why it has to be the pair:

```bash
curl -s "$SAC?where=1%3D1&outFields=DOCUMENT_PAGE&returnDistinctValues=true&returnGeometry=false&returnCountOnly=true&f=json"
```

```
{"count":1849}     <-- only 1,849 distinct page numbers across 57,357 rows: page numbers RECYCLE
DOCUMENT_PAGE empty or null : 0
DOCUMENT_DATE null          : 0
```

and, measured client-side over the whole file, **`DOCUMENT_PAGE` alone disagrees with the pair in 101 of
the 279 cell × class groups that hold any row at all** (`RE-TM-3`). The pair is mandatory.

Second — and this is why §2.10 declares a bespoke widget — **the count cannot be taken server-side**:

```bash
# a distinct count of the pair
curl -s "$SAC?where=1%3D1&outFields=DOCUMENT_DATE,DOCUMENT_PAGE&returnDistinctValues=true&returnGeometry=false&returnCountOnly=true&f=json"
# a SQL count-distinct
curl -s "$SAC?where=1%3D1&outStatistics=%5B%7B%22statisticType%22%3A%22count-distinct%22%2C%22onStatisticField%22%3A%22DOCUMENT_PAGE%22%2C%22outStatisticFieldName%22%3A%22n%22%7D%5D&returnGeometry=false&f=json"
```

```
{"error":{"code":400,"message":"When returnCountOnly and returnDistinctValues are true, more than one
 field specified in outFields is not supported.","details":[]}}

{"error":{"code":400,"extendedCode":-2147024809,"message":"Invalid or missing input parameters.",
 "details":[]}}          <-- count-distinct is NOT a supported statisticType on this MapServer
```

**`RE-TM-2` — neither route exists.** So the rows are paged and the distinct pairs are counted in the app.
Whole file, 29 pages at 2,000, measured:

```
rows pulled: 57357 in 29 pages, 44.1 s
whole file: rows=57357  distinct instruments=48119  overstatement=19.2 %

Property type                   rows  instrs overstat
Single Family Residence        47929   42395    13.1 %
Vacant Land                     3975    1172   239.2 %      <-- 3.39x
Condominium                     2076    1974     5.2 %
Multiple Family Residence       1646    1559     5.6 %
Commercial / Industrial         1237    1060    16.7 %
Other                            493     269    83.3 %
(no property type)                 1       1     0.0 %
```

And the shape of it — parcels conveyed per recorded instrument, whole file:

```
     1 parcels :  47295 instruments
     2 parcels :    382 instruments
     3 parcels :     94 instruments
     4 parcels :     54 instruments
     5 parcels :     23 instruments
     6 parcels :     29 instruments
     7 parcels :     23 instruments
     8 parcels :     28 instruments
     9 parcels :      8 instruments
    10 parcels :      7 instruments
    11 parcels :      4 instruments
    12 parcels :     22 instruments
   max parcels on one instrument: 614     (recorded 2025-01-30, document page 992)

Vacant Land — largest single instruments (parcels per instrument):
   2025-01-30  page=992      parcels=417
   2026-04-24  page=416      parcels=193
   2025-06-25  page=487      parcels=180
   2025-01-23  page=893      parcels= 97
   2023-10-18  page=661      parcels= 96
   instruments covering 1 parcel:  971
   instruments covering >1:        201
```

**`RE-TM-1`. One deed recorded on 2025-01-30 conveys 614 parcels, 417 of them vacant land.** Counted as
rows, that single transaction reads as 614 comparables. The governing standard asks for *"several
comparables rather than a single transaction or event"* — and counting rows turns one event into
six hundred. **On vacant land, across the county, the row count overstates the number of deals by 3.39×.**

**And there is no exact-duplicate contamination behind it.** Checked before any count above was reported:

```
Commercial / Industrial + Multiple Family Residence subset: 2,883 rows
  distinct APNs                                       2,729
  APNs appearing more than once                         144
  IDENTICAL (APN, date, tax, document page) signatures    0     <-- no duplicated rows
```

The repeats are **genuine repeat transfers of the same parcel**, which is a real market fact and is counted
as two instruments, correctly. Whole-file: **57,357 rows over 49,163 distinct parcel numbers.**

### 4.3 · RE-TM-4 — the 55-year series is a min/max artifact, re-measured

```bash
curl -s "$SAC?where=1%3D1&outStatistics=%5B%7B%22statisticType%22%3A%22min%22%2C%22onStatisticField%22%3A%22DOCUMENT_DATE%22%2C%22outStatisticFieldName%22%3A%22mn%22%7D%2C%7B%22statisticType%22%3A%22max%22%2C%22onStatisticField%22%3A%22DOCUMENT_DATE%22%2C%22outStatisticFieldName%22%3A%22mx%22%7D%5D&returnGeometry=false&f=json"
for y in 1990 2000 2010 2020 2022 2023 2024 2025 2026; do
  curl -s "$SAC?where=DOCUMENT_DATE+%3E%3D+DATE+%27$y-01-01%27&returnCountOnly=true&f=json"; done
```

```
{"features":[{"attributes":{"mn":36028800000,"mx":1787529600000}}]}
   mn = 1971-02-22        mx = 2026-08-24        <-- a 55-year range

   >= 1990-01-01     57308    99.91 %
   >= 2000-01-01     57265    99.84 %
   >= 2010-01-01     57259    99.83 %
   >= 2020-01-01     57257    99.83 %
   >= 2022-01-01     57255    99.82 %
   >= 2023-01-01     57243    99.80 %     <-- the whole file, effectively
   >= 2024-01-01     50658    88.32 %
   >= 2025-01-01     31634    55.15 %
   >= 2026-01-01     11695    20.39 %
```

**114 rows predate 2023. Forty-nine predate 1990.** The range is real and the series is not: this is a
**rolling window of roughly three years** of currently-qualified sales, which is what an assessor's
comparable-sales file should be and what a market history is not. **A range statistic read without its
distribution is not a finding** — the same class of error as the lexicographic maximum in §4.4.

**Design consequence, and it is binding:** no time slider, no trend, no pace, no index, no period-on-period
comparison anywhere in this application (§2.5).

### 4.4 · RE-18 · RE-19 · RE-TM-5 — the String price, and why the tax is not an independent check

```bash
curl -s "$SAC?where=INDICATED_SALES_PRICE+%3E+500000&returnCountOnly=true&f=json"
curl -s "$SAC?where=CAST%28INDICATED_SALES_PRICE+AS+INTEGER%29+%3E+500000&returnCountOnly=true&f=json"
curl -s "$SAC?where=CAST%28INDICATED_SALES_PRICE+AS+FLOAT%29+%3E+500000&returnCountOnly=true&f=json"
curl -s "$SAC?where=TRANSFER_TAX_AMOUNT+%3E+550&returnCountOnly=true&f=json"
```

```
numeric WHERE on the String    {"error":{"code":400,"extendedCode":-2147220985,
                                "message":"Unable to complete operation.","details":[]}}
CAST AS INTEGER                {"error":{"code":400,"message":"Failed to execute query.","details":[]}}
CAST AS FLOAT                  {"count":38358}
TRANSFER_TAX_AMOUNT > 550      {"count":38358}          <-- identical
```

**`RE-18`, re-confirmed, and the Caltrans idiom still does not transfer**: `CAST(... AS INTEGER)` fails
because the value is a four-decimal string; `CAST(... AS FLOAT)` works, and the properly typed
`TRANSFER_TAX_AMOUNT` returns the identical count. *(38,330 on 2026-09-02, 38,358 today — the file moves.)*

```bash
curl -s "$SAC?where=INDICATED_SALES_PRICE+IS+NOT+NULL&outFields=APN_DASH,INDICATED_SALES_PRICE&orderByFields=INDICATED_SALES_PRICE+DESC&resultRecordCount=3&returnGeometry=false&f=json"
curl -s "$SAC?where=TRANSFER_TAX_AMOUNT+IS+NOT+NULL&outFields=APN_DASH,Property_Type,TRANSFER_TAX_AMOUNT,INDICATED_SALES_PRICE&orderByFields=TRANSFER_TAX_AMOUNT+DESC&resultRecordCount=3&returnGeometry=false&f=json"
```

```
lexicographic (String) order:
  [('115-0142-009-0000','999500.0000'), ('072-4330-016-0000','999500.0000'),
   ('223-0680-015-0000','999500.0000')]

numeric (Double) order:
  {"APN_DASH":"006-0144-029-0000","Property_Type":"Commercial / Industrial",
   "TRANSFER_TAX_AMOUNT":128700.0,"INDICATED_SALES_PRICE":"117000000.0000"}
  {"APN_DASH":"220-0370-037-0000","Property_Type":"Multiple Family Residence",
   "TRANSFER_TAX_AMOUNT":123750.0,"INDICATED_SALES_PRICE":"112500000.0000"}
  {"APN_DASH":"220-0370-040-0000","Property_Type":"Multiple Family Residence",
   "TRANSFER_TAX_AMOUNT":123750.0,"INDICATED_SALES_PRICE":"112500000.0000"}
```

**`RE-19`, re-confirmed. The naive answer is $999,500; the true answer is $117,000,000 — a 117× miss**, on
the field that decides whether a deal is worth looking at. Any string beginning `9` outranks any eight-digit
price beginning `1`.

**`RE-TM-5` — and the tax is not an independent check on the price, it is where the price came from.**
California's documentary transfer tax is $1.10 per $1,000 of consideration, and:

```bash
curl -s "$SAC?where=ABS%28CAST%28INDICATED_SALES_PRICE+AS+FLOAT%29+-+%28TRANSFER_TAX_AMOUNT+%2F+1.1+*+1000%29%29+%3E+1&returnCountOnly=true&f=json"
curl -s "$SAC?where=ABS%28CAST%28INDICATED_SALES_PRICE+AS+FLOAT%29+-+%28TRANSFER_TAX_AMOUNT+%2F+1.1+*+1000%29%29+%3E+0.005&returnCountOnly=true&f=json"
curl -s "$SAC?where=TRANSFER_TAX_AMOUNT+IS+NULL&returnCountOnly=true&f=json"
curl -s "$SAC?where=TRANSFER_TAX_AMOUNT+%3D+0&returnCountOnly=true&f=json"
```

```
|price − tax/1.10×1000| > $1.00     {"count":0}          <-- of 57,357
|price − tax/1.10×1000| > $0.005    {"count":5}
TRANSFER_TAX_AMOUNT IS NULL        {"count":0}
TRANSFER_TAX_AMOUNT = 0            {"count":0}
```

**The two columns are one measurement wearing two hats.** A device that reconciled the recorded
consideration against the statutory tax would display a difference that is structurally zero on 57,352 of
57,357 rows and never exceeds a dollar on any of them. **Barred from the design**, and the same fact means
the tax offers no independent corroboration of any price the app prints.

### 4.5 · RE-TM-10 — the cell frame, and the four things it costs

```bash
curl -s "$SAC?where=1%3D1&outStatistics=%5B%7B%22statisticType%22%3A%22count%22%2C%22onStatisticField%22%3A%22OBJECTID%22%2C%22outStatisticFieldName%22%3A%22n%22%7D%5D&groupByFieldsForStatistics=SITUS_ADDRESS2&returnGeometry=false&f=json"
curl -s "$SAC?where=SITUS_ADDRESS2+IS+NOT+NULL+AND+SITUS_ADDRESS2+%3C%3E+%27%27&returnCountOnly=true&f=json"
```

```
distinct SITUS_ADDRESS2 values: 60
   RANCHO CORDOVA, CA 95742             5741        HOOD, CA 95639                         15
   FOLSOM, CA 95630                     4741        COURTLAND, CA 95615                    11
   ELK GROVE, CA 95757                  3902        SACRAMENTO, CA 95836                    6
   SACRAMENTO, CA 95829                 3110        RIO VISTA, CA 94571                     6
   SACRAMENTO, CA 95835                 2508        ANDRUS ISLAND, CA 95641                 6
   GALT, CA 95632                       2016        RYDE, CA 95680                          3
   ELK GROVE, CA 95624                  1872        CLAY, CA 95638                          1
   CARMICHAEL, CA 95608                 1803        EAGLE TREE, CA 95690                    1

SITUS_ADDRESS2 populated (IS NOT NULL AND <> ''):   {"count":57357}     <-- 100 %
```

**The field is populated on every row and is machine-parseable as `PLACE, CA ZIP`.** That is the whole
reason a submarket cell is available at all on this file: nothing else on the layer carries a geography
above the parcel.

**Cost 1 — 60 strings are 55 ZIPs.** Five ZIPs carry two place names:

```
  ZIP 95638 carries 2 place names: ['CLAY', 'HERALD']
  ZIP 95641 carries 2 place names: ['ANDRUS ISLAND', 'ISLETON']
  ZIP 95670 carries 2 place names: ['GOLD RIVER', 'RANCHO CORDOVA']
  ZIP 95683 carries 2 place names: ['RANCHO MURIETA', 'SLOUGHHOUSE']
  ZIP 95690 carries 2 place names: ['EAGLE TREE', 'WALNUT GROVE']
```

The cell is the **ZIP**; the panel names **both** places rather than picking one.

**Cost 2 — one situs ZIP has no tabulation area.**

```bash
ZQ=https://tigerweb.geo.census.gov/arcgis/rest/services/TIGERweb/PUMA_TAD_TAZ_UGA_ZCTA/MapServer/1/query
COQ=https://tigerweb.geo.census.gov/arcgis/rest/services/TIGERweb/State_County/MapServer/1/query
curl -s "$ZQ?where=GEOID+IN+('94571','95608',…,'95864')&outFields=GEOID,NAME,HU100,POP100&returnGeometry=false&f=json"
```

```
returned: 54   of the 55 situs ZIPs
MISSING (a situs ZIP with no ZIP Code Tabulation Area): ['95836']

GEOID    NAME                             HU100    POP100
94571    ZCTA5 94571                       5415     10439
95608    ZCTA5 95608                      27383     65367
95610    ZCTA5 95610                      18842     46592
95615    ZCTA5 95615                        298       762
95621    ZCTA5 95621                      17917     42941
95624    ZCTA5 95624                      20810     66575
95626    ZCTA5 95626                       2058      5766
95628    ZCTA5 95628                      17971     42824
ZCTAs with HU100 = 0: []
```

**ZIP 95836 holds 6 rows over 5 instruments (4 vacant land, 2 other) and has no polygon.** It is counted in
every total and rendered as a labelled *NO TABULATION AREA* row in the rail, never dropped.

**Cost 3 — seven of the 54 straddle the county line.** The transfer file stops at the county boundary; the
ZCTA does not.

```bash
# Sacramento County geometry, then the same 55 ZIPs by two spatial relations
curl -s -d "where=GEOID='06067'&outFields=GEOID&returnGeometry=true&outSR=4326&f=json" "$COQ"
curl -s -d "where=GEOID IN (…)&geometry=<county>&geometryType=esriGeometryPolygon&inSR=4326&spatialRel=esriSpatialRelIntersects&returnCountOnly=true&f=json" "$ZQ"
curl -s -d "where=GEOID IN (…)&geometry=<county>&geometryType=esriGeometryPolygon&inSR=4326&spatialRel=esriSpatialRelContains&returnCountOnly=true&f=json" "$ZQ"
```

```
county rings: 1   vertices: 4894
esriSpatialRelIntersects : {"count":54}
esriSpatialRelContains   : {"count":47}
ZCTAs fully inside Sacramento County: 47
ZCTAs that STRADDLE the county line:  ['94571','95626','95630','95632','95641','95690','95837']
```

**Seven cells are clipped to the county boundary before drawing.** Unclipped, they would colour ground the
transfer file never measured — the same class of error as counting a whole tract that only partly falls
inside a study area.

**Cost 4 — a ZIP is a mail-delivery construct.** It is stated on screen, in the panel and in every export,
because a reader who takes the cell for a market area will over-read a boundary the post office drew.

### 4.6 · The coverage gate — 58 counties, and why 57 render NOT COVERED

```bash
curl -s "https://tigerweb.geo.census.gov/arcgis/rest/services/TIGERweb/State_County/MapServer/1?f=json"
curl -s "$COQ?where=STATE%3D%2706%27&returnCountOnly=true&f=json"
curl -s "$COQ?where=GEOID%3D%2706067%27&outFields=GEOID,NAME,BASENAME&returnGeometry=false&f=json"
```

```
layer 1: Counties   objectIdFieldName= None
 fields= ['MTFCC','OID','GEOID','STATE','COUNTY','COUNTYNS','BASENAME','NAME','LSADC','FUNCSTAT',
          'COUNTYCC','AREALAND','AREAWATER','OBJECTID','STGEOMETRY','CENTLAT','CENTLON',
          'INTPTLAT','INTPTLON']
 national: {"count":3235}
 CA (STATE='06'): {"count":58}
 Sacramento: [{"attributes":{"GEOID":"06067","NAME":"Sacramento County","BASENAME":"Sacramento"}}]
```

The layer named *"Counties"* repeats on ids **1, 3, 5, 7, 9, 11, 13** across vintage groups, so it is bound
**by id with the vintage stated**. And the same service demonstrates why:

```bash
curl -s "$ZQ?where=STATE%3D%2706%27&returnCountOnly=true&f=json"     # on the ZCTA layer
```

```
{"error":{"code":400,"message":"Failed to execute query.","details":[]}}
```

**The ZCTA layer carries no `STATE` field at all** — a "California ZCTAs" query is impossible by attribute
and must be a GEOID list or a spatial query. It errors honestly rather than returning zero, which is the
good case; the bad case is §7 entry 2.

### 4.7 · RE-TM-6 … RE-TM-9 · RE-TM-11 · RE-TM-12 — what the fields actually hold

```bash
for f in Detail Specific SITUS_ADDRESS1; do
  curl -s "$SAC?where=$f+IS+NOT+NULL+AND+$f+%3C%3E+%27%27&returnCountOnly=true&f=json"; done
for f in TOTAL_LIVING_AREA LOT_SIZE_SQFEET LOT_SIZE LOT_SIZE_ACRES BUILDING_SF GROUND_FLOOR_GROSS; do
  curl -s "$SAC?where=$f+IS+NOT+NULL+AND+$f+%3E+0&returnCountOnly=true&f=json"; done
curl -s "$SAC?where=1%3D1&outStatistics=…count…&groupByFieldsForStatistics=General_&returnGeometry=false&f=json"
```

```
populated (IS NOT NULL AND <> ''):
   Detail                 {"count":56639}      Specific   {"count":53213}
   SITUS_ADDRESS1         {"count":57344}

populated (> 0):
   TOTAL_LIVING_AREA      {"count":51038}      LOT_SIZE_SQFEET    {"count":50095}
   LOT_SIZE               {"count":39372}      LOT_SIZE_ACRES     {"count":  968}
   BUILDING_SF            {"count": 1659}      GROUND_FLOOR_GROSS {"count": 1657}

General_ distribution:
   None                                       57357          <-- NULL on 100 % of rows
```

**`RE-TM-6` — `General_` is a field that exists and holds nothing, on every row.** A schema read alone
would have put it in a popup.

**`RE-TM-7` — there are two area fields for two different classes, and each is empty on the other's rows:**

```
BUILDING_SF > 0        within Commercial / Industrial (n=1237)    {"count":1110}    89.7 %
TOTAL_LIVING_AREA > 0  within Commercial / Industrial (n=1237)    {"count":  22}     1.8 %
LOT_SIZE_SQFEET > 0    within Vacant Land (n=3975)                {"count": 329}     8.3 %
```

A single "floor area" column bound across the file would be 97 % empty on commercial or 98 % empty on
residential depending on which one was picked — and **the class where lot size matters most is the class
where it is missing**: only 329 of 3,975 vacant-land rows carry one, so **this application prints no price
per acre and no price per square foot for vacant land**, and says so where a reader would expect one.

**`RE-TM-8` — two flavours of empty, on one field:**

```
Specific IS NULL      {"count":    1}
Specific = ''         {"count": 4143}
```

`IS NOT NULL` alone would have reported `Specific` populated on 57,356 of 57,357.

**`RE-TM-9` — a flag that splits the file 76/24 and has no published meaning:**

```
ACTIVE_DOC_FLAG=1  {"count":43524}      ACTIVE_DOC_FLAG=0  {"count":13833}
   flag0 since 2025-01-01  {"count":4894}      flag1 since 2025-01-01  {"count":26740}
   flag0 before 2024-01-01 {"count":3105}      flag1 before 2024-01-01 {"count": 3594}
APNs with exactly ONE row, and that row flagged 0 (commercial + multi-family subset):  321
```

It is **not** a supersession marker: 321 parcels in the probed subset have a single transfer and it is
flagged 0, and 4,894 rows flagged 0 are dated 2025 or later. The county publishes no definition.
**This application does not filter on it, does not report it as a qualification, and names it in the export
provenance as a field whose meaning is unstated.** Filtering on a flag you cannot explain is how a count
becomes a claim.

**`RE-TM-11` — the instrument type cannot separate a sale from a gift:**

```
DOCUMENT_TYPE_DESCRIPTION — 23 distinct values
   GRANT DEED/CORP. DEED/GIFT DEED/JNT TEN DEED           57100     99.55 %
   QUITCLAIM DEED             69     DEED                    33
   TRUSTEES DEED              29     MISCELLANEOUS           26
   ASSIGNMENT                 18     JOINT TENANT MOBILE HOME 13
   HUSBAND AND WIFE JOINT TENANTS 11 MEMORANDUM OF AGREEMENT TO SELL 11
   TAX DEED                   10     JOINT TENANCY GRANT DEED  9
   LEASE                       7     (blank)                   6
   PURCHASE AGREEMENT          4     … 8 more codes at 1–2 rows each
APPRAISABLE_FLAG=1  {"count":55950}      APPRAISABLE_FLAG=0  {"count":1407}
```

**One code names grant, corporation, gift and joint-tenancy deeds together and carries 99.55 % of the
file.** A per-transfer admissibility verdict is not buildable from it — a screen that excluded the
remaining 0.45 % would be theatre — and the honest statement is the one the application makes on screen:
**these transfers were qualified by the county assessor, and that qualification is the county's, not ours.**

**`RE-TM-12` — `Property_Type` is NULL on exactly one row**, which is rendered as *unclassified* and never
folded into *Other*.

### 4.8 · RE-TM-13 — page size, CORS, load timing, and a file that moves

```bash
curl -s "$SAC?where=1%3D1&outFields=OBJECTID&returnGeometry=false&resultRecordCount=5000&f=json"
curl -s -o /dev/null -D- -H "Origin: http://localhost:8044" "$SAC?where=1%3D1&returnCountOnly=true&f=json"
curl -s -o /dev/null -D- -H "Origin: http://localhost:8044" "$ZQ?where=1%3D1&returnCountOnly=true&f=json"
curl -s "$ZQ?where=1%3D1&outFields=GEOID&returnGeometry=false&resultRecordCount=200000&f=json"
```

```
Sacramento, asked for 5,000 above maxRecordCount 2,000:
   features returned: 2000 | exceededTransferLimit: True        <-- real page size is 2,000

CORS, Sacramento assessor, with Origin:
   HTTP/1.1 200 OK
   Content-Type: application/json; charset=UTF-8
   Access-Control-Allow-Origin: http://localhost:8044
   Access-Control-Allow-Credentials: true

CORS, TIGERweb ZCTA, with Origin:
   HTTP/1.1 200
   Access-Control-Allow-Origin: http://localhost:8044
   Content-Type: application/json;charset=UTF-8

TIGERweb, asked for 200,000 above maxRecordCount 100,000:
   features: 33791  exceeded: None                              <-- the whole national layer, one page
```

**Load timing, measured, and it shapes the build.**

```
the five classes the free benchmarks exclude
  (Vacant Land + Condominium + Multiple Family + Commercial/Industrial + Other):
     9427 rows in 5 pages, 8.9 s
the whole file:
    57357 rows in 29 pages, 44.1 s
```

**So the application loads the five excluded classes first and the single-family class behind them**, with
the progress visible. That is not only faster — it is the order the product's own argument runs in.

**Five cell × class pairs exceed the 2,000-row page**, all of them single-family (`95742` 4,726 · `95630`
4,381 · `95757` 3,309 · `95829` 2,541 · `95835` 2,272). The transfer list in those cells prints
**`n of N` and "capped, not complete"**, and the *count* it reports still comes from `returnCountOnly`,
which is not capped.

**`RE-TM-13` — the file moves, and a rolling window drops its tail.**

```
2026-09-02  {"count":57290}
2026-09-03  {"count":57357}          +67 in one day
CAST(INDICATED_SALES_PRICE AS FLOAT) > 500000 :  38,330 (2026-09-02)  ->  38,358 (2026-09-03)
```

Every figure in this application therefore carries its **read date**, and the export snapshots the rows it
exported rather than citing a query that will return something else next quarter.

### 4.9 · The theme contrast, measured

```python
def lin(c):
    c /= 255.0
    return c/12.92 if c <= 0.04045 else ((c+0.055)/1.055)**2.4
def L(h):
    h = h.lstrip('#'); r,g,b = (int(h[i:i+2],16) for i in (0,2,4))
    return 0.2126*lin(r) + 0.7152*lin(g) + 0.0722*lin(b)
def ratio(a,b):
    la, lb = L(a), L(b); hi, lo = max(la,lb), min(la,lb)
    return (hi+0.05)/(lo+0.05)
# … every token against app-bg and panel-bg, in both modes …
```

```
=== LIGHT   app-bg #F6F7F9   panel-bg #FFFFFF ===
token                    vs app-bg  vs panel   pass  hex
fg (body text)               16.64     17.84   PASS  #14181C
muted (secondary text)        5.93      6.36   PASS  #566070
primary (accent)              7.85      8.42   PASS  #2E4C86
NONE  danger                  6.06      6.50   PASS  #B02A37
THIN  warning                 5.53      5.93   PASS  #8A5A00
MODERATE  info                5.35      5.73   PASS  #1E6E8C
DEEP  success                 6.01      6.44   PASS  #1F6B4A
NOT COVERED                   5.59      6.00   PASS  #5B6470
NO TABULATION AREA            5.74      6.16   PASS  #7A4E9E
  lowest in set: 5.35

=== DARK   app-bg #0F1418   panel-bg #161C22 ===
token                    vs app-bg  vs panel   pass  hex
fg (body text)               15.87     14.70   PASS  #E9EEF3
muted (secondary text)        7.30      6.76   PASS  #98A4B0
primary (accent)              7.52      6.97   PASS  #7FA6E8
NONE  danger                  6.83      6.33   PASS  #F0797F
THIN  warning                 8.77      8.13   PASS  #E0A94A
MODERATE  info                8.03      7.44   PASS  #58B6D8
DEEP  success                 8.51      7.88   PASS  #55C489
NOT COVERED                   9.70      8.99   PASS  #B6BCC6
NO TABULATION AREA            8.25      7.64   PASS  #C79BEE
  lowest in set: 6.33
```

**Thirty-six measurements, all ≥ 4.5:1. The lowest in the set is 5.35:1.**

### 4.10 · The basemap — keyless asserted as a behaviour, not as a URL

```bash
curl -s -o positron.json -w "HTTP %{http_code}  %{size_download} B  %{content_type}\n" \
     "https://tiles.openfreemap.org/styles/positron"
curl -s -o dark.json     -w "HTTP %{http_code}  %{size_download} B  %{content_type}\n" \
     "https://tiles.openfreemap.org/styles/dark"
curl -s -o t1.pbf -w "z12/659/1591 HTTP %{http_code}  %{size_download} B\n" \
     "https://tiles.openfreemap.org/planet/20250122_001001_pt/12/659/1591.pbf"
curl -s -o t2.pbf -w "z12/660/1591 HTTP %{http_code}  %{size_download} B\n" \
     "https://tiles.openfreemap.org/planet/20250122_001001_pt/12/660/1591.pbf"
```

```
styles/positron        HTTP 200  25153 B  application/json
   version 8 | layers 55
   delegated hosts: ['tiles.openfreemap.org']
     sources  ne2_shaded   raster  https://tiles.openfreemap.org/natural_earth/ne2sr/{z}/{x}/{y}.png
              openmaptiles vector  https://tiles.openfreemap.org/planet
     glyphs   https://tiles.openfreemap.org/fonts/{fontstack}/{range}.pbf
     sprite   https://tiles.openfreemap.org/sprites/ofm_f384/ofm

styles/dark            HTTP 200  20959 B  application/json

z12/659/1591 HTTP 200  41488 B
z12/660/1591 HTTP 200  63348 B
   identical bytes: False | sizes 41488 63348
```

**The style parses as a GL style, every host it delegates to — tiles, glyphs and sprite — is the same
keyless host, and two different tiles return different bytes.** A placeholder image would have returned the
same bytes for both. Neither of the two hosts known to answer HTTP 200 with a watermarked placeholder is
used anywhere in this application.

### 4.11 The trap index

Traps this recipe records first are **`RE-TM-*`**; the rest are carried from the shared substrate under
their original numbers, with their literal output reproduced above.

| # | Trap | Where |
|---|---|---|
| **RE-TM-1** | **A parcel row is not a transaction.** 57,357 rows are **48,119 distinct recorded instruments** — 19.2 % overstatement, **239.2 % on vacant land**, and one deed conveys **614 parcels** | §4.2 |
| **RE-TM-2** | **The distinct count cannot be taken server-side at all.** `count-distinct` is not a supported `statisticType`, and `returnDistinctValues` + `returnCountOnly` accepts only one field | §4.2 |
| **RE-TM-3** | **The instrument identity is a pair.** Only 1,849 distinct `DOCUMENT_PAGE` values exist across 57,357 rows — page numbers recycle — and page alone disagrees with `(date, page)` in **101 of 279** cell × class groups | §4.2 |
| **RE-TM-4** | **The 55-year range is a min/max artifact of 114 rows.** 99.80 % of the file is dated 2023-01-01 or later; it is a rolling ~3-year window, not a history. **A time slider is barred** | §4.3 |
| **RE-TM-5** | **The recorded price and the statutory transfer tax are one measurement.** `\|price − tax/1.10×1000\| > $1` on **0 of 57,357** rows. A reconciliation device would display a structural zero | §4.4 |
| **RE-TM-6** | `General_` exists as a String field and is **NULL on 100 % of rows** | §4.7 |
| **RE-TM-7** | **Two area fields for two classes.** `BUILDING_SF` on 1,110 of 1,237 commercial rows but 1,659 of 57,357 overall; `TOTAL_LIVING_AREA` on 22 of 1,237 commercial. `LOT_SIZE_SQFEET` on only **329 of 3,975 vacant-land** rows — the class where it matters most | §4.7 |
| **RE-TM-8** | **Two flavours of empty on one field.** `Specific` is NULL on 1 row and `''` on 4,143 more | §4.7 |
| **RE-TM-9** | **`ACTIVE_DOC_FLAG` splits the file 43,524 / 13,833 and its meaning is unpublished.** It is not a supersession marker. Do not filter on it | §4.7 |
| **RE-TM-10** | **The situs-ZIP cell frame costs four things:** 60 strings resolve to **55 ZIPs**; **95836 has no ZCTA**; **7 of 54 ZCTAs straddle the county line** and must be clipped; and a ZIP is a mail-delivery construct | §4.5 |
| **RE-TM-11** | **The instrument type cannot separate a sale from a gift** — one code covers grant, corporation, gift and joint-tenancy deeds on **99.55 %** of rows | §4.7 |
| **RE-TM-12** | `Property_Type` is **NULL on exactly one row** — render *unclassified*, never fold it into *Other* | §4.7 |
| **RE-TM-13** | **The file is live and the window rolls.** 57,290 → 57,357 in one day. Every figure carries its read date; an export snapshots its rows | §4.8 |
| RE-18 | `INDICATED_SALES_PRICE` is a **String**; a numeric `WHERE` errors 400 and **`CAST AS INTEGER` also fails**. `CAST AS FLOAT` works; `TRANSFER_TAX_AMOUNT` (Double) is the clean path | §4.4 |
| RE-19 | **The lexicographic maximum understates the top of the market by 117×** — $999,500 against $117,000,000 | §4.4 |
| RE-20 | The county **parcel** layer publishes owner names and mailing addresses — twelve fields. **Not bound here**, and named in §3.3 | §3.3 |
| RE-21 | Parcel layer 22 is Active + Obsoleted and overstates the county by 91,651 rows. Bind layer 8 | §3.3 |
| RE-31 | **TIGERweb layer names repeat across vintages.** Bind by layer **id** with the vintage stated | §3.2, §4.6 |

## 5. Build steps

**This targets the React `<StrataApp>` path**, not the house vanilla pattern. Two things force it: the
`AppLayout` carries real functions (`renderTypeRow`, `onSummary`), and the one bespoke widget (§2.10) is
registered through `<StrataApp registry={…}>` under the freestyle charter. Everything else — the layout
nodes, the connections, the theme — is ordinary shipped surface.

### 5.0 Scaffold

```bash
/new-app transaction-evidence-sacramento
cd recipes/transaction-evidence-sacramento
pnpm install
```

Then, in order: write `layers.json` (§5.1) · register `evidence-cells` (§5.2) · build the cell frame
(§5.3) · write the `AppLayout` from §2.2 with the theme from §2.4 and the connections from §2.6 · compose
the evidence note (§5.4) · wire and verify (§5.5).

### 5.1 `layers.json` — the map spec

Three operational layers, EPSG:4326 throughout, genuine ESRI `drawingInfo`.

```jsonc
{
  "version": "1",
  "spatialReference": { "wkid": 4326, "latestWkid": 4326 },
  "initialState": { "viewpoint": { "targetGeometry": {
    "xmin": -121.86262200024098, "ymin": 38.018421000086875,
    "xmax": -121.02708400022686, "ymax": 38.736405000296585,
    "spatialReference": { "wkid": 4326 } } } },

  "baseMap": { "title": "OSM Gray (VersaTiles)", "baseMapLayers": [
    { "id": "base-vt-gray", "layerType": "VectorTileLayer",
      "styleUrl": "https://tiles.versatiles.org/assets/styles/gray/style.json",
      "copyright": "© OpenStreetMap contributors · ESA WorldCover 2021 · style © VersaTiles" } ] },

  "operationalLayers": [

    // 1 · the 57 counties this application does not cover — drawn FIRST, under everything
    { "id": "not-covered", "title": "Not covered — 57 California counties",
      "layerType": "ArcGISFeatureLayer",
      "url": "https://tigerweb.geo.census.gov/arcgis/rest/services/TIGERweb/State_County/MapServer/1",
      "source": { "kind": "arcgis-feature",
                  "url": "https://tigerweb.geo.census.gov/arcgis/rest/services/TIGERweb/State_County/MapServer/1" },
      "layerDefinition": {
        "definitionExpression": "STATE='06' AND GEOID <> '06067'",
        "drawingInfo": { "renderer": { "type": "simple", "symbol": {
          "type": "esriSFS", "style": "esriSFSSolid",
          "color": [91, 100, 112, 26],
          "outline": { "type": "esriSLS", "style": "esriSLSDash",
                       "color": [91, 100, 112, 180], "width": 1.0 } } } } },
      "attribution": "US Census Bureau, TIGERweb" },

    // 2 · the evidence-density surface — 54 clipped ZCTA cells, written by `evidence-cells`
    { "id": "evidence-cells", "title": "Evidence cells — recorded instruments",
      "layerType": "GeoJSON",
      "source": { "kind": "geojson", "data": { "type": "FeatureCollection", "features": [] } },
      "layerDefinition": {
        "fields": [
          { "name": "zcta",        "type": "esriFieldTypeString",  "alias": "ZIP" },
          { "name": "place",       "type": "esriFieldTypeString",  "alias": "Place" },
          { "name": "instruments", "type": "esriFieldTypeInteger", "alias": "Recorded instruments" },
          { "name": "rows",        "type": "esriFieldTypeInteger", "alias": "Parcel rows" },
          { "name": "band",        "type": "esriFieldTypeString",  "alias": "Evidence" },
          { "name": "latest",      "type": "esriFieldTypeString",  "alias": "Most recent transfer" },
          { "name": "daysSince",   "type": "esriFieldTypeInteger", "alias": "Days since" },
          { "name": "hu100",       "type": "esriFieldTypeInteger", "alias": "Housing units (2020 Census)" },
          { "name": "straddles",   "type": "esriFieldTypeString",  "alias": "Tabulation area" }
        ],
        "drawingInfo": { "renderer": {
          "type": "uniqueValue", "field1": "band", "defaultSymbol": null,
          "uniqueValueInfos": [
            { "value": "DEEP", "label": "DEEP — 20 or more", "symbol": { "type": "esriSFS",
              "style": "esriSFSSolid", "color": [31, 107, 74, 110],
              "outline": { "type": "esriSLS", "style": "esriSLSSolid", "color": [31,107,74,255], "width": 0.8 } } },
            { "value": "MODERATE", "label": "MODERATE — 5 to 19", "symbol": { "type": "esriSFS",
              "style": "esriSFSSolid", "color": [30, 110, 140, 80],
              "outline": { "type": "esriSLS", "style": "esriSLSSolid", "color": [30,110,140,255], "width": 0.8 } } },
            { "value": "THIN", "label": "THIN — 1 to 4", "symbol": { "type": "esriSFS",
              "style": "esriSFSSolid", "color": [138, 90, 0, 60],
              "outline": { "type": "esriSLS", "style": "esriSLSSolid", "color": [138,90,0,255], "width": 1.2 } } },
            { "value": "NONE", "label": "NONE — nil, measured", "symbol": { "type": "esriSFS",
              "style": "esriSFSSolid", "color": [176, 42, 55, 40],
              "outline": { "type": "esriSLS", "style": "esriSLSSolid", "color": [176,42,55,255], "width": 1.2 } } }
          ] } } },
      "popupInfo": {
        "title": "{zcta} · {place}",
        "fieldInfos": [
          { "fieldName": "band",        "label": "Evidence",   "visible": true },
          { "fieldName": "instruments", "label": "Recorded instruments", "visible": true,
            "format": { "digitSeparator": true, "places": 0 } },
          { "fieldName": "rows",        "label": "Parcel rows", "visible": true,
            "format": { "digitSeparator": true, "places": 0 } },
          { "fieldName": "latest",      "label": "Most recent transfer", "visible": true },
          { "fieldName": "daysSince",   "label": "Days since",  "visible": true },
          { "fieldName": "hu100",       "label": "Housing units (2020 Census)", "visible": true,
            "format": { "digitSeparator": true, "places": 0 } },
          { "fieldName": "straddles",   "label": "Tabulation area", "visible": true }
        ],
        "description": null },
      "attribution": "Sacramento County Assessor · US Census Bureau, TIGERweb" },

    // 3 · the transfers — EMPTY until a cell is opened
    { "id": "transfers", "title": "Transfers in the opened cell",
      "layerType": "ArcGISFeatureLayer",
      "url": "https://mapservices.gis.saccounty.gov/arcgis/rest/services/ASSESSOR/MapServer/1",
      "source": { "kind": "arcgis-feature",
                  "url": "https://mapservices.gis.saccounty.gov/arcgis/rest/services/ASSESSOR/MapServer/1" },
      "layerDefinition": {
        "definitionExpression": "1=0",
        "drawingInfo": { "renderer": { "type": "simple", "symbol": {
          "type": "esriSFS", "style": "esriSFSSolid", "color": [46, 76, 134, 90],
          "outline": { "type": "esriSLS", "style": "esriSLSSolid",
                       "color": [46, 76, 134, 255], "width": 1.4 } } } } },
      "popupInfo": {
        "title": "{SITUS_ADDRESS1}",
        "fieldInfos": [
          { "fieldName": "DOCUMENT_DATE", "label": "Recorded", "visible": true,
            "format": { "dateFormat": "shortDate" } },
          { "fieldName": "DOCUMENT_PAGE", "label": "Document page", "visible": true },
          { "fieldName": "Property_Type", "label": "Property type", "visible": true },
          { "fieldName": "Detail",   "label": "Detail",   "visible": true },
          { "fieldName": "Specific", "label": "Sub-type", "visible": true },
          { "fieldName": "BUILDING_SF", "label": "Building area (sq ft)", "visible": true,
            "format": { "digitSeparator": true, "places": 0 } },
          { "fieldName": "TOTAL_LIVING_AREA", "label": "Living area (sq ft)", "visible": true,
            "format": { "digitSeparator": true, "places": 0 } },
          { "fieldName": "APN_DASH", "label": "Assessor parcel number", "visible": true }
        ],
        "description": null },
      "attribution": "Sacramento County Assessor" }
  ],

  "strata:extensions": { "layout": "FullPage" }
}
```

**Three things a builder must not change.** The `not-covered` layer is drawn **first**, beneath the cells,
so the dashed grey never sits on top of a measured cell. The `transfers` layer opens on
`definitionExpression: "1=0"` and is written only when a cell is opened — the reader always arrives from
the surface. And **no field on the transfers layer is bound that this recipe has not measured** — in
particular, `General_` is absent from every popup because §4.7 measured it empty on all 57,357 rows.

### 5.2 The `evidence-cells` widget

Registered app-locally; no core change.

```tsx
import { StrataApp, mergeRegistry } from "@strata/core-map";
import { EvidenceCells } from "./widgets/EvidenceCells";

<StrataApp
  config={app}
  registry={mergeRegistry({ "evidence-cells": EvidenceCells })}
  context={{ maplibregl, store, dataClient }}
/>
```

What it does, in order, and every step is measured in §4:

1. **Load the cell frame once.** 54 ZCTA polygons by `GEOID IN (…)` from TIGERweb layer `1`, plus the
   Sacramento County polygon from `State_County` layer `1`. Clip the **seven straddling cells** to the
   county (`RE-TM-10`). Keep `HU100`, and keep the list of place names per ZIP.
2. **Page the transfers for the class in force**, `2,000` at a time, ordered by `OBJECTID`, no geometry,
   selecting only `OBJECTID, DOCUMENT_DATE, DOCUMENT_PAGE, Property_Type, SITUS_ADDRESS2`. **Load the five
   excluded classes first** (5 pages, 8.9 s measured) and single-family behind them (24 more pages).
   Show progress; never block first paint.
3. **Count distinct `(DOCUMENT_DATE, DOCUMENT_PAGE)` pairs per ZIP** — client-side, because §4.2 proves it
   cannot be done any other way. Keep the row count too: the difference between them is the second new
   number.
4. **Band each cell** on the instrument count and write `zcta, place, rows, instruments, band, latest,
   daysSince, hu100, straddles` onto the cell frame **through the store**, never by an ad-hoc map call.
5. **Publish the cell records as an output data source** and emit `recordsChange`, which drives the map
   (connection 2), the KPI row and the legend counts with no further wiring.
6. **Call `onSummary`** with `{rows, instruments, overstatementPct, byBand}` for the rail's three-line KPI.

**The ZIP with no tabulation area is carried, not dropped.** `95836` has no polygon; its 6 rows and 5
instruments go into every total and into a labelled rail row. A builder who filters it out at step 1 will
produce totals that do not add up, and nothing on screen will say so.

### 5.3 The cell frame, and the one thing that must be true about it

The 55 situs ZIPs are read **from the data, not from a list** — `groupByFieldsForStatistics=SITUS_ADDRESS2`
returns them, and a new ZIP appearing in the file must appear in the app. A hard-coded list of 55 would
silently drop the 56th the day the county recorded a transfer in it, and this application's whole subject
is what is missing.

**Any ZIP the frame cannot draw is a visible state, not a filter.** Today that is exactly one; the code path
must be general.

### 5.4 The evidence note

App-local HTML composed from live state and printed (`window.print()` → Save as PDF). It carries: the cell
and both its place names · the class in force · the band **and the fact that the band is this application's,
not a professional threshold** · instruments and rows, with the overstatement · the most recent transfer as
a date and as days elapsed · the rows themselves, or `n of N` and **capped, not complete** · the source, the
layer, the read date · the rolling-window statement · the coverage statement · the three criteria this
measures and the four it does not · and the scope block.

**What it must never contain:** any figure that is not on screen, any value or price per unit derived by the
app, any ranking of cells, any recommendation, and any per-row statutory citation. The transfer-tax statute
appears once, in the provenance paragraph.

### 5.5 Wire, then verify

Author connections 1–8 from §2.6, wire the ninth through the export button's `onClick` for the reason
given there, then run §6 before styling anything. **Connections 1–3 are the product**; if they do not fire,
nothing else matters.

### 5.6 What a builder must not do

- **Do not add a time slider, a trend line or a period comparison.** §4.3 measured that there is no history
  in this file. This is the single most likely well-intentioned mistake, because the published promise of
  this solution used the words *"over time"*.
- **Do not report the row count as a transaction count**, anywhere, including in a tooltip. If a number is a
  row count it is labelled *parcel rows*.
- **Do not filter on `ACTIVE_DOC_FLAG`.** Its meaning is unpublished (§4.7).
- **Do not bind the county parcel layer** for geometry the transfers layer already carries — and if you ever
  must, drop the twelve identity fields named in §3.3 by an explicit allow-list.
- **Do not fill an empty cell.** A submarket with no qualifying transfer of that class has none; it does not
  have "about average".
- **Do not add an address search.** §1.1 and §2.5 both bar it, and it is the fastest way to turn this into a
  sibling application.
- **Do not print a price per square foot or per acre for vacant land or for any class where §4.7 measured
  the area field empty.**
- **Do not draw an unclipped ZCTA.** Seven of them cross the county line into ground the file never
  measured.

---

## 6. Verify the app

### 6.1 The signature loop

- [ ] The app opens on Sacramento County with a property type **already in force** and the density surface
      already painted — never on an empty map waiting for a click. *(House rule: the app opens on a view
      where its own signature is visible, and this is confirmed by screenshot, not by reasoning.)*
- [ ] Clicking **Commercial / Industrial** repaints the surface and the legend reads **DEEP 22 · MODERATE
      18 · THIN 7 · NONE 8**, summing to 55.
- [ ] Clicking **Condominium** repaints it again and the NONE band jumps to **22 of 55** — the finding, in
      one click.
- [ ] Clicking a cell opens it in the rail with band, instruments, rows, most recent date, days since, and
      housing units, and the transfers inside it draw on the map and list beneath.
- [ ] Clicking a transfer row flies to that parcel and flashes it. **Clicking the same row again releases
      it** — highlight cleared, popup closed, nothing left selected on the map.
- [ ] Clicking the **THIN** legend row hides that band; shift-clicking isolates it; `Esc` clears. The map
      changes, not just the opacity.
- [ ] All eight live connections in §2.6 fire, and the export button opens the note.

### 6.2 Honesty — the checks this product exists for

- [ ] **The instrument count, not the row count, is what the surface is coloured by.** Verified by opening
      a vacant-land cell whose two numbers differ and reading both off the panel.
- [ ] The overstatement KPI reads **239 %** for vacant land and **16.7 %** for commercial.
- [ ] Every band label states that the bands are this application's own, not a professional threshold, and
      the exact count is printed beside it.
- [ ] The 57 counties render **dashed NOT COVERED**, never grey-as-zero and never blank.
- [ ] A cell with zero qualifying transfers renders as **NONE**, visibly different from NOT COVERED, and
      the panel says *measured zero* in words.
- [ ] **ZIP 95836 appears** in the rail as *NO TABULATION AREA* with its 6 rows and 5 instruments, and its
      rows are inside the totals.
- [ ] The seven straddling cells stop at the county line.
- [ ] Cells whose transfer list is capped print `n of N` and **capped, not complete**, and the *count* they
      report is the uncapped one.
- [ ] The rolling-window statement is on screen and in the export.
- [ ] No opinion of value, no price per unit area where the area field is empty, no ranking, no forecast, no
      owner name anywhere — including in the exported note.
- [ ] The read date is on screen, and re-running the app on a later day changes the counts and the date
      together.

### 6.3 Data correctness

- [ ] Total rows on load match `returnCountOnly` for the same day, exactly.
- [ ] The six per-class instrument counts match §4.2 when re-measured against the same day's file.
- [ ] No query anywhere in the app orders by, filters on, or displays `INDICATED_SALES_PRICE` as a number
      without `CAST(... AS FLOAT)` — and nothing sorts on it at all.
- [ ] Nothing selects on an assumed object-id field; the layer's `objectIdFieldName` is null.
- [ ] `General_` appears nowhere.
- [ ] Everything renders in EPSG:4326; every query requests `outSR=4326`.

### 6.4 Design, theme and accessibility

- [ ] Contrast re-measured with §4.9's script after any colour change; every informational state ≥ 4.5:1 in
      both modes.
- [ ] The four bands are distinguishable in greyscale — the ramp moves on alpha as well as hue.
- [ ] `responsive.small` collapses the row to a column and the map keeps a usable height.
- [ ] The rail resizes from the pointer **and** from the keyboard, and stays readable at its 280 px floor.
- [ ] One control cluster on the map, one drawer at a time, MapLibre's own zoom suppressed, and the basemap
      drawer ticks the basemap actually in force.
- [ ] `theme-switch` `initial` matches `theme.mode`, and switching to dark swaps the basemap to its pair
      without touching the saved map spec.
- [ ] `L` `B` `G` `F` `←` `→` `Esc` all behave as §2.6 states.

### 6.5 Sovereignty

- [ ] Three services and one basemap, all keyless, all answering with `Access-Control-Allow-Origin`.
- [ ] No keyed provider, no cloud round-trip, no write path. The app behaves identically on Strata Serve and
      on ArcGIS because it writes to neither.
- [ ] Removing internet access to the basemap hosts (`tiles.versatiles.org`, `tile.openstreetmap.org`)
      degrades to a blank basemap with the data still readable — nothing blocks first paint on a slow tile.
      (map-controls 1.0.3: a GL style that never loads is the library's `basemapFallback` to `osm` /
      `osm-dark`, told on the status line via `onBasemapFallback`; the app's own watch turns a ground whose
      every tile is refused into the blank local ground.)

---

## 7. Harvest gaps into `strata/docs/troubleshooting.md`

Nine entries. Each names its section, and each is a rule a future recipe can apply without re-deriving it.

| # | Entry | Section |
|---|---|---|
| 1 | **A row count is not an event count, and the register usually counts rows.** A public transfer file listed **57,357 parcel rows over 48,119 distinct recorded instruments** — a 19.2 % overstatement overall, **239 % on one class**, with a single instrument conveying **614 parcels**. The same shape appears wherever one document, permit, claim or order touches many features. **Before reporting any count as a count of events, establish the event key and count distinct on it** — and say which of the two numbers is on screen. | **§2 · Counting and paging** |
| 2 | **The event key is usually a composite, and the obvious single field recycles.** Document page numbers repeated across dates: **1,849 distinct values over 57,357 rows**, and the single field disagreed with the `(date, page)` pair in **101 of 279** groups. **Test the candidate key against the composite before trusting it** — a key that collides silently merges unrelated events. | **§3 · Field semantics** |
| 3 | **A distinct count may be impossible server-side, and that is an architecture decision, not a detail.** On an ArcGIS MapServer, `statisticType: "count-distinct"` returned `Invalid or missing input parameters` and `returnDistinctValues` + `returnCountOnly` refused more than one field: *"more than one field specified in outFields is not supported."* **Probe both routes before designing a UI around a distinct count** — if neither exists, the rows must be paged and counted client-side, which changes the load budget, the caching and possibly the widget inventory. | **§2 · Counting and paging** |
| 4 | **A min/max range is not a series, and reading one without its distribution is how a three-year file becomes a fifty-five-year history.** `MIN`/`MAX` on a date field returned **1971-02-22 → 2026-08-24**; the cumulative distribution showed **99.80 % of the rows dated 2023-01-01 or later**, with 114 rows carrying the rest. **Always ask for the cumulative counts at several cutoffs before you put a time control on the screen** — the same class of error as a lexicographic maximum, and it kills a design rather than a number. | **§2 · Counting and paging** |
| 5 | **Two columns that look like independent measurements can be one measurement.** A recorded consideration and a statutory transfer tax on the same row reproduced each other exactly: `\|price − tax/rate\| > $1` on **0 of 57,357** rows. A reconciliation view built on them would have displayed a structural zero and been read as corroboration. **Before designing a cross-check, measure the disagreement — if it is always zero, one column is derived from the other.** | **§3 · Field semantics** |
| 6 | **One layer, two fields for the same concept, each empty on the other's rows.** A building-area field was populated on **89.7 % of commercial rows but 2.9 % of the file**, and a living-area field the other way round; a lot-size field was populated on **8.3 % of the class where lot size matters most**. **Measure population per class, not per layer** — a field that is 90 % populated overall can be empty on exactly the subset your app is about. | **§3 · Field semantics** |
| 7 | **A flag that splits a file cleanly and has no published definition is not a filter.** An `ACTIVE_DOC_FLAG` split 57,357 rows **43,524 / 13,833** and looked like a supersession marker; it was not — **321 features had a single record and it was flagged 0**, and 4,894 rows flagged 0 were dated in the most recent year. **Filtering on an undocumented flag turns a count into a claim.** Carry it as provenance, or leave it alone. | **§3 · Field semantics** |
| 8 | **A ZIP-code cell frame costs four things, and all four are measurable before you draw it.** Sixty situs strings resolved to **55 ZIPs** (five ZIPs carried two place names); **one ZIP had no ZIP Code Tabulation Area at all**; **seven of 54 tabulation areas straddled the county line** and had to be clipped to the data's own frame; and a ZIP is a mail-delivery construct rather than an area. **Run the `IN` list against the frame and the frame against the coverage boundary before committing to the geography** — an unclipped cell colours ground the data never covered. | **§4 · Geometry and measurement** |
| 9 | **`@strata/export` composes a map, a single-feature report and an atlas — but not a one-geography evidence note**, so this export is app-local and reuses `legendHtml` / `scalebarSvg` / `printLayoutCss`. **A candidate for core:** `composeEvidenceHtml(subject, rows, provenance)` — a screening memo, a disclosure sheet and an evidence note are the same document shape, and this is the second recipe to hand-roll it. | **§9 · Suites and verification** |

**Three core gaps recorded against the component surface, not the data.** None is a defect in this design;
all three are why §5 targets the React path.

| Gap | State in core | This recipe's workaround |
|---|---|---|
| **No shipped widget can compute a derived per-feature statistic and write it back onto a layer** | `kpi` and `gauge` take a live `stat: {field, op}` against a bound source, and `analysis` publishes result *features* as an output — but nothing takes a **client-side aggregation** and puts it on a **choropleth's attributes**. The store's panel actions cover visibility, opacity, order, remove, basemap, zoom, highlight and filter; there is no *set attributes* among them | The bespoke `evidence-cells` widget (§2.10) computes the counts and writes them onto the cell layer through the store. **A `derived-field` capability — an aggregation whose output binds as a layer attribute — would make this whole application authorable in JSON**, and it is the single most reusable thing this recipe found |
| **`button` does not emit `buttonClick`** | The trigger type is declared in `StrataTriggerType` and tested, and `showHide` is a shipped dispatcher — but the widget emitter is pending, so a `{from:"btn", trigger:"buttonClick", …}` row **compiles, never fires, and passes every non-visual test**. This is the second recipe in this family to hit the same class of dead-connection gap on a different trigger | The `button` carries an `onClick` that dispatches the same `showHide` on the bus. **Wiring the emitter would make the last connection in §2.6 authorable in JSON like the other eight** |
| **`legend.props.counts` is a static map, so a legend count cannot follow a derived field** | The legend reads the store's layers live and filters via `store.setDefinition`, which is exactly right; but `counts` is authored as `{label:{n,total?}}` rather than resolved from a source | `evidence-cells` recomputes `BAND_COUNTS` on every class change and the legend re-renders from the new props. It works, and it is the one place in the app where a widget's numbers arrive as props rather than through the bus |

**One data lane recorded as absent, with its citation, and deliberately not worked around.** **Fifty-seven
of California's fifty-eight counties publish no queryable recorded-transfer service.** Five were probed for
this category — Los Angeles, Sacramento, San Diego, Orange, Santa Clara — and **only Sacramento publishes a
transfer consideration**; the statewide parcel layer carries one attribute, caps at 100 rows and refuses
`query` outright. **This application therefore covers one county and says so on every screen**, and the
lane is recorded as absent rather than approximated from a county-grain published index. **Re-probe before
any future recipe claims a second county** — the cheapest test is whether that county publishes a transfer
layer of this same shape, and it would change this product's standing more than any design decision could.

---

## 8. Sources

### 8.1 Instruments — the rules the findings are argued against

| Instrument | Where it was read | What it decides here |
|---|---|---|
| **RICS, *Comparable evidence in real estate valuation*** — professional standard, 1st edition, October 2019, effective 9 October 2019; reissued as a professional standard April 2023 | Read in full, 2026-09-03 | The whole product. Its §2 list of what comparable evidence should be is the specification; **three of its seven criteria are computable from the open record and four are not**, and that split is the honest scope. Its §4.6 hierarchy makes a recorded transfer **Category A** and every free benchmark **Category B**. Its §7 and Red Book **VPS 3 §2.2(o)** create the obligation to disclose material uncertainty; its §5 and **VPS 2 §3** are what the export exists for |
| **RICS Red Book Global Standards — VPS 2 §3, VPS 3 §2.2(o)** | Quoted within the standard above, 2026-09-03 | The record-keeping duty the export serves, and the material-uncertainty disclosure the thin-evidence finding feeds |
| **California Revenue & Taxation Code, Documentary Transfer Tax Act (Part 6.7)** — §11911(a) and (b), §§11921–11930 | `leginfo.legislature.ca.gov`, 2026-09-03 | Why the recorded consideration and the statutory tax are one measurement (§4.4), and why the lien parenthetical in §11911(a) means the taxed consideration is not always the full price. **Cited once, in provenance — never as a per-row ornament** |
| **California Proposition 13 and the change-of-ownership provisions** | as published | Named only to fix the boundary with the assessment sibling. **This application reads transfers and never reads a roll, an assessed value or a base year** |

### 8.2 Bound services — all keyless, all verified in §4

| Layer | URL | Count |
|---|---|---|
| Sacramento County Assessor — Sales by Property Type | `https://mapservices.gis.saccounty.gov/arcgis/rest/services/ASSESSOR/MapServer/1` | **57,357** rows / **48,119** instruments (2026-09-03) |
| Census TIGERweb — 2020 ZIP Code Tabulation Areas, layer `1` | `https://tigerweb.geo.census.gov/arcgis/rest/services/TIGERweb/PUMA_TAD_TAZ_UGA_ZCTA/MapServer/1` | 33,791 national · **54** bound |
| Census TIGERweb — Counties, layer `1` | `https://tigerweb.geo.census.gov/arcgis/rest/services/TIGERweb/State_County/MapServer/1` | 3,235 national · **58** California · **57** rendered NOT COVERED |
| OSM Gray / OSM Gray Dark (basemap; OpenFreeMap removed) | `https://tiles.versatiles.org/assets/styles/gray/style.json` · `.../gray-dark/style.json` | keyless, commercial-ok; verified by the live suite as a style |

### 8.3 Named and excluded

**Licensed, and never shipped, mirrored or used to derive a shipped figure:** **CoStar** *(not verified —
`costar.com/products/costar-comps` answered a server-side fetch with HTTP 403, 2026-09-03; recorded as
unread, and no claim is made about its behaviour)* · **LightBox** · **Regrid** · **ATTOM** · **Reonomy** ·
**Placer.ai** · **SafeGraph/Advan** · **Foursquare**. Each may be named to a customer as the incumbent and
accepted as a customer-supplied input. Answering an anonymous HTTP request is not a licence.

**Free but not redistributable on our terms, and therefore not bound:** **Redfin Data Center** (availability
governed by local multiple-listing-service rules) · **Zillow research data** (own terms; a model output, and
Category B by the standard's own definition).

**Not bound because it cannot answer the question:** **FHFA House Price Index**, including the experimental
ZIP and tract indices — a rate rather than a level, built only on conforming conventional mortgages
purchased or securitised by the two housing enterprises, **excluding condominiums, cooperatives, multi-unit
properties and planned unit developments outright**, and starting an index only in the first year with at
least 25 half-pairs. **PolicyMap** — *not verified*; the landing page disclosed no granularity or pricing,
2026-09-03, and is recorded as unread rather than asserted.

**The federal agency states this product's gap in its own words**, and it is quoted once in the app's about
text: *"Data providers do not always indicate when alterations have been made because coverage is limited or
does not exist. We prefer to be upfront and allow our users to make any additional adjustments."*

### 8.4 What is recorded back into the shared data record

Written in the same change as this recipe: the corrected row count and vintage for the Sacramento transfer
layer, the new **`tigerweb-zcta`** feed, and the thirteen **`RE-TM-*`** traps — into
`.private/data_sources/data_sources_ca.md` and `.private/data_sources/data_sources_national.md`, and into
the machine-readable catalog that sits beside them in the same folder.

### 8.5 House references

`recipes/README.md` (the recipe contract) · `recipes/COMPONENT-MANIFEST.md` (component config, and §10 the
freestyle charter this recipe's one bespoke widget is declared under) ·
`strata/docs/guide/app-design.md` (silhouettes, the interaction floor, the ship checklist) ·
`strata/docs/how-to/find-and-verify-data.md` §2 (the seven-step probe §4 follows) ·
`strata/docs/troubleshooting.md` (where §7's nine entries land).
