# Recipe — Catchment & Market-Share Analyzer (Marketing)

> **v2 rebuild.** §1 + §1.1 written MK.17 (2026-10-29), after v1 was archived (104 files / 4,141,822 B,
> size-verified; see `VERSIONS.md`); §2–§8 written MK.18 (2026-11-01) with every source re-probed. The recipe
> is self-contained: it builds with only `strata/`, `recipes/`, `WebMaps/`, `.claude/` and
> `.private/data_sources/data_sources_*.md`. Market US-California (Long Beach–Torrance) · English only ·
> read-only · house vanilla pattern · port 8132.

**Template:** `open-design` — "ratio-bench" (protected silhouette).

**Published brief** (category "Marketing"): "Trade areas, penetration and share by area against
competitors".

---

## 1. Study — the business, the decision, the number only this app gives

### 1.0 The one business question

*"For our stores in one market, what share do we hold under each defensible way of counting the
competition and drawing the trade area — and how much of the gap between the figures is the denominator
rather than the market — so the board pack carries one number with its derivation?"*

In the buyer's words: *"Finance says 18 %, marketing says 30 % — which is right, and where are we losing the
difference?"* The gap is rarely a data-quality problem. It is two people dividing by two different
denominators, and neither writing the denominator down.

### 1.1 The decision it drives, and who makes it

**The decision:** *which share definition goes in the board pack, stated* — the competitor register (who
counts), the category boundary (what we sell) and the trade-area method (where) — and, once the client's
sales book is loaded, which stores' captured share is defended and which is conceded.

**Who makes it:** the **head of marketing insights or VP of strategy** at a California multi-unit chain —
grocery first, then quick-service restaurants and fuel/convenience — whose network is being reshaped:
closures, infill openings, remodel-or-close reviews, or a franchise-development team asked for
sales-transfer evidence. The finance planning analyst who challenges the share figure in the same meeting
is the second reader; the derivation sheet is written for that challenge.

**What it costs to get wrong:** a cited cost of a wrong share figure was not found. The proxies are the
closure and opening programmes these chains are running now — each a decision taken on a share or
trade-area reading — and the register swing in §1.5, measured on one box before any analysis runs.

### 1.2 How the market does this today — benchmarks read 2026-10-29

Each was opened and read on the date above unless marked [S] (search result only); quotes are the vendor's
or author's own. Two (the Esri Huff explainer and the Overture places guide) were re-opened a second time
and matched.

| Product / source | How it frames trade area and share (as read) | Its denominator | Source (page date) |
|---|---|---|---|
| **Esri ArcGIS Business Analyst — data-driven and customer-derived trade areas** | Threshold rings, threshold drive times and customer-derived areas; the radii field sets "what percent of customers this area should encompass"; customer-derived trade areas are created "around stores based on the number of customers or volume attribute of each customer" (simple, amoeba, detailed, threshold) | the customer file the analyst brings | doc.esri.com … generate-data-driven-trade-areas · customer-derived-trade-areas (no date) |
| **Esri — Huff model** (tool + explainer) | "Attractiveness is expressed as one number that combines all the factors that make a center attractive"; "When using the Huff Model tool without calibration, the default exponent values are arbitrarily set at 1 and 1.5"; "Calibration requires an existing store or facility layer, a customer layer, and a layer defining potential sales"; output = "the probability of sales" | competitor layer + analyst-supplied attractiveness | doc.esri.com … huff-model · understanding-huff-model (no date) |
| **Esri — Retail MarketPlace methodology** (leakage/surplus) | "Leakage in an area represents a condition where a market's supply is less than the demand"; supply from one licensed business database; its sources "can diverge by industry … The differences are magnified for lower levels of geography" | one licensed business register | content.esri.com … us_retail_marketplace_2017.pdf (June 2017) |
| **Placer.ai — trade areas** | "True Trade Area displays the dispersement of visitors' home or work locations based on the actual volume of visitation"; drive-time and walk-time options; "the entire population within the trade area (Potential Market)" vs a visit-weighted Captured Market | its own visit panel | connect.placer.ai/use-cases/trade-areas (no date); a Market Share report [S] only |
| **Circana — CPG dictionary, category share** | "Category share measures the proportion of sales attributed to a category within a larger market"; "Divide category sales by total market sales and multiply by 100" — the market itself is never defined on the page | "total market sales" (its own panel) | circana.com/liquid-data-go/cpg-dictionary/category-share (© 2026). NielsenIQ "fair share of geography" page HTTP 500 [S] |
| **Buxton (now under Audiense) — location strategies** | "a clear view of surrounding customers, competitors, and trade area dynamics"; warns of "Oversaturating markets or cannibalizing nearby locations"; "Unlock market share opportunities using customer analytics" | its own customer and POI data | audiense.com/solutions/location-strategies-and-store-performance (buxtonco.com 301 → here; © 2026) |
| **Kalibrate — a California fuel & convenience market study** | one operator "dominates both store share and c-store market share" across "more than 890 open fuel sites" from its own survey — two share metrics, one register | its own site survey | kalibrate.com/insights/blog/san-diego-fuel-and-convenience-market-study (2026-07-15) |
| **Unacast — competitive intelligence** | "Measure your market share and regional dominance over time" — the competitor set is not defined on the page | its own panel / POI set | unacast.com/solutions/business-competitive-intelligence (no date) |
| **Overture Maps — places guide** | "Its primary source is Meta, which contributes the large majority of place records"; "Places is known to contain duplicates, a high junk rate, and low property completeness"; "Treat the score as a relative filtering tool rather than a precise probability" | — (a register) | docs.overturemaps.org/guides/places (updated 2026-10-21, release 2026-10-21.0) |
| **OSM vs Overture, restaurants (independent comparison)** | "Overall, Overture contains more restaurants than OSM"; "Quantity is not necessarily better than quality" — in a 100-record check against a commercial map, 72 OSM entries found vs 60 Overture | — | surprisedatespot.com/blog/comparing-overture-osm-restaurants (2024-10-21) |
| **A POI vendor's own OSM comparison** (vendor benchmarking itself) | OSM "26% coverage" of one discount chain's stores in one city vs the vendor's 100 %; "This remains a single-brand, single-market study" | — | vendor blog (2022-07-13, updated 2026-07-20) — cited, not adopted |

Advan, CARTO, StreetLight and Alteryx were search results only and are not cited as read.

**What the benchmarks teach the design.**

1. **Every product computes share on one register — its own.** None of the pages read shows a share under
   a rival's register beside its own (absence of evidence on the pages read, not proof). The nearest is
   Placer's potential-vs-captured switch: one register, two denominators. Here the register is the
   navigation and the spread between registers is the protagonist.
2. **The incumbent concedes the divergence in writing** — Esri's own methodology says supply sources
   "diverge by industry", more so at small geography. The app shows that divergence on one box rather
   than averaging it away.
3. **Huff is a calibrated model, in the incumbent's own words** — attractiveness is one analyst-supplied
   number, uncalibrated exponents are "arbitrarily set", calibration needs a customer layer and potential
   sales. The app holds none of these for a competitor, so it runs **no Huff**, and says why in About.
4. **Customer-derived trade areas need the customer file** (Esri, Placer). Without the client's book the
   app draws only the methods that need no customer data and greys captured share — the honest form of
   Placer's potential vs captured.
5. **The share formula never names its market** (Circana: "total market sales"). The derivation sheet
   names it: register, filter, category boundary, trade-area method, vintage.
6. **Open registers have known faults** — Overture "duplicates, a high junk rate"; OSM under-covers some
   chains (a vendor-run, single-market study). Neither is "right"; that is why both are printed, with
   Overture's confidence used only as a stated relative filter.

### 1.3 The standards it answers — read 2026-10-29

- **2023 Merger Guidelines** (US DOJ / FTC, issued 2023-12-18, §4.3–§4.4, read): "defining a market
  necessarily requires including some substitutes and excluding others … There can be many places to draw
  that line and properly define a relevant market"; market definition "does not always lead to a single
  relevant market"; a grocery store is the Guidelines' own example of a **one-stop shop**, where "a relevant
  market may consist of only one-stop shops, even if there is significant competition from specialty
  shops; or it may include both"; shares on a market "broader than needed" understate significance;
  "multiple metrics may be informative." *Consequence:* the regulator's own text says a share has more
  than one defensible denominator — the app's thesis, stated by the standard. The category row (what we
  sell) is a **stated market definition**, and "supermarkets only vs all grocery" is a named bench option,
  never silent. Spoken as practice, never as an antitrust analysis. (The December 2024 district-court
  opinion in the FTC's grocery-merger case was not opened — 403 — and is not cited.)
- **NAICS 2022, code 445110** (US Census Bureau classification, read via a mirror citing NAICS 2022;
  census.gov 403): "Supermarkets and Other Grocery Retailers (except Convenience Retailers)" — "primarily
  engaged in retailing a general line of food, such as canned and frozen foods; fresh fruits and
  vegetables; and fresh and prepared meats, fish, and poultry." *Consequence:* neither open register is
  NAICS-coded; the derivation states which side of the NAICS line each register's filter falls (a stated
  crosswalk, checked at MK.18), never a NAICS count.
- **Trade-area convention** (practice, as documented by the incumbent, §1.2): rings, drive-time,
  threshold and customer-derived areas, and Huff only when calibrated. *Consequence:* each trade area
  shown is one of these named methods with its parameters; customer-derived waits for the client's file.
- **Census statistical geography** (tract, with the vintage of the household counts) — the demand unit and
  the join key, as the sibling apps state it.
- **CCPA as amended by the CPRA** (California Attorney General's CCPA page, updated 2026-08-28, read for
  the sibling apps on 2026-10-29): personal information "could reasonably be linked with you or your
  household" and "does not include publicly available information." *Consequence:* public registers are
  public; a client's **sales book or loyalty file is personal information** — loaded locally, drawn only
  as tract aggregates with "< 5" suppression, never sent anywhere. Spoken, never claimed as compliance.

### 1.4 Honest scope

- **Not of record.** An analytics view over open registers and, optionally, the client's own sales book —
  **not audited market measurement, not a syndicated share or Fair Share Index of record, not a forecast,
  not a site recommendation.** Footer and every export: *"Draft for the board pack — not audited market
  measurement."*
- **The write rule (answered).** There is no write path and none is needed: the bench choices, the chosen
  "ours" and the followed view are **local — not shared** (plus a URL deep link); the output is a
  derivation sheet (CSV + one-page PDF) and the web-map spec. Nothing changes a source another user reads.
- **Who counts — two commercial-OK registers, named.** The competitor registers are **OpenStreetMap**
  (Overpass, ODbL 1.0, current to the minute; its `timestamp_osm_base` is the vintage) and **Overture Maps
  places** (release 2026-10-21.0; per-row source licences CDLA-Permissive-2.0 / CC0 / Apache in the box).
  The v1 readings built on the Cal OES SafeGraph 2020 slices (NAICS `445110` / `4451` / `722511` / `722` /
  `4471`) carry a **non-commercial** licence and are **not carried** into a sales demo (sector ruling,
  2026-10-29). The Cal OES Big Box Grocery and CEC fuel-station layers carry a "Public Use … emergency
  management operations" statement, not an open licence — MK.18 decides whether they appear at all, and
  if so as labelled anchors, never as a denominator.
- **"Ours" is a labelled stand-in.** With no client file, "ours" is a **public brand playing the client**
  (one grocery banner, keyed on its OSM `brand:wikidata` and its Overture brand), labelled **"stand-in"**
  on the layer, the legend, every figure and every export. Any brand can be set as ours. No synthetic
  outlets.
- **Penetration and captured share need the client's sales book.** Without it the app reports
  **position** (outlet share, households nearer to us) and greys captured share and fair-share gap with the
  reason: *"needs your sales file."* The sales book loads from a local file, is drawn only as tract
  aggregates with cells under 5 shown as "< 5", and is **never sent** to a geocoder, router or tile host:
  *"Your file stays on this machine — nothing you load is sent anywhere."*
- **Trade areas are named methods, not a model.** Ring (radius), drive-time (engine named, precomputed),
  nearest-outlet ("closer to us") and jurisdiction — each named on screen with the one thing it ignores.
  **No Huff / gravity model** (its attractiveness term and exponents would have to be invented or
  calibrated on data the app does not hold). **No footfall**: no register used here carries a visit
  count, and none is inferred. **Dollar demand** only as households × a cited BLS Consumer Expenditure
  multiplier (series id + year), labelled an assumption.
- **Demand base, licence stated.** Households per tract come either from the Cal OES-republished enriched
  tracts (current-year estimate fields, licence field blank — labelled so, as the whitespace app does) or
  from the public-domain 2020 Census counts; MK.18 picks one and states it.
- **Never silently truncated.** Every register is paged past its service cap and its count asserted; a
  truncated denominator inflates the share. A failed runtime fetch keeps the last good register with the
  fetch time degraded on screen.
- **Market: US-California, Long Beach–Torrance** (bbox `33.74,-118.30 → 33.92,-118.05`). The market is
  where the data is verifiable, not necessarily where the buyer is: the box is the one v1 verified and the
  sector re-probed twice (2026-10-28, 2026-10-29), with the stand-in present in both registers.
- **English only.** v1 carried English/Arabic layer pairs and a Saudi binding beside California; a
  second-language and second-market audience is an **out-of-scope finding**, not carried.

### 1.5 The new number — the demo story's "aha"

> **"The same grocery chain holds 7.9 % or 2.9 % of the grocery outlets in Long Beach–Torrance — 2.7×,
> set by the register alone, before any trade area is drawn."**

Measured (sector probe, 2026-10-29 ~07:00Z; re-run at MK.18 for §4.6): OSM `shop=supermarket` in the box
**114** outlets, of which the stand-in **9** (all `brand:wikidata` Q7941609) = **7.9 %**; Overture
`grocery_store` (not closed) **344**, of which the stand-in **10** = **2.9 %**. The registers disagree on
the competition **and on us** — 9 stores in one, 10 in the other — so the numerator is a register choice
too. v1 told the same story at 3.8× (8.0 % → 2.1 %), but its two widest denominators were the
non-commercial SafeGraph slices; **2.7× is what survives on registers a customer may use commercially.**
The trade-area axis widens or narrows the spread again; MK.18 computes the full readings grid (register ×
trade area) and the statement's final figures from data, literally.

Why only this app gives it: each benchmark sells a single denominator and cannot print the figure
under a rival's without undercutting its own product, and the regulator's own guidelines say a share
has more than one defensible market definition (§1.3). This app has no register to defend, so it
prints every reading and the spread between them, with the derivation the finance analyst will ask for.

> **Restated at MK.18 (2026-11-01, §4.6).** The box-wide figures hold exactly on the 2026-11-01 extracts —
> OSM 9 of 114 = 7.9 %, Overture 10 of 344 = 2.9 %, 2.7× (Overture's tenth Vons is a store named "Vons Santa
> Fe Springs Ca", folded into the brand by the §2.6 rule). Inside the default trade area the demo moment is
> sharper and the numerator holds still: **OSM · 3 mi 9 of 84 = 10.7 % → Overture · 3 mi 9 of 191 = 4.7 % (2.3×)**,
> and across the 18 grocery readings that do not select on us the band runs **2.8 % → 14.3 % = 5.2×**. The
> three "closer to us" readings (66.7–77.8 %) are self-selecting and kept out of every headline ratio.

### 1.6 What v1 got right, what it got wrong, what changes

**v1 (2026-08-06, last touched 2026-10-14)** was a vanilla page (`index.html` + a pure domain module + a
presentation module) with vendored standard map controls, built for one California box plus a Saudi
binding.

**Kept — it got these right:**
- **The thesis and the silhouette:** the share **fraction itself is the interface** — a live numerator
  over a live denominator, the choices that build it on a bench above (what we sell · who counts · where)
  and the **spread of every other defensible reading** as a band beneath. Protected; re-implemented, not
  redesigned.
- **The signature loop:** hover a spread tick to preview, click to adopt everywhere (map, fraction, brand
  table, derivation, URL), ← / → to step through readings in share order.
- **"Set as ours"** on any brand-table row — the gesture that makes it a tool rather than a demo — and the
  brand table's **same-ground column** (each brand's count under the other register).
- **The legend as a control surface** (row toggles a layer, band isolates, Esc restores) and
  **"follow the map view"** demand figures labelled *in view*, which never change the reading.
- **The printed derivation**, the **"closer to us" caution** (a self-selecting catchment flatters us),
  the **phantom-chain guard** (nameless outlets never share a brand key), the **paging guard** (a capped
  page silently inflates a share), **Huff absent by design** and visit columns blocklisted.
- **A pure domain module** imported unchanged by the page and the suites; v1's 114 + 104 assertions and its
  23-behaviour table seed the three suites.

**Got wrong — not carried:**
- **Two of the four grocery readings** (and the widest restaurant and fuel readings) were the **SafeGraph
  2020 slices, licensed non-commercial only** — the 3.8× headline rested on them. → OSM + Overture, 2.7×.
- **OpenFreeMap** styles in the presentation module (deny-listed). → the standard keyless catalog, OSM
  first, the theme-following pair.
- **English/Arabic pairs and the Saudi binding.** → English, California.
- **The working copy had no server, no tests, no README**; they lived only in the old project. → house
  pattern: own server on 8132, offline · live · browser suites, conformance, `check-drift`.
- **"Ours" shown as a default guess, not labelled a stand-in**; no customer-data line, no "not audited"
  footer, no "draft for the board pack" export title. → the sector's denominator, customer-data, stand-in
  and not-of-record lines on screen and in exports.
- **"Analyse this view" re-ran Overpass live** for any viewport; Overpass answered 502 in 3 of 9 calls at
  the sector re-probe. → build-time register extracts with their vintages; a runtime refresh, if kept, is
  last-good with the fetch time.
- **Emergency-management-use layers** (Big Box, CEC fuel) sat beside open registers as equals. → decided
  at MK.18; never a denominator.

**What changes for the private buyer:** the same argument, made on data the buyer may use commercially,
with "ours" honestly labelled until their own file replaces it, and an export titled for the meeting it
goes to.

### 1.7 Demo path (three moments, for §6)

1. **Orient** — Long Beach–Torrance, grocery: the stand-in's stores and the competitive set on the map,
   the bench reading *OSM · ring*, the fraction card, the trade area drawn with its method chip.
2. **The aha** — switch the register chip OSM → Overture (or sweep the spread band with ← / →): the
   fraction moves 7.9 % → 2.9 % and the numerator moves with it (9 → 10); the band shows every other
   reading.
3. **The export** — the derivation sheet for the adopted reading: share as a fraction with its named
   register, filter, method and vintage, plus the spread — CSV + one-page PDF, *"draft for the board pack."*

## 1.1 Sibling collisions — what each neighbour owns, and what that forbids here

The category's **competitor-and-whitespace app** asks *where* to open: it ranks pockets of households
beyond a stated reach of every outlet, numbered, with a pin-to-compare tray, and shows whether a pocket
survives a register change only as a badge on its card. This app asks *how much*: it ranks **no ground**,
has **no rank numerals, no pockets and no pin tray**, and its unit is our own trade area, not a pocket of
tracts. The register becomes the navigation only here.

The category's **sales-territory app** assigns accounts to reps in two synced panes (current and
proposed) and balances them on a named metric in a strip. This app's areas are **trade areas of customers
around stores**, not assignments of accounts to people: **no reps, no balance metric, no current|proposed
panes, no move log**.

A **real-estate tenant-mix app** reads which tenant category is missing around one shopping centre and
draws its catchment **once**, with one stated definition. The comparison of catchment definitions, the
live share fraction and the spread band are reserved to this app; it carries no missing-tenant read.

A **health facility-capacity app** draws catchments around facilities to weigh capacity against need.
This app measures commercial share; no capacity, no need score.

A **real-estate site-selection app** ranks candidate sites on weighted criteria. This app has **no
weights, no candidate sites and never says "best site"**; its numbers are fractions with denominators.

A **telecom coverage-gap app** owns a two-classification gap matrix as its protagonist. This app has no
cross-tab of gap classes; its bench is a set of denominator choices, not a matrix.

**Verdict (Step 3a):** the rebuild holds and nothing invalidates it; no shared write is needed. Design
consequences for MK.18: (1) the grocery register row becomes **OSM · Overture** (plus labelled anchors
only if MK.18 keeps them), and restaurants and fuel need their Overture counts probed before they stay on
the "what we sell" row; (2) the headline is **2.7×** on commercial-OK registers, with the numerator moving
too (9 vs 10); (3) registers are build-time extracts with vintages, last-good on any runtime refresh;
(4) "ours" is a labelled stand-in, captured share and gap greyed without the client's file; (5) the demand
base and its licence are picked and stated; (6) the standard keyless basemap catalog replaces OpenFreeMap.

---

---

## 2. UI design spec

`Template: open-design` — **"ratio-bench"** (protected silhouette). Family: **bench / instrument** — the
share fraction itself is the interface: a live numerator over a live denominator, the choices that build it
on a two-row bench above, and the **spread of every other defensible reading** as a band beneath. Light
"counter document" theme by default (the artefact is a fraction with a printed derivation that leaves as a
CSV or a PDF in a white board pack); dark stays first-class through the theme switch.

**The signature loop.** Pick **what we sell** (Grocery · Quick-service · Fuel) → **who counts** (a register
chip: OSM · Overture · Overture ≥ 0.7) → **where** (a trade-area chip: 3 mi · 5 mi · 10 min · 15 min ·
Closer to us · City · Whole box) → the **fraction card** reads *ours of all = share*, each part with its
denominator chip, and the **spread band** draws one tick per defensible reading of the same category →
**hover a tick to preview it, click to adopt it** (map, fraction, brand table, derivation and URL all
follow), **← / →** step through the readings in share order → **Export ▾** the derivation sheet of the
adopted reading, titled *"Draft for the board pack — not audited market measurement"*.

**The three demo moments this must make possible.**
1. *Orient* — the app opens on **Long Beach–Torrance, Grocery, OSM · 3 mi**: the stand-in's 9 stores in
   teal (badged **stand-in**), the 105 other supermarkets in slate, 200 tracts inside the 3-mile trade area
   shaded by who is nearer, and the card *"9 of 84 = 10.7 % · OSM shop=supermarket · as of
   2026-11-01T07:16:39Z · 3 mi straight-line ring · 298,231 households (Esri 2023 estimate via Cal OES)"*.
2. *The number only this app gives* — click the register chip **OSM → Overture**: the denominator jumps
   **84 → 191** while the numerator stays 9, and the card reads **4.7 %** (*"same stores, same ring — 2.3×,
   set by the register alone"*); the spread band shows all 21 grocery readings, and the line under it reads
   **"18 readings that do not select on us: 2.8 % (Overture · 15 min) → 14.3 % (OSM · City) — 5.2×; 3
   'closer to us' readings 66.7–77.8 % are self-selecting and shown hatched."** Sweep the band with ← / →.
3. *The export* — **Export ▾** → derivation CSV + one-page PDF for the adopted reading: the fraction, its
   register, filter, vintage, trade-area method and parameters, the household base and its licence line,
   the brand roll-up rule, and every other reading in the band — *"Draft for the board pack — not audited
   market measurement"*, *"stand-in: Vons (public brand playing 'ours')"*.

### 2.0 The boundaries — rules this design is built inside

> **Never the system of record.** Nothing this app does changes a source another user reads. Workflow
> state is local and propose-only, labelled **"local — not shared"**, and exportable for the customer's own
> system. Optional write-back goes only to the customer's own authenticated ArcGIS and is never required.
> **Seeded state**, if any, meets four conditions: seeded · derived from published records or aggregates,
> never invented geometry · filtered so it cannot attach to the wrong feature · labelled on screen
> (SYNTHETIC-DEMO, or "stand-in" for a public brand playing "ours"). It is never mixed into a measured
> figure. **Every figure names its denominator** — register, filter, method, vintage (and fetch time for a
> live fetch; a failed fetch keeps the last good copy and says so); where two defensible registers exist,
> show the spread or the agreement, never a silent pick. **The customer's file stays on this machine** —
> no row is sent to a geocoder, router or tile host; individuals are drawn as aggregates, cells under 5
> show "< 5". **Distance, not drive time**, unless a routing engine and where it runs are named. **No Huff
> or gravity model, no footfall** (the only open visit columns are the spring-2020 lockdown window), **no
> forecast**; a dollar figure only via a cited multiplier, labelled an assumption. **Never truncate
> silently** ("+N more"; registers cap at 2,000 rows — page them). **Keyless only**: a gated feed is
> labelled, never substituted. **English only.** **Brand names are nominative text** — no logos; nameless
> outlets never merge into a phantom chain. **Not a CRM, not a DMP, not an ad server, not audited market
> measurement, not a comp plan, not a franchise territory of record.** **Every map** carries the standard
> map controls (zoom in · zoom out · home | layers · basemap · legend · full screen, top-right, never
> reordered or hidden), the full keyless basemap catalog through the gallery (Follow the theme ·
> Recommended · More basemaps; the app adds ≤ 3 recommended extras to the package's own Recommended tiles), the theme-following pair (`osm`/`osm-dark`, or
> `vt-gray`/`vt-gray-dark` under faint choropleth — chosen by screenshot), tools only where §2 argues for
> them, and Esc closing popup → tool → drawer → app steps. **No OpenFreeMap.** Exports are titled "draft
> for <the system that is the record>".

**The sector rules, as this app binds them.**

| Rule | The rule here | On screen | In every export |
|---|---|---|---|
| **Name the denominator** | The denominator is the protagonist. Every count and share names its **register** (OSM via Overpass with its filter, or Overture places with its taxonomy value and status/confidence filter), its **vintage** (`timestamp_osm_base` of the extract; the Overture release id), the **trade-area method and parameters**, the **brand roll-up rule** and the **household base** with its vintage and licence line. Where the registers disagree the band shows every reading; the app never picks one silently — the *adopted* reading is the user's click, and the first one is stated as a default | A chip under each part of the fraction: *"9 · Vons by brand:wikidata Q7941609"* over *"84 · OSM shop=supermarket · as of 2026-11-01T07:16:39Z"*; the method chip *"3 mi straight-line ring from our stores · tracts by centroid"*; a **"default reading — click any tick to change it"** note until the user adopts one | Columns `register`, `filter`, `register_vintage`, `method`, `method_params`, `brand_rule`, `demand_base`, `demand_vintage`, `demand_licence` on every row; the PDF's derivation box |
| **Customer data stays inside** | Two optional files load through `upload`, are parsed in the browser and never leave it: **your stores** (`store_id, lat, lon[, annual_sales_usd]`) — replaces the stand-in as "ours" and, with sales, turns on captured share; **your customers** (`lat, lon` or `tract_id`, one row per customer) — turns on the *customer-derived 70 %* trade area, drawn only as tract counts. No geocoder is injected; **no request carries a row**; drive times for loaded stores are **not** computed (the router is a third party) — their drive-time chips grey with the reason | Persistent line: *"Your file stays on this machine — nothing you load is sent anywhere"*; customer counts per tract under 5 show *"< 5"*; *"drive time needs a router — not computed for your file"* on the two drive chips | Footer repeats the line; an export made with a loaded file says *"computed with your files (local)"*; customer counts are tract aggregates with "< 5" suppression (the export may leave the building — unlike a CRM import, it goes to a board) |
| **Stand-in, not SYNTHETIC-DEMO** | No synthetic data. "Ours" is a **public brand playing the client** — Grocery **Vons**, Quick-service **Del Taco**, Fuel **Chevron** — each keyed by its OSM `brand:wikidata` and by name in Overture (§2.6). Any brand in the table can be set as ours. Captured share and fair-share gap are **greyed** until the client's sales file loads — never estimated | `stand-in` badge on the ours layer row, the legend entry, the numerator chip, every brand-table "ours" row; *"needs your sales file"* in the two greyed figures | `stand_in` column (`Vons (public brand playing 'ours')` or `your file`) on every row; *"stand-in"* in the PDF title block |
| **Method named, no invented model** | Seven trade-area methods, each named with the one thing it ignores (§2.6): rings and the whole box are straight-line; **drive time is OSRM, public demo server, driving profile, precomputed at build time from the stand-in's stores to every tract centroid** — named on the chip; "closer to us" is parameter-free nearest-outlet (straight-line). **No Huff, no gravity, no footfall, no forecast.** Dollar demand only as *households × a BLS Consumer Expenditure figure* (series id + year, national, per consumer unit) — labelled an assumption; fuel has **no** dollar figure (§4, T10) | Method chip on the trade area; *"closer to us is self-selecting — read it as coverage, not share"* caution on the card when adopted; *"$ = households × $6,491 (BLS CEX CXUFOODHOMELB0101M, 2025, national, per consumer unit) — assumption"* | `method`, `method_params`, `router` (`OSRM public demo, driving, precomputed <date>` or `none`), `usd_multiplier`, `usd_series`, `usd_year` |
| **Not of record** | *"Draft for the board pack — not audited market measurement."* Not a syndicated share, not a Fair Share Index of record, not a forecast, not a site recommendation | Persistent footer, never dismissible | CSV title row, PDF title and footer |
| **Standards spoken** | 2023 Merger Guidelines §4.3–§4.4 (more than one defensible market; the one-stop-shop example) · NAICS 2022 445110 / 722513 / 457110 as a **stated crosswalk** for each register filter (§2.6) — never a NAICS count · trade-area convention (rings, drive time, nearest outlet, customer-derived) · Fair-share arithmetic as practice · Census tracts (2023 estimate vintage) · CCPA/CPRA (spoken, not claimed) | About panel, each with its source and the date read | PDF "Standards" box |
| **Brand identity honest** | Brand roll-up keys on OSM `brand:wikidata`, else a normalised `brand` → `operator` → `name`; an outlet with none of them gets a key **unique to itself** (never a phantom chain); a key that begins with a register-stated brand key plus a space folds into that brand (§2.6, every fold listed in About). Brand names are nominative text — no logos | Brand table: `key used` column and the independent / unidentified counts | Brand roll-up rule and the fold list in the PDF's derivation box; the brand CSV carries the key |

**Sibling devices this app must not carry.** The category's competitor-and-whitespace app ranks pockets of
households beyond a stated reach of every outlet, numbered, with a pin-to-compare tray, and shows register
agreement only as a badge on each pocket card: no rank numerals, no pockets, no pin tray here — this app
ranks no ground and its unit is our own trade area. The category's sales-territory app assigns accounts to
reps in two synced Current | Proposed panes and balances them on a named metric in a strip: no reps, no
balance metric, no twin panes, no move log here. A real-estate tenant-mix app draws one centre's catchment
once, with one stated definition, and reads the missing tenant category: the comparison of catchment
definitions, the live fraction and the spread band are this app's, and it carries no missing-tenant read. A
health facility-capacity app weighs catchment capacity against need: no capacity or need score here. A
real-estate site-selection app ranks candidate sites on weights: no weights, no candidates, never "best
site". A telecom coverage-gap app owns a two-classification gap matrix: the bench here is a set of
denominator choices, not a matrix.

### 2.1 The skeleton

```
┌ HEADER ─ Catchment & Market-Share Analyzer · Long Beach–Torrance ··· ours: Vons [stand-in] ·· data ▾ · Export ▾ · ◐ ┐
├ THE BENCH ─ two tight rows ────────────────────────────────────────────────────────────────────────────────────────┤
│ WE SELL [Grocery][Quick-service][Fuel]  │ WHO COUNTS [OSM 114][Overture 344][Overture ≥0.7 268]                     │
│ WHERE [3 mi][5 mi][10 min][15 min][Closer to us][City][Whole box][Customer 70 % ░]  · one line: what this ignores  │
├──────────────────────────────────────────┬──────────────────────────────────────────────────────────────────────────┤
│ ┌ FRACTION CARD ───────────────────────┐ │                    MAP                              + − ⌂ | ▤ ◈ ☰ ⛶       │
│ │              10.7 %                   │ │   ● ours (teal, stand-in) · ○ theirs (slate)                             │
│ │      9  ──────── of ────────  84      │ │   ▒ tracts in the trade area, shaded by who is nearer                    │
│ │ [Vons · wikidata] [OSM supermarket ·  │ │   ━ trade-area outline (union of its tracts)                             │
│ │  as of 2026-11-01T07:16:39Z]          │ │   ┄ city frame (City method only)                                        │
│ │ default reading — click a tick ▸      │ │                                                                          │
│ └───────────────────────────────────────┘ │                                                                          │
│ SPREAD ▏ ▏▏ ▏  ▏ ● ▏   ▏      ▨ ▨ ▨       │                                                                          │
│  2.8 % ··············· 14.3 %   self-sel. │                                                                          │
│  hover = preview · click = adopt · ← →    │                                                                          │
│ households 298,231 · $1.94 B/yr (assump.) │                                        scale (imperial) ▸           │
│ positioned 11 % · captured — · gap —      │                                                                          │
│ [ ] follow the map view ("in view")       │                                                                          │
├══════════════════════════════════════════╪══════════════════════════════════════════════════════════════════════════┤
│ DERIVATION — printed, with sources        │ BRAND TABLE — brand · outlets · share · rank · SAME GROUND (other reg.)  │
│  (one --col-w with the column above)      │   · key used · [set as ours]   — row → zoom + flash                      │
├───────────────────────────────────────────┴──────────────────────────────────────────────────────────────────────────┤
│ FOOTER  Draft for the board pack — not audited market measurement · Your file stays on this machine · local — not shared │
└──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┘
   ▲ both vertical gutters drive one width (--col-w, 320–560 px), so the seam between card and derivation never breaks
```

- **Left column** (`--col-w`, default 400 px, resizable by drag and arrow keys, 320–560 px): the fraction
  card, the spread band, the demand lines, the follow-view toggle; below the seam, the printed derivation.
- **Right**: the map (standard controls top-right, never covered), and below the seam the brand table.
- **Below 1100 px** the body becomes one column, the map 55 vh, the gutters hide; **the fraction card and the
  spread band survive intact at the top**; everything else scrolls. Phone (≤ 640 px): each bench row stays
  one line and scrolls sideways (by design — the chips keep their 44 px targets and their order), the legend
  drops into the flow under the map, and **the brand table stays a table** that scrolls inside its panel (as
  built, MK.21: a list would split the share from its same-ground cell, which is the column the reader compares).
- **Header**: title · market · *ours* with its badge · **data ▾** (load your stores / your customers / back
  to the stand-in) · **Export ▾** (derivation CSV · brand CSV · one-page PDF · web-map spec JSON) · theme
  switch. No "analyse this view" — registers are build-time extracts (§2.6).

### 2.2 The `AppLayout` sketch (for the record — the build ships the house vanilla pattern, §5)

```jsonc
{
  "id": "catchment-and-market-share-analyzer",
  "title": "Catchment & Market-Share Analyzer",
  "theme": { /* §2.3 */ },
  "header": { "title": "Catchment & Market-Share Analyzer", "subtitle": "Long Beach–Torrance" },
  "footer": { "text": "Draft for the board pack — not audited market measurement · Your file stays on this machine — nothing you load is sent anywhere" },
  "pages": [{ "id": "bench", "title": "Bench", "layout": {
    "kind": "column", "children": [
      { "kind": "row", "id": "bench-rows", "children": [
        { "kind": "widget", "id": "category", "widget": "carto",  "props": { "kind": "category", "field": "category" } },
        { "kind": "widget", "id": "register", "widget": "carto",  "props": { "kind": "category", "field": "register" } },
        { "kind": "widget", "id": "method",   "widget": "carto",  "props": { "kind": "category", "field": "method" } } ] },
      { "kind": "row", "children": [
        { "kind": "panel", "id": "reading-col", "resizable": true, "width": 400, "minWidth": 320, "maxWidth": 560, "children": [
          { "kind": "widget", "id": "fraction", "widget": "kpi",   "dataSource": { "sourceId": "readings" } },
          { "kind": "widget", "id": "spread",   "widget": "chart", "props": { "kind": "bar", "valueField": "share_pct", "categoryField": "reading_label", "sort": "asc" }, "dataSource": { "sourceId": "readings" } },
          { "kind": "widget", "id": "demand",   "widget": "kpi",   "dataSource": { "sourceId": "demand" } } ] },
        { "kind": "widget", "id": "map", "widget": "map", "props": { "mapControls": { /* §2.4 */ } } } ] },
      { "kind": "row", "children": [
        { "kind": "widget", "id": "derivation", "widget": "text" },
        { "kind": "widget", "id": "brands", "widget": "table", "dataSource": { "sourceId": "brand_rollup" } } ] } ] } }],
  "connections": [ /* §2.5 */ ]
}
```

Keys are checked against `recipes/COMPONENT-MANIFEST.md`; the spread band ships as the `chart kind:"bar"`
fallback (§2.8). The vanilla build implements the same nodes in one page.

### 2.3 Theme — `ThemeSpec` and measured contrast

**Character.** An instrument on paper: tabular mono numerals for the fraction and the ticks, one teal that
means *ours* and nothing else, slate for *theirs* (a competitor is not a threat colour), amber for the
spread, rose only for the fair-share gap. Light, unlike the dark proposal v1 began with: the diverging
"who is nearer" ramp keeps its meaning on a light ground, and the artefact leaves as a white page.

```jsonc
"theme": {
  "mode": "light",
  "colors": { "primary": "#0f6e66", "secondary": "#586274", "warning": "#8a4d00", "danger": "#a8324a",
              "info": "#6b3fa0", "light": "#f6f7f9", "dark": "#0b1220" },
  "fonts": { "scale": "compact" },
  "overrides": { "kpi": { "fontFamily": "ui-monospace, SFMono-Regular, Menlo, Consolas, monospace" } },
  "variables": { "--strata-radius-md": "6px", "--strata-motion-base": "180ms" },
  "basemap": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" }
}
```

House tokens (`:root` / `[data-theme=dark]`). Every state is **text plus colour** ("stand-in", "needs your
sales file", "self-selecting", "default reading"). **Measured** 2026-11-01 (WCAG 2.x relative luminance;
text on the opaque panel and on the app background):

| Token | Role | Light | on panel `#ffffff` | on bg `#f6f7f9` | Dark | on panel `#111a2b` | on bg `#0b1220` |
|---|---|---|---|---|---|---|---|
| `--fg` | text | `#14171f` | 17.92 | 16.71 | `#e6ebf3` | 14.54 | 15.64 |
| `--muted` | secondary · "local — not shared" | `#535a68` | 6.93 | 6.47 | `#a3adbf` | 7.70 | 8.28 |
| `--ours` | ours · the numerator · the stand-in layer | `#0f6e66` | 6.10 | 5.69 | `#2dd4bf` | 9.35 | 10.06 |
| `--theirs` | theirs · the denominator | `#586274` | 6.15 | 5.74 | `#94a3b8` | 6.79 | 7.30 |
| `--spread` | spread band · active tick | `#8a4d00` | 6.68 | 6.23 | `#f5a524` | 8.53 | 9.17 |
| `--gap` | fair-share gap | `#a8324a` | 6.52 | 6.08 | `#fb7185` | 6.47 | 6.96 |
| `--standin` | "stand-in" badge | `#6b3fa0` | 7.38 | 6.89 | `#c4a5ff` | 8.43 | 9.07 |
| `--caution` | "self-selecting" caution | `#7a4a00` | 7.48 | 6.98 | `#f0b25a` | 9.30 | 10.00 |
| notice | `--fg` on `--notice-bg` | `#14171f` on `#eef2f6` | 15.93 | | `#e6ebf3` on `#1c2638` | 12.68 | |

**Worst case 5.69:1** (light `--ours` on the background); every pair clears 4.5:1 in both modes. The build
re-measures in the browser by painting each pair into a 1×1 canvas and fails below 4.5:1.

**Data colours (both themes; halos change).** Ours: `esriSMSCircle` 9 px `#0f6e66` (dark `#2dd4bf`), 1.5 px
white halo (`#0b1220` in dark). Theirs: `esriSMSCircle` 6 px `#586274` (dark `#94a3b8`), 1 px halo.
Unidentified outlets: the theirs symbol with a dashed halo, popup *"no brand, operator or name — counted as
its own competitor"*. Tracts in the trade area, by nearer outlet (straight-line): **closer to us** `#0f6e66`
alpha 40/255 · **contested** (|d_ours − d_theirs| ≤ 0.25 mi) `#8a4d00` alpha 40 · **closer to a
competitor** `#586274` alpha 28; tracts outside the trade area: no fill, 0.4 px `#9aa3b2` outline (faded,
not hidden — the reader sees what was left out). Trade-area outline: 2 px `--spread`. City frame: 1.2 px
dashed `#495057`. Box: 1 px dotted `#495057`. Selected/flash: 3 px `--fg` halo. Never `esriSMSPath`.

### 2.4 Map controls — **mandatory**

```jsonc
"mapControls": {
  "tools": { "measure": true },
  "basemap": {
    "initial": "vt-gray",
    "recommendedExtras": ["osm", "esri-light-gray", "usgs-imagery-topo"],
    "theme": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" }
  },
  "scale": { "units": "imperial" }
}
```

| Requirement | This app |
|---|---|
| Package | `@strata/map-controls` (current version at build — 1.0.4 on 2026-10-29), **vendored** into `app/map-controls/` with `strata/packages/map-controls/scripts/vendor.mjs`; `check-drift.mjs` prints **OK**; never edited — an app-level CSS override is the only customisation |
| Cluster | Top-right on the map: **zoom in · zoom out · home \| layers · basemap · legend · full screen** — never reordered, hidden or removed; the reading column sits left of the map and never covers it; drawers open beside the cluster. **Home** fits the adopted reading's trade area |
| Basemap catalog | The **full keyless catalog** through the gallery — *Follow the theme* · *Recommended* · *More basemaps* (OpenStreetMap · Esri · USGS · CARTO, licence-tagged). **Never trimmed or replaced**. As built (1.0.4) *Recommended* shows **10 tiles**: the package's own recommended set (which already holds the theme pair) plus these 3 extras — `recommendedExtras` adds, it never caps the section |
| `recommendedExtras` (3) | `osm` — street detail when the reader asks which side of the freeway a store sits; `esri-light-gray` — a second quiet ground under the tract fills (licence-tagged `non-commercial`; shown with its tag, never the default); `usgs-imagery-topo` — the port, refinery and airport land that holds no households (public domain) |
| Theme pair | **`vt-gray` / `vt-gray-dark`** — 40/255 tract fills and a two-colour point layer go muddy on a colourful ground; chosen against `osm` by screenshot in §6. Authored basemap wins on mount; light ↔ dark swaps the pair; an explicit pick outranks the theme. `basemap.initial` makes `getBasemap()` report `vt-gray` as if picked while the swap still follows the pair — do not read it as "the user chose" |
| OpenFreeMap | **Never.** No request to it may appear in the network log (§6) |
| Tools | **measure: on** — the ring methods are distances; a board member asks "is that store really inside 3 miles?", and the measure tool answers it without the app inventing a new trade area (the measured line never changes the reading). **search: off** — the market is one fixed box; a place search invites typing a customer's address. **locate: off** — nobody is located. **draw: off** — a drawn trade area is the indefensible, uncited denominator this app exists to expose. **print: off** — the one-page PDF derivation is the print product |
| Scale bar | **On, imperial** — the rings are miles |
| Drawer | Resizable (260–520 px), arrow-key operable |
| Esc | `if (controls.escape()) return;` first, then the app's steps. The package never has a tool and a drawer open together (opening a drawer ends the tool; starting a tool closes the drawer), so its part is **one of two chains**: popup → measure tool → app, or popup → drawer → app. The app's steps, in order: restore a hidden or isolated legend entry → close the Export ▾ / data ▾ menu → end a spread-tick preview (back to the adopted reading) → release the selected brand row / outlet → turn off *follow the map view*. **Esc never changes the adopted reading or "ours"** |
| Layers (top first) | `flash`, `selected`, `ours`, `theirs`, `trade-area` (outline), `tracts` (fill by nearer outlet), `city-frame`, `box` — each with `about` (what · publisher · vintage · licence · coverage · "stand-in" where it applies), `services`, legend HTML and `zoomTo()`. `topLayers: ["flash", "selected"]` |
| Legend | **A control surface:** clicking an outlet row hides that layer (struck through — it filters, so a hidden point cannot be clicked through); clicking a tract band (closer to us · contested · closer to a competitor) isolates it; shift-click isolates a row; Esc restores. Every row carries its live count. Isolating never changes the reading — the hint line says so |
| Labels | `text-font: DEFAULT_TEXT_FONT`; no app `setGlyphs` |
| Map | `preserveDrawingBuffer: true` (the PDF embeds the snapshot); `transformRequest: basemapTransformRequest(catalog)` |
| Conformance | `drive.mjs` runs `runMapControlsConformance({ tools: { measure: true }, expect: { minLayers: 6, scale: { units: "imperial" } } })` |

### 2.5 Connections — the wiring contract (floor 3; this app wires 12)

| # | from | trigger | to | action | options | What the reader sees | React path today |
|---|---|---|---|---|---|---|---|
| 1 | `spread` | `categorySelect` (a tick) | `map`, `fraction`, `brands`, `derivation` | adopt the reading (app-local) | `{ field: "reading_id" }` | **The signature loop**: map repaints the trade area and tract shading, the card recomputes, the brand table re-ranks on that footprint, the derivation reprints | `chart` emits `categorySelect`; adopt app-local |
| 2 | `spread` | `hover` | `fraction`, `map` | preview (app-local) | `{ field: "reading_id" }` | The card and outline show the hovered reading in outline type; leaving the band (or Esc) returns to the adopted one | `hover` ships; preview app-local |
| 3 | `register` | `filterChange` | `readings`, `map`, `brands` | recompute | `{ register }` | Chip switches the denominator in place: points re-draw, counts and share move, same-ground column swaps sides | app-local |
| 4 | `method` | `filterChange` | `map`, `readings` | `filter` (tracts in the trade area) | `{ method, params }` | The trade-area tracts and outline change; the one-line *what it ignores* updates; drive chips name OSRM | `filter` dispatcher ships |
| 5 | `category` | `filterChange` | everything | reload the category's three registers and its stand-in | `{ category }` | The registers, the stand-in, the band and the $ multiplier switch together | app-local |
| 6 | `brands` | `rowSelect` | `map` | `zoomTo` + `flash` | `{ layerId: "theirs", key: "key" }` | That brand's outlets flash and the map fits them | dispatchers ship |
| 7 | `brands` | set as ours (app-local) → `recordsChange` | everything | recompute with a new "ours" | `{ key }` | The whole app rebuilds from that brand; drive chips grey (*"drive time precomputed for the stand-in only"*) unless it is the stand-in | `recordsChange` ships |
| 8 | `map` | `featureSelect` (an outlet) | `brands` | `viewInTable` | `{ key: "key" }` | Click a point → popup (name · brand · register · vintage · key used) and its brand row is highlighted in the table | dispatcher ships |
| 9 | `map` | `extentChange` | `demand` | `showStatistics` (when *follow the map view* is on) | `{ sourceId: "demand" }` | Households / $ relabel **"in view"**; the reading never changes | dispatcher ships |
| 10 | `legend` | toggle (app-local) | `map` | `showHide` | `{ layerId }` | Row hides or isolates a layer or a tract band | `showHide` ships |
| 11 | adopt (1, 3, 4, 5, 7) | — | URL | `setUrlParam` | `{ cat, reg, method, ours }` | The address bar carries the reading; a pasted link reopens it | dispatcher ships |
| 12 | `files` | `recordsChange` | everything | replace "ours" / enable captured share / enable customer-derived (app-local) | stores · customers | The stand-in badge leaves; captured share and gap go live; *Customer 70 %* chip un-greys; "computed with your files (local)" | `upload` publishes an output |
| + | `theme` | mode change | `map` | basemap follows (built in) | — | `vt-gray` ↔ `vt-gray-dark` | built in (§6c) |
| + | `export` | `buttonClick` | — | `export` (app-local) | `{ shape: "derivation" }` | CSV + PDF + spec | `export` has no dispatcher; app-local |

**Keyboard.** `Tab` cycles header → bench → card → band → map → derivation → table · on the band `←`/`→`
step through readings in share order and `Enter` adopts · `1`–`3` category · `Q`/`W`/`E` register ·
`L` `B` `G` `F` the map keys · `Esc` unwinds one step per press (§2.4). **Deep link:**
`?cat=&reg=&method=&ours=` round-trips; it carries no file row.

### 2.6 The bench rules, the readings and the designed states

**The market box.** Long Beach–Torrance, `33.74,-118.30 → 33.92,-118.05` (EPSG:4326). Outlets: every
register row whose point lies in the box. **Demand units:** the Cal OES 2023 enriched tracts whose
**centroid** lies in the box — **312** of the 357 that intersect it, **430,937 households** (`TOTHH_CY`);
tracts are counted **whole** by centroid, never apportioned (stated in About; the whole-tract rule is the
one thing every method shares).

**Categories, registers and the stated NAICS crosswalk.**

| We sell | Register 1 — OSM (ODbL) | Register 2 — Overture (not permanently closed) | Register 3 — Overture, confidence ≥ 0.7 | NAICS 2022 crosswalk (stated, not counted) | Stand-in |
|---|---|---|---|---|---|
| **Grocery** | `shop=supermarket` | `taxonomy.primary = grocery_store` | same, `confidence >= 0.7` | 445110 Supermarkets and Other Grocery Retailers (except Convenience) — OSM's tag sits on the "supermarket" side of 445110; Overture's `grocery_store` also takes small grocers and ethnic markets (still 445110), and no register separates 445131 convenience cleanly | **Vons** — OSM `brand:wikidata` Q7941609; Overture by name |
| **Quick-service** | `amenity=fast_food` | `fast_food_restaurant` | same, ≥ 0.7 | 722513 Limited-Service Restaurants — both tags; neither includes coffee or snack bars (722515) | **Del Taco** — Q1183818; Overture by name |
| **Fuel** | `amenity=fuel` | `gas_station` | same, ≥ 0.7 | 457110 Gasoline Stations with Convenience Stores + 457120 Other Gasoline Stations — both tags take either; truck stops are a separate Overture value and are excluded | **Chevron** — Q319642; Overture by name or wikidata |

Overture's confidence is used **only as a stated relative filter** (its own guidance: "a relative filtering
tool rather than a precise probability"); its duplicates are **not** removed — the register is shown as
published, and the duplicate problem is part of why it disagrees (§4, T5).

**Brand roll-up rule (SR-7).** `key = normalise(brand ‖ operator ‖ name)` — lower-case; drop every
apostrophe form (`'`, `’`, `‘`, `´`, `` ` ``, `ʼ`); `&` → "and"; non-alphanumerics → space; drop the words
inc · llc · corp · co · company · market(s) · supermarket(s) · store(s). A key that **begins with a key the
same register states as a brand, plus a space, folds into that brand** ("vons santa fe springs ca" → vons;
"chevron station carson" → chevron; "arco am pm" → arco). An outlet with no brand, operator or name gets
`unidentified::<id>` — **never** a shared key. **Ours** = the stand-in's `brand:wikidata`, or its key after
folding. The card's numerator chip reads *"<n> in this trade area · <N> in the register · Vons by brand:wikidata
Q7941609"* (Overture: *by folded name 'vons'*; a stores file: *"<N> of your stores in the box · your file
(local)"*) — the first count is the fraction's numerator, the second the whole box. **Same-ground column**: a brand's count in the other register = rows whose folded key equals it or
begins with it plus a space ("popeyes" finds "popeyes louisiana kitchen"). Every fold is listed in About.

**The seven trade-area methods** — each selects a set of tracts; outlets are counted **inside those tracts**
(numerator and denominator on one footprint); households are the tracts' `TOTHH_CY`.

| Chip | Rule | What it ignores (the one-line hint) |
|---|---|---|
| **3 mi** / **5 mi** | tract centroid within 3 / 5 mi (straight-line, haversine) of our nearest store | roads, water, and every competitor |
| **10 min** / **15 min** | OSRM drive time from our nearest store to the tract centroid ≤ 600 / 900 s — *"OSRM, public demo server, driving profile, precomputed 2026-11-01 for the stand-in"* | where the competitors are; traffic; the public server has no service guarantee |
| **Closer to us** | tract centroid nearer (straight-line) to one of ours than to any competitor | **self-selecting** — it is the ground we already win; read it as coverage, not share. Hatched ticks, caution on the card, and **excluded from the headline ratio** |
| **City** | tracts whose centroid lies in an incorporated city that contains one of our stores | cities are administrative, not markets; unincorporated ground drops out |
| **Whole box** | all 312 tracts; all outlets in the box | that the box is our choice of market |
| **Customer 70 %** | *(greyed until your customer file loads)* the smallest set of tracts nearest our stores that holds 70 % of your customers | the customers you have not got yet |

**The readings.** One reading = category × register × method; **21 per category** with the stand-in (3 × 7;
the customer method adds 3 when a file loads). A reading carries `{ id, category, register, filter,
register_vintage, method, method_params, router, mine_n, all_n, share_pct, tracts_n, hh, hh_usd,
positioned_pct, captured_pct, gap_pts, stand_in, brand_rule, demand_base, demand_vintage }`.
`positioned_pct` = share of the trade area's households nearer to us than to any competitor. **The spread
line** is computed over the readings that do not select on us (18 of 21); the closer-to-us readings are drawn
hatched to the right and listed separately.

**Captured share and fair-share gap (need the sales file).** With `annual_sales_usd` per store loaded:
*captured* = our sales from stores inside the trade area ÷ (trade-area households × the category's BLS
multiplier); *gap* = captured − outlet share, in points. Without the file both read **"— · needs your sales
file"**; for Fuel both read **"— · no cited multiplier"** even with a file (§4, T10).

**Designed states.**
- *A register failed at build* → the last good extract stays, its chip shows its vintage and **"last good —
  refresh failed <time>"** in `--caution`.
- *A brand absent from a register* → same-ground cell **"0 — not in this register"**, never blank.
- *No store of ours in the category* (a brand set as ours with 0 rows in this register) → card **"0 of N —
  this brand has no outlet in <register>"**; the reading still enters the band at 0 %.
- *A trade area with no outlet* → **"no outlet inside this trade area"**, share "—", tick omitted and counted
  in the band's caption (*"20 of 21 readings drawn — 1 has no outlet"*; a reading not computed adds
  *" · N not computed (<reason>)"*). The caption is **empty when every reading is drawn**, which is the case
  for all three categories with the stand-in; the spread line under the band always shows (§6 moment 2).
- *Drive time for anything but the stand-in* → the two drive chips grey with **"precomputed for the
  stand-in only"** (or **"needs a router — not computed for your file"** for a loaded file).
- *Unidentified outlets* → counted, listed as **"N unidentified — each its own competitor"** under the table.
- *Follow the map view on* → demand figures say **"in view"**; the fraction never changes.

### 2.7 Capability sweep

| Capability | Used? | Why |
|---|---|---|
| `kpi` (the fraction, demand) | **yes** | The protagonist; mono numerals |
| `chart kind:"bar"` (the spread band fallback) | **yes** | Emits `categorySelect` natively, so the signature loop works without a new widget |
| `table` (brand roll-up) | **yes** | Sort, row → zoom + flash, "set as ours" |
| `carto` category chips (the bench) | **yes** | Three single-select rows with live counts |
| `text` (derivation) | **yes** | The printed derivation is text with sources |
| `upload` (`FileDataSource`) | **yes** | Stores and customers lanes, parsed locally |
| `theme-switch` | **yes** | Light default, dark first-class |
| map `tools.measure` + scale | **yes** | §2.4 |
| `views` + `mapState` tabs | **no** | v1 used tabs as trade areas; here the trade area is a bench chip that recomputes the reading — tabs would read as pages |
| `filter` / `query` builder | **no** | A free-form builder lets a user build an indefensible denominator the app cannot cite |
| `timeslider` / `date-filter` | **no** | Registers are single-vintage; animating them would imply a market change that is a data-source change |
| `draw`, `near-me`, `analysis`, `weighted-overlay`, `add-data` | **no** | Each invites a user-authored trade area or a scored site — the freedom this app withholds |
| `layer-panel` widget | **no** | The standard cluster's Layers drawer is enough |
| Huff / gravity, footfall, Retail MarketPlace leakage | **no** | §1.4 — no calibration data, no open visit counts, no licensed supply database |
| `/analyze` Voronoi | **no** | "Closer to us" is the nearest-outlet method, computed as a tract rule; drawn polygons would look like territories |
| Runtime "analyse this view" | **no** | Overpass answers 36–42 s with 502s at capacity (§4); registers are build-time extracts with vintages |
| i18n / bilingual | **no** | Deliberately not used: English-only product decision |
| Write-back | **no** | Nothing to write back; the export is the hand-over |

### 2.8 New-widget blocks — each ships with its fallback

- **`spread-band`** — ticks on one share axis, hatched self-selecting group, hover preview, click adopt,
  ←/→ step. **Fallback, shipped:** `chart kind:"bar"` over `readings`, sorted ascending, active bar in
  `--spread`. The vanilla build draws the band as an SVG and keeps the bar chart as the no-JS fallback table.
- **`ratio` KPI** — numerator and denominator each with a chip. **Fallback:** three `kpi`s in one card.
- **Derivation block** — a printed assumption list bound to the adopted reading. **Fallback:** `text`.

## 3. Data sources

All EPSG:4326 (`outSR=4326` on every ArcGIS query). Every source was probed on **2026-11-01** (literal
output in §4). Box `33.74,-118.30 → 33.92,-118.05`.

| # | Role | Source · URL | Fields used | Vintage · cadence | Licence / terms | Empty state | Trap |
|---|---|---|---|---|---|---|---|
| R1 | Register 1 (all three categories) | **OpenStreetMap via Overpass** — `POST https://overpass-api.de/api/interpreter`, `nwr[shop=supermarket]`, `nwr[amenity=fast_food]`, `nwr[amenity=fuel]` in the box, `out tags center` | `name`, `brand`, `brand:wikidata`, `operator`, centre | `timestamp_osm_base` of the extract (minutely diffs); extracted at build | ODbL 1.0 — attribution, share-alike on the derived database | 0 elements → "no outlet in this register" | T1 |
| R2 | Register 2 + 3 | **Overture Maps places**, release `2026-10-21.0` — `s3://overturemaps-us-west-2/release/2026-10-21.0/theme=places/type=place/*` (DuckDB, anonymous S3) | `id`, `names.primary`, `brand.names.primary`, `brand.wikidata`, `taxonomy.primary`, `operating_status`, `confidence`, geometry, `sources[1].dataset/license` | release id; monthly releases — check the bucket listing at build | per-row source licences CDLA-Permissive-2.0 / CC0-1.0 / Apache-2.0 | 0 rows → as R1 | T2–T5 |
| D1 | Demand base | **Cal OES `CA_CensusTracts_2023`** — `https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/CA_CensusTracts_2023/FeatureServer/0` | `ID` (GEOID), `TOTHH_CY`, `TOTPOP_CY`, `MEDHINC_CY`, geometry | Esri current-year estimate, 2023 (`lastEditDate` 2023-10-30); static | **licence field blank**; Esri demographic enrichment republished by Cal OES — labelled on screen and in exports *"Esri 2023 estimate via Cal OES — licence not stated by the publisher"* | a tract with 0 households is drawn and counted as 0 | T8, T13 |
| F1 | City frame | **CAL FIRE `California_Incorporated_City_Boundaries`** — `https://services1.arcgis.com/jUJYIo9tSA7EHvfZ/arcgis/rest/services/California_Incorporated_City_Boundaries/FeatureServer/0` | `CITY`, `COUNTY`, geometry | layer edit 2025-02-26; static | public agency layer | unincorporated tract → no city (stated) | T14, T15 |
| E1 | Drive time | **OSRM public demo** — `https://router.project-osrm.org/table/v1/driving/…?sources=…&destinations=…&annotations=duration` | `durations` | computed at build from OSM-derived roads; no SLA | public demo server (OSM data, ODbL); production self-hosts OSRM | `null` duration → tract not in the drive area | T9 |
| M1 | $ multiplier, Grocery | **BLS CEX** `CXUFOODHOMELB0101M` (food at home, per consumer unit) — `https://api.bls.gov/publicAPI/v1/timeseries/data/CXUFOODHOMELB0101M` | latest annual `value` | **2025 $6,491** (2024 $6,224); annual | US public domain | — | T11 |
| M2 | $ multiplier, Quick-service | **BLS CEX** `CXUFOODAWAYLB0101M` (food away from home — **all** restaurants, wider than limited-service; labelled) | as M1 | **2025 $4,142**; annual | public domain | — | T11 |
| M3 | $ multiplier, Fuel | **BLS CEX** `CXUGASOILLB0101M` — **not used**: the latest year returns `"1"` | — | 2023 `"1"` · 2022 `"3120"` | — | Fuel $ = "no cited multiplier" | T10 |
| G1 | Gated, labelled | **Census API** ACS 5-year / CBP — `https://api.census.gov/data/2023/acs/acs5` | — | **gated** (redirects to `missing_key.html`) | key required | the public-domain household alternative is unavailable keyless; D1 stays labelled | T12 |

**Considered and not bound.** The Cal OES SafeGraph 2020 slices (Retail / Restaurants) — **licensed
non-commercial**, so not a register in a sales tool. The Cal OES Big Box Grocery (1,014 statewide, 35 in the
box) and CEC 2018 gas-station layers — published for **emergency-management use**, not under an open
licence; not drawn, not a denominator. CDTFA taxable sales — city-level, by permit-holder city, and the
portal's data endpoints answer 403 server-side. Caltrans AADT and transit layers — pass-by exposure, not a
trade-area input.

**Attribution line** (map and every export): *"© OpenStreetMap contributors (ODbL) · Overture Maps
Foundation 2026-10-21.0 (CDLA-Permissive-2.0 and others per row) · Esri 2023 estimate via Cal OES (licence
not stated) · CAL FIRE · OSRM (public demo) · US BLS"*.

## 4. Verify — commands and literal responses

Run from a terminal before building. Responses below are **literal**, captured 2026-11-01 between 07:17Z and
07:27Z (Python 3.12 `requests`, DuckDB 1.5.3, `User-Agent: strata-mk18-probe/1.0`, `Origin:
http://localhost:8132`). The demand and frame probes page with `resultOffset` and assert the count.

### 4.1 D1 — demand tracts (Cal OES 2023 enriched)

```
### tracts  2026-11-01T07:17:01Z
GET https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/CA_CensusTracts_2023/FeatureServer/0?f=json HTTP 200 2379 ms acao *
name 'CA_CensusTracts_2023' · objectIdField OBJECTID · maxRecordCount 2000 · geometryType esriGeometryPolygon
box intersects: returnIdsOnly objectIdFieldName OBJECTID ids 357 · returnCountOnly 357
  page offset 0: 357 rows
paged rows 357 (= count 357: True)
```

Field sample (outFields `OBJECTID,ID,NAME,COUNTY_NAME,TOTHH_CY,TOTPOP_CY,MEDHINC_CY`): `{"OBJECTID": 5418, "ID":
"06037291110", "NAME": "2911.1", "COUNTY_NAME": "Los Angeles County", "TOTHH_CY": 1300, "TOTPOP_CY": 4146,
"MEDHINC_CY": 55951}`; layer `lastEditDate` 1698687345960 (2023-10-30). Of the 357 tracts, **312** have their
centroid in the box (Σ `TOTHH_CY` **430,937**) — the demand units (T8).

### 4.2 F1 — city frame

```
### cities  2026-11-01T07:17:15Z
GET https://services1.arcgis.com/jUJYIo9tSA7EHvfZ/arcgis/rest/services/California_Incorporated_City_Boundaries/FeatureServer/0?f=json HTTP 200 2103 ms acao *
name 'City Boundaries' · objectIdField OBJECTID · maxRecordCount 2000 · geometryType esriGeometryPolygon
box intersects: returnIdsOnly objectIdFieldName OBJECTID ids 21 · returnCountOnly 21
  page offset 0 (resultRecordCount 2000, no generalisation): requests.exceptions.SSLError … SSLEOFError(8, '[SSL: UNEXPECTED_EOF_WHILE_READING] EOF occurred in violation of protocol')   ← T15
(retry with geometryPrecision=6, maxAllowableOffset=0.00002, resultRecordCount=500)
### cities  2026-11-01T07:17:35Z
GET https://services1.arcgis.com/jUJYIo9tSA7EHvfZ/arcgis/rest/services/California_Incorporated_City_Boundaries/FeatureServer/0?f=json HTTP 200 1685 ms acao *
name 'City Boundaries' · objectIdField OBJECTID · maxRecordCount 2000 · geometryType esriGeometryPolygon
box intersects: returnIdsOnly objectIdFieldName OBJECTID ids 21 · returnCountOnly 21
  page offset 0: 21 rows
paged rows 21 (= count 21: True)
```

Field sample: `{"OBJECTID": 18, "COUNTY": "Los Angeles", "CITY": "Artesia", …}`. The 21 cities intersecting
the box: Artesia · Bellflower · Carson · Cerritos · Compton · Cypress · Downey · Gardena · Hawaiian Gardens ·
La Palma · Lakewood · Long Beach · Los Alamitos · Los Angeles · Lynwood · Norwalk · Paramount · Santa Fe
Springs · Seal Beach · Signal Hill · South Gate.

### 4.3 R1 — OpenStreetMap via Overpass (the box)

```
osm_grocery HTTP 200 ms 36392 acao * at 2026-11-01T07:18:16Z base 2026-11-01T07:16:39Z els 114 · brand:wikidata 79
osm_qsr HTTP 502 ms 787 at 2026-11-01T07:18:17Z '# 502 Gateway Timeout\n\nThis Overpass API server is currently at capacity. All query worker'
osm_qsr HTTP 200 ms 41675 acao * at 2026-11-01T07:19:02Z base 2026-11-01T07:17:39Z els 655 · brand:wikidata 478
osm_fuel HTTP 200 ms 39718 acao * at 2026-11-01T07:19:42Z base 2026-11-01T07:18:46Z els 173 · brand:wikidata 132
```

### 4.4 R2 — Overture places, release 2026-10-21.0 (the box)

```
### overture  2026-11-01T07:19:50Z  release list HTTP 200 acao None → ['2026-09-23.0', '2026-09-23.1', '2026-10-21.0']
overture 2026-10-21.0 DuckDB 1.5.3 39 s rows 1188
  by cat×status {('grocery_store', 'open'): 281, ('fast_food_restaurant', 'open'): 363, ('gas_station', None): 77, ('gas_station', 'open'): 330, ('fast_food_restaurant', None): 49, ('grocery_store', None): 63, ('grocery_store', 'permanently_closed'): 12, ('fast_food_restaurant', 'permanently_closed'): 10, ('gas_station', 'permanently_closed'): 3}
```

Stand-in rows in Overture (literal, `name | brand | brand.wikidata | operating_status | confidence |
first source`) — Vons, grocery_store: `VONS | None | None | None 0.77 Foursquare` · `Vons | Vons | None |
open 0.99 meta` ×1, `open 0.96 meta` ×6, `None 1.0 meta` ×1 · `Vons Santa Fe Springs Ca | None | None | None
0.7 meta` → **10** after folding. Del Taco, fast_food_restaurant: **17** rows `Del Taco | None | None | open
0.96–0.99` (DAC ×16, BrightQuery ×1). Chevron, gas_station: `brand.wikidata = Q319642` on **10**; by name
after folding **57** (incl. 13 `Chevron Station <city>` rows from the Microsoft source alongside the
`Chevron` rows from meta — T5).

### 4.5 E1, M1–M3, G1 — router, multipliers, the gated feed

```
OSRM /table (build-time, per category × register, sources = our stores, destinations = tract centroids)
  OSRM grocery:osm: 9 sources × 312 units in 2 requests (url ≤ 2150 chars)
  OSRM grocery:ov: 10 sources × 312 units in 2 requests (url ≤ 2196 chars)
  OSRM grocery:ov70: 10 sources × 312 units in 2 requests (url ≤ 2196 chars)
  OSRM qsr:osm: 15 sources × 312 units in 2 requests (url ≤ 2428 chars)
  OSRM qsr:ov: 17 sources × 312 units in 2 requests (url ≤ 2524 chars)
  OSRM qsr:ov70: 17 sources × 312 units in 2 requests (url ≤ 2524 chars)
  OSRM fuel:osm: 31 sources × 312 units in 2 requests (url ≤ 3196 chars)
  OSRM fuel:ov (57 sources, 183 destinations per chunk) → KeyError: 'durations'   ← T9, re-run chunked:
  OSRM fuel:ov#0: 40 sources × 312 units in 2 requests (url ≤ 3628 chars)
  OSRM fuel:ov#40: 17 sources × 312 units in 2 requests (url ≤ 2524 chars)
  OSRM fuel:ov70#0: 40 sources × 312 units in 2 requests (url ≤ 3628 chars)
  OSRM fuel:ov70#40: 16 sources × 312 units in 2 requests (url ≤ 2476 chars)
BLS  CXUFOODHOMELB0101M  [('2025', '6491'), ('2024', '6224'), ('2023', '6053')] HTTP 200 0.84 s
BLS  CXUFOODAWAYLB0101M  [('2025', '4142'), ('2024', '3945'), ('2023', '3933')] HTTP 200 8.82 s
BLS  CXUGASOILLB0101M    [('2023', '1'), ('2022', '3120'), ('2021', '2148')]    HTTP 200 0.50 s
census acs5: HTTP 200 final https://api.census.gov/data/missing_key.html          (2026-11-01T07:27:03Z)
```

### 4.6 The computed readings — every grid the app ships (the headline numbers)

Units **312 tracts by centroid in the box · Σ `TOTHH_CY` 430,937**. Columns: register · method · ours of
all = share · tracts · households · positioned (households nearer to us). Literal output of the build's
reading function on the extracts above:

```
  OSM fold: 1 keys folded
  Overture fold (grocery_store, minconf None): 4 keys folded
  Overture fold (grocery_store, minconf 0.7): 3 keys folded
=== grocery · stand-in Vons (Q7941609)
[osm] OSM shop=supermarket · timestamp_osm_base 2026-11-01T07:16:39Z: outlets 114 · ours 9 (by wikidata 9) · outlet share 7.9 % · unidentified 1
   osm   3 mi            9 of   84 =  10.7 % · tracts 200 · hh 298,231 · positioned 11 %
   osm   5 mi            9 of  108 =   8.3 % · tracts 289 · hh 403,930 · positioned 8 %
   osm   10 min          9 of   97 =   9.3 % · tracts 236 · hh 346,765 · positioned 9 %
   osm   15 min          9 of  111 =   8.1 % · tracts 309 · hh 426,824 · positioned 8 %
   osm   Closer to us    6 of    9 =  66.7 % · tracts  19 · hh  32,431 · positioned 100 %
   osm   City            9 of   63 =  14.3 % · tracts 139 · hh 212,608 · positioned 14 %
   our cities (4): ['Gardena', 'Lakewood', 'Long Beach', 'Los Alamitos']
[ov] Overture grocery_store (not permanently closed) · release 2026-10-21.0: outlets 344 · ours 10 (by wikidata 0) · outlet share 2.9 % · unidentified 0
   ov    3 mi            9 of  191 =   4.7 % · tracts 205 · hh 297,587 · positioned 9 %
   ov    5 mi            9 of  306 =   2.9 % · tracts 298 · hh 413,131 · positioned 6 %
   ov    10 min          9 of  252 =   3.6 % · tracts 253 · hh 362,030 · positioned 7 %
   ov    15 min          9 of  327 =   2.8 % · tracts 311 · hh 430,936 · positioned 6 %
   ov    Closer to us    7 of   10 =  70.0 % · tracts  16 · hh  25,688 · positioned 100 %
   ov    City            8 of  152 =   5.3 % · tracts 167 · hh 242,637 · positioned 10 %
[ov70] Overture grocery_store · confidence ≥ 0.7 · release 2026-10-21.0: outlets 268 · ours 10 (by wikidata 0) · outlet share 3.7 % · unidentified 0
   ov70  3 mi            9 of  142 =   6.3 % · tracts 205 · hh 297,587 · positioned 13 %
   ov70  5 mi            9 of  237 =   3.8 % · tracts 298 · hh 413,131 · positioned 9 %
   ov70  10 min          9 of  195 =   4.6 % · tracts 253 · hh 362,030 · positioned 11 %
   ov70  15 min          9 of  253 =   3.6 % · tracts 311 · hh 430,936 · positioned 9 %
   ov70  Closer to us    7 of    9 =  77.8 % · tracts  25 · hh  38,478 · positioned 100 %
   ov70  City            8 of  115 =   7.0 % · tracts 167 · hh 242,637 · positioned 15 %
   SPREAD all 18 readings: 2.8 % (ov·drive15) → 77.8 % (ov70·closer) = 28.3×
   SPREAD excl. 'closer' 15: 2.8 % (ov·drive15) → 14.3 % (osm·city) = 5.2×
  Overture fold (grocery_store, minconf None): 4 keys folded
  OSM fold: 1 keys folded
  Overture fold (fast_food_restaurant, minconf None): 5 keys folded
  Overture fold (fast_food_restaurant, minconf 0.7): 5 keys folded
=== qsr · stand-in Del Taco (Q1183818)
[osm] OSM amenity=fast_food · timestamp_osm_base 2026-11-01T07:17:39Z: outlets 655 · ours 15 (by wikidata 15) · outlet share 2.3 % · unidentified 27
   osm   3 mi           13 of  607 =   2.1 % · tracts 280 · hh 398,745 · positioned 3 %
   osm   5 mi           13 of  630 =   2.1 % · tracts 312 · hh 430,937 · positioned 2 %
   osm   10 min         13 of  623 =   2.1 % · tracts 306 · hh 423,405 · positioned 2 %
   osm   15 min         13 of  628 =   2.1 % · tracts 311 · hh 430,936 · positioned 2 %
   osm   Closer to us    4 of   11 =  36.4 % · tracts   6 · hh  10,093 · positioned 100 %
   osm   City           13 of  467 =   2.8 % · tracts 224 · hh 320,999 · positioned 3 %
   our cities (9): ['Artesia', 'Bellflower', 'Carson', 'Lakewood', 'Long Beach', 'Los Angeles', 'Norwalk', 'Santa Fe Springs', 'Seal Beach']
[ov] Overture fast_food_restaurant (not permanently closed) · release 2026-10-21.0: outlets 412 · ours 17 (by wikidata 0) · outlet share 4.1 % · unidentified 1
   ov    3 mi           15 of  389 =   3.9 % · tracts 308 · hh 427,344 · positioned 3 %
   ov    5 mi           15 of  394 =   3.8 % · tracts 312 · hh 430,937 · positioned 3 %
   ov    10 min         14 of  387 =   3.6 % · tracts 308 · hh 425,501 · positioned 3 %
   ov    15 min         15 of  394 =   3.8 % · tracts 312 · hh 430,937 · positioned 3 %
   ov    Closer to us    4 of    6 =  66.7 % · tracts  10 · hh  14,615 · positioned 100 %
   ov    City           15 of  319 =   4.7 % · tracts 248 · hh 348,171 · positioned 4 %
[ov70] Overture fast_food_restaurant · confidence ≥ 0.7 · release 2026-10-21.0: outlets 392 · ours 17 (by wikidata 0) · outlet share 4.3 % · unidentified 0
   ov70  3 mi           15 of  370 =   4.1 % · tracts 308 · hh 427,344 · positioned 4 %
   ov70  5 mi           15 of  375 =   4.0 % · tracts 312 · hh 430,937 · positioned 4 %
   ov70  10 min         14 of  368 =   3.8 % · tracts 308 · hh 425,501 · positioned 4 %
   ov70  15 min         15 of  375 =   4.0 % · tracts 312 · hh 430,937 · positioned 4 %
   ov70  Closer to us    5 of    8 =  62.5 % · tracts  11 · hh  17,181 · positioned 100 %
   ov70  City           15 of  302 =   5.0 % · tracts 248 · hh 348,171 · positioned 5 %
   SPREAD all 18 readings: 2.1 % (osm·ring5) → 66.7 % (ov·closer) = 32.3×
   SPREAD excl. 'closer' 15: 2.1 % (osm·ring5) → 5.0 % (ov70·city) = 2.4×
  Overture fold (fast_food_restaurant, minconf None): 5 keys folded
  OSM fold: 3 keys folded
  Overture fold (gas_station, minconf None): 24 keys folded
  Overture fold (gas_station, minconf 0.7): 18 keys folded
=== fuel · stand-in Chevron (Q319642)
[osm] OSM amenity=fuel · timestamp_osm_base 2026-11-01T07:18:46Z: outlets 173 · ours 31 (by wikidata 29) · outlet share 17.9 % · unidentified 22
   osm   3 mi           28 of  164 =  17.1 % · tracts 312 · hh 430,937 · positioned 20 %
   osm   5 mi           28 of  164 =  17.1 % · tracts 312 · hh 430,937 · positioned 20 %
   osm   10 min         28 of  162 =  17.3 % · tracts 311 · hh 430,936 · positioned 20 %
   osm   15 min         28 of  164 =  17.1 % · tracts 312 · hh 430,937 · positioned 20 %
   osm   Closer to us   15 of   23 =  65.2 % · tracts  62 · hh  87,679 · positioned 100 %
   osm   City           28 of  140 =  20.0 % · tracts 265 · hh 370,894 · positioned 21 %
   our cities (10): ['Bellflower', 'Carson', 'Cerritos', 'Compton', 'Lakewood', 'Long Beach', 'Los Angeles', 'Norwalk', 'Paramount', 'Seal Beach']
[ov] Overture gas_station (not permanently closed) · release 2026-10-21.0: outlets 407 · ours 57 (by wikidata 10) · outlet share 14.0 % · unidentified 0
   ov    3 mi           52 of  389 =  13.4 % · tracts 312 · hh 430,937 · positioned 17 %
   ov    5 mi           52 of  389 =  13.4 % · tracts 312 · hh 430,937 · positioned 17 %
   ov    10 min         51 of  384 =  13.3 % · tracts 311 · hh 430,936 · positioned 17 %
   ov    15 min         52 of  389 =  13.4 % · tracts 312 · hh 430,937 · positioned 17 %
   ov    Closer to us   27 of   58 =  46.6 % · tracts  51 · hh  71,297 · positioned 100 %
   ov    City           50 of  357 =  14.0 % · tracts 282 · hh 394,814 · positioned 17 %
[ov70] Overture gas_station · confidence ≥ 0.7 · release 2026-10-21.0: outlets 340 · ours 56 (by wikidata 10) · outlet share 16.5 % · unidentified 0
   ov70  3 mi           51 of  324 =  15.7 % · tracts 312 · hh 430,937 · positioned 17 %
   ov70  5 mi           51 of  324 =  15.7 % · tracts 312 · hh 430,937 · positioned 17 %
   ov70  10 min         50 of  321 =  15.6 % · tracts 311 · hh 430,936 · positioned 17 %
   ov70  15 min         51 of  324 =  15.7 % · tracts 312 · hh 430,937 · positioned 17 %
   ov70  Closer to us   27 of   53 =  50.9 % · tracts  53 · hh  74,014 · positioned 100 %
   ov70  City           49 of  297 =  16.5 % · tracts 282 · hh 394,814 · positioned 18 %
   SPREAD all 18 readings: 13.3 % (ov·drive10) → 65.2 % (osm·closer) = 4.9×
   SPREAD excl. 'closer' 15: 13.3 % (ov·drive10) → 20.0 % (osm·city) = 1.5×
  Overture fold (gas_station, minconf None): 24 keys folded
```

The `SPREAD` lines count the six methods above (18 readings, 15 without "closer to us"); the three **Whole
box** readings below make it 21 / 18 per category and move neither extreme.

**Whole box** (all outlets in the box, all 312 tracts, 430,937 households):

```
grocery  osm   9 of 114 =  7.9 %   ov  10 of 344 =  2.9 %   ov70  10 of 268 =  3.7 %
qsr      osm  15 of 655 =  2.3 %   ov  17 of 412 =  4.1 %   ov70  17 of 392 =  4.3 %
fuel     osm  31 of 173 = 17.9 %   ov  57 of 407 = 14.0 %   ov70  56 of 340 = 16.5 %
```

**Brand tables (OSM box, top 10, same-ground = Overture by the folded-prefix rule):**

```
   BRANDS grocery OSM 114 | Overture 344
     food 4 less        OSM   9 ( 7.9 %) | same ground Overture  10 ( 2.9 %)
     vons               OSM   9 ( 7.9 %) | same ground Overture  10 ( 2.9 %)
     ralphs             OSM   8 ( 7.0 %) | same ground Overture   9 ( 2.6 %)
     walmart            OSM   7 ( 6.1 %) | same ground Overture   2 ( 0.6 %)
     smart and final    OSM   6 ( 5.3 %) | same ground Overture   5 ( 1.5 %)
     aldi               OSM   6 ( 5.3 %) | same ground Overture   4 ( 1.2 %)
     northgate          OSM   6 ( 5.3 %) | same ground Overture   6 ( 1.7 %)
     sprouts farmers    OSM   5 ( 4.4 %) | same ground Overture   2 ( 0.6 %)
     stater bros        OSM   5 ( 4.4 %) | same ground Overture   5 ( 1.5 %)
     trader joes        OSM   4 ( 3.5 %) | same ground Overture   1 ( 0.3 %)
   BRANDS qsr OSM 655 | Overture 412
     mcdonalds          OSM  45 ( 6.9 %) | same ground Overture  48 (11.7 %)
     jack in the box    OSM  38 ( 5.8 %) | same ground Overture  43 (10.4 %)
     subway             OSM  32 ( 4.9 %) | same ground Overture   3 ( 0.7 %)
     carls jr           OSM  24 ( 3.7 %) | same ground Overture  20 ( 4.9 %)
     taco bell          OSM  23 ( 3.5 %) | same ground Overture  32 ( 7.8 %)
     el pollo loco      OSM  21 ( 3.2 %) | same ground Overture  11 ( 2.7 %)
     wingstop           OSM  16 ( 2.4 %) | same ground Overture   6 ( 1.5 %)
     popeyes            OSM  15 ( 2.3 %) | same ground Overture  16 ( 3.9 %)
     del taco           OSM  15 ( 2.3 %) | same ground Overture  17 ( 4.1 %)
     kfc                OSM  15 ( 2.3 %) | same ground Overture  14 ( 3.4 %)
   BRANDS fuel OSM 173 | Overture 407
     chevron            OSM  31 (17.9 %) | same ground Overture  57 (14.0 %)
     arco               OSM  25 (14.5 %) | same ground Overture  48 (11.8 %)
     76                 OSM  24 (13.9 %) | same ground Overture  78 (19.2 %)
     shell              OSM  19 (11.0 %) | same ground Overture  35 ( 8.6 %)
     mobil              OSM  19 (11.0 %) | same ground Overture  13 ( 3.2 %)
     usa gas            OSM   4 ( 2.3 %) | same ground Overture   0 ( 0.0 %)
     valero             OSM   3 ( 1.7 %) | same ground Overture   4 ( 1.0 %)
     vons               OSM   3 ( 1.7 %) | same ground Overture   3 ( 0.7 %)
     costco             OSM   3 ( 1.7 %) | same ground Overture   0 ( 0.0 %)
     7 eleven           OSM   3 ( 1.7 %) | same ground Overture   0 ( 0.0 %)
```

**The statements the app prints (§2 demo moments):**

- **Grocery, default OSM · 3 mi:** *"9 of 84 = 10.7 % · 200 tracts · 298,231 households · 11 % nearer to us."*
- **Register switch at 3 mi:** OSM 9/84 = **10.7 %** → Overture 9/191 = **4.7 %** (**2.3×**, numerator
  unchanged) → Overture ≥ 0.7 9/142 = 6.3 %.
- **Spread (Grocery, 18 readings that do not select on us):** **2.8 % (Overture · 15 min) → 14.3 % (OSM ·
  City) = 5.2×**; self-selecting "closer to us": 66.7 % (OSM) · 70.0 % (Overture) · 77.8 % (Overture ≥ 0.7).
- **Before any trade area (Whole box):** 7.9 % (OSM, 9 of 114) vs 2.9 % (Overture, 10 of 344) = **2.7×**, the
  numerator moving with the register (9 vs 10) — §1.5's figure, unchanged on 2026-11-01.
- **Quick-service:** spread 2.1 % (OSM · 5 mi) → 5.0 % (Overture ≥ 0.7 · City) = **2.4×** — *and the order
  flips*: the stand-in is **larger** in Overture (17 of 412) than in OSM (15 of 655).
- **Fuel:** spread 13.3 % (Overture · 10 min) → 20.0 % (OSM · City) = **1.5×**; a 31-station network's 3-mile
  ring already covers all 312 tracts, so the ring chips collapse onto the whole box — said on the card as
  *"this ring covers the whole market box"*.
- **Dollar demand (assumption):** Grocery 3 mi 298,231 × $6,491 = **$1,935,817,421 / yr** (shown "$1.94 B");
  Quick-service OSM · 3 mi 398,745 × $4,142 = $1,651,601,790; Fuel — no cited multiplier.

**Traps (numbered, all observed on 2026-11-01 unless dated).**

| # | Trap |
|---|---|
| T1 | **Overpass answers 502 "at capacity"** and 36–42 s per served query (`osm_qsr` 502 then 200 after a 3 s backoff). Extract at build with exponential backoff; never at page load |
| T2 | **Overture has no `categories` column** (`Binder Error: Referenced table "categories" not found`, 2026-10-28) — filter on `taxonomy.primary`; there is no `supermarket` value — grocery is `grocery_store` |
| T3 | **`operating_status` is NULL on 63 of 356 grocery rows** (77 of 410 gas, 49 of 422 fast food); "not permanently closed" keeps them — stated in the filter text |
| T4 | **Overture `brand.wikidata` is empty for the grocery and QSR stand-ins** (0 of 10, 0 of 17) — the stand-in is matched by folded name in Overture and by wikidata in OSM; both rules print in the derivation |
| T5 | **Overture duplicates are likely**: 13 `Chevron Station <city>` rows (Microsoft source) alongside the `Chevron` rows (meta) for the same towns — Overture's own guide warns of duplicates; not verified one by one. Not removed; the ≥ 0.7 register is the stated relative filter |
| T6 | **Apostrophe variants split a brand**: "Carl's Jr" keys as `carls jr` ×18 and `carl s jr` ×2 in Overture unless every apostrophe form is dropped (§2.6 rule → 20) |
| T7 | **Cross-register names differ**: OSM "Popeyes" vs Overture "Popeyes Louisiana Kitchen" — the exact key gives 0 on the same-ground column; the prefix rule gives 16 (the grocery table has one more such pair) |
| T8 | **Tracts intersecting the box (357) ≠ tracts centred in it (312)** — counting the 45 edge tracts would add households whose outlets were never fetched. Units are centroid-in-box; whole tracts, not apportioned (honest limit) |
| T9 | **OSRM public `/table` rejects long URLs** (n 500 → 414 at MK.03; n 300 → 200) and failed at 57 sources + 183 destinations here — chunk to ≤ 40 sources and ≤ 240 coordinates per request; one request per second |
| T10 | **BLS `CXUGASOILLB0101M` returns `"1"` for 2023** — an unusable value is not a multiplier; Fuel shows no $ figure |
| T11 | **BLS CEX is national and per consumer unit**, not per California household; the v1 public API allows 25 queries a day — a build constant with series id and year |
| T12 | **Census API is key-gated** (`missing_key.html`) — the public-domain household count is not reachable keyless; D1 is used, labelled |
| T13 | **D1's licence field is blank** and the layer is an Esri enrichment republished by Cal OES — labelled in About, the derivation and every export |
| T14 | **The cities layer is named `City Boundaries`**, not its service name; the name field is `CITY` |
| T15 | **Un-generalised city polygons drop the TLS connection** (`SSLEOFError` on a 2,000-row geojson page) — request `geometryPrecision=6`, `maxAllowableOffset=0.00002`, 500-row pages |
| T16 | **"Closer to us" is self-selecting** (66.7–77.8 % for grocery) — never in the headline ratio |
| T17 | **A dense network's ring covers the market** (Chevron 3 mi = all 312 tracts) — the ring and the whole box give the same reading; say so rather than show a fake spread |

## 5. Build steps — the house vanilla pattern

The house pattern of `strata/docs/guide/building-apps.md` §1 — no bundler, no npm dependencies, MapLibre from
a CDN, the map controls vendored. Port **8132** (the app's server; a busy port steps up to 8138, 8139 stays
spare); nothing else listens. The rebuild's comparison against the previous version (§6) serves that version
on **8133**.

### 5.0 Guided wizard — the answers that set the defaults

| Question | Default |
|---|---|
| Market | Long Beach–Torrance box (§2.6) |
| We sell | Grocery |
| Register on first paint | OSM — *and the card says this is a default, not a pick* |
| Trade area on first paint | 3 mi straight-line ring |
| Ours | stand-in Vons (Grocery) · Del Taco (Quick-service) · Chevron (Fuel) until a stores file loads |
| Sales / customer files | none → captured share and gap greyed, *Customer 70 %* greyed |
| Router | OSRM public demo, precomputed at build for the stand-ins |
| Theme | light; basemap `vt-gray` / `vt-gray-dark` |

### 5.1 Prerequisites and vendoring

Node 22 (Node 20 works for the live and offline suites; `drive.mjs` then needs `node
--experimental-websocket`). Python 3.11+ with `duckdb` ≥ 1.5 for the Overture extract. Vendor the controls:
`node strata/packages/map-controls/scripts/vendor.mjs <app>`, then `node
strata/packages/map-controls/scripts/check-drift.mjs <app>` → **OK**.

### 5.2 Extract the data (build time)

1. **`build-overture.py`** (run first; `python -I build-overture.py --fetch`) — list `release/` and take the
   newest; DuckDB query of §4.4 for the three taxonomy values; writes **one** raw file `data/raw/overture.json`
   (atomically) with `confidence`, `status`, source dataset/licence and the release id. Without `--fetch` it
   prints the current file's summary; `--out <file>` writes elsewhere to compare counts.
2. **`build-registers.mjs`** — `node build-registers.mjs` normalises the pinned `data/raw/` snapshot into
   `data/` with no network; `--fetch all` (or `--fetch tracts,cities,osm,bls,osrm`) refreshes the named raw
   files live first: D1 (`returnIdsOnly` → read the OID name; `returnCountOnly` → assert 357;
   paged geojson; keep `ID, TOTHH_CY, TOTPOP_CY, MEDHINC_CY`; compute centroids; keep the 312 centred in the
   box), F1 (T15 parameters, assert 21), R1 three Overpass queries with backoff 3 → 60 s (T1), E1 (T9 chunking;
   per category × register, stand-in only), M1–M3 (T10: a non-numeric or < 100 value is rejected). Raw
   responses land in `data/raw/` (`tracts.json`, `cities.json`, `osm_<cat>.json`, `osrm_cache.json`,
   `bls.json`); it then writes `data/tracts.geojson`, `data/cities.geojson`, **`data/outlets-<cat>.json`**
   (both registers' normalised outlets for the category, with `key`, `brand_source`, `wd`; Overture split
   per category from `data/raw/overture.json`), **`data/drive-<cat>.json`**, `data/multipliers.json`.
3. **`data/manifest.json`** — every URL, fetch time, vintage, row count, and the brand fold list; a failed
   step keeps the previous files and exits non-zero (last good).

### 5.3 Files

```
app/
  index.html               shell, theme tokens, bench, card, band, derivation, table, the inline module
  bench.mjs                the domain: brand key + fold, registers, the seven methods, readings, spread, brand
                           roll-up + same ground, demand + $, captured/gap, file parsers, exports — DOM-free
  layers.mjs               the map spec as ESRI Web Map JSON (drawingInfo per §2.3, popupInfo), LayerDescriptors
  pdf.mjs                  dependency-free one-page PDF writer (text + one JPEG)
  server.mjs               zero-dependency static server on :8132
  build-registers.mjs · build-overture.py     §5.2
  parity.mjs               `--check` recomputes §4.6 from data/ and diffs it against this recipe (108/108)
  data/raw/                the pinned raw responses (§4 probe, 2026-11-01); data/ the normalised extracts +
                           manifest.json (generated, never hand-edited)
  map-controls/            VENDORED @strata/map-controls
  test-bench.mjs           LIVE suite
  test-render.mjs          OFFLINE suite
  drive.mjs                BROWSER suite (headless Chrome over CDP; starts server.mjs if :8132 is idle and
                           serves archive/v1-website/app read-only on :8133 for old vs new)
  fixtures/                synthetic stores / customers files for drive.mjs (SYNTHETIC-DEMO)
  README.md · shots/
```

### 5.4 `bench.mjs` — the domain

Exports `brandKey(s)`, `fold(outlets)`, `isOurs(outlet, standIn)`, `measure(units, outlets, oursKey)` →
per tract `{ dOurs, dTheirs, adv }`, `selectUnits(method, measured, ctx)`, `outletsInUnits`,
`computeReading(...)`, `buildReadings(category)` → 21 readings, `spreadOf(readings, { excludeSelfSelecting })`,
`brandRollup(outlets, oursKey)` + `sameGround(key, otherRegister)`, `demandUsd(hh, multiplier)`,
`captured(stores, readings, multiplier)`, `parseStores(text)`, `parseCustomers(text)`, `customerArea(units,
customers, 0.7)`, `toDerivationCsv`, `toBrandCsv`, `pdfModel`, `toWebMapSpec`. Every figure object carries
`register`, `filter`, `register_vintage`, `method`, `method_params`, `router`, `stand_in`, `brand_rule`,
`demand_base`, `demand_vintage`. Pure functions; same input, same output. It reproduces §4.6 **exactly** from
`data/`.

### 5.5 `layers.mjs` — the map spec

Layers per §2.4 with genuine ESRI `drawingInfo`: `ours` / `theirs` simple renderers (`esriSMSCircle`), `tracts`
unique values on `nearer` (`ours` · `contested` · `theirs` · `outside`), `trade-area` outline, `city-frame`,
`box`. `popupInfo`: outlet — name · brand · key used · register · vintage · `stand-in` where it applies;
tract — GEOID · households (vintage + licence line) · nearest ours (mi) · nearest competitor (mi) · drive
minutes when the method is drive · in / out of the adopted trade area. No visit or spend column exists in any
bound source, and none is invented. `baseMap` = `vt-gray`; `initialState.viewpoint` = the box.

### 5.6 The bench, the card and the band

Bench chips carry live counts (register chips show the register's outlet count for the category). The card
renders the adopted reading; the band renders every reading of the category on one 0–100 % log-free axis
(self-selecting ticks hatched at the right); hover previews, click adopts, ← / → steps. The derivation prints,
in order: the share as a fraction · register + filter + vintage · brand rule + the stand-in's key · method +
parameters + router · tracts + households + demand vintage + licence line · $ multiplier (series, year,
national, per consumer unit) · positioned % · captured / gap or the reason · the spread line.

### 5.7 The export

**Derivation CSV** (UTF-8 with BOM), filename `draft-for-the-board-pack_<category>_<register>_<method>_<yyyy-mm-dd>.csv`.
Row 1, three cells: *"Draft for the board pack — not audited market measurement"* · *local — not shared* ·
*stand-in: Vons (public brand playing 'ours')* (or *computed with your files (local)*). Header:
`reading_id,adopted,category,register,filter,register_vintage,method,method_params,router,mine_n,all_n,
share_pct,tracts_n,households,demand_base,demand_vintage,demand_licence,usd_multiplier,usd_series,usd_year,
hh_usd,positioned_pct,captured_pct,gap_pts,self_selecting,stand_in,brand_rule` — one row per reading of the
category, the adopted one `adopted=true`. **Brand CSV** — the table with `key`, `outlets`, `share_pct`,
`rank`, `same_ground_n`, `same_ground_pct`, `brand_source`. **PDF** (one page) — the map snapshot, the fraction,
the band as a tick strip, the derivation box, the brand top 10, the standards box, the attribution line, the
footer and *"Your file stays on this machine"*. **Web-map spec** — the adopted reading as ESRI Web Map JSON.

### 5.8 Local state

Category, register, method, the adopted reading, "ours", follow-view and loaded files: **local — not shared**;
`sessionStorage` key `mk-cs-bench` (try/catch; the deep link wins); loaded files live in memory only and are
gone on reload.

### 5.9 Run

Pinned data: `node build-registers.mjs && node server.mjs 8132` → `http://localhost:8132/`. Live refresh:
`python -I build-overture.py --fetch && node build-registers.mjs --fetch all` (a failed step keeps last good). Suites:
`node test-bench.mjs` (live) · `node test-render.mjs` (offline) · with the server up, `CDP_PORT=9132 node
drive.mjs 8132` (browser). Screenshots with CDP `Page.captureScreenshot` after the map's `idle`.

## 6. Verify the app

| Suite | What it proves (floor; the shipped bar is the guide's) |
|---|---|
| **Live** `test-bench.mjs` | Every §4 contract re-probed: D1 OID from `returnIdsOnly`, 357 intersecting, paged = count; F1 21, `CITY` field; Overpass three categories within ±3 % of 114 / 655 / 173 with `timestamp_osm_base` read; Overture newest release listed (a newer release is reported, not failed); OSRM `/table` 200 with `code: Ok`; BLS M1/M2 numeric ≥ 100 and M3 rejected; Census API still `missing_key`; CORS for `:8132` on every browser-direct host; **§4.6 recomputed from `data/`** — the 63 readings, the spreads, the whole-box figures, the brand tables (a moved register turns it red on purpose and the README says how to re-pin) |
| **Offline** `test-render.mjs` | The shipped module against a DOM + MapLibre stub and a synthetic fixture: haversine to 0.01 mi; the brand key on every apostrophe form; the fold (and that an unnamed outlet never shares a key); the seven methods on a 9-tract fixture; numerator and denominator on one footprint; the self-selecting flag and its exclusion from the spread line; the "covers the whole box" note; captured/gap greyed without a file and computed with one; "< 5" on a customer tract; no file row in any URL the module builds; every figure carries `register/filter/vintage/method/stand_in`; CSV title row, filename, header; designed states |
| **Browser** `drive.mjs` | First paint with real data and the default card; `runMapControlsConformance` with `tools: { measure: true }`; Esc order as two chains — popup → measure → legend restore → Export/data menu → tick preview → brand row → follow-view, and popup → drawer → the app's next step (the package never holds a tool and a drawer open together); the adopted reading and ours unchanged; legend click / shift-click / Esc by real events; the column gutter resizes by drag and arrow keys and the seam holds; light ↔ dark swaps `vt-gray` ↔ `vt-gray-dark`, an explicit pick outranks it; contrast re-measured ≥ 4.5:1; **no request to OpenFreeMap** and none to Overpass/Overture/OSRM/BLS at runtime; loading a stores file and a customer file produces **zero** outbound requests carrying their rows (request log); footer and export titles asserted; phone layout keeps the card and band at the top |

**Sector checks.** A denominator chip on every figure · the `stand-in` badge on the ours layer row, legend,
numerator chip and every export while the stand-in is ours — gone after a stores file loads · "Your file
stays on this machine" visible · footer never dismissible · the "closer to us" caution shown when adopted · no
`Huff`, `footfall`, `visits`, `forecast`, `optimal`, `best site` in any rendered label · no brand image assets.

**Demo path (browser, scripted).** (1) open → card *"9 of 84 = 10.7 %"* with *OSM shop=supermarket · as of
2026-11-01T07:16:39Z* and *3 mi*, the stand-in badge, 200 tracts shaded; (2) click **Overture** → *"9 of 191
= 4.7 %"*; the line under the band reads, verbatim, *"18 readings that do not select on us: 2.8 % (Overture ·
15 min) → 14.3 % (OSM · City) — 5.2×; 3 'closer to us' readings 66.7–77.8 % are self-selecting and shown
hatched."* (the band caption stays empty — all 21 readings are drawn); ← / → walk the band and Enter adopts
*OSM · City* → *"9 of 63 = 14.3 %"*; set **Ralphs** as ours from the table → the card reads *"8 of 68 = 11.8 %"*
(Ralphs' own City footprint — the cities that hold a Ralphs) and the drive chips grey with *"precomputed for
the stand-in only"*; Esc unwinds without changing the reading; (3) **Export ▾** →
derivation CSV (21 rows, one `adopted=true`, title row, `stand_in` column), brand CSV, PDF and spec exist and
carry the title. Screenshots of each moment in light and dark are **looked at** before the gate.

**Old vs new (rebuild check).** With the previous version served on 8133 and this one on 8132, drive both to
the same reading and confirm the new one keeps the bench, the live fraction, the spread band with
hover/adopt/←→, "set as ours", the same-ground column, the legend as a control, follow-the-map-view, the
printed derivation and the "closer to us" caution — and is visibly on the current standard (full controls,
keyless catalog, light ↔ dark pair, stand-in label, footer). Anything the old version did that the new one
does not is listed here with its reason: the non-commercial registers (SafeGraph-NAICS, big-box anchors), the
runtime "analyse this view" (T1) and every other runtime fetch (Overpass, ArcGIS, Nominatim place search,
OSRM), OpenFreeMap, the trade-area tabs (now bench chips). The Arabic/Saudi binding named in v1's recipe and
website copy **did not render** in the archived v1 app (MK.21: no Arabic text, no Saudi binding on screen), so
English-only California loses nothing that v1 shipped. The two versions never read the same
number for "the same" reading — v1 counts live registers at load and selects tracts its own way (MK.22 run:
v1 with Vons as ours reads 7 of 182 = 3.8 %; v2 Grocery · OSM · 3 mi reads 9 of 84 = 10.7 % from the pinned
extract), so the comparison is by feature, not by figure (`app/shots/old-vs-new.md`).

**MK.22 verified (2026-11-11, finish).** `node test-bench.mjs` **160 passed / 0 failed** (re-run after an
Overpass 504 at capacity skipped R1 grocery on the first run — T1; a skip is never counted as a pass; OSM 114 /
654 vs pin 655 Δ−1 within ±3 % / 173; Overture newest still 2026-10-21.0) · `node test-render.mjs` **850 / 0 / 0**
· `node drive.mjs 8132` **194 passed / 0 failed**, conformance 25/0 included · `node parity.mjs --check`
**108/108** · `check-drift` **OK** 1.0.4, 40 files. Fixes this part: the numerator chip reads *"9 in this trade
area · 9 in the register · …"* (was the redundant *"9 · 9 in the register"*); phone chips stay on one line
(`white-space: nowrap`). Screenshots looked at: orient light, basemap gallery (Recommended 10 tiles), OSM · City
dark, phone top, phone brand table.

**MK.25 corrections (2026-11-12).** (1) §2.5 connection 2 / §6 moment 2: a ← / → step holds the band until the
pointer really moves. Hover events that fire under a still pointer after a re-render no longer re-preview a tick
or end the keyboard's preview, so a presenter can click SPREAD and press → without moving the mouse. A real move
gives control back to the hover, and moving off the band ends the preview. (2) §2.6 / §3 / §5.2 step 3: every
`--fetch` run now writes `manifest.refresh.<source>` for tracts · cities · osm (with each category query) · bls ·
osrm. A success records `{ ok: true, at }`. A failure records `{ ok: false, failed_at, error, last_good, last_ok }`,
keeps the last good raw file and exits non-zero. A plain rebuild keeps the record; only a clean refresh clears it.
The Overture lane comes from `build-overture.py`'s sidecar, `data/raw/overture.refresh.json`. The page's
existing chip, *"last good — refresh failed <time>"*, reads `refresh.osm` and `refresh.overture`. The pinned demo
numbers are unchanged: `test-render` **890 / 0 / 0** · `drive.mjs` **204 / 0** (conformance 25/0) · parity
**108/108** · `rehearse.mjs` **9/9**.

## 7. Harvest — gaps into `strata/docs/troubleshooting.md`

- **A register's duplicates and its brand keys are part of the denominator** (T5–T7) — fold by stated
  brand prefix, drop every apostrophe form, match the other register by prefix; list the folds.
- **"Closer to us" is self-selecting** (T16) — keep it out of any headline ratio.
- **A dense network's ring covers the market** (T17) — detect it and say so.
- **OSRM public `/table` limits** (T9) — chunk sources and coordinates.
- **A BLS series can return a placeholder value** (T10) — validate before using a multiplier.
- **Un-generalised polygons can drop the TLS connection** (T15).
- **Library gaps** — no `spread-band` widget, no `ratio` KPI, no derivation affordance, no OSRM matrix
  helper, no allocation op (§2.8); the vanilla build implements them.

## 8. Sources

Every source below is (or, after the next inventory merge, will be) recorded in
`.private/data_sources/data_sources_ca.md` or `data_sources_national.md`:

- R1 OpenStreetMap via Overpass — `data_sources_ca.md` § "OpenStreetMap via Overpass — marketing categories".
- R2 Overture Maps places 2026-10-21.0 — `data_sources_national.md` § "Overture Maps places 2026-10-21.0".
- D1 Cal OES `CA_CensusTracts_2023` — `data_sources_ca.md` § "Marketing — Catchment & Market Share — [MKT]" (Demand base).
- F1 CAL FIRE incorporated cities — `data_sources_ca.md` § "Marketing — Catchment & Market Share — [MKT]" (Catchment frame).
- E1 OSRM public demo `/table` — `data_sources_national.md` § "OSRM public demo /table".
- M1–M3 BLS Consumer Expenditure (food at home, food away from home, gasoline) — `data_sources_national.md`
  § "BLS Consumer Expenditure — marketing multipliers".
- G1 Census API — `data_sources_national.md` § "Census API (ACS 5-year, CBP)".
- Not bound: Cal OES Retail / Restaurants (SafeGraph 2020) — `data_sources_ca.md` § "Cal OES Retail (SafeGraph
  2020)" and "Cal OES Restaurants (SafeGraph 2020)".
- Standards read 2026-10-29: as listed in §1.3. Benchmarks read 2026-10-29: as listed in §1.2.
- Build and design: `recipes/README.md` · `recipes/COMPONENT-MANIFEST.md` §3a, §3b, §6c, §10 ·
  `strata/docs/guide/app-design.md` · `strata/docs/guide/building-apps.md` ·
  `strata/docs/guide/map-controls.md` · `strata/docs/troubleshooting.md`.
