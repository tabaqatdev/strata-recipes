# Renewables Siting & Yield — recipe

> **State: Built** (EN.22, 2026-11-12: offline 1346/0 · live 114/0 · browser 285/0 incl. conformance 25/0 = 1,745; check-drift OK 1.0.4; shots looked at). EN.25 (2026-11-12): the Draft site screen's print now carries the CPUC chip's cycle note ("2027-28 proposed") from the same `cycleText()` as the screen chip, chip and Sources line — offline 1362/0 · live 114/0. Researched: §1 written 2026-11-11; §2–§8 written 2026-11-11, part EN.18, every cited source
> re-probed 12:17–12:29Z. Third app of the Energy sector. Market: **US-California**. Template:
> **`triage-console`** (table-first). English only. Read-only. The solar-resource lane ships **off** (atlas
> terms, §2 (a)); the user rules whether to add a dated extract.

## 1. Study

### 1.0 The question the buyer asks

**The buyer.** A utility-scale solar (and, second, onshore wind) developer's **origination or land team**,
and the independent power producer that buys its early-stage projects. They choose which ground to option
and which projects to carry into the next transmission-level interconnection cycle. Every option payment,
every survey and every interconnection deposit is money spent before anyone knows whether the State's own
plans will put transmission near the site.

**The question (one sentence):**

> *"For each candidate site on our shortlist, how strong is the solar (or wind) resource, does the State's
> current planning screen count the ground as lower-implication land, higher-implication land or excluded
> land, how far is it in a straight line from transmission and from the substations the CPUC's current
> portfolio mapped new solar to — how many MW, at which published alignment levels — and which sites have
> none of that within the distances the State itself uses?"*

**The decision it drives.** Which sites the land team options or keeps this cycle, and which it drops
before money is spent. The output is a local shortlist with a keep/drop mark per site and a **draft site
screen** per site, which goes into the developer's own pipeline tracker and land committee pack.

**Why the State's screen and the State's busbar list, and not a private score.** In California the CPUC's
integrated resource plan produces a portfolio of new resources each year. CPUC staff then **map that
portfolio to substations** ("busbar mapping") and send it to the CAISO as the basis of its transmission
plan. The CEC's land-use screens are the land half of that mapping: CEC staff measure, around every candidate
substation, how much of the resource potential is lower- or higher-implication land, and CPUC staff grade
each mapped substation against published thresholds. A developer whose sites sit inside the land the State
counts, and near the substations the State mapped MW to, is building where the State is planning to build
transmission. A developer outside it is betting against the plan. The public record publishes all the parts
of this, but in three different places (a feature service, a methodology PDF and two spreadsheets) and never
per site.

### 1.1 Sibling collisions — what this app is not

These are the neighbouring apps in this product line, described by their device. Each one forbids something
here.

- **The distributed-generation siting app in this sector** reads the utilities' published **distribution**
  hosting capacity, segment by segment, on a brushable chart rail. That is the DER-scale question (a few MW
  on a feeder). This app takes the **transmission-scale** question (tens to hundreds of MW at a substation).
  It must never show distribution ICA, never draw a capacity histogram rail and never use that app's
  chart-board layout. A site list here may name the nearest substation, but it never names a feeder.
- **The corridor app in this sector** compares two dated vintages of buildings beside a pipeline with a
  swipe divider. This app compares nothing over time and has no swipe.
- **The parked pipeline evidence app** navigates a single line by a milepost ruler with stacked evidence
  lanes. This app has no linear axis and no milepost.
- **The real-estate land screening app** has the user sketch one footprint and collects constraint findings
  in a tray, each with a clearability state and a cost to clear. This app **does not judge clearability or
  cost**. It reports the State's planning screen and the State's busbar list as published, for a list of
  sites at once, in a table.
- **The real-estate site selection app** ranks sites on a slate with a flip margin. This app **does not rank
  or score sites**. The table can be sorted by any published column, but there is no composite score and no
  "best site".
- **The utilities network operations app** works on a voltage rail of live network status. This app shows
  static transmission geometry with its vintage, never a live state.
- **The mining compliance app** eliminates candidates through a cascade of stages. This app eliminates
  nothing. A site in excluded land stays in the table with its state.

### 1.2 The rules that decide it (read 2026-11-11)

**CPUC Energy Division, *Methodology for Resource-to-Busbar Mapping for the Annual TPP*, September 2025
(REV-2025-09-30, 41 pp).** Read in full text. The parts that bind this app:

- **The CEC's role (Step 3B):** "CEC staff will utilize their land use screens and additional screening
  datasets … to identify the potential environmental and land use implications of the portfolio's renewable
  resources." and "CEC staff will apply the land-use and environmental screens to the resource potential
  estimates within the established radii for the candidate substations."
- **The density assumption:** "Staff use a 40 acres/MW assumption for onshore wind resources and use a 10
  acres/MW assumption for utility-scale solar." The app quotes it. It never applies it to a site to claim a
  site's MW.
- **Distance to the interconnection point (§8, solar):** Level 1 ≤ 5 mi · Level 2 ≤ 10 mi (≤ 15 mi for
  projects ≥ 400 MW) · Level 3 ≤ 15 mi (20) · Level 4 ≤ 20 mi (30) · Level 5 > 20 mi (> 30). **Wind and
  geothermal:** Level 1 ≤ 10 mi · Level 2 ≤ 15 mi (20 for ≥ 200 MW) · Level 3 ≤ 15 mi (20) · Level 4 ≤ 30 mi ·
  Level 5 > 30 mi. These bands are the app's distance rings, labelled as the CPUC's bands for **mapped
  resources at a substation**. They are not a rating of a developer's site, and the app never prints "Level 1"
  against a site.
- **CEC Core Land-Use Screen (§8):** Level 1 < 20 % of the lower-implications area used · Level 2 < 50 % ·
  Level 3 < 80 % · Level 4 < 10 % of the higher-implications area · Level 5 > 10 % of it. These are levels for
  a **mapped portfolio at a substation**. The app shows the published level per substation and never
  computes one.
- **Other published criteria:** system transmission capability (FCDS / EODS, before and after upgrades),
  interconnection voltage, parcelization, cropland index, critically overdrafted groundwater basin, fire
  threat, environmental factors (ACE connectivity, biodiversity, irreplaceability, intactness, wetlands) and
  community factors. All of them are published per substation in the dashboard (§1.3, finding 6).

**CEC, *2023 Land-Use Screens for Electric System Planning* (product page, read 2026-11-11).** The screens
"should not be used, on their own, to guide siting of generation projects nor assess project-level impacts."
The page gives "Data Last Updated: July 18, 2023" and "updated biannually". This sentence is the app's honest
limit. The app shows the screen as **the State's planning screen**, beside the site, and says on screen and
in every export that it is not a siting determination or an impact assessment.

**CPUC, *Assumptions for the 2026-2027 TPP* (page read 2026-11-11).** The current cycle's record: the
methodology (2025-09-30), the land-use and environmental screens data (initial 2025-11-05, updated
2025-12-10 "corrects errata, adds some missing substations, and removes existing project footprints"), the
final resource-to-busbar mapping report (2026-02-25), the decision transmitting the portfolios to the CAISO
(2026-02-26) and the final dashboards (2026-02-24). The 2027-2028 cycle has started (a webinar on
methodology updates on 2026-06-16), so the app's vintage chip must show the **cycle** as well as the dates.

**Named, not read (carried to §2 as named only):** CAISO interconnection process (cluster study, TPD
allocation), FERC Order 2023, the CEC land-use screens Commission report (2023; the PDF behind the product
page), the Global Solar Atlas and Global Wind Atlas methodology notes.

### 1.3 Findings, measured (2026-11-11, 11:45–12:05Z)

1. **The State's screen is public, keyless and current.** The CEC publishes the 2026-2027 busbar-cycle solar
   and wind technical resource potential maps as public hosted feature services (edited 2026-08-10), with the
   draft 2026-27 base exclusions (2025-11-12), the critical habitat screen (2025-09-18), the intactness screen
   (2025-10-10) and the existing-projects mask (2025-11-12). Each map is **one statewide polygon**.
2. **The geometry cannot be fetched live, but the per-site answer can.** A geometry query for a 0.3° box
   returns **HTTP 504** with quantization and with generalisation. A count-only query with the site polygon
   answers in **0.7–16 s**. With *Intersects* and *Within* together, each site gets one of three answers:
   **whole · part · none**. This is the honest per-site grain. Acreage per site needs a build-time extract (the
   bulk export finished for the basemap layer during the probe and was still generating for the Core layer).
3. **The publisher's own web map labels the two solar layers the wrong way round.** The CEC "Supporting Land
   Use Datasets for Busbar Mapping" web map titles layer 1 "Total Resource Potential" and layer 0 "Lower
   Implication Land". The layer names say the opposite. A nesting test settles it: no area was found inside
   layer 1 and outside layer 0, and areas inside layer 0 and outside layer 1 exist (site A is wholly inside 0
   and outside 1, and is not base-excluded). So **layer 0 = resource potential basemap, layer 1 = lower-
   implication land**: the layer names are right and the web map is wrong. The app binds by the nesting test,
   not by a title, and the test is in the live suite. (Layer 1's larger acreage comes from its wider
   out-of-state extent.)
4. **Parallel queries fail.** Twelve parallel count-only queries returned no count about 40 % of the time.
   Serial calls answered. The app queries one at a time with a retry, and an unanswered query renders as
   *not answered*, never as *none*.
5. **The resource number is one keyless call, with a terms gap.** The Global Solar Atlas point endpoint
   answers keyless with `Access-Control-Allow-Origin: *`, gives different values at three places (PVOUT
   1,749.6 – 1,934.7 kWh/kWp) and states its own version and date (2.2.68, updated 2026-04-01). But it is the
   atlas site's **internal** API: no API documentation or API terms were found, and the data licence (CC BY
   4.0) carries "mandatory and binding" additions in terms that could not be read (the page is rendered in the
   browser). **Open question for §2.** The Global Wind Atlas has no point API that answers. Its US 100 m wind
   speed is a 751 MB BigTIFF **without CORS**, so wind resource is a build-time extract or nothing, and this
   machine has no raster tooling.
6. **The State's busbar list is published, with its grades, but not located.** The CPUC final dashboard for
   the 2026-27 base case (2026-02-24) maps **47,344.9 MW of 2036 solar to 99 substation × voltage rows (87
   names)** and publishes each row's alignment level for every criterion. The CPUC land-use workbook
   (2025-12-10) gives the CEC's acres of basemap and lower-implication land within 5, 10, 15 and 20 mi of
   about 596 substations. **Neither workbook has coordinates.** The substation locations the CEC used are not
   public. Matching names to the public OpenStreetMap substation extract locates **31 of the 87 names
   (16,359.5 MW, 34.6 %)** under the strict unique-name rule (a first, looser read found 36; EN.19, T7). Every proposed new substation and names such as Arco, Bakersfield, Cielo Azul and
   Hoodoo Wash stay unlocated. So a busbar is either *located by name (OSM)* or *named by the CPUC, not
   located*, and the second state is drawn as a list entry, never as a guessed point.
7. **Existing large-scale solar is public and dated.** USGS/LBNL's large-scale PV database lists 893
   California facilities, 22,881.3 MWac, newest 2025 (layer edited 2026-09-13). Its object ID field is
   lower-case `objectid`, and its map service twin is gated (499 *Token Required*) while the hosted feature
   service is open. The US wind turbine database lists 4,947 California turbines.
8. **The demo shortlist (five 1,300-acre boxes, measured live):**

   | Site | Basemap | Lower-implication | PVOUT kWh/kWp | Nearest operational ≥ 220 kV line | Located busbar with 2036 solar (straight line) |
   |---|---|---|---|---|---|
   | A · west Fresno County | whole | **none** | 1,828.5 | **647 m**, PG&E 500 kV | Gates 5.9 mi — 873.5 MW |
   | B · Antelope Valley | part | part | 2,020.7 | 794 m, SCE 220 kV | Whirlwind 7.8 mi — 2,705 MW |
   | C · Imperial Valley | part | part | 1,934.7 | 720 m, IID 230 kV | Imperial Valley 11.2 mi — 1,057 MW |
   | D · Carrizo / Cuyama edge | part | **none** | 1,903.9 | 2,598 m, PG&E 500 kV | **none located ≤ 20 mi** |
   | E · Mojave | part | part | 2,012.5 | 4,958 m, LADWP 500 kV | Kramer 19.6 mi — 274 MW |

   **No site has a located busbar within 5 mi.** For Gates, the CPUC publishes Core Screen level 2 and system
   transmission FCDS **level 5 before upgrades (2 with the upgrade)**. The CEC counts 21,960 acres of
   lower-implication land within 10 mi of Gates (13.4 % of 164,348 acres of basemap).

### 1.4 Evidence states per lane (SR-3)

| Lane | Published and shown | Evaluated, none found | Not public (held by …) | Never evaluated |
|---|---|---|---|---|
| CEC basemap / lower-implication / base exclusions (per site) | *whole* or *part* | *none* (the screen covers California and the site is outside the polygon) | — | outside the screen's extent (e.g. offshore, Mexico) |
| Unanswered query | — | — | — | *not answered* (timeout or error), never drawn as *none* |
| Busbar MW + alignment levels | located by name, MW and levels from the dashboard | substation in the dashboard with 0 MW mapped | *named by the CPUC, not located* — the CEC's substation locations are not public | — |
| CEC acres around a substation | acres at 5/10/15/20 mi | 0 acres | — | substation not in the land-use workbook |
| Solar resource | PVOUT / GHI with the atlas's version and date | — | — | no value at the point |
| Wind resource | build-time extract (if built) | — | — | *not available in this app* — the atlas publishes no browser-readable point value |
| Transmission lines | CEC lines with kV, owner, status and edit date | none within the search box | CEII-protected detail is not in the public layer (named) | — |
| Existing PV / wind | USPVDB / USWTDB records with year and image date | none within 5 km | — | — |

### 1.5 Reference solutions

Pages read on 2026-11-11. Each one was checked against the same question: **does it show the State's own
planning screen and the CPUC's busbar list, as published, per site, with the vintage?**

| Product (page read) | What it says it answers (quoted) | State screen / busbar list? | Data vintage shown? | Grid number |
|---|---|---|---|---|
| Paces (home page) | "Catch grid, environmental, and permitting risks before investing time and resources." | not found | no | none on the page |
| Transect (home page) | "Transect helps developers identify and assess the best project sites" | not found | no ("accurate real-time data", in a testimonial) | none |
| LandGate (ATC data page) | "Quickly determine injection capacity with automated engineering reports" · "Fully mapped bus locations connected to substations." | not found | no (a forecast range "2026 through 2033") | its **own modelled** injection / transfer capacity |
| Interconnection.fyi (home page) | "Tracking 44,722 interconnection queue requests from 1995 to 2026" | not found | "Data last updated today", with no date | queue totals |
| NREL reV (GitHub README) | "estimates energy technical potential (capacity and generation), system cost, and supply curves" | not found | no data vintage | its own modelled supply curves and transmission cost |
| Esri renewables planning page | "ArcGIS is authoritative technology for resource assessment and site planning." | not found; California not named | no | none |

**Unreachable and not cited:** Enverus power and renewables pages (HTTP 403 on every page tried) and
GridStatus (403). nrel.gov did not resolve from this machine. **Read but not a comparator:** Anza (equipment
pricing and procurement data, not site screening).

**What none of them shows.** None names the CPUC busbar mapping, the IRP/TPP portfolio or the CEC land-use
screens. None dates its resource or grid data to a planning cycle. The grid figures on offer are the vendor's
own modelled capacity or queue totals. None shows the MW that the State itself mapped to a substation, or the
State's published grade for that substation, next to a site. That gap is §1.6.

### 1.6 Our edge — the new number

> **"Of your five sites, three sit partly on land the State's 2026-27 screen counts as lower-implication;
> two sit on none of it. Site A is 647 m from a 500 kV line with PVOUT 1,828 kWh/kWp — the best grid access
> on your list — on ground the State's screen does not count, 5.9 mi from a substation where the CPUC mapped
> 873.5 MW of solar and graded transmission level 5 before upgrades. No site has a located busbar within the
> CPUC's 5-mile band."**

That sentence is three published records joined per site, each with its vintage: the CEC screen (2026-27
cycle, layer edits 2026-08-10), the CPUC busbar decision (dashboard 2026-02-24) and the resource atlas
(2026-04-01). None of them answers it alone. The CEC says its screen must not be used **on its own** to site
a project, and this app does not do that. It puts the screen beside the resource, the grid and the State's own
busbar list, and labels each one. The draft per site carries the same rows and leaves every project-level item
(land title, survey, impact study, interconnection study) as *ask the authority*.

### 1.7 Standards and how each binds

| Standard | How the app uses it |
|---|---|
| CPUC busbar mapping methodology (2025-09-30), §8 distance bands | The distance rings (5/10/15/20 mi solar; 10/15/30 mi wind) around located busbars, captioned *"CPUC bands for mapped resources at a substation — not a rating of your site"* |
| CPUC busbar methodology, §8 Core Screen thresholds, and the other criteria | Shown **as published per substation** from the dashboard (levels 1–5), never computed (SR-6) |
| CPUC 2026-27 TPP decision + final dashboard (2026-02-24/26) | The busbar list (MW per substation, 2036 and 2041) and its vintage chip: *"CPUC 2026-27 TPP base case · dashboard 2026-02-24 · annual cycle"* |
| CEC land-use screens (2026-27 busbar cycle) | The per-site *whole · part · none* lanes and the CEC acres around a busbar; the CEC's "not on their own to guide siting" sentence is quoted on screen |
| Global Solar Atlas (World Bank / Solargis) | Measured in §4.4; **not bound** — its terms forbid automatic access to the atlas app (§2 (a)); a dated CC BY extract is the user's option |
| CAISO interconnection process · FERC Order 2023 | Named only |

### 1.8 Honest scope

- **Never the system of record.** Not a CPUC or CEC determination, not a siting decision, not an
  environmental or project-level impact assessment, not an interconnection request, study, queue position or
  deliverability allocation, not a land title or survey, and not a yield or energy-production estimate (PVOUT
  is the atlas's long-term specific yield per kWp, shown as published). No resource, power-flow or
  production simulation. This line is on screen and in every export.
- **"Yield" means the published specific yield only.** The app never multiplies PVOUT by a site's MW, and it
  never turns acres into MW for a site (the CPUC's 10 acres/MW is quoted, never applied).
- **Write rule:** no shared write. The shortlist, project type per site, keep/drop marks and notes are
  **local — not shared**, exported as CSV + PDF + GeoJSON of the user's own sites. The question needs no shared
  writes, so no reshape is needed. No write-back is documented.
- **No seeded state.** The presenter draws or imports the demo sites live. The busbar list and the screen are
  published records, not generated state.
- **Distance** is straight-line and geodesic, measured on the published geometry (CEC lines; OSM substation
  points). A busbar located by name carries the label *"located by name in OpenStreetMap — not the CPUC's
  location"*.
- **Restricted data stays restricted (SR-7).** The CEC's substation locations are not public and the app does
  not reconstruct them. Unlocated busbars are listed, not placed.
- **Market:** US-California, because the State publishes the screen, the busbar list and its grades
  keyless. The market is where the data is verifiable, not necessarily where the buyer is.
- **English only.** No second-language audience was found for this question. i18n / bilingual is
  deliberately not used, as an English-only product decision.

### 1.9 Template ruling and data plan

- **Template: `triage-console`** (table-first). The unit of work is a **list of sites against many published
  lanes**, and the land team reads it as a table. Silhouette: the map in the upper part (sites, screen
  overlays, CEC lines, located busbars with the CPUC rings), a detail panel at the right (the selected site's
  lanes with citations, or the selected busbar's published levels and CEC acres), and a **big table** below
  (one row per site, one column per lane, each cell in its evidence state). It differs from the sector's
  chart-board (chart rail) and compare-swipe (split divider). It was set aside for this sector at allocation
  only because of the corridor app's status writes. Here the only state is a local keep/drop mark, which is
  the same state the DER app holds.
- **Live lanes:** CEC screens (count-only, serial, with retry), CEC transmission lines, USPVDB, USWTDB,
  Global Solar Atlas (subject to the terms question).
- **Build-time extracts (dated):** the CPUC busbar dashboard rows (solar/wind MW 2036 + 2041 and alignment
  levels per substation) and the CPUC land-use workbook rows (CEC acres at each radius), joined to the OSM
  substation extract by name with the match state per row. Optional: the CEC screen polygons clipped to the
  demo region, once the bulk export completes, for drawing the overlay (the per-site answer stays live).
- **Wind:** wind resource is *not available in this app* unless §2 rules a build-time extract (it needs
  raster tooling this machine lacks). Wind siting still gets the CEC wind screen, the wind busbar rows and
  the turbine database.

**Verdict:** the pick stands, and its purpose matches the swap ruling (utility-scale resource, land,
constraint and transmission; no distribution ICA; not chart-board). **Three design changes** come from the
study:

1. The State's busbar list becomes the second half of the table (a "busbars" tab, with the published levels),
   because it is the strongest public signal of where transmission is planned.
2. The per-site screen answer is the **three-state count-only test**, because the geometry cannot be fetched
   live.
3. Busbars are **located by name or listed as unlocated**, never placed by guess.

**Two open questions, both for §2 (none blocks the pick):** (a) whether to bind the Global Solar Atlas
internal point API (keyless and CORS-open, but its terms are unread) or ship PVOUT from a documented download
as a build-time extract; (b) whether wind resource is in scope as a build-time extract.

## 2. UI design spec

`Template: triage-console` — Triage Console (the map in the upper part, a detail panel at the right, and a
**big table** below that is the protagonist; `rowSelect` ⇄ `featureSelect` both ways). Family: **operations
/ review**, read-only: the only state is a local keep/drop mark. Light analyst theme by default (a land
team's desk, not a control room). Vanilla build (house pattern, §5); the `AppLayout` in §2.2 is the record of
the design.

**The two §1.9 questions, ruled here (EN.18, defaults; neither blocks the build).**

- **(a) Solar resource — the atlas point service is NOT bound; the lane ships off.** The service is keyless
  in behaviour (three places, three different answers, `Access-Control-Allow-Origin: *`, its own version and
  date in every response, §4.4), but the atlas terms, read on 2026-11-11 through the atlas's own content
  endpoint (§4.4), list among the things a user agrees not to do: *"Use any robot, spider or other automatic
  device, process or means to access the GSA App for any purpose"*. The point service is the GSA App's own
  backend, so an app calling it per site is that automatic means. The data itself is CC BY 4.0, and the terms
  also say the data should not be relied on *"for financial commitments"*. So the build ships
  `RESOURCE_LANE = "off"`: the resource cell reads *"Solar resource — not available in this app"* and links the
  atlas for the user to read by hand. **Open for the user (not blocking the build):** (i) keep it off · (ii) a
  **build-time extract** from the atlas's documented CC BY 4.0 GIS-data download (a California PVOUT grid
  sampled to points, dated, attributed; needs raster tooling on the build machine) · (iii) ask Solargis for
  written permission for point reads. The values measured in §4.4 are kept as the record of what the atlas
  publishes, not as an app lane.
- **(b) Wind resource — out.** The Global Wind Atlas publishes no browser-readable point value (§4.4); its
  US raster is a 751 MB BigTIFF without CORS. The wind project type still gets the CEC wind screens, the
  CPUC wind busbar rows, the wind distance bands and the turbine database. The resource cell reads *"Wind
  resource — not available in this app: the atlas publishes no point value a browser can read"*, never a
  blank and never a number.

**The signature loop.** Place or import the shortlist (local) → choose the **project type** (solar · wind)
→ every site is screened, **one query at a time**, against the State's screens (*whole · part · none · not
answered*), the nearest operational ≥ 220 kV CEC line, existing large-scale PV / wind within 5 km (the resource
cell reads *not available*, §2 (a)) → the **table** fills row by row (each cell in its evidence state) → the **headline sentence**
lands above the table → select a row → the map frames the site, the detail panel shows its lanes with
citations, and the **located busbars within 20 mi** (30 mi wind) list with the CPUC's MW and published levels
→ select a busbar → the CPUC distance bands draw around it and the detail shows its published levels and the
CEC acres around it → mark keep / drop → **Draft site screen** exports every site.

**The three demo moments this must make possible** (figures measured live 2026-11-11, §4). (1) *Orient* —
the map opens on California with the CEC's ≥ 220 kV lines and the **31 located busbars** sized by the 2036
solar MW the CPUC mapped to them; the **Busbars** tab lists all **87 names / 99 rows / 47,344.9 MW**, with the
**56 unlocated names** marked *"named by the CPUC — not located"*; the chips read *"CEC screens · 2026-27
busbar cycle · layers edited 2026-08-10"*, *"CPUC busbar mapping · 2026-27 TPP base case · dashboard
2026-02-24 · annual"*. (2) *The number* — import the five demo sites (§4.5) as solar →
**"Of your 5 sites, 3 sit partly on land the State's 2026-27 screen counts as lower-implication; 2 sit on
none of it. No site has a located busbar within the CPUC's 5-mile band."** Site A's row reads *whole* on the
basemap, *none* on lower-implication land, 648 m to a PG&E 500 kV line, Gates 5.9 mi —
873.5 MW; select Gates → its published levels (distance 1 · Core Screen 2 · transmission FCDS 5 before
upgrades, 2 with them) and the CEC's 21,960 acres of lower-implication land within 10 mi (13.4 % of
164,348). Site D reads *"no located busbar within 20 mi"*. (3) *The export* — **"Draft site screen — for
your land committee pack"**, one block per site, watermarked, every project-level item *"ask the
authority"*.

### 2.0 The boundaries — rules this design is built inside

> **Never the system of record.** Nothing this app does changes a source another user reads. Workflow
> state is local and propose-only, labelled **"local — not shared"**, and exportable for the customer's
> system of record. Optional write-back goes only to the customer's own authenticated ArcGIS and is never
> required. **No seeded state** in this app; operator- and utility-held records enter only through a file
> the user loads in the browser, or render as a held-by lane with its citation. **Vintage** on every
> figure, with publisher, date of record, date fetched and stated cycle. Every lane is in one of four
> evidence states — published and shown · evaluated and none found · not public (held by a named holder) ·
> never evaluated — and "not public" or "never evaluated" is never drawn as clear. **Distance is
> straight-line on the published geometry**, labelled so, never tighter than the source's scale. **Never
> truncate silently** ("+N more"). **Keyless only**: a gated or restricted source is labelled, never
> substituted or reconstructed. **English only.** **Every map** carries the standard map controls (zoom in
> · zoom out · home | layers · basemap · legend · full screen, top-right, never reordered or hidden), the
> full keyless basemap catalog through the gallery (Follow the theme · Recommended · More basemaps, ≤ 3
> recommended extras), the theme-following pair, tools only where §2 argues for them, and Esc closing popup
> → tool → drawer → app steps. **No OpenFreeMap.** **No reservoir, process, flow, power-flow or
> hosting-capacity simulation.** Every export that resembles a regulated artefact is **"Draft for <the
> record>"** and carries "DRAFT — not a filing / not a study".

**No write-back is documented for this app**: the hand-off is the export into the developer's own pipeline
tracker and land committee pack. **No seeded lane**: the shortlist is the user's own input, placed by click
or imported. **No resource, power-flow, production or yield simulation**: the app estimates no yield; a
resource value appears only if the user rules the dated extract (§2 (a)), and then as published.

**The sector rules, as this app binds them.**

| Rule | The rule here | On screen | In every export |
|---|---|---|---|
| **Publication cycle** | Every lane shows publisher · date of record · date fetched · stated cycle. CEC screens: each layer's own `editingInfo.lastEditDate` and the cycle named in the item description (*"2026-2027 busbar mapping cycle"*). CPUC busbar rows: the dashboard's README date (*"2-24-2026"*) and the cycle; the land-use workbook: its file name's "updated" + the CPUC page date (2025-12-10). Atlas: `metadata.updated` + `version` from each response. CEC lines, USPVDB, USWTDB: `lastEditDate`. **Cycle rule:** a CPUC/CEC lane is **"superseded — a newer cycle is published"** only when the live suite finds the next cycle's dashboard; until then the chip shows *"annual cycle; the 2027-28 mapping is proposed (CPUC ruling 2026-10-12), not yet adopted"* (EN.22: the CPUC's 2027-28 TPP page lists `27_28_base_case_dashboard_ir.xlsx`, "Initial Mapping Results for the Proposed Base Case", 60.5 MB, Last-Modified 2026-10-12; the adopted record is still the 2026-27 decision dashboard) (§1.2). Chips are built from the response's own date field, never a constant | Chip per lane in the header strip and the legend; vintage column per cell group in the table | Per lane: publisher · as-of · fetched · cycle |
| **Not of record** | *"Not a CPUC or CEC determination, not a siting decision, not an environmental or project-level impact assessment; not an interconnection request, study, queue position or deliverability allocation; not a land title or survey; not a yield or energy-production estimate. The CEC says its screens 'should not be used, on their own, to guide siting of generation projects nor assess project-level impacts.'"* | Persistent notice line under the header, never dismissible | First row of each CSV; footer of every print page; a `notOfRecord` property in the GeoJSON |
| **Four evidence states** | **Published and shown**: *whole* or *part* (a screen), a value with its vintage (resource, line, busbar MW + levels, acres). **Evaluated, none**: *none* (the site is inside the screen's California extent and outside the polygon); a busbar row with 0 MW; no line ≥ 220 kV within the search box; no PV facility within 5 km. **Not public — held by the CEC**: a busbar *"named by the CPUC — not located: the CEC's substation locations are not public"*; CEII detail of lines. **Never evaluated**: a site outside the screen's extent (offshore, Mexico, out of state) → *"outside the screen"*; a query that did not answer → **"not answered"** (never *none*); wind resource → *"not available in this app"* | Swatch + text per state in the table, the detail and the legend; *not answered*, *not located* and *outside* are hatched, never clear | Column per lane `<lane>_state` (`whole` \| `part` \| `none` \| `outside` \| `not_answered` \| `not_public:CEC` \| `not_available`) + citation |
| **Drafts in the record's shape** | One export: **"Draft site screen — for your land committee pack"** (the developer's own record; there is no regulated artefact for an origination screen). Per site: the published lanes, and every project-level item (title, survey, impact study, interconnection study, deliverability) as *"ask the authority"* with the authority named | Button reads **"Draft site screen"**; never "report", "assessment", "score" or "study" | Title, corner tag, diagonal and footer **"DRAFT — not a filing / not a study"**; first CSV row says it |
| **Measured on the published geometry** | Site → line: straight-line, geodesic, from the **site's centre** to the nearest point of the CEC's published line geometry. Site → busbar: straight-line, geodesic, centre to the **OSM substation point that carries the CPUC name**, labelled *"located by name in OpenStreetMap — not the CPUC's location"*. The CPUC distance bands are drawn around a **busbar**, never around a site. Screens: *whole · part · none* of the site's own box or polygon, by the publisher's spatial test, never an acreage. `Shape__Length` / `Shape__Area` are never shown | Method line under the table: *"straight-line distance from the site centre to the published line / to the OSM point named like the CPUC busbar — not a route, not circuit distance"* | Columns `line_m`, `busbar_mi` + the method line |
| **Standards named, not claimed** | The CPUC's levels are shown **as published per busbar row**, never computed for a site (no "Level 1" against a site). The CPUC's 10 acres/MW (solar) and 40 acres/MW (wind) are **quoted, never applied** to a site. The CEC acres are the CEC's, per substation and radius, as published | Busbar card: *"CPUC published levels, 2036, base case — 1 best … 5"*; band caption *"CPUC bands for mapped resources at a substation — not a rating of your site"* | A "Standards" note with the methodology citation (REV-2025-09-30, §8) |
| **Restricted stays restricted** | The CEC substation layer is token-gated ⇒ *"restricted by the publisher — not shown"*; the app never reconstructs a substation location from the workbook's radii or overlaps. USPVDB's map service twin is gated ⇒ not bound; the open hosted feature service is. No CEII | Gated lanes say so in Layer information | Same |
| **Siting is not interconnection** | A site is **"on land the State's 2026-27 screen counts as lower-implication (whole / part / none)"**, **"N m from a published ≥ 220 kV line"**, **"N mi from a substation where the CPUC mapped M MW"** — never "suitable", "developable", "approved", "can connect", "deliverable", "best site" or a rank | Table and detail wording; headline | Same wording + method line |

**Sibling devices this app must not carry.** The distributed-generation siting app in this sector reads the
utilities' published **distribution** hosting capacity segment by segment on a brushable chart rail: no
feeder, no hosting-capacity value, no histogram rail and no brush appear here, and the right panel is a
detail card, not a chart rail. The corridor app in this sector compares two dated vintages of buildings
beside a pipeline with a swipe divider: nothing here is compared over time and there is no swipe or second
map. The parked pipeline evidence app reads one line along a milepost ruler with stacked lanes: there is no
linear axis and no milepost here. A real-estate land-screening app sketches one footprint and collects
constraints in a tray with a clearability state and a cost to clear: this app judges no clearability or cost
and works on a list of sites at once. A real-estate site-selection app ranks sites on a slate with a flip
margin: this app ranks nothing — the table sorts by any published column, and there is no composite score, no
weight and no "best site". A utilities operations app works on a voltage rail of live network status: the
lines here are static geometry with a vintage, never a live state. A mining compliance app eliminates
candidates through stages: a site on excluded land stays in the table with its state.

### 2.1 The skeleton

**Desktop (≥ 1280 px).** Header and notice on top; the map fills the upper part (≈ 55 %) on the left; the
**detail panel** docks to the **right of the map** (never over it), so the cluster at the map's top-right is
never covered; the **table** docks below both, full width, with two tabs: **Sites** (the protagonist) and
**Busbars** (the CPUC list). The Layers / Basemap drawer opens beside the cluster, inside the map.

```
┌ HEADER: Renewables Siting & Yield · project (●solar ○wind) · [＋ Add site] [Import] · [Draft site screen] · ◐ ──────────────────────────────────────┐
├ NOTICE (persistent): Not a CPUC or CEC determination, not a siting decision, not an impact assessment; not an interconnection request, study,      ┤
│ queue position or deliverability allocation; not a land title or survey; not a yield estimate. The CEC says its screens "should not be used, on   │
│ their own, to guide siting of generation projects nor assess project-level impacts."                                                            │
├ CHIPS: CEC screens 2026-27 · edited 2026-08-10 │ CPUC busbar 2026-27 TPP · 2026-02-24 · annual │ CEC lines 2026-10-29 │ USPVDB 2026-09-13 │ resource n/a ┤
├──────────────────────────────────────────────────────────────────────────────┬─────────────────────────────────────────────────────────────────────┤
│ MAP                                                   ┌ map-controls ──────┐ │ DETAIL (resizable 300–560 px)                                       │
│ CEC lines ≥ 220 kV (kV, owner, status)                │ + − ⌂ │ ☰ ▦ ◧ ⛶   │ │ SITE A · west Fresno County · solar · local                         │
│ ● located busbars, sized by 2036 solar MW             └────────────────────┘ │  Resource basemap ......... whole   CEC 2026-27 · ed. 2026-08-10    │
│   (OSM point named like the CPUC row)                                        │  Lower-implication land ... none    CEC 2026-27 · ed. 2026-08-10    │
│ ◌ CPUC bands 5/10/15/20 mi around the SELECTED busbar                        │  Base exclusions (draft) .. none    CEC · ed. 2025-11-12            │
│ ▢ your sites (local), coloured by lower-implication state                    │  Existing-projects mask ... none    CEC · ed. 2025-11-12            │
│ ▪ USPVDB facilities (≥ z 9) · ▴ USWTDB turbines (≥ z 10, wind)               │  Critical habitat (draft) . none    CEC · ed. 2025-09-18            │
│ screen overlay: not drawn — the per-site answer is the publisher's test      │  Solar resource — not available in this app (atlas terms, §2 (a))   │
│                                                                              │  Nearest ≥ 220 kV line: 648 m · PG&E · 500 kV · Operational         │
│ [scale bar]                                                                  │  Busbars ≤ 20 mi: Gates 5.9 mi · 873.5 MW · Henrietta 16.2 · 45 MW  │
│                                                                              │  Unlocated busbars cannot be measured — 56 names, see Busbars tab   │
├──────────────────────────────────────────────────────────────────────────────┴─────────────────────────────────────────────────────────────────────┤
│ HEADLINE: Of your 5 sites, 3 sit partly on land the State's 2026-27 screen counts as lower-implication; 2 sit on none of it. No site has a located │
│           busbar within the CPUC's 5-mile band.                                                                                                   │
│ [ Sites (5) | Busbars (99 rows · 87 names) ]   state ▾   sort: any column                                                    local — not shared  │
│ site │ basemap │ lower-impl. │ base excl. │ exist. mask │ crit. hab. │ PVOUT │ line m · kV · owner │ busbar ≤ 20 mi · MW │ PV ≤ 5 km │ keep │ note │
│  A   │ whole   │ none        │ none       │ none        │ none       │ n/a   │ 648 · 500 · PG&E    │ Gates 5.9 · 873.5   │ 0         │ ✓    │ ✎    │
│  D   │ part    │ none        │ part       │ none        │ none       │ n/a   │ 2,597 · 500 · PG&E  │ none located        │ 1 · 250   │ ✗    │      │
└ STATUS (transient only): screening site 3 of 5 · query 4 of 7 ──────────────────────────────────────────────────────────────────────────────────┘
```

**Phone (≤ 640 px).** Header wraps to two rows (project type and Draft stay); the notice wraps and is never
hidden; the chips collapse to one *"5 sources · dated"* button that opens them; the map takes 50 vh with the
cluster top-right inside it; the detail and the table become one bottom sheet with three tabs ("Sites",
"Busbars", "Detail"); the Sites table shows site · lower-implication · line m · busbar and scrolls
horizontally **inside the sheet only** for the rest; controls ≥ 44 px.

### 2.2 The `AppLayout` sketch (for the record — the build ships the house vanilla pattern, §5)

```jsonc
{
  "version": "1",
  "theme": { "$ref": "§2.3 ThemeSpec" },
  "pages": [{
    "id": "screen", "type": "fixed",
    "header": { "kind": "flow-row", "children": [
      { "kind": "widget", "widget": { "id": "title", "type": "text", "props": { "as": "h1", "content": "Renewables Siting & Yield" } } },
      { "kind": "widget", "widget": { "id": "ptype", "type": "filter", "props": { "label": "Project", "options": ["Solar", "Wind"], "multiple": false } } },
      { "kind": "widget", "widget": { "id": "add-site", "type": "button", "props": { "label": "＋ Add site" } } },
      { "kind": "widget", "widget": { "id": "import", "type": "button", "props": { "label": "Import" } } },
      { "kind": "widget", "widget": { "id": "draft", "type": "button", "props": { "label": "Draft site screen", "variant": "primary" } } },
      { "kind": "widget", "widget": { "id": "theme", "type": "theme-switch", "props": { "initial": "light" } } },
      { "kind": "widget", "widget": { "id": "notice", "type": "text", "props": { "as": "p", "content": "Not a CPUC or CEC determination, not a siting decision, not an environmental or project-level impact assessment; not an interconnection request, study, queue position or deliverability allocation; not a land title or survey; not a yield or energy-production estimate. The CEC says its screens 'should not be used, on their own, to guide siting of generation projects nor assess project-level impacts.'" } } },
      { "kind": "widget", "widget": { "id": "chips", "type": "placeholder", "props": { "label": "vintage chips (app-local, §2.6)" } } } ] },
    "root": { "kind": "column", "mode": "fixed", "style": { "height": "100%" }, "children": [
      { "kind": "row", "mode": "fixed", "style": { "flex": "1.2" }, "children": [
        { "kind": "section", "mode": "fixed", "style": { "flex": "1" }, "children": [
          { "kind": "widget", "widget": { "id": "map", "type": "map", "props": {
              "config": { "$ref": "layers.json" },
              "mapControls": { "$ref": "§2.4" } } } },
          { "kind": "widget", "widget": { "id": "legend", "type": "legend", "props": { "title": "Publisher · vintage · state" } } } ] },
        { "kind": "panel", "dock": "right", "width": 400, "minWidth": 300, "maxWidth": 560, "title": "Detail", "children": [
          { "kind": "widget", "widget": { "id": "detail", "type": "feature-info", "props": { "title": "Site lanes · or busbar levels (as published)" } } } ] } ] },
      { "kind": "panel", "dock": "bottom", "height": 300, "minHeight": 160, "maxHeight": 520, "title": "Sites — local, not shared · Busbars — CPUC", "children": [
        { "kind": "widget", "widget": { "id": "headline", "type": "text", "props": { "as": "p", "content": "" } } },   // computed (§2.6)
        { "kind": "widget", "widget": { "id": "sites", "type": "table", "dataSource": { "sourceId": "shortlist" },
            "props": { "columns": ["site", "rpb_state", "trp_state", "baseexcl_state", "mask_state", "crithab_state", "pvout", "line_m", "line_kv", "line_owner", "busbar_name", "busbar_mi", "busbar_mw", "pv5km_n", "pv5km_mwac", "keep", "note"], "oidField": "site_id" } } },
        { "kind": "widget", "widget": { "id": "busbars", "type": "table", "dataSource": { "sourceId": "busbars" },
            "props": { "columns": ["substation", "kv", "solar_mw_2036", "wind_mw_2036", "solar_mw_2041", "located", "lvl_tx_pre", "lvl_tx_final", "lvl_distance", "lvl_voltage", "lvl_core", "lvl_parcel", "lvl_crop", "lvl_basin", "lvl_fire", "trp_acres_10mi", "perc_trp_10mi"], "oidField": "row_id" } } } ] } ] }
  }],
  "connections": [ "§2.5 — the table is the contract" ]
}
```

### 2.3 Theme — `ThemeSpec` and measured contrast

**Character.** A land team's desk: warm paper, one deep-amber accent (sun) and tabular numerals; the
lower-implication state and the selected busbar's bands are the only loud things on screen.

```jsonc
"theme": {
  "mode": "light",
  "colors": { "primary": "#8a4b00", "secondary": "#57534a", "success": "#1f6b45", "info": "#0b57a4",
              "warning": "#9a3b0c", "danger": "#8a3b12", "light": "#f6f4ef", "dark": "#0f1113" },
  "fonts": { "scale": "compact" },
  "variables": { "--strata-radius-md": "6px", "--strata-motion-base": "200ms" },
  "basemap": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" }
}
```

House tokens (`:root` / `[data-theme=dark]`). Every state is **text plus colour**, never colour alone
("whole", "part", "none", "not answered", "not located"). **Measured** 2026-11-11 (WCAG 2.x relative
luminance, text on the opaque panel and on the app background):

| Token | Role | Light | on panel `#ffffff` | on bg `#f6f4ef` | Dark | on panel `#17191c` | on bg `#0f1113` |
|---|---|---|---|---|---|---|---|
| `--fg` | text | `#1b1a17` | 17.40 | 15.83 | `#ece8e1` | 14.42 | 15.49 |
| `--muted` | secondary, "local — not shared" | `#57534a` | 7.66 | 6.97 | `#b3ab9d` | 7.74 | 8.31 |
| `--accent` | primary, selection, sort arrow | `#8a4b00` | 6.80 | 6.19 | `#f0b35a` | 9.48 | 10.18 |
| `--published` | whole / part, a published value | `#1f6b45` | 6.47 | **5.88** | `#6fd29a` | 9.53 | 10.24 |
| `--none` | evaluated, none | `#44505c` | 8.24 | 7.50 | `#a9b4bf` | 8.36 | 8.98 |
| `--unanswered` | not answered · outside the screen · not available | `#8a3b12` | 7.73 | 7.04 | `#ff9a6c` | 8.46 | 9.09 |
| `--held` | not public — held by the CEC (unlocated busbar) | `#5b4a99` | 7.28 | 6.62 | `#c4b2ff` | 9.36 | 10.05 |
| `--ring` | CPUC distance bands, selected busbar | `#0b57a4` | 7.21 | 6.56 | `#79b4ff` | 8.21 | 8.82 |
| `--local` | shortlist (local) | `#2f5d7c` | 7.05 | 6.42 | `#8fc1e3` | 9.15 | 9.83 |
| `--draft` | Draft button, watermark tag | `#5e3a8c` | 8.54 | 7.77 | `#d0a8f5` | 8.89 | 9.55 |
| `--stale` | "superseded" chip | `#9a3b0c` | 6.99 | 6.36 | `#ff9a5c` | 8.41 | 9.04 |
| notice | `--fg` on `--notice-bg` | `#1b1a17` on `#fbf1df` | 15.54 | | `#ece8e1` on `#2a2418` | 12.61 | |

**Worst case 5.88:1** (light `--published` on the background); every pair clears 4.5:1 in both modes. The
build re-measures in the browser by painting each pair into a 1×1 canvas and fails below 4.5:1.

**Data colours (identical in both themes; halos change).** **Sites** (local): the site's box or polygon,
outline 2 px `--local`, fill by the **lower-implication state** for the chosen project type at alpha 40/255:
*whole* `#1f6b45` · *part* `#74c476` · *none* `#9aa3ad` · *not answered* / *outside* no fill + 45° hatch
`#8a3b12`; letter label, white halo. **CEC lines** (`kV_Sort` ≥ 220 at every zoom; < 220 kV from z 9):
ESRI `classBreaks` on `kV_Sort` — 220–299 `#6c757d` 1.2 px · 300–499 `#495057` 1.8 px · ≥ 500 `#212529`
2.4 px; non-operational `Status` dashed. **Located busbars**: `esriSMSCircle`, size by 2036 MW for the chosen
type (≤ 100 MW 8 px · ≤ 500 12 · ≤ 1,500 16 · > 1,500 20), fill `#8a4b00` alpha 160, outline `#ffffff` 1 px;
a row with 0 MW for the chosen type draws 6 px outline-only *"0 MW mapped"*. **CPUC bands** (selected busbar
only): solar 5 / 10 / 15 / 20 mi, wind 10 / 15 / 30 mi — 1.5 px dashed `--ring`, labelled with the miles,
no fill. **USPVDB**: polygon fill `#8a4b00` alpha 40, outline 0.8 px (from z 9). **USWTDB**: `esriSMSTriangle`
5 px `#343a40` (wind type only, from z 10). **Critical habitat (draft)**: drawn only inside the selected
site's box, outline `#5b4a99` 1 px (from the per-site query; never statewide). Selected site: `flash` + 4 px
`--accent` casing. Halos `#ffffff` light / `#0f1113` dark. Both grounds are checked by screenshot (§6).

### 2.4 Map controls — **mandatory** (one map)

The app has **exactly one map**; it carries the standard controls.

```jsonc
"mapControls": {
  "tools": { "search": true },
  "scale": { "units": "both" },
  "basemap": {
    "initial": "auto",          // Follow the theme on the vt-gray pair; the switch reads ON at mount    "recommendedExtras": ["esri-imagery-hybrid", "usgs-topo", "esri-shaded-relief"],
    "theme": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" }
  }
}
```

| Requirement | This app |
|---|---|
| Package | `@strata/map-controls` **1.0.4** (current on 2026-11-11), **vendored** into `app/map-controls/` with `strata/packages/map-controls/scripts/vendor.mjs`; `check-drift.mjs` prints **OK**; never edited — an app-level CSS override is the only customisation |
| Cluster | Top-right inside the map: **zoom in · zoom out · home \| layers · basemap · legend · full screen** — never reordered, hidden or removed. The detail panel docks right of the map and the table below it; neither overlaps the cluster or its drawer (asserted in §6) |
| Basemap catalog | The **full keyless catalog** (33) through the gallery — *Follow the theme* · *Recommended* · *More basemaps* (OpenStreetMap · Esri · USGS · CARTO, licence-tagged). **Never trimmed or replaced** |
| `recommendedExtras` (3) | `esri-imagery-hybrid` — what stands on a candidate site (fields, existing arrays, roads), with place names; `usgs-topo` — terrain and named places at site scale (public domain); `esri-shaded-relief` — slope and ridgelines at county scale, which decide wind exposure and grading. Esri entries are licence-tagged `non-commercial` in the gallery and stay so; the default pair is `commercial-ok` |
| Theme pair | **`vt-gray` / `vt-gray-dark`** — the content is low-alpha state fills, thin grey lines and amber busbar dots that a colourful ground drowns; checked against `osm` by screenshot in §6. `initial: "auto"` — the map mounts on the light pair with the *Follow the theme* switch **on**; light ↔ dark swaps the pair; an explicit pick outranks the theme |
| OpenFreeMap | **Never.** No request to it may appear in the network log (§6) |
| Tools | **`search` on** (keyless Photon) — a land team arrives with a town, a road or a parcel's locality and must get there to place a site. **`draw` off** — sites are placed by the app's own *＋ Add site* mode (one click → a 2.3 × 2.3 km box, or drag a box; then identify), because the draw tool sketches and downloads GeoJSON and does not feed the shortlist. `measure` off — every distance the app shows is computed and labelled (SR-5), and a free ruler invites "n m from the substation" claims on unlocated busbars. `locate`, `print` off — nobody sites from the field, and the Draft print sheet is the print product |
| Scale bar | **On** (both units, bottom-left) — the CPUC bands are in miles and the line distance is in metres; the reader judges both against the bar |
| Interaction mode | *＋ Add site* sets a placing mode (crosshair cursor); one click or one drag adds a site and **reverts to identify**; Esc cancels it |
| Drawer | Resizable (260–520 px), arrow-key operable |
| Esc | `if (controls.escape()) return;` first (popup → search tool → drawer), then the app's steps: cancel *Add site* → clear the selected busbar (bands go) → clear the selected site → clear the table's state filter → clear the legend filter. Esc never deletes a site and never cancels a running screen |
| Legend | The app's legend card (the cluster's legend button) lists publisher · vintage · state per layer, the lane chips and the cited absences. The **site-state swatches are filters on the map** (click hides one, shift-click shows it alone, again restores all; Enter / Space; Esc clears). The filter is the MAP only — the table, the headline and the draft keep every site, so no denominator shrinks |
| Layers | One `LayerDescriptor` per layer, top first, each with `about` (what · publisher · vintage · coverage · evidence state), `services` (URL for *Technical details*), legend HTML and `zoomTo()`. The CEC substation layer, the USPVDB map service, the wind resource and the screen polygons appear as **cited absences** (no toggle). `topLayers: ["flash", "selected", "sites", "bands"]` |
| Labels | `text-font: DEFAULT_TEXT_FONT`; no app `setGlyphs` |
| Map | `preserveDrawingBuffer: true` (the print sheet embeds a snapshot); `transformRequest: basemapTransformRequest(catalog)` |
| Conformance | `drive.mjs` runs `runMapControlsConformance({ tools: { search: true }, expect: { minLayers: 6, scale: { units: "both" } } })` — `scale: true` would assert metric only |

### 2.5 Connections — the wiring contract (floor 3; this app wires 11)

| # | from | trigger | to | action | options | What the reader sees | React path today |
|---|---|---|---|---|---|---|---|
| 1 | `sites` | `rowSelect` | `map` | `zoomTo` | `{ layerId: "sites" }` + 20 mi (30 mi wind) context | The map frames the site and its nearby busbars | `AttributeTablePanel` emits `source:"table"` |
| 2 | `sites` | `rowSelect` | `map` | `flash` | `{ layerId: "sites" }` | The site's outline flashes | dispatcher ships |
| 3 | `sites` | `rowSelect` | `detail` | show site lanes (app-local) | `{ siteId }` | The detail lists every lane with state, value, publisher and vintage | `feature-info` tracks the source's selection |
| 4 | `map` | `featureSelect` (site) | `sites` | `viewInTable` | `{ widgetId: "sites", oidField: "site_id" }` | The row scrolls into view and selects; a second click releases both | dispatcher ships |
| 5 | `map` | `featureSelect` (busbar) | `busbars` | `viewInTable` | `{ widgetId: "busbars", oidField: "row_id" }` | The Busbars tab opens on that row (all voltage rows of the name) | dispatcher ships |
| 6 | `map` / `busbars` | `featureSelect` / `rowSelect` (located busbar) | `map` | draw bands (app-local) | `{ type: "solar" \| "wind" }` | The CPUC bands draw around that busbar, captioned "not a rating of your site" | app-local |
| 7 | `busbars` | `rowSelect` | `detail` | show busbar levels (app-local) | `{ rowId }` | Published levels 2036 and 2041, MW, the CEC acres at 5/10/15/20 mi, the located/not-located state | app-local |
| 8 | `busbars` | `rowSelect` (located) | `map` | `zoomTo` | `{ layerId: "busbars" }` | The map frames the busbar and its outer band; an unlocated row says *"not located — nothing to frame"* | dispatcher ships |
| 9 | `ptype` | `filterChange` | `sites`, `busbars`, `map`, `detail` | recompute (app-local) | `{ type: "solar" \| "wind" }` | Wind swaps the screen layers, the MW column, the bands and the resource cell (*not available*) and re-screens every site | app-local |
| 10 | `draft` | `buttonClick` | — | `export` (app-local) | `{ shape: "draft-site-screen" }` | CSV ×2 + GeoJSON + print sheet, watermarked | `export` has no dispatcher; app-local |
| 11 | `ptype` / `sites` / `busbars` | `filterChange` / `rowSelect` | — | `setUrlParam` | `{ keys: ["type", "site", "bus"] }` | `?type=solar&site=A&bus=Gates` round-trips (the sites themselves are never put in the URL — they are local) | dispatcher ships |

Theme mode change → the basemap follows (built in) — not counted.

**Keyboard.** `A` add site · `L` `B` `G` `F` the map keys · `1` / `2` the Sites / Busbars tabs · `↑`/`↓`
move through the table · `Enter` selects · `K` / `D` keep / drop the selected site · `Esc` unwinds one step per
press (§2.4).

### 2.6 The rules behind the numbers, the designed states and the draft

**A site.** A site is a polygon: a click places a **2.3 × 2.3 km box** (≈ 1,300 acres, the demo size)
centred on the click; a drag draws a box; an import brings points (boxed the same way) or polygons (kept).
The site's **centre** is the box centre or the polygon's centroid; it is the point for line, busbar, PV and
resource distances.

**The screen answer (per site, per screen layer).** Two count-only queries with the site geometry
(`returnCountOnly=true`, `inSR=4326`): `esriSpatialRelWithin` (on this server it answers *query geometry
within the feature*, T3) and `esriSpatialRelIntersects`. **whole** = Within ≥ 1 · **part** = Intersects ≥ 1
and not whole · **none** = Intersects 0 and the site centre inside the screen layer's California extent ·
**outside** = the centre outside that extent · **not answered** = no `count` after 3 serial tries (T4). The
layers per project type: **solar** — basemap `Solar…/0`, lower-implication `Solar…/1` (bound by the nesting
test, T2), draft base exclusions, existing-projects mask `/0`, critical habitat (draft); **wind** — `Wind…/0`,
`Wind…/1`, existing-projects mask `/1`, critical habitat (draft). Queries run **one at a time**, site after
site, in table order; the status bar says *"screening site k of n · query q of m"*.

**The other lanes (per site, from the centre).** **Line**: CEC lines with `kV_Sort >= 220`, point query with
`distance=6000` m, then the geodesic minimum to each returned polyline; none within 6 km ⇒ a second query at
25 km; none ⇒ *"no ≥ 220 kV line within 25 km"*. **PV**: USPVDB polygons within 5 km — count and sum of
`p_cap_ac` (MWac, *"as published"*); wind type: USWTDB turbines within 5 km — count and sum of `t_cap` (kW →
MW). **Resource**: `RESOURCE_LANE = "off"` ⇒ *not available* for both types (§2 (a)); if the user rules (ii),
the cell reads the nearest extract point's PVOUT with the extract's version and date, labelled *"atlas grid
point, N km from the site centre"*. **Busbars**: every **located** busbar row
for the chosen type with MW > 0, geodesic distance centre → OSM point; listed if ≤ 20 mi (solar) / 30 mi
(wind), nearest first, capped at 5 with *"+N more"*.

**The headline** (above the table; the export summary): *"Of your K sites, W sit wholly and P partly on land
the State's 2026-27 screen counts as lower-implication; N sit on none of it[; U were not answered]. [No site
has | J sites have] a located busbar within the CPUC's 5-mile band."* (wind: 10-mile). A clause with 0 is
dropped, except "none of it" and the busbar clause, which always appear. *not answered* and *outside* are never
folded into *none*. Built from the screened rows only.

**The busbar list (Busbars tab).** One row per CPUC substation × voltage row with MW > 0 for 2036 or 2041 for
the chosen type (solar: 99 rows / 87 names in 2036). Columns: name, kV, MW 2036 / 2041 (FCDS + EODS as
published, *"Total (Generic & In-Dev) Resources"*), the published 2036 levels (transmission FCDS before / after
upgrades, distance, voltage, Core Screen, parcelization, cropland, groundwater basin, fire), the CEC acres at
10 mi (basemap, lower-implication, % lower-implication), and **located**: *"OSM name match"* (with the OSM id
and the match rule, T7) or *"named by the CPUC — not located"*. Sorted by MW, descending. A footer counts
*"31 of 87 names located (16,359.5 MW of 47,344.9 MW, 34.6 %)"* from the extract's own metadata.

**Designed states.**

| State | Copy |
|---|---|
| No sites yet | *"Add your shortlist: ＋ Add site (click for a 2.3 km box, or drag), or Import CSV (name, lat, lon) or GeoJSON. Held in this browser only — local, not shared."* The Busbars tab and the map still work |
| Screening | Each pending cell reads *"…"*; the headline waits for the last row |
| Not answered | *"not answered — the CEC service did not reply after 3 tries; retry"* (a retry button per row); never *none* |
| Outside the screen | *"outside the screen — the CEC's 2026-27 screen covers California; this site's centre is outside it"* |
| None (screen) | *"none — inside California and outside the State's lower-implication land for <type>"* |
| Busbar not located | *"named by the CPUC — not located: the CEC's substation locations are not public; no distance is shown"* |
| No located busbar in range | *"no located busbar within 20 mi — <n> unlocated CPUC names cannot be measured"* |
| 0 MW row | *"0 MW of <type> mapped to this substation in the 2036 base case"* |
| No line in range | *"no published ≥ 220 kV line within 25 km"* |
| Resource off / wind | *"Solar resource — not available in this app"* · *"Wind resource — not available in this app: the atlas publishes no point value a browser can read"* |
| Extract no value (only under ruling (ii)) | *"no atlas grid point within 5 km"* (e.g. offshore) |
| Screen overlay | Legend entry, no toggle: *"Screen polygons — not drawn: the CEC service cannot return the statewide polygon to a browser (HTTP 504). Each site carries the publisher's own spatial test."* |
| Superseded | Chip *"CPUC busbar · 2026-27 · superseded — the 2027-28 dashboard is published"* (only when the live suite finds it) |
| Lists capped | Sites table shows 50 sites, *"+N more"*; a site's busbar list shows 5, *"+N more"* |

**The draft** — *"Draft site screen — for your land committee pack"*. `sites.csv` (one row per site, every
table column + each lane's state, value, publisher, as-of and fetched + keep / note), `busbars-near-sites.csv`
(per site, every located busbar ≤ 20 / 30 mi with MW and the published levels, plus one line *"N unlocated
CPUC names — not measurable"*), `sites.geojson` (the user's own site polygons with their states) and the
**print sheet** (the browser's print, no PDF library): map snapshot, the headline, one block per site, the
chips, the CEC sentence, the method line, the CPUC band caption and the cited absences. Each site block ends
with the project-level items the public record does not answer:

| Item | Column | Filled with |
|---|---|---|
| land title, option status | `title` | *"ask the county recorder / your land team"* |
| survey, wetland delineation | `survey` | *"ask your surveyor"* |
| environmental / project-level impacts | `impacts` | *"ask the lead agency (CEQA)"* — the CEC sentence quoted |
| interconnection study, queue position, deliverability | `interconnection` | *"ask the CAISO / the interconnecting utility"* |
| energy yield | `yield` | *"not estimated — this app shows no resource or yield value (the solar resource lane is off)"* (EN.22: it cited PVOUT while the lane ships off) |

Every block carries *"DRAFT — not a filing / not a study"*; both CSVs open with `# DRAFT — not a filing / not a
study` and the not-of-record line. No column is named "score", "rank", "suitability" or "capacity".

### 2.7 Capability sweep

| Capability | Where this design uses it — or why it does not |
|---|---|
| `table` | **The protagonist.** Sites (local) and Busbars (CPUC) tabs, sortable by any column, state filter |
| `map` + `mapControls` | One map; §2.4 |
| `feature-info` | The detail panel: site lanes or busbar levels, as published |
| `legend` (interactive) | Publisher · vintage · state per entry; site-state swatches filter the map |
| `filter` | Project type (solar · wind); table state filter |
| `button` | ＋ Add site · Import · Draft site screen · retry per row |
| `theme-switch` | Light / dark; the basemap follows |
| `panel` (resizable, docked) | Detail (300–560 px) and table (160–520 px) |
| `text` | Notice line, headline, designed states, the CEC sentence, the CPUC band caption |
| Upload (local import) | Shortlist CSV / GeoJSON — browser only, never uploaded |
| Processing (geodesic point-to-line, point-to-point) | Site → line and site → busbar straight-line distance (SR-5); nothing else |
| Export / report | CSV ×2 + GeoJSON + print-sheet PDF (§2.6) |
| `setUrlParam` / deep link | `?type=&site=&bus=` |
| `data-actions` | Not used — keep / drop / note sit in the row; there is no other action on a selection |
| `chart` / `carto` | Not used — a chart rail is the sector's DER app's device; the numbers are a per-site table |
| `kpi` / `gauge` / `sparkline` | Not used — the headline is a sentence with its denominator, and a gauge implies a target nobody set |
| `share` / `bookmarks` / `views` | Not used — the deep link is the share; sites stay local |
| `splash` | Not used — the notice line carries the caveat |
| `swipe` / `compare` / insets | Not used — nothing is compared over time (a sibling's device) |
| `measure` · `draw` · `locate` · `print` | Off (§2.4); `search` and the scale bar on |
| Buffer layer | Not used as a product — the CPUC bands are drawn rings around one selected busbar, captioned as the CPUC's |
| Routing / drive-time | Not used — straight-line only, labelled |
| Hexbin / hotspot / weighted overlay / site score / rank | **Never** — no composite, no weights, no "best site" (sector rule; sibling device) |
| Raster / resource surface | **Not used** — the atlas point value per site is the only resource figure; no surface is drawn |
| Live polling / `StreamDataSource` | **Never** — every lane is a dated publication |
| `edit` · `updateRecord` · `@strata/auth-arcgis` | Not used — no write-back documented; the draft is the hand-off |
| Time slider | Not used — one planning cycle at a time |
| Arcade | Not used — every renderer is field-based |
| Ask (AI) | Off in this release |
| **i18n / bilingual** | **Deliberately not used: English-only product decision** |

### 2.8 New-widget blocks — each ships with its fallback

1. **`state-cell`** — a table cell renderer for an evidence state: the word, its swatch (hatched for *not
   answered* / *outside* / *not located*) and a citation tooltip with publisher · as-of · fetched. Props
   `{ state, value, citation }`. **Fallback:** the plain `table` with a text column `<lane>_state` and the
   legend carrying the swatches (loses the per-cell swatch, keeps the word).
2. **`bands`** — the CPUC distance rings around one point (geodesic circles, 64 vertices, labelled miles).
   Props `{ center, miles: [5,10,15,20], caption }`. **Fallback:** a GeoJSON line layer built in `layers.mjs`
   by the same function (it is the fallback the build ships; the block exists so the library gap is named).

## 3. Data sources

Ten bound live ArcGIS layers and three build-time extracts, all keyless. Every ArcGIS layer answered with CORS for `Origin: http://localhost:8114` on 2026-11-11 (§4), so `server.mjs` opens no
sockets at runtime. The three extracts are built once per release, because the CPUC publishes its results as
workbooks (no CORS, 10.9 MB) and the substation names must be located against a dated OSM extract. "OID" is
what each service declares — never assumed. Every ArcGIS query asks `outSR=4326`.

| # | Role (layer id) | Authority | URL | Fields bound | Vintage · cycle | Empty state | Traps |
|---|---|---|---|---|---|---|---|
| D1 | **Solar resource potential basemap** (`solar-rpb`) | CEC (2026-27 busbar cycle) | `https://services3.arcgis.com/bWPjFyq029ChCGur/ArcGIS/rest/services/Solar_Technical_Resource_Potential_Maps/FeatureServer/0` | count only · OID `OBJECTID` · polygon, **1 feature** | `lastEditDate` 2026-08-10; item description names the cycle; annual (busbar cycle) | *none* / *outside* / *not answered* (§2.6) | T1 T2 T3 T4 |
| D2 | **Solar lower-implication land** (Core TRP) (`solar-trp`) — the headline lane | CEC | `…/Solar_Technical_Resource_Potential_Maps/FeatureServer/1` | count only · OID `OBJECTID` · polygon, 1 feature | as D1 | as D1 | T1 T2 T3 T4 |
| D3 | **Wind resource potential basemap** (`wind-rpb`) | CEC | `…/Wind_Technical_Resource_Potential_Maps/FeatureServer/0` | count only · OID `OBJECTID` · 1 feature | `lastEditDate` 2026-08-10 | as D1 | T1 T3 T4 |
| D4 | **Wind lower-implication land** (`wind-trp`) | CEC | `…/Wind_Technical_Resource_Potential_Maps/FeatureServer/1` | count only · OID `OBJECTID` · 1 feature | `lastEditDate` 2026-08-10 | as D1 | T1 T3 T4 |
| D5 | **Draft base exclusions, solar, 2026-27** (`solar-baseexcl`) | CEC | `…/Draft_Base_Exclusions_Solar_for_2026_2027_IRP/FeatureServer/0` | count only · OID `OBJECTID` · 1 feature | `lastEditDate` 2025-11-12 · labelled *draft* | as D1 | T3 T4 |
| D6 | **Existing-projects mask** (`existing-mask`) | CEC (2026-27 busbar mapping) | `…/Existing_Projects_Mask_for_2026_2027_Busbar_Mapping/FeatureServer/0` (solar, 2,783) · `/1` (wind, 24) | count only · `Name` `Acres` · OID `OBJECTID` | `lastEditDate` 2025-11-12 | *none* = no existing project mapped in the box | T3 T4 |
| D7 | **Critical habitat screen (draft)** (`crithab`) | CEC (from USFWS designations) | `…/Draft_Critical_Habitat_Screen_for_IRP/FeatureServer/0` | count; on selection `comname` `sciname` `status` · OID `OBJECTID` · 127 | `lastEditDate` 2025-09-18 · draft | *none* | T3 T4 |
| D8 | **CEC transmission lines** (`cec-tx`) | CEC | `https://services3.arcgis.com/bWPjFyq029ChCGur/arcgis/rest/services/Transmission_Line/FeatureServer/2` `where kV_Sort >= 220` | `Name` `kV` (String) `kV_Sort` `Owner` `Status` · OID `OBJECTID` · polyline | `lastEditDate` 2026-10-29 (§4.1) | *"no published ≥ 220 kV line within 25 km"* | T5 |
| D9 | **Large-scale PV facilities** (`uspvdb`) | USGS / LBNL (USPVDB) | `https://energy.usgs.gov/arcgis/rest/services/Hosted/uspvdbDyn/FeatureServer/0` | `p_name` `p_year` `p_cap_ac` `p_cap_dc` `p_img_date` `p_county` `p_state` · OID **`objectid`** (lower case) · polygon | `lastEditDate` 2026-09-13; per row `p_year`, `p_img_date` | 0 within 5 km = *none* | T6 |
| D10 | **Wind turbines** (`uswtdb`) | USGS / LBNL / ACP (USWTDB) | `https://energy.usgs.gov/arcgis/rest/services/Hosted/uswtdbDyn/FeatureServer/0` | `p_name` `p_year` `p_cap` `t_cap` `t_img_date` `t_state` · OID **`objectid`** · point | `lastEditDate` 2026-09-28 | 0 within 5 km = *none* | T6 |
| X1 | **CPUC busbar rows** (`busbars`, build-time extract) | CPUC Energy Division — final dashboard, 2026-27 TPP base case | `final-compact-dashboard-for-the-decision-26-27-bc.xlsx` (URL §4.6) → `app/data/busbars.json` + `.meta.json` | sheet `Res_by_Sub_Mapping` (2036 + 2041, solar / wind FCDS + EODS, *Total (Generic & In-Dev)*) · sheet `2036_Criteria_Alignment` (levels) | README *"Date: 2-24-2026"*; annual | a row with 0 MW is *"0 MW mapped"* | T7 T9 |
| X2 | **CEC acres around a substation** (`busbar-acres`, build-time extract) | CEC staff via CPUC — land-use and environmental screens data, 2026-27 TPP (updated 2025-12-10) | `land-use_and_environmental_screens_data_26-27_tpp_updated.xlsx` (URL §4.6) → `app/data/busbar-acres.json` | sheets `Solar_Land_5mi` … `_20mi`, `Wind_LandUse_10mi` …: `IRP_Substation_Name` `RPB_Acres` `TRP_Acres` `Perc_TRP` `High_Implication_Acres` | 2025-12-10 | substation not in the workbook ⇒ *"not in the CEC workbook"* | T9 |
| X3 | **OSM substations** (`osm-substations`, build-time extract) | OpenStreetMap contributors (ODbL 1.0) | Overpass `area["ISO3166-2"="US-CA"]` `power=substation` (nodes; ways and relations as centroids) → `app/data/substations.geojson` + `.meta.json` | `name` `operator` `voltage` | `osmBase`; re-extract at build | — (used only to locate X1 names) | T7 T10 |
| A1 | **CEC substations** — cited absence | CEC | `https://services3.arcgis.com/bWPjFyq029ChCGur/arcgis/rest/services/Substation/FeatureServer/0` | — | token-gated | *"restricted by the publisher — not shown"* | T7 |
| A2 | **USPVDB map service** — not bound | USGS | `https://energy.usgs.gov/arcgis/rest/services/uspvdb/uspvdbDyn/MapServer` | — | 499 *Token Required* | — (D9 is the open twin) | T6 |
| A3 | **Global Wind Atlas** — cited absence | DTU / World Bank Group | `https://globalwindatlas.info/api/gis/country/USA/wind-speed/100` | — | 751 MB BigTIFF, no CORS; no point API | *"Wind resource — not available in this app"* | T11 |
| A5 | **Global Solar Atlas point service** — not bound (terms) | Global Solar Atlas 2.2 (World Bank Group / Solargis) | `https://api.globalsolaratlas.info/data/lta?loc=<lat>,<lon>` | (measured only, §4.4: `annual.data.PVOUT_csi`, `annual.metadata`) | layers 2.2.68 · updated 2026-04-01 | *"Solar resource — not available in this app"* + a link to the atlas | T8 |
| A4 | **CEC screen polygons** — cited absence (drawing only) | CEC | D1–D5 geometry | — | HTTP 504 on any geometry query | *"Screen polygons — not drawn"* (§2.6) | T1 |

**Not bound, and why.** The 2023 screen set (`BaseExclusions_Solar_v2`, `ProtectedAreas_Solar`,
`Technoeconomic_Exclusion_Solar`, edited 2023-10 → 2024-01) — superseded by the 2026-27 layers; the app reads
one cycle. `Draft_Protected_Areas_Exclusion_Wind_for_IRP` — its layer is a **solar** layer under a wind
service name (T12); the protected-area screen is already inside D2/D4. The intactness screen and the
2025 parcelization, cropland and burn-probability layers — the CPUC's per-busbar levels already carry them
(X1), and a per-site intactness value would be a new score. `Solar_Footprints_V2` (CEC, "Updated August
2023") — its substation-distance columns use HIFLD substations; D9 is the dated public facility register.
Draft wind base exclusions — not probed by this recipe (a lead for a later release). The CAISO queue — not
read by this app (the sector's DER app carries the queue question).

**Proprietary lane (the customer's own).** The **shortlist** — placed by click / drag or imported CSV /
GeoJSON, with keep / drop and a note per site, held in this browser only, labelled "local — not shared".
**No seeded lane.**

## 4. Verify — commands and literal responses

Re-probed for this recipe on **2026-11-11, 12:17–12:29Z**. Every call was read-only and sent `Origin:
http://localhost:8114` and `Referer: http://localhost:8114/`. ArcGIS queries ran **serially**: 103 calls, median
0.77 s, max 11.63 s, none needed a retry. The same sources were first read 11:45–12:05Z the same day, and every
value below matches that read unless marked. Responses are trimmed to the fields named and otherwise not edited.
Base `CEC = https://services3.arcgis.com/bWPjFyq029ChCGur/ArcGIS/rest/services`.

### 4.1 Identity, OID, count and CORS — every bound ArcGIS layer

```
$ curl -s -H 'Origin: http://localhost:8114' "$CEC/Solar_Technical_Resource_Potential_Maps/FeatureServer/0?f=json"   # 12:17:48Z 0.94 s
HTTP 200  access-control-allow-origin: *
{"name": "solarRPB_10082025_EP_CLEANED", "geometryType": "esriGeometryPolygon", "objectIdField": "OBJECTID",
 "supportedQueryFormats": "JSON, geoJSON, PBF", "editingInfo.lastEditDate": 1786383319367}   (= 2026-08-10T17:35:19Z)
$ curl -s … "$CEC/Solar_Technical_Resource_Potential_Maps/FeatureServer/0/query?where=1%3D1&returnCountOnly=true&f=json"
{"count":1}
$ curl -s … "$CEC/Solar_Technical_Resource_Potential_Maps/FeatureServer/1?f=json"                                  # 12:17:50Z
HTTP 200  access-control-allow-origin: *
{"name": "solarCoreTRP_OOSCorrect07272026D", "geometryType": "esriGeometryPolygon", "objectIdField": "OBJECTID",
 "editingInfo.lastEditDate": 1786383102782}   (= 2026-08-10T17:31:42Z)             count {"count":1}
$ … Wind_Technical_Resource_Potential_Maps/FeatureServer/0?f=json
{"name": "WindRPB_10082025_EP_CLEANED", "objectIdField": "OBJECTID"}  lastEdit 2026-08-10T16:33:39Z · count 1
$ … Wind_Technical_Resource_Potential_Maps/FeatureServer/1?f=json
{"name": "windCoreTRP_02112026_AZCANV_EP_CLEANED", "objectIdField": "OBJECTID"}  lastEdit 2026-08-10T16:58:49Z · count 1
$ … Draft_Base_Exclusions_Solar_for_2026_2027_IRP/FeatureServer/0?f=json
{"name": "BE_SolarFinalEP_RSLV_11122025", "objectIdField": "OBJECTID"}  lastEdit 2025-11-12T16:41:50Z · count 1
$ … Existing_Projects_Mask_for_2026_2027_Busbar_Mapping/FeatureServer/0  → "Screen_Existing_Solar_06272025" · count 2783
$ … Existing_Projects_Mask_for_2026_2027_Busbar_Mapping/FeatureServer/1  → "Screen_Existing_Wind_06272025"  · count 24 · lastEdit 2025-11-12T17:03:32Z
$ … Draft_Critical_Habitat_Screen_for_IRP/FeatureServer/0 → "critHab_ClipCA" · count 127 · lastEdit 2025-09-18T20:30:45Z
    fields include comname, sciname, status, listing_st, pubdate, effectdate
$ … Transmission_Line/FeatureServer/2?f=json
HTTP 200  access-control-allow-origin: *
{"name": "TransmissionLine_CEC", "geometryType": "esriGeometryPolyline", "objectIdField": "OBJECTID",
 "editingInfo.lastEditDate": 1793291879634, "fields_n": 20}   (= 2026-10-29T16:37:59Z) · count 6838
 Status distinct [null, "Closed", "Operational", "Proposed", "Unknown"] · kV_Sort min 33, max 500 (6,810 non-null)
 kV is a String: "500", "230", "500DC"
$ curl -s … 'https://energy.usgs.gov/arcgis/rest/services/Hosted/uspvdbDyn/FeatureServer/0?f=json'               # 12:19:15Z
HTTP 200  access-control-allow-origin: http://localhost:8114
{"name": "U.S. Large-Scale Solar Photovoltaic Database", "geometryType": "esriGeometryPolygon", "objectIdField": "objectid"}
 lastEdit 2026-09-13T23:14:24Z · count {"count":6611}
 where p_state='CA' outStatistics → {"n": 893, "cap": 22881.3, "maxyear": 2025}
$ curl -s … 'https://energy.usgs.gov/arcgis/rest/services/uspvdb/uspvdbDyn/MapServer?f=json'
HTTP 200  {"error":{"code":499,"message":"Token Required","details":[]}}
$ curl -s … 'https://energy.usgs.gov/arcgis/rest/services/Hosted/uswtdbDyn/FeatureServer/0?f=json'
"objectIdField": "objectid" · lastEdit 2026-09-28T20:49:19Z · count 77839 · t_state='CA' → 4947
```

*Changed since the first read:* the CEC layers now advertise `JSON, geoJSON, PBF` (the first read logged JSON
only). The size limit (T1) still applies. The CEC line layer was edited 2026-10-29 and has 6,838 features.

### 4.2 The screen answer — five demo sites, serial, Within then Intersects

Each site is a 2.3 × 2.3 km box, geodesic ± 1,150 m around its centre (`inSR=4326`,
`geometryType=esriGeometryEnvelope`, `returnCountOnly=true`).

```
$ curl -s … "$CEC/Solar_Technical_Resource_Potential_Maps/FeatureServer/0/query?where=1%3D1&geometry=-120.202789%2C36.19…
   &geometryType=esriGeometryEnvelope&inSR=4326&spatialRel=esriSpatialRelWithin&returnCountOnly=true&f=json"   # 12:18:02Z 0.53 s
HTTP 200  access-control-allow-origin: *
{"count":1}                                     ← site A within layer 0 ⇒ whole
$ … same box, layer 0, esriSpatialRelIntersects  → {"count":1}
$ … same box, layer 1, esriSpatialRelWithin      → {"count":0}     # 12:18:04Z 1.37 s
$ … same box, layer 1, esriSpatialRelIntersects  → {"count":0}     ← site A on no lower-implication land ⇒ none
$ … same box, Draft_Base_Exclusions_Solar…/0, Intersects → {"count":0}

Result (25 cells, identical to the first read):
site  centre            basemap(/0)  lower-impl.(/1)  base excl. 26  existing mask  critical habitat
A     -120.19, 36.21    whole        none             none           none           none
B     -118.30, 34.85    part         part             part           part           none
C     -115.55, 32.80    part         part             part           part           none
D     -119.85, 35.30    part         none             part           none           none
E     -117.20, 34.95    part         part             part           none           none
```

**The nesting test** (first read, 16 sub-boxes over sites B, C and E): no sub-box was inside layer 1 and outside
layer 0. Sub-box B[1,2] is inside 0 (Within 1) and outside 1 (Intersects 0). The base-excluded points Yosemite
(−119.59, 37.74), Joshua Tree (−115.90, 33.90) and Death Valley (−116.90, 36.50) are in neither layer. So layer 1
⊂ layer 0 inside California (T2).

### 4.3 The other per-site lanes

```
$ curl -s … "$CEC/Transmission_Line/FeatureServer/2/query?where=kV_Sort%3E%3D220&geometry=-120.19%2C36.21
   &geometryType=esriGeometryPoint&inSR=4326&spatialRel=esriSpatialRelIntersects&distance=6000&units=esriSRUnit_Meter
   &outFields=*&returnGeometry=true&outSR=4326&f=json"                                                          # 12:19:07Z 0.68 s
HTTP 200  access-control-allow-origin: *
{"n_features": 4, "attrs": [{"OBJECTID": 6704, "Name": "WAPA 500kV", "kV": "500", "kV_Sort": 500, "Owner": "WAPA",
  "Status": "Operational", "TLine_Name": "Los Banos - Gates", …}, …]}
geodesic minimum, centre → each returned polyline (densified ≤ 20 m):
A 648 m PG&E 500 kV Operational · B 796 m SCE 220 kV Operational · C 720 m IID 230 kV Operational
D 2,597 m PG&E 500 kV Operational · E 4,946 m LADWP 500 kV Operational
(first read: 647 · 794 · 720 · 2,598 · 4,958 m — within 12 m)
the site-B query also returned {"Name": "LADWP 500kV DC", "kV": "500DC", "kV_Sort": 500, …}

$ curl -s … 'https://energy.usgs.gov/arcgis/rest/services/Hosted/uspvdbDyn/FeatureServer/0/query?geometry=-118.30,34.85
   &geometryType=esriGeometryPoint&inSR=4326&distance=5000&units=esriSRUnit_Meter&outStatistics=[count objectid, sum p_cap_ac]&f=json'
per site, within 5 km: A 0 · B 8 / 1,213.6 MWac · C 1 / 20 · D 1 / 250 · E 0
```

### 4.4 Resource — measured, not bound

```
$ curl -s -H 'Origin: http://localhost:8114' 'https://api.globalsolaratlas.info/data/lta?loc=36.21,-120.19'   # 12:20:38Z 1.16 s
HTTP 200  access-control-allow-origin: *
{"annual": {"data": {"PVOUT_csi": 1828.488…, "GHI": 2029.273…, …},
 "metadata": {"version": {"data": "1.7"}, "layers": {"PVOUT_csi": {"method": "PV simulation model",
  "period": {"from": "satregion", "to": "2025"}, "updated": "2026-04-01", "version": "2.2.68", "unit": "kWh/kWp"}, …}}}}
PVOUT_csi: A 1,828.49 · B 2,020.74 · C 1,934.73 · D 1,903.86 · E 2,012.54 · Sacramento (38.58, -121.49) 1,749.58

$ curl -s 'https://globalsolaratlas.info/support/terms-of-use'      → 200, 58,154 B, the same empty app shell as /support/api
$ curl -s 'https://api.globalsolaratlas.info/cms/terms-of-use'     # 12:26:16Z
HTTP 200  access-control-allow-origin: *
"The Works are licensed under the Creative Commons 4.0 Attribution International license, CC BY 4.0 , except where
 expressly stated that another license applies"
"Additionally, you agree not to: … Use any robot, spider or other automatic device, process or means to access the
 GSA App for any purpose, including monitoring or copying any of the material on the GSA App; …"
"It is strongly advised that the data be limited to use in informing policy discussions on the subject, and/or in
 creating services that better educate on the solar resource … neither Solargis nor the World Bank Group will be
 liable for any damages related to the use of the maps for financial commitments or any similar cases."
$ curl -s 'https://api.globalsolaratlas.info/cms/api'              → 200 {}   (no API terms page)

$ curl -sI 'https://globalwindatlas.info/api/gis/country/USA/wind-speed/100'   (first read)
302 → https://gwa.cdn.nazkamapps.com/country_tifs_v4/USA_wind-speed_100m.tif
HEAD → 200 image/tiff · Content-Length 751377972 · Last-Modified 2025-06-12 · no access-control-allow-origin
bytes 0-3 "II+\0" (BigTIFF) · …/api/gwa/custom/windSpeed?lat=…&lon=…&height=100 → 400
```

### 4.5 The demo inputs and the headline

The five sites of §4.2, project type **solar**. Each busbar distance is straight-line from the site centre to the
OSM substation point that carries the CPUC name (X3 + the §5.2 match). First read, 11:53Z:

```
site  located busbars with 2036 solar ≤ 20 mi (nearest first)
A     Gates 5.9 mi (873.5 MW) · Henrietta 16.2 (45)
B     Whirlwind 7.8 (2,705) · Antelope 11.3 (713) · Windhub 12.8 (1,173)
C     Imperial Valley 11.2 (1,057)
D     none located
E     Kramer 19.6 (274)
none of the five has a located busbar ≤ 5 mi (solar band 1)
```

**The headline these rows must produce:** *"Of your 5 sites, 3 sit partly on land the State's 2026-27 screen
counts as lower-implication; 2 sit on none of it. No site has a located busbar within the CPUC's 5-mile band."*
(B, C and E are *part*; A and D are *none*; no site is *whole*.)

### 4.6 The build-time extracts — the CPUC workbooks

Base `CPUC = https://www.cpuc.ca.gov/-/media/cpuc-website/divisions/energy-division/documents/integrated-resource-plan-and-long-term-procurement-plan/2024-2026-irp-cycle-events-and-materials/assumptions-for-the-2026-2027-tpp`
(linked from the CPUC page *Assumptions for the 2026-2027 TPP*).

```
$ curl -sI "$CPUC/final-compact-dashboard-for-the-decision-26-27-bc.xlsx"                       # 12:26:58Z
HTTP 200  access-control-allow-origin: (none)
content-length 10974495 · last-modified Tue, 24 Feb 2026 20:27:41 GMT · content-type application/vnd.openxmlformats-officedocument.spreadsheetml.sheet
$ curl -sI "$CPUC/land-use_and_environmental_screens_data_26-27_tpp_updated.xlsx"               # 12:27:00Z
HTTP 200  access-control-allow-origin: (none)
content-length 2640274 · last-modified Wed, 17 Dec 2025 01:34:13 GMT
(the older path …/integrated-resource-plan-and-long-term-procurement-plan-irp-ltpp/2025-2026-irp-cycle-events-and-materials/… → 404)

dashboard parsed (openpyxl 3.1.5), sheet Res_by_Sub_Mapping, "Total (Generic & In-Dev) Resources 2036", Solar:
 FCDS 25,293.7 + EODS 22,051.2 = 47,344.9 MW on 99 rows / 87 names
 PG&E FRESNO  Gates            230  FCDS 166   EODS 477.5  = 643.5
 PG&E FRESNO  Gates            500  FCDS 230   EODS 0      = 230.0
 SDGE         Imperial Valley  230  FCDS 375   EODS 482    = 857.0      500 → 200.0
 SCE NOL      Kramer           115  = 4.0                               230 → 270.0
 SCE Northern Whirlwind        230  FCDS 1485  EODS 188    = 1,673.0    500 → 1,032.0
sheet 2036_Criteria_Alignment, Gates 230, Resource Type "Solar":
 {"FCDS Alignment pre-upgrades": 5, "Final FCDS Alignment w/ Upgrade": 2, "Interconnection Upgrades": 4,
  "Distance to interconnection": 1, "Voltage Interconnection": 1, "Core Screen Criteria Alignment Level": 2,
  "Parcelization Criteria Alignment Level": 2, "Cropland Index Criteria Alignment Level": 2,
  "Overdrafted Basin Criteria Alignment Level": 1, "Fire Threat Criteria Alignment Level": 1,
  "Intactness Criteria Alignment": 1, "Wetlands Criteria Alignment": 1, "Notes": "Flags are due to in-development resources"}
 wind rows for Gates carry "Core Screen Criteria Alignment Level": "N/A"  ⇒ render "N/A (as published)", never blank
land-use workbook (first read), Solar_Land_10mi: Gates RPB 164,348 · TRP 21,960 (13.4 %) · Whirlwind 148,368 · 56,815 (38.3 %)
 · Imperial Valley 61,194 · 11,017 (18.0 %) · Kramer 23,772 · 975 (4.1 %)
OSM name match (first read): 36 of 87 names located, 19,249.5 MW (40.7 %); not located e.g. Arco, Bakersfield,
 Cielo Azul, Hoodoo Wash, Eldorado, every "New Sub - … (Proposed)"
```

*Note:* the land-use workbook's `Last-Modified` (2025-12-17) is a week later than the date the CPUC page gives
(2025-12-10). The chip uses the page's date of record and shows the fetch date beside it.

### 4.7 Traps

- **T1 — The screen is one statewide polygon; its geometry cannot be fetched.** Each of D1–D5 has
  `count 1`. A geometry query for a 0.3° box returns **HTTP 504** with `quantizationParameters` and with
  `maxAllowableOffset`; the layer advertises `JSON, geoJSON, PBF` (§4.1), but the size, not the format, is the limit. Count-only answers in 0.4–16 s. So the app
  asks the publisher's spatial test per site and **draws no screen polygon** (A4). The Hub bulk export sat at
  "Pending" / "PagingData" and later returned no `resultUrl`; nothing in the build depends on it.
- **T2 — The publisher's web map titles the two solar layers the wrong way round.** The CEC web map
  `584d16367aaa42119afcd78148868bf0` titles layer 1 *"Total Resource Potential (Solar, Resource Potential
  Basemap)"* and layer 0 *"Lower Implication Land (Solar)"*. The layer names (`solarRPB…` on 0,
  `solarCoreTRP…` on 1) and the nesting test say the reverse: no sub-box was found inside layer 1 and outside
  layer 0; boxes inside 0 and outside 1 exist; site A is whole in 0 and none in 1 and not base-excluded. Bind
  by the layer name; the live suite re-runs the nesting test. Layer 1's larger `Area_Acres` (49.2 M vs 35.5 M)
  is its wider out-of-state extent (to −108.14°).
- **T3 — `esriSpatialRelWithin` means "the query geometry is within the feature"** on this server: a small
  box inside a statewide polygon answers `{"count":1}`. *whole* = Within ≥ 1; *part* = Intersects ≥ 1 and not
  whole.
- **T4 — Parallel count-only queries fail.** Twelve in parallel on D1 / D2 returned an error body without
  `count` about 40 % of the time; serial calls answered. One request in flight, three tries, and an unanswered
  query is *not answered*, never *none*.
- **T5 — CEC line voltage is a string.** `kV` is a String (e.g. `"500"`); filter and class on the numeric
  `kV_Sort`. Read `Status` and dash non-operational lines; the nearest line is the nearest **operational**
  one.
- **T6 — USPVDB: lower-case OID, a gated twin and bare county names.** The hosted feature service declares
  `objectIdField: "objectid"`; the map service twin answers `499 Token Required` inside HTTP 200 and is never
  bound; `p_county` is bare (`"Kern"`), so `p_county='Kern County'` returns 0.
- **T7 — The CPUC's busbar list has no coordinates, and the CEC's substation locations are gated.** The
  dashboard and the land-use workbook name substations only; the workbook's `OBJECTID` is *"from the GIS source
  data of substation locations"*, which is the token-gated CEC layer (A1). Locate by a **unique normalised name
  match** against the dated OSM extract (31 of 87 names, 2026-11-11 extract); everything else is *not located*. Never infer a
  location from the radius sheets.
- **T8 — The atlas point service is the atlas site's internal API, and its terms forbid automatic access.** It answers keyless with
  `Access-Control-Allow-Origin: *` and a version and date, so it passes every behavioural keyless check. But the
  `/support/terms-of-use` page is an empty browser-rendered shell; the text is served from
  `api.globalsolaratlas.info/cms/terms-of-use`, and it forbids *"any robot, spider or other automatic device,
  process or means to access the GSA App"*. Keyless is not the same as permitted: read the terms the way the
  site's own script reads them before binding. Not bound (§2 (a)). (The value key is `PVOUT_csi`, and the
  version sits under `annual.metadata`.)
- **T9 — The busbar dashboard has broken sheets and multi-voltage names.** `Summary_Remapping_PD` carries
  `#REF!` cells — never read it. A substation can appear at two voltages (Gates 230 kV 643.5 MW and Gates 500 kV
  230 MW): MW per name is the sum of its rows; the levels are per row.
- **T10 — Overpass rejects a browser User-Agent with 406.** The extract runs from Node with a plain script
  User-Agent and falls back to the two mirrors.
- **T11 — The Global Wind Atlas publishes no point value a browser can read.** The country raster is a 751 MB
  BigTIFF on a CDN with no CORS header; the point endpoints tried return 400 or 404.
- **T12 — A service named "Wind" can hold a solar layer.** `Draft_Protected_Areas_Exclusion_Wind_for_IRP/0` is
  named `PALSolarRESOLV09172025`, and the web map titles it *"Protected Areas Exclusion (Solar)"*. Bind by the
  layer name, never the service name.

## 5. Build steps — the house vanilla pattern

Path: **house vanilla** (`strata/docs/guide/building-apps.md` §1) — no React, no bundler, no key. Port
**8114** (the sector's range is 8110–8119; the browser suite's CDP port is **9114** = app port + 1000).

### 5.0 Guided wizard — the answers that set the defaults

| Question | Default |
|---|---|
| Project type | Solar |
| Site size on click | 2.3 × 2.3 km box (≈ 1,300 acres); drag for any box; import keeps polygons |
| Line voltage floor | ≥ 220 kV (`kV_Sort`) |
| Busbar search | 20 mi solar · 30 mi wind (the CPUC's outer bands) |
| PV / turbine search | 5 km |
| Opening view | California (`[-119.4, 37.2]`, z 5.6) with the located busbars and ≥ 220 kV lines |
| Solar resource lane | off (`RESOURCE_LANE = "off"`, §2 (a)); `"extract"` only if the user rules (ii) |
| Theme | light |

### 5.1 Prerequisites and vendoring

`cd strata && pnpm install && pnpm -r build`, then `node strata/packages/map-controls/scripts/vendor.mjs <app>`
and `node strata/packages/map-controls/scripts/check-drift.mjs <app>` → **OK** (both take the app folder; the
script writes `<app>/map-controls/` itself).

### 5.2 Build-time extracts (once per release)

`app/build-extracts.mjs` (Node; an xlsx is a zip of XML — read it with a small zip + XML reader, or DuckDB's
excel extension run locally; nothing is fetched at runtime):

1. **X1** — download the dashboard (§4.6 URL; fail on any status other than 200 or a size under 5 MB). Read
   the README date (*"Date: 2-24-2026"* → `asOf`). From `Res_by_Sub_Mapping`, keep the *Total (Generic &
   In-Dev) Resources* columns for 2036 and 2041, solar and wind, FCDS + EODS, one row per substation ×
   voltage; drop rows with 0 MW in all four. From `2036_Criteria_Alignment` (and `2041_…`) join the published
   levels by substation + voltage + resource. **Never read `Summary_Remapping_PD`** (it carries `#REF!`
   cells, T9). The build **fails** unless the 2036 solar total equals the sheet's own total row (47,344.9 MW
   on 2026-11-11) and the row count is printed.
2. **X3** — POST the Overpass query to `overpass-api.de` with a plain script User-Agent (T10), falling back to
   the two mirrors; nodes as points, ways and relations as centroids; write `substations.geojson` + `.meta.json`
   (`extractedAt`, `osmBase`, `count`, `licence: "ODbL 1.0"`, `attribution: "© OpenStreetMap contributors"`).
   The build **fails** if fewer than 3,500 CA substations come back.
3. **Locate X1 by name** (T7). Normalise both names (upper case; strip "SUBSTATION", "SUB", "SS", voltage
   suffixes and punctuation). A CPUC name is **located** only when exactly one OSM substation has the same
   normalised name; zero ⇒ *"not located"*; two or more ⇒ *"not located — ambiguous (k OSM matches)"*. Every
   "New Sub … (Proposed)" row is *not located* by rule. Write the OSM id, the match rule and the OSM point into
   `busbars.json`; never move a point. `.meta.json` records `namesTotal`, `namesLocated`, `mwLocated`,
   `mwTotal` (2026-11-11: 87 · 31 · 16,359.5 · 47,344.9; the 36 of a first read counted Jefferson, Midway, Red Bluff and Magunden/Tesla, which the strict rule marks ambiguous).
4. **X2** — download the land-use workbook; from each `Solar_Land_<r>mi` / `Wind_LandUse_<r>mi` sheet keep
   `IRP_Substation_Name`, `RPB_Acres`, `TRP_Acres`, `Perc_TRP`, `High_Implication_Acres`,
   `Perc_HighImplication`; join to X1 on `IRP_Substation_Name`; an X1 row with no X2 row is *"not in the CEC
   workbook"*. Never derive a substation location from these columns (SR-7).

### 5.3 Files

```
app/
  index.html          shell: header · notice · chips · map · detail · table (Sites | Busbars); tokens §2.3
  siting.mjs          domain, DOM-free: site box, screen answer (whole/part/none/outside/not answered),
                      serial query queue with retry, nearest line, PV/turbines within 5 km, atlas read,
                      busbars in range, the headline, lane chips, draft rows, FORBIDDEN words
  layers.mjs          ESRI Web Map JSON for D8–D10 + X1/X3 + sites + bands (+ drawingInfo per §2.3), LayerDescriptors
  table.mjs           the two tables + state-cell renderer (§2.8)
  print.mjs           the print-sheet composer (pure: DRAFT corner / diagonal / footer, not-of-record, CEC sentence)
  server.mjs          static server, port 8114 (a busy port steps to 8118 at most), opens no sockets
  build-extracts.mjs  §5.2
  capture-fixtures.mjs  re-captures test-fixtures/ (section4 · demo-sites) from the live services
  data/               busbars.json(+meta) · busbar-acres.json · substations.geojson(+meta)
  map-controls/       vendored
  test-siting.mjs     LIVE suite
  test-render.mjs     OFFLINE suite
  drive.mjs           BROWSER suite (CDP 9114)
  README.md · shots/
```

### 5.4 `siting.mjs` — the domain

`siteBox(lon, lat, sideM = 2300)` (geodesic half-side) · `screenAnswer(layer, geom, net)` → `whole | part |
none | outside | not_answered` (Within then Intersects, count-only, T3) · `queue` (one request in flight, 3
tries, 1 s / 3 s back-off, T4) · `screenLayers(type)` (solar D1 D2 D5 D6/0 D7 · wind D3 D4 D6/1 D7) ·
`nearestLine(centre, net)` (6 km, then 25 km; geodesic point-to-polyline) · `pvNear(centre, type, net)` (D9 /
D10, 5 km, count + MW) · `resource(centre)` (`off` ⇒ `not_available`; `extract` ⇒ nearest dated grid
point, never a network call to the atlas) · `busbarsNear(centre, type, busbars)` (located rows, MW > 0, ≤ 20 / 30 mi, nearest first) ·
`headline(rows, type)` · `laneChip(meta, fetched)` (built from each response's own date) · `draftRows(sites)` ·
`FORBIDDEN = ["suitable", "developable", "approved", "can connect", "deliverable", "best site", "score",
"rank", "encroachment"]`. Every network call through an injectable `net.fetch`.

### 5.5 `layers.mjs` — the map spec

`operationalLayers` top-first: `flash` · `selected` · `sites` (local, fill by state) · `bands` (selected
busbar) · `busbars` (X1 located, size by MW for the type) · `uswtdb` (wind, z ≥ 10) · `uspvdb` (z ≥ 9) ·
`crithab-site` (selected site only) · `cec-tx`. Each with `drawingInfo` (genuine ESRI `simple` / `classBreaks`
renderers per §2.3; `esriSMSCircle` / `esriSMSTriangle`, no `esriSMSPath`) and a `popupInfo` naming
publisher, vintage and evidence state. `baseMap`: `vt-gray`. `initialState.viewpoint` per §5.0. D8 loads
`kV_Sort >= 220` for the whole state once (paged by `resultOffset`, deduped by OID) and `< 220 kV` per view
from z 9. D9 / D10 load per view at their zoom floors.

### 5.6 The tables and the detail

The Sites table rebuilds on any change of sites or type; screening runs only for rows that changed (a moved
site re-screens; a keep / drop mark does not). Rows sort by any column; the default order is the order the
sites were added. The state filter (`all · whole · part · none · outside · not answered`) is the table's own and is
labelled *"showing k of n sites"* — the headline always counts all n. The Busbars tab sorts by MW; its footer
carries the located count from `busbars.meta.json`. Selecting a row selects on the map and in the detail; a
second click on the same row (or feature) releases all three. A busbar name with several voltage rows
(Gates 230 / 500) is one map point and several rows; selecting the point selects every row of the name.

### 5.7 The draft

**"Draft site screen — for your land committee pack"**: `sites.csv`, `busbars-near-sites.csv`,
`sites.geojson` and the print sheet (§2.6). Both CSVs open with `# DRAFT — not a filing / not a study` and the
not-of-record line; the print sheet carries the tag as corner, diagonal and footer, `position:fixed` so it
repeats on every page, and each site block carries it too. The CPUC and CEC citations and *"© OpenStreetMap contributors (ODbL)
— busbar points located by name"* print on every sheet.

### 5.8 Local state

The shortlist (name, geometry, keep / drop, note) and the last project type in `localStorage` (try/catch; the
app works without it), labelled "local — not shared" wherever shown, exported only through the draft. Import
accepts CSV (`name,lat,lon` or `name,lon,lat` by header) and GeoJSON points or polygons; rows that do not
parse are listed, never dropped silently. Screen answers are **not** persisted: a reload re-screens, so a
stale answer never survives a new publication.

### 5.9 Run

`node app/build-extracts.mjs` (once) → `node app/server.mjs` → `http://localhost:8114/`. `node
app/test-siting.mjs` (live) · `node app/test-render.mjs` (offline) · `node app/server.mjs 8114 &` then
`CDP_PORT=9114 node app/drive.mjs 8114` (browser). Host Node v20 is enough.

## 6. Verify the app

**Offline suite (`test-render.mjs`)** — boots the shipped modules against a DOM + MapLibre stub on fixtures
cut from §4: `screenAnswer` returns *whole · part · none · outside · not answered* for the five fixture
responses (an error body after 3 tries ⇒ *not answered*, never *none*); the queue never has two requests in
flight; the solar lower-implication lane is bound to layer 1 by name and the fixture nesting rows (T2), never
by a web-map title; site A's fixture row reproduces **whole · none · none · none · none · resource not available ·
648 m PG&E 500 kV · Gates 5.9 mi 873.5 MW**; the headline for the five fixture rows reproduces **"Of your 5 sites, 3 sit
partly on land the State's 2026-27 screen counts as lower-implication; 2 sit on none of it. No site has a
located busbar within the CPUC's 5-mile band."**; site D reads *"no located busbar within 20 mi"*; wind type ⇒
the wind bands 10 / 15 / 30 mi; `RESOURCE_LANE = "off"` ⇒ the resource cell's designed state for both
types and nothing else changes; no runtime file names `globalsolaratlas`'s API host; an unlocated busbar has no distance and no map point; a busbar row
with 0 MW draws *"0 MW mapped"*; a chip fed an older date shows that date (built from the response, not a
constant); no word in `FORBIDDEN` in any computed output; the not-of-record line in the DOM and in both CSV
headers; the watermark in the print composer; no "Level" printed against a site; OpenFreeMap absent from every
URL in the spec; every evidence state has a swatch and a citation; the legend filter hides / isolates / clears
sites on the map with the headline unchanged.

**Live suite (`test-siting.mjs`)** — for D1–D10: name, OID, geometry type, count and `lastEditDate` as in §4
(a count move of more than 5 % or a new layer name fails loudly so a person re-reads §4); CORS for `Origin:
http://localhost:8114`; **the nesting test re-run** on site A (whole in D1, none in D2) and on a sub-box of
site B (in D1, outside D2) — if it ever inverts, the binding fails (T2); the five demo sites re-screened
**serially** with their states and the headline printed (the headline asserted only as *"3 part · 2 none · no
busbar ≤ 5 mi"* while §4.5 holds; a change prints the new sentence and fails); no request to the atlas API host appears
in any runtime file (A5); A2 still gated is printed, not
failed; X1 / X2 / X3 metadata present and dated, the X1 2036 solar total equal to its sheet total; the CPUC
2027-28 dashboard probe reads the **pinned** page `CYCLE_NEXT.page` (`…/long-term-procurement-planning/2024-27-irp-cycle-events-and-materials/assumptions-for-the-2027-2028-tpp`), lists its `27_28*dashboard*.xlsx` links, and passes while the stage is still *proposed* (no `decision`/`final` file) and the file's Last-Modified is 2026-10-12; an adopted file fails the run and the 2026-27 lane turns *superseded* (never HEAD a guessed file name — two guessed names 404'd while the real file was on the page, EN.22).

**Browser suite (`drive.mjs`, CDP 9114, one at a time in the sector)** — first paint: the map on California
with ≥ 220 kV lines and the located busbars, the chips and the notice visible; `runMapControlsConformance({
tools: { search: true }, expect: { minLayers: 6, scale: { units: "both" } } })`; nothing covers the cluster or its drawer
(bounding boxes); the detail and the table resize by drag and arrow keys; *＋ Add site* places one box and the
map returns to identify; the screen runs one query at a time (the network log never shows two CEC queries in
flight); Esc order popup → search → drawer → Add-site mode → busbar selection → site selection → table filter →
legend filter; the legend filter by real clicks (hide · shift-click isolate · Esc clears; the headline
unchanged); a second click on a row or feature releases it; light ↔ dark swaps `vt-gray` ↔ `vt-gray-dark`, the
map mounts on `vt-gray` and the *Follow the theme* switch reads on; contrast re-measured ≥ 4.5:1 in both modes;
no request to OpenFreeMap, to A1, to A2 or to the atlas API host (A5) in the network log; phone width 390 px without horizontal page
scroll (the table scrolls inside its sheet only).

**Demo path (in the browser, screenshots looked at).** (1) Open → California; the Busbars tab reads 99 rows /
87 names / 47,344.9 MW and *"31 of 87 names located"*; the chips read the CEC, CPUC, line and USPVDB
dates. (2) Import the five demo sites (§4.5) as solar → the table fills row by row; the headline reads the §4.5
sentence; site A reads whole / none / resource not available / 648 m / Gates 5.9 mi; select Gates on the map → the bands draw
at 5 / 10 / 15 / 20 mi with the caption, the detail shows FCDS 5 → 2, distance 1, Core Screen 2 and 21,960 acres
(13.4 %) at 10 mi; site D reads *"no located busbar within 20 mi"*; switch to wind → the bands become 10 / 15 / 30 mi and the sites re-screen. (3) Draft site screen →
`sites.csv`, `busbars-near-sites.csv`, `sites.geojson` and the print sheet printed to `shots/demo-3-draft.pdf`;
see the watermark, the not-of-record line, the CEC sentence and the "ask the authority" cells.

**Sector checks.** No polling timer exists (grep `setInterval` / `refreshInterval`); no computed acreage or MW
for a site (grep for arithmetic on `Acres`, `MW` or `PVOUT` other than sums of published MW within 5 km and
unit conversion); no figure without a vintage; every capped list says `+N more`; `Shape__Length` /
`Shape__Area` appear in no figure; no word in `FORBIDDEN` in any computed result; no "Level n" next to a site.

## 7. Harvest — gaps into `strata/docs/troubleshooting.md`

- **New trap — a statewide single-polygon screen cannot be drawn, but it can be asked** (T1): geometry
  queries return 504; count-only Within / Intersects answer per site.
- **New trap — a publisher's web map can title two layers the wrong way round** (T2): bind by the layer name
  and a nesting test, never by a web-map title.
- **New trap — `esriSpatialRelWithin` means *query geometry within the feature*** on ArcGIS Online hosted
  layers (T3).
- **New trap — parallel count-only queries on a heavy polygon fail ~40 % of the time** (T4): serialise, retry,
  and render *not answered*, never *none*.
- **New trap — a planning workbook publishes MW per substation with no coordinates** (T7): locate by a dated
  name match with the match rule written down, list the rest as *not located*, never guess.
- **New trap — a service named "Wind" can hold a solar layer** (T12).
- **Library gap — no evidence-state table cell** (`state-cell`, §2.8) and **no geodesic ring layer**
  (`bands`, §2.8); both app-local here.

## 8. Sources

| Source | Where it will be recorded after the E1 merge |
|---|---|
| CEC Solar / Wind Technical Resource Potential Maps, 2026-27 (D1–D4) | `.private/data_sources/data_sources_ca.md` § CEC land-use screens, 2026-27 busbar cycle |
| CEC draft base exclusions, existing-projects mask, critical habitat screen (D5–D7) | `data_sources_ca.md` § CEC land-use screens, 2026-27 busbar cycle (same entry) |
| CEC transmission lines (D8) | `data_sources_ca.md` (already recorded; re-probed here) |
| USGS USPVDB and USWTDB (D9, D10; A2 gated twin) | `.private/data_sources/data_sources_national.md` § USGS/LBNL USPVDB + USWTDB |
| Global Solar Atlas point service (A5, not bound — terms); Global Wind Atlas (A3) | `data_sources_national.md` § Global Solar Atlas point API · Global Wind Atlas rasters |
| CPUC busbar dashboard and land-use workbook, 2026-27 TPP (X1, X2) | `data_sources_ca.md` § CPUC 2026-27 TPP busbar dashboard + land-use screens workbook |
| OSM substations (X3); CEC substations (A1, gated) | `data_sources_ca.md` § OSM substations via Overpass — EN.04 |

Standards read (§1.2): CPUC Energy Division, *Methodology for Resource-to-Busbar Mapping for the Annual TPP*
(REV-2025-09-30) — Step 3B, the 10 / 40 acres per MW assumption, §8 distance bands and Core Land-Use Screen
levels · CEC, *2023 Land-Use Screens for Electric System Planning* (product page; the "not on their own"
sentence) · CPUC, *Assumptions for the 2026-2027 TPP* (page; the dated record). Named only: CAISO
interconnection process (cluster study, TPD allocation) · FERC Order 2023 · the CEC land-use screens
Commission report (2023) · the Global Solar Atlas and Global Wind Atlas methodology notes.
