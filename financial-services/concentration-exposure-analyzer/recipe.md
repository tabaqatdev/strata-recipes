# Recipe — Concentration & Exposure Analyzer (Financial Services)

**Template:** `ranked-list` — the silhouette is **"the limit ledger"**: buckets ranked by utilisation of the
line that binds them, breaches pinned to the top, beside a hero map that answers back. The rank **order**
is the product (§2).

**State: Researched.** §1 is page-verified, §3 and §4 are probed against live services with literal output,
and §5 builds. Everything a builder needs is in this file: the layout skeleton is written out, the
boundaries are restated as rules, and every probe response is pasted here rather than cited.

**Published brief** — verbatim from [tabaqat.net/solutions/financial-services](https://tabaqat.net/solutions/financial-services),
read 2026-08-13:

> **Concentration & Exposure Analyzer** · Status: **Soon**
> "Geographic credit, sector and real-estate concentration against limits"
> Standard: **Basel geographic concentration**

> **§1 corrects that standard line, and the correction shapes the whole app.** There is no Basel
> *geographic* concentration limit. The Basel large-exposures standard is single-counterparty and
> connected-counterparty only; geography and sector concentration live in **Pillar 2**, assessed through
> the bank's own ICAAP and its supervisor's review. Geographic concentration is therefore governed by a
> line **the bank wrote for itself and must defend**, not by one a regulator set — which is exactly why an
> app that makes the line, its denominator and its utilisation legible has something to sell.

**Language: English only.** The app ships one language. There is no language switcher, no second locale,
no RTL mirroring, and no bilingual field alias, popup label, legend label, KPI caption, chip, export header
or PDF string. Text direction is LTR throughout. This is a product decision, recorded as one in the §2.11
capability sweep rather than left as an omission.

> **Scope — honest, and these are hard constraints, not preferences.** This is an **analytics layer over
> the bank's own data — not a core banking system and not a system of record**, deployed **on-prem behind
> the customer's perimeter and SSO**. The exposure book, the sector taxonomy and **the limits themselves**
> are the customer's and are confidential; public data supplies only the geography the concentration is
> reported by and the industry code list it is bucketed on. The template's book and limits are
> **synthetic, seeded and labelled on screen**; public data is **never** synthesized. **Analytics only** —
> no per-feature write path, and team-level views rather than per-user row entitlements, until the
> auth/editing release. Freshness is **refresh, not streaming**. Full statement of each boundary and what
> it forbids here: §2.3.
>
> **Note the substrate asymmetry, because it is load-bearing.** Unlike its neighbours in this family, this
> app gets almost nothing from open data: the book *and* the limits are both the customer's. That makes
> the generated demo book structural rather than decorative — the app cannot be shown at all without one —
> and it puts the whole weight of §4 on two public objects: the **reporting geography** and the
> **industry classification**. Both are probed here, and both turned out to carry traps that decide the
> design.

---

## 1. Study — RESEARCHED 2026-08-17

*Every external claim below carries the URL it was read from and the date; where a page could not be
retrieved, that is said in place of the claim. Those citations are reconciled in §8. §3 and §4 have since
been paid — every source named below is probed, with its literal output — so this recipe is **Researched**
and `/recipe` may run it.*

### 1.a The one business question

> **Which exposure bucket is closest to its own appetite limit — and how much new business fits in that
> bucket before the line is crossed?**

**The decision it drives:** *whether to write the next loan in that bucket* — approve it, price it up, push
it to a different geography or sector, or stop. That decision is made weekly by a portfolio manager and
ratified quarterly by a board risk committee; it is not a disclosure exercise and it is not a hazard
question.

**What the app is therefore ranked by.** Not size. The largest bucket is almost never the problem; the one
at 96 % of its line is. The rank order *is* the product, and it is ordered by **utilisation of the binding
line**, breaches pinned to the top.

### 1.b The rules and obligations that actually decide it — and the correction they force

Four different regimes put a number on "too concentrated", they use **four different denominators**, and
only one of them is a limit. This is the single most important finding in this study.

| Regime | What it measures | Denominator | The number | Is it a limit? |
|---|---|---|---|---|
| **Basel large exposures (LEX)** — BCBS *Supervisory framework for measuring and controlling large exposures*, in force 1 Jan 2019 | one counterparty, or a group of **connected** counterparties | **Tier 1 capital** | reportable at **≥ 10 %**; hard limit **25 %** (**15 %** for a G-SIB's exposure to another G-SIB); report the **20 largest** regardless | **Yes — a hard limit** |
| **US interagency CRE concentration guidance (2006)** — OCC Bulletin 2006-46 / Fed SR 07-1 / FDIC | construction & land; total non-owner-occupied CRE | **Total risk-based capital** | C&D **≥ 100 %**; total CRE **≥ 300 %** *and* CRE growth **≥ 50 % over 36 months** | **No — a supervisory screening criterion** |
| **OCC *Concentrations of Credit*, Comptroller's Handbook v2.0 (Oct 2020)** — OCC Bulletin 2020-90 | any concentration an examiner assesses | **Tier 1 capital *plus* the ACL** (with a CECL-transition subtraction to avoid double-counting the ACL) | no single threshold; a measurement convention | **No — a measurement convention** |
| **The bank's own board-approved appetite statement** | whatever the board chose to bucket by — geography, sector, product, collateral type | frequently **% of total loans** or % of the segment, *not* capital at all | whatever the board wrote, usually with an amber sub-limit under the red one | **Yes — and it is the only limit the bank itself chose** |

Verified: BIS FSI executive summary of the large exposures standard,
[bis.org/fsi/fsisummaries/lex.htm](https://www.bis.org/fsi/fsisummaries/lex.htm), read 2026-08-17 — "*the sum
of all exposure values of a bank to a single counterparty or to a group of connected counterparties*" must
not exceed "*25 % of the bank's Tier 1 capital*", reportable at 10 %. · OCC Bulletin 2006-46,
[occ.gov/news-issuances/bulletins/2006/bulletin-2006-46.html](https://www.occ.gov/news-issuances/bulletins/2006/bulletin-2006-46.html),
read 2026-08-17 — the two criteria verbatim, both on "*total risk-based capital*", and the explicit
disclaimer "*The guidance does not establish specific limits on CRE lending; rather, it describes sound risk
management practices.*" · OCC Bulletin 2020-90,
[occ.treas.gov/news-issuances/bulletins/2020/bulletin-2020-90.html](https://www.occ.treas.gov/news-issuances/bulletins/2020/bulletin-2020-90.html),
read 2026-08-17 — "*Concentrations are calculated as a percentage, using tier 1 capital plus either the
allowance for loan and leases losses or the allowance for credit losses (ACL), as appropriate, as the
denominator.*" (The 983 KB handbook PDF itself would not parse on fetch; the bulletin carries the operative
sentence and is cited in its place.)

**The correction this forces on the published standard line.** The brief above names the standard as *Basel
geographic concentration*. **There is no such Basel limit.** The LEX standard is single-counterparty and
connected-counterparty only; geography and sector are explicitly *outside* it. Geographic and sector
concentration live in **Pillar 2** — the risks "*not fully captured*" by the Pillar 1 capital charges, which
assume a reasonably well-diversified portfolio, and which are therefore assessed through the bank's **ICAAP**
and the supervisor's **SREP** (BIS FSI Pillar 2 executive summary,
[bis.org/fsi/fsisummaries/pillar2.htm](https://www.bis.org/fsi/fsisummaries/pillar2.htm), read 2026-08-17:
concentration risk "*refers to risks arising from a concentration of business in, for instance, a particular
geography, sector or products*").

This does not invalidate the solution — it sharpens it. **Geographic concentration is governed by a limit
the bank wrote for itself and must defend to a supervisor, not by a limit a regulator set.** That is exactly
why an app that makes the limit, its denominator and its utilisation legible has something to sell: the
number is not looked up, it is *argued*. The app must therefore distinguish, on screen, **three kinds of
line** — a hard regulatory limit, a supervisory screening trigger, and a board appetite limit — because
crossing each means something entirely different, and **no product reviewed below draws that distinction**.

*Not page-verified, flagged for §8:* a Boston Fed supervisory research paper (SRA 24-01, 2024) is reported
in search results to describe target limit-utilisation rates of **70–80 %** with **soft (amber) / hard (red)**
thresholds; the PDF returned HTTP 403 to our fetch. Treat the amber/red convention as **practitioner folklore
until read**, and do not hardcode band edges to it.

### 1.c The incumbent landscape — page-verified, and the shape of the gap

Ten products and two categories of tooling were read on 2026-08-17. The finding is a clean split:

**(1) Systems that track limit utilisation — and do not map.**
Oracle **Banking Enterprise Limits and Collateral Management** is the closest functional incumbent: a
"*single source for managing online, real-time exposure across the enterprise*" with enterprise-wide limit
definition, utilisation tracking and breach tracking, monitoring exposures "*by customer, business line,
product, and industry in real time*". Its documentation defines utilisation as "*a change in the Facility
Available Amount*" and its selling point as "*The remaining available limit is always clear, preventing
over-commitment*"
([docs.oracle.com …/facility-utilization.html](https://docs.oracle.com/en/industries/financial-services/banking-limits-collateral-management-cloud-service/14.8.1.0.0/ecell/facility-utilization.html),
read 2026-08-17; the oracle.com product page and the exposure-management brief both returned HTTP 403, so
the dimension list is search-surfaced from Oracle's own pages rather than page-read). **Geography is not among
its dimensions and there is no map anywhere in it.** Headroom exists in this class of system — in currency,
at facility and customer grain, for a credit officer drawing down a line. It does not exist per geography,
and it is never expressed in units of new business.

**(2) Portfolio models that quantify concentration — and stop at capital.**
Moody's *Analyzing concentration risk in credit portfolios*
([moodys.com …/analyzing-concentration-risk-in-credit-portfolios.html](https://www.moodys.com/web/en/us/insights/portfolio-management/analyzing-concentration-risk-in-credit-portfolios.html),
read 2026-08-17) splits concentration into **name** concentration and **segment** concentration — the latter
being "*imperfect diversification across systematic components of risk, namely geography and industry
factors*" — measured through the GCORR correlation model, with a worked "*capital relief of 21 % when
removing concentration impact*". The page **does not mention limits, limit utilisation, headroom, or any map
or spatial view**. RiskFrontier's risk-based limit-setting utility (search-surfaced, not page-read) sets
limits on *risk contribution*, which is a capital-allocation answer, not a ledger a portfolio manager reads
before writing a loan.

**(3) The one benchmark that genuinely maps concentration — and it is an insurance product.**
Moody's/RMS **ExposureIQ**
([moodys.com …/intelligent-risk-platform/exposureiq.html](https://www.moodys.com/web/en/us/who-we-serve/insurance/intelligent-risk-platform/exposureiq.html),
read 2026-08-17) offers "*interactive map tools to help you visualize exposure areas in real time*", thematic
mapping over hazard layers, and "*reporting of global exposure concentrations and hot spots*", helping users
"*proactively manage organization-wide risk concentrations and hot spots*". Its limit language stops at
"*advanced portfolio-level reporting to align with your business risk thresholds while adhering to risk
tolerance guidelines*" — **alignment, not breach reporting**. It is sold to **insurers and reinsurers** for
catastrophe accumulation, not to a bank credit-risk function, and its organising object is an event footprint,
not an appetite line. This is the sharpest single result of the study: **the one product that maps
concentration stops at the hot spot; the products that know about limits cannot draw a map.**

**(4) Community-bank CRE concentration dashboards — ratios, charts, no geography.**
Qualtik's dynamic CRE dashboards give "*a dynamic configurable view of key CRE portfolio metrics*",
"*real-time concentration management and analysis*", "*an asset list featuring key information for any
segment of a concentration*", and collapse monthly reporting "*from two days each month to minutes*"; risk is
shown through "*interactive charts, heat maps, and graphs*" — **no map or geographic view is described**
([prnewswire.com …/dynamic-cre-dashboards-from-qualtik](https://www.prnewswire.com/news-releases/dynamic-cre-dashboards-from-qualtik-301333729.html),
read 2026-08-17; qualtik.com itself failed DNS resolution on two attempts from this network, so the vendor's
own site is cited via its press release and search-surfaced page text). Abrigo and The Baker Group publish
the same practice as content (both pages returned 502 / 503 to our fetch and are **not** cited as verified).

**(5) The tools that *do* map bank lending — and map it for a different regulator.**
GeoDataVision: "*Mapping creates geographic pictures of your loans and deposits as well as competitor loans
and deposits and branch locations*", with assessment-area maps built to "*all regulatory standards for your
CRA Public File*" and census-tract income classifications
([geodatavision.com/mapping-products-and-services](https://geodatavision.com/mapping-products-and-services/),
read 2026-08-17). Caliper **Maptitude** for banking: HMDA compliance, "*CRA maps that verify HMDA
compliance*", branch/ATM siting, customer targeting, shipped with "*the latest USA Census Tracts with FFIEC
data*" and LAR raw data — and **no mention of mapping loan concentration against policy risk limits**
([caliper.com/maptitude/banking](https://www.caliper.com/maptitude/banking/default.htm), read 2026-08-17).
Kadince and Ncontracts sell the same shape as CRA compliance software — geocoding, loans/investments/services
tracking, exam readiness (search-surfaced). The FFIEC's own Geocoding/Mapping System
([geomap.ffiec.gov](https://geomap.ffiec.gov/)) is the free floor of this category. **Every one of them maps
volume, market share or compliance coverage. None maps exposure against an appetite line.**

**(6) The real incumbent is the spreadsheet.** Community banks "*have historically used Excel workbooks and
shared drives*" for this work, and the vendors above sell explicitly against "the spreadsheet struggle"
(search-surfaced across vendor content; Qualtik's own two-days-to-minutes claim is the page-verified version
of it).

**(7) Roster items verified and found out of scope for *this* app.** Climate X — Spectra quantifies 11
physical risks and "*Expected Annual Losses (EAL) from climate-related hazards*" at asset level for banks,
and the banking page contains **no reference to concentration limits, risk appetite, or Basel concentration**
([climate-x.com/industries/banking](https://www.climate-x.com/industries/banking), read 2026-08-17). XDI
(Climate Risk Hub; describes itself as the largest provider of physical climate risk analysis to banks),
Jupiter Intelligence (ClimateScore Global; nine perils, CMIP6 downscaled to ~90 m), Cape Analytics (now a
Moody's company; 120+ property-level risk insights), HazardHub (delivered through Guidewire) and ZestyAI all
answer *what hazard sits at this asset* — a different question with a different substrate. Kalibrate, Buxton
and Placer.ai are network planning, trade areas and footfall — the network cluster, not this one. Each was
checked so the roster is a finding rather than an inheritance; none of them is a benchmark for a limit ledger.

**Products the assigned roster missed and this study adds:** Oracle Banking ELCM (the true functional
incumbent), Qualtik, Abrigo, Ncontracts, and the CRA-mapping pair GeoDataVision + Caliper Maptitude, plus
Kadince and the FFIEC Geocoding/Mapping System. Not reached and owed a look before §8 closes: SAS Risk,
Wolters Kluwer OneSumX, Baker Hill, and Moody's RiskFrontier's limit module as a page rather than a summary.

### 1.d The definitional trap that decides the design

Concentration is a **ratio**, and §1.b proves its denominator is a genuine, contested choice — four regimes,
four denominators, all simultaneously in force in the same US bank. The same bucket of the same book is
legitimately 18 %, 24 % or 31 % depending only on which rule's denominator you divided by. **A utilisation
figure quoted without its denominator is not checkable, and a breach claimed without one is not defensible
to an examiner.**

The design consequence is a boundary, not a feature: **the denominator is on screen at all times, printed
next to the number, and it travels into every export.** It is a **header selector with a printed note** — a
single named denominator in force at a time. It is emphatically *not* the app's navigation, and the app must
never display the spread of alternative readings as a band (see §1.1).

Second consequence: the app must state **which line is binding** for each bucket, because a bucket can sit at
60 % of its board appetite limit and simultaneously past a supervisory screening trigger. Ranking by a single
undifferentiated ratio would hide precisely the case the buyer is paid to catch.

### 1.e Honest scope

- **An analytics layer over the bank's own data — never a system of record.** The app does not compute
  regulatory capital, does not produce a Call Report figure, and its output is not authoritative. It coexists
  with the bank's core, risk and GIS stack.
- **On-prem, behind the customer's perimeter and SSO.** No keyed provider, no cloud round-trip, no external
  call the app cannot make from inside a bank's network. This is the reason the category exists, and it is a
  design constraint, not a deployment footnote.
- **The substrate asymmetry is severe and load-bearing.** The exposure book, the sector taxonomy **and the
  limits** are all the customer's. The only public objects this app needs are the **reporting geography** and
  the **industry classification code list**. That makes the synthetic demo book structural rather than
  decorative: the app cannot be demonstrated at all without one. Budget for it.
- **Template data is synthetic, seeded from a fixed recorded RNG seed, and labelled persistently on screen** —
  never in the status line. The **limits are the most invented object in the category**: they carry the label
  *"illustrative appetite limits — not any institution's"*, and both the book and the limits carry the
  effective date they would carry in production, because a breach is meaningless without the limit that
  applied at the time.
- **Analytics only.** No per-feature write path and no per-user row-level entitlements until the auth/editing
  release; design for **team-level** views. Freshness is **refresh, not streaming** — a concentration ledger
  is an as-of artefact and must show its as-of.
- **No hazard layer, at all.** Not flood, not fire, not seismic. The thing on the other side of the exposure
  in this app is an **appetite line**, not a hazard polygon.
- **It does not compute Basel LEX.** Single-counterparty and connected-counterparty exposure needs a
  counterparty-group graph the app does not have and will not build. This app reports **bucket-level**
  concentration by geography, sector and product, and says so.
- **Unmatched book rows are reported, never silently dropped** — the share of the book that failed to join to
  a boundary code belongs on screen, because it is the honest error bar on every number above it.

### 1.f Buyer of record

**The head of risk analytics at a bank** — the person who owns the quarterly concentration pack that goes to
the board's risk committee, and who is the one asked to defend a number when an examiner disagrees with it.

Reading over their shoulder: the **portfolio manager** (*which bucket is closest to its limit, and can I still
write this deal?*), the **CRO** (*what is in breach, of which line, and by how much?*), and the
**supervisor-facing preparer** (*can the breach and its remediation be evidenced with the limit that applied
at the time?*). Explicitly **not** the buyer: the CRA/compliance officer (a different mandate and a different
app), and the insurance exposure manager (a different industry and a different organising object).

### 1.g The number that would be new

**Headroom expressed in new business, per bucket, against the binding line.**

Not *"utilisation 96 %"* and not *"$41 m of remaining limit"*, but *"room for 41 more loans of this bucket's
median size before the appetite line is crossed — 12 before the amber sub-limit"* — a number an originator can
act on, in the unit they actually work in, attached to the named line that binds and the named denominator
that produced it.

**Confirmed new against everything read.** Oracle ELCM reports remaining available limit in **currency**, at
facility/customer grain, with no geography. Moody's reports **capital contribution** and correlation, with no
limit and no map. ExposureIQ reports **accumulations and hot spots** for insurers, aligned to thresholds but
not reported against them. Qualtik reports **ratios against the 100 %/300 % criteria**, in charts, with no
geography. GeoDataVision and Maptitude map **volume and market share** for a different regulator. **None of
them converts headroom into units of the originator's own product, none does it per geography, and none names
which of the three kinds of line is the one that binds.**

### 1.h The market mismatch — stated honestly

**California is where the data is verifiable. It is not where the buyer is.**

- **The build market is US-California**, because that is where the two public objects this app needs — a
  small-area reporting geography and a published industry classification — are verifiable at all, and because
  the concentration story there is live rather than hypothetical: California-headquartered banks reported CRE
  at **411.1 %** and **469 %** of total risk-based capital as of 2025-12-31 in their own SEC filings, both
  well past the 300 % screening criterion (search-surfaced from SEC EDGAR filings, read 2026-08-17; the
  individual filings are named in the search record and should be cited directly when §8 is written).
- **The named US prospects are Maryland-based**, not Californian. Nothing verified in California transfers to
  them except the rule set — the boundary vintage, the assessment geography and the peer set all change.
- **Internal targeting is Saudi-first**, and there **none** of §1.b applies. No FFIEC census file, no US
  supervisory screening criteria, no CRA geography; the governing regime is a regional supervisor's own rules
  and the reporting geography is a national administrative one. A recipe verified only against California has
  verified one market and must say so.

**The design consequence, which is the only part of this that reaches the build:** the **reporting geography
and the industry code list are swappable inputs, named in configuration**, and **no threshold, label, currency
or denominator may be hardcoded to a US rule**. The three kinds of line in §1.b are a *typology* the app
renders, not a list of US numbers it ships. If the app cannot be re-pointed at a different boundary set and a
different appetite statement without a code change, it has been built for the wrong market.

### 1.i Out-of-scope findings, recorded not designed

- **An Arabic/RTL audience is genuinely implied by the Saudi-first targeting.** This app has **no Arabic and no
  RTL surface**: §1 is English, the interface is English, and nothing here promises a bilingual audience or a
  language switcher. Recorded as a finding for whoever owns the bilingual decision; it is not this study's to
  make.
- **The downstream consumers are real.** The disclosure-facing and board-pack apps in this suite both name
  concentrations as pack content. Design the bucket output as something a report can *cite* — a figure with a
  bucket key, a denominator, a limit, an as-of and a provenance line — rather than as a dead end. That is a
  data-shape obligation, not a shared surface, and this app builds none of their devices.
- **Sector taxonomy quality is a business risk, not a data risk.** The bank's internal sector codes are
  frequently not the published classification, and the mapping between them is an opinion someone owns. Where
  that mapping is lossy, every sector bucket inherits the loss. This belongs on screen next to the unmatched-row
  figure, and it belongs in the sales conversation before it belongs in §3.

### 1.1 Sibling collisions — stated in full, so the built recipe needs no cross-reference

Five neighbouring applications in this suite could be confused with this one, or could lend it a device that
would blur two products into one. Each is named here by what it is and what it owns; **no file is referenced,
and none needs to be read to apply these rules.**

**1 · The collateral & portfolio risk map.** Its question is *where is the hazard, and how much lending value
sits inside a published hazard zone*. The thing on the other side of the exposure there is a **hazard polygon**;
here it is an **appetite line**. Its device is a **rail of brushable charts beside a hero map, with stacked
filters shown as a removable chip row** — cross-filtering by dragging on a distribution. **Forbidden here:** no
brushable chart rail, no chip-row cross-filter, and no hazard layer of any kind. This app touches no flood,
fire or seismic data whatsoever; if a hazard layer appears, the two products have collapsed.

**2 · The asset-level exposure scoring app.** Its question is *at which return period does this individual
asset change hazard band*. Its unit of analysis is **one asset**; ours is **many assets aggregated into a
bucket**. Its devices are a **return-period stepper sized as a primary header control** and a **per-asset score
decomposition card**. **Forbidden here:** no severity or return-period stepper of any kind, and no per-asset
decomposition. A bucket detail card in this app decomposes a **bucket** into its constituent exposures and its
limit history — never an asset into its perils.

**3 · The catchment and market-share analyzer in the marketing sector.** It argues the same arithmetic from the
other side: *how much of this share figure is the market, and how much is our own choice of denominator*. Its
device is the strongest denominator device in the whole library, and it must not be repeated: **the fraction
itself is the interface** — a live numerator over a live denominator, with a **bench of denominator choices
above it** and a **spread band of every other defensible reading plotted beneath it**. **Forbidden here, and
this is the most important line in §1.1:** the denominator is **not the navigation**, there is **no bench**,
and there is **no spread band, range, fan or set of alternative readings displayed at once**. Our denominator
is somebody else's rule, not our own choice: **one named denominator is in force at a time, chosen in a header
selector, printed beside every number, and carried into the export.** The moment this app shows four
utilisation figures side by side to argue about which is right, it has become the marketing app with a
different numerator.

**4 · The financial inclusion & coverage app.** Its question is *how many people fall outside a coverage
standard, and how much of that number is the standard's own definition*. Its device is a **definition-in-force
card offering contested, switchable standards side by side**, with the percentage the choice moves the answer.
This is dangerously adjacent to our denominator selector and must be kept apart: **our denominator selector is
provenance, not an argument.** **Forbidden here:** no contested-definition card, no two-readings-side-by-side
strip, no "how much does the definition move it" statistic. We print which denominator produced the number so
it can be checked; we do not stage a debate about which denominator is correct.

**5 · The fraud & AML geo-dashboard.** It owns the **table-protagonist case queue** — a big worked table of
alerts with status filters, saved views and a demoted map that serves it. Our ledger is table-forward too, and
the boundary matters: **forbidden here** are a case queue, a per-row disposition or status workflow, an SLA or
countdown chip, and any ops KPI command board (that last belongs to the branch and ATM operations suite). Our
table is a **ranked ledger** — a rank order over buckets with a bidirectional map partner — and its rows are
read, not worked.

**One device carried forward from nowhere else.** The bidirectional `rowSelect ⇄ featureSelect` loop between
the ledger and the map is this app's own signature and is **bidirectional or not at all** — a one-way version
is a downgrade to a viewer and should not ship.

## 2. UI design spec

**Template: `ranked-list`.** The silhouette is **"the limit ledger"**: a rank rail of bucket cards on the
left, a hero map on the right, and one bidirectional gesture joining them. The rank **order** is the
product — not the size of the bucket, not the map.

Everything a builder needs is written out below. **Nothing in this recipe requires looking a template up.**

### 2.1 The `ranked-list` skeleton, inlined

The template, stated in full so it can be built from this file alone:

> **`ranked-list`** — a **rank panel of no more than a third of the width**, on the left: `#1 ████ card`,
> `#2 ███ card`, `#3 ██ card` …, each card carrying a large rank numeral, the bucket's name, a
> proportional bar and the figure the rank is on, with **summary stats beneath the stack**. Beside it a
> map showing the ranked buckets symbolized `1..N` with a **selection halo** on the current one.
> `rowSelect → zoomTo + flash + popup`; `featureSelect →` scroll-and-highlight the card. **Bidirectional
> or not at all** — a one-way version is a downgrade to a viewer. Widgets: the rank list · `map` ·
> `kpi` · `feature-info` · `filter`. **The rank ORDER is the app**: when the list is rescoped the order
> is recomputed and the items that matter most stay pinned at the top.

Applied here, at desktop width. Breaches pin above the rank order; `xx` marks a value the generated book
produces at build time (§5.3), never a number asserted in this recipe:

```
┌ HEADER  Concentration & Exposure Analyzer — California reference implementation                     ┐
│  DENOMINATOR (always on screen, one in force):                                                       │
│   [ % of Tier 1 capital ] [ % of total risk-based capital ] [ % of Tier 1 + ACL ] [•% of total loans]│
│   as of 2026-06-30 · limits effective 2026-07-01                            [Export ledger] [theme]  │
├ NOTICE BAR (persistent — never the status line) ─────────────────────────────────────────────────────┤
│ Exposure book and appetite limits: GENERATED, seed 20260817 — illustrative appetite limits, not any  │
│ institution's. Reporting geography: US Census TIGERweb counties, January 1 2023 vintage (measured).  │
│ Analytics only — not a system of record, and not a regulatory capital calculation.                   │
├──────────────────────────────────┬───────────────────────────────────────────────────────────────────┤
│ THE LEDGER   (panel, dock left,  │                         MAP  (hero, full-bleed)                   │
│  380 px · 300–560 · resizable)   │   58 county buckets, choropleth by utilisation BAND               │
│                                  │   (never by size); BREACHED buckets carry a 2 px outline as well  │
│ ranked by utilisation of the     │   as a fill, so the state survives a colour-blind reading and a   │
│ line that binds — breaches pinned│   greyscale print. Selected bucket keeps a halo.                  │
│                                  │                                                                   │
│ ┌──────────────────────────────┐ │   ┌ map controls: zoom · home | layers · basemap · legend · ⛶ ┐   │
│ │ 1  LOS ANGELES               │ │   └───────────────────────────────────────────────────────────┘   │
│ │    ██████████████████ 104.2% │ │                                                                   │
│ │    BREACH · board appetite   │ │   ┌ BUCKET DETAIL (feature-info, floating over the map) ───────┐   │
│ │    over by 41 loans at the   │ │   │ LOS ANGELES · 06037                                        │   │
│ │    bucket's median $429,000  │ │   │ exposure             $434.6 m  generated, seed 20260817    │   │
│ └──────────────────────────────┘ │   │ ÷ denominator       $4.634 bn  % of total loans ← in force │   │
│ ┌──────────────────────────────┐ │   │ = concentration         9.38 %                             │   │
│ │ 2  ORANGE                    │ │   │ board appetite line     9.00 %  eff. 2026-07-01 (was 8.25) │   │
│ │    ████████████████▏  96.1%  │ │   │ amber sub-limit         7.60 %  ← from the record, not a   │   │
│ │    WATCH · board appetite    │ │   │                                    rule of thumb           │   │
│ │    room for 31 more loans    │ │   │ = UTILISATION         104.2 %  of the line that binds      │   │
│ └──────────────────────────────┘ │   │ HEADROOM  −$17.6 m  =  over by 41 loans at the median      │   │
│                                  │   │ which line binds?   board appetite (the only line written  │   │
│                                  │   │                     at this grain — see the note)          │   │
│ ┌──────────────────────────────┐ │   │ constituent exposures  xxx  ·  limit history  2 versions   │   │
│ │ 3  SAN DIEGO   ███████ 61.4% │ │   └────────────────────────────────────────────────────────────┘   │
│ └──────────────────────────────┘ │                                                                   │
│  … 55 more · scrolls · no cap    │   ┌ LEGEND (bottom-left, filters: click hides, shift-click        │
│ ──────────────────────────────── │   │  isolates, Esc clears; counts keep n of N) ─────────────┐     │
│ SUMMARY (kpi ×3)                 │   │ ■ breach  ≥ the line        n of 58                     │     │
│  in breach   x of 58             │   │ ◐ watch   ≥ amber, < line   n of 58                     │     │
│  on watch    x of 58             │   │ ● under   < amber           n of 58                     │     │
│  unmatched   x rows · $x.x m     │   │ ○ no line set               n of 58                     │     │
│ ──────────────────────────────── │   └─────────────────────────────────────────────────────────┘     │
│ DENOMINATOR NOTE (text, always)  │                                                                   │
│  "% of total loans — the board's │   PORTFOLIO STRIP (the two lines that are NOT per bucket)          │
│   own appetite denominator.      │    C&D / total risk-based capital    104.9 %  ⚠ screening trigger  │
│   Change it in the header."      │    total CRE / total risk-based cap. 412.0 %  ⚠ screening trigger  │
│ ──────────────────────────────── │    Basel large exposures             — no geographic line exists   │
│ SCOPE (filter widget)            │                                                                   │
│  sector ▾   product ▾   [Apply]  │                       coordinate · zoom · CRS (bottom-right)      │
├──────────────────────────────────┴───────────────────────────────────────────────────────────────────┤
└ STATUS LINE  transient progress only ─────────────────────────────────────────────────────────────────┘
```

**Phone / `responsive.small`.** The splitter collapses to a column in this order: header → notice bar →
the top three ledger cards → map at 55 vh → the rest of the ledger → summary → portfolio strip → scope.
The ledger panel's `dock` becomes `top`. Nothing is hidden and no card is dropped; the order changes.

**Why the rail is on the left.** The template does not care; this app does. The first thing a reader must
see is **which bucket is at the top of the rank**, and in an LTR reading order the first thing read is
top-left. The map is the evidence for that answer, not the answer.

### 2.2 The signature loop

> **Click the rank-1 card and the map isolates that bucket; click a county on the map and the ledger
> scrolls to its card and highlights it. Bidirectional, or it does not ship.**

`ledger` `rowSelect` → `zoomTo` + `flash` on the buckets layer → the map flies to that county, holds the
selection halo and opens the bucket's `popupInfo`; the bucket-detail card fills. The return leg is the
half that most apps in this shape skip: a click on the map emits `featureSelect` tagged with the map
widget's own id, the connection re-emits it canonically, and the ledger **scrolls the matching card into
view and highlights it**. A second click on the same card releases: selection cleared, halo dropped,
popup closed, ledger unhighlighted.

Both halves needed work that the current core does not give away, and both are built rather than faked —
the map is a bus *sink* only, and no shipped widget scroll-and-highlights a rank card. §2.9 G3 and §2.9
G5 record exactly what was missing and how it is bridged, and §2.10 specifies the one app-local widget
this design adds.

Secondary loops, all live on first render:

- **The denominator, in the header, changes every number below it** — four buttons, one always in force,
  and the note beneath names the one that produced the figure on screen.
- **The legend filters the map by utilisation band** — click hides, shift-click isolates, `Esc` clears,
  and every row keeps its denominator (`n of 58`).
- **Scope** (sector · product) produces a compound `WHERE` every widget follows, and writes a URL
  parameter so a reading deep-links.

**The ranking is not by size, and this is the product.** The largest bucket is almost never the problem;
the one at 96 % of its line is. Sorting by exposure would put Los Angeles at the top of every reading ever
taken and would tell a portfolio manager nothing they did not know before they opened the app.

### 2.3 What this app may not do — the boundaries, in this recipe's own words

**The category boundaries.** Hard constraints on the design.

| Boundary | What it forbids here |
|---|---|
| **Analytics layer, never a system of record** | nothing this app prints is authoritative. It does not compute regulatory capital, does not produce a Call Report figure, and does not decide a credit. It coexists with the bank's core, risk and GIS stack, and says so on screen and in every export |
| **Distance is distance, never drive-time** | **no routing engine is named in this recipe, so this app draws no ring, no isochrone and no travel-time anything.** A proximity claim would have to be a *labelled straight-line buffer* on screen and in every export; the honest answer here is that concentration is measured over a published boundary set, not over a distance, so the question does not arise |
| **Near-real-time by refresh, not streaming** | freshness is `refreshIntervalSeconds` on the layer. No transaction stream, no live feed, no "real-time" claim. A concentration ledger is an **as-of** artefact and shows its as-of in the header and in every export |
| **No per-feature write path** | read-only end to end. No editing, no attachment writes, no propose-and-approve, no marking a breach "remediated". Feature edits would need a writable, authenticated ESRI backend; **none is named** |
| **Team-level views, not per-user row entitlements** | the perimeter and SSO are the access control. There is no "this RM sees only their book" filter and the design must not imply one |
| **On-prem, behind the perimeter** | **no keyed provider, and no external call the app cannot make from inside a bank's network.** Basemaps are keyless catalog entries — the faint-shading pair `vt-gray` ↔ `vt-gray-dark` (VersaTiles GL styles, `commercial-ok`); OpenFreeMap is not offered. Every public source in §3 has a bulk path recorded in §4 so it can be held inside the perimeter, and **every call to a public host happens at build time, never at runtime** (§4.6 shows why: one of them serves no CORS header at all, and another 403s on a User-Agent) |
| **Templates ship synthetic data** | the exposure book and the limits are generated, seeded and labelled with a persistent notice. Public data is **never** synthesized: a lane with no source renders empty with its citation |
| **English only** | one language. No language switcher, no second locale, no RTL mirroring, no bilingual aliases or labels anywhere in the interface, the popups, the legend, the exports or the PDF |

**Five sibling devices this design must not reuse.** Five neighbouring products could be confused with
this one, or could lend it a device that would blur two products into one. Stated as devices, so no other
document is needed:

1. **No hazard layer, and no brushable chart rail.** A separate product asks *where is the hazard, and how
   much lending value sits inside a published hazard zone*; the thing on the other side of the exposure
   there is a **hazard polygon**, here it is an **appetite line**. Its device is a rail of brushable
   charts beside a hero map with stacked filters shown as a removable chip row. **Forbidden here:** any
   flood, fire, seismic or multi-peril layer of any kind; a rail of brushable charts; a chip-row
   cross-filter. If a hazard layer appears, the two products have collapsed into one.
2. **No severity axis, and no per-asset decomposition.** A separate product asks *at which return period
   does this individual asset change hazard band*, with a return-period stepper sized as a primary header
   control and a per-asset score-decomposition card. **Forbidden here:** a return-period or severity
   stepper, slider or picker in any form; any per-asset score; a decomposition card that decomposes an
   *asset*. The bucket-detail card in this app decomposes a **bucket** into its constituent exposures and
   its limit history — never an asset into its perils.
3. **The denominator is provenance, not navigation — and this is the most important line here.** A
   separate product in the marketing family argues the same arithmetic from the other side: *how much of
   this share figure is the market, and how much is our own choice of denominator*. It owns the strongest
   denominator device in the library, and it must not be repeated: the fraction itself as the interface, a
   **bench of denominator choices** above it, and a **spread band of every other defensible reading**
   plotted beneath. **Forbidden here:** a bench; a spread band, range, fan or any set of alternative
   readings displayed at once; four utilisation figures side by side. Our denominator is somebody else's
   rule, not our own choice: **exactly one named denominator is in force at a time**, chosen in a header
   selector, printed beside every number, and carried into the export.
4. **No contested-definition card.** A separate product asks *how many people fall outside a coverage
   standard, and how much of that number is the standard's own definition*, using a definition-in-force
   card that offers contested standards side by side with the percentage the choice moves the answer.
   **Forbidden here:** a contested-definition card; a two-readings-side-by-side strip; a "how much does
   the definition move it" statistic. We print which denominator produced the number so it can be checked;
   we do not stage a debate about which denominator is correct.
5. **No case queue.** A separate product owns the **table-protagonist case queue** — a worked table of
   alerts with status filters, saved views and a demoted map. **Forbidden here:** a case queue; a per-row
   disposition or status workflow; an SLA or countdown chip; an operations KPI command board. Our ledger
   is a **ranked list of lines**; its rows are read, not worked, and the map is a partner rather than a
   servant.

**One further edge, not a ruled collision.** This app **produces figures a disclosure can cite** — a
bucket key, a denominator, a limit, an as-of and a provenance line. It does not **assemble** a disclosure:
no accumulating evidence tray, no claims-versus-figures counter, no framework-line-item completeness rack.

### 2.4 The number that is new

Every product surveyed in §1 reports utilisation, or a capital contribution, or an accumulation. This app
reports **headroom in units of new business, per bucket, against the named line that binds**:

```
2  ORANGE            exposure $400.8 m  ÷  $4.634 bn (% of total loans)  =  concentration 8.65 %
   ████████████████▏  96.1 %            board appetite line 9.00 %  ·  amber sub-limit 7.60 %
   WATCH · board appetite line binds    ← 8.65 ÷ 9.00 is the 96.1 % the rank is on
   HEADROOM   $16.2 m   =   room for 31 more loans at this bucket's median of $518,000
                            0 before the amber sub-limit — it is already past it
```

**Two ratios, both printed, never conflated.** *Concentration* is exposure ÷ the denominator in force;
*utilisation* is concentration ÷ the line. The rank is on **utilisation**, because that is the distance to
the line — but the concentration and the denominator sit beside it, because a utilisation quoted without
them is not checkable.

Not *"utilisation 96 %"* and not *"$16.2 m of remaining limit"*, but **the number of loans of this
bucket's own median size that still fit** — the unit an originator actually works in, attached to the
named line that binds and the named denominator that produced it.

Three properties make the figure defensible rather than merely novel:

- **Every term is derived, none is hardcoded.**
  `concentration_pct = exposure_usd ÷ denominator_usd` ·
  `utilisation_pct = concentration_pct ÷ limit_pct` ·
  `headroom_usd = limit_pct × denominator_usd − exposure_usd` ·
  `headroom_loans = floor(headroom_usd ÷ median_exposure_usd(bucket))`. Change the denominator in the
  header and every one of them moves together, because they are one expression.
- **The median is the generated book's, and it says so.** The published anchor behind the book is a
  **mean** (§4.5), and a mean is not a median. The card prints *"median of the generated book"* next to
  the figure, and the export carries the same words.
- **A negative headroom is printed as a negative**, in loans: *"over by 41 loans"*. Rounding a breach to
  zero headroom would erase the only figure the reader came for.

**Confirmed new against everything read in §1.** The nearest functional incumbent reports remaining
available limit in **currency**, at facility and customer grain, with no geography. The portfolio models
report **capital contribution** and correlation, with no limit and no map. The one product that genuinely
maps concentration reports **accumulations and hot spots** for insurers, aligned to thresholds but not
reported against them. The community-bank dashboards report **ratios against the 100 %/300 % criteria**,
in charts, with no geography. The bank-mapping tools map **volume and market share** for a different
regulator. None converts headroom into units of the originator's own product, none does it per geography,
and **none names which of the three kinds of line is the one that binds.**

### 2.5 Three kinds of line, and only one of them is per bucket

§1.b found four regimes putting a number on "too concentrated", using four different denominators, of
which only two are limits at all. The design carries that finding as structure rather than as a footnote —
because a bucket can sit at 60 % of its board appetite limit and simultaneously past a supervisory
screening trigger, and ranking by one undifferentiated ratio would hide precisely the case the buyer is
paid to catch.

| Kind | Where it appears | Why there, and not somewhere else |
|---|---|---|
| **Board appetite limit** | **per bucket, on the card** — and it is the line the rank order is computed on | it is the only line written at bucket grain, and it is the only limit the bank itself chose. The card names it as the binding line in words, never by colour alone |
| **Supervisory screening trigger** | the **portfolio strip** under the map — C&D and total CRE against total risk-based capital | the US interagency CRE criteria are portfolio-level ratios. Drawing one on a county would be an invention. The strip states plainly that they are **screening criteria, not limits**, in the issuing agency's own framing |
| **Hard regulatory limit** | a **named absence** in the same strip | the Basel large-exposures limit is single-counterparty and connected-counterparty only. The strip reads *"Basel large exposures — no geographic line exists"*, because the published brief's own standard line invites the reader to expect one |

**Band edges come from the appetite record, never from a rule of thumb.** Each line in the illustrative
appetite statement carries **its own amber sub-limit as a field**. §1.b found the widely-repeated 70–80 %
utilisation convention in search results only — the source PDF returned HTTP 403 and was never read — so
hardcoding a band edge to it would import unverified folklore into a governance artefact. The four bands
are therefore defined relative to each bucket's own two values:

| Band | Definition | Glyph | Never |
|---|---|---|---|
| **breach** | utilisation ≥ the appetite line | `■` outlined | pinned below a non-breach |
| **watch** | ≥ the amber sub-limit, < the line | `◐` | called a breach |
| **under** | < the amber sub-limit | `●` | called "safe" |
| **no line set** | the bucket carries exposure and the appetite statement writes no line for it | `○` | coloured as under, or as breach |

**`no line set` is a first-class state, and it is never green.** A bucket the board never wrote a line for
is not a compliant bucket; it is an unanswered question, and colouring absence as safety is the failure
this app exists to prevent. Every band pairs a colour with a **glyph and a word**, so the reading survives
a colour-blind reader, a greyscale print and a projector.

### 2.6 The `AppLayout` sketch

One page, `type: "fixed"`. Widget types are registry keys; every config key below appears in the component
manifest. `limit-ledger` is the one app-local widget this design adds, under the freestyle charter, and it
is specified in full in §2.10 with a named fallback.

```jsonc
{
  "version": "1",
  "theme": { /* §2.7 */ },
  "splash": {
    "title": "Concentration & Exposure Analyzer",
    "body": "A reference implementation over California counties. The exposure book and the appetite limits are GENERATED (seed 20260817) and illustrative — not any institution's. The reporting geography and the industry classification are real and published.",
    "dismissible": true, "once": true
  },
  "pages": [{
    "id": "ledger", "type": "fixed",
    "header": { "kind": "row", "gap": 12, "children": [
      { "kind": "widget", "widget": { "id": "title", "type": "text",
          "props": { "content": "Concentration & Exposure Analyzer — California reference implementation", "as": "h3" } } },
      { "kind": "flow-row", "gap": 6, "children": [
        { "kind": "widget", "widget": { "id": "den-tier1", "type": "button",
            "props": { "label": "% of Tier 1 capital", "variant": "ghost", "value": "tier1" } } },
        { "kind": "widget", "widget": { "id": "den-trbc", "type": "button",
            "props": { "label": "% of total risk-based capital", "variant": "ghost", "value": "trbc" } } },
        { "kind": "widget", "widget": { "id": "den-t1acl", "type": "button",
            "props": { "label": "% of Tier 1 + ACL", "variant": "ghost", "value": "t1acl" } } },
        { "kind": "widget", "widget": { "id": "den-loans", "type": "button",
            "props": { "label": "% of total loans", "variant": "primary", "value": "loans" } } }
      ]},
      { "kind": "widget", "widget": { "id": "asof", "type": "text",
          "props": { "content": "as of 2026-06-30 · limits effective 2026-07-01", "as": "p" } } },
      { "kind": "widget", "widget": { "id": "btn-export", "type": "button",
          "props": { "label": "Export ledger", "variant": "ghost", "value": "export" } } },
      { "kind": "widget", "widget": { "id": "theme", "type": "theme-switch",
          "props": { "initial": "light" } } }
    ]},
    "root": { "kind": "column", "gap": 0, "children": [

      { "kind": "card", "children": [
        { "kind": "widget", "widget": { "id": "notice-text", "type": "text", "props": { "content":
          "Exposure book and appetite limits: GENERATED, seed 20260817 — illustrative appetite limits, not any institution's. Reporting geography: US Census TIGERweb counties, January 1 2023 vintage. Analytics only — not a system of record, and not a regulatory capital calculation." } } }
      ]},

      { "kind": "splitter", "orientation": "h", "sizes": [32, 68], "minSizes": [22, 50],
        "responsive": { "small": { "orientation": "v", "sizes": [50, 50] } },
        "children": [

        { "kind": "panel", "dock": "left", "title": "The ledger", "width": 380,
          "minWidth": 300, "maxWidth": 560, "collapsible": true,
          "responsive": { "small": { "dock": "top" } },
          "children": [
            { "kind": "widget", "widget": { "id": "ledger", "type": "limit-ledger",
                "props": { "rankBy": "utilisation", "pinBand": "breach",
                           "bandField": "util_band", "labelField": "bucket_name",
                           "valueField": "utilisation_pct", "headroomField": "headroom_loans",
                           "bindingLineField": "binding_line", "oidField": "OBJECTID" },
                "dataSource": { "layerId": "buckets" } } },
            { "kind": "widget", "widget": { "id": "sep1", "type": "divider" } },
            { "kind": "row", "gap": 8, "children": [
              { "kind": "widget", "widget": { "id": "kpi-breach", "type": "kpi",
                  "props": { "label": "In breach", "unit": "of 58", "status": "critical",
                             "stat": { "field": "is_breach", "op": "sum" } },
                  "dataSource": { "layerId": "buckets" } } },
              { "kind": "widget", "widget": { "id": "kpi-watch", "type": "kpi",
                  "props": { "label": "On watch", "unit": "of 58", "status": "warn",
                             "stat": { "field": "is_watch", "op": "sum" } },
                  "dataSource": { "layerId": "buckets" } } },
              { "kind": "widget", "widget": { "id": "kpi-unmatched", "type": "kpi",
                  "props": { "label": "Unmatched book rows", "unit": "rows" },
                  "dataSource": { "layerId": "buckets" } } }
            ]},
            { "kind": "widget", "widget": { "id": "den-note", "type": "text",
                "props": { "content": "% of total loans — the board's own appetite denominator ($4.634 bn). Change it in the header." } } },
            { "kind": "widget", "widget": { "id": "sep2", "type": "divider" } },
            { "kind": "widget", "widget": { "id": "scope", "type": "filter",
                "props": { "layerId": "buckets", "title": "Scope",
                  "fields": [ { "name": "sector_code", "label": "Sector", "type": "string" },
                              { "name": "product",     "label": "Product", "type": "string" } ] } } }
          ]},

        { "kind": "section", "mode": "fixed", "style": { "flex": "1 1 auto", "position": "relative" },
          "children": [
            { "kind": "widget", "widget": { "id": "the-map", "type": "map",
                "props": { "config": { "$ref": "layers.json" },
                  "mapControls": { "scale": true } } } },
            { "kind": "panel", "dock": "float", "title": "Bucket detail", "width": 360,
              "minWidth": 280, "maxWidth": 520, "children": [
              { "kind": "widget", "widget": { "id": "detail", "type": "feature-info",
                  "props": { "emptyText": "Select a bucket in the ledger, or a county on the map." },
                  "dataSource": { "layerId": "buckets" } } }
            ]},
            { "kind": "card", "children": [
              { "kind": "widget", "widget": { "id": "strip", "type": "text", "props": { "content":
                "C&D ÷ total risk-based capital 104.9 % · total CRE ÷ total risk-based capital 412.0 % — supervisory SCREENING CRITERIA, not limits. Basel large exposures: no geographic line exists." } } }
            ]},
            { "kind": "widget", "widget": { "id": "statusbar", "type": "status-bar",
                "props": { "crs": "EPSG:4326", "precision": 5,
                           "showCoords": true, "showZoom": true, "showScale": true } } }
          ]}
      ]}
    ]}
  }],
  "connections": [ /* §2.7 */ ]
}
```

**Notes a builder needs, each of them a consequence of something verified in §2.9.**

- The three `kpi` cards use `stat` over pre-computed **0/1 integer** fields (`is_breach`, `is_watch`)
  rather than a count with a `where`, because a `kpi`'s `stat` has no filter of its own — it aggregates
  the source's current filtered view.
- `kpi-unmatched` has no `stat`: unmatched book rows are, by definition, rows that joined to **no**
  bucket, so they are not in the buckets source at all. Its value is written by the app from the
  generated book's own manifest, and the card is labelled with the two figures the reader needs — rows
  and amount — because the unmatched share by *amount* is 2.6× the share by *count* (§4.5).
- `resizable` is left at its default (`true`) on both the ledger panel and the detail panel. **Nothing in
  this app is `resizable:false`** — no size here is load-bearing.
- The map carries the **standard map controls** (`@strata/map-controls`): a fixed cluster top-right —
  zoom in · zoom out · home | layers · basemap · legend · full screen — that is never reordered or
  trimmed. `mapControls` adds no tool; the Layers / Basemap drawer is **resizable by default** (edge grip,
  pointer and arrow keys, 260–520 px) and is never `resizable:false`. The cluster's Legend button (`G`)
  toggles the interactive legend; **`legend.props.layers` is deliberately not authored**, so the legend
  reads the store's layers live.
- **`Esc` closes one layer of UI at a time, in the standard order:** an open popup first (the bucket
  popup — closing it releases the bucket, as its ✕ does), then an open panel / drawer, then the app's own
  steps (isolate → hidden band → selection → scope).
- **`status-bar` takes a live maplibre `Map` as a required prop, and JSON cannot carry one.** The app
  supplies it — through `StrataApp.context`, or by reaching the map through the `MapRegistry`. The
  `coordinates` widget is the registry-based alternative if the instance is not otherwise reachable.
- **`button.props.value`** sets the `buttonClick` payload's `value`, which is what connections #5–#9 and
  the `setUrlParam` action read. It is a shipped prop on the component and is **not yet listed in the
  component manifest's `button` row** (§7 G11); the code is the source of truth.

### 2.7 Connections

Floor is three. **Eleven ship**, and every one of them was checked against the widget that actually emits
its trigger — the emitter roster in §2.9 is not what the documentation implies.

**One `filter` connection per emitter, not one per consumer.** The `filter` action writes a
`definitionExpression` on the **layer** through the store, and never consults the connection's `to`
(§2.9 G6). A single `{to:"the-map", action:"filter", options:{layerId:"buckets"}}` therefore re-scopes the
map, the ledger, all three KPIs and the detail card at once, because they all resolve to the same source.

| # | from | trigger | to | action | options | User-visible behaviour |
|---|---|---|---|---|---|---|
| 1 | `ledger` | `rowSelect` | `the-map` | `zoomTo` | `{layerId:"buckets"}` | **The signature loop, outbound.** Click the rank-1 card: the map flies to that county, holds the selection halo and opens its `popupInfo`. Click the card again and the empty `oids` **release** it — halo dropped, popup closed. |
| 2 | `ledger` | `rowSelect` | `the-map` | `flash` | `{layerId:"buckets"}` | …and it flashes on arrival, so a reader who was looking at the rail sees where the map went. |
| 3 | `the-map` | `featureSelect` | `ledger` | `viewInTable` | — | **The signature loop, inbound — the half most apps in this shape skip.** Click a county: the ledger scrolls that bucket's card into view and highlights it. Requires the §2.9 G3 bridge; without it the map emits nothing and this wire is dead. |
| 4 | `the-map` | `featureSelect` | `detail` | `viewInTable` | — | the bucket-detail card fills from the map click as well as from the card click. (`feature-info` tracks `featureSelect`/`rowSelect` on the bus itself; the wire is authored so the behaviour is declared rather than implicit.) |
| 5 | `den-tier1` | `buttonClick` | `the-map` | `filter` | `{layerId:"buckets", where:"denominator = 'tier1'"}` | The denominator in force becomes Tier 1 capital; every utilisation, every band, the rank order, the headroom and the note beneath the ledger all change together. |
| 6 | `den-trbc` | `buttonClick` | `the-map` | `filter` | `{layerId:"buckets", where:"denominator = 'trbc'"}` | …total risk-based capital. |
| 7 | `den-t1acl` | `buttonClick` | `the-map` | `filter` | `{layerId:"buckets", where:"denominator = 't1acl'"}` | …Tier 1 + ACL. |
| 8 | `den-loans` | `buttonClick` | `the-map` | `filter` | `{layerId:"buckets", where:"denominator = 'loans'"}` | …% of total loans. One is always in force; the buttons are a radio group, not a stack. |
| 9 | `den-loans` | `buttonClick` | — | `setUrlParam` | `{param:"den"}` | The denominator deep-links. (Authored on each of the four buttons; one row shown.) |
| 10 | `scope` | `filterChange` | `the-map` | `filter` | `{layerId:"buckets"}` | The compound scope (`sector_code = '53' AND product = 'CRE'`) re-scopes the whole board — the only surface that stacks clauses today (§2.9 G1). |
| 11 | `scope` | `filterChange` | — | `setUrlParam` | `{param:"where"}` | The compound scope deep-links too; a reload restores the reading. |

Two behaviours that need **no** connection and must not be re-wired by hand: the ledger, the three KPIs,
the detail card and the map all share `dataSource.layerId: "buckets"`, so they resolve to one source and
recompute on every filter; and the map's **interactive legend** writes a real `definitionExpression` on
the buckets layer through the store, so a band isolation is a genuine filter rather than a fade.

**Why there is no `buttonClick → export` row.** `export` is a documented action type with no dispatcher in
the shipped `defaultDispatchers` (§2.9 G4). The Export button is wired in the app rather than on the bus,
and the recipe says so instead of authoring a wire that would look correct and never fire.

### 2.8 `ThemeSpec`, with measured contrast

Structured theme (`@strata/theme`), `mode: "light"` — the output of this app goes into a board risk-committee
pack and is read on paper and on projectors. A `theme-switch` is offered and **both modes are measured**,
because a reader who flips to dark must not lose a band.

```jsonc
"theme": {
  "mode": "light",
  "colors": {
    "primary":   "#243B53",   "secondary": "#4B5A6B",
    "success":   "#2E8B63",   "info":      "#1D4E89",
    "warning":   "#AD7C0C",   "danger":    "#C0392B",
    "light":     "#F5F7F9",   "dark":      "#10151B"
  },
  "fonts": { "scale": "default", "family": "Inter, system-ui, sans-serif" },
  /* Keyless, OSM-derived: the catalog's FAINT-SHADING pair. The buckets are alpha-40/255 fills,
     and on a busy OpenStreetMap ground the green "under" and amber "watch" bands dissolve into
     parks and desert; a quiet gray ground keeps every band legible in both modes. */
  "basemap": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" },
  "variables": {
    "--strata-radius-md": "6px",
    "--strata-elevation-2": "0 6px 18px rgba(16,21,27,.14)",
    "--strata-motion-base": "160ms",
    "--strata-mono": "\"SF Mono\", \"Cascadia Mono\", Menlo, Consolas, monospace",
    /* band fills — IDENTICAL in both modes, never derived from a role */
    "--ce-band-under":   "#2E8B63",
    "--ce-band-watch":   "#AD7C0C",
    "--ce-band-breach":  "#C0392B",
    "--ce-band-noline":  "#727C8A"
  }
}
```

**Character, in two sentences.** Ink on paper: a near-white ground, one slate-ink accent that deliberately
recedes, and rank numerals set large in tabular figures so the eye lands on the order before it lands on
anything else. The only saturated colour on the screen is the utilisation ramp, because the utilisation
ramp is the argument.

**Measured contrast (WCAG 2.x, computed — not eyeballed).** Informational **text** states, against the
page ground (`#FFFFFF` light / `#10151B` dark) and against the panel surface (`#F5F7F9` / `#1A222C`):

| Token | Light hex | vs bg | vs surface | Dark hex | vs bg | vs surface |
|---|---|---:|---:|---|---:|---:|
| body text | `#111C29` | 17.19:1 | 16.00:1 | `#E9EEF4` | 15.72:1 | 13.75:1 |
| secondary text | `#4B5A6B` | 7.06:1 | 6.58:1 | `#A9B6C4` | 8.89:1 | 7.77:1 |
| primary / links | `#1D4E89` | 8.39:1 | 7.81:1 | `#7CB4EC` | 8.38:1 | 7.33:1 |
| band — *under* | `#1E5F45` | 7.56:1 | 7.04:1 | `#63D2A6` | 9.87:1 | 8.63:1 |
| band — *watch* | `#77500A` | 7.15:1 | 6.66:1 | `#F0C24B` | 10.94:1 | 9.57:1 |
| band — *breach* | `#96181C` | 8.59:1 | 8.00:1 | `#FF8E8E` | 8.31:1 | 7.27:1 |
| band — *no line set* | `#5A6675` | 5.85:1 | 5.44:1 | `#9FAAB8` | 7.79:1 | 6.81:1 |
| generated / caveat | `#6B4A9E` | 6.78:1 | 6.31:1 | `#C5A9F0` | 9.00:1 | 7.87:1 |

**Worst informational text state: 5.44:1** — every one clears 4.5:1 in both modes.

Band **fills** (map polygons, ledger bars, legend swatches) are the same hex in both modes, so each was
chosen to clear the 3:1 non-text floor against *both* grounds:

| Fill | Hex | vs light bg | vs dark bg | white text on the fill |
|---|---|---:|---:|---:|
| under | `#2E8B63` | 4.21:1 | 4.36:1 | 4.21:1 |
| watch | `#AD7C0C` | 3.71:1 | 4.95:1 | 3.71:1 |
| breach | `#C0392B` | 5.44:1 | 3.37:1 | 5.44:1 |
| no line set | `#727C8A` | 4.23:1 | 4.34:1 | 4.23:1 |

**Worst data fill against either ground: 3.37:1.**

**One hue, two tokens** wherever a colour must serve as both a fill and as text — `#AD7C0C` fills the
watch bar, `#77500A`/`#F0C24B` writes the word. **No fill ever carries text**: two of the four clear 3:1
but not 4.5:1 against white, so every label sits *beside* its swatch in the text token, never on top of
it. Polygon fills carry alpha 40/255 so the county boundaries stay readable underneath, and **breached
buckets take a 2 px solid outline in `#96181C` as well as their fill** — a hatch would have been the
conventional mark, and it is unavailable (§2.9 G8), so the outline plus the `■` glyph plus the word
*BREACH* carry the state three ways.

**The map follows the theme.** Switching light↔dark swaps the basemap to its pair. Three rules keep that
honest and this app obeys all three: the **authored basemap wins on mount** (the swap fires on a *change*
of mode, and `theme-switch`'s `initial` is set to `"light"` to match `theme.mode`, so the two agree at
load); an **explicit pick outranks the theme** and the drawer then ticks exactly that row; and the swap is
**transient** — it never reaches the undo history, the saved spec or an export. An export taken in dark
mode is byte-identical to the same reading exported in light.

**English only.** Every label, alias, KPI caption, band word, legend row, popup field, chip, export header
and PDF string in this app is English, and the text direction is LTR throughout. There is no
`lang-switch`, no second locale and no RTL mirroring anywhere in the layout.

### 2.9 What the current core cannot do — kept, stubbed, recorded

The `ranked-list` silhouette is built in full. **Nine behaviours it or the house defaults assume are not
shippable as documented**, every one found by reading the shipped code rather than by assuming, and four
of them are cases where a *documented* pattern does not match the implementation — the expensive kind,
because it produces an app that looks wired and is not. Nothing below is faked: the silhouette keeps its
shape, the gaps are labelled on screen, and §7 hands them up to the trap catalogue.

**G1 — filters do not stack across widgets.** The `filter` dispatcher derives a single clause and writes
it with `store.setDefinition`, replacing whatever was there. So the denominator buttons and the Scope
builder cannot both be in force *through the bus*: connection #10's compound clause would drop
connection #8's denominator clause. What ships: the app composes **one** `definitionExpression` from its
own `{denominator, sector, product}` state, so both are always in force together and the header always
shows the denominator actually applied. In the declarative record above the two are separate wires and
they do not stack — that limitation belongs to the record, not to the shipped app, and both are stated
rather than one being quietly presented as the other.

**G2 — a `kpi`'s `stat` has no filter of its own.** It aggregates the bound source's current filtered
view. Counting breaches therefore needs a pre-computed `is_breach` 0/1 integer field and `op:"sum"`, not
a `count` with a `where`. Same for `is_watch`.

**G3 — the `map` widget is a bus sink, not a source.** `storeBinding` subscribes to
`featureSelect`/`rowSelect`/`flash`; `StrataMap` reports the viewport through an `onViewChange` **prop**,
not onto the bus; and nothing anywhere emits `featureSelect` from a map click. `map → featureSelect →
viewInTable` and `map → extentChange → showStatistics` are dead wires as authored, and the second is a
**documented canonical pattern**. Since this app's signature loop is *bidirectional or not at all*, the
inbound half is bridged rather than abandoned:

`StrataMap` accepts an `onFeatureSelect(feature)` prop, and the popup surface calls it with
`{layerId, properties, feature}` after a successful identify. `<StrataApp>` spreads its `context` onto
every widget, so the app supplies the bridge there and re-emits on the bus tagged with the map widget's
own id, which is what `wireConnections` matches on:

```tsx
<StrataApp
  config={appLayout}
  context={{
    maplibregl, store,
    onFeatureSelect: ({ layerId, properties }) =>
      bus.emit({ type: "featureSelect", source: "the-map",
                 payload: { layerId, oids: [properties[oidFieldFor(layerId)]] } }),
  }}
/>
```

Verified not to loop: the outbound half calls `popups.showFeature()`, which does **not** call
`onFeatureSelect`, so a card click cannot echo back as a map click.

**G4 — `export` is a documented action type with no dispatcher.** `defaultDispatchers` ships `filter`,
`zoomTo`, `panTo`, `flash`, `viewInTable`, `showStatistics`, `setUrlParam`, `showHide`, `message`,
`navigate`, `refresh`, `selectByGeometry` and `updateRecord` — and no `export`. A
`buttonClick → export` wire is silent. The Export button is wired in the app.

**G5 — an auto-wrapped `dataSource.layerId` resolves to a source with no rows, and `sourceId` resolves to
nothing at all.** `<StrataApp>` constructs its own `DataSourceManager` internally and exposes no prop to
pass one in, and `registerAppDataSources` calls `manager.fromLayer(layer, store)` **without rows and
without a `queryFn`**. So `getFilteredView().rows` is `[]`: a `table` renders *"No matching rows"*, a
`kpi` `stat` computes `0`, and a `dataSource.sourceId` binding resolves to `undefined` because nothing can
register under that id. This is the single most expensive gap here — it produces a fully-built app whose
every number is zero, with no error anywhere. The app therefore owns its own rows and feeds the ledger,
the KPIs and the detail card from them (§5.6).

**G6 — the `filter` action is layer-scoped, so `to` is decorative and per-consumer duplicates
double-write.** `targetLayer` reads `options.layerId`, falls back to the trigger payload, calls
`store.setDefinition`, and never consults `connection.to`. The documented canonical pattern authors one
`filter` connection per consumer widget, which writes the same clause twice and emits two `filterChange`
events. This app authors **one per emitter** (§2.7).

**G7 — the trigger `source` tag is inconsistent across shipped emitters, and three widgets ignore their
own id.** `wireConnections` skips a connection when `trigger.source !== connection.from`. Measured against
the shipped code:

| Widget | emits | tagged `source` | consequence for a `connections` array |
|---|---|---|---|
| `button` | `buttonClick` | **the widget id** | `from: "den-loans"` works |
| `chart` | `categorySelect` | **the widget id** | `from: "<chart id>"` works |
| `filter`, `date-filter` | `filterChange` | **the widget id** | `from: "scope"` works |
| `table` | `rowSelect` | the literal **`"table"`** | `from: "tbl"` is a **dead wire**; only `from: "table"` fires, and two tables are indistinguishable |
| `carto` | `categorySelect` | the literal **`"carto"`** | same |
| `legend` | `categorySelect` | the literal **`"legend"`** | same |

This app is unaffected only because it uses none of the three: the ledger is app-local and tags its own
id (§2.10). It is recorded because a recipe that wires a `table` by its widget id ships a loop that
silently never fires.

**G8 — non-solid ESRI fill styles compile to solid, with a warning.** `esriSFSBackwardDiagonal` and
friends render as a solid fill, so `no line set` cannot be hatched — the conventional cartographic mark
for "no answer here". It is carried by colour, by the `○` glyph and by a legend row written as a sentence.
Polygon **outlines** are supported, which is what lets a breach be outlined as well as tinted.

**G9 — `<StrataApp>` spreads `context` *after* a widget's own `props`.** A context key silently overrides
a per-widget prop of the same name on **every** widget in the app. The bridge in G3 is named
`onFeatureSelect`, which only `map` reads — but the rule to follow is: context keys are app-wide, so name
them for the app, not for the widget.

### 2.10 The one new widget — `limit-ledger`

Every registry widget was tried first. The rank rail needs three behaviours no shipped widget has
together: a **rank numeral with a proportional bar** per row, a **pinned band** that survives re-sorting,
and **scroll-and-highlight on an inbound `featureSelect`**. `table` gives none of the three and tags its
trigger with a literal (§2.9 G7); `list`/`gallery` renders rows but emits nothing; `chart` ranks but is
not a list. So the design adds one app-local widget under the freestyle charter — delivered with the app
and registered with `mergeRegistry`, no core change.

| | |
|---|---|
| **Registry key** | `limit-ledger` |
| **Purpose** | Rank a bound source's rows by one numeric field, pin one band to the top, and act as the master half of a bidirectional master–detail loop. |
| **Props** | `rankBy` (field to sort descending) · `pinBand` (value of `bandField` that pins above the sort) · `bandField` · `labelField` · `valueField` · `headroomField` · `bindingLineField` · `oidField` (default `"OBJECTID"`) · plus the shared `PanelShell` chrome (`mode`, `defaultWidth`, `resizable`, `minWidth`, `maxWidth`). |
| **Emits** | `rowSelect`, tagged with **its own `id`**, payload `{layerId, oids, zoom:true, popup:true}`. A second click on the adopted card emits `oids: []` — the release. |
| **Honors** | subscribes to `featureSelect` and `rowSelect` on the bus: scrolls the matching card into view, sets the highlight, and clears it on an empty `oids` or a `clear`. |
| **dataSource** | `{ layerId }` (or `{ sourceId }`) — reads `source.getFilteredView().rows`, re-reading on every source event, and selects into the source on a click so linked widgets follow. |
| **Visual contract** | `--strata-*` tokens only; band colours from the four `--ce-band-*` variables in §2.8; tabular numerals; states from the theme stylesheet. |
| **Keyboard** | `↑`/`↓` move the highlight, `Enter` adopts/releases, `Home` jumps to rank 1. |
| **Fallback if it is not built** | a `table` bound to the same source, ordered by `utilisation_pct`, plus the `feature-info` detail card — which is **one-way** (`from: "table"`, and no scroll-and-highlight on the return leg). The design ships either way, but the fallback is a **downgrade this recipe rejects for this app**: the loop is bidirectional or the product is a viewer. If the fallback is shipped, the recipe requires it to be labelled on screen as a reduced build rather than presented as the design. |

### 2.11 Capability sweep

Every major capability of the platform: where this design uses it, or the reason it deliberately does not.

| Capability | Used here? |
|---|---|
| `map` | ✅ the hero, with the standard map controls (zoom in · zoom out · home | layers · basemap · legend · full screen) top-right, no tools, resizable Layers / Basemap drawer. Bus **sink** by default; made a source for `featureSelect` by the §2.9 G3 bridge |
| `legend` (interactive) | ✅ filters the buckets layer by utilisation band — click hides, shift-click isolates, `Esc` clears, rows keep `n of 58`. `props.layers` deliberately not authored |
| `layer-panel` | ✅ via the map's own layer drawer; no second docked copy — the rail is the ledger, not a layer list |
| `basemap` | ✅ via the map's basemap drawer — the keyless catalog, following the theme on `vt-gray` ↔ `vt-gray-dark` |
| `measure` | ❌ **deliberately not.** There is no distance question in this app. Concentration is measured over a published boundary set, and a measuring tool would invite a proximity reading the boundary forbids |
| `draw` / `sketchComplete` → `selectByGeometry` | ❌ **deliberately not.** A sketched footprint scopes an *investigation*, which is the fraud/AML sibling's gesture. Here the population is defined by a **line somebody wrote**, not by a shape the reader draws |
| `status-bar` | ✅ bottom-right coordinate · zoom · scale · CRS |
| `bookmarks` | ❌ the reading is defined by denominator + scope, not by viewpoint, and both already deep-link (#9, #11) |
| `near-me` | ❌ barred: proximity search implies a ring, and this app draws none |
| `add-data` | ❌ not exposed — the boundary set is the reporting geography of record and must not be user-mutable mid-reading |
| `elevation` | ❌ irrelevant to the question |
| `table` | ⚠ **not as the ledger** (§2.10), and not as a case queue (§2.3.5). The constituent exposures behind a selected bucket are listed inside the detail card, capped and labelled `showing 50 of xxx` |
| `chart` | ❌ **deliberately not.** A chart rail beside a hero map is the collateral sibling's silhouette (§2.3.1). The bars in this app are *inside the rank cards*, which is the `ranked-list` accent, not a chart board |
| `carto` | ❌ same reason, and it tags its trigger with a literal (§2.9 G7) |
| `filter` | ✅ the Scope builder — sector and product, the only compound-`WHERE` surface |
| `query` | ❌ it publishes an output others consume, which would fork the app into two populations. Exactly one population is ranked at a time |
| `date-filter` | ❌ no time dimension on the reading. The **limits** are versioned and the detail card shows the limit history, but the app is as-of a stated date and does not animate it |
| `feature-info` | ✅ the bucket-detail card — bus-aware, so it fills from either half of the signature loop |
| `data-actions` | ❌ its default actions are zoom/flash/table/export on a *selection*; `export` has no dispatcher (§2.9 G4) and the other three are already the signature loop. A menu offering them again would be a second way to do one thing |
| `kpi` | ✅ ×3 — in breach, on watch, unmatched book rows |
| `gauge` | ❌ **considered and rejected.** A dial is the obvious mark for "utilisation against a limit" and it is wrong here: it shows **one** bucket, and this app's argument is the **order** across 58. A gauge would also imply a fixed 0–100 scale, and a breach is above 100 |
| `sparkline` | ❌ no series. One as-of, two limit versions — a two-point sparkline is a decoration |
| `stacked-bar` | ❌ its `series` is a static prop and cannot recompute on filter; the rank bars are drawn by the ledger widget from live rows |
| `share` | ❌ **not used** — the deep link is already written by `setUrlParam` on both the denominator and the scope, and a share panel offering an embed snippet invites this reading to be pasted somewhere outside the perimeter |
| `print` | ✅ header — the composed PDF of the current reading, carrying the notice bar and the denominator note |
| `theme-switch` | ✅ offered, `initial:"light"` matching `theme.mode`; both modes measured (§2.8) |
| `lang-switch` | ❌ **i18n / bilingual — deliberately not used: English-only product decision.** No `lang-switch`, no `I18nProvider` second locale, no RTL mirroring, no bilingual aliases or labels anywhere. The product ships one language |
| `page-nav` | ❌ single page. A second page would be a second product |
| `text` / `card` / `divider` | ✅ header, notice bar, denominator note, portfolio strip |
| `list` / `gallery` | ❌ superseded by the ledger widget, which is the ranked list this app needs |
| `image` / `video` / `embed` | ❌ no media in the argument |
| `button` | ✅ ×5 — four denominators and Export. The only shipped emitter that tags `buttonClick` with the widget id |
| `menu` | ❌ **checked, and it emits nothing on the bus** — a menu selection could not drive a connection |
| `controller` / `window` | ❌ floating tool cards are the launchpad silhouette; this is a ledger |
| `swipe` | ❌ **barred** — the swipe divider is the scenario sibling's device |
| `search` / `directions` | ❌ **barred** — an address box crosses into the single-address sibling in one keystroke, and routing would breach the on-prem boundary |
| `weighted-overlay` | ❌ a weighted composite is a score, and this app reports a ratio against a line somebody wrote |
| `analysis` (`@strata/processing`) | ⚠ **build-time only** — the aggregate (dissolve-with-stats) that turns the generated book into 58 bucket rows runs in the build script (§5.3), so every reader sees the same figures. No Turf at runtime. **No `buffer`**: this app draws no ring |
| Layout: `row`/`column`/`card`/`flow-row`/`section`/`panel`/`splitter` | ✅ all used. `splitter` because the ledger and the map are both content and neither is subordinate — which is precisely the `ranked-list` claim |
| Layout: `views` (tabs/slides, `mapState`) | ❌ tabs would hide half the argument; the rank and the map are read together |
| Layout: `grid` / `accordion` | ❌ not needed at this widget count |
| `responsive` overrides | ✅ the splitter collapses to a column and the ledger docks `top` |
| Panel resize | ✅ ledger 380 px opening, 300–560 clamp, detail card 360/280–520, the map's Layers / Basemap drawer 260–520 (its edge grip), pointer **and** arrow keys. No `resizable:false` anywhere |
| App-shell `header` / `footer` / `splash` | ✅ header + splash. No footer — the notice bar already carries what a footer would, and it carries it *above* the fold |
| Animation (`animate`, `stagger`, `autoPlay`) | ⚠ one `fade` on the ledger, 160 ms, so a re-rank reads as a change rather than a flicker. **No `autoPlay`** — a self-advancing governance figure is indefensible |
| DataSource linking (`layerId` / `sourceId`) | ⚠ authored, and **it does not feed rows** (§2.9 G5). The app owns the rows and passes them; the shared binding still links selection |
| DataSource `fromWidget` outputs | ❌ see `query` |
| `RestDataSource` / `FileDataSource` / `StreamDataSource` | ❌ **`Stream` barred by the boundary** (refresh, not streaming). `File`/`Rest` unnecessary: the boundary set is an operational layer and the book ships with the app |
| `refreshIntervalSeconds` / `timer → refresh` | ⚠ the boundary layer is local and the book is generated, so nothing re-queries at runtime. `timer` has no shipped mount in `<StrataApp>` anyway (§7 G10) |
| Arcade (`valueExpression`) | ✅ the `uniqueValue` renderer classes on `util_band`; the same field drives the ledger bar colour, so the map and the rail cannot disagree |
| `@strata/export` (PDF · CSV) | ✅ the composed PDF and the ledger CSV. Every export carries the denominator note, the as-of, the limit effective date and the generated-book label |
| Atlas / feature report | ❌ an atlas is a per-feature product; a bucket is not a feature a report is written about |
| Plugins: search · routing/isochrones · time slider | ❌ all three barred — address search (sibling), drive-time (boundary), time (no series) |
| Editing (`@strata/feature-arcgis` `applyEdits`) | ❌ **barred by the boundary.** No writable authenticated ESRI backend is named; read-only end to end |
| i18n / bilingual | ❌ **deliberately not used: English-only product decision** (see `lang-switch`) |
| Structured theme (roles · type scale · motion · states) | ✅ §2.8 |
| Freestyle charter §10.2 (app-local widget) | ✅ one — `limit-ledger` (§2.10), with a named fallback |

---

## 3. Data sources

**Market: US-California.** Every public source below is US-federal, keyless, and — the binding test for
this category — **holdable inside a bank's perimeter**, with the bulk path recorded in §4. A source that
can only be answered by a live call out of the network disqualifies itself, and two did (§3.3).

**This app has no designated public data source for its subject matter**, which is unusual and worth
stating plainly: the exposure book and the limits are both the customer's. The only public objects it
needs are the **reporting geography** and the **industry classification** — and it uses two further
published datasets purely as **anchors for the generated book**, never as figures on screen.

### 3.1 The public lane — real, and never synthesized

| Role | Authority | URL | Fields used | Vintage | The trap |
|---|---|---|---|---|---|
| **Reporting geography — the bucket polygons** | US Census Bureau, TIGERweb | `https://tigerweb.geo.census.gov/arcgis/rest/services/TIGERweb/tigerWMS_ACS2023/MapServer/82` (`STATE='06'`) | `GEOID` · `BASENAME` · `OBJECTID` | **January 1, 2023 vintage**, printed in the layer's own `description` | **T1 · T2 · T3 · T4.** `objectIdFieldName` is `null` in the layer document and `OBJECTID` in the query response; the extent is served in Web Mercator; sixteen vintages of this geography are live simultaneously and the **layer id moves between them** (counties are `/78` in ACS2022 and `/82` from ACS2023 on), so swapping the vintage while keeping the id silently binds **Tribal Block Groups** with HTTP 200 |
| **Industry classification — the sector code list** | US Census Bureau, 2022 NAICS | `https://www.census.gov/naics/2022NAICS/2022_NAICS_Structure.xlsx` | 2-digit code · title | **2022 NAICS** (revised every five years) | **T7/T8.** Three of the twenty sector codes are **ranges** (`31-33`, `44-45`, `48-49`) and arrive as strings while the other seventeen arrive as integers; and every title carries a trailing **`T`** marker glued to the text (`"UtilitiesT"`) |

Both are rendered by the app. Nothing else public reaches the screen.

### 3.2 The anchors behind the generated book — published figures, used at build time only

Neither of these appears on screen as a figure. They exist so the generated book is **derived from
published figures rather than invented**, which is the only condition under which a synthetic lane is
permitted at all.

| Role | Authority | URL | What it anchors | Vintage | The trap |
|---|---|---|---|---|---|
| **Geographic lending mix and loan size** | CFPB / FFIEC HMDA Data Browser | `https://ffiec.cfpb.gov/v2/data-browser-api/view/aggregations` | the share of the book each county carries, each county's mean loan size, **and the unmatched rate** | 2023 reporting year | **T9 · T10 · T11 · T12.** 1.21 % of the state's lending by amount belongs to **no county** and averages 2.66× the matched mean; `counties=a,b,c` **aggregates into one row** rather than grouping; `states=` **silently wins** over `counties=` while echoing both back; and the host **403s some User-Agents and serves others** |
| **Sector mix within each county** | US Census Bureau, County Business Patterns | `https://www2.census.gov/programs-surveys/cbp/datasets/2023/cbp23co.zip` | the share of each county's book attributed to each NAICS sector | 2023 | **T12/T13/T14.** A `999` pseudo-county sits inside the county file; the published data uses `31----`/`44----`/`48----` where the code list uses `31-33`/`44-45`/`48-49`; and sector **92** is absent from the data while `99` (not a sector) is present |

### 3.3 The proprietary lane — generated, seeded, labelled

**Everything about the institution is invented, and it is the most invented object in this category.**
Seed **20260817**, recorded here so the numbers reproduce exactly.

| Object | How it is derived | What it is labelled |
|---|---|---|
| **The book** — ~8,700 exposures | Total book set to **2.00 % of the published 2023 California origination total** ($231.676 bn → **$4.634 bn**). Each county's share ∝ its published 2023 origination **amount** (§4.5); each exposure drawn lognormal, calibrated to that county's published **mean** loan size; each exposure's sector drawn ∝ that county's published CBP establishment counts by sector (§4.6). Attached to a **county code**, never to a point, an address or a parcel | `GENERATED — seed 20260817` on every row, in every popup and in every export |
| **The unmatched lane** — rows that join to no bucket | **0.458 % by count and 1.209 % by amount**, the rates **measured** in the published HMDA data (§4.5): 1,987 of 433,460 originations, $2.801 bn of $231.676 bn, whose mean is **2.66× the matched mean**. The generated lane reproduces both rates, so the app's unmatched figure is calibrated to a published one rather than guessed | on screen as a KPI with **both** figures, and in the export |
| **The balance sheet** | Total loans $4.634 bn; **total risk-based capital $618.6 m**, set so that total CRE ÷ total risk-based capital = **412.0 %**, inside the range published in California bank filings for 2025-12-31 (411.1 % and 469 %); Tier 1 = 90 % of that = $556.8 m; ACL = 1.30 % of loans = $60.2 m; Tier 1 + ACL = $617.0 m; C&D 14 % of the book → **104.9 %** of total risk-based capital, past the screening criterion | `illustrative institution` in the notice bar and the export |
| **The limits** | An illustrative board appetite statement: one line per county bucket, each with **its own amber sub-limit as a field** (never a fixed percentage — §2.5), and each with `effective_from` / `effective_to`. **Two versions ship** (2025-01-01 and 2026-07-01) so a breach can be read against the limit that applied at the time | `illustrative appetite limits — not any institution's`, persistently, and beside every limit figure |
| **Buckets with no line** | A deliberate subset of counties carries exposure and **no** appetite line, because a real appetite statement never covers every bucket | the `no line set` band, `○`, never coloured as *under* |

**Nothing generated is ever mixed into a figure that is measured.** The four public figures on screen —
the boundary count, the boundary vintage, the sector code list, and the unmatched *rate* the lane is
calibrated to — carry their citation. Every other number on screen carries the generated label.

### 3.4 Sources considered and rejected — the finding is part of the product

| Source | Why it was wanted | Verdict |
|---|---|---|
| **FFIEC CRA disclosure flat files** (`www.ffiec.gov/cra/`) | small-business lending **by county**, the best possible anchor for a *commercial* book rather than a mortgage one | ⛔ **the entire host answers HTTP 403 with a 244 KB HTML body** on every path tried (T15). Not a rate limit and not a missing file — a WAF verdict that returns content. The sector anchor falls back to CBP establishments |
| **Census ACS API** (`api.census.gov`) | per-county denominators and demographics | ⛔ **key-gated** — HTTP 302 with an empty body (T16). Disqualified twice over under this category's boundary: it needs a key *and* it is a live external call. The open substitute is the ACS summary-file bulk data |
| **A tract-grain bucket set** | a finer geography than a county | ⛔ **rejected on a measurement, not a preference** (T4): 4,990 of 9,129 California tracts change geometry between the 2022 and 2025 vintages of the *same* service family while the GEOID set stays identical, so a vintage mismatch at tract grain is invisible to every check a builder would run. At **county** grain the same comparison moves at most 0.0489 % and the 2022→2023 geometry is byte-identical |
| **A per-counterparty (Basel LEX) computation** | the one hard regulatory limit in §1.b | ⛔ **out of scope by construction**: it needs a counterparty-group graph the app does not have and will not build. It appears as a **named absence** in the portfolio strip (§2.5) rather than as a silent omission |

---

## 4. Verify

Everything below was run on **2026-08-17**. The literal output is pasted here — this recipe cites no
other file for a probe result. Traps are numbered **T1 … T16** and are referenced from §2, §3, §5 and §6.

### 4.1 The reporting geography — the layer the app binds

```
### PROBE  https://tigerweb.geo.census.gov/arcgis/rest/services/TIGERweb/tigerWMS_ACS2023/MapServer/82
### where = STATE='06'
-- 1. IDENTITY -------------------------------------------------
  {"name": "Counties", "type": "Feature Layer", "objectIdField": null, "geometryType": "esriGeometryPolygon", "maxRecordCount": 100000, "capabilities": "Map,Query,Data", "sr": 102100, "supportsPagination": true}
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

-- 4. FIELD REALITY --------------------------------------------
  GEOID     non-null: {"count": 58}
  BASENAME  non-null: {"count": 58}

-- 6. EXTENT (outSR=4326) --------------------------------------
  {"xmin": -124.482003000119, "ymin": 32.52950800017594, "xmax": -114.1312109996437, "ymax": 42.00950300018286}
```

> **T1 — `objectIdFieldName` is `null` in the layer metadata and `OBJECTID` in the query response.** The
> service description reports no object-id field at all; the `returnIdsOnly` response names `OBJECTID`.
> **Read the query response, never the layer document**, and bind read-only. This is the directional OID
> rule in its most common form: the metadata is silent, not wrong, and a builder who trusts the silence
> writes no OID at all.

> **T2 — the extent is served in `sr: 102100`.** Web Mercator. Ask for `outSR=4326` on every request and
> never measure `AREALAND`/`Shape__Area` in the native projection. Everything this app stores is 4326.

The finer grain was probed and **not** bound (§3.4):

```
### PROBE  https://tigerweb.geo.census.gov/arcgis/rest/services/TIGERweb/tigerWMS_ACS2023/MapServer/8
### where = STATE='06'
  {"name": "Census Tracts", "objectIdField": null, "geometryType": "esriGeometryPolygon", "maxRecordCount": 100000, "sr": 102100}
  description: Census Tracts; January 1, 2023 vintage
  count : {"count": 9129}     ids : objectIdFieldName='OBJECTID' len=9129
  GEOID non-null: {"count": 9129}
```

### 4.2 Sixteen live vintages, and the layer id moves between them

```
$ curl -s "https://tigerweb.geo.census.gov/arcgis/rest/services/TIGERweb?f=json"
{"currentVersion":11.5,"folders":[],"services":[
  {"name":"TIGERweb/AIANNHA","type":"MapServer"}, {"name":"TIGERweb/CBSA","type":"MapServer"},
  {"name":"TIGERweb/Hydro",...}, {"name":"TIGERweb/Labels",...}, {"name":"TIGERweb/Legislative",...},
  {"name":"TIGERweb/Places_CouSub_ConCity_SubMCD",...}, {"name":"TIGERweb/PUMA_TAD_TAZ_UGA_ZCTA",...},
  {"name":"TIGERweb/Region_Division",...}, {"name":"TIGERweb/School",...},
  {"name":"TIGERweb/Special_Land_Use_Areas",...}, {"name":"TIGERweb/State_County",...},
  {"name":"TIGERweb/tigerWMS_ACS2012",...}, {"name":"TIGERweb/tigerWMS_ACS2013",...},
  {"name":"TIGERweb/tigerWMS_ACS2014",...}, {"name":"TIGERweb/tigerWMS_ACS2015",...},
  {"name":"TIGERweb/tigerWMS_ACS2016",...}, {"name":"TIGERweb/tigerWMS_ACS2017",...},
  {"name":"TIGERweb/tigerWMS_ACS2018",...}, {"name":"TIGERweb/tigerWMS_ACS2019",...},
  {"name":"TIGERweb/tigerWMS_ACS2021",...}, {"name":"TIGERweb/tigerWMS_ACS2022",...},
  {"name":"TIGERweb/tigerWMS_ACS2023",...}, {"name":"TIGERweb/tigerWMS_ACS2024",...},
  {"name":"TIGERweb/tigerWMS_ACS2025",...}, {"name":"TIGERweb/tigerWMS_Census2010",...},
  {"name":"TIGERweb/tigerWMS_Census2020",...}, {"name":"TIGERweb/tigerWMS_CurrentBlocks",...},
  {"name":"TIGERweb/tigerWMS_Current",...}, {"name":"TIGERweb/tigerWMS_ECON2012",...},
  {"name":"TIGERweb/tigerWMS_PhysicalFeatures",...}, {"name":"TIGERweb/Tracts_Blocks",...},
  {"name":"TIGERweb/Transportation",...}, {"name":"TIGERweb/TribalTracts",...},
  {"name":"TIGERweb/Urban",...}, {"name":"TIGERweb/US_InternationalBoundary_Line",...},
  {"name":"TIGERweb/USLandmass","type":"MapServer"}]}

$ layer ids for "Census Tracts" / "Counties", per vintage
  tigerWMS_ACS2022    : tracts /6   counties /78
  tigerWMS_ACS2023    : tracts /8   counties /82
  tigerWMS_ACS2025    : tracts /8   counties /82
  tigerWMS_Current    : tracts /8   counties /82
  tigerWMS_Census2020 : tracts /6   counties /82
```

Sixteen of those services carry census tracts — `tigerWMS_ACS2012` … `ACS2019`, `ACS2021` … `ACS2025`,
`Census2010`, `Census2020` and `Current`. **`ACS2020` is absent**, so a build that derives a service name
from a data year will 404 on exactly one year and succeed on every other.

> **T3 — swap the vintage and keep the layer id, and the request still succeeds with the wrong geography.**
> `/6` is *Census Tracts* in ACS2022 and *Tribal Block Groups* from ACS2023 on:
>
> ```
> ### PROBE  .../tigerWMS_ACS2023/MapServer/6   (where = 1=1)
>   {"name": "Tribal Block Groups", "geometryType": "esriGeometryPolygon", "maxRecordCount": 100000}
>   description: Tribal Block Groups; January 1, 2023 vintage
>   count : {"count": 934}     ids : objectIdFieldName='OBJECTID' len=934
>   GEOID non-null: {"count": 934}
>
> ### PROBE  .../tigerWMS_ACS2025/MapServer/6   (where = 1=1)
>   {"name": "Tribal Block Groups", ...}   count : {"count": 936}
> ```
>
> HTTP 200, real polygons, a fully-populated `GEOID`, a plausible-sounding vintage in the description —
> and a national extent instead of a state one. The standing advice *"bind by layer id with the vintage
> recorded, never by name"* is **half the rule**: the id is only stable **within** a vintage. Bind by
> **service + id together**, and assert the layer's `name` on every build. The counterpart failure is
> louder but easier: `.../tigerWMS_ACS2023/MapServer/78` returns an error object with no `fields` key.

### 4.3 The vintage cost, measured at both grains — this is what chose the bucket grain

Every California county and tract fetched from three vintages and compared on `GEOID` and `AREALAND`:

```
$ python compare_vintages.py
ACS2022 CA tracts : 9129
ACS2025 CA tracts : 9129
in 2022 not 2025  : 0 []
in 2025 not 2022  : 0 []
tracts with numerically different AREALAND: 4990 of 9129
  differing by >1%: 62
    06073021600 3175679 -> 3609750 +13.7%
    06059099307 1151050 -> 1278654 +11.1%
    06059063500 1621161 -> 1780243  +9.8%
    06059099311  968402 -> 1051146  +8.5%
    06059099310  854921 ->  912267  +6.7%
    06059099220 2826187 -> 3008781  +6.5%
    06073003207 5212827 -> 5540755  +6.3%
    06019004411 4467649 -> 4732828  +5.9%
  CA total tract land area 2022 403673296401 m2 -> 2025 403676491638 m2  (+0.0008%)

counties: GEOID sets equal across 2022 / 2023 / 2025 : True   58 58 58
  2022->2023: counties with changed AREALAND  0/58
  2023->2025: counties with changed AREALAND 58/58  max move Orange 2053499195 -> 2054502931 (+0.0489%)
```

> **T4 — a boundary-vintage mismatch is invisible to every check a builder would naturally run.** The
> count is identical (9,129), the GEOID set is identical (zero added, zero removed), the join rate is
> therefore 100 %, and the statewide total land area moves by 0.0008 % — while **54.7 % of the individual
> tract geometries have moved**, one of them by 13.7 %. Nothing in a join report, a row count or a
> statewide total would show it, and yet which polygon a position falls inside is exactly what decides
> which bucket its exposure lands in.
>
> **The design consequence, and it is the reason the app buckets by county:** at county grain the same
> comparison is negligible — **2022→2023 is byte-identical on all 58**, and 2023→2025 moves at most
> 0.0489 %. The app pins **one** vintage (`tigerWMS_ACS2023`, matching the 2023 reporting year of both
> published anchors), prints it in the notice bar, and asserts the layer name and the 58-row count on
> every build. A tract-grain version of this app would need a vintage contract with the bank before it
> could be trusted, and this recipe says so rather than shipping the finer grain because it looks better.

> **T5 — the same field changes type between vintages of the same service family.**
>
> ```
> ACS2022 /6 {'GEOID': 'esriFieldTypeString', 'AREALAND': 'esriFieldTypeDouble',  'AREAWATER': 'esriFieldTypeDouble',  'OBJECTID': 'esriFieldTypeOID'}
> ACS2023 /8 {'GEOID': 'esriFieldTypeString', 'AREALAND': 'esriFieldTypeDouble',  ...}
> ACS2025 /8 {'GEOID': 'esriFieldTypeString', 'AREALAND': 'esriFieldTypeString',  'AREAWATER': 'esriFieldTypeString', 'OBJECTID': 'esriFieldTypeOID'}
> ```
>
> `AREALAND` is a **Double** through ACS2023 and a **String** by ACS2025 — so a numeric `WHERE`, a `SUM()`
> or a client-side comparison that worked against one vintage fails or silently string-compares against
> the other. Cast on read; never assume a numeric-looking column is numeric.
>
> **Re-read 2026-10-13:** `ACS2023/82` and `ACS2025/8` now type `AREALAND`/`AREAWATER` as
> **`esriFieldTypeBigInteger`** (`ACS2022/6` still says Double). Same field, a third type, so the type is a property of
> the read, not of the vintage. The ACS2023 county layer also now serves the ACS2025 area values (57 of 58 counties
> differ from this app's 2026-08-17 read). GEOIDs are unchanged, and the app draws no area figure.

### 4.4 CORS and the delivery route

```
$ curl -sI -H "Origin: http://localhost:8041" ".../tigerWMS_ACS2023/MapServer/82?f=json"
HTTP/1.1 200
Access-Control-Allow-Origin: http://localhost:8041
Access-Control-Allow-Credentials: true

$ curl -sI -X OPTIONS -H "Origin: http://localhost:8041" \
       -H "Access-Control-Request-Method: GET" ".../tigerWMS_ACS2023/MapServer/82/query"
HTTP/1.1 200 OK
(no Access-Control-Allow-Origin header)
```

> **T6 — the GET echoes the Origin and the OPTIONS preflight does not.** A simple browser GET succeeds; a
> request carrying any custom header triggers a preflight that returns 200 **with no ACAO header**, and
> the browser rejects it. Keep browser requests simple — or, as here, do not make them at runtime at all.

**On-prem paths, all verified reachable and keyless:**

```
https://www2.census.gov/geo/tiger/TIGER2023/COUNTY/tl_2023_us_county.zip   (TIGER bulk, counties)
https://www.census.gov/naics/2022NAICS/2022_NAICS_Structure.xlsx           HTTP 200  88,218 bytes
https://www2.census.gov/programs-surveys/cbp/datasets/2023/cbp23co.zip     HTTP 200  12,919,520 bytes
https://www2.census.gov/programs-surveys/cbp/datasets/2022/cbp22co.zip     HTTP 200  13,723,814 bytes
```

```
$ curl -sI -H "Origin: http://localhost:8041" "https://www.census.gov/naics/2022NAICS/2022_NAICS_Structure.xlsx"
HTTP/1.1 206 Partial Content
Access-Control-Allow-Origin: *

$ curl -sI -H "Origin: http://localhost:8041" "https://www2.census.gov/.../naics-descriptions/naics2017.txt"
HTTP/1.1 206 Partial Content
(no Access-Control-Allow-Origin header)
```

`www.census.gov` is browser-open; `www2.census.gov` is not. Both are build-time downloads here, so
neither posture affects the running app — which is the point: **the shipped app makes no call to any
public host.**

### 4.5 The geographic anchor — and the unmatched rate that reaches the screen

```
$ curl "https://ffiec.cfpb.gov/v2/data-browser-api/view/aggregations?years=2023&states=CA&actions_taken=1"
{"parameters":{"state":"CA","actions_taken":"1"},
 "aggregations":[{"count":433460,"sum":2.3167607E11,"actions_taken":"1"}],"servedFrom":"cache"}
HTTP 200
```

One request per county, 58 of 58 returned:

```
$ python hmda_counties.py
counties returned: 58 of 58   failed: []
sum of 58 counties : 431473 originations / $228.8749 bn
statewide          : 433460 originations / $231.6761 bn
difference         : 1987 originations / $2.8011 bn  (1.2091% by amount, 0.4584% by count)

--- top 10 CA counties by 2023 origination amount ---
  06037  82635   $  54.880 bn  mean $664,127
  06073  39330   $  22.024 bn  mean $559,987
  06059  33069   $  21.064 bn  mean $636,961
  06085  16170   $  15.935 bn  mean $985,455
  06065  39544   $  15.887 bn  mean $401,743
  06001  16472   $  11.195 bn  mean $679,634
  06071  29617   $  10.432 bn  mean $352,235
  06013  15291   $   8.342 bn  mean $545,528
  06067  21330   $   7.668 bn  mean $359,484
  06081   6469   $   7.023 bn  mean $1,085,682
--- bottom 5 ---
  06091     34   $   0.010 bn  mean $300,588
  06003     33   $   0.014 bn  mean $436,515
  06049     79   $   0.015 bn  mean $184,494
  06105    130   $   0.030 bn  mean $230,462
  06027    150   $   0.045 bn  mean $301,600
```

> **T9 — the residual is real, it is systematic, and it is the app's honesty figure.** 1,987 originations
> worth **$2.801 bn** belong to the state total and to no county. Their mean is **$1,409,713 — 2.66× the
> $530,444 mean of the rows that do map.** The rows that fail to join are *systematically larger*, so a
> concentration report that silently drops them understates every bucket and understates the largest ones
> most. This is measured on published data, before a single synthetic row exists, and it is why the
> generated book reproduces **both** rates and why the unmatched KPI prints **both** figures.

> **T10 — `counties=` does not group; it unions.** Listing three counties returns **one** row:
>
> ```
> $ curl "…/aggregations?years=2023&counties=06037,06059,06073&actions_taken=1"
> {"parameters":{"county":"06037,06059,06073","actions_taken":"1"},
>  "aggregations":[{"count":155034,"sum":9.796814E10,"actions_taken":"1"}],"servedFrom":"cache"}
> HTTP 200
> ```
>
> Per-county figures need **one request per county**. Grouping works only on the filters the API chose to
> group on — and there is no error, no warning and no hint in the response that you asked for a breakdown
> and received a total.

> **T11 — `states` silently outranks `counties`, and the response echoes both.** The most dangerous
> response of the whole probe:
>
> ```
> $ curl "…/aggregations?years=2023&states=CA&counties=06037&actions_taken=1"
> {"parameters":{"state":"CA","county":"06037","actions_taken":"1"},
>  "aggregations":[{"count":433460,"sum":2.3167607E11,"actions_taken":"1"}],"servedFrom":"cache"}
> HTTP 200
> ```
>
> The `parameters` block confirms the county filter was received; the aggregation is the **statewide**
> total, unchanged. A builder who narrows a working statewide query by adding a county gets the state's
> number labelled as the county's, at HTTP 200, with the filter echoed back as proof it was applied.

> **T12 — a 403 from this host is a User-Agent verdict, not an availability verdict.** The same URL,
> four User-Agents, one minute apart:
>
> ```
> strata-probe/1.0       HTTP 403
> Mozilla/5.0            HTTP 403
> python-urllib/3.12     HTTP 200
> curl/8.5.0             HTTP 200
> (curl default)         HTTP 200
> ```
>
> The first pass of the 58-county pull returned 0 of 58 and would have been recorded as a dead endpoint.
> Probe an apparently-dead host with a second User-Agent before calling it dead — and note that the
> *browser-looking* UA is the one that is blocked.

### 4.6 The sector anchor, and the two published lists that disagree

```
$ curl -o cbp23co.zip "https://www2.census.gov/programs-surveys/cbp/datasets/2023/cbp23co.zip"
HTTP 200  12,919,520 bytes  ct=application/zip
members: ['cbp23co.txt']
columns(23): ['fipstate','fipscty','naics','emp_nf','emp','qp1_nf','qp1','ap_nf','ap','est',
              'n<5','n5_9','n10_19','n20_49','n50_99','n100_249','n250_499','n500_999', …]
CA rows: 45231
CA county codes in file: 59
  ['001','003','005',…,'113','115','999']

--- CA establishments by 2-digit NAICS sector (CBP 2023) ---
  11   est=2031     emp=27774       0.20%
  21   est=620      emp=16440       0.06%
  22   est=1474     emp=68590       0.14%
  23   est=86763    emp=870789      8.43%
  31   est=35297    emp=1157161     3.43%
  42   est=54671    emp=809519      5.31%
  44   est=106675   emp=1702044    10.36%
  48   est=39437    emp=788704      3.83%
  51   est=27337    emp=891634      2.66%
  52   est=49165    emp=634885      4.78%
  53   est=65036    emp=322016      6.32%
  54   est=143859   emp=1430820    13.97%
  55   est=4575     emp=387202      0.44%
  56   est=48724    emp=1738165     4.73%
  61   est=17196    emp=461735      1.67%
  62   est=132345   emp=2347305    12.85%
  71   est=33853    emp=355462      3.29%
  72   est=95950    emp=1788957     9.32%
  81   est=83407    emp=603824      8.10%
  99   est=1197     emp=1773        0.12%
  TOTAL est=1029612
  "------" total-for-all-sectors rows: 59   sum est=1029689
  sum over the 58 real counties      : 1028026
  two-digit-with-dashes codes present:
   ['------','11----','21----','22----','23----','31----','42----','44----','48----','51----',
    '52----','53----','54----','55----','56----','61----','62----','71----','72----','81----','99----']
  92 present at all? False
```

> **T13 — a `999` pseudo-county sits inside the county file.** 59 county codes for California's 58
> counties. The `999` row carries **1,663 establishments** (1,029,689 − 1,028,026). Summing "by county"
> without excluding it double-counts, and the excess is small enough to look like rounding.

> **T14 — the published code list and the published data do not use the same sector keys, and one sector
> is missing from the data entirely.** The 2022 NAICS structure publishes **20** sectors including
> `31-33`, `44-45`, `48-49` and **`92` Public Administration**. CBP publishes **19**, keyed `31----`,
> `44----`, `48----` (with no `32/33/45/49` rows, so there is no double count), **omits `92`**, and adds
> **`99` Industries not classified**, which is not a NAICS sector at all. The app therefore ships the
> **19 sectors CBP actually publishes for California** as the sector scope, renders **92 as a named
> absence** rather than as a zero, and excludes `99` with its count printed. A sector list assembled from
> the code list and populated from the data would have twenty rows, one of them permanently empty and one
> of them silently missing.

```
$ curl -o naics2022.xlsx "https://www.census.gov/naics/2022NAICS/2022_NAICS_Structure.xlsx"
HTTP 200  88,218 bytes  ct=application/vnd.openxmlformats-officedocument.spreadsheetml.sheet
sheet: ['2022 NAICS Structure']   rows: 2147
  row 3 header: ['Change Indicator', '2022 NAICS Code', '2022 NAICS Title', None, None, None]
--- the 20 sector rows, exactly as published ---
  11     Agriculture, Forestry, Fishing and HuntingT
  21     Mining, Quarrying, and Oil and Gas ExtractionT
  22     UtilitiesT
  23     ConstructionT
  31-33  ManufacturingT
  42     Wholesale TradeT
  44-45  Retail TradeT
  48-49  Transportation and WarehousingT
  51     InformationT
  52     Finance and InsuranceT
  53     Real Estate and Rental and LeasingT
  54     Professional, Scientific, and Technical ServicesT
  55     Management of Companies and EnterprisesT
  56     Administrative and Support and Waste Management and Remediation ServicesT
  61     Educational ServicesT
  62     Health Care and Social AssistanceT
  71     Arts, Entertainment, and RecreationT
  72     Accommodation and Food ServicesT
  81     Other Services (except Public Administration)T
  92     Public AdministrationT
sector count: 20
```

> **T7 — the sector code column holds two different types.** Seventeen codes arrive as **integers** (`11`,
> `21`, `22`, …) and three as **strings** (`"31-33"`, `"44-45"`, `"48-49"`). A numeric sector key breaks
> on three of twenty sectors, and a string key needs the integers zero-padded to two characters. Read the
> column as text and normalise on the way in.

> **T8 — the trilateral-agreement marker is glued to the title.** Every sector title ends in a literal
> **`T`** (`"UtilitiesT"`, `"ConstructionT"`), with `*`/`**`/`***`/`****` markers on other rows, and the
> legend for those markers lives in a free-text note in **row 2**, not in a column. Loading the title
> naively puts *"UtilitiesT"* on a board pack. Strip the trailing marker characters, and keep the raw
> title alongside so the strip is auditable.

### 4.7 The two sources that disqualified themselves

```
$ curl -sI "https://www.ffiec.gov/cra/"                        → HTTP 403  244,371 bytes  text/html
$ curl -sI "https://www.ffiec.gov/cra/craflatfiles.htm"        → HTTP 403  244,440 bytes  text/html
$ curl -sI "https://www.ffiec.gov/cra/craflatfiles.html"       → HTTP 403  244,443 bytes  text/html
$ curl -sI "https://www.ffiec.gov/npw/FinancialReport/"        → HTTP 403  244,440 bytes  text/html
$ curl -sI "https://www.ffiec.gov/cra/pdf/2023exp_discl.zip"   → HTTP 403  244,455 bytes  text/html
   … and the same craflatfiles.htm answers HTTP 404 to a python-urllib or Mozilla User-Agent.
```

> **T15 — the whole host is behind a WAF that answers 403 with a quarter-megabyte of HTML, and the status
> code changes with the User-Agent.** A pipeline that checks only "did I get bytes?" ingests the
> interstitial; one that checks only the status code records a 404 (file gone) or a 403 (forbidden)
> depending on which client it used. **CRA small-business lending by county is therefore unavailable**,
> which is a real loss: it is a better anchor for a commercial book than establishment counts are. The
> sector anchor falls back to CBP, and the recipe says which anchor it wanted.

```
$ curl -s -w "HTTP %{http_code}  bytes=%{size_download}\n" \
   "https://api.census.gov/data/2023/acs/acs5?get=NAME,B01003_001E&for=county:*&in=state:06"
HTTP 302  bytes=0
```

> **T16 — the ACS API is key-gated and returns a redirect with an empty body, not an error.** Under this
> category's sovereignty boundary it is disqualified twice: it needs a key, and it is a live external
> call the app could not make from inside a bank's network. The open substitute, if a demographic
> denominator is ever wanted, is the ACS summary-file bulk data on `www2.census.gov`.

### 4.8 What the app asserts on every build

Derived from the above, and asserted by the suites in §6 rather than trusted:

| Assertion | Value |
|---|---|
| bound layer name | `Counties` — **not** `Tribal Block Groups` (T3) |
| bound layer vintage | `Counties (or statistically equivalent entities); January 1, 2023 vintage` |
| bucket count | **58**, and the ledger renders 58 cards with no cap |
| object id field | read from the query response, `OBJECTID` (T1) |
| geometry | EPSG:4326 on disk, `outSR=4326` on fetch (T2) |
| sector scope | **19** CBP-published sectors + *All sectors*; `92` present as a named absence; `99` excluded, count printed (T14) |
| county anchor | 58 counties summing to 431,473 / $228.8749 bn (T9) |
| unmatched lane | 0.4584 % by count, 1.2091 % by amount, mean ratio 2.66× (T9) |
| runtime network calls to a public host | **zero** |

---

## 5. Build steps

**Path: the house vanilla pattern** — `index.html` + a DOM-free domain module + `layers.mjs` + a
zero-dependency `server.mjs`, MapLibre **vendored locally** under `app/vendor/` (never fetched from a CDN
at runtime — a bank's perimeter does not reach one), no bundler and no API key, per
[`building-apps.md`](strata/docs/guide/building-apps.md) §1. The `AppLayout` in §2.6 ships alongside as
`app-layout.json`, the declarative record of the same design, validated against `@strata/schema`.

**Why this path and not the React `<StrataApp>` path**, stated so the two can be reconciled later: this
app needs three things the React path cannot give it today without more glue than the app itself —
**rows** in its data source (§2.9 G5), a **map that emits** (§2.9 G3), and a **ranked list widget that
scroll-and-highlights** (§2.10). Two of the three are app-local code either way. When
`strata/packages/*` is installed and built, render `app-layout.json` with the `limit-ledger` merged in via
`mergeRegistry` and the G3 bridge passed through `StrataApp.context`; the layout is authored so that path
works unchanged.

**5.1 — Scaffold.** `/new-app` with the §2.1 silhouette and the §2.8 `ThemeSpec`. One page,
`type:"fixed"`. Confirm a clean build before any data is bound.

**5.2 — Pull the public lane, at build time, into the app folder.** A script, committed, so the fetch is
reproducible and the running app never calls out:

1. `tigerWMS_ACS2023/MapServer/82`, `where=STATE='06'`, `outSR=4326`, `f=geojson` → `data/ca_counties.geojson`.
   **Assert the layer's `name` is `Counties` and the count is 58 before writing** (T3). Read
   `objectIdFieldName` from the query response and record it; do not assume it (T1). Simplify for display
   only if the simplified file is written beside the full one, never over it.
2. `2022_NAICS_Structure.xlsx` → `data/naics_sectors.json`. Read the code column **as text**, zero-pad the
   two-digit codes, keep `31-33`/`44-45`/`48-49` as strings (T7), and strip the trailing `T`/`*` markers
   while keeping the raw title in a second field (T8).
3. `cbp23co.zip` → `data/cbp_ca_sector_by_county.json`. Filter `fipstate='06'`, take the `NN----` rows,
   **drop `fipscty='999'`** (T13), drop `99----` but record its count, and map CBP's `31/44/48` keys onto
   the code list's `31-33`/`44-45`/`48-49` (T14).
4. HMDA, **one request per county** (T10), with a User-Agent that is served (T12), and **never** with
   `states=` and `counties=` in the same request (T11) → `data/hmda_ca_2023_by_county.json`. Assert the
   58-county sum and the residual against §4.5 before writing.

**5.3 — Generate the book and the limits.** A build-time script, seeded and committed, so the numbers
reproduce exactly:

1. `random.Random(20260817)`.
2. Total book **$4.634 bn** = 2.00 % of the published 2023 California origination total. Draw ~8,700
   exposures: county ∝ that county's published origination **amount**; `exposure_usd` lognormal
   calibrated to that county's published **mean** loan size; `sector_code` ∝ that county's CBP
   establishment counts by sector; `product` from a stated illustrative mix.
3. **The unmatched lane**: assign `county_geoid = null` to 0.4584 % of rows by count and 1.2091 % by
   amount (T9) — i.e. draw the unmatched rows from the top of the size distribution so the measured 2.66×
   mean ratio is reproduced. These rows are **carried, never dropped**, and never enter a bucket.
4. Balance sheet, from §3.3: total loans $4.634 bn · total risk-based capital $618.6 m · Tier 1 $556.8 m ·
   ACL $60.2 m · Tier 1 + ACL $617.0 m · C&D 14 % · CRE 55 %.
5. The illustrative appetite statement: one line per county bucket, each carrying `limit_pct`,
   `amber_pct` (**a field, never a rule of thumb** — §2.5), `effective_from`, `effective_to`, and a
   deliberate subset of counties with **no line at all**. Two versions: `2025-01-01` and `2026-07-01`.
6. Aggregate the book into buckets — `@strata/processing`'s dissolve-with-stats, run **here at build
   time**, not at runtime, so every reader sees the same figures. For each
   (county × sector-scope × product-scope × denominator) write the **key** — `county_geoid` (the
   TIGERweb `GEOID`), `bucket_name` (the TIGERweb `BASENAME`), `sector_code`, `product`, `denominator` —
   and the **reading**: `exposure_usd`, `median_exposure_usd`, `n_exposures`, `denominator_usd`,
   `concentration_pct`, `utilisation_pct`, `limit_pct`, `amber_pct`, `limit_effective_from`, `headroom_usd`,
   `headroom_loans`, `headroom_loans_to_amber`, `binding_line` (a word, not a code), `util_band`
   (`under|watch|breach|noline`), and the 0/1 integers `is_breach` and `is_watch` (§2.9 G2). Add
   `generated: "GENERATED — seed 20260817"` to every row. **Only `county_geoid` and `bucket_name` come
   from a published source** (§4.1); every other field is generated, and the popup says so.
7. Write `data/ledger.json` (the rows) beside `data/ca_counties.geojson` (the geometry). **Do not
   duplicate the geometry per row** — 58 polygons joined in memory by `GEOID` is the whole reason this
   app is small. Assert the realised book total within 1 % of $4.634 bn before committing.

**5.4 — The map spec.** `layers.json`, genuine ESRI Web Map JSON, EPSG:4326, keyless `vt-gray` basemap (a `VectorTileLayer` + the catalog `styleUrl`):
one operational layer, `buckets`, `layerType: "GeoJSON"`, `source.kind: "geojson"`, pointed at
`ca_counties.geojson`, with the reading's fields written onto the features by the app.

**5.5 — Symbology.** `/symbology`, genuine ESRI `drawingInfo`: a `uniqueValue` renderer on **`util_band`**
with the four §2.8 fills at **alpha 40/255**, and an `outline` on the `breach` class at 2 px `#96181C`.
**Do not author a hatch** — non-solid fill styles compile to solid with a warning (§2.9 G8), so the
`no line set` state is carried by colour, by the `○` glyph and by a legend row written as a sentence.
Never `esriSMSPath`. The choropleth is on the **band**, never on exposure size.

**5.6 — Assemble the shell, and feed it.** Build §2.1 exactly: header (title · four denominator buttons ·
as-of · Export · theme), persistent notice `card`, the splitter, the ledger panel (rank cards → divider →
three KPIs → denominator note → Scope), the map section with the floating bucket-detail card, the
portfolio strip and the status bar. The ledger opens at 380 px, clamps 300–560, and resizes from the
pointer **and** the arrow keys. Nothing is `resizable:false`.

The app owns its rows (§2.9 G5): it loads `ledger.json`, filters it by the current
`{denominator, sector, product}`, joins to the 58 polygons by `GEOID`, writes `util_band` and the
reading's fields onto the features, and hands the same filtered rows to the ledger, the three KPIs and
the detail card. **One derivation, one set of numbers** — the map and the rail cannot disagree because
they read the same array.

**5.7 — Wire.** Author the eleven connections in §2.7 and no others: every trigger used there is one a
shipped widget genuinely emits (§2.9 G7), and adding a wire on `export` or on a `table`'s widget id would
look correct and never fire (§2.9 G4, G7). Confirm the signature loop first and on its own, **both ways**:
card → map isolates and flies; map → the card scrolls into view and highlights; second click on either →
released.

**5.8 — The denominator, end to end.** With the loop working, change the denominator and confirm that
**every** number moves together — utilisation, band, rank order, headroom in dollars, headroom in loans,
the three KPIs, the legend counts and the printed note. A denominator that changes the number but not the
note, or the note but not the rank, is the defect this app exists to prevent.

**5.9 — Export.** The composed PDF of the current reading, and the ledger CSV. **Every export carries**:
the denominator in force and its note, the as-of, the limit effective date, the boundary vintage, the
`GENERATED — seed 20260817` label, and the unmatched figure. An export that drops the denominator is a
defect, not a formatting choice — a utilisation quoted without its denominator is not checkable, and a
breach claimed without one is not defensible to an examiner.

**5.10 — On-prem rehearsal.** Run the app with **no external host reachable except the basemap tiles**,
and confirm it is fully functional: the whole public lane is on disk (§5.2), the book ships with the app,
and nothing queries out. This is the deployment this category exists for, and an app that has only ever
been run with the internet up has not been tested in the environment it is sold into.

---

## 6. Verify the app

Beyond the generic build gate ([`building-apps.md`](strata/docs/guide/building-apps.md) §7), this app is
verified against the things it specifically claims.

**Data honesty**
- [ ] The bound layer's `name` is `Counties` and its description says **January 1, 2023 vintage** — asserted
      against the live service, not against a constant (T3).
- [ ] The boundary vintage, the as-of, the limit effective date and the generated-book label are in the
      **notice bar**, not the status line, and survive every filter, every pan and the PDF.
- [ ] Every count keeps its denominator (`3 of 58`), and the ledger renders **all 58** cards with no
      silent cap.
- [ ] Every limit figure is within reach of the words *illustrative appetite limits — not any
      institution's*; no screen shows a limit without them.
- [ ] The **unmatched** KPI shows **both** figures — rows and amount — and the amount share is the larger
      of the two (T9). A build where they are equal has lost the size-skew and is wrong.
- [ ] `no line set` is visibly distinct from `under` on the map, in the legend, in the ledger and in the
      popup — not one grey "other", and never green.
- [ ] No screen shows a hazard layer, a return period, a proximity ring, an address box, a case queue, a
      status workflow, a spread band, or four utilisation figures at once.
- [ ] Sector `92` renders as a **named absence** and `99` is excluded with its count printed (T14).

**Numbers**
- [ ] `concentration_pct = exposure_usd ÷ denominator_usd`, `utilisation_pct = concentration_pct ÷
      limit_pct`, `headroom_usd = limit_pct × denominator_usd − exposure_usd` and
      `headroom_loans = floor(headroom_usd ÷ median_exposure_usd)` — recomputed in the suite from the same
      module the app uses, never asserted as constants.
- [ ] **Concentration and utilisation are both on screen and are never conflated** — a bucket's
      concentration is a share of the denominator, its utilisation is a share of the line, and only the
      second is what the rank is on.
- [ ] A **negative** headroom prints as *"over by N loans"*, not as zero.
- [ ] Changing the denominator changes utilisation, band, rank order, both headroom figures, the three
      KPIs, the legend counts **and** the printed note — all in one frame.
- [ ] The generated book reproduces from the seed: ~8,700 exposures, total within 1 % of $4.634 bn,
      per-county shares within 1 % of the published 2023 amounts, unmatched at 0.4584 % by count and
      1.2091 % by amount.
- [ ] The portfolio strip's two ratios are **derived** from the balance sheet, not hardcoded: C&D 104.9 %
      and total CRE 412.0 % of total risk-based capital.
- [ ] Breaches are **pinned above** the sort, and stay pinned when the list is rescoped by sector or
      product.

**Interaction — the signature loop, both ways**
- [ ] Click the rank-1 card → the map flies to that county, holds the halo, opens the popup, and the
      detail card fills.
- [ ] Click a county on the map → **the ledger scrolls that card into view and highlights it.** Assert on
      the card's scroll position and highlight class, not on the widget being present — this is the half
      that the core does not give away (§2.9 G3), and it is the half that fails silently.
- [ ] A second click on either side **releases**: halo dropped, popup closed, card unhighlighted, nothing
      left selected on the map with nothing selected in the rail.
- [ ] Keyboard: `↑`/`↓` move the ledger highlight, `Enter` adopts and releases, `Home` jumps to rank 1,
      `L`/`B`/`G`/`F` drive the map chrome, `Esc` unwinds one thing at a time — a popup first, then an
      open panel / drawer, then the app's own steps.
- [ ] The legend filters rather than fades, isolates on shift-click, clears on `Esc`, and keeps `n of 58`.
- [ ] The deep link round-trips **both** the denominator (`?den=`) and the compound scope (`?where=`).
- [ ] The ledger resizes from the pointer **and** the arrow keys and is still readable at its 300 px
      floor; the detail card likewise at 280 px; the map's Layers / Basemap drawer from its grip, 260–520 px.
- [ ] At phone width the splitter collapses to a column, the ledger docks `top`, and no card is dropped.

**Presentation**
- [ ] Contrast re-measured after any colour change — every informational text state ≥ 4.5:1 and every band
      fill ≥ 3:1, **in both modes** (§2.8).
- [ ] Every band is legible **without colour**: glyph and word present on the card, in the legend and in
      the popup; confirmed on a greyscale screenshot.
- [ ] The app **opens on a view where its own argument is visible** — rank 1, its utilisation, its band
      and its headroom-in-loans all in the first screen, confirmed by screenshot, not by reasoning.
- [ ] First paint is in the authored mode (`light`) with the authored basemap (`vt-gray`),
      confirmed with the browser emulating a **dark-mode** desk.
- [ ] A light↔dark toggle changes the basemap tiles and the operational layer is **still drawn** after it
      (a non-zero `queryRenderedFeatures` count on `buckets`) — a theme swap calls `setStyle()`, which
      drops every source, and a late re-hydration leaves a bare basemap while every non-visual assertion
      stays green.
- [ ] **No language control anywhere**, no second locale, no RTL: the app ships one language and the
      rendered page shows it.
- [ ] Basemap keyless; nothing blocks first paint on a slow tile.

**Deployment**
- [ ] With every public host blocked except the basemap CDN, the app loads, ranks, filters, switches
      denominator and exports (§5.10). **Zero runtime calls to a public host** — asserted from the browser
      suite's network log, not from reading the code.

---

## 7. Harvest

Eleven core gaps and sixteen data traps were found by reading the shipped code and probing the services
rather than by assuming. They belong in [`strata/docs/troubleshooting.md`](strata/docs/troubleshooting.md)
rather than only here. **Five of the eleven (G3, G4, G5, G6, G7) are cases where a documented pattern does
not match the shipped code** — the most expensive kind, because it produces an app that looks wired and
is not.

**Core gaps (`[core: open]`), each one shaping a decision above**

| # | Gap | Where it bit | The guard used here |
|---|---|---|---|
| **G1** | The `filter` action derives **one** clause and **replaces** the layer's `definitionExpression`. Cross-widget filters do not stack. | the denominator selector and the Scope builder cannot both be in force through the bus | the app composes one `definitionExpression` from its own state; the declarative record states the limitation rather than implying it works |
| **G2** | A `kpi`'s `stat` aggregates the source's filtered view and has no filter of its own. | counting breaches and watches | pre-computed `is_breach` / `is_watch` 0/1 integers with `op:"sum"` |
| **G3** | The `map` is a bus **sink only** — nothing emits `featureSelect` or `extentChange` from a map click, though `map → extentChange → showStatistics` is a **documented canonical pattern**. | would have killed the inbound half of a signature loop the design declares *bidirectional or not at all* | bridged through `StrataMap`'s `onFeatureSelect` prop, supplied via `StrataApp.context` and re-emitted on the bus tagged with the map widget's id. Verified not to echo: `popups.showFeature()` does not call `onFeatureSelect` |
| **G4** | **`export` is a documented action type with no dispatcher** in `defaultDispatchers`. A `buttonClick → export` wire is silent. | the Export button | wired in the app, and the absent wire is named rather than authored |
| **G5** | `<StrataApp>` builds its `DataSourceManager` internally with no way to pass one in, and `registerAppDataSources` auto-wraps a `layerId` binding **with no rows and no `queryFn`**. A `layerId` source is empty and a `sourceId` binding resolves to `undefined`. | would have shipped a complete app in which **every number is zero**, with no error anywhere | the app owns its rows and feeds every consumer from one derivation |
| **G6** | The `filter` action is **layer-scoped**: it never consults the connection's `to`, so the documented one-connection-per-consumer pattern double-writes and emits a duplicate `filterChange`. | halved the connection count | one `filter` connection per **emitter** |
| **G7** | **The trigger `source` tag is inconsistent across shipped emitters.** `button`, `chart`, `filter` and `date-filter` tag the widget id; **`table` tags the literal `"table"`, `carto` tags `"carto"`, `legend` tags `"legend"`**. `wireConnections` matches on `from`, so a `table` wired by its widget id is a **dead wire**, and two tables in one app are indistinguishable. | ruled out the `table` fallback as the ledger | the app-local ledger tags its own id; recorded so the next recipe does not lose a day to it |
| **G8** | Non-solid ESRI fill styles compile to **solid** with a warning; polygon **outlines** are supported. | `no line set` could not be hatched | colour + glyph + a legend row written as a sentence; and the breach state uses the supported outline as its second channel |
| **G9** | `<StrataApp>` spreads `context` **after** a widget's `props`, so a context key silently overrides a per-widget prop of the same name on every widget. | the G3 bridge is delivered through `context` | name context keys for the app, not for the widget, and never reuse a widget prop name |
| **G10** | `<StrataApp>` does not mount a `TimerSource` from a `timer` connection. | freshness | nothing re-queries at runtime here; `refreshIntervalSeconds` on the layer is the mechanism where one is needed |
| **G11** | **A reference-doc gap, not a code gap.** `Button` ships a **`value`** prop that sets the `buttonClick` payload's `value` — which is what `setUrlParam` reads and what makes a set of buttons a radio group. It is absent from the component manifest's `button` row, so a recipe author following the manifest alone would not know the payload can be set. | the four denominator buttons and the deep link | used from the code, and flagged here so the manifest row and the three reference docs can be brought back in line under the update matrix |

**Data traps worth generalising beyond California**

- **A boundary-vintage mismatch is invisible to every check a builder runs.** Sixteen vintages of one
  national geography are live on one server simultaneously; between two of them the row count, the key
  set and the statewide total are identical while **54.7 % of the individual geometries have moved**, one
  by 13.7 %. Pin one vintage, print it, assert the layer's own name and description on every build — and
  choose the coarsest grain the question tolerates, because the same comparison at the coarser grain moved
  0.0489 %.
- **"Bind by layer id, never by name" is only half the rule.** The id is stable *within* a vintage and
  moves *between* them: the same `/6` is *Census Tracts* in one vintage and *Tribal Block Groups* in the
  next, answering HTTP 200 with real polygons and a fully-populated key. Bind by **service + id** and
  assert the name.
- **A 403 can be a User-Agent verdict, and a WAF can answer with a quarter-megabyte of HTML.** One host
  served `curl` and `python-urllib` and refused `Mozilla/5.0`; another returned 403-with-content on every
  path, and 404 on the same path to a different client. Probe a dead-looking host with a second
  User-Agent before recording it dead, and check the *body*, not only the status.
- **An aggregation API can silently ignore the filter you added and echo it back as proof it applied.**
  Adding a county filter to a working statewide query returned the **statewide** total at HTTP 200 with
  both filters listed in the response's own `parameters` block. Reconcile every breakdown against its
  total before using either.
- **The rows that fail to join are systematically bigger.** In published national lending data, 0.46 % of
  records by count carried 1.21 % of the value and averaged **2.66×** the mean of the records that
  mapped. An unmatched share quoted by count understates the money, and dropping the unmatched silently
  understates the largest buckets most. Report unmatched rows by **both** measures, on screen.
- **A published code list and the published data keyed to it need not agree.** A twenty-sector national
  classification met a nineteen-sector dataset that used different keys for three of them, omitted one
  sector entirely and added a non-sector residual. Reconcile the two lists explicitly, render the missing
  member as a **named absence** rather than a zero, and print what was excluded.
- **A national county file can contain a pseudo-county.** A `999` "statewide" row inside a per-county
  dataset makes a by-county sum exceed the truth by an amount small enough to read as rounding.

---

## 8. Sources

**Published brief.** `https://tabaqat.net/solutions/financial-services` — category page, read 2026-08-13.
(No per-solution page yet; the solution slug returns 404.)

**Obligations and evidence cited in §1**, all read 2026-08-17. BIS FSI executive summary of the Basel
large-exposures standard, `https://www.bis.org/fsi/fsisummaries/lex.htm` · BIS FSI Pillar 2 executive
summary, `https://www.bis.org/fsi/fsisummaries/pillar2.htm` · OCC Bulletin 2006-46 (interagency CRE
concentration guidance), `https://www.occ.gov/news-issuances/bulletins/2006/bulletin-2006-46.html` · OCC
Bulletin 2020-90 (*Concentrations of Credit*, Comptroller's Handbook v2.0),
`https://www.occ.treas.gov/news-issuances/bulletins/2020/bulletin-2020-90.html` — cited in place of the
983 KB handbook PDF, which would not parse on fetch. The Boston Fed supervisory-research paper reported to
describe 70–80 % target utilisation with soft/hard thresholds returned HTTP 403 and is **not** cited as
verified; the app hardcodes no band edge to it (§2.5).

**Incumbent products, page-verified 2026-08-17.** Oracle Banking Enterprise Limits and Collateral
Management, `https://docs.oracle.com/en/industries/financial-services/banking-limits-collateral-management-cloud-service/14.8.1.0.0/ecell/facility-utilization.html`
· Moody's *Analyzing concentration risk in credit portfolios*,
`https://www.moodys.com/web/en/us/insights/portfolio-management/analyzing-concentration-risk-in-credit-portfolios.html`
· Moody's/RMS ExposureIQ,
`https://www.moodys.com/web/en/us/who-we-serve/insurance/intelligent-risk-platform/exposureiq.html`
· Qualtik dynamic CRE dashboards (via press release),
`https://www.prnewswire.com/news-releases/dynamic-cre-dashboards-from-qualtik-301333729.html`
· GeoDataVision, `https://geodatavision.com/mapping-products-and-services/` · Caliper Maptitude for
banking, `https://www.caliper.com/maptitude/banking/default.htm` · FFIEC Geocoding/Mapping System,
`https://geomap.ffiec.gov/` · Climate X banking, `https://www.climate-x.com/industries/banking`.

**Services and datasets bound, anchored or rejected — all probed 2026-08-17, literal output in §4.**
Census TIGERweb `tigerWMS_ACS2023/MapServer/82` (bound) and `/8` · `tigerWMS_ACS2022/MapServer/6`, `/78`
and `tigerWMS_ACS2025/MapServer/8`, `/82`, `/6` (the vintage comparison and the decoy) · Census 2022 NAICS
Structure, `https://www.census.gov/naics/2022NAICS/2022_NAICS_Structure.xlsx` · Census County Business
Patterns 2023, `https://www2.census.gov/programs-surveys/cbp/datasets/2023/cbp23co.zip` · CFPB/FFIEC HMDA
Data Browser aggregations API, `https://ffiec.cfpb.gov/v2/data-browser-api/view/aggregations` · **rejected:**
`https://www.ffiec.gov/cra/` (403 on the whole host, T15) and `https://api.census.gov` (key-gated, T16).

**Published figures behind the generated book.** FFIEC HMDA 2023 California originations — statewide and
all 58 counties, literal responses in §4.5. Census CBP 2023 California establishments by NAICS sector and
county, literal output in §4.6. California bank CRE-to-capital ratios as of 2025-12-31 (411.1 % and 469 %
of total risk-based capital), search-surfaced from SEC EDGAR filings and used only to set the illustrative
institution's **ratio**, never as a figure on screen.

**Shared data record (build-time reference, not required to build this app).**
`.private/data_sources/data_sources_ca.md` · `.private/data_sources/data_sources_national.md`.

**Platform docs.** `recipes/README.md` (recipe anatomy) · `recipes/COMPONENT-MANIFEST.md` (component and
connection config, incl. §10 the freestyle charter and §10.3 the new-widget block) ·
`strata/docs/guide/app-design.md` (silhouettes, house defaults, the ship checklist) ·
`strata/docs/guide/building-apps.md` §1 and §7 (the deliverable and the build gate) ·
`strata/docs/how-to/find-and-verify-data.md` §2 (the seven-step probe) ·
`strata/docs/troubleshooting.md` (the trap catalogue this recipe adds to in §7).
