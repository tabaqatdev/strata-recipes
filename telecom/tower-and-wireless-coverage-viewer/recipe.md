# Recipe — Tower & Wireless Coverage Viewer

> **§1 written TC.11 (2026-10-29); §2–§8 written TC.12 (2026-10-29).** Self-contained: builds with only
> `strata/`, `recipes/`, `WebMaps/`, `.claude/` and `.private/data_sources/data_sources_*.md`. Template
> `insets-grid` (one pane per claim kind). California, English only, read-only. **§1 correction (TC.12,
> §4.4):** the first count tested claim polygons simplified about 50 m; on the unsimplified geometry 60
> locations and 18 cells change side, so every claim-dependent figure below is the corrected one (K = 5 km:
> 119 cells · 222 locations · 160 priority, was 112 · 184 · 125).

## 1. Study

### Purpose

*"Which H3 cells in this county hold unserved or priority-unserved locations that no fixed-wireless
provider claims, and how far is each from a registered structure (straight-line)?"*

**The decision it drives:** *where the next site or lease earns its keep, and which of our own claims are
exposed to a challenge.* The decision belongs to the person who runs the network at a California
fixed-wireless operator (WISP): the VP Network or RF lead, often also the person who files the operator's
FCC Broadband Data Collection (BDC) coverage and its CASF grant applications. They choose where the next
access point, tower lease or rooftop goes, and they need to know where the operator's own claimed coverage
sits over locations the state still lists as unserved. A tower company's market team asks the same first
half of the question (where is there demand and no fixed-wireless claim near our structures) and is a
secondary user.

**What counts as "unserved" here — a §1 reshape.** The cells are counted from the **CPUC's CASF
eligible-location list**: each location is *Eligible* (below 25/3 Mbps) or *Priority Eligible* (below
10/1 Mbps), and the classes are the CPUC's own (EOY 2024, 214,121 locations). Each location falls into
exactly one H3 resolution-9 cell by its own coordinates. So no block-to-cell join rule is needed, and no
location is counted twice. The CPUC's census-block served classes appear only in their own pane, as
context, and are never summed with locations. The CPUC also republishes the FCC's fixed availability on
the same res-9 grid (share of locations served at 100/20, all technologies). That is a **third kind of
claim**, FCC-collected and technology-neutral. It can show in a cell's popup under its own name, but it is
never the "unserved" test.

### The buyer's question, in the rule's words

A fixed-wireless provider's BDC coverage is a **model the provider files, not a measurement**. 47 CFR
§1.7004(c) requires fixed providers to "submit polygon shapefiles or a list of addresses or locations".
Fixed-wireless providers must also submit "propagation maps and model details" at a "cell edge
probability of not less than 75%" for the maximum advertised speed, "a cell loading factor of not less
than 50%", and "receiver heights within a range of four to seven meters", naming the planning tool and the
terrain and clutter data used. Mobile carriers file at "not less than 90%" cell-edge probability, 50 %
loading and "a resolution of 100 meters or better" (all read 2026-10-29, Cornell LII text of
§1.7004).

Two published facts show what this costs. In the FCC's January 2024 challenge report (DA 24-64), about
3.7 million fixed challenges were filed and more than 2.2 million were conceded by providers. An
independent audit of FCC fixed-wireless claims against live address checkers reported **44.6 %
over-reporting** for fixed wireless (BroadbandNow, read 2026-10-29). So the buyer's real question is: *on
the state's current list, where are the unserved locations that nobody's fixed-wireless claim covers,
where does our claim cover locations the state still calls unserved, and which of those places have a
registered structure close enough to start from?*

### The standards read

| Rule (where, read 2026-10-29) | What it says | What the app does |
|---|---|---|
| **47 CFR §1.7004(c), fixed wireless** | Polygons or a location list; propagation at ≥ 75 % cell-edge, ≥ 50 % loading, 4–7 m receiver; tool + terrain/clutter disclosed; no fixed-wireless map resolution set | The fixed-wireless pane's legend says *"provider-reported (advertised): a filed model at ≥ 75 % cell-edge probability, not a measurement"*. Wording is "inside the claimed coverage", never "covered" |
| **47 CFR §1.7004, mobile** | 4G LTE 5/1; 5G-NR 7/1 and 35/3 at the cell edge; ≥ 90 % probability, ≥ 50 % loading; ≤ 100 m resolution, vector | The mobile pane's legend would carry these terms. The FCC's downloads are **blocked to servers (403 at two times of day, 2026-10-28 and 2026-10-29)**, so the pane is a **cited absence** that says so |
| **FCC "Specifications for Data Downloads from the National Broadband Map"** v2.4 (28 Jun 2024) | Mobile coverage is published as **H3 resolution-9** cells, counted when "the centroid of the resolution 9 hexagon" overlaps the provider's raw polygon. Fixed rows carry `h3_res8_id`, the res-8 parent, and "a location may fall outside the parent resolution-8 cell". Technology codes **70 Unlicensed · 71 Licensed · 72 Licensed-by-Rule Fixed Wireless** (72 added in v1.2, Feb 2023) | Res-9 is the **publication grid**, so the app's cells are res-9 and never called the challenge grid. Mobile challenges and verification run on **res-8** (DA 22-528, search summary only), which the app never uses and never names as its own. The fixed-wireless claim filter is `TechCode IN (70, 71, 72)`, each code named in the legend |
| **47 CFR §17.4 / §17.7, antenna structure registration** | A structure registers only if it needs FAA notice: **more than 60.96 m (200 ft)** above ground, or inside the airport slope (100:1 out to 6.10 km, 50:1 out to 3.05 km, 25:1 for heliports). Antenna structures of 6.10 m (20 ft) or less are exempt. The owner registers the **structure**, not its antennas or tenants | The structure pane is *"registered structures (FCC ASR): constructed"*. The app says on screen that **most fixed-wireless sites (rooftops, short poles, silos, masts under 200 ft away from airports) never register**. So the distance is *"to the nearest registered structure"*, and a large distance does not mean there is no structure. Status C (Constructed) is drawn; G (Granted, not built) is shown apart; T/A/I are never drawn |
| **H3** (h3geo.org resolution table) | Res-9: average area 0.105 km², average edge 0.201 km. Res-8: 0.737 km², 0.531 km | Every count tile says *"H3 res-9 cells (≈ 0.105 km²)"* |

### Benchmarks read (2026-10-29): what each does, and what none does

- **The FCC National Broadband Map.** Per-provider fixed and mobile coverage, mobile on res-9 cells,
  fixed by location with a res-8 parent, challenges published (from the FCC's data-download
  specification; the map itself answers 403 to us). It shows no registered structures and no state
  classes.
- **The CPUC's California Interactive Broadband Map** (its August 2025 FAQ, read in full). Layers: an
  unmodified copy of the FCC fixed data, served / unserved / priority-unserved by **census block**, consumer
  downstream speed, CASF eligibility by location, approved projects, public feedback, a data-query tool.
  It has **no mobile layer, no per-provider fixed-wireless layer, no structures and no hexagon grid**.
- **Esri's telecommunications pages.** Generic ArcGIS for network planning, "project planning for
  broadband funding application" and site suitability. There is no ready coverage or structure viewer,
  and no mention of BDC or BEAD. The buyer may own ArcGIS; this app sits beside it.
- **A WISP propagation and BDC-filing service** (TowerCoverage.com). RF propagation for the operator's own
  network on 1 m data, link-path analysis, end-user coverage checks, "BDC file generation" and an
  "Antenna Structure Registration Overlay". It is built around **the operator's own** predictions, with no
  other providers' claims and no state classes.
- **Vendor RF planners** (an equipment maker's LiDAR coverage planner with BDC polygon/location export,
  search summary only; CloudRF's propagation API and offline server, read). They **model**, so they sit
  on the other side of this app's boundary.
- **Tower and cell databases** (OpenCelliD: crowdsourced, "estimated cell locations, not confirmed tower
  sites", mobile only; AntennaSearch: towers and antennas with owners, source not stated). They carry no
  coverage claims and no eligibility.
- **Licensed broadband data platforms** (the Fabric vendor's "coverage, competition, and federal funding
  intelligence"; a grant-and-challenge platform for state broadband offices). These are licensed products
  for states and large ISPs, and none shows structures or a public read-only screening view.
- **An over-reporting audit** (BroadbandNow). It shows the size of the problem (fixed wireless 44.6 %
  over-reported; "a single provider" claiming a location makes it served), but it is per-provider, with no
  grid, no structures and no state classes.

**What none of them does:** set **every provider's claimed fixed-wireless coverage, the registered
structures and the state's own unserved list side by side on one H3 grid, one pane per kind of claim**,
and count the cells where the state's unserved locations sit **outside every fixed-wireless claim and
within K km of a registered structure**, read-only, with the ASR's omissions stated.

### The new number — the demo's "aha"

Over **Calaveras + Amador**, the CPUC map already shows dots. The count no benchmark prints is *how many
of the state's unserved cells nobody's fixed-wireless claim covers, and how many of those have a
registered structure nearby*. Computed 2026-10-29 13:18 local time from the CPUC's public CASF list
(file of 27 Aug 2026), the CPUC's EOY 2024 provider polygons (46 consumer fixed-wireless polygons
touching the two counties, fetched by `objectIds`; corrected in TC.12 on the unsimplified geometry), the FCC ASR weekly
file of 25 Oct 2026 and h3-js 4.1.0. This was a probe script, not yet the app; §4 re-runs it literally.

- The two counties (CPUC county polygons) hold **2,228** CASF eligible locations (**1,669** priority
  eligible): 1,400 in Calaveras and 828 in Amador. They fall in **1,018** res-9 cells.
- **867** of those locations (459 priority) sit **inside at least one fixed-wireless claim**, made by 9
  claimants across 484 cells. **This is the exposure half:** places a provider claims that the state still
  lists as unserved.
- **534 cells** hold no location inside any fixed-wireless claim, and 43 cells are split by a claim edge.
- Of the 534 unclaimed cells, the number with a **constructed registered structure within K km
  (straight-line)** is:
  - **K = 2 km:** 35 cells · 50 locations · 31 priority
  - **K = 5 km:** **119 cells · 222 locations · 160 priority** (Amador 66 cells, Calaveras 53)
  - **K = 10 km:** 285 cells · 567 locations · 468 priority
- Only **22** constructed structures stand inside the two counties (0 granted). The nearest-structure
  search runs over every constructed structure in California, so one across a county line counts.

The demo line is *"119 cells, 222 unserved locations, no fixed-wireless claim, a registered structure
within 5 km — and 867 listed locations sit inside a claim already made"*. It names both halves of the
decision, and none of the benchmarks prints either half. **The 22 registered structures across two
counties is the honest-scope point made visible:** the ASR misses the short sites a WISP actually uses,
which is why the customer's own site list is the pilot's close.

### Honest scope

- **The location universe is the CPUC's CASF eligible-location list** (EOY 2024), not the BSL Fabric (the
  Fabric is licensed). Every count says "CASF eligible locations, EOY 2024". The CPUC service publishes no
  geometry for these points, so they come from the CPUC's public CSV, pre-extracted at build time (its
  latitude and longitude columns are swapped, a known trap).
- **The fixed-wireless claim lane is the CPUC's EOY 2024 provider polygons** (`TechCode` 70/71/72,
  consumer). These are provider-reported advertised coverage, a filed model, not the FCC's current BDC
  vintage. The app says which republication it shows and why (FCC BDC: 403 to servers).
- **Mobile coverage is a cited absence**, not a guess. The Cal OES county licence areas and public-safety
  radio sites are context only and never coverage. Ookla tiles are excluded (NonCommercial licence,
  ruled at the TC.02 gate); a measured lane exists only as the customer's own licensed import.
- **The structure lane is incomplete by law** (§17.7: only structures over 200 ft or near airports
  register). A cell far from a registered structure may have an unregistered one next door. The
  customer's own site list loads locally to close that gap and stays empty, with its reason, until used.
- **Distance is straight-line**, never line-of-sight. **The app never runs propagation**, never reads
  terrain as an RF input, and makes no capacity or interference claim. Those are the operator's RF records.
- **"Inside the claimed coverage", never "covered"; no ranking or scoring of sites.** The rule is printed
  and the cells it selects are counted, nothing more.
- **Not of record:** not a BDC availability filing or challenge, not an ASR record, not an RF propagation
  result, not the California Interactive Broadband Map. This appears on screen and in the export, which is
  titled "Draft for internal planning — not a BDC filing".
- **Write rule — answered.** Nothing needs a shared write: the selected cells, K and an imported site list
  stay in the browser ("local — not shared") and leave only as an exported file. There is nothing of the
  customer's to write back.
- **No live feed.** Every lane is a dated vintage (CPUC EOY 2024, FCC ASR weekly file), so EM-1…EM-3 do
  not apply. The vintage of each lane is on its pane.
- **No wildfire or power-shutoff count.** The CPUC's high fire-threat districts may appear as an
  off-by-default context layer, labelled.
- **Market:** US-California, chosen because the data is verifiable there. **English only**.

### Demo path (three moments, for §6)

1. **Orient:** Calaveras + Amador. The main map and four panes: fixed-wireless claims (provider-reported,
   filed model) · mobile (cited absence, 403) · registered structures (constructed; granted apart) · CPUC
   served classes (census blocks). Each pane is titled by its claim kind and vintage, and the "not of
   record" line and the ASR-omission note are visible on first paint.
2. **The aha:** the shared rule (CASF eligible, no fixed-wireless claim, constructed structure ≤ K km)
   lights only the qualifying res-9 cells on the main map. The count tile names the rule and shows cells,
   locations and priority locations. Clicking a cell shows, pane by pane, why it qualifies.
3. **The export:** the H3 cell table *"Draft for internal planning — not a BDC filing"*: cell, county,
   eligible / priority counts, claimants (none for selected cells), nearest constructed structure
   (straight-line km), granted structures nearby, each with its vintage.

### Leads for §2–§8 (TC.12)

- **The claimed-and-still-listed cells** (locations inside a fixed-wireless claim but on the CPUC's
  unserved list) are the challenge-exposure half of the decision. Name the device in §2: the same rule
  with the claim test inverted, never a score.
- **The CPUC provider-polygon query is slow with geometry** (500 / timeouts for a 46-polygon envelope query
  on 2026-10-29). Pre-extract at build time by `objectIds` in small batches with `maxAllowableOffset`, the
  pattern N1 settled for award footprints.
- **H3 in the app:** cells are computed at build time (h3-js 4.1.0), not on the client. The library has no
  H3 (a SHARED-HARVEST gap).
- **Per-provider claims in a cell's popup:** the DBA list from the claim polygons, each with its `TechCode`
  meaning.
- **K default and units:** the aha uses 5 km (35 / 119 / 285 cells at 2 / 5 / 10 km, corrected TC.12). Closed in §2: 5 km, shown
  in km (closed in §2.4: a metric scale bar, since K is in km; the tile adds miles).
- **Simplification check (closed TC.12, §4.4 T6 — 60 locations / 18 cells moved):** the aha's claim test used polygons simplified about 50 m. §4 must count the 50
  edge-split cells again on unsimplified geometry (or say how many move).
- **The customer's site-list import:** CSV lat/long, local only, distance recomputed against it beside
  the ASR distance, never merged into it.

### 1.1 Sibling collisions

Inside this category, the **gap-and-take-rate app** works on census blocks and households across a county
and crosses availability against adoption in a table whose cells adopt a population. That forbids this app
any household figure, any adoption band and any cross-tab. This app counts locations in hexagonal cells
and never says how many people subscribe. The **grant application app** starts from one area the
applicant draws and ends in drafts shaped for a funding programme's attachments, with an accumulating tray.
That forbids this app any drawn project area, any programme-shaped draft and any tray of programme
figures. This app's only export is an internal planning table, and the area is a whole county chosen from
a list.

In other sectors, a **utilities wildfire and power-shutoff app** names wireless carriers among the parties
exposed to shutoffs, so this app carries no shutoff or fire-district count and shows fire districts only
as labelled context. An **emergency-management critical-infrastructure app** shows public-safety radio
sites, which this app treats as context and never counts as structures or coverage. A **real-estate
site-selection app** scores candidate sites, so this app ranks and scores nothing and only counts the cells
its printed rule selects. A **marketing share app** speaks of penetration, and this app never does.

**Verdict:** the pick holds and nothing invalidates it. Three reshapes for §2:
- **"Unserved" is the CPUC's CASF location list binned to res-9 by each location's own point.** It is not
  the block classes and not the FCC's 100/20 share, which keep their own panes.
- **The structure lane carries its legal blind spot on screen** (§17.7: over 200 ft or near airports
  only), so distance reads as "to the nearest registered structure".
- **The challenge-exposure half** (eligible locations inside a fixed-wireless claim) is the same rule
  inverted, counted apart and never blended with the opportunity cells.

## 2. UI design spec

`Template: insets-grid` — Insets Grid (a main map, a grid of synced small maps, a shared filter and a
count tile). Family: **compare / screen**. **Dark** by default — an engineering view over several small
maps, read at a desk by the person who plans the network.

**The signature loop.** Pick a county (built counties only, §5.2) → the main map and the panes frame it →
the **shared rule** — *CASF-eligible locations (class: all or priority only) · no fixed-wireless claim ·
a constructed registered structure within K km, straight-line* — selects res-9 cells, and **only those
cells** draw on the main map → the **count tile** prints the rule and its result (cells · locations ·
priority locations, each with unit and vintage) → each pane shows its one kind of claim over the same cells
(fixed-wireless claims · mobile, a cited absence · registered structures · CPUC served classes) → click a
cell → the popup says, pane by pane, why it qualifies → **switch the rule to *Exposure*** (the same rule
with the claim test inverted: *inside at least one fixed-wireless claim*, no K) → a separate count, never
added to the first → **"Draft for internal planning — not a BDC filing"** exports the cell table.

**The three demo moments this must make possible.** (1) *Orient* — Calaveras + Amador opens; the main map
shows the county outlines and the selected cells; the four panes are titled by claim kind and vintage; the
not-of-record line, the sources line and the ASR-omission note are visible on first paint. (2) *The aha* —
with the default rule (all eligible, K = 5 km) the tile reads **119 cells · 222 locations · 160 priority**; K = 2 and K = 10 read
35 · 50 · 31 and 285 · 567 · 468; *Exposure* reads **484 cells · 867 locations · 459 priority**. Click the largest selected cell → its popup reads,
pane by pane, *no fixed-wireless claim · mobile: blocked (403) · nearest constructed structure 3.27 km ·
CPUC class context*. (3) *The export* — the Draft menu writes the cell table (CSV + GeoJSON), titled
"DRAFT — for internal planning — not a BDC filing", the rule, K and every vintage in its header.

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

The general rules that hold with it: **never the system of record** — no shared write path; the chosen
county, class, K, rule view, selected cell and an imported site list live in the browser
(`sessionStorage`), labelled **"local — not shared"**, and leave only through the draft. There is **no
write-back** — nothing of the customer's is changed by this app, so none is documented. **Seeded state:**
none — the app opens on public records only; the customer's site list starts **empty, with its reason**.
**Vintage** on every figure; "no data here" is a designed state (§2.6). **Distance is straight-line**
(haversine on the WGS 84 mean radius, 6,371.0088 km), on screen and in the export — never line-of-sight,
never drive-time, never a coverage radius. **Never truncate silently** — the cell list says `+N more`.
**Keyless only.** **English only** (sweep row below).

**The sector rules, as this app binds them.**

| Rule | The rule here | On screen | In the export |
|---|---|---|---|
| **SR-1 Name the claim** | Each pane is **one kind**: fixed-wireless claims = *provider-reported (advertised) — a filed model at ≥ 75 % cell-edge probability, not a measurement* (CPUC EOY 2024 republication of provider polygons, `TechCode` 70/71/72) · mobile = *propagation model (carrier)* — **cited absence** · structures = *registration (FCC ASR)* · served classes = *regulator classification (CPUC)* · cells' FCC 100/20 share = *provider-reported availability, FCC-collected, technology-neutral* (popup line only) · CASF locations = *regulator eligibility list (CPUC)*. **Panes are never merged into one layer, colour ramp or score** | Each pane title: kind · publisher · vintage; every legend entry and popup line the same | A `sources` block: each column's kind, publisher, vintage |
| **SR-2 Vintage + universe** | Cells are **H3 resolution-9** (the FCC's *publication* grid, ≈ 0.105 km²); each **location** falls into exactly one cell by its own point, so no block→cell join exists and none is printed. Locations and blocks are **never summed**; the served-class pane says *"census blocks — context, not locations"*. Never "challenge" wording on res-9 (res-8 is the challenge grid) | The tile: *"N cells (H3 res-9, ≈ 0.105 km²) · M CASF-eligible locations · EOY 2024"* | Same three fields in the header; one row per cell |
| **SR-3 Republication is said** | FCC BDC / National Broadband Map: **blocked to servers (403, 2026-10-28, 2026-10-29)** — the fixed-wireless claims are shown from **the CPUC's EOY 2024 republication of provider polygons**; mobile coverage is a cited absence; the measured speed-test lane (Ookla open data) is **excluded: CC BY-NC-SA 4.0, NonCommercial** | A sources line under the title, not a tooltip | First lines of the export |
| **SR-4 Not of record** | *"Not a BDC availability filing or challenge, not an ASR record, not an RF propagation result."* | Persistent notice bar under the header, never dismissible | First comment row of the CSV; `notOfRecord` member of the GeoJSON |
| **SR-5 Drafts in the purpose's shape** | Export button **"Draft for internal planning — not a BDC filing"**; files `DRAFT_internal-planning_<county>_<rule>_K<k>km.csv` / `.geojson`. Not shaped as a BDC upload (no BDC column names), because it is not one | Draft menu | `# DRAFT — for internal planning — not a BDC filing` first line |
| **SR-6 Thresholds as published** | Eligible (< 25/3) and priority eligible (< 10/1) are the CPUC's own class (`Eligibility_Status` in the list; `CASF_ELIG` 0 = Priority Eligible, 1 = Eligible on the count service), never re-derived from advertised speeds. Fixed-wireless claims are taken as filed (no speed filter is applied to them). The FCC share is the CPUC's `PCT_Served_100` (≥ 100/20) as published | Class selector: *"CPUC class — eligible < 25/3 · priority < 10/1"*; claim legend names the 75 % / 50 % / 4–7 m basis | Same |
| **SR-7 Coverage is not service** | A location in a claim polygon is **"inside the claimed coverage"**, never "covered" or "served"; an *Exposure* cell is **"claimed and still listed"**, never "over-reported" or "false". No subscriber, capacity, interference or ranking figure | Exact wording in tile, popup, pane titles | Same wording + the method line |

**Sibling devices this app must not carry.** The category's gap-and-take-rate app owns a cross-tab of
availability against adoption whose cells adopt a population across a county, counted in census blocks and
households: **no household figure, no adoption band and no cross-tab** appears here — this app counts
locations in hexagonal cells and never says how many people subscribe. The category's grant application app
starts from one area the applicant draws and ends in programme-shaped drafts with an accumulating tray:
**no drawn project area, no programme-shaped draft and no tray of programme figures** — this app's area is a
whole county from a list and its only export is an internal planning table. In other sectors, a utilities
water-system portal and an emergency continuity app also use a main map with synced insets, but their insets
are *places* (one per system, one per site); here a pane is **one kind of claim** over the same place. A
utilities wildfire and power-shutoff app names wireless carriers among those exposed: **no fire-district or
shutoff count** here (fire districts are an off-by-default labelled context layer). An emergency
critical-infrastructure app shows public-safety radio sites: here they are context only, **never counted as
structures or coverage**. A real-estate site-selection app scores candidate sites: this app **ranks and
scores nothing** — it prints a rule and counts the cells it selects; the cell list is ordered by location
count, and says so.

### 2.1 The skeleton

**Desktop (≥ 1280 px).** Header and notice across the top. **Left: the main map** (flex) with the count tile
top-left and the **cell strip** docked under it (resizable 160–360 px, opens at 220). **Right: the pane
grid** (resizable 620–760 px, opens at 640) — 2 × 2 panes, each **≥ 300 × 280 px** so the full standard
cluster and its drawer fit inside every map pane. Pane 2 (mobile) is a **card, not a map** — there is no
data to draw (§2.6). The main cluster sits top-right of the main map; each pane's cluster top-right of its
pane; pane titles bottom-left, clear of the cluster.

```
┌ HEADER: Tower & Wireless Coverage Viewer · County [Calaveras + Amador ▾] · Class [All eligible ▾] · K [──●── 5 km] · Rule (● Opportunity ○ Exposure) · [Draft for internal planning ▾] · ◐ ┐
├ NOTICE (persistent): Not a BDC availability filing or challenge, not an ASR record, not an RF propagation result.                                                  ┤
│ Sources: CPUC map server, EOY 2024 (provider polygons republished; FCC BDC blocked to servers, 403) · CPUC CASF eligible-locations list (27 Aug 2026) · FCC ASR weekly file (25 Oct 2026). │
├──────────────────────────────────────────────────────────────────┬─────────────────────────────────────────────────────────────────────────┤
│ MAIN MAP — cells the rule selects                 ┌ cluster ────┐│ ┌ PANE 1 (map) ────────────── [+ − ⌂│☰ ▦ ◧ ⛶] ┐ ┌ PANE 2 (card) ────────────────────┐ │
│ ┌ COUNT TILE ───────────────────────────────┐     │+ − ⌂│☰ ▦ ◧ ⛶│⌕ ⟷ ││ │ claim polygons, cyan, alpha 40       │ │ Mobile coverage — propagation     │ │
│ │ Opportunity · CASF eligible (all) · no FW │     └─────────────┘│ │ grid faint; claimed cells hatched    │ │ model (carrier)                   │ │
│ │ claim · constructed structure ≤ 5 km      │                    │ │ Fixed-wireless claims — provider-    │ │ CITED ABSENCE: FCC BDC mobile     │ │
│ │ 119 cells (H3 res-9) ·           │   selected cells   │ │ reported (advertised) · CPUC EOY 2024│ │ downloads blocked to servers      │ │
│ │ 222 locations · 160 priority│   (amber hexes)    │ └──────────────────────────────────────┘ │ (403 · 2026-10-28 · 2026-10-29).  │ │
│ │ CASF eligibility EOY 2024 · ASR 25 Oct 26 │                    │                                          │ Speed tests excluded (NC licence).│ │
│ │ Exposure (counted apart): 484 cells · 867 locations · 459 priority          │   county outlines  │                                          └───────────────────────────────────┘ │
│ └───────────────────────────────────────────┘                    │ ┌ PANE 3 (map) ────────────── [cluster] ┐ ┌ PANE 4 (map) ─────────── [cluster]┐ │
│                                                                  │ │ ▲ constructed  △ granted, not built  │ │ CPUC served classes (raster)      │ │
│                                                     ┌ LEGEND ┐   │ │ K-km rings (faint) · your sites ◆    │ │ Served · Unserved · Priority      │ │
│                                                     └────────┘   │ │ Registered structures — registration │ │ Regulator classification · CPUC   │ │
│ scale bar (metric)                                               │ │ (FCC ASR) · most WISP sites never    │ │ EOY 2024 · census blocks —        │ │
├──────────────────────────────────────────────────────────────────┤ │ register (§17.7)                     │ │ context, not locations            │ │
│ CELL STRIP (resizable) · 119 cells · ordered by locations, then km · [Import your site list] (local — not shared)    │ └───────────────────────────────────┘ │
│ h3 · county · eligible · priority · nearest constructed km · type · height m · granted ≤ K · your site km │                                                        │
│ 8928…ffff · Amador · 9 · 7 · 3.42 · TOWER · 61.0 · no · —   …  +116 more ▾                                │                                                        │
└──────────────────────────────────────────────────────────────────┴─────────────────────────────────────────────────────────────────────────┘
```

**1280 × 800.** Header 56 px + notice 52 px; the main map ~640 × 470 above a 220 px strip; the 2 × 2 grid
fits at 310 × 300 per pane inside the 640 px column. **Phone (≤ 640 px).** Header folds behind
*Details ▾* (title, county and Draft stay); the notice wraps and is never hidden; the main map takes 55 vh;
the panes become a horizontal scroller of 300 × 280 cards below it (each map pane with its own cluster);
the strip becomes a bottom sheet with three tabs — **Cells · Rule · Sources**.

### 2.2 The `AppLayout` sketch (for the record — the build ships the house vanilla pattern, §5)

```jsonc
{
  "version": "1",
  "theme": { "$ref": "§2.3 ThemeSpec" },
  "pages": [{
    "id": "viewer", "type": "fixed",
    "header": { "kind": "flow-row", "children": [
      { "kind": "widget", "widget": { "id": "title",  "type": "text",   "props": { "as": "h1", "content": "Tower & Wireless Coverage Viewer" } } },
      { "kind": "widget", "widget": { "id": "county", "type": "filter", "props": { "label": "County", "options": ["Calaveras + Amador"], "multiple": false } } },
      { "kind": "widget", "widget": { "id": "class",  "type": "filter", "props": { "label": "Class", "options": ["All eligible", "Priority only"], "multiple": false } } },
      { "kind": "widget", "widget": { "id": "k",      "type": "filter", "props": { "label": "K (km, straight-line)", "options": [1, 2, 3, 5, 8, 10, 15], "multiple": false } } },
      { "kind": "widget", "widget": { "id": "rule",   "type": "filter", "props": { "label": "Rule", "options": ["Opportunity", "Exposure"], "multiple": false } } },
      { "kind": "widget", "widget": { "id": "draft",  "type": "menu",   "props": { "items": [
          { "label": "Draft for internal planning — not a BDC filing (CSV)" },
          { "label": "Draft for internal planning — not a BDC filing (GeoJSON)" } ] } } },
      { "kind": "widget", "widget": { "id": "theme",  "type": "theme-switch", "props": { "initial": "dark" } } },
      { "kind": "widget", "widget": { "id": "notice", "type": "text", "props": { "as": "p", "content": "Not a BDC availability filing or challenge, not an ASR record, not an RF propagation result. Sources: …" } } } ] },
    "root": { "kind": "row", "mode": "fixed", "style": { "height": "100%" }, "children": [
      { "kind": "column", "mode": "fixed", "style": { "flex": "1" }, "children": [
        { "kind": "section", "mode": "fixed", "style": { "flex": "1" }, "children": [
          { "kind": "widget", "widget": { "id": "map",  "type": "map", "props": { "config": { "$ref": "layers.json#main" }, "mapControls": { "$ref": "§2.4 main" } } } },
          { "kind": "widget", "widget": { "id": "tile", "type": "kpi", "props": { "label": "Cells the rule selects", "unit": "H3 res-9 cells · CASF EOY 2024" } } },
          { "kind": "widget", "widget": { "id": "legend", "type": "legend", "props": { "title": "Kind · publisher · vintage" } } } ] },
        { "kind": "panel", "dock": "bottom", "height": 220, "minHeight": 160, "maxHeight": 360, "title": "Cells", "children": [
          { "kind": "widget", "widget": { "id": "cells", "type": "table", "dataSource": { "sourceId": "selected-cells" },
              "props": { "columns": ["h3", "county", "n", "pri", "dC", "type", "height", "granted", "siteKm"], "oidField": "h3" } } },
          { "kind": "widget", "widget": { "id": "sites", "type": "text", "props": { "content": "Import your site list — local — not shared" } } } ] } ] },
      { "kind": "panel", "dock": "right", "width": 640, "minWidth": 620, "maxWidth": 760, "title": "One pane per kind of claim", "children": [
        { "kind": "grid", "mode": "fixed", "columns": 2, "children": [
          { "kind": "widget", "widget": { "id": "pane-fw",     "type": "map",  "props": { "config": { "$ref": "layers.json#fw" },     "mapControls": { "$ref": "§2.4 pane" } } } },
          { "kind": "widget", "widget": { "id": "pane-mobile", "type": "text", "props": { "content": "cited absence (§2.6)" } } },
          { "kind": "widget", "widget": { "id": "pane-asr",    "type": "map",  "props": { "config": { "$ref": "layers.json#asr" },    "mapControls": { "$ref": "§2.4 pane" } } } },
          { "kind": "widget", "widget": { "id": "pane-served", "type": "map",  "props": { "config": { "$ref": "layers.json#served" }, "mapControls": { "$ref": "§2.4 pane" } } } } ] } ] } ] }
  }],
  "connections": [ "§2.5 — the table is the contract" ]
}
```

### 2.3 Theme — `ThemeSpec` and measured contrast

**Character.** An RF bench at night: slate ground, pale ink, tabular numerals; one loud colour per kind of
claim — amber for the cells the rule selects, pink for the exposure view, cyan for provider-reported claims,
lavender for registered structures. The CPUC's own three class colours stay in their pane.

```jsonc
"theme": {
  "mode": "dark",
  "colors": { "primary": "#7fb3ff", "secondary": "#a3adb8", "success": "#9fd3ac", "info": "#6fd3ff",
              "warning": "#ffb454", "danger": "#ff7ab6", "light": "#f4f6f8", "dark": "#0f141a" },
  "fonts": { "scale": "compact" },
  "variables": { "--strata-radius-md": "6px", "--strata-motion-base": "180ms" },
  "basemap": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" }
}
```

Every state is **text plus colour** ("selected by the rule", "inside the claimed coverage", "claimed and
still listed", "constructed", "granted, not built", "cited absence"). **Measured** 2026-10-29 (WCAG 2.x
relative luminance; text on the opaque panel and on the app background):

| Token | Role | Light | on panel `#ffffff` | on bg `#f4f6f8` | Dark | on panel `#171d25` | on bg `#0f141a` |
|---|---|---|---|---|---|---|---|
| `--fg` | text | `#17202a` | 16.45 | 15.19 | `#e6ebf0` | 14.13 | 15.42 |
| `--muted` | secondary, "local — not shared" | `#4f5b66` | 6.95 | 6.42 | `#a3adb8` | 7.45 | 8.13 |
| `--accent` | primary, buttons, focus | `#1f4e79` | 8.66 | 8.00 | `#7fb3ff` | 7.91 | 8.63 |
| `--opportunity` | cells the rule selects | `#8a4b00` | 6.80 | 6.28 | `#ffb454` | 9.61 | 10.49 |
| `--exposure` | claimed and still listed | `#a3195b` | 7.38 | 6.81 | `#ff7ab6` | 7.03 | 7.67 |
| `--claim` | provider-reported FW claim | `#005f87` | 7.03 | 6.49 | `#6fd3ff` | 10.04 | 10.96 |
| `--structure` | registered structure | `#5b3fb5` | 7.44 | 6.87 | `#c9b3ff` | 9.18 | 10.02 |
| `--absence` | cited-absence card | `#5a6470` | 6.01 | 5.55 | `#b0b8c2` | 8.46 | 9.23 |
| `--local` | your sites, local tags | `#2f6b3f` | 6.37 | 5.88 | `#9fd3ac` | 10.00 | 10.91 |
| `--draft` | Draft menu, draft tag | `#8e2a6b` | 7.80 | 7.20 | `#f0a0d0` | 8.59 | 9.38 |
| notice | `--fg` on `--notice-bg` | `#17202a` on `#fff4d6` | 15.01 | | `#e6ebf0` on `#2b2616` | 12.58 | |
| button | `#ffffff` on light accent / `#0f141a` on dark accent | | 8.66 | | | 8.63 | |

**Worst case 5.55:1** (light `--absence` on the background); every pair clears 4.5:1 in both modes. The
build re-measures in the browser (each pair painted into a 1×1 canvas) and fails below 4.5:1. The count
tile and pane titles sit on an **opaque** panel-colour plate, never on the basemap.

**Data colours (both themes; halos change).** Main map: selected cells fill `#ffb454` alpha 150 + 1 px
outline `#ffb454` (dark) / `#8a4b00` fill alpha 120 (light); exposure view fill `#ff7ab6` alpha 140; the
chosen cell 3 px `--accent` outline + `flash`; county outlines `#868e96` 1.5 px, labels z ≥ 7. Panes: the
whole cell grid (every cell holding a listed location) outline only, `#a3adb8` alpha 90, 0.75 px; the
rule's cells outlined `#ffb454` 1.5 px in every map pane (the shared grid). Pane 1: claim polygons fill
`#6fd3ff` alpha 40 (low alpha — several claims overlap), outline 1 px `#6fd3ff`; claimed cells 45° hatch.
Pane 3: constructed structures ▲ `#c9b3ff` 9 px with a 1 px `#0f141a` halo; granted △ outline only; K-km
rings around constructed structures 1 px dashed `#c9b3ff` alpha 120 (drawn only at the current K); your
sites ◆ `#9fd3ac` 9 px. Pane 4: the CPUC's own export image (its renderer — green Served, orange Unserved,
red Priority), layer opacity 0.7. Fire districts (main map, off by default): outline `#ff8a3d` 1 px
dashed, labelled *"CPUC fire-threat districts — context, no count"*.

### 2.4 Map controls — **mandatory** (the main map and every map pane)

The app has **one main map and three map panes** (fixed-wireless claims · registered structures · served
classes). **Every one of them** mounts the standard controls with its own `mountMapControls`: a pane is a
map, not a thumbnail. The mobile pane is a **card**, not a map (there is nothing to draw — a map there
would be an empty basemap posing as coverage).

```jsonc
// main map
"mapControls": {
  "basemap": {
    "initial": "vt-gray-dark",
    "recommendedExtras": ["usgs-imagery", "usgs-imagery-topo", "osm-dark"],
    "theme": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" }
  },
  "tools": { "search": true, "measure": { "units": "metric" } },
  "scale": true
}
// each map pane (pane-fw, pane-asr, pane-served)
"mapControls": {
  "basemap": { "initial": "vt-gray-dark", "theme": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" } },
  "tools": {},
  "scale": false
}
```

| Requirement | This app |
|---|---|
| Package | `@strata/map-controls` **1.0.4**, **vendored** into `app/map-controls/` with `strata/packages/map-controls/scripts/vendor.mjs <app>`; `check-drift.mjs <app>` prints **OK**; never edited |
| Cluster | Top-right inside **each** of the four maps: **zoom in · zoom out · home \| layers · basemap · legend · full screen** (main: then the tools) — never reordered, hidden or removed. A pane is never smaller than **300 × 280 px**, so the cluster and a drawer fit; pane titles sit bottom-left, clear of the cluster and the ⓘ (asserted in §6). On a pane, the cluster's **legend** button opens a read-only **pane legend card** (kind · publisher · vintage · symbols; Esc closes it) — the filtering legend belongs to the main map (TC.15: the panes first shipped with no legend button, which broke the fixed cluster) |
| Basemap catalog | The **full keyless catalog** in every map's gallery — *Follow the theme* · *Recommended* · *More basemaps* (OpenStreetMap · Esri · USGS · CARTO, licence-tagged). Never trimmed or replaced |
| `recommendedExtras` (3, main) | `usgs-imagery` — see the rooftop, silo or mast a registry misses (USGS, public domain); `usgs-imagery-topo` — ridgelines and roads as **context only** (never an RF input); `osm-dark` — place names at night. All keyless. Panes: none (the gallery still lists the full catalog) |
| Theme pair | **`vt-gray` / `vt-gray-dark`** on all four maps — amber cells and low-alpha claim polygons need a quiet ground; chosen against `osm` / `osm-dark` by screenshot in §6. The authored basemap wins on mount; light ↔ dark swaps the pair on every map; an explicit pick on one map outranks the theme on that map only |
| OpenFreeMap | **Never.** No request to it may appear in the network log (§6) |
| Tools | **Main: `search`** — the planner names a town ("San Andreas", "Jackson"); keyless Photon, credited in the panel. **Main: `measure` (metric)** — check a straight-line distance from a cell to a site the registry does not hold (a rooftop the planner knows); the result is labelled straight-line by the tool. `draw`, `locate`, `print`: off — no area is drawn (the county is the unit), the planner is not on site, and the draft is the product. **Panes: no tools** |
| Scale bar | **Main: on, metric** (`scale: true`) — K is in kilometres, the aha is a distance; the count tile also prints K in miles. Panes: off |
| Drawer | Resizable (260–520 px main; 240–300 px in a pane, clamped by the pane width), arrow-key operable |
| Esc | `if (controls.escape()) return;` first on the **focused** map (popup → tool → drawer), then the app's steps: close a pane legend card → clear a legend isolate → close the Draft menu → release the selected cell → return an unlinked pane to linked. **Esc never clears an imported site list** (only *Clear sites* does, with a confirm) |
| Sync | The main map drives the panes (one-way `move` → `jumpTo` on each pane, centre and zoom − 1.2). Dragging or zooming a pane **unlinks** that pane (chip *"unlinked — ⟲ relink"*); a click in a pane `zoomTo`s the main map there. Panes never drive one another |
| Layers | One `LayerDescriptor` per layer per map, top first, each with `about` (what · kind · publisher · vintage · coverage), `services` (URL for *Technical details*), legend HTML and `zoomTo()`. Main: `selected-cells` · `exposure-cells` · `counties` · `hftd` (off). Pane 1: `fw-claims` · `cells` · `claimed-cells`. Pane 3: `asr-constructed` · `asr-granted` · `k-rings` · `your-sites` · `cells`. Pane 4: `served` (raster) · `cells`. The mobile card lists the gated source as a **cited absence** (no toggle). `topLayers: ["flash", "selected"]` on the main map |
| Clicks | The main map's identify click returns early when `controls.isBusy()` (Measure owns map clicks) |
| Labels | `text-font: DEFAULT_TEXT_FONT`; no app `setGlyphs` |
| Maps | `transformRequest: basemapTransformRequest(catalog)` on every map; **4 WebGL maps at once, never more** |
| Conformance | `drive.mjs` runs `runMapControlsConformance` **on the main map** `({ tools: { search: true, measure: true }, expect: { minLayers: 4, scale: true } })` **and on each of the three panes** `({ tools: {}, expect: { minLayers: 2, scale: false } })` — `scale: true` means metric to the runner. All four counts go into the browser total |

### 2.5 Connections — the wiring contract (floor 3; this app wires 13)

| # | from | trigger | to | action | options | What the reader sees | React path today |
|---|---|---|---|---|---|---|---|
| 1 | `county` | `filterChange` | `map`, panes, `tile`, `cells` | `filter` + `zoomTo` | `{ county }` — a built county pair (§5.2) | Every map frames the county; the tile and strip recompute | `filter`, `zoomTo` dispatchers ship |
| 2 | `class` | `filterChange` | `tile`, `cells`, `map` | recompute (app-local) | `{ cls: "all" \| "priority" }` | The rule counts priority locations only; cells with none drop out | one `filter` per emitter; recompute app-local |
| 3 | `k` | `rangeSelect` | `tile`, `cells`, `map`, `pane-asr` | recompute + `filter` | `{ km }` | Cells farther than K from a constructed structure drop out; pane 3's rings redraw at K | app-local |
| 4 | `rule` | `filterChange` | `tile`, `cells`, `map` | recompute (app-local) | `{ rule: "opportunity" \| "exposure" }` | The main map swaps amber for pink cells; the tile prints the inverted rule; K greys out (the exposure rule has no K) | app-local |
| 5 | `map` | `extentChange` | panes | sync camera (app-local) | `{ zoomOffset: -1.2 }` | Linked panes follow the main map | `extentChange` emits; sync app-local |
| 6 | pane | click | `map` | `zoomTo` | `{ center: <click>, zoom: 12 }` | The main map flies to where the pane was clicked | `zoomTo` dispatcher ships |
| 7 | `map` | `featureSelect` (a cell) | `map` | popup (app-local) | `{ h3 }` | The pane-by-pane "why" popup opens (§2.6) | identify → popup is built in |
| 8 | `map` | `featureSelect` (a cell) | panes | `flash` | `{ h3 }` | The cell flashes in every map pane | `flash` dispatcher ships |
| 9 | `cells` | `rowSelect` | `map` | `zoomTo` + `flash` | `{ layerId: "selected-cells", h3, maxZoom: 14 }` | The main map frames the cell and flashes it | `AttributeTablePanel` emits `source:"table"` |
| 10 | `sites` | `recordsChange` | `cells`, `pane-asr`, `tile` | recompute (app-local) | `{ sites: [...] }` | A *your site km* column and a second count line *"… with one of your sites ≤ K: n"* appear beside — never merged with — the registry figures | `OutputRegistry` publish emits `recordsChange` |
| 11 | legend | `categorySelect` | the map it sits on | `filter` | `{ isolate: <class> }` (shift-click isolates, click toggles) | One map's layer narrows; the tile never changes | `filter` dispatcher ships |
| 12 | `cells` | `recordsChange` | — | `setUrlParam` | `{ keys: ["county", "cls", "k", "rule", "cell"] }` | The view round-trips in the URL (no site list ever goes in the URL) | dispatcher ships |
| 13 | `draft` | `buttonClick` | — | `export` (app-local) | `{ format: "csv" \| "geojson" }` | The draft downloads (§5.7) | `export` has no dispatcher; app-local |

(Theme ↔ basemap is built into the controls on all four maps; not a connection.)

**Keyboard.** `/` focuses the main map's search · `M` opens Measure · `[` / `]` decrease / increase K ·
`R` toggles the rule · `↑` / `↓` move the strip selection · `1` `3` `4` focus pane 1 / 3 / 4 ·
`L` `B` `G` `F` the focused map's keys · `Esc` unwinds one step per press (§2.4). **Deep link:**
`?county=&cls=&k=&rule=&cell=`.

### 2.6 The rule, the count tile, the popup, the site list and the designed states

**The rule (printed verbatim on the tile and in the draft).**
- *Opportunity:* "H3 res-9 cells holding ≥ 1 CASF-eligible location (class: <all | priority>), **none** of
  whose listed locations is inside a fixed-wireless claim, and whose nearest constructed registered
  structure is ≤ K km away (straight-line, from the nearest listed location in the cell)."
- *Exposure:* "H3 res-9 cells holding ≥ 1 CASF-eligible location (class: …) that is **inside** at least one
  fixed-wireless claim (claimed and still listed)." No K. Counted apart; the tile shows the other view's
  total on a second, muted line, labelled, never added.
- A cell **split by a claim edge** (some locations in, some out) is *not* an opportunity cell and *is* an
  exposure cell; the popup says *"split: n of m listed locations inside a claim"*.
- *Priority only* filters the locations **before** the rule: only priority-eligible locations are tested
  against the claims and the distance, and only they are counted. At K = 5 km → **84 cells · 256
  locations** (verified in the browser, TC.15). A cell whose only claimed locations are non-priority can
  therefore qualify under *Priority only* and not under *All eligible* — the tile head names the class.

**Selection (TC.16).** A strip row **adopts** its cell on the first click (frame + popup + flash on all four
maps) and **releases** it on a second click (popup closed, no row selected, no `cell=` in the URL). When
the rule, K or the class changes, a chosen cell that left the selected set is released (Opportunity and
Exposure never share a cell, so a switch always releases); one that stayed keeps its popup, re-described
for the new K.

**The count tile.** Three numbers with units — cells (H3 res-9, ≈ 0.105 km²) · CASF-eligible locations ·
of which priority — then *"CASF eligibility EOY 2024 · claims CPUC EOY 2024 · ASR file 25 Oct 2026"*, then
*"K = 5 km (3.1 mi), straight-line"*, then the other view's count muted. If a site list is loaded, a fourth
line: *"with one of your sites ≤ K: n cells — local — not shared"*.

**The cell popup (pane by pane, in pane order).**
1. *Fixed-wireless claims — provider-reported (advertised):* "no claim over any listed location" **or**
   "n of m listed locations inside the claimed coverage of: <DBA> (TechCode 70 unlicensed · 71 licensed ·
   72 licensed-by-rule), …" — names as published; `+N more` past five.
2. *Mobile — propagation model (carrier):* "not shown — FCC BDC downloads blocked to servers (403)".
3. *Registered structures — registration (FCC ASR):* "nearest constructed: <type>, <height> m, <km> km
   straight-line · granted, not built, within K: yes/no · the registry holds only structures over 60.96 m
   (200 ft) or near airports". With a site list: "nearest of your sites: <name>, <km> km — local".
4. *CPUC served classes — regulator classification:* "census blocks are context — see the pane" (no
   number: blocks are another universe).
5. *Third kind, FCC-collected, technology-neutral (CPUC republication):* "FCC share of locations with
   ≥ 100/20 in this cell: <PCT_Served_100 as %> of <TotalPoints> (EOY 2024)" — or "no FCC row for this
   cell". Never used by the rule.
6. *CASF:* "<m> eligible locations · <p> priority (CPUC, EOY 2024)".

**The site list (customer's own — local).** *Import your site list* takes a CSV with `name,lat,lon`
(header required; WGS 84 decimal degrees; ≤ 5,000 rows). It is validated (California bounding box, numeric,
duplicates noted), held in `sessionStorage`, drawn in pane 3 as ◆ *"your sites — local — not shared"*, and
adds the *your site km* column and the fourth tile line. It **never** changes the registry figures or the
rule's selection. *Clear sites* (with confirm) removes it.

**Designed states.**

| State | What shows |
|---|---|
| Rule selects 0 cells | Tile: *"0 cells — no listed location is outside every fixed-wireless claim within K km of a constructed registered structure. Try a larger K, or load your site list (most sites never register)."* Main map shows the county outline only |
| Exposure 0 | *"No listed location in this county is inside a fixed-wireless claim."* |
| Class = priority, county has none | *"No priority-eligible locations listed in this county (CPUC, EOY 2024)."* |
| No site list | Strip's import row: *"No site list loaded — the FCC registry misses most fixed-wireless sites (note above). Load yours (CSV: name, lat, lon) — it stays in this browser. (local — not shared)"* — the full 47 CFR §17.7 sentence stays in the header note, not repeated here (TC.16: the repeat took three lines under the strip at 1366 px) |
| Site list rejected rows | *"n of m rows skipped: <reason> (first 5 listed)"* — never silently |
| Mobile pane | The cited-absence card: kind, what the FCC publishes (H3 res-9 mobile coverage, 4G 5/1, 5G 7/1 and 35/3 at ≥ 90 % cell-edge), why not shown (403 at two times), what is excluded (speed tests — NonCommercial licence), and what would close it (the carrier's or the customer's licensed file) |
| Served-class pane: CPUC export fails | Pane title keeps its place; body *"CPUC map server did not answer (retrying once) — no classes drawn"*; the rule is unaffected (it does not use this pane) |
| County not built | The selector lists only built counties and ends with *"+N counties not built — see README"* |
| Cell list > 200 rows | First 200, then `+N more ▾` (pages of 200) |
| A cell with no FCC row | Popup line 5: *"no FCC row for this cell"* |

### 2.7 Capability sweep

| Capability | Used? | Why |
|---|---|---|
| Insets (synced maps, each with `mapControls`) | **The signature.** 3 map panes + the main map; one card | One pane per kind of claim (SR-1) |
| `map` + `mapControls` | Main + 3 panes; §2.4 | constraint |
| Count tile (`kpi`) | Yes — the rule and its result | the aha |
| Table (`AttributeTablePanel` shape) | The cell strip | export source |
| Legend | Each map's own | SR-1 per layer |
| Filters (county, class, K, rule) | Yes | shared filter |
| Popup (ESRI `popupInfo` shape) | The pane-by-pane "why" | moment 2 |
| Search · Measure | Main only | §2.4 |
| Draw · Print · Locate | No | §2.4 |
| Time slider | No | dated vintages, no time field |
| Charts | No | a chart of cells per K would rank nothing new and invite a score |
| Editing / write-back | No | nothing of the customer's to write (§2.0) |
| Live feed / polling | No | every lane is a dated vintage |
| H3 in the browser | No | cells are computed at build time (h3-js 4.1.0); the library has no H3 (§7) |
| "Ask the map" AI | No | off in this release |
| **i18n / bilingual — deliberately not used: English-only product decision** | No | English only |

### 2.8 New-widget blocks — each ships with its fallback

- **Pane grid with one-way camera sync** — no registry widget syncs maps today. *Fallback:* four plain
  `map` widgets in a CSS grid, synced by the app's `move` listener (this is what the vanilla build ships).
- **Cited-absence card** — a `text` widget with the four fixed lines (§2.6). *Fallback:* none needed.
- **Cell popup with pane sections** — an ESRI `popupInfo` with `mediaInfos: []` and a text element per
  pane, filled from the cell's properties. *Fallback:* the default field table, in pane order.

## 3. Data sources

Seven bound sources, three pre-extracted at build time, all keyless. Every ArcGIS layer answered with
`Access-Control-Allow-Origin` (the CPUC server echoes the request's `Origin` — probed as `http://localhost:8120`) on 2026-10-29 (§4), so `server.mjs` opens no sockets. **No CPUC layer declares `objectIdField`** —
each has an OID-typed `OBJECTID`, read from `fields` and never assumed (T1). Every query asks `outSR=4326`.

| # | Role (layer id) | Authority · kind | URL | Fields bound | Vintage | Empty state | Traps |
|---|---|---|---|---|---|---|---|
| D1 | **CASF eligible locations — the "unserved" universe** (pre-extracted → `cells`, `locations`) | CPUC · regulator eligibility list | `https://www.cpuc.ca.gov/-/media/cpuc-website/divisions/communications-division/documents/broadband-mapping/project-development-resources---data-and-maps/casf_eligible_locations_public_08272026.csv` | `CASF_ID` `LATITUDE` `LONGITUDE` (**swapped**) `Eligibility_Status` | file 27 Aug 2026; EOY 2024 | a county with none ⇒ §2.6 state | T2 T3 |
| D2 | **CASF eligibility — the server count** (cross-check only, no geometry) | CPUC · regulator eligibility list | `https://cpuc2016.westus.cloudapp.azure.com/arcgis/rest/services/CPUC/CPUC_EOY_2024_CASF_Infrastructure_Eligibility_v2/MapServer/0` | `OBJECTID` `CASF_ID`; hidden filterable `CASF_ELIG` (0 = Priority Eligible, 1 = Eligible) · 214,121 | EOY 2024 | — | T1 T4 |
| D3 | **Fixed-wireless claims** (pre-extracted → `fw-claims`, pane 1) | providers, republished by the CPUC · provider-reported (advertised) | `…/CPUC/CPUC_EOY_2024_Provider_Identify/MapServer/0` where `Busconsm='Consumer' AND TechCode IN (70,71,72)` | `OBJECTID` `DBA` `TechCode` `MaxAdDn` `MaxAdUp` `Busconsm` · 353 statewide · 46 touch the demo | EOY 2024 | none in county ⇒ "no fixed-wireless claim filed here" | T1 T5 T6 T7 |
| D4 | **Registered antenna structures** (pre-extracted → `asr-constructed`, `asr-granted`, pane 3) | FCC ULS · registration | `https://data.fcc.gov/download/pub/uls/complete/r_tower.zip` (`RA.dat` + `CO.dat`) | 1-based RA fields 5 unique system id · 9 status · 26 state · 29–32 heights · 33 type; CO `T` coordinates (DMS) · CA C 6,867 · G 1,201 | weekly; file of 25 Oct 2026 | none in county ⇒ distances still run statewide | T8 T9 T10 |
| D5 | **CPUC served classes** (`served`, pane 4, raster) | CPUC · regulator classification | `…/CPUC/CPUC_EOY_2024_Fixed_Consumer_Served_Status/MapServer/export?bbox={bbox-epsg-3857}&bboxSR=3857&imageSR=3857&size=512,512&format=png32&transparent=true&layers=show:0&f=image` | the CPUC's renderer (Served · Unserved · Priority Unserved < 10/1); identify by `query` on `GEOID20` + hidden `Status` | EOY 2024 | export fails ⇒ §2.6 state | T1 T11 |
| D6 | **FCC fixed availability on H3 res-9** (popup line 5 only; joined at build time) | FCC-collected, republished by the CPUC · provider-reported availability, technology-neutral | `…/CPUC/CPUC_EOY_2024_FCC_Availability/MapServer/1` | `GRID_ID` (H3 res-9 index) `TotalPoints` `FCC3Points` `PCT_Served_100` · 3,655,317 | "as of December 31, 2024" | no row ⇒ "no FCC row for this cell" | T1 T12 T13 |
| D7 | **Counties** (`counties`) | Census 2020, CPUC republication | `…/CPUC/CPUC_EOY_2024_Political_Boundaries/MapServer/0` | `NAME20` `GEOID20` · 58 | Census 2020 | — | T1 |
| D8 | **Fire-threat districts** (`hftd`, main map, **off**, context) | CPUC · regulator designation | `…/CPUC/CPUC_EOY_2024_Political_Boundaries/MapServer/11` | `HFTD` · 2 polygons | as published | — | T1 |

`…` = `https://cpuc2016.westus.cloudapp.azure.com/arcgis/rest/services`.

**Proprietary lane (the customer's own).** The **site list** (`name,lat,lon` CSV) → pane 3 and the *your
site km* column, local, **empty with its reason** until loaded (§2.6). An RF export or propagation result
is **never** imported: the app does not model coverage.

**Gated or excluded — labelled, never substituted.** **FCC BDC / National Broadband Map** (fixed and
mobile, incl. the H3 mobile downloads): `broadbandmap.fcc.gov` and `bdc.fcc.gov` answer **403** to servers
(2026-10-28, 2026-10-29 at two times of day) → the mobile pane is a cited absence, and the fixed-wireless
lane is the CPUC's republication (SR-3). **Ookla open data**: reachable, but **CC BY-NC-SA 4.0
(NonCommercial)** → excluded from a sold demo; a measured lane exists only as the customer's own licensed
file, not built.

**Not bound, and why.** Cal OES public-safety radio sites (278) and Cal OES cellular licensee areas by
county (1,409): context for other sectors — radio sites are never structures or coverage here, and
licensee areas are not modelled coverage. The CPUC's census-block served-status **features** (the pane uses
the export image; blocks are another universe and are never counted). Adoption and household layers (the
gap app's lane, SR-7). The CPUC's FCC fixed-availability *points* layer (geometry withheld, 500 on ids) and
its 42 M-row provider table (no location key). The CPUC public-feedback layer (residents' addresses —
personal data). An HIFLD cellular-tower archive (a broken export — a `QZone` field holds a pandas dump —
and a licensee subset of the FCC file).

## 4. Verify — commands and literal responses

Probed **2026-10-29 11:06–11:28 UTC** by Node 20.20.2 scripts (built-in `fetch`) with
`Origin: http://localhost:8120` and a browser User-Agent; H3 with **h3-js 4.1.0**; point-in-polygon by
even-odd ray casting with per-part bounding boxes; distances by haversine (R = 6,371.0088 km). The
locations come from the CPUC list extracted with its columns swapped back (652 tiles of 0.25°). The
headline counts match those recorded 2026-10-28 13:07 UTC and 2026-10-29 06:58 UTC. **Provider names are
left out of these pastes** (shown in the app as published).

### 4.1 Every bound layer — metadata and count (T1)

```
fw-claims: 200 · ACAO http://localhost:8120 · "CA_Broadband_Availability_Aggregate" Feature Layer esriGeometryPolygon · objectIdField null · OID-by-type OBJECTID · maxRecordCount 2000 · minScale 0
   fields: OBJECTID, Shape, DBA, TechCode, MaxAdDn, MaxAdUp, Business, MaxDnTier, MaxUpTier, MinDnTier, MinUpTier, Contact, Shape_Length, Shape_Area, Busconsm, MINDOWN, MINUP, Service_Type
   count(1=1) 1685 · count(Busconsm='Consumer' AND TechCode IN (70,71,72)) 353 · ∩ box 46
served-status: 200 · ACAO http://localhost:8120 · "Fixed Consumer Served Status" Feature Layer esriGeometryPolygon · objectIdField null · OID-by-type OBJECTID · maxRecordCount 2000 · minScale 0
   fields: OBJECTID, Shape, GEOID20
   count(1=1) 390743 · ∩ box 4902
fcc-avail-h3-r9: 200 · ACAO http://localhost:8120 · "FCC Fixed Broadband Availability" Feature Layer esriGeometryPolygon · objectIdField null · OID-by-type OBJECTID · maxRecordCount 2000 · minScale 50000
   fields: FCC3Points, TotalPoints, OBJECTID, Shape, GRID_ID, PCT_Served_100, Shape_Length, Shape_Area
   count(1=1) 3655317 · count(TotalPoints>0 AND PCT_Served_100<1) 86955 · ∩ box 3576
casf-v2: 200 · ACAO http://localhost:8120 · "CASF Infrastructure Account Eligibility" Feature Layer esriGeometryPoint · objectIdField null · OID-by-type OBJECTID · maxRecordCount 2000 · minScale 0
   fields: OBJECTID, CASF_ID
   count(1=1) 214121 · ∩ box 5315
counties: 200 · ACAO http://localhost:8120 · "Counties" Feature Layer esriGeometryPolygon · objectIdField null · OID-by-type OBJECTID · maxRecordCount 2000 · minScale 0
   fields: OBJECTID, SHAPE, GEOID20, NAME20, ALAND20, AWATER20, AREA_SQMI, POP_2020, HH_2020, HU_2020, SHAPE_Length, SHAPE_Area
   count(1=1) 58 · count(NAME20 IN ('Calaveras','Amador')) 2
hftd: 200 · ACAO http://localhost:8120 · "CPUC Fire Threat Districts" Feature Layer esriGeometryPolygon · objectIdField null · OID-by-type OBJECTID · maxRecordCount 2000 · minScale 0
   fields: OBJECTID, Shape, HFTD
   count(1=1) 2 · ∩ box 2
```

The box is the demo envelope `-121.03,37.83,-119.98,38.71` (Calaveras + Amador and a margin). From the
same day's harvest (2026-10-28 13:07 UTC, unchanged at 06:58 UTC 2026-10-29): D2's hidden class splits
`CASF_ELIG=0` 185,180 · `CASF_ELIG=1` 28,941; D5's hidden `Status` splits Served 356,697 · Unserved 2,019 ·
`Priority%` 32,027 · null 0; D5's `export` at two extents returned 26,599 B and 36,929 B PNGs with
different MD5s, looked at: real green / orange / red classes. (The harvest did not record those two
extents. The live suite exports at its own two — around Jackson and around San Andreas, 11,395 B and
7,034 B on 2026-10-29 — so it asserts *two different, non-blank PNGs*, never these byte sizes.)

From the same day's harvest (2026-10-28), D1 — the list file:

```
GET https://www.cpuc.ca.gov/-/media/cpuc-website/divisions/communications-division/documents/broadband-mapping/project-development-resources---data-and-maps/casf_eligible_locations_public_08272026.csv
HTTP/1.1 200 OK · Content-Type text/csv · Content-Length 24197512 · Last-Modified Thu, 27 Aug 2026 22:30:39 GMT · no ACAO (pre-extract)
header (UTF-8 BOM): CASF_ID,LATITUDE,LONGITUDE,ADDRESS,Eligibility_Status,BEAD
rows 214121 (= the service count)
Eligibility_Status: Priority Eligible 185180 · Eligible 28941   (= CASF_ELIG 0 / 1 on the service)
column ranges: "LATITUDE" -124.3702 … -114.1324 · "LONGITUDE" 32.5417 … 42.0079   ← THE TWO COLUMNS ARE SWAPPED
```

### 4.2 The FCC structure file and the gated hosts (T8, SR-3)

```
HEAD https://data.fcc.gov/download/pub/uls/complete/r_tower.zip → 200 · application/zip · length 37864308 · last-modified Sun, 25 Oct 2026 10:21:52 GMT · ACAO null
GET https://broadbandmap.fcc.gov/ → 403 · text/html · length 374 · last-modified null · ACAO null
GET https://broadbandmap.fcc.gov/api/public/map/listAsOfDates → 403 · text/html · length 414 · last-modified null · ACAO null
GET https://bdc.fcc.gov/ → 403 · text/html · length 365 · last-modified null · ACAO null
```

The weekly file, read 2026-10-29 (file creation "Sun Oct 25 06:21:42 EDT 2026"), `RA.dat` 197,898 rows ×
49 fields; the code list is the FCC's *"Explanation of Codes Used in Tower Public Access Files"*:

```
RA Status Code: A Canceled · C Constructed · D Dismissed · G Granted · I Dismantled · N Inactive · O Owner removed · P Pending · R Returned · T Terminated · W Withdrawn
FIELD NUMBERING (1-based): 1 RA · 2 content (REG) · 5 unique system id · 8 input source · 9 STATUS · 26 structure state · 29–32 heights · 33 structure type
  1-based 16–22 = a named contact person + title — never carry
CA (field 26 = 'CA') 11867: C Constructed 6867 · T Terminated 1527 · A Canceled 1309 · G Granted 1201 · I Dismantled 963
CO.dat 'T' coordinates (DMS) joined on unique system id → 11867 of 11867
```

### 4.3 The fixed-wireless claims over the demo — fetched unsimplified (T5, T6)

```
returnIdsOnly ∩ box: 46 ids
   id 1031 → 500 FAILED
   id 1470 → 500 FAILED
   id 1472 → 500 FAILED
fetched 43/46 · failures 3 · slowest 114346 ms · total 191 s · ~6756583 vertices · file 161 MB
id 1031 maxAllowableOffset 0.00001 → 200 OK 79839 ms · 1114088 vertices
id 1470 maxAllowableOffset 0.00001 → 200 OK 65749 ms · 1247271 vertices
id 1472 maxAllowableOffset 0.00001 → 200 OK 35805 ms · 708743 vertices
46 polygons by TechCode {"70":24,"71":19,"72":3} · distinct DBA 14
```

(Per-id requests, 3 at a time, `outSR=4326`, `geometryPrecision=6`, `f=geojson`, one retry; the three that
fail unsimplified succeed at `maxAllowableOffset=0.00001`, about 1 m.)

### 4.4 The aha — Calaveras + Amador (the headline; T6)

```
res check: 9 · CASF tiles read 652 · locations 2228 (priority 1669) · Calaveras 1400 · Amador 828 · cells 1018

simplified ~50 m (an earlier pass): inside ≥1 FW claim 897 loc (priority 490) in 494 cells · unclaimed cells 524 · split cells 50
  K=2 km: cells 33 · locations 48 · priority 29 · by county {"Calaveras":2,"Amador":31}
  K=5 km: cells 112 · locations 184 · priority 125 · by county {"Amador":65,"Calaveras":47}
  K=10 km: cells 273 · locations 493 · priority 400 · by county {"Amador":148,"Calaveras":125}

UNSIMPLIFIED: inside ≥1 FW claim 867 loc (priority 459) in 484 cells · unclaimed cells 534 · split cells 43
  K=2 km: cells 35 · locations 50 · priority 31 · by county {"Calaveras":4,"Amador":31}
  K=5 km: cells 119 · locations 222 · priority 160 · by county {"Amador":66,"Calaveras":53}
  K=10 km: cells 285 · locations 567 · priority 468 · by county {"Amador":149,"Calaveras":136}

locations whose in/out answer changes simplified → unsimplified: 60 (in→out 45, out→in 15)
cells whose claimed/unclaimed answer changes: 18
claimants (DBA|TechCode) over listed locations, unsimplified: 11 pairs, 9 distinct DBA (names as published, in the app)
constructed structures inside the two counties 22 · granted 0 · CA C 6867 · G 1201
K=5 cells whose nearest constructed structure is outside the two counties: 5
```

**The figures this recipe ships are the unsimplified ones**: K = 5 km → **119 cells · 222 locations ·
160 priority**; exposure → **867 locations (459 priority) in 484 cells**. Of the 11 claimant pairs, three
are national mobile carriers' licensed fixed wireless (`TechCode` 71) — the lane holds them because the
CPUC files them as fixed wireless.

### 4.5 The draft's first rows (K = 5, sorted by locations, then km)

```
h3_res9,county,casf_eligible_locations,casf_priority_locations,fw_claimants,nearest_constructed_km,nearest_type,nearest_height_m,granted_within_5km
892832c76c3ffff,Amador,26,26,,3.27,LTOWER,25.6,no   (centre 38.5447,-120.7399)
8928366abcbffff,Calaveras,13,13,,4.07,TOWER,36.6,no   (centre 38.2242,-120.6975)
892832c761bffff,Amador,11,11,,3.16,LTOWER,25.6,no   (centre 38.5492,-120.7437)
```

(The centre is printed for the reader; the draft carries `centre_lat`, `centre_lon` columns.)

### 4.6 The third kind — FCC 100/20 share on the same cells (T12, T13)

```
POST GRID_ID IN (…150) × 7 requests in 65 s · sample {"GRID_ID":"8928328a37bffff","TotalPoints":1,"FCC3Points":1,"PCT_Served_100":1}
all 1,018 cells: 1018 cells · found 1018 · TotalPoints>0 1018 · PCT_Served_100 = 0: 380 · 0<p<1: 113 · = 1: 525
K=5 opportunity cells: 119 cells · found 119 · TotalPoints>0 119 · PCT_Served_100 = 0: 21 · 0<p<1: 20 · = 1: 78
exposure cells: 484 cells · found 484 · TotalPoints>0 484 · PCT_Served_100 = 0: 184 · 0<p<1: 54 · = 1: 246
```

**Every one of our cells has an FCC row, keyed by the same H3 index** — the join is exact. And **78 of the
119 opportunity cells read 100 % served at 100/20 in the FCC's technology-neutral data** while the CPUC
lists locations there as below 25/3. That is two kinds of claim disagreeing (SR-1): the app prints the FCC
share in the popup under its own name and never uses it in the rule, a figure or a colour. The reason per
cell is not published here (the FCC table carries no location key).

### 4.7 The traps, numbered

- **T1 — No CPUC layer declares its OID.** `objectIdField` is `null`; the OID-typed field is `OBJECTID`.
  Read it from `fields` by type; never assume.
- **T2 — D1's `LATITUDE` and `LONGITUDE` columns are swapped.** `LATITUDE` holds −124…−114. Swap on
  extract; the build fails if a latitude falls outside 32–42.01 (17 published locations sit at
  42.0001–42.0079, north of the round line, and are kept).
- **T3 — D1 has no CORS.** Pre-extract at build time; the browser never fetches the CPUC website.
- **T4 — D2 counts but never draws.** Its rows carry no geometry and its class field is hidden, with codes
  that run backwards (0 = priority). Use it only to check the list's total and class split.
- **T5 — Claim polygons are enormous and the server times out on them.** An envelope query with geometry
  returns 500 or times out; per-`objectIds` requests take up to 114 s each, and three of the 46 fail
  unsimplified. Fetch by `objectIds`, 3 at a time, one retry, then `maxAllowableOffset=0.00001` (≈ 1 m)
  for any that still fail — and record which.
- **T6 — Simplifying the claims changes the answer.** At ~50 m, 60 of 2,228 locations flip in/out and 18
  cells change side: K = 5 reads 112 · 184 · 125 instead of **119 · 222 · 160**. The claim test runs on the
  ≈ 1 m geometry at build time; any display simplification is for drawing only, never for testing.
- **T7 — A claim polygon covers far beyond the county.** Statewide multipolygons (one exceeds 1.2 M
  vertices) mean the point test must prefilter each part by its bounding box, or a two-county build takes
  > 10 minutes instead of 24 s.
- **T8 — The ASR file is incomplete by law.** Only structures over 60.96 m (200 ft) above ground or inside
  an airport slope register (47 CFR §17.7). Two counties hold **22** constructed structures. The app says so
  in pane 3, the popup and the draft.
- **T9 — 32 % of California's ASR rows are not standing.** T / A / I (3,799 of 11,867) are terminated,
  canceled or dismantled. Draw C only; G apart ("granted, not built"); never T / A / I.
- **T10 — ASR field numbers.** The FCC's layout is 1-based (status = 9, state = 26, type = 33); a 0-based
  reader is off by one. Fields 16–22 are a named contact person — **never carry them**.
- **T11 — D5's class field is hidden too** (filter-only), and blocks are another universe from locations:
  the pane draws classes, it never counts them.
- **T12 — D6 is technology-neutral and draws only at large scale** (`minScale 50000`). It is not a
  fixed-wireless claim and not drawable over a county; join it by `GRID_ID` at build time (POST, ≤ 150 ids
  per request; one request reset the connection — retry).
- **T13 — The FCC share and the CPUC list disagree in most opportunity cells** (78 of 119 at 100 %). Never
  blend them, never footnote one away; print both under their own names.
- **T14 — The CPUC server can refuse or reset a connection** (`ECONNRESET` once on 2026-10-29). One retry
  after 3 s at build time; in the browser, the served-class pane's designed state.

## 5. Build steps — the house vanilla pattern

Path: **house vanilla** (`strata/docs/guide/building-apps.md` §1) — no React, no bundler, no key. Port
**8121** (the sector's range is 8120–8129); the browser suite's debugging port is **9121**
(`CDP_PORT=9121 node drive.mjs 8121`), one browser suite at a time in the sector.

### 5.0 Guided wizard — the answers that set the defaults

| Question | Default |
|---|---|
| County | Calaveras + Amador (built as one pair; §5.2) |
| Class | All eligible |
| K | 5 km |
| Rule | Opportunity |
| Theme | dark |

### 5.1 Prerequisites and vendoring

`cd strata && pnpm install && pnpm -r build`, then
`node strata/packages/map-controls/scripts/vendor.mjs <app>` and
`node strata/packages/map-controls/scripts/check-drift.mjs <app>` → **OK** (both take the app folder).
`app/package.json`: `"type": "module"`, and **h3-js 4.1.0 as a build-time dependency only** — the browser
never loads it.

### 5.2 Pre-extract (build time) — `app/build-cells.mjs`

`node build-cells.mjs --county Calaveras,Amador` (repeatable for other counties; the selector lists only
what is built). It:

1. downloads D1 (one retry, T14), strips the BOM, **swaps the coordinate columns** (T2), checks the total
   against D2's `1=1` count and the class split against D2's `CASF_ELIG` counts (fail on mismatch), and keeps
   the rows inside the chosen counties (D7 polygons, point test);
2. downloads D4, joins `RA.dat` to `CO.dat` on the unique system id, keeps **CA, status C and G**, writes
   `[lon, lat, status, type, height_m]` — **no name, no contact field** (T10) — for the whole state (the
   nearest structure may be across a county line: 5 of the demo's 119 cells);
3. fetches D3 for the counties' envelope by `objectIds` per T5, keeps the ≈ 1 m geometry for testing (T6),
   and writes a **display copy** simplified to ~50 m, clipped to the county envelope + 10 km;
4. bins each location to its H3 res-9 cell (`latLngToCell(lat, lon, 9)`), tests it against every claim
   (bbox-prefiltered, T7), and finds its nearest constructed and nearest granted structure (haversine);
5. aggregates per cell: `h3, county, n, pri, claimed, claimants[{dba, techCode}], dC, nearestType,
   nearestHeight, dG, centreLat, centreLon` and the boundary (`cellToBoundary`, closed ring);
6. joins D6 by `GRID_ID` (T12) → `fccPct, fccTotal` per cell;
7. writes `data/<pair>/cells.geojson`, `data/<pair>/locations.json` (`[CASF_ID, lon, lat, cls, h3]` — for
   the site-list distance), `data/<pair>/fw-display.geojson`, `data/asr-ca.json`, and
   `data/<pair>/meta.json` (every source's `Last-Modified` / file date, fetch time, the simplification and
   which ids needed the 1 m offset);
8. **fails** unless, for Calaveras + Amador, it reproduces §4.4 exactly: 2,228 locations · 1,669 priority ·
   1,018 cells · exposure 867 / 459 in 484 cells · K = 2/5/10 → 35/119/285 cells, 50/222/567 locations,
   31/160/468 priority · 22 constructed in the counties; and §4.6's 1,018 FCC rows.

### 5.3 Files

```
app/
  index.html          shell: header · notice · main map + tile + strip · pane grid; tokens §2.3
  coverage.mjs        domain, DOM-free: rule(cells, {cls, k, rule}) → selection + counts · popup model ·
                      site-list parse/validate/distance · draft rows (CSV, GeoJSON)
  layers.mjs          ESRI Web Map JSON per map (main · fw · asr · served) + drawingInfo per §2.3,
                      Esri → GeoJSON, LayerDescriptors, the D5 export raster source
  sync.mjs            one-way camera sync + unlink/relink chips (§2.4)
  server.mjs          static server, port from argv/env (8121), opens no sockets
  build-cells.mjs     §5.2
  data/               calaveras-amador/{cells.geojson, locations.json, fw-display.geojson, meta.json} · asr-ca.json
  map-controls/       vendored
  test-coverage.mjs   LIVE suite
  test-render.mjs     OFFLINE suite (+ fixtures/ of the §4 responses)
  drive.mjs           BROWSER suite (CDP_PORT 9121)
  README.md · shots/
```

### 5.4 `coverage.mjs` — the domain

`rule(cells, { cls, k, rule })` → `{ cells[], nCells, nLoc, nPri, other: { nCells, nLoc, nPri } }` where,
for `cls = "priority"`, a cell counts only its priority locations and drops out with none; opportunity =
`claimed === 0 && dC <= k`; exposure = `claimed > 0`. `popup(cell, sites?)` → the six sections of §2.6.
`parseSites(csv)` → `{ sites, rejected[{row, reason}] }`; `siteKm(cell, locations, sites)` = min haversine
from the cell's listed locations to any site. `draftRows(selection, ctx)` → the §5.7 columns. Every function
returns units and vintages with its numbers; no function reads the DOM.

### 5.5 `layers.mjs` — the four map specs

Main: `selected-cells` (GeoJSON from `cells.geojson`, filtered by `coverage.rule`) · `exposure-cells` ·
`counties` (D7) · `hftd` (D8, `visibility: false`). Pane 1: `fw-claims` (display copy) · `cells` (outline)
· `claimed-cells` (hatch). Pane 3: `asr-constructed` · `asr-granted` · `k-rings` (64-gon circles of radius
K around constructed structures within the view + 10 km) · `your-sites` · `cells`. Pane 4: `served` (D5
export as a raster source, opacity 0.7) · `cells`. Every coverage layer carries `kind` from the five-value
list (*provider-reported* · *regulator classification* · *survey / filing band* · *measured sample* ·
*propagation model*) or `registration` / `eligibility list`; SR-1's offline check reads it.

### 5.6 The panes, sync and the cited-absence card

Four `maplibregl.Map`s, each with `mountMapControls` (§2.4). Main `move` → `jumpTo` each linked pane
(centre, zoom − 1.2). A pane's own `dragstart` / `zoomstart` from user input → unlinked (chip). Pane click
→ main `flyTo`. The mobile card is static HTML with the four lines of §2.6 and its two citations; it
scrolls inside the pane (the citations are never clipped).

Lessons the build paid for (keep them): **re-apply layer state on `styledata` only when the hydrate
step actually added a layer** — otherwise `onRestyle → applyLayerState → moveLayer` restyles again and all
four maps render at 60 fps forever (TC.15). **MapLibre re-expands a compact attribution after load** —
re-collapse it once it turns compact (a `MutationObserver`), or the ⓘ text covers the scale bar and a pane
title (TC.13/14). The popup is opened with `focusAfterOpen: false`, so ↑/↓ keep walking the strip.
The **Draft ▾ menu opens to the left** of its button (below it on a phone) — it fell over the main map's
cluster when it opened downward. **Phone (≤ 640 px):** the header folds behind *Details ▾* (class, K, the
rule switch), the page scrolls, the panes become a scroller and the strip is `flex: none` (it was squeezed
to 1 px under pane 1), with its three-tab sheet *Cells · Rule · Sources*.

### 5.7 The draft

**CSV** `DRAFT_internal-planning_<county>_<rule>_K<k>km.csv`:
`# DRAFT — for internal planning — not a BDC filing` · `# Not a BDC availability filing or challenge, not
an ASR record, not an RF propagation result.` · `# rule: <verbatim>` · `# K: 5 km (3.1 mi), straight-line
(haversine)` · `# sources: CASF eligible locations EOY 2024 (list of 27 Aug 2026) · fixed-wireless claims
provider-reported, CPUC EOY 2024 · FCC ASR file 25 Oct 2026 (registration; structures over 200 ft or near
airports only) · FCC 100/20 share, CPUC republication, as of 31 Dec 2024 · FCC BDC blocked (403)` · then
columns `h3_res9, county, centre_lat, centre_lon, casf_eligible_locations, casf_priority_locations,
fw_claimed_locations, fw_claimants, nearest_constructed_km, nearest_type, nearest_height_m,
granted_within_k, fcc_pct_served_100_20, fcc_total_points, your_site_km` (the last only with a site list,
headed `your_site_km (local)`). **GeoJSON**: the same rows as cell polygons, plus top-level `draft`,
`notOfRecord`, `rule`, `k_km`, `sources`. No provider contact, no structure owner, no person.

### 5.8 Local state

`sessionStorage`: `{ county, cls, k, rule, cell, sites }`, each surfaced with *"local — not shared"*; the
URL carries all but `sites`. Nothing else persists.

### 5.9 Run

`node build-cells.mjs --county Calaveras,Amador && node server.mjs 8121` → `http://localhost:8121/`.

## 6. Verify the app

**Offline suite (`test-render.mjs`)** — the shipped domain module against the built data and recorded
fixtures of the §4 responses: §4.4 exactly (2,228 · 1,669 · 1,018 cells; K = 2/5/10 → 35/119/285 cells,
50/222/567 locations, 31/160/468 priority; exposure 867 / 459 / 484); every cell's index is res-9; each
location in exactly one cell (sum of `n` = 2,228); opportunity and exposure never share a cell and are never
added; a split cell is exposure, not opportunity (43); priority-only mode drops cells with none; the §4.5
first three rows in order; every opportunity cell has `fw_claimants` empty; the FCC share is in the popup
model and absent from every rule input; the site-list parser accepts `name,lat,lon`, rejects out-of-state,
non-numeric and missing rows with reasons, and never alters registry figures; CSV first line
`# DRAFT — for internal planning — not a BDC filing`, the not-of-record line, the rule, K in km and mi;
every coverage layer in `layers.mjs` has a `kind`; every tile figure renders a unit and a vintage; no
string "covered", "served" (as a cell state), "over-reported", "subscribers", "take rate", "score" or
"rank" in the UI strings; OpenFreeMap absent from every URL in the four specs; no ASR contact field in
`asr-ca.json`.

**Live suite (`test-coverage.mjs`)** — D2, D3, D5, D6, D7, D8: name, OID-by-type, counts as §4.1 (a
change ⇒ fail loudly: rebuild); CORS for `Origin: http://localhost:8121`; D3's ids ∩ the demo envelope = the
46 built; D4 `HEAD` `Last-Modified` equal to `meta.json`'s (else "ASR file updated — rebuild"); D1's
`Last-Modified` likewise; the gated FCC hosts still 403 (if one answers 200, a person re-reads SR-3); D5's
export at two extents returns two different non-blank PNGs; three sample cells' D6 rows equal the built
`fccPct`.

**Browser suite (`drive.mjs`, CDP 9121, one at a time in the sector)** — first paint with the notice,
sources line and the ASR note visible; four maps loaded, the mobile card present;
`runMapControlsConformance` on the main map `({ tools: { search: true, measure: true }, expect:
{ minLayers: 4, scale: true } })` and on each pane `({ tools: {}, expect: { minLayers: 2, scale: false } })`;
every pane ≥ 300 × 280 px and its title clear of its cluster (bounding boxes); the pane grid and the strip
resizable by drag and arrow keys; each map's drawer resizable; sync — a main pan moves all three panes, a
pane drag unlinks only that pane, relink restores it, a pane click flies the main map; Esc order popup →
tool → drawer → legend isolate → Draft menu → selected cell → unlinked pane, and never clears the site list;
the identify click is inert while Measure is open; light ↔ dark swaps `vt-gray` ↔ `vt-gray-dark` on all
four maps and the authored basemap wins on mount; contrast re-measured ≥ 4.5:1 in both modes; no request
to OpenFreeMap, `www.cpuc.ca.gov`, `data.fcc.gov` or `broadbandmap.fcc.gov` from the browser; phone width
390 px without horizontal scroll, panes as a scroller, strip as a three-tab sheet.

**Demo path (in the browser, screenshots looked at).** (1) Open → Calaveras + Amador, county outlines and
the amber cells on the main map; pane titles read *Fixed-wireless claims — provider-reported (advertised) ·
CPUC EOY 2024*, *Mobile coverage — cited absence*, *Registered structures — registration (FCC ASR) · file
25 Oct 2026*, *CPUC served classes — regulator classification · EOY 2024*; notice + sources line + ASR
note visible. (2) The tile reads **119 cells · 222 locations · 160 priority** at K = 5 km; move K to 2 →
**35 · 50 · 31**, to 10 → **285 · 567 · 468**, back to 5; click the first strip row (`892832c76c3ffff`,
Amador, 26 · 26, 3.27 km LTOWER 25.6 m) → the main map frames it, all panes flash it, the popup lists six
sections with *"no claim over any listed location"* and the FCC share under its own name; switch to
*Exposure* → **484 cells · 867 locations · 459 priority**, K greyed, the opportunity count muted on the
second line. (3) Draft ▾ → CSV and GeoJSON; open both: the draft line, the not-of-record line, the rule,
K in km and mi, 119 rows, the §4.5 first three rows; import a two-row site list → the *your site km* column
and the fourth tile line appear, the 119 is unchanged; Clear sites.

**Added at TC.16 (gate walk).** A second real click on the chosen strip row releases it (no popup, no
selected row, no `cell=` in the URL) and a third adopts it again; switching Opportunity → Exposure with a
cell chosen releases it and closes its popup. **Connection 1** (county change) cannot fire in the browser
— one county pair is built; the selector's *"+56 counties not built"* says so — so the browser total
counts connections 2–13 by real input and lists 1 as untested.

**Sector checks.** No polling timer (grep `setInterval`); no adoption / household / BEAD-PAU / drawn-area
UI; every count says cells or locations; nothing sums locations with blocks; "covered" appears nowhere;
every capped list says `+N more`; the mobile pane never draws a basemap.

### 6.1 Handback — stage 3c-4 (TC.16, 2026-10-29)

**Run.** `cd app` · `node test-coverage.mjs` (live) · `node test-render.mjs` (offline) · `node server.mjs 8121` then
`CDP_PORT=9121 node drive.mjs 8121` (browser) · `node build-cells.mjs --check` (the §4.4 figures on the built files) · from
`strata/`: `node packages/map-controls/scripts/check-drift.mjs <path to this app's app/ folder>`.

**Counts (all re-run 2026-10-29).** live **205 / 0** (85.6 s, 38 requests, 0 retries) · offline **490 / 0** · browser
**314 / 0**, with map-controls conformance on **each** map, scoped to its container: main **25 / 0** (`tools: search ·
measure`, metric scale) · fw **23 / 0** · asr **23 / 0** · served **23 / 0** (no tools, no scale) · check-drift **OK 1.0.4,
40 files**. 1,009 assertions in all — inside the 300–580-per-suite bar for browser and offline. The live suite is smaller
because it covers six bound layers and two files; everything it does not cover is fixed in the offline fixtures.

**Demo path (shots/, looked at).** `demo-1-orient.png` — Calaveras + Amador with the amber cells, four pane titles verbatim,
notice + sources + ASR note; `demo-2-aha-tile.png` — **119 cells · 222 locations · 160 priority** at K = 5 km (K 2 → 35 · 50 ·
31, K 10 → 285 · 567 · 468, by real keys); `demo-2-aha-popup.png` — first row `892832c76c3ffff` (Amador, 26 · 26, 3.27 km LTOWER
25.6 m), six-section popup, flash on all four maps; `demo-2-exposure.png` — **484 · 867 · 459**, K greyed, the opportunity
count muted, **no stale popup** (TC.16 fix); `demo-3-sites.png` + `demo-3-draft.csv` — 119 rows, the §4.5 first three, the
draft and not-of-record lines. Also `basemap-gallery.png`, `pane-legends.png`, `drawer-layers-main.png`, `theme-light.png`,
`laptop-1366.png`, `phone-cells.png`, `phone-sources.png`.

**Gate walk (app-design §7, by hand per the C-4 ruling).** The first screen answers the purpose (rule + 119 · 222 · 160 on
open) ✓ · the silhouette is ALLOCATION's `insets-grid` (main map + 2 × 2 panes + strip), not N1's tray ✓ · 12 of 13
connections fire by real input. The signature loop works end to end: rule → tile → strip → popup → panes flash → draft. ✓ ·
every layer id and field is verified live (§4.1, live suite) ✓ · phone 390 px: no sideways scroll, header folded, three-tab
sheet ✓ · the strip (160–360), the pane grid (620–760) and every map's drawer resize by drag and keys ✓ · each map has the
standard cluster. Only the main map has tools (search · measure + a metric scale). The gallery ticks `vt-gray` /
`vt-gray-dark`. ✓ · the legend filters, isolates on shift-click and clears on Esc on the main map. The tile never changes, so
every denominator is kept. The panes have read-only legend cards. ✓ · **a table row releases on a second click: FAILED** (a
second click selected the row again) — fixed in TC.16 ✓ · **the popup follows the rule: FAILED** (an Opportunity popup stayed
open after the switch to Exposure) — fixed in TC.16 (a cell that leaves the set is released) ✓ · one accent and semantic
pane colours; contrast measured in both modes (worst: dark 6.63, light 6.01) ✓ · the basemap is keyless and first paint is
not blocked ✓ · no write path ✓ · vanilla house pattern. The missing synced-maps widget is reported as a library gap (§7). ✓
· opens on its signature, confirmed by screenshot ✓ · nothing synthesized: the mobile pane is a cited absence, and caps say
`+N more` ✓.

**Fixed in TC.16.** Second click on the chosen strip row releases it (`toggleRow`). A rule, K or class change releases a cell
that left the set and re-describes one that stayed (`reconcileChosen`). The site-list empty state is two lines, not three, at
1366 px, and the full §17.7 sentence stays in the header. The recipe is corrected: pane legend card + its Esc step (§2.4),
*Priority only* semantics + 84 · 256 (§2.6), the selection rule (§2.6), the D5 live-suite extents (§4.1), and the build
lessons (§5.6: restyle loop, attribution re-expansion, popup focus, Draft menu placement, phone fold). §6 has the new
assertions and connection 1. Assertions added: offline +5, browser +3.

**Honest limits.** Only Calaveras + Amador is built, so connection 1 (county change) never fires. The selector says *"+56
counties not built"*. The FCC registry holds only structures over 200 ft or near airports, so "within K" means within K of a
*registered* structure. That limit is stated on the header, in the popup and in the draft, and the customer's site list fills
it locally. K is straight-line (haversine), not RF reach. FCC 100/20 shares are shown apart and never enter the rule (78 of
the 119 opportunity cells read 100 %). Mobile coverage is a cited absence (FCC BDC 403 at three times). Claims are
provider-reported (advertised) CPUC EOY 2024 polygons. Cosmetic: at 1920 × 1080 the pane grid stops at its 760 px ceiling,
which leaves empty space under the panes.

**Unverified.** Firefox / Safari were not run (headless Chrome only). The light theme was checked on desktop and by contrast
measurement, not shot at phone width. The D5 byte sizes in §4.1 come from extents the harvest did not record, so the live
suite asserts only two different non-blank PNGs.

## 7. Harvest — gaps into `strata/docs/troubleshooting.md`

Filed at merge time (each a trap or gap this recipe met):

- **The CPUC provider-polygon layer's geometry is too big to fetch by envelope** (T5) — per-`objectIds`,
  3 at a time, ≈ 1 m offset fallback.
- **Simplifying a claim polygon changes a point-in-polygon count** (T6) — test on full geometry, simplify
  only the display copy.
- **ASR: incomplete by law, 32 % not standing, 1-based field numbers, personal contact fields** (T8–T10).
- **The FCC fixed-availability H3 layer is technology-neutral and large-scale only** (T12) — a join by
  `GRID_ID`, never a claim lane.
- **Library gaps (reported, not fixed):** no H3 in the library (cells built with h3-js at build time); no
  synced-maps widget (the app's `sync.mjs`); `runMapControlsConformance` is run per map and summed by the
  app.

## 8. Sources

- 47 CFR §1.7004 (BDC availability rules) and §17.4 / §17.7 (antenna structure registration) — Cornell
  LII, read 2026-10-29.
- FCC, *Specifications for Data Downloads from the National Broadband Map*, v2.4 (28 Jun 2024) — H3 res-9
  publication grid; technology codes 70 / 71 / 72.
- FCC, *Explanation of Codes Used in Tower Public Access Files* (`pubacc_asr_codes_data_elem.pdf`) and the
  ULS complete file `r_tower.zip` (weekly; 25 Oct 2026).
- FCC DA 24-64 (19 Jan 2024), challenge outcomes.
- CPUC ArcGIS server, CPUC folder: `CPUC_EOY_2024_Provider_Identify`, `…_Fixed_Consumer_Served_Status`,
  `…_FCC_Availability`, `…_CASF_Infrastructure_Eligibility_v2`, `…_Political_Boundaries` (EOY 2024).
- CPUC, CASF eligible-locations public CSV (27 Aug 2026).
- H3 resolution table (h3geo.org); h3-js 4.1.0.
- Once the shared harvest is merged, every source above is in `.private/data_sources/data_sources_ca.md`
  § [telecom] CPUC broadband server (the CPUC layers) and § [telecom] CPUC broadband downloads (the CASF CSV), and in
  `.private/data_sources/data_sources_national.md` § [national] FCC (the ASR file, BDC gated).
