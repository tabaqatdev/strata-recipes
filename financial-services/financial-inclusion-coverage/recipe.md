# Recipe — Financial Inclusion & Coverage (Financial Services)

> **State: RESEARCHED — buildable.** §1 is page-verified, §3/§4 are curl-verified against live services,
> and every number printed below is reproducible from §4. Market: **US-California**.

**Template:** `scoreboard` — the silhouette is **"the definition is the argument"**: a full-bleed map under
a bold stat strip carrying **two readings of the same gap side by side**. The skeleton is written out in
full in §2.2; a builder never needs to look the template id up anywhere.

**Published brief** — verbatim from [tabaqat.net/solutions/financial-services](https://tabaqat.net/solutions/financial-services),
read 2026-08-13:

> **Financial Inclusion & Coverage** — الشمول المالي والتغطية · Status: **Soon**
> EN: "Underserved areas, coverage gaps and inclusion reporting"
> AR: "المناطق المحرومة وفجوات التغطية وتقارير الشمول."
> Standard: **CRA 12 CFR 25 · FFIEC geocoding**

*(The published solution name is bilingual. **The product is not** — see the English-only rule below.)*

**Build on:** FFIEC census / geocoding files + the branch network + local inclusion data.
**Buyer of record:** the compliance / CRA and community-development officer who signs the CRA public file
and the 90-day branch-closing notice.

---

## The boundaries — stated here in full, because they decide the design

*These are the category's guardrails, restated in this recipe's own words so it stands alone.*

| Boundary | What it forbids here |
|---|---|
| **Analytics layer, never a system of record** | the app computes and evidences a coverage record; it never asserts that the institution passes anything, and it coexists with the bank's stack and any Esri they run |
| **DISTANCE, not true drive-time** | proximity is straight-line distance. A drive-time ring needs a **self-hosted routing engine named in this recipe** — there is none, so every ring is a **LABELLED straight-line buffer**, on screen and in every export |
| **Near-real-time by REFRESH, not streaming** | the estate is a stated configuration as of a date. `refreshIntervalSeconds` / `timer → refresh` is the honest mechanism; nothing here is a live feed |
| **No per-feature write path** | read-only until the auth/editing release. Nothing is proposed, approved or filed from this app |
| **Team-level views, not per-user row entitlements** | fine-grained per-officer or per-branch entitlement waits on the auth release, so the design assumes a shared, team-level reading |
| **On-prem behind the perimeter** | **no keyed provider and no external call the app cannot make from inside a bank's network.** Every source below is ingested at **build time**; the shipped app calls no public host at runtime **except the OpenStreetMap basemap tiles it opens on** (2026-10-14 decision); *No basemap (on-prem)* turns those off |
| **Templates ship synthetic data** | the proprietary lane is synthetic, **seeded** (the seed is recorded in §5), derived from published *figures* rather than from published *geometry*, and labelled on screen. **Public data is never synthesized** — a lane with no source renders **empty with its citation** |
| **Aggregates only** | no individual is ever the unit of anything on screen or in an export; every count keeps its denominator |

> **ENGLISH ONLY.** The app ships **one language**. No `lang-switch` widget, no Arabic locale, no RTL
> mirroring, no bilingual field aliases and no bilingual popup or legend labels. Text direction is **LTR**
> throughout, and every label, alias, KPI caption, chip, export header and PDF string is English. This is a
> product decision, not an oversight — it is carried as an explicit row in the §2.6 capability sweep.

---

## 1. Study — RESEARCHED (business + regulatory + competitive, page-verified 2026-08-18)

### The one question

> **How many people fall outside the coverage standard — and how much of that number is the
> standard's own definition?**

**The decision it drives.** Whether the institution's assessment area and its record of opening and
closing offices stand up to a supervisor — and, in the concrete case, whether a specific branch can be
closed on the reasons the institution intends to give.

**The buyer of record** is the officer who signs the CRA public file and the 90-day branch-closing
notice: compliance/CRA and community development. Not network operations, who own uptime and cash;
not risk, who own exposure. The register of the app follows from that — it is an evidence surface for
an argument that will be read by an examiner and possibly by a community group, not an operations
console and not a growth tool.

### The obligations that actually decide it

Four instruments govern, and each was read for this study rather than recalled.

**a) The assessment area is a line the bank draws, and the rule says so.** Under the regulation the
agencies are applying today (12 CFR 25.41, as printed in the 2023 CFR annual edition — the 1995/2021
text), the delineation "must consist only of whole geographies," "may not reflect illegal
discrimination," "may not arbitrarily exclude low- or moderate-income geographies, taking into account
the bank's or savings association's size and financial condition," and may not extend substantially
beyond an MSA or state boundary. It must include the geographies holding "its main office, its
branches, and its deposit-taking ATMs" plus surrounding geographies carrying a substantial portion of
its loans. Two paragraphs matter more than the rest. §25.41(d) lets a bank "adjust the boundaries of
its assessment area(s) to include only the portion of a political subdivision that it reasonably can be
expected to serve." §25.41(a) says the agency "does not evaluate the bank's ... delineation of its
assessment area(s) as a separate performance criterion, but ... reviews the delineation for compliance
with the requirements of this section." So the boundary is authored by the bank, adjustable by the bank,
and reviewed — not scored — by the examiner. That is the app's subject stated in the regulator's own
words. (Source read: govinfo CFR-2023-title12-vol1 §25.41 and §25.24, full section text.)

**b) The service test counts branches, never people.** 12 CFR 25.24(d) evaluates "the current
distribution of the bank's ... branches among low-, moderate-, middle-, and upper-income geographies";
"in the context of its current distribution ... the bank's ... record of opening and closing branches,
particularly branches located in low- or moderate-income geographies"; "the availability and
effectiveness of alternative systems for delivering retail banking services (e.g., ATMs ... banking by
telephone or computer, loan production offices ...)"; and "the range of services provided" by income
class of geography. **There is no distance in it, no travel time, and no population.** The unit is a
branch, and the denominator is a set of tracts sorted by income. Every number the regulation asks for
can be produced without ever asking how far a person has to go — which is precisely why the honest
answer to "who is out of reach?" has no official form and has to be constructed, and labelled.

**c) A closure has to be argued in writing, with statistics.** Section 42 of the FDI Act (12 U.S.C.
1831r-1) requires a 90-day advance notice to the primary regulator. The OCC's *Comptroller's Licensing
Manual — Branch Closings* (February 2023) lists what that notice must carry: "A detailed statement of
the reasons for closing the branch" and "Statistical or other information that supports the reasons for
closing the branch consistent with the bank's written policies on branch closings." It states that in
CRA evaluation the agency "reviews a bank's record of opening and closing offices," "evaluates the
effect of those openings and closings on the communities affected," and "considers comments received on
branch closings." For an interstate bank closing a branch in a low- or moderate-income area, the
customer notice must carry the agency's mailing address and an invitation to comment; on a non-frivolous
request the agency "shall convene a meeting ... to explore the feasibility of obtaining adequate
alternative facilities and services" (Interagency/Joint Policy Statement on Branch Closing Notices and
Policies, 64 FR 34844, June 29 1999, as summarised in the Federal Reserve Regulatory Service entry and
the OCC manual). Note also that a **branch downgrade to an ATM is itself a notifiable closing** in the
OCC's table — so ATMs and branches cannot be treated as one undifferentiated "service point" in the
record. This is the single most concrete demand in the whole study: a document, due 90 days out, that
must contain a statistic about the effect on a community, with no prescribed method for producing it.

**d) The rulebook itself is unsettled, and that is a finding, not a caveat.** The October 2023 CRA
final rule was preliminarily enjoined on 29 March 2024 (*Texas Bankers Association v. OCC*) and has
never been applied; the agencies proposed on 16 July 2025 to rescind it and reinstate the 1995/2021
regulations (OCC Bulletin 2025-18; Federal Reserve press release 2025-07-16). That rescission was
**not finalised**. Instead, on **31 July 2026 the OCC and the FDIC jointly issued a new NPRM** (OCC
Bulletin 2026-35; FDIC FIL) that keeps facility-based assessment areas and expressly "would not require
banks to define separate retail lending assessment areas," raises the small-bank threshold from $412m
to $1bn and the intermediate threshold to $10bn, evaluates retail lending on major product lines only,
and **removes deposit products from the service test, retaining credit services and delivery systems**.
Comments close **13 October 2026**. **The Federal Reserve did not join**, so state member banks stay on
the 1995 rules — a genuinely fractured framework across charters. (Read: OCC Bulletin 2026-35;
Sullivan & Cromwell memo, August 2026; Covington & Burling, "The 2026 OCC/FDIC Community Reinvestment
Act Proposal — Eight Things to Know," August 2026.)

Meanwhile the codified text is not the text in force: 12 CFR part 25 as published carries the enjoined
2023 structure — Subpart B "Geographic Considerations" §§25.16–25.20, a Retail Services and Products
Test at §25.23, a Community Development Financing Test at §25.24 — while examiners apply the 1995 text
that a reader will not find at that citation. A compliance tool that hard-codes a citation is wrong on
arrival.

**What survives every version.** Branch distribution across low-, moderate-, middle- and upper-income
census tracts is a criterion in the 1995 rule (§25.24(d)(1)), in the enjoined 2023 rule (§25.23's
branch-distribution criterion, benchmarked against the share of tracts, households and all
depository-institution branches by income class), and in the 2026 proposal (delivery systems retained).
**The object this app is built on is the one object three successive rulebooks agree about.** That is
the durability argument, and it is now evidenced rather than assumed.

**e) "Underserved" is a federal term of art that does not mean what the app means.** The agencies
publish an annual *List of Distressed or Underserved Nonmetropolitan Middle-Income Geographies* — the
2026 list was released 30 June 2026. **Underserved** there means remoteness: nonmetropolitan
middle-income tracts carrying USDA Economic Research Service urban influence codes, on criteria of
population size, density and dispersion — small, thin and distant from a population centre. **Distressed**
means an unemployment rate at least 1.5× the national average, a poverty rate of 20% or more, or
population loss of 10%+ between decennial censuses (or 5%+ net migration loss). Activities qualify for
12 months, with a one-year lag for tracts that fall off the list. Two consequences bite hard here:
the designation applies only to **nonmetropolitan middle-income** tracts, so in metropolitan California
— where the overwhelming majority of the population and of any bank's estate sits — **the regulator's
own word "underserved" is definitionally unavailable**; and where it is available it is a function of
remoteness codes, not of distance to a bank. The app therefore may not print "underserved" as if it were
a designation. It must print the definition it used, every time.

**f) The income classes are fixed and must be taken, not invented.** Low = under 50% of area median
income, moderate = 50–<80%, middle = 80–<120%, upper = ≥120% (12 CFR 228.12 definitions, read at
Cornell LII). The FFIEC census flat file carries the tract income level already computed on those
thresholds and is the substrate the exams are run against; it is republished annually, and from 2026 the
FFIEC adopts the January TIGER vintage, with the flat file released in summer and the online systems
following. Vintage discipline is therefore a first-class §3/§4 obligation, not a footnote: an income
classification and a boundary set from different years silently reclassify tracts.

### What the market already sells — page-verified, August 2026

**The CRA compliance tool set (the real incumbents).** These exist, they are bought, and they do
something adjacent but different.

- **GeoDataVision** (geodatavision.com) sells assessment-area maps, loan-distribution maps, market-data
  maps, key performance benchmark reports, geocoding and data scrubs — "leading edge mapping
  techniques" delivered largely as consulting. Decisively, it sells a **Branch Closing Analysis Report**
  built precisely for the obligation in (c): it maps the service area, measures "Drive time or Distance
  to branch from surrounding area" against a stated convention — "5 minutes driving time or 3 miles
  distance" — asks "Are there any low- or moderate-income census tracts within the branch service area?",
  weighs deposit volume as magnitude of impact, and cites Reg BB §345.41 assessment-area implications.
  The report is "professionally drafted" after management review. **This is the closest incumbent to this
  app's deliverable, and it is a per-branch, one-standard, human-drafted document.**
- **Kadince** (kadince.com) sells CRA management software: a mapping and geocoding product to "create,
  maintain, and validate CRA assessment area maps," automatic geocoding of loans, investments and service
  hours into the right assessment area, and dashboards showing "which assessment areas lack investments,
  loans, or services." The gap it reports is a **gap in the bank's activity**, not in the public's access.
- **RiskExec** (Asurity, riskexec.com) sells HMDA/CRA/fair-lending analytics: multi-layer geocoding,
  custom assessment areas and REMAs "down to the specific tract level," interactive maps of lending
  activity, peer/market-share analysis on public CRA data, inside-vs-outside-assessment-area percentages.
  Its "service gaps" language is explicitly about lending activity; the site carries **no** distance,
  population-reach or physical-access computation.
- **Ncontracts** sells geocoding and CRA/fair-lending reporting that "helps validate assessment areas,
  match lending with peers, and show where loans are located" — again lending geography.
- **Maptitude** (Caliper) is the generic GIS in this market and the one incumbent that *can* do
  isochrones: it bundles FFIEC census tract demographics "to support the consumer compliance examination
  process," ships bank/credit-union/ATM locations in its US data package, and markets "drive-time ring
  analysis" that "delineates realistic service areas around branches, which helps reveal whether certain
  communities are adequately served." It is desktop software operated by an analyst; the output is a map
  a person made, on a standard that person chose, with nothing on the page recording the choice. Its own
  case study is of GeoDataVision using Maptitude to produce compliance maps — i.e. the tool and the
  consultancy above are one supply chain.

**Branch-network economics (a different question entirely).** **Bancography Plan** added a closure
analysis: "Project the potential impact — in terms of account and balance runoff — of possible branch
closures. The analysis forecasts the likelihood of retaining versus losing accounts as a function of each
account's distance to the institution's nearest surviving branch, and of the population density in that
branch's trade area," reporting distance-to-closing-branch bands, distance-to-closest-surviving-branch
bands, which branches absorb displaced customers, and forecast runoff. Note what the denominator is:
**the institution's own accounts.** It answers "what will this cost us," not "who is left without."
**Kalibrate** sells centralised location decisions, whitespace analysis and sales forecasting, and
explicitly serves "banks, credit unions, and other financial operators" — with no regulatory or CRA
surface on the site. **Buxton** is now a consumer-intelligence and marketing-analytics group (its site
redirects into the Audiense product it acquired in March 2025); its material is retail/brand, not
compliance. **Placer.ai** sells mobile-panel foot traffic and trade-area analytics across sectors
including finance, with no CRA or regulatory-coverage product. All three answer *where should we be for
growth*, which is the opposite polarity from *what do we owe where we already are*.

**Public research, and the closest thing that already exists to this app's headline number.** The
**Banking Deserts Dashboard** (Fed Communities, built with the Federal Reserve Banks of Philadelphia and
Cleveland; last updated 3 November 2025; tract-level, all 50 states, 2019–2025) defines "a banking desert
[as] a census tract without a bank branch located within it or within a certain radius from its
population center" — **2 miles urban, 5 suburban, 10 rural** — measured from Missouri Census Data Center
Geocorr 2022 population-weighted tract centroids, with a "potential banking desert" being a tract that
becomes one if a single branch closes. Its branch layer is the **S&P Global Market Intelligence SNL US
Bank Branch data set**, which is licensed. The associated Philadelphia Fed work reports the national
scale — branches down ~5.6% 2019–2023, roughly 12.3m people in banking deserts and ~11.2m more in
potential deserts. This is the intellectual precedent for the app's number and the source of a defensible
alternative standard; it is also **national, fixed-standard, third-party-data, and about no institution
in particular**. A bank cannot point at it and say *this is our record*, and cannot reproduce it inside
its perimeter on licensed data.

**The physical-risk platforms are not benchmarks for this app, and the study says so.** Climate X
(Spectra/Adapt/Carta, asset-level physical risk for banks and asset managers), XDI ("quantifies the cost
of extreme weather and climate change impacts to physical assets"), Jupiter Intelligence (RiskSignal and
scenario products for banks and insurers), Moody's/RMS (catastrophe modelling, with CAPE Analytics
acquired in 2025 for imagery-derived property intelligence), HazardHub (now a Guidewire product: peril
scores by fire/weather/water/earth/manmade) and ZestyAI (Z-FIRE and peril models for P&C carriers, "200+
regulatory approvals") were each read for this study. **None carries any financial-inclusion, branch-
coverage or CRA surface at all.** They are named in the same commercial breath as this app only because
they sell to banks; they compete for the same budget, not for the same question. The only inclusion-shaped
sentence anywhere in that group is ZestyAI's "we help expand coverage access to more families and
businesses," which is about insurance availability, not banking access. Recording them as verified
non-benchmarks is worth more than pretending they inform the design.

**Also checked and mostly absent.** Esri sells branch/ATM network optimisation and Network Analyst
location-allocation to banks, and third parties have long paired ArcGIS with SNL branch data for branch
analytics; it is a toolbox, not a coverage product, and shares Maptitude's property that the standard
lives in the analyst's head. The FDIC's *National Survey of Unbanked and Underbanked Households* remains
at the 2023 wave (4.2% unbanked, 14.2% underbanked; a 2025 wave is in progress and unpublished as of this
read) — a national survey with no institution-level or tract-level branch geography, useful as context
and useless as evidence for one bank's record.

### The gap, and the number that would be new

Line the incumbents up against the obligation and a hole opens in the middle:

| What is produced today | By whom | Denominator | Standard used |
|---|---|---|---|
| Branches and % of branches by tract income class | every CRA tool; the exam itself | tracts | none — no distance exists in the rule |
| Lending/CD activity inside vs outside the assessment area | Kadince · RiskExec · Ncontracts | the bank's own activity | none |
| Accounts and balances at risk if a branch closes | Bancography | the bank's own customers | distance bands to nearest surviving branch |
| One branch's closing narrative, drafted | GeoDataVision | that branch's service area | one convention — 3 miles / 5 minutes |
| People in banking deserts, nationally | Fed Communities / Philadelphia Fed | everybody | one fixed standard — 2/5/10 miles |

Nobody produces **the population reached and not reached by *this* institution's own estate, under more
than one standard at once, with the movement attributed to the definition rather than to the network.**

**So the number that would be new is a pair with a third figure explaining it:**

> *"184,000 people in the assessment area are beyond the standard — 184,000 at the 2-mile urban
> research standard, 61,000 at the 3-mile branch-closing convention. **The definition, not the branch
> network, accounts for two-thirds of that difference.** 38 of 206 tracts change status when only the
> standard moves."* (Figures illustrative; nothing is verified until §4.)

Three things make that sentence new rather than merely a re-skin: the **estate is the institution's own**
(not a national panel), the **standards are both real and both cited** (a Federal Reserve research
convention and a compliance-vendor convention, named on screen), and the **third figure — the count of
tracts whose status is definition-sensitive — is the only one that can be handed to an examiner or a
community meeting as an honest statement of what the record does and does not depend on.** It is also the
figure that protects the bank: a coverage claim that survives both standards is a much stronger sentence
in a 90-day notice than a coverage claim that survives the one standard the author picked.

Two supporting outputs follow from the study and cost nothing extra: printing that **no regulatory
distance standard exists** wherever a ring is drawn, and printing that the federal designation
*underserved* **cannot apply** to a metropolitan tract, so the word on screen is the app's, not the
agency's.

### The trap that decides this app

*Underserved* is a line somebody drew, three times over, and the three lines disagree by construction:

1. **The bank's line** — the assessment area, which the regulation lets the bank adjust to "only the
   portion of a political subdivision that it reasonably can be expected to serve," reviewed but not
   scored.
2. **The regulator's line** — tract income class on fixed MFI thresholds, plus a remoteness-based
   *underserved* designation confined to nonmetropolitan middle-income tracts.
3. **The analyst's line** — the distance standard, which has **no regulatory source whatsoever**, and in
   the live market is 2/5/10 miles (Fed research), or 3 miles, or 5 driving minutes (vendor convention),
   depending entirely on who is writing.

Move any one of the three and the population outside changes without a single branch opening or closing.
The failure mode of every incumbent artefact is that it publishes one number produced by one set of three
choices and shows none of them. **The app's whole argument is that the choices are visible, named on every
number, and switchable — and that the delta between them is itself a reportable figure.** If that argument
is ever hidden behind a settings dialog, the app has become a worse version of a consulting report.

### Honest scope

**What it is.** An analytics layer over the institution's own network and public demography, deployed
on-premises behind the customer's perimeter and SSO, with no keyed provider and no external call that a
bank's network would refuse. It computes and evidences a coverage record; it is **not** a system of
record, **not** a compliance determination, and it never asserts that the institution passes anything.
Team-level reporting only — fine-grained per-officer or per-branch entitlements need the auth release,
so nothing in the design may assume a per-user row-level view.

**Proximity.** Straight-line distance is the default and, after this study, it is not a concession: the
most authoritative published standard in the field — the Federal Reserve's banking-desert definition — is
itself a straight-line radius from a population-weighted tract centroid. Every ring is nonetheless
labelled a straight-line buffer, on screen and in every export. A drive-time reading may be offered only
where a **self-hosted routing engine inside the perimeter** is named in the recipe; a public keyless
router is disqualified as a security finding, not a rate-limit inconvenience, because it would send the
bank's branch estate and service geography to a third party. Note honestly that the desktop-GIS incumbent
*can* do isochrones, so drive-time is not a differentiator to chase — the differentiator is that the app
says which standard produced each number.

**Data.** Aggregates only, never a record-level view of any customer; no individual is ever the unit of
anything on screen or in an export. Counts always carry their denominator. Public data supplies the
boundary set, small-area population and income classification; the branch and ATM estate is public in the
US; **lending/account aggregates by tract and the declared assessment-area polygon are proprietary and
are synthetic, seeded and labelled** in the template, derived from published figures and never from
published geometry. A lane with no source renders empty with its citation rather than being filled in.

**Market — and the honest mismatch.** This recipe is written for **US-California**, and every rule,
threshold and standard above is the US one. That is a data decision, not a commercial one: **California
is where the substrate can be verified end to end — public branch geography, an official income
classification keyed to a published boundary vintage, and a named, citable distance convention. It is not
where the buyer is.** The nearest live US conversations sit on the mid-Atlantic seaboard, and the primary
commercial pipeline is a Gulf market in which none of this machinery exists — no CRA, no assessment-area
construct, no FFIEC income classification, no published branch register, and a supervisory regime whose
inclusion mandate would have to be read on its own terms rather than mapped onto this one. A California
build demonstrates the argument and proves the method; it does not demonstrate the buyer's market, and
this recipe should not be presented as if it does. **The port is a separate study, not a translation.**

**Out-of-scope finding, recorded not designed.** That Gulf audience would need an Arabic/RTL surface and
a different governing mandate. **This app has no Arabic and no RTL surface and no language switcher**;
it is English-only, and the published bilingual solution name is not carried into the product. Whether a
second, bilingual inclusion app is worth building is a portfolio decision to be taken elsewhere — it is
not resolved here and must not be pre-empted by building half of it.

**What this study binds on the sections that follow.** (i) The definition in force must be visible at all
times, and every number must name the definition that produced it. (ii) Nothing may print the word
*underserved* as a designation without saying whose definition it is. (iii) No regulatory citation may be
hard-coded, because the codified text and the applied text currently differ and a live NPRM closes
13 October 2026. (iv) Branch and ATM must remain distinguishable, because a downgrade from one to the
other is itself a notifiable event. (v) Income class and boundary set must share a vintage, and the
vintage must be on screen. (vi) The template is the **scoreboard** shape — a full-bleed map under a bold
stat strip carrying two readings side by side — and §2 is drawn on it. It replaced a provisional
"open-design / sidebar-explorer" silhouette considered early in this study, and the app is **English only**,
so no bilingual surface is designed anywhere below. Both decisions are settled; §2 already reflects them.

### 1.1 Sibling collisions — settled, and stated here in full

*These constraints are stated in full below because the finished recipe cannot point at another recipe to
explain itself. Each names a device that belongs to a different application in the portfolio and is
therefore unavailable here, regardless of how well it would fit.*

**Against the branch-and-ATM operations dashboard.** That application owns the **outage-keyed impact
ring**: a live estate where a device goes down, an impact ring is thrown around it, and the
population-out-of-reach figure exists to size a dispatch decision against an SLA clock, refreshed
through the day. It also owns the **operations KPI command board** — a full-width strip of availability
and uptime numerals over a boxed map — and the **SLA countdown chip**. None of those may appear here.
This app is not operational and has no clock: its estate is a stated configuration as of a date, not a
live status feed; its ring is not keyed to an incident but to a *published standard*; and its output is
an argument filed on a 90-day horizon, not an action taken in the next hour. The practical test: if any
number on screen would change because a machine came back online, this app has drifted into the other
one. Conversely, the impact arithmetic itself — points, a radius, a population sum — is common
engineering and is not what is being reserved; the *device*, the incident-driven framing and the
operational chrome, is.

**Against the healthcare access application.** That application ships the **"Who's Outside" device** — a
population beyond a service standard, rendered as the protagonist of the page, on a standard treated as
given because in that domain it genuinely is. Repeating that device verbatim here would produce a clinical
app with bank symbols. The distinguishing move here is exactly the thing that domain does not have: **the
standard is contested, has no regulatory source, and is switchable on screen**, and the *movement between
standards* — not the population outside any one of them — is the headline. A single-standard "who's
outside" reading, presented alone and unattributed, is forbidden here even though it is the obvious
first thing to build.

**Against the catchment and market-share analyzer.** That application already owns the argument *how much
of this is our own choice of denominator?*, and owns it as **navigation** — the denominator selector is
the app's primary movement, with ratio benches and spread bands as its instruments. Here the same
intellectual move is present but must **not** become the navigation: the definition controls are a
compact set of chips in the stat strip with a printed note of what is in force, and the map plus the
population figures remain the protagonist. Two apps may share an idea; they may not share a silhouette.
The other separation is stake — that app is arguing about a commercial denominator to win share; this
one is arguing about a regulatory denominator in front of a supervisor.

**Against the single-address property peril report.** That application answers for **one address**,
reports **only what is published**, and its integrity guarantee is that it never offers the reader an
alternative reading of the mapping. It owns the address-search-to-verdict shape. This app must therefore
carry **no address search and no single-location verdict**: its unit is an aggregate population over an
area, and its distinguishing move — offering more than one defensible definition — is the exact thing
that application is forbidden to do. The two are mirror images and must stay that way.

**Against the climate-risk regulatory reporting application.** That application owns the **completeness
rack** — a fixed, externally dictated spine of framework line items with a sticky counter of how many are
evidenced — and it may *cite* an inclusion figure but never rebuilds the coverage analysis. This app
therefore builds **no framework spine, no requirement counter and no line-item checklist**: its structure
comes from geography and a contested definition, not from a published table of contents. And this app is
not folded into that one: different buyer, different mandate, different failure mode — *requirement
unevidenced* there, *definition undisclosed* here.

**Against the concentration and exposure analyzer.** That application owns **rank order as the product**
— numbered cards, utilisation bars, breaches pinned to the top. A ranked list of the worst-covered tracts
is a tempting and wrong shape here, because ranking implies a single scalar and this app's entire point
is that the scalar depends on a choice. Any table here is a **filtered list with its denominator stated**
("38 of 206"), not a league table.

**And one boundary in the other direction.** Because the definition-in-force card, the two-readings
stat strip and the definition-sensitivity count are this application's devices, no sibling may adopt them:
a portfolio in which two apps both offer switchable standards has lost this one's reason to exist.

---

## 2. UI design spec

**Template:** `scoreboard`.

### 2.1 Silhouette & the signature loop

**The silhouette.** A **full-bleed map under a bold stat strip** — huge numerals with sparklines across the
top, the map filling everything below, a filtered list docked at the foot. Dashboard family. Recognisable
before a single colour is seen, and deliberately unlike the three other dashboard shapes it will sit beside
in a demo gallery (a full-width operations KPI command board; a brushable chart rail beside a hero map; a
table-protagonist queue over a demoted map).

**The signature loop — *move the line, watch the number move*.** Every number on the strip is captioned
with the definition that produced it, and the strip carries **two readings of the same gap side by side**:

1. **Pan or zoom the map** → `extentChange → showStatistics` → both readings and the sensitivity count
   recompute for what is on screen. Nothing else moves.
2. **Click a coverage class** — in the legend or in the comparison bar — → `categorySelect → filter` → the
   map isolates that class, the foot list re-scopes and keeps its denominator (`375 of 9,129`).
3. **Move a definition chip** (assessment area · income class · urban/rural basis) → `filterChange →
   filter` on the map and `setUrlParam` so the reading round-trips in a link.
4. **Click a row** in the foot list → the map flies to *that tract*, flashes it and opens its popup, which
   prints the measured distance and **both** standards side by side. Click it again to release.

The loop's product is the thing no incumbent publishes: **the movement between two defensible standards,
attributed to the definition rather than to the branch network.**

**What the loop must never become.** If the standard selector grows into the app's primary navigation, this
becomes a different product (the denominator-as-navigation argument belongs elsewhere). The chips stay a
compact set inside the strip; the **map and the two population figures remain the protagonist**.

### 2.2 The layout skeleton — written out in full

*The `scoreboard` shape, inlined so this recipe stands alone. Full-bleed map; a bold stat strip of huge
numerals plus sparklines; every pan/zoom recomputes (`extentChange → showStatistics`); definition chips sit
in the strip and filter everything; the strip carries two readings side by side and the amount the choice
moves the number.*

```
┌ HEADER (app-shell) ─────────────────────────────────────────────────────────────────────┐
│ Financial Inclusion & Coverage — California          [ Light ▾ ]   [ Export ▾ ]          │
├ NOTICE BAR — persistent, never the status line ─────────────────────────────────────────┤
│ ⚠ No regulatory distance standard exists. Rings are STRAIGHT-LINE buffers, not drive     │
│   time. Estate: FDIC, 14 Aug 2026. Income & boundaries: FFIEC 2026 / TIGER 2022.         │
├ STAT STRIP — the scoreboard ────────────────────────────────────────────────────────────┤
│  BEYOND THE STANDARD        BEYOND THE STANDARD       STATUS DEPENDS ONLY   ┌──────────┐ │
│   1,149,470                  2,054,547                 ON THE DEFINITION    │ ▄▄       │ │
│   ▁▂▃▄▅▆█  2019→2025         ▁▁▂▂▃▃▄  2019→2025        1,775,227            │ ▄▄▄▄▄▄▄▄ │ │
│   2 / 5 / 10 mi — Federal    3 mi — branch-closing      472 of 9,129 tracts  │ ▄▄▄      │ │
│   Reserve research standard  vendor convention          4.49% of the state   │ pop. by  │ │
│                                                                             │ class    │ │
│  chips:  [ assessment area: ALL × ]  [ income class: ALL × ]  [ Clear all ]  └──────────┘ │
├ MAP — full bleed ───────────────────────────────────────────────────────────────────────┤
│  ┌ DEFINITION IN FORCE ──────────┐                                                       │
│  │ Standard A 2/5/10 mi (urban/  │        tracts: painted ONLY where beyond a standard   │
│  │   mixed/rural), Fed research  │        ● branches (full-service, physical)            │
│  │ Standard B 3 mi, uniform      │        ○ ATMs — NO PUBLIC SOURCE, lane empty          │
│  │ Income: FFIEC 2026 (50/80/120)│        ▨ assessment area — SYNTHETIC, declared        │
│  │ Boundaries: TIGER 2022        │                                                       │
│  │ Points: full-service physical │                       ┌ LEGEND (click to isolate) ──┐ │
│  │ Distance: STRAIGHT LINE       │                       │ ▨ beyond both        220    │ │
│  └───────────────────────────────┘                       │ ▧ beyond 3 mi only   375    │ │
│                                                          │ ▧ beyond 2/5/10 only  97    │ │
│                                          [zoom/scale] ▸  │ □ within both      8,437    │ │
│                                                          └─────────────────────────────┘ │
├ FOOT — filtered list, dockable + resizable ─────────────────────────────────────────────┤
│ Tracts whose status depends on the standard — 472 of 9,129     [CSV]                    │
│ GEOID | county | pop | income class | U/M/R | miles to nearest branch | A? | B?          │
└─────────────────────────────────────────────────────────────────────────────────────────┘
```

**Phone (`responsive.small`).** The strip collapses from a row to a column — the two readings stack, the
comparison bar drops below them, the chips wrap. The map keeps 60% of the remaining height; the foot list
becomes a bottom `panel` that opens on demand rather than sitting open. The definition-in-force card moves
from a floating card over the map into the top of the foot panel, so it is never covering the map on a
small screen.

**It is not a league table.** The foot list is a **filtered list with its denominator stated**, never a
ranked slate: no rank numerals, no utilisation bars, nothing pinned to the top. Ranking would imply a
single scalar, and this app's entire point is that the scalar depends on a choice.

### 2.3 The `AppLayout` sketch

*Registry widgets and manifest config keys only. Ids are the connection endpoints in §2.5.*

```jsonc
{
  "version": "1",
  "theme": { /* §2.4 */ },
  "connections": [ /* §2.5 */ ],
  "pages": [{
    "id": "coverage",
    "title": "Financial Inclusion & Coverage — California",
    "type": "fixed",

    "header": { "kind": "row", "gap": 12, "style": { "alignItems": "center" }, "children": [
      { "kind": "widget", "widget": { "id": "hdr-title", "type": "text",
          "props": { "content": "Financial Inclusion & Coverage — California", "as": "h2" } } },
      { "kind": "widget", "widget": { "id": "theme-sw", "type": "theme-switch",
          "props": { "initial": "light" } } },
      { "kind": "widget", "widget": { "id": "act-export", "type": "data-actions",
          "props": { "hideWhenEmpty": false } } }
    ]},

    "root": { "kind": "column", "mode": "flow", "gap": 0, "children": [

      { "kind": "widget", "widget": { "id": "notice", "type": "text", "props": { "as": "p",
          "content": "No regulatory distance standard exists for branch coverage. Every ring on this map is a STRAIGHT-LINE buffer, not a drive time. Estate: FDIC BankFind, index 14 Aug 2026 · income class and tract boundaries: FFIEC 2026 census file on 2020 Census tract geography (TIGER 2022) · population: 2020 Census. The assessment area and the lending aggregates are SYNTHETIC and labelled." } } },

      { "kind": "row", "gap": 16, "id": "stat-strip",
        "responsive": { "small": { "kind": "column" } },
        "children": [
          { "kind": "widget", "widget": { "id": "kpi-fed", "type": "kpi",
              "props": { "label": "Beyond the standard — 2/5/10 mi, Federal Reserve research convention",
                         "unit": "people",
                         "stat": { "field": "POP2020", "op": "sum" },
                         "sparkline": [882667, 915205, 954861, 990793, 1085830, 1111867, 1136107],
                         "deltaLabel": "2019 → 2025, network moving, population held at 2020" },
              "dataSource": { "layerId": "tracts", "where": "BEYOND_A = 1" } } },

          { "kind": "widget", "widget": { "id": "kpi-conv", "type": "kpi",
              "props": { "label": "Beyond the standard — 3 mi, branch-closing vendor convention",
                         "unit": "people",
                         "stat": { "field": "POP2020", "op": "sum" },
                         "sparkline": [1894581, 1907936, 1925085, 1955662, 1983500, 2008199, 2037106],
                         "deltaLabel": "2019 → 2025, network moving, population held at 2020" },
              "dataSource": { "layerId": "tracts", "where": "BEYOND_B = 1" } } },

          { "kind": "widget", "widget": { "id": "kpi-sensitive", "type": "kpi",
              "props": { "label": "Status depends ONLY on which standard is used",
                         "unit": "people", "status": "warn",
                         "stat": { "field": "POP2020", "op": "sum" } },
              "dataSource": { "layerId": "tracts",
                              "where": "COVER_CLASS IN ('beyond 3 mi only','beyond 2/5/10 only')" } } },

          { "kind": "widget", "widget": { "id": "cov-chart", "type": "chart",
              "props": { "charts": [ { "id": "by-class", "title": "Population by coverage class",
                  "kind": "bar",
                  "source": { "layer_id": "tracts", "field": "COVER_CLASS",
                              "value_field": "POP2020", "stat": "sum" } } ] } } },

          { "kind": "widget", "widget": { "id": "def-chips", "type": "filter",
              "props": { "layerId": "tracts", "mode": "fixed",
                "fields": [
                  { "name": "AA_MEMBER",  "label": "Assessment area (synthetic)", "type": "number" },
                  { "name": "INC_LABEL",  "label": "Income class (FFIEC 2026)",   "type": "string" },
                  { "name": "URM_FLAG",   "label": "Urban / mixed / rural (FFIEC)","type": "string" },
                  { "name": "DU_FLAG",    "label": "Federally distressed or underserved", "type": "string" }
                ] } } }
      ]},

      { "kind": "section", "mode": "fixed", "style": { "flex": "1 1 auto", "minHeight": "420px" },
        "children": [
          { "kind": "widget", "widget": { "id": "the-map", "type": "map",
              "props": { "config": "<layers.json — §5>",
                         "mapControls": { "scale": true,
                                          "basemap": { "initial": "none" } } } } },

          { "kind": "panel", "id": "def-card", "dock": "float", "title": "The definition in force",
            "width": 300, "minWidth": 240, "maxWidth": 420, "open": true,
            "style": { "position": "absolute", "top": "12px", "left": "12px", "zIndex": 5 },
            "children": [ { "kind": "widget", "widget": { "id": "def-text", "type": "text",
              "props": { "as": "p", "content": "Standard A — 2 mi urban / 5 mi mixed / 10 mi rural, measured from the tract's 2020 population-weighted centre (Federal Reserve banking-desert research convention). Standard B — 3 mi, uniform (branch-closing vendor convention). Neither is a regulatory requirement. Income class — FFIEC 2026 census file, thresholds <50 / 50-80 / 80-120 / >=120 % of MSA-MD median family income. Boundaries — 2020 Census tracts, TIGER 2022 vintage. Service points — FDIC full-service physical offices only. Distance — STRAIGHT LINE, geodesic." } } } ] },

          { "kind": "panel", "id": "legend-dock", "dock": "float", "title": "Coverage class",
            "width": 280, "minWidth": 220, "maxWidth": 380, "open": true,
            "style": { "position": "absolute", "bottom": "12px", "left": "12px", "zIndex": 5 },
            "children": [ { "kind": "widget", "widget": { "id": "cov-legend", "type": "legend",
              "props": { "title": "Coverage class", "interactive": true,
                         "includeUnstyled": true, "visibleOnly": true } } } ] }
      ]},

      { "kind": "panel", "id": "foot", "dock": "bottom",
        "title": "Tracts whose status depends on the standard",
        "width": 260, "minWidth": 140, "maxWidth": 520, "open": true, "collapsible": true,
        "children": [ { "kind": "widget", "widget": { "id": "flip-table", "type": "table",
          "props": { "oidField": "OBJECTID", "layerId": "tracts",
            "columns": ["GEOID","COUNTY_NAME","POP2020","INC_LABEL","URM_FLAG",
                        "NEAR_MI_FS","STD_A_MI","BEYOND_A","BEYOND_B","COVER_CLASS"],
            "fieldAliases": {
              "GEOID": "Tract", "COUNTY_NAME": "County", "POP2020": "Population (2020)",
              "INC_LABEL": "Income class (FFIEC 2026)", "URM_FLAG": "Urban / mixed / rural",
              "NEAR_MI_FS": "Miles to nearest branch (straight line)",
              "STD_A_MI": "Standard A threshold (mi)",
              "BEYOND_A": "Beyond A?", "BEYOND_B": "Beyond B?", "COVER_CLASS": "Coverage class" } },
          "dataSource": { "layerId": "tracts",
                          "where": "COVER_CLASS IN ('beyond 3 mi only','beyond 2/5/10 only')" } } } ] }
    ]}
  }]
}
```

**Two notes on honesty in the sketch.** (i) `act-export` is the shipped `data-actions` widget, not a
`button` — the declarative `buttonClick` emitter is a Phase-2 item that is not yet wired, so a
`button → export` connection would be a design that assumes an unshipped capability. On the React path the
header button may additionally call `@strata/export` directly; the recipe does not pretend the declarative
route exists. (ii) The seven-point sparklines are **precomputed constants measured in §4**, not a live
series — the app ships no history layer, because a history layer would invite the reader to think the
estate is being refreshed. The caption says which years they are.

### 2.4 `ThemeSpec` — with measured contrast

Light-first, civic register: this is an evidence surface that may be read by an examiner or handed to a
community meeting, not an operations console. One accent, generous type scale, no chrome that suggests
liveness.

```jsonc
"theme": {
  "mode": "light",
  "colors": {
    "primary":   "#1B4FA8",
    "secondary": "#4A5661",
    "success":   "#0B6E4F",
    "info":      "#1B4FA8",
    "warning":   "#8A5200",
    "danger":    "#A32B00",
    "light":     "#F4F6F8",
    "dark":      "#11181F"
  },
  "fonts":     { "scale": "spacious" },
  "variables": { "--strata-radius-md": "6px", "--strata-elevation-1": "0 1px 2px rgba(0,0,0,.10)" },
  "basemap":   { "follow": true, "light": "osm", "dark": "osm-dark" }
}
```

**Map controls and basemap (as built, `@strata/map-controls` 1.0.2).** The map carries the standard
cluster — zoom in · zoom out · home | layers · basemap · legend · full screen, top-right — with **no
tools**; its legend button toggles the one interactive legend (`G`), so there is still exactly one
legend. The Layers / Basemap drawer is **resizable** by its edge grip (drag, or `←`/`→` with `Shift`,
`Home`/`End`), clamped to the library default **260–520 px**; the dragged width is session state. The
map **opens on OpenStreetMap, following the theme** (2026-10-14 decision): light → **`osm`**, dark →
**`osm-dark`** (keyless, commercial-ok). The cold load therefore requests OSM tiles; the **No basemap
(on-prem)** row under the layer list returns to a blank ground that requests nothing, and a theme flip from
there never starts requesting tiles. Trade-off: the tract classes are 40/255 fills, and the two
definition-sensitive classes read more weakly on the busy OSM ground than on OSM Gray (`vt-gray`), which
stays one click away in the gallery. Every gallery basemap is a keyless catalog id; retired ids (`carto-positron`,
`carto-dark-gl`, OpenFreeMap) are not authored — the catalog's aliases still resolve them, and
OpenFreeMap is no longer offered. *(2026-10-13, `@strata/map-controls` 1.0.3.)* Both halves of the pair sit
under Recommended without `recommendedExtras`; the tract / office popup takes the controls' own themed card
(light / dark, from the `--smc-*` tokens) and stacks above an open drawer — the app keeps no popup CSS of its own;
the drawer grip swallows its own arrow keys, so the app's key handler no longer special-cases it.

Dark-mode role hexes (applied by the `theme-switch` preset; listed so both modes are measured, not
eyeballed): fg `#E8EDF2` · muted `#A9B5C0` · primary `#7FB2F0` · warning `#F0B357` · danger `#FF9166` ·
success `#5FD0A3` · app bg `#0E1419` · panel `#182029`.

**Measured contrast — WCAG 2.1 relative-luminance ratios, computed, not judged.** Every informational
**text** state clears **4.5:1 in both modes**:

| Informational text state | Light hex | on `#FFFFFF` | on panel `#F4F6F8` | Dark hex | on `#0E1419` | on panel `#182029` |
|---|---|---:|---:|---|---:|---:|
| Body / numerals | `#11181F` | **17.88** | **16.51** | `#E8EDF2` | **15.74** | **13.96** |
| Muted captions (the definition under each numeral) | `#4A5661` | **7.51** | **6.94** | `#A9B5C0` | **8.88** | **7.87** |
| Primary / links | `#1B4FA8` | **7.69** | **7.10** | `#7FB2F0` | **8.41** | **7.46** |
| Warning (the sensitivity KPI) | `#8A5200` | **6.39** | **5.90** | `#F0B357` | **9.97** | **8.84** |
| Danger (beyond both) | `#A32B00` | **7.23** | **6.68** | `#FF9166` | **8.38** | **7.43** |
| Success | `#0B6E4F` | **6.25** | **5.77** | `#5FD0A3` | **9.74** | **8.64** |

**Data colours are identical in both modes** and are used as **map fills and bordered legend swatches
only — never as text.** They are non-text informational content, so the bar is WCAG's 3:1, measured:

| Coverage class | Fill | vs `#FFFFFF` | vs light panel | vs dark bg | vs dark panel | Outline |
|---|---|---:|---:|---:|---:|---|
| `beyond both` | `#8C1D00` | **9.17** | **8.46** | 2.02 | 1.79 | solid |
| `beyond 2/5/10 only` | `#C06A00` | **3.96** | **3.66** | **4.68** | **4.15** | **dashed** |
| `beyond 3 mi only` | `#9B6BC9` | **3.93** | **3.63** | **4.71** | **4.18** | **dashed** |
| `within both` | *no fill* | — | — | — | — | `#6E7A87` hairline |

Two of the fills fall below 3:1 against one of the two dark surfaces, so **every legend swatch carries a
1 px `--strata-border` ring** — the standard remedy — and the class name beside it is body-fg at 13.96:1 or
better. On the map the fills sit on a basemap, not on a panel, at the house alpha of **40/255**.

**The encoding is two-channel on purpose, because hue alone fails colour-vision-deficient readers.**
*Lightness* carries the **tier**: `beyond both` is 2.31–2.33:1 away from both sensitive classes, which
survives greyscale. *Outline style* carries the **argument**: the two definition-sensitive classes are
**dashed**, the stable class **solid**. The two sensitive hues sit at 1.01:1 to each other — deliberately,
because they are the same tier and differ only in which standard produced them, which the legend text
names. **Two states plus a tier, never a continuous ramp** — a ramp would invite a reader to eyeball a
threshold that is the whole subject of the app.

> **A shipped-capability constraint, recorded rather than wished away.** A hatch fill would be the natural
> encoding for "definition-sensitive". `styleCompiler.ts` accepts any `esriSFS` symbol but renders every
> non-solid `style` as **solid with a warning** (`fill style '…' not fully supported; rendered as solid`),
> while a **dashed `esriSLS` outline is genuinely compiled** to `line-dasharray [2,2]`. The design therefore
> puts the second channel in the outline, where it actually renders. Harvested in §7.

### 2.5 Connections — the wiring table (floor is 3; this ships 10)

| # | from | trigger | to | action | options | User-visible behaviour |
|---|---|---|---|---|---|---|
| 1 | `the-map` | `extentChange` | `kpi-fed` | `showStatistics` | — | Pan or zoom and the 2/5/10-mile reading recomputes for what is on screen. The caption naming the standard never changes. |
| 2 | `the-map` | `extentChange` | `kpi-conv` | `showStatistics` | — | The 3-mile reading recomputes on the same gesture, so the two are always read at the same extent. |
| 3 | `the-map` | `extentChange` | `kpi-sensitive` | `showStatistics` | — | The definition-sensitive population recomputes — the gap between the two numerals is never stale relative to them. |
| 4 | `cov-chart` | `categorySelect` | `the-map` | `filter` | `{ "layerId": "tracts" }` | Click a bar in *population by coverage class* and the map isolates that class. |
| 5 | `cov-chart` | `categorySelect` | `flip-table` | `filter` | — | The same click re-scopes the foot list, which keeps its denominator (`375 of 9,129`). |
| 6 | `cov-legend` | `categorySelect` | `the-map` | `filter` | `{ "layerId": "tracts" }` | Legend click hides a class, shift-click isolates it, `Esc` clears — applied as a real `definitionExpression`, so the legend **filters rather than fades**. |
| 7 | `def-chips` | `filterChange` | `the-map` | `filter` | — | Narrowing to the assessment area, to LMI tracts, or to rural tracts re-scopes the map and — through the shared source — every KPI, the bar chart and the list at once. |
| 8 | `def-chips` | `filterChange` | *(global)* | `setUrlParam` | `{ "param": "where" }` | The reading round-trips in a link: a colleague opens the URL on the same definition. |
| 9 | `flip-table` | `rowSelect` | `the-map` | `zoomTo` | `{ "layerId": "tracts" }` | Click a row and the map flies to **that tract** and opens its popup, which prints the measured distance and both standards. Click it again and the selection releases: highlight cleared, popup closed. |
| 10 | `flip-table` | `rowSelect` | `the-map` | `flash` | `{ "layerId": "tracts" }` | The adopted tract flashes on arrival, so the eye finds it without hunting. |

**Linked for free, with no connection** (`DataSource` auto-wrapping): `kpi-fed`, `kpi-conv`,
`kpi-sensitive`, `cov-chart`, `flip-table` and `the-map` all bind `layerId: "tracts"`, so a filter applied
by any one of them updates the others in the same frame. **Bidirectionality:** #9/#10 are master→detail from
the list; the map's own `featureSelect` is answered by the shared source's selection, which the list
reflects — the release gesture works from either end.

### 2.6 Capability sweep — every major capability, used or refused with a reason

| Capability | Where this design uses it — or why not |
|---|---|
| `map` widget + `layers.json` | The hero. Four operational layers (§3), the standard map controls (no tools), **OpenStreetMap at first paint**, following the theme to OpenStreetMap Dark (`osm` / `osm-dark`); *No basemap (on-prem)* is one click away. |
| `kpi` (+ `stat`, `sparkline`) | The three scoreboard numerals; `stat` computes them live from the bound source, sparklines are the measured 2019→2025 series. |
| `chart` | *Population by coverage class* — the bar chart is also the class selector (`categorySelect`). |
| `legend` (interactive) | Class isolation as a real `definitionExpression`. The map controls' legend button (`G`) toggles this same legend, so there is exactly one legend. |
| `table` | The foot list, source-bound, with adopt/release and CSV export. |
| `filter` | The definition chips — the only shipped emitter that produces a `filterChange` from user-chosen criteria. |
| `feature-info` | **Not used** — the tract popup (genuine ESRI `popupInfo`) already carries the full reading, and a second detail pane would compete with the map for the page. |
| `data-actions` | The export menu in the header, and quick actions on a selection. |
| `text` | The persistent notice bar and the definition-in-force card. |
| `theme-switch` | Light↔dark, `initial` matched to `theme.mode`; the basemap follows (§2.4 `theme.basemap`). |
| `button` / `menu` | **Not used as connection endpoints** — the `buttonClick` emitter is a declared-but-unwired Phase-2 item, and a design that assumes it would be invalid. |
| `layer-panel`, `basemap` widgets | **Not used as separate widgets** — the house map chrome already provides layers and basemap *on the map*, and a reader should not travel to a page header to change what the map shows. |
| `measure`, `draw`, `near-me`, `add-data`, `status-bar`, `bookmarks`, `elevation` | **Not used.** This app answers an aggregate question over a fixed estate; a measuring tape, a sketch tool or an ad-hoc layer loader would each invite a reader to produce a number the app cannot caption with a definition. |
| `swipe` | **Not used.** A draggable divider between two standards would hide half the map on each side, and comparison-by-divider is another product's silhouette. |
| `controller` / `window` | **Not used.** Nothing here is a summoned tool; every control is load-bearing and permanently visible. |
| `image`, `video`, `embed`, `list`/`gallery`, `share`, `page-nav` | **Not used** — single-page evidence surface, no media, no gallery, no second page to navigate to. `share` is superseded by connection #8. |
| `gauge`, `stacked-bar` | **Not used.** A gauge implies a target and this app has none; a stacked bar of the four classes would repeat `cov-chart` without adding a reading. |
| `query` | **Not used** — `filter` covers the chip set, and a second where-builder publishing its own output would give two competing definitions of "the current reading". |
| `date-filter` / `plugin-timeslider` | **Not used.** The estate is a stated configuration as of a date, not a time series the reader steps through; the 2019→2025 movement is shown as sparklines, captioned, precisely so it cannot be mistaken for a live temporal filter. |
| Layout: `row`/`column`/`section`/`panel` | Strip, map section (`mode:"fixed"` so the cards can be absolutely placed), two floating panels, one bottom dock. |
| Layout: `grid`, `accordion`, `flow-row`, `splitter`, `views` | **Not used.** One page, one state — `views` would imply a second reading of the same data behind a tab, which is precisely the ambiguity this app exists to remove. `splitter` was considered for map-vs-list and rejected: the list is subordinate, so a `panel` is the honest node. |
| `responsive` overrides | Required and used: the strip row collapses to a column, the foot panel closes, the definition card relocates (§2.2). |
| Animation (`animate`, `stagger`, `autoPlay`) | **Deliberately not used.** Motion reads as liveness, and nothing here is live. |
| App-shell `header`/`footer`, `splash` | `header` used. **`splash` not used** — a dismissible overlay in front of a compliance surface hides the very caveat that must never be hidden; the notice bar carries it permanently instead. |
| Connections matrix (§2.5) | 10 live connections across 4 trigger types and 5 actions. |
| `DataSource` linking (`layerId` / `sourceId` / `fromWidget`) | Six widgets share `layerId: "tracts"` and link with no wiring. `fromWidget` unused — no widget here publishes a derived record set. |
| `@strata/processing` | **Build-time only** — `nearest` for tract-centre→branch distance, `aggregate` for the class rollups, `buffer` for the ring drawn around a selected branch. Note the API takes **kilometres**: 2 mi = 3.21869 km, 3 mi = 4.82803 km, 5 mi = 8.04672 km, 10 mi = 16.09344 km. The conversion is written down here because a mile/kilometre slip is invisible and changes the headline. |
| `analysis` / `weighted-overlay` widgets | **Not used.** A run-it-yourself analysis panel would let a reader produce an uncaptioned number, which is the one thing this app forbids. Weighted overlay implies a composite score; there is no score here. |
| `@strata/plugin-routing` (isochrones) | **Not used, and this is the category's published boundary.** A drive-time reading needs a **self-hosted routing engine inside the perimeter**; none is named in this recipe, so none ships. A public keyless router is disqualified as a *security* finding — it would send the bank's branch estate and service geography to a third party — not as a rate-limit inconvenience. Every ring is therefore a **labelled straight-line buffer**, on screen and in every export. |
| `@strata/plugin-search` | **Not used.** No address search and no single-location verdict: the unit of analysis is an aggregate population over an area, and a per-address answer is a different product. |
| `@strata/plugin-statusbar` | Coordinates/zoom readout only. **No lasting caveat ever goes in the status line** — load progress overwrites it. |
| `@strata/export` | `exportPDF` (the composed sheet **carries the definition-in-force card and both readings**), `exportLayerData` CSV from the foot list. Every export repeats the straight-line label and the vintages. |
| `@strata/export` atlas / feature report | **Not used.** An atlas of per-tract pages, or a per-feature report, would re-create the single-location verdict this design excludes. |
| `@strata/arcade` | **Not used.** Every derived value (`COVER_CLASS`, `BEYOND_A`, `BEYOND_B`, `STD_A_MI`) is computed at build time and stored as a real field, so it is inspectable in a CSV export and reproducible from §4. An Arcade expression evaluated at draw time would put the app's central claim somewhere a reviewer cannot audit. |
| Structured theme (roles, type scale, motion, states) | Used — §2.4, with contrast measured in both modes. |
| **i18n / bilingual** | **Deliberately not used: English-only product decision.** No `lang-switch`, no Arabic locale, no RTL mirroring, no bilingual aliases or labels; LTR throughout. The published solution name is bilingual and the product is not — and a half-built second language would be worse than none. |
| Editing (`@strata/feature-arcgis`, `EditPanel`) | **Not used and not possible** — analytics only, no per-feature write path until the auth/editing release; there is nothing here a user should be able to edit. |
| Per-user row entitlements | **Not available** — team-level reading only, by the category boundary. Nothing in the design assumes a per-officer view. |
| `refreshIntervalSeconds` / `timer → refresh` | **Not used.** The honest mechanism for near-real-time — but there is nothing near-real-time here, and a refresh timer would imply a live estate. |

### 2.7 The sibling devices this design must avoid

*Named as devices, in this recipe's own words, because each belongs to a different application in the
portfolio and is unavailable here regardless of how well it would fit. §1.1 argues each one; this is the
layout-level checklist.*

- **No outage-keyed impact ring, no SLA countdown chip, no operations KPI command board.** Nothing on this
  page may change because a machine came back online. The ring here is keyed to a *published standard*, not
  to an incident.
- **No verbatim "who's outside a standard" hero.** A single-standard population-beyond figure, presented
  alone and unattributed, is forbidden — even though it is the obvious first thing to build. Two readings,
  always, each captioned.
- **No denominator-as-navigation.** The definition chips are a compact set inside the strip with a printed
  note of what is in force; they never become the app's primary movement.
- **No address search and no single-location verdict.**
- **No framework spine, no requirement counter, no line-item checklist.** Structure comes from geography and
  a contested definition, not from a published table of contents.
- **No rank numerals, no utilisation bars, no league table.** Filtered lists with their denominator stated.
- **No accumulating tray**, **no return-period stepper**, **no swipe divider**, **no brushable chart rail
  with a stacking chip row.** One chart, one click, one class.

---

## 3. Data sources

Every source is **keyless, public-domain or open-licensed, and ingested at build time** into GeoParquet /
`layers.json`; the shipped app makes **no runtime call to a public host**, which is what the on-prem
boundary requires. Verification with literal output is §4; trap numbers below are the §4 numbering.

| # | Role | Layer | Authority | URL | Fields used | Vintage | The trap |
|---|---|---|---|---|---|---|---|
| 1 | **Boundary set** — the unit every number is counted on | `tracts` (geometry) | US Census Bureau, TIGERweb | `https://tigerweb.geo.census.gov/arcgis/rest/services/TIGERweb/tigerWMS_ACS2022/MapServer/6` (`where=STATE='06'`) · bulk `https://www2.census.gov/geo/tiger/TIGER2022/TRACT/tl_2022_06_tract.zip` | `GEOID`, `BASENAME`, `COUNTY`, `INTPTLAT/LON` | **1 January 2022 vintage**, stated in the layer's own description | **T1** — four public "California census tract" layers give four different counts. Pick one register, print it, and never mix. Bind by **service + layer id together**, because the id moves between vintages and the wrong id still answers HTTP 200. |
| 2 | **Income classification** — the class CRA is scored on | `tracts` (attributes) | FFIEC | `https://www.ffiec.gov/hmda/census/2026/CensusFlatFile2026.zip` → `CensusFlatFile2026.csv` | field 3 state · 4 county · 5 tract · 2 MSA/MD · 10 urban/rural · 13 tract MFI % · 15 income level (0–4) · 16–22 distressed/underserved flags · 23 tract population | **2026 processing year, released 9 July 2026**; demography from the **2020 Census DHC** + **2016–2020 ACS 5-year**; MSA/MD from **OMB Bulletin 23-01 (July 2023)** | **T2** the host is behind a Cloudflare bot challenge — a default `curl` gets HTTP 403; a browser `User-Agent` **plus a `Referer`** gets HTTP 200. **T3** the file is **not one row per tract**: 11 California small counties carry a `999999` county-aggregate row *in addition to* their tracts, so a naive `SUM` over-counts California by **176,883 people**. Also **T4** (the join to the boundary set is 1:1 with zero orphans — assert it every build), **T5** (209 populated tracts carry no income class), **T6** (the urban/rural flag is `U`/`M`/`R`, and `M` is *mixed*, not *suburban*) and **T7** (the federal *distressed or underserved* designation reaches 59 tracts). |
| 3 | **Population** — the numerator, and the point every distance is measured from | `tracts` (attributes) | US Census Bureau | `https://www2.census.gov/geo/docs/reference/cenpop2020/tract/CenPop2020_Mean_TR06.txt` | `STATEFP`,`COUNTYFP`,`TRACTCE`,`POPULATION`,`LATITUDE`,`LONGITUDE` | **2020 Census, population-weighted tract centres** | The centre is the **population-weighted** centre, not the geometric centroid; using the polygon centroid silently changes who is counted as outside. The host sends **no `Access-Control-Allow-Origin` header at all**, so a browser fetch is blocked — build-time download only. Agreement with the FFIEC population field is asserted at **T4** (0 mismatches on all 9,129 tracts). |
| 4 | **Service points** — the estate | `branches` | FDIC BankFind | `https://api.fdic.gov/banks/locations?filters=STALP:CA&limit=10000&format=json` | `NAME`,`OFFNAME`,`CERT`,`SERVTYPE`,`SERVTYPE_DESC`,`ADDRESS`,`CITY`,`COUNTY`,`LATITUDE`,`LONGITUDE`,`ESTYMD`,`MAINOFF` | live index `locations_20260814090007`, created **14 Aug 2026** | **T8** the documented host `banks.data.fdic.gov` now **301s to `api.fdic.gov`**. **T9** `SERVTYPE_DESC` has **13 distinct strings for 11 codes** — case variants split the main branch class in two. Render and group on the **numeric `SERVTYPE`**, alias in the legend. **T10** "branch" is a definition, not a fact — only 5,384 of 5,550 offices are full-service physical, and 107 offices share a coordinate with another. (`limit` is hard-capped at **10,000** with a clean 400; California fits in one page, the national set of 78,090 does not.) |
| 5 | **Estate history** — the record of opening and closing offices | *(no layer — precomputed constants)* | FDIC Summary of Deposits | `https://api.fdic.gov/banks/sod?filters=STALPBR:CA%20AND%20YEAR:<yyyy>&limit=10000` | `YEAR`,`CERT`,`BRNUM`,`BRSERTYP`,`SIMS_LATITUDE`,`SIMS_LONGITUDE`,`SIMS_PROJECTION`,`DEPSUMBR` | annual, **as of 30 June** of each year, 2019–2025 | **T11** the **geocode-quality vocabulary changes completely between SOD 2022 and SOD 2023** (`US_RoofTop`/`US_Streets`/`US_Zipcode` + numeric scores → `EXACT`/`StreetAddress`/`Subaddress`/`POSTAL`/`M`/`T`), so any filter on geocode quality across the series breaks silently. **T12** SOD and the live `locations` endpoint are **two different registers of the same estate** and disagree (5,491 vs 5,550) — never mix them in one figure. |
| 6 | **Lending anchor** — the published figures a synthetic book is seeded from | *(build-time constants)* | CFPB / FFIEC HMDA | `https://ffiec.cfpb.gov/v2/data-browser-api/view/aggregations?years=2024&counties=<fips>&actions_taken=1` | `count`, `sum` per county | HMDA **2024** filing year | **T14** supplying `states=CA` **and** `counties=…` silently discards the county filter and returns the **statewide** total with HTTP 200, echoing the county back in `parameters` as if it had been applied. **T14 (extends)** the 58 county parts do **not** reconcile to the state total — they fall **2,149 originations / $4.198 bn short** — so the residual must be carried explicitly, never distributed. |
| 7 | **ATMs / deposit-taking ATMs** | `atms` | — | **none exists** | — | — | **T13 — this lane renders EMPTY with its citation.** The CRA service test names deposit-taking ATMs, and a branch downgraded to an ATM is itself a notifiable closing — yet **no public register of US bank ATMs exists**: FDIC publishes **zero** location records of any service type mentioning ATM, nationally, and has no ATM endpoint. **Never synthesized.** |
| 8 | **Assessment area** | `assessment_area` | *(the institution's own declaration)* | — | `AA_NAME`, `AA_ADOPTED` | — | **Proprietary. SYNTHETIC in this template** — a declared boundary drawn as whole tracts, labelled *"Synthetic assessment area — a declared boundary, not any institution's."* Derived from **published figures** (a whole-tract selection over named counties), never from published geometry of a real institution. |
| 9 | **Lending / account aggregates by tract** | `tracts` (attributes `SYN_ORIG_CNT`, `SYN_ORIG_AMT`) | *(the institution's own book)* | — | — | — | **Proprietary. SYNTHETIC, seeded** from source 6's per-county published totals and apportioned across tracts in proportion to **2020 population**, labelled *"Synthetic lending aggregates, seeded from published HMDA county totals."* **Aggregates only, never record level.** Never mixed into a figure that is measured — the three scoreboard numerals are computed **entirely from public data** and carry no synthetic input. |

> **What is measured and what is generated, stated once and repeated on screen.** The population beyond
> each standard, the definition-sensitivity count, the seven-year series, the income classification and the
> branch estate are **all measured from public sources**. Only the **assessment-area polygon** and the
> **per-tract lending aggregates** are generated, and neither enters any number in the stat strip.

---

## 4. Verify — commands and literal output

*Run on Windows / Git-Bash, `curl 8.18.0`, **2026-08-18**. Every block below is literal terminal output.
Traps numbered **T1 … T14**. Distances are geodesic great-circle miles (`R = 3958.7613 mi`) from each
tract's 2020 population-weighted centre.*

### 4.1 The boundary set — Census TIGERweb, California tracts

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
  GET  HTTP/1.1 200
  Access-Control-Allow-Origin: http://localhost:8041
  OPTIONS preflight HTTP/1.1 200 OK
  NO Access-Control-Allow-Origin HEADER
```

```
### PROBE  .../tigerWMS_ACS2022/MapServer/78     (Counties)
  {"name": "Counties", "maxRecordCount": 100000, "sr": 102100}
  description: Counties (or statistically equivalent entities); January 1, 2022 vintage
  copyrightText: Source: U.S. Census Bureau
  count : {"count": 58}     ids : objectIdFieldName='OBJECTID' len=58
  GEOID     non-null: {"count": 58}
  BASENAME  non-null: {"count": 58}
```

```
=== on-prem bulk path ===
https://www2.census.gov/geo/tiger/TIGER2022/TRACT/tl_2022_06_tract.zip   HTTP 200   32,437,845 bytes
https://www2.census.gov/geo/tiger/TIGER2023/TRACT/tl_2023_06_tract.zip   HTTP 200   32,523,329 bytes
https://www2.census.gov/geo/tiger/TIGER2022/COUNTY/tl_2022_us_county.zip HTTP 200   83,324,165 bytes
```

> **T1 — four public "California census tract" layers give four different counts, and the difference is
> structural, not noise.** Census TIGERweb ACS2022 `/6` = **9,129** · Cal OES `CA_CensusTracts_2023` =
> 9,107 · FEMA National Risk Index census tracts = **9,106** · HCAI `MSSA2024_Tract` = 9,106. Measured, not
> guessed: the NRI set is a strict **subset** of TIGERweb — 0 orphans, 23 missing, of which 22 are water
> tracts (`99xxxx`) and one is `06075980401`, a San Francisco special-use tract. **Pick one tract register
> per report and state which.** A total on 9,129 and a total on 9,106 will not agree, and the difference is
> invisible unless declared. Also: **bind by service *and* layer id together** — the id moves between
> vintages (tracts are `/6` in ACS2022 and `/8` from ACS2023) and the wrong id still answers HTTP 200 with
> real polygons and a plausible vintage string. **CORS:** the GET echoes the Origin but the **OPTIONS
> preflight returns 200 with no ACAO header**, so a simple GET succeeds while any preflighted request
> fails — irrelevant here, because the layer is ingested at build time.

### 4.2 The income classification — FFIEC 2026 census flat file

```
$ curl -sI "https://www.ffiec.gov/hmda/census/2026/CensusFlatFile2026.zip"
HTTP/1.1 403 Forbidden
Content-Type: text/html; charset=UTF-8
Content-Length: 244633
Cf-Mitigated: challenge
Server: cloudflare
<title>CAPTCHA Error | FFIEC</title>

$ curl -sIL -A "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 …Chrome/139.0.0.0…" \
       "https://www.ffiec.gov/hmda/census/2026/CensusFlatFile2026.zip"
HTTP/1.1 301 Moved Permanently          -> https://www.ffiec.gov/sites/default/files/data/cra/flat-files/CensusFlatFile2026.zip
HTTP/1.1 200 OK
Content-Type: application/zip
Content-Length: 95033841
(no Access-Control-Allow-Origin header)

$ curl -s -A "<browser UA>" -e "https://www.ffiec.gov/data/census/flat-files" \
       "https://www.ffiec.gov/sites/default/files/data/census/cen2026_09JULY26.pdf"
HTTP 200   280,732 bytes   application/pdf
```

Downloaded and opened:

```
$ python -c "import zipfile; [print(i.filename, i.file_size, i.date_time) for i in zipfile.ZipFile('ffiec2026.zip').infolist()]"
CensusFlatFile2026.csv 301371095 (2026, 5, 26, 15, 17, 20)

n fields = 1212
first row: ['2026','33860','01','001','020100','0','T','N','D','M','68115','54250','103.79','88800','3', …]
```

From the release documentation (`cen2026_09JULY26.pdf`, *2026 FFIEC Census File Information, release dated
07/09/2026*), verbatim: *"Number of records: 87276"* · *"This release covers demographic data provided in
the 2020 Census Demographic and Housing Characteristics (DHC) file and fields from the 2016-2020 5-year
American Community Survey"* · *"Census state, county, and tract numbers are from the 2020 Decennial
Census"* · *"Metropolitan Statistical Area/Metropolitan Division (MSA/MD) definitions reflect the July
2023 OMB Bulletin 23-01"* · *"Small counties are counties with a population of no more than 30,000. Small
counties have 999999 in the census tract field and 'S' in the Small County Flag field. The individual
tracts are also represented in this file for small counties and are flagged 'S'."* · *"All of the 369
underwater tracts (tract number 990000 and not equal to 999999) are included in this file."*

The urban/rural flag, verbatim from the same document: *"If a tract contains blocks that are all urban or
all rural, it is flagged as 'U' or 'R', respectively. A third designation of mixed ('M') defines a tract
containing blocks that are both urban and rural. These designations are defined by Census at the block
level rather than the tract level."*

The income-level codes, verbatim from `https://www.ffiec.gov/data/census/data-dictionary`:

```
0: Unknown/not available. Tract MFI = 0.
1: Low.      Tract MFI is > 0% and < 50%  of the MSA/MD MFI.
2: Moderate. Tract MFI is >= 50% and < 80%  of the MSA/MD MFI.
3: Middle.   Tract MFI is >= 80% and < 120% of the MSA/MD MFI.
4: Upper.    Tract MFI is >= 120% of the MSA/MD MFI.
```

California extract and field verification:

```
total US rows: 87276   CA rows: 9140   distinct CA GEOID: 9140
tract='999999' rows: 11   counties 003 011 015 021 027 043 049 051 063 091 105  (all Small-County flag 'S')
S-flag rows: 67           sum of field 23 over the S rows: 353,766
sum of field 23 over ALL 9,140 CA rows        : 39,715,106
sum of field 23 EXCLUDING the 11 '999999' rows: 39,538,223   <-- the 2020 Census California total, exactly
CA tract rows after excluding the aggregates  : 9,129
underwater 99xxxx tracts: 22   population 0

field 15 (income level) distribution, CA: {'0': 209, '1': 554, '2': 2319, '3': 3157, '4': 2901}
rows where field 15 disagrees with the threshold applied to field 13: 0
field 10 (urban/rural) distribution, CA: {'U': 6731, 'M': 2016, 'R': 382}   (+11 on the aggregate rows)
income-unknown tracts: 209, e.g. 06001402801 tract-MFI%=0, population 2,941
```

> **T2 — the designated substrate is behind a bot challenge, and the failure is a silent 403 with a
> 244 KB HTML body.** A default `curl` receives `Cf-Mitigated: challenge` and a *CAPTCHA Error* page;
> a browser `User-Agent` gets the ZIP, and PDFs under `/sites/default/files/data/census/` additionally
> require a **`Referer`**. An unattended ingest job that treats "HTTP 403" as "file missing" will silently
> ship an app with **no income classification**. Fetch once, by hand, with a recorded checksum, into the
> on-prem artefact store — which is what the on-prem boundary wanted anyway.

> **T3 — the FFIEC flat file is not one row per tract.** Eleven California small counties carry a
> `999999` **county-aggregate row in addition to** their individual tracts, all flagged `'S'`. Summing the
> population field naively yields **39,715,106** against California's true 2020 count of **39,538,223** — an
> over-count of **176,883 people (0.45 %)**, with no error, no warning and a perfectly plausible total.
> Filter `tract != '999999'` **before** any aggregation, and assert the result equals the published state
> population.

> **T4 — the income class and the boundary set share a vintage, and this was measured, not assumed.**
> After removing the aggregate rows the FFIEC 2026 California set is **9,129 tracts**, and it joins to
> TIGERweb ACS2022 on `GEOID` with **zero orphans in either direction**:
>
> ```
> tiger tracts: 9129
> ffiec tract rows: 9129   distinct geoid: 9129
> in FFIEC not in TIGER: 0 []
> in TIGER not in FFIEC: 0 []
> ```
>
> This is the single most load-bearing check in the recipe: an income classification and a boundary set
> from different years reclassify tracts silently. **Re-run this assertion on every build**, and print both
> vintages on screen.

> **T5 — 209 populated California tracts carry NO income class**, and they are not a rounding error:
> together they hold **455,203 people**. `0` means *tract MFI is 0 or not available from Census*, not
> *calculation pending*. Any "share of X in LMI tracts" must state whether these 209 are in the denominator;
> the app renders them as a named class — **income class: unknown** — never merged into another class and
> never dropped.

> **T6 — the FFIEC urban/rural flag is `U`/`M`/`R`, and `M` is *mixed*, not *suburban*.** The Federal
> Reserve banking-desert standard is written for **urban / suburban / rural**. There is no suburban class in
> this file, and the flag is derived by Census at the **block** level. Mapping `M → 5 miles` is therefore
> **this app's stated assumption**, printed in the definition-in-force card and in every export — not a
> reproduction of the Fed's classifier. Any figure captioned "the 2/5/10 standard" must also caption which
> urban/rural classifier produced it.

**The federal designation, measured — and why the app may not print the word "underserved" bare:**

```
=== FFIEC 2026 CRA distressed/underserved flags, California (fields 16-22) ===
  16 Distressed: poverty              X =    0 tracts   pop =       0
  17 Distressed: unemployment         X =   44 tracts   pop = 151,275
  18 Distressed: population           X =    2 tracts   pop =   3,847
  19 Underserved: remote rural        X =   29 tracts   pop =  85,911
  20 carried from previous year: distressed    X = 52   pop = 174,506
  21 carried from previous year: underserved   X = 29   pop =  85,911
  22 Distressed OR Underserved        X =   59 tracts   pop = 194,521
  income classes of the flagged tracts : {'3': 59}          <- ALL middle-income
  urban/rural flags of the flagged     : {'R': 33, 'M': 26}
  MSA = 99999 (nonmetropolitan) among flagged : 59 of 59    <- ALL nonmetropolitan
```

> **T7 — the regulator's "underserved" reaches 0.49 % of California, and cannot apply to a metropolitan
> tract at all.** All 59 flagged tracts are **middle-income** and **nonmetropolitan**, exactly as the
> definition requires; *remote rural* alone is **29 tracts / 85,911 people**. The population the app
> reports as beyond a coverage standard is **1.1–2.1 million** — between 6× and 24× larger, and a different
> concept. **The app must never print "underserved" as if it were the federal designation.** It prints the
> definition it used, every time, and shows the federal flag as its own separate, named layer state.

### 4.3 The estate — FDIC BankFind

```
$ curl -s "https://banks.data.fdic.gov/api/locations?filters=STALP:CA&limit=1"
Moved Permanently. Redirecting to https://api.fdic.gov/banks/locations?filters=STALP:CA&limit=1
HTTP 301

$ curl -s "https://api.fdic.gov/banks/locations?filters=STALP:CA&fields=NAME,ADDRESS,CITY,STALP,ZIP,SERVTYPE,SERVTYPE_DESC,LATITUDE,LONGITUDE,ESTYMD,OFFNAME,CERT,MAINOFF&limit=2&format=json"
{"meta":{"total":5550,"parameters":{"filters":"STALP:CA", …},
 "index":{"name":"locations_20260814090007","createTimestamp":"2026-08-14T11:41:58Z"}},
 "data":[{"data":{"ZIP":"95202","MAINOFF":1,"OFFNAME":"Bank of Stockton","LONGITUDE":-121.287809964869,
   "NAME":"Bank of Stockton","SERVTYPE":11,"SERVTYPE_DESC":"Full Service - Brick and Mortar",
   "CITY":"Stockton","ADDRESS":"301 E Miner Ave","CERT":"1536","STALP":"CA",
   "LATITUDE":37.9567550113223,"ESTYMD":"08/12/1867","ID":"1012"},"score":0},
  {"data":{"ZIP":"90241","MAINOFF":0,"OFFNAME":"DOWNEY BRANCH","LONGITUDE":-118.13055707276285,
   "NAME":"BMO Bank National Association","SERVTYPE":11,"SERVTYPE_DESC":"FULL SERVICE - BRICK AND MORTAR",
   … }}],"totals":{"count":5550}}
HTTP 200

-- FIELD INVENTORY (one row, all fields) --
['ACQDATE','ADDRESS','ADDRESS2','BKCLASS','CBSA','CBSA_DIV','CBSA_DIV_FLG','CBSA_DIV_NO','CBSA_METRO',
 'CBSA_METRO_FLG','CBSA_METRO_NAME','CBSA_MICRO_FLG','CBSA_NO','CERT','CITY','COUNTY','CSA','CSA_FLG',
 'CSA_NO','ESTYMD','FI_UNINUM','ID','LATITUDE','LONGITUDE','MAINOFF','MDI_STATUS_CODE','MDI_STATUS_DESC',
 'NAME','OFFNAME','OFFNUM','RUNDATE','SERVTYPE','SERVTYPE_DESC','STALP','STCNTY','STNAME','UNINUM','ZIP']

-- COUNT vs PAGE ----------------------------------------------
  meta total: 5550   rows returned at limit=10000: 5550
  $ …&limit=10001  ->  {"errors":[{"status":400,"code":"validate:too_big",
      "detail":"Number must be less than or equal to 10000","source":{"parameter":"limit"}}]}
  national total (no state filter): 78090

-- VALUE SHAPE (SERVTYPE code, SERVTYPE_DESC upper-cased) ------
  (11,'FULL SERVICE - BRICK AND MORTAR')            5217
  (12,'FULL SERVICE - RETAIL')                       167
  (24,'LIMITED SERVICE - LOAN PRODUCTION')            77
  (23,'LIMITED SERVICE - DRIVE THRU/DETACHED FACILITY') 23
  (27,'LIMITED SERVICE - MESSENGER')                   19
  (21,'LIMITED SERVICE - ADMINISTRATIVE')              17
  (30,'LIMITED SERVICE - TRUST')                       15
  (29,'LIMITED SERVICE - MOBILE/SEASONAL')              8
  (13,'FULL SERVICE - HOME BANKING')                    5
  (99,'LIMITED SERVICE - OTHER OFFICE/BRANCH')          1
  (28,'LIMITED SERVICE - RETAIL')                       1

-- RAW SERVTYPE_DESC (case as served) : 13 DISTINCT STRINGS for 11 CODES --
  'FULL SERVICE - BRICK AND MORTAR' 5107   'Full Service - Brick and Mortar' 110
  'LIMITED SERVICE - ADMINISTRATIVE'  11   'Limited Service - Administrative'   6
  (the remaining nine strings are 1:1 with their code)

-- FIELD POPULATION / GEOMETRY --------------------------------
  rows with a missing LATITUDE or LONGITUDE : 0
  distinct CERT (institutions)              : 176
  MAINOFF = 1 (main offices)                : 116
  extent  lon -124.19743803525225 .. -114.59332898938717   lat 32.5451169826766 .. 41.809351
  LATITUDE decimal places: 4dp:1  5dp:6  6dp:54  10dp:8  11dp:41  12dp:423  13dp:395  14dp:3197  15dp:1425
  offices sharing an identical coordinate with another office : 107 (max 4 at one point)

-- CORS (Origin: http://localhost:8041) -----------------------
  GET     HTTP/1.1 200 OK      Access-Control-Allow-Origin: *
  OPTIONS HTTP/1.1 204 No Content   Access-Control-Allow-Origin: *
          Access-Control-Allow-Methods: GET,HEAD,PUT,PATCH,POST,DELETE
```

> **T8 — the documented BankFind host has moved.** `banks.data.fdic.gov` answers **HTTP 301** to
> `api.fdic.gov`. A client that does not follow redirects gets a bare *"Moved Permanently"* body and no
> data. Bind `api.fdic.gov` directly and record the index name (`locations_20260814090007`) as the estate's
> vintage — it is the only date the endpoint publishes.

> **T9 — `SERVTYPE_DESC` carries 13 distinct strings for 11 codes.** `'Full Service - Brick and Mortar'`
> (110 rows) and `'FULL SERVICE - BRICK AND MORTAR'` (5,107 rows) are the same service type. A
> `uniqueValue` renderer or a `GROUP BY` on the description produces **13 classes** and splits the main
> branch class in two, so a legend shows two "full service" entries and a count of branches silently
> disagrees with itself. **Render, filter and group on the numeric `SERVTYPE`;** put the human label in the
> field alias.

> **T10 — "branch" is a definition, not a fact, and the app must say which one it used.** Of 5,550
> California offices only **5,384** are full-service physical (`SERVTYPE` 11 or 12). The rest include 77
> loan-production offices, 17 administrative offices, 15 trust offices and 5 *home banking* offices — none
> of which a person can walk into to open an account. Counting them as service points is a defensible but
> different reading, and it is offered as a definition chip, not silently applied. **107 offices share a
> coordinate with another office** (up to 4 at one point), so a naive point count over-states distinct
> locations.

### 4.4 The record of opening and closing offices — FDIC Summary of Deposits

```
$ for y in 2019..2025: curl -s "https://api.fdic.gov/banks/sod?filters=STALPBR:CA%20AND%20YEAR:$y&limit=1&fields=CERT"
  2019: 6734    2020: 6611    2021: 6267    2022: 6055
  2023: 5768    2024: 5597    2025: 5491
```

**California lost 1,243 branch records between 30 June 2019 and 30 June 2025 — an 18.5 % decline.**

```
=== SOD geocode precision, CA branches (BRSERTYP 11,12) ===
  2019:  6627 rows ·  1 with no coordinate · 100 at ZIP/centroid precision · vocabulary = US_RoofTop / US_Streets / US_Zipcode + numeric scores
  2020:  6515 rows ·  1 with no coordinate ·  93 at ZIP/centroid precision · vocabulary = (same)
  2021:  6176 rows ·  1 with no coordinate ·  84 at ZIP/centroid precision · vocabulary = (same)
  2022:  5971 rows ·  1 with no coordinate ·  74 at ZIP/centroid precision · vocabulary = (same)
  2023:  5685 rows ·  0 with no coordinate ·  74 at ZIP/centroid precision · vocabulary = EXACT / StreetAddress / Subaddress / POSTAL / M / T
  2024:  5519 rows ·  0 with no coordinate ·  68 at ZIP/centroid precision · vocabulary = (same)
  2025:  5417 rows ·  0 with no coordinate ·  62 at ZIP/centroid precision · vocabulary = (same)

=== two FDIC registers of the same California estate, read the same week ===
  locations API (live, index 2026-08-14) : 5550 offices, 5384 full-service physical
  SOD 2025      (as of 30 June 2025)     : 5491 branch records, 5417 full-service physical
```

> **T11 — the geocode-quality vocabulary changes completely between SOD 2022 and SOD 2023.** 2019–2022
> report `US_RoofTop` / `US_Streets` / `US_Zipcode` **plus free-form numeric confidence scores** (and both
> upper- and mixed-case variants of each); 2023–2025 report `EXACT` / `StreetAddress` / `Subaddress` /
> `POSTAL` / `M` / `T`. A quality filter written against one vocabulary silently passes or drops everything
> in the other. **It matters directly**: 62–100 branches per year are positioned at **ZIP/postal centroid
> precision**, which can be miles from the real address and therefore falsifies a distance standard for the
> tracts around it. The app's method note states the count.

> **T12 — FDIC publishes two registers of the same estate and they disagree.** The live `locations`
> endpoint returns **5,550** offices (5,384 full-service physical) as of index 2026-08-14; SOD 2025 returns
> **5,491** branch records (5,417 full-service physical) as of 30 June 2025. Different collection, different
> as-of date, different inclusion rule. **Never mix them in one figure**: this app measures the *current*
> reading from `locations` and the *series* from SOD, and says so under each.
>
> **Re-read 2026-10-13 (data refresh):** `locations` now serves index `locations_20261009090008` (created
> 2026-10-09): **5,539** offices, **5,371** full-service physical; at 6 dp, 211 offices share 103 points. The app
> was re-ingested on it: beyond B 2,071,131 / 598, definition-sensitive 1,791,811 / 475, delta −921,661
> (beyond A unchanged at 1,149,470 / 317). The figures elsewhere in this recipe are the 2026-08-14 build's.
> **Upstream change, same day:** `tigerWMS_ACS2022/MapServer/6` now answers **8,057** CA tracts (the 2010
> geography) under its 2022 label; the shipped 9,129 GEOIDs match `tigerWMS_Census2020/MapServer/6`, which the
> live suite and `build/fetch-sources.mjs` now read (T1a asserts the regression separately).

### 4.5 The ATM lane — verified absent

```
$ curl -s "https://api.fdic.gov/banks/locations?filters=SERVTYPE_DESC:*ATM*&limit=1&format=json"
{"meta":{"total":0,"parameters":{"filters":"SERVTYPE_DESC:*ATM*","limit":"1"}, …},"data":[],"totals":{"count":0}}
HTTP 200

$ curl -s "https://api.fdic.gov/banks/atms?limit=1"
{"message":"Cannot GET /api/atms?limit=1","error":"Not Found","statusCode":404}
HTTP 404
```

> **T13 — there is no public register of US bank ATMs, and this app renders that lane empty rather than
> filling it.** Zero FDIC location records **nationally** carry a service type mentioning ATM, and there is
> no ATM endpoint. This is not a gap to be papered over: the CRA service test names *deposit-taking ATMs*
> among alternative delivery systems, the assessment-area rule requires including the geographies holding
> them, and a branch downgraded to an ATM is itself a notifiable closing. The `atms` layer therefore ships
> **empty, visible in the layer list, and captioned with this probe** — *"No public source: FDIC publishes
> no ATM register (verified 2026-08-18). Branch and ATM are not interchangeable."*

### 4.6 The lending anchor — CFPB / FFIEC HMDA aggregations

```
$ curl "https://ffiec.cfpb.gov/v2/data-browser-api/view/aggregations?years=2024&states=CA&actions_taken=1"
{"parameters":{"state":"CA","actions_taken":"1"},
 "aggregations":[{"count":511270,"sum":2.8958255E11,"actions_taken":"1"}],"servedFrom":"cache"}

$ curl "…?years=2024&states=CA&actions_taken=1&counties=06001"
{"parameters":{"state":"CA","county":"06001","actions_taken":"1"},
 "aggregations":[{"count":511270,"sum":2.8958255E11,"actions_taken":"1"}],"servedFrom":"cache"}   <-- IDENTICAL

$ curl "…?years=2024&counties=06001&actions_taken=1"
{"parameters":{"county":"06001","actions_taken":"1"},
 "aggregations":[{"count":19303,"sum":1.4353905E10,"actions_taken":"1"}],"servedFrom":"cache"}

=== all 58 CA counties, queried one at a time, 2024, actions_taken=1 ===
  SUM of the 58 county parts : 509,121 originations   $285.385 bn
  statewide (states=CA)      : 511,270 originations   $289.583 bn
  residual                   :  -2,149 originations   -$4.198 bn
  largest: 06037 95,267/$63.728 bn · 06065 47,348/$19.750 bn · 06073 46,847/$30.320 bn
  smallest: 06003 35/$12.9 m · 06091 49/$10.8 m · 06049 70/$12.1 m
```

> **T14 — a narrowing filter is silently discarded when a broader one is present.** `states=CA` **and**
> `counties=06001` together return the **statewide** aggregation — 511,270 / $289.583 bn — with HTTP 200,
> while echoing `"county":"06001"` back in `parameters` as though the filter had been applied. Alameda
> County alone is 19,303 / $14.354 bn: a **26× error that looks anchored**. Send exactly **one** geography
> parameter per call. And the parts do not reconcile: the 58 counties fall **2,149 originations and
> $4.198 bn short** of the state total, so a synthetic book seeded from county parts must carry the
> residual as an explicit *"county not reported"* line rather than distributing it.

### 4.7 The measurement — the app's own headline numbers, reproduced

Method, stated exactly: geodesic great-circle distance in miles from each tract's **2020 population-weighted
centre** (`CenPop2020_Mean_TR06.txt`) to the nearest **FDIC full-service physical office** (`SERVTYPE` 11
or 12, live `locations` index 2026-08-14, 5,384 points); a tract is *beyond* a standard when that distance
**exceeds** the standard's threshold. **Standard A** = 2 mi where the FFIEC flag is `U`, 5 mi where `M`,
10 mi where `R`. **Standard B** = 3 mi everywhere. Population is the 2020 Census tract count.

```
FFIEC CA tract rows: 9129     centroid rows: 9129
geoid mismatch ffiec vs centroids: 0
tracts where the FFIEC population field != CenPop2020 population: 0
FDIC CA offices: 5550   full-service physical (SERVTYPE 11,12): 5384

CA total tract population (2020): 39,538,223
BEYOND standard A (2/5/10 mi by FFIEC U/M/R flag): 1,149,470 people in 317 of 9,129 tracts
BEYOND standard B (uniform 3 mi):                  2,054,547 people in 595 of 9,129 tracts
DEFINITION-SENSITIVE tracts (status differs between A and B): 472, carrying 1,775,227 people
delta A - B = -905,077

COVER_CLASS            | tracts | population | % of pop
within both            |   8437 | 37,048,601 | 93.70%
beyond 3 mi only       |    375 |  1,340,152 |  3.39%
beyond 2/5/10 only     |     97 |    435,075 |  1.10%
beyond both            |    220 |    714,395 |  1.81%
TOTAL                  |   9129 | 39,538,223 |

nearest-branch distance, miles: median 0.71 · p90 2.12 · p99 11.56 · max 84.36
five most distant tracts: 06071010700 84.4 mi (3,731 people) · 06071025100 75.7 (2,038)
                          06111980000 65.7 (0) · 06093000100 58.6 (1,234) · 06025940000 44.6 (2,698)

income class | tracts | population | beyond A | beyond B
  unknown    |   209 |    455,203 |    17,955 |    51,059
  low        |   554 |  2,264,659 |    40,346 |    35,474
  moderate   |  2318 | 10,168,341 |   389,792 |   518,954
  middle     |  3148 | 13,924,336 |   433,693 |   796,769
  upper      |  2900 | 12,725,684 |   267,684 |   652,291

urban/rural | tracts | population | beyond A | beyond B
  U         |  6731 | 29,304,013 |   495,211 |    60,136
  M         |  2016 |  9,163,069 |   386,805 | 1,195,192
  R         |   382 |  1,071,141 |   267,454 |   799,219
```

The seven-year series behind the two sparklines — **the network moves, the population denominator is held
at 2020, so the movement is the estate's alone** (branch positions from SOD as of 30 June of each year):

```
year | SOD branch rows | geocoded 11/12 | beyond A (2/5/10) | tracts A | beyond B (3 mi) | tracts B | flips
2019 |  6734 |  6626 |   882,667 |   251 | 1,894,581 |   547 |  418
2020 |  6611 |  6514 |   915,205 |   257 | 1,907,936 |   551 |  422
2021 |  6267 |  6175 |   954,861 |   271 | 1,925,085 |   558 |  433
2022 |  6055 |  5970 |   990,793 |   280 | 1,955,662 |   567 |  441
2023 |  5768 |  5685 | 1,085,830 |   300 | 1,983,500 |   574 |  450
2024 |  5597 |  5519 | 1,111,867 |   306 | 2,008,199 |   582 |  458
2025 |  5491 |  5417 | 1,136,107 |   311 | 2,037,106 |   588 |  465
```

And the *other* definition axis — which points count as a service point — measured so the app can say
which choice actually matters:

```
full-service physical only (SERVTYPE 11,12) — 5,384 points
    beyond A: 1,149,470 in 317 tracts     beyond B: 2,054,547 in 595 tracts
every FDIC office incl. loan production / admin / trust — 5,550 points
    beyond A: 1,139,226 in 314 tracts     beyond B: 2,052,873 in 594 tracts
```

> **The finding this whole app exists to publish, now measured rather than asserted.** Moving from one
> defensible published standard to the other changes the California coverage gap by **905,077 people —
> 79 % of the smaller reading — while not one branch opens or closes.** Six years of real branch closures
> (1,243 branch records, −18.5 %) moved the same reading by **253,440**. **The choice of definition moves
> the number 3.6× more than six years of branch closures did.** By contrast, changing *which points count*
> — every FDIC office instead of full-service physical only — moves it by **10,244 (0.9 %)**. So the
> definition worth arguing about is the **distance standard**, and the app says so on its face.
>
> A second finding, honestly reported because it is not the expected one: **the California coverage gap is
> not primarily an LMI phenomenon.** Only 40,346 people in low-income tracts are beyond Standard A, against
> 433,693 in middle-income and 267,684 in upper-income tracts, and the gap concentrates in `M` (mixed) and
> `R` (rural) tracts. An app that assumed the answer would have shown the opposite; this one reports what
> the data says, and that is exactly the evidence a supervisor is entitled to.

### 4.8 CORS and on-prem posture, probed with an `Origin` header

| Host | GET `Access-Control-Allow-Origin` | OPTIONS preflight | On-prem bulk path | Verdict |
|---|---|---|---|---|
| `api.fdic.gov` | `*` | **204** with `*` | one page at `limit=10000` (CA) / offset paging (national) | ✅ browser-direct *and* ingestable |
| `tigerweb.geo.census.gov` | echoes Origin | **200 but no ACAO header** | `www2.census.gov` TIGER ZIPs, HTTP 200 | ✅ via ingest (simple GETs only in a browser) |
| `www2.census.gov` | **no ACAO header at all** | — | the file *is* the bulk path | ✅ build-time download only |
| `www.ffiec.gov` | **no ACAO header**, and a Cloudflare challenge on a default UA | — | the ZIP, with a browser UA (+ `Referer` for PDFs) | ⚠ build-time, by hand, checksummed (T2) |
| `ffiec.cfpb.gov` | — (build-time constants only) | — | the aggregates are constants once the book is generated | ✅ build-time only |

**Nothing in the shipped app calls any of these at runtime.** That is the on-prem boundary satisfied by
construction, not by promise.

---

## 5. Build steps

**Path: the React `<StrataApp config={AppLayout}>` path** — `@strata/core-map` registry widgets, a shared
`store`, declarative `connections`. Not the vanilla house pattern: this app's whole behaviour is
`DataSource` linking plus the trigger→action matrix, both of which are the React path's own machinery.

**Seed for every generated value: `20260818`.** Recorded here so the synthetic lanes reproduce exactly.

1. **Ingest the boundary set.** TIGER 2022 California tracts → EPSG:4326 GeoParquet (`/convert`). Assert
   **9,129** features and that the layer description reads *"January 1, 2022 vintage"* (T1).
2. **Ingest the income classification.** Download `CensusFlatFile2026.zip` by hand with a browser UA and
   record its SHA-256 (T2). Extract state `06`, **drop the 11 `tract='999999'` aggregate rows** (T3), and
   assert `SUM(population) == 39,538,223`. Join to the tracts on `GEOID` and **assert 0 orphans in either
   direction** (T4) — fail the build if not.
3. **Ingest the population-weighted centres** (`CenPop2020_Mean_TR06.txt`, 9,129 rows) and assert the
   population field matches the FFIEC one on every tract (it does — 0 mismatches).
4. **Ingest the estate.** `api.fdic.gov/banks/locations?filters=STALP:CA&limit=10000` (T7, T8). Keep
   `SERVTYPE` **numeric** as the class field and `SERVTYPE_DESC` only as an alias (T9). Record the index
   name `locations_20260814090007` as the estate vintage.
5. **Compute the distances at build time** with `@strata/processing` `nearest`, geodesic, **converting
   miles to kilometres explicitly** (2 mi = 3.21869 km · 3 mi = 4.82803 km · 5 mi = 8.04672 km ·
   10 mi = 16.09344 km). Write real fields onto the tract layer, so every claim is inspectable in a CSV
   export: `NEAR_MI_FS`, `NEAR_MI_ALL`, `STD_A_MI`, `BEYOND_A`, `BEYOND_B`, `COVER_CLASS`, plus
   `POP2020`, `INC_LEVEL`, `INC_LABEL`, `TRACT_MFI_PCT`, `URM_FLAG`, `MSA_CODE`, `DU_FLAG`,
   `COUNTY_NAME`. Assert the §4.7 totals reproduce exactly.
6. **Generate the synthetic lanes, labelled.** (a) `assessment_area` — one polygon built as a **whole-tract
   selection** over named counties (whole geographies, as the rule requires), `AA_NAME`, `AA_ADOPTED`;
   (b) `SYN_ORIG_CNT` / `SYN_ORIG_AMT` on the tract layer, apportioned from the §4.6 **per-county published
   totals** in proportion to `POP2020`, with the **2,149-origination / $4.198 bn residual carried as an
   explicit "county not reported" row** (T14), never distributed. Both carry a persistent on-screen label.
7. **Create the empty ATM lane.** `atms` ships as a real, visible, **empty** layer whose title and popup
   carry the §4.5 citation (T13). Do not omit it — an omitted layer reads as an oversight; an empty one
   labelled with its probe reads as a finding.
8. **Author the symbology as genuine ESRI `drawingInfo`** — a `uniqueValue` renderer on `COVER_CLASS` with
   the four classes of §2.4: `esriSFS` solid fills at **alpha 40/255**, `beyond both` with a solid
   `esriSLS` outline and the two definition-sensitive classes with a **dashed** `esriSLS` outline
   (the compiler renders dashed outlines genuinely and would flatten a hatch fill to solid — §2.4).
   `within both` gets **no fill** and a `#6E7A87` hairline. Branches are `esriSMSCircle` — never
   `esriSMSPath`.
9. **Author the tract popup as genuine ESRI `popupInfo`.** It must print, for the clicked tract: the tract
   and county; population with its denominator; income class **with the FFIEC 2026 thresholds named**;
   the U/M/R flag **with the note that `M` is *mixed*, not *suburban*, and that mapping it to 5 miles is
   this app's assumption** (T6); the measured straight-line distance to the nearest branch; **both**
   standards and the verdict under each; and the line *"No regulatory distance standard exists. This is a
   straight-line distance, not a drive time."*
10. **Compose the `AppLayout`** exactly as §2.3, wire the ten `connections` of §2.5, apply the `ThemeSpec`
    of §2.4 with `theme-switch` `initial` matching `theme.mode`.
11. **Wire the export.** `@strata/export` `exportPDF` for the composed sheet — it **must** carry the
    definition-in-force card, both readings, the vintages and the straight-line label — and
    `exportLayerData` CSV from the foot list.
12. **Run the gate** — §6, then the three suites and a real browser drive.

---

## 6. Verify the app

Everything below is a pass/fail check with a number attached, so a reviewer never has to take a screenshot's
word for it.

**The argument is visible and load-bearing**
1. The definition-in-force card is on screen at **first paint**, without scrolling, without opening
   anything — and it names all six choices (standard A, standard B, income thresholds, boundary vintage,
   service-point definition, straight-line distance).
2. Every numeral in the stat strip carries a caption naming the definition that produced it. Cover the
   captions and the app is broken by design.
3. The two readings are **side by side** and read at the same extent: pan the map and *both* change.
4. The definition-sensitivity figure is present and equals **1,775,227 / 472 of 9,129** at full extent.

**The honesty surfaces**
5. The notice bar states that no regulatory distance standard exists and that every ring is a straight-line
   buffer — and it is a **persistent notice bar**, never the status line.
6. Every export (PDF and CSV) repeats the straight-line label, both readings, and the vintages. Open the
   PDF and check, do not assume.
7. Every filtered count keeps its denominator (`375 of 9,129`), and every active filter is a labelled chip
   with an `×` plus **Clear all**.
8. The `atms` layer is present, **empty**, and captioned with its probe. The word *underserved* never
   appears without the definition that produced it.
9. The synthetic lanes carry a persistent on-screen label; neither appears in any stat-strip numeral.
10. Nothing is reported at individual record level — the finest grain anywhere on screen or in an export is
    a census tract.

**The loop**
11. `extentChange` recomputes all three KPIs (connections 1–3) — zoom to Los Angeles County and the numbers
    change; the captions do not.
12. Legend click hides a class, shift-click isolates, `Esc` clears — applied as a real
    `definitionExpression`, so a hidden class is not selectable through the map.
13. A bar click in `cov-chart` filters both the map and the foot list.
14. A row click flies to **that tract**, flashes it and opens its popup; **clicking it again releases** —
    highlight cleared, popup closed.
15. A definition chip change pushes `?where=…`; reloading that URL reproduces the same reading.
16. Keyboard: `L` layers · `B` basemap · `G` legend · `F` fit · `Esc` unwinds one thing at a time, in
    the house order — an open **popup** first, then the open **drawer**, then the app's own chain
    (selection → isolation → hidden classes → chips → extent). Panel resize grips — the app's panels and
    the map controls' Layers / Basemap drawer (260–520 px) — take `←`/`→` with `Shift` for a larger step.

**The build assertions (fail the build, not the review)**
17. Tract count **9,129**; FFIEC↔TIGER join orphans **0 both directions**; `SUM(POP2020) = 39,538,223`.
18. The §4.7 table reproduces exactly: 1,149,470 / 317 · 2,054,547 / 595 · 472 / 1,775,227 · and the four
    `COVER_CLASS` rows.
19. No `SERVTYPE_DESC` string appears in any renderer, filter or `GROUP BY` (T9).
20. The app makes **no network call to a public host at runtime** — check the network panel on a cold load;
    an empty third-party request list is the on-prem boundary, verified.

**Theme**
21. Both modes measured, not eyeballed: the §2.4 text table re-computed, every row ≥ 4.5:1.
22. Switching light↔dark swaps the basemap to its pair (`osm` ↔ `osm-dark` under *Follow the theme*,
    on from first paint); `"none"` (the on-prem row) belongs to neither theme, so a flip never swaps it.

The general build gate applies on top of this: [`building-apps.md`](../../../../strata/docs/guide/building-apps.md) §7.

---

## 7. Harvest — gaps to carry into `strata/docs/troubleshooting.md`

1. **Non-solid ESRI fill styles are flattened to solid, and the warning is easy to miss.**
   `styleCompiler.ts` renders any `esriSFS` `style` that is not `solid` as a solid fill and pushes a
   warning (`fill style '…' not fully supported; rendered as solid`), while a **dashed `esriSLS` outline
   *is* compiled** (`line-dasharray [2,2]`). Any recipe that reaches for a hatch to encode a second
   dimension — *uncertain*, *definition-sensitive*, *not mapped* — silently loses it and the two classes
   become indistinguishable. **Trap entry + the workaround (put the second channel in the outline).**
   Candidate follow-up: a real `fill-pattern` path for the four common ESRI hatch styles.
2. **A "definition-in-force" block is a missing primitive.** Several recipes need a text block that
   *reflects the reading currently in force* — the active `where`, the source vintages, the chosen
   thresholds — and there is no widget for it: `text` is static, `feature-info` tracks a feature, and
   `filter` shows only its own criteria. Here it is met by a static `text` plus per-numeral captions.
   **Harvest candidate:** a `reading-note` widget bound to a source, rendering its active definition. It
   would serve every recipe that must caption a number with the choices behind it.
3. **`buttonClick` is declared but not emitted, and recipes keep reaching for it.** The manifest is honest
   about it, but the natural wiring for an export button is `buttonClick → export`, and a design that
   assumes it is invalid. Worth a named troubleshooting entry with the two shipped alternatives
   (`data-actions`, or a host-level `onClick`).
4. **Distance units cross a boundary silently.** `@strata/processing` takes **kilometres**; every published
   coverage standard in this domain is in **miles**. Nothing in the type system catches the slip, and the
   result is a plausible map with a wrong headline. **Trap entry: convert explicitly at the call site and
   assert one known distance.**
5. **A public API that silently drops a narrowing filter.** Two independent instances now, on the same
   host family: an unsupported `variables=` parameter ignored with HTTP 200, and `states=` overriding
   `counties=` while echoing the county back (T14). Generalise it into the reading-traps section:
   **never trust a filter you have not proved narrowed the result** — assert the count changed.
6. **A federal source behind a bot challenge.** `www.ffiec.gov` answers a default `curl` with
   `Cf-Mitigated: challenge` and a 244 KB *CAPTCHA Error* page carrying HTTP **403** (T2), and PDFs on the
   same host additionally require a `Referer`. A pipeline that maps 403 → "not published" will drop a
   mandatory substrate without failing. Pairs with the existing network-blocked-source traps.
7. **A file that is not one row per key, without saying so.** The FFIEC census file mixes tract rows and
   county-aggregate rows in one table (T3); summing it over-counts California by 176,883 people, silently.
   Generalise: **assert a published control total before aggregating any flat file.**

---

## 8. Sources

**The obligations**
- 12 CFR 25.41 (assessment-area delineation) and 12 CFR 25.24(d) (the service test), as printed in the
  **2023 CFR annual edition**, `govinfo` `CFR-2023-title12-vol1`, full section text — read 2026-08-18.
- 12 CFR 228.12 income-class definitions (low <50 %, moderate 50–<80 %, middle 80–<120 %, upper ≥120 % of
  area median family income), Cornell LII.
- **Section 42 of the FDI Act, 12 U.S.C. 1831r-1** (90-day branch-closing notice) and the OCC
  *Comptroller's Licensing Manual — Branch Closings*, **February 2023** (the notice must carry "a detailed
  statement of the reasons for closing the branch" and "statistical or other information that supports the
  reasons"; a branch downgraded to an ATM is a notifiable closing).
- Interagency *Joint Policy Statement on Branch Closing Notices and Policies*, **64 FR 34844**,
  29 June 1999.
- **OCC Bulletin 2025-18** (July 2025 proposal to rescind the 2023 rule) · **OCC Bulletin 2026-35** and the
  companion FDIC FIL (the joint OCC/FDIC NPRM issued **31 July 2026**, comments close **13 October 2026**;
  the Federal Reserve did not join) · *Texas Bankers Association v. OCC*, preliminary injunction
  **29 March 2024**.

**The data**
- **FFIEC Census flat file, 2026 processing year** — `https://www.ffiec.gov/hmda/census/2026/CensusFlatFile2026.zip`
  (redirects to `/sites/default/files/data/cra/flat-files/`), 95,033,841 bytes; release documentation
  `cen2026_09JULY26.pdf` (*"release dated 07/09/2026"*, 87,276 records, 2020 DHC + 2016–2020 ACS 5-year,
  OMB Bulletin 23-01). Data dictionary: `https://www.ffiec.gov/data/census/data-dictionary`. Public domain.
- **FFIEC CRA distressed / underserved criteria and methodology** — `https://www.ffiec.gov/data/cra/distressed`.
- **US Census Bureau TIGERweb**, `tigerWMS_ACS2022/MapServer/6` (tracts) and `/78` (counties), *January 1,
  2022 vintage*; bulk `https://www2.census.gov/geo/tiger/TIGER2022/`. Public domain.
- **US Census Bureau 2020 Centers of Population, census tracts** —
  `https://www2.census.gov/geo/docs/reference/cenpop2020/tract/CenPop2020_Mean_TR06.txt`. Public domain.
- **FDIC BankFind locations** — `https://api.fdic.gov/banks/locations` (index `locations_20260814090007`,
  created 2026-08-14). Note `banks.data.fdic.gov` now 301s here. Public domain.
- **FDIC Summary of Deposits** — `https://api.fdic.gov/banks/sod`, annual as of 30 June, 2019–2025.
  Public domain.
- **CFPB / FFIEC HMDA data browser aggregations** — `https://ffiec.cfpb.gov/v2/data-browser-api/view/aggregations`,
  filing year 2024. Public domain.
- Shared data record, with the literal probe output for the California substrate this recipe consumes:
  `.private/data_sources/data_sources_ca.md` and `.private/data_sources/data_sources_national.md`.

**The market, page-verified August 2026** (read for §1; listed so a reader can check the claims)
- GeoDataVision (`geodatavision.com`) — assessment-area and branch-closing analysis reports, on a stated
  "5 minutes driving time or 3 miles distance" convention.
- Kadince (`kadince.com`) · RiskExec / Asurity (`riskexec.com`) · Ncontracts — CRA/HMDA management,
  geocoding and assessment-area validation; their "gaps" are gaps in the bank's *activity*.
- Maptitude / Caliper — bundled FFIEC tract demographics and drive-time ring analysis; desktop, analyst-
  operated, standard unrecorded on the page.
- Bancography Plan — branch-closure runoff analysis, denominated in the institution's **own accounts**.
- Kalibrate · Buxton (now within Audiense) · Placer.ai — growth-side location analytics, no CRA surface.
- **Fed Communities *Banking Deserts Dashboard*** (with the Federal Reserve Banks of Philadelphia and
  Cleveland), last updated 3 November 2025 — the 2/5/10-mile urban/suburban/rural definition measured from
  population-weighted tract centroids; branch layer is the **licensed** S&P Global Market Intelligence SNL
  data set, which is why a bank cannot reproduce it inside its own perimeter.
- FDIC *National Survey of Unbanked and Underbanked Households*, 2023 wave (4.2 % unbanked, 14.2 %
  underbanked); 2025 wave unpublished as of this read.
- Verified **non-benchmarks** (checked, and carrying no inclusion or coverage surface at all): Climate X ·
  XDI · Jupiter Intelligence · Moody's/RMS · HazardHub (Guidewire) · ZestyAI.
