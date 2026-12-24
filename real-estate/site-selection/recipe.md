# Recipe — Site Selection: **The Swing Slate** (Commerce & Real Estate)

A reproducible path to a **candidate-site ranking** app on strata-core: load your shortlist, pick a
category, set the five weights — and read, in one column, **which site leads, what its score is made
of, and how far your own assumptions would have to move before a different site won**. Household
demand, spending power, traffic exposure, the competitive set and transit access, all from data that
is already public and keyless — plus the California **AB 2097 parking gate** that changes the deal
economics. Two supporting pages carry the rest of the sector's brief: a **site dossier** and an
**open · expand · close** page that runs the same score over an existing estate.

> **Scope (honest).** This is a **transparent screening and ranking**, not a forecast. It computes a
> weighted, normalised score from five criteria you choose, and — the point of the app — the
> **smallest single-weight change that reverses each adjacent pair**. It does **not** forecast sales,
> it is **not** a calibrated Huff model, and it does **not** perform cannibalisation analysis. It
> **does not compute leakage/surplus**: the supply side of that equation needs actual retail
> receipts, and the only public California source (CDTFA) is reported by **permit holder's city, not
> store location** — modelling it would fabricate the one number that moves capital. **It never
> observes foot traffic**: the only visit data in open California holdings is the **19 April –
> 9 May 2020 COVID lockdown window**, which is quarantined behind an explicit badge and used for
> nothing. Every number in the packet carries its source and its vintage. Feature writes (the
> committee decision) need a writable ESRI backend.

Run the §5 prompt-script on a fresh strata-core project (or via `/new-app`). ESRI Web Map JSON is the
map contract; the app is read-only on Strata Serve.

---

## 0. Provenance

| | |
|---|---|
| **Source** | `https://tabaqat.net/solutions` — **Commerce & Real Estate** section |
| **Name on site** | Site Selection |
| **Tagline on site** | "Where to open, expand or close based on catchment and demographics" |
| **Scaffolded** | 2026-07-22 (`select-export` placeholder) |
| **Researched & designed** | 2026-07-28; study, design, data and verification rewritten 2026-09-02 — all of it in this file |
| **Template** | **`open-design` ("swing-slate")** — the `select-export` assignment is released back to the Commerce & Real Estate sector |
| **Catalog** | **None. This application binds no catalog and never did.** Every California and national feed it binds is verified in **§4 of this file** with its literal terminal response, and the shared data record carries the same rows in `.private/data_sources/data_sources_ca.md` and `.private/data_sources/data_sources_national.md`. A 2,339-service *discovery* crawl was run during the 2026-07-28 pass; it was a discovery artifact, it is not in this repository, it is not rebuilt, and **nothing in this recipe or in `app/` reads it**. The `add-data` catalog drawer it was built for is not part of this design (§2.7) |
| **Built & driven** | 2026-09-02 — `app/`, **504 assertions green** (219 live + 180 offline + 105 browser), plus a measured theme-contrast pass with no result below 4.5:1 |

---

## 0.1 The working app in this folder

`app/` holds a **runnable demo of this design** — no build step, no bundler, no dependencies and no API
keys, with MapLibre from a CDN and every service fetched live from §3.

```bash
node bake.mjs                 # build time only - rebuilds data/tracts.json
node server.mjs               # -> http://localhost:8052/  (steps to the next free port)

node test-siteselect.mjs      # LIVE     219 assertions   ~20 s
node test-render.mjs          # OFFLINE  180 assertions   ~2 s
node drive.mjs 8052           # BROWSER  105 assertions   ~2 min (real headless Chrome over CDP)
node contrast.mjs             # theme contrast, measured  - no result below 4.5:1
```

| File | What it is |
|---|---|
| `app/index.html` | **Site Selection** ("The Swing Slate"), self-contained: the assumption rail (trade-area band, five weights that renormalise to 100, missing-input policy), the decomposed slate with flip chips, five live KPIs, the map with on-map basemap + layer controls, the site dossier (9-bucket income distribution, competitor table, CA land-use context), the open·expand·close estate page, the printable committee packet, deep-linkable weights, the jurisdiction read (incorporated city vs. unincorporated county), **six draggable gutters** (rail \| slate \| map, the two page splits, evidence \| provenance, and the strip height), **dark by default** with a light print/counter mode, EN |
| `app/siteselect.mjs`, `app/layers.mjs` | The scoring, normalisation, flip-solve and apportionment functions, and the map-spec builder — extracted as modules so the offline suite can check them without a browser |
| `app/test-siteselect.mjs` | **LIVE** suite — planar round-trip, shoelace, Sutherland-Hodgman clipping, areal apportionment, point-in-polygon-with-holes, all three AADT traps reproduced against the live service, the SafeGraph quarantine, normalisation, the missing-input policy, a hand-verified flip solve, and every service's reachability + CORS |
| `app/test-render.mjs` | **OFFLINE** suite — no network at all: the shipped modules, the map spec they produce, and the render contract |
| `app/drive.mjs` | **BROWSER** suite — headless Chrome over CDP, driving the signature loop end to end: it measures the five demo sites live, ranks them, then verifies that applying each predicted flip actually reverses its pair, and that *half* the predicted change does not |
| `app/contrast.mjs` | The theme measured rather than eyeballed — every foreground/background pair in both modes |
| `app/bake.mjs`, `app/server.mjs` | Build-time tract bake, and a zero-dependency static server (MapLibre cannot run from `file://`) |
| `app/data/`, `app/shot-*.png` | The baked tract/candidate/estate tables the browser cannot fetch at runtime, and the ten screenshots `drive.mjs` writes |
| `presentation/index.html` | 10-slide deck (house template, self-contained, prints to PDF one slide per page): the gap → the Huff failure mode → the slate → the proof → the CA data spine → the four traps → honest scope → where it sits next to the incumbents |
| `presentation/linkedin-article.md` | ~800-word article + teaser post + a **claims note citing every figure to its source**, with an explicit do-not-claim list and the untested AB 2097 branch volunteered |

**Verified 2026-09-02 — 504 assertions pass** (219 live + 180 offline + 105 browser). The findings below
were established by the 2026-07-28 demonstration and re-checked in the build; where the build moved one,
the row says so and points at the §4 entry that carries the literal output.

| Check | Result |
|---|---|
| Areal apportionment is real, not decorative | ✅ 34 tracts contribute at Elk Grove Blvd, **17 of them partial**; counting them whole would overstate demand by **+35.1%** (57,661 → 42,689 households) |
| AADT string trap reproduced live | ✅ for the trap; ↺ **for the number — see §4 T3.** The naive `orderBy` returns **"99000"**, the numeric `WHERE` errors and `CAST(… AS INTEGER)` returns 3,342, all reproduced. But the recovered maximum of **335,000** was read off a page: ordering server-side by `CAST(AHEAD_AADT AS INTEGER) DESC` returns **386,600**, and 7 real stations exceed 335,000. The normalisation extreme must be re-read |
| AADT duplication reproduced live | ✅ exactly 2× at every site probed — `30→15 · 32→16 · 20→10 · 26→13 · 18→9` |
| SafeGraph quarantine is **structural** | ✅ service resolves to `CA_051220_WeeklyPatterns`, 21 visit columns `Visits04_19_2020..Visits5_9_2020`; the shipped `POI_FIELDS` allow-list binds none, and none came back on the wire |
| **The headline claim** | ✅ **4/4** predicted flips actually reversed their pair when applied (e.g. #2/#3 gap 7.9 pts → Traffic exposure ↑8.0 → reversed) |
| …and the margin is a real threshold | ✅ **half** the predicted change (Household 30→60.7 of a predicted 91.4) does **not** reverse the top pair |
| The loop is alive, not decorative | ✅ a demand-dominant weighting re-orders the slate (#1 Elk Grove Blvd → Elk Grove Florin, the highest-household site) |
| A ROBUST verdict is trustworthy | ✅ more than doubling the competition weight (20→45) leaves the order intact — exactly as the ROBUST chips predicted |
| Missing inputs are flagged, never zeroed | ✅ flag policy scores 100 where zero policy scores 80; **a bug was found and fixed here** — `aadtNum("")` returned `0`, and 30 rows carry a blank `AHEAD_AADT` (49 a blank `BACK_AADT`), so those sites would have scored *worst possible exposure* instead of *missing* |
| Jurisdiction never renders as a blank | ✅ the demo slate naturally spans both cases — **Elk Grove (incorporated)** and **unincorporated Sacramento County jurisdiction** — because the 483-city layer holds incorporated cities only |
| Live services the app boots against | ✅ for reachability; ⚠ **two counts are already stale — see §4 T14.** Eleven of thirteen were byte-identical five weeks later, but the transit areas moved **20,558 → 21,039** and the stops **48,662 → 48,112**, on layers that carry no vintage field. Re-count at build time; never hard-code |
| Basemaps keyless | ↺ **SUPERSEDED — see §4 T24.** The demonstration shipped raster presets and checked them with `200 image/png`, which is exactly the check that cannot see a placeholder: two of those hosts answer HTTP 200 with a watermarked or blocked tile. The build ships keyless GL vector styles and the check is *two different tiles must differ*, *probe the style as a style*, and *look at one tile* |
| The app never promises what it cannot compute | ✅ no leakage/surplus anywhere; `Major_Traffic_Generators` and `UCD_Parcels` not bound; scope disclaimer + lockdown explanation ship in the UI |


**What the demo deliberately does not do:** it is a MapLibre app that *renders this design*, not a
`<StrataApp>` — §5 is what produces the real `layers.json` + `AppLayout` on strata-core. Trade-area
bands are **rings** (drive-time needs a routing key — the UI says so when you pick it), the estate
page's open/expand/close thresholds are illustrative rather than a client's hurdle rates, and the
five candidate sites are **demo inputs**, not real deals: in a deployment they arrive by CSV upload,
map pin or address search (wizard Q2).

## 1. Study — the business, the standards, and what the public record can and cannot answer

*Rewritten 2026-09-02, replacing the 2026-07-28 study. The purpose sentence, the buyer, the unit of answer
and §1.1 are ruled and are **not re-opened here**. What follows is the business research behind them, the
published standards and statutes this product is argued in, the benchmarks as actually page-read on the
dates given, and the **five places where the evidence reshapes the shipped design**. Where the 2026-07-28
study asserted something this pass could not verify on the page, it is corrected or withdrawn, and said so.*

### 1.0 The question, the decision, the buyer, the act

**The one business question — RULED, unchanged.**

> Of these candidate sites, **which leads — and how far would our own assumptions have to move before a
> different one won?**

**The decision it drives.** Which single store to open this year, defended at an expansion committee. The
first clause is what every incumbent sells. **The second clause is the product**, and it is the clause the
committee actually argues about: not *what is the score*, but *how much of the score is our own opinion*.

**The buyer of record — INVESTOR / DEVELOPER, picked and not split.** An operator's or retailer's
expansion committee, choosing between sites it has already qualified: a multi-unit operator, a franchisor
or franchisee expansion team, a grocery or convenience banner, a restaurant group. Not the occupier —
there is no estate here to hold, cost or give back. Not the public buyer — no register is maintained and
nothing is published as a duty. An app built for two of the three is built for neither.

**The act it takes.** **Developer / operator — buy and build.** It chooses which site to open.

**The acts it is forbidden to take.** It is **not the brand measuring itself against rivals**: it states no
market share, no share-of-wallet and no denominator, and it never compares one catchment definition against
another. It is **not the publisher of record**: it maintains no site register, no parcel register and no
zoning classification, and it orders nothing by the reader's available recourse. It is **not the lender or
insurer**: it prices no peril and issues no per-address determination. And it is **not a forecast or a
determination** of any kind — not of sales, not of parking relief, not of entitlement.

**The unit of answer.** A **ranked, decomposed slate** — every candidate's score broken into its weighted
criterion contributions — carrying, between each adjacent pair, the **smallest single-weight change that
would reverse that pair**, with a two-state verdict on whether the pair is robust or fragile.

**The three verbs, and the one nobody sells.** The published promise is *open, **expand** or **close***.
**Close** is the verb no vendor makes first-class, because no vendor wants to sell software that recommends
shutting a store. It is the same score with the candidate set replaced by the customer's own sites, which
is why the estate page exists and costs almost nothing to build. It is a genuine product gap, and it is
free.

### 1.0a What the industry calls this, and where the argument moved in 2026

The category has a settled name — **site selection**, sometimes *network planning* or *market planning* —
and a settled shape: score candidate locations against weighted criteria, rank them, defend the rank. What
moved in 2026 is not the shape. It is the interface, and it moved everywhere at once.

- **SiteZeus** relaunched its entire product as the conversational **"Atlas"** platform in **May 2026**,
  reimagining *"every layer of the SiteZeus Locate experience — from the user interface and the data and
  analytics that power it, to the core workflows expansion teams run every day"* (company announcement,
  read 2026-09-02).
- **Esri** moved the **ArcGIS Business Analyst web app's AI assistant from beta to general availability**
  in the **June 2026** release, alongside day-and-time filtering of SafeGraph points of interest and a
  resizable results pane (release notes, read 2026-09-02).
- **Kalibrate** wired Azure AI into its platform for plain-language geospatial queries in **April 2025**.
- **Buxton no longer exists as a brand.** Buxton acquired **Audiense** in **March 2025**, and in **July
  2025** Buxton, Elevar and Audiense **united under the single name Audiense**. The Buxton site-selection
  URL now redirects to *"Audiense In-Person"*, whose page states: *"The Buxton location intelligence
  platform is now part of Audiense"* (redirect and page read 2026-09-02).

**So the 2026 pitch is a chat window, and the market's own comparison literature has already called it.**
A vendor comparison read on 2026-09-02 puts it plainly: ***"A chat interface on top of a black box is still
a black box."*** Its piloting advice is the sentence this whole recipe is built on: ***"For any single site
you want the inputs, the weights, and the ability to rerun the math yourself. Narrating a number is not the
same as showing it."*** The same literature names the market's three differentiating axes as **scoring
transparency, data depth, and whether a two-person real-estate team or a dedicated GIS department can
actually run the analysis**.

**And the transparency axis is now contested, which changes our pitch.** The 2026-07-28 study claimed the
edge as *"we can show the arithmetic because we have nothing proprietary to protect inside it."* That is
still true and it is no longer sufficient. A funded entrant, **GrowthFactor**, sells exactly that sentence:
*"Most 'AI' in real estate is a chat window bolted onto a guess: confident, fast, impossible to defend when
committee asks where the number came from"*, against *"every input traces back to its source and every
weight is yours to adjust"* and **"five default lenses you can reshape"** — with published pricing from
**$200/month** for a single self-serve seat (page read 2026-09-02). Five reshapeable weighted lenses with
traceable inputs is, functionally, our assumption rail sold by somebody else.

**What none of them ship is the second clause.** Across every vendor page and every comparison page read in
this pass, **not one reports how far an assumption would have to move before the ranking changed.** They
publish the score and the inputs. They do not publish the score's stability. That is where the argument
now is, and it is the only part of the pitch that is still ours.

### 1.0b The standards, statutes and obligations that decide the answer

*A real-estate app whose §1 cannot name the standard is a topic, not a product. Four apply here, and three
of the four were page-read in this pass.*

**1 · The scoring method is a published one, and so is the thing we add to it.** The incumbent's own
documentation describes suitability analysis as a four-part calculation — *"Preprocessing standardizes the
variables to a common scale. Weighting changes the relative importance of each criterion as it contributes
to the final score. Combination combines the variables into a single value. Final score scale transforms
the combined score into meaningful final score values"* — and states of the weights: ***"The weights for
all criteria add up to 100 percent. Therefore, if you increase or decrease the weight for any criteria, the
weights for each remaining criterion automatically decrease or increase proportionately"*** (vendor
documentation, read 2026-09-02). **That is the weighted sum model, renormalised to 100.** It is the same
arithmetic this app runs, and the assumption rail is not an invention — it is the industry norm made
visible.

**The sensitivity of that model is a named, published method, and this is the standard the product is
argued in.** **Triantaphyllou and Sánchez**, *"A sensitivity analysis approach for some deterministic
multi-criteria decision-making methods"*, **Decision Sciences 28(1), 151–185, 1997**, gives a unified
sensitivity treatment of the weighted sum model, the weighted product model and the analytic hierarchy
process, examining the effect of a change in a **single** parameter on the final ranking. Building directly
on it, **Jaini and Utyuzhnikov**, *"Critical Criterion Analysis for Multi-criteria Decision Making"*,
**International Journal of Applied Physics and Mathematics 6(3), 129–137, 2016**
(doi:10.17706/ijapm.2016.6.3.129-137, full text read 2026-09-02), defines the object exactly:
***"The smallest change in the preferences value that affects the current ranking may determine the critical
criterion."*** **That sentence is the flip margin.** The app does not invent a metric; it implements a
thirty-year-old decision-science method that the commercial platforms implementing the underlying model
have never surfaced.

**2 · The classification standard — ICSC, and it carries a trade area.** The **ICSC *U.S. Shopping-Center
Classification and Characteristics*, January 2017** (PDF read in full 2026-09-02; the underlying counts are
sourced to ICSC Research and CoStar) classifies every US centre by concept, GLA, acreage, anchor count and
tenant count — **and publishes a typical trade-area size for each type**:

| Centre type | Typical GLA (sq ft) | Acres | Anchors | Published trade area |
|---|---|---|---|---|
| Neighborhood Center | 30,000–125,000 | 3–5 | 1+ (supermarket) | **3 miles** |
| Community Center | 125,000–400,000 | 10–40 | 2+ | **3–6 miles** |
| Regional Mall | 400,000–800,000 | 40–100 | 2+ | **5–15 miles** |
| Super-Regional Mall | 800,000+ | 60–120 | 3+ | **5–25 miles** |
| Power Center | — | — | 3+ (category killers) | **5–10 miles** |
| Lifestyle | 150,000–500,000 | 10–40 | 0–2 | **8–12 miles** |
| Factory Outlet | 50,000–400,000 | 10–50 | — | **25–75 miles** |
| Theme/Festival | 80,000–250,000 | 5–20 | — | **25–75 miles** |

**This is load-bearing and the 2026-07-28 study missed the load-bearing half of it.** That study cited the
GLA bands. The trade-area column is the one that matters: **the app's trade-area band has a published,
citable default per centre type, and the standard states it as a range**, which makes the band an assumption
with a documented width rather than a number a user picks blind.

**3 · The statute, and the 2026-07-28 study got three details wrong.** **AB 2097** — **Chapter 459,
Statutes of 2022, approved by the Governor 22 September 2022**, applying from **1 January 2023** — is
codified at **Government Code § 65863.2**, whose subdivision (a) reads: ***"A public agency shall not impose
or enforce any minimum automobile parking requirement on a residential, commercial, or other development
project if the project is located within one-half mile of public transit."*** All three corrections come
from reading the code sections themselves on 2026-09-02:

- **The statutory chain runs through a different section than the study named.** § 65863.2(e)(5) defines
  *public transit* as **a major transit stop as defined in Public Resources Code § 21155**, which adopts
  **PRC § 21064.3** *"except that, for purposes of this section, it also includes major transit stops that
  are included in the applicable regional transportation plan."* The planned-stop extension is part of the
  test, and it is why a modelled statewide transit product is a defensible proxy and a bad determination.
- **The headway figure was wrong.** PRC § 21064.3 defines a major transit stop as an existing rail **or bus
  rapid transit** station, a ferry terminal served by bus or rail, or *"the intersection of two or more
  major bus routes with a frequency of service interval of **20 minutes or less** during the morning and
  afternoon peak commute periods."* The study said fifteen. **Fifteen minutes is the separate
  *high-quality transit corridor* threshold in § 21155** — *"a corridor with fixed route bus service with
  service intervals no longer than 15 minutes during peak commute hours."* Two different tests, two
  different numbers.
- **The gate is not absolute, and the study did not mention the exception at all.** § 65863.2(b) lets a
  city, county, or city and county impose parking anyway *"if the public agency makes written findings,
  within 30 days of the receipt of a completed application,"* supported by a preponderance of the evidence,
  of a substantially negative impact on its share of the regional housing need for low- and very-low-income
  households, on special housing needs for the elderly or persons with disabilities, or on existing
  residential or commercial parking within one-half mile. Transient lodging is excluded from the relief
  entirely, event centres must still park their workers, and accessible and EV-charging spaces are
  untouched. **This is the whole reason the app renders *"relief likely — confirm"* and never a green
  tick** — the half-mile is necessary, not sufficient, and the finding is the jurisdiction's to make.

**And the companion statutes are sharper than the study allowed.** **AB 2011** (*Affordable Housing and
High Road Jobs Act of 2022*, in force 1 July 2023) gives a **ministerial, CEQA-exempt** approval path for
multifamily housing on commercially zoned land, including corridors; **SB 6** (*Middle Class Housing Act of
2022*, same date) allows housing on office, retail or parking-zoned parcels without rezoning, but is **not**
CEQA-exempt and requires a skilled-and-trained workforce. The corridor is **not** an undefined concept: at
**Government Code § 65912.101** a *commercial corridor* is ***"a street that is not a freeway and that has a
right-of-way of at least 70 and not greater than 150 feet"*** (code section read 2026-09-02). **AB 2243
(2024)** then widened it to all streets inclusive of highways, still excluding freeways, and added two site
classes that put this squarely in a retail app's path: **sites within 500 feet of a freeway**, and
**mixed-income projects on regional mall sites of less than 100 acres** — where ICSC's own table puts a
regional mall at **40–100 acres**.

**Net effect, restated precisely: the retail pad being evaluated is simultaneously a by-right housing site,
and so is a large share of the competitive set around it.** Land basis on commercial corridors is set by a
competing use with a statutory fast lane. A California site-selection app that ignores this is modelling
2019.

**4 · The valuation boundary — RICS Red Book / IVS — applies by exclusion, and the boundary goes on
screen.** This app states no opinion of value. It produces no capital value, no rent, no yield, no residual
land value and no "estimated market value" field a reader could quote, and it therefore triggers no
valuation-standard conformance obligation. **We assemble the evidence; the valuer signs it.** Where a deal
needs a number, the packet is input to a valuation, never a substitute for one, and it says so.

**Named but not reached.** The state housing agency publishes an **AB 2097 minimum-parking guidance memo
dated April 2026**; it was surfaced but the host refused both fetch attempts on 2026-09-02, so **it is not
cited as read** and nothing in this study rests on it. The **ASTM** due-diligence standards are paywalled
and out of scope here. **NAICS** is used as a classification key, not read as a document.

### 1.0c The benchmarks — page-verified on 2026-09-02, and what each one cannot do

*Each row was opened. Where a claim carried over from the 2026-07-28 study could not be re-verified on the
page, it is withdrawn and marked.*

| Benchmark | What was actually read | What it cannot do |
|---|---|---|
| **Esri ArcGIS Business Analyst** | Suitability-analysis documentation: four-part calculation, weights summing to 100 and renormalising proportionately, influence set positive/inverse/ideal, criteria drawn from the data browser or the input layer, results as colour-coded symbols plus a results pane with histograms and scatter plots. June 2026 release: **AI assistant to general availability**, SafeGraph POI day/time filtering, resizable results pane, refreshed demographic/spending/business/crime/traffic/POI data, *"expanded top retailers coverage"* | It documents no sensitivity of the ranking and no ranking-stability measure. It is a licensed data product inside a licensed platform, run by an analyst |
| **⚠ Withdrawn** | The 2026-07-28 study's claim that the June 2026 release *doubled the top retailers list to the top 50 US retailers* and that a *new Esri Categories system shipped February 2026* — **the release page read in this pass says only "expanded top retailers coverage" and mentions neither** | Do not repeat either figure in any published text until re-verified |
| **Esri Retail MarketPlace Profile / Leakage-Surplus Factor** | The industry's canonical output, and **the incumbent retired it.** A sample report carries the notice: ***"This database is in mature status. While the data are presented in current year geography, all supply- and demand-related estimates remain vintage 2017."*** Esri's own reason, corroborated across its support and community channels: the database was built in 2003 for a brick-and-mortar market, *"using data sources that cannot adequately differentiate e-commerce sales from store-front sales"* | **It is not maintained.** Its replacement, **Esri Retail Demand by Industry — *"updated in June 2026; the vintage is 2026"*** — is **demand only**: it estimates consumer spending by NAICS category and *"shows where they are likely to purchase"*. **No supply side, therefore no leakage/surplus** |
| **Placer.ai** | Mobile-location foot traffic, trade areas, competitive benchmarking, custom enterprise pricing. Third-party-reported scale: $1.5 bn valuation at a July 2024 Series D, ~$100 m ARR, named enterprise customers | Foot traffic requires a licensed panel. Its pricing is unpublished and its methodology is not auditable by the buyer |
| **Buxton → Audiense** | The Buxton site-selection URL **301-redirects** to *"Audiense In-Person"*, which states *"The Buxton location intelligence platform is now part of Audiense"* and claims **44 billion foot-traffic data points**, **36 healthcare industry models**, **50+ data sources**, best-customer-profile matching, **"drive-time trade area overlap with your existing locations"** for cannibalisation, and forecast-versus-actual portfolio gap analysis | The consumer profiles and the forecast are proprietary by design. **The internal roster's "Buxton" row is stale as of March–July 2025** |
| **SiteZeus** | Relaunched as conversational **"Atlas"**, May 2026; predicts sales for candidate locations from existing store performance, delivered as software rather than consulting | A sales forecast needs the customer's own store-level revenue. Model closed |
| **Kalibrate** | Machine-learning site selection with a consulting arm; plain-language geospatial querying via Azure AI, April 2025; forecasting depth concentrated in fuel and convenience network planning | Sector-narrow, model closed |
| **New entrants the internal roster missed** | **GrowthFactor** (site scoring + deal pipeline, explicitly transparency-positioned, **$200/month** published for a single seat, $5,000 for a 30-day discovery), **PassBy** (published tiers; claims 1.5 m US store locations and *"94% correlation to ground truth"* against in-store sensors), plus **MapZot.AI**, **Geod**, **SiteSeer**, **Unacast**, **SiteWise** and **Locate** appearing across 2026 comparison sets | Transparency is now a crowded claim, not a moat. **None of the pages read reports the sensitivity of a ranking** |
| **The methodological spine — not a vendor** | The **Huff model** (Huff, 1963): rather than drawing a boundary, assign every demand origin a *probability* of patronising each competing store from attractiveness and distance decay. Attractiveness in the original was selling-area square footage | A calibrated Huff model needs observed patronage or store-level sales. Neither is open in California. **This is the honest reason there is no cannibalisation feature here** |
| **The trade-area literature — the failure mode with a number on it** | A 2026 practitioner analysis of five delineation methods (rings, drive-time isochrones, gravity/Huff, competitor-equidistant Voronoi, census aggregation) measures the cost of the choice **on a California address**: the same site in **Hanford, California** returns **55,555 residents at $61,566 median income inside a three-mile ring** and **21,343 residents at $56,045 inside a five-minute drive time** — a **2.6-to-1 population gap produced purely by method choice, before any analysis runs**. Its warning: *"Get it wrong, or worse, draw it without a defensible reason, and every downstream figure … inherits the error"* | No vendor reports what its trade-area choice cost the answer |

**What the benchmark set proves, in one line.** The market splits into **licensed-data platforms** whose
value is the panel and **AI-scoring platforms** whose value is the closed model, and in 2026 both wrapped
themselves in a chat interface. **Every one of them ships a score. Not one of them ships the score's
stability.**

### 1.0d THE DATA QUESTION — settled here, in §1, and not deferred

**Four things this business question appears to need are licensed, and three more are not published at all.**
Each is named and each is excluded, in §1, before any design depends on it.

| What the question seems to need | Status | What that forbids |
|---|---|---|
| **Store-level sales and revenue** | Not published. The customer's own, or nothing | **No sales forecast.** The app cannot say what a site will turn over |
| **Retail receipts by store location** | **Not obtainable.** California's only public retail-supply source reports by **permit holder's registered address, not store location**, consolidating multi-site and online sellers onto one permit; small cities are suppressed; its business types are not NAICS; and its portal answered **HTTP 403 to a server-side fetch on four separate probe dates** | **No leakage/surplus, no retail gap.** Modelling it would fabricate the one number that moves capital — and, per §1.0c, the incumbent stopped shipping it for a related reason |
| **Foot traffic / observed visits** | **Licensed** (Placer.ai, Audiense/Buxton, Unacast, SafeGraph/Advan, Foursquare). The only open California visit data is a **19 April – 9 May 2020 lockdown window** | **Never observed.** Quarantined behind an explicit badge and used for nothing. **No cannibalisation study**, which needs observed patronage |
| **Rents, lease comps, GLA by unit, tenant rosters** | **Licensed** (CoStar, LightBox, Reonomy) | No deal economics, no occupancy cost, no centre roster |
| **Parcel-accurate site boundaries and assessor attributes** | **County-by-county.** There is **no queryable statewide California parcel service** — the statewide layer carries one attribute, caps at 100 rows and does not support `query` | No statewide parcel analytics. A site is a point with a labelled buffer, not a measured footprint |
| **Household demand and spending power** | **OPEN — and this is the pass's most consequential correction** (below) | Nothing. The scoring arithmetic survives intact |

**The demand spine: the blocker was on the API, not on the data.** The 2026-07-28 study bound a
vendor-enriched tract layer for household counts and the nine-bucket income distribution, noting a
redistribution question and telling the builder to *"keep the ACS fallback wired."* That instruction was
right in intent and wrong in mechanism: the **ACS 5-year API is key-gated** — a bare tract call returns
**HTTP 302 to a missing-key page with `Content-Length: 0`**, re-confirmed 2026-09-02. **The data is not
gated.** The **bulk ACS 5-year summary file** downloads with no key at **HTTP 200, 17.9 MB per table**, and
carries **9,129 California tract rows with margins of error**. Joined to census **TIGERweb** geometry on
`GEO_ID`, with the federal risk index's measured tract **population** (**9,106 California tracts,
39,501,350 people**) as the denominator, that is a fully keyless spine. **Table `B19001` is the direct
equivalent of the nine-bucket enriched income distribution, so this app's scoring arithmetic is entirely
reproducible without the licensed layer.** What is lost is only vendor **model** output — the forward
projections, modelled disposable income and modelled home value. **The enriched layer therefore drops to a
badged overlay that may be displayed, labelled as modelled, and may not source any figure that leaves the
app** — not in an export, not in the committee packet, not in a quotable indicator. Three sentinel values
must be filtered before use: **140 tracts top-coded at `250001` with a margin of error of `-333333333`, and
126 suppressed at `-666666666`.**

**A second data fact reshapes what the competitive set can claim.** The open California points-of-interest
register is a **single vendor snapshot dated 2020-05-06 across every one of its 82,905 rows** — not just
the visit columns, but the geometry, the brands, the industry codes and the street addresses. It is **six
years and four months stale**, and its retail, restaurant and hospitality services are **one extract sliced
into three disjoint industry cuts**, not three independent registers. The quarantine on the visit columns
is correct and insufficient: **the register must be dated on the face of the app**, and a competitor count
is a count in a dated register, never a claim about who is trading today.

**Does the solution survive the data question? Yes, and on firmer ground than the study it replaces.** The
question *"which of these sites leads, and how sure are we"* needs **relative** demand, spending power,
traffic exposure, competitive density and transit access across a handful of candidates — every one of
which is answerable from keyless open data. It does **not** need an absolute revenue number, which is the
lane that is licensed or unpublished. **The reshaping already happened at the original design and it holds:
the question was never "how much will it sell", and that is why it survives where a forecasting product
would not.**

**Valuation is a §1 concern here too, and the answer is that this is not a valuation.** The honest answer to
this question is a **ranking under stated assumptions**, not an opinion of value. No capital value, no
rent, no yield, no residual land value, no market value of any site. The packet is evidence for whoever
signs the number, and the boundary is printed where the reader can see it.

### 1.0e The honest scope, and the coverage that has to be stated

**The verified market is US-California, because that is where the property data is verifiable — not
necessarily where the buyer is.** Every criterion this app scores has a keyless, CORS-reachable California
source that was probed and re-probed: tract demand, the points-of-interest register, state highway traffic
counts, the transit-areas product behind the parking gate, and the incorporated-city frame. The buyer may
sit anywhere; the evidence sits in California, and the app says so on its face. A **Maryland** column exists
in the data table and is deliberately thin — one key candidate layer was **unreachable (HTTP 000)** on
probe — and it is recorded as thin rather than filled in.

**And "California" is not a coverage claim in this category — but this app's coverage question is a
different one, and it should be stated as such.** This application **binds no parcel frame**. Its geometry
is census tracts, points of interest, traffic stations, transit polygons and city boundaries, all of which
are **published statewide**. So the coverage statement is **per layer, not per county**, and it is a count
printed beside the map:

- **Tracts: 9,107** statewide, of which the state transport-equity index scores **8,035** — the roughly
  **1,000-tract gap renders "not covered" and is never imputed**, and that index measures transport burden,
  not spending power.
- **Points of interest: 82,905**, one snapshot, dated 2020-05-06.
- **Traffic: 13,919 rows for roughly 6,960 stations**, every station duplicated exactly twice, every count
  field string-typed, and **no vintage field at all** — the count year comes from the truck-volume sibling.
- **Transit areas: re-counted at build time, never hard-coded.** In five weeks between probes the areas
  moved **20,558 → 21,039 (+481)** and the stops **48,662 → 48,112 (−550)**, and the layer carries no
  vintage field to explain either.
- **Jurisdictions: 483 incorporated cities.** Unincorporated county territory appears in no city layer, so
  it renders **"unincorporated — county jurisdiction"**, never as a blank. The demonstration slate spans
  both cases naturally, in **Sacramento County**.

**Where a parcel frame is genuinely needed — a measured site footprint, an assessed value, a site
acreage — the honest county answer is four, not fifty-eight.** A five-county probe returned **4,535,825
bindable parcels**: **Los Angeles 2,432,860** (with assessed value and the Proposition 13 base year, and no
owner name), **San Diego 1,089,753** and **Santa Clara 504,648** as geometric frames only, and
**Sacramento 508,564 active** behind an allow-list that drops all twelve owner-identity fields. **Orange
County returned no attributes at all and is not bindable.** Everything else renders **NOT COVERED**. This
app does not require that frame today; §1.0f explains the one number that would.

**What this is not.** Not a sales forecast. Not a calibrated Huff model and not a cannibalisation study.
Not a leakage/surplus or retail-gap calculator. Not a foot-traffic product. Not a system of record for
parcels, leases or tenants. Not a legal determination on parking, zoning or entitlement — the half-mile
transit test is necessary but not sufficient, and the finding belongs to the jurisdiction. Not an opinion
of value. Not a substitute for a site visit. **Every screen and every export says so, and every number
carries its source and its vintage.**

**Identity and licence, as rules.** No owner name and no natural person's address enters any layer, popup,
table or export; bound fields pass an explicit allow-list. Licensed vendors are named as the incumbent and
as an optional customer-supplied upload, never shipped, mirrored or derived from — **answering an anonymous
HTTP request is not a licence**. A firm that already licenses a commercial extract pushes it **in** as an
additional criterion, because the criterion list is data-driven rather than hard-coded. That is the
coexistence story, and it is the same one either way: **the model is open, so their data stays theirs.**

**Language.** This application ships **English only**, left-to-right throughout, with no language switcher,
no bilingual field aliases, popup labels, legend labels, indicator captions, chips, export headers or PDF
strings. Nothing in the verified California business research surfaced an audience that needs a second
language, and the statutes, standards and services the product is argued in are all English. **Recorded as
an out-of-scope finding, not a decision taken here:** if a deployment market genuinely needs a second
language, that is an allocation decision, not a §1 one.

### 1.0f The number that would be NEW

Three, and the first is the one the whole product is for.

**1 · The flip margin — the smallest single-weight change that reverses each adjacent pair, with a verdict.**
For every pair of adjacent ranks, the app solves for the minimum move in one criterion's weight that would
put the lower site above the higher one, prints it as a chip, and calls the pair **robust** or **fragile**
against a stated threshold. **This is the published critical-criterion method of §1.0b applied to a
weighted sum model that the incumbent's own documentation describes in the same terms** — and **no page
read in this pass, vendor or comparison, reports it**. There is a structural reason, and it is the best
argument in the recipe: **a vendor whose asset is a closed model cannot publish how unstable its own answer
is.** We can, because we sell nothing inside the model. The number is worth money precisely to the person
who has to defend the choice in a room: it converts *"the model picked site 3"* into *"site 3 wins unless
you believe traffic exposure is eight points more important than you said, in which case site 2 wins."*

**2 · The trade-area band's own flip margin, read against a published range.** The band is an assumption
with the same power as any weight, and the delineation literature measures its cost on a California address
at **2.6-to-1 on population before any analysis runs**. ICSC publishes a defensible band per centre
type — **3 miles for a neighbourhood centre, 3–6 for a community centre, 5–15 for a regional mall.** So the
app can print the second sentence nobody else prints: **how far the stated band would have to move before a
pair reverses, and whether that move stays inside the published range for the centre type being built.** A
flip that requires leaving the standard's own range is a strong result. A flip that happens inside it means
the slate was never decided by the data. **This is a sensitivity reading of a single stated definition —
it is emphatically not a comparison of rival catchment definitions, and §1.1 makes that boundary
explicit.**

**3 · The share of the competitive set that is statutorily convertible — named as a finding, not shipped as
a statewide number.** After AB 2243, a **regional mall site of less than 100 acres** is an eligible
mixed-income by-right housing site, and ICSC's own table puts a regional mall at **40–100 acres**. A
competitor that can become housing is not a permanent competitor, and no benchmark models that at all.
**The honest limit is stated with it:** computing it needs site acreage, site acreage needs a parcel or
footprint frame, and California publishes none statewide — so this is answerable **in the four bound
counties and nowhere else**. It stays **labelled statutory context on the dossier**, exactly as the
commercial-corridor test does, until a design pass decides to bind a county frame for it. Inventing a
statewide corridor or acreage geometry to compute it would be the precise sin this study accuses the
incumbents of.

### 1.0g Five reshapes this study makes to the shipped design

*The purpose sentence, the buyer, the unit of answer, the template and the collision rulings are ruled and
stand. These five change what the build must say or do.*

1. **The pitch moves from transparency to stability.** Transparency is now a contested claim sold from
   **$200/month** by an entrant whose product is five reshapeable weighted lenses with traceable inputs.
   *"We show the arithmetic"* is no longer a differentiator on its own. **The claim is the flip margin, named
   against its published method**, and the marketing text, the deck and the packet should lead with the
   second clause of the question, not the first.
2. **Leakage/surplus stops being a limitation we concede and becomes a finding we report.** The industry's
   canonical output is **frozen at 2017 vintage and in mature status**, retired by its own vendor because
   its sources *"cannot adequately differentiate e-commerce sales from store-front sales"*, and its 2026
   replacement is **demand-only**. The scope note should say that, with the vintage, instead of apologising
   for an absent feature. **We are not behind the incumbent on this number; there is no incumbent number.**
3. **The trade-area band becomes a first-class assumption, defaulted from a published standard and
   flip-tested like a weight.** Default the band from the ICSC centre type the user is building, show the
   standard's own range, and report the band's flip margin. **Drive-time is not available as a default:**
   the community routing endpoint the earlier pass recorded as live was **down on six consecutive attempts
   ten days later**, so bands are **rings, labelled as straight-line buffers on screen and in every export**,
   and any drive-time claim must name a self-hosted engine and where it runs.
4. **The parking-gate note needs three corrections and one addition.** Correct the statutory chain
   (§ 65863.2(e)(5) → PRC § 21155 → § 21064.3, including regional-transportation-plan stops), correct the
   headway to **20 minutes** for the bus-route intersection while keeping **15 minutes** for the
   high-quality transit corridor, and **state the written-findings exception**, which is the actual
   justification for rendering *"relief likely — confirm"* rather than a determination. Add the corridor's
   statutory geometry — **a non-freeway street with a right-of-way of 70 to 150 feet** — so the reason the
   app does not compute corridor eligibility is a **missing statewide right-of-way-width layer**, not a
   missing definition. That is a much stronger sentence, and it is the true one.
5. **The demand spine is keyless, and the licence caveat is retired.** Bind the bulk ACS summary file plus
   census geometry plus the federal measured population; filter the three sentinels; demote the enriched
   layer to a badged overlay barred from sourcing any exported figure. **No demand number in this app need
   carry a licence caveat any more.** And **date the points-of-interest register on the face of the app** —
   the whole snapshot, not only its quarantined visit columns, is dated 2020-05-06.

---

### 1.1 Sibling collisions — RULED, and written out in full

*Standalone. This section names every neighbouring product this application could be confused with, the
device each one owns, and what that forbids here. Nothing below refers the reader to another file, because
a finished recipe cannot: everything a builder must respect is stated here, in words.*

#### What this application owns, and what that means

This application is the built exemplar of its product family, and **nine devices are reserved to it**. They
are listed so that no sibling reuses them, and so that this application's own build never quietly waters
one of them down:

1. **The five-weight assumption rail that renormalises to 100** — a left-hand column of criterion weights
   where moving one silently rebalances the others so the set always sums to 100, and the whole application
   re-reads from it.
2. **The decomposed slate** — a ranked column of candidates where each row's score bar is broken into its
   weighted criterion contributions, read left to right inside the bar.
3. **The flip margin and its ROBUST / FRAGILE verdict** — between each adjacent pair of ranks, the smallest
   single-weight change that would reverse that pair, printed as a chip with a two-state verdict and a
   stated fragility threshold.
4. **The site dossier with its nine-bucket household-income distribution** — a per-candidate page carrying
   an income histogram in nine published buckets, a competitor table by industry code, an evidence list with
   per-source vintages, and a state-statute context note.
5. **The open · expand · close estate page** — the same score run over the customer's existing sites, with
   the three verbs as tabs, each carrying its own saved map state.
6. **The printable committee packet** — a modal, dark-on-white document generated from live application
   state, carrying the ranked table, each pair's flip margin, the fragility rule in words, the selected
   site's evidence and the scope disclaimer.
7. **Deep-linkable weights** — the weight set, the category and the trade-area band travelling in the URL so
   a generated packet is reproducible from its link.
8. **The incorporated-city versus unincorporated-county jurisdiction read** — resolving a point to a named
   city or, failing that, to *"unincorporated — county jurisdiction"*, never to a blank.
9. **Areal apportionment across partially covered tracts** — splitting a tract's population by the fraction
   of its area inside the study shape, with the alternative named as the error it is. Counting whole tracts
   overstated demand by **+35.1 %** at the one candidate site where it was measured.

**Owning devices is the smaller half of this section. The larger half is the ground this application may not
take**, because in this product family the collisions run outward into neighbouring families whose apps are
already built, and identical data is the norm rather than the exception. **The act is the only thing that
separates the products.**

#### The sibling on the other side of the acquisition decision

A neighbouring application in this same family gates **one piece of land before it is a candidate at all**,
for a land team deciding whether to option it, walk away, or pay for a Phase I environmental assessment. Its
criteria are **binary or categorical, and some of them are fatal**: access, zoning and its statutory
overlays, utility service, hazard, contract encumbrance. Its unit of answer is a **per-constraint finding
with a clearability state** — present · clearable by a named instrument on a named statutory clock · fatal ·
**unknowable from the public record** — accumulated in **a tray that survives navigation** against a
**drawn footprint**, and exported as an **unordered screening memo with a coverage statement**.

**Both applications survive, and the reason is structural rather than cosmetic. A fatal constraint cannot be
traded off against a weight.** A conservation contract or a mapped fault trace does not become acceptable
because you value demand more highly. **What that forbids here:** this application must not introduce a
veto-bearing criterion, must not gate the slate behind a pass/fail screen, must not render a constraint
verdict of any kind, and must not accumulate findings in a persistent tray. **Every criterion here always
produces a number**, and the moment one of them can kill a candidate outright, the flip margin between that
candidate and its neighbour becomes meaningless. The fourth verdict state — *unknowable from the public
record* — belongs to that application and has no place on this slate. This application also draws no site
footprint: its unit is a **point with a labelled band**, and it must not migrate to a sketched polygon and a
per-constraint query.

#### The assessment sibling

A neighbouring application in this family reads a county assessment roll for an owner or their agent
deciding whether to contest an assessment. It owns **the swipe between assessed value per unit area and
base year over the same parcels**, one legend and one class-break set with extents synced both ways, a
**divergence readout** naming the share of parcels whose two ranks disagree, and **a parcel opened against
its immediate comparables**.

**What that forbids here:** this application renders no assessed value, no assessment base year, no
exemption or appeal status, and no comparables set of any kind. It runs no two-surface swipe and prints no
divergence share. It states no opinion of value, which is a rule both applications share and neither may
relax. A candidate's cost basis, if the customer supplies one, is an input the customer typed — never a
figure this application read off a roll.

#### The estate sibling, and the boundary is finer than it looks

A neighbouring application in this family answers what an organisation owns **and leases**, re-scoping the
estate to whatever reaches a **lease or tenure event** inside a planning horizon. It owns **the horizon bar
that re-scopes the estate**, the tenure map that repaints behind it, the space and liability rolling off,
and a per-asset event series.

**This is the closest boundary in the set, because this application also runs a page over the customer's own
sites.** The distinction is exact and it must survive into the build: **the estate page here runs the same
site score over existing sites, under the three verbs open · expand · close.** It carries **no tenure, no
lease event, no lease expiry, no horizon bar, no book or insured value, and no liability figure**. It never
re-scopes by date. A site appears on it because the customer put it there, and it is scored on exactly the
five criteria the candidates are scored on. **The moment a lease date drives what is on screen, this is the
other application.**

#### The landlord sibling

A neighbouring application in this family serves a **landlord filling a vacant unit**, and its unit of
answer is **a named missing retail category with its peer-presence rate**: cluster centres by footprint,
classify by industry code, band them by shopping-centre type, and report the categories carried by most peer
centres in the same band and absent here, brushed from a **category-presence band** that cross-filters the
map and a gap list.

**A retailer choosing a site is not a landlord choosing a tenant. This application scores places; that one
names a category.** **What that forbids here:** this application names no missing retail category, computes
no peer-presence rate, builds no peer set of comparable centres, and uses no brushable category-presence
band as navigation. Its competitor table is a **count of the competitive set by industry code inside one
candidate's stated band** — a local density input to a score, not a roster compared across centres. The
shopping-centre classification may be used here **only** to default and bound the trade-area band by centre
type; it may not be used to construct a peer group or to report a presence gap.

#### The programme sibling

A neighbouring application in this family tracks a development programme from entitlement through permit to
completion, and its unit is a **per-jurisdiction stage conversion rate and lag** applied to projects already
in a programme. **The boundary is ownership: that application's subjects are already owned; this
application's candidates are not owned at all.** **What that forbids here:** no construction or entitlement
stage, no permit record, no delivery date, no programme, no slippage list, and no jurisdiction-level lag.
This application reads a jurisdiction only to name which city or unincorporated county a candidate sits in.

#### The lender-and-insurer family — eleven built applications

Eleven applications in the neighbouring lender-and-insurer family are **built and live**, and their act is
to **price, provision and disclose** an exposure against a book somebody else occupies. Four devices are
theirs and are barred here:

- **The per-address peril sheet** — one pin, one address, a grid of synchronised single-peril panes each
  carrying its own class, its own vintage and its own dashed line to the nearest differing boundary,
  assembled into a statutory-style disclosure sheet, with the panes deliberately never averaged into one
  grade.
- **The per-asset exposure score** — every asset scored across perils on each peril's own published severity
  rungs, with a return-period stepper that re-scores the portfolio in place, a band-change counter naming
  the movers, and a per-asset decomposition saying which peril, which layer and which vintage produced the
  band.
- **The scenario-pathway comparison** — two synchronised panes stepping a horizon with a divergence readout.
- **The limit ledger** — buckets ranked by utilisation of a board-approved line, breaches pinned to the top,
  with the denominator on screen at all times.

**This application computes no peril score, prints no return-period stepper, draws no
distance-to-the-nearest-differing-boundary line, assembles no per-address hazard sheet, steps no horizon in
two synced panes, and ranks nothing by limit utilisation.** Hazard is not one of its five criteria and must
not become one by the back door: if a customer adds a hazard variable as a criterion of their own, it enters
as an ordinary continuous input to the weighted score, never as a graded exposure band. **The per-asset
decomposition device is theirs; the decomposition here is of a suitability score into weighted criterion
contributions, and the two must not be made to look alike.**

**One further shape is spent.** The **one-address verdict** — a single searched address resolving to a
single printed determination — ships elsewhere in this library. This application's unit is a **slate of
candidates compared against each other**; its dossier is a per-candidate page reached from inside that
slate, and it must never be reachable as a standalone address-lookup that prints a verdict on one site.

#### The brand family — the denominator, and a boundary this application must hold carefully

The neighbouring marketing family owns **the denominator bench**: a live share fraction as the navigation,
with the competing catchment definitions as chips above it and the spread of every other defensible reading
as a band beneath, where clicking a tick on the band makes the whole application adopt that definition. Its
buyer is **a brand measuring itself against rivals** and its unit of answer is **a percentage**.

**This application asks no share question, states no denominator, and emits no percentage of a market.**
It **states one catchment definition, draws it once, and labels it a straight-line buffer on screen and in
every export.**

**This is the boundary that needs care, because this study proposes flip-testing the band.** The two are not
the same device and the difference is load-bearing. **Reporting how far the one stated band would have to
move before a pair of candidates reverses is a sensitivity reading of a single definition.** It reports a
distance in the band's own units against a published range for the centre type. It **does not** put rival
delineation methods side by side, **does not** offer ring, drive-time, gravity and Voronoi as selectable
alternatives, **does not** render a spread band of other defensible readings, and **does not** let a click
make the application adopt a different definition. **One definition, stated, with its stability reported —
never a bench of definitions to choose from.** If the build ever finds itself rendering two delineations at
once, it has crossed into the other family's product.

#### The environmental family — the transition matrix, barred outright

The environmental family owns **the from-class × to-class land-use transition matrix**: a grid of origin
classes against destination classes over successive official survey vintages, where clicking a cell narrows
the map, the table and the balance to exactly those acres, with a comparability ribbon greying the cycles
where the classification scheme changed. **This is barred here at any grain, in any skin, under any
label — including as a candidate site's land-use history.** The dossier's land-use and statute note is a
labelled paragraph with its source and vintage, never a matrix grid, and never navigation.

#### The public-sector family — the publisher of record

The neighbouring public-sector family maintains and publishes the registers this application *reads*: the
parcel and tenure register, the zoning and land-use atlas with its classification scheme, the permit record
as published, the address register and the public estate inventory. **Their act is to inform, and let the
reader act on the record. This application's act is to choose where to open.**

**What that forbids here:** this application publishes no register and re-publishes no city's record as a
record. It reads zoning, where it reads it at all, as labelled context in each jurisdiction's own published
vocabulary, and **never normalises it into a land-use classification product** — that normalisation belongs
to that family. It also may not use **the recourse ladder**: rungs ordered by the reader's own available
action, each with a live count, a clock, a reachability bar and the governing statute printed beside the
rule that assigned each item, including an empty rung that renders its own cause as content. **This
application orders nothing by the reader's available action and does not turn a statute into the
interface.** Naming the parking statute, the corridor definition and their thresholds *inside* a dossier
note is required here; making the statute the navigation is not available.

#### The barred devices, stated once as a list

Do not build, and do not re-skin: **the per-constraint clearability ledger and its fourth verdict state** ·
**the accumulating findings tray and the drawn site footprint** · **the unordered screening memo with a
coverage statement** · **the assessed-value-against-base-year swipe and its divergence readout** · **the
parcel-against-its-comparables row** · **the horizon bar and the tenure event clock** · **the missing-tenant
category and its peer-presence band** · **the per-jurisdiction stage conversion rate and lag** · **the
per-address peril sheet and its distance-to-the-nearest-differing-boundary line** · **the per-asset exposure
score and its return-period stepper** · **the scenario-pathway comparison** · **the limit ledger** · **the
tray of claims** · **the one-address verdict** · **the denominator bench and its selectable catchment
definitions** · **the from-class × to-class land-use transition matrix** · **the recourse ladder with its
per-rung clock and its statute beside the item** · and **the land-use classification atlas**.

**The one sentence that keeps this application distinct from every one of them:** it produces a **ranked,
decomposed slate of candidate sites under weights the user set, carrying between each adjacent pair the
smallest change in one of those weights that would reverse the pair** — and nothing on that slate is a
verdict, a value, a tenure event, a category name, a stage, an exposure band or a share.

## 2. UI design spec

**Template:** `open-design` — the silhouette is **"the swing slate."** It is the assigned shape for this
application and it is binding. No library silhouette carries *a rail of assumptions driving a ranked,
decomposed column whose protagonist is the stability of the ranking*, which is why this application is
designed freely under the freestyle charter (`recipes/COMPONENT-MANIFEST.md` §10) rather than scaffolded
from a template. **Everything a builder needs is written out below — nothing here requires looking an id
up in another file.**

### 2.0 The assigned skeleton, written out in full

This is the shape the application must have. It is stated here as the contract, before any of §4's
findings are applied to it.

> A **left-hand assumption rail** carries the trade-area band and a set of criterion weights that
> **renormalise to 100**, and the whole application re-reads from it. Beside it stands **the slate**: a
> ranked column of candidate sites where **each row's score bar is broken into its weighted criterion
> contributions**, read left to right inside the bar, and where **between each adjacent pair of ranks sits
> a chip carrying the smallest single-weight change that would reverse that pair**, with a two-state
> verdict against a stated fragility threshold. A **map takes half the screen on every page** and repaints
> its rank symbology as the order changes. A **KPI row** sits above the slate. An **evidence strip**
> beneath carries the selected site's facts on one side and, on the other, one line per source naming its
> vintage and its caveat. Two further pages carry a **per-candidate dossier** and an **open · expand ·
> close** page that runs the same score over the customer's own sites. At least three live `connections`
> fire on first render. Registry widgets and manifest config keys only, plus any new widget introduced
> under the charter's escape hatch **with a named day-1 fallback**.
>
> **Boundaries that come with the skeleton:** every criterion **always produces a number** — no criterion
> may veto a candidate, because a fatal constraint cannot be traded off against a weight and a flip margin
> against a vetoed candidate is meaningless · a missing input is **flagged and excluded from that site's
> weight base**, never scored zero · the trade-area band is **one stated definition**, drawn once and
> labelled, never a bench of rival definitions · the application states **no opinion of value**, forecasts
> **no sales**, computes **no leakage or surplus**, and observes **no foot traffic** · every number carries
> its source and its vintage on the face of the application and in every export.

```
┌ HEADER ────────────────────────────────────────────────────────────────────────────────────────────┐
│ SITE SELECTION — the swing slate     Category [ Grocery Stores · NAICS 4451 v ]    [◐] [⧉] [pages]  │
│ NOTICE (persistent, never the status line):                                                         │
│  "A SCREENING AND RANKING under assumptions you set — not a sales forecast, not a valuation, not a   │
│   determination on parking, zoning or entitlement. Trade area = STRAIGHT-LINE BUFFER. Competitive    │
│   register vintage 2020-05-06. Demand: ACS 2019-2023 5-year, 9,129 CA tracts, areally apportioned."  │
├──────────────────┬──────────────────────────────────────┬───────────────────────────────────────────┤
│ ASSUMPTION RAIL  │ THE SLATE                            │  MAP — half the screen, on every page     │
│ (panel, 320 px)  │ ┌KPI─┬KPI──┬KPI─┬KPI──┬gauge┐        │                                           │
│                  │ │lead│flip │ hh │comp │stab │        │  (o) candidate sites, sized and classed   │
│ Trade area       │ └────┴─────┴────┴─────┴─────┘        │      by rank band                         │
│  |----●-------|  │                                      │  ( ) the stated band of the selected site │
│  3.0 mi          │ #1 ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓  80.5           │      labelled "straight-line buffer"      │
│  straight-line   │    Elk Grove Blvd @ Bruceville       │   ^  competitors in category (NAICS)      │
│  neighbourhood   │    dem│spd│exp│cmp│acc               │   |  nearest de-duplicated AADT station   │
│  centre:         │  ROBUST · gap 21.0 pts               │  ▨▨  HQTA half-mile — advisory, AB 2097   │
│  published 3 mi  │    #2 would need demand ↑ 61.4       │  ░░  tracts, apportioned into the band    │
│                  │                                      │                                           │
│ Weights   Σ 100  │ #2 ▓▓▓▓▓▓▓▓▓▓▓▓  59.5                │                  ┌ house chrome cluster ┐ │
│  demand    ● 30  │    Laguna Blvd @ Bruceville          │                  │  +  −  ⤢  ◈  ▤  ≡   │ │
│  spend     ● 20  │  FRAGILE · gap 7.9 pts               │                  └──────────────────────┘ │
│  exposure  ● 20  │    traffic exposure ↑ 8.0 flips it   │                                           │
│  competit. ● 20  │                                      │                                           │
│  access    ● 10  │ #3 ▓▓▓▓▓▓▓▓▓ 51.6 · #4 · #5          │                                           │
│  reset           │                                      │                                           │
│ ─────────────────│ [ data actions v ] → export packet   │                                           │
│ missing input →  │                                      │                                           │
│ FLAGGED, never 0 │                                      │                                           │
│ ─────────────────│                                      │                                           │
│ legend (n of N)  │                                      │                                           │
├──────────────────┴──────────────────────────────────────┴───────────────────────────────────────────┤
│ EVIDENCE — the selected site           (half)   ║ PROVENANCE                              (half)     │
│ 42,689 households · 34 tracts, 17 partial,      ║ Demand      ACS 2019-2023 5-y B19001 · bulk file    │
│   areally apportioned                           ║ Spend       ACS 2019-2023 5-y B19001 · $100k+ share │
│ 31.4 % of households at $100,000+               ║ Exposure    Caltrans AADT · String-typed, de-duped  │
│ 135,000 AADT, Rte 99, count year 2023           ║             count year from the truck sibling       │
│ 15 stations in range (of 30 rows)               ║ Competitors POI register · vintage 2020-05-06 ·     │
│ 19 competitors, NAICS 4451                      ║             visit columns QUARANTINED, never used   │
│ Elk Grove — incorporated city                   ║ Access      HQTA · modelled, advisory only          │
│ Outside any mapped HQTA                         ║ Frame       9,129 tracts · 483 incorporated cities  │
└─────────────────────────────────────────────────╩─────────────────────────────────────────────────────┘
  ║ and │ = draggable splitter dividers  ·  every pane declares its own min size  ·  dark by default
```

**Phone (`responsive.small`).** The three-way `splitter` collapses to a `column`: the notice, then the KPI
row, then **the slate**, then the map at a fixed 55 vh, then the evidence strip. The assumption rail moves
to a `panel` with `dock:"bottom"`, collapsed, reached from a single control — because on a phone the slate
is the page and the rail is a tool. The notice and the slate's top two rows must never be scrolled past.

### 2.1 What §4 forced the design to change — read this before drawing anything

Seven probe findings reshape the skeleton. None is cosmetic, and four of them are new in this pass.

**(a) The demand spine is keyless, and it is a build-time bake rather than a live bind.** §4 **T16** shows
the bulk ACS 5-year summary file serves table **`B19001` — household income in 16 brackets — at HTTP 200,
68,859,942 bytes, with 9,129 California tract rows and a margin of error on every cell**, no key. §4 **T20**
shows it joins to Census TIGERweb tract geometry on `GEO_ID` **1:1 with zero orphans in either direction**.
But §4 **T19** shows the host **sends no `Access-Control-Allow-Origin` header at all**, so no browser can
fetch it.
**Consequence:** the `tracts` layer is **baked at build time** — download, filter, fold, join, publish — and
the application binds the published result, not the census. This is not a workaround: a bulk download
deployed inside the customer's own perimeter is what this category's sovereignty rule asks for, and the
live vendor service it replaces is the thing that had to be queried from outside it. The Esri-enriched
tract layer stays bound as a **badged overlay** labelled *modelled*, and **may not source any figure that
leaves the application** — not an export, not the committee packet, not a quotable indicator.

**(b) The spending-power criterion moves off a modelled median and onto a measured count.** §4 **T17**:
across California, **`B19001` carries zero sentinel values** — no top-code, no suppression, in any of its
35 columns — while the median-income table `B19013` carries **266** (140 tracts top-coded at `250001` with
a margin of error of `-333333333`, 126 suppressed at `-666666666`). A criterion built on a median therefore
has to filter 266 tracts out of every mean, break and ranking; a criterion built on the count table has
nothing to filter.
**Consequence:** *spending power* is **the share of households at or above a stated income threshold**
(default **$100,000+**, the sum of the four top brackets over the total), measured, sentinel-free, and
reproducible by the reader. Median household income still appears **on the dossier**, sentinel-filtered and
labelled — it is context, not a scoring input. §4 **T18** adds the one thing the count table does need
guarding: **83 California tracts report zero households**, a real zero that is also a zero denominator, so
a share is undefined there and renders **not covered**, never 0 %.

**(c) The nine-bucket income histogram survives the swap exactly, and this is worth stating precisely.**
§4 **T16** shows every edge of the nine published buckets the dossier draws falls on an ACS bracket edge, so
the fold is **exact arithmetic, not interpolation**: `<$15k` = brackets 2–3 · `$15–25k` = 4–5 · `$25–35k` =
6–7 · `$35–50k` = 8–10 · `$50–75k` = 11–12 · `$75–100k` = 13 · `$100–150k` = 14–15 · `$150–200k` = 16 ·
`$200k+` = 17. The folded margin of error is the ACS's own published rule for a sum — the square root of the
sum of the squared margins. **The signature demographic device loses nothing by becoming keyless.**

**(d) The recorded statewide traffic maximum was itself wrong, and that changes how the score normalises.**
§4 **T3**: a naive `orderBy AHEAD_AADT DESC` reports **99,000** as the statewide maximum, which the earlier
record correctly called a lexicographic artefact — but the "true maximum" that record then published,
**335,000**, is also wrong. Ordering server-side by `CAST(AHEAD_AADT AS INTEGER) DESC` returns **386,600**
(Orange County, Route 5, postmile 28.25, Tustin Ranch Road), and **14 rows — 7 real stations after
de-duplication — exceed 335,000**.
**Consequence:** min-max normalisation is scale-sensitive by construction, so the exposure criterion's
maximum is **read from the service with a server-side `CAST` at build time and printed beside the score**,
never read off a page of results and never hard-coded. A number that was wrong by 51,600 in a published
record is exactly the failure mode this application exists to make visible.

**(e) The basemap gallery is replaced, and the reason is a demonstration rather than an argument.** §4
**T24**: the raster tile hosts the earlier design shipped **answer HTTP 200 and serve a placeholder**. Bare
`tile.openstreetmap.org` returned **two different tiles as byte-identical 6,987-byte PNGs with the same MD5**
— an *"Access blocked"* card — and the CARTO raster CDN returned two tiles that **differ in size and MD5,
pass every automated check, and carry "API KEY REQUIRED · carto.com/basemaps/apikey" watermarked across the
real map**. Only looking at the tile caught the second.
**Consequence:** the gallery is the **one keyless basemap catalog** of the standard map controls
(`@strata/map-controls`, licence-tagged, verified live by the library). This application pins the
**faint-shading pair** — **OSM Gray Dark** (`vt-gray-dark`, the default, paired to dark mode) and **OSM Gray**
(`vt-gray`, paired to the light print mode), both keyless VersaTiles GL styles tagged commercial-ok —
because its 40/255 tract, band and transit fills and the dashed trade-area ring disappear on the busy
OpenStreetMap ground. Each style parses as a style, delegates only to its own host, and contains no key
(§4 T24). OpenFreeMap is no longer offered (deny-listed); the CARTO raster CDN stays deny-listed. The basemap
follows the theme with no wiring, and `mapControls.basemap.theme` / `theme.basemap` pin the pair.

**(f) The trade-area band is a first-class assumption with a published default range, and drive-time is not
available as one.** The shopping-centre classification standard publishes a typical trade area per centre
type — **3 miles** for a neighbourhood centre, **3–6** for a community centre, **5–15** for a regional mall,
**5–10** for a power centre, **8–12** for a lifestyle centre. §4 **T25** records that the community routing
endpoint the earlier pass called live was **down on six consecutive attempts**, and the surviving one
publishes no data vintage.
**Consequence:** bands are **rings**, labelled **"straight-line buffer"** on screen and in every export, and
defaulted from the centre type the user is building with the standard's own range shown beside the control.
A drive-time band is available only where the recipe **names a self-hosted OSRM or Valhalla and where it
runs**, and every travel figure carries **"car assumed"**. Because the band has the same power over the
answer as any weight, it is **flip-tested like one** — how far it would have to move to reverse a pair, and
whether that move stays inside the published range.

**(g) The competitive register is dated on the face of the application, and its object id is not what it is
called.** §4 **T9**: `data_version` returns exactly one distinct value, **`'20200506'`**, across all 82,905
rows — the geometry, the brands, the industry codes and the street addresses, not merely the quarantined
visit columns. §4 **T8**: the layer's real object-id field is **`OBJECTID_1`**, while a column *literally
named* `OBJECTID` holds unrelated values, and `objectIdFieldName` is **null**.
**Consequence:** the register's date is printed in the persistent notice and in every export, a competitor
count is stated as *a count in a register of that date* rather than a claim about who trades today, and
**every selection, join and popup binds `OBJECTID_1`**. Binding the decoy would highlight the wrong feature,
silently, on the busiest layer in the design.

### 2.2 Silhouette and signature loop

**A decision workbench with its own uncertainty on the page.** The **signature loop**: **move a weight** →
the score re-ranks → **the slate re-sorts and the flip chips recompute** → the map repaints its rank
symbology → the evidence strip and the committee packet follow. The **second loop**: select a row → the map
flies to that candidate and flashes it, the evidence strip fills with that site's facts and their vintages,
and clicking the row again **releases** it. The **third loop**: click a criterion segment inside a score bar
→ the slate's decomposition chart isolates that criterion and the map filters the tracts that produced it,
so the reader can ask *where did this number come from* without leaving the ranking.

**The integrity property the shape buys.** Every widget on the page reads from **one score output**. The
slate, the decomposition bars, four of the five indicators, the evidence list and the estate table all bind
to it by `dataSource.fromWidget`, so **no widget on screen can be showing a stale weighting**. A rank, a
flip chip and an evidence line are always the same reading of the same assumptions. That guarantee is
structural rather than a rule somebody has to remember, and it is what makes the flip margin trustworthy:
the margin printed between two rows is solved from the exact weights that drew those rows.

### 2.3 Pages

| Page | `type` | What it is | Why it exists |
|---|---|---|---|
| `slate` | `fixed` | **The swing slate** — the rail, the ranked decomposed column, the map, the evidence strip | **Page 1 alone answers the purpose sentence.** Everything else is support |
| `site` | `fixed` | **The site dossier** — one candidate: the nine-bucket income histogram, the competitor table by industry code, the evidence list with per-source vintages, and the state-statute context note | The committee's follow-up question is always *"why is site 2 second?"* |
| `estate` | `fixed` | **Open · expand · close** — the same five criteria run over the customer's own sites, as three tabs, each carrying its own saved map state | The published promise has three verbs and no vendor makes the third one first-class |

`splash` (`once:true`) teaches the flip margin in one sentence and states the scope. The page `header`
carries the title, the category picker, the share control, the theme switch, the page navigation and the
**persistent notice**. The page `footer` carries the evidence strip.

### 2.4 The `AppLayout` sketch

Registry widget types and manifest config keys only. The `slate` page is written out in full; the `site` and
`estate` pages are given as their body containers, because their widgets are configured identically.

```jsonc
{
  "version": "1",
  "theme": { /* §2.6 */ },
  "splash": {
    "title": "The swing slate",
    "body": "Set the weights on the left. The slate ranks your candidates and, between each adjacent pair, prints the smallest single-weight change that would reverse them. A screening and ranking under your assumptions — not a sales forecast, not a valuation, not a determination.",
    "once": true, "dismissible": true
  },
  "pages": [
    {
      "id": "slate", "title": "Slate", "type": "fixed",
      "header": { "kind": "row", "gap": 12, "children": [
        { "kind": "widget", "widget": { "id": "title", "type": "text",
            "props": { "as": "h2", "content": "Site Selection — the swing slate" } } },
        { "kind": "widget", "widget": { "id": "catpick", "type": "filter",
            "props": { "layerId": "competitors", "title": "Category",
              "fields": [ { "name": "top_category", "label": "Retail category", "type": "string" },
                          { "name": "naics_code",   "label": "NAICS code",      "type": "string" } ] },
            "dataSource": { "layerId": "competitors" } } },
        { "kind": "widget", "widget": { "id": "packet-slot", "type": "placeholder",
            "props": { "label": "Committee packet (primary button — pending the buttonClick emitter; export ships through data-actions today)", "minHeight": 36 } } },
        { "kind": "widget", "widget": { "id": "share", "type": "share", "props": { "title": "Share this reading" } } },
        { "kind": "widget", "widget": { "id": "theme", "type": "theme-switch", "props": { "initial": "dark" } } },
        { "kind": "widget", "widget": { "id": "nav", "type": "page-nav", "props": { "variant": "tabs" } } },
        { "kind": "widget", "widget": { "id": "notice", "type": "text",
            "props": { "as": "p", "content": "A SCREENING AND RANKING under assumptions you set — not a sales forecast, not a valuation, not a determination on parking, zoning or entitlement. Trade area = straight-line buffer. Competitive register vintage 2020-05-06. Demand: ACS 2019-2023 5-year, 9,129 CA tracts, areally apportioned." } } }
      ]},
      "root": {
        "kind": "splitter", "orientation": "h", "sizes": [26, 34, 40], "minSizes": [18, 24, 25],
        "resizable": true,
        "responsive": { "small": { "kind": "column" } },
        "children": [
          { "kind": "panel", "dock": "left", "title": "Assumptions", "width": 320,
            "minWidth": 260, "maxWidth": 460, "collapsible": true, "open": true,
            "responsive": { "small": { "dock": "bottom", "open": false } },
            "children": [
              { "kind": "widget", "widget": { "id": "band", "type": "near-me",
                  "props": { "title": "Trade area — straight-line buffer", "defaultKm": 4.83 } } },
              { "kind": "widget", "widget": { "id": "bandnote", "type": "text",
                  "props": { "as": "p", "content": "3.0 mi. Neighbourhood centre — the classification standard publishes 3 miles for this type. A ring is a straight-line buffer, on screen and in every export." } } },
              { "kind": "widget", "widget": { "id": "weights", "type": "weighted-overlay",
                  "props": { "criteria": [
                      { "field": "n_demand",   "label": "Household demand",  "weight": 30 },
                      { "field": "n_spend",    "label": "Spending power",    "weight": 20 },
                      { "field": "n_exposure", "label": "Traffic exposure",  "weight": 20 },
                      { "field": "n_compete",  "label": "Competition",       "weight": 20 },
                      { "field": "n_access",   "label": "Transit access",    "weight": 10 } ] } } },
              { "kind": "widget", "widget": { "id": "policy", "type": "text",
                  "props": { "as": "p", "content": "A criterion with no input is FLAGGED and excluded from that site's weight base. It is never scored zero." } } },
              { "kind": "widget", "widget": { "id": "lg", "type": "legend",
                  "props": { "title": "Legend", "interactive": true, "visibleOnly": true } } }
            ]},
          { "kind": "column", "gap": 8, "children": [
            { "kind": "row", "gap": 8, "children": [
              { "kind": "widget", "widget": { "id": "k-lead", "type": "kpi",
                  "props": { "label": "Leading site" }, "dataSource": { "fromWidget": "score" } } },
              { "kind": "widget", "widget": { "id": "k-flip", "type": "kpi",
                  "props": { "label": "Flip margin, #1 to #2", "unit": "pts" },
                  "dataSource": { "fromWidget": "score" } } },
              { "kind": "widget", "widget": { "id": "k-hh", "type": "kpi",
                  "props": { "label": "Households in band", "stat": { "field": "hh_total", "op": "sum" } },
                  "dataSource": { "fromWidget": "score" } } },
              { "kind": "widget", "widget": { "id": "k-comp", "type": "kpi",
                  "props": { "label": "Competitors in category", "stat": { "field": "OBJECTID_1", "op": "count" } },
                  "dataSource": { "layerId": "competitors" } } },
              { "kind": "widget", "widget": { "id": "k-stability", "type": "gauge",
                  "props": { "label": "Ranking stability", "thresholds": [25, 60], "stat": { "field": "stability", "op": "max" } },
                  "dataSource": { "fromWidget": "score" } } }
            ]},
            { "kind": "widget", "widget": { "id": "score", "type": "flip-meter",
                "props": { "normalize": "minmax", "missingPolicy": "flag", "fragileBelow": 8,
                           "criteriaFrom": "weights", "bandFrom": "band" },
                "dataSource": { "layerId": "candidates" } } },
            { "kind": "widget", "widget": { "id": "slate", "type": "decision-slate",
                "props": { "title": "The slate", "showFlipChips": true },
                "dataSource": { "fromWidget": "score" } } },
            { "kind": "widget", "widget": { "id": "slatebars", "type": "stacked-bar",
                "props": { "title": "Score decomposition", "horizontal": true, "thickness": 22,
                           "series": [] }, "dataSource": { "fromWidget": "score" } } },
            { "kind": "widget", "widget": { "id": "da", "type": "data-actions", "props": { "hideWhenEmpty": false } } }
          ]},
          { "kind": "section", "mode": "fixed", "children": [
            { "kind": "widget", "widget": { "id": "map", "type": "map",
                "props": { "config": { "$ref": "layers.json" },
                           "mapControls": { "basemap": { "theme": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" } },
                                            "scale": true } } } }
          ]}
        ]
      },
      "footer": { "kind": "splitter", "orientation": "h", "sizes": [50, 50], "minSizes": [25, 25],
        "responsive": { "small": { "kind": "column" } },
        "children": [
          { "kind": "widget", "widget": { "id": "evidence", "type": "table",
              "props": { "title": "Evidence — the selected site", "viewportHeight": 152,
                         "oidField": "site_id" },
              "dataSource": { "fromWidget": "score" } } },
          { "kind": "widget", "widget": { "id": "provenance", "type": "table",
              "props": { "title": "Provenance", "viewportHeight": 152,
                         "columns": ["input", "source", "vintage", "caveat"],
                         "rows": [
                           { "input": "Demand",      "source": "ACS 5-year summary file, table B19001, joined to Census TIGERweb tract geometry", "vintage": "2019-2023 5-year", "caveat": "areally apportioned into the band; 9,129-tract frame" },
                           { "input": "Spend",       "source": "same table — share of households at $100,000+", "vintage": "2019-2023 5-year", "caveat": "no sentinels in California; 83 zero-household tracts render not covered" },
                           { "input": "Exposure",    "source": "Caltrans Traffic AADT + Truck Volumes AADT", "vintage": "count year from EST_YEAR; blank where the sibling has no join", "caveat": "String-typed — CAST to integer; stations de-duplicated on RTE+PM" },
                           { "input": "Competitors", "source": "California points-of-interest register", "vintage": "2020-05-06 — the WHOLE register", "caveat": "visit columns quarantined and never used; OID is OBJECTID_1" },
                           { "input": "Access",      "source": "High Quality Transit Areas", "vintage": "no vintage field — count re-read at build time", "caveat": "modelled planning product; advisory only, never a determination" },
                           { "input": "Jurisdiction","source": "Incorporated city boundaries", "vintage": "483 incorporated cities", "caveat": "unincorporated territory renders unincorporated — county jurisdiction, never blank" }
                         ] } } }
        ]}
    },

    { "id": "site", "title": "Site dossier", "type": "fixed",
      "root": { "kind": "splitter", "orientation": "h", "sizes": [50, 50], "minSizes": [30, 30],
        "responsive": { "small": { "kind": "column" } },
        "children": [
          { "kind": "column", "gap": 8, "children": [
            { "kind": "widget", "widget": { "id": "fi-site", "type": "feature-info",
                "props": { "title": "This candidate", "emptyText": "Select a candidate on the slate or on the map." },
                "dataSource": { "layerId": "candidates" } } },
            { "kind": "widget", "widget": { "id": "incomechart", "type": "chart",
                "props": { "charts": [ { "id": "inc", "kind": "bar", "title": "Households by income band — the trade area, apportioned",
                                         "field": "bucket", "valueField": "households" } ] },
                "dataSource": { "fromWidget": "score" } } },
            { "kind": "widget", "widget": { "id": "comptable", "type": "table",
                "props": { "title": "The competitive set inside the band", "oidField": "OBJECTID_1",
                           "columns": ["location_name","brands","top_category","sub_category","naics_code","street_address","city"],
                           "virtualize": true },
                "dataSource": { "layerId": "competitors" } } },
            { "kind": "widget", "widget": { "id": "statute", "type": "text",
                "props": { "as": "p", "content": "Statutory context, not a determination. A project within half a mile of a major transit stop may be relieved of minimum automobile parking, but the agency may impose parking anyway on written findings made within 30 days of a complete application. The half-mile is necessary, not sufficient. Commercial corridors carry a by-right housing pathway, so part of the competitive set around this pad is statutorily convertible; computing the share needs site acreage, and California publishes no statewide parcel or footprint frame." } } }
          ]},
          { "kind": "section", "mode": "fixed", "children": [
            { "kind": "widget", "widget": { "id": "sitemap", "type": "map",
                "props": { "config": { "$ref": "layers.json" },
                           "mapControls": { "basemap": { "theme": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" } }, "scale": true } } } }
          ]}
        ]} },

    { "id": "estate", "title": "Open · expand · close", "type": "fixed",
      "root": { "kind": "views", "nav": "tabs", "views": [
        { "id": "open",   "title": "Open",
          "mapState": { "definitionExpression": { "estate": "verdict = 'open'" } },
          "content": { "kind": "widget", "widget": { "id": "estatetable", "type": "table",
              "props": { "title": "Your sites, scored on the same five criteria — ascending, so closure candidates surface first", "oidField": "site_id" },
              "dataSource": { "fromWidget": "score" } } } },
        { "id": "expand", "title": "Expand",
          "mapState": { "definitionExpression": { "estate": "verdict = 'expand'" } },
          "content": { "kind": "widget", "widget": { "id": "estatebars", "type": "stacked-bar",
              "props": { "title": "Decomposition", "horizontal": true, "series": [] },
              "dataSource": { "fromWidget": "score" } } } },
        { "id": "close",  "title": "Close",
          "mapState": { "definitionExpression": { "estate": "verdict = 'close'" } },
          "content": { "kind": "widget", "widget": { "id": "estatenote", "type": "text",
              "props": { "as": "p", "content": "The same score, the same weights, the same evidence — run over sites you already hold. No lease event, no tenure, no expiry date, no book or insured value drives what is on this page." } } } }
      ]} }
  ],
  "connections": [ /* §2.5 */ ]
}
```

**One thing in that sketch is deliberate and easy to misread.** `map.props.mapControls` configures the
**standard map controls** — the fixed cluster top-right (zoom in · zoom out · home | layers · basemap · legend ·
full screen) with one drawer beside it, the layer list or the basemap gallery — rather than a hand-built
control family. The earlier pass built its own because it wanted one glyph treatment across all three; the
standard cluster already gives that, and it also carries the *Follow the theme* row that this design's
basemap pairing depends on. The drawer is **resizable** (an edge grip, drag or ←/→, clamped 260–520 px; the
dragged width is session state, never saved). **Esc** unwinds one layer at a time: an open **popup window**
first — the committee packet, then on the next press the map popup (map-controls 1.0.3: one layer per
press) — then the open **drawer**, then the application's own steps (isolates, hidden layers, the
selection). The map popup stacks above the open drawer (popup 42 > drawer 40; cluster + grip 43) in the
library's themed card; the packet, a modal, sits at 100. The legacy `controls` flags are deprecated; `legend`,
`navigation`, `layerList` and `basemapSwitcher` are always on, and `scale` carries over as the opt-in
scale bar.

### 2.5 Connections — the wiring (floor is 3; this ships 17)

**Only triggers the source widget actually emits are wired.** Emitters verified against the registry:
`table` → `rowSelect` · `chart` / `carto` / `legend` → `categorySelect` · `filter` / `date-filter` →
`filterChange` · the map → `featureSelect` and `extentChange` · a widget that publishes records →
`recordsChange` · `data-actions` → zoom / flash / view-in-table / export / clear on the bus. The two new
widgets (§2.9) emit **only** shipped trigger types, which is what makes them drop-in.

| # | from | trigger | to | action | options | What the user sees |
|---|---|---|---|---|---|---|
| 1 | `score` | `recordsChange` | `map` | `filter` | `{"layerId":"candidates"}` | Move a weight and the map repaints its rank symbology in the same frame as the slate re-sorts. This is the signature loop's visible half. |
| 2 | `score` | `recordsChange` | `k-stability` | `showStatistics` | — | The stability gauge re-reads: how large an assumption move the whole order survives, not just the top pair. |
| 3 | `score` | `recordsChange` | — | `setUrlParam` | `{"param":"w"}` | The weight set enters the URL, so a generated packet is reproducible from its link. |
| 4 | `score` | `recordsChange` | — | `setUrlParam` | `{"param":"band"}` | The trade-area band travels with it — it is an assumption of equal power and must round-trip too. |
| 5 | `slate` | `rowSelect` | `map` | `zoomTo` | `{"layerId":"candidates"}` | Click a rank → the map flies to that candidate and opens its popup. Click the row again → **release**: highlight cleared, popup closed. |
| 6 | `slate` | `rowSelect` | `map` | `flash` | `{"layerId":"candidates"}` | The adopted candidate flashes on arrival, so one pin among competitors is findable. |
| 7 | `slate` | `rowSelect` | `evidence` | `viewInTable` | — | The evidence strip fills with that site's facts, each beside its source and vintage. |
| 8 | `slate` | `categorySelect` | `slatebars` | `filter` | — | Click a criterion segment inside a score bar → the decomposition chart isolates that criterion across every candidate. |
| 9 | `slate` | `categorySelect` | `map` | `filter` | `{"layerId":"tracts"}` | …and the map keeps only the tracts that produced that criterion, so *where did this number come from* is one click. |
| 10 | `map` | `featureSelect` | `slate` | `viewInTable` | — | Click a candidate on the map → its row scrolls into view and highlights. Master–detail is **bidirectional or not at all**. |
| 11 | `map` | `extentChange` | `k-comp` | `showStatistics` | — | Pan or zoom and the competitor count recomputes for what is on screen, with its denominator intact. |
| 12 | `catpick` | `filterChange` | `map` | `filter` | `{"layerId":"competitors"}` | Change the retail category and the competitive set on the map changes with it. |
| 13 | `catpick` | `filterChange` | `comptable` | `filter` | — | The dossier's competitor table narrows to the same category and keeps its `showing n of N`. |
| 14 | `catpick` | `filterChange` | — | `setUrlParam` | `{"param":"naics"}` | The category enters the URL beside the weights and the band. |
| 15 | `comptable` | `rowSelect` | `sitemap` | `zoomTo` | `{"layerId":"competitors"}` | Click a competitor row on the dossier → the dossier map flies to that store. |
| 16 | `comptable` | `rowSelect` | `sitemap` | `flash` | `{"layerId":"competitors"}` | …and flashes it, for the same reason as row 6. |
| 17 | `incomechart` | `categorySelect` | `sitemap` | `filter` | `{"layerId":"tracts"}` | Click an income band in the histogram → the dossier map keeps only the tracts in that band, inside the stated buffer. Both wires on this page target `sitemap`, because a connection that names a widget on another page fires into nothing. |

**Eight widgets link with no connection at all.** `k-lead`, `k-flip`, `k-hh`, `k-stability`, `slate`,
`slatebars`, `evidence` and `estatetable` all bind `dataSource.fromWidget: "score"`, so one score output
drives them and they move together on every weight change; `k-comp` and `comptable` bind
`dataSource.layerId: "competitors"`, so the category filter reaches them through the store for free.
**That is ten of the application's widgets alive without a wire.**

**Wiring deliberately NOT used, with the reason.**

- **`buttonClick → showHide` is not wired**, so the committee packet is **not** a `window` opened by a
  button. The `button` widget's `buttonClick` emitter is not shipped, and a connection that never fires is
  worse than none. The packet is reached through **`data-actions`**, which dispatches `export` on the bus
  today, and the header carries a labelled `placeholder` marking where the primary control will sit
  (§7 G1).
- **`legend.categorySelect → map.filter` is not wired.** The interactive legend already writes a real
  `definitionExpression` through the store; wiring it as well would write the same filter twice per click
  and which writer landed last would not be deterministic.
- **`sketchComplete → selectByGeometry` is not wired.** The emitter is pending, and a drawn footprint is a
  neighbouring product's device in any case (§2.12).
- **`timer → refresh` is not wired.** Nothing here ticks: a trade area's demography does not change while
  the reader looks at it, and a refresh timer would imply a freshness these sources do not have. The
  application prints each source's vintage instead.
- **`updateRecord` is not wired, anywhere.** This application is **analytics only** — see §2.11.

### 2.6 `ThemeSpec` — with the contrast measured, not eyeballed

**`mode: "dark"`, and the inversion is a finding rather than a preference.** The original specification called
for light, reasoning that the output is printed into a committee packet and read across a boardroom table.
On screen that reasoning turned out to be about the *artifact*, not the *tool*: the slate is a dense stack of
saturated criterion segments, and on paper-white the five segment colours fight the ground instead of
reading as one bar. **Dark won** — the segments become the only bright objects on screen and the
decomposition reads at a glance. **Light became the print and counter mode**, reached through
`theme-switch`, which is exactly where the original reasoning does apply. The `theme-switch` ships
`initial: "dark"` so the application and the switch agree at load, and the basemap follows the mode with no
extra wiring.

```jsonc
"theme": {
  "mode": "dark",
  "colors": {
    "primary":   "#0F766E",
    "secondary": "#6D28D9",
    "success":   "#136B34",
    "info":      "#0F5F6B",
    "warning":   "#8A5200",
    "danger":    "#B3261E",
    "light":     "#F4F7F6",
    "dark":      "#0E1513"
  },
  "fonts": { "scale": "default" },
  "variables": {
    "--strata-radius-md": "6px",
    "--strata-elevation-1": "0 1px 3px rgb(0 0 0 / .10)",
    "--strata-motion-base": "160ms"
  },
  "overrides": { "kpi": { "--strata-mono": "ui-monospace, 'SF Mono', monospace" } },
  "basemap": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" }
}
```

**Measured contrast (WCAG 2.1 relative luminance) — computed; the script and its literal output are §4 T26.**
Light: panel `#F4F7F6` on app background `#FFFFFF`. Dark: panel `#16211E` on `#0E1513`.

| Token | Light hex | vs bg | vs panel | Dark hex | vs bg | vs panel |
|---|---|---|---|---|---|---|
| `fg` | `#0E1513` | **18.50:1** | 17.16:1 | `#E6EDEA` | **15.56:1** | 13.91:1 |
| `secondary` / muted text | `#4A5560` | **7.61:1** | 7.06:1 | `#9AA7B4` | **7.54:1** | 6.74:1 |
| `primary` | `#0F766E` | **5.47:1** | 5.08:1 | `#5FD3C4` | **10.22:1** | 9.13:1 |
| `secondary` role (selected segment) | `#6D28D9` | **7.10:1** | 6.59:1 | `#C4A9FF` | **9.22:1** | 8.24:1 |
| `success` — **ROBUST** | `#136B34` | **6.60:1** | 6.13:1 | `#6FD394` | **10.06:1** | 8.99:1 |
| `warning` — **FRAGILE** | `#8A5200` | **6.39:1** | 5.93:1 | `#F2B457` | **10.08:1** | 9.01:1 |
| `danger` — gate failed / input missing | `#B3261E` | **6.54:1** | 6.06:1 | `#FF8A7A` | **8.08:1** | 7.22:1 |
| `info` | `#0F5F6B` | **7.32:1** | 6.79:1 | `#5FD0DE` | **10.19:1** | 9.10:1 |

**Every informational state clears 4.5:1 in both modes; the worst is 5.08:1.** `border` (`#D3DAD8` light,
`#2C3A36` dark) measures 1.42:1 / 1.56:1 and is **non-informational by construction** — no state in this
application is ever carried by a border alone.

**The five criterion colours are the same in both themes** (house rule — a reader comparing a screen against
a printed packet must see the same bar), and each is a **pair**: the segment fill, and a paired text token
that clears 4.5:1 on that mode's background. The set is colourblind-safe.

| Criterion | Segment fill | Light text | ratio | Dark text | ratio |
|---|---|---|---|---|---|
| **Household demand** | `#0072B2` | `#0060A0` | **6.60:1** | `#7FC4EE` | **9.72:1** |
| **Spending power** | `#009E73` | `#00755A` | **5.69:1** | `#5FD3AE` | **10.05:1** |
| **Traffic exposure** | `#E69F00` | `#8A5200` | **6.39:1** | `#F2B457` | **10.08:1** |
| **Competition** | `#D55E00` | `#A64200` | **6.18:1** | `#FFA06A` | **9.24:1** |
| **Transit access** | `#CC79A7` | `#8E4A72` | **6.23:1** | `#EBA8CB` | **9.69:1** |

**A flagged criterion is hatched, not merely grey**, and it is drawn at the *end* of the bar with a gap
before it. Grey inside a colour sequence reads as *the smallest contribution*; a hatch after a gap reads as
*not in the sum at all*, which is what a flagged input is. Polygon fills — the trade-area band, the tracts,
the transit areas — are **40/255 alpha (0.157)** so three of them stack readably over the basemap. Numerals
are tabular.

**Basemap gallery: the standard catalog, keyless.** **OSM Gray Dark** (`vt-gray-dark`, default, paired to
the dark mode) · **OSM Gray** (`vt-gray`, paired to the light print mode) — the faint-shading pair, chosen
because the 40/255 fills read on a quiet ground — with the rest of the catalog (Recommended: OpenStreetMap /
OpenStreetMap Dark first; *More basemaps*: OpenStreetMap, Esri, USGS and CARTO GL, each licence-tagged)
behind them. **OpenFreeMap is removed and the CARTO raster CDN is deny-listed** — §4 T24 shows the raster CDN
answering HTTP 200 with a watermarked placeholder; raw OpenStreetMap tiles are offered only as the
catalog's `osm` entry, which the library probes the way the app calls it. Ink-coloured map
layers are **re-painted on every light↔dark flip**, because MapLibre paint expressions cannot read CSS
custom properties.

**Visual character, in two sentences.** A dark instrument where the only bright objects on screen are the
five criterion segments and the two verdict colours, so the eye goes to the decomposition and then to the
chip that says whether it holds. The one loud thing on the page is the flip chip, because the flip margin is
the argument.

### 2.7 Capability sweep — every major capability, used or refused with its reason

| Capability | Where this design uses it — or why it is deliberately not used |
|---|---|
| **Layout: `splitter`** | **The spine of page 1.** Three panes — rail, slate, map — at 26/34/40 with per-pane minimums, dragged by divider and by arrow key. A splitter is right here precisely because all three *are* content of equal weight: the argument, the answer and the place. |
| **Layout: `panel`** | The assumption rail, `dock:"left"`, `width:320`, `minWidth:260`, `maxWidth:460`, collapsible. On a phone it becomes `dock:"bottom"` and closed. The authored width is where it opens, not where it stays. |
| **Layout: `views` + `mapState`** | The estate page's three verbs — open · expand · close — as tabs, each carrying its own `definitionExpression` so the map re-scopes with the tab. |
| **Layout: `section` `mode:"fixed"`** | The map's box on both map-bearing pages, so the map holds exactly its share of the width. |
| **Layout: `window`** | **Not used.** The committee packet would have been one, but its opener (`buttonClick`) is not a shipped emitter; the packet ships as an **export** through `data-actions` instead (§2.5). |
| **Layout: `accordion` / `grid` / `flow-row` / `card`** | **Not used.** One rail, one column, one map. An accordion would hide the flip chips, which must always be visible beside the pair they describe; there is no card gallery here and no chip row (a removable chip row is a neighbouring product's navigation — §2.12). |
| **Layout: `header` / `footer` / `splash`** | `header` carries the title, category picker, share, theme switch, page navigation and the **persistent notice**. `footer` carries the evidence strip. `splash` teaches the flip margin once, `once:true`. |
| **Multi-page** | Three pages (§2.3), navigated by `page-nav`. **Page 1 alone answers the purpose sentence** — the other two are the committee's follow-up questions. |
| **`map`** | Half the screen on every page, with the house chrome cluster. `cluster:true` for the competitive set, which can be thousands of points in a metro; the candidates layer is a handful of pins and is never clustered. |
| **`kpi` (`stat` + `dataSource`)** | Four: leading site, flip margin between #1 and #2 with the criterion that would close it as its `deltaLabel`, households in the band, competitors in category. All source-bound, so they recompute with no wire. |
| **`gauge`** | One: ranking stability, thresholds 25/60. A gauge is right here because there **is** a target — a stated fragility threshold — which is exactly the condition under which a dial is honest. |
| **`table`** | Three: the evidence strip, the dossier's competitive set (source-bound, virtualised, `oidField:"OBJECTID_1"`), and the estate table sorted ascending so closure candidates surface first. Plus the static provenance table. |
| **`chart`** | One: the nine-bucket income histogram on the dossier. Emits `categorySelect` for the tract cross-filter. |
| **`stacked-bar`** | The score decomposition — one series per criterion, horizontal. It is also the **day-1 fallback view** for `decision-slate` (§2.9). |
| **`legend`** | In the rail, `interactive:true`, **`props.layers` deliberately omitted** so it reads the store live and follows layer visibility in the same frame. |
| **`feature-info`** | The dossier's candidate card. Tracks the bound source's selection with **no connection needed**. |
| **`filter`** | The category picker in the header — the one place a `definitionExpression` is authored by the user. It does not collide with anything: the score writes no filter, it writes records. |
| **`near-me`** | The trade-area band control. Its `onSearch(center, km)` is a genuine radius control, which is what a straight-line buffer needs; the label states *straight-line buffer* and the classification standard's published range for the centre type sits beside it. |
| **`data-actions`** | Zoom / flash / view-in-table / **export** / clear on the current selection, and the shipped route to the committee packet until `buttonClick` lands. |
| **`share`** | Deep link and embed snippet, so a reading — weights, band, category — round-trips. |
| **`theme-switch`** | `initial:"dark"`, matched to `theme.mode`; the basemap follows the mode. |
| **`placeholder`** | One, in the header: the primary-sized committee-packet button the shipped emitter set cannot yet drive, labelled as a placeholder per the freestyle charter. |
| **`weighted-overlay`** | **The assumption rail itself.** This is the design's sharpest reuse: the shipped suitability-slider panel already renormalises a criterion set, so the rail is configuration, not a new widget. |
| **`analysis` (the Turf shell)** | Used at **build time** for the band, the apportionment and the point-in-band counts (§5). Not mounted at runtime — re-apportioning 9,129 tracts on every slider drag would make the signature loop slow enough to stop being a loop. |
| **`query`** | **Not used.** The category picker is a `filter`; a second where-builder writing to the same layer would collide with it. |
| **`date-filter`** | **Not used.** Nothing here is time-aware. Each source has one vintage, stated; a date control would imply a series that does not exist. |
| **`carto`** | **Not used.** A brushable cross-filter rail with a removable chip row is a neighbouring landlord product's navigation, and it is barred here (§2.12). |
| **`swipe`** | **Not used.** A draggable divider between two surfaces of the same parcels is the assessment sibling's signature device (§2.12). This application compares candidates against each other, not two surfaces against each other. |
| **`draw` / `measure`** | **Not used.** A drawn site footprint is the land-screening sibling's device (§2.12), and this application's unit is deliberately **a point with a labelled band**. A measure tool would invite a hand-drawn distance to sit beside a scored one. |
| **`add-data`** | **Not used.** A runtime layer-add drawer inside an operator's perimeter is a data-governance decision, not a design one; a customer's own criterion layer is added at build time and enters the score as an ordinary continuous input. |
| **`elevation` / `bookmarks` / `status-bar` / `controller`** | **Not used.** No terrain question; the three pages are the only viewpoints worth saving; the map's `scale` control covers what a status bar would say, and **no caveat may ever live in a transient readout**; one rail is not a tool dock. |
| **`button` / `menu` / `list` / `gallery` / `image` / `video` / `embed`** | **Not used as endpoints.** `buttonClick` is not a shipped emitter, so a button wired to nothing is worse than no button; there is no media here. |
| **`sparkline`** | **Not used.** A sparkline implies a time series. Every number here is a single reading under one set of assumptions. |
| **`divider`** | **Not used** — the splitter and panel edges already carry the structure. |
| **Connections / the WIF** | 17 live connections (§2.5) plus ten widgets linked by `dataSource` with none. All three loops work end-to-end and the master–detail loop is bidirectional. |
| **DataSource linking (`layerId` / `sourceId` / `fromWidget`)** | **The architecture, not a garnish.** One `score` output feeds eight widgets by `fromWidget`; `layerId` binding links the category filter to the competitor table and indicator for free. |
| **`FileDataSource`** | **Load-bearing in a way it is not in any sibling** — the candidate slate and the existing estate are *both* user CSV uploads, so the application's subject arrives through it. Without it there is no slate. |
| **`RestDataSource`** | The baked demand table, served as a local GeoJSON/JSON resource inside the perimeter (§2.1a). |
| **`StreamDataSource`** | **Not used.** Nothing here is real-time. |
| **`@strata/processing`** | Build time: `buffer` (the band), `overlay` + `aggregate` (**areal apportionment** — the load-bearing operation), `pointsWithin` (competitors and stations in band), `weighted-overlay` (the score). **No `hexbin` or `hotspot`** — clustering 82,905 register points reproduces the population map and answers nothing about a candidate. |
| **`@strata/arcade`** | Rank-band symbology on the candidates layer; competitor classing on the `naics_code` prefix; a *"count year unknown"* label expression where the truck-sibling join fails. **Not** used for the AADT cast — that is baked as a numeric column at build time, because a value a committee asks about must be a column a reviewer can read, not an expression. |
| **`@strata/export` (PDF / report / CSV / atlas)** | The **committee packet** (the ranked table, each pair's flip margin, the fragility rule in words, the selected site's evidence with source and vintage per number, the map, and the scope disclaimer), a **batch atlas** of one page per candidate, an image export and a CSV of the scored slate. Every export repeats the persistent notice verbatim. |
| **`@strata/plugin-search`** | Used — address → a candidate site, so a shortlist can be typed rather than uploaded. Note the boundary: search **adds a candidate to the slate**; it never resolves one address to a printed verdict, which is a neighbouring product's shape (§2.12). |
| **`@strata/plugin-routing`** | **Available and not a default.** A drive-time band is offered only where the deployment **names a self-hosted OSRM or Valhalla and where it runs**; the community endpoints are demo-only and one of them was down on six consecutive attempts (§4 T25). Every travel figure carries *"car assumed"*. |
| **`@strata/plugin-timeslider`** | **Not used.** Each layer carries one vintage; a slider would animate nothing real. |
| **`@strata/plugin-statusbar`** | **Not used** — see `status-bar` above. |
| **Structured theme (roles / type scale / motion / states)** | Full `ThemeSpec`: eight semantic roles, measured contrast in both modes (§2.6), the theme stylesheet's hover/focus/active states, and a `kpi` `overrides` block for tabular numerals. |
| **Basemap follows the theme** | Default behaviour, no wiring; `theme.basemap` / `mapControls.basemap.theme` pin the faint-shading pair `vt-gray` / `vt-gray-dark`, both keyless, commercial-ok and OpenStreetMap-derived (§4 T24). |
| **Animation (`animate` / `animateOptions` / `autoPlay`)** | `fly` + `stagger` on the slate rows, so a re-rank **reads as a re-order rather than a repaint** — the one place motion carries meaning here. `fade` on the flip chips. **Nothing on the map container**, and **`autoPlay` is specifically refused**: a slate that re-ranked itself would look like a recommendation arriving on its own. |
| **Editing / `applyEdits` / `updateRecord`** | **Not used, and structurally barred.** This application is analytics only: no per-feature write path anywhere, so it runs identically on a read-only server and on a writable one because it never writes to either. The committee's decision is recorded outside it. |
| **Row-level entitlements** | **Not used.** Perimeter access is team-level today, and the application says so. |
| **`i18n` / bilingual** | **Deliberately not used — English-only product decision.** The application ships one language: no `lang-switch` widget, no `I18nProvider` Arabic locale, no RTL mirroring, no bilingual field aliases, and no bilingual popup, legend or indicator labels. Text direction is **LTR throughout**, and every label, alias, caption, chip, export header and PDF string is English. |
| **`pmtiles` / `vector-tile` / `cog` / `imageserver`** | **`vector-tile`** for the basemap styles only. No raster analysis surface is read here, so no image service and no cloud-optimised raster. The layer volumes page comfortably. |
| **`@strata/studio`** | Not part of the shipped application; available to the builder for visual adjustment of the `AppLayout` after the first render. |

### 2.8 Data bindings — widget → layer → field(s) → where verified

| Widget | Layer | Field(s) | Verified in |
|---|---|---|---|
| `score` (the scoring output) | `candidates` | `site_id`, `name`, `lon`, `lat` + the five baked normalised inputs `n_demand` `n_spend` `n_exposure` `n_compete` `n_access` and their raw pairs | §5 step D (baked); inputs §4 T3–T7, T16–T18 |
| `slate` · `slatebars` · `evidence` · `estatetable` · `k-lead` · `k-flip` · `k-hh` · `k-stability` | *(output of `score`)* | `rank`, `total`, `parts[]`, `flip_delta`, `flip_criterion`, `verdict`, `hh_total`, `stability`, `flagged[]` | derived — every input traced above |
| `k-comp` · `comptable` | `competitors` | `OBJECTID_1`, `location_name`, `brands`, `top_category`, `sub_category`, `naics_code`, `street_address`, `city`, `data_version` | §4 T8 · T9 · T10 |
| `catpick` | `competitors` | `top_category`, `naics_code` | §4 T8 |
| `incomechart` | `tracts` (baked) | `b19001_e002` … `b19001_e017` folded to the nine buckets, `hh_total`, `moe_*` | §4 T16 · T17 |
| map layer `tracts` | `tracts` (baked) | `GEOID`, `hh_total`, `share_100k`, `area_m2`, `frame` | §4 T16 · T18 · T20 |
| map layer `aadt` | `aadt` (baked) | `RTE`, `PM`, `aadt_max_int`, `count_year`, `dup_key` | §4 T1–T7 |
| map layer `hqta` | `hqta-areas` | `hqta_type`, `hqta_details` | §4 T14 |
| map layer `hqta-stops` | `hqta-stops` | `stop_id`, `agency_primary`, `avg_trips_per_peak_hr`, `hqta_type` | §4 T14 |
| map layer `cities` | `cities` | `CITY`, `COUNTY` | §4 T13 |
| overlay `tracts-modelled` (badged) | Esri-enriched tracts | `TOTHH_CY`, `MEDHINC_CY`, `MEDDI_CY` — **display only, may not source an exported figure** | §4 T21 |
| `fi-site` | `candidates` | all baked score fields + `jurisdiction`, `hqta_state`, `register_vintage` | §5 step D |
| `band` | *(control, no binding)* | — | — |

### 2.9 New-widget blocks (freestyle charter §10.3)

Deliberately only two. **The assumption rail is the shipped `weighted-overlay` widget**, not a new one —
most "missing" widgets are an existing widget wired differently, and this design exhausted §3 before
reaching for the escape hatch.

**Registry key: `decision-slate`.**
**Purpose:** a ranked column of candidates where each row's score bar is decomposed into its weighted
criterion contributions, carrying between adjacent ranks the flip margin and its two-state verdict.
**Props:** `title?`, `showFlipChips?` (default `true`), `fragileBelow?` (points), `maxRows?`.
**Emits:** `rowSelect` (`{oids, zoom, popup}` — an empty `oids` is the release) · `categorySelect`
(`{layerId, field, value}` where the value is the criterion clicked inside a bar) · `recordsChange`.
**Honors:** `filter`, `viewInTable`, `showHide`.
**`dataSource`:** `{ fromWidget: "score" }`.
**Visual contract:** `--strata-*` tokens only; a flagged criterion is hatched after a gap, never a grey
segment inside the sequence.
**Day-1 fallback — and the path this recipe actually builds if the widget is not promoted:** a
**`stacked-bar`** (`horizontal:true`, one series per criterion) inside a **`list`** ordered by score,
**plus** a **`table`** on the same source sorted by `total` with row → `zoomTo` + `flash`, **plus** a
**`kpi`** whose `deltaLabel` carries the #1↔#2 margin and the criterion that would close it. It loses the
inline chips and click-a-segment; **it keeps the ranking, the decomposition and the margin**, which is the
product.

**Registry key: `flip-meter`.**
**Purpose:** owns scoring **and sensitivity** — normalise, weight, and solve for the smallest single-weight
change that reverses each adjacent pair — and publishes the slate as an output others consume.
**Props:** `normalize` (`"minmax" | "zscore"`, default `minmax`) · **`missingPolicy`** (`"flag" | "zero"`,
**default `flag`**) · `fragileBelow` (points, default 8) · `criteriaFrom` (the weight widget's id) ·
`bandFrom` (the band control's id).
**Emits:** `recordsChange` · `countChange`.
**Honors:** `filter`, `refresh`.
**`dataSource`:** `{ layerId: "candidates" }`.
**Visual contract:** it renders as a compact status line, not a chart; tokens only.
**Day-1 fallback:** the shipped **`weighted-overlay`** computes the score through `onApply` and **`analysis`**
publishes the per-site values as an output, which is a genuine `recordsChange` — so every `fromWidget`
binding in §2.4 keeps working. Sensitivity degrades to a **preset sweep**: three named weightings
(*Convenience* / *Destination* / *Value*) rendered as three columns of the same table, so the committee
still sees *"site B wins under the Destination weighting."* **It loses the continuous solve, not the
insight.**

**`missingPolicy` is the prop worth fixing now, and there is a measured reason.** A site with no traffic
count station in range must be **flagged**, never silently scored zero. §4 **T6** measures the exposure:
**30 rows carry a blank `AHEAD_AADT` and 49 a blank `BACK_AADT`**, and a coercion that turns a blank string
into `0` scores those sites at *the worst possible exposure* instead of *no reading*. That is how a
screening tool quietly kills a good site.

Both widgets obey the §10.2 contract: app-local `registry` override via `<StrataApp registry={{…}}>`,
`--strata-*` tokens only, the map driven **through the store**, data via `dataSource`, and every
cross-widget behaviour declared in `connections` rather than hard-wired to a sibling.

### 2.10 The number that is new

> **"Site 1 leads by 21.0 points and the pair is ROBUST — no single weight change reverses it. Site 2 leads
> site 3 by 7.9 points and the pair is FRAGILE: raising traffic exposure by 8.0 points of weight, and
> renormalising the rest, reverses it. And the trade-area band would have to move from 3.0 to 4.6 miles to
> reverse the same pair — a move that stays inside the 3-to-6-mile range the classification standard
> publishes for this centre type, which means that pair was never decided by the data."**

Three things in that sentence are not published by any benchmark read in §1.

1. **The flip margin itself.** Every incumbent ships a score; the sensitivity of a weighted sum model to a
   single weight is a published decision-science method thirty years old, and no vendor page or comparison
   page read in this study reports it. There is a structural reason and it is the best argument in the
   recipe: **a vendor whose asset is a closed model cannot publish how unstable its own answer is.** This
   application can, because it sells nothing inside the model.
2. **The band's own flip margin, read against a published range.** The band has the same power over the
   answer as any weight — the delineation literature measures a 2.6-to-1 population gap on one California
   address from method choice alone — and the classification standard publishes a defensible range per
   centre type. So the application can say **how far the stated band would have to move to reverse a pair,
   and whether that move stays inside the standard's own range.** A flip that requires leaving the range is
   a strong result; a flip inside it means the slate was never decided by the data. This is a sensitivity
   reading of **one** stated definition, never a bench of rival definitions (§2.12).
3. **What the decomposition costs.** Because every score is broken into weighted contributions and every
   contribution names its source and vintage, the packet can state *which input is carrying the win* — and,
   where that input is flagged, say so on the same line rather than in a footnote.

### 2.11 The boundaries, restated as rules this design obeys

These are conditions on the build, not aspirations. Each one is checked in §6.

- **We assemble the evidence; the valuer signs it.** No opinion of value on any individual property, no
  automated valuation model presented as a value, no *"estimated market value"* field a reader could quote.
  Said on screen and repeated in every export. Conformance to the valuation standards is the valuer's, not
  the software's.
- **Never owner identity.** No owner name and no natural person's address in any layer, popup, table or
  export. Bound fields pass an **explicit allow-list**. **The field this design drops by name:** nothing in
  the six bound layers carries an owner identity — the competitive register's `location_name` and
  `street_address` are **business** premises, the tract and city layers carry no person, and the traffic and
  transit layers carry no name at all. **Where a customer supplies a parcel frame, the allow-list drops
  `OWNER`, `NAME`, `CARE_OF_NAME`, `OWNER_STATUS`, `MAIL1`, `MAIL2`, `MAIL_CITY`, `MAIL_STATE`,
  `MAILING_ZIP` and `FOREIGN_ADDR_1`–`_3`** — the twelve identity fields a California county roll is known
  to publish — and the recipe names them here so the exclusion is auditable rather than implicit.
- **Licensed data is named and excluded, never redistributed.** CoStar, LightBox, Regrid, ATTOM, Reonomy,
  Placer.ai, SafeGraph/Advan and Foursquare may be named as the incumbent source and accepted as an
  **optional customer-supplied input**. None is shipped, mirrored, or used to derive a shipped figure.
  **Answering an anonymous HTTP request is not a licence.**
- **Never observe foot traffic.** The only open California visit data is the **19 April – 9 May 2020**
  lockdown window. It is quarantined behind an explicit badge, bound by no widget, and used for nothing.
- **No leakage or surplus, and no sales forecast.** The supply side needs retail receipts by store location;
  California's only public source reports by **permit holder's city, not store location**, and its portal
  answered HTTP 403 to a server-side fetch on four separate dates. Modelling it would fabricate the one
  number that moves capital.
- **A screen, never a determination.** Not a title search, not an entitlement or zoning determination, not a
  tax assessment of record, not legal advice, not a substitute for a site visit. The parking chip reads
  *"relief likely — confirm with the jurisdiction"* and **never a green tick**, because the half-mile test
  is necessary and not sufficient and the finding belongs to the agency.
- **The parcel frame is named, not assumed.** This application **binds no parcel frame** — its geometry is
  tracts, register points, count stations, transit polygons and city boundaries, all published statewide, so
  the coverage statement is **per layer and printed beside the map** (9,129 tracts · 82,905 register points
  of one 2020-05-06 vintage · 13,919 AADT rows for roughly 6,960 stations · transit areas re-counted at
  build · 483 incorporated cities). **There is no queryable statewide California parcel service** (§4 T12).
  Where a customer needs a measured footprint or a site acreage, the honest answer is **four counties, not
  fifty-eight** — Los Angeles, San Diego, Sacramento and Santa Clara are bindable, Orange County publishes
  polygons with no attributes at all, and **everything else renders NOT COVERED, never empty ground**. The
  cost of substituting a tract read for a parcel read is stated where it is made: a tract is a
  neighbourhood, not a site, so it supports *how many households are near this pad* and never *how big this
  pad is*.
- **A ring is a labelled straight-line buffer**, on screen and in every export. **A drive-time claim names
  its engine and where it runs** — inside a customer perimeter that means a self-hosted OSRM or Valhalla
  named in this recipe — and **every travel number carries "car assumed."**
- **Catchment figures are areally apportioned.** A tract that straddles the band contributes the fraction of
  its households that its area fraction implies. Counting straddling tracts whole overstated demand by
  **+35.1 %** in the one case measured here (42,689 → 57,661 households at one candidate, 17 of 34 tracts
  partial). The packet prints *"apportioned"* beside the number.
- **Never truncate silently.** Every list states *showing n of N*, every capped read says *capped, not
  complete*, and every coverage statement names its denominator.
- **Never assume the object-id field, and never assume a number is numeric.** The register's OID is
  `OBJECTID_1` and the column named `OBJECTID` is a decoy (§4 T8); every traffic count is a String (§4 T1).
- **Analytics only — no write path.** No per-feature write, anywhere. The application therefore runs
  identically on a read-only server and on a writable one, because it never writes to either.
- **On-premises behind the perimeter.** No keyed provider and no external call the application cannot make
  from inside an owner's or operator's network. The demand spine is a bulk download deployed inside it
  (§2.1a); the basemap is keyless (§4 T24); the routing engines are self-hosted or absent.
- **English only.** One language, LTR throughout. No language switcher, no Arabic locale, no RTL mirroring,
  no bilingual aliases or labels anywhere.

### 2.12 The sibling devices this design must avoid

§1.1 states these in full, with the reasoning. Restated here as build rules, because §2 is where they are
broken:

**Do not build, and do not re-skin:** a per-constraint clearability ledger with a fourth *unknowable*
verdict state · an accumulating findings tray or a drawn site footprint · an unordered screening memo with a
coverage statement · an assessed-value-against-base-year swipe and its divergence readout · a parcel opened
against its comparables · a horizon bar or a tenure event clock · a missing-tenant category and its
peer-presence band · a per-jurisdiction stage conversion rate and lag · a per-address peril sheet or its
distance-to-the-nearest-differing-boundary line · a per-asset exposure score with a return-period stepper ·
a two-pane scenario-pathway comparison · a limit ledger ranked by utilisation · a tray of claims · a
one-address verdict · **a denominator bench with selectable catchment definitions** · a from-class ×
to-class land-use transition matrix at any grain or under any label · a recourse ladder with a per-rung
clock and a statute beside the item · a land-use classification atlas.

**The three that this specific design could drift into, and the tripwire for each.**

1. **The band's flip test must never become a definition bench.** Reporting how far *one* stated band would
   have to move to reverse a pair is a sensitivity reading. Rendering ring, drive-time, gravity and Voronoi
   side by side, or letting a click make the application adopt a different definition, is the brand
   family's product. **Tripwire: if two delineations are ever drawn at once, stop.**
2. **The per-criterion decomposition must never look like a per-peril decomposition.** The lender family
   owns a card that says which peril, which layer and which vintage produced a band. This card says which
   **criterion**, at what **weight**, produced how many points of a **suitability score**. Same word,
   different object. **Tripwire: if a criterion ever acquires published severity rungs, stop.**
3. **The dossier must never be reachable as a standalone address lookup.** The one-address verdict ships
   elsewhere in this library. This application's unit is a **slate compared against itself**; the dossier is
   a per-candidate page reached from inside that slate. Address search **adds a candidate**; it never prints
   a verdict on one site. **Tripwire: if the dossier can be deep-linked without a slate behind it, stop.**

## 3. Data sources

**Everything is EPSG:4326 — reproject on ingest. Never assume the object-id field, and never assume a
number is numeric.** Both rules are broken here, and by the two busiest layers: **four of the bound layers
declare no usable object-id name** — the demand geometry and the traffic layer report `null`, the badged
overlay reports `null`, and the competitive register reports **`OBJECTID_1` while carrying a decoy column
literally named `OBJECTID`** — and **every traffic count is a String**. The verified market is
**California**, because that is where the property evidence is verifiable; a **Maryland** column is carried
where a genuinely verified equivalent exists and is left thin where one does not, which is the honest record
rather than a filled one.

### 3.1 The bound layers

| # | Role | Authority · URL | Fields used | Vintage | Licence | The trap |
|---|---|---|---|---|---|---|
| 1 | **Household demand + spending power** *(the scoring spine)* | US Census Bureau — **ACS 5-year summary file, bulk** `https://www2.census.gov/programs-surveys/acs/summary_file/2023/table-based-SF/data/5YRData/acsdt5y2023-b19001.dat` | `GEO_ID`; `B19001_E001` (households) and `B19001_E002`…`E017` (16 income brackets) with the matching `_M###` margins | **2019–2023 ACS 5-year**, 9,129 California tracts | **US Government work — public domain** | **The host sends no CORS header at all (T19), so this is a build-time bake, not a browser fetch.** The API for the same data is **key-gated** (T15). Fold the 16 brackets onto the nine published buckets — the fold is exact (T16). No sentinels in California in this table (T17), but **83 tracts report zero households** and a share over them is undefined (T18) |
| 2 | **Demand geometry** | US Census Bureau — **TIGERweb** `https://tigerweb.geo.census.gov/arcgis/rest/services/TIGERweb/Tracts_Blocks/MapServer/0` | `GEOID`, `STATE`, `COUNTY`, `TRACT`, `AREALAND`, geometry | *Census Tracts*, current vintage; **9,129 California tracts** | Public domain | **`objectIdField` is `null`** — there is no declared OID; bind read-only and key on `GEOID`. **The layer name repeats across vintages inside the same service**, so bind by **layer id with the vintage stated**, never by name. `AREALAND` / `AREAWATER` are **Strings**. `maxRecordCount` 100,000, so California pulls in one request (T20) |
| 3 | **Population denominator** *(for any published share)* | FEMA National Risk Index census tracts (ArcGIS Online republish) `https://services.arcgis.com/XG15cJAlne2vxtgt/arcgis/rest/services/National_Risk_Index_Census_Tracts/FeatureServer/0` | `TRACTFIPS`, `STATEABBRV`, `POPULATION` | 2020 Census population on the NRI row; **9,106 California tracts, 39,501,350 people** | Public domain | It is a **third tract frame** and it does not equal the other two (**9,129 / 9,107 / 9,106**) — **state the frame beside any tract figure** (T22). The FEMA host itself is blocked network-wide; the ArcGIS Online republish is the reachable path |
| 4 | **Traffic exposure** | Caltrans `https://caltrans-gis.dot.ca.gov/arcgis/rest/services/CHhighway/Traffic_AADT/FeatureServer/0` | `RTE`, `PM`, `CNTY`, `DESCRIPTION`, `BACK_AADT`, `AHEAD_AADT` | **no vintage field at all** — the count year is taken from layer 5 below | California state agency, open; no terms asserted | **Four traps, all reproduced.** Every count is a **String**, so `orderBy … DESC` reports **99,000** as the statewide maximum (T1); a numeric `WHERE` **errors 400**, `CAST(… AS INTEGER)` is mandatory on both sides (T2); the **true maximum is 386,600, not the 335,000 in the earlier record** (T3); **every station is duplicated exactly 2× at the same `RTE`+`PM`**, and `DESCRIPTION` is not a de-duplication key either (T4). Geometry is **wkid 2875, in feet** — always request `outSR=4326` (T5). **30 rows carry a blank `AHEAD_AADT`, 49 a blank `BACK_AADT`** — flag, never zero (T6) |
| 5 | **Traffic vintage + the numeric cross-check** | Caltrans `https://caltrans-gis.dot.ca.gov/arcgis/rest/services/CHhighway/Truck_Volumes_AADT/FeatureServer/0` | `RTE`, `POSTMILE`, `VEHICLE_AADT_TOTAL`, `TOT_TRK_AADT`, `TRK_PERCENT_TOT`, **`EST_YEAR`** | `EST_YEAR` is the count year; **6,865 stations** | as above | **This is the workaround.** Same server, proper **Integer** types, a numeric `WHERE` works normally — **and it carries the count year the main layer omits entirely**. Join on `RTE`+`POSTMILE`; where the join fails the exposure figure renders *"count year unknown"*, never a guess. `TRK_PERCENT_TOT` doubles as corridor character: a 25 % truck share says logistics corridor, not convenience retail (T7) |
| 6 | **The competitive set** | California points-of-interest register `https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/Retail/FeatureServer/0` | **`OBJECTID_1`**, `location_name`, `brands`, `top_category`, `sub_category`, `naics_code`, `street_address`, `city`, `data_version` | **`data_version` = `20200506` across all 82,905 rows** — the geometry, brands, codes and addresses too | **`copyrightText` is an empty string and no terms are published.** A vendor derivative republished by an agency with no attribution is **licensed-until-its-terms-are-read**, not open — bind for screening, name it, never redistribute | **The OID is `OBJECTID_1`; the column literally named `OBJECTID` is a decoy holding unrelated values, and `objectIdFieldName` is null** (T8). The layer is really one extract named `CA_051220_WeeklyPatterns` (T9). **21 visit columns run `Visits04_19_2020`…`Visits5_9_2020` — the lockdown window — and are quarantined by an explicit allow-list** (T10). Grocery (`naics_code LIKE '4451%'`) = **13,363** |
| 7 | **Anchor cross-check** | `https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/Big_Box_Grocery_Stores/FeatureServer/0` | `Name`, `Address`, **`City_1`**, `Zip` | 1,014 rows | agency public service, no terms asserted | Four attributes only — **no industry code, no floor area, no banner, no open date**, so it cross-checks presence and nothing else. **The city column is `City_1`**, and **`maxRecordCount` is 1000, not 2000** — page it or lose 14 rows (T11) |
| 8 | **Transit access + the parking gate** | Caltrans `.../CHrailroad/CA_HQ_Transit_Areas/FeatureServer/0` and `.../CA_HQ_Transit_Stops/FeatureServer/0` | `hqta_type`, `hqta_details`; `stop_id`, `agency_primary`, `avg_trips_per_peak_hr` | **no vintage field**; counts **21,039 areas / 48,112 stops** at probe, having moved **+481 / −550** in five weeks | as above | **Legally load-bearing and legally insufficient.** A modelled planning product on a transit-feed vintage; the statute's own definition governs and the half-mile is measured by the agency, so the chip reads *"relief likely — confirm"* and **never a green tick**. **Re-count at build time and print the count beside the map — never hard-code it** (T14). `stop_id` is unique only within `agency_primary` |
| 9 | **Jurisdiction frame** | CAL FIRE `https://services1.arcgis.com/jUJYIo9tSA7EHvfZ/arcgis/rest/services/California_Incorporated_City_Boundaries/FeatureServer/0` | `CITY`, `COUNTY` | **483 incorporated cities** | state agency, open | **Unincorporated county territory is in no city layer.** A candidate that matches nothing must render **"unincorporated — county jurisdiction"**, never a blank and never a gap (T13) |
| 10 | **Demand overlay — badged, display only** | Esri-enriched California tracts `https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services/CA_CensusTracts_2023/FeatureServer/0` | `TOTHH_CY`, `MEDHINC_CY`, `MEDDI_CY` — **display only** | 2023 estimates / 2028 projections, **modelled** | **`copyrightText` empty, every field alias ends in `(Esri)` — a vendor model output with an unread licence.** `verified-live-licence-risk` | **May be shown, labelled *modelled*; may NOT source any figure that leaves the application** — not an export, not the committee packet, not a quotable indicator. `objectIdFieldName` is null. It is a **9,107**-tract frame, a third count again (T21) |
| 11 | **The basemap** | VersaTiles (the standard catalog's `vt-gray-dark` / `vt-gray`) `https://tiles.versatiles.org/assets/styles/gray-dark/style.json` and `/gray/style.json` *(originally OpenFreeMap, now removed and deny-listed)* | GL style JSON | style version 8; OpenStreetMap data | OpenStreetMap under ODbL; style openly licensed | **"Keyless" is a behaviour, not a URL.** The raster hosts the earlier design used answer HTTP 200 with a placeholder — one returns two different tiles as a byte-identical *"Access blocked"* card, the other watermarks *"API KEY REQUIRED"* over the real map and **passes every automated check** (T24). Probe **two different tiles and require them to differ**, probe a style **as a style**, and **look at one tile before shipping** |

### 3.2 Sources considered and rejected — the finding is part of the product

| Source | Why it is not bound |
|---|---|
| **Statewide California parcels** (`Boundaries/UCD_Parcels/MapServer/0`) | `query` is **not supported** — *"The requested capability is not supported"* — `PARNO` is the only real attribute and `maxRecordCount` is 100. **Draw-only.** There is no queryable statewide parcel service in California, so this application binds no parcel frame and says so (T12) |
| **A licensed statewide parcel layer** | `copyrightText` names a commercial originator and states no redistribution right. **Licensed and excluded.** Named as the incumbent; never bound |
| **Retail receipts by store location** (state taxable sales) | Reported by **permit holder's registered address, not store location**, consolidating multi-site and online sellers onto one permit; small cities suppressed; its business types are not industry codes; and its data portal answered **HTTP 403 to a server-side fetch on four separate dates**. **This is why no leakage, surplus or retail-gap figure exists anywhere in this application** |
| **Foot traffic / observed visits** | Licensed in every commercial form. The only open California visit data is the **19 April – 9 May 2020** window, quarantined (T10). **No cannibalisation study either** — that needs observed patronage |
| **"Major Traffic Generators"** (Caltrans) | A **name trap that will waste a day**: it lives in the railroad folder and its **69 rows are freight rail and port intermodal facilities** — Pacific Harbor Line, Union Pacific Oakland, CSX Long Beach — not retail generators (T23) |
| **The ACS 5-year API** | **Key-gated**: a bare tract call returns **HTTP 302 to a missing-key page with `Content-Length: 0`** (T15). Disqualified twice over for this category — it needs a key *and* it is a live external call from inside a customer perimeter. The **bulk file is the substitute and it is the default** |
| **Community routing endpoints** | **Demo only.** One was down on six consecutive attempts including the isochrone call a build would make; the other publishes no data vintage. A drive-time band in a deployment names a **self-hosted** engine (T25) |
| **Maryland site-selection layers** | Thin, and recorded as thin. The one verified equivalent is the state ACS tract layer (1,394 tracts, carrying coefficient-of-variation columns — an honesty feature worth copying). The incentive-zone service's **layer ids start at 1**; `/0` returns *"Invalid Layer or Table ID: 0"*. The "local businesses" service is **Wineries / Distilleries / Breweries / Farmers Markets**, not a business inventory (T27). One candidate retail layer was **unreachable, HTTP 000** |

### 3.3 The synthetic lane — and why this application has almost none

The proprietary lane in this category is the customer's own: the candidate shortlist and the existing
estate. **Both arrive by upload, and neither is generated** — they are the application's subject, and the
subject is the customer's to supply (wizard question 2). The demonstration slate that ships with the recipe
is **five clearly-labelled demo sites**, seeded and placed inside the named counties, filtered so no demo
site attaches to a real parcel or address record, and **labelled generated on screen and in every export**.
Nothing generated is ever mixed into a measured figure.

**Every other lane is measured or empty.** There is no generated demand, no generated income, no generated
traffic count, no generated competitor and no generated transit reading anywhere in this application. Where
a lane has no source it renders **empty with its citation**, and the cap says so on screen: no rent, no
lease comparable, no floor area, no tenant roster, no occupancy, no footfall, no sales, no leakage or
surplus, and no site acreage outside the four bindable counties.

**Attribution, carried in the footer and in every export:** California Governor's Office of Emergency
Services · CAL FIRE · California Department of Transportation · US Census Bureau · FEMA · OpenStreetMap
contributors and VersaTiles — each with *"no warranty; screening use only."*

## 4. Verify

**Every command below was run on 2026-09-02 and its output is quoted literally.** Traps are numbered
**T1 … T27** and are cited by number from §2, §3, §5 and §6. This section is complete in this file: nothing
here refers the reader to another document.

```bash
OES=https://services.arcgis.com/BLN4oKB0N1YSgvY8/arcgis/rest/services
CT=https://caltrans-gis.dot.ca.gov/arcgis/rest/services
CF=https://services1.arcgis.com/jUJYIo9tSA7EHvfZ/arcgis/rest/services
TW=https://tigerweb.geo.census.gov/arcgis/rest/services/TIGERweb
NRI=https://services.arcgis.com/XG15cJAlne2vxtgt/arcgis/rest/services/National_Risk_Index_Census_Tracts/FeatureServer/0
ACS=https://www2.census.gov/programs-surveys/acs/summary_file/2023/table-based-SF/data/5YRData
MD=https://mdgeodata.md.gov/imap/rest/services
```

### T1 · Every traffic count is a String, and the layer declares no object-id name

```bash
curl -s "$CT/CHhighway/Traffic_AADT/FeatureServer/0?f=json" | python -c "
import json,sys; d=json.load(sys.stdin)
print('objectIdField=',d.get('objectIdField'),'| objectIdFieldName=',d.get('objectIdFieldName'),'| maxRecordCount=',d.get('maxRecordCount'))
print([(f['name'],f['type']) for f in d['fields'] if 'AADT' in f['name']])
print('extent sr=',(d.get('extent') or {}).get('spatialReference'))"
```

```
objectIdField= OBJECTID | objectIdFieldName= None | maxRecordCount= 2000
[('BACK_AADT', 'esriFieldTypeString'), ('AHEAD_AADT', 'esriFieldTypeString')]
extent sr= {'wkid': 2875, 'latestWkid': 2875, 'xyTolerance': 0.003280833333333333, ... 'xyUnits': 3048.0060960121928, ...}
```

**T1 — both count fields are `esriFieldTypeString`.** **T5 — the geometry is `wkid 2875`** (NAD83 California
State Plane Zone V, **feet**): always request `outSR=4326`, and never measure a length on this layer's own
geometry.

### T2 · A numeric predicate does not merely mis-sort — it errors

```bash
curl -s "$CT/CHhighway/Traffic_AADT/FeatureServer/0/query?where=AHEAD_AADT+%3E+100000&returnCountOnly=true&f=json"
curl -s "$CT/CHhighway/Traffic_AADT/FeatureServer/0/query?where=CAST%28AHEAD_AADT+AS+INTEGER%29+%3E+100000&returnCountOnly=true&f=json"
```

```
{"error":{"code":400,"message":"Unable to complete operation.","details":["Query with count request failed."]}}
{"count":3342}
```

**T2 — `CAST(… AS INTEGER)` is mandatory, server-side and client-side.**

### T3 · The lexicographic maximum is wrong — and so was the "true" maximum on record

```bash
# naive, lexicographic
curl -s "$CT/CHhighway/Traffic_AADT/FeatureServer/0/query?where=AHEAD_AADT+IS+NOT+NULL&outFields=CNTY,RTE,DESCRIPTION,AHEAD_AADT&orderByFields=AHEAD_AADT+DESC&resultRecordCount=3&returnGeometry=false&f=json"
# correct, server-side CAST
curl -s "$CT/CHhighway/Traffic_AADT/FeatureServer/0/query?where=AHEAD_AADT+IS+NOT+NULL&outFields=CNTY,RTE,DESCRIPTION,AHEAD_AADT&orderByFields=CAST%28AHEAD_AADT+AS+INTEGER%29+DESC&resultRecordCount=3&returnGeometry=false&f=json"
curl -s "$CT/CHhighway/Traffic_AADT/FeatureServer/0/query?where=CAST%28AHEAD_AADT+AS+INTEGER%29+%3E+335000&returnCountOnly=true&f=json"
```

```
naive  -> [('SJ', '5', 'BENJAMIN HOLT DRIVE', '99000'), ('SJ', '5', 'BENJAMIN HOLT DRIVE', '99000'), ('SD', '52', 'SANTO ROAD', '99000')]

CAST   -> [('ORA', '5', 'TUSTIN RANCH ROAD', '386600'), ('ORA', '5', 'TUSTIN RANCH ROAD', '386600'), ('ORA', '5', 'JAMBOREE ROAD', '351700')]

{"count":14}
('ORA', '5', '26.583', 'IRVINE, CULVER DRIVE',          '337000')   x2
('ORA', '5', '27.589', 'JAMBOREE ROAD',                 '351700')   x2
('ORA', '5', '28.25',  'TUSTIN RANCH ROAD',             '386600')   x2
('LA',  '10','12.82',  'LOS ANGELES, WESTERN AVENUE',   '337000')   x2
('LA',  '10','13.303', 'LOS ANGELES, NORMANDIE AVENUE', '344000')   x2
('LA',  '10','13.803', 'LOS ANGELES, VERMONT AVENUE',   '345000')   x2
('LA',  '10','14.25',  'LOS ANGELES, HOOVER STREET',    '340000')   x2
distinct (RTE, PM) above 335,000 = 7
```

**T3 — NEW, and it corrects the record.** The naive maximum is **99,000**, which is a string artefact. The
"true maximum" previously published for this layer, **335,000**, is **also wrong**: ordering server-side by
`CAST(AHEAD_AADT AS INTEGER) DESC` returns **386,600**, and **14 rows — 7 real stations — exceed 335,000**.
A min-max normalisation is scale-sensitive, so **read the maximum from the service with a `CAST` at build
time and print it beside the score**; never read it off a page and never hard-code it.

### T4 · Every count station is duplicated exactly twice, and `DESCRIPTION` is not a key

```bash
curl -s "$CT/CHhighway/Traffic_AADT/FeatureServer/0/query?where=DESCRIPTION%3D%27SAN%20DIEGO%2C%20HOME%20AVENUE%27&outFields=OBJECTID,RTE,PM,AHEAD_AADT,BACK_AADT&returnGeometry=false&f=json"
curl -s "$CT/CHhighway/Traffic_AADT/FeatureServer/0/query?where=1%3D1&returnCountOnly=true&f=json"
```

```
{'OBJECTID': 2099, 'RTE': '805', 'PM': '13.95', 'AHEAD_AADT': '335000', 'BACK_AADT': '250000'}
{'OBJECTID': 2100, 'RTE': '805', 'PM': '13.95', 'AHEAD_AADT': '335000', 'BACK_AADT': '250000'}
{'OBJECTID': 2416, 'RTE': '94',  'PM': '3.63',  'AHEAD_AADT': '162500', 'BACK_AADT': '175000'}
{'OBJECTID': 2417, 'RTE': '94',  'PM': '3.63',  'AHEAD_AADT': '162500', 'BACK_AADT': '175000'}

{"count":13919}
```

**T4 — 13,919 rows are roughly 6,960 real stations.** De-duplicate on **(`RTE`, `PM`)**. One `DESCRIPTION`
returns **four** rows because the same street name carries two different routes, so `DESCRIPTION` is not a
de-duplication key. Any *"stations near this site"* count that skips this **doubles**.

### T6 · Blank counts exist, and a blank is not a zero

```bash
curl -s "$CT/CHhighway/Traffic_AADT/FeatureServer/0/query?where=AHEAD_AADT%3D%27%27&returnCountOnly=true&f=json"
curl -s "$CT/CHhighway/Traffic_AADT/FeatureServer/0/query?where=BACK_AADT%3D%27%27&returnCountOnly=true&f=json"
```

```
{"count":30}
{"count":49}
```

**T6 — 30 rows carry a blank `AHEAD_AADT` and 49 a blank `BACK_AADT`.** A coercion that turns `""` into `0`
scores those sites at *the worst possible traffic exposure* rather than *no reading*. This is the measured
reason `missingPolicy` defaults to `flag` (§2.9).

### T7 · The sibling truck layer is properly typed and carries the missing count year

```bash
curl -s "$CT/CHhighway/Truck_Volumes_AADT/FeatureServer/0?f=json" | python -c "
import json,sys; d=json.load(sys.stdin)
print([(f['name'],f['type']) for f in d['fields'] if f['name'] in ('VEHICLE_AADT_TOTAL','EST_YEAR')])"
curl -s "$CT/CHhighway/Truck_Volumes_AADT/FeatureServer/0/query?where=VEHICLE_AADT_TOTAL+%3E+100000&returnCountOnly=true&f=json"
curl -s "$CT/CHhighway/Truck_Volumes_AADT/FeatureServer/0/query?where=1%3D1&returnCountOnly=true&f=json"
```

```
[('VEHICLE_AADT_TOTAL', 'esriFieldTypeInteger'), ('EST_YEAR', 'esriFieldTypeInteger')]
{"count":1535}
{"count":6865}
```

**T7 — the workaround.** Same server, proper Integers, a numeric `WHERE` works normally, **and `EST_YEAR` is
the count year the main layer omits entirely.** Join on `RTE`+`POSTMILE`; where the join fails, render
*"count year unknown"*.

### T8 · The competitive register's object id is not the column called `OBJECTID`

```bash
curl -s "$OES/Retail/FeatureServer/0?f=json" | python -c "
import json,sys; d=json.load(sys.stdin)
print('name=',d['name'],'| objectIdField=',d.get('objectIdField'),'| objectIdFieldName=',d.get('objectIdFieldName'),'| copyrightText=',repr(d.get('copyrightText')))"
curl -s "$OES/Retail/FeatureServer/0/query?where=1%3D1&outFields=OBJECTID_1,OBJECTID,location_name,data_version&resultRecordCount=4&returnGeometry=false&f=json"
```

```
name= CA_051220_WeeklyPatterns | objectIdField= OBJECTID_1 | objectIdFieldName= None | copyrightText= ''

{'OBJECTID_1': 1,  'OBJECTID': 390,   'location_name': 'Le Monde du Fer Drapery & Interior Design', 'data_version': '20200506'}
{'OBJECTID_1': 7,  'OBJECTID': 37741, 'location_name': 'GCR Tires & Service',                       'data_version': '20200506'}
{'OBJECTID_1': 16, 'OBJECTID': 23717, 'location_name': 'Kemet Construction',                        'data_version': '20200506'}
{'OBJECTID_1': 17, 'OBJECTID': 648,   'location_name': 'Comet Liquor Store',                        'data_version': '20200506'}
```

**T8 — the OID is `OBJECTID_1`; the column literally named `OBJECTID` is a decoy holding unrelated values,
and `objectIdFieldName` is `null` so the layer is read-only.** Selecting or joining on `OBJECTID` hits the
wrong feature **silently**, on the busiest layer in the design. This is the house object-id rule failing in
the exact way it warns about.

### T9 · The whole register is one 2020-05-06 snapshot, not merely its visit columns

```bash
curl -s "$OES/Retail/FeatureServer/0/query?where=1%3D1&outFields=data_version&returnDistinctValues=true&returnGeometry=false&f=json"
curl -s "$OES/Retail/FeatureServer/0/query?where=1%3D1&returnCountOnly=true&f=json"
curl -s "$OES/Retail/FeatureServer/0/query?where=naics_code+LIKE+%274451%25%27&returnCountOnly=true&f=json"
```

```
distinct data_version = ['20200506']
{"count":82905}
{"count":13363}
```

**T9 — one distinct value across all 82,905 rows.** The geometry, the brands, the industry codes and the
street addresses are **all** that vintage — six years and four months stale at probe. **Date the register on
the face of the application**: a competitor count is a count *in a register of that date*, never a claim
about who is trading today.

### T10 · The visit columns are the lockdown window — quarantine them

```bash
curl -s "$OES/Retail/FeatureServer/0?f=json" | python -c "
import json,sys; d=json.load(sys.stdin)
v=[f['name'] for f in d['fields'] if f['name'].lower().startswith('visits')]
print(len(v),'visit columns:',v[0],'..',v[-1])"
```

```
21 visit columns: Visits04_19_2020 .. Visits5_9_2020
```

**T10 — 19 April to 9 May 2020.** `total_visits` and `daily_average` measure the pandemic, not the market.
Note the **inconsistent zero-padding** (`Visits04_19` beside `Visits5_3`) — parse defensively. The bound
field allow-list contains none of these columns, and none may reach a chart, a table, an export or a score.

### T11 · The anchor layer pages at 1000 and its city column is `City_1`

```bash
curl -s "$OES/Big_Box_Grocery_Stores/FeatureServer/0?f=json" | python -c "
import json,sys; d=json.load(sys.stdin)
print('name=',d['name'],'| oid=',d.get('objectIdField'),'| max=',d.get('maxRecordCount'))
print([f['name'] for f in d['fields']])"
curl -s "$OES/Big_Box_Grocery_Stores/FeatureServer/0/query?where=1%3D1&returnCountOnly=true&f=json"
```

```
name= Big_Box_Grocery_Stores | oid= OBJECTID | max= 1000
['OBJECTID', 'Address', 'City_1', 'Zip', 'Name']
{"count":1014}
```

**T11 — `maxRecordCount` is 1000, not 2000: page it or lose 14 rows.** Four attributes only, so it
cross-checks presence and nothing else.

### T12 · The statewide parcel layer cannot be queried at all

```bash
curl -s "https://services.gis.ca.gov/arcgis/rest/services/Boundaries/UCD_Parcels/MapServer/0?f=json" | python -c "
import json,sys; d=json.load(sys.stdin); print([f['name'] for f in d['fields']], 'max', d['maxRecordCount'])"
curl -s "https://services.gis.ca.gov/arcgis/rest/services/Boundaries/UCD_Parcels/MapServer/0/query?where=1%3D1&returnCountOnly=true&f=json"
```

```
['OBJECTID', 'Shape', 'PARNO', 'Shape_Length', 'Shape_Area'] max 100
{"error":{"code":400,"message":"Requested operation is not supported by this service.","details":["The requested capability is not supported."]}}
```

**T12 — draw-only.** `PARNO` is the only real attribute, the cap is 100 rows, and `query` is unsupported.
**There is no queryable statewide California parcel service**, which is why this application binds no parcel
frame and why any acreage or footprint claim is limited to named counties (§2.11).

### T13 · The jurisdiction frame, and the gap it leaves

```bash
curl -s "$CF/California_Incorporated_City_Boundaries/FeatureServer/0/query?where=1%3D1&returnCountOnly=true&f=json"
```

```
{"count":483}
```

**T13 — 483 incorporated cities, and unincorporated county territory is in no city layer.** A candidate
matching nothing renders **"unincorporated — county jurisdiction"**, never a blank.

### T14 · The parking gate moves, and the layer carries no vintage field

```bash
curl -s "$CT/CHrailroad/CA_HQ_Transit_Areas/FeatureServer/0/query?where=1%3D1&returnCountOnly=true&f=json"
curl -s "$CT/CHrailroad/CA_HQ_Transit_Stops/FeatureServer/0/query?where=1%3D1&returnCountOnly=true&f=json"
```

```
{"count":21039}     <-- previously recorded 20,558   (+481)
{"count":48112}     <-- previously recorded 48,662   (-550)
```

**T14 — the two transit layers moved in five weeks and neither carries a vintage field to explain it.** A
recipe that hard-codes a count is already wrong. **Re-count at build time and print the count beside the
map.** Eleven of the thirteen other counts in this spine were byte-identical over the same interval.

### T15 · The ACS API is key-gated; the metadata is not

```bash
curl -sD- -o /dev/null "https://api.census.gov/data/2023/acs/acs5?get=NAME,B19001_001E&for=tract:*&in=state:06&in=county:067"
```

```
HTTP/1.1 302
X-DataWebAPI-KeyError: 1
Location: https://api.census.gov/data/missing_key.html
Content-Length: 0
```

**T15 — the gate is on the query endpoint only.** `.../acs5/variables.json` answers **HTTP 200 at 7,780,124
bytes** with no key, which is how the bracket labels in T16 were read. **For this category the API is
disqualified twice over: it needs a key, and it is a live external call from inside a customer perimeter.**

### T16 · The keyless demand spine — the bulk table, and the fold is exact

```bash
curl -s -o /dev/null -w "HTTP %{http_code} %{size_download} B\n" "$ACS/acsdt5y2023-b19001.dat"
curl -s -r 0-200 "$ACS/acsdt5y2023-b19001.dat"
curl -s "$ACS/acsdt5y2023-b19001.dat" -o b19001.dat
head -1 b19001.dat | awk -F'|' '{print "fields =",NF}'
awk -F'|' '$1 ~ /^1400000US06/ {n++} END {print "CA tract rows =",n}' b19001.dat
# does the bracket set sum to the published total, on every California tract?
awk -F'|' '$1 ~ /^1400000US06/ {s=0; for(i=4;i<=34;i+=2) s+=$i; if(s!=$2) bad++} END {print "CA tracts where sum(E002..E017) != E001 :", bad+0}' b19001.dat
```

```
HTTP 200 68859942 B
GEO_ID|B19001_E001|B19001_M001|B19001_E002|B19001_M002|B19001_E003|B19001_M003|...|B19001_E017|B19001_M017
fields = 35
CA tract rows = 9129
CA tracts where sum(E002..E017) != E001 : 0
```

The bracket labels, read keyless from the API's metadata endpoint (T15):

```
B19001_002E  Less than $10,000        B19001_010E  $45,000 to $49,999
B19001_003E  $10,000 to $14,999       B19001_011E  $50,000 to $59,999
B19001_004E  $15,000 to $19,999       B19001_012E  $60,000 to $74,999
B19001_005E  $20,000 to $24,999       B19001_013E  $75,000 to $99,999
B19001_006E  $25,000 to $29,999       B19001_014E  $100,000 to $124,999
B19001_007E  $30,000 to $34,999       B19001_015E  $125,000 to $149,999
B19001_008E  $35,000 to $39,999       B19001_016E  $150,000 to $199,999
B19001_009E  $40,000 to $44,999       B19001_017E  $200,000 or more
```

**T16 — NEW, and it is the spine.** One keyless bulk file carries **both** scoring inputs: `E001` is the
household count and `E002`…`E017` is the income distribution, on **9,129 California tracts, with a margin of
error on every cell**, and the brackets sum to the published total on **every** tract. **Every edge of the
nine published buckets the dossier draws falls on an ACS bracket edge**, so the fold is exact arithmetic
rather than interpolation:

```
<$15k = E002+E003      $35-50k = E008+E009+E010    $100-150k = E014+E015
$15-25k = E004+E005    $50-75k = E011+E012         $150-200k = E016
$25-35k = E006+E007    $75-100k = E013             $200k+    = E017
```

The folded margin of error is the ACS's own published rule for a sum — the square root of the sum of the
squared bracket margins.

### T17 · The count table has no sentinels; the median table has 266

```bash
awk -F'|' '$1 ~ /^1400000US06/ {for(i=2;i<=35;i++){if($i=="-666666666") sup++; if($i=="-333333333") mn++}} END {printf "B19001 CA: suppressed=%d  MOE-sentinel=%d\n", sup+0, mn+0}' b19001.dat
curl -s "$ACS/acsdt5y2023-b19013.dat" -o b19013.dat
awk -F'|' '$1 ~ /^1400000US06/ {t++; if($2=="250001") top++; if($2=="-666666666") sup++; if($3=="-333333333") mn++} END {printf "B19013 CA: tracts=%d topcoded=%d suppressed=%d MOE-sentinel=%d\n", t, top+0, sup+0, mn+0}' b19013.dat
```

```
B19001 CA: suppressed=0  MOE-sentinel=0
B19013 CA: tracts=9129 topcoded=140 suppressed=126 MOE-sentinel=140
```

**T17 — NEW, and it moves a criterion.** The **count** table carries **zero sentinels in California**; the
**median** table carries **266 affected tracts** — 140 top-coded at `250001` with a margin of error of
`-333333333`, and 126 suppressed at `-666666666`. **Absence is not zero and a sentinel is not a value.** So
*spending power* scores off the count table — the share of households at or above a stated threshold —
and median income appears only on the dossier, sentinel-filtered and labelled.

### T18 · Eighty-three California tracts have no households — a real zero that is a zero denominator

```bash
awk -F'|' '$1 ~ /^1400000US06/ && $2=="0" {z++} END {print "CA tracts with B19001_E001 = 0 :", z+0}' b19001.dat
```

```
CA tracts with B19001_E001 = 0 : 83
```

**T18 — NEW.** A share over these tracts is undefined, not 0 %. They render **not covered** and are excluded
from the weight base of any candidate whose band touches only them.

### T19 · The bulk host sends no CORS header — so this is a build-time bake

```bash
curl -sD- -o /dev/null -H "Origin: http://localhost:8052" -r 0-10 "$ACS/acsdt5y2023-b19001.dat" | grep -i "^HTTP\|^access-control-allow-origin"
```

```
HTTP/1.1 206 Partial Content
(no Access-Control-Allow-Origin header of any kind)
```

**T19 — NEW, and it is the design consequence.** The data is keyless and the host is reachable, but **no
browser can fetch it**: there is no CORS header at all. The demand spine is therefore **downloaded, folded,
joined and published at build time** (§5 step B), and the application binds the published result. For this
category that is not a compromise — a bulk file deployed inside the customer's perimeter is exactly what the
sovereignty rule asks for, and the live vendor service it replaces is the one that had to be queried from
outside it.

### T20 · The two legs of the spine join 1:1, with zero orphans

```bash
curl -s "$TW/Tracts_Blocks/MapServer/0?f=json" | python -c "
import json,sys; d=json.load(sys.stdin)
print('name=',d['name'],'| objectIdField=',d.get('objectIdField'),'| maxRecordCount=',d.get('maxRecordCount'))"
curl -s "$TW/Tracts_Blocks/MapServer/0/query?where=STATE%3D%2706%27&returnCountOnly=true&f=json"
curl -s "$TW/Tracts_Blocks/MapServer/0/query?where=STATE%3D%2706%27&outFields=GEOID&returnGeometry=false&f=json" -o tiger_ca.json
python -c "
import json
g={a['attributes']['GEOID'] for a in json.load(open('tiger_ca.json'))['features']}
acs={l.split('|',1)[0][len('1400000US'):] for l in open('b19001.dat') if l.startswith('1400000US06')}
print('TIGERweb CA tracts =',len(g),'| bulk ACS CA tracts =',len(acs))
print('in TIGERweb not in ACS =',len(g-acs),'| in ACS not in TIGERweb =',len(acs-g))"
```

```
name= Census Tracts | objectIdField= None | maxRecordCount= 100000
{"count":9129}
TIGERweb CA tracts = 9129 | bulk ACS CA tracts = 9129
in TIGERweb not in ACS = 0 | in ACS not in TIGERweb = 0
```

**T20 — NEW, and it is the assertion the build should run every time.** Geometry and attributes agree
**exactly**: 9,129 = 9,129, zero orphans in either direction. **`objectIdField` is `null`** — there is no
declared object id, so bind read-only and key on `GEOID`; and because the layer name repeats across vintages
inside the same service, **bind by layer id with the vintage stated and assert the layer's own `name` on
every build**.

### T21–T22 · Three tract frames, and the measured denominator

```bash
curl -s "$OES/CA_CensusTracts_2023/FeatureServer/0/query?where=1%3D1&returnCountOnly=true&f=json"
curl -s "$NRI/query?where=STATEABBRV%3D%27CA%27&returnCountOnly=true&f=json"
curl -s "$NRI/query?where=STATEABBRV%3D%27CA%27&outStatistics=%5B%7B%22statisticType%22%3A%22sum%22%2C%22onStatisticField%22%3A%22POPULATION%22%2C%22outStatisticFieldName%22%3A%22pop%22%7D%5D&returnGeometry=false&f=json"
```

```
Esri-enriched tracts   {"count":9107}
FEMA NRI tracts        {"count":9106}
                       {'pop': 39501350}
```

**T21 — the badged overlay is a different frame** (9,107) from the spine (9,129), so a join across them
loses rows in both directions. **State the frame beside any tract figure.** **T22 — a keyless, properly
typed, measured population denominator**: 39,501,350 across 9,106 tracts, reachable through the ArcGIS
Online republish even though the publisher's own host is blocked network-wide.

### T23 · The name trap that will waste a day

```bash
curl -s "$CT/CHrailroad/Major_Traffic_Generators/FeatureServer/0/query?where=1%3D1&outFields=NAME,ASSOC,CITY&resultRecordCount=3&returnGeometry=false&f=json"
curl -s "$CT/CHrailroad/Major_Traffic_Generators/FeatureServer/0/query?where=1%3D1&returnCountOnly=true&f=json"
```

```
{'NAME': 'PACIFIC HARBOR LINE, INC.', 'ASSOC': 'PORT OF LONG BEACH AND LOS ANGELES, CALIFORNIA', 'CITY': 'WILMINGTON'}
{'NAME': 'UP-OAKLAND-CA-200 BURMA',   'ASSOC': 'UNION PACIFIC', 'CITY': 'OAKLAND'}
{'NAME': 'UP-OAKLAND-CA-707 FERRY',   'ASSOC': 'UNION PACIFIC', 'CITY': 'OAKLAND'}
{"count":69}
```

**T23 — "Major Traffic Generators" is a freight-rail layer** living in the railroad folder: 69 rows of port
and intermodal facilities. **Do not bind it as a retail demand generator.**

### T24 · "Keyless" is a behaviour — two tiles must differ, and one of them still has to be looked at

```bash
UA="Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/140.0 Safari/537.36"

# (a) the GL styles this design ships — probe a style AS A STYLE
curl -s -A "$UA" -H "Referer: http://localhost:8052/" "https://tiles.openfreemap.org/styles/dark" -o style.json
# parse, then list every host the style delegates to (tiles, glyphs, sprite)

# (b) two DIFFERENT tiles from each candidate host — they must differ
for T in 11/327/791 11/328/791; do curl -s -A "$UA" -o "ofm_$T.pbf"   "https://tiles.openfreemap.org/planet/20250122_001001_pt/$T.pbf"; done
for T in 11/327/791 11/328/791; do curl -s               -o "osm_$T.png"   "https://tile.openstreetmap.org/$T.png"; done
for T in 11/327/791 11/328/791; do curl -s -A "$UA" -o "carto_$T.png" "https://basemaps.cartocdn.com/dark_all/$T.png"; done
```

```
(a)  https://tiles.openfreemap.org/styles/dark      HTTP 200 | 20959 B | application/json
     parsed OK | version=8 | layers=47 | sources=['ne2_shaded', 'openmaptiles']
     delegated hosts = ['tiles.openfreemap.org']
     "key=" in style JSON: False | "apikey" in style JSON: False
     https://tiles.openfreemap.org/styles/positron  HTTP 200 | 25153 B | application/json
     parsed OK | version=8 | layers=55 | sources=['ne2_shaded', 'openmaptiles']
     delegated hosts = ['tiles.openfreemap.org']
     "key=" in style JSON: False | "apikey" in style JSON: False

(b)  OpenFreeMap vector tiles
       11/327/791 -> HTTP 200  80432 B  application/vnd.mapbox-vector-tile  md5 056b6d0f...
       11/328/791 -> HTTP 200  97207 B  application/vnd.mapbox-vector-tile  md5 bb3f95e0...     DIFFER -> real data

     tile.openstreetmap.org, bare curl
       11/327/791 -> HTTP 200   6987 B  image/png  md5 c069a15b2cc2d6b6f527ad09eb93c61a
       11/328/791 -> HTTP 200   6987 B  image/png  md5 c069a15b2cc2d6b6f527ad09eb93c61a   IDENTICAL -> placeholder
       the image reads: "403 · Access blocked · App is not following the tile usage policy
                         of OpenStreetMap's volunteer-run servers: osm.wiki/Blocked"
     tile.openstreetmap.org, browser User-Agent + Referer
       11/327/791 -> HTTP 200  27207 B  md5 c61bf9e5...
       11/328/791 -> HTTP 200  32772 B  md5 2c4526ed...                                     DIFFER -> real data

     basemaps.cartocdn.com/dark_all, browser User-Agent
       11/327/791 -> HTTP 200  11024 B  image/png  md5 42ddc689...
       11/328/791 -> HTTP 200  15408 B  image/png  md5 d120763f...                          DIFFER -> and STILL GATED
       the image is the real San Francisco dark basemap with
       "API KEY REQUIRED · carto.com/basemaps/apikey" watermarked diagonally across it
```

**T24 — three findings, and the third is the one that matters.** The style probe is clean: both styles parse,
delegate only to their own host, and contain no key. The **differ test catches a fixed placeholder** —
`tile.openstreetmap.org` served two different tiles as **byte-identical 6,987-byte PNGs with the same MD5**
to a bare client, and served real, differing tiles once probed **the way the application actually calls it**,
with a browser user agent and a referer. And **the differ test does not catch the CARTO raster CDN**: its two
tiles differ in size and hash, pass a host check, a `!key=` check and a `naturalWidth > 1` check, and are
still watermarked *"API KEY REQUIRED"* over the real map. **Only looking at one tile caught it.** The
gallery therefore ships **keyless GL vector styles**, and the CARTO **raster** presets and bare raster
OpenStreetMap are not offered.

### T25 · Routing — one community engine is down, the other states no vintage

```
valhalla1.openstreetmap.de/status   attempts 1-3: empty response
                                    attempts 4-6: HTTP 000 | Failed to connect ... port 443 after ~21.7 s
                                    isochrone     HTTP 000 | Failed to connect
router.project-osrm.org/route/v1    code = Ok | data_version = None
```

**T25 — both community endpoints are demo-only and disqualified for a deployed product**, and the
availability evidence is now on the record: one of the two went dark within ten days of being recorded live,
including on the isochrone call a build would make; the other answers and **publishes no data vintage**. A
routing request also sends the customer's origins and destinations out of their network, which for a
commercially sensitive expansion programme is a disclosure of intent. **Bands are labelled straight-line
buffers unless the deployment names a self-hosted OSRM or Valhalla and where it runs.**

### T26 · Theme contrast, computed rather than eyeballed

```bash
python contrast.py     # WCAG 2.1 relative luminance; light bg #FFFFFF / panel #F4F7F6, dark bg #0E1513 / panel #16211E
```

```
== APP THEME ROLES ==
token              light        vs bg  vs panel   dark         vs bg  vs panel
fg                 #0E1513     18.50:1    17.16:1   #E6EDEA     15.56:1    13.91:1
secondary / muted  #4A5560      7.61:1     7.06:1   #9AA7B4      7.54:1     6.74:1
primary            #0F766E      5.47:1     5.08:1   #5FD3C4     10.22:1     9.13:1
secondary role     #6D28D9      7.10:1     6.59:1   #C4A9FF      9.22:1     8.24:1
success  ROBUST    #136B34      6.60:1     6.13:1   #6FD394     10.06:1     8.99:1
warning  FRAGILE   #8A5200      6.39:1     5.93:1   #F2B457     10.08:1     9.01:1
danger             #B3261E      6.54:1     6.06:1   #FF8A7A      8.08:1     7.22:1
info               #0F5F6B      7.32:1     6.79:1   #5FD0DE     10.19:1     9.10:1

== CRITERION SEGMENT COLOURS (bar fill + paired text token) ==
criterion         fill      light txt     vs bg   dark txt     vs bg
Household demand  #0072B2   #0060A0       6.60:1   #7FC4EE      9.72:1
Spending power    #009E73   #00755A       5.69:1   #5FD3AE     10.05:1
Traffic exposure  #E69F00   #8A5200       6.39:1   #F2B457     10.08:1
Competition       #D55E00   #A64200       6.18:1   #FFA06A      9.24:1
Transit access    #CC79A7   #8E4A72       6.23:1   #EBA8CB      9.69:1

== NON-INFORMATIONAL (borders) ==
border             #D3DAD8      1.42:1     1.32:1   #2C3A36      1.56:1     1.39:1

FAILURES BELOW 4.5:1 : NONE
```

**T26 — every informational state clears 4.5:1 in both modes; the worst is 5.08:1.** Borders measure 1.42:1
and 1.56:1 and are non-informational by construction: **no state in this application is carried by a border
alone.**

### T27 · Maryland — a verified subset, recorded as thin rather than filled

```bash
curl -s "$MD/BusinessEconomy/MD_IncentiveZones/FeatureServer/0/query?where=1%3D1&returnCountOnly=true&f=json"
curl -s "$MD/BusinessEconomy/MD_IncentiveZones/FeatureServer/1/query?where=1%3D1&returnCountOnly=true&f=json"
curl -s "$MD/BusinessEconomy/MD_LocalBusinesses/FeatureServer?f=json" | python -c "
import json,sys; print([(l['id'],l['name']) for l in json.load(sys.stdin)['layers']])"
```

```
{"error":{"code":400,"extendedCode":-2147024809,"message":"Invalid or missing input parameters.","details":["Invalid Layer or Table ID: 0."]}}
{"count":44}
[(0, 'Wineries'), (1, 'Distilleries'), (2, 'Breweries'), (3, 'Farmers Markets')]
```

**T27 — the incentive-zone service's layer ids start at 1**, so the reflex `/0` returns an error rather than
data; layer 1 is *Main Street Areas* (44) and layer 4 is *Enterprise Zones* (32). **The "local businesses"
service is not a business inventory** — it is four beverage-and-market layers. Maryland's site-selection
holdings are far thinner than California's and one key candidate retail layer was unreachable (HTTP 000);
that is recorded as thin, not filled in.

### CORS — probed with an `Origin` header, because that is the only probe that means anything

```bash
for U in "$CT/CHhighway/Traffic_AADT/FeatureServer/0" "$CT/CHrailroad/CA_HQ_Transit_Areas/FeatureServer/0" \
         "$OES/Retail/FeatureServer/0" "$CF/California_Incorporated_City_Boundaries/FeatureServer/0" \
         "$TW/Tracts_Blocks/MapServer/0" "$NRI"; do
  curl -sD- -o /dev/null -H "Origin: http://localhost:8052" "$U/query?where=1%3D1&returnCountOnly=true&f=json" | grep -i access-control-allow-origin
done
```

```
Caltrans Traffic_AADT          Access-Control-Allow-Origin: http://localhost:8052
Caltrans CA_HQ_Transit_Areas   Access-Control-Allow-Origin: http://localhost:8052
Cal OES Retail                 Access-Control-Allow-Origin: *
CAL FIRE incorporated cities   Access-Control-Allow-Origin: *
Census TIGERweb                Access-Control-Allow-Origin: http://localhost:8052
FEMA NRI (ArcGIS Online)       Access-Control-Allow-Origin: *
```

**On-premises agency servers reflect the request origin; hosted ArcGIS Online organisations return `*`.**
Both are browser-safe. **The one host that returns nothing is the bulk census file server (T19)** — which is
the whole reason the demand spine is baked rather than fetched.

### The scoring arithmetic, from these fields only

Print this beside every score in the packet. It is the product's claim, so it has to be legible.

```
# per candidate site s, per criterion c — all inputs baked at build time (§5 step D)

raw[s][demand]   = SUM over tracts t intersecting band(s) of  hh_total[t] * areaFraction(t, band(s))
                     where hh_total = B19001_E001, and a tract with hh_total = 0 is EXCLUDED (T18)
raw[s][spend]    = ( SUM over the same tracts, same apportionment, of
                     (E014+E015+E016+E017)[t] * areaFraction ) / raw[s][demand]
                     -> the share of households at or above the stated threshold (default $100,000)
raw[s][exposure] = MAX( CAST(AHEAD_AADT AS INTEGER), CAST(BACK_AADT AS INTEGER) )
                     at the nearest DE-DUPLICATED station (key: RTE + PM) within maxStationDistance;
                     a blank string is MISSING, never 0 (T6)
raw[s][compete]  = -1 * COUNT( competitors in band(s) WHERE naics_code LIKE '<prefix>%' )
                     counted on OBJECTID_1, in a register dated 2020-05-06 (T8, T9)
raw[s][access]   = 1 if the site falls inside a mapped High Quality Transit Area, else 0   # advisory

norm[s][c]  = ( raw[s][c] - min_s raw[.][c] ) / ( max_s raw[.][c] - min_s raw[.][c] )      # minmax
score[s]    = 100 * SUM_c ( w[c]/100 * norm[s][c] )
parts[s][c] = 100 * ( w[c]/100 * norm[s][c] )        # the decomposition the slate draws

# the flip margin between adjacent ranks a (higher) and b (lower):
#   solve for the SMALLEST single-criterion weight delta d, renormalising the rest to sum 100,
#   such that score_b >= score_a.  Report (d, criterion).  If no single change flips it -> ROBUST.
#   Below the stated fragility threshold (default 8 points of weight) -> FRAGILE.
#
# the band's own flip margin:
#   re-run the whole pipeline over a monotone sweep of band radii and report the smallest radius
#   change that reverses the pair, WITH whether that radius stays inside the published range for
#   the centre type being built.
#
# missingPolicy = "flag": a criterion with no input is EXCLUDED from that site's weight base and the
#   site is flagged on its row.  NEVER score a missing input as zero (T6).
# every normalisation extreme is read from the service with a server-side CAST at build time and
#   printed beside the score.  The recorded statewide traffic maximum was wrong by 51,600 (T3).
```

## Guided wizard — the prompts that assign the application's defaults

Run this like an instant-app wizard: ask each group, **apply the default so "accept all" builds a complete
application**, confirm a one-line summary, then run §5. Every answer *sets an application default* baked into
`layers.json` and the `AppLayout`.

| # | Question | Options → **default** | The default it assigns |
|---|---|---|---|
| 1 · Application | Title and as-of date? | free text → **"Site Selection"**, today | header title, the as-of note, the footer vintage line |
| 2 · Candidates | Where do the candidate sites come from? | **upload a CSV (name, lat, lon)** · drop pins · search addresses · a customer-supplied shortlist | the `FileDataSource` binding and the `candidates` layer. **The application has no subject until this is answered** |
| 3 · Centre type | What kind of centre are you building? | neighbourhood · community · regional mall · power · lifestyle → **neighbourhood centre** | the **default trade-area band and its published range** — 3 miles for a neighbourhood centre, shown beside the control |
| 4 · Trade area | How is the band defined? | **ring in miles, labelled a straight-line buffer** · drive-time **(only if you name a self-hosted routing engine and where it runs)** · sketch a polygon | the band control. **This is the single most consequential assumption and the wizard says so**, with the published range for the type chosen at Q3 |
| 5 · Category | Which retail category? | any of the 16 register groups → **Grocery Stores (NAICS 4451 — 13,363 register points)** | the category filter, the competitor definition, the packet's category line |
| 6 · Criteria | Which criteria, at what weights? *(multi)* | demand · spending power · traffic exposure · competition · transit access → **all five at 30/20/20/20/10** | the criteria array and the score's weight base |
| 7 · Spending power | How is spending power measured? | **share of households at or above a threshold (default $100,000)** · a different threshold | the spend criterion. The default is the measured, sentinel-free reading (T17) |
| 8 · Missing exposure | What happens where no count station is in range? | **flag the site and exclude the criterion** · require a manual entry | `missingPolicy`. **The default refuses to quietly kill a good site** (T6) |
| 9 · Local gate | Include the California parking-relief chip? | **yes — the transit area where mapped, "confirm with the jurisdiction" always** · no | the gate chip and the transit layers. **Never a green tick** |
| 10 · Estate | Include the open · expand · close page? | **yes — upload your existing sites** · skip | the estate page and its three tabs |
| 11 · Output | Packet and theme | **committee-packet PDF + batch atlas**; **dark (default)** · light print mode | the export wiring and `theme.mode`. **English only — there is no language option** |

**Then echo:** *"Site Selection · 5 uploaded candidates · neighbourhood centre · 3.0 mi straight-line buffer ·
Grocery 4451 · five criteria at 30/20/20/20/10 · spend = share at $100k+ · missing exposure flagged · parking
chip on · estate page on · packet + atlas · dark · English"* — and on confirmation run §5, so the
application opens **fully configured**.

## 5. Build steps

**This targets the React path: `<StrataApp config={AppLayout}>` over a `layers.json` map spec**, with an
app-local registry override for the two §2.9 widgets and their fallbacks shipped in the same layout so the
application is complete either way. It is **not** the house vanilla pattern — the whole design depends on
`dataSource` linking and the `connections` bus, which is what `<StrataApp>` provides.

**Steps B and D run at build time and produce data files.** That is not an optimisation: the demand spine
cannot be fetched by a browser at all (T19), and re-apportioning 9,129 tracts on every slider drag would
make the signature loop slow enough to stop being a loop.

```
A. /new-app — a "Site Selection" open-design application ("the swing slate"): three fixed pages
   (slate / site / estate); the structured DARK theme of §2.6 verbatim, including theme.basemap
   { follow:true, light:"vt-gray", dark:"vt-gray-dark" }; an app-shell header
   carrying the title, the category filter, share, theme-switch (initial:"dark"), page-nav and the
   PERSISTENT NOTICE; a footer carrying the evidence strip; and a splash (once:true) that teaches the
   flip margin in one sentence. ENGLISH ONLY - do NOT add @strata/i18n, lang-switch, an Arabic locale,
   RTL mirroring or any bilingual alias. Install deps + run command.

B. BAKE THE DEMAND SPINE (build time, no browser).
   1. Download the ACS 5-year summary file table B19001 (T16). Assert HTTP 200 and 35 header fields.
   2. Keep rows whose GEO_ID starts 1400000US06 -> assert exactly 9,129 (T16).
   3. Assert sum(E002..E017) == E001 on every row (T16). Fail the build if not.
   4. Fold the 16 brackets onto the nine published buckets by the exact map in T16, and fold the
      margins as sqrt(sum of squares).
   5. Compute hh_total = E001 and share_100k = (E014+E015+E016+E017)/E001, and mark the 83 zero-household
      tracts NOT COVERED - never 0 % (T18).
   6. Pull TIGERweb Tracts_Blocks/MapServer/0 where STATE='06', outSR=4326, geometryPrecision=5.
      Assert the layer's own name is "Census Tracts" and record the vintage; the name repeats across
      vintages so bind by ID (T20).
   7. Join on GEOID and ASSERT ZERO ORPHANS IN BOTH DIRECTIONS (T20). This is a build gate, not a log line.
   8. Publish the joined result as the `tracts` layer. Record the frame (9,129) on the layer so every
      figure can print it (T21).

C. /add-data the remaining verified layers from §3, EPSG:4326 throughout:
   - competitors  <- the POI register. Bind geometry + OBJECTID_1 + location_name + brands +
                     top_category + sub_category + naics_code + street_address + city + data_version
                     ONLY. The allow-list EXCLUDES every Visits* / total_visits / daily_average column
                     (T10). Bind OBJECTID_1 as the OID everywhere - OBJECTID is a decoy (T8).
   - aadt         <- Traffic_AADT with outSR=4326 (T5), de-duplicated on (RTE, PM) (T4).
   - truck        <- Truck_Volumes_AADT, for EST_YEAR and the numeric cross-check (T7).
   - hqta-areas / hqta-stops  <- RE-COUNT at build time and store the counts for display; never
                     hard-code them (T14).
   - cities       <- incorporated city boundaries (T13).
   - tracts-modelled <- the Esri-enriched tracts, BADGED "modelled", display only, barred from every
                     export and every quotable indicator (T21).
   - candidates / estate <- the wizard's CSV via FileDataSource.
   Set the initial extent to the candidate bounding box plus the band.

D. BAKE THE SCORE INPUTS (build time) with @strata/processing:
   - buffer      -> the band per candidate, labelled "straight-line buffer".
   - overlay + aggregate -> AREAL APPORTIONMENT of tracts into the band. This is the load-bearing
     operation: a straddling tract contributes its area fraction, never its whole count. Record how
     many tracts are partial, per site, for the evidence strip.
   - pointsWithin -> competitors in band (on OBJECTID_1) and de-duplicated stations in range.
   - Read every normalisation extreme from the service with a server-side CAST (T3) and store it.
   - weighted-overlay -> the score; write n_demand, n_spend, n_exposure, n_compete, n_access and their
     raw pairs onto the candidates layer, plus a flagged[] array per site.
   These four ARE the day-1 fallback for `flip-meter` (§2.9) - build them whether or not it ships.

E. /symbology + /popup - genuine ESRI drawingInfo / popupInfo on verified fields only.
   - candidates: uniqueValue on the computed rank band, graduated size, halo on selection.
   - competitors: uniqueValue on the naics_code prefix via Arcade; hollow where brands is blank.
   - tracts: classBreaks on hh_total, fill alpha 40/255; the 83 zero-household tracts hatched as
     NOT COVERED, never in the lowest class.
   - aadt: graduated circles on the BAKED integer column - never on the raw string (T1).
   - hqta: light hatch, labelled "advisory - confirm with the jurisdiction".
   - Popups: the candidate popup shows score + decomposition + flip margin; the competitor popup shows
     location_name / brands / sub_category / naics_code / street_address WITH the register vintage
     2020-05-06 printed in the popup itself (T9); the tract popup shows hh_total and share_100k WITH
     the ACS vintage and the frame; the transit popup shows hqta_type and avg_trips_per_peak_hr as the
     REASON, plus "confirm with the jurisdiction".

F. /panel statistics as the KPI row: Leading site, Flip margin (deltaLabel = the criterion that would
   close it), Households in band (stat sum), Competitors in category (stat count), Ranking stability
   (gauge, thresholds 25/60). Bind by dataSource stat + fromWidget:"score" / layerId so they update
   with NO connections. A site with no station in range renders "flagged", never a zero score.

G. /panel chart + /panel table - slatebars (stacked-bar, horizontal, one series per criterion),
   incomechart (bar on the nine folded buckets), comptable (server-paged, oidField OBJECTID_1,
   row -> zoom + flash, CSV/GeoJSON export), evidence and provenance tables, estatetable sorted
   ASCENDING so closure candidates surface first.

H. WIF: author AppLayout.connections - the 17 wires in §2.5, and no others. Verify each emitter is
   shipped (table->rowSelect, chart/legend->categorySelect, filter->filterChange, map->featureSelect
   and extentChange, an output->recordsChange). Do NOT wire buttonClick, timer, mapClick or
   sketchComplete - those emitters are pending, and a connection that never fires is worse than none.
   Register the two §2.9 widgets app-locally via <StrataApp registry={{...}}> and ship each one's named
   fallback in the same layout.

I. Controls + export: the standard map controls on every map (mapControls: the fixed cluster top-right —
   zoom · home | layers · basemap · legend · full screen — resizable Layers / Basemap drawer, Esc order
   popup window → drawer → app steps; basemap.theme vt-gray / vt-gray-dark; scale: true); search (address -> ADD A CANDIDATE, never a one-address verdict);
   re-paint ink-coloured layers on every light<->dark flip, because MapLibre paint cannot read CSS
   variables. Wire /export report as the committee packet (the ranked table, each pair's flip margin,
   the fragility rule in words, the selected site's evidence with SOURCE AND VINTAGE per number, the
   map, the scope disclaimer and the dissent note), a batch atlas of one page per candidate,
   /export image, and a share deep-link with setUrlParam on weights (w), band (band) and category
   (naics) so a packet is reproducible from its URL. NO WRITE PATH ANYWHERE - this application is
   analytics only and never writes to any backend.
```

## 6. Verify the application

Benchmarked against the incumbent suitability-analysis workflow and the foot-traffic and AI-scoring
platforms named in §1.0c. **Key:** ✅ verified · ⚠ partial, with what is missing · ⛏ belongs to the
`<StrataApp>` build of §5, not to the MapLibre demonstration in `app/` · **↺ superseded** — the
demonstration in `app/` proved this against the *previous* design and this pass changes it, so the row is
open until the demonstration is rebuilt to §2.

### 6.1 The product — does it do the thing it claims

| Check | State | Evidence |
|---|---|---|
| The silhouette is **an assumption rail driving a ranked, decomposed slate**, and it is distinct at a glance from every neighbouring product | ✅ | Built in `app/`. No application in this library navigates by **decision stability**; §2.12 names the three shapes this one could drift into and gives each a tripwire |
| The **signature loop** works end to end: move a weight → the slate re-sorts → the flip chips recompute → the map repaints → the packet follows | ✅ | Driven headless: a demand-dominant weighting re-orders the slate, moving #1 from one candidate to the highest-household one |
| **Every predicted flip actually reverses its pair when applied** — the headline claim | ✅ | **4 of 4** predicted flips reversed their pair (for example, the #2/#3 gap of 7.9 points reversed when traffic exposure rose 8.0), **and half the predicted change did not** — so the margin is a real threshold, not a label |
| A **ROBUST** verdict is trustworthy | ✅ | More than doubling the competition weight (20 → 45) left the order intact, exactly as the robust chips predicted |
| **Missing inputs are flagged, never zeroed** | ✅ | The flag policy scores 100 where a zero policy scores 80 — **and a real bug was found and fixed here**: a blank-string coercion returned `0`, and **30 rows carry a blank `AHEAD_AADT`** (T6), so those sites would have scored *worst possible exposure* instead of *no reading* |
| **The band's own flip margin** is reported against the published range for the centre type | ⛏ | Specified in §2.10 and §4's arithmetic block; the band sweep is part of the `<StrataApp>` build |
| The slate never renders a **verdict, a value, a tenure event, a category name, a stage, an exposure band or a share** | ✅ | §2.12's barred-device list is a build rule; none of those devices appears in the `AppLayout` of §2.4 |

### 6.2 The data — is every number defensible

| Check | State | Evidence |
|---|---|---|
| Every `layerId` and every field is verified against the live service — **no invented field names** | ✅ | §4 T1–T27; §2.8 maps every widget to the trap that verified its fields |
| **`AHEAD_AADT` is cast to integer everywhere**; no ranking, filter or symbology reads the raw string | ✅ | T1 · T2 · T3. The naive order gives 99,000; the cast recovers the true maximum |
| The exposure **normalisation maximum is read from the service, not from a page** | ↺ | **T3 changes this number**: the maximum is **386,600**, not the 335,000 the previous build normalised against. The bake in §5 step D must re-read it |
| **AADT stations de-duplicated on (`RTE`, `PM`)** — a "stations near this site" count is not doubled | ✅ | Exactly 2× at all five demonstration sites (30→15 · 32→16 · 20→10 · 26→13 · 18→9), and T4 shows `DESCRIPTION` is not a key either |
| **No visit column is bound, charted, exported or scored** | ✅ | The allow-list is structural, and nothing leaked on the wire when the register was queried |
| The **register's 2020-05-06 vintage is on the face of the application**, not only on its visit columns | ⛏ | T9 is new in this pass. It belongs in the persistent notice, the competitor popup and every export |
| Every selection and join on the register binds **`OBJECTID_1`** | ⛏ | T8 is new in this pass and must be asserted in the build |
| Tracts are **areally apportioned**, and the packet says *"apportioned"* | ✅ | 17 of 34 tracts partial at one candidate; counting them whole overstates demand by **+35.1 %** (42,689 → 57,661 households) |
| The demand spine is **keyless and joins 1:1** | ⛏ | T16 · T20 — assert 9,129 = 9,129 with zero orphans as a **build gate**, and assert the bracket sum on every row |
| **Sentinels and zero denominators are handled** | ⛏ | T17 · T18 — the count table needs no sentinel filter, the median table needs one for 266 tracts, and 83 zero-household tracts render *not covered* |
| A site in unincorporated territory renders **"unincorporated — county jurisdiction"**, never a gap | ✅ | The demonstration slate spans both cases naturally, in one county |
| Every source's **vintage** is printed beside its number, and *"count year unknown"* where the truck join fails | ⚠ | Implemented and rendered; the join is opportunistic and is not yet asserted |
| The application **never prints a leakage or surplus figure, a sales forecast, an opinion of value or a determination** | ✅ | Asserted in the demonstration's own suite; the scope line ships in the splash, the persistent notice and the packet |
| **Coverage is stated per layer**, and the transit counts are re-read rather than hard-coded | ⛏ | T14 — the counts moved +481 / −550 in five weeks with no vintage field to explain it |

### 6.3 The application shell — theme, chrome, accessibility, boundaries

| Check | State | Evidence |
|---|---|---|
| **Basemaps are keyless, verified behaviourally** | ↺ | **T24 supersedes the previous gallery.** The demonstration shipped raster presets that answer HTTP 200 with a placeholder; the build ships the OpenFreeMap GL styles, and the check is *two different tiles must differ*, *probe the style as a style*, and *look at one tile* |
| **Every informational state clears 4.5:1 in both modes** | ✅ | T26 — measured, worst case 5.08:1; borders are non-informational by construction |
| **The map is half the screen on every page** | ✅ | One shared rule across the three pages; the slate holds a hard floor so the map yields rather than squeezing the protagonist out |
| Panes are resizable and a drag can never squeeze the protagonist out | ✅ | Every pane declares its own minimum; the clamp reads each sibling's declared minimum rather than a hard-coded constant |
| Zoom, layers and basemap read as **one control family** | ⛏ | The build uses the **house chrome cluster**, which already gives one glyph treatment and carries the *Follow the theme* row the basemap pairing depends on |
| Launches dark with no light flash; light is the print and counter mode | ✅ | The mode is set on the document rather than applied by script, and the dark basemap is both the default and the fallback |
| **The application ships one language, LTR** | ↺ | The demonstration shipped English and was made RTL-ready. **This pass rules English only**: the RTL readiness is retired, no language switcher, locale table or bilingual alias may be added, and the capability sweep records the decision (§2.7) |
| ≥3 `connections` fire on first render (this design ships **17**), and ten widgets link with none | ⛏ | Applies to the `<StrataApp>` build of §5 |
| `responsive.small` collapses every side-by-side row; the slate is legible as the phone page | ⚠ | Breakpoints written; not browser-verified — there is no browser automation in this environment |
| **No write path anywhere** | ↺ | The previous design carried a committee-decision write behind a backend assertion. **This pass removes it**: the application is analytics only and runs identically on a read-only and a writable backend because it never writes to either |
| The parking chip reads *"relief likely — confirm with the jurisdiction"*, shows the peak-hour frequency as its reason, and is **never a green tick** | ⚠ | Logic and copy verified; **no demonstration site currently falls inside a mapped transit area**, so the positive branch is untested against live data |
| The committee packet exports with the slate, the decomposition, the flip margins and the evidence; the batch atlas paginates | ⚠ | The packet renders and prints; **no batch atlas in the demonstration** |

**On par or better.** This matches the incumbent's documented suitability workflow — weighted criteria
including household income and traffic count, renormalised to 100, exactly as that vendor documents it — on
**open, keyless data that can be deployed inside a customer's own network**, and it adds the thing none of
the platforms in §1.0c ships: **the sensitivity of the ranking to the buyer's own assumptions**, decomposed
per criterion and solved per adjacent pair, with the trade-area band flip-tested against a published range.
It also reaches the buyer the incumbents price out — a two-person real-estate team with no analyst and no
subscription.

**Honest gap, unchanged and stated on screen.** No sales forecast. No calibrated gravity model and no
cannibalisation study. No leakage, surplus or retail-gap figure. No observed foot traffic. No statewide
parcel attributes, and therefore no site acreage outside four named counties. No consumer-segmentation
product. No opinion of value.

## 7. Harvest — gaps to log against the library

Each gap below is a real limit this build hit. The traps go to `strata/docs/troubleshooting.md` in the
section named; the widget and operation requests go to the core backlog.

**Traps to add to `strata/docs/troubleshooting.md`**

| # | Gap | Section |
|---|---|---|
| G1 | **A published "true maximum" that was itself read off a page.** The record for a String-typed numeric column carried a corrected maximum that was still wrong by 51,600, because it was read from a sample rather than from a server-side `CAST` ordering (T3). The general rule — *when you correct a lexicographic sort, correct it with an ordered query, not with an eyeball over one page* — belongs beside the existing String-typed-numeric entry | §3 Field semantics |
| G2 | **A keyless bulk host with no CORS header at all.** A source can be open, reachable and completely unusable from a browser. The check is a probe **with an `Origin` header**, and the design consequence is a build-time bake rather than a live bind (T19) | §5 Services and hosts |
| G3 | **A count table and a median table of the same subject have different sentinel behaviour.** One carried zero sentinels across a whole state; the other carried 266 affected tracts. Choosing the count table is a *design* decision that removes a whole class of filtering bug (T17), and 83 zero-denominator rows are the residue that still needs handling (T18) | §3 Field semantics |
| G4 | **The differ test does not catch every gated host.** Two different tiles that differ in bytes can still both be watermarked. The entry already warns about this; this pass adds the literal evidence — the same host passes a host check, a `!key=` check, a `naturalWidth` check **and** a two-tile differ test, and is caught only by looking (T24). It also adds the converse: a host that fails the differ test to a bare client serves real tiles once probed with a browser user agent and a referer | §5 Services and hosts |
| G5 | **A layer with no declared object id at all.** `objectIdField` is `null`, not merely different from `OBJECTID` — bind read-only and key on a natural identifier (T20). Pair it with the decoy case, where a column literally named `OBJECTID` exists and holds unrelated values (T8) | §1 Identity |
| G6 | **A modelled planning layer that moves without a vintage field.** Counts changed by +481 and −550 in five weeks with nothing on the layer to explain it. Any recipe that hard-codes such a count is already wrong: re-count at build and print the count (T14) | §2 Counting and paging |

**Core requests**

| # | Request | Why |
|---|---|---|
| G7 | A **`decision-slate`** widget — a ranked list whose rows decompose into weighted contributions with a margin between adjacent ranks. **This design's harvest candidate.** It generalises far beyond retail: vendor scoring, grant ranking, project prioritisation, mitigation selection | §2.9 |
| G8 | A **`flip-meter`** / sensitivity-solver widget — the reusable *"how stable is this ranking"* primitive, and the one number no benchmark ships | §2.9 |
| G9 | A **`normalize` analysis operation** (min-max / z-score over a feature set) — the missing prerequisite for every weighted overlay, currently re-implemented per recipe | §5 step D |
| G10 | An **areal-apportionment operation**, `apportion(polygons, band, field)` — currently assembled from `overlay` + `aggregate` and re-invented in every recipe that touches a catchment, and the one operation whose absence produced a **+35.1 %** error when skipped | §5 step D |
| G11 | A **typed-field coercion helper** for String-typed numeric columns, with an explicit missing state — because the honest failure here is not the cast but the blank string that a naive cast turns into a legitimate-looking zero (T6) | §4 T6 |
| G12 | A **vintage / provenance popup element** — value, source and as-of rendered consistently — so *"every number carries its source and its vintage"* stops being a per-recipe discipline | §2.6 · §3 |
| G13 | A **primary-sized control with a shipped `buttonClick` emitter.** The committee packet is the application's most important single action and it currently reaches the bus only through the data-action menu; the header carries a labelled `placeholder` until the emitter lands | §2.4 · §2.5 |

**Bigger asks, blocked on data rather than code:** a gravity/Huff operation (blocked on an attractiveness
input, not on code — a calibrated model needs observed patronage, and none is open in California), and
spend-potential variables, which are the licensed layer this design most conspicuously lacks and works
around with a measured count instead.

## 8. Sources

**Market and competitive landscape** *(pages read 2026-09-02 unless noted)*
- Incumbent suitability analysis — [Perform a suitability analysis (Business Analyst web help)](https://doc.arcgis.com/en/business-analyst/web/suitability-analysis.htm) ·
  [How suitability analysis works (Pro tool reference)](https://doc.esri.com/en/arcgis-pro/latest/tool-reference/business-analyst/understanding-suitability-analysis.html) ·
  [What's New in ArcGIS Business Analyst Web App, June 2026](https://www.esri.com/arcgis-blog/products/bus-analyst/announcements/whats-new-in-arcgis-business-analyst-web-app-june-2026) ·
  [Retail site suitability and selection](https://www.esri.com/en-us/industries/retail/strategies/site-suitability)
- The retired leakage/surplus product — [Discover Retail Opportunities with Retail MarketPlace Data](https://www.esri.com/news/arcwatch/0809/retail-marketplace-data.html) ·
  [Retail MarketPlace Profile — sample report](https://www.scacog.org/files/files/Esri%20Business%20Analyst%20Sample%20Reports/Retail%20MarketPlace%20Profile.pdf)
- Comparison and new entrants — [Retail Analytics Platform Comparison 2026 (GrowthFactor)](https://www.growthfactor.ai/resources/blog/retail-analytics-platform-complete-guide) ·
  [Retail site selection software: compare top AI platforms (GrowthFactor)](https://www.growthfactor.ai/resources/blog/retail-site-selection-software) ·
  [7 Placer.ai alternatives (GrowthFactor)](https://www.growthfactor.ai/resources/blog/placer-ai-alternatives) ·
  [Retail site selection software — what to look for (PassBy)](https://passby.com/blog/retail-site-selection-software/) ·
  [Best site selection software for retail expansion (Geod)](https://www.geod.app/resources/best-site-selection-software-retail-expansion) ·
  [Best retail site selection software (MapZot.AI)](https://www.mapzot.ai/resources/blog/retail-site-selection-software/)

**Method — the standard the product is argued in**
- Triantaphyllou and Sánchez, *"A sensitivity analysis approach for some deterministic multi-criteria
  decision-making methods"*, **Decision Sciences 28(1), 151–185, 1997**
- Jaini and Utyuzhnikov, *"Critical Criterion Analysis for Multi-criteria Decision Making"*, **International
  Journal of Applied Physics and Mathematics 6(3), 129–137, 2016**, doi:10.17706/ijapm.2016.6.3.129-137 —
  *"The smallest change in the preferences value that affects the current ranking may determine the critical
  criterion."*
- Trade-area delineation and what the choice costs — [How trade-area definition drives feasibility conclusions: five delineation methods](https://www.mmcginvest.com/post/how-trade-area-definition-drives-feasibility-conclusions-five-delineation-methods-and-when-each-dis) ·
  [Huff model: probabilistic retail trade areas](https://mapular.com/glossary/huff-model) ·
  [Huff gravity model (GIS Geography)](https://gisgeography.com/huff-gravity-model/) ·
  [Calibrating the dynamic Huff model for business analysis (University of Wisconsin)](https://geography.wisc.edu/wp-content/uploads/sites/28/2022/05/2020_TGIS_DynamicHuffModel.pdf) ·
  [Validating gravity-based market share models using large-scale transactional data](https://arxiv.org/pdf/1902.03488) ·
  [Retail leakage analyses should be treated with great caution (N. David Milder)](https://www.ndavidmilder.com/2016/09/retail-leakage-analyses-should-be-treated-with-great-caution-by-analysts-and-end-users-2-some-serious-data-issues)

**Classification standard — the trade-area default per centre type**
- [ICSC *U.S. Shopping-Center Classification and Characteristics*, January 2017](https://www.icsc.com/uploads/t07-subpage/US-Shopping-Center-Definition-Standard.pdf) ·
  [ICSC Dictionary of Shopping Center Terms, 4th ed.](https://www.icsc.com/news-and-views/newsstand/icscs-dictionary-of-shopping-center-terms-fourth-edition) ·
  [Shopping center classifications: challenges and opportunities (deLisle)](https://jrdelisle.com/research/NewSCDef_V23_WP1.pdf)

**California statute and policy — the parking gate and the corridor**
- [California Lawyers Association analysis of the parking statute](https://calawyers.org/real-property-law/california-assembly-bill-2097-eliminating-parking-minimums-for-new-developments-near-major-transit-stops/) ·
  [Cox Castle — overriding local parking requirements near transit](https://www.coxcastle.com/publication-california-legislature-overrides-local-parking-requirements-for-development-projects-within-one-half-mile-of-public-transit) ·
  [Los Angeles City Planning — AB 2097](https://planning.lacity.gov/project-review/assembly-bill-2097) ·
  [HCD technical assistance memo](https://www.hcd.ca.gov/sites/default/files/docs/policy-and-research/ab-2097-ta.pdf)
- The by-right housing pathway on commercial land — [SB 6 bill text](https://leginfo.legislature.ca.gov/faces/billTextClient.xhtml?bill_id=202120220SB6) ·
  [HCD — Middle Class Housing Act (SB 6)](https://www.hcd.ca.gov/sites/default/files/docs/planning-and-community/middle-class-housing-act-sb-6.pdf) ·
  [Holland & Knight — pathways for residential development on commercially zoned land](https://www.hklaw.com/en/insights/publications/2022/09/california-legislature-creates-pathways-for-residential-development) ·
  [Venable — AB 2011 and SB 6 take effect](https://www.venable.com/insights/publications/2023/07/ab-2011-and-sb-6-take-effect-in-effort-to-boost) ·
  [Terner Center — AB 2011 and commercial zones](https://ternercenter.berkeley.edu/research-and-policy/ab-2011-commercial-zones/) ·
  [UrbanFootprint — can commercial corridors solve California's housing crisis?](https://urbanfootprint.com/blog/policy/ab2011-analysis/)

**Data — every endpoint bound or rejected, with its probe in §4**
- Household demand and spending power — ACS 5-year summary file, table `B19001`:
  `https://www2.census.gov/programs-surveys/acs/summary_file/2023/table-based-SF/data/5YRData/acsdt5y2023-b19001.dat`
  (T16 · T17 · T18 · T19); variable labels `https://api.census.gov/data/2023/acs/acs5/variables.json` (T15)
- Demand geometry — Census TIGERweb `.../TIGERweb/Tracts_Blocks/MapServer/0` (T20)
- Population denominator — FEMA National Risk Index census tracts, ArcGIS Online republish (T22)
- Traffic — Caltrans `.../CHhighway/Traffic_AADT/FeatureServer/0` (T1–T6) and
  `.../CHhighway/Truck_Volumes_AADT/FeatureServer/0` (T7)
- Competitive set — the California points-of-interest register, `.../Retail/FeatureServer/0` (T8 · T9 · T10);
  anchor cross-check `.../Big_Box_Grocery_Stores/FeatureServer/0` (T11)
- Transit access — Caltrans `.../CHrailroad/CA_HQ_Transit_Areas` and `.../CA_HQ_Transit_Stops` (T14)
- Jurisdiction — CAL FIRE `.../California_Incorporated_City_Boundaries/FeatureServer/0` (T13)
- Badged overlay — Esri-enriched California tracts `.../CA_CensusTracts_2023/FeatureServer/0` (T21)
- Rejected — statewide parcels `.../Boundaries/UCD_Parcels/MapServer/0` (T12) · Caltrans
  `.../CHrailroad/Major_Traffic_Generators` (T23) · the ACS query API (T15) · community routing endpoints
  (T25) · Maryland incentive and business services (T27)
- Basemaps — the standard `@strata/map-controls` catalog; this app's pair is VersaTiles `https://tiles.versatiles.org/assets/styles/gray-dark/style.json` and `/gray/style.json` (T24; OpenFreeMap, the original pair, is removed and deny-listed)

**Internal** — `recipes/COMPONENT-MANIFEST.md` (§4 the connections matrix · §6 the theme model · §10 the
freestyle charter) · `recipes/README.md` (recipe anatomy — the contract) · `strata/docs/guide/app-design.md` ·
`strata/docs/how-to/find-and-verify-data.md` §2 (the seven-step probe) · `strata/docs/troubleshooting.md` ·
`strata/docs/reference/human-language.md` · `.private/data_sources/data_sources_ca.md` ·
`.private/data_sources/data_sources_national.md`

**Attribution, as it appears in the footer and in every export.** California Governor's Office of Emergency
Services · CAL FIRE · California Department of Transportation · US Census Bureau · FEMA · OpenStreetMap
contributors and VersaTiles — each with *"no warranty; screening use only."*

---

## Modernization (parity release)

> The parity features this design uses, in one place. The full reasoning, including every capability
> **refused** and why, is the capability sweep in §2.7 — this section is the short list, not a second
> specification.

- **Source linking is the architecture, not a garnish.** One `score` output feeds the slate, the
  decomposition bars, four indicators, the evidence table and the estate table through
  `dataSource.fromWidget` — **eight widgets, zero connections** — and two more bind the competitor layer by
  `layerId`, so the category filter reaches them through the store for free. **Ten of the application's
  widgets are alive with no wiring at all**, and no widget on screen can be showing a stale weighting.
- **Layout nodes:** `splitter` (rail | slate | map — the reader decides how much argument and how much map),
  `panel` (the assumption rail, dock-left, becoming a dock-bottom sheet on phones), `views` + `mapState`
  (the estate page's three verbs), `section` `mode:"fixed"` (the map box), and a header `placeholder`
  marking the one primary control the shipped emitter set cannot yet drive. **No `window`** — the packet is
  an export, because its opener is not a shipped emitter.
- **Data-source kinds:** **`FileDataSource`** is load-bearing here in a way it is not in any sibling — the
  candidate slate and the existing estate are *both* user uploads, so the application's subject arrives
  through it. `RestDataSource` for the baked demand table, served inside the perimeter. **No
  `StreamDataSource`** — a trade area's demography does not tick.
- **Motion:** `fly` + `stagger` on the slate rows, so a re-rank **reads as a re-order rather than a
  repaint** — the one place motion carries meaning; `fade` on the flip chips; nothing on the map container;
  and `autoPlay` specifically refused, because a slate that re-ranked itself would look like a
  recommendation arriving on its own.
- **Theme:** one structured `ThemeSpec` with eight semantic roles carrying robust / fragile / failed,
  **contrast measured in both modes** (§2.6, §4 T26), and `theme.basemap` pinning a keyless OpenStreetMap
  vector pair that follows the mode with no wiring.
- **English only.** No `@strata/i18n`, no `lang-switch`, no Arabic locale, no RTL mirroring, no bilingual
  aliases or labels. LTR throughout.
- **No writes.** Analytics only, so the application runs identically on a read-only server and on a writable
  one because it never writes to either. The committee's decision is recorded outside it.
