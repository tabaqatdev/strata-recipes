# Recipe — Sales Territory Design (Marketing)

> **Researched** — §1 written 2026-10-29 (Step 3a); §2–§8 written 2026-10-29 (Step 3b), every cited source
> re-probed 12:00–12:08Z. Market US-California (Los Angeles County) · English only · read-only (local
> proposal) · house vanilla pattern · port 8131. No earlier recipe or app exists: built from nothing.

**Template:** `compare-swipe` — Compare / Swipe (Current | Proposed).

**Published brief** (category "Marketing"): "Balanced territories by potential, workload and travel" ·
Standard: Territory alignment practice.

---

## 1. Study — the business, the decision, the number only this app gives

### 1.0 The one business question

> **For a field team's current territories, how far out of balance are they on a named metric —
> accounts (workload), potential, or reach (travel) — and which ZIP moves bring the spread back inside a
> stated tolerance, at what disruption (accounts that change rep), without lengthening any rep's
> straight-line reach beyond a stated limit?**

It is asked so sales operations can hand the CRM a **draft re-alignment** before the quarter. The answer
is the same ZIPs drawn twice — today's alignment and the proposed one, side by side — and one diff
statement: spread before → after on the named metric, ZIPs and accounts moved, and the largest reach
change of any rep. The published line is answered literally: *potential* (a named potential metric per
territory), *workload* (accounts per rep, the register named), *travel* (straight-line reach from each
rep's base, labelled; an engine only if one is named).

### 1.1 The decision it drives, and who makes it

- **Decision:** which ZIPs move to which rep in the next alignment — and therefore whose book, call plan
  and (downstream, elsewhere) quota changes. A move that improves balance but disrupts many accounts, or
  stretches one rep's reach, is a trade the decider makes with the numbers on screen.
- **Who decides:** the **head of sales operations** (VP Sales Operations, Route-to-Market or Commercial
  Excellence lead) at a beverage, beverage-alcohol or CPG distributor, or any field team covering
  independent retail. The user is their **sales-ops analyst**, who prepares the proposal for the regional
  sales director and is asked "why does Rep C lose that ZIP, and what does it do to her drive?"
- **Cadence:** at each re-alignment trigger — a rep leaves, a warehouse closes, suppliers or accounts are
  added — and at the annual plan. The county and the metric change; the method does not.

### 1.2 How the market does this today — benchmarks read 2026-10-29

Each was opened and read on the date above; claims are the vendor's or author's own unless marked.

| Product / source | What it does for alignment (as read) | What it balances on | Source (page date) |
|---|---|---|---|
| **Esri ArcGIS Pro — Territory Design** | "Territory Design is part of the Business Analyst extension"; Set Balance Variables "specifies the variable to be used in the balance process" (equal weights if none set); "If no balance variables are set, the Solve Territories geoprocessing tool creates territories based on compactness"; "Since the centers are randomly determined, rerunning the Solve Territories tool may generate different results" | any variable the user sets, weighted | pro.arcgis.com/en/pro-app/3.1/help/analysis/business-analyst/what-is-territory-design-.htm (Pro 3.1 doc, undated; "Available with Business Analyst license"; the `latest` URL now redirects to doc.esri.com and 404s) |
| **Salesforce Maps — Territory Planning** (release) | "Workload Variation … factoring in rep skill sets, seniority, and other capacity constraints when balancing territories"; per territory "contiguous or non-contiguous"; "visually overlay an existing territory plan on top of a new or proposed plan"; an "advanced optimization engine" carved 3,000 territories for one customer | workload with capacity constraints | salesforce.com/news/stories/new-salesforce-maps-innovations-… (2022-01-26) |
| **Salesforce Maps — Territory Planning** (practitioner walk-through) | "Territories can be balanced on any numerical value"; Optimize assigns units automatically, proposed changes reviewed before applying, locked units do not move; "Nothing they do within the alignments will take effect in Salesforce before publishing" — publish to Enterprise Territory Management, to fields, or **CSV export** | any numeric field, incl. calculated attributes | salesforceben.com/a-deep-dive-into-salesforce-maps-territory-planning/ (2023-10-13, updated 2023-12-05 — a third party, not Salesforce) |
| **Maptitude (Caliper) — Creating Territories** | territories "created from the chosen geographic layer, such as postal codes, ZIP Codes, or Census Tracts"; tracking fields summed per territory to "show you the numerical and percent deviations" from balancing values; Export List writes each base feature and its territory to Excel. A separate Balanced Territories add-in (beta) builds ZIP territories to equal values | the user's tracking fields, against a target | caliper.com/learning/maptitude-help/main/creating-territories.htm (©2026); desktop software |
| **eSpatial — Territory Optimization** | "the strategic process of balancing a sales representative's workload and market potential"; "balance the Workload Index across all regional, district, and representative-level hierarchies"; "Salesforce integration" | quota attainment, TAM, deal cycle, drive-time vs face-time (vendor's list) | espatial.com/sales-territory-mapping-software (©2026) — export not described |
| **ZS (as reported)** | "56 percent of the territories it studied were significantly out of balance" — workload "at least 15 percent higher or lower than the ideal"; good alignment can "boost total revenue by 2 to 7 percent with exactly the same sales force"; disruption is minimal "provided the selling firm has an effective transition program in place" | revenue opportunity and workload; travel inside a profit model | sellingpower.com/2010/02/02/5587/territorial-dominance-perfect-balance (trade press, H. Canaday, 2010 by URL) |
| **Axtria — whitepaper** | a good alignment balances "workload and sales opportunities among different territories"; territories "drift" — "up to 50% of sales territories could become 20% too large or too small" in a year; re-alignment incurs "a significant cost due to 'disruption' of existing customer relationships" | workload, opportunity, disruption cost | insights.axtria.com/…/Axtria-Insights-WP-Agile-and-Adaptive-Sales-Territory-Alignment.pdf (July 2017) |

**What the benchmarks teach the design.**

1. **Every tool balances on "any numerical value" the user brings — none of the pages read asks where
   the accounts came from.** The balance figure is only as good as its account register. Here the metric
   is named **and** its register, filter and vintage are on every figure (SR-1).
2. **Optimisers are opaque and, in the incumbent's own words, not reproducible** (random centres). This
   app's proposal is **click-to-move**, with any "suggest a move" aid deterministic and labelled a
   heuristic, never "optimal". Same input, same output — tested.
3. **Disruption is the cost every practitioner names** (ZS, Axtria) and no tool page read puts it beside
   the balance figure. Here **accounts that change rep** are counted in the diff statement next to the
   spread.
4. **The incumbents separate the plan from the record** — Salesforce's own flow changes nothing until
   *publish*, and one publish path is a CSV. This app stops **before publish**: its output is the
   ZIP → territory import file, titled a draft. The CRM stays the record.
5. **Overlaying current and proposed is the working view** (Salesforce Maps); here the two alignments are
   two synced panes of the same ZIPs, which is what the template gives.
6. **Contiguity is a per-territory option, not a law** (Salesforce). Here a non-contiguous proposed
   territory is **flagged, not forbidden**.
7. **Account lists go into the vendor's cloud** in the CRM-native and SaaS tools; desktop Maptitude keeps
   them local. "Your file stays on this machine" is therefore a property this app shares with desktop
   GIS — the claim is made plainly, not as a unique edge.

### 1.3 The standards it answers — read 2026-10-29

- **Territory-alignment practice** (no standards body; the practice as documented by its consultancies
  and the operations-research literature): alignment groups small geographic units into territories,
  **balanced** on workload and potential, **contiguous** and **compact**, with **disruption** minimised
  (ZS via Selling Power; Axtria 2017 above; the Zoltners & Sinha 1983 *Management Science* review is the
  academic source — cited from its bibliographic record, not opened). *Consequence:* the four practice
  criteria become four visible readings — spread on the named metric (max/min and coefficient of
  variation), contiguity flag, reach, accounts moved — and "balanced" means **within a stated ± tolerance
  of the mean**, never an unqualified word.
- **Census ZIP Code Tabulation Areas** (census.gov ZCTA page, last revised 2023-08-10): ZCTAs are "a
  geographic product of the U.S. Census Bureau" built so USPS ZIP Codes can be mapped; USPS ZIPs are
  assigned to delivery points, "a point-based dataset unsuitable for mapping"; **not every ZIP has a
  ZCTA**; "All 2020 ZCTA boundaries are 2020 Census tabulation block boundaries." *Consequence:* the
  assignment unit is the **2020 ZCTA**, and an account's premises ZIP is joined to it ZIP5 = ZCTA5 with
  the **unmatched count shown**, never dropped; the premises census tract is a cross-check. The CRM
  import says "ZCTA (2020 Census) ≈ USPS ZIP".
- **California ABC licence classes** (ABC License Summary Counts FY 2025/26, state totals, read):
  "TYPE 20 - Off-Sale Beer And Wine" 13,378 · "TYPE 21 - Off-Sale General" 14,546. *Consequence:* the
  account register is **active off-sale licences, types 20 and 21** — grocery, convenience, liquor and
  wine retail that sells sealed product to take away. It is a complete public universe **for a
  beverage-alcohol route**; for a non-alcohol CPG team it is a **proxy** (stores without a licence are
  missing) and the About says so. Accounts are counted as distinct ABC file numbers.
- **CCPA as amended by the CPRA** (California Attorney General's CCPA page, updated 2026-08-28, read):
  "Personal information is information that identifies, relates to, or could reasonably be linked with
  you or your household"; it "does not include publicly available information"; "CPRA amends the CCPA;
  it does not create a separate, new law." *Consequence:* the public licence register is public record;
  a **real rep roster and rep home bases are personal information** about identifiable employees, so a
  customer's roster and account file are loaded locally, never sent to a geocoder, router or tile host,
  and the demo uses generated reps ("Rep A…H") on public geometry. Spoken, never claimed as compliance.

### 1.4 Honest scope

- **Not of record.** A draft alignment — **not the CRM, not a comp or quota plan, not a forecast, not a
  route plan.** Footer and every export: *"Draft alignment — your CRM and comp plan are the record."*
- **The write rule (answered).** As published, "territory design" implies a shared, multi-user edit of a
  territory layer — that would be a write path, so it is **reshaped**: today's alignment is read-only;
  the proposed alignment, the metric, the tolerance and the reach limit are **local — not shared**, and
  exported as a **ZIP → territory CSV** (`zcta, territory_id, territory_name, rep`) for CRM / territory-tool
  import, plus GeoJSON and a before/after balance sheet. An optional write of the proposal to the
  **customer's own** authenticated ArcGIS service is documented in §5 and never required; without it the
  app is fully read-only.
- **What is real and what is generated.** The **accounts are real**: California ABC active off-sale
  licences (types 20/21) from ABC's daily public export — Los Angeles County 5,808 accounts, all inside the
  county's 319 ZCTAs, 275 ZCTAs holding at least one, median 21 per ZCTA, max 74 (probe 2026-10-29, Step 2).
  The export carries **no coordinates** (premises address, ZIP, census tract) and states **no licence**;
  it is labelled "CA ABC public record — no licence stated" and its update line is the vintage. The
  **rep roster, rep bases and today's alignment are SYNTHETIC-DEMO**: generic names (Rep A…H), today's
  territories seeded on the county's eight published Service Planning Areas (public geometry, assigned to
  ZIPs by internal point — §2.6), each base a public ZCTA internal point — badged on the layer, the legend,
  every figure and every export, and replaced by the customer's own files.
- **Potential is a named proxy, not demand.** Potential per ZCTA is the Census 2020 housing-unit count
  (`HU100`, public domain) of the ZCTA itself — no apportionment, never a sales forecast or a dollar figure
  without a cited multiplier (picked at Step 3b; the enriched-tract total agrees within 0.2 %).
- **Travel is straight-line.** Reach = straight-line distance from a rep's base to the centroid of each
  assigned ZCTA (max and account-weighted mean), labelled. No route, no visit sequence, no drive time
  unless an engine is named and precomputed — and no customer or rep location is ever sent to a router.
- **No invented model.** No optimum is claimed; no Huff, no footfall, no revenue lift. The ZS 2–7 % and
  Axtria figures are context in About, never applied to this data.
- **Never silently truncated** ("+N more"); a ZCTA with no account is a designed state (zero, not blank),
  and an account whose ZIP has no ZCTA is counted as unmatched.
- **Market: US-California, Los Angeles County.** The market is where the data is verifiable, not
  necessarily where the buyer is — LA holds 5,808 of California's 26,603 active off-sale accounts (22 %), the
  largest county base in the register, and that register was probed twice (2026-10-28 challenged, 2026-10-29
  served).
- **English only.** The category's published roster carries an Arabic name for this solution; a
  second-language audience is an **out-of-scope finding**, not a feature.

### 1.5 The new number — the demo story's "aha"

> **"Today's alignment is A× out of balance (max/min accounts per rep, CA ABC off-sale 20/21, ZCTA 2020);
> the proposal brings it to B× — inside ±T % — by moving C ZIPs and N accounts, and no rep's
> straight-line reach grows more than D mi."**

The benchmarks read report balance on whatever field they are given; none puts **disruption** (accounts
that change rep) and the **worst reach change** in the same statement as the spread, and none ties the
spread to a named public account register. The measured basis: **5,808 real accounts on 298 ZCTA units**
(of the 319 that touch the county, 21 edge slivers hold no county account), median 19 per unit, max 74
(90201), 23 with none.

**Computed at Step 3b (§4.6), literally:** A = **5.80×** (SYNTHETIC-DEMO alignment seeded on the 8 Service
Planning Areas) → B = **1.25×**, every rep inside **±15 %**, by moving C = **25 ZIPs** and N = **917
accounts**; no rep's farthest ZIP grows more than D = **1.1 mi** — and the honest cost the same statement
carries: Rep A's account-weighted mean reach grows **9.6 mi** (13.3 → 23.0). Balancing accounts leaves
potential at 1.72× (5.52× today).

## 1.1 Sibling collisions — what each neighbour owns, and what that forbids here

The category's **competitor-and-whitespace app** asks where to **open**: it ranks pockets of unserved
households with rank numerals and lets the user pin them into a compare tray for a shortlist. This app
covers accounts that already exist: **no rank numerals, no pin tray, no whitespace**, and its unit is the
ZIP assigned to a rep, not a pocket of tracts.

The category's **catchment-and-market-share app** builds catchments of customers around our stores,
prints our share as a live fraction and lays competing registers out as a bench of denominators with a
spread band. This app's areas are **assignments of accounts to people**: no share, no catchments, no
denominator bench and no spread band — its "spread" is the balance between reps on one metric, stated
as a ratio and a coefficient of variation.

A **financial-services cash-routing app** sequences a field crew's stops, schedules replenishment and
prices the run. This app **draws no route, orders no visits and prices nothing**; reach is a labelled
straight-line distance from a base.

Other sectors' **compare-swipe apps** (a climate-scenario explorer, a mitigation-prioritisation planner)
use two panes for horizons, scenario pathways and portfolios under a funding line. Here the two panes are
**the same ZIPs under two alignments** — no horizon stepper, no pathway, no funding line.

A planned **transportation last-mile coverage app** will draw service areas around depots; when it is
built, it owns service-area coverage and travel-time areas. This app owns who covers which accounts.

**Verdict (Step 3a):** the pick holds and nothing invalidates it; the write question is answered by the
reshape already ruled (local proposal → CRM-import draft). Design consequences for Step 3b: (1) the diff
statement carries **disruption** — ZIPs and accounts moved — beside the spread and the worst reach
change; (2) the proposal is click-to-move, any suggestion **deterministic** and labelled a heuristic;
(3) accounts join ZIP5 → ZCTA5 with an **unmatched** count; ABC types 20/21 are a beverage-alcohol
universe and a **proxy** for other CPG — said in About; (4) potential: the 2020 Census ZCTA layer's own
housing-unit and population counts are a public-domain candidate that needs no tract-to-ZCTA
apportionment — Step 3b probes it against the enriched-tract households (which carry the blank-licence
caveat) and picks one, stated; (5) a real rep roster and rep homes are personal information — never sent
anywhere, generated reps in the demo.

---

## 2. UI design spec

`Template: compare-swipe` — Compare / Swipe (Current | Proposed). Family: **split screen** — two synced map
panes of the same ZIPs side by side, one diff strip beneath both. Light "sales-ops desk" theme by default (a
proposal prepared in daylight for a regional director); the screenshot in §6 confirms it against dark.

**The signature loop.** Pick a **metric** (accounts · potential · reach), a **tolerance** (± % of the mean)
and a **reach limit** (+ mi) → the **Current** pane (read-only) shows today's alignment and the **Proposed**
pane starts as its copy → click a ZIP in **Proposed** and give it to a rep (an assignment picker lists the
edge-adjacent reps first), or press **Suggest a move** for the next deterministic suggestion, or **Run to
±T %** to apply suggestions one at a time until every rep is inside the band → the **diff strip**
recomputes on every move: spread before → after (max/min and CV) on the named metric, reps inside the band,
ZIPs and accounts that change rep, and the largest reach change → **Export** the proposed alignment as the
ZIP → territory import file, titled *"Draft alignment for CRM import — your CRM and comp plan are the
record"*. Extents sync both ways; one rep palette and one legend serve both panes.

**The three demo moments this must make possible.**
1. *Orient* — the app opens on Los Angeles County, metric **accounts**, tolerance **±15 %**, reach limit
   **+5 mi**: both panes show 298 ZIPs filled by Rep A…H (badged **SYNTHETIC-DEMO**), each rep's base ◆, and
   the strip reads per rep **A 209 · B 1,213 · C 928 · D 718 · E 405 · F 508 · G 831 · H 996 accounts** —
   *"5.80× (max/min) · CV 0.430 · 6 of 8 reps outside ±15 % of 726 · CA ABC off-sale types 20/21, active,
   updated 2026-10-29 · ZCTA 2020"*.
2. *The number only this app gives* — press **Run to ±15 %**: 25 suggested moves apply one by one (each
   in the move log) and the strip reads **"Today 5.80× → proposed 1.25× (max/min accounts per rep) · CV
   0.430 → 0.082 · all 8 reps inside ±15 % · 25 ZIPs and 917 accounts change rep · no rep's farthest ZIP is
   more than 1.1 mi further out (Rep F) — but Rep A's average account is 9.6 mi further from base (13.3 →
   23.0 mi)."** Switch the metric to **potential** and the strip says the trade honestly: *"housing units
   5.52× → 1.72× — 5 of 8 reps still outside ±15 % on potential."* Click ZIP **90201** (74 accounts, the
   largest) in Proposed to show a manual move and its effect before undoing it.
3. *The export* — **Export ▾** → ZIP → territory CSV + GeoJSON + one-page before/after balance sheet (PDF),
   each titled *"Draft alignment for CRM import — your CRM and comp plan are the record"* and carrying
   **SYNTHETIC-DEMO** in the filename and header while the demo roster is loaded.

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
> Recommended · More basemaps, ≤ 3 recommended extras), the theme-following pair (`osm`/`osm-dark`, or
> `vt-gray`/`vt-gray-dark` under faint choropleth — chosen by screenshot), tools only where §2 argues for
> them, and Esc closing popup → tool → drawer → app steps. **No OpenFreeMap.** Exports are titled "draft
> for <the system that is the record>".

**The sector rules, as this app binds them.**

| Rule | The rule here | On screen | In every export |
|---|---|---|---|
| **Name the denominator** | Every balance figure names its **metric** (accounts = distinct ABC file numbers, types 20/21, `LIC` + `ACTIVE`; potential = Census 2020 housing units `HU100`; reach = straight-line miles), its **unit** (2020 ZCTA, TIGERweb), the **register and its vintage** (the export's own "Updated …" line and `Last-Modified`), and the **spread** as max/min **and** CV. "Balanced" is never a bare word: it is *"inside ±T % of the mean (M)"*. One account register is bound (a licence universe); the OSM shop register is a different universe (shops, not licensees) and is named in About, not mixed in | The denominator line under the header; every strip figure carries a chip: *"accounts · CA ABC off-sale 20/21 · Updated Thursday 29th of October 2026 03:50:22 AM · ZCTA 2020"* — the vintage is the export's own line 1, quoted verbatim, never re-formatted (corrected at MK.16) | Columns `metric`, `register`, `register_updated`, `unit_vintage`, `tolerance_pct`, `reach_limit_mi`, `method` on every row; PDF method box |
| **Customer data stays inside** | The customer's three files — **accounts** (CSV with a ZIP column, or lat/lon), **roster** (`rep, territory_id, base_zcta`) and **current alignment** (`zcta, territory_id`) — load through `upload`, are parsed in the browser and replace the public register and the SYNTHETIC-DEMO lanes. Accounts are counted per ZCTA; a row whose ZIP has no ZCTA is counted *"unmatched"*, never dropped. Rep bases are drawn **only at a ZCTA internal point**, never at an address; no geocoder is injected; **no request carries a row** | Persistent line: *"Your file stays on this machine — nothing you load is sent anywhere"*; per-ZIP counts under 5 from a customer file show *"< 5"* — **on screen only**: the exports keep the exact counts, because they go back to the customer's own CRM (built at MK.14) | Footer repeats the line; an export made with a loaded file says *"computed with your files (local)"* |
| **SYNTHETIC-DEMO** | **Used** for the rep roster, the bases and today's alignment (§2.6): Rep A…H are generic names; today's territory of each = one Los Angeles County **Service Planning Area** (public geometry, DPH 2022), assigned to ZIPs by internal point; each base = a public ZCTA internal point. The accounts are **real** (public register) and are never labelled synthetic; a figure that depends on the alignment (every per-rep number) inherits the badge | `SYNTHETIC-DEMO` badge on both panes' territory layer rows, the legend, the strip header and each per-rep bar; *"replace with your roster and alignment"* button | `SYNTHETIC-DEMO` in every filename and in the header row while demo lanes are loaded; column `synthetic` = `roster+alignment` |
| **Method named, no invented model** | Reach = straight-line (haversine, 3,958.8 mi) from the rep's base to each assigned ZCTA's **internal point**, reported as the farthest ZIP and the account-weighted mean. No route, no visit order, no drive time, no call-capacity model, no revenue lift. **Suggest a move is a heuristic**, deterministic and labelled — never "optimal" (§2.6) | Method chip *"straight-line from base · internal points"*; *"heuristic — not an optimum"* on the Suggest button tooltip and the move log | `method` column; PDF method box lists the heuristic rule and its stop condition |
| **Not of record** | *"Draft alignment — your CRM and comp plan are the record."* The app is not the CRM, not a comp or quota plan, not a forecast, not a route plan | Persistent footer, never dismissible | Title row of the CSV, PDF title and footer, GeoJSON `name` |
| **Standards spoken** | Territory-alignment practice (balance on workload and potential; contiguity; compactness; disruption) · Census ZCTAs (2020; not every USPS ZIP has a ZCTA) · CA ABC licence classes 20 / 21 · CCPA/CPRA (spoken, not claimed) | About panel, each with its source and the date read | PDF "Standards" box |
| **Brand identity honest** | Accounts are keyed by **ABC file number**; DBA names appear only in a ZIP popup's "top premises" list as nominative text (blank DBA ⇒ *"no DBA on file"*, never merged by name). No logos | ZIP popup | The CSV is per ZIP — no premises names leave the app |

**Sibling devices this app must not carry.** The category's competitor-and-whitespace app ranks pockets of
unserved households with rank numerals and lets the user pin them into a compare tray: no rank numerals,
no pins, no whitespace here — the unit is the ZIP assigned to a rep. The category's catchment and
market-share app builds catchments around our stores, prints our share as a live fraction and lays
competing registers out as a bench with a spread band: no share, no catchments, no denominator bench, no
spread band — this app's "spread" is the balance between reps on one metric. A financial-services
cash-routing app sequences a crew's stops, schedules replenishment and prices the run: nothing here is
routed, ordered or priced. Other sectors' compare-swipe apps step through horizons, scenario pathways or
portfolios under a funding line: none here — the two panes are the same ZIPs under two alignments, and the
divider is a pane boundary, not a slider over one map. A planned transportation coverage app will own
service areas and travel-time areas; this app owns who covers which accounts.

### 2.1 The skeleton

**Desktop (≥ 1280 px).** Two map panes (Current left, Proposed right; they open 50 : 50, the divider drags between 30 and
70 %, keyboard-operable), each with the standard cluster top-right inside it; the diff strip spans both beneath (opens at 220 px tall; 160–420 px, resizable); the
move log is a drawer of the strip; each pane's Layers/Basemap drawer opens beside its own cluster.

```
┌ HEADER: Sales Territory Design · Los Angeles County · metric [accounts | potential | reach] · tolerance ±[15] % ·
│         reach limit +[5] mi · [Suggest a move] [Run to ±15 %] [Undo] [Reset] · data ▾ (load your files) · [Export ▾] · ◐ ┐
├ DENOMINATOR LINE: accounts = CA ABC off-sale 20/21, active (updated 2026-10-29) · unit ZCTA 2020 (TIGERweb) · potential  ┤
│ HU100 Census 2020 · reach straight-line from base · SYNTHETIC-DEMO roster + alignment · local — not shared · Your file… │
├ CURRENT · today (read-only) ─────────── ┌ cluster ┐ ┬ PROPOSED · your draft (click a ZIP) ───────── ┌ cluster ┐ ┤
│  298 ZIPs filled by Rep A…H            │+ − ⌂│☰ ▦ ◧ ⛶│ │  same ZIPs; moved ZIPs hatched + "moved" tag  │+ − ⌂│☰ ▦ ◧ ⛶│ │
│  bases ◆ (generated)                    └─────────┘ │  bases ◆ · selected ZIP halo                  └─────────┘ │
│  rep letters at territory centres                    │  assignment picker at the clicked ZIP                        │
│  scale ▭                                             │  scale ▭                                                     │
├══════════════════════════════════════════════════════╧══════════════════════════════════════════════════════════════┤
│ DIFF STRIP · SYNTHETIC-DEMO · local — not shared                                                         [move log ▸] │
│ Today 5.80× → proposed 1.25× (max/min accounts per rep) · CV 0.430 → 0.082 · inside ±15 %: 2 → 8 of 8 reps          │
│ 25 ZIPs · 917 accounts change rep · farthest-ZIP reach +1.1 mi at most (Rep F) · mean reach +9.6 mi (Rep A)           │
│ A ▇▁ 209→654  B ▇▇▇ 1,213→817  C ▇▇ 928→817  D ▇ 718→718  E ▅ 405→653  F ▅ 508→693  G ▇ 831→737  H ▇▇ 996→719  │
│ ── band 617–835 (±15 % of 726) ───────────────────────────────────────────────────── legend: Rep A…H · moved · base │
├──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┤
│ FOOTER: Draft alignment — your CRM and comp plan are the record.                                                      │
└ STATUS (transient only) ──────────────────────────────────────────────────────────────────────────────────────────────┘
```

**Phone (≤ 640 px).** The header wraps (metric and tolerance on row 1); the denominator line and footer wrap
and are never hidden; one pane at a time under tabs **Current · Proposed** (the extent is shared, so switching
tabs keeps the view); the diff strip stays pinned under the pane as a two-line summary that expands to the
per-rep bars; the assignment picker is a bottom sheet with rows ≥ 44 px.

### 2.2 The `AppLayout` sketch (for the record — the build ships the house vanilla pattern, §5)

The registry has a `swipe` (two overlaid panes and a draggable divider) but no **side-by-side synced pair** of
maps with a shared diff strip; the vanilla build implements the pair app-locally (§2.8). The sketch names the
two maps as ordinary `map` widgets in a `splitter` (side by side, the divider draggable 30–70 %), the strip
as a bottom `panel` (its `width` is the size along the dock axis — the height here) and a placeholder with its
fallback.

```jsonc
{
  "version": "1",
  "theme": { "$ref": "§2.3 ThemeSpec" },
  "pages": [{
    "id": "alignment", "type": "fixed",
    "header": { "kind": "flow-row", "children": [
      { "kind": "widget", "widget": { "id": "title", "type": "text", "props": { "as": "h1", "content": "Sales Territory Design" } } },
      { "kind": "widget", "widget": { "id": "metric", "type": "filter", "props": { "label": "Metric", "options": ["accounts", "potential", "reach"], "multiple": false } } },
      { "kind": "widget", "widget": { "id": "tolerance", "type": "filter", "props": { "label": "Tolerance ± %", "options": ["10", "15", "20", "25"], "multiple": false } } },
      { "kind": "widget", "widget": { "id": "reachLimit", "type": "filter", "props": { "label": "Reach limit + mi", "options": ["2", "5", "10"], "multiple": false } } },
      { "kind": "widget", "widget": { "id": "suggest", "type": "button", "props": { "label": "Suggest a move" } } },
      { "kind": "widget", "widget": { "id": "run", "type": "button", "props": { "label": "Run to ±15 %" } } },
      { "kind": "widget", "widget": { "id": "files", "type": "upload", "props": { "title": "Your accounts, roster and alignment (stay on this machine)", "mapping": { "id": "account_id", "label": "name", "lat": "lat", "lon": "lon" } } } },
      { "kind": "widget", "widget": { "id": "export", "type": "button", "props": { "label": "Export ▾", "variant": "primary" } } },
      { "kind": "widget", "widget": { "id": "theme", "type": "theme-switch", "props": { "initial": "light" } } },
      { "kind": "widget", "widget": { "id": "denominator", "type": "text", "props": { "as": "p", "content": "computed — §2.6" } } } ] },
    "root": { "kind": "column", "mode": "fixed", "style": { "height": "100%" }, "children": [
      { "kind": "splitter", "orientation": "h", "sizes": [50, 50], "minSizes": [30, 30], "mode": "fixed", "style": { "flex": "1" }, "children": [
        { "kind": "widget", "widget": { "id": "current", "type": "map", "props": {
            "config": { "$ref": "layers-current.json" },
            "mapControls": { "$ref": "§2.4 (identical in both panes)" } } } },
        { "kind": "widget", "widget": { "id": "proposed", "type": "map", "props": {
            "config": { "$ref": "layers-proposed.json" },
            "mapControls": { "$ref": "§2.4 (identical in both panes)" } } } } ] },
      { "kind": "panel", "dock": "bottom", "width": 220, "minWidth": 160, "maxWidth": 420, "title": "Diff strip", "children": [
        { "kind": "widget", "widget": { "id": "strip", "type": "placeholder", "props": { "label": "diff-strip (§2.8 — fallback: table of reps × before/after, loses the band and bars)" } } },
        { "kind": "widget", "widget": { "id": "legend", "type": "legend", "props": { "title": "Rep · SYNTHETIC-DEMO" } } },
        { "kind": "widget", "widget": { "id": "moves", "type": "table", "props": { "columns": ["step", "zcta", "from", "to", "accounts", "by"], "oidField": "step" } } } ] } ] },
    "footer": { "kind": "widget", "widget": { "id": "not-of-record", "type": "text", "props": { "content": "Draft alignment — your CRM and comp plan are the record." } } }
  }],
  "connections": [ "§2.5 — the table is the contract" ]
}
```

### 2.3 Theme — `ThemeSpec` and measured contrast

**Character.** A sales-ops desk: cool paper, an indigo accent for "your draft", tabular numerals; the band
colours (inside / outside) and the SYNTHETIC-DEMO amber are the only saturated text in the strip. Indigo,
not the whitespace app's green, so the two light apps differ at a glance as well as by silhouette.

```jsonc
"theme": {
  "mode": "light",
  "colors": { "primary": "#3446a8", "secondary": "#565c6b", "success": "#1d6b3a", "info": "#2f5d8a",
              "warning": "#8a4b00", "danger": "#a2361b", "light": "#f4f5f8", "dark": "#11131a" },
  "fonts": { "scale": "comfortable" },
  "variables": { "--strata-radius-md": "6px", "--strata-motion-base": "200ms" },
  "basemap": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" }
}
```

House tokens (`:root` / `[data-theme=dark]`). Every state is **text plus colour**, never colour alone
("inside ±15 %", "outside", "moved", "SYNTHETIC-DEMO"). **Measured** 2026-10-29 (WCAG 2.x relative
luminance; text on the opaque panel and on the app background):

| Token | Role | Light | on panel `#ffffff` | on bg `#f4f5f8` | Dark | on panel `#1a1d26` | on bg `#11131a` |
|---|---|---|---|---|---|---|---|
| `--fg` | text | `#1c1f26` | 16.49 | 15.13 | `#e9ebf2` | 14.13 | 15.58 |
| `--muted` | secondary · "local — not shared" | `#565c6b` | 6.69 | 6.14 | `#a9afbf` | 7.67 | 8.46 |
| `--accent` | primary · selection · Proposed pane title | `#3446a8` | 8.12 | 7.44 | `#9fb0ff` | 8.12 | 8.95 |
| `--synthetic` | SYNTHETIC-DEMO badge | `#8a4b00` | 6.80 | 6.24 | `#f0b25a` | 8.99 | 9.91 |
| `--inside` | "inside ±T %" | `#1d6b3a` | 6.53 | 5.99 | `#6fd39a` | 9.19 | 10.12 |
| `--outside` | "outside ±T %" | `#a2361b` | 6.82 | 6.25 | `#ff8f73` | 7.56 | 8.33 |
| `--moved` | "moved" tag | `#7a2e8f` | 8.03 | 7.37 | `#e0a3f0` | 8.55 | 9.42 |
| `--local` | move log · local state | `#2f5d8a` | 6.88 | 6.31 | `#8fb8e8` | 8.17 | 9.00 |
| notice | `--fg` on `--notice-bg` | `#1c1f26` on `#eef0f7` | 14.48 | | `#e9ebf2` on `#232838` | 12.31 | |

**Worst case 5.99:1** (light `--inside` on the background); every pair clears 4.5:1 in both modes. The build
re-measures in the browser by painting each pair into a 1×1 canvas and fails below 4.5:1.

**Data colours (identical in both themes and both panes; halos change).** Rep fills, alpha 90/255 with a
0.4 px `#868e96` ZIP outline and a 1.6 px territory edge in the rep's colour: **A `#e69f00` · B `#56b4e9` ·
C `#009e73` · D `#cc79a7` · E `#0072b2` · F `#d55e00` · G `#8c6d1f` · H `#6a3d9a`** (a colour-blind-safe
categorical set; the rep **letter** is always printed at the territory's label point, so colour is never the
only cue). Moved ZIP (Proposed only): 45° hatch in `--moved` + 2 px `--moved` outline + "moved" tag at z ≥ 10.
Base ◆: 9 px diamond (rotated square marker, never `esriSMSPath`), fill = rep colour, 1.5 px white halo
(`#11131a` in dark), tagged *"base (generated)"*. Zero-account ZIP: rep fill at alpha 40 plus a dotted
outline, label *"0 accounts"* in its popup. Selected ZIP: 3 px `--accent` halo + `flash`. County outline:
1.5 px `#495057`.

### 2.4 Map controls — **mandatory** (two maps, each with the full set)

The app has **two maps**, and **each** carries the standard controls (two `createMapControls` instances, one
per pane, identical options):

```jsonc
"mapControls": {
  "basemap": {
    "initial": "vt-gray",
    "recommendedExtras": ["esri-light-gray", "osm", "usgs-imagery-topo"],
    "theme": { "follow": true, "light": "vt-gray", "dark": "vt-gray-dark" }
  },
  "scale": { "units": "imperial" }
}
```

| Requirement | This app |
|---|---|
| Package | `@strata/map-controls` **1.0.4** (current 2026-10-29), **vendored** into `app/map-controls/` with `strata/packages/map-controls/scripts/vendor.mjs`; `check-drift.mjs` prints **OK**; never edited — an app-level CSS override is the only customisation |
| Cluster | Top-right inside **each** pane: **zoom in · zoom out · home \| layers · basemap · legend · full screen** — never reordered, hidden or removed. The diff strip docks below both panes, never over a cluster; each drawer opens beside its own cluster (asserted in §6). *Full screen* takes the pane it belongs to |
| Basemap catalog | The **full keyless catalog** through each gallery — *Follow the theme* · *Recommended* · *More basemaps* (OpenStreetMap · Esri · USGS · CARTO, licence-tagged). **Never trimmed or replaced** |
| Two panes, one ground | A pick in either pane is mirrored to the other: `onBasemapChange(id)` of one instance calls `setBasemap(id)` on the other, guarded so the echo does not loop. The theme swap reaches both through each instance's own pair. The panes never show different grounds — a difference would read as an alignment difference |
| `recommendedExtras` (3) | `esri-light-gray` — a second quiet ground under eight rep fills (licence-tagged `non-commercial`; the gallery shows the tag, the default never uses it); `osm` — street detail when the director asks "which side of the freeway"; `usgs-imagery-topo` — the mountains and the desert that separate the valley territories (public domain) |
| Theme pair | **`vt-gray` / `vt-gray-dark`** — eight translucent rep fills over a colourful ground become mud; chosen against `osm` by screenshot in §6. The authored basemap wins on mount; light ↔ dark swaps the pair in both panes; an explicit pick outranks the theme. `basemap.initial` makes `getBasemap()` report `vt-gray` as if picked while the swap still follows the pair — do not read `getBasemap()` as "the user chose" |
| OpenFreeMap | **Never.** No request to it may appear in the network log (§6) |
| Tools | **All off** — **search**: the panes are one county and the ZIP is the unit; a place search would invite typing a customer's address. **locate**: nobody is located; a rep's position is personal information. **measure**: reach is computed and printed in the strip; a hand measurement would compete with it. **draw**: a drawn polygon would invent a territory off the ZIP grid — the unit is fixed. **print**: the PDF balance sheet is the print product |
| Scale bar | **On, imperial, in both panes** — reach and the reach limit are miles and the director reads distances off the map |
| Drawer | Resizable (260–520 px), arrow-key operable, per pane |
| Esc | `if (current.escape() \|\| proposed.escape()) return;` first (popup → tool → drawer, focused pane first), then the app's steps: restore a hidden or isolated legend entry → close the assignment picker → close the Export ▾ / data ▾ menu → stop a running **Run to ±T %** → dismiss a Suggest preview → release the selected rep bar → release the selected ZIP → close the move log (order as built and driven, corrected at MK.16). **Esc never undoes a move** |
| Layers | Per pane, top first — `flash`, `selected`, `bases`, `moved` (Proposed only), `territories` (rep fill per ZIP), `zcta-outline`, `county` — each with `about` (what · publisher · vintage · licence · coverage · SYNTHETIC-DEMO where it applies), `services`, legend HTML and `zoomTo()`. `topLayers: ["flash", "selected"]` |
| Labels | `text-font: DEFAULT_TEXT_FONT`; no app `setGlyphs` |
| Map | `preserveDrawingBuffer: true` on both (the PDF embeds both snapshots); `transformRequest: basemapTransformRequest(catalog)` |
| Conformance | `drive.mjs` runs `runMapControlsConformance({ tools: {}, expect: { minLayers: 5, scale: { units: "imperial" } } })` **once per pane** (Proposed: `minLayers: 6`) |

### 2.5 Connections — the wiring contract (floor 3; this app wires 11)

| # | from | trigger | to | action | options | What the reader sees | React path today |
|---|---|---|---|---|---|---|---|
| 1 | `current` | `extentChange` | `proposed` | jump to the same camera (app-local) | guarded against echo | Pan or zoom one pane and the other follows exactly | `extentChange` ships; sibling sync app-local |
| 2 | `proposed` | `extentChange` | `current` | as 1 | as 1 | as 1 — sync is bidirectional | as 1 |
| 3 | `proposed` | `featureSelect` | `picker` | open the assignment picker (app-local) | `{ layerId: "territories", key: "zcta" }` | A picker at the ZIP: its accounts, potential, current rep, then the reps that share an edge with it (others under *"not adjacent — will be flagged"*) with the after-move spread for each | the map is a bus sink; picker app-local |
| 4 | `picker` | assign (app-local) → `recordsChange` | `strip`, `proposed`, `moves` | recompute | `{ key: "zcta" }` | The ZIP refills in the new rep's colour, hatched "moved"; the strip, bars and band update; the move log adds a row *"by you"* | `recordsChange` ships |
| 5 | `current` | `featureSelect` | `proposed` | `flash` | `{ layerId: "territories", key: "zcta" }` | Click a ZIP in Current (read-only popup) and the same ZIP flashes in Proposed | `flash` dispatcher ships |
| 6 | `strip` | `categorySelect` (a rep bar) | `current`, `proposed` | highlight (app-local filter of the fill) | `{ field: "rep" }` | That rep's ZIPs stay full colour in both panes, the rest fade to outline; a second click releases | `categorySelect` ships; highlight app-local |
| 7 | `metric` | `filterChange` | `strip` | recompute | `{ metric: "accounts" \| "potential" \| "reach" }` | Bars, band, spread and chips switch metric; **Suggest** is disabled for reach (*"reach is a limit, not a balance target"*) | app-local |
| 8 | `tolerance` · `reachLimit` | `filterChange` | `strip`, `suggest` | recompute | `{ tolerancePct, reachLimitMi }` | The band redraws; reps re-colour inside/outside; the next suggestion changes | app-local |
| 9 | `suggest` · `run` | `buttonClick` | `proposed`, `strip`, `moves` | suggest / apply (app-local) | the §2.6 heuristic | **Suggest** flashes the candidate ZIP and previews its effect (Enter accepts); **Run** applies suggestions one per 300 ms until the band holds or no move helps, Esc stops it; each move is logged *"heuristic"* | app-local |
| 10 | `files` | `recordsChange` | everything | replace lanes (app-local) | accounts · roster · alignment | The SYNTHETIC-DEMO badge leaves only the lanes that were replaced; counts recompute; unmatched ZIPs counted on screen | `upload` publishes an output |
| 11 | `theme` | mode change | both maps | basemap follows (built in) | — | `vt-gray` ↔ `vt-gray-dark` in both panes | built in (§6c) |
| + | `export` | `buttonClick` | — | `export` (app-local) | `{ shape: "zip-territory" }` | CSV + GeoJSON + PDF | `export` has no dispatcher; app-local |

**Keyboard.** `Tab` cycles header → Current → Proposed → strip · in a pane, arrow keys pan and `Enter` on the
focused ZIP opens the picker · in the picker `↑`/`↓` + `Enter` assign · `S` suggest · `R` run · `U` undo ·
`1`–`3` set the metric · `L` `B` `G` `F` the focused pane's map keys · `Esc` unwinds one step per press
(§2.4). **Deep link:** `?metric=&tol=&reach=&moves=` (moves as `zcta:rep` pairs) round-trips; it carries
assignments only — no account row.

### 2.6 The alignment rules, the strip and the designed states

**Units.** The 2020 ZCTAs that intersect the county polygon (319), kept when their **internal point** lies
in the county (295) **or** they hold at least one county account (3) → **298 units**. The other 21 are edge
slivers of neighbouring counties holding no county account; they are not drawn. One unit has no land
neighbour (**90704**, Santa Catalina Island): it never moves by suggestion, and its popup says *"island —
reach is straight-line across water"*.

**Adjacency.** Two units are neighbours when their boundaries share **≥ 0.0003° of edge** (a corner touch
does not count) — **799 pairs**, precomputed at build. The JS build matches segments on **exact shared
vertices** (TIGERweb at `geometryPrecision=6` shares them exactly, = shapely within 2e-16°); a source whose
neighbours do not share vertices needs a snapping tolerance first.

**Accounts.** Distinct `File Number` among ABC rows with `License Type` 20 or 21, `Lic or App` = `LIC`,
`Type Status` = `ACTIVE`, `Prem County` = `LOS ANGELES`, counted on `Prem Zip` first five digits = `ZCTA5`.
A ZIP with no ZCTA is **unmatched** and counted in the denominator line (0 today). 23 units hold **0
accounts** — drawn and counted as zero, never blank.

**Potential.** `HU100` (Census 2020 housing units) of the ZCTA itself — public domain, no tract
apportionment. The enriched-tract households (Esri 2023, blank licence) are not used; their county total
(3,622,897 housing units) is within 0.2 % of the units' ΣHU100 (3,615,475) and is cited in About as the
cross-check.

**Today's alignment (SYNTHETIC-DEMO).** Rep A…H = Service Planning Areas 1…8 (Antelope Valley · San
Fernando Valley · San Gabriel Valley · Metro · West · South · East · South Bay). Each unit goes to the SPA
holding its internal point; a unit whose point is outside the county goes to the SPA it overlaps most
(91361 · 91362 · 93243 today). The published SPA polygons overlap slightly: where SPAs 7 and 8 both hold
90755's point, the first SPA in service order wins and the hand-over rule then settles it (as built at
MK.13). A land piece cut off from the rest of its territory is handed to the edge-adjacent territory it shares the
most boundary with (two hand-overs today: 91042 · 91342 · 91321 from C to B; 90755 from G to H). **Base** =
the unit nearest the territory's housing-unit-weighted mean internal point: A 93551 · B 91402 · C 91706 ·
D 90029 · E 90025 · F 90003 · G 90240 · H 90502 — a public ZCTA internal point, labelled *"base
(generated)"*.

**Spread.** Per rep: the metric's total. Spread = max/min and CV (population standard deviation / mean).
The **band** is mean ± T %; a rep is *inside* or *outside*. Reach readings per rep: **farthest ZIP**
(max straight-line from base to an assigned internal point) and **mean reach** (account-weighted).

**Suggest a move (heuristic — deterministic, never "optimal").** Candidates: a unit that is not a base and
has a land neighbour, moving from its rep *a* to an edge-adjacent rep *b*, where (1) *a*'s land part stays in
one piece, and (2) the unit is no further from *b*'s base than *b*'s farthest ZIP **today** plus the reach
limit. Pick the candidate that most lowers the **variance** of the metric across reps; ties → smaller
ZCTA5, then the earlier rep letter. **Run** repeats until every rep is inside the band or no candidate lowers
the variance (then it says *"no move left that improves balance — N reps still outside"*). Same input, same
moves — tested. Suggest balances **accounts** or **potential**, never reach.

**Manual moves.** Any unit to any rep. A move that splits *a*'s land part or gives *b* a non-adjacent unit is
**allowed and flagged** *"non-contiguous — flagged, not forbidden"* on the territory and in the export
(`contiguous=false`). A base cannot be moved (the picker says why). Undo is step-wise; Reset returns Proposed
to Current. A customer roster or alignment holds **at most 8 territories** (the A–H palette; a file with more
is refused with a message, never truncated), and loading a new roster or alignment **restarts the draft**
(Proposed = the new Current; the move log says so).

**The diff statement (strip line 1–2).** *"Today X× → proposed Y× (max/min <metric> per rep) · CV a → b ·
inside ±T %: m → n of 8 reps · C ZIPs · N accounts change rep · farthest-ZIP reach +D mi at most (Rep r) ·
mean reach +E mi (Rep s)"* — signs printed; a negative change reads "−". With no move yet: *"No moves yet —
Proposed is today's alignment."*

**Designed states.** *0 accounts* (ZIP popup and a dotted outline) · *island* (90704) · *unmatched accounts: N*
(denominator line; N counts accounts whose ZIP has no ZCTA, their ZIPs listed in the extract; 0 today —
the label read "unmatched ZIPs" until MK.16) · *ABC export unavailable — showing the last good extract of <date>* (build
failure keeps the previous file) · *no move left that improves balance* · *reach is a limit, not a balance
target* (Suggest disabled) · *your files: N rows · M unmatched · K reps · roster without a base ZCTA ⇒ base
not drawn, reach not computed for that rep* · *"< 5"* for a customer-file ZIP count under 5.

### 2.7 Capability sweep

| Capability | Where this design uses it — or why it does not |
|---|---|
| Two synced `map` panes (app-local pair) | **The signature** — the same ZIPs under two alignments; §2.8 |
| `map` + `mapControls` | Two maps, each with the full set; §2.4 |
| Diff strip (app-local `diff-strip`) | Spread before → after, band, per-rep bars, the diff statement; §2.8 |
| `legend` (interactive) | One legend for both panes: Rep A…H (SYNTHETIC-DEMO) · moved · base · 0 accounts; click hides a rep's fill in both panes (the entry stays, struck through), shift-click isolates, Esc restores |
| `filter` | Metric, tolerance, reach limit |
| `table` | The move log (step · ZIP · from · to · accounts · by you / heuristic) and the CSV preview |
| `upload` | The customer's accounts, roster and alignment — browser only |
| `button` + menu | Suggest · Run · Undo · Reset · Export ▾ (CSV · GeoJSON · PDF) |
| `theme-switch` | Light / dark; both basemaps follow |
| `panel` (resizable, docked) | The diff strip (160–420 px) |
| `text` | Denominator line, footer, designed states, About |
| Processing (adjacency, distance, variance) | In the domain module — no engine |
| Export / report | CSV + GeoJSON + one-page PDF (§5.7) |
| `setUrlParam` / deep link | `?metric=&tol=&reach=&moves=` |
| `swipe` (overlaid divider) | **Not used** — a divider over one map hides half of each alignment; the decision needs both whole |
| `kpi` / `gauge` | Not used — the diff statement carries the numbers with their denominators; a gauge implies a target the band already states |
| `chart` | Only as the strip's per-rep bars (app-local, same palette); no other chart |
| `views` / `autoPlay` / `splash` | Not used — one reading; the footer carries the caveat |
| rank list · pin tray · bench · spread band | **Never** — siblings' devices |
| `carto` / `query` / `date-filter` / time slider | Not used — one register vintage; no time dimension |
| `data-actions` / `share` / `bookmarks` | Not used — Export and the deep link are the actions |
| `search` · `locate` · `measure` · `draw` · `print` | Off (§2.4) |
| Routing / isochrones / drive time / visit sequence | **Not used** — straight-line only; no engine named in this release |
| Optimiser / solver | **Not used** — a labelled, deterministic heuristic only |
| Huff / gravity / footfall / forecast / quota / comp | **Never** — sector rule |
| Live polling / `StreamDataSource` | Not used — the register is extracted at build time (daily export) |
| `edit` · `@strata/auth-arcgis` | **Not in the loop.** Optional write-back of the proposal to the customer's own ArcGIS is documented in §5.10, never required |
| Arcade | Not used — every renderer is field-based |
| Ask (AI) | Off in this release |
| **i18n / bilingual** | **Deliberately not used: English-only product decision** |

### 2.8 New-widget blocks — each ships with its fallback

1. **`map-pair`** — two maps with bidirectional camera sync (echo-guarded), one shared legend, per-pane
   controls, a mirrored basemap. Props `{ left, right, sync: "camera" }`. **Fallback:** two `map` widgets in a
   `splitter` with connections 1–2 wired by hand (what the vanilla build does).
2. **`diff-strip`** — per-category totals before | after against a ± band, with a one-line statement and a
   `categorySelect` per bar. Props `{ categories, before, after, metric, tolerancePct }`. **Fallback:** a
   `table` of reps × before/after/inside — loses the band and the bars.
3. **`assign-picker`** — a popover at a clicked feature listing target categories with the effect of each.
   **Fallback:** the popup with a `<select>` of reps — loses the per-rep preview.

## 3. Data sources

Four bound layers plus one build-time register extract, all keyless. Every ArcGIS layer answered with CORS for
`Origin: http://localhost:8131` on 2026-10-29 (§4); the register is a 7.4 MB daily zip, **extracted at build
time** and aggregated to ZIPs, so the browser never fetches it and `server.mjs` opens no sockets of its own.
"OID" is what each service declares — never assumed. Every ArcGIS query asks `outSR=4326`.

| # | Role (layer id) | Authority | URL | Fields bound | Vintage | Empty state | Traps |
|---|---|---|---|---|---|---|---|
| D1 | **Accounts** (aggregated into `territories`) | California Department of Alcoholic Beverage Control — daily licence export (public record; no licence statement) | `https://www.abc.ca.gov/wp-content/uploads/DailyExport-CSV.zip` → member `ABC-DailyDataExport.csv` → `app/data/accounts-by-zcta.json` | `License Type` `File Number` `Lic or App` `Type Status` `Prem County` `Prem Zip` `Prem Census Tract #` `DBA Name` (popup top-3 only) | the file's line 1 (*"Updated Thursday 29th of October 2026 03:50:22 AM"*) + `Last-Modified` (2026-10-29 10:50:27 GMT); cadence daily | a ZIP with no row ⇒ *0 accounts*; a zip that is not a zip ⇒ keep last good | T1 T2 T3 T4 |
| D2 | **Units — 2020 ZCTAs** (`territories`, `zcta-outline`) | U.S. Census Bureau, TIGERweb | `https://tigerweb.geo.census.gov/arcgis/rest/services/TIGERweb/PUMA_TAD_TAZ_UGA_ZCTA/MapServer/1` — POST `spatialRel=esriSpatialRelIntersects` with the D3 polygon at `maxAllowableOffset 0.005` | `ZCTA5` `GEOID` `HU100` `POP100` `AREALAND` `INTPTLAT` `INTPTLON` · OID `OBJECTID` (from `returnIdsOnly`; the layer JSON declares none) · `maxRecordCount 100000` | Census 2020 (layer name *"2020 Census ZIP Code Tabulation Areas"*) | — | T5 T6 T7 |
| D3 | **County frame** (`county`) | California Department of Technology (Geoportal) | `https://services.gis.ca.gov/arcgis/rest/services/Boundaries/CA_Counties/FeatureServer/0` `where County='Los Angeles'` | `County` `FIPS` · OID `OBJECTID` · `maxRecordCount 1000` | static | — | T8 |
| D4 | **Seed of today's alignment** (no layer; joined into `territories` as `rep_current`) | Los Angeles County Department of Public Health — Service Planning Areas (2022) | `https://services.arcgis.com/RmCCgQtiZLDCtblq/arcgis/rest/services/Service_Planning_Areas_2022_view/FeatureServer/4` `where 1=1` | `SPA_NUM` `SPA_NAME` `ABBV` · OID `OBJECTID` · `maxRecordCount 2000` | 2022 boundaries (item modified 2026-02-19) | — | T9 T10 T11 |
| P1 | **Rep roster + bases** (`bases`) — SYNTHETIC-DEMO | generated from D4 + D2 (§2.6) | — | `rep` (A…H) `territory_id` `base_zcta` | as D2/D4 | replaced by the customer's roster | T12 |
| P2 | **Today's alignment** (`territories.rep_current`) — SYNTHETIC-DEMO | generated from D4 + D2 (§2.6) | — | `zcta` `territory_id` | as D2/D4 | replaced by the customer's alignment | T10 T12 |

**Proprietary lanes (the customer's own).** Accounts (CSV with `zip` or `lat`/`lon`), roster (`rep,
territory_id, base_zcta`) and current alignment (`zcta, territory_id`) load in the browser through `upload`
and replace D1, P1 and P2 respectively. Never sent anywhere; no geocoder is injected (a lat/lon row is placed
in its ZCTA by point-in-polygon in the browser; an address-only row is *unmatched*).

**Not bound, and why.** The Cal OES SafeGraph retail register (2020): non-commercial licence. OpenStreetMap
`shop=convenience|alcohol|supermarket` (Overpass, 2,767 in the county on 2026-10-29): a **different universe**
— shops, not licensees — named in About as a cross-check, not mixed into accounts. The Cal OES enriched tracts
(Esri 2023): blank licence; potential uses `HU100` instead (cross-check total in About). The Cal OES
`CA_ZCTA_2020` copy (1,802 CA ZCTAs, OID `FID`): no housing counts — TIGERweb carries `HU100`. OSRM public
demo: a drive-time reach would send base locations to a public router and needs an engine named — not in this
release. The Census Data API: keyed.

## 4. Verify — commands and literal responses

Probed **2026-10-29 12:00–12:08Z** (15:00–15:08 local) by Python 3.12 `urllib` (run with `-I`) with
`Origin: http://localhost:8131` and `User-Agent: strata-mk12-probe/1.0`. For each ArcGIS layer: `?f=json`,
`returnIdsOnly`, `returnCountOnly` with the bound `where`/geometry, an empty `where 1=0`, then the query with
`outSR=4326`. Two full passes, 12:00:35Z and 12:02:05Z, gave identical counts; the second is printed. Earlier
passes of the same D1–D3 (2026-10-28 16:05 and 2026-10-29 09:57 local) gave the same 319 ZCTAs and 5,808
accounts.

### 4.1 D3 — county frame

```
### counties  2026-10-29T12:02:05.856Z
layer: HTTP 200 · 1392 ms · ACAO http://localhost:8131 · objectIdField OBJECTID · maxRecordCount 1000
returnIdsOnly: HTTP 200 · 1193 ms · ACAO http://localhost:8131 · objectIdFieldName OBJECTID · ids [52]
query geojson: HTTP 200 · 2036 ms · ACAO http://localhost:8131 · features 1 · props {'County': 'Los Angeles', 'FIPS': '037', 'Population': 10041797}
empty where 1=0: HTTP 200 · 1128 ms · ACAO http://localhost:8131 · {"count": 0}
simplified 0.005: 10 rings / 180 vertices
```

### 4.2 D2 — TIGERweb 2020 ZCTAs

```
### tigerweb-zcta  2026-10-29T12:02:12.854Z
service: HTTP 200 · 5515 ms · ACAO http://localhost:8131 · layers 0 "2020 Census Public Use Microdata Areas" (parent -1) · 1 "2020 Census ZIP Code Tabulation Areas" (parent -1) · 2 "BAS 2026" (parent -1) · 3 "2020 Census Public Use Microdata Areas" (parent 2) · 4 "2020 Census ZIP Code Tabulation Areas" (parent 2) · 5 "ACS 2025" (parent -1) · 6 "2020 Census Public Use Microdata Areas" (parent 5) · 7 "2020 Census ZIP Code Tabulation Areas" (parent 5) · 8 "Census 2020" (parent -1) · 9 "Public Use Microdata Areas" (parent 8) · 10 "Urban Growth Areas" (parent 8) · 11 "ZIP Code Tabulation Areas" (parent 8)
layer /1: HTTP 200 · 704 ms · ACAO http://localhost:8131 · name "2020 Census ZIP Code Tabulation Areas" · objectIdField None · maxRecordCount 100000 · parent None
POST returnIdsOnly intersects LA: HTTP 200 · 1095 ms · ACAO http://localhost:8131 · objectIdFieldName OBJECTID · ids 319
POST returnCountOnly: HTTP 200 · 1123 ms · ACAO http://localhost:8131 · {"count": 319}
empty where 1=0: HTTP 200 · 885 ms · ACAO http://localhost:8131 · {"count": 0}
POST query geojson: HTTP 200 · 40896 ms · ACAO http://localhost:8131 · features 319 · 5,224,543 B
sample {"OBJECTID": 8938, "ZCTA5": "90001", "GEOID": "90001", "HU100": 13820, "POP100": 55859, "AREALAND": 8495421, "AREAWATER": 0, "INTPTLAT": "+33.9736648", "INTPTLON": "-118.2490388"}
```

```
### tigerweb-zcta-census2020-L11 2026-10-29T12:07:56.175+00:00
layer /11 ZIP Code Tabulation Areas parent {'id': 8, 'name': 'Census 2020'} objectIdField None maxRecordCount 100000
returnIdsOnly [200, 1172, 'http://localhost:8131'] OBJECTID 318
stats [200, 1298, 'http://localhost:8131'] {'hu': 3874473, 'pop': 10824763, 'n': 318} None
attrs [200, 2647, 'http://localhost:8131'] 318 identical to /1 (ZCTA5, HU100, INTPTLAT): 318
```

(The `/11` pass used a locally simplified polygon, not the server's 0.005 one — hence 318, not 319; every
attribute it returned equals `/1`. The unit rule of §2.6 does not depend on that sliver: §4.6's 298 units are
asserted in the live suite against `/1`.)

### 4.3 D1 — the ABC daily export

```
### ca-abc-daily-export  2026-10-29T12:03:11.956Z
GET zip: HTTP 200 · 4277 ms · ACAO * · ct application/zip · 7,394,984 B · Last-Modified Thu, 29 Oct 2026 10:50:27 GMT
member ABC-DailyDataExport.csv 27,772,520 B 2026-10-29 10:50:24
line 1: "Updated Thursday 29th of October 2026 03:50:22 AM"
rows 129745 · header 26
--- same zip, read again locally ---
zip ABC-DailyDataExport.csv flag_bits 2 compress_type 8 data_descriptor(bit3) False
line 2 (header): "License Type","File Number","Lic or App","Type Status","Type Orig Iss Date","Expir Date","Fee Codes","Dup Counts","Master Ind","Term in # of Months","Geo Code",District,"Primary Name","Prem Addr 1"," Prem Addr 2","Prem City"," Prem State","Prem Zip","DBA Name","Mail Addr 1","Mail Addr 2","Mail City","Mail State","Mail Zip","Prem County","Prem Census Tract #"
--- LA filter (Prem County = LOS ANGELES), second script, same zip ---
25542
[(('41', 'LIC', 'ACTIVE'), 5049), (('47', 'LIC', 'ACTIVE'), 3979), (('21', 'LIC', 'ACTIVE'), 3260), (('20', 'LIC', 'ACTIVE'), 2548), (('58', 'LIC', 'ACTIVE'), 1565), (('47', 'APP', 'ACTIVE'), 605), (('48', 'LIC', 'ACTIVE'), 512), (('41', 'APP', 'ACTIVE'), 442)]
sel rows 5808 distinct file 5808
files with both 20&21 0
zips 275 unmatched zips [] sum 5808
```

### 4.4 D4 — Service Planning Areas (2022)

```
### lac-spa-2022 2026-10-29T12:06:20.847+00:00
service [200, 336, '*'] layers [(4, 'Service Planning Areas (2022)')] serviceItemId 3b337956e643448d8705e5d991855eb0
layer [200, 792, '*'] name Service Planning Areas (2022) objectIdField OBJECTID maxRecordCount 2000 geom esriGeometryPolygon lastEditDate 1788203678396
fields OBJECTID:OID SPA:String SPA_NAME:String ABBV:String LABEL:String SPA_NUM:SmallInteger Shape__Area:Double Shape__Length:Double
returnIdsOnly [200, 677, '*'] OBJECTID [1, 2, 3, 4, 5, 6, 7, 8]
empty 1=0 [200, 731, '*'] {'count': 0}
query geojson [200, 3903, '*', 2558402] 8
   {'OBJECTID': 1, 'SPA': '1', 'SPA_NAME': 'Antelope Valley', 'ABBV': 'AV', 'LABEL': 'SPA 1', 'SPA_NUM': 1}
   {'OBJECTID': 2, 'SPA': '2', 'SPA_NAME': 'San Fernando Valley', 'ABBV': 'SFV', 'LABEL': 'SPA 2', 'SPA_NUM': 2}
   {'OBJECTID': 3, 'SPA': '3', 'SPA_NAME': 'San Gabriel Valley', 'ABBV': 'SGV', 'LABEL': 'SPA 3', 'SPA_NUM': 3}
   {'OBJECTID': 4, 'SPA': '4', 'SPA_NAME': 'Metro', 'ABBV': 'MET', 'LABEL': 'SPA 4', 'SPA_NUM': 4}
   {'OBJECTID': 5, 'SPA': '5', 'SPA_NAME': 'West', 'ABBV': 'W', 'LABEL': 'SPA 5', 'SPA_NUM': 5}
   {'OBJECTID': 6, 'SPA': '6', 'SPA_NAME': 'South', 'ABBV': 'S', 'LABEL': 'SPA 6', 'SPA_NUM': 6}
   {'OBJECTID': 7, 'SPA': '7', 'SPA_NAME': 'East', 'ABBV': 'E', 'LABEL': 'SPA 7', 'SPA_NUM': 7}
   {'OBJECTID': 8, 'SPA': '8', 'SPA_NAME': 'South Bay', 'ABBV': 'SB', 'LABEL': 'SPA 8', 'SPA_NUM': 8}
item [200, 570, 'http://localhost:8131'] owner [DPH account — redacted here] modified 2026-02-19 access public
  licenseInfo: The data herein is for informational purposes, and may not have been prepared for or be suitable for legal, engineering, or surveying intents. The County of Los Angeles reserves the right to change, restrict or discontinue access at any time. All users of the maps and data presented on https://lacounty.maps.arcgis.com or deriving from any LA County REST URLs, agree to the following Terms of Use as outlined on the County of LA Enterprise GIS (eGIS) Hub …
  snippet: Los Angeles County Service Planning Areas (SPAs), updated in 2022.
```

Printed as run, except: the item owner's account name is redacted, `licenseInfo` is cut at "Hub …" and
`accessInformation` ("maintained by the Los Angeles County Department of Public Health …") is omitted. `/0` on
this service answers an error object with no `name` — the only layer is **4** (T9).

### 4.5 Cross-checks (not bound)

```
### caloes-ca-zcta-2020  2026-10-29T12:03:04.509Z
layer: HTTP 200 · 4938 ms · ACAO * · objectIdField FID
count 1=1: HTTP 200 · 542 ms · ACAO * · {"count": 1802}
### caloes-tracts-2023 (LA)  2026-10-29T12:03:09.990Z
count LA: HTTP 200 · 477 ms · ACAO * · {"count": 2495}
sum LA: HTTP 200 · 495 ms · ACAO * · {"TOTHH_CY": 3427635, "TOTHU_CY": 3622897, "TOTPOP_CY": 9965925}
item: HTTP 200 · 533 ms · ACAO http://localhost:8131 · licenseInfo "" · accessInformation ""
```

### 4.6 The computed reading — today, the proposal, the diff (the headline numbers)

Computed 2026-10-29 from §4.2–§4.4 (Python 3.12, shapely 2.1.2 for edges and point-in-polygon; the build's
JS domain module must reproduce every line):

```
ZCTAs intersecting LA 319 · internal point in LA 295 · outside but holding accounts 3 · units 298
units: accounts 5808 · HU100 3,615,475 · POP100 10,069,620 · zero-account units 23
not units (edge slivers, no LA account): 21 · their accounts 0
adjacency pairs 799 · units with no edge neighbour ['90704']
contiguity hand-overs: [(['91042', '91342', '91321'], 'C', 'B'), (['90755'], 'G', 'H')]
bases: Rep A (SPA 1 Antelope Valley) 93551, Rep B (SPA 2 San Fernando Valley) 91402, Rep C (SPA 3 San Gabriel Valley) 91706, Rep D (SPA 4 Metro) 90029, Rep E (SPA 5 West) 90025, Rep F (SPA 6 South) 90003, Rep G (SPA 7 East) 90240, Rep H (SPA 8 South Bay) 90502
CURRENT acc: A 209 · B 1,213 · C 928 · D 718 · E 405 · F 508 · G 831 · H 996 | max/min 5.80× · CV 0.430 · mean 726.0
CURRENT hu: A 145,132 · B 801,574 · C 583,203 · D 503,072 · E 331,267 · F 282,071 · G 374,770 · H 594,386 | max/min 5.52× · CV 0.433 · mean 451,934.4
CURRENT reach max mi: A 37.6 · B 32.7 · C 21.6 · D 7.2 · E 23.3 · F 7.6 · G 9.0 · H 31.1
CURRENT reach acct-weighted mean mi: A 13.3 · B 8.1 · C 7.5 · D 3.6 · E 4.3 · F 3.7 · G 4.9 · H 6.3
CURRENT ZCTAs per rep: A 13 · B 71 · C 52 · D 33 · E 30 · F 21 · G 30 · H 48
CURRENT non-contiguous territories: []

heuristic steps (TOL ±15.0 %, reach limit +5.0 mi): 25
  1. 91342 B→A (40 accounts)
  2. 91331 B→A (49 accounts)
  3. 90250 H→E (49 accounts)
  4. 91702 C→A (44 accounts)
  5. 91321 B→A (30 accounts)
  6. 91352 B→A (30 accounts)
  7. 91605 B→A (47 accounts)
  8. 90805 H→F (52 accounts)
  9. 91606 B→A (30 accounts)
  10. 90301 H→E (35 accounts)
  11. 91344 B→A (29 accounts)
  12. 90255 G→F (59 accounts)
  13. 91351 B→A (28 accounts)
  14. 91604 B→E (23 accounts)
  15. 91405 B→A (26 accounts)
  16. 91406 B→A (33 accounts)
  17. 90260 H→E (25 accounts)
  18. 91722 C→A (28 accounts)
  19. 90303 H→E (23 accounts)
  20. 91335 B→A (31 accounts)
  21. 90201 G→F (74 accounts)
  22. 90278 H→E (22 accounts)
  23. 90503 H→E (26 accounts)
  24. 90505 H→E (45 accounts)
  25. 91733 C→G (39 accounts)
PROPOSED acc: A 654 · B 817 · C 817 · D 718 · E 653 · F 693 · G 737 · H 719 | max/min 1.25× · CV 0.082 · mean 726.0
PROPOSED hu: A 373,947 · B 586,396 · C 543,219 · D 503,072 · E 462,905 · F 355,876 · G 340,583 · H 449,477 | max/min 1.72× · CV 0.187 · mean 451,934.4
PROPOSED reach max mi: A 38.6 · B 32.7 · C 21.6 · D 7.2 · E 23.3 · F 8.7 · G 9.0 · H 31.1
PROPOSED reach acct-weighted mean mi: A 23.0 · B 9.3 · C 7.3 · D 3.6 · E 7.2 · F 4.3 · G 5.1 · H 6.3
PROPOSED ZCTAs per rep: A 26 · B 59 · C 49 · D 33 · E 38 · F 24 · G 29 · H 40
PROPOSED non-contiguous territories: []
DIFF: ZIPs moved 25 · accounts moved 917 · largest max-reach change +1.1 mi (Rep F) · largest acct-weighted mean change +9.6 mi
```

Band at ±15 % of 726.0 = 617.1–834.9 accounts: today **2 of 8** reps inside (D, G), proposed **8 of 8**. On
potential (band 384,144–519,724 housing units): today 1 of 8 inside (D), proposed 3 of 8 (D, E, H).
The shipped Run's move log starts at step 1 = **91342 B→A** and ends at 25 = 91733 C→G, exactly as listed
(driven in Chrome at MK.15/MK.16; a list that starts elsewhere was copied mid-run).
Sensitivity (same rule, same data):

```
== T L = 10 5
heuristic steps (TOL ±10.0 %, reach limit +5.0 mi): 28
PROPOSED acc: A 708 · B 765 · C 794 · D 718 · E 674 · F 693 · G 737 · H 719 | max/min 1.18× · CV 0.050 · mean 726.0
PROPOSED non-contiguous territories: []
DIFF: ZIPs moved 28 · accounts moved 992 · largest max-reach change +2.1 mi (Rep A) · largest acct-weighted mean change +10.5 mi
== T L = 15 2
heuristic steps (TOL ±15.0 %, reach limit +2.0 mi): 25
PROPOSED acc: A 654 · B 817 · C 817 · D 718 · E 653 · F 693 · G 737 · H 719 | max/min 1.25× · CV 0.082 · mean 726.0
PROPOSED non-contiguous territories: []
DIFF: ZIPs moved 25 · accounts moved 917 · largest max-reach change +1.1 mi (Rep F) · largest acct-weighted mean change +9.6 mi
== T L = 20 5
heuristic steps (TOL ±20.0 %, reach limit +5.0 mi): 22
PROPOSED acc: A 654 · B 817 · C 856 · D 718 · E 582 · F 693 · G 698 · H 790 | max/min 1.47× · CV 0.116 · mean 726.0
PROPOSED non-contiguous territories: []
DIFF: ZIPs moved 22 · accounts moved 807 · largest max-reach change +1.1 mi (Rep F) · largest acct-weighted mean change +9.6 mi
```

**The demo story's aha, literally:** *"Today's alignment is 5.80× out of balance (max/min accounts per rep, CA
ABC off-sale 20/21, ZCTA 2020); the proposal brings it to 1.25× — every rep inside ±15 % — by moving 25 ZIPs
and 917 accounts, and no rep's farthest ZIP is more than 1.1 mi further out; the cost is Rep A's average
account, 9.6 mi further from base."*

**Traps (numbered for the suites).**

- **T1** — the ABC licensing page is intermittently a bot challenge (HTTP 200, ~4.5 KB HTML); the zip itself
  answers `ACAO *`. The build fetches the zip URL directly, requires the `PK` signature, and on anything else
  keeps the last good extract and exits non-zero.
- **T2** — the export has **no coordinates**; accounts are counted per `Prem Zip` → ZCTA5. No geocoder.
- **T3** — one row per licence type; count **distinct `File Number`** (0 files hold both 20 and 21 today; the
  rule stays).
- **T4** — line 1 is *"Updated …"*, not the header; the file starts with a UTF-8 BOM; two header names
  carry a leading space (`" Prem Addr 2"`, `" Prem State"`) and `District` is unquoted. Skip line 1, decode
  `utf-8-sig`, trim header names. The member is deflated with no data descriptor (sizes are in the local
  header too).
- **T5** — TIGERweb `/1` declares no `objectIdField`; read `OBJECTID` from `returnIdsOnly`. Bind by **layer
  name** (*"2020 Census ZIP Code Tabulation Areas"*, no parent): the service now also lists BAS 2026 `/4`, ACS
  2025 `/7` and a Census 2020 group `/11` with the same name stem.
- **T6** — `intersects` with the county polygon returns 319 ZCTAs, 21 of them edge slivers of neighbouring
  counties with no county account; the unit rule (internal point or ≥ 1 account) keeps 298.
- **T7** — the full-geometry GeoJSON is 5.2 MB and took 37–41 s here, 52 s at the MK.13 build (the geometry
  pull only — `returnCountOnly` / attribute queries answer in < 1 s); build-time only, never at page load.
- **T8** — `CA_Counties` caps at 1,000 rows and echoes the Origin in `ACAO`.
- **T9** — the SPA service's only layer is **4**, not 0.
- **T10** — SPA boundaries are not ZCTA boundaries: assignment by internal point leaves two land pieces cut
  off (91042 · 91342 · 91321; 90755) — the hand-over rule of §2.6 fixes them; asserted.
- **T11** — the SPA item's terms say the County *"reserves the right to change, restrict or discontinue
  access"*: extract at build, keep last good, and the seed is SYNTHETIC-DEMO in any case.
- **T12** — 90704 (Santa Catalina) has no land neighbour; it never moves by suggestion and reach to it is
  across water.

## 5. Build steps — the house vanilla pattern

The house pattern of `strata/docs/guide/building-apps.md` §1 — no bundler, no npm dependencies, MapLibre from
a CDN, the map controls vendored. Port **8131** (the app's server; a busy port steps up to 8138, 8139 stays
spare); nothing else listens.

### 5.0 Guided wizard — the answers that set the defaults

| Question | Default |
|---|---|
| County | Los Angeles (FIPS 037) |
| Metric | accounts (CA ABC off-sale 20/21, active) |
| Tolerance | ±15 % (the practice's "out of balance" threshold) |
| Reach limit | +5 mi on any rep's farthest ZIP |
| Roster / alignment | SYNTHETIC-DEMO (§2.6) until the customer's files are loaded |
| Theme | light; basemap `vt-gray` / `vt-gray-dark` in both panes |

### 5.1 Prerequisites and vendoring

Node 22 (Node 20.20 works for every suite, but `drive.mjs` then needs `node --experimental-websocket`).
Vendor the controls: `node strata/packages/map-controls/scripts/vendor.mjs <app>` (version 1.0.4), then
`node strata/packages/map-controls/scripts/check-drift.mjs <app>` → **OK**.

### 5.2 Extract the data (build time, `build-data.mjs`)

1. **D3** county polygon (`outSR=4326`) and the same polygon at `maxAllowableOffset=0.005` (the query shape).
2. **D2** POST `returnIdsOnly` (read the OID name), `returnCountOnly` (assert 319), then the query with
   geometry (`geometryPrecision=6`, `f=geojson`); assert the layer name (T5).
3. **D4** read the service's `layers[]`, bind the id it lists (T9), query all 8 polygons.
4. **D1** fetch the zip with `User-Agent` set; require `PK` (T1); read the single member with
   `zlib.inflateRawSync`, taking its sizes from the central directory; decode `utf-8-sig`, skip line 1 (T4), parse CSV; filter and
   count per §2.6 (T2, T3); write `data/accounts-by-zcta.json` (`{ updated, lastModified, unmatched,
   unmatched_zips, counts: { zcta: n }, top: { zcta: [dba…3] } }` — `unmatched` counts **accounts**,
   `unmatched_zips` lists their ZIPs) — **no premises address leaves the build**.
5. Units, adjacency (shared edge ≥ 0.0003°), SPA assignment, hand-overs and bases per §2.6 → `data/units.geojson`
   (properties `zcta, hu100, pop100, accounts, rep_current, base, island, handover, lon, lat`) and `data/adjacency.json`;
   assert §4.6's 298 · 799 · two hand-overs · 8 bases.
6. `data/manifest.json`: every source URL, fetch time, vintage, row count; a failed step keeps the previous
   files and exits non-zero.

### 5.3 Files

```
app/
  index.html               shell, theme tokens, the inline module
  territory.mjs            the domain: unit rule, adjacency, SPA seeding, bases, per-rep totals, spread/CV/band,
                           reach, contiguity, the Suggest heuristic, move log, exports — DOM-free
  layers.mjs               both panes' map specs as ESRI Web Map JSON (drawingInfo per §2.3), LayerDescriptors
  server.mjs               zero-dependency static server on :8131
  build-data.mjs           §5.2
  data/                    the extracts + manifest.json (generated, never hand-edited)
  map-controls/            VENDORED @strata/map-controls 1.0.4
  test-territory.mjs       LIVE suite
  test-render.mjs          OFFLINE suite
  drive.mjs                BROWSER suite (headless Chrome over CDP)
  README.md · shots/
```

### 5.4 `territory.mjs` — the domain

Exports `loadUnits(units, adjacency)`; `seedAlignment(units, spa)` → `{ current, bases, handovers }`;
`totals(alignment, metric)`; `spread(totals)` → `{ ratio, cv, mean, band, inside }`; `reach(alignment, bases)`
→ `{ farthest, mean }` per rep; `contiguous(alignment, rep)`; `suggest(state, { metric, tolerancePct,
reachLimitMi })` → one move or `null`; `run(state, opts)` → moves; `diff(current, proposed)` → the §2.6
statement fields; `toCsv`, `toGeoJSON`, `pdfModel`. Every figure object carries `metric`, `register`,
`register_updated`, `unit_vintage`, `method`, `synthetic`. Pure functions; same input, same output.

### 5.5 `layers.mjs` — the map specs

Per pane (top first): `bases` (`esriSMSDiamond`) · `moved` (Proposed only; `esriSFSForwardDiagonal` hatch) ·
`territories` (unique values on `rep_current` / `rep_proposed`, `esriSFSSolid`, alpha 90) · `zcta-outline` ·
`county`; genuine ESRI `drawingInfo` and `popupInfo` (ZIP popup: ZIP · accounts · top-3 DBA (nominative) ·
housing units · current rep · proposed rep · farthest-ZIP and mean reach of that rep · SYNTHETIC-DEMO).
The popup lives on **Current**; a click on **Proposed** opens the assignment picker instead (ZIP · accounts ·
potential · today/draft rep, no DBA list), so the top-3 DBA list is read on the Current pane (as built at MK.14).
`baseMap` = `vt-gray`; `initialState.viewpoint` = the county's extent.

### 5.6 The panes, the picker and the strip

Two MapLibre maps in a flex row; camera sync on `move` with an echo guard (connections 1–2); two
`createMapControls` instances with mirrored basemap picks (§2.4). The picker opens on a Proposed click
(connection 3); the strip renders from `diff()`; the move log is a table under a drawer, *"local — not
shared"*. Proposed state lives in `sessionStorage` under `mk-st-moves` (try/catch) and the deep link.

### 5.7 The export

**CSV** (UTF-8 with BOM), filename `SYNTHETIC-DEMO_draft-for-CRM-import_alignment_<yyyy-mm-dd>.csv` while demo
lanes are loaded (`draft-for-CRM-import_alignment_<date>.csv` otherwise). First row, three cells: *"Draft
alignment for CRM import — your CRM and comp plan are the record"* · *local — not shared* · *SYNTHETIC-DEMO
roster and alignment* (the import tool is told to skip one row). Header: `zcta,territory_id,territory_name,
rep,accounts,potential_hu100,moved,from_territory,contiguous,synthetic,metric,register,register_updated,
unit_vintage,tolerance_pct,reach_limit_mi,method`. **GeoJSON** — the proposed units with the same
properties, `name` = the title. **PDF** (one page) — both pane snapshots, the per-rep before/after table
(accounts, potential, farthest ZIP, mean reach, inside/outside), the diff statement, the method box (unit
rule, account filter, heuristic and stop rule, vintages), the footer line and *"Your file stays on this
machine"*.

### 5.8 Local state

Metric, tolerance, reach limit, the proposed moves, the move log and any loaded files: **local — not
shared**, never written anywhere but the browser; loaded files live in memory only and are gone on reload.

### 5.9 Run

`node build-data.mjs && node server.mjs` → `http://localhost:8131/`. Suites: `node test-territory.mjs` (live) ·
`node test-render.mjs` (offline) · with the server up, `CDP_PORT=9131 node drive.mjs 8131` (browser; app
port + 1000). Screenshots with CDP `Page.captureScreenshot` (Chrome's `--screenshot` flag paints before the
maps load).

### 5.10 Optional — write the proposal to the customer's own ArcGIS (never required)

A customer with a writable territory layer on **their own** ArcGIS may push the proposal: `@strata/auth-arcgis`
mints a short-lived, referer-bound token (never a stored password), `assertEsriBackend` refuses anything that
is not a writable ESRI backend, and `applyEdits` writes `zcta → territory_id` to that layer only. Off by
default, behind an explicit "Write to my ArcGIS" with the target URL shown; the signature loop never needs
it, and the export remains the hand-over.

## 6. Verify the app

| Suite | What it proves (floor; the shipped bar is the guide's) |
|---|---|
| **Live** `test-territory.mjs` | Every §4 contract re-probed: county 1 feature (FIPS 037), ZCTA `/1` name + OID from `returnIdsOnly` + 319, SPA layer id 4 + 8 polygons, ABC zip `PK` + line 1 + LIC/ACTIVE 20/21 count within ±3 % of 5,808 (it is a daily file) and 0 unmatched; CORS for `:8131`; §4.6 recomputed from the build extracts — 298 units · 799 pairs · two hand-overs · bases · today 5.80× · 25 moves · 1.25× · 917 accounts · +1.1 mi · +9.6 mi — on the extract the build wrote (a moved register turns it red on purpose and the README says how to re-pin) |
| **Offline** `test-render.mjs` | The shipped module against a DOM + MapLibre stub and a 12-unit synthetic fixture: haversine to 0.01 mi; a corner touch is **not** adjacency; distinct-file counting; the unit rule; the hand-over rule; Suggest determinism (same input, same move list, twice); the stop rule; the contiguity flag on a manual split; a base cannot move; undo/reset; every figure carries `metric/register/vintage/synthetic`; CSV title row, filename and columns; "< 5" for a customer-file ZIP; designed states |
| **Browser** `drive.mjs` | First paint with real data in both panes; `runMapControlsConformance` **per pane**; camera sync both ways; a basemap pick in one pane mirrors to the other; Esc order popup → tool → drawer → legend restore → picker → Export / data menu → stop Run → Suggest preview → rep bar → ZIP → move log (moves kept); legend click / shift-click / Esc by real events; the pane divider, the strip and both drawers resize by drag and arrow keys; light ↔ dark swaps `vt-gray` ↔ `vt-gray-dark` in both panes, an explicit pick outranks it; contrast pairs re-measured ≥ 4.5:1; **no request to OpenFreeMap**; loading the three customer files produces **zero** outbound requests carrying their rows (request log); footer and export titles asserted |

**Sector checks.** The denominator chip on every strip figure · SYNTHETIC-DEMO on both territory layer rows,
the legend, the strip header, each bar and every export filename while demo lanes are loaded — and gone from
the lanes the customer replaced · "Your file stays on this machine" visible · footer never dismissible · the
Suggest tooltip says *heuristic — not an optimum* · no `optimal`, `forecast`, `quota`, `route` in any rendered
label · no brand image assets.

**Demo path (browser, scripted).** (1) open → both panes show 298 ZIPs by Rep A…H with SYNTHETIC-DEMO; the
strip reads *"A 209 · B 1,213 · … · H 996 · 5.80× · CV 0.430 · 6 of 8 reps outside ±15 %"*; (2) press **Run to
±15 %** → 25 log rows; the strip reads *"Today 5.80× → proposed 1.25× … 25 ZIPs · 917 accounts … +1.1 mi
(Rep F) … +9.6 mi (Rep A)"*; metric **potential** → *"5.52× → 1.72× — 5 of 8 reps still outside"*; click 90201
in Proposed → picker → assign → the strip moves → **Undo** restores it; (3) **Export ▾** → the three files
exist, carry the title and SYNTHETIC-DEMO, and the CSV has 298 data rows with 25 `moved=true`. Screenshots of
each moment in light and dark are **looked at** before the gate.

**Verified at MK.16 (2026-10-29, 17:11–17:23 local).** **1,400 assertions green**: live `test-territory.mjs`
**144/0** (county FIPS 037 · TIGERweb `/1` by name, OID from `returnIdsOnly`, 319 · SPA `layers[]` → 4, 8
polygons · ABC zip `PK`, `Last-Modified` Thu, 29 Oct 2026 10:50:27 GMT = the extract, line 1 *"Updated Thursday
29th of October 2026 03:50:22 AM"*, 5,808 distinct files, 0 unmatched · §4.6 exact) · offline `test-render.mjs`
**941/0** · browser `drive.mjs` **315/0** with `runMapControlsConformance` **25/0 per pane**; `check-drift`
**OK** 1.0.4 (40 files). No OpenFreeMap request, no data host from the browser, console clean, no network blip
on the final run. One app fix: the denominator label *"unmatched ZIPs"* → *"unmatched accounts"* (the number
always counted accounts). Screenshots looked at: `demo-1-orient`, `basemap-gallery-current` (Follow the theme +
Recommended, `vt-gray` ticked), `demo-2-run-to-15-dark`, `phone-picker`. Self-containment: the recipe names no
`.private` path except `data_sources_*.md`; the runtime reads none (the suites assert it). Silhouette =
`compare-swipe` of `ALLOCATION.md`. **Honest limits.** Opening the legend scrolls the 220 px strip so its header
leaves view; in dark mode at 1920×1080 the second row of rep bars sits under the fold of the strip (it scrolls);
reach is straight-line; the roster and today's alignment are SYNTHETIC-DEMO; the SPA terms allow the County to
restrict access (extract kept last-good). **Unverified:** Firefox/Safari, a printed PDF.

## 7. Harvest — gaps into `strata/docs/troubleshooting.md`

- **A hosted FeatureServer's only layer need not be 0** (T9) — read `layers[]`.
- **Seed demo territories on a published regional frame** — scattered seeds put several reps in empty
  desert and make the demo unbelievable (found while designing §2.6).
- **ZCTA by intersects pulls edge slivers** (T6) — keep units by internal point or by an account.
- **TIGERweb ZCTA layers multiply by vintage** (T5) — bind by name, read the OID from `returnIdsOnly`.
- **A state "daily export" is a file, not a page** (T1, T4) — require the signature, skip the "Updated" line.
- **Library gaps** — no synced map pair, no diff strip, no assignment picker (§2.8); the vanilla build
  implements them.

## 8. Sources

Every source below is (or, after the next inventory merge, will be) recorded in
`.private/data_sources/data_sources_ca.md` or `data_sources_national.md`:

- D1 California ABC daily licence export — `data_sources_ca.md` § "California ABC daily licence export (CSV)".
- D2 TIGERweb 2020 ZCTAs `/1` — `data_sources_ca.md` § "TIGERweb 2020 ZCTAs — LA County (`/1`, twin `/11`)".
- D3 CA Counties — `data_sources_ca.md` § "Marketing — Catchment & Market Share — [MKT]" (Catchment frame).
- D4 LA County Service Planning Areas 2022 — `data_sources_ca.md` § "LA County Service Planning Areas 2022 (DPH)".
- Cross-checks, not bound: Cal OES `CA_ZCTA_2020` — `data_sources_ca.md` § "Cal OES CA_ZCTA_2020"; Cal OES
  `CA_CensusTracts_2023` — `data_sources_ca.md` § "Marketing — Catchment & Market Share — [MKT]" (Demand base);
  OpenStreetMap via Overpass — `data_sources_ca.md` § "OpenStreetMap via Overpass — marketing categories";
  Cal OES Retail (SafeGraph 2020) — `data_sources_ca.md` § "Cal OES Retail (SafeGraph 2020)"; Census API —
  `data_sources_national.md` § "Census API (ACS 5-year, CBP)"; OSRM public demo — `data_sources_national.md`
  § "OSRM public demo /table".
- Standards read 2026-10-29: as listed in §1.3.
- Benchmarks read 2026-10-29: as listed in §1.2.
- Build and design: `recipes/README.md` · `recipes/COMPONENT-MANIFEST.md` §3a, §3b, §6c ·
  `strata/docs/guide/app-design.md` · `strata/docs/guide/building-apps.md` ·
  `strata/docs/guide/map-controls.md` · `strata/docs/troubleshooting.md`.
