# Recipe — Underserved Gap & Take-Rate

> **v2 rebuild.** §1 + §1.1 written 2026-10-29 after v1 was archived (see `VERSIONS.md`); §2–§8 written
> 2026-10-29 from a live re-probe (§4), which also corrected two §1 figures (marked *corrected*). The recipe
> is self-contained: it builds with only `strata/`, `recipes/`, `WebMaps/`, `.claude/` and
> `.private/data_sources/data_sources_*.md`. Template `open-design` "gap-matrix" (protected silhouette).
> California, English only, read-only.

## 1. Study

### Purpose

*"Which gap are we solving: the funded one or the revenue one? And how many households does each hold?"*

**The decision it drives:** *where the next build money and the next sales effort go in a county.* This is
a different choice from *whether a project can be funded*. The decision belongs to the network-expansion or
market-development lead at a California wireline builder: an incumbent telephone company, a cable
operator, an independent fibre ISP or an open-access platform. The lead chooses between two kinds of
ground:

- **Subsidised ground.** Blocks with no adequate service, where public money follows the availability map.
- **Market ground.** Blocks the regulator already calls served, where few households subscribe. A build or
  an overbuild there pays back only if take rate rises.

An infrastructure investor's diligence team asks the same question about a target's footprint. That team
is the secondary user.

**Why availability alone cannot answer it.** The industry's own published benchmark puts the average
fibre take rate on primary passings at **46.5 %**. When a second fibre provider enters, total take rate is
about **61 %**. (Source: the Fiber Broadband Association's annual survey, run by RVA, read 2026-10-29.
FBA's April 2026 item gives a 40 % figure on a different basis, so the two are not mixed.) More than half
of a build's economics is therefore decided after construction, by a variable the availability map does
not carry.

### The standards read (2026-10-29)

| Rule (where) | What it says | What the app does |
|---|---|---|
| **NTIA BEAD NOFO (12 May 2022), §I.C (dd) and (bb)** | *Unserved location*: no access, or no Reliable Broadband Service at ≥ 25/3 Mbps with latency ≤ 100 ms. *Underserved location*: not unserved, but lacking ≥ 100/20 at ≤ 100 ms (footnote 17: latency from the FCC CAF II order) | The federal thresholds appear by name only. The matrix rows are the **CPUC's** classes (below), and every count says "CPUC class", never "BEAD-eligible" |
| **BEAD Restructuring Policy Notice (6 Jun 2025), §2, §3, §3.1, §3.3, §3.4** | Replaces parts of the NOFO. Technology-neutral (§3). The fibre-only "Priority Broadband Project" definition is struck (§3.1). A "Benefit of the Bargain" round is required, rescinding provisional subawards (§3.3). Lowest cost to the Program per location wins, with a priority project preferred within 15 % (§3.4). The unserved and underserved definitions are unchanged | Explains why **cost per location** became the currency of the subsidised ground. The app's money line is therefore *committed money per location*, derived from published award totals and labelled derived |
| **CPUC 2026 Broadband Map FAQ (12 Aug 2025), Q6(c), Q6(a), Q1** | Served ≥ 25/3. Unserved < 25/3 but > 10/1. Priority Unserved = nothing above 10/1 (Q6(c)). **Deployment counts in a block only if the ISP shows at least one subscriber in that census block (Q6(a))**. CASF Eligible = ≥ 10/1 but < 25/3; Priority Eligible = < 10/1 or no access (Q1) | Rows = the CPUC `Status` values, character for character. Q6(a) means **the two axes are not independent**: the availability class already depends on subscription. The app says so beside the matrix (a §1 finding; see the new number) |
| **CPUC California Interactive Broadband Map User Guide (Aug 2025), Appendix A** | Adoption = *"percentage of residential fixed internet access connections per total households with broadband deployment … by Census Block"*. It comes from the CPUC's own annual provider subscription collection, independent of the FCC's semi-annual BDC. Variants: any speed, 25/3, 100/20. Six bands: "0% or No Data", > 0–20, > 20–40, > 40–60, > 60–80, > 80 | Columns = these six bands, verbatim. The denominator is **households with deployment**, so a band is a take rate among households passed, which is the operator's own metric. Band 0 mixes "nobody subscribes" with "not measured", so it is coloured apart and excluded from headlines by default |

### Benchmarks read (2026-10-29): what each does, and what none does

Each page below was opened this session unless marked *(secondary)*.

- **Esri's ArcGIS telecommunications pages** sell network planning and *"project planning for broadband
  funding application"*. Its digital-divide section says nothing about adoption or take rate. Coexist: most
  buyers own the platform.
- **Ready.net** (Broadband Money now redirects there) runs grant programmes: BEAD challenge processes,
  applications and compliance reporting. Availability and funding only.
- **CostQuest** sells the Fabric, ServiceLandscape (*"coverage, competition, federal funding"*), GrantLight
  and a Fiber Forecast Model. Its metrics cover buildout and competition, not uptake. It is also the FCC's
  Fabric contractor.
- **VETRO FiberMap** runs from design through *"monetization"*: service gaps, cost and revenue estimates,
  bid proposals. Take rate is a planning **input** the customer types in, not a measured layer.
- **Connected Nation's county technology assessments** set household adoption surveys against 25/3
  availability, county by county. One 2025 county survey drew too few responses to analyse. This is the
  nearest public neighbour, but it uses survey samples and is never per block. *(home page read; reports
  secondary)*
- **BroadbandNow** audits availability (*"19.6 million Americans lack access to a fixed 100/20 Mbps
  broadband service"*). Availability only.
- **The CPUC's California Interactive Broadband Map** publishes Served Status and the three adoption layers
  by census block, as **separate toggles**. It never crosses them, and it folds "no record" into band 0.
  This is the free map the app must out-answer.
- **Census ACS 5-year and the NTIA Internet Use Survey** measure adoption with no availability axis, at
  block group (ACS) or state level (NTIA). The ACS API is key-gated to servers (Step 2).
- **Ookla Speedtest Intelligence** *(site blocked to the fetcher; secondary)* measures performance, not
  subscription. Its open tiles are NonCommercial and are out of this sold demo (ruled at the TC.02 gate).
- **LightBox SmartFabric** *(secondary)* and **market-scan consultancies** *(secondary)*: location fabrics,
  and bespoke take-rate estimates set from Form 477 and blocks.
- **Comsof Fiber** and **Render Networks**: FTTH design and construction management. They mark the
  boundary; this app does neither.

**What none of them does:**

1. None crosses the funded definition (availability class) with the revenue definition (adoption band) on
   one block universe, counting households in every cell.
2. None keeps "no adoption record" as its own row. The CPUC folds it into band 0, and the commercial tools
   have no adoption layer at all.
3. None puts *committed money per location* beside the gap. They give grant totals or design costs.

That disagreement is the product. A vendor that sells the availability record cannot be the tool that
questions it.

### The new number — the demo's "aha"

**Fresno County, CPUC EOY 2024, adoption at 100/20.** Reproduced exactly on 2026-10-29 (TC.04, through
v1's own join code). Both layers fully paged, outer join on `GEOID20`:

| | blocks | households |
|---|---:|---:|
| Availability universe | 13,514 | — |
| Adoption universe | 8,451 | — |
| **Funded gap** (Unserved + Priority Unserved) | 786 | **3,818** (in the 111 blocks that carry an adoption record) |
| … of which **no adoption record at all** | **675 (85.9 %)** | not counted (the household count lives only on the adoption layer) |
| **Revenue gap** (Served, take rate ≤ 60 %, band 0 excluded) | 2,357 | **64,137** |
| ratio, band 0 excluded (the product's number) | | **16.8×** |
| ratio, band 0 counted | 2,473 | 66,645 → 17.5× |

*"In Fresno the market ground holds 16.8 times the households of the subsidised ground, and 86 % of the
subsidised ground has no take-rate record at all. An inner join would silently drop those 675 blocks."*

**Statewide** (the same code over all of California, re-run 2026-10-29): 390,743 availability blocks (Served 356,697 · Unserved 2,019 · Priority 32,027), 264,137 adoption
blocks, 0 orphans. Funded gap **34,046 blocks, of which 29,641 (87.1 %) have no adoption record**; the 4,405
measured ones hold 142,732 hh. Revenue gap 72,283 blocks · **2,808,857 hh, band 0 excluded → 19.7×** (band 0
counted: 76,146 · 2,904,667 → 20.4×, v1's figure, which counted band 0). An inner join would report the funded
gap at 4,405 blocks, wrong by 7.7×. **Los Angeles County** (the alternative demo): funded 3,994 blocks, 80.2 %
unmeasured, 27,663 hh measured vs revenue 685,123 hh → **24.8×**. Every v1 statewide constant reproduces
exactly; only the label changes (v1 quoted 20.4× without saying band 0 was counted).

**Two §1 findings that reshape the reading (not the pick):**

- **The axes are coupled by rule (FAQ Q6(a)).** A block counts as deployed only if a provider shows at
  least one subscriber in it. *Corrected after counting (§4.4):* at **25/3 no Served block in Fresno is in
  band 0** (0 of 8,340 measured), as the rule predicts; at **100/20, 116 Served blocks (2,508 households)
  are in band 0** — they can hold 25/3 subscribers but none at 100/20, or no data. So band 0 is never read
  as "nobody subscribes" in either tier. The no-record row is mostly Served blocks (4,388 of Fresno's
  5,063), not only unserved ones.
- **A second availability reading exists: wireline, no legacy technology** (CPUC
  `Wireline_Consumer_Served_Status_NoLegacy`, EOY 2024, 385,461 blocks, `GEOID20` + `Status` only, no
  geometry). It counts a block served at ≥ 25/3 only on cable DOCSIS 3.0+ or fibre. For a fibre builder it
  is the sharper funded gap. Fresno has **2,555** Unserved + Priority
  blocks on it (203 + 2,352) against **786** on the all-technology map. Statewide: **59,142** (3,625 +
  55,517) against **34,046**. Its renderer **labels the Priority value "Unserved < 25/3"**, a label/value
  mismatch (a trap). Ruling for §2: it may be offered as **an alternative row source, one at a time, never
  summed or blended** with the all-technology classes. The availability source is named in every count.
  **§2 ships it** as the *Availability* switch: on it Fresno's funded gap is 2,555 blocks, 580 measured,
  **14,016 households**, and the ratio falls to **3.9×** (§4.5) — the fibre builder's reading.

**Money already committed, per location (derived, labelled derived).** This is the honest answer to the
published promise *"what closing it would cost"*. The app never models a build cost.

- **CASF last-mile awards (CPUC Grants layer 1):** 90 awards statewide, `GRANTAMT` $380.45 M over
  `HOUSEHOLDS` 88,425 as published. That total over-counts households, because a supplemental row repeats
  its project's households. **Fresno** (*corrected*, §4.7): 11 award polygons touch the county, but one
  ($14.84 M, 289 hh) has its centroid in Merced County, and the supplemental rows sometimes restate an
  amount rather than add to it ("Cressman (CEQA)" repeats the same $1,027,380). With the centroid-in rule
  and projects grouped by base name: **8 projects · 7,954 households · $5.35 M – $6.78 M → $673 – $853 per
  household (derived, a range because the resolutions are not read)**. The earlier ≈ $2,620 summed the
  Merced project and the restatement.
- **BEAD California:** NTIA approved **$1.42 B for 270,571 locations** (of a $1.86 B allocation; 52.9 %
  fibre · 20.1 % fixed wireless · 27 % LEO). Source: Fierce Network, 21 Jul 2026; approval reported as
  17 Jul 2026 *(secondary)*. That is **≈ $5,248 per location, derived**. It is a state figure, never a
  county one.
- **FFA awarded (layer 5):** 122 polygons, 3 touch Fresno, **no dollar or location fields**, so no
  per-location figure. **RDOF:** none in Fresno on 2026-10-29 by geometry, by the
  `county` field and by `census_id` (264 areas in 18 other counties; §4.7).

### What v1 got right, what it got wrong, what changes

**Right, kept:**

- The question, and the finding that the two gaps are different places.
- The outer join and the fourth "no take-rate record" row.
- Band 0 excluded by default, behind a printed toggle.
- Adoption always banded. The derivation printed beside every number.
- The adopted-cell loop: click a cell and the map, rail and table adopt that population.
- The greyed subscriber-book slot ("position, not penetration").
- An honest-scope block, and the YoY move kept as a warned, un-headlined fact.

**Wrong, or not on the current standard:**

- The authored default basemap was **OpenFreeMap Positron** (`ofm-positron`), and the credit line names
  OpenFreeMap. That is deny-listed (constraint 11).
- The recipe calls Ookla's tiles *"the keyless open-data tiles this recipe uses"*. They are NonCommercial.
  The app itself had already left them unwired.
- "Money already committed" was a sentence with no number, while the website promised *"what closing it
  would cost"*.
- The rail's "What to tell the board" paragraph reads as a conclusion, not a draft.
- **The working copy has no `server.mjs`, tests or README.** The old project's copy had all three, so the
  two diverged. The statewide constants are asserted only by a suite the working copy does not carry.
- The recipe is not self-contained: it cites a separate design proposal and a catalogue file instead of carrying them, and names a
  `/publish` ingest the app never uses.
- The title carries "(Utilities, Energy & Telecom)".
- *"41 wired behaviours"* stays unverified (no suite in the working copy). The YoY move was **re-run 2026-10-29: households in bands 0–3 at 100/20 fell 4,997,745 → 3,040,820 (−39.2 %) on identical geography (264,137 blocks both years)**, so it reproduces; it stays warned and un-headlined.

**What changes for the private buyer:**

- The board paragraph becomes a **"Draft for build-plan review — position, not penetration"** export
  (matrix + block list CSV).
- The book slot stays greyed and local.
- Cost = committed money per location only.
- No measured-speed lane. Keyless catalogue basemaps (light pair).
- Three suites, `server.mjs` on 8122, a self-contained recipe.

### Honest scope

- **Two published classifications, crossed, never blended.** The rows are the CPUC's *regulator
  classification* (provider-reported advertised availability, EOY 2024). The columns are the CPUC's
  *subscription filing* bands. Neither is a measurement of service quality.
- **Take rate is banded, never precise.** "≤ 60 %" is allowed, "47 %" never. **Band 0 = "0 % or no data"**,
  ambiguous, and excluded from headlines by default.
- **The no-record row is first-class.** Its blocks carry no household count, because that count lives on
  the missing layer. It is shown as "not counted", never summed as zero.
- **Households are the census-2020 counts carried on the adoption layer** (`HH_2020`), not BSLs. Blocks and
  households are the universe, and locations are never mixed in (SR-2).
- **The FCC's National Broadband Map is unreachable to servers** (403 at two times of day). ACS B28002 is
  key-gated. The Fabric is licensed. The app runs on the CPUC's California republication and says so on
  screen (SR-3).
- **Not of record:** not the CPUC map of record, not a BEAD eligible-location list, not the operator's
  subscriber book, not a build-cost model or a forecast. On screen and on every export.
- **Write rule, answered.** Nothing needs a shared write. The adopted cell, toggles and a loaded
  subscriber book stay in the browser ("local — not shared") and leave only as an exported draft.
- **No live feed.** Every lane is a dated vintage (EOY 2024; EOY 2023 for the YoY), so EM-1…EM-3 do not
  apply. No EOY 2025 vintage was published as of 2026-10-29.
- **Market:** US-California, because the data is verifiable there. **English only**.

### Demo path (three moments, for §6)

1. **Orient:** Fresno County, EOY 2024, 100/20. The header names both kinds of claim and the vintage. The
   matrix shows households by CPUC class × adoption band, with the fourth row in amber.
2. **The aha:** the rail reads *funded 3,818 hh · revenue 64,137 hh · 16.8× · 85.9 % of the funded gap
   unmeasured*. Clicking the no-record row puts 675 blocks on the map. Toggling band 0 moves 16.8× to 17.5×
   and prints why. The money line shows $673 – $853 per household committed by CASF in the county
   (derived, a range) beside BEAD's state ≈ $5,248 per location.
3. **The export:** the matrix + block list *"Draft for build-plan review — position, not penetration"*,
   with the vintage and the not-of-record line, and the greyed book slot. **The close:** they load their
   own subscriber book on-prem.

### Leads for §2–§8 — all resolved in §2–§8

- Served × band 0 vs the no-record row (the Q6(a) inference) before any band-0 wording.
- The wireline no-legacy row source: whether it ships, how it is named, and how its mislabelled renderer
  value is handled.
- CASF money: the de-duplication rule (same project base name ⇒ households once; dollars a lower–upper
  range, because supplemental rows both add and restate) and the county rule (centroid-in), each asserted
  in the live suite (§4.7). RDOF: none in Fresno.
- Adoption 25/3 and Any **no longer return geometry** (Step 2): draw from the 100/20 layer or from the
  served-status geometry, joined on `GEOID20` (§4.2 — only two layers return geometry; all draw on one).
- Port **8122** (app), CDP **9122**, inside 8120–8129. Light theme (as v1). Map controls with the keyless
  light/dark pair. The matrix stays the navigation. Splitters move to the library's resizable panels where
  they fit.
- Reuse from N1/N2, restated in the recipe and never cited: the house vanilla pattern (`layers.mjs` +
  domain module + `server.mjs`), the three-suite harness, `drive.mjs` conformance per map, the
  attribution-collapse and restyle-loop fixes, and the phone fold.

### 1.1 Sibling collisions

Inside this category, the **grant application app** starts from one area the applicant draws and ends in
drafts shaped for a funding programme's attachments. It counts eligible **locations**, never adoption. That
forbids this app any drawn project area, any programme-shaped draft and any eligibility verdict. This app's
area is a whole county chosen from a list, and its only export is a build-plan review draft. The **tower
and wireless coverage app** counts locations in hexagonal cells against fixed-wireless claims and
registered structures. That forbids this app any hexagon grid, structure layer, distance rule or
fixed-wireless claim pane. This app works in census blocks and households only, and it alone shows
adoption. In turn, both siblings are forbidden its matrix, its bands and its no-record row.

In other sectors, a **marketing catchment and market-share app** speaks of penetration and share against a
customer's own sales. This app never states penetration without the customer's own book, and with none
loaded it says "position, not penetration". A **real-estate site-selection app** scores places, so this
app scores and ranks nothing. It counts the households in the matrix cell the user picks. A **financial
services lending or diligence app** may value a footprint, so this app gives no valuation, only
households, classes, bands and committed public money, each labelled.

**Verdict:** the pick holds and nothing invalidates it. Three reshapes for §2:

- **Cost = committed money per location**, derived from published CASF and BEAD totals, de-duplicated,
  labelled derived. Never a modelled build cost.
- **The coupling of the axes (FAQ Q6(a))** is stated beside the matrix, and Served × band 0 is tested
  before it is described.
- **A wireline no-legacy row source** is a candidate one-at-a-time switch, never blended. §2 rules on it.

## 2. UI design spec

`Template: open-design` — **"gap-matrix"** (a full-width cross-tab band over a map, a block table and a
reading rail; protected silhouette). Family: **compare / argue**. **Light** by default — the reading leaves
as a printed review sheet and two CSVs into a build-plan or investment packet, and the matrix depends on
comparing the areas of 19 differently sized cells, which low-alpha fills over a dark ground flatten. Dark is
first-class through the theme switch.

**Why no library template.** The subject is a disagreement between two published classifications of the
same census blocks, and the instrument for that is a cross-tab whose cells are selectable populations. No
library template is a cross-tab. The design invokes the freestyle charter once (the matrix, §2.8) with a
named `table` fallback that keeps the signature loop.

**The signature loop.** Pick a county → the matrix fills: **households by availability class (rows) ×
adoption band (columns)**, plus a fourth row for **blocks with no adoption record** → **click a cell → the
whole app adopts that population**: the map paints exactly those blocks, the reading rail recomputes, the
block table and provider list re-scope, the URL updates → the rail's two headline figures (*funded gap*,
*revenue gap*) are themselves clickable populations → switch what "adopted" means (100/20 · 25/3), which
availability reading defines the rows (all technologies · wireline, no legacy), the vintage (EOY 2024 ·
EOY 2023) or whether band 0 counts — each switch prints what it changed → **Draft ▾ → "Draft for
build-plan review — position, not penetration"** (matrix CSV + block list CSV + a printed review sheet).

**The three demo moments this must make possible.**
1. *Orient* — Fresno County opens on EOY 2024, all technologies, adoption at 100/20, band 0 excluded. The
   header names both kinds of claim and the vintage; the notice carries the not-of-record line; the matrix
   shows **298,608 households in 13,514 blocks**, the no-record row amber (**5,063 blocks — households not
   counted**); the map draws the county's blocks.
2. *The aha* — the rail reads **funded gap 3,818 hh (111 measured blocks of 786) · revenue gap 64,137 hh
   (2,357 blocks) · 16.8× · 85.9 % of the funded gap has no adoption record**. Click *unmeasured* → 675
   blocks on the map. Toggle band 0 → **66,645 hh · 17.5×**, with the reason printed. Switch the rows to
   *Wireline, no legacy* → **funded gap 2,555 blocks, 14,016 hh measured · revenue 55,319 hh · 3.9×** — the
   fibre builder's reading, never added to the first. The money line reads **CASF last-mile committed in
   the county: 8 projects · 7,954 households · $673–$853 per household (derived)**, beside BEAD
   California's **≈ $5,248 per location (state, derived)**.
3. *The export* — Draft ▾ writes the matrix CSV and the block list CSV, both headed *"DRAFT — for build-plan
   review — position, not penetration"*, with the not-of-record line and every vintage, and the review
   sheet prints on one page. The greyed book slot says what loading the customer's own subscriber counts
   would add (penetration), and that it stays in the browser.

### 2.0 The boundaries — rules this design is built inside

> This app reads public records and never writes to any of them. Nothing it does submits a challenge, files
> an application or reports availability. What you draw, select, import or shortlist stays in this browser,
> is marked "local — not shared", and leaves only as a file you export. Every coverage figure names whose
> claim it is (provider-reported, regulator classification, survey band, registration or propagation
> model), its vintage and its unit of count, and two kinds of claim are never combined into one number.
> Speed classes are the publisher's, never recomputed. Where the authoritative source is blocked or
> licensed, the app says which republication it shows and why. It is not a fibre design, routing or RF
> planning tool and never runs propagation. Every export is a draft labelled for the programme or purpose
> it feeds, carries the "not of record" line, and is not a filing. The map carries the standard map
> controls and the full keyless basemap catalogue, follows the light and dark theme, and never uses
> OpenFreeMap. California, English only.

The general rules that hold with it: **never the system of record** — no shared write path; the county,
the four switches, the adopted cell and a loaded subscriber book live in the browser (`sessionStorage`),
labelled **"local — not shared"**, and leave only through the draft. There is **no write-back** — nothing
of the customer's is changed, so none is documented. **Seeded state:** none — the app opens on public
records only; the book slot starts **empty, with its reason**. **Vintage** on every figure; "no data here"
is a designed state (§2.6). **No distance, no drive-time** — the unit is the census block and the county
is chosen from a list. **Never truncate silently** — the block table and provider list say `+N more`, and
a paged fetch that stops short fails loudly. **Keyless only.** **English only** (sweep row below).

**The sector rules, as this app binds them.**

| Rule | The rule here | On screen | In the export |
|---|---|---|---|
| **SR-1 Name the claim** | Rows = *regulator classification (CPUC)* — the CPUC's served classes from provider-reported advertised availability. Columns = *survey / filing band (CPUC)* — the CPUC's banded share of households with deployment that hold a residential fixed connection, from its own annual provider subscription collection. Context: CASF / FFA / RDOF footprints = *award record*; provider list = *provider-reported (advertised)*; money = *derived from award records*. **The matrix crosses the two kinds; no cell, KPI or colour blends them into one score** | Row header *"Availability — regulator classification (CPUC)"*, column header *"Adoption — survey / filing band (CPUC)"*; every rail figure says which axis it reads | A `sources` block naming each column's kind, publisher and vintage |
| **SR-2 Vintage + universe** | Units are **census blocks** and **households** (`HH_2020`, Census 2020, carried on the adoption layer). **Outer join on `GEOID20`**, availability first: every availability block survives; a block with no adoption record goes to the fourth row with **households "not counted"** (never 0). **Band 0 = "0 % or no data"** — coloured apart, excluded from headlines unless the band-0 switch is on, and the rule is printed. Locations are never shown or summed | Under the matrix: *"Blocks: availability layer (13,514) outer-joined to adoption layer (8,451) on GEOID20 · households = Census 2020 on the adoption layer · band 0 excluded from the gap figures"* | The same lines in the header; one row per block in the block list |
| **SR-3 Republication is said** | FCC National Broadband Map: **blocked to servers (403, 2026-10-28 and 2026-10-29)**; Census ACS B28002: **key-gated** (an HTML "Missing Key" page with HTTP 200); the Fabric: licensed; Ookla open data: **CC BY-NC-SA 4.0, NonCommercial — excluded from a sold demo**. The app shows **the CPUC's California republication, EOY 2024** (and EOY 2023), and says so | A sources line under the title, not a tooltip | First lines of both CSVs and the sheet |
| **SR-4 Not of record** | *"Not the CPUC map of record, not a BEAD eligible-location list, not the operator's subscriber book."* | Persistent notice under the header, never dismissible | First comment row of each CSV; footer of the sheet |
| **SR-5 Drafts in the purpose's shape** | **"Draft for build-plan review — position, not penetration"**: `DRAFT_build-plan-review_<county>_<source>_<tier>_<vintage>_matrix.csv` · `…_blocks.csv` · the review sheet (browser print → PDF) | Draft ▾ menu | `# DRAFT — for build-plan review — position, not penetration` first line |
| **SR-6 Thresholds as published** | Served ≥ 25/3 · Unserved < 25/3 · Priority Unserved < 10/1 are the CPUC's `Status` values, matched character for character; the wireline reading is the CPUC's own no-legacy layer; adoption tiers are the CPUC's layers (100/20, 25/3). **Nothing is re-derived from speeds** | Row labels are the publisher's value strings (never the wireline renderer's mislabel, T10) | Same strings in the `availability_class` column |
| **SR-7 Position, not penetration** | Adoption is **always a band** (*"> 40 % and ≤ 60 %"*), never a percentage point estimate. With no book loaded the app speaks of **position** only; the customer's **penetration** exists only after their own subscriber counts are loaded, labelled *local*. No forecast, no build cost, no valuation, no ranking | Book slot greyed with its reason; every band shown by its label | The draft's title; a `book` line *"not loaded"* or *"loaded locally — <n> blocks"* |

**Sibling devices this app must not carry.** The category's grant application app starts from one area the
applicant draws and ends in programme-shaped drafts with an accumulating tray of eligible locations: **no
drawn area, no programme-shaped draft, no eligibility verdict and no location count** appear here — this
app's area is a whole county from a list and its export is a build-plan review draft. The category's tower
and wireless coverage app counts locations in hexagonal cells against fixed-wireless claims and registered
structures: **no hexagon grid, no structure layer, no distance rule and no fixed-wireless claim pane**
here — this app works in census blocks and households and alone shows adoption. In other sectors, a
marketing catchment and market-share app speaks of penetration and share against a customer's own sales:
this app never states penetration without the customer's own book. A real-estate site-selection app scores
places: this app **scores and ranks nothing** — it counts the households in the cell the user picks, and
the block table is ordered by households, which it says. A financial-services lending or diligence app may
value a footprint: this app gives **no valuation**, only households, classes, bands and committed public
money, each labelled.

### 2.1 The skeleton

**Desktop (≥ 1280 px).** Header strip + notice across the top. **The reading rail runs from under the
header to the foot of the page** on the right (resizable 300–460 px, opens at 340). Left of it, stacked:
**the matrix band** (full width of the column, resizable 200–360 px high, opens at 250), **the map**
(flex), **the block table** (resizable 140–320 px, opens at 180). Each grip is the only divider between
the two regions it separates (no doubled border), drag- and arrow-key operable, double-click resets; the
dragged sizes are session state. The map's cluster sits top-right of the map, clear of the rail; the
legend card bottom-left; nothing overlays the matrix.

```
┌ HEADER: Underserved Gap & Take-Rate · County [Fresno ▾] · Availability [All technologies ▾] · "Adopted" means [100/20 ▾] · Vintage [EOY 2024 ▾] · [Band 0: excluded] · [Draft for build-plan review ▾] · ◐ ┐
├ NOTICE (persistent): Not the CPUC map of record, not a BEAD eligible-location list, not the operator's subscriber book.                                           ┤
│ Sources: CPUC map server — availability (regulator classification) and adoption (survey / filing band), EOY 2024 · FCC map blocked to servers (403) · ACS key-gated. │
├ THE MATRIX — households · cell area ∝ households · click = adopt · ←/→ step · Esc release ─────────────────────────────┬ READING RAIL ─────────────────────────┤
│                       Adoption — survey / filing band (CPUC), share of households with deployment                     │ THE ADOPTED POPULATION                │
│ Availability (CPUC)    0 % or no data ⚠  >0–20 %   >20–40 %   >40–60 %   >60–80 %    >80 %                           │  Fresno · all blocks · 298,608 hh     │
│  Served                    2,508      11,742     16,316     36,079     82,105    146,040                             │  in 13,514 blocks (5,063 not counted) │
│  Unserved                    119         298        103        108          ·         17                             │ ┌ FUNDED GAP ┐  ┌ REVENUE GAP ┐      │
│  Priority Unserved         3,038          50         85          ·          ·          ·                             │ │ 3,818 hh   │  │ 64,137 hh   │      │
│  No adoption record ⚠ ███ 5,063 blocks — households not counted (published only on the adoption layer) ███           │ │ 111 of 786 │  │ 2,357 blocks│      │
├══════════════════════════════════════════════ grip ══════════════════════════════════════════════════════════════════┤ └────────────┘  └─────────────┘      │
│ MAP — the adopted blocks                                                                          ┌ cluster ────┐   │  16.8× · different places            │
│   blue = can't buy (funded) · violet = won't buy (revenue) · amber = nobody measured              │+ − ⌂│☰ ▦ ◧ ⛶│   │  ◔ 85.9 % of the funded gap has      │
│   context: CASF / FFA awards (outline) · middle mile (line) · anchors (z ≥ 9)                    └─────────────┘   │     no adoption record (675 blocks)  │
│                                                                                                                     │ The axes are coupled (FAQ Q6(a)) ▸   │
│ ┌ LEGEND ─────────────────────┐                                                                                     │ Money already committed (derived) ▸  │
│ │ Served · Unserved · Priority │                                                                                    │ Providers reporting here ▸           │
│ │ No adoption record           │                                                                                    │ Your subscriber book ░ local ░ ▸     │
│ └──────────────────────────────┘                                                                                    │ Derivation ▸                         │
├══════════════════════════════════════════════ grip ══════════════════════════════════════════════════════════════════┤                                       │
│ BLOCK TABLE · 13,514 blocks · ordered by households · GEOID20 · class · band · households · CASF / FFA award · +N more │ [block detail]                       │
└──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┴───────────────────────────────────────┘
```

**1280 × 800.** Header 56 px + notice 52 px; matrix band 250 px; map ~ 900 × 300; table 180 px; rail 340 px.
Below 1240 px the scope switches wrap onto their own row rather than squeezing the title. **Phone
(≤ 640 px).** The header folds behind *Details ▾* (title, county and Draft stay visible); the notice wraps
and is never hidden; **the matrix survives intact** — it scrolls sideways inside its band and never
re-flows into a list (a matrix that has become a list is no longer an argument); the map takes 55 vh; the
rail and the table become a bottom sheet with three tabs — **Reading · Blocks · Sources**; grips hide.

### 2.2 The `AppLayout` sketch (for the record — the build ships the house vanilla pattern, §5)

```jsonc
{
  "version": "1",
  "theme": { "$ref": "§2.3 ThemeSpec" },
  "pages": [{
    "id": "gap", "type": "fixed",
    "header": { "kind": "flow-row", "children": [
      { "kind": "widget", "widget": { "id": "title",   "type": "text",   "props": { "as": "h1", "content": "Underserved Gap & Take-Rate" } } },
      { "kind": "widget", "widget": { "id": "county",  "type": "filter", "props": { "label": "County", "options": ["Fresno", "… 57 more (fetched live)"], "multiple": false } } },
      { "kind": "widget", "widget": { "id": "source",  "type": "filter", "props": { "label": "Availability", "options": ["All technologies (CPUC)", "Wireline, no legacy (CPUC)"], "multiple": false } } },
      { "kind": "widget", "widget": { "id": "tier",    "type": "filter", "props": { "label": "\"Adopted\" means", "options": ["100/20 Mbps", "25/3 Mbps"], "multiple": false } } },
      { "kind": "widget", "widget": { "id": "vintage", "type": "filter", "props": { "label": "Vintage", "options": ["EOY 2024", "EOY 2023"], "multiple": false } } },
      { "kind": "widget", "widget": { "id": "band0",   "type": "filter", "props": { "label": "Band 0", "options": ["excluded", "counted"], "multiple": false } } },
      { "kind": "widget", "widget": { "id": "draft",   "type": "menu",   "props": { "items": [
          { "label": "Draft for build-plan review — matrix (CSV)" },
          { "label": "Draft for build-plan review — block list (CSV)" },
          { "label": "Draft for build-plan review — review sheet (print / PDF)" } ] } } },
      { "kind": "widget", "widget": { "id": "theme",   "type": "theme-switch", "props": { "initial": "light" } } },
      { "kind": "widget", "widget": { "id": "notice",  "type": "text", "props": { "as": "p", "content": "Not the CPUC map of record, not a BEAD eligible-location list, not the operator's subscriber book. Sources: …" } } } ] },
    "root": { "kind": "row", "mode": "fixed", "style": { "height": "100%" }, "children": [
      { "kind": "column", "mode": "fixed", "style": { "flex": "1" }, "children": [
        { "kind": "panel", "dock": "top", "height": 250, "minHeight": 200, "maxHeight": 360, "title": "Households by availability class × adoption band", "children": [
          { "kind": "widget", "widget": { "id": "matrix", "type": "table", "dataSource": { "sourceId": "matrix" },
              "props": { "columns": ["row_label", "band_label", "blocks", "hh"], "oidField": "cell_key" } } } ] },
        { "kind": "section", "mode": "fixed", "style": { "flex": "1" }, "children": [
          { "kind": "widget", "widget": { "id": "map",    "type": "map", "props": { "config": { "$ref": "layers.json#gap" }, "mapControls": { "$ref": "§2.4" } } } },
          { "kind": "widget", "widget": { "id": "legend", "type": "legend", "props": { "title": "Availability class · CPUC · EOY 2024" } } } ] },
        { "kind": "panel", "dock": "bottom", "height": 180, "minHeight": 140, "maxHeight": 320, "title": "Blocks", "children": [
          { "kind": "widget", "widget": { "id": "blocks", "type": "table", "dataSource": { "sourceId": "adopted-blocks" },
              "props": { "columns": ["geoid20", "availability_class", "adoption_band", "households", "awards"], "oidField": "geoid20" } } } ] } ] },
      { "kind": "panel", "dock": "right", "width": 340, "minWidth": 300, "maxWidth": 460, "title": "Reading", "children": [
        { "kind": "widget", "widget": { "id": "adopted", "type": "kpi", "dataSource": { "sourceId": "reading" }, "props": { "label": "Households in the adopted cell", "unit": "households · Census 2020" } } },
        { "kind": "widget", "widget": { "id": "funded",  "type": "kpi", "dataSource": { "sourceId": "reading" }, "props": { "label": "Funded gap", "unit": "households in measured blocks" } } },
        { "kind": "widget", "widget": { "id": "revenue", "type": "kpi", "dataSource": { "sourceId": "reading" }, "props": { "label": "Revenue gap", "unit": "households · Served, ≤ 60 %" } } },
        { "kind": "widget", "widget": { "id": "unmeasured", "type": "gauge", "dataSource": { "sourceId": "reading" }, "props": { "label": "Funded gap with no adoption record", "unit": "% of blocks" } } },
        { "kind": "accordion", "children": [
          { "kind": "widget", "widget": { "id": "coupling",  "type": "text",  "props": { "content": "§2.6" } } },
          { "kind": "widget", "widget": { "id": "money",     "type": "table", "dataSource": { "sourceId": "money" } } },
          { "kind": "widget", "widget": { "id": "providers", "type": "table", "dataSource": { "sourceId": "providers" } } },
          { "kind": "widget", "widget": { "id": "book",      "type": "upload", "props": { "title": "Your subscriber book — local — not shared" } } },
          { "kind": "widget", "widget": { "id": "derivation","type": "text",  "props": { "content": "§2.6" } } } ] } ] } ] }
  }],
  "connections": [ "§2.5 — the table is the contract" ]
}
```

### 2.3 Theme — `ThemeSpec` and measured contrast

**Character.** A reviewer's worksheet: white paper, ink, tabular numerals. **Two hues carry the whole
argument** — **blue = can they buy** (availability, the funded gap) and **violet = do they buy** (adoption,
the revenue gap); no element uses one to mean the other, so a reader learns the distinction from colour
before reading a label. **Amber is reserved for absence** (the no-record row and the ambiguous band 0), so
the largest cell reads as a hole, not an alarm. Teal = committed public money (derived). Green = the
customer's own book (local).

```jsonc
"theme": {
  "mode": "light",
  "colors": { "primary": "#1d4ed8", "secondary": "#6d28d9", "success": "#2f6b3f", "info": "#0f6b5f",
              "warning": "#f59e0b", "danger": "#8e2a6b", "light": "#f4f6f8", "dark": "#0f141a" },
  "fonts": { "scale": "compact" },
  "variables": { "--strata-radius-md": "6px", "--strata-motion-base": "180ms",
                 "--strata-warning-text": "#9c4505" },
  "overrides": { "kpi": { "fontVariantNumeric": "tabular-nums" }, "table": { "fontVariantNumeric": "tabular-nums" } },
  "basemap": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" }
}
```

**Amber needs two values.** `#f59e0b` is right as a *fill*; as *text* on white it measures **2.15:1** —
so every text use takes `--strata-warning-text` (`#9c4505`), the same hue darkened. Every state is **text
plus colour** ("can't buy — funded gap", "won't buy — revenue gap", "nobody measured", "derived", "local —
not shared", "draft"). **Measured** 2026-10-29 (WCAG 2.x relative luminance; text on the opaque panel and
on the app background):

| Token | Role | Light | on panel `#ffffff` | on bg `#f4f6f8` | Dark | on panel `#171d25` | on bg `#0f141a` |
|---|---|---|---|---|---|---|---|
| `--fg` | text | `#17202a` | 16.45 | 15.19 | `#e6ebf0` | 14.13 | 15.42 |
| `--muted` | secondary, "local — not shared" | `#4f5b66` | 6.95 | 6.42 | `#a3adb8` | 7.45 | 8.13 |
| `--can` | availability · funded gap | `#1d4ed8` | 6.70 | 6.19 | `#8fb4ff` | 8.19 | 8.93 |
| `--does` | adoption · revenue gap | `#6d28d9` | 7.10 | 6.56 | `#c4a8ff` | 8.39 | 9.15 |
| `--absence-text` | no record · band 0 (text) | `#9c4505` | 6.43 | 5.93 | `#fbbf24` | 10.15 | 11.08 |
| `--money` | committed money (derived) | `#0f6b5f` | 6.39 | 5.89 | `#5eead4` | 11.46 | 12.50 |
| `--local` | your book, local tags | `#2f6b3f` | 6.37 | 5.88 | `#9fd3ac` | 10.00 | 10.91 |
| `--draft` | Draft menu, draft tag | `#8e2a6b` | 7.80 | 7.20 | `#f0a0d0` | 8.59 | 9.38 |
| `--accent` | buttons, focus | `#1f4e79` | 8.66 | 8.00 | `#7fb3ff` | 7.91 | 8.63 |
| notice | `--fg` on `--notice-bg` | `#17202a` on `#fff4d6` | 15.01 | | `#e6ebf0` on `#2b2616` | 12.58 | |
| button | `#ffffff` on light accent / `#0f141a` on dark accent | | 8.66 | | | 8.63 | |
| matrix cell ink on its tint | `--fg` on can `#dbe6fb` · does `#ebe2fb` · absence `#fdecc8` | | 13.10 · 13.16 · 14.11 | | `--fg` on `#1e2a44` · `#2a2142` · `#3a2e12` | 11.91 · 12.55 · 11.08 | |

**Worst case 5.88:1** (light `--local` on the background); every pair clears 4.5:1 in both modes. The
browser suite re-measures each pair (painted into a 1×1 canvas) and fails below 4.5:1. Matrix cells, rail
cards and the legend sit on **opaque** plates, never on the basemap.

**Matrix cells.** Area ∝ households (the square root of the share of the largest cell sets the side, so
area, not side, carries the magnitude); a cell's tint is its row's hue — Served cells take the violet tint
(the revenue axis is read in the Served row), Unserved / Priority cells the blue tint, band 0 and the
no-record row the amber tint with a diagonal hatch; the adopted cell takes a 3 px `--accent` ring. A cell
with 0 households prints `·`, never `0` and never blank.

**Map colours (both themes; halos change).** Adopted blocks fill by the adopted row's hue at alpha 40/255
(blue `#1d4ed8` · violet `#6d28d9` · amber `#f59e0b`), 0.5 px outline of the same hue at alpha 160; with
nothing adopted, every block fills by its row (same three hues, alpha 28). Context: CASF last-mile awards
outline `#0f6b5f` 1.5 px, FFA awards dashed `#0f6b5f` 1 px, RDOF areas dotted `#0f6b5f` 1 px; the
middle-mile line `#4f5b66` 1.5 px; anchors `esriSMSCircle` 5 px `#4f5b66` (z ≥ 9, the layer's own scale
limit); county outline `#17202a` 1.5 px. Block fills stay at low alpha so overlapping context lines stay
readable.

### 2.4 Map controls — **mandatory**

One map. It mounts the standard controls with `mountMapControls`.

```jsonc
"mapControls": {
  "basemap": {
    "initial": "vt-gray",
    "recommendedExtras": ["usgs-imagery", "usgs-imagery-topo", "vt-muted"],
    "theme": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" }
  },
  "tools": {},
  "scale": false
}
```

| Requirement | This app |
|---|---|
| Package | `@strata/map-controls` **1.0.4**, **vendored** into `app/map-controls/` with `strata/packages/map-controls/scripts/vendor.mjs <app>`; `check-drift.mjs <app>` prints **OK**; never edited |
| Cluster | Top-right of the map: **zoom in · zoom out · home \| layers · basemap · legend · full screen** — never reordered, hidden or removed. **Home** fits the adopted population (the county with nothing adopted). The map is never narrower than 520 px on desktop, so the cluster and a drawer fit beside the rail |
| Basemap catalog | The **full keyless catalog** in the gallery — *Follow the theme* · *Recommended* · *More basemaps* (OpenStreetMap · Esri · USGS · CARTO, licence-tagged). Never trimmed or replaced |
| `recommendedExtras` (3) | `usgs-imagery` — see whether a block is farmland, a subdivision or a trailer park before reading its band (USGS, public domain); `usgs-imagery-topo` — imagery with roads and names, to place a block by town; `vt-muted` — a second quiet vector ground for the review sheet's screenshots. All keyless; the Recommended 8 already hold `osm`, `vt-gray` and the Esri greys |
| Theme pair | **`vt-gray` / `vt-gray-dark`** — a quiet ground under a low-alpha block choropleth and three hues; chosen against `osm` / `osm-dark` by screenshot in §6. The authored basemap wins on mount; light ↔ dark swaps the pair; an explicit pick outranks the theme |
| OpenFreeMap | **Never.** No request to it may appear in the network log (§6) |
| Tools | **None.** No `search` (the question is always asked by county, chosen from the list); no `measure` (no distance is read); no `draw` (the area is a county, never a drawn polygon — the grant app's device); no `locate`; no `print` tool (the review sheet is the Draft menu's third item, a full-page print, not a PNG of the view) |
| Scale bar | **Off** — no figure in this app is read as a distance off the map |
| Drawer | Resizable 260–520 px, arrow-key operable; opens beside the cluster, never over the rail |
| Esc | `if (controls.escape()) return;` first (popup → drawer), then the app's steps: close the Draft menu → clear a legend isolate → release the adopted cell. **Esc never clears a loaded book** (only *Clear book* does, with a confirm) |
| Layers | One `LayerDescriptor` per layer, top first, each with `about` (what · kind · publisher · vintage · coverage), `services` (URL for *Technical details*), legend HTML and `zoomTo()`: `adopted-blocks` · `blocks` · `casf-awards` · `ffa-awards` · `rdof` · `middle-mile` · `anchors` · `income` (off) · `county`. A layer's real state is named: **off · N in view · none in this county · not drawable** (T7) |
| Clicks | Identify on a block → the block popup (§2.6) and the matrix rings the block's cell (the loop runs both ways) |
| Labels | `text-font: DEFAULT_TEXT_FONT`; no app `setGlyphs` |
| Map | `transformRequest: basemapTransformRequest(catalog)`; `topLayers: ["flash", "adopted-blocks"]` |
| Conformance | `drive.mjs` runs `runMapControlsConformance` `({ tools: {}, expect: { minLayers: 6, scale: false } })` |

### 2.5 Connections — the wiring contract (floor 3; this app wires 13)

| # | from | trigger | to | action | options | What the reader sees | React path today |
|---|---|---|---|---|---|---|---|
| 1 | `county` | `filterChange` | `matrix`, `map`, rail, `blocks`, `providers`, `money` | `filter` + `zoomTo` | `{ fips }` — Fresno built; others fetched live (§5.2) | Everything re-scopes; the map frames the county | `filter`, `zoomTo` dispatchers ship |
| 2 | `source` | `filterChange` | `matrix`, rail, `blocks`, `map` | recompute (app-local) | `{ source: "all" \| "wireline" }` | The rows are rebuilt from the other availability layer; a line names it; blocks absent from it are counted (§2.6) | one `filter` per emitter; recompute app-local |
| 3 | `tier` | `filterChange` | `matrix`, rail, `blocks`, `map` | recompute (app-local) | `{ tier: "100_20" \| "25_3" }` | The columns re-band; the *"25/3 and any-speed are one dataset"* line shows on 25/3 | app-local |
| 4 | `vintage` | `filterChange` | `matrix`, rail, `blocks`, `map` | recompute (app-local) | `{ vintage: "2024" \| "2023" }` | Both axes switch year together; a persistent line names the renamed field and the undrawable blocks (§2.6) | app-local |
| 5 | `band0` | `filterChange` | rail | recompute (app-local) | `{ band0: "excluded" \| "counted" }` | Revenue gap and ratio move (Fresno 64,137 → 66,645 · 16.8× → 17.5×) and a warning prints | app-local |
| 6 | `matrix` | `categorySelect` | `map`, rail, `blocks`, `providers` | `filter` | `{ field: "cell_key", value: "<row>\|<band>" }` | **The signature loop**: the map paints the cell's blocks, the rail and table re-scope | `filter` dispatcher ships; `table` `rowSelect` is the fallback emitter |
| 7 | rail KPI | `categorySelect` | `map`, `matrix`, `blocks` | `filter` | `{ value: "@funded" \| "@revenue" \| "@unmeasured" }` | Clicking a headline maps its population — the number is the navigation | app-local named selections |
| 8 | `map` | `featureSelect` (a block) | `matrix`, `map` | highlight + popup (app-local) | `{ geoid20 }` | The block's popup opens; the matrix rings its cell | identify → popup is built in |
| 9 | `blocks` | `rowSelect` | `map` | `zoomTo` + `flash` | `{ layerId: "adopted-blocks", geoid20, maxZoom: 15 }` | The map frames and flashes the block | `AttributeTablePanel` emits `source:"table"` |
| 10 | legend | `categorySelect` | `map` | `filter` | `{ isolate: <class> }` (click hides · shift-click isolates · Esc clears) | The map narrows; **the matrix, rail and adopted cell do not change** — a hint says so | `filter` dispatcher ships |
| 11 | `book` | `recordsChange` | rail, `blocks`, `matrix` | recompute (app-local) | `{ rows: [{ geoid20, subscribers }] }` | The book slot turns live: *your subscribers ÷ households* per cell, labelled local, beside — never inside — the CPUC figures | `upload` publishes an output; `OutputRegistry` emits `recordsChange` |
| 12 | `matrix` | `recordsChange` | — | `setUrlParam` | `{ keys: ["county", "source", "tier", "vintage", "band0", "cell"] }` | The view round-trips in the URL (the book never does) | dispatcher ships |
| 13 | `draft` | `buttonClick` | — | `export` (app-local) | `{ what: "matrix" \| "blocks" \| "sheet" }` | The draft downloads or the sheet prints (§5.7) | `export` has no dispatcher; app-local |

(Theme ↔ basemap is built into the controls; not a connection.)

**Keyboard.** `←` / `→` step the adopted cell through the populated cells **in household order** · `↑` /
`↓` move the block-table selection · `L` `B` `G` `F` the map's
keys · `Esc` unwinds one step per press (§2.4). **Deep link:** `?county=&source=&tier=&vintage=&band0=&cell=`
(`cell` is a `cell_key` or `@funded` / `@revenue` / `@unmeasured`).

### 2.6 The matrix, the reading rail, the popup, the book and the designed states

**The matrix.** Rows, top to bottom: `Served` · `Unserved` · `Priority Unserved < 10 Mbps Down / 1 Mbps Up`
(displayed *"Priority Unserved (< 10/1)"*, the value string in the tooltip and the export) · **No adoption
record** (a single cell spanning the six bands — its blocks have no band by definition). Columns, left to
right: the CPUC's six band labels verbatim — *0 % or no data* · *> 0 % and ≤ 20 %* · *> 20 % and ≤ 40 %* ·
*> 40 % and ≤ 60 %* · *> 60 % and ≤ 80 %* · *> 80 %*. Each cell prints households and, on hover, blocks.
The no-record cell prints **blocks** and *"households not counted"*. Beside the matrix, one line names the
row source, the tier and the vintage.

**The rail, top to bottom.**
- **The adopted population** — its label (*"Served × > 40 % and ≤ 60 %"* or *"the funded gap"*), households
  and blocks; for the no-record row *"N blocks — households not counted: the count is published only on the
  adoption layer, which does not carry these blocks."*
- **Funded gap** (blue) — *households in Unserved + Priority blocks that carry an adoption record*, with
  *"M of N blocks measured"* beneath. **Revenue gap** (violet) — *households in Served blocks at ≤ 60 %
  (bands 1–3; band 0 excluded)*. The **ratio** between them, with *"different places"* (the two never share a
  block). Both figures are clickable populations (connection 7).
- **Unmeasured** gauge (amber) — *share of funded-gap blocks with no adoption record* (thresholds 25 / 60 %).
- **The axes are coupled (CPUC FAQ Q6(a))** — *"A block counts as deployed only if a provider shows at least
  one subscriber in it. So availability already depends on subscription: at 25/3 no Served block is in band 0
  (Fresno: 0 of 8,340 measured Served blocks); at 100/20, 116 Served blocks (2,508 households) are in band
  0 — they may have 25/3 subscribers but none at 100/20, or no data. Band 0 is never read as 'nobody
  subscribes'."* The 25/3 sentence prints the live count for the county.
- **Money already committed (derived)** — CASF last-mile awards whose polygon **centroid lies in the
  county**: projects (rows grouped by base name, T11), households (once per project — the largest
  `HOUSEHOLDS` among its rows), dollars as a **range** — *lower* = each project's largest single
  `GRANTAMT`, *upper* = the sum of its rows — and the per-household range. Then *"FFA: N awards touch the
  county; the layer carries no amounts"*, *"RDOF: none in this county"* or its locations and support, and
  *"BEAD California: $1.42 B for 270,571 locations ≈ $5,248 per location (state figure, derived; NTIA
  approval 17 Jul 2026, CPUC Res. T-17920)"*. A row list (project · resolution · approval date · amount ·
  households) sits under a disclosure. Never a build cost, never a county BEAD figure.
- **Providers reporting here** — distinct `DBA` × technology × consumer/business from the CPUC's provider
  polygons that intersect the county, *provider-reported (advertised)*, capped at 30 with `+N more`.
- **Your subscriber book** — greyed with *"Position, not penetration. Load your own subscriber counts by
  block (`geoid20,subscribers` CSV) to see penetration per cell. The file stays in this browser — local —
  not shared."* Loaded: a third line in each cell (*your subs ÷ households*, labelled *local*; a cell the book does not
  touch reads *0 local*, no denominator — TC.22), a rail line
  *"your book: N blocks matched, M not in this county (listed)"*, and *Clear book* (with a confirm). Identity
  columns (names, addresses, account numbers) are dropped before anything reads the file and the dropped
  column names are printed. The book never changes a CPUC figure and never goes into the URL.
- **Derivation** — the four sentences of SR-2, the row source, tier and vintage, the fetch time, and the
  three gated sources with their status codes.

**The block popup.** *GEOID20* · *Availability: <value string> — regulator classification (CPUC, EOY 2024)*
· *Adoption: <band label> — survey / filing band (CPUC)* or *no adoption record* · *Households: N (Census
2020)* or *not counted* · *CASF / FFA award: <project> (<resolution>)* or *none* · *your subs: n (local)*
when a book is loaded. Never a band integer, never a percentage; values escaped.

**Designed states.**

| State | What the reader sees |
|---|---|
| First paint, data loading (a county not built) | Matrix skeleton with *"Fetching 3 availability classes and the adoption layer — page n of m"*; rail figures `—`; `aria-busy` |
| A paged fetch stops short (`exceededTransferLimit` with fewer rows, or an ArcGIS error inside a 200) | **Error, not a smaller gap:** *"The CPUC server stopped at row N of M — figures withheld"*; Retry |
| CPUC server unreachable | *"The CPUC map server did not answer (n s). Built counties still open from the saved extract (fetched <date>)."* |
| Wireline row source | Line: *"Rows: wireline, no legacy technology (cable DOCSIS 3.0+ or fibre) — CPUC EOY 2024. N blocks on the all-technology map are not on this layer — not counted in any row."* (Fresno 194) |
| EOY 2023 vintage | Persistent line: *"EOY 2023: the adoption field is ACAT_100_20 (EOY 2024: ACAT_10020). Blocks drawn on EOY 2024 geometry (same Census 2020 blocks); N 2023 blocks have no 2024 geometry — counted, not drawn."* (Fresno 32) |
| EOY 2023 + wireline | Line: *"The EOY 2023 wireline layer publishes no Unserved class — that row is empty by the publisher's choice."* |
| 25/3 tier | Line: *"25/3 and any-speed adoption are one dataset (identical bands statewide) — any-speed is not offered."* |
| Band 0 counted | Warning line in amber: *"Band 0 = 0 % or no data. Counting it adds N households to the revenue gap (ratio a× → b×)."* |
| Adopted cell with 0 households | *"No blocks in this cell for <county>."* — the map shows the county outline only |
| No CASF award in the county | *"No CASF last-mile award has its centroid in <county>."* |
| No RDOF area | *"RDOF: none in this county (264 areas statewide, in 18 counties)."* |
| Book not loaded / loaded / rejected rows | greyed slot with its reason / live lines / *"n rows rejected: <row>: <reason>"* |
| Funded gap 0 | Ratio `—` with *"no funded gap in this county — no ratio"* |
| Phone | Matrix scrolls sideways intact; *Reading · Blocks · Sources* sheet |

### 2.7 Capability sweep

| Capability | Used? | Why |
|---|---|---|
| Cross-tab matrix (`open-design`, §2.8) | **The signature** | the argument is a cross-tab |
| `map` + `mapControls` | One map; §2.4 | constraint |
| KPIs + gauge bound to one `reading` source | Yes | headline figures that are also navigation |
| Table (`AttributeTablePanel` shape) | The block table, the money rows, the providers | export source |
| Legend (filters the map only) | Yes | SR-1 per layer |
| Filters (county, source, tier, vintage, band 0) | Yes, in the header strip | scope |
| Popup (ESRI `popupInfo` shape) | Block popup | the loop's reverse path |
| `upload` (the customer's book) | Yes, local | SR-7 |
| Resizable regions (rail, matrix band, table) | Yes | panels resizable by default |
| Search · Measure · Draw · Locate · Print tool | No | §2.4 |
| Time slider | No | two vintages are not a series; they switch together |
| Swipe | No | it compares two views of the same thing; these vintages differ by a renamed field and a re-report |
| Charts | No | the matrix is the chart; a bar of the same 19 cells would duplicate it |
| Hexbin / hotspot / weighted overlay | No | density and scores answer other questions; a score is the invented number this app refuses |
| Editing / write-back | No | nothing of the customer's to write (§2.0) |
| Live feed / polling | No | every lane is a dated vintage |
| "Ask the map" AI | No | off in this release |
| **i18n / bilingual — deliberately not used: English-only product decision** | No | English only |

### 2.8 New-widget blocks — each ships with its fallback

- **`gap-matrix`** — a clickable cross-tab where cell area encodes households and a cell is a selectable
  population (`categorySelect` with `{ field: "cell_key" }`). *Fallback:* a `table` over the `matrix` source
  (19 rows: row label · band label · blocks · households) whose `rowSelect` carries the same `cell_key`, so
  the signature loop is unchanged. The vanilla build ships the matrix as app HTML (a CSS grid of buttons).
- **Coupling and derivation notes** — `text` widgets filled from the reading. *Fallback:* none needed.
- **Money range** — a `table` with a two-row footer (lower, upper). *Fallback:* the same in `text`.

## 3. Data sources

Fourteen bound sources, all keyless, all on the CPUC's ArcGIS server (one host). Every layer answered
`Access-Control-Allow-Origin` echoing the request's `Origin` (probed as `http://localhost:8122`) on
2026-10-29 (§4), so the browser reads them directly and `server.mjs` opens no sockets. **No layer declares
`objectIdField`** — each has an OID-typed `OBJECTID`, read from `fields` and never assumed, and **no
selection is OID-keyed: blocks are selected on `GEOID20`** (T1). Every geometry request asks `outSR=4326`
(the server is `wkid 102100`). Every county filter is `SUBSTRING(GEOID20,1,5)='<fips>'` (T8).

`…` = `https://cpuc2016.westus.cloudapp.azure.com/arcgis/rest/services/CPUC`.

| # | Role (layer id) | Authority · kind | URL | Fields bound | Vintage | Empty state | Traps |
|---|---|---|---|---|---|---|---|
| D1 | **Availability, all technologies** — rows; **the only block geometry** (`blocks`) | CPUC · regulator classification | `…/CPUC_EOY_2024_Fixed_Consumer_Served_Status/MapServer/0` | `GEOID20` + geometry; hidden filter-only `Status` (3 values) · 390,743 · Fresno 13,514 | EOY 2024 | — | T1 T2 T6 T7 T9 |
| D2 | **Availability, wireline no legacy** — alternative rows | CPUC · regulator classification | `…/CPUC_EOY_2024_Wireline_Consumer_Served_Status_NoLegacy/MapServer/0` | `GEOID20`; hidden `Status` · 385,461 · Fresno 13,320 · **no geometry** | EOY 2024 | blocks absent ⇒ counted, §2.6 | T2 T7 T10 |
| D3 | **Adoption at 100/20** — columns (default) | CPUC · survey / filing band | `…/CPUC_EOY_2024_Broadband_Adoption_100_20/MapServer/0` | `GEOID20` `NAMELSAD20` `HH_2020` `ACAT_10020` · 264,137 · Fresno 8,451 | EOY 2024 | no record ⇒ fourth row | T3 T5 T6 |
| D4 | **Adoption at 25/3** — columns (switch) | CPUC · survey / filing band | `…/CPUC_EOY_2024_Broadband_Adoption_25_3/MapServer/0` | `GEOID20` `HH_2020` `ACAT_253_New` · 264,137 · **no geometry** | EOY 2024 | as D3 | T3 T4 T5 T7 T15 |
| D5 | **Availability, all technologies, EOY 2023** | CPUC · regulator classification | `…/CPUC_EOY_2023_Fixed_Consumer_Served_Status/MapServer/0` | `GEOID20`; hidden `Status` · 388,012 · Fresno 13,202 · **no geometry** | EOY 2023 | as D1 | T2 T7 **T8** |
| D6 | **Adoption at 100/20, EOY 2023** | CPUC · survey / filing band | `…/CPUC_EOY_2023_Broadband_Adoption_100_20/MapServer/0` | `GEOID20` `HH_2020` **`ACAT_100_20`** · 264,137 · **no geometry** | EOY 2023 | as D3 | T5 T7 |
| D7 | **Wireline no legacy, EOY 2023** (vintage + wireline) | CPUC · regulator classification | `…/CPUC_EOY_2023_Wireline_Consumer_Served_Status_NoLegacy/MapServer/0` | `GEOID20`; hidden `Status` · 380,853 · Fresno 12,917 · no Unserved class | EOY 2023 | §2.6 | T2 T10 |
| D8 | **CASF last-mile awards** (`casf-awards`, money) | CPUC · award record | `…/CPUC_EOY_2024_Broadband_Grants/MapServer/1` | `PROJNAME` `PROVNAME` `GRANTAMT` `HOUSEHOLDS` `APPRDATE` `RESOLUTION` `TECHNOLOGY` · 90 | as published | none ⇒ §2.6 | T11 T12 |
| D9 | **FFA awards** (`ffa-awards`) | CPUC · award record | `…/CPUC_EOY_2024_Broadband_Grants/MapServer/5` | `Awardee_Name` `Name` `Award_Status` · 122 · **no amount field** | as published | none ⇒ "none" | — |
| D10 | **RDOF Phase I** (`rdof`) | FCC auction, republished by the CPUC · award record | `…/CPUC_RDOF_Phase_I_Winners/MapServer/0` | `applicant` `county` `census_id` `locations` `assigned_support` · 264 areas · 26,240 locations · $4,552,860.92 | as published | none in county ⇒ §2.6 | T9 |
| D11 | **Provider polygons** (rail list only) | providers, republished by the CPUC · provider-reported (advertised) | `…/CPUC_EOY_2024_Provider_Identify/MapServer/0` | `DBA` `TechCode` `Busconsm` · 1,685 · ∩ Fresno 276 | EOY 2024 | none ⇒ "no provider polygon" | T1 |
| D12 | **Middle mile (proposed)** (`middle-mile`) | California, republished by the CPUC · plan | `…/CPUC_CDT_Middle_Mile_Network/MapServer/0` | `DataSource` · 1 polyline (statewide) | as published | — | — |
| D13 | **Community anchor institutions** (`anchors`) | CPUC · inventory | `…/CPUC_EOY_2024_Community_Anchor_Institutions/MapServer/0` | `ANCHORNAME` `CAICAT` · 100,374 · ∩ Fresno 2,731 · `minScale 500000` | EOY 2024 | zoomed out ⇒ "zoom in to see anchors" | T16 |
| D14 | **Counties** (`county`, the selector) and **median income** (`income`, off) | Census 2020 / ACS, republished by the CPUC | `…/CPUC_EOY_2024_Political_Boundaries/MapServer/0` · `…/CPUC_EOY_2024_Median_HH_Income/MapServer/0` | `NAME20` `GEOID20` `HH_2020` · 58 · income `MHI_Int` · 25,586 block groups · ∩ Fresno 674 | Census 2020 / ACS 2018–22 | — | T1 |

**Proprietary lane (the customer's own).** The **subscriber book** (`geoid20,subscribers` CSV, block level)
→ the book slot, local, **empty with its reason** until loaded (§2.6). A location-level book is out of
scope: the app does not mix locations into a block universe (SR-2).

**Gated or excluded — labelled, never substituted.** **FCC National Broadband Map** (`broadbandmap.fcc.gov`,
page and download API): **403** to servers on 2026-10-28 and 2026-10-29 at two times of day. **Census ACS
B28002** (household internet subscriptions): an unkeyed call answers **HTTP 200 with an HTML page titled
"Missing Key"** — not data (T18). **The Fabric**: licensed. **Ookla open data**: reachable but **CC BY-NC-SA
4.0 (NonCommercial)** → excluded from a sold demo. The app runs on the CPUC's California republication and
says so (SR-3).

**Not bound, and why.** CASF eligible locations (a location universe — the grant application app's lane;
SR-2 forbids mixing locations with blocks). The CPUC's fixed downstream-maximum layer (its block key is
`BlockCode`, not `GEOID20` — a `GEOID20` join matches nothing and reports success; and a speed figure invites
re-deriving classes, which SR-6 forbids). The 855-layer provider drill-down service (never enumerated; the
provider polygons are its summary). The CPUC's FCC fixed-availability layers on H3 cells (the tower app's
grid). Adoption at "any speed" (identical to 25/3 — T4).

## 4. Verify — commands and literal responses

Probed **2026-10-29 14:22–14:36 UTC** by Node 20 scripts (built-in `fetch`, paging `resultOffset` +
`resultRecordCount=2000` until `exceededTransferLimit` is false; an ArcGIS `error` inside a 200 throws) with
`Origin: http://localhost:8122` and a browser User-Agent. The join is the outer join of §2.0 SR-2:
availability fetched **one paged query per `Status` value** (T2), adoption paged with
`GEOID20,NAMELSAD20,HH_2020,HU_2020,POP_2020,<band field>`, availability blocks kept, adoption-only blocks
counted as orphans. Statewide figures are from the same code, run once on 2026-10-29 (22 min, 655 k rows).
**Provider names are left out of these pastes** except where a figure needs the project name.

### 4.1 Every bound layer — metadata and count (T1)

```
served-2024: 200 · ACAO http://localhost:8122 · "Fixed Consumer Served Status" Feature Layer esriGeometryPolygon · objectIdField null · OID-by-type OBJECTID · maxRecordCount 2000 · minScale 0
   fields: OBJECTID, Shape, GEOID20
   count(1=1) 390743 · count(GEOID20 LIKE '06019%') 13514
   renderer uniqueValue on Status: [["Priority Unserved < 10 Mbps Down / 1 Mbps Up","Priority Unserved < 10 Mbps Down / 1 Mbps Up"],["Unserved","Unserved < 25 Mbps Down / 3 Mbps Up"],["Served","Served >= 25 Mbps Down / 3 Mbps Up"]]
wireline-nolegacy-2024: 200 · ACAO http://localhost:8122 · "Wireline Consumer Served Status - No Legacy Tech" Feature Layer esriGeometryPolygon · objectIdField null · OID-by-type OBJECTID · maxRecordCount 2000 · minScale 0
   fields: OBJECTID, GEOID20
   count(1=1) 385461 · count(GEOID20 LIKE '06019%') 13320
   renderer uniqueValue on Status: [["Served","Served >= 25 Mbps Down / 3 Mbps Up"],["Priority Unserved < 10 Mbps Down / 1 Mbps Up","Unserved < 25 Mbps Down / 3 Mbps Up"]]
adoption-100-20-2024: 200 · ACAO http://localhost:8122 · "Broadband Adoption - 100/20 Mbps (Federal Standard)" Feature Layer esriGeometryPolygon · objectIdField null · OID-by-type OBJECTID · maxRecordCount 2000 · minScale 0
   fields: OBJECTID, Shape, GEOID20, NAMELSAD20, SQMI_GIS, POP_2020, HH_2020, HU_2020, ACAT_10020, Shape_Length, Shape_Area
   count(1=1) 264137 · count(GEOID20 LIKE '06019%') 8451
   renderer uniqueValue on ACAT_10020: [["0","0% or No Data"],["1","> 0% and <= 20%"],["2","> 20% and <= 40%"],["3","> 40% and <= 60%"],["4","> 60% and <= 80%"],["5","> 80%"]]
adoption-25-3-2024: 200 · ACAO http://localhost:8122 · "Broadband Adoption - 25/3 Mbps" Feature Layer esriGeometryPolygon · objectIdField null · OID-by-type OBJECTID · maxRecordCount 2000 · minScale 0
   fields: OBJECTID, GEOID20, NAMELSAD20, ALAND20, AWATER20, SQMI_GIS, POP2023, HH2023, POP_2020, HH_2020, HU_2020, CASF_EL_LOC, ACAT_253_New
   count(1=1) 264137 · count(GEOID20 LIKE '06019%') 8451
adoption-any-2024: 200 · ACAO http://localhost:8122 · "Broadband Adoption - Any Available Speed" Feature Layer esriGeometryPolygon · objectIdField null · OID-by-type OBJECTID · maxRecordCount 2000 · minScale 0
   fields: OBJECTID, GEOID20, NAMELSAD20, ALAND20, AWATER20, SQMI_GIS, POP2023, HH2023, POP_2020, HH_2020, HU_2020, ACAT_ANY
   count(1=1) 264137 · count(GEOID20 LIKE '06019%') 8451
served-2023: 200 · ACAO http://localhost:8122 · "Fixed Consumer Served Status" Feature Layer esriGeometryPolygon · objectIdField null · OID-by-type OBJECTID · maxRecordCount 2000 · minScale 0
   fields: OBJECTID, Shape, GEOID20
   count(1=1) 388012 · count(GEOID20 LIKE '06019%') 0          ← T8
adoption-100-20-2023: 200 · ACAO http://localhost:8122 · "Broadband Adoption - 100/20 Mbps (Federal Standard)" Feature Layer esriGeometryPolygon · objectIdField null · OID-by-type OBJECTID · maxRecordCount 2000 · minScale 0
   fields: OBJECTID, GEOID20, NAMELSAD20, ALAND20, AWATER20, SQMI_GIS, POP_2020, HH_2020, HU_2020, ACAT_100_20
   count(1=1) 264137 · count(GEOID20 LIKE '06019%') 8451
casf-last-mile: 200 · ACAO http://localhost:8122 · "CASF Approved Last-Mile Projects" Feature Layer esriGeometryPolygon · objectIdField null · OID-by-type OBJECTID · maxRecordCount 2000 · minScale 0
   fields: OBJECTID, Shape, PROVNAME, DBA, FRN, PROJNAME, PROJTYPE, TECHNOLOGY, DOWNSTREAM, UPSTREAM, HOUSEHOLDS, APP_DATE, APPTYPE, REQAMT, APPRSTAT, APPRDATE, GRANTAMT, FUNDLEVEL, RESOLUTION
   count(1=1) 90
ffa-awarded: 200 · ACAO http://localhost:8122 · "Federal Funding Account Projects Awarded" Feature Layer esriGeometryPolygon · objectIdField null · OID-by-type OBJECTID · maxRecordCount 2000 · minScale 0
   fields: OBJECTID, Shape, Awardee_Name, Name, Award_Status, Shape_Length, Shape_Area
   count(1=1) 122
rdof: 200 · ACAO http://localhost:8122 · "RDOF Phase 1 Winners - by Bidding Entity" Feature Layer esriGeometryPolygon · objectIdField null · OID-by-type OBJECTID · maxRecordCount 10000 · minScale 0
   fields: OBJECTID, Shape, round, bidder, frn, tier, latency, price_point_bid, min_scale_pct, implied_support_bid, bid_id, my_assigned_status, assigned_support, price_point_assigned, county, census_id, locations, assigned_support_type, reserve, reserve10, Shape_Length, Shape_Area, applicant, app_frn
   count(1=1) 264
providers: 200 · ACAO http://localhost:8122 · "CA_Broadband_Availability_Aggregate" Feature Layer esriGeometryPolygon · objectIdField null · OID-by-type OBJECTID · maxRecordCount 2000 · minScale 0
   fields: OBJECTID, Shape, DBA, TechCode, MaxAdDn, MaxAdUp, Business, MaxDnTier, MaxUpTier, MinDnTier, MinUpTier, Contact, Shape_Length, Shape_Area, Busconsm, MINDOWN, MINUP, Service_Type
   count(1=1) 1685
anchors: 200 · ACAO http://localhost:8122 · "Community Anchor Institutions" Feature Layer esriGeometryPoint · objectIdField null · OID-by-type OBJECTID · maxRecordCount 2000 · minScale 500000
   fields: OBJECTID, Shape, ANCHORNAME, ADDRESS, CITY, STATE, ZIP, LATITUDE, LONGITUDE, CAICAT
   count(1=1) 100374
income: 200 · ACAO http://localhost:8122 · "Median Household Income - Census Data" Feature Layer esriGeometryPolygon · objectIdField null · OID-by-type OBJECTID · maxRecordCount 2000 · minScale 0
   fields: OBJECTID, SHAPE, GEOID20, NAMELSAD20, SQMI_GIS, POP_2020, HH_2020, HU_2020, FedPovLvl, MHI_Int, PCAP_INC, SHAPE_Length, SHAPE_Area
   count(1=1) 25586
counties: 200 · ACAO http://localhost:8122 · "Counties" Feature Layer esriGeometryPolygon · objectIdField null · OID-by-type OBJECTID · maxRecordCount 2000 · minScale 0
   fields: OBJECTID, SHAPE, GEOID20, NAME20, ALAND20, AWATER20, AREA_SQMI, POP_2020, HH_2020, HU_2020, SHAPE_Length, SHAPE_Area
   count(1=1) 58
middle-mile: 200 · ACAO http://localhost:8122 · "CA Proposed Statewide Middle-Mile" Feature Layer esriGeometryPolyline · objectIdField null · OID-by-type OBJECTID · maxRecordCount 2000 · minScale 0
   fields: OBJECTID, Shape, Shape_Length, DataSource
   count(1=1) 1
∩ Fresno county polygon (POST, esriSpatialRelIntersects): providers 276 · anchors 2731 · income 674 · middle-mile 1 · ffa-awarded 3
providers distinct DBA × Busconsm × TechCode ∩ Fresno: 93
services on the server: 35 · names containing 2025: []          ← no EOY 2025 vintage published
```

### 4.2 The hidden class field, the county filter and the geometry (T2, T7, T8)

```
# Status filters but is not in fields[] — on every availability layer
WL-2024  GEOID20 LIKE '06019%' AND Status='Served' → 10765 · 'Unserved' → 203 · 'Priority Unserved < 10 Mbps Down / 1 Mbps Up' → 2352
WL-2024  outFields=GEOID20,Status → {"error":{"code":400,"message":"Failed to execute query.","details":[]}}
WL-2024  1=1: Served 326319 · Unserved 3625 · Priority 55517 (total 385461)
WL-2023  1=1: Served 314945 · Unserved 0 · Priority 65908 · Fresno: 9581 · 0 · 3336
served-2023  1=1: Served 349064 · Unserved 5181 · Priority 33767

# The county prefix: LIKE fails on ONE layer, SUBSTRING works on all
layer                                                   LIKE '06019%' · SUBSTRING(GEOID20,1,5)='06019' · LIKE '06%' · 1=1
CPUC_EOY_2024_Fixed_Consumer_Served_Status               13514 · 13514 · 390743 · 390743
CPUC_EOY_2024_Wireline_Consumer_Served_Status_NoLegacy   13320 · 13320 · 385461 · 385461
CPUC_EOY_2024_Broadband_Adoption_100_20                   8451 ·  8451 · 264137 · 264137
CPUC_EOY_2024_Broadband_Adoption_25_3                     8451 ·  8451 · 264137 · 264137
CPUC_EOY_2023_Fixed_Consumer_Served_Status                   0 · 13202 ·  13612 · 388012      ← T8
CPUC_EOY_2023_Broadband_Adoption_100_20                   8451 ·  8451 · 264137 · 264137
CPUC_EOY_2023_Wireline_Consumer_Served_Status_NoLegacy   12917 · 12917 · 380853 · 380853
served-2023  GEOID20 LIKE '%06019%' → 13219 (17 of them are not Fresno — a mid-string match); sample keys "060190001001007", length 15, no padding

# Geometry: returnGeometry=true, outSR=4326, maxAllowableOffset=0.0005, 2 rows, Fresno
CPUC_EOY_2024_Broadband_Adoption_100_20     declares esriGeometryPolygon → feats 2 · geometry yes (rings)
CPUC_EOY_2024_Fixed_Consumer_Served_Status  declares esriGeometryPolygon → feats 2 · geometry yes (rings)
CPUC_EOY_2024_Broadband_Adoption_25_3       declares esriGeometryPolygon → feats 2 · geometry NONE
CPUC_EOY_2024_Broadband_Adoption_Any        declares esriGeometryPolygon → feats 2 · geometry NONE
CPUC_EOY_2023_Broadband_Adoption_100_20     declares esriGeometryPolygon → feats 2 · geometry NONE
CPUC_EOY_2023_Fixed_Consumer_Served_Status  (SUBSTRING filter)          → geometry NONE (2026-10-29) · rings since 2026-11-01 (see T7)
CPUC_EOY_2024_Wireline_..._NoLegacy         declares esriGeometryPolygon → geometry NONE
Fresno geometry from served-2024: 13514 rows · 9.4 s · ~2.53 MB JSON at maxAllowableOffset 0.0005
EOY 2023 Fresno blocks with no EOY 2024 geometry: 32 (of 13202) · EOY 2024 blocks not on EOY 2023: 344
adoption EOY 2023 vs EOY 2024 Fresno keys: 8451 = 8451, 0 differ
```

### 4.3 The aha — Fresno, EOY 2024, all technologies, adoption 100/20 (the headline)

```
== Fresno 2024 100_20 == av 13514 ad 8451 orphans 0 (25 s)
row       band:blocks/households
served    0:116/2508  1:402/11742  2:610/16316  3:1345/36079  4:2668/82105  5:3199/146040
unserved  0:5/119  1:8/298  2:5/103  3:3/108  4:0/0  5:1/17
priority  0:86/3038  1:1/50  2:2/85  3:0/0  4:0/0  5:0/0
norecord  na:5063/0
funded {"blocks":786,"measuredBlocks":111,"unmeasuredBlocks":675,"unmeasuredPct":85.87786259541986,"hh":3818}
revenue, band 0 excluded: 2357 blocks · 64137 hh · ratio 16.80     band 0 counted: 2473 · 66645 · 17.46
served×band0: 116 blocks · 2508 hh (every one with hh > 0)
norecord by availability class: {"served":4388,"unserved":61,"priority":614} total 5063
total households in the matrix 298608 · blocks 13514
```

**Reading.** Funded gap **3,818 hh in 111 of 786 blocks**; **675 (85.9 %)** have no adoption record;
revenue gap **64,137 hh in 2,357 blocks → 16.8×** (band 0 counted: **66,645 · 17.5×**). The no-record row is
mostly *Served* blocks (4,388 of 5,063): the CPUC's adoption layer leaves out a third of the county's blocks,
not only the unserved ones. An inner join would report the funded gap as 111 blocks.

### 4.4 The coupling (FAQ Q6(a)) — Fresno at 25/3

```
== Fresno 2024 25_3 == av 13514 ad 8451 orphans 0 (30 s)
served    0:0/0  1:48/1955  2:95/2078  3:214/5284  4:503/14496  5:7480/270977
unserved  0:0/0  1:0/0  2:1/51  3:5/210  4:6/103  5:10/281
priority  0:64/2368  1:12/447  2:4/119  3:6/182  4:0/0  5:3/57
norecord  na:5063/0
funded {"blocks":786,"measuredBlocks":111,"unmeasuredBlocks":675,"unmeasuredPct":85.87786259541986,"hh":3818}
revenue, band 0 excluded: 357 blocks · 9317 hh · ratio 2.44     band 0 counted: 357 · 9317 · 2.44
served×band0: 0 blocks · 0 hh
band0 by availability class: {"priority":64}
```

**Reading.** At 25/3, **no Served block is in band 0** (0 of 8,340 measured Served blocks) — what Q6(a)
predicts: a block counts as deployed at 25/3 only if a provider shows a subscriber there. At 100/20, 116
Served blocks are in band 0, so there band 0 can mean "no 100/20 subscriber" as well as "no data". The app
states the rule and the two counts; it never reads band 0 as "nobody subscribes". At 25/3 the revenue gap is
**9,317 hh → 2.4×** — the tier that discriminates is 100/20, which is why it is the default.

Statewide bands (households), `groupByFieldsForStatistics` on each layer, 14:36 UTC:

```
CPUC_EOY_2024_Broadband_Adoption_100_20    ACAT_10020    0:7838/220564  1:9459/332266  2:22212/826497  3:40920/1661493  4:64450/2645340  5:119258/7307215
CPUC_EOY_2024_Broadband_Adoption_25_3      ACAT_253_New  0:3194/112154  1:1879/62636  2:2572/78816  3:4388/139880  4:9423/302775  5:242681/12297114
CPUC_EOY_2024_Broadband_Adoption_Any       ACAT_ANY      0:3194/112154  1:1879/62636  2:2572/78816  3:4388/139880  4:9423/302775  5:242681/12297114   ← = 25/3, band for band
CPUC_EOY_2023_Broadband_Adoption_100_20    ACAT_100_20   0:10968/290522  1:21804/763608  2:39961/1616596  3:51579/2327019  4:50315/2530939  5:89510/5464691
2023 grouped by the 2024 field name ACAT_10020 → {"error":{"code":400,"extendedCode":-2147467259,"message":"Unable to complete operation.","details":[]}}
```

Households in bands 0–3 at 100/20: EOY 2023 **4,997,745** → EOY 2024 **3,040,820** (−39.2 %) on identical
adoption geography (264,137 blocks both years). Kept as a warned, un-headlined fact: the field was renamed
and the move falls in the window when the federal Affordable Connectivity Program ended.

### 4.5 The fibre builder's reading — wireline, no legacy technology (Fresno, 100/20)

```
WL 13320 AV 13514 AD 8451
WL not in AV 0 · AV not in WL 194
WL×AD orphans (adoption blocks not on WL) 0
served    0:62/1359  1:231/7597  2:433/12567  3:1290/35155  4:2660/81972  5:3195/145942
unserved  0:10/277  1:36/1341  2:18/526  3:7/184  4:0/0  5:3/77
priority  0:135/4029  1:144/3152  2:166/3411  3:51/848  4:8/133  5:2/38
norecord  na:4869/0
funded {"blocks":2555,"measuredBlocks":580,"unmeasuredBlocks":1975,"unmeasuredPct":77.29941291585128,"hh":14016}
revenue, band 0 excluded: 1954 blocks · 55319 hh · ratio 3.95     band 0 counted: 2016 · 56678 · 4.04
blocks in the wireline gap that the all-technology map calls Served: 1769 (10198 hh measured)
```

**Reading.** On the wireline no-legacy reading the funded gap is **2,555 blocks (580 measured, 14,016 hh)**
and the ratio falls to **3.9×**; 1,769 blocks the all-technology map calls Served are in this gap — served
by legacy DSL or fixed wireless only. **The two readings are never summed or blended**: the switch rebuilds
the rows, and 194 all-technology blocks absent from the wireline layer are counted on a line, not in a row.
Statewide the wireline gap is 59,142 blocks (3,625 + 55,517) against 34,046 on all technologies.

### 4.6 The prior vintage — EOY 2023 (Fresno, 100/20, both axes 2023)

```
2023 Fresno av 13202 ad 8451 orphans 0           (availability filtered with SUBSTRING — T8)
served    0:357/6856  1:683/26599  2:760/30712  3:1360/54192  4:1869/72717  5:3249/102770
unserved  0:28/506  1:11/265  2:1/12  3:0/0  4:0/0  5:0/0
priority  0:101/2782  1:26/611  2:4/560  3:0/0  4:0/0  5:2/26
norecord  na:4751/0
funded {"blocks":1473,"measuredBlocks":173,"unmeasuredBlocks":1300,"unmeasuredPct":88.25526137135098,"hh":4762}
revenue, band 0 excluded: 2803 blocks · 111503 hh · ratio 23.42     band 0 counted: 3160 · 118359
served×band0: 357 blocks · 6856 hh
```

### 4.7 Money already committed — the county rule and the de-duplication rule (T11, T12)

```
CASF last-mile (layer 1) statewide: {"n":90,"usd":380454808.5,"hh":88425}   ← as published, rows repeat projects
∩ Fresno county polygon (intersects): 11 polygons
  PROJNAME                       GRANTAMT     HOUSEHOLDS  centroid in Fresno
  Clovis                             36,393        125     true
  Easton                             49,869          9     true
  Auberry                           405,613      1,043     true     T-17236  2009-11-20
  Auberry (addl funds)            1,154,780      1,043     true     T-17274  2010-05-20  (REQAMT 963,215)
  Tranquility and West Fresno     1,154,496        585     true
  Big Creek                         898,574         42     true
  Cressman                        1,027,380         70     true     T-17428  2014-04-10
  Cressman (CEQA)                 1,027,380         70     true     T-17751  2016-12-15   ← same amount, a later resolution
  Coalinga Huron                    511,170      5,480     true
  Rural Fresno                      519,260        600     true
  Merced Dos Palos               14,838,903        289     FALSE    ← polygon centroid in Merced County
other supplemental rows statewide (same pattern): "Olinda (addl funds)" 399,853 + "Olinda (CEQA)" 2,233,542, both 1,908 hh ·
  "Winterhaven Underserved (CEQA)" 1,882,850 and "(Reduction)" 1,882,850, both 683 hh ·
  "Tuolomne-Mariposa (CEQA)" 3,608,224 / 7,711 hh then "(Reduction)" 1,218,497 / 2,604 hh ·
  "Bright Fiber Broadband (CEQA)" 16,156,323 and "(transfer)" 16,086,789, both 1,941 hh
FFA awarded (layer 5) ∩ Fresno: 3 · fields carry no amount
RDOF ∩ Fresno: geometry 0 · county LIKE '%Fresno%' 0 · census_id LIKE '06019%' 0
RDOF statewide: {"n":264,"loc":26240,"usd":4552860.92} in 18 counties: Siskiyou|San Diego|Santa Clara|Humboldt|San Bernardino|Sacramento|Orange|Ventura|Shasta|Riverside|San Benito|Los Angeles|Mono|Modoc|Mendocino|Santa Barbara|Inyo|Sonoma
```

**The rules, and the Fresno result.**
- **County rule: centroid-in** — a project belongs to the county holding its polygon's area-weighted
  centroid, so each project counts in exactly one county. (Intersects pulled in a $14.84 M project that lies
  mostly in Merced County.)
- **Project rule:** rows are grouped by `PROJNAME` with a trailing parenthetical removed (`(addl funds)`,
  `(CEQA)`, `(Reduction)`, `(transfer)`); households = the largest `HOUSEHOLDS` among a project's rows.
  The supplemental rows sometimes add money (additional funds), sometimes restate it (a CEQA resolution with
  the same amount), sometimes reduce it — the resolutions are not read here — so dollars are a **range**:
  *lower* = each project's largest single row, *upper* = the sum of its rows.
- **Fresno: 8 projects in 10 rows · 7,954 households · $5,351,922 – $6,784,915 → $673 – $853 per household
  (derived).** BEAD California: **$1.42 B for 270,571 locations ≈ $5,248 per location** (state figure,
  derived; NTIA approval 17 Jul 2026, CPUC Res. T-17920) — locations, not households, and never shown as a
  county figure. FFA: **3 awards touch the county; no amounts published**. RDOF: **none in Fresno**.

### 4.8 The gated hosts (SR-3, T18, T19)

```
gated 403 https://broadbandmap.fcc.gov/home · <HTML><HEAD> <TITLE>Access Denied</TITLE> </HEAD><BODY> <H1>Access Denied</H1>
gated 403 https://broadbandmap.fcc.gov/api/public/map/downloads/listAvailabilityData/2024-12-31 · <HTML><HEAD> <TITLE>Access Denied</TITLE>
gated 200 https://api.census.gov/data/2023/acs/acs5?get=NAME,B28002_001E&for=county:019&in=state:06 · <html style="font-size: 14px;"> <head> <title>Missing Key</title>
```

(The FCC map also answered 403 on 2026-10-28 13:07 UTC and 2026-10-29 06:58 UTC — two times of day.)

### 4.9 Statewide — the same join over all of California (2026-10-29, 22 min)

```
availability 390,743 (Served 356,697 · Unserved 2,019 · Priority 32,027) | adoption 264,137 | orphans 0
funded gap 34,046 blocks · measured 4,405 · hh 142,732 · unmeasured 29,641 (87.1 %)
revenue gap, band 0 excluded: 72,283 blocks · 2,808,857 hh → 19.7×     band 0 counted: 76,146 · 2,904,667 → 20.4×
Los Angeles: funded 3,994 blocks · 80.2 % unmeasured · 27,663 hh measured · revenue 685,123 hh → 24.8×
```

An inner join would report the statewide funded gap at 4,405 blocks — 7.7× too small. The live suite does
not re-run this (22 min); a `--statewide` flag does, and fails if any figure moves.

### 4.10 The traps, numbered

- **T1 — No layer declares its OID.** `objectIdField` is `null`; the OID-typed field is `OBJECTID`. Read it
  by type; never select on it — blocks are keyed by `GEOID20`.
- **T2 — `Status` filters but cannot be selected.** It drives every availability renderer and works in a
  WHERE, but it is absent from `fields[]` and `outFields=Status` answers 400. Fetch one paged query per
  value; match the strings character for character.
- **T3 — Band 0 is "0 % or no data".** One code, two facts. Colour it apart, exclude it from headlines by
  default, print the rule.
- **T4 — 25/3 and any-speed adoption are one dataset** (identical bands, statewide). Offer one, say why.
- **T5 — The band field is renamed between vintages and tiers:** `ACAT_10020` (2024, 100/20) ·
  `ACAT_100_20` (2023, 100/20) · `ACAT_253_New` (2024, 25/3) · `ACAT_ANY`. The wrong name answers 400 on a
  statistics query; a client that swallows the error reads "no change". Never default to empty.
- **T6 — Several block universes, one key.** Fresno: 13,514 availability · 13,320 wireline · 13,202 (2023) ·
  8,451 adoption. **Outer join, availability first, always**; the no-record row is first-class; orphans are
  counted (0 today) and a non-zero count fails the suite.
- **T7 — Most layers return rows without geometry** although they declare polygons: adoption 25/3, any-speed,
  2023 adoption, 2023 availability and both wireline layers. **Draw everything on the 2024 availability
  geometry by `GEOID20`** (same Census 2020 blocks); count, never drop, a block with no geometry (32 in
  Fresno for EOY 2023). **Observed 2026-11-01 (TC.20, re-probed county + statewide at two offsets): D5 now
  returns rings** — a publisher change. v2 keeps one geometry (D1, EOY 2024) and still counts the 32 without
  drawing them: drawing them would need a second geometry fetch for 32 blocks of 13,202 (0.24 %) and two block
  geometries on one map. The live suite reports D5's geometry as observed, so a revert or a further change is
  seen; a v3 may draw the 32 from D5.
- **T8 — A prefix `LIKE` silently fails on the EOY 2023 availability layer** (`LIKE '06019%'` → 0,
  `LIKE '06%'` → 13,612 of 388,012) while `SUBSTRING(GEOID20,1,5)='06019'` returns 13,202 and works on every
  layer. Filter counties with `SUBSTRING` everywhere; never with `'%06019%'` (17 false matches).
- **T9 — `maxRecordCount` is 2,000 (RDOF 10,000)** and an over-limit query returns a full page with
  `exceededTransferLimit: true` and no error. Page to exhaustion; for a gap count a short result
  *understates the gap*, so a short page is an error, not a smaller number.
- **T10 — The wireline layer's renderer mislabels its classes.** The value
  `Priority Unserved < 10 Mbps Down / 1 Mbps Up` is labelled *"Unserved < 25 Mbps Down / 3 Mbps Up"*, and the
  value `Unserved` (3,625 blocks statewide) has **no renderer entry at all**, so it draws nothing on the
  publisher's own map. The EOY 2023 wireline layer has no `Unserved` value. Label rows from the value
  strings, never from that renderer.
- **T11 — The CASF award layer repeats projects** across supplemental resolutions (additional funds, CEQA,
  reductions, transfers), repeating households and sometimes restating the same amount. A plain sum
  double-counts. Group by base name, households once, dollars as a lower–upper range (§4.7).
- **T12 — "Intersects the county" pulls in a neighbour's money.** One 289-household, $14.84 M project
  touches Fresno with its centroid in Merced County. Use centroid-in.
- **T13 — There is no EOY 2025 vintage** (35 services, none named 2025, 2026-10-29). The vintage selector
  lists what the server lists; the live suite fails when a new vintage appears so a person reads it.
- **T14 — `documentInfo` is not a vintage.** Only the service name carries the year; never read the vintage
  from layer metadata.
- **T15 — Field aliases disagree** on the 25/3 and any-speed layers (`POP2023` aliased "Households 2020",
  `HH2023` aliased "Housing Units 2020"). Bind `HH_2020` by name; trust names, not aliases.
- **T16 — Anchors draw only at large scale** (`minScale 500000`). The layer list says *"zoom in to see
  anchors"* rather than ticking an empty layer.
- **T17 — The Fresno geometry is ~2.5 MB** at `maxAllowableOffset 0.0005` (≈ 55 m — for drawing, never for
  measuring). Fetch it once per county and filter in the browser; a cell adoption never refetches.
- **T18 — An unkeyed Census API call answers HTTP 200 with an HTML "Missing Key" page.** A 200 is not data;
  check the content type.
- **T19 — The FCC National Broadband Map answers 403 to servers** (page and download API, two times of day).
  Label it; never substitute.

## 5. Build steps — the house vanilla pattern

Path: **house vanilla** (`strata/docs/guide/building-apps.md` §1) — no React, no bundler, no key. Port
**8122** (the sector's range is 8120–8129); the browser suite's debugging port is **9122**
(`CDP_PORT=9122 node drive.mjs 8122`), one browser suite at a time in the sector. Patterns reused from the
category's two other apps and restated here: a DOM-free domain module + `layers.mjs` + a static
`server.mjs`; three suites (live · offline over recorded fixtures · browser over CDP with conformance
inside); a build-time extract with a `--check` mode that fails unless §4 reproduces; attribution kept
collapsed; layer state re-applied only when the hydrate step added a layer; the phone header fold.

### 5.0 Guided wizard — the answers that set the defaults

| Question | Default |
|---|---|
| County | Fresno (built); any other fetched live |
| Availability (rows) | All technologies (CPUC) |
| "Adopted" means | 100/20 Mbps |
| Vintage | EOY 2024 |
| Band 0 | excluded |
| Theme | light |

### 5.1 Prerequisites and vendoring

`cd strata && pnpm install && pnpm -r build`, then
`node strata/packages/map-controls/scripts/vendor.mjs <app>` and
`node strata/packages/map-controls/scripts/check-drift.mjs <app>` → **OK** (both take the app folder).
`app/package.json`: `"type": "module"`; no runtime dependency (MapLibre GL JS from a pinned CDN version, as
the vendored controls expect).

### 5.2 Pre-extract (build time) — `app/build-blocks.mjs`

`node build-blocks.mjs --county Fresno` (repeatable). It uses **the same `gap.mjs` functions the browser
uses** (one implementation of the join) and:

1. resolves the county's FIPS from D14 (`NAME20`), fetches D1 per `Status` value, D2 per value, D3, D4, and
   the 2023 trio D5 (SUBSTRING, T8), D6, D7 — every one paged to exhaustion, every count checked against
   the layer's own `returnCountOnly` for the same WHERE (fail on mismatch);
2. fetches D1's geometry for the county (`outSR=4326`, `maxAllowableOffset=0.0005`, T17);
3. writes `data/<county>/blocks.json` — one row per D1 ∪ D5 block: `geoid20, hh, name, s24, w24, s23, w23,
   b24_100, b24_25, b23_100` (class keys and band integers; `null` = no record) — and
   `data/<county>/blocks.geojson` (geometry + `geoid20` only);
4. fetches D8 (all 90 rows, with geometry for centroids), D9 ∩ county, D10 ∩ county, D11 distinct
   `DBA × Busconsm × TechCode` ∩ county, D12, D13 count ∩ county → `data/<county>/context.json`;
5. writes `data/<county>/meta.json` — every layer's URL, count, fetch time (UTC) and the server's service
   list;
6. `node build-blocks.mjs --providers-only --county Fresno` (separate, ~7 min: D11 is fetched raw, then each
   provider row is reduced to a bitset over the county's blocks by block centroid in the D11 polygon, with a
   y-bucketed edge index — a naive ray cast ran > 20 min) writes `data/<county>/providers.json`, which scopes the
   providers list to the adopted cell; `D11_CACHE=<file>` reuses a raw fetch;
7. **fails** unless, for Fresno, it reproduces §4.3–§4.7 exactly: 13,514 · 8,451 · orphans 0; the four
   matrix rows of §4.3; funded 786 / 111 / 675 / 3,818; revenue 2,357 / 64,137 and 2,473 / 66,645; the §4.4
   25/3 rows (Served × band 0 = 0); the §4.5 wireline rows (2,555 / 580 / 14,016; 1,954 / 55,319; 194 absent);
   the §4.6 2023 rows (1,473 / 173 / 4,762; 2,803 / 111,503; 32 without 2024 geometry); and §4.7's 8 projects
   · 7,954 households · $5,351,922 – $6,784,915.

A county not built is fetched **live in the browser** by the same functions (paged, with progress, §2.6),
so v1's any-county reach is kept; the selector marks built counties *"saved extract, fetched <date>"*.

### 5.3 Files

```
app/
  index.html          shell: header strip · notice · matrix band · map · block table · rail; tokens §2.3
  gap.mjs             domain, DOM-free: fetchPaged · countyWhere (SUBSTRING) · fetch per source/tier/vintage ·
                      joinBlocks (outer) · buildMatrix · fundedGap · revenueGap · coupling · money(rules §4.7) ·
                      providers · parseBook · reading · derivation · draft rows; every number with unit + vintage
  layers.mjs          ESRI Web Map JSON for the map + drawingInfo per §2.3, Esri → GeoJSON, LayerDescriptors
  server.mjs          static server, port from argv/env (8122), path-traversal guard, opens no sockets
  build-blocks.mjs    §5.2
  data/fresno/        blocks.json · blocks.geojson · context.json · meta.json
  map-controls/       vendored
  test-gap.mjs        LIVE suite (+ --statewide)
  test-render.mjs     OFFLINE suite (+ fixtures/ of the §4 responses)
  drive.mjs           BROWSER suite (CDP_PORT 9122)
  README.md · shots/
```

### 5.4 `gap.mjs` — the domain

Rows: `STATUSES` (the three value strings of T2) + `NORECORD`. Bands: the six labels verbatim, band 0
`ambiguous`. `rowsFor(source, vintage)` picks D1 / D2 / D5 / D7; `bandsFor(tier, vintage)` picks D3 / D4 / D6
and its field (T5; 2023 has 100/20 only — the 25/3 switch greys on 2023 with *"EOY 2023 25/3 not bound"*).
`joinBlocks(availability, adoption)` → `{ blocks, orphans, absentFromRows }`. `buildMatrix(blocks)` → 19 cells
with `rel` (area). `fundedGap`, `revenueGap({ includeAmbiguous })`, `reading(blocks, matrix, cell, opts)`,
`coupling(blocks)` → Served × band 0 count, `money(awards, countyPolygon)` → the §4.7 rules and range,
`parseBook(csv)` → `{ rows, rejected[{row, reason}], droppedColumns[] }`, `draftRows(view)` → §5.7. **No
function reads the DOM**; the browser and `build-blocks.mjs` import the same file.

### 5.5 `layers.mjs` — the map spec

`adopted-blocks` (GeoJSON from `blocks.geojson`, filtered to the adopted population by `GEOID20` in the
browser — never refetched) · `blocks` (all blocks, by row) · `casf-awards` (D8) · `ffa-awards` (D9) · `rdof`
(D10) · `middle-mile` (D12) · `anchors` (D13, its own scale limit) · `income` (D14, off) · `county` (D14).
Every layer carries `kind` from the category's list (*provider-reported* · *regulator classification* ·
*survey / filing band* · *award record* · *derived*); the offline suite reads it. Never `esriSMSPath`.

### 5.6 The matrix, the rail and the grips

The matrix is a CSS grid of `<button>`s (one per cell, `aria-pressed` on the adopted one, `aria-label`
*"Served, > 40 % and ≤ 60 %: 36,079 households in 1,345 blocks"*); the no-record cell spans six columns.
Three grips (rail width · band height · table height), each driving one CSS variable, drag + arrow keys,
double-click resets, clamped (§2.1); sizes are session state. Lessons the category's other builds paid for
(keep them): re-apply layer state on `styledata` **only when the hydrate step added a layer**, or the map
restyles at 60 fps forever; **re-collapse the compact attribution after load** (MapLibre re-expands it; a
`MutationObserver`); open the popup with `focusAfterOpen: false` so ←/→ keep stepping the matrix; the
Draft ▾ menu opens **left** of its button (below it on a phone) so it never falls over the cluster; on a
phone the header folds behind *Details ▾* and the sheet is `flex: none`.

### 5.7 The draft

**Matrix CSV** `DRAFT_build-plan-review_<county>_<source>_<tier>_<vintage>_matrix.csv`:
`# DRAFT — for build-plan review — position, not penetration` · `# Not the CPUC map of record, not a BEAD
eligible-location list, not the operator's subscriber book.` · `# county: Fresno (06019)` · `# rows:
availability — regulator classification (CPUC), <all technologies | wireline, no legacy>, EOY <yyyy>` ·
`# columns: adoption — survey / filing band (CPUC), <100/20 | 25/3>, EOY <yyyy>; band 0 = 0 % or no data,
<excluded | counted> in the gap figures` · `# join: outer on GEOID20, availability first; households =
Census 2020 on the adoption layer; no-record blocks not counted` · `# sources: <D-URLs> fetched <UTC>; FCC
map blocked (403); ACS key-gated` · `# book: not loaded | loaded locally — <n> blocks` · then columns
`availability_class, adoption_band, blocks, households, share_of_households` (19 rows; the no-record row
with `households` = `not counted`), then `funded_gap_households, funded_gap_blocks_measured,
funded_gap_blocks, revenue_gap_households, revenue_gap_blocks, ratio, unmeasured_pct` and the money lines
(lower, upper, per household, BEAD state line).

**Block list CSV** `…_blocks.csv`: the same header, then `geoid20, availability_class, adoption_band,
households, casf_project, ffa_award, your_subscribers (local)` for the adopted population (all blocks with
nothing adopted), ordered by households — and it says so in a comment row.

**Review sheet** (Draft ▾ → print / PDF): one page — title, county, the four switch settings, the matrix as
a table, the rail figures, the coupling note, the money range, the derivation; the draft title, the
not-of-record line and `page N of M` in `@page` margin boxes (a `position: fixed` footer prints over the
next page's first line). No map image is required on the sheet.

### 5.8 Local state

`sessionStorage`: `{ county, source, tier, vintage, band0, cell, book }`, each surfaced with *"local — not
shared"*; the URL carries all but `book`. Nothing else persists.

### 5.9 Run

`node build-blocks.mjs --county Fresno && node server.mjs 8122` → `http://localhost:8122/`.

## 6. Verify the app

**Offline suite (`test-render.mjs`)** — the shipped `gap.mjs` against the built data and recorded fixtures
of the §4 responses: §4.3 exactly (13,514 · 8,451 · 0 orphans; every cell; 786 / 111 / 675 / 3,818;
2,357 / 64,137 / 16.8×; band 0 counted 2,473 / 66,645 / 17.5×); §4.4 (Served × band 0 = 0 at 25/3; 116 /
2,508 at 100/20; 357 / 9,317 / 2.4×); §4.5 (2,555 / 580 / 14,016 / 1,954 / 55,319 / 3.9×; 194 absent, never
in a row); §4.6 (1,473 / 173 / 4,762; 2,803 / 111,503; 32 without geometry, counted); §4.7 (centroid-in
excludes the Merced project; 8 projects; 7,954 hh; $5,351,922 – $6,784,915; $673 – $853); the no-record row
reports *"not counted"* and never 0; an inner join of the same fixtures returns 111 funded blocks (the
suite proves the outer join is what changes it); a short page throws; an ArcGIS error inside a 200 throws;
`countyWhere` emits `SUBSTRING`; the wireline row labels come from value strings, not the renderer; the
legend isolate changes the map filter and not the reading (byte-for-byte); `parseBook` drops identity
columns and names them, rejects non-15-digit keys and negative counts with reasons, and never changes a CPUC
figure; both CSVs start `# DRAFT — for build-plan review — position, not penetration` and carry the
not-of-record line, every vintage and the band-0 rule; every layer in `layers.mjs` has a `kind`; every rail
figure renders a unit and a vintage; no band integer and no percentage point estimate in UI strings; no
string "penetration" outside the book slot and the draft title, no "score", "rank", "forecast", "cost to
build", "eligible locations" or "covered"; OpenFreeMap absent from every URL; the popup escapes a hostile
value; the server's path guard refuses `../`, `%2e%2e%2f`, `..%5c`.

**Live suite (`test-gap.mjs`)** — D1–D14: name, OID-by-type, `objectIdField` null, geometry declared and
**geometry returned or not exactly as §4.2** (a layer that starts returning geometry is reported, not
assumed), counts as §4.1 (a change ⇒ fail loudly: rebuild); CORS for `Origin: http://localhost:8122`; T2
still 400 on `outFields=Status`; T8 still 0 for `LIKE` on D5 and equal counts for `SUBSTRING` on all; T10's
renderer labels unchanged; the service list (T13 — a new vintage fails the suite); the Fresno join through
the shipped `gap.mjs` equals `blocks.json` cell for cell; D8's Fresno rows equal §4.7; FCC 403 and ACS
"Missing Key" unchanged (if either answers data, a person re-reads SR-3). `--statewide` re-runs §4.9.

**Browser suite (`drive.mjs`, CDP 9122, one at a time in the sector)** — first paint with the notice and
sources line visible; the matrix's 19 cells present with the §4.3 values; `runMapControlsConformance`
`({ tools: {}, expect: { minLayers: 6, scale: false } })`; the map ≥ 520 px wide at 1280 px and the cluster
clear of the rail (bounding boxes); the three grips by drag and arrow keys, double-click reset; the drawer
resizable; Esc order popup → drawer → Draft menu → legend isolate → adopted cell, never the book; light ↔
dark swaps `vt-gray` ↔ `vt-gray-dark` and the authored basemap wins on mount; contrast re-measured ≥ 4.5:1
in both modes; no request to OpenFreeMap, `broadbandmap.fcc.gov` or `api.census.gov` from the browser; a
county switch to one not built shows progress and the paged figures, then back; phone width 390 px with no
horizontal page scroll, the matrix scrolling sideways intact, and the three-tab sheet.

**Demo path (in the browser, screenshots looked at).** (1) Open → Fresno, EOY 2024, all technologies,
100/20, band 0 excluded; the matrix reads the §4.3 rows; *298,608 households in 13,514 blocks*; the
no-record row amber, *5,063 blocks — households not counted*; notice + sources line visible. (2) The rail
reads **3,818 · 111 of 786 · 64,137 · 2,357 · 16.8× · 85.9 %**; click *unmeasured* → 675 blocks on the map
and in the table; click the `Served × > 40 % and ≤ 60 %` cell → 1,345 blocks · 36,079 hh, URL `cell=served|3`;
← / → step in household order; toggle band 0 → **66,645 · 17.5×** with the warning; switch rows to
*Wireline, no legacy* → **2,555 blocks · 580 measured · 14,016 · 55,319 · 3.9×** and the *194 not on this
layer* line, then back; switch to EOY 2023 → **4,762 · 111,503 · 23.4×** with the renamed-field and
*32 not drawn* lines, then back; the coupling note reads 0 at 25/3 and 116 / 2,508 at 100/20; the money line
reads **8 projects · 7,954 households · $673 – $853 per household (derived)** beside **BEAD California
≈ $5,248 per location (state, derived)**, *FFA: 3 awards touch the county; the layer carries no amounts*, *RDOF: none in this county*. (3)
Draft ▾ → matrix CSV and block CSV; open both: the draft line, the not-of-record line, every vintage, the
band-0 rule, 19 matrix rows; print the review sheet to PDF and look at it (one page, footer in the margin
box); load a three-row book → the third line per cell and the rail line appear, every CPUC figure unchanged;
Esc does not clear it; *Clear book*.

**Old-versus-new (TC.21).** Serve the archived v1 app on **8123** beside the new one on 8122 and compare:
the matrix, the adopted-cell loop, ←/→ stepping, the no-record row, the band-0 toggle with its warning, the
KPIs as navigation, the legend isolate that leaves the reading alone, the persistent vintage warning, the
layer states and the three remembered grips must all survive; the OpenFreeMap default, the measured-speed
panel and the board paragraph must not. Anything v1 did that v2 drops is listed in §6 with its reason.

**Old-versus-new result (TC.21, 2026-11-11).** v1 served read-only from `archive/v1-website/app/` on 8123,
v2 on 8122, both at 1280 × 800 (`app/shots/old-vs-new-v1.png`, `old-vs-new-v2.png`). v1 opens behind its
intro modal and still read *"loading…"* after 12 s (empty matrix and rail). It logged 5 console errors
(favicon 404, MapLibre `line-color` undefined on `ctx-middle` / `ctx-grants`), made **12 requests to
OpenFreeMap** and credits it in the footer. v2 made 0 OpenFreeMap requests over the whole browser run, page
and worker. **Survived (proved by `drive.mjs`):** the matrix, the adopted-cell loop, ←/→ in household order,
the no-record row, the band-0 toggle with its warning, the KPIs as navigation, the legend isolate that leaves
the reading alone (map note), the persistent vintage and 25/3 notes (band lines, which replace v1's picker
hints), layer states, the three grips, the map-click ring on the matrix (v1 `highlightCell`), keyboard
L/B/G/F through `controls.handleKey`. **Dropped on purpose (already reasoned above):** the OpenFreeMap
default, the board paragraph and its *Copy* button (→ the Draft export), the measured-speed lane.
**Dropped, with the reason recorded here:**
- *The intro modal ("Two maps, both called the broadband gap").* The notice and the matrix caption now
  name both kinds of claim on the first screen, and the modal hid the first paint and took the first Esc.
  Its statewide 20× / 87 % figures are not the county figures on screen (§4.9 says 19.7× band 0 excluded).
- *The hover preview line (`axisnote`).* A hover now shows the cell's blocks inside the cell, and the
  rail describes the adopted cell. One reading surface, not two that disagree while the mouse moves.
- *Table sort by any column.* The block table is in one fixed order, households largest first, and says
  so (*"a sort by size, nothing more"*), so no column order reads as a ranking (sector rule: no score, no rank).
  The Draft block CSV carries every column for a spreadsheet sort.
- *Grip sizes kept across sessions (`localStorage`).* They now live in `sessionStorage`, with the rest
  of the local state (*"local — not shared"*, §5.8). They are remembered for the session only.
- *Providers listed for the map extent.* Providers are now scoped to the adopted cell (`providers.json`,
  TC.20), so the list answers the population being read, not the viewport.

**Sector checks.** No polling timer (grep `setInterval`); no drawn area, no hexagon, no location count; every
figure says blocks or households; nothing sums blocks from two availability readings; band 0 is never
"nobody subscribes"; every capped list says `+N more`; the money line says *derived* and shows a range.

### 6.1 Handback — stage 3c-4 (TC.22, 2026-11-11)

**Run.** `cd app` · `node test-gap.mjs` (live) · `node test-render.mjs` (offline) · `node server.mjs 8122` then
`CDP_PORT=9122 node drive.mjs 8122` (browser; it also serves the archived v1 read-only on 8123 for the old-vs-new
section) · from `strata/`: `node packages/map-controls/scripts/check-drift.mjs <path to this app's app/ folder>`.

**Counts (all re-run 2026-11-11, 13:44–13:51).** live **501 / 0** (299.4 s, 195 requests, 0 retries) · offline
**304 / 0** · browser **184 / 0**, including map-controls conformance **23 / 0** (no tools, no scale, ≥ 6 layers) ·
check-drift **OK 1.0.4, 40 files**. 989 assertions in all. The browser suite is below the 300-per-suite bar because one
map and one matrix carry the app; every figure it reads is also fixed in the offline fixtures and live.

**Demo path (shots/, looked at).** `demo-1-orient.png` — Fresno, EOY 2024, all technologies, 100/20, band 0 excluded;
298,608 households in 13,514 blocks, the no-record row amber (5,063 blocks — not counted); `demo-2-aha.png` — the rail
**3,818 · 111 of 786 · 64,137 · 2,357 · 16.8× · 85.9 %**; `demo-2-cell.png` / `demo-2-popup.png` — Served × > 40 % and
≤ 60 % → 1,345 blocks · 36,079 hh; `demo-2-eoy2023.png` — 4,762 · 111,503 · 23.4× + the *32 counted, not drawn* line;
`demo-3-book.png` — a three-row book: *52 ÷ 36,079 local* in the adopted cell, *0 local* elsewhere, no CPUC figure
changed; `demo-3-draft-*.csv` and `demo-3-review-sheet.pdf` (one page; DRAFT title, not-of-record line and *page 1 of 1*
in the margin boxes — looked at). Also `basemap-gallery.png`, `drawer-layers.png`, `theme-light.png` / `theme-dark.png`,
`laptop-1280.png`, `phone.png`, `phone-sources.png`, `county-live-alpine.png`, `old-vs-new-v1.png` / `-v2.png`.

**Gate walk (app-design §7, by hand per the C-4 ruling).** The first screen answers the purpose (the matrix and the
funded-vs-revenue rail on open) ✓ · the silhouette is ALLOCATION's `gap-matrix`, not N1's tray or N2's insets grid ✓ ·
13 of 13 connections fire by real input (county #1 by a dispatched change) ✓ · every bound layer verified live (§4.1) ✓
· phone 390 px: no sideways page scroll, the matrix scrolls sideways, three-tab sheet ✓ · three grips + the drawer resize
by drag and keys ✓ · the standard cluster; the gallery ticks `vt-gray` / `vt-gray-dark`; 0 OpenFreeMap, FCC or Census
requests from the page or a worker ✓ · Esc order popup → drawer → Draft → legend isolate → cell, never the book ✓ ·
**the book's third line read "0 ÷ N local" in every cell the book does not touch: FAILED (noise)** — fixed in TC.22
(*0 local*, the denominator only beside a numerator; matrix and review sheet; offline +2) ✓.

**Recipe corrected in TC.22.** §4.2 / T7: D5 returns rings since 2026-11-01; v2 still draws on D1 only and counts the 32
EOY-2023-only blocks without drawing them (reason in T7) · §5.2: the `--providers-only` step and `providers.json` ·
§2.6: the *0 local* rule · §6 demo path: the FFA line as the app prints it.

**Honest limits.** At 1280 × 800 the map is ~240 px tall and the open legend card covers about a third of it (the grips
give it more; drive asserts width ≥ 520 px, not height) · funded-gap blocks read faint at county zoom · repeated
*Fresno* basemap labels at cell zoom (basemap, cosmetic) · a county not built is fetched live (~134 s for Fresno-size)
and is counted, not drawn · the browser suite's county switch uses a dispatched change, not a real select.
**Unverified.** Firefox and Safari not run; print tested in Chrome only.

**Archive.** `archive/v1-website/` (105 files / 4,146,696 B, verified TC.17) untouched; `VERSIONS.md`: v2 current.

## 7. Harvest — gaps into `strata/docs/troubleshooting.md`

Filed in the category's shared harvest (merged later), each found or re-confirmed here:

- **Prefix `LIKE` silently returns 0 on one layer of a server where it works on the others** (T8) — filter
  by `SUBSTRING`; probe each layer, not one.
- **Declared polygons, no geometry** (T7) — six of seven bound block layers; draw on the one that has it, by
  key, and count the undrawable.
- **A publisher's renderer that mislabels and omits values** (T10) — label from values.
- **Award layers that repeat a project across resolutions** (T11) and **intersects-vs-centroid county
  rules** (T12) — a sum of award rows is not committed money.
- **A wrong field name now answers 400 on statistics** (T5) — older notes said "empty with no error";
  either way, never default to empty.
- Still open in the library (reported, not fixed): a `gap-matrix` cross-tab widget; an outer-join option
  for attribute joins; a "hidden field" probe at add-data time (T2); a layer-state vocabulary in the layer
  list (*off · N in view · none here · not drawable*); a per-figure derivation/assumption affordance.

Editing is not applicable — this app has **no write path by design**.

## 8. Sources

- **Standards and programme rules:** [NTIA BEAD NOFO (12 May 2022), §I.C](https://broadbandusa.ntia.gov/sites/default/files/2022-05/BEAD%20NOFO.pdf) ·
  [BEAD Restructuring Policy Notice (6 Jun 2025)](https://www.ntia.gov/sites/default/files/2025-06/bead-restructuring-policy-notice.pdf) ·
  [CPUC BEAD program](https://www.cpuc.ca.gov/beadprogram) (Final Proposal; Res. T-17920) ·
  [Fierce Network — NTIA approves California's final BEAD proposal (21 Jul 2026)](https://www.fierce-network.com/broadband/ntia-approves-californias-final-bead-proposal) *(secondary)* ·
  [CPUC Broadband Mapping Program](https://www.cpuc.ca.gov/industries-and-topics/internet-and-phone/broadband-mapping-program) (2026 map FAQ, Q1 and Q6; Interactive Map User Guide, Appendix A)
- **Take rate:** [Fiber Broadband Association — North American FTTH deployment and market update](https://fiberbroadband.org/resources/2025-north-american-ftth-deployment-and-market-update/)
- **California data (one host, all keyless, all CORS-open; §4):**
  `https://cpuc2016.westus.cloudapp.azure.com/arcgis/rest/services/CPUC` — the layers D1–D14 of §3 ·
  [California Interactive Broadband Map](https://www.broadbandmap.ca.gov/) (the map of record this app is not) ·
  [CPUC Annual Collected Broadband Data](https://www.cpuc.ca.gov/industries-and-topics/internet-and-phone/broadband-mapping-program/cpuc-annual-collected-broadband-data)
- **Gated (labelled):** [FCC National Broadband Map](https://broadbandmap.fcc.gov/) (403 to servers) ·
  [Census API key signup](https://api.census.gov/data/key_signup.html) (ACS key-gated) ·
  [Ookla open data](https://github.com/teamookla/ookla-open-data) (CC BY-NC-SA 4.0 — excluded)
- **Esri (nominative use; coexistence, not replacement):** [ArcGIS for telecommunications — digital divide](https://www.esri.com/en-us/industries/telecommunications/digital-divide)
- **Data catalogue entries (after the shared-harvest merge):** `.private/data_sources/data_sources_ca.md`
  § [telecom] CPUC broadband server (availability, wireline no-legacy, adoption, awards, providers, anchors,
  boundaries) and `.private/data_sources/data_sources_national.md` § [national] FCC (National Broadband Map, gated) ·
  Census ACS (key-gated).
- **Library:** `strata/docs/guide/app-design.md` · `strata/docs/guide/building-apps.md` ·
  `strata/docs/troubleshooting.md` · `recipes/COMPONENT-MANIFEST.md` (§3b map controls, §10 freestyle charter) ·
  `strata/packages/map-controls/README.md`
